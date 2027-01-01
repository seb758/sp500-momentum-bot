# Weekly Review

Friday recaps, appended here. Also where the weekly watchlist screen-refresh
is logged (full mechanics in TRADING-STRATEGY.md → "Weekly Screen Refresh").

Template for each entry:

```
## Week ending YYYY-MM-DD

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $X |
| Ending portfolio | $X |
| Week return | ±$X (±X%) |
| S&P 500 week | ±X% |
| Bot vs S&P | ±X% |
| Core trades | N (W:X / L:Y / open:Z) |
| Satellite trades | N (W:X / L:Y / open:Z) |
| Win rate | X% |
| Best trade | SYM +X% (sleeve) |
| Worst trade | SYM -X% (sleeve) |
| Profit factor | X.XX |

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |

### Watchlist Refresh
- Core: N candidates added, N dropped (reason)
- Satellite: N candidates added, N dropped (reason) — link WATCHLIST.md

### What Worked
- ...

### What Didn't Work
- ...

### Key Lessons
- ...

### Adjustments for Next Week
- ...

### Overall Grade: X
```

---

## Week ending 2026-07-12

_(First weekly review. Market week ended Fri 2026-07-10; account was funded
and the initial watchlist seeded 2026-07-11. No trades placed yet — this is a
baseline/launch week.)_

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $100,000.00 |
| Ending portfolio | $100,000.00 |
| Week return | $0 (0.0%) |
| S&P 500 week | +1.23% (index closed 7,575.39, wk ending 07-10; via Gemini Deep Research) |
| Bot vs S&P | -1.23% (bot flat in cash, S&P advanced) |
| Core trades | 0 (W:0 / L:0 / open:0) |
| Satellite trades | 0 (W:0 / L:0 / open:0) |
| Win rate | n/a (no closed trades) |
| Best trade | n/a |
| Worst trade | n/a |
| Profit factor | n/a |

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
| — | — | — | — | — | No trades closed this week |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
| — | — | — | — | — | — | No open positions — 100% cash |

### Watchlist Refresh
- **Core: 24 names (was 22).** Re-screened the full ~500-name S&P universe on
  fresh Alpaca bars. New this week: STX, MU, AMD*, MRVL, WDC, DDOG, HPE, FTNT,
  AMAT, CRWD, NTAP, GLW, TXN, CSCO, CAT, GEV (mostly the AI-hardware/semis
  complex, which now dominates the momentum ranking). Retained: DELL, PANW,
  DVA, CNC, LRCX, KLAC, MPC, VLO. Dropped vs last week: ANET, WST, CVS, JBHT,
  MNST, IBKR, URI, TRGP, STT, BEN, MGM, CDNS all still pass but fell below the
  24-name cut (held as documented alternates); DAL, ELV dropped out of the top
  ranks. **MRNA** dropped on confirmed negative FCF; **HUM** dropped (FCF not
  confirmable); **FFIV/DOC/EBAY** cut on neutral/soft ratings. See
  WATCHLIST.md for the full added/dropped audit.
- **Satellite: 6 names (was 1).** Added MNKD, RIGL (biotech) and ORN, FSTR,
  TWIN (industrials — first industrials names to clear the screen); retained
  OCUL. Dropped: **REPL** (real Aug-2 PDUFA binary but pre-revenue, fails the
  growth gate — kept off the tradeable list as a high-risk watch), **QTTB**
  (cap ~$213M, below the $300M floor).
- **Data-source note:** FMP's free tier hit a hard daily "Limit Reach" on all
  endpoints mid-run, so core FCF/growth/rating validation came entirely from
  Gemini Deep Research this week (momentum math is Alpaca, unaffected).
- *AMD flagged: appeared last week's dropped list under thin coverage; this
  week Gemini confirmed positive FCF + Outperform, so it passes.

### What Worked
- Screening pipeline held up end-to-end despite FMP's full daily quota
  exhausting — the Gemini fallback carried the entire core fundamentals pass
  (55 tickers) without dropping candidates.
- Corporate-action guard did its job: caught **SNDK** ranking #1 on a bogus
  +432% 6M return (an impossible ~45x bar-series artifact from the SanDisk/WDC
  separation) and held it out instead of trading a data error.
- First industrials names (ORN, FSTR, TWIN) finally cleared the satellite
  screen — last week's list had none.

### What Didn't Work
- No capital was deployed while the S&P rose +1.23%, so the bot underperformed
  the benchmark by that amount for the week purely by being in cash. This is a
  launch-timing artifact (watchlist was only seeded 07-11), not a strategy
  failure — but it's the cost of not yet being invested.
- The core list is dangerously concentrated: ~18 of 24 names are
  semis/AI-hardware/enterprise-tech. A single AI-sector drawdown would hit most
  of the list simultaneously. Correlation risk is the dominant exposure right
  now.

### Key Lessons
- FMP free tier now has *two* failure modes: the known per-symbol allowlist
  402s **and** a hard daily total-quota "Limit Reach." Budget the Gemini
  fallback as the primary core-fundamentals path, not the exception.
- Background research fan-out needs the poller to run to completion in-process
  — a submitted-but-unpolled batch produces nothing. (Operational note for the
  workflow harness, not the strategy.)
- A momentum screen in a narrow, AI-led tape will pile into one correlated
  sector. The FCF/rating gate doesn't diversify it — position sizing and
  sleeve discipline have to.

### Adjustments for Next Week
- On the first pre-market run with capital, favor the *non-semi* core names
  (MPC, VLO, CAT, GEV, DVA, CNC) alongside the strongest 1-2 AI names rather
  than stacking correlated semis, to avoid a single-factor book.
- Verify/repair the SNDK bar series before it can be reconsidered; leave it off
  the tradeable list until then.
- Satellite: OCUL's AXPAXLI conference data (Jul 14-22) lands next week — watch
  for a gap either way; it's on the list but size per the 7.5% cap and the
  documented gap-risk note.
- No strategy-rule changes this week (only one week of live data; nothing has
  proven or failed itself for the 2-week threshold). Core risk caps untouched.

### Overall Grade: N/A — baseline/launch week
No trades to grade. Process executed correctly (screen refreshed, guardrails
fired, watchlist rebuilt); the only "result" is a -1.23% opportunity cost vs
the S&P from sitting in cash during the launch ramp. Judgment deferred to the
first week with live positions.

---

## Week ending 2026-07-24

**Coverage note — this entry spans TWO market weeks (2026-07-13 through
2026-07-24), not one.** The Friday 2026-07-17 weekly-review run never
happened (or ran and never persisted — `git log` shows no
weekly-review/watchlist-refresh commit between 0b2592c on 2026-07-12 and
this session): WATCHLIST.md's "Current" section was still dated "Week of
2026-07-12" going into today, meaning the bot traded off a screen nearly two
weeks stale for all of last week (2026-07-13 to 07-17) and this week
(2026-07-20 to 07-24). This is the single biggest process finding this
period — see "What Didn't Work" and "Adjustments" below. All trade activity
below is aggregated over the full two-week span since the last confirmed
review.

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $100,000.00 (per week-ending-2026-07-12 review) |
| Ending portfolio | $96,449.19 |
| Period return (2 weeks) | -$3,550.81 (-3.55%) |
| S&P 500, same 2 weeks (Fri 07-10 close to Fri 07-24 close) | -1.85% (7,575.39 -> 7,434.91, via Gemini Deep Research) |
| S&P 500, most recent week alone (07-17 to 07-24) | -0.31% (for reference only) |
| Bot vs S&P (2-week basis) | -1.70pp (bot underperformed) |
| Core trades | 4 (W:0 / L:2 / open:2) |
| Satellite trades | 2 (W:0 / L:1 / open:1) |
| Win rate (closed trades) | 0% (0/3) |
| Best trade (closed) | KLAC -6.62% (core) — least-bad of 3 closed trades; all 3 were losses |
| Worst trade (closed) | OCUL -15.23% (satellite) |
| Profit factor | 0.00 (gross profit $0 / gross loss $2,672.08) |

Income sleeve (SGOV/SPHY/EDGX) is not included in the trade/win-rate stats
above — it's not momentum/catalyst-screened and isn't subject to the weekly
trade caps (see TRADING-STRATEGY.md). Its only activity this period was the
initial rebalance (07-15) and routine cash-floor sweeps (07-16 x2, 07-17,
07-21, 07-23, 07-24) — no P&L signal there worth grading.

Excluded from the stats above: the 2026-07-13 O/SPHY/EDGX "anomaly" open
positions and their same-day cleanup close (net -$1.30) — explicitly
flagged in TRADE-LOG.md as unauthorized/off-watchlist, not a strategy trade.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| AMD | core | $512.301053 | $465.934211 | -$880.97 (-9.05%) | 10% GTC trailing stop, filled 2026-07-17 09:38 ET, ahead of a NAND-oversupply/capex-deferral semis selloff |
| KLAC | core | $220.389778 | $205.80 | -$656.54 (-6.62%) | 10% GTC trailing stop, filled 2026-07-17 09:38 ET, same selloff (WFE-supply-constraint thesis hit by the same narrative) |
| OCUL | satellite | $9.89 | $8.383267 | -$1,134.57 (-15.23%) | 15% GTC trailing stop, filled 2026-07-23 09:51 ET, after a multi-session drift with no negative catalyst news — mechanical stop, not a thesis break. First satellite loss; biotech 2-strike tracker now at strike 1/2 |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| HPE | core | $47.27 | $47.69 | +$88.20 (+0.89%) | 10% trailing, trigger $44.712 (hwm $49.68) |
| MU | core | $966.531 | $920.2367 | -$462.94 (-4.79%) | 10% trailing, trigger $869.481 (hwm $966.09) |
| MNKD | satellite | $4.00 | $4.05 | +$60.75 (+1.25%) | 15% trailing, trigger $3.5955 (hwm $4.23) |
| EDGX | income | $26.78 | $26.2162 | -$420.59 (-2.11%) | 5% trailing, trigger $25.479 (hwm $26.82) |
| SGOV | income | $100.591143 | $100.6377 | +$6.24 (+0.05%) | 5% trailing, trigger $95.608 (hwm $100.64) |
| SPHY | income | $23.36 | $23.18 | -$154.08 (-0.77%) | 5% trailing, trigger $22.2015 (hwm $23.37) |

All 6 open positions confirmed carrying live GTC trailing stop orders via
`alpaca.sh orders open`, none missing. Week-end exposure: core $19,217.27
(19.93% of equity), satellite $4,920.75 (5.10%), income $52,895.13 (54.84%),
cash $19,416.04 (20.13%, above the 20% floor).

### Watchlist Refresh
- **Core: 25 names (was 24, but the prior list was ~2 weeks stale — see
  coverage note above).** Full ~500-name universe re-screened on fresh
  Alpaca bars. FMP's daily quota was effectively exhausted before this
  session started (0/55 shortlisted names returned cashflow/growth; only
  5/55 returned a rating) — core fundamentals validation came entirely from
  Gemini Deep Research this week, batched 11 tickers/query. Momentum math
  (Alpaca) unaffected. New this week: DDOG, HUM, PANW, FTNT, CNC, DVA,
  NTAP, WDC, URI, MPC, CVS, DOC, BBY, VLO, WST, LLY, ABBV, GE — largely
  names either newly clearing the momentum+FCF gate or promoted off last
  cycle's "documented alternates" bench. Retained: DELL, MU, AMD, HPE, STX,
  CRWD, AMAT. Dropped vs the prior (07-12) list on failed fundamentals this
  week specifically: none of the 07-12 names failed outright, but FTNT,
  TXN, CSCO, LRCX, KLAC, CAT, GEV and the rest of the 07-12 list fell out
  of the top-25 cut on momentum re-ranking (KLAC/LRCX in particular now
  fail the momentum gate outright post the 07-23 semi selloff, consistent
  with this week's live market-open findings). Six names failed
  fundamentals this pass and are logged as such (not just cut-line
  casualties): PSX, ADM, TRV, HPQ, BAX, D — see WATCHLIST.md for the
  specific negative-FCF/growth/rating reasons on each.
- **Satellite: 5 names (was 6).** Added CVLG, CGEM. Retained MNKD (held),
  RIGL, FSTR. Dropped: **OCUL** (stopped out 07-23, thesis technically
  intact but momentum turned negative across every window plus a new
  REGENXBIO competitive-risk factor — sitting out a re-entry this week, not
  a permanent exclusion), **ORN** (three straight sessions failing the
  illiquid-spread skip rule, worsening each time — a liquidity exclusion,
  not fundamentals), **TWIN** (confirmed broken thesis, reverse-merger into
  a mining shell, flagged unactioned for two weeks pending this refresh).
  Considered and dropped from this week's fresh candidate search: KFRC
  (near-flat YoY growth, no dated catalyst), MLTX (dilutive equity raise +
  concentrated insider selling right after positive trial data, heavy
  Sell-rating dissent), PTGX (market cap ~$8.9B, over the $3B cap), TILE/
  BXC/JBI (weak or negative momentum). REPL re-considered and still
  excluded (existential cash-burn risk vs. CGEM's much stronger balance
  sheet, the reason CGEM cleared this week and REPL still doesn't).
- **Core sector mix (25 names):** semis/AI-hardware cluster (DELL, MU, AMD,
  HPE, STX, NTAP, WDC, AMAT) held at 8/25 (32%, under the ~40% cap) despite
  momentum ranking more names from that cluster — see "sector-capped
  alternates" in WATCHLIST.md. Cybersecurity/software 4 (DDOG, PANW, FTNT,
  CRWD), health care 7 (HUM, CNC, DVA, CVS, WST, LLY, ABBV), industrials 2
  (URI, GE), energy 2 (MPC, VLO), real estate 1 (DOC), consumer
  discretionary 1 (BBY) — 6 distinct GICS sectors represented, concentration
  risk meaningfully better distributed than the 07-12 list's ~18/24
  AI-adjacent skew.
- **Candidate queue rechecked:** CRDO, VICR, SEZL, DAVE, PACS, STRL
  confirmed not S&P 500 constituents (core-ineligible) and don't fit the
  satellite sector box. LITE and CIEN both still fail the momentum gate a
  second time running. SNDK still excluded (now fails on price vs. 50-day
  MA regardless of the prior corporate-action data concern). No changes to
  the queue.

### What Worked
- Mechanical stop discipline held on every closed trade this period (AMD,
  KLAC, OCUL) — all three exited via a real GTC trailing-stop fill, no
  manual override, no averaging down, no mental stops.
- Buy-side gate and sleeve caps were never breached: every position sized
  within its cap (core <=20%/position, satellite <=7.5% standard / 5%
  binary-catalyst), satellite total exposure stayed under the 20% sleeve
  cap all period, and MNKD was correctly sized at the tightened 5%
  binary-catalyst cap ahead of its PDUFA date.
- MNKD's satellite catalyst thesis resolved positively: the FDA approved
  FUROSCIX ReadyFlow Autoinjector on 2026-07-24, ahead of the 07-26 PDUFA
  target — the documented-catalyst entry process worked as designed.
- The 2-strike sub-sector tracker and the 20%-cash-floor rule both fired
  correctly when tested (OCUL's stop-out correctly logged as biotech strike
  1/2; both cash-floor breaches below were caught and corrected the same or
  next session, never left unresolved).
- A Gemini Deep Research fabrication (see below) was correctly NOT acted on
  — the pre-market session flagged it as unconfirmed and only treated MNKD's
  PDUFA as resolved after independent multi-source WebSearch confirmation
  at 11am. The data-quality guard did its job on a real, live-money-relevant
  case.

### What Didn't Work
- **The 07-17 weekly watchlist refresh never ran or never persisted.**
  WATCHLIST.md's "Current" section was still dated "Week of 2026-07-12"
  through all of this period — the bot traded off a screen up to 12 calendar
  days stale. No rule was technically broken (all traded names were still on
  the 07-12 list), but this is a real process failure: the strategy requires
  a fresh weekly screen, and one full cycle was silently skipped.
- **Two market-open sessions (07-16, 07-17) executed real fills and live
  stop orders on Alpaca but terminated before writing to TRADE-LOG.md /
  RESEARCH-LOG.md or committing.** Both had to be reconstructed after the
  fact from Alpaca order history by the following 11am session. For several
  hours on each of those two days, live positions existed with no entry in
  this repo's audit trail.
- **The SGOV pre-buy funding sweep was skipped twice, by the same
  mechanism, in the same period:** the 07-21 MNKD buy and the 07-24 MU buy
  were both funded from literal cash instead of a pre-buy SGOV sweep,
  dropping cash to 15.02% and 10.07% of equity respectively (real breaches
  of the 20% floor, not the expected momentary same-trade dip) until caught
  and corrected the same session. Same root cause both times: the
  funding-sweep check only fires when literal cash is short of the order
  cost, not when the trade would push post-trade cash below the floor.
- **Gemini Deep Research reliability kept degrading.** Output truncation was
  effectively constant this period (07-13 through 07-24, nearly every
  session), and on 07-24 pre-market it escalated from truncation to outright
  fabrication — Gemini reported MNKD's PDUFA as "Approved" citing a URL that
  contained no such release, on a position actively held into a weekend gap.
  Correctly caught and not acted on (see "What Worked"), but it's a step up
  in severity from prior sessions' pure content-dropping.
- **ORN's illiquid spread failed the wide-spread skip rule in 3 straight
  sessions** (07-21 stale ~$4-wide quote, 07-22 ~27%, 07-24 ~31%, each
  reading worse) despite sitting inside its Jul 28 earnings catalyst window.
  Never traded, but repeatedly re-evaluated at research cost for no result.
- **TWIN's thesis-broken status (reverse-merger/privatization into a mining
  shell, confirmed as early as 07-13 and re-confirmed 07-21) sat on the
  "current" watchlist unaddressed** because no refresh ran to drop it.

### Key Lessons
- A missed Friday refresh isn't a no-op — it silently lets the watchlist run
  stale for a full trading week with no error raised anywhere. Worth an
  explicit persistence check (e.g. confirm the refresh commit landed on
  main) before a weekly-review run is considered complete, so a skipped or
  failed run is caught immediately rather than discovered the following
  Friday.
- The two "reconstructed from Alpaca" incidents point at a session
  finishing its trading steps but terminating before its own logging/commit
  steps run. That's a real risk independent of strategy quality: a session
  that never gets a downstream reconstruction pass would leave live,
  unstopped-looking positions with zero audit trail.
- A Gemini fabrication on a specific binary-outcome claim (not just missing
  content) is materially more dangerous than truncation — it can only be
  caught by independent verification, not by noticing something is absent.
  Treat any Gemini-reported resolution of a binary catalyst as unconfirmed
  until corroborated by a second, independent source before acting on it.
- The Income sleeve's pre-buy funding-sweep rule is currently checked
  against the wrong condition ("is literal cash short of the order cost")
  instead of the one that actually matters ("would post-trade cash fall
  below the 20% floor") — it has now failed the same way twice. Fixing the
  TRADING-STRATEGY.md wording in this commit (see below).

### Adjustments for Next Week
- Watchlist refresh is caught up as of this session (see Watchlist Refresh
  below) — confirm next Friday's run actually lands on main before ending.
- Clarified TRADING-STRATEGY.md's Income-sleeve funding-sweep trigger to
  check post-trade cash against the 20% floor pre-trade, not just whether
  literal cash covers the order cost (see strategy-doc change note below).
  This is a mechanics/wording fix, not a change to risk tolerance.
- Drop ORN and TWIN from the satellite watchlist this refresh (see
  Watchlist Refresh below) — ORN for three straight illiquid-spread misses,
  TWIN for its confirmed broken thesis.
- Continue monitoring MU (semis-selloff-driven drawdown, -4.79% unrealized,
  analysts still Strong Buy, no thesis break yet) and HPE/MNKD (both
  currently in gain).
- No core risk-cap changes (sleeve %, stop widths) — two weeks of live data
  isn't enough to justify touching stop widths or position caps, and this
  period's shortfalls were process/execution bugs, not a sign the risk
  parameters themselves are wrong.

### Overall Grade: C
Process discipline on live risk management was solid — every stop fired
mechanically, every cap was respected, and the one live data-integrity
scare (the Gemini MNKD fabrication) was caught before it could cause a bad
decision. But the period's actual results were weak (0% win rate on 3
closed trades, -3.55% vs the S&P's -1.85% over the same two weeks) and, more
importantly, two structural process failures went undetected for most of
the period: a full missed watchlist refresh (a real rule-adherence risk,
even though no traded name ended up violating it) and a twice-repeated
funding-sweep bug. A rough two weeks for the broader market (AI-capex
selloff, new tariffs, a 10Y yield spike to an 18-month high) explains some
of the drawdown, but not the process gaps. Grade reflects that mix: neither
a clean pass nor a rule violation, but real operational debt that needs to
close out before it compounds.

---

## Week ending 2026-08-07

**Coverage note — this entry spans TWO market weeks (2026-07-27 through
2026-08-07), not one.** The Friday 2026-07-31 weekly-review run never
happened or never persisted — WATCHLIST.md's "Current" section and
WEEKLY-REVIEW.md's most recent dated entry were both still "2026-07-24"
going into this session, meaning the bot traded off a screen 14 calendar
days stale for the back half of this period. This is the second time this
exact failure mode has occurred (the first was 7/17, caught up in the
7/24 review) — see "What Didn't Work" below. All trade activity below is
aggregated over the full two-week span since the last confirmed review.

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $96,449.19 (per week-ending-2026-07-24 review) |
| Ending portfolio | $96,078.42 |
| Period return (2 weeks) | -$370.77 (-0.38%) |
| S&P 500, same 2 weeks (Fri 07-24 close to Fri 08-07 close) | +4.62% (index closed 7,754.28, via Gemini Deep Research; note: last week's cited 07-24 close of 7,434.91 implies +4.30% by direct arithmetic — a ~0.3pp discrepancy between Gemini's stated headline figure and the two point-in-time levels it separately cited across the two sessions; flagging per the data-quality guard rather than silently picking one, direction and magnitude both clearly a strong rally either way) |
| Bot vs S&P (2-week basis) | -5.00pp (bot underperformed) |
| Core trades | 2 (W:0 / L:2 / open:0) |
| Satellite trades | 0 new (MNKD carried over from before this period, held throughout, no new entries/exits — 1 open) |
| Win rate (closed trades) | 0% (0/2) |
| Best trade (closed) | HPE -5.71% (core) — least-bad of 2 closed trades, both losses |
| Worst trade (closed) | MU -10.05% (core) |
| Profit factor | 0.00 (gross profit $0 / gross loss $1,538.75) |

Income sleeve (SGOV/SPHY/EDGX) is not included in the trade/win-rate stats
above — it's not momentum/catalyst-screened and isn't subject to the weekly
trade caps. No Income-sleeve trades this period (no Core/Satellite sell
triggered a sweep-back, and no buy triggered a pre-trade funding sweep) —
cash drifted below the 20% floor as a result, see "What Didn't Work."

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| MU | core | $966.531 | $869.37 | -$971.61 (-10.05%) | 10% GTC trailing stop, filled 2026-07-27T14:26:22Z (10:26am ET), trail from hwm $966.09. Sector-wide semis/AI-hardware selloff, no company-specific negative catalyst (analysts still Strong Buy); second consecutive week this cluster stopped out (following the week-ending-07-24 MU loss) |
| HPE | core | $47.27 | $44.569333 | -$567.14 (-5.71%) | 10% GTC trailing stop, filled 2026-07-28T13:35:18Z (9:35am ET), trail from hwm $49.68. Continuation of the same sector-wide semis/AI-hardware rout, no company-specific news. Third consecutive mechanical core stop-out in the same cluster (MU week-ending-07-24, MU 07-27, HPE 07-28) — core sleeve reduced to zero open positions and stayed there for the rest of the period (10 consecutive trading sessions through 08-07) |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| MNKD | satellite | $4.00 | $4.08 | +$97.20 (+2.00%) | 15% trailing, trigger $3.59975 (hwm $4.235) |
| EDGX | income | $26.78 | $27.1851 | +$302.20 (+1.51%) | 5% trailing, trigger $25.9255 (hwm $27.29) |
| SGOV | income | $100.631425 | $100.485 | -$46.33 (-0.15%) | 5% trailing, trigger $95.684 (hwm $100.72) |
| SPHY | income | $23.36 | $23.28 | -$68.48 (-0.34%) | 5% trailing, trigger $22.2015 (hwm $23.37) |

All 4 open positions confirmed carrying live GTC trailing stop orders via
`alpaca.sh orders open`, none missing. Week-end exposure: core $0.00 (0.00%
of equity), satellite $4,957.20 (5.16%), income $72,004.52 (74.94%), cash
$19,116.70 (19.90%, below the 20% floor — see "What Didn't Work").

### Watchlist Refresh
- **Core: 22 names (was 25).** Full ~500-name universe re-screened on
  fresh Alpaca bars (S&P 500 list sourced from a GitHub-hosted dataset —
  see data-quality note below). FMP 402'd on cashflow/growth for
  effectively the entire ~50-name shortlist (only 5/50 — PYPL, CSCO, DAL,
  UAL, TGT — returned a usable rating directly); core fundamentals
  validation came almost entirely from Gemini Deep Research, batched ~10
  tickers/query, run in parallel. New this week (13 names): ZBRA, CRL,
  ANET, PYPL, BAX, CSCO, GRMN, FFIV, STT, NUE, GEN, XYZ, MET. Retained (9):
  DELL, PANW, HPE, CRWD, NTAP, VLO, CNC, MPC, URI. Dropped from the prior
  25-name list (16): MU, DDOG, HUM, AMD, STX, DVA, WDC, CVS, AMAT, DOC,
  BBY, LLY, ABBV, GE — all fell below this week's momentum cut or failed
  the live gate outright (MU/AMD/STX/WDC/AMAT in particular have now
  failed the momentum gate on every live session check this week, per
  daily research-log notes); plus **FTNT** and **WST**, which passed
  momentum but failed fundamentals specifically this week (FTNT: Hold
  consensus with a growing Sell/Strong Sell lean including a DZ Bank
  downgrade; WST: FCF trend turned explicitly negative over the last few
  quarters). See WATCHLIST.md for the full ticker-by-ticker audit,
  including 6 names that failed fundamentals this week (FTNT, HPQ, WST,
  TRV, FDS, PAYX) and 22 "sector-capped alternates" held out only by the
  cut line.
- **Satellite: 4 names (was 5).** Added **SVRA** (new). Retained MNKD
  (held), RIGL, CGEM. Dropped **FSTR** and **CVLG** — both now fail the
  live momentum gate (FSTR below its 50-day MA despite its real 08-10
  earnings catalyst; CVLG flat/below its 50-day MA, consistent with the
  margin-compression concern flagged in the 07-24 refresh materializing in
  price action).
- **Data-quality catch:** this week's Gemini satellite-candidate sourcing
  round surfaced two tickers — **SCPH** and **NVEE** — presented as live,
  independently-tradeable small/mid-cap candidates with fabricated-looking
  Q2 2026 detail. Both were disproved before being added: SCPH
  (scPharmaceuticals) was fully acquired by MannKind — the bot's own held
  MNKD position — in a deal that closed 2025-10-07 and is no longer an
  independent public company; NVEE (NV5 Global)'s Alpaca bar history stops
  in early August 2025, a full year stale, consistent with an
  unmentioned-but-real merger/delisting. Neither would have been caught
  without the independent Alpaca price-history cross-check STEP 7c
  requires — a concrete instance of exactly the failure mode the
  data-quality guard exists to catch, not a hypothetical one. Full detail
  in WATCHLIST.md.
- **Core sector mix (22 names):** IT hardware/storage 3 (DELL, HPE, NTAP),
  cybersecurity/software 3 (PANW, CRWD, GEN), other IT hardware/networking/
  instruments 4 (ZBRA, ANET, CSCO, FFIV), health care 3 (CRL, BAX, CNC),
  financials 4 (PYPL, STT, XYZ, MET), energy 2 (VLO, MPC), consumer
  discretionary 1 (GRMN), materials 1 (NUE), industrials 1 (URI) — 7
  distinct GICS sectors. The semis/AI-hardware cluster (DELL, HPE, NTAP)
  is only 3 of 22 names (13.6%) — the lowest concentration of any refresh
  to date (32% on 07-24, ~72% at launch) — but this is a direct
  consequence of AMD/MU/STX/WDC/AMAT all failing the live momentum gate
  this week, not a deliberate diversification choice; if that cluster's
  momentum recovers, expect the concentration to climb back toward the cap
  at the next refresh.

### What Worked
- Mechanical stop discipline held again on both closed trades (MU, HPE) —
  real GTC trailing-stop fills, no manual override, no averaging down, no
  mental stops.
- MNKD navigated a genuine overnight gap-risk event (Q2 2026 earnings,
  08-05 after close, no stop protection over the print) without incident:
  held through per documented, repeatedly-reconfirmed rationale (FUROSCIX
  PDUFA catalyst already resolved 07-24, not a re-triggered binary), drew a
  soft-print dip to -6.46% intraday on 08-06, and recovered to +2.00%
  unrealized by week end — the "hold through, don't force-react" call was
  vindicated.
- The Patience Rule held under real pressure: core sleeve stayed at zero
  new trades for 10 straight sessions despite DELL/DDOG/PANW/FTNT/CRWD
  live-passing the momentum gate on multiple days, because fundamentals
  couldn't be freshly verified (stale watchlist + FMP allowlist gaps +
  Gemini truncation) — the bot did not force an entry off unverified data.
- Every session's risk sweep (all 4 open positions, GTC stops, 2-strike
  tracker, cash floor) was logged in full even through the persistence gap
  — the audit trail itself never broke down, even though the watchlist
  refresh did.

### What Didn't Work
- **Second consecutive missed Friday watchlist refresh (07-31).** The
  week-ending-07-24 review's own "Key Lesson" was to add "an explicit
  persistence check... before a weekly-review run is considered complete,
  so a skipped or failed run is caught immediately." That did not prevent
  a second miss three weeks later — WATCHLIST.md sat 14 calendar days
  stale by today, and no session flagged it as more than a recurring
  research-log footnote until this review. This is now a demonstrated
  pattern (7/17 and 7/31 both missed within a 4-week span), not a one-off.
- **Gemini Deep Research truncation, now 5 consecutive weeks unresolved
  (since 2026-07-12).** Every pre-market run in this period lost
  significant structured content — VIX/futures, econ calendar, and
  per-ticker checks were repeatedly dropped, sometimes entirely (08-05,
  08-06 captured almost no structured sections). WebSearch fallback
  covered the decision-relevant gaps each day, so no bad trade resulted,
  but the persistent coverage gap materially contributed to core staying
  un-invested: several sessions could not confirm fresh fundamentals on
  live-momentum-passing names (DELL, DDOG, PANW, FTNT, CRWD) because
  Gemini's per-ticker section was the mechanism meant to supply that
  confirmation. Flagged as needing "an actual fix" in at least four
  separate daily research-log entries (08-04 through 08-07) before this
  review — see Key Lessons and Adjustments.
- **Semis/AI-hardware sector concentration risk materialized exactly as
  warned in the week-ending-07-24 review.** MU (07-27) and HPE (07-28)
  both stopped out mechanically on sector-wide (not company-specific)
  drawdown — the third and fourth such mechanical stop in the same
  cluster in three weeks (MU week-ending-07-24, MU 07-27, HPE 07-28). Core
  sleeve then sat at zero positions for 10 consecutive trading sessions
  through the end of this period.
- **The bot underperformed the S&P 500 by roughly 5 percentage points this
  period** (-0.38% vs +4.62%), driven almost entirely by sitting at 0%
  core exposure through a strong two-week rally (Fed-cut repricing on a
  weak jobs report, mega-cap software/AI strength), compounded by locking
  in two core losses on the way in. This is the direct, quantified cost of
  the concentration-driven stop-outs plus the process gaps (stale
  watchlist, degraded research pipeline) that prevented a timely,
  verified re-entry.
- **A new, broader wide/illiquid-spread pattern emerged 08-05/08-06**:
  normally-liquid mega-caps (CRWD, PANW, DDOG, FTNT) tripped the
  wide-spread skip rule at the open alongside the usual thin small/mid-cap
  names (RIGL, CGEM) — a session note flagged this as possibly an
  IEX-feed thin-top-of-book pattern at the opening auction, not yet
  root-caused. Worth monitoring for recurrence; if it persists, it is
  independently blocking core entries, not just satellite ones.
- **Cash floor sat below 20% (19.89%-19.98%) for roughly the back half of
  this period**, purely from price drift on existing positions, with no
  Core/Satellite trade to trigger the SGOV funding-sweep mechanism (which
  the strategy document specifies as pre-trade-only, not a standalone
  rebalance trigger). Flagged in at least 6 separate session notes across
  08-04 through 08-07 without correction — a structural gap, not an
  oversight in any single session.

### Key Lessons
- A documented mitigation that is never actually executed provides no
  protection: the 07-24 review's proposed "explicit persistence check" did
  not stop a second consecutive missed refresh. A real fix needs to change
  what a daily session *does* when it finds the watchlist stale beyond a
  threshold (e.g., treat >7-calendar-days-stale as a hard escalation in
  the pre-market report, not a routine footnote), not just add another
  reminder to check.
- Repeatedly flagging an unresolved data-quality issue without anyone
  actually changing the mechanism produces the same outcome every time.
  The Gemini truncation problem was correctly diagnosed early (too much
  requested content in one blocking `research` call) and the fix was
  named explicitly in session notes ("prompt restructuring / splitting
  into smaller calls") but never implemented, because the daily pre-market
  workflow's Gemini call pattern lives in `.claude/commands/pre-market.md`
  / `routines/pre-market.md`, outside this weekly-review session's file
  scope (STEP 11 only commits specific `memory/` files). Recording the
  concrete fix here so it's actionable by whichever session next has
  write access to those files: split the single consolidated pre-market
  `research` call into 2 smaller parallel `submit`+`poll` calls (e.g. one
  for macro/VIX/econ-calendar + held-position checks, one for the core
  watchlist's per-ticker checks), each of which fits comfortably under
  the truncation threshold that's been triggering for 5 weeks running.
- The Income sleeve's cash-floor sweep is, by design, a pre-trade-only
  check (confirmed again this period) — a multi-session drift below the
  floor with zero Core/Satellite trading activity has no mechanism that
  will ever self-correct it. Either the rule needs to explicitly tolerate
  small drift (documented as immaterial below some threshold) or it needs
  a standalone periodic check independent of trade activity. Addressing
  this directly in TRADING-STRATEGY.md this session (see strategy-doc
  change note below) since it's now failed the same way for a full week.
- Sector-concentration risk isn't fully addressed by capping the
  *watchlist* construction (~40% cap, semis/AI-hardware as one cluster) —
  it also needs to be managed at the *portfolio* level, since the buy-side
  gate doesn't independently limit how many positions from one correlated
  cluster can be open at once. The watchlist cap held at 8/25 (32%) both
  of the last two refreshes and did what it was designed to do at
  screen-construction time; the portfolio-level concentration that hurt
  this period came from which names got bought and stopped out, not from
  the watchlist being miscalibrated.

### Adjustments for Next Week
- This session's screen refresh (see Watchlist Refresh below) resets
  WATCHLIST.md to current data — treat a missing or failed weekly-review
  commit on a future Friday as a hard blocker requiring owner escalation,
  not just a footnote in next week's "what didn't work."
- **TRADING-STRATEGY.md change (this commit):** clarified the Income
  sleeve's cash-floor rule to explicitly tolerate a small drift (<1% of
  equity) from price movement alone as immaterial and not requiring
  action, while adding that a drift persisting beyond 3 consecutive
  trading sessions should trigger a standalone SGOV sale to restore the
  floor even with no Core/Satellite trade pending — closing the gap where
  the sweep is otherwise pre-trade-only. This is a mechanics fix, not a
  change to the 20% floor itself or to risk tolerance.
- Flag prominently (this review's email + PR description) that
  `.claude/commands/pre-market.md` / `routines/pre-market.md` need the
  Gemini-query-splitting fix described in Key Lessons — this is outside
  weekly-review's file scope this session but is now the single
  highest-value reliability fix outstanding.
- Watch the new mega-cap wide-spread pattern (CRWD/PANW/DDOG/FTNT on
  08-05/08-06) for recurrence next week; if it repeats, treat it as a
  standing data-feed issue worth its own investigation rather than a
  per-session anomaly.
- No core risk-cap changes (sleeve %, stop widths, sector-cap threshold)
  this week — this period's shortfalls were process/reliability failures
  (missed refresh, degraded research pipeline, cash-mechanism gap) and a
  genuinely difficult sector-concentration outcome, not evidence the risk
  parameters themselves are miscalibrated.

### Overall Grade: D+
Mechanical risk controls again performed exactly as designed (every stop
fired correctly, MNKD's binary-adjacent earnings gap was handled with
documented conviction rather than a knee-jerk exit, and the Patience Rule
held even under multi-session pressure to chase live-passing momentum
names). But the period's actual outcome was weak on every measure that
matters: a 0% closed-trade win rate, a real dollar loss while the S&P
rallied nearly 5%, and — more importantly — two process failures that
were each explicitly flagged as needing a fix in a prior review or
session and recurred anyway (a second missed Friday refresh, a fifth
straight week of unaddressed Gemini truncation). Unlike the week-ending-
07-24 review, where the drawdown was substantially explained by adverse
market conditions, this period's underperformance is harder to excuse:
the market rallied hard and the bot missed nearly all of it because of
compounding, previously-identified operational gaps. Grade reflects that:
solid mechanical execution can't offset a second consecutive miss on a
lesson the bot already claimed to have learned.

---

## Week ending 2026-08-21

**Coverage note — this entry spans TWO market weeks (2026-08-10 through
2026-08-21), not one.** The Friday 2026-08-14 weekly-review run never
happened or never persisted — WATCHLIST.md's "Current" section and this
file's most recent dated entry were both still "2026-08-07" going into this
session, meaning the bot traded off a screen up to 14 calendar days stale
for the back half of this period. **This is the third time this exact
failure mode has occurred in five weeks** (7/17, 7/31, now 8/14) — see "What
Didn't Work" below. All trade activity below is aggregated over the full
two-week span since the last confirmed review.

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $96,078.42 (per week-ending-2026-08-07 review) |
| Ending portfolio | $95,787.38 |
| Period return (2 weeks) | -$291.04 (-0.30%) |
| S&P 500, same 2 weeks (Fri 08-07 close to Fri 08-21 close) | -1.02% (7,754.28 -> 7,678.72, via Gemini Deep Research; headline figure and point-in-time levels reconciled cleanly this week, no discrepancy to flag) |
| Bot vs S&P (2-week basis) | +0.72pp (bot outperformed) |
| Core trades | 3 (W:1 / L:1 / open:1) |
| Satellite trades | 1 (W:0 / L:0 / open:1; MNKD held throughout, not a new trade this period) |
| Win rate (closed trades) | 50% (1/2) |
| Best trade (closed) | HPE +2.79% (core) |
| Worst trade (closed) | PANW -8.04% (core) |
| Profit factor | 0.45 (gross profit $266.60 / gross loss $591.47) |

Income sleeve (SGOV/SPHY/EDGX) is not included in the trade/win-rate stats
above — it's not momentum/catalyst-screened and isn't subject to the weekly
trade caps. This period's income activity was routine sweep-backs after the
HPE (08-17) and PANW (08-19) exits, both funding SGOV per the sweep-first
rule — no floor breaches this period.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| HPE | core | $55.56 | $57.11 | +$266.60 (+2.79%) | 10% GTC trailing stop, filled 2026-08-17T13:40:15Z (9:40am ET), trail from hwm $63.44 (+14.2% above entry). A winning exit, not a loss cut — no company-specific negative news found |
| PANW | core | $387.45 | ~$356.32 | -$591.47 (-8.04%) | Mandatory -7% hard cut, executed 2026-08-19 ahead of the still-live 10% GTC trailing stop (which hadn't yet triggered). No negative catalyst found (analyst sentiment stayed positive, PTs reiterated/raised same day) — broad intraday softness/profit-taking after PANW's recent run, not a thesis break, but the -7% rule is mechanical |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| BAX | core | $27.27 | $26.34 | -$331.08 (-3.41%) | 10% trailing, trigger $24.705 (hwm $27.45) |
| MNKD | satellite | $4.00 | $4.15 | +$182.25 (+3.75%) | 15% trailing, trigger $3.74 (hwm $4.40) |
| RIGL | satellite | $41.84 | $45.89 | +$461.70 (+9.68%) | 15% trailing, trigger $40.239 (hwm $47.34) |
| EDGX | income | $26.78 | — | +$85.27 (+0.43%) | 5% trailing, trigger $25.9825 (hwm $27.35) |
| SGOV | income | $100.578 | — | +$7.81 (+0.05%) | 5% trailing, trigger $95.5985 (hwm $100.63, 166 of 166.740468683 sh covered) |
| SPHY | income | $23.36 | — | -$51.36 (-0.26%) | 5% trailing, trigger $22.2015 (hwm $23.37) |

All 6 open positions confirmed carrying live GTC trailing stop orders via
`alpaca.sh orders open`, none missing. Week-end exposure: core $9,377.04
(9.79% of equity), satellite $10,273.71 (10.73%), income $56,786.21
(59.28%), cash $19,350.42 (20.20%, above the 20% floor).

### Watchlist Refresh
- **Core: 22 names (was 22, but the prior list was 2 weeks stale — see
  coverage note above).** Full ~500-name universe re-screened on fresh
  Alpaca bars. FMP 402'd on cashflow/growth/rating for the entire 59-name
  shortlist this week — core fundamentals validation came entirely from
  Gemini Deep Research, batched ~10 tickers/query, run fully in parallel
  (7 batches, all completed this session; one batch and the satellite
  biotech query both hit transient infrastructure 502/500 errors near the
  end and needed a resubmit — noted for the record, not a strategy issue).
  New this week (14 names): MRVL, NTAP, EXPE, IQV, WDAY, VEEV, ABNB, BBY,
  TGT, APA, ANET, BKNG, DASH, XYZ. Retained (8): DELL, HPE, PANW, MU, MPC,
  VLO, PSX, ZBRA. Dropped from the prior 22-name list on this week's
  momentum re-rank or fundamentals: CRL, CSCO, GRMN(cut-line, not failed),
  FFIV, STT(cut-line), XYZ(retained, ignore), MET, GEN — see WATCHLIST.md
  for the full ticker-by-ticker audit, including 16 names that failed
  fundamentals this week (MRNA, CRL, HPQ, FDS, PYPL, TECH, **BAX**, AMGN,
  LH, IT, GPN, AXON, SWK, PAYX, ADP, RVTY) and 19 "sector-capped
  alternates."
- **BAX (currently held core position) dropped off the list this week** —
  momentum still clean, but analyst consensus deteriorated from
  "Constructive, no Sell" (08-07) to Hold with a 15% Sell lean plus flagged
  negative net margins. This starts the thesis-broken clock (exit if still
  off the list next Friday); not itself a forced exit today. See
  WATCHLIST.md for full detail.
- **Satellite: 5 names (was 4).** Added **TWIN** and **SHIP**. Retained MNKD
  (held), RIGL (held), CGEM. Dropped **SVRA** (fails the live momentum gate
  this week after clearing cleanly at 08-07 — the PDUFA catalyst itself is
  unchanged, a pure price-action reversal).
- **Major data-quality correction this week:** TWIN (Twin Disc) had been
  wrongly excluded since the 07-24 refresh on a **fabricated
  "reverse-merger into a mining shell" finding** that never held up —
  independently confirmed this week via WebSearch (GlobeNewswire, AP,
  Motley Fool earnings-call transcript) and Alpaca's own continuous
  price/volume history that Twin Disc has been a real, normally-trading
  public company the entire time, reporting record Q4 FY26 results and a
  25% dividend increase on 08-20. Re-added this week. Full detail and root
  cause in WATCHLIST.md.
- **Two more serious data-quality catches, both averted:** this week's
  Gemini biotech-candidate search presented **TENX** and **EYPT** as live,
  upcoming-catalyst opportunities — for Phase 3 trials that had already
  failed catastrophically (TENX -89% on 08-10, EYPT -71.5% on 08-17) days
  before the search ran. Both caught by the standing Alpaca price-history
  cross-check (STEP 7c) before being added — see "Key Lessons" and the
  TRADING-STRATEGY.md change note below for the process fix this earns.
  Separately, **ORN** was resourced with a bullish "52-week-high, JPM
  Overweight" framing that directly contradicts fresh Alpaca bars (below
  both MAs, -39.8pp 3M relative return) — excluded on the data, not the
  narrative. The biotech search was also severely truncated (7 of 11 named
  candidates had zero supporting detail) — treated as data-unavailable, not
  screened, per the guard.
- **Core sector mix (22 names):** semis/AI-hardware cluster (DELL, MRVL,
  HPE, MU, NTAP) 5/22 (22.7%), well under the 40% cap. 8 distinct GICS-level
  groupings represented (AI-hardware/semis, software, other IT hardware/
  networking, energy, consumer discretionary, health care, consumer
  staples, financials) — see WATCHLIST.md for the full breakdown.

### What Worked
- Mechanical stop discipline held on both closed trades — HPE's winning
  exit (ran to +14.2% before the 10% trail gave back gains to +2.79%, real
  GTC fill) and PANW's mandatory -7% hard cut (executed ahead of the
  still-live trailing stop, no hesitation) both fired exactly as designed,
  no manual override, no averaging down.
- Buy-side discipline stayed genuinely conservative under real pressure: on
  each of the three entry days (08-12 HPE, 08-13 BAX, 08-14 PANW) multiple
  names cleared the live momentum/spread checks simultaneously, but the bot
  entered one name per session rather than batch-entering all clean names
  at once — a deliberate choice to avoid exhausting the weekly trade
  budget and SGOV funding capacity in a single unsupervised session.
- **The data-quality guard caught its two highest-stakes findings to
  date.** TENX and EYPT were both independently verified against live
  price action before being added to the satellite list — had either gone
  unchecked, the watchlist would have presented an already-crashed
  (-89% / -71.5%) biotech as a fresh momentum opportunity. This is a step
  up in real-money relevance from every prior catch (SCPH/NVEE 8/07, SVRA's
  wrong PDUFA date 8/20).
- A separate, non-trivial correction: TWIN's ~4-week wrongful exclusion on
  a fabricated corporate-action finding was identified and reversed this
  week, restoring a real, currently-strong candidate to the pool.
- The bot **outperformed the S&P 500 by 0.72pp** this period despite the
  market environment being genuinely difficult (per this week's Gemini
  benchmark research: a Treasury-buyback-driven bond-market head-fake,
  renewed Iran/Strait-of-Hormuz escalation, a Shiller CAPE near 41, and a
  late-week S&P pullback below technical support) — low core deployment
  (a consequence of the stale watchlist, not a deliberate defensive call)
  happened to help this period, unlike the 08-07 period where the same
  under-deployment cost 5 points against a rallying tape.

### What Didn't Work
- **Third consecutive missed/duplicated Friday watchlist refresh in five
  weeks (7/17, 7/31, 8/14).** WATCHLIST.md sat up to 14 calendar days stale
  through this period, directly capping the core sleeve near-empty (1 of 6
  positions, ~9.8% of equity vs. an 85% target) for most of the two weeks —
  every daily session correctly declined to force a trade off stale data,
  but the structural cause went unaddressed for a third straight cycle
  despite two prior reviews each proposing a fix.
- **The `gemini_research.sh` `extract_report()` truncation bug, now 12+
  consecutive sessions unresolved (since 8/9), escalated this week from
  "wrong details" to "recommending trades on things that already
  catastrophically failed."** 8/20 caught a wrong PDUFA date (SVRA); this
  week's biotech search presented two already-failed Phase 3 trials as
  live opportunities. Both were caught before being acted on, but the
  failure mode has now clearly moved from an annoyance to a real-money risk
  that came down to a single verification step.
- **The recurring wide/erratic-spread data-feed anomaly** (DELL, PANW,
  ANET, CRWD, CSCO and others showing erratic quotes at the open) continued
  through this period, repeatedly blocking entries into the
  highest-momentum core names and forcing entries into lower-ranked but
  clean-spread alternatives (HPE, BAX, PANW) instead.
- **A fourth market-open session-persistence gap occurred (08-14, PANW)** —
  a real fill and stop order executed on Alpaca but the session never
  reached its own TRADE-LOG append or commit step, requiring
  reconstruction by the following 11am session. Same pattern as 7/16,
  7/17, 7/24.

### Key Lessons
- **A documented mitigation that is never actually enforced provides no
  protection — this is now the third time this exact lesson has had to be
  relearned.** The 07-24 review proposed an "explicit persistence check";
  the 08-07 review proposed treating a stale watchlist as "a hard blocker
  requiring owner escalation." Neither prevented this week's miss. Writing
  another process fix into this file is very unlikely to break the
  pattern on its own — this needs owner-level attention to the underlying
  scheduling/trigger reliability (outside any single session's file scope
  to fix), not a fourth documented reminder.
- **A Gemini-sourced "pending catalyst" needs the same skepticism as a
  Gemini-sourced fundamental figure — treat it as unconfirmed until an
  independent price/news check, not just when the framing looks odd.**
  TENX and EYPT were both presented in confident, well-cited prose as
  live, building-momentum opportunities; nothing in the text itself
  signaled staleness. Only a mechanical cross-check (recent single-day
  price flags -> WebSearch) surfaced that both catalysts had already
  resolved, catastrophically, days earlier. Formalizing this check (see
  TRADING-STRATEGY.md change below) closes a gap that has now produced two
  near-misses in two weeks (SVRA's date, TENX/EYPT's resolution status).
- **An authoritative structured source beats narrative framing for sector
  classification.** UMAC's Gemini writeup described it as a "defense
  supplier" fitting the industrials box; FMP's `profile` endpoint (which
  works even when fundamentals endpoints 402) classified it Technology
  Hardware. Trusting the structured field over the narrative avoided a
  sector-mismatched addition — worth using `fmp.sh profile` as a standard
  sector-fit check in future satellite screens, not just for market cap.

### Adjustments for Next Week
- This session's screen refresh (see Watchlist Refresh above) resets
  WATCHLIST.md to current data. Repeating, for the third time, that a
  missed Friday refresh is a hard blocker — but per the Key Lessons above,
  simply repeating this note has not worked twice already, so this is
  being flagged in the email/PR as an item needing owner attention to the
  scheduling layer itself, not left as another in-file reminder alone.
- **TRADING-STRATEGY.md change (this commit):** add an explicit
  requirement that any Gemini-sourced satellite catalyst described as
  "pending," "upcoming," or "building" must be cross-checked against the
  candidate's own recent price action (the same single-day-move scan
  already used for the corporate-action guard) before being treated as
  live — if a large recent move is present, confirm via independent
  WebSearch whether the catalyst has already resolved before treating it
  as a forward-looking opportunity. This is a mechanics fix closing a
  now twice-proven gap, not a change to risk tolerance.
- BAX needs tracking against the thesis-broken clock — a second
  consecutive week off the watchlist next Friday triggers an exit
  regardless of P&L (currently -3.41%, well clear of the -7% cut).
- Continue watching MNKD's weakening 6-month relative momentum (-34.4pp,
  turned negative since 08-07) — catalyst remains resolved and no thesis
  break yet, but worth a closer look if the trend persists.
- No core risk-cap changes (sleeve %, stop widths, tighten thresholds) this
  week. A daily session note (08-20) raised a fair question about whether
  the satellite +25% first-tighten threshold is too wide for names that
  historically top out nearer +10%, but one week of anecdote (MNKD/RIGL
  both round-tripping meaningful gains on quiet sector-beta days) isn't
  enough to justify touching a deliberately-set parameter — logged as a
  standing discussion item for a future review with more data.

### Overall Grade: C-
Risk controls again performed exactly as designed on every trade that
happened (a clean mechanical win on HPE, a clean mechanical loss cut on
PANW, no overrides either direction), and the bot actually beat the S&P
this period by 0.72pp — a genuinely good relative result, even though it
mostly reflects being under-invested during a rough two weeks for the
broader market rather than a skillful call. What keeps this from a better
grade: a third consecutive miss on a specific, previously-identified,
twice-"fixed" process failure (the Friday refresh), and a Gemini
data-reliability problem that escalated this week to its most dangerous
form yet — recommending trades on clinical assets that had already failed
catastrophically. Both dangerous outcomes were caught before any capital
was at risk, which is meaningfully better than a near-miss that gets
missed, and this week's process fix (formalizing the pending-catalyst
price check) is concrete rather than another vague reminder. Grade
reflects that mix: better outcomes and a real, actionable fix earned this
week, set against a systemic scheduling failure that has now resisted two
prior attempts to fix it and needs escalation beyond what any single
session can do.

---

## Week ending 2026-08-28

**Coverage note — this entry covers a single market week (2026-08-24 through
2026-08-28).** Unlike the last three reviews, this refresh ran **on
schedule** — the 08-21 review ran on time the prior Friday, so this is the
first back-to-back on-time pair since 07-12/07-24 (the original 07-17,
07-31, and 08-14 misses are the three-in-five-weeks pattern flagged in the
last two reviews). Worth noting explicitly since the last review flagged
this as needing "owner-level attention... not a fourth documented reminder"
— whatever changed, this week's refresh landing on time is the first
positive data point since that escalation.

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $95,787.38 (per week-ending-2026-08-21 review) |
| Ending portfolio | $95,644.46 |
| Week return | -$142.92 (-0.15%) |
| S&P 500 week | +0.49% (7,674.37 -> 7,711.99, via Gemini Deep Research; note: last week's review cited a 7,678.72 close for 08-21 vs. this week's report citing 7,674.37 as the same date's starting level — a ~0.06% discrepancy between consecutive weeks' Gemini reports, flagged per the data-quality guard rather than silently picking one; direction and magnitude of this week's S&P advance are clear either way) |
| Bot vs S&P | -0.64pp (bot underperformed) |
| Core trades | 2 (W:0 / L:0 / open:2) |
| Satellite trades | 0 (W:0 / L:0 / open:2; MNKD and RIGL both carried over, held throughout, no new entries/exits this period) |
| Win rate | n/a (no closed trades) |
| Best trade | n/a |
| Worst trade | n/a |
| Profit factor | n/a (no closed trades) |

Income sleeve (SGOV/SPHY/EDGX) is not included in the trade/win-rate stats
above — it's not momentum/catalyst-screened and isn't subject to the weekly
trade caps. This period's income activity was a partial SGOV sweep (50 sh,
08-28) to fund the APA buy, plus a same-day sweep/reversal round trip
(08-25, DELL buy aborted on a spread-check failure, net cost $0.92) — no
floor breaches this period, but SGOV is now materially depleted (~20.7 sh,
~$2,088, vs. its 50%-of-sleeve target) and flagged for rebalancing.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| — | — | — | — | — | No trades closed this week |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| APA | core | $42.61 | $42.54 | -$8.47 (-0.16%) | 10% trailing, trigger $38.655 (hwm $42.95) |
| BAX | core | $27.27 | $26.13 | -$405.84 (-4.18%) | 10% trailing, trigger $24.705 (hwm $27.45) |
| XYZ | core | $83.31 | $83.57 | +$29.90 (+0.31%) | 10% trailing, trigger $78.228 (hwm $86.92) |
| MNKD | satellite | $4.00 | $3.95 | -$60.75 (-1.25%) | 15% trailing, trigger $3.74 (hwm $4.40) |
| RIGL | satellite | $41.84 | $46.48 | +$528.96 (+11.09%) | 15% trailing, trigger $40.341 (hwm $47.46) |
| EDGX | income | $26.78 | $26.9676 | +$139.95 (+0.70%) | 5% trailing, trigger $25.9825 (hwm $27.35) |
| SGOV | income | $100.65 | $100.6985 | +$1.01 (+0.05%) | 5% trailing, trigger $95.665 (hwm $100.70, 20 of 20.740468683 sh covered) |
| SPHY | income | $23.36 | $23.33 | -$25.68 (-0.13%) | 5% trailing, trigger $22.23 (hwm $23.40) |

All 8 open positions confirmed carrying live GTC trailing stop orders via
`alpaca.sh orders open`, none missing. Week-end exposure (equity
$95,644.46): core $24,060.17 (25.16%), satellite $10,097.97 (10.56%),
income $42,176.84 (44.09%), cash $19,309.48 (20.19%, above the 20% floor).

### Watchlist Refresh
- **Core: 24 names (was 22, +2 net).** Full ~503-name universe re-screened
  via fresh Alpaca bars (a single long-running scan script rather than
  per-ticker calls). FMP 402'd on cashflow/growth/rating for 54 of the
  59-name shortlist — only MRNA, TGT, PYPL, HOOD, PLTR returned usable data;
  the rest came from Gemini Deep Research, batched ~9 tickers/query, run in
  parallel. New this week: PANW, VEEV, ZBRA, IQV, EXPE, TGT, PYPL, STT,
  HOOD, PLTR, ADP, RVTY, INCY (13 names either newly clearing the gate or
  promoted off last week's alternates bench). Retained: DELL, MRVL, HPE,
  CRWD, CRL, NTAP, MPC, VLO, ANET, XYZ, CNC (11). Dropped from the prior
  22-name list on this week's momentum re-rank: MU, WDAY, ABNB, BBY, BKNG,
  DASH, PSX (fell below the cut or failed the live momentum gate this week
  — MU in particular joined AMD/STX/WDC/AMAT/CSCO/LRCX/KLAC in failing on
  price this week, a live sector rotation out of semis/AI-hardware). Six
  names failed fundamentals despite passing momentum and are logged with
  reasons in WATCHLIST.md (FTNT, HUM, PSX, WDAY, FDS, PAYX, HPQ, TECH, CDW,
  ROP, EXPD, LH, WAT, A, TRV, ALL, GPC, MRNA, AMGN — 19 names, the fullest
  "failed fundamentals" audit trail to date).
- **BAX (held core position) drops off the list for a 2nd consecutive
  week — this triggers the thesis-broken exit rule.** Flagging for the next
  trading session to execute (this workflow doesn't place trades). **APA
  (bought this week) also drops off the list** on a fresh Sell-lean finding
  since the 08-21 screen that qualified it — week 1 off the list, no forced
  exit yet, clock starts today. Full detail in WATCHLIST.md.
- **Satellite: 8 names (was 5, +3 net).** Added **ZYME, DCO, PLPC** — all
  independently confirmed via `fmp.sh profile` for market cap ($2.08B/
  $2.66B/$1.98B, all in range) and correct sector (Healthcare/Biotechnology;
  Industrials/Aerospace & Defense; Industrials/Electrical Equipment).
  Retained MNKD, RIGL (both held), CGEM, TWIN, SHIP (all momentum-confirmed
  clean again this week). No satellite names dropped this week (SVRA
  remains excluded, still failing momentum for a 2nd straight refresh).
- **Data-quality catch this week: HEES (H&E Equipment Services)** was
  sourced by Gemini as a live small-cap industrials candidate but returns
  **zero price bars from Alpaca** — no independent trading history exists,
  consistent with a real-world acquisition (not an independent public
  company any longer). Caught by the standing Alpaca price-history
  cross-check before being added, the same mechanism that caught SCPH/NVEE
  (8/07) and TENX/EYPT (8/21).
- **A notable reversal: LITE (Lumentum) clears the core momentum gate for
  the first time in six consecutive refreshes** (above both MAs, +8.9pp 3M /
  +29.4pp 6M rel. return) and also clears fundamentals cleanly (FCF turned
  positive, +222% QoQ; revenue +109% YoY on AI-datacenter optics demand) —
  it lands in this week's sector-capped alternates, just below the 24-name
  cut line, not excluded on the merits. Full detail in WATCHLIST.md's
  "Candidates Queued" section.
- **Gemini Deep Research truncated three separate times this session**
  (the core-fundamentals batch covering CNC/BAX/APA/ADP/RVTY/INCY/GEN/FFIV/
  GPC; the combined satellite-candidate query's biotech half; and the
  fundamentals batch covering FDS/PAYX/STT/XYZ/HPQ/TECH, which was missing
  DASH/CRM/ABNB). Separately, two Gemini interactions started returning
  `400 invalid_request` on poll after running 25+ minutes with no prior
  error — a new failure mode, not seen in prior weeks (previously
  truncation and outright fabrication, not a mid-flight interaction
  failure). Per the data-quality guard, nothing was taken from a truncated
  or failed report — every one was resubmitted and re-verified before use,
  costing roughly 35 extra minutes this session but keeping every
  fundamentals figure traceable to a complete report.
- **Core sector mix (24 names):** semis/AI-hardware cluster (DELL, MRVL,
  HPE, NTAP) is 4/24 (16.7%), well under the ~40% cap and the lowest
  concentration since the 08-07 refresh's 13.6% low — driven by a real,
  live momentum reversal in MU/AMD/STX/WDC/AMAT/CSCO/LRCX/KLAC this week,
  not a deliberate diversification choice. 10 distinct sector groupings
  represented (AI-hardware/semis, cybersecurity/software, life
  sciences/CRO, energy, other IT hardware/networking, consumer/travel,
  financials/fintech, software/data, health care, business services) — the
  most diversified core list to date. Full ticker-level detail, the failed-
  fundamentals audit, and the alternates bench are all in WATCHLIST.md.

### What Worked
- **The weekly screen refresh ran on schedule for the second Friday
  running** — after three misses in five weeks (7/17, 7/31, 8/14) prompted
  the 08-21 review to flag this as needing owner-level attention beyond
  another in-file reminder, this is the first confirming data point that
  whatever changed is holding.
- The data-quality guard caught its most subtle case yet: HEES returned
  *no data at all* from Alpaca (not a truncated or fabricated report, just
  a real ticker with zero trading history) — the standing independent
  price-history cross-check flagged it correctly regardless of the failure
  mode, the fourth consecutive week this exact mechanism has caught a bad
  candidate before it reached the tradeable list (SCPH/NVEE 8/07, TENX/EYPT
  8/21, HEES 8/28).
- Spot-checking WebFetch's summarized S&P 500 list against a second source
  paid off in the other direction this week: six tickers that looked like
  plausible AI-hallucinated symbols (HONA, PSKY, Q, FDXF, MRSH, VMRK) were
  all confirmed real via `fmp.sh profile` — the summarizer had not invented
  anything this time, avoiding a false-positive exclusion of legitimate
  constituents.
- Live spread re-polling before trusting a first-look tight quote continued
  paying off all week — XYZ (8/26) and APA (8/28) were both correctly
  identified as the one genuinely liquid entry among 7-20 candidates checked
  each session, while several names that looked tight on a first poll
  widened sharply on re-poll.
- The SGOV-first funding-sweep rule and the "never tap SPHY/EDGX" rule both
  held under real pressure: when available SGOV couldn't fully fund a
  standard ~10%-of-equity APA position on 08-28, the position was sized
  down (5.4% of equity) to fit available SGOV rather than breach the
  sweep-source rule.
- Risk sweep discipline held all week: every session confirmed all open
  positions carrying live GTC trailing stops, no position reached its hard
  cut, no stop moved down, 2-strike sub-sector tracker correctly held
  unchanged (biotech 1/2, industrials 0/2).

### What Didn't Work
- **The wide/flickering opening-auction spread pattern, now affecting core
  names as often as satellite ones, blocked most of the week's would-be
  core entries.** DELL/MRVL flickered 08-24 and 08-25; 6 of 7 candidates
  failed on 08-26; all 17-20 candidates checked failed on 08-27 (a full
  no-trade day); HPE/MPC/ABNB flickered again on 08-28. Only 2 of 5 trading
  days produced a clean core fill — this is a continuation of a pattern
  flagged in the 08-21 review, now persisting into a fourth-plus week
  without a root cause identified.
- **BAX's thesis-broken clock ran out this week** — held off-watchlist for
  a second consecutive Friday, triggering the exit rule. The position was
  correctly flagged and tracked all week (per the standing interpretation
  that the exit decision belongs at the Friday refresh, not mid-week), but
  it's a real example of a held position losing its qualifying thesis while
  still open, and the sell itself has to wait for the next trading session.
- **APA failed fresh fundamentals validation the same week it was bought** —
  not a process error (it passed cleanly at both the 08-21 screen and at
  market-open verification on 08-28), just a reminder that a name's
  qualifying status can turn over within days on live data, and the
  thesis-broken clock is now running on a position barely a day old.
- **Gemini truncation escalated in variety, if not severity, this week** —
  in addition to the now-familiar mid-document truncation, two interactions
  began returning outright `400` errors on poll after running normally for
  25+ minutes, a failure mode not seen in prior sessions. Every instance was
  caught and resubmitted rather than used, but it added real session time
  (~35 minutes) and is a new wrinkle on an already 15+-session-old
  reliability problem.
- **Core sleeve stayed well under its 85% target all week** (9.8%-25.2% of
  equity) — a direct function of the spread-blocking pattern above plus the
  watchlist having been nearly cleared out through most of the week, not a
  deliberate defensive stance.

### Key Lessons
- A single clean Gemini report should not be read as "the truncation bug is
  fixed" (the 08-26 daily note flagged exactly this trap after one clean
  report) — this week's pattern confirms it: three separate truncations
  plus two new-style `400` failures occurred in the same session that
  otherwise ran cleanly for several other batches. Track Gemini reliability
  as intermittent-but-unresolved, verified per-call, not something that
  gets "fixed" and stays fixed.
- The wide-spread pattern has now blocked or partially blocked core entries
  in four of the last five weekly reviews' covered periods — worth
  escalating from "watch for recurrence" to "standing infrastructure
  question" (IEX-feed opening-auction data quality) the same way the
  missed-Friday-refresh pattern was escalated in the last review, rather
  than re-flagging it as a fresh observation each week.
- A name can pass the watchlist screen one week and fail it the next on
  real, live analyst-rating movement (APA's fresh Sell lean) — the
  thesis-broken two-week rule exists precisely for this, and it is now
  tracking two positions (BAX exiting, APA on watch) simultaneously for the
  first time, a real test of whether the daily sessions correctly action
  both without conflating them.
- Independently verifying a WebFetch-summarized list against a structured
  source (`fmp.sh profile`) is worth doing even when nothing looks obviously
  wrong — this week's six unusual-looking tickers all turned out to be real,
  which is itself useful information (the summarizer isn't reliably
  hallucinating on this particular table), but the check only has value if
  it's run every time, not just when a name looks suspicious.

### Adjustments for Next Week
- This session's screen refresh (see Watchlist Refresh above) resets
  WATCHLIST.md to current data. **BAX must be exited at the next trading
  session regardless of P&L** (thesis-broken, 2nd consecutive week off the
  list) — this is the single most important action item from this review.
- **Track APA's watchlist status at the 09-04 refresh closely** — if still
  off the list, it triggers the same 2-week thesis-broken exit BAX is
  hitting this week.
- Rebalance the Income sleeve back toward its 50% SGOV / 25% SPHY / 25%
  EDGX target — SGOV is currently ~20.7 sh (~$2,088) against a sleeve that
  should be roughly $21,000 SGOV given ~$42,000 total income exposure.
- Continue watching the wide/flickering-spread pattern into next week; if
  it persists a second full week running at this severity, treat it as a
  standing data-feed issue worth its own investigation (per Key Lessons
  above) rather than a per-session anomaly.
- No core risk-cap changes (sleeve %, stop widths, tighten thresholds,
  sector-cap threshold) this week — this period's shortfalls were a
  spread/liquidity access problem and two held-position thesis
  developments (one triggering, one starting its clock), not evidence the
  risk parameters themselves are miscalibrated.

### Overall Grade: B-
The single biggest process story this week is positive and overdue: the
weekly refresh ran on time for a second straight Friday after three misses
in five weeks forced an explicit escalation in the last review — the first
real evidence that whatever was broken is fixed, or at least improving. The
data-quality guard also had its best week yet, catching a genuinely novel
failure mode (a candidate with zero price history, not a truncated or
fabricated report) using the same standing mechanism, and a WebFetch
spot-check this week confirmed six unusual tickers were real rather than
hallucinated — the guard is working in both directions, not just excluding
good names or including bad ones. Risk discipline was clean throughout (no
hard-cut breaches, no missing stops, correct funding-sweep behavior under
real capital constraints). Against that: the bot modestly underperformed
the S&P (-0.64pp) on a week where a persistent wide-spread pattern blocked
most attempted core entries, and — more consequentially — a held core
position (BAX) hit its thesis-broken exit trigger this week, with a second
(APA) starting the same clock the day after being bought. Neither is a
process failure (both were caught and flagged exactly as the rules
require), but they're real portfolio actions the next session has to
execute correctly. Grade reflects a genuinely better process week than the
last several, tempered by a benchmark-lagging result and two live
thesis-broken situations that need clean follow-through.

---

## Week ending 2026-09-04

**Coverage note — this entry covers a single market week (2026-08-31 through
2026-09-04).** The 08-28 review's refresh landed on time, and this refresh is
also running on schedule (third Friday in a row on time) — WATCHLIST.md's
"Current" section was still dated "Week of 2026-08-28" going into this
session, correctly current for the full period.

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $95,644.46 (per week-ending-2026-08-28 review) |
| Ending portfolio | $94,167.29 |
| Week return | -$1,477.17 (-1.54%) |
| S&P 500 week | +0.10% (7,711.76 -> 7,719.38, via Gemini Deep Research; note: last week's review cited a 7,711.99 close for 08-28 vs. this week's report citing 7,711.76 for the same date — a ~0.003% discrepancy, immaterial, flagged per the data-quality guard rather than silently picking one) |
| Bot vs S&P | -1.64pp (bot underperformed) |
| Core trades | 3 (W:0 / L:3 / open:0) |
| Satellite trades | 0 (W:0 / L:0 / open:2; MNKD and RIGL both carried over, held throughout, no new entries/exits this period) |
| Win rate (closed trades) | 0% (0/3) |
| Best trade (closed) | BAX -4.15% (core) — least-bad of 3 closed trades, all losses |
| Worst trade (closed) | HPE -12.48% (core) |
| Profit factor | 0.00 (gross profit $0 / gross loss $2,171.37) |

Income sleeve (SGOV/SPHY/EDGX) is not included in the trade/win-rate stats
above — it's not momentum/catalyst-screened and isn't subject to the weekly
trade caps. This period's income activity was three sweeps: an avoidable
same-day SGOV round-trip funding the BAX->HPE turnover (08-31, net -$0.93),
a sweep-back after XYZ's stop-out (09-02, 94 sh), and a sweep-back after
HPE's stop-out (09-03, 79 sh). Cash dipped to 19.59% (0.41pp under the 20%
floor) for a single session (09-02) on pure price drift — immaterial and
resolved the next session per TRADING-STRATEGY.md's drift-tolerance rule, no
standalone action required.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| BAX | core | $27.27 | $26.138792 | -$402.71 (-4.15%) | Thesis-broken exit (2nd consecutive week off the core watchlist), executed 08-31 regardless of P&L per TRADING-STRATEGY.md's mandatory rule |
| XYZ | core | $83.31 | $78.22 | -$585.35 (-6.11%) | 10% GTC trailing stop, filled 2026-09-01T19:47:01Z (3:47pm ET) — **this fill was never logged with its own TRADE-LOG entry until this review**; reconstructed from Alpaca order history, see "What Didn't Work" |
| HPE | core | $52.690889 | $46.116944 | -$1,183.31 (-12.48%) | 10% GTC trailing stop, filled 2026-09-03T13:32:48Z, a real overnight/pre-market gap through the 10% trail following a post-Q3-earnings margin-mix selloff (beat-and-raise print, no thesis break) |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| APA | core | $42.61 | $42.76 | +$18.15 (+0.35%) | 10% trailing, trigger $40.6125 (hwm $45.125) |
| MNKD | satellite | $4.00 | $4.06 | +$72.90 (+1.50%) | 15% trailing, trigger $3.74 (hwm $4.40) |
| RIGL | satellite | $41.84 | $48.67 | +$778.62 (+16.32%) | 15% trailing, trigger $42.415 (hwm $49.90) |
| EDGX | income | $26.78 | $27.0396 | +$193.66 (+0.97%) | 5% trailing, trigger $25.9825 (hwm $27.35) |
| SGOV | income | $100.454053 | $100.465 | +$2.12 (+0.01%) | 5% trailing, trigger $95.4465 (hwm $100.47, 193 of 193.740468683 sh covered) |
| SPHY | income | $23.36 | $23.16 | -$171.20 (-0.86%) | 5% trailing, trigger $22.23 (hwm $23.40) |

All 6 open positions confirmed carrying live GTC trailing stop orders via
`alpaca.sh orders open`, none missing. Week-end exposure (equity
$94,167.29): core $5,173.96 (5.49%), satellite $10,481.28 (11.13%), income
$59,460.64 (63.15%), cash $19,051.41 (20.23%, above the 20% floor).

### Watchlist Refresh
- **Core: 24 names (was 24, but composition changed significantly).** Full
  503-name universe re-screened via fresh Alpaca bars (S&P 500 list sourced
  by direct `curl` against a GitHub-hosted dataset, bypassing WebFetch's
  AI-summarization risk entirely this week). New this week: HUM, CRWD, CRL,
  ZBRA, IQV, HOOD, NTAP, WDAY, ABNB, STT, CRM, CNC, RVTY, DASH, INCY, MRK,
  DXCM, ADP, TRV (19 names, mostly newly clearing momentum or fundamentals).
  Retained: DELL, MPC, VLO, VEEV, PSX (5). Dropped from the prior 24-name
  list this week: MRVL, PANW, HPE, EXPE, ANET, TGT, PYPL, XYZ, PLTR — some
  on a live momentum re-rank, others on fresh fundamentals fails (TGT, PYPL
  — see WATCHLIST.md). Full ticker-by-ticker audit, including 11 names that
  failed fundamentals this week (MRNA, HPQ, ALL, EXPD, PRU, PYPL, TECH, BAX,
  TGT, FDS — plus APA, see below) and 11 "sector-capped alternates," is in
  WATCHLIST.md.
- **A new, real fundamentals theme this week:** DELL, NTAP, and MRK all show
  FCF explicitly declining (not just decelerating) this quarter/TTM, each
  traced to a specific, deliberate reinvestment decision (inventory builds
  against secured AI-hardware backlogs for DELL/NTAP; accelerated M&A/R&D
  ahead of the 2028 Keytruda patent cliff for MRK) rather than demand-side
  deterioration — passed with an explicit flag rather than excluded, same
  judgment already applied to WDAY's calendar-driven FCF dip and STT's
  banking-mechanics-driven negative operating cash flow. Worth watching
  closely next refresh for whether this reverses or becomes a genuine
  multi-quarter pattern.
- **APA (currently held core position) drops off the list for a 2nd
  consecutive week — this triggers the mandatory thesis-broken exit rule.**
  Flagging for the next trading session (Tue 09-08, after the Labor Day
  holiday) to execute the exit regardless of P&L — this workflow doesn't
  place trades itself.
- **Gemini Deep Research reliability was the worst yet this session.** Of 6
  core-fundamentals batches, only 2 returned complete on the first try; the
  rest needed 1-2 resubmits each (one died mid-flight with repeated
  `400`/`500` errors after 25+ minutes). More seriously, **two interactions
  never completed at all** despite 3 submission attempts and 50+ minutes of
  polling each: a 9-ticker core batch (GPC, GEN, BBY, MET, BNY, EXPE, PAYX,
  ANET, GPN — all low-ranked, logged as data-unavailable rather than guessed
  at) and the satellite biotech candidate-sourcing query. This is a new
  failure mode (an interaction that simply never finishes) beyond prior
  weeks' truncation and mid-flight `400`s, and cost roughly 50 extra minutes
  of session time on top of an already-heavy ~45 minutes of resubmits.
- **Satellite: 7 names (was 8, +1/-2 net).** Added **GNK** (Genco Shipping,
  Industrials — verified $1.2B cap, real Q3-dividend catalyst). Retained
  RIGL, CGEM, PLPC, SHIP, ZYME (all momentum-confirmed clean); MNKD held
  (satellite has no mandatory watchlist-exit rule, but its momentum failed
  both MAs this week for the first time — a watch item, not yet a thesis
  break). Dropped **TWIN** and **DCO** (both now below their 50-day MA — a
  live momentum reversal, no adverse fundamentals). No new biotech names
  cleared this week — the sourcing query never completed (see Gemini
  reliability note above); a WebSearch fallback found only names outside
  the $300M-$3B cap window (too large: MIRM, SRRK; too small: INO, TLSA,
  MBRX). Full detail in WATCHLIST.md.
- **Two data-quality catches this week**, continuing the streak of at least
  one per refresh since 08-07:
  1. **GNK's sourced write-up claimed Diana Shipping's acquisition offer
     "remains on the table"** as a live M&A-floor catalyst — independent
     WebSearch found Diana withdrew the offer 2026-08-13, three weeks
     before this refresh, with Genco's own public shareholder letter
     confirming it. Dropped from GNK's catalyst rationale; only the
     independently-verified Q3 dividend-declaration catalyst is used.
  2. **QURE (uniQure)** was correctly excluded despite a real, verified
     +78% single-day catalyst move (FDA-news-driven, not an artifact) and
     clean momentum — its BLA hasn't actually been filed yet (no PDUFA date
     exists) and its $3.09B cap sits just outside the $3B ceiling. Logged
     as a high-risk binary watch, not added.
- **Core sector mix (24 names):** semis + AI-hardware cluster (DELL, NTAP)
  is only 2/24 (8.3%), well under the ~40% cap. Health Care is the largest
  single sector at 9/24 (37.5% — spanning managed care, CRO/life-sciences
  tools, pharma/biotech, and medtech, not one correlated cluster), followed
  by Information Technology 6, Energy 3, Financials 3, Consumer
  Discretionary 2, Industrials 1 — 6 distinct GICS sectors. Full breakdown
  in WATCHLIST.md.

### What Worked
- Mechanical stop discipline held on all 3 closed trades this week — BAX's
  thesis-broken exit executed exactly per rule (regardless of P&L, at the
  very next trading session after the triggering 08-28 refresh), and XYZ/HPE
  both stopped out via real GTC trailing-stop fills, no manual override, no
  averaging down, no stop moved down.
- Cash floor discipline held all week bar one immaterial single-session dip
  (09-02, 19.59%, 0.41pp under the 20% floor on pure price drift), correctly
  left uncorrected per TRADING-STRATEGY.md's <1%/<3-session drift-tolerance
  carve-out and resolved naturally the next session via the HPE sweep-back.
- The 09-02 EDGX frozen-quote/stale-mark data anomaly (a stuck yesterday's
  quote alongside a phantom -13.7% mark) was correctly read as a feed
  artifact, not a real trade-through — no action taken, consistent with the
  zero-spread/halted-ticker skip rule, and the mark resolved to normal by
  11am.
- Risk sweep discipline held every session: all open positions confirmed
  carrying live GTC stops, none missing, 2-strike sub-sector tracker
  correctly held unchanged (biotech 1/2 from OCUL 07-23, industrials 0/2).
- Patience Rule held under a thinning core sleeve: only 1 new core entry
  (HPE, 08-31) and 0 new satellite entries this week, even as core fell to a
  single open position — no forced trade to "use" the weekly budget.

### What Didn't Work
- **A real trade-logging gap recurred: XYZ's 09-01 mechanical stop-out
  (115 sh, -$585.35/-6.11%) was never recorded with its own TRADE-LOG entry
  by any 09-01 or 09-02 session.** The only trace before this review was a
  passing mention in the next day's SGOV sweep-back rationale ("XYZ's
  overnight stop-out ... left cash at 30.55% of equity") — the exit itself
  was never logged. Reconstructed this session from `alpaca.sh orders
  closed` order history (see TRADE-LOG.md's flagged 09-01 entry). Narrower
  than the July 16/17 session-persistence gaps (a single missing entry
  inside an otherwise-complete day of notes, not a whole session's fills
  going unlogged), but the same underlying risk: a live, capital-relevant
  trade existed with no audit trail until caught downstream. This also means
  every session between 09-01 and today was implicitly working off a
  TRADE-LOG that undercounted this week's core losses by one.
- **Two of three closed core trades this week ended via a stop catching a
  fast move, not a slow grind** — XYZ closed within 0.6% of its trigger at
  the prior session's 3pm check, then was through it less than an hour
  later; HPE gapped through its 10% trail overnight on the post-earnings
  margin-mix selloff, landing past even the -7% hard-cut level in one move.
  A reminder that core-sleeve trailing stops, like satellite's, don't fully
  protect against a fast single-session or overnight move — a risk
  TRADING-STRATEGY.md has so far only flagged explicitly for the satellite
  sleeve's binary-catalyst gap risk.
- Core sleeve ended the week at a single open position (APA, 5.5% of
  equity) against an 85% target — three mechanical exits (BAX, XYZ, HPE)
  against only one new entry (HPE, itself since exited) left the sleeve
  thin heading into this refresh.
- APA's mandatory two-week thesis-broken exit decision (off the core
  watchlist since 08-28) fell due today (09-04) but could not be evaluated
  until this screen refresh runs — every daily session through today
  correctly deferred rather than acting on a stale watchlist read, so the
  exit (if applicable) is queued for the next trading session, not
  reflected in this week's closed-trade count.

### Key Lessons
- A trade-logging gap doesn't require a full session-persistence failure to
  slip through — this week's gap was one missing SELL entry inside an
  otherwise fully-logged day, caught only because this review reconciled
  Alpaca's live position count against what TRADE-LOG implied rather than
  trusting the daily narrative notes at face value. Worth making that
  reconciliation (closed-order history vs. TRADE-LOG entries for the
  covered period) a standing weekly-review step going forward, not a
  one-off catch.
- A 10% (core) or 15% (satellite) trailing stop only protects against a
  continued grind in one direction once its high-water mark is set — it
  does not protect against a fast single-session move or an overnight gap
  that jumps straight through the trigger. HPE's -12.48% fill (past the
  -7% hard-cut level in one move) is a concrete instance of exactly this on
  the core side, not just the satellite gap-risk case the strategy doc
  already documents.

### Adjustments for Next Week
- Execute APA's mandatory two-week thesis-broken exit at the next trading
  session if it is still off the core watchlist after this refresh (see
  Watchlist Refresh below), regardless of P&L.
- Rebuild core exposure — down to 1 of 6 slots (APA only, 5.5% of equity) —
  from this week's freshly re-screened watchlist once spread/liquidity
  checks clear at market-open.
- Add a routine cross-check to weekly-review Part A: reconcile
  `alpaca.sh orders closed` against the covered period's TRADE-LOG entries
  before finalizing stats, to catch a single missing trade-log entry the
  way this week's XYZ gap was caught, rather than relying solely on daily
  session notes.
- Watch RIGL's continued approach toward its +25% satellite tighten
  threshold (currently +16.32%).
- No core risk-cap changes (sleeve %, stop widths, tighten thresholds) this
  week — this period's shortfalls were a logging-completeness gap and two
  stops caught by fast moves/gaps, not evidence the risk parameters
  themselves are miscalibrated.

### Overall Grade: C-
Risk-management process held up exactly as designed everywhere it was
tested this week — BAX's mandatory thesis-broken exit fired on schedule,
XYZ's and HPE's stops both caught real moves mechanically (one a fast
same-session move, one an overnight earnings gap), the cash floor and
2-strike tracker stayed correctly maintained, and the weekly screen refresh
itself landed on time for a third consecutive Friday with two more genuine
data-quality catches (GNK's stale M&A claim, QURE's correctly-applied cap
boundary) despite Gemini's worst reliability yet (two interactions that
never completed at all, a new failure mode). Against that: the week's
actual trading result was weak on every measure — a 0% win rate across 3
closed core trades, a real dollar loss while the S&P was roughly flat
(-1.64pp of relative underperformance), and core sleeve ending the week at
a single open position against an 85% target. Most consequentially, this
review caught a genuine trade-logging gap (XYZ's 09-01 stop-out was never
recorded until this session reconstructed it) that every daily session
between 09-01 and today missed — a narrower version of the July
session-persistence failures, but a real one, and only caught because this
review added a reconciliation step the daily sessions don't currently run.
Grade reflects that mix: strong process and a genuinely productive,
on-schedule screen refresh, offset by a losing week and a new logging gap
that needs a standing fix, not just this week's one-time catch.

---

## Week ending 2026-09-11

**Coverage note — this entry covers a single market week (2026-09-08 through
2026-09-11, a 4-day week — Monday 2026-09-07 was the Labor Day holiday).**
The 09-04 review's refresh landed on time, and this refresh is also running
on schedule (fourth Friday in a row on time) — WATCHLIST.md's "Current"
section was still dated "Week of 2026-09-04" going into this session,
correctly current for the full period.

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $94,167.29 (per week-ending-2026-09-04 review) |
| Ending portfolio | $93,457.24 |
| Week return | -$710.05 (-0.75%) |
| S&P 500 week | -0.62% (7,718.60 -> 7,671.08, via Gemini Deep Research; note: last week's review cited a 7,719.38 close for 09-04 vs. this week's report citing 7,718.60 for the same date — a ~0.01% discrepancy, immaterial, flagged per the data-quality guard rather than silently picking one) |
| Bot vs S&P | -0.13pp (bot underperformed) |
| Core trades | 1 (W:1 / L:0 / open:0) |
| Satellite trades | 1 (W:0 / L:1 / open:0; RIGL held throughout, not a new trade this period) |
| Win rate (closed trades) | 50% (1/2) |
| Best trade | APA +3.92% (core) |
| Worst trade | MNKD -6.50% (satellite) |
| Profit factor | 0.64 (gross profit $202.19 / gross loss $315.90) |

Income sleeve (SGOV/SPHY/EDGX) is not included in the trade/win-rate stats
above — it's not momentum/catalyst-screened and isn't subject to the weekly
trade caps. This period's income activity was two sweep-backs after
Core/Satellite exits (09-08 after APA, 53 sh; 09-11 after MNKD, 48.249 sh),
both restoring cash to just above the 20% floor per the sweep-first-to-SGOV
rule. No floor breaches this period.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| APA | core | $42.61 | blended $44.281818 (45 sh @ $44.08 + 76 sh @ $44.40) | +$202.19 (+3.92%) | Thesis-broken exit (off the core watchlist two consecutive Fridays, 08-28 and 09-04), executed 09-08 regardless of P&L per TRADING-STRATEGY.md's mandatory rule. Execution anomaly: the market sell order partially filled (45/121 sh) then stalled indefinitely with no further progress — a new failure mode, first occurrence in this account's history; `alpaca.sh orders` (open list) also returned stale data during the stall (a second, distinct data-quality issue). Resolved by canceling the stalled remainder and resubmitting, which filled completely ~60s later. Flagged for owner awareness as a platform/wrapper execution issue, not a strategy or gate failure |
| MNKD | satellite | $4.00 | $3.74 | -$315.90 (-6.50%) | 15% GTC trailing stop, filled 2026-09-11T15:51:06Z (11:51am ET), trail from hwm $4.40. No thesis break, no adverse news found in pre-market/9:30am/11am checks that day (Cantor conference 09-10 was non-binary, resolved cleanly). **Second consecutive biotech-sub-sector satellite loss (after OCUL, 2026-07-23), with no intervening biotech close between them — triggers the 2-strike sub-sector cooldown: no new satellite biotech entries until 2026-09-25.** Industrials sub-sector unaffected (0 strikes) |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| RIGL | satellite | $41.84 | $47.24 | +$615.60 (+12.91%) | 15% trailing, trigger $42.415 (hwm $49.90) |
| EDGX | income | $26.78 | $26.7476 | -$24.17 (-0.12%) | 5% trailing, trigger $25.9825 (hwm $27.35) |
| SGOV | income | $100.469501 | $100.5197 | +$14.81 (+0.05%) | 5% trailing, trigger $95.48925 (hwm $100.515, 294 of 294.989473856 sh covered) |
| SPHY | income | $23.36 | $23.00 | -$308.16 (-1.54%) | 5% trailing, trigger $22.23 (hwm $23.40) |

All 4 open positions confirmed carrying live GTC trailing stop orders via
`alpaca.sh orders open`, none missing. Week-end exposure (equity
$93,457.24): core $0.00 (0.00%), satellite $5,385.36 (5.76%), income
$69,293.96 (74.14%), cash $18,777.92 (20.09%, above the 20% floor). Core
sleeve has been at 0 open positions since APA's 09-08 exit — 7 candidates
(DELL, CRWD, DXCM, NTAP, MPC, VLO, PSX) failed on wide/stale opening
spreads two sessions running (09-09, 09-10), the single biggest blocker to
rebuilding core exposure this week.

**Trade-log reconciliation (per last review's adjustment):** `alpaca.sh
orders closed` for this period (09-04 through 09-11) shows exactly 4 fills
— APA sell (two partial fills, 09-08), SGOV buy (09-08), MNKD sell
(09-11), SGOV buy (09-11) — all four match TRADE-LOG.md entries exactly.
No logging gap this period, unlike the 09-04 review's XYZ finding.

### Watchlist Refresh
- **Core: 24 names (was 24, composition changed).** Full 503-name universe
  re-screened via fresh Alpaca bars (S&P 500 list via direct `curl` against
  a GitHub-hosted dataset, no WebFetch summarization risk). FMP
  402'd/errored on 47 of 55 shortlisted names — only MRNA, AMD, HOOD, TGT,
  MSFT, BAC, JPM, AAPL returned usable data; the rest came from Gemini Deep
  Research, batched ~9 tickers/query. New this week (7): HPE, MU, STX,
  GPC, BBY, BNY, MET. Retained (17): DELL, HUM, MPC, ZBRA, CRWD, VLO, CRL,
  NTAP, VEEV, PSX, IQV, HOOD, STT, WDAY, CRM, ABNB, RVTY. Dropped from the
  prior 24-name list (7): CNC and DASH (both fell below their 50-day MA — a
  real momentum reversal, not a fundamentals fail), INCY/DXCM/ADP (still
  pass fundamentals, cut-line alternates this week), MRK (Sell lean jumped
  from 0% to a meaningful 12.5% week-over-week — a genuine deterioration,
  not noise), TRV (23% Sell lean, fails fundamentals). Full ticker-by-ticker
  audit, including 13 names that failed fundamentals this week and 3 with
  insufficient/ambiguous data, is in WATCHLIST.md.
- **Sector-cap enforcement bumped two names this week for the first time in
  several refreshes:** GEN and ANET both cleared momentum + fundamentals
  inside the top-24 cut, but Information Technology was already at 9/24
  (37.5%) without them — both moved to sector-capped alternates rather than
  pushing IT over the ~40% cap. The cap did what it's designed to do.
- **Gemini reliability was the best since 08-28**: 6 of 7 initial
  submissions (5 fundamentals batches + the satellite candidate query)
  completed clean on the first try. One batch (RVTY/APA/MET/IVZ/EXPD/
  LITE/INCY/TMO/MRK) came back containing only its citation list — a new
  truncation variant ("citations only, no body"). A same-query resubmit ran
  20+ minutes then failed outright (`curl: 500`); splitting it into two
  smaller sub-batches succeeded cleanly on the first try. No figure below
  traces to an incomplete report.
- **Satellite: 5 names (was 7, -2 net, no new adds).** Retained RIGL
  (held), CGEM, PLPC, SHIP, GNK — all momentum-confirmed clean. Dropped
  **MNKD** (mechanical stop-out today, see Closed Trades) and **ZYME** (real
  momentum reversal — 6M relative return turned negative for the first time
  since it was added, even though still above both MAs). **No new
  candidates were added or even screened for fundamentals/catalyst this
  week**: MNKD's stop-out put the biotech sub-sector at its second
  consecutive loss, triggering the 2-strike cooldown (no new biotech
  entries through 2026-09-25) — this week's 8 Gemini-sourced biotech
  candidates (XERS, OCUL, CUE, ZNTL, CAPR, FATE, SVRA, AVXL) were skipped
  outright per STEP 7e rather than researched and discarded. On the
  industrials side, 6 candidates (RCAT, LUNR, EOSE, RDW, NSSC, MLR) were
  sourced with real catalysts but all failed either the momentum gate
  (RCAT/LUNR/EOSE/RDW/NSSC, -3.7pp to -49pp 3M relative return) or the
  sector-fit check (MLR classifies as Consumer Cyclical/Auto Parts via
  `fmp.sh profile`, not Industrials, despite narrative framing) — the same
  "structured source beats narrative" pattern flagged in prior weeks.
- **Core sector mix (24 names):** semis/AI-hardware cluster (DELL, HPE, MU,
  STX, NTAP) 5/24 (20.8%), well under the 40% cap. Information Technology
  is the largest GICS grouping at 9/24 (37.5%, right at the cap after GEN
  and ANET were bumped to alternates), followed by Health Care 5,
  Financials 4, Energy 3, Consumer Discretionary 3 — 5 distinct sectors.
  Full breakdown and the complete failed-fundamentals/alternates audit are
  in WATCHLIST.md.

### What Worked
- **Mechanical stop and thesis-broken discipline both fired exactly as
  designed.** APA's mandatory two-week thesis-broken exit executed at the
  first available session after the triggering refresh (09-08), regardless
  of P&L, and happened to close for a gain (+3.92%) — this week's fresh
  fundamentals check on APA (13% meaningful Sell lean) independently
  confirms the exit call was correct, not just rule-compliant. MNKD's stop
  fired mechanically with no override.
- **The 2-strike sub-sector cooldown fired correctly on its second-ever
  trigger** (biotech, after OCUL in July) — the mechanism was designed for
  exactly this scenario and worked without any session needing to
  improvise: MNKD's stop-out was immediately recognized as the second
  consecutive biotech loss, and this week's screen refresh correctly
  skipped researching any new biotech candidates rather than screening them
  and then discarding them for the cooldown after the fact.
- **The weekly screen refresh ran on schedule for a fourth consecutive
  Friday**, and this week's Gemini reliability was the cleanest since
  08-28 — only one of seven initial submissions needed a resubmit, versus
  multiple resubmits/failures in most prior weeks.
- **The trade-log reconciliation step (added as a standing check after the
  09-04 review's XYZ gap) found a clean match this week** — all 4 Alpaca
  fills for the period trace to their own TRADE-LOG.md entry, with no
  reconstruction needed.
- Cash floor discipline held all week (20.07%-20.45%, never breached);
  every open position confirmed carrying a live GTC trailing stop at every
  session; the SGOV-first, never-SPHY/EDGX funding-sweep rule was followed
  correctly on both sweep-backs this period.

### What Didn't Work
- **Core sleeve spent the entire period at 0 open positions** (5.5% of
  equity at the start, falling to 0% after APA's exit and staying there) —
  a direct result of 7 live-momentum-passing candidates (DELL, CRWD, DXCM,
  NTAP, MPC, VLO, PSX) failing on wide/stale opening-auction spreads on
  both 09-09 and 09-10. This is now a multi-week-running pattern first
  flagged in the 08-21 and 08-28 reviews, and it directly cost the sleeve
  its entire target allocation for the back half of this period.
- **A new, first-of-its-kind execution anomaly on APA's exit**: the market
  sell order partially filled (45 of 121 shares) then stalled indefinitely
  with no further progress for several minutes — every prior market order
  in this account's history has filled instantly and completely. Compounded
  by a second, distinct issue: `alpaca.sh orders` (the open-orders list
  endpoint) showed the order as unfilled while a direct per-order query
  correctly showed the partial fill — a stale-cache problem layered on top
  of the fill anomaly. Both resolved without loss (cancel + resubmit), but
  neither has occurred before in this account.
- **SendGrid has now been returning 401 Unauthorized since 2026-09-10,
  unresolved through the end of this period** — not a missing-credential
  case (the env-var check at the top of this session confirms
  SENDGRID_API_KEY etc. are all set), the key itself appears invalid or
  expired. Every notification since 09-10 has gone to the local
  DAILY-SUMMARY.md fallback instead of email. This needs owner action
  (rotate the SendGrid API key) — no session-level fix is possible.
- **MRK's Sell lean moved from 0% to a meaningful 12.5% in a single week**
  with no change in the underlying FCF/growth story — a reminder that a
  "pass with a flag" name can lose its qualifying status on live analyst
  sentiment alone, independent of the fundamentals theme that earned it the
  flag in the first place.

### Key Lessons
- **A recurring wide/stale-spread pattern that blocks core entries for
  multiple sessions running is now a structural cost, not noise.** This
  period it left the core sleeve at 0% of equity — its full 85% target —
  for the entire back half of the week. Prior reviews (08-21, 08-28)
  flagged this as "worth escalating... rather than re-flagging as a fresh
  observation each week"; this week is the clearest evidence yet that it
  materially affects deployment, not just occasionally blocking one or two
  names.
- **The 2-strike cooldown's design — block the sub-sector before spending
  research effort on it, not after — paid off exactly as intended this
  week.** Skipping fundamentals/catalyst research on 8 biotech candidates
  that could never have been traded regardless of how well they screened
  saved real session time versus researching them and discarding the
  results, which is what would have happened under a less careful reading
  of STEP 7e.
- **A platform-level execution anomaly (partial-fill stall + stale
  order-list cache) is a new risk category distinct from the previously
  logged session-persistence gaps and Gemini reliability issues** — this
  is the paper-trading engine itself behaving unexpectedly, not a workflow
  or research-pipeline problem. Worth a standing watch item: if a market
  order doesn't fill completely within ~1 minute, treat it as anomalous and
  verify with a direct per-order GET rather than trusting the open-orders
  list.

### Adjustments for Next Week
- Rebuild core exposure — down to 0 of 6 slots — from this week's freshly
  re-screened watchlist once spread/liquidity checks actually clear at
  market-open; DELL, CRWD, DXCM, NTAP, MPC, VLO, and PSX are the live
  momentum-passing names to re-check first.
- Escalate the SendGrid 401 to the owner explicitly in this review's email
  attempt and PR description — this is now 2+ days unresolved and needs a
  key rotation outside any session's ability to fix.
- No new satellite biotech entries before 2026-09-25 (2-strike cooldown) —
  don't re-screen the sub-sector until then regardless of how the market
  moves.
- Watch RIGL's continued approach toward its +25% satellite tighten
  threshold (currently +12.91%, easing back from a recent high).
- If the wide/stale-spread pattern blocks core entries for a third
  consecutive week, treat it as a standing infrastructure item warranting
  its own investigation (per Key Lessons above) rather than a per-session
  anomaly — it has now materially affected deployment for multiple weeks
  running.
- No core risk-cap changes (sleeve %, stop widths, tighten thresholds,
  sector-cap threshold) this week — this period's shortfalls were a
  spread/liquidity access problem, a platform execution anomaly, and a
  correctly-functioning 2-strike cooldown reducing satellite's opportunity
  set, not evidence the risk parameters themselves are miscalibrated.

### Overall Grade: B-
Every mechanical and rule-driven system that was tested this week worked
exactly as designed: APA's thesis-broken exit fired on schedule and turned
out to be fundamentally correct on re-verification, MNKD's stop protected
capital with no override, and the 2-strike sub-sector cooldown triggered
and was immediately respected by this same session's own screen refresh —
its first real test since the mechanism was added in July. The screen
refresh itself ran on time for a fourth straight Friday with the cleanest
Gemini data-quality picture since 08-28. Against that: the core sleeve
spent essentially the entire period at 0% deployed against an 85% target,
driven by a spread/liquidity pattern that has now recurred for multiple
weeks without a fix, and a genuinely new execution anomaly (a stalling
partial fill paired with a stale order-status cache) surfaced for the
first time in this account's history. Both are real operational costs, but
neither reflects a broken control — they were caught, worked around, and
documented rather than causing a bad trade or an unlogged position. A
persistently broken SendGrid integration is the other loose end carried
into next week, needing owner action rather than a session-level fix.
Grade reflects a week where every risk control did its job under real
pressure (including a first-time trigger of the cooldown mechanism), offset
by a costly, recurring execution-access problem still unresolved and one
new platform-level surprise.

---

## Week ending 2026-09-18

**Coverage note — this entry covers a single market week (2026-09-14
through 2026-09-18, a normal 5-day week).** The 09-11 review's refresh
landed on time, and this refresh is also running on schedule (fifth Friday
in a row on time) — WATCHLIST.md's "Current" section was still dated "Week
of 2026-09-11" going into this session, correctly current for the full
period.

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $93,457.24 (per week-ending-2026-09-11 review) |
| Ending portfolio | $93,429.73 |
| Week return | -$27.51 (-0.03%) |
| S&P 500 week | -0.39% (per Gemini Deep Research: a week dominated by a coordinated AI-development-pause call hitting semis/AI-capex names, a BOJ rate hike to a 31-year high pressuring the yen carry trade, Warren Buffett's retirement as Berkshire chairman, and a Nucor earnings-driven plunge) |
| Bot vs S&P | +0.36pp (bot outperformed) |
| Core trades | 0 (W:0 / L:0 / open:0) |
| Satellite trades | 0 new (RIGL held throughout, not a new trade this period; 1 open) |
| Win rate | n/a (no closed trades) |
| Best trade | n/a (no closed trades) |
| Worst trade | n/a (no closed trades) |
| Profit factor | n/a (no closed trades) |

Income sleeve (SGOV/SPHY/EDGX) is not included in the trade/win-rate stats
above. No Income-sleeve activity this period at all — no Core/Satellite
trade to trigger a sweep, and cash stayed at or above the 20% floor all
week (20.09%-20.19%) with no price-drift breach to correct.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| — | — | — | — | — | No trades closed this period — core and satellite both stayed at 0 new trades all week, valid per the Patience Rule |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| RIGL | satellite | $41.84 | $46.64 | +$547.20 (+11.47%) | 15% trailing, trigger $42.415 (hwm $49.90) |
| EDGX | income | $26.78 | $26.80 | +$14.92 (+0.07%) | 5% trailing, trigger $25.9825 (hwm $27.35) |
| SGOV | income | $100.469501 | $100.585 | +$34.07 (+0.11%) | 5% trailing, trigger $95.5605 (hwm $100.59, 294 of 294.989473856 sh covered) |
| SPHY | income | $23.36 | $22.98 | -$325.28 (-1.63%) | 5% trailing, trigger $22.23 (hwm $23.40) |

All 4 open positions confirmed carrying live GTC trailing stop orders via
`alpaca.sh orders open`, none missing (SGOV's 0.989473856-sh fractional
remainder stays unstopped, the same immaterial ~$99 dust flagged every
prior sweep). Week-end exposure (equity $93,429.73): core $0.00 (0.00%),
satellite $5,316.96 (5.69%), income $69,335.20 (74.22%), cash $18,777.57
(20.10%, above the 20% floor). Core sleeve has now been at 0 open
positions for 16 consecutive trading sessions since APA's 09-08 exit — see
"What Didn't Work" below.

### Watchlist Refresh
- **Core: 24 names (was 24, composition changed materially).** Full
  503-name universe re-screened via fresh Alpaca bars. **A real tooling fix
  this week: FMP's free-tier `cashflow`/`growth` endpoints were 402'ing
  because `scripts/fmp.sh` defaults to `limit=8`, but the account's actual
  plan caps `limit` at 5** — passing `limit=5` explicitly got 3 names
  through (AMD, INTC, MRNA) before the account's full daily quota hit a
  hard `429`/"Limit Reach" wall for the rest of the session, including a
  1.2s-delayed retry round on the 55 remaining names. All 55 were instead
  sourced from 6 parallel Gemini Deep Research batches (~10 tickers/batch),
  all 6 of which completed cleanly on the first submission — the best
  fundamentals-batch reliability of any refresh to date. New this week
  (15): AMD, MRVL, PANW, INTC, RVTY, ZBRA, VEEV, CNC, TMO, NUE, INCY, WST,
  STT, CPAY (14 actually new or promoted from prior alternates benches;
  see WATCHLIST.md for the full per-ticker audit). Retained (9): DELL, HPE,
  MPC, VLO, CRL, HUM, PSX, NTAP, IQV. Dropped from the prior 24-name list
  on this week's momentum re-rank or fundamentals: MU, STX, WDAY, CRM, GPC,
  BBY, ABNB, BNY, MET (all fell below the top-24 cut or a sector cap this
  week — MU/STX/CRM/WDAY specifically bumped by the Information Technology
  sector cap despite still passing fundamentals) — full ticker-by-ticker
  audit, including 16 names that failed fundamentals this week and the
  complete sector-capped/cut-line alternates benches, is in WATCHLIST.md.
- **Sector-cap enforcement bound two sectors simultaneously for the first
  time:** Information Technology and Health Care both landed exactly at
  9/24 (37.5%), each holding out a bench of otherwise-qualifying names
  (10 IT names including MU, STX, ANET, MSFT, PLTR; 5 Health Care names
  including WAT, A, MRK, DXCM, DGX) — the cap did what it's designed to do
  on both fronts at once, a first.
- **Data-quality watch item:** MRK's analyst Sell lean, which triggered its
  exclusion on 09-11 at a reported 12.5%, reads as 0% in this week's
  consolidated Gemini report with no change in the underlying FCF/growth
  story. Treated as a pass this week per the report in hand, but flagging
  the swing itself — a rating this volatile between weekly refreshes, with
  no news event to explain it, is a reason for continued skepticism rather
  than confidence in either figure.
- **Corporate-action guard:** SNDK still carries an implausible price level
  ($1,614.39) and now also fails the momentum gate outright (3M rel.
  -20.5%); still excluded. Two new single-day-move flags this week (MRVL
  +32.5% on 06-02, INTC +23.6% on 04-24) were sanity-checked as isolated,
  moderate-magnitude, earnings-season-dated moves with no stitching/spinoff
  signature, and treated as real rather than excluded.
- **Satellite: 7 names (was 5, +2 net, no drops).** Retained RIGL (held),
  CGEM, PLPC, SHIP, GNK — all momentum-confirmed clean. **Added ALNT
  (Allient) and FEIM (Frequency Electronics)**, both industrials, both
  clearing momentum, growth (+10.1%/+85% and +69.8%/+565% YoY
  rev/earnings respectively), a Buy-side analyst consensus, and a dated
  catalyst (Q2 earnings + STAN restructuring for ALNT; a Q1 FY27 earnings
  beat plus a record $129M defense/space backlog for FEIM). Per STEP 7e,
  **no biotech candidates were sourced or screened at all this week** —
  the satellite Gemini query was scoped to industrials only from the
  outset, since the 2-strike cooldown (active through 2026-09-25) was
  already known going in. Five industrials candidates with real catalysts
  (WLDN, BBCP, DCO, KFRC, GRC) were sourced and confirmed on sector fit but
  all failed the momentum gate — full detail in WATCHLIST.md.
- **Session note:** this session's container restarted mid-run, partway
  through polling the 6 Gemini fundamentals batches. All 6 had already
  completed and their results — along with the rest of the session's
  working files (bars, momentum calcs, satellite research) — survived on
  disk, so no research was lost or had to be redone; only the in-flight
  polling loop itself needed restarting.

### What Worked
- **A real, actionable tooling bug was found and fixed this session**: FMP
  free-tier accounts cap the `limit` query parameter at 5, and
  `scripts/fmp.sh` was defaulting to 8, causing every `cashflow`/`growth`
  call to 402 regardless of the per-symbol allowlist question flagged in
  prior weeks. Passing `limit=5` explicitly got 3 real names through before
  the day's quota was separately exhausted — a partial win, but a genuine
  root-cause fix rather than another documented workaround.
- Mechanical risk controls had nothing to test this week (zero trades, one
  held satellite position) but performed a clean no-op: RIGL's stop never
  came close to triggering, no stop was tightened prematurely, the 2-strike
  cooldown tracker was checked and correctly left unchanged every single
  session, and the cash floor never dipped below 20% at any point.
- The screen refresh ran on schedule for a fifth consecutive Friday, with
  the cleanest Gemini fundamentals-batch completion rate of any refresh to
  date (6 of 6 batches complete on the first submission, zero resubmits).
- The satellite screen correctly respected the biotech cooldown by not
  spending any research budget on biotech candidates at all this week,
  rather than sourcing and then discarding them — the same discipline the
  09-11 review noted paid off the first time the cooldown was tested.
- The session's container restart mid-run was a real resilience test this
  workflow hadn't faced before, and it passed: all completed research
  (bars, fundamentals batches, satellite report) persisted on disk and
  nothing had to be redone.

### What Didn't Work
- **Core sleeve has now been at 0 open positions for 16 consecutive trading
  sessions (over 3 calendar weeks) since APA's 09-08 exit**, against an 85%
  target allocation. Unlike the wide/stale-opening-spread pattern flagged
  in the 08-21/08-28/09-11 reviews as the blocker, this week's daily
  session notes (09-14 through 09-17) point at a different, arguably worse
  symptom: several sessions explicitly recorded that no "Approved Trades
  (verified)" list was ever produced by the research pipeline at any
  window, even on 09-16 when that day's pre-market research was described
  as "fully clean (non-truncated) for the first time in 5 sessions." A
  clean research pass that still doesn't produce an approved candidate is
  a distinct failure mode from a truncated one, and it's now the proximate
  cause blocking a 16-session-and-counting core drought. This lives in the
  daily workflow logic (`.claude/commands/market-open.md` /
  `routines/market-open.md` and related), outside this weekly-review
  session's file scope to fix (STEP 11 only commits `memory/` files) — see
  Key Lessons and Adjustments.
- **SendGrid has now been returning 401 Unauthorized for 12+ consecutive
  notification windows across 9 sessions since it was first caught on
  2026-09-10** — more than a full week unresolved. This session will
  attempt the send again per STEP 10 and fall back to the local file if it
  still fails; either way, this is now overdue for owner action (a key
  rotation) that no session can perform.
- MRK's analyst Sell lean swinging from a reported 12.5% (09-11) to 0%
  (this week) with no underlying news is a reminder that single-week
  analyst-consensus figures from Gemini's aggregation carry real
  week-to-week noise, independent of the truncation/fabrication failure
  modes already tracked — worth treating any borderline Sell-lean call as
  provisional rather than definitive.

### Key Lessons
- **A clean, non-truncated research pass is necessary but not sufficient
  for the daily workflow to actually surface a trade candidate.** Prior
  reviews (08-21, 08-28, 09-11) diagnosed the core drought as a
  spread/liquidity access problem; this week's session notes suggest the
  research-to-approved-candidate pipeline itself may be the more
  proximate blocker on at least some of these 16 sessions, since a
  "fully clean" research pass (09-16) still produced no approved
  candidate. These are not necessarily competing explanations — both
  could be true on different days — but the second one hasn't been
  investigated with the same rigor and needs to be, since it points at a
  different fix (the buy-side candidate-approval logic, not the
  open-auction spread check).
- **Fixing a tool's actual constraint (FMP's `limit<=5` cap) beats
  documenting another workaround.** Every prior review's FMP notes
  described *symptoms* (402s, an inferred per-symbol allowlist, a daily
  quota) without isolating that the shortlist calls were tripping a
  parameter limit the wrapper script itself was violating by default.
  Isolating and passing the correct parameter got real data through for
  3 names this week that would otherwise have gone to Gemini by default
  assumption — worth checking whether other FMP endpoints in
  `scripts/fmp.sh` carry similar undocumented parameter caps.
- Sector-cap enforcement binding on two GICS sectors in the same week
  (Information Technology and Health Care both at exactly 9/24) confirms
  the cap mechanism scales correctly as momentum concentrates in more than
  one place at once, not just the semis/AI-hardware cluster it was
  originally designed around.

### Adjustments for Next Week
- **Escalate the core-drought root cause explicitly**: the next session
  with access to the daily workflow files should investigate why a
  "fully clean" research pass (09-16) still failed to produce an
  "Approved Trades (verified)" list, as a distinct question from the
  wide-spread pattern already being tracked. 16 consecutive sessions at
  0% core exposure against an 85% target is no longer a one-off — it is
  the single largest unexplained gap in this account's operating history.
- **Escalate the SendGrid key rotation to the owner again**, now that it
  has passed the one-week mark unresolved — this is squarely outside any
  session's ability to fix and needs explicit owner action.
- Re-verify the momentum/FCF/rating buy-side gate fresh at the next
  session using this week's rebuilt 24-name core list; DELL, HPE, AMD,
  CRWD, MRVL, PANW top the list by momentum and are the first names to
  re-check once/if the candidate-approval blocker above is resolved.
- No new satellite biotech entries before 2026-09-25 (2-strike cooldown
  still active) — ALNT and FEIM (industrials) are now available for
  satellite entry subject to the normal buy-side gate.
- Watch RIGL's continued unrealized gain (+11.47%) against the +25%
  satellite tighten threshold — still a meaningful distance away.
- Carry forward the FMP `limit=5` fix as institutional knowledge: try
  `fmp.sh cashflow/growth SYM period 5` before assuming 402/429 means "no
  data available," and only fall back to Gemini once the daily quota is
  confirmed exhausted (a `429` after a `limit=5` retry, or an explicit
  "Limit Reach" body).
- No core risk-cap changes (sleeve %, stop widths, sector-cap threshold)
  this week — this period's shortfall is a workflow/tooling reliability
  question (why the daily pipeline isn't producing approved candidates,
  and a still-broken notification integration), not evidence the risk
  parameters themselves are miscalibrated.

### Overall Grade: C+
A quiet week by trade count (zero trades, one held position) that still
produced real value: a genuine root-cause fix to the FMP `limit` parameter
bug, the cleanest Gemini fundamentals-batch run to date, two new
well-documented satellite names, and a mid-session container restart that
the workflow's on-disk persistence absorbed without losing any completed
research. Every mechanical risk control that had something to check
(RIGL's stop, the cash floor, the 2-strike cooldown) did its job correctly
because there was nothing to get wrong. But the core sleeve's drought has
now reached 16 consecutive sessions against an 85% target with a newly
surfaced, more specific symptom (clean research still not producing an
approved candidate) that no session has yet investigated, and SendGrid has
now been broken for more than a full week without owner action. Grade
reflects a week of solid, if modest, process wins offset by two compounding
operational gaps that are each now overdue for a fix outside this session's
own file scope.

---

## Week ending 2026-09-25

**Coverage note — this entry covers a single market week (2026-09-21 through
2026-09-25, a normal 5-day week).** The 09-18 review's refresh landed on
time, and this refresh is also running on schedule (sixth Friday in a row
on time) — WATCHLIST.md's "Current" section was still dated "Week of
2026-09-18" going into this session, correctly current for the full period.

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $93,429.73 (per week-ending-2026-09-18 review) |
| Ending portfolio | $93,469.47 |
| Week return | +$39.74 (+0.04%) |
| S&P 500 week | +1.27% (computed from SPY close-to-close, $761.69 -> ~$771.34; Gemini Deep Research's benchmark report gave rich qualitative color — a narrow, mega-cap-led advance masking broad-based weakness, 8 of 11 sectors negative, driven by a Friday rally on Iran-conflict de-escalation news after a historic mid-week Treasury-yield spike (10Y to 5.225%, 30Y to 5.502%) — but never stated an explicit headline weekly percent change or index close despite being asked for one; flagging this gap per the data-quality guard rather than silently trusting a number that wasn't actually given) |
| Bot vs S&P | -1.23pp (bot underperformed) |
| Core trades | 3 (W:0 / L:0 / open:3) |
| Satellite trades | 0 new (RIGL held throughout, not a new trade this period; 1 open) |
| Win rate | n/a (no closed trades) |
| Best trade | n/a (no closed trades) |
| Worst trade | n/a (no closed trades) |
| Profit factor | n/a (no closed trades) |

Income sleeve (SGOV/SPHY/EDGX) is not included in the trade/win-rate stats
above. This period's income activity was three SGOV sales: two pre-trade
funding sweeps (09-22 for the HPE buy, 09-23 for the AMD buy) and one
standalone price-drift-guard sweep (09-25, cash had drifted 0.09-0.16pp
below the 20% floor for 4 consecutive sessions purely from price movement) —
all three executed exactly as TRADING-STRATEGY.md specifies. See "What
Didn't Work" below for a structural gap this activity has now exposed in
the Income sleeve's internal composition.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| — | — | — | — | — | No trades closed this period — valid per the Patience Rule, and notable given three new core positions opened (see below) |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| AMD | core | $621.28 | $630.85 | +$143.55 (+1.54%) | 10% trailing, trigger $575.055 (hwm $638.95) |
| CRWD | core | $261.70 | $252.25 | -$330.80 (-3.61%) | 10% trailing, trigger $237.474 (hwm $263.86) |
| HPE | core | $62.78 | $62.94 | +$24.00 (+0.26%) | 10% trailing, trigger $59.085 (hwm $65.65) |
| RIGL | satellite | $41.84 | $48.18 | +$722.76 (+15.15%) | 15% trailing, trigger $42.415 (hwm $49.90) |
| EDGX | income | $26.78 | $27.06 | +$205.37 (+1.03%) | 5% trailing, trigger $25.9825 (hwm $27.35) |
| SGOV | income | $100.52 | $100.655 | +$2.29 (+0.13%) | 5% trailing, trigger $95.627 (hwm $100.66, 16 of 16.99 sh covered) |
| SPHY | income | $23.36 | $22.78 | -$496.48 (-2.48%) | 5% trailing, trigger $22.23 (hwm $23.40) |

All 7 open positions confirmed carrying live GTC trailing stop orders via
`alpaca.sh orders open`, none missing (SGOV's fractional remainder stays
unstopped, the same immaterial ~$100 dust flagged every prior sweep).
Week-end exposure (equity $93,469.47): core $27,904.89 (29.85%), satellite
$5,492.52 (5.88%), income $41,392.78 (44.28%), cash $18,851.49 (20.17%,
above the 20% floor after this morning's standalone sweep).

### Watchlist Refresh
- **Core: 24 names (was 24, composition changed materially).** Full
  503-name universe re-screened via fresh Alpaca bars (S&P 500 list
  cross-validated against a second GitHub-hosted source — the second
  source proved a year stale on inspection and was used only as a sanity
  check, not the source of record; a handful of unfamiliar tickers in the
  primary list, notably "P"/Everpure, checked out as legitimate, actively
  traded constituents with clean bar-series history, not data artifacts).
  FMP's `limit=5` fix (found 09-18) got 10 of 60 shortlisted names through
  directly before the daily per-symbol allowlist wall hit; the remaining
  50 came from Gemini Deep Research, batched 10/batch. New this week (9):
  P, VEEV, WDAY, IQV, HOOD, PSX, A, META, CPAY. Retained (7): CRWD, DELL,
  AMD, PANW, HPE, MPC, VLO. Promoted from prior weeks' sector-capped
  alternates bench (2): ZBRA, DDOG, plus RVTY, TMO, WST, DXCM, MET, INCY
  re-confirmed. Dropped from the prior 24-name list on this week's momentum
  re-rank or fundamentals: MRVL, INTC, CRL, HUM, CNC, NUE, STT — see
  WATCHLIST.md for the full ticker-by-ticker audit, including 14 names
  that failed fundamentals this week (MRNA, ILMN, FTNT, CRL, HPQ, SWKS,
  BBY, IT/Gartner, WAT, TGT, ABBV, PFG, SMCI, SOLV) and 8
  sector-capped Information Technology alternates.
- **Data-quality incident this week: a second occurrence of the
  "citations-only, zero-body-text" Gemini failure mode** (first documented
  09-11), this time on a 10-ticker fundamentals batch (NOW, NTAP, P, PFG,
  PSX, PANW, RVTY, SMCI, SOLV, SWKS). A same-size resubmit failed the exact
  same way a second time; splitting into a 5-ticker sub-batch, then a
  3-ticker sub-batch, then individual single-ticker queries for the last
  few names (NOW/NTAP/PFG together, PSX alone, "P" alone) finally got real
  content for all 10. No figures were taken from either failed response
  per the data-quality guard — this cost real wall-clock time but produced
  a fully verified table with zero data-unavailable gaps.
- **Core sector mix (24 names):** Information Technology 9/24 (37.5%,
  right at the ~40% cap — 8 more IT names, including NTAP, PLTR, CRM, NOW,
  ANET, MSFT, FFIV, AAPL, held out as sector-capped alternates), Health
  Care 8/24 (33.3%), Energy 3 (MPC, VLO, PSX), Financials 3 (HOOD, CPAY,
  MET), Communication Services 1 (META) — 5 distinct sectors. The semis +
  AI-hardware cluster specifically (DELL, AMD, HPE) is only 3/24 (12.5%),
  well under its cap — MRVL, INTC, STX, MU all either failed the momentum
  gate this week or were separately IT-sector-capped.
- **Satellite: 7 names (was 7, composition changed).** Retained RIGL
  (held), PLPC, SHIP, ALNT, FEIM. Dropped **CGEM** — a real, negative
  catalyst development (CLN-978 trial-data release delayed to December,
  confirmed via WebSearch, stock -22% on 09-23) that also failed the
  momentum gate outright; and **GNK** — a narrow momentum-gate miss (6M
  relative return turned marginally negative, no adverse catalyst). Added
  **TH** (Target Hospitality, industrials) and **XNCR** (Xencor,
  biotech) — XNCR is the first new biotech satellite name since the
  2-strike cooldown lifted today.
- **Biotech 2-strike cooldown LIFTED today (2026-09-25)** after two weeks
  (OCUL 07-23, MNKD 09-11). This week's satellite screen sourced both
  biotech and industrials candidates for the first time since the trigger.
  Of 13 fresh candidates sourced (6 industrials, 7 biotech), only 3
  (RDW, TH, XNCR) cleared the momentum gate — the other 10, several with
  genuinely strong fundamentals and real catalysts (LUNR, DYN, MESO, VCEL,
  VERA), were excluded purely on price action, underscoring that the
  research agent's candidate list is a starting point, not a pass. RDW
  itself cleared momentum and cap/sector but was held off on a conflicting
  analyst-rating read (one source "Hold" with a meaningful ~18% Sell lean,
  another "Buy") — treated as unconfirmed rather than picking the
  favorable number.

### What Worked
- **The 16-consecutive-session core drought ended this week.** Three new
  core positions (HPE 09-22, AMD 09-23, CRWD 09-24) were opened, filling
  half the sleeve's 6-slot cap and using 3 of the week's 6-trade budget —
  the first core buys since APA's 09-08 exit. The 09-18 review's escalated
  "Key Lesson" (clean research passes weren't producing approved
  candidates) appears to have resolved itself, though no session log
  explicitly documents what changed in the buy-side gate logic — worth
  confirming this wasn't a one-week coincidence.
- The data-quality guard caught a real, live-money-relevant issue for the
  second time in as many months: CGEM's disputed "unverified Q4 2026
  catalyst claims" (flagged in yesterday's 3pm note) turned out to be a
  genuine negative development (a trial-data delay), not a fabrication —
  the guard correctly forced independent verification before either
  keeping or dropping the name, and the WebSearch confirmation resolved it
  cleanly within this session.
- Mechanical stop discipline had nothing to test this week (no closes) but
  the risk sweep was clean every session: all 7 positions carried live GTC
  stops throughout, no stop was tightened prematurely, and the 2-strike
  cooldown tracker was correctly left unchanged until it mechanically
  lifted today.
- The Income sleeve's price-drift guard (added 08-07) fired correctly and
  automatically on 09-25 — a standalone SGOV sale restored cash to 20.14%
  after 4 sessions of sub-floor drift, exactly as the rule specifies.
- The screen refresh landed on schedule for a sixth consecutive Friday,
  and this week's Gemini truncation incident, while a real recurrence, was
  fully resolved within the session (see "What Didn't Work") rather than
  producing a data-unavailable gap in the final table.

### What Didn't Work
- **The Income sleeve's internal composition has drifted far from its
  target split without anyone tracking it.** As of today: SGOV $1,710
  (4.1% of the sleeve) vs. a 50% target (~$20,700), SPHY $19,500 (47.1%)
  vs. a 25% target, EDGX $20,183 (48.8%) vs. a 25% target. This is the
  direct, cumulative result of every buy-funding sweep correctly drawing
  from SGOV first (per the rule) with no offsetting mechanism that ever
  tops SGOV back up — the strategy document specifies SGOV as "the
  designated funding source" and the dividend-reinvestment target, but has
  no rule for replenishing it after repeated draws. This is not a rule
  violation (every individual sweep followed TRADING-STRATEGY.md exactly)
  but it is a real, growing structural gap: SGOV is meant to be the
  sleeve's most liquid, lowest-risk component and is now its smallest by a
  wide margin. This week's scheduled task did not include an Income-sleeve
  rebalance step (Part C, as described in TRADING-STRATEGY.md and
  routines/weekly-review.md, was not part of this run's instructions), so
  no rebalancing trade was placed — flagging this explicitly rather than
  taking an unrequested rebalancing action outside this session's given
  scope. This needs either an explicit rebalance this week's follow-up
  session, or the standing weekly-review scope to be reconciled with
  TRADING-STRATEGY.md's documented Part C.
- **A second occurrence of Gemini's "citations-only" truncation failure**
  (first seen 09-11) cost real wall-clock time this session — a same-size
  resubmit failed identically before progressively smaller resubmits (5
  tickers, then 3, then individual) finally worked. This is now a
  confirmed recurring failure mode, not a one-off, and it scales with
  batch size in a way this session had to discover by trial and error
  rather than by a documented threshold.
- SPHY continues its multi-week high-yield-credit-outflow drift
  (-2.48% unrealized this week, -1% to -2.5% every week since mid-August)
  — still well inside its 5% stop, not a break, but a persistent enough
  pattern that it's now a standing watch item across six consecutive
  reviews.
- CRWD's entry (09-24) is the week's weakest new position (-3.61%
  unrealized), pulling back after a strong run on sector-wide
  rate-pressure/valuation-reset dynamics per this week's daily notes — no
  company-specific news, well inside the -7% hard cut, not a thesis break.
- SendGrid remains broken: a direct connectivity test run as part of this
  session (`bash scripts/sendgrid.sh`) still returns `401 Unauthorized`.
  This is now several weeks unresolved and squarely outside any session's
  ability to fix — see Adjustments below.

### Key Lessons
- **A sweep-side rule that only ever draws down one component of a
  multi-asset sleeve needs an explicit replenishment mechanism, or the
  sleeve's composition will monotonically drift toward the rule's own
  blind spot.** The Income sleeve's SGOV-first funding rule is correct in
  isolation (it protects SPHY/EDGX's thinner liquidity) but nothing in
  TRADING-STRATEGY.md currently restores SGOV's share after a string of
  draws — after roughly ten weeks of live trading, SGOV has gone from the
  sleeve's largest component by design to its smallest by an order of
  magnitude. The same category of gap (a rule correct for a single event
  but with no accumulation-aware complement) is what produced the 08-07
  cash-floor price-drift issue; this is the same root pattern showing up
  in a different rule.
- **A truncation failure mode confirmed once should be assumed to recur,
  and its remediation path (split size) should be recorded rather than
  rediscovered.** This week needed three rounds of shrinking batch size
  to work around the same "citations-only" failure documented 09-11 — a
  standing note on roughly what batch size tends to survive would save a
  round or two of resubmits next time this happens.
- The satellite screen's low hit rate this week (3 of 13 sourced
  candidates cleared momentum) is a healthy sign the momentum gate is
  doing its job, not a process problem — several excluded names had
  genuinely strong fundamentals and real catalysts, reinforcing that
  Gemini's candidate list is correctly treated as a sourcing tool, not a
  pre-screened shortlist.
- Ending a 16-session core drought without a clear record of *why* the
  buy-side gate started producing approved candidates again is a gap in
  its own right — if the fix was incidental (e.g. spreads simply
  normalized) rather than a deliberate change, the same drought could
  recur without warning.

### Adjustments for Next Week
- **Escalate the Income sleeve composition gap**: either run an explicit
  Part C-style rebalance in the next session that has the mandate to do
  so, trimming SPHY/EDGX back toward the 25%/25% target and restoring
  SGOV toward 50%, or formally reconcile this workflow's scope with
  TRADING-STRATEGY.md and routines/weekly-review.md so future Friday runs
  know whether the Income rebalance is in or out of scope. Flagging this
  in this week's email and PR description as the single highest-priority
  open item.
- Record the Gemini batch-size finding from this session (10-ticker
  batches have now failed citations-only twice; smaller batches recovered
  cleanly) as institutional knowledge for the next weekly-review run.
- Re-verify DELL live at the next buy-side gate opportunity — it has
  failed the opening-auction spread check three straight sessions (09-22,
  09-23, 09-25) despite clean live momentum every time, per this week's
  daily notes; also revisit RDW's conflicting rating data with a fresh
  source before the next satellite screen.
- Continue monitoring CRWD's pullback (-3.61%, no thesis break yet), RIGL's
  approach toward its +25% satellite tighten threshold, and SPHY's
  multi-week softness.
- Escalate SendGrid's continued outage to the owner again — this has now
  been broken across multiple consecutive weekly reviews with no session
  able to self-resolve it.
- No core risk-cap changes (sleeve %, stop widths, sector-cap threshold)
  this week — the drought ending and the Income-sleeve composition gap are
  both process/mechanics findings, not evidence the risk parameters
  themselves are miscalibrated.

### Overall Grade: B-
The headline result was a modest, roughly flat week (+0.04%) that
underperformed a narrow, mega-cap-led S&P 500 rally by about 1.2 points —
unremarkable on its own. But the more consequential story is structural:
the 16-session core drought that dominated the last several reviews'
grading ended cleanly, with three new positions opened inside normal risk
limits and no forced trades. The satellite screen handled a real
data-quality test correctly (CGEM's disputed catalyst turned out to be a
genuine deterioration, caught and acted on before this week's list was
finalized), and the newly-reopened biotech cooldown was exercised with
real discipline (10 of 13 fresh candidates rejected on price action alone,
one held back on ambiguous rating data rather than a convenient read).
Set against that: this session surfaced a real, multi-week-old structural
gap in the Income sleeve's internal composition that nobody had been
tracking, and Gemini's citations-only truncation recurred for a second
time, costing real session time to route around. Grade reflects a week
where the process fundamentals (buy-side gate, momentum discipline,
data-quality verification) worked better than they have in over a month,
offset by one newly-discovered and one already-recurring operational gap
that both need explicit follow-up.


---

## Week ending 2026-10-02

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $93,469.47 (per 09-25 review) |
| Ending portfolio | $95,103.67 |
| Week return | +$1,634.20 (+1.75%) |
| S&P 500 week | -0.21% (SPY close 09-25 $771.35 -> 10-02 last quote ~$769.7; Gemini benchmark query unavailable, 429 — computed from Alpaca) |
| Bot vs S&P | +1.96pp |
| Core trades | 1 (W:0 / L:0 / open:1) — PANW 09-28 |
| Satellite trades | 0 new (RIGL held; open:1) |
| Win rate | n/a (no closed trades) |
| Best trade | HPE +10.43% (core, open) |
| Worst trade | SPHY -3.77% (income, open); worst core: none negative |
| Profit factor | n/a |

Phase P&L: -4.90% vs $100k start. Income sleeve excluded from trade stats;
no Income trades this week.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| — | — | — | — | — | None closed |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| AMD | core | $621.28 | $633.75 | +$187.05 (+2.01%) | 10% trailing |
| CRWD | core | $261.70 | $270.60 | +$311.50 (+3.40%) | 10% trailing |
| HPE | core | $62.78 | $69.33 | +$982.50 (+10.43%) | 10% trailing |
| PANW | core | $380.23 | $403.20 | +$459.40 (+6.04%) | 10% trailing |
| RIGL | satellite | $41.84 | $47.15 | +$605.34 (+12.69%) | 15% trailing |
| EDGX | income | $26.78 | $26.93 | +$113.91 (+0.57%) | 5% trailing |
| SGOV | income | $100.52 | $100.43 | -$1.53 (-0.09%) | 5% trailing |
| SPHY | income | $23.36 | $22.48 | -$753.28 (-3.77%) | 5% trailing (~1% away) |

Exposure (equity $95,103.67): core $37,440.75 (39.4%), satellite $5,375.10
(5.7%), income $41,040.83 (43.2%), cash $11,246.89 (11.8%).

### Watchlist Refresh
- Core: 2 added (MU, STX), 6 dropped: CPAY/MET/INCY (below 50-day MA)
  and DDOG/ZBRA/WDAY (sector cap -> alternates). 20 names. Fundamentals for
  retained names carried from 09-25; MU/STX/LITE verified via WebSearch
  (Gemini 429, FMP 402 wall). Unverifiable new names left off ("data
  unavailable").
- Satellite: 0 added, 2 dropped (PLPC, SHIP — below 50-day MA). 5 names.
  No new candidates sourced (Gemini outage) — WATCHLIST.md.
- **Core sector mix (20):** IT 8 (40%), Health Care 7, Energy 3,
  Financials 1, Comm Services 1.

### What Worked
- +1.75% vs S&P -0.21%: HPE (+8.5% on 10-02), AMD, PANW, CRWD all green.
- PANW entry 09-28 (+6.0%) was the stronger pick over INCY, which has now
  fallen below its 50-day MA.
- Momentum gate again dropped fading names (CPAY, MET, INCY, PLPC, SHIP).

### What Didn't Work
- **Deployment malfunction flag (Patience Rule):** Core+Satellite ~45% of
  equity this week and ~35.7% last week — below 60% for 2 consecutive weeks.
  Income sleeve is 43.2% vs its 15% cap and cash 11.8% vs 5% floor; ~$30k of
  excess Income/cash is idle relative to target. Only 1 core buy all week;
  Gemini 429 meant no "Approved Trades" list daily since ~09-26, so buy
  windows held.
- Gemini Deep Research 429 outage (6+ days) blocked benchmark, fundamentals
  batches and satellite sourcing; FMP 402 on every symbol tried.
- SPHY -3.77%, stop ~1% below price.
- Income sleeve composition still unrebalanced (SGOV ~4%); Part C not in
  this run's scope.

### Key Lessons
- A single-provider dependency (Gemini) for the "Approved Trades" gate
  starved deployment; there is no fallback that lets sessions approve
  watchlist buys when it is down.
- Carrying forward verified fundamentals + WebSearch for new names is a
  workable degraded mode, but cannot source new satellite catalysts.

### Adjustments for Next Week
- Owner action: restore/raise Gemini quota; and authorize either an Income
  rebalance (trim SPHY/EDGX to the 15% sleeve cap, redeploy ~$25k into
  Core/Satellite) or a WebSearch-based approval fallback so deployment
  reaches the 60%+ target. Flagged as malfunction per Patience Rule; no
  rule change made (risk caps untouched).
- SPHY/EDGX stop orders expire 2026-10-13 — renew.
- Re-run satellite sourcing once Gemini is back; RDW and DELL re-verify.

### Overall Grade: B
Beat the S&P by ~2pp with all core names green, but deployment is stuck
well under target, the Income sleeve breaches its cap, and the research
tooling was down most of the week.

---

## Week ending 2026-10-09

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $95,103.67 (per 10-02 review) |
| Ending portfolio | $96,243.99 |
| Week return | +$1,140.32 (+1.20%) |
| S&P 500 week | +1.16% (SPY close 10-02 $769.64 -> 10-09 $778.57; Gemini benchmark unavailable, computed from Alpaca) |
| Bot vs S&P | +0.04pp |
| Core trades | 0 (W:0 / L:0 / open:0 new; 4 positions held) |
| Satellite trades | 0 (RIGL held; open:1) |
| Win rate | n/a (no closed trades) |
| Best trade | HPE +16.94% (core, open) |
| Worst trade | SPHY -3.43% (income, open); worst core: AMD -2.16% (open) |
| Profit factor | n/a |

Phase P&L: -3.76% vs $100k start. No trades of any sleeve this week.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| — | — | — | — | — | None closed |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| AMD | core | $621.28 | $607.87 | -$201.18 (-2.16%) | 10% trailing |
| CRWD | core | $261.70 | $274.67 | +$453.95 (+4.96%) | 10% trailing |
| HPE | core | $62.78 | $73.42 | +$1,595.33 (+16.94%) | 7% trailing |
| PANW | core | $380.23 | $418.33 | +$762.00 (+10.02%) | 10% trailing |
| RIGL | satellite | $41.84 | $49.08 | +$825.36 (+17.30%) | 15% trailing |
| EDGX | income | $26.78 | $27.18 | +$294.67 (+1.48%) | 5% trailing |
| SGOV | income | $100.52 | $100.51 | -$0.11 (-0.01%) | 5% trailing |
| SPHY | income | $23.36 | $22.56 | -$684.80 (-3.43%) | 5% trailing (~1.5% away) |

Exposure (equity $96,243.99): core $38,110.40 (39.6%), satellite $5,595.12
(5.8%), income $41,291.58 (42.9%), cash $11,246.89 (11.7%).

### Watchlist Refresh
- Core: 1 added (ABBV, WebSearch-verified), 3 dropped: STX/DXCM (below
  50-day MA), META (rank 118, 6M negative). 18 names. Fundamentals for
  retained names carried (Gemini quota 429 / model 404, FMP 402 wall).
- Satellite: 0 added, 1 dropped (XNCR — below 50-day MA). 4 names. No new
  candidates sourced (Gemini down) — WATCHLIST.md.
- **Core sector mix (18):** IT 7 (39%), Health Care 7, Energy 3, Financials 1
  (4 sectors; Comm Services dropped with META).

### What Worked
- +1.20% in line with S&P +1.16%; HPE +16.9% (7% trail active), PANW +10.0%,
  RIGL +17.3%.
- Momentum gate dropped fading names (STX, DXCM, META, XNCR) without
  discretion.
- Zero forced trades; no stops hit.

### What Didn't Work
- **Deployment malfunction flag (Patience Rule), 3rd consecutive week:**
  Core+Satellite ~45% of equity (<60%). Income 42.9% vs 15% cap; cash 11.7%
  vs 5% floor. Zero trades all week because no "Approved Trades (verified)"
  list was produced (Gemini outage, now ~2 weeks).
- Gemini: `gemini-2.5-flash` retired (404); `gemini-3.8-flash` via
  GEMINI_RESEARCH_MODEL reaches the API but free-tier quota is exhausted
  (429). FMP 402 on nearly all names. No new satellite sourcing again.
- AMD slipped to -2.2%; SPHY -3.4%, stop ~1.5% below price.

### Key Lessons
- Single-provider Gemini dependency has now starved the buy gate for 2+
  weeks. The wrapper default model needs updating (scripts/gemini_research.sh
  line 56) and quota/billing needs owner attention.
- Degraded mode (Alpaca bars + WebSearch for new names) keeps the screen
  honest but cannot source satellite catalysts.

### Adjustments for Next Week
- Owner action: (1) Gemini billing/quota + change default model to a live one
  (e.g. gemini-3.8-flash); (2) authorize Income rebalance (trim SPHY/EDGX to
  15% cap, redeploy ~$25k) or a WebSearch-based approval fallback.
- SPHY/EDGX stop orders expire 2026-10-13 — renew (Monday).
- Re-run satellite sourcing once Gemini is back; re-verify DELL, MRVL, LITE.
- No rule or risk-cap changes (parameters not the cause).

### Overall Grade: B-
Matched the S&P and held all winners with no stop-outs, but the third straight
week of sub-60% deployment, an Income-cap breach, and research tooling still
down keep this from a higher grade.

---

## Week ending 2026-10-16

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $96,243.99 (per 10-09 review) |
| Ending portfolio | $92,416.36 |
| Week return | -$3,827.63 (-3.98%) |
| S&P 500 week | -0.87% (SPY close 10-09 $778.57 -> 10-15 $771.79; Gemini unavailable, computed from Alpaca; 10-16 daily bar not yet served) |
| Bot vs S&P | -3.11pp |
| Core trades | 4 closed, 0 new entries (W:1 / L:3) |
| Satellite trades | 0 (RIGL held; open:1) |
| Win rate | 25% (1 of 4 closed) |
| Best trade | HPE +7.66% / +$721.50 (core, stopped) |
| Worst trade | AMD -4.45% / -$414.75 (core, stopped); worst open: SPHY -3.93% (income) |
| Profit factor | 0.77 (gross win $721.50 / gross loss $935.07) |

Phase P&L: -7.58% vs $100k start. Realized net on closed trades: -$213.57.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| AMD | core | $621.28 | $593.63 | -$414.75 (-4.45%) | 10% trail, open gap 10-12 |
| HPE | core | $62.78 | $67.59 | +$721.50 (+7.66%) | 7% trail, open gap 10-13 (was +16.9% at 10-09) |
| PANW | core | $380.23 | $373.36 | -$137.40 (-1.81%) | 10% trail, open gap 10-14 (CPI) |
| CRWD | core | $261.70 | $250.76 | -$382.92 (-4.18%) | 10% trail, open gap 10-14 (CPI) |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| RIGL | satellite | $41.84 | $45.97 | +$470.82 (+9.87%) | 15% trailing ($42.916) |
| EDGX | income | $26.78 | $26.43 | -$261.10 (-1.31%) | 5% trailing |
| SGOV | income | $100.52 | $100.58 | +$1.07 (+0.06%) | 5% trailing |
| SPHY | income | $23.36 | $22.45 | -$778.96 (-3.90%) | 5% trailing |

Exposure (equity $92,416.36): core $0 (0%), satellite $5,240.58 (5.7%),
income $40,642.83 (44.0%), cash $46,532.94 (50.4%).

### Watchlist Refresh
- Core: 0 added by screen, MSFT promoted from alternates (FMP A-); 7 dropped:
  DELL, HPE, PANW, MU, HOOD (below 50-day MA), WST, ABBV (HC sector cap ->
  alternates). 12 names. Fundamentals for retained names carried (Gemini
  429/404, FMP 402 wall).
- Satellite: 0 added, 3 dropped (ALNT, FEIM, TH — below 50-day MA). 1 name
  (RIGL). No catalyst sourcing possible (Gemini down).
- **Core sector mix (12):** IT 4 (P, CRWD, AMD, MSFT = 33%), Health Care 5
  (VEEV, RVTY, IQV, A, TMO = 42%), Energy 3 (MPC, VLO, PSX = 25%) - 3 sectors.

### What Worked
- Trailing stops did their job in a sharp tech/AI selloff: all four core exits
  were small (-1.8% to -4.5%) or a locked gain (HPE +7.7%); no hard-cut
  breaches; RIGL held +9.9%.
- Momentum gate pruned fading names (DELL, HPE, MU, PANW, ALNT, FEIM, TH).

### What Didn't Work
- **Deployment malfunction flag (Patience Rule), 4th consecutive week:** Core
  0%, Core+Sat 5.7% of equity; cash 50.4%, Income 44.0% vs 15% cap. Zero new
  entries again - no "Approved Trades (verified)" list (Gemini outage ~3
  weeks).
- Sequence of gap-open stop-outs (10-12 to 10-14) cost -$935 on three losers;
  stops cannot protect against open gaps (known).
- Underperformed S&P by 3.1pp; ~half the book is cash/Income that earns little
  and SPHY -3.9% drags.
- Gemini still 404/429; FMP 402 on nearly all names.

### Key Lessons
- Tech/AI-hardware concentration (4 of 4 core names in IT) turned a sector
  selloff into a fully-flat core in 3 sessions; the sector-cap rule counted
  IT at 39% of names but held positions were 100% IT.
- The single-provider Gemini gate has now idled deployment for weeks; losing
  the gate is costing opportunity as well as risk.

### Adjustments for Next Week
- Owner action (repeat): restore Gemini quota + set default model to a live
  one (gemini-3.8-flash in scripts/gemini_research.sh line 56), and authorize
  Income rebalance (trim SPHY/EDGX to 15% cap) and/or a WebSearch-based
  approval fallback so Core can redeploy.
- Watchlist now diversified toward Health Care/Energy; when buys resume,
  prefer non-IT names first to avoid re-concentrating in one sector.
- Re-run satellite sourcing once Gemini returns.
- No rule or risk-cap changes (stops behaved as designed).

### Overall Grade: C-
Stops contained losses, but -4.0% vs S&P -0.9%, core fully stopped out with
no redeployment path, and research tooling still down.

---

## Week ending 2026-10-23

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $92,416.36 (per 10-16 review) |
| Ending portfolio | $92,695.01 |
| Week return | +$278.65 (+0.30%) |
| S&P 500 week | -1.01% (SPY close 10-15 $771.79 -> 10-22 $763.96; Gemini unavailable, computed from Alpaca; 10-23 bar not yet served) |
| Bot vs S&P | +1.31pp |
| Core trades | 0 (no closes, no entries) |
| Satellite trades | 0 (RIGL held; open:1) |
| Win rate | n/a (0 closed) |
| Best trade | n/a; best open: RIGL +15.0% (satellite) |
| Worst trade | n/a; worst open: SPHY -3.7% (income) |
| Profit factor | n/a |

Phase P&L: -7.30% vs $100k start. Realized this week: $0.

### Closed Trades
None.

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| RIGL | satellite | $41.84 | $48.13 | +$717.06 (+15.03%) | 15% trailing ($42.916) |
| EDGX | income | $26.78 | $26.38 | -$298.40 (-1.49%) | 5% trailing ($25.517) |
| SGOV | income | $100.52 | $100.66 | +$2.38 (+0.14%) | 5% trailing |
| SPHY | income | $23.36 | $22.49 | -$744.72 (-3.72%) | 5% trailing ($21.413) |

Exposure (equity $92,695.01): core $0 (0%), satellite $5,486.82 (5.9%),
income $40,641.08 (43.8%), cash $46,567.11 (50.2%).

### Watchlist Refresh
- Core: 1 added (ADP, Industrials; WebSearch-verified FCF ~+10%, Hold), 1
  dropped (AMD, below 50-day MA). 12 names. Fundamentals for retained names
  carried (Gemini 404/429, FMP 402 wall).
- Satellite: 0 added, 0 dropped. 1 name (RIGL). No catalyst sourcing possible
  (Gemini down). Capricor/Savara (PDUFA 11-22) noted as binary watch only.
- **Core sector mix (12):** Health Care 5 (VEEV, RVTY, IQV, A, TMO = 42%),
  Energy 3 (MPC, VLO, PSX = 25%), IT 3 (P, CRWD, MSFT = 25%), Industrials 1
  (ADP = 8%) - 4 sectors.

### What Worked
- Quiet week: no stop-outs, no gap damage; +0.30% vs S&P -1.01% (cash/Income
  buffer in a down tape).
- RIGL +15% held, no tighten needed (<+25%).

### What Didn't Work
- **Deployment malfunction flag (Patience Rule), 5th consecutive week:** Core
  0%, Core+Sat 5.9% of equity; cash 50.2%, Income 43.8% vs 15% cap. Zero new
  entries - no "Approved Trades (verified)" list (Gemini outage ~4 weeks).
- Gemini: default `gemini-2.5-flash` 404; `gemini-3.8-flash` 429. FMP 402 on
  nearly all names. Satellite sourcing impossible again.
- SPHY -3.7% drag.

### Key Lessons
- Outcome vs benchmark is flattering only because capital sits idle; the
  system is not functioning as designed (target 85% Core).
- WebSearch can verify individual names (ADP) but is too slow/noisy to
  replace Gemini for a batch screen.

### Adjustments for Next Week
- Owner action (repeat, urgent): (1) Gemini billing/quota + set default model
  to gemini-3.8-flash (scripts/gemini_research.sh line 56); (2) authorize
  Income rebalance (trim SPHY/EDGX to 15% cap) and/or a WebSearch-based
  approval fallback so Core can redeploy.
- FOMC 10-27/28 (hike risk); RIGL earnings ~11-03.
- Prefer non-IT, non-HC names first when buys resume (Energy, ADP).
- No rule or risk-cap changes.

### Overall Grade: C
Beat the S&P by 1.3pp with no losses, but fifth straight week of ~6%
Core+Satellite deployment and research tooling still down.

---

## Week ending 2026-10-30

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $92,695.01 (per 10-23 review) |
| Ending portfolio | $93,052.91 (Alpaca equity, post-close) |
| Week return | +$357.90 (+0.39%) |
| S&P 500 week | +1.24% (SPY close 10-23 $759.97 -> 10-29 $769.36; Gemini unavailable, computed from Alpaca; 10-30 bar not yet served) |
| Bot vs S&P | -0.85pp |
| Core trades | 0 (no closes, no entries) |
| Satellite trades | 0 (RIGL held; open:1) |
| Win rate | n/a (0 closed) |
| Best trade | n/a; best open: RIGL +22.6% (satellite) |
| Worst trade | n/a; worst open: SPHY -3.3% (income) |
| Profit factor | n/a |

Phase P&L: -6.95% vs $100k start. Realized this week: $0.

### Closed Trades
None.

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| RIGL | satellite | $41.84 | $51.31 | +$1,079.58 (+22.63%) | 15% trailing ($44.714, HWM $52.605) |
| EDGX | income | $26.78 | $26.20 | -$432.46 (-2.17%) | 5% trailing ($25.517) |
| SGOV | income | $100.52 | $100.73 | +$3.64 (+0.21%) | 5% trailing |
| SPHY | income | $23.36 | $22.60 | -$650.56 (-3.25%) | 5% trailing ($21.565) |

Exposure (equity $93,052.91): core $0 (0%), satellite $5,849.34 (6.3%),
income $40,602.42 (43.6%), cash $46,601.13 (50.1%).

### Watchlist Refresh
- Core: 0 added, 2 dropped (VLO below 50-day MA; TMO Health Care sector cap).
  10 names. **Abbreviated refresh:** Gemini 404/429 and FMP 402 persist, so no
  full 500-name re-screen and no new names; the 10-23 list was re-checked on
  fresh Alpaca bars only. Fundamentals carried.
- Satellite: 0 added, 0 dropped. 1 name (RIGL). No catalyst sourcing possible.
  Capricor/Savara (PDUFA 11-22) binary watch only. See WATCHLIST.md.
- **Core sector mix (10):** Health Care 4 (VEEV, RVTY, A, IQV = 40%), IT 3
  (P, CRWD, MSFT = 30%), Energy 2 (MPC, PSX = 20%), Industrials 1 (ADP =
  10%) - 4 sectors.

### What Worked
- RIGL +22.6% held, no tighten needed (<+25%); stop trails HWM $52.605.
- No stop-outs or gap damage; positive week.

### What Didn't Work
- **Deployment malfunction flag (Patience Rule), 6th consecutive week:** Core
  0%, Core+Sat 6.3% of equity; cash 50.1%, Income 43.6% vs 15% cap. Zero new
  entries - no "Approved Trades (verified)" list (Gemini outage 5+ weeks).
- Lagged S&P by 0.85pp (first lag in the idle-capital stretch; tape rose).
- Screen refresh degraded again: Gemini 404/429, FMP 402; no new sourcing.
- SPHY -3.3% and EDGX -2.2% drag.

### Key Lessons
- Idle capital now costs in up tapes; benchmark gap will keep widening
  while Core is undeployed.
- Sector cap math: with 11 names, 5 HC = 45% breaches ~40% cap - trimmed TMO.

### Adjustments for Next Week
- Owner action (repeat, urgent): (1) Gemini billing/quota + set default model
  to gemini-3.8-flash (scripts/gemini_research.sh line 56, or env
  GEMINI_RESEARCH_MODEL); (2) authorize Income rebalance (trim SPHY/EDGX to
  15% cap) and/or a WebSearch-based approval fallback so Core can redeploy.
- RIGL earnings ~11-03 (gap risk, stop-based max loss ~15% from HWM).
- Watch ADP (3M rel only +4.4%, -7% wk) and MPC/PSX (energy rolling over).
- No rule or risk-cap changes.

### Overall Grade: C-
Small gain but lagged S&P by 0.85pp; sixth straight week of ~6%
Core+Satellite deployment and research tooling still down.

---

## Week ending 2026-11-06

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $93,052.91 (per 10-30 review) |
| Ending portfolio | $91,323.35 (Alpaca equity, 11-06 live) |
| Week return | -$1,729.56 (-1.86%) |
| S&P 500 week | -3.01% (SPY close 10-30 $755.72 -> 11-05 $733.00; Gemini unavailable, computed from Alpaca; 11-06 bar not yet served; 11-05 alone -4.4%) |
| Bot vs S&P | +1.15pp |
| Core trades | 0 (no closes, no entries) |
| Satellite trades | 1 (W:0/L:1; RIGL stop-out) |
| Win rate | 0% (0/1 closed satellite) |
| Best trade | n/a (no winners); least bad: RIGL -3.92% (satellite) |
| Worst trade | EDGX -4.96% (income stop, ~-$992); RIGL -3.92% (satellite, -$186.96) |
| Profit factor | 0.00 (no winning closes) |

Phase P&L: -8.68% vs $100k start. Realized this week: -$186.96 satellite, ~-$992 income.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Reason |
|---|---|---|---|---|---|
| RIGL | satellite | $41.84 | $40.20 | -$186.96 (-3.92%) | 15% trailing stop (trigger $44.714, HWM $52.605) gapped through at 11-06 open after Q3 earnings miss + weak guidance; fill ~$4.5 below trigger |
| EDGX | income | $26.78 | $25.45 | ~-$992 (-4.96%) | 5% trailing stop 11-05; roster stays fixed, not re-bought |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| SPHY | income | $23.36 | $22.53 | -$710.48 (-3.55%) | 5% trailing ($21.565) |
| SGOV | income | $100.52 | $100.49 | -$0.51 (-0.03%) | 5% trailing |

Exposure (equity $91,323.35): core $0 (0%), satellite $0 (0%), income
$20,993 (23.0%), cash $70,330 (77.0%).

### Watchlist Refresh
- Core: 0 added, 6 dropped (P, MPC, CRWD, PSX, IQV below 50-day MA; A
  Health Care sector cap). 4 names. **Abbreviated refresh:** Gemini 404 and
  FMP wall persist; 10-30 list re-checked on fresh Alpaca bars (through 11-05
  close) only. Fundamentals carried.
- Satellite: 0 added, 1 dropped (RIGL stopped out). 0 tradeable names.
  Biotech 2-strike cooldown to 2026-11-20. Capricor/Savara (PDUFA 11-22)
  binary watch only.
- **Core sector mix (4):** Health Care 2 (VEEV, RVTY = 50%), IT 1 (MSFT = 25%),
  Industrials 1 (ADP = 25%) - 3 sectors. HC >40% is a small-list rounding
  artifact (2 of 4); A held as sector-capped alternate.

### What Worked
- Idle cash cushioned a -3.0% S&P week (11-05 -4.4% selloff): -1.86% vs -3.01%.
- Stop discipline: EDGX and RIGL exits executed mechanically, no discretionary
  panic.

### What Didn't Work
- **Deployment malfunction flag (Patience Rule), 7th consecutive week:** Core
  0%, Core+Sat 0%; cash 77.0%, Income 23.0% vs 15% cap. Zero new entries - no
  "Approved Trades (verified)" list (Gemini outage 6+ weeks).
- RIGL held through earnings with +21% open gain; gap blew through the 15%
  trailing stop, turning a +$1,000 position into -$187. Held deliberately
  inside 7.5% cap, but there was no profit-protection step ahead of a known
  binary date.
- Momentum broke: 5 of 10 core names fell below 50-day MA this week (P -26%,
  MPC -15%, CRWD -13%, PSX -13%).
- EDGX -4.96% stop-out; SPHY -3.6% drag.

### Key Lessons
- Trailing stops do not protect through earnings gaps (rule already documented);
  a satellite with a large open gain heading into earnings arguably warrants a
  tightened stop or partial trim. Candidate rule - owner decision, NOT changed
  here (one occurrence).
- Core list is now thin (4 names) because the screen has no fundamental data
  source; deployment cannot resume without a Gemini fix or an owner-approved
  WebSearch fallback.

### Adjustments for Next Week
- Owner action (repeat, urgent): (1) Gemini billing/quota + set default model
  to gemini-3.8-flash (scripts/gemini_research.sh line 56, or env
  GEMINI_RESEARCH_MODEL); (2) authorize an Income rebalance (SPHY to cap)
  and/or a WebSearch-based approval fallback so Core can redeploy; (3) decide
  whether to re-add EDGX or leave Income roster at SGOV/SPHY.
- Note: RIGL stop order expiry 11-09 is moot (position closed).
- Biotech satellite entries blocked to 2026-11-20; industrials open.
- No rule or risk-cap changes.

### Overall Grade: C-
Beat a down S&P by 1.15pp on idle cash only; satellite stopped out on gap,
income stop hit, seventh straight week of no Core deployment.

---

## Week ending 2026-11-13

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $91,323.35 (per 11-06 review) |
| Ending portfolio | $91,247.39 (Alpaca equity, 11-13 post-close) |
| Week return | -$75.96 (-0.08%) |
| S&P 500 week | +2.97% (SPY close 11-06 $735.29 -> 11-12 $757.12; Gemini unavailable, computed from Alpaca; 11-13 bar not served) |
| Bot vs S&P | -3.05pp |
| Core trades | 0 (no closes, no entries) |
| Satellite trades | 0 (no closes, no entries) |
| Win rate | n/a (0 closed) |
| Best trade | n/a (no trades); best holding SGOV +0.04% (income) |
| Worst trade | n/a (no trades); worst holding SPHY -3.94% unrealized (income) |
| Profit factor | n/a |

Phase P&L: -8.75% vs $100k start. Realized this week: $0.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| (none) | - | - | - | - | No closes |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| SPHY | income | $23.36 | $22.44 | -$787.52 (-3.94%) | 5% trailing ($21.565) |
| SGOV | income | $100.52 | $100.56 | +$0.68 (+0.04%) | 5% trailing ($95.703, 16 sh covered) |

Exposure (equity $91,247.39): core $0 (0%), satellite $0 (0%), income
$20,917 (22.9%), cash $70,330 (77.1%).

### Watchlist Refresh
- Core: 15 added (ACN, MTD, BBY, TYL, ROP, BDX, ALLE, APA, CTAS, V, AMD,
  CPAY + CRL, LLY, TMO back from alternates), 1 dropped (MSFT, rank 103, out of
  shortlist). 18 names (was 4). **First full re-screen since 10-23:** 465
  symbols ranked on fresh Alpaca bars; universe = watchlist history + internal
  S&P roster (Wikipedia etc. blocked by network policy). Fundamentals via
  WebSearch (FMP 402s ~95%, Gemini down). Failed FCF gate: CDW, SWKS. Rating
  gate: FDS. Unverified: MA, ULTA, MCK. Held by corporate-action guard: MRNA,
  PTC, PAYC, IDXX, EPAM.
- Satellite: 1 added (FSTR, industrials: Q3 beat + raise, +14.2% on 3.4x
  volume 11-04), 0 dropped. Biotech blocked to 2026-11-20. CAPR/SVRA (PDUFA
  11-22) binary watch only. See WATCHLIST.md.
- **Core sector mix (18):** Health Care 7 (RVTY, VEEV, CRL, MTD, TMO, LLY,
  BDX = 38.9%), IT 4 (ACN, TYL, ROP, AMD = 22.2%), Industrials 3 (ALLE, ADP,
  CTAS = 16.7%), Financials 2 (V, CPAY = 11.1%), Cons. Disc. 1 (BBY = 5.6%),
  Energy 1 (APA = 5.6%) - 6 sectors. Semis/AI-hw 1/18. A + 13 HC names held as
  sector-capped alternates.

### What Worked
- Full momentum re-screen ran without Gemini/FMP: Alpaca bars for 465 names +
  WebSearch fundamentals. Watchlist back to 18 names / 6 sectors.
- Avoided the NVDA/AI-hardware selloff (NVDA -11% wk, CEO exit) by holding no
  semis.
- Stops intact; no drawdown events.

### What Didn't Work
- **Deployment malfunction flag (Patience Rule), 8th consecutive week:** Core
  0%, Core+Sat 0%; cash 77.1%, Income 22.9% vs 15% cap. Zero entries - daily
  sessions kept treating the Gemini outage as "no Approved Trades" even though
  WebSearch is the documented fallback.
- Lagged S&P by 3.05pp in an up week; idle cash is now the main drag.
- SPHY -3.9% unrealized; Income still over the 15% cap (no rebalance run).

### Key Lessons
- The research-tool outage became a de facto trading halt. A dependency on one
  research source must not block a rules-based strategy that has a documented
  fallback.
- Momentum leadership has rotated hard to Health Care / tools / services and
  away from semis/AI-hardware; the sector cap matters (HC filled 7 slots with
  14 more qualifying).

### Adjustments for Next Week
- **Rule change (TRADING-STRATEGY.md, "Research-outage rule"):** Gemini down is
  not grounds to withhold trades. Watchlist core names with Friday-verified
  fundamentals are eligible if they are above the 50-day MA that day, have no
  Benzinga/WebSearch thesis break, and pass the buy-side gate. Fixes the
  8-week Patience Rule malfunction. No risk cap, stop, or position-limit
  change.
- Owner action (repeat): (1) Gemini billing/quota + default model ->
  gemini-3.8-flash (scripts/gemini_research.sh line 56); (2) allow
  en.wikipedia.org in session network settings for the constituent list;
  (3) authorize Income trim to the 15% cap.
- CPAY: re-check fundamentals before entry (stale, 09-25). MRNA: verify 177%
  one-day move before it can rank.
- Biotech satellite entries blocked to 2026-11-20; CAPR/SVRA PDUFA 11-22 is
  watch-only.

### Overall Grade: D+
Flat in a +3% S&P week (-3.05pp); eighth straight week of 0% Core/Satellite
deployment. The screen is rebuilt and the blocking rule is fixed, but no
capital moved.

---

## Week ending 2026-11-20

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $91,247.39 (per 11-13 review) |
| Ending portfolio | $87,026.75 (Alpaca equity, 11-20 post-close) |
| Week return | -$4,220.64 (-4.63%) |
| S&P 500 week | -5.10% (SPY close 11-13 $754.37 -> 11-19 $715.87; Gemini unavailable, WebSearch found no 11-20 wrap, computed from Alpaca; 11-20 bar not served) |
| Bot vs S&P | +0.47pp (bot includes Fri, SPY through Thu) |
| Core trades | 6 entries (V, CRL, TYL, MTD, ALLE, ACN); 1 closed (W:0/L:1, ACN), 5 open |
| Satellite trades | 0 (no closes, no entries) |
| Win rate | 0% (0/1 closed core) |
| Best trade | n/a (no winners); best open MTD -3.80% (core) |
| Worst trade | ACN -9.83% (core, -$1,200.00) |
| Profit factor | 0.00 (no winning closes) |

Phase P&L: -12.97% vs $100k start. Realized this week: -$1,200.00 core.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| ACN | core | $244.18 | $220.18 | -$1,200.00 (-9.83%) | -7% hard cut at 11am 11-19; 10% trail ($218.01) sat below the cut, ~$347 overshoot vs -7% |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| V | core | $429.72 | $401.87 | -$696.25 (-6.48%) | 10% trailing ($387.60); -7% cut $399.64 (~0.6% away) |
| CRL | core | $334.16 | $314.32 | -$634.88 (-5.94%) | 10% trailing ($309.21); -7% cut $310.77 (~1.1% away) |
| TYL | core | $428.70 | $404.44 | -$606.50 (-5.66%) | 10% trailing ($388.58) |
| ALLE | core | $193.00 | $183.61 | -$525.84 (-4.87%) | 10% trailing ($173.43) |
| MTD | core | $1,732.79 | $1,666.88 | -$395.46 (-3.80%) | 10% trailing ($1,574.15) |
| SPHY | income | $23.36 | $22.25 | -$950.16 (-4.75%) | 5% trailing ($21.565, ~3.1% away) |
| SGOV | income | $100.52 | $100.635 | +$1.95 (+0.11%) | 5% trailing ($95.703, 16 sh covered) |

Exposure (equity $87,026.75): core $50,499 (58.0%), satellite $0 (0%),
income $20,756 (23.9%), cash $15,772 (18.1%).

### Watchlist Refresh
- Core: 11 added (VLTO, HAS, REGN, LH, SWK, MAS, DLTR, BRK.B, PG, DIS,
  AAPL), 6 dropped (RVTY, VEEV, ACN, APA, AMD below 50-day; CPAY rank 77). 23
  names (was 18). **Full re-screen on the live S&P 500 table (503 symbols)**
  parsed raw from the GitHub constituents CSV (Wikipedia blocked); 500 ranked
  on Alpaca bars through 11-19. Fundamentals: FMP 4/60, rest WebSearch or
  carried from 11-13. Failed FCF gate: CDW, MCK, CAH, BIIB, WAT, TSCO, A.
  Mixed: MSI. Held by corporate-action guard: MRNA, OKTA, PTC, IDXX, TECH.
  All 5 held core names stay on the list (no thesis-break clock).
- Satellite: 0 added, 0 dropped. FSTR (industrials) stays - 1 tradeable
  name. Rejected on momentum: VNDA, MLYS, COGT, OSS, PRAX. CAPR/SVRA (PDUFA
  11-22) binary watch only. Biotech 2-strike cooldown ended 11-20.
- **Core sector mix (23):** Health Care 7 (MTD, CRL, BDX, TMO, REGN, LH,
  LLY = 30.4%), Industrials 6 (ALLE, VLTO, SWK, MAS, ADP, CTAS = 26.1%), IT 3
  (ROP, TYL, AAPL = 13.0%), Cons. Disc. 2 (BBY, HAS = 8.7%), Cons. Staples 2
  (DLTR, PG = 8.7%), Financials 2 (BRK.B, V = 8.7%), Comm. Services 1 (DIS =
  4.3%) - 7 sectors. Semis/AI-hw 0/23. No sector over the 40% cap.

### What Worked
- Research-outage rule (added 11-13) ended the 8-week deployment stall: 6
  core entries Mon/Tue, Core 0% -> 58%.
- Hard-cut discipline: ACN cut mechanically at the 11am window once -7% was
  breached; no averaging down.
- Slight relative win (+0.47pp) in a -5.1% S&P week; no semis/AI-hardware
  exposure while NVDA kept falling (rank 479/500).
- Screen moved to a live constituent source (503 names, current through the
  11-04 OKTA add) instead of an internal roster.

### What Didn't Work
- Timing: deployed ~$64k into the first days of a -5% week; all 5 open core
  names are red (-3.8% to -6.5%), V and CRL within ~1% of the -7% cut.
- **Weekly-cap mismatch:** daily routines (routines/market-open.md,
  routines/midday.md) still enforce the old caps - core <= 6 positions / 6
  trades / 20% size, satellite <= 4 / 4 / 7.5% - while TRADING-STRATEGY.md
  says 8 / 8 / 25% and 5 / 5 / 10% (raised 09-29). Sessions logged "6/6,
  budget exhausted", so ACN's ~$15.8k proceeds sat idle 11-19 to 11-20
  (cash 18% vs 5% floor).
- -7% cut overshoot: a 10% trail from entry sits below the -7% cut, so the
  cut is enforced only at session windows. ACN overshot to -9.83% (~$347
  past the cut); V and CRL have the same gap now.
- 9:30 day-limit fills went unstopped ~85 min three times (MTD, ALLE, ACN)
  because the market-open run exits before fills; stops attached at 11am.
- Income still 23.9% vs 15% cap; SPHY -4.75%, stop ~3.1% away. No rebalance
  run.
- Deployment still below 60% (Core+Sat 58.0%) - Patience Rule flag, 9th
  week, though now close.

### Key Lessons
- The research-outage rule did its job: one fallback-sourced week moved more
  capital than the prior eight.
- Routine files drift from the rulebook. A raised cap only takes effect once
  the daily prompts that enforce it are updated too.
- With a 10% trail and a -7% cut, the -7% band is not protected by any live
  order between runs; the gap costs about 3% of position per breach.

### Adjustments for Next Week
- No TRADING-STRATEGY.md change (research-outage rule has 1 week of
  evidence; keep and re-assess).
- Owner action (new, high): sync routines/market-open.md, routines/midday.md
  (and the cloud routine prompts) plus .claude/commands/trade.md to the
  current caps: core 8 positions / 8 trades / 25%, satellite 5 / 5 / 10%
  (7.5% binary), satellite sleeve 25%.
- Owner decision (candidate rule, NOT changed): close the -7% cut gap -
  e.g. replace the 10% entry trail with a fixed -7% stop until the position
  is at +3%, then switch to the 10% trail. This changes stop mechanics, so
  owner sign-off needed.
- Process: market-open should re-poll unfilled 9:30 limits before exiting
  (or use a bracket/OTO order) so fills are never unstopped.
- Mon 11-23: pre-market gap check on V and CRL first (both ~1% from cut).
  Weekly budget resets; core 5/8 positions, cash ~$11.4k above the 5% floor
  available for 1 new core entry (fresh Benzinga/WebSearch check per
  research-outage rule).
- Owner action (repeat): Gemini model/quota (gemini-3.8-flash, script line
  56); authorize Income trim to the 15% cap.

### Overall Grade: C-
Deployment finally resumed and beat a -5.1% S&P by 0.47pp, but timing was
poor, one hard cut overshot to -9.8%, and stale routine caps left 18% cash
idle.

## Week ending 2026-11-27

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $87,026.75 (per 11-20 review) |
| Ending portfolio | $89,048.00 (Alpaca equity, 11-27 post-close) |
| Week return | +$2,021.25 (+2.32%) |
| S&P 500 week | +3.90% (SPY close 11-20 $689.81 -> 11-25 $716.70; Gemini unavailable, WebSearch found no 11-27 wrap, computed from Alpaca; 11-27 half-day bar not served) |
| Bot vs S&P | -1.58pp (bot includes Fri, SPY through Wed) |
| Core trades | 1 entry (HAS); 0 closed (W:0/L:0), 6 open |
| Satellite trades | 0 (no closes, no entries) |
| Win rate | n/a (no closed trades) |
| Best trade | n/a (no closes); best open CRL +0.97% (core) |
| Worst trade | n/a (no closes); worst open HAS -3.54% (core) |
| Profit factor | n/a (no closes) |

Phase P&L: -10.95% vs $100k start. Realized this week: $0.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| — | — | — | — | — | No closes this week |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| CRL | core | $334.16 | $337.39 | +$103.36 (+0.97%) | 10% trailing ($311.21) |
| V | core | $429.72 | $431.46 | +$43.50 (+0.40%) | 10% trailing ($388.81) |
| ALLE | core | $193.00 | $191.77 | -$68.88 (-0.64%) | 10% trailing ($174.34) |
| TYL | core | $428.70 | $422.47 | -$155.75 (-1.45%) | 10% trailing ($388.58) |
| MTD | core | $1,732.79 | $1,680.49 | -$313.80 (-3.02%) | 10% trailing ($1,584.00); -7% cut $1,611.49 (~4.1% away) |
| HAS | core | $113.10 | $109.09 | -$380.69 (-3.54%) | 10% trailing ($103.49); -7% cut $105.18 (~3.6% away) |
| SPHY | income | $23.36 | $22.17 | -$1,017.01 (-5.09%) | 5% trailing ($21.565, ~2.7% away; Alpaca post-close mark, official close $22.327) |
| SGOV | income | $100.52 | $100.72 | +$3.40 (+0.20%) | 5% trailing ($95.703, 16 sh covered; order exp 12-24) |

Exposure (equity $89,048.00): core $63,330 (71.1%), satellite $0 (0%),
income $20,690 (23.2%), cash $5,027 (5.65%).

### Watchlist Refresh
- Core: 4 added (GILD, GEHC, RSG, ACN re-added), 2 dropped (AAPL rank 77 out
  of shortlist; TMO rank 52, only +0.5% above 50-day - trimmed). 25 names
  (was 23). Full re-screen on the live S&P 500 CSV (503 symbols, commit
  11-27); 500 ranked on Alpaca bars through 11-25. Fundamentals: FMP 2/15
  ratings (cashflow 402 on all), rest WebSearch or carried. Failed FCF
  (carried): MCK, CAH, CDW, BIIB, TSCO, A. Not added: MA (OCF -6.2%), AJG
  (FCF unverified). Held by corporate-action guard: MRNA, PTC, OKTA, IDXX,
  CDW. All 6 held core names stay on the list (no thesis-break clock).
- Satellite: 0 added, 1 dropped (FSTR - no follow-through, -7.7% from 11-18,
  aging catalyst). **0 tradeable names.** Rejected on momentum: ANAB (PDUFA
  12-12), CORT (12-17), MLYS (12-22), VNDA, ALTG (no catalyst). COGT (FDA
  approval 11-24, PDUFA 12-30) and PRAX binary watch only (pre-revenue).
- **Core sector mix (25):** Health Care 8 (REGN, BDX, MTD, CRL, GILD, GEHC,
  LLY, LH = 32.0%), Industrials 7 (VLTO, ALLE, ADP, MAS, RSG, CTAS, SWK =
  28.0%), IT 3 (ACN, ROP, TYL = 12.0%), Cons. Disc. 2 (BBY, HAS = 8.0%), Cons.
  Staples 2 (DLTR, PG = 8.0%), Financials 2 (V, BRK.B = 8.0%), Comm. Services
  1 (DIS = 4.0%) - 7 sectors. Semis/AI-hw 0/25. No sector over the 40% cap.

### What Worked
- Patience Rule flag cleared: Core+Satellite 71.1% (> 60%) for the first time
  since the flag began - research-outage rule now 2 weeks of evidence.
- Holding through the -8.6% flush: all 5 prior core names recovered off the
  11-20 low (V -6.5% -> +0.4%, CRL -5.9% -> +1.0%); no cuts triggered, no
  panic sells, stops never moved down.
- HAS entry used the feed-artifact limit rule correctly (limit below midpoint,
  stop attached on fill - no unstopped window).
- Holiday week handled cleanly: 4-day gap held with live GTC stops.

### What Didn't Work
- Lagged the rebound by ~1.6pp: SPY +3.9% (high-beta/semis bounce) vs bot
  +2.3%; defensive HC/Industrials tilt plus 23% Income drag (SPHY -5.1%).
- **Still blocked by stale routine caps:** sessions logged "prompt gate <=6
  positions / 6 trades" all week, so core stayed at 6/8 with 2 open slots.
- **Income 23.2% vs 15% cap, 3rd week running**, and SGOV is only $1.7k -
  no funding source for new core buys (SPHY/EDGX not allowed). Cash sat at
  the 5% floor; deployment frozen at 71% from Mon on.
- SPHY now -5.1%, 5% trail ~2.7% away - income sleeve is the account's
  biggest loser (-$1,017).
- Satellite pipeline empty: 0 tradeable names, Gemini outage wk 6, email
  SMTP blocked (curl exit 7) - notifications via push only.

### Key Lessons
- Recovery came from holding, not trading: the -7% cut zone was approached
  but not breached, and the 10% trails kept every name.
- The 85% core target is unreachable while Income sits above its cap and the
  routine prompt enforces 6 positions - both are config gaps, not market
  conditions.
- Small-cap biotech catalysts this month are all pre-revenue or broken
  charts; an empty satellite list is the correct outcome, not a bug.

### Adjustments for Next Week
- No TRADING-STRATEGY.md change (research-outage rule: 2 weeks working as
  designed - keep; no rule failed badly).
- Owner action (repeat, high): sync routines/market-open.md, routines/midday.md
  (+ cloud prompts, .claude/commands/trade.md) to core 8 / 8 / 25%,
  satellite 5 / 5 / 10% (7.5% binary).
- Owner action (repeat, high): authorize the Income trim to the 15% cap
  (sell ~$7.3k SPHY -> SGOV/cash). Frees funding for 1 core entry into the 2
  open slots (candidates: REGN, VLTO, BDX, GILD on fresh bars).
- Owner action (repeat): Gemini model/quota (gemini-3.8-flash, 429); Gmail
  SMTP port 465 blocked from the cloud env.
- Owner decision (repeat, NOT changed): close the -7% cut gap (fixed -7% stop
  until +3%, then 10% trail).
- Mon 11-30: HAS (~3.6% from cut) and MTD (~4.1%) first in the 9:30 cut
  check; SPHY stop ~2.7% away; SGOV stop order expires 12-24.

### Overall Grade: C+
Positive week, no realized losses, deployment flag cleared - but trailed a
+3.9% S&P by 1.6pp and two config gaps (routine caps, Income over cap) kept
2 core slots and 23% of equity idle.

## Week ending 2026-12-04

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $89,048.00 (per 11-27 review) |
| Ending portfolio | $90,570.99 (Alpaca equity, 12-04 post-close) |
| Week return | +$1,522.99 (+1.71%) |
| S&P 500 week | +1.49% (SPY close 11-27 $728.32 -> 12-03 $739.18, Alpaca; Fri 12-04 bar 403 on recent window, Gemini 404, WebSearch found no 12-04 wrap - Fri = DATA GAP) |
| Bot vs S&P | +0.22pp (bot includes Fri post-jobs-report up day, SPY through Thu) |
| Core trades | 0 entries; 0 closed (W:0/L:0), 6 open |
| Satellite trades | 0 (no closes, no entries) |
| Win rate | n/a (no closed trades) |
| Best trade | n/a (no closes); best open CRL +8.78% (core) |
| Worst trade | n/a (no closes); worst open MTD -1.25% (core); SPHY -4.80% (income) |
| Profit factor | n/a (no closes) |

Phase P&L: -9.43% vs $100k start. Realized this week: $0.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| — | — | — | — | — | No closes this week |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| CRL | core | $334.16 | $363.49 | +$938.56 (+8.78%) | 10% trailing ($331.94) |
| V | core | $429.72 | $430.97 | +$31.25 (+0.29%) | 10% trailing ($392.74) |
| ALLE | core | $193.00 | $192.37 | -$35.28 (-0.33%) | 10% trailing ($175.89) |
| HAS | core | $113.10 | $112.62 | -$45.34 (-0.42%) | 10% trailing ($103.49) |
| TYL | core | $428.70 | $426.19 | -$62.75 (-0.59%) | 10% trailing ($393.62) |
| MTD | core | $1,732.79 | $1,711.17 | -$129.72 (-1.25%) | 10% trailing ($1,584.00); -7% cut $1,611.49 (~5.8% away) |
| SPHY | income | $23.36 | $22.24 | -$958.72 (-4.80%) | 5% trailing ($21.565, ~3.0% away) |
| SGOV | income | $100.52 | $100.46 | -$0.97 (-0.06%) | 5% trailing ($95.703, 16 sh covered; order exp 12-24) |

Exposure (equity $90,570.99): core $64,799 (71.5%), satellite $0 (0%),
income $20,744 (22.9%), cash $5,027 (5.55%).

### Watchlist Refresh
- Core: 1 added (PANW - rank 2, FQ1'27 adj FCF $1.9B vs $1.7B, BTIG Buy
  PT $517), 3 dropped (RSG rank 83, CTAS 82, BRK.B 69 - out of the top-60
  shortlist). 23 names (was 25). Full re-screen on the live S&P 500 CSV
  (503 symbols); 500 ranked on Alpaca bars through 12-03. Fundamentals: FMP
  0/8 (all 402) -> WebSearch or carried. Not added: MSI (FCF declining),
  EL (FCF negative), CBOE (FCF unverified), MA (OCF -6.2% carried). Failed
  FCF (carried): BIIB, A, MCK, CDW, CAH, TSCO. Held by corporate-action
  guard: MRNA, OKTA, CRWD (new, 20.5% 08-27), PTC, IDXX. All 6 held core
  names stay on the list.
- Satellite: 0 added, 0 dropped. **0 tradeable names (2nd week).** Rejected
  on momentum: ANAB, VNDA, MLYS, DYN, FSTR, VVX, OSS. COGT (PDUFA 12-30)
  and PRAX (12-27) binary watch only (pre-/launch-revenue, >$3B). See
  WATCHLIST.md.
- **Core sector mix (23):** Health Care 8 (CRL, MTD, REGN, BDX, LH, GEHC,
  GILD, LLY = 34.8%), Industrials 5 (ALLE, VLTO, SWK, MAS, ADP = 21.7%), IT
  4 (PANW, ACN, ROP, TYL = 17.4%), Cons. Disc. 2 (BBY, HAS = 8.7%), Cons.
  Staples 2 (DLTR, PG = 8.7%), Financials 1 (V = 4.3%), Comm. Services 1
  (DIS = 4.3%) - 7 sectors. Semis/AI-hw 0/23. No sector over the 40% cap.

### What Worked
- Beat the S&P for the first time in 4 weeks (+1.71% vs +1.49% thru Thu):
  low-beta HC/Industrials book kept pace in a grinding up tape.
- Holding again paid: HAS (-3.5% -> -0.4%), TYL (-3.7% -> -0.6%) and MTD
  (-3.0% -> -1.3%) all recovered from near the -7% cut zone with no action;
  CRL ran to +8.8%. Every trailing stop ratcheted up, none moved down.
- Jobs-report gap risk (Fri) handled by stops already in place - no
  pre-event selling needed.
- Patience Rule: Core+Satellite 71.5% (> 60%) - flag stays clear, wk 2.

### What Didn't Work
- **Zero trades for the week** - not by choice: core stuck at 6/8 because
  the routine prompt still gates <=6 positions, and cash sat at the 5% floor
  with no permitted funding source (SGOV only $1.7k; SPHY/EDGX barred).
- **Income 22.9% vs 15% cap, 4th week running.** SPHY -4.8% remains the
  account's biggest loser (-$959); its 5% trail is ~3.0% away.
- Satellite pipeline empty 2 weeks running; December biotech catalysts are
  pre-revenue or broken charts.
- Infra: Gemini outage wk 7 (default model now retired - 404 says use
  `gemini-3.5-flash-lite`); Gmail SMTP blocked from the cloud env all week
  (curl 7, 5 days); FMP 402 on every new name; Alpaca 403 on same-day bars.

### Key Lessons
- Two straight weeks of recoveries from -3%/-4% without intervention:
  the 10% trail + -7% cut combo is giving names room, as designed.
- The binding constraint on returns is config, not market or signal: 2 core
  slots + ~$7k of over-cap Income are idle while the watchlist has 17
  un-held names.

### Adjustments for Next Week
- No TRADING-STRATEGY.md change (no rule proved/failed newly; core risk
  caps untouched).
- Owner action (repeat, high): authorize the Income trim to the 15% cap
  (sell ~$7.2k SPHY -> SGOV/cash) to fund core slots 7-8 (candidates on
  fresh bars: REGN, VLTO, ACN, BDX; PANW on a pullback).
- Owner action (repeat, high): sync routine prompts to core 8 / 8 / 25%,
  satellite 5 / 5 / 10% (7.5% binary).
- Owner action (repeat): update `scripts/gemini_research.sh` model to a
  live one (`gemini-3.5-flash-lite` per the 404 message); fix Gmail SMTP
  egress (port 465 blocked) or switch notification channel.
- Watch: SPHY trail ~3.0% away; SGOV stop order expires 12-24; GILD
  anito-cel PDUFA 12-23 (watchlist name, not held).

### Overall Grade: B-
Positive week, beat the S&P by ~0.2pp, every near-cut name recovered, no
rule breaches - but zero trades with 2 core slots and 23% of equity in an
over-cap Income sleeve idle for a 4th week.

## Week ending 2026-12-11

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $90,570.99 (per 12-04 review) |
| Ending portfolio | $89,007.94 (Alpaca equity, 12-11 post-close) |
| Week return | -$1,563.05 (-1.73%) |
| S&P 500 week | ~-2.48% (SPY close 12-04 $728.08 -> 12-11 ~$710.0 closing-quote mid, Alpaca; 12-11 daily bar 403, Gemini 404/429, WebSearch no 12-11 wrap - Fri close = ESTIMATE) |
| Bot vs S&P | ~+0.75pp |
| Core trades | 2 (W:0 / L:1 / open:1) - CRL stop-out, PG entry |
| Satellite trades | 0 (W:0 / L:0 / open:0) |
| Win rate | 0% (0/1 closed) |
| Best trade | n/a (no winning close); best open HAS +5.09% (core) |
| Worst trade | CRL -0.94% (core) |
| Profit factor | 0.00 (no gains; -$100.90 gross loss) |

Phase P&L: -10.99% vs $100k start. Realized this week: -$100.90.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| CRL | core | $334.16 | $331.01 | -$100.90 (-0.94%) | 10% trail hit 12-10 in CPI-day selloff (HWM $368.82); stop worked, ~$0.93 slippage |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| HAS | core | $113.10 | $118.85 | +$546.85 (+5.09%) | 10% trailing ($108.75) |
| V | core | $429.72 | $429.40 | -$8.00 (-0.07%) | 10% trailing ($397.34) |
| PG | core | $174.67 | $173.06 | -$96.78 (-0.92%) | 10% trailing ($157.73) |
| TYL | core | $428.70 | $413.63 | -$376.75 (-3.52%) | 10% trailing ($393.62); -7% cut $398.69 (~3.6% away) |
| ALLE | core | $193.00 | $186.15 | -$383.60 (-3.55%) | 10% trailing ($175.89); -7% cut $179.49 (~3.6% away) |
| MTD | core | $1,732.79 | $1,669.49 | -$379.80 (-3.65%) | 10% trailing ($1,584.00); -7% cut $1,611.49 (~3.5% away) |
| SPHY | income | $23.36 | $22.16 | -$1,027.20 (-5.14%) | 5% trailing ($21.565, ~2.7% away) |
| SGOV | income | $100.52 | $100.54 | +$0.38 (+0.02%) | 5% trailing ($95.703, 16 sh covered; order exp 12-24) |

Exposure (equity $89,007.94): core $63,192 (71.0%), satellite $0 (0%),
income $20,677 (23.2%), cash $5,139 (5.77%).

### Watchlist Refresh
- Core: 1 added (ICE - rank 41, 9M adj FCF $3.7B vs $3.2B +16%, rev +15%),
  4 dropped (CRL below 50-day + stopped out; SWK below 50-day, rank 68; MAS
  rank 65; BBY rank 74). 20 names (was 23). Full re-screen on the live S&P
  500 CSV (503 symbols); 500 ranked on Alpaca bars through 12-10.
  Fundamentals: FMP 1/8 (ABBV rating only) -> WebSearch or carried. Not
  added: SN (rank 2, FCF negative YTD), AMGN (FCF -12%, Hold), NDAQ (FCF
  data conflicting - unavailable), MSI, CBOE, MA (carried). Guard: MRNA,
  PTC, OKTA, PLTR (new, 29%), IDXX, CRWD. All 6 held core names stay on.
- Satellite: 0 added, 0 dropped. **0 tradeable names (3rd week).** Rejected
  on momentum: MLYS, ANAB, OSS, ELMT, PHAR, VVX. COGT held by
  pending-catalyst guard (-32% 12-08). DYN and PRAX binary watch only
  (pre-revenue). See WATCHLIST.md.
- **Core sector mix (20):** Health Care 7 (REGN, MTD, LH, GILD, BDX, GEHC,
  LLY = 35.0%), IT 4 (PANW, ACN, TYL, ROP = 20.0%), Industrials 3 (VLTO,
  ADP, ALLE = 15.0%), Financials 2 (V, ICE = 10.0%), Cons. Staples 2 (DLTR,
  PG = 10.0%), Cons. Disc. 1 (HAS = 5.0%), Comm. Services 1 (DIS = 5.0%) - 7
  sectors. Semis/AI-hw 0/20. No sector over the 40% cap.

### What Worked
- Beat the S&P ~0.75pp in a down week (FOMC + CPI selloff, SPY -2.9% on
  12-10): defensive HC/Staples/Industrials book lost less than the index.
- CRL trailing stop did its job: exited -0.94% from a +10% HWM on a broad
  selloff; no gap-through, ~$0.93 slippage.
- Research-outage rule worked: PG (core) entered 12-11 on Benzinga + fresh
  bars with Gemini still down - first new entry in 3 weeks.
- All stops live GTC; HAS and V ratcheted up; none moved down.

### What Didn't Work
- PG fill-to-stop gap ~80 min (filled 9:50, trail placed at the 11am run).
- Three core names (TYL, ALLE, MTD) sit -3.5% to -3.7%, each ~3.5% from the
  -7% cut - correlated drawdown, not name-specific news.
- **Income 23.2% vs 15% cap, 5th week running**; SPHY -5.1% is still the
  account's biggest loser (-$1,027), trail ~2.7% away.
- Core+Satellite deployment dipped to 59.2% on 12-10 after the CRL exit
  (below the 60% Patience flag) before PG restored 71%.
- Satellite pipeline empty 3 weeks running; December biotech catalysts are
  broken charts or pre-revenue.
- Infra: Gemini outage wk 8 (2.5-flash retired; 3.5-flash-lite 429 quota);
  Gmail SMTP blocked from the cloud env (curl 7, 10 days); FMP 402 on 7/8
  new names; Alpaca 403 on same-day bars.

### Key Lessons
- The 10% trail on a +10% winner gives back the whole gain (CRL HWM $368.82
  -> exit $331); the +15% tighten never triggered. Single instance - watch,
  no rule change yet.
- Fill-then-stop should happen in the same session, not the next window.

### Adjustments for Next Week
- No TRADING-STRATEGY.md change (no rule proved for 2+ weeks or failed
  badly; core risk caps untouched).
- Daily runs: place the trailing stop in the same session as any fill
  (poll the order until filled or expired before ending the run).
- Owner action (repeat, high): authorize the Income trim to the 15% cap
  (~$7.3k SPHY -> SGOV/cash) to fund core slots 7-8 (candidates on fresh
  bars: VLTO, LH, ROP, ICE; REGN/PANW on a pullback).
- Owner action (repeat, high): sync routine prompts to core 8 / 8 / 25%,
  satellite 5 / 5 / 10% (7.5% binary).
- Owner action (repeat): switch `scripts/gemini_research.sh` default model
  (2.5-flash retired; 3.5-flash-lite returned 429 today - check quota/plan);
  fix Gmail SMTP egress or switch notification channel.
- Watch: TYL/ALLE/MTD ~3.5% from -7% cuts; SPHY trail ~2.7% away; SGOV stop
  order expires 12-24; GILD anito-cel PDUFA 12-23 (watchlist, not held).

### Overall Grade: C+
Beat the S&P in a risk-off week and the stops/outage rule worked as
designed, but -1.7% absolute, a winner round-tripped to a small loss, three
names near their cuts, Income over cap wk 5, and satellite empty wk 3.

## Week ending 2026-12-18

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $89,007.94 (per 12-11 review) |
| Ending portfolio | $87,194.64 (Alpaca equity, 12-18 post-close) |
| Week return | -$1,813.30 (-2.04%) |
| S&P 500 week | ~+3.1% (IVV 12-11 close $708.49 -> 12-18 closing-quote mid ~$730.14, Alpaca; SPY 12-18 bar 403 / quote one-sided, Gemini 404/429, WebSearch no 12-18 wrap - ESTIMATE) |
| Bot vs S&P | ~-5.1pp |
| Core trades | 7 (W:0 / L:4 / open:3) - ALLE/MTD/TYL -7% cuts, HAS stop-out; LH, VLTO, ICE entries |
| Satellite trades | 0 (W:0 / L:0 / open:0) |
| Win rate | 0% (0/4 closed) |
| Best trade | n/a (no winning close); best open LH +1.87% (core) |
| Worst trade | MTD -7.97% (core) |
| Profit factor | 0.00 (no gains; -$2,887.07 gross loss) |

Phase P&L: -12.81% vs $100k start. Realized this week: -$2,887.07.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| ALLE | core | $193.00 | $179.18 | -$773.92 (-7.16%) | -7% hard cut, 3pm sweep 12-15; Goldman PT raise same day (price rule only) |
| MTD | core | $1,732.79 | $1,594.66 | -$828.76 (-7.97%) | -7% cut at 12-16 open after closing through cut 12-15; ~1% gap-through slippage |
| TYL | core | $428.70 | $394.66 | -$851.00 (-7.94%) | -7% cut at 12-16 open after closing through cut 12-15 |
| HAS | core | $113.10 | $108.54 | -$433.39 (-4.03%) | 10% trail hit at 12-18 open on Seaport Buy->Neutral downgrade (HWM ~$120.8) |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| LH | core | $373.40 | $380.37 | +$181.22 (+1.87%) | 10% trailing ($347.91) |
| VLTO | core | $113.93 | $115.45 | +$114.00 (+1.33%) | 10% trailing ($105.43) |
| ICE | core | $174.75 | $176.31 | +$78.00 (+0.89%) | 10% trailing ($160.27) |
| PG | core | $174.67 | $174.28 | -$23.58 (-0.22%) | 10% trailing ($157.73) |
| V | core | $429.72 | $428.21 | -$37.75 (-0.35%) | 10% trailing ($397.34) |
| SPHY | income | $23.36 | $22.24 | -$958.72 (-4.80%) | 5% trailing ($21.565, ~3.0% away) |
| SGOV | income | $100.52 | $100.29 | -$3.91 (-0.23%) | 5% trailing ($95.703, 16 sh covered; order exp 12-24) |

Exposure (equity $87,194.64): core $48,526 (55.7%), satellite $0 (0%),
income $20,741 (23.8%), cash $17,927 (20.6%).

### Watchlist Refresh
- Core: 3 added (CPAY new - rank 30, Q3 FCF ~$500M, rev +18%; CRL and CTAS
  re-added on carried fundamentals), 8 dropped (HAS stopped out + below
  50-day; ACN, MTD, ALLE, ROP, GEHC, LLY below 50-day; GILD rank >90). 15
  names (was 20). Full re-screen on the live S&P 500 CSV (503 symbols); 500
  ranked on Alpaca bars through 12-17. Fundamentals: FMP 0/9 (all 402) ->
  WebSearch or carried. Not added: WAT (FCF deteriorating), EW and CBOE (FCF
  data unavailable), SN, AMGN, MSI, NDAQ, MA (carried). Guard: MRNA, PTC,
  OKTA, PLTR, CHTR, IBM, IDXX, HUM, CDW. All 5 held core names stay on.
- Satellite: 0 added, 0 dropped. **0 tradeable names (4th week).**
  Rejected: VNDA (catalyst already resolved), SIGA, COGT, APUS (momentum).
  DYN and CBIO binary watch only (pre-revenue). See WATCHLIST.md.
- **Core sector mix (15):** Health Care 4 (REGN, CRL, LH, BDX = 26.7%),
  Financials 3 (CPAY, V, ICE = 20.0%), Industrials 3 (VLTO, ADP, CTAS =
  20.0%), IT 2 (PANW, TYL = 13.3%), Cons. Staples 2 (DLTR, PG = 13.3%),
  Comm. Services 1 (DIS = 6.7%) - 6 sectors. Semis/AI-hw 0/15. No sector
  over the 40% cap.

### What Worked
- Rules executed mechanically: all 3 -7% cuts and the HAS trail fired as
  written; no averaging down, no stop moved down.
- Fill-then-stop fixed: LH, VLTO, ICE each had a 10% trail live within ~1-2
  min of fill (last week's 80-min gap lesson applied).
- Research-outage rule kept entries flowing: 3 core buys on Benzinga +
  fresh bars with Gemini down all week; all 3 are green.

### What Didn't Work
- **Lagged a +3% S&P week by ~5pp.** The 12-15 low cut ALLE/MTD/TYL at the
  bottom (SPY $688.57); the index then rallied +6% into Friday, and MTD
  ($1,660) and TYL ($400) closed 12-17 above their exit prices - classic
  whipsaw on a correlated drawdown.
- MTD/TYL closed through their cuts on 12-15 and were sold next open at
  ~1% worse (3pm sweep only acts on intraday prints).
- HAS round-trip: +6.8% HWM -> -4.0% exit on a single downgrade gap.
- **Patience-rule flag:** Core+Satellite 55.7% at week end (below 60%
  since 12-15). Cash 20.6% ($17.9k) idle - $13.5k above the floor is
  deployable with 3 core slots open.
- **Income 23.8% vs 15% cap, 6th week**; SPHY -4.8% still the largest
  unrealized loss (-$959).
- Satellite empty 4 weeks running. Infra: Gemini outage wk 9 (404/429);
  Gmail SMTP blocked (curl 7, 15 days); FMP 402 on every new name; Alpaca
  403 on same-day bars.

### Key Lessons
- The -7% cut on low-beta names during a broad tape drawdown sold 3 names
  at the low. Single instance (first week of 3 correlated cuts) - watch;
  no rule change on one week's data, and stop widths are deliberate.
- Deployment is now gated by entry approvals, not config: 3 open slots and
  $13.5k of free cash going into next week.

### Adjustments for Next Week
- No TRADING-STRATEGY.md change (no rule proved for 2+ weeks or failed
  over 2+ weeks; core risk caps untouched).
- Daily runs: redeploy idle cash into open core slots (5/8 held) - fresh-bar
  candidates CRL, CPAY, BDX, DIS, CTAS (post-earnings); REGN/PANW on a
  pullback. If Core+Sat is still <60% at the 12-24 review, formal
  Patience-rule malfunction.
- Renew the SGOV stop order before it expires 12-24.
- Owner action (repeat, high): authorize the Income trim to the 15% cap
  (~$7.7k SPHY -> SGOV/cash).
- Owner action (repeat): fix `scripts/gemini_research.sh` model/quota
  (2.5-flash retired; 3.5-flash-lite 429); fix Gmail SMTP egress or switch
  notification channel.
- Watch: SPHY trail ~3.0% away; DYN PDUFA 01-21 (binary watch, not
  tradeable).

### Overall Grade: D
-2.0% in a +3% S&P week (~-5pp), 0/4 closed trades, 3 hard cuts at the
low, Core+Sat back under 60%, satellite empty wk 4 - rules followed, but
the outcome was poor.

## Week ending 2026-12-25

_(Holiday week: early close Thu 12-24, closed Fri 12-25. Marks = 12-24 close.)_

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $87,194.64 (per 12-18 review) |
| Ending portfolio | $88,352.18 (Alpaca equity, 12-24 close) |
| Week return | +$1,157.54 (+1.33%) |
| S&P 500 week | +1.77% (SPY close 12-18 $727.39 -> 12-24 $740.23, Alpaca bars; Gemini 404/429) |
| Bot vs S&P | -0.44pp |
| Core trades | 1 (W:0 / L:0 / open:1) - CTAS entry |
| Satellite trades | 0 (W:0 / L:0 / open:0) |
| Win rate | n/a (no closed trades) |
| Best trade | n/a (no closes); best open V +4.12% (core) |
| Worst trade | n/a (no closes); worst open SPHY -4.92% (income) |
| Profit factor | n/a (no closed trades) |

Phase P&L: -11.65% vs $100k start. Realized this week: $0.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| — | — | — | — | — | No closed trades this week |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| V | core | $429.72 | $447.41 | +$442.25 (+4.12%) | 10% trailing ($402.75) |
| ICE | core | $174.75 | $181.88 | +$356.50 (+4.08%) | 10% trailing ($163.66) |
| VLTO | core | $113.93 | $117.65 | +$279.00 (+3.27%) | 10% trailing ($105.99) |
| LH | core | $373.40 | $381.27 | +$204.62 (+2.11%) | 10% trailing ($347.91) |
| CTAS | core | $225.62 | $228.32 | +$102.60 (+1.20%) | 10% trailing ($205.63) |
| PG | core | $174.67 | $176.49 | +$109.02 (+1.04%) | 10% trailing ($158.75) |
| SPHY | income | $23.36 | $22.21 | -$984.40 (-4.92%) | 5% trailing ($21.565, ~2.9% away; order exp 01-12) |
| SGOV | income | $100.52 | $100.37 | -$2.55 (-0.15%) | fixed GTC ($95.71, 16 of 16.99 sh; exp 03-23) |

Exposure (equity $88,352.18): core $58,282 (66.0%), satellite $0 (0%),
income $20,717 (23.4%), cash $9,354 (10.6%).

### Watchlist Refresh
- Core: 5 added (GEN - YTD FCF +47%; BR - FQ1 FCF $76M vs $13M; FOXA - FQ1
  FCF $503M vs -$234M; WTW - 9M FCF $1.1B vs $838M; CSCO - FQ1 OCF +36%), 0
  dropped. 20 names (was 15). 500 of 503 symbols ranked on Alpaca bars
  through 12-24. Fundamentals: FMP cashflow 0/17 -> WebSearch or carried.
  Rating flags cleared for CRL, CPAY, DLTR. Not added: CBOE and CME (FCF
  data unavailable), VRSN and HCA (OCF down), FTNT (split ratings), GEHC
  (Citi Sell). All 6 held core names stay on.
- Satellite: 4 added (ETON, HRMY, IRWD biotech; CDRE industrials), 0
  dropped. **First tradeable names in 5 weeks**, found by scanning ~170
  small caps on price first, then checking catalysts. Rejected: FEIM (FMP:
  Technology), XNCR (no near-term catalyst), VSTS, ADMA, AMPH, ANIP, NVRI,
  MNKD. DYN binary watch only. See WATCHLIST.md.
- **Core sector mix (20):** Health Care 4 (REGN, CRL, LH, BDX = 20%), IT 4
  (PANW, GEN, TYL, CSCO = 20%), Industrials 4 (BR, ADP, VLTO, CTAS = 20%),
  Financials 4 (ICE, CPAY, V, WTW = 20%), Cons. Staples 2 (DLTR, PG = 10%),
  Comm. Services 2 (DIS, FOXA = 10%) - 6 sectors. Semis 0/20. No sector over
  the 40% cap.

### What Worked
- All 6 core positions green vs entry; no hard cuts or stop-outs.
- CTAS (core) filled at $225.62 with its 10% trail live ~1 min later - second
  week of same-session stops.
- Core+Satellite deployment 66.0%, back above the 60% Patience flag.
- SGOV stop renewed a day before expiry as a fixed $95.71 stop, so it did not
  move down.

### What Didn't Work
- Lagged the S&P by 0.44pp: 34% of equity sat in Income and cash.
- **Stale prompt caps blocked DIS (core) 3 sessions running** (prompt 6
  positions vs rulebook 8). DIS rose from the $130.73 planned reference to
  $136.27 (+4.2%), about $205 missed on 37 sh.
- **Income 23.4% vs 15% cap, 7th week**; SPHY -$984 is the only material
  loser and its trail is ~2.9% away.
- Satellite empty all week (5th week); prior screens searched catalyst
  calendars first and missed names with revenue and momentum.
- Infra: Gemini outage continues (404/429); Gmail SMTP blocked 20 days; FMP
  402 on most names.

### Key Lessons
- For satellite, screen price first, then look for the catalyst. One week of
  evidence - use again next Friday before writing it into the rulebook.
- Early-close days have no 3pm trade window; 11am is the last risk window.

### Adjustments for Next Week
- No TRADING-STRATEGY.md change (no rule proved or failed over 2+ weeks;
  core risk caps untouched).
- Only ~$4.9k is free above the 5% floor and SGOV holds $1.7k, so expect at
  most one partial entry. Core candidates on fresh bars: CRL, WTW, BR, CPAY.
  Satellite: ETON or HRMY, catalyst re-confirmed on the day.
- Renew the SPHY stop before 01-12 as a fixed GTC stop >= $21.57 (a fresh 5%
  trail would sit lower).
- Owner action (repeat, high): sync routine prompts to the rulebook caps
  (core 8 positions / 8 trades / 25%; satellite 5 / 5 / 10%, 7.5% binary).
  At 6 held, every new core entry is blocked until this is done.
- Owner action (repeat, high): authorize the Income trim to the 15% cap
  (~$7.5k SPHY -> SGOV/cash) to fund core slots 7-8.
- Owner action (repeat): fix `scripts/gemini_research.sh` model/quota; fix
  Gmail SMTP egress or switch notification channel.
- Watch: markets closed Fri 01-01; DYN PDUFA 01-21 (not tradeable); ADP
  report 01-27.

### Overall Grade: B-
+1.3% with every core name green and stops handled cleanly, but it lagged
the S&P, a valid entry was blocked three times by stale prompt caps, and
Income stayed over its cap for a 7th week.

## Week ending 2027-01-01

_(Holiday week: 4 sessions, closed Fri 01-01. Marks = 12-31 close.)_

### Stats
| Metric | Value |
|---|---|
| Starting portfolio | $88,352.18 (per 12-25 review) |
| Ending portfolio | $87,257.95 (Alpaca equity, 12-31 close) |
| Week return | -$1,094.23 (-1.24%) |
| S&P 500 week | -2.27% (SPY close 12-24 $740.23 -> 12-31 $723.41, Alpaca bars; Gemini 404/429) |
| Bot vs S&P | +1.03pp |
| Core trades | 0 (W:0 / L:0 / open:0) |
| Satellite trades | 0 (W:0 / L:0 / open:0) |
| Win rate | n/a (no closed trades) |
| Best trade | n/a (no closes); best open ICE +2.84% (core) |
| Worst trade | n/a (no closes); worst open SPHY -5.91% (income) |
| Profit factor | n/a (no closed trades) |

Phase P&L: -12.74% vs $100k start. Realized this week: $0.

### Closed Trades
| Ticker | Sleeve | Entry | Exit | P&L | Notes |
|---|---|---|---|---|---|
| — | — | — | — | — | No closed trades this week |

### Open Positions at Week End
| Ticker | Sleeve | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|---|
| ICE | core | $174.75 | $179.72 | +$248.50 (+2.84%) | 10% trailing ($164.83) |
| LH | core | $373.40 | $381.20 | +$202.80 (+2.09%) | 10% trailing ($347.91) |
| VLTO | core | $113.93 | $115.96 | +$152.25 (+1.78%) | 10% trailing ($106.70) |
| V | core | $429.72 | $434.24 | +$113.00 (+1.05%) | 10% trailing ($403.77) |
| CTAS | core | $225.62 | $225.65 | +$1.14 (+0.01%) | 10% trailing ($208.79) |
| PG | core | $174.67 | $172.63 | -$122.58 (-1.17%) | 10% trailing ($159.31) |
| SPHY | income | $23.36 | $21.98 | -$1,181.28 (-5.91%) | 5% trailing ($21.565, ~1.9% away; order exp 01-12) |
| SGOV | income | $100.52 | $100.46 | -$1.02 (-0.06%) | fixed GTC ($95.71, 16 of 16.99 sh; exp 03-23) |

Exposure (equity $87,257.95): core $57,383 (65.8%), satellite $0 (0%),
income $20,522 (23.5%), cash $9,354 (10.7%).

### Watchlist Refresh
- Core: 1 added (DRI - H1 OCF +23%, four Dec Buy/Outperform PT raises), 0
  dropped. 21 names (was 20). 500 of 503 symbols ranked on Alpaca bars
  through 12-31. FMP cashflow 0/16 -> WebSearch or carried; FCF for the 20
  prior names is carried, not re-checked. Not added: DPZ, VRSK, MRSH (cash
  flow down), CBOE (data unavailable), DGX (confirmed breach, capex gap). All
  6 held core names stay on.
- Satellite: 1 added (SWBI industrials - FQ2 sales +22%, raised outlook;
  rating thin), 1 dropped (CDRE - below 50-day, stale catalyst). 4 names:
  ETON, HRMY, IRWD, SWBI. 322 tickers price-scanned. DYN and PVLA binary
  watch only. See WATCHLIST.md.
- **Core sector mix (21):** Health Care 4 (REGN, CRL, LH, BDX = 19.0%), IT 4
  (PANW, GEN, TYL, CSCO = 19.0%), Industrials 4 (BR, ADP, VLTO, CTAS =
  19.0%), Financials 4 (ICE, CPAY, WTW, V = 19.0%), Cons. Staples 2 (DLTR, PG
  = 9.5%), Comm. Services 2 (DIS, FOXA = 9.5%), Cons. Discretionary 1 (DRI =
  4.8%) - 7 sectors. Semis 0/21. No sector over the 40% cap.

### What Worked
- Beat the S&P by 1.03pp in a down week, helped by ~34% of equity sitting in
  Income and cash.
- No hard cuts or stop-outs; 5 of 6 core names still at or above entry.
- Holding back helped this time: the planned CRL, WTW and BR entries all
  closed 12-31 below their 12-28 reference prices (-0.5%, -1.2%, -1.1%).

### What Didn't Work
- Zero trades, satellite empty for a 6th week, cash 10.7% vs the 5% floor.
- **Stale prompt caps blocked every new core entry all week** (prompt 6
  positions vs rulebook 8; 7 straight sessions as of 12-31).
- **Income 23.5% vs 15% cap, 8th week.** SPHY cost ~$197 this week,
  third-largest position loss after V (-$329) and PG (-$232).
- The LH breach claim predated our 12-16 entry and was missed then.
- Infra: Gemini outage continues (404/429); Gmail SMTP blocked 25 days; FMP
  402 on most names; the "3pm" window runs at ~2pm ET since the clock change.

### Key Lessons
- Scanning satellite prices first worked a 2nd week for finding names, but
  none has been traded, so there is no return evidence yet - keep using it,
  not a rule.
- Check breach/litigation news by name at entry; the Alpaca feed did not
  carry the LH item.

### Adjustments for Next Week
- No TRADING-STRATEGY.md change (no rule proved or failed over 2+ weeks; core
  risk caps untouched).
- Monday: check Iran status, futures and VIX before any entry. ~$4.99k is free
  above the floor, so at most one partial entry. Core candidates on fresh
  bars: CRL, WTW, BR. Satellite: ETON or HRMY only once the slide stops.
- SPHY is ~1.9% above its stop. A fill frees ~$18.5k and fixes the Income
  overweight; sweep only back to the 15% cap (SGOV first).
- Renew the SPHY stop before 01-12 as a fixed GTC stop >= $21.57.
- LH: breach claim unverified, no 8-K found - hold, do not add.
- Owner action (repeat, high): sync routine prompts to the rulebook caps (core
  8 positions / 8 trades / 25%; satellite 5 / 5 / 10%, 7.5% binary).
- Owner action (repeat, high): authorize the Income trim to the 15% cap
  (~$7.4k SPHY -> cash).
- Owner action (repeat): fix `scripts/gemini_research.sh` model/quota; fix
  Gmail SMTP egress or switch channel. New: shift the routine schedules one
  hour later in UTC for winter time.
- Watch: jobs report Fri 01-08 (unconfirmed); Valtoco exclusivity end 01-10;
  DYN PDUFA 01-21 (not tradeable); ADP report 01-27.

### Overall Grade: B-
Beat the S&P by 1pp with stops intact, but it was a passive win: no trades,
-1.2% absolute, core entries blocked by stale prompts, Income over cap for an
8th week.
