# Shadow ledger (automatic): updated 2026-12-17

One contract each. Open shadows are valued at their last regular-hours quote, at the plan's exit price (mid minus a quarter of the spread minus the $1 fee).

| | Trades | Cost | P/L |
|---|---|---|---|
| Closed | 67 | $61,376 | -11,129 (-18.1%) |
| Open | 114 | $82,942 | +6,476 (+7.8%) |
| Total | 181 | $144,319 | -4,653 |

Closed trades: 20 wins in 67, average -17.7% per trade (95% interval -43.9% to +8.4%).

## Does the score predict results?

| Direction | Tier | Closed | Wins | Average | 95% interval | Random benchmark | Verdict |
|---|---|---|---|---|---|---|---|
| Calls | 10-12 | 1 | 100% | +28.8% | n/a | +3% | inconclusive (under 200 closed) |
| Calls | 7-9 | 16 | 6% | -46.2% | -69.6% to -22.9% | +3% | inconclusive (under 200 closed) |
| Calls | under 7 | 18 | 0% | -42.7% | -62.6% to -22.8% | +3% | inconclusive (under 200 closed) |
| Puts | 10-12 | 0 | n/a | n/a | n/a | -7% | inconclusive (under 200 closed) |
| Puts | 7-9 | 31 | 55% | +8.9% | -37.6% to +55.5% | -7% | inconclusive (under 200 closed) |
| Puts | under 7 | 1 | 100% | +14.7% | n/a | -7% | inconclusive (under 200 closed) |

Evidence gates (20+ closed trades scoring 7+ that beat the random benchmark by more than 2 standard errors):
- Calls: not yet (17 of 20 closed trades scoring 7+, average -41.8%)
- Puts: not yet (26 closed, average +5.4% vs benchmark -7%, gap +12.4% against 2 standard errors 52.6%)
- Puts near a 52-week low: not yet (5 of 20 closed trades scoring 7+, average +27.6%)

## Calls by the trading bar (the plan trades calls at 9+; 7 and 8 are logged to test that bar)

| Score | Closed | Wins | Average | 95% interval |
|---|---|---|---|---|
| 9+ | 1 | 1 | +28.8% | n/a |
| 7-8 | 16 | 1 | -46.2% | -69.6% to -22.9% |
| under 7 | 18 | 0 | -42.7% | -62.6% to -22.8% |

## By setup

| Direction | Setup | Tier | Closed | Wins | Average |
|---|---|---|---|---|---|
| C | Breakout | 10-12 | 1 | 1 | +28.8% |
| C | Breakout | 7-9 | 8 | 1 | -46.6% |
| C | Breakout | under 7 | 15 | 0 | -43.8% |
| C | Pre-event | 7-9 | 2 | 0 | -30.2% |
| C | Pullback | 7-9 | 6 | 0 | -51.0% |
| C | Pullback | under 7 | 3 | 0 | -37.4% |
| P | Breakdown | 7-9 | 20 | 11 | +10.9% |
| P | Breakdown near low | 7-9 | 4 | 3 | +28.4% |
| P | Failed rally | 7-9 | 6 | 2 | -13.2% |
| P | Failed rally | under 7 | 1 | 1 | +14.7% |
| P | Failed rally near low | 7-9 | 1 | 1 | +24.7% |

## This run: 1 closed, 7 opened, 1 reached +50%, 0 without a quote
- Closed A40 NKE 40P 2027-03-19: +14.2% (earnings exit)
- Opened A142 BMY 55P 2027-03-19 at 4.77: score 8, Breakdown near low
- Opened A143 LVS 40P 2027-03-19 at 6.15: score 8, Breakdown near low
- Opened A144 UAL 110P 2027-03-19 at 12.61: score 8, Failed rally
- Opened A145 LEN 70P 2027-03-19 at 7.61: score 6, Breakdown near low
- Opened A146 TFC 42.5P 2027-03-19 at 3.16: score 6, Breakdown near low
- Opened A147 COP 130P 2027-03-19 at 10.11: score 6, Breakdown
- Opened A148 EXK 7.5C 2027-05-21 at 1.89: score 5, Breakout

## Open: 114

| Id | Entered | Contract | Score | Setup | Entry | Last mid | P/L | Stop now | Stock exit level | Time stop | Earnings exit |
|---|---|---|---|---|---|---|---|---|---|---|---|
| S30 | 2026-11-05 | TBBB 65C 2027-02-19 | 6 | Breakout | 5.63 | 4.85 | -17% | 2.25 | 60.70 | 2027-01-29 | none |
| S31 | 2026-11-06 | KD 15C 2027-01-15 | 8 | Breakout | 2.37 | 1.60 | -38% | 0.95 | 14.38 | 2026-12-24 | none |
| S35 | 2026-11-09 | IREN 30P 2027-01-15 | 8 | Breakdown | 9.69 | 16.32 | +68% | 12.77 (trailing) | 27.56 | 2026-12-24 | held through |
| A1 | 2026-11-10 | AXTI 45P 2027-02-19 | 9 | Breakdown | 12.71 | 11.20 | -14% | 5.08 | 58.47 | 2027-01-29 | none |
| A2 | 2026-11-10 | NFLX 70P 2027-03-19 | 9 | Failed rally near low | 9.70 | 11.55 | +18% | 3.88 | 66.70 | 2027-02-26 | 2027-01-21 |
| A3 | 2026-11-10 | ON 75P 2027-02-19 | 9 | Breakdown | 12.51 | 11.47 | -11% | 5.00 | 78.67 | 2027-01-29 | none |
| A4 | 2026-11-10 | CRCL 70P 2027-01-15 | 8 | Breakdown | 11.40 | 26.38 | +130% | 20.89 (trailing) | 80.23 | 2026-12-24 | held through |
| A9 | 2026-11-10 | U 45C 2027-02-19 | 6 | Breakout | 8.34 | 5.70 | -34% | 3.33 | 40.81 | 2027-01-29 | none |
| A11 | 2026-11-11 | ASTS 45P 2027-02-19 | 9 | Breakdown | 12.66 | 19.43 | +52% | 15.99 (trailing) | 45.01 | 2027-01-29 | held through |
| A12 | 2026-11-11 | HIMS 25P 2027-02-19 | 9 | Breakdown | 6.43 | 12.38 | +91% | 9.24 (trailing) | 27.05 | 2027-01-29 | held through |
| A21 | 2026-11-12 | NOK 10P 2027-03-19 | 8 | Failed rally | 2.20 | 2.27 | +2% | 0.88 | 9.31 | 2027-02-26 | 2027-01-27 |
| A23 | 2026-11-12 | HAL 35P 2027-03-19 | 7 | Failed rally | 3.82 | 7.00 | +77% | 5.84 (trailing) | 36.17 | 2027-02-26 | 2027-01-25 |
| A25 | 2026-11-12 | IBIT 45P 2027-02-19 | 6 | Breakdown | 6.06 | 19.15 | +211% | 14.52 (trailing) | 44.04 | 2027-01-29 | none |
| A26 | 2026-11-12 | WEN 8C 2027-02-19 | 5 | Breakout | 0.75 | 1.55 | +89% | 1.33 (trailing) | 7.47 | 2027-01-29 | held through |
| A28 | 2026-11-13 | MCHP 67.5P 2027-03-19 | 9 | Breakdown | 12.66 | 10.60 | -18% | 5.06 | 72.53 | 2027-02-26 | 2027-02-04 |
| A29 | 2026-11-13 | MP 45P 2027-03-19 | 9 | Failed rally | 9.44 | 12.47 | +30% | 3.77 | 43.67 | 2027-02-26 | 2027-02-25 |
| A30 | 2026-11-13 | SMCI 30P 2027-02-19 | 9 | Breakdown | 6.83 | 6.95 | +0% | 2.73 | 32.95 | 2027-01-29 | none |
| A31 | 2026-11-13 | NLY 17P 2027-04-16 | 8 | Breakdown near low | 1.52 | 1.65 | +4% | 0.61 | 18.77 | 2027-03-25 | 2027-01-27 |
| A32 | 2026-11-13 | SBET 7P 2027-04-16 | 8 | Breakdown | 2.03 | 3.06 | +44% | 2.29 (trailing) | 7.00 | 2027-03-25 | 2027-03-05 |
| A33 | 2026-11-13 | ALB 100P 2027-01-15 | 7 | Failed rally | 11.45 | 19.12 | +62% | 16.17 (trailing) | 100.78 | 2026-12-24 | held through |
| A35 | 2026-11-16 | CRSP 50P 2027-04-16 | 8 | Breakdown near low | 11.56 | 11.60 | -5% | 4.62 | 49.45 | 2027-03-25 | 2027-02-11 |
| A36 | 2026-11-16 | UPST 22.5P 2027-02-19 | 8 | Breakdown near low | 4.87 | 6.17 | +20% | 1.95 | 23.13 | 2027-01-29 | none |
| A37 | 2026-11-16 | ZETA 35C 2027-03-19 | 7 | Breakout | 5.57 | 5.53 | -2% | 2.23 | 29.47 | 2027-02-26 | 2027-02-23 |
| A41 | 2026-11-18 | JETS 29C 2027-03-19 | 5 | Pullback | 2.21 | 1.26 | -46% | 0.89 | 26.84 | 2027-02-26 | none |
| A42 | 2026-11-19 | GDX 82P 2027-03-19 | 8 | Breakdown | 11.76 | 9.65 | -20% | 4.70 | 85.28 | 2027-02-26 | none |
| A43 | 2026-11-19 | AG 15P 2027-03-19 | 8 | Breakdown | 3.85 | 4.35 | +12% | 1.54 | 14.42 | 2027-02-26 | 2027-02-17 |
| A44 | 2026-11-19 | SNAP 7P 2027-04-16 | 7 | Failed rally | 1.87 | 1.79 | -9% | 0.75 | 6.19 | 2027-03-25 | 2027-02-03 |
| A46 | 2026-11-23 | B 37P 2027-03-19 | 9 | Breakdown near low | 5.75 | 4.90 | -16% | 2.30 | 38.48 | 2027-02-26 | 2027-02-03 |
| A47 | 2026-11-23 | UBER 72.5P 2027-03-19 | 9 | Breakdown near low | 9.95 | 13.38 | +33% | 11.38 (trailing) | 71.17 | 2027-02-26 | 2027-02-02 |
| A48 | 2026-11-23 | USAR 11P 2027-03-19 | 9 | Breakdown near low | 4.86 | 6.15 | +24% | 1.94 | 8.76 | 2027-02-26 | none |
| A49 | 2026-11-23 | APLD 20P 2027-04-16 | 8 | Breakdown near low | 7.80 | 8.82 | +12% | 3.12 | 17.91 | 2027-03-25 | 2027-01-06 |
| A50 | 2026-11-23 | ASST 25P 2027-03-19 | 8 | Breakdown | 9.57 | 16.12 | +65% | 12.07 (trailing) | 23.19 | 2027-02-26 | held through |
| A51 | 2026-11-23 | HSBC 90P 2027-03-19 | 8 | Breakdown | 10.54 | 17.30 | +61% | 12.98 (trailing) | 89.47 | 2027-02-26 | 2027-02-22 |
| A52 | 2026-11-23 | PEP 135C 2027-03-19 | 6 | Pullback | 10.27 | 7.75 | -26% | 4.11 | 132.29 | 2027-02-26 | 2027-02-09 |
| A53 | 2026-11-23 | XLE 63P 2027-03-19 | 6 | Breakdown | 4.87 | 5.92 | +18% | 1.95 | 64.96 | 2027-02-26 | none |
| A55 | 2026-11-23 | BP 47P 2027-03-19 | 5 | Breakdown | 5.63 | 6.75 | +18% | 2.25 | 45.82 | 2027-02-26 | 2027-02-08 |
| A57 | 2026-11-24 | BABA 90P 2027-03-19 | 8 | Breakdown | 11.85 | 10.60 | -12% | 4.74 | 95.21 | 2027-02-26 | 2027-02-16 |
| A58 | 2026-11-24 | BMNR 18P 2027-03-19 | 8 | Breakdown | 5.61 | 6.78 | +17% | 2.24 | 18.23 | 2027-02-26 | 2027-01-12 |
| A59 | 2026-11-24 | NXE 8P 2027-03-19 | 8 | Breakdown | 1.74 | 1.18 | -36% | 0.69 | 7.96 | 2027-02-26 | none |
| A60 | 2026-11-24 | EEM 62P 2027-03-19 | 7 | Breakdown | 7.57 | 6.30 | -22% | 3.03 | 61.56 | 2027-02-26 | none |
| A61 | 2026-11-24 | XYZ 80P 2027-03-19 | 7 | Breakdown | 10.72 | 10.25 | -7% | 4.29 | 85.25 | 2027-02-26 | none |
| A62 | 2026-11-24 | PDD 85C 2027-03-19 | 6 | Breakout | 7.54 | 7.33 | -5% | 3.01 | 77.39 | 2027-02-26 | none |
| A64 | 2026-11-24 | KRE 73P 2027-03-19 | 5 | Breakdown | 5.61 | 12.25 | +114% | 9.33 (trailing) | 73.09 | 2027-02-26 | none |
| A65 | 2026-11-25 | HPE 45P 2027-03-19 | 9 | Breakdown | 9.66 | 4.88 | -50% | 3.86 | 50.25 | 2027-02-26 | none |
| A66 | 2026-11-25 | NU 13P 2027-03-19 | 9 | Failed rally | 1.86 | 1.23 | -36% | 0.75 | 13.22 | 2027-02-26 | 2027-02-24 |
| A67 | 2026-11-25 | STM 45P 2027-04-16 | 8 | Breakdown | 9.94 | 5.20 | -48% | 3.97 | 46.73 | 2027-03-25 | 2027-01-27 |
| A68 | 2026-11-25 | F 13P 2027-03-19 | 7 | Failed rally | 1.62 | 1.76 | +6% | 0.65 | 12.63 | 2027-02-26 | 2027-02-10 |
| A70 | 2026-11-27 | BIDU 70P 2027-03-19 | 9 | Breakdown | 10.70 | 10.55 | -3% | 4.28 | 72.41 | 2027-02-26 | 2027-02-24 |
| A73 | 2026-11-27 | SLV 47P 2027-03-19 | 8 | Breakdown | 9.31 | 8.93 | -5% | 3.72 | 44.85 | 2027-02-26 | none |
| A74 | 2026-11-27 | XE 12.5P 2027-04-16 | 8 | Breakdown near low | 4.83 | 4.40 | -10% | 1.93 | 11.26 | 2027-03-25 | 2027-03-17 |
| A76 | 2026-11-30 | XLI 172P 2027-03-19 | 8 | Failed rally | 10.29 | 12.03 | +12% | 4.11 | 174.20 | 2027-02-26 | none |
| A77 | 2026-11-30 | BCS 23P 2027-03-19 | 8 | Failed rally | 2.61 | 3.45 | +29% | 1.04 | 22.87 | 2027-02-26 | 2027-02-08 |
| A78 | 2026-11-30 | KGC 25P 2027-05-21 | 8 | Failed rally | 6.60 | 7.10 | +6% | 2.64 | 21.70 | 2027-04-30 | 2027-02-17 |
| A80 | 2026-11-30 | ETHA 45P 2027-03-19 | 7 | Breakdown | 10.10 | 12.65 | +22% | 10.61 (trailing) | 43.95 | 2027-02-26 | none |
| A81 | 2026-11-30 | SLB 57.5P 2027-03-19 | 7 | Failed rally | 9.07 | 15.05 | +61% | 10.78 (trailing) | 53.42 | 2027-02-26 | 2027-01-21 |
| A82 | 2026-11-30 | XLY 120C 2027-03-19 | 6 | Pullback | 7.21 | 3.25 | -58% | 2.88 | 112.46 | 2027-02-26 | none |
| A84 | 2026-11-30 | ZIM 30C 2027-03-19 | 5 | Breakout | 2.27 | 3.88 | +67% | 2.71 (trailing) | 27.91 | 2027-02-26 | held through |
| A87 | 2026-12-01 | AMZN 255C 2027-03-19 | 7 | Pullback | 23.07 | 23.45 | +1% | 9.23 | 236.04 | 2027-02-26 | 2027-02-04 |
| A88 | 2026-12-02 | CCJ 75P 2027-03-19 | 9 | Failed rally | 11.67 | 11.75 | -2% | 4.67 | 74.27 | 2027-02-26 | 2027-02-11 |
| A89 | 2026-12-02 | RIO 82.5P 2027-03-19 | 8 | Failed rally | 8.09 | 9.95 | +21% | 3.23 | 83.46 | 2027-02-26 | 2027-02-18 |
| A91 | 2026-12-02 | DX 12.5P 2027-03-19 | 6 | Failed rally near low | 2.86 | 3.25 | +9% | 1.14 | 10.68 | 2027-02-26 | 2027-01-22 |
| A92 | 2026-12-02 | CBRS 130C 2027-03-19 | 3 | Breakout | 20.29 | 31.35 | +53% | 21.95 (trailing) | 82.67 | 2027-02-26 | held through |
| A93 | 2026-12-03 | MO 75C 2027-03-19 | 7 | Pullback | 5.02 | 3.30 | -35% | 2.01 | 73.53 | 2027-02-26 | 2027-01-27 |
| A94 | 2026-12-03 | XLK 170P 2027-03-19 | 7 | Failed rally | 12.42 | 13.68 | +9% | 13.28 (trailing) | 177.69 | 2027-02-26 | none |
| A95 | 2026-12-03 | M 23P 2027-03-19 | 7 | Breakdown | 3.65 | 5.40 | +44% | 4.01 (trailing) | 24.66 | 2027-02-26 | held through |
| A96 | 2026-12-04 | DKNG 20P 2027-03-19 | 8 | Failed rally | 3.40 | 4.70 | +34% | 1.36 | 20.23 | 2027-02-26 | 2027-02-11 |
| A97 | 2026-12-04 | IBM 270C 2027-02-19 | 7 | Breakout | 23.52 | 16.18 | -33% | 9.41 | 251.50 | 2027-01-29 | 2027-01-27 |
| A98 | 2026-12-04 | ABNB 180C 2027-03-19 | 6 | Pullback | 16.15 | 16.65 | -0% | 6.46 | 167.71 | 2027-02-26 | 2027-02-11 |
| A100 | 2026-12-07 | C 120P 2027-03-19 | 7 | Failed rally | 9.66 | 14.90 | +52% | 12.00 (trailing) | 122.02 | 2027-02-26 | 2027-01-13 |
| A101 | 2026-12-07 | OXY 60P 2027-03-19 | 7 | Failed rally | 6.70 | 11.05 | +64% | 8.24 (trailing) | 58.10 | 2027-02-26 | 2027-02-17 |
| A99 | 2026-12-07 | S 32C 2027-03-19 | 8 | Breakout | 5.31 | 4.45 | -20% | 2.12 | 27.87 | 2027-02-26 | none |
| A102 | 2026-12-08 | DVN 45P 2027-03-19 | 9 | Failed rally | 4.21 | 5.95 | +40% | 1.68 | 45.99 | 2027-02-26 | 2027-02-16 |
| A103 | 2026-12-08 | IWM 275P 2027-02-19 | 8 | Failed rally | 12.28 | 14.45 | +17% | 14.12 (trailing) | 279.45 | 2027-01-29 | none |
| A104 | 2026-12-08 | EQT 52.5P 2027-03-19 | 8 | Failed rally near low | 4.49 | 7.40 | +61% | 5.18 (trailing) | 53.38 | 2027-02-26 | 2027-02-23 |
| A105 | 2026-12-08 | VALE 11P 2027-03-19 | 8 | Failed rally | 1.46 | 1.82 | +21% | 0.58 | 10.83 | 2027-02-26 | 2027-02-11 |
| A106 | 2026-12-08 | RBLX 70C 2027-03-19 | 6 | Breakout | 8.71 | 10.15 | +13% | 3.48 | 55.99 | 2027-02-26 | 2027-02-04 |
| A109 | 2026-12-09 | KO 95C 2027-03-19 | 7 | Pullback | 5.81 | 3.15 | -46% | 2.32 | 93.13 | 2027-02-26 | 2027-02-08 |
| A110 | 2026-12-09 | NCLH 18C 2027-03-19 | 7 | Pullback | 2.28 | 1.85 | -21% | 0.91 | 16.87 | 2027-02-26 | none |
| A111 | 2026-12-09 | NVO 40C 2027-03-19 | 5 | Pullback | 4.18 | 3.10 | -27% | 1.67 | 39.34 | 2027-02-26 | 2027-02-02 |
| A112 | 2026-12-10 | CMCSA 26C 2027-03-19 | 8 | Breakout | 2.39 | 1.31 | -49% | 0.96 | 24.45 | 2027-02-26 | 2027-01-27 |
| A114 | 2026-12-10 | DOCU 80C 2027-03-19 | 7 | Breakout | 10.56 | 7.42 | -32% | 4.22 | 74.28 | 2027-02-26 | none |
| A115 | 2026-12-10 | PBR 17P 2027-03-19 | 7 | Failed rally | 1.82 | 2.23 | -2% | 0.73 | 17.53 | 2027-02-26 | none |
| A116 | 2026-12-10 | RUN 11P 2027-05-21 | 7 | Failed rally | 4.30 | 4.17 | -5% | 1.72 | 8.23 | 2027-04-30 | 2027-02-25 |
| A117 | 2026-12-10 | LULU 100P 2027-03-19 | 6 | Breakdown | 11.55 | 13.50 | +14% | 4.62 | 108.01 | 2027-02-26 | none |
| A119 | 2026-12-14 | USO 135P 2027-03-19 | 8 | Breakdown | 11.98 | 9.45 | -22% | 4.79 | 144.79 | 2027-02-26 | none |
| A120 | 2026-12-14 | UEC 8P 2027-05-21 | 8 | Breakdown near low | 3.06 | 2.92 | -6% | 1.22 | 6.44 | 2027-04-30 | 2027-03-08 |
| A121 | 2026-12-14 | CHWY 25C 2027-03-19 | 7 | Breakout | 3.71 | 2.90 | -24% | 1.48 | 22.89 | 2027-02-26 | none |
| A122 | 2026-12-14 | FIS 25P 2027-03-19 | 7 | Breakdown near low | 3.46 | 3.35 | -10% | 1.38 | 26.88 | 2027-02-26 | 2027-02-22 |
| A123 | 2026-12-14 | VKTX 37.5C 2027-05-21 | 7 | Breakout | 9.57 | 9.25 | -6% | 3.83 | 32.13 | 2027-04-30 | 2027-02-10 |
| A124 | 2026-12-14 | SPCX 150C 2027-02-19 | 7 | Breakout | 13.05 | 14.40 | +10% | 5.22 | 128.20 | 2027-01-29 | none |
| A125 | 2026-12-14 | BAC 50P 2027-03-19 | 6 | Breakdown near low | 5.37 | 5.42 | -0% | 2.15 | 48.70 | 2027-02-26 | 2027-01-14 |
| A126 | 2026-12-14 | ET 20P 2027-03-19 | 6 | Failed rally | 1.69 | 1.79 | -1% | 0.68 | 19.72 | 2027-02-26 | 2027-02-12 |
| A127 | 2026-12-14 | SHOP 170C 2027-03-19 | 6 | Breakout | 21.16 | 18.62 | -15% | 8.46 | 140.58 | 2027-02-26 | 2027-02-09 |
| A128 | 2026-12-14 | GME 24P 2027-03-19 | 6 | Breakdown | 4.10 | 3.65 | -15% | 1.64 | 24.54 | 2027-02-26 | none |
| A129 | 2026-12-15 | CLF 12P 2027-03-19 | 9 | Breakdown | 2.50 | 2.06 | -19% | 1.00 | 12.28 | 2027-02-26 | 2027-02-05 |
| A130 | 2026-12-15 | FIG 20P 2027-04-16 | 8 | Breakdown near low | 6.20 | 5.85 | -7% | 2.48 | 17.86 | 2027-03-25 | 2027-02-17 |
| A131 | 2026-12-15 | BIRK 30P 2027-04-16 | 8 | Breakdown near low | 6.31 | 5.75 | -14% | 2.52 | 30.25 | 2027-03-25 | 2027-02-10 |
| A132 | 2026-12-15 | WFC 80P 2027-03-19 | 7 | Breakdown near low | 8.52 | 6.90 | -21% | 3.41 | 79.65 | 2027-02-26 | 2027-01-13 |
| A133 | 2026-12-15 | XOP 161P 2027-03-19 | 7 | Breakdown | 12.27 | 12.62 | -1% | 4.91 | 169.59 | 2027-02-26 | none |
| A134 | 2026-12-15 | UNG 10C 2027-04-16 | 6 | Breakout | 2.19 | 1.53 | -31% | 0.87 | 9.81 | 2027-03-25 | none |
| A135 | 2026-12-15 | FISV 55P 2027-03-19 | 6 | Breakdown | 9.04 | 9.50 | +3% | 3.61 | 54.66 | 2027-02-26 | 2027-02-09 |
| A136 | 2026-12-15 | ONON 30P 2027-03-19 | 5 | Breakdown | 3.56 | 3.48 | -4% | 1.42 | 31.47 | 2027-02-26 | none |
| A137 | 2026-12-16 | PLAB 22.5P 2027-03-19 | 8 | Breakdown near low | 4.33 | 3.95 | -13% | 1.73 | 24.14 | 2027-02-26 | 2027-02-23 |
| A138 | 2026-12-16 | NOW 80P 2027-02-19 | 7 | Breakdown near low | 10.79 | 9.57 | -13% | 4.31 | 88.79 | 2027-01-29 | 2027-01-27 |
| A139 | 2026-12-16 | AGNC 9P 2027-03-19 | 6 | Failed rally near low | 1.59 | 1.66 | -1% | 0.64 | 8.26 | 2027-02-26 | 2027-01-25 |
| A140 | 2026-12-16 | PFE 28P 2027-03-19 | 6 | Breakdown | 2.97 | 3.00 | -2% | 1.19 | 27.77 | 2027-02-26 | 2027-02-01 |
| A141 | 2026-12-16 | XLF 56P 2027-03-19 | 4 | Breakdown | 4.05 | 3.23 | -23% | 1.62 | 55.43 | 2027-02-26 | none |
| A142 | 2026-12-17 | BMY 55P 2027-03-19 | 8 | Breakdown near low | 4.77 | 4.67 | -4% | 1.91 | 59.39 | 2027-02-26 | 2027-02-03 |
| A143 | 2026-12-17 | LVS 40P 2027-03-19 | 8 | Breakdown near low | 6.15 | 6.08 | -2% | 2.46 | 37.85 | 2027-02-26 | 2027-01-27 |
| A144 | 2026-12-17 | UAL 110P 2027-03-19 | 8 | Failed rally | 12.61 | 12.45 | -3% | 5.04 | 114.88 | 2027-02-26 | 2027-01-26 |
| A145 | 2026-12-17 | LEN 70P 2027-03-19 | 6 | Breakdown near low | 7.61 | 7.50 | -3% | 3.04 | 76.64 | 2027-02-26 | none |
| A146 | 2026-12-17 | TFC 42.5P 2027-03-19 | 6 | Breakdown near low | 3.16 | 3.10 | -4% | 1.26 | 45.06 | 2027-02-26 | 2027-01-19 |
| A147 | 2026-12-17 | COP 130P 2027-03-19 | 6 | Breakdown | 10.11 | 9.95 | -3% | 4.04 | 135.99 | 2027-02-26 | 2027-02-03 |
| A148 | 2026-12-17 | EXK 7.5C 2027-05-21 | 5 | Breakout | 1.89 | 1.85 | -4% | 0.75 | 6.84 | 2027-04-30 | 2027-02-25 |

## Last 15 closed

| Id | Contract | Score | Setup | In | Out | Return | Why |
|---|---|---|---|---|---|---|---|
| A40 | NKE 40P 2027-03-19 | 7 | Breakdown | 2026-11-18 | 2026-12-17 | +14.2% | earnings exit |
| A113 | CMG 37.5C 2027-03-19 | 8 | Breakout | 2026-12-10 | 2026-12-16 | -41.4% | invalidation close 37.10 vs 37.20 on 12-15 (late) |
| A86 | PYPL 60C 2027-03-19 | 7 | Pullback | 2026-12-01 | 2026-12-16 | -68.6% | invalidation close 53.05 vs 54.33 on 12-15 (late) |
| A63 | TGT 175C 2027-03-19 | 6 | Breakout | 2026-11-24 | 2026-12-16 | -61.2% | invalidation close 158.61 vs 159.53 on 12-15 (late) |
| A56 | DIS 115C 2027-03-19 | 8 | Breakout | 2026-11-24 | 2026-12-16 | +19.2% | trailing stop (mid 14.550 <= 14.647) |
| A34 | TTWO 240C 2027-03-19 | 4 | Breakout | 2026-11-13 | 2026-12-16 | -70.0% | -60% stop |
| A118 | HAFN 10C 2027-04-16 | 2 | Breakout | 2026-12-10 | 2026-12-15 | -56.5% | invalidation close 8.46 vs 8.84 on 12-14 (late) |
| A108 | CRWD 270C 2027-02-19 | 4 | Breakout | 2026-12-08 | 2026-12-15 | -65.0% | -60% stop |
| A107 | MMM 185C 2027-03-19 | 5 | Pullback | 2026-12-08 | 2026-12-15 | -42.2% | invalidation close 181.51 vs 182.35 on 12-14 (late) |
| S29 | ORCL 125P 2027-01-15 | 9 | Breakdown | 2026-11-05 | 2026-12-15 | +2.6% | trailing stop (mid 19.625 <= 22.697) |
| A90 | NEE 87.5C 2027-03-19 | 7 | Pullback | 2026-12-02 | 2026-12-14 | -67.8% | invalidation close 82.43 vs 83.45 on 12-10 (late) |
| A85 | COP 140C 2027-03-19 | 7 | Pullback | 2026-12-01 | 2026-12-14 | -61.3% | invalidation close 128.37 vs 132.19 on 12-11 (late) |
| A83 | SBUX 105C 2027-03-19 | 6 | Pullback | 2026-11-30 | 2026-12-14 | -42.5% | invalidation close 102.76 vs 102.91 on 12-11 (late) |
| A75 | PHG 30C 2027-04-16 | 7 | Pullback | 2026-11-27 | 2026-12-14 | -50.4% | invalidation close 27.86 vs 28.61 on 12-10 (late) |
| A72 | KSS 25C 2027-03-19 | 8 | Breakout | 2026-11-27 | 2026-12-14 | -64.5% | invalidation close 22.23 vs 23.14 on 12-11 (late) |

## Dropped from the test (not in any result above)

- A6 LOW270319C00230000, opened 2026-11-10, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A13 HPE270219P00060000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A15 BABA270219P00105000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A17 KLAR270319P00015000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
