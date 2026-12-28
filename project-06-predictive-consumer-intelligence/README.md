# Project 6: Predictive Consumer Intelligence & Product Assortment Strategy

## Business Question

How can fashion retailers use historical purchasing behavior, product attributes, and demand patterns to make more informed product assortment and merchandising decisions?

## Project Overview

This project uses the H&M Personalized Fashion Recommendations dataset to examine how consumer purchasing patterns and product-level demand can inform fashion assortment strategy.

The analysis combines product and category performance, customer-product purchasing affinity, and product-level weekly demand forecasting to identify potential merchandising opportunities and evaluate the usefulness of predictive modeling.

## Analytical Approach

### 1. Product Assortment Intelligence
- Audited the product catalog and product-variant structure.
- Evaluated sales distribution across product categories, colors, and product types.
- Examined product-level sales concentration.
- Compared category sales share with assortment share to identify areas for further investigation.

### 2. Consumer-Product Affinity
- Analyzed customer purchasing breadth and customer-day basket composition.
- Measured cross-category purchasing relationships using support and lift.
- Identified frequently co-purchased product pairs.
- Examined potential complementary-product relationships for merchandising.

### 3. Product-Level Demand Forecasting
- Selected the 100 highest-volume products for a focused forecasting pilot.
- Constructed weekly product sales histories.
- Engineered lagged demand, rolling-average, and calendar features.
- Compared a previous-week baseline, four-week seasonal baseline, four-week moving average, and pooled Random Forest model.
- Evaluated model performance overall, by product, and by category.
- Investigated demand volatility and swimwear forecast stability.

## Key Findings

### Assortment and Category Performance
- The three largest garment categories—upper body, lower body, and full body—represented approximately 72.90% of observed units.
- Swimwear represented approximately 7.64% of observed units while accounting for a smaller share of the purchased product assortment.
- Black and white products together represented approximately 44.81% of observed units.
- Product sales were concentrated: the top 100 products accounted for approximately 13.87% of observed units.

### Consumer-Product Affinity
- Approximately 45.26% of customer-day baskets contained products from multiple product categories.
- Nightwear and underwear demonstrated a category-pair lift of approximately 2.00.
- Several high-lift swimwear product pairs involved bikini tops and bottoms, suggesting potential matching-set merchandising opportunities.
- Product-pair lift was calculated within customer-day baskets containing at least one selected top-100 product; it should not be interpreted as a universal purchasing relationship.

### Forecasting Results
The pooled Random Forest did not outperform the previous-week baseline across all 100 products.

| Model | MAE | RMSE | WAPE |
|---|---:|---:|---:|
| Previous-week baseline | 112.78 | 221.94 | 31.33% |
| Random Forest | 114.67 | 217.41 | 31.85% |
| Four-week seasonal baseline | 186.82 | 336.53 | 51.90% |
| Four-week moving average | 141.93 | 253.92 | 39.43% |

Performance varied by category:
- Swimwear: Random Forest improved aggregate WAPE by 10.87% over the previous-week baseline.
- Socks & Tights: Random Forest improved aggregate WAPE by 5.41%, based on only four products.
- Upper body and lower body: the previous-week baseline performed better.

The swimwear improvement was not stable throughout the test period. Random Forest improved WAPE by 17.58% in the first half but performed 5.82% worse in the second half.

## Business Recommendations

1. **Use product-level assortment analysis to guide review priorities.** Investigate categories and products with high observed sales relative to their assortment representation before making assortment changes.

2. **Test complementary-product merchandising.** Evaluate matching swimwear sets and other high-affinity product combinations through controlled merchandising experiments.

3. **Avoid relying on a single forecasting model across all categories.** Retain simple baselines as benchmarks and evaluate category-specific models where they demonstrate repeatable improvements.

4. **Incorporate demand volatility into planning.** Products with unstable observed sales may require additional validation and more cautious forecasting assumptions.

5. **Connect sales analytics with operational data.** Future work should incorporate inventory availability, stockouts, product margins, promotions, and product lifecycle information.

## Limitations

- The dataset does not include inventory availability, stockout records, product margins, or promotion exposure.
- Observed sales are not necessarily equivalent to unconstrained consumer demand.
- Transaction prices are normalized dataset values, not dollar-denominated prices; summed values are not reported as actual revenue.
- Exact duplicate transaction rows were removed as an analytical assumption. The absence of an order ID prevents definitive identification of duplicate records versus legitimate same-day repeat purchases.
- Customer-day baskets are proxies because the dataset does not provide transaction or order identifiers.
- Product first and last observed sales do not establish product availability dates.
- The forecasting analysis covers the top 100 products, not the entire catalog.
- Forecast evaluation uses a chronological holdout and one-step-ahead predictions with observed prior-week history. It is not a fully recursive multi-week forecast.
- Category-level findings for small product groups should be treated as exploratory.
- Purchasing affinity and historical sales patterns are descriptive associations, not evidence of causal behavior.

## Tools and Technologies

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib
- Google Colab
- H&M Personalized Fashion Recommendations dataset

## Project Files

- `Project_6_Predictive_Consumer_Intelligence.ipynb` — Complete analytical notebook.
- `category_color_performance.csv` — Category-level color performance.
- `category_forecast_comparison.csv` — Forecast performance by category.
- `category_pair_affinity.csv` — Cross-category purchasing affinity.
- `overall_model_comparison.csv` — Overall model benchmark comparison.
- `product_forecast_comparison.csv` — Product-level forecast performance.
- `product_pair_affinity.csv` — Product co-purchase affinity.
- `product_type_performance.csv` — Product-type performance.
- `product_volatility_forecast_performance.csv` — Product volatility and forecast performance.
- `product_weekly_forecast_predictions.csv` — Actual and predicted weekly product sales.
- `top_100_product_weekly_sales.csv` — Weekly sales history for the selected products.
- `swimwear_model_summary.csv` — Aggregate swimwear model comparison.
- `swimwear_forecast_stability.csv` — First-half and second-half swimwear evaluation.
- `swimwear_weekly_forecast_evaluation.csv` — Weekly swimwear forecasting results.
- `product_sales_concentration.png` — Product sales concentration.
- `category_forecast_performance.png` — Forecast performance by category.
- `volatility_vs_forecast_performance.png` — Demand volatility versus forecast performance.
- `swimwear_absolute_forecast_errors.png` — Swimwear absolute forecast errors.

## Conclusion

This project demonstrates how historical consumer purchasing patterns, product attributes, product affinity, and demand forecasting can support more informed fashion merchandising analysis.

The findings suggest that assortment decisions benefit from combining multiple analytical perspectives rather than relying on sales volume or a single predictive model. The forecasting results also demonstrate why model performance should be evaluated by product category and over time before operational adoption.


