---
{
  "title": "LocalSend 文件互传，手机和电脑直接发",
  "slug": "localsend-file-transfer",
  "description": "用免费的 LocalSend 在手机和电脑间直传文件与文字，不用注册账号或先传网盘。附官方下载入口、浏览器接收方法、文件完整性校验，以及搜不到设备时的排查顺序。",
  "publishedAt": "2026-12-14T01:48:00.000Z",
  "categories": ["工具分享"],
  "cover": "/article/localsend-file-transfer/images/cover.webp"
}
---

手机和电脑连在能互访的同一局域网里，装上 [LocalSend](https://localsend.org/zh-CN) 就能直接互传文件和文字，不用注册账号，也不用先传网盘。

手机里的一段原视频、电脑上刚导出的 PDF，只是想挪到旁边那台设备，走一遍上传、生成分享链接、再下载的流程实在有点绕。LocalSend 做的就是这段短途运输，Windows、macOS、Linux、Android 和 iOS 都有客户端。

它是采用 [Apache 2.0 许可](https://github.com/localsend/localsend/blob/v1.19.1/LICENSE)的免费开源软件，没有传输会员。下载和安装时需要网络，装好后的局域网传输可以在没有互联网连接的环境中进行。

## 两边装好，先传一个小文件

从[官方下载页](https://localsend.org/zh-CN/download)选择各自的系统。手机跟着官网进入应用商店，电脑可以选安装包或便携版；GitHub 的 [Releases](https://github.com/localsend/localsend/releases) 也提供原版文件。

用 Homebrew 的 Mac 可以直接装：

```bash
brew install --cask localsend
```

1. 在两台设备上打开 LocalSend，让它们接入能互访的同一局域网。电脑插网线、手机连 Wi-Fi 也可以，关键是两者之间能通信。
2. 看一下接收端显示的设备名称，在发送端的附近设备列表里找对应名字。
3. 在发送页选择文件，点目标设备；接收端核对发送者和文件名，再同意接收。
4. 等传输完成，到接收端的保存目录打开文件。默认下载位置和保存选项可以在设置中查看、调整。

第一次先传一张不重要的图片，确认选对设备、保存位置也合适，再传长视频。手机保持应用在前台，传完后打开成品看一眼。

文字也能这样发。选文字发送，把网址或一段命令粘进去，对方就能收到，省得先把链接发到聊天软件里再找回来。

客户端正常互传默认使用 HTTPS。接收端出现请求时核对设备名；日常留着接收确认，或按需要启用 PIN，比见到附近设备就直接收文件更踏实。

## 对方临时接一下，可以用浏览器

有时只是给旁边的人发一份文件，让对方专门装客户端又多了一步。这时可以在发送端选好文件，使用 **“分享为链接”**，让接收者用浏览器打开应用给出的局域网地址。

地址大致长这样：

```text
http://192.168.1.20:53317
```

这里的 IP 换成发送设备实际显示的地址。接收者仍要和发送者处于能互访的网络中，打开网页、按发送端提示完成确认，再点击文件下载。发送端保持分享页面开启，传完退出分享。

我用官方 1.19.1 CLI 开了一个本地分享页，在同一台 Mac 的浏览器里下载了 16 MiB 测试文件，下载前后的 SHA-256 一致。下面是实际页面，点击文件名就能下载：

![LocalSend 本地链接分享页，列出可下载的 sample.bin 测试文件](/article/localsend-file-transfer/images/browser-share.webp)

**链接分享默认使用未加密的 HTTP。** [官方协议](https://github.com/localsend/protocol#5-reverse-file-transfer-http-aka-download-api)解释了这个选择：浏览器不能直接信任客户端自己生成的证书。涉及私人文件时，我更愿意让双方都装客户端，沿用默认 HTTPS；临时 HTTP 分享只放在自己信任的局域网里，用完关闭。

官网还有一个 `web.localsend.org` 网页应用。它目前在页面上写明：让另一台设备也用浏览器打开该网站，原生应用支持将在后续版本加入。上面演示的是**客户端自己提供的局域网分享页**。想把客户端选中的文件交给浏览器，直接用客户端里的“分享为链接”入口。

## 搜不到设备，按这个顺序查

“都连上 Wi-Fi 了”还不够。访客网络、两台各自拨号的路由器、VPN，都可能让两台设备无法互相找到。先保持默认网络配置，再逐项检查，比到处改端口省事。

**先查网络。** 两边连同一个家庭路由器的主网络试一次。访客 Wi-Fi 经常启用 AP 隔离，允许设备上网，却禁止设备之间通信。两边都能刷网页，并不能说明它们能互访。

**再查本地网络权限。** 在 iPhone、iPad 或 Mac 的系统隐私设置里，确认 LocalSend 有访问本地网络的权限。Windows 在自己信任的家庭网络中可以使用“专用网络”配置，并允许 LocalSend 通过对应的防火墙规则。公共 Wi-Fi 保留原来的安全配置。

**然后看端口。** [官方 README](https://github.com/localsend/localsend/tree/v1.19.1#setup)列出的默认入站端口是 **TCP 和 UDP 53317**：设备发现用到 UDP，多播默认地址为 `224.0.0.167`；文件传输使用 TCP。只放行其中一种，可能仍然卡在发现或连接阶段。按应用放行本地通信就够了，用不到路由器的公网端口转发。

**最后排查 VPN 和自定义配置。** 有些 VPN 会阻止本地流量，检查其允许 LAN 访问的设置。若改过 LocalSend 的端口、多播地址或加密选项，对照两边配置是否一致。

还找不到的话，在发送端用“手动发送”输入接收端的局域网 IP。手动 IP 成功，说明值得继续查自动发现和多播；手动 IP 也不通，就继续查防火墙、网络隔离和 VPN。手动输入地址不会打通被路由器隔开的网络。

## 终端里也能发，顺手验证一下文件

习惯在终端里处理文件的话，官方现在也提供 `localsend-cli`。macOS 和 Linux 的 Homebrew 安装入口见[仓库说明](https://github.com/localsend/localsend/tree/v1.19.1#command-line-interface)：

```bash
brew install localsend-cli
localsend-cli --version
```

接收设备已经打开 LocalSend 时，可以先列出附近设备，再选一个发送：

```bash
localsend-cli send report.pdf
```

也可以指定唯一的设备名称。下面的 `Cute Tomato` 换成接收端显示的完整名字：

```bash
localsend-cli send --to "Cute Tomato" report.pdf
localsend-cli send --to "Cute Tomato" --text "https://localsend.org"
```

接收端同意请求后开始传文件。CLI 也能直接作为接收端运行，并指定保存目录：

```bash
mkdir -p localsend-inbox
localsend-cli --alias "My Laptop" --destination ./localsend-inbox
```

收到请求后按 `Y` 接受，`N` 拒绝；闲置时按 `Ctrl+C` 退出。GUI 和 CLI 同时运行在同一台电脑上时会争用默认端口，关掉暂时不用的那个即可。

我在 Apple Silicon Mac 上，用 **1.19.1 的两个独立 CLI 实例**分配不同端口，跑了文件传输和文字发送。下面三个文件收到后逐个计算 SHA-256，都与原件一致：

| 发送的样本 | 接收结果 |
| --- | --- |
| `sample.bin`，16 MiB | 文件完整收到 |
| `资料/说明.txt`，85 字节 | `说明.txt` |
| `empty.txt`，0 字节 | 空文件收到 |

这里有个实际遇到的细节：**1.19.1 CLI 接收端会把这些文件存到同一层，目录结构没有保留下来。** 要完整搬一个文件夹，可以先压成 ZIP 再传；解压后再检查里面的目录。

上面是同一台 Mac 上的传输验证，文件内容和文字都收到，不拿它当手机与电脑之间的速度测试。两台真实设备之间的速度还取决于 Wi-Fi 信号、路由器、网卡和存储，先传一个小文件确认连通，再试自己的大文件。

重要文件也可以自己核对。在 Mac 上，分别对原文件和接收文件运行：

```bash
shasum -a 256 "sample.bin"
```

两个结果相同，就说明这两个文件的内容一致。

如果文件还要发给远方的人，可以继续用之前的 [FFmpeg 视频压缩方法](/blog/ffmpeg-video-compress)准备分享版；合同和扫描件则可以先用[本地 PDF 工具](/blog/free-local-pdf-tools)合并整理。LocalSend 负责把成品送到旁边的设备，需要保留历史版本的资料再交给 [restic 备份](/blog/restic-backup-restore)。

先拿一张图片试一次：打开两边的 LocalSend，选中设备，接收、打开。之后手机里的原片要挪到电脑，就多了一个顺手的入口。
