# Shadow ledger (automatic): updated 2026-12-04

One contract each. Open shadows are valued at their last regular-hours quote, at the plan's exit price (mid minus a quarter of the spread minus the $1 fee).

| | Trades | Cost | P/L |
|---|---|---|---|
| Closed | 48 | $41,642 | -2,690 (-6.5%) |
| Open | 83 | $68,694 | +3 (+0.0%) |
| Total | 131 | $110,336 | -2,687 |

Closed trades: 16 wins in 48, average -9.2% per trade (95% interval -43.0% to +24.5%).

## Does the score predict results?

| Direction | Tier | Closed | Wins | Average | 95% interval | Random benchmark | Verdict |
|---|---|---|---|---|---|---|---|
| Calls | 10-12 | 1 | 100% | +28.8% | n/a | +3% | inconclusive (under 200 closed) |
| Calls | 7-9 | 7 | 0% | -47.1% | -66.9% to -27.2% | +3% | inconclusive (under 200 closed) |
| Calls | under 7 | 11 | 0% | -36.7% | -64.4% to -9.0% | +3% | inconclusive (under 200 closed) |
| Puts | 10-12 | 0 | n/a | n/a | n/a | -7% | inconclusive (under 200 closed) |
| Puts | 7-9 | 29 | 52% | +9.0% | -40.8% to +58.8% | -7% | inconclusive (under 200 closed) |
| Puts | under 7 | 0 | n/a | n/a | n/a | -7% | inconclusive (under 200 closed) |

Evidence gates (20+ closed trades scoring 7+ that beat the random benchmark by more than 2 standard errors):
- Calls: not yet (8 of 20 closed trades scoring 7+, average -37.6%)
- Puts: not yet (24 closed, average +5.1% vs benchmark -7%, gap +12.1% against 2 standard errors 57.0%)
- Puts near a 52-week low: not yet (5 of 20 closed trades scoring 7+, average +27.6%)

## Calls by the trading bar (the plan trades calls at 9+; 7 and 8 are logged to test that bar)

| Score | Closed | Wins | Average | 95% interval |
|---|---|---|---|---|
| 9+ | 1 | 1 | +28.8% | n/a |
| 7-8 | 7 | 0 | -47.1% | -66.9% to -27.2% |
| under 7 | 11 | 0 | -36.7% | -64.4% to -9.0% |

## By setup

| Direction | Setup | Tier | Closed | Wins | Average |
|---|---|---|---|---|---|
| C | Breakout | 10-12 | 1 | 1 | +28.8% |
| C | Breakout | 7-9 | 4 | 0 | -55.5% |
| C | Breakout | under 7 | 10 | 0 | -37.6% |
| C | Pre-event | 7-9 | 2 | 0 | -30.2% |
| C | Pullback | 7-9 | 1 | 0 | -47.0% |
| C | Pullback | under 7 | 1 | 0 | -27.5% |
| P | Breakdown | 7-9 | 18 | 9 | +11.2% |
| P | Breakdown near low | 7-9 | 4 | 3 | +28.4% |
| P | Failed rally | 7-9 | 6 | 2 | -13.2% |
| P | Failed rally near low | 7-9 | 1 | 1 | +24.7% |

## This run: 0 closed, 3 opened, 1 reached +50%, 0 without a quote
- Opened A96 DKNG 20P 2027-03-19 at 3.40: score 8, Failed rally
- Opened A97 IBM 270C 2027-02-19 at 23.52: score 7, Breakout
- Opened A98 ABNB 180C 2027-03-19 at 16.15: score 6, Pullback

## Open: 83

| Id | Entered | Contract | Score | Setup | Entry | Last mid | P/L | Stop now | Stock exit level | Time stop | Earnings exit |
|---|---|---|---|---|---|---|---|---|---|---|---|
| S29 | 2026-11-05 | ORCL 125P 2027-01-15 | 9 | Breakdown | 19.01 | 27.75 | +45% | 7.60 | 130.84 | 2026-12-24 | 2026-12-14 |
| S30 | 2026-11-05 | TBBB 65C 2027-02-19 | 6 | Breakout | 5.63 | 6.15 | +6% | 2.25 | 60.70 | 2027-01-29 | none |
| S31 | 2026-11-06 | KD 15C 2027-01-15 | 8 | Breakout | 2.37 | 3.15 | +25% | 0.95 | 14.38 | 2026-12-24 | none |
| S35 | 2026-11-09 | IREN 30P 2027-01-15 | 8 | Breakdown | 9.69 | 15.75 | +62% | 12.63 (trailing) | 27.56 | 2026-12-24 | held through |
| A1 | 2026-11-10 | AXTI 45P 2027-02-19 | 9 | Breakdown | 12.71 | 12.45 | -5% | 5.08 | 58.47 | 2027-01-29 | none |
| A2 | 2026-11-10 | NFLX 70P 2027-03-19 | 9 | Failed rally near low | 9.70 | 11.55 | +17% | 3.88 | 66.70 | 2027-02-26 | 2027-01-19 |
| A3 | 2026-11-10 | ON 75P 2027-02-19 | 9 | Breakdown | 12.51 | 11.70 | -9% | 5.00 | 78.67 | 2027-01-29 | none |
| A4 | 2026-11-10 | CRCL 70P 2027-01-15 | 8 | Breakdown | 11.40 | 25.25 | +115% | 17.67 (trailing) | 80.23 | 2026-12-24 | held through |
| A9 | 2026-11-10 | U 45C 2027-02-19 | 6 | Breakout | 8.34 | 7.97 | -13% | 3.33 | 40.81 | 2027-01-29 | none |
| A11 | 2026-11-11 | ASTS 45P 2027-02-19 | 9 | Breakdown | 12.66 | 18.32 | +44% | 15.99 (trailing) | 45.01 | 2027-01-29 | held through |
| A12 | 2026-11-11 | HIMS 25P 2027-02-19 | 9 | Breakdown | 6.43 | 9.90 | +52% | 7.70 (trailing) | 27.05 | 2027-01-29 | held through |
| A21 | 2026-11-12 | NOK 10P 2027-03-19 | 8 | Failed rally | 2.20 | 2.40 | +8% | 0.88 | 9.31 | 2027-02-26 | 2027-01-27 |
| A23 | 2026-11-12 | HAL 35P 2027-03-19 | 7 | Failed rally | 3.82 | 4.25 | +8% | 1.53 | 36.17 | 2027-02-26 | 2027-01-19 |
| A24 | 2026-11-12 | KWEB 25P 2027-02-19 | 6 | Failed rally | 2.69 | 3.83 | +37% | 3.24 (trailing) | 24.57 | 2027-01-29 | none |
| A25 | 2026-11-12 | IBIT 45P 2027-02-19 | 6 | Breakdown | 6.06 | 16.05 | +161% | 11.23 (trailing) | 44.04 | 2027-01-29 | none |
| A26 | 2026-11-12 | WEN 8C 2027-02-19 | 5 | Breakout | 0.75 | 1.82 | +131% | 1.28 (trailing) | 7.47 | 2027-01-29 | held through |
| A28 | 2026-11-13 | MCHP 67.5P 2027-03-19 | 9 | Breakdown | 12.66 | 9.50 | -27% | 5.06 | 72.53 | 2027-02-26 | 2027-02-04 |
| A29 | 2026-11-13 | MP 45P 2027-03-19 | 9 | Failed rally | 9.44 | 7.47 | -22% | 3.77 | 43.67 | 2027-02-26 | 2027-02-25 |
| A30 | 2026-11-13 | SMCI 30P 2027-02-19 | 9 | Breakdown | 6.83 | 7.50 | +8% | 2.73 | 32.95 | 2027-01-29 | none |
| A31 | 2026-11-13 | NLY 17P 2027-04-16 | 8 | Breakdown near low | 1.52 | 1.28 | -23% | 0.61 | 18.77 | 2027-03-25 | 2027-01-27 |
| A32 | 2026-11-13 | SBET 7P 2027-04-16 | 8 | Breakdown | 2.03 | 2.72 | +29% | 0.81 | 7.00 | 2027-03-25 | 2027-03-05 |
| A33 | 2026-11-13 | ALB 100P 2027-01-15 | 7 | Failed rally | 11.45 | 16.48 | +39% | 16.17 (trailing) | 100.78 | 2026-12-24 | held through |
| A34 | 2026-11-13 | TTWO 240C 2027-03-19 | 4 | Breakout | 22.98 | 19.15 | -18% | 9.19 | 201.42 | 2027-02-26 | 2027-02-09 |
| A35 | 2026-11-16 | CRSP 50P 2027-04-16 | 8 | Breakdown near low | 11.56 | 8.50 | -33% | 4.62 | 49.45 | 2027-03-25 | 2027-02-11 |
| A36 | 2026-11-16 | UPST 22.5P 2027-02-19 | 8 | Breakdown near low | 4.87 | 5.92 | +19% | 1.95 | 23.13 | 2027-01-29 | none |
| A37 | 2026-11-16 | ZETA 35C 2027-03-19 | 7 | Breakout | 5.57 | 5.85 | -2% | 2.23 | 29.47 | 2027-02-26 | 2027-02-23 |
| A40 | 2026-11-18 | NKE 40P 2027-03-19 | 7 | Breakdown | 5.95 | 5.25 | -14% | 2.38 | 40.46 | 2027-02-26 | 2026-12-17 |
| A41 | 2026-11-18 | JETS 29C 2027-03-19 | 5 | Pullback | 2.21 | 1.99 | -16% | 0.89 | 26.84 | 2027-02-26 | none |
| A42 | 2026-11-19 | GDX 82P 2027-03-19 | 8 | Breakdown | 11.76 | 7.50 | -37% | 4.70 | 85.28 | 2027-02-26 | none |
| A43 | 2026-11-19 | AG 15P 2027-03-19 | 8 | Breakdown | 3.85 | 3.17 | -20% | 1.54 | 14.42 | 2027-02-26 | 2027-02-17 |
| A44 | 2026-11-19 | SNAP 7P 2027-04-16 | 7 | Failed rally | 1.87 | 1.77 | -8% | 0.75 | 6.19 | 2027-03-25 | 2027-02-03 |
| A46 | 2026-11-23 | B 37P 2027-03-19 | 9 | Breakdown near low | 5.75 | 3.12 | -47% | 2.30 | 38.48 | 2027-02-26 | 2027-02-03 |
| A47 | 2026-11-23 | UBER 72.5P 2027-03-19 | 9 | Breakdown near low | 9.95 | 8.95 | -11% | 3.98 | 71.17 | 2027-02-26 | 2027-02-02 |
| A48 | 2026-11-23 | USAR 11P 2027-03-19 | 9 | Breakdown near low | 4.86 | 4.12 | -18% | 1.94 | 8.76 | 2027-02-26 | none |
| A49 | 2026-11-23 | APLD 20P 2027-04-16 | 8 | Breakdown near low | 7.80 | 6.92 | -13% | 3.12 | 17.91 | 2027-03-25 | 2027-01-06 |
| A50 | 2026-11-23 | ASST 25P 2027-03-19 | 8 | Breakdown | 9.57 | 14.28 | +47% | 3.83 | 23.19 | 2027-02-26 | none |
| A51 | 2026-11-23 | HSBC 90P 2027-03-19 | 8 | Breakdown | 10.54 | 10.00 | -8% | 4.21 | 89.47 | 2027-02-26 | 2027-02-22 |
| A52 | 2026-11-23 | PEP 135C 2027-03-19 | 6 | Pullback | 10.27 | 10.53 | +2% | 4.11 | 132.29 | 2027-02-26 | 2027-02-01 |
| A53 | 2026-11-23 | XLE 63P 2027-03-19 | 6 | Breakdown | 4.87 | 3.15 | -38% | 1.95 | 64.96 | 2027-02-26 | none |
| A54 | 2026-11-23 | GME 25C 2027-03-19 | 5 | Breakout | 4.10 | 3.04 | -28% | 1.64 | 24.33 | 2027-02-26 | 2026-12-07 |
| A55 | 2026-11-23 | BP 47P 2027-03-19 | 5 | Breakdown | 5.63 | 4.30 | -25% | 2.25 | 45.82 | 2027-02-26 | 2027-02-08 |
| A56 | 2026-11-24 | DIS 115C 2027-03-19 | 8 | Breakout | 11.80 | 18.98 | +58% | 13.28 (trailing) | 115.39 | 2027-02-26 | 2027-01-29 |
| A57 | 2026-11-24 | BABA 90P 2027-03-19 | 8 | Breakdown | 11.85 | 9.75 | -20% | 4.74 | 95.21 | 2027-02-26 | 2027-02-16 |
| A58 | 2026-11-24 | BMNR 18P 2027-03-19 | 8 | Breakdown | 5.61 | 6.20 | +9% | 2.24 | 18.23 | 2027-02-26 | 2027-01-12 |
| A59 | 2026-11-24 | NXE 8P 2027-03-19 | 8 | Breakdown | 1.74 | 1.12 | -39% | 0.69 | 7.96 | 2027-02-26 | none |
| A60 | 2026-11-24 | EEM 62P 2027-03-19 | 7 | Breakdown | 7.57 | 5.30 | -32% | 3.03 | 61.56 | 2027-02-26 | none |
| A61 | 2026-11-24 | XYZ 80P 2027-03-19 | 7 | Breakdown | 10.72 | 8.22 | -26% | 4.29 | 85.25 | 2027-02-26 | none |
| A62 | 2026-11-24 | PDD 85C 2027-03-19 | 6 | Breakout | 7.54 | 6.62 | -15% | 3.01 | 77.39 | 2027-02-26 | none |
| A63 | 2026-11-24 | TGT 175C 2027-03-19 | 6 | Breakout | 14.35 | 16.23 | +11% | 5.74 | 159.53 | 2027-02-26 | none |
| A64 | 2026-11-24 | KRE 73P 2027-03-19 | 5 | Breakdown | 5.61 | 7.05 | +23% | 2.24 | 73.09 | 2027-02-26 | none |
| A65 | 2026-11-25 | HPE 45P 2027-03-19 | 9 | Breakdown | 9.66 | 5.72 | -41% | 3.86 | 50.25 | 2027-02-26 | none |
| A66 | 2026-11-25 | NU 13P 2027-03-19 | 9 | Failed rally | 1.86 | 1.66 | -14% | 0.75 | 13.22 | 2027-02-26 | 2027-02-24 |
| A67 | 2026-11-25 | STM 45P 2027-04-16 | 8 | Breakdown | 9.94 | 6.55 | -34% | 3.97 | 46.73 | 2027-03-25 | 2027-01-27 |
| A68 | 2026-11-25 | F 13P 2027-03-19 | 7 | Failed rally | 1.62 | 1.75 | +6% | 0.65 | 12.63 | 2027-02-26 | 2027-02-10 |
| A69 | 2026-11-25 | UPS 105C 2027-03-19 | 7 | Pullback | 10.71 | 17.57 | +60% | 12.30 (trailing) | 104.89 | 2027-02-26 | 2027-01-25 |
| A70 | 2026-11-27 | BIDU 70P 2027-03-19 | 9 | Breakdown | 10.70 | 10.18 | -8% | 4.28 | 72.41 | 2027-02-26 | 2027-02-24 |
| A71 | 2026-11-27 | DKS 150C 2027-03-19 | 8 | Breakout | 23.43 | 12.80 | -49% | 9.37 | 139.75 | 2027-02-26 | none |
| A72 | 2026-11-27 | KSS 25C 2027-03-19 | 8 | Breakout | 5.42 | 4.53 | -20% | 2.17 | 23.14 | 2027-02-26 | none |
| A73 | 2026-11-27 | SLV 47P 2027-03-19 | 8 | Breakdown | 9.31 | 7.90 | -16% | 3.72 | 44.85 | 2027-02-26 | none |
| A74 | 2026-11-27 | XE 12.5P 2027-04-16 | 8 | Breakdown near low | 4.83 | 4.65 | -9% | 1.93 | 11.26 | 2027-03-25 | 2027-03-17 |
| A75 | 2026-11-27 | PHG 30C 2027-04-16 | 7 | Pullback | 2.42 | 2.38 | -4% | 0.97 | 28.61 | 2027-03-25 | 2027-02-08 |
| A76 | 2026-11-30 | XLI 172P 2027-03-19 | 8 | Failed rally | 10.29 | 6.50 | -39% | 4.11 | 174.20 | 2027-02-26 | none |
| A77 | 2026-11-30 | BCS 23P 2027-03-19 | 8 | Failed rally | 2.61 | 2.48 | -8% | 1.04 | 22.87 | 2027-02-26 | 2027-02-08 |
| A78 | 2026-11-30 | KGC 25P 2027-05-21 | 8 | Failed rally | 6.60 | 5.80 | -14% | 2.64 | 21.70 | 2027-04-30 | 2027-02-17 |
| A80 | 2026-11-30 | ETHA 45P 2027-03-19 | 7 | Breakdown | 10.10 | 11.25 | +9% | 4.04 | 43.95 | 2027-02-26 | none |
| A81 | 2026-11-30 | SLB 57.5P 2027-03-19 | 7 | Failed rally | 9.07 | 9.47 | +2% | 3.63 | 53.42 | 2027-02-26 | 2027-01-21 |
| A82 | 2026-11-30 | XLY 120C 2027-03-19 | 6 | Pullback | 7.21 | 6.70 | -11% | 2.88 | 112.46 | 2027-02-26 | none |
| A83 | 2026-11-30 | SBUX 105C 2027-03-19 | 6 | Pullback | 9.91 | 10.18 | -1% | 3.96 | 102.91 | 2027-02-26 | 2027-01-27 |
| A84 | 2026-11-30 | ZIM 30C 2027-03-19 | 5 | Breakout | 2.27 | 2.81 | +19% | 0.91 | 27.91 | 2027-02-26 | none |
| A85 | 2026-12-01 | COP 140C 2027-03-19 | 7 | Pullback | 9.98 | 7.92 | -22% | 3.99 | 132.19 | 2027-02-26 | 2027-02-03 |
| A86 | 2026-12-01 | PYPL 60C 2027-03-19 | 7 | Pullback | 4.20 | 3.48 | -20% | 1.68 | 54.33 | 2027-02-26 | 2027-02-01 |
| A87 | 2026-12-01 | AMZN 255C 2027-03-19 | 7 | Pullback | 23.07 | 21.62 | -7% | 9.23 | 236.04 | 2027-02-26 | 2027-02-04 |
| A88 | 2026-12-02 | CCJ 75P 2027-03-19 | 9 | Failed rally | 11.67 | 11.62 | -2% | 4.67 | 74.27 | 2027-02-26 | 2027-02-11 |
| A89 | 2026-12-02 | RIO 82.5P 2027-03-19 | 8 | Failed rally | 8.09 | 7.50 | -9% | 3.23 | 83.46 | 2027-02-26 | 2027-02-18 |
| A90 | 2026-12-02 | NEE 87.5C 2027-03-19 | 7 | Pullback | 4.02 | 4.75 | +15% | 1.61 | 83.45 | 2027-02-26 | 2027-01-26 |
| A91 | 2026-12-02 | DX 12.5P 2027-03-19 | 6 | Failed rally near low | 2.86 | 3.02 | +2% | 1.14 | 10.68 | 2027-02-26 | 2027-01-22 |
| A92 | 2026-12-02 | CBRS 130C 2027-03-19 | 3 | Breakout | 20.29 | 15.10 | -27% | 8.11 | 82.67 | 2027-02-26 | none |
| A93 | 2026-12-03 | MO 75C 2027-03-19 | 7 | Pullback | 5.02 | 6.12 | +19% | 2.01 | 73.53 | 2027-02-26 | 2027-01-27 |
| A94 | 2026-12-03 | XLK 170P 2027-03-19 | 7 | Failed rally | 12.42 | 14.75 | +17% | 4.97 | 177.69 | 2027-02-26 | none |
| A95 | 2026-12-03 | M 23P 2027-03-19 | 7 | Breakdown | 3.65 | 3.80 | +1% | 1.46 | 24.66 | 2027-02-26 | none |
| A96 | 2026-12-04 | DKNG 20P 2027-03-19 | 8 | Failed rally | 3.40 | 3.33 | -4% | 1.36 | 20.23 | 2027-02-26 | 2027-02-11 |
| A97 | 2026-12-04 | IBM 270C 2027-02-19 | 7 | Breakout | 23.52 | 23.18 | -3% | 9.41 | 251.50 | 2027-01-29 | 2027-01-27 |
| A98 | 2026-12-04 | ABNB 180C 2027-03-19 | 6 | Pullback | 16.15 | 15.88 | -3% | 6.46 | 167.71 | 2027-02-26 | 2027-02-11 |

## Last 15 closed

| Id | Contract | Score | Setup | In | Out | Return | Why |
|---|---|---|---|---|---|---|---|
| A79 | WMB 70P 2027-03-19 | 8 | Failed rally | 2026-11-30 | 2026-12-03 | -53.1% | invalidation close 72.29 vs 72.17 on 12-02 (late) |
| A22 | QUBT 7P 2027-04-16 | 8 | Breakdown | 2026-11-12 | 2026-12-03 | +2.7% | trailing stop (mid 2.000 <= 2.188) |
| S27 | FCX 70P 2027-01-15 | 7 | Breakdown | 2026-11-04 | 2026-12-03 | +59.6% | trailing stop (mid 16.075 <= 16.975) |
| S26 | RDDT 115P 2027-01-15 | 8 | Breakdown | 2026-11-04 | 2026-12-02 | +0.1% | trailing stop (mid 18.850 <= 19.898) |
| A14 | INTC 70P 2027-02-19 | 9 | Breakdown | 2026-11-11 | 2026-12-01 | +10.6% | trailing stop (mid 13.275 <= 14.525) |
| S36 | VST 145P 2027-01-15 | 8 | Breakdown | 2026-11-09 | 2026-12-01 | -2.4% | trailing stop (mid 18.325 <= 20.387) |
| S34 | HOOD 95P 2027-01-15 | 8 | Breakdown | 2026-11-09 | 2026-12-01 | +45.6% | trailing stop (mid 21.675 <= 22.505) |
| A45 | XRAY 10P 2027-04-16 | 7 | Breakdown near low | 2026-11-19 | 2026-11-30 | -38.6% | invalidation close 9.86 vs 9.79 on 11-27 (late) |
| A39 | IWM 275P 2027-02-19 | 8 | Failed rally | 2026-11-17 | 2026-11-30 | -6.5% | trailing stop (mid 11.030 <= 12.726) |
| S32 | FTNT 135P 2027-01-15 | 8 | Breakdown | 2026-11-06 | 2026-11-30 | -70.7% | invalidation close 139.48 vs 137.97 on 11-27 (late) |
| S15 | BA 175P 2026-12-18 | 7 | Breakdown near low | 2026-10-30 | 2026-11-30 | +0.1% | trailing stop (mid 8.875 <= 10.325) |
| S19 | AGNC 9P 2027-01-15 | 8 | Failed rally near low | 2026-11-02 | 2026-11-27 | +24.7% | trailing stop (mid 0.935 <= 0.976) |
| S18 | SLV 48P 2026-12-18 | 8 | Breakdown near low | 2026-11-02 | 2026-11-27 | +135.3% | trailing stop (mid 8.925 <= 8.977) |
| S5 | SLV 55P 2026-12-18 | 7 | Breakdown | 2026-10-19 | 2026-11-27 | +218.4% | time stop |
| A20 | AMZN 270C 2027-01-15 | 5 | Breakout | 2026-11-11 | 2026-11-25 | -68.5% | -60% stop |

## Dropped from the test (not in any result above)

- A6 LOW270319C00230000, opened 2026-11-10, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A13 HPE270219P00060000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A15 BABA270219P00105000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A17 KLAR270319P00015000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
