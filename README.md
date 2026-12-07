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

## Layout

```text
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   single-plugin marketplace (source: ./)
skills/liteparse-pdf/SKILL.md     the skill
```
