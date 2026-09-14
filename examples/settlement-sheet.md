# Compare expected and posted settlements

Amounts are integer cents. Expected contains one row per batch. Posted can contain several valid rows per batch. Keys in this export contain uppercase letters, digits, and hyphens.

Enter the following two source tables, each beginning in cell A1 on the named sheet.

| Expected — Batch | Cents |
| --- | ---: |
| B-01 | 1200 |
| B-02 | 0 |
| B-03 | 500 |

| Posted — Batch | Cents |
| --- | ---: |
| B-01 | 500 |
| B-01 | 700 |
| B-02 | 0 |
| B-04 | 200 |

In a third sheet put B-01 through B-04 in A2:A5, covering the union of keys. Use the following English-language Excel or Google Sheets formulas in row 2 and fill down. For a different export, extend each source range to cover the full input.

| Column | Meaning | Row 2 formula |
| --- | --- | --- |
| B | Expected row count | `=COUNTIF(Expected!$A$2:$A$4,A2)` |
| C | Posted row count | `=COUNTIF(Posted!$A$2:$A$5,A2)` |
| D | Expected cents | `=SUMIF(Expected!$A$2:$A$4,A2,Expected!$B$2:$B$4)` |
| E | Posted cents | `=SUMIF(Posted!$A$2:$A$5,A2,Posted!$B$2:$B$5)` |
| F | Posted less expected | `=E2-D2` |
| G | Status | `=IF(B2>1,"Duplicate expected",IF(B2=0,"Unexpected",IF(C2=0,"Missing",IF(F2=0,"Matched","Difference"))))` |

B-01 matches with two posted rows. B-02 matches with one posted zero. B-03 is missing and contributes −500 cents to variance. B-04 is unexpected and contributes +200 cents.

The output has three expected rows and four posted rows across four unique keys. Expected cents sum to 1,700, posted cents to 1,400, and the total signed variance is −300 cents.
