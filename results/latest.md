# Setup scan: final bars of 2026-12-17
Run 2026-12-18 10:00 ET | scanned 2,513 | passed price $5-275 and 20-day avg vol 1M+: 1,464 | setups 339 (calls 103, puts 236) | contract passes the option rules: 19 | SPY 3M -5.6%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-17): SPY 719.14 is below its 50-day average (742.93) and below its 200-day (735.65); QQQ 667.39 is below its 50-day average (679.53) and below its 200-day (686.8); VIX 20.38 (26.23 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.28% vs 3.98% three months ago (rising: tightening); 10-year 4.97% vs its 50-day average 5.01% (below: easing); dollar index 106.05 vs its 50-day average 103.3 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-18 10:02 ET to 12-18 10:07 ET; 327 of 327 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-18: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 13 with a passing contract
- Score in brackets: ASTS (8), SOFI (8), F (8), AAL (8), XLE (7), PFE (7), SLB (7), CLF (7), GME (6), DVN (6), NKE (6), NOW (5), BP (5)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 19
- Calls (Score/Max): CSCO (7/7), NCLH (7/7), SHOP (6/6), BB (5/6), SPCX (5/5), ARM (3/3)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 237 of 256 setups
- spread over the limit (172): AA P (spread 10%), ACAD C (OI 41, spread 46%), ACGL P (OI 139, spread 44%), AEE P (OI 42, spread 19%), AFL P (OI 331, spread 27%), AGLT C (spread 42%), ALC C (OI 0, spread 9%), ALKS C (OI 0, spread 42%), AMCR P (OI 54, spread 29%), AMRZ C (spread 23%), AMT C (OI 222, spread 23%), AMTM C (spread 45%), AOS P (OI 13, spread 26%), APA P (spread 9%), APLE P (OI 8, spread 47%), APTV P (OI 164, spread 19%), ARMK C (OI 59, spread 25%), ARQT C (OI 295, spread 24%), ARR P (OI 64, spread 19%), ARXS C (OI 0, spread 27%), ASST P (OI 144, spread 15%), ATEN C (spread 12%), AVAH C (OI 242, spread 33%), AVBP P (OI 132, spread 59%), BBNX C (OI 6, spread 73%), BKV P (OI 1, spread 136%), BSY P (OI 10, spread 45%), BXP C (OI 98, spread 32%), CALY C (OI 28, spread 27%), CBRE C (OI 2, spread 12%), CCI C (OI 188, spread 17%), CDNA C (OI 4, spread 25%), CE P (OI 79, spread 24%), CENX P (OI 33, spread 12%), CHYM C (OI 221, spread 14%), CMPS C (spread 18%), CNQ P (OI 71, spread 23%), CRGY P (OI 136, spread 23%), CTRI C (OI 5, spread 38%), CVBF P (OI 13, spread 87%), CVE P (spread 36%), CVI P (OI 112, spread 29%), DK P (OI 13, spread 18%), DLTR C (OI 151, spread 21%), DRS C (OI 148, spread 70%), ECHO C (spread 17%), ECVT P (OI 21, spread 42%), EEM P (spread 9%), EIX C (spread 14%), ERO P (OI 114, spread 10%), EVLV C (OI 368, spread $0.75), EXEL C (OI 0, spread 35%), EXK C (spread 14%), EXTR C (OI 15, spread 56%), FA P (OI 2, spread 59%), FBP P (OI 3, spread 95%), FDMT P (OI 0, spread 49%), FFBC P (OI 0, spread 77%), FIGS C (OI 59, spread 63%), FLNC C (spread 29%), +112 more in latest.json
- over the cap (45): ABNB C (spread 14%, cost $1,800 > cap $1,546), ACMR P (OI 5, cost $2,054 > cap $1,288), ACN P (OI 122, cost $3,926 > cap $1,288), APO P (OI 298, spread 10%, cost $1,893 > cap $1,288), BBY P (OI 110, spread 13%, cost $1,386 > cap $1,288), BG P (OI 329, spread 16%, cost $1,494 > cap $1,288), CAKE P (OI 3, spread 16%, cost $2,141 > cap $1,288), CF P (OI 150, spread 15%, cost $1,624 > cap $1,288), COP P (spread 9%, cost $1,935 > cap $1,288), CRM P (cost $2,726 > cap $1,288; Feb 19 0.60-0.70 delta: spread 10%, cost $2,022 > cap $1,288), CTAS C (OI 59, spread 39%, cost $1,746 > cap $1,546), DINO P (OI 31, spread 12%, cost $1,584 > cap $1,288), DXCM P (OI 312, spread 15%, cost $1,344 > cap $1,288), EMR P (OI 19, spread 13%, cost $1,941 > cap $1,288), FANG P (OI 139, spread 12%, cost $2,216 > cap $1,288), FLEX C (OI 353, spread 29%, cost $1,911 > cap $1,546), GKOS C (OI 99, spread 8%, cost $4,216 > cap $1,546), GPC P (OI 31, spread 22%, cost $1,418 > cap $1,288), GWRE P (OI 3, cost $3,728 > cap $1,288), ITT C (OI 38, spread 18%, cost $2,226 > cap $1,546), JKHY P (OI 5, spread 18%, cost $1,908 > cap $1,288), LDOS C (OI 21, spread 13%, cost $1,941 > cap $1,546), LSCC C (OI 83, cost $3,951 > cap $1,546), MRK P (spread 16%, cost $1,745 > cap $1,288), MS P (spread 9%, cost $2,097 > cap $1,288), ORKA C (OI 23, spread 21%, cost $2,278 > cap $1,546), PBF P (OI 269, spread 19%, cost $1,331 > cap $1,288), PFG P (OI 13, spread 22%, cost $1,294 > cap $1,288), PM P (spread 9%, cost $2,388 > cap $1,288), PPG P (OI 33, spread 25%, cost $1,351 > cap $1,288), RH P (OI 105, spread 13%, cost $1,971 > cap $1,288), RPM P (OI 17, spread 18%, cost $1,888 > cap $1,288), SN C (OI 37, cost $3,281 > cap $1,546), STLD P (spread 9%, cost $3,291 > cap $1,288), TEL P (OI 22, cost $3,711 > cap $1,288), TMUS P (OI 176, spread 12%, cost $2,286 > cap $1,288), TTAN P (OI 4, spread 13%, cost $2,026 > cap $1,288), TWLO P (OI 23, cost $5,018 > cap $1,288), UAL P (spread 10%, cost $1,864 > cap $1,288), USO P (cost $2,244 > cap $1,288; Feb 19 0.60-0.70 delta: OI 0, cost $1,397 > cap $1,288), VOYA P (OI 1, spread 26%, cost $1,536 > cap $1,288), W P (OI 370, spread 11%, cost $2,276 > cap $1,288), WCN P (OI 4, spread 35%, cost $1,361 > cap $1,288), WM P (OI 70, spread 15%, cost $1,749 > cap $1,288), XOP P (spread 9%, cost $2,012 > cap $1,288)
- no strike at 0.50-0.70 delta (17): ADIG P (no strike at 0.50-0.70 delta (nearest 12.5P -0.71, 20P -0.73, Mar 19)), AVR C (no strike at 0.50-0.70 delta (nearest 5C +0.78, 7.5C +0.50, May 21)), CFFN P (no strike at 0.50-0.70 delta (nearest 7.5P -0.50, 10P -0.79, May 21)), CLBK P (no strike at 0.50-0.70 delta (nearest 12.5P -0.83, 22.5P -0.88, Apr 16)), CRTO C (no strike at 0.50-0.70 delta (nearest 27.5C +0.28, 32.5C +0.37, Apr 16)), DFH P (no strike at 0.50-0.70 delta (nearest 7.5P -0.49, 10P -0.87, Apr 16)), KNTK C (no strike at 0.50-0.70 delta (nearest 55C +0.78, 60C +0.45, Mar 19)), LADR C (no strike at 0.50-0.70 delta (nearest 10C +0.23, May 21)), LBTYA C (no strike at 0.50-0.70 delta (nearest 10C +0.86, 12.5C +0.47, Apr 16)), MBC P (no strike at 0.50-0.70 delta (nearest 5P -0.39, 7.5P -0.83, Apr 16)), NWSA P (no strike at 0.50-0.70 delta (nearest 30P -0.83, 40P -0.81, Apr 16)), RYTM C (no strike at 0.50-0.70 delta (nearest 120C +0.94, 125C +0.85, Mar 19)), SHO P (no strike at 0.50-0.70 delta (nearest 12.5P -0.45, 15P -0.74, Mar 19)), SVC P (no strike at 0.50-0.70 delta (nearest 12.5P -0.78, 15P -0.72, Mar 19)), SWIM C (no strike at 0.50-0.70 delta (nearest 7.5C +0.75, 10C +0.48, May 21)), TRTX C (no strike at 0.50-0.70 delta (nearest 7C +0.48, Apr 16)), UE P (no strike at 0.50-0.70 delta (nearest 20P -0.46, 22.5P -0.76, Mar 19))
- open interest under 500 (2): CNC P (OI 228), TTE P (OI 5)
- no option chain (1): IRDM C

## Puts within 5% of the 52-week low (shadow log only): 83
- ACI (spread over the limit), AGNC (spread over the limit), AIG (spread over the limit), AR (spread over the limit), ARCC (spread over the limit), AUB (spread over the limit), BA (over the cap), BABA (Mar 19 90P 11.35/11.65, OI 12,902), BANC (spread over the limit), BBT (spread over the limit), BHF (spread over the limit), BKNG (over the cap), BLDR (spread over the limit), BMY (spread over the limit), BUSE (no strike at 0.50-0.70 delta), CAG (spread over the limit), CNX (spread over the limit), COLB (spread over the limit), CRK (spread over the limit), DX (spread over the limit), EBC (spread over the limit), EMN (spread over the limit), EQT (Mar 19 47.5P 3.55/3.75, OI 2,484), ETD (spread over the limit), FFIN (no strike at 0.50-0.70 delta), FHB (spread over the limit), FHN (spread over the limit), FIBK (spread over the limit), FNB (spread over the limit), FSK (spread over the limit), FULT (spread over the limit), GBCI (no strike at 0.50-0.70 delta), GBDC (spread over the limit), GOF (no option chain), HBAN (spread over the limit), HESM (spread over the limit), HOMB (no strike at 0.50-0.70 delta), HOPE (no strike at 0.50-0.70 delta), HRL (spread over the limit), HSBC (Mar 19 80P 7.30/7.90, OI 834), HUBS (over the cap), JFR (no option chain), KBH (spread over the limit), KRE (Mar 19 65P 5.00/5.30, OI 20,510), L (spread over the limit), LEN (Mar 19 75P 11.90/12.70, OI 1,285), LVS (Mar 19 40P 5.50/5.90, OI 689), MC (spread over the limit), MDU (spread over the limit), MGY (spread over the limit), MHD (no option chain), MLI (spread over the limit), MUC (no option chain), MUR (spread over the limit), NAC (no option chain), NAD (no option chain), NEA (no option chain), NVG (no option chain), NZF (no option chain), OCFC (spread over the limit), ORI (spread over the limit), OZK (spread over the limit), PB (spread over the limit), PDI (no option chain), PDO (no option chain), PFLT (spread over the limit), PFS (spread over the limit), PNC (over the cap), PNFP (over the cap), POR (no strike at 0.50-0.70 delta), PUK (spread over the limit), PWP (no strike at 0.50-0.70 delta), SAN (spread over the limit), STEP (spread over the limit), UBER (Mar 19 65P 7.60/7.80, OI 7,118), UGI (spread over the limit), USB (spread over the limit), VALE (Mar 19 10P 1.05/1.11, OI 11,925), WAL (spread over the limit), WB (spread over the limit), WRBY (spread over the limit), WU (spread over the limit), ZION (spread over the limit)

## Shadow test (automatic; never orders)
- 117 open, 70 closed (average -17.7% a trade, 20 wins). Last updated 2026-12-18. Full tables: results/shadow.md
- This run: 3 closed (XLK -6%, IWM -2%, KO -43%), 6 opened (AAL P 9, SOFI P 9, CSCO C 7, NKE P 7, BB C 5, ARM C 3), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (18 of 20 closed trades scoring 7+, average -41.9%)
- Puts scoring 7+ vs the random benchmark: not yet (28 closed, average +4.7% vs benchmark -7%, gap +11.7% against 2 standard errors 48.8%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 136)
- CMG 34.59: below 20d low 35.46 but vol 1.49x
- SYRE 110.52: above 20d high 106.38 but vol 1.47x
- QMCO 18.71: above 20d high 15.94 but vol 1.46x
- ESRT 5.56: above 20d high 5.55 but vol 1.45x
- CURB 29.8: above 20d high 29.56 but vol 1.45x
- ATAT 37.37: below 20d low 37.96 but vol 1.45x
- ALGM 34.59: above 20d high 33.57 but vol 1.45x
- KMB 102.29: below 20d low 102.38 but vol 1.43x
- AVEX 17.49: above 20d high 17.44 but vol 1.42x
- MRVI 8.07: above 20d high 7.65 but vol 1.41x
- JAN 36.09: above 20d high 35.40 but vol 1.41x
- DOCN 83.75: above 20d high 83.71 but vol 1.41x
- STZ 135.74: below 20d low 137.33 but vol 1.40x
- BFLY 6.33: above 20d high 6.27 but vol 1.40x
- NUV 8.0: below 20d low 8.01 but vol 1.38x
- GPCR 22.0: above 20d high 21.71 but vol 1.38x
- GPRE 13.38: above 20d high 12.44 but vol 1.37x
- RMBS 95.55: above 20d high 87.92 but vol 1.35x
- COLD 14.84: below 20d low 14.90 but vol 1.32x
- MXL 54.82: above 20d high 51.27 but vol 1.31x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-17 (left out of the ranking): 3 (BIPC, LXFR, UTZ)
- Too little history: 27 (ACCV (only 52 bars), ACHV (only 16 bars), ADRX (only 59 bars), AES (only 1 bars), AIOK (only 49 bars), BKH (only 7 bars), CTY (only 44 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 64 bars), HYAC (only 28 bars), HZO (only 1 bars), IAM (only 45 bars), IPXG (only 1 bars), ITGR (only 1 bars), KVUE (only 1 bars), LYCA (only 39 bars), NWE (only 1 bars), OGN (only 1 bars), OMH (only 9 bars))
- Option chains: 327 read from Public's API (market data only), 12 missing (GOF, IRDM, JFR, MHD, MUC, NAC, NAD, NEA, NVG, NZF, PDI, PDO); Cboe rate-limit retries 0; option step took 234s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 104 names needed a date, 9 looked up today (the rest reused from the last 2 days), 0 failed, 104 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 27 names checked; failed for AAL, ARM, ASTS, BABA, BB, BP, CLF, CSCO, DVN, EQT, F, GME, HSBC, KRE, LEN
