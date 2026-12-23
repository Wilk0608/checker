# Setup scan: final bars of 2026-12-22
Run 2026-12-23 10:00 ET | scanned 2,508 | passed price $5-275 and 20-day avg vol 1M+: 1,508 | setups 1 (calls 1, puts 0) | contract passes the option rules: 0 | SPY 3M -5.4%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-21): SPY 731.48 is below its 50-day average (741.06) and below its 200-day (736.18); QQQ 677.99 is above its 50-day average (676.67) and below its 200-day (687.53); VIX 17.0 (24.61 five sessions earlier). Fed signals: 0 of 3 easing (3-month T-bill 4.3% vs 4.01% three months ago (rising: tightening); 10-year 5.01% vs its 50-day average 5.0% (above: tightening); dollar index 106.16 vs its 50-day average 103.46 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

**WARNING: 2,505 of 2,508 names have no final bar for 2026-12-22 (data-feed lag). They are left out of the ranking, so this report is incomplete. Use the next run's file.**

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (0 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-23 10:08 ET to 12-23 10:08 ET; 1 of 1 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-23: 2027-04-16 expiration (first monthly 90+ days out), time stop 2027-03-25; if that doesn't fit the cap, 2027-03-19 with time stop 2027-02-26. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 0 with a passing contract
- Score in brackets: none

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 0
- Calls (Score/Max): none
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 1 of 1 setups
- no listed monthly (1): ADEA C (OI 157, spread 59%)

## Puts within 5% of the 52-week low (shadow log only): 0
- none

## Shadow test (automatic; never orders)
- 122 open, 79 closed (average -18.4% a trade, 23 wins). Last updated 2026-12-23. Full tables: results/shadow.md
- This run: 1 closed (HPE -62%), 0 opened, 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (19 of 20 closed trades scoring 7+, average -43.1%)
- Puts scoring 7+ vs the random benchmark: not yet (34 closed, average +0.7% vs benchmark -7%, gap +7.7% against 2 standard errors 42.2%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 141)
- GTN 7.61: above 20d high 7.50 but vol 1.43x
- SRAD 13.58: above 20d high 13.10 but vol 1.42x
- GM 91.43: above 20d high 85.62 but vol 1.42x
- RCI 37.37: above 20d high 37.27 but vol 1.40x
- RIVN 13.86: above 20d high 12.57 but vol 1.38x
- HAYW 14.92: below 20d low 14.99 but vol 1.38x
- SHOP 173.65: above 20d high 168.52 but vol 1.37x
- FIVE 182.93: below 20d low 186.02 but vol 1.36x
- ADSK 215.97: below 20d low 216.81 but vol 1.36x
- SHC 17.09: above 20d high 16.95 but vol 1.33x
- XPEV 10.08: above 20d high 9.35 but vol 1.30x
- QMCO 20.37: above 20d high 19.10 but vol 1.29x
- MKC 45.56: below 20d low 46.91 but vol 1.29x
- LMND 44.8: above 20d high 43.38 but vol 1.27x
- CPRT 33.43: above 20d high 33.20 but vol 1.27x
- CORT 83.99: above 20d high 80.45 but vol 1.26x
- MTCH 43.97: above 20d high 43.48 but vol 1.23x
- FRSH 10.65: below 20d low 10.73 but vol 1.19x
- DPC 37.43: above 20d high 37.09 but vol 1.17x
- VSNT 39.33: above 20d high 37.72 but vol 1.16x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-22 (left out of the ranking): 2505 (A, AA, AACI, AADX, AAL, AAMI, AAOI, AAON, AAP, AAUC, ABBV, ABCL, ABM, ABNB, ABSI, ABT, ABTC, ABVX, ABX, ACAD, ...)
- Too little history: 32 (ACCV (only 54 bars), ACHV (only 16 bars), ADRX (only 61 bars), AES (only 1 bars), AIOK (only 51 bars), BIPC (only 1 bars), BKH (only 7 bars), CTY (only 46 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 66 bars), HYAC (only 30 bars), HZO (only 1 bars), IAM (only 47 bars), IPXG (only 1 bars), IRDM (only 1 bars), ITGR (only 1 bars), KVUE (only 1 bars), LXFR (only 1 bars), LYCA (only 41 bars))
- Option chains: 1 read from Public's API (market data only); Cboe rate-limit retries 0; option step took 2s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 108 names needed a date, 1 looked up today (the rest reused from the last 2 days), 0 failed, 108 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 0 names checked
