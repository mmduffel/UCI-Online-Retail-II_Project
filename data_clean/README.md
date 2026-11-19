# Cleaned Data

This folder is intended to contain documentation for the cleaned dataset used in the Online Retail II Recommendation System project.

## Cleaned Dataset

**File:** `online_retail_clean.csv`

The cleaned dataset was created from the original UCI Online Retail II dataset using the project's data-cleaning notebook.

The final cleaned dataset contains:

- **776,914 transaction records**
- **8 variables**
- **0 missing values**
- **0 duplicate rows**
- **0 canceled transactions**
- **0 zero or negative quantities**
- **0 zero or negative prices**
- **0 invalid or missing transaction dates**

The transaction dates range from:

- **Earliest:** December 1, 2009
- **Latest:** December 9, 2011

## Data Cleaning

The following cleaning steps were performed:

1. Combined the 2009–2010 and 2010–2011 datasets.
2. Removed exact duplicate records.
3. Removed transactions with missing Customer IDs.
4. Removed canceled transactions.
5. Confirmed that all remaining quantities were positive.
6. Removed transactions with zero prices.
7. Confirmed that all remaining prices were positive.
8. Removed selected non-product records, including postage, manual, and test entries.
9. Verified that no missing values remained.
10. Converted and validated `InvoiceDate` in datetime format.
11. Confirmed that no invalid or missing transaction dates remained.
12. Performed a final validation of the cleaned dataset.

## Stage 4 Train/Test Data

The cleaned dataset is used in Stage 4 to create the shared training and testing datasets for the recommendation methods.

Transactions are grouped by year, and each year is randomly split into:

- **80% training data**
- **20% testing data**

The split uses `random_state=42` for reproducibility.

After combining the yearly portions, the final datasets contain:

- **Training:** 621,529 observations
- **Testing:** 155,385 observations

Stage 4 generates:

- `online_retail_train_80.csv`
- `online_retail_test_20.csv`

These generated train/test files are not stored in the repository because the training dataset exceeds the repository file-size limit. Both files can be reproduced by running `Online_Retail_Train_Test_Split_Stage4.ipynb` in the `src` folder using the cleaned dataset.

## File Availability

The cleaned CSV file is approximately 67 MB and is not included in this repository due to file-size limitations.

The cleaned dataset can be reproduced by running:

`UCI_Online_Retail_II_clean.ipynb`

located in the `src` folder.
