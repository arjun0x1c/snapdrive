# snapdrive

**Encrypted, versioned folder backups to the cloud — restic snapshots pushed to Google Drive (or any rclone remote), on a hands-off `systemd` timer.**

![shell](https://img.shields.io/badge/shell-bash-4EAA25?logo=gnu-bash&logoColor=white)
![platform](https://img.shields.io/badge/platform-Linux%20%2F%20systemd-333)
![license](https://img.shields.io/badge/license-MIT-blue)

snapdrive is a thin, auditable wrapper (~90 lines of Bash) around two battle-tested tools — [**restic**](https://restic.net) and [**rclone**](https://rclone.org) — that gives you client-side-encrypted, deduplicated, point-in-time backups of any set of local folders to Google Drive. Your data is encrypted **before** it ever leaves the machine, so the cloud only ever stores opaque blobs.

---

## Why restic + rclone (Drive)?

Most "backup to Google Drive" advice points you at the Drive desktop client or `rclone sync`. Neither is a real backup. snapdrive splits the job cleanly:

- **restic** owns *safety*: encryption, integrity, deduplication, and history.
- **rclone** owns *transport*: talking to Google Drive's API (OAuth, retries, rate-limits).

The result is more than the sum of its parts:

| Concern | How snapdrive handles it |
|---|---|
| **Confidentiality** | restic encrypts client-side with **AES-256** + Poly1305 authentication, keys derived via scrypt. Google never sees plaintext, filenames, or structure. No `rclone crypt` needed — that would be redundant. |
| **Recoverability** | Every run is a **snapshot**. Recover a file as it was 3 days ago, or the whole tree. A deletion or ransomware hit on the live folder can't reach old snapshots. |
| **Cost / space** | restic **deduplicates** at the chunk level, so months of history cost a fraction of naïve copies — important on Drive's free 15 GB tier. |
| **Integrity** | Content-addressed storage + `restic check` detects bit-rot or partial uploads. Restores are hash-verified. |
| **Reach** | rclone speaks to **70+ storage backends**. Point snapdrive at Drive today, S3/Backblaze/self-hosted tomorrow by changing one line. |

### Why not the obvious alternatives?

- **Google Drive desktop sync / `rclone sync`** — *sync is not backup.* It mirrors state, so a deletion or corruption propagates to the cloud copy. No versioning, no point-in-time recovery, no client-side encryption. And there's no official Drive client for Linux.
- **`rclone crypt` alone** — encrypts, but gives you no snapshots, no deduplication, and no point-in-time recovery.
- **borg** — excellent, but it needs a `borg` binary on the *remote* end, so it can't target Google Drive directly. restic + rclone reaches Drive natively.
- **GUI tools (Duplicati, etc.)** — heavier, statefully fragile. restic + rclone are two static binaries and a shell script you can read top to bottom.

```
   your folders ──▶ restic ─────────────▶ rclone ───────▶ Google Drive
                    encrypt (AES-256)     OAuth / API      opaque
                    dedup + snapshot      retries          encrypted
                    hash integrity        rate-limit       blobs only
                    ▲ client-side
```

---

## Features

- 🔒 **Zero-knowledge** — client-side AES-256; the provider stores only encrypted blobs.
- 🗂️ **Multiple folders** in one snapshot, with shared deduplication.
- 🕔 **Set-and-forget** — `systemd` user timer, every 6h by default.
- ⏳ **Catches up missed runs** — `Persistent=true` runs one backup on wake if the machine was off/asleep at the scheduled time (laptop-friendly).
- ♻️ **Retention/prune** — keep hourly/daily/weekly/monthly, old snapshots pruned automatically.
- 🚫 **Exclude patterns** — a simple glob file (caches, `node_modules`, `.venv`, sync-conflict files, …).
- 🔁 **Safe to over-schedule** — single-instance `flock`; a slow cloud run never stacks on the next.
- 📡 **Offline-aware** — skips cleanly when the remote is unreachable instead of erroring.
- 🧯 **Self-healing** — auto-initializes the repo on first run; clears stale locks from dead runs.
- 📝 **Logged** — every run appended to `~/.local/state/snapdrive.log`.

---

## Requirements

- Linux with `systemd` (user services)
- [`restic`](https://restic.net) ≥ 0.16 · [`rclone`](https://rclone.org) ≥ 1.60
  ```bash
  sudo apt install restic rclone      # Debian/Ubuntu/Kali
  ```
- A Google account (free 15 GB) or any other rclone-supported remote

---

## Setup

### 1. Configure the rclone remote

```bash
rclone config      # create a Google Drive remote named e.g. "remote"
```

**Do not skip your own OAuth client.** rclone's built-in client ID is shared and heavily throttled. In [Google Cloud Console](https://console.cloud.google.com): create a project → enable the **Google Drive API** → create an **OAuth Desktop client** → use its `client_id`/`client_secret` in `rclone config`. Choose scope **`drive.file`** (rclone only sees files it creates).

> ⚠️ **7-day token gotcha:** if you leave the OAuth consent screen in *Testing* status, refresh tokens expire every 7 days and backups silently stop. Set the consent screen to **In production** (no verification needed for personal use).

### 2. Set the repository password (this *is* your encryption key)

```bash
mkdir -p ~/.config/restic
printf '%s' 'YOUR-STRONG-PASSPHRASE' > ~/.config/restic/pw
chmod 600 ~/.config/restic/pw
```

> 🔑 **Store this passphrase in your password manager.** Lose it and the backup is unrecoverable — that's the point of zero-knowledge encryption.

### 3. Install the script and units

```bash
install -Dm755 snapdrive.sh              ~/.local/bin/snapdrive.sh
install -Dm644 excludes.example.txt      ~/.config/restic/excludes.txt
install -Dm644 systemd/snapdrive.service ~/.config/systemd/user/snapdrive.service
install -Dm644 systemd/snapdrive.timer   ~/.config/systemd/user/snapdrive.timer

# run backups even while logged out
sudo loginctl enable-linger "$USER"

systemctl --user daemon-reload
systemctl --user enable --now snapdrive.timer
```

### 4. Configure what gets backed up

Edit the top of `~/.local/bin/snapdrive.sh`:

```bash
export RESTIC_REPOSITORY="rclone:remote:backup/$(hostname)"   # remote:path
SRCS=(
  "$HOME/Documents"
  "$HOME/Projects"
  "$HOME/obsidian_vault"
)
```

Tune ignore rules in `~/.config/restic/excludes.txt`.

---

## Usage

```bash
# run once, now, and watch the log
~/.local/bin/snapdrive.sh; tail -f ~/.local/state/snapdrive.log

# schedule status / next run
systemctl --user list-timers snapdrive.timer
```

### Scheduling behavior

Default schedule is `00:00 / 06:00 / 12:00 / 18:00`. Because the timer is `Persistent=true`:

- If the machine is **off or asleep** at a scheduled slot, the backup fires **once on next wake/boot** — it does not wait for the next slot, and it does not run once per missed slot.
- Prefer "every 6h of uptime" over fixed clock times? Swap the timer for a monotonic one:
  ```ini
  [Timer]
  OnBootSec=10min
  OnUnitActiveSec=6h
  Persistent=true
  ```

---

## Restore

```bash
export RESTIC_REPOSITORY="rclone:remote:backup/$(hostname)"
export RESTIC_PASSWORD_FILE="$HOME/.config/restic/pw"

restic snapshots                                   # list restore points
restic restore latest --target /                   # full restore in place
restic restore latest --target /tmp/r --include /home/you/Documents   # one folder to scratch
restic mount ~/mnt                                 # browse snapshots as a filesystem
```

**Test your restore before you need it.** Restore a folder to a scratch dir with `--verify`, then `diff -r` it against the live copy. An unverified backup is not a backup.

---

## Retention

Defaults (edit `KEEP` in the script):

```
--keep-hourly 24 --keep-daily 14 --keep-weekly 8 --keep-monthly 12
```

`restic forget --prune` applies this after every run and reclaims space in the repo.

---

## Security notes

- Backups are useless to an attacker without the repo passphrase — but equally useless to **you** if you lose it. Back the passphrase up out-of-band.
- Scope `drive.file` limits rclone to files it created; it can't read the rest of your Drive.
- The password file is `chmod 600`; the repo itself is fully encrypted at rest.
- snapdrive never sends plaintext to the cloud — verify with `rclone cat` on any repo file; it's ciphertext.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Backups stopped after ~a week | OAuth consent screen still in *Testing* → set to *In production*. |
| `remote unreachable — skipping` in log | Offline at run time, or expired token. Re-auth: `rclone config reconnect remote:`. |
| Slow uploads / 403 rate-limit | Using rclone's shared OAuth client — create your own `client_id`. |
| `repository is already locked` | A previous run died; snapdrive auto-clears stale locks, or run `restic unlock`. |

---

## License

MIT — see [LICENSE](LICENSE). Swap for whatever you prefer.

> ⚠️ snapdrive orchestrates restic and rclone; it does not reimplement crypto or storage. Understand your restore path and keep your passphrase safe. No warranty.
