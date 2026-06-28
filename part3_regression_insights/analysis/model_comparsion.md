# Model Comparison

## Comparison Table

| Model | Variables Used | R Square | Adjusted R Square | Significant Predictors (p<0.05) |
|---|---|---|---|---|
| Simple Regression 1 | footfall | 0.736 | 0.735 | footfall |
| Simple Regression 2 | staff_count | 0.652 | 0.651 | staff_count |
| Multiple Regression | footfall, staff_count, marketing_spend, is_Mall | 0.787 | 0.784 | footfall, marketing_spend, is_Mall |

## Analysis

**Best performing model:** The Multiple Regression model has the highest R Square (0.787) and Adjusted R Square (0.784), meaning it explains the most variation in monthly_sales while still accounting for the added complexity of extra variables (adjusted R² penalizes unnecessary variables, and it still improved here, confirming the added variables are genuinely useful).

**Why Multiple Regression is the better model:**
- It improves explanatory power by ~5 percentage points over the strongest single predictor (footfall alone)
- It reveals that staff_count, despite looking strong on its own (R²=0.652), is not an independent driver of sales once footfall and marketing_spend are controlled for — this is a more accurate, nuanced understanding than either simple regression alone provides
- It captures a real business factor (store type) that simple regression on numerical variables alone would miss

**Why simple regression models still have value:**
- Easier to communicate to non-technical stakeholders ("more footfall = more sales")
- Useful for quick estimates when only one variable is available
- Confirms which single factors have the strongest standalone relationship with sales

**Recommendation:** Use the Multiple Regression model for forecasting and decision-making, since it provides the most accurate and complete picture of what drives monthly sales. Simple regression on footfall remains a good "quick estimate" tool when full data isn't available.