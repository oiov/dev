---
{
  "title": "Free Obsidian sync: choose a method that fits your devices",
  "slug": "obsidian-free-sync",
  "description": "Compare iCloud, Git, Syncthing, and Remotely Save by device support and free features, then practice desktop Git sync, a real merge conflict, and deleted-note recovery with a sample vault.",
  "publishedAt": "2026-12-19T03:18:00.000Z",
  "categories": ["Tools"],
  "cover": "/article/obsidian-free-sync/images/cover.webp",
  "faq": [
    {
      "question": "Is Git a good fit for a vault full of PDFs, recordings, and videos?",
      "answer": "Git is convenient for Markdown notes with a small number of attachments. Frequently changing large binary files can make repository history grow substantially, and your host has its own file and storage limits. Evaluate a file sync tool or dedicated sync service for an attachment-heavy vault. Deleting an attachment from the current directory does not remove its older versions from Git history."
    },
    {
      "question": "How should I move an existing vault to a different sync method?",
      "answer": "Finish the existing sync on each device, reconcile the notes you want to keep, and copy the complete vault outside all sync directories. Disable the old method before configuring the new one. Connect one test device and verify creation, editing, deletion, and recovery before adding the others. Avoid letting two sync services manage the same working vault."
    }
  ]
}
---

Free Obsidian sync starts with your device list. iCloud is an option for a Mac and iPhone; Git or Syncthing can work between desktop computers. Windows plus iPhone needs an additional way to access the iOS vault, beyond installing the same cloud drive app.

An Obsidian vault is a folder containing Markdown files, attachments, and configuration. [The application is free to use; Obsidian Sync is an optional subscription](https://obsidian.md/pricing). Managing the folder yourself gives you other sync options, each with a different amount of maintenance.

## Match the method to your devices

| Devices and preferences | Method to consider |
| --- | --- |
| Mac, iPhone, and iPad | iCloud: uses your existing storage allowance |
| Desktop computers, with Git experience | Git: provide a private remote and transfer commits |
| Computers with overlapping online time | Syncthing: transfers files between devices without cloud storage |
| Windows and iPhone, with community plugins | Remotely Save: personal OneDrive App Folder access is a free option |
| Mixed devices, with less file management | Obsidian Sync: a paid subscription |

[Obsidian's sync guide](https://obsidian.md/help/sync-notes) explains the platform differences. The official Sync service supports Windows, macOS, Linux, iOS, and Android. Its iCloud recommendation covers macOS, iOS, and iPadOS, with an explicit warning that **iCloud Drive on Windows may lead to file duplication or corruption**.

That changes how I would evaluate a Windows-and-iPhone setup. A Windows client being available is only one part of deciding where to keep a working vault.

Syncthing has a different constraint: [devices need overlapping online time](https://docs.syncthing.net/users/faq.html#what-is-syncthing). If the newest note exists only on a computer that is off, another device must wait for it, or get the note from an online device that already received the update. A connection relay does not store an offline copy for you.

## On Apple devices, use the right iCloud folder

For a Mac and iPhone, iCloud is a route that avoids adding a community plugin. It uses your existing iCloud storage allowance; if that fills up, you need to free space or pay for more. Following the official guide, create a vault in Obsidian on iPhone or iPad with **Store in iCloud** enabled, then open the matching vault on your Mac.

The mobile location should be:

```text
iCloud Drive/
└── Obsidian/
    └── Your vault/
```

Use the Obsidian application folder with the app icon. An ordinary folder with the same name elsewhere in Files does not serve the same purpose.

Keep the files downloaded on the Mac, too. On macOS 15 and later, right-click the Obsidian folder in iCloud Drive and choose **Keep Downloaded**. Obsidian cannot read a note whose cloud placeholder has not been downloaded yet.

Start with a disposable note. Edit a line, let the first device finish syncing, and open it on the other device. Check an attachment as well before moving an existing vault.

## Windows and iPhone: check the plugin's exact connection type

[Remotely Save](https://github.com/remotely-save/remotely-save) is a community option for this combination. The project documents support for desktop and mobile Obsidian. It connects to cloud storage from inside the app, so the iPhone vault does not need to live inside the OneDrive client's directory.

Its [OneDrive documentation](https://github.com/remotely-save/remotely-save/blob/master/docs/remote_services/onedrive/README.md) makes several distinctions:

- The free option connects to a **personal OneDrive App Folder**, normally `/Apps/remotely-save`, within your cloud storage allowance.
- OneDrive root-folder access requires PRO. OneDrive for Business is outside this documented free route.
- With default settings, use the same vault name on each device so they address the same remote data.

Following those instructions, start with an empty test vault of the same name on both devices. Install Remotely Save through Obsidian's community plugin interface, select the personal OneDrive App Folder option, and authorize each device. Create one note, manually finish its first sync, then sync and open it on the second device.

Test attachments, renaming, and deletion next. **Scheduled sync requires Obsidian to be open.** Treat continuous mobile background syncing as a capability you need to verify, rather than something implied by an automatic-sync setting. A manual sync before switching devices gives you a clear handoff.

The free version offers basic conflict choices such as keeping the newer or larger file. Smart handling, including merging small Markdown files, is a PRO feature. Choosing one version by timestamp does not combine both edits, so test that behavior with disposable notes.

This mobile route comes from the project's documentation. The hands-on experiment below covers desktop Git: two separate directories and a local bare remote on one Mac, with file transfer, conflict resolution, and recovery. It does not test the plugin on an iPhone.

## Use Git for an explicit desktop handoff

If you already use Git, it is a useful first option to try. Git itself is free; you supply an available private remote repository. Markdown changes are easy to inspect, and commits give you versions to retrieve later. The routine is:

```text
Before writing: pull the version pushed from the other computer
After writing: inspect changes → commit → push
On the next device: finish pulling before editing
```

Download the [sample vault ZIP](/article/obsidian-free-sync/downloads/obsidian-sync-demo.zip), extract it, and open `obsidian-sync-demo` with Obsidian's **Open folder as vault** option. It contains two Markdown notes and a text attachment. The note names are Chinese, which also makes it useful for checking filename handling; `Home.md` links to the second note.

An Obsidian vault is the note folder. The following steps add a Git repository to that folder.

### Commit on one computer and clone on the other

Install Git and configure your commit identity on both computers. Prepare an **empty private remote repository**. Run these commands in Bash, zsh, or Git Bash on Windows, replacing the remote URL with your own.

The sample includes this `.gitignore`:

```gitignore
.obsidian/
.trash/
.DS_Store
```

It keeps notes and attachments under version control while leaving settings, themes, plugin configuration, and bookmarks in `.obsidian` local to each device. It also helps keep plugin credentials out of the repository. Ignore rules apply to untracked files; start with the fresh demo vault rather than assuming they remove existing tracked files.

Open a terminal in the extracted `obsidian-sync-demo` directory:

```bash
git init -b main
git add .
git diff --cached --stat
git commit -m "Add notes"
git remote add origin https://github.com/YOUR_NAME/YOUR_PRIVATE_REPO.git
git push -u origin main
```

Inspect the staged list before committing. Authenticate using your hosting platform's supported method. The host will store the notes and attachments you push, even when the repository is private.

On the second computer, clone the repository and open the resulting folder in Obsidian:

```bash
git clone https://github.com/YOUR_NAME/YOUR_PRIVATE_REPO.git obsidian-sync-demo
cd obsidian-sync-demo
```

In my two-directory test with **Git 2.50.1**, all **four tracked files** matched by SHA-256 after the initial clone: `.gitignore`, two Markdown notes, and the text attachment. Chinese filenames and the attachment directory survived. The dummy `.obsidian` directory, trash, and `.DS_Store` stayed out of Git.

Before writing each day:

```bash
git pull --ff-only origin main
```

After writing:

```bash
git status --short
git diff
git add .
git diff --cached --stat
git commit -m "Update notes"
git push
```

Skip the commit when nothing changed. `--ff-only` updates a branch that can move directly to the remote history. If both sides made separate commits, it stops so you can inspect the divergence.

### Resolve edits to the same paragraph

I changed the same line in `今日计划.md` independently in both directories. One said to build the desktop version; the other said to build the mobile version. After committing on both sides and pushing one, I ran this on the other:

```bash
git pull --no-rebase origin main
```

Git exited with code 1 and placed conflict markers in the note. The actual conflicting text was:

```text
    <<<<<<< HEAD
    下一步：做移动版
    =======
    下一步：做桌面版
    >>>>>>> other commit ID
```

Run `git status` to locate the conflict. In a text editor or Obsidian's source mode, replace the marked block with the text you want, removing the markers as well. I kept both tasks:

```text
下一步：做桌面版，再检查移动版
```

That means “Next: build the desktop version, then check the mobile version.” Finish the merge:

```bash
git add "今日计划.md"
git commit -m "Merge both plans"
git push
```

After pulling on the other side, the two notes matched. No force push was needed.

This is part of maintaining Git sync: both edits are visible, and you decide what to keep. Someone who wants to pick up a phone and immediately write may prefer a workflow with fewer explicit handoffs.

## A synced deletion still needs recovery

Next, I deleted `今日计划.md` on one side, committed, and pushed. Pulling on the other side removed that note there as well. The sync successfully propagated the deletion.

To retrieve a committed version, inspect the file's history:

```bash
git log --oneline -- "今日计划.md"
```

Choose a commit that still contains the file. Inspect it first, then write it to a new filename that does not already exist:

```bash
git show OLD_COMMIT:今日计划.md
git show OLD_COMMIT:今日计划.md > "今日计划-恢复.md"
```

Replace `OLD_COMMIT` with the selected commit ID, rather than the deletion commit. Shell redirection overwrites an existing destination, so check the output name first. My recovered file had the same SHA-256 as the original note.

Git history only contains content that was committed. A paragraph deleted before its first commit needs local recovery or a separate backup. [Obsidian's backup guide](https://obsidian.md/help/backup) explains why syncing and backup serve different purposes: sync propagates the current state, including deletion.

For important notes, add periodic snapshots from one regular computer. The earlier [restic recovery walkthrough](/en/blog/restic-backup-restore) provides a practical example. If you only need to hand a file to a nearby device once, [LocalSend](/en/blog/localsend-file-transfer) is a shorter route than maintaining continuous vault sync.

I would start with the shortest route for the devices involved: iCloud for Apple devices, Git for desktop users comfortable with a terminal, or a small plugin test vault for Windows and iPhone. If checking sync state is the part you want to stop managing, the official subscription is worth evaluating for that reason.
