# Retail Sales Forecasting – Deployment Recommendation

**Prepared for:** Operations Manager
**Project:** Retail Sales Forecasting
**Forecast Horizon:** 28 Days

## 1. Recommended Forecasting Method and Expected Error

Based on rolling-origin backtesting across six windows, I recommend the **Seasonal Naive (Last Week)** forecasting method for deployment.

The model achieved a mean MAE of **222.25 sales units** and a worst-case MAE of **518.53 sales units**.

For comparison, ARIMA(2,1,2) achieved a mean MAE of 249.15 and a worst-case MAE of 543.04.

Seasonal Naive performed better than ARIMA in all six testing windows, making it the more reliable choice in this experiment.

## 2. Conditions Under Which the Model Performs Worst

The model performed worst during the sixth testing window (December 4–31, 2024), where its MAE increased to 518.53 sales units.

This indicates that repeating the previous week's sales pattern may not capture sudden changes in demand, seasonal changes, festivals, holidays or promotional activities.

These periods require additional business information to improve forecasting accuracy.

## 3. Is the Simple Baseline Good Enough?

Yes. In this experiment, the Seasonal Naive baseline was better than ARIMA in every testing window.

It achieved approximately 10.8% lower mean MAE than ARIMA. It is also simple, computationally efficient and easy to maintain.

Therefore, I recommend using Seasonal Naive as the current production forecasting method rather than deploying ARIMA without further improvements.

## 4. Additional Information That Could Improve Forecasting

The following information could improve forecasting accuracy:

- Festival and public holiday calendars.
- Promotional campaigns and discount percentages.
- Store-wise and product-wise sales information.
- Stock availability and out-of-stock records.
- Weather conditions and temperature.
- Changes in customer demand.

These variables can help the forecasting system understand demand changes that historical sales patterns alone cannot explain.

## 5. Model Refitting and Monitoring Strategy

I recommend reviewing forecasting performance every week and initially refitting the model monthly.

The system should compare predicted sales with actual sales and calculate MAE regularly.

Signs that the model has become stale include:

- Increasing MAE over consecutive weeks.
- Repeatedly underperforming compared with the baseline.
- Large errors during recent forecasting periods.
- Significant changes in customer demand or sales patterns.

If these problems occur consistently, the model should be investigated and updated.

## Final Recommendation

Based on the six rolling-origin backtesting windows, Seasonal Naive is the recommended forecasting method because it achieved lower mean MAE and lower worst-case MAE than ARIMA(2,1,2), while outperforming it in all six windows.

Although the baseline is simple, it currently provides better forecasting performance. It should be retained as the production method until an advanced model demonstrates consistent improvements across different periods.