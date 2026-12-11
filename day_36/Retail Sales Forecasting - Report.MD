# Retail Sales Forecasting Brief
**Prepared for: Store Manager**

### 1. Patterns in the Sales Data

The dataset contains four years of daily sales data, from January 2021 to December 2024.

The analysis shows:
- **Weekly seasonality:** Sales follow repeating patterns across different days of the week.
- **Long-term trend:** Sales levels change over time, rather than remaining constant.
- **Daily fluctuations:** Sales can vary considerably from one day to another.
- **Strong historical relationship:** Yesterday's sales and sales from the same day last week are useful indicators of current sales.

The STL decomposition suggests that trend and seasonality explain approximately 87.21% of the variation in sales.

### 2. Model Performance vs Baseline

I compared a Random Forest forecasting model against the best simple baseline, which predicts sales using the same day from the previous week.

| Forecasting Method | MAE |
|---|---:|
| Seasonal Naive Baseline | 181.46 |
| Random Forest Model | 176.48 |

The Random Forest achieves a lower MAE, improving forecasting error by approximately 2.7% compared with the baseline.

This means the model makes slightly more accurate predictions, although the improvement is relatively small.

### 3. Recommendation

**Recommendation: Deploy the Random Forest model cautiously as a monitored pilot.**

The model performs better than the seasonal naive baseline under TimeSeriesSplit validation, which tests forecasting on future dates using past data.

However, its improvement is small. I would monitor its actual performance before relying on it for important inventory and staffing decisions.

The seasonal naive baseline should remain available as a fallback.

### 4. Information That Could Improve Forecasting

The following additional information could help improve accuracy:

- Public holidays and local festivals, which can affect customer demand.
- Product prices and discount information.
- Stock availability and stockout records.
- Marketing campaigns and special events.
- Weather information, including temperature and rainfall.

These factors could help explain sales changes that historical sales patterns alone cannot capture.

### 5. One Important Limitation

The model is trained on only four years of historical data from one store. Therefore, its performance may not generalize to other stores or unexpected changes in customer demand.

**Final Conclusion:** The Random Forest is a promising improvement over the simple baseline, but its advantage is modest. A monitored pilot with regular performance checks is recommended before full operational reliance.