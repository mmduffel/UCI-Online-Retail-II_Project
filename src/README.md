# Source Code

This folder contains the Python notebooks and scripts used to prepare, analyze, and model the Online Retail II dataset.

## Current Files

### `UCI_Online_Retail_II_clean.ipynb`

This data cleaning notebook downloads, loads, combines, cleans, validates, and exports the Online Retail II dataset.

The original Excel workbook contains two worksheets:

- `Year 2009-2010`
- `Year 2010-2011`

Both worksheets were loaded and combined into one DataFrame before cleaning.

## Data Cleaning Steps

The following steps were completed:

1. Downloaded and extracted the Online Retail II dataset.
2. Loaded both Excel worksheets using pandas.
3. Combined both years into one DataFrame.
4. Inspected the dataset structure, columns, and data types.
5. Checked for missing values.
6. Removed 34,335 exact duplicate rows.
7. Removed 235,151 rows with missing Customer IDs.
8. Confirmed that no missing values remained.
9. Removed 18,390 canceled transaction rows.
10. Confirmed that all remaining quantities were positive.
11. Removed 70 transactions with a price of zero.
12. Confirmed that all remaining prices were positive.
13. Verified that `InvoiceDate` was stored in datetime format.
14. Reviewed country values for consistency.
15. Removed selected non-product StockCodes:
   - `POST` for postage
   - `M` for manual entries
   - `PADS` for a nonstandard entry
   - `TEST001` and `TEST002` for test products
16. Performed a final validation of the cleaned dataset.
17. Exported the cleaned data as `online_retail_clean.csv`.

## Final Cleaned Dataset

The final cleaned dataset contains:

- **776,914 transaction records**
- **8 columns**
- **0 missing values**
- **0 duplicate rows**
- **0 canceled transactions**
- **0 zero or negative quantities**
- **0 zero or negative prices**

The transaction dates range from:

- **Earliest:** December 1, 2009
- **Latest:** December 9, 2011

## Output File

The cleaning notebook creates:

`online_retail_clean.csv`

The cleaned CSV file is approximately 67 MB and is not included in this repository due to file size limitations. The cleaned dataset can be reproduced by running `UCI_Online_Retail_II_clean.ipynb`.

---

### `UCI_Online_Retail_II_EDA.ipynb`

Contains the exploratory data analysis (EDA) of the cleaned dataset, including:

- Dataset overview and descriptive statistics
- Customer purchasing behavior
- Customer transaction frequency and spending
- Average purchase amount
- Repeat customer analysis
- Customer-product purchasing behavior
- Shopping basket analysis
- Product popularity and revenue analysis
- Monthly revenue and transaction trends
- Seasonal purchasing analysis
- Country-level transaction analysis
- Customer-product interaction analysis
- Customer-product matrix sparsity
- EDA visualizations and summary findings

The EDA examines customer, product, transaction, geographic, and time-based purchasing patterns. It also evaluates customer-product interactions that will be used to support the development and evaluation of recommendation methods.

## Planned Source Files

Additional notebooks or scripts may be added for:

- Random sampling and train/test data preparation
- 70% training / 30% testing split
- 80% training / 20% testing split
- Recommendation Method 1
- Recommendation Method 2
- Model evaluation and comparison
- Dashboard preparation

Random sampling will be performed within each year so that transactions from each year are represented in the training and testing datasets.

## Required Python Libraries

The current notebooks use:

- `pandas`
- `matplotlib`
- `seaborn`
- `os`

Google Colab shell commands are also used to download and extract the original dataset.

## Purpose

The notebooks in this folder document the data preparation and exploratory analysis used to understand purchasing behavior before developing and evaluating recommendation methods. The next stage of the project will use random sampling within each year to create training and testing datasets for comparing recommendation approaches.
