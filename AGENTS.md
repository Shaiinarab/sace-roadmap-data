# AGENTS.md — sace-roadmap-data

Static Persian (RTL) roadmap site about data literacy and SQL. GitHub Pages, no build step.

## Structure

- `track.json` — **source of truth**; pages and docs are generated from it.
- `index.html`, `stages.html` — generated. Regenerate, never hand-edit.
- `assets/` — shared pathway chrome copied from `sace-roadmap-ai`. The Pages workflow
  asserts `sace-pathway.css` and `sace-diag.js`. Never remove or rename.

## Regenerate

```bash
python3 ../../.openclaw/tmp/build-track.py --spec track.json --out . \
  --assets-from ../ai-roadmap --force
```

## Rules

- `assets/fonts.css` before `assets/sace-pathway.css`, always.
- Every dataset referenced must be free and licence-recorded. No scraped personal data.
- Charts must label axes; do not truncate a Y axis without marking it.
- No paid tool becomes a stage prerequisite.
