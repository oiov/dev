---
{
  "title": "扫描 PDF 也能搜字：用 OCRmyPDF 补上文字层",
  "slug": "ocrmypdf-searchable-pdf",
  "description": "用 OCRmyPDF 在本机给扫描 PDF 加上中文文字层，让资料可以搜索和复制。附可下载样张、识别错字对照，以及语言包、混合页面和已有 OCR 的处理办法。",
  "publishedAt": "2026-12-15T01:48:49.786Z",
  "categories": ["工具分享"],
  "cover": "/article/ocrmypdf-searchable-pdf/images/cover.webp",
  "faq": [
    {
      "question": "OCR 完成后，扫描表格能直接变成可编辑的 Excel 吗？",
      "answer": "OCRmyPDF 输出的是带文字层的 PDF，可以搜索、选择和复制识别出的文字。表格的单元格、公式和跨行关系需要另外提取与核对，不能把文字层当成已经还原好的 Excel 表格。"
    },
    {
      "question": "带数字签名的合同可以直接做 OCR 吗？",
      "answer": "OCRmyPDF 默认拒绝修改带数字签名的 PDF，因为加文字层会改变文件并使原签名失效。保留已签署原件，需要检索时另准备工作副本。扫描图里的手写签名与 PDF 的加密数字签名是两回事。"
    }
  ]
}
---

OCRmyPDF 能在本机给扫描 PDF 加一层可搜索的文字。识别中文时，先装好语言包，再指定 `-l chi_sim+eng`，就能把资料从“只能看图”变成“可以搜字、选字和复制”。

我喜欢这个做法的一点是，阅读时仍然看原来的扫描页面，查找时用新增的文字层。按下面这套本地 Tesseract 命令处理，文档不需要上传，也没有账号或按页收费。[OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) 本身采用 MPL-2.0 开源许可。

这次用一张自制的中英混排样张试了试：处理后搜得到“加密、恢复、备份”，任务编号和金额也能提取出来；同时出现了两处中文识别错误，正好看看这层文字能帮上什么忙。

## 先把中文语言包装好

macOS 已经有 Homebrew 的话，安装命令是：

```bash
brew install ocrmypdf tesseract-lang poppler
```

`ocrmypdf` 负责处理 PDF，`tesseract-lang` 补上中文等语言包，`poppler` 提供后面检查文字用的 `pdftotext`。Homebrew 的基础 Tesseract 包默认不带简体中文，单装 OCRmyPDF 后直接加 `-l chi_sim`，会卡在缺语言数据这里。

Debian / Ubuntu 可以按[官方安装文档](https://ocrmypdf.readthedocs.io/en/stable/installation.html)和[语言包说明](https://ocrmypdf.readthedocs.io/en/stable/languages.html)安装：

```bash
sudo apt update
sudo apt install ocrmypdf tesseract-ocr-chi-sim tesseract-ocr-eng poppler-utils
```

Windows 可以在 WSL 的 Ubuntu 里走这条路线。系统仓库的 OCRmyPDF 版本会有差异，先确认实际用到的版本与语言：

```bash
ocrmypdf --version
tesseract --list-langs
```

语言列表里要看到 `chi_sim` 和 `eng`。繁体中文对应 `chi_tra`，需要另外安装对应语言包。Tesseract 不会自动判断你要识别哪种语言，中文资料要把 `-l` 写出来。

我下面的结果来自 macOS Apple Silicon，OCRmyPDF **17.15.1**、Tesseract **5.5.0**，中文数据使用官方 `tessdata_fast` 的 `4.1.0` 版本。本次把 Python 工具装在临时虚拟环境中，并单独准备了中文语言数据；上面的包管理器命令是给日常安装用的入口。

## 给一份扫描 PDF 加文字层

可以先下载这份[纯图片扫描样张](/article/ocrmypdf-searchable-pdf/samples/scanned.pdf)。它由自制测试页以 300 DPI 渲染后封装，里面没有私人资料，也没有现成的文字层。

把终端切到文件所在目录，执行：

```bash
ocrmypdf -l chi_sim+eng \
  --output-type pdf \
  --optimize 0 \
  --sidecar recognized.txt \
  scanned.pdf searchable.pdf
```

跑完会多出两个文件：`searchable.pdf` 是带文字层的 PDF，`recognized.txt` 是本次 OCR 识别出的纯文本。这里保留 `scanned.pdf` 原件，用另一个名字放结果。

这几个选项各自负责一件事：

| 选项 | 在这里的用途 |
| --- | --- |
| `-l chi_sim+eng` | 按简体中文和英文识别 |
| `--output-type pdf` | 输出普通 PDF，减少额外的归档格式转换 |
| `--optimize 0` | 关闭图片优化，先检查识别结果与原页面 |
| `--sidecar recognized.txt` | 另存本次识别出的文字 |

这组参数适合先做一份尽量少改页面的结果。默认输出类型和 PDF/A 转换的行为随版本有变化，明确指定普通 PDF，比较起来更直接；具体选项见[官方用法](https://ocrmypdf.readthedocs.io/en/stable/cookbook.html)。

打开 `searchable.pdf`，用阅读器的查找功能搜“恢复”，再选一段复制到文本编辑器里。也可以下载[这次处理后的 PDF](/article/ocrmypdf-searchable-pdf/samples/searchable.pdf)直接对照。

## 这张样本识别成了什么

我先后用 `pdftotext` 提取两份文件的文字：

```bash
pdftotext -layout scanned.pdf before.txt
pdftotext -layout searchable.pdf after.txt
```

处理前的 `before.txt` 没有正文，只有换页符。处理后的 `after.txt` 能读出中文、英文、日期和编号：

| 检查项 | 实际结果 |
| --- | --- |
| 搜索“加密、恢复、备份” | 三个词都能提取到 |
| 任务编号 | `OIOV-OCR-2026-1215` 完整保留 |
| 金额数字 | `128.50` 提取正确 |
| 文件大小 | 285,008 → 299,169 字节 |
| 页面外观 | 用 Poppler 以 120 DPI 渲染，前后像素一致 |

[![自制扫描页与 pdftotext 实际输出对照，能看到中文识别中的错字](/article/ocrmypdf-searchable-pdf/images/sample-and-text.webp)](/article/ocrmypdf-searchable-pdf/images/sample-and-text.webp)

左边是 PDF 的页面渲染，右边是实际提取结果，点图可以放大。原文“项目文件**先**加密”被识别成了“项目文件**移**加密”，“重要金额”变成了“重要**人**金额”。这些错字在隐藏文字层里，翻看原页面时看不出来。

所以我会先用它给资料补搜索入口，查到对应页面后再看原图。涉及金额、日期、编号和要引用的原句，复制出来以后对照一次。这份清晰排版样张也会出错，手写、印章遮挡、折痕和拍糊的资料更需要逐项检查。

文件多了约 13.8 KiB，增加的是文字、字体与相关结构。OCR 的主要收益在于找得到内容；想继续压体积，可以接着看[本地 PDF 合并、拆分与压缩](/blog/free-local-pdf-tools)，压缩后再搜一次关键词、放大看一眼小字。

## 已经有文字的 PDF，先看文字在哪一页

直接把刚生成的 `searchable.pdf` 再跑一遍，OCRmyPDF 会报 `page already has text`。我这次得到的退出码是 **6**，它发现页面已经有文字后停止了处理。

如果一份文件里有些页是正常的电子文档，有些页是扫描图，可以加 `--skip-text`：

```bash
ocrmypdf -l chi_sim+eng \
  --skip-text --output-type pdf --optimize 0 \
  mixed.pdf mixed-searchable.pdf
```

我把一页含 `EXISTING-DIGITAL-TEXT` 的电子文档和扫描样张合在一起试了试。结果仍然是两页，第一页的原文字保留，第二页补上了 OCR。

**`--skip-text` 按整页跳过。** 我又给扫描样张加了一行电子页脚 `DIGITAL-FOOTER`，再用这个选项处理，整页扫描内容都被跳过了，最后只能提取到那一行页脚。扫描图上叠着页码、水印或少量电子文字时，尤其要检查有没有漏识别。

如果文件原来就有一层识别不好的 OCR，按[官方说明](https://ocrmypdf.readthedocs.io/en/stable/cookbook.html#redo-existing-ocr)，可以用 `--redo-ocr` 替换能够识别出来的隐藏文字层：

```bash
ocrmypdf -l chi_sim+eng \
  --redo-ocr --output-type pdf --optimize 0 \
  old-ocr.pdf redone.pdf
```

这次对已经生成的结果重做 OCR 成功，文字仍然能提取。`--force-ocr` 则会把页面内容栅格化后重新识别，原有矢量文字和图形也会变成图片；碰到已有文字的提示时，先判断是要跳过、重做隐藏 OCR，还是确实需要整页重建。

OCRmyPDF 17 也可以用 `--mode skip`、`--mode redo` 表达前两种操作，旧的参数仍作为别名保留。

## 导出整份文字，要从最终 PDF 提取

`--sidecar` 保存的是**本轮 OCR 新识别出的文字**。刚才那份两页混合文件的 sidecar 里就没有第一页原有的 `EXISTING-DIGITAL-TEXT`。

如果准备把文档交给全文搜索工具，或者先提取出来做笔记，从最终 PDF 导出：

```bash
pdftotext -layout mixed-searchable.pdf full-text.txt
```

这样原来的电子文字和新增 OCR 都会进入文本。`-layout` 会尝试保留阅读布局，表格、分栏和空格仍要检查。

扫描页面本身歪斜时，可以按[图像处理说明](https://ocrmypdf.readthedocs.io/en/stable/cookbook.html#image-processing)选择 `--deskew` 做小角度纠偏，横躺或倒置的页面用 `--rotate-pages` 判断方向。它们会引入额外处理，先拿几页副本试，确认页边、小字和插图都还在，再处理整份资料。

我会把原件、带文字层的 PDF 和核对过的文本分开放。重要资料可以再做一份[有历史快照的备份](/blog/restic-backup-restore)。下次找某个词，先搜索定位到页面，再回原图读上下文，就省掉了逐页翻的功夫。
