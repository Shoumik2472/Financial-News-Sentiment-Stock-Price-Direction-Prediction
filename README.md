# 📈 News-Driven Stock Price Direction Prediction Using NLP and LSTM

## 📌 Project Overview
This project analyzes the **impact of daily financial news on stock price movements** using **Natural Language Processing (NLP)** and **Deep Learning** techniques.  
By integrating **API-fetched financial news** with **historical stock market data**, the model predicts **next-day stock price direction (up/down)**.

The end-to-end pipeline includes:
- Data collection via APIs
- Text preprocessing and sentiment analysis
- News embedding using Word2Vec
- Sequential modeling using LSTM

The final model achieves **~72% accuracy** in predicting next-day stock price direction.

---


---

## 📊 Data Sources

### 1️⃣ Stock Market Data
- **Source:** Yahoo Finance (`yfinance`)
- **Stock:** Apple Inc. (AAPL)
- **Period:** Jan 2021 – Dec 2024
- **Features:**
  - Open, High, Low, Close, Volume
  - Daily Returns
  - Log Returns
  - Rolling Volatility
  - Volume Change

### 2️⃣ Financial News Data
- **Source:** GDELT API
- **Query:** Apple Inc–related news
- **Granularity:** Daily
- **Processing Steps:**
  - Collected multiple headlines per day
  - Shifted weekend news to next trading day
  - Aggregated headlines by trading date
  - Aligned news strictly with stock trading calendars

---

## 🧹 Data Preprocessing

### News Text Processing
- Converted text to lowercase
- Removed punctuation, numbers, URLs
- Tokenized text and removed stopwords
- Lemmatized tokens
- Aggregated daily headlines
- Ensured trading-calendar alignment

### Sentiment Analysis
- **Tool:** VADER (NLTK)
- **Output:** Compound sentiment score ∈ [−1, 1]
- **Usage:** Daily sentiment score aligned with stock prices

---

## 🧠 Feature Engineering

- **Text Embeddings:**
  - Word2Vec (Skip-gram)
  - Fixed-length vectors using average word embeddings

- **Numerical Features:**
  - Today’s Open price
  - Daily sentiment score

- **Target Variable:**
  - Next-day Open price
  - Binary direction label:
    - `1` → Price goes up
    - `0` → Price goes down

---

## 🤖 Model Architecture

### LSTM-Based Model
- Inputs:
  - Word2Vec news embeddings
  - Sentiment score
  - Today’s Open price
- Lookback window: 5 days
- Output:
  - Next-day Open price
- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)

### Direction Prediction
- Converted regression output into **up/down movement**
- Evaluated using:
  - Accuracy
  - Confusion Matrix
  - Classification metrics

---

## 📈 Results

- **Directional Prediction Accuracy:** ~72%
- Demonstrates that **news sentiment and textual semantics improve short-term market prediction**
- Directional forecasting proved more stable than exact price prediction

---

## 🧪 Key Experiments

- Actual vs predicted price direction comparison
- Model-only directional signals using predicted prices
- Alignment checks to avoid look-ahead bias
- Trading-calendar–aware data preprocessing

---

## 🛠️ Technologies Used

- Python
- Pandas, NumPy
- Yahoo Finance API (`yfinance`)
- GDELT API
- NLTK (VADER, tokenization)
- Gensim (Word2Vec)
- TensorFlow / Keras (LSTM)
- Scikit-learn

---

## 📌 Key Takeaways

- Financial news sentiment has a measurable impact on short-term stock movements
- Word embeddings capture semantic information beyond sentiment polarity
- LSTM effectively models temporal dependencies in multimodal financial data
- Directional prediction is more suitable for trading strategies than point forecasts

---

## 👤 Author

**Shoumik Das**  
M.Sc. IEOR, IIT Bombay  



