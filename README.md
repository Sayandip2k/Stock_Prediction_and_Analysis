Stock Price Tracker & Predictor

This project tracks live stock prices of Apple (AAPL), Tesla (TSLA), and Microsoft (MSFT) using the yfinance API, stores the data in Excel, and applies Linear Regression (scikit-learn) to predict short-term price trends. The system also features real-time visualization and email alerts when stock prices fall below specified thresholds.

Features

1) Live Stock Tracking: Fetches the latest stock prices at regular intervals.

2) Excel Data Storage: Automatically logs stock prices with timestamps.

3) Linear Regression Predictions: Generates trend lines and forecasts for upcoming time steps.

4) Visual Dashboard: Real-time graph updates for clear trend representation.

5) Email Alerts: Sends instant Gmail notifications when stocks cross alert thresholds.

Technical Details

1) Data Source: Yahoo Finance (yfinance)

2) Data Handling: pandas, openpyxl

3) Visualization: matplotlib

4) Prediction Model: scikit-learn Linear Regression

5) Automation: Continuous monitoring loop with interval-based updates

6) Alerts: Gmail SMTP for price-drop notifications

Achievements

1) 2Automated real-time monitoring and storage of 3 major stocks.

2) Developed a trend prediction pipeline producing short-term forecasts.

3) Integrated alert mechanism that ensures timely stock tracking.

MIT License © 2025 Sayandip Sharangi
