# 📊 Data Science Assignment: Trader Performance vs Market Sentiment

## 🚀 Project Overview
This project analyzes the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader behavior/performance on the Hyperliquid platform.  

The objective is to uncover behavioral patterns across different market conditions and derive insights that can inform smarter, data-driven trading strategies.

---

## ⚙️ Methodology

### 🧹 Data Cleaning & Alignment
- Converted timestamps to a consistent datetime format  
- Aligned sentiment and trading data on a daily level  
- Checked and handled missing values and duplicates  
- Ensured consistency between datasets before merging  

---

### 🛠️ Feature Engineering
- **Daily PnL per trader** (aggregated closedPnL)  
- **Win Rate** = Profitable Trades / Total Trades  
- **Average Trade Size**  
- **Leverage Usage**  
- **Trade Frequency (number of trades per day)**  
- **Long/Short Ratio**  

---

### 📊 Segmentation
- **Frequent vs Infrequent Traders** (based on trade count)  
- **Top Performers (Top 20%)** based on total PnL  
- Behavioral comparison across sentiment regimes  

---

## 🔍 Key Insights

### 🔥 1. The “Fear” Efficiency
- Despite lower win rates, **average PnL per trade is highest during Fear periods (~$5,328)**  
- Suggests that selective, high-conviction trades (e.g., dip buying) drive profits  

---

### ⚠️ 2. Panic Trading Behavior
- Trade frequency increases by **~70% during Extreme Fear**  
- Win rate drops significantly (~32.9%)  
- Indicates emotional trading and “revenge trading” behavior  

---

### 📈 3. Euphoria Stability
- **Highest win rates (~38.6%) observed during Extreme Greed**  
- Lower trading frequency suggests more selective, trend-following strategies  
- Greed phases provide more predictable trading conditions  

---

## 🎯 Strategy Recommendations

### 🛑 Panic Circuit Breaker
- Limit trading activity during Fear periods  
- Example: cap trades at **max 40 trades/day when sentiment < 20**  
- Prevents losses from overtrading in volatile conditions  

---

### 📊 Volatility-Based Position Sizing
- Increase position size by **15–20% during Fear phases**  
- Focus on fewer, high-quality trades  
- Leverages higher risk-reward opportunities in volatile markets  

---

## 🧠 Conclusion
Market sentiment has a significant impact on both trader performance and behavior.  

- Fear leads to volatility, overtrading, and lower accuracy  
- Greed encourages structured, trend-following strategies  
- Managing risk and adapting behavior to sentiment can significantly improve trading outcomes  

---

## ⚙️ Setup (Optional - Local)

### Clone the repository
```bash
git clone https://github.com/renukarandhir/market-sentiment-vs-trader-performance.git
cd market-sentiment-vs-trader-performance
