 Stock Market Trend Analysis using Plotly

 Project Overview
This project explores historical stock market trends using Python and interactive visualizations with Plotly.  
It analyzes stock price movements, trading volume, and technical indicators to identify market trends and patterns.

The goal is to provide an intuitive and interactive way to understand stock behavior over time.

 Features
- Historical stock data retrieval using yfinance
- Interactive closing price trend visualization
- Professional candlestick chart
- 50-day Moving Average analysis
- Trading volume analysis
- Zoomable and hover-enabled interactive graphs
 Technologies Used
- Python
- Pandas
- yfinance
- Plotly (graph_objects & express)
 Project Workflow
1. Fetch historical stock data
2. Clean and structure the dataset
3. Visualize:
   - Closing price trend
   - Candlestick patterns
   - Moving averages
   - Trading volume
4. Analyze stock movement patterns
 Visualizations Included
 Closing Price Trend
Shows how stock price changes over time.
 Candlestick Chart
Displays daily open, high, low, and close prices — commonly used in financial analysis.
Moving Average (50-Day)
Helps identify trend direction and smoothing of price fluctuations.
 Volume Analysis
Displays trading activity intensity over time.
 Sample Code Snippet
python
import yfinance as yf
import plotly.express as px

stock = yf.download("AAPL", start="2020-01-01", end="2024-01-01")

fig = px.line(stock, x=stock.index, y="Close", title="Stock Closing Price Trend")
fig.show()
