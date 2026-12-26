# Project 4: Fashion Retail Demand Forecasting & Predictive Sales Analysis

## Overview
Analyzed historical H&M fashion retail transaction data using Python to evaluate weekly sales patterns and compare demand forecasting methods.

## Business Objective
Evaluate forecasting approaches to support more informed inventory planning and merchandising decisions.

## Tools & Technologies
- Python
- Pandas
- Matplotlib
- Google Colab
- Time-Series Forecasting

## Forecasting Methods
1. Naive Forecast
2. 4-Week Moving Average
3. Seasonal Naive Forecast
4. Adjusted Seasonal Forecast

## Model Evaluation
Models were evaluated using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Weighted Absolute Percentage Error (WAPE)

The naive forecasting method performed best across all three evaluation metrics for the selected category and test period.

## Business Insights
Recent weekly sales history provided a more accurate forecasting baseline than the seasonal approaches tested. The findings highlight the importance of monitoring recent demand patterns when making inventory and merchandising decisions.

## Project Files

- [Google Colab Notebook](./Project_4_Fashion_Retail_Demand_Forecasting.ipynb)
- [Project Case Study (PDF)](./Project_4_Fashion_Retail_Forecasting_Case_Study.pdf)
- [Forecast Results (CSV)](./forecast_results%5B1%5D.csv)
- [Weekly Upper-Body Sales Data (CSV)](./upper_body_weekly_sales%5B1%5D.csv)

## Visualizations

### Actual vs. Forecast
![Actual vs. Forecast](./actual_vs_forecast%5B1%5D.png)

### Category Sales Distribution
![Category Sales Distribution](./category_sales_distribution%5B1%5D.png)

### Forecast Error Comparisons
| Metric | Visualization |
|---|---|
| MAE | [View MAE comparison](./mae_comparison%5B1%5D.png) |
| RMSE | [View RMSE comparison](./rmse_comparison%5B1%5D.png) |
| WAPE | [View WAPE comparison](./wape_comparison%5B1%5D.png) |

## Limitations
The analysis focused on one product category and a historical test period. Recorded transactions represent observed sales rather than confirmed unmet customer demand.

## Dataset
[H&M Personalized Fashion Recommendations — Kaggle](https://www.kaggle.com/datasets/derrickmwiti/hm-personalized-fashion-recommendations)
