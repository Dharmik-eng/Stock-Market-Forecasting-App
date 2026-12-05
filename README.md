# Stock Market Forecasting App

An interactive stock market analysis and forecasting application developed using Python and Streamlit.

## Project Overview

This application analyzes historical stock market data and generates future price estimates using statistical time-series forecasting techniques.

Users can select stock ticker symbols, customize date ranges, analyze historical prices, and visualize forecasting results.

## Features

- Fetch historical stock data using Yahoo Finance.
- Select stock ticker symbols and date ranges.
- Interactive stock price visualizations using Plotly.
- Augmented Dickey-Fuller (ADF) test for stationarity analysis.
- Seasonal decomposition to analyze trend, seasonality, and residuals.
- SARIMAX time-series forecasting.
- Compare historical and forecasted stock prices.

## Technologies Used

- Python
- Streamlit
- Pandas
- yfinance
- Plotly
- Statsmodels
- SARIMAX

## Project Structure

```text
Stock-Market-Forecasting-App/
│
├── app.py
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Dharmik-eng/Stock-Market-Forecasting-App.git
```

### 2. Navigate to the project directory

```bash
cd Stock-Market-Forecasting-App
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Run the application

```bash
python -m streamlit run app.py
```

## Learning Outcomes

- Practical experience in Python programming.
- Understanding time-series analysis and forecasting.
- Working with financial datasets.
- Building interactive applications using Streamlit.
- Data visualization using Plotly.

## Disclaimer

This project is developed for educational and analytical purposes. Forecasts are statistical estimates and should not be considered financial or investment advice.
