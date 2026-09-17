---
name: ai-agent-skill-spreadsheets
description: Build and verify spreadsheet reconciliation formulas when two sheets must match on keys and unmatched, duplicate, or zero-valued records need distinct handling.
---

# Reconcile spreadsheet tables

Identify the spreadsheet application, actual column headers, range extent, and row represented by each table. Preserve source identifiers such as account codes with leading zeros. Establish whether repeated keys represent legitimate transactions or duplicated export rows.

1. Choose the reconciliation grain and coverage. If both sides can contain extra keys, construct the output key list from the union of both sides. A one-way review can instead use the requested source as its driving list.
2. Count matches before selecting a formula. Use the [key checks](references/key-checks.md) to distinguish uniqueness, multiple legitimate contributions, and missing records. Add range checks when the source has blanks or invalid amounts.
3. Put the result in a new column or output area selected for the task. Anchor source ranges, leave the current row key relative, and keep numeric variance separate from status text.
4. Copy through the intended rows, recalculate in the target application and check at least one matched key, a missing key, and a genuine zero when present. Follow the [control totals](references/control-totals.md) for a two-way match.

The [settlement example](examples/settlement-sheet.md) gives exact cells and expected results for one-to-many matching.
