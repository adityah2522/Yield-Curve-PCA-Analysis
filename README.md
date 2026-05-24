# Extracting Yield Curve Risk Factors: A PCA & Regime-Shift Analysis

## Project Overview
This project applies Principal Component Analysis (PCA) to daily US Treasury yield changes from 1990 to 2023. By compressing the entire yield curve into three hidden mathematical risk factors (Level, Slope, and Curvature), this analysis uncovers how bond market dynamics fundamentally restructure during periods of economic crisis.

Finally, the project overlays the VIX (equity market implied volatility) to visually and statistically demonstrate the "Flight to Safety" dynamic and the impact of Central Bank Zero Interest Rate Policies (ZIRP).

## Key Analytical Findings
In standard quantitative finance theory, the yield curve is governed by three principal components:
* **PC1 (Level - ~80%+ Variance):** Parallel shifts driven by broad macroeconomic trends (inflation, GDP growth).
* **PC2 (Slope - ~10-15% Variance):** Curve steepening/flattening driven by monetary policy and short-term rate expectations.
* **PC3 (Curvature - <5% Variance):** Mid-curve bowing driven by localized supply/demand imbalances.

**The Regime Shift:**
Through a rolling 252-day PCA calculation, this project proves that during periods of extreme equity market fear (represented by massive VIX spikes during the 2008 Lehman Collapse and the 2020 COVID Pandemic), the standard market regime breaks. 

As capital flees stocks for the safety of US Treasuries, and the Federal Reserve aggressively slashes short-term rates to 0%, the dominance of the **Level (PC1)** factor sharply drops, while the **Slope (PC2)** factor violently spikes. This quantifies the exact mechanical shift in the bond market during a crisis.

## Data Sources
* **US Treasury Par Yield Curve Rates (1990-2023):** Daily constant maturity yields.
* **CBOE Volatility Index (VIX):** Daily close data to measure equity market fear.

## Technologies Used
* `Python 3.x`
* `pandas` & `numpy` for data manipulation and alignment.
* `scikit-learn` for StandardScaler and PCA modeling.
* `matplotlib` for dual-axis time-series visualization.

## How to Run This Project
1. Clone this repository to your local machine.
2. Ensure you have the required libraries installed: `pip install pandas numpy scikit-learn matplotlib`
3. Open the `yield_curve_pca.ipynb` notebook using Jupyter.
4. Run all cells. The dataset is included in this repository, so the relative file paths will execute perfectly out of the box.