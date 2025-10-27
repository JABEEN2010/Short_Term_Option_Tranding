# Short-Term Options Trading Strategy Using Predictive Modeling

## Project Overview
This project implements a **short-term options trading strategy** by predicting stock price direction using historical data. The primary goal is to leverage machine learning models to inform trading decisions and evaluate profitability using financial metrics.

## Key Features
- Predicts short-term stock price movement (up/down) for Tesla (TSLA) using historical data.
- Implements multiple machine learning models:
  - Logistic Regression
  - Random Forest
  - XGBoost
- Incorporates technical indicators such as:
  - Moving Averages
  - Bollinger Bands
  - Volatility Heatmaps
- Evaluates strategy performance using Sharpe Ratio and other relevant financial metrics.
- End-to-end Python codebase with data visualization and time-series cross-validation.

## Dataset
- Historical stock data retrieved from **TC-2000**.
- Includes daily prices: Open, High, Low, Close, Volume.
- Derived features include moving averages, Bollinger Bands, and volatility indicators.

## Results

- The strategy predicts short-term stock price movement.

## Visualizations include:

- Stock price trends with predicted signals
- Volatility heatmaps
- Profitability charts

## Technologies Used

- Python (pandas, numpy, scikit-learn, xgboost, matplotlib, seaborn)
- Tableau for visualization
- TC-2000 for historical stock data
