# Bitcoin Z-Score Strategy

This project is a Python desktop application that retrieves Bitcoin market data from Coinbase, generates trading recommendations based on Z-score analysis, and evaluates the historical performance and risk of the strategy through backtesting.

## The Trading Strategy

The idea behind the strategy is mean reversion (assuming that prices may tend to return towards their historical mean after significant deviations).

To find these deviations, the application calculates a Z-score:

**Z = (Current Price − Mean Price) / Standard Deviation**

The mean and standard deviation are calculated using a rolling window of 24 hourly Bitcoin closing prices.

| Z-Score     | Interpretation                                                  | Signal |
| ----------- | --------------------------------------------------------------- | ------ |
| Z < −1      | Price below its recent mean by more than one standard deviation | BUY    |
| −1 ≤ Z ≤ +1 | Price within one standard deviation of its recent mean          | HOLD   |
| Z > +1      | Price above its recent mean by more than one standard deviation | SELL   |

These thresholds are used as trading rules rather than guarantees of future price movements.

## Real-Time Market Analysis

The application retrieves the current Bitcoin/USD spot price and recent historical prices through the Coinbase REST API.
<p align="center">
  <img src="sell_analysis.png" width="48%">
  <img src="buy_analysis.png" width="48%">
</p>

Users can select BUY or SELL analysis through the graphical interface. The application then calculates the current Z-score and provides a recommendation based on the selected action and market conditions.

To make the decision-making process transparent, the application shows both the current Bitcoin price and the calculated Z-score alongside each trading recommendation. This allows users to understand the logic behind the recommendation and helps verify that the statistical calculations and trading rules are working as expected.

## Historical Backtesting

I included the backtesting module because I wanted users to see how well the strategy has actually performed before following its recommendations. For example, the application might suggest buying Bitcoin today, but the backtesting results might show that the same strategy has been losing money over the past 10 days. This gives users more insight into the strategy and helps them decide whether or not to act on its recommendations.

The model uses 264 hourly Bitcoin closing prices, with the first 24 observations used for the initial statistical window and the remaining 240 observations used for a 10-day simulation period.

The simulation starts with an initial capital of $10,000 and follows these steps:

1. Calculate the rolling mean and standard deviation of the previous 24 hourly prices.
2. Calculate the Z-score for the past 240 hours.
3. Open a position when the Z-score falls below −1 and no position is currently held.
4. Calculate the fractional quantity of Bitcoin that can be purchased using the available capital.
5. Update the portfolio value every hour based on the current Bitcoin price.
6. Close the position when the Z-score rises above +1.
7. Update the available capital based on the most recent profit and loss.

## Evaluation
<p align="center">
  <img src="backtesting_results.png" width="60%">
</p>
Rather than looking at profit alone, I wanted to understand how much risk the strategy takes to generate its returns.

The application calculates four performance metrics:

### Total Profit and Loss

The difference between the final portfolio value and the initial capital, including both realised and unrealised profits and losses.

### Sharpe Ratio

A measure of risk-adjusted performance calculated using hourly portfolio returns.

The ratio is annualised using a factor of √(365 × 24), assuming a zero risk-free rate.

### Maximum Drawdown

The largest percentage drop in portfolio value from a previous peak during the simulation.

### Executed Trades

The total number of simulated purchases and sales throughout the backtesting period.

## Application Architecture

The application was developed in Python using PySide6, with the graphical interface designed in Qt Designer.

I used separate threads for market-data retrieval and backtesting so that network requests and calculations could run in the background without freezing the interface.

Communication between the background threads and the main application is handled using Qt signals.

The main components are:

- **PriceFetcherThread:** Retrieves live and historical market data, calculates statistical parameters, and generates the current Z-score.
- **BacktestThread:** Simulates historical trading decisions, calculates portfolio values, and evaluates strategy performance.
- **Widget:** Handles user interactions, manages background threads, and displays analysis and backtesting results.

## Libraries and Tools Used

- Python
- NumPy
- Requests
- PySide6
- Qt Designer
- QThread and Qt Signals
- Coinbase REST API

## Project Structure

| File               | Description                                                                        |
| ------------------ | ---------------------------------------------------------------------------------- |
| `widget.py`        | Main application logic, statistical calculations, backtesting, and GUI interaction |
| `form.ui`          | Graphical interface layout designed using Qt Designer                              |
| `ui_form.py`       | Automatically generated Python interface code from the Qt Designer UI file         |
| `pyproject.toml`   | Project configuration                                                              |
| `README.md`        | Project documentation                                                              |

## Running the Application

Install the required Python libraries if they are not already installed:

```
pip install numpy requests PySide6
```

If `ui_form.py` is not available, generate it from the Qt Designer file:

```
pyside6-uic form.ui -o ui_form.py
```

Then run the application:

```
python widget.py
```

You'll need an internet connection to retrieve market data from Coinbase.
