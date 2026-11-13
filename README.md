






OregonBuys Procurement Analysis
An executed Jupyter notebook analysing the supplied OregonBuys multi-year purchases and contracts export.

Contents
Procurement_Analysis_Portfolio.ipynb — corrected, fully executed analysis notebook.
QA_REPORT.md — validation results, fixes and interpretation limits.
README.md — project overview and run instructions.
requirements.txt — Python dependencies.
Run the notebook
Place the supplied CSV export in the same folder as the notebook, or set the environment variable OREGONBUYS_DATA_PATH to its full path.
Install dependencies: pip install -r requirements.txt
Open the notebook in Jupyter and run all cells.
The loader also supports an Excel file path if you change OREGONBUYS_DATA_PATH to an .xlsx file.

Method notes
SENT_DATE is used for the time trend; DATE_RETRIEVED is the export retrieval date.
A recorded PO amount above $1 billion is flagged as a suspected anomaly and excluded from the primary analysis, but retained for comparison.
Blanket dollar limits at or above $1 billion are treated as placeholder values and set to missing.
No numeric imputation is performed.
Blanket-contract utilisation is intentionally not calculated because the supplied extract does not establish a verified parent-contract/release relationship.
HHI is a measure of vendor spend concentration within the extract, not proof of market power.
See QA_REPORT.md for detailed checks and limitations.





