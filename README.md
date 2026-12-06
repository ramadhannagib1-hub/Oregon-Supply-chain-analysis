# Procurement Analysis — Quality Assurance Report

## Verdict: PASS WITH DOCUMENTED LIMITATIONS

The corrected notebook was executed from a fresh Python kernel using the supplied OregonBuys CSV export.

## Execution checks

- Source dataset: `OregonBuys_Purchases_and_Contracts_-_Multi-Year_Report.csv`
- Source shape: **109,119 rows × 19 columns**
- Notebook: **30 cells**, including **20 code cells**
- Code cells executed: **20/20**
- Execution errors: **0**
- Saved output objects: **71**
- Embedded chart/image outputs: **7**
- Final appendix: **present** (Appendix A — Raw Analytical Outputs)

## Corrections and improvements

1. **Dataset loader:** supports the supplied CSV as well as Excel files; path can be configured with `OREGONBUYS_DATA_PATH`.
2. **No notebook-time installation:** removed the `%pip install` cell. Dependencies are documented separately.
3. **Outlier handling:** the $17.5 billion Benton County record is flagged and excluded from the main analysis under the explicit $1 billion threshold. It remains in the audit frame and is not silently overwritten.
4. **Blanket-limit placeholders:** 10 values at or above $1 billion are treated as missing rather than real contract limits.
5. **Missing values:** two rows with missing purchase amounts are excluded from amount-based analysis; text categories are labelled `UNKNOWN`/`NOT PROVIDED` where appropriate. Numeric values are not imputed.
6. **Blanket contract utilisation:** removed the unreliable utilisation calculation. The export has 22,534 master blanket rows and 17,067 release rows after the amount cleaning, with 1,699 PO_NBR values appearing in both groups. That overlap alone does not establish the parent-child contract relationship, so utilisation is not reported.
7. **Findings:** replaced the unfinished findings placeholder with data-derived figures and procurement interpretation.
8. **Appendix:** added end-of-notebook tables for dataset quality, purchase amounts, PO types, vendors, vendor countries, organisations, discipline, yearly spend, blanket-linkage diagnostics, HHI and SQL outputs.

## Key data checks and observed results

- Source export: 109,119 rows and 19 columns.
- Two rows have missing purchase-order amounts and are excluded from the amount-based analysis.
- One record above the stated $1 billion threshold is flagged: **$17.5 billion**, associated with Benton County. This is a suspected anomaly requiring source-owner verification, not a proven error.
- Analysis frame after exclusions: **109,116 rows**.
- Total recorded PO amount including the flagged record: **$35,199,565,308.12**.
- Total recorded PO amount excluding the flagged record: **$17,699,565,308.12**.
- Zero-dollar purchase rows in the analysis frame: **13,139**.
- Duplicate `RECORD_ID` values: **0**.
- Vendor-country value is unknown for **0.44%** of rows in the cleaned frame.
- 10 blanket dollar limits are treated as placeholders under the documented rule.

## Important interpretation limits

- The $1 billion outlier threshold is an analytical assumption used for sensitivity and visualisation. Confirm the Benton County record with the data owner before making any correction or external claim.
- Zero-dollar purchase rows may represent legitimate administrative, master blanket, or other record types; they should be investigated, not automatically deleted.
- The export does not provide a confirmed parent blanket-contract key that justifies calculating utilisation from the observed PO-number overlap.
- HHI measures vendor spend concentration within this dataset and year grouping. It does not prove market-wide competition or market power.
- The extract was retrieved on 2025-11-14; the first and final reporting years may be partial. Interpret year-over-year changes cautiously.
- This QA run validates notebook execution against the supplied export; it does not independently verify the source system's business definitions or the accuracy of each procurement record.

## Files

The ZIP contains the executed notebook, README, QA report and requirements file. The raw CSV is not included in the ZIP; use the separately supplied source export and set `OREGONBUYS_DATA_PATH` if it is stored in another location.
