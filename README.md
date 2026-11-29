# algorithmic-trading-backtester
# Algorithmic Equity Trading Simulation Pipeline (SMA & Mean Reversion)

Modular Python back-testing engine evaluating rule-based **4-day Simple Moving Average (SMA)** and **5-day Mean Reversion (`±2%` threshold)** strategies across 10 publicly traded equities (trading period Oct 2025 to Oct 2026).

* **Core Architecture:** Reusable strategy functions (`simpleMovingAverageStrategy`, `meanReversionStrategy`), position state tracking (`bought` flags, entry/exit realizations, and cumulative percentage returns), and automated multi-ticker batch loops.
* **Outputs:** Aggregates price series and strategy performance metrics across all tickers into `results.json` via `json.dump`.
* **Deliverables:** `trading_simulation_backtester.ipynb` (full backtesting code), `results.json` (serialized performance metrics), and historical daily price `.txt` files.
