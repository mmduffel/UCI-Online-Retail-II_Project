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

The training dataset is used to build the recommendation models. The testing dataset remains separate for later model evaluation.

---

### `Online_Retail_Train_Test_Split_Verification_Stage4.ipynb`

This notebook independently verifies the Stage 4 shared train/test split used by both recommendation methods.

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

Using the same cleaned dataset, year-by-year splitting procedure, and `random_state=42` ensures that the popularity baseline and collaborative filtering methods use a consistent train/test split.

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

Because the Stage 4 split is random rather than chronological, Stage 7 explicitly enforces time order during testing. For every evaluated target purchase, recommendation inputs are restricted to training transactions occurring strictly before the target `InvoiceDate`.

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
7. Saves the Top 10 recommendations for later model evaluation and comparison.

The popularity baseline uses only the training dataset. The 20% testing dataset is not used to calculate product popularity or generate recommendations.

The generated recommendation file is:

`stage5_popularity_top10_recommendations.csv`

This output is stored in the `results` folder and will be used during later model evaluation and comparison with the collaborative filtering recommendation method.

Time-order constraints will be applied during the evaluation stage so that only information available before each evaluated target purchase is used for prediction.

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

The 20% testing dataset is not used to calculate product popularity or generate recommendations and remains separate for later model evaluation.

The Stage 6 recommendation output is stored in the `results` folder.

During evaluation, time-order constraints will be applied so that only information available before each evaluated target purchase is used for prediction.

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
- **Preliminary Hit Rate@10: 0.1515**
- **Future-information violations: 0**

The single target with fewer than 10 recommendations occurred at the earliest available transaction timestamp, when no earlier training transactions were available for recommendation generation.

Cold-start targets were retained for later analysis rather than removed.

The preliminary Hit Rate@10 is included as a Stage 7 testing result. Full recommendation metrics will be calculated during Stage 8.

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

The Stage 7 output is stored in the `results` folder and will be used during Stage 8 to calculate the full popularity-baseline evaluation metrics.

---

## Project Development Status

Stage 4 train/test preparation has been completed using a random 80% training and 20% testing split performed separately within each transaction year. The final shared datasets contain **621,529 training observations** and **155,385 testing observations**.

Stage 5 Method 1, the Popularity-Based Recommendation Baseline, has been completed using the corrected Stage 4 training dataset.

Stage 6 popularity-based recommendation generation has been completed. The final Top 10 popularity recommendations were generated exclusively from eligible training data.

Stage 7 popularity-baseline testing has been completed using a time-aware testing process. A total of **30,578 target invoices** were evaluated, including **5,205 cold-start targets**. The testing process produced **4,633 recommendation hits** and a preliminary **Hit Rate@10 of 0.1515**. Final leakage validation confirmed **0 future-information violations**.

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

### Remaining Project Work

1. Item-to-Item Collaborative Filtering Model
2. Item-to-item recommendation generation and testing
3. Market-Basket Recommendation Method
4. Market-basket recommendation generation and testing
5. Stage 8 popularity evaluation
6. Precision@10, Recall@10, Hit Rate@10, and NDCG@10
7. Catalog coverage and novelty analysis
8. Cold-start evaluation
9. Bootstrap uncertainty ranges
10. Weak-case/error analysis
11. Final model comparison
12. Streamlit dashboard
13. Final report, ethics and limitations
14. Presentation and demonstration

---

## Required Python Libraries

The current notebooks use:

- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `os`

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

Stage 6 used the popularity method to generate and format the final Top 10 popularity-based product recommendations. These recommendations were generated exclusively from the updated training data, while the 20% testing dataset remained separate and was not used during recommendation generation.

Stage 7 completed time-aware testing of the popularity baseline against held-out target purchases. The 20% testing data was organized into **30,578 customer-invoice target purchases**. For every evaluated target, recommendation inputs were restricted to training transactions occurring strictly before the target `InvoiceDate`.

Stage 7 identified **5,205 cold-start targets (17.02%)** and **4,633 targets with at least one recommendation hit**, producing a preliminary **Hit Rate@10 of 0.1515**. Final validation found **0 future-information violations**, confirming that target or future transaction information was not used to generate the evaluated recommendations.

The Stage 7 target-level results were saved as `stage7_popularity_test_results.csv` for use during Stage 8.

Stage 8 will calculate the full popularity-baseline evaluation metrics, including:

- Precision@10
- Recall@10
- Hit Rate@10
- NDCG@10
- Catalog Coverage
- Novelty
- Cold-start performance
- Bootstrap uncertainty ranges
- Weak-case and error analysis

The popularity method serves as the required simple baseline for comparison with the stronger Item-to-Item Collaborative Filtering and Market-Basket recommendation methods.

All recommendation methods will use the same shared Stage 4 testing framework and consistent evaluation rules to support a fair comparison.
