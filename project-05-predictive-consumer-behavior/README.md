# Project 05 | Predictive Consumer Behavior & Customer Segmentation

## Business Case Study

For a business-focused overview of the problem, methodology, key findings, recommendations, and limitations, see the [Project 5 Business Case Study](BUSINESS_CASE_STUDY.md).

## Project Overview

This project uses the H&M Personalized Fashion Recommendations transaction dataset to examine customer purchasing behavior, develop behavioral segments, and predict whether historical customers make a purchase during a defined future observation window.

The business objective is to translate historical customer activity into insights that can support customer prioritization, retention planning, and more targeted fashion retail marketing.

## Business Questions

- What distinct purchasing patterns can be identified across the customer base?
- Which customer segments are most likely to purchase again?
- How effectively can historical purchasing behavior predict a future purchase?
- How should a retailer balance identifying more potential purchasers against limiting false-positive targeting?

## Dataset

The analysis uses the H&M Personalized Fashion Recommendations dataset, including transaction, customer, and article data.

- Transactions: 31.8 million rows
- Customers: approximately 1.37 million
- Articles: 105,542
- Transaction history: September 20, 2018 – September 22, 2020

The predictive modeling population contains 1,288,096 customers with at least one purchase during the observation period.

## Methodology

### 1. Data Preparation and Customer Metrics

- Audited missing values, unique identifiers, transaction dates, and sales-channel distribution.
- Built customer-level RFM-style metrics: recency, frequency (distinct purchasing days), monetary (sum of normalized transaction prices), and item count.
- Applied log transformation and standardization before clustering.

### 2. Customer Segmentation

Used MiniBatch K-Means to identify four behavioral segments from historical customer metrics.

| Segment | Behavioral profile | Customers | Future purchase rate |
|---|---|---:|---:|
| 0 | Established, moderately active purchasers | 321,623 | 43.28% |
| 1 | Dormant, low-activity purchasers | 583,655 | 11.65% |
| 2 | Highly engaged, high-volume purchasers | 208,515 | 80.60% |
| 3 | Recently active, occasional purchasers | 174,303 | 46.41% |

Segment names are descriptive interpretations of observed behavior, not official customer classifications.

### 3. Predictive Modeling

### Model Performance Comparison

![Model Performance Comparison](model_comparison.png)

### Customer Segment Distributions

![Customer Segment Boxplots](customer_segment_boxplots.png)

Created a temporally defined binary target:

- Observation period: September 20, 2018 – June 22, 2020
- Prediction period: June 23, 2020 – September 22, 2020 (92 days)
- Target: whether a customer made at least one observed purchase during the prediction period

Features were calculated using only observation-period transactions: recency, distinct purchasing days, normalized cumulative price, item count, and average normalized price.

Compared a majority-class baseline, Logistic Regression, and Random Forest. Model evaluation used a stratified random customer holdout from the fixed temporal target dataset.

## Model Results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 77.86% | 75.78% | 55.11% | 63.81% | 0.8347 |
| Random Forest | 76.56% | 64.39% | 75.64% | 69.56% | 0.8409 |

Random Forest achieved the stronger recall, F1-score, and ROC-AUC, while Logistic Regression achieved higher accuracy and precision. Random Forest was selected as the leading model for further discussion because it identified a larger share of future purchasers at the default classification threshold.

At the tested Random Forest thresholds, 0.50 produced the highest F1-score (0.6956). The final business threshold would depend on campaign costs and the relative impact of false positives and false negatives.

## Key Business Findings

- Segment 2 represented 16.19% of the modeling customer base but contributed 36.84% of future purchasers; its observed purchase rate was 80.60%.
- Segment 1 represented 45.31% of customers but contributed 14.91% of future purchasers; its observed purchase rate was 11.65%.
- Frequency and item count were the leading Random Forest feature-importance measures.
- Recency was an important predictor: more recent purchasing activity was associated with a higher likelihood of a future purchase in this dataset.

These findings can inform customer prioritization, loyalty strategies, personalized recommendations, and targeted re-engagement hypotheses. They do not establish that a particular campaign will cause incremental purchases.

## Tools and Techniques

Python, Pandas, NumPy, scikit-learn, Matplotlib, RFM analysis, feature engineering, log transformation, StandardScaler, MiniBatch K-Means, Logistic Regression, Random Forest, classification metrics, ROC-AUC, threshold analysis, and probability calibration.

## Limitations

- The transaction data are historical (2018–2020); performance may not generalize to current retail behavior.
- Transaction prices are normalized dataset values, not dollar revenue, margin, or customer lifetime value.
- Frequency is measured as distinct purchasing days because the transaction data do not provide a conventional order identifier.
- A customer labeled 0 made no observed purchase in the 92-day prediction window; this does not establish permanent churn.
- The train/test evaluation used a stratified random customer split within one fixed temporal prediction window. It is not an independent later-period temporal validation.
- Segment strategies are recommendations for further testing, not experimentally validated campaign effects.
- The classification threshold should be optimized against campaign economics before operational use.

## Project Files

The notebook and selected analysis outputs will be added to this folder. The original full transaction dataset is not included in this repository because of its size and source licensing/distribution considerations.

## Author

Analytics portfolio project focused on fashion retail, consumer behavior, and predictive analytics.
