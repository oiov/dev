---
{
  "title": "IT-Tools 本地部署，把常用格式转换收进一个工具箱",
  "slug": "it-tools-local-toolbox",
  "description": "用免费的 IT-Tools 在本机搭一个开发者工具箱，实测 JSON 转 YAML、网址编码和时间戳转换。附源码构建步骤、断网刷新结果，以及静态部署时的路由和缓存处理。",
  "publishedAt": "2026-12-20T08:09:20.000Z",
  "categories": ["工具分享", "建站"],
  "cover": "/article/it-tools-local-toolbox/images/cover.webp"
}
---

IT-Tools 可以免费放在自己的电脑上，把 JSON 转 YAML、网址编码、时间戳转换这些零碎工作收在同一个页面里。构建和下载依赖需要联网，下面这几项转换在浏览器里完成，缓存就绪后断网刷新也能继续用。

写配置、查日志的时候，经常只想临时转一小段数据。每次重新搜一个网站，反而比转换本身还费事。我更喜欢把常用的几项放进一个工具箱，固定收藏一个地址。

## 先试在线版，本机运行也不需要 Docker

官方在线版在 [it-tools.tech](https://it-tools.tech/)，可以直接打开试。源码在 [CorentinTh/it-tools](https://github.com/CorentinTh/it-tools)，使用 [GPLv3 许可](https://github.com/CorentinTh/it-tools/blob/d505845f918e946ec300af7b36efc107e2f66e9e/LICENSE)。自己获取源码并运行，无需注册、绑卡，也没有限时领取步骤。使用已有电脑不必另租机器，放到 VPS 上的托管和域名费用另算。

项目首页给了 Docker 命令，不过它的成品是一套静态文件：官方 Dockerfile 也是先构建 `dist`，再交给 Nginx 提供网页。只想在自己的电脑上用，可以直接从源码构建。

这次我在 macOS 上用 Node.js `24.15.0`、pnpm `9.11.0` 跑通了下面的流程。命令按 macOS、Linux 常用 Shell 写；Windows 可以在 WSL 里使用。

```bash
git clone https://github.com/CorentinTh/it-tools.git
cd it-tools
git checkout d505845f918e946ec300af7b36efc107e2f66e9e

npx --yes pnpm@9.11.0 install --frozen-lockfile
VITE_TRACKER_ENABLED=false VITE_VERCEL_ENV=production \
  npx --yes pnpm@9.11.0 build

./node_modules/.bin/vite preview \
  --host 127.0.0.1 --port 5050 --strictPort
```

打开 `http://127.0.0.1:5050` 就能用。终端先保持运行，按 `Ctrl+C` 会停止本地服务。以后再启动时，进入项目目录执行最后两行即可，使用的是已安装在本机的 Vite。

这里固定了本次跑通的源码提交和项目声明的 pnpm 版本，方便得到同一套页面。`VITE_TRACKER_ENABLED=false` 在构建时关闭项目里的可选 Plausible 统计；`VITE_VERCEL_ENV=production` 选择生产环境配置，不需要 Vercel 账号。

`127.0.0.1` 只供当前电脑访问。这个地址适合先给自己用，手机打开自己的 `127.0.0.1` 不会连到电脑。想让其他设备访问，再把构建结果交给局域网或自己的静态网站服务。

## JSON 转 YAML，顺手看一眼数据类型

进入 **JSON to YAML converter**，或者直接打开本地的 `/json-to-yaml-converter`。把这段虚构配置粘进去：

```json
{
  "name": "我的工具箱",
  "port": 8080,
  "enabled": true,
  "tags": ["dev", "local"],
  "code": "0012"
}
```

下面立即出现 YAML：

```yaml
name: 我的工具箱
port: 8080
enabled: true
tags:
  - dev
  - local
code: "0012"
```

![本地 IT-Tools 将包含中文、数字、布尔值、数组和带前导零字符串的 JSON 转成 YAML](/article/it-tools-local-toolbox/images/json-yaml.webp)

`port` 仍然是数字，`enabled` 仍然是布尔值，`code` 则保留为带引号的字符串。我把结果再粘进 **YAML to JSON converter**，还原后的对象与输入一致，`0012` 的前导零也在。

如果把 `true` 少写一个字母，变成 `tru`，页面会提示 `Provided JSON is not valid.`，转换结果清空。复制结果前瞄一眼错误提示，比把空配置贴回项目再找原因省事。

这个转换器[使用 JSON5 解析输入](https://github.com/CorentinTh/it-tools/blob/d505845f918e946ec300af7b36efc107e2f66e9e/src/tools/json-to-yaml-converter/json-to-yaml.vue)，因此也能接受部分标准 JSON 之外的写法。它适合做格式转换；交付 `.json` 文件时，仍要用项目自己的严格 JSON 校验。

## 网址编码，分清空格和加号

打开 **Encode/decode URL-formatted strings**，本地路径是 `/url-encoder`。在编码框里输入：

```text
开发 工具+?
```

结果是：

```text
%E5%BC%80%E5%8F%91%20%E5%B7%A5%E5%85%B7%2B%3F
```

把结果放进解码框，又会得到原来的中文、空格、加号和问号。临时检查一个查询参数时，这个页面就够用了。

这个工具[调用的是 `encodeURIComponent` 和 `decodeURIComponent`](https://github.com/CorentinTh/it-tools/blob/d505845f918e946ec300af7b36efc107e2f66e9e/src/tools/url-encoder/url-encoder.vue)。编码时适合放单个参数值，完整网址的冒号、斜杠也会被编码。

还有一个容易看错的结果：`hello+world%20test` 解码后是 `hello+world test`，加号原样保留。HTML 表单的查询串常用 `+` 表示空格，这个页面不会替你做那层表单解析。排查请求时，先确认手里拿的是参数值，还是整段表单查询串。

## 时间转换，先确认秒还是毫秒

**Date-time converter** 在 `/date-converter`。它会尝试识别输入格式，也允许在右侧下拉框手动选择。

这两份输入指向同一时刻：

| 输入 | 对应格式 |
| --- | --- |
| `1704067200` | Unix timestamp，秒 |
| `1704067200000` | Timestamp，毫秒 |

两次转换的 **UTC format** 都是：

```text
Mon, 01 Jan 2024 00:00:00 GMT
```

浏览器在北京时间时，ISO 8601 一栏显示 `2024-01-01T08:00:00+08:00`。本地日期跟随浏览器时区，核对服务器日志时可以先看 UTC 那一栏，少心算一次时差。

如果你只需要时间戳一个功能，也可以用之前那份[Cloudflare Workers 时间戳转换页](/blog/cloudflare-workers-free-tool)：两个文件，界面和逻辑都可以自己改。IT-Tools 更适合想把多种转换放在一起的人。

## 断网能用到哪一步，自己刷新一次

我在本地生产构建中等 Service Worker 缓存就绪后，把测试页的网络切到离线，再分别刷新 JSON 转 YAML、网址编码和时间转换页面。三项都能继续输入并得到结果，JSON 转换回原对象也通过了。这几项的计算不依赖转换接口。

离线缓存有具体范围。此次默认构建明确提示，`mac-address-lookup` 和 `text-diff` 两个较大的模块没有进入预缓存。因此，准备离线使用的功能，先在断网状态下逐个打开、刷新试一次。

如果只是外网断了，本机静态服务仍在运行，就可以继续从本机读取 `dist` 中的文件；如果连本地服务也关掉，页面能否重新打开就取决于浏览器缓存。清除站点数据、换浏览器或使用新的地址后，需要重新加载资源。

我会保留构建目录和本地启动方式，把常用页面加进书签。只靠“之前打开过一次”来判断整套工具都能离线用，容易漏掉还没缓存的模块。

## 放到自己的静态服务器，记得接住子路径

本机使用可以停在上一步。要放到 NAS 或已有服务器上，复制的是构建生成的 `dist` 内容，访问者只需要浏览器，服务器不必一直跑 Node.js 构建进程。

IT-Tools 用浏览器路由管理 `/url-encoder` 这样的路径。静态服务器收到这些地址时，要回到 `index.html`，再让前端打开对应工具。[项目自带的 Nginx 配置](https://github.com/CorentinTh/it-tools/blob/d505845f918e946ec300af7b36efc107e2f66e9e/nginx.conf)使用了这条规则：

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

首页正常，点进工具也正常，刷新工具页却出现 404，先检查这条回退规则。这份配置对应域名根路径，部署到 `/tools/` 这样的子目录还要另外处理构建基路径和服务端路径。

`dist/index.html` 也按网站路径加载脚本，保留本地 HTTP 服务来打开，直接双击文件不能替代上面的运行方式。以后更新版本，重新安装对应锁文件的依赖、构建并替换静态文件；页面仍停在旧版时，再检查 Service Worker 的更新状态。

先收藏最常用的三个入口就行。下次改配置、对请求参数或查日志，打开同一个工具箱就能接着做。其他日常工具，我也放在了[工具网站整理](/blog/share-tools)里。
