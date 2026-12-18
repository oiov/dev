---
{
  "title": "免费 SVG 图标，用 Lucide 给网页配一套顺手的按钮",
  "slug": "free-svg-icons-lucide",
  "description": "Lucide 的 SVG 图标可免费商用，下载后就能放进自己的网页。附可离线打开的示例包和真实效果图，把许可保留、颜色调整、大小设置与按钮的无障碍标签一起讲清。",
  "publishedAt": "2026-12-18T01:42:13.933Z",
  "updatedAt": "2026-12-18T02:11:23.000Z",
  "categories": ["工具分享", "建站"],
  "cover": "/article/free-svg-icons-lucide/images/cover.webp"
}
---

[Lucide](https://lucide.dev/icons/) 的 SVG 图标可以免费用于商业网站，下载后就能本地使用。把用到的图标和原始许可一起保存，搜索、下载、菜单、主题切换这些常见按钮就有了一套统一的样式。

我给它做了一页小示例：七个图标、一个下载链接、一个收藏按钮，再加右上角的主题切换。整页不依赖前端框架，也不需要加载 CDN 脚本。顺手试了一个很常见的问题：SVG 明明写着 `currentColor`，为什么放进网页后还是不跟着文字变色？

## 先拿这页示例试一下

下载 [Lucide 网页图标示例包](/article/free-svg-icons-lucide/lucide-demo.zip)，**完整解压后双击 `index.html`**。页面、图标和许可都在里面，断网也能打开。

![在 Chromium 中打开的 Lucide 本地图标示例：七个线性图标、下载与收藏按钮，下方对照内联 SVG 和 img 的颜色表现](/article/free-svg-icons-lucide/images/inline-vs-img.webp)

黄色链接会下载一个 SVG 文件；收藏按钮用来演示选中状态，刷新后重置。右上角的月亮按钮可以切换深浅主题。用键盘按 `Tab` 移到按钮上，再按 `Enter` 或空格，也能操作。

我在 macOS 的 Chromium 里验证了这些交互，并把 ZIP 重新解压，在浏览器禁用网络后从本地文件打开了一次。图标正常显示，收藏状态也能切换。桌面和 390 像素宽的手机布局都没有横向溢出。

这个包使用官方 **`lucide-static 1.94.0`** 的七个 SVG，原始图标文件合计 **2,863 字节**；完整 ZIP 是 **9,376 字节，约 9.2 KiB**，包含页面代码和许可。文件小，拿来拆开看也方便。

## 从官网选图标，把许可一起带走

打开[官方图标库](https://lucide.dev/icons/)，先搜你需要的动作。英文名通常比较好找，例如 `search`、`download`、`menu`、`heart`。点开图标后，可以用 **Copy SVG** 复制代码，粘贴到文本文件里，保存为 `download.svg`。

左侧还能调颜色、线宽和大小。准备让网页自己控制颜色的话，保留 `stroke="currentColor"`；想固定成某个颜色，再指定具体色值。

这里的免费包含商业使用。[Lucide 的完整许可](https://lucide.dev/license)采用 **ISC**，允许使用、复制、修改和分发，同时要求在副本中保留版权与许可声明。文件后半段还列出了继承自 Feather 的图标，以及对应的 **MIT 声明**。保存整份 `LICENSE` 最省事。

示例包把文件放成了这样：

```text
lucide-demo/
  index.html
  icons/
    search.svg
    download.svg
    heart.svg
    ...
  LICENSE.lucide.txt
  LICENSE.demo.txt
  README.txt
```

`LICENSE.lucide.txt` 是官方包里的完整图标许可，`LICENSE.demo.txt` 对应外围的示例代码。给客户交源文件、把 SVG 复制进网页，或者随开源项目分发时，都把图标许可一起保留。只留下文件头里那句 `ISC`，没有保存完整声明，就漏了内容。

## 把 SVG 直接放进下载链接

只用几个图标的静态网页，可以直接把 SVG 写进 HTML。下面这段就能得到一个带图标的下载链接，地址指向上面的完整示例包：

```html
<a class="action" href="/article/free-svg-icons-lucide/lucide-demo.zip" download>
  <svg
    xmlns="http://www.w3.org/2000/svg"
    width="20" height="20" viewBox="0 0 24 24"
    fill="none" stroke="currentColor" stroke-width="2"
    stroke-linecap="round" stroke-linejoin="round"
    aria-hidden="true" focusable="false"
  >
    <path d="M12 15V3" />
    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
    <path d="m7 10 5 5 5-5" />
  </svg>
  下载示例
</a>
```

图形数据来自 Lucide 的 `download` 图标，使用时随项目保存前面那份许可。样式可以从这一小段开始：

```css
.action {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  min-height: 44px;
  padding: 10px 16px;
  border: 2px solid currentColor;
  border-radius: 8px;
  color: #171313;
  background: #ffd84a;
  font: inherit;
  text-decoration: none;
}

.action svg {
  flex: none;
}

.action:focus-visible {
  outline: 3px solid #2b79ff;
  outline-offset: 4px;
}
```

`viewBox="0 0 24 24"` 规定图形的坐标范围，`width` 和 `height` 决定显示尺寸。放进按钮里，可以先试 20 或 24 像素，再按文字大小调整。保留原来的 `fill="none"`，线性图标就不会被统一填色的样式糊成一块。

## 颜色跟不跟文字走，看 SVG 放在哪里

`currentColor` 取当前元素的 CSS `color`。SVG 直接写在 HTML 里时，可以继承外层链接或按钮的文字颜色：

```css
.action {
  color: #b93821;
}
```

这时文字、边框和图标描边都会一起变色。切换主题，也可以沿用这个办法。

但把文件作为图片引用，情况就不同了：

```html
<a class="action" href="/article/free-svg-icons-lucide/lucide-demo.zip" download>
  <img src="/icons/download.svg" width="20" height="20" alt="" />
  下载示例
</a>
```

这里的 `/icons/download.svg` 需要放到你的网站公共目录中。**外部 SVG 作为 `<img>` 加载时，内部的 `currentColor` 不会继承外面链接的 `color`。**

上面截图最下方就是同一个 `search` 图标的实际对照：两个容器都设置了 `#b93821`，左边内联 SVG 的描边变成红褐色，右边 `<img>` 里的放大镜仍是黑色。

希望图标随按钮、悬停状态和深浅主题变色，就选内联 SVG；已经确定好颜色的独立图片，用 `<img>` 也很直接。图片旁已有“下载示例”这类文字时，`alt=""` 可以让读屏软件跳过重复的装饰图案。

## 纯图标按钮，把名字写在按钮上

搜索框旁边只有一个放大镜、右上角只有一个月亮时，看图能猜用途的人也许用得顺，读屏软件还需要一个能读出来的名字。

[Lucide 官方无障碍指南](https://lucide.dev/how-to/accessibility)建议优先提供可见文字；确实要做纯图标按钮，就给**按钮本身**提供名称，里面的图标继续作为装饰隐藏。例如：

```html
<button type="button" class="theme-button" aria-label="切换为深色主题">
  <svg
    xmlns="http://www.w3.org/2000/svg"
    width="24" height="24" viewBox="0 0 24 24"
    fill="none" stroke="currentColor" stroke-width="2"
    stroke-linecap="round" stroke-linejoin="round"
    aria-hidden="true" focusable="false"
  >
    <path d="M20.985 12.486a9 9 0 1 1-9.473-9.472c.405-.022.617.46.402.803a6 6 0 0 0 8.268 8.268c.344-.215.825-.004.803.401" />
  </svg>
</button>
```

这段是按钮和月亮图标的 HTML，主题切换逻辑在下载包的 `<script>` 里。切到深色以后，示例会把名称更新成“切换为浅色主题”，与下一次点击要做的事保持一致。

点击区域也要给够。图标本身是 24 像素，示例外层按钮做成 **48 × 48 像素**，并保留键盘焦点边框。我检查了 Chromium 的无障碍树，两个按钮分别有“切换为深色主题”和“收藏这个示例”的名称，收藏状态通过 `aria-pressed` 表达。这里验证的是浏览器暴露的名称和键盘操作，读屏软件的实际播报还需要在对应设备上检查。

## 用几个图标，就带走几个

[Lucide Static 文档](https://lucide.dev/guide/static/getting-started)提醒，完整的图标字体或整套 SVG sprite 会把大量图标一起带进页面。做一个只用七个图标的小站，复制这七份 SVG 就够了；已经有 React、Vue 等工程时，再按[官方包入口](https://lucide.dev/packages)选择对应组件包，导入实际用到的图标。

我会先把同一排按钮的图标尺寸、线宽和间距统一，再看哪些地方需要文字。下载和搜索容易认，业务里比较特别的动作，直接写清楚通常更省读者的时间。

想继续把这一页做成自己的网站，可以接上之前整理的[免费商用中文字体](/blog/free-commercial-chinese-fonts)，再按 [Workers 静态小工具的部署方法](/blog/cloudflare-workers-free-tool)放到公开地址。先换成自己的按钮文字，点一遍、按一遍 `Tab`，一套图标就真正用上了。

想给首屏或功能卡片配一枚立体图标，也可以试试我做的 [Iconce 图标生成器](/blog/iconce-icon-generator)：从原创素材开始换配色和材质，再把透明图片与 favicon 一起导出来。
