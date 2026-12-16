# mytrader-data

Public data files read by the mytrader QuantConnect backtest. QuantConnect's free plan can
only load custom data from a public web address, so this repository holds just that data.
The strategy code stays in a separate private repository.

| File | What | Built by |
|---|---|---|
| `signal_insider_qc.csv` | Monthly insider-buying score (signal S3) per US ticker, from SEC Form 4 filings | `scripts/build_insider_score.py` in the main repo |
| `signal_insider_qc_d2.csv`, `signal_insider_qc_d5.csv` | Same as the S3 file with every filing delayed 2 or 5 more trading days (stress test only) | `scripts/build_insider_score.py --delay 2` / `--delay 5` |
| `insider_events_qc.csv` | Insider-buying events 2016-2021 (`usable_from,ticker,kind`; kind o = opportunistic, u = unknown history) for the decay study | `scripts/build_insider_events.py` |
| `signal_short_qc.csv` | Monthly days to cover (signal S4) per listed US ticker, 2018-2021 (`usable_from,ticker,days_to_cover`), from FINRA short interest | `scripts/build_short_interest.py` |
| `signal_best_ideas_qc.csv` | Monthly 13F "best ideas" score (signal S5), 2016-2021 (`usable_from,cusip,score`, CUSIP cut to 8 characters), from SEC Form 13F Data Sets | `scripts/build_best_ideas.py` |
| `signal_best_ideas_qc_hl68.csv`, `signal_best_ideas_qc_hl113.csv` | The same S5 score with a 68- or 113-day half-life instead of 90 (M5.2 parameter wobble, ±25%) | `scripts/build_best_ideas_half_life.py` |
| `signal_short_qc_d2.csv`, `signal_best_ideas_qc_d2.csv` | S4 / S5, 2016-2021, every filing usable 2 trading days later (+2 day delay test, M5.2 / M5.4 rule 3) | `scripts/build_m5_files.py` |
| `signal_short_qc_holdout_1.csv`, `_2.csv`, `signal_best_ideas_qc_holdout.csv` | S4 / S5 scores usable 2021-12-01 to 2026-11-30, for the one-time held-out test (M5.3). S4 comes in two parts so each fits QC's 10-second download | `scripts/build_m5_files.py` |

Columns of `signal_insider_qc.csv`: `usable_from` (first trading day the score may be used),
`ticker`, `score` (opportunistic insider buyers), `score_with_unknown` (also buyers without three
years of trading history). Source data: SEC Insider Transactions Data Sets (public).

Not investment advice.
