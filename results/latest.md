# Setup scan: final bars of 2026-12-11
Run 2026-12-14 10:00 ET | scanned 2,514 | passed price $5-275 and 20-day avg vol 1M+: 1,426 | setups 331 (calls 99, puts 232) | contract passes the option rules: 17 | SPY 3M -7.3%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-11): SPY 705.29 is below its 50-day average (748.92) and below its 200-day (735.34); QQQ 640.57 is below its 50-day average (688.7) and below its 200-day (686.11); VIX 23.25 (21.67 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.24% vs 3.93% three months ago (rising: tightening); 10-year 4.88% vs its 50-day average 5.04% (below: easing); dollar index 105.51 vs its 50-day average 102.98 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-14 10:03 ET to 12-14 10:07 ET; 325 of 325 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-14: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 11 with a passing contract
- Score in brackets: SLB (8), USO (7), IWM (7), DVN (7), F (7), XLE (6), STM (6), ET (5), RUN (5), GME (5), LULU (5)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 17
- Calls (Score/Max): CHWY (7/7), VKTX (7/7), TTWO (7/7), SPCX (7/7), SHOP (6/6), NVO (5/5)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 232 of 249 setups
- spread over the limit (175): AA P (spread 13%), ACAD P (OI 27, spread 33%), ACGL P (OI 139, spread 45%), ADNT P (OI 103, spread 71%), ADPT C (OI 49, spread 88%), AEE P (OI 41, spread 14%), AGLT C (spread 36%), ALH C (OI 7, spread 67%), ALHC P (OI 101, spread 43%), ALK C (OI 32, spread 13%), ALKS C (OI 1, spread 36%), AMLX C (OI 9, spread 71%), AMPL C (spread 20%), AMRX P (OI 8, spread 134%), AMRZ C (spread 22%), APA P (spread 10%), AR P (OI 7, spread 11%), AROC P (OI 7, spread 24%), ARQT C (OI 24, spread 86%), ARXS C (OI 0, spread 34%), AS C (OI 30, spread 15%), ASO P (OI 110, spread 22%), ASST P (OI 370, spread 12%), ATEN C (OI 264, spread 33%), AVPT C (spread 20%), AVTR P (OI 0, spread 34%), AXTA C (OI 5, spread 89%), BAH C (OI 305, spread 17%), BBNX C (OI 22, spread 99%), BIDU P (spread 14%), BILL C (OI 72, spread 195%), BN C (OI 79, spread 57%), BSX C (spread 10%), BWA P (OI 14, spread 24%), BXP C (OI 58, spread 42%), CCI C (OI 128, spread 18%), CHPT P (OI 0, spread 17%), CHYM C (OI 218, spread 20%), CMCSA C (spread 11%), CMG C (spread 8%), CNX P (OI 0, spread 24%), COMP C (OI 72, spread 34%), COO C (OI 91, spread 37%), CPB P (OI 121, spread 22%), CRBG P (OI 0, spread 31%), CRGY P (OI 135, spread 31%), CRTO C (OI 47, spread 30%), CSGP C (OI 393, spread 20%), CSTM P (OI 13, spread 37%), CVE P (OI 81, spread 30%), DBX C (spread 35%), DD C (OI 20, spread 27%), DG C (OI 60, spread 17%), DLTR C (OI 151, spread 10%), DOCU C (spread 22%), DOX P (OI 29, spread 32%), DRVN P (OI 160, spread 57%), EEM P (spread 35%), EPD P (OI 96, spread 34%), EQH P (OI 0, spread 51%), +115 more in latest.json
- over the cap (42): ADBE P (spread 13%, cost $3,037 > cap $1,288), AME P (OI 101, spread 13%, cost $2,484 > cap $1,288), APO P (OI 417, spread 13%, cost $1,834 > cap $1,288), AVAV C (OI 250, spread 19%, cost $2,821 > cap $1,546), CBRE C (OI 2, spread 23%, cost $1,556 > cap $1,546), CF P (OI 93, spread 11%, cost $1,986 > cap $1,288), CHTR C (OI 361, spread 9%, cost $3,231 > cap $1,546), COCO P (OI 11, spread 21%, cost $1,296 > cap $1,288), COP P (OI 273, spread 14%, cost $1,508 > cap $1,288), DINO P (OI 32, spread 13%, cost $1,941 > cap $1,288), FANG P (OI 26, spread 9%, cost $2,644 > cap $1,288), FIVE P (OI 304, spread 8%, cost $4,561 > cap $1,288), FUTU P (OI 19, spread 12%, cost $2,942 > cap $1,288), GPC P (OI 0, spread 21%, cost $1,686 > cap $1,288), GWRE P (OI 3, spread 8%, cost $3,806 > cap $1,288), HNGE C (OI 26, spread 12%, cost $2,041 > cap $1,546), IQV P (OI 0, cost $5,289 > cap $1,288), ITT C (OI 10, spread 13%, cost $2,794 > cap $1,546), JCI P (OI 23, spread 12%, cost $1,991 > cap $1,288), LDOS C (OI 21, spread 12%, cost $2,208 > cap $1,546), LSCC C (OI 21, spread 9%, cost $3,144 > cap $1,546), LYV C (OI 74, spread 17%, cost $2,001 > cap $1,546), MRK P (spread 11%, cost $1,671 > cap $1,288), NBIX C (OI 275, spread 23%, cost $1,729 > cap $1,546), NTRS P (OI 1, spread 15%, cost $1,873 > cap $1,288), OC C (OI 84, spread 17%, cost $2,114 > cap $1,546), ORKA P (OI 1, spread 8%, cost $4,148 > cap $1,288), PENG P (OI 24, spread 12%, cost $2,044 > cap $1,288), PFG P (OI 13, spread 18%, cost $1,746 > cap $1,288), ROST P (spread 8%, cost $2,314 > cap $1,288), SCCO P (spread 12%, cost $2,858 > cap $1,288), SN C (OI 23, spread 9%, cost $3,621 > cap $1,546), TMUS P (OI 303, spread 9%, cost $2,018 > cap $1,288), TOL P (OI 14, spread 15%, cost $1,756 > cap $1,288), TWLO P (OI 22, cost $4,628 > cap $1,288), TWST P (OI 0, cost $6,511 > cap $1,288), UAL C (OI 302, spread 14%, cost $1,630 > cap $1,546), VOYA P (OI 0, spread 24%, cost $1,421 > cap $1,288), W P (OI 84, spread 9%, cost $2,254 > cap $1,288), WCN P (OI 10, spread 20%, cost $1,518 > cap $1,288), XLK P (spread 8%, cost $2,147 > cap $1,288), XOP P (spread 9%, cost $2,057 > cap $1,288)
- no strike at 0.50-0.70 delta (12): AEG P (no strike at 0.50-0.70 delta (nearest 10P -0.79, 12.5P -0.85, Apr 16)), CLBK P (no strike at 0.50-0.70 delta (nearest 12.5P -0.79, 15P -0.81, Apr 16)), EBC P (no strike at 0.50-0.70 delta (nearest 20P -0.48, 22.5P -0.70, May 21)), LION C (no strike at 0.50-0.70 delta (nearest 12C +0.72, 15C +0.45, Mar 19)), MFA C (no strike at 0.50-0.70 delta (nearest 6C +0.90, 7C +0.43, Apr 16)), MKC C (no strike at 0.50-0.70 delta (nearest 45C +0.71, 50C +0.48, Mar 19)), NWSA P (no strike at 0.50-0.70 delta (nearest 25P -0.34, 30P -0.79, Apr 16)), OMDA P (no strike at 0.50-0.70 delta (nearest 12.5P -0.50, 15P -0.74, Mar 19)), QDEL P (no strike at 0.50-0.70 delta (nearest 7.5P -0.36, 10P -0.74, Mar 19)), QFIN C (no strike at 0.50-0.70 delta (nearest 5C +0.79, 7.5C +0.43, May 21)), UGP P (no strike at 0.50-0.70 delta (nearest 7.5P -0.74, 15P -0.82, May 21)), ZGN P (no strike at 0.50-0.70 delta (nearest 12.5P -0.44, 25P -0.89, Apr 16))
- open interest under 500 (2): MT P (OI 437 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), UBS P (OI 113 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))
- no option chain (1): EDHL C

## Puts within 5% of the 52-week low (shadow log only): 82
- AIG (spread over the limit), APTV (spread over the limit), ARE (spread over the limit), AUB (spread over the limit), BAC (Mar 19 50P 5.10/5.45, OI 6,979), BANC (no strike at 0.50-0.70 delta), BBWI (spread over the limit), BFAM (spread over the limit), BHF (spread over the limit), BIRK (spread over the limit), BKR (spread over the limit), BKV (spread over the limit), BLBD (spread over the limit), BXSL (spread over the limit), CE (spread over the limit), CEG (over the cap), CNM (spread over the limit), COF (over the cap), COGT (spread over the limit), COLB (spread over the limit), CRK (spread over the limit), CYTK (over the cap), DECK (spread over the limit), EFC (spread over the limit), EMN (spread over the limit), ETHA (Mar 19 40P 8.60/9.10, OI 2,810), FFIN (no strike at 0.50-0.70 delta), FHB (no strike at 0.50-0.70 delta), FHN (spread over the limit), FIG (spread over the limit), FIS (Mar 19 25P 3.30/3.50, OI 1,499), FLG (spread over the limit), FNB (spread over the limit), HAL (spread over the limit), HBAN (spread over the limit), HESM (spread over the limit), HYG (spread over the limit), HYT (no option chain), IBIT (Mar 19 31P 5.75/6.00, OI 13,816), KEY (spread over the limit), KRE (Mar 19 68P 6.25/6.65, OI 24,729), LAND (spread over the limit), LINE (spread over the limit), MDU (spread over the limit), MGY (spread over the limit), MHD (no option chain), MUR (spread over the limit), NMZ (no option chain), NOW (over the cap), OCFC (spread over the limit), OCUL (no strike at 0.50-0.70 delta), OLN (spread over the limit), ORA (over the cap), ORI (spread over the limit), OTF (no option chain), OZK (spread over the limit), PATH (spread over the limit), PDO (no option chain), PLAB (spread over the limit), PLAY (spread over the limit), PNC (over the cap), PNFP (over the cap), POR (no strike at 0.50-0.70 delta), PPL (spread over the limit), PUK (no strike at 0.50-0.70 delta), PWP (spread over the limit), RF (spread over the limit), RH (over the cap), RITM (spread over the limit), SF (spread over the limit), SFNC (spread over the limit), SHOO (spread over the limit), TFC (spread over the limit), TTI (spread over the limit), UBER (Mar 19 67.5P 8.00/8.20, OI 3,507), UEC (May 21 8P 2.88/3.10, OI 908), UGI (spread over the limit), UNM (spread over the limit), USB (spread over the limit), WAL (spread over the limit), WHR (spread over the limit), WU (spread over the limit)

## Shadow test (automatic; never orders)
- 104 open, 57 closed (average -14.4% a trade, 17 wins). Last updated 2026-12-14. Full tables: results/shadow.md
- This run: 5 closed (KSS -65%, PHG -50%, SBUX -42%, COP -61%, NEE -68%), 10 opened (USO P 8, UEC P 8, CHWY C 7, FIS P 7, VKTX C 7, SPCX C 7, BAC P 6, ET P 6, SHOP C 6, GME P 6), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (14 of 20 closed trades scoring 7+, average -44.3%)
- Puts scoring 7+ vs the random benchmark: not yet (24 closed, average +5.1% vs benchmark -7%, gap +12.1% against 2 standard errors 57.0%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 192)
- VNOM 38.93: below 20d low 39.37 but vol 1.48x
- TTE 81.84: below 20d low 84.23 but vol 1.48x
- DOW 25.61: below 20d low 27.01 but vol 1.48x
- SHEL 92.55: below 20d low 92.91 but vol 1.46x
- PBF 56.3: below 20d low 56.33 but vol 1.46x
- HIG 126.02: below 20d low 130.17 but vol 1.46x
- CVNA 77.97: above 20d high 77.50 but vol 1.46x
- WULF 9.24: below 20d low 9.85 but vol 1.45x
- CFG 54.75: below 20d low 55.73 but vol 1.45x
- BP 41.78: below 20d low 42.43 but vol 1.45x
- ALL 251.04: below 20d low 260.53 but vol 1.45x
- BEN 31.72: below 20d low 32.04 but vol 1.44x
- ADM 61.86: below 20d low 63.06 but vol 1.43x
- PEG 71.92: below 20d low 73.70 but vol 1.41x
- PBR 15.56: below 20d low 15.67 but vol 1.41x
- GRND 17.13: above 20d high 16.27 but vol 1.41x
- CL 96.65: below 20d low 96.88 but vol 1.41x
- PDD 91.52: above 20d high 89.15 but vol 1.40x
- LBTYA 11.58: above 20d high 11.35 but vol 1.40x
- FTI 58.0: below 20d low 58.57 but vol 1.40x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-11 (left out of the ranking): 4 (BIPC, ITGR, LXFR, UTZ)
- Too little history: 26 (ACCV (only 48 bars), ACHV (only 16 bars), ADRX (only 55 bars), AES (only 1 bars), AIOK (only 45 bars), BKH (only 7 bars), CTY (only 40 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 60 bars), HYAC (only 24 bars), HZO (only 1 bars), IAM (only 41 bars), IPXG (only 1 bars), KVUE (only 1 bars), LYCA (only 35 bars), NWE (only 2 bars), OGN (only 1 bars), OMH (only 5 bars), PCRX (only 1 bars))
- Option chains: 325 read from Public's API (market data only), 6 missing (EDHL, HYT, MHD, NMZ, OTF, PDO); Cboe rate-limit retries 0; option step took 336s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 96 names needed a date, 96 looked up today (the rest reused from the last 2 days), 0 failed, 96 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 24 names checked; failed for BAC, CHWY, DVN, ET, ETHA, F, FIS, GME, IBIT, IWM, KRE, LULU, NVO, RUN, SHOP
