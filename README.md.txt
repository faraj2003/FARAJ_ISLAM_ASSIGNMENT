README: Trading Performance Analysis with Fear & Greed Index

Project Overview
This project provides a comprehensive analysis of how market sentiment, quantified by the Fear & Greed Index (FGI), influences trading performance. It merges historical trade data with FGI values to evaluate the relationship between market mood and key performance indicators like Profit and Loss (PnL), return percentage, and leverage usage.
The analysis is performed using a Jupyter Notebook (notebook_1.ipynb) and generates several key visualizations and statistical summaries to identify potential correlations and successful trading strategies based on market sentiment.

Analysis Highlights
The notebook is designed to address the following key questions:
* How does PnL distribution vary across different Fear & Greed classifications (e.g., Extreme Fear, Neutral, Extreme Greed)?
* What is the relationship between the trade side (Buy/Sell) and PnL under different market sentiment conditions?
* Is there a correlation between the raw Fear & Greed index value and the trade return percentage?
* How does the use of Leverage affect trade returns across varying market sentiments?

Setup and Installation
Prerequisites
You need a Python environment with the following libraries installed:
* pandas
* numpy
* matplotlib
* seaborn
* os
Installation
Clone the repository (or download the files) and install the required dependencies:
Bash
# Assuming you are using pip
pip install pandas numpy matplotlib seaborn

Data
The analysis requires two primary input files in CSV format:
1. trade_data.csv: Contains details of historical trades.
o Required Columns: PnL, Side, Leverage, return_pct, and a Timestamp column for merging.
2. fg_index.csv: Contains historical Fear & Greed index data.
o Required Columns: value (raw index value), classification (categorical sentiment), and a Timestamp column.
Note: The notebook is configured to load these files directly. Ensure your files are named correctly and placed in the working directory of the notebook.

Usage
1. Open the Notebook: Launch the Jupyter Notebook or Google Colaboratory environment and open notebook_1.ipynb.
2. Run Cells: Execute all cells in the notebook sequentially.
3. Review Output: The notebook will:
o Print statistical summaries (e.g., correlation between Fear & Greed value and trade return).
o Save generated plots to the specified output path (e.g., fg_vs_pnl.png, side_vs_pnl.png, leverage_vs_return.png).
o Display the plots inline within the notebook.

Generated Visualizations (Examples)
Some of the charts that are generated and saved by the script:
1. fg_vs_pnl.png: Box plot showing the distribution of PnL across the different market sentiment categories.
2. side_vs_pnl.png: Box plot illustrating PnL segmented by both market sentiment and trade side (Buy or Sell).
3. leverage_vs_return.png: Scatter plot visualizing the relationship between leverage and percentage return, colored by the FGI sentiment classification.
4. Heatmap: A pivot table visualization of the average trade return percentage, grouped by sentiment classification and trade side.

