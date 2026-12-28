# Predictive Consumer Intelligence & Product Assortment Strategy

## Executive Summary

Fashion retailers must make assortment and merchandising decisions in an environment where consumer preferences, product demand, and purchasing relationships vary across categories and products.

This project examines how historical transaction data and product attributes can support more informed assortment decisions. Using the H&M Personalized Fashion Recommendations dataset, the analysis combines product performance, customer purchasing affinity, and product-level demand forecasting.

The analysis identified meaningful differences in category sales concentration, product assortment representation, and purchasing relationships. It also evaluated whether a pooled Random Forest model could improve weekly product demand forecasts.

The pooled Random Forest did not outperform the previous-week baseline across the full 100-product forecasting sample. However, category-level results revealed potential opportunities for more specialized forecasting approaches, particularly in swimwear.

The central conclusion is that fashion assortment intelligence should combine descriptive consumer insights, product-level analysis, and carefully validated predictive models rather than rely on one metric or model.

## 1. Business Problem

Fashion retailers must determine:
- Which product categories deserve greater assortment attention?
- Which product attributes are associated with stronger observed sales?
- Which products are frequently purchased together?
- How can consumer purchasing patterns inform complementary-product merchandising?
- Can predictive models improve product-level demand forecasting?
- Should forecasting approaches differ across product categories?

The objective was to investigate how multiple analytical perspectives could support more informed product assortment and merchandising decisions.

## 2. Dataset and Preparation

The project uses the H&M Personalized Fashion Recommendations dataset.

Key source data:
- 31.8 million original transaction records.
- Approximately 1.37 million customers.
- 105,542 catalog articles.
- 47,224 unique product codes in the catalog.
- Transaction history from September 2018 through September 2020.

After removing 2,974,905 exact duplicate transaction rows, the cleaned dataset contained 28,813,419 records.

Because the dataset does not contain an order identifier, exact matching rows cannot definitively be distinguished from legitimate same-day repeat purchases. Deduplication is therefore an analytical assumption.

Transaction prices are normalized dataset values, not dollar-denominated prices. Summed price values are not interpreted as actual revenue.

Customer-day groupings are used as basket proxies because individual order identifiers are unavailable.

## 3. Product Assortment Intelligence

### 3.1 Category Performance

The three largest garment categories—upper body, lower body, and full body—represented approximately 72.90% of observed units.

| Product category | Units sold | Share of observed units |
|---|---:|---:|
| Garment Upper body | 11,544,751 | 40.07% |
| Garment Lower body | 6,259,340 | 21.72% |
| Garment Full body | 3,200,780 | 11.11% |
| Underwear | 2,341,259 | 8.13% |
| Swimwear | 2,201,029 | 7.64% |
| Accessories | 1,539,111 | 5.34% |
| Shoes | 689,507 | 2.39% |

Swimwear represented approximately 7.64% of observed units while accounting for a comparatively smaller share of the purchased product assortment.

Its sales-share-to-assortment-share ratio was approximately 2.58. Underwear had a corresponding ratio of approximately 1.93.

These results identify categories worth further investigation. They do not establish that the retailer should automatically increase assortment depth.

### 3.2 Color Performance

Black represented approximately 34.27% of observed units, while white represented approximately 10.54%.

Together, these colors accounted for approximately 44.81% of observed units.

Color performance varied across product groups, making category-specific analysis more informative than applying a universal color preference assumption.

### 3.3 Product Sales Concentration

| Product ranking | Share of observed units |
|---|---:|
| Top 10 products | 3.22% |
| Top 25 products | 5.94% |
| Top 50 products | 9.23% |
| Top 100 products | 13.87% |
| Top 500 products | 30.81% |
| Top 1,000 products | 41.90% |

Approximately 1,541 products accounted for half of observed units.

This concentration suggests that a relatively small group of products can account for a substantial portion of sales volume. Lower-volume products may nevertheless serve important assortment and brand-positioning purposes.

## 4. Consumer-Product Purchasing Affinity

### 4.1 Customer Purchasing Breadth

The customer-product analysis identified 1,362,281 customers with observed transactions and 46,834 purchased product codes.

Customers purchased an average of approximately 17.92 distinct products over the observation period, with a median of 8.

### 4.2 Cross-Category Purchasing Relationships

Approximately 45.26% of customer-day baskets contained products from more than one product category.

Category affinity was measured using lift:

Lift(A,B) = P(A and B) / [P(A) x P(B)]

A lift greater than one indicates that two categories appeared together more frequently than expected under an independence assumption.

| Category pair | Shared customer-day baskets | Lift |
|---|---:|---:|
| Nightwear + Underwear | 70,013 | 2.000 |
| Nightwear + Socks & Tights | 20,315 | 1.670 |
| Socks & Tights + Underwear | 98,552 | 1.621 |
| Accessories + Socks & Tights | 77,862 | 1.463 |
| Accessories + Shoes | 85,456 | 1.344 |

These relationships suggest opportunities to investigate complementary merchandising, product recommendations, and category-level cross-selling.

They represent observed associations, not proof that displaying one category causes customers to purchase another.

### 4.3 Product-Level Affinity

Product-pair analysis focused on customer-day baskets containing at least one of the selected top 100 products.

Several high-lift pairs involved complementary swimwear products, particularly bikini tops and bottoms.

For example, product 684209, Simple as That Triangle Top, and product 688537, Simple as that Cheeky Tanga, appeared together in 27,430 customer-day baskets. Their calculated lift within the selected-product basket population was approximately 25.20.

These findings suggest potential applications in matching-set merchandising, product recommendation systems, complementary-product displays, and outfit recommendations.

The lift estimates are conditional on the selected top-100 basket population and should not be interpreted as universal customer purchasing probabilities.

## 5. Product-Level Demand Forecasting

### 5.1 Forecasting Objective

The forecasting analysis evaluated whether product-level historical sales and calendar information could improve predictions of weekly unit sales.

The analysis focused on the 100 highest-volume products, representing approximately 13.87% of observed units.

The resulting dataset contained 9,674 product-week observations. Zero-sales weeks were inserted between each product's first and last observed sale. These zero values do not establish continuous product availability.

### 5.2 Feature Engineering

Features included:
- Product code.
- One-week, two-week, four-week, and eight-week sales lags.
- Four-week and eight-week rolling averages.
- Month, quarter, ISO week of year, and calendar year.

The pooled Random Forest used product identity and historical sales patterns to estimate weekly demand.

Same-week unique customer counts were excluded because they would not be available before the target week's sales occurred.

### 5.3 Validation Design

| Dataset | Period |
|---|---|
| Training | November 12, 2018 – May 25, 2020 |
| Testing | June 1, 2020 – September 21, 2020 |

The model was evaluated on 1,680 product-week observations.

This was a one-step-ahead evaluation using observed prior-week sales history for each test observation. It was not a fully recursive multi-week forecast generated from a single initial forecast date.

### 5.4 Overall Model Comparison

Four approaches were evaluated:
1. Previous-week baseline.
2. Pooled Random Forest regression.
3. Four-week seasonal baseline.
4. Four-week moving-average baseline.

| Model | MAE | RMSE | WAPE |
|---|---:|---:|---:|
| Previous-week baseline | 112.78 | 221.94 | 31.33% |
| Random Forest | 114.67 | 217.41 | 31.85% |
| Four-week seasonal | 186.82 | 336.53 | 51.90% |
| Four-week moving average | 141.93 | 253.92 | 39.43% |

The previous-week baseline achieved the lowest MAE and WAPE.

The Random Forest achieved a slightly lower RMSE, but its overall WAPE was 1.68% higher than the baseline.

Consequently, the pooled Random Forest was not selected as a general replacement for the simpler forecasting benchmark.

Greater model complexity did not translate into better overall predictive performance.

## 6. Category-Specific Forecasting Results

| Category | Products | Baseline WAPE | Random Forest WAPE | RF improvement |
|---|---:|---:|---:|---:|
| Upper body | 40 | 28.65% | 29.39% | -2.57% |
| Lower body | 37 | 29.79% | 32.77% | -10.03% |
| Swimwear | 10 | 45.78% | 40.80% | +10.87% |
| Socks & Tights | 4 | 23.98% | 22.68% | +5.41% |
| Underwear | 4 | 28.64% | 32.15% | -12.23% |
| Accessories | 2 | 18.43% | 21.04% | -14.20% |

Positive improvement indicates lower Random Forest WAPE relative to the baseline.

### 6.1 Swimwear Deep Dive

Swimwear was the strongest category-level result for the Random Forest.

| Metric | Previous-week baseline | Random Forest |
|---|---:|---:|
| Actual units | 94,983 | 94,983 |
| Total absolute error | 43,479.0 | 38,750.9 |
| Overall WAPE | 45.78% | 40.80% |

The Random Forest reduced total absolute error by approximately 4,728 units, an improvement of 10.87% relative to the baseline.

Random Forest improved performance on seven of the ten swimwear products.

### 6.2 Stability Over Time

| Test period | Weeks | Actual units | Baseline WAPE | Random Forest WAPE |
|---|---:|---:|---:|---:|
| First half | 9 | 73,843 | 42.00% | 34.62% |
| Second half | 8 | 21,140 | 58.95% | 62.38% |

Random Forest improved WAPE by 17.58% in the first half but performed 5.82% worse than the baseline in the second half.

Observed swimwear sales also declined substantially during the test period.

The analysis cannot establish whether this decline resulted from seasonality, inventory constraints, product lifecycle, promotions, or other factors. Those operational variables are not available in the dataset.

The changing results highlight the importance of evaluating model performance across multiple time periods.

### 6.3 Demand Volatility

Demand volatility was evaluated using the coefficient of variation, calculated as the standard deviation of weekly sales divided by average weekly sales.

The correlation between product demand volatility and Random Forest improvement was approximately -0.578.

More volatile products tended to experience weaker relative Random Forest performance.

This is an exploratory association, not evidence that volatility causes forecast deterioration.

## 7. Strategic Business Recommendations

### Recommendation 1: Prioritize Category Reviews

Review categories where observed sales share is disproportionately high relative to assortment representation.

Swimwear and underwear are candidates for further investigation.

Before changing assortment depth, evaluate inventory availability, gross margin, product lifecycle, and demand by season.

### Recommendation 2: Test Complementary-Product Merchandising

Use observed category and product affinity to identify candidate product combinations.

Matching swimwear products offer a practical starting point for controlled merchandising tests.

Evaluate whether coordinated product displays, recommendations, and product bundles improve conversion or basket value compared with existing merchandising.

### Recommendation 3: Avoid a Universal Forecasting Approach

The pooled Random Forest did not outperform the previous-week baseline overall.

Retain simple benchmarks and investigate category-specific forecasting models only where improvements are repeatable across multiple validation periods.

### Recommendation 4: Incorporate Demand Stability

Products with highly variable observed sales should receive additional scrutiny.

Forecast uncertainty, product lifecycle, and operational availability should be considered before using predictions to guide replenishment or buying decisions.

### Recommendation 5: Connect Predictive Insights to Operational Data

Future iterations should incorporate inventory availability, stockout records, product launch and retirement dates, promotions, markdowns, product margins, returns, reliable order identifiers, and additional customer and product attributes.

These variables would help distinguish observed sales patterns from underlying demand and improve commercial usefulness.

## 8. Limitations and Future Research

1. Inventory availability and stockout information are unavailable. Observed sales may understate demand.
2. Product margins and operating costs are unavailable. Unit volume cannot establish profitability.
3. Promotion and markdown exposure are unavailable.
4. First and last observed sales do not identify actual product launch or retirement dates.
5. No order identifier is provided, requiring customer-day basket proxies and an explicit duplicate-removal assumption.
6. Prices are normalized and cannot be presented as dollar amounts.
7. Forecasting focuses on the top 100 products rather than the complete catalog.
8. The current evaluation uses one chronological holdout. Additional rolling-origin validation is necessary before operational use.
9. Some category comparisons involve very few products and should be considered exploratory.

Future research should test rolling-origin forecasting, incorporate richer product attributes, compare category-specific models, and connect predictive outputs to actual inventory and margin data.

## 9. Conclusion

This project demonstrates how product performance, customer purchasing affinity, and demand forecasting can be combined to support fashion assortment and merchandising analysis.

The results show that category sales share and assortment representation are not always proportional, purchasing affinity can reveal potential complementary-product opportunities, and forecasting performance varies across categories and products.

The pooled Random Forest did not outperform a simple previous-week baseline across the full selected product population. However, the swimwear analysis identified a promising category-specific improvement that requires further validation.

The broader business lesson is that predictive consumer intelligence is most useful when multiple sources of evidence are considered together and when model performance is evaluated against practical business constraints.

A stronger assortment strategy requires more than predicting what sold. It requires understanding which consumers purchase which products, how products relate to one another, how demand changes over time, and whether the retailer can profitably meet that demand.

## Tools and Technologies

Python | Pandas | NumPy | Scikit-learn | Matplotlib | Google Colab

**Dataset:** H&M Personalized Fashion Recommendations
