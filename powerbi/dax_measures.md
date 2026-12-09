# Power BI DAX Measures

All measures reference the `'superstore_cleaned'` table exported by `notebooks/01_validation_and_feature_engineering.ipynb`.

## Base and Simulation Measures

### Total Sales
Purpose: Total sales revenue across all selected line items.

```dax
Total Sales = SUM('superstore_cleaned'[Sales])
```

### Total Profit
Purpose: Total profit across all selected line items.

```dax
Total Profit = SUM('superstore_cleaned'[Profit])
```

### Profit Margin in %
Purpose: Aggregate profit margin computed as total profit divided by total sales.

```dax
Profit Margin in % = DIVIDE([Total Profit], [Total Sales], 0)
```

### Simulated Profit (Cap 20%)
Purpose: Total simulated profit when discounts above 20% are capped at 20%.

```dax
Simulated Profit (Cap 20%) = SUM('superstore_cleaned'[Sim_Profit_Cap20])
```

## Over-20% Discount and Scenario Measures

### Over 20% Discount Profit
Purpose: Total profit (net loss) from line items with a discount strictly above 20%.

```dax
Over 20% Discount Profit = CALCULATE([Total Profit], 'superstore_cleaned'[Discount] > 0.20)
```

### Sales Over 20%
Purpose: Total sales from line items with a discount strictly above 20%.

```dax
Sales Over 20% = CALCULATE([Total Sales], 'superstore_cleaned'[Discount] > 0.20)
```

### Margin Over 20%
Purpose: Aggregate profit margin on line items with a discount strictly above 20%.

```dax
Margin Over 20% = DIVIDE([Over 20% Discount Profit], [Sales Over 20%])
```

### Share of Line Items >20%
Purpose: Fraction of all line items that received a discount strictly above 20%.

```dax
Share of Line Items >20% = DIVIDE(CALCULATE(COUNTROWS('superstore_cleaned'), 'superstore_cleaned'[Discount] > 0.20), COUNTROWS('superstore_cleaned'))
```

### Profit Upside (Cap 20%)
Purpose: Total profit difference between the 20%-capped simulation (100% demand retained) and actual profit.

```dax
Profit Upside (Cap 20%) = [Simulated Profit (Cap 20%)] - [Total Profit]
```

### Adjusted Upside (Cap 20%)
Purpose: Simulated profit upside scaled by the `[Demand Retained Value]` parameter (0% to 100%).

```dax
Adjusted Upside (Cap 20%) = VAR r = [Demand Retained Value] VAR AffectedSim = [Profit Upside (Cap 20%)] + [Over 20% Discount Profit] RETURN r * AffectedSim - [Over 20% Discount Profit]
```
