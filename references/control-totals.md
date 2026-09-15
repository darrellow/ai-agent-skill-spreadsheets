# Two-way control totals

Make a unique list of valid keys from both source tables after applying the agreed inclusion rules. Count blank or invalid source keys separately and explain their treatment.

For each side, compare its source amount sum to the sum of its grouped output column. These controls can reveal omitted keys or ranges that stopped before the end of an export. An offsetting pair of errors can leave the grand total unchanged, so also check the source and output counts.

Report three different conditions when applicable.

- A reference exists with no transactions.
- Transactions exist without a reference.
- Both exist, and their numeric difference exceeds the agreed tolerance.

Use exact comparison for integer minor currency units. For decimal inputs, apply the agreed rounding policy at the relevant aggregation stage. Preserve the signed variance and document which side is subtracted.
