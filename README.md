# mytrader-data

Public data files read by the mytrader QuantConnect backtest. QuantConnect's free plan can
only load custom data from a public web address, so this repository holds just that data.
The strategy code stays in a separate private repository.

| File | What | Built by |
|---|---|---|
| `signal_insider_qc.csv` | Monthly insider-buying score (signal S3) per US ticker, from SEC Form 4 filings | `scripts/build_insider_score.py` in the main repo |
| `signal_insider_qc_d2.csv`, `signal_insider_qc_d5.csv` | Same as the S3 file with every filing delayed 2 or 5 more trading days (stress test only) | `scripts/build_insider_score.py --delay 2` / `--delay 5` |
| `insider_events_qc.csv` | Insider-buying events 2016-2021 (`usable_from,ticker,kind`; kind o = opportunistic, u = unknown history) for the decay study | `scripts/build_insider_events.py` |

Columns of `signal_insider_qc.csv`: `usable_from` (first trading day the score may be used),
`ticker`, `score` (opportunistic insider buyers), `score_with_unknown` (also buyers without three
years of trading history). Source data: SEC Insider Transactions Data Sets (public).

Not investment advice.
