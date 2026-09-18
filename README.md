# Spreadsheet reconciliation agent skill

Use this skill to compare sheets with formulas and retain an audit trail for missing records, duplicates, zero amounts, and signed differences.

Place the repository folder in your agent's skill search path, or supply [SKILL.md](SKILL.md) with the two sheet layouts. Include your spreadsheet application and the business meaning of a repeated key.

**Example prompt**

> Compare the expected deposits sheet with the bank export in Excel. A deposit can settle in installments. Show unexpected bank rows and give me formulas I can fill down.
