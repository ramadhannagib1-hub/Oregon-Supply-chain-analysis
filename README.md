# Oregon State Procurement Analysis

Which organisations and vendors account for the most purchase value in Oregon's public procurement, and how concentrated is it? This project analyses 109,119 purchase records from the OregonBuys multi-year report (2021-2025) using Python and SQL.

## Key findings

One suspected anomaly, a single $17.5 billion Benton County record, is about half of the total recorded amount. It is flagged and left out of the figures below.

| Question | Finding |
|---|---|
| Total recorded purchase order amount | $17.7 billion |
| Which organisations account for most of it? | Department of Transportation 50.9%, Department of Human Services 21.2% |
| Which purchase order type dominates? | Master blankets, 84.3% of value |
| Who is the largest vendor? | Multnomah County, 3.4% of value |
| Is value concentrated in a few vendors? | No. Yearly HHI is between 103 and 389, well below the 1,500 guide for concentration |

![Top 10 organisations by total purchase order amount](images/top_organisations.png)

## What a procurement team should take from this

- Check the $17.5 billion record with the data owner before relying on any total.
- Investigate the 13,139 zero-value rows before using the data for budgeting.
- Do not report blanket contract utilisation: the export has no reliable link between releases and their master contract.

## Limitations

- The $1 billion outlier threshold is an analytical assumption, not a verified correction.
- The first and last years are partial.
- HHI describes concentration within this dataset, not market power.

## Run it yourself

1. Export the OregonBuys Purchases and Contracts multi-year report as CSV (not included here).
2. Install `pandas`, `numpy`, `matplotlib` and `jupyter`.
3. Set `OREGONBUYS_DATA_PATH` to the CSV, then run `Oregon Procurement Analysis.ipynb`.

Data checks and cleaning decisions are recorded in [QA_REPORT.md](QA_REPORT.md).
