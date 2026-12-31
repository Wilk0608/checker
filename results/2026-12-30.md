# Setup scan: final bars of 2026-12-30
Run 2026-12-31 10:00 ET | scanned 2,508 | passed price $5-275 and 20-day avg vol 1M+: 1,447 | setups 212 (calls 70, puts 142) | contract passes the option rules: 10 | SPY 3M -4.3%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-30): SPY 729.61 is below its 50-day average (736.67) and below its 200-day (738.07); QQQ 669.63 is below its 50-day average (670.18) and below its 200-day (689.71); VIX 16.82 (17.35 five sessions earlier). Fed signals: 0 of 3 easing (3-month T-bill 4.3% vs 4.03% three months ago (rising: tightening); 10-year 5.06% vs its 50-day average 4.98% (above: tightening); dollar index 107.0 vs its 50-day average 103.97 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (0 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-31 10:02 ET to 12-31 10:05 ET; 207 of 207 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-31: 2027-04-16 expiration (first monthly 90+ days out), time stop 2027-03-25; if that doesn't fit the cap, 2027-03-19 with time stop 2027-02-26. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 3 with a passing contract
- Score in brackets: SOFI (7), DAR (6), DOW (5)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 10
- Calls (Score/Max): RBRK (8/8), S (8/8), MO (7/7), UPS (7/7), DOCU (7/7), ZETA (6/6), UUUU (4/4)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 178 of 188 setups
- spread over the limit (92): ABX P (OI 30, spread 29%), AFL P (OI 1, spread 29%), ALM C (OI 26, spread 40%), ALOY C (spread 31%), AMPL C (spread 32%), APG C (OI 48, spread 37%), APTV P (OI 74, spread 20%), ARCO P (OI 110, spread 58%), ARR P (OI 64, spread 11%), ARXS C (OI 0, spread 25%), ATAT P (OI 0, spread 56%), AVPT C (spread 11%), AVTR P (OI 10, spread 40%), BB C (spread 18%), BBVA P (OI 239, spread 44%), BCRX P (OI 53, spread 130%), BN C (OI 168, spread 31%), BTSG C (OI 29, spread 33%), BWA P (OI 2, spread 18%), CAI P (OI 5, spread 56%), CAL P (OI 7, spread 39%), CGEM P (OI 2, spread 133%), CMBT C (OI 28, spread 41%), CNX P (OI 23, spread 34%), COLD C (spread 50%), CRBG P (OI 7, spread 29%), CRC P (OI 4, spread 25%), CVE P (OI 33, spread 22%), DNOW P (OI 2, spread 130%), EQH P (OI 0, spread 37%), EQPT C (spread 38%), EWBC P (OI 13, spread 23%), FIGS P (OI 6, spread 23%), FIS P (spread 8%), FITB P (OI 67, spread 15%), FLR C (OI 31, spread 14%), FWRG C (OI 393, spread 36%), GXO C (OI 36, spread 26%), HAPN P (OI 45, spread 52%), HBAN P (OI 225, spread 54%), HUBG P (OI 1, spread 49%), IP P (OI 10, spread 29%), IVZ P (OI 0, spread 33%), KRC P (OI 0, spread 24%), LKQ P (OI 5, spread 21%), MFG P (OI 105, spread 27%), MGA P (OI 0, spread 21%), MMED C (OI 5, spread 125%), MRSH C (OI 14, spread 27%), MUFG P (OI 478, spread 43%), NAVN C (spread 21%), NFG P (OI 38, spread 22%), NMR P (OI 2, spread 24%), NTR P (OI 0, spread 14%), NVAX P (OI 173, spread 41%), OMF P (OI 13, spread 25%), ORI P (OI 83, spread 46%), OVV P (OI 321, spread 27%), PAGS P (OI 145, spread 36%), PBI P (OI 0, spread 40%), +32 more in latest.json
- no listed monthly (40): ACHC C (OI 86, spread 47%), AHCO C (OI 159, spread $0.70), APO P (OI 421, spread 12%, cost $1,506 > cap $1,288), ARQT C (OI 26, spread 36%), AVAV C (OI 249, spread 12%, cost $2,166 > cap $1,546), BCS P (spread 15%), BDX C (spread 16%), BNY P (OI 181, spread 19%, cost $1,331 > cap $1,288), BWIN C (no listed monthly 90+ days out; no IV/delta for the Mar 19 quotes), CAG P (spread 15%), CBRE C (OI 6, spread 15%), CE P (OI 80, spread 18%), CHDN C (OI 32, spread 19%), CIM P (OI 85, spread 70%), CM P (OI 18, spread 24%), ECVT P (OI 21, spread $0.45), EEM P (spread 12%), FER C (OI 249, spread 46%), GIL P (OI 36, spread 25%), HIG P (OI 10, spread 24%), HON C (OI 457, spread 13%, cost $2,026 > cap $1,546), HSBC P (spread 10%, cost $1,544 > cap $1,288), JEF P (OI 26, spread 22%), KBR C (OI 33, spread 32%), KNTK C (spread 109%), LVS P (spread 10%), MET P (OI 258, spread 21%), MNST P (OI 373, spread 11%), NDAQ C (OI 168, spread 20%), PAYS C (spread 16%), PRU P (OI 289, spread 21%), RYAAY C (OI 373, spread 40%), SFM P (OI 392 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), ST P (OI 2, spread 80%), SYF P (OI 37, spread 21%), TEAM P (OI 207, cost $3,384 > cap $1,288), TEVA P (OI 0, spread 8%), TFC P (spread 14%), USB P (spread 11%), VET P (OI 270, spread 67%)
- over the cap (29): AEM P (OI 44, cost $3,943 > cap $1,288), BA P (OI 178, cost $2,121 > cap $1,288), BG P (OI 368, spread 14%, cost $1,801 > cap $1,288), C P (OI 102, cost $1,302 > cap $1,288), CF P (OI 0, spread 21%, cost $1,764 > cap $1,288), CHRW C (OI 14, spread 13%, cost $1,918 > cap $1,546), DLTR C (OI 7, spread 11%, cost $2,120 > cap $1,546), GPC P (OI 0, spread 16%, cost $2,121 > cap $1,288), HSY C (OI 13, spread 14%, cost $1,744 > cap $1,546), HTFL P (OI 1, spread 19%, cost $1,474 > cap $1,288), ICE C (OI 1, spread 12%, cost $1,661 > cap $1,546), LDOS C (OI 20, spread 10%, cost $2,148 > cap $1,546), MMM C (OI 119, spread 9%, cost $1,644 > cap $1,546), MRK P (OI 198, spread 13%, cost $1,691 > cap $1,288), MS P (cost $2,080 > cap $1,288; Mar 19 0.60-0.70 delta: spread 8%, cost $1,985 > cap $1,288), ODFL P (OI 6, spread 27%, cost $2,681 > cap $1,288), OKTA C (OI 230, cost $5,980 > cap $1,546), ORKA C (OI 0, spread 17%, cost $2,538 > cap $1,546), OXM P (OI 40, spread 18%, cost $1,391 > cap $1,288), PNC P (OI 0, spread 9%, cost $3,446 > cap $1,288), PNFP P (OI 0, spread 26%, cost $1,301 > cap $1,288), Q P (OI 90, spread 10%, cost $2,834 > cap $1,288), RJF P (OI 0, spread 16%, cost $1,821 > cap $1,288), RVMD P (OI 21, cost $4,661 > cap $1,288), SCCO P (cost $5,874 > cap $1,288; Mar 19 0.60-0.70 delta: OI 162, spread 14%, cost $2,854 > cap $1,288), STT P (OI 0, spread 12%, cost $2,414 > cap $1,288), STZ P (OI 110, spread 14%, cost $1,656 > cap $1,288), TWLO P (OI 115, cost $4,334 > cap $1,288), W P (OI 0, spread 10%, cost $2,840 > cap $1,288)
- no strike at 0.50-0.70 delta (10): AEG C (no strike at 0.50-0.70 delta (nearest 5C +0.95, 7.5C +0.82, Apr 16)), EPRT C (no strike at 0.50-0.70 delta (nearest 25C +0.82, 30C +0.37, Apr 16)), GNTX P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 20P -0.50, 22.5P -0.78, Mar 19)), LILAK C (no strike at 0.50-0.70 delta (nearest 5C +0.98, 7.5C +0.87, Apr 16)), MTG P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 25P -0.35, 30P -0.79, Mar 19)), NMRK P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 12.5P -0.72, 15P -0.83, Mar 19)), PK C (no strike at 0.50-0.70 delta (nearest 15C +0.70, 17.5C +0.35, Apr 16)), RELX C (no strike at 0.50-0.70 delta (nearest 40C +0.73, 45C +0.43, Apr 16)), SGRY C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 17.5C +0.93, 20C +0.92, Mar 19)), WLTH P (no strike at 0.50-0.70 delta (nearest 10P -0.42, 12.5P -0.70, May 21))
- open interest under 500 (4): GTES P (OI 1), LYFT P (OI 134 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), MP C (OI 4 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), UTI C (OI 374 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))
- no option chain (3): CRF P, GAB P, USA P

## Puts within 5% of the 52-week low (shadow log only): 24
- ALB (over the cap), BFAM (no listed monthly), BIDU (Mar 19 65P 8.95/9.50, OI 2,658), BURL (no listed monthly), BXDC (no strike at 0.50-0.70 delta), CFG (spread over the limit), COF (no listed monthly), EMN (spread over the limit), ETOR (spread over the limit), EXE (spread over the limit), FIVE (over the cap), HLMN (no strike at 0.50-0.70 delta), LINE (spread over the limit), MDU (no strike at 0.50-0.70 delta), MLI (spread over the limit), OTF (no option chain), PDO (no option chain), RCUS (spread over the limit), RF (spread over the limit), SRE (spread over the limit), STNE (spread over the limit), UGI (spread over the limit), UNG (Apr 16 11P 2.76/2.85, OI 7,308), WAL (spread over the limit)

## Shadow test (automatic; never orders)
- 127 open, 93 closed (average -17.1% a trade, 28 wins). Last updated 2026-12-31. Full tables: results/shadow.md
- This run: 0 closed, 0 opened, 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (20 closed, average -41.9% vs benchmark +3%, gap -44.9% against 2 standard errors 25.1%)
- Puts scoring 7+ vs the random benchmark: not yet (43 closed, average +3.2% vs benchmark -7%, gap +10.2% against 2 standard errors 35.8%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 204)
- ABT 111.44: above 20d high 108.03 but vol 1.46x
- SILJ 19.61: below 20d low 20.10 but vol 1.45x
- GEN 34.86: above 20d high 33.33 but vol 1.45x
- UPWK 6.72: below 20d low 6.90 but vol 1.41x
- HE 7.3: below 20d low 7.41 but vol 1.38x
- BABA 81.58: below 20d low 81.68 but vol 1.38x
- EWTX 40.67: below 20d low 41.69 but vol 1.34x
- FSLY 21.67: above 20d high 21.17 but vol 1.30x
- VIR 8.47: below 20d low 8.66 but vol 1.28x
- RPD 23.9: above 20d high 22.76 but vol 1.28x
- TLS 12.65: above 20d high 12.55 but vol 1.26x
- JBS 14.27: above 20d high 13.84 but vol 1.26x
- REPL 22.85: below 20d low 22.94 but vol 1.21x
- PLTR 212.92: above 20d high 208.53 but vol 1.20x
- TENB 62.28: above 20d high 59.51 but vol 1.19x
- WT 17.03: below 20d low 17.53 but vol 1.18x
- DFH 5.95: below 20d low 6.15 but vol 1.16x
- ETSY 68.84: below 20d low 71.73 but vol 1.15x
- QMCO 22.96: above 20d high 22.10 but vol 1.14x
- EVV 8.21: below 20d low 8.23 but vol 1.13x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-30 (left out of the ranking): 0
- Too little history: 32 (ACCV (only 60 bars), ACHV (only 16 bars), ADRX (only 67 bars), AES (only 1 bars), AIOK (only 57 bars), BEPC (only 1 bars), BIPC (only 1 bars), BKH (only 1 bars), CTY (only 52 bars), DSGR (only 3 bars), DV (only 1 bars), HYAC (only 36 bars), HZO (only 1 bars), IAM (only 53 bars), IPXG (only 1 bars), IRDM (only 1 bars), ITGR (only 1 bars), KVUE (only 1 bars), LXFR (only 1 bars), LYCA (only 47 bars))
- Option chains: 207 read from Public's API (market data only), 5 missing (CRF, GAB, OTF, PDO, USA); Cboe rate-limit retries 0; option step took 189s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 114 names needed a date, 112 looked up today (the rest reused from the last 2 days), 0 failed, 114 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 12 names checked; failed for BIDU, DAR, DOCU, DOW, MO, RBRK, S, SOFI, UNG, UPS, UUUU, ZETA
