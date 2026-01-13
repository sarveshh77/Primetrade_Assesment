# 📊 Trader Behavior vs Bitcoin Market Sentiment

### (Hyperliquid × Fear–Greed Index Analysis)

## 📌 Project Overview

This project analyzes how **Bitcoin market sentiment (Fear & Greed Index)** influences **real trader behavior and performance** on the Hyperliquid exchange.
By combining emotional market data with transaction-level trade data, we uncover how psychology impacts **profitability, risk, and trading decisions**.

The goal is to understand:

> How do traders behave differently when the market is fearful versus greedy?

---

## 📂 Datasets Used

### 1️⃣ Historical Trader Data (Hyperliquid)

Contains detailed trade-level information:

* Account
* Coin
* Execution Price
* Trade Size (USD & Token)
* Buy/Sell Direction
* Timestamp
* Closed PnL (profit or loss)
* Fees

Each row represents a **real executed crypto trade**.

---

### 2️⃣ Bitcoin Fear & Greed Index

Tracks overall Bitcoin market emotion per day:

* Fear
* Extreme Fear
* Neutral
* Greed
* Extreme Greed

This dataset represents **crowd psychology** in the crypto market.

---

## 🔗 Methodology

1. **Timestamp Normalization**
   Trade timestamps were converted from milliseconds to calendar dates.

2. **Data Integration**
   Trades were merged with the Fear–Greed Index using the date, allowing each trade to be labeled with:

> The market sentiment when it occurred.

3. **Feature Engineering**
   Created:

* Win/Loss flag
* Risk-adjusted return (PnL / Trade Size)

4. **Sentiment-Based Analysis**
   Metrics were computed for each sentiment category:

* Average Profit
* Win Rate
* Trade Size (Risk)
* Risk-Adjusted Return

5. **Visualization**
   Boxplots and statistical summaries were used to compare trader behavior across different market moods.

---

## 📊 Key Findings

* **Greed leads to higher risk**
  Traders place significantly larger trades during Greed and Extreme Greed.

* **Fear leads to more disciplined trading**
  Even though trade sizes are smaller, win rates are often higher during Fear.

* **Extreme Greed is dangerous**
  It produces the largest losses due to emotional over-confidence and excessive leverage.

* **Best risk-adjusted returns occur during Fear**
  Traders earn more per dollar risked when the market is fearful.

---

## 🧠 Behavioral Interpretation

Crypto traders are strongly influenced by **crowd emotion**:

| Market Mood   | Trader Behavior                                      |
| ------------- | ---------------------------------------------------- |
| Fear          | Cautious, smaller trades, higher accuracy            |
| Greed         | Aggressive, larger positions, emotional over-trading |
| Extreme Greed | Overconfidence, large losses                         |

This confirms classic behavioral finance patterns in crypto markets.

---

## 💡 Trading Implications

* **Reduce leverage during Extreme Greed**
* **Increase exposure during Fear for better risk-adjusted returns**
* **Use sentiment as a risk-management signal**

Market emotion can be used as an **alpha-generating trading indicator**.

---

## 🛠 Tech Stack

* Python
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 📁 Project Structure

```
TraderSentimentAnalysis/
│
├── data/
│   ├── historical_data.csv
│   ├── fear_greed_index.csv
│
├── analysis.ipynb
├── README.md
```

---

## 🎯 Conclusion

This project demonstrates that **Bitcoin market sentiment directly influences trader risk-taking and profitability**.
By combining psychological indicators with trading data, we can design **smarter, sentiment-aware trading strategies**.
