# Business Case Study: Predictive Consumer Behavior & Customer Segmentation

## Executive Summary

This project analyzes customer purchasing behavior in the H&M Personalized Fashion Recommendations dataset to identify meaningful customer segments and predict future purchasing activity.

Using historical transaction data, RFM-based customer segmentation, clustering, and predictive machine learning, the analysis examines which behavioral characteristics are associated with future purchases and how customer groups differ in their purchasing activity.

The results identify a highly engaged customer segment that represents 16.19% of the modeled customer population but accounts for 36.84% of future purchasers. A separate dormant, low-activity segment represents 45.31% of customers but contributes only 14.91% of future purchasers.

These findings illustrate how behavioral analytics can support more targeted customer engagement, retention planning, and marketing resource allocation.

## 1. Business Problem

Fashion retailers serve customers with different purchasing patterns, engagement levels, and potential future value.

Broad marketing campaigns may allocate resources inefficiently when they treat all customers alike. Retailers need better ways to understand customer behavior, identify purchasing patterns, and anticipate which customers are more likely to make another purchase.

This project addresses three business questions:

1. Can customers be grouped into meaningful behavioral segments using historical purchasing activity?
2. Which customer behaviors are most useful for predicting future purchasing activity?
3. How can these insights inform differentiated customer engagement strategies?

## 2. Dataset and Scope

The analysis uses the H&M Personalized Fashion Recommendations dataset.

| Dataset | Records | Variables |
|---|---:|---:|
| Transactions | 31,788,324 | 5 |
| Customers | 1,371,980 | 7 |
| Articles | 105,542 | 25 |

The transaction history spans September 20, 2018, through September 22, 2020.

The modeling population included 1,288,096 customers with at least one purchase during the observation period.

**Important data consideration:** Transaction prices are normalized values in the source dataset, not verified dollar amounts. Monetary metrics are therefore interpreted as relative normalized purchasing measures rather than actual revenue.

## 3. Analytical Methodology

### Customer Segmentation

Customer-level behavioral metrics were constructed using an RFM framework:

- **Recency:** Days since the customer's most recent purchase.
- **Frequency:** Number of distinct days on which the customer purchased.
- **Monetary:** Sum of normalized transaction prices.
- **Items purchased:** Number of transaction rows associated with the customer.

Because the transaction dataset does not provide a conventional order identifier, frequency represents distinct purchasing days rather than confirmed order counts.

The skewed behavioral variables were log-transformed and standardized before applying MiniBatch K-Means clustering. Four behavioral segments were identified.

### Predictive Modeling

The predictive analysis used a temporal observation and prediction framework.

- **Observation period:** September 20, 2018–June 22, 2020.
- **Prediction period:** June 23, 2020–September 22, 2020.
- **Target:** Whether a customer made at least one observed purchase during the prediction period.

Five observation-period features were used:

- Recency
- Frequency
- Monetary
- Items purchased
- Average normalized transaction price

The dataset was divided into stratified training and test samples using an 80/20 split.

Two classification models were evaluated:

1. Logistic Regression
2. Random Forest

A majority-class baseline was also evaluated to establish a benchmark.

### Model Evaluation

The models were compared using accuracy, precision, recall, F1 score, and ROC-AUC. Random Forest classification thresholds were also examined to understand the trade-off between identifying more future purchasers and reducing false positives.

## 4. Key Findings

### Predictive Model Performance

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 77.86% | 76.56% |
| Precision | 75.78% | 64.39% |
| Recall | 55.11% | 75.64% |
| F1 Score | 63.81% | 69.56% |
| ROC-AUC | 83.47% | 84.09% |

Random Forest achieved stronger recall, F1 score, and ROC-AUC. Logistic Regression achieved higher accuracy and precision.

This indicates that Random Forest identified a larger share of customers who subsequently purchased, while Logistic Regression produced a more precise set of positive predictions at the default classification threshold.

The Random Forest model achieved its highest F1 score among the tested thresholds at 0.50.

### Most Influential Predictive Features

Random Forest feature importance results:

| Feature | Importance |
|---|---:|
| Frequency | 40.55% |
| Items purchased | 21.68% |
| Recency | 21.16% |
| Monetary | 15.12% |
| Average price | 1.49% |

Purchasing frequency was the strongest predictive feature, followed by items purchased and recency.

These importance scores describe relative predictive contribution within the fitted model. They do not establish causal relationships.

### Customer Segment Findings

Four behavioral segments emerged from the observation-period clustering analysis.

| Segment | Customer Share | Future Purchaser Share | Purchase Rate |
|---|---:|---:|---:|
| 0 — Established, moderately active | 24.97% | 30.51% | 43.28% |
| 1 — Dormant, low activity | 45.31% | 14.91% | 11.65% |
| 2 — Highly engaged, high volume | 16.19% | 36.84% | 80.60% |
| 3 — Recently active, occasional | 13.53% | 17.73% | 46.41% |

**Finding 1: Highly engaged customers demonstrate strong future purchasing activity.**

Segment 2 represented only 16.19% of customers but accounted for 36.84% of future purchasers. Its observed purchase rate was 80.60%.

**Finding 2: Dormant customers represent a large engagement challenge.**

Segment 1 accounted for 45.31% of customers but only 14.91% of future purchasers. Its observed purchase rate was 11.65%.

**Finding 3: Recent activity alone does not fully explain future purchasing behavior.**

Segment 3 had a relatively recent purchase history but a lower purchase rate than the highly engaged segment. Frequency and purchasing volume provide additional behavioral context.

## 5. Business Recommendations

The findings suggest several potential customer engagement strategies. These are hypotheses for business testing, not proven campaign outcomes.

### Segment 2: Highly Engaged, High-Volume Customers

- Test loyalty and retention initiatives.
- Offer early access to selected collections.
- Explore personalized product recommendations.
- Monitor changes in purchase frequency and recency.

### Segment 1: Dormant, Low-Activity Customers

- Test targeted win-back campaigns.
- Evaluate personalized incentives against campaign cost.
- Prioritize customers with stronger historical engagement signals.
- Avoid applying expensive incentives uniformly across the entire segment.

### Segment 0: Established, Moderately Active Customers

- Test personalized recommendations based on previous purchasing behavior.
- Encourage repeat engagement through relevant product discovery.
- Monitor declining activity as a potential early warning signal.

### Segment 3: Recently Active, Occasional Customers

- Test repeat-purchase incentives.
- Recommend complementary products.
- Evaluate whether relevant merchandising and personalized communications increase purchasing frequency.

## 6. Business Application

The analytical framework could support a more structured approach to customer intelligence.

Potential applications include:

- Customer prioritization for marketing campaigns.
- Identification of customers who may benefit from retention efforts.
- Personalized product recommendations.
- Customer lifecycle monitoring.
- Marketing audience segmentation.
- More informed allocation of customer engagement resources.

Before operational deployment, the predictive model should be evaluated using additional time-based validation and tested against actual campaign economics.

## 7. Limitations and Considerations

Several limitations are important when interpreting the results.

1. **Purchase activity is not permanent customer retention.** A customer with no observed purchase during the prediction window cannot automatically be classified as permanently churned.

2. **Normalized prices are not verified revenue.** Monetary metrics cannot be interpreted as dollar revenue or customer lifetime value.

3. **Frequency is a proxy.** It measures distinct purchasing days because a conventional order identifier is unavailable.

4. **Validation design:** The 80/20 stratified random customer split evaluates held-out customers within the same fixed prediction window. It does not establish performance across a later, independent time period.

5. **Model performance may change over time.** Fashion trends, seasonality, promotions, assortment changes, and customer behavior can affect predictive accuracy.

6. **Recommendations require experimentation.** The analysis identifies behavioral patterns and potential opportunities, but does not prove that any particular marketing intervention will increase purchases.

## 8. Conclusion

This project demonstrates how customer segmentation and predictive analytics can transform large-scale fashion transaction data into actionable consumer insights.

The analysis identified meaningful differences in customer engagement and purchasing behavior, established predictive performance benchmarks, and highlighted frequency, items purchased, and recency as important predictors of future purchasing activity.

The broader business opportunity is to move beyond broad customer groupings toward predictive consumer intelligence: understanding not only what customers have purchased, but how their behavioral patterns can inform future merchandising, marketing, and customer engagement decisions.

## Tools and Technologies

- Python
- Google Colab
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- MiniBatch K-Means Clustering
- Logistic Regression
- Random Forest
- RFM Analysis
- GitHub

**Project:** Predictive Consumer Behavior & Customer Segmentation  
**Dataset:** H&M Personalized Fashion Recommendations
