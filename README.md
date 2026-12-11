# Live BTC Technical Analysis

A read-only, paper-trading research dashboard for Bitget BTCUSDT USDT perpetual futures. No API keys, order execution, or guaranteed signals.

Run locally: `python -m http.server 8000`, then open http://localhost:8000. The browser requests public Bitget market data directly. If the exchange or browser blocks requests, the dashboard fails closed rather than fabricating data.

Strategy: daily trend → hourly structure → five-minute closed-candle breakout and retest. Default minimum reward/risk is 3:1. Signals are conditional research setups, not calibrated probabilities or investment advice. Backtest and paper trade before using real money.
