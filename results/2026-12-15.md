# Setup scan: final bars of 2026-12-15
Run 2026-12-16 10:00 ET | scanned 2,514 | passed price $5-275 and 20-day avg vol 1M+: 1,454 | setups 334 (calls 83, puts 251) | contract passes the option rules: 13 | SPY 3M -8.7%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-15): SPY 688.57 is below its 50-day average (745.75) and below its 200-day (735.4); QQQ 626.53 is below its 50-day average (683.75) and below its 200-day (686.33); VIX 25.4 (21.83 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.27% vs 3.97% three months ago (rising: tightening); 10-year 4.84% vs its 50-day average 5.02% (below: easing); dollar index 105.72 vs its 50-day average 103.13 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-16 09:58 ET to 12-16 10:06 ET; 324 of 324 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-16: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 10 with a passing contract
- Score in brackets: ASST (8), SLB (7), XLE (6), DVN (6), USO (6), PFE (5), BP (5), GME (5), ONON (4), XLF (3)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 13
- Calls (Score/Max): BB (7/7), SPCX (6/6), UNG (5/5)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 210 of 223 setups
- spread over the limit (154): ABSI P (OI 0, spread 24%), ABX P (OI 106, spread 36%), ACAD C (OI 41, spread 64%), ACGL P (OI 139, spread 32%), ADIG P (OI 68, spread 104%), ADPT C (OI 49, spread 78%), AEE P (OI 43, spread 15%), AFL P (OI 331, spread 25%), AGLT C (spread 41%), ALHC P (OI 101, spread 39%), ALKS C (OI 4, spread 41%), AMRX P (OI 8, spread 114%), AMRZ C (spread 21%), AMT C (OI 152, spread 15%), APA P (OI 259, spread 12%), APLE P (OI 8, spread 32%), ARQT C (OI 26, spread 24%), ARXS C (OI 0, spread 35%), AVPT C (spread 14%), AVTR P (OI 0, spread 35%), BBNX C (OI 6, spread 77%), BHF P (OI 30, spread 31%), BIOA C (OI 20, spread 170%), BMRN C (OI 66, spread 47%), BSY P (OI 10, spread 19%), BYND C (OI 39, spread 71%), CALY C (OI 7, spread 23%), CBC P (OI 2, spread 86%), CCI C (OI 130, spread 23%), CERT P (OI 0, spread 75%), CHWY C (spread 13%), CIM P (OI 100, spread 40%), CLDX P (OI 1, spread 73%), CLF P (spread 19%), CMCSA C (spread 14%), CNQ P (OI 94, spread 20%), CRBG P (OI 17, spread 23%), CRGY P (OI 135, spread 33%), CSTM P (OI 0, spread 19%), CVBF P (OI 13, spread 156%), CVE P (spread 21%), CVI P (OI 11, spread 32%), D P (spread 21%), DG C (spread 18%), EIX C (spread 15%), EMBC C (OI 108, spread 43%), EQH P (OI 0, spread 50%), EVC C (OI 33, spread 72%), EVRG P (OI 46, spread 62%), EXTR C (spread 57%), FBP P (OI 3, spread 84%), FER C (OI 250, spread 22%), FIGS C (OI 193, spread 46%), FISV P (spread 11%), FSK P (OI 31, spread 10%), FTI P (OI 26, spread 15%), GEO C (OI 34, spread 19%), GFL P (OI 179, spread 29%), GLBE P (OI 3, spread 24%), GMED C (OI 11, spread 37%), +94 more in latest.json
- over the cap (35): ANF C (OI 40, spread 9%, cost $2,734 > cap $1,546), APO P (spread 17%, cost $1,491 > cap $1,288), AVAV C (OI 62, spread 15%, cost $2,714 > cap $1,546), BBY P (OI 110, spread 14%, cost $1,656 > cap $1,288), CAKE P (OI 3, spread 12%, cost $2,498 > cap $1,288), CEG P (cost $4,481 > cap $1,288; Feb 19 0.60-0.70 delta: OI 252, cost $4,101 > cap $1,288), CF P (OI 150, spread 12%, cost $1,751 > cap $1,288), CHKP C (OI 12, spread 11%, cost $2,536 > cap $1,546), COP P (spread 10%, cost $1,544 > cap $1,288), CYTK P (OI 10, spread 20%, cost $1,861 > cap $1,288), DINO P (spread 19%, cost $1,331 > cap $1,288), DUOL C (OI 11, spread 9%, cost $3,661 > cap $1,546), FANG P (OI 120, spread 10%, cost $2,131 > cap $1,288), FUTU P (OI 148, spread 8%, cost $2,265 > cap $1,288), GKOS C (OI 20, cost $4,924 > cap $1,546), GWRE P (OI 12, spread 8%, cost $3,569 > cap $1,288), HONA C (OI 122, spread 15%, cost $2,261 > cap $1,546), HSIC P (OI 1, spread 30%, cost $1,308 > cap $1,288), IQV P (OI 0, cost $5,708 > cap $1,288), JBL P (OI 8, cost $5,196 > cap $1,288), LDOS C (OI 15, spread 14%, cost $1,956 > cap $1,546), LSCC C (OI 22, spread 8%, cost $3,648 > cap $1,546), MRK P (spread 12%, cost $1,465 > cap $1,288), NTAP P (OI 27, cost $3,348 > cap $1,288), NTRS P (OI 6, spread 15%, cost $1,546 > cap $1,288), PENG P (OI 98, spread 16%, cost $1,561 > cap $1,288), PRU P (OI 452, spread 18%, cost $1,431 > cap $1,288), RBRK P (OI 5, cost $4,701 > cap $1,288), SHAK P (OI 42, cost $1,404 > cap $1,288), SHOP C (spread 8%, cost $3,088 > cap $1,546), SN C (OI 56, spread 9%, cost $3,791 > cap $1,546), TMUS P (spread 9%, cost $1,968 > cap $1,288), VRSK C (OI 7, spread 14%, cost $2,243 > cap $1,546), WCN P (OI 10, spread 14%, cost $1,741 > cap $1,288), XOP P (OI 467, cost $1,638 > cap $1,288)
- no strike at 0.50-0.70 delta (16): AEG P (no strike at 0.50-0.70 delta (nearest 7.5P -0.35, 10P -0.83, Apr 16)), CLBK P (no strike at 0.50-0.70 delta (nearest 12.5P -0.78, 15P -0.83, Apr 16)), CRTO C (no strike at 0.50-0.70 delta (nearest 30C +0.44, 32.5C +0.42, Apr 16)), ECVT P (no strike at 0.50-0.70 delta (nearest 10P -0.48, 12.5P -0.86, Mar 19)), LION P (no strike at 0.50-0.70 delta (nearest 12P -0.37, 25P -0.91, Mar 19)), NMRK P (no strike at 0.50-0.70 delta (nearest 10P -0.41, 12.5P -0.74, Mar 19)), NTST C (no strike at 0.50-0.70 delta (nearest 7.5C +0.96, 20C +0.40, May 21)), NWSA P (no strike at 0.50-0.70 delta (nearest 25P -0.40, 30P -0.77, Apr 16)), PERI C (no strike at 0.50-0.70 delta (nearest 5C +0.93, 7.5C +0.87, Apr 16)), RDY C (no strike at 0.50-0.70 delta (nearest 7.5C +0.98, 10C +0.96, Mar 19)), REXR P (no strike at 0.50-0.70 delta (nearest 35P -0.46, 40P -0.78, Mar 19)), RYTM C (no strike at 0.50-0.70 delta (nearest 110C +0.97, 130C +0.36, Mar 19)), SNN C (no strike at 0.50-0.70 delta (nearest 22.5C +0.93, 30C +0.70, Mar 19)), SWIM C (no strike at 0.50-0.70 delta (nearest 7.5C +0.74, 10C +0.47, May 21)), UGP P (no strike at 0.50-0.70 delta (nearest 7.5P -0.77, 15P -0.84, May 21)), WT P (no strike at 0.50-0.70 delta (nearest 17.5P -0.44, 20P -0.71, Mar 19))
- open interest under 500 (4): CPB P (OI 296), RUN P (OI 286 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), TTE P (OI 33), UBS P (OI 114 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))
- other (1): UE P (no IV/delta for the Mar 19 quotes)

## Puts within 5% of the 52-week low (shadow log only): 111
- ACI (spread over the limit), ADBE (over the cap), AGNC (Mar 19 9P 1.51/1.61, OI 4,319), AIG (spread over the limit), AR (spread over the limit), ARCC (spread over the limit), ARCO (spread over the limit), AUB (spread over the limit), BA (over the cap), BAC (spread over the limit), BANC (spread over the limit), BCS (spread over the limit), BFAM (spread over the limit), BIRK (spread over the limit), BKNG (over the cap), BKR (no strike at 0.50-0.70 delta), BLDR (spread over the limit), BMY (spread over the limit), BXSL (spread over the limit), CAG (spread over the limit), CE (spread over the limit), CENX (spread over the limit), CNX (spread over the limit), COF (over the cap), COLB (spread over the limit), CRK (spread over the limit), DX (spread over the limit), EBC (spread over the limit), EFC (spread over the limit), EMN (spread over the limit), EQT (spread over the limit), EXE (spread over the limit), F (Mar 19 13P 1.80/1.92, OI 4,499), FFIN (no strike at 0.50-0.70 delta), FHB (spread over the limit), FHN (spread over the limit), FIG (spread over the limit), FIS (spread over the limit), FITB (no strike at 0.50-0.70 delta), FLG (spread over the limit), FNB (no strike at 0.50-0.70 delta), FULT (spread over the limit), GBDC (spread over the limit), GIL (spread over the limit), GOF (no option chain), HAL (spread over the limit), HBAN (spread over the limit), HESM (spread over the limit), HIMS (open interest under 500), HOMB (no strike at 0.50-0.70 delta), HOPE (no strike at 0.50-0.70 delta), HSBC (over the cap), HUBS (over the cap), HYG (spread over the limit), HYT (no option chain), IMNM (spread over the limit), JFR (no option chain), KRE (Mar 19 65P 6.20/6.40, OI 20,902), L (spread over the limit), LEN (Mar 19 75P 8.90/9.50, OI 1,305), LINE (spread over the limit), LULU (over the cap), MDU (no strike at 0.50-0.70 delta), MGY (spread over the limit), MHD (no option chain), MUR (spread over the limit), MWA (spread over the limit), NEA (no option chain), NFLX (Mar 19 67.5P 10.10/10.25, OI 7,918), NMZ (no option chain), NOW (Feb 19 80P 10.40/10.90, OI 3,703), NUV (no option chain), NZF (no option chain), OBDC (no strike at 0.50-0.70 delta), OCFC (spread over the limit), OLN (spread over the limit), OMDA (spread over the limit), ORI (spread over the limit), OTEX (spread over the limit), OZK (spread over the limit), PDI (no option chain), PDO (no option chain), PFLT (spread over the limit), PLAB (Mar 19 22.5P 4.10/4.40, OI 640), PNC (over the cap), PNFP (over the cap), POR (spread over the limit), PPL (spread over the limit), PUK (spread over the limit), PWP (no strike at 0.50-0.70 delta), RF (spread over the limit), RH (over the cap), SAN (spread over the limit), SCI (spread over the limit), SF (spread over the limit), SHOO (spread over the limit), SRPT (spread over the limit), TFC (spread over the limit), UBER (Mar 19 62.5P 7.95/8.15, OI 5,343), UGI (spread over the limit), UNM (spread over the limit), USB (spread over the limit), VLY (spread over the limit), WAL (spread over the limit), WB (spread over the limit), WFC (Mar 19 80P 8.35/8.80, OI 8,733), WHR (open interest under 500), WRBY (spread over the limit), WU (spread over the limit), XPRO (no strike at 0.50-0.70 delta), ZION (spread over the limit)

## Shadow test (automatic; never orders)
- 108 open, 66 closed (average -18.2% a trade, 19 wins). Last updated 2026-12-16. Full tables: results/shadow.md
- This run: 5 closed (TTWO -70%, DIS +19%, TGT -61%, PYPL -69%, CMG -41%), 5 opened (PLAB P 8, NOW P 7, AGNC P 6, PFE P 6, XLF P 4), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (17 of 20 closed trades scoring 7+, average -41.8%)
- Puts scoring 7+ vs the random benchmark: not yet (25 closed, average +5.0% vs benchmark -7%, gap +12.0% against 2 standard errors 54.7%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 357)
- MO 73.63: below 20d low 73.80 but vol 1.50x
- ITW 266.65: below 20d low 271.08 but vol 1.50x
- CFG 52.76: below 20d low 53.77 but vol 1.50x
- FLS 76.67: below 20d low 76.72 but vol 1.49x
- AOS 60.91: below 20d low 63.24 but vol 1.49x
- USA 5.37: below 20d low 5.40 but vol 1.47x
- PZZA 15.75: below 20d low 16.88 but vol 1.46x
- KEY 17.35: below 20d low 17.59 but vol 1.46x
- EXPE 228.86: below 20d low 234.96 but vol 1.45x
- CMS 68.49: below 20d low 69.19 but vol 1.45x
- BEN 29.91: below 20d low 30.45 but vol 1.45x
- RYN 19.16: below 20d low 19.50 but vol 1.44x
- FBIN 44.66: below 20d low 46.45 but vol 1.44x
- TROW 92.29: below 20d low 94.91 but vol 1.43x
- NAD 9.64: below 20d low 9.85 but vol 1.43x
- LYB 46.42: below 20d low 46.69 but vol 1.43x
- HAPN 14.06: below 20d low 14.11 but vol 1.43x
- CURB 29.56: above 20d high 29.43 but vol 1.43x
- ASO 56.98: below 20d low 58.06 but vol 1.43x
- KBH 40.88: below 20d low 41.69 but vol 1.42x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-15 (left out of the ranking): 4 (BIPC, ITGR, LXFR, UTZ)
- Too little history: 26 (ACCV (only 50 bars), ACHV (only 16 bars), ADRX (only 57 bars), AES (only 1 bars), AIOK (only 47 bars), BKH (only 7 bars), CTY (only 42 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 62 bars), HYAC (only 26 bars), HZO (only 1 bars), IAM (only 43 bars), IPXG (only 1 bars), KVUE (only 1 bars), LYCA (only 37 bars), NWE (only 2 bars), OGN (only 1 bars), OMH (only 7 bars), PCRX (only 1 bars))
- Option chains: 324 read from Public's API (market data only), 10 missing (GOF, HYT, JFR, MHD, NEA, NMZ, NUV, NZF, PDI, PDO); Cboe rate-limit retries 0; option step took 253s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 99 names needed a date, 1 looked up today (the rest reused from the last 2 days), 0 failed, 99 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 22 names checked; failed for AGNC, ASST, BB, BP, DVN, F, GME, KRE, LEN, NFLX, NOW, ONON, PFE, PLAB, SLB
