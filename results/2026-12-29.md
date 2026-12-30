# Setup scan: final bars of 2026-12-29
Run 2026-12-30 10:00 ET | scanned 2,508 | passed price $5-275 and 20-day avg vol 1M+: 1,469 | setups 222 (calls 99, puts 123) | contract passes the option rules: 17 | SPY 3M -3.7%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-29): SPY 736.27 is below its 50-day average (737.41) and below its 200-day (737.77); QQQ 674.72 is above its 50-day average (671.15) and below its 200-day (689.36); VIX 15.55 (17.0 five sessions earlier). Fed signals: 0 of 3 easing (3-month T-bill 4.32% vs 4.07% three months ago (rising: tightening); 10-year 5.06% vs its 50-day average 4.99% (above: tightening); dollar index 106.81 vs its 50-day average 103.87 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (0 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-30 10:01 ET to 12-30 10:05 ET; 218 of 218 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-30: 2027-04-16 expiration (first monthly 90+ days out), time stop 2027-03-25; if that doesn't fit the cap, 2027-03-19 with time stop 2027-02-26. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 10 with a passing contract
- Score in brackets: DAR (7), USO (7), SOFI (7), NKE (7), MS (6), EEM (6), IBIT (6), EQT (6), SFM (5), DOW (5)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 17
- Calls (Score/Max): MO (8/8), UPS (7/7), XLU (5/5), GEHC (5/5), SNY (5/5), NVO (5/5), UUUU (4/4)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 189 of 206 setups
- spread over the limit (105): AA P (spread 15%), AAL P (OI 24, spread 9%), ABX P (OI 106, spread 39%), AFL P (OI 1, spread 14%), ALM C (OI 26, spread 33%), ALOY C (spread 26%), AMPL C (spread 29%), AMRZ C (spread 30%), APG C (OI 31, spread 57%), ARCO P (OI 110, spread 58%), ARXS C (OI 29, spread 35%), AXTA C (OI 5, spread 106%), BAM C (OI 162, spread 37%), BBVA P (OI 239, spread 40%), BCRX P (OI 189, spread 106%), BEN P (OI 8, spread 34%), BFLY P (OI 192, spread 26%), BN C (OI 133, spread 29%), BRX C (OI 24, spread 27%), BTSG C (OI 28, spread 26%), CAI P (OI 5, spread 55%), CFG P (OI 23, spread 26%), CGEM P (OI 88, spread 65%), CMBT C (OI 28, spread 118%), CNX P (OI 23, spread 31%), CP C (OI 64, spread 19%), CRBG P (OI 8, spread 33%), CRC P (OI 2, spread 36%), CUBE C (OI 18, spread 106%), CVE P (OI 0, spread 23%), DTE C (OI 42, spread 54%), DUK C (spread 23%), EMN P (OI 0, spread 15%), ES C (OI 233, spread 36%), ESI P (OI 1, spread 20%), ETOR P (OI 18, spread 32%), EXLS C (OI 203, spread 28%), EYE C (OI 57, spread 50%), FITB P (OI 67, spread 19%), FLR C (spread 13%), FLS C (OI 15, spread 29%), GO P (OI 1, spread 105%), GRND C (OI 8, spread 40%), GTES P (OI 1, spread 9%), GXO C (OI 34, spread 21%), HAPN P (OI 45, spread 40%), HBAN P (spread 42%), HLMN P (OI 7, spread $0.60), HUBG P (OI 1, spread 20%), HUN P (OI 175, spread 34%), ICE C (OI 31, spread 15%), IE P (OI 270, spread 22%), IVZ P (OI 0, spread 18%), KIM C (OI 85, spread 37%), KODK C (spread 24%), KR C (OI 282, spread 11%), LAND P (spread 22%), LILAK C (OI 7, spread 118%), MFG P (OI 105, spread 108%), MGA P (OI 0, spread 26%), +45 more in latest.json
- no listed monthly (40): AHCO C (OI 159, spread $0.70), AMRX C (spread 181%), ARES C (OI 101, spread 17%), AVAH C (OI 254, spread 31%), AVAV C (OI 249, spread 22%, cost $2,274 > cap $1,546), BCS P (spread 19%), BDX C (spread 22%), BFAM P (OI 4, spread 49%), BNY P (OI 181, spread 16%), BRO C (OI 32, spread 34%), CBRE C (OI 62, spread 14%), CG P (OI 154, spread 27%), CHDN C (OI 32, spread 17%), CM P (OI 40, spread 18%), CMS C (OI 87, spread 53%), EXR C (OI 67, spread 26%), EZPW P (OI 102, spread 62%), FER C (OI 249, spread 39%), FLYW P (OI 130, spread 21%), FNF C (OI 0, spread 27%), GEO C (OI 34, spread 21%), HON C (spread 14%, cost $1,731 > cap $1,546), HSBC P (spread 10%, cost $1,484 > cap $1,288), JEF P (OI 26, spread 30%), KNTK C (spread 183%), LYB P (OI 239, spread 24%), MET P (OI 414, spread 17%), NDAQ C (OI 173, spread 19%), PEG C (OI 265, spread 68%), SSL P (OI 385, spread 15%), ST P (OI 25, spread 33%), SUNB C (OI 143, spread 14%), SWBI C (OI 344, spread 30%), SYF P (OI 37, spread 25%), TAC C (spread 39%), TEAM P (spread 19%, cost $2,826 > cap $1,288), TFC P (spread 14%), USB P (spread 9%), XLY C (spread 10%), ZETA C (spread 11%)
- over the cap (29): ADBE P (OI 168, cost $3,240 > cap $1,288), ALB P (OI 203, spread 8%, cost $2,250 > cap $1,288), AVT P (OI 0, spread 14%, cost $1,714 > cap $1,288), BA P (OI 275, cost $2,345 > cap $1,288), BG P (OI 330, spread 17%, cost $1,481 > cap $1,288), CF P (OI 0, spread 12%, cost $2,081 > cap $1,288), CHRW C (OI 14, spread 20%, cost $1,721 > cap $1,546), DLTR C (OI 7, spread 11%, cost $2,350 > cap $1,546), DNTH C (OI 0, spread 31%, cost $1,681 > cap $1,546), ELF P (OI 114, spread 10%, cost $2,839 > cap $1,288), ESTC P (OI 0, spread 11%, cost $2,574 > cap $1,288), EWBC P (OI 0, spread 19%, cost $1,311 > cap $1,288), EXPD C (OI 0, spread 13%, cost $2,154 > cap $1,546), GPC P (OI 0, spread 16%, cost $2,024 > cap $1,288), HSY C (OI 13, spread 12%, cost $1,934 > cap $1,546), ITT C (OI 38, spread 16%, cost $2,214 > cap $1,546), LDOS C (OI 51, spread 8%, cost $1,814 > cap $1,546), MRK P (OI 198, spread 14%, cost $1,611 > cap $1,288), NOW P (OI 390, cost $2,755 > cap $1,288), ODFL P (OI 6, spread 27%, cost $2,446 > cap $1,288), PNC P (OI 0, cost $3,181 > cap $1,288), Q P (OI 89, spread 11%, cost $3,111 > cap $1,288), RJF P (OI 3, spread 19%, cost $2,106 > cap $1,288), SCCO P (OI 7, cost $5,501 > cap $1,288), STT P (OI 0, spread 13%, cost $2,238 > cap $1,288), TWLO P (OI 115, cost $4,078 > cap $1,288), W P (OI 2, cost $2,965 > cap $1,288), WYFI P (spread 16%, cost $1,436 > cap $1,288), XPO C (OI 1, spread 10%, cost $3,269 > cap $1,546)
- no strike at 0.50-0.70 delta (10): AKR C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 12.5C +1.00, 17.5C +0.98, Mar 19)), GNW P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 7P -0.42, 8P -0.79, Mar 19)), HTHT C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 50C +0.72, 55C +0.50, Mar 19)), NTST C (no strike at 0.50-0.70 delta (nearest 15C +0.92, 20C +0.43, May 21)), PK C (no strike at 0.50-0.70 delta (nearest 15C +0.77, 17.5C +0.41, Apr 16)), PTON C (no strike at 0.50-0.70 delta (nearest 5C +0.71, 6C +0.49, Apr 16)), RELX C (no strike at 0.50-0.70 delta (nearest 40C +0.73, 45C +0.44, Apr 16)), RYAAY C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 55C +0.72, 60C +0.50, Mar 19)), SGRY C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 20C +0.93, 25C +0.87, Mar 19)), WLTH P (no strike at 0.50-0.70 delta (nearest 10P -0.44, 12.5P -0.74, May 21))
- open interest under 500 (3): LYFT P (OI 134 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), PDD C (OI 342 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), SBUX C (OI 300 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))
- no option chain (2): EDHL C, GAB P

## Puts within 5% of the 52-week low (shadow log only): 16
- AUB (spread over the limit), BIDU (no listed monthly), BKNG (over the cap), BURL (no listed monthly), COF (no listed monthly), FIVE (over the cap), HE (no strike at 0.50-0.70 delta), MHD (no option chain), NZF (no option chain), RCUS (spread over the limit), SLM (spread over the limit), SRE (spread over the limit), STNE (spread over the limit), UNG (Apr 16 11P 2.42/2.55, OI 7,218), VALE (Mar 19 10P 0.94/1.03, OI 12,769), WB (spread over the limit)

## Shadow test (automatic; never orders)
- 127 open, 93 closed (average -17.1% a trade, 28 wins). Last updated 2026-12-30. Full tables: results/shadow.md
- This run: 1 closed (ETHA -0%), 6 opened (DAR P 8, MS P 7, SFM P 6, DOW P 6, XLU C 5, UUUU C 4), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (20 closed, average -41.9% vs benchmark +3%, gap -44.9% against 2 standard errors 25.1%)
- Puts scoring 7+ vs the random benchmark: not yet (43 closed, average +3.2% vs benchmark -7%, gap +10.2% against 2 standard errors 35.8%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 149)
- TLS 12.55: above 20d high 12.10 but vol 1.40x
- DOLE 14.24: above 20d high 14.10 but vol 1.40x
- NMZ 8.09: below 20d low 8.10 but vol 1.37x
- OBX 14.64: below 20d low 14.75 but vol 1.33x
- ARVN 5.92: below 20d low 6.09 but vol 1.33x
- TPR 133.83: above 20d high 132.86 but vol 1.31x
- LADR 9.56: above 20d high 9.40 but vol 1.30x
- SILJ 20.1: below 20d low 20.50 but vol 1.28x
- OLMA 7.14: below 20d low 7.22 but vol 1.17x
- FCEL 6.09: below 20d low 6.11 but vol 1.15x
- XE 10.88: above 20d high 10.75 but vol 1.11x
- QURE 18.63: below 20d low 18.73 but vol 1.11x
- BABA 81.68: below 20d low 82.90 but vol 1.10x
- DHT 25.42: above 20d high 24.35 but vol 1.09x
- QMCO 22.1: above 20d high 20.86 but vol 1.08x
- SKHY 117.32: below 20d low 117.46 but vol 1.05x
- DLB 49.18: below 20d low 50.56 but vol 1.04x
- ELAN 25.78: below 20d low 26.33 but vol 1.03x
- TENB 59.51: above 20d high 57.96 but vol 1.01x
- GMRS 12.9: above 20d high 12.84 but vol 1.01x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-29 (left out of the ranking): 0
- Too little history: 32 (ACCV (only 59 bars), ACHV (only 16 bars), ADRX (only 66 bars), AES (only 1 bars), AIOK (only 56 bars), BEPC (only 1 bars), BIPC (only 1 bars), BKH (only 1 bars), CTY (only 51 bars), DSGR (only 3 bars), DV (only 1 bars), HYAC (only 35 bars), HZO (only 1 bars), IAM (only 52 bars), IPXG (only 1 bars), IRDM (only 1 bars), ITGR (only 1 bars), KVUE (only 1 bars), LXFR (only 1 bars), LYCA (only 46 bars))
- Option chains: 218 read from Public's API (market data only), 4 missing (EDHL, GAB, MHD, NZF); Cboe rate-limit retries 0; option step took 173s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 114 names needed a date, 1 looked up today (the rest reused from the last 2 days), 0 failed, 114 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 19 names checked; failed for DAR, DOW, EEM, EQT, GEHC, IBIT, MO, MS, NKE, NVO, SFM, SNY, SOFI, UNG, UPS
