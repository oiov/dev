---
{
  "title": "Restic Backup and Restore: Recover a Deleted File from an Older Snapshot",
  "slug": "restic-backup-restore",
  "description": "Recover a deleted file from an older restic snapshot. Follow tested commands for full and single-file restores, SHA-256 checks, and retention dry runs.",
  "publishedAt": "2026-12-13T01:37:00.000Z",
  "categories": ["Developer Tools", "Self-Hosting"],
  "cover": "/article/restic-backup-restore/images/cover.webp",
  "faq": [
    {
      "question": "Can I use restic on Windows?",
      "answer": "Yes. Official Windows binaries are available. The file creation and hashing commands in this guide use Bash or zsh on macOS; translate those steps for PowerShell. Restic's init, backup, snapshots, restore, and check commands are available on Windows too. Restoring symbolic links and security descriptors has additional Windows privilege requirements."
    },
    {
      "question": "Can I back up a running database by copying its data directory?",
      "answer": "First create a consistent database backup. A running database may change several files while restic reads them, so readable files do not guarantee a usable database state. Use the database's supported backup or export tools, save the result with restic, and test importing it during recovery."
    }
  ]
}
---

Restic keeps snapshots of your files. If you delete a file and run another backup, an older snapshot can still restore it, provided that snapshot, its repository, and a working decryption passphrase remain available.

The earlier [rclone crypt recovery guide](/en/blog/rclone-crypt-restore) left one part of the workflow open: `copy` transfers files, while retaining earlier versions needs a separate plan. [Restic](https://restic.net/) fills that role.

I tested restic 0.20.0 on an Apple Silicon Mac with four files. Between two backups, I changed a text file and deleted a note inside a Chinese-named directory. Restoring the first snapshot recovered all four original SHA-256 hashes. Restoring the latest snapshot produced three files, matching the state after deletion.

This exercise uses local directories and needs no cloud account. Restic is free software under the [BSD 2-Clause license](https://github.com/restic/restic/blob/v0.20.0/LICENSE). Storage devices, hosting, and cloud transfer costs depend on where you keep a real repository.

## Create a practice repository

On macOS, the [official installation guide](https://restic.readthedocs.io/en/stable/020_installation.html#macos) supports Homebrew:

```bash
brew install restic
restic version
```

For Linux, Windows, or a standalone binary, use the [installation documentation](https://restic.readthedocs.io/en/stable/020_installation.html) and [official releases](https://github.com/restic/restic/releases). This test used the `v0.20.0` macOS ARM64 release, checked against its published SHA-256 sum.

In Bash or zsh, choose a location without an existing `restic-demo` directory and create four files:

```bash
mkdir restic-demo
cd restic-demo
mkdir -p source/资料
printf '第一版：这份文件要留下历史。\n' > source/hello.txt
printf '这份笔记稍后会被误删。\n' > source/资料/notes.txt
touch source/empty.txt
openssl rand -out source/sample.bin 1048576
```

The text files contain a first version and a note we will delete. The other two are an empty file and 1 MiB of random data. Record their original hashes:

```bash
shasum -a 256 source/hello.txt source/资料/notes.txt \
  source/empty.txt source/sample.bin > original.sha256
```

macOS includes `shasum`. If you use `sha256sum` on Linux, substitute it in both the manifest creation and verification commands.

Initialize the repository:

```bash
restic -r ./repo init
```

`-r ./repo` selects the repository. Keep `source` and `repo` alongside each other, and back up only `source` so the repository is outside the backup input.

Choose a long, random repository passphrase and save it in your credential manager. Later commands prompt for it again; terminal input stays hidden. The [repository documentation](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html) explains why a usable decryption key is required. If you lose the passphrase and have no other usable key, you cannot recover the files.

## Make two backups, deleting a note in between

Create the first snapshot:

```bash
restic -r ./repo backup source --host restic-demo --tag demo
restic -r ./repo snapshots --tag demo
```

`--host restic-demo` assigns a fixed host label to the practice snapshots; `--tag demo` makes them easy to filter. Neither changes your computer's name.

Record the first snapshot ID. Mine was `34d77286`. Replace that ID in the commands below with your own.

Now change the text file, delete only the test note we just created, and back up again:

```bash
printf '第二版：文件内容已经修改。\n' > source/hello.txt
rm source/资料/notes.txt
restic -r ./repo backup source --host restic-demo --tag demo
restic -r ./repo snapshots --tag demo
```

My two snapshots recorded these states:

| Snapshot | Files at backup time |
| --- | --- |
| `34d77286`, first backup | Four files; the original text and note are present |
| `58789ff4`, second backup | Three files; the text is changed and the note is absent |

Each snapshot restores its own recorded state. Deduplication shares data already in the repository: the second backup recognized two unchanged files and did not store another copy of the 1 MiB random file. Actual storage use depends on changed content and repository overhead.

## Restore the snapshot from before deletion

Inspect the first snapshot:

```bash
restic -r ./repo ls 34d77286
```

Its file tree still contains the deleted note:

```text
/source
/source/empty.txt
/source/hello.txt
/source/sample.bin
/source/资料
/source/资料/notes.txt
```

Restore it into a new directory:

```bash
restic -r ./repo restore 34d77286 --target ./restore-all --verify
```

`--target` selects the destination. `--verify` checks restored file contents after writing them. Use a fresh destination: by default, restic overwrites existing files at matching target paths. Inspect recovered files before copying them back into your working directory.

The files appear under **`restore-all/source/`**, because the `/source` directory inside the snapshot is restored too.

Verify the original hash manifest:

```bash
(
  cd restore-all
  shasum -a 256 -c ../original.sha256
)
```

All four entries should report `OK`. In my test, the original text, Chinese-path note, empty file, and random binary all matched their original hashes.

Using `latest` instead of the first snapshot ID restores the second snapshot, where the note is already absent. For deleted-file recovery, select a snapshot from before deletion. With several hosts or backup jobs in one repository, also inspect the snapshot's host and paths.

## Restore just one file

Once you know the snapshot and internal path, recover only the note:

```bash
restic -r ./repo restore 34d77286:/source \
  --include '/资料/notes.txt' \
  --target ./restore-one --verify
```

The [official restore guide](https://restic.readthedocs.io/en/stable/050_restore.html) documents the `snapshot:subfolder` syntax. Starting at `34d77286:/source` makes inclusion paths relative to that subfolder, so the pattern is `/资料/notes.txt`.

The result is:

```text
restore-one/资料/notes.txt
```

This single-file restore also matched the original note. Use `ls` to find the path inside the snapshot before choosing an inclusion pattern.

The `--path` filter selects a snapshot containing a given backup source path. To select individual files within it, use `--include`.

## Check integrity and preview retention

Check the practice repository:

```bash
restic -r ./repo check
restic -r ./repo check --read-data
```

The default check examines repository structure and references. `--read-data` also reads and verifies every data pack. Both returned `no errors were found` in this test.

The [integrity documentation](https://restic.readthedocs.io/en/stable/045_working_with_repos.html#checking-integrity-and-consistency) notes that full checks read all repository data. For cloud storage, account for download traffic and time. Large repositories can use `--read-data-subset` to spread checks across runs.

Preview a retention policy:

```bash
restic -r ./repo forget --tag demo --keep-last 1 --dry-run
```

My preview kept the second snapshot and proposed removing the first. Both snapshots remained afterward because of `--dry-run`.

**The snapshot proposed for removal is the one that recovered the deleted note.** Leave the preview flag in place for this exercise.

For a real retention policy, combine `--keep-daily`, `--keep-weekly`, and `--keep-monthly` as appropriate and inspect a dry run first. Policies apply per host and backup-path group by default, and snapshots retained by different rules may overlap. See the [official retention guide](https://restic.readthedocs.io/en/stable/060_forget.html).

`forget` removes snapshot records. `prune` then reclaims data that is no longer referenced. Decide which history you can discard before reclaiming space, and let restic manage the repository's files.

## Move the real repository to another device

This local test proves version recovery, deleted-file recovery, and content verification. Both directories still sit on the same disk. A disk failure could lose them together, so put a real backup repository on another drive, device, or remote storage service.

Restic supports local directories, SFTP, S3, and other [storage backends](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html). Validate authentication, upload, download, and recovery when changing backends. Keep the repository location, access credentials, and decryption passphrase available; caches can be rebuilt, while the repository needs to remain complete.

For scheduled jobs, the earlier [ntfy notification wrapper](/en/blog/ntfy-script-notifications) can report success and failure. Start with one small directory: back it up twice, choose an older version, restore it somewhere new, and open the recovered files. Expand the backup after that workflow works.
