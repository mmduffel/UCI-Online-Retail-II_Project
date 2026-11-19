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

The training data is used to build the recommendation models. The testing data remains separate during model development and will be used for later evaluation.

Both recommendation methods use the same split:

1. Popularity-Based Recommendation Model
2. Collaborative Filtering Recommendation Model

Using the same shared split supports a consistent comparison between the two recommendation methods.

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

## Project Development Status

Stage 4 train/test data preparation has been completed using a random 80% training and 20% testing split performed separately within each transaction year. The yearly portions were combined into final datasets containing **621,529 training observations** and **155,385 testing observations**.

Stage 5 Method 1, the Popularity-Based Recommendation Model, has been updated and completed using the corrected Stage 4 training dataset containing **621,529 observations**. The method determines product popularity from the training data and ranks products using `Popularity_Count`.

Stage 6 popularity-based recommendation generation has also been updated and completed using the corrected training dataset. The final Top 10 recommendations were generated and formatted using only the 80% training data.

### Completed

1. Data cleaning
2. Exploratory data analysis
3. Random 80/20 train/test split within each year
4. Stage 4 train/test split verification
5. Popularity-Based Recommendation Model
6. Top-N popularity-based recommendation generation
7. Stage 6 popularity-based recommendation output

### Remaining Project Work

1. Collaborative Filtering Recommendation Model
2. Collaborative filtering recommendation generation
3. Time-aware recommendation testing using only information available before each target purchase
4. Model evaluation and comparison using recommendation recall, ranking quality, catalog coverage, novelty, and cold-start results
5. Dashboard preparation
6. Final model integration

Both recommendation methods use the same shared training and testing split to support a consistent comparison.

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

The notebooks in this folder document the data preparation, exploratory analysis, train/test preparation, recommendation-model development, recommendation generation, testing, and later evaluation for the Online Retail II recommendation system.

The project workflow includes:

1. Data collection
2. Data cleaning
3. Exploratory data analysis
4. Random 80/20 train/test split within each year
5. Train/test split verification
6. Recommendation-model development
7. Top-N recommendation generation
8. Time-aware recommendation testing
9. Model evaluation and comparison
10. Dashboard development
11. Final project deliverables

Stage 4 established a reproducible random 80% training and 20% testing split separately within each transaction year using `random_state=42`. The yearly portions were then combined into the shared training and testing datasets used by both recommendation methods.

Stage 5 develops two recommendation methods:

1. **Popularity-Based Recommendation Model**
2. **Collaborative Filtering Recommendation Model**

Stage 5 Method 1, the Popularity-Based Recommendation Model, has been completed using the corrected 621,529-record training dataset. The method uses only the 80% training data to determine product popularity and rank products from most popular to least popular.

Stage 6 uses the popularity method to generate and clearly format the final Top 10 product recommendations using the updated 621,529-record training dataset. These recommendations are produced exclusively from the 80% training data, while the 20% testing data remains separate and is not used during recommendation generation.

During the later evaluation stage, recommendation inputs will be restricted to information available before each evaluated target purchase. The popularity method will serve as the required simple baseline comparison against the second recommendation method.
The Collaborative Filtering Recommendation Model will provide the second recommendation method.

Both recommendation methods use the same shared training and testing split to support a consistent comparison during later model evaluation.
