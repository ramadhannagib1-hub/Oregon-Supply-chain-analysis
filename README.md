# OregonBuys Procurement Spend & Vendor Risk Analysis

A data analysis of Oregon state government purchasing (OregonBuys), covering **109,119 purchase order records from 2021 to 2025**. The project asks who spends the most, which vendors receive the most value, how concentrated supplier spend is, and how reliable the data itself is.

Built with Python (pandas, NumPy, matplotlib) in a Jupyter notebook, with a SQL (SQLite) version of the key queries.

## Questions answered

- Which organizations spend the most?
- Which vendors receive the most value, and how concentrated is spend over time?
- Which PO types, vendor countries and spend categories dominate?
- How are blanket contracts used?

## Method

1. **Inspect before cleaning.** The largest purchase orders were reviewed individually before any decision to exclude them.
2. **Documented cleaning rules.** Thresholds are set in one place at the top of the notebook, so every result can be re-run with different rules.
3. **No imputation.** Missing numbers and dates stay missing. Missing text fields are labelled `UNKNOWN` or `NOT PROVIDED`. Two rows with no amount were dropped.
4. **Medians as well as totals.** Spend is heavily skewed, so totals alone mislead.
5. **HHI by year and vendor.** The Herfindahl-Hirschman Index is computed per year using vendor numbers, with and without the excluded outlier.
6. **SQL cross-check.** Key aggregations are reproduced in SQL (SQLite).

## Key findings

| Area | Result |
|---|---|
| Data quality | One purchase order of **$17.5B** (Benton County) made up about 50% of apparent total spend and was excluded as a suspected entry error. Ten blanket limits of $1B or more were treated as placeholders. |
| Supplier concentration | With the outlier excluded, yearly HHI ranged from **103 to 389**, which is unconcentrated. With the outlier included, 2024 jumped to **8,290**. |
| Top organization | Department of Transportation, about **$9.0B**, followed by Oregon Department of Human Services, about $3.75B. |
| Top vendor | Multnomah County, about **$602M (3.4% of spend)**. |
| PO type | Master blanket orders account for **84.3%** of spend. |
| Spend categories | ORS 190 (36.0%) and Personal Services (31.1%) lead. |
| Vendor country | The US accounts for **96.9%** of spend. Only 0.44% of rows have no vendor country. |

Yearly totals are partial for 2021 (starts 1 July) and 2025 (data pulled in late 2025).

## A metric I removed

An earlier version reported an "on-time delivery" KPI. The dataset has **no delivery dates**, so the metric could not be measured and was removed rather than reported.

## Limitations

- Releases link to master blankets by PO number for only some records, so blanket utilization figures are indicative and should not be read as true non-use.
- HHI here measures **spend concentration across vendors**, not market power.
- The analysis uses purchase order amounts, not payments or delivery outcomes.

## How to run

1. Download the OregonBuys *Purchases and Contracts – Multi-Year Report* export (Excel) from the OregonBuys public data portal.
2. Place it in the same folder as the notebook, or set `DATA_PATH` in the first code cell.
3. Install the requirements: `pip install pandas numpy matplotlib openpyxl`
4. Open `Procurement_Analysis_Corrected.ipynb` in Jupyter and run all cells.

The raw data file is not included in this repository.

## Author

Ramadhan Nagib, Procurement and Logistics Management student, Multimedia University of Kenya.
Nairobi, Kenya · [LinkedIn](https://linkedin.com/in/RamadhanNagib)
