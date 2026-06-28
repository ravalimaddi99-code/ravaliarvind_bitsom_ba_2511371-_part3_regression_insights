## 1. Dataset Understanding

**Dataset:** business_regression_data.xlsx — 320 monthly store-level records across 4 regions and 4 store types.

**Dependent variable (what we're predicting):**
- monthly_sales (continuous, numerical)

**Independent variables (numerical):**
- marketing_spend
- footfall
- avg_discount_pct
- staff_count
- inventory_availability_pct
- competitor_distance_km
- customer_rating
- monthly_profit (excluded as a predictor since it's a result of sales, not a driver of it)

**Independent variables (categorical):**
- region (East, North, South, West)
- store_type (Residential, High Street, Airport, Mall)
- holiday_flag (binary: 0/1, already numeric-coded)

**Data cleaning needs identified:**
- competitor_distance_km has 6 missing values
- customer_rating has 8 missing values
- No missing values in monthly_sales or any other core columns
- No duplicate store/month combinations expected, but will verify during cleaning

**Initial correlation check with monthly_sales:**
- footfall: strong positive correlation (~0.86)
- staff_count: strong positive correlation (~0.81)
- marketing_spend: moderate positive correlation (~0.41)
- holiday_flag, inventory_availability_pct, customer_rating, avg_discount_pct, competitor_distance_km: weak correlation

## 2. Dataset Description
business_regression_data.xlsx contains 320 monthly store-level records across 4 regions (East, North, South, West) and 4 store types (Residential, High Street, Airport, Mall). It includes operational metrics (footfall, staff_count, inventory_availability_pct), financial metrics (marketing_spend, avg_discount_pct, monthly_sales, monthly_profit), and contextual metrics (competitor_distance_km, customer_rating, holiday_flag). Missing values were found in competitor_distance_km (6 records) and customer_rating (8 records); these were filled using column averages.

## 3. Tools Used
- Microsoft Excel (desktop) - Data Analysis ToolPak (Regression tool), formulas, sorting

## 4. Regression Approach
- Cleaned the dataset by imputing missing competitor_distance_km and customer_rating values with column averages
- Created dummy variables for store_type (is_HighStreet, is_Airport, is_Mall), using Residential as the baseline category
- Ran 2 simple linear regressions (monthly_sales vs footfall; monthly_sales vs staff_count) to understand individual variable relationships
- Ran 1 multiple linear regression combining footfall, staff_count, marketing_spend, and is_Mall to understand combined effects and control for correlation between variables
- Conducted residual analysis to identify stores whose actual sales deviated most from model predictions

## 5. Model Equations
**Simple Regression 1:** monthly_sales = 446410.58 + 35.68 x footfall (R square = 0.736)

**Simple Regression 2:** monthly_sales = 400551.47 + 16984.03 x staff_count (R square = 0.652)

**Multiple Regression:** monthly_sales = 384418.74 + 29.67 x footfall + 2103.04 x staff_count + 1.13 x marketing_spend + 14113.08 x is_Mall (R square = 0.787)

## 6. Model Comparison
The Multiple Regression model outperforms both simple regressions, with the highest R square (0.787) and Adjusted R square (0.784). It reveals that staff_count, despite a strong standalone relationship with sales (R square = 0.652), is not statistically significant once footfall and marketing_spend are controlled for (p = 0.129) - its apparent effect was driven by correlation with footfall rather than an independent relationship.

## 7. Residual Analysis Summary
Top 5 positive residuals (Observations 298, 112, 187, 104, 254) represent stores that sold significantly more than the model predicted, suggesting unmeasured positive factors (e.g. strong local management, favorable local conditions). Top 5 negative residuals (Observations 45, 33, 4, 90, 67) represent stores that underperformed expectations, warranting operational review. About 21% of sales variation remains unexplained by the model, indicating real-world factors beyond this dataset also influence sales.

## 8. Final Recommendation
Use the Multiple Regression model as the primary tool for sales forecasting and decision-making. Prioritize footfall-driving initiatives and continue current marketing spend levels, both shown to have significant, reliable positive effects on sales. Investigate what drives the Mall location sales advantage (~Rs 14,113/month over Residential) to potentially replicate elsewhere. Re-evaluate staffing decisions based on operational needs rather than as a direct sales-growth lever, since staff_count alone does not significantly predict sales once footfall is accounted for.

## 9. Assumptions and Limitations
- Missing values (competitor_distance_km, customer_rating) were imputed using column averages, which may understate their true relat