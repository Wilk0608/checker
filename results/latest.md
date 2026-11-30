# Setup scan: final bars of 2026-11-27
Run 2026-11-30 10:00 ET | scanned 2,524 | passed price $5-275 and 20-day avg vol 1M+: 1,534 | setups 290 (calls 135, puts 155) | contract passes the option rules: 23 | SPY 3M -5.3%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-11-27): SPY 728.32 is below its 50-day average (757.2) and below its 200-day (733.34); QQQ 650.99 is below its 50-day average (705.73) and below its 200-day (683.69); VIX 23.81 (35.89 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.15% vs 3.73% three months ago (rising: tightening); 10-year 4.94% vs its 50-day average 5.07% (below: easing); dollar index 104.01 vs its 50-day average 102.21 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 11-30 10:01 ET to 11-30 10:05 ET; 286 of 286 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-11-30: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 16 with a passing contract
- Score in brackets: SLV (7), XLI (7), NFLX (7), XE (7), BIDU (7), MP (7), IREN (7), BCS (7), KGC (7), HAL (7), WMB (7), ETHA (6), SLB (6), APH (6), CSCO (6), SNAP (6)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 23
- Calls (Score/Max): DIS (7/7), PHG (7/7), XLY (6/6), SBUX (6/6), PEP (6/6), ZIM (5/5), LULU (5/5)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 259 of 282 setups
- spread over the limit (179): ABT C (spread 20%), ACAD P (spread 137%), ACHC C (OI 99, spread 39%), ADAM P (OI 25, spread 23%), ADPT C (OI 44, spread 76%), AEE C (OI 25, spread 23%), AEO C (OI 77, spread 17%), AER C (OI 17, spread 22%), AGI P (OI 48, spread 14%), AIG C (OI 278, spread 45%), ALH C (OI 7, spread 39%), ALKS C (OI 1, spread 38%), ALM P (OI 21, spread 27%), AMTM C (OI 58, spread 97%), APLD P (OI 0, spread 12%), APLE C (OI 358, spread 58%), AROC P (OI 2, spread 21%), AS C (OI 214, spread 18%), ASST P (spread 15%), ATAT C (OI 7, spread 58%), AVAH P (OI 7, spread 30%), AXTA C (OI 4, spread 93%), BALL C (OI 308, spread 34%), BBIO C (OI 29, spread 20%), BCRX P (OI 2, spread 83%), BEKE C (spread 14%), BEN C (OI 34, spread 36%), BIRK C (OI 96, spread 40%), BKR P (spread 10%), BMNR P (spread 9%), BMRN C (OI 64, spread 23%), BN C (OI 163, spread 27%), BROS P (OI 109, spread 11%), BRSL P (OI 6, spread 41%), BTU P (OI 163, spread 13%), BXDC P (OI 0, spread 164%), CARS C (OI 5, spread 45%), CFG P (OI 60, spread 17%), CHDN C (OI 32, spread 15%), CIM P (OI 137, spread 8%), COGT C (spread 50%), COO C (OI 46, spread 22%), CP C (OI 101, spread 34%), CRBG C (OI 13, spread 31%), CSX C (spread 13%), CWEN P (OI 4, spread 12%), CYRX C (OI 0, spread 40%), DAN P (OI 1, spread 93%), DAR P (OI 5, spread 20%), DG C (OI 53, spread 12%), DK P (OI 18, spread 21%), DLO P (OI 0, spread 17%), DRS P (OI 145, spread 40%), DX P (spread 21%), EEM P (spread 11%), EHC C (OI 11, spread 25%), EMBC C (OI 80, spread 19%), EMN P (OI 23, spread 15%), EQH C (OI 29, spread 57%), ERO P (OI 0, spread 11%), +119 more in latest.json
- over the cap (55): ABNB C (OI 207, spread 9%, cost $2,097 > cap $1,546), ADBE P (OI 69, spread 11%, cost $4,946 > cap $1,288), AEM P (OI 49, cost $4,404 > cap $1,288), ALGN C (OI 4, spread 21%, cost $2,371 > cap $1,546), AMBA P (OI 68, spread 11%, cost $2,678 > cap $1,288), ANF C (OI 42, spread 10%, cost $3,214 > cap $1,546), AU P (OI 4, spread 15%, cost $2,354 > cap $1,288), AZN C (OI 78, cost $1,691 > cap $1,546), BA P (cost $2,591 > cap $1,288; Feb 19 0.60-0.70 delta: cost $1,766 > cap $1,288), BE P (cost $9,356 > cap $1,288; Feb 19 0.60-0.70 delta: cost $5,838 > cap $1,288), BJ P (OI 24, spread 15%, cost $1,439 > cap $1,288), CAKE C (OI 5, spread 13%, cost $1,968 > cap $1,546), COIN P (cost $3,871 > cap $1,288; Feb 19 0.60-0.70 delta: cost $2,922 > cap $1,288), CROX C (OI 33, spread 12%, cost $2,384 > cap $1,546), DASH P (OI 419, cost $3,726 > cap $1,288), DKS C (spread 13%, cost $2,084 > cap $1,546), DLTR C (OI 130, spread 17%, cost $1,887 > cap $1,546), DOV C (OI 76, spread 19%, cost $1,914 > cap $1,546), DTM P (OI 0, spread 38%, cost $1,288 > cap $1,288), DUOL C (OI 2, spread 9%, cost $3,376 > cap $1,546), ESTC P (OI 0, spread 11%, cost $2,581 > cap $1,288), FUTU P (OI 1, spread 10%, cost $3,275 > cap $1,288), HON C (OI 376, spread 12%, cost $2,141 > cap $1,546), HUBS P (OI 21, spread 8%, cost $6,958 > cap $1,288), ICHR P (OI 38, spread 13%, cost $2,104 > cap $1,288), ICLR C (OI 9, spread 11%, cost $3,654 > cap $1,546), ILMN P (OI 30, cost $5,848 > cap $1,288), IT P (OI 0, cost $4,308 > cap $1,288), IWM P (cost $2,444 > cap $1,288; Feb 19 0.60-0.70 delta: cost $1,969 > cap $1,288), JCI P (OI 24, spread 10%, cost $2,068 > cap $1,288), KMX P (OI 159, cost $1,296 > cap $1,288), KYMR C (OI 1, spread 17%, cost $2,961 > cap $1,546), LHX C (OI 52, spread 11%, cost $2,716 > cap $1,546), MRK P (spread 11%, cost $1,887 > cap $1,288), MS P (spread 10%, cost $2,216 > cap $1,288), MSTR P (cost $3,136 > cap $1,288), MTZ P (OI 185, cost $5,929 > cap $1,288), NBIS P (cost $5,334 > cap $1,288; Feb 19 0.60-0.70 delta: cost $5,112 > cap $1,288), NBIX C (OI 12, spread 22%, cost $2,009 > cap $1,546), NEM P (spread 8%, cost $2,281 > cap $1,288), NTAP P (OI 266, cost $4,478 > cap $1,288), ON P (OI 93, spread 10%, cost $2,077 > cap $1,288), PSX P (OI 47, cost $4,181 > cap $1,288), RDDT P (cost $3,125 > cap $1,288; Feb 19 0.60-0.70 delta: OI 246, cost $3,064 > cap $1,288), RGEN P (OI 0, spread 8%, cost $4,766 > cap $1,288), RNG P (OI 1, spread 14%, cost $2,351 > cap $1,288), ROST P (OI 15, cost $2,526 > cap $1,288), RVMD P (OI 5, cost $4,464 > cap $1,288), STT P (OI 111, spread 12%, cost $2,244 > cap $1,288), TKR P (OI 8, spread 13%, cost $1,851 > cap $1,288), TXRH C (OI 69, spread 16%, cost $2,088 > cap $1,546), VRSK C (OI 11, spread 13%, cost $2,318 > cap $1,546), WSM P (OI 46, cost $3,516 > cap $1,288), XLK P (spread 8%, cost $2,309 > cap $1,288), ZM P (spread 11%, cost $1,897 > cap $1,288)
- no strike at 0.50-0.70 delta (14): AMH C (no strike at 0.50-0.70 delta (nearest 30C +0.77, 35C +0.35, Mar 19)), BBVA P (no strike at 0.50-0.70 delta (nearest 25P -0.48, 30P -0.71, Apr 16)), CCC C (no strike at 0.50-0.70 delta (nearest 5C +0.84, 6C +0.77, Mar 19)), INSM C (no strike at 0.50-0.70 delta (nearest 165C +0.80, 170C +0.74, Mar 19)), ITUB C (no strike at 0.50-0.70 delta (nearest 7C +0.71, 8C +0.49, Mar 19)), MFG P (no strike at 0.50-0.70 delta (nearest 10P -0.43, 15P -0.73, Apr 16)), NTST C (no strike at 0.50-0.70 delta (nearest 17.5C +0.88, 20C +0.49, May 21)), RXO C (no strike at 0.50-0.70 delta (nearest 22.5C +0.88, 25C +0.82, May 21)), RYN C (no strike at 0.50-0.70 delta (nearest 20C +0.72, 22.5C +0.43, May 21)), SLDE P (no strike at 0.50-0.70 delta (nearest 25P -0.50, 28.5P -0.71, Apr 16)), SLN C (no strike at 0.50-0.70 delta (nearest 15C +0.92, 17.5C +0.76, Apr 16)), SPNT C (no strike at 0.50-0.70 delta (nearest 22.5C +0.84, 25C +0.71, Apr 16)), SSYS P (no strike at 0.50-0.70 delta (nearest 7.5P -0.76, 17.5P -0.87, Mar 19)), SVC P (no strike at 0.50-0.70 delta (nearest 7.5P -0.81, 10P -0.89, Mar 19))
- open interest under 500 (5): CSIQ P (OI 110), MT P (OI 219 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), SNY C (OI 427 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), WOLF P (OI 233), XHB C (OI 373)
- no option chain (4): CLM P, DV C, OTF P, USA P
- other (2): MFIC C (no IV/delta for the Mar 19 quotes), SUZ C (no IV/delta for the Mar 19 quotes)

## Puts within 5% of the 52-week low (shadow log only): 8
- BXSL (spread over the limit), FUBO (spread over the limit), GOOG (over the cap), GOOGL (over the cap), IBIT (Mar 19 39P 6.75/7.15, OI 7,500), INVA (spread over the limit), WB (spread over the limit), YPF (spread over the limit)

## Shadow test (automatic; never orders)
- 76 open, 41 closed (average -12.4% a trade, 11 wins). Last updated 2026-11-30. Full tables: results/shadow.md
- This run: 4 closed (BA +0%, FTNT -71%, IWM -7%, XRAY -39%), 9 opened (XLI P 8, BCS P 8, KGC P 8, WMB P 8, ETHA P 7, SLB P 7, XLY C 6, SBUX C 6, ZIM C 5), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (8 of 20 closed trades scoring 7+, average -37.6%)
- Puts scoring 7+ vs the random benchmark: not yet (17 of 20 closed trades scoring 7+, average +3.5%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 171)
- NTSK 28.5: above 20d high 26.44 but vol 1.30x
- TME 10.1: above 20d high 9.56 but vol 1.23x
- WTRG 46.64: above 20d high 46.23 but vol 1.22x
- HLF 17.77: above 20d high 16.75 but vol 1.18x
- SBS 5.41: above 20d high 4.98 but vol 1.15x
- BUD 78.46: below 20d low 79.07 but vol 1.04x
- STNE 8.1: above 20d high 8.01 but vol 1.01x
- FLYW 23.74: above 20d high 23.26 but vol 0.98x
- CUZ 30.41: above 20d high 30.34 but vol 0.97x
- WSE 11.81: above 20d high 11.68 but vol 0.95x
- LFTO 26.14: above 20d high 24.46 but vol 0.93x
- SYM 38.7: above 20d high 38.02 but vol 0.90x
- CHTR 153.87: above 20d high 147.27 but vol 0.87x
- PAGS 8.27: above 20d high 8.07 but vol 0.85x
- EROC 5.37: below 20d low 5.60 but vol 0.80x
- HPQ 32.15: above 20d high 31.83 but vol 0.79x
- G 45.06: above 20d high 44.28 but vol 0.72x
- EBAY 113.33: below 20d low 113.77 but vol 0.72x
- EXLS 45.76: above 20d high 45.10 but vol 0.71x
- VIV 12.9: above 20d high 12.44 but vol 0.69x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-11-27 (left out of the ranking): 5 (BIPC, ITGR, LXFR, ROKU, UTZ)
- Too little history: 16 (ACCV (only 38 bars), ACHV (only 9 bars), ADRX (only 45 bars), AIOK (only 35 bars), BKH (only 7 bars), CBSH (only 0 bars), CTY (only 30 bars), ETRA (only 50 bars), HYAC (only 14 bars), IAM (only 31 bars), KVUE (only 1 bars), LYCA (only 25 bars), NWE (only 2 bars), PCRX (only 1 bars), VYLR (only 41 bars), XIII (only 50 bars))
- Option chains: 286 read from Public's API (market data only), 4 missing (CLM, DV, OTF, USA); Cboe rate-limit retries 0; option step took 238s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 71 names needed a date, 71 looked up today (the rest reused from the last 2 days), 0 failed, 71 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 24 names checked; failed for APH, BCS, BIDU, CSCO, DIS, ETHA, HAL, IBIT, IREN, KGC, LULU, MP, NFLX, PEP, PHG
