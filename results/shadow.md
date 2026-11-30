# Shadow ledger (automatic): updated 2026-11-30

One contract each. Open shadows are valued at their last regular-hours quote, at the plan's exit price (mid minus a quarter of the spread minus the $1 fee).

| | Trades | Cost | P/L |
|---|---|---|---|
| Closed | 41 | $33,567 | -3,735 (-11.1%) |
| Open | 76 | $61,935 | +3,807 (+6.1%) |
| Total | 117 | $95,502 | +72 |

Closed trades: 11 wins in 41, average -12.4% per trade (95% interval -50.6% to +25.9%).

## Does the score predict results?

| Direction | Tier | Closed | Wins | Average | 95% interval | Random benchmark | Verdict |
|---|---|---|---|---|---|---|---|
| Calls | 10-12 | 1 | 100% | +28.8% | n/a | +3% | inconclusive (under 200 closed) |
| Calls | 7-9 | 7 | 0% | -47.1% | -66.9% to -27.2% | +3% | inconclusive (under 200 closed) |
| Calls | under 7 | 11 | 0% | -36.7% | -64.4% to -9.0% | +3% | inconclusive (under 200 closed) |
| Puts | 10-12 | 0 | n/a | n/a | n/a | -7% | inconclusive (under 200 closed) |
| Puts | 7-9 | 22 | 45% | +9.0% | -55.0% to +73.0% | -7% | inconclusive (under 200 closed) |
| Puts | under 7 | 0 | n/a | n/a | n/a | -7% | inconclusive (under 200 closed) |

Evidence gates (20+ closed trades scoring 7+ that beat the random benchmark by more than 2 standard errors):
- Calls: not yet (8 of 20 closed trades scoring 7+, average -37.6%)
- Puts: not yet (17 of 20 closed trades scoring 7+, average +3.5%)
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
| P | Breakdown | 7-9 | 12 | 4 | +7.1% |
| P | Breakdown near low | 7-9 | 4 | 3 | +28.4% |
| P | Failed rally | 7-9 | 5 | 2 | -5.2% |
| P | Failed rally near low | 7-9 | 1 | 1 | +24.7% |

## This run: 4 closed, 9 opened, 0 reached +50%, 0 without a quote
- Closed S15 BA 175P 2026-12-18: +0.1% (trailing stop (mid 8.875 <= 10.325))
- Closed S32 FTNT 135P 2027-01-15: -70.7% (invalidation close 139.48 vs 137.97 on 11-27 (late))
- Closed A39 IWM 275P 2027-02-19: -6.5% (trailing stop (mid 11.030 <= 12.726))
- Closed A45 XRAY 10P 2027-04-16: -38.6% (invalidation close 9.86 vs 9.79 on 11-27 (late))
- Opened A76 XLI 172P 2027-03-19 at 10.29: score 8, Failed rally
- Opened A77 BCS 23P 2027-03-19 at 2.61: score 8, Failed rally
- Opened A78 KGC 25P 2027-05-21 at 6.60: score 8, Failed rally
- Opened A79 WMB 70P 2027-03-19 at 5.71: score 8, Failed rally
- Opened A80 ETHA 45P 2027-03-19 at 10.10: score 7, Breakdown
- Opened A81 SLB 57.5P 2027-03-19 at 9.07: score 7, Failed rally
- Opened A82 XLY 120C 2027-03-19 at 7.21: score 6, Pullback
- Opened A83 SBUX 105C 2027-03-19 at 9.91: score 6, Pullback
- Opened A84 ZIM 30C 2027-03-19 at 2.27: score 5, Breakout

## Open: 76

| Id | Entered | Contract | Score | Setup | Entry | Last mid | P/L | Stop now | Stock exit level | Time stop | Earnings exit |
|---|---|---|---|---|---|---|---|---|---|---|---|
| S26 | 2026-11-04 | RDDT 115P 2027-01-15 | 8 | Breakdown | 18.47 | 23.07 | +23% | 19.90 (trailing) | 120.19 | 2026-12-24 | held through |
| S27 | 2026-11-04 | FCX 70P 2027-01-15 | 7 | Breakdown | 9.87 | 18.98 | +88% | 16.97 (trailing) | 67.25 | 2026-12-24 | held through |
| S29 | 2026-11-05 | ORCL 125P 2027-01-15 | 9 | Breakdown | 19.01 | 20.18 | +5% | 7.60 | 130.84 | 2026-12-24 | 2026-12-14 |
| S30 | 2026-11-05 | TBBB 65C 2027-02-19 | 6 | Breakout | 5.63 | 6.35 | +9% | 2.25 | 60.70 | 2027-01-29 | none |
| S31 | 2026-11-06 | KD 15C 2027-01-15 | 8 | Breakout | 2.37 | 2.23 | -11% | 0.95 | 14.38 | 2026-12-24 | none |
| S34 | 2026-11-09 | HOOD 95P 2027-01-15 | 8 | Breakdown | 14.70 | 26.98 | +82% | 22.50 (trailing) | 94.56 | 2026-12-24 | held through |
| S35 | 2026-11-09 | IREN 30P 2027-01-15 | 8 | Breakdown | 9.69 | 14.95 | +54% | 12.63 (trailing) | 27.56 | 2026-12-24 | held through |
| S36 | 2026-11-09 | VST 145P 2027-01-15 | 8 | Breakdown | 18.22 | 20.45 | +10% | 20.39 (trailing) | 146.66 | 2026-12-24 | held through |
| A1 | 2026-11-10 | AXTI 45P 2027-02-19 | 9 | Breakdown | 12.71 | 11.75 | -10% | 5.08 | 58.47 | 2027-01-29 | none |
| A2 | 2026-11-10 | NFLX 70P 2027-03-19 | 9 | Failed rally near low | 9.70 | 10.93 | +11% | 3.88 | 66.70 | 2027-02-26 | 2027-01-19 |
| A3 | 2026-11-10 | ON 75P 2027-02-19 | 9 | Breakdown | 12.51 | 12.22 | -6% | 5.00 | 78.67 | 2027-01-29 | none |
| A4 | 2026-11-10 | CRCL 70P 2027-01-15 | 8 | Breakdown | 11.40 | 21.07 | +81% | 17.59 (trailing) | 80.23 | 2026-12-24 | held through |
| A9 | 2026-11-10 | U 45C 2027-02-19 | 6 | Breakout | 8.34 | 9.57 | +11% | 3.33 | 40.81 | 2027-01-29 | none |
| A11 | 2026-11-11 | ASTS 45P 2027-02-19 | 9 | Breakdown | 12.66 | 17.55 | +37% | 15.99 (trailing) | 45.01 | 2027-01-29 | held through |
| A12 | 2026-11-11 | HIMS 25P 2027-02-19 | 9 | Breakdown | 6.43 | 10.12 | +55% | 7.70 (trailing) | 27.05 | 2027-01-29 | held through |
| A14 | 2026-11-11 | INTC 70P 2027-02-19 | 9 | Breakdown | 11.94 | 15.35 | +27% | 14.52 (trailing) | 81.46 | 2027-01-29 | 2027-01-28 |
| A21 | 2026-11-12 | NOK 10P 2027-03-19 | 8 | Failed rally | 2.20 | 2.43 | +9% | 0.88 | 9.31 | 2027-02-26 | 2027-01-27 |
| A22 | 2026-11-12 | QUBT 7P 2027-04-16 | 8 | Breakdown | 1.83 | 2.50 | +32% | 2.19 (trailing) | 6.94 | 2027-03-25 | 2027-03-01 |
| A23 | 2026-11-12 | HAL 35P 2027-03-19 | 7 | Failed rally | 3.82 | 3.70 | -5% | 1.53 | 36.17 | 2027-02-26 | 2027-01-19 |
| A24 | 2026-11-12 | KWEB 25P 2027-02-19 | 6 | Failed rally | 2.69 | 3.42 | +23% | 3.24 (trailing) | 24.57 | 2027-01-29 | none |
| A25 | 2026-11-12 | IBIT 45P 2027-02-19 | 6 | Breakdown | 6.06 | 11.72 | +90% | 8.64 (trailing) | 44.04 | 2027-01-29 | none |
| A26 | 2026-11-12 | WEN 8C 2027-02-19 | 5 | Breakout | 0.75 | 0.90 | +6% | 0.79 (trailing) | 7.47 | 2027-01-29 | held through |
| A28 | 2026-11-13 | MCHP 67.5P 2027-03-19 | 9 | Breakdown | 12.66 | 11.20 | -14% | 5.06 | 72.53 | 2027-02-26 | 2027-02-04 |
| A29 | 2026-11-13 | MP 45P 2027-03-19 | 9 | Failed rally | 9.44 | 11.00 | +13% | 3.77 | 43.67 | 2027-02-26 | 2027-02-25 |
| A30 | 2026-11-13 | SMCI 30P 2027-02-19 | 9 | Breakdown | 6.83 | 7.67 | +10% | 2.73 | 32.95 | 2027-01-29 | none |
| A31 | 2026-11-13 | NLY 17P 2027-04-16 | 8 | Breakdown near low | 1.52 | 0.97 | -56% | 0.61 | 18.77 | 2027-03-25 | 2027-01-27 |
| A32 | 2026-11-13 | SBET 7P 2027-04-16 | 8 | Breakdown | 2.03 | 2.67 | +27% | 0.81 | 7.00 | 2027-03-25 | 2027-03-05 |
| A33 | 2026-11-13 | ALB 100P 2027-01-15 | 7 | Failed rally | 11.45 | 20.48 | +74% | 16.17 (trailing) | 100.78 | 2026-12-24 | held through |
| A34 | 2026-11-13 | TTWO 240C 2027-03-19 | 4 | Breakout | 22.98 | 21.70 | -8% | 9.19 | 201.42 | 2027-02-26 | 2027-02-09 |
| A35 | 2026-11-16 | CRSP 50P 2027-04-16 | 8 | Breakdown near low | 11.56 | 11.10 | -9% | 4.62 | 49.45 | 2027-03-25 | 2027-02-11 |
| A36 | 2026-11-16 | UPST 22.5P 2027-02-19 | 8 | Breakdown near low | 4.87 | 5.80 | +16% | 1.95 | 23.13 | 2027-01-29 | none |
| A37 | 2026-11-16 | ZETA 35C 2027-03-19 | 7 | Breakout | 5.57 | 4.45 | -25% | 2.23 | 29.47 | 2027-02-26 | 2027-02-23 |
| A40 | 2026-11-18 | NKE 40P 2027-03-19 | 7 | Breakdown | 5.95 | 5.58 | -8% | 2.38 | 40.46 | 2027-02-26 | 2026-12-17 |
| A41 | 2026-11-18 | JETS 29C 2027-03-19 | 5 | Pullback | 2.21 | 1.98 | -16% | 0.89 | 26.84 | 2027-02-26 | none |
| A42 | 2026-11-19 | GDX 82P 2027-03-19 | 8 | Breakdown | 11.76 | 9.72 | -19% | 4.70 | 85.28 | 2027-02-26 | none |
| A43 | 2026-11-19 | AG 15P 2027-03-19 | 8 | Breakdown | 3.85 | 3.62 | -8% | 1.54 | 14.42 | 2027-02-26 | 2027-02-17 |
| A44 | 2026-11-19 | SNAP 7P 2027-04-16 | 7 | Failed rally | 1.87 | 2.04 | +7% | 0.75 | 6.19 | 2027-03-25 | 2027-02-03 |
| A46 | 2026-11-23 | B 37P 2027-03-19 | 9 | Breakdown near low | 5.75 | 4.15 | -29% | 2.30 | 38.48 | 2027-02-26 | 2027-02-03 |
| A47 | 2026-11-23 | UBER 72.5P 2027-03-19 | 9 | Breakdown near low | 9.95 | 8.90 | -11% | 3.98 | 71.17 | 2027-02-26 | 2027-02-02 |
| A48 | 2026-11-23 | USAR 11P 2027-03-19 | 9 | Breakdown near low | 4.86 | 4.62 | -7% | 1.94 | 8.76 | 2027-02-26 | none |
| A49 | 2026-11-23 | APLD 20P 2027-04-16 | 8 | Breakdown near low | 7.80 | 8.05 | -0% | 3.12 | 17.91 | 2027-03-25 | 2027-01-06 |
| A50 | 2026-11-23 | ASST 25P 2027-03-19 | 8 | Breakdown | 9.57 | 10.53 | +7% | 3.83 | 23.19 | 2027-02-26 | none |
| A51 | 2026-11-23 | HSBC 90P 2027-03-19 | 8 | Breakdown | 10.54 | 10.70 | -1% | 4.21 | 89.47 | 2027-02-26 | 2027-02-22 |
| A52 | 2026-11-23 | PEP 135C 2027-03-19 | 6 | Pullback | 10.27 | 11.50 | +10% | 4.11 | 132.29 | 2027-02-26 | 2027-02-01 |
| A53 | 2026-11-23 | XLE 63P 2027-03-19 | 6 | Breakdown | 4.87 | 3.45 | -30% | 1.95 | 64.96 | 2027-02-26 | none |
| A54 | 2026-11-23 | GME 25C 2027-03-19 | 5 | Breakout | 4.10 | 3.42 | -18% | 1.64 | 24.33 | 2027-02-26 | 2026-12-07 |
| A55 | 2026-11-23 | BP 47P 2027-03-19 | 5 | Breakdown | 5.63 | 4.90 | -14% | 2.25 | 45.82 | 2027-02-26 | 2027-02-08 |
| A56 | 2026-11-24 | DIS 115C 2027-03-19 | 8 | Breakout | 11.80 | 15.53 | +29% | 4.72 | 115.39 | 2027-02-26 | 2027-01-29 |
| A57 | 2026-11-24 | BABA 90P 2027-03-19 | 8 | Breakdown | 11.85 | 9.35 | -22% | 4.74 | 95.21 | 2027-02-26 | 2027-02-16 |
| A58 | 2026-11-24 | BMNR 18P 2027-03-19 | 8 | Breakdown | 5.61 | 5.45 | -5% | 2.24 | 18.23 | 2027-02-26 | 2027-01-12 |
| A59 | 2026-11-24 | NXE 8P 2027-03-19 | 8 | Breakdown | 1.74 | 1.23 | -34% | 0.69 | 7.96 | 2027-02-26 | none |
| A60 | 2026-11-24 | EEM 62P 2027-03-19 | 7 | Breakdown | 7.57 | 5.33 | -35% | 3.03 | 61.56 | 2027-02-26 | none |
| A61 | 2026-11-24 | XYZ 80P 2027-03-19 | 7 | Breakdown | 10.72 | 9.45 | -14% | 4.29 | 85.25 | 2027-02-26 | none |
| A62 | 2026-11-24 | PDD 85C 2027-03-19 | 6 | Breakout | 7.54 | 8.88 | +14% | 3.01 | 77.39 | 2027-02-26 | none |
| A63 | 2026-11-24 | TGT 175C 2027-03-19 | 6 | Breakout | 14.35 | 11.93 | -21% | 5.74 | 159.53 | 2027-02-26 | none |
| A64 | 2026-11-24 | KRE 73P 2027-03-19 | 5 | Breakdown | 5.61 | 5.12 | -10% | 2.24 | 73.09 | 2027-02-26 | none |
| A65 | 2026-11-25 | HPE 45P 2027-03-19 | 9 | Breakdown | 9.66 | 6.50 | -33% | 3.86 | 50.25 | 2027-02-26 | none |
| A66 | 2026-11-25 | NU 13P 2027-03-19 | 9 | Failed rally | 1.86 | 1.31 | -31% | 0.75 | 13.22 | 2027-02-26 | 2027-02-24 |
| A67 | 2026-11-25 | STM 45P 2027-04-16 | 8 | Breakdown | 9.94 | 7.30 | -27% | 3.97 | 46.73 | 2027-03-25 | 2027-01-27 |
| A68 | 2026-11-25 | F 13P 2027-03-19 | 7 | Failed rally | 1.62 | 1.35 | -18% | 0.65 | 12.63 | 2027-02-26 | 2027-02-10 |
| A69 | 2026-11-25 | UPS 105C 2027-03-19 | 7 | Pullback | 10.71 | 12.10 | +9% | 4.28 | 104.89 | 2027-02-26 | 2027-01-25 |
| A70 | 2026-11-27 | BIDU 70P 2027-03-19 | 9 | Breakdown | 10.70 | 9.97 | -8% | 4.28 | 72.41 | 2027-02-26 | 2027-02-24 |
| A71 | 2026-11-27 | DKS 150C 2027-03-19 | 8 | Breakout | 23.43 | 20.15 | -17% | 9.37 | 139.75 | 2027-02-26 | none |
| A72 | 2026-11-27 | KSS 25C 2027-03-19 | 8 | Breakout | 5.42 | 5.78 | +3% | 2.17 | 23.14 | 2027-02-26 | none |
| A73 | 2026-11-27 | SLV 47P 2027-03-19 | 8 | Breakdown | 9.31 | 9.40 | +0% | 3.72 | 44.85 | 2027-02-26 | none |
| A74 | 2026-11-27 | XE 12.5P 2027-04-16 | 8 | Breakdown near low | 4.83 | 4.65 | -6% | 1.93 | 11.26 | 2027-03-25 | 2027-03-17 |
| A75 | 2026-11-27 | PHG 30C 2027-04-16 | 7 | Pullback | 2.42 | 2.08 | -16% | 0.97 | 28.61 | 2027-03-25 | 2027-02-08 |
| A76 | 2026-11-30 | XLI 172P 2027-03-19 | 8 | Failed rally | 10.29 | 10.15 | -3% | 4.11 | 174.20 | 2027-02-26 | none |
| A77 | 2026-11-30 | BCS 23P 2027-03-19 | 8 | Failed rally | 2.61 | 2.55 | -5% | 1.04 | 22.87 | 2027-02-26 | 2027-02-08 |
| A78 | 2026-11-30 | KGC 25P 2027-05-21 | 8 | Failed rally | 6.60 | 6.47 | -4% | 2.64 | 21.70 | 2027-04-30 | 2027-02-17 |
| A79 | 2026-11-30 | WMB 70P 2027-03-19 | 8 | Failed rally | 5.71 | 5.60 | -4% | 2.28 | 72.17 | 2027-02-26 | 2027-02-09 |
| A80 | 2026-11-30 | ETHA 45P 2027-03-19 | 7 | Breakdown | 10.10 | 9.97 | -2% | 4.04 | 43.95 | 2027-02-26 | none |
| A81 | 2026-11-30 | SLB 57.5P 2027-03-19 | 7 | Failed rally | 9.07 | 8.93 | -3% | 3.63 | 53.42 | 2027-02-26 | 2027-01-21 |
| A82 | 2026-11-30 | XLY 120C 2027-03-19 | 6 | Pullback | 7.21 | 7.10 | -3% | 2.88 | 112.46 | 2027-02-26 | none |
| A83 | 2026-11-30 | SBUX 105C 2027-03-19 | 6 | Pullback | 9.91 | 9.75 | -3% | 3.96 | 102.91 | 2027-02-26 | 2027-01-27 |
| A84 | 2026-11-30 | ZIM 30C 2027-03-19 | 5 | Breakout | 2.27 | 2.23 | -4% | 0.91 | 27.91 | 2027-02-26 | none |

## Last 15 closed

| Id | Contract | Score | Setup | In | Out | Return | Why |
|---|---|---|---|---|---|---|---|
| A45 | XRAY 10P 2027-04-16 | 7 | Breakdown near low | 2026-11-19 | 2026-11-30 | -38.6% | invalidation close 9.86 vs 9.79 on 11-27 (late) |
| A39 | IWM 275P 2027-02-19 | 8 | Failed rally | 2026-11-17 | 2026-11-30 | -6.5% | trailing stop (mid 11.030 <= 12.726) |
| S32 | FTNT 135P 2027-01-15 | 8 | Breakdown | 2026-11-06 | 2026-11-30 | -70.7% | invalidation close 139.48 vs 137.97 on 11-27 (late) |
| S15 | BA 175P 2026-12-18 | 7 | Breakdown near low | 2026-10-30 | 2026-11-30 | +0.1% | trailing stop (mid 8.875 <= 10.325) |
| S19 | AGNC 9P 2027-01-15 | 8 | Failed rally near low | 2026-11-02 | 2026-11-27 | +24.7% | trailing stop (mid 0.935 <= 0.976) |
| S18 | SLV 48P 2026-12-18 | 8 | Breakdown near low | 2026-11-02 | 2026-11-27 | +135.3% | trailing stop (mid 8.925 <= 8.977) |
| S5 | SLV 55P 2026-12-18 | 7 | Breakdown | 2026-10-19 | 2026-11-27 | +218.4% | time stop |
| A20 | AMZN 270C 2027-01-15 | 5 | Breakout | 2026-11-11 | 2026-11-25 | -68.5% | -60% stop |
| S16 | NVDA 220P 2026-12-18 | 9 | Breakdown | 2026-11-02 | 2026-11-23 | +195.2% | trailing stop (late): Friday 11-20 close 94.06 sets the trail at 65.84; the scan had no option prices that day, and today it opened near 54 |
| A38 | GM 85C 2027-03-19 | 6 | Pullback | 2026-11-16 | 2026-11-23 | -27.5% | invalidation close 78.71 vs 79.10 on 11-20 (late) |
| A19 | XLF 57C 2027-03-19 | 6 | Breakout | 2026-11-11 | 2026-11-23 | -47.2% | invalidation close 55.58 vs 56.13 on 11-19 (late) |
| A18 | XLV 180C 2027-03-19 | 6 | Breakout | 2026-11-11 | 2026-11-23 | -42.6% | invalidation close 177.46 vs 179.72 on 11-19 (late) |
| A16 | DAL 90C 2027-03-19 | 8 | Breakout | 2026-11-11 | 2026-11-23 | -51.5% | invalidation close 80.01 vs 81.80 on 11-20 (late) |
| A10 | NVO 40C 2027-03-19 | 6 | Breakout | 2026-11-10 | 2026-11-23 | -28.3% | invalidation close 37.82 vs 38.29 on 11-20 (late) |
| A8 | TTD 15C 2027-03-19 | 6 | Breakout | 2026-11-10 | 2026-11-23 | -44.7% | invalidation close 13.38 vs 13.44 on 11-20 (late) |

## Dropped from the test (not in any result above)

- A6 LOW270319C00230000, opened 2026-11-10, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A13 HPE270219P00060000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A15 BABA270219P00105000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
- A17 KLAR270319P00015000, opened 2026-11-11, dropped 2026-11-16: opened inside the 2 weeks before an earnings report without the pre-event test: the earnings calendar was down from 2026-11-10 to 2026-11-16, and with it the scan would have skipped this setup
