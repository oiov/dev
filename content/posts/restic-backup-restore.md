---
{
  "title": "restic 备份恢复：把误删文件从旧快照里找回来",
  "slug": "restic-backup-restore",
  "description": "用免费的 restic 给文件保留历史版本，做两次备份，再找回误删的笔记。附完整命令、单文件恢复、内容校验和清理预演，先在本机把恢复练明白。",
  "publishedAt": "2026-12-13T01:37:00.000Z",
  "categories": ["工具分享", "建站"],
  "cover": "/article/restic-backup-restore/images/cover.webp",
  "faq": [
    {
      "question": "Windows 也能用 restic 吗？",
      "answer": "可以，官方提供 Windows 安装包。本文创建文件、计算哈希的命令按 macOS 的 Bash / zsh 编写，PowerShell 需要换成对应写法；restic 的 init、backup、snapshots、restore、check 等子命令仍然适用。Windows 的符号链接和文件权限恢复另有系统权限要求。"
    },
    {
      "question": "可以直接备份正在运行的数据库目录吗？",
      "answer": "要先取得数据库一致的备份。运行中的数据库可能持续改写多个文件，文件被读到了不代表它们属于同一个可恢复状态。先用数据库官方备份或导出工具生成备份文件，再交给 restic 保存；恢复时还要实际导入数据库验证。"
    }
  ]
}
---

restic 会给文件保留一份份快照。误删后，即使又跑了一次备份，仍能从删除之前的快照恢复文件，前提是那份旧快照还在、仓库和解密口令也都能拿到。

之前写 [rclone crypt 加密恢复](/blog/rclone-crypt-restore)时，留了一个问题：`copy` 能把文件放到另一个地方，但同路径内容被覆盖后，历史版本要另外安排。这次就用 [restic](https://restic.net/) 把这件事补上。

我在 macOS Apple Silicon 上用 restic 0.20.0 做了两次备份，第二次之前修改一份文本、删除一份中文路径里的笔记。恢复第一轮快照后，4 个文件的 SHA-256 全部与原件一致；恢复最新快照则只有 3 个文件，正好对应删除后的状态。

下面整个实验都在本机目录里完成，不需要云账号。restic 使用 [BSD 2-Clause 许可](https://github.com/restic/restic/blob/v0.20.0/LICENSE)，软件免费；正式备份要用的硬盘、NAS 或云存储，分别计算成本。

## 建一个练习仓库

macOS 可以按[官方安装说明](https://restic.readthedocs.io/en/stable/020_installation.html#macos)通过 Homebrew 安装：

```bash
brew install restic
restic version
```

Linux、Windows 或直接下载二进制，走[官方安装文档](https://restic.readthedocs.io/en/stable/020_installation.html)和 [Release](https://github.com/restic/restic/releases)。这次实测使用的是官方 `v0.20.0` 的 macOS ARM64 包，下载后核对了发布页提供的 SHA-256。

找一个没有同名目录的位置，在 Bash 或 zsh 里准备 4 个测试文件：

```bash
mkdir restic-demo
cd restic-demo
mkdir -p source/资料
printf '第一版：这份文件要留下历史。\n' > source/hello.txt
printf '这份笔记稍后会被误删。\n' > source/资料/notes.txt
touch source/empty.txt
openssl rand -out source/sample.bin 1048576
```

除了两份文字，还放了一个空文件和一个 1 MiB 的随机文件。先留下原件的校验值，稍后恢复时用：

```bash
shasum -a 256 source/hello.txt source/资料/notes.txt \
  source/empty.txt source/sample.bin > original.sha256
```

这里的 `shasum` 是 macOS 自带的命令。Linux 如果使用 `sha256sum`，生成与核对清单时都换成它。

接着初始化备份仓库：

```bash
restic -r ./repo init
```

`-r ./repo` 指定仓库位置。`source` 放原件，`repo` 由 restic 管理，两者并排放；后面只备份 `source`，避免把仓库也卷进去。

按提示设置一条长随机口令，保存到密码管理器。后续命令会再次询问仓库口令，输入时终端不显示字符。按照[官方仓库说明](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html)，访问备份需要解锁仓库；口令丢失、又没有其他可用密钥时，文件无法恢复。

## 备份两次，中间删掉一份笔记

先做第一轮：

```bash
restic -r ./repo backup source --host restic-demo --tag demo
restic -r ./repo snapshots --tag demo
```

`--host restic-demo` 给实验使用一个固定的主机标签，`--tag demo` 方便筛选。它们都只是快照信息，不会修改电脑名称。

记下 `snapshots` 表格中第一轮的 ID。我这次是 `34d77286`。下面命令中的这个 ID，要换成你自己那一轮的值。

然后模拟两件日常会发生的事：改写文件，误删笔记。这里删除的只是刚创建的测试文件。

```bash
printf '第二版：文件内容已经修改。\n' > source/hello.txt
rm source/资料/notes.txt
restic -r ./repo backup source --host restic-demo --tag demo
restic -r ./repo snapshots --tag demo
```

这时应该能看到两份快照。我的结果是：

| 快照 | 当时的文件状态 |
| --- | --- |
| `34d77286`，第一轮 | 4 个文件，`hello.txt` 是第一版，笔记还在 |
| `58789ff4`，第二轮 | 3 个文件，`hello.txt` 是第二版，笔记已删除 |

每份快照都能恢复到它记录的状态。底层通过去重共享已经保存的数据，这次第二轮也识别出了两个未变化的文件，原来的 1 MiB 随机文件没有重新存一份。更大目录的占用，要看内容变化和仓库实际统计，不能把快照数量直接乘以目录大小。

## 选删除之前的快照，恢复到新目录

先看看旧快照里有什么：

```bash
restic -r ./repo ls 34d77286
```

我这份快照里的路径如下，中文笔记仍然能列出来：

```text
/source
/source/empty.txt
/source/hello.txt
/source/sample.bin
/source/资料
/source/资料/notes.txt
```

再恢复整个旧快照：

```bash
restic -r ./repo restore 34d77286 --target ./restore-all --verify
```

`--target` 指定恢复位置，`--verify` 在恢复后核对写出的文件。目标选一个全新的目录：restic 默认会覆盖目标中已有的同路径文件，先单独恢复，检查清楚再拷回原处。

这次恢复出的目录是 `restore-all/source/`。**快照里的 `/source` 也会跟着恢复**，文件不会直接散落在 `restore-all` 下。

用前面留下的校验清单再比一遍：

```bash
(
  cd restore-all
  shasum -a 256 -c ../original.sha256
)
```

四行都应该显示 `OK`。我实际恢复出的中文笔记、旧版文本、空文件和随机文件全部通过，`hello.txt` 也回到了第一版。

如果把恢复命令里的 ID 换成 `latest`，拿到的则是第二轮快照，里面已经没有那份笔记。所以找误删文件时，要沿着时间选删除前的快照；仓库里有多台设备、多种备份任务时，还要核对主机与路径。`latest` 只负责选最新的一份。

## 只取回一个文件，不必全盘恢复

确认旧快照和内部路径后，可以只恢复需要的笔记：

```bash
restic -r ./repo restore 34d77286:/source \
  --include '/资料/notes.txt' \
  --target ./restore-one --verify
```

这里用了[官方恢复文档](https://restic.readthedocs.io/en/stable/050_restore.html)中的 `快照ID:子目录` 写法。`34d77286:/source` 把恢复起点放在快照内部的 `/source`，所以 `--include` 也从这个起点写，填 `/资料/notes.txt`。

最终得到的是：

```text
restore-one/资料/notes.txt
```

我单独恢复了这份文件，内容也与第一轮原件一致。选文件前先跑 `ls`，照着快照里的路径填，比猜电脑上的绝对路径省事。

还有个容易混淆的参数：`--path` 用于筛选包含某个备份路径的快照；只取其中一部分文件，用 `--include`。两者作用不同。

## 检查仓库，清理先看预演

文件恢复成功后，再检查一下仓库：

```bash
restic -r ./repo check
restic -r ./repo check --read-data
```

普通 `check` 检查仓库结构及引用关系；加上 `--read-data` 会实际读取、校验全部数据包。这次两个命令都返回 `no errors were found`。

按照[官方检查说明](https://restic.readthedocs.io/en/stable/045_working_with_repos.html#checking-integrity-and-consistency)，云端仓库执行全量读取会产生下载流量、花更多时间。大仓库可以用 `--read-data-subset` 分批检查，再安排完整检查周期。

历史留久了，还要决定保留多少。先在这个实验仓库里看一次预演：

```bash
restic -r ./repo forget --tag demo --keep-last 1 --dry-run
```

它会列出保留和移除的快照。我的结果是保留第二轮、计划移除第一轮；因为带着 `--dry-run`，执行前后仍然都有两份快照。

**刚才找回笔记，靠的正是计划移除的第一轮。** 我在这里保留预演参数，把旧快照继续留下。

实际制定策略时，可以组合 `--keep-daily`、`--keep-weekly`、`--keep-monthly`，先用预演查看结果。默认按主机和备份路径分组应用策略，日、周、月规则保留的快照也会有重叠，具体选择见[官方保留策略说明](https://restic.readthedocs.io/en/stable/060_forget.html)。

`forget` 会移除快照记录，`prune` 才继续回收不再被引用的数据。把两步区分开，先确认哪些历史可以放弃，再考虑回收空间；仓库里的文件交给 restic 管理。

## 接下来，把仓库放到另一块设备上

本机这份实验验证了历史版本、误删恢复和内容校验。`source` 与 `repo` 仍在同一块磁盘上，磁盘坏掉时它们会一起丢，正式备份要把仓库安排到另一块硬盘、另一台设备或远端存储。

restic 支持本地目录、SFTP、S3 等[存储后端](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html)。换存储时，另外走通认证、上传和下载，再练一次恢复。保存好仓库地址、访问凭据和解密口令，临时生成的缓存可以重建，仓库本身要完整保留。

以后要定期执行，可以接上[之前写的 ntfy 脚本通知](/blog/ntfy-script-notifications)，让成功和失败都报个信。先挑一个真正想保留历史的小目录：备份两次，选一次旧版本，恢复到新位置，打开文件看看。等这一套顺手了，再把更多文件放进来。
