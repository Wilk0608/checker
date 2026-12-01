# Setup scan: final bars of 2026-11-30
Run 2026-12-01 10:00 ET | scanned 2,523 | passed price $5-275 and 20-day avg vol 1M+: 1,505 | setups 261 (calls 136, puts 125) | contract passes the option rules: 6 | SPY 3M -4.4%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-11-30): SPY 732.92 is below its 50-day average (756.63) and below its 200-day (733.6); QQQ 658.15 is below its 50-day average (704.47) and below its 200-day (683.98); VIX 21.96 (26.62 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.15% vs 3.73% three months ago (rising: tightening); 10-year 4.92% vs its 50-day average 5.07% (below: easing); dollar index 104.39 vs its 50-day average 102.29 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-01 10:02 ET to 12-01 10:06 ET; 254 of 254 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-01: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 2 with a passing contract
- Score in brackets: NFLX (7), MCHP (7)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 6
- Calls (Score/Max): DIS (8/8), PYPL (7/7), COP (7/7), AMZN (7/7)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 250 of 256 setups
- spread over the limit (168): ADPT C (OI 44, spread 66%), AER C (OI 33, spread 15%), AGI P (OI 127, spread 9%), ALGM P (OI 0, spread 12%), ALH C (OI 7, spread 58%), ALKS C (OI 1, spread 39%), AMPL C (OI 0, spread 28%), AMTM C (OI 35, spread 67%), APLE C (OI 358, spread 67%), ARKK P (spread 17%), ARR P (OI 0, spread 13%), AS C (OI 209, spread 12%), ASO C (OI 290, spread 17%), ATAT C (OI 7, spread 49%), BAH C (OI 20, spread 34%), BALL C (OI 36, spread 27%), BBIO C (OI 156, spread 24%), BBY C (spread 16%), BCRX P (OI 2, spread 58%), BEN C (OI 34, spread 32%), BF-B P (OI 6, spread 131%), BFLY P (OI 59, spread 26%), BHC C (spread 51%), BKR P (spread 13%), BLMN C (OI 71, spread 35%), BMRN C (spread 35%), BN C (OI 163, spread 24%), BNTX C (OI 38, spread 25%), BOBS C (OI 2, spread 55%), BOX C (spread 16%), BXMT P (OI 184, spread 28%), CARS C (OI 5, spread 92%), CENX P (OI 274, spread 19%), CFG P (OI 26, spread 11%), CLF P (OI 414, spread 10%), CMC P (OI 1, spread 15%), CNI C (OI 65, spread 28%), CNQ P (OI 32, spread 16%), COGT C (spread 46%), CP C (OI 218, spread 41%), CRH C (OI 147, spread 32%), CSIQ P (spread 17%), CSX C (spread 10%), CTRI C (OI 22, spread 37%), CVE P (OI 176, spread 25%), CYRX C (OI 4, spread 35%), DAN P (OI 1, spread 75%), DAR P (OI 17, spread 15%), DLO P (OI 0, spread 21%), DLTR C (OI 130, spread 11%), DNOW P (OI 0, spread 48%), DPC C (OI 106, spread 44%), DRS P (OI 4, spread 41%), EFC P (OI 7, spread 42%), EMBC C (OI 80, spread 41%), EMN P (OI 23, spread 15%), EMR C (OI 145, spread 16%), EOG C (OI 254, spread 17%), ESI P (OI 0, spread 23%), FA C (OI 122, spread 55%), +108 more in latest.json
- over the cap (55): ADSK P (OI 15, spread 10%, cost $4,614 > cap $1,288), AEM P (OI 78, spread 8%, cost $3,578 > cap $1,288), AMBA P (OI 84, spread 14%, cost $2,536 > cap $1,288), ANF C (OI 42, spread 9%, cost $3,148 > cap $1,546), BG P (OI 463, spread 13%, cost $1,961 > cap $1,288), BJ P (OI 24, spread 17%, cost $1,511 > cap $1,288), BWXT P (OI 25, cost $3,396 > cap $1,288), C P (spread 15%, cost $1,734 > cap $1,288), CAKE C (OI 2, spread 16%, cost $1,696 > cap $1,546), CCJ P (spread 10%, cost $1,599 > cap $1,288), CDW C (OI 78, spread 13%, cost $2,736 > cap $1,546), CLS P (OI 112, cost $7,371 > cap $1,288), CROX C (OI 36, spread 10%, cost $2,011 > cap $1,546), CRS P (OI 3, spread 10%, cost $7,311 > cap $1,288), CRSP P (OI 17, spread 18%, cost $1,766 > cap $1,288), DASH P (OI 261, cost $4,038 > cap $1,288), DG C (spread 14%, cost $1,853 > cap $1,546), DHI C (OI 57, spread 19%, cost $1,666 > cap $1,546), DK P (OI 3, spread 24%, cost $1,534 > cap $1,288), DKS C (spread 11%, cost $1,706 > cap $1,546), DXCM P (OI 3, spread 16%, cost $1,794 > cap $1,288), EBAY P (OI 67, spread 19%, cost $1,595 > cap $1,288), ESTC P (OI 2, spread 11%, cost $2,184 > cap $1,288), EXPD C (OI 1, spread 14%, cost $2,314 > cap $1,546), FERG C (OI 26, spread 10%, cost $3,614 > cap $1,546), FUTU P (OI 6, spread 10%, cost $3,710 > cap $1,288), GTLB P (OI 0, spread 12%, cost $1,868 > cap $1,288), HON C (OI 376, spread 14%, cost $2,321 > cap $1,546), JBL P (OI 37, cost $6,004 > cap $1,288), KYMR C (OI 1, spread 17%, cost $2,961 > cap $1,546), LHX C (OI 52, spread 12%, cost $2,721 > cap $1,546), LIFE P (OI 0, spread 20%, cost $1,929 > cap $1,288), MDT P (OI 10, spread 28%, cost $1,324 > cap $1,288), MHK C (OI 4, spread 13%, cost $2,424 > cap $1,546), MMM C (OI 317, spread 14%, cost $1,690 > cap $1,546), MRK P (OI 136, spread 13%, cost $1,992 > cap $1,288), NBIX C (OI 275, spread 19%, cost $1,734 > cap $1,546), NXPI C (OI 479, cost $3,636 > cap $1,546), Q P (OI 48, cost $4,236 > cap $1,288), RMBS P (OI 1, cost $4,128 > cap $1,288), RMD C (OI 28, spread 10%, cost $2,586 > cap $1,546), SE P (spread 11%, cost $1,793 > cap $1,288), SITE C (OI 1, spread 20%, cost $1,911 > cap $1,546), SOXX P (OI 132, cost $2,868 > cap $1,288), STT P (OI 111, spread 13%, cost $2,316 > cap $1,288), TTAN P (OI 5, spread 9%, cost $2,968 > cap $1,288), TWST P (OI 3, cost $7,576 > cap $1,288), TXG P (OI 0, cost $4,268 > cap $1,288), TXRH C (OI 69, spread 18%, cost $2,034 > cap $1,546), URBN P (OI 7, spread 21%, cost $1,584 > cap $1,288), VRT P (cost $6,220 > cap $1,288; Feb 19 0.60-0.70 delta: OI 14, cost $5,220 > cap $1,288), WIX P (OI 1, spread 10%, cost $2,959 > cap $1,288), WSM P (OI 17, spread 13%, cost $3,298 > cap $1,288), XLK P (spread 11%, cost $2,110 > cap $1,288), XYL P (OI 110, spread 15%, cost $1,584 > cap $1,288)
- no strike at 0.50-0.70 delta (17): AVAH P (no strike at 0.50-0.70 delta (nearest 12.5P -0.49, 15P -0.74, Mar 19)), BEPC C (no strike at 0.50-0.70 delta (nearest 30C +0.81, 35C +0.41, Mar 19)), GTN C (no strike at 0.50-0.70 delta (nearest 5C +0.91, 7.5C +0.47, May 21)), INSM C (no strike at 0.50-0.70 delta (nearest 165C +0.81, 170C +0.76, Mar 19)), ITUB C (no strike at 0.50-0.70 delta (nearest 7C +0.73, 8C +0.47, Mar 19)), LAUR P (no strike at 0.50-0.70 delta (nearest 35P -0.48, 40P -0.73, Mar 19)), NTST C (no strike at 0.50-0.70 delta (nearest 17.5C +0.73, 20C +0.44, May 21)), OPLN P (no strike at 0.50-0.70 delta (nearest 35P -0.48, 40P -0.73, Apr 16)), RIG P (no strike at 0.50-0.70 delta (nearest 5.5P -0.49, 7P -0.78, Mar 19)), RXO C (no strike at 0.50-0.70 delta (nearest 22.5C +0.87, 25C +0.81, May 21)), SARO C (no strike at 0.50-0.70 delta (nearest 25C +0.74, 30C +0.46, Apr 16)), SBRA C (no strike at 0.50-0.70 delta (nearest 20C +0.70, 22.5C +0.34, Apr 16)), SLN C (no strike at 0.50-0.70 delta (nearest 15C +0.92, 17.5C +0.74, Apr 16)), SVC P (no strike at 0.50-0.70 delta (nearest 5P -0.31, 7.5P -0.75, Mar 19)), SWIM C (no strike at 0.50-0.70 delta (nearest 7.5C +0.73, 10C +0.44, May 21)), UGI P (no strike at 0.50-0.70 delta (nearest 35P -0.50, 40P -0.72, Apr 16)), YMM C (no strike at 0.50-0.70 delta (nearest 2.5C +0.99, 10C +0.39, Mar 19))
- no option chain (7): CLM P, CRF P, EDHL C, FSCO C, OTF P, OXLC P, USA P
- open interest under 500 (3): MT P (OI 219 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), SGHC P (OI 168 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), SNY C (OI 427 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))

## Puts within 5% of the 52-week low (shadow log only): 5
- BXSL (spread over the limit), DX (spread over the limit), FBRT (spread over the limit), MNRO (spread over the limit), WB (spread over the limit)

## Shadow test (automatic; never orders)
- 76 open, 44 closed (average -10.3% a trade, 13 wins). Last updated 2026-12-01. Full tables: results/shadow.md
- This run: 3 closed (HOOD +46%, VST -2%, INTC +11%), 3 opened (COP C 7, PYPL C 7, AMZN C 7), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (8 of 20 closed trades scoring 7+, average -37.6%)
- Puts scoring 7+ vs the random benchmark: not yet (20 closed, average +5.7% vs benchmark -7%, gap +12.7% against 2 standard errors 66.7%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 89)
- ZS 260.46: above 20d high 239.49 but vol 1.50x
- LULU 101.06: below 20d low 102.62 but vol 1.50x
- PD 14.33: below 20d low 14.63 but vol 1.48x
- REPL 24.32: above 20d high 23.28 but vol 1.44x
- FMS 20.05: below 20d low 20.13 but vol 1.44x
- ARCO 7.46: above 20d high 7.21 but vol 1.41x
- STNE 8.41: above 20d high 8.10 but vol 1.39x
- AUPH 14.58: below 20d low 14.70 but vol 1.37x
- UPWK 7.84: below 20d low 8.33 but vol 1.34x
- SHAK 80.44: above 20d high 78.23 but vol 1.34x
- EL 114.94: above 20d high 113.43 but vol 1.32x
- SFNC 21.45: below 20d low 21.56 but vol 1.31x
- HE 7.9: below 20d low 7.92 but vol 1.30x
- WEN 9.18: above 20d high 8.91 but vol 1.28x
- LOW 236.67: above 20d high 236.46 but vol 1.25x
- KVYO 24.02: above 20d high 23.74 but vol 1.25x
- CVBF 21.43: below 20d low 21.51 but vol 1.24x
- TLS 8.76: above 20d high 8.59 but vol 1.23x
- GPK 12.02: above 20d high 11.90 but vol 1.23x
- EYE 16.29: below 20d low 16.59 but vol 1.23x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-11-30 (left out of the ranking): 4 (BIPC, ITGR, LXFR, UTZ)
- Too little history: 17 (ACCV (only 39 bars), ACHV (only 10 bars), ADRX (only 46 bars), AIOK (only 36 bars), BKH (only 7 bars), CTY (only 31 bars), DV (only 1 bars), ETRA (only 51 bars), HYAC (only 15 bars), IAM (only 32 bars), KVUE (only 1 bars), LYCA (only 26 bars), NWE (only 2 bars), PCRX (only 1 bars), ROKU (only 2 bars), VYLR (only 42 bars), XIII (only 51 bars))
- Option chains: 254 read from Public's API (market data only), 7 missing (CLM, CRF, EDHL, FSCO, OTF, OXLC, USA); Cboe rate-limit retries 0; option step took 197s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 68 names needed a date, 1 looked up today (the rest reused from the last 2 days), 0 failed, 68 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 6 names checked; failed for AMZN, COP, DIS, MCHP, NFLX, PYPL
