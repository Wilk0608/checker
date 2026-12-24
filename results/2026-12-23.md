# Setup scan: final bars of 2026-12-23
Run 2026-12-24 10:00 ET | scanned 2,508 | passed price $5-275 and 20-day avg vol 1M+: 1,493 | setups 317 (calls 190, puts 127) | contract passes the option rules: 22 | SPY 3M -4.3%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-23): SPY 734.44 is below its 50-day average (739.2) and below its 200-day (736.72); QQQ 677.26 is above its 50-day average (673.8) and below its 200-day (688.19); VIX 15.68 (23.77 five sessions earlier). Fed signals: 0 of 3 easing (3-month T-bill 4.34% vs 4.07% three months ago (rising: tightening); 10-year 5.03% vs its 50-day average 4.99% (above: tightening); dollar index 106.37 vs its 50-day average 103.62 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (0 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-24 10:00 ET to 12-24 10:08 ET; 304 of 304 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-24: 2027-04-16 expiration (first monthly 90+ days out), time stop 2027-03-25; if that doesn't fit the cap, 2027-03-19 with time stop 2027-02-26. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 8 with a passing contract
- Score in brackets: VG (7), OXY (7), EQT (7), BP (7), BABA (5), UBER (5), VALE (5), XYZ (4)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 22
- Calls (Score/Max): U (8/8), AMZN (7/7), CSCO (7/7), MO (7/7), PDD (7/7), VZ (7/7), SNY (7/7), SPCX (7/7), PLTR (7/7), LSCC (6/6), T (6/6), CRWV (5/5), KTOS (4/4), CMPS (4/4)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 272 of 294 setups
- spread over the limit (148): AGLT C (OI 45, spread 15%), AIG P (OI 25, spread 31%), ALM C (OI 22, spread 39%), AMPL C (spread 29%), AMPX C (OI 237, spread 12%), AMRZ C (spread 29%), AMT C (OI 47, spread 15%), AMTM C (spread 56%), APG C (OI 48, spread 56%), ARCO P (OI 110, spread 58%), ARE P (OI 76, spread 9%), ARLO C (OI 34, spread 55%), ATEN C (OI 28, spread 17%), AVEX C (OI 0, spread 23%), AVPT C (OI 117, spread 56%), AVTR P (OI 0, spread 42%), AXGN C (OI 249, spread 28%), AXTA C (OI 4, spread 59%), BAX C (OI 163, spread 18%), BB C (spread 25%), BBNX C (OI 17, spread 80%), BBVA P (OI 239, spread 65%), BEKE C (spread 16%), BKD C (spread 13%), BN C (OI 133, spread 32%), BSY P (OI 11, spread 65%), CAI P (OI 5, spread 58%), CCI C (OI 16, spread 29%), CCL C (spread 11%), CGEM P (OI 40, spread 67%), CHPT C (OI 337, spread 32%), CLMT P (OI 69, spread 13%), CP C (OI 63, spread 19%), CRGY P (OI 256, spread 33%), CVE P (OI 0, spread 19%), DFH P (spread 22%), DOX C (OI 62, spread 47%), DRS C (OI 114, spread 54%), DTE C (OI 42, spread 54%), ECHO C (OI 119, spread 9%), EIX C (spread 12%), EQH P (OI 0, spread 49%), EQNR P (OI 35, spread 35%), ERAS C (OI 0, spread 71%), ETOR P (OI 50, spread 45%), EVC C (OI 281, spread 44%), EVLV C (OI 368, spread $0.95), EXK C (spread 17%), EXLS C (OI 203, spread 50%), FDMT P (OI 0, spread 62%), FIGS C (OI 64, spread 34%), FIS P (spread 25%), FRVO C (OI 342, spread 11%), FSK P (OI 132, spread 38%), FWRG C (OI 29, spread 98%), GEN C (spread 9%), GFI C (OI 283, spread 24%), GGAL C (OI 133, spread 51%), GO P (OI 1, spread 106%), GRND C (OI 16, spread 36%), +88 more in latest.json
- no listed monthly (60): ADEA C (OI 157, spread 35%), ANET C (cost $3,354 > cap $1,546), APO P (OI 298, spread 14%, cost $1,694 > cap $1,288), ARQT C (OI 295, spread 64%), AS C (OI 210, spread 23%), AVAH C (OI 258, spread 28%), BCS P (spread 11%), BNY P (OI 181, spread 28%), CBRE C (OI 62, spread 20%), CDW C (OI 154, spread 14%, cost $2,351 > cap $1,546), CHRD P (OI 24, spread 20%, cost $1,908 > cap $1,288), CMS C (OI 87, spread 53%), CON C (spread 21%), CRCT C (OI 82, spread 34%), DLB P (OI 2, spread 29%), DYN C (spread 21%), EEM P (spread 22%), EXTR C (spread 41%), EZPW P (OI 99, spread 34%), FANG P (OI 26, spread 11%, cost $2,494 > cap $1,288), FDXF C (OI 73, spread 20%), FER C (OI 249, spread 34%), FTNT C (OI 463, cost $3,037 > cap $1,546), GEO C (OI 34, spread 17%), GSBD P (OI 224, spread 40%), HNGE C (OI 15, spread 16%, cost $1,899 > cap $1,546), HON C (spread 25%, cost $1,606 > cap $1,546), HSBC P (spread 10%, cost $1,446 > cap $1,288), IR C (OI 134, spread 21%), JEF P (OI 51, spread 20%), KYTX C (spread 92%), LFTO C (OI 330, spread 40%), LULU P (spread 16%, cost $1,787 > cap $1,288), MAIR C (OI 36, spread 29%), NCLH C (spread 15%), NDAQ C (OI 303, spread 16%), NTAP C (OI 59, spread 9%, cost $3,091 > cap $1,546), OCUL P (OI 41, spread 77%), PAYS C (spread 21%), PEG C (OI 382, spread 96%), PRIM C (OI 6, spread 22%), PRU P (OI 289, spread 21%), RLAY C (OI 7, spread 105%), RSKD C (spread 16%), SCCO P (spread 13%, cost $2,406 > cap $1,288), SKYD C (spread 26%), ST P (OI 0, spread 23%), SUNB C (OI 421, spread 27%), SYF P (OI 80, spread 23%), SYRE C (OI 7, spread 13%, cost $1,638 > cap $1,546), TAC C (spread 45%), TCOM C (spread 35%), TTC P (OI 20, spread 23%), UNM P (OI 111, spread 27%), VCYT C (OI 169, spread 91%), VET P (OI 0, spread 57%), VRSK C (OI 17, spread 14%, cost $2,368 > cap $1,546), XEL C (OI 172, spread 50%), XLC C (OI 131), XLY C (spread 11%)
- over the cap (36): ABNB C (OI 42, spread 13%, cost $2,216 > cap $1,546), ALL C (OI 80, spread 15%, cost $2,511 > cap $1,546), ARM C (OI 226, cost $3,197 > cap $1,546), BA P (OI 150, cost $1,946 > cap $1,288), BWXT C (spread 13%, cost $2,281 > cap $1,546), C P (OI 148, cost $1,532 > cap $1,288), CI P (OI 10, spread 9%, cost $3,331 > cap $1,288), COIN P (cost $3,519 > cap $1,288; Mar 19 0.60-0.70 delta: cost $3,031 > cap $1,288), CTAS C (OI 7, spread 41%, cost $2,131 > cap $1,546), DG C (OI 17, spread 10%, cost $1,662 > cap $1,546), DLTR C (OI 7, spread 11%, cost $2,155 > cap $1,546), ELF P (OI 115, cost $3,205 > cap $1,288), EWBC P (OI 0, spread 26%, cost $1,376 > cap $1,288), GPC P (OI 0, spread 14%, cost $1,986 > cap $1,288), HAS P (OI 60, spread 18%, cost $1,641 > cap $1,288), HTFL P (OI 1, spread 15%, cost $1,351 > cap $1,288), ICE C (OI 1, spread 13%, cost $1,631 > cap $1,546), ITT C (OI 38, spread 15%, cost $2,421 > cap $1,546), LDOS C (OI 20, spread 12%, cost $2,004 > cap $1,546), MRK P (OI 63, spread 10%, cost $1,971 > cap $1,288), OC C (OI 84, spread 19%, cost $2,008 > cap $1,546), ODFL P (OI 3, spread 21%, cost $3,238 > cap $1,288), P C (OI 56, cost $2,671 > cap $1,546), PHM P (OI 1, spread 17%, cost $1,576 > cap $1,288), PNC P (OI 0, spread 8%, cost $3,254 > cap $1,288), Q P (OI 89, spread 8%, cost $3,028 > cap $1,288), RBRK C (spread 11%, cost $2,924 > cap $1,546), RDDT C (spread 9%, cost $2,059 > cap $1,546), RMBS C (OI 94, spread 12%, cost $2,101 > cap $1,546), RVTY C (OI 2, spread 9%, cost $2,691 > cap $1,546), SRRK P (OI 37, spread 26%, cost $1,311 > cap $1,288), STT P (OI 0, spread 13%, cost $2,591 > cap $1,288), TWST C (OI 14, spread 10%, cost $3,214 > cap $1,546), VST C (OI 462, cost $1,740 > cap $1,546), XOP P (OI 0, spread 10%, cost $2,012 > cap $1,288), XPO C (OI 0, spread 10%, cost $2,904 > cap $1,546)
- no strike at 0.50-0.70 delta (19): BCRX P (no strike at 0.50-0.70 delta (nearest 9P -0.72, 11P -0.80, Apr 16)), BMBL C (no strike at 0.50-0.70 delta (nearest 2C +0.93, 2.5C +0.93, Apr 16)), CARS C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 10C +0.94, 12.5C +0.90, Mar 19)), CFFN P (no strike at 0.50-0.70 delta (nearest 10P -0.82, 17.5P -0.84, May 21)), DHC C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 7.5C +0.76, 12.5C +0.24, Mar 19)), DOC C (no strike at 0.50-0.70 delta (nearest 20C +0.74, 22.5C +0.29, Apr 16)), EPRT C (no strike at 0.50-0.70 delta (nearest 30C +0.42, Apr 16)), HTHT C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 50C +0.72, 55C +0.49, Mar 19)), IMMR C (no strike at 0.50-0.70 delta (nearest 7.5C +0.85, 10C +0.49, May 21)), IRT C (no strike at 0.50-0.70 delta (nearest 15C +0.75, 17.5C +0.33, Apr 16)), ITUB P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 7P -0.46, 12P -0.72, Mar 19)), KNTK C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 55C +0.90, 60C +0.49, Mar 19)), LADR C (no strike at 0.50-0.70 delta (nearest 5C +0.91, 10C +0.30, May 21)), NTST C (no strike at 0.50-0.70 delta (nearest 17.5C +0.81, 20C +0.42, May 21)), PUK P (no strike at 0.50-0.70 delta (nearest 25P -0.46, 30P -0.74, May 21)), RELX C (no strike at 0.50-0.70 delta (nearest 40C +0.70, 45C +0.43, Apr 16)), SGRY C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 20C +0.93, 25C +0.84, Mar 19)), STAG C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 40C +0.26, Mar 19)), ZGN P (no strike at 0.50-0.70 delta (nearest 10P -0.47, 12.5P -0.70, Apr 16))
- open interest under 500 (5): AAL P (OI 24 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), EPR C (OI 273), ETHA P (OI 26), GTES P (OI 0), TTE P (OI 0)
- no option chain (3): CLM P, CRF P, USA P
- other (1): TRTX C (no IV/delta for the Apr 16 quotes)

## Puts within 5% of the 52-week low (shadow log only): 23
- BBWI (spread over the limit), BG (over the cap), BURL (no listed monthly), DHI (over the cap), FFIN (no strike at 0.50-0.70 delta), FIVE (over the cap), GIS (spread over the limit), HE (no listed monthly), HUBS (no listed monthly), LEN (over the cap), MHD (no option chain), MQY (no option chain), MUC (no option chain), MYI (no option chain), NAD (no option chain), NEA (no option chain), NUV (no option chain), NVG (no option chain), NZF (no option chain), PML (no option chain), SRE (spread over the limit), WAFD (spread over the limit), Z (spread over the limit)

## Shadow test (automatic; never orders)
- 121 open, 85 closed (average -16.3% a trade, 26 wins). Last updated 2026-12-24. Full tables: results/shadow.md
- This run: 6 closed (KD -19%, IREN +70%, CRCL +89%, ALB +48%, NU -56%, XLF -63%), 5 opened (VG P 8, SNY C 7, LSCC C 6, KTOS C 4, CMPS C 4), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (20 closed, average -41.9% vs benchmark +3%, gap -44.9% against 2 standard errors 25.1%)
- Puts scoring 7+ vs the random benchmark: not yet (38 closed, average +4.6% vs benchmark -7%, gap +11.6% against 2 standard errors 40.2%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 134)
- NMZ 8.1: below 20d low 8.15 but vol 1.39x
- NAT 7.62: above 20d high 7.39 but vol 1.37x
- ARVN 6.23: below 20d low 6.66 but vol 1.35x
- QFIN 6.97: above 20d high 6.91 but vol 1.27x
- SHC 17.59: above 20d high 17.09 but vol 1.24x
- FTAI 199.61: above 20d high 194.23 but vol 1.24x
- RBA 90.09: below 20d low 90.45 but vol 1.19x
- CXM 5.53: below 20d low 5.65 but vol 1.19x
- FRSH 10.26: below 20d low 10.65 but vol 1.18x
- FOSL 7.6: below 20d low 7.98 but vol 1.18x
- IONS 26.54: below 20d low 26.73 but vol 1.17x
- SAFE 8.19: below 20d low 8.39 but vol 1.13x
- HLMN 7.09: below 20d low 7.11 but vol 1.07x
- EMBJ 20.5: above 20d high 20.29 but vol 1.01x
- WYNN 78.89: below 20d low 79.41 but vol 0.94x
- DOCS 30.6: above 20d high 30.37 but vol 0.94x
- AFRM 68.99: above 20d high 68.50 but vol 0.94x
- CLF 13.49: above 20d high 12.92 but vol 0.93x
- XNCR 35.98: below 20d low 36.04 but vol 0.92x
- MC 44.7: below 20d low 44.72 but vol 0.90x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-23 (left out of the ranking): 0
- Too little history: 32 (ACCV (only 56 bars), ACHV (only 16 bars), ADRX (only 63 bars), AES (only 1 bars), AIOK (only 53 bars), BIPC (only 1 bars), BKH (only 1 bars), CTY (only 48 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 68 bars), HYAC (only 32 bars), HZO (only 1 bars), IAM (only 49 bars), IPXG (only 1 bars), IRDM (only 1 bars), ITGR (only 1 bars), KVUE (only 1 bars), LXFR (only 1 bars), LYCA (only 43 bars))
- Option chains: 304 read from Public's API (market data only), 13 missing (CLM, CRF, MHD, MQY, MUC, MYI, NAD, NEA, NUV, NVG, NZF, PML, USA); Cboe rate-limit retries 0; option step took 276s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 112 names needed a date, 105 looked up today (the rest reused from the last 2 days), 0 failed, 112 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 22 names checked; failed for AMZN, BABA, BP, CMPS, CRWV, CSCO, EQT, KTOS, LSCC, MO, OXY, PDD, PLTR, SNY, SPCX
