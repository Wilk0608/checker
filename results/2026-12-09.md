# Setup scan: final bars of 2026-12-09
Run 2026-12-10 10:00 ET | scanned 2,515 | passed price $5-275 and 20-day avg vol 1M+: 1,437 | setups 275 (calls 124, puts 151) | contract passes the option rules: 18 | SPY 3M -4.4%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-09): SPY 724.75 is below its 50-day average (751.28) and below its 200-day (735.21); QQQ 653.69 is below its 50-day average (692.87) and below its 200-day (685.88); VIX 20.73 (18.38 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.24% vs 3.85% three months ago (rising: tightening); 10-year 4.94% vs its 50-day average 5.05% (below: easing); dollar index 104.65 vs its 50-day average 102.82 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-10 10:02 ET to 12-10 10:06 ET; 271 of 271 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-10: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 11 with a passing contract
- Score in brackets: VALE (8), IBIT (7), STM (7), BABA (7), NFLX (6), ETHA (6), RUN (6), PBR (6), M (6), LULU (5), KRE (4)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 18
- Calls (Score/Max): CMG (8/8), CMCSA (8/8), DOCU (7/7), S (6/6), MMM (5/5), NVO (5/5), HAFN (2/2)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 225 of 243 setups
- spread over the limit (163): AA P (spread 13%), AHR C (OI 15, spread 55%), ALHC P (OI 101, spread 34%), APG C (OI 1, spread 41%), APLE C (OI 347, spread 43%), ARES C (OI 121, spread 15%), AS C (OI 30, spread 16%), ASO P (OI 110, spread 22%), ASST P (spread 10%), ATEN C (OI 256, spread 17%), AVTR P (OI 0, spread 43%), AXGN C (OI 64, spread 27%), AXTA C (OI 5, spread 50%), BAH C (OI 57, spread 27%), BB C (spread 9%), BBVA P (OI 239, spread 46%), BBWI P (OI 387, spread 15%), BCRX P (OI 103, spread 55%), BILL C (OI 72, spread 195%), BIRK P (spread 15%), BN C (OI 170, spread 23%), BRO C (OI 32, spread 35%), BTSG C (OI 46, spread 36%), BWA P (OI 214, spread 18%), BXDC P (OI 0, spread 133%), BXP C (OI 98, spread 44%), BYND C (OI 22, spread 26%), CALY C (OI 23, spread 30%), CC P (OI 99, spread 37%), CHPT P (OI 1, spread 23%), CHWY C (spread 11%), CNK C (OI 5, spread 59%), CNM P (OI 13, spread 37%), CNX C (OI 0, spread 25%), COGT P (OI 3, spread 20%), COO C (OI 83, spread 30%), CPB P (OI 121, spread 14%), CRGY P (OI 256, spread 30%), CRH C (OI 158, spread 21%), CRTO C (OI 47, spread 29%), CSTM P (OI 62, spread 20%), CVBF P (OI 2, spread 108%), CVS P (spread 9%), DHI C (OI 13, spread 16%), DLO P (OI 30, spread 20%), DXCM P (OI 76, spread 16%), EBC P (OI 1, spread 41%), ELAN C (OI 22, spread 21%), ENOV C (OI 21, spread 24%), EQNR P (OI 192, spread 14%), ERIC C (OI 386, spread $0.15), ESI P (OI 1, spread 42%), ET P (spread 25%), EVRG P (OI 28, spread 66%), EWTX C (OI 43, spread 33%), EXE P (OI 190, spread 18%), EXTR C (spread 65%), EZPW P (OI 39, spread 30%), FA C (OI 122, spread 100%), FIGS C (OI 190, spread 31%), +103 more in latest.json
- over the cap (42): AAON C (OI 1, spread 17%, cost $1,866 > cap $1,546), ADBE P (spread 10%, cost $3,440 > cap $1,288), ALNY C (OI 9, cost $2,344 > cap $1,546), AVAV C (spread 14%, cost $2,206 > cap $1,546), AVT P (OI 0, spread 18%, cost $1,868 > cap $1,288), CHKP C (OI 8, spread 10%, cost $2,921 > cap $1,546), CHTR C (OI 115, spread 12%, cost $3,433 > cap $1,546), CRWD C (spread 9%, cost $4,888 > cap $1,546), DHR C (OI 232, cost $1,901 > cap $1,546), DLR P (OI 11, spread 9%, cost $2,556 > cap $1,288), DLTR C (OI 43, spread 17%, cost $1,966 > cap $1,546), FERG C (OI 26, spread 9%, cost $3,428 > cap $1,546), FIVE P (OI 5, cost $5,086 > cap $1,288), FLUT P (spread 18%, cost $1,544 > cap $1,288), FTNT C (OI 328, cost $3,296 > cap $1,546), ICE C (OI 401, spread 16%, cost $1,591 > cap $1,546), JBL P (OI 85, cost $6,181 > cap $1,288), JCI P (OI 24, spread 11%, cost $2,096 > cap $1,288), LDOS C (OI 62, spread 16%, cost $1,976 > cap $1,546), LSCC C (OI 305, spread 10%, cost $2,541 > cap $1,546), MDB P (OI 113, cost $8,024 > cap $1,288), MSTR P (cost $2,828 > cap $1,288), NBIX C (OI 12, spread 17%, cost $2,048 > cap $1,546), NXPI C (OI 77, cost $3,718 > cap $1,546), OC C (OI 26, spread 17%, cost $1,828 > cap $1,546), ORCL P (cost $2,987 > cap $1,288; Feb 19 0.60-0.70 delta: cost $2,786 > cap $1,288), PFG P (OI 3, spread 27%, cost $1,318 > cap $1,288), PM P (spread 13%, cost $1,999 > cap $1,288), PNC P (OI 461, spread 14%, cost $1,934 > cap $1,288), QNT C (spread 14%, cost $1,548 > cap $1,546), ROST P (spread 8%, cost $2,293 > cap $1,288), SAP P (OI 163, cost $2,411 > cap $1,288), SHAK P (OI 21, spread 13%, cost $1,378 > cap $1,288), TD P (OI 133, spread 14%, cost $1,404 > cap $1,288), TWST P (OI 5, cost $5,784 > cap $1,288), TXG C (OI 8, spread 21%, cost $1,801 > cap $1,546), USO P (cost $2,116 > cap $1,288; Feb 19 0.60-0.70 delta: OI 16, cost $1,911 > cap $1,288), VRSK C (OI 15, spread 10%, cost $2,454 > cap $1,546), VSXY P (OI 19, spread 10%, cost $2,091 > cap $1,288), W P (OI 84, spread 12%, cost $2,202 > cap $1,288), XLK P (spread 12%, cost $1,991 > cap $1,288), XOP P (spread 13%, cost $2,072 > cap $1,288)
- no strike at 0.50-0.70 delta (11): ATEC P (no strike at 0.50-0.70 delta (nearest 7.5P -0.48, 10P -0.71, Apr 16)), BTI C (no strike at 0.50-0.70 delta (nearest 55C +0.77, 60C +0.48, Mar 19)), ECVT P (no strike at 0.50-0.70 delta (nearest 10P -0.48, 25P -0.92, Mar 19)), EPRT C (no strike at 0.50-0.70 delta (nearest 22.5C +0.94, 25C +0.81, Apr 16)), GILT P (no strike at 0.50-0.70 delta (nearest 5P -0.39, 7.5P -0.73, Mar 19)), MRVI P (no strike at 0.50-0.70 delta (nearest 7.5P -0.40, 10P -0.77, Mar 19)), SFNC P (no strike at 0.50-0.70 delta (nearest 20P -0.48, 22.5P -0.72, Mar 19)), SPNT C (no strike at 0.50-0.70 delta (nearest 22.5C +0.86, 25C +0.73, Apr 16)), SWIM C (no strike at 0.50-0.70 delta (nearest 7.5C +0.74, 10C +0.47, May 21)), VIV C (no strike at 0.50-0.70 delta (nearest 10C +0.85, 12.5C +0.50, May 21)), VRNS C (no strike at 0.50-0.70 delta (nearest 40C +0.97, 55C +0.34, Mar 19))
- open interest under 500 (7): AZN C (OI 220 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), DB P (OI 24 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), KWEB P (OI 59 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), NVS C (OI 105 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), TTE P (OI 8), UBS P (OI 4 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), UL C (OI 102 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))
- no option chain (2): EDHL C, USA P

## Puts within 5% of the 52-week low (shadow log only): 32
- AI (no strike at 0.50-0.70 delta), ALLY (spread over the limit), APTV (spread over the limit), ARE (spread over the limit), BA (over the cap), BAC (spread over the limit), BANC (no strike at 0.50-0.70 delta), BFAM (spread over the limit), BHF (spread over the limit), BKV (spread over the limit), BXMT (spread over the limit), F (Mar 19 13P 1.80/1.95, OI 4,542), FBRT (spread over the limit), FHB (spread over the limit), FHN (spread over the limit), FIS (spread over the limit), FLG (spread over the limit), FNB (spread over the limit), FR (spread over the limit), GSBD (spread over the limit), HESM (spread over the limit), HRL (spread over the limit), KEY (spread over the limit), LAND (spread over the limit), NLY (spread over the limit), NMZ (no option chain), OCUL (spread over the limit), OTF (no option chain), PLAB (spread over the limit), RITM (spread over the limit), TFC (spread over the limit), UBER (Mar 19 70P 9.85/10.20, OI 7,138)

## Shadow test (automatic; never orders)
- 99 open, 52 closed (average -10.2% a trade, 17 wins). Last updated 2026-12-10. Full tables: results/shadow.md
- This run: 2 closed (KWEB +15%, UPS -11%), 7 opened (CMCSA C 8, CMG C 8, DOCU C 7, PBR P 7, RUN P 7, LULU P 6, HAFN C 2), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (10 of 20 closed trades scoring 7+, average -37.6%)
- Puts scoring 7+ vs the random benchmark: not yet (24 closed, average +5.1% vs benchmark -7%, gap +12.1% against 2 standard errors 57.0%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 125)
- HBAN 14.02: below 20d low 14.03 but vol 1.49x
- COF 173.66: below 20d low 176.17 but vol 1.47x
- ZION 59.02: below 20d low 59.21 but vol 1.45x
- SUNB 85.19: above 20d high 84.64 but vol 1.44x
- ACGL 103.64: below 20d low 104.36 but vol 1.38x
- NYT 74.34: above 20d high 73.82 but vol 1.37x
- HOS 6.05: above 20d high 5.93 but vol 1.36x
- XEL 79.29: below 20d low 79.30 but vol 1.35x
- PUK 25.97: above 20d high 25.82 but vol 1.35x
- NWBI 13.56: below 20d low 13.62 but vol 1.35x
- CVI 28.67: below 20d low 29.04 but vol 1.35x
- ABNB 189.58: above 20d high 186.90 but vol 1.35x
- ONB 22.27: below 20d low 22.44 but vol 1.33x
- FBP 22.64: below 20d low 23.05 but vol 1.33x
- COMP 11.33: above 20d high 11.19 but vol 1.33x
- FUBO 5.17: below 20d low 5.25 but vol 1.32x
- COLB 27.0: below 20d low 27.07 but vol 1.32x
- HOMB 27.19: below 20d low 27.42 but vol 1.30x
- CLBK 10.51: below 20d low 10.54 but vol 1.30x
- CIFR 7.55: above 20d high 7.39 but vol 1.30x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-09 (left out of the ranking): 4 (BIPC, ITGR, LXFR, UTZ)
- Too little history: 25 (ACCV (only 46 bars), ACHV (only 16 bars), ADRX (only 53 bars), AES (only 1 bars), AIOK (only 43 bars), BKH (only 7 bars), CTY (only 38 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 58 bars), HYAC (only 22 bars), HZO (only 1 bars), IAM (only 39 bars), IPXG (only 1 bars), KVUE (only 1 bars), LYCA (only 33 bars), NWE (only 2 bars), OMH (only 3 bars), PCRX (only 1 bars), PSNL (only 6 bars))
- Option chains: 271 read from Public's API (market data only), 4 missing (EDHL, NMZ, OTF, USA); Cboe rate-limit retries 0; option step took 250s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 88 names needed a date, 79 looked up today (the rest reused from the last 2 days), 0 failed, 88 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 20 names checked; failed for BABA, CMCSA, CMG, DOCU, ETHA, F, HAFN, IBIT, KRE, LULU, M, MMM, NFLX, NVO, PBR
