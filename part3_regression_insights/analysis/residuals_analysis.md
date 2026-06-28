# Residual Analysis

Residuals were calculated as: Actual monthly_sales - Predicted monthly_sales (from the Multiple Regression model)

## Top 5 Positive Residuals (Sales exceeded model prediction)

| Observation | Predicted Sales | Residual |
|---|---|---|
| 298 | 651,503.26 | +111,659.19 |
| 112 | 603,760.08 | +109,851.08 |
| 187 | 661,296.73 | +104,610.22 |
| 104 | 521,231.68 | +104,282.36 |
| 254 | 695,217.87 | +103,829.07 |

## Top 5 Negative Residuals (Sales fell short of model prediction)

| Observation | Predicted Sales | Residual |
|---|---|---|
| 45 | 729,294.60 | -133,826.99 |
| 33 | 769,834.69 | -127,969.66 |
| 4 | 776,645.82 | -117,725.52 |
| 90 | 743,483.09 | -116,311.19 |
| 67 | 801,527.06 | -116,147.98 |

## Interpretation

Stores with large positive residuals significantly outperformed what footfall, staff_count, marketing_spend, and store type alone would predict - this suggests other factors (e.g. strong local management, a unique promotion, favorable local competition, or seasonality not captured by holiday_flag) may be driving extra sales at these locations.

Stores with large negative residuals underperformed despite having comparable footfall, staffing, and marketing investment to similar stores - this could indicate operational issues, poor local market fit, stronger nearby competition not fully captured by competitor_distance_km, or execution problems specific to that store.

## Limitation

The model explains 78.7% of variation in sales (R square = 0.787), meaning about 21% of the variation - including these residual gaps - is driven by factors not captured in this dataset. Without store-level qualitative data (management quality, local events, specific competitor actions), the exact cause of these residuals cannot be determined from this analysis alone.