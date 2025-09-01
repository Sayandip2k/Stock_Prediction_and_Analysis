 Real-Time Stock Tracker & Predictor

This project is a real-time stock monitoring and prediction system that fetches live prices of Apple (AAPL), Tesla (TSLA), and Microsoft (MSFT) using the yfinance API, stores them in an Excel database, and applies Linear Regression to forecast short-term trends with live-visualized graphs in Jupyter Notebook.

 Features

✅ Real-Time Stock Data: Fetches stock prices every 5 seconds from Yahoo Finance.

✅ Automated Alerts: Sends email notifications via Gmail SMTP when prices fall below user-defined thresholds.

✅ Data Logging: Appends each fetch (date, time, and stock prices) into an Excel file (StockTracker.xlsx) for persistent storage (~1000+ records/hour).

✅ Predictive Modeling: Uses Linear Regression (scikit-learn) to forecast the next 10 timestamps for each stock.

✅ Live Visualization: Updates charts in real-time with both actual and predicted trends.

✅ Scalable Design: Can be extended to track additional tickers or use advanced ML models (ARIMA, LSTM, etc.).

 Tech Stack

Python 3.9+

Libraries:

yfinance → Fetch stock data

pandas, openpyxl → Excel storage and manipulation

matplotlib → Data visualization

scikit-learn → Linear Regression model

smtplib → Email alerts

time, datetime, os → Scheduling and file handling

IPython.display → Real-time plot refresh in Jupyter

📂 Project Structure
📦 stock-tracker
 ┣ 📜 stock_tracker.py        # Main script with data fetching, storage, prediction, plotting
 ┣ 📜 StockTracker.xlsx       # Auto-generated Excel database (time-series stock prices)
 ┣ 📜 README.md               # Documentation
 ┗ 📜 requirements.txt        # Dependencies

⚡ Setup & Installation

Clone repo

git clone https://github.com/yourusername/stock-tracker.git
cd stock-tracker


Install dependencies

pip install -r requirements.txt


Set environment variables (for email alerts)

Open the script and update:

EMAIL_ADDRESS = "your_email@gmail.com"
EMAIL_PASSWORD = "your_app_password"
TO_EMAIL = "receiver_email@gmail.com"


Run the script

python stock_tracker.py

📊 Sample Output

Console Log:

AAPL: $212.45
TSLA: $189.10
MSFT: $402.32
Email sent for TSLA!
Predictions for next 10 timestamps:
AAPL: [213.2, 213.3, 213.5, ...]
TSLA: [189.2, 189.3, 189.4, ...]
MSFT: [402.5, 402.7, 402.8, ...]


Excel (StockTracker.xlsx)

Date	Time	AAPL	TSLA	MSFT	AAPL_Predicted	TSLA_Predicted	MSFT_Predicted
2025-08-16	10:00:05	212.45	189.10	402.32	212.40	189.08	402.30

Live Chart:
 Line graph showing actual prices with markers + predicted regression trends

 Alerts

Trigger Condition: If stock price ≤ target threshold.

Example:

AAPL ≤ $210

TSLA ≤ $190

MSFT ≤ $400

Sends an automated Gmail alert with subject + price snapshot.

 Future Improvements

Replace Linear Regression with ARIMA/LSTM models for better accuracy.

Add candlestick charting with mplfinance.

Extend to more tickers with dynamic configuration.

Deploy as a Flask/Django dashboard for real-time web-based monitoring.

 Quantifiable Impact

Tracks 3 major stocks at 5-second intervals → ~1000+ data points/hour.

Forecasts next 10 price points per stock in real-time.

Automated alert system ensures zero manual monitoring.

 License

MIT License © 2025 Sayandip Sharangi
