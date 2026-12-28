# Project 6: Predictive Consumer Intelligence & Product Assortment Strategy

## Business Question

How can fashion retailers use historical purchasing behavior, product attributes, and demand patterns to make more informed product assortment and merchandising decisions?

## Project Overview

This project uses the H&M Personalized Fashion Recommendations dataset to investigate how consumer purchasing patterns and product-level demand can inform fashion assortment and merchandising strategy.

The analysis combines product and category performance, customer-product purchasing affinity, and product-level weekly demand forecasting to identify potential merchandising opportunities and evaluate predictive modeling performance.

## Analytical Approach

### 1. Product Assortment Intelligence
- Audited the product catalog and product-variant structure.
- Evaluated sales across product categories, colors, and product types.
- Examined product-level sales concentration.
- Compared category sales share with assortment share.

### 2. Consumer-Product Affinity
- Analyzed customer purchasing breadth and customer-day basket composition.
- Measured cross-category purchasing relationships using support and lift.
- Identified frequently co-purchased product pairs.
- Examined potential complementary-product merchandising opportunities.

### 3. Product-Level Demand Forecasting
- Selected the 100 highest-volume products for a forecasting pilot.
- Constructed weekly product sales histories.
- Engineered lagged demand, rolling-average, and calendar features.
- Compared baseline forecasting methods with a pooled Random Forest model.
- Evaluated performance overall, by product, and by category.
- Investigated demand volatility and swimwear forecast stability.

## Key Findings

### Assortment and Category Performance
- Upper body, lower body, and full body represented approximately 72.90% of observed units.
- Swimwear represented approximately 7.64% of observed units and showed a relatively high sales-share-to-assortment-share ratio.
- Black and white products together represented approximately 44.81% of observed units.
- The top 100 products accounted for approximately 13.87% of observed units.

### Consumer-Product Affinity
- Approximately 45.26% of customer-day baskets contained products from multiple categories.
- Nightwear and underwear demonstrated a category-pair lift of approximately 2.00.
- Several high-lift swimwear pairs involved bikini tops and bottoms, suggesting potential matching-set merchandising opportunities.
- Product-pair lift was calculated within customer-day baskets containing at least one selected top-100 product. It is not a universal purchasing relationship.

### Forecasting Results

| Model | MAE | RMSE | WAPE |
|---|---:|---:|---:|
| Previous-week baseline | 112.78 | 221.94 | 31.33% |
| Random Forest | 114.67 | 217.41 | 31.85% |
| Four-week seasonal baseline | 186.82 | 336.53 | 51.90% |
| Four-week moving average | 141.93 | 253.92 | 39.43% |

The pooled Random Forest did not outperform the previous-week baseline across all 100 products.

Category-level results varied:

- **Swimwear:** Random Forest improved aggregate WAPE by 10.87%.
- **Socks & Tights:** Random Forest improved aggregate WAPE by 5.41%, based on only four products.
- **Upper body and lower body:** The previous-week baseline performed better.

The swimwear improvement was not stable throughout the test period. Random Forest improved WAPE by 17.58% in the first half but performed 5.82% worse in the second half.

## Business Recommendations

1. **Prioritize assortment reviews.** Investigate products and categories with high observed sales relative to assortment representation before making assortment changes.

2. **Test complementary-product merchandising.** Evaluate matching swimwear sets and other high-affinity combinations through controlled merchandising experiments.

3. **Avoid a universal forecasting approach.** Retain simple baselines and evaluate category-specific models where improvements are repeatable.

4. **Incorporate demand volatility.** Products with unstable observed sales may require additional validation and more cautious forecasting assumptions.

5. **Connect predictive insights to operational data.** Incorporate inventory availability, stockouts, product margins, promotions, and product lifecycle information in future analysis.

## Limitations

- Inventory availability, stockout records, product margins, and promotion exposure are not available.
- Observed sales are not necessarily equivalent to unconstrained consumer demand.
- Transaction prices are normalized dataset values, not dollar-denominated prices or actual revenue.
- Exact duplicate transaction rows were removed as an analytical assumption. Without an order ID, legitimate same-day repeat purchases cannot be definitively distinguished from duplicates.
- Customer-day baskets are proxies because transaction and order identifiers are unavailable.
- First and last observed product sales do not establish product availability dates.
- Forecasting covers the top 100 products, not the entire catalog.
- Forecast evaluation uses a chronological holdout and one-step-ahead predictions with observed prior-week history, not a fully recursive multi-week forecast.
- Results for small product groups are exploratory.
- Purchasing affinity and historical sales patterns are descriptive associations, not evidence of causality.

## Tools and Technologies

Python · Pandas · NumPy · Scikit-learn · Matplotlib · Google Colab

**Dataset:** H&M Personalized Fashion Recommendations

## Project Files

| File | Description |
|---|---|
| `Project_6_Predictive_Consumer_Intelligence.ipynb` | Complete analytical notebook |
| `BUSINESS_CASE_STUDY.md` | Detailed written case study |
| `Project_6_Predictive_Consumer_Intelligence_Case_Study.pdf` | PDF case study |
| `category_color_performance.csv` | Category-level color performance |
| `category_forecast_comparison.csv` | Forecast performance by category |
| `category_pair_affinity.csv` | Cross-category purchasing affinity |
| `overall_model_comparison.csv` | Overall model benchmark comparison |
| `product_forecast_comparison.csv` | Product-level forecast performance |
| `product_pair_affinity.csv` | Product co-purchase affinity |
| `product_type_performance.csv` | Product-type performance |
| `product_volatility_forecast_performance.csv` | Demand volatility and forecast performance |
| `product_weekly_forecast_predictions.csv` | Actual and predicted weekly sales |
| `top_100_product_weekly_sales.csv` | Weekly sales history for selected products |
| `swimwear_model_summary.csv` | Aggregate swimwear model comparison |
| `swimwear_forecast_stability.csv` | Swimwear forecast stability |
| `swimwear_weekly_forecast_evaluation.csv` | Weekly swimwear forecast results |
| `product_sales_concentration.png` | Product sales concentration chart |
| `category_forecast_performance.png` | Forecast performance by category |
| `volatility_vs_forecast_performance.png` | Demand volatility analysis |
| `swimwear_absolute_forecast_errors.png` | Swimwear forecast error chart |

## Conclusion

This project demonstrates how historical consumer purchasing patterns, product attributes, product affinity, and demand forecasting can support more informed fashion merchandising analysis.

The findings show why assortment decisions benefit from multiple analytical perspectives rather than sales volume or a single predictive model. Forecast performance should also be evaluated by product category and over time before operational adoption.
