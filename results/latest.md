# Setup scan: final bars of 2026-12-10
Run 2026-12-10 22:15 ET | scanned 2,515 | passed price $5-275 and 20-day avg vol 1M+: 1,427 | setups 236 (calls 75, puts 161) | contract passes the option rules: 36 | SPY 3M -8.0%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-10): SPY 703.5 is below its 50-day average (750.09) and below its 200-day (735.26); QQQ 632.6 is below its 50-day average (690.73) and below its 200-day (685.95); VIX 26.23 (18.46 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.24% vs 3.91% three months ago (rising: tightening); 10-year 4.93% vs its 50-day average 5.05% (below: easing); dollar index 105.62 vs its 50-day average 102.91 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-10 15:59 ET to 12-10 16:15 ET; 18 of 227 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-11: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 17 with a passing contract
- Score in brackets: BABA (8), IWM (7), VALE (6), EEM (6), KWEB (6), DVN (6), USO (6), USB (5), OWL (5), SCHW (5), BKR (5), PBR (5), CVS (5), XLI (5), CPB (4), ONON (3), LYFT (3)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 36
- Calls (Score/Max): CMG (8/8), CHWY (7/7), AMPL (7/7), DBX (7/7), RBLX (7/7), CMCSA (7/7), BOX (7/7), TTWO (7/7), S (7/7), ABNB (6/6), AXGN (6/6), VKTX (6/6), MOD (6/6), AVAV (6/6), FTNT (6/6), PCOR (5/5), MGNI (5/5), UNG (5/5), HAFN (3/3)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 146 of 182 setups
- open interest under 500 (91): ACAD P (OI 113 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), ACM C (OI 204 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), ADPT C (OI 39 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), AHR C (OI 12 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), ALKS C (OI 0 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), AMLX C (OI 0 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), AMT C (OI 152), ASO P (OI 59), ASST P (OI 246 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), ATEN C (OI 256 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), AVTR P (OI 0 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), AXTA C (OI 5 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), AZN C (OI 220 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), BILL C (OI 72), BYND C (OI 401 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), CALY C (OI 23 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), CE P (OI 39 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), CHPT P (OI 3 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), CLBK P (OI 0 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), CNP C (OI 1 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), CNQ P (OI 98 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), CRBG P (OI 25), CRTO C (OI 107 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), CSGP C (OI 12 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), CVE P (OI 82 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), DNOW P (OI 0 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), DOCU C (OI 126 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), DRVN P (OI 0), EBC P (OI 0), EQNR P (OI 0 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), EVC C (OI 33 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), EWJ P (OI 193 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), EXE P (OI 469 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), EZPW P (OI 97), FTI P (OI 26), GFL P (OI 0), GLUE C (OI 333 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), GMAB C (OI 135 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), HAWK C (OI 359 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), HOG P (OI 0), HTGC P (OI 0 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), HTHT C (OI 1), IVZ P (OI 0 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), KMX P (OI 0 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), LEVI P (OI 0), LNC P (OI 1), LUV P (OI 494 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), MAMA P (OI 2), MDLN C (OI 13 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), MGA P (OI 14 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), MIR C (OI 72 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), MT P (OI 219), NABL C (OI 39 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), NAMS C (OI 2 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), NEOG P (OI 170), NESR P (OI 17), NMRK P (OI 0), OC C (OI 26), OHI C (OI 81 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), OLLI C (OI 22), +31 more in latest.json
- over the cap (39): ADBE P (cost $3,530 > cap $1,288; Feb 19 0.60-0.70 delta: cost $2,446 > cap $1,288), BAH C (OI 57, cost $2,026 > cap $1,546), BG P (OI 463, cost $2,209 > cap $1,288), CHTR C (OI 156, cost $2,311 > cap $1,546), CIEN P (OI 126, cost $8,503 > cap $1,288), DUOL C (OI 52, cost $3,336 > cap $1,546), EVRG P (OI 0, cost $4,744 > cap $1,288), EXPE P (OI 34, cost $6,661 > cap $1,288), FITB P (OI 0, cost $3,378 > cap $1,288), FIVE P (OI 0, cost $16,849 > cap $1,288), FUTU P (OI 2, cost $4,874 > cap $1,288), GWRE P (OI 3, cost $3,931 > cap $1,288), HONA C (OI 14, cost $2,724 > cap $1,546), IFF P (OI 0, cost $2,969 > cap $1,288), ILMN P (OI 0, cost $11,971 > cap $1,288), IQV P (OI 0, cost $6,968 > cap $1,288), ITT C (OI 0, cost $5,641 > cap $1,546), LDOS C (OI 15, cost $2,684 > cap $1,546), LYB P (OI 0, cost $7,531 > cap $1,288), MET P (OI 0, cost $4,943 > cap $1,288), MRK P (OI 23, cost $2,752 > cap $1,288), MSTR P (cost $2,604 > cap $1,288), NTAP P (OI 29, cost $3,688 > cap $1,288), NTES P (OI 101, cost $1,715 > cap $1,288), NTR P (OI 0, cost $2,959 > cap $1,288), OTIS P (OI 0, cost $3,362 > cap $1,288), PFG P (OI 0, cost $7,303 > cap $1,288), PRU P (OI 0, cost $6,201 > cap $1,288), PSX P (OI 38, cost $5,754 > cap $1,288), REXR P (OI 0, cost $2,087 > cap $1,288), ROST P (OI 0, cost $19,126 > cap $1,288), SHAK P (OI 3, cost $4,372 > cap $1,288), SSNC P (OI 0, cost $4,933 > cap $1,288), TRMB P (OI 1, cost $1,302 > cap $1,288), TTE P (OI 0, cost $2,484 > cap $1,288), W P (OI 0, cost $8,481 > cap $1,288), WRB P (OI 0, cost $3,005 > cap $1,288), XPO C (OI 0, cost $3,826 > cap $1,546), ZION P (OI 0, cost $3,856 > cap $1,288)
- spread over the limit (10): FULT P (OI 1, spread 128%), KT P (OI 3, spread 161%), MBGL C (OI 10, spread 77%), MWA P (OI 0, spread 109%), NAVN C (spread 40%), QGEN P (OI 0, spread 44%), SOLS C (OI 39, spread 28%), UGP P (OI 0, spread 106%), VOR C (spread 16%), WLTH P (OI 0, spread 24%)
- no strike at 0.50-0.70 delta (5): FBRT P (no strike at 0.50-0.70 delta (nearest 15P -0.41, 16P -0.41, Mar 19)), MKC C (no strike at 0.50-0.70 delta (nearest 45C +0.75, 50C +0.47, Mar 19)), OGN C (no strike at 0.50-0.70 delta (nearest 8C +0.88, 10C +0.84, Mar 19)), QDEL P (no strike at 0.50-0.70 delta (nearest 32.5P -0.38, 35P -0.38, Mar 19)), RELX C (no strike at 0.50-0.70 delta (nearest 40C +0.79, 45C +0.47, Apr 16))
- no option chain (1): EDHL C

## Puts within 5% of the 52-week low (shadow log only): 54
- AI (no strike at 0.50-0.70 delta), ARCO (open interest under 500), ARE (over the cap), AUB (spread over the limit), BAC (Mar 19 50P 5.25/5.55, OI 6,951), BBWI (open interest under 500), BFAM (no strike at 0.50-0.70 delta), BHF (no strike at 0.50-0.70 delta), BIRK (no strike at 0.50-0.70 delta), BKV (open interest under 500), BXSL (open interest under 500), CNM (open interest under 500), COF (over the cap), COGT (open interest under 500), DECK (over the cap), EMN (over the cap), ETHA (Mar 19 40P 8.60/9.30, OI 2,810), F (Mar 19 13P 1.88/1.97, OI 4,542), FFIN (spread over the limit), FHB (spread over the limit), FHN (open interest under 500), FIG (Apr 16 20P 5.00/6.00, OI 1,241), FIS (Mar 19 35P 11.60/12.40, OI 617), FLG (Mar 19 14P 4.30/5.10, OI 556), GSBD (open interest under 500), HYG (Mar 19 79P 2.24/4.10, OI 100,212), HYT (no option chain), IBIT (Mar 19 31P 5.80/6.00, OI 13,996), KEY (open interest under 500), KRE (Mar 19 68P 5.75/6.20, OI 24,807), LINE (no strike at 0.50-0.70 delta), LULU (Mar 19 100P 11.25/12.30, OI 1,847), MDU (open interest under 500), MNRO (no strike at 0.50-0.70 delta), NEA (no option chain), NMZ (no option chain), NUV (no option chain), NVG (no option chain), NZF (no option chain), OCUL (open interest under 500), ORCL (over the cap), OTF (no option chain), OZK (open interest under 500), PATH (open interest under 500), PLAB (Mar 19 22.5P 3.80/4.50, OI 640), PNC (over the cap), RF (open interest under 500), SF (over the cap), SFNC (spread over the limit), TFC (open interest under 500), UBER (Mar 19 70P 10.50/10.80, OI 7,138), UEC (open interest under 500), USA (no option chain), WHR (Mar 19 32.5P 11.50/13.10, OI 512)

## Shadow test (automatic; never orders)
- 99 open, 52 closed (average -10.2% a trade, 17 wins). Last updated 2026-12-10. Full tables: results/shadow.md
- This run made no shadow changes (run outside regular hours: exits and entries wait for regular-hours quotes).
- Calls scoring 7+ vs the random benchmark: not yet (10 of 20 closed trades scoring 7+, average -37.6%)
- Puts scoring 7+ vs the random benchmark: not yet (24 closed, average +5.1% vs benchmark -7%, gap +12.1% against 2 standard errors 57.0%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 262)
- FNB 15.54: below 20d low 15.87 but vol 1.46x
- ARCC 18.29: below 20d low 18.43 but vol 1.46x
- SWK 100.16: below 20d low 106.62 but vol 1.45x
- BLDR 53.09: below 20d low 55.03 but vol 1.45x
- VIPS 11.97: below 20d low 12.06 but vol 1.43x
- ONB 21.71: below 20d low 22.27 but vol 1.43x
- GPCR 21.71: above 20d high 20.95 but vol 1.42x
- AVEX 17.44: above 20d high 16.73 but vol 1.42x
- FE 45.57: below 20d low 46.42 but vol 1.41x
- WFC 76.81: below 20d low 78.62 but vol 1.40x
- TD 110.69: below 20d low 111.69 but vol 1.40x
- PZZA 16.88: below 20d low 17.92 but vol 1.40x
- NAC 9.37: below 20d low 9.38 but vol 1.40x
- ALKT 11.32: below 20d low 12.12 but vol 1.40x
- PDM 9.36: below 20d low 9.49 but vol 1.37x
- OLN 14.68: below 20d low 15.19 but vol 1.36x
- KVYO 21.1: below 20d low 21.23 but vol 1.36x
- DKS 130.07: below 20d low 132.25 but vol 1.36x
- ARM 152.12: below 20d low 152.20 but vol 1.36x
- VSNT 37.72: above 20d high 36.87 but vol 1.35x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-10 (left out of the ranking): 4 (BIPC, ITGR, LXFR, UTZ)
- Too little history: 25 (ACCV (only 47 bars), ACHV (only 16 bars), ADRX (only 54 bars), AES (only 1 bars), AIOK (only 44 bars), BKH (only 7 bars), CTY (only 39 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 59 bars), HYAC (only 23 bars), HZO (only 1 bars), IAM (only 40 bars), IPXG (only 1 bars), KVUE (only 1 bars), LYCA (only 34 bars), NWE (only 2 bars), OMH (only 4 bars), PCRX (only 1 bars), PSNL (only 6 bars))
- Option chains: 227 read from Public's API (market data only), 9 missing (EDHL, HYT, NEA, NMZ, NUV, NVG, NZF, OTF, USA); Cboe rate-limit retries 0; option step took 185s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 112 names needed a date, 19 looked up today (the rest reused from the last 2 days), 0 failed, 112 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 49 names checked; failed for ABNB, AMPL, AVAV, AXGN, BABA, BAC, BKR, BOX, CHWY, CMCSA, CMG, CPB, CVS, DBX, DVN
