---
{
  "title": "Make scanned PDFs searchable locally with OCRmyPDF",
  "slug": "ocrmypdf-searchable-pdf",
  "description": "Add a searchable Chinese and English text layer to a scanned PDF with OCRmyPDF. Includes downloadable samples, real recognition errors, mixed-page handling, and complete text extraction.",
  "publishedAt": "2026-12-15T01:48:49.786Z",
  "categories": ["Developer Tools"],
  "cover": "/article/ocrmypdf-searchable-pdf/images/cover.webp",
  "faq": [
    {
      "question": "Does OCR turn a scanned table into an editable Excel spreadsheet?",
      "answer": "OCRmyPDF produces a PDF with searchable, selectable text. It does not reconstruct spreadsheet cells, formulas, or merged rows. Extracting a table into Excel requires another step and a check against the original page."
    },
    {
      "question": "Can I OCR a digitally signed contract without affecting its signature?",
      "answer": "Adding a text layer changes the file and invalidates its digital signature, so OCRmyPDF refuses signed PDFs by default. Keep the signed original and prepare a separate working copy for search. A scanned image of a handwritten signature is different from a cryptographic PDF signature."
    }
  ]
}
---

OCRmyPDF adds a searchable text layer to a scanned PDF on your own computer. For Chinese and English documents, install the language data and select `-l chi_sim+eng`. You keep reading the scanned page while search and copy use the added text layer.

The local Tesseract workflow below needs no account or document upload and has no per-page charge. [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) is open source under MPL-2.0.

I tested it with a synthetic page containing Chinese, English, a date, a reference number, and an amount. The output was searchable, but it also contained two Chinese recognition errors. Those errors are useful when deciding how much to trust the extracted text.

## Install the tool and the language data

On a Mac with Homebrew:

```bash
brew install ocrmypdf tesseract-lang poppler
```

`tesseract-lang` adds Chinese and other language data. The basic Homebrew Tesseract package does not include Simplified Chinese. Poppler provides `pdftotext`, which we will use to inspect the result.

For Debian or Ubuntu, the [installation guide](https://ocrmypdf.readthedocs.io/en/stable/installation.html) and [language-pack guide](https://ocrmypdf.readthedocs.io/en/stable/languages.html) provide the corresponding packages:

```bash
sudo apt update
sudo apt install ocrmypdf tesseract-ocr-chi-sim tesseract-ocr-eng poppler-utils
```

On Windows, Ubuntu in WSL is another supported installation route. Distribution packages can contain older versions, so check the version and available languages:

```bash
ocrmypdf --version
tesseract --list-langs
```

The language list should include `chi_sim` and `eng`. Traditional Chinese uses `chi_tra` and needs its own data. Tesseract does not automatically detect the document language; set `-l` for Chinese input.

My experiment ran on an Apple Silicon Mac with **OCRmyPDF 17.15.1**, **Tesseract 5.5.0**, and the official Chinese `tessdata_fast` data from **4.1.0**. I installed the Python tools in a temporary virtual environment and provided language data separately. The package-manager commands above are the regular installation routes.

## Add a text layer to a scanned PDF

Download the [image-only sample PDF](/article/ocrmypdf-searchable-pdf/samples/scanned.pdf) to try the command. It contains a synthetic page rendered at 300 DPI, with no personal information or existing text layer.

In the directory containing the file, run:

```bash
ocrmypdf -l chi_sim+eng \
  --output-type pdf \
  --optimize 0 \
  --sidecar recognized.txt \
  scanned.pdf searchable.pdf
```

The command leaves the original in place and creates `searchable.pdf` plus a text file, `recognized.txt`.

| Option | Purpose in this example |
| --- | --- |
| `-l chi_sim+eng` | Recognize Simplified Chinese and English |
| `--output-type pdf` | Produce a regular PDF, avoiding extra archival-format conversion |
| `--optimize 0` | Disable image optimization while checking the result |
| `--sidecar recognized.txt` | Save text recognized during this OCR run |

These settings make the first comparison easier by minimizing extra processing. Default output and PDF/A behavior have changed across versions; the [official cookbook](https://ocrmypdf.readthedocs.io/en/stable/cookbook.html) explains the available choices.

Open the result in a PDF reader, search for `恢复`, and copy a paragraph into a text editor. You can also download [my processed PDF](/article/ocrmypdf-searchable-pdf/samples/searchable.pdf) for comparison.

## What the sample actually produced

I extracted text from the input and output with Poppler:

```bash
pdftotext -layout scanned.pdf before.txt
pdftotext -layout searchable.pdf after.txt
```

The input produced only a page-break character. The output contained Chinese and English text, the date, and the reference number.

| Check | Observed result |
| --- | --- |
| Chinese search terms | `加密`, `恢复`, and `备份` were present |
| Reference number | `OIOV-OCR-2026-1215` was intact |
| Amount | The digits `128.50` were correct |
| File size | 285,008 → 299,169 bytes |
| Page appearance | Identical pixels when rendered with Poppler at 120 DPI |

[![The synthetic scanned page next to its actual pdftotext output, including Chinese recognition errors](/article/ocrmypdf-searchable-pdf/images/sample-and-text.webp)](/article/ocrmypdf-searchable-pdf/images/sample-and-text.webp)

The left panel shows the rendered PDF page; the right panel contains the actual extracted text. Open the image for a larger view. Tesseract read `先` as `移` in one sentence and inserted an extra `人` before the amount label. These errors live in the hidden text layer, so the visible scanned page still looks correct.

I would use this output to find a page, then read the original image for the exact wording. Check amounts, dates, identifiers, and quoted passages against the page before using them. Even this clean, typeset sample contained errors; handwriting, stamps, folds, and blur need closer review.

The output grew by about 13.8 KiB. This step adds text and related PDF structures. If you also need smaller files, continue with the [local PDF merge, split, and compression guide](/en/blog/free-local-pdf-tools), then check search and small print again after compression.

## Existing text changes how pages are processed

Running OCR again on `searchable.pdf` without a mode option stopped with `page already has text` and exit code **6** in my test.

For a document with separate digital-text pages and scanned pages, use `--skip-text`:

```bash
ocrmypdf -l chi_sim+eng \
  --skip-text --output-type pdf --optimize 0 \
  mixed.pdf mixed-searchable.pdf
```

I combined a digital page containing `EXISTING-DIGITAL-TEXT` with the scanned sample. The result still had two pages: the original digital text remained, and the scanned page gained OCR.

**`--skip-text` skips an entire page that already contains text.** I also added a digital footer, `DIGITAL-FOOTER`, to the scanned page. With this option, OCR skipped the whole page, leaving only that footer extractable. Check for missed content when a scanned page already contains an electronic page number, watermark, or short text label.

For a PDF with a poor existing OCR layer, the [documented redo operation](https://ocrmypdf.readthedocs.io/en/stable/cookbook.html#redo-existing-ocr) replaces hidden OCR text that the tool can identify:

```bash
ocrmypdf -l chi_sim+eng \
  --redo-ocr --output-type pdf --optimize 0 \
  old-ocr.pdf redone.pdf
```

Redoing OCR on my searchable sample succeeded and left its text extractable. `--force-ocr` has a different effect: it rasterizes page content before recognition, including existing vector text and graphics. Choose the operation according to what is already in the file.

OCRmyPDF 17 also accepts `--mode skip` and `--mode redo`; the older flags remain aliases.

## Extract the complete document from the final PDF

A sidecar contains **text recognized during the current OCR run**. In the two-page mixed document, the sidecar did not include the original `EXISTING-DIGITAL-TEXT` page.

For a complete text export, extract from the final PDF:

```bash
pdftotext -layout mixed-searchable.pdf full-text.txt
```

That includes both the original digital text and added OCR. `-layout` attempts to retain the reading layout, but columns, spacing, and tables still need inspection.

For crooked scans, the [image-processing options](https://ocrmypdf.readthedocs.io/en/stable/cookbook.html#image-processing) include `--deskew` for small skew angles and `--rotate-pages` for sideways or upside-down pages. Try a few copied pages first and inspect the edges, small text, and illustrations before processing the full document.

Keep the original, searchable PDF, and checked text export as separate files. For important material, a [backup with historical snapshots](/en/blog/restic-backup-restore) gives you another recovery point. Next time you need a phrase, search for the page and read its original context.
