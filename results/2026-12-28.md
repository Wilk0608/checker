# Setup scan: final bars of 2026-12-28
Run 2026-12-29 10:00 ET | scanned 2,509 | passed price $5-275 and 20-day avg vol 1M+: 1,460 | setups 237 (calls 105, puts 132) | contract passes the option rules: 14 | SPY 3M -3.5%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-28): SPY 738.58 is above its 50-day average (737.95) and above its 200-day (737.4); QQQ 678.67 is above its 50-day average (671.86) and below its 200-day (688.96); VIX 15.43 (17.39 five sessions earlier). Fed signals: 0 of 3 easing (3-month T-bill 4.31% vs 4.06% three months ago (rising: tightening); 10-year 5.04% vs its 50-day average 4.99% (above: tightening); dollar index 106.4 vs its 50-day average 103.77 (above: tightening)).

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (0 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-29 10:01 ET to 12-29 10:06 ET; 236 of 236 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-29: 2027-04-16 expiration (first monthly 90+ days out), time stop 2027-03-25; if that doesn't fit the cap, 2027-03-19 with time stop 2027-02-26. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 7 with a passing contract
- Score in brackets: USO (7), NKE (7), UBER (6), NOW (6), USB (6), IBIT (6), XYZ (4)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 14
- Calls (Score/Max): MO (7/7), PDD (7/7), UPS (7/7), RBLX (6/6), GEHC (6/6), SNY (5/5), NVO (5/5)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 211 of 225 setups
- spread over the limit (116): AAL P (OI 64, spread 11%), ABX P (OI 106, spread 41%), AGLT C (spread 15%), ALM C (OI 26, spread 90%), ALOY C (OI 331, spread 11%), AMRZ C (spread 22%), APA P (spread 9%), APG C (OI 48, spread 30%), ARCO P (OI 110, spread 58%), AUB P (OI 8, spread 138%), BANC P (OI 48, spread 81%), BAX C (OI 159, spread 31%), BCRX P (OI 53, spread 129%), BEKE C (spread 20%), BEN P (OI 17, spread 22%), BFLY P (OI 313, spread 10%), BN C (OI 133, spread 31%), BRX C (OI 24, spread 32%), BSY P (OI 11, spread 60%), BTSG C (OI 28, spread 33%), CAI P (OI 5, spread 61%), CC P (OI 99, spread 34%), CFG P (OI 23, spread 27%), CGEM P (OI 47, spread 74%), CHPT C (OI 132, spread 44%), CLDX P (OI 0, spread 30%), CNX P (OI 23, spread 37%), CP C (OI 63, spread 15%), CRGY P (spread 31%), CUBE C (OI 18, spread 89%), CVE P (OI 0, spread 24%), D C (OI 370, spread 56%), DTE C (OI 42, spread 60%), DUK C (spread 29%), EMN P (OI 0, spread 14%), ES C (OI 202, spread 45%), ESI P (OI 0, spread 21%), EVC C (OI 34, spread 31%), EXLS C (OI 203, spread 28%), FITB P (OI 67, spread 15%), FLS C (OI 15, spread 29%), FSK P (OI 132, spread 43%), FWRG C (OI 29, spread 92%), HAFN P (OI 0, spread 178%), HAWK C (OI 375, spread 21%), HBAN P (spread 44%), HSAI C (OI 104, spread 53%), HUBG P (OI 234, spread 8%), HUN P (OI 17, spread 32%), ICE C (OI 31, spread 16%), IE P (OI 269, spread 21%), IP P (OI 10, spread 21%), IVZ P (OI 0, spread 18%), KIM C (OI 85, spread 49%), KODK C (spread 18%), KR C (OI 282, spread 15%), LAND P (spread 20%), LILAK C (OI 7, spread 82%), MFG P (OI 105, spread 70%), MGA P (OI 0, spread 25%), +56 more in latest.json
- no listed monthly (52): AHCO C (OI 159, spread $0.70), AKR C (no listed monthly 90+ days out; no IV/delta for the Mar 19 quotes), AMRX C (spread 108%), BCS P (spread 17%), BDX C (spread 21%), BNY P (OI 181, spread 25%), BRKR P (OI 11, spread 26%), BRO C (OI 32, spread 40%), CAG P (spread 11%), CG P (OI 154, spread 26%), CHDN C (OI 32, spread 24%), CMS C (OI 87, spread 45%), COF P (OI 429, cost $1,796 > cap $1,288), DOW P (spread 17%), EEM P (spread 15%), EXR C (OI 67, spread 38%), EZPW P (OI 99, spread 35%), FANG P (OI 307, spread 9%, cost $1,811 > cap $1,288), FDXF C (OI 73, spread 24%), FER C (OI 249, spread 19%), FNF C (OI 0, spread 29%), HON C (spread 12%, cost $1,654 > cap $1,546), HSBC P (spread 9%, cost $1,438 > cap $1,288), JD C (spread 16%), KNTK C (spread 182%), MET P (OI 414, spread 15%), MKC C (OI 251, spread 15%), MTDR P (OI 45, spread 22%), NDAQ C (OI 303, spread 14%), NOG P (OI 130, spread 25%), ORA P (OI 84, spread 22%), PAYS C (spread 18%), PEG C (OI 265, spread 65%), PRU P (OI 289, spread 28%), RSKD C (spread 31%), SFM P (OI 395, spread 11%), SN C (OI 16, spread 9%, cost $3,663 > cap $1,546), SSL P (OI 385, spread 14%), ST P (OI 25, spread 52%), SUNB C (OI 421, spread 21%), SWBI C (OI 344, spread 28%), SYF P (OI 37, spread 24%), TAC C (spread 47%), TCOM C (OI 390, spread 31%), TFC P (spread 17%), THO P (OI 33, spread 29%), VET P (spread 30%), WHR P (OI 357, spread 11%), XLC C (OI 175, spread 23%), XLY C (spread 12%), ZBH C (OI 97, spread 16%), ZETA C (spread 21%)
- over the cap (29): AAON C (OI 252, spread 15%, cost $1,651 > cap $1,546), ADBE P (OI 92, spread 9%, cost $2,874 > cap $1,288), BA P (OI 59, cost $2,585 > cap $1,288), CF P (OI 0, spread 12%, cost $2,061 > cap $1,288), CHRW C (OI 14, spread 18%, cost $1,764 > cap $1,546), COCO P (OI 40, spread 18%, cost $1,306 > cap $1,288), DNTH C (OI 0, spread 27%, cost $1,881 > cap $1,546), ELF P (OI 115, spread 8%, cost $3,298 > cap $1,288), ESTC P (OI 0, spread 11%, cost $2,084 > cap $1,288), EWBC P (OI 0, spread 26%, cost $1,291 > cap $1,288), EXPD C (OI 0, spread 17%, cost $2,171 > cap $1,546), GPC P (OI 0, spread 15%, cost $1,978 > cap $1,288), HAS P (OI 60, spread 16%, cost $1,601 > cap $1,288), HTFL P (OI 1, spread 18%, cost $1,421 > cap $1,288), ITT C (OI 38, spread 16%, cost $2,236 > cap $1,546), LDOS C (OI 20, spread 10%, cost $2,001 > cap $1,546), MRK P (OI 198, cost $1,584 > cap $1,288), OC C (OI 84, spread 15%, cost $1,911 > cap $1,546), ODFL P (OI 6, spread 27%, cost $2,531 > cap $1,288), PFG P (OI 27, spread 27%, cost $1,364 > cap $1,288), PNC P (OI 0, spread 10%, cost $3,146 > cap $1,288), Q P (OI 90, spread 11%, cost $2,718 > cap $1,288), RJF P (OI 3, spread 18%, cost $1,958 > cap $1,288), SCCO P (OI 37, cost $5,778 > cap $1,288), TECK P (OI 2, spread 32%, cost $1,368 > cap $1,288), TWLO P (OI 115, cost $4,534 > cap $1,288), VST C (OI 463, cost $1,743 > cap $1,546), XOP P (OI 0, spread 10%, cost $2,271 > cap $1,288), XPO C (OI 10, spread 11%, cost $3,174 > cap $1,546)
- no strike at 0.50-0.70 delta (13): CARS C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 12.5C +0.89, 15C +0.86, Mar 19)), DHC C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 5C +0.91, 7.5C +0.75, Mar 19)), EPRT C (no strike at 0.50-0.70 delta (nearest 25C +0.93, 30C +0.43, Apr 16)), GNW P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 7P -0.39, 8P -0.75, Mar 19)), GRFS P (no strike at 0.50-0.70 delta (nearest 7P -0.44, 9P -0.75, May 21)), HE P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 9P -0.72, 10P -0.80, Mar 19)), HTHT C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 50C +0.73, 55C +0.50, Mar 19)), ITUB P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 7P -0.48, 8P -0.42, Mar 19)), NTST C (no strike at 0.50-0.70 delta (nearest 17.5C +0.80, 20C +0.49, May 21)), PUK P (no strike at 0.50-0.70 delta (nearest 25P -0.43, 30P -0.77, May 21)), RELX C (no strike at 0.50-0.70 delta (nearest 40C +0.72, 45C +0.43, Apr 16)), SGRY C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 17.5C +0.96, 20C +0.95, Mar 19)), XRAY P (no strike at 0.50-0.70 delta (nearest 7.5P -0.38, 10P -0.74, Apr 16))
- open interest under 500 (1): MMM C (OI 100 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))

## Puts within 5% of the 52-week low (shadow log only): 12
- BABA (Apr 16 90P 11.30/12.15, OI 628), BBWI (spread over the limit), BIDU (no listed monthly), BURL (no listed monthly), EXE (spread over the limit), FIVE (over the cap), LEN (over the cap), MHD (no option chain), RCUS (spread over the limit), SRE (spread over the limit), UNG (Apr 16 11P 2.36/2.55, OI 6,838), VALE (no listed monthly)

## Shadow test (automatic; never orders)
- 122 open, 92 closed (average -17.3% a trade, 28 wins). Last updated 2026-12-29. Full tables: results/shadow.md
- This run: 2 closed (SLB +11%, RUN -27%), 3 opened (GEHC C 6, UNG P 6, NVO C 5), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (20 closed, average -41.9% vs benchmark +3%, gap -44.9% against 2 standard errors 25.1%)
- Puts scoring 7+ vs the random benchmark: not yet (42 closed, average +3.3% vs benchmark -7%, gap +10.3% against 2 standard errors 36.7%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 129)
- STZ 130.92: below 20d low 132.92 but vol 1.44x
- ANF 193.04: above 20d high 191.37 but vol 1.44x
- SHAK 63.47: below 20d low 64.04 but vol 1.41x
- DLB 50.56: below 20d low 50.71 but vol 1.36x
- WRBY 18.33: below 20d low 18.70 but vol 1.32x
- KC 6.47: below 20d low 6.67 but vol 1.27x
- LADR 9.4: above 20d high 9.31 but vol 1.24x
- DLTR 153.58: above 20d high 152.82 but vol 1.18x
- RVLV 18.69: below 20d low 19.02 but vol 1.17x
- YMM 8.88: below 20d low 9.09 but vol 1.14x
- UTI 27.0: above 20d high 26.93 but vol 1.10x
- SBH 16.5: below 20d low 16.64 but vol 1.09x
- HTGC 16.17: above 20d high 16.10 but vol 1.03x
- MTZ 193.76: above 20d high 192.57 but vol 1.02x
- TLS 12.1: above 20d high 11.81 but vol 1.00x
- DEI 10.1: above 20d high 10.08 but vol 0.98x
- RH 55.06: below 20d low 56.18 but vol 0.95x
- VIR 8.74: below 20d low 8.84 but vol 0.94x
- CHA 14.3: above 20d high 14.24 but vol 0.94x
- QURE 18.73: below 20d low 19.09 but vol 0.93x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-28 (left out of the ranking): 0
- Too little history: 31 (ACCV (only 58 bars), ACHV (only 16 bars), ADRX (only 65 bars), AES (only 1 bars), AIOK (only 55 bars), BEPC (only 1 bars), BIPC (only 1 bars), BKH (only 1 bars), CTY (only 50 bars), DSGR (only 3 bars), DV (only 1 bars), HYAC (only 34 bars), HZO (only 1 bars), IAM (only 51 bars), IPXG (only 1 bars), IRDM (only 1 bars), ITGR (only 1 bars), KVUE (only 1 bars), LXFR (only 1 bars), LYCA (only 45 bars))
- Option chains: 236 read from Public's API (market data only), 1 missing (MHD); Cboe rate-limit retries 0; option step took 183s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 110 names needed a date, 0 looked up today (the rest reused from the last 2 days), 0 failed, 110 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 16 names checked; failed for BABA, GEHC, IBIT, MO, NKE, NOW, NVO, PDD, RBLX, SNY, UBER, UNG, UPS, USB, USO
