# Setup scan: final bars of 2026-12-02
Run 2026-12-03 10:00 ET | scanned 2,518 | passed price $5-275 and 20-day avg vol 1M+: 1,509 | setups 239 (calls 139, puts 100) | contract passes the option rules: 10 | SPY 3M -3.4%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-02): SPY 738.86 is below its 50-day average (755.25) and above its 200-day (734.17); QQQ 666.26 is below its 50-day average (701.41) and below its 200-day (684.64); VIX 18.38 (28.29 five sessions earlier). Fed signals: 0 of 3 easing (3-month T-bill 4.22% vs 3.77% three months ago (rising: tightening); 10-year 5.08% vs its 50-day average 5.07% (above: tightening); dollar index 104.84 vs its 50-day average 102.46 (above: tightening)).

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (0 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-03 10:02 ET to 12-03 10:06 ET; 235 of 235 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-03: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 5 with a passing contract
- Score in brackets: NFLX (7), KGC (7), STM (7), XLK (6), M (6)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 10
- Calls (Score/Max): BB (7/7), DIS (7/7), MO (7/7), AMZN (7/7), CBRS (5/5)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 218 of 228 setups
- spread over the limit (160): AA P (spread 12%), ACIW P (OI 1, spread 34%), ADMA C (OI 10, spread 121%), ADPT C (OI 39, spread 66%), AGI P (OI 45, spread 20%), AHCO C (OI 181, spread 67%), AIG C (OI 26, spread 49%), ALH C (OI 7, spread 101%), ALHC P (OI 9, spread 29%), ALKS C (OI 3, spread 39%), ALKT P (OI 86, spread 25%), AMPL C (OI 51, spread 33%), APLE C (OI 358, spread 60%), ARES C (OI 103, spread 15%), ARR P (OI 40, spread 10%), AS C (OI 209, spread 20%), ATAT C (OI 10, spread 61%), AVAH P (OI 7, spread 30%), BAH C (OI 55, spread 19%), BALL C (OI 308, spread 35%), BBY C (spread 19%), BCS P (OI 192, spread 12%), BEKE C (spread 18%), BEN C (OI 34, spread 40%), BEPC C (OI 276, spread 35%), BLMN C (OI 72, spread 31%), BNTX C (OI 38, spread 22%), BOX C (spread 13%), BSY C (OI 14, spread 45%), CALY C (OI 23, spread 34%), CFG P (OI 31, spread 21%), CHYM C (OI 219, spread 22%), CMC P (OI 1, spread 19%), CNI C (OI 65, spread 23%), COGT C (OI 283, spread 52%), CPB C (OI 161, spread 22%), CPRT P (spread 14%), CRBG C (OI 1, spread 29%), CRVS C (OI 46, spread 90%), DAR P (OI 5, spread 18%), DPC C (OI 106, spread 45%), EFC P (OI 62, spread 133%), ELVN C (OI 1, spread 44%), FA C (OI 122, spread 99%), FBIN C (OI 0, spread 40%), FIVN P (OI 26, spread 18%), FOX C (OI 4, spread 64%), FTV C (OI 162, spread 18%), G C (OI 166, spread 46%), GEHC C (OI 163, spread 27%), GEO C (OI 34, spread 25%), GFL P (OI 32, spread 48%), GIL P (OI 12, spread 44%), GLOB C (OI 1, spread 26%), GNL P (OI 28, spread 40%), GTES P (OI 0, spread 13%), GTLB C (OI 48, spread 17%), HAYW C (OI 8, spread 83%), HLF C (OI 53, spread 122%), HLMN C (OI 2, spread 136%), +100 more in latest.json
- over the cap (36): ABNB C (OI 207, cost $2,255 > cap $1,546), AMBA P (OI 46, spread 14%, cost $2,061 > cap $1,288), ANF C (OI 180, spread 9%, cost $3,419 > cap $1,546), AVT P (OI 0, spread 14%, cost $2,488 > cap $1,288), AZN C (OI 220, spread 8%, cost $1,638 > cap $1,546), BE C (cost $4,796 > cap $1,546; Feb 19 0.60-0.70 delta: cost $4,173 > cap $1,546), BG P (OI 368, spread 15%, cost $1,644 > cap $1,288), BIIB C (OI 277, spread 9%, cost $4,158 > cap $1,546), CDW C (OI 13, spread 11%, cost $2,408 > cap $1,546), CROX C (OI 35, spread 10%, cost $2,638 > cap $1,546), DKS C (OI 131, spread 13%, cost $1,911 > cap $1,546), DLR P (OI 2, spread 13%, cost $2,874 > cap $1,288), EBAY P (OI 108, spread 16%, cost $1,421 > cap $1,288), FERG C (OI 28, spread 13%, cost $3,204 > cap $1,546), HUBS P (OI 97, spread 8%, cost $6,018 > cap $1,288), IT P (OI 3, spread 10%, cost $3,711 > cap $1,288), MDB P (OI 111, cost $6,803 > cap $1,288), MRK P (spread 12%, cost $1,726 > cap $1,288), MS P (spread 10%, cost $2,174 > cap $1,288), NEM P (OI 426, spread 11%, cost $2,192 > cap $1,288), PAYC C (OI 2, cost $4,091 > cap $1,546), PCVX P (OI 56, spread 25%, cost $1,748 > cap $1,288), RIO P (spread 19%, cost $1,408 > cap $1,288), SCCO P (OI 191, spread 11%, cost $3,804 > cap $1,288), SE P (spread 10%, cost $1,501 > cap $1,288), SITE C (OI 12, spread 25%, cost $1,646 > cap $1,546), SN C (OI 22, cost $4,171 > cap $1,546), STLD P (OI 199, cost $4,301 > cap $1,288), STT P (OI 110, spread 15%, cost $2,028 > cap $1,288), TWLO P (OI 13, cost $5,656 > cap $1,288), TXRH C (OI 17, spread 12%, cost $2,166 > cap $1,546), VRSK C (OI 8, spread 14%, cost $2,101 > cap $1,546), WIX P (OI 12, spread 14%, cost $2,506 > cap $1,288), WSM P (OI 6, spread 13%, cost $3,328 > cap $1,288), ZM P (spread 12%, cost $1,891 > cap $1,288), ZS C (OI 118, cost $5,906 > cap $1,546)
- no strike at 0.50-0.70 delta (13): AEG C (no strike at 0.50-0.70 delta (nearest 5C +0.98, 7.5C +0.78, Apr 16)), AMH C (no strike at 0.50-0.70 delta (nearest 30C +0.83, 35C +0.35, Mar 19)), CDP P (no strike at 0.50-0.70 delta (nearest 30P -0.41, 35P -0.77, Mar 19)), CXM P (no strike at 0.50-0.70 delta (nearest 7.5P -0.95, 10P -0.92, May 21)), GTN C (no strike at 0.50-0.70 delta (nearest 5C +0.81, 7.5C +0.46, May 21)), HASI C (no strike at 0.50-0.70 delta (nearest 35C +0.78, 40C +0.44, Mar 19)), LIND C (no strike at 0.50-0.70 delta (nearest 30C +0.95, 40C +0.86, Apr 16)), RXO C (no strike at 0.50-0.70 delta (nearest 22.5C +0.91, 25C +0.84, May 21)), SBRA C (no strike at 0.50-0.70 delta (nearest 20C +0.75, 22.5C +0.37, Apr 16)), SLDE P (no strike at 0.50-0.70 delta (nearest 25P -0.49, 28.5P -0.71, Apr 16)), STUB P (no strike at 0.50-0.70 delta (nearest 5P -0.42, 7.5P -0.77, Apr 16)), SWIM C (no strike at 0.50-0.70 delta (nearest 7.5C +0.74, 10C +0.46, May 21)), YMM C (no strike at 0.50-0.70 delta (nearest 7.5C +0.85, 10C +0.42, Mar 19))
- open interest under 500 (6): BHP P (OI 96), FIG P (OI 139 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), IBKR P (OI 156), MT P (OI 219 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), SNY C (OI 425 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), UL C (OI 99 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))
- no option chain (3): EDHL C, TECH C, TLK P

## Puts within 5% of the 52-week low (shadow log only): 11
- ALLY (spread over the limit), ARE (spread over the limit), DAN (spread over the limit), DX (spread over the limit), FBRT (spread over the limit), FLG (spread over the limit), FMS (spread over the limit), HUBG (spread over the limit), NAC (no option chain), SLM (spread over the limit), WB (spread over the limit)

## Shadow test (automatic; never orders)
- 80 open, 48 closed (average -9.2% a trade, 16 wins). Last updated 2026-12-03. Full tables: results/shadow.md
- This run: 3 closed (FCX +60%, QUBT +3%, WMB -53%), 3 opened (MO C 7, XLK P 7, M P 7), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (8 of 20 closed trades scoring 7+, average -37.6%)
- Puts scoring 7+ vs the random benchmark: not yet (24 closed, average +5.1% vs benchmark -7%, gap +12.1% against 2 standard errors 57.0%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 157)
- OGN 13.93: above 20d high 13.92 but vol 1.46x
- METC 7.32: above 20d high 7.24 but vol 1.41x
- PEB 22.25: above 20d high 22.22 but vol 1.39x
- DOCU 81.1: above 20d high 80.76 but vol 1.37x
- OLMA 9.2: above 20d high 8.96 but vol 1.30x
- AER 177.16: above 20d high 177.01 but vol 1.30x
- QNT 43.99: above 20d high 43.00 but vol 1.28x
- FLS 85.96: above 20d high 85.83 but vol 1.24x
- BHC 8.79: above 20d high 8.73 but vol 1.24x
- TGT 176.26: above 20d high 176.06 but vol 1.22x
- SYM 42.54: above 20d high 41.46 but vol 1.22x
- RPRX 72.04: above 20d high 71.31 but vol 1.22x
- WEN 9.44: above 20d high 9.19 but vol 1.21x
- ATI 197.19: above 20d high 194.39 but vol 1.19x
- DYN 19.21: above 20d high 18.62 but vol 1.18x
- UPS 117.76: above 20d high 115.30 but vol 1.13x
- HRB 44.57: below 20d low 45.24 but vol 1.13x
- HLN 9.54: above 20d high 9.46 but vol 1.11x
- GLPI 37.38: below 20d low 37.79 but vol 1.11x
- EL 117.72: above 20d high 116.46 but vol 1.11x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-02 (left out of the ranking): 4 (BIPC, ITGR, LXFR, UTZ)
- Too little history: 22 (ACCV (only 41 bars), ACHV (only 12 bars), ADRX (only 48 bars), AES (only 0 bars), AIOK (only 38 bars), BKH (only 7 bars), CTY (only 33 bars), DSGR (only 1 bars), DV (only 1 bars), ETRA (only 53 bars), HYAC (only 17 bars), HZO (only 1 bars), IAM (only 34 bars), KVUE (only 1 bars), LYCA (only 28 bars), NWE (only 2 bars), PCRX (only 1 bars), PSNL (only 1 bars), ROKU (only 2 bars), VAL (only 2 bars))
- Option chains: 235 read from Public's API (market data only), 4 missing (EDHL, NAC, TECH, TLK); Cboe rate-limit retries 0; option step took 198s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 72 names needed a date, 67 looked up today (the rest reused from the last 2 days), 0 failed, 72 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 10 names checked; failed for AMZN, BB, CBRS, DIS, KGC, M, MO, NFLX, STM, XLK
