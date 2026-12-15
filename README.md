# Vendor Performance Analysis

A Python and SQL project for exploring vendor sales, purchasing, pricing, freight, and profitability. The notebooks examine the source tables, build a vendor-and-brand summary, and use that summary to investigate sales performance, purchasing concentration, inventory turnover, and profit margins.

## Project contents

| File | Description |
| --- | --- |
| `Exploratory Data Analysis.ipynb` | Inspects the database tables and develops the SQL query for the vendor sales summary. |
| `Vendor Performance Analysis.ipynb` | Analyzes the summary with descriptive statistics, visualizations, vendor and brand comparisons, inventory measures, confidence intervals, and a Welch two-sample t-test. |
| `ingestion_db.py` | Reads CSV files from `data/` and loads each into `inventory.db` as a SQLite table. |
| `get_vendor_summary.py` | Combines purchase, sales, price, and freight data into a `vendor_sales_summary` table. |
| `vendor sales.csv` | Exported summary dataset with 10,692 rows and 18 columns. This file can be used directly for data exploration. |
| `analysis.ipynb` | An additional notebook containing an ingestion script draft. |

## Summary dataset

The included CSV has one row per vendor and brand summary, with fields for:

- Vendor and product identifiers: `VendorNumber`, `VendorName`, `Brand`, `Description`
- Pricing and purchasing: `PurchasePrice`, `ActualPrice`, `Volume`, `TotalPurchaseQuantity`, `TotalPurchaseDollars`
- Sales and costs: `TotalSalesQuantity`, `TotalSalesDollars`, `TotalSalesPrice`, `TotalExciseTax`, `FreightCost`
- Derived measures: `GrossProfit`, `ProfitMargin`, `StockTurnover`, `SalesToPurchaseRatio`

The analysis explores top vendors and brands by sales, vendor contributions to procurement, bulk purchase prices, low-turnover products, estimated capital in unsold inventory, and differences in margins between higher- and lower-sales groups.

## Getting started

Use Python 3 with Jupyter Notebook or JupyterLab. Install the packages used by the notebooks and scripts:

```bash
python -m pip install pandas sqlalchemy matplotlib seaborn numpy scipy jupyter
```

To explore the included result without rebuilding the database, load the CSV in a notebook:

```python
import pandas as pd

df = pd.read_csv("vendor sales.csv")
print(df.shape)
df.head()
```

Open `Vendor Performance Analysis.ipynb` to follow the analysis. It reads `vendor_sales_summary` from `inventory.db` and includes a cell that exports the table to `vendor sales.csv`; to run it from the beginning, first create the database and summary table as described below.

## Rebuilding the database

The ingestion script expects the original input CSV files to be placed in a folder named `data/`. The source CSVs and `inventory.db` are not included in this repository. The scripts also write log files under `logs/`, so create that folder before running them.

With the source CSVs available, the intended sequence is:

```bash
mkdir data logs
python ingestion_db.py
python get_vendor_summary.py
```

The source files need to provide the tables and columns referenced by the SQL in `get_vendor_summary.py`, including `purchases`, `purchase_prices`, `sales`, and `vendor_invoice`. The scripts create `inventory.db` in the project folder.

## Reproducibility notes

- The checked-in `vendor sales.csv` is a derived output, not the raw input data. It supports exploration of the summary but cannot recreate the source tables or database.
- `ingestion_db.py` and `get_vendor_summary.py` expect `data/` and `logs/` folders; neither is included in the current project files.
- Before running the summary script end to end, review `clean_data()` in `get_vendor_summary.py`: its derived-column calculations refer to `vendor_sales_summary` rather than the function's `df` parameter.
- `analysis.ipynb` contains an ingestion-code draft and is separate from the two analysis notebooks.

