# Model Equations and Variable Documentation

## Dummy Variables Created

**Categorical variable encoded:** store_type (4 categories: Residential, High Street, Airport, Mall)

**Baseline category:** Residential (no dummy column created for this — it is the reference category all others are compared against)

**Dummy columns created:**
- is_HighStreet = 1 if store_type is "High Street", else 0
- is_Airport = 1 if store_type is "Airport", else 0
- is_Mall = 1 if store_type is "Mall", else 0

**Why this approach:** Using one category as a baseline avoids the dummy variable trap (perfect multicollinearity) and allows each dummy coefficient to represent the difference in sales for that store type relative to a Residential store, holding other variables constant.

## Simple Regression 1: monthly_sales vs footfall

Equation: monthly_sales = 446410.58 + 35.68 × footfall

R Square: 0.736 (footfall explains 73.6% of variation in monthly sales)
P-value: <0.001 (highly significant)