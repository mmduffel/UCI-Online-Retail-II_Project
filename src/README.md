# Source Code

This folder contains the Jupyter notebooks used to prepare, analyze, model, evaluate, and visualize the UCI Online Retail II dataset.

**Project Question:** Can past purchases support useful product recommendations without using information from the future?

Three recommendation approaches were developed and compared:

1. Popularity-Based Recommendation Baseline
2. Item-to-Item Collaborative Filtering
3. Market-Basket Recommendation Method

The project includes data cleaning, exploratory analysis, train/test preparation, recommendation development, time-aware testing, model evaluation, and an integrated Streamlit dashboard.

---

## Stage 1–2: Data Collection and Cleaning

### Stage1-2_LoadandClean_UCI_Online_Retail_II.ipynb

This notebook downloads, combines, cleans, validates, and exports the Online Retail II dataset.

The original Excel workbook contains two worksheets:

- Year 2009–2010
- Year 2010–2011

Both worksheets were combined into one DataFrame before cleaning.

### Data Cleaning

The cleaning process included:

1. Loading and combining both worksheets using pandas.
2. Inspecting columns, data types, and missing values.
3. Removing 34,335 exact duplicate rows.
4. Removing 235,151 rows with missing Customer IDs.
5. Removing 18,390 canceled transaction rows.
6. Removing 70 transactions with zero prices.
7. Confirming positive quantities and prices.
8. Converting and validating InvoiceDate.
9. Reviewing country values for consistency.
10. Removing non-product StockCodes: POST, M, PADS, TEST001, and TEST002.
11. Performing final data validation.
12. Exporting the cleaned dataset.

### Final Cleaned Dataset

- Transaction records: 776,914
- Columns: 8
- Missing values: 0
- Duplicate rows: 0
- Canceled transactions: 0
- Zero or negative quantities: 0
- Zero or negative prices: 0
- Invalid transaction dates: 0

**Date Range:** December 1, 2009 – December 9, 2011

**Output:** `online_retail_clean.csv`

The cleaned dataset is approximately 67 MB and is not included in the repository due to file-size considerations.

It can be reproduced by running the Stage 1–2 notebook.

---

## Stage 3: Exploratory Data Analysis

### Stage3_EDA_UCI_Online_Retail_II.ipynb

This notebook explores customer purchasing behavior, product popularity, transaction patterns, and customer-product interactions.

The analysis includes:

1. Dataset overview and descriptive statistics.
2. Customer transaction frequency and spending.
3. Average purchase amounts and repeat customers.
4. Customer purchase histories.
5. Shopping-basket analysis.
6. Product popularity and revenue.
7. Monthly revenue and seasonal purchasing trends.
8. Country-level purchasing patterns.
9. Customer-product interactions.
10. Customer-product matrix sparsity.
11. EDA visualizations and summary findings.

The EDA provides insights into customer shopping behavior and supports the development of the recommendation methods.

---

## Stage 4: Train/Test Data Preparation

### Stage4_TestTrain_Online_Retail_II.ipynb

This notebook creates the shared training and testing datasets used by the recommendation methods.

The cleaned dataset was separated by transaction year, and each year was randomly divided into:

- 80% training data
- 20% testing data

The split used `train_test_split` with `random_state=42` to ensure reproducibility.

### Train/Test Split Results

| Year | Total Rows | Training | Testing |
|------|-----------:|---------:|--------:|
| 2009 | 30,216 | 24,172 | 6,044 |
| 2010 | 380,966 | 304,772 | 76,194 |
| 2011 | 365,732 | 292,585 | 73,147 |
| **Total** | **776,914** | **621,529** | **155,385** |

The yearly training and testing portions were combined into two final datasets.

**Output Files:**

- `online_retail_train_80.csv`
- `online_retail_test_20.csv`

These files can be reproduced by running the Stage 4 notebook.

### Stage4_TestTrain_Verification_Online_Retail_II.ipynb

This notebook independently verifies the shared Stage 4 split.

Verification confirmed:

1. Each year was split approximately 80/20.
2. The combined training dataset contains 621,529 records.
3. The combined testing dataset contains 155,385 records.
4. No transaction records were lost.
5. Both datasets contain the same eight original columns.
6. No original transaction records overlap between datasets.
7. The split is reproducible using `random_state=42`.

All three recommendation methods use the shared Stage 4 training/testing framework.

**Important:** Because the split was random rather than chronological, Stage 7 separately enforced time-order restrictions during popularity-baseline testing.

---

## Stage 5: Popularity-Based Recommendation Model

### Stage5_Method1_Popularity_Baseline.ipynb

This notebook develops the popularity-based recommendation baseline.

The model:

1. Loads the 621,529-record training dataset.
2. Identifies products using StockCode and Description.
3. Counts product purchase frequency.
4. Ranks products using Popularity_Count.
5. Generates the Top 10 most popular products.
6. Saves the recommendations for later evaluation.

The popularity baseline uses training data only.

**Output:** `stage5_popularity_top10_recommendations.csv`

The popularity model serves as the baseline for comparison with Item-to-Item and Market-Basket recommendations.

---

## Stage 6: Popularity Recommendation Generation

### Stage6_Popularity_Recommendation.ipynb

This notebook generates and formats the final Top 10 popularity-based product recommendations.

The recommendations include:

- Rank
- StockCode
- Description
- Popularity_Count

The training dataset determines product popularity. The testing dataset remains separate for evaluation.

**Output:** `stage6_popularity_top10_recommendations.csv`

---

## Stage 7: Popularity Baseline Testing

### Stage7_Popularity_Testing.ipynb

This notebook evaluates popularity recommendations using the shared 20% testing dataset.

Testing is performed at the customer-invoice level using K = 10 recommendations.

### Time-Aware Testing

To prevent future-information leakage, recommendations were generated using only eligible training transactions occurring before each target purchase.

**Time-Order Requirement:**

`InvoiceDate < Target_Date`

Target transactions, future transactions, and transactions occurring at the same timestamp were excluded from recommendation inputs.

### Stage 7 Results

| Measure | Result |
|---------|-------:|
| Evaluated target invoices | 30,578 |
| Targets with prior training history | 25,373 |
| Cold-start targets | 5,205 |
| Cold-start percentage | 17.02% |
| Targets with 10 recommendations | 30,577 |
| Targets with fewer than 10 recommendations | 1 |
| Targets with at least one hit | 4,633 |
| Hit Rate@10 | 0.1515 |
| Future-information violations | 0 |

The single target with fewer than 10 recommendations occurred at the earliest transaction timestamp, when no earlier training transactions were available.

Cold-start targets were retained for evaluation.

**Output:** `stage7_popularity_test_results.csv`

The results were used during Stage 8 evaluation.

---

## Stage 8: Popularity Baseline Evaluation

### Stage_8_Popularity_Baseline_Evaluation.ipynb

This notebook evaluates the popularity baseline using the Stage 7 target-level testing results.

Evaluation includes:

1. Precision@10
2. Recall@10
3. Hit Rate@10
4. NDCG@10
5. Catalog Coverage
6. Novelty@10
7. Cold-start performance
8. Bootstrap 95% confidence intervals
9. Limited-history analysis
10. Previously unseen product analysis
11. Low-popularity product analysis
12. Weak-case analysis

### Popularity Baseline Results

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

| Analysis | Targets |
|----------|--------:|
| No recommendation hit | 25,945 |
| Limited purchase history | 5,793 |
| Cold-start | 5,205 |
| Previously unseen products | 759 |
| Low-popularity products | 1,604 |

Limited purchase history was defined as five or fewer prior training records.

Recall@10 decreased to:

- 0.0257 for targets containing previously unseen products.
- 0.0221 for targets containing low-popularity products.

These results demonstrate the limitations of relying primarily on overall product popularity.

### Stage 8 Outputs

- `stage8_popularity_evaluation_summary.csv`
- `stage8_popularity_cold_start_comparison.csv`
- `stage8_popularity_confidence_intervals.csv`
- `stage8_popularity_weak_case_analysis.csv`

The output files are stored in the results folder.

---

## Stage 8: Final Recommendation Model Comparison

### Stage8_Final_Recommendation_Model_Comparison.ipynb

This notebook compares the three recommendation methods:

1. Popularity-Based Recommendation Baseline
2. Item-to-Item Collaborative Filtering
3. Market-Basket Recommendation Method

The final comparison includes:

- Precision@10
- Recall@10
- Hit Rate@10
- NDCG@10
- Catalog Coverage
- Novelty
- Cold-start performance
- Bootstrap 95% confidence intervals
- Limited-history analysis
- Previously unseen product analysis
- Low-popularity product analysis
- Detailed weak-case comparisons

The comparison examines differences in recommendation accuracy, catalog coverage, novelty, and performance across customer and product scenarios.

The popularity baseline provides a reference for evaluating the Item-to-Item and Market-Basket approaches.

---

## Stage 9: Customer and Data Dashboard Development

### stage9_md_customer_data_dashboard.ipynb

This notebook prepares and validates the customer, product, shopping-pattern, and popularity-recommendation components for the Streamlit dashboard.

The components include:

1. Customer insights and purchasing summaries.
2. Customer purchase histories and journeys.
3. Monthly, daily, and hourly shopping patterns.
4. Popular-product analysis.
5. Interactive date filtering.
6. Customer search using Customer ID.
7. Product search using StockCode or description.
8. Historical Stage 7 popularity recommendations.
9. Recommendation explanations.
10. Stage 8 popularity-baseline performance results.

StockCode is used as the unique product identifier. Representative product descriptions are selected from the most frequently occurring descriptions.

### stage9_md_streamlit_dashboard.ipynb

This notebook develops and tests the Streamlit interface for the customer, data, and popularity-baseline components.

The dashboard supports:

- Interactive date filtering.
- Customer and product searches.
- Customer purchase histories.
- Customer journey information.
- Shopping-pattern visualizations.
- Popular-product analysis.
- Historical Top-10 popularity recommendations.
- Recommendation explanations.
- Popularity-baseline evaluation metrics.
- Bootstrap confidence intervals.
- Cold-start and weak-case analysis.

The MD dashboard components were tested and validated before integration into the final three-model dashboard.

---

## Stage 9: Final Three-Model Streamlit Dashboard

### Stage9_ThreeRecommendations_Streamlit_Dashboard.ipynb

This notebook contains the final integrated Streamlit dashboard for the Online Retail II recommendation system.

The dashboard combines customer and shopping insights with the three recommendation methods.

### Dashboard Features

1. Dataset overview and summary metrics.
2. Interactive date filtering.
3. Customer search and purchase histories.
4. Customer journey and shopping-pattern analysis.
5. Product search and popularity analysis.
6. Popularity-Based Recommendations.
7. Item-to-Item Collaborative Filtering Recommendations.
8. Market-Basket Recommendations.
9. Three-model performance comparison.
10. Precision@10, Recall@10, Hit Rate@10, and NDCG@10.
11. Catalog Coverage and Novelty.
12. Bootstrap 95% confidence intervals.
13. Cold-start analysis.
14. Limited-history analysis.
15. Previously unseen and low-popularity product analysis.
16. Detailed weak-case analysis.
17. Recommendation explanations and diagnostic results.

### Dashboard Validation

The integrated dashboard was developed and tested using Google Colab and Streamlit.

Validation included:

- Dashboard Python syntax checks.
- Customer and product data verification.
- Recommendation-result integration.
- Model-performance integration.
- Bootstrap confidence interval integration.
- Cold-start and limited-history verification.
- Detailed weak-case analysis integration.

The final dashboard provides an interactive environment for exploring purchasing behavior, reviewing recommendations, and comparing the three recommendation methods.

---

## Project Development Status

The main stages of the Online Retail II recommendation-system project have been completed.

### Completed

1. Data collection and cleaning.
2. Exploratory data analysis.
3. Random 80/20 train/test split and verification.
4. Popularity-Based Recommendation Baseline.
5. Item-to-Item Collaborative Filtering.
6. Market-Basket Recommendation Method.
7. Recommendation generation and evaluation.
8. Time-aware popularity-baseline testing.
9. Model-performance evaluation.
10. Bootstrap 95% confidence intervals.
11. Cold-start and weak-case analyses.
12. Final three-model recommendation comparison.
13. Customer and shopping insights dashboard.
14. Integrated three-model Streamlit dashboard.
15. Dashboard testing and validation.

### Remaining Repository Submission Tasks

1. Upload the partner's final recommendation-model notebook.
2. Add the partner's notebook description to this README.
3. Verify that all required project files are included.
4. Complete the final GitHub repository submission.

---

## Required Python Libraries

The project uses:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- streamlit

Python standard-library modules, including os, are also used.

Google Colab was used for notebook development, data processing, and dashboard testing.

---

## Project Purpose

This project investigates whether historical customer purchases can support useful product recommendations without using information from the future.

Three recommendation approaches were developed and evaluated:

1. Popularity-Based Recommendation Baseline
2. Item-to-Item Collaborative Filtering
3. Market-Basket Recommendation Method

The popularity baseline recommends products based on overall purchasing frequency.

Item-to-Item Collaborative Filtering uses relationships between products based on purchasing behavior.

Market-Basket recommendations use product co-occurrence patterns within shopping baskets.

The models were evaluated using recommendation accuracy, catalog coverage, novelty, cold-start performance, bootstrap confidence intervals, and weak-case analyses.

The final Streamlit dashboard integrates customer insights, shopping patterns, recommendation results, model comparisons, and diagnostic analyses.

Together, these components demonstrate different approaches to building and evaluating product recommendation systems using historical retail transactions.
