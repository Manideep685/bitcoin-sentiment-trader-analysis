# bitcoin-sentiment-trader-analysis
Analysis of 211K+ Hyperliquid trades vs Bitcoin Fear &amp; Greed Index
📊 Bitcoin Market Sentiment × Trader Performance Analysis
Uncovering hidden patterns between market sentiment and trader behavior using 211,000+ real trades from Hyperliquid.
🔍 Project Overview
This project explores the relationship between Bitcoin Fear & Greed Index and historical trader performance on the Hyperliquid decentralized exchange. By merging sentiment data with 211,224 real trades, this analysis uncovers actionable insights for smarter trading strategies.
📁 Datasets Used
Dataset
Description
historical_data.csv
211,224 trades from Hyperliquid (accounts, PnL, size, direction, timestamp)
fear_greed_index.csv
Daily Bitcoin Fear & Greed Index (Extreme Fear → Extreme Greed)
🛠️ Tools & Technologies
Python — Data loading, cleaning, merging, analysis
Pandas — Data manipulation and groupby analysis
NumPy — Numerical computations
Chart.js — Interactive charts and visualizations
HTML + CSS + JavaScript — Interactive dashboard UI
📊 Analysis Steps
Data Loading — Loaded both CSV files using pandas read_csv()
Data Cleaning — Handled missing values, converted date formats, fixed data types
Data Merging — Joined datasets on date column using df.merge()
Exploratory Analysis — Grouped by sentiment, calculated win rate, PnL, profit factor
Visualization — Built 13 interactive charts across 9 analysis sections
Insights — Derived 6 key insights and 6 trading strategies
🔑 Key Findings
Sentiment
Win Rate
Profit Factor
Avg PnL/Trade
Extreme Fear
76.2%
2.16×
$71.03
Fear
87.3%
6.66×
$112.63
Neutral
82.4%
4.32×
$71.20
Greed
76.9%
3.03×
$85.40
Extreme Greed
89.2%
11.02×
$130.21
💡 Top Insights
Extreme Greed has the highest profit factor (11×) — most efficient trading environment
Fear regime produces the largest position sizes ($8,041 avg) — traders size up when others panic
Shorting during Fear ($1.91M) outperforms going Long ($1.43M)
Panic selling in Extreme Fear has only 42% win rate — worst trading behavior
12:00 IST is the most profitable trading hour ($243 avg PnL)
One trader achieved a 99.1% win rate across 10,000 trades
📈 Dashboard Features
📊 PnL breakdown by all 5 sentiment categories
📉 Monthly PnL trend (2024–2025)
⏰ Hourly win rate patterns
🔄 Fear vs Greed regime comparison
🏆 Top trader leaderboard
💰 Top 10 coins by PnL
📡 Long vs Short strategy analysis
🚀 How to View
Download bitcoin_sentiment_trader_analysis.html
Open in any web browser
Interact with all 13 charts
👤 Author
Manideep Gopishetti
B.Tech CSE (AI/ML) — Vaageswari College of Engineering, Karimnagar
GitHub: @Manideep685
