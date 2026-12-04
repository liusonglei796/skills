---
name: docx
description: "Create, read, or edit Word documents (.docx/.dotx), fill coursework or lab report Word templates (课设/实验报告模板), or work with Word tracked changes and comments."
license: Proprietary. LICENSE.txt has complete terms
---

# DOCX Creation, Editing, and Analysis

A `.docx` is a ZIP archive of XML files. Choose the path by task:

| Task | Approach |
|---|---|
| **Create** a new `.docx` | Write a `docx` (npm) script — see gotchas below |
| **Edit** an existing `.docx` / `.dotx` | `unzip` → edit `word/document.xml` → `zip` (`docx-js` cannot open existing files) |
| **Read** content | `pandoc -t markdown file.docx` (fallback: Python `zipfile` + `xml.etree.ElementTree` on `word/document.xml`) |
| **Fill a Chinese coursework / lab report template** (课设/实验报告/带批注模板) | Read [`references/academic-template.md`](references/academic-template.md) first, then use the XML edit workflow below |
| **Redline (tracked changes) or add/edit comments** | Read [`references/redlining-and-comments.md`](references/redlining-and-comments.md) |

> All `scripts/...` paths below are relative to this skill's directory.

## Editing Existing Documents

Convert legacy `.doc` files first: `python scripts/office/soffice.py --headless --convert-to docx file.doc`.

```bash
unzip -q doc.docx -d unpacked/
find unpacked -type l -delete                     # strip symlinks — external docx is untrusted
python scripts/merge_runs.py unpacked/            # coalesce fragmented <w:r> runs so text is searchable
# Edit unpacked/word/document.xml in place — preserve original formatting (do not pretty-print)
(cd unpacked && rm -f ../out.docx && zip -Xr ../out.docx .)
python scripts/office/validate.py out.docx --original doc.docx   # XSD + relationship checks; --auto-repair fixes common issues
```

Word splits visible phrases across many `<w:r>` runs (revision IDs, spell-check markers). `merge_runs.py` merges adjacent identically-formatted runs without changing rendering, and also works directly on a `.docx` (`python scripts/merge_runs.py doc.docx -o merged.docx`).

## Creating with `docx-js` — Gotchas

Check whether `docx` is installed (`node -e "require('docx')"`) before running `npm install docx`. Key `docx-js` pitfalls:

- **Page size defaults to A4.** For US Letter set `page: { size: { width: 12240, height: 15840 } }` (DXA; 1440 = 1″).
- **Landscape:** pass portrait dimensions with `orientation: PageOrientation.LANDSCAPE` (`docx-js` swaps width/height internally).
- **Dual table widths:** set `columnWidths` on the table AND `width` on every cell in `WidthType.DXA` (`PERCENTAGE` breaks in Google Docs); column widths must sum to the table width.
- **Table shading:** use `ShadingType.CLEAR` (avoid `SOLID`, which renders black).
- **Lists:** configure `numbering` with `LevelFormat.BULLET` instead of inserting literal `•`.
- **`ImageRun` requires `type`** (`"png"`, `"jpg"`, …).
- **Wrap `PageBreak` inside a `Paragraph`.**
- **Use separate `Paragraph` elements** instead of `\n`.
- **TOC:** use built-in `HeadingLevel.*`, or set `outlineLevel` on custom heading styles.
- **Horizontal rules:** use a paragraph bottom border instead of a table.
- **Dot-leader / right-aligned same-line text:** use `PositionalTab` (`alignment: PositionalTabAlignment.RIGHT`, `leader: PositionalTabLeader.DOT`) inside a `TextRun`.

## Verify Before Delivery

Complete both structural and visual checks on every produced or edited `.docx`:

1. **Structural validation**: `python scripts/office/validate.py out.docx --original doc.docx` exits with zero errors (omit `--original` for brand-new documents).
2. **Visual inspection**: render pages and inspect the images for clipping, broken tables, overflow, or stray blank pages:
   ```bash
   python scripts/office/soffice.py --headless --convert-to pdf out.docx
   pdftoppm -jpeg -r 100 out.pdf page
   ls page-*.jpg   # inspect rendered pages with your image-reading tool
   ```
   `pdftoppm` zero-pads page numbers to the width of the page count (`page-01.jpg`…`page-12.jpg`).

## Dependencies

- **Required for scripts**: `python`
- **Optional by branch**: `node` + `docx` (npm, creating from scratch) · `pandoc` (markdown reading) · LibreOffice `soffice` + `pdftoppm` (PDF/image visual checks)
