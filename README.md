# Bonds-Pricing-Project
This project is an educational Streamlit dashboard introducing bond pricing, yield to maturity, duration, and basic interest rate risk through
interactive visualisations.

## Features
- Cashflow and discounted cashflow
- Macaulay Duration visualisation relative to discounted cashflow
- Curve showing the relationship between a bond's price and Yield-to-maturity
- DV01 and simple DV01-based hedging intuition
- Interactive interest rate and bond parameters

In order to run this, the following python libraries must be installed:
- numpy
- polars
- streamlit
- scipy
- altair
- yfinance

To run the web app, open a terminal in the project directory (or navigate to it),
then run:

```bash
streamlit run "Bonds Dashboard.py"
