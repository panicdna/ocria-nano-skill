# ocria-nano-skill

Claude Code plugin that adds a `liteparse-pdf` skill: convert PDFs (including scanned PDFs, via the
`ocria-nano` OCR model) to Markdown or JSON with the [`liteparse`](https://pypi.org/project/liteparse/) CLI (`lit`).

## Install

```text
/plugin marketplace add panicdna/ocria-nano-skill
/plugin install ocria-nano-skill@ocria-nano-skill
```

Behind a firewall that blocks GitHub HTTPS, add the marketplace by SSH URL instead:
`/plugin marketplace add git@github.com:panicdna/ocria-nano-skill.git`.

The skill installs `liteparse` and downloads the OCR model (about 60-75 MB) on first use:

```bash
pip install liteparse
lit models pull ocria-nano
```

## What the skill does

- `lit parse doc.pdf --format markdown -o out.md` / `--format json`
- `lit batch-parse ./in ./out --format markdown`
- `--no-ocr` for PDFs that already have a text layer (milliseconds per file, no model needed)
- Python usage through `LiteParse(ocr_backend="ocria-nano", ...)`

## Measured behavior

| Case | Result |
| --- | --- |
| Text PDF, 30-70 pages | 2-7 s per paper |
| Synthetic scan (blur, 1.2° skew, noise), English paper | 99.5% match to the text layer, ~0.6 s/page |
| Synthetic scan, Korean-heavy document | 95.4% match, Korean spacing may be lost |

Known limits: charts can be converted into fake tables of axis ticks, figures are referenced but not saved,
math is mostly plain text, and accented letters can be split. See the skill for details.

## Licenses

This repository bundles **no model weights and no `liteparse` code**; the skill only tells Claude how to
install and run them. Each piece keeps its own license:

| Component | License | Notes |
| --- | --- | --- |
| This plugin (skill text, manifests) | not yet specified | no `LICENSE` file for the plugin itself |
| `ocria-nano` model (OCRia-nano-1, LlamaIndex, Inc.) | OCRia-nano-1 Model License (modified OpenRAIL-M), **not open source** | full text in [`licenses/OCRia-nano-1-LICENSE.txt`](licenses/OCRia-nano-1-LICENSE.txt) |
| `liteparse` | Apache License 2.0 | https://github.com/run-llama/liteparse |
| ONNX Runtime | MIT | downloaded together with the model |

> **Commercial-use restriction (OCRia-nano-1, Attachment A §2).** Use of the model or its output is not permitted
> if you, your employer, or the entity you are affiliated with had more than US$2,000,000 gross revenue in the prior
> year, or has raised more than US$2,000,000 in equity or debt funding, **unless your use is limited to personal use or
> Research Purposes**. It is also not permitted as part of a Competing Service (document parsing / OCR) regardless of
> size. Read the full license before using `ocria-nano` for work. For broader use, contact LlamaIndex
> (https://www.llamaindex.ai/contact). If the license does not allow your use, run with `--no-ocr` for text-layer
> PDFs or `--ocr-backend tesseract` instead.

Model source: https://huggingface.co/llamaindex/OCRia-nano-1

## Layout

```text
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   single-plugin marketplace (source: ./)
skills/liteparse-pdf/SKILL.md     the skill
licenses/OCRia-nano-1-LICENSE.txt verbatim model license (third-party notice)
```
