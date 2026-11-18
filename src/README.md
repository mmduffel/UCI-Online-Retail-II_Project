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

The EDA examines customer, product, transaction, geographic, and time-based purchasing patterns.

The analysis also evaluates customer-product interactions that will support the development and evaluation of the recommendation methods.

---

### `Online_Retail_Train_Test_Split_Stage4.ipynb`

This notebook contains the Stage 4 random train/test data preparation for the recommendation system.

The notebook:

- Loads the cleaned Online Retail II dataset.
- Randomly splits the cleaned data into 80% training data and 20% testing data.
- Uses `random_state=42` to make the split reproducible.
- Verifies the training and testing dataset sizes.
- Calculates the percentage assigned to each dataset.
- Confirms that no transaction records were lost during the split.
- Previews the training and testing datasets.
- Prepares the shared training and testing data that will be used by both recommendation methods.

The 80% training dataset will be used to build the recommendation models. The 20% testing dataset will remain separate until model evaluation.

---

### `Online_Retail_Train_Test_Split_Verification_Stage4.ipynb`

This notebook contains the Stage 4 verification of the shared train/test split for the collaborative filtering path.

The notebook:

- Loads the cleaned Online Retail II dataset.
- Recreates the same random 80% training and 20% testing split.
- Uses the same `random_state=42`.
- Verifies the training and testing dataset sizes.
- Confirms that the training and testing datasets contain matching columns.
- Previews the shared training and testing data.
- Prepares the training data for the collaborative filtering model.
- Keeps the testing data separate for later evaluation.

Using the same random seed and cleaned dataset ensures that the popularity baseline and collaborative filtering models use a consistent train/test split.

---

## Stage 4: Random 80/20 Train/Test Split

During Stage 4, the cleaned Online Retail II dataset was randomly divided into:

- **80% training data**
- **20% testing data**

A `random_state` of `42` was used to make the split reproducible.

The number 42 is an arbitrary random seed. Its purpose is to ensure that running the code again on the same cleaned dataset produces the same train/test split.

The training data will be used to build the recommendation models. The testing data will remain separate during model development and will be used during the model-evaluation stage.

Both recommendation methods will use the same split:

1. Popularity-Based Recommendation Model
2. Collaborative Filtering Recommendation Model

Using the same split supports a consistent and fair comparison between the two recommendation methods.

## Stage 4 Dataset Files

The Stage 4 notebooks can generate the following files:

- `online_retail_train_80.csv`
- `online_retail_test_20.csv`

These generated data files are not required to be stored in the GitHub repository if they exceed the repository's file-size limits.

The exact split can be recreated by running the Stage 4 notebooks with:

- `test_size=0.20`
- `random_state=42`

---
Stage 5: Method 1 - Popularity Baseline
Stage5_Method1_Popularity_Baseline.ipynb

This notebook contains Method 1 of Stage 5: the popularity-based recommendation model.

The notebook:

Loads the 80% training dataset created during Stage 4.
Uses StockCode and Description to identify products.
Determines product popularity by counting how frequently each product appears in the training data.
Ranks products from most popular to least popular.
Generates the Top 10 popularity-based product recommendations.
Saves the Top 10 recommendations for later model evaluation.
The popularity baseline uses only the training dataset to prevent information from the 20% testing dataset from influencing model development.

The generated recommendation file is:

popularity_top10_recommendations.csv

This output will be used during the model-evaluation stage to compare the popularity baseline with the collaborative filtering recommendation method.

## Planned Source Files

Stage 4 train/test data preparation has been completed using a random 80% training and 20% testing split.

Stage 5 Method 1, the Popularity-Based Recommendation Model, has also been completed. The model uses the 80% training dataset to determine product popularity, rank products, and generate Top-10 recommendations.

Completed:
1. Popularity-Based Recommendation Model
2. Top-N recommendation generation for the popularity baseline

Additional notebooks or scripts will be added for:
1. Collaborative Filtering Recommendation Model
2. Recommendation testing
3. Model evaluation and comparison
4. Dashboard preparation
5. Final model integration

Both recommendation methods will use the same training and testing split to support a consistent comparison.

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

The notebooks in this folder document the data preparation, exploratory analysis, train/test preparation, and recommendation-model development for the Online Retail II recommendation system.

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

Stage 5 Method 1, the Popularity-Based Recommendation Model, has been completed. The model uses the 80% training dataset to determine product popularity, rank products, and generate Top-10 recommendations.

The Collaborative Filtering Recommendation Model will provide the second recommendation method.

Both recommendation methods use the same shared training and testing split to support a consistent and fair comparison during model evaluation.
