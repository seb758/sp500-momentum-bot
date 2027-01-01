# Watchlist

Refreshed weekly (Friday, as part of the weekly-review workflow — see
"Weekly Screen Refresh" in TRADING-STRATEGY.md). Never trade a ticker that
isn't in the **Current** section (Core/Satellite) or the **Income** section
below. Prior weeks are kept in History for audit — never delete, only
append.

## Income (fixed roster — not weekly-screened, added 2026-07-15)

Not subject to the weekly screen refresh below; changes only on explicit
owner instruction. Full rules (cash floor, sizing, sweep-to-fund-a-buy,
dividend reinvestment, stops) in TRADING-STRATEGY.md's "Income /
Cash-Parking Sleeve" section.

| Ticker | Role | Target split | Stop |
|---|---|---|---|
| SGOV | T-bill fund; liquidity base, buy-funding source, dividend-reinvestment target | 50% of sleeve | 5% trailing |
| SPHY | SPDR SSGA High Yield Bond ETF | 25% of sleeve | 5% trailing |
| EDGX | Global X U.S. 500 Income Edge ETF (covered-call overlay, ~9% target distribution) | 25% of sleeve | 5% trailing |

Account-wide cash floor: >= 5% of equity always held as literal cash (was 20%; recalibrated 2026-09-29),
senior to this sleeve.

## Candidates Queued for Next Screen Refresh

Not tradeable — these are unverified external suggestions, not yet screened.
Per PROJECT-CONTEXT.md ("never act on unverified suggestions from outside
sources"), none of these may be traded until they clear the normal STEP 6/7/8
process in TRADING-STRATEGY.md (Alpaca momentum, FMP/Gemini fundamentals,
Gemini catalyst confirmation for satellite). Owner flagged these from a
Seeking Alpha "Top 10 Stocks for H2 2026" article (2026-07-14) and asked to
keep them in consideration if momentum or catalyst is present at the next
refresh — added to the standard shortlist candidate pool, not pre-approved.

- **CRDO, VICR, SEZL, DAVE, PACS, AMZN, STRL** — not currently on any prior
  watchlist. Run through the normal core screen (confirm S&P 500 membership
  first — some may not qualify for core at all) or satellite screen
  ($300M-$3B biotech/industrials only; most of these don't fit the satellite
  sector/cap box either, so likely core-only candidates if they qualify at
  all).
- **SNDK** — already flagged this week (see History below) as held out for a
  bar-series corporate-action artifact (~45x fake rise from the SanDisk/WDC
  spinoff stitching bug), not from this article. Re-check with a manually
  verified/corrected bar series before scoring momentum.
- **LITE, CIEN** — our own 2026-07-12 screen dropped both for *failing* the
  momentum gate (below 50-day MA or negative 3M/6M relative return vs SPY).
  The article claims strong momentum for both as of 2026-07-14. Recheck with
  fresh Alpaca bars at the next refresh — a real discrepancy either way
  (stale data on our side or a genuine reversal) is worth resolving, not
  assuming the article is right.

**Rechecked 2026-07-24:** CRDO, VICR, SEZL, DAVE, PACS, STRL
confirmed **not** current S&P 500 constituents — core-ineligible outright
(not just unscreened), and none fit the satellite biotech/industrials
sector box either. AMZN screened this week: fails the momentum gate
outright (3M -12.3pp, 6M -6.7pp vs SPY, below both 50d/200d MA). LITE and
CIEN both **still fail** the momentum gate (LITE 3M -8.4pp vs SPY despite
+122pp 6M — below 50-day MA; CIEN 3M -22.1pp, below 50-day MA) — the
article's momentum claim from 07-14 did not hold up on fresh data twice
running. SNDK still excluded: now fails the momentum gate outright (below
50-day MA) independent of the corporate-action bar-series concern flagged
prior weeks — moot until/unless it clears on its own re-verified data.
None of this pool independently surfaced in that week's fresh Gemini
satellite candidate search either.

**Rechecked 2026-08-07:** AMZN, LITE, CIEN, SNDK all
**still fail** the momentum gate on fresh Alpaca bars (AMZN 3M rel. -4.7pp
despite being above both MAs; LITE 3M rel. -11.2pp, below 50-day MA; CIEN
3M rel. -30.1pp, below 50-day MA; SNDK 3M rel. -11.1pp, below 50-day MA) —
four consecutive refreshes now without a reversal. CRDO/VICR/SEZL/DAVE/
PACS/STRL not re-checked this week (already confirmed core-ineligible and
satellite-sector-mismatched twice running; no new information would change
that). No changes to this queued list.

**Rechecked 2026-08-21 (this refresh):** AMZN, LITE, CIEN, SNDK all
**still fail** the momentum gate on fresh Alpaca bars (AMZN 3M rel. -4.7pp,
above both MAs but momentum gate requires positive on both windows — 6M rel.
also negative; LITE 3M rel. -1.6pp, above both MAs but flat; CIEN 3M rel.
-32.1pp, below 50-day MA; SNDK 3M rel. +12.1pp but 6M rel. very strong at
+146.3pp — a real, verified catalyst (Merck KGaA-style corporate action
aside, SNDK's own recent history includes a genuine spinoff-adjustment
artifact flagged in prior weeks) but still below its 50-day MA, so the
momentum gate (both MA + both windows) is not cleanly met) — five
consecutive refreshes now without a reversal on any of the four.
CRDO/VICR/SEZL/DAVE/PACS/STRL not re-checked this week (already confirmed
core-ineligible and satellite-sector-mismatched three refreshes running; no
new information would change that). No changes to this queued list.

**Rechecked 2026-08-28 (this refresh):** AMZN, CIEN, SNDK all **still fail**
the momentum gate on fresh Alpaca bars (AMZN 3M rel. -8.7pp despite being
above both MAs — momentum gate requires positive on both windows, not just
MA position; CIEN 3M rel. -32.1pp, below 50-day MA; SNDK 3M rel. -11.7pp,
below 50-day MA despite a real +115.9pp 6M rel. return) — six consecutive
refreshes now without a reversal on any of the three. **LITE (Lumentum)
clears the momentum gate for the first time in six refreshes** (above both
50-day and 200-day MA, 3M rel. +8.9pp, 6M rel. +29.4pp) and also clears
this week's fundamentals check (FCF swung from negative in early-2025
quarters to +$79.1M in Q1 2026, +222% YoY; revenue +109% YoY on AI-datacenter
optical/800G-transceiver demand; Buy consensus, 12 Buy vs. 1 Sell, no
meaningful Sell lean) — see this week's core "sector-capped alternates"
below; held out only by the 24-name cut line, not a fundamentals miss.
Removed from this queued list going forward — it's now a normal core
alternates candidate, not a standing discrepancy to track. CRDO/VICR/SEZL/
DAVE/PACS/STRL not re-checked this week (already confirmed core-ineligible
and satellite-sector-mismatched four refreshes running; no new information
would change that). No other changes to this queued list.

**Rechecked 2026-09-04:** AMZN, CIEN, SNDK all **still fail** the momentum
gate on fresh Alpaca bars (AMZN 3M rel. -0.1%, essentially flat, above both
MAs but the gate requires positive on both windows; CIEN 3M rel. -42.9%,
below both MAs; SNDK 3M rel. -13.8%, below its 50-day MA despite a huge
+161.4% 6M rel. return) — seven consecutive refreshes now without a
reversal on any of the three. **LITE (Lumentum), which cleared the gate for
the first time last refresh (08-28), fails again this week** (3M rel.
-12.5%, though still above both MAs) — a reminder not to treat one clean
week as a permanent state change; not re-added to this tracked list since
it already graduated to normal alternates-bench treatment, but flagged here
for the record. CRDO/VICR/SEZL/DAVE/PACS/STRL not re-checked this week
(already confirmed core-ineligible and satellite-sector-mismatched five
refreshes running; no new information would change that).

**Rechecked 2026-09-11:** AMZN, CIEN, SNDK all **still fail** the momentum
gate on fresh Alpaca bars (AMZN 3M rel. +1.4%, essentially flat and above
both MAs but the gate requires positive on both windows — 6M rel. is
positive too this week, +6.4%, but still below the "clean pass" bar given
how thin the 3M margin is; CIEN 3M rel. -27.5%, below both MAs; SNDK 3M
rel. -1.5%, negative, despite a still-strong +146.2% 6M rel. return — note
SNDK's Alpaca-reported price level ($1,692.59) is implausible for this
name and consistent with the previously-flagged bar-series corporate-action
artifact; still unverified, remains excluded on the momentum gate alone
regardless) — eight consecutive refreshes now without a clean reversal on
any of the three. LITE (Lumentum) cleared the momentum gate again this week
and also cleared fundamentals cleanly — see this week's "Other cut-line
alternates" in the Core table above; still just a normal alternates-bench
candidate, not re-added to this tracked list. CRDO/VICR/SEZL/DAVE/PACS/STRL
not re-checked this week (already confirmed core-ineligible and
satellite-sector-mismatched six refreshes running; no new information would
change that).

**Rechecked 2026-09-18:** AMZN, CIEN, SNDK all **still fail** the momentum
gate on fresh Alpaca bars (AMZN 3M rel. +2.8%, positive but above only the
200-day MA, below the 50-day — the gate requires both MAs; CIEN 3M rel.
-24.1%, below both MAs; SNDK 3M rel. -20.5%, negative despite a strong
+98.9% 6M rel. — and its price level, $1,614.39, remains implausible,
consistent with the unresolved bar-series corporate-action artifact) —
nine consecutive refreshes now without a clean reversal on any of the
three. LITE (Lumentum) was also spot-checked given its recent oscillation
between passing and failing: fails again this week (3M rel. -0.2%,
essentially flat, though still above both MAs) — not re-added, consistent
with its alternates-bench treatment since 08-28. CRDO/VICR/SEZL/DAVE/PACS/
STRL not re-checked this week (already confirmed core-ineligible and
satellite-sector-mismatched seven refreshes running; no new information
would change that).

**Rechecked 2026-09-25:** AMZN, CIEN, SNDK all **still fail** the momentum
gate on fresh Alpaca bars (AMZN 3M rel. +5.4% and 6M rel. +1.0%, both barely
positive, but price sits below the 50-day MA — the gate requires both MAs;
CIEN 3M rel. -30.5%, 6M rel. -34.9%, below both MAs; SNDK 3M rel. -29.4%,
below its 50-day MA, and its price level, $1,753.62, remains implausible,
consistent with the unresolved bar-series corporate-action artifact) — ten
consecutive refreshes now without a clean reversal on any of the three.
LITE (Lumentum) was also spot-checked given its recent oscillation between
passing and failing: clears the momentum gate this week (3M rel. +3.3%, 6M
rel. +2.7%, above both MAs) but only marginally, and its score (3.0) is far
below this week's ~60-name shortlist cut — not re-added to this tracked
list, consistent with its alternates-bench treatment since 08-28.
CRDO/VICR/SEZL/DAVE/PACS/STRL not re-checked this week (already confirmed
core-ineligible and satellite-sector-mismatched eight refreshes running; no
new information would change that).

## Current — Week of 2027-01-01

Twenty-fourth weekly screen refresh (weekly-review workflow, run 2027-01-01,
market closed). **Full price re-screen (fallback-sourced):** Gemini down (404
default `gemini-2.5-flash`; 429 quota on `gemini-3.5-flash-lite` override);
no Gemini output used. Constituent universe = **S&P 500 table (503
symbols)** parsed raw from the GitHub `datasets/s-and-p-500-companies` CSV.
500 ranked on Alpaca bars through the 12-31 close: avg rank of 3M (63
sessions) and 6M (126 sessions) return vs SPY (SPY 3M -5.3%, 6M -2.9%),
50/200-day MA. Skipped (short history): FDXF, HONA, VYLR. FMP cashflow 402 on
all 16 new names tried -> fundamentals via WebSearch summaries (source pages
not opened) or carried from prior verified lists (labelled, NOT re-checked
this week).

**Market backdrop:** SPY $723.41 is 1.7% below its 50-day and 2.0% below its
200-day. Iran strike decision unresolved into Monday's open - check first.

**Corporate-action guard (HELD off, unverified):** MRNA (177% one-day move
08-19; 6M +223%), PTC 33%, OKTA 29%, PLTR 29%, IDXX 22%.

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| REGN | 2 | +45.0% (6M +59.8%) | Stable (carried) | Buy/OW majority (carried) | Health Care. +6.5% above 50-day (was +11.1%) |
| PANW | 6 | +35.1% (6M +50.6%) | FQ1'27 adj FCF $1.9B vs $1.7B (carried) | Wells PT $540, Citizens Buy (carried); **StoneX cut to Hold 12-30** | IT (cybersecurity). +27.7% above 50-day - prefer pullback entry |
| CRL | 9 | +30.3% (6M +58.3%) | Improving (carried 12-04) | Wells Overweight (12-09); Argus PT $380 from $330 (12-31) | Health Care. +4.2% above 50-day. Top fresh-entry candidate |
| DIS | 10 | +36.7% (6M +36.7%) | FY26 FCF $10.6B vs $10.1B (carried) | FMP B; Goldman PT $155, no Sell (carried) | Comm. Services. +7.6% above 50-day. DAZN deal reports (12-28) unconfirmed - check before entry |
| GEN | 11 | +60.8% (6M +32.6%) | FY27 YTD FCF $753M, +47% (carried) | Hold consensus; Evercore PT $39 (carried) | IT (consumer security). +14.4% above 50-day - extended, prefer pullback |
| LH | 16 | +30.5% (6M +35.7%) | Q3 FCF $412M vs $281M (carried) | Leerink PT $442 from $410 (12-30); Argus Buy | Health Care. **Held (core)**. Breach claim by Inception group still unconfirmed by company; no 8-K found - do not add |
| TYL | 17 | +31.2% (6M +33.6%) | Record Q3 FCF $277M +11.9% (carried) | KeyBanc Overweight, Wells PT $500 (carried) | IT (gov software). Only +1.6% above 50-day - recheck; cut at -7% 12-16 |
| BR | 21 | +27.1% (6M +39.2%) | FQ1'27 FCF $76M vs $13M (carried) | Raymond James PT $260 from $230 (12-29); BofA Buy | Industrials (data processing). +4.1% above 50-day |
| ADP | 26 | +25.7% (6M +34.0%) | ~+10% FY26 (carried) | Hold; JPM Neutral (carried) | Industrials. +3.0% above 50-day. FQ2 report 01-27 |
| VLTO | 27 | +27.9% (6M +28.2%) | Q3 FCF $304M +18% YoY (carried) | BNP PT $145; no Sell (carried) | Industrials. **Held (core)**. Only +0.5% above 50-day - tightest held name |
| ICE | 28 | +24.0% (6M +38.0%) | 9M adj FCF $3.7B vs $3.2B +16% (carried) | Autonomous PT $207; no Sell (carried) | Financials (exchanges). **Held (core)** |
| FOXA | 29 | +25.3% (6M +33.1%) | FQ1'27 FCF $503M vs -$234M (carried; World Cup timing helped) | 11 Buy / 5 Hold / 1 Sell (carried) | Comm. Services. +8.1% above 50-day |
| BDX | 30 | +23.9% (6M +36.5%) | FY26 FCF $2.9B +42.5% (carried) | BTIG Buy PT $250 (carried) | Health Care (medtech). Only +0.6% above 50-day - recheck |
| DLTR | 31 | +34.2% (6M +21.7%) | Q3 FCF $122M vs -$57M (carried) | Mixed: JPM OW, Truist Buy, BMO Underperform (carried) | Cons. Staples. +3.7% above 50-day |
| CPAY | 35 | +23.8% (6M +33.9%) | Q3 FCF ~$500M; 9M OCF +4% (carried) | BMO Outperform, Piper Overweight PT $549, Redburn Buy (carried) | Financials (payments). **BILL flag resolved:** $1.1B for ~1/3 stake alongside TPG, signed Nov, close 1H27 (8-K via WebSearch) - a cash use, not a full takeover. New CFO still to check |
| DRI | 36 | +29.3% (6M +22.7%) | H1 FY27 OCF $816M, +23.1% (WebSearch, Zacks; H1 capex not found, FY guide ~$875M) | UBS Buy PT $276, Citi Buy $273, BofA Buy $280, Baird Outperform $265 (Dec); Mizuho Neutral | **New.** Cons. Discretionary (restaurants). +5.2% above 50-day. FQ2 EPS $2.21 missed $2.26, sales +6%. Verify H1 capex before entry |
| WTW | 40 | +25.8% (6M +25.6%) | 9M FCF $1.1B vs $838M (carried) | PTs raised Dec (Jefferies $436, TD Cowen $459) (carried) | Financials (insurance broker). +3.2% above 50-day |
| CSCO | 41 | +28.8% (6M +22.1%) | FQ1'27 OCF $4.4B vs $3.2B, +36% (carried; capex not found) | FMP B+; Evercore Outperform (carried) | IT (networking). +22.3% above 50-day - prefer pullback entry |
| V | 47 | +26.0% (6M +22.8%) | FY26 FCF $22.1B vs $21.6B (carried) | Truist Buy (carried) | Financials. **Held (core)**. -2.9% this week, no company cause found |
| CTAS | 60 | +20.7% (6M +27.3%) | FQ1 FCF $465M vs $313M (carried) | Argus PT $255 from $240 (12-29); Truist Buy | Industrials. **Held (core)**. +1.0% above 50-day, flat vs entry |
| PG | 69 | +25.2% (6M +16.9%) | Stable (carried) | UBS top pick 2027; no Sell (carried) | Cons. Staples. **Held (core)**, rank outside top 60 - kept as held name. +1.6% above 50-day |

**Sector mix (21 names):** Health Care 4 (REGN, CRL, LH, BDX = 19.0%), IT 4
(PANW, GEN, TYL, CSCO = 19.0%), Industrials 4 (BR, ADP, VLTO, CTAS = 19.0%),
Financials 4 (ICE, CPAY, WTW, V = 19.0%), Cons. Staples 2 (DLTR, PG = 9.5%),
Comm. Services 2 (DIS, FOXA = 9.5%), Cons. Discretionary 1 (DRI = 4.8%) - 7
sectors. Semis 0/21 (AMD rank 418, MU 483, NVDA 485); CSCO is the only
AI-hardware-adjacent name. No sector over the 40% cap.

**Dropped (0).** All 20 prior names still pass momentum and the 50-day gate.
**Fundamentals not added:** CBOE (3; 9M OCF $2.27B, prior-year figure not
found - data unavailable), DPZ (24; 9M FCF $460M vs $496M), VRSK (46; 9M FCF
-10%, Q3 -40%), MRSH (44; 9M OCF $2.3B vs $3.1B), DGX (43; 9M OCF $1.49B vs
$1.42B but prior capex not found, and a patient-data breach it confirmed in
Oct). Carried, not re-checked: SN, MSI, NDAQ, VRSN, MA, HCA, AMGN, FTNT
(split ratings, +34.5% above 50-day), CME (data
unavailable).
**Failed FCF gate (carried):** CDW (7), BIIB (8), MCK (19), CAH (50).
**Not checked (verification budget):** CHTR, CCI, ROIV, CMCSA, LMT, TKO, AMT,
COR, CPRT, LDOS, ANET, NUE, CVNA. **Below 50-day:** ROP, GEHC, HAS, ALLE, ACN.
**Queued list:** AMZN now clears the price gate (rank 140, 3M and 6M +14.1%,
+4.3% above 50-day) but is far below the shortlist cut; CIEN, SNDK, LITE fail.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| ETON | Biotech (specialty/rare disease pharma) | Q3 rev $57.9M, +158% (carried) | 4 Buy / 0 Hold / 0 Sell (carried) | FDA decisions: Libervant ages 6-11 NDA; Khindivi label expansion. Also Valtoco exclusivity ends 01-10 (Libervant 12+ becomes eligible; no FDA date set) | PDUFA 2027-03-29 (re-confirmed); 2027-05-28 | Assumed -25% gap: -$1,636 (1.9% of equity) at 7.5% cap; -$1,091 at 5% | Cap $1.8B; 3M +27.6%, 6M +72.4%, +2.9% above 50-day; -8.2% this week; $44M/day. -14.7% on 12-07 on 3.6x volume (insider sales cited, WebSearch). Not stabilised - wait for a base |
| HRMY | Biotech | Q3 WAKIX rev +12.3%; 9M +19.4% (carried) | Moderate Buy; Oppenheimer PT $80 (12-17) | Pitolisant GR FDA decision; Neurelis ($585M cash) close | PDUFA 2027-04-01 (re-confirmed); close Q1 2027, still pending | Assumed -30% gap: -$1,963 (2.3% of equity) at 7.5% cap; -$1,309 at 5% | Cap $2.3B; 3M +2.5%, 6M +6.1%, +6.3% above 50-day; -6.9% this week; $31M/day. Neurelis owns Valtoco, whose exclusivity ends 01-10 - a competitive negative |
| IRWD | Biotech (GI pharma) | Q3 rev $133.0M vs $122.1M, +9% (carried) | Jefferies Buy PT $7 (12-02), Oppenheimer Outperform PT $8 (12-15) | Price jump with volume: +13.7% on 2.8x volume on the Jefferies upgrade | Resolved 12-02 | No dated binary; 15% trail = -$1,309 at 10% cap | Cap $1.0B; 3M +65.6%, 6M +42.0%, +18.1% above 50-day; -5.0% this week; $19M/day - extended, prefer pullback. New COO/CFO effective 01-01. Catalyst a month old |
| SWBI | Industrials (FMP: Aerospace & Defense; firearms) | FQ2 sales $151.8M, +21.8%; H1 +26.1% | Lake Street Buy (latest entry found Jun 2026, PT ~$16.50) - thin, **reverify before entry** | Material news: FQ2 beat and raised outlook 12-03 (FQ3 sales guide +45%, FY ~+30%, incl. Savage Arms deal) | Resolved 12-03 | No dated binary; 15% trail = -$1,309 at 10% cap | **New.** Cap $0.87B; 3M +16.8%, 6M +10.3%, +3.8% above 50-day; -3.7% this week; $18M/day. 12-04 volume 4.2x but price only +0.4%; trades near the only PT found. Lowest conviction |

Max-loss gap sizes are planning assumptions, not forecasts; equity $87,258.
Position cap is 7.5% if held through a listed PDUFA date, else 10%.
Satellite entries still need the catalyst re-confirmed on the day.

**Sourcing:** Alpaca momentum scan of 322 small/mid-cap biotech and industrial
tickers (hand-built list, not a full-universe screen), then FMP profile for
market cap/sector, Alpaca news feed and WebSearch for catalyst, growth and
ratings (Gemini down).
**Dropped (1):** CDRE (3.4% below its 50-day; 11-04 catalyst stale; director
sold 1.417M sh).
**Rejected:** HROW (Q3 rev +38.6% but 2026 EBITDA guide cut from $80-100M to
>$40M; TRIESENCE Phase 3 readout ~end Q1/early Q2 2027), EVLV (Q3 rev +10%,
EPS miss, no specific catalyst), COLL (rev +3%, 6M rel. -27%), CODI (board
fight, not a qualifying catalyst), VNDA (FDA rejection letter 12-12, cap
$0.3B). No specific catalyst found in the feed: ADMA, AMPH, NVRI, MTW. Out of cap
range: ARQT, ATRO, ADPT, MIR, AMRX, ERAS.
**Binary watch only (NOT tradeable):** DYN (PDUFA 01-21-2027; pre-revenue -
fails growth gate), PVLA (PDUFA 02-28-2027 per WebSearch; growth not checked).
**2-strike sub-sector status:** biotech 0 strikes; industrials 0 strikes.


## History

### Week of 2026-12-25

Twenty-third weekly screen refresh (weekly-review workflow, run 2026-12-25,
market closed). **Full re-screen (fallback-sourced):** Gemini down (404
default `gemini-2.5-flash`; 429 quota on `gemini-3.5-flash-lite` override);
no Gemini output used. Constituent universe = **S&P 500 table (503
symbols)** parsed raw from the GitHub `datasets/s-and-p-500-companies` CSV
(AAPL/MSFT/NVDA/HON/BRK.B/PG spot-checked present). 500 ranked on Alpaca
bars through the 12-24 close: avg rank of 3M and 6M return vs SPY (SPY 3M
-4.0%, 6M +1.5%), 50/200-day MA. Skipped (short history): FDXF, HONA, VYLR.
FMP: cashflow 402 on all 17 names tried; rating worked for CSCO, DIS, HCA
only -> fundamentals via WebSearch summaries (source pages not opened -
network policy) or carried from prior verified lists (labelled).

**Corporate-action guard (HELD off, unverified):** MRNA (177% one-day move
08-19; 6M +271%), PTC 33%, OKTA 29%, PLTR 29%, IDXX 22%, APP 31%. FTNT -20%
10-29 verified as a real earnings reaction (see not added).

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| PANW | 4 | +37.7% (6M +63.1%) | FQ1'27 adj FCF $1.9B vs $1.7B (carried) | Wells PT $540, Citizens Buy PT $525 (12-18/21) | IT (cybersecurity). +28.5% above 50-day - prefer pullback entry |
| REGN | 5 | +37.2% (6M +64.3%) | Stable (carried) | Buy/OW majority (carried); BofA 2027 pick | Health Care. +11.1% above 50-day - extended |
| GEN | 11 | +55.8% (6M +32.7%) | FY27 YTD FCF $753M, +47% (WebSearch, FQ2 release 10-28) | Hold consensus; Evercore PT $39 (12-18) | **New.** IT (consumer security). FY27 guide raised; +11.4% above 50-day |
| CRL | 12 | +27.1% (6M +65.4%) | Improving (carried 12-04) | **Rating verified:** Wells init Overweight (12-09), BofA PT $400 (12-15) | Health Care. +6.0% above 50-day. Reverify flag cleared |
| DIS | 14 | +32.4% (6M +36.4%) | FY26 FCF $10.6B vs $10.1B (carried) | FMP B; Goldman PT $155, no Sell | Comm. Services. +11.9% above 50-day - extended |
| TYL | 18 | +29.7% (6M +37.5%) | Record Q3 FCF $277M +11.9% (carried) | KeyBanc init Overweight (12-16), Wells PT $500 | IT (gov software). Only +1.0% above 50-day - recheck on fresh bars; cut at -7% 12-16 |
| LH | 20 | +27.2% (6M +38.9%) | Q3 FCF $412M vs $281M (carried) | Argus Buy PT $430 (12-23) | Health Care. **Held (core)** |
| BR | 23 | +25.1% (6M +42.2%) | FQ1'27 FCF $76M vs $13M (WebSearch, 11-03 release) | BofA init Buy (12-07), Needham PT raise | **New.** Industrials (data processing). GAAP EPS fell on a non-cash crypto mark |
| ADP | 25 | +24.5% (6M +40.5%) | ~+10% FY26 (carried) | Hold; JPM upgrade to Neutral (12-09) | Industrials. FQ2 report 01-27 |
| ICE | 26 | +21.9% (6M +45.3%) | 9M adj FCF $3.7B vs $3.2B +16% (carried) | Autonomous PT $207; no Sell | Financials (exchanges). **Held (core)** |
| FOXA | 27 | +21.6% (6M +46.4%) | FQ1'27 FCF $503M vs -$234M (WebSearch; World Cup timing helps) | 11 Buy / 5 Hold / 1 Sell; Goldman init Buy PT $85 | **New.** Comm. Services. +8.3% this week, +10.1% above 50-day |
| CPAY | 30 | +22.3% (6M +40.1%) | Q3 FCF ~$500M; 9M OCF +4% (carried) | **Rating verified:** BMO init Outperform, Piper Overweight PT $549, Redburn Buy PT $586 (12-08/16) | Financials (payments). Reverify flag cleared, but check the reported BILL Holdings bid with TPG and the new CFO before entry |
| V | 31 | +25.8% (6M +31.5%) | FY26 FCF $22.1B vs $21.6B (carried) | Truist Buy (12-18, FMP) | Financials. **Held (core)** |
| WTW | 32 | +25.0% (6M +32.5%) | 9M FCF $1.1B vs $838M (WebSearch, Q3 release) | PTs raised Dec (Jefferies $436, TD Cowen $459); no Sell found | **New.** Financials (insurance broker). Q3 rev +8% |
| DLTR | 35 | +33.2% (6M +17.4%) | Q3 FCF $122M vs -$57M (WebSearch, 11-24 release) | **Rating verified:** mixed - JPM OW $177, Truist Buy $169, BMO Underperform $112 | Cons. Staples. -2.5% this week; reverify flag cleared |
| VLTO | 37 | +25.1% (6M +29.6%) | Q3 FCF $304M +18% YoY (carried) | BNP PT $145; no Sell | Industrials. **Held (core)** |
| BDX | 46 | +19.6% (6M +34.7%) | FY26 FCF $2.9B +42.5% (carried) | BTIG init Buy PT $250 (12-04) | Health Care (medtech). +2.0% above 50-day - recheck |
| CSCO | 49 | +28.9% (6M +15.6%) | FQ1'27 OCF $4.4B vs $3.2B, +36% (WebSearch; capex not found) | FMP B+; Evercore Outperform, Rosenblatt Buy (Nov) | **New.** IT (networking). +23.7% above 50-day - prefer pullback entry |
| PG | 58 | +24.7% (6M +16.9%) | Stable (carried) | UBS top pick 2027; no Sell | Cons. Staples. **Held (core)** |
| CTAS | 62 | +18.2% (6M +31.3%) | FQ1 FCF $465M vs $313M (carried) | Truist Buy PT $240 (12-21) | Industrials. **Held (core)**, bought 12-21; just outside top-60 - kept as held name |

**Sector mix (20 names):** Health Care 4 (REGN, CRL, LH, BDX = 20%), IT 4
(PANW, GEN, TYL, CSCO = 20%), Industrials 4 (BR, ADP, VLTO, CTAS = 20%),
Financials 4 (ICE, CPAY, V, WTW = 20%), Cons. Staples 2 (DLTR, PG = 10%),
Comm. Services 2 (DIS, FOXA = 10%) - 6 sectors. Semis 0/20 (AMD rank 420,
NVDA 482, MU 484); CSCO is the only AI-hardware-adjacent name. No sector
over the 40% cap.

**Dropped (0).** All 15 prior names still pass momentum and the 50-day gate.
**Fundamentals not added:** CBOE (3; 9M OCF $2.27B but no prior-year
comparison found - data unavailable), CME (19; FCF not found - data
unavailable), VRSN (38; Q3 OCF $268M vs $308M), HCA (42; 9M OCF $8.8B vs
$10.3B), FTNT (50; Q3 FCF +52% but split ratings incl. Wells Underweight,
BofA downgrade, +29.6% above 50-day), GEHC (55; Citi downgrade to Sell
12-09, only +0.7% above 50-day), SN (2; FCF negative YTD, carried), NDAQ
(15; FCF conflicting, carried), MSI (17; FCF declining, carried), MA (28;
OCF -6.2%, carried), AMGN (60; FCF -12%, carried).
**Failed FCF gate (carried):** BIIB (10), CDW (8), MCK (13), CAH (43).
**Not checked (list full / verification budget):** CHTR (9; +31.5% above
50-day), DPZ, CVNA, MRSH, AJG, ROIV, VRSK, CMCSA, ANET, LNG, COR, OMC, LMT,
P, EW, ABNB, CCI. **Below 50-day:** ACN, ROP, HAS, ALLE.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| ETON | Biotech (specialty/rare disease pharma) | Q3 rev $57.9M, +158%; FY26 guide raised to >=$175M | 4 Buy / 0 Hold / 0 Sell; PTs $80-82 | FDA decisions: Libervant ages 6-11 NDA; Khindivi label expansion | PDUFA 2027-03-29; 2027-05-28 | Assumed -25% gap: -$1,657 (1.9% of equity) at 7.5% cap; -$1,104 at 5% | Cap $2.0B; 3M +24.1%, 6M +92.5%, +14.3% above 50-day; $46M/day. +44% 08-14 verified (Q2 beat + raise). -6.4% this week; heavy insider sales |
| HRMY | Biotech | Q3 WAKIX rev $268.9M, +12.3%; 9M +19.4% | Moderate Buy (6 Buy / 3 Hold / 1 Sell); Oppenheimer PT $80 | Pitolisant GR FDA decision; Neurelis ($585M cash) deal close, HSR pending | PDUFA 2027-04-01; close Q1 2027 | Assumed -30% gap: -$1,988 (2.3% of equity) at 7.5% cap; -$1,325 at 5% | Cap $2.4B; 3M +4.1%, 6M +14.8%, +14.5% above 50-day; 2.3x volume 12-18. Q3 EPS missed ($0.81 vs $1.00) |
| IRWD | Biotech (GI pharma) | Q3 rev $133.0M vs $122.1M, +9% | Jefferies Buy PT $7 (12-02), Oppenheimer init Outperform (12-15) | Price jump with volume: +14% on 2.3x volume on the Jefferies upgrade; FY26 guide raised to $485-510M | Resolved 12-02 | No dated binary; 15% trail = -$1,325 at 10% cap | Cap $1.05B; 3M +57.5%, 6M +52.0%, +29.6% above 50-day - extended, only ~10% below the $7 PT; prefer pullback |
| CDRE | Industrials (defense/safety) | Q3 sales $202.9M, +30% (10% organic ex-Distribution) | Buy (5 Buy); avg PT $44.40 | Contract awards: ~$25M RCMP shields, third BMO order; FY26 guide low end raised | Resolved (cited with 11-04 results) | No dated binary; 15% trail = -$1,325 at 10% cap | Cap $1.4B; 3M +27.1%, 6M +14.4%, +4.1% above 50-day; $15M/day. Director Kanders sold 1.417M sh (reported 12-02). Lowest conviction - catalyst is 7 weeks old, needs fresh confirmation |

Max-loss gap sizes are planning assumptions, not forecasts; equity $88,352.
Position cap is 7.5% if held through a listed PDUFA date, else 10%.
Satellite entries still need the catalyst re-confirmed on the day.

**Sourcing:** Alpaca momentum scan of ~170 small-cap biotech/industrial
tickers (hand-built list, not a full-universe screen), then FMP profile for
market cap/sector, Alpaca news feed and WebSearch for catalyst, growth and
ratings (Gemini down).
**Rejected:** FEIM ($19M space contract award 12-16, FQ2 rev +35%, cap
$1.1B - FMP classes it Technology, so outside the biotech/industrials box;
also +39.5% above 50-day), XNCR (Q3 rev $116.5M vs $21.0M, cap $2.8B - no
near-term dated catalyst; next data 1H27/2H27), VSTS (rev flat; Teamsters
strike 12-17), ADMA (cap at the $3B limit; no dated catalyst), AMPH (rev
+8%; no dated catalyst), ANIP (6M rel. -8.5%; Barclays downgrade 12-07),
NVRI (Q3 growth not found), MNKD (no catalyst found). Out of cap range:
XERS, VRDN, AXGN, KNSA, VCEL, TARS, AMTM, TPC, LOAR (estimated).
**Binary watch only (NOT tradeable):** DYN (PDUFA 01-21-2027; pre-revenue -
fails growth gate; 3M +18.1%, 6M -14.2%, +4.8% above 50-day).
**2-strike sub-sector status:** biotech 0 strikes; industrials 0 strikes.

### Week of 2026-12-18

Twenty-second weekly screen refresh (weekly-review workflow, run 2026-12-18).
**Full re-screen (fallback-sourced):** Gemini down (404 default
`gemini-2.5-flash`; 429 quota on `gemini-3.5-flash-lite` override); no
Gemini output used. Constituent universe = **live S&P 500 table (503
symbols)** parsed raw from the GitHub `datasets/s-and-p-500-companies` CSV
(AAPL/MSFT/NVDA/HON/BRK.B/PG spot-checked present). 500 ranked on fresh
Alpaca bars (through 12-17 close; 12-18 bar 403 on recent window): avg rank
of 3M and 6M return vs SPY (SPY 3M -5.6%, 6M -3.7%), 50/200-day MA. Skipped
(short history): FDXF, HONA, VYLR. FMP: 0/9 new names (all 402 on rating)
-> fundamentals via WebSearch (documented fallback) or carried from prior
verified lists (labelled).

**Corporate-action guard (HELD off, unverified):** MRNA (177% one-day move
08-19; 6M +282% - implausible), PTC 33%, OKTA 30%, PLTR 29%, CHTR 25%, IBM
25%, IDXX 22%, HUM 21%, CDW 20% (CDW also failed FCF, carried).

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| REGN | 5 | +36.0% (6M +71.5%) | Stable (carried) | Buy/OW majority (carried) | Health Care. +11.7% above 50-day - extended |
| PANW | 6 | +33.8% (6M +65.6%) | FQ1'27 adj FCF $1.9B vs $1.7B (carried) | BTIG Buy PT $517 (carried) | IT (cybersecurity). +22.6% above 50-day - prefer pullback entry |
| CRL | 7 | +28.3% (6M +88.1%) | Improving (carried 12-04) | Buy (carried) | **Re-added.** Health Care. Back above 50-day (+1.9%) |
| LH | 13 | +24.7% (6M +53.0%) | Q3 FCF $412M vs $281M (carried) | Barclays PT $400 (12-16); no Sell | Health Care. **Held (core)** |
| DLTR | 20 | +37.3% (6M +35.8%) | Q2 FCF $675M vs ~$170M PY (carried) | Unverified - reverify before entry | Cons. Staples |
| TYL | 21 | +24.1% (6M +47.1%) | Record Q3 FCF $277M +11.9% (carried) | Buy; BTIG PT $470 (carried) | IT (gov software). Only +0.4% above 50-day - recheck on fresh bars; cut at -7% 12-16 |
| VLTO | 22 | +27.4% (6M +40.7%) | Q3 FCF $304M +18% YoY (carried) | BNP PT $145 (12-17); no Sell | Industrials. **Held (core)** |
| BDX | 29 | +20.2% (6M +47.7%) | FY26 FCF $2.9B +42.5% (carried) | n/a, no Sell (carried) | Health Care (medtech). Only +0.6% above 50-day - recheck |
| CPAY | 30 | +21.9% (6M +37.6%) | Q3 FCF ~$500M; 9M OCF +4% (stable) (WebSearch, Q3 release 11-05) | n/a, no Sell found; reverify before entry | **New.** Financials (payments). Q3 rev +18%, org +11%; FY guide raised |
| ADP | 34 | +18.6% (6M +44.0%) | ~+10% FY26 (carried) | Hold (carried) | Industrials |
| DIS | 35 | +28.7% (6M +25.3%) | FY26 FCF $10.6B vs $10.1B (carried) | FMP B; no Sell (carried) | Comm. Services |
| V | 39 | +20.6% (6M +33.2%) | FY26 FCF $22.1B vs $21.6B (carried) | FMP B (carried) | Financials. **Held (core)** |
| CTAS | 42 | +19.6% (6M +35.6%) | FQ1 FCF $465M vs $313M (carried 11-13) | Buy (carried) | **Re-added.** Industrials. FQ2 report due ~12-18/19 - check before entry |
| ICE | 55 | +17.5% (6M +33.6%) | 9M adj FCF $3.7B vs $3.2B +16% (carried) | Deutsche PT $203; no Sell | Financials (exchanges). **Held (core)**, bought 12-18 |
| PG | 64 | +23.0% (6M +18.0%) | Stable (carried) | BofA PT $205 (12-18); no Sell | Cons. Staples. **Held (core)**; just outside top-60 - kept as held name, drop if rank slips further |

**Sector mix (15 names):** Health Care 4 (REGN, CRL, LH, BDX = 26.7%),
Financials 3 (CPAY, V, ICE = 20.0%), Industrials 3 (VLTO, ADP, CTAS =
20.0%), IT 2 (PANW, TYL = 13.3%), Cons. Staples 2 (DLTR, PG = 13.3%), Comm.
Services 1 (DIS = 6.7%) - 6 sectors. Semis/AI-hardware 0/15 (none in top
60; ANET rank 63). No sector over the 40% cap.

**Dropped (8):** HAS (stopped out 12-18 @ $108.54 on Seaport downgrade,
now below 50-day $113.40), ACN (-10.6% below 50-day), MTD (-1.1% below
50-day; cut 12-16), ALLE (-0.2% below; cut 12-15), ROP (-1.3% below), GEHC
(-1.5% below), LLY (-1.7% below), GILD (rank >90).
**Fundamentals not added:** WAT (31; Q3 FCF $68M vs $160M PY, 9M OCF -39% -
deteriorating), EW (38; rev +10.5%, FCF not found - data unavailable), CBOE
(8; rev +18%, FCF not verified - data unavailable), SN (2; FCF negative
YTD, carried), AMGN (15; FCF -12%, carried), MSI (17; FCF declining,
carried), NDAQ (28; FCF conflicting, carried), MA (41; OCF -6.2%, carried).
**Failed FCF gate (carried):** BIIB (4), A (19), MCK (25), CDW (11), CAH
(52). **Not checked (list full / verification budget):** P (9), BR, MRSH,
STE, AJG, VTRS, DPZ, HCA, COR, CLX, TMO, DG, DGX, CVNA, WTW, VRSK, DHR.
**Below 50-day:** ULTA, MCK, BAX, EL. **Guard:** see above.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | No tradeable satellite names this week |

**Sourcing:** WebSearch (Gemini down) - Jan 2027 PDUFA trackers
(biopharmawatch, biocentury, assyro, rttnews), RTTNews Dec 2026 small-cap
movers, small-cap industrial contract-award search (no Dec 2026 awards
surfaced); momentum on fresh Alpaca bars (12-17).
**Rejected:** VNDA (Quimliz PDUFA 12-12 already resolved - pending-catalyst
guard, +31% 12-10; 6M rel. -8.9%), SIGA (3M -10.3%, 6M -35.2% rel., -10.4%
below 50-day; $2.4M/day illiquid), COGT (-32% 12-08, -12.4% below 50-day;
12-30 PDUFA status unverified), APUS (6M rel. -68%, 7 moves >15% in 30
days - erratic).
**Binary watch only (NOT tradeable):** DYN (BLA PDUFA 01-21-2027; +11.0%
above 50-day, 3M rel. +17.1%; pre-revenue - fails growth gate), CBIO
(Crescent; +45% 11-30 on a rival PD-1/VEGF readout, +49.8% above 50-day;
pre-revenue, no own catalyst). PRAX (PDUFA 01-29) cap >$3B; Pharming
(PHAR, 01-30) illiquid ADR.
**2-strike sub-sector status:** biotech 0 strikes; industrials 0 strikes.

### Week of 2026-12-11

Twenty-first weekly screen refresh (weekly-review workflow, run 2026-12-11).
**Full re-screen (fallback-sourced):** Gemini down (404 default
`gemini-2.5-flash`; 429 quota on `gemini-3.5-flash-lite` via
`GEMINI_RESEARCH_MODEL` override); no Gemini output used. Constituent
universe = **live S&P 500 table (503 symbols)** parsed raw from the GitHub
`datasets/s-and-p-500-companies` CSV (AAPL/MSFT/NVDA/HON/BRK.B/PG
spot-checked present). 500 ranked on fresh Alpaca bars (through 12-10 close;
12-11 bar 403 on recent window): avg rank of 3M and 6M return vs SPY (SPY 3M
-8.0%, 6M -4.6%), 50/200-day MA. Skipped (short history): FDXF, HONA, VYLR.
FMP: 7/8 new names 402 on rating (ABBV only, C+) -> fundamentals via
WebSearch (documented fallback) or carried from the 12-04/11-27 verified
lists (labelled).

**Corporate-action guard (HELD off, unverified):** MRNA (177% one-day move
08-19; 6M +386% - implausible), PTC 33%, OKTA 29%, PLTR 29%, IDXX 22%, CRWD
20% (OKTA/CRWD also below 50-day).

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| REGN | 4 | +40.5% (6M +74.0%) | Stable (carried) | Buy/OW majority (carried) | Health Care. +16.7% above 50-day - extended |
| PANW | 6 | +40.8% (6M +61.7%) | FQ1'27 adj FCF $1.9B vs $1.7B (carried 12-04) | BTIG Buy PT $517 (carried) | IT (cybersecurity). +16.7% above 50-day - prefer pullback entry |
| MTD | 7 | +36.7% (6M +50.6%) | Stable (carried) | Deutsche init Buy $1,950 (12-11, Benzinga) | Health Care. **Held (core)**; at 50-day (-0.0%) |
| ACN | 8 | +38.5% (6M +47.9%) | Stable: FY26 FCF $11.6B +7% (carried) | n/a, no Sell found; reverify before entry | IT |
| HAS | 9 | +36.1% (6M +44.7%) | 9M OCF $907M +85% (carried) | Mixed; no Sell (carried) | Cons. Disc. **Held (core)** |
| TYL | 10 | +32.3% (6M +46.3%) | Record Q3 FCF $277M +11.9% (carried) | Buy; BTIG PT $470 (12-10) | IT (gov software). **Held (core)** |
| ROP | 11 | +29.6% (6M +46.7%) | Improving (carried) | Hold consensus (carried) | IT (software) |
| LH | 12 | +29.3% (6M +47.2%) | Q3 FCF $412M vs $281M (carried) | n/a, no Sell (carried) | Health Care |
| VLTO | 13 | +30.7% (6M +44.4%) | Q3 FCF $304M +18% YoY (carried) | n/a, no Sell (carried) | Industrials |
| ADP | 22 | +25.9% (6M +44.8%) | ~+10% FY26 (carried) | Hold (carried) | Industrials |
| DIS | 24 | +32.2% (6M +36.6%) | FY26 FCF $10.6B vs $10.1B (carried) | FMP B; no Sell (carried) | Comm. Services |
| ALLE | 25 | +27.2% (6M +41.4%) | Improving (carried) | Evercore PT $190->$220 (12-11); no Sell | Industrials. **Held (core)** |
| GILD | 27 | +25.8% (6M +39.2%) | Q3 FCF $4.80B vs $3.96B (carried) | No Sell found (reverify) | Health Care. Anito-cel PDUFA 12-23 |
| DLTR | 29 | +30.3% (6M +30.5%) | Q2 FCF $675M vs ~$170M PY (carried) | Unverified - reverify before entry | Cons. Staples |
| BDX | 31 | +23.4% (6M +44.0%) | FY26 FCF $2.9B +42.5% (carried) | n/a, no Sell (carried) | Health Care (medtech) |
| V | 33 | +24.2% (6M +39.6%) | FY26 FCF $22.1B vs $21.6B (carried) | FMP B (carried) | Financials. **Held (core)** |
| GEHC | 37 | +29.7% (6M +25.3%) | Q3 FCF $793M (+$310M YoY) (carried) | n/a, no Sell found | Health Care (medtech) |
| ICE | 41 | +23.0% (6M +35.0%) | 9M adj FCF $3.7B vs $3.2B (+16%); OCF $4.5B vs $3.4B (WebSearch, Q3 release 10-29) | n/a, no Sell found; reverify before entry | **New.** Financials (exchanges). Q3 rev +15% YoY |
| LLY | 43 | +30.7% (6M +22.6%) | Positive/improving (carried) | Strong Buy (carried) | Health Care |
| PG | 54 | +27.5% (6M +21.8%) | Stable (carried) | n/a, no Sell (carried) | Cons. Staples. **Held (core)**, bought 12-11 |

**Sector mix (20 names):** Health Care 7 (REGN, MTD, LH, GILD, BDX, GEHC,
LLY = 35.0%), IT 4 (PANW, ACN, TYL, ROP = 20.0%), Industrials 3 (VLTO, ADP,
ALLE = 15.0%), Financials 2 (V, ICE = 10.0%), Cons. Staples 2 (DLTR, PG =
10.0%), Cons. Disc. 1 (HAS = 5.0%), Comm. Services 1 (DIS = 5.0%) - 7
sectors. Semis/AI-hardware 0/20 (NVDA rank 491, -32.8% below 50-day; MU 468,
AMD 434, AVGO 398). No sector over the 40% cap.

**Dropped (4):** CRL (rank 15 but -1.2% below 50-day; stopped out 12-10),
SWK (rank 68, below 50-day), MAS (rank 65), BBY (rank 74) - out of the
top-60 shortlist or failing the 50-day gate.
**Fundamentals not added:** SN (rank 2; Q3 rev +21% but 9M OCF $107M vs
~$200M capex guide -> FCF negative YTD), AMGN (18; Q3 FCF $3.7B vs $4.2B,
-12%; Hold consensus), NDAQ (26; FCF figures conflicting across sources -
data unavailable, not confirmed), MSI (34; FCF declining, carried), CBOE
(23; FCF unverified, carried), MA (28; OCF -6.2% carried). **Failed FCF gate
(carried):** BIIB (5), A (20), MCK (14), CDW (51), CAH (57). **Not checked
(list full / verification budget):** FDS, EW, ULTA, BR, MRSH, ABBV (FMP C+),
AWK, AJG, DGX, CLX, STE, CME. **Below 50-day:** RVTY (17), P (40), TMO (49).
**Flag:** CHTR (rank 36) +38.2% above 50-day after an 11% move 12-08 -
verify cause before any add. **Guard:** MRNA, PTC, OKTA, PLTR, IDXX, CRWD.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | No tradeable satellite names this week |

**Sourcing:** WebSearch (Gemini down) - Dec 2026/Jan 2027 PDUFA trackers
(rttnews, merlintrader, biopharmawatch, 2minutemedicine) + small-cap
industrial contract-award search (no Dec 2026 awards surfaced); momentum on
fresh Alpaca bars (12-10).
**Rejected (momentum gate):** MLYS (PDUFA 12-22; 3M -52.5%, -25.1% below
50-day), ANAB (3M -6.0%, 6M -6.6% abs), OSS (6M -70.5%), ELMT (6M -10.0%,
-13.1% below 50-day), PHAR (below 50-day; $0.4M/day - illiquid ADR), VVX (6M
-9.7%).
**Pending-catalyst guard:** COGT -32% single-day move 12-08 ahead of its
12-30 PDUFA - catalyst status unverified; 3M -23.8%, -18.4% below 50-day.
Not added.
**Binary watch only (NOT tradeable):** DYN (BLA PDUFA 01-21-2027; above
50-day, 3M rel. ~+11pp, but pre-revenue - fails growth gate), PRAX (PDUFA
12-27 / 01-29; pre-revenue; cap well >$3B at $368). INSM (Arikayce sNDA
01-28) is large-cap - out of satellite box.
**2-strike sub-sector status:** biotech 0 strikes; industrials 0 strikes.

### Week of 2026-12-04

Twentieth weekly screen refresh (weekly-review workflow, run 2026-12-04).
**Full re-screen (fallback-sourced):** Gemini still down (404 - default
`gemini-2.5-flash` retired, API says use `gemini-3.5-flash-lite`); no Gemini
output used. Constituent universe = **live S&P 500 table (503 symbols)**
parsed raw from the GitHub `datasets/s-and-p-500-companies` CSV
(AAPL/MSFT/NVDA/HON/OKTA/BRK.B spot-checked present). 500 ranked on fresh
Alpaca bars (through 12-03 close; 12-04 bar 403 on recent window): avg rank
of 3M and 6M return vs SPY (SPY 3M -4.4%, 6M -2.4%), 50/200-day MA. Skipped
(short history): FDXF, HONA, VYLR. FMP: 0/8 new names (all 402 on rating +
cashflow) -> fundamentals via WebSearch (documented fallback) or carried
from the 11-27/11-20 verified lists (labelled).

**Corporate-action guard (HELD off, unverified):** MRNA (177% one-day move
08-19; 6M +379% - implausible), PTC 33%, OKTA 29%, IDXX 22%, CRWD 20.5%
(08-27; same-day OKTA gap suggests a real sector/earnings move - verify
before any add).

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| PANW | 2 | +43.6% (6M +67.8%) | FQ1'27 adj FCF $1.9B vs $1.7B; OCF $1.9B vs $1.8B (WebSearch, press release 11-18) | BTIG Buy, PT $442->$517 (12-04, Benzinga) | **New.** IT (cybersecurity). +25.1% above 50-day; +14.2% on 12-03 (sector move on CRWD print) - extended, prefer pullback entry |
| CRL | 6 | +27.0% (6M +95.9%) | Improving (carried) | Buy (carried) | Health Care. **Held (core)** |
| ALLE | 8 | +28.3% (6M +50.2%) | Improving (carried) | n/a, no Sell (carried) | Industrials. **Held (core)** |
| ACN | 9 | +33.7% (6M +42.0%) | Stable: FY26 FCF $11.6B +7% (carried 11-27) | n/a, no Sell found; reverify before entry | IT |
| MTD | 11 | +29.6% (6M +46.2%) | Stable (carried) | Mixed/Hold (carried) | Health Care. **Held (core)**; +3.0% above 50-day |
| REGN | 13 | +23.1% (6M +61.6%) | Stable (carried) | Buy/OW majority (carried) | Health Care. +16.4% above 50-day |
| VLTO | 14 | +26.7% (6M +43.7%) | Q3 FCF $304M +18% YoY (carried) | n/a, no Sell (carried) | Industrials |
| BBY | 15 | +23.8% (6M +49.5%) | Improving (carried) | Hold (carried) | Cons. Disc. |
| ROP | 17 | +19.3% (6M +48.7%) | Improving (carried) | Hold consensus (carried) | IT (software) |
| BDX | 18 | +19.1% (6M +46.2%) | FY26 FCF $2.9B +42.5% (carried) | n/a, no Sell (carried) | Health Care (medtech) |
| HAS | 19 | +24.7% (6M +34.8%) | 9M OCF $907M +85% (carried) | Mixed; BNP PT $147 (12-02); no Sell | Cons. Disc. **Held (core)** |
| DIS | 23 | +25.7% (6M +33.2%) | FY26 FCF $10.6B vs $10.1B (FMP, carried) | FMP B; no Sell (carried) | Comm. Services |
| LH | 25 | +18.0% (6M +46.7%) | Q3 FCF $412M vs $281M (carried) | n/a, no Sell (carried) | Health Care |
| GEHC | 29 | +23.0% (6M +32.0%) | Q3 FCF $793M (+$310M YoY) (carried 11-27) | n/a, no Sell found | Health Care (medtech) |
| SWK | 32 | +17.7% (6M +40.3%) | FY26 guide $1.0-1.2B, tariff-refund aided (carried) | n/a, no Sell (carried) | Industrials. FCF quality = watch |
| MAS | 33 | +26.2% (6M +26.8%) | 9M OCF $788M +30.5% (carried) | n/a, no Sell (carried) | Industrials |
| V | 36 | +18.0% (6M +36.8%) | FY26 FCF $22.1B vs $21.6B (FMP, carried) | FMP B (carried) | Financials. **Held (core)** |
| DLTR | 37 | +17.6% (6M +38.2%) | Q2 FCF $675M vs ~$170M PY (carried) | Unverified - reverify before entry | Cons. Staples. +13.7% above 50-day (Q3 print week) - check results before entry |
| GILD | 38 | +18.0% (6M +35.4%) | Q3 FCF $4.80B vs $3.96B (carried 11-27) | No Sell found (reverify) | Health Care (biopharma). Anito-cel PDUFA 12-23 |
| LLY | 39 | +24.3% (6M +26.0%) | Positive/improving (carried) | Strong Buy (carried) | Health Care |
| PG | 40 | +23.6% (6M +26.8%) | Stable (carried) | n/a, no Sell (carried) | Cons. Staples. Defensive |
| ADP | 43 | +15.6% (6M +38.6%) | ~+10% FY26 (carried) | Hold (carried) | Industrials |
| TYL | 47 | +14.6% (6M +38.0%) | Record Q3 FCF $277M +11.9% (carried) | Buy (carried) | IT (gov software). **Held (core)** |

**Sector mix (23 names):** Health Care 8 (CRL, MTD, REGN, BDX, LH, GEHC,
GILD, LLY = 34.8%), Industrials 5 (ALLE, VLTO, SWK, MAS, ADP = 21.7%), IT 4
(PANW, ACN, ROP, TYL = 17.4%), Cons. Disc. 2 (BBY, HAS), Cons. Staples 2
(DLTR, PG), Financials 1 (V), Comm. Services 1 (DIS) - 7 sectors. Semis/
AI-hardware 0/23 (NVDA rank 484, MU 462, AVGO 385, AMD 259 - NVDA/MU/AMD
below 50-day). No sector over the 40% cap.

**Dropped (3):** RSG (rank 83), CTAS (82), BRK.B (69) - fell out of the
top-60 shortlist. List trimmed 25 -> 23 rather than backfilled with
unverified names.
**Fundamentals not added:** MSI (rank 16; Q3 FCF $589M vs $733M, 9M $1.39B
vs $1.43B - declining, though FY OCF guide raised to $3.05B), EL (21;
FQ1'27 FCF -$235M - negative, improving from -$436M), CBOE (24; record EPS,
rev +18%, but cash-flow line not found - FCF unverified), MA (27; 9M OCF
-6.2% carried). **Failed FCF gate (carried):** BIIB (rank 4; +18.7% 12-03;
RBC downgrade to Sector Perform 12-04), A (20), MCK (26), CDW (30), CAH,
TSCO. **Not checked (list full / verification budget):** ULTA, TMO (+1.4%
above 50-day), WAT, CLX, VTRS, MRSH, IR, DGX. **Below 50-day:** P (rank 10),
HCA (46). **Guard:** MRNA, OKTA, CRWD, PTC, IDXX (see above).

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | No tradeable satellite names this week |

**Sourcing:** WebSearch (Gemini down) - Dec/Jan PDUFA calendars
(biopharmawatch, assyro, finviz roundup) + small-cap industrial
contract-award search; momentum on fresh Alpaca bars (12-03).
**Rejected (momentum gate):** ANAB (PDUFA 12-12 per last week; 3M -8.8%
abs / ~-4.4% rel, 6M +1.4%), VNDA (3M -20.8%, 6M -32.3%), MLYS (PDUFA
12-22; -21.5% below 50-day, 3M -47%), DYN (BLA 01-21; 3M -24.8%,
pre-revenue), FSTR (no catalyst; 6M -5.9%, $1.9M/day), VVX (6M -3.0%; cap
likely >$2.5B, no dated catalyst), OSS (6M -70.7%).
**Binary watch only (NOT tradeable):** COGT (EKITNA approved 11-24; next
PDUFA 12-30; launch-stage revenue fails growth gate; cap likely >$3B), PRAX
(PDUFA 12-27 / 01-29; pre-revenue; cap well >$3B at $387).
**2-strike sub-sector status:** biotech 0 strikes; industrials 0 strikes.

### Week of 2026-11-27

Nineteenth weekly screen refresh (weekly-review workflow, run 2026-11-27,
post-Thanksgiving half day). **Full re-screen (fallback-sourced):** Gemini
still down (404 default `gemini-2.5-flash`; 429 quota on `gemini-3.8-flash`);
no Gemini output used. Constituent universe = **live S&P 500 table (503
symbols)** parsed raw from the GitHub `datasets/s-and-p-500-companies` CSV
(last commit 2026-11-27; HON/HONA/FDXF/OKTA/TWLO/VYLR present - spot-checked
vs last week's universe). 500 ranked on fresh Alpaca bars (through 11-25
close; 11-27 bar not served - 403 on recent window): avg rank of 3M and 6M
return vs SPY (SPY 3M -7.1%, 6M -5.0%), 50/200-day MA. Skipped (short
history): FDXF, HONA, VYLR. FMP rating worked 2/15 new names (ABBV, HCA,
both C+; cashflow 402); rest 402 -> fundamentals via WebSearch (documented
fallback) or carried from the 11-20/11-13 verified lists (labelled).

**Corporate-action guard (HELD off, unverified):** MRNA (177% one-day move;
6M +369% - implausible), PTC 33%, OKTA 30%, IDXX 22%, CDW 20% (CDW fails FCF
anyway).

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| REGN | 2 | +28.6% (6M +63.0%) | Stable (carried 11-20) | Buy/OW majority (carried) | Health Care. +16.7% above 50-day |
| VLTO | 3 | +29.2% (6M +49.0%) | Q3 FCF $304M +18% YoY (carried 11-20) | n/a, no Sell (carried) | Industrials |
| ALLE | 4 | +27.4% (6M +51.3%) | Improving (carried) | n/a, no Sell (carried) | Industrials. **Held (core)** |
| BDX | 7 | +24.7% (6M +54.1%) | FY26 FCF $2.9B +42.5% (carried) | n/a, no Sell (carried) | Health Care (medtech) |
| MTD | 11 | +25.3% (6M +48.1%) | Stable (carried) | Mixed/Hold (carried) | Health Care. **Held (core)**; only +2.6% above 50-day |
| BBY | 12 | +29.8% (6M +42.3%) | Improving (carried) | Hold (carried) | Cons. Disc. FQ3 report timing unverified - check before entry (gap risk) |
| ACN | 13 | +35.4% (6M +39.8%) | Stable: FY26 FCF $11.6B +7%; FY27 guide $11.0-11.8B (~-2% mid) (WebSearch, 8-K) | n/a, no Sell found; reverify before entry | **Re-added.** IT. Back +7.3% above 50-day (cut 11-19 at -9.8%) |
| ROP | 15 | +21.3% (6M +56.1%) | Improving (carried) | Hold consensus (carried) | IT (software) |
| DLTR | 16 | +26.9% (6M +39.7%) | Q2 FCF $675M vs ~$170M PY (carried) | Unverified - reverify before entry | Cons. Staples. Q3 results early Dec (gap risk) |
| CRL | 18 | +19.1% (6M +88.1%) | Improving (carried) | Buy (carried) | Health Care. **Held (core)** |
| GILD | 20 | +25.8% (6M +34.8%) | Q3 FCF $4.80B vs $3.96B; FCF margin 57.8% vs 51% (WebSearch, press release) | No Sell found (pre-Q3 RBC/Cantor PTs; reverify) | **New.** Health Care (biopharma) |
| TYL | 23 | +20.7% (6M +42.4%) | Record Q3 FCF $277M +11.9% (carried) | Buy (carried) | IT (gov software). **Held (core)** |
| GEHC | 25 | +22.0% (6M +37.6%) | Q3 FCF $793M (+$310M YoY, incl. $55M tariff refund); FY guide raised (WebSearch, 8-K) | n/a, no Sell found | **New.** Health Care (medtech) |
| ADP | 26 | +18.3% (6M +49.1%) | ~+10% FY26 (carried) | Hold (carried) | Industrials |
| HAS | 27 | +24.5% (6M +33.0%) | 9M OCF $907M +85% (carried 11-20) | Mixed; no Sell (carried) | Cons. Disc. **Held (core)**; weakest held name (-3.5%) |
| LLY | 34 | +25.4% (6M +28.6%) | Positive/improving (carried) | Strong Buy (carried) | Health Care |
| MAS | 36 | +26.5% (6M +28.0%) | 9M OCF $788M +30.5% (carried 11-20) | n/a, no Sell (carried) | Industrials |
| RSG | 38 | +23.0% (6M +29.8%) | 9M adj FCF $2.276B vs $2.191B; FY26 guide raised to $2.565-2.585B (WebSearch, 8-K) | n/a, no Sell found | **New.** Industrials (waste). Defensive |
| LH | 42 | +16.7% (6M +45.4%) | Q3 FCF $412M vs $281M (carried 11-20) | n/a, no Sell (carried) | Health Care |
| V | 43 | +18.8% (6M +35.6%) | FY26 FCF $22.1B vs $21.6B (FMP, carried) | FMP B (carried) | Financials. **Held (core)** |
| CTAS | 44 | +18.6% (6M +36.6%) | Improving (carried) | Buy (carried) | Industrials. Quebec workplace-fatality headline 11-27 (reputational) |
| PG | 45 | +28.1% (6M +23.7%) | Stable (carried 11-20) | n/a, no Sell (carried) | Cons. Staples. Defensive |
| SWK | 46 | +17.1% (6M +42.8%) | FY26 guide $1.0-1.2B, tariff-refund aided (carried 11-20) | n/a, no Sell (carried) | Industrials. FCF quality = watch |
| DIS | 49 | +24.6% (6M +26.1%) | FY26 FCF $10.6B vs $10.1B (FMP, carried) | FMP B; Phillip downgrade to Accumulate 11-23 (not Sell) | Comm. Services |
| BRK.B | 54 | +22.1% (6M +26.4%) | Stable (carried 11-20) | Hold (carried) | Financials |

**Sector mix (25 names):** Health Care 8 (REGN, BDX, MTD, CRL, GILD, GEHC,
LLY, LH = 32.0%), Industrials 7 (VLTO, ALLE, ADP, MAS, RSG, CTAS, SWK =
28.0%), IT 3 (ACN, ROP, TYL = 12.0%), Cons. Disc. 2 (BBY, HAS), Cons. Staples
2 (DLTR, PG), Financials 2 (V, BRK.B), Comm. Services 1 (DIS) - 7 sectors.
Semis/AI-hardware 0/25 (NVDA rank 472, MU 478, AVGO 452, AMD 438 - all below
50-day).

**Dropped:** AAPL (rank 77, out of top-60 shortlist), TMO (rank 52, only
+0.5% above 50-day - weakest Health Care name, trimmed to hold list at 25 /
HC at 32%; re-add if it firms).
**Failed FCF gate (carried):** MCK (rank 6), CAH (8), CDW (9), BIIB (17), TSCO
(28), A (32). **Fundamentals not added:** MA (rank 37; 9M OCF -6.2% YoY,
buybacks+div > FCF - deteriorating), AJG (rank 19; rev +18%, organic 5%, but
cash-flow line in 8-K snippet unidentified - FCF unverified). **Not checked
(list full):** MRSH, ABBV (FMP C+, FCF flat carried), AIZ, HCA (FMP C+), EG,
ULTA, EW, CPAY, TRV, VTRS. **Below 50-day:** RVTY, MRNA (also guard).

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | No tradeable satellite names this week |

**Sourcing:** WebSearch + Benzinga (Gemini down) - December PDUFA calendar
(prnewswire/TradingView, catalystalert, biopharmawatch) + small-cap
industrial contract-award search; momentum on fresh Alpaca bars (11-25).
**Dropped:** FSTR (industrials) - no follow-through on the 11-04 price-jump
catalyst ($40.94 11-18 -> $37.78 11-25; 3M flat, 6M -6.5%), illiquid
($1.8M/day), no pending catalyst.
**Rejected (momentum gate):** ANAB (Quimilza/imsidolimab PDUFA 12-12; 3M
-10.8%, 6M -10.3%, below 200-day), CORT (relacorilant PDUFA 12-17; -20% gap
10-23, -31.5% below 50-day; likely >$3B cap), MLYS (PDUFA 12-22, pre-revenue,
-24% below 50-day), VNDA (-8.5% below 50-day, 6M -41%), ALTG (industrials,
+33% 11-24 with no news - no catalyst; sub-$300M cap likely).
**Binary watch only (NOT tradeable):** COGT - FDA approved EKITNA
(bezuclastinib) for 2L GIST 11-24 (Benzinga/GlobeNewswire; stock +17% 11-24,
+9% 11-25 = resolved catalyst); next PDUFA 12-30 (NonAdvSM). Pre-revenue
(launch just began) -> fails growth gate; cap likely >$3B at ~$36 (unverified).
PRAX (PDUFA 12-27) pre-revenue, likely >$3B.
**2-strike sub-sector status:** biotech 0 strikes (cooldown ended 11-20);
industrials 0 strikes.

### Week of 2026-11-20

Eighteenth weekly screen refresh (weekly-review workflow, run 2026-11-20).
**Full re-screen (fallback-sourced):** Gemini still down (404 default
`gemini-2.5-flash`; 429 quota on `gemini-3.8-flash`); no Gemini output used.
Constituent universe = **live S&P 500 table (503 symbols)** parsed raw from
the GitHub `datasets/s-and-p-500-companies` CSV (Wikipedia mirror; includes
OKTA 11-04, TWLO 10-06, VYLR 10-01 adds; Wikipedia itself still blocked).
Spot-checked vs WATCHLIST history + recent adds. 500 ranked on fresh Alpaca
bars (through 11-19 close; 11-20 bar not served): avg rank of 3M and 6M
return vs SPY (SPY 3M -6.5%, 6M -3.6%), 50/200-day MA. Skipped (short
history): FDXF, HONA (spinoff stubs), VYLR. FMP annual cashflow/rating
worked on 4/60 shortlist names (V, DIS, AAPL, ABBV); rest 402 ->
fundamentals via WebSearch (documented fallback) or carried from the 11-13
verified list (labelled).

**Corporate-action guard (HELD off, unverified):** MRNA (177% one-day move;
6M +322% - implausible), OKTA (+30% 05-29, +29% 08-27 - likely real
earnings gaps, unverified), PTC 33%, IDXX 22%, TECH 20%. CRWD 20% also below
50-day (fails anyway).

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| MTD | 5 | +28.8% (6M +60.0%) | Stable (carried 11-13) | Mixed/Hold (carried) | Health Care. **Held (core).** Above 50/200-day |
| BBY | 7 | +22.1% (6M +66.0%) | Improving (carried 11-13) | Hold (carried) | Cons. Disc. FQ3 results late Nov (date unverified; earnings gap risk) |
| ALLE | 11 | +21.1% (6M +45.9%) | Improving (carried 11-13) | n/a, no Sell (carried) | Industrials. **Held (core)** |
| CRL | 12 | +17.6% (6M +110.0%) | Improving (carried) | Buy (carried) | Health Care. **Held (core)**; -5.5% vs entry, near -7% cut |
| VLTO | 13 | +24.0% (6M +38.7%) | Q3 FCF $304M +18% YoY; FY26 >$1B, conversion target raised (WebSearch, 8-K) | n/a, no Sell found | **New.** Industrials. 3rd straight beat + raise |
| ROP | 14 | +18.9% (6M +46.5%) | Improving (carried 11-13) | Hold consensus (carried) | IT (software) |
| HAS | 15 | +29.1% (6M +31.0%) | 9M OCF $907M +85%; Q3 FCF $250M (WebSearch; ~$55M tariff refunds one-off) | Mixed; no Sell found | **New.** Cons. Disc. Buyback raised to $400M |
| BDX | 17 | +17.3% (6M +49.0%) | FY26 FCF $2.9B +42.5% (carried 11-13) | n/a, no Sell (carried) | Health Care (medtech) |
| TMO | 18 | +16.0% (6M +56.9%) | Improving (carried) | Buy (carried) | Health Care. Only +1.7% above 50-day |
| TYL | 19 | +21.7% (6M +34.5%) | Record Q3 FCF $277M +11.9% (carried 11-13) | Buy (carried) | IT (gov software). **Held (core)** |
| REGN | 20 | +17.2% (6M +47.3%) | Stable (Q3 rev +36%, FCF margin 29% vs 37.8% -> ~flat $) (WebSearch) | Buy (BofA, Canaccord), OW (Cantor), Neutral (Baird) | **New.** Health Care. Q3 big beat |
| LH | 22 | +16.2% (6M +47.8%) | Q3 FCF $412M vs $281M; FY26 guide $1.24-1.36B held (WebSearch) | n/a, no Sell found | **New.** Health Care. FY guide raised 10-28 |
| SWK | 30 | +14.1% (6M +46.1%) | Q3 FCF $585M; FY26 guide raised to $1.0-1.2B (WebSearch, 8-K) - largely tariff refunds | n/a, no Sell found | **New.** Industrials. Underlying FCF quality = watch |
| MAS | 33 | +19.5% (6M +26.9%) | 9M OCF $788M +30.5% (WebSearch) | n/a, no Sell found | **New.** Industrials. EPS guide raised 10-28 |
| DLTR | 34 | +13.2% (6M +50.1%) | Q2 FCF $675M vs ~$170M PY (tariff-aided) (WebSearch) | Unverified - no Sell found; reverify before entry | **New.** Cons. Staples. Q3 results early Dec (gap risk) |
| ADP | 36 | +13.8% (6M +40.5%) | ~+10% FY26 (carried) | Hold (carried) | Industrials |
| BRK.B | 37 | +21.9% (6M +22.8%) | Stable (9M OCF $33.9B, -2.5%) (WebSearch) | Hold (consensus, CFRA) | **New.** Financials |
| LLY | 40 | +14.1% (6M +33.3%) | Positive/improving (carried) | Strong Buy (carried) | Health Care |
| PG | 42 | +22.5% (6M +20.7%) | Stable (FQ1 FCF $4.4B, 93% productivity; FY 85-90% held) (WebSearch) | n/a, no Sell found | **New.** Cons. Staples. Defensive |
| CTAS | 53 | +13.9% (6M +30.6%) | Improving (carried 11-13) | Buy (carried) | Industrials |
| V | 55 | +14.9% (6M +25.1%) | FY26 FCF $22.1B vs $21.6B (FMP) | FMP B | Financials. **Held (core)**; -6.5% vs entry, near -7% cut |
| DIS | 56 | +18.1% (6M +19.7%) | FY26 FCF $10.6B vs $10.1B (FMP) | FMP B | **New.** Comm. Services |
| AAPL | 59 | +19.4% (6M +18.1%) | FY26 FCF $136.1B vs $98.8B (FMP) | FMP B+ | **New.** IT (not in semis/AI-hw bucket) |

**Sector mix (23 names):** Health Care 7 (MTD, CRL, BDX, TMO, REGN, LH, LLY
= 30.4%), Industrials 6 (ALLE, VLTO, SWK, MAS, ADP, CTAS = 26.1%), IT 3
(ROP, TYL, AAPL = 13.0%), Cons. Disc. 2 (BBY, HAS), Cons. Staples 2 (DLTR,
PG), Financials 2 (BRK.B, V), Comm. Services 1 (DIS) - 7 sectors.
Semis/AI-hardware 0/23 (NVDA rank 479, AMD 143 - below 50-day).

**Dropped:** RVTY (-0.5% below 50-day), VEEV (-10.2% below 50-day), ACN
(below 50-day; core position cut 11-19 at -9.8%), APA (-3.7% below 50-day),
AMD (-11.8% below 50-day), CPAY (rank 77, out of top-60 shortlist).
**Failed FCF gate:** CDW (rank 4; 9M FCF -22%, carried 11-13), MCK (FY27 FCF
guide below FY26), CAH (FY27 adj FCF guide $3.5-4.0B vs $5B FY26), BIIB (Q3
FCF margin 24% vs 48%), WAT (Q3 FCF $68M, margin 3% vs 20%), TSCO (Q3 FCF
-55%, debt +29%), A (FY25 FCF -16%, FQ1 margin halved; FQ4 not yet out).
**Fundamentals mixed, not added:** MSI (Q3 FCF $589M vs $733M; OCF guide
raised). **Rating gate:** FDS (carried "Reduce"). **Not checked (shortlist
ranks 26-68, list full):** GILD, EW, VTRS, WST, GEHC, AIZ, EG, MDT, ABBV
(FMP: FCF flat $17.8B, C+), DG, RSG, COR, MA, DGX, TRV, AWK, AJG, SJM, WRB,
MAR. **Below 50-day:** MRNA, CRWD, RVTY, ACN, VEEV, MPC, PANW, SWKS, PSX.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| FSTR | Industrials (rail/infrastructure) | Q3 rev +21.5% YoY to $168M; FY rev guide raised to ~$580M (carried 11-13) | Hold (1 analyst, B. Riley Neutral; stale) | Q3 beat + guidance raise -> +14.2% on 11-04, ~3.4x avg volume (Alpaca) | 2026-11-04 (resolved, price-jump catalyst; aging) | n/a - no pending binary date; stop-based max loss 15% of position (~$1,305 at 10% cap) | 3M rel +10.7%, 6M +7.8%, +5.9% above 50-day, +8.3% above 200-day (11-19). Thin IEX volume ($1.7M/day) - limit orders only. Drop next week if no follow-through |

**Sourcing:** WebSearch only (Gemini down) - satellite discovery still thin.
**Rejected (momentum gate, fresh Alpaca bars):** VNDA (rev +24%, imsidolimab
PDUFA 12-12, but 3M rel -24%, -16% below 50-day), MLYS (PDUFA 12-22,
pre-revenue, -34% below 50-day after 3 big down days), COGT (PDUFA 11-30/
12-30, pre-revenue, below 50-day), OSS (Army $275M award 11-09, but -36%
below 50-day; tech hardware, not industrials), PRAX (PDUFA 12-27, pre-revenue,
likely >$3B cap).
**Binary watch only (NOT tradeable):** Capricor (CAPR, deramiocel) and
Savara (SVRA, molgramostim) - both PDUFA 2026-11-22 (Sunday; confirmed via
WebSearch, CAPR adcomm 9-3 against). Pre-revenue - fail growth gate.
**2-strike sub-sector status:** biotech cooldown ENDED 2026-11-20 (0 active
strikes going forward; new biotech entries allowed); industrials 0 strikes.

### Week of 2026-11-13

Seventeenth weekly screen refresh (weekly-review workflow, run 2026-11-13).
**First full re-screen since 10-23 (fallback-sourced):** Gemini still down
(404 default / 429 on `gemini-3.8-flash`); no Gemini output used. Wikipedia /
slickcharts / stockanalysis blocked by session network policy, so the
constituent universe = every core name in WATCHLIST history + an internally
maintained S&P 500 roster (465 symbols with Alpaca bars; delisted/acquired
names removed; membership not re-verified against a live source - all
selected names are long-standing members). Momentum scored on fresh Alpaca
bars (through 11-12 close; 11-13 bar not served): avg rank of 3M and 6M
return vs SPY, 50/200-day MA. FMP: quarterly cashflow + limit>5 now 402 on
every symbol; annual allowlist still 402s ~95% of the 55-name shortlist ->
fundamentals via WebSearch (documented fallback) or carried from prior
verified lists (labelled).

**Corporate-action guard (HELD off, unverified):** MRNA (177% one-day move;
3M rel +268% - implausible until verified), PTC 33%, PAYC 24%, IDXX 22%,
EPAM 21%. CRM 23% / CRWD 20% also below 50-day (fail anyway).

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| RVTY | 3 | +36.9% (6M +61.7%) | Stabilizing (carried) | Unanimous (carried) | Health Care. Above 50/200-day |
| VEEV | 4 | +26.5% (6M +92.4%) | Improving (carried) | Buy (carried) | Health Care (software). FQ3 results 12-03 |
| CRL | 5 | +24.2% (6M +113.0%) | Improving (carried 09-18, TTM $371M) | Buy (carried) | Health Care. Above both MAs |
| ACN | 6 | +43.8% (6M +51.2%) | FY26 FCF $11.6B +7%; FY27 guide $11-11.8B (WebSearch) | Mixed; Zacks Hold, PT raises | **New.** IT. 10-01 +15% gap on FQ4 beat (real) |
| MTD | 8 | +24.5% (6M +64.9%) | Stable (YTD $652M vs $689M, tax timing; 2027 ~$950M guide) (WebSearch) | Mixed/Hold | **New.** Health Care (lab tools). Q3 beat, 3rd guide raise 11-05 |
| BBY | 9 | +22.1% (6M +81.2%) | Improving (H1 ~$952M vs $442M PY) (WebSearch) | Hold | **New.** Cons. Disc. FY27 guide raised 08-27 |
| TMO | 10 | +21.4% (6M +54.9%) | Improving (carried; Q3 beat + raise) | Buy (carried) | Health Care |
| TYL | 11 | +31.4% (6M +40.4%) | Record Q3 FCF $277M +11.9% (WebSearch) | Buy (Truist, Needham; PT raises) | **New.** IT (gov software) |
| ROP | 13 | +22.1% (6M +49.1%) | Improving (Q2 adj FCF +11%, TTM $2.6B) (WebSearch) | Hold consensus (6B/9H/4S) | **New.** IT (software). Q3 FCF not verified |
| LLY | 17 | +23.4% (6M +40.6%) | Positive/improving (carried 07-24) | Strong Buy (carried) | Health Care. +5.4% wk |
| BDX | 19 | +20.1% (6M +48.1%) | FY26 FCF $2.9B +42.5% (WebSearch, 8-K) | n/a (no Sell consensus found) | **New.** Health Care (medtech) |
| ALLE | 27 | +17.8% (6M +43.7%) | YTD avail. cash flow $539M +$54M (WebSearch, 8-K) | n/a (no Sell consensus found) | **New.** Industrials. Q3 beat + raise |
| APA | 42 | +20.2% (6M +27.2%) | Q3 FCF $699M; FY26 outlook raised to ~$2.9B (WebSearch, 8-K) | Hold (carried 08-21, 0 Sell) | **New.** Energy. 2027 capex step-up = watch |
| ADP | 35 | +15.3% (6M +46.6%) | ~+10% FY26 FCF (WebSearch, carried) | Hold | Industrials |
| CTAS | 38 | +16.5% (6M +35.9%) | FQ1 FCF $465M vs $313M (WebSearch) | Buy / Moderate Buy | **New.** Industrials. UniFirst deal pending |
| V | 47 | +17.9% (6M +29.1%) | FQ4 FCF $6.9B (WebSearch) | FMP B+; MS OW, TD Buy | **New.** Financials |
| AMD | 56 | +16.3% (6M +29.0%) | Strong (carried 10-16) | FMP B- | **New (re-add).** Semis/AI-hw bucket (1/18). +30% wk; NVDA CEO shock = contagion risk |
| CPAY | 64 | +11.7% (6M +37.3%) | Improving (carried 09-25, +30% YoY) | Buy (carried) | **New (re-add).** Financials. Stale fundamentals - reverify before entry |

**Sector mix (18 names):** Health Care 7 (RVTY, VEEV, CRL, MTD, TMO, LLY,
BDX = 38.9%), IT 4 (ACN, TYL, ROP, AMD = 22.2%), Industrials 3 (ALLE, ADP,
CTAS = 16.7%), Financials 2 (V, CPAY = 11.1%), Cons. Disc. 1 (BBY = 5.6%),
Energy 1 (APA = 5.6%) - 6 sectors. Semis/AI-hardware 1/18.

**Dropped:** MSFT (momentum rank 103, outside top-60 shortlist; 3M rel only
+8%). **Failed FCF gate:** CDW (9M FCF -22%, inventory doubled), SWKS (FQ4
FCF -$61M, FY ~1/5 of prior). **Rating gate:** FDS (last consensus "Reduce").
**Fundamentals unverified (not added):** MA (9M OCF -6.2%, FCF ambiguous),
ULTA (no FCF data), MCK (FY27 FCF guided $4.5-4.9B vs $5.4B FY26 = declining).
**Sector-capped alternates** (not active): A (rank 20), CAH, LH, IQV, ABBV,
HUM, WST, REGN, DHR, BIIB, GILD, AMGN, WAT, MCK.
Energy refiners MPC/PSX/VLO: strong 3M/6M but still below 50-day.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| FSTR | Industrials (rail/infrastructure) | Q3 rev +21.5% YoY to $168M; FY rev guide raised to ~$580M | Hold (1 analyst, B. Riley Neutral; stale) | Q3 beat + guidance raise -> +14.2% on 11-04, ~3.4x avg volume (Alpaca) | 2026-11-04 (resolved, price-jump catalyst) | n/a - no pending binary date; stop-based max loss 15% of position (~$1,370 at 10% cap) | Mkt cap ~$450M (est., 43.13 x ~10.5M sh). 3M rel +13.8%, 6M +6.3%, above 50/200-day. Thin IEX volume ($1.7M/day) - use limit orders |

**Sourcing:** WebSearch only (Gemini down) - satellite discovery is thin.
Dropped: GHM (3M rel -22%, below 200-day), CTM (penny stock <$300M, below
50-day), BBCP (no recent catalyst/price jump).
**Binary watch only (NOT tradeable):** Capricor (deramiocel), Savara
(molgramostim), PDUFA 2026-11-22 (unverified).
**2-strike sub-sector status:** biotech 2 strikes (MNKD 09-11, RIGL 11-06) -
new biotech satellite entries blocked to 2026-11-20; industrials 0 strikes.

### Week of 2026-11-06

Sixteenth weekly screen refresh (weekly-review workflow, run 2026-11-06).
**Abbreviated refresh:** Gemini still down (404 default), FMP 402 wall. No
full re-screen and no new names (none verifiable); the 10-30 list was
re-checked on fresh Alpaca bars (through 11-05 close; 11-06 bar not served)
for 50/200-day MA and 3M/6M vs SPY. Fundamentals carried. No Gemini output
used. Market: SPY -3.0% week, -4.4% on 11-05.

**Corporate-action guard:** max 1-day move in 6M window: CRWD 20% (verified
real previously), A 17%, MSFT/P 16%, VEEV 15%, IQV 14% - all real earnings
moves, no impossible series.

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| VEEV | 1 | +39.8% (6M +84.1%) | Improving (carried) | Buy | Health Care (software). Above 50-day ($310.1 vs $288.7) |
| RVTY | 2 | +36.8% (6M +52.4%) | Stabilizing (carried) | Unanimous | Health Care. Above 50-day |
| ADP | 3 | +18.4% (6M +43.3%) | ~+10% FY26 FCF (WebSearch) | Hold | Industrials. +4.5% wk, above 50-day |
| MSFT | 4 | +12.4% (6M +27.2%) | Strong (FMP A-) | FMP A- | IT. Above 50-day |

**Sector mix (4 names):** Health Care 2 (VEEV, RVTY = 50%), IT 1 (MSFT =
25%), Industrials 1 (ADP = 25%) - 3 sectors (<5 target; no verifiable new
sector names). HC >40% only due to small-list rounding (2 of 4). Semis/AI-
hardware 0/4.

**Dropped:** P (-26% wk, below 50-day, 3M rel only +9%), MPC, PSX (energy
below 50-day), CRWD (below 50-day), IQV (below 50-day), all momentum-gate
fails; A (Health Care sector cap).
**Sector-capped alternates** (not active): A, TMO, CRL, WAT, MTD, BIIB, LLY,
ABBV.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| (none) | - | - | - | - | - | - | No verifiable candidates (Gemini outage). RIGL removed: stopped out 11-06 (-3.92%) |

**Binary watch only (NOT tradeable):** Capricor (deramiocel), Savara
(molgramostim), PDUFA 2026-11-22, per WebSearch calendars, unverified.
**2-strike sub-sector status:** biotech 2 strikes (MNKD 09-11 -6.50%, RIGL
11-06 -3.92%) - new biotech satellite entries blocked to 2026-11-20;
industrials 0 strikes.

### Week of 2026-10-30

Fifteenth weekly screen refresh (weekly-review workflow, run 2026-10-30).
**Abbreviated refresh:** Gemini still down (404 default / 429 on
`gemini-3.8-flash`), FMP 402 wall. No full 500-name re-screen and no new names
(none verifiable); the 10-23 list was re-checked on fresh Alpaca bars (through
10-29 close; 10-30 bar not served) for 50/200-day MA and 3M/6M vs SPY.
Fundamentals carried from prior verified lists. Per data-quality guard: no
Gemini output used.

**Corporate-action guard:** max 1-day move in 6M window: CRWD 20% (verified
real previously), A 17%, MSFT 16%, VEEV/P 15%, IQV 14% - all real earnings
moves, no impossible series.

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| VEEV | 2 | +49.3% (6M +91.9%) | Improving (carried) | Buy | Health Care (software) |
| P | 7 | +74.8% (6M +85.0%) | Negative qtr (capex, carried) | Buy-leaning | IT. +13% this week |
| RVTY | 8 | +44.3% (6M +84.3%) | Stabilizing (carried) | Unanimous | Health Care |
| MPC | 4 | +33.7% (6M +67.1%) | Volatile/cyclical (carried) | Unanimous Buy | Energy. -5.8% wk, still above 50-day |
| CRWD | 6 | +33.8% (6M +127.3%) | Improving (carried) | Buy | IT. 20% 1-day move verified real |
| A | 28 | +27.9% (6M +49.7%) | Stable (carried) | Buy | Health Care |
| PSX | 17 | +26.3% (6M +45.7%) | Strong (carried) | Moderate Buy | Energy |
| IQV | 19 | +14.0% (6M +66.6%) | Improving (carried) | Unanimous Buy | Health Care |
| MSFT | 40 | +11.1% (6M +23.0%) | Strong (FMP A-) | FMP A- | IT |
| ADP | 27 | +4.4% (6M +27.9%) | ~+10% FY26 FCF (WebSearch) | Hold | Industrials. Momentum fading (-7% wk); above 50-day $277.0 - watch |

**Sector mix (10 names):** Health Care 4 (VEEV, RVTY, A, IQV = 40%), IT 3 (P,
CRWD, MSFT = 30%), Energy 2 (MPC, PSX = 20%), Industrials 1 (ADP = 10%) - 4
sectors (<5 target; no verifiable new sector names). Semis/AI-hardware 0/10.

**Dropped:** VLO (below 50-day MA, $384.57 vs $396.4; -9.8% wk), TMO (Health
Care cap: 5/11 = 45% > 40%, lowest-ranked HC name).
**Sector-capped alternates** (not active): TMO, CRL, WAT, MTD, BIIB, LLY, ABBV.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| RIGL | Biotech | Positive (carried) | Hold-to-Buy | Q3 earnings; VEPPANU launch | ~2026-11-03 | Standard 7.5% cap; stop-based ~15% from HWM | **Held position** (+22.6%). 3M rel +36.8%, above 50-day ($51.45 vs $47.6) |

**Binary watch only (NOT tradeable):** Capricor (deramiocel), Savara
(molgramostim), PDUFA 2026-11-22, per WebSearch calendars, unverified.
**No new satellite names sourced** (Gemini quota) - list is 1 name; flagged.
**2-strike sub-sector status:** biotech 0 strikes, industrials 0 strikes.

### Week of 2026-10-23

Fourteenth weekly screen refresh (weekly-review workflow, run 2026-10-23).
Full 500-name universe re-screened via fresh Alpaca bars (constituents from
the GitHub-hosted dataset; bars through 2026-10-22 close, 10-23 bar not yet
served; 3M/6M relative to SPY, 50/200-day MA; 141 names passed the gate).
**Data-source degradation continues:** Gemini 404 (retired default) / 429
(`gemini-3.8-flash` quota exhausted); FMP per-symbol 402 on all names tried
except MSFT (A-) and ABBV (C). Per the data-quality guard: no Gemini output
used; fundamentals for retained names carry forward from prior verified
lists. One new name (ADP) verified via WebSearch only (StockAnalysis: FY26
FCF ~$5.2B, +~10% YoY; consensus Hold, no Sell skew). No satellite catalysts
could be confirmed (needs Gemini).

**Corporate-action guard:** >20% single-day moves in the 6M window: MRNA
(+177%, negative FCF, excluded), CRWD (20%, verified real previously), NTAP,
FTNT, IT, ZBRA, PTC, PLTR, CRM, CDW (all fundamentals unverified, not added).

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| VEEV | 2 | +62.5% | Improving (carried) | Buy | Health Care (software) |
| MPC | 4 | +43.7% | Volatile/cyclical (carried) | Unanimous Buy | Energy |
| CRWD | 6 | +28.7% (6M +105.4%) | Improving (carried) | Buy | 20% single-day move in window (verified real) |
| P | 7 | +60.0% | Negative qtr (capex, carried) | Buy-leaning | Pure Storage. -9.1% this week |
| RVTY | 8 | +42.2% | Stabilizing (carried) | Unanimous | Health Care |
| VLO | 11 | +36.4% | Strong (carried; Q3 EPS beat 10-22) | Buy/Hold | Energy |
| PSX | 17 | +33.6% | Strong (carried) | Moderate Buy | Energy |
| IQV | 19 | +27.2% | Improving (carried) | Unanimous Buy | Health Care |
| ADP | 27 | +17.4% (6M +49.7%) | Positive, ~+10% FY26 FCF (WebSearch) | Hold (no Sell skew) | NEW. Industrials; WebSearch-verified only |
| A | 28 | +22.7% | Stable (carried) | Buy | Health Care |
| TMO | 33 | +17.5% | Improving (carried; Q3 beat + raised guide) | Buy | Health Care |
| MSFT | 40 | +30.6% (6M +15.7%) | Strong (FMP A-) | FMP A- | IT |

**Sector mix (12 names):** Health Care 5 (VEEV, RVTY, IQV, A, TMO = 42%, at
the ~40% cap), Energy 3 (MPC, VLO, PSX = 25%), Information Technology 3 (P,
CRWD, MSFT = 25%), Industrials 1 (ADP = 8%) - 4 sectors. Semis +
AI-hardware cluster: 0/12.

**Sector-capped alternates** (not active): CRL, WAT, MTD, BIIB, LLY, ABBV
(Health Care cap); NOW, WDAY, ACN, CTSH (IT / fundamentals unverified).

**Dropped from 10-16 list:** AMD (below 50-day MA, $507.93 vs $541.60).
**Failed/excluded:** MRNA (negative FCF), ILMN, FTNT, HUM, CNC, SWKS, HPQ,
NTAP, ZBRA, PTC, PLTR, CRM, IT (fundamentals unverified or corp-action
flag); EL, FDS (data unavailable / Hold with 6 Sell of 16).

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| RIGL | Biotech | Positive (carried) | Hold-to-Buy | Q3 earnings; VEPPANU launch (resolved) | ~2026-11-03 | Standard 7.5% cap | **Held position** (+15%). 3M +30.7% abs., above 50-day MA ($48.86 vs $46.88) |

**Binary watch only (NOT tradeable; pre-revenue, fails growth gate, momentum
unchecked):** Capricor (deramiocel, PDUFA 2026-11-22), Savara (molgramostim,
2026-11-22) - per WebSearch calendars, dates unverified.

**No new satellite names sourced** (Gemini quota) - list is 1 name; flagged.
**2-strike sub-sector status:** biotech 0 strikes, industrials 0 strikes.


### Week of 2026-10-16

Thirteenth weekly screen refresh (weekly-review workflow, run 2026-10-16).
Full 500-name universe re-screened via fresh Alpaca bars (constituents from
the GitHub-hosted dataset; bars through 2026-10-15 close — 10-16 daily bar not
yet served; VYLR skipped, <200 bars; 3M/6M relative to SPY, 50/200-day MA).
**Data-source degradation continues:** Gemini still 404 (retired default
model) / 429 with `GEMINI_RESEARCH_MODEL=gemini-3.8-flash` (quota exhausted);
FMP per-symbol 402 on every name tried except MSFT (A-). Per the data-quality
guard: no Gemini output used; fundamentals for retained names carry forward
from prior verified lists; **no new names added** (unverifiable). No new
satellite catalysts sourced (needs Gemini).

**Market context:** sharp tech/AI-hardware selloff this week (DELL -17.6%,
HPE -17.4%, MU -10.1%, P -11.4%, SMCI -18%); defensives/health care/energy
held up. All four held core names were stopped out at gap opens 10-12 to 10-14
(Core exposure now 0%).

**Corporate-action guard:** >20% single-day moves in the 6M window: MRNA
(+177%, negative FCF -> excluded), DELL (33%), MRVL, PTC, BE, NTAP, TWLO,
DDOG, ZBRA, SMCI, PLTR, CRM, INTC, SNDK (artifact, held off), FEIM (42%, small
cap). Active names with >20%: CRWD (20%, verified real previously).

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| P | 2 | +88.4% | Negative qtr (capex, carried) | Buy-leaning (1 Sell of 21) | Pure Storage. -11.4% this week |
| MPC | 4 | +48.7% | Volatile/cyclical (carried) | Unanimous Buy | Energy |
| CRWD | 6 | +16.6% (6M +123.9%) | Improving (carried) | Buy | Stopped out 10-14; re-eligible, above both MAs |
| VEEV | 7 | +56.4% | Improving (carried) | Buy | Health Care (software) |
| VLO | 12 | +39.6% | Strong (carried) | Buy/Hold (10% Sell — watch) | Energy |
| PSX | 16 | +36.0% | Strong (carried) | Moderate Buy | Energy |
| AMD | 17 | +9.6% (6M +92.1%) | Strong (carried) | B | Stopped out 10-12; re-eligible, above both MAs |
| RVTY | 19 | +36.6% | Stabilizing (carried) | Unanimous | Health Care |
| IQV | 27 | +27.6% | Improving (carried) | Unanimous Buy | Health Care |
| A | 29 | +29.7% | Stable (carried) | Buy | Health Care |
| MSFT | 38 | +33.1% (6M +18.4%) | Strong (FMP A-) | FMP A- | Promoted from sector-capped alternates (IT now 4 names) |
| TMO | 37 | +27.0% | Improving (carried) | Buy | Health Care |

**Sector mix (12 names):** Information Technology 4 (P, CRWD, AMD, MSFT =
33%), Health Care 5 (VEEV, RVTY, IQV, A, TMO = 42%, at the ~40% cap), Energy 3
(MPC, VLO, PSX = 25%) — 3 sectors (below the 4-5 target; no verifiable
replacement from Financials/Staples/Industrials while FMP/Gemini are down).
Semis + AI-hardware cluster (AMD) = 1/12 = 8%.

**Sector-capped alternates** (not active): WST (rank 50), ABBV (rank 54) —
Health Care cap; DDOG, ZBRA, WDAY, NTAP, PLTR, CRM, NOW, FFIV (IT / fundamentals
unverified).

**Dropped from 10-09 list (below 50-day MA):** DELL (-17.6% wk), HPE (-17.4%
wk), PANW, MU, HOOD (also 3M ~0). WST/ABBV moved to alternates (HC cap).
**Failed/excluded:** MRNA (negative FCF), ILMN, FTNT, HUM, CNC, CRL, SWKS,
HPQ, SMCI, INTC, SNDK (artifact/below 50d) — fundamentals unverified or
below 50-day MA; EL (data unavailable).

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| RIGL | Biotech | Positive (carried) | Hold-to-Buy | VEPPANU launch (resolved); next earnings ~Nov 3 | Resolved | Standard 7.5% cap | **Held position** (+9.9%). 3M +12.7pp, 6M +38.7pp rel., above both MAs |

**Dropped this week (below 50-day MA):** ALNT (-10.7% wk), FEIM (-6.3% wk;
42% single-day move in window), TH (3M -5.9pp, 6M -0.8pp). **No new names
sourced** (Gemini quota) — satellite list is 1 name; flagged.

**2-strike sub-sector status:** biotech 0 strikes, industrials 0 strikes.

### Week of 2026-10-09

Twelfth weekly screen refresh (weekly-review workflow, run 2026-10-09). Full
503-name universe re-screened via fresh Alpaca bars (S&P 500 list from the
GitHub-hosted constituents dataset; bars through 2026-10-09 close; 3M/6M
relative to SPY, 50/200-day MA). **Data-source degradation continues:**
Gemini `gemini-2.5-flash` is retired (HTTP 404); overriding with
`GEMINI_RESEARCH_MODEL=gemini-3.8-flash` gets past the 404 but returns 429
(free-tier quota exhausted). FMP per-symbol 402'd for NTAP, TWLO, FTNT, ILMN,
CRL, ANET, FFIV, NOW, MU-class names (MSFT returned A-). Per the data-quality
guard: no Gemini output used; fundamentals for retained names carry forward
from the 09-25/10-02 verified lists; the one new name (ABBV) was verified via
WebSearch only (TIKR/TickerLeague: FCF ~$17.8B 2025 -> ~$24.6B proj. 2026,
Buy consensus, 0-1 Sell). EL searched but trend unverifiable -> data
unavailable. **No new satellite candidates were sourced** (catalyst sourcing
and STEP 8 need Gemini); satellite list is retained names re-checked on
momentum only.

**Corporate-action guard:** >20% single-day moves in the 6M window: MRNA
(+177%, verified real prior weeks; negative FCF -> excluded), DELL, MRVL, PTC,
BE, FLEX (+40%), NTAP, TWLO, DDOG, ZBRA, SMCI, PLTR, CRM, INTC, SNDK
(stitched-series artifact, held off). PTC +35% in the last week alone — not
added (unverified). Active names DELL/CRWD verified real previously.

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| DELL | 2 | +33.3% | Declining (reinvestment/AI backlog — carried flag) | Buy (0 Sell) | Carried. Failed opening-spread check previously — see feed-artifact rule |
| P | 3 | +101.1% | Negative qtr (capex, carried) | Buy-leaning (1 Sell of 21) | Pure Storage |
| HPE | 4 | +51.6% | Massive acceleration (carried) | Moderate Buy (0 Sell) | **Held position** (+16.9%) |
| CRWD | 5 | +42.4% | Improving (carried) | Buy | **Held position** |
| PANW | 6 | +22.9% | Record (carried) | Buy | **Held position** |
| AMD | 12 | +9.9% | Strong (carried) | B | **Held position** |
| MPC | 13 | +49.3% | Volatile/cyclical (carried) | Unanimous Buy | Energy |
| MU | 14 | +5.9% | Surging (LTM levered FCF ~$26.2B) | Strong Buy | 6M rel. +130.1%. Memory/AI-hardware cluster |
| VEEV | 15 | +46.5% | Improving (carried) | Buy | Health Care (software) |
| VLO | 18 | +42.7% | Strong (carried) | Buy/Hold (10% Sell — watch) | Energy |
| PSX | 22 | +36.4% | Strong (carried) | Moderate Buy | Energy |
| RVTY | 23 | +34.8% | Stabilizing (carried) | Unanimous | |
| IQV | 31 | +21.3% | Improving (carried) | Unanimous Buy | |
| A | 34 | +23.3% | Stable (carried) | Buy | |
| TMO | 43 | +20.6% | Improving (carried) | Buy | |
| HOOD | 44 | -4.7% (6M +43.0%) | Recovering (carried) | C+ FMP | Passes on 6M leg + above 50-day (loosened rule) |
| ABBV | 58 | +7.6% (6M +18.4%) | Rising (~$17.8B 2025 -> ~$24.6B proj. 2026) | Buy (21 Buy/8 Hold/1 Sell; BofA upgrade) | **New.** Above both MAs. Verified via WebSearch only (FMP/Gemini unavailable) |
| WST | 59 | -2.2% (6M +28.1%) | Improving (carried) | Unanimous | Thin 3M margin — 6M leg carries it |

**Sector mix (18 names):** Information Technology 7 (DELL, P, HPE, CRWD,
PANW, AMD, MU = 39%, under the cap), Health Care 7 (VEEV, RVTY, IQV, A, TMO,
WST, ABBV), Energy 3 (MPC, VLO, PSX), Financials 1 (HOOD) — 4 sectors (below
the 4-5 target: Comm Services dropped with META, no verifiable replacement).
Semis + AI-hardware cluster (DELL, HPE, AMD, MU) = 4/18 = 22%.

**Sector-capped alternates** (not active): MSFT (FMP A-; rank 30, 3M +32.9%,
IT would be 44%), DDOG, ZBRA, WDAY, LITE, NTAP, PLTR, CRM, NOW, ANET, FFIV.

**Dropped from 10-02 list:** STX (below 50-day MA, 3M rel. -12.9%), DXCM
(below 50-day MA), META (rank 118, 3M +5.5%/6M -0.5%). **Failed/excluded:**
MRNA (negative FCF), ILMN, FTNT, HPQ (below 50-day), SWKS, CRL, HUM, CNC,
SNDK (artifact), EL (data unavailable), PTC (+35% in one week, unverified).

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| RIGL | Biotech | Positive (carried) | Hold-to-Buy | VEPPANU launch (resolved); next earnings ~Nov 3 | Resolved | Standard 7.5% cap | **Held position** (+17.3%). 3M +14.9pp, 6M +53.5pp rel., above both MAs |
| ALNT | Industrials | Positive (carried) | Buy | STAN restructuring; grid/defense demand | Resolved | Standard 7.5% cap | 3M +22.0pp, 6M +36.3pp, above both MAs. -7.1% this week |
| FEIM | Industrials | Positive (carried) | Moderate Buy | Record backlog, PNT contract wins | Resolved | Standard 7.5% cap | 3M +33.9pp, 6M +22.4pp, above both MAs. -12.7% this week — watch |
| TH | Industrials | Guidance raised (carried) | Moderate Buy | ~$250M hyperscaler contract | Signed | Standard 7.5% cap | 3M +6.1pp, 6M +12.7pp, above both MAs |

**Dropped this week:** XNCR (below 50-day MA; ESMO catalyst unverified —
momentum gate requires above both MAs). **No new names sourced** (Gemini
quota) — flagged.

**2-strike sub-sector status:** biotech 0 strikes, industrials 0 strikes.

### Week of 2026-10-02


Eleventh weekly screen refresh (weekly-review workflow, run 2026-10-02).
Full 503-name universe re-screened via fresh Alpaca bars (S&P 500 list from
the GitHub-hosted constituents dataset; bars through 2026-10-01 close; FDXF
and HONA skipped — <130 bars of history). **Data-source degradation this
week:** Gemini Deep Research returned 429 on `submit` (same outage noted in
daily sessions since 09-26), and FMP per-symbol endpoints 402'd for every name
tried (MU, STX, MRVL, LITE). Per the data-quality guard: no Gemini output
used; fundamentals for retained names carry forward from the 09-25 verified
screen (no earnings prints in between); the three genuinely new names (MU,
STX, LITE) were verified via WebSearch only (sources: stockanalysis.com,
Seagate IR, Zacks/Yahoo, trendlyne/chartmill). Names whose fundamentals could
not be verified (MRVL, BE, ACN, KEYS, LRCX, QCOM, TER, FLEX, WDC, AMAT, TXN)
are **data unavailable — not on the active list.** **No new satellite
candidates were sourced** (the Gemini-driven catalyst sourcing and STEP 8
confirmations could not run); satellite list is retained names only, re-checked
on momentum. Catalyst/rating data for satellite names is carried from 09-25.

**Corporate-action guard:** >20% single-day moves in the 6M window flagged
for DELL (+33%), CRWD (+20%), MRVL (+33%), SNDK (+26%, plus the known
stitched-series artifact — held off), NTAP, INTC, SMCI, DDOG, FTNT, ZBRA,
BE, PLTR, CRM, IT, FLEX, TECH, MRNA (+177%). DELL/CRWD/DDOG/ZBRA/MRNA/PLTR/CRM
were verified real in prior weeks (volume-spike checks); the rest are not on
the active list for other reasons, so no new sanity-check was needed.

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| MU | 5 | +9.9% | Surging (LTM levered FCF ~$26.2B) | Strong Buy (49 analysts, S&P Global) | **New.** 6M rel. +181.7%, above both MAs. Memory/AI-hardware cluster. Verified via WebSearch only (FMP 402) |
| DELL | 2 | +34.8% | Declining (reinvestment/AI backlog — carried flag) | Buy (0 Sell) | Carried from 09-25. Failed opening-spread check 3 sessions — see feed-artifact rule |
| HPE | 3 | +54.1% | Massive acceleration (carried) | Moderate Buy (0 Sell) | **Held position** (+10.4%) |
| AMD | 4 | +16.3% | Strong (carried) | B | **Held position** |
| CRWD | 6 | +34.6% | Improving (carried) | Buy | **Held position** |
| P | 7 | +81.9% | Negative qtr (capex, carried) | Buy-leaning (1 Sell of 21) | Pure Storage |
| PANW | 10 | +11.3% | Record (carried) | Buy | **Held position** |
| STX | 16 | +12.7% | FY26 FCF $3.1B; Q3 $953M (decade high) | Buy (43% SB/48% B/10% H/0% Sell, 21 analysts) | **New.** Rev +44% YoY. Above both MAs. Verified via WebSearch only |
| MPC | 18 | +55.2% | Volatile/cyclical (carried) | Unanimous Buy | Energy |
| VLO | 19 | +50.0% | Strong (carried) | Buy/Hold (10% Sell — watch) | Energy |
| VEEV | 24 | +43.7% | Improving (carried) | Buy | Health Care (software) |
| RVTY | 25 | +28.5% | Stabilizing (carried) | Unanimous | |
| PSX | 26 | +47.2% | Strong (carried) | Moderate Buy | Energy |
| IQV | 32 | +23.3% | Improving (carried) | Unanimous Buy | |
| A | 34 | +25.0% | Stable (carried) | Buy | |
| DXCM | 41 | +18.4% | Improving (carried) | Moderate Buy | |
| HOOD | 43 | -4.0% (6M +41.9%) | Recovering (carried) | C+ FMP | Passes on 6M leg + above 50-day (loosened rule) |
| TMO | 44 | +22.1% | Improving (carried) | Buy | |
| META | 48 | +22.0% | Capex-dipped, strong (carried) | B+ FMP | Comm Services |
| WST | 59 | -2.8% (6M +27.8%) | Improving (carried) | Unanimous | Thin 3M margin — 6M leg carries it |

**Sector mix (20 names):** Information Technology 8 (MU, DELL, HPE, AMD, CRWD,
P, PANW, STX = 40%, at the cap), Health Care 7 (VEEV, RVTY, IQV, A, DXCM, TMO,
WST), Energy 3 (MPC, VLO, PSX), Financials 1 (HOOD), Communication Services 1
(META) — 5 sectors. Semis + AI-hardware cluster (DELL, HPE, AMD, MU, STX) =
5/20 = 25%, under cap.

**Sector-capped alternates** (not active): DDOG, ZBRA, WDAY, LITE (Strong Buy,
rev +83% FY26, FCF $300M FY26 via WebSearch), NTAP, PLTR, CRM, NOW, ANET,
MSFT, FFIV, AAPL.

**Dropped from 09-25 list:** CPAY (fell below 50-day MA), MET (below 50-day),
INCY (below 50-day, 3M rel. -2.3%), DDOG/ZBRA/WDAY (sector cap, moved to
alternates). **Failed/excluded:** MRNA (negative FCF, C- — carried), ILMN, FTNT,
HPQ, SWKS, CRL, HUM, CNC (below 50-day), SNDK (artifact), others per 09-25.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| RIGL | Biotech | Positive (carried) | Hold-to-Buy | VEPPANU launch (resolved); next earnings ~Nov 3 | Resolved | Standard 7.5% cap | **Held position.** 3M +18.7pp, 6M +54.2pp rel., above both MAs |
| ALNT | Industrials | Positive (carried) | Buy | STAN restructuring; grid/defense demand | Resolved | Standard 7.5% cap | 3M +30.9pp, 6M +71.0pp, above both MAs |
| FEIM | Industrials | Positive (carried) | Moderate Buy | Record backlog, PNT contract wins | Resolved | Standard 7.5% cap | 3M +30.5pp, 6M +67.4pp, above both MAs. 42% move 09-11 reverified |
| TH | Industrials | Guidance raised (carried) | Moderate Buy | ~$250M hyperscaler contract | Signed | Standard 7.5% cap | 3M +8.3pp, 6M +45.2pp, above both MAs |
| XNCR | Biotech | Positive (carried) | Moderate Buy | ESMO 2026 XmAb819 Phase 1 data | Near-term | Standard 7.5% cap | 3M +62.6pp, 6M +81.1pp, above both MAs |

**Dropped this week:** PLPC (below 50-day MA, 3M +7.8pp but momentum gate
requires above both MAs), SHIP (below 50-day MA; 09-25 ex-div passed).
**Not added:** RDW (below both MAs, 3M -9.1pp). No new satellite names sourced
(Gemini outage) — flagged. WebSearch of PDUFA calendars surfaced only
larger-cap names (SMMT, BBIO, IONS — above $3B) and Opus Genetics (unscreened)
unscreened; none qualify without verification.

**2-strike sub-sector status:** biotech 0 strikes (cooldown lifted 09-25),
industrials 0 strikes.


### Week of 2026-09-25

Tenth weekly screen refresh (weekly-review workflow, run 2026-09-25 for the
market week ending Fri 2026-09-25 — sixth consecutive Friday on time). Full
503-name universe re-screened via fresh Alpaca bars (S&P 500 constituent list
sourced via direct `curl` against a GitHub-hosted dataset, cross-checked
against a second GitHub-hosted snapshot — the second source proved a year
stale on its own "date" column and was used only to sanity-check the primary
list, not as the source of record). Momentum shortlist (top 60 by combined
3M/6M relative-return score) was validated by trying FMP first (`limit=5`
per the 09-18 tooling fix): 10 of 60 names cleared FMP directly (MRNA, AMD,
PLTR, HOOD, MSFT, META, AAPL, TGT, NVDA, ABBV) before the account's daily
quota hit a hard 402/"Restricted" wall for the remaining 50 (the
per-symbol-allowlist failure mode, not a rate limit this time). All 50 were
sourced from 5 parallel Gemini Deep Research batches (~10 tickers/batch).
4 of 5 batches completed cleanly on the first try; the fifth (NOW, NTAP, P,
PFG, PSX, PANW, RVTY, SMCI, SOLV, SWKS) came back **twice** with a
citations-only, zero-body-text response (the same "citations only, no
paragraphs" failure mode first documented 09-11) — split progressively
smaller (two 5-ticker sub-batches, then individual queries for the three
names still missing after that) until every name returned real content.
Per the data-quality guard, no figures were taken from either failed
citations-only response.

**Corporate-action guard:** SNDK still carries an implausible price level
($1,753.62, unchanged bar-series artifact) and fails the momentum gate
outright (3M rel. -29.4%, below its 50-day MA) — excluded regardless, see
the Candidates Queued recheck above. Eleven shortlisted names flagged a
>20% single-day move within the 6M lookback window this week: MRNA
(08-19, +177.0%, confirmed by a 22.9x volume spike and a real
spike-then-partial-retrace pattern — a genuine binary catalyst reaction,
not a stitching artifact, though MRNA still fails on fundamentals below),
CRWD (08-27, +20.5%), DELL (05-29, +32.8%), ZBRA (08-04, +26.5%), DDOG
(05-07, +31.3%), PLTR (08-04, +29.5%), CRM (08-27, +22.6%) — all seven
previously verified real in prior weeks' reviews and reconfirmed via a
fresh volume-spike check this week (2.3x-22.9x median volume on the flag
day in every case, consistent with genuine news events, not data
artifacts). FTNT, SMCI, and IT (Gartner) also flagged moves this week but
are excluded on fundamentals regardless (see below).

**Two-strike sub-sector cooldown for biotech LIFTED today (2026-09-25)**
after two weeks (OCUL 07-23, MNKD 09-11) — the satellite screen this week
sourced both biotech and industrials candidates for the first time since
the cooldown triggered. Industrials remains at 0 strikes throughout.

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| CRWD | 1 | +48.6% | Improving ($405.9M Q2 FY27 +34.2% YoY, TTM $1.6B) | Buy/Overweight (extremely bullish, no meaningful Sell) | **Held position.** Rev +25.8%, Falcon Flex momentum. Flagged 20.5% move (08-27) — reverified real |
| DELL | 2 | +26.4% | Declining ($986M Q3 2026, -47.2% YoY — reinvestment/AI-backlog-build, same flag as prior weeks) | Buy (29% SB, 48% B, 24% H, 0 Sell) | Rev +57.7%, ~$95B AI-infra backlog. Flagged 32.8% move (05-29) — reverified real |
| AMD | 3 | +13.7% | Strong ($1.5-2.6B/qtr) | B (FMP letter grade) | Rev +34.3%, EPS +164%. **Held position** |
| PANW | 4 | +28.6% | Record ($4.1B FY26) | Buy (37 B, 13 H, 2 Sell of 52, ~4% not meaningful) | Rev +34% YoY (Q4 FY26) |
| HPE | 5 | +31.5% | Massive acceleration ($4.16B TTM, +1,747% YoY) | Moderate Buy (12 B, 1 SB, 6 H, 0 Sell) | Rev +34% record Q3, AI-networking/Juniper synergies. **Held position** |
| P | 6 | +65.5% | Negative this qtr (-$237.6M, hyperscaler-onboarding capex; mgmt-guided revenue realization delayed to FY28) | Buy-leaning (17 B, 3 H, 1 Sell of 21) | Rev +37.7% YoY. Ticker is Pure Storage (rebranded "Everpure"), a newer S&P 500 addition — no corporate-action flag, clean trading history |
| VEEV | 7 | +69.4% | Improving ($1.64B TTM, +23.4% YoY) | Buy (19 B, 11 H, 2 Sell, ~6% not meaningful) | Rev +18% YoY, AI agent adoption |
| ZBRA | 8 | +45.5% | Sharply improving ($904M TTM) | Unanimous (10 B, 3 H, 0 Sell) | Rev +20.4% YoY. Flagged 26.5% move (08-04) — reverified real |
| DDOG | 9 | +11.8% | Fluctuating but positive ($1.1B TTM, -3.6% qtr) | Buy (43 SB, 49 B, 6 H, 3 SS minor) | Rev +35.6% YoY. Flagged 31.3% move (05-07) — reverified real. Promoted from sector-capped alternates |
| WDAY | 10 | +63.4% | Improving (+26.7% YoY, $2.8B TTM) | Buy (20 B, 18 H, 2 Sell, 5% not meaningful) | Rev +13% YoY |
| MPC | 11 | +49.7% | Volatile/cyclical (refining windfall normalizing, Q1 dip to $208M) | Unanimous (7 SB, 2 B, 4 H, 0 Sell) | Rev +55% YoY |
| IQV | 12 | +43.0% | Improving ($2.1B TTM) | Unanimous (15 SB, 3 B, 3 H, 0 Sell) | Rev +8.7% YoY, record $34.2B backlog |
| VLO | 13 | +45.6% | Strong (Q2 $5.23B) | Buy/Hold (10 B, 8 H, 2 Sell of 20, 10% — at the materiality threshold, watch item) | Rev +48.8% YoY |
| RVTY | 14 | +28.2% | Stabilizing | Unanimous (6 SB, 12 H, 0 Sell) | Rev -1.3% (organic +3%), EPS +16.5% |
| HOOD | 15 | +24.8% | Recovering ($696M Q2, volatile) | C+ (FMP letter grade; strong ROE/ROA scores) | Rev +51.6% YoY |
| PSX | 16 | +44.5% | Strong ($6.5B Q2) | Moderate Buy | Rev ~50% YoY, refining recovery, $10B buyback authorized |
| A | 17 | +23.1% | Stable ($439M Q3, 96% conversion) | Buy (41% SB, 47% B, 12% H, 0 Sell) | Rev +8.1% YoY |
| META | 18 | +38.8% | Strong but capex-driven quarterly dip ($14.8B→$1.75B) | B+ (FMP letter grade) | Rev +22% YoY |
| TMO | 19 | +29.7% | Improving ($7.32B TTM, +18.6% YoY) | Buy (24 B, 4 H, 1 Sell, not meaningful) | Rev +10.5% YoY |
| CPAY | 20 | +18.4% | Improving ($1.4B Q2, +30.2% YoY) | Buy (8% SB, 67% B, 25% H, 0 Sell) | Rev +21% YoY |
| WST | 21 | +3.3% | Improving (+27% YoY) | Unanimous (15 B, 2 H, 0 Sell) | Rev +13.8% YoY. Thinnest momentum margin of the list — watch |
| DXCM | 22 | +22.9% | Improving ($1.4B TTM) | Moderate Buy (21 B, 2 SB, 2 H, 1 Sell) | Rev +11-13% guide |
| MET | 23 | +10.4% | Normalizing ($15.56B TTM) | Buy (8 SB, 4 B, 5 H, 1 Sell, ~5.6% not meaningful) | Rev +11% YoY |
| INCY | 24 | +11.3% | Stable ($1.89B TTM) | Hold-heavy (10 SB, 2 B, 15 H, 1 SS, not meaningful) | Rev +38% YoY |

**Sector-concentration cap:** Information Technology is the largest single
GICS grouping at 9 of 24 (37.5% — CRWD, DELL, AMD, PANW, HPE, P, ZBRA, DDOG,
WDAY), right at the ~40% cap — **momentum ranked eight more IT names (NTAP,
PLTR, CRM, NOW, ANET, MSFT, FFIV, AAPL) inside what would otherwise be the
top 24, but all were held out by the cap and moved to sector-capped
alternates below.** Health Care is the next-largest grouping at 8 of 24
(33.3% — VEEV, IQV, RVTY, A, TMO, WST, DXCM, INCY), under its own cap. The
semis + AI-hardware cluster specifically (DELL, AMD, HPE) is only 3 of 24
(12.5%), well under the ~40% cap — the cluster's usual members (MRVL, INTC,
NTAP, STX, MU) either failed the momentum gate this week or were held out
by the broader IT sector cap. Other groupings: Energy 3 (MPC, VLO, PSX),
Financials 3 (HOOD, CPAY, MET), Communication Services 1 (META) — 5
distinct GICS sectors.

**Sector-capped alternates** (passed momentum + fundamentals, held out only
by the Information Technology sector cap): NTAP (Hold/Moderate Buy, 6 SB/2
B/12 H/0 Sell, FCF contracted this qtr -35% YoY on inventory build — same
headwinds framing kept it on prior weeks' lists, rev +29.9%), PLTR (B+ FMP
rating, FCF $764M→$1.2B growing, rev +56%), CRM (Buy 34/34/26/5, FCF +81%
YoY $15.2B TTM record, rev +11%), NOW (Strong Buy 35 SB/10 B/2 H/1 Sell/1 SS
of 49, FCF $4.571B TTM +20.1% YoY, rev +24%), ANET (Strong Buy 56/44/0/0,
FCF improving $5.2B TTM +15.7%, rev +37.7%), MSFT (A- FMP rating, FCF
strong and growing to $19.6B, rev +17.8%), FFIV (Hold 5 B/5 H/1 Sell of 11,
FCF stable ~$1.0B TTM, rev +11%), AAPL (B FMP rating, FCF very strong
$26-52B/qtr, rev +6.4%). All 8 would otherwise have ranked inside the top
24 on momentum alone.

**Other cut-line alternates** (below the top-24 cut on momentum ranking,
sector not at cap, fundamentals otherwise clean): GDDY (Hold, ~5.6% Sell
not meaningful, FCF $1.73B TTM +17% CAGR), EL (Hold, ~8% Sell not
meaningful, FCF +96.4% YoY), NEM (unanimous, FCF surging $5.3B YTD), GRMN
(Moderate Buy/Hold, 0 Sell, FCF improving $1.60B TTM), MTD (Hold, ~7.7%
Sell not meaningful, FCF modestly improving), MRK (Buy, 0 Sell, FCF
improving $16.1B TTM), FCX (Moderate Buy, 0 Sell, FCF improving $2.31B
TTM), NVDA (A- FMP rating, FCF very strong, rev +65%), VTRS (Buy, 0 Sell,
FCF stabilizing), IFF (unanimous, FCF improving $540M TTM), DHR (Buy, 0
Sell, FCF stable $5.5B TTM), DGX (Moderate Buy, minimal Sell, FCF improving
$459M Q2), LLY (Strong Buy, negligible Sell, FCF explosively improving
$18.19B TTM), V (Buy, no meaningful Sell, FCF improving $21.2B TTM).

**Failed fundamentals this week (momentum passed, FCF/growth/rating did
not):**
- **MRNA** — real momentum (again the #1 momentum score in the full
  universe, and this week's flagged +177.0% single-day move on 08-19 was
  independently confirmed real via a 22.9x volume spike) but FCF negative
  in 2 of the last 3 quarters and a C- FMP rating — fails both FCF and
  rating, same treatment as every prior week.
- **ILMN** — meaningful ~19% combined Sell/Strong-Sell lean (3 Sell + 1
  Strong Sell of 21).
- **FTNT** — Hold with a meaningful 13.9% Sell lean (5 of 36), same
  "priced-for-perfection" concern flagged in prior weeks, unresolved.
- **CRL** — FCF trend reversed to explicitly declining this week ($370.6M
  TTM, capex-strained) after being called "improving" as recently as
  09-18, plus continued revenue contraction (-2.7% YoY) — a genuine
  week-over-week deterioration.
- **HPQ** — Hold with a severe 31% combined Sell/Strong-Sell lean (5 of
  16).
- **SWKS** — revenue declining -3.1% YoY and FCF deteriorated into a
  non-GAAP deficit this quarter, pending Qorvo-merger overhang — fails on
  growth and cash generation, not just rating.
- **BBY** — Hold with a meaningful 12% combined Sell/Strong-Sell lean.
- **IT (Gartner)** — FCF declining -14.73% YoY, Hold with a meaningful
  13.3% Sell lean, same basis as prior weeks.
- **WAT** — FCF down 43.5% YoY, M&A-integration-distorted (Becton Dickinson
  Biosciences deal) — same exclusion basis used against this name in the
  09-11 review; the underlying cause is understood but the decline still
  fails the FCF gate.
- **TGT** — revenue declining, FCF volatile with a negative quarter —
  consistent with prior weeks' exclusion.
- **ABBV** — EPS declining in both trailing periods despite modest revenue
  growth, weak ROE score, C+ FMP rating.
- **PFG** — meaningful ~16.7% combined Sell/Strong-Sell lean (2 of 12),
  Hold consensus.
- **SMCI** — meaningful 16% Sell lean (governance concerns, auditor
  resignation) and FCF extremely volatile with multi-billion-dollar
  quarterly deficits despite explosive revenue growth.
- **SOLV** — meaningful ~13% combined Sell/Strong-Sell lean, post-spinoff
  margin-normalization concerns.

**Not confirmed / insufficient data this week:** none in the final
tally — the two citations-only Gemini failures (see above) were resolved
by progressively smaller resubmits before this table was finalized, so
every shortlisted name got a real pass/fail rather than a data-unavailable
call.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| RIGL | Biotech | Positive (Q2 record rev $78.7M beat, FY26 guide raised) | Hold-to-Buy, consensus not Sell | VEPPANU commercial launch resolved 08-13 | Resolved | Not a single near-dated binary -> standard 7.5% cap | **Held position**, +15.3% unrealized. Momentum clean (+25.0pp 3M, +65.4pp 6M rel., above both MAs). Below the +25% satellite tighten threshold |
| PLPC | Industrials | Positive (Q2 rev +25% YoY, record; EPS beat) | Buy (Freedom Broker upgrade Hold->Buy, $480 PT) | Delta Star acquisition integration; grid-capex super-cycle | Resolved (Q2 print) | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+1.7pp 3M, +38.6pp 6M rel., above both MAs — thinnest 3M margin on the list, watch). Flagged 30.0% move (07-30) — reverified real |
| SHIP | Industrials | Positive (Q2 rev +49% YoY) | Strong Buy | Dry-bulk Capesize rate strength; 09-25 dividend ex-date (today) | Ex-date today, not binary-regulatory | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+16.3pp 3M, +18.7pp 6M rel., above both MAs) |
| ALNT | Industrials | Positive (Q2 rev +10.1% YoY, NI +85% YoY) | Buy (5 Buy, 1 Hold, 0 Sell) | STAN program restructuring execution; grid/aerospace-defense demand | Resolved (Q2 print) | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+5.6pp 3M, +53.7pp 6M rel., above both MAs) |
| FEIM | Industrials | Positive (Q1 FY27 rev +69.8% YoY, NI +565% YoY) | Moderate Buy (2 Buy, 2 Hold, 0 Sell) | Record $129M backlog, 1.76x book-to-bill; lunar-PNT/Assured-PNT defense contract wins | Resolved (09-10 print); backlog-driven | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+30.6pp 3M, +63.2pp 6M rel., above both MAs). Flagged 42.4% move (09-11) — reverified real |
| TH | Industrials | Guidance raised (FY revenue guide to $435-445M) | Moderate Buy (1 SB, 3 B, 1 H, 1 Sell of 6) | New multi-year hyperscaler workforce-housing contract (~$250M through 2030), West Texas | Signed/resolved, not a near-dated binary | Not a single near-dated binary -> standard 7.5% cap | **New.** Momentum clean (+1.8pp 3M, +105.0pp 6M rel., above both MAs). Flagged 36.4% move (04-01) — verified real via 16.6x volume spike. Market cap $2.05B |
| XNCR | Biotech | Positive (Q2 rev $51.2M, beat estimates by ~171%, +17.4% YoY) | Moderate Buy (median PT $31.12, ~25% implied upside) | ESMO 2026 Phase 1 data presentation (XmAb819, renal cell carcinoma); $105M Alexion royalty settlement already banked | Near-term (ESMO 2026 congress) but Phase 1 data at a profitable, commercial-stage company — not a registrational/PDUFA-style binary | Not a single near-dated binary -> standard 7.5% cap | **New.** First biotech satellite entry since the 2-strike cooldown lifted today. Momentum clean (+57.5pp 3M, +75.8pp 6M rel., above both MAs). Market cap $1.76B |

**Dropped this week:**
- **CGEM** — real, negative catalyst development: CLN-978 clinical data
  release delayed from Q3 to December 2026, confirmed via WebSearch
  (GuruFocus, MarketBeat) — the stock fell ~22% on the news (2026-09-23,
  verified via Alpaca volume). Now fails the momentum gate outright (below
  its 50-day MA, 3M rel. -20.9%, 6M rel. -7.0%). This resolves the
  "unverified Q4 2026 milestone claims" flag carried in yesterday's
  3pm session note — the claims were not fabricated, the underlying
  catalyst genuinely deteriorated. Biotech sub-sector cooldown was not a
  factor here (lifted the same day this was evaluated).
- **GNK** — fails the momentum gate on a narrow 6-month-window miss (6M
  rel. -0.4%, essentially flat but negative; 3M rel. still positive at
  +8.3%, above both MAs) — the same "one window fails, momentum gate
  requires both" standard used to drop TWIN/DCO/SVRA/ZYME in recent weeks.
  No negative catalyst; a pure momentum-gate miss, re-check next refresh.

**Added this week:** TH (Target Hospitality, industrials) and XNCR (Xencor,
biotech) — XNCR is the first new biotech satellite name since the 2-strike
cooldown lifted today.

**Considered and dropped this week:**
- **WTTR (Select Water Solutions)** — real momentum and a real 12-year
  water-management mega-contract catalyst, but classified Energy (Oil &
  Gas Equipment & Services) by sector, not biotech or industrials — sector
  mismatch, excluded regardless of fundamentals.
- **LUNR (Intuitive Machines)** — real revenue growth (+309.8% YoY) and
  two real satellite-delivery catalysts, but fails the momentum gate
  outright (below the 200-day MA, 3M rel. -20.5pp, 6M rel. -40.4pp).
- **RDW (Redwire)** — passes momentum (+2.9pp 3M, +9.8pp 6M rel., above
  both MAs), cap ($2.78B), and sector fit, but analyst-rating sources
  conflict: one September count shows "Hold" with a meaningful ~18% Sell
  lean (2 of 11), another shows "Buy" — per the data-quality guard,
  treated as unconfirmed rather than picking the favorable read. Held off
  pending a cleaner rating signal at the next refresh.
- **MLR (Miller Industries)** — real revenue growth (+17.6% YoY) and a
  real defense-contract catalyst, but classified Consumer Cyclical (Auto
  Parts) by sector rather than industrials — sector-fit judgment call,
  excluded this week.
- **CPRX (Catalyst Pharmaceuticals)** — strong fundamentals (37% net
  margin, unanimous positive rating) but market cap $3.85B, above the $3B
  satellite ceiling.
- **DYN (Dyne Therapeutics)** — real Q1 2027 binary catalyst (ACHIEVE REC
  trial readout) but fails the momentum gate (below both MAs, 3M rel.
  -24.4pp, 6M rel. -29.8pp).
- **MESO (Mesoblast)** — real December 2026 FDA catalyst but fails the
  momentum gate (below both MAs, 6M rel. -17.9pp despite a positive 3M).
- **VCEL (Vericel)** — profitable and growing (+22.5% YoY) but fails the
  momentum gate (below its 50-day MA, 3M rel. -12.9pp).
- **VERA (Vera Therapeutics)** — real Q4 2026 BLA-filing catalyst but fails
  the momentum gate outright (below both MAs, 3M rel. -22.2pp, 6M rel.
  -33.8pp).
- **FATE (Fate Therapeutics)** — real momentum and growth story but market
  cap $274M, below the $300M satellite floor (same treatment as QTTB's
  07-12 exclusion at $213M).

**2-strike sub-sector cooldown status:** **Biotech LIFTED today
(2026-09-25)** after the OCUL (07-23) / MNKD (09-11) two-strike trigger —
XNCR is the first new biotech entry under the reopened window. Industrials
remains at 0 strikes, unaffected throughout.

### Week of 2026-09-18

Ninth weekly screen refresh (weekly-review workflow, run 2026-09-18 for the
market week ending Fri 2026-09-18 — fifth consecutive Friday on time). Full
503-name universe re-screened via fresh Alpaca bars (S&P 500 constituent list
sourced via direct `curl` against a GitHub-hosted dataset). Momentum
shortlist (top 58 by combined 3M/6M relative-return score, SNDK excluded —
see corporate-action note below) was validated by trying FMP first: its
free-tier `limit` parameter turned out to be capped at 5 (not the 8
`scripts/fmp.sh` defaults to) — passing `limit=5` explicitly got 3 names
through (AMD, INTC, MRNA) before the account's full daily quota hit a hard
`429`/"Limit Reach" wall for every remaining call, including a
1.2s-delayed retry round. Per the standing fallback, all remaining
fundamentals (55 tickers) were sourced from 6 parallel Gemini Deep Research
batches (~10 tickers/batch) instead — all 6 completed cleanly on the first
try (best fundamentals-batch reliability yet). The session's container
restarted mid-poll partway through this run, but all 6 batches had already
completed and their results, along with the rest of this session's working
files, survived on disk.

**FMP tooling note for next session:** the free-tier per-symbol `limit`
cap appears to be 5, not the 8 `scripts/fmp.sh` defaults to — pass an
explicit `5` (e.g. `fmp.sh cashflow SYM quarter 5`) to get real data before
the daily quota exhausts, rather than assuming every call will 402.

**Corporate-action guard:** SNDK still carries an implausible price level
($1,614.39, unchanged bar-series artifact) and now also fails the momentum
gate outright on a negative 3M relative return (-20.5pp) despite a strong
+98.9pp 6M — excluded regardless, see the History recheck below. Six
shortlisted names flagged a >20% single-day move within the 6M lookback
window this week (DELL 05-29 +32.8%, CRWD 08-27 +20.5%, NTAP 05-29 +22.4%,
ZBRA 08-04 +26.5% — all previously verified real in prior weeks' reviews;
MRVL 06-02 +32.5% and INTC 04-24 +23.6% are new this week, both isolated,
moderate-magnitude, earnings-season-dated moves with no stitching/spinoff
signature — treated as real per the guard, not excluded).

**Two-strike sub-sector cooldown for biotech remains ACTIVE (through
2026-09-25):** unchanged since 09-11 (OCUL 07-23, MNKD 09-11). Per STEP 7e,
no biotech candidates were sourced or screened this week — the satellite
Gemini search this week was scoped to industrials only from the outset.
Existing held/listed biotech names (RIGL, CGEM) are unaffected. Industrials
remains at 0 strikes.

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| DELL | 1 | +37.4% | Rapidly improving (FY26 $8.6B, +357.6% YoY) | Buy (29% SB, 48% B, 24% H, 0 Sell) | Rev +57.7%, record AI-server orders. Flagged 32.8% move (05-29) — verified real, prior weeks |
| HPE | 2 | +23.7% | Strengthening (Q3 FY26 record $958M, FY26 guide >=$3.5B) | Moderate Buy/Buy (~59% SB, 6% B, 35% H, 0 Sell) | Rev +34%, AI-networking synergies |
| AMD | 3 | +3.4% | Sharply expanding ($8.4B TTM, +107.8% YoY) | Strong Buy (45% SB, 39% B, 16% H, 0 Sell) | Rev +50.1%, Data Center +107% YoY |
| CRWD | 4 | +41.0% | Highly positive ($377.4M Q2 record, TTM ~$1.6B) | Buy (42% SB, 42% B, 16% H, 0 Sell) | Rev +26%, ARR momentum. Flagged 20.5% move (08-27) — verified real, prior weeks |
| MRVL | 5 | -19.8% | Stable/improving ($1.72B TTM, +12.6% YoY) | Buy (48% SB, 38% B, 14% H, 0 Sell) | Rev +37%, custom-silicon data-center demand. Flagged 32.5% move (06-02) — isolated earnings-reaction move, no artifact pattern, treated as real |
| PANW | 6 | +30.0% | Steadily growing ($4.1B FY26, +18.6% YoY) | Moderate Buy (74% SB, 6% B, 20% H, 0 Sell) | Rev +34% YoY |
| MPC | 7 | +69.6% | Robust TTM ($12.9B) but Q1 2026 sequential dip to $208M on margin compression | Moderate Buy (23% SB, 54% B, 23% H, 0 Sell) | Rev +53.5%, refining crack-spread windfall. Near-term FCF volatility flag, not a trend break |
| VLO | 8 | +69.1% | Structurally improving ($10.12B TTM, $5.23B Q2) | Moderate Buy (24% SB, 35% B, 35% H, 6% Sell minor) | Rev +48.8% |
| CRL | 9 | +51.6% | Improving ($149M Q2, recovery from -$15M Q1; TTM $370.6M) | Buy (9 SB, 4 B, 2 H, 1 Sell) | Rev -2.7% (divestiture-driven), EPS +47% seq |
| HUM | 10 | +3.3% | Surging (+58.5% YoY Q2 to $1.83B, TTM ~$1.3B) | Hold-leaning-Buy (15 B, 48 H, 4 Sell minor) | Rev +0.72% weak, EPS +21.4% |
| INTC | 11 | -13.1% | Volatile/improving (Q2 $4.4B from -$2.5B Q1, TTM $2.8B; heavy capex) | Hold (1 SB, 19 B, 28 H, 3 Sell minor) | Rev +25.2%. Flagged 23.6% move (04-24) — isolated earnings-reaction move, treated as real |
| PSX | 12 | +61.1% | Accelerating ($6.4B LTM, +329.7% YoY) | Moderate Buy (13 B, 6 H, 2 Sell ~10%) | Rev +48.8%, refining recovery |
| RVTY | 13 | +47.1% | Stable ($181M Q2, TTM $558.1M) | Hold (6 SB, 12 H, 0 Sell) | Rev -1.3% (organic +3% ex-divestiture), EPS +19.5% |
| NTAP | 14 | +24.3% | Headwinds (component-cost/inventory-driven margin compression) | Hold (1 SB, 6 B, 10 H, 0 Sell) | Rev +29.9%. Flagged 22.4% move (05-29) — verified real, prior weeks. Same reinvestment-driven flag as DELL |
| IQV | 15 | +55.0% | Improving ($360M Q2, +23% YoY) | Moderate/Strong Buy (1 SB, 13 B, 3 H, 0 Sell) | Rev +8.7%, record $34.2B backlog |
| ZBRA | 16 | +46.4% | Stabilizing | Moderate Buy (9 B, 3 H, 0 Sell) | Organic growth all regions. Flagged 26.5% move (08-04) — verified real, prior weeks |
| VEEV | 17 | +67.4% | Accelerating ($1.64-1.66B TTM, +23.4% YoY) | Moderate Buy/Buy (19 B, 8-11 H, 1-2 Sell minor) | Rev +17.6%, Vault CRM |
| CNC | 18 | +7.7% | Reversal (+709% YoY to $8.74B TTM) | Hold (10 B, 9 H, 2 Sell minor) | Rev +9.9%, Medicaid margin improving |
| TMO | 19 | +39.7% | Improving ($7.32B TTM, +18.6% YoY) | Buy (22 B, 5 H, 1 Sell) | Rev +10.5% |
| NUE | 20 | +2.0% | Improving (Q2 rebound $829M, TTM $1.16B) | Buy (80% B, 20% H, 0 Sell) | Rev +23%, EPS +94.6%, record steel shipments |
| INCY | 21 | +26.0% | Stable ($1.18B TTM) | Moderate Buy (45% B, 55% H, 0 Sell) | Rev +38%, EPS +96% |
| WST | 22 | +10.4% | Stable ($436.9M TTM) | Strong Buy (88% B, 12% H, 0 Sell) | Rev +14%, EPS +19% |
| STT | 23 | +4.1% | Healthy ($7.22/share TTM) | Moderate Buy (10 SB, 2 B, 6 H, 0 Sell) | Rev +18%, NI +63% |
| CPAY | 24 | +11.5% | Robust ($1.30B TTM) | Strong Buy (12 SB, 2 B, 4 H, 0 Sell) | Rev +21.5%; NI dip is an isolated $100M FTC settlement charge, not operational |

**Sector-concentration cap:** semis + AI-hardware cluster (DELL, HPE, AMD,
MRVL, INTC, NTAP) is 6 of 24 names (25.0%), well under the ~40% cap.
Information Technology is the largest single GICS grouping at 9 of 24
(37.5% — DELL, HPE, AMD, CRWD, MRVL, PANW, INTC, NTAP, ZBRA), right at the
cap — **momentum ranked ten more IT names (WDAY, MU, DDOG, CRM, GEN, STX,
ANET, NOW, MSFT, PLTR) inside what would otherwise be the top 24, but all
were held out by the cap and moved to sector-capped alternates below**.
Health Care is likewise at its own 9-of-24 cap (37.5% — CRL, HUM, RVTY, IQV,
VEEV, CNC, TMO, INCY, WST), holding out WAT, A, MRK, DXCM, DGX the same way.
Other groupings: Energy 3 (MPC, VLO, PSX), Financials 2 (STT, CPAY),
Materials 1 (NUE) — 5 distinct GICS sectors.

**Sector-capped alternates** (passed momentum + fundamentals, held out only
by a sector cap, not a fundamentals fail): **Information Technology** —
WDAY (Hold, 20 B/18 H/2 Sell minor, rev +12.8%), MU (Strong Buy, 31-34 B/3-4
H/0 Sell, FCF $26.17B TTM +1291% YoY), DDOG (Buy, 39-40 B/2-4 H/1-2 Sell
minor, FCF +25.6% YoY), CRM (Moderate Buy, 32 B/14-15 H/3 Sell minor, FCF
+21.3% YoY), GEN (Hold, 20% B/80% H/0 Sell, FCF +26.3% YoY), STX (Buy, 91%
B/9% H/0 Sell, FCF +279.6% YoY), ANET (Strong Buy, 100% B/0 Sell, FCF +29.7%
YoY), NOW (Strong Buy, 88% B/6% H/6% Sell minor, FCF +20.5% YoY), MSFT
(Strong Buy, ~42 B/5 H/0 Sell, FCF $66.99B TTM), PLTR (Buy, 21 B/9 H/2 Sell
minor, FCF $1.22B Q2, explosive growth). **Health Care** — WAT (Buy, 17 B/7
H/0 Sell, FCF improving), A (Buy, 41% SB/47% B/12% H/0 Sell, FCF $1.15B TTM
stable), MRK (Moderate Buy, 17 SB/2 B/9 H/0 Sell, FCF $16.1B TTM recovering
— note the Sell lean that triggered 09-11's exclusion, 12.5%, reads as 0%
in this week's consolidated report; flagging the swing rather than silently
trusting either figure), DXCM (Buy, 55% SB/32% B/9% H/5% Sell minor, FCF
accelerating), DGX (Hold, 9% SB/27% B/64% H/0 Sell, FCF $910M stable). All
14 would otherwise have ranked inside the top 24 on momentum alone.

**Other cut-line alternates** (below the top-24 cut on momentum ranking,
sector not at cap, fundamentals otherwise clean): MET (Buy, 11 SB/1 B/7
H/0 Sell, FCF $23.51/share), HOOD (Moderate Buy, 2 SB/23 B/3 H/0 Sell, FCF
$696M TTM surging), ADP (Hold, 4 SB/13 H/1 Sell/1 SSell minor ~10.5%, FCF
$4.78B +8.7% YoY — same "not meaningful" treatment as 09-11).

**Failed fundamentals this week (momentum passed, FCF/growth/rating did
not):**
- **MRNA** — real momentum (still the #1 momentum score in the full
  universe) but FCF declining (-$1.2B TTM) and a Hold rating with a 28%
  combined Sell/Strong-Sell lean (21% Sell + 7% Strong Sell) — fails both
  FCF and rating, same treatment as every prior week.
- **HPQ** — Hold with a severe 41% combined Sell/Strong-Sell lean (33%
  Sell + 8% Strong Sell).
- **FTNT** — Hold with a meaningful 14% Sell lean (5 of 36), same
  "priced-for-perfection" concern flagged 09-11, unresolved.
- **SWKS** — revenue declining -3.1% YoY, Hold with a borderline Sell lean,
  pending Qorvo-merger debt overhang — fails on growth, not just rating.
- **BBY** — FCF trend flipped to declining (FY26 annual FCF -9.6% YoY)
  after being called "improving" as recently as 09-11 — a genuine
  week-over-week reversal in the underlying cash generation, not a data
  inconsistency.
- **SMCI** — FCF severely negative (-$6.97B TTM, -550% YoY) despite
  explosive revenue growth — fails FCF outright.
- **TECH (Bio-Techne)** — stalled 1% revenue growth, Hold pinned to the
  pending Merck KGaA acquisition price — same M&A-arb exclusion as every
  prior week.
- **FFIV** — Hold with a meaningful 14.3% Sell lean.
- **TGT** — Hold with a 10.5% Sell lean (4 of 38); FCF is actually
  recovering sharply (+51.4% YoY) this week, but the Sell lean and
  Hold-heavy consensus keep it excluded, consistent with prior weeks'
  caution on this name specifically.
- **IT (Gartner)** — FCF declining -14.73% YoY, Hold with a meaningful
  13.3% Sell lean.
- **APA** (currently exited, thesis-broken 09-08) — Hold with a
  meaningful 12.9% Sell lean (4 of 31) — confirms the exit was correctly
  called; still fails fresh this week.
- **FDS** — Hold/Reduce with a severe 31.6% Sell/Strong-Sell lean (6 of
  19) — the most consistently Sell-leaning name checked again this week.
- **BAX** — Hold with a meaningful 15.4% Sell lean (2 of 13).
- **GPC** — FCF trend declining (FY26 guide $550-700M, down from prior
  levels) on pricing-not-volume growth; net income -11% YoY.
- **GPN** — Hold with a "tangible... over 10% Sell lean" (3 of 29) per
  this week's own report language, tied to Worldpay-integration and
  travel-portfolio concerns — same basis as 09-11's exclusion.
- **TRV** — Hold with a Sell contingent this week's report itself
  characterizes as "meaningful" (3 of 33, ~9%), despite otherwise
  excellent FCF (accelerating to $11B TTM).

**Not confirmed / insufficient data this week:** none — FMP's daily quota
was exhausted almost immediately, but the 6 Gemini fundamentals batches
covering the full 58-name shortlist all completed without truncation, so
every shortlisted name got a clean pass/fail rather than a data-unavailable
call.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| RIGL | Biotech | Positive (Q2 record rev $78.7M beat, FY26 guide raised) | Hold-to-Buy, consensus not Sell | VEPPANU commercial launch resolved 08-13 | Resolved | Not a single near-dated binary -> standard 7.5% cap | **Held position**, +11.5% unrealized. Momentum clean (+34.5pp 3M, +64.9pp 6M rel., above both MAs). Still well below the +25% satellite tighten threshold |
| CGEM | Biotech | Growth is a judgment call — pre-revenue, same treatment as prior weeks | Strong Buy/Moderate Buy | zipalertinib NDA FDA-accepted, target action Feb 27, 2027 (confirmed, not imminent) | Not inside the 5-day window | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+45.0pp 3M, +47.4pp 6M rel., above both MAs). **Biotech sub-sector remains under the 2-strike cooldown (through 2026-09-25) — cannot be newly entered until it lifts.** |
| PLPC | Industrials | Positive (Q2 rev +25% YoY, record; EPS beat) | Strong Buy | Delta Star acquisition integration; $1.4T grid-capex super-cycle | Resolved (Q2 print) | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+10.5pp 3M, +45.9pp 6M rel., above both MAs). Flagged 30.0% move (07-30) — verified real, prior weeks |
| SHIP | Industrials | Positive (Q2 rev +49% YoY) | Strong Buy | Dry-bulk Capesize rate strength; dividend ex-date 09-25 | Ex-date 09-25 (not binary-regulatory) | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+20.7pp 3M, +31.2pp 6M rel., above both MAs) |
| GNK | Industrials | Positive (Q2 voyage revenue +68.5% YoY) | Moderate Buy | Q3 dividend declaration, >$1.00/share guided | Expected declaration ~early Nov 2026 | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+17.5pp 3M, +8.1pp 6M rel., above both MAs) |
| ALNT | Industrials | Positive (Q2 rev +10.1% YoY, NI +85% YoY, gross margin 34.9%) | Buy (5 Buy, 1 Hold, 0 Sell) | Q2 earnings beat; STAN program restructuring execution; grid/aerospace-defense demand | Resolved (Q2 print) | Not a single near-dated binary -> standard 7.5% cap | **New.** Momentum clean (+2.9pp 3M, +46.5pp 6M rel., above both MAs) |
| FEIM | Industrials | Positive (Q1 FY27 rev +69.8% YoY, NI +565% YoY) | Moderate Buy (2 Buy, 2 Hold, 0 Sell) | Q1 FY27 earnings beat (09-10); record $129M backlog, 1.76x book-to-bill; new lunar-PNT and Assured-PNT defense contract wins | Resolved (09-10 print); backlog-driven, not a single near-dated binary | Not a single near-dated binary -> standard 7.5% cap | **New.** Momentum clean (+16.4pp 3M, +81.9pp 6M rel., above both MAs). Flagged 42.4% move (09-11) — verified real, the Sept 10 earnings-beat reaction |

**Dropped this week:** none — RIGL, CGEM, PLPC, SHIP, GNK all re-confirmed
clean on fresh momentum this week; no positions stopped out or exited.

**Added this week:** ALNT (Allient) and FEIM (Frequency Electronics), both
sourced from this week's industrials-only Gemini candidate search (biotech
excluded outright per the active cooldown) and confirmed on momentum,
growth, rating, and a dated catalyst.

**Considered and skipped this week (biotech cooldown — STEP 7e):** none
sourced — this week's satellite Gemini query was scoped to industrials only
from the outset, since the cooldown was already known to be active going
in; no research spend was made on biotech candidates.

**Considered and dropped this week (industrials — fail momentum):**
- **WLDN (Willdan)** — real Q2 beat and KCS data-center-power acquisition
  catalyst, but fails the momentum gate (below the 200-day MA, -16.6pp 3M
  relative return).
- **BBCP (Concrete Pumping Holdings)** — real Q3 beat, new 5.6% dividend
  initiation, and data-center-driven demand, but fails the momentum gate
  (below the 50-day MA, -13.7pp 3M relative return).
- **DCO (Ducommun)** — real PAC-3 missile-defense contract award and
  record backlog, but fails the momentum gate (below the 50-day MA, -1.0pp
  3M relative return, essentially flat).
- **KFRC (Kforce)** — real Q2 beat and tech-consulting pivot, positive
  relative returns on both windows (+7.5pp 3M, +84.5pp 6M), but still fails
  the momentum gate on the MA-position leg (below the 50-day MA) — a
  reminder that a positive relative return alone doesn't clear the gate.
- **GRC (Gorman-Rupp)** — real data-center-cooling-pump demand story, but
  fails the momentum gate (below the 50-day MA, -19.8pp 3M relative
  return).

**2-strike sub-sector cooldown status (unchanged since 09-11):** **Biotech
remains at strike 2/2 — cooldown ACTIVE through 2026-09-25** (OCUL
2026-07-23, MNKD 2026-09-11). Industrials remains at 0 strikes, unaffected.

### Week of 2026-09-11

Eighth weekly screen refresh (weekly-review workflow, run 2026-09-11 for the
market week ending Fri 2026-09-11 — fourth consecutive Friday on time). Full
503-name universe re-screened via fresh Alpaca bars (S&P 500 constituent list
sourced via direct `curl` against a GitHub-hosted dataset, bypassing WebFetch
summarization risk entirely). Momentum shortlist (top 55 by combined 3M/6M
relative-return score) was validated via 6 parallel Gemini Deep Research
batches (~9 tickers/batch) plus a further parallel resubmit round for one
batch that came back truncated; FMP 402'd/errored on cashflow/rating for 47
of 55 shortlisted names (only MRNA, AMD, HOOD, TGT, MSFT, BAC, JPM, AAPL
returned usable data) — the rest came from Gemini, as usual.

**Gemini reliability was clean for 6 of 7 initial submissions this week** (5
core-fundamentals batches plus the satellite candidate-sourcing query all
completed on the first try, no truncation) — the best first-pass completion
rate since 08-28. One batch (RVTY, APA, MET, IVZ, EXPD, LITE, INCY, TMO,
MRK) came back containing only its citation list with zero body text — a
new variant of the truncation failure mode (previously "truncated mid-
paragraph," this time "citations only, no paragraphs at all"). Per the
data-quality guard, nothing was taken from that empty report: a same-query
resubmit ran 20+ minutes and then failed outright (`curl: 500`); a second
resubmit split into two smaller sub-batches (5 tickers + 4 tickers)
succeeded cleanly on the first try. Every figure below traces to a
completed, non-empty report.

**Two-strike sub-sector cooldown now ACTIVE for biotech (updated
2026-09-11):** MNKD's mechanical stop-out today is the second consecutive
biotech satellite loss (after OCUL, 2026-07-23), triggering
TRADING-STRATEGY.md's 2-strike rule — **no new satellite biotech entries
until 2026-09-25.** Per STEP 7e, this week's biotech candidate sourcing
(Xeris/XERS, Ocular/OCUL, Cue/CUE, Zentalis/ZNTL, Capricor/CAPR,
Fate/FATE, Savara/SVRA, Anavex/AVXL — all proposed by this week's Gemini
satellite search) was **not screened for new entries** — the cooldown
applies regardless of how clean any of these candidates' momentum/catalyst
profile looks. Existing held/listed biotech names (RIGL, CGEM) are
unaffected — the cooldown blocks new positions, not maintaining ones
already screened and open. Industrials sub-sector remains at 0 strikes.

#### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| DELL | 1 | +32.5% | Declining this quarter (-47% QoQ) — deliberate AI-server-backlog inventory build, not demand-driven; TTM still $9.4B | Moderate Buy (1 SB, 26 B, 9 H, 0 Sell) | Rev +57.7%. Same reinvestment-driven FCF-decline flag as prior weeks |
| HPE | 2 | +16.9% | Improving (Q3 FY26 record $958M, TTM ~$4.2B) | Strong Buy (10 SB, 2 B, 5 H, 0 Sell) | Rev +33.7%, AI/networking demand |
| HUM | 3 | +5.5% | Improving (Q2 FCF margin 4.5%, TTM $1.9B) | Hold, minor 6% Strong Sell lean (not meaningful) | Rev +26.2%, Medicare Advantage growth |
| MU | 4 | +5.1% | Massively improving (Q3 FY26 $18.3B, AI memory supercycle) | Strong Buy (17 SB, 7 B, 2 H, 0 Sell) | Rev +345.7% |
| STX | 5 | +1.2% | Improving (Q4 FY26 $1.12B, FY26 total $3.1B) | Buy (43% SB, 48% B, 10% H, 0 Sell) | Rev +48% |
| MPC | 6 | +44.6% | Improving/elevated (Q2 $9.14B, TTM $12.9B) | Strong Buy (7 SB, 2 B, 4 H, 0 Sell) | Rev +55%, refining crack-spread windfall |
| ZBRA | 7 | +54.2% | Improving ($361M H1, TTM $904M) | Buy (11 B, 5 H, 0 Sell) | Rev +20.4%, industrial/semis demand recovery |
| CRWD | 8 | +24.5% | Improving ($377M Q2, TTM $1.5B, 26% margin) | Moderate Buy, minor 4% Sell (2 SS of 50+) | Rev +25%, net new ARR +51%. Flagged 20.5% move (08-27) — verified real, Q2 beat/raise |
| VLO | 9 | +44.9% | Improving/elevated (Q2 adj. opcf $4.49B) | Moderate Buy, minor 5% Sell (1 SS of 19) | Rev +48.8%, tight distillate markets |
| CRL | 10 | +42.1% | Improving (Q2 $148.6M, TTM $370.6M, guide raised $400-420M) | Buy, 1 Sell of 16 (~6%) | Rev organic +0.1% (first positive since Q3'23), 1.19x book-to-bill |
| NTAP | 11 | +9.8% | Declining this quarter (-35% YoY) — deliberate NAND/DRAM inventory build, not demand-driven; AFA sales record $1.3B | Hold, 0 Sell | Rev +30%. Same reinvestment-driven FCF-decline flag as DELL |
| VEEV | 12 | +54.9% | Stable (implied; $6B+ cash reserve) | Buy, 1 Sell of 28 (~3.5%) | Rev +16-18%, Vault CRM transition |
| PSX | 13 | +37.8% | Rapidly improving (Q2 $6.5B, TTM $6.4B +329.7% YoY) | Buy, 1 Sell of 19 (~5%) | Rev +55%, $10B buyback authorized |
| IQV | 14 | +36.8% | Improving (Q2 $360M, +23.3% YoY) | Strong Buy, 0 Sell | Rev +8.7%, record $34.2B backlog |
| HOOD | 15 | +26.8% | Improving ($706M Q2, off 2 prior negative quarters) | Buy, no meaningful Sell | Rev +51.6% |
| STT | 16 | +13.8% | Improving on trailing basis (TTM $2.0B; Q2 -$3.0B but +65.7% YoY improvement) | Buy, 1 Sell of 16 (~6%) | Rev +17.4% (record), banking-mechanics negative quarterly print, same treatment as prior weeks |
| WDAY | 17 | +30.2% | Improving structurally ($1.08B H1 FY27, TTM $2.8B +26.7%) | Moderate Buy, minor ~7% Sell lean (2 S + 1 SS of 43) | Rev +13%. Sell lean eased from 12% (08-28 exclusion) to ~7% this week — no longer meaningful |
| CRM | 18 | +37.7% | Rapidly accelerating ($1.1B Q2, +81% YoY) | Moderate Buy, minor ~3.5% Sell (2 of 56) | Rev +11%, Agentforce AI monetization |
| GPC | 19 | +31.8% | Improving/seasonal ($259M H1, recovered from Q1 deficit) | Moderate Buy, 0 Sell | Rev +6%, planned 2027 auto/industrial separation |
| BBY | 20 | +12.0% | Improving ($1.3B H1 opcf vs $783M PY) | Hold, minor ~3.8% Sell (1 of 26) | Rev +3.6% |
| ABNB | 21 | +25.4% | Improving (+30% YoY Q2, TTM $4.565B) | Moderate Buy, notable ~6.7% Strong Sell (2 of 30) | Rev +17% |
| BNY | 22 | +11.9% | Favorable/expanding (record Q2 revenue) | Moderate Buy, 0 Sell | Rev +13% |
| RVTY | 23 | +14.9% | Robust/stable (Q2 $183.8M, 117% NI conversion) | Hold, 0 Sell (4 B, 14 H) | Rev +1.4% (organic +3%) |
| MET | 24 | +7.9% | Highly durable/improving (TTM $17.09B; target raised to $25B+) | Buy, 0 Sell | Rev (PFO) +7% |

**Sector-concentration cap:** semis + AI-hardware cluster (DELL, HPE, MU,
STX, NTAP) is 5 of 24 names (20.8%), well under the ~40% cap. Information
Technology is the largest single GICS grouping at 9 of 24 (37.5% — DELL,
HPE, MU, STX, ZBRA, CRWD, NTAP, WDAY, CRM) — **momentum ranked two more IT
names (GEN, ANET) inside the top 24, but both were held out by the 40% cap
and moved to sector-capped alternates below**, since IT was already at 9/24
before them. Other groupings: Health Care 5 (HUM, CRL, VEEV, IQV, RVTY),
Financials 4 (HOOD, STT, BNY, MET), Energy 3 (MPC, VLO, PSX), Consumer
Discretionary 3 (GPC, BBY, ABNB) — 5 distinct GICS sectors.

**Sector-capped alternates** (passed momentum + fundamentals, held out only
by the Information Technology sector cap, not a fundamentals fail): **GEN**
(Gen Digital — FCF robust, $430M Q1 FY27, Hold with 0 Sell lean, rev +6-11%)
and **ANET** (Arista Networks — FCF steeply accelerating, TTM $5.155B
+29.68% YoY, Strong Buy unanimous, rev +37.7%). Both would otherwise have
ranked inside the top 24 on momentum alone.

**Other cut-line alternates** (below the top-24 cut on momentum ranking,
fundamentals otherwise clean): IVZ (Hold, 0 Sell, FCF +32.7% YoY), LITE
(Buy, 1 Sell of 22 ~4.5%, FCF +1,842.6% YoY on AI optics demand — see
"Candidates Queued" note below), INCY (0 Sell, FCF +91.33%/share YoY), TMO
(Moderate Buy, minor ~7.6% Sell, FCF +18.6% YoY), MSFT (Strong Buy, FCF
positive/moderating), JPM (B- FMP rating, FCF volatile but bank-mechanics
normal), AAPL (B FMP rating, FCF $26-52B/quarter range), NOW (Strong Buy,
minor ~6% Sell, FCF +20.13% YoY), ADP (Hold, borderline ~11% Sell lean —
same as 09-04's explicit "not meaningful" call, kept as an alternate not a
fail), CPAY (Strong Buy, 0 Sell, FCF +7% yield), DXCM (Strong Buy, 0 Sell,
FCF +70.8% YoY).

**Failed fundamentals this week (momentum passed, FCF/growth/rating did
not):**
- **MRNA** — real momentum (+192.6pp 3M rel., confirmed real per prior
  weeks' Phase 3 melanoma-vaccine catalyst) but negative/volatile FCF
  (-$563M to -$880M range across 3 of last 4 quarters) and a weak C- rating
  — fails both FCF and rating, same treatment as every prior week.
- **HPQ** — Hold with a highly meaningful Sell lean (41%, 5 of 12).
- **TECH (Bio-Techne)** — stalled 1.3% revenue growth, Hold-heavy
  consensus — same poor technical-fit (M&A-arb-adjacent) exclusion as every
  prior week.
- **SWKS** — no explicit FCF figures provided amid a dividend suspension
  for deleveraging/buybacks ahead of the Qorvo merger, plus a revenue
  decline (-3.1% YoY) — insufficient FCF confirmation to pass, not a clean
  fail either; excluded pending clearer data.
- **GPN** — meaningful 10.3% Sell lean (3 of 29) on Middle East travel
  headwinds despite solid adjusted FCF.
- **AMP** — meaningful 13% Sell lean (Comerica advisor departures, Asset
  Management headwinds) despite FCF +20.36% YoY.
- **WAT** — TTM FCF down 57.37% YoY (M&A-distorted by the Becton Dickinson
  Biosciences acquisition) despite a sequential recovery.
- **NTRS** — negative FCF (-$90.3M Q2, -$384.9M H1) and a meaningful ~20%
  Sell lean.
- **CF** — meaningful ~18% Sell lean (4 of 22) on nitrogen-cycle/natural-gas
  cost skepticism.
- **APA** (currently exited) — meaningful 13% Sell lean (4 of 31) —
  confirms the 09-08 thesis-broken exit was correctly called; still fails
  fresh this week.
- **EXPD** — meaningful ~23% Sell lean (3 of 13) on doubts the AI-hyperscaler
  airfreight surge is durable — same exclusion basis as every prior week.
- **MRK** — Sell lean jumped from 0% (09-04 refresh) to a meaningful 12.5%
  (3 of 24) this week on Keytruda-patent-cliff and drug-pricing-reform
  concerns, despite FCF still strongly improving (+77% YoY Q2) — a genuine
  week-over-week deterioration, not a data inconsistency; dropped.
- **SOLV (Solventum)** — meaningful 12.5% Strong Sell lean on the gap
  between adjusted earnings and cash realization post-3M spinoff.

**Not confirmed / insufficient data this week (not a fundamentals fail,
not carried onto any list):**
- **SMCI** — no analyst rating breakdown available in this week's report
  (FCF/revenue both strong) — can't confirm the "not Sell/Strong Sell"
  criterion without a rating; excluded pending cleaner data.
- **BAC** — free cash flow highly volatile quarter-to-quarter (a
  -$211.8B print one quarter is a bank cash-flow-statement mechanics
  artifact, not a real signal) with no clear improving trend; excluded.
- **TGT** — mixed/negative revenue growth trend and volatile FCF — same
  real-deterioration basis the 09-04 refresh used to exclude it.
- **FDXF (FedEx Freight Holding), HONA (Honeywell Aerospace)** — both
  confirmed real, recently-spun-off companies via `fmp.sh profile`, but
  return zero/insufficient Alpaca bar history (too recent to compute a
  200-day MA) — flagged per the data-quality guard as data-unavailable,
  not screened, not excluded on merits.

#### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| RIGL | Biotech | Positive (Q2 record rev $78.7M beat, FY26 guide raised) | Hold-to-Buy, consensus not Sell | VEPPANU commercial launch resolved 08-13 | Resolved | Not a single near-dated binary -> standard 7.5% cap | **Held position**, +12.9% unrealized. Momentum clean (+48.5pp 3M, +61.5pp 6M rel., above both MAs). Continuing to approach the +25% satellite tighten threshold — watch |
| CGEM | Biotech | Growth is a judgment call — pre-revenue, same treatment as prior weeks | Strong Buy/Moderate Buy | zipalertinib NDA FDA-accepted, target action Feb 27, 2027 (confirmed, not imminent) | Not inside the 5-day window | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+69.8pp 3M, +34.7pp 6M rel., above both MAs). **Biotech sub-sector is under the 2-strike cooldown (through 2026-09-25) — CGEM screens clean but cannot be newly entered until the cooldown lifts.** |
| PLPC | Industrials | Positive (Q2 rev +25% YoY, record; EPS beat) | Strong Buy | Delta Star acquisition integration; $1.4T grid-capex super-cycle | Resolved (Q2 print) | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+10.3pp 3M, +39.1pp 6M rel., above both MAs) |
| SHIP | Industrials | Positive (Q2 rev +49% YoY) | Strong Buy | Dry-bulk Capesize rate strength; dividend ex-date 09-25 | Ex-date 09-25 (not binary-regulatory) | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+13.9pp 3M, +22.6pp 6M rel., above both MAs) |
| GNK | Industrials | Positive (Q2 voyage revenue +68.5% YoY) | Moderate Buy | Q3 dividend declaration, >$1.00/share guided | Expected declaration ~early Nov 2026 | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+9.4pp 3M, +15.1pp 6M rel., above both MAs) |

**Dropped this week:**
- **MNKD** — mechanically stopped out 2026-09-11 (15% GTC trailing stop,
  -6.50%). No thesis break, no adverse news — a real overnight/intraday
  drift through the trail. This is the second consecutive biotech loss
  (after OCUL, 07-23), triggering the 2-strike sub-sector cooldown (no new
  biotech satellite entries through 2026-09-25). Removed from the active
  list; the cooldown blocks re-entry regardless of any future momentum
  recovery until the cooldown lifts.
- **ZYME** — real momentum reversal: 6-month relative return turned
  negative (-6.9pp, vs. +7.1pp at the 09-04 refresh) even though ZYME
  remains above both 50-day and 200-day MAs and 3M relative return is still
  positive (+11.2pp). Consistent with the same "one window fails, momentum
  gate requires both" standard used to drop TWIN/DCO/SVRA in recent weeks.
  Ziihera milestone catalyst remains resolved (no thesis change); re-check
  if momentum recovers.

**Considered and skipped this week (biotech cooldown — STEP 7e, not
screened for new entries):** Xeris Biopharma (XERS), Ocular Therapeutix
(OCUL — also independently still excluded per its 07-23 stop-out history),
Cue Biopharma (CUE), Zentalis Pharma (ZNTL), Capricor Therapeutics (CAPR),
Fate Therapeutics (FATE), Savara (SVRA — also independently still failing
momentum, see History), Anavex Life Sciences (AVXL). None of these were
run through fundamentals/catalyst confirmation this week; the cooldown
alone is sufficient reason to exclude, so no research spend was made on
verifying them.

**Considered and dropped this week (industrials — fail momentum or
sector-fit):**
- **RCAT, LUNR, EOSE, RDW** — all sourced by this week's Gemini industrials
  search with real, well-documented catalysts (NDAA drone-ban tailwind,
  NASA NSN/CLPS contracts, Thorn Hill manufacturing consolidation, backlog
  conversion respectively) and confirmed Industrials/Aerospace-Defense or
  Electrical-Equipment sector fit via `fmp.sh profile` — but **all four
  fail the momentum gate badly** (well below both 50-day and 200-day MAs,
  -30pp to -49pp 3M relative return). Same "real catalyst, rejected price
  action" pattern as the 08-21 refresh's RCAT/EOSE/LUNR finding — a
  reversal hasn't materialized in three weeks of re-checking.
- **NSSC** — confirmed Industrials/Security & Protection Services,
  excellent fundamentals (33% operating margin, zero debt, real Nov 2026
  ISC East catalyst) but fails momentum (below both MAs, -3.7pp 3M rel.).
- **MLR (Miller Industries)** — `fmp.sh profile` classifies MLR as Consumer
  Cyclical/Auto Parts, not Industrials, despite the sourced report's
  "towing and recovery equipment" industrial framing — same
  structured-source-over-narrative judgment used on UMAC (08-21) and
  OUST/KRT/MLKN (09-04).
- **BLDE (Blade Air Mobility)** — real reported growth (+72.6% rev,
  +396% EBITDA) and in the $300M-$3B window, but returns no usable Alpaca
  bar history — flagged data-unavailable per the guard, not screened.

**2-strike sub-sector cooldown status (updated 2026-09-11):** **Biotech now
at strike 2/2 — cooldown ACTIVE through 2026-09-25** (OCUL 2026-07-23,
MNKD 2026-09-11, no intervening biotech close between them). No new
satellite biotech positions may be opened before that date regardless of
screen results. Industrials remains at 0 strikes, unaffected.

### Week of 2026-09-04

Seventh weekly screen refresh (weekly-review workflow, run 2026-09-04 for the
market week ending Fri 2026-09-04 — this refresh ran on schedule, the third
consecutive Friday on time). Full 503-name universe re-screened via fresh
Alpaca bars, computed in one long-running scan script (S&P 500 constituent
list sourced via direct `curl` against a GitHub-hosted dataset rather than
WebFetch's AI-summarization path — this bypasses the summarizer entirely, so
no invented-ticker risk this week; spot-checked several recent-looking
additions — CASY, FDXF, FERG, HONA, RDDT, VMRK — against the dataset's own
"Date added" column, all consistent with real, recent S&P 500 changes).
Momentum shortlist (top ~55 by combined 3M/6M relative-return score) was
validated via 6 parallel Gemini Deep Research batches (~9 tickers/batch) plus
individual gap-fill resubmits; FMP 402'd on cashflow/rating for 49 of 55
shortlisted names (only HOOD, MRNA, MSFT, PLTR, PYPL, TGT returned usable
data) — the rest came from Gemini, as usual.

**Gemini reliability was the worst yet this session.** Of 6 core-fundamentals
batches submitted, only 2 (batch5, batch6) returned complete on the first
try; batch1, batch2, batch3 all needed resubmits (batch3 needed two — the
first resubmit died mid-flight with repeated `400`/`500` errors after 25+
minutes, matching the failure mode first seen 2026-08-28), and a further
narrow gap-fill was needed for 5 tickers batch1 still missed (MRNA, DELL,
HUM, CRWD, ZBRA) and 3 tickers batch5 missed (PYPL, ADP, PLTR) after their
first pass. Per the data-quality guard, nothing below is sourced from a
truncated or error-terminated report — every figure traces to a completed
resubmit. **Two interactions never completed at all**: a 9-ticker core batch
(GPC, GEN, BBY, MET, BNY, EXPE, PAYX, ANET, GPN) and the satellite biotech
candidate-sourcing query both stayed `in_progress` (or repeatedly 500'd on
poll) for 50+ minutes across 3 submission attempts each — a new, more severe
failure mode than prior weeks' truncation/400s (an interaction that simply
never finishes). Both are logged as data-unavailable this week, not screened,
rather than guessed at — see the specific notes below. This cost roughly 50
minutes of session time beyond the already-heavy ~45 minutes spent on
resubmits, the longest fundamentals pass to date.

**A new, real fundamentals theme this week: three otherwise-clean momentum
names (DELL, NTAP, MRK) show FCF explicitly declining this quarter/TTM, not
just decelerating — each traced to a specific, deliberate reinvestment
decision (DELL: a $21B inventory build against a secured $95B AI-server
backlog; NTAP: a $176M NAND/DRAM inventory build plus near-doubled capex to
secure AI-infrastructure supply; MRK: accelerated M&A/R&D spend bridging the
2028 Keytruda patent cliff) rather than demand-side deterioration, with
ratings staying clean (0 Sell across all three) and revenue/backlog metrics
still strongly positive. Treated as a pass with an explicit flag rather than
an exclusion — the same judgment already applied to WDAY's calendar-driven
dip and STT's banking-mechanics-driven negative operating cash flow — but
this is worth watching closely at the next refresh for whether the FCF trend
actually reverses once the inventory/investment converts to revenue, versus
becoming a genuine multi-quarter pattern.

**Data-quality catch this week: GNK (Genco Shipping)'s Gemini-sourced
write-up described Diana Shipping's acquisition offer as "remaining on the
table" as a live M&A-floor catalyst — independent WebSearch found Diana
withdrew that offer on 2026-08-13, three weeks before this refresh, and Genco
issued a public "Following Withdrawal" open letter to shareholders the same
day.** The stale M&A claim is dropped from GNK's catalyst entirely; only the
independently-corroborated Q3 dividend-declaration catalyst is used (see
Satellite table). Caught by the same standing practice that has caught a
bad candidate or claim every week since 08-07 (SCPH/NVEE, TENX/EYPT, HEES,
now this).

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| DELL | 1 | +20.2% | Negative this quarter (-47% QoQ) — deliberate $21B inventory build against a secured $95B AI-server backlog, not demand-driven; op income +204% | Moderate Buy/Strong Buy (26 B, 1 SB, 9 H, 0 Sell) | Rev/backlog still strong. Flagged 32.8% move (05-29) — real, verified prior weeks. FCF-decline flag — watch for reversal as backlog ships |
| HUM | 2 | +14.1% | Stabilizing/improving (Q2 FCF margin 4.5%, up from Q1's 2.9%; FY25 was <1%) | Hold, no meaningful Sell (14 B, 15 H, 1 S of 30) | Rev +26.2% (Medicare Advantage growth). Real improvement vs. the guidance-cut-driven exclusion in prior weeks |
| MPC | 3 | +43.1% | Exponentially positive (Q2 FCF $9.1B) | Moderate Buy (12 B, 5 H, 0 Sell) | Rev +53.5%, refining crack-spread windfall, $2.8B returned to shareholders |
| CRWD | 4 | +17.5% | Highly positive/improving ($377.4M in quarter, $1.5B TTM) | Buy, virtually no Sell lean (1 of 50+) | Rev +26%, net new ARR +51%. Flagged 20.5% move (08-27) — Q2 beat/raised guidance, verified real |
| CRL | 5 | +55.8% | Positive/improving (Q2 FCF $149M, FY guide raised to $400-420M) | Moderate Buy (12 B, 3 H, 1 S of 16) | Rev organic +0.1% (first positive since Q3'23), 1.19x book-to-bill |
| VLO | 6 | +41.1% | Highly positive (Q2 FCF $1.39B) | Moderate Buy (10 B, 2 SB, 8 H, 1 S of 21) | Rev +58%, refining margin windfall |
| VEEV | 7 | +57.1% | Positive/improving (Q2 FCF $475.9M, TTM ~$1.7B, 48% margin) | Moderate Buy (19 B, 8 H, 1 S of 28) | Rev +18%, Vault CRM transition, Veeva Falcon AI launch |
| ZBRA | 8 | +43.5% | Positive/expanding (Q1 FCF $163M, FY guide >$900M) | Moderate Buy/Buy (9-12 B/SB, 3-4 H, 0 Sell) | Rev +20.4%, Elo Touch integration. Flagged 26.5% move (08-04) — real, verified prior weeks |
| IQV | 9 | +43.2% | Positive/improving (Q2 FCF $360M, +23.3% YoY) | Strong Buy (40% SB, 47% B, 13% H, 0 Sell) | Rev +8.7%, record $34.2B backlog, 1.22x book-to-bill |
| HOOD | 10 | +39.1% | Positive (Q2 FCF $696M) | Buy (36% SB, 50% B, 14% H, 1 isolated Sell) | Rev +32%, deposits >$2B, margin book +127% |
| PSX | 11 | +36.2% | Positive reversal (Q2 FCF $6.5B, from -$2.8B Q1) | Moderate Buy/Hold (13% SB, 40% B, 40% H, isolated 7% SSell) | Rev +53-55%, $10B buyback authorized |
| NTAP | 12 | +1.5% | Negative this quarter (-35% YoY) — $176M inventory build + near-doubled capex to secure AI-driven NAND/DRAM supply, not demand-driven; All-Flash Arrays +47% to record $1.3B | Hold, no Sell (69% H, 15% B, 15% SB, 0 Sell) | Rev +30%. Flagged 22.4% move (05-29) — real, verified prior weeks. Same FCF-decline flag as DELL |
| WDAY | 13 | +37.8% | Quarterly dip is a calendar/payroll-timing artifact (FY FCF $2.8B, positive) | Buy, no meaningful Sell (41% B, 19% SB, 34% H, 6% Sell) | Rev +12.8%, but subscription backlog growth decelerated to 8.0% (from 17.6%) — watch item |
| ABNB | 14 | +36.4% | Positive/improving (inferred; EPS +31% proj. vs. rev +15.64% proj.) | Buy, no meaningful Sell (35% B, 32% SB, 26% H, 6% Sell) | Rev +15.64% projected |
| STT | 15 | +17.0% | Operating cash flow negative (-$2.3B Q2) — standard banking-deposit mechanics, not deterioration; 10th consecutive quarter of positive operating leverage | Buy (29% SB, 36% B, 36% H, 0 Sell) | Rev +17.4%, EPS +68%, AUM $6.3T |
| CRM | 16 | +38.0% | Positive/improving (inferred from 11% share-count reduction via buybacks) | Strong Buy (67% SB, 4% B, 25% H, <4% Sell) | Rev +9.58%, earnings +20.33%, Agentforce pivot. Flagged 22.6% move (08-27) — Q2/FY earnings-driven, consistent with reporting timing |
| CNC | 17 | +6.4% | Positive/accelerating ($9.0B TTM per one source, $6.978B TTM per another, +367.69% CAGR) | Buy (9 SB/B, 9-11 H, 1-2 S, minor) | Rev +9.9%, HBR improved 340bps to 89.6% |
| RVTY | 18 | +25.4% | Positive/improving (FCF margin 24.8%, up from 17.0% YoY) | Hold, no Sell lean (3 B, 13 H, 0 Sell, valuation-driven) | Rev +7.2%, post-restructuring inflection point |
| DASH | 19 | +36.6% | Positive/accelerating ($1.83-2.13B TTM) | Buy (26 B, 9 H, 0 Sell) | Rev +37.66%, DashPass + new grocery verticals |
| INCY | 20 | +24.3% | Positive ($1.18B TTM) | Buy (12 SB/B, 15 H, 1 SSell, microscopic) | Rev +37.7% (JAKAFI/Opzelura uptake) |
| MRK | 21 | +24.6% | TTM CAGR -17.16% — deliberate M&A/R&D investment ahead of the 2028 Keytruda patent cliff, not decay; absolute FCF still $16.06B | Moderate Buy, no Sell (15 B, 8 H, 0 Sell) | Rev +5.1%. Same reinvestment-driven FCF-decline flag as DELL/NTAP |
| DXCM | 22 | +21.5% | Positive (H1 operating CF $794.8M) | Strong Buy, no Sell (22-24 of 22-29 SB) | Rev +13.1%, G7 CGM rollout margin expansion |
| ADP | 23 | +20.5% | Positive/expanding (FY FCF $4.776B, +8.7%) | Hold, no meaningful Sell (~10-11%) | Rev +6.8%. Widely described as "priced for perfection" |
| TRV | 24 | +25.4% | Positive (implied; net investment income +14%) | Hold | Rev strong (EPS +54% YoY), combined ratio 83.6% |

**Sector-concentration cap:** semis + AI-hardware cluster (DELL, NTAP) is 2 of
24 names (8.3%), well under the ~40% cap. Health Care is the largest single
GICS sector at 9 of 24 (37.5% — HUM, CRL, VEEV, IQV, CNC, RVTY, INCY, MRK,
DXCM), close to but not over the cap; it spans several distinct
sub-industries (managed care, CRO/life-sciences tools, pharma/biotech,
medtech), not one correlated cluster the way semis/AI-hardware is defined.
Other groupings: Information Technology 6 (DELL, CRWD, ZBRA, NTAP, WDAY,
CRM), Energy 3 (MPC, VLO, PSX), Financials 3 (HOOD, STT, TRV), Consumer
Discretionary 2 (ABNB, DASH), Industrials 1 (ADP) — 6 distinct GICS sectors.

**APA (currently held core position) drops off the list for a 2nd
consecutive week — this triggers TRADING-STRATEGY.md's thesis-broken exit
rule (off the watchlist two Fridays running) regardless of P&L.** Momentum
still clears (above both MAs), but this week's fresh fundamentals check
confirms the same deterioration flagged 08-28 has not reversed: Hold rating
with a still-meaningful Sell/Strong Sell lean (3-5 of 25-30 analysts,
~12-17%), on continued skepticism about reserve replacement (production
down YoY in the North Sea/Suriname, no Alaska exploration activity until
2027). **Flagging for the next trading session (Tue 09-08, after the Labor
Day holiday) to execute the exit** — this workflow does not place trades
itself.

**Failed fundamentals this week (momentum passed, FCF/growth/rating did
not):**
- **MRNA** — real momentum (Phase 3 melanoma-vaccine data, +177% single-day
  08-19, confirmed real in prior weeks) but deeply negative FCF (-$563M to
  -$1.2B TTM range) and a Hold rating with a meaningful Sell lean
  (~13-20%, 3-5 of 23-24) — fails both FCF and rating, same treatment every
  prior week.
- **HPQ** — Hold/Reduce with a highly meaningful Sell lean (33%, 5 of 15) —
  revenue +13% but net income -13% on margin compression, no pricing power
  in a commoditized PC market.
- **APA** — see thesis-broken callout above (currently held).
- **ALL** — FCF highly positive (+38.4% YoY Q2) but a meaningful Sell lean
  (20-25%, 4-5 of 19-20) on skepticism the underwriting-margin rebound is
  durable.
- **EXPD** — FCF positive but a meaningful Sell lean (4 Strong Sell) on
  doubts the AI-hyperscaler airfreight surge is cyclical, not durable —
  same exclusion basis as prior weeks.
- **PRU** — FCF positive but liquidity-risk concerns drive a meaningful
  Sell lean (4 Sell/Strong Sell).
- **PYPL** — weak revenue growth (+5%, notably below its historical pace),
  Hold with "notable Sells" flagged in this week's report — a technical-fit
  concern (checkout commoditization, "value trap" framing) consistent with
  prior weeks' cautious treatment, though this week's specific report was
  itself truncated (see data-quality note); treated as excluded pending a
  cleaner re-read next week rather than assumed clear.
- **TECH (Bio-Techne)** — Hold consensus is purely an M&A-arbitrage artifact
  (pinned near Merck KGaA's $73/share all-cash acquisition price, deal
  expected to close late 2026/early 2027) — same poor technical-fit
  exclusion as every prior week.
- **BAX** — FCF negative/declining (FY2025 -42.1%), forced a dividend cut
  (payout ratio hit 307% of earnings), S&P revised its outlook to negative —
  real distress, not a reinvestment story. Already exited (thesis-broken,
  08-31); stays excluded.
- **TGT** — FCF declining velocity (recent TTM -14.2%), Hold with 3 Sells of
  32 (~9%, explicitly described as "meaningful... undercurrent of
  skepticism"), plus recent insider selling and the dissolved Ulta
  partnership — real deterioration signals, not explained away by a
  one-time item.
- **FDS** — Hold/Reduce with a severe, structural Sell lean (6 of 14-18,
  ~33-43%) on AI-driven terminal-disruption fears — the most consistently
  Sell-leaning name checked again this week.

**Sector-capped alternates** (passed momentum + fundamentals, held out only
by the 24-name cut line, not a fundamentals fail): AMGN, IVZ, PLTR, TMO,
VRTX, LH, CPAY, WTW, SWK, AMP, MSFT — all confirmed positive-or-better FCF +
positive growth + not-meaningfully-Sell-leaning via this week's Gemini
batches (AMGN: FCF +84% YoY to $3.5B, rev +9.5-10%, minor 7-11% Sell, not
clearly meaningful; PLTR: FCF +103% YoY, rev +93%, Moderate Buy; TMO: TTM
FCF $7.318B +18.6%, rev +10%, Strong Buy 0 Sell; VRTX: TTM FCF $3.80B, rev
+12.5%, Strong Buy, 1 Strong Sell of 30; LH: TTM FCF $1.16B, rev +5.8%,
Strong Buy 0 Sell; CPAY: TTM FCF $1.60B, rev +21.5%, Buy 0 Sell; WTW: H1 FCF
+66% YoY, rev +9%, Buy 0 Sell; SWK: FCF improving from a prior deficit, rev
flat (0.0% — the one soft spot in this bench), Hold/Buy, 1 Sell of many;
AMP: TTM FCF $6.94B, rev +11.6%, Moderate Buy, 1 Strong Sell; MSFT: FCF
positive (moderating), rev +18%, Strong Buy 0 Sell).

**Not screened this week — Gemini infrastructure failure, not a fundamentals
finding:** GPC, GEN, BBY, MET, BNY, EXPE, PAYX, ANET, GPN — all ranked in
the momentum shortlist's lower half (ranks 28-36 of the ~55 shortlist),
their FCF/growth/rating batch was resubmitted 3 times and never completed
(stuck `in_progress` or repeatedly 500-erroring on poll for 50+ minutes total
across all three attempts) — per the data-quality guard, treated as
data-unavailable rather than assumed pass or fail, and not carried onto
either the active list or an alternates bench. None of these ranked high
enough to plausibly change the active-24 selection even had they cleared, so
this gap did not materially affect this week's list; worth a clean retry
next Friday.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| MNKD | Biotech | Positive (Q2 rev +43% YoY to $109.4M) | Strong Buy (consensus), historically polarized | FUROSCIX ReadyFlow PDUFA resolved 07-24 (approved); Wells Fargo Healthcare Conference 09-04 (IR event, not binary) | No firm binary date | Not a single near-dated binary -> standard 7.5% cap | **Held position**, +1.5-1.9% unrealized this week. **Momentum watch item**: now below both the 50-day and 200-day MA (first time since entry) — a real reversal, not yet a thesis break (catalyst remains resolved, no adverse news found this week) but worth a closer look next refresh |
| RIGL | Biotech | Positive (Q2 record rev $78.7M beat, FY26 guide raised) | Hold-to-Buy, consensus not Sell | VEPPANU commercial launch resolved 08-13 | Resolved | Not a single near-dated binary -> standard 7.5% cap | **Held position**, +16.3% unrealized. Momentum clean on both windows, above both MAs. Continuing to approach the +25% satellite tighten threshold — watch |
| CGEM | Biotech | Growth is a judgment call — pre-revenue, same treatment as prior weeks | Strong Buy/Moderate Buy | zipalertinib NDA FDA-accepted, target action Feb 27, 2027 (confirmed, not imminent) | Not inside the 5-day window | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+51.4pp 3M, +28.6pp 6M rel., above both MAs) |
| PLPC | Industrials | Positive (Q2 rev +25% YoY, record; EPS $4.49 vs. $2.41 est.) | Strong Buy | Delta Star acquisition integration; direct beneficiary of the $1.4T grid-capex super-cycle | Resolved (Q2 print) | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+2.2pp 3M, +44.2pp 6M rel., above both MAs). Flagged a 30.0% single-day move (07-30) — verified real (the Q2 earnings beat), not an artifact, per prior weeks |
| SHIP | Industrials | Positive (Q2 rev +49% YoY) | Strong Buy | Dry-bulk Capesize rate strength; dividend ex-date 09-25 | Ex-date 09-25 (not binary-regulatory) | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+17.9pp 3M, +16.1pp 6M rel., above both MAs) |
| ZYME | Biotech | Milestone-driven (not organic revenue — see note) | Highly favorable post-approval setup | Partner Jazz Pharmaceuticals' Ziihera FDA approval resolved 08-25, triggering a $250M milestone payment | Resolved 08-25 | Not a single near-dated binary going forward -> standard 7.5% cap | **Retained.** Momentum clean (+17.0pp 3M, +7.1pp 6M rel., above both MAs) |
| GNK | Industrials | Positive (Q2 voyage revenue +68.5% YoY to $136.4M; Adj. EBITDA +297%) | Moderate Buy | Q3 dividend declaration — management has guided >$1.00/share based on $28,587/day TCE fixtures already secured for 66% of Q3 days, plus a guided >$2.00/share cumulative Q3+Q4 dividend | Expected declaration ~early Nov 2026 (post-quarter) | Not a single near-dated binary -> standard 7.5% cap | **New.** Genco Shipping & Trading, $1.2B cap, Industrials/Marine Shipping confirmed via `fmp.sh profile`. Momentum clean (+11.2pp 3M, +4.3pp 6M rel., above both MAs). **Data-quality catch**: sourced report's M&A-floor claim (Diana Shipping's acquisition offer) is stale — Diana withdrew 08-13, independently confirmed via WebSearch — dropped from the catalyst rationale entirely, only the verified dividend catalyst is used |

**Dropped this week (both on a live momentum-gate reversal, not
fundamentals):**
- **TWIN** — now below its 50-day MA (was above both MAs last refresh) — a
  real price-action reversal, not a data issue. No adverse fundamental news
  found. Re-check if it recovers.
- **DCO** — now below its 50-day MA — same treatment, no adverse
  fundamental news, real government-contract backlog story intact per prior
  weeks, just a momentum-gate miss this week.

**Considered and dropped this week:**
- **UMAC, OUST, KRT, MLKN** — all sourced by this week's industrials
  candidate search with real, well-documented catalysts and strong growth,
  but **fail the sector-fit box on independent verification**: `fmp.sh
  profile` classifies UMAC as Technology/Hardware (not Industrials), OUST as
  Technology/Semiconductors, KRT as Consumer Cyclical/Packaging, and MLKN as
  Consumer Cyclical/Furnishings — none are Industrials by GICS
  classification despite narrative framing as defense/industrial names. Same
  judgment applied to UMAC in the 08-21 refresh (structured-source-over-
  narrative), extended to the other three this week.
- **RCAT, EOSE, LUNR** — confirmed Industrials/Aerospace-Defense or
  Electrical-Equipment by sector and within the market-cap window, with
  real, specific catalysts (Gauntlet II drone-contract finalization, a Q4
  manufacturing-scale milestone backed by a real Google/MN8 supply
  contract, and the IM-3 lunar-mission launch respectively) — but **all
  three fail the momentum gate badly** (well below both 50-day and 200-day
  MAs, deeply negative 3M/6M relative returns, -44 to -59pp range).
  Momentum/volume confirmation is required per STEP 7c, not just a
  fundamentals or catalyst pass — a real price-action rejection in each
  case.
- **QURE (uniQure)** — a real, dated-ish regulatory catalyst (FDA agreed the
  3-year Huntington's-disease gene-therapy data can support an accelerated-
  approval BLA, company plans to submit in Q3 2026) and clean momentum
  (above both MAs, +58pp 3M / +308pp 6M rel. return, though the massive
  05/06-17 +78% single-day move is a real, WebSearch-confirmed FDA-news
  reaction, not an artifact) — but the BLA has not actually been filed yet
  (no PDUFA date exists), and market cap ($3.09B) sits just outside the
  $300M-$3B window. Logged as a high-risk binary watch, not tradeable this
  week — revisit once the BLA is filed and a PDUFA date is set.
- **Biotech candidate sourcing failed entirely this week** — the Gemini
  query proposing fresh small-cap biotech candidates never completed after
  3 submission attempts and 50+ minutes of polling (see data-quality note
  above). A targeted WebSearch fallback (per CLAUDE.md's documented
  fallback path) surfaced only mega-cap-adjacent names outside the
  $300M-$3B window (MIRM $6.15B, SRRK $6.63B) or micro-caps well under the
  floor (INO $98.8M, TLSA $64.9M, MBRX $3.8M) — none qualify. No new
  biotech candidate cleared this week; satellite biotech coverage rests on
  the three retained names (MNKD, RIGL, CGEM, ZYME) only. Retry next Friday.
- **CUE, KURA, PHAT, ANAB, ACHV, SANA, VYGR, ENTA, TENX, EYPT, ORN, REPL,
  QTTB, KFRC, PTGX, TILE, BXC, JBI, FSTR, CVLG, OCUL, SVRA, CAPR, DAWN,
  ROC, ARDX, ARQT, HROW, ALT, LMB, CAPR, HEES, WLDN** — no fresh research
  run on these this week (biotech sourcing failed, see above); prior
  exclusion logic stands where not superseded.

**2-strike sub-sector cooldown status (updated 2026-09-04):** NONE active.
Biotech still at strike 1 of 2 (OCUL's 2026-07-23 stop-out) — no new biotech
loss this period (MNKD, RIGL held throughout, no exits). Industrials remains
at 0 strikes; GNK being newly added doesn't affect this tracker.

### Week of 2026-08-28

Sixth weekly screen refresh (weekly-review workflow, run 2026-08-28 for the
single market week ending Fri 2026-08-28 — this refresh ran on schedule,
the first on-time Friday refresh since 2026-07-12). Full ~503-name universe
re-screened via fresh Alpaca bars, computed in one long-running scan script
rather than per-ticker tool calls (S&P 500 constituent list sourced via
WebFetch from a GitHub-hosted dataset — direct Wikipedia access remains
blocked by this environment's egress policy; spot-checked several
WebFetch-summarized entries that looked like possible invented tickers
(HONA, PSKY, Q, FDXF, MRSH, VMRK) against `fmp.sh profile`, which confirmed
all six as real, correctly-named companies — the summarizer had not
invented them this time). FMP 402'd on cashflow/growth/rating for 54 of the
59-name shortlist (only MRNA, TGT, PYPL, HOOD, PLTR returned usable data) —
core fundamentals validation for the rest came from Gemini Deep Research,
batched ~9 tickers/query, run in parallel (6 batches + 1 satellite-candidate
query submitted together).

**Gemini truncation recurred three times this session** (batch4:
CNC/BAX/APA/ADP/RVTY/INCY/GEN/FFIV/GPC; the combined satellite-candidate
query's biotech half; and two interactions — batch4/batch6 on first
submission — that later started erroring `400 invalid_request` on poll
after running 25+ minutes, requiring a fresh resubmit). Per the data-quality
guard, no figures were taken from a truncated report — each was resubmitted
(batch4 as batch4b; a biotech-only resubmit; DASH/CRM/ABNB resubmitted
separately after the combined fundamentals batch3 covering FDS/PAYX/STT/
XYZ/HPQ/TECH also opened mid-document, missing those three). This adds
~35 minutes to the session but every fundamentals figure below traces to a
complete report.

**Data-quality catch this week:** **HEES (H&E Equipment Services)**, sourced
by this week's Gemini industrials-candidate search as a live small-cap
equipment-rental opportunity ($1.94B cap, real-looking Q4 sales figures),
returns **zero bars from Alpaca** (`"bars":null` on a direct query) — no
price history exists for this symbol on the trading venue at all, consistent
with H&E Equipment having been acquired (real-world M&A, not an independent
public company any longer). Caught by the same independent
Alpaca-price-history cross-check that caught SCPH/NVEE (8/07) and TENX/EYPT
(8/21) — never added.

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| DELL | 1 | +46.8% | Positive/improving (TTM FCF $9.44B, +54% YoY) | Strong Buy (16 SB, 2 B, 7 H, 0 Sell) | Rev +88% (Q1 FY27), $51.3B AI backlog. Flagged 32.8% move (05-29) — real, verified prior weeks |
| MRVL | 2 | +15.7% | Positive/improving (Q1 FY27 FCF +125.6% YoY) | Strong Buy (27 SB, 3 B, 7 H, 0 Sell) | Rev +36.5%, data center +46% to $2.17B. Flagged 32.5% move (06-02) — real, verified prior weeks |
| PANW | 3 | +46.3% | Positive/improving (Q3 FCF $2.86B, FY25 FCF +11.9%) | Buy/Strong Buy (41 SB, 3 B, 10 H, 1 SS) | Rev +31%, NGS ARR +60% on CyberArk/Chronosphere |
| HPE | 4 | +40.2% | Positive/improving (Q2 FCF $915M, +$1.8B YoY) | Moderate Buy (9 SB, 2 B, 5 H, 0 Sell) | Rev +40%, Juniper integration, H3C stake sale |
| CRWD | 5 | +33.7% | Positive/surging (Q1 FY27 FCF +375.8% YoY) | Buy (28 SB, 9 B, 13 H, 1 Sell) | Rev +25.8% (Q2 FY27, reported 08-27). Flagged 20.5% move (08-27) — verified real via WebSearch: record Q2 beat, raised FY27 guide |
| CRL | 6 | +61.3% | Volatile but improving (Q2 FCF $149M, guide raised to $400-420M) | Optimistic revision cycle | Rev -2.7% headline but organic +0.1% (first positive since Q3'23), 1.19x book-to-bill |
| NTAP | 7 | +31.7% | Positive/improving (TTM FCF $1.869B, +29.2% YoY) | Hold, no meaningful Sell (6 SB, 2 B, 12 H, 0 Sell) | Rev +12.5%, EPS missed on margin pressure. Flagged 22.4% move (05-29) — real, verified prior weeks |
| VEEV | 8 | +69.5% | Positive (43% FCF margin, $7.2B cash, zero debt) | Constructive, no Sell flagged | Fortress balance sheet, CRM-transition momentum |
| MPC | 9 | +42.5% | Positive but normalizing (peak-cycle refining cash) | Constructive, no Sell flagged | Elevated crack spreads, aggressive debt paydown/buybacks |
| VLO | 10 | +39.4% | Positive (H1 opcf $6.97B) | Constructive, no Sell flagged | $3.6B returned to shareholders H1 |
| ZBRA | 11 | +43.5% | Positive/stabilizing (FY25 FCF $831M, 2026 target >=$900M) | Constructive (narrative, no explicit breakdown) | Rev +10.6% (Q4'25), exited Robotics, AI/RFID pivot. Flagged 26.5% move (08-04) — real, verified prior weeks |
| IQV | 12 | +42.7% | Positive but tapering (Q2 FCF $360M, TTM $2.18B) | Strong Buy/Moderate Buy (87% Buy, 0% Sell) | Rev +8.7%, record $34.2B R&DS backlog, 1.22x book-to-bill |
| EXPE | 13 | +38.0% | Positive/seasonal (TTM FCF $4.46B) | Hold, no meaningful Sell (0% Sell, 56% Hold) | Rev +14% (Q2), B2B 20th consecutive double-digit quarter |
| ANET | 14 | +27.3% | Positive/expanding (TTM FCF $5.28B, +39.4% YoY) | Buy/Strong Buy, unanimous no Sell | Rev +37.7%, AI-inference networking demand |
| TGT | 15 | +26.8% | Positive (Buy/Overweight/Neutral, no Sell) | Not Sell-leaning | Rev roughly flat, EPS beat |
| PYPL | 16 | +36.1% | Positive (Q2 FCF $1.775B) | Hold/Neutral, no meaningful Sell | Rev +4.3%, Hold-heavy but no Sell lean per fresh Gemini/FMP data |
| XYZ | 17 | +11.9% | Explosive growth (TTM FCF $3.258B, +172% YoY) | Moderate/Strong Buy, 0 Sell (32 Buy, 8 H) | Rev +9.3%, gross profit +25%, S&P inclusion 07-2025 |
| STT | 18 | +20.5% | Surging (Q2 net cash flow +37.8% YoY, FY25 FCF $10.84B) | Buy/Moderate Buy, no meaningful Sell (9 B, 6 H, 1 S of 16) | Rev +23.3% (record), tokenized-fund-servicing push |
| HOOD | 19 | +27.2% | Q2 FCF $706M, improving off two prior negative quarters | Overweight/Buy | Rev +51.6% YoY, no meaningful Sell |
| PLTR | 20 | +27.5% | Strongly positive, accelerating each quarter | Overweight/Outperform/Buy | Rev/FCF growth accelerating; flagged 29.5% move (08-04) — real, per past weeks |
| CNC | 21 | +8.7% | Positive/improving (Q2 opcf $3.6B, TTM FCF $6.98B) | Hold/Moderate Buy (9 Buy, 11 H, 1 Sell) | Rev +10% despite membership decline, HBR improved to 89.6% |
| ADP | 22 | +27.3% | Flat/stable (TTM FCF ~$4.8B) | Hold, Sell lean present but minor (~10.5%) | Rev +6.8%, EPS +16.8%, AI-workflow rollout |
| RVTY | 23 | +26.0% | Positive/improving (Q2 FCF $184M, margin 24.8% vs 17% YoY) | Hold/Moderate Buy, no meaningful Sell (6 B, 10 H, 1 S) | Rev +7.2%, EPS +19.5% |
| INCY | 24 | +28.8% | Stable/strong (TTM FCF ~$1.18B) | Moderate Buy, no meaningful Sell (11 B, 15 H, 1 S) | Rev +37.7%, EPS +97% — strongest growth in this list |

**Sector-concentration cap:** semis + AI-hardware cluster (DELL, MRVL, HPE,
NTAP) is 4 of 24 names (16.7%), well under the ~40% cap — not binding this
refresh, continuing the pattern since 08-07 (MU, AMD, STX, WDC, AMAT, CSCO,
LRCX, KLAC all fail the live momentum gate this week, below their 50-day MA
despite positive 6M returns — a real, live sector rotation out of
semis/AI-hardware into software/energy/life-sciences names, matching this
week's pre-market research notes). Distinct groupings represented:
AI-hardware/semis (4), cybersecurity/software (PANW, CRWD — 2), life
sciences/CRO (CRL, VEEV, IQV, RVTY — 4), energy (MPC, VLO — 2), other IT
hardware/networking (ZBRA, ANET — 2), consumer/travel (EXPE, TGT — 2),
financials/fintech (PYPL, XYZ, STT, HOOD — 4), software/data (PLTR — 1),
health care (CNC, INCY — 2), business services (ADP — 1) — 10 distinct
groupings, the most diversified refresh to date.

**BAX (currently held core position) drops off the list for a 2nd
consecutive week — this triggers TRADING-STRATEGY.md's thesis-broken exit
rule (off the watchlist two Fridays running) regardless of P&L.** Momentum
still clears (above both MAs, +32.5pp 3M rel. return), but this week's fresh
fundamentals check confirms further deterioration: FCF has turned positive
(H1 2026 $257M vs. -$144M a year ago) but analyst consensus carries a
**meaningful Strong Sell lean (~14.2% of coverage)** on turnaround-execution
risk, on top of last week's Hold/15%-Sell-lean finding. **Flagging for the
next trading session (market-open) to execute the exit** — this workflow
does not place trades itself. **APA (bought this week, 08-28) also drops off
the list this week** — a real, fresh deterioration since the 08-21 screen
that qualified it (Hold, 0 explicit Sell) to now Hold with a meaningful Sell
lean (~12.5-13.3%), driven by geopolitical/exploration-timing concerns (Egypt,
North Sea, delayed Alaska/Suriname drilling). This is week 1 off the list for
APA — per the two-week rule, no forced exit yet, but the clock starts today;
if APA is still off the list at the 09-04 refresh, exit regardless of P&L.

**Failed fundamentals this week (momentum passed, FCF/growth/rating did
not):**
- **BAX, APA** — see thesis-broken callouts above (both currently held).
- **MRNA** — real momentum (Phase 3 melanoma-vaccine data with Merck, +177%
  single-day 08-19, confirmed real) but negative FCF (-$563M latest
  quarter) and a Sell/Strong-Sell-leaning rating (Wolfe Underperform->Peer
  Perform, Barclays/JPM hold Equal Weight/Underweight) — fails FCF and
  rating both, same treatment as MRNA's exclusion every prior week.
- **FTNT** — Hold with a meaningful Sell lean (10 SB/1B/29H/1S/3SS — the
  "Hold/Sell" divide flagged every prior week persists) despite $3.1B TTM
  FCF; bearish thesis is legacy-hardware-vs-SASE positioning, not cash flow.
- **HUM** — strong FCF/revenue (Q2 FCF $1.83B, rev +26.2%) but GAAP EPS
  missed badly on a benefit-ratio spike, and FY26 GAAP EPS guidance was cut
  ~22% ("at least $8.36" -> "at least $6.52") — treated as a fundamentals
  fail on the severity of the guidance cut and cautious sentiment, not a
  clean pass on FCF alone.
- **PSX** — real cash generation (used $3.6B to erase $6.6B debt in one
  quarter) but carries a minor, explicitly-flagged Sell lean on peak-cycle
  sustainability skepticism.
- **WDAY** — Hold-leaning with a "12% Sell/Strong Sell lean" explicitly
  described as "meaningful" this week (softer cash conversion, flat service
  revenue growth) — fails the rating bar despite clearing momentum.
- **FDS** — Hold/Reduce with a meaningful Sell lean (33%, 6 of 18 analysts
  Sell/Strong Sell) on AI-driven data-commoditization fears.
- **PAYX** — Hold with a meaningful Sell lean (28%, 5 of 18) on
  organic-growth deceleration once the Paycor acquisition laps.
- **HPQ** — Hold with a meaningful Sell lean (29%, 5 of 17) — revenue up but
  margins contracted, no operating leverage from PC-refresh demand.
- **TECH (Bio-Techne)** — flat 1% revenue growth, Hold with 82% of coverage
  neutral; also a pending $11.3B Merck KGaA all-cash acquisition means the
  stock trades as an M&A-arb vehicle, not on organic momentum — same
  technical-fit exclusion applied in prior weeks.
- **CDW** — FCF plunged to -$82.6M in Q2 (a >$215M negative swing YoY) on
  working-capital strain — fails the FCF criterion outright despite Hold/Buy
  rating with no Sell.
- **ROP** — real cash compounder (TTM FCF $2.6B) but a "highly unusual and
  meaningful" Strong Sell lean (3 of 19 analysts) on valuation and
  Deltek/Neptune segment-specific concerns.
- **EXPD** — explosive Q2 (+51% EPS) on an AI-hyperscaler airfreight surge,
  but a meaningful Sell lean (5 of 17, 29%) on skepticism the surge is
  cyclical, not durable.
- **LH** — FCF volatile/declining (Q2 $313.9M vs. $542.7M YoY) despite solid
  revenue/EPS growth — fails the FCF criterion.
- **WAT** — FCF declining sharply (-57.4% YoY to $263.9M TTM) despite 9%
  organic revenue growth — fails the FCF criterion; near-term compression
  tied to the Becton Dickinson life-sciences-unit merger integration.
- **A (Agilent)** — FCF declining/flat (FY25 -16.1%, continued quarterly
  declines into 2026) despite strong revenue/EPS growth — fails the FCF
  criterion despite an overwhelmingly bullish rating (0 Sell of 20).
- **TRV** — record cash flow (TTM FCF $11.0B) but a meaningful Sell lean
  (~19-23%, 5 of 26) on auto-insurance demand erosion from rate hikes.
- **ALL** — cash flow violently improving (+42.6% YoY operating cash flow)
  but the most meaningful Sell lean checked this week (~18-26%, up to 3
  Strong Sells of 15) on doubts the profitability rebound is durable.
- **GPC** — FCF declining sequentially since 2022, H1 2026 FCF ($259M)
  reportedly insufficient to organically cover the dividend — fails FCF
  despite zero Sell ratings.
- **AMGN** — Hold-heavy (47% Hold, "profound Hold concentration") though the
  8% Sell/Strong-Sell fraction alone doesn't cross the "meaningful" bar;
  excluded this week on the balance of the Hold concentration plus looming
  biosimilar/patent-cliff pressure flagged explicitly in this week's report.

**Sector-capped alternates** (passed momentum + fundamentals, held out only
by the 24-name cut line, not a fundamentals fail): GEN, FFIV, NOW, **LITE**,
TMO, MRK, BNY, IT, NWS, IBKR, BX, AMGN(*) — all confirmed positive-or-better
FCF + positive growth + not-meaningfully-Sell-leaning via this week's Gemini
batches (GEN: FCF +26.3% YoY, rev +27.1%, 0 Sell; FFIV: FCF flat/stable, rev
+10.85%, 1 Sell of 13; NOW: FCF +14% H1, rev +24%, 45 Buy/2 Hold/2 Sell; TMO:
FCF $7.32B TTM, rev +10.5%, 20 SB/0 Sell; MRK: FCF $16.06B TTM, rev +5.1%, 15
Buy/0 Sell; BNY: FCF volatile but strong capital return, 12 Buy/0 Sell; IT:
Hold with only a "minor" Sell lean (2 of 15) — thin pass; NWS: FCF +42% FY,
rev +11%, 8 Buy/0 Sell; IBKR: FCF flat but massive ($15.8B TTM), 7 SB/1 Sell;
BX: FCF flat-to-slightly-declining but not clearly negative, 9 SB/0 Sell).
**LITE (Lumentum) is a notable reversal** — first time clearing the momentum
gate in six consecutive refreshes (see "Candidates Queued" above); its
fundamentals are clean (FCF swung positive, +222% QoQ; rev +109% YoY on
AI-datacenter optics), it simply lands just below this week's 24-name cut
line on momentum score. AMGN(*) is listed both as a failed-fundamentals name
above and here because the case is genuinely borderline (no meaningful Sell
lean numerically, but a real Hold-concentration/patent-cliff concern) — held
out of the active 24 this week, flagged for a clean re-look next Friday
rather than silently defaulted either way.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| MNKD | Biotech | Positive (Q2 rev +43% YoY to $109.4M) | Strong Buy (consensus), historically polarized | FUROSCIX ReadyFlow PDUFA resolved 07-24 (approved); pediatric Afrezza also approved; Wells Fargo Healthcare Conference Sept 4 (IR event, not binary) | No firm binary date | Not a single near-dated binary -> standard 7.5% cap | **Held position**, -1.25% unrealized this week. Momentum: above 50-day MA but below 200-day MA (mixed) — 6M relative return remains negative, a post-earnings cooldown continuing from 08-21; catalyst remains resolved, no new binary |
| RIGL | Biotech | Positive (Q2 record rev $78.7M beat, FY26 guide raised) | Consensus not Sell | VEPPANU commercial launch resolved 08-13 | Resolved | Not a single near-dated binary -> standard 7.5% cap | **Held position**, +11.1% unrealized. Momentum clean on both windows (+53.8pp 3M, +19.4pp 6M rel., above both MAs). Approaching the +25% satellite tighten threshold — watch |
| CGEM | Biotech | Growth is a judgment call — pre-revenue, same treatment as prior weeks | Strong Buy/Moderate Buy | zipalertinib NDA FDA-accepted, target action Feb 27, 2027 (confirmed, not imminent) | Not inside the 5-day window | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum remains clean (+45.0pp 3M, +36.7pp 6M rel., above both MAs) |
| TWIN | Industrials | Positive (Q4 FY26 rev +18.3% YoY, record) | Historically Buy-leaning | Aug 20 Q4/FY earnings (resolved, positive) + 25% dividend increase | Resolved 08-20 | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+33.4pp 3M, +20.0pp 6M rel., above both MAs) |
| SHIP | Industrials | Positive (Q2 rev +49% YoY) | Strong Buy | Dry-bulk Capesize rate strength; dividend ex-date 09-25 | Ex-date 09-25 (not binary-regulatory) | Not a single near-dated binary -> standard 7.5% cap | **Retained.** Momentum clean (+22.6pp 3M, +13.4pp 6M rel., above both MAs) |
| ZYME | Biotech | Milestone-driven (not organic revenue — see note) | Highly favorable post-approval setup | Partner Jazz Pharmaceuticals secured FDA approval for Ziihera (zanidatamab-hrii, HER2+ GEA) on 2026-08-25, triggering a $250M milestone payment to Zymeworks; eligible for up to $1.3B more | Resolved 08-25 (3 days before this refresh) | Not a single near-dated binary going forward (this catalyst already resolved) -> standard 7.5% cap | **New.** $2.08B cap, Healthcare/Biotechnology confirmed via `fmp.sh profile`. Momentum clean (+11.7pp 3M, +10.0pp 6M rel., above both MAs). Growth criterion is a judgment call (royalty/milestone model, not product sales) — included on the strength of the freshly-resolved, sizeable FDA-approval catalyst |
| DCO | Industrials | Positive (Q2 rev +12% YoY, record; missile/munitions segment +68%) | Hold/Buy (RBC downgraded to Hold on valuation after a 120% 1-yr run) | Scaling PAC-3/SM-6/AMRAAM/Tomahawk government production contracts (ongoing); "Vision 2032" Investor Day Sept 17, 2026 | Ongoing contract execution; Investor Day 09-17 (informational, not binary) | Not a single near-dated binary -> standard 7.5% cap | **New.** $2.66B cap, Industrials/Aerospace & Defense confirmed via `fmp.sh profile`. Momentum clean (+18.6pp 3M, +38.4pp 6M rel., above both MAs). Catalyst is real government-contract revenue scaling, not a single dated event — record $1.16B backlog |
| PLPC | Industrials | Positive (Q2 rev +25% YoY, record $212.7M; EPS $4.49 vs. $2.41 est.) | Strong Buy | Delta Star acquisition integration; direct beneficiary of the $1.4T grid-capex super-cycle; confirmed recent earnings-driven price jump | Resolved (Q2 print) | Not a single near-dated binary -> standard 7.5% cap | **New.** $1.98B cap, Industrials/Electrical Equipment confirmed via `fmp.sh profile`. Momentum clean (+9.5pp 3M, +49.9pp 6M rel., above both MAs). Flagged a 30.0% single-day move (07-30) — verified real (the Q2 earnings beat itself), not an artifact |

**Considered and dropped this week:**
- **HEES (H&E Equipment Services)** — see data-quality catch above. No
  Alpaca price history at all; excluded as likely acquired/delisted, not
  independently tradeable.
- **AUPH (Aurinia Pharmaceuticals)** — clean momentum (above both MAs) and
  fundamentals (Q2 rev +21% YoY, 92% gross margin, Strong Buy), but no
  specific, dated, named catalyst (FDA decision, contract award, or trial
  readout) — the cited "catalyst" is steady guided execution and share
  buybacks, which is a core-screen momentum story, not a satellite-catalyst
  story. Excluded on catalyst-specificity grounds, not fundamentals.
- **GCT (GigaCloud)** — clears momentum and fundamentals cleanly (real Q2
  beat, $120M buyback) but is a B2B e-commerce/logistics platform, not
  biotech or industrials — sector mismatch, same judgment applied to
  GCT/UMAC in prior weeks.
- **SVRA** — still fails the live momentum gate (below both 50-day and
  200-day MA) for a second straight refresh, even though its PDUFA catalyst
  (Nov 22, 2026, Priority Review) remains real and unchanged.
- **ARDX, ARQT, HROW, ALT, MLTX, LUNR, LMB, CAPR** — all sourced with real,
  well-documented catalysts (Ardelyx's dual-launch profitability crossover;
  Arcutis's ZORYVE PDUFA/vitiligo data; Harrow's TYRVAYA integration;
  Altimmune's Phase 2 AUD readout; MoonLake's BLA submission; Intuitive
  Machines-adjacent Ducommun peer LUNR's $600M defense contract; Limbach's
  data-center HVAC pivot; Capricor's extended Nov-22 PDUFA) but every one
  **fails the live momentum gate** (below the 50-day and/or 200-day MA,
  negative 3M and/or 6M relative return) — a real price-action rejection in
  each case, not a data issue. Momentum/volume confirmation is required per
  STEP 7c, not just a fundamentals or catalyst pass.
- **DAWN, ROC** — both have real, cited catalysts (Day One's OJEMDA
  hyper-growth + M&A speculation; Rank One's federal ABIS contract) but
  insufficient Alpaca bar history (recently listed or thinly traded) to
  compute a clean 200-day MA — treated as data-unavailable, not screened,
  per the data-quality guard, not excluded on the merits.
- **CUE, KURA, PHAT, ANAB, ACHV, SANA, VYGR, ENTA, TENX, EYPT, ORN, REPL,
  QTTB, KFRC, PTGX, TILE, BXC, JBI, FSTR, CVLG, OCUL, UMAC, RCAT, WLDN,
  KRT** — no fresh research run on these this week beyond the standing
  reasoning; prior exclusion logic stands where not superseded.

**2-strike sub-sector cooldown status (updated 2026-08-28):** NONE active.
Biotech still at strike 1 of 2 (OCUL's 2026-07-23 stop-out) — no new
biotech loss this period (MNKD, RIGL held throughout, no exits). Industrials
remains at 0 strikes; ZYME/DCO/PLPC being newly added doesn't affect this
tracker.

### Week of 2026-08-21

Fifth weekly screen refresh (weekly-review workflow, run 2026-08-21 for the
market weeks ending Fri 2026-08-14 and Fri 2026-08-21 combined — **the
2026-08-14 refresh never ran or never persisted**, the third such miss in
five weeks (7/17, 7/31, 8/14); see WEEKLY-REVIEW.md for detail). Full
~500-name universe re-screened via fresh Alpaca bars (S&P 500 constituent
list sourced from a GitHub-hosted dataset — direct Wikipedia access is
blocked by this environment's egress policy; spot-checked by confirming a
sample of very recent additions — RDDT (added 2026-08-18, three days before
this refresh), FERG (2026-08-05), CASY, HONA — all resolve to valid,
currently-traded securities via Alpaca). FMP 402'd on cashflow/growth/rating
for the entire 59-name shortlist this week (all endpoints, all tickers) —
core fundamentals validation came entirely from Gemini Deep Research,
batched ~10 tickers/query, run in parallel. FMP's `profile` endpoint (market
cap/sector only, no fundamentals) did work and was used to confirm sector
classification for several satellite candidates. Momentum math is Alpaca
price data as usual and is unaffected by the FMP gap.

**Data-quality catches this week (three, all more serious than any prior
week's):**
1. **TWIN (Twin Disc) was wrongly excluded for ~4 weeks on a fabricated
   "reverse-merger into a mining shell" finding.** That claim, first made in
   the 2026-07-24 refresh and never re-verified since, does not hold up:
   independent WebSearch this week found real, wire-verified full-year/Q4
   FY2026 earnings from Twin Disc (GlobeNewswire, AP, Motley Fool transcript,
   Investing.com) reported 2026-08-20 — record $114.4M Q4 revenue (+18.3%
   YoY), a 25% dividend increase, and continuous normal Nasdaq trading
   throughout (confirmed via Alpaca's own price/volume history, no gap or
   halt). Twin Disc has been a real, normally-operating public company the
   entire time; the "reverse merger" finding was never real. Re-added to the
   satellite list this week — see Satellite table.
2. **TENX (Tenax Therapeutics) and EYPT (EyePoint Pharmaceuticals) were
   sourced by this week's Gemini biotech-candidate search as live,
   upcoming-catalyst opportunities — for trials that had already failed
   catastrophically days before this screen ran.** TENX's Phase 3 LEVEL
   trial missed its primary endpoint on 2026-08-10 (confirmed via WebSearch:
   stock -89% that day, closed $1.69); Gemini's report described this as a
   still-pending "highly anticipated August data readout." EYPT's Phase 3
   LUGANO trial for DURAVYU missed its primary endpoint on 2026-08-17
   (confirmed: stock -71.5% that day); Gemini's report described EYPT as
   "maintaining robust technical support" heading into a "mid-to-late 2026"
   readout. Both were caught by the same mechanism that caught SCPH/NVEE
   (8/07) and SVRA's wrong PDUFA date (8/20): independent Alpaca price-history
   / WebSearch cross-check before trusting a Gemini-sourced catalyst as
   pending. Neither was added. **Process gap identified and closed this
   week** — see TRADING-STRATEGY.md change note below.
3. **ORN (Orion Group Holdings)** was resourced by this week's Gemini
   industrials search with a bullish "52-week high, JPM Overweight
   initiation" framing, but fresh Alpaca bars show it is **below both the
   50-day and 200-day MA with a -39.8pp 3-month relative return** — the
   opposite of the report's characterization, and consistent with ORN's
   long-standing illiquid-spread problems (flagged 07-21 through 08-10).
   Excluded on momentum-gate failure; the report's framing was not trusted
   over live price data.

The biotech satellite search (Gemini) was also **severely truncated** —
retrieved output opened mid-document, only 4 of the 11 named candidates
(CUE, CAPR, TENX, EYPT) had any supporting detail; the other 7 (KURA, PHAT,
ANAB, ACHV, SANA, VYGR, ENTA) were named with zero support and are **treated
as data-unavailable, not screened**, per the data-quality guard. Of the 4
with detail: TENX/EYPT excluded per above; CUE fails the momentum gate
(below 50-day MA despite volatile post-reverse-split price action, several
>20% single-day moves); CAPR has a real PDUFA catalyst but it is **tomorrow
(2026-08-22)** — too imminent for this workflow's weekly cadence to action
responsibly, logged as a high-risk binary watch only, not tradeable (same
treatment as REPL in prior weeks).

#### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| DELL | 1 | +76.1% | Positive/improving (TTM FCF $9.44B) | Moderate Buy (1 Sell) | Rev +87.5%, AI-server demand. Flagged 21.9%/32.8% moves (02-27, 05-29) — real, verified prior weeks |
| MRVL | 2 | +31.5% | Positive/improving (TTM FCF +21.3% YoY) | Strong Buy | Rev +35% (Q2 FY27 est). Flagged +32.5% single-day (06-02) — verified real: Jensen Huang called MRVL "next trillion-dollar company" at Computex |
| HPE | 3 | +53.6% | Positive/improving (Q2 FCF $915M, FY guide >=$3.5B) | Moderate Buy | Rev +40%, AI systems bookings. Stopped out of a prior position 08-17 at +2.79% (winning exit); re-qualifies fresh this week |
| PANW | 4 | +38.8% | Positive/expanding (Q3 FCF +57% YoY) | Moderate Buy (1 Sell) | Rev +31.1%, NGS ARR +60%. A prior position was mandatory-cut -8.04% 08-19 (broad intraday softness, no thesis break found); re-qualifies fresh this week |
| MU | 5 | +30.2% | Positive/rapidly improving ($18.3B Q3 FCF) | Buy | Rev +345.8%, memory supercycle |
| NTAP | 6 | +59.1% | Positive/stable (29.8% FCF margin) | Hold (0 Sell — thin pass) | Rev +2.8%. Flagged +22.4% (05-29) — real, verified prior weeks |
| MPC | 7 | +35.8% | Positive/stable ($8.55B TTM FCF) | Hold/Moderate Buy (moderate Sell lean, 2/17) | Rev +55%, elevated crack spreads |
| EXPE | 8 | +46.1% | Positive (sequential decline from a Q1 peak) | Hold (0 Sell) | Rev +14%, B2B strength offsetting consumer macro headwinds |
| VLO | 9 | +31.7% | Positive/improving | Moderate Buy | Rev +48.8%, EPS $2.28->$12.54 YoY |
| IQV | 10 | +46.4% | Positive/improving (+23.3% YoY Q2) | Moderate Buy (0 Sell) | Rev +8.7%, record $34.2B R&DS backlog |
| WDAY | 11 | +53.0% | Positive/improving (Q1 FCF $616M, +46% YoY) | Moderate Buy, shifting toward Hold/Neutral | Rev +13.5%. Cautious FY27 guidance (12-13% subscription growth) drove recent downgrades — thin pass, watch |
| ZBRA | 12 | +45.2% | Positive/improving (FY guide raised to >=$1B) | Moderate Buy | Rev +20.4%, EPS $6.35 vs $4.36 est. Flagged +26.5% (08-04) — real Q2 beat, verified prior weeks |
| VEEV | 13 | +49.0% | Positive/improving (43.5% FCF margin) | Moderate Buy (minimal Sell) | Rev +16.3%, Falcon AI platform adoption |
| PSX | 14 | +30.9% | Positive/improving (Q2 opcf $5.6B) | Moderate Buy | Rev $52.04B (from $33.3B YoY), EPS $2.15->$9.59 |
| ABNB | 15 | +33.6% | Positive/improving (37% FCF margin) | Buy (minor 4% Sell) | Rev +17%, international + Gen Z adoption |
| BBY | 16 | +37.7% | Positive/improving (FCF/share +30.5% TTM) | Hold (9% Sell, 2/22 — thin pass) | Rev +2.0%, computing/gaming offsetting appliance weakness |
| TGT | 17 | +26.5% | Positive reversal (9.2% FCF margin, up from a Q1 outflow) | Hold (9.3% Sell, 3/32 — thin pass) | Rev +5.3%, EPS +20% |
| APA | 18 | +10.0% | Positive/consistent ($1.2B H1 FCF) | Hold (0 explicit Sell) | Rev +8.7%, paid down $752M debt |
| ANET | 19 | +27.9% | Positive/expanding (TTM FCF $5.15B) | Buy (unanimous, 0 Sell) | Rev +35.1%, AI-inference networking demand |
| BKNG | 20 | +30.8% | Positive/accelerating (+16% YoY Q2) | Buy (convicted, 0 Sell) | Rev +8.0%, 97% ROIC |
| DASH | 21 | +35.5% | Positive/sharply improving (+109% YoY) | Buy (overwhelming, 0 Sell) | Rev +36%, retail/grocery vertical growth |
| XYZ | 22 | +10.1% | Positive/accelerating (TTM FCF +172% YoY) | Moderate/Strong Buy (minor 3.8% Strong Sell) | Rev +9.3%, gross profit +25%, Cash App scaling |

**Sector-concentration cap:** semis + AI-hardware cluster (DELL, MRVL, HPE,
MU, NTAP) is 5 of 22 names (22.7%), well under the ~40% cap — not binding
this refresh. Distinct groupings represented: AI-hardware/semis (5),
software (PANW, WDAY — 2), other IT hardware/networking (ZBRA, ANET — 2),
energy (MPC, VLO, PSX, APA — 4), consumer discretionary (EXPE, ABNB, BBY,
BKNG, DASH — 5), health care (IQV, VEEV — 2), consumer staples (TGT — 1),
financials (XYZ — 1) — 8 distinct groupings.

**BAX (currently held core position, bought 08-13) drops off this week's
list.** Momentum still clears cleanly (above both MAs, +37.8pp 3M rel.
return), but the fresh fundamentals check found real deterioration since
the 08-07 screen: analyst consensus moved from "Constructive, no Sell" to
**Hold with a distinct 15% Sell lean (2 of 13 analysts)**, and Gemini's
report separately flagged negative net margins and elevated leverage as
live analyst concerns. This is week 1 off the watchlist — per
TRADING-STRATEGY.md's thesis-broken rule, a name off the watchlist two
Fridays running triggers an exit regardless of P&L. Flagging prominently for
daily sessions to track; BAX's position P&L (currently modestly negative,
well clear of its -7% cut) does not itself force an exit yet.

**Failed fundamentals this week (momentum passed, FCF/growth/rating did
not):**
- **MRNA** — real, verified momentum catalyst (Phase 3 melanoma vaccine data
  with Merck, +177% single-day 08-19, confirmed via WebSearch — not a data
  artifact) but **negative FCF** (-$1.58B TTM, -$1.15B H1 2026 burn) fails
  the core FCF criterion outright, same treatment as MRNA's 07-12 exclusion.
- **CRL** — FCF trend flat/declining ($21M YoY dip to $149M) plus revenue
  -2.7% YoY.
- **HPQ** — Reduce/Sell-leaning consensus (5 Sell vs 2 Buy).
- **FDS** — Reduce/Sell-leaning consensus (6 Sell of ~18 analysts).
- **PYPL** — Hold leaning neutral-to-negative (3 Sell + 1 Underperform vs 5
  Buy of 41); separately a poor technical fit given the ongoing
  Stripe/Advent takeover-bid speculation (~$59, +19% on the bid) — same
  "M&A price spike, not the momentum+FCF signal this screen targets"
  judgment applied to AVDL/TECH.
- **TECH (Bio-Techne)** — pending $11.3B all-cash acquisition by Merck KGaA
  (board-approved, trading within pennies of the $73 deal price) — poor
  technical fit (M&A arb, not organic momentum), also Hold with a Sell lean
  and flat revenue.
- **BAX** — see callout above (currently held, dropped this week).
- **AMGN** — FCF not explicitly isolated in the report (data gap, treated as
  unconfirmed per the data-quality guard) plus a notable 9.7% Sell lean
  (3/31).
- **LH** — FCF declining 42% YoY to $314M.
- **IT (Gartner)** — notable Sell-leaning sentiment, multiple Sell/Strong
  Sell/Underweight ratings on valuation.
- **GPN** — definitive Sell-leaning consensus, multiple Sell/Strong Sell on
  Worldpay integration risk.
- **AXON** — FCF flat/near-zero this quarter (inventory build), premium
  valuation (>50x forward) keeping some institutions on the sidelines.
- **SWK** — Hold with a Sell lean present, flat reported revenue.
- **PAYX** — Hold with a notable ~23% Sell lean.
- **ADP** — Hold with a notable ~18% Sell lean (2/11).
- **RVTY** — flat/declining FCF trend, FY26 revenue forecast slightly
  negative (-0.18%).
- **WST** — **data-quality flag, not a clean fundamentals fail**: this
  week's Gemini report cites the identical "$128.0M" FCF figure used in the
  08-07 exclusion, but frames it oppositely — as a single strong Q2 figure
  (up from $47.2M in Q1, TTM +27% YoY) rather than a declining H1 total
  (08-07: "$128.0M H1 2026 vs. $160.0M prior year"). Two irreconcilable
  readings of the same number in consecutive weeks — held out pending a
  clean re-verification rather than flipped on an unresolved conflict.

**Sector-capped alternates** (passed momentum + fundamentals, held out only
by the 22-name cut line): GPC, DXCM, ROP, BNY, WTW, TRGP, NOW, AJG, GRMN,
LLY, DGX, NWS, WSM, STT, A, TMO, INCY, PLTR, MRK — all confirmed
positive/flat-or-better FCF + positive-or-stable growth + not-Sell/Strong-Sell
consensus via this week's Gemini batches. (NWSA, News Corp's non-voting
share class, is a duplicate of NWS and excluded as such, not screened
separately.)

#### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| MNKD | Biotech | Positive (Q2 rev +43% YoY to $109.4M) | Polarized (Zacks/Weiss Sell vs. Mizuho/Wells Fargo bullish) | FUROSCIX ReadyFlow PDUFA resolved 07-24 (approved); MNKD-201 IPF readout next, no firm date | No firm date | Not a single near-dated binary -> standard 7.5% cap | **Held position**, +5.8% unrealized. **Momentum watch item**: 6M relative return has turned decisively negative (-34.4pp, below where it was at the 08-07 refresh) even though 3M remains strongly positive (+28.2pp) and both MAs still hold — a post-earnings cooldown, not (yet) a thesis break. Catalyst remains resolved; no new binary |
| RIGL | Biotech | Positive (Q2 record rev $78.7M beat, FY26 guide raised to $285-295M) | Hold-to-Buy, consensus not Sell | VEPPANU commercial launch resolved 08-13 | Resolved | Not a single near-dated binary -> standard 7.5% cap | **Held position**, +9.4% unrealized. Momentum clean on both windows (+54.1pp 3M, +12.1pp 6M rel., above both MAs). Thesis fully intact |
| CGEM | Biotech | Growth is a judgment call — pre-revenue, same treatment as prior weeks | Strong Buy/Moderate Buy | zipalertinib NDA FDA-accepted (Breakthrough Therapy, target action Feb 27, 2027 — confirmed, not imminent) | Not inside the 5-day window | Not a single near-dated binary -> standard 7.5% cap | Balance sheet remains the strength (heavily de-risks near-term dilution). Momentum strengthened further this week (+46.3pp 3M, +42.6pp 6M rel., above both MAs) |
| TWIN | Industrials | Positive (Q4 FY26 rev +18.3% YoY to $114.4M, record; FY net income $27.1M vs. a prior-year loss) | Historically Buy-leaning (specific consensus not confirmable this week) | Aug 20 Q4/FY earnings (resolved, positive) + 25% dividend increase; defense backlog +56% YoY (17% of $178.3M six-month backlog) | Resolved 08-20 | Not a single near-dated binary -> standard 7.5% cap | **Re-added — see data-quality catch #1 above.** Wrongly excluded since 07-24 on a fabricated "reverse merger" finding; independently confirmed this week as a real, continuously-traded company via GlobeNewswire/AP/Motley Fool coverage plus Alpaca price/volume history. Full annual profit included a $14.0M non-operational tax benefit and a LIFO->FIFO accounting change — noted, doesn't change the underlying 18% revenue growth |
| SHIP | Industrials | Positive (Q2 rev +49% YoY to $55.7M, EPS $0.14->$1.21) | Strong Buy | Dry-bulk Capesize rate strength (Red Sea rerouting); $0.35/share dividend declared (ex-date 09-25, ~8% annualized yield) | Dividend ex-date 09-25 (not binary-regulatory) | Not a single near-dated binary -> standard 7.5% cap | Seanergy Maritime, ~$325M cap (at the floor). Momentum modest but clean (+3.7pp 3M, +13.0pp 6M rel., above both MAs). Only caution flag: continued net insider selling over the past year (most recent: a director's $258K sale) |

**Considered and dropped this week:**
- **SVRA** — dropped: **fails the live momentum gate** (below both the
  50-day and 200-day MA, after clearing cleanly at the 08-07 refresh) even
  though its PDUFA catalyst (Nov 22, 2026, Priority Review) remains real and
  unchanged. A momentum reversal, not a data issue — revisit if price action
  recovers ahead of the PDUFA date.
- **CUE** — sourced this week (biotech), real +293% YTD move, but fails the
  momentum gate (below the 50-day MA) and carries multiple large single-day
  swings tied to a 1-for-30 reverse split — not clean enough to trust
  despite a real Q3 2026 catalyst window.
- **CAPR** — real, hard PDUFA catalyst (Deramiocel, DMD cardiomyopathy) but
  the goal date is **2026-08-22 — tomorrow**. Too imminent for this weekly
  workflow to action responsibly; logged as a high-risk binary watch only,
  not tradeable, same treatment as REPL.
- **TENX, EYPT** — sourced this week as live opportunities but both already
  had catastrophic Phase 3 failures (TENX -89% on 08-10, EYPT -71.5% on
  08-17) before this screen ran. See data-quality catch #2 above. Excluded
  outright.
- **KURA, PHAT, ANAB, ACHV, SANA, VYGR, ENTA** — named in the biotech report
  with zero supporting detail (severe truncation). Treated as data
  unavailable, not screened this week — not a pass, not a documented fail.
- **ORN** — see data-quality catch #3 above. Fails the live momentum gate
  despite a bullish (and incorrect) Gemini characterization.
- **UMAC (Unusual Machines)** — real momentum and fundamentals (687% YoY
  revenue growth, Moderate Buy, DoD drone-procurement tailwind) but FMP's
  `profile` endpoint classifies it **Technology — Hardware, Equipment &
  Parts**, not Industrials. Excluded on sector-fit grounds, same treatment
  as GCT/KRT below — the strategy's satellite box is biotech or industrials
  only.
- **RCAT, WLDN** — both fail the live momentum gate on one window (RCAT: 6M
  rel. -37.1%; WLDN: both windows negative) despite real earnings beats.
- **GCT (GigaCloud)** — clears momentum cleanly but is a B2B e-commerce/
  logistics platform, not biotech or industrials — sector mismatch, same
  judgment as UMAC.
- **KRT (Karat Packaging)** — momentum clears, but headline 168% net income
  growth is mostly a one-time tariff-refund artifact (core margin actually
  contracted 190bp), rating is mixed Hold/Buy — doesn't clear the "Buy/
  Outperform or better" bar cleanly.
- **BXC (BlueLinx)** — momentum is weak on the 6-month window (+1.5pp rel.,
  essentially flat) despite a real Q2 beat and new Trex partnership; held
  out this week, revisit if 6M strengthens.
- **AMZN, LITE, CIEN, SNDK** (standing queued candidates, rechecked this
  refresh) — all still fail the momentum gate; see "Candidates Queued for
  Next Screen Refresh" above.
- **OCUL, FSTR, CVLG, TWIN(pre-correction), REPL, QTTB, KFRC, MLTX, PTGX,
  TILE, BXC(prior weeks), JBI** — no fresh research run on these beyond what's
  covered above; prior exclusion reasoning stands where not superseded.

**2-strike sub-sector cooldown status (updated 2026-08-21):** NONE active.
Biotech still at strike 1 of 2 (OCUL's 2026-07-23 stop-out) — no new
biotech loss this period (MNKD, RIGL both held throughout, no exits).
Industrials remains at 0 strikes; TWIN/SHIP being newly added doesn't affect
this tracker.

### Week of 2026-08-07

Fourth weekly screen refresh (weekly-review workflow, run 2026-08-07 for the
market weeks ending Fri 2026-07-31 and Fri 2026-08-07 combined — **the
2026-07-31 refresh never ran or never persisted**, the second such miss in
four weeks (the first was 7/17); see WEEKLY-REVIEW.md for detail). Full
~500-name universe re-screened via fresh Alpaca bars (S&P 500 constituent
list sourced from a GitHub-hosted, Wikipedia-derived dataset since direct
Wikipedia/stockanalysis.com/GitHub-API access was blocked by this
environment's egress policy this session — spot-checked by confirming a
sample of unusual recent-addition tickers, e.g. FERG/HONA/CASY/ARES/VEEV,
resolve to valid, currently-traded securities via Alpaca rather than via a
true second listing source). FMP 402'd on cashflow/growth for effectively
the entire ~50-name shortlist (only 5/50 — PYPL, CSCO, DAL, UAL, TGT —
returned a usable rating directly) — core fundamentals validation came
almost entirely from Gemini Deep Research, batched ~10 tickers/query, run
in parallel. Momentum math is Alpaca price data as usual and is unaffected
by the FMP gap.

**Data-quality catch this week:** the satellite candidate-sourcing round
(see Satellite section) surfaced two tickers — SCPH and NVEE — presented as
live, independently-tradeable small/mid-cap candidates. Both were
disproved before being added: SCPH (scPharmaceuticals) was fully acquired
by MannKind (MNKD, the bot's own held satellite position) in a deal that
closed 2025-10-07 and is no longer an independent public company; NVEE (NV5
Global)'s Alpaca bar history stops dead in early August 2025, a full year
before this screen, consistent with a merger/delisting the sourcing report
itself half-described (an "Acuren merger completion" catalyst). Neither
would have been caught without the independent Alpaca price-history
cross-check required by STEP 7c — flagging this as a concrete, real
instance of the kind of fabrication the data-quality guard exists to catch,
not a hypothetical.

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| DELL | 1 | +85.0% | Positive/rapidly improving (+174% YoY TTM FCF to $9.44B) | Buy/Strong Buy | Rev +87.5%, $43B backlog, AI-server demand. Flagged 21.9%/32.8% moves (02-27, 05-29) — real, verified prior weeks |
| PANW | 2 | +77.9% | Positive/improving (Q3 adj FCF +57% YoY) | Buy/Moderate Buy | Rev +31.1%, platformization + AI product adoption driving bookings |
| HPE | 3 | +71.5% | Positive/improving (Q2 FCF $915M, +$1.8B YoY) | Moderate Buy/Buy | Rev +40%, FY FCF outlook raised to >=$3.5B on AI systems bookings |
| CRWD | 4 | +59.0% | Positive/improving (Q1 FCF $493M, +24.8% seq) | Strong Buy/Buy | Rev +26%, >27% of revenue converts to cash, Falcon-platform consolidation |
| NTAP | 5 | +64.4% | Positive/improving (FY FCF $1.869B, +40% YoY) | Hold | Rev +12.5%. Rating caveat: Hold with some minor sell-leaning sentiment vs. legacy-storage headwinds — not a clean pass, watch |
| ZBRA | 6 | +54.3% | Positive/improving (FY guide raised to >=$1.0B) | Buy | Best quarter in company history (EPS $6.35 vs $4.36 est, rev +20.4%). Flagged 26.5% move (08-04) — real Q2 beat, independently verified |
| CRL | 7 | +41.1% | Positive/flat ($21M YoY dip on working-capital timing) | Buy | Rev -2.7% (NA small-research-model demand weakness) but FY FCF guide raised to $400-420M — growth is the caveat here, not FCF |
| ANET | 8 | +30.6% | Positive/improving (TTM FCF $5.278B, +39.4% YoY) | Buy/Strong Buy | Rev +37.7%, AI-inference data-center networking demand |
| VLO | 9 | +23.1% | Positive/cyclically flat | Buy/Strong Buy | Rev +58%, net income +420%, tight refining capacity + Gulf Coast crude advantage |
| PYPL | 10 | +24.3% | Positive/improving ($7B TTM FCF) | A-grade (FMP), no Sell | $6B buyback authorized; rev +5%, EPS -1% YoY (transformation-spend margin compression) |
| BAX | 11 | +49.4% | Positive/improving (Q2 FCF $181M, up from $76M prior qtr) | Constructive, no Sell | Rev +5.0%, medical products/therapies demand |
| CSCO | 12 | +26.1% | Positive/flat | B-grade (FMP), no Sell | Rev +12% (record $15.8B), EPS +10%, hyperscaler AI-infra orders + core networking |
| CNC | 13 | +11.7% | Positive/rapidly improving (TTM FCF $8.97B, margin 2.9%->8.3%) | Constructive, no Sell | Rev +7.1%. Flagged 40% move — real guidance swing (verified prior weeks), verify thesis before entry |
| GRMN | 14 | +19.7% | Positive/improving (TTM FCF $1.60B, +19.3%) | Moderate Buy | Rev +9.0%, fitness/marine/aviation demand |
| MPC | 15 | +18.5% | Positive/flat (Q2 opcf $6.6B) | Moderate Buy | Rev +8.5%, elevated refining crack spreads |
| FFIV | 16 | +14.7% | Positive/flat-improving (Q3 FCF $281M) | Constructive, no Sell | Rev +11.0%, 8th consecutive quarter of double-digit product-revenue growth |
| STT | 17 | +19.2% | Positive/improving | Moderate Buy | Q2 rev $4.0B (all-time high, +17%), EPS +68% |
| NUE | 18 | +14.9% | Positive/improving (Q2 FCF $829M) | Buy | Rev +23.0%, pricing tailwinds + record shipment volumes |
| GEN | 19 | +34.1% | Positive/flat (Q2 FCF $476M, TTM FCF +26% to $1.52B) | Hold | Rev +11.0% |
| XYZ | 20 | +7.6% | Positive/aggressively improving (TTM FCF $3.26B, +172% YoY) | Strong Buy | Gross profit +31%, Cash App scaling + S&P 500 inclusion |
| URI | 21 | +18.1% | Positive/flat (H1 FCF -4.1% YoY on elevated equipment capex) | Buy/Overweight | Rev +11.8%, EPS +10.1%, record margins + raised guidance. Flagged 22.9% move (04-23) — real, verified prior weeks |
| MET | 22 | +21.8% | Positive/flat | Buy/Hold | Q2 PFOs +7%, adj EPS +20% to $2.43, 17% adjusted ROE |

**Sector-concentration cap:** semis + AI-hardware cluster (DELL, HPE, NTAP —
the only names from that group to clear momentum this week; AMD/MU/STX/
WDC/AMAT all failed the live momentum gate, continuing the pattern flagged
across every daily session this week) is 3 of 22 names (13.6%), well under
the ~40% cap — not a binding constraint this refresh. Distinct groupings
represented: IT hardware/storage (DELL, HPE, NTAP — 3), cybersecurity/
software (PANW, CRWD, GEN — 3), other IT hardware/networking/instruments
(ZBRA, ANET, CSCO, FFIV — 4), health care (CRL, BAX, CNC — 3), financials
(PYPL, STT, XYZ, MET — 4), energy (VLO, MPC — 2), consumer discretionary
(GRMN — 1), materials (NUE — 1), industrials (URI — 1) — 7 distinct GICS
sectors.

**Failed fundamentals this week (momentum passed, FCF/growth/rating did
not):**
- **FTNT** — Hold consensus with a notable and growing Sell/Strong Sell
  leaning fraction, including a recent downgrade to Strong Sell by DZ Bank,
  despite strong FCF (Q2 FCF more than tripled YoY to $966M) and rev
  +25.6% — valuation/timing-risk concerns, not a fundamentals miss.
- **HPQ** — consensus leans "Hold/Reduce" with 5 analysts issuing Strong
  Sell ratings, too bearish-skewed to clear the not-Sell/Strong-Sell bar,
  despite positive/improving FCF.
- **WST** — FCF trend is explicitly negative over the last few quarters
  ($128.0M H1 2026 vs. $160.0M prior year, on working-capital/capacity
  investment) despite strong rev +13.8%/EPS +28.8% growth — fails the core
  FCF criterion specifically.
- **TRV** — Hold consensus with a distinct Sell leaning (5 of 26 analysts,
  ~19%) on catastrophe-loss and AI-pricing-cycle valuation concerns.
- **FDS** — Hold consensus with a distinct Sell leaning (29% Sell + 7%
  Strong Sell, ~36% combined) on margin-compression and competitive
  concerns.
- **PAYX** — Hold consensus with a distinct Sell leaning (23-29% of
  analysts) on expected organic-growth deceleration and premium valuation.

**Sector-capped alternates** (passed momentum + fundamentals, held out only
by the 22-name cut line, not a fundamentals fail — the sector cap itself
was not binding this refresh): APH, IQV, DAL, ALL, PSX, DXCM, BBY, EXPE,
BNY, AXON, UAL, WSM, TER, TGT, CPAY, AIZ, DGX, GL, GPN, VEEV, STLD, ROST —
all confirmed positive/flat-or-better FCF + positive growth +
not-Sell/Strong-Sell consensus via this week's Gemini batches or direct FMP
ratings.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| MNKD | Biotech | Positive (Q2 rev +43% YoY to $109.4M, Furoscix-acquisition-driven; EPS -$0.06 miss on launch spend) | Polarized — see note | FUROSCIX ReadyFlow PDUFA resolved 07-24 (approved); MNKD-201 IPF readout is the next pipeline milestone, no firm date | No firm date yet for MNKD-201 (pipeline milestone, not imminent) | Not a single near-dated binary → standard 7.5% cap. Existing position was sized at the 5% binary cap ahead of the (now-resolved) PDUFA; no forced resize on an existing position | **Held position**, +2.0% unrealized. Rating remains polarized (Zacks/Weiss Sell vs. Mizuho/Wells Fargo bullish, per 07-24 refresh, unchanged this week). New watch item: momentum has turned decisively negative post-earnings (6M rel. return -42.8%, now below both 50d/200d MA) — not a thesis break (catalyst resolved, growth still positive) but worth tracking if it persists |
| RIGL | Biotech | Positive (Q2 2026 record revenue $78.7M beat, EPS $0.88 vs $0.21 consensus; FY26 guidance raised to $285-295M, excludes VEPPANU) | Consensus not Sell | VEPPANU (vepdegestrant) commercial launch, guided "mid-August 2026" on the 8/4 earnings call | ~5-8 trading days out as of 08-07 (approaching the 5-day gap-risk window) | Not a single regulatory binary → standard 7.5% cap ($7.5k); re-evaluate cap if the launch date firms up further | Momentum now clears the gate cleanly (3M rel. +44.4pp, above both MAs) after a strong post-earnings run. **Repeatedly failed the wide/illiquid-spread skip rule in prior sessions (7/27, 7/29, 8/3, 8/4)** — re-verify live liquidity before any entry, don't assume the spread has normalized |
| CGEM | Biotech | **Growth criterion is a judgment call** — pre-revenue, same treatment as prior weeks. Q2 2026 EPS -$0.81 vs -$0.80 consensus (immaterial miss, reported 08-06) | Strong Buy/Moderate Buy | zipalertinib NDA FDA-accepted (Breakthrough Therapy, target action **Feb 27, 2027** — confirmed, not imminent); CLN-049 cleared a positive End-of-Phase 1 FDA meeting 07-28, Phase 2 initiation guided Q3 2026 | No binary catalyst inside the 5-day window as of 08-07 — catalyst-light near-term period | Not yet a single near-dated binary → standard 7.5% cap | Balance sheet remains the strength (heavily de-risks near-term dilution vs. REPL, excluded again below). Momentum still clears cleanly (3M rel. +16.9pp, above both MAs) despite the quiet catalyst calendar |
| SVRA | Biotech | **Growth criterion is a judgment call** — pre-revenue, same treatment as CGEM/OCUL prior weeks | Strong Buy (8 of 8 analysts) | FDA PDUFA date for molgramostim (MOLBREEVI) in autoimmune PAP — Priority Review; the FDA's 3-month extension explicitly cited no safety/efficacy/manufacturing concerns. First-ever approved therapy for this indication if cleared | **2026-11-22** (Priority Review PDUFA) — ~3.5 months out, not within the 5-day gap-risk window yet | Not within the near-term binary window → standard 7.5% cap for now; re-cap to the 5% binary-catalyst tier as the PDUFA date approaches | **New this week.** Independently verified via WebSearch after a related candidate (SCPH, see below) from the same sourcing round proved to be a fabrication — extra scrutiny applied. $203M cash, runway into H2 2027. Momentum clears the gate (3M rel. +7.2pp, above both MAs) |

**Considered and dropped this week:**
- **FSTR** — dropped: now **fails the live momentum gate** (below the
  50-day MA, 3M rel. return -1.3%) despite a real Q2 earnings catalyst
  (08-10, pre-market) and passing fundamentals in the prior refresh — a
  genuine reversal in price action, not a data issue. Revisit post-earnings
  if momentum recovers.
- **CVLG** — dropped: **fails the live momentum gate** (below the 50-day
  MA, 3M rel. return ~flat at +0.2%), consistent with the margin-
  compression concern flagged in the 07-24 refresh (driver-wage inflation,
  equipment-cost inflation) now showing up in price action. No near-dated
  catalyst currently documented either (next scheduled event is a 09-04
  ex-dividend date, not catalyst-relevant).
- **SCPH (scPharmaceuticals)** — sourced this week's Gemini candidate round
  as a live "$304M standalone biotech" with a Q2 2026 print, but WebSearch
  confirms it was fully acquired by MannKind (MNKD — the bot's own held
  satellite position) in a deal that closed 2025-10-07; it is not an
  independent public company. Excluded as a **confirmed fabrication**, not
  a fundamentals fail — see the data-quality note above the Core table.
- **NVEE (NV5 Global)** — same sourcing round; Alpaca's bar history for
  this ticker stops in early August 2025, a full year stale relative to
  this screen, consistent with the merger the sourcing report itself
  half-described ("Acuren merger completion" catalyst). Excluded as
  unconfirmable / likely delisted-or-renamed.
- **ARVN, EYPT, XERS, WLDN, LMAT** — all sourced this week, all **fail the
  live momentum gate** (below the 50-day and/or 200-day MA, negative 3M
  relative return) despite strong headline fundamentals in some cases —
  e.g. ARVN's reported "+1,014% YoY revenue" is a one-off deferred-
  collaboration-revenue recognition (Pfizer/Rigel payments), not organic,
  and the price action doesn't confirm a real momentum signal. Momentum/
  volume confirmation is required per STEP 7c, not just a fundamentals
  pass — the research agent's candidate list is a starting point, not a
  pass, per the standing rule.
- **AVDL (Avadel)** — real momentum and growth, but the rating is
  explicitly "Hold, pending Alkermes merger finalization," not
  Buy-leaning, and the driving "catalyst" is M&A-completion rather than
  the strategy's intended catalyst types (FDA/regulatory decision,
  government contract, trial readout, confirmed price jump). Excluded as a
  poor fit, not a fundamentals fail.
- **HEES, MYRG, QURE, DFTX, MIRM, COGT** — all sourced this week with
  genuinely strong momentum/growth, but all now trade at $3.15B-$6.96B
  market cap, over the $300M-$3B satellite cap. Out on size, same as prior
  weeks' cap-based exclusions (PTGX, etc.) — the sourcing report itself
  flagged these as over-cap outliers included only for momentum-study
  purposes, not as tradeable candidates.
- **AMZN, LITE, CIEN, SNDK** (standing queued candidates, rechecked this
  refresh) — all still fail the momentum gate; see "Candidates Queued for
  Next Screen Refresh" above.
- **OCUL, KFRC, MLTX, PTGX, TILE, BXC, JBI, ORN, TWIN, REPL, QTTB** —
  no fresh research run on these this week (satellite sourcing focused on
  new candidates per STEP 7a); their 07-24-refresh exclusion reasoning
  stands unchanged. REPL remains a high-risk binary watch only, not
  tradeable, per the same existential-cash-burn reasoning as before.

**2-strike sub-sector cooldown status (updated 2026-08-07):** NONE active.
Biotech still at strike 1 of 2 (OCUL's 2026-07-23 stop-out) — no new
biotech loss this period (MNKD held throughout, not stopped out); one more
consecutive losing biotech satellite trade triggers a 2-week cooldown.
Industrials remains at 0 strikes.

### Week of 2026-07-24

Third weekly screen refresh (weekly-review workflow, run 2026-07-24 for the
market weeks ending Fri 2026-07-17 and Fri 2026-07-24 combined — **the
2026-07-17 refresh never ran or never persisted**, so this refresh covers
two full trading weeks of drift since 2026-07-12; see WEEKLY-REVIEW.md for
detail). Full ~500-name universe re-screened via fresh Alpaca bars. FMP's
daily quota was effectively exhausted before this session started (0/55
shortlisted names returned cashflow/growth data; only 5/55 returned a
rating) — core fundamentals validation came entirely from Gemini Deep
Research, batched 11 tickers/query, run in parallel. Momentum math is
Alpaca price data as usual and is unaffected by the FMP gap.

#### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| DELL | 1 | +100.9% | Positive/improving | Strong Buy/Moderate Buy | Record $4.1B Q1 FY27 OCF; rev +88%/EPS +214% on AI server demand. Flagged 33% single-day move (05-29) — real (verified prior weeks), not artifact |
| MU | 2 | +99.3% | Positive/improving | Buy | Memory supercycle; rev +346% Q3 FY26, $18.3B adj FCF, 84.6% gross margin |
| DDOG | 3 | +81.2% | Positive/improving | Buy | Rev +32%/EPS +18%, 4th consecutive quarter of accelerating growth. Flagged 31% move (05-07) — real (verified prior weeks) |
| HUM | 4 | +77.7% | Positive/improving | Hold | Rev +23.5%, $1.1B Q1 FCF. Momentum partly a rebound off the 2026-01-27 Medicare Advantage rate-shock crash (-20.7%, verified real news, outside the 3M/6M measurement window) — base-effect caveat, not pure organic momentum |
| PANW | 5 | +75.9% | Positive/improving | Strong Buy | Rev +31%, NGS ARR +60%, CyberArk acquisition |
| AMD | 6 | +74.0% | Positive/improving | Buy | Rev +38%/EPS +43%, record $2.6B Q1 FCF, Data Center +57%. Flagged 24% move — real (verified prior weeks) |
| FTNT | 7 | +70.2% | Positive/improving | Hold | Rev +20%/EPS +41%, record $1.01B FCF on AI-workload hardware demand |
| HPE | 8 | +63.3% | Positive/improving | Moderate Buy | Rev +40.6%, $915M Q2 FCF, full-year FCF target raised to >=$3.5B |
| CNC | 9 | +59.9% | Positive/improving | Buy/Hold | $4.17B Q1 FCF, revenue +7%. Flagged 40% move — real guidance swing (verified prior weeks), verify thesis before entry |
| STX | 10 | +53.7% | Positive/improving | Strong Buy | Rev +44%/EPS +115%, decade-high 31% FCF margin, mass-capacity storage cycle |
| CRWD | 11 | +53.4% | Positive/improving | Strong Buy | TTM FCF $1.43B (+39.5% YoY), TTM revenue $5.09B |
| DVA | 12 | +49.9% | Positive/flat | Hold | Rev +6%/EPS +23.2%, raised FY operating income guidance. Flagged 24% move — real (verified prior weeks) |
| NTAP | 13 | +44.5% | Positive/improving | Moderate Buy/Hold | Record $900M Q4 FCF (+40% YoY), 7 consecutive quarters of billings growth on AI all-flash demand. Flagged 22% move — real (verified prior weeks) |
| WDC | 14 | +39.7% | Positive/improving | Buy | Rev +45%(Q3)/+27%(Q1FY27), cloud storage demand, 1040bp gross margin expansion |
| URI | 15 | +38.2% | Positive/improving | Buy | Rev +12.7%, record Q2, $1.149B H1 FCF. Flagged 23% move (04-23) — real, confirmed Q1 earnings beat + guidance raise |
| MPC | 16 | +36.8% | Positive/flat | Moderate Buy/Buy | Rev +8.5%, $6.7B TTM FCF, elevated refining crack spreads |
| CVS | 17 | +36.1% | Positive/flat | Strong Buy/Buy | Rev +6.2%, FY cash flow guidance raised to >=$9.5B |
| AMAT | 18 | +35.7% | Positive/flat (TTM FCF -8.8% on heavy reinvestment) | Strong Buy | Rev +11%, gross margin crossed 50% for first time in 25 years |
| DOC | 19 | +31.4% | Positive/flat | Buy/Hold | Healthpeak REIT; $1.29B TTM adj FCF, modest +1.66% revenue pace — stable, slow-growing |
| BBY | 20 | +29.1% | Positive/improving | Hold | EPS +37%, rev +1.9%, FCF/share $7.62 TTM, early AI-electronics momentum |
| VLO | 21 | +26.5% | Positive/flat | Moderate Buy | Q1 rev $32.38B, EPS $4.22, elevated crack spreads |
| WST | 22 | +25.8% | Positive/flat | Buy | Rev +13.8% on GLP-1/biologics demand, EPS beat by ~14%. Flagged 23% move — real (verified prior weeks) |
| LLY | 23 | +24.9% | Positive/improving | Strong Buy (implied) | $3.01B Q1 FCF, 40% 3-yr FCF CAGR |
| ABBV | 24 | +24.4% | Positive/flat | Moderate Buy | Rev +12.4%, EPS guided +23.2% for Q2 |
| GE | 25 | +22.5% | Positive/improving | Moderate Buy/Strong Buy | GE Aerospace; robust commercial execution, operational efficiency gains |

**Sector-concentration cap applied:** semis + AI-hardware (DELL, MU, AMD,
HPE, STX, NTAP, WDC, AMAT) capped at 8 of 25 names (32%, under the ~40%
cap) — momentum ranked more names from this cluster (see "sector-capped
alternates" below) but the cap held at 8. Distinct groupings represented:
AI-hardware (8), cybersecurity/software (DDOG, PANW, FTNT, CRWD — 4),
health care (HUM, CNC, DVA, CVS, WST, LLY, ABBV — 7), industrials (URI,
GE — 2), energy (MPC, VLO — 2), real estate (DOC — 1), consumer
discretionary (BBY — 1).

**Failed fundamentals this week (momentum passed, FCF/growth/rating did
not):**
- **PSX** — negative FCF ($2.26B Q1 operating cash deficit), net income
  -57.5% YoY despite +6.9% revenue.
- **ADM** — negative FCF ($44M Q1 deficit), EBITDA -8% TTM, crush profits
  -69% YoY, Reduce/Neutral consensus.
- **TRV** — Hold consensus but heavily bearish-skewed distribution (5 Sell
  + 4 Strong Sell of 23 analysts, ~39% negative) plus flat/declining net
  premiums (-1.5%); EPS growth driven by a one-off drop in catastrophe
  losses, not a durable trend.
- **HPQ** — consensus leans "Hold/Reduce" with 4-5 active Sell/Strong Sell
  ratings depending on brokerage — too bearish-skewed to clear the
  not-Sell/Strong-Sell bar cleanly.
- **BAX** — negative FCF trend, Q2 consensus EPS guided -39% YoY, Zacks
  downgraded to Strong Sell alongside 4 other Sell ratings.
- **D (Dominion Energy)** — negative FCF (Q1 capex of $3.03B consumed
  operating cash flow), 8% Sell allocation.

**Sector-capped alternates** (passed momentum + fundamentals, held out only
by the semis/AI-hardware cap or the 25-name cut, not a fundamentals fail):
SJM, STT, TRGP, INCY, MET, UNH, AIZ, HWM, VTRS, ALL, EXPD, GWW, BNY, AAPL,
IBKR, JBHT, NSC, PM, MMM — all confirmed positive FCF + positive growth +
not-Sell/Strong-Sell consensus via this week's Gemini batches; none is a
sector-cap or fundamentals casualty, just below the cut line.

#### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| MNKD | Biotech | Positive (Q1 rev +15.1% YoY to $90.2M) | Moderate Buy/Buy, but polarized — see note | MNKD-201 IPF (idiopathic pulmonary fibrosis) inhaled-nintedanib readout; also quarterly commercial ramp of FUROSCIX ReadyFlow (approved 07-24) and pediatric Afrezza | No firm date yet for MNKD-201 (pipeline milestone, not imminent) | Not a single near-dated binary → standard 7.5% cap. Existing position was sized at the 5% binary cap ahead of the (now-resolved) PDUFA; no forced resize on an existing position | **Held position.** PDUFA risk fully resolved 07-24 (FDA approved). Rating caveat: highly polarized this week — Zacks downgraded to Strong Sell (07-07) and Weiss reiterated Sell (07-08), vs. Mizuho Outperform $7 PT and Wells Fargo Overweight $11 PT (both 05-07/02-27) — treat the "not Sell/Strong Sell" pass as thin, not clean, going forward |
| RIGL | Biotech | Positive (net product sales +26% YoY; TAVALISSE +31%, REZLIDHIA +31%, GAVRETO +7%) | Hold (3 Buy/2 Hold/1 Sell — consensus not Sell) | Q2 2026 earnings (TAVALISSE growth durability, SG&A control); VEPPANU (vepdegestrant) integration updates | Early-to-mid August 2026 (earnings, ~1-2 weeks out — outside the 5-day window as of today) | Not binary-regulatory → standard 7.5% cap ($7.5k) | Commercial-stage, real product revenue (unlike the pre-revenue biotech names) — cleanest growth-criterion pass of the biotech set. Passed above 200-day MA this week, traded to $41.59 intraweek. Institutional ownership 66.2% |
| CGEM | Biotech | **Growth criterion is a judgment call** — pre-revenue ($0 YoY), same treatment as OCUL's prior-week caveat | Strong Buy/Moderate Buy (1 Sell of 8-12 analysts) | Rolling NDA submission for zipalertinib (EGFR ex20ins NSCLC, partnered w/ Taiho, FDA Breakthrough Therapy) — Gemini's reported timing was internally inconsistent (cited both "Q1 2026" and an "August 6" Q1-earnings date, a data-quality flag, not a confirmed fact) | Unconfirmed/inconsistent per above — treat as imminent-but-unverified, re-check before sizing an entry | Not yet a single verified date → standard 7.5% cap, re-evaluate if a firm date is confirmed | Included on the strength of its balance sheet, not its growth: implied EV ~$256M vs ~$1.3B market cap, ~12.8-quarter cash runway heavily de-risks near-term dilution — the key distinction from REPL (excluded again this week, see below) which carries the same growth caveat with existential burn risk instead |
| FSTR | Industrials | Positive (Q1 net sales +23.9% YoY, EBITDA +183% YoY) | Hold (headline), but underlying PT revisions bullish (Sidoti $39->$46, SimplyWallSt $32.50->$40) | Specific federal/state contract awards (DART Silver Line $30.5M, VRE L'Enfant $25M federal funding, CA High-Speed Rail $3.5B JV sub-contract opportunity) + Q2 earnings early August | Contract flow ongoing; earnings early August 2026 | Not binary-regulatory → standard 7.5% cap ($7.5k) | L.B. Foster; leverage reduced from 2.5x to 1.2x gross leverage ratio YoY. Carryover holding candidate, re-verified this week — Q2 earnings will confirm the Rail segment's +38.4% growth isn't a one-off |
| CVLG | Industrials | Positive revenue (+15.9% YoY freight revenue, +14% total), but **earnings/margin declining** — adj. operating income -11.5% YoY in Q1, GAAP net income down, operating ratio deteriorated to 98.0% | Buy/Moderate Buy, 0 Sell/0 Strong Sell (Zacks upgraded Strong Sell->Hold->Strong Buy across Apr-Jul) | Q2 2026 earnings, **July 29 after market close** — inside the 5-trading-day window | 2026-07-29 | Earnings catalyst (not FDA/regulatory) → standard 7.5% cap per the established ORN/FSTR precedent, not the tightened 5% binary cap | Covenant Logistics; YTD momentum +111%+. **Live margin-compression concern**, not resolved: driver-wage inflation projected to consume 30-40% of early rate gains, equipment cost inflation, aging fleet (26mo vs 20mo prior year). Revenue growth clears the gate; earnings trend is the explicit risk to watch at the 07-29 print |

**Considered and dropped this week:**
- **OCUL** — stopped out 2026-07-23 (-15.23%, mechanical 15% trailing stop,
  no thesis break at the time). Regulatory thesis (AXPAXLI Q4 2026 NDA
  filing) is described as still intact per this week's research, but a new
  competitive risk emerged (REGENXBIO 5-year gene therapy data pressuring
  the wet-AMD competitive picture) and momentum has turned negative across
  every window since (1M -14.8%, 3M -10.8%, 6M -24.5%). Combination of
  fresh negative momentum, a new competitive-risk factor, and the recency
  of the stop-out argues for sitting out a re-entry this week rather than
  immediately re-adding — not a permanent exclusion, revisit if momentum
  stabilizes or a firm PDUFA date is set.
- **KFRC (Kforce)** — strong momentum (3M +65.8%) and a real earnings beat
  in the rearview (Q1 stock +44% on a return-to-growth quarter), but
  current YoY revenue growth is essentially flat (+0.1%) and the forward
  catalyst has no confirmed date ("late July/early August" Q2 earnings,
  unscheduled as of this research). Fails the spirit of the growth gate and
  the "specific, documented catalyst" bar — a momentum story, not a
  catalyst story, which is core-screen territory, not satellite's.
- **MLTX (MoonLake Immunotherapeutics)** — genuine near-term catalyst (BLA
  submission for sonelokimab in HS, end of September 2026, backed by
  strong Phase 3 data) but two red flags: an upsized, dilutive $200M equity
  offering priced at a discount just days after the positive data (June
  23), followed by concentrated C-suite insider selling (CFO, CEO, CSO all
  sold in the following weeks) — and unusually heavy analyst dissent (3
  Sell + 2 Strong Sell of 17 analysts, ~30% negative, well above the other
  candidates considered this week). 1-month momentum is negative (-8.8%)
  with a credible, documented negative cause (dilution + insider-selling
  optics), not just noise.
- **PTGX (Protagonist Therapeutics)** — real, near-term catalyst (Q3 2026
  PDUFA for rusfertide) but market cap ~$8.9B, far over the $300M-$3B
  satellite cap. Out on size, same as prior weeks' cap-based exclusions.
- **TILE (Interface)** — industrials, in-range cap ($1.69B), clean analyst
  ratings, but momentum too weak to differentiate (3M +15.5%, 6M +4.7%) and
  no specific dated catalyst, only soft "guidance improvement" language.
- **BXC (BlueLinx)** — in-range cap (~$470M) but negative 6-month momentum
  (-23.3%) and a deteriorating EBITDA-margin narrative (lowest Q2 margin
  since 2018); earnings 07-27 is a real date but the underlying trend is
  negative, not the setup satellite wants.
- **JBI (Janus International)** — in-range cap (~$736M) but negative
  momentum across 3M/6M (-4.0%/-26.0%) and confirmed downward
  revenue/earnings revisions from persistent self-storage-sector headwinds.
- **ORN** — dropped this refresh. Failed the wide/illiquid-spread skip rule
  in 3 straight trading sessions (07-21 stale ~$4-wide quote, 07-22 ~27%,
  07-24 ~31%, each reading worse), despite a real earnings catalyst
  (Q2, Jul 28) and passing momentum/fundamentals in prior weeks. Not a
  fundamentals exclusion — revisit if the quoted spread genuinely tightens.
- **TWIN** — dropped this refresh. Thesis confirmed broken as far back as
  2026-07-13 and re-confirmed 2026-07-21: a definitive reverse-merger/
  privatization of the legacy marine business into a nickel-mining shell
  (USFM Corp). Flagged unactioned for two weeks pending this refresh.
- **REPL (Replimune)** — re-considered, still excluded. Real near-term
  binary catalyst but pre-revenue with existential cash-burn risk per prior
  research (~$314M annual burn); the CGEM comparison above is the reason
  it's excluded again while CGEM is included — CGEM's balance sheet lacks
  the same existential-burn profile. Kept as a high-risk binary watch only,
  not tradeable.

**2-strike sub-sector cooldown status (updated 2026-07-24):** NONE active.
Biotech still at strike 1 of 2 (OCUL's 2026-07-23 stop-out); one more
consecutive losing biotech satellite trade triggers a 2-week cooldown.
Industrials remains at 0 strikes.

### Week of 2026-07-12

Second weekly screen refresh (weekly-review workflow, run 2026-07-12 for the
market week ending Fri 2026-07-10). Full ~500-name universe screened via
Alpaca bars for momentum; core fundamentals validated via Gemini Deep
Research. **Note on data source this week:** FMP's free tier hit a hard daily
"Limit Reach" on every endpoint mid-run (not the usual per-symbol allowlist
402 — the whole daily quota was exhausted), so this week's core FCF / growth /
rating validation came *entirely* from Gemini Deep Research, not FMP. Momentum
math is Alpaca price data as usual and is unaffected.

### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| DELL | 1 | +128.7% | Positive/improving | Buy | AI-infra inflection; FCF "exceptionally positive," 88% rev / 214% EPS growth last Q, $500 median PT. Flagged 33% single-day move — real (AI backlog re-rating), not artifact |
| MU | 2 | +121.3% | Positive/improving | Strong Buy | Memory supercycle; very wide bull/bear PT dispersion ($400–$2,200) reflects boom/bust debate |
| AMD | 3 | +124.7% | Positive/improving | Outperform | Daiwa cut Buy→Outperform on valuation after ~150% surge (PT raised $250→$500). Flagged 24% move — real |
| STX | 4 | +70.8% | Positive/improving | Moderate Buy | HDD upcycle; some Equal-Weight/Hold downgrades on cyclicality — watch pricing-power thesis |
| MRVL | 5 | +85.6% | Positive/improving | Buy | Data-center; high institutional conviction on FCF. Flagged 33% move — real |
| WDC | 6 | +61.4% | Positive/improving | Moderate Buy | HDD cyclical; some Hold/Neutral (GS, Susquehanna) but consensus anchored up |
| DDOG | 7 | +125.3% | Positive/expanding | Buy | FCF structurally expanding; ~25-27% FY26 rev guide. Flagged 31% move — real |
| HPE | 8 | +84.5% | Positive/improving | Buy | Zacks upgraded Hold→Strong Buy; GS PT $32→$79, RJ $29→$74 on AI networking |
| FTNT | 9 | +84.2% | Positive | Buy (mixed w/ Hold) | Flawless execution but priced-for-perfection; consensus "wait-and-see." Flagged 22% move — real |
| DVA | 10 | +43.5% | Positive | Hold (not Sell) | Dialysis; neutral/cautiously-optimistic consensus, reimbursement-pressure watch. Flagged 23% move — real |
| PANW | 11 | +84.1% | Positive | Moderate Buy | Execution unblemished but fwd P/E ~90x — mean-reversion risk on macro shock |
| AMAT | 12 | +40.4% | Positive/improving | Buy/Overweight | Overwhelming consensus; GAA + advanced-packaging beneficiary of AI hardware cycle |
| CRWD | 13 | +78.7% | Positive/expanding | Buy | Expanding FCF + GAAP profitability; steep EV/rev multiple the main caution |
| NTAP | 14 | +65.5% | Positive | Hold (not Sell) | Massive FCF but upside "efficiently priced in" — near-term constrained. Flagged 22% move — real |
| GLW | 15 | +1.4% | Positive | Buy/Outperform | Ranked on a very strong 6M (+107% rel) — 3M rel barely positive; JPM lone Neutral. Optical/AI |
| CNC | 16 | +68.3% | Positive (+$4B qtrly FCF) | Hold | Pivoted from unprofitable 2025 to cash-generative; Hold consensus wants sequential consistency. Flagged 40% move — real guidance swing, verify thesis before entry |
| TXN | 17 | +33.8% | Positive/surging | Hold→turning bullish | Wave of upgrades; thesis shifting to AI power-management boom + margin expansion |
| CSCO | 18 | +34.8% | Positive | Buy/Overweight | Blowout Q3 FY26; Zacks Strong Buy, BofA street-high $150 PT |
| LRCX | 19 | +24.3% | Positive | Buy (some Hold) | AI upside largely priced in; cautious downgrades + insider selling noted |
| KLAC | 20 | +23.0% | Positive | Moderate Buy | Upgrades on WFE supply constraints; expanding service revenue |
| MPC | 21 | +15.9% | Positive (normalizing) | Buy | Refining; FCF sequentially normalizing, much upside near PT already |
| CAT | 22 | +10.0% | Positive | Buy (mixed w/ Hold) | Priced for perfection — Michael Burry disclosed a first-ever short; execution excellent |
| GEV | 23 | +1.7% | Positive | Buy | Power/electrification; brief ~6.5% sympathy selloff on Siemens Energy downgrade, fundamentals sterling |
| VLO | 24 | +8.4% | Positive | Buy | Refining; persistent PT upgrades into Q2 print, operational leverage on cash generation |

**Held out pending manual data verification (corporate-action guard):**
- **SNDK** — screened #1 on a +432% 6-month relative return, but its Alpaca
  bar history shows an impossible ~45x rise ($41.82 Jun-2025 → $1,915.92
  Jul-2026) with no split adjustment. This is a data/corporate-action
  stitching artifact (SanDisk/WDC separation), **not** a real signal. Excluded
  from the tradeable list until the bar series is manually verified/corrected.
  VLO fills the 24th slot in its place.

**Considered and dropped this week** (logged for audit, not a blanket
exclusion for next week):
- **MRNA** — cleared the momentum gate but Gemini confirms a *negative* free
  cash flow profile ($4.2B annual adjusted cash burn); fails the core FCF
  criterion despite strong 6M momentum.
- **HUM** — Hold consensus with analysts unwilling to upgrade until margin
  recovery is proven; FCF trend not confirmably positive/improving. Treated as
  a fundamentals fail, not assumed-pass.
- **FFIV** — neutral-to-bearish consensus (BofA "Underperform," others
  Equal-Weight/Hold); fails the "not Sell-leaning / genuinely positive rating"
  bar despite a top-25 momentum score.
- **DOC (Healthpeak)** — REIT (FFO, not FCF — doesn't fit the core screen
  cleanly), neutral consensus (MS downgraded to Equal-Weight), and the weakest
  momentum among survivors.
- **EBAY** — neutral analyst sentiment + near-term Depop-integration EPS
  headwind; weakest momentum tier. Passed both gates marginally but cut for
  quality.
- **INTC, FLEX, VRT, ON, LITE, COHR, FIX, GNRC, CIEN, HOOD, Q, NXPI, PWR,
  AXON** — failed the momentum gate itself: each is either below its 50-day MA
  or has a *negative* 3M or 6M relative return vs SPY. Core rule #4 requires
  positive relative strength over **both** windows and price above both MAs.
- **Strong survivors just below the 24-name cut** (passed both gates, held as
  documented alternates, not on the tradeable list): ANET, TRGP, URI, STT,
  WST, IBKR, CVS, UNH, JBHT, CSX, CDNS, MNST, GWW, PSX, BEN, MGM.

**Concentration note:** ~18 of the 24 core names are semis / AI-hardware /
enterprise-tech — the momentum screen is heavily loading the AI supercycle
this week. MPC/VLO (energy), CAT/GEV (industrials) and DVA/CNC (healthcare)
are the only real diversifiers on the list. Size and correlation-manage
accordingly; a single AI-sector drawdown would hit most of this list at once.

### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| MNKD | Biotech | Positive (Afrezza + royalty revenue growing) | Buy (~$8.50 PT vs ~$4.09) | MNKD-201 IPF Phase clinical readout ("imminent"); pending FDA regulatory decisions on pipeline | Q3 2026 (window, not a single PDUFA date) | Not a single binary date → 7.5% cap ($7.5k). Clinical readout carries gap risk; a bad IPF print could gap the stock -30/-50% → ~$2.3-3.8k (2.3-3.8% of equity) | $1.26B cap (in range). Strong current momentum (1M +14.6%, 3M +59.8%; 6M -30% is stale). Legacy royalty floor + pipeline optionality |
| OCUL | Biotech | Flat/negative (legacy DEXTENZA rev down) — judgment call, see note | Strong Buy (>150% upside) | AXPAXLI (wet AMD) data at ASRS/OIS/HC Wainwright; Pre-NDA FDA meeting Q3; NDA filing Q4 | Conference data Jul 14–22, 2026 (imminent); no single PDUFA yet | Multi-stage, not single binary → 7.5% cap ($7.5k). Conference-data disappointment could gap -20/-40% → ~$1.5-3k. Re-cap to 5% if a firm PDUFA date is set | Carryover from last week. $2.23B cap, ~$666M cash (runway into 2028). Growth is the caveat — thesis is the regulatory catalyst + Strong Buy, not current top line |
| RIGL | Biotech | Positive (rising organic cash flow, commercial products) | Buy / re-rating | R289 Phase 1b dose-expansion readout (transfusion-dependent lower-risk MDS) + non-dilutive government validations | H2 2026 (window) | 7.5% cap ($7.5k). Readout gap risk; a miss could gap -20/-35% → ~$1.5-2.6k | ~$787M cap (in range). Strongest current momentum of the biotech set (1M +38.5%, 3M +39.5%). Commercial-stage — meets growth criterion cleanly, unlike the pre-revenue names |
| ORN | Industrials | Positive (backlog + J.E. McAmis M&A accretion) | Buy-leaning | Q2 2026 earnings; data-center + domestic maritime infrastructure buildout exposure | Jul 28, 2026 (earnings) | 7.5% cap ($7.5k). Earnings-miss gap ~-15/-25% → ~$1.1-1.9k | ~$668M cap (in range). Momentum 3M +16.2% / 6M +35.7% (1M flat on index-rebalance selling pressure — a headwind to watch) |
| FSTR | Industrials | Positive (15% sequential backlog surge) | Buy (PT $40–46 vs ~$42.55) | Q2 2026 earnings (backlog→revenue conversion); multimillion govt awards + rail safety tech | Mid-August 2026 (earnings) | 7.5% cap ($7.5k). Earnings-miss gap ~-15/-25% → ~$1.1-1.9k | L.B. Foster, ~$400-450M cap (in range). Strong momentum (3M +42%, 6M +54%); trading right at consensus PT — limited headroom to target |
| TWIN | Industrials | Positive (backlog $179.5M, FCF generation) | Positive | Fiscal Q4 2026 earnings; backlog execution + pricing discipline, short-covering potential | August 2026 (earnings) | 7.5% cap ($7.5k). Earnings-miss gap ~-15/-25% → ~$1.1-1.9k | Twin Disc, $340.7M cap (just above the $300M floor). Momentum 3M +25.7%, 6M +36.1% |

**Considered and dropped this week:**
- **REPL (Replimune)** — real, hard, near-term binary catalyst (FDA AdCom Jul
  30, PDUFA Aug 2, 2026) and strong momentum (1M +18.9%, 3M +86%), BUT it is
  pre-commercial/pre-revenue and fails satellite entry criterion #3 (positive
  YoY revenue/earnings growth). Gemini flags an *existential* $313.9M annual
  cash burn — "catastrophic equity destruction" if the AdCom/PDUFA fails. This
  is the exact overnight-gap profile the strategy warns against, on a name that
  doesn't clear the growth gate. Documented as a high-risk binary watch, kept
  **off** the tradeable list.
- **QTTB (Q32 Bio)** — huge momentum (3M +128%, 6M +237%) and a binary clinical
  catalyst, but market cap ~$213.5M is **below** the $300M satellite floor;
  also extreme volatility (81% single-day move in the lookback). Out on cap.
- **No additional industrials cleared cap + sector + momentum + a specific
  catalyst** beyond ORN/FSTR/TWIN. Per the Patience Rule, a focused list is a
  valid outcome — not forcing weaker names in.

**2-strike sub-sector cooldown status (updated 2026-07-23 11am):** NONE
active — but **biotech is at strike 1 of 2** after OCUL's 15% trailing-stop
exit today (2026-07-23, -15.23%, no thesis break — mechanical stop after a
multi-session drift; see TRADE-LOG.md). One more consecutive losing biotech
satellite trade triggers a 2-week new-entry cooldown in biotech. Industrials
remains at 0 strikes, no satellite industrials trade executed yet.

### Week of 2026-07-11 (first screen refresh — seeded ad hoc via `/screen-refresh`)

First real screen refresh (`/screen-refresh`, run ad hoc rather than waiting
for Friday, per its intended use). Full ~500-name universe screened via
Alpaca bars; FMP fundamentals validated where available (only ~6/60
shortlisted names cleared FMP without a 402), Gemini Deep Research used as
the documented fallback for the rest, batched ~9 tickers per query — see
the "Considered and dropped" notes under each sleeve below for what that
process excluded and why.

#### Core (S&P 500 momentum + FCF)

| Ticker | Momentum Rank | 3M Rel. Return vs SPY | FCF Trend | Analyst Rating | Notes |
|---|---|---|---|---|---|
| DELL | 1 | +133.5% | Positive/improving | Buy | Large single-day move flagged — sanity-checked, real (AI server demand re-rating), not a data artifact |
| MU | 2 | +121.7% | Positive/improving | Strong Buy | |
| STX | 3 | +69.8% | Positive/improving | Moderate Buy | |
| DDOG | 4 | +133.3% | Positive/improving | Buy (mixed w/ some Hold) | Large single-day move flagged — sanity-checked, real |
| WDC | 5 | +58.5% | Positive/improving | Moderate Buy | |
| MRVL | 6 | +72.4% | Positive/improving | Moderate Buy/Buy | Large single-day move flagged — sanity-checked, real |
| HPE | 7 | +83.9% | Positive/improving | Moderate Buy | |
| PANW | 8 | +98.2% | Positive/improving | Moderate Buy (recent downgrade to Hold noted) | Rating mixed — watch |
| FLEX | 9 | +65.9% | Positive/improving | Buy | Large single-day move flagged — sanity-checked, real |
| CRWD | 10 | +86.4% | Positive/improving | Buy | |
| CNC | 11 | +69.5% | Positive/improving (+367% TTM) | Buy | Large single-day move flagged — this one swung hard on real 2025-26 guidance news; verify current thesis before entry, don't trust the FCF% at face value |
| KLAC | 12 | +22.2% | Positive/improving | Moderate Buy | |
| LRCX | 13 | +21.8% | Positive/improving | Buy | |
| MPC | 14 | +16.3% | Positive/improving | Buy | |
| ANET | 15 | +15.8% | Positive/improving | Buy | |
| WST | 16 | +26.8% | Positive/improving | Strong Buy/Overweight | Large single-day move flagged — sanity-checked, real |
| CVS | 17 | +20.2% | Positive/improving | Buy | |
| VLO | 18 | +6.4% | Positive/improving | Moderate Buy | |
| JBHT | 19 | +12.2% | Positive/improving | Buy | Large single-day move flagged — sanity-checked, real |
| MNST | 20 | +17.5% | Positive/improving | Buy | |
| DAL | 21 | +17.7% | Positive/improving | Buy | |
| ELV | 22 | +22.5% | Positive/improving (+78.8% TTM) | Buy | |

**Considered and dropped that week:** AMAT, GLW, ON, AXON, CDNS, URI, IBKR,
COHR, TRGP (negative FCF / sell-leaning despite momentum); LITE, VRT, GEV,
CIEN (failed the both-windows momentum gate); FTNT, HUM, DVA, NTAP, TXN, AKAM,
CAT, BEN, STT, FIX, NXPI, MGM, DOC, BBY, CSX, HPQ, GEN (Gemini coverage too
thin/mixed to confirm — treated as unconfirmed).

#### Satellite (small-cap biotech / industrials)

| Ticker | Sub-sector | YoY Growth | Analyst Rating | Catalyst | Catalyst Date | Max Loss If Catalyst Fails | Notes |
|---|---|---|---|---|---|---|---|
| OCUL | Biotech | +0.81% YoY (legacy DEXTENZA revenue actually down 12.76% TTM) — weak/flat, see note | Strong Buy (~$27 avg PT vs ~$10 price) | AXPAXLI (wet AMD) data presentations at ASRS/OIS/HC Wainwright conferences Jul 14-22, 2026; Pre-NDA FDA meeting Q3 2026; NDA filing Q4 2026 | Jul 14-22, 2026 (conference data); no single PDUFA date yet — this is a multi-stage regulatory process, not one binary date | Not yet a single-date binary event — size per standard 7.5% satellite cap, not the 5% binary-catalyst cap, until a PDUFA date exists. Re-evaluate cap if a firm PDUFA date is set. | **Growth criterion is a judgment call, not a clean pass**: OCUL's own revenue growth is flat/negative — its investment case is the regulatory catalyst and Strong Buy rating, not current top-line growth. $2.23B market cap, $666.7M cash (runway into 2028). Included with this caveat rather than silently passed. |

**Considered and dropped that week:** CAPR (dated catalyst but negative
momentum), VERA (catalyst already resolved; cap at/over $3B), TTMI/ONDS (over
$3B cap and classified Technology, not Industrials). No industrials name
cleared cap + sector + momentum + catalyst together.

_(no prior real weeks before 2026-07-11 — the bot launched that week)_

**2-strike sub-sector cooldown status (updated 2026-11-06 11am):** BIOTECH blocked for new satellite entries until 2026-11-20 (MNKD -6.50% then RIGL -3.92%). Industrials: none.
