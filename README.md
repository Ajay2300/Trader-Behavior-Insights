# Trader Behavior Insights  
### Junior Data Scientist Assignment – Primetrade.ai

---

## 📌 Project Objective

This project analyzes how trader performance and behavior vary across different market sentiment regimes (Fear, Neutral, Greed, Extreme Greed).

Using historical trade execution data merged with the Fear & Greed Index, we investigate:

- Does sentiment affect trader profitability?
- Do traders change behavior based on sentiment?
- Do different trader segments respond differently to market conditions?
- Can trade-level behavior predict profitability?

---

## 📂 Dataset Overview

### 1️⃣ Historical Trade Data (`historical_data.csv`)
Contains trade-level execution data:
- Account ID
- Trade direction
- Execution price
- Position size (USD & tokens)
- Fees
- Closed PnL
- Timestamp

### 2️⃣ Fear & Greed Index (`fear_greed_index.csv`)
Contains daily sentiment classification:
- Date
- Sentiment classification (Fear, Neutral, Greed, Extreme Greed)
- Sentiment index value

---

## ⚙️ Methodology

### Step 1: Data Preparation
- Standardized column names
- Converted timestamps to datetime format
- Extracted daily date from trade timestamps
- Validated missing values and duplicates
- Merged trade data with daily sentiment data

### Step 2: Feature Engineering
Created key behavioral and performance metrics:
- Trade-level win indicator
- Daily PnL aggregation
- Average trade size
- Win rate
- Trader segmentation (Large vs Small based on median size)

### Step 3: Sentiment-Based Analysis
Compared performance across sentiment regimes:
- Average PnL
- Win rate
- Behavioral shifts
- Segment-wise performance

### Step 4: Trade-Level Predictive Model (Bonus)
Built a Random Forest classifier to predict trade profitability using:
- Trade direction
- Position size
- Fees
- Sentiment classification

Feature importance analysis was performed to interpret model drivers.

---

## 🔍 Key Insights

### 1️⃣ Performance is Sentiment-Dependent
Profitability peaks during Greed regimes and declines during Extreme Greed, suggesting diminishing returns in overheated markets.

### 2️⃣ Large Traders Significantly Outperform
Large traders consistently generate higher average PnL across all sentiment regimes compared to small traders.

### 3️⃣ Trade Structure Dominates Profitability
Trade-level modeling shows that direction and position characteristics are stronger predictors of profitability than sentiment alone.

---

## 💡 Strategy Recommendations

### Strategy 1: Scale Exposure During Greed (Not Extreme Greed)
Increase participation during bullish regimes but apply scaling caps during Extreme Greed.

### Strategy 2: Prioritize Large, Consistent Traders
Allocate capital toward larger traders with consistent performance and apply tighter risk control to smaller traders during Fear regimes.

---

## 📊 Results Summary

- Clean merge of trade and sentiment data
- Clear sentiment-performance differentiation
- Behavioral segmentation insights
- Trade-level ML model (~92% accuracy)
- Feature importance validation to avoid overclaiming sentiment impact

---

## 🛠️ Tech Stack

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

---
