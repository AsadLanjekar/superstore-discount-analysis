# Superstore Discount Analysis: where discounting turns profit negative

At what discount level does discounting stop supporting healthy margins and start destroying profit, and which sub-categories, states, and products drive the losses?

![Superstore Discount Dashboard](images/dashboard.png)

## Key findings

Across 9,994 line items (total sales: 2,297,200.86; total profit: 286,397.02; overall margin: 12.47%), profit margin turns negative once discounts exceed 20%:

- **Margin by discount tier** (`sum(Profit) / sum(Sales)`):
  - `0% (No Discount)` (4,798 line items): **29.51%** (320,987.60 profit on 1,087,908.47 sales)
  - `1% - 20% (Low/Moderate)` (3,803 line items): **11.91%** (100,785.47 profit on 846,522.24 sales)
  - `21% - 40% (High)` (460 line items): **-15.30%** (-35,817.47 profit on 234,137.90 sales)
  - `> 40% (Heavy)` (933 line items): **-77.40%** (-99,558.59 profit on 128,632.25 sales)
- **Losses above 20% discount**: Line items with `Discount > 0.20` generated **-135,376.06** in profit (-135.38K).
- **Sub-categories (>20% discount)**: Losses were concentrated in **Binders** (-38,510.50), **Tables** (-30,698.22), and **Machines** (-29,555.35). **Copiers** was the only sub-category with positive profit above 20% discount (2,182.98).
- **Top loss states (>20% discount)**: **Texas** (-33,955.28), **Ohio** (-20,227.22), **Illinois** (-18,436.99), and **Pennsylvania** (-16,140.10).
- **Product example (>20% discount)**: `Cubify CubeX 3D Printer Double Head Print` lost **9,239.97** on **6,299.98** of sales at >20% discount.

## Method

- **Validation (`notebooks/01_validation_and_feature_engineering.ipynb`)**: Checked the 9,994 line items and 21 original columns in Python (Pandas, NumPy). Confirmed 0 missing values, 0 exact duplicate rows, and 0 invalid dates (`NaT`) after converting `Order Date` and `Ship Date` to `datetime64[ns]`.
- **Feature engineering**: Created `Discount_Tier` via `np.select` (`0% (No Discount)`, `1% - 20% (Low/Moderate)`, `21% - 40% (High)`, `> 40% (Heavy)`), `Shipping_Days`, `Above_20_Pct`, and cap-at-20% simulation columns (`List_Sales`, `Cost`, `Sim_Discount_Cap20`, `Sim_Sales_Cap20`, `Sim_Profit_Cap20`, `Over20_Loss_Dollars`).
- **DAX measures (`powerbi/dax_measures.md`)**: Computed aggregate margin (`sum(Profit) / sum(Sales)`), >20% discount sales and profit, share of line items >20%, and cap-at-20% upside.
- **Demand-retention scenario slider**: A Power BI parameter (`[Demand Retained Value]`, 0% to 100%) scales the simulated upside from capping discounts at 20%, producing a scenario range from **135,376.06** (0% demand retained) to **219,190.99** (100% demand retained).

## Assumptions and limitations

- **Association is not causation**: Negative margins at higher discount tiers do not prove that discounting alone caused the losses; low-margin categories or slow-moving items may simply be discounted harder.
- **Simulation assumptions**: The cap-at-20% calculation assumes unit costs stay constant, pre-discount list prices are unchanged, quantity responds only through the demand-retention parameter, and there are no cross-sell or competitor effects. The 135.38K–219.19K range is a scenario range, not a forecast.
- **Interpretation of the 135.38K end**: The 135.38K figure at 0% demand retention is not a "safe" floor; it occurs mathematically because the >20% discount group is net-negative in total, so dropping all >20% line items removes their net loss.
- **State-level results**: State loss rankings reflect where heavy discounting occurred in this dataset, not underlying state quality or market potential.
- **Sample dataset**: The data is public sample data, not a real company's operational records.

## Repo structure

```text
superstore-discount-analysis/
  README.md
  LICENSE
  .gitignore
  requirements.txt
  data/
    raw/
      README.md
    processed/
  notebooks/
    01_validation_and_feature_engineering.ipynb
  powerbi/
    discount_dashboard.pbix
    dax_measures.md
  images/
    dashboard.png
```

## How to reproduce

1. Install Python (tested with Python 3.14; Python 3.10+ recommended) and dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Obtain the public Superstore sample CSV from the dataset source and place it at `data/raw/Superstore.csv`.
3. Open and run all cells in `notebooks/01_validation_and_feature_engineering.ipynb` to validate the data, verify summary numbers, and export `data/processed/superstore_cleaned.csv`.
4. Open `powerbi/discount_dashboard.pbix` in Power BI Desktop (GitHub cannot preview `.pbix` files) and point the data source to `data/processed/superstore_cleaned.csv`.

## Data source and license

- **Source**: Public Superstore sample dataset (9,994 line items, 21 columns). [Add original dataset URL here]
- **License and redistribution**: The raw and processed CSV files are not redistributed in this repository because redistribution rights for the dataset are not confirmed/granted. Check the source page for license terms.
- **Code license**: The code and documentation in this repository are licensed under the MIT License (`LICENSE`).

## Next steps

- Add a year-by-year trend view backed by a proper date table in Power BI.
- Evaluate margin-based discount caps rather than a single flat 20% threshold.
- Estimate a break-even discount level per sub-category.
