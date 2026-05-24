# TipSplit — Tip Calculator & Bill Splitter

A single-page web app that splits a bill with tip across any number of people. Updates live as you type — no calculate button.

## Run locally

```bash
# No install needed — just open the file
open index.html

# Or serve with Python
python3 -m http.server 8080
# Visit http://localhost:8080
```

## Features

- Live calculation — updates on every keystroke
- Tip presets: 5% / 10% / 15% / 20% + custom %
- Currency switcher: Rs (PKR), USD, EUR, GBP
- People counter (1–99)
- Inline validation — errors appear next to the offending field, never as alerts
- Rounding policy: per-person amounts rounded up so the group never underpays
- Full keyboard navigation + screen reader support
- Reset button returns to clean state

## Tech stack

Vanilla HTML / CSS / JS — zero dependencies, zero build step.

## Rounding policy

When the per-person share has more than 2 decimal places, each person's amount is rounded **up** to the nearest unit (whole rupee for PKR; nearest cent for other currencies). This means the collected total slightly exceeds the exact bill+tip, but the group never underpays. See ANSWERS.md §4 for full justification.
