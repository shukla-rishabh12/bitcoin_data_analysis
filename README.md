# 📊 Trader Behavior Analysis Using Bitcoin Fear & Greed Index

## 📌 Project Overview

This project explores how **market sentiment (Fear & Greed)** influences **trader behavior and trading performance**.  
The analysis is based on real historical trading data from **Hyperliquid**, combined with the **Bitcoin Fear & Greed Index**.

The main objective is to understand how traders react under different emotional market conditions and how those reactions impact profitability.

### Key goals of this analysis:
- Identify **profitability patterns** under different sentiments  
- Study **BUY vs SELL behavior**
- Analyze **trade size variation**
- Understand **risk behavior** across market phases  

This study can help in designing **smarter, sentiment-aware trading strategies**.

---

## 📁 Datasets Used

### 1️⃣ Historical Trader Data (Hyperliquid)

This dataset contains **211,000+ real trades**, including:
- Coin traded
- Execution price
- Trade size (tokens and USD)
- Buy / Sell side
- Trade direction (Open / Close Long & Short)
- Closed PnL
- Trading fees

### 2️⃣ Bitcoin Fear & Greed Index

This dataset provides **daily market sentiment**, classified as:
- Extreme Fear  
- Fear  
- Neutral  
- Greed  
- Extreme Greed  

📌 Both datasets were **cleaned and merged using the Date column**.

---

## 🧹 Data Cleaning & Preparation

The following steps were performed before analysis:

- Converted timestamps into proper datetime format  
- Removed irrelevant identifiers (Account, transaction hashes, IDs)  
- Handled missing sentiment values  
- Standardized sentiment labels  
- Merged trader data with sentiment data at the **daily level**

### Final merged dataset:
- **Rows:** 211,224  
- **Columns:** 14  
- **Memory usage:** ~21 MB  

---

## 📊 Exploratory Data Analysis (EDA)

### 📌 Sentiment Distribution (Trade Count)

| Sentiment        | Trade Count |
|------------------|------------|
| Fear             | 61,837 |
| Greed            | 50,303 |
| Extreme Greed    | 39,992 |
| Neutral          | 37,686 |
| Extreme Fear     | 21,400 |

**Observation:**  
Most trading activity happens during **Fear and Greed**, showing high trader participation during emotional market phases.

---

## 💰 Profitability by Market Sentiment

### Average Closed PnL per Trade

| Sentiment        | Avg PnL |
|------------------|--------|
| Extreme Greed    | 67.89 |
| Fear             | 54.29 |
| Greed            | 42.74 |
| Extreme Fear     | 34.53 |
| Neutral          | 34.30 |

**Insight:**  
- **Extreme Greed** delivers the highest profit per trade  
- **Fear** provides more **stable and consistent profits** due to higher trade volume  

---

## 📈 Trade Size Analysis (USD)

| Sentiment        | Avg Trade Size (USD) |
|------------------|---------------------|
| Fear             | $7,816 |
| Greed            | $5,736 |
| Neutral          | $4,782 |
| Extreme Fear     | $5,349 |
| Extreme Greed    | $3,112 |

**Insight:**  
Traders place **larger bets during Fear**, indicating a **contrarian approach** where positions are built when others hesitate.

---

## 🔁 BUY vs SELL Behavior

### Trade Count by Sentiment

| Sentiment        | BUY | SELL |
|------------------|-----|------|
| Extreme Fear     | 10,935 | 10,465 |
| Fear             | 30,270 | 31,567 |
| Greed            | 24,576 | 25,727 |
| Extreme Greed    | 17,940 | 22,052 |
| Neutral          | 18,969 | 18,717 |

**Observations:**
- SELL activity increases during **Greed and Extreme Greed**
- BUY activity is relatively stronger during **Fear**

➡️ This suggests **profit booking during Greed** and **position building during Fear**.

---

## 🧭 Directional Behavior Insights

Key patterns observed:
- **Open Long and Close Long** actions dominate during Fear  
- **Open Short and Close Short** increase during Greed  
- Risk events such as **liquidation or auto-deleverage** are extremely rare  

📌 Traders actively **rebalance positions** instead of over-leveraging.

---

## 🪙 Coin-Wise Performance Highlights

Top contributors to total profit:
- **@107** → Approximately **$3M Closed PnL**
- **HYPE, SOL, ETH** → Strong and consistent performers  
- **BTC and meme coins** → Moderate but stable participation  

---

## 📌 Key Takeaways

- 📈 **Fear is the most active and profitable sentiment overall**
- 💼 Traders take **larger positions during Fear**
- 💰 **Extreme Greed gives higher profit per trade**, but with smaller trade sizes
- 🔁 SELL pressure increases during Greed → profit booking behavior
- 🧠 The overall strategy reflects a **risk-aware, contrarian trading style**

---

## 📊 Power BI Dashboard

The Power BI dashboard includes:
- KPI cards (Total Trades, Total PnL, Average Trade Size)
- BUY vs SELL behavior by sentiment
- PnL comparison across sentiments
- Trade size variation
- Coin-wise profit contribution
- Time-based sentiment trends

---

## 🏁 Conclusion

This analysis clearly shows that **market sentiment plays a major role in shaping trader behavior and profitability**.  
The trader performs best when trading **against market fear**, demonstrating disciplined risk management and smart positioning.

> *“While most fear the market, profitable traders prepare.”*

---

## 🚀 Tools & Technologies Used

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Power BI
- Jupyter Notebook
- GitHub
