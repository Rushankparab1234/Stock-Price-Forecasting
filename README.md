# 📈 Stock Price Forecasting using ARIMA (Time Series Analysis)

## 📌 Project Overview

This project implements a **Stock Price Forecasting** system using the **ARIMA (AutoRegressive Integrated Moving Average)** time series model. The objective is to analyze historical stock prices, identify trends, evaluate the forecasting model, and predict future stock prices for the next **30 business days**.

The project covers the complete workflow of a time series forecasting problem, including data preprocessing, exploratory data analysis (EDA), stationarity testing, ARIMA modeling, model evaluation, and future forecasting.


## 🎯 Objectives

- Load and preprocess historical stock price data.
- Visualize stock price trends.
- Calculate and analyze moving averages.
- Check stationarity using the Augmented Dickey-Fuller (ADF) Test.
- Apply differencing to make the series stationary.
- Build an ARIMA model for forecasting.
- Predict stock prices on the test dataset.
- Evaluate the forecasting model using multiple metrics.
- Forecast the next 30 business days.
- Visualize historical and forecasted stock prices.


## Intern ID: CITS9105

## 📂 Dataset

The dataset contains historical stock market data with the following columns:

| Column | Description |
|----------|-------------|
| Date | Trading Date |
| Open | Opening Price |
| High | Highest Price |
| Low | Lowest Price |
| Close | Closing Price |
| Adj Close | Adjusted Closing Price |
| Volume | Trading Volume |

**Target Variable:**

- Close Price

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- Jupyter Notebook


## 📚 Libraries

```python
pandas
numpy
matplotlib
statsmodels
scikit-learn
```

Install all dependencies using:

```bash
pip install -r requirements.txt
```



# 📊 Project Workflow

```
Load Dataset
      │
      ▼
Data Preprocessing
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Stock Trend Visualization
      │
      ▼
Moving Average Analysis
      │
      ▼
Train-Test Split
      │
      ▼
ADF Stationarity Test
      │
      ▼
Differencing
      │
      ▼
ACF & PACF Analysis
      │
      ▼
ARIMA Model Building
      │
      ▼
Forecast Test Data
      │
      ▼
Model Evaluation
      │
      ▼
Residual Analysis
      │
      ▼
Forecast Next 30 Business Days
```


# 📈 Exploratory Data Analysis

The following analyses were performed:

- Historical stock closing price trend
- 20-Day Moving Average
- 50-Day Moving Average
- Training and Testing split visualization

These visualizations help identify long-term trends, short-term fluctuations, and overall market behavior.


# 📉 Time Series Analysis

The project follows the standard ARIMA modeling process:

### 1. Stationarity Check

The Augmented Dickey-Fuller (ADF) Test was performed to determine whether the stock price series is stationary.

### 2. Differencing

Since stock prices are generally non-stationary, first-order differencing was applied to stabilize the mean.

### 3. ACF & PACF Analysis

Autocorrelation Function (ACF) and Partial Autocorrelation Function (PACF) plots were generated to analyze the time series characteristics and assist in ARIMA parameter selection.

### 4. ARIMA Model

The ARIMA model was trained on historical closing prices to forecast future values.


# 📊 Model Evaluation

The forecasting model was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

### Model Performance

| Metric | Value |
|---------|-------|
| MAE | **58.49** |
| RMSE | **64.28** |
| MAPE | **22.85%** |


# 📌 Interpretation

- The ARIMA model successfully captured the overall trend of historical stock prices.
- The model achieved an average prediction error of approximately **58.49** price units.
- The forecasting accuracy was affected by significant market volatility during the test period.
- Although ARIMA provides a solid baseline for time series forecasting, stock prices are influenced by numerous external factors that are not considered by the model.


# 📊 Future Forecast

After evaluating the model, the ARIMA model was retrained using the complete historical dataset.

The model was then used to forecast the next **30 business days** of stock prices.

The forecasted values were exported as:

```
30_Day_Stock_Forecast.csv
```


# 🚀 How to Run the Project

### Clone the Repository

```bash
git clone https://github.com/yourusername/Stock-Price-Forecasting.git
```

### Navigate to the Project Folder

```bash
cd Stock-Price-Forecasting
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

Open:

```
Stock_Price_Forecasting.ipynb
```

Run all cells sequentially.


# 📈 Skills Demonstrated

- Time Series Analysis
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Data Visualization
- Moving Average Analysis
- Stationarity Testing
- ADF Test
- Differencing
- ACF & PACF Analysis
- ARIMA Modeling
- Time Series Forecasting
- Model Evaluation
- Python Programming


# 📌 Limitations

- ARIMA is a univariate forecasting model and only uses historical closing prices.
- The model does not account for market news, economic events, investor sentiment, or company fundamentals.
- Prediction accuracy decreases for longer forecasting horizons.
- Stock markets are highly volatile and influenced by external factors beyond historical price movements.


# 🔮 Future Improvements

The project can be enhanced by:

- Implementing AutoARIMA for automatic parameter tuning.
- Comparing ARIMA with SARIMA.
- Building an LSTM-based deep learning forecasting model.
- Using Facebook Prophet for forecasting.
- Incorporating technical indicators (RSI, MACD, Bollinger Bands).
- Creating a Streamlit web application for interactive forecasting.
- Automatically downloading stock data using the `yfinance` API.


# 👨‍💻 Author

**Rushank Parab**

Bachelor of Engineering (Computer Science Engineering - AI & ML)

# ⭐ If you found this project helpful, consider giving it a star on GitHub!