# Online Retail II Data Dictionary

## Dataset Overview

**Dataset Name:** Online Retail II

**Source:** UCI Machine Learning Repository

**Original File:** `online_retail_II.xlsx`

**Creator:** Daqing Chen

**DOI:** `10.24432/C5CG6D`

**Access Date:** November 19, 2026

**Transaction Period:** December 1, 2009 through December 9, 2011

The Online Retail II dataset contains transaction records from a UK-based non-store online retailer. The company primarily sells giftware, and many customers are wholesalers.

## Source and Reproducibility

The original dataset is available from the UCI Machine Learning Repository.

The project's data-cleaning notebook, `UCI_Online_Retail_II_clean.ipynb`, provides a repeatable process for downloading, loading, combining, cleaning, validating, and exporting the dataset.

The original Excel workbook contains two worksheets:

- `Year 2009-2010`
- `Year 2010-2011`

Both worksheets are combined before cleaning.

## Usage Terms

The Online Retail II dataset is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

The license permits sharing and adaptation of the dataset for any purpose, provided appropriate credit is given to the original source.

When using the dataset, the UCI Machine Learning Repository and original dataset creator should be credited.

## Original Variables

| Variable | Description |
|---|---|
| `Invoice` | Transaction or invoice identifier. In the original data, invoice codes beginning with `C` indicate cancellations. |
| `StockCode` | Identifier assigned to a product or item. |
| `Description` | Product or item description. |
| `Quantity` | Number of units of the product recorded in the transaction. |
| `InvoiceDate` | Date and time when the transaction occurred. |
| `Price` | Unit price of the product in pounds sterling (£). |
| `Customer ID` | Dataset-provided identifier for the customer. |
| `Country` | Country associated with the customer or transaction. |

## Project-Derived Variables

The following variables are created during analysis or recommendation-system development and are not original fields in the source dataset.

| Variable | Description |
|---|---|
| `TotalPrice` | Transaction-line value calculated as `Quantity × Price`. |
| `MonthYear` | Month and year derived from `InvoiceDate` for monthly analysis. |
| `Season` | Season assigned from the month of `InvoiceDate` for seasonal analysis. |
| `Purchase_Date` | Purchase date associated with a customer invoice in the customer purchase-history summary. |
| `Unique_Products` | Number of unique products associated with a customer or invoice, depending on the analysis. |
| `Total_Items` | Total quantity of items associated with a customer or invoice. |
| `Purchase_Amount` | Total monetary value associated with a customer purchase/invoice. |
| `Basket_Value` | Total monetary value of an invoice-level shopping basket. |
| `Transactions` | Number of unique invoices associated with a customer or grouping. |
| `Popularity_Count` | Number of times a `StockCode` and `Description` combination appears in the recommendation training data. |
| `Rank` | Position assigned to a product after sorting by `Popularity_Count`, with 1 representing the highest-ranked product. |

## Customer Histories and Shopping Sessions

Customer purchase histories are represented using `Customer ID`, `Invoice`, and `InvoiceDate`.

Each invoice represents a transaction-level shopping basket or shopping session.

Customer purchase-history summaries include:

- purchase date
- number of unique products
- total items purchased
- purchase amount

Invoice-level basket summaries include:

- number of unique products
- total items
- basket value

These structures support customer-behavior analysis and later recommendation-system development.

## Data Cleaning Rules

The following cleaning rules are applied before recommendation-system development:

1. Combine both original Excel worksheets.
2. Remove exact duplicate records.
3. Remove records with missing `Customer ID`.
4. Remove canceled transactions.
5. Confirm that remaining quantities are positive.
6. Remove records with zero or negative prices.
7. Remove selected non-product StockCodes, including:
   - `POST`
   - `M`
   - `PADS`
   - `TEST001`
   - `TEST002`
8. Convert and validate `InvoiceDate`.
9. Confirm that no missing or invalid transaction dates remain.
10. Perform final data-quality checks before export.

## Final Cleaned Dataset

After cleaning and validation, the dataset contains:

- **776,914 transaction records**
- **8 original variables**
- **0 missing values**
- **0 duplicate rows**
- **0 canceled transactions**
- **0 zero or negative quantities**
- **0 zero or negative prices**
- **0 invalid or missing transaction dates**

The cleaned transaction period is:

- **Earliest:** December 1, 2009
- **Latest:** December 9, 2011

The cleaned dataset is exported as:

`online_retail_clean.csv`

## Train/Test Data

Stage 4 performs a random 80/20 split separately within each transaction year using `random_state=42`.

The final combined datasets contain:

- **Training:** 621,529 transaction records
- **Testing:** 155,385 transaction records

The generated files are:

- `online_retail_train_80.csv`
- `online_retail_test_20.csv`

These files can be reproduced by running `Online_Retail_Train_Test_Split_Stage4.ipynb`.

The test data is kept separate from recommendation-model development.

Because the Stage 4 split is random rather than chronological, time order is enforced explicitly during later recommendation testing. Inputs used to evaluate a target purchase must occur before that target purchase.

## Recommendation Target

The project aims to recommend products that are relevant to subsequent customer purchase behavior.

For evaluation, recommendation inputs are restricted to information available before the evaluated target purchase.

A product is considered relevant when an eligible product actually purchased by the customer appears in the evaluated Top-K recommendation list.

The project uses a popularity baseline and stronger recommendation methods so recommendation quality can be evaluated comparatively.

## Known Limitations

The following limitations should be considered when interpreting results:

1. The dataset contains historical transactions from a single UK-based online retailer.
2. Purchasing patterns may not generalize to other retailers, industries, countries, or current customers.
3. The dataset covers December 2009 through December 2011 and may not reflect modern online-shopping behavior.
4. Customer-product interactions are highly sparse, which can limit personalized recommendation performance.
5. New customers may have little or no purchase history available for personalization.
6. New products may have insufficient interaction history for item-to-item or collaborative recommendation methods.
7. Popularity-based methods can repeatedly promote already popular products and provide limited catalog diversity.
8. The dataset contains transaction behavior but does not provide enough information to establish customer preferences, motivations, or causal explanations.
9. Purchase records should not be used to infer sensitive personal characteristics.
10. The random Stage 4 train/test split does not by itself guarantee chronological separation, so the later evaluation must explicitly prevent information after a target purchase from being used for that prediction.
11. Results from this project should be interpreted as recommendation-system evidence for this historical dataset rather than proof that the same recommendations would perform equally well in a different production environment.

## Appropriate Use

This dataset is used for educational analysis of:

- online-shopping patterns
- customer purchase histories
- shopping baskets
- product relationships
- popularity-based recommendations
- item-to-item recommendations
- market-basket recommendations
- recommendation-system evaluation

The project does not use purchasing behavior to infer sensitive personal traits.

## Citation

Online Retail II. UCI Machine Learning Repository.

Creator: Daqing Chen

DOI: `10.24432/C5CG6D`

License: Creative Commons Attribution 4.0 International (CC BY 4.0)
