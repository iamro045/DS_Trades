## Overview
This project analyzes the relationship between **trader performance** and the **Bitcoin Fear & Greed Index**.  
The objective is to uncover behavioral patterns that may drive smarter trading strategies.

## Steps Performed
1. **Data Cleaning**
   - Parsed trade timestamps into consistent datetime.
   - Normalized numeric fields (`size_usd`, `closed_pnl`, `leverage`).
   - Standardized sentiment labels (`Fear`, `Greed`).

2. **Feature Engineering**
   - Daily aggregates: total PnL, average trade size, leverage, profitability ratio.
   - Joined with Fear & Greed index by date.

3. **Exploratory Data Analysis**
   - Compared daily PnL distributions across Fear vs Greed.
   - Visualized profitability ratios and time series with sentiment.

4. **Statistical Testing & Modeling**
   - Mann-Whitney U test between Fear vs Greed PnL distributions  
     *(Result: insufficient overlapping data for reliable test)*.
   - Baseline Random Forest model predicting trade profitability  
     *(Result: insufficient overlap between sentiment & trades for training)*.

5. **Outputs**
   - Cleaned datasets (`csv_files/`)
   - Visualizations (`outputs/`)
   - Summary report (`ds_report.pdf`)

## Results & Insights
- Traders’ daily performance metrics were successfully aggregated.
- Market sentiment data was prepared and aligned by date.
- Due to limited overlap between sentiment and trading data ranges, advanced statistical testing and predictive modeling were inconclusive.
- Still, the framework is ready for larger datasets with better overlap.

## How to Run
1. Open [`notebook_1.ipynb`](notebook_1.ipynb) in Google Colab.
2. Upload the original datasets (`historical_data.csv`, `fear_greed_index.csv`).
3. Run all cells top to bottom.
4. Outputs will be saved in `csv_files/` and `outputs/`.

## Author
**Rohit Shinde**  
Junior Data Scientist – Candidate Assignment
"""

# Save to file
with open("README.md", "w") as f:
    f.write(readme_text)
