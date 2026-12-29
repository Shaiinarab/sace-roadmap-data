# AGENTS.md — sace-roadmap-data

Static Persian RTL learning path for data literacy, SQL and introductory data engineering. GitHub Pages deploys the committed static files.

## Source and generated files

- track.json is the structured source for stages, quizzes, outputs, sources and next-step links.
- index.html and stages.html are generated presentation artifacts.
- The previous regeneration command referenced ../../.openclaw/tmp/build-track.py, a workspace-only file that is not included in this repository. There is currently no repository-local generator or scripts/ directory. A clean clone cannot reproduce the HTML from track.json alone.
- Until a repository-local generator is added, do not change track.json and assume the public HTML has changed. Any approved curriculum edit must keep track.json, index.html and stages.html synchronized and explicitly record how the generated pages were produced.
- The generator-reproducibility task in wants/ tracks restoring a clean-clone build. Do not claim reproducible generation before that task is implemented and tested.

## Runtime and assets

- Static HTML, CSS and vanilla JavaScript; GitHub Pages copies files without a compile step.
- No Go, TypeScript or htmx layer is required for the current site. Do not add a backend or framework just to standardize technology across other SACE repositories.
- assets/ contains shared SACE pathway styles and the diagnostic engine, originally copied from sace-roadmap-ai. Compare against that source before changing shared assets.
- Preserve the order of fonts.css before sace-pathway.css.
- Keep the pages useful without third-party CDNs or paid cloud services.

## Curriculum and evidence rules

- Every dataset must have a source, a checked license and attribution instructions. Do not label every Our World in Data dataset CC BY 4.0; licensing is dataset-specific.
- No scraped personal data or confidential student data.
- A chart must label units, source and time range. Bar-chart baselines and line-chart scales require different reasoning; do not impose one rule on all chart types.
- No paid or KYC-only tool becomes a stage prerequisite. Prefer local SQLite, DuckDB, Python and open datasets.
- Distinguish a free course from free cloud compute, certification or hosted services.
- Do not claim that a one-question-per-stage self-check proves mastery. It is an orientation tool unless it has been validated as an assessment.

## Wants workflow

Before working on a wants item, read this file, README.md, AI-LEARNING.md and wants/README.md. Claim one open item, write only to its declared target_path, cite primary sources with URLs and access dates, and mark unverified access/cost as OPEN. Update wants.json and wants/README.md only after acceptance criteria are met.
