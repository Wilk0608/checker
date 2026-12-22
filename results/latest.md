# Setup scan: final bars of 2026-12-21
Run 2026-12-22 10:00 ET | scanned 2,508 | passed price $5-275 and 20-day avg vol 1M+: 1,508 | setups 367 (calls 192, puts 175) | contract passes the option rules: 23 | SPY 3M -5.4%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-21): SPY 731.48 is below its 50-day average (741.06) and below its 200-day (736.18); QQQ 677.99 is above its 50-day average (676.67) and below its 200-day (687.53); VIX 17.0 (24.61 five sessions earlier). Fed signals: 0 of 3 easing (3-month T-bill 4.3% vs 4.01% three months ago (rising: tightening); 10-year 5.01% vs its 50-day average 5.0% (above: tightening); dollar index 106.16 vs its 50-day average 103.46 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (0 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-22 10:02 ET to 12-22 10:07 ET; 353 of 353 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-22: 2027-04-16 expiration (first monthly 90+ days out), time stop 2027-03-25; if that doesn't fit the cap, 2027-03-19 with time stop 2027-02-26. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 10 with a passing contract
- Score in brackets: PFE (7), MP (7), UEC (7), CRCL (7), BCS (6), C (6), VALE (6), BP (6), XLE (5), XYZ (5)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 23
- Calls (Score/Max): CSCO (7/7), PDD (7/7), PLTR (7/7), AMZN (7/7), RBLX (6/6), RBRK (6/6), FTNT (6/6), ONDS (5/5), T (5/5), CRWV (5/5), ASTS (4/4), KTOS (3/3), RUN (3/3)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 300 of 323 setups
- spread over the limit (163): ACI P (OI 20, spread 10%), AGLT C (spread 18%), ALKS C (OI 4, spread 31%), AMPX C (OI 227, spread 19%), AMRZ C (spread 56%), AMT C (OI 46, spread 18%), AMTM C (spread 39%), AOS P (OI 17, spread 29%), APG C (OI 48, spread 39%), APLE P (OI 8, spread 47%), AR P (OI 23, spread 8%), ARE P (OI 74, spread 24%), ARLO C (OI 34, spread 46%), ARMK C (OI 59, spread 47%), ATEN C (OI 28, spread 11%), AVEX C (OI 183, spread 27%), AVPT C (OI 116, spread 42%), AVTR P (OI 0, spread 32%), BB C (spread 10%), BBNX C (OI 17, spread 92%), BCRX P (OI 41, spread 107%), BEAM C (OI 0, spread 81%), BFLY C (OI 293, spread 34%), BKD C (spread 13%), BKV P (OI 1, spread 22%), BN C (OI 168, spread 30%), BSY P (OI 11, spread 67%), BWA P (OI 2, spread 17%), BXP C (OI 101, spread 44%), CAI P (OI 5, spread 46%), CC P (OI 105, spread 46%), CCI C (OI 16, spread 28%), CCL C (spread 11%), CELH C (OI 326, spread 19%), CFFN P (OI 8, spread $0.70), CHPT C (OI 339, spread 48%), CLMT P (OI 69, spread 13%), CMPS C (spread 39%), COCO P (OI 17, spread 25%), COMP C (OI 50, spread 34%), CRGY P (OI 256, spread 30%), CRSR P (OI 21, spread 25%), CSGP C (OI 10, spread 9%), CTRI C (OI 5, spread 55%), DNOW P (OI 0, spread 35%), DOC C (spread 38%), DOX C (OI 61, spread 53%), DRS C (OI 115, spread 65%), DVN P (OI 164, spread 9%), EC P (spread 121%), ECHO C (OI 134, spread 14%), EIX C (spread 19%), ELAN C (OI 22, spread 26%), ENOV C (spread 71%), EQNR P (OI 36, spread 13%), EVC C (OI 281, spread 39%), EVLV C (OI 367, spread $0.65), EXEL C (OI 98, spread 42%), EXK C (spread 20%), EYE C (OI 57, spread 37%), +103 more in latest.json
- no listed monthly (68): ADEA C (OI 157, spread 67%), ANET C (cost $3,335 > cap $1,546), APPS C (spread 22%), ARQT C (OI 295, spread 97%), AS C (OI 210, spread 20%), AVAH C (OI 260, spread 39%), BFAM P (OI 4, spread 53%), BNY P (OI 181, spread 18%, cost $1,296 > cap $1,288), CBRE C (OI 2, spread 14%), CE P (OI 79, spread 18%), CG P (OI 86, spread 17%), CHRD P (OI 24, spread 26%, cost $1,886 > cap $1,288), CNQ P (OI 196, spread 23%), CVI P (OI 11, spread 41%), CVX P (spread 9%, cost $1,805 > cap $1,288), DLB P (OI 2, spread 35%), DYN C (spread 38%), EEM P (spread 11%), EXTR C (spread 52%), FANG P (OI 26, spread 9%, cost $2,378 > cap $1,288), FER C (OI 249, spread 11%), GEO C (OI 58, spread 23%), GSBD P (OI 224, spread 40%), HNGE C (OI 15, spread 16%, cost $1,928 > cap $1,546), HON C (OI 460, spread 17%, cost $2,058 > cap $1,546), IR C (OI 105, spread 37%), ITUB P (spread 150%), KYTX C (OI 199, spread 196%), LFTO C (OI 330, spread 47%), LION P (OI 0, spread 46%), LSCC C (OI 81, cost $3,796 > cap $1,546), MAIR C (OI 36, spread 69%), MGY P (OI 427, spread 34%), NCLH C (spread 15%), NDAQ C (OI 303, spread 10%), NTAP C (OI 36, spread 8%, cost $3,041 > cap $1,546), NVST P (OI 8, spread 16%), OCUL P (OI 41, spread 65%), OTIS P (OI 68, spread 15%), PAYS C (spread 16%), PCG C (spread 19%), PEB P (OI 1, spread 65%), PEGA P (OI 43, spread 16%), PPC C (OI 6, spread 141%), PRIM C (OI 0, spread 23%), PSN C (OI 90, spread 40%), RDY P (OI 11, spread $0.75), RHI P (OI 376, spread 23%), RLAY C (OI 48, spread 26%), RRC P (OI 361, spread 68%), RSKD C (spread 43%), SCCO P (spread 14%, cost $2,564 > cap $1,288), SKYD C (spread 26%), ST P (OI 25, spread 52%), SUNB C (OI 143, spread 16%), SWBI C (OI 344, spread 27%), TAC C (spread 40%), TCOM C (spread 44%), TTMI C (OI 53, spread 14%), USAR P (spread 13%), +8 more in latest.json
- over the cap (39): ABNB C (OI 31, spread 12%, cost $2,331 > cap $1,546), ANF C (OI 6, cost $3,519 > cap $1,546), ARM C (OI 224, cost $3,224 > cap $1,546), BA P (OI 149, cost $2,054 > cap $1,288), BWXT C (spread 12%, cost $2,044 > cap $1,546), CDNA C (OI 266, spread 20%, cost $1,766 > cap $1,546), CI P (OI 10, spread 9%, cost $3,278 > cap $1,288), COIN P (OI 496, cost $3,542 > cap $1,288), CRM P (OI 155, cost $3,645 > cap $1,288), CTAS C (OI 7, spread 23%, cost $2,181 > cap $1,546), DUOL C (OI 54, cost $3,071 > cap $1,546), ELF P (OI 108, spread 11%, cost $2,991 > cap $1,288), EOG P (OI 26, spread 11%, cost $2,224 > cap $1,288), ESTC P (OI 2, spread 11%, cost $2,454 > cap $1,288), FLEX C (spread 30%, cost $1,881 > cap $1,546), GRAL P (OI 12, spread 10%, cost $4,556 > cap $1,288), HAS P (OI 60, spread 17%, cost $1,759 > cap $1,288), ITT C (OI 38, spread 17%, cost $2,286 > cap $1,546), JKHY P (OI 0, spread 12%, cost $2,728 > cap $1,288), LDOS C (OI 20, spread 13%, cost $2,134 > cap $1,546), MRK P (OI 63, spread 11%, cost $2,016 > cap $1,288), NVS P (cost $1,516 > cap $1,288), ORKA C (OI 5, spread 17%, cost $2,501 > cap $1,546), P C (OI 295, spread 8%, cost $3,254 > cap $1,546), QNT C (spread 16%, cost $1,871 > cap $1,546), RDDT C (spread 14%, cost $1,896 > cap $1,546), RMBS C (OI 27, spread 13%, cost $2,181 > cap $1,546), RVTY C (OI 10, spread 12%, cost $2,381 > cap $1,546), SRRK P (OI 37, spread 32%, cost $1,378 > cap $1,288), STLD P (OI 1, cost $5,121 > cap $1,288), TTAN P (OI 492, spread 12%, cost $2,218 > cap $1,288), TWLO P (OI 3, cost $5,501 > cap $1,288), TWST C (OI 45, spread 10%, cost $3,366 > cap $1,546), VIST P (OI 28, spread 14%, cost $1,539 > cap $1,288), VST C (OI 437, cost $1,962 > cap $1,546), WM P (OI 0, spread 14%, cost $1,721 > cap $1,288), XOM P (OI 408, cost $1,557 > cap $1,288), XOP P (OI 0, spread 12%, cost $2,102 > cap $1,288), XPO C (OI 1, spread 12%, cost $3,014 > cap $1,546)
- no strike at 0.50-0.70 delta (15): BMBL C (no strike at 0.50-0.70 delta (nearest 2C +0.93, 2.5C +0.92, Apr 16)), CLBK P (no strike at 0.50-0.70 delta (nearest 12.5P -0.86, 15P -0.88, Apr 16)), CRTO C (no strike at 0.50-0.70 delta (nearest 22.5C +0.80, 32.5C +0.37, Apr 16)), DHC C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 7.5C +0.79, 10C +0.21, Mar 19)), GNTX P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 20P -0.50, 22.5P -0.78, Mar 19)), IMMR C (no strike at 0.50-0.70 delta (nearest 7.5C +0.83, 10C +0.49, May 21)), IMMX P (no strike at 0.50-0.70 delta (nearest 7.5P -0.50, 12.5P -0.70, May 21)), KNTK C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 55C +0.87, 60C +0.49, Mar 19)), LADR C (no strike at 0.50-0.70 delta (nearest 10C +0.32, May 21)), LBTYK C (no strike at 0.50-0.70 delta (nearest 10C +0.80, 12.5C +0.48, Apr 16)), QFIN C (no strike at 0.50-0.70 delta (nearest 5C +0.84, 7.5C +0.48, May 21)), RYTM C (no strike at 0.50-0.70 delta (nearest 125C +0.77, 130C +0.47, Apr 16)), SGRY C (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 20C +0.90, 25C +0.81, Mar 19)), SHO P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 12.5P -0.50, 15P -0.75, Mar 19)), VET P (no listed monthly 90+ days out; no strike at 0.50-0.70 delta (nearest 10P -0.37, 12.5P -0.73, Mar 19))
- open interest under 500 (8): AAL P (OI 64 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), ALC C (OI 21 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), CMCSA C (OI 215 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), DB P (OI 11 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), DIS C (OI 488 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), RKLB C (OI 452 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), TTE P (OI 0), WFC P (OI 417 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))
- no option chain (6): CLM P, CRF P, DEC P, FRNM C, TLK C, USA P
- other (1): TRTX C (no IV/delta for the Apr 16 quotes)

## Puts within 5% of the 52-week low (shadow log only): 44
- AAP (no listed monthly), ARCC (spread over the limit), BABA (Mar 19 90P 10.35/11.15, OI 13,024), BBT (no listed monthly), BBWI (spread over the limit), BG (over the cap), BLDR (over the cap), BUSE (no strike at 0.50-0.70 delta), CAG (no listed monthly), DFH (spread over the limit), DHI (over the cap), EBC (spread over the limit), EQT (Mar 19 50P 3.85/4.05, OI 2,080), FFIN (no strike at 0.50-0.70 delta), FIBK (no strike at 0.50-0.70 delta), GBCI (no strike at 0.50-0.70 delta), GBDC (spread over the limit), GIS (Apr 16 35P 5.30/5.70, OI 3,091), GOF (no option chain), HOMB (no strike at 0.50-0.70 delta), HRL (no listed monthly), HSBC (no listed monthly), HUBS (no listed monthly), KBH (spread over the limit), KRE (spread over the limit), LEN (over the cap), LVS (Mar 19 40P 5.30/5.70, OI 690), MHD (no option chain), MUC (no option chain), MYI (no option chain), NEA (no option chain), NKE (spread over the limit), NVG (no option chain), NZF (no option chain), PB (no listed monthly), PDO (no option chain), PHM (over the cap), RH (over the cap), RYN (spread over the limit), SSB (no listed monthly), TAP (spread over the limit), UCB (no strike at 0.50-0.70 delta), VIPS (spread over the limit), WAFD (no strike at 0.50-0.70 delta)

## Shadow test (automatic; never orders)
- 123 open, 78 closed (average -17.8% a trade, 23 wins). Last updated 2026-12-22. Full tables: results/shadow.md
- This run: 3 closed (CBRS +6%, C +22%, CLF -52%), 5 opened (C P 7, GIS P 6, FTNT C 6, CRWV C 5, ASTS C 4), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (19 of 20 closed trades scoring 7+, average -43.1%)
- Puts scoring 7+ vs the random benchmark: not yet (33 closed, average +2.6% vs benchmark -7%, gap +9.6% against 2 standard errors 42.8%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 141)
- GTN 7.61: above 20d high 7.50 but vol 1.43x
- RCI 37.37: above 20d high 37.27 but vol 1.40x
- RIVN 13.86: above 20d high 12.57 but vol 1.38x
- HAYW 14.92: below 20d low 14.99 but vol 1.38x
- GM 91.43: above 20d high 85.62 but vol 1.38x
- SHOP 173.65: above 20d high 168.52 but vol 1.37x
- FIVE 182.93: below 20d low 186.02 but vol 1.36x
- ADSK 215.97: below 20d low 216.81 but vol 1.36x
- SHC 17.09: above 20d high 16.95 but vol 1.33x
- XPEV 10.08: above 20d high 9.35 but vol 1.30x
- QMCO 20.37: above 20d high 19.10 but vol 1.29x
- MKC 45.56: below 20d low 46.91 but vol 1.29x
- LMND 44.8: above 20d high 43.38 but vol 1.27x
- CORT 83.99: above 20d high 80.45 but vol 1.26x
- MTCH 43.97: above 20d high 43.48 but vol 1.23x
- CPRT 33.43: above 20d high 33.20 but vol 1.23x
- FRSH 10.65: below 20d low 10.73 but vol 1.19x
- DPC 37.43: above 20d high 37.09 but vol 1.17x
- VSNT 39.33: above 20d high 37.72 but vol 1.16x
- F 12.5: above 20d high 12.33 but vol 1.16x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-21 (left out of the ranking): 0
- Too little history: 32 (ACCV (only 54 bars), ACHV (only 16 bars), ADRX (only 61 bars), AES (only 1 bars), AIOK (only 51 bars), BIPC (only 1 bars), BKH (only 7 bars), CTY (only 46 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 66 bars), HYAC (only 30 bars), HZO (only 1 bars), IAM (only 47 bars), IPXG (only 1 bars), IRDM (only 1 bars), ITGR (only 1 bars), KVUE (only 1 bars), LXFR (only 1 bars), LYCA (only 41 bars))
- Option chains: 353 read from Public's API (market data only), 14 missing (CLM, CRF, DEC, FRNM, GOF, MHD, MUC, MYI, NEA, NVG, NZF, PDO, TLK, USA); Cboe rate-limit retries 0; option step took 251s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 112 names needed a date, 5 looked up today (the rest reused from the last 2 days), 0 failed, 112 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 27 names checked; failed for AMZN, ASTS, BABA, BCS, BP, C, CRCL, CRWV, CSCO, EQT, FTNT, GIS, KTOS, LVS, MP
