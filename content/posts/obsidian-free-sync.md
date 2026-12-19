---
{
  "title": "Obsidian 免费同步怎么选，先看你用哪几台设备",
  "slug": "obsidian-free-sync",
  "description": "Mac 和 iPhone 可以用 iCloud，Windows 加 iPhone 则要看插件。对照免费范围，再用测试笔记库练习 Git 同步、冲突合并和误删恢复。",
  "publishedAt": "2026-12-19T03:18:00.000Z",
  "categories": ["工具分享"],
  "cover": "/article/obsidian-free-sync/images/cover.webp",
  "faq": [
    {
      "question": "笔记库里有很多 PDF、录音和视频，还适合用 Git 吗？",
      "answer": "正文以 Markdown 为主、附件少时，Git 的差异和历史很好用。大附件频繁变化会让仓库历史持续增大，还要遵守托管平台的文件与容量限制。这类笔记库更适合先评估文件同步工具或专门的同步服务；把某个附件从当前目录删掉，也不会自动清掉它在 Git 里的旧版本。"
    },
    {
      "question": "想从一种同步方式换到另一种，第一步做什么？",
      "answer": "先让各端完成现有同步，把要保留的笔记集中核对，再把完整笔记库复制到同步目录之外。停用旧同步后，用副本配置新方案，只连接一个测试设备验证新增、修改、删除和恢复。确认结果后再接其他设备，避免两种服务同时改同一份笔记库。"
    }
  ]
}
---

Obsidian 免费同步，先按设备选：Mac 和 iPhone 可以走 iCloud，桌面电脑之间可以走 Git 或 Syncthing。Windows 加 iPhone 要额外处理 iOS 的目录访问，装上同一个网盘客户端还不够。

Obsidian 的笔记库本来就是一个文件夹，里面放着 Markdown、附件和配置。[应用本身免费使用，官方 Sync 另外订阅](https://obsidian.md/pricing)。愿意自己管理这个文件夹，就有其他同步办法；选哪一个，主要看设备组合和你愿意维护到哪一步。

## 先把设备列出来

我会先这样筛一遍：

| 手里的设备或使用习惯 | 先看哪条路 |
| --- | --- |
| Mac、iPhone、iPad | iCloud：使用已有云盘空间 |
| 多台桌面电脑，熟悉 Git | Git：自备私有远端，手动提交与同步 |
| 电脑有重叠的在线时间 | Syncthing：设备间传文件，不依赖云存储 |
| Windows 加 iPhone，愿意装插件 | Remotely Save：个人 OneDrive 应用目录可免费连接 |
| 多种设备，希望少管文件与插件 | 官方 Obsidian Sync：付费订阅 |

[Obsidian 官方同步指南](https://obsidian.md/help/sync-notes)列出了这些方案的设备条件。官方 Sync 支持 Windows、macOS、Linux、iOS 和 Android；iCloud 推荐的系统则是 macOS、iOS 和 iPadOS，并提醒 **Windows 版 iCloud Drive 可能造成文件重复或损坏**。

所以看到“Windows 也有 iCloud，装上就行”，我会先停一下。它能同步文件，与这套组合是否适合长期放主力笔记，是两件需要分别确认的事。

Syncthing 还有个容易忽略的条件：[设备需要有重叠的在线时间](https://docs.syncthing.net/users/faq.html#what-is-syncthing)。最新笔记只留在已经关机的电脑上，另一端就得等它上线，或从一台已拿到最新副本的常在线设备获取。中转连接不负责替你离线存文件。

## 苹果设备之间，先把 iCloud 目录放对

如果就是 Mac 加 iPhone，iCloud 是不额外引入插件的一条路。它占用已有的 iCloud 存储空间，空间不足要清理或付费扩容。按官方指南，在 iPhone 或 iPad 的 Obsidian 中新建笔记库时，打开 **Store in iCloud**，再去 Mac 打开对应的库。

移动端的目录应是：

```text
iCloud Drive/
└── Obsidian/
    └── 你的笔记库/
```

这里用的是带 Obsidian 应用图标的目录。在“文件”App 的任意位置新建一个同名普通文件夹，不能代替它。

Mac 端也要让文件真正留在本机。macOS 15 及之后，可以在 iCloud Drive 中右键 Obsidian 文件夹，选择 **Keep Downloaded／保留下载**。云端占位文件还没下载时，Obsidian 无法正常读取里面的笔记；笔记库越大，等待下载越容易被误认为是应用卡住。

先放一篇测试笔记，改一行字，等一端完成同步，再从另一端打开检查。确认目录、附件都正常后，再迁入已有笔记。

## Windows 加 iPhone，免费插件要看清连接方式

这组设备想省掉同步订阅，可以继续看 [Remotely Save](https://github.com/remotely-save/remotely-save)。它在 Obsidian 内部连接云服务，项目文档列明支持桌面和移动端，不要求 iPhone 直接把笔记库放进 OneDrive 客户端目录。

但“支持 OneDrive”还得再看一层。[项目的 OneDrive 说明](https://github.com/remotely-save/remotely-save/blob/master/docs/remote_services/onedrive/README.md)区分了这些情况：

- 免费版连接的是 **个人 OneDrive 的应用目录**，默认路径为 `/Apps/remotely-save`，占用你的云盘容量。
- 访问 OneDrive 根目录属于 PRO 功能；OneDrive for Business 不在这条免费方案的支持范围内。
- 默认配置下，多端使用相同的笔记库名称，才能对应到同一份远端数据。

按项目文档配置时，可以先在两端各建一个同名的空测试库，从 Obsidian 的社区插件入口安装 Remotely Save，选择个人 OneDrive 的应用目录方案，各自完成授权。先在一端写一篇笔记，手动同步完成，再在另一端同步、打开。

接着测附件、改名和删除。**自动同步需要 Obsidian 处于打开状态**，手机切到后台后的持续同步不能当作默认能力；换设备前手动点一次同步，更容易确认当前结果。

免费版的基础冲突处理可以选择保留较新或较大的文件，自动合并小 Markdown 等智能处理属于 PRO。两边离线改了同一段话时，按修改时间选一份，并不会替你保留两边的意思。初次配置就在测试库里试清楚这一点。

这是项目文档给出的移动端路线。下面实际跑的是桌面 Git 方案：在同一台 Mac 上开两个独立目录和一个本地远端，检查文件同步、冲突与恢复，不涉及 iPhone 的插件运行。

## 桌面端用 Git，把同步变成一次明确的交接

如果平时就在用 Git，我会先试这个。Git 本身免费，远端需要准备可用的私有仓库；Markdown 的修改能直接看差异，提交历史也方便找回旧内容。操作节奏是：

```text
开始写：拉取上一台电脑推送的版本
写完后：检查差异 → 提交 → 推送
换设备：拉取完成后再继续
```

可以下载这份[测试笔记库 ZIP](/article/obsidian-free-sync/downloads/obsidian-sync-demo.zip)，解压后在 Obsidian 里选择“打开文件夹作为仓库”，打开 `obsidian-sync-demo`。里面只有两篇 Markdown 和一个文本附件，适合先练习。

这里 Obsidian 所说的“仓库”是笔记库；接下来才给这个文件夹建立 Git 仓库。

### 第一台电脑提交，第二台克隆

两台电脑先安装 Git、配置好提交身份，并准备一个**空的私有远端仓库**。示例命令在 Bash、zsh 或 Windows 的 Git Bash 中执行，远端地址换成自己的。

示例的 `.gitignore` 是：

```gitignore
.obsidian/
.trash/
.DS_Store
```

这样只管理笔记和附件。主题、快捷键、插件配置、书签等放在 `.obsidian` 里的内容由各端自己保留，也避免顺手把插件凭据提交进去。这些忽略规则只对尚未被 Git 跟踪的文件生效，所以先用新测试库练习。

在解压后的 `obsidian-sync-demo` 目录打开终端：

```bash
git init -b main
git add .
git diff --cached --stat
git commit -m "Add notes"
git remote add origin https://github.com/YOUR_NAME/YOUR_PRIVATE_REPO.git
git push -u origin main
```

提交前看一眼暂存列表，确认都是准备同步的文件。私有仓库需要按托管平台的方式完成认证，笔记和附件也会保存在该平台。

第二台电脑克隆，然后用 Obsidian 打开克隆出来的文件夹：

```bash
git clone https://github.com/YOUR_NAME/YOUR_PRIVATE_REPO.git obsidian-sync-demo
cd obsidian-sync-demo
```

我用 Git **2.50.1** 做双目录实验，初次克隆后，`.gitignore`、两篇笔记和文本附件共 **4 个文件**的 SHA-256 全部一致，中文文件名和附件目录都保留了。测试用的 `.obsidian`、回收站和 `.DS_Store` 没有进入 Git。

日常开始写之前：

```bash
git pull --ff-only origin main
```

写完后：

```bash
git status --short
git diff
git add .
git diff --cached --stat
git commit -m "Update notes"
git push
```

没有改动就跳过提交。`--ff-only` 允许直接接上远端历史；两端各自产生了提交时，它会停下来，让你先看差异。

### 两边都改了同一段，就把两份意思合到一起

我让两个目录离线修改 `今日计划.md` 的同一行，一边写“下一步：做桌面版”，另一边写“下一步：做移动版”。各自提交后，一端先推送，另一端执行：

```bash
git pull --no-rebase origin main
```

Git 返回退出码 1，笔记中出现了实际的冲突标记：

```text
    <<<<<<< HEAD
    下一步：做移动版
    =======
    下一步：做桌面版
    >>>>>>> 对方的提交编号
```

先看 `git status`，找到冲突文件，在文本编辑器或 Obsidian 的源码模式里把这段改成要保留的内容，连同标记一起清理掉。这次我保留了两个任务：

```text
下一步：做桌面版，再检查移动版
```

然后完成合并：

```bash
git add "今日计划.md"
git commit -m "Merge both plans"
git push
```

另一端拉取后，两份笔记的内容一致。没有使用强制推送。

这也是 Git 的维护成本：你能明确看见两边改了什么，同时也要自己决定冲突内容怎么留。希望拿起手机就写的人，未必愿意每次管理这套交接。

## 删除也会同步，旧版本要主动取回来

在后续实验里，我把一端的 `今日计划.md` 删除、提交并推送。另一端拉取后，这篇笔记也消失了。同步过程正常，删除确实传过去了。

已经提交过的内容，可以从历史中找回来：

```bash
git log --oneline -- "今日计划.md"
```

选一个仍然含有该文件的旧提交。先用 `git show` 查看，确认是需要的版本，再输出到一个尚不存在的新文件名：

```bash
git show OLD_COMMIT:今日计划.md
git show OLD_COMMIT:今日计划.md > "今日计划-恢复.md"
```

`OLD_COMMIT` 换成选中的提交编号，别选删除它的那次。重定向会覆盖同名目标，输出前先确认文件名。我的恢复文件与初始笔记 SHA-256 一致。

上面这条恢复路径依赖已经提交的版本。刚写完、尚未保留版本的段落，可以再查本机文件恢复或独立备份。[Obsidian 的备份指南](https://obsidian.md/help/backup)也单独区分了同步与备份：同步会传播当前状态，包括删除。

重要笔记可以从一台常用电脑另做定期快照，之前的 [restic 误删恢复实验](/blog/restic-backup-restore)可以接着用。只是临时把文件交给旁边的设备，则用 [LocalSend 文件互传](/blog/localsend-file-transfer)更直接，不必为传一次文件搭一整套同步。

我会从设备最少、路径最短的方案开始：苹果设备之间先试 iCloud；经常在终端工作的桌面用户先试 Git；Windows 加 iPhone 则先用空库验证社区插件。如果最后发现自己最不想做的就是检查同步状态，官方 Sync 的订阅费买到的正是少维护这一段流程。
