> ⚠️ **None of these 5 pairs passed the research bar.** They are paper-traded only to check that the live system behaves exactly as backtested — not as investment candidates. See reports/final_research_report.md.

# Final paper-trading report

_Generated 2026-12-03T21:08:14Z (UTC)._ Period 2026-11-02 to 2026-12-02; status **finished**; last processed session 2026-12-02.

> **One month of live results is far too short to confirm or refute a strategy. The live run checks that the system behaves as backtested; it is not evidence of an edge.**

## All picks side by side

| Pick | Pair · rule | Live return | Live annualised vol | Max drawdown | Trades | Exposure | Est. exit cost of open positions | P&L | P&L vs SPY |
|---|---|---|---|---|---|---|---|---|---|
| pick_1 | NTR/DE · coint_ols | +0.00% | 0.0% | 0.00% | 0 opened (+0 carried), 0 closed | 0/22 days in market, avg gross 0% | $0 | $0 | +2.23% (+$2,231) |
| pick_2 | RRC/CRK · rotation | +3.09% | 22.7% | -6.54% | 0 opened (+1 carried), 0 closed | 22/22 days in market, avg gross 93% | $115 | +$3,091 | +5.32% (+$5,321) |
| pick_3 | SLV/SILJ · leadlag | +6.54% | 17.7% | -2.59% | 2 opened (+1 carried), 2 closed | 15/22 days in market, avg gross 69% | $115 | +$6,544 | +8.77% (+$8,774) |
| pick_4 | YPF/VIST · leadlag | -3.99% | 11.9% | -5.54% | 2 opened (+0 carried), 2 closed | 18/22 days in market, avg gross 75% | $0 | -$3,991 | -1.76% (-$1,760) |
| pick_5 | ET/EPD · coint_ols | -0.20% | 7.3% | -1.60% | 2 opened (+0 carried), 1 closed | 14/22 days in market, avg gross 62% | $120 | -$198 | +2.03% (+$2,033) |
| **Combined** | 5 sub-portfolios | +1.09% | 5.3% | -1.38% | 6 opened, 5 closed |  |  | +$5,445 | +3.32% (+$16,599) |
| SPY (to 2026-12-02) | total return, adjusted close | -2.23% |  |  |  |  |  | -$11,155 on the same capital |  |

## Live versus backtest expectations

Percentile = share of rolling windows of the same length (in sessions) in the backtest's out-of-sample daily returns (`net_ret`) whose compounded return is at or below the live return. Trades: positions opened live (excluding carried-in) versus the backtest's closed round trips per month over its out-of-sample span. Monthly return = calendar-month compounded `net_ret`.

| Pick | Pair · rule | Live sessions | Live return | Percentile (full OOS) | Percentile (post-COVID) | Trades live vs expected | Backtest monthly mean ± sd (full) | Backtest monthly mean ± sd (post-COVID) |
|---|---|---|---|---|---|---|---|---|
| pick_1 | NTR/DE · coint_ols | 22 | +0.00% | 69th percentile (1690 windows) | 66th percentile (1187 windows) | 0 vs 0.3 (0.31/mo; post-COVID 0.37/mo) | +0.60% ± 3.26% | +0.88% ± 3.56% |
| pick_2 | RRC/CRK · rotation | 22 | +3.09% | 66th percentile (2509 windows) | 63rd percentile (1187 windows) | 0 vs 2.0 (1.95/mo; post-COVID 1.53/mo) | +0.19% ± 8.83% | +1.40% ± 6.05% |
| pick_3 | SLV/SILJ · leadlag | 22 | +6.54% | 98th percentile (2509 windows) | 98th percentile (1187 windows) | 2 vs 1.3 (1.20/mo; post-COVID 1.16/mo) | +0.26% ± 2.25% | +0.61% ± 2.10% |
| pick_4 | YPF/VIST · leadlag | 22 | -3.99% | 10th percentile (1249 windows) | 11th percentile (1187 windows) | 2 vs 0.9 (0.86/mo; post-COVID 0.87/mo) | +0.62% ± 5.02% | +0.59% ± 5.13% |
| pick_5 | ET/EPD · coint_ols | 22 | -0.20% | 25th percentile (2509 windows) | 22nd percentile (1187 windows) | 2 vs 0.4 (0.37/mo; post-COVID 0.37/mo) | +0.19% ± 2.49% | +0.31% ± 1.39% |

## Parity check: does the live system behave as backtested?

The backtest engine (`backtest.walkforward.run_pair_rule`) was re-run on the same provider data through each pick's last processed session. For every live session the sign of the backtest's held leg-A position (`sign(daily.wA)`) is compared with the sign of the simulator's leg-A position after that session's open.

| Pick | Pair · rule | Sessions compared | Matches | Mismatches | Margin calls | Result |
|---|---|---|---|---|---|---|
| pick_1 | NTR/DE · coint_ols | 22 | 22 | 0 | backtest 0 / sim 0 | identical |
| pick_2 | RRC/CRK · rotation | 22 | 22 | 0 | backtest 0 / sim 0 | identical |
| pick_3 | SLV/SILJ · leadlag | 22 | 22 | 0 | backtest 0 / sim 0 | identical |
| pick_4 | YPF/VIST · leadlag | 22 | 22 | 0 | backtest 0 / sim 0 | identical |
| pick_5 | ET/EPD · coint_ols | 22 | 22 | 0 | backtest 0 / sim 0 | identical |

**Total: 110 of 110 sessions match.**

No mismatches.

Note: margin-call timing can legitimately differ. The backtest has been compounding since 2016 while the simulator starts with fresh $100,000 per pick, so the same adverse move can trip the 25% maintenance test in one account and not the other; a mismatch that coincides with a margin call is therefore not a system fault. Sessions where the backtest equity was wiped out are skipped. With live (Yahoo) data there is a second, small source of differences: Yahoo revises the whole adjusted-close history whenever a dividend goes ex, so this re-run on today's data can see marginally different z-scores than the simulator saw on the day.

## Positions at the last close

| Pick | Pair · rule | State | Leg A | Leg B | Order queued |
|---|---|---|---|---|---|
| pick_1 | NTR/DE · coint_ols | flat | — | — | none |
| pick_2 | RRC/CRK · rotation | long A / short B | long 929.71 RRC ($48,196) | short 3,448.28 CRK ($44,862) | none |
| pick_3 | SLV/SILJ · leadlag | short A / long B | short 1,320.21 SLV ($53,139) | long 3,046.08 SILJ ($66,740) | go flat — exit after 5d hold |
| pick_4 | YPF/VIST · leadlag | flat | — | — | none |
| pick_5 | ET/EPD · coint_ols | long A / short B | long 2,850.11 ET ($56,204) | short 1,147.92 EPD ($43,392) | none |

## Fills

| Session | Pick | Ticker | Side | Action | Shares | Fill price | Commission $ | Reason |
|---|---|---|---|---|---|---|---|---|
| 2026-11-02 | pick_2 | RRC | buy | open | 929.7137 | 53.8338 | 4.65 | sync: position carried from backtest replay (entered 2026-09-28: flip to long A / short B (R_A-R_B=+0.032)) |
| 2026-11-02 | pick_2 | CRK | sell | open | 3,448.2759 | 14.4855 | 17.24 | sync: position carried from backtest replay (entered 2026-09-28: flip to long A / short B (R_A-R_B=+0.032)) |
| 2026-11-02 | pick_3 | SLV | sell | open | 990.0855 | 45.8571 | 4.95 | sync: position carried from backtest replay (new entry signal at the close of 2026-10-30, z=-1.26) |
| 2026-11-02 | pick_3 | SILJ | buy | open | 2,363.5720 | 23.1131 | 11.82 | sync: position carried from backtest replay (new entry signal at the close of 2026-10-30, z=-1.26) |
| 2026-11-03 | pick_4 | YPF | sell | open | 1,016.2815 | 43.2767 | 5.08 | entry long follower z_x=-1.56 k=9 |
| 2026-11-03 | pick_4 | VIST | buy | open | 836.8170 | 66.9569 | 4.18 | entry long follower z_x=-1.56 k=9 |
| 2026-11-04 | pick_5 | ET | buy | open | 2,798.4952 | 20.0200 | 13.99 | entry long spread z=-2.70 |
| 2026-11-04 | pick_5 | EPD | sell | open | 1,182.6510 | 37.1928 | 5.91 | entry long spread z=-2.70 |
| 2026-11-05 | pick_5 | ET | sell | close | 2,798.4952 | 19.6104 | 13.99 | stop exit /z/=3.55>=3.5 |
| 2026-11-05 | pick_5 | EPD | buy | close | 1,182.6510 | 37.0370 | 5.91 | stop exit /z/=3.55>=3.5 |
| 2026-11-09 | pick_3 | SLV | buy | close | 990.0855 | 47.5237 | 4.95 | exit after 5d hold |
| 2026-11-09 | pick_3 | SILJ | sell | close | 2,363.5720 | 25.6943 | 11.82 | exit after 5d hold |
| 2026-11-13 | pick_5 | ET | buy | open | 2,850.1144 | 19.4594 | 14.25 | entry long spread z=-2.06 |
| 2026-11-13 | pick_5 | EPD | sell | open | 1,147.9237 | 37.9320 | 5.74 | entry long spread z=-2.06 |
| 2026-11-16 | pick_4 | YPF | buy | close | 1,016.2815 | 37.6076 | 5.08 | exit after 9d hold |
| 2026-11-16 | pick_4 | VIST | sell | close | 836.8170 | 54.9450 | 4.18 | exit after 9d hold |
| 2026-11-17 | pick_3 | SLV | sell | open | 1,106.0994 | 42.8586 | 5.53 | entry long follower z_x=-1.81 k=5 |
| 2026-11-17 | pick_3 | SILJ | buy | open | 2,596.0381 | 21.9720 | 12.98 | entry long follower z_x=-1.81 k=5 |
| 2026-11-17 | pick_4 | YPF | sell | open | 1,163.2484 | 36.1638 | 5.82 | entry long follower z_x=-2.43 k=9 |
| 2026-11-17 | pick_4 | VIST | buy | open | 985.6222 | 54.3743 | 4.93 | entry long follower z_x=-2.43 k=9 |
| 2026-11-24 | pick_3 | SLV | buy | close | 1,106.0994 | 38.1891 | 5.53 | exit after 5d hold |
| 2026-11-24 | pick_3 | SILJ | sell | close | 2,596.0381 | 19.2308 | 12.98 | exit after 5d hold |
| 2026-11-25 | pick_3 | SLV | sell | open | 1,320.2138 | 35.2224 | 6.60 | entry long follower z_x=-2.08 k=5 |
| 2026-11-25 | pick_3 | SILJ | buy | open | 3,046.0764 | 18.3684 | 15.23 | entry long follower z_x=-2.08 k=5 |
| 2026-12-01 | pick_4 | YPF | buy | close | 1,163.2484 | 35.0650 | 5.82 | exit after 9d hold |
| 2026-12-01 | pick_4 | VIST | sell | close | 985.6222 | 53.5064 | 4.93 | exit after 9d hold |

## Data issues

15 line(s) in errors.log.
- `2026-11-04T01:36:45Z pick_1: [2026-11-03] NTR: no usable close bar for 2026-11-03; not advanced past 2026-11-02`
- `2026-11-04T01:36:45Z pick_2: [2026-11-03] RRC: no usable close bar for 2026-11-03; not advanced past 2026-11-02`
- `2026-11-04T01:36:45Z pick_3: [2026-11-03] SLV: no usable close bar for 2026-11-03; not advanced past 2026-11-02`
- `2026-11-04T01:36:45Z pick_4: [2026-11-03] YPF: no usable close bar for 2026-11-03; not advanced past 2026-11-02`
- `2026-11-04T01:36:45Z pick_5: [2026-11-03] ET: no usable close bar for 2026-11-03; not advanced past 2026-11-02`
- `2026-11-05T01:44:21Z pick_1: [2026-11-04] NTR: no usable close bar for 2026-11-04; not advanced past 2026-11-03`
- `2026-11-05T01:44:21Z pick_2: [2026-11-04] RRC: no usable close bar for 2026-11-04; not advanced past 2026-11-03`
- `2026-11-05T01:44:21Z pick_3: [2026-11-04] SLV: no usable close bar for 2026-11-04; not advanced past 2026-11-03`
- `2026-11-05T01:44:21Z pick_4: [2026-11-04] YPF: no usable close bar for 2026-11-04; not advanced past 2026-11-03`
- `2026-11-05T01:44:21Z pick_5: [2026-11-04] ET: no usable close bar for 2026-11-04; not advanced past 2026-11-03`
- `2026-11-06T01:45:07Z pick_1: [2026-11-05] NTR: no usable close bar for 2026-11-05; not advanced past 2026-11-04`
- `2026-11-06T01:45:07Z pick_2: [2026-11-05] RRC: no usable close bar for 2026-11-05; not advanced past 2026-11-04`
- `2026-11-06T01:45:07Z pick_3: [2026-11-05] SLV: no usable close bar for 2026-11-05; not advanced past 2026-11-04`
- `2026-11-06T01:45:07Z pick_4: [2026-11-05] YPF: no usable close bar for 2026-11-05; not advanced past 2026-11-04`
- `2026-11-06T01:45:07Z pick_5: [2026-11-05] ET: no usable close bar for 2026-11-05; not advanced past 2026-11-04`

## Method notes

- Fills at the next session's RAW open with slippage on the raw price; commission $0.005/share, $1 minimum per fill per leg; borrow = short notional x rate / 252 per session; marks at the RAW close; splits and cash dividends applied to the position held at the prior close.
- Share counts are fractional, exactly as in the backtest.
- The simulator starts each pick with fresh capital on the start date; the position the backtest would already hold is carried in at the start-date open (reason starting `sync:`).
