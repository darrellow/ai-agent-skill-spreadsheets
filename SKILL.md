---
name: ai-agent-skill-spreadsheets
description: Create, repair, and analyze spreadsheets using workbook structure, formulas, lookups, pivots, validation, and reconciliation appropriate to the user's spreadsheet application.
---

# Spreadsheet work

Identify the target application and file format. Inspect sheets, tables, named ranges, formulas, validation rules, and outputs that depend on the cells being changed. For a new workbook, define the source row, units, editable inputs, and outputs before laying out sheets. Keep an existing workbook's conventions where they serve the task.

## Choose the spreadsheet operation

- **Structure or import data.** Give source tables one row per record and one field per column. Preserve leading zeros in identifiers and verify date parsing and decimal separators against source samples. Use validation or explicit types for editable inputs where invalid values would affect results.
- **Calculate or repair formulas.** Identify the first incorrect result and evaluate its inputs. Anchor constants or lookup ranges while keeping row and column references relative where filling requires it. Use structured or expanding ranges when the source grows and the target application supports them. Surface missing inputs before wrapping formulas in broad error handling.
- **Look up or match records.** Check key uniqueness and specify exact or approximate matching according to the task. For approximate lookup, check the selected function's ordering requirements. Use the [two-sheet reconciliation guide](references/reconcile-two-sheets.md) for missing, repeated, or unexpected records.
- **Summarize or model.** Choose a pivot for interactive grouping and drill-down, conditional aggregation for fixed layouts, or a scenario table when assumptions drive projections. Document units and periods on editable assumptions. Compute totals from underlying counts when showing weighted rates.
- **Present results.** Format numbers according to their meaning, keep units visible, and align filters across summaries. Choose a chart only when it answers the reader's question more clearly than the values table.

## Verify the workbook

Recalculate in a compatible engine when available. Inspect first, middle and last filled rows, zero or blank inputs, and source-range endpoints. Check a headline output by hand or independent aggregation. Confirm that charts, pivots and references still point to the intended ranges after structural edits. If the editor writes formulas without calculating them, distinguish saved formulas from verified values in the handoff.

**Example request**

> Build a monthly inventory workbook from the receipts and sales exports. Let me enter a new month, summarize ending inventory by SKU, and flag negative stock.
