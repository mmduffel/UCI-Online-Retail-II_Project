# UCI Online Retail II Project

## Project Overview

This project analyzes customer purchasing behavior and develops a product recommendation system using the UCI Online Retail II dataset.

**Main Research Question:**

Can past purchases support useful product recommendations without using information from the future?

The project examines customer purchasing patterns, shopping baskets, product popularity, customer-product interactions, and product relationships.

Three recommendation methods were developed and compared:

1. Popularity-Based Recommendation Baseline
2. Item-to-Item Collaborative Filtering
3. Market-Basket Recommendation Method

The project includes data preparation, exploratory analysis, recommendation development, time-aware testing, model evaluation, and an integrated Streamlit dashboard.

---

## Dataset

The project uses the UCI Online Retail II dataset, containing transaction records from a UK-based online retailer between December 2009 and December 2011.

The original dataset contains two worksheets:

- Year 2009–2010
- Year 2010–2011

Both worksheets were combined before cleaning and analysis.

### Final Cleaned Dataset

| Description | Result |
|-------------|-------:|
| Transaction records | 776,914 |
| Original variables | 8 |
| Missing values | 0 |
| Duplicate rows | 0 |
| Canceled transactions | 0 |
| Zero or negative quantities | 0 |
| Zero or negative prices | 0 |
| Invalid transaction dates | 0 |

The cleaned transaction period covers December 1, 2009, through December 9, 2011.

**Dataset Source:** UCI Machine Learning Repository

**DOI:** 10.24432/C5CG6D

---

## Data Dictionary

A complete data dictionary is available in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

The data dictionary documents:

- Original dataset variables
- Project-derived variables
- Dataset source and citation
- Data-cleaning rules
- Customer histories and shopping sessions
- Train/test dataset definitions
- Recommendation testing variables
- Evaluation metrics
- Known limitations and appropriate use

---

## Data Cleaning

The original Online Retail II dataset was cleaned before exploratory analysis and recommendation development.

Major cleaning steps included:

1. Combining both original Excel worksheets.
2. Removing exact duplicate records.
3. Removing records with missing Customer IDs.
4. Removing canceled transactions.
5. Removing zero or negative prices.
6. Confirming positive quantities.
7. Removing selected non-product StockCodes.
8. Converting and validating InvoiceDate.
9. Performing final data-quality validation.

**Notebook:**

`src/Stage1-2_LoadandClean_UCI_Online_Retail_II.ipynb`

**Output:**

`online_retail_clean.csv`

---

## Exploratory Data Analysis

Exploratory data analysis examined:

- Customer purchasing behavior
- Repeat customers
- Customer purchase histories
- Shopping baskets
- Product popularity and revenue
- Monthly and seasonal purchasing patterns
- Geographic purchasing patterns
- Customer-product interactions
- Customer-product matrix sparsity

Customer purchase histories were organized using Customer ID, Invoice, and InvoiceDate.

Individual invoices represent shopping baskets or purchase sessions.

**Notebook:**

`src/Stage3_EDA_UCI_Online_Retail_II.ipynb`

---

## Train/Test Split

The cleaned dataset was randomly divided into 80% training data and 20% testing data separately within each transaction year.

The split used `random_state=42` for reproducibility.

### Train/Test Results

| Year | Total Rows | Training | Testing |
|------|-----------:|---------:|--------:|
| 2009 | 30,216 | 24,172 | 6,044 |
| 2010 | 380,966 | 304,772 | 76,194 |
| 2011 | 365,732 | 292,585 | 73,147 |
| **Total** | **776,914** | **621,529** | **155,385** |

Verification confirmed:

- No transaction records were lost.
- Each year was split approximately 80/20.
- Training and testing datasets contain matching original columns.
- No original transaction records overlap between datasets.
- The split is reproducible using `random_state=42`.

**Notebooks:**

- `src/Stage4_TestTrain_Online_Retail_II.ipynb`
- `src/Stage4_TestTrain_Verification_Online_Retail_II.ipynb`

**Generated Files:**

- `online_retail_train_80.csv`
- `online_retail_test_20.csv`

The generated datasets can be reproduced by running the Stage 4 notebook.

Because the split was random rather than chronological, time-order restrictions were explicitly applied during popularity-baseline testing.

---

## Recommendation Methods

Three recommendation methods were developed using historical purchasing information.

### Method 1: Popularity-Based Recommendation Baseline

The popularity baseline recommends products based on overall purchasing frequency.

The model:

1. Uses the 621,529-record training dataset.
2. Identifies products using StockCode and Description.
3. Calculates product popularity using Popularity_Count.
4. Ranks products from most popular to least popular.
5. Generates Top-10 recommendations.

The popularity baseline serves as a reference for comparing the other recommendation methods.

**Notebooks:**

- `src/Stage5_Method1_Popularity_Baseline.ipynb`
- `src/Stage6_Popularity_Recommendation.ipynb`

### Method 2: Item-to-Item Collaborative Filtering

Item-to-Item Collaborative Filtering uses customer-product purchasing interactions to identify relationships between products.

The method recommends products based on similarities between items associated with purchasing behavior.

### Method 3: Market-Basket Recommendations

The Market-Basket method analyzes products purchased together within the same invoice.

It identifies product relationships using shopping-basket patterns and association measures such as:

- Support
- Confidence
- Lift

These relationships support purchase-based product recommendations.

### Partner Recommendation Development

The Item-to-Item Collaborative Filtering and Market-Basket recommendation methods were developed by Azzaya.

Her recommendation-model notebook is stored in the separate `scr_Azzaya/` folder.

The partner's model results were incorporated into the final three-model evaluation and Streamlit dashboard.

---

## Recommendation Testing and Evaluation

The recommendation methods were evaluated using held-out purchasing data and recommendation-specific metrics.

The primary evaluation setting was **K = 10**, representing Top-10 product recommendations.

### Time-Aware Popularity Testing

Stage 7 evaluated the popularity baseline using customer-invoice target purchases.

To prevent future-information leakage, eligible training transactions were restricted to those occurring strictly before each evaluated target purchase.

**Time-Order Rule:**

`InvoiceDate < Target_Date`

The target transaction itself, future transactions, and transactions occurring at the same timestamp were excluded from popularity recommendation inputs.

### Stage 7 Results

| Measure | Result |
|---------|-------:|
| Evaluated target invoices | 30,578 |
| Targets with prior training history | 25,373 |
| Cold-start targets | 5,205 |
| Cold-start percentage | 17.02% |
| Targets with at least one recommendation hit | 4,633 |
| Hit Rate@10 | 0.1515 |
| Future-information violations | 0 |

The results confirmed that no future-information violations occurred during the evaluated popularity-baseline testing.

**Notebook:**

`src/Stage7_Popularity_Testing.ipynb`

---

## Stage 8: Popularity Baseline Evaluation

The popularity baseline was evaluated using:

- Precision@10
- Recall@10
- Hit Rate@10
- NDCG@10
- Catalog Coverage
- Novelty
- Cold-start performance
- Bootstrap 95% confidence intervals
- Weak-case analysis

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

### Weak-Case Findings

The analysis identified:

- 25,945 targets without a recommendation hit.
- 5,793 targets with limited purchase history.
- 5,205 cold-start targets.
- 759 targets containing previously unseen products.
- 1,604 targets containing low-popularity products.

The popularity baseline had greater difficulty recommending previously unseen and low-popularity products.

**Notebook:**

`src/Stage8_Popularity_Baseline_Evaluation.ipynb`

---

## Stage 8: Final Three-Model Evaluation and Comparison

The final comparison evaluates:

1. Popularity-Based Recommendation Baseline
2. Item-to-Item Collaborative Filtering
3. Market-Basket Recommendation Method

The comparison examines:

- Precision@10
- Recall@10
- Hit Rate@10
- NDCG@10
- Catalog Coverage
- Novelty
- Cold-start performance
- Bootstrap 95% confidence intervals
- Limited-history analysis
- Previously unseen and low-popularity products
- Detailed weak-case analysis

The comparison highlights differences in recommendation accuracy, product coverage, novelty, and performance across customer 

**Notebook:**

`src/Stage8_ALL3_Recommendation_Models_EvalulationComparison.ipynb`

---

## Stage 9: Final Three-Model Streamlit Dashboard

The final project includes an integrated Streamlit dashboard developed using Python, Google Colab, and Streamlit.

The dashboard combines customer purchasing insights, shopping patterns, recommendation results, model-performance comparisons, and diagnostic analyses.

### Dashboard Features

1. Dataset overview and summary metrics.
2. Interactive date filtering.
3. Customer search and customer insights.
4. Customer purchase histories and journeys.
5. Monthly, daily, and hourly shopping patterns.
6. Popular-product analysis.
7. Product search by StockCode or description.
8. Popularity-Based Recommendations.
9. Item-to-Item Collaborative Filtering Recommendations.
10. Market-Basket Recommendations.
11. Three-model performance comparison.
12. Recommendation explanations.

### Model Performance and Diagnostics

The dashboard also includes:

- Precision@10
- Recall@10
- Hit Rate@10
- NDCG@10
- Catalog Coverage
- Novelty
- Bootstrap 95% confidence intervals
- Cold-start analysis
- Limited-history analysis
- Previously unseen and low-popularity product analysis
- Detailed weak-case analysis

The dashboard was developed and tested to verify data integration, recommendation results, performance displays, confidence intervals, and diagnostic analyses.

**Notebook:**

`src/Stage9_ALL3Recommendations_Streamlit_Dashboard.ipynb`

---

## Project Demonstration Video

The following video demonstrates the execution of our Online Retail II
recommendation-system project notebooks.

The demonstration includes:

1. Data preparation and exploratory analysis.
2. Train/test dataset preparation.
3. Recommendation-model development.
4. Popularity-Based Recommendations.
5. Item-to-Item Collaborative Filtering.
6. Market-Basket Recommendations.
7. Model evaluation and comparison.
8. Final three-model Streamlit dashboard.

The video demonstrates how the project was developed,
executed, evaluated, and presented using Python and Google Colab.

**Watch Our Project Demonstration:**

[Online Retail II Recommendation System - YouTube Demonstration](https://youtu.be/W5klz0BVgUs?si=rR2jJIHfgk2ob4nN)

---

## Final Project Report

### Online Retail Recommendation Systems_Data Project.pdf

This PDF contains the final documentation for the
Online Retail II recommendation-system project.

The report presents the project's methodology,
recommendation approaches, evaluation results,
key findings, and conclusions.

The project compares three recommendation methods:

1. Popularity-Based Recommendation Baseline
2. Item-to-Item Collaborative Filtering
3. Market-Basket Recommendation Method

The report complements the project notebooks,
evaluation results, and final Streamlit dashboard.

**Final Project Report:**

[View Final ail%20Recommendation%20Systems_Data%20Project.pdf

---

## Ethics and Limitations

The project considers several limitations:

1. **Popularity Bias:** Popular products may be recommended repeatedly, limiting product diversity.
2. **Cold-Start Limitations:** New customers may have insufficient purchase history.
3. **Sparse Interactions:** Limited customer-product interactions can affect recommendation quality.
4. **Historical Data:** Purchasing patterns from 2009–2011 may not represent current shopping behavior.
5. **Single Retailer:** Results may not generalize to other businesses or industries.
6. **Product Availability:** New or previously unseen products may be difficult to recommend.
7. **Privacy:** Customer purchase information should be handled responsibly.
8. **Sensitive Inferences:** Purchasing behavior should not be used to infer sensitive personal characteristics.
9. **Future-Information Leakage:** Recommendation evaluation must prevent information after a target purchase from influencing predictions.
10. **Generalizability:** Offline evaluation results do not guarantee equivalent performance in a production environment.

The project uses purchasing behavior for educational recommendation-system analysis rather than sensitive personal profiling.

---

## Repository Structure

The repository is organized as follows:

    UCI-Online-Retail-II_Project/
    |
    |-- data_clean/
    |-- data_raw/
    |-- results/
    |-- src/
    |   |-- Stage1-2_LoadandClean_UCI_Online_Retail_II.ipynb
    |   |-- Stage3_EDA_UCI_Online_Retail_II.ipynb
    |   |-- Stage4_TestTrain_Online_Retail_II.ipynb
    |   |-- Stage4_TestTrain_Verification_Online_Retail_II.ipynb
    |   |-- Stage5_Method1_Popularity_Baseline.ipynb
    |   |-- Stage6_Popularity_Recommendation.ipynb
    |   |-- Stage7_Popularity_Testing.ipynb
    |   |-- Stage8_Popularity_Baseline_Evaluation.ipynb
    |   |-- Stage8_ALL3_Recommendation_Models_EvalulationComparison.ipynb
    |   |-- Stage9_ALL3Recommendations_Streamlit_Dashboard.ipynb
    |   |-- README.md
    |
    |-- scr_Azzaya/
    |   |-- Azzaya's recommendation-model notebook
    |
    |-- DATA_DICTIONARY.md
    |-- README.md

### Source Code Organization

**src/**

Contains the data-cleaning, exploratory analysis, train/test preparation, popularity-baseline, final model-comparison, and integrated Streamlit dashboard notebooks.

**scr_Azzaya/**

Contains Azzaya's notebook for Item-to-Item Collaborative Filtering and Market-Basket recommendation development.

**results/**

Contains generated recommendation outputs, evaluation results, and visualizations.

**DATA_DICTIONARY.md**

Documents the dataset variables, cleaning rules, evaluation definitions, and limitations.

---

## Project Status

The main stages of the recommendation-system project have been completed:

- Data collection and cleaning
- Exploratory data analysis
- Train/test split and verification
- Popularity-Based Recommendation Baseline
- Item-to-Item Collaborative Filtering
- Market-Basket Recommendation Method
- Popularity-baseline testing and evaluation
- Bootstrap confidence intervals
- Cold-start and weak-case analyses
- Final three-model evaluation and comparison
- Integrated Streamlit dashboard
- Dashboard testing and validation
- Partner recommendation-model notebook added to `scr_Azzaya/`

The repository includes both team members' work, the final model comparison, and the integrated Streamlit dashboard.

---

## Project Purpose

The project demonstrates how historical retail purchasing data can support the development and evaluation of different product recommendation methods.

By comparing a popularity baseline, Item-to-Item Collaborative Filtering, and Market-Basket recommendations, the project examines differences in recommendation accuracy, product coverage, novelty, and performance across purchasing scenarios.

The final Streamlit dashboard provides an interactive way to explore customer behavior, review product recommendations, compare model performance, and interpret evaluation findings.

The overall goal is to demonstrate how recommendation methods can be developed and evaluated using historical purchasing information while preventing future-information leakage during prediction.
