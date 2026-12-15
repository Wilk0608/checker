# Shadow ledger (automatic): updated 2026-12-15

One contract each. Open shadows are valued at their last regular-hours quote, at the plan's exit price (mid minus a quarter of the spread minus the $1 fee).

| | Trades | Cost | P/L |
|---|---|---|---|
| Closed | 61 | $54,988 | -8,474 (-15.4%) |
| Open | 108 | $82,328 | +9,502 (+11.5%) |
| Total | 169 | $137,316 | +1,028 |

Closed trades: 18 wins in 61, average -16.1% per trade (95% interval -44.1% to +11.9%).

## Does the score predict results?

| Direction | Tier | Closed | Wins | Average | 95% interval | Random benchmark | Verdict |
|---|---|---|---|---|---|---|---|
| Calls | 10-12 | 1 | 100% | +28.8% | n/a | +3% | inconclusive (under 200 closed) |
| Calls | 7-9 | 13 | 0% | -49.9% | -68.6% to -31.2% | +3% | inconclusive (under 200 closed) |
| Calls | under 7 | 16 | 0% | -39.9% | -60.5% to -19.2% | +3% | inconclusive (under 200 closed) |
| Puts | 10-12 | 0 | n/a | n/a | n/a | -7% | inconclusive (under 200 closed) |
| Puts | 7-9 | 30 | 53% | +8.8% | -39.4% to +56.9% | -7% | inconclusive (under 200 closed) |
| Puts | under 7 | 1 | 100% | +14.7% | n/a | -7% | inconclusive (under 200 closed) |

Evidence gates (20+ closed trades scoring 7+ that beat the random benchmark by more than 2 standard errors):
- Calls: not yet (14 of 20 closed trades scoring 7+, average -44.3%)
- Puts: not yet (25 closed, average +5.0% vs benchmark -7%, gap +12.0% against 2 standard errors 54.7%)
- Puts near a 52-week low: not yet (5 of 20 closed trades scoring 7+, average +27.6%)

## Calls by the trading bar (the plan trades calls at 9+; 7 and 8 are logged to test that bar)

| Score | Closed | Wins | Average | 95% interval |
|---|---|---|---|---|
| 9+ | 1 | 1 | +28.8% | n/a |
| 7-8 | 13 | 0 | -49.9% | -68.6% to -31.2% |
| under 7 | 16 | 0 | -39.9% | -60.5% to -19.2% |

## By setup

| Direction | Setup | Tier | Closed | Wins | Average |
|---|---|---|---|---|---|
| C | Breakout | 10-12 | 1 | 1 | +28.8% |
| C | Breakout | 7-9 | 6 | 0 | -58.5% |
| C | Breakout | under 7 | 13 | 0 | -40.4% |
| C | Pre-event | 7-9 | 2 | 0 | -30.2% |
| C | Pullback | 7-9 | 5 | 0 | -47.5% |
| C | Pullback | under 7 | 3 | 0 | -37.4% |
| P | Breakdown | 7-9 | 19 | 10 | +10.8% |
| P | Breakdown near low | 7-9 | 4 | 3 | +28.4% |
| P | Failed rally | 7-9 | 6 | 2 | -13.2% |
| P | Failed rally | under 7 | 1 | 1 | +14.7% |
| P | Failed rally near low | 7-9 | 1 | 1 | +24.7% |

## This run: 4 closed, 8 opened, 6 reached +50%, 0 without a quote
- Closed S29 ORCL 125P 2027-01-15: +2.6% (trailing stop (mid 19.625 <= 22.697))
- Closed A107 MMM 185C 2027-03-19: -42.2% (invalidation close 181.51 vs 182.35 on 12-14 (late))
- Closed A108 CRWD 270C 2027-02-19: -65.0% (-60% stop)
- Closed A118 HAFN 10C 2027-04-16: -56.5% (invalidation close 8.46 vs 8.84 on 12-14 (late))
- Opened A129 CLF 12P 2027-03-19 at 2.50: score 9, Breakdown
- Opened A130 FIG 20P 2027-04-16 at 6.20: score 8, Breakdown near low
- Opened A131 BIRK 30P 2027-04-16 at 6.31: score 8, Breakdown near low
- Opened A132 WFC 80P 2027-03-19 at 8.52: score 7, Breakdown near low
- Opened A133 XOP 161P 2027-03-19 at 12.27: score 7, Breakdown
- Opened A134 UNG 10C 2027-04-16 at 2.19: score 6, Breakout
- Opened A135 FISV 55P 2027-03-19 at 9.04: score 6, Breakdown
- Opened A136 ONON 30P 2027-03-19 at 3.56: score 5, Breakdown

## Open: 108

| Id | Entered | Contract | Score | Setup | Entry | Last mid | P/L | Stop now | Stock exit level | Time stop | Earnings exit |
|---|---|---|---|---|---|---|---|---|---|---|---|
| S30 | 2026-11-05 | TBBB 65C 2027-02-19 | 6 | Breakout | 5.63 | 4.55 | -23% | 2.25 | 60.70 | 2027-01-29 | none |
| S31 | 2026-11-06 | KD 15C 2027-01-15 | 8 | Breakout | 2.37 | 1.30 | -48% | 0.95 | 14.38 | 2026-12-24 | none |
| S35 | 2026-11-09 | IREN 30P 2027-01-15 | 8 | Breakdown | 9.69 | 18.25 | +87% | 12.77 (trailing) | 27.56 | 2026-12-24 | held through |
| A1 | 2026-11-10 | AXTI 45P 2027-02-19 | 9 | Breakdown | 12.71 | 14.45 | +10% | 5.08 | 58.47 | 2027-01-29 | none |
| A2 | 2026-11-10 | NFLX 70P 2027-03-19 | 9 | Failed rally near low | 9.70 | 12.20 | +24% | 3.88 | 66.70 | 2027-02-26 | 2027-01-19 |
| A3 | 2026-11-10 | ON 75P 2027-02-19 | 9 | Breakdown | 12.51 | 14.97 | +16% | 5.00 | 78.67 | 2027-01-29 | none |
| A4 | 2026-11-10 | CRCL 70P 2027-01-15 | 8 | Breakdown | 11.40 | 28.05 | +144% | 19.63 (trailing) | 80.23 | 2026-12-24 | held through |
| A9 | 2026-11-10 | U 45C 2027-02-19 | 6 | Breakout | 8.34 | 7.00 | -22% | 3.33 | 40.81 | 2027-01-29 | none |
| A11 | 2026-11-11 | ASTS 45P 2027-02-19 | 9 | Breakdown | 12.66 | 21.77 | +70% | 15.99 (trailing) | 45.01 | 2027-01-29 | held through |
| A12 | 2026-11-11 | HIMS 25P 2027-02-19 | 9 | Breakdown | 6.43 | 13.20 | +103% | 9.24 (trailing) | 27.05 | 2027-01-29 | held through |
| A21 | 2026-11-12 | NOK 10P 2027-03-19 | 8 | Failed rally | 2.20 | 2.64 | +19% | 0.88 | 9.31 | 2027-02-26 | 2027-01-27 |
| A23 | 2026-11-12 | HAL 35P 2027-03-19 | 7 | Failed rally | 3.82 | 8.35 | +111% | 5.84 (trailing) | 36.17 | 2027-02-26 | 2027-01-19 |
| A25 | 2026-11-12 | IBIT 45P 2027-02-19 | 6 | Breakdown | 6.06 | 19.62 | +218% | 13.74 (trailing) | 44.04 | 2027-01-29 | none |
| A26 | 2026-11-12 | WEN 8C 2027-02-19 | 5 | Breakout | 0.75 | 1.77 | +128% | 1.33 (trailing) | 7.47 | 2027-01-29 | held through |
| A28 | 2026-11-13 | MCHP 67.5P 2027-03-19 | 9 | Breakdown | 12.66 | 13.20 | +3% | 5.06 | 72.53 | 2027-02-26 | 2027-02-04 |
| A29 | 2026-11-13 | MP 45P 2027-03-19 | 9 | Failed rally | 9.44 | 12.85 | +35% | 3.77 | 43.67 | 2027-02-26 | 2027-02-25 |
| A30 | 2026-11-13 | SMCI 30P 2027-02-19 | 9 | Breakdown | 6.83 | 9.28 | +34% | 2.73 | 32.95 | 2027-01-29 | none |
| A31 | 2026-11-13 | NLY 17P 2027-04-16 | 8 | Breakdown near low | 1.52 | 1.30 | -26% | 0.61 | 18.77 | 2027-03-25 | 2027-01-27 |
| A32 | 2026-11-13 | SBET 7P 2027-04-16 | 8 | Breakdown | 2.03 | 3.17 | +53% | 2.22 (trailing) | 7.00 | 2027-03-25 | 2027-03-05 |
| A33 | 2026-11-13 | ALB 100P 2027-01-15 | 7 | Failed rally | 11.45 | 21.25 | +80% | 16.17 (trailing) | 100.78 | 2026-12-24 | held through |
| A34 | 2026-11-13 | TTWO 240C 2027-03-19 | 4 | Breakout | 22.98 | 9.40 | -60% | 9.19 | 201.42 | 2027-02-26 | 2027-02-09 |
| A35 | 2026-11-16 | CRSP 50P 2027-04-16 | 8 | Breakdown near low | 11.56 | 12.30 | +1% | 4.62 | 49.45 | 2027-03-25 | 2027-02-11 |
| A36 | 2026-11-16 | UPST 22.5P 2027-02-19 | 8 | Breakdown near low | 4.87 | 6.58 | +28% | 1.95 | 23.13 | 2027-01-29 | none |
| A37 | 2026-11-16 | ZETA 35C 2027-03-19 | 7 | Breakout | 5.57 | 4.25 | -27% | 2.23 | 29.47 | 2027-02-26 | 2027-02-23 |
| A40 | 2026-11-18 | NKE 40P 2027-03-19 | 7 | Breakdown | 5.95 | 6.62 | +10% | 2.38 | 40.46 | 2027-02-26 | 2026-12-17 |
| A41 | 2026-11-18 | JETS 29C 2027-03-19 | 5 | Pullback | 2.21 | 1.84 | -22% | 0.89 | 26.84 | 2027-02-26 | none |
| A42 | 2026-11-19 | GDX 82P 2027-03-19 | 8 | Breakdown | 11.76 | 9.72 | -19% | 4.70 | 85.28 | 2027-02-26 | none |
| A43 | 2026-11-19 | AG 15P 2027-03-19 | 8 | Breakdown | 3.85 | 3.55 | -10% | 1.54 | 14.42 | 2027-02-26 | 2027-02-17 |
| A44 | 2026-11-19 | SNAP 7P 2027-04-16 | 7 | Failed rally | 1.87 | 2.00 | +5% | 0.75 | 6.19 | 2027-03-25 | 2027-02-03 |
| A46 | 2026-11-23 | B 37P 2027-03-19 | 9 | Breakdown near low | 5.75 | 5.05 | -14% | 2.30 | 38.48 | 2027-02-26 | 2027-02-03 |
| A47 | 2026-11-23 | UBER 72.5P 2027-03-19 | 9 | Breakdown near low | 9.95 | 13.93 | +39% | 3.98 | 71.17 | 2027-02-26 | 2027-02-02 |
| A48 | 2026-11-23 | USAR 11P 2027-03-19 | 9 | Breakdown near low | 4.86 | 6.15 | +24% | 1.94 | 8.76 | 2027-02-26 | none |
| A49 | 2026-11-23 | APLD 20P 2027-04-16 | 8 | Breakdown near low | 7.80 | 9.93 | +25% | 3.12 | 17.91 | 2027-03-25 | 2027-01-06 |
| A50 | 2026-11-23 | ASST 25P 2027-03-19 | 8 | Breakdown | 9.57 | 16.70 | +73% | 11.69 (trailing) | 23.19 | 2027-02-26 | held through |
| A51 | 2026-11-23 | HSBC 90P 2027-03-19 | 8 | Breakdown | 10.54 | 15.95 | +48% | 11.16 (trailing) | 89.47 | 2027-02-26 | 2027-02-22 |
| A52 | 2026-11-23 | PEP 135C 2027-03-19 | 6 | Pullback | 10.27 | 9.40 | -10% | 4.11 | 132.29 | 2027-02-26 | 2027-02-09 |
| A53 | 2026-11-23 | XLE 63P 2027-03-19 | 6 | Breakdown | 4.87 | 6.05 | +19% | 1.95 | 64.96 | 2027-02-26 | none |
| A55 | 2026-11-23 | BP 47P 2027-03-19 | 5 | Breakdown | 5.63 | 6.53 | +14% | 2.25 | 45.82 | 2027-02-26 | 2027-02-08 |
| A56 | 2026-11-24 | DIS 115C 2027-03-19 | 8 | Breakout | 11.80 | 19.70 | +65% | 14.65 (trailing) | 115.39 | 2027-02-26 | 2027-01-29 |
| A57 | 2026-11-24 | BABA 90P 2027-03-19 | 8 | Breakdown | 11.85 | 10.18 | -15% | 4.74 | 95.21 | 2027-02-26 | 2027-02-16 |
| A58 | 2026-11-24 | BMNR 18P 2027-03-19 | 8 | Breakdown | 5.61 | 7.20 | +26% | 2.24 | 18.23 | 2027-02-26 | 2027-01-12 |
| A59 | 2026-11-24 | NXE 8P 2027-03-19 | 8 | Breakdown | 1.74 | 1.27 | -29% | 0.69 | 7.96 | 2027-02-26 | none |
| A60 | 2026-11-24 | EEM 62P 2027-03-19 | 7 | Breakdown | 7.57 | 7.62 | -6% | 3.03 | 61.56 | 2027-02-26 | none |
| A61 | 2026-11-24 | XYZ 80P 2027-03-19 | 7 | Breakdown | 10.72 | 10.62 | -3% | 4.29 | 85.25 | 2027-02-26 | none |
| A62 | 2026-11-24 | PDD 85C 2027-03-19 | 6 | Breakout | 7.54 | 7.80 | -1% | 3.01 | 77.39 | 2027-02-26 | none |
| A63 | 2026-11-24 | TGT 175C 2027-03-19 | 6 | Breakout | 14.35 | 7.35 | -51% | 5.74 | 159.53 | 2027-02-26 | none |
| A64 | 2026-11-24 | KRE 73P 2027-03-19 | 5 | Breakdown | 5.61 | 12.03 | +111% | 8.42 (trailing) | 73.09 | 2027-02-26 | none |
| A65 | 2026-11-25 | HPE 45P 2027-03-19 | 9 | Breakdown | 9.66 | 7.08 | -28% | 3.86 | 50.25 | 2027-02-26 | none |
| A66 | 2026-11-25 | NU 13P 2027-03-19 | 9 | Failed rally | 1.86 | 1.28 | -32% | 0.75 | 13.22 | 2027-02-26 | 2027-02-24 |
| A67 | 2026-11-25 | STM 45P 2027-04-16 | 8 | Breakdown | 9.94 | 7.95 | -21% | 3.97 | 46.73 | 2027-03-25 | 2027-01-27 |
| A68 | 2026-11-25 | F 13P 2027-03-19 | 7 | Failed rally | 1.62 | 1.77 | +7% | 0.65 | 12.63 | 2027-02-26 | 2027-02-10 |
| A70 | 2026-11-27 | BIDU 70P 2027-03-19 | 9 | Breakdown | 10.70 | 10.03 | -8% | 4.28 | 72.41 | 2027-02-26 | 2027-02-24 |
| A73 | 2026-11-27 | SLV 47P 2027-03-19 | 8 | Breakdown | 9.31 | 9.30 | -1% | 3.72 | 44.85 | 2027-02-26 | none |
| A74 | 2026-11-27 | XE 12.5P 2027-04-16 | 8 | Breakdown near low | 4.83 | 4.75 | -5% | 1.93 | 11.26 | 2027-03-25 | 2027-03-17 |
| A76 | 2026-11-30 | XLI 172P 2027-03-19 | 8 | Failed rally | 10.29 | 12.38 | +16% | 4.11 | 174.20 | 2027-02-26 | none |
| A77 | 2026-11-30 | BCS 23P 2027-03-19 | 8 | Failed rally | 2.61 | 3.45 | +29% | 1.04 | 22.87 | 2027-02-26 | 2027-02-08 |
| A78 | 2026-11-30 | KGC 25P 2027-05-21 | 8 | Failed rally | 6.60 | 6.97 | +4% | 2.64 | 21.70 | 2027-04-30 | 2027-02-17 |
| A80 | 2026-11-30 | ETHA 45P 2027-03-19 | 7 | Breakdown | 10.10 | 14.20 | +39% | 4.04 | 43.95 | 2027-02-26 | none |
| A81 | 2026-11-30 | SLB 57.5P 2027-03-19 | 7 | Failed rally | 9.07 | 15.25 | +65% | 10.67 (trailing) | 53.42 | 2027-02-26 | 2027-01-21 |
| A82 | 2026-11-30 | XLY 120C 2027-03-19 | 6 | Pullback | 7.21 | 4.25 | -44% | 2.88 | 112.46 | 2027-02-26 | none |
| A84 | 2026-11-30 | ZIM 30C 2027-03-19 | 5 | Breakout | 2.27 | 3.65 | +55% | 2.55 (trailing) | 27.91 | 2027-02-26 | held through |
| A86 | 2026-12-01 | PYPL 60C 2027-03-19 | 7 | Pullback | 4.20 | 1.78 | -59% | 1.68 | 54.33 | 2027-02-26 | 2027-02-01 |
| A87 | 2026-12-01 | AMZN 255C 2027-03-19 | 7 | Pullback | 23.07 | 21.70 | -7% | 9.23 | 236.04 | 2027-02-26 | 2027-02-04 |
| A88 | 2026-12-02 | CCJ 75P 2027-03-19 | 9 | Failed rally | 11.67 | 13.60 | +15% | 4.67 | 74.27 | 2027-02-26 | 2027-02-11 |
| A89 | 2026-12-02 | RIO 82.5P 2027-03-19 | 8 | Failed rally | 8.09 | 11.10 | +32% | 3.23 | 83.46 | 2027-02-26 | 2027-02-18 |
| A91 | 2026-12-02 | DX 12.5P 2027-03-19 | 6 | Failed rally near low | 2.86 | 2.77 | -7% | 1.14 | 10.68 | 2027-02-26 | 2027-01-22 |
| A92 | 2026-12-02 | CBRS 130C 2027-03-19 | 3 | Breakout | 20.29 | 13.80 | -33% | 8.11 | 82.67 | 2027-02-26 | none |
| A93 | 2026-12-03 | MO 75C 2027-03-19 | 7 | Pullback | 5.02 | 4.08 | -20% | 2.01 | 73.53 | 2027-02-26 | 2027-01-27 |
| A94 | 2026-12-03 | XLK 170P 2027-03-19 | 7 | Failed rally | 12.42 | 18.98 | +49% | 13.28 (trailing) | 177.69 | 2027-02-26 | none |
| A95 | 2026-12-03 | M 23P 2027-03-19 | 7 | Breakdown | 3.65 | 5.12 | +37% | 1.46 | 24.66 | 2027-02-26 | none |
| A96 | 2026-12-04 | DKNG 20P 2027-03-19 | 8 | Failed rally | 3.40 | 4.70 | +35% | 1.36 | 20.23 | 2027-02-26 | 2027-02-11 |
| A97 | 2026-12-04 | IBM 270C 2027-02-19 | 7 | Breakout | 23.52 | 15.75 | -34% | 9.41 | 251.50 | 2027-01-29 | 2027-01-27 |
| A98 | 2026-12-04 | ABNB 180C 2027-03-19 | 6 | Pullback | 16.15 | 18.62 | +14% | 6.46 | 167.71 | 2027-02-26 | 2027-02-11 |
| A100 | 2026-12-07 | C 120P 2027-03-19 | 7 | Failed rally | 9.66 | 16.10 | +63% | 11.27 (trailing) | 122.02 | 2027-02-26 | 2027-01-13 |
| A101 | 2026-12-07 | OXY 60P 2027-03-19 | 7 | Failed rally | 6.70 | 11.32 | +68% | 7.93 (trailing) | 58.10 | 2027-02-26 | 2027-02-17 |
| A99 | 2026-12-07 | S 32C 2027-03-19 | 8 | Breakout | 5.31 | 3.60 | -37% | 2.12 | 27.87 | 2027-02-26 | none |
| A102 | 2026-12-08 | DVN 45P 2027-03-19 | 9 | Failed rally | 4.21 | 5.83 | +34% | 1.68 | 45.99 | 2027-02-26 | 2027-02-16 |
| A103 | 2026-12-08 | IWM 275P 2027-02-19 | 8 | Failed rally | 12.28 | 17.32 | +41% | 4.91 | 279.45 | 2027-01-29 | none |
| A104 | 2026-12-08 | EQT 52.5P 2027-03-19 | 8 | Failed rally near low | 4.49 | 5.72 | +24% | 1.79 | 53.38 | 2027-02-26 | 2027-02-23 |
| A105 | 2026-12-08 | VALE 11P 2027-03-19 | 8 | Failed rally | 1.46 | 1.76 | +12% | 0.58 | 10.83 | 2027-02-26 | 2027-02-11 |
| A106 | 2026-12-08 | RBLX 70C 2027-03-19 | 6 | Breakout | 8.71 | 10.62 | +19% | 3.48 | 55.99 | 2027-02-26 | 2027-02-04 |
| A109 | 2026-12-09 | KO 95C 2027-03-19 | 7 | Pullback | 5.81 | 3.90 | -33% | 2.32 | 93.13 | 2027-02-26 | 2027-02-08 |
| A110 | 2026-12-09 | NCLH 18C 2027-03-19 | 7 | Pullback | 2.28 | 1.99 | -16% | 0.91 | 16.87 | 2027-02-26 | none |
| A111 | 2026-12-09 | NVO 40C 2027-03-19 | 5 | Pullback | 4.18 | 2.85 | -33% | 1.67 | 39.34 | 2027-02-26 | 2027-02-02 |
| A112 | 2026-12-10 | CMCSA 26C 2027-03-19 | 8 | Breakout | 2.39 | 2.10 | -17% | 0.96 | 24.45 | 2027-02-26 | 2027-01-27 |
| A113 | 2026-12-10 | CMG 37.5C 2027-03-19 | 8 | Breakout | 4.61 | 3.30 | -30% | 1.84 | 37.20 | 2027-02-26 | 2027-02-02 |
| A114 | 2026-12-10 | DOCU 80C 2027-03-19 | 7 | Breakout | 10.56 | 8.32 | -27% | 4.22 | 74.28 | 2027-02-26 | none |
| A115 | 2026-12-10 | PBR 17P 2027-03-19 | 7 | Failed rally | 1.82 | 2.02 | -11% | 0.73 | 17.53 | 2027-02-26 | none |
| A116 | 2026-12-10 | RUN 11P 2027-05-21 | 7 | Failed rally | 4.30 | 4.22 | -3% | 1.72 | 8.23 | 2027-04-30 | 2027-02-25 |
| A117 | 2026-12-10 | LULU 100P 2027-03-19 | 6 | Breakdown | 11.55 | 13.53 | +16% | 4.62 | 108.01 | 2027-02-26 | none |
| A119 | 2026-12-14 | USO 135P 2027-03-19 | 8 | Breakdown | 11.98 | 12.95 | +7% | 4.79 | 144.79 | 2027-02-26 | none |
| A120 | 2026-12-14 | UEC 8P 2027-05-21 | 8 | Breakdown near low | 3.06 | 2.98 | -5% | 1.22 | 6.44 | 2027-04-30 | none |
| A121 | 2026-12-14 | CHWY 25C 2027-03-19 | 7 | Breakout | 3.71 | 4.12 | +4% | 1.48 | 22.89 | 2027-02-26 | none |
| A122 | 2026-12-14 | FIS 25P 2027-03-19 | 7 | Breakdown near low | 3.46 | 3.70 | +4% | 1.38 | 26.88 | 2027-02-26 | 2027-02-22 |
| A123 | 2026-12-14 | VKTX 37.5C 2027-05-21 | 7 | Breakout | 9.57 | 10.50 | +4% | 3.83 | 32.13 | 2027-04-30 | 2027-02-10 |
| A124 | 2026-12-14 | SPCX 150C 2027-02-19 | 7 | Breakout | 13.05 | 13.38 | +1% | 5.22 | 128.20 | 2027-01-29 | none |
| A125 | 2026-12-14 | BAC 50P 2027-03-19 | 6 | Breakdown near low | 5.37 | 6.28 | +15% | 2.15 | 48.70 | 2027-02-26 | 2027-01-14 |
| A126 | 2026-12-14 | ET 20P 2027-03-19 | 6 | Failed rally | 1.69 | 1.77 | -6% | 0.68 | 19.72 | 2027-02-26 | 2027-02-12 |
| A127 | 2026-12-14 | SHOP 170C 2027-03-19 | 6 | Breakout | 21.16 | 22.02 | +1% | 8.46 | 140.58 | 2027-02-26 | 2027-02-09 |
| A128 | 2026-12-14 | GME 24P 2027-03-19 | 6 | Breakdown | 4.10 | 4.30 | -1% | 1.64 | 24.54 | 2027-02-26 | none |
| A129 | 2026-12-15 | CLF 12P 2027-03-19 | 9 | Breakdown | 2.50 | 2.46 | -3% | 1.00 | 12.28 | 2027-02-26 | 2027-02-05 |
| A130 | 2026-12-15 | FIG 20P 2027-04-16 | 8 | Breakdown near low | 6.20 | 6.08 | -4% | 2.48 | 17.86 | 2027-03-25 | 2027-02-17 |
| A131 | 2026-12-15 | BIRK 30P 2027-04-16 | 8 | Breakdown near low | 6.31 | 6.20 | -3% | 2.52 | 30.25 | 2027-03-25 | none |
| A132 | 2026-12-15 | WFC 80P 2027-03-19 | 7 | Breakdown near low | 8.52 | 8.43 | -2% | 3.41 | 79.65 | 2027-02-26 | 2027-01-13 |
| A133 | 2026-12-15 | XOP 161P 2027-03-19 | 7 | Breakdown | 12.27 | 12.03 | -4% | 4.91 | 169.59 | 2027-02-26 | none |
| A134 | 2026-12-15 | UNG 10C 2027-04-16 | 6 | Breakout | 2.19 | 2.15 | -3% | 0.87 | 9.81 | 2027-03-25 | none |
| A135 | 2026-12-15 | FISV 55P 2027-03-19 | 6 | Breakdown | 9.04 | 8.85 | -4% | 3.61 | 54.66 | 2027-02-26 | 2027-02-09 |
| A136 | 2026-12-15 | ONON 30P 2027-03-19 | 5 | Breakdown | 3.56 | 3.50 | -3% | 1.42 | 31.47 | 2027-02-26 | none |

## Last 15 closed

| Id | Contract | Score | Setup | In | Out | Return | Why |
|---|---|---|---|---|---|---|---|
| A118 | HAFN 10C 2027-04-16 | 2 | Breakout | 2026-12-10 | 2026-12-15 | -56.5% | invalidation close 8.46 vs 8.84 on 12-14 (late) |
| A108 | CRWD 270C 2027-02-19 | 4 | Breakout | 2026-12-08 | 2026-12-15 | -65.0% | -60% stop |
| A107 | MMM 185C 2027-03-19 | 5 | Pullback | 2026-12-08 | 2026-12-15 | -42.2% | invalidation close 181.51 vs 182.35 on 12-14 (late) |
| S29 | ORCL 125P 2027-01-15 | 9 | Breakdown | 2026-11-05 | 2026-12-15 | +2.6% | trailing stop (mid 19.625 <= 22.697) |
| A90 | NEE 87.5C 2027-03-19 | 7 | Pullback | 2026-12-02 | 2026-12-14 | -67.8% | invalidation close 82.43 vs 83.45 on 12-10 (late) |
| A85 | COP 140C 2027-03-19 | 7 | Pullback | 2026-12-01 | 2026-12-14 | -61.3% | invalidation close 128.37 vs 132.19 on 12-11 (late) |
| A83 | SBUX 105C 2027-03-19 | 6 | Pullback | 2026-11-30 | 2026-12-14 | -42.5% | invalidation close 102.76 vs 102.91 on 12-11 (late) |
| A75 | PHG 30C 2027-04-16 | 7 | Pullback | 2026-11-27 | 2026-12-14 | -50.4% | invalidation close 27.86 vs 28.61 on 12-10 (late) |
| A72 | KSS 25C 2027-03-19 | 8 | Breakout | 2026-11-27 | 2026-12-14 | -64.5% | invalidation close 22.23 vs 23.14 on 12-11 (late) |
| A69 | UPS 105C 2027-03-19 | 7 | Pullback | 2026-11-25 | 2026-12-10 | -10.9% | trailing stop (mid 9.950 <= 12.302) |
| A24 | KWEB 25P 2027-02-19 | 6 | Failed rally | 2026-11-12 | 2026-12-10 | +14.7% | trailing stop (mid 3.215 <= 3.237) |
| A71 | DKS 150C 2027-03-19 | 8 | Breakout | 2026-11-27 | 2026-12-07 | -64.4% | -60% stop |
| A54 | GME 25C 2027-03-19 | 5 | Breakout | 2026-11-23 | 2026-12-07 | -28.0% | earnings exit |
| A79 | WMB 70P 2027-03-19 | 8 | Failed rally | 2026-11-30 | 2026-12-03 | -53.1% | invalidation close 72.29 vs 72.17 on 12-02 (late) |
| A22 | QUBT 7P 2027-04-16 | 8 | Breakdown | 2026-11-12 | 2026-12-03 | +2.7% | trailing stop (mid 2.000 <= 2.188) |

## Dropped from the test (not in any result above)

- A6 LOW270319C00230000, opened 2026-11-10, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A13 HPE270219P00060000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A15 BABA270219P00105000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A17 KLAR270319P00015000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
