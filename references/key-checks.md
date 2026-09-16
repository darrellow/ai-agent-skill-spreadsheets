# Key and value checks

Read identifiers as text before importing when zero padding is significant. Inspect distinct raw values before trimming whitespace or changing case. Two valid keys can collapse to one after normalization. Preserve raw values in their source columns.

COUNTIF and SUMIF in common spreadsheet applications match case-insensitively and interpret wildcard characters. The settlement example assumes identifiers containing only uppercase letters, digits and hyphens. For keys whose case or punctuation is significant, use an exact comparison such as EXACT in a helper column or a comparison supported by the target application.

For a unique lookup, check that the source has exactly one qualifying row per key. A first-match lookup can hide duplicate reference records. For additive transactions, sum all qualifying amounts and retain a separate match count. A count of two can be correct even when the amounts are equal.

Compare the number of populated amount cells with the number of numeric amount cells. A value like a currency symbol followed by text can be ignored by a sum. Resolve or flag such rows before treating a zero as meaningful.
