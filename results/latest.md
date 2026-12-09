# Setup scan: final bars of 2026-12-08
Run 2026-12-09 10:00 ET | scanned 2,515 | passed price $5-275 and 20-day avg vol 1M+: 1,439 | setups 271 (calls 120, puts 151) | contract passes the option rules: 16 | SPY 3M -5.0%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-08): SPY 724.36 is below its 50-day average (752.06) and below its 200-day (735.02); QQQ 649.73 is below its 50-day average (694.55) and below its 200-day (685.65); VIX 21.83 (19.26 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.25% vs 3.81% three months ago (rising: tightening); 10-year 5.0% vs its 50-day average 5.06% (below: easing); dollar index 104.74 vs its 50-day average 102.76 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-09 10:01 ET to 12-09 10:06 ET; 264 of 264 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-09: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 8 with a passing contract
- Score in brackets: F (8), XLK (7), SLV (7), DVN (7), BABA (7), M (6), NFLX (5), KRE (4)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 16
- Calls (Score/Max): S (8/8), BB (7/7), KO (7/7), RBLX (7/7), NCLH (7/7), AMZN (7/7), MMM (5/5), NVO (5/5)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 225 of 241 setups
- spread over the limit (165): ABT C (spread 10%), ACIW P (OI 1, spread 33%), AHR C (OI 15, spread 60%), AMT C (OI 152, spread 22%), AMTM C (OI 52, spread 39%), APG C (OI 22, spread 44%), APLE C (OI 347, spread 54%), ARQQ C (OI 48, spread 24%), ASAN P (OI 4, spread 31%), ASST P (spread 14%), ATEC P (OI 0, spread 67%), ATEN C (OI 255, spread 13%), AVTR P (OI 0, spread 32%), AXTA C (OI 26, spread 37%), BAH C (OI 57, spread 20%), BALL C (OI 36, spread 24%), BAX C (spread 40%), BBWI P (OI 139, spread 10%), BCS P (spread 11%), BHF P (OI 411, spread 39%), BILL C (OI 72, spread 195%), BIRK P (OI 80, spread 16%), BLMN C (OI 73, spread 41%), BN C (OI 141, spread 20%), BOX C (spread 18%), BRO C (spread 32%), BSX C (spread 19%), BTI C (spread 12%), BTSG C (OI 44, spread 15%), BWA P (OI 214, spread 20%), BYND C (OI 224, spread 30%), CALY C (OI 23, spread 33%), CGON C (OI 0, spread 42%), CHPT P (OI 0, spread 32%), CMCSA C (spread 21%), CNM P (OI 0, spread 21%), CNP C (OI 14, spread 33%), COGT P (OI 0, spread 33%), CPRT P (OI 374, spread 34%), CRGY P (spread 37%), CRTO C (OI 47, spread 40%), CTRI P (OI 0, spread 16%), CVBF P (OI 2, spread 37%), CVS P (OI 183, spread 21%), DEI P (OI 4, spread 82%), DG C (spread 14%), DHT C (OI 372, spread 53%), DNOW P (OI 0, spread 81%), DOCU C (OI 46, spread 19%), DYN C (OI 52, spread 38%), EBC P (OI 1, spread 50%), EEM P (spread 13%), ELAN C (OI 22, spread 22%), ENOV C (OI 48, spread 40%), EQNR P (OI 192, spread 14%), ERIC C (OI 386, spread 13%), ESI P (OI 0, spread 26%), ET P (spread 10%), EXTR C (OI 15, spread 38%), EYE C (OI 57, spread 43%), +105 more in latest.json
- over the cap (42): ALNY C (OI 91, spread 8%, cost $2,461 > cap $1,546), AME P (OI 17, spread 10%, cost $2,844 > cap $1,288), ASO P (OI 0, spread 19%, cost $1,568 > cap $1,288), AU P (OI 4, spread 17%, cost $2,094 > cap $1,288), BA P (cost $2,571 > cap $1,288; Feb 19 0.60-0.70 delta: cost $1,730 > cap $1,288), CHKP C (OI 3, spread 11%, cost $2,843 > cap $1,546), CHTR C (OI 115, spread 13%, cost $3,454 > cap $1,546), COIN P (cost $4,088 > cap $1,288; Feb 19 0.60-0.70 delta: cost $2,715 > cap $1,288), CRCL P (cost $1,767 > cap $1,288; Feb 19 0.60-0.70 delta: OI 69, cost $1,697 > cap $1,288), CRWD C (OI 266, cost $4,142 > cap $1,546), DXCM P (OI 312, spread 15%, cost $1,486 > cap $1,288), FERG C (OI 53, spread 9%, cost $3,233 > cap $1,546), FIVE P (OI 5, cost $5,161 > cap $1,288), FLUT P (spread 18%, cost $1,661 > cap $1,288), FTNT C (OI 341, cost $2,705 > cap $1,546), GNRC C (OI 23, cost $4,786 > cap $1,546), GWRE P (OI 0, cost $4,101 > cap $1,288), IWM P (cost $2,165 > cap $1,288; Feb 19 0.60-0.70 delta: cost $1,614 > cap $1,288), JCI P (OI 23, spread 12%, cost $1,778 > cap $1,288), LSCC C (OI 183, spread 10%, cost $3,066 > cap $1,546), LULU P (spread 11%, cost $1,995 > cap $1,288), MDB P (OI 114, cost $8,457 > cap $1,288), MSTR P (cost $3,066 > cap $1,288), NUE C (spread 8%, cost $3,254 > cap $1,546), OKTA C (OI 324, cost $4,562 > cap $1,546), ORCL P (cost $3,565 > cap $1,288; Feb 19 0.60-0.70 delta: cost $2,587 > cap $1,288), PFG P (OI 1, spread 30%, cost $1,421 > cap $1,288), PM P (cost $2,056 > cap $1,288; Feb 19 0.60-0.70 delta: OI 11, spread 12%, cost $1,906 > cap $1,288), PSX P (OI 45, cost $3,898 > cap $1,288), QNT C (spread 13%, cost $1,561 > cap $1,546), RMD C (OI 28, spread 12%, cost $2,584 > cap $1,546), ROST P (spread 8%, cost $2,246 > cap $1,288), SAP P (OI 62, cost $2,671 > cap $1,288), SCCO P (OI 191, spread 9%, cost $4,031 > cap $1,288), STT P (OI 110, spread 12%, cost $2,034 > cap $1,288), TEAM P (OI 34, spread 10%, cost $4,004 > cap $1,288), USO P (cost $2,097 > cap $1,288; Feb 19 0.60-0.70 delta: OI 85, cost $1,960 > cap $1,288), VSXY P (OI 19, spread 9%, cost $1,921 > cap $1,288), W P (OI 370, spread 9%, cost $2,398 > cap $1,288), WIX P (OI 2, spread 11%, cost $2,716 > cap $1,288), WSM P (OI 6, spread 11%, cost $3,406 > cap $1,288), XOP P (spread 12%, cost $2,004 > cap $1,288)
- no strike at 0.50-0.70 delta (9): BBVA P (no strike at 0.50-0.70 delta (nearest 25P -0.49, 30P -0.75, Apr 16)), BKV P (no strike at 0.50-0.70 delta (nearest 15P -0.71, 17.5P -0.71, Mar 19)), ECVT P (no strike at 0.50-0.70 delta (nearest 10P -0.45, 12.5P -0.79, Mar 19)), EPRT C (no strike at 0.50-0.70 delta (nearest 25C +0.86, 30C +0.41, Apr 16)), HTHT C (no strike at 0.50-0.70 delta (nearest 50C +0.72, 55C +0.50, Mar 19)), RELX C (no strike at 0.50-0.70 delta (nearest 40C +0.71, 45C +0.49, Apr 16)), SPNT C (no strike at 0.50-0.70 delta (nearest 22.5C +0.87, 25C +0.73, Apr 16)), UGP P (no strike at 0.50-0.70 delta (nearest 7.5P -0.70, 10P -0.80, May 21)), VRNS C (no strike at 0.50-0.70 delta (nearest 50C +0.76, Mar 19))
- open interest under 500 (7): ARR P (OI 0), AZN C (OI 66), CIM P (OI 121), FIG P (OI 176 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), NVS C (OI 390 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), UL C (OI 102 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), VOD P (OI 84 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))
- no option chain (2): EDHL C, USA P

## Puts within 5% of the 52-week low (shadow log only): 30
- AI (spread over the limit), ALLY (spread over the limit), ARE (spread over the limit), BANC (spread over the limit), BFAM (spread over the limit), BXMT (spread over the limit), DAN (spread over the limit), DECK (over the cap), EFC (spread over the limit), ETHA (spread over the limit), EXE (spread over the limit), FBRT (spread over the limit), FHB (spread over the limit), FHN (spread over the limit), FIS (spread over the limit), FNB (spread over the limit), GRFS (spread over the limit), GSBD (spread over the limit), HRL (spread over the limit), IBIT (Mar 19 34P 6.85/7.05, OI 13,502), MLI (spread over the limit), MNRO (spread over the limit), NAC (no option chain), NLY (spread over the limit), NMZ (no option chain), NVG (no option chain), NZF (no option chain), OCUL (spread over the limit), OTF (no option chain), WHR (spread over the limit)

## Shadow test (automatic; never orders)
- 94 open, 50 closed (average -10.7% a trade, 16 wins). Last updated 2026-12-09. Full tables: results/shadow.md
- This run: 0 closed, 3 opened (KO C 7, NCLH C 7, NVO C 5), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (9 of 20 closed trades scoring 7+, average -40.6%)
- Puts scoring 7+ vs the random benchmark: not yet (24 closed, average +5.1% vs benchmark -7%, gap +12.1% against 2 standard errors 57.0%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 171)
- SCHW 94.17: above 20d high 94.06 but vol 1.50x
- BR 196.54: above 20d high 195.24 but vol 1.49x
- FITB 49.25: below 20d low 49.39 but vol 1.48x
- KBH 44.9: below 20d low 45.47 but vol 1.47x
- TFC 45.13: below 20d low 45.73 but vol 1.46x
- CSCO 117.01: above 20d high 110.64 but vol 1.46x
- HBAN 14.03: below 20d low 14.06 but vol 1.44x
- CAKE 101.11: below 20d low 104.51 but vol 1.44x
- LEN 76.32: below 20d low 78.57 but vol 1.43x
- CVNA 77.5: above 20d high 76.26 but vol 1.42x
- CLBK 10.54: below 20d low 10.59 but vol 1.42x
- AKAM 113.62: above 20d high 108.82 but vol 1.42x
- NNE 7.67: below 20d low 7.82 but vol 1.41x
- ATI 203.75: above 20d high 202.29 but vol 1.41x
- BXSL 22.09: below 20d low 22.50 but vol 1.40x
- HGV 42.53: below 20d low 43.56 but vol 1.38x
- FLG 9.7: below 20d low 9.81 but vol 1.36x
- HUBG 20.59: below 20d low 21.55 but vol 1.35x
- SHO 13.62: above 20d high 13.56 but vol 1.34x
- PRCH 22.81: above 20d high 22.25 but vol 1.34x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-08 (left out of the ranking): 4 (BIPC, ITGR, LXFR, UTZ)
- Too little history: 25 (ACCV (only 45 bars), ACHV (only 16 bars), ADRX (only 52 bars), AES (only 1 bars), AIOK (only 42 bars), BKH (only 7 bars), CTY (only 37 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 57 bars), HYAC (only 21 bars), HZO (only 1 bars), IAM (only 38 bars), IPXG (only 1 bars), KVUE (only 1 bars), LYCA (only 32 bars), NWE (only 2 bars), OMH (only 2 bars), PCRX (only 1 bars), PSNL (only 5 bars))
- Option chains: 264 read from Public's API (market data only), 7 missing (EDHL, NAC, NMZ, NVG, NZF, OTF, USA); Cboe rate-limit retries 0; option step took 208s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 82 names needed a date, 0 looked up today (the rest reused from the last 2 days), 0 failed, 82 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 17 names checked; failed for AMZN, BABA, BB, DVN, F, IBIT, KO, KRE, M, MMM, NCLH, NFLX, NVO, RBLX, S
