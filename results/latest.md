# Setup scan: final bars of 2026-12-14
Run 2026-12-15 10:00 ET | scanned 2,514 | passed price $5-275 and 20-day avg vol 1M+: 1,446 | setups 310 (calls 94, puts 216) | contract passes the option rules: 17 | SPY 3M -7.9%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-14): SPY 697.43 is below its 50-day average (747.47) and below its 200-day (735.39); QQQ 631.8 is below its 50-day average (686.34) and below its 200-day (686.23); VIX 24.61 (23.26 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.26% vs 3.96% three months ago (rising: tightening); 10-year 4.86% vs its 50-day average 5.03% (below: easing); dollar index 105.92 vs its 50-day average 103.06 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-15 09:59 ET to 12-15 10:06 ET; 301 of 301 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-15: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 12 with a passing contract
- Score in brackets: CLF (8), SLB (7), BIDU (7), BABA (7), NFLX (6), XOP (6), XLE (6), USO (6), EEM (6), RUN (5), FISV (5), ONON (4)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 17
- Calls (Score/Max): RBLX (7/7), ABNB (6/6), UNG (6/6), SPCX (6/6), SHOP (6/6)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 209 of 226 setups
- spread over the limit (144): AAON C (OI 1, spread 17%), ACAD C (OI 41, spread 27%), ACGL P (OI 139, spread 39%), ACM C (OI 78, spread 29%), ADPT C (OI 49, spread 90%), AEE P (OI 23, spread 28%), AFL P (OI 331, spread 16%), AGLT C (spread 89%), ALH C (OI 7, spread 35%), ALHC P (OI 9, spread 30%), ALKS C (OI 3, spread 32%), AMPL C (OI 1, spread 33%), AMRX P (OI 8, spread 132%), AMRZ C (spread 27%), AMT C (OI 152, spread 18%), APA P (spread 13%), AR P (OI 0, spread 16%), ARQT C (OI 24, spread 55%), ARXS C (OI 0, spread 30%), ASO P (OI 110, spread 22%), ASST P (spread 11%), ATEN C (OI 264, spread 25%), AVPT C (spread 29%), AVTR P (OI 0, spread 33%), AXTA C (OI 8, spread 39%), BAH C (OI 305, spread 17%), BBNX C (OI 22, spread 80%), BFAM P (OI 4, spread 47%), BHC C (spread 71%), BHF P (OI 0, spread 40%), BIOA C (OI 20, spread 170%), BMY P (spread 17%), BSX C (spread 12%), BSY P (OI 10, spread 34%), CAG P (spread 42%), CBC P (OI 2, spread 90%), CCI C (OI 130, spread 27%), CERT P (OI 0, spread 83%), CHWY C (spread 13%), CLDX P (OI 0, spread 40%), CMCSA C (spread 20%), CNX P (OI 0, spread 23%), COGT P (OI 0, spread 14%), CPB P (spread 23%), CRBG P (OI 16, spread 24%), CRGY P (OI 130, spread 113%), CRTO C (OI 47, spread 31%), CSTM P (OI 1, spread 23%), CTRE C (OI 37, spread 46%), CVE P (spread 12%), DBX C (spread 40%), DOCU C (OI 8, spread 20%), DOX P (OI 29, spread 33%), DVN P (spread 11%), EQH P (OI 10, spread 52%), ET P (spread 41%), EVC C (OI 33, spread 108%), EVRG P (OI 41, spread 50%), EWJ P (spread 21%), EZPW P (OI 39, spread 29%), +84 more in latest.json
- over the cap (40): ADBE P (spread 10%, cost $2,942 > cap $1,288), AME P (OI 101, spread 11%, cost $2,641 > cap $1,288), APO P (spread 12%, cost $1,684 > cap $1,288), AVAV C (OI 307, spread 17%, cost $2,076 > cap $1,546), BBY P (OI 109, spread 10%, cost $1,496 > cap $1,288), CAKE P (OI 3, spread 10%, cost $2,256 > cap $1,288), CF P (OI 150, spread 15%, cost $1,621 > cap $1,288), CHKP C (OI 12, spread 10%, cost $2,556 > cap $1,546), CHTR C (OI 362, spread 9%, cost $3,261 > cap $1,546), COP P (spread 15%, cost $1,454 > cap $1,288), DG C (spread 14%, cost $1,731 > cap $1,546), DINO P (OI 77, spread 15%, cost $1,594 > cap $1,288), DLTR C (OI 133, spread 8%, cost $1,585 > cap $1,546), DUOL C (OI 11, spread 9%, cost $3,788 > cap $1,546), EXPE P (OI 50, cost $4,321 > cap $1,288), FANG P (OI 139, spread 12%, cost $2,284 > cap $1,288), FUTU P (OI 19, cost $3,063 > cap $1,288), GKOS C (OI 21, spread 8%, cost $4,998 > cap $1,546), GPC P (OI 22, spread 23%, cost $1,536 > cap $1,288), ILMN P (OI 13, cost $5,256 > cap $1,288), IQV P (OI 0, cost $4,623 > cap $1,288), LHX C (OI 0, spread 20%, cost $2,166 > cap $1,546), LSCC C (OI 79, cost $3,681 > cap $1,546), LYV C (OI 97, spread 17%, cost $1,568 > cap $1,546), MRK P (spread 13%, cost $1,736 > cap $1,288), NBIX C (OI 12, spread 15%, cost $1,988 > cap $1,546), NTRS P (OI 1, spread 12%, cost $2,071 > cap $1,288), PENG P (OI 98, spread 21%, cost $1,688 > cap $1,288), PFG P (OI 27, spread 19%, cost $1,743 > cap $1,288), PNW P (OI 0, spread 21%, cost $1,364 > cap $1,288), RMD C (OI 28, spread 9%, cost $2,601 > cap $1,546), SHAK P (OI 42, spread 12%, cost $1,314 > cap $1,288), SN C (OI 23, spread 8%, cost $3,619 > cap $1,546), TMUS P (OI 303, spread 12%, cost $2,168 > cap $1,288), TOL P (OI 194, spread 17%, cost $1,691 > cap $1,288), TWST P (OI 5, cost $5,621 > cap $1,288), UMBF P (OI 0, spread 37%, cost $1,338 > cap $1,288), VOYA P (OI 0, spread 22%, cost $1,521 > cap $1,288), W P (OI 52, spread 11%, cost $1,911 > cap $1,288), WCN P (OI 10, spread 14%, cost $1,588 > cap $1,288)
- no strike at 0.50-0.70 delta (21): AEG P (no strike at 0.50-0.70 delta (nearest 7.5P -0.34, 10P -0.81, Apr 16)), CLBK P (no strike at 0.50-0.70 delta (nearest 12.5P -0.81, 22.5P -0.82, Apr 16)), CVBF P (no strike at 0.50-0.70 delta (nearest 20P -0.50, 22.5P -0.70, Mar 19)), EPRT C (no strike at 0.50-0.70 delta (nearest 25C +0.95, 30C +0.43, Apr 16)), ESRT C (no strike at 0.50-0.70 delta (nearest 5C +0.71, Mar 19)), HAPN P (no strike at 0.50-0.70 delta (nearest 15P -0.48, 17.5P -0.76, Apr 16)), IRT C (no strike at 0.50-0.70 delta (nearest 2.5C +0.98, 15C +0.74, Apr 16)), KNTK C (no strike at 0.50-0.70 delta (nearest 55C +0.75, 60C +0.43, Mar 19)), LILAK C (no strike at 0.50-0.70 delta (nearest 5C +0.91, 7.5C +0.87, Apr 16)), MFA C (no strike at 0.50-0.70 delta (nearest 6C +0.79, 7C +0.34, Apr 16)), MKC C (no strike at 0.50-0.70 delta (nearest 45C +0.71, 50C +0.47, Mar 19)), MOD C (no strike at 0.50-0.70 delta (nearest 250C +0.71, 260C +0.36, Mar 19)), NMRK P (no strike at 0.50-0.70 delta (nearest 10P -0.38, 12.5P -0.74, Mar 19)), NTST C (no strike at 0.50-0.70 delta (nearest 17.5C +0.80, 20C +0.45, May 21)), NWSA P (no strike at 0.50-0.70 delta (nearest 25P -0.34, 30P -0.76, Apr 16)), QFIN C (no strike at 0.50-0.70 delta (nearest 5C +0.82, 7.5C +0.47, May 21)), RYTM C (no strike at 0.50-0.70 delta (nearest 125C +0.80, 130C +0.32, Mar 19)), SNN C (no strike at 0.50-0.70 delta (nearest 30C +0.71, 35C +0.41, Mar 19)), TAK C (no strike at 0.50-0.70 delta (nearest 20C +0.78, 22.5C +0.50, Apr 16)), TRTX C (no strike at 0.50-0.70 delta (nearest 6C +0.91, 7C +0.48, Apr 16)), ZGN P (no strike at 0.50-0.70 delta (nearest 12.5P -0.48, 15P -0.72, Apr 16))
- open interest under 500 (3): OWL P (OI 184 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), UBS P (OI 113 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), UL C (OI 106 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))
- no option chain (1): EDHL C

## Puts within 5% of the 52-week low (shadow log only): 84
- AIG (spread over the limit), ARCO (spread over the limit), AUB (spread over the limit), BA (over the cap), BAC (Mar 19 47P 3.95/4.15, OI 8,035), BANC (spread over the limit), BIRK (Apr 16 30P 6.00/6.40, OI 1,031), BKR (spread over the limit), BLBD (spread over the limit), CE (spread over the limit), COF (over the cap), COLB (spread over the limit), CRK (spread over the limit), CYTK (over the cap), EBC (spread over the limit), EMN (spread over the limit), F (Mar 19 13P 1.72/1.82, OI 4,493), FFIN (spread over the limit), FHB (spread over the limit), FHN (spread over the limit), FIG (Apr 16 20P 5.85/6.30, OI 1,170), FIS (spread over the limit), FLG (spread over the limit), FNB (no strike at 0.50-0.70 delta), FULT (no strike at 0.50-0.70 delta), HAL (Mar 19 30P 3.85/4.05, OI 2,883), HBAN (spread over the limit), HESM (spread over the limit), HIMS (open interest under 500), HOPE (no strike at 0.50-0.70 delta), HYG (spread over the limit), HYT (no option chain), IMNM (spread over the limit), KRE (Mar 19 66P 5.95/6.25, OI 2,863), KURA (spread over the limit), L (spread over the limit), LAND (spread over the limit), LINE (spread over the limit), LULU (Mar 19 95P 10.05/10.70, OI 1,488), MDU (spread over the limit), MGY (spread over the limit), MHD (no option chain), MUR (spread over the limit), NEA (no option chain), NMZ (no option chain), NOW (over the cap), NVG (no option chain), NZF (no option chain), OCFC (spread over the limit), OCUL (spread over the limit), OLN (spread over the limit), OMDA (spread over the limit), ORI (spread over the limit), OTEX (spread over the limit), OZK (spread over the limit), PDI (no option chain), PDO (no option chain), PLAB (spread over the limit), PLAY (spread over the limit), PNC (over the cap), PNFP (over the cap), POR (no strike at 0.50-0.70 delta), PPL (spread over the limit), PUK (spread over the limit), QDEL (no strike at 0.50-0.70 delta), RF (spread over the limit), RH (over the cap), RIO (over the cap), RITM (spread over the limit), SF (spread over the limit), SHOO (spread over the limit), SRPT (spread over the limit), TFC (spread over the limit), UBER (Mar 19 65P 7.90/8.15, OI 7,056), UGI (no strike at 0.50-0.70 delta), UNM (spread over the limit), USAR (Mar 19 6P 1.71/1.85, OI 1,452), USB (spread over the limit), VIPS (spread over the limit), VLY (spread over the limit), WAL (spread over the limit), WFC (Mar 19 80P 8.25/8.60, OI 8,730), WHR (spread over the limit), ZION (spread over the limit)

## Shadow test (automatic; never orders)
- 108 open, 61 closed (average -16.1% a trade, 18 wins). Last updated 2026-12-15. Full tables: results/shadow.md
- This run: 4 closed (ORCL +3%, MMM -42%, CRWD -65%, HAFN -57%), 8 opened (CLF P 9, FIG P 8, BIRK P 8, WFC P 7, XOP P 7, UNG C 6, FISV P 6, ONON P 5), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (14 of 20 closed trades scoring 7+, average -44.3%)
- Puts scoring 7+ vs the random benchmark: not yet (25 closed, average +5.0% vs benchmark -7%, gap +12.0% against 2 standard errors 54.7%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 272)
- MDLZ 62.98: below 20d low 64.59 but vol 1.50x
- LEN 72.88: below 20d low 75.84 but vol 1.50x
- FE 44.35: below 20d low 44.64 but vol 1.50x
- LQDA 65.99: above 20d high 64.09 but vol 1.49x
- GBDC 11.75: below 20d low 11.85 but vol 1.49x
- AJG 273.03: below 20d low 275.07 but vol 1.49x
- AAP 38.18: below 20d low 40.22 but vol 1.49x
- CC 10.77: below 20d low 10.88 but vol 1.47x
- UTI 24.86: above 20d high 22.44 but vol 1.46x
- NWBI 12.96: below 20d low 13.17 but vol 1.46x
- FNKO 7.1: above 20d high 6.91 but vol 1.44x
- ADC 73.46: above 20d high 73.32 but vol 1.43x
- WULF 8.71: below 20d low 9.24 but vol 1.41x
- SWK 98.14: below 20d low 100.16 but vol 1.41x
- IOVA 6.3: below 20d low 6.50 but vol 1.41x
- PUMP 5.63: below 20d low 5.81 but vol 1.39x
- FWRG 13.96: above 20d high 13.79 but vol 1.39x
- D 63.65: below 20d low 63.72 but vol 1.39x
- KKR 87.19: below 20d low 87.98 but vol 1.38x
- DHC 7.97: above 20d high 7.84 but vol 1.38x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-14 (left out of the ranking): 4 (BIPC, ITGR, LXFR, UTZ)
- Too little history: 26 (ACCV (only 49 bars), ACHV (only 16 bars), ADRX (only 56 bars), AES (only 1 bars), AIOK (only 46 bars), BKH (only 7 bars), CTY (only 41 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 61 bars), HYAC (only 25 bars), HZO (only 1 bars), IAM (only 42 bars), IPXG (only 1 bars), KVUE (only 1 bars), LYCA (only 36 bars), NWE (only 2 bars), OGN (only 1 bars), OMH (only 6 bars), PCRX (only 1 bars))
- Option chains: 301 read from Public's API (market data only), 9 missing (EDHL, HYT, MHD, NEA, NMZ, NVG, NZF, PDI, PDO); Cboe rate-limit retries 0; option step took 246s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 97 names needed a date, 9 looked up today (the rest reused from the last 2 days), 0 failed, 97 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 27 names checked; failed for ABNB, BABA, BAC, BIDU, BIRK, CLF, EEM, F, FIG, FISV, HAL, KRE, LULU, NFLX, ONON
