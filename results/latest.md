# Setup scan: final bars of 2026-12-03
Run 2026-12-04 10:00 ET | scanned 2,516 | passed price $5-275 and 20-day avg vol 1M+: 1,505 | setups 273 (calls 148, puts 125) | contract passes the option rules: 13 | SPY 3M -4.4%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-03): SPY 739.18 is below its 50-day average (754.68) and above its 200-day (734.43); QQQ 672.16 is below its 50-day average (700.03) and below its 200-day (684.97); VIX 18.46 (26.8 five sessions earlier). Fed signals: 0 of 3 easing (3-month T-bill 4.21% vs 3.74% three months ago (rising: tightening); 10-year 5.08% vs its 50-day average 5.07% (above: tightening); dollar index 105.04 vs its 50-day average 102.54 (above: tightening)).

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (0 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-04 10:01 ET to 12-04 10:06 ET; 268 of 268 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-04: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 7 with a passing contract
- Score in brackets: SLV (8), CRCL (7), SLB (7), DKNG (7), HAL (7), NFLX (5), KRE (4)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 13
- Calls (Score/Max): IBM (7/7), MO (7/7), NAVN (6/6), ABNB (6/6), NEE (5/5), CBRS (5/5)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 243 of 256 setups
- spread over the limit (166): AA P (spread 12%), ACAD P (spread 80%), ACHC C (OI 110, spread 26%), ADPT C (OI 39, spread 69%), AHCO C (OI 171, spread 80%), ALH C (OI 7, spread 32%), ALHC P (OI 9, spread 26%), AMCR C (OI 5, spread 39%), AMPL C (spread 30%), AMTM C (OI 56, spread 81%), APTV P (OI 164, spread 38%), ARR P (OI 0, spread 15%), AS C (OI 209, spread 20%), ASST P (spread 11%), ATAT C (OI 10, spread 63%), ATEN C (OI 53, spread 45%), AXTA C (OI 8, spread 29%), BAH C (OI 66, spread 25%), BALL C (OI 308, spread 29%), BB C (spread 12%), BBY C (spread 14%), BCS P (OI 192, spread 12%), BEKE C (spread 25%), BEN C (OI 34, spread 42%), BEPC C (OI 279, spread 33%), BNTX C (OI 0, spread 23%), BOBS C (OI 53, spread 64%), BOX C (spread 12%), BRO C (spread 35%), BSX C (spread 11%), BXDC P (OI 0, spread 160%), C P (spread 15%), CHYM C (OI 219, spread 17%), CIM P (OI 125, spread 11%), CMC P (OI 0, spread 16%), CNQ P (OI 98, spread 21%), CNX C (OI 0, spread 34%), COGT C (OI 0, spread 47%), COO P (OI 33, spread 40%), CPB C (spread 20%), CPRT P (OI 329, spread 9%), CRBG C (OI 1, spread 30%), CRGY P (OI 246, spread 33%), CRH C (OI 147, spread 30%), CRVS C (OI 23, spread 132%), CSTM P (OI 13, spread 29%), CVBF P (OI 2, spread 60%), CXM P (OI 0, spread 76%), DAN P (OI 1, spread 102%), DAR P (OI 5, spread 19%), DIS C (spread 9%), DPC C (OI 106, spread 43%), DRVN P (OI 160, spread 64%), DXCM P (OI 97, spread 10%), EBC P (OI 0, spread 51%), ELAN C (OI 22, spread 20%), ELVN C (OI 1, spread 51%), EQNR P (OI 191, spread 17%), ERIC C (OI 386, spread 14%), FA C (OI 7, spread 136%), +106 more in latest.json
- over the cap (45): ACIW P (OI 1, spread 24%, cost $1,411 > cap $1,288), ADSK P (OI 5, spread 11%, cost $5,108 > cap $1,288), ALB P (OI 295, spread 9%, cost $2,356 > cap $1,288), ALNY C (OI 91, cost $2,466 > cap $1,546), AU P (OI 4, spread 15%, cost $2,218 > cap $1,288), AVT P (OI 1, spread 14%, cost $2,234 > cap $1,288), AZN C (OI 65, cost $1,561 > cap $1,546), BE C (cost $5,367 > cap $1,546; Feb 19 0.60-0.70 delta: cost $3,791 > cap $1,546), BG P (OI 368, spread 16%, cost $1,581 > cap $1,288), CHKP C (OI 72, spread 14%, cost $2,678 > cap $1,546), CRWD C (cost $4,704 > cap $1,546; Feb 19 0.60-0.70 delta: cost $4,056 > cap $1,546), CTAS P (OI 0, spread 16%, cost $2,984 > cap $1,288), DINO P (OI 115, spread 15%, cost $1,864 > cap $1,288), DKS C (OI 245, spread 13%, cost $2,146 > cap $1,546), DLR P (OI 11, spread 12%, cost $2,528 > cap $1,288), DUOL C (OI 12, spread 9%, cost $3,469 > cap $1,546), EBAY P (OI 166, spread 12%, cost $1,941 > cap $1,288), FERG C (OI 28, spread 10%, cost $3,326 > cap $1,546), FTNT C (OI 338, cost $2,872 > cap $1,546), GWRE P (OI 1, cost $4,094 > cap $1,288), HALO P (OI 121, spread 23%, cost $1,596 > cap $1,288), LSCC C (OI 60, cost $2,654 > cap $1,546), MDB P (OI 215, cost $7,882 > cap $1,288), MHK C (OI 3, spread 12%, cost $2,321 > cap $1,546), MS P (spread 9%, cost $2,280 > cap $1,288), OKTA C (OI 274, cost $4,880 > cap $1,546), PCVX P (OI 56, spread 18%, cost $1,506 > cap $1,288), QNT C (spread 10%, cost $1,671 > cap $1,546), SCCO P (OI 191, spread 9%, cost $4,061 > cap $1,288), SE P (spread 15%, cost $1,401 > cap $1,288), SN C (OI 22, spread 8%, cost $4,316 > cap $1,546), STT P (OI 110, spread 18%, cost $2,111 > cap $1,288), SYRE C (OI 3, spread 23%, cost $1,944 > cap $1,546), TD P (OI 133, spread 22%, cost $1,351 > cap $1,288), TIGO P (OI 0, spread 15%, cost $1,951 > cap $1,288), TPR C (OI 11, spread 13%, cost $1,628 > cap $1,546), TTAN P (OI 0, spread 13%, cost $2,316 > cap $1,288), TTE P (OI 0, cost $1,424 > cap $1,288), TWLO P (OI 33, cost $4,986 > cap $1,288), UCTT P (OI 165, spread 21%, cost $1,679 > cap $1,288), URBN P (OI 11, spread 32%, cost $1,341 > cap $1,288), USO P (cost $2,682 > cap $1,288; Feb 19 0.60-0.70 delta: OI 15, cost $2,242 > cap $1,288), VSXY P (OI 10, spread 14%, cost $2,264 > cap $1,288), WSM P (OI 6, spread 14%, cost $3,223 > cap $1,288), XOP P (spread 10%, cost $1,935 > cap $1,288)
- no strike at 0.50-0.70 delta (24): ATEC P (no strike at 0.50-0.70 delta (nearest 7.5P -0.45, 10P -0.70, Apr 16)), BLMN C (no strike at 0.50-0.70 delta (nearest 10C +0.71, 12.5C +0.50, Apr 16)), CDP P (no strike at 0.50-0.70 delta (nearest 35P -0.76, 40P -0.84, Mar 19)), FIBK P (no strike at 0.50-0.70 delta (nearest 35P -0.46, 40P -0.74, Mar 19)), GILT P (no strike at 0.50-0.70 delta (nearest 5P -0.36, 7.5P -0.79, Mar 19)), GPK C (no strike at 0.50-0.70 delta (nearest 10C +0.79, 12.5C +0.42, Mar 19)), GTN C (no strike at 0.50-0.70 delta (nearest 5C +0.88, 7.5C +0.48, May 21)), HASI C (no strike at 0.50-0.70 delta (nearest 35C +0.86, 40C +0.47, Mar 19)), HLMN C (no strike at 0.50-0.70 delta (nearest 5C +0.97, 7.5C +0.73, Apr 16)), INN P (no strike at 0.50-0.70 delta (nearest 10P -0.83, 12.5P -0.85, Mar 19)), JBS C (no strike at 0.50-0.70 delta (nearest 14C +0.49, 15C +0.37, Apr 16)), KNTK C (no strike at 0.50-0.70 delta (nearest 55C +0.79, 60C +0.47, Mar 19)), LIND C (no strike at 0.50-0.70 delta (nearest 22.5C +0.98, 30C +0.97, Apr 16)), LION C (no strike at 0.50-0.70 delta (nearest 13C +0.70, 15C +0.49, Mar 19)), MTG P (no strike at 0.50-0.70 delta (nearest 30P -0.72, 35P -0.78, Mar 19)), NABL C (no strike at 0.50-0.70 delta (nearest 5C +0.71, 7.5C +0.33, Apr 16)), SAN P (no strike at 0.50-0.70 delta (nearest 12P -0.48, 13P -0.74, Mar 19)), SWIM C (no strike at 0.50-0.70 delta (nearest 5C +0.95, 7.5C +0.74, May 21)), TALO P (no strike at 0.50-0.70 delta (nearest 15P -0.47, 17.5P -0.71, Apr 16)), TU C (no strike at 0.50-0.70 delta (nearest 10C +0.74, Mar 19)), UGI P (no strike at 0.50-0.70 delta (nearest 35P -0.50, 40P -0.71, Apr 16)), UGP P (no strike at 0.50-0.70 delta (nearest 7.5P -0.73, 15P -0.82, May 21)), VRNS C (no strike at 0.50-0.70 delta (nearest 40C +0.88, Mar 19)), YMM C (no strike at 0.50-0.70 delta (nearest 7.5C +0.84, 10C +0.44, Mar 19))
- open interest under 500 (4): BP P (OI 346 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), GDYN C (OI 121), MMM C (OI 492), UL C (OI 99 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))
- no option chain (4): EDHL C, GOF P, PDI P, TLK P

## Puts within 5% of the 52-week low (shadow log only): 17
- AI (spread over the limit), ARE (spread over the limit), BANC (spread over the limit), BLSH (spread over the limit), COIN (over the cap), DX (spread over the limit), EMN (spread over the limit), FBRT (spread over the limit), FHB (spread over the limit), FNB (spread over the limit), HESM (spread over the limit), HRL (spread over the limit), IBIT (Mar 19 35P 7.10/7.35, OI 20,952), MSTR (over the cap), NAC (no option chain), SLM (spread over the limit), WB (spread over the limit)

## Shadow test (automatic; never orders)
- 83 open, 48 closed (average -9.2% a trade, 16 wins). Last updated 2026-12-04. Full tables: results/shadow.md
- This run: 0 closed, 3 opened (DKNG P 8, IBM C 7, ABNB C 6), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (8 of 20 closed trades scoring 7+, average -37.6%)
- Puts scoring 7+ vs the random benchmark: not yet (24 closed, average +5.1% vs benchmark -7%, gap +12.1% against 2 standard errors 57.0%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 216)
- FULT 21.73: below 20d low 22.41 but vol 1.46x
- DDOG 190.53: above 20d high 188.72 but vol 1.45x
- COLB 27.64: below 20d low 28.31 but vol 1.45x
- CSCO 109.06: above 20d high 103.61 but vol 1.44x
- ZION 60.1: below 20d low 61.00 but vol 1.43x
- NWBI 13.91: below 20d low 14.17 but vol 1.42x
- SFNC 20.68: below 20d low 21.10 but vol 1.41x
- IMVT 39.04: above 20d high 38.90 but vol 1.41x
- FHN 21.46: below 20d low 21.76 but vol 1.41x
- QSR 79.83: above 20d high 78.55 but vol 1.40x
- CHRW 147.75: above 20d high 146.98 but vol 1.40x
- AUB 35.73: below 20d low 36.59 but vol 1.40x
- BR 178.93: below 20d low 180.66 but vol 1.38x
- MUR 31.14: below 20d low 31.98 but vol 1.37x
- RPD 18.14: above 20d high 17.63 but vol 1.35x
- FBP 23.11: below 20d low 23.69 but vol 1.33x
- AMRX 23.46: above 20d high 23.18 but vol 1.33x
- ZWS 47.05: above 20d high 46.54 but vol 1.32x
- HOPE 11.64: below 20d low 11.87 but vol 1.31x
- AHR 60.65: above 20d high 60.30 but vol 1.31x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-03 (left out of the ranking): 5 (BIPC, ITGR, LXFR, TEAM, UTZ)
- Too little history: 24 (ACCV (only 42 bars), ACHV (only 13 bars), ADRX (only 49 bars), AES (only 0 bars), AIOK (only 39 bars), BKH (only 7 bars), CTY (only 34 bars), DSGR (only 2 bars), DV (only 1 bars), ETRA (only 54 bars), HYAC (only 18 bars), HZO (only 1 bars), IAM (only 35 bars), IPXG (only 1 bars), KVUE (only 1 bars), LYCA (only 29 bars), NWE (only 2 bars), PCRX (only 1 bars), PSNL (only 2 bars), ROKU (only 2 bars))
- Option chains: 268 read from Public's API (market data only), 5 missing (EDHL, GOF, NAC, PDI, TLK); Cboe rate-limit retries 0; option step took 206s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 72 names needed a date, 1 looked up today (the rest reused from the last 2 days), 0 failed, 72 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 14 names checked; failed for ABNB, CBRS, CRCL, DKNG, HAL, IBIT, IBM, KRE, MO, NAVN, NEE, NFLX, SLB, SLV
