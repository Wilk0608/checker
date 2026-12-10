# Shadow ledger (automatic): updated 2026-12-10

One contract each. Open shadows are valued at their last regular-hours quote, at the plan's exit price (mid minus a quarter of the spread minus the $1 fee).

| | Trades | Cost | P/L |
|---|---|---|---|
| Closed | 52 | $45,735 | -4,392 (-9.6%) |
| Open | 99 | $78,808 | +1,718 (+2.2%) |
| Total | 151 | $124,544 | -2,674 |

Closed trades: 17 wins in 52, average -10.2% per trade (95% interval -41.7% to +21.2%).

## Does the score predict results?

| Direction | Tier | Closed | Wins | Average | 95% interval | Random benchmark | Verdict |
|---|---|---|---|---|---|---|---|
| Calls | 10-12 | 1 | 100% | +28.8% | n/a | +3% | inconclusive (under 200 closed) |
| Calls | 7-9 | 9 | 0% | -45.0% | -68.7% to -21.2% | +3% | inconclusive (under 200 closed) |
| Calls | under 7 | 12 | 0% | -36.0% | -61.4% to -10.5% | +3% | inconclusive (under 200 closed) |
| Puts | 10-12 | 0 | n/a | n/a | n/a | -7% | inconclusive (under 200 closed) |
| Puts | 7-9 | 29 | 52% | +9.0% | -40.8% to +58.8% | -7% | inconclusive (under 200 closed) |
| Puts | under 7 | 1 | 100% | +14.7% | n/a | -7% | inconclusive (under 200 closed) |

Evidence gates (20+ closed trades scoring 7+ that beat the random benchmark by more than 2 standard errors):
- Calls: not yet (10 of 20 closed trades scoring 7+, average -37.6%)
- Puts: not yet (24 closed, average +5.1% vs benchmark -7%, gap +12.1% against 2 standard errors 57.0%)
- Puts near a 52-week low: not yet (5 of 20 closed trades scoring 7+, average +27.6%)

## Calls by the trading bar (the plan trades calls at 9+; 7 and 8 are logged to test that bar)

| Score | Closed | Wins | Average | 95% interval |
|---|---|---|---|---|
| 9+ | 1 | 1 | +28.8% | n/a |
| 7-8 | 9 | 0 | -45.0% | -68.7% to -21.2% |
| under 7 | 12 | 0 | -36.0% | -61.4% to -10.5% |

## By setup

| Direction | Setup | Tier | Closed | Wins | Average |
|---|---|---|---|---|---|
| C | Breakout | 10-12 | 1 | 1 | +28.8% |
| C | Breakout | 7-9 | 5 | 0 | -57.3% |
| C | Breakout | under 7 | 11 | 0 | -36.7% |
| C | Pre-event | 7-9 | 2 | 0 | -30.2% |
| C | Pullback | 7-9 | 2 | 0 | -29.0% |
| C | Pullback | under 7 | 1 | 0 | -27.5% |
| P | Breakdown | 7-9 | 18 | 9 | +11.2% |
| P | Breakdown near low | 7-9 | 4 | 3 | +28.4% |
| P | Failed rally | 7-9 | 6 | 2 | -13.2% |
| P | Failed rally | under 7 | 1 | 1 | +14.7% |
| P | Failed rally near low | 7-9 | 1 | 1 | +24.7% |

## This run: 2 closed, 7 opened, 0 reached +50%, 0 without a quote
- Closed A24 KWEB 25P 2027-02-19: +14.7% (trailing stop (mid 3.215 <= 3.237))
- Closed A69 UPS 105C 2027-03-19: -10.9% (trailing stop (mid 9.950 <= 12.302))
- Opened A112 CMCSA 26C 2027-03-19 at 2.39: score 8, Breakout
- Opened A113 CMG 37.5C 2027-03-19 at 4.61: score 8, Breakout
- Opened A114 DOCU 80C 2027-03-19 at 10.56: score 7, Breakout
- Opened A115 PBR 17P 2027-03-19 at 1.82: score 7, Failed rally
- Opened A116 RUN 11P 2027-05-21 at 4.30: score 7, Failed rally
- Opened A117 LULU 100P 2027-03-19 at 11.55: score 6, Breakdown
- Opened A118 HAFN 10C 2027-04-16 at 0.90: score 2, Breakout

## Open: 99

| Id | Entered | Contract | Score | Setup | Entry | Last mid | P/L | Stop now | Stock exit level | Time stop | Earnings exit |
|---|---|---|---|---|---|---|---|---|---|---|---|
| S29 | 2026-11-05 | ORCL 125P 2027-01-15 | 9 | Breakdown | 19.01 | 25.50 | +32% | 22.70 (trailing) | 130.84 | 2026-12-24 | 2026-12-14 |
| S30 | 2026-11-05 | TBBB 65C 2027-02-19 | 6 | Breakout | 5.63 | 5.15 | -12% | 2.25 | 60.70 | 2027-01-29 | none |
| S31 | 2026-11-06 | KD 15C 2027-01-15 | 8 | Breakout | 2.37 | 1.90 | -23% | 0.95 | 14.38 | 2026-12-24 | none |
| S35 | 2026-11-09 | IREN 30P 2027-01-15 | 8 | Breakdown | 9.69 | 15.85 | +62% | 12.63 (trailing) | 27.56 | 2026-12-24 | held through |
| A1 | 2026-11-10 | AXTI 45P 2027-02-19 | 9 | Breakdown | 12.71 | 13.50 | +3% | 5.08 | 58.47 | 2027-01-29 | none |
| A2 | 2026-11-10 | NFLX 70P 2027-03-19 | 9 | Failed rally near low | 9.70 | 10.90 | +12% | 3.88 | 66.70 | 2027-02-26 | 2027-01-19 |
| A3 | 2026-11-10 | ON 75P 2027-02-19 | 9 | Breakdown | 12.51 | 14.32 | +11% | 5.00 | 78.67 | 2027-01-29 | none |
| A4 | 2026-11-10 | CRCL 70P 2027-01-15 | 8 | Breakdown | 11.40 | 22.02 | +89% | 17.67 (trailing) | 80.23 | 2026-12-24 | held through |
| A9 | 2026-11-10 | U 45C 2027-02-19 | 6 | Breakout | 8.34 | 12.47 | +42% | 3.33 | 40.81 | 2027-01-29 | none |
| A11 | 2026-11-11 | ASTS 45P 2027-02-19 | 9 | Breakdown | 12.66 | 18.65 | +45% | 15.99 (trailing) | 45.01 | 2027-01-29 | held through |
| A12 | 2026-11-11 | HIMS 25P 2027-02-19 | 9 | Breakdown | 6.43 | 11.12 | +71% | 7.79 (trailing) | 27.05 | 2027-01-29 | held through |
| A21 | 2026-11-12 | NOK 10P 2027-03-19 | 8 | Failed rally | 2.20 | 2.38 | +7% | 0.88 | 9.31 | 2027-02-26 | 2027-01-27 |
| A23 | 2026-11-12 | HAL 35P 2027-03-19 | 7 | Failed rally | 3.82 | 4.60 | +17% | 1.53 | 36.17 | 2027-02-26 | 2027-01-19 |
| A25 | 2026-11-12 | IBIT 45P 2027-02-19 | 6 | Breakdown | 6.06 | 17.98 | +193% | 13.40 (trailing) | 44.04 | 2027-01-29 | none |
| A26 | 2026-11-12 | WEN 8C 2027-02-19 | 5 | Breakout | 0.75 | 1.50 | +86% | 1.33 (trailing) | 7.47 | 2027-01-29 | held through |
| A28 | 2026-11-13 | MCHP 67.5P 2027-03-19 | 9 | Breakdown | 12.66 | 12.10 | -6% | 5.06 | 72.53 | 2027-02-26 | 2027-02-04 |
| A29 | 2026-11-13 | MP 45P 2027-03-19 | 9 | Failed rally | 9.44 | 9.22 | -5% | 3.77 | 43.67 | 2027-02-26 | 2027-02-25 |
| A30 | 2026-11-13 | SMCI 30P 2027-02-19 | 9 | Breakdown | 6.83 | 7.75 | +11% | 2.73 | 32.95 | 2027-01-29 | none |
| A31 | 2026-11-13 | NLY 17P 2027-04-16 | 8 | Breakdown near low | 1.52 | 1.67 | -3% | 0.61 | 18.77 | 2027-03-25 | 2027-01-27 |
| A32 | 2026-11-13 | SBET 7P 2027-04-16 | 8 | Breakdown | 2.03 | 2.83 | +37% | 0.81 | 7.00 | 2027-03-25 | 2027-03-05 |
| A33 | 2026-11-13 | ALB 100P 2027-01-15 | 7 | Failed rally | 11.45 | 21.27 | +80% | 16.17 (trailing) | 100.78 | 2026-12-24 | held through |
| A34 | 2026-11-13 | TTWO 240C 2027-03-19 | 4 | Breakout | 22.98 | 18.35 | -22% | 9.19 | 201.42 | 2027-02-26 | 2027-02-09 |
| A35 | 2026-11-16 | CRSP 50P 2027-04-16 | 8 | Breakdown near low | 11.56 | 8.50 | -30% | 4.62 | 49.45 | 2027-03-25 | 2027-02-11 |
| A36 | 2026-11-16 | UPST 22.5P 2027-02-19 | 8 | Breakdown near low | 4.87 | 5.97 | +20% | 1.95 | 23.13 | 2027-01-29 | none |
| A37 | 2026-11-16 | ZETA 35C 2027-03-19 | 7 | Breakout | 5.57 | 5.15 | -13% | 2.23 | 29.47 | 2027-02-26 | 2027-02-23 |
| A40 | 2026-11-18 | NKE 40P 2027-03-19 | 7 | Breakdown | 5.95 | 6.03 | -1% | 2.38 | 40.46 | 2027-02-26 | 2026-12-17 |
| A41 | 2026-11-18 | JETS 29C 2027-03-19 | 5 | Pullback | 2.21 | 1.53 | -36% | 0.89 | 26.84 | 2027-02-26 | none |
| A42 | 2026-11-19 | GDX 82P 2027-03-19 | 8 | Breakdown | 11.76 | 8.20 | -32% | 4.70 | 85.28 | 2027-02-26 | none |
| A43 | 2026-11-19 | AG 15P 2027-03-19 | 8 | Breakdown | 3.85 | 3.23 | -19% | 1.54 | 14.42 | 2027-02-26 | 2027-02-17 |
| A44 | 2026-11-19 | SNAP 7P 2027-04-16 | 7 | Failed rally | 1.87 | 2.00 | +5% | 0.75 | 6.19 | 2027-03-25 | 2027-02-03 |
| A46 | 2026-11-23 | B 37P 2027-03-19 | 9 | Breakdown near low | 5.75 | 4.40 | -24% | 2.30 | 38.48 | 2027-02-26 | 2027-02-03 |
| A47 | 2026-11-23 | UBER 72.5P 2027-03-19 | 9 | Breakdown near low | 9.95 | 11.93 | +19% | 3.98 | 71.17 | 2027-02-26 | 2027-02-02 |
| A48 | 2026-11-23 | USAR 11P 2027-03-19 | 9 | Breakdown near low | 4.86 | 4.55 | -9% | 1.94 | 8.76 | 2027-02-26 | none |
| A49 | 2026-11-23 | APLD 20P 2027-04-16 | 8 | Breakdown near low | 7.80 | 8.45 | +7% | 3.12 | 17.91 | 2027-03-25 | 2027-01-06 |
| A50 | 2026-11-23 | ASST 25P 2027-03-19 | 8 | Breakdown | 9.57 | 14.88 | +54% | 10.46 (trailing) | 23.19 | 2027-02-26 | held through |
| A51 | 2026-11-23 | HSBC 90P 2027-03-19 | 8 | Breakdown | 10.54 | 11.40 | +6% | 4.21 | 89.47 | 2027-02-26 | 2027-02-22 |
| A52 | 2026-11-23 | PEP 135C 2027-03-19 | 6 | Pullback | 10.27 | 6.60 | -37% | 4.11 | 132.29 | 2027-02-26 | 2027-02-09 |
| A53 | 2026-11-23 | XLE 63P 2027-03-19 | 6 | Breakdown | 4.87 | 3.21 | -37% | 1.95 | 64.96 | 2027-02-26 | none |
| A55 | 2026-11-23 | BP 47P 2027-03-19 | 5 | Breakdown | 5.63 | 4.15 | -27% | 2.25 | 45.82 | 2027-02-26 | 2027-02-08 |
| A56 | 2026-11-24 | DIS 115C 2027-03-19 | 8 | Breakout | 11.80 | 19.50 | +63% | 14.65 (trailing) | 115.39 | 2027-02-26 | 2027-01-29 |
| A57 | 2026-11-24 | BABA 90P 2027-03-19 | 8 | Breakdown | 11.85 | 8.90 | -26% | 4.74 | 95.21 | 2027-02-26 | 2027-02-16 |
| A58 | 2026-11-24 | BMNR 18P 2027-03-19 | 8 | Breakdown | 5.61 | 6.47 | +12% | 2.24 | 18.23 | 2027-02-26 | 2027-01-12 |
| A59 | 2026-11-24 | NXE 8P 2027-03-19 | 8 | Breakdown | 1.74 | 1.18 | -36% | 0.69 | 7.96 | 2027-02-26 | none |
| A60 | 2026-11-24 | EEM 62P 2027-03-19 | 7 | Breakdown | 7.57 | 5.85 | -27% | 3.03 | 61.56 | 2027-02-26 | none |
| A61 | 2026-11-24 | XYZ 80P 2027-03-19 | 7 | Breakdown | 10.72 | 9.55 | -13% | 4.29 | 85.25 | 2027-02-26 | none |
| A62 | 2026-11-24 | PDD 85C 2027-03-19 | 6 | Breakout | 7.54 | 9.12 | +15% | 3.01 | 77.39 | 2027-02-26 | none |
| A63 | 2026-11-24 | TGT 175C 2027-03-19 | 6 | Breakout | 14.35 | 8.90 | -41% | 5.74 | 159.53 | 2027-02-26 | none |
| A64 | 2026-11-24 | KRE 73P 2027-03-19 | 5 | Breakdown | 5.61 | 8.93 | +56% | 6.25 (trailing) | 73.09 | 2027-02-26 | none |
| A65 | 2026-11-25 | HPE 45P 2027-03-19 | 9 | Breakdown | 9.66 | 5.22 | -48% | 3.86 | 50.25 | 2027-02-26 | none |
| A66 | 2026-11-25 | NU 13P 2027-03-19 | 9 | Failed rally | 1.86 | 1.35 | -29% | 0.75 | 13.22 | 2027-02-26 | 2027-02-24 |
| A67 | 2026-11-25 | STM 45P 2027-04-16 | 8 | Breakdown | 9.94 | 7.35 | -27% | 3.97 | 46.73 | 2027-03-25 | 2027-01-27 |
| A68 | 2026-11-25 | F 13P 2027-03-19 | 7 | Failed rally | 1.62 | 1.88 | +13% | 0.65 | 12.63 | 2027-02-26 | 2027-02-10 |
| A70 | 2026-11-27 | BIDU 70P 2027-03-19 | 9 | Breakdown | 10.70 | 10.32 | -8% | 4.28 | 72.41 | 2027-02-26 | 2027-02-24 |
| A72 | 2026-11-27 | KSS 25C 2027-03-19 | 8 | Breakout | 5.42 | 2.63 | -54% | 2.17 | 23.14 | 2027-02-26 | none |
| A73 | 2026-11-27 | SLV 47P 2027-03-19 | 8 | Breakdown | 9.31 | 8.18 | -13% | 3.72 | 44.85 | 2027-02-26 | none |
| A74 | 2026-11-27 | XE 12.5P 2027-04-16 | 8 | Breakdown near low | 4.83 | 5.40 | +9% | 1.93 | 11.26 | 2027-03-25 | 2027-03-17 |
| A75 | 2026-11-27 | PHG 30C 2027-04-16 | 7 | Pullback | 2.42 | 1.38 | -45% | 0.97 | 28.61 | 2027-03-25 | 2027-02-08 |
| A76 | 2026-11-30 | XLI 172P 2027-03-19 | 8 | Failed rally | 10.29 | 9.85 | -8% | 4.11 | 174.20 | 2027-02-26 | none |
| A77 | 2026-11-30 | BCS 23P 2027-03-19 | 8 | Failed rally | 2.61 | 2.35 | -12% | 1.04 | 22.87 | 2027-02-26 | 2027-02-08 |
| A78 | 2026-11-30 | KGC 25P 2027-05-21 | 8 | Failed rally | 6.60 | 6.28 | -8% | 2.64 | 21.70 | 2027-04-30 | 2027-02-17 |
| A80 | 2026-11-30 | ETHA 45P 2027-03-19 | 7 | Breakdown | 10.10 | 12.95 | +26% | 4.04 | 43.95 | 2027-02-26 | none |
| A81 | 2026-11-30 | SLB 57.5P 2027-03-19 | 7 | Failed rally | 9.07 | 9.93 | +5% | 3.63 | 53.42 | 2027-02-26 | 2027-01-21 |
| A82 | 2026-11-30 | XLY 120C 2027-03-19 | 6 | Pullback | 7.21 | 4.20 | -45% | 2.88 | 112.46 | 2027-02-26 | none |
| A83 | 2026-11-30 | SBUX 105C 2027-03-19 | 6 | Pullback | 9.91 | 7.42 | -30% | 3.96 | 102.91 | 2027-02-26 | 2027-01-27 |
| A84 | 2026-11-30 | ZIM 30C 2027-03-19 | 5 | Breakout | 2.27 | 3.55 | +46% | 2.48 (trailing) | 27.91 | 2027-02-26 | held through |
| A85 | 2026-12-01 | COP 140C 2027-03-19 | 7 | Pullback | 9.98 | 7.10 | -31% | 3.99 | 132.19 | 2027-02-26 | 2027-02-03 |
| A86 | 2026-12-01 | PYPL 60C 2027-03-19 | 7 | Pullback | 4.20 | 2.28 | -48% | 1.68 | 54.33 | 2027-02-26 | 2027-02-01 |
| A87 | 2026-12-01 | AMZN 255C 2027-03-19 | 7 | Pullback | 23.07 | 22.50 | -3% | 9.23 | 236.04 | 2027-02-26 | 2027-02-04 |
| A88 | 2026-12-02 | CCJ 75P 2027-03-19 | 9 | Failed rally | 11.67 | 13.32 | +12% | 4.67 | 74.27 | 2027-02-26 | 2027-02-11 |
| A89 | 2026-12-02 | RIO 82.5P 2027-03-19 | 8 | Failed rally | 8.09 | 8.45 | -1% | 3.23 | 83.46 | 2027-02-26 | 2027-02-18 |
| A90 | 2026-12-02 | NEE 87.5C 2027-03-19 | 7 | Pullback | 4.02 | 2.33 | -43% | 1.61 | 83.45 | 2027-02-26 | 2027-01-26 |
| A91 | 2026-12-02 | DX 12.5P 2027-03-19 | 6 | Failed rally near low | 2.86 | 3.02 | +1% | 1.14 | 10.68 | 2027-02-26 | 2027-01-22 |
| A92 | 2026-12-02 | CBRS 130C 2027-03-19 | 3 | Breakout | 20.29 | 12.80 | -38% | 8.11 | 82.67 | 2027-02-26 | none |
| A93 | 2026-12-03 | MO 75C 2027-03-19 | 7 | Pullback | 5.02 | 5.25 | +3% | 2.01 | 73.53 | 2027-02-26 | 2027-01-27 |
| A94 | 2026-12-03 | XLK 170P 2027-03-19 | 7 | Failed rally | 12.42 | 15.35 | +21% | 4.97 | 177.69 | 2027-02-26 | none |
| A95 | 2026-12-03 | M 23P 2027-03-19 | 7 | Breakdown | 3.65 | 4.88 | +32% | 1.46 | 24.66 | 2027-02-26 | none |
| A96 | 2026-12-04 | DKNG 20P 2027-03-19 | 8 | Failed rally | 3.40 | 3.77 | +8% | 1.36 | 20.23 | 2027-02-26 | 2027-02-11 |
| A97 | 2026-12-04 | IBM 270C 2027-02-19 | 7 | Breakout | 23.52 | 29.82 | +23% | 9.41 | 251.50 | 2027-01-29 | 2027-01-27 |
| A98 | 2026-12-04 | ABNB 180C 2027-03-19 | 6 | Pullback | 16.15 | 21.52 | +29% | 6.46 | 167.71 | 2027-02-26 | 2027-02-11 |
| A100 | 2026-12-07 | C 120P 2027-03-19 | 7 | Failed rally | 9.66 | 11.18 | +11% | 3.86 | 122.02 | 2027-02-26 | 2027-01-13 |
| A101 | 2026-12-07 | OXY 60P 2027-03-19 | 7 | Failed rally | 6.70 | 6.95 | +1% | 2.68 | 58.10 | 2027-02-26 | 2027-02-17 |
| A99 | 2026-12-07 | S 32C 2027-03-19 | 8 | Breakout | 5.31 | 4.95 | -10% | 2.12 | 27.87 | 2027-02-26 | none |
| A102 | 2026-12-08 | DVN 45P 2027-03-19 | 9 | Failed rally | 4.21 | 3.88 | -11% | 1.68 | 45.99 | 2027-02-26 | 2027-02-16 |
| A103 | 2026-12-08 | IWM 275P 2027-02-19 | 8 | Failed rally | 12.28 | 12.77 | +4% | 4.91 | 279.45 | 2027-01-29 | none |
| A104 | 2026-12-08 | EQT 52.5P 2027-03-19 | 8 | Failed rally near low | 4.49 | 4.38 | -4% | 1.79 | 53.38 | 2027-02-26 | 2027-02-23 |
| A105 | 2026-12-08 | VALE 11P 2027-03-19 | 8 | Failed rally | 1.46 | 1.48 | -1% | 0.58 | 10.83 | 2027-02-26 | 2027-02-11 |
| A106 | 2026-12-08 | RBLX 70C 2027-03-19 | 6 | Breakout | 8.71 | 10.95 | +22% | 3.48 | 55.99 | 2027-02-26 | 2027-02-04 |
| A107 | 2026-12-08 | MMM 185C 2027-03-19 | 5 | Pullback | 15.45 | 13.50 | -14% | 6.18 | 182.35 | 2027-02-26 | 2027-01-15 |
| A108 | 2026-12-08 | CRWD 270C 2027-02-19 | 4 | Breakout | 25.41 | 16.52 | -36% | 10.16 | 208.97 | 2027-01-29 | none |
| A109 | 2026-12-09 | KO 95C 2027-03-19 | 7 | Pullback | 5.81 | 4.50 | -24% | 2.32 | 93.13 | 2027-02-26 | 2027-02-08 |
| A110 | 2026-12-09 | NCLH 18C 2027-03-19 | 7 | Pullback | 2.28 | 2.51 | +7% | 0.91 | 16.87 | 2027-02-26 | none |
| A111 | 2026-12-09 | NVO 40C 2027-03-19 | 5 | Pullback | 4.18 | 4.17 | -1% | 1.67 | 39.34 | 2027-02-26 | 2027-02-02 |
| A112 | 2026-12-10 | CMCSA 26C 2027-03-19 | 8 | Breakout | 2.39 | 2.35 | -3% | 0.96 | 24.45 | 2027-02-26 | 2027-01-27 |
| A113 | 2026-12-10 | CMG 37.5C 2027-03-19 | 8 | Breakout | 4.61 | 4.55 | -3% | 1.84 | 37.20 | 2027-02-26 | 2027-02-09 |
| A114 | 2026-12-10 | DOCU 80C 2027-03-19 | 7 | Breakout | 10.56 | 10.35 | -4% | 4.22 | 74.28 | 2027-02-26 | none |
| A115 | 2026-12-10 | PBR 17P 2027-03-19 | 7 | Failed rally | 1.82 | 1.78 | -4% | 0.73 | 17.53 | 2027-02-26 | none |
| A116 | 2026-12-10 | RUN 11P 2027-05-21 | 7 | Failed rally | 4.30 | 4.22 | -3% | 1.72 | 8.23 | 2027-04-30 | 2027-02-25 |
| A117 | 2026-12-10 | LULU 100P 2027-03-19 | 6 | Breakdown | 11.55 | 11.32 | -4% | 4.62 | 108.01 | 2027-02-26 | none |
| A118 | 2026-12-10 | HAFN 10C 2027-04-16 | 2 | Breakout | 0.90 | 0.88 | -5% | 0.36 | 8.84 | 2027-03-25 | 2027-02-24 |

## Last 15 closed

| Id | Contract | Score | Setup | In | Out | Return | Why |
|---|---|---|---|---|---|---|---|
| A69 | UPS 105C 2027-03-19 | 7 | Pullback | 2026-11-25 | 2026-12-10 | -10.9% | trailing stop (mid 9.950 <= 12.302) |
| A24 | KWEB 25P 2027-02-19 | 6 | Failed rally | 2026-11-12 | 2026-12-10 | +14.7% | trailing stop (mid 3.215 <= 3.237) |
| A71 | DKS 150C 2027-03-19 | 8 | Breakout | 2026-11-27 | 2026-12-07 | -64.4% | -60% stop |
| A54 | GME 25C 2027-03-19 | 5 | Breakout | 2026-11-23 | 2026-12-07 | -28.0% | earnings exit |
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

## Dropped from the test (not in any result above)

- A6 LOW270319C00230000, opened 2026-11-10, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A13 HPE270219P00060000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A15 BABA270219P00105000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A17 KLAR270319P00015000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
