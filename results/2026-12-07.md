# Setup scan: final bars of 2026-12-07
Run 2026-12-08 10:00 ET | scanned 2,516 | passed price $5-275 and 20-day avg vol 1M+: 1,454 | setups 283 (calls 137, puts 146) | contract passes the option rules: 14 | SPY 3M -5.9%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-07): SPY 721.14 is below its 50-day average (752.89) and below its 200-day (734.81); QQQ 644.16 is below its 50-day average (696.29) and below its 200-day (685.4); VIX 23.26 (21.96 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.23% vs 3.78% three months ago (rising: tightening); 10-year 5.0% vs its 50-day average 5.07% (below: easing); dollar index 104.64 vs its 50-day average 102.69 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-08 10:02 ET to 12-08 10:06 ET; 277 of 277 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-08: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 8 with a passing contract
- Score in brackets: DVN (8), IWM (7), SLV (7), VALE (7), C (7), DKNG (6), M (6), KRE (5)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 14
- Calls (Score/Max): S (7/7), IBM (7/7), RBLX (6/6), ABNB (6/6), MMM (5/5), CRWD (4/5)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 234 of 248 setups
- spread over the limit (175): ABT C (spread 10%), ACAD P (OI 113, spread 37%), ACHC C (OI 110, spread 43%), ACIW P (OI 1, spread 44%), AHR C (OI 15, spread 56%), AMCR C (OI 5, spread 23%), AMPL C (spread 34%), AMTM C (OI 56, spread 78%), APG C (OI 0, spread 25%), AROC P (OI 7, spread 27%), ARQQ C (OI 48, spread 34%), ARR P (OI 0, spread 9%), ASO P (OI 136, spread 18%), ASST P (spread 12%), ATEN C (OI 273, spread 23%), AXTA C (OI 5, spread 38%), BAH C (OI 52, spread 21%), BALL C (OI 308, spread 25%), BAX C (spread 34%), BB C (spread 19%), BBWI P (OI 139, spread 16%), BCRX P (OI 3, spread 34%), BCS P (OI 192, spread 10%), BEKE C (spread 15%), BILL C (OI 72, spread 195%), BIRK P (OI 80, spread 17%), BKD P (OI 2, spread 22%), BKR P (spread 13%), BLSH P (OI 263, spread 11%), BN C (OI 79, spread 35%), BOX C (spread 10%), BRO C (spread 55%), BSX C (spread 17%), BTSG C (OI 44, spread 27%), BWA P (OI 214, spread 19%), BYND C (OI 224, spread 45%), CALY C (OI 23, spread 26%), CGON C (OI 0, spread 41%), CHPT P (OI 3, spread 24%), CHYM C (OI 337, spread 18%), CIM P (OI 100, spread 41%), CMCSA C (spread 12%), CNX C (OI 0, spread 35%), CPB C (OI 161, spread 20%), CPRT P (OI 334, spread 30%), CRTO C (OI 47, spread 30%), CVS P (OI 183, spread 20%), CXM P (OI 0, spread 54%), DNOW P (OI 0, spread 100%), DOCU C (OI 143, spread 20%), DRVN P (OI 160, spread 37%), EBC P (OI 1, spread 78%), EEM P (spread 27%), ELAN C (OI 57, spread 19%), ENOV C (OI 48, spread 48%), ENR C (OI 213, spread 27%), EQNR P (OI 192, spread 11%), ERIC C (OI 386, spread 21%), ESI P (OI 0, spread 20%), ET P (OI 421, spread 30%), +115 more in latest.json
- over the cap (38): ALB P (OI 200, spread 14%, cost $1,687 > cap $1,288), ALNY C (OI 8, spread 12%, cost $2,938 > cap $1,546), AME P (OI 101, spread 13%, cost $2,204 > cap $1,288), AU P (OI 4, spread 17%, cost $2,211 > cap $1,288), BA P (spread 11%, cost $2,234 > cap $1,288), BR C (OI 45, spread 15%, cost $2,038 > cap $1,546), CHKP C (OI 72, spread 12%, cost $2,778 > cap $1,546), COIN P (cost $3,770 > cap $1,288; Feb 19 0.60-0.70 delta: cost $2,815 > cap $1,288), CRCL P (cost $1,736 > cap $1,288; Feb 19 0.60-0.70 delta: OI 84, spread 9%), DG C (spread 18%, cost $1,632 > cap $1,546), DHI C (OI 19, spread 14%, cost $1,946 > cap $1,546), DHR C (OI 232, spread 11%, cost $2,496 > cap $1,546), FIVE P (OI 5, cost $5,216 > cap $1,288), FROG C (OI 36, spread 10%, cost $2,674 > cap $1,546), FTNT C (cost $2,915 > cap $1,546), FUTU P (OI 14, spread 8%, cost $2,946 > cap $1,288), JCI P (OI 22, spread 11%, cost $1,911 > cap $1,288), LSCC C (OI 183, spread 8%, cost $3,118 > cap $1,546), LULU P (cost $1,861 > cap $1,288), MDB P (OI 215, cost $7,881 > cap $1,288), MOD C (spread 10%, cost $3,486 > cap $1,546), NTAP P (OI 266, spread 9%, cost $4,056 > cap $1,288), NXPI C (OI 77, cost $3,961 > cap $1,546), PCVX P (OI 56, spread 24%, cost $1,801 > cap $1,288), PFG P (OI 1, spread 23%, cost $1,536 > cap $1,288), PM P (OI 144, spread 10%, cost $2,626 > cap $1,288), RMD C (OI 28, spread 11%, cost $2,604 > cap $1,546), ROST P (OI 115, cost $2,804 > cap $1,288), SCCO P (OI 11, spread 9%, cost $3,716 > cap $1,288), SN C (OI 22, cost $4,176 > cap $1,546), SSNC P (OI 37, spread 21%, cost $1,353 > cap $1,288), TIGO P (OI 0, spread 13%, cost $1,861 > cap $1,288), URBN P (OI 11, spread 22%, cost $1,294 > cap $1,288), VSXY P (OI 5, spread 13%, cost $2,171 > cap $1,288), WSM P (OI 3, spread 13%, cost $2,918 > cap $1,288), XOP P (spread 12%, cost $1,967 > cap $1,288), ZM P (cost $1,507 > cap $1,288; Feb 19 0.50-0.60 delta: OI 128, spread 21%), ZS C (OI 230, cost $5,621 > cap $1,546)
- no strike at 0.50-0.70 delta (13): ADNT P (no strike at 0.50-0.70 delta (nearest 15P -0.46, 17.5P -0.73, Apr 16)), ATEC P (no strike at 0.50-0.70 delta (nearest 7.5P -0.47, 10P -0.74, Apr 16)), BEPC C (no strike at 0.50-0.70 delta (nearest 30C +0.77, 35C +0.48, Mar 19)), CDP P (no strike at 0.50-0.70 delta (nearest 30P -0.41, 35P -0.76, Mar 19)), CVBF P (no strike at 0.50-0.70 delta (nearest 20P -0.43, 22.5P -0.73, Mar 19)), MTG P (no strike at 0.50-0.70 delta (nearest 30P -0.73, 40P -0.85, Mar 19)), NABL C (no strike at 0.50-0.70 delta (nearest 5C +0.71, 7.5C +0.34, Apr 16)), NEOG P (no strike at 0.50-0.70 delta (nearest 10P -0.34, 12.5P -0.71, Apr 16)), OGN C (no strike at 0.50-0.70 delta (nearest 8C +0.89, 10C +0.85, Mar 19)), SFNC P (no strike at 0.50-0.70 delta (nearest 20P -0.47, 22.5P -0.72, Mar 19)), SPNT C (no strike at 0.50-0.70 delta (nearest 22.5C +0.86, 25C +0.73, Apr 16)), SSL P (no strike at 0.50-0.70 delta (nearest 12.5P -0.48, 15P -0.71, Mar 19)), SWIM C (no strike at 0.50-0.70 delta (nearest 7.5C +0.71, 10C +0.46, May 21))
- open interest under 500 (5): BBY C (OI 218), DXCM P (OI 75 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), KWEB P (OI 59 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), NVS C (OI 105 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), PHG C (OI 252)
- no option chain (2): PDI P, USA P
- other (1): VRNS C (no IV/delta for the Mar 19 quotes)

## Puts within 5% of the 52-week low (shadow log only): 35
- AI (spread over the limit), ALLY (spread over the limit), ARE (spread over the limit), BANC (spread over the limit), BKV (spread over the limit), BXMT (spread over the limit), CNM (spread over the limit), DAN (spread over the limit), DECK (over the cap), DEI (spread over the limit), EFC (spread over the limit), EQT (Mar 19 52.5P 4.25/4.55, OI 646), ETHA (Mar 19 40P 9.60/10.00, OI 2,813), EXE (spread over the limit), FBRT (spread over the limit), FHB (no strike at 0.50-0.70 delta), FHN (spread over the limit), FNB (spread over the limit), GOF (no option chain), GRFS (spread over the limit), GSBD (spread over the limit), HESM (spread over the limit), IBIT (Mar 19 33P 7.50/7.85, OI 3,494), KEY (spread over the limit), LADR (spread over the limit), MLI (spread over the limit), MNRO (spread over the limit), MSTR (over the cap), NAC (no option chain), NFLX (Mar 19 67.5P 9.40/9.60, OI 7,924), NLY (spread over the limit), NMZ (no option chain), ORCL (over the cap), OTF (no option chain), WHR (spread over the limit)

## Shadow test (automatic; never orders)
- 91 open, 50 closed (average -10.7% a trade, 16 wins). Last updated 2026-12-08. Full tables: results/shadow.md
- This run: 0 closed, 7 opened (DVN P 9, IWM P 8, EQT P 8, VALE P 8, RBLX C 6, MMM C 5, CRWD C 4), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (9 of 20 closed trades scoring 7+, average -40.6%)
- Puts scoring 7+ vs the random benchmark: not yet (24 closed, average +5.1% vs benchmark -7%, gap +12.1% against 2 standard errors 57.0%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 152)
- RGNX 6.99: below 20d low 7.16 but vol 1.48x
- RDY 15.6: above 20d high 15.35 but vol 1.45x
- NUV 8.05: below 20d low 8.08 but vol 1.44x
- NAT 7.14: above 20d high 6.85 but vol 1.43x
- BNS 82.96: below 20d low 83.63 but vol 1.43x
- ACM 86.29: above 20d high 86.14 but vol 1.43x
- LNC 38.95: below 20d low 39.68 but vol 1.42x
- SF 66.04: below 20d low 67.04 but vol 1.40x
- BXSL 22.5: below 20d low 22.71 but vol 1.37x
- NNE 7.82: below 20d low 8.57 but vol 1.36x
- ARVN 8.35: above 20d high 8.16 but vol 1.36x
- CPRI 16.21: below 20d low 17.36 but vol 1.33x
- UL 67.64: above 20d high 66.85 but vol 1.32x
- ADM 64.76: below 20d low 64.90 but vol 1.31x
- HIW 29.17: below 20d low 29.27 but vol 1.30x
- CHTR 160.02: above 20d high 153.87 but vol 1.30x
- ZION 59.21: below 20d low 60.02 but vol 1.29x
- VZ 48.72: above 20d high 48.45 but vol 1.29x
- VLY 13.03: below 20d low 13.21 but vol 1.29x
- NOMD 12.37: above 20d high 12.03 but vol 1.28x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-07 (left out of the ranking): 4 (BIPC, ITGR, LXFR, UTZ)
- Too little history: 24 (ACCV (only 44 bars), ACHV (only 15 bars), ADRX (only 51 bars), AES (only 1 bars), AIOK (only 41 bars), BKH (only 7 bars), CTY (only 36 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 56 bars), HYAC (only 20 bars), HZO (only 1 bars), IAM (only 37 bars), IPXG (only 1 bars), KVUE (only 1 bars), LYCA (only 31 bars), NWE (only 2 bars), PCRX (only 1 bars), PSNL (only 4 bars), ROKU (only 2 bars))
- Option chains: 277 read from Public's API (market data only), 6 missing (GOF, NAC, NMZ, OTF, PDI, USA); Cboe rate-limit retries 0; option step took 220s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 78 names needed a date, 2 looked up today (the rest reused from the last 2 days), 0 failed, 78 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 18 names checked; failed for ABNB, C, CRWD, DKNG, DVN, EQT, ETHA, IBIT, IBM, IWM, KRE, M, MMM, NFLX, RBLX
