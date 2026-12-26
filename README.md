# market-data-public

Public copy of market data pulled by GitHub Actions (weekdays about 6:33 AM, 7:11 AM, 8:03 AM,
2:13 PM and 5:43 PM Vancouver time), plus the call grades. Analysis only: nothing here trades.

Read without signing in, for example:

    https://raw.githubusercontent.com/sustinliu/market-data-public/main/latest.json

| File | What |
|---|---|
| `manifest.json` | When it was published and the list of files |
| `latest.json` | Newest quotes (watchlist, 2x funds, SPY/QQQ/SMH, indexes, forex, crypto, oil, 10y, VIX), each checked against CNBC. Check `pulled_at_vancouver`. `market.next_session` is the next day US stocks trade |
| `indicators/latest.json` | RSI14, MACD, SMAs, EMAs, Bollinger, ATR14 (`atr14_pct`), ADX, stochastic, Williams %R, CCI, MFI, OBV, 20-day VWAP per symbol |
| `ratios/latest.json` | P/E, P/S, P/B, EV/EBITDA, margins, growth and debt per stock |
| `analysts/latest.json` | Price targets, ratings, rating changes, EPS and revenue estimates per stock |
| `segments/latest.json` | Revenue by segment, region and product, from each company's newest SEC filing |
| `economy/latest.json` | CPI, unemployment, payrolls, GDP, fed funds rate, Treasury yields |
| `calendar/latest.json` | Coming up: earnings, dividends, splits, IPOs, market holidays |
| `dividends_splits/latest.json` | Dividends and splits of the last 2 years |
| `news/latest.json` | Recent headlines per stock with a rough sentiment score |
| `earnings/SYM.json` | Earnings dates, estimates and surprises |
| `company/SYM.json` | Everything saved about one stock in one file: ratios, analysts, segments, earnings, SEC financials, insider trades and filings, fund holdings, House members' trades |
| `congress/latest.json` | Trades reported by members of the US House in the last 90 days |
| `options/SYM_EXPIRY.csv` | Newest saved chains, nearest 2 expiries (`options/DATE.txt` says which day) |
| `intraday/SYM.csv` | 1-minute bars for the newest saved day, Vancouver time (`intraday/DATE.txt` says which day; `older_files` in the manifest lists any from an earlier day) |
| `grades/summary.md` | Running score of the up/down calls (total, by day, calls waiting for the close, calls not accepted) |
| `grades/graded.csv` | One row per call: date, symbol, call, prices, RIGHT/WRONG, or why it isn't graded |

Sources: Yahoo Finance (yfinance), CNBC's and Nasdaq's public quote feeds, SEC EDGAR, BLS, BEA,
US Treasury, New York Fed, FRED, Clerk of the US House. Prices can be late or wrong.
