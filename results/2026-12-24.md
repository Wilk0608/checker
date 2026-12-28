# Setup scan: final bars of 2026-12-24
Run 2026-12-28 10:00 ET | scanned 2,507 | passed price $5-275 and 20-day avg vol 1M+: 1,486 | setups 317 (calls 197, puts 120) | contract passes the option rules: 22 | SPY 3M -4.0%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-24): SPY 740.23 is above its 50-day average (738.61) and above its 200-day (737.04); QQQ 680.84 is above its 50-day average (672.84) and below its 200-day (688.55); VIX 14.82 (20.38 five sessions earlier). Fed signals: 0 of 3 easing (3-month T-bill 4.33% vs 4.07% three months ago (rising: tightening); 10-year 5.03% vs its 50-day average 4.99% (above: tightening); dollar index 106.06 vs its 50-day average 103.69 (above: tightening)).

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (0 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-28 09:59 ET to 12-28 10:06 ET; 308 of 308 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-28: 2027-04-16 expiration (first monthly 90+ days out), time stop 2027-03-25; if that doesn't fit the cap, 2027-03-19 with time stop 2027-02-26. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 9 with a passing contract
- Score in brackets: EQT (7), NOW (6), UBER (6), IBIT (6), USO (6), USB (6), BABA (5), COF (5), XYZ (4)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 22
- Calls (Score/Max): AMZN (7/7), MO (7/7), FTNT (7/7), CSCO (7/7), UPS (7/7), PLTR (7/7), NTSK (6/6), CRWV (6/6), WMT (5/5), SNY (5/5), SPCX (5/5), T (5/5), RDDT (3/3)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 286 of 308 setups
- spread over the limit (154): AA P (spread 9%), AGLT C (OI 52, spread 14%), ALM C (OI 22, spread 56%), AMPL C (spread 32%), AMPX C (OI 237, spread 24%), AMRZ C (spread 26%), AMT C (OI 475, spread 22%), AMTM C (spread 91%), APA P (OI 65, spread 8%), APG C (OI 48, spread 50%), AR P (OI 7, spread 8%), ARCO P (OI 110, spread 64%), ARLO C (OI 34, spread 40%), ATEN C (OI 28, spread 9%), AVEX C (OI 178, spread 24%), AVPT C (OI 117, spread 46%), AXGN C (OI 249, spread 30%), AXTA C (OI 5, spread 115%), BAX C (OI 159, spread 32%), BB C (spread 21%), BBNX C (OI 17, spread 89%), BCRX P (OI 53, spread 145%), BEKE C (spread 21%), BG P (OI 486, spread 13%), BGC P (OI 1, spread 43%), BKD C (spread 17%), BN C (OI 133, spread 32%), BSY P (OI 11, spread 24%), BTSG C (OI 28, spread 22%), CAI P (OI 5, spread 59%), CCI C (OI 16, spread 24%), CCL C (spread 14%), CELH C (OI 326, spread 12%), CFG P (OI 23, spread 20%), CGEM P (OI 12, spread 94%), CHPT C (OI 337, spread 41%), CHRW C (OI 14, spread 24%), CLDX P (OI 1, spread 19%), CP C (OI 63, spread 27%), CRC P (OI 4, spread 23%), CRGY P (OI 256, spread 29%), CUBE C (OI 87, spread 81%), CVE P (OI 0, spread 21%), CZR C (OI 10, spread 136%), D C (OI 144, spread 31%), DOX C (OI 62, spread 71%), DRS C (OI 114, spread 32%), DTE C (OI 42, spread 47%), DUK C (spread 19%), ECHO C (OI 170, spread 15%), ED C (OI 65, spread 22%), ERAS C (OI 0, spread 68%), ESI P (OI 1, spread 19%), EVC C (OI 281, spread 45%), EVLV C (OI 368, spread $0.80), EXK C (spread 24%), EXLS C (OI 203, spread 33%), EYE C (OI 57, spread 95%), FDMT P (OI 0, spread 74%), FITB P (OI 67, spread 19%), +94 more in latest.json
- no listed monthly (71): ADEA C (OI 157, spread 59%), AHCO C (OI 159, spread 70%), AKR C (no listed monthly 90+ days out; no IV/delta for the Mar 19 quotes), AMRX C (spread 168%), ANET C (cost $3,276 > cap $1,546), APPS C (spread 28%), ARES C (OI 101, spread 17%), AS C (OI 213, spread 28%), BDX C (spread 26%), BNY P (OI 181, spread 21%), BRO C (OI 499, spread 67%), CAG P (spread 20%), CBRE C (OI 62, spread 22%), CDW C (OI 154, spread 13%, cost $2,434 > cap $1,546), CE P (OI 80, spread 19%), CHTR C (OI 334, spread 11%, cost $2,911 > cap $1,546), CMS C (OI 87, spread 57%), CON C (spread 23%), CRCT C (OI 66, spread 52%), DLB P (OI 2, spread 22%), EEM P (spread 11%), EXR C (OI 67, spread 25%), EXTR C (spread 70%), EZPW P (OI 99, spread 40%), FANG P (OI 26, spread 12%, cost $2,296 > cap $1,288), FDXF C (OI 73, spread 20%), FER C (OI 249, spread 16%), FNF C (OI 0, spread 27%), HIG P (OI 10, spread 31%), HNGE C (OI 169, spread 16%, cost $2,054 > cap $1,546), HON C (spread 16%, cost $1,638 > cap $1,546), HSBC P (spread 12%, cost $1,496 > cap $1,288), IR C (OI 134, spread 32%), JETS C (spread 14%), KNTK C (spread 182%), LFTO C (OI 330, spread 54%), LSCC C (OI 66, cost $3,534 > cap $1,546), LULU P (spread 12%, cost $1,705 > cap $1,288), LVS P (spread 15%), MAIR C (OI 34, spread 36%), MET P (OI 258, spread 29%), MKC C (OI 251, spread 23%), MTDR P (OI 3, spread 16%), NDAQ C (OI 303, spread 15%), NEE C (spread 10%), NOG P (OI 5, spread 30%), NTAP C (OI 59, spread 10%, cost $2,936 > cap $1,546), OCUL P (OI 58, spread $0.75), OGE C (OI 109, spread 22%), PAYS C (spread 35%), PEG C (OI 382, spread 89%), PRIM C (OI 0, spread 22%), PRU P (OI 289, spread 21%), RSKD C (spread 27%), ST P (OI 25, spread 34%), SUNB C (OI 421, spread 39%), SWBI C (OI 344, spread 25%), SYF P (OI 80, spread 24%), SYRE C (OI 7, spread 28%, cost $1,551 > cap $1,546), TAC C (spread 43%), +11 more in latest.json
- over the cap (30): ABNB C (OI 73, spread 12%, cost $2,284 > cap $1,546), ADBE P (OI 168, cost $3,158 > cap $1,288), ANF C (OI 33, cost $3,286 > cap $1,546), AVT P (OI 0, spread 14%, cost $1,801 > cap $1,288), BWXT C (spread 12%, cost $2,294 > cap $1,546), CF P (OI 0, spread 14%, cost $1,751 > cap $1,288), CTAS C (OI 7, spread 39%, cost $2,371 > cap $1,546), DRI C (OI 38, spread 13%, cost $1,941 > cap $1,546), ELF P (OI 114, cost $3,031 > cap $1,288), ESTC P (OI 2, spread 12%, cost $2,588 > cap $1,288), EWBC P (OI 0, spread 28%, cost $1,391 > cap $1,288), EXPD C (OI 0, spread 11%, cost $2,151 > cap $1,546), GPC P (OI 0, spread 15%, cost $1,931 > cap $1,288), HAS P (OI 60, spread 17%, cost $1,671 > cap $1,288), ICE C (OI 1, spread 13%, cost $1,706 > cap $1,546), ITT C (OI 38, spread 14%, cost $2,448 > cap $1,546), MRK P (OI 198, spread 15%, cost $1,592 > cap $1,288), OC C (OI 84, spread 21%, cost $1,974 > cap $1,546), ODFL P (OI 1, spread 23%, cost $2,844 > cap $1,288), OXM P (OI 35, spread 19%, cost $1,341 > cap $1,288), P C (OI 186, spread 9%, cost $3,311 > cap $1,546), PHM P (OI 3, spread 17%, cost $1,998 > cap $1,288), PNC P (OI 0, spread 9%, cost $3,218 > cap $1,288), RBRK C (spread 11%, cost $2,886 > cap $1,546), RJF P (OI 3, spread 18%, cost $1,918 > cap $1,288), SCCO P (OI 37, cost $5,908 > cap $1,288), TECK P (OI 2, spread 29%, cost $1,349 > cap $1,288), VST C (OI 450, cost $1,867 > cap $1,546), XOP P (OI 0, cost $1,912 > cap $1,288), XPO C (OI 0, spread 10%, cost $2,851 > cap $1,546)
- no strike at 0.50-0.70 delta (21): ALKT P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 12.5P -0.46, 15P -0.71, Mar 19)), BMBL C (no strike at 0.50-0.70 delta (nearest 2.5C +0.93, 5C +0.75, Apr 16)), CARS C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 10C +0.92, 12.5C +0.89, Mar 19)), CLB P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 7.5P -0.32, 10P -0.82, Mar 19)), DFH P (no strike at 0.50-0.70 delta (nearest 7.5P -0.74, 12.5P -0.80, Apr 16)), DHC C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 7.5C +0.81, 12.5C +0.24, Mar 19)), EPRT C (no strike at 0.50-0.70 delta (nearest 25C +0.92, 30C +0.45, Apr 16)), GILT P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 5P -0.43, 7.5P -0.74, Mar 19)), GNW P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 7P -0.38, 8P -0.78, Mar 19)), HE P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 9P -0.73, 10P -0.80, Mar 19)), HLN C (no strike at 0.50-0.70 delta (nearest 10C +0.43, May 21)), HTHT C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 50C +0.71, 55C +0.47, Mar 19)), IMMR C (no strike at 0.50-0.70 delta (nearest 7.5C +0.82, 10C +0.46, May 21)), IRT C (no strike at 0.50-0.70 delta (nearest 12.5C +0.83, Apr 16)), NIQ P (no strike at 0.50-0.70 delta (nearest 17.5P -0.50, 20P -0.71, Apr 16)), NTST C (no strike at 0.50-0.70 delta (nearest 17.5C +0.81, 20C +0.46, May 21)), RDY P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 17.5P -0.77, 20P -0.82, Mar 19)), SGRY C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 17.5C +0.95, 20C +0.93, Mar 19)), SVC P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 5P -0.39, 7.5P -0.78, Mar 19)), TRTX C (no strike at 0.50-0.70 delta (nearest 1C +0.99, 6C +0.83, Apr 16)), ZGN P (no strike at 0.50-0.70 delta (nearest 10P -0.47, 20P -0.78, Apr 16))
- no option chain (7): AER C, ALL C, BFAM P, LDOS C, TLK C, TWLO P, WM C
- open interest under 500 (3): HUBG P (OI 259 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), UL C (OI 115 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), UTI C (OI 372 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))

## Puts within 5% of the 52-week low (shadow log only): 9
- BBWI (spread over the limit), BPRE (no strike at 0.50-0.70 delta), DHI (over the cap), FIVE (over the cap), HUBS (no listed monthly), LEN (over the cap), MHD (no option chain), NAD (no option chain), VALE (Mar 19 11P 1.66/1.78, OI 13,362)

## Shadow test (automatic; never orders)
- 121 open, 90 closed (average -17.5% a trade, 27 wins). Last updated 2026-12-28. Full tables: results/shadow.md
- This run: 5 closed (F -34%, OXY +11%, WFC -52%, UNG -61%, COP -58%), 5 opened (UPS C 7, COF P 6, NTSK C 6, WMT C 5, RDDT C 3), 3 without a quote (MCHP, CCJ, RIO).
- Calls scoring 7+ vs the random benchmark: not yet (20 closed, average -41.9% vs benchmark +3%, gap -44.9% against 2 standard errors 25.1%)
- Puts scoring 7+ vs the random benchmark: not yet (40 closed, average +3.8% vs benchmark -7%, gap +10.8% against 2 standard errors 38.4%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 164)
- GMRS 12.84: above 20d high 11.94 but vol 1.29x
- BILI 13.39: above 20d high 13.06 but vol 1.16x
- HOOD 76.64: above 20d high 75.76 but vol 0.83x
- FR 57.65: above 20d high 57.16 but vol 0.78x
- CMPS 11.51: above 20d high 11.21 but vol 0.78x
- MIAX 39.74: above 20d high 39.63 but vol 0.75x
- BLSH 26.2: above 20d high 25.80 but vol 0.75x
- FNKO 7.2: above 20d high 7.15 but vol 0.71x
- IVR 6.02: above 20d high 5.96 but vol 0.70x
- URBN 67.35: below 20d low 67.37 but vol 0.67x
- QMCO 20.86: above 20d high 20.37 but vol 0.64x
- SKYD 8.77: above 20d high 8.64 but vol 0.62x
- FOX 66.17: above 20d high 65.37 but vol 0.61x
- EQPT 18.36: above 20d high 18.14 but vol 0.61x
- SRAD 13.67: above 20d high 13.58 but vol 0.58x
- SHC 17.98: above 20d high 17.59 but vol 0.58x
- TGT 157.95: below 20d low 158.61 but vol 0.55x
- CWEN 33.44: above 20d high 33.28 but vol 0.54x
- SIRI 33.66: above 20d high 33.60 but vol 0.53x
- QFIN 7.21: above 20d high 6.97 but vol 0.52x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-24 (left out of the ranking): 0
- Too little history: 33 (ACCV (only 57 bars), ACHV (only 16 bars), ADRX (only 64 bars), AES (only 1 bars), AIOK (only 54 bars), BEPC (only 1 bars), BIPC (only 1 bars), BKH (only 1 bars), CTY (only 49 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 69 bars), HYAC (only 33 bars), HZO (only 1 bars), IAM (only 50 bars), IPXG (only 1 bars), IRDM (only 1 bars), ITGR (only 1 bars), KVUE (only 1 bars), LXFR (only 1 bars))
- Option chains: 308 read from Public's API (market data only), 9 missing (AER, ALL, BFAM, LDOS, MHD, NAD, TLK, TWLO, WM); Cboe rate-limit retries 0; option step took 269s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 112 names needed a date, 112 looked up today (the rest reused from the last 2 days), 0 failed, 112 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 23 names checked; failed for AMZN, BABA, COF, CRWV, CSCO, EQT, FTNT, IBIT, MO, NOW, NTSK, PLTR, RDDT, SNY, SPCX
