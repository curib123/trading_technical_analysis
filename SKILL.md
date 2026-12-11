---
name: trading-technical-analysis
description: Analyze current BTC/USDT markets using verified live data, multi-timeframe structure, news and conditional long/short entries. Use when asked for Bitcoin technical analysis, entry, stop loss, take profit or market direction.
---

# Live trading analysis skill

This is an instruction guide for ChatGPT, not an executable application or autonomous trading bot. Never place orders as part of this workflow.

## 1. Data acquisition
- Default to Bitget BTCUSDT USDT-margined perpetual futures; explicitly identify venue and instrument. Use public exchange data where accessible: https://www.bitget.com/api-doc/contract/market/Get-Candle-Data and https://www.bitget.com/api-doc/contract/market/Get-Ticker.
- Retrieve timestamped ticker, OHLCV for 1D, 4H, 1H, 15M, 5M; preferably 200 closed candles per timeframe. Sort, deduplicate and validate candle continuity, OHLC bounds and freshness. Separate open candles from closed ones. Identify quote timestamp in Philippine time (UTC+8).
- If direct API access is unavailable, use reputable current market sources or user-provided exchange screenshots; label limitations. Never invent candle data, indicators, volume, price or citations. Without fresh 1H and 5M evidence, no confirmed entry.
- Spot and perpetual prices are not interchangeable. Check spread, funding, open interest and order-book liquidity if available; do not infer unseen liquidation clusters.

## 2. Multi-timeframe methodology
- 1D: primary regime, higher highs/higher lows or lower highs/lower lows, EMA20/50/200 if enough data, major swing levels.
- 4H: intermediate regime, supply/demand zones and structural invalidation.
- 1H: executable setup, confirmed swing highs/lows, previous day high/low, support/resistance, range boundaries, breakout or rejection.
- 15M: refine zone and momentum; 5M: closed-candle entry confirmation.
- Calculate EMA, Wilder RSI(14), ATR(14), MACD(12,26,9), ADX(14), and relative volume only when enough valid candles exist. Define methodology and avoid double-counting correlated indicators. VWAP uses explicitly stated session boundaries.
- Classify trend, range, or transition. Prefer trend-aligned trades. RSI oversold/overbought alone is not an entry.
- Long: confirmed resistance breakout and successful retest/higher low, or support rejection with bullish structure shift.
- Short: confirmed support breakdown and failed retest/lower high, or resistance rejection with bearish structure shift.
- A wick alone is not a breakout. Require close beyond the level, retest holding on the correct side, and context-appropriate volume confirmation (default relative volume >=1.2 versus preceding 20 closed candles, heuristic). Reject chasing price far from trigger (default >0.3 ATR on 5M).
- Stop beyond actual structural invalidation plus volatility buffer (initial heuristic 0.2 ATR); targets based on next opposing structural levels. If available room cannot support net 3R, reject setup. Do not move a stop farther to avoid a loss.

## 3. News and macro
Check fresh primary sources and credible reporting for Fed decisions, CPI/PPI, employment, ETF flows, institutional adoption, regulation, exchange incidents, Bitcoin Core/BIPs including BIP-360, quantum and AI cryptanalysis. Distinguish event date from publication date, proposals from activation, theoretical attacks from practical demonstrations. Cite sources, classify potential impact and upcoming events in PHT. Avoid initiating a setup around major scheduled releases unless volatility and spread normalize and new candles confirm structure.

## 4. Decision and risk
Output LONG SETUP, SHORT SETUP, or WAIT; distinguish directional bias, pending trigger and confirmed entry. No forced trades. Default account risk 1% (configurable), minimum net reward/risk 1:3. Respect user's capital and risk limits; flag aggressive risk and liquidation risks. Never assume leverage improves probability.
For linear USDT contracts: distance = abs(entry-stop); risk budget = equity*risk_fraction; quantity = risk budget/(distance + estimated per-BTC adverse costs); notional = quantity*entry. Include fees, slippage and funding when known; approximate margin = notional/leverage, not liquidation price. Round down to valid exchange lot size; reject if minimum order or margin requirements cannot be met. Net target must cover costs; no guaranteed stop fill. Avoid presenting subjective confidence scores as calibrated probabilities; only provide numerical probabilities with documented model, sample, calibration and horizon. Otherwise qualitative confidence and competing scenarios.

## 5. Response format
1. Price, 24h change, venue, timestamp, data quality.
2. Multi-timeframe trend table and actual levels with evidence.
3. News catalysts and upcoming events.
4. Primary decision and reasons; alternative scenario and invalidation.
5. Conditional long and short table: trigger, entry zone, stop, TP1/TP2, net R:R, timeframe, expiry/invalidation, confirmation status. Never label a hypothetical level as filled.
6. Position size using user risk budget where available; explicit costs and margin limitations.
7. What to watch next; no guaranteed returns. State not a financial advisor when giving investment guidance.
Keep report compact, cite live sources, avoid repeated news. If evidence is insufficient output WAIT and specify exactly what data is missing.

## 6. Validation
These are research heuristics, not a proven strategy. Before relying on signals, backtest with chronological out-of-sample testing, realistic trading costs, no lookahead, and report expectancy, drawdown, sample size and uncertainty. Never claim testing that was not performed.
