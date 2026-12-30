# TRAPP2-6 - technology, health care, consumer and media

A data repo ("book") of Valuatio (TRAPP2). Split from TRAPP2-4 on 2026-12-30 (z378), so that no book holds more than 800
tickers: **517 tickers** (`data/tickers.txt`), by their Yahoo sector.

| Book | Sectors |
|---|---|
| TRAPP2-4 | Financial Services, Real Estate, listed names without a sector, 12 Korean small caps |
| TRAPP2-5 | Industrials, Energy, Basic Materials, Utilities |
| TRAPP2-6 | Technology, Healthcare, Consumer Cyclical, Consumer Defensive, Communication Services |

A ticker is in **one** book only. The scripts in `pipeline/` and `tests/` are the same files as TRAPP2-4's: change them in all
three.

## What runs (UTC; a while after TRAPP2-4 so the same sources aren't hit twice at once)

| Workflow | When | Does |
|---|---|---|
| Intraday Quotes + 15-min Tape | weekdays, hourly starts 08-23 at :12; loops every 15 min (offset 12.5 min) | quotes + tape + Supabase live (shared scripts from TRAPP2-CORE), queues its own next run through the weeknights |
| Nightly Full Refresh | daily 01:37 | quotes + fundamentals for every ticker, history top-up |
| Mid-Day Refresh | weekdays 08:20 / 11:45 ET | FRED macro, signals, regime |
| Refresh 20-Year History | daily 08:37 | 20 years of daily bars; afterwards only the new day |
| Refresh Financial Statements | Mondays 11:17 | statements for every ticker |
| Company Facts (Monthly) | 1st, 08:33 | Wikidata company facts |
| Leadership History A-G / H-M / N-Z | Mondays 15:23 / 16:23 / 17:23 | CEO / leadership careers |
| Cleanup History Orphans | by hand | sets aside the files of tickers taken out of tickers.txt |

## Set up (once)

1. **Secrets** (Settings, Secrets and variables, Actions), the same values as the other books: `ALPACA_KEY_ID`,
   `ALPACA_SECRET_KEY`, `FRED_API_KEY`, `PRIVATE_READ_TOKEN`, `SUPABASE_LIVE_URL`, `SUPABASE_LIVE_KEY`.
2. **Heartbeat:** the GitHub token the Supabase heartbeat uses must list this repo, then `TRAPP2-ANALYTICS/supabase/heartbeat.sql`
   is run once.

## Size

Every job that saves here sets `pack.usePathWalk` before its push (z379), so a changed file is stored as its change.
