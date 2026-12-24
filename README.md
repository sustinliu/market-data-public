# market-data-public

Public copy of market data pulled by GitHub Actions (weekdays about 6:30 AM, 8:00 AM, 2:10 PM
and 5:45 PM Vancouver time). Market data only. Analysis only: nothing here trades.

Read without signing in, for example:

    https://raw.githubusercontent.com/sustinliu/market-data-public/main/latest.json

| File | What |
|---|---|
| `manifest.json` | When it was published and the list of files |
| `latest.json` | Newest quotes (watchlist, 2x funds, SPY/QQQ, indexes, forex, crypto, oil, 10y, VIX). Check `pulled_at_vancouver` |
| `indicators/latest.json` | RSI14, MACD, SMAs, Bollinger, ATR14 (`atr14_pct`), ADX per symbol |
| `news/latest.json` | Recent headlines per stock with a rough sentiment score |
| `earnings/SYM.json` | Earnings dates, estimates and surprises |
| `options/SYM_EXPIRY.csv` | Newest saved chains, nearest 2 expiries (`options/DATE.txt` says which day) |
| `intraday/SYM.csv` | 1-minute bars for the newest saved day, Vancouver time (`intraday/DATE.txt` says which day) |

Sources: Yahoo Finance (yfinance), Nasdaq's public feed, SEC EDGAR. Prices can be late or wrong.
