USD/KZT Exchange Rate: Time Series Analysis

A pandas notebook that analyzes the dynamics of the USD/KZT exchange rate over time and finds when the tenge lost value fastest.

Question

When did the tenge lose value fastest?

Key result

On 21 August 2015, USD/KZT jumped 29.3% in a single day, from about 193 to 250 KZT, the largest one-day move in the series.

Data
Source: historical USD/KZT prices downloaded with the yfinance library (Yahoo Finance).
Permission: public market data, used for non-commercial study. Yahoo Finance terms apply.
Personal data: none. The dataset contains only exchange rates.
What I did
Downloaded daily USD/KZT rates with yfinance
Worked with a date index and time-based selection
Calculated daily percentage changes to find the largest moves
Applied time series methods from the course (resampling and rolling windows) to see longer trends
Plotted the series and highlighted the biggest drop
Tools

Python, pandas, yfinance, matplotlib, Jupyter Notebook

How to run
Install the library: pip install yfinance
Open the notebook in Jupyter or Google Colab and run all cells from top to bottom.
Disclaimer

This is a learning project, not financial advice.
