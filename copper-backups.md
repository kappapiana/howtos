# Borg backups on copper-pop

Written 2026-12-26 for Borg 1.x (`borg --version`). Borg 2 uses a different syntax.

> Never commit passphrases or exported Borg keys to this git repository.

## Overview

| What | Source | Repository | Status |
|---|---|---|---|
| Documents | `/home/carlo/Documents/pratiche` | `/media/carlo/Backup_doc/borg` (external drive) | In use |
| Documents, git repo | `/home/carlo/Documents/pratiche.git` | same | In use |
| Darktable photos | `~/Pictures`, `~/.config/darktable` | `ssh://carlo@office-nuc/./borg-photos` | Planned |
| Darktable photos, second copy | same | `/media/carlo/DRIVE/borg-photos` | Planned |

To adapt before use: `~/Pictures`, `office-nuc` (the NUC's Tailscale name), the user `carlo` on the NUC, and `DRIVE`.

`copper` and `copper-pop` are the same computer, before and after the OS reinstall. Archives from before the reinstall show the hostname `copper`.

## 1. Documents (pratiche)

Plug in the drive. If `pratiche.git` is where `pratiche` is pushed, commit and push first. Then, from the folder containing `borg_backup.sh`:

```bash
export BORG_REPO=/media/carlo/Backup_doc/borg
./borg_backup.sh /home/carlo/Documents/pratiche
./borg_backup.sh /home/carlo/Documents/pratiche.git
borg list --last 2
```

Don't pass `-p`: the default prefix is the folder name, which continues the existing `pratiche-...` and `pratiche.git-...` series.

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
ssh -t carlo@office-nuc 'sudo apt install borgbackup'   # Debian/Ubuntu
borg --version
ssh carlo@office-nuc borg --version                     # both should be 1.x, ideally 1.2+

export BORG_REPO=ssh://carlo@office-nuc/./borg-photos
borg init --encryption=repokey-blake2
borg key export :: ~/borg-photos-key.txt
```

`/./borg-photos` is relative to the home folder on the NUC. For another disk, use an absolute path, e.g. `ssh://carlo@office-nuc/mnt/data/borg-photos`.

Move the exported key somewhere safe outside this computer, then delete the local copy.

For the external drive, repeat `borg init` and `borg key export` (with a different file name) using `BORG_REPO=/media/carlo/DRIVE/borg-photos`.

### Each backup

Close Darktable first, so that the copy of its database is consistent.

```bash
export BORG_REPO=ssh://carlo@office-nuc/./borg-photos
borg create --stats --progress --compression auto,zstd \
  '::photos-{now:%Y-%m-%d_%H:%M:%S}' ~/Pictures ~/.config/darktable
```

The first run uploads the whole library, so do it on the office network if possible. If it is interrupted, run the same command again: data saved at a checkpoint (every 30 minutes by default) isn't uploaded again.

### Routine

- NUC: nightly (not automated yet).
- External drive: monthly and after big shoots, before formatting the memory card. Unplug it afterwards.
- Every few months: run `borg check` and restore a few photos as a test.

## 3. Encryption

SSH protects the transfer. Repository encryption protects the data on the NUC's disk from theft, office access, disk disposal or a break-in.

- **Without the passphrase, the backup can't be recovered.** Keep it in the password manager, plus a printed copy at home.
- With `repokey`, the key is stored in the repository. The exported key is only needed if that copy is damaged, and it still needs the passphrase.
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
