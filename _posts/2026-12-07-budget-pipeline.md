---
title: "Budget Pipeline: From Messy Bank Statements to a Warehouse"
category: "Data Engineering"
tags: [Python, pandas, SQLite, SQL, pytest, GitHub Actions]
summary: "A batch extract, validate, transform, load pipeline that feeds a budget dashboard."
live: https://ofentsechiloane.github.io/Budget-Dashboard/
repo: https://github.com/ofentsechiloane/Budget-Dashboard
---
## Problem
My Budget Dashboard kept everything in LocalStorage: no source of truth, no imports, no validation and no history.

## Pipeline
1. **Extract:** FNB CSV, Capitec CSV and the dashboard JSON become one uniform shape
2. **Validate:** bad rows go to a `rejects` table with a reason instead of being dropped
3. **Transform:** clean descriptions, extract merchants, categorise, deduplicate with a deterministic hash ID
4. **Load:** idempotent inserts into a SQLite star schema, so a second run inserts 0 rows
5. **Marts and serve:** SQL marts exported as `dashboard.json` for the dashboard

## Results on sample data
181 rows read, 6 rejected, 2 duplicates dropped, 173 loaded, 0 inserted on a second run. 14 pytest tests and a CI idempotency check guard this.

## Limitations
Batch only, keyword categorisation, and the hash dedupe merges two genuinely identical same-day purchases.
