# Online Retail II Data Dictionary

## Dataset Overview

**Dataset Name:** Online Retail II
**Source:** UCI Machine Learning Repository
**Original File:** online_retail_II.xlsx
**Creator:** Daqing Chen
**DOI:** 10.24432/C5CG6D
**Access Date:** November 19, 2026
**Transaction Period:** December 1, 2009 through December 9, 2011

The Online Retail II dataset contains transaction records from a UK-based non-store online retailer. The company primarily sells giftware, and many customers are wholesalers.

---

## Source and Reproducibility

The original dataset is available from the UCI Machine Learning Repository.

The data-cleaning notebook, `Stage1-2_LoadandClean_UCI_Online_Retail_II.ipynb`, provides a reproducible process for downloading, loading, combining, cleaning, validating, and exporting the dataset.

The original Excel workbook contains two worksheets:

- Year 2009-2010
- Year 2010-2011

Both worksheets are combined before cleaning.

The cleaned dataset supports exploratory analysis, recommendation development, model evaluation, and dashboard visualization.

---

## Usage Terms

The Online Retail II dataset is licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

The license permits sharing and adaptation of the dataset, provided appropriate credit is given to the original source.

The UCI Machine Learning Repository and original dataset creator should be credited.

---

## Original Variables

The original dataset contains eight variables.

| Variable | Description |
|----------|-------------|
| Invoice | Transaction identifier. Invoice codes beginning with C indicate cancellations in the original data. |
| StockCode | Product or item identifier. |
| Description | Product description. |
| Quantity | Number of units recorded in the transaction. |
| InvoiceDate | Date and time of the transaction. |
| Price | Unit price in pounds sterling (£). |
| Customer ID | Dataset-provided customer identifier. |
| Country | Country associated with the customer or transaction. |

---

## Project-Derived Variables

The following variables are created during data analysis, recommendation development, and dashboard preparation.

| Variable | Description |
|----------|-------------|
| TotalPrice | Transaction-line value calculated as Quantity × Price. |
| MonthYear | Month and year derived from InvoiceDate. |
| Season | Season assigned from the transaction month. |
| Year | Calendar year extracted from InvoiceDate for Stage 4 splitting. |
| Purchase_Date | Date associated with a customer purchase or invoice. |
| Unique_Products | Number of distinct products associated with a customer or invoice. |
| Total_Items | Total quantity of items purchased. |
| Purchase_Amount | Monetary value of a customer purchase or invoice. |
| Basket_Value | Total monetary value of an invoice-level shopping basket. |
| Transactions | Number of unique invoices associated with a customer or grouping. |
| Popularity_Count | Number of times a StockCode and Description combination appears in training data. |
| Rank | Product position in the recommendation list, with 1 representing the highest rank. |

These variables support customer purchasing analysis, product popularity, shopping patterns, and recommendation generation.

---

## Customer Histories and Shopping Sessions

Customer purchase histories use:

- Customer ID
- Invoice
- InvoiceDate

Each invoice represents a transaction-level shopping basket.

Customer purchase-history summaries include:

- Purchase date
- Number of unique products
- Total items purchased
- Purchase amount

Invoice-level shopping-basket summaries include:

- Unique products
- Total items
- Basket value

These structures support customer-behavior analysis and recommendation development.

---

## Data Cleaning Rules

The following cleaning rules were applied:

1. Combined both original Excel worksheets.
2. Removed exact duplicate records.
3. Removed records with missing Customer ID.
4. Removed canceled transactions.
5. Confirmed positive quantities.
6. Removed zero or negative prices.
7. Removed selected non-product StockCodes:
   - POST
   - M
   - PADS
   - TEST001
   - TEST002
8. Converted and validated InvoiceDate.
9. Confirmed no missing or invalid transaction dates.
10. Performed final data-quality checks.

### Final Cleaned Dataset

After cleaning, the dataset contains:

- 776,914 transaction records
- 8 original variables
- 0 missing values
- 0 duplicate rows
- 0 canceled transactions
- 0 zero or negative quantities
- 0 zero or negative prices
- 0 invalid transaction dates

**Transaction Period:**

- Earliest: December 1, 2009
- Latest: December 9, 2011

**Output File:** `online_retail_clean.csv`

---

## Train/Test Data

Stage 4 performs a random 80/20 train/test split separately within each transaction year using `random_state=42`.

### Final Dataset Sizes

| Dataset | Records |
|---------|--------:|
| Training | 621,529 |
| Testing | 155,385 |
| Total | 776,914 |

### Generated Files

- `online_retail_train_80.csv`
- `online_retail_test_20.csv`

The datasets can be reproduced using:

`Stage4_TestTrain_Online_Retail_II.ipynb`

The split is independently verified using:

`Stage4_TestTrain_Verification_Online_Retail_II.ipynb`

Verification confirmed:

1. Approximately 80% training and 20% testing data within each year.
2. No transaction records were lost.
3. Both datasets contain the same eight original columns.
4. No original transaction records overlap between training and testing.
5. The split is reproducible using `random_state=42`.

The testing dataset remains separate from model development.

Because Stage 4 uses a random rather than chronological split, Stage 7 explicitly enforces time order during popularity-baseline testing.

For each target purchase, popularity recommendation inputs must occur strictly before the target purchase.

---

## Recommendation Target

**Project Question:**

Can past purchases support useful product recommendations without using information from the future?

The project evaluates whether historical purchasing behavior can support useful product recommendations.

A product is considered relevant when a product actually purchased in the evaluated target invoice appears in the Top-K recommendation list.

The project compares three recommendation methods:

1. Popularity-Based Recommendation Baseline
2. Item-to-Item Collaborative Filtering
3. Market-Basket Recommendation Method

### Recommendation Evaluation

The methods are compared using:

- Precision@10
- Recall@10
- Hit Rate@10
- NDCG@10
- Catalog Coverage
- Novelty
- Cold-start performance
- Bootstrap 95% confidence intervals
- Weak-case analysis

The final comparison is documented in:

`Stage8_ALL3_Recommendation_Models_EvalulationComparison.ipynb`

---

## Recommendation Testing Variables

The following variables are used in Stage 7 popularity-baseline testing.

| Variable | Description |
|----------|-------------|
| Customer ID | Customer associated with the target purchase. |
| Invoice | Target invoice identifier. |
| Target_Date | Date and time of the target purchase. |
| Actual_Products | Products actually purchased in the target invoice. |
| Actual_Product_Count | Number of products in the target purchase. |
| Recommendations | Products recommended using eligible historical training information. |
| Recommendation_Count | Number of recommendations generated. |
| Matched_Products | Products appearing in both the recommendation list and actual purchase. |
| Hit | Indicator showing whether at least one recommendation matched an actual purchased product. |
| Cold_Start | Indicator identifying a customer without eligible prior training history. |

### Time-Aware Testing Rule

For the popularity baseline, eligible training transactions must satisfy:

`InvoiceDate < Target_Date`

The target transaction, future transactions, and transactions occurring at the same timestamp are excluded from recommendation inputs.

### Stage 7 Validation Results

| Measure | Result |
|---------|-------:|
| Evaluated target invoices | 30,578 |
| Targets with prior training history | 25,373 |
| Cold-start targets | 5,205 |
| Cold-start percentage | 17.02% |
| Targets with at least one recommendation hit | 4,633 |
| Hit Rate@10 | 0.1515 |
| Future-information violations | 0 |

**Output File:** `stage7_popularity_test_results.csv`

These results support the Stage 8 popularity-baseline evaluation.

---

## Recommendation Evaluation Metrics

The project uses K = 10 as the primary recommendation evaluation setting.

| Metric | Description |
|--------|-------------|
| Precision@10 | Proportion of the Top 10 recommended products that match relevant products in the target purchase. |
| Recall@10 | Proportion of relevant target-purchase products retrieved within the Top 10 recommendations. |
| Hit Rate@10 | Proportion of evaluated targets with at least one relevant recommendation. |
| NDCG@10 | Ranking-quality metric that gives greater importance to relevant products appearing higher in the recommendation list. |
| Catalog Coverage | Proportion of the training product catalog represented in generated recommendations. |
| Novelty | Measure of how uncommon or less popular recommended products are. |
| Cold-Start Rate | Proportion of evaluated targets associated with customers lacking eligible prior training history. |
| Bootstrap 95% Confidence Interval | Estimated uncertainty interval calculated using repeated bootstrap resampling. |

---

## Popularity Baseline Evaluation Results

The Stage 8 popularity-baseline evaluation produced:

| Metric | Result |
|--------|-------:|
| Precision@10 | 0.0170 |
| Recall@10 | 0.0403 |
| Hit Rate@10 | 0.1515 |
| NDCG@10 | 0.0328 |
| Catalog Coverage | 0.0172 |
| Novelty@10 | 8.3802 |
| Cold-Start Rate | 0.1702 |

The popularity baseline recommended 79 unique products from a training catalog containing 4,593 products.

### Bootstrap 95% Confidence Intervals

Using 1,000 bootstrap resamples:

| Metric | Lower Bound | Upper Bound |
|--------|------------:|------------:|
| Recall@10 | 0.0388 | 0.0418 |
| Hit Rate@10 | 0.1477 | 0.1557 |
| NDCG@10 | 0.0317 | 0.0340 |

### Weak-Case Analysis

The popularity-baseline evaluation identified:

- 25,945 targets with no recommendation hit.
- 5,793 targets with five or fewer prior training records.
- 5,205 cold-start targets.
- 759 targets containing previously unseen products.
- 1,604 targets containing low-popularity products.

Recall@10 decreased to:

- 0.0257 for targets containing previously unseen products.
- 0.0221 for targets containing low-popularity products.

These findings demonstrate the limitations of relying primarily on overall product popularity.

The results are documented in:

`Stage8_Popularity_Baseline_Evaluation.ipynb`

---

## Final Three-Model Comparison

The project compares:

1. Popularity-Based Recommendation Baseline
2. Item-to-Item Collaborative Filtering
3. Market-Basket Recommendation Method

The final evaluation examines:

- Recommendation accuracy
- Catalog Coverage
- Novelty
- Cold-start performance
- Limited-history customers
- Previously unseen products
- Low-popularity products
- Bootstrap confidence intervals
- Detailed weak-case analysis

The final comparison is documented in:

`Stage8_ALL3_Recommendation_Models_EvalulationComparison.ipynb`

The results are integrated into the final Streamlit dashboard:

`Stage9_ALL3Recommendations_Streamlit_Dashboard.ipynb`

---

## Known Limitations

The following limitations should be considered when interpreting results:

1. The dataset contains historical transactions from a single UK-based online retailer.
2. Purchasing patterns may not generalize to other retailers, industries, countries, or current customers.
3. The dataset covers December 2009 through December 2011 and may not reflect modern online-shopping behavior.
4. Customer-product interactions are highly sparse, which can limit personalized recommendation performance.
5. New customers may have little or no purchase history available for personalization.
6. New products may have insufficient interaction history for Item-to-Item recommendations.
7. Popularity-based methods can repeatedly promote already popular products and provide limited catalog diversity.
8. Transaction behavior does not establish customer preferences, motivations, or causal explanations.
9. Purchase records should not be used to infer sensitive personal characteristics.
10. The random Stage 4 train/test split does not guarantee chronological separation. Evaluation must explicitly prevent future-information leakage.
11. Results should be interpreted as evidence for this historical dataset rather than proof of equivalent performance in a production environment.

---

## Appropriate Use

This dataset is used for educational analysis of:

- Online-shopping patterns
- Customer purchase histories
- Shopping baskets
- Product relationships
- Popularity-based recommendations
- Item-to-Item Collaborative Filtering
- Market-Basket recommendations
- Recommendation-system evaluation
- Interactive dashboard visualization

The project does not use purchasing behavior to infer sensitive personal traits.

---

## Citation

**Dataset:** Online Retail II
**Repository:** UCI Machine Learning Repository
**Creator:** Daqing Chen
**DOI:** 10.24432/C5CG6D
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
