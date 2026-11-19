# UCI Online Retail II Project

## Project Overview

This project analyzes online shopping behavior and develops a recommendation system using the UCI Online Retail II dataset.

The project examines customer purchasing patterns, shopping baskets, product popularity, customer-product interactions, and product relationships. Recommendation methods are developed and compared to determine how past purchasing behavior can support useful product recommendations.

The project includes a popularity-based baseline, item-to-item collaborative filtering, and market-basket recommendations. The final recommendation methods will be evaluated using held-out purchase data and recommendation-specific metrics.

## Dataset

The project uses the UCI Online Retail II dataset, which contains transaction records from a UK-based online retailer covering December 2009 through December 2011.

The original dataset contains two worksheets:

- `Year 2009-2010`
- `Year 2010-2011`

Both worksheets are combined before data cleaning and analysis.

The cleaned dataset contains:

- **776,914 transaction records**
- **8 original variables**
- **0 missing values**
- **0 duplicate rows**
- **0 canceled transactions**
- **0 zero or negative quantities**
- **0 zero or negative prices**
- **0 invalid or missing transaction dates**

## Data Dictionary

A complete data dictionary is available in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

The data dictionary documents:

- original dataset variables
- project-derived variables
- dataset source and citation
- access date
- usage and licensing terms
- data-cleaning rules
- customer histories and shopping-session definitions
- train/test dataset definitions
- recommendation target
- known limitations and appropriate-use considerations

## Data Cleaning

The original Online Retail II data was cleaned before exploratory analysis and recommendation-system development.

Major cleaning steps included:

1. Combining both original Excel worksheets.
2. Removing exact duplicate records.
3. Removing records with missing `Customer ID`.
4. Removing canceled transactions.
5. Confirming that remaining quantities were positive.
6. Removing zero or negative prices.
7. Removing selected non-product entries such as postage, manual entries, and test products.
8. Converting and validating `InvoiceDate`.
9. Confirming that no missing or invalid transaction dates remained.
10. Performing final data-quality validation.

The complete cleaning process is documented in:

`src/UCI_Online_Retail_II_clean.ipynb`

## Exploratory Data Analysis

Exploratory data analysis was used to examine:

- customer purchasing behavior
- repeat customers
- customer purchase histories
- shopping baskets
- product popularity
- product revenue
- monthly and seasonal purchasing patterns
- geographic purchasing patterns
- customer-product interactions
- customer-product matrix sparsity

Customer purchase histories were organized using `Customer ID`, `Invoice`, and `InvoiceDate`, while individual invoices were used to represent shopping baskets or purchase sessions.

EDA notebooks and code are located in the `src` folder, while generated visualizations are stored in the `results` folder.

## Train/Test Split

The cleaned Online Retail II dataset was randomly split into 80% training data and 20% testing data separately within each transaction year using `random_state=42`.

The year-by-year splits were:

| Year | Total Rows | Training Rows | Testing Rows |
|---|---:|---:|---:|
| 2009 | 30,216 | 24,172 | 6,044 |
| 2010 | 380,966 | 304,772 | 76,194 |
| 2011 | 365,732 | 292,585 | 73,147 |

After combining the yearly portions:

- **Training dataset: 621,529 observations**
- **Testing dataset: 155,385 observations**
- **Overall training percentage: 80.0%**
- **Overall testing percentage: 20.0%**

The split uses `random_state=42` for reproducibility.

Verification confirmed that:

- no transaction records were lost
- each year has approximately an 80/20 split
- the training and testing datasets contain matching original columns
- no original record appears in both training and testing data

The generated files are:

- `online_retail_train_80.csv`
- `online_retail_test_20.csv`

These files are not stored in the repository because the training dataset exceeds the repository file-size limit. Both can be reproduced by running the Stage 4 notebook in the `src` folder.

Because the Stage 4 split is random rather than chronological, time order will be enforced explicitly during recommendation testing. For every evaluated target purchase, recommendation inputs will be restricted to information occurring before that target purchase.

## Recommendation Methods

### Method 1: Popularity Baseline

The popularity baseline was developed using only the updated 80% training dataset containing **621,529 transaction records**.

Products are identified using `StockCode` and `Description`. Product popularity is measured using `Popularity_Count`, which counts how frequently each product appears in the training data.

The products are ranked from most popular to least popular, and Top-N recommendations are generated.

The updated Stage 5 and Stage 6 popularity results are stored in the `results` folder.

### Method 2: Item-to-Item Collaborative Filtering

The second recommendation method will use customer-product interactions from the training data to calculate item-to-item product similarity.

Products previously purchased by a customer will be used to identify similar products and generate personalized Top-N recommendations.

### Method 3: Market-Basket Recommendations

The market-basket method will treat each `Invoice` as a shopping basket.

Product co-purchase relationships and association rules will be evaluated using measures such as:

- support
- confidence
- lift

These relationships will be used to generate additional purchase-based recommendations.

## Testing and Evaluation

The recommendation methods will be evaluated using the shared held-out testing framework.

For every target purchase:

1. The target `InvoiceDate` will be identified.
2. Only information occurring before the target purchase will be eligible as recommendation input.
3. The target transaction itself will not be used as input.
4. Transactions occurring after the target purchase will not be used as input.

Per the project guidance, Top-K evaluation will use `K = 5` or `K = 10`.

Evaluation will include:

- Precision@K
- Recall@K
- Hit Rate@K
- MAP@K or NDCG@K
- Catalog Coverage
- Novelty
- New-user and new-product results
- Weak-case/error analysis
- Uncertainty ranges for key metrics when practical

The popularity method will serve as the required simple baseline comparison.

## Dashboard

The final project will include a Python and Streamlit dashboard that allows users to explore:

- customer purchase histories
- shopping patterns
- popular products
- personalized recommendations
- product relationships
- market-basket relationships
- date filters
- recommendation explanations
- model-performance comparisons

## Ethics and Limitations

The final project will discuss:

- popularity bias
- cold-start limitations
- high customer-product interaction sparsity
- data from a single historical retailer
- customers or behaviors that may be underrepresented
- appropriate privacy protections
- risks of inferring sensitive characteristics from purchase behavior
- possible misuse of recommendation outputs
- conclusions that the available evidence does not support

Purchase behavior will not be used to infer sensitive personal traits.

## Repository Structure

```text
UCI-Online-Retail-II_Project/
├── data_clean/
├── data_raw/
├── results/
├── src/
├── DATA_DICTIONARY.md
└── README.md
