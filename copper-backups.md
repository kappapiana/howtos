# Borg backups on copper-pop

Written 2026-12-26 for Borg 1.x (`borg --version`). Borg 2 uses a different syntax.

> Never commit passphrases or exported Borg keys to this git repository.

## Overview

| What | Source | Repository | Status |
|---|---|---|---|
| Documents | `/home/carlo/Documents/pratiche` | `/media/carlo/Backup_doc/borg` (external drive) | In use |
| Documents, git repo | `/home/carlo/Documents/pratiche.git` | same | In use |
| Darktable photos | `~/Pictures/Darktable`, `~/.config/darktable` | `ssh://carlo@nuc/./borg-photos` | In use (first backup started 2026-12-26) |
| Darktable photos, second copy | same | `/media/carlo/Backup_doc/borg-photos` (portable drive, next to the `borg` repository of pratiche) | In use (first backup 2026-12-26) |

To adapt before use: `nuc` (the NUC's host name, as known to SSH or Tailscale) and the user `carlo` on the NUC.

`copper` and `copper-pop` are the same computer, before and after the OS reinstall. Archives from before the reinstall show the hostname `copper`.

## 1. Documents (pratiche)

Plug in the drive. If `pratiche.git` is where `pratiche` is pushed, commit and push first. Then, from the folder containing `borg_backup.sh`:

```bash
export BORG_REPO=/media/carlo/Backup_doc/borg
./borg_backup.sh /home/carlo/Documents/pratiche
./borg_backup.sh /home/carlo/Documents/pratiche.git
borg list --last 2
```

Or run `./borg_backup.sh` with no arguments for a menu: 1) pratiche, 2) pratiche.git, 3) Darktable (asks NUC or portable drive), 4) another path typed by hand. A repository given with `-r` or `BORG_REPO` takes precedence over the menu defaults.

Don't pass `-p` for pratiche: the default prefix is the folder name, which continues the existing `pratiche-...` and `pratiche.git-...` series.

The script keeps the computer awake while it runs (`systemd-inhibit`, idle and suspend only; set `BORG_BACKUP_INHIBITED=1` to skip). Archives use `--compression auto,zstd`.

Script options:

- `-c` checks the repository after the backup. Adding `-V` also verifies all data (slow).
- `-k` **deletes old archives** with the same prefix, keeping 7 daily, 4 weekly and 6 monthly. Only the last archive of each day counts. Don't use it until the post-reinstall check below is done.

### Check that nothing was lost in the reinstall

```bash
cd /media/carlo/Backup_doc
borg diff borg::pratiche-2026-11-15_16:04:03 pratiche-2026-12-26_09:06:28 > /tmp/pratiche.diff
grep '^removed' /tmp/pratiche.diff | less
```

Restore anything that shouldn't be missing (see "Restore"). Files created after 15 November and lost in the reinstall won't show up here.

## 2. Darktable photos

### What to include

- The photo folders, including the `.xmp` sidecar files, which hold edits, ratings and tags. Check in Darktable's storage preferences that writing sidecar files is on.
- `~/.config/darktable`: library database, styles, presets, settings. For Flatpak: `~/.var/app/org.darktable.Darktable/config/darktable`.
- Not `~/.cache/darktable`: thumbnails, which Darktable rebuilds.

### One-time setup on the NUC

The backup runs on copper-pop over SSH, but Borg must also be installed on the NUC, because the client starts `borg serve` there to read and write the repository. No service or extra port is needed.

```bash
ssh -t carlo@nuc 'sudo apt install borgbackup'   # Debian/Ubuntu
borg --version
ssh carlo@nuc borg --version                     # both should be 1.x, ideally 1.2+

export BORG_REPO=ssh://carlo@nuc/./borg-photos
borg init --encryption=repokey-blake2
borg key export :: ~/borg-photos-key.txt
```

`/./borg-photos` is relative to the home folder on the NUC. For another disk, use an absolute path, e.g. `ssh://carlo@nuc/mnt/data/borg-photos`.

Move the exported key somewhere safe outside this computer, then delete the local copy.

For the portable drive (the same `Backup_doc` used for pratiche), create a **separate** repository next to the existing `borg` one, so that photos and documents don't share locks or settings. The drive is already encrypted, so Borg encryption is not needed:

```bash
export BORG_REPO=/media/carlo/Backup_doc/borg-photos
borg init --encryption=none
```

No passphrase and no key to export. Borg 1.x can't add encryption later: to change it, create a new repository.

### Each backup

Easiest: `./borg_backup.sh`, choose 3) Darktable and the destination. Close Darktable first. The manual steps below do the same thing.

#### Manual steps

Run these steps in a terminal on copper-pop.

1. **Close Darktable**, so that the copy of its database is consistent.
2. **Check that the destination is reachable.**
   - NUC: `ssh carlo@nuc true` should return without errors (Tailscale must be connected).
   - Portable drive: plug it in and check that `/media/carlo/Backup_doc` exists.
3. **Choose the repository** (only for this terminal):

   ```bash
   export BORG_REPO=ssh://carlo@nuc/./borg-photos   # NUC
   # export BORG_REPO=/media/carlo/Backup_doc/borg-photos # portable drive
   ```

4. **Enter the passphrase** when asked (NUC only; the portable drive repository has none). To avoid typing it each time, `export BORG_PASSPHRASE=...` in that terminal only. Never write it in a file in this repository.
5. **Create the archive:**

   ```bash
   borg create --stats --progress --compression auto,zstd \
     '::photos-{now:%Y-%m-%d_%H:%M:%S}' ~/Pictures/Darktable ~/.config/darktable
   ```

   The archive name contains the date and time, so each run adds a new archive. Only new or changed data is uploaded: later runs are much faster than the first.
6. **Check the result:**

   ```bash
   borg list --last 3           # the new archive should be at the bottom
   borg info ::photos-YYYY-MM-DD_HH:MM:SS   # replace with the real name
   ```

   In the `--stats` output, "This archive" is the full size, "Deduplicated size" is what was actually added.
7. **Unplug the portable drive** (if used) after `sync` or after unmounting it from the file manager.

The first run uploads the whole library, so do it on the office network if possible. If it is interrupted (Ctrl+C, network drop), run the same command again: data saved at a checkpoint (every 30 minutes by default) isn't uploaded again. An archive named `...checkpoint` is a partial one and is removed by the next complete backup.

If Borg says the repository is locked after a crash and no other backup is running, `borg break-lock` unlocks it.

#### Keep the computer awake for a backup already running

If `borg create` was started by hand (without the script), open a second terminal and hold the sleep inhibitor until it ends:

```bash
pgrep -a -x borg    # check that there is only one borg process, and note its PID
systemd-inhibit --what=idle:sleep --why="borg" tail --pid=PID -f /dev/null
```

Replace `PID` with the number found. The inhibitor is released when the process ends, even with an error or Ctrl+C. Closing the laptop lid is not blocked. Check with `systemd-inhibit --list`.

### Routine

- NUC: nightly (not automated yet).
- Portable drive: monthly, together with the pratiche backup, and after big shoots, before formatting the memory card. Unplug it afterwards.
- Every few months: run `borg check` and restore a few photos as a test.

## 3. Encryption

SSH protects the transfer. Repository encryption protects the data on the NUC's disk from theft, office access, disk disposal or a break-in.

- **Without the passphrase, the backup can't be recovered.** Keep it in the password manager, plus a printed copy at home.
- With `repokey`, the key is stored in the repository. The exported key is only needed if that copy is damaged, and it still needs the passphrase.
- The exported key of `borg-photos` (NUC) is saved in KeePass (2026-12-26). The portable drive repository is not encrypted by Borg, because the drive itself is encrypted: it has no Borg key or passphrase.
- Borg 1.x can't switch an existing repository between encrypted and unencrypted.

## 4. Look inside a repository

```bash
export BORG_REPO=/media/carlo/Backup_doc/borg

borg list                    # all archives
borg info ::ARCHIVE          # details, including the original command and paths
borg list ::ARCHIVE          # files in an archive

# which folders does each archive cover?
borg info --glob-archives '*' | grep -E 'Archive name|Command line'
```

## 5. Restore

`borg extract` writes into the current folder, so use a separate one to avoid overwriting anything. Paths have no leading `/`.

```bash
export BORG_REPO=/media/carlo/Backup_doc/borg
mkdir -p ~/restore && cd ~/restore
borg extract ::ARCHIVE home/carlo/Documents/pratiche/PATH
```

Or browse an archive as a normal folder (needs FUSE support):

```bash
mkdir -p /tmp/borg
borg mount ::ARCHIVE /tmp/borg
# copy out what you need, then:
borg umount /tmp/borg
```
