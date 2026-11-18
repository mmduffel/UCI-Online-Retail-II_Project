# Source Code

This folder contains the Python notebooks and scripts used to prepare, analyze, and model the Online Retail II dataset.

## Current Files

### `UCI_Online_Retail_II_clean.ipynb`

This data-cleaning notebook downloads, loads, combines, cleans, validates, and exports the Online Retail II dataset.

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
2. Randomly splits the cleaned data into 80% training data and 20% testing data.
3. Uses `random_state=42` to make the split reproducible.
4. Verifies the training and testing dataset sizes.
5. Calculates the percentage assigned to each dataset.
6. Confirms that no transaction records were lost during the split.
7. Previews the training and testing datasets.
8. Prepares the shared training and testing data used by both recommendation methods.

The 80% training dataset is used to build the recommendation models. The 20% testing dataset remains separate until model evaluation.

---

### `Online_Retail_Train_Test_Split_Verification_Stage4.ipynb`

This notebook contains the Stage 4 verification of the shared train/test split for the collaborative filtering path.

The notebook:

1. Loads the cleaned Online Retail II dataset.
2. Recreates the same random 80% training and 20% testing split.
3. Uses the same `random_state=42`.
4. Verifies the training and testing dataset sizes.
5. Confirms that the training and testing datasets contain matching columns.
6. Previews the shared training and testing data.
7. Prepares the training data for the collaborative filtering model.
8. Keeps the testing data separate for later evaluation.

Using the same random seed and cleaned dataset ensures that the popularity baseline and collaborative filtering models use a consistent train/test split.

## Stage 4: Random 80/20 Train/Test Split

During Stage 4, the cleaned Online Retail II dataset was randomly divided into:

- **80% training data**
- **20% testing data**

A `random_state` of `42` was used to make the split reproducible.

The number 42 is an arbitrary random seed. Its purpose is to ensure that running the code again on the same cleaned dataset produces the same train/test split.

The training data is used to build the recommendation models. The testing data remains separate during model development and will be used during the model-evaluation stage.

Both recommendation methods use the same split:

1. Popularity-Based Recommendation Model
2. Collaborative Filtering Recommendation Model

Using the same split supports a consistent and fair comparison between the two recommendation methods.

## Stage 4 Dataset Files

The Stage 4 notebooks can generate:

- `online_retail_train_80.csv`
- `online_retail_test_20.csv`

These generated data files are not required to be stored in the GitHub repository if they exceed the repository's file-size limits.

The exact split can be recreated using:

- `test_size=0.20`
- `random_state=42`

---

## Stage 5: Method 1 - Popularity Baseline

### `Stage5_Method1_Popularity_Baseline.ipynb`

This notebook contains Method 1 of Stage 5: the popularity-based recommendation model.

The notebook:

1. Loads the 80% training dataset created during Stage 4.
2. Uses `StockCode` and `Description` to identify products.
3. Determines product popularity by counting how frequently each product appears in the training data.
4. Ranks products from most popular to least popular.
5. Generates the Top 10 popularity-based product recommendations.
6. Saves the Top 10 recommendations for later model evaluation.

The popularity baseline uses only the training dataset to prevent information from the 20% testing dataset from influencing model development.

The generated recommendation file is:

`popularity_top10_recommendations.csv`

This output is stored in the `results` folder and will be used during model evaluation and comparison with the collaborative filtering recommendation method.

---

## Stage 6: Popularity-Based Recommendations

### `Stage6_Popularity_Recommendation.ipynb`

This notebook contains the Stage 6 recommendation-generation process for the popularity-based recommendation model.

The notebook:

1. Loads the 80% training dataset created during Stage 4.
2. Verifies that only the training dataset is used for recommendation generation.
3. Applies the popularity method developed during Stage 5.
4. Determines product popularity by counting how frequently each product appears in the training data.
5. Ranks products from most popular to least popular.
6. Generates the Top 10 popularity-based product recommendations.
7. Formats the final recommendations by `Rank`, `StockCode`, `Description`, and `Popularity_Count`.
8. Saves the final recommendations as `stage6_popularity_top10_recommendations.csv`.

The 20% testing dataset is not used during recommendation generation and remains separate for later model evaluation.

The Stage 6 recommendation output is stored in the `results` folder.

---

## Project Development Status

Stage 4 train/test data preparation has been completed using a random 80% training and 20% testing split.

Stage 5 Method 1, the Popularity-Based Recommendation Model, has been completed. The model uses the 80% training dataset to determine product popularity and rank products.

Stage 6 popularity-based recommendation generation has also been completed. The Top 10 recommendations were generated and clearly formatted using only the 80% training dataset.

### Completed

1. Data cleaning
2. Exploratory data analysis
3. Random 80/20 train/test split
4. Popularity-Based Recommendation Model
5. Top-N popularity-based recommendation generation
6. Stage 6 popularity-based recommendation output

### Remaining Project Work

1. Collaborative Filtering Recommendation Model
2. Collaborative filtering recommendation generation
3. Recommendation testing
4. Model evaluation and comparison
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

The Stage 4 notebooks use the following function from scikit-learn:

`sklearn.model_selection.train_test_split`

Google Colab shell commands are also used to download and extract the original dataset.

---

## Purpose

The notebooks in this folder document the data preparation, exploratory analysis, train/test preparation, recommendation-model development, and recommendation generation for the Online Retail II recommendation system.

The project workflow includes:

1. Data collection
2. Data cleaning
3. Exploratory data analysis
4. Random 80/20 train/test split
5. Recommendation-model development
6. Top-N recommendation generation
7. Recommendation testing
8. Model evaluation and comparison
9. Dashboard development
10. Final project deliverables

Stage 4 established a reproducible random 80% training and 20% testing split using `random_state=42`.

Stage 5 develops two recommendation methods:

1. **Popularity-Based Recommendation Model**
2. **Collaborative Filtering Recommendation Model**

Stage 5 Method 1, the Popularity-Based Recommendation Model, has been completed. The model uses the 80% training dataset to determine product popularity and rank products from most popular to least popular.

Stage 6 used the popularity model to generate and clearly format the final Top 10 product recommendations. These recommendations were produced exclusively from the 80% training dataset. The 20% testing dataset remained separate and was not used during recommendation generation.

The Collaborative Filtering Recommendation Model will provide the second recommendation method.

Both recommendation methods use the same shared training and testing split to support a consistent and fair comparison during later model evaluation.
