# Source Code

This folder contains the Python notebooks and scripts used to prepare, analyze, and model the Online Retail II dataset.

## Current Files

### `UCI_Online_Retail_II_clean.ipynb`

This data-cleaning notebook downloads, loads, combines, cleans, validates, and exports the Online Retail II dataset.

The original Excel workbook contains two worksheets:

1. `Year 2009-2010`
2. `Year 2010-2011`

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
13. Converted and validated `InvoiceDate` in datetime format and confirmed that no invalid or missing transaction dates remained.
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
- **0 invalid or missing transaction dates**

The transaction dates range from:

- **Earliest:** December 1, 2009
- **Latest:** December 9, 2011

## Output File

The cleaning notebook creates:

`online_retail_clean.csv`

The cleaned CSV file is approximately 67 MB and is not included in this repository due to file-size limitations.

The cleaned dataset can be reproduced by running:

`UCI_Online_Retail_II_clean.ipynb`

---

### `UCI_Online_Retail_II_EDA.ipynb`

This notebook contains the exploratory data analysis, or EDA, of the cleaned dataset.

The analysis includes:

1. Dataset overview and descriptive statistics
2. Customer purchasing behavior
3. Customer transaction frequency and spending
4. Average purchase amount
5. Repeat customer analysis
6. Customer-product purchasing behavior
7. Shopping basket analysis
8. Product popularity and revenue analysis
9. Monthly revenue and transaction trends
10. Seasonal purchasing analysis
11. Country-level transaction analysis
12. Customer-product interaction analysis
13. Customer-product matrix sparsity
14. EDA visualizations and summary findings

The EDA examines customer, product, transaction, geographic, and time-based purchasing patterns.

The analysis also evaluates customer-product interactions that support the development and evaluation of the recommendation methods.

---

### `Online_Retail_Train_Test_Split_Stage4.ipynb`

This notebook contains the Stage 4 random train/test data preparation for the recommendation system.

The notebook:

1. Loads the cleaned Online Retail II dataset.
2. Converts `InvoiceDate` to datetime and identifies the transaction year.
3. Separates transactions by year.
4. Randomly splits the transactions within each year into 80% training data and 20% testing data.
5. Uses `random_state=42` to make each random split reproducible.
6. Combines the yearly training portions into one final training dataset.
7. Combines the yearly testing portions into one final testing dataset.
8. Verifies the final training and testing dataset sizes.
9. Calculates the overall percentage assigned to each dataset.
10. Confirms that no transaction records were lost.
11. Previews the final training and testing datasets.
12. Exports the generated training and testing datasets for use by the recommendation methods.

The final combined training dataset contains **621,529 observations**, while the final combined testing dataset contains **155,385 observations**.

The training dataset is used to build the recommendation models. The testing dataset remains separate for model evaluation.

---

### `Online_Retail_Train_Test_Split_Verification_Stage4.ipynb`

This notebook independently verifies the Stage 4 shared train/test split used by the recommendation methods.

The notebook:

1. Loads the cleaned Online Retail II dataset.
2. Recreates the random 80/20 split separately within each year using `random_state=42`.
3. Verifies the individual 80/20 splits for 2009, 2010, and 2011.
4. Confirms that the combined datasets contain 621,529 training observations and 155,385 testing observations.
5. Confirms that no transaction records were lost.
6. Verifies that the training and testing datasets contain the same eight original columns.
7. Confirms that no original transaction record appears in both the training and testing datasets.
8. Previews the shared training and testing data.
9. Confirms that the split is ready for recommendation-model development and evaluation.

Using the same cleaned dataset, year-by-year splitting procedure, and `random_state=42` ensures that the recommendation methods use a consistent train/test split.

---

## Stage 4: Random 80/20 Train/Test Split by Year

During Stage 4, the cleaned Online Retail II dataset was separated by transaction year. Transactions within each year were then randomly divided into:

- **80% training data**
- **20% testing data**

A `random_state` of `42` was used to make each random split reproducible.

The year-by-year splits were:

| Year | Total Rows | Training Rows | Testing Rows |
|---|---:|---:|---:|
| 2009 | 30,216 | 24,172 | 6,044 |
| 2010 | 380,966 | 304,772 | 76,194 |
| 2011 | 365,732 | 292,585 | 73,147 |

After combining the yearly portions, the final datasets contain:

- **Total observations: 776,914**
- **Training observations: 621,529**
- **Testing observations: 155,385**
- **Overall training percentage: 80.0%**
- **Overall testing percentage: 20.0%**

The verification notebook also confirmed:

- Each year uses approximately an 80/20 split.
- No records were lost.
- The training and testing datasets contain matching original columns.
- No original records overlap between the training and testing datasets.

The training data is used to build the recommendation methods, while the testing data remains separate from model development and recommendation generation.

The following recommendation methods use the same shared Stage 4 training/testing framework:

1. **Popularity-Based Recommendation Model**
2. **Item-to-Item Collaborative Filtering Model**
3. **Market-Basket Recommendation Method**

Using the same Stage 4 framework supports a consistent and fair comparison across the recommendation methods.

Because the Stage 4 split is random rather than chronological, Stage 7 explicitly enforced time order during popularity-baseline testing. For every evaluated target purchase, recommendation inputs were restricted to training transactions occurring strictly before the target `InvoiceDate`.

The completed Stage 7 popularity-baseline testing confirmed **0 future-information violations**, providing evidence that target or future purchase information was not used to generate the evaluated popularity recommendations.

---

## Stage 4 Dataset Files

The Stage 4 notebook generates:

- `online_retail_train_80.csv`
- `online_retail_test_20.csv`

The generated files are not stored in this repository because the training dataset exceeds the repository file-size limit.

Both datasets can be reproduced by running `Online_Retail_Train_Test_Split_Stage4.ipynb` using the cleaned dataset.

The split is recreated by:

1. Grouping transactions by year.
2. Applying `test_size=0.20` separately within each year.
3. Using `random_state=42`.
4. Combining the resulting yearly training portions.
5. Combining the resulting yearly testing portions.

---

## Stage 5: Method 1 - Popularity Baseline

### `Stage5_Method1_Popularity_Baseline.ipynb`

This notebook contains Method 1 of Stage 5: the popularity-based recommendation model.

The notebook:

1. Loads the updated 80% training dataset generated from the year-by-year random train/test split in Stage 4.
2. Verifies that the training dataset contains **621,529 transaction records**.
3. Uses `StockCode` and `Description` to identify products.
4. Determines product popularity by counting how frequently each `StockCode` and `Description` combination appears in the training data.
5. Ranks products from most popular to least popular using `Popularity_Count`.
6. Generates the Top 10 popularity-based product recommendations.
7. Saves the Top 10 recommendations for model evaluation and comparison.

The popularity baseline uses only the training dataset. The 20% testing dataset is not used to calculate product popularity or generate recommendations.

The generated recommendation file is:

`stage5_popularity_top10_recommendations.csv`

This output is stored in the `results` folder and supports the popularity baseline and later comparison with the collaborative filtering recommendation method.

During evaluation, time-order constraints were applied so that only information available before each evaluated target purchase was used for prediction.

---

## Stage 6: Popularity-Based Recommendations

### `Stage6_Popularity_Recommendation.ipynb`

This notebook contains the Stage 6 recommendation-generation process for the popularity-based recommendation method.

The notebook:

1. Loads the updated 80% training dataset generated during Stage 4.
2. Verifies that the training dataset contains **621,529 transaction records**.
3. Verifies that only the training dataset is used for recommendation generation.
4. Applies the popularity method developed during Stage 5.
5. Determines product popularity by counting how frequently each `StockCode` and `Description` combination appears in the training data.
6. Ranks products from most popular to least popular using `Popularity_Count`.
7. Generates the Top 10 popularity-based product recommendations.
8. Formats the final recommendations using `Rank`, `StockCode`, `Description`, and `Popularity_Count`.
9. Saves the final recommendations as `stage6_popularity_top10_recommendations.csv`.

The 20% testing dataset was not used to calculate product popularity or generate recommendations and remained separate for model evaluation.

The Stage 6 recommendation output is stored in the `results` folder.

During evaluation, time-order constraints were applied so that only information available before each evaluated target purchase was used for prediction.

---

## Stage 7: Popularity Baseline Testing

### `Stage7_Popularity_Testing.ipynb`

This notebook contains the Stage 7 testing process for the popularity-based recommendation baseline.

The notebook evaluates the popularity baseline using the shared 20% testing dataset created during Stage 4.

The notebook:

1. Loads the updated Stage 4 training and testing datasets.
2. Verifies the expected dataset sizes:
   - **Training: 621,529 transaction records**
   - **Testing: 155,385 transaction records**
3. Validates the expected columns, missing values, and `InvoiceDate` data type.
4. Uses `K = 10` as the primary Top-K evaluation setting.
5. Groups the testing data into customer-invoice target purchases.
6. Creates **30,578 target invoices** for evaluation.
7. Identifies the actual products purchased in each target invoice.
8. Identifies cold-start targets where the customer has no eligible training history before the target purchase.
9. Enforces time-aware testing so recommendation inputs occur strictly before each target purchase.
10. Generates time-aware Top-10 popularity recommendations using eligible historical training data only.
11. Compares recommended products with the products actually purchased in each target invoice.
12. Records matched products and recommendation hits.
13. Validates that no future information was used.
14. Saves the target-level results for Stage 8 evaluation.

### Time-Aware Testing Rule

Because the Stage 4 train/test split was random within each year rather than chronological, Stage 7 explicitly enforces time order during testing.

For each target purchase, only training transactions satisfying:

`InvoiceDate < Target_Date`

are eligible to influence the popularity recommendations.

The target transaction itself, other testing transactions, training transactions occurring at the same time as the target, and future training transactions are excluded from recommendation inputs.

### Stage 7 Results

The final Stage 7 validation produced:

- **Evaluated target invoices: 30,578**
- **Eligible targets with prior training history: 25,373**
- **Cold-start targets: 5,205**
- **Cold-start percentage: 17.02%**
- **Targets with 10 recommendations: 30,577**
- **Targets with fewer than 10 recommendations: 1**
- **Targets with at least one recommendation hit: 4,633**
- **Hit Rate@10: 0.1515**
- **Future-information violations: 0**

The single target with fewer than 10 recommendations occurred at the earliest available transaction timestamp, when no earlier training transactions were available for recommendation generation.

Cold-start targets were retained for later analysis rather than removed.

The Hit Rate@10 was included as a Stage 7 testing result and was confirmed during the full Stage 8 popularity-baseline evaluation.

### Stage 7 Output

The notebook generates:

`stage7_popularity_test_results.csv`

The output contains:

- `Customer ID`
- `Invoice`
- `Target_Date`
- `Actual_Products`
- `Actual_Product_Count`
- `Recommendations`
- `Recommendation_Count`
- `Matched_Products`
- `Hit`
- `Cold_Start`

The Stage 7 output is stored in the `results` folder and was used during Stage 8 to calculate the full popularity-baseline evaluation metrics.

---

## Stage 8: Popularity Baseline Evaluation

### `Stage_8_Popularity_Baseline_Evaluation.ipynb`

This notebook contains the Stage 8 evaluation of the popularity-based recommendation baseline.

The notebook:

1. Loads the Stage 7 target-level popularity testing results.
2. Evaluates the popularity baseline using `K = 10`.
3. Calculates Precision@10, Recall@10, Hit Rate@10, and NDCG@10.
4. Calculates Catalog Coverage and Novelty@10.
5. Evaluates cold-start performance.
6. Compares cold-start and non-cold-start recommendation performance.
7. Calculates bootstrap 95% confidence intervals for Recall@10, Hit Rate@10, and NDCG@10 using 1,000 bootstrap resamples.
8. Analyzes targets with no recommendation hits.
9. Evaluates customers with very limited prior purchase history, defined as five or fewer prior training records.
10. Evaluates targets containing previously unseen products.
11. Evaluates targets containing low-popularity products.
12. Saves the Stage 8 evaluation, uncertainty, and weak-case results for later model comparison.

### Stage 8 Popularity Results

The popularity baseline produced:

- **Precision@10: 0.0170 (1.70%)**
- **Recall@10: 0.0403 (4.03%)**
- **Hit Rate@10: 0.1515 (15.15%)**
- **NDCG@10: 0.0328**
- **Catalog Coverage: 0.0172 (1.72%)**
- **Novelty@10: 8.3802**
- **Cold-Start Rate: 0.1702 (17.02%)**

The popularity baseline recommended 79 unique products from the 4,593-product training catalog.

### Bootstrap 95% Confidence Intervals

Using 1,000 bootstrap resamples:

- **Recall@10: 0.0388 to 0.0418**
- **Hit Rate@10: 0.1477 to 0.1557**
- **NDCG@10: 0.0317 to 0.0340**

### Weak-Case Analysis

The Stage 8 weak-case analysis found:

- **25,945 targets (84.85%)** had no recommendation hit.
- **5,793 targets (18.94%)** had five or fewer prior training records.
- **5,205 targets (17.02%)** were cold-start cases.
- **759 targets (2.48%)** contained at least one previously unseen product.
- **1,604 targets (5.25%)** contained at least one low-popularity product.
- Recall@10 decreased to **0.0257** for targets containing previously unseen products.
- Recall@10 decreased to **0.0221** for targets containing low-popularity products.

The results show that the popularity baseline is less effective at retrieving new, previously unseen, and low-popularity products. Performance remained relatively stable for cold-start and limited-history customers because the popularity method relies on overall product popularity rather than primarily on individual customer history.

### Stage 8 Output

The notebook generates:

- `stage8_popularity_evaluation_summary.csv`
- `stage8_popularity_cold_start_comparison.csv`
- `stage8_popularity_confidence_intervals.csv`
- `stage8_popularity_weak_case_analysis.csv`

These files are stored in the `results` folder.

The final direct comparison with the personalized recommendation method will be completed after the personalized-model results are available.

---

## Stage 9: Dashboard Development

### `stage9_md_customer_data_dashboard.ipynb`

This notebook contains the Stage 9 development and validation of the MD customer, data, and popularity-baseline components for the recommendation-system dashboard.

The notebook builds and validates:

1. Customer insights and customer-level summaries
2. Customer purchase histories
3. Customer journey and invoice-level purchase information
4. Monthly purchase and shopping patterns
5. Day-of-week shopping patterns
6. Hourly shopping patterns
7. Popular-product analysis
8. Date-filtering functionality
9. Customer search
10. Product search
11. Stage 7 popularity recommendation integration
12. Short explanations for popularity-based recommendations
13. Stage 8 popularity-baseline model-performance integration

### Customer and Product Dashboard Preparation

The notebook prepares customer-level information including:

- total transactions
- total items purchased
- total spending
- number of unique products purchased
- first purchase date
- last purchase date
- customer purchase duration
- customer country

Product popularity is summarized using:

- unique transaction count
- total quantity purchased
- total sales
- number of unique customers

Because some StockCodes contain multiple historical product descriptions, StockCode is treated as the unique product identifier. The most frequently occurring description is used as the representative description for dashboard display.

### Date Filtering and Search

A reusable date-filter function allows customer, transaction, product, item, and sales information to be recalculated for a selected time period.

Reusable customer and product search functionality was also developed.

Customer search supports retrieval of customer purchase information using Customer ID.

Product search supports lookup using either:

- StockCode
- product-description text

### Popularity Recommendation Integration

The Stage 7 target-level recommendation results were integrated into the Stage 9 dashboard workflow.

The Stage 7 results contain:

- **30,578 recommendation targets**
- **30,577 targets with available recommendations**
- historical Top-10 popularity recommendations
- target invoice and target date information
- recommendation hits
- cold-start indicators

The pipe-separated recommendation results were converted into dashboard-ready product lists and linked with representative product descriptions.

The dashboard also provides short explanations for popularity recommendations using historical product popularity, including transaction frequency and the number of unique customers purchasing each product.

The explanations describe the popularity-based logic without implying that the recommendations are personalized to an individual customer's preferences.

### Popularity Baseline Model Performance

Stage 8 popularity-baseline evaluation results were integrated for later display in the dashboard.

The integrated performance information includes:

- Precision@10
- Recall@10
- Hit Rate@10
- NDCG@10
- Catalog Coverage
- Novelty@10
- Cold-Start Rate
- bootstrap 95% confidence intervals
- cold-start comparison
- weak-case analysis

The MD Stage 9 components were validated before being transferred into the Streamlit dashboard interface.

The completed customer/data and popularity components will later be integrated with the personalized recommendation and product-relationship components for the final dashboard and model comparison.

### `stage9_md_streamlit_dashboard.ipynb`

This notebook develops and tests the Streamlit interface for the MD customer, data, and popularity-baseline components of the Stage 9 recommendation-system dashboard.

The notebook converts the validated Stage 9 Python components into an interactive Streamlit dashboard.

The Streamlit dashboard includes:

1. Overview metrics
2. Interactive date filtering
3. Customer search and customer insights
4. Customer purchase histories
5. Customer journey information
6. Monthly purchase patterns
7. Day-of-week shopping patterns
8. Hourly shopping patterns
9. Top-10 popular products
10. Product search by StockCode or description
11. Stage 7 popularity recommendation results
12. Short explanations for popularity recommendations
13. Stage 8 popularity-baseline model-performance results

### Interactive Dashboard Features

The date filter dynamically updates:

- total customers
- total transactions
- unique products
- total sales
- available customer selections
- customer-level metrics
- customer purchase histories
- shopping-pattern charts
- popular-product results
- product-search results

Customer search allows a selected Customer ID to be explored through:

- transaction count
- items purchased
- total spending
- unique products
- country
- first and last purchase dates
- invoice-level customer journey
- detailed product-level purchase history

Product search supports lookup using either a StockCode or product-description text.

### Popularity Recommendations

The dashboard integrates the historical Stage 7 popularity-baseline test results.

For a selected customer, the recommendation section displays:

- target invoice
- target date
- Top-10 popularity recommendations
- StockCode
- product description
- a short explanation of why each product was recommended

The recommendation explanations use historical product popularity, including transaction frequency and the number of unique customers who purchased each product.

The historical Stage 7 recommendation results are displayed separately from the interactive date-filtered customer and product analysis.

### Model Performance

The dashboard integrates the Stage 8 popularity-baseline evaluation results, including:

- Precision@10
- Recall@10
- Hit Rate@10
- NDCG@10
- Catalog Coverage
- Novelty@10
- Cold-Start Rate
- 95% confidence intervals
- cold-start comparison
- weak-case analysis

### Streamlit Validation

The MD Streamlit dashboard was tested end-to-end.

Validation confirmed that:

- date filters correctly update dashboard metrics
- customer search returns the expected customer information
- customer journey and purchase-history tables load correctly
- shopping-pattern charts respond to the selected time period
- popular-product results respond to the selected time period
- product search returns the expected product information
- Stage 7 popularity recommendations load correctly
- recommendation explanations display correctly
- Stage 8 model-performance results display correctly

The MD Streamlit components are ready for later integration with the personalized recommendation, product-relationship, and model-comparison components.

---

## Project Development Status

Stage 4 train/test preparation has been completed using a random 80% training and 20% testing split performed separately within each transaction year. The final shared datasets contain **621,529 training observations** and **155,385 testing observations**.

Stage 5 Method 1, the Popularity-Based Recommendation Baseline, has been completed using the corrected Stage 4 training dataset.

Stage 6 popularity-based recommendation generation has been completed. The final Top 10 popularity recommendations were generated using the training data.

Stage 7 popularity-baseline testing has been completed using a time-aware testing process. A total of **30,578 target invoices** were evaluated, including **5,205 cold-start targets**. The testing process produced **4,633 targets with at least one recommendation hit** and a **Hit Rate@10 of 0.1515**. Final leakage validation confirmed **0 future-information violations**.

Stage 8 popularity-baseline evaluation has been completed. The evaluation calculated Precision@10, Recall@10, Hit Rate@10, NDCG@10, Catalog Coverage, Novelty@10, cold-start performance, bootstrap 95% confidence intervals, and weak-case results.

The MD portion of Stage 9 dashboard development has been completed. Customer insights, customer purchase histories, customer journey information, purchase and shopping patterns, popular products, date filtering, customer and product search, Stage 7 popularity recommendation results, recommendation explanations, and Stage 8 popularity-baseline performance results have been developed and validated for integration into the Streamlit dashboard.

### Completed

1. Data cleaning
2. Exploratory data analysis
3. Customer purchase-history and shopping-basket analysis
4. Random 80/20 train/test split within each year
5. Stage 4 train/test split verification
6. Popularity-Based Recommendation Model
7. Top-N popularity-based recommendation generation
8. Stage 7 time-aware popularity testing
9. Stage 7 testing-result export and validation
10. Stage 8 popularity-baseline evaluation
11. Precision@10, Recall@10, Hit Rate@10, and NDCG@10 evaluation
12. Catalog Coverage and Novelty@10 analysis
13. Cold-start evaluation
14. Bootstrap 95% confidence intervals
15. Popularity-baseline weak-case analysis
16. Stage 9 MD customer and data dashboard development
17. Customer purchase-history and customer-journey dashboard preparation
18. Interactive date-filtering functionality
19. Customer and product search functionality
20. Popular-product dashboard analysis
21. Stage 7 popularity-recommendation dashboard integration
22. Popularity-recommendation explanations
23. Stage 8 popularity-baseline performance integration
24. Stage 9 MD Streamlit dashboard development and end-to-end validation

### Remaining Project Work

1. Item-to-Item Collaborative Filtering Model
2. Item-to-item recommendation generation and testing
3. Market-Basket Recommendation Method
4. Market-basket recommendation generation and testing
5. Cases where the popularity baseline succeeds but the personalized method fails
6. Cases where the personalized method succeeds but the popularity baseline fails
7. Final model comparison
8. Integration of MD and partner Streamlit dashboard components
9. Final report, ethics, and limitations
10. Presentation and demonstration

---

## Required Python Libraries

The current notebooks use:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `os`
- `streamlit`

The Stage 4 notebooks use:

`sklearn.model_selection.train_test_split`

Google Colab shell commands are also used to download and extract the original dataset.

---

## Purpose

The notebooks in this folder document the data preparation, exploratory analysis, train/test preparation, recommendation-model development, recommendation generation, time-aware testing, and evaluation for the Online Retail II recommendation system.

The project workflow includes:

1. Data collection
2. Data cleaning
3. Exploratory data analysis
4. Customer histories and shopping-basket analysis
5. Random 80/20 train/test split within each year
6. Train/test split verification
7. Recommendation-model development
8. Top-N recommendation generation
9. Time-aware recommendation testing
10. Recommendation evaluation and comparison
11. Dashboard development
12. Final project deliverables

Stage 4 established a reproducible random 80% training and 20% testing split separately within each transaction year using `random_state=42`. The yearly portions were combined into a shared training dataset containing **621,529 observations** and a shared testing dataset containing **155,385 observations**.

Stage 5 includes three recommendation methods:

1. **Popularity-Based Recommendation Model**
2. **Item-to-Item Collaborative Filtering Model**
3. **Market-Basket Recommendation Method**

Stage 5 Method 1, the Popularity-Based Recommendation Model, has been completed using the corrected 621,529-record training dataset. The popularity method uses only the training data to calculate product popularity and rank products from most popular to least popular.

Stage 6 used the popularity method to generate and format the final Top 10 popularity-based product recommendations. These recommendations were generated from the training data, while the 20% testing dataset remained separate from recommendation generation.

Stage 7 completed time-aware testing of the popularity baseline against held-out target purchases. The 20% testing data was organized into **30,578 customer-invoice target purchases**. For every evaluated target, recommendation inputs were restricted to training transactions occurring strictly before the target `InvoiceDate`.

Stage 7 identified **5,205 cold-start targets (17.02%)** and **4,633 targets with at least one recommendation hit**, producing a **Hit Rate@10 of 0.1515**. Final validation found **0 future-information violations**, confirming that target or future transaction information was not used to generate the evaluated recommendations.

The Stage 7 target-level results were saved as `stage7_popularity_test_results.csv` and used during Stage 8.

Stage 8 completed the full popularity-baseline evaluation. The evaluation produced:

- **Precision@10: 0.0170 (1.70%)**
- **Recall@10: 0.0403 (4.03%)**
- **Hit Rate@10: 0.1515 (15.15%)**
- **NDCG@10: 0.0328**
- **Catalog Coverage: 0.0172 (1.72%)**
- **Novelty@10: 8.3802**
- **Cold-Start Rate: 0.1702 (17.02%)**

Bootstrap 95% confidence intervals were also calculated using 1,000 bootstrap resamples:

- **Recall@10: 0.0388 to 0.0418**
- **Hit Rate@10: 0.1477 to 0.1557**
- **NDCG@10: 0.0317 to 0.0340**

Weak-case analysis showed that the popularity baseline had greater difficulty retrieving previously unseen and low-popularity products. Recall@10 decreased to **0.0257** for targets containing previously unseen products and **0.0221** for targets containing low-popularity products. Performance remained relatively stable for cold-start and limited-history targets.

The popularity method serves as the required simple baseline for comparison with the stronger Item-to-Item Collaborative Filtering and Market-Basket recommendation methods.

The direct model comparison will be completed after the personalized recommendation methods have been evaluated. All recommendation methods will use the same shared Stage 4 testing framework and consistent evaluation rules to support a fair comparison.

Stage 9 extends the completed popularity-baseline work into an interactive dashboard workflow. The MD portion includes customer insights, purchase-history and customer-journey exploration, shopping-pattern analysis, date filtering, popular products, customer and product search, historical Stage 7 popularity recommendations, recommendation explanations, and Stage 8 popularity-baseline performance results.

The MD Streamlit components have been developed and tested end-to-end. These components will later be integrated with the personalized recommendation, product-relationship, and model-comparison components to create the final combined dashboard.
