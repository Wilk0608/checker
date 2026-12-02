# Setup scan: final bars of 2026-12-01
Run 2026-12-02 10:00 ET | scanned 2,521 | passed price $5-275 and 20-day avg vol 1M+: 1,513 | setups 247 (calls 129, puts 118) | contract passes the option rules: 8 | SPY 3M -3.0%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-01): SPY 739.05 is below its 50-day average (755.94) and above its 200-day (733.89); QQQ 670.01 is below its 50-day average (703.04) and below its 200-day (684.32); VIX 19.26 (26.36 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.21% vs 3.77% three months ago (rising: tightening); 10-year 5.05% vs its 50-day average 5.07% (below: easing); dollar index 104.72 vs its 50-day average 102.38 (above: tightening)).

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-01 15:59 ET to 12-02 10:06 ET; 242 of 242 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-02: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 4 with a passing contract
- Score in brackets: CCJ (8), KGC (7), RIO (7), STM (7)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 8
- Calls (Score/Max): NEE (7/7), PYPL (7/7), AMZN (7/7), CBRS (3/3)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 229 of 237 setups
- spread over the limit (159): AA P (spread 12%), ACIW P (OI 1, spread 36%), ADAM P (OI 103, spread 40%), AGI P (OI 127, spread 13%), AHCO C (OI 186, spread 118%), ALH C (OI 7, spread 37%), ALKS C (OI 2, spread 42%), AMCR C (OI 5, spread 48%), AMPL C (spread 24%), AMTM C (OI 35, spread 63%), APLE C (OI 358, spread 70%), APTV P (OI 164, spread 19%), ARR P (OI 2, spread 14%), AS C (OI 209, spread 15%), ATAT C (OI 10, spread 58%), AUPH P (OI 33, spread 31%), BAH C (OI 20, spread 32%), BALL C (OI 308, spread 34%), BBIO C (OI 11, spread 31%), BBY C (spread 21%), BCRX P (OI 0, spread 25%), BCS P (spread 8%), BEKE C (spread 17%), BEPC C (OI 209, spread 41%), BF-B P (OI 0, spread 27%), BKD P (OI 2, spread 43%), BMRN C (OI 64, spread 40%), BN C (OI 283, spread 38%), BNTX C (OI 42, spread 24%), BRO C (OI 498, spread 53%), BXDC P (OI 0, spread 164%), CAG P (OI 127, spread 23%), CALY C (OI 23, spread 37%), CARS C (OI 5, spread 45%), CC P (OI 47, spread 35%), CFG P (OI 60, spread 17%), CHYM C (OI 218, spread 21%), CIM P (OI 125, spread 11%), CMC P (OI 1, spread 23%), CNP C (OI 14, spread 39%), CNQ P (OI 32, spread 19%), COGT C (OI 283, spread 43%), CPB C (spread 11%), CPRT P (OI 170, spread 35%), CRGY P (OI 294, spread 33%), CRH C (OI 90, spread 13%), CRVS C (OI 45, spread 45%), CSIQ P (spread 17%), CSTM P (OI 1, spread 26%), CYRX C (OI 4, spread 45%), DAR P (OI 17, spread 18%), DIS C (spread 12%), DOX P (OI 24, spread 27%), DPC C (OI 106, spread 42%), EMBC C (OI 83, spread 38%), ENOV C (OI 21, spread 55%), ESRT C (spread $0.75), FBIN C (OI 0, spread 34%), FER C (OI 250, spread 29%), FTI P (OI 210, spread 15%), +99 more in latest.json
- over the cap (43): AEM P (OI 41, spread 8%, cost $3,041 > cap $1,288), AMBA P (OI 46, spread 15%, cost $2,106 > cap $1,288), ANF C (OI 112, spread 9%, cost $3,031 > cap $1,546), BE C (cost $5,596 > cap $1,546; Feb 19 0.60-0.70 delta: cost $4,538 > cap $1,546), BG P (OI 463, spread 12%, cost $1,963 > cap $1,288), BIIB C (OI 275, cost $3,536 > cap $1,546), CEG P (cost $5,073 > cap $1,288; Feb 19 0.60-0.70 delta: OI 49, cost $3,996 > cap $1,288), CORT P (OI 0, spread 10%, cost $3,664 > cap $1,288), CROX C (OI 33, spread 10%, cost $2,581 > cap $1,546), DASH P (OI 261, spread 8%, cost $3,418 > cap $1,288), DK P (OI 0, spread 18%, cost $1,918 > cap $1,288), DKS C (OI 135, spread 15%, cost $2,126 > cap $1,546), DLTR C (OI 130, spread 12%, cost $1,555 > cap $1,546), DUOL C (OI 39, spread 8%, cost $3,541 > cap $1,546), EBAY P (OI 166, spread 15%, cost $1,823 > cap $1,288), ESTC P (OI 0, spread 11%, cost $2,806 > cap $1,288), EXPE P (OI 52, cost $5,506 > cap $1,288), FERG C (OI 28, cost $3,291 > cap $1,546), ILMN P (OI 31, cost $5,066 > cap $1,288), KYMR C (OI 1, spread 17%, cost $2,896 > cap $1,546), LIFE P (OI 0, spread 16%, cost $2,314 > cap $1,288), LRCX P (cost $5,905 > cap $1,288; Feb 19 0.60-0.70 delta: cost $4,901 > cap $1,288), MDT P (OI 13, spread 19%, cost $1,321 > cap $1,288), MMM C (spread 14%, cost $1,660 > cap $1,546), MRK P (OI 23, spread 11%, cost $2,346 > cap $1,288), NBIX C (OI 275, spread 21%, cost $2,078 > cap $1,546), PCVX P (OI 56, spread 22%, cost $1,806 > cap $1,288), RNG P (OI 0, spread 9%, cost $2,708 > cap $1,288), SE P (spread 10%, cost $1,475 > cap $1,288), SITE C (OI 12, spread 21%, cost $1,668 > cap $1,546), SN C (OI 28, spread 8%, cost $3,911 > cap $1,546), STT P (OI 111, spread 12%, cost $2,088 > cap $1,288), SYRE C (OI 5, spread 22%, cost $1,951 > cap $1,546), TTAN P (OI 0, spread 11%, cost $2,356 > cap $1,288), TWLO P (OI 13, cost $5,678 > cap $1,288), TWST P (OI 3, cost $6,896 > cap $1,288), TXRH C (OI 17, spread 12%, cost $1,984 > cap $1,546), URBN P (OI 7, spread 18%, cost $1,564 > cap $1,288), WIX P (OI 2, spread 11%, cost $2,506 > cap $1,288), WLK P (OI 0, spread 31%, cost $1,299 > cap $1,288), WSM P (OI 17, spread 10%, cost $3,671 > cap $1,288), ZM P (cost $1,738 > cap $1,288; Feb 19 0.60-0.70 delta: OI 128, spread 18%), ZS C (OI 252, cost $4,642 > cap $1,546)
- no strike at 0.50-0.70 delta (17): AEG C (no strike at 0.50-0.70 delta (nearest 7.5C +0.86, 10C +0.23, Apr 16)), BLMN C (no strike at 0.50-0.70 delta (nearest 10C +0.70, 12.5C +0.47, Apr 16)), DHC P (no strike at 0.50-0.70 delta (nearest 7.5P -0.49, 15P -0.83, Mar 19)), HLMN C (no strike at 0.50-0.70 delta (nearest 2.5C +0.97, 7.5C +0.70, Apr 16)), INSM C (no strike at 0.50-0.70 delta (nearest 165C +0.82, 170C +0.70, Mar 19)), LIND C (no strike at 0.50-0.70 delta (nearest 25C +0.97, 30C +0.95, Apr 16)), OPLN P (no strike at 0.50-0.70 delta (nearest 35P -0.44, 40P -0.75, Apr 16)), PK C (no strike at 0.50-0.70 delta (nearest 15C +0.91, 17.5C +0.46, Apr 16)), RXO C (no strike at 0.50-0.70 delta (nearest 22.5C +0.89, 25C +0.84, May 21)), RYN C (no strike at 0.50-0.70 delta (nearest 20C +0.73, 22.5C +0.43, May 21)), SBRA C (no strike at 0.50-0.70 delta (nearest 20C +0.73, 22.5C +0.37, Apr 16)), SLN C (no strike at 0.50-0.70 delta (nearest 7.5C +0.96, Apr 16)), STUB P (no strike at 0.50-0.70 delta (nearest 5P -0.39, 7.5P -0.77, Apr 16)), SWIM C (no strike at 0.50-0.70 delta (nearest 7.5C +0.73, 10C +0.46, May 21)), TECH C (no strike at 0.50-0.70 delta (nearest 75C +0.11, Mar 19)), UGI P (no strike at 0.50-0.70 delta (nearest 35P -0.49, 40P -0.73, Apr 16)), YMM C (no strike at 0.50-0.70 delta (nearest 7.5C +0.96, 10C +0.43, Mar 19))
- open interest under 500 (6): BEN C (OI 117 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), BHP P (OI 96), IBKR P (OI 150), NWG P (OI 101), SNY C (OI 426 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), UBS P (OI 0 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only))
- no option chain (4): AES C, EDHL C, OTF P, USA P

## Puts within 5% of the 52-week low (shadow log only): 10
- ALHC (spread over the limit), ALLY (spread over the limit), BXMT (spread over the limit), DX (Mar 19 12.5P 2.70/2.90, OI 1,727), FLG (spread over the limit), FMS (spread over the limit), INVA (spread over the limit), NAC (no option chain), SCI (spread over the limit), WB (spread over the limit)

## Shadow test (automatic; never orders)
- 80 open, 45 closed (average -10.1% a trade, 14 wins). Last updated 2026-12-02. Full tables: results/shadow.md
- This run: 1 closed (RDDT +0%), 5 opened (CCJ P 9, RIO P 8, NEE C 7, DX P 6, CBRS C 3), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (8 of 20 closed trades scoring 7+, average -37.6%)
- Puts scoring 7+ vs the random benchmark: not yet (21 closed, average +5.4% vs benchmark -7%, gap +12.4% against 2 standard errors 63.5%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 156)
- COO 58.7: below 20d low 58.88 but vol 1.49x
- PM 179.74: below 20d low 182.50 but vol 1.48x
- WDAY 173.2: below 20d low 173.36 but vol 1.47x
- CHWY 19.42: below 20d low 19.50 but vol 1.47x
- VIRT 61.26: above 20d high 59.61 but vol 1.42x
- DRH 14.72: above 20d high 14.70 but vol 1.42x
- OZK 47.23: below 20d low 47.93 but vol 1.41x
- ITT 228.6: above 20d high 224.50 but vol 1.40x
- COLB 28.5: below 20d low 28.70 but vol 1.40x
- EL 116.46: above 20d high 114.94 but vol 1.37x
- MNRO 7.09: below 20d low 7.34 but vol 1.35x
- GO 10.48: below 20d low 11.35 but vol 1.34x
- CVBF 21.18: below 20d low 21.43 but vol 1.32x
- REPL 25.35: above 20d high 24.32 but vol 1.30x
- ABX 5.97: below 20d low 6.15 but vol 1.26x
- NN 11.19: above 20d high 10.79 but vol 1.23x
- JNJ 265.81: below 20d low 266.17 but vol 1.23x
- BWA 52.32: above 20d high 51.75 but vol 1.23x
- LVS 37.86: below 20d low 38.20 but vol 1.22x
- APG 46.74: above 20d high 46.37 but vol 1.21x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-01 (left out of the ranking): 4 (BIPC, ITGR, LXFR, UTZ)
- Too little history: 19 (ACCV (only 40 bars), ACHV (only 11 bars), ADRX (only 47 bars), AIOK (only 37 bars), BKH (only 7 bars), CTY (only 32 bars), DV (only 1 bars), ETRA (only 52 bars), HYAC (only 16 bars), HZO (only 1 bars), IAM (only 33 bars), KVUE (only 1 bars), LYCA (only 27 bars), NWE (only 2 bars), PCRX (only 1 bars), ROKU (only 2 bars), VAL (only 2 bars), VYLR (only 43 bars), XIII (only 52 bars))
- Option chains: 242 read from Public's API (market data only), 5 missing (AES, EDHL, NAC, OTF, USA); Cboe rate-limit retries 0; option step took 189s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 70 names needed a date, 1 looked up today (the rest reused from the last 2 days), 0 failed, 70 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 9 names checked; failed for AMZN, CBRS, CCJ, DX, KGC, NEE, PYPL, RIO, STM
