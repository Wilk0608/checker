# Setup scan: final bars of 2026-12-04
Run 2026-12-07 10:00 ET | scanned 2,517 | passed price $5-275 and 20-day avg vol 1M+: 1,475 | setups 276 (calls 146, puts 130) | contract passes the option rules: 9 | SPY 3M -5.5%
Universe: SAVED LIST from 2026-11-10 07:22 UTC (2,441 stocks): the screener failed today (HTTPError: HTTP Error 403: Forbidden). Sectors: GICS sectors (iShares Russell 3000) for 1,863, Nasdaq labels for the other 578

**Market regime** (final bars of 2026-12-04): SPY 728.08 is below its 50-day average (753.89) and below its 200-day (734.65); QQQ 654.41 is below its 50-day average (698.3) and below its 200-day (685.23); VIX 21.67 (23.81 five sessions earlier). Fed signals: 1 of 3 easing (3-month T-bill 4.22% vs 3.76% three months ago (rising: tightening); 10-year 5.02% vs its 50-day average 5.07% (below: easing); dollar index 104.9 vs its 50-day average 102.61 (above: tightening)). WASHOUT (VIX at 28+ or SPY under both averages): in the backtest calls did best in these periods unless all three Fed signals were tightening.

Option check: caps from plan.json (updated 2026-11-11): balance $25,769.00, Proving, Normal -> Medium $1,546, High $2,577, puts $1,288. Bar: calls 9+, puts 10+ (a 9 call is Medium conviction and is sized at the Medium cap; 10+ is High conviction, at the High cap; a call whose contract fits only the High cap needs 10). Puts are shadow-only (plan.json real_puts false): no real put trades. Fed point, auto (1 of 3 easing): puts get the Fed point, calls don't. Quotes: Cboe delayed (files 12-07 10:02 ET to 12-07 10:07 ET; 271 of 271 taken in regular hours). A * on a spread means closing or after-hours quotes: the plan judges spreads on regular-hours quotes only, so that spread is provisional and didn't fail the contract.

Free data (Yahoo bars, Cboe/Nasdaq quotes, Nasdaq calendars). Verify every finalist on live broker data before scoring.

**How to read it.** Score = trend (0-2) + relative strength (0-1) + reward-to-risk (0-2, target capped at the 1-sigma move using the higher of IV and HV20) + liquidity (0-2) + pricing (0-2) of the contract shown + catalyst (1 when an earnings date falls inside the option's life: a date on the calendar, or a stock's next quarterly report when the contract has 95+ days left and the date isn't scheduled yet). The session adds the Fed point when its Fed read supports the direction (plan.json fed_bias, above); a confirmed date adds no second catalyst point: Max = Score + Fed point (0 or 1), plus 1 only for a stock whose shorter contract may still contain a report the calendar doesn't list yet. Calls need 9, puts 10 (plan.json min_score); only setups whose contract passes the plan's option rules and whose Max reaches the bar are in the tables. Contract = what the plan would buy (first monthly 90+ days out, or 60+ when that doesn't fit the cap; delta 0.60-0.70 or 0.50-0.60 as allowed, OI 500+, spread 8% or less, cost under the cap); Cost = one contract at mid + a quarter of the spread + $1, x lots under the cap. BE sigma = breakeven distance in 1-sigma moves to expiration.

Contract timing for an entry on 2026-12-07: 2027-03-19 expiration (first monthly 90+ days out), time stop 2027-02-26; if that doesn't fit the cap, 2027-02-19 with time stop 2027-01-29. Stop = the stock level that ends the trade on a close (10-session extreme, kept 2 to 3 ATR away).

## Calls ready to verify (Max 9+, no earnings within 2 weeks): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Calls with earnings within 2 weeks (pre-event rule; the test result is provisional): 0
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Puts: shadow test only, no real put trades (rules v7.8): 6 with a passing contract
- Score in brackets: SLB (7), STM (7), DKNG (7), C (6), OXY (6), M (6)

## Merger filings in the last 120 days: 0 (read the filing first; a stock agreed to be acquired is an automatic reject)
| Ticker | Setup | Close | Stop | Target | R:R | Contract | Delta | Bid/Ask (spread) | OI | Cost | IV/HV | BE sigma | Score (T+RS+RR+L+P+C) | Max | Earnings | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none | | | | | | | | | | | | | | | | |

## Contract passes but the score can't reach the bar: 9
- Calls (Score/Max): S (8/8), IBM (8/8), PHG (5/5)
- Puts (Score/Max): shadow-only, listed above

## No contract passes the option rules: 237 of 246 setups
- spread over the limit (168): AA P (spread 8%), ACAD P (spread 45%), ACIW P (OI 1, spread 45%), ADNT P (OI 43, spread 37%), ADPT C (OI 39, spread 72%), AHR C (OI 12, spread 27%), ALH C (OI 7, spread 31%), AMCR C (OI 13, spread 19%), AMPL C (spread 31%), AMTM C (OI 56, spread 46%), APLE C (OI 345, spread 57%), APTV P (OI 71, spread 23%), ATEN C (OI 55, spread 9%), AXTA C (OI 8, spread 46%), BAH C (OI 322, spread 19%), BALL C (OI 36, spread 24%), BAX C (spread 33%), BB C (spread 16%), BCRX P (OI 2, spread 37%), BCS P (OI 192, spread 10%), BEKE C (spread 11%), BEPC C (OI 279, spread 35%), BF-B C (spread 37%), BNTX C (OI 42, spread 21%), BOBS C (OI 53, spread 81%), BOX C (spread 12%), BRO C (spread 48%), BSX C (spread 14%), BYND C (OI 327, spread 35%), CALY C (OI 23, spread 25%), CC P (OI 99, spread 94%), CHYM C (OI 334, spread 22%), COGT C (OI 0, spread 50%), CPB C (spread 23%), CPRT P (OI 333, spread 29%), CRH C (OI 158, spread 21%), CRVS C (OI 46, spread 56%), CSTM P (OI 62, spread 23%), CTRI C (OI 22, spread 36%), CVBF P (OI 2, spread 128%), CXM P (OI 0, spread 59%), CYRX C (OI 0, spread 65%), DAR P (OI 5, spread 14%), DG C (OI 58, spread 12%), DIS C (spread 8%), DOCU C (OI 140, spread 19%), DRVN P (OI 160, spread 71%), EBC P (OI 1, spread 46%), ELAN C (OI 22, spread 26%), EMR C (OI 220, spread 16%), ENOV C (OI 48, spread 92%), ENR C (OI 213, spread 25%), EQNR P (OI 191, spread 11%), EXE P (OI 19, spread 22%), FAST C (OI 242, spread 27%), FBIN C (OI 0, spread 42%), FIGS C (OI 188, spread 26%), FLYW C (OI 293, spread 81%), FOUR C (OI 128, spread 19%), FOXA C (OI 273, spread 15%), +108 more in latest.json
- over the cap (41): ADSK P (OI 15, spread 12%, cost $4,189 > cap $1,288), ALNY C (OI 9, spread 8%, cost $2,421 > cap $1,546), AU P (OI 4, spread 20%, cost $2,151 > cap $1,288), BE C (cost $4,126 > cap $1,546; Feb 19 0.60-0.70 delta: cost $4,429 > cap $1,546), CHKP C (OI 72, spread 11%, cost $2,598 > cap $1,546), CRWD C (OI 435, cost $4,755 > cap $1,546), DHI C (OI 13, spread 16%, cost $1,926 > cap $1,546), DHR C (OI 95, cost $2,018 > cap $1,546), DINO P (OI 115, spread 14%, cost $1,771 > cap $1,288), DLR P (OI 11, spread 11%, cost $2,624 > cap $1,288), DXCM P (OI 75, spread 19%, cost $1,398 > cap $1,288), EBAY P (OI 68, spread 19%, cost $1,555 > cap $1,288), FDXF C (OI 50, spread 15%, cost $1,594 > cap $1,546), FERG C (OI 26, cost $3,459 > cap $1,546), FIVE P (OI 5, cost $4,696 > cap $1,288), FTNT C (cost $2,821 > cap $1,546), FUTU P (OI 14, spread 10%, cost $3,016 > cap $1,288), IBKR P (OI 173, spread 17%, cost $1,376 > cap $1,288), JBL P (OI 85, cost $6,104 > cap $1,288), LSCC C (OI 60, spread 8%, cost $2,961 > cap $1,546), LULU P (spread 13%, cost $1,862 > cap $1,288), MDB P (OI 114, cost $8,886 > cap $1,288), MMM C (spread 10%, cost $1,646 > cap $1,546), NTAP P (OI 29, spread 8%, cost $3,766 > cap $1,288), OKTA C (OI 323, cost $4,462 > cap $1,546), PBF P (OI 2, spread 12%, cost $1,904 > cap $1,288), PFG P (OI 0, spread 27%, cost $1,299 > cap $1,288), RMD C (OI 28, spread 11%, cost $2,598 > cap $1,546), SCCO P (OI 191, spread 9%, cost $3,986 > cap $1,288), SE P (spread 15%, cost $1,706 > cap $1,288), SN C (OI 180, cost $4,081 > cap $1,546), STT P (OI 110, spread 14%, cost $2,156 > cap $1,288), SYRE C (OI 3, spread 23%, cost $1,848 > cap $1,546), TIGO P (OI 0, spread 17%, cost $1,856 > cap $1,288), URBN P (OI 11, spread 24%, cost $1,288 > cap $1,288), USO P (cost $2,154 > cap $1,288; Feb 19 0.60-0.70 delta: OI 15, cost $2,096 > cap $1,288), VSXY P (OI 18, spread 12%, cost $1,711 > cap $1,288), WSM P (OI 3, spread 13%, cost $2,796 > cap $1,288), XLK P (cost $1,684 > cap $1,288; Feb 19 0.60-0.70 delta: OI 0, spread 10%, cost $1,950 > cap $1,288), XOP P (spread 10%, cost $1,837 > cap $1,288), ZM P (spread 12%, cost $1,652 > cap $1,288)
- no strike at 0.50-0.70 delta (20): ATEC P (no strike at 0.50-0.70 delta (nearest 7.5P -0.45, 10P -0.72, Apr 16)), BLMN C (no strike at 0.50-0.70 delta (nearest 10C +0.71, 12.5C +0.50, Apr 16)), CDP P (no strike at 0.50-0.70 delta (nearest 35P -0.76, 55P -0.86, Mar 19)), CURB C (no strike at 0.50-0.70 delta (nearest 25C +0.86, 30C +0.48, Mar 19)), GPK C (no strike at 0.50-0.70 delta (nearest 10C +0.79, 12.5C +0.40, Mar 19)), GTN C (no strike at 0.50-0.70 delta (nearest 5C +0.95, 7.5C +0.49, May 21)), LAUR P (no strike at 0.50-0.70 delta (nearest 35P -0.49, 40P -0.74, Mar 19)), LBTYA C (no strike at 0.50-0.70 delta (nearest 10C +0.73, 12.5C +0.33, Apr 16)), LBTYK C (no strike at 0.50-0.70 delta (nearest 10C +0.71, 12.5C +0.41, Apr 16)), LIND C (no strike at 0.50-0.70 delta (nearest 25C +0.98, 30C +0.96, Apr 16)), MTG P (no strike at 0.50-0.70 delta (nearest 25P -0.28, 30P -0.72, Mar 19)), NABL C (no strike at 0.50-0.70 delta (nearest 5C +0.71, 7.5C +0.35, Apr 16)), OGN C (no strike at 0.50-0.70 delta (nearest 10C +0.91, 12C +0.72, Mar 19)), SNN C (no strike at 0.50-0.70 delta (nearest 30C +0.70, 35C +0.35, Mar 19)), SPNT C (no strike at 0.50-0.70 delta (nearest 22.5C +0.83, 25C +0.70, Apr 16)), SSL P (no strike at 0.50-0.70 delta (nearest 15P -0.72, 17.5P -0.76, Mar 19)), SWIM C (no strike at 0.50-0.70 delta (nearest 7.5C +0.74, 10C +0.48, May 21)), UGP P (no strike at 0.50-0.70 delta (nearest 7.5P -0.74, 15P -0.85, May 21)), VRNS C (no strike at 0.50-0.70 delta (nearest 30C +0.98, 40C +0.98, Mar 19)), WLTH P (no strike at 0.50-0.70 delta (nearest 10P -0.44, 12.5P -0.77, May 21))
- open interest under 500 (5): ASST P (OI 122), FIG P (OI 176 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), NVS C (OI 273 (0.50-0.60 not allowed: the 0.60-0.70 strikes failed on open interest only)), TD P (OI 169), TTE P (OI 8)
- no option chain (3): EDHL C, GOF P, TLK P

## Puts within 5% of the 52-week low (shadow log only): 30
- AI (spread over the limit), ALLY (spread over the limit), ARE (spread over the limit), BANC (no strike at 0.50-0.70 delta), BKV (spread over the limit), BLSH (spread over the limit), CNM (spread over the limit), COIN (over the cap), CRCL (over the cap), DAN (spread over the limit), DEI (spread over the limit), DX (spread over the limit), EMN (spread over the limit), EQT (spread over the limit), ETHA (Mar 19 40P 9.20/9.65, OI 2,809), FBRT (spread over the limit), FHB (spread over the limit), FLG (spread over the limit), FNB (spread over the limit), GRFS (spread over the limit), HESM (spread over the limit), HUBG (spread over the limit), IBIT (Mar 19 33P 7.65/8.10, OI 3,624), MSTR (over the cap), NAC (no option chain), NMZ (no option chain), ORCL (over the cap), SLM (spread over the limit), STWD (spread over the limit), WHR (spread over the limit)

## Shadow test (automatic; never orders)
- 84 open, 50 closed (average -10.7% a trade, 16 wins). Last updated 2026-12-07. Full tables: results/shadow.md
- This run: 2 closed (GME -28%, DKS -64%), 3 opened (S C 8, C P 7, OXY P 7), 0 without a quote.
- Calls scoring 7+ vs the random benchmark: not yet (9 of 20 closed trades scoring 7+, average -40.6%)
- Puts scoring 7+ vs the random benchmark: not yet (24 closed, average +5.1% vs benchmark -7%, gap +12.1% against 2 standard errors 57.0%)

## Watch: closed past a 20-day trigger, volume short of 1.5x (top 20 of 189)
- TKO 208.37: above 20d high 203.96 but vol 1.44x
- UDR 37.37: above 20d high 37.07 but vol 1.42x
- ZION 60.02: below 20d low 60.10 but vol 1.39x
- ONB 22.93: below 20d low 23.08 but vol 1.39x
- BHC 9.26: above 20d high 8.87 but vol 1.39x
- DRH 15.04: above 20d high 14.72 but vol 1.38x
- RBRK 122.65: above 20d high 118.74 but vol 1.35x
- QSR 80.81: above 20d high 79.83 but vol 1.33x
- BMNR 12.27: below 20d low 12.98 but vol 1.33x
- SRE 81.83: above 20d high 81.81 but vol 1.31x
- STTK 5.29: above 20d high 5.25 but vol 1.30x
- FOX 61.31: above 20d high 61.11 but vol 1.28x
- DFTX 35.81: above 20d high 35.39 but vol 1.28x
- XPO 200.72: above 20d high 195.00 but vol 1.27x
- EW 107.67: above 20d high 107.15 but vol 1.27x
- CRM 180.23: below 20d low 180.62 but vol 1.27x
- TAL 9.11: below 20d low 9.36 but vol 1.24x
- GLXY 10.36: below 20d low 11.22 but vol 1.22x
- BMY 64.88: above 20d high 63.43 but vol 1.21x
- BAC 46.8: below 20d low 47.04 but vol 1.21x

## Data notes
- No data: 1 (UHAL.B)
- No final bar for 2026-12-04 (left out of the ranking): 5 (BIPC, ITGR, LXFR, ROKU, UTZ)
- Too little history: 23 (ACCV (only 43 bars), ACHV (only 14 bars), ADRX (only 50 bars), AES (only 1 bars), AIOK (only 40 bars), BKH (only 7 bars), CTY (only 35 bars), DSGR (only 3 bars), DV (only 1 bars), ETRA (only 55 bars), HYAC (only 19 bars), HZO (only 1 bars), IAM (only 36 bars), IPXG (only 1 bars), KVUE (only 1 bars), LYCA (only 30 bars), NWE (only 2 bars), PCRX (only 1 bars), PSNL (only 3 bars), TECH (only 1 bars))
- Option chains: 271 read from Public's API (market data only), 5 missing (EDHL, GOF, NAC, NMZ, TLK); Cboe rate-limit retries 0; option step took 255s
- Earnings dates: Nasdaq's calendar refused the request, so Yahoo was asked, one name at a time: 74 names needed a date, 74 looked up today (the rest reused from the last 2 days), 0 failed, 74 with a report date. Yahoo's dates for later quarters are estimates
- Pre-event tests: 0 run
- Merger filings: 11 names checked; failed for C, DKNG, ETHA, IBIT, IBM, M, OXY, PHG, S, SLB, STM
