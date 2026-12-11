# Results

This folder contains exploratory data analysis (EDA) visualizations,
recommendation outputs, model evaluation results, bootstrap confidence
intervals, and diagnostic analyses for the UCI Online Retail II project.

The results support three recommendation methods:

1. Popularity-Based Recommendation Baseline
2. Item-to-Item Collaborative Filtering
3. Market-Basket Recommendation Method

---

## EDA Visualization Files

The following visualizations summarize customer purchasing behavior,
product popularity, revenue, and transaction patterns.

| File | Description |
|------|-------------|
| basket_size_distribution.png | Distribution of unique products per invoice. |
| top_products_quantity.png | Top 10 products by total quantity purchased. |
| top_products_revenue.png | Top 10 products by total revenue. |
| monthly_revenue.png | Monthly revenue trends. |
| monthly_transactions.png | Monthly transaction activity. |
| seasonal_revenue.png | Total revenue by season. |
| top_countries_transactions.png | Top 10 countries by transaction count. |
| customer_transaction_distribution.png | Distribution of transactions per customer. |

These visualizations support the exploratory analysis documented
in the Stage 3 notebook.

---

## Stage 5: Popularity Baseline Results

### stage5_popularity_top10_recommendations.csv

Contains the Top 10 popularity-based product recommendations
generated using the shared 80% training dataset.

The training dataset contains 621,529 transaction records.

Product popularity was calculated by counting how frequently
each StockCode and Description combination appeared in training data.

The output includes:

- StockCode
- Description
- Popularity_Count
- Rank

The 20% testing dataset was not used to generate these recommendations.

---

## Stage 6: Popularity Recommendation Generation

### stage6_popularity_top10_recommendations.csv

Contains the final formatted Top 10 popularity recommendations.

The output includes:

- Rank
- StockCode
- Description
- Popularity_Count

The recommendations were generated using training data only.

### Popularity-Based Top 10 Products

| Rank | StockCode | Description | Popularity Count |
|------|-----------|-------------|-----------------:|
| 1 | 85123A | WHITE HANGING HEART T-LIGHT HOLDER | 4,028 |
| 2 | 22423 | REGENCY CAKESTAND 3 TIER | 2,667 |
| 3 | 84879 | ASSORTED COLOUR BIRD ORNAMENT | 2,223 |
| 4 | 85099B | JUMBO BAG RED RETROSPOT | 2,124 |
| 5 | 47566 | PARTY BUNTING | 1,690 |
| 6 | 20727 | LUNCH BAG BLACK SKULL. | 1,627 |
| 7 | 21034 | REX CASH+CARRY JUMBO SHOPPER | 1,548 |
| 8 | 21754 | HOME BUILDING BLOCK WORD | 1,484 |
| 9 | 22382 | LUNCH BAG SPACEBOY DESIGN | 1,468 |
| 10 | 21232 | STRAWBERRY CERAMIC TRINKET BOX | 1,462 |

---

## Stage 7: Popularity Baseline Testing

### stage7_popularity_test_results.csv

Contains customer-invoice-level testing results for the
popularity-based recommendation method.

The testing process used the shared 20% testing dataset
and evaluated Top-10 recommendations.

### Time-Aware Testing

Because the Stage 4 train/test split was random rather than
chronological, Stage 7 explicitly enforced time order.

For each evaluated target purchase, eligible recommendation
inputs were restricted to training transactions satisfying:

`InvoiceDate < Target_Date`

The target transaction itself, other testing transactions,
and training transactions occurring at the same time as or
after the target purchase were excluded.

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

The single target with fewer than 10 recommendations occurred
at the earliest transaction timestamp, when no earlier
training transactions were available.

Cold-start targets were retained for evaluation.

### Stage 7 Output Structure

The results file contains:

- Customer ID
- Invoice
- Target_Date
- Actual_Products
- Actual_Product_Count
- Recommendations
- Recommendation_Count
- Matched_Products
- Hit
- Cold_Start

The Stage 7 results were used during Stage 8 evaluation.

---

## Stage 8: Popularity Baseline Evaluation

Stage 8 evaluated the popularity baseline using the
time-aware Stage 7 testing results.

### Evaluation Results

| Metric | Result |
|--------|-------:|
| Precision@10 | 0.0170 |
| Recall@10 | 0.0403 |
| Hit Rate@10 | 0.1515 |
| NDCG@10 | 0.0328 |
| Catalog Coverage | 0.0172 |
| Novelty@10 | 8.3802 |
| Cold-Start Rate | 0.1702 |

The popularity baseline recommended 79 unique products
from the 4,593-product training catalog.

### Bootstrap 95% Confidence Intervals

Using 1,000 bootstrap resamples:

| Metric | Lower Bound | Upper Bound |
|--------|------------:|------------:|
| Recall@10 | 0.0388 | 0.0418 |
| Hit Rate@10 | 0.1477 | 0.1557 |
| NDCG@10 | 0.0317 | 0.0340 |

### Weak-Case Analysis

The evaluation identified:

- 25,945 targets without a recommendation hit.
- 5,793 targets with limited purchase history.
- 5,205 cold-start targets.
- 759 targets containing previously unseen products.
- 1,604 targets containing low-popularity products.

Limited purchase history was defined as five or fewer
prior training records.

Recall@10 decreased to:

- 0.0257 for targets containing previously unseen products.
- 0.0221 for targets containing low-popularity products.

These findings demonstrate that the popularity baseline
has difficulty recommending previously unseen and
low-popularity products.

### Popularity Baseline Result Files

- stage8_popularity_evaluation_summary.csv
- stage8_popularity_cold_start_comparison.csv
- stage8_popularity_confidence_intervals.csv
- stage8_popularity_weak_case_analysis.csv

These files contain the popularity-baseline evaluation,
cold-start comparisons, confidence intervals, and
weak-case analyses.

---

## Stage 8: Final Three-Model Evaluation and Comparison

The final Stage 8 comparison evaluates three recommendation methods:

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

### Final Model Comparison Files

**Stage8_ALL3_Recommendations_Model_Comparison**

Contains the final evaluation and performance comparison
of all three recommendation methods.

The comparison examines differences in recommendation
accuracy, product coverage, novelty, and performance
across customer and product scenarios.

**Stage8_ALL3_RecommendationsMmodel_Bootstrap_CI**

Contains bootstrap confidence interval results for
the three recommendation methods.

These results support the interpretation of uncertainty
in model-performance comparisons.

---

## Stage 8: Partner Recommendation Evaluation Results

The following files contain evaluation results for
Azzaya's recommendation methods:

1. Item-to-Item Collaborative Filtering
2. Market-Basket Recommendation Method

### Stage8_AZ_Evaluation_summary

Contains evaluation summaries for the partner's
recommendation methods.

### Stage8_AZ_Bootstrap_CI

Contains bootstrap confidence interval results for
the partner's recommendation methods.

### Stage8_AZ_cold_start_comparison

Contains cold-start performance comparisons for
the partner's recommendation methods.

### Stage8_AZ_weak_case_analysis

Contains diagnostic results examining recommendation
performance in challenging customer and product scenarios.

These files support the final three-model evaluation
and comparison.

---

## Stage 9: Dashboard Integration

The Stage 8 evaluation results were integrated into
the final three-model Streamlit dashboard.

The dashboard includes:

1. Customer purchasing insights.
2. Shopping-pattern analysis.
3. Popularity-Based Recommendations.
4. Item-to-Item Collaborative Filtering Recommendations.
5. Market-Basket Recommendations.
6. Three-model performance comparison.
7. Bootstrap 95% confidence intervals.
8. Cold-start performance.
9. Limited-history analysis.
10. Previously unseen and low-popularity product analysis.
11. Detailed weak-case diagnostics.

The final dashboard is documented in:

`src/Stage9_ALL3Recommendations_Streamlit_Dashboard.ipynb`

---

## Purpose

The results folder documents the outputs generated
throughout the Online Retail II recommendation-system project.

The EDA visualizations summarize customer, product,
transaction, geographic, and time-based purchasing patterns.

Stages 5 and 6 generated the popularity-based recommendation
baseline using the shared 80% training dataset.

Stage 7 evaluated popularity recommendations using
time-aware testing and confirmed zero future-information
violations.

Stage 8 evaluated recommendation accuracy, ranking quality,
catalog coverage, novelty, cold-start performance,
bootstrap confidence intervals, and weak cases.

The final Stage 8 comparison integrates the results of
all three recommendation methods.

The results support the final Stage 9 Streamlit dashboard,
which provides an interactive environment for exploring
customer purchasing behavior, reviewing recommendations,
and comparing model performance.
