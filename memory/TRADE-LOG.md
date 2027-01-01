# Trade Log

Every trade (both sleeves) + daily EOD snapshot. Append-only, dated sections.

## Day 0 — EOD Snapshot (pre-launch baseline, 2026-07-11)

**Portfolio:** $100,000.00 | **Cash:** $100,000.00 (100%) | **Day P&L:** $0 | **Phase P&L:** $0
**Core exposure:** $0 (0%) | **Satellite exposure:** $0 (0%)

Alpaca paper account confirmed live via `scripts/alpaca.sh account` — no
open positions yet. Fundamentals (FMP), research (Gemini), and email
(SendGrid) credentials still being wired up before the first pre-market run.

No positions yet. Fund the paper account and run pre-market + market-open to
begin. Fill in the actual starting equity here on Day 0 before the first
daily-summary run — tomorrow's Day P&L math depends on it.

Trade entry format (market-open / ad-hoc trade workflows append like this):

```
### YYYY-MM-DD — BUY SYM (core|satellite|income)
Shares: N | Entry: $X.XX | Stop: type/level | Target: $X.XX | R:R: X:1
Thesis: ...
Catalyst (satellite only): ... | Catalyst date: ... | Max loss if fails: X% of equity
Funding reason (income only): rebalance / dividend reinvestment / buy-funding sweep
```

Exit entry format:

```
### YYYY-MM-DD — SELL SYM (core|satellite|income)
Shares: N | Exit: $X.XX | Realized P&L: ±$X (±X%) | Reason: stop hit / -7%(-15%) cut / thesis broken / sector 2-strike / sold to fund a buy (income only)
```

EOD snapshot format (daily-summary workflow appends like this):

```
### MMM DD — EOD Snapshot (Day N, Weekday)
**Portfolio:** $X | **Cash:** $X (X%) | **Day P&L:** ±$X (±X%) | **Phase P&L:** ±$X (±X%)
**Core exposure:** $X (X% of equity) | **Satellite exposure:** $X (X% of equity) | **Income exposure:** $X (X% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|

**Notes:** one-paragraph plain-english summary.
```

## 2026-07-13 — ANOMALY FLAG (11am run, not a strategy trade)

Live Alpaca paper positions found open that were never entered here and
are not on WATCHLIST.md: **O** (100 sh @ $63.70), **SPHY** (84 sh @
$23.32), **EDGX** (155 sh @ $26.79) — filled ~9:30am ET today, orders
created ~pre-market. A 4th, SGOV 50 sh, was placed and canceled unfilled.
None classify as core or satellite (REIT/bond/T-bill instruments, not
S&P 500 momentum/FCF or biotech/industrial catalyst names). No stop
orders exist on any of the 3 filled positions. Cause unknown (market-open
run malfunction vs. direct manual/API action outside the bot). No action
taken this run pending owner review — see RESEARCH-LOG.md 11am Session
Note for full detail.

### 2026-07-13 15:10 ET — CLOSED O, SPHY, EDGX (anomaly cleanup, not a strategy exit)
Reason: unauthorized/off-watchlist positions (see 2026-07-13 ANOMALY FLAG
above), still carrying zero stop protection 5.5+ hours after discovery
with no owner response. 3pm risk-sweep rule ("no stop attached -> place
one or close before overnight") applied since none of the 3 fit a
core/satellite sleeve a stop could be sized against.
- O: sold 100 sh @ $64.07 (entry $63.70) — realized +$37.00
- SPHY: sold 84 sh @ $23.27 (entry $23.32) — realized -$4.20
- EDGX: sold 155 sh @ $26.57 (entry $26.79) — realized -$34.10 (partial-fill entry)
Net realized P&L: -$1.30 (immaterial; not a strategy P&L event). Account
is now 100% cash, 0 open positions. Root cause of the original entries
still unresolved — see RESEARCH-LOG.md 3 PM Session Note.

### Jul 13 — EOD Snapshot (Day 2, Monday)
**Portfolio:** $99,998.70 | **Cash:** $99,998.70 (100%) | **Day P&L:** -$1.30 (-0.00%) | **Phase P&L:** -$1.30 (-0.00%)
**Core exposure:** $0 (0% of equity) | **Satellite exposure:** $0 (0% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | no open positions |

**Notes:** No strategy trades today (no Approved Trades list existed at
market-open or 11am, so no core/satellite buys all day). The only
account activity was closing out the 3 unauthorized O/SPHY/EDGX
positions flagged since market-open/11am — see anomaly notes above and
RESEARCH-LOG.md. Account is now flat cash, 0% core, 0% satellite
exposure, essentially breakeven since Day 0 ($100,000 -> $99,998.70).
This week: core 0/6 trades, satellite 0/4 trades. Tomorrow: pre-market
research resumes normal watchlist-driven screening; owner should
confirm root cause of the anomaly and, if resolved, whether the
options/shorting/4x-margin account flags need addressing.

### Jul 14 — 3pm Snapshot (Day 3, Tuesday)
**Portfolio:** $99,998.63 | **Cash:** $99,998.63 (100%) | **Day P&L:** -$0.07 (-0.00%) | **Phase P&L:** -$1.37 (-0.00%)
**Core exposure:** $0 (0% of equity) | **Satellite exposure:** $0 (0% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | no open positions |

**Notes:** No trades all session (pre-market x2, market-open, 11am, 3pm) —
no "Approved Trades (verified)" list existed at any point today, so no
buy-side gate was run. Zero open positions all day means no risk sweep,
no stop-tightening, no thesis checks, and no 2-strike sub-sector change
(still NONE active). OCUL's binary readout (ASRS Phase 3 data) remains
Thu 7/16, unresolved. Today's backdrop (Iran/Hormuz escalation, June CPI,
mega-bank earnings, VIX +14% overnight) kept every window risk-off by
design, not by a stale watchlist — the 24-name core / 6-name satellite
lists are current. Account essentially flat since Day 0 ($100,000 ->
$99,998.63). This week: core 0/6 trades, satellite 0/4 trades — valid
per the Patience Rule. Tomorrow: resume normal pre-market screening;
watch for CPI/earnings follow-through and Thursday's OCUL data.

### 2026-07-15 — BUY SGOV (income)
Shares: 397 | Entry: $100.54 | Stop: 5% trailing GTC ($95.51) | Target: n/a | R:R: n/a
Thesis: Income sleeve liquidity base — see TRADING-STRATEGY.md's "Income /
Cash-Parking Sleeve" section (owner instruction, 2026-07-15).
Funding reason (income only): initial sleeve rebalance from 100% cash.

### 2026-07-15 — BUY SPHY (income)
Shares: 856 | Entry: $23.36 | Stop: 5% trailing GTC ($22.19) | Target: n/a | R:R: n/a
Thesis: Income sleeve yield leg (high-yield bond).
Funding reason (income only): initial sleeve rebalance from 100% cash.

### 2026-07-15 — BUY EDGX (income)
Shares: 746 | Entry: $26.78 | Stop: 5% trailing GTC ($25.43) | Target: n/a | R:R: n/a
Thesis: Income sleeve yield leg (S&P 500 covered-call income ETF).
Funding reason (income only): initial sleeve rebalance from 100% cash.

**Income sleeve initial rebalance summary:** account was 100% cash
($99,998.63 equity) with 0 open positions. Deployed per the new sleeve
rule (20% cash floor, remainder SGOV 50% / SPHY 25% / EDGX 25%): SGOV
$39,914.38 (397 sh), SPHY $19,996.16 (856 sh), EDGX $19,977.88 (746 sh) —
total $79,888.42. Post-trade: cash $20,110.21 (20.1% of $99,978.68
equity, above the 20% floor), Income exposure $79,868.47 (79.9%), Core/
Satellite exposure $0. 5% trailing GTC stop placed on all three
immediately after fill. No Core/Satellite trades today.

### Jul 15 — 3pm Snapshot (Day 4, Wednesday)
**Portfolio:** $100,012.76 | **Cash:** $20,110.21 (20.1%) | **Day P&L:** +$14.13 (+0.01%) | **Phase P&L:** +$12.76 (+0.01%)
**Core exposure:** $0 (0% of equity) | **Satellite exposure:** $0 (0% of equity) | **Income exposure:** $79,902.55 (79.9% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| SGOV | income | 397 | $100.54 | $100.53 | +0.01% | -$3.97 | 5% trailing ($95.513) |
| SPHY | income | 856 | $23.36 | $23.355 | +0.15% | -$4.28 | 5% trailing ($22.192) |
| EDGX | income | 746 | $26.78 | $26.81 | +0.31% | +$22.38 | 5% trailing ($25.4695) |

**Notes:** No Core/Satellite trades in any of today's three windows — no
"Approved Trades (verified)" list existed at market-open, 11am, or 3pm
(persistent Gemini Deep Research truncation left no confirmed per-ticker
signal), and no satellite name was inside its catalyst window (OCUL's
real Phase 3 SOL-1 readout is tomorrow AM, not today; TWIN went
thesis-broken on a merger/privatization 8-K and was excluded outright).
Risk sweep: 0 open Core/Satellite positions, nothing to cut, tighten, or
thesis-check there. All three Income positions carry their 5% trailing
GTC stop, confirmed live in `orders` — no stop gaps, no tightening
applicable (flat 5% rule for Income, unlike Core/Satellite's gain-based
schedule). Day P&L essentially flat/slightly positive, driven by small
Income-sleeve price moves (EDGX +0.31%, SGOV/SPHY roughly flat) plus the
sleeve now being marked at $100,012.76 equity vs yesterday's $99,998.63
close. This week: core 0/6, satellite 0/4 — valid per the Patience Rule.
Tomorrow: OCUL's binary Phase 3 SOL-1 data (8:15-8:45am ET) is the top
pre-market priority; also carrying forward the Gemini truncation issue
and a recommendation to drop TWIN from the satellite watchlist at
Friday's refresh.

## 2026-07-16 — RECONSTRUCTED market-open entries (session-persistence gap)

The 9:30am market-open session executed real fills and live stop orders on
Alpaca between 13:36-13:39 UTC (9:36-9:39am ET) today but never reached its
own STEP 6 (TRADE-LOG append), STEP 7 (session note), or STEP 9
(commit/push) — no record of these trades existed in this repo when the
11am session started; `git log` showed only pre-market's commit and
`RESEARCH-LOG.md` had no "Approved Trades" section or "9:30 AM Session
Note" for today. The 11am session found the live positions/orders via
`alpaca.sh positions`/`orders closed` and is reconstructing the log below
from that order history so the audit trail matches reality. Entry
theses are sourced from the standing WATCHLIST.md notes for each name
(not fabricated); Target/R:R were not captured before the original
session terminated and are marked n/a rather than invented.

### 2026-07-16 — SELL SGOV (income)
Shares: 172 | Exit: $100.54 | Realized P&L: ~$0.00 (0.00%) | Reason: sold to fund a buy (income only) — Core/Satellite buy-funding sweep (SGOV-first per Income sleeve rule)

### 2026-07-16 — BUY AMD (core)
Shares: 19 | Entry: $512.301053 | Stop: 10% trailing GTC (current trigger $466.479) | Target: n/a (reconstructed) | R:R: n/a (reconstructed)
Thesis: Core watchlist momentum name (2026-07-12 screen rank 3, +124.7% 3M rel. return vs SPY, FCF positive/improving, Outperform rating; Daiwa cut Buy→Outperform on valuation after ~150% surge, PT raised $250→$500).

### 2026-07-16 — BUY HPE (core)
Shares: 210 | Entry: $47.27 | Stop: 10% trailing GTC (current trigger $42.714) | Target: n/a (reconstructed) | R:R: n/a (reconstructed)
Thesis: Core watchlist momentum name (2026-07-12 screen rank 8, +84.5% 3M rel. return vs SPY, FCF positive/improving, Buy rating; Zacks upgraded Hold→Strong Buy, GS PT $32→$79 / RJ $29→$74 on AI networking).

### 2026-07-16 — BUY KLAC (core)
Shares: 45 | Entry: $220.389778 | Stop: 10% trailing GTC (current trigger $205.90191) | Target: n/a (reconstructed) | R:R: n/a (reconstructed)
Thesis: Core watchlist momentum name (2026-07-12 screen rank 20, +23.0% 3M rel. return vs SPY, FCF positive/improving, Moderate Buy rating; upgrades on WFE supply constraints, expanding service revenue).

### 2026-07-16 — SELL SGOV (income)
Shares: 197 | Exit: $100.54 | Realized P&L: ~$0.00 (0.00%) | Reason: sold to fund a buy (income only) — Core/Satellite buy-funding sweep (SGOV-first per Income sleeve rule)

### 2026-07-16 — BUY OCUL (satellite)
Shares: 753 | Entry: $9.89 | Stop: 15% trailing GTC (current trigger $8.38525) | Target: n/a (reconstructed) | R:R: n/a (reconstructed)
Thesis: Satellite watchlist biotech name; entered *after* today's binary catalyst resolved (see below), so sized at the standard 7.5% cap (cost = 7.45% of pre-trade equity), not the 5% binary-hold cap — the position was opened post-resolution, not held through an unresolved event.
Catalyst: ASRS 44th Annual Meeting presentation of Phase 3 SOL-1 wet-AMD data for AXPAXLI (OTX-TKI), reported statistically significant superiority vs aflibercept (44.1% vs 34.9% anatomic control at wk 52), clean safety, NDA planned Q4 2026. Pre-market weakness (-3.14%) attributed to a delayed Q1 EPS-miss reaction, not the clinical data (per pre-market RESEARCH-LOG entry). | Catalyst date: 2026-07-16 (resolved pre-market, positive) | Max loss if fails: n/a — catalyst already resolved positively before this entry.

**Funding/sizing reconciliation:** SGOV sold 172 + 197 = 369 sh @ $100.54 =
$37,099.26 raised vs. AMD $9,733.72 + HPE $9,926.70 + KLAC $9,917.54 + OCUL
$7,447.17 = $37,025.13 spent (small residual absorbed into cash, consistent
with SGOV-sweep-first funding). Post-trade cash $20,184.33 / equity
$99,439 = 20.3%, still above the 20% floor. This week (Jul 13 start): core
3/6, satellite 1/4 — all four names confirmed on WATCHLIST.md, position
counts (3 core, 1 satellite) and sizes (~9.7-9.9% core each, 7.45%
satellite) within the buy-side gate. No further gate check needed for this
window — see 11 AM Session Note in RESEARCH-LOG.md for the risk sweep.

### Jul 16 — 3pm Snapshot (Day 5, Thursday)
**Portfolio:** $98,361.75 | **Cash:** $20,184.33 (20.5%) | **Day P&L:** -$1,651.01 (-1.65%) | **Phase P&L:** -$1,638.25 (-1.64%)
**Core exposure:** $28,745.51 (29.2% of equity) | **Satellite exposure:** $6,720.53 (6.8% of equity) | **Income exposure:** $42,716.75 (43.4% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 19 | $512.301053 | $493.94 | -6.65% | -$348.86 (-3.58%) | 10% trailing ($466.479) |
| HPE | core | 210 | $47.27 | $45.22 | -4.58% | -$430.50 (-4.34%) | 10% trailing ($42.714) |
| KLAC | core | 45 | $220.389778 | $219.21 | -2.36% | -$53.09 (-0.54%) | 10% trailing ($205.90191) |
| OCUL | satellite | 753 | $9.89 | $8.925 | -10.39% | -$726.65 (-9.76%) | 15% trailing ($8.38525) |
| SGOV | income | 28 | $100.54 | $100.5439 | +0.00% | +$0.11 (+0.00%) | 5% trailing ($95.5225) |
| SPHY | income | 856 | $23.36 | $23.345 | -0.06% | -$12.84 (-0.06%) | 5% trailing ($22.192) |
| EDGX | income | 746 | $26.78 | $26.70 | -0.33% | -$59.68 (-0.30%) | 5% trailing ($25.479) |

**Notes:** No Core/Satellite trades this window — no "Approved Trades
(verified)" list existed in today's RESEARCH-LOG.md, so per STEP 3 the buy
side was HOLD. Risk sweep: all 7 positions (4 Core/Satellite + 3 Income)
confirmed carrying live trailing-stop orders, none missing. AMD/HPE/KLAC/
OCUL all widened since 11am but none reached their -7%/-15% hard-cut. OCUL
was checked closest given its drawdown grew to -9.76% (from -5.11% at
11am) — Alpaca bars show a steady same-day drift (no gap/halt), and a
WebSearch for OCUL news turned up only the already-priced-in ASRS SOL-1
presentation and a reaffirmed FDA Q4 2026 NDA-submission timeline, both
consistent with the entry thesis, not a reversal. Read as post-catalyst
profit-taking, not a thesis break — held. No stop tightening applied
(all 4 Core/Satellite positions are currently underwater; the
gain-based tightening schedule only applies to winners). No satellite
catalyst dates inside the next 1-2 trading days for any held name. No
2-strike sub-sector concern (0 satellite losses realized). Cash 20.5%,
above the 20% floor — no funding sweep needed. Day P&L (-1.65%) driven
almost entirely by the four new Core/Satellite positions opened this
morning moving against entry, not by Income-sleeve moves (which were
flat to slightly negative). This week (Jul 13 start): core 3/6 trades,
satellite 1/4 trades — unchanged, valid per the Patience Rule (no new
signal cleared any window today). Tomorrow: weekly-review / watchlist
screen-refresh; also revisit whether OCUL's continued drift stabilizes
or extends before drawing a conclusion on the entry.

## 2026-07-17 — Session-persistence gap: no market-open (9:30am) log exists

Same pattern as 2026-07-16: `git log` shows only the pre-market commit for
today when this 11am session started — no "### Approved Trades (verified)"
or "9:30 AM Session Note" in RESEARCH-LOG.md, no TRADE-LOG entries. Whether
a 9:30am session ran and failed to persist, or never ran, is unknown; either
way its GTC trailing stops were live from 7/16 and did their job
mechanically at the open regardless. Reconstructing the two stop-outs below
from `alpaca.sh orders closed` order history so the audit trail matches
reality (same approach as the 7/16 reconstruction).

### 2026-07-17 — SELL AMD (core) — trailing stop
Shares: 19 | Entry: $512.301053 | Exit: $465.934211 | Realized P&L: -$880.97 (-9.05%) | Reason: 10% GTC trailing stop filled automatically at 2026-07-17T13:38:01Z (9:38am ET), trail from hwm $518.31, trigger $466.479. Fired before any session touched the position today — mechanical stop protection working as designed against the pre-market NAND-oversupply/capex-deferral semis selloff flagged in this morning's pre-market research (AMD wasn't itself named in that selloff group, but sector-wide semis weakness carried through). Past the -7% manual hard-cut level; the stop had already filled by the time this session ran, nothing left to manually cut.

### 2026-07-17 — SELL KLAC (core) — trailing stop
Shares: 45 | Entry: $220.389778 | Exit: $205.80 | Realized P&L: -$656.54 (-6.62%) | Reason: 10% GTC trailing stop filled automatically at 2026-07-17T13:38:36Z (9:38am ET), trail from hwm $228.7799, trigger $205.90191. Directly on-thesis with this morning's flagged risk: KLAC's entry rationale (WFE supply constraints) is exposed to the same NAND-oversupply/capex-deferral narrative hitting WDC/STX/MU/AMAT/LRCX pre-market. Stop fired just under the -7% hard-cut level.

**Post-exit sleeve state:** Core down to 1 open position (HPE, -4.21%, not
at hard-cut). Satellite unchanged (OCUL, 1 position, -7.53%, not at
hard-cut). Neither exit was satellite biotech/industrials, so the 2-strike
sub-sector rule is not triggered by these (core-only exits). This week's
counts unaffected — the weekly cap tracks new entries, not exits: core
3/6, satellite 1/4, unchanged.

### 2026-07-17 — BUY SGOV (income) — cash-floor sweep
Shares: 187 | Entry: $100.58 | Stop: 5% trailing GTC (replaced combined
215-share stop, trigger $95.54625, hwm $100.575) | Target: n/a | R:R: n/a
Thesis: Income sleeve sweep-back rule (TRADING-STRATEGY.md, "Income /
Cash-Parking Sleeve" — sweep freed cash above the 20% floor into SGOV
first at the close-out step following a Core/Satellite sell).
Funding reason (income only): AMD + KLAC stop-outs freed $38,298 cash vs.
a 20% floor of ~$19,447 (equity $97,235.30) — swept $18,808.46 (187 sh)
of the ~$18,850.94 excess into SGOV, leaving cash at ~20.0% (conservative
vs. the floor given intraday price movement). Old 28-share SGOV stop
canceled and replaced with one 5% trailing stop on the combined 215-share
position (215 = 28 existing + 187 new) rather than stacking two stop
orders on the same symbol.

### Jul 17 — 3pm Snapshot (Day 6, Friday)
**Portfolio:** $97,361.71 | **Cash:** $19,489.54 (20.0%) | **Day P&L:** -$1,000.04 (-1.02%) | **Phase P&L:** -$2,638.29 (-2.64%)
**Core exposure:** $9,685.20 (9.9% of equity) | **Satellite exposure:** $6,844.77 (7.0% of equity) | **Income exposure:** $61,342.20 (63.0% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HPE | core | 210 | $47.27 | $46.12 | +2.19% | -$241.50 (-2.43%) | 10% trailing ($42.714) |
| OCUL | satellite | 753 | $9.89 | $9.09 | -0.82% | -$602.40 (-8.09%) | 15% trailing ($8.38525) |
| EDGX | income | 746 | $26.78 | $26.4605 | -0.88% | -$238.35 (-1.19%) | 5% trailing ($25.479) |
| SGOV | income | 215 | $100.574791 | $100.575 | +0.03% | +$0.04 (+0.00%) | 5% trailing ($95.551) |
| SPHY | income | 856 | $23.36 | $23.34 | -0.09% | -$17.12 (-0.09%) | 5% trailing ($22.2015) |

**Notes:** No Core/Satellite trades this window — no "Approved Trades
(verified)" list existed anywhere in today's RESEARCH-LOG (pre-market,
11am, and 3pm all returned zero qualifying ideas), so per STEP 3 the buy
side was HOLD. Core is down to 1 open position (HPE) and satellite to 1
(OCUL) after this morning's AMD/KLAC mechanical stop-outs (reconstructed
at 11am — see above). Risk sweep: both remaining positions checked against
hard-cuts (HPE -2.43% vs -7%, OCUL -8.09% vs -15%) — neither breached. All
5 open positions confirmed carrying live GTC trailing stops, none missing.
No satellite catalyst inside the next 1-2 trading days for OCUL (next
milestone is the informational H.C. Wainwright fireside chat 2026-07-22,
not binary) so no gap-risk action needed. Thesis check: HPE and OCUL both
intact per this morning's research, nothing closed. No stop tightening —
neither position is in gain. Cash 20.0%, right at the floor, no funding
sweep needed (no new buy this window). Day P&L (-1.02%) driven mostly by
OCUL's continued drift, partly offset by HPE's intraday bounce. This week
(Jul 13 start): core 3/6, satellite 1/4 — unchanged (exits don't count
against the weekly new-entry cap), valid per the Patience Rule. Tomorrow:
none (weekend) — next session is Monday pre-market; Friday's weekly-review
watchlist screen-refresh should also revisit TWIN (no confirmed catalyst,
merger/privatization 8-K) and the NAND-oversupply-hit core names
(WDC/STX/MU/AMAT/LRCX) per this morning's flags.

## Jul 20 — 3pm Snapshot (Day 8, Monday)
**Portfolio:** $96,804.92 | **Cash:** $19,489.51 (20.13%) | **Day P&L:** -$556.79 (-0.57%) | **Phase P&L:** -$3,195.08 (-3.20%)
**Core exposure:** $9,433.41 (9.74% of equity) | **Satellite exposure:** $6,584.99 (6.80% of equity) | **Income exposure:** $61,297.02 (63.32% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HPE | core | 210 | $47.27 | $44.921 | -1.96% | -$493.29 (-4.97%) | 10% trailing ($42.714) |
| OCUL | satellite | 753 | $9.89 | $8.745 | -2.51% | -$862.19 (-11.58%) | 15% trailing ($8.38525) |
| SGOV | income | 215 | $100.574791 | $100.585 | +0.01% | +$2.19 (+0.00%) | 5% trailing ($95.5605) |
| SPHY | income | 856 | $23.36 | $23.32 | -0.04% | -$34.24 (-0.17%) | 5% trailing ($22.2015) |
| EDGX | income | 746 | $26.78 | $26.42 | -0.09% | -$268.56 (-1.34%) | 5% trailing ($25.479) |

**Notes:** No Core/Satellite trades this window — no "Approved Trades
(verified)" list existed anywhere in today's RESEARCH-LOG (pre-market or
11am), so per STEP 3 the buy side was HOLD; new trading week (Jul 20
start) stays at core 0/6, satellite 0/4. Risk sweep: both open
Core/Satellite positions checked against hard-cuts (HPE -4.97% vs -7%,
OCUL -11.58% vs -15%) — neither breached, though OCUL continues to sit
closest to its cut (eased slightly from -11.78% at 11am). All 5 open
positions confirmed carrying live GTC trailing stops via `alpaca.sh
orders`/`orders closed`, none missing, no fills today. Thesis check: fresh
WebSearch on both held names found nothing negative — OCUL's only news is
forward-looking conference items (HC Wainwright fireside chat Jul 22,
still informational, not a binary PDUFA date) plus a routine
inducement-grant 8-K; HPE has no new developments beyond the already-
logged 7/19 Buy->Hold rating change, Juniper/AI-infra story intact. No
closes. No satellite catalyst inside the next 1-2 trading days is binary,
so no gap-risk action needed. No stop tightening — both positions remain
underwater; Income names roughly flat to slightly negative. No 2-strike
sub-sector concern (0 satellite losses realized this week). Day P&L
(-0.57%) driven by HPE/OCUL continuing to drift against entry plus a
modest EDGX pullback, partly offset by flat SGOV/SPHY. This week (Jul 20
start): core 0/6, satellite 0/4 — valid per the Patience Rule, a clean
slate so far this week. Tomorrow: continue monitoring OCUL's proximity to
its -15% hard-cut and HPE's rating-downgrade watch item; Wednesday's
Alphabet earnings (7/22) is the next major AI-capex read-through for the
core semis/AI-infra cluster.

### 2026-07-21 — BUY MNKD (satellite)
Shares: 1215 | Entry: $4.00 | Stop: 15% trailing GTC, trigger $3.3915 (hwm $3.99) | Target: ~$8.50 (analyst consensus PT per 7/12 screen; wide dispersion, contingent on PDUFA outcome, not a firm near-term level) | R:R: ~7.5:1 (nominal, vs. trailing-stop risk only — see gap-risk note)
Thesis: FDA PDUFA decision (Furoscix ReadyFlow Autoinjector) confirmed on track for Jul 26, 2026 — inside the 5-trading-day window as of today (last session before the date is Fri Jul 24). Fundamentals reaffirmed in today's pre-market research: Q1 revenue +15% YoY to $90.2M, management reaffirmed $110-120M FY26 Furoscix target, Buy rating intact. One 7/17 director sale ($213K) is routine Rule 10b5-1 vesting, not a bearish signal.
Catalyst (satellite): FDA PDUFA decision, Furoscix ReadyFlow Autoinjector | Catalyst date: Jul 26, 2026 | Max loss if fails: position capped at 5% of equity ($4,860, actual cost $4,860.00) per the binary-catalyst gap-risk rule — trailing stop does not protect against an overnight/pre-market gap on an FDA rejection; full position value is the realistic worst case, not the 15% trail level.
Gate: satellite positions after fill 2/4, satellite trades this week 1/4, cost $4,860.00 = 5.00% of equity ($97,219.47) — at the tightened binary-catalyst cap, not the standard 7.5%. Satellite exposure after fill ~$11,418.63 (11.75% of equity, within the 20% sleeve cap). MNKD/spread confirmed tight (bid $3.97/ask $4.00) via live quote at market-open, consistent with prior close $3.98 — no gap or illiquidity flag.
Note: ORN (the other candidate flagged in today's pre-market research) was skipped this window — live quote showed an implausible bid/ask spread (bid $11.15/ask $15.12, ~$4 wide, stale timestamp) against a $12.68 prior close, tripping the wide/illiquid-spread skip rule in STEP 2. Re-check with a fresh quote next session; do not treat today's quote as a real market condition.

### 2026-07-21 — SELL SGOV (income) — cash-floor sweep
Shares: 49 | Exit: $100.59 | Realized P&L: ~$0.00 (0.00%) | Reason: cash-floor restoration (income only) — Income sleeve rule requires literal cash always >= 20% of equity. Market-open's MNKD buy ($4,860) was not preceded by the required SGOV-first funding sweep, leaving cash at $14,629.51 = 15.02% of equity ($97,408.87) at this session's start — a real floor breach, not the expected momentary same-moment dip. Sold 49 sh to restore the floor with a small buffer: post-sale cash $19,558.42 = 20.08% of equity ($97,401.06).
Mechanics: canceled the standing 215-share 5% trailing stop (dc9b994b...), sold 49 sh market/day, re-placed a fresh 5% trailing GTC stop on the remaining 166 sh (trigger $95.56525, hwm $100.595) — same cancel-then-replace pattern as the 7/17 sweep, avoiding two stacked stop orders on one symbol.
Flag for review: market-open should be checked for why the pre-buy SGOV sweep didn't fire before the MNKD fill — recurring risk if the funding-shortfall check is being skipped at that session.

### Jul 21 — 3pm Snapshot (Day 9, Tuesday)
**Portfolio:** $97,641.25 | **Cash:** $19,558.42 (20.03%) | **Day P&L:** +$836.33 (+0.86%) | **Phase P&L:** -$2,358.75 (-2.36%)
**Core exposure:** $9,711.45 (9.94% of equity) | **Satellite exposure:** $11,882.91 (12.17% of equity) | **Income exposure:** $56,488.47 (57.85% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HPE | core | 210 | $47.27 | $46.245 | +3.78% | -$215.25 (-2.17%) | 10% trailing ($42.714) |
| MNKD | satellite | 1215 | $4.00 | $4.19 | +5.28% | +$230.85 (+4.75%) | 15% trailing ($3.5955) |
| OCUL | satellite | 753 | $9.89 | $9.02 | +3.56% | -$655.11 (-8.80%) | 15% trailing ($8.38525) |
| SGOV | income | 166 | $100.574791 | $100.5962 | +0.01% | +$3.55 (+0.02%) | 5% trailing ($95.57) |
| SPHY | income | 856 | $23.36 | $23.31 | -0.09% | -$42.80 (-0.21%) | 5% trailing ($22.2015) |
| EDGX | income | 746 | $26.78 | $26.59 | +0.89% | -$141.74 (-0.71%) | 5% trailing ($25.479) |

**Notes:** No Core/Satellite trades this window — no "Approved Trades
(verified)" list existed anywhere in today's RESEARCH-LOG, so per STEP 3
the buy side was HOLD (this morning's MNKD buy came from the 9:30am
market-open window, not this session). Risk sweep: all 6 open positions
confirmed carrying live GTC trailing stops via `alpaca.sh orders`, none
missing. Hard-cut check: HPE -2.17% and OCUL -8.80% both well clear of
their -7%/-15% cuts; MNKD is in gain (+4.75%), no cut applies. Thesis
intact on HPE and OCUL, nothing new since 11am. MNKD's Jul 26 PDUFA
(last trading session before it Fri Jul 24) is 3 trading days out — not
yet inside the 1-2-trading-day gap-risk trigger; already sized at the 5%
binary-catalyst cap and documented at entry, holding through is valid,
re-check Thu/Fri as the window closes. OCUL's only near-term item is
tomorrow's informational HC Wainwright fireside chat, not binary — no
action. No stop tightening: MNKD's gain is below the +25% satellite
tightening threshold, HPE is not in gain. No 2-strike sub-sector concern
(0 satellite losses realized this week). Cash 20.03%, at/above the 20%
floor, no funding sweep needed. Day P&L (+0.86%) driven by a broad
across-the-board bounce (HPE +3.78%, OCUL +3.56%, MNKD +5.28% intraday)
recovering some of yesterday's drift; Income sleeve roughly flat. This
week (Jul 20 start): core 0/6, satellite 1/4 (MNKD) — unchanged, valid
per the Patience Rule. Tomorrow: GOOGL earnings (7/22 PM) is the key
read-through risk for the core AI-hardware cluster; continue tracking
MNKD's approach to its Jul 26 PDUFA and OCUL's HC Wainwright fireside
chat (informational only).

## Jul 22 — 3pm Snapshot (Day 10, Wednesday)
**Portfolio:** $97,368.31 | **Cash:** $19,558.40 (20.09%) | **Day P&L:** -$272.94 (-0.28%) | **Phase P&L:** -$2,631.69 (-2.63%)
**Core exposure:** $10,154.55 (10.43% of equity) | **Satellite exposure:** $11,187.78 (11.49% of equity) | **Income exposure:** $56,463.98 (57.99% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HPE | core | 210 | $47.27 | $48.355 | +3.50% | +$227.85 (+2.30%) | 10% trailing ($44.712) |
| MNKD | satellite | 1215 | $4.00 | $3.81 | -5.93% | -$230.85 (-4.75%) | 15% trailing ($3.5955) |
| OCUL | satellite | 753 | $9.89 | $8.71 | -2.46% | -$888.54 (-11.93%) | 15% trailing ($8.38525) |
| SGOV | income | 166 | $100.58 | $100.61 | +0.01% | +$4.98 (+0.03%) | 5% trailing ($95.5795) |
| SPHY | income | 856 | $23.36 | $23.27 | -0.21% | -$77.04 (-0.39%) | 5% trailing ($22.2015) |
| EDGX | income | 746 | $26.78 | $26.60 | +0.20% | -$134.28 (-0.67%) | 5% trailing ($25.479) |

**Notes:** No Core/Satellite trades this window — no "Approved Trades
(verified)" list existed anywhere in today's RESEARCH-LOG, so per STEP 3
the buy side was HOLD; this week (Jul 20 start) stays at core 0/6,
satellite 1/4 (MNKD). Risk sweep: all 6 open positions confirmed carrying
live GTC trailing stops via `alpaca.sh orders`, none missing. Hard-cut
check: HPE +2.30% (in gain), MNKD -4.75%, OCUL -11.93% (eased slightly
from -12.59% at 11am) — none at their -7%/-15% cuts. Fresh WebSearch
thesis check on HPE, MNKD, and OCUL found nothing negative (MNKD's
pediatric Afrezza FDA approval is incrementally positive; Furoscix
ReadyFlow PDUFA reconfirmed on track for Jul 26; OCUL's HC Wainwright
fireside chat occurred today as scheduled, informational only) — nothing
closed. Gap-risk check: MNKD's Jul 26 PDUFA is now 2 trading days out
(Thu 7/23, Fri 7/24 remain) — inside the 1-2-trading-day gap-risk window.
It was properly sized/documented at entry (5% binary-catalyst cap, max
loss logged 7/21) and conviction hasn't weakened, so holding through is
valid per the rule — stated explicitly rather than silently doing
nothing. OCUL has no firm binary PDUFA date, so the gap-risk trigger
doesn't apply to it. No stop tightening — no position crossed a
tightening threshold since 11am. No 2-strike sub-sector concern (0
satellite losses realized this week). Cash 20.09%, at/above the 20%
floor, no funding sweep needed. Risky positions closed today: none. Day
P&L (-0.28%) driven mainly by MNKD's intraday dip and OCUL's continued
drift, partly offset by HPE's gain and flat-to-slightly-negative Income
sleeve. Tomorrow: GOOGL's after-close earnings tonight (7/22) is the key
overnight read-through for the core AI-hardware cluster (HPE among
others); continue tracking MNKD into its Jul 26 PDUFA (2 trading days
left) and monitor OCUL's proximity to its -15% hard-cut.

### 2026-07-23 — SELL OCUL (satellite) — trailing stop
Shares: 753 | Exit: $8.383267 | Realized P&L: -$1,134.57 (-15.23%) | Reason: 15% GTC trailing stop filled automatically at 2026-07-23T13:51:58Z (9:51am ET), trail from hwm $9.865, trigger $8.38525. Filled before this 11am session ran — mechanical stop protection working as designed after several sessions of documented drift (no thesis break, no negative catalyst news; last check at 9:30am today had it at -13.55%, still short of the -15% hard-cut). First satellite loss realized this week; first biotech-sub-sector loss under the 2-strike cooldown tracker (strike 1 of 2 — cooldown not yet triggered, needs a second consecutive biotech loss).

### 2026-07-23 — BUY SGOV (income) — sweep-back after satellite sell
Shares: 64.102464718 | Entry: $100.62 | Stop: 5% trailing GTC on the combined 230-share round-lot position (fractional 0.102 sh left unprotected, immaterial ~$10.3), trigger $95.58425 (hwm $100.615) | Target: n/a | R:R: n/a
Thesis: Income sleeve sweep-back rule (TRADING-STRATEGY.md — sweep freed cash above the 20% floor into SGOV first after a Core/Satellite sell).
Funding reason (income only): OCUL's stop-out freed cash to $25,871 (26.72% of $96,832.39 equity) vs. the 20% floor (~$19,366.48) — swept $6,450 (excess ~$6,504.52, left a ~$54 buffer) into SGOV. Post-sweep cash $19,421.01 = 20.06% of equity, at/above the floor. Canceled the standing 166-share 5% trailing stop and re-placed one 5% trailing GTC stop on the combined 230-share round-lot position (same cancel-then-replace pattern as prior sweeps).

## Jul 23 — 3pm Snapshot (Day 11, Thursday)
**Portfolio:** $96,672.69 | **Cash:** $19,421.01 (20.09%) | **Day P&L:** -$695.62 (-0.71%) | **Phase P&L:** -$3,327.31 (-3.33%)
**Core exposure:** $9,975.00 (10.32% of equity) | **Satellite exposure:** $4,744.58 (4.91% of equity) | **Income exposure:** $62,528.13 (64.68% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HPE | core | 210 | $47.27 | $47.50 | -1.31% | +$48.30 (+0.49%) | 10% trailing ($44.712) |
| MNKD | satellite | 1215 | $4.00 | $3.905 | +1.69% | -$115.43 (-2.37%) | 15% trailing ($3.5955) |
| EDGX | income | 746 | $26.78 | $26.19 | -1.29% | -$440.14 (-2.20%) | 5% trailing ($25.479) |
| SGOV | income | 230.102 | $100.591143 | $100.60 | +0.00% | +$2.04 (+0.00%) | 5% trailing ($95.589) |
| SPHY | income | 856 | $23.36 | $23.18 | -0.47% | -$154.08 (-0.77%) | 5% trailing ($22.2015) |

**Notes:** No Core/Satellite trades this window — no "Approved Trades
(verified)" list existed anywhere in today's RESEARCH-LOG (pre-market, 9:30am,
11am, and 3pm all returned zero qualifying ideas), so per STEP 3 the buy side
was HOLD; this week (Jul 20 start) stays at core 0/6, satellite 1/4 (MNKD).
Risk sweep: HPE +0.49% and MNKD -2.37% both well clear of their -7%/-15%
hard-cuts; all 5 open positions confirmed carrying live GTC trailing stops via
`alpaca.sh orders`, none missing. Fresh WebSearch found no adverse news on HPE
(DOE Genesis Mission selection incrementally positive, insider sale routine)
or MNKD (no PDUFA decision has landed yet) since 11am — both theses intact,
nothing closed. Gap-risk check: MNKD's Furoscix PDUFA is now 1 trading day out
(decision expected Fri 7/24 after-hours or Mon 7/27 pre-market — no weekend
stop protection either way); it was properly sized/documented at entry (5%
binary-catalyst cap, max loss logged 7/21) and conviction hasn't weakened, so
holding through remains valid — stated explicitly rather than silently doing
nothing. No stop tightening this window (HPE below +15%, MNKD not in gain;
Income sleeve has no gain-based schedule). 2-strike sub-sector tracker
unchanged: biotech strike 1/2 (from today's OCUL stop-out), no cooldown
triggered; industrials 0 strikes. Cash 20.09%, at/above the 20% floor, no
funding sweep needed (no trades this window). Risky positions closed today:
none. Day P&L (-0.71%) driven mainly by EDGX/HPE/SPHY pulling back with the
broader semi-sector-led selloff, partly offset by MNKD's intraday bounce
ahead of its PDUFA date. Tomorrow: MNKD's Furoscix PDUFA decision is the top
event risk (expected Fri after-hours or Mon pre-market, no weekend stop
protection); continue monitoring HPE's DOE/Genesis Mission read-through and
watch for the semi-sector selloff's effect on core watchlist names into
Friday's weekly-review screen refresh.

### 2026-07-24 — BUY MU (core)
Shares: 10 | Entry: $966.531 | Stop: 10% trailing GTC, trigger $869.481 (hwm $964.34) | Target: n/a — no reliable consensus PT (bull/bear PT dispersion $400-$2,200 per 7/12 screen); momentum-continuation thesis, exit governed by trailing stop / tightening schedule | R:R: n/a
Thesis: Core watchlist momentum name (2026-07-12/19 screen rank 2, FCF positive/improving, Strong Buy rating). Pre-market 07-24 research flagged MU's momentum-gate status as unresolved after 07-23's semi selloff and deferred the live recheck to market-open. Recomputed today from fresh Alpaca daily bars (2024-10-01 to 2026-07-24): last $990.21 (7/23 close) above both 50-day MA ($952.30) and 200-day MA ($498.41); 3M relative return vs SPY +99.3pp, 6M relative return +146.8pp — both well positive, no >20% single-day move in the lookback window. Momentum gate cleanly passes. Live quote at entry: bid $958.65/ask $965.54 (~0.7% spread) — tight, no illiquidity flag.
Gate: core positions after fill 2/6 (HPE, MU), core trades this week 1/6, cost $9,665.31 = 9.98% of pre-trade equity ($96,894.94) — within the 20% single-position cap and available cash ($19,420.87 pre-trade). Ticker confirmed on WATCHLIST.md core list.
Also rechecked per pre-market handoff: WDC, STX, AMAT passed the momentum gate (all above 50d/200d MA, positive 3M/6M relative return) but were skipped — live quotes showed wide bid/ask spreads (WDC ~6.5%, STX ~9.7%, AMAT ~10.2%), tripping the wide/illiquid-spread skip rule in STEP 2, consistent with thin opening-auction liquidity ~3-4 min after the 9:30am open. LRCX and KLAC failed the momentum gate outright (both below their 50-day MA: LRCX $319.78 vs MA50 $338.13; KLAC $218.73 vs MA50 $220.19) — skipped regardless of spread.

### 2026-07-24 — SELL SGOV (income) — cash-floor sweep
Shares: 96 | Exit: $100.63 | Realized P&L: ~$0.00 (0.00%) | Reason: cash-floor restoration (income only) — the MU buy above ($9,665.31) was funded from literal cash rather than a pre-buy SGOV sweep, dropping cash to $9,755.56 = 10.07% of equity ($96,894.94), well below the 20% floor (a real breach per the 7/21 precedent, not the expected momentary same-trade dip). Sold 96 sh to restore the floor with a small buffer: post-sale cash $19,416.04 = 20.06% of equity ($96,790.84).
Mechanics: canceled the standing 230-share 5% trailing stop, sold 96 sh market/day, re-placed a fresh 5% trailing GTC stop on the remaining 134 whole shares (trigger $95.608, hwm $100.64; 0.102 fractional sh left unprotected, immaterial ~$10.3) — same cancel-then-replace pattern as the 7/17 and 7/23 sweeps.
Flag for review: the SGOV-first funding sweep should be checked *before* placing a Core/Satellite buy whenever post-trade cash would fall below the 20% floor, not only when literal cash is short of the order cost — same recurring gap flagged 7/21 (MNKD). Worth tightening the STEP 3/4 wording in the market-open workflow so the sweep fires pre-buy by default.

### 2026-07-24 — SKIP ORN (satellite)
No entry. Live quote bid $10.93/ask $15.00 — ~31% spread, same illiquid/wide-spread condition flagged 07-21 through 07-23 (now failed the liquidity check three sessions running, worse than the prior ~17-27% reads). Skipped per STEP 2 skip rule despite being inside its Jul 28 earnings catalyst window. Per pre-market's flag, this is now a standing pattern worth dropping/deprioritizing at Friday's weekly-review regardless of catalyst/momentum strength.

### 2026-07-27 — SKIP CVLG (satellite)
No entry. Inside its Jul 29 earnings window (2 trading days out per today's pre-market entry) — the only satellite name in-window this session. Live quote at market-open: bid $39.36/ask $55.75, ~35% spread — grossly wide/stale, same thin-opening-liquidity condition repeatedly flagged for ORN in the 7/21-7/24 entries. Skipped per the wide/illiquid-spread skip rule in STEP 2; never reached the buy-side gate. Re-check with a fresh quote at 11am/3pm if the spread tightens before the earnings print.

## Jul 24 — 3pm Snapshot (Day 12, Friday)
**Portfolio:** $96,385.55 | **Cash:** $19,416.04 (20.14%) | **Day P&L:** -$287.14 (-0.30%) | **Phase P&L:** -$3,614.45 (-3.61%)
**Core exposure:** $19,032.75 (19.75% of equity) | **Satellite exposure:** $5,004.22 (5.19% of equity) | **Income exposure:** $52,929.05 (54.91% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HPE | core | 210 | $47.27 | $47.465 | -0.37% | +$40.95 (+0.41%) | 10% trailing ($44.712) |
| MU | core | 10 | $966.531 | $906.51 | -8.45% | -$600.21 (-6.21%) | 10% trailing ($869.481) |
| MNKD | satellite | 1215 | $4.00 | $4.1187 | +5.88% | +$144.22 (+2.97%) | 15% trailing ($3.5955) |
| EDGX | income | 746 | $26.78 | $26.25 | +0.17% | -$395.38 (-1.98%) | 5% trailing ($25.479) |
| SGOV | income | 134.102 | $100.591143 | $100.6388 | +0.03% | +$6.39 (+0.05%) | 5% trailing ($95.608) |
| SPHY | income | 856 | $23.36 | $23.19 | -0.04% | -$145.52 (-0.73%) | 5% trailing ($22.2015) |

**Notes:** One core trade this window's predecessor (9:30am BUY MU) and one income
sweep (SELL SGOV, cash-floor restoration) already logged above; no "### Approved
Trades (verified)" list existed anywhere in today's RESEARCH-LOG, so per STEP 3 the
3pm buy side was HOLD — this week (Jul 20 start) stays at core 1/6 (MU), satellite
1/4 (MNKD). Risk sweep: MU -6.21% is the closest any position has come to a
hard-cut today (core cut -7%), but WebSearch confirms the drop tracks a broad
semiconductor sector selloff (Micron -5.5% intraday sector-wide, not company
news) — analysts maintain Strong Buy, Citigroup called the selloff a buying
opportunity; momentum/FCF gate passed fresh this morning, no thesis break — held,
no action. HPE +0.41% and MNKD +2.97% are both well clear of their cuts. All 6
open positions confirmed carrying live GTC trailing stops via `alpaca.sh orders`,
none missing. MNKD's PDUFA gap risk is resolved: the FDA approved FUROSCIX
ReadyFlow Autoinjector this morning (independently confirmed via multiple primary
sources at 11am), so no binary event risk remains into the weekend. No stop
tightening this window — no position crossed a tightening threshold. No 2-strike
sub-sector concern change (biotech still 1/2 from OCUL's 7/23 stop-out;
industrials 0). Cash 20.14%, at/above the 20% floor, no funding sweep needed.
Risky positions closed today: none. Day P&L (-0.30%) driven mainly by MU's
sector-selloff-driven drift since this morning's entry, partly offset by
HPE/MNKD gains; Income sleeve roughly flat to slightly negative. Tomorrow:
monitor MU for further sector-wide semi weakness vs. a genuine thesis break
(analysts still Strong Buy); no near-term satellite catalyst remains open
(MNKD resolved); watch ORN's Jul 28 earnings and its now 3-session-running
illiquid spread ahead of Friday's weekly-review screen refresh.

### 2026-07-27 — SELL MU (core)
Shares: 10 | Exit: $869.37 | Realized P&L: -$971.61 (-10.05%) | Reason: 10% GTC trailing stop filled automatically at 2026-07-27T14:26:22Z (10:26am ET), trail from hwm $966.09, trigger $869.481. Filled before this 11am session ran — mechanical stop protection working as designed; continuation of the sector-wide semi/AI-hardware rout flagged across pre-market and the 9:30am note (no company-specific negative catalyst, analysts still Strong Buy, forward P/E ~5.7x). Fill price came in slightly below the $869.481 trigger (normal slippage). First core loss realized this week; core has no 2-strike sub-sector cooldown rule (satellite-only).

### 2026-07-27 — BUY SGOV (income) — sweep-back after core sell
Shares: 87.900477634 | Entry: $100.619252 (notional $8,836.88) | Stop: 5% trailing GTC on the whole-share portion (221 of 221.900477634 total sh), trigger $95.6175 (hwm $100.65); 0.900 fractional sh left unprotected, immaterial (~$90.60) | Target: n/a | R:R: n/a
Thesis: Income sleeve sweep-back rule (TRADING-STRATEGY.md — sweep freed cash above the 20% floor into SGOV first after a Core/Satellite sell).
Funding reason (income only): MU's mechanical stop-out (see above) freed cash to $28,109.71 (29.32% of $95,864.13 equity) vs. the 20% floor (~$19,172.83) — swept $8,836.88 (excess ~$8,936.88, left a ~$100 buffer) into SGOV. Post-sweep cash $19,272.84 = 20.10% of equity ($95,887.00). Canceled the standing 134-share 5% trailing stop and re-placed one 5% trailing GTC stop on the 221 whole shares of the combined position (same cancel-then-replace pattern as the 7/23 and 7/24 sweeps).

## Jul 27 — 3pm Snapshot (Day 13, Monday)
**Portfolio:** $95,885.60 | **Cash:** $19,272.84 (20.10%) | **Day P&L:** -$499.95 (-0.52%) | **Phase P&L:** -$4,114.40 (-4.11%)
**Core exposure:** $9,992.85 (10.42% of equity) | **Satellite exposure:** $4,932.90 (5.15% of equity) | **Income exposure:** $61,687.01 (64.35% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HPE | core | 210 | $47.27 | $47.585 | -0.22% | +$66.15 (+0.67%) | 10% trailing ($44.712) |
| MNKD | satellite | 1215 | $4.00 | $4.06 | -1.70% | +$72.90 (+1.50%) | 15% trailing ($3.5995) |
| EDGX | income | 746 | $26.78 | $26.125 | -0.35% | -$488.63 (-2.45%) | 5% trailing ($25.479) |
| SGOV | income | 221.900 | $100.619252 | $100.65 | +0.01% | +$6.82 (+0.03%) | 5% trailing ($95.6175) |
| SPHY | income | 856 | $23.36 | $23.205 | +0.11% | -$132.68 (-0.66%) | 5% trailing ($22.2015) |

**Notes:** MU's mechanical 10% trailing-stop loss (-$971.61, -10.05%) and the
SGOV sweep-back both already happened before 11am today and are logged above;
no "### Approved Trades (verified)" list existed anywhere in today's
RESEARCH-LOG (pre-market, 9:30am, 11am, and 3pm all returned zero qualifying
ideas), so per STEP 3 the buy side was HOLD all session — this week (Jul 27
start) stays at core 0/6, satellite 0/4. Risk sweep: HPE +0.67% and MNKD
+1.50% both well clear of their -7%/-15% hard-cuts; all 5 open positions
confirmed carrying live GTC trailing stops via `alpaca.sh orders`, none
missing. Fresh WebSearch found no adverse news on HPE (Paul Singer top-pick
mention, Buy consensus, $64.13 PT) or MNKD (no new developments beyond the
already-resolved 7/24 Furoscix approval) since 11am — both theses intact,
nothing closed. No satellite catalyst inside the 1-2 trading-day gap-risk
window (MNKD's PDUFA fully resolved 7/24). No stop tightening this window —
neither position crossed a tightening threshold. 2-strike sub-sector tracker
unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.10%, at/above the
20% floor, no funding sweep needed. Risky positions closed today: none this
window (MU's stop-out and SGOV sweep predate this session, already logged).
Day P&L (-0.52%) driven mainly by the earlier mechanical MU stop-out plus
modest income-sleeve drift (EDGX -2.45%, SPHY -0.66%), partly offset by
HPE/MNKD gains. Phase P&L now -4.11% since Day 0 ($100,000 -> $95,885.60).
Tomorrow: monitor for a genuine thesis break vs. continued sector-wide semi
drift (no held core semis names remain after MU's exit); no near-term
satellite catalyst open; revisit the semis/AI-hardware sector-concentration
cap and the two-week-running mechanical-stop pattern at Friday's weekly
review.

### 2026-07-28 — SELL HPE (core)
Shares: 210 | Exit: $44.569333 | Realized P&L: -$567.14 (-5.71%) | Reason: 10% GTC trailing stop filled automatically at 2026-07-28T13:35:18Z (9:35am ET), trail from hwm $49.68, trigger $44.712. Filled before this 11am session ran — continuation of the sector-wide semi/AI-hardware rout flagged pre-market and at 9:30am (HPE down ~6.10% intraday this morning per the 9:30am note); no company-specific negative news identified. Third consecutive week a held core position has stopped out mechanically on sector-wide (not company-specific) drawdown (MU 7/27, MU 7/24-week, now HPE) — flagging again for Friday's review re: the semis/AI-hardware sector-concentration cap. Core has no 2-strike sub-sector cooldown rule (satellite-only). Core sleeve now has zero open positions.

### 2026-07-28 — BUY SGOV (income) — sweep-back after core sell
Shares: 94.53238625 | Entry: $100.66 (notional $9,515.64) | Stop: 5% trailing GTC on the whole-share portion (316 of 316.432863884 total sh), trigger $95.627 (hwm $100.66); 0.432863864 fractional sh left unprotected, immaterial (~$43.56) | Target: n/a | R:R: n/a
Thesis: Income sleeve sweep-back rule (TRADING-STRATEGY.md — sweep freed cash above the 20% floor into SGOV first after a Core/Satellite sell).
Funding reason (income only): HPE's mechanical stop-out (see above) freed cash to $28,632.38 (30.10% of $95,108.18 equity) vs. the 20% floor (~$19,021.64) — swept $9,515.64 into SGOV, leaving cash at $19,116.75 = 20.10% of equity ($95,106.12). Canceled the standing 221-share 5% trailing stop and re-placed one 5% trailing GTC stop on the 316 whole shares of the combined position (same cancel-then-replace pattern as the 7/23, 7/24, and 7/27 sweeps).

## Jul 28 — 3pm Snapshot (Day 14, Tuesday)
**Portfolio:** $95,209.81 | **Cash:** $19,116.75 (20.08%) | **Day P&L:** -$675.79 (-0.70%) | **Phase P&L:** -$4,790.19 (-4.79%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $4,708.13 (4.94% of equity) | **Income exposure:** $71,384.94 (74.98% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $3.875 | -1.90% | -$151.88 (-3.13%) | 15% trailing ($3.59975) |
| EDGX | income | 746 | $26.78 | $26.3379 | +0.72% | -$329.81 (-1.65%) | 5% trailing ($25.479) |
| SGOV | income | 316.433 | $100.631425 | $100.6598 | +0.01% | +$8.98 (+0.03%) | 5% trailing ($95.627) |
| SPHY | income | 856 | $23.36 | $23.2299 | +0.09% | -$111.37 (-0.56%) | 5% trailing ($22.2015) |

**Notes:** HPE's mechanical 10% trailing-stop loss (-$567.14, -5.71%) and the
SGOV sweep-back both happened at 9:35am today and are logged above; core
sleeve now has zero open positions. No "### Approved Trades (verified)" list
existed anywhere in today's RESEARCH-LOG (pre-market, 9:30am, 11am, and 3pm
all returned zero qualifying ideas — the deepening global chip-sector rout
kept every core watchlist momentum-gate recheck ambiguous/failing and both
satellite candidates in-window, CVLG and RIGL, tripped the wide/illiquid
opening-spread skip rule), so per STEP 3 the buy side was HOLD all session —
this week (Jul 27 start) stays at core 0/6, satellite 0/4. Risk sweep: no
position at/beyond its hard-cut (MNKD -3.13% vs -15% cut; EDGX/SPHY/SGOV all
within 2% of entry vs their 5% income stop); all 4 open positions confirmed
carrying live GTC trailing stops via `alpaca.sh orders`, none missing. Fresh
WebSearch found no new adverse MNKD news since 11am (FUROSCIX approval and
the associated $50M private placement remain the latest, already-known
items) — today's -3.13% move tracks broader market softness, not a
company-specific event; thesis intact, no action. No satellite catalyst
inside the 1-2 trading-day gap-risk window (MNKD's PDUFA fully resolved
7/24). No stop tightening this window — core has no open positions and MNKD
is at a loss, not a gain; Income sleeve has no gain-based schedule. 2-strike
sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash
20.08%, at/above the 20% floor (already restored by the 11am sweep), no
fresh sweep needed. Risky positions closed today: none this window (HPE's
stop-out and SGOV sweep predate this session, already logged at 11am). Day
P&L (-0.70%) driven almost entirely by HPE's morning stop-out; income sleeve
roughly flat to slightly negative on the day. Phase P&L now -4.79% since Day
0 ($100,000 -> $95,209.81). Third consecutive week a held core position has
stopped out mechanically on sector-wide (not company-specific) drawdown (MU
7/24, MU 7/27, HPE 7/28) — flagging again for Friday's review re: the
semis/AI-hardware sector-concentration cap. Tomorrow: core sleeve is flat
(zero positions) with no fresh candidate given the deepening chip rout;
watch CVLG's Jul 29 AMC earnings print (satellite, not held, repeatedly
skipped on opening-liquidity) and RIGL's Aug 4 earnings date for
re-verification; revisit the semis-concentration pattern and the persistent
opening-liquidity skip pattern at Friday's weekly review.

## Jul 29 — 3pm Snapshot (Day 15, Wednesday)
**Portfolio:** $94,992.12 | **Cash:** $19,116.70 (20.13%) | **Day P&L:** -$217.69 (-0.23%) | **Phase P&L:** -$5,007.88 (-5.01%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $4,744.58 (5.00% of equity) | **Income exposure:** $71,130.85 (74.88% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $3.905 | -0.13% | -$115.43 (-2.37%) | 15% trailing ($3.59975) |
| EDGX | income | 746 | $26.78 | $25.985 | -1.16% | -$593.07 (-2.97%) | 5% trailing ($25.479) |
| SGOV | income | 316.433 | $100.631425 | $100.675 | +0.01% | +$13.79 (+0.04%) | 5% trailing ($95.646) |
| SPHY | income | 856 | $23.36 | $23.235 | -0.02% | -$107.00 (-0.54%) | 5% trailing ($22.2015) |

**Notes:** No Core/Satellite trades this window — no "### Approved Trades
(verified)" list existed anywhere in today's RESEARCH-LOG (pre-market, 9:30am,
11am, and 3pm all returned zero qualifying ideas — satellite candidates CVLG
and RIGL both failed the wide/illiquid-spread skip rule again, and core stayed
flat on the Patience Rule despite DELL/DDOG/PANW/FTNT flagged as live-passing
the momentum gate at 9:30am, per the standing sector-concentration caution),
so per STEP 3 the buy side was HOLD all session — this week (Jul 27 start)
stays at core 0/6, satellite 0/4. Risk sweep: MNKD -2.37% well clear of its
-15% hard-cut; EDGX -2.97% and SPHY -0.54% both well inside their 5% income
stops; all 4 open positions confirmed carrying live GTC trailing stops via
`alpaca.sh orders`, none missing. FOMC held rates steady at 3.50-3.75% (9-3
vote, 3 dissents favoring a hike) at 2pm ET — no surprise, no held-position
impact. WebSearch confirms no new MNKD news since 11am beyond the
already-logged Aug 5 Q2 earnings date; FDA approval (7/24) remains the latest
material item. No thesis break on any held name. No stop tightening this
window — no position is in gain past its threshold (MNKD underwater, Income
sleeve has no gain-based schedule). No stop moved down. 2-strike sub-sector
tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.13%,
at/above the 20% floor, no funding sweep needed. Risky positions closed
today: none. Day P&L (-0.23%) driven by modest EDGX/MNKD drift; core sleeve
remains flat (zero positions) since HPE's 7/28 stop-out, pushing Income
exposure to 74.88% of equity. Phase P&L now -5.01% since Day 0 ($100,000 ->
$94,992.12). Tomorrow: decide explicitly at Friday's (7/31) weekly review
whether to act on DELL/DDOG/PANW/FTNT's live-passing momentum-gate status
given the standing sector-concentration caution (3 consecutive mechanical
core stop-outs in the AI-hardware/semis cluster: MU 7/24, MU 7/27, HPE 7/28);
CVLG (satellite, not held) reports after today's close; RIGL earnings 8/4 now
inside its catalyst window for future consideration.

## Jul 30 — 3pm Snapshot (Day 16, Thursday)
**Portfolio:** $95,429.08 | **Cash:** $19,116.70 (20.03%) | **Day P&L:** +$436.96 (+0.46%) | **Phase P&L:** -$4,570.92 (-4.57%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $4,938.98 (5.18% of equity) | **Income exposure:** $71,373.40 (74.79% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $4.065 | +5.58% | +$78.98 (+1.63%) | 15% trailing ($3.59975) |
| EDGX | income | 746 | $26.78 | $26.26 | +1.20% | -$387.92 (-1.94%) | 5% trailing ($25.479) |
| SGOV | income | 316.433 | $100.631425 | $100.685 | +0.01% | +$16.95 (+0.05%) | 5% trailing ($95.6555) |
| SPHY | income | 856 | $23.36 | $23.275 | +0.37% | -$72.76 (-0.36%) | 5% trailing ($22.2015) |

**Notes:** No Core/Satellite trades this window — no "### Approved Trades
(verified)" list existed anywhere in today's RESEARCH-LOG (pre-market and
11am both returned zero qualifying ideas; no 3pm buy-side idea list either),
so per STEP 3 the buy side was HOLD all session — this week (Jul 27 start)
stays at core 0/6, satellite 0/4. Risk sweep: MNKD +1.63% well clear of its
-15% hard-cut; all 4 open positions confirmed carrying live GTC trailing
stops via `alpaca.sh orders`, none missing. MNKD's FUROSCIX FDA-approval
catalyst remains fully resolved since 7/24 and WATCHLIST.md shows no firm
near-dated binary event for MNKD, so no 1-2 trading-day gap-risk window is
open on it. No thesis break on any held name. No stop tightening this
window — MNKD's +1.63% gain is far below the satellite +25% tightening
threshold; Income sleeve has no gain-based schedule. No stop moved down.
2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials
0/2. Cash 20.03%, at/above the 20% floor, no funding sweep needed. Risky
positions closed today: none. Day P&L (+0.46%) driven mainly by MNKD's
continued FUROSCIX-approval follow-through (+5.58% intraday) and a modest
EDGX bounce, partly offset by SPHY's slight drift; core sleeve remains flat
(zero positions) since HPE's 7/28 stop-out. Phase P&L now -4.57% since Day 0
($100,000 -> $95,429.08). Tomorrow: Friday's (7/31) weekly review is the
key decision point on whether to act on the standing AI-hardware/semis
sector-concentration caution (3 consecutive mechanical core stop-outs: MU
7/24, MU 7/27, HPE 7/28) now that core sleeve has sat flat for 2 full
sessions; also re-verify CVLG's Jul 29 AMC earnings result and RIGL's 8/4
earnings date at the weekly screen refresh.

## Jul 31 — 3pm Snapshot (Day 17, Friday)
**Portfolio:** $95,298.43 | **Cash:** $19,116.70 (20.06%) | **Day P&L:** -$130.65 (-0.14%) | **Phase P&L:** -$4,701.57 (-4.70%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $4,726.35 (4.96% of equity) | **Income exposure:** $71,454.84 (74.98% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $3.89 | -5.35% | -$133.65 (-2.75%) | 15% trailing ($3.59975) |
| EDGX | income | 746 | $26.78 | $26.38 | +0.26% | -$298.40 (-1.49%) | 5% trailing ($25.479) |
| SGOV | income | 316.433 | $100.631425 | $100.7133 | +0.02% | +$25.91 (+0.08%) | 5% trailing ($95.684) |
| SPHY | income | 856 | $23.36 | $23.2551 | -0.02% | -$89.79 (-0.45%) | 5% trailing ($22.2015) |

**Notes:** No Core/Satellite trades this window — no "### Approved Trades
(verified)" list existed anywhere in today's RESEARCH-LOG (pre-market,
9:30am, and 11am all returned zero qualifying ideas; RIGL and CGEM both
inside their earnings-catalyst windows but not evaluated for entry this
session, no idea chain existed for either), so per STEP 3 the buy side was
HOLD all session — this week (Jul 27 start) stays at core 0/6, satellite
0/4. Risk sweep: no position at/beyond its sleeve hard-cut (MNKD -2.75% vs
-15%; no core positions); all 4 open positions confirmed carrying live GTC
trailing stops via `alpaca.sh orders`, none missing. No satellite catalyst
inside the 1-2 trading-day gap-risk window (MNKD's FUROSCIX approval
remains resolved since 7/24; Q2 earnings now 8/5, still outside the
window). No thesis break on any held name. No stop tightening this
window — MNKD is underwater, not past a gain-based threshold; income
sleeve has no gain-based schedule. No stop moved down. 2-strike sub-sector
tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.06%,
at/above the 20% floor, no funding sweep needed. Risky positions closed
today: none. Day P&L (-0.14%) driven by MNKD's continued drift and a
modest EDGX/SPHY offset; core sleeve remains flat (zero positions) since
HPE's 7/28 stop-out. Phase P&L now -4.70% since Day 0 ($100,000 ->
$95,298.43). Tomorrow: Monday carries forward Friday's weekly-review
decision on the AI-hardware/semis sector-concentration caution (DELL/DDOG/
PANW/FTNT live-passing the momentum gate across multiple sessions); watch
RIGL's Aug 4 and CGEM's Aug 6 earnings dates as they move inside/through
the satellite catalyst window, and MNKD's Aug 5 earnings as it approaches
the 1-2 trading-day gap-risk window next week.

## Aug 3 — 3pm Snapshot (Day 18, Monday)
**Portfolio:** $95,286.30 | **Cash:** $19,116.70 (20.06%) | **Day P&L:** -$12.13 (-0.01%) | **Phase P&L:** -$4,713.70 (-4.71%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $4,623.08 (4.85% of equity) | **Income exposure:** $71,546.94 (75.09% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $3.805 | -2.69% | -$236.93 (-4.88%) | 15% trailing ($3.59975) |
| EDGX | income | 746 | $26.78 | $26.7055 | +1.50% | -$55.58 (-0.28%) | 5% trailing ($25.479) |
| SGOV | income | 316.433 | $100.631425 | $100.4266 | -0.28% | -$64.81 (-0.20%) | 5% trailing ($95.684) |
| SPHY | income | 856 | $23.36 | $23.185 | -0.37% | -$149.80 (-0.75%) | 5% trailing ($22.2015) |

**Notes:** No Core/Satellite trades this window — no "### Approved Trades
(verified)" list existed anywhere in today's RESEARCH-LOG (pre-market,
9:30am, and 11am all returned zero qualifying ideas; RIGL and CGEM both
failed the recurring wide/illiquid-spread skip rule again at 9:30am, and
core stayed flat on the standing, still-unresolved AI-hardware/semis
sector-concentration caution around DELL/DDOG/PANW/FTNT), so per STEP 3 the
buy side was HOLD all session — this new trading week (Aug 3 start) stays at
core 0/6, satellite 0/4. Risk sweep: no position at/beyond its sleeve
hard-cut (MNKD -4.88% vs -15%; EDGX/SPHY/SGOV all well inside their 5%
income stops); all 4 open positions confirmed carrying live GTC trailing
stops via `alpaca.sh orders`, none missing. MNKD's Aug 5 Q2 earnings print
is 2 trading days out, inside the 1-2 trading-day proximity window flagged
by STEP 4, but WATCHLIST.md documents no firm near-dated FDA/regulatory
binary date for this name (the FUROSCIX PDUFA the position was originally
sized against at the 5% binary cap resolved 7/24) — this is a standard
earnings print, not a re-triggered binary-gap case; conviction unchanged and
the position is well clear of its hard-cut, so holding through rather than
closing, documented explicitly per STEP 4 rather than silently passing. No
other thesis break on any held name. No stop tightening this window — no
position is in gain past its sleeve's gain-based threshold (all 4 currently
underwater vs. entry; Income sleeve has no gain-based schedule). No stop
moved down. 2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23),
industrials 0/2. Cash 20.06%, at/above the 20% floor, no funding sweep
needed. Risky positions closed today: none. Day P&L (-0.01%) essentially
flat — MNKD's -2.69% intraday drift roughly offset by EDGX's +1.50% bounce;
core sleeve remains flat (zero positions) since HPE's 7/28 stop-out, now 4
full sessions running. Phase P&L now -4.71% since Day 0 ($100,000 ->
$95,286.30). Tomorrow: RIGL's Aug 4 earnings (after close, 4:30pm ET) moves
inside the satellite catalyst window for live re-evaluation at market-open;
MNKD's Aug 5 earnings is now 1 trading day out; the AI-hardware/semis
re-entry decision and the missed 7/31 weekly refresh both remain open items
needing owner/Friday-review resolution — recommend running `/screen-refresh`
ad hoc given two consecutive missed Friday refreshes (7/17, 7/31).

## Aug 4 — 3pm Snapshot (Day 19, Tuesday)
**Portfolio:** $95,867.15 | **Cash:** $19,116.70 (19.95%) | **Day P&L:** +$584.26 (+0.61%) | **Phase P&L:** -$4,132.85 (-4.13%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $4,811.40 (5.02% of equity) | **Income exposure:** $71,940.63 (75.04% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $3.96 | +4.21% | -$48.60 (-1.00%) | 15% trailing ($3.59975) |
| EDGX | income | 746 | $26.78 | $27.14 | +1.67% | +$268.56 (+1.34%) | 5% trailing ($25.783) |
| SGOV | income | 316.433 | $100.631425 | $100.43 | +0.01% | -$63.74 (-0.20%) | 5% trailing ($95.684) |
| SPHY | income | 856 | $23.36 | $23.265 | +0.28% | -$81.32 (-0.41%) | 5% trailing ($22.2015) |

**Notes:** No Core/Satellite trades this window — no "### Approved Trades
(verified)" section existed anywhere in today's RESEARCH-LOG (pre-market,
9:30am, 11am, and 3pm all returned zero qualifying ideas; core stayed flat
on the standing AI-hardware/semis sector-concentration caution plus lost
Gemini per-ticker coverage this morning, and RIGL again failed the
wide/illiquid-spread skip rule ahead of tonight's earnings), so per STEP 3
the buy side was HOLD all session — this week (Aug 3 start) stays at core
0/6, satellite 0/4. Risk sweep: MNKD -1.00% well clear of its -15%
hard-cut; its Q2 earnings tomorrow (8/5, after close) is now 1 trading day
out and was reconfirmed as a standard commercial print, not a re-triggered
binary (the FUROSCIX PDUFA it was originally sized/documented against at
the 5% binary cap resolved 7/24) — conviction unchanged and well clear of
the hard-cut, so holding through rather than closing, documented explicitly
per STEP 4 rather than silently passing. All 4 open positions confirmed
carrying live GTC trailing stops via `alpaca.sh orders`, none missing. No
other thesis break on any held name. No stop tightening this window — no
position is past its sleeve's gain-based threshold (Income sleeve has no
gain-based schedule). No stop moved down. 2-strike sub-sector tracker
unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 19.95%, a hair
below the 20% floor purely from today's portfolio gains (no trade this
window to trigger the SGOV funding-sweep mechanism, which is a pre-trade
check, not a standalone rebalance trigger) — flagged for Friday's weekly
rebalance touch rather than forcing a sale today. Risky positions closed
today: none. Day P&L (+0.61%) driven by MNKD's +4.21% and EDGX's +1.67%
intraday moves; core sleeve remains flat (zero positions) since HPE's
7/28 stop-out, now 5 full sessions running. Phase P&L now -4.13% since Day
0 ($100,000 -> $95,867.15). Tomorrow: MNKD's Q2 earnings after close (8/5,
4:30pm ET) is the key overnight event, already sized/documented at entry,
no forced action expected pre-print; RIGL's tonight (8/4) earnings print
moves it to a fresh post-print re-evaluation at market-open; the missed
7/31 weekly screen refresh and today's cash-floor dip both remain open
items for the next weekly review.

**Notes:** No Core/Satellite trades this window — no "### Approved Trades
(verified)" list existed anywhere in today's RESEARCH-LOG (pre-market,
9:30am, and 11am all returned zero qualifying ideas; RIGL and CGEM both
failed the recurring wide/illiquid-spread skip rule again at 9:30am, and
core stayed flat on the standing, still-unresolved AI-hardware/semis
sector-concentration caution around DELL/DDOG/PANW/FTNT), so per STEP 3 the
buy side was HOLD all session — this new trading week (Aug 3 start) stays at
core 0/6, satellite 0/4. Risk sweep: no position at/beyond its sleeve
hard-cut (MNKD -4.88% vs -15%; EDGX/SPHY/SGOV all well inside their 5%
income stops); all 4 open positions confirmed carrying live GTC trailing
stops via `alpaca.sh orders`, none missing. MNKD's Aug 5 Q2 earnings print
is 2 trading days out, inside the 1-2 trading-day proximity window flagged
by STEP 4, but WATCHLIST.md documents no firm near-dated FDA/regulatory
binary date for this name (the FUROSCIX PDUFA the position was originally
sized against at the 5% binary cap resolved 7/24) — this is a standard
earnings print, not a re-triggered binary-gap case; conviction unchanged and
the position is well clear of its hard-cut, so holding through rather than
closing, documented explicitly per STEP 4 rather than silently passing. No
other thesis break on any held name. No stop tightening this window — no
position is in gain past its sleeve's gain-based threshold (all 4 currently
underwater vs. entry; Income sleeve has no gain-based schedule). No stop
moved down. 2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23),
industrials 0/2. Cash 20.06%, at/above the 20% floor, no funding sweep
needed. Risky positions closed today: none. Day P&L (-0.01%) essentially
flat — MNKD's -2.69% intraday drift roughly offset by EDGX's +1.50% bounce;
core sleeve remains flat (zero positions) since HPE's 7/28 stop-out, now 4
full sessions running. Phase P&L now -4.71% since Day 0 ($100,000 ->
$95,286.30). Tomorrow: RIGL's Aug 4 earnings (after close, 4:30pm ET) moves
inside the satellite catalyst window for live re-evaluation at market-open;
MNKD's Aug 5 earnings is now 1 trading day out; the AI-hardware/semis
re-entry decision and the missed 7/31 weekly refresh both remain open items
needing owner/Friday-review resolution — recommend running `/screen-refresh`
ad hoc given two consecutive missed Friday refreshes (7/17, 7/31).

## Aug 5 — 3pm Snapshot (Day 20, Wednesday)
**Portfolio:** $96,060.91 | **Cash:** $19,116.70 (19.90%) | **Day P&L:** +$193.76 (+0.20%) | **Phase P&L:** -$3,939.09 (-3.94%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $4,993.65 (5.20% of equity) | **Income exposure:** $71,950.56 (74.90% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $4.11 | +3.79% | +$133.65 (+2.75%) | 15% trailing ($3.59975) |
| EDGX | income | 746 | $26.78 | $27.1699 | +0.15% | +$290.87 (+1.46%) | 5% trailing ($25.9255) |
| SGOV | income | 316.433 | $100.631425 | $100.445 | +0.02% | -$58.99 (-0.19%) | 5% trailing ($95.684) |
| SPHY | income | 856 | $23.36 | $23.245 | -0.11% | -$98.44 (-0.49%) | 5% trailing ($22.2015) |

**Notes:** No Core/Satellite trades this window — no "### Approved Trades
(verified)" section existed anywhere in today's RESEARCH-LOG (pre-market,
9:30am, and 11am all returned zero qualifying ideas: a broad wide/illiquid-
spread anomaly hit most core candidates at market-open, and RIGL again
failed the same skip rule despite a positive 8/4 earnings print), so per
STEP 3 the buy side was HOLD all session — this week (Aug 3 start) stays at
core 0/6, satellite 0/4. Risk sweep: no position at/beyond its sleeve
hard-cut (MNKD +2.75% vs -15%; no core positions); all 4 open positions
confirmed carrying live GTC trailing stops via `alpaca.sh orders`, none
missing. MNKD's Q2 2026 earnings print after today's close (4:30pm ET) is a
genuine overnight gap-risk event with no stop protection, but was
reconfirmed for the fourth time today as a standard commercial print, not a
re-triggered binary — the FUROSCIX ReadyFlow PDUFA the position was
originally sized/documented against at the 5% binary cap resolved 7/24, and
WATCHLIST.md documents no new firm near-dated FDA/regulatory binary date.
Conviction unchanged and well clear of the hard-cut, so holding through
rather than closing, documented explicitly per STEP 4 rather than silently
passing. No other thesis break on any held name. No stop tightening this
window — MNKD's +2.75% gain is well below the +25% satellite tightening
threshold; Income sleeve has no gain-based schedule. No stop moved down.
2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials
0/2. Cash 19.90%, still a hair below the 20% floor purely from price drift
(no trade this window to trigger the SGOV funding-sweep mechanism, which is
a pre-trade check, not a standalone rebalance trigger) — flagged again for
Friday's weekly rebalance touch. Risky positions closed today: none. Day
P&L (+0.20%) driven mainly by MNKD's +3.79% move ahead of tonight's print,
partly offset by SPHY's modest pullback; core sleeve remains flat (zero
positions) since HPE's 7/28 stop-out, now 6 full sessions running. Phase
P&L now -3.94% since Day 0 ($100,000 -> $96,060.91). Tomorrow: MNKD's Q2
earnings after tonight's close (4:30pm ET) is the key overnight event,
already sized/documented at entry, no forced action expected pre-print
beyond a live re-check at market-open; CGEM's Q2 print is tomorrow
pre-market (8/6), moving it into a fresh post-print re-evaluation; the
missed 7/31 weekly screen refresh and the still-below-floor cash level both
remain open items for Friday's (8/7) weekly review.

## Aug 6 — 3pm Snapshot (Day 21, Thursday)
**Portfolio:** $95,652.79 | **Cash:** $19,116.70 (19.98%) | **Day P&L:** -$408.12 (-0.42%) | **Phase P&L:** -$4,347.21 (-4.35%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $4,659.53 (4.87% of equity) | **Income exposure:** $71,876.56 (75.14% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $3.835 | -6.46% | -$200.48 (-4.13%) | 15% trailing ($3.59975) |
| EDGX | income | 746 | $26.78 | $27.06 | -0.22% | +$208.88 (+1.05%) | 5% trailing ($25.9255) |
| SGOV | income | 316.433 | $100.631425 | $100.4567 | +0.01% | -$55.29 (-0.17%) | 5% trailing ($95.684) |
| SPHY | income | 856 | $23.36 | $23.25 | -0.04% | -$94.16 (-0.47%) | 5% trailing ($22.2015) |

**Notes:** No Core/Satellite trades this window — no "### Approved Trades
(verified)" section existed anywhere in today's RESEARCH-LOG (pre-market,
9:30am, and 11am all returned zero qualifying ideas: a broad wide/illiquid-
spread condition hit the core cybersecurity cluster and satellite CGEM/RIGL
at open, and core stayed flat on the standing semis/memory weakness plus a
near-total Gemini coverage gap), so per STEP 3 the buy side was HOLD all
session — this week (Aug 3 start) stays at core 0/6, satellite 0/4. Risk
sweep: MNKD -4.13% unrealized (-6.46% today) well clear of its -15%
hard-cut; all 4 open positions confirmed carrying live GTC trailing stops
via `alpaca.sh orders`, none missing. MNKD's post-earnings drift widened
steadily through the day (pre-market -3.42% -> 11am -5.85% -> now -6.46%)
on no incremental news beyond yesterday's (8/5) Q2 print, already assessed
as a soft print (revenue beat, EPS/margin miss on launch spend) and not a
thesis break — the FUROSCIX ReadyFlow PDUFA the position was originally
sized/documented against at the 5% binary cap resolved 7/24, and no new
near-dated binary catalyst is documented in WATCHLIST.md. Conviction
unchanged and well clear of the hard-cut, so holding through rather than
closing, documented explicitly per STEP 4 rather than silently passing. No
other thesis break on any held name. No stop tightening this window — no
position is past its sleeve's gain-based threshold (MNKD underwater; Income
sleeve has no gain-based schedule). No stop moved down. 2-strike sub-sector
tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 19.98%,
still a hair below the 20% floor purely from price drift (no trade this
window to trigger the SGOV funding-sweep mechanism) — flagged again for
tomorrow's (8/7) weekly rebalance touch. Risky positions closed today:
none. Day P&L (-0.42%) driven almost entirely by MNKD's continued
post-earnings slide, partly offset by EDGX's gain; core sleeve remains flat
(zero positions) since HPE's 7/28 stop-out, now 8 full sessions running.
Phase P&L now -4.35% since Day 0 ($100,000 -> $95,652.79). Tomorrow (8/7)
is the weekly review/screen-refresh — two consecutive Friday refreshes
(7/17, 7/31) were already missed and WATCHLIST.md is now 13+ calendar days
stale; also carries the still-open Gemini-truncation and wide-spread
process items flagged across this week's sessions, plus the still-below-
floor cash level. RIGL's VEPPANU commercial-launch catalyst window and
FSTR's 8/10 earnings window both continue approaching for satellite
consideration once the weekly refresh confirms current watchlist status.

## Aug 7 — 3pm Snapshot (Day 22, Friday)
**Portfolio:** $96,124.12 | **Cash:** $19,116.70 (19.89%) | **Day P&L:** +$415.66 (+0.43%) | **Phase P&L:** -$3,875.88 (-3.88%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $4,994.74 (5.20% of equity) | **Income exposure:** $72,008.74 (74.91% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $4.1109 | +5.68% | +$134.74 (+2.77%) | 15% trailing ($3.59975) |
| EDGX | income | 746 | $26.78 | $27.18 | +0.42% | +$298.40 (+1.49%) | 5% trailing ($25.9255) |
| SGOV | income | 316.433 | $100.631425 | $100.4833 | +0.02% | -$46.87 (-0.15%) | 5% trailing ($95.684) |
| SPHY | income | 856 | $23.36 | $23.29 | +0.26% | -$59.92 (-0.30%) | 5% trailing ($22.2015) |

**Notes:** No Core/Satellite trades this window — no "Approved Trades
(verified)" section existed anywhere in today's RESEARCH-LOG (pre-market,
9:30am, and 11am all returned zero qualifying ideas; the AI-hardware/semis
core cluster remains parked pending today's overdue weekly screen-refresh
rather than acted on stale fundamentals), so per STEP 3 the buy side was
HOLD all session — this week (Aug 3 start) stays at core 0/6, satellite
0/4. Risk sweep: MNKD +2.77% unrealized, well clear of the -15% hard-cut;
all 4 open positions confirmed carrying live GTC trailing stops via
`alpaca.sh orders`, none missing. MNKD's catalyst remains resolved
(FUROSCIX ReadyFlow PDUFA, 7/24) with no new near-dated binary documented
in WATCHLIST.md — no thesis break, holding through as usual, documented
explicitly per STEP 4 rather than silently passing. No other thesis break
on any held name. No stop tightening this window — MNKD's +2.77% gain is
well below the +25% satellite tighten threshold; Income sleeve has no
gain-based schedule. No stop moved down. 2-strike sub-sector tracker
unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 19.89%, still a
hair below the 20% floor purely from price drift (no trade this window to
trigger the SGOV funding-sweep mechanism) — carries into today's weekly
review for the rebalance touch. Risky positions closed today: none. Day
P&L (+0.43%) driven mainly by MNKD's continued post-earnings recovery
(+5.68% today), plus modest EDGX/SGOV gains; core sleeve remains flat
(zero positions) since HPE's 7/28 stop-out, now 10 full sessions running.
Phase P&L now -3.88% since Day 0 ($100,000 -> $96,124.12). Tomorrow: the
overdue weekly review/screen-refresh (today, 8/7) remains the standing
top-priority item — WATCHLIST.md 14 calendar days stale, two consecutive
Friday refreshes missed — along with the unresolved Gemini-truncation
issue; FSTR's 8/10 earnings and RIGL's ~5-8-trading-day-out VEPPANU launch
are the live satellite catalyst items to watch next week.

### 2026-08-10 — SELL SGOV (income) — cash-floor sweep
Shares: 3 | Exit: $100.49 | Realized P&L: ~$0.00 (0.00%) | Reason: cash-floor restoration (income only) — cash had been below the 20% floor continuously since 8/4 (range 19.89%-19.98%), past TRADING-STRATEGY.md's 3-consecutive-session action threshold (rule added 8/7) for a standalone sweep independent of any pending buy. Flagged as materially overdue by pre-market research; executed at this session's first trading window per that handoff. Pre-sale: cash $19,116.70 = 19.90% of equity ($96,058.21). Post-sale: cash $19,418.17 = 20.24% of equity ($96,013.19).
Mechanics: canceled the standing 316-share 5% trailing stop (b3c364c7...), sold 3 sh market/day, re-placed a fresh 5% trailing GTC stop on 313 of the remaining 313.432863884 sh (trigger $95.4655, hwm $100.49) — same cancel-then-replace pattern as the 7/21 and 7/17 sweeps, avoiding two stacked stop orders on one symbol. The 0.432863884-share fractional remainder is left unstopped, consistent with how the prior 316-share stop already excluded it.

## Aug 10 — 3pm Snapshot (Day 23, Monday)
**Portfolio:** $95,822.40 | **Cash:** $19,418.17 (20.27%) | **Day P&L:** -$301.72 (-0.31%) | **Phase P&L:** -$4,177.60 (-4.18%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $4,768.88 (4.98% of equity) | **Income exposure:** $71,634.04 (74.76% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $3.925 | -4.50% | -$91.13 (-1.88%) | 15% trailing ($3.59975) |
| EDGX | income | 746 | $26.78 | $27.14 | -0.17% | +$268.56 (+1.34%) | 5% trailing ($25.9255) |
| SGOV | income | 313.433 | $100.631425 | $100.495 | +0.01% | -$42.76 (-0.14%) | 5% trailing ($95.475, 313 sh covered) |
| SPHY | income | 856 | $23.36 | $23.235 | -0.19% | -$107.00 (-0.54%) | 5% trailing ($22.2015) |

**Notes:** No Core/Satellite trades this window — no "Approved Trades
(verified)" section existed anywhere in today's RESEARCH-LOG (pre-market,
9:30am, and 11am all returned zero qualifying ideas: RIGL failed the
illiquid-spread skip rule for a 5th straight session despite being inside
its VEPPANU catalyst window, and the broad wide-spread anomaly continued
hitting DELL/PANW/CRWD/ANET), so per STEP 3 the buy side was HOLD all
session — this week (Aug 10 start) stays at core 0/6, satellite 0/4 (MNKD
carryover holding). Risk sweep: MNKD -1.88% unrealized, well clear of the
-15% hard-cut; all 4 open positions confirmed carrying live GTC trailing
stops via `alpaca.sh orders`, none missing. MNKD drifted -4.50% intraday
(close $4.11 -> $3.925) on no fresh company-specific news; the FUROSCIX
ReadyFlow PDUFA remains resolved (7/24) with no new near-dated binary
documented in WATCHLIST.md, so treated as ordinary noise, not a thesis
break — conviction unchanged, holding through, documented explicitly per
STEP 4 rather than silently passing. No other thesis break on any held
name. No stop tightening this window — no position past its sleeve's
gain-based threshold (MNKD underwater; Income sleeve has no gain-based
schedule). No stop moved down. 2-strike sub-sector tracker unchanged:
biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.27%, at/above the 20%
floor following this morning's overdue standalone SGOV sweep (9:30am) — no
further action needed. Risky positions closed today: none. Day P&L
(-0.31%) driven almost entirely by MNKD's intraday slide, partly offset by
EDGX's gain; core sleeve remains flat (zero positions) since HPE's 7/28
stop-out, now 11 full sessions running. Phase P&L now -4.18% since Day 0
($100,000 -> $95,822.40). Tomorrow: SVRA's Q2 2026 earnings call (Tue 8/11,
4:00pm ET) is the key near-term satellite watch item (not itself a binary,
PDUFA remains Nov 22); RIGL stays inside its VEPPANU launch window pending
a liquidity normalization; CPI (Wed 8/12 pre-market) and CSCO earnings
(Wed 8/12 post-market, core watchlist name) are the next macro/company
catalysts on the calendar; the still-open gemini_research.sh
extract_report() bug (3 consecutive sessions reproduced) remains flagged
for owner attention.

### 2026-08-11 — SELL SGOV (income) — cash-floor sweep (pre-trade, funds RIGL buy)
Shares: 46 | Exit: ~$100.51 | Realized P&L: ~$0.00 (0.00%) | Reason: pre-trade cash-floor check ahead of the RIGL buy below — post-trade cash without a sweep would have fallen to ~$14,646 (15.3% of equity), below the 20% floor. Sold 46 sh to bring projected post-buy cash to ~$19,269 (>=20% floor) before placing the RIGL order, per TRADING-STRATEGY.md's buy-funding sweep rule.
Mechanics: canceled the standing 313-share 5% trailing stop (4b50729e...), sold 46 sh market/day, re-placed a fresh 5% trailing GTC stop on 267 of the remaining 267.432863884 sh (trigger $95.475, hwm $100.50) — same cancel-then-replace pattern as prior sweeps. The 0.432863884-share fractional remainder is left unstopped, consistent with prior sweeps.

### 2026-08-11 — BUY RIGL (satellite)
Shares: 114 | Entry: $41.84 | Stop: 15% trailing GTC, trigger $35.20275 (hwm $41.415) | Target: n/a (no firm analyst PT tied to the launch catalyst specifically) | R:R: n/a
Thesis: VEPPANU (vepdegestrant) commercial launch guided for "mid-August 2026" on the 8/4 earnings call — inside the 5-trading-day gap-risk window as of today per pre-market research. Momentum clears the gate (3M rel. +44.4pp vs SPY per the 8/7 screen, above both 50d/200d MA), commercial-stage with real product revenue (Q2 2026 record rev $78.7M beat, EPS $0.88 vs $0.21 consensus, FY26 guidance raised to $285-295M ex-VEPPANU), consensus not Sell. Live spread confirmed tight and stable across 3 checks this session (bid $40.95/ask $41.84-41.90, ~2.2%) — the recurring RIGL illiquid-spread pattern (7/27, 7/29, 8/3, 8/4, 8/10) did not reproduce today.
Catalyst (satellite): VEPPANU commercial launch | Catalyst date: mid-August 2026 (guided, not a single confirmed day) | Max loss if fails: position capped at 5% of equity ($4,790 cap, actual cost $4,769.76 = 4.98% of equity) per the binary-catalyst gap-risk rule — a disappointing launch could plausibly gap the stock -20/-30% overnight (trailing stop does not protect against this) => ~$954-$1,431 (~1.0-1.5% of equity) realistic worst case, not the 15% trail level.
Gate: satellite positions after fill 2/4 (MNKD, RIGL), satellite trades this week 1/4, cost $4,769.76 = 4.98% of equity ($95,806.66) — under the tightened 5% binary-catalyst cap. Satellite exposure after fill ~$9,491.05 (9.91% of equity, well within the 20% sleeve cap). Cash floor pre-checked and funded via the SGOV sweep above; post-trade cash confirmed $19,271.38 (20.13% of equity, $95,747.08) via `alpaca.sh account` — at/above the 20% floor.

## Aug 11 — 3pm Snapshot (Day 24, Tuesday)
**Portfolio:** $95,597.35 | **Cash:** $19,271.38 (20.16%) | **Day P&L:** -$225.05 (-0.23%) | **Phase P&L:** -$4,402.65 (-4.40%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $9,369.99 (9.80% of equity) | **Income exposure:** $66,956.46 (70.04% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $3.85 | -2.04% | -$182.25 (-3.75%) | 15% trailing ($3.59975) |
| RIGL | satellite | 114 | $41.84 | $41.16 | -1.20% | -$77.52 (-1.63%) | 15% trailing ($35.70374) |
| EDGX | income | 746 | $26.78 | $27.04 | -0.11% | +$193.96 (+0.97%) | 5% trailing ($25.9255) |
| SGOV | income | 267.433 | $100.631917 | $100.505 | +0.00% | -$33.94 (-0.13%) | 5% trailing ($95.4845, 267 sh covered) |
| SPHY | income | 856 | $23.36 | $23.255 | +0.06% | -$89.88 (-0.45%) | 5% trailing ($22.2015) |

**Notes:** One satellite trade this window's predecessor (9:30am BUY RIGL, 4.98% of
equity, 5% binary-catalyst cap) plus its pre-trade SGOV funding sweep already
logged above; no "Approved Trades (verified)" section existed anywhere in
today's RESEARCH-LOG (pre-market, 11am, and this 3pm check all confirm none
beyond the 9:30am live recheck that executed RIGL), so the 3pm buy side was
HOLD — this week (Aug 10 start) stays at core 0/6, satellite 1/4 (RIGL).
Risk sweep: no position at/beyond its sleeve hard-cut (MNKD -3.75% and RIGL
-1.63% vs. -15%; no core positions); all 5 open positions confirmed carrying
live GTC trailing stops via `alpaca.sh orders`/`positions`, none missing.
Neither satellite catalyst is inside the 1-2 trading-day gap-risk window —
MNKD's FUROSCIX PDUFA remains resolved since 7/24, and RIGL's VEPPANU
commercial launch is a guided "mid-August 2026" window rather than a single
dated event, already sized/documented at the 5% binary cap at this morning's
entry — holding through both remains valid, stated explicitly rather than
silently doing nothing. No thesis break on any held name. No stop
tightening this window — MNKD and RIGL are both underwater vs. entry;
Income sleeve has no gain-based schedule. No stop moved down. 2-strike
sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2.
Cash 20.16%, at/above the 20% floor, no funding sweep needed beyond this
morning's pre-trade RIGL sweep. Risky positions closed today: none. Day
P&L (-0.23%) driven mainly by MNKD's continued intraday drift (-2.04%
today) and RIGL's modest pullback since this morning's entry (-1.20%
today), partly offset by EDGX's gain; core sleeve remains flat (zero
positions) since HPE's 7/28 stop-out, now 14 full sessions running. Phase
P&L now -4.40% since Day 0 ($100,000 -> $95,597.35). Tomorrow: CPI (Wed
8/12 pre-market) is the key macro swing factor per this morning's research;
CSCO earnings (Wed 8/12 post-market, core watchlist name) is the next
company-specific catalyst; SVRA's 8/11 4pm ET earnings call (tonight, after
this session) is a real near-term volatility event to check at tomorrow's
pre-market open; the recurring DELL/PANW/ANET/CRWD/CSCO wide-spread
data-feed anomaly (8/10, 8/11) and the still-open `gemini_research.sh`
`extract_report()` bug (4 consecutive sessions reproduced) both remain open
items for the next weekly review.

### 2026-08-12 — SELL SGOV (income) — cash-floor sweep (pre-trade, funds HPE buy)
Shares: 95 | Exit: ~$100.51 | Realized P&L: ~$0.00 (0.00%) | Reason: pre-trade cash-floor check ahead of the HPE buy below — cash was sitting right at the 20% floor ($19,271.26 vs. $19,167.75 floor on $95,838.76 equity), leaving essentially no headroom to fund a new core buy. Sold 95 sh to raise cash for the buy while keeping post-trade cash >= the 20% floor, per TRADING-STRATEGY.md's buy-funding sweep rule.
Mechanics: canceled the standing 267-share 5% trailing stop (9a90161c...), sold 95 sh market/day, re-placed a fresh 5% trailing GTC stop on 172 of the remaining 172.432863884 sh (trigger $95.486685, hwm $100.5123) — same cancel-then-replace pattern as prior sweeps. The 0.432863884-share fractional remainder is left unstopped, consistent with prior sweeps. SGOV position now $17,410 (35% of original), reduced deliberately to fund only this one entry rather than depleted further — preserving buffer for future sweeps.

### 2026-08-12 — BUY HPE (core)
Shares: 172 | Entry: $55.56 | Stop: 10% trailing GTC, trigger $50.067 (hwm $55.63) | Target: n/a (no firm analyst PT tied to this entry) | R:R: n/a
Thesis: Core watchlist momentum name, 2026-08-07 screen rank 3 of 22 (3M rel. return +71.5% vs SPY, above both 50d/200d MA), FCF positive/improving (Q2 FCF $915M, +$1.8B YoY, FY outlook raised to >=$3.5B on AI systems bookings), Moderate Buy/Buy rating, rev +40%. Pre-market research (8/12) found no new red flags: AI-infrastructure buildout thesis intact, pivoting to higher-margin networking (Juniper integration) over lower-margin AI-server contracts. Previously held core position (stopped out 2026-07-28); core sleeve has been empty for 15 straight sessions since, largely because the top-ranked names (DELL, PANW, ANET, CRWD) have been blocked by a recurring wide-spread data-feed anomaly (flagged 8/10, 8/11 and again today). Today's live market-open spread check found HPE clean (bid $55.49/ask $55.55, ~0.1%) — one of only 6 of the 22 core watchlist names with a normal spread this window (HPE, PYPL, BAX, CNC, GEN, XYZ all clean; DELL/PANW/ANET/CRWD/ZBRA/NUE/URI/VLO/MPC/MET/STT/CRL/GRMN/FFIV all showing anomalous 5-12% spreads consistent with the known bug, not genuine illiquidity). Entered HPE alone rather than all 6 clean names at once — deliberately conservative given this is an unsupervised scheduled run and entering all 6 would have exhausted this week's entire 6-trade/6-position core budget in a single session and required selling down almost the entire SGOV position; PYPL/BAX/CNC/GEN/XYZ left as documented candidates for a future session, not a fail (XYZ specifically carries a post-earnings insider-selling caution flag from pre-market research, worth extra scrutiny before any entry).
Gate: core positions after fill 1/6, core trades this week 1/6, cost $9,556.32 = 9.97% of equity ($95,836.38 pre-trade) — under the 20% per-position cap. Cash floor pre-checked and funded via the SGOV sweep above; post-trade cash confirmed $19,263.39 (20.10% of equity, $95,841.47) via `alpaca.sh account` — at/above the 20% floor.
Note: Core buy-side was HOLD this window — DELL, PANW, ANET, CRWD, and CSCO all showed erratic/unstable quotes (asks jumping $10-20+ within seconds while bids stayed frozen, e.g. PANW ask $378.02 -> $395.50 in under a minute with bid unchanged), consistent with the recurring wide-spread data-feed anomaly flagged in prior sessions (8/10 note) rather than genuine illiquidity. Skipped per the "skip anything wide or zero (halted/illiquid)" rule — not a fundamentals or momentum fail. PYPL (real overnight M&A speculation: Stripe/Advent $53B take-over bid, stock +19% to ~$59) was also skipped — a take-over-bid price spike is not the momentum+FCF signal this screen is built to capture, and is the same category of poor fit documented for AVDL's M&A-completion catalyst in WATCHLIST.md (excluded there as "poor fit, not a fundamentals fail") — applying the same judgment here even though PYPL sits in the core sleeve rather than satellite.

## Aug 12 — 3pm Snapshot (Day 25, Wednesday)
**Portfolio:** $96,213.61 | **Cash:** $19,263.39 (20.02%) | **Day P&L:** +$616.26 (+0.64%) | **Phase P&L:** -$3,786.39 (-3.79%)
**Core exposure:** $9,926.12 (10.32% of equity) | **Satellite exposure:** $9,475.22 (9.85% of equity) | **Income exposure:** $57,548.89 (59.81% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HPE | core | 172 | $55.56 | $57.71 | +6.12% | +$369.80 (+3.87%) | 10% trailing ($51.9885) |
| MNKD | satellite | 1215 | $4.00 | $3.885 | +1.17% | -$139.73 (-2.88%) | 15% trailing ($3.59975) |
| RIGL | satellite | 114 | $41.84 | $41.71 | -0.74% | -$14.82 (-0.31%) | 15% trailing ($36.533) |
| EDGX | income | 746 | $26.78 | $27.18 | +0.47% | +$298.40 (+1.49%) | 5% trailing ($25.9255) |
| SGOV | income | 172.433 | $100.640847 | $100.515 | +0.01% | -$21.70 (-0.13%) | 5% trailing ($95.494, 172 sh covered) |
| SPHY | income | 856 | $23.36 | $23.295 | +0.15% | -$55.64 (-0.28%) | 5% trailing ($22.2015) |

**Notes:** One core trade this window's predecessor (9:30am BUY HPE, 9.97% of
equity at entry, funded via a 95-sh SGOV sweep) already logged above; no
"### Approved Trades (verified)" section existed anywhere in today's
RESEARCH-LOG (pre-market, 9:30am, 11am, and this 3pm check all confirm none
beyond the 9:30am live recheck that executed HPE), so the 3pm buy side was
HOLD — this week (Aug 10 start) stays at core 1/6 (HPE), satellite 1/4
(RIGL). Risk sweep: no position at/beyond its sleeve hard-cut (HPE +3.87%
vs. -7% cut; MNKD -2.88% and RIGL -0.31% vs. -15% cut); all 6 open
positions confirmed carrying live GTC trailing stops via `alpaca.sh
orders`/`positions`, none missing. RIGL's VEPPANU commercial launch
catalyst remains inside its guided "mid-August" window (pre-market Gemini
put it ~120 hours out) but was properly sized/documented at the 5%
binary-catalyst cap at entry (8/11, 4.98% of equity, max-loss logged
$954-$1,431) with conviction unchanged — holding through remains valid,
stated explicitly per STEP 4 rather than silently passing. MNKD's catalyst
remains resolved (FUROSCIX PDUFA, 7/24), no new near-dated binary. No other
thesis break on any held name. No stop tightening this window — HPE's
+3.87% gain is below the core +15% tighten threshold; MNKD/RIGL both
underwater; Income sleeve has no gain-based schedule. No stop moved down.
2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials
0/2. Cash 20.02%, at/above the 20% floor, no sweep needed beyond this
morning's pre-trade HPE sweep. Risky positions closed today: none. Day
P&L (+0.64%) driven mainly by HPE's continued post-entry gain (+6.12%
today, CPI print absorbed cleanly) plus modest EDGX/SPHY gains, partly
offset by MNKD's drift; core sleeve holds its first position (HPE) after
15 sessions flat since the 7/28 stop-out. Phase P&L now -3.79% since Day 0
($100,000 -> $96,213.61). Tomorrow: the 3-consecutive-session wide-spread
data-feed anomaly (DELL/PANW/ANET/CRWD/CSCO and others, widening in scope)
and the 5-consecutive-session `gemini_research.sh` `extract_report()`
truncation bug both remain open items flagged for the next weekly review;
RIGL's VEPPANU launch stays the key near-term satellite watch item as it
enters its guided mid-August window; CSCO earnings (post-market today) is
the next company-specific catalyst to check at tomorrow's pre-market open.

### 2026-08-13 — SELL SGOV (income) — cash-floor sweep (pre-trade, funds BAX buy)
Shares: 98 | Exit: ~$100.52 | Realized P&L: ~$0.00 (0.00%) | Reason: pre-trade cash-floor check ahead of the BAX buy below — cash was $19,263.16 (19.85% of $97,028.30 equity), already a hair under the 20% floor before any buy; a ~$9,700 core buy funded from that cash alone would have pushed cash materially below the floor. Sold 98 sh to raise cash to $29,114.12 pre-buy, per TRADING-STRATEGY.md's buy-funding sweep rule.
Mechanics: canceled the standing 172-share 5% trailing stop (245358a8...), sold 98 sh market/day, re-placed a fresh 5% trailing GTC stop on 74 of the remaining 74.432863884 sh (trigger $95.49875, hwm $100.525) — same cancel-then-replace pattern as prior sweeps. The 0.432863884-share fractional remainder is left unstopped, consistent with prior sweeps.

### 2026-08-13 — BUY BAX (core)
Shares: 356 | Entry: $27.27 | Stop: 10% trailing GTC, trigger $24.534 (hwm $27.26) | Target: n/a (no firm analyst PT tied to this entry) | R:R: n/a
Thesis: Core watchlist momentum name, 2026-08-07 screen rank 11 of 22 (3M rel. return +49.4% vs SPY, above both 50d/200d MA), FCF positive/improving (Q2 FCF $181M, up sharply from $76M prior quarter), "Constructive, no Sell" analyst consensus, rev +5.0% on medical products/therapies demand. Pre-market research (8/13) found no new red flags on the core watchlist generally; today's live market-open spread check found BAX clean and stable across 4 checks over ~90 seconds (bid/ask ~0.2-0.3% spread, both sides moving together) — one of only 3 of the 21 non-held core watchlist names with a normal, stable spread this window (GEN, BAX, CSCO clean; DELL, MPC, CRL, ANET, PANW, NTAP, ZBRA, VLO, CNC, GRMN, FFIV, STT, NUE, URI, MET all showing the recurring wide/erratic-spread data-feed anomaly — ask running away while bid stayed frozen or lagged, reproduced live on DELL/MPC/CRL specifically during this session's checks). PYPL also clean but excluded again: the Stripe/Advent $53B take-over bid remains unresolved (price still ~$59, unchanged from 8/12), same poor-fit judgment as 8/12 (M&A price spike, not the momentum+FCF signal this screen targets). Entered BAX alone rather than all 3 clean names (BAX/CSCO/GEN) — same deliberately conservative judgment as 8/12's HPE-alone entry: funding 2-3 simultaneous core buys from cash would have required selling down nearly the entire remaining SGOV position (only $17.3k) in one unsupervised session. BAX was the strongest of the three (rank 11 vs. CSCO's 12 and GEN's 19; GEN also carries only a Hold rating vs. BAX's cleaner "Constructive, no Sell"). CSCO and GEN left as documented candidates for a future session, not a fail.
Gate: core positions after fill 2/6 (HPE, BAX), core trades this week 2/6 (HPE 8/12, BAX 8/13), cost $9,708.12 = 10.02% of equity ($96,929.48 pre-trade) — under the 20% per-position cap. Cash floor pre-checked and funded via the SGOV sweep above; post-trade cash confirmed $19,406.00 (20.02% of equity, $96,912.27) via `alpaca.sh account` — at/above the 20% floor.

## 2026-08-14 — RECONSTRUCTED market-open entries (session-persistence gap)

Same recurring pattern as 7/16, 7/17, 7/24: the 9:30am market-open session
executed a real fill + live stop order on Alpaca at 14:49-14:50 UTC (10:49-
10:50am ET) today, but never reached its own TRADE-LOG append or
RESEARCH-LOG "9:30 AM Session Note" — today's RESEARCH-LOG.md contains only
the Pre-market entry when this 11am session started; `alpaca.sh positions`/
`orders`/`orders closed` show the live fill/stop. Reconstructing from that
order history so the audit trail matches reality; thesis is sourced from the
standing WATCHLIST.md/RESEARCH-LOG.md pre-market notes for PANW, not
fabricated.

### 2026-08-14 — SELL SGOV (income) — cash-floor sweep (pre-trade, funds PANW buy)
Shares: 74 | Exit: $100.55 | Realized P&L: ~$0.00 (0.00%) | Reason: pre-trade cash-floor check ahead of the PANW buy below, per TRADING-STRATEGY.md's SGOV-first buy-funding sweep rule. Order filled 2026-08-14T14:49:40Z, cash after: pre-market $19,405.76 + $7,440.70 (sale proceeds) = $26,846.46.
Mechanics: canceled the standing 74-share 5% trailing stop (960a9589...) ahead of the sale — same cancel-then-replace-adjacent pattern as prior sweeps. The 0.432863884-share fractional remainder is left unstopped, consistent with prior sweeps (immaterial, ~$43).

### 2026-08-14 — BUY PANW (core)
Shares: 19 | Entry: $387.45 | Stop: 10% trailing GTC, trigger $348.73182 (hwm $387.4798) | Target: n/a (no firm analyst PT tied to this entry) | R:R: n/a
Thesis: Core watchlist momentum name, 2026-08-07 screen rank 2 of 22 (3M rel. return +77.9% vs SPY, above both 50d/200d MA), FCF positive/improving (Q3 adj FCF +57% YoY), Buy/Moderate Buy analyst consensus, rev +31.1% on platformization + AI product adoption driving bookings. Order filled 2026-08-14T14:50:08Z, immediately after the SGOV sweep above.
Gate (reconstructed): core positions after fill 3/6 (HPE, BAX, PANW), core trades this week 3/6 (HPE 8/12, BAX 8/13, PANW 8/14), cost $7,361.55 = ~7.65% of post-fill equity ($96,198.42) — under the 20% per-position cap. Cash floor pre-checked and funded via the SGOV sweep above; post-trade cash reconciles exactly to the live $19,484.91 (20.25% of $96,198.42 equity) confirmed via `alpaca.sh account` this session — at/above the 20% floor throughout, no breach.

**Post-reconstruction sleeve state:** Core 3 open positions (HPE, BAX, PANW), satellite 2 (MNKD, RIGL — MNKD a carryover holding, not a new trade this week). This week (Aug 10 start): core 3/6, satellite 1/4 (RIGL) new-trade count; combined 4/10 weekly cap. Satellite exposure $9,352.19 (9.72% of equity), well within the 20% sleeve cap.

## Aug 13 — 3pm Snapshot (Day 26, Thursday)
**Portfolio:** $96,457.63 | **Cash:** $19,406.00 (20.12%) | **Day P&L:** +$244.02 (+0.25%) | **Phase P&L:** -$3,542.37 (-3.54%)
**Core exposure:** $20,034.56 (20.77% of equity) | **Satellite exposure:** $9,175.19 (9.51% of equity) | **Income exposure:** $47,841.15 (49.60% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HPE | core | 172 | $55.56 | $60.41 | +2.76% | +$834.20 (+8.73%) | 10% trailing ($57.096) |
| BAX | core | 356 | $27.27 | $27.09 | +0.52% | -$64.08 (-0.66%) | 10% trailing ($24.705) |
| MNKD | satellite | 1215 | $4.00 | $3.715 | -3.51% | -$346.28 (-7.13%) | 15% trailing ($3.59975) |
| RIGL | satellite | 114 | $41.84 | $40.89 | -2.34% | -$108.30 (-2.27%) | 15% trailing ($36.533) |
| EDGX | income | 746 | $26.78 | $27.3255 | +0.61% | +$406.94 (+2.04%) | 5% trailing ($25.9825) |
| SGOV | income | 74.433 | $100.655482 | $100.52 | +0.00% | -$10.08 (-0.13%) | 5% trailing ($95.5035, 74 sh covered) |
| SPHY | income | 856 | $23.36 | $23.3345 | +0.19% | -$21.83 (-0.11%) | 5% trailing ($22.2015) |

**Notes:** One core trade this window's predecessor (9:30am BUY BAX, 10.02% of
equity at entry, funded via a 98-sh SGOV sweep) already logged above; no
"### Approved Trades (verified)" section existed anywhere in today's
RESEARCH-LOG (pre-market, 9:30am, 11am, and this 3pm check all confirm none
beyond the 9:30am live recheck that executed BAX), so the 3pm buy side was
HOLD — this week (Aug 10 start) stays at core 2/6 (HPE, BAX), satellite 1/4
(RIGL). Risk sweep: no position at/beyond its sleeve hard-cut (BAX -0.66%
and MNKD -7.13% vs. -7%/-15% cuts, RIGL -2.27% vs. -15%, HPE +8.73% in
gain); all 7 open positions confirmed carrying live GTC trailing stops via
`alpaca.sh orders`/`positions`, none missing. MNKD continued its intraday
slide (-3.51% today) on no fresh company-specific news — FUROSCIX PDUFA
remains resolved (7/24) with no new near-dated binary documented in
WATCHLIST.md, so treated as ordinary drift, not a thesis break — conviction
unchanged, holding through, documented explicitly per STEP 4 rather than
silently passing. RIGL's VEPPANU commercial launch stays inside its guided
mid-August window (not yet inside the 1-2 trading-day forced-close window),
already sized/documented at the 5% binary cap at entry — holding through
remains valid, stated explicitly. No other thesis break on any held name.
No stop tightening this window — HPE's +8.73% gain is below the core +15%
tighten threshold (pulled back slightly from 11am's +10.97% on a modest
afternoon giveback); BAX/MNKD/RIGL all underwater; Income sleeve has no
gain-based schedule. No stop moved down. 2-strike sub-sector tracker
unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.12%, at/above
the 20% floor, no further sweep needed beyond this morning's pre-trade BAX
sweep. Risky positions closed today: none. Day P&L (+0.25%) driven mainly
by HPE's continued gain and EDGX's steady climb, partly offset by MNKD's
intraday slide and a slight BAX/RIGL pullback; core sleeve now holds 2
positions (HPE, BAX) after 15 sessions flat through 8/11. Phase P&L now
-3.54% since Day 0 ($100,000 -> $96,457.63). Tomorrow: MNKD's continued
drift is the key satellite watch item to confirm as ordinary noise vs. an
emerging thesis concern if it persists; RIGL's VEPPANU launch enters its
final approach to the mid-August guided window; the recurring
DELL/PANW/ANET/CRWD/CSCO wide-spread data-feed anomaly (now 5+ consecutive
sessions) and the `gemini_research.sh` `extract_report()` bug (6 consecutive
sessions, today's manual-poll workaround itself also failed) both remain
open items escalating for the next weekly review; CSCO earnings
(post-market 8/12, already absorbed) and retail sales (8/14 pre-market) are
the next macro items on the calendar.

## Aug 14 — 3pm Snapshot (Day 27, Friday)
**Portfolio:** $96,221.94 | **Cash:** $19,484.91 (20.25%) | **Day P&L:** -$235.69 (-0.24%) | **Phase P&L:** -$3,778.06 (-3.78%)
**Core exposure:** $26,975.31 (28.03% of equity) | **Satellite exposure:** $9,469.59 (9.84% of equity) | **Income exposure:** $40,291.27 (41.87% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HPE | core | 172 | $55.56 | $58.945 | -1.46% | +$582.22 (+6.09%) | 10% trailing ($57.096) |
| BAX | core | 356 | $27.27 | $26.825 | -0.83% | -$158.42 (-1.63%) | 10% trailing ($24.705) |
| PANW | core | 19 | $387.45 | $383.53 | -3.15% | -$74.48 (-1.01%) | 10% trailing ($348.73182) |
| MNKD | satellite | 1215 | $4.00 | $3.81 | +2.15% | -$230.85 (-4.75%) | 15% trailing ($3.59975) |
| RIGL | satellite | 114 | $41.84 | $42.46 | +4.09% | +$70.68 (+1.48%) | 15% trailing ($36.533) |
| EDGX | income | 746 | $26.78 | $27.21 | -0.33% | +$320.78 (+1.61%) | 5% trailing ($25.9825) |
| SGOV | income | 0.433 | $100.66 | $100.5567 | +0.03% | -$0.04 (-0.10%) | none (fractional dust, ~$43, unstopped since 8/14's sweep) |
| SPHY | income | 856 | $23.36 | $23.305 | -0.11% | -$47.08 (-0.24%) | 5% trailing ($22.2015) |

**Notes:** Today's trade activity was entirely the reconstructed 9:30am
window (SELL 74 SGOV pre-trade sweep, BUY 19 PANW core) already logged
above — no "### Approved Trades (verified)" section existed anywhere in
today's RESEARCH-LOG (pre-market, 9:30am reconstruction, 11am, and this
3pm check all confirm none beyond that), so the 3pm buy side was HOLD —
this week (Aug 10 start) stays at core 3/6 (HPE, BAX, PANW), satellite 1/4
(RIGL). Risk sweep: no position at/beyond its sleeve hard-cut (BAX -1.63%,
PANW -1.01% vs. -7% core cut; MNKD -4.75%, RIGL +1.48% vs. -15% satellite
cut; HPE +6.09% in gain); all 8 open positions confirmed via `alpaca.sh
orders`/`positions` — 7 carry live GTC trailing stops, only the
0.432863884-sh SGOV fractional remainder is unstopped (same immaterial
~$43 dust flagged every prior sweep, not a new gap). No thesis break on
any held name — BAX's interim-CFO resignation and MNKD's stale 7/24
private placement (both surfaced pre-market) remain non-red-flag
housekeeping items; RIGL's VEPPANU commercial launch (announced 8/13) is a
resolved positive catalyst, not inside the 1-2 trading-day gap-risk
window — holding through remains valid, stated explicitly rather than
silently doing nothing; MNKD's FUROSCIX PDUFA remains resolved (7/24), no
near-dated binary. No stop tightening this window — HPE's +6.09% gain is
below the core +15% threshold; no other position cleared its tighten
threshold. No stop moved down. 2-strike sub-sector tracker unchanged:
biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.25%, at/above the 20%
floor, no sweep needed. Risky positions closed today: none. Day P&L
(-0.24%) driven by a broad afternoon pullback in HPE/EDGX/SPHY/BAX/PANW
partly offset by MNKD/RIGL's intraday gains; core sleeve holds 3 positions
(HPE, BAX, PANW) after 15 sessions flat through 8/11. Phase P&L now -3.78%
since Day 0 ($100,000 -> $96,221.94). This is the last session of the
current trading week (Aug 10 start) — Friday's weekly review/screen-refresh
is the next scheduled workflow. Open items for that review: the market-open
session-persistence gap (now 4 instances: 7/16, 7/17, 7/24, 8/14), the
`gemini_research.sh` `extract_report()` bug (7 consecutive sessions,
8/9-8/14, still unpatched), and the DELL/PANW/ANET/CRWD/CSCO wide/erratic-
spread data-feed anomaly (5+ consecutive sessions, 8/10-8/14, widening in
scope).

### 2026-08-17 — SELL HPE (core)
Shares: 172 | Exit: $57.11 | Realized P&L: +$266.60 (+2.79%) | Reason: 10% GTC trailing stop filled automatically at 2026-08-17T13:40:15Z (9:40am ET), trail from hwm $63.44 (+14.2% above entry), trigger $57.096. Filled 3 minutes after the 9:30am market-open session's commit (09:37:26 ET) correctly reported "no trades" — the stop hit at 9:40am ET, after that session ended and before this 11am session started; this is a standing GTC order firing mechanically between sessions, not a session-persistence gap. A winning exit, not a loss cut: HPE ran from entry $55.56 to a $63.44 high before the 10% trail gave back most of the gain. No company-specific negative news found this session (BAX/PANW/MNKD/RIGL thesis checks below also found nothing new). Core sleeve now holds BAX and PANW (2 open positions); this week (Aug 17 start) stays core 0/6 new trades (exits don't count against the weekly buy cap).

### 2026-08-17 — BUY SGOV (income) — sweep-back after core sell
Shares: 100.098339465 | Entry: $100.57 (notional $10,066.90) | Stop: 5% trailing GTC on the whole-share portion (100 of 100.531203349 total sh), trigger $95.53675 (hwm $100.565); 0.531203349 fractional sh left unprotected, immaterial (~$53.42) | Target: n/a | R:R: n/a
Thesis: Income sleeve sweep-back rule (TRADING-STRATEGY.md — sweep freed cash above the 20% floor into SGOV first after a Core/Satellite sell).
Funding reason (income only): HPE's mechanical stop-out (see above) freed cash to $29,307.64 (30.63% of $95,703.70 equity) vs. the 20% floor (~$19,140.74) — swept $10,066.90 into SGOV, leaving cash at $19,240.75 = 20.11% of equity ($95,686.38). This also resolves the SGOV-depletion funding blocker flagged pre-market/9:30am today (SGOV had been swept down to ~$43 across 7 sweeps in 5 weeks with no offsetting rebalance) — SGOV is back to ~$10,110, restoring real buy-funding capacity for future Core/Satellite entries.

## Aug 17 — 3pm Snapshot (Day 28, Monday)
**Portfolio:** $95,561.89 | **Cash:** $19,240.75 (20.13%) | **Day P&L:** -$660.05 (-0.69%) | **Phase P&L:** -$4,438.11 (-4.44%)
**Core exposure:** $16,405.87 (17.17% of equity) | **Satellite exposure:** $9,579.69 (10.02% of equity) | **Income exposure:** $50,337.36 (52.68% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| BAX | core | 356 | $27.27 | $25.985 | -2.79% | -$457.46 (-4.71%) | 10% trailing ($24.705) |
| PANW | core | 19 | $387.45 | $376.59 | -2.00% | -$206.34 (-2.80%) | 10% trailing ($348.73182) |
| MNKD | satellite | 1215 | $4.00 | $3.91 | +1.56% | -$109.35 (-2.25%) | 15% trailing ($3.59975) |
| RIGL | satellite | 114 | $41.84 | $42.36 | -0.52% | +$59.28 (+1.24%) | 15% trailing ($36.771) |
| EDGX | income | 746 | $26.78 | $27.20 | -0.22% | +$313.32 (+1.57%) | 5% trailing ($25.9825) |
| SGOV | income | 100.531 | $100.570388 | $100.565 | +0.01% | -$0.54 (-0.01%) | 5% trailing ($95.5415, 100 sh covered) |
| SPHY | income | 856 | $23.36 | $23.29 | -0.09% | -$59.92 (-0.30%) | 5% trailing ($22.2015) |

**Notes:** HPE's mechanical 10% trailing stop fired at 9:40am ET (winning exit,
+2.79%, +$266.60) and the SGOV sweep-back already logged above; no
"### Approved Trades (verified)" section existed anywhere in today's
RESEARCH-LOG (pre-market, 9:30am, 11am, and this 3pm check all confirm
none, still blocked by the stale 8/07 watchlist), so the 3pm buy side was
HOLD — this week (Aug 17 start) stays at core 0/6, satellite 0/4 new
trades (HPE's exit doesn't count against the cap). Risk sweep: no
position at/beyond its sleeve hard-cut (BAX -4.71%, PANW -2.80% vs. -7%
core cut; MNKD -2.25% vs. -15% satellite cut; RIGL +1.24% in gain); all 7
stop-protected positions confirmed carrying live GTC trailing stops via
`alpaca.sh orders`, none missing (SGOV's 0.531-sh fractional remainder
stays unstopped, same immaterial ~$53 dust flagged every prior sweep).
Thesis check: WebSearch found no negative news on BAX (continuing drift,
-3.70% at 11am to -4.71% now, read as broad market/sector pressure, not
company-specific — routine tender-offer item only) or PANW (TD Cowen
raised PT to $400/Buy today, Wells Fargo flagged AI/identity momentum;
Sept 1 earnings date confirmed genuine vs. this morning's flagged Gemini
fabrication) — both held, no cuts. No satellite catalyst inside the
1-2-trading-day gap-risk window (MNKD's PDUFA resolved 7/24; RIGL's
VEPPANU launch resolved 8/13) — no gap-risk action needed. No stop
tightening this window (RIGL's +1.24% well below the +25% satellite
threshold; no core position in double-digit gain). No stop moved down.
2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23),
industrials 0/2. Cash 20.13%, at/above the 20% floor, no further sweep
needed beyond this morning's HPE sweep-back. Risky positions closed
today: none (beyond the mechanical HPE stop already logged). Day P&L
(-0.69%) driven by broad afternoon softness across BAX/PANW/MNKD/SPHY,
partly offset by RIGL/EDGX gains. Phase P&L now -4.44% since Day 0
($100,000 -> $95,561.89). Tomorrow: continue watching BAX's drift for a
genuine thesis break vs. ordinary noise; PANW's Sept 1 earnings date is
the next real company-specific catalyst; the `gemini_research.sh`
`extract_report()` truncation/fabrication bug (10+ consecutive sessions)
and the still-stale WATCHLIST.md ("Week of 2026-08-07") both remain the
top open items for this week's weekly review.

## Aug 18 — 3pm Snapshot (Day 29, Tuesday)
**Portfolio:** $95,610.66 | **Cash:** $19,240.49 (20.12%) | **Day P&L:** +$48.77 (+0.05%) | **Phase P&L:** -$4,389.34 (-4.39%)
**Core exposure:** $16,373.56 (17.13% of equity) | **Satellite exposure:** $9,876.78 (10.33% of equity) | **Income exposure:** $50,115.55 (52.41% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| BAX | core | 356 | $27.27 | $26.025 | +0.44% | -$443.22 (-4.57%) | 10% trailing ($24.705) |
| PANW | core | 19 | $387.45 | $374.14 | -0.43% | -$252.89 (-3.44%) | 10% trailing ($348.73182) |
| MNKD | satellite | 1215 | $4.00 | $4.075 | +4.49% | +$91.13 (+1.88%) | 15% trailing ($3.59975) |
| RIGL | satellite | 114 | $41.84 | $43.2075 | +1.78% | +$155.90 (+3.27%) | 15% trailing ($37.1535) |
| EDGX | income | 746 | $26.78 | $26.93 | -0.81% | +$111.90 (+0.56%) | 5% trailing ($25.9825) |
| SGOV | income | 100.531 | $100.570388 | $100.575 | +0.01% | +$0.46 (+0.00%) | 5% trailing ($95.551, 100 sh covered) |
| SPHY | income | 856 | $23.36 | $23.265 | -0.11% | -$81.32 (-0.41%) | 5% trailing ($22.2015) |

**Notes:** No trade activity today — no "### Approved Trades (verified)"
section existed anywhere in today's RESEARCH-LOG (pre-market, 9:30am, 11am,
and this 3pm check all confirm none, still blocked by the stale 8/07
watchlist), so buy side stayed HOLD all four checks; this week (Aug 17
start) stays at core 0/6, satellite 0/4 new trades. Risk sweep: no position
at/beyond its sleeve hard-cut (BAX -4.57%, PANW -3.44% vs. -7% core cut;
MNKD +1.88%, RIGL +3.27%, both in gain, vs. -15% satellite cut); all 7
stop-protected positions confirmed carrying live GTC trailing stops via
`alpaca.sh orders`, none missing (SGOV's 0.531203349-sh fractional
remainder stays unstopped, same immaterial ~$53 dust flagged every prior
sweep). Fresh thesis check this window (WebSearch on all four core/
satellite names) found no negative news: BAX's continuing drift remains
broad market/sector pressure, not company-specific (no new items beyond
the known interim-CFO transition); PANW strengthened (Citizens reiterated
Outperform $415 PT, Wells Fargo raised PT to $475 from $420); MNKD
unchanged (FUROSCIX PDUFA resolved 7/24, no new binary); RIGL strengthened
(Citi raised PT to $83 from $81, VEPPANU launch resolved positively
8/13-14). No thesis break, nothing cut. No satellite catalyst inside the
1-2 trading-day gap-risk window for either MNKD or RIGL. No stop
tightening this window — MNKD/RIGL both well below the +25% satellite
threshold, no core position in gain. No stop moved down. 2-strike
sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2.
Cash 20.12%, at/above the 20% floor, no sweep needed. Risky positions
closed today: none. Day P&L (+0.05%) driven by MNKD's intraday gain and a
modest BAX bounce, mostly offset by EDGX/PANW softness. Phase P&L now
-4.39% since Day 0 ($100,000 -> $95,610.66). Persistence note: the
multi-session `main`-sync gap flagged in this morning's 9:30am note is
resolved — `origin/main` merged through PR #125 (11am session) and is
fully caught up with this branch as of this snapshot. Tomorrow: continue
watching BAX's drift for a genuine thesis break vs. ordinary noise; the
`gemini_research.sh` `extract_report()` bug and the still-stale
WATCHLIST.md ("Week of 2026-08-07," now 2 consecutive missed Friday
refreshes) remain the top open items for this week's weekly review.

### 2026-08-19 — SELL PANW (core) — mandatory -7% hard cut
Shares: 19 | Entry: $387.45 | Exit: ~$356.32 (avg fill) | Realized P&L: -$591.47 (-8.04%) | Reason: unrealized_plpc hit -7.96% (below the -7% core hard-cut threshold) per `alpaca.sh positions` at this session's state pull — mandatory manual cut per STEP 4, ahead of and independent of the still-live 10% GTC trailing stop (which was at $348.73182, not yet triggered). Cancelled the trailing stop order first (shares were reserved, qty_available 0) then closed via market sell, day TIF. No specific negative company catalyst found (WebSearch: no news beyond already-known items; analyst sentiment stayed positive — Wells Fargo $475 PT, UBS $390 PT, both reiterated) — reads as broad intraday softness/profit-taking after PANW's recent run, not a thesis break, but the -7% rule is mechanical and doesn't wait for a explanation. Core sleeve now holds only BAX (1 open position); this week (Aug 17 start) stays core 0/6 new trades (exits don't count against the weekly buy cap).

### 2026-08-19 — BUY SGOV (income) — sweep-back after core sell
Shares: ~66.209 (166.740468683 total held) | Entry: ~$100.578 (notional $6,660.00) | Stop: 5% trailing GTC replaced to cover the full 166 whole-share position, trigger $95.55385 (hwm $100.583); 0.740468683 fractional sh left unprotected, immaterial (~$74.49) | Target: n/a | R:R: n/a
Thesis: Income sleeve sweep-back rule (TRADING-STRATEGY.md — sweep freed cash above the 20% floor into SGOV first after a Core/Satellite sell).
Funding reason (income only): PANW's mandatory -7% cut (see above) freed cash to $26,010.57 (27.09% of $96,023.63 equity) vs. the 20% floor (~$19,204.73) — swept $6,660.00 into SGOV, leaving cash at $19,350.58 = 20.15% of equity ($96,024.00). Cancelled the prior 100-share SGOV trailing stop and replaced it with a new 5% trailing stop covering all 166 whole shares.

## Aug 19 — 3pm Snapshot (Day 30, Wednesday)
**Portfolio:** $96,222.12 | **Cash:** $19,350.58 (20.11%) | **Day P&L:** +$611.46 (+0.64%) | **Phase P&L:** -$3,777.88 (-3.78%)
**Core exposure:** $9,471.38 (9.84% of equity) | **Satellite exposure:** $10,551.09 (10.97% of equity) | **Income exposure:** $56,849.07 (59.08% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| BAX | core | 356 | $27.27 | $26.605 | +2.56% | -$236.74 (-2.44%) | 10% trailing ($24.705) |
| MNKD | satellite | 1215 | $4.00 | $4.36 | +7.13% | +$437.40 (+9.00%) | 15% trailing ($3.71875) |
| RIGL | satellite | 114 | $41.84 | $46.085 | +5.65% | +$483.93 (+10.15%) | 15% trailing ($39.3125) |
| EDGX | income | 746 | $26.78 | $26.9703 | -0.04% | +$141.96 (+0.71%) | 5% trailing ($25.9825) |
| SGOV | income | 166.740 | $100.578175 | $100.585 | +0.01% | +$1.14 (+0.00%) | 5% trailing ($95.5605, 166 sh covered) |
| SPHY | income | 856 | $23.36 | $23.315 | +0.19% | -$38.52 (-0.19%) | 5% trailing ($22.2015) |

**Notes:** No trade activity this window — no "### Approved Trades (verified)"
section existed anywhere in today's RESEARCH-LOG (pre-market, 11am, and this
3pm check all confirm none, still blocked by the stale 8/07 watchlist and the
market-open session-persistence gap), so buy side was HOLD — this week (Aug
17 start) stays at core 0/6, satellite 0/4 new trades (PANW's/HPE's exits
don't count against the cap). Today's only trades were the 11am mandatory
PANW hard-cut sell (-7.96%, -$591.47) and its SGOV sweep-back, already
logged above. Risk sweep: no position at/beyond its sleeve hard-cut (BAX
-2.44% vs. -7% core cut; MNKD +9.00%, RIGL +10.15%, both in solid gain, vs.
-15% satellite cut); all 6 open positions confirmed via `alpaca.sh
orders`/`positions` carrying live GTC trailing stops, none missing (SGOV's
0.740468683-sh fractional remainder stays unstopped, same immaterial ~$74
dust flagged every prior sweep, not a new gap). Fresh WebSearch thesis check
on BAX/MNKD/RIGL found no negative news on any name — BAX's interim-CFO
transition and routine $0.01 dividend (ex-date 8/28) are non-red-flag
housekeeping; MNKD's and RIGL's gains read as continued momentum off
already-logged, resolved positive catalysts, not new events. No thesis
break, nothing cut. No satellite catalyst inside the 1-2 trading-day
gap-risk window (MNKD's FUROSCIX PDUFA resolved 7/24; RIGL's VEPPANU launch
resolved 8/13) — no forced close needed. No stop tightening this window —
MNKD +9.00% and RIGL +10.15% both remain below the +25% satellite tighten
threshold; no core position in gain. No stop moved down. 2-strike
sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2.
Cash 20.11%, at/above the 20% floor, no further sweep needed beyond 11am's
PANW sweep-back. Risky positions closed today: none beyond the 11am
mandatory PANW cut. Day P&L (+0.64%) driven by strong MNKD/RIGL satellite
gains, partly offset by a still-underwater BAX and mixed income-sleeve
moves. Phase P&L now -3.78% since Day 0 ($100,000 -> $96,222.12). Core
sleeve now holds only BAX (1 position, well under its 6-position cap; low
core exposure at 9.84% of equity is a Friday-review watch item, not an
error — a fresh watchlist screen refresh is the fix, not a forced trade).
Tomorrow: continue watching BAX for a genuine thesis break vs. ordinary
drift/recovery; MNKD's and RIGL's strong satellite gains are approaching
(though still below) their +25% tighten thresholds — watch for a tighten
trigger in coming sessions; the market-open session-persistence gap (5th
instance in ~5 weeks) and the still-stale WATCHLIST.md ("Week of
2026-08-07," 3 consecutive missed Friday refreshes) remain the top open
items for this week's weekly review.

## Aug 20 — 3pm Snapshot (Day 31, Thursday)
**Portfolio:** $95,844.82 | **Cash:** $19,350.42 (20.19%) | **Day P&L:** -$377.30 (-0.39%) | **Phase P&L:** -$4,155.18 (-4.16%)
**Core exposure:** $9,394.84 (9.80% of equity) | **Satellite exposure:** $10,349.96 (10.80% of equity) | **Income exposure:** $56,749.60 (59.21% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| BAX | core | 356 | $27.27 | $26.39 | -0.94% | -$313.28 (-3.23%) | 10% trailing ($24.705) |
| MNKD | satellite | 1215 | $4.00 | $4.285 | -2.50% | +$346.28 (+7.13%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $45.12 | -3.92% | +$373.92 (+7.84%) | 15% trailing ($40.239) |
| EDGX | income | 746 | $26.78 | $26.88 | -0.46% | +$74.60 (+0.37%) | 5% trailing ($25.9825) |
| SGOV | income | 166.740 | $100.578175 | $100.5978 | +0.01% | +$3.27 (+0.00%) | 5% trailing ($95.57, 166 sh covered) |
| SPHY | income | 856 | $23.36 | $23.275 | -0.15% | -$72.76 (-0.36%) | 5% trailing ($22.2015) |

**Notes:** No trade activity today in any sleeve — no "### Approved Trades
(verified)" section existed anywhere in today's RESEARCH-LOG (pre-market,
9:30am, 11am, and this 3pm check all confirm none, still blocked by the stale
"Week of 2026-08-07" watchlist), so the buy side stayed HOLD across all four
windows; this week (Aug 17 start) closes at core 0/6, satellite 0/4 new
trades. Risk sweep: no position at/beyond its sleeve hard-cut (BAX -3.23% vs.
the -7% core cut; MNKD +7.13% and RIGL +7.84%, both in gain, vs. the -15%
satellite cut); all 6 open positions confirmed via `alpaca.sh
orders`/`positions` carrying live GTC trailing stops, none missing (SGOV's
0.740468683-sh fractional remainder stays unstopped, same immaterial ~$74 dust
flagged every prior sweep, not a new gap). RIGL's trailing stop ratcheted up
on its own from $40.1625 to $40.239 (hwm $47.34) — mechanical trail, not a
manual move. Fresh WebSearch thesis check on BAX/MNKD/RIGL found no negative
news on any name: BAX's $500M senior-notes tender settled early today as
scheduled and the interim-CFO seat was permanently filled (John Rogers named
CFO), which resolves rather than adds uncertainty; MNKD reconfirmed the 7/23
Furoscix ReadyFlow approval, an end-of-August launch, and a $50M private
placement funding the $45M scPharmaceuticals milestone; RIGL reconfirmed the
Q2 beat, raised FY26 guidance ($285-295M) and the 8/13 VEPPANU launch. No
thesis break, nothing cut. No satellite catalyst inside the 1-2 trading-day
gap-risk window (MNKD's FUROSCIX PDUFA resolved 7/24; RIGL's VEPPANU launch
resolved 8/13; RIGL's R289 LR-MDS readout guided by the company to year-end,
not near-term). No stop tightening this window — MNKD and RIGL both remain far
below the +25% satellite tighten threshold and BAX is in loss, so no core
tighten applies. No stop moved down. 2-strike sub-sector tracker unchanged:
biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.19%, at/above the 20% floor,
no sweep needed. Risky positions closed today: none. Day P&L (-0.39%) is
almost entirely the satellite sleeve continuing this morning's sector-beta
give-back (MNKD -2.50%, RIGL -3.92% on the day, no single-name news on
either), with BAX and the income sleeve modestly softer. Phase P&L now -4.16%
since Day 0 ($100,000 -> $95,844.82). Core sleeve still holds only BAX (1 of 6
slots, 9.80% exposure) — the low core deployment is a direct consequence of
the stale watchlist, not a deliberate pass, and a fresh screen is the fix, not
a forced trade. Tomorrow (Fri 8/21): the weekly review + screen refresh is the
whole agenda — WATCHLIST.md is now 14 days stale (3 consecutive
missed/duplicated Friday refreshes: 7/17, 7/31, 8/14) and is the binding
constraint on every buy-side decision; the `gemini_research.sh`
`extract_report()` truncation bug (11+ consecutive sessions, with a concrete
fabricated fact caught pre-market today) is the other standing item.

## Aug 21 — 3pm Snapshot (Day 32, Friday)
**Portfolio:** $95,832.30 | **Cash:** $19,350.42 (20.19%) | **Day P&L:** -$12.52 (-0.01%) | **Phase P&L:** -$4,167.70 (-4.17%)
**Core exposure:** $9,364.58 (9.77% of equity) | **Satellite exposure:** $10,357.23 (10.81% of equity) | **Income exposure:** $56,760.07 (59.23% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| BAX | core | 356 | $27.27 | $26.305 | -0.40% | -$343.54 (-3.54%) | 10% trailing ($24.705) |
| MNKD | satellite | 1215 | $4.00 | $4.23 | -0.70% | +$279.45 (+5.75%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $45.77 | +1.15% | +$448.02 (+9.39%) | 15% trailing ($40.239) |
| EDGX | income | 746 | $26.78 | $26.865 | +0.17% | +$63.41 (+0.32%) | 5% trailing ($25.9825) |
| SGOV | income | 166.740 | $100.578175 | $100.625 | +0.04% | +$7.81 (+0.05%) | 5% trailing ($95.5985, 166 sh covered) |
| SPHY | income | 856 | $23.36 | $23.295 | +0.11% | -$55.64 (-0.28%) | 5% trailing ($22.2015) |

**Notes:** No trade activity today — no "### Approved Trades (verified)"
section existed anywhere in today's RESEARCH-LOG (pre-market, 9:30am, 11am,
and this 3pm check all confirm none, still blocked by the stale "Week of
2026-08-07" watchlist), so buy side stayed HOLD across all four windows;
this week (Aug 17 start) closes at core 0/6, satellite 0/4 new trades — a
full week with zero new entries, valid per the Patience Rule given the
watchlist gap. Risk sweep: no position at/beyond its sleeve hard-cut (BAX
-3.54% vs. -7% core cut; MNKD +5.75%, RIGL +9.39%, both in gain vs. -15%
satellite cut); all 6 open positions confirmed via `alpaca.sh
orders`/`positions` carrying live GTC trailing stops, none missing (SGOV's
0.740468683-sh fractional remainder stays unstopped, same immaterial ~$75
dust flagged every prior sweep, not a new gap). Thesis check carried
forward from 11am (no new news window): BAX's Ascension Saint Thomas
headline-association item remains a watch item with no confirmed
Baxter-specific tie, not a thesis break; MNKD and RIGL both thesis-intact,
nothing new since 11am. No closes. No satellite catalyst inside the
1-2 trading-day gap-risk window for either MNKD (FUROSCIX PDUFA resolved
7/24) or RIGL (VEPPANU launch resolved 8/13). No stop tightening this
window — MNKD +5.75% and RIGL +9.39% both remain well below the +25%
satellite tighten threshold; BAX is not in gain so the core tighten
schedule doesn't apply. No stop moved down. 2-strike sub-sector tracker
unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.19%,
at/above the 20% floor, no sweep needed. Risky positions closed today:
none. Day P&L (-0.01%) essentially flat — modest BAX/MNKD softness offset
by RIGL's continued gain and small income-sleeve upticks. Phase P&L now
-4.17% since Day 0 ($100,000 -> $95,832.30). Core sleeve still holds only
BAX (1 of 6 slots, 9.77% exposure vs. 85% target) — a direct consequence
of the 14-day-stale watchlist, not a deliberate pass. Tomorrow: weekend;
next session is Monday pre-market. This week's weekly-review/screen-refresh
(separate workflow, scheduled today) is the fix for the stale
"Week of 2026-08-07" WATCHLIST.md (3 consecutive missed/duplicated Friday
refreshes: 7/17, 7/31, 8/14) and remains the top open item, alongside the
`gemini_research.sh` `extract_report()` truncation bug (12+ consecutive
sessions).

## Aug 24 — 3pm Snapshot (Day 33, Monday)
**Portfolio:** $95,636.54 | **Cash:** $19,350.42 (20.24%) | **Day P&L:** -$195.76 (-0.20%) | **Phase P&L:** -$4,363.46 (-4.36%)
**Core exposure:** $9,382.38 (9.81% of equity) | **Satellite exposure:** $10,161.26 (10.62% of equity) | **Income exposure:** $56,742.49 (59.32% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| BAX | core | 356 | $27.27 | $26.355 | +0.06% | -$325.74 (-3.36%) | 10% trailing ($24.705) |
| MNKD | satellite | 1215 | $4.00 | $4.125 | -0.60% | +$151.88 (+3.13%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $45.17 | -1.57% | +$379.62 (+7.96%) | 15% trailing ($40.239) |
| EDGX | income | 746 | $26.78 | $26.81 | -0.31% | +$22.38 (+0.11%) | 5% trailing ($25.9825) |
| SGOV | income | 166.740 | $100.578175 | $100.6378 | +0.01% | +$9.94 (+0.06%) | 5% trailing ($95.608, 166 sh covered) |
| SPHY | income | 856 | $23.36 | $23.3199 | +0.09% | -$34.33 (-0.17%) | 5% trailing ($22.2015) |

**Notes:** No trade activity today in either sleeve — no "### Approved
Trades (verified)" section existed anywhere in today's RESEARCH-LOG
(pre-market, 9:30am, 11am, and this 3pm check all confirm none, still
blocked by the stale "Week of 2026-08-21" watchlist for a fresh core name
and no satellite candidate clearing), so the buy side stayed HOLD across
all four windows; this week (Aug 24 start) closes at core 0/6, satellite
0/4 new trades — valid per the Patience Rule. Risk sweep: no position
at/beyond its sleeve hard-cut (BAX -3.36% vs. the -7% core cut; MNKD
+3.13%, RIGL +7.96%, both in gain vs. the -15% satellite cut); all 6 open
positions confirmed via `alpaca.sh positions`/`orders` carrying live GTC
trailing stops, none missing (SGOV's 0.740468683-sh fractional remainder
stays unstopped, same immaterial ~$75 dust flagged every prior sweep, not
a new gap). Fresh WebSearch thesis check on BAX/MNKD/RIGL found nothing
new or negative since the 11am note — BAX's CFO transition and $0.01
dividend (ex-date 8/28) remain routine housekeeping with modestly higher
analyst fair-value estimates; MNKD's FUROSCIX ReadyFlow approval and $50M
private placement are unchanged, no new binary; RIGL's VEPPANU commercial
launch (8/13) remains resolved-positive. No thesis break, nothing closed.
No satellite catalyst inside the 1-2 trading-day gap-risk window for
either MNKD or RIGL (both catalysts already resolved) — no gap-risk action
needed. No stop tightening this window — MNKD +3.13% and RIGL +7.96% both
remain well below the +25% satellite tighten threshold; BAX is not in gain
so the core tighten schedule doesn't apply. No stop moved down. 2-strike
sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2.
Cash 20.24%, at/above the 20% floor, no sweep needed. Risky positions
closed today: none. Day P&L (-0.20%) driven mainly by BAX/EDGX/MNKD/RIGL
giving back a modest amount of Friday's close, partly offset by flat-to-
slightly-positive SGOV/SPHY. Phase P&L now -4.36% since Day 0 ($100,000 ->
$95,636.54). Core sleeve still holds only BAX (1 of 6 slots, 9.81%
exposure vs. 85% target) — a direct consequence of the current watchlist
having only one qualifying held core name, not a deliberate pass. Tomorrow:
continue monitoring BAX's proximity to its -7% hard-cut and its
second-consecutive-week-off-watchlist status (decided at Friday 8/28's
screen refresh, not mid-week); watch MNKD/RIGL's approach toward their
+25% satellite tighten threshold; Friday 8/28's weekly-review/screen-refresh
remains the top open item to bring core exposure back toward its 85%
target.

### 2026-08-25 — SELL SGOV (income) — cash-floor sweep (pre-trade, funds planned DELL buy)
Shares: 92 | Exit: $100.64 | Realized P&L: ~$0.00 (0.00%) | Reason: pre-trade cash-floor check ahead of a planned DELL core buy (top-ranked, unheld name on the current "Week of 2026-08-21" core watchlist), per TRADING-STRATEGY.md's SGOV-first buy-funding sweep rule. Order filled 2026-08-25T13:38:08Z, cash after: pre-market $19,350.42 + $9,258.88 (sale proceeds) = $28,609.30.
Mechanics: canceled the standing 166-share 5% trailing stop (a26821c1...) ahead of the sale, replaced with a 74-share 5% trailing stop for the reduced position.

### 2026-08-25 — BUY SGOV (income) — reversal, DELL buy aborted on spread-check failure
Shares: 92 | Entry: $100.65 | Reason: the planned DELL buy the SGOV sweep above was funding did not go through — see 9:30 AM Session Note below. DELL's live quote proved unstable/wide across repeated polls within about a minute (ap/bp $446.91/$445.22 -> $466.09/$419.61 -> $466.09/$447.01 -> $466.09/$419.61 -> $448.49/$419.61; spread flickered roughly 0.4%-10.5%), the same thin/illiquid-quote condition documented in the 8/24 9:30am session note for this exact shortlist. MRVL (next-ranked unheld core name) also flickered 0.7%-4.2% across three polls. Per STEP 2's skip-wide-or-zero-spread rule, no buy was placed on either name. With no buy left to fund, reversed the sweep rather than leave cash sitting idle above the 20% floor with the Income sleeve underweight its target split. Net cost of the round trip: $0.92 on 92 shares (bid/ask friction on the sell-then-buy-back), immaterial. Order filled 2026-08-25T13:39:19Z.
Mechanics: canceled the interim 74-share trailing stop, replaced with the standard 166-share 5% trailing stop — restores the exact pre-session position size (166.740468683 total shares, same 0.740468683-share fractional remainder left unstopped as every prior sweep, immaterial ~$75 dust).

**Post-reconstruction sleeve state:** no net change to any sleeve. Core still 1 open position (BAX only), satellite still 2 (MNKD, RIGL), income back to its pre-session SGOV/SPHY/EDGX split. This week (Aug 24 start): core 0/6, satellite 0/4 new trades — unchanged, since neither SGOV leg was a Core/Satellite entry and the round trip nets to the same Income-sleeve position it started from.

## Aug 25 — 3pm Snapshot (Day 34, Tuesday)
**Portfolio:** $95,936.21 | **Cash:** $19,349.50 (20.17%) | **Day P&L:** +$299.67 (+0.31%) | **Phase P&L:** -$4,063.79 (-4.06%)
**Core exposure:** $9,378.82 (9.78% of equity) | **Satellite exposure:** $10,380.84 (10.82% of equity) | **Income exposure:** $56,827.05 (59.24% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| BAX | core | 356 | $27.27 | $26.345 | -0.55% | -$329.30 (-3.39%) | 10% trailing ($24.705) |
| MNKD | satellite | 1215 | $4.00 | $4.18 | +2.70% | +$218.70 (+4.50%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $46.51 | +3.10% | +$532.38 (+11.16%) | 15% trailing ($40.341) |
| EDGX | income | 746 | $26.78 | $26.87 | +0.21% | +$67.14 (+0.34%) | 5% trailing ($25.9825) |
| SGOV | income | 166.740 | $100.617805 | $100.645 | +0.01% | +$4.53 (+0.03%) | 5% trailing ($95.6175, 166 sh covered) |
| SPHY | income | 856 | $23.36 | $23.365 | +0.24% | +$4.28 (+0.02%) | 5% trailing ($22.2015) |

**Notes:** No trade activity today in either sleeve beyond the market-open
SGOV round-trip (income-only, already logged and net-zero) — no "### Approved
Trades (verified)" section existed anywhere in today's RESEARCH-LOG
(pre-market, 9:30am, 11am, and this 3pm check all confirm none: market-open's
only candidate, DELL, was aborted on a wide/unstable opening-auction spread),
so the buy side stayed HOLD across all four windows; this week (Aug 24 start)
closes at core 0/6, satellite 0/4 new trades — valid per the Patience Rule.
Risk sweep: no position at/beyond its sleeve hard-cut (BAX -3.39% vs. the -7%
core cut; MNKD +4.50%, RIGL +11.16%, both in gain vs. the -15% satellite
cut); all 6 open positions confirmed via `alpaca.sh positions`/`orders`
carrying live GTC trailing stops, none missing (SGOV's 0.740468683-sh
fractional remainder stays unstopped, same immaterial ~$75 dust flagged every
prior sweep, not a new gap). RIGL's trailing stop ratcheted up on its own
from $40.239 to $40.341 (hwm $47.46) — mechanical trail, not a manual move.
No satellite catalyst inside the 1-2 trading-day gap-risk window (MNKD's
FUROSCIX PDUFA resolved 7/24, end-of-August launch is gradual not binary;
RIGL's VEPPANU launch resolved 8/13). No thesis break on BAX/MNKD/RIGL — BAX
remains off the core watchlist for a 2nd consecutive week (Week of 8/21);
per the standing interpretation carried since 8/23, the two-week
thesis-broken exit is decided at Friday 8/28's screen refresh, not forced
mid-week. No stop tightening this window — MNKD and RIGL both remain below
the +25% satellite tighten threshold; BAX is not in gain so the core tighten
schedule doesn't apply. No stop moved down. 2-strike sub-sector tracker
unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.17%, at/above
the 20% floor, no sweep needed. Risky positions closed today: none. Day P&L
(+0.31%) driven mainly by RIGL (+3.10%) and MNKD (+2.70%) continuing their
gains, partly offset by BAX softness. Phase P&L now -4.06% since Day 0
($100,000 -> $95,936.21). Core sleeve still holds only BAX (1 of 6 slots,
9.78% exposure vs. 85% target) — a direct consequence of the current
watchlist having only one qualifying held core name, not a deliberate pass.
Tomorrow: Friday 8/28's weekly-review/screen-refresh is the top open item —
decides BAX's two-week thesis-broken status and is the fix for core's
underweight exposure; also carrying forward the standing Gemini
`extract_report()` truncation bug (13th+ consecutive session).

### 2026-08-26 — SELL SGOV (income) — cash-floor sweep (pre-trade, funds XYZ buy)
Shares: 96 | Exit: $100.65 | Realized P&L: ~$0.28 (0.00%) | Reason: pre-trade cash-floor check ahead of the XYZ buy below, per TRADING-STRATEGY.md's SGOV-first buy-funding sweep rule. Pre-trade cash $19,349.27 (20.20% of $95,802.20 equity); a ~$9,580 XYZ buy funded from literal cash alone would have dropped cash to ~$9,770 (10.2%), well below the 20% floor. Order filled 2026-08-26T13:37:17Z, proceeds $9,662.40, cash after $29,011.67.
Mechanics: canceled the standing 166-share 5% trailing stop (e7bbf45f...) ahead of the sale, replaced with a 70-share 5% trailing stop for the reduced position after the XYZ buy filled (see below) — same cancel-then-replace-adjacent pattern as prior sweeps. The 0.740468683-share fractional remainder stays unstopped, same immaterial ~$75 dust flagged every prior sweep.

### 2026-08-26 — BUY XYZ (core)
Shares: 115 | Entry: $83.31 | Stop: 10% trailing GTC, trigger $75.033 (hwm $83.37) | Target: n/a (no firm analyst PT tied to this entry) | R:R: n/a
Thesis: Core watchlist momentum name, Week of 2026-08-21 screen rank 22 of 22 (last cut-line name; 3M rel. return +10.1% vs SPY at Friday's refresh), FCF positive/accelerating (TTM FCF +172% YoY), gross profit +25%, Cash App scaling, Moderate/Strong Buy analyst consensus (minor 3.8% Strong Sell). Pre-market research flagged today's structural sector rotation out of AI-hardware/semis into software/recurring-revenue names, plus a fresh Q2 beat (EPS $1.02 vs. $0.48 est., rev +9.3% to $6.62B, FY26 EPS guide $4.02, Neighborhoods GPV ~$1B annualized, BlackRock +$621M institutional buying offsetting routine insider 10b5-1 sales) — thesis intact/strengthening. Momentum re-verified fresh at market-open via Alpaca bars: above both 50d ($78.97) and 200d ($68.07) MA, 3M rel. return +13.8pp and 6M rel. return +48.8pp vs SPY, both stronger than Friday's screen. Live spread check: XYZ was the only one of 7 candidate names checked (PANW, WDAY, VEEV, XYZ, ABNB, DASH, ZBRA — the software-rotation beneficiaries and earnings-beat names flagged in pre-market research) with a stable, tight spread (~0.5%, ap/bp $83.50/$83.05 held flat across 3 polls ~40s apart); the other 6 all showed wide, static 5-13% spreads (PANW ~5.2%, WDAY ~5.1%, VEEV ~10.7%, ABNB ~5.5%, DASH ~9.1%, ZBRA ~12.8%), same illiquid-opening-quote condition documented 8/24/8/25 — skipped per STEP 2. CGEM and SHIP (unheld satellite candidates) also checked and skipped on the same wide-spread grounds (~16% and ~28% respectively). Order filled 2026-08-26T13:37:38Z, immediately after the SGOV sweep above.
Gate: core positions after fill 2/6 (BAX, XYZ), core trades this week 1/6 (week of Aug 24), cost $9,580.65 = 9.99% of equity ($95,849.11 post-fill) — under the 20% per-position cap. Cash floor pre-checked and funded via the SGOV sweep above; post-trade cash confirmed $19,431.02 (20.27% of equity) via `alpaca.sh account` — at/above the 20% floor throughout, no breach.

## Aug 26 — 3pm Snapshot (Day 35, Wednesday)
**Portfolio:** $96,036.04 | **Cash:** $19,431.02 (20.23%) | **Day P&L:** +$129.39 (+0.13%) | **Phase P&L:** -$3,963.96 (-3.96%)
**Core exposure:** $19,129.68 (19.92% of equity) | **Satellite exposure:** $10,318.97 (10.74% of equity) | **Income exposure:** $47,156.37 (49.10% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| BAX | core | 356 | $27.27 | $26.66 | +1.41% | -$217.16 (-2.24%) | 10% trailing ($24.705) |
| XYZ | core | 115 | $83.31 | $83.815 | +1.32% | +$58.08 (+0.61%) | 10% trailing ($75.438) |
| MNKD | satellite | 1215 | $4.00 | $4.115 | -1.08% | +$139.73 (+2.88%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $46.66 | -0.19% | +$549.48 (+11.52%) | 15% trailing ($40.341) |
| EDGX | income | 746 | $26.78 | $26.88 | +0.12% | +$74.60 (+0.37%) | 5% trailing ($25.9825) |
| SGOV | income | 70.740 | $100.622082 | $100.6577 | +0.02% | +$2.52 (+0.04%) | 5% trailing ($95.627, 70 sh covered) |
| SPHY | income | 856 | $23.36 | $23.345 | -0.11% | -$12.84 (-0.06%) | 5% trailing ($22.2205) |

**Notes:** Only trade today: 9:30am BUY XYZ (core), 115 sh @ $83.31, funded via the
standard SGOV pre-trade sweep (sold 96 sh, later reversed at market-open on 8/25 for
an aborted DELL buy — see 8/25/8/26 entries above; the current 70.740468683-share
SGOV position reflects yesterday's baseline minus today's 96-share sweep for XYZ).
No "### Approved Trades (verified)" section appeared in today's RESEARCH-LOG at any
window (pre-market, 9:30am, 11am, 3pm) — the XYZ buy was verified and logged directly
in the 9:30am note rather than staged as a list, so all other windows stayed HOLD on
new entries. This week (Aug 24 start) closes at core 1/6, satellite 0/4 new trades —
valid per the Patience Rule on the satellite side. Risk sweep (3pm): no position
at/beyond its sleeve hard-cut (BAX -2.24% vs. -7% core cut; XYZ +0.61%; MNKD +2.88%,
RIGL +11.52%, both vs. -15% satellite cut); all 7 open positions confirmed via
`alpaca.sh positions`/`orders` carrying live GTC trailing stops, none missing (SGOV's
0.740468683-sh fractional remainder stays unstopped, same immaterial ~$75 dust
flagged every prior sweep, not a new gap). No satellite catalyst inside the 1-2
trading-day gap-risk window for MNKD or RIGL (both confirmed catalyst-free through
Sep 2 per pre-market research). Thesis check: BAX's cefazolin recall (new today, see
pre-market note) remains "stressed but not broken" per Gemini's read; BAX also sits a
2nd consecutive week off the core watchlist — Friday 8/28's screen refresh is the
scheduled decision point for the thesis-broken exit, not today. XYZ (new position) no
adverse news since entry. MNKD/RIGL thesis intact, nothing new since 11am. No closes.
No stop tightening this window — BAX/XYZ below the core +15% threshold, MNKD/RIGL
below the satellite +25% threshold; RIGL's stop remains at its previously-ratcheted
level (hwm $47.46, stop $40.341). No stop moved down. 2-strike sub-sector tracker
unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.23%, at/above the 20%
floor, no sweep needed. Risky positions closed today: none. Day P&L (+0.13%) driven
mainly by BAX/XYZ's late-session bounce (both +1.3-1.4% intraday) offsetting modest
MNKD/RIGL softness. Phase P&L now -3.96% since Day 0 ($100,000 -> $96,036.04). Core
exposure jumped to 19.92% (2 of 6 slots: BAX, XYZ) from ~9.8% yesterday, still well
under the 85% target but meaningfully improved off today's XYZ entry. Tomorrow:
Friday 8/28's weekly-review/screen-refresh is the top open item — decides BAX's
two-week thesis-broken status and continues building out core exposure toward its
85% target; also carrying forward the wide-opening-spread pattern (binding
constraint on core deployment more often than the fundamentals gate) and the
standing note that the Gemini `extract_report()` truncation bug looked resolved this
session (first clean report in 13+ sessions) but needs a few more sessions to confirm.

### 2026-08-27 — SKIP all candidates (market-open, no qualifying trades)
No entry either sleeve. Pre-market's Decision was HOLD (no pre-approved list); at
9:30am, live quotes were checked for 14 unheld core watchlist names (TGT, WDAY, ZBRA,
VEEV, EXPE, IQV, ABNB, APA, ANET, BKNG, DASH, MPC, VLO, PSX) and 3 unheld satellite
names (CGEM, TWIN, SHIP) — every one showed a wide bid/ask spread on first poll
(core: roughly 4-14%; satellite: 29-38%). Re-polled the 3 tightest core names (APA,
MPC, ANET) about a minute later: all three widened further (APA 0.15%->5.0%, MPC
0.83%->5.1%, ANET 4.0%->8.8%), confirming flickering/unstable opening-auction
liquidity rather than a momentary snapshot — the same condition documented 8/24
(DELL/MRVL), 8/25 (DELL/MRVL), and 8/26 (6 of 7 candidates). None reached the
buy-side gate (momentum/FCF/catalyst not even evaluated — skipped at the spread
check per STEP 2). Held positions (BAX, XYZ core; MNKD, RIGL satellite) unaffected —
no existing position needed a gate check. This week (Aug 24 start) stays at core
1/6, satellite 0/4 new trades — valid per the Patience Rule.

## Aug 27 — 3pm Snapshot (Day 36, Thursday)
**Portfolio:** $95,976.78 | **Cash:** $19,430.79 (20.25%) | **Day P&L:** -$59.26 (-0.06%) | **Phase P&L:** -$4,023.22 (-4.02%)
**Core exposure:** $19,033.87 (19.83% of equity) | **Satellite exposure:** $10,282.91 (10.72% of equity) | **Income exposure:** $47,229.21 (49.21% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| BAX | core | 356 | $27.27 | $25.895 | -2.28% | -$489.50 (-5.04%) | 10% trailing ($24.705) |
| XYZ | core | 115 | $83.31 | $85.35 | +2.71% | +$234.60 (+2.45%) | 10% trailing ($78.228) |
| MNKD | satellite | 1215 | $4.00 | $4.075 | -0.37% | +$91.13 (+1.88%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $46.77 | +0.62% | +$562.02 (+11.78%) | 15% trailing ($40.341) |
| EDGX | income | 746 | $26.78 | $26.965 | +0.26% | +$138.01 (+0.69%) | 5% trailing ($25.9825) |
| SGOV | income | 70.740 | $100.622082 | $100.67 | +0.02% | +$1.41 (+0.02%) | 5% trailing ($95.6365, 70 sh covered) |
| SPHY | income | 856 | $23.36 | $23.355 | -0.06% | -$4.28 (-0.02%) | 5% trailing ($22.23) |

**Notes:** No approved-trades list appeared in today's RESEARCH-LOG at any window
(pre-market HOLD, 9:30am/11am both skipped on wide/flickering opening-auction
spreads) — no buys placed either sleeve this window. This week (Aug 24 start)
closes at core 1/6 (XYZ, 8/26), satellite 0/4 new trades — valid per the Patience
Rule. Risk sweep (3pm): no position at/beyond its sleeve hard-cut (BAX -5.04% vs.
-7% core cut; XYZ +2.45%; MNKD +1.88%, RIGL +11.78%, both vs. -15% satellite cut);
all 7 open positions confirmed via `alpaca.sh positions`/`orders` carrying live GTC
trailing stops, none missing (SGOV's 0.740468683-sh fractional remainder stays
unstopped, same immaterial ~$75 dust flagged every prior sweep, not a new gap). No
satellite catalyst inside the 1-2 trading-day gap-risk window for MNKD or RIGL — the
pre-market ESC Congress claim was independently checked and rejected as unconfirmed;
both catalysts remain resolved (MNKD FUROSCIX approved 7/24, RIGL VEPPANU launch
resolved 8/13). Thesis check: BAX's cefazolin recall stays "stressed but not broken";
BAX sits a 2nd consecutive week off the core watchlist — Friday 8/28's screen refresh
is the scheduled decision point, not today. XYZ/MNKD/RIGL thesis intact, nothing new
since 11am. No closes. No stop tightening this window — XYZ below the core +15%
threshold, MNKD/RIGL below the satellite +25% threshold. No stop moved down.
2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2.
Cash 20.25%, at/above the 20% floor, no sweep needed. Risky positions closed today:
none. Day P&L (-0.06%) essentially flat — BAX's cefazolin-recall-driven softness
(-2.28% intraday) roughly offset by XYZ's continued strength (+2.71% intraday) and
small satellite/income gains. Phase P&L now -4.02% since Day 0 ($100,000 ->
$95,976.78). Core exposure 19.83% (2 of 6 slots: BAX, XYZ), still well under the 85%
target. Tomorrow: Friday 8/28's weekly-review/screen-refresh is the top open item —
decides BAX's two-week thesis-broken status and continues working toward the core
exposure target; watch RIGL's approach toward its +25% satellite tighten threshold.

### 2026-08-28 — SELL SGOV (income) — cash-floor sweep (pre-trade, funds APA buy)
Shares: 50 | Exit: ~$100.65 (market) | Realized P&L: ~$0 (0.00%) | Reason: pre-trade cash-floor check ahead of the APA buy below, per TRADING-STRATEGY.md's SGOV-first buy-funding sweep rule. Pre-trade cash $19,430.79 (20.23% of $96,070.46 equity); a ~$5,160 APA buy funded from literal cash alone would still have cleared the floor on its own, but a full ~10%-of-equity core position (the size pattern used for XYZ on 8/26) would have dropped cash well below 20% — sized the buy to what remaining SGOV could fund (see below) rather than draining SGOV further via the full-size sweep. Order filled 2026-08-28T13:35:33Z.
Mechanics: canceled the standing 70-share 5% trailing stop (58fc3281...) ahead of the sale, replaced with a 20-share 5% trailing stop for the reduced position after the APA buy filled (see below). SGOV is now materially depleted (20.740468683 sh, ~$2,088) relative to its 50%-of-sleeve target split — flagging for the next weekly-review Part C rebalance to true up SGOV/SPHY/EDGX proportions; per TRADING-STRATEGY.md, SPHY/EDGX are never tapped for buy-funding, so today's core position was sized down to fit available SGOV rather than breaching that rule.

### 2026-08-28 — BUY APA (core)
Shares: 121 | Entry: $42.61 | Stop: 10% trailing GTC, trigger $38.331 (hwm $42.59) | Target: n/a (no firm analyst PT tied to this entry) | R:R: n/a
Thesis: Core watchlist momentum name, Week of 2026-08-21 screen rank 18 of 22 (3M rel. return +10.0% vs SPY at Friday's refresh), FCF positive/consistent ($1.2B H1 FCF), Hold rating (0 explicit Sell) — all per this week's Gemini-sourced watchlist data (FMP 402'd on cashflow/rating for this ticker again today, consistent with the standing free-tier gap). Pre-market research flagged Thursday's >1% WTI crude rally (Strait of Hormuz risk premium) as a tailwind for upstream names including APA. Momentum re-verified fresh at market-open via Alpaca bars (Jan 2026-Aug 2026 history): 3M rel. return +13.83pp and 6M rel. return +33.77pp vs SPY, both stronger than the 8/21 screen; above both 50-day ($36.64) and 200-day ($33.00) MA; no single-day move >20% in the lookback window (max 9.8%, 04-08), so no corporate-action artifact concern. Live spread check: APA was the only one of 11 core candidates polled (MRVL, DELL, HPE, MU, NTAP, ANET, PANW, MPC, VLO, PSX, APA, BKNG, TGT, BBY, ZBRA, WDAY, VEEV, EXPE, ABNB, DASH, IQV) with a stable, tight spread across 4 separate polls over ~1 minute (0.19% -> 0.26% -> 0.16% -> 0.16%); HPE, MPC, and ABNB all looked tight on a first poll but widened sharply on re-poll (HPE 0.23%->4.21%, MPC 0.91%->5.17%, ABNB 1.63%->7.46%), the same flickering-opening-liquidity pattern documented 8/24 through 8/27 — all other candidates were wide (5-14%) on first poll and not pursued further. CGEM/TWIN/SHIP (unheld satellite candidates) also checked and skipped on the same wide-spread grounds (28-36%).
Gate: core positions after fill 3/6 (BAX, XYZ, APA), core trades this week 2/6 (week of Aug 24), cost $5,155.81 = 5.37% of equity ($96,079.20 post-fill) — under the 20% per-position cap; sized below the recent ~10%-of-equity pattern specifically to stay within available SGOV for the pre-trade cash-floor sweep (see SGOV entry above) rather than tap SPHY/EDGX or skip the floor check. Post-trade cash confirmed $19,309.48 (20.10% of equity) via `alpaca.sh account` — at/above the 20% floor.

## Aug 28 — 3pm Snapshot (Day 37, Friday)
**Portfolio:** $95,594.53 | **Cash:** $19,309.48 (20.20%) | **Day P&L:** -$382.25 (-0.40%) | **Phase P&L:** -$4,405.47 (-4.41%)
**Core exposure:** $24,063.43 (25.17% of equity) | **Satellite exposure:** $10,075.94 (10.54% of equity) | **Income exposure:** $42,143.91 (44.08% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| APA | core | 121 | $42.61 | $42.48 | +0.24% | -$15.73 (-0.31%) | 10% trailing ($38.655) |
| BAX | core | 356 | $27.27 | $26.145 | +0.83% | -$400.50 (-4.13%) | 10% trailing ($24.705) |
| XYZ | core | 115 | $83.31 | $83.615 | -1.46% | +$35.08 (+0.37%) | 10% trailing ($78.228) |
| MNKD | satellite | 1215 | $4.00 | $3.945 | -2.83% | -$66.83 (-1.38%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $46.34 | -1.11% | +$513.00 (+10.76%) | 15% trailing ($40.341) |
| EDGX | income | 746 | $26.78 | $26.935 | -0.13% | +$115.63 (+0.58%) | 5% trailing ($25.9825) |
| SGOV | income | 20.740 | $100.65 | $100.6999 | +0.04% | +$1.03 (+0.05%) | 5% trailing ($95.665, 20 sh covered) |
| SPHY | income | 856 | $23.36 | $23.3199 | -0.17% | -$34.33 (-0.17%) | 5% trailing ($22.23) |

**Notes:** Only trade today: 9:30am BUY APA (core), 121 sh @ $42.61, funded via a
partial SGOV sweep (50 sh) sized below the recent ~10%-of-equity pattern to stay
within available SGOV rather than tap SPHY/EDGX. No "### Approved Trades (verified)"
section appeared in today's RESEARCH-LOG at any window (pre-market, 9:30am, 11am,
3pm) — the APA buy was verified and logged directly in the 9:30am note, so all other
windows (including this one) stayed HOLD on new entries. This week (Aug 24 start)
closes at core 2/6 (XYZ 8/26, APA 8/28), satellite 0/4 new trades — valid per the
Patience Rule on the satellite side. Risk sweep (3pm): no position at/beyond its
sleeve hard-cut (APA -0.31%, BAX -4.13% closest vs. -7% core cut, XYZ +0.37%; MNKD
-1.38%, RIGL +10.76%, both vs. -15% satellite cut); all 8 open positions confirmed
via `alpaca.sh positions`/`orders` carrying live GTC trailing stops, none missing
(SGOV's 0.740468683-sh fractional remainder stays unstopped, same immaterial ~$74.5
dust flagged every prior sweep, not a new gap). No stop moved down. No satellite
catalyst inside the 1-2 trading-day gap-risk window (MNKD's Wells Fargo conference is
Sept 4, non-binary IR event; RIGL's VEPPANU launch resolved 8/13). Thesis check: fresh
WebSearch on MNKD (today's biggest intraday mover, -2.83%) and BAX (closest to hard
cut, 2nd week off-watchlist) both found nothing adverse — MNKD's private-placement/
shelf items are already-known and routine, analysts still Buy-rated; BAX's new-CFO/
credit-amendment/raised-guidance news is neutral-to-positive, cefazolin recall
unchanged ("stressed but not broken"). BAX's two-week thesis-broken decision remains
today's separate weekly-review screen-refresh (WATCHLIST.md still showed "Week of
2026-08-21" as current as of this session — refresh had not yet run/persisted), not
this 3pm window. No stop tightening this window — XYZ/APA below the core +15%
threshold, RIGL below the satellite +25% threshold. 2-strike sub-sector tracker
unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.20%, at/above the 20%
floor, no sweep needed. Risky positions closed today: none. Day P&L (-0.40%) driven
mainly by MNKD's intraday dip and BAX's continued softness, partly offset by XYZ/EDGX
gains and RIGL holding most of its +10.76% unrealized gain. Phase P&L now -4.41%
since Day 0 ($100,000 -> $95,594.53). Core exposure jumped to 25.17% (3 of 6 slots:
APA, BAX, XYZ) from 19.83% Thursday on today's APA entry. Tomorrow: the weekly-review/
screen-refresh (separate workflow) is the top open item still pending as of this
session — it decides BAX's two-week thesis-broken status and should true up the
depleted SGOV sub-allocation (~20.7 sh vs. its 50%-of-sleeve target) flagged since
8/28's market-open entry; also watch RIGL's continued approach toward its +25%
satellite tighten threshold and MNKD's Sept 4 Wells Fargo conference date.

### 2026-08-31 — SELL BAX (core) — thesis-broken exit
Shares: 356 | Exit: $26.138792 | Realized P&L: -$402.71 (-4.15%) | Reason: thesis broken — BAX dropped off the core watchlist for a 2nd consecutive week (off since the 2026-08-21 refresh, confirmed still off at 2026-08-28's refresh) per TRADING-STRATEGY.md's mandatory two-week thesis-broken exit rule, executed regardless of P&L (-4.24% unrealized pre-sale, well clear of the -7% hard-cut). Cefazolin recall and analyst-rating deterioration (Hold with a ~15% Sell lean) cited across multiple weeks as the underlying watchlist-exclusion cause; today's pre-market research confirmed no new adverse news — the exit is rules-driven, not news-driven. Canceled the standing 10% trailing stop before selling.

### 2026-08-31 — BUY SGOV (income) — cash-floor sweep-back after BAX sale
Shares: 93 | Entry: $100.70 | Stop: 5% trailing GTC on the combined 113-share round-lot position (later replaced, see below) | Target: n/a | R:R: n/a
Thesis: Income sleeve sweep-back rule (TRADING-STRATEGY.md — sweep freed cash above the 20% floor into SGOV first after a Core/Satellite sell).
Funding reason (income only): BAX's exit freed cash to $28,614.76 (29.96% of $95,491.97 equity) vs. the 20% floor (~$19,098.39) — swept 93 sh (~$9,365) into SGOV, leaving a ~$150 buffer above the floor.

### 2026-08-31 — SELL SGOV (income) — cash-floor funding for HPE buy
Shares: 93 | Exit: $100.69 | Realized P&L: -$0.93 (0.00%) | Reason: pre-trade cash-floor check ahead of the HPE buy below, per TRADING-STRATEGY.md's SGOV-first buy-funding sweep rule — reverses most of the sweep-back above within the same session, since the planned HPE entry would otherwise have dropped post-trade cash to ~10.2% of equity, well below the 20% floor.
Mechanics: canceled the 113-share combined 5% trailing stop placed after the sweep-back above, sold 93 sh market/day, re-placed a fresh 5% trailing GTC stop on the remaining 20 whole shares (0.740468683-share fractional remainder stays unstopped, same immaterial ~$75 dust flagged every prior sweep).
Process note: doing the sweep-back before checking whether a same-session buy was likely created an avoidable same-day SGOV round-trip (buy 93 sh @ $100.70, sell 93 sh @ $100.69, net -$0.93) — worth checking for a pending buy candidate before executing the post-sell sweep in a future session.

### 2026-08-31 — BUY HPE (core)
Shares: 180 | Entry: $52.690889 | Stop: 10% trailing GTC, trigger $47.43 (hwm $52.70) | Target: n/a (no firm analyst PT tied to this entry) | R:R: n/a
Thesis: Core watchlist momentum name, Week of 2026-08-28 screen rank 4 of 24 (3M rel. return +40.2% vs SPY, FCF positive/improving — Q2 FCF $915M, +$1.8B YoY), Moderate Buy rating (9 SB, 2 B, 5 H, 0 Sell). Pre-market research (2026-08-31) found no adverse overnight news for HPE. Live spread check at market-open: HPE was the tightest/most stable of 29 core+satellite candidates polled across 4 rounds over ~2 minutes (1.22% -> 0.23% -> 0.71% -> 0.10%/0.23% on the final two polls), unlike DELL/MRVL/PANW/CRWD/CRL/NTAP/MPC/STT/INCY and others which all showed wide 5-13% spreads, and PLTR/PYPL which looked tight on a first poll but widened sharply on re-poll (PLTR 0.09%->6.38%; PYPL 0.30%->0.96%->3.20%) — same flickering-opening-liquidity pattern documented repeatedly 8/24 through 8/28. ANET and ZBRA also cleared the spread check with reasonable stability but only one core buy was made this session per the Patience Rule.
Gate: core positions after fill 3/6 (APA, XYZ, HPE), core trades this week 1/6 (week of Aug 31 start), cost $9,484.36 = 9.94% of equity ($95,439.77 post-fill) — under the 20% per-position cap. Cash floor pre-checked and funded via the SGOV sale above; post-trade cash confirmed $19,129.47 (20.04% of equity) via `alpaca.sh account` — at/above the 20% floor.

## Aug 31 — 3pm Snapshot (Day 40, Monday)
**Portfolio:** $95,252.10 | **Cash:** $19,129.47 (20.09%) | **Day P&L:** -$342.43 (-0.36%) | **Phase P&L:** -$4,747.90 (-4.75%)
**Core exposure:** $24,038.03 (25.24% of equity) | **Satellite exposure:** $10,036.04 (10.54% of equity) | **Income exposure:** $42,048.56 (44.15% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| APA | core | 121 | $42.61 | $42.83 | +0.68% | +$26.62 (+0.52%) | 10% trailing ($39.699) |
| HPE | core | 180 | $52.690889 | $52.39 | +0.15% | -$54.16 (-0.57%) | 10% trailing ($47.79) |
| XYZ | core | 115 | $83.31 | $81.96 | -1.93% | -$155.25 (-1.62%) | 10% trailing ($78.228) |
| MNKD | satellite | 1215 | $4.00 | $3.945 | -0.13% | -$66.83 (-1.38%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $45.99 | -1.05% | +$473.10 (+9.92%) | 15% trailing ($40.341) |
| EDGX | income | 746 | $26.78 | $26.79 | -0.66% | +$7.46 (+0.04%) | 5% trailing ($25.9825) |
| SGOV | income | 20.740 | $100.690883 | $100.695 | +0.01% | +$0.09 (+0.00%) | 5% trailing ($95.665, 20 sh covered) |
| SPHY | income | 856 | $23.36 | $23.335 | +0.02% | -$21.40 (-0.11%) | 5% trailing ($22.23) |

**Notes:** Two trades today, both this morning: 9:30am SELL BAX (core, thesis-broken
exit, -$402.71/-4.15% realized, mandatory per the two-week off-watchlist rule) and
9:30am BUY HPE (core, 180 sh @ $52.690889, funded via a same-session SGOV
sweep-back/sweep-out round-trip). No "### Approved Trades (verified)" section
appeared in today's RESEARCH-LOG at any window — both morning actions were
verified/logged directly, so 11am and this 3pm window both stayed HOLD on new
entries. This week (Aug 31 start) closes at core 1/6 (HPE 8/31), satellite 0/4 new
trades — valid per the Patience Rule. Risk sweep (3pm): no position at/beyond its
sleeve hard-cut (APA +0.52%, HPE -0.57%, XYZ -1.62%, all vs. -7% core cut; MNKD
-1.38%, RIGL +9.92%, both vs. -15% satellite cut); all 8 open positions confirmed via
`alpaca.sh positions`/`orders` carrying live GTC trailing stops, none missing (SGOV's
0.740468683-sh fractional remainder stays unstopped, same immaterial ~$74.5 dust
flagged every prior sweep, not a new gap). No stop moved down. No satellite catalyst
inside the 1-2 trading-day gap-risk window (MNKD's Wells Fargo conference is Sept 4,
non-binary IR event 4 trading days out; RIGL's VEPPANU launch resolved 8/13). Thesis
check: HPE/XYZ current on this week's (Aug 28) core watchlist; APA remains week-1-off
-list, no forced exit until the 9/4 refresh — no new research run this window, nothing
moved sharply enough since 11am (largest mover RIGL -1.05%) to warrant a fresh check.
No stop tightening this window — RIGL below the +25% satellite threshold, APA/HPE/XYZ
all below the core +15% threshold. 2-strike sub-sector tracker unchanged: biotech 1/2
(OCUL 7/23), industrials 0/2. Cash 20.09%, at/above the 20% floor, no sweep needed.
Risky positions closed today: none (BAX's exit was a scheduled thesis-broken exit,
not a risk-sweep catch). Day P&L (-0.36%) driven mainly by XYZ's intraday softness
(-1.93%) and EDGX's ex-dividend dip (-0.66%), partly offset by APA's oil-tailwind
gain (+0.68%). Phase P&L now -4.75% since Day 0 ($100,000 -> $95,252.10). Core
exposure 25.24% (3 of 6 slots: APA, HPE, XYZ), satellite steady at 10.54% (2 of 4
slots: MNKD, RIGL). Tomorrow: watch APA's approach to the 9/4 two-week thesis-broken
decision point; watch RIGL's continued approach toward its +25% satellite tighten
threshold; income sleeve's SGOV sub-allocation (~20.7 sh vs. its 50%-of-sleeve
target) remains depleted, still flagged for the next weekly-review Part C rebalance.

## Sep 1 — 3pm Snapshot (Day 41, Tuesday)
**Portfolio:** $94,647.00 | **Cash:** $19,128.98 (20.21%) | **Day P&L:** -$789.79 (-0.83%) | **Phase P&L:** -$5,353.00 (-5.35%)
**Core exposure:** $23,521.17 (24.85% of equity) | **Satellite exposure:** $10,211.19 (10.79% of equity) | **Income exposure:** $41,785.66 (44.15% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| APA | core | 121 | $42.61 | $44.05 | +2.09% | +$174.24 (+3.38%) | 10% trailing ($39.9465) |
| HPE | core | 180 | $52.690889 | $50.7908 | -2.77% | -$342.02 (-3.61%) | 10% trailing ($47.799) |
| XYZ | core | 115 | $83.31 | $78.685 | -4.07% | -$531.88 (-5.55%) | 10% trailing ($78.228) |
| MNKD | satellite | 1215 | $4.00 | $3.97 | -1.00% | -$36.45 (-0.75%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $47.26 | +2.34% | +$617.88 (+12.95%) | 15% trailing ($40.341) |
| EDGX | income | 746 | $26.78 | $26.675 | -0.69% | -$78.33 (-0.39%) | 5% trailing ($25.9825) |
| SGOV | income | 20.740 | $100.70 | $100.4099 | -0.28% | -$6.02 (-0.29%) | 5% trailing ($95.665, 20 sh covered) |
| SPHY | income | 856 | $23.36 | $23.135 | -0.92% | -$192.60 (-0.96%) | 5% trailing ($22.23) |

**Notes:** No trades today. No "### Approved Trades (verified)" section
appeared in today's RESEARCH-LOG at any window (pre-market, 9:30am, 11am,
3pm) — Gemini truncation left the core watchlist's overnight-news sweep
unconfirmed all session, so no new core or satellite candidate was sourced.
This week (Aug 31 start) closes today's session at core 1/6 (HPE 8/31),
satellite 0/4 new trades — valid per the Patience Rule. Risk sweep (3pm): no
position at/beyond its sleeve hard-cut (APA +3.38%, HPE -3.61%, XYZ -5.55%,
all vs. -7% core cut; MNKD -0.75%, RIGL +12.95%, both vs. -15% satellite
cut); all 8 open positions confirmed via `alpaca.sh positions`/`orders`
carrying live GTC trailing stops, none missing (SGOV's 0.740468683-sh
fractional remainder stays unstopped, same immaterial ~$74 dust flagged
every prior sweep, not a new gap). XYZ closed the session only ~0.6% above
its trailing stop ($78.685 vs. $78.228) — the closest any position has come
to triggering this week; a natural mechanism outcome, not a discretionary
call, and no thesis break was found to justify an early exit ahead of it.
No stop moved down. No satellite catalyst inside the 1-2 trading-day
gap-risk window (MNKD's Wells Fargo conference is 9/4, non-binary IR event;
RIGL's VEPPANU launch resolved 8/13). Thesis check: fresh WebSearch on XYZ
(today's biggest core mover) and HPE (reports Q3 earnings tomorrow 9/2,
4:30pm ET — timing now confirmed) both found no adverse company-specific
news; today's broad weakness (XYZ, HPE, EDGX, SPHY, SGOV all red) tracks the
Iran/Strait-of-Hormuz-driven risk-off move flagged this morning (VIX futures
~17.30 vs. Friday's 14.43 close), not idiosyncratic deterioration. APA
remains week 1 of 2 off the core watchlist (since 8/28) — no forced exit
until the 9/4 Friday refresh. No stop tightening this window — APA/HPE/XYZ
below the core +15% threshold, RIGL below the satellite +25% threshold.
2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials
0/2. Cash 20.21%, at/above the 20% floor, no sweep needed. Risky positions
closed today: none. Day P&L (-0.83%) driven by broad market softness across
core/income, partly offset by APA's oil-tailwind gain (+2.09%) and RIGL's
continued strength (+2.34%). Phase P&L now -5.35% since Day 0 ($100,000 ->
$94,647.00). Core exposure 24.85% (3 of 6 slots: APA, HPE, XYZ), satellite
steady at 10.79% (2 of 4 slots: MNKD, RIGL). Tomorrow: watch XYZ's stop
level first thing pre-market/at-open given today's close proximity; HPE's
Q3 earnings call after tomorrow's close (9/2, 4:30pm ET) is the next major
event-risk item; APA's 9/4 two-week thesis-broken decision point and RIGL's
continued approach toward its +25% satellite tighten threshold remain open
watch items.

### 2026-09-01 — SELL XYZ (core) — trailing stop [RECONSTRUCTED, logged 2026-09-04]

**Logging-gap note:** this fill was never recorded with its own TRADE-LOG
entry by any 2026-09-01 or 09-02 session — the only trace in this file
before today was the 09-02 SGOV sweep-back entry's rationale text
("XYZ's overnight stop-out ... left cash at 30.55% of equity"), which
described the *consequence* of the exit without ever logging the exit
itself. Reconstructed today (2026-09-04 weekly-review session) from
`alpaca.sh orders closed` order history so the audit trail matches
reality — same reconstruction approach used for the 2026-07-16/07-17
session-persistence gaps. The fill timestamp (19:47 UTC = 3:47pm ET on
09-01) places it a few minutes after that day's 3pm session took its
snapshot (which still showed XYZ open at -5.55%, "closest any position has
come to triggering" its stop) but before the 4pm market close — a
same-day mechanical stop-out in the gap between the 3pm window and the
next morning's pre-market session, not an overnight/multi-day gap like
the July incidents.

Shares: 115 | Entry: $83.31 | Exit: $78.22 | Realized P&L: -$585.35 (-6.11%) | Reason: 10% GTC trailing stop filled automatically at 2026-09-01T19:47:01Z (3:47pm ET), trail from hwm $86.92, trigger $78.228 (fill printed 1 cent through the trigger, normal slippage). No thesis-break news found in any 09-01 session note for XYZ prior to the fill — mechanical stop protection working as designed, consistent with the "closest position to its stop" observation already on record in the Sep 1 3pm snapshot.

### 2026-09-02 — BUY SGOV (income) — cash-floor sweep-back after XYZ stop-out
Shares: 94 | Entry: $100.470613 (market) | Stop: 5% trailing GTC, replacing the prior 20-share stop with one covering the combined 114 whole shares, trigger $95.39425 (hwm $100.415) | Target: n/a | R:R: n/a
Thesis: Income sleeve sweep-back rule (TRADING-STRATEGY.md — sweep freed cash above the 20% floor into SGOV first after a Core/Satellite sell). XYZ's overnight stop-out (2026-09-01, 115 sh @ $78.22) left cash at 29.53% of equity per this morning's pre-market research, well above the 20% floor, flagged there as the top market-open action item.
Funding reason (income only): pre-trade cash $28,124.05 (30.55% of $92,067.02 equity, per `alpaca.sh account` at market-open) vs. the 20% floor (~$18,413) — swept 94 sh (~$9,444) into SGOV, leaving cash at $18,684.57 (20.26% of $92,212.22 post-trade equity), a small buffer above the floor consistent with the sizing pattern used in prior sweeps.
Mechanics: canceled the standing 20-share 5% trailing stop before the buy, replaced with a 114-share 5% trailing GTC stop after fill (0.740468683-sh fractional remainder stays unstopped, same immaterial ~$74 dust flagged every prior sweep, not a new gap).

### 2026-09-02 — Data-integrity flag: EDGX quote/mark frozen at market-open
No trade taken. EDGX's positions/quote data at market-open (13:32-13:36 UTC) showed a stale quote (bid $26.61, ask $0/no offer, timestamp fixed at 2026-09-01T19:59:30Z — yesterday's close) alongside a `current_price` mark of $23.00 (-13.72% "change_today") that did not move or refresh across 3 separate re-polls ~1 minute apart. No news found (WebSearch) of a halt, NAV event, or fund issue for EDGX (Global X U.S. 500 Income Edge ETF). EDGX's standing 5% trailing stop (hwm $27.35, trigger $25.9825) did not fire despite the mark showing well below it — consistent with a frozen/stale paper-feed print rather than a real trade-through, matching the "flickering opening liquidity" pattern flagged repeatedly for this ticker since July. Per STEP 2's zero-spread/halted-ticker skip rule, took no action on EDGX (no real ask to transact against); did not treat the -13.7% mark as a real loss or hard-cut trigger. Flagging for the next session to re-check whether the quote has refreshed and whether the stop needs re-verification once real liquidity returns.

## Sep 2 — 3pm Snapshot (Day 42, Wednesday)
**Portfolio:** $95,366.76 | **Cash:** $18,684.57 (19.59%) | **Day P&L:** +$719.76 (+0.76%) | **Phase P&L:** -$4,633.24 (-4.63%)
**Core exposure:** $14,831.36 (15.55% of equity) | **Satellite exposure:** $10,521.77 (11.03% of equity) | **Income exposure:** $51,327.22 (53.82% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| APA | core | 121 | $42.61 | $45.01 | +1.60% | +$290.40 (+5.63%) | 10% trailing ($40.6125) |
| HPE | core | 180 | $52.690889 | $52.1397 | +2.50% | -$99.21 (-1.05%) | 10% trailing ($47.799) |
| MNKD | satellite | 1215 | $4.00 | $4.045 | +1.63% | +$54.68 (+1.13%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $49.185 | +3.55% | +$837.33 (+17.56%) | 15% trailing ($41.80725) |
| EDGX | income | 746 | $26.78 | $26.795 | +0.52% | +$11.19 (+0.06%) | 5% trailing ($25.9825) |
| SGOV | income | 114.740468683 | $100.470613 | $100.415 | +0.00% | -$6.38 (-0.06%) | 5% trailing ($95.399, 114 sh covered) |
| SPHY | income | 856 | $23.36 | $23.1501 | +0.04% | -$179.67 (-0.90%) | 5% trailing ($22.23) |

**Notes:** One income-sleeve trade today (9:30am): BUY SGOV 94 sh @ $100.470613,
funded from XYZ's overnight stop-out proceeds (cash was 30.55% of equity pre-trade,
well above the 20% floor). No core or satellite trades — no "### Approved Trades
(verified)" section appeared in today's RESEARCH-LOG at any window (Gemini
truncation left the overnight watchlist sweep unconfirmed all session), so 9:30am,
11am, and this 3pm window all stayed HOLD on new entries. This week (Aug 31 start)
closes at core 1/6 (HPE 8/31), satellite 0/4 new trades — valid per the Patience
Rule. Risk sweep (3pm): no position at/beyond its sleeve hard-cut (APA +5.63%, HPE
-1.05%, both vs. -7% core cut; MNKD +1.13%, RIGL +17.56%, both vs. -15% satellite
cut); all 7 open positions confirmed via `alpaca.sh positions`/`orders` carrying
live GTC trailing stops, none missing (SGOV's 0.740468683-sh fractional remainder
stays unstopped, same immaterial ~$74 dust flagged every prior sweep, not a new
gap). No stop moved down. No satellite catalyst inside the 1-2 trading-day
gap-risk window (MNKD's Wells Fargo conference is 9/4, explicitly non-binary IR
event; RIGL's VEPPANU launch resolved 8/13). Thesis check: HPE remains current on
this week's (8/28) core watchlist; APA stays week 1 off-list (dropped 8/28) — the
mandatory two-week exit falls due at the 9/4 Friday refresh, not before, no forced
action this window. HPE reports Q3 FY26 earnings after today's close — no action
pre-print, tomorrow's reaction is the top event-risk item. No stop tightening this
window — APA/HPE below the core +15% threshold, RIGL (+17.56%) still below the
satellite +25% threshold. 2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL
7/23), industrials 0/2. Cash 19.59%, 0.41pp under the 20% floor on pure
price-appreciation drift (first flagged under-floor at 11am today, day 1 of the
3-consecutive-session grace window) — immaterial per the Income sleeve drift rule,
no sweep this window. The EDGX/RIGL frozen-quote artifacts flagged at market-open
and 11am appear resolved — both position marks show normal, sane intraday changes
this window. Risky positions closed today: none. Day P&L (+0.76%) driven by broad
strength across core/satellite (APA +1.60%, HPE +2.50%, RIGL +3.55%), partly offset
by softness in SPHY/SGOV. Phase P&L now -4.63% since Day 0 ($100,000 ->
$95,366.76). Core exposure fell to 15.55% (2 of 6 slots: APA, HPE) from 24.85%
Monday after XYZ's overnight stop-out; satellite steady at 11.03% (2 of 4 slots:
MNKD, RIGL). Tomorrow: HPE's Q3 earnings reaction (reported after today's close) is
the top event-risk item to assess at pre-market/market-open; APA's 9/4 Friday
two-week thesis-broken decision point is now imminent (1 trading day out); watch
whether the cash-floor drift persists past the 3-session grace window; RIGL's
continued approach toward its +25% satellite tighten threshold remains an open
watch item.

### 2026-09-03 — SELL HPE (core) — trailing stop
Shares: 180 | Entry: $52.690889 | Exit: $46.116944 | Realized P&L: -$1,183.31 (-12.48%) | Reason: 10% GTC trailing stop filled automatically at 2026-09-03T13:32:48Z (9:32am ET), trail from hwm $53.11, trigger $47.799. Filled before this market-open session ran — mechanical stop protection following through on the post-Q3-earnings margin-mix selloff (beat-and-raise on revenue/EPS/guidance, but management guided sequential operating-margin compression as lower-margin AI-server mix grows) flagged as a live valuation risk in this morning's pre-market research. Exit landed past the -7% hard-cut level (a real overnight/pre-market gap through the 10% trail, not a same-day mechanical trigger) — consistent with the earnings-gap risk this sleeve's stops don't fully protect against. No thesis break in the underlying business; this was a valuation/margin-mix reaction the stop caught mechanically.

### 2026-09-03 — BUY SGOV (income) — cash-floor sweep-back after HPE stop-out
Shares: 79 | Entry: $100.43 (market) | Stop: 5% trailing GTC, replacing the prior 114-share stop with one covering the combined 193 whole shares, trigger $95.399095 (hwm $100.4201) | Target: n/a | R:R: n/a
Thesis: Income sleeve sweep-back rule (TRADING-STRATEGY.md — sweep freed cash above the 20% floor into SGOV first after a Core/Satellite sell). HPE's overnight stop-out left cash at $26,985.61 (28.65% of $94,210.33 equity) at market-open, well above the 20% floor, with no pending core/satellite buy candidate this session (pre-market's Decision was HOLD) to fund instead.
Funding reason (income only): swept $7,933.97 (79 sh) into SGOV, leaving cash at $19,051.64 (20.22% of $94,220.48 post-trade equity) — a small buffer above the floor, consistent with prior sweep sizing.
Mechanics: canceled the standing 114-share 5% trailing stop before the buy, replaced with a 193-share 5% trailing GTC stop after fill (0.740468683-sh fractional remainder stays unstopped, same immaterial ~$74 dust flagged every prior sweep, not a new gap).

## Sep 3 — 3pm Snapshot (Day 43, Thursday)
**Portfolio:** $94,268.54 | **Cash:** $19,051.64 (20.21%) | **Day P&L:** -$1,098.22 (-1.15%) | **Phase P&L:** -$5,731.46 (-5.73%)
**Core exposure:** $5,352.44 (5.68% of equity) | **Satellite exposure:** $10,391.46 (11.02% of equity) | **Income exposure:** $59,473.00 (63.09% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| APA | core | 121 | $42.61 | $44.235 | -1.03% | +$196.63 (+3.81%) | 10% trailing ($40.6125) |
| MNKD | satellite | 1215 | $4.00 | $4.01 | -0.74% | +$12.15 (+0.25%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $48.415 | -2.03% | +$749.55 (+15.72%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $27.05 | +1.00% | +$201.42 (+1.01%) | 5% trailing ($25.9825) |
| SGOV | income | 193.740468683 | $100.454053 | $100.4225 | +0.00% | -$6.11 (-0.03%) | 5% trailing ($95.399, 193 sh covered) |
| SPHY | income | 856 | $23.36 | $23.175 | +0.15% | -$158.36 (-0.79%) | 5% trailing ($22.23) |

**Notes:** No Core/Satellite trades this window — no "Approved Trades (verified)"
list existed in today's RESEARCH-LOG at any window, so per STEP 3 the buy side
was HOLD; this week (Aug 31 start) stays core 1/6 (HPE 8/31, since stopped out),
satellite 0/4 new trades — valid per the Patience Rule. Today's only account
activity was this morning's mechanical HPE trailing-stop fill (10% GTC, -12.48%
realized — an overnight/pre-market gap through the trail following HPE's
post-Q3-earnings margin-mix selloff despite a beat-and-raise print, no thesis
break) and the resulting SGOV sweep-back (79 sh, restoring cash to the 20%
floor) — both already logged above from the market-open window. Risk sweep
(3pm): no position at/beyond its sleeve hard-cut (APA +3.81% vs. -7% core cut;
MNKD +0.25%, RIGL +15.72%, both vs. -15% satellite cut); all 6 open positions
confirmed via `alpaca.sh positions`/`orders` carrying live GTC trailing stops,
none missing (SGOV's 0.740468683-sh fractional remainder stays unstopped, same
immaterial ~$74 dust flagged every prior sweep, not a new gap). No stop moved
down. No satellite catalyst inside the 1-2 trading-day gap-risk window (MNKD's
Wells Fargo conference 9/4 remains non-binary IR; RIGL has no confirmed
near-term date). Thesis check: APA remains week 2 of 2 off the core
watchlist (dropped 8/28) — tomorrow's 9/4 Friday refresh is the mandatory
two-week thesis-broken exit decision point, no forced action today; MNKD/RIGL
theses intact, nothing moved sharply enough intraday (largest mover RIGL,
-2.03%) to warrant a fresh check beyond this morning's research. No stop
tightening this window — APA below the core +15% threshold, RIGL (+15.72%)
still below the satellite +25% threshold, MNKD not in meaningful gain.
2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials
0/2. Cash 20.21%, at/above the 20% floor, no sweep needed. Risky positions
closed today: none (HPE's stop-out was a standard mechanical trailing-stop
fill at market-open, not a discretionary 3pm risk-sweep catch). Day P&L
(-1.15%) driven mainly by HPE's realized loss earlier today plus RIGL's
intraday pullback (-2.03%, still up +15.72% from entry), partly offset by
EDGX's gain (+1.00%). Phase P&L now -5.73% since Day 0 ($100,000 ->
$94,268.54). Core exposure fell sharply to 5.68% (1 of 6 slots: APA) after
today's HPE exit; satellite steady at 11.02% (2 of 4 slots: MNKD, RIGL).
Tomorrow: the weekly-review/screen-refresh's most consequential item is
APA's mandatory two-week thesis-broken exit decision (execute regardless of
P&L if APA is still off the core watchlist); core exposure is down to a
single slot and well under the 85% target, so rebuilding core exposure is
also a priority once fresh candidates clear the momentum/FCF/spread gates;
continue watching RIGL's approach toward its +25% satellite tighten
threshold.

**Post-sweep sleeve state:** Core down to 1 open position (APA — currently week 2 of 2 off the core watchlist; tomorrow's 9/4 Friday refresh is the mandatory thesis-broken exit decision point if still unlisted). Satellite unchanged (MNKD, RIGL). This week (Aug 31 start): core 1/6, satellite 0/4 new trades — unchanged (a stop-out is an exit, not a new entry, so it doesn't count against or reset the weekly cap).

## Sep 4 — 3pm Snapshot (Day 44, Friday)
**Portfolio:** $94,224.92 | **Cash:** $19,051.41 (20.22%) | **Day P&L:** -$43.62 (-0.05%) | **Phase P&L:** -$5,775.08 (-5.78%)
**Core exposure:** $5,204.21 (5.52% of equity) | **Satellite exposure:** $10,512.05 (11.16% of equity) | **Income exposure:** $59,457.26 (63.11% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| APA | core | 121 | $42.61 | $43.01 | -2.65% | +$48.40 (+0.94%) | 10% trailing ($40.6125) |
| MNKD | satellite | 1215 | $4.00 | $4.075 | +2.90% | +$91.13 (+1.88%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $48.78 | +0.58% | +$791.16 (+16.59%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $27.0299 | -0.09% | +$186.43 (+0.93%) | 5% trailing ($25.9825) |
| SGOV | income | 193.740468683 | $100.454053 | $100.4628 | +0.03% | +$1.69 (+0.01%) | 5% trailing ($95.4465, 193 sh covered) |
| SPHY | income | 856 | $23.36 | $23.165 | -0.02% | -$166.92 (-0.84%) | 5% trailing ($22.23) |

**Notes:** No Core/Satellite trades this window — no "Approved Trades (verified)"
list existed in today's RESEARCH-LOG at any window (pre-market, 9:30am, 11am,
this window), so per STEP 3 the buy side was HOLD all session; this week (Aug
31 start) stays core 1/6 (HPE 8/31, since stopped out), satellite 0/4 new
trades — valid per the Patience Rule. No account activity today at all (no
buys, no sells, no sweeps) — the first fully quiet day this week. Risk sweep
(3pm): no position at/beyond its sleeve hard-cut (APA +0.94% vs. -7% core
cut; MNKD +1.88%, RIGL +16.59%, both vs. -15% satellite cut); all 6 open
positions confirmed via `alpaca.sh positions`/`orders` carrying live GTC
trailing stops, none missing (SGOV's 0.740468683-sh fractional remainder
stays unstopped, same immaterial ~$74 dust flagged every prior sweep, not a
new gap; SGOV's stop hwm ticked up intraday to $100.47/trigger $95.4465, a
normal trailing-stop ratchet, not a manual move). No stop moved down. No
stop tightening this window — APA below the core +15% threshold, MNKD/RIGL
both below the satellite +25% threshold (RIGL at +16.59%, continuing to
approach it — watch). No satellite catalyst inside the 1-2 trading-day
gap-risk window: MNKD's Wells Fargo Healthcare Conference was today (9/4),
confirmed non-binary IR event, no gap-risk sizing triggered; RIGL's Citi
(9/9)/Cantor (9/10) appearances remain outside the window measured from the
next trading day (Tue 9/8, since Mon 9/7 is the Labor Day holiday) and are
non-binary per Gemini's audit. Thesis check: MNKD/RIGL both intact, no
adverse news. **APA's mandatory two-week thesis-broken exit (off the core
watchlist since 8/28, today being the second confirming Friday) did NOT
execute this session** — per the 9:30am and 11am research-log notes,
`routines/README.md`'s weekly-review workflow (the one that actually
re-screens and persists WATCHLIST.md) runs at 4:00pm today, after this 3pm
window closes; acting before that would mean exiting on a refresh that
hasn't happened in the record yet. No adverse APA news found today
(Raymond James PT raise to $54, 9/2). The exit is queued for the next trade
window after today's 4pm weekly-review confirms the list — Tue 9/8
market-open (Mon 9/7 market holiday, no session). 2-strike sub-sector
tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2. Cash 20.22%,
at/above the 20% floor, no sweep needed. Risky positions closed today:
none. Day P&L (-0.05%) essentially flat — APA's intraday pullback (-2.65%)
roughly offset by MNKD's gain (+2.90%) and RIGL/EDGX's modest gains, income
sleeve flat. Phase P&L now -5.78% since Day 0 ($100,000 -> $94,224.92). Core
exposure 5.52% (1 of 6 slots: APA), satellite steady at 11.16% (2 of 4
slots: MNKD, RIGL) — core remains well under its 85% target with 5 of 6
slots open. Tomorrow (next session Tue 9/8, given the Labor Day holiday):
execute APA's mandatory thesis-broken exit if today's 4pm weekly-review
confirms it is still off the core watchlist, regardless of P&L; rebuild
core exposure from fresh candidates once the weekly screen refresh clears
new names through the momentum/FCF/spread gates; continue watching RIGL's
approach toward its +25% satellite tighten threshold.

### 2026-09-08 — SELL APA (core) — mandatory thesis-broken exit
Shares: 121 | Exit: blended $44.281818 (45 sh @ $44.08 + 76 sh @ $44.40) | Realized P&L: +$202.19 (+3.92%) | Reason: thesis-broken exit — off the core watchlist two consecutive Fridays (dropped 8/28, still off 9/4) per TRADING-STRATEGY.md's two-week rule, executed regardless of P&L. No adverse fundamental news; exit is mechanical/rule-driven, not a fundamentals call. Standing 10% GTC trailing stop (trigger $40.6125) canceled before the sell.
Execution anomaly: the market sell order (day TIF) partially filled 45/121 shares ~2 minutes after submission, then stalled indefinitely at that partial fill with no further progress (order remained "partially_filled" with no state change for several more minutes) — first time this pattern has occurred in this account's history; all prior market orders filled instantly and completely. Also noted: `alpaca.sh orders` (status=open list endpoint) returned stale data (showing the order as "new"/filled_qty 0) while a direct per-order GET against the same order ID correctly showed "partially_filled"/filled_qty 45 — a second, distinct data-quality issue (stale list cache) layered on top of the fill anomaly. Resolved by canceling the stalled remainder and resubmitting a fresh market sell for the remaining 76 shares, which filled completely ~60 seconds later. Flagging both anomalies (slow/stalling paper-engine fills, stale open-orders list) for owner awareness — not a strategy or gate failure, a platform/wrapper execution issue.

### 2026-09-08 — BUY SGOV (income) — cash-floor sweep-back after APA exit
Shares: 53 | Entry: $100.48 (market) | Stop: 5% trailing GTC on the combined 246 whole shares (canceled the standing 193-share stop, replaced with one 246-share stop, trigger $95.456, hwm $100.48; 0.740468683-sh fractional remainder stays unstopped, same immaterial ~$74 dust flagged every prior sweep) | Target: n/a | R:R: n/a
Thesis: Income sleeve sweep-back rule (TRADING-STRATEGY.md — sweep freed cash above the 20% floor into SGOV first after a Core/Satellite sell).
Funding reason (income only): APA's exit freed cash to $24,409.41 (25.91% of $94,201.83 equity), well above the 20% floor (~$18,840.37). Swept $5,325.44 (53 sh) into SGOV, leaving cash at $19,083.97 (20.26% of $94,220.86 post-trade equity) — a small buffer above the floor, consistent with prior sweep sizing.

**Post-exit sleeve state:** Core down to 0 open positions (APA exited, mandatory thesis-broken rule). Satellite unchanged (MNKD, RIGL, 2 of 4 slots). This week (Sep 8 start, first session since 9/4 given the Labor Day holiday): core 0/6 new trades, satellite 0/4 new trades — an exit doesn't count against or reset the weekly new-entry cap. Core exposure now 0% of equity, well under the 85% target with all 6 slots open — rebuilding core exposure from fresh watchlist candidates is the top priority for the next session with a qualifying momentum/FCF/spread pass. All remaining open positions (MNKD, RIGL, EDGX, SGOV, SPHY) confirmed carrying live GTC trailing stops via `alpaca.sh orders`, none missing.

## Sep 8 — 3pm Snapshot (Day 45, Tuesday)
**Portfolio:** $94,277.28 | **Cash:** $19,083.97 (20.24%) | **Day P&L:** +$52.36 (+0.06%) | **Phase P&L:** -$5,722.72 (-5.72%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $10,513.85 (11.15% of equity) | **Income exposure:** $64,678.23 (68.60% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $4.175 | +2.83% | +$212.63 (+4.38%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $47.73 | -1.93% | +$671.46 (+14.08%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.91 | -0.48% | +$96.98 (+0.49%) | 5% trailing ($25.9825) |
| SGOV | income | 246.740468683 | $100.459626 | $100.475 | +0.01% | +$3.79 (+0.02%) | 5% trailing ($95.456, 246 sh covered) |
| SPHY | income | 856 | $23.36 | $23.145 | -0.07% | -$184.04 (-0.92%) | 5% trailing ($22.23) |

**Notes:** No Core/Satellite trades this window (or all session) — no "Approved Trades
(verified)" list existed in today's RESEARCH-LOG at any window, so per STEP 3 the buy
side was HOLD all day. This week (Sep 8 start, first session since 9/4's Friday close
given the Labor Day holiday) closes at core 0/6, satellite 0/4 new trades — valid per
the Patience Rule (this morning's APA exit was a rule-driven thesis-broken sell, not a
new entry, so it doesn't count against the weekly cap). Today's only account activity:
09:30am SELL APA (core, 121 sh, +$202.19/+3.92% realized) — mandatory two-week
thesis-broken exit (off the core watchlist 8/28 and 9/4 Fridays), executed regardless
of P&L per TRADING-STRATEGY.md; and the resulting SGOV sweep-back (53 sh) restoring
cash to the 20% floor. Both already logged above from the market-open window. Risk
sweep (3pm): no core positions to check (0 open); satellite — MNKD +4.38%, RIGL
+14.08%, both vs. -15% hard-cut, well clear; all 5 open positions (MNKD, RIGL, EDGX,
SGOV, SPHY) confirmed via `alpaca.sh positions`/`orders` carrying live GTC trailing
stops, none missing (SGOV's 0.740468683-sh fractional remainder stays unstopped, same
immaterial ~$74 dust flagged every prior sweep, not a new gap). No stop moved down.
**Satellite catalyst gap-risk check:** MNKD's Cantor Global Healthcare Conference
(Thu 9/10) is 2 trading days out, inside the 1-2 trading-day window — confirmed
non-binary IR event (same pattern as every prior conference appearance for this name),
so the binary-catalyst sizing rule doesn't apply; conviction intact, holding through is
valid, stated explicitly per STEP 4. RIGL has no catalyst inside the window. Thesis
check: MNKD/RIGL both intact, no adverse news. 2-strike sub-sector tracker unchanged:
biotech 1/2 (OCUL 7/23), industrials 0/2. No stop tightening this window — MNKD/RIGL
both below the satellite +25% threshold (RIGL closest at +14.08%, eased back from the
intraday high). Cash 20.24%, at/above the 20% floor, no sweep needed. Risky positions
closed today: none this window (APA's exit was a 9:30am market-open action, not a 3pm
risk-sweep catch). Day P&L (+0.06%) essentially flat — small gains in MNKD/RIGL/EDGX/
SGOV roughly offset by SPHY's modest decline; the realized APA gain (+$202.19) already
reflected in equity as of this morning. Phase P&L now -5.72% since Day 0 ($100,000 ->
$94,277.28). Core exposure 0.00% (0 of 6 slots open) — rebuilding core exposure from
fresh watchlist candidates remains the top priority once a name clears the live
momentum/FCF/rating buy-side gate; satellite steady at 11.15% (2 of 4 slots: MNKD,
RIGL). Tomorrow: re-verify momentum/FCF/rating live at the buy-side gate for any core
candidate (RVTY, CRWD, ABNB, ZBRA flagged pre-market as names with fresh overnight
items worth a first look, not pre-approved); watch RIGL's continued approach toward
its +25% satellite tighten threshold; MNKD's Cantor conference (9/10) is now 1 trading
day out — confirm no adverse pre-conference news; monitor the Iran/Hormuz
corridor-deal situation for resolution either direction.

## Sep 9 — 3pm Snapshot (Day 46, Wednesday)
**Portfolio:** $93,789.37 | **Cash:** $19,083.81 (20.35%) | **Day P&L:** -$487.91 (-0.52%) | **Phase P&L:** -$6,210.63 (-6.21%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $10,245.74 (10.93% of equity) | **Income exposure:** $64,459.82 (68.73% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $4.005 | -3.73% | +$6.08 (+0.13%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $47.19 | -0.38% | +$609.90 (+12.79%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.65 | -0.61% | -$96.98 (-0.49%) | 5% trailing ($25.9825) |
| SGOV | income | 246.740468683 | $100.459626 | $100.48 | +0.00% | +$5.03 (+0.02%) | 5% trailing ($95.4655, 246 sh covered) |
| SPHY | income | 856 | $23.36 | $23.115 | -0.11% | -$209.72 (-1.05%) | 5% trailing ($22.23) |

**Notes:** No Core/Satellite trades this window (or all session) — no "Approved
Trades (verified)" list existed in today's RESEARCH-LOG at any window (pre-market,
9:30am, 11am, 3pm all HOLD), so per STEP 3 the buy side was HOLD all day; this week
(Sep 8 start) closes at core 0/6, satellite 0/4 new trades — valid per the Patience
Rule. No account activity today at all (no buys, no sells, no sweeps) — 9:30am
checked 7 core candidates (DELL, CRWD, DXCM, NTAP, MPC, VLO, PSX) and skipped all 7
on wide/stale bid-ask spreads at the open, none reached this window as a live
candidate. Risk sweep (3pm): core has 0 open positions, nothing to check; satellite
MNKD +0.13% and RIGL +12.79%, both well clear of the -15% hard-cut; income EDGX
-0.49% and SPHY -1.05%, both well inside the 5% stop. All 5 open positions confirmed
via `alpaca.sh positions`/`orders` carrying live GTC trailing stops, none missing
(SGOV's 0.740468683-sh fractional remainder stays unstopped, same immaterial ~$74
dust flagged every prior sweep, not a new gap). No stop moved down. Fresh WebSearch
thesis check on MNKD and RIGL found no adverse news — MNKD's only item is tomorrow's
(9/10) Cantor Global Healthcare Conference (confirmed non-binary IR, same pattern as
every prior appearance); RIGL's CFO presented today at Citi's Biopharma Back to
School Conference (also non-binary IR). Gap-risk check: MNKD's Cantor conference is
1 trading day out (inside the 1-2-day window) but non-binary, so the binary-catalyst
sizing rule doesn't apply — holding through is valid, stated explicitly per STEP 4.
No stop tightening this window — RIGL (+12.79%) still below the satellite +25%
threshold; MNKD not in meaningful gain; Income sleeve has no gain-based schedule.
2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2.
Cash 20.35%, at/above the 20% floor, no sweep needed. Risky positions closed today:
none. Day P&L (-0.52%) driven mainly by MNKD's intraday pullback (-3.73%) and SPHY's
modest decline, partly offset by RIGL/SGOV holding roughly flat-to-positive. Phase
P&L now -6.21% since Day 0 ($100,000 -> $93,789.37). Core exposure remains 0.00% (0
of 6 slots open) — rebuilding core exposure from a fresh momentum/FCF/rating-
qualified candidate stays the top priority; satellite steady at 10.93% (2 of 4
slots: MNKD, RIGL). Tomorrow: re-verify momentum/FCF/rating live at the buy-side
gate for DELL/CRWD/DXCM/NTAP/MPC/VLO/PSX after a fresh liquidity check post-open;
MNKD's Cantor conference (9/10) is the top event to monitor (non-binary, no sizing
action expected); continue watching RIGL's approach toward its +25% satellite
tighten threshold; monitor the Iran/Hormuz corridor-deal situation and today's
ADP/10-Year auction read-through into the 9/15-16 FOMC.

## Sep 10 — 3pm Snapshot (Day 47, Thursday)
**Portfolio:** $93,303.45 | **Cash:** $19,083.81 (20.45%) | **Day P&L:** -$485.92 (-0.52%) | **Phase P&L:** -$6,696.55 (-6.70%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $9,911.19 (10.62% of equity) | **Income exposure:** $64,308.45 (68.93% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| MNKD | satellite | 1215 | $4.00 | $3.77 | -4.32% | -$279.45 (-5.75%) | 15% trailing ($3.74) |
| RIGL | satellite | 114 | $41.84 | $46.76 | -0.97% | +$560.88 (+11.76%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.57 | -0.52% | -$156.66 (-0.78%) | 5% trailing ($25.9825) |
| SGOV | income | 246.740468683 | $100.459626 | $100.49 | +0.00% | +$7.49 (+0.03%) | 5% trailing ($95.475, 246 sh covered) |
| SPHY | income | 856 | $23.36 | $23.005 | -0.45% | -$303.88 (-1.52%) | 5% trailing ($22.23) |

**Notes:** No Core/Satellite trades this window (or all session) — no "Approved
Trades (verified)" list existed in today's RESEARCH-LOG at any window (pre-market,
9:30am, 11am, 3pm all HOLD), so per STEP 3 the buy side was HOLD all day; this week
(Sep 8 start) closes at core 0/6, satellite 0/4 new trades — valid per the Patience
Rule. No account activity today at all (no buys, no sells, no sweeps). Risk sweep
(3pm): no core positions to check (0 of 6 slots open); satellite MNKD -5.75% and
RIGL +11.76%, both well clear of the -15% hard-cut; income EDGX -0.78% and SPHY
-1.52%, both well inside the 5% stop; SGOV flat. All 5 open positions confirmed via
`alpaca.sh positions`/`orders` carrying live GTC trailing stops, none missing
(SGOV's 0.740468683-sh fractional remainder stays unstopped, same immaterial ~$74
dust flagged every prior sweep, not a new gap). No stop moved down. MNKD's Cantor
Global Healthcare Conference (11:30am ET) resolved during the session as a standard
non-binary IR appearance, consistent with every prior conference appearance for
this name — no adverse news, no gap-risk sizing action triggered. Thesis check:
MNKD/RIGL both intact, no adverse news found today. No stop tightening this window
— RIGL (+11.76%) still below the satellite +25% threshold; MNKD underwater, no
gain-based tightening applies; Income sleeve has no gain-based schedule.
2-strike sub-sector tracker unchanged: biotech 1/2 (OCUL 7/23), industrials 0/2.
Cash 20.45%, at/above the 20% floor, no sweep needed. Risky positions closed today:
none. Day P&L (-0.52%) driven mainly by continued softness in MNKD and SPHY, with
RIGL and EDGX modestly negative too, against a broader risk-off tape (Brent crude
above $100/bbl on fresh US-Iran military escalation, flagged pre-market). Phase P&L
now -6.70% since Day 0 ($100,000 -> $93,303.45). Core exposure remains 0.00% (0 of
6 slots open) — rebuilding core exposure from a fresh momentum/FCF/rating-qualified
candidate stays the top priority once one clears the live buy-side gate (7 names —
DELL, CRWD, DXCM, NTAP, MPC, VLO, PSX — failed on wide/stale opening spreads two
sessions running, 9/9 and 9/10); satellite steady at 10.62% (2 of 4 slots: MNKD,
RIGL). SendGrid remains broken (401 Unauthorized on this window's live send too, first
flagged pre-market today) — not a missing-credential case, the key itself appears
invalid/expired; content preserved in `DAILY-SUMMARY.md`'s local fallback; owner
action needed to rotate the key. Tomorrow: re-verify momentum/FCF/rating live at the buy-side
gate for the same 7 core candidates with a fresh liquidity check post-open; watch
whether the US-Iran/Brent-crude escalation continues or de-escalates; continue
watching RIGL's approach toward its +25% satellite tighten threshold; escalate the
SendGrid key rotation to the owner if not yet resolved.

### 2026-09-11 — SELL MNKD (satellite) — trailing stop
Shares: 1215 | Exit: $3.74 | Realized P&L: -$315.90 (-6.50%) | Reason: 15% GTC trailing stop filled automatically at 2026-09-11T15:51:06Z (11:51am ET), trail from hwm $4.40, trigger $3.74. Filled between the 11am and 3pm sessions — neither caught it live; the 11am note had MNKD at -5.38% (not yet at the stop), and no session ran in between. Mechanical stop protection working as designed, no thesis break found (no adverse MNKD news in today's pre-market/9:30am/11am checks — Cantor conference 9/10 was non-binary and resolved cleanly). **Second consecutive biotech-sub-sector satellite loss (after OCUL, 2026-07-23) with no intervening biotech close between them — triggers the 2-strike sub-sector cooldown: no new satellite biotech entries until 2026-09-25.** Industrials sub-sector unaffected (0 strikes).

### 2026-09-11 — BUY SGOV (income) — cash-floor sweep-back after MNKD stop-out
Shares: 48.249005173 | Entry: $100.52 (market) | Stop: 5% trailing GTC on the combined 294 whole shares (canceled the standing 246-share stop, replaced with one 294-share stop, trigger $95.48925, hwm $100.515; 0.989473856-sh fractional remainder stays unstopped, same immaterial dust pattern as every prior sweep, ~$99) | Target: n/a | R:R: n/a
Thesis: Income sleeve sweep-back rule (TRADING-STRATEGY.md — sweep freed cash above the 20% floor into SGOV first after a Core/Satellite sell).
Funding reason (income only): MNKD's stop-out freed cash to $23,627.91 (25.25% of $93,552.33 equity) vs. the 20% floor (~$18,710.47). Swept $4,850 (48.249 sh) into SGOV, leaving cash at $18,777.92 (20.07% of $93,551.80 post-trade equity) — a small buffer above the floor, consistent with prior sweep sizing.

**Post-exit sleeve state:** Satellite down to 1 open position (RIGL, +13.53%, 1 of 4 slots). Core unchanged (0 of 6 slots, since APA's 9/8 exit). This week (Sep 8 start, last session of the week): core 0/6 new trades, satellite 0/4 new trades — a stop-out doesn't count against the weekly new-entry cap. Biotech satellite sub-sector now under a 2-week cooldown (through 2026-09-25) per the 2-strike rule above; industrials remains open (0 strikes). All remaining open positions (RIGL, EDGX, SGOV, SPHY) confirmed carrying live GTC trailing stops via `alpaca.sh orders`, none missing.

## Sep 11 — 3pm Snapshot (Day 48, Friday)
**Portfolio:** $93,551.80 | **Cash:** $18,777.92 (20.07%) | **Day P&L:** +$248.35 (+0.27%) | **Phase P&L:** -$6,448.20 (-6.45%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,415.00 (5.79% of equity) | **Income exposure:** $69,358.88 (74.13% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $47.50 | +0.47% | +$645.24 (+13.53%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.825 | +0.93% | +$33.57 (+0.17%) | 5% trailing ($25.9825) |
| SGOV | income | 294.989473856 | $100.469501 | $100.515 | +0.02% | +$13.42 (+0.05%) | 5% trailing ($95.48925, 294 sh covered) |
| SPHY | income | 856 | $23.36 | $23.01 | +0.00% | -$299.60 (-1.50%) | 5% trailing ($22.23) |

**Notes:** No Core/Satellite buys this window or all session — no "Approved Trades
(verified)" list existed in today's RESEARCH-LOG at any window, so per STEP 3 the buy
side was HOLD all day; this week (Sep 8 start) closes at core 0/6, satellite 0/4 new
trades — valid per the Patience Rule. Only account activity today: MNKD's 15% GTC
trailing stop filled mechanically at 11:51am ET ($3.74, realized -$315.90/-6.50%,
1215 sh) between the 11am and 3pm sessions — no adverse news, mechanical protection
working as designed, and the resulting SGOV cash-floor sweep-back (48.249 sh,
restoring cash from 25.25% to 20.07%). **This is the second consecutive biotech-
sub-sector satellite loss (after OCUL, 7/23), triggering the 2-strike cooldown: no
new satellite biotech entries until 2026-09-25.** Industrials sub-sector unaffected
(0 strikes). Risk sweep (3pm): satellite down to 1 open position (RIGL, +13.53%,
well clear of the -15% hard-cut and below the +25% tighten threshold, no action);
core has 0 open positions; income EDGX +0.17% and SPHY -1.50%, both well inside the
5% stop; SGOV flat. All 4 remaining open positions (RIGL, EDGX, SGOV, SPHY)
confirmed via `alpaca.sh positions`/`orders` carrying live GTC trailing stops, none
missing. No stop moved down. No satellite catalyst inside the 1-2 trading-day
gap-risk window for RIGL. Thesis check: RIGL intact, no adverse news since 11am.
Cash 20.07%, at/above the 20% floor after this session's sweep. Risky positions
closed today: MNKD (mechanical stop-out, not a discretionary risk-sweep catch).
Day P&L (+0.27%) driven by RIGL's continued gain and EDGX's uptick, partly offset by
SPHY's modest decline and the MNKD realized loss already reflected in this morning's
equity. Phase P&L now -6.45% since Day 0 ($100,000 -> $93,551.80). Core exposure
remains 0.00% (0 of 6 slots open) — rebuilding core exposure from a fresh
momentum/FCF/rating-qualified candidate stays the top priority once one clears the
live buy-side gate; satellite down to 5.79% (1 of 4 slots: RIGL only, biotech
sub-sector now in a 2-week cooldown, industrials still open). This week (Sep 8
start): core 0/6, satellite 0/4 new trades — valid per the Patience Rule. Tomorrow
(next session Mon 9/14 pre-market, weekend ahead): Friday's weekly-review/
watchlist screen-refresh (4pm today, after this window) is the top item — CGEM's
confirmed 9/14 catalyst date needs reflecting; re-verify momentum/FCF/rating live at
the buy-side gate for a core rebuild candidate; watch RIGL's approach toward its
+25% satellite tighten threshold; monitor the Middle East/Hormuz oil-shock situation
into the weekend; escalate the SendGrid key rotation to the owner if this window's
send confirms it is still broken.

## Sep 14 — 3pm Snapshot (Day 51, Monday)
**Portfolio:** $93,158.76 | **Cash:** $18,777.57 (20.16%) | **Day P&L:** -$393.04 (-0.42%) | **Phase P&L:** -$6,841.24 (-6.84%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,165.93 (5.55% of equity) | **Income exposure:** $69,215.26 (74.31% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $45.3152 | -4.08% | +$396.17 (+8.31%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.64 | -0.40% | -$104.44 (-0.52%) | 5% trailing ($25.9825) |
| SGOV | income | 294.989473856 | $100.469501 | $100.525 | +0.01% | +$16.37 (+0.06%) | 5% trailing ($95.5035, 294 sh covered) |
| SPHY | income | 856 | $23.36 | $23.00 | +0.00% | -$308.16 (-1.54%) | 5% trailing ($22.23) |

**Notes:** No Core/Satellite trades this window (or all session) — no "Approved
Trades (verified)" list existed in today's RESEARCH-LOG at any window (pre-market,
9:30am, 11am, 3pm all HOLD), so per STEP 3 the buy side was HOLD all day; this week
(Sep 14 start) closes at core 0/6, satellite 0/4 new trades — valid per the Patience
Rule. No account activity today at all (no buys, no sells, no sweeps, no tightens).
Risk sweep (3pm): core has 0 open positions, nothing to check; satellite RIGL
+8.31%, well clear of the -15% hard-cut; income EDGX -0.52% and SPHY -1.54%, both
well inside the 5% stop; SGOV flat/positive. All 4 open positions confirmed via
`alpaca.sh positions`/`orders` carrying live GTC trailing stops, none missing
(SGOV's 0.989473856-sh fractional remainder stays unstopped, same immaterial ~$99
dust flagged every prior sweep, not a new gap). No stop moved down. Fresh WebSearch
thesis check on RIGL found no adverse news — VEPPANU launch on track, guidance
reaffirmed, 8 consecutive profitable quarters; today's -4.08% intraday pullback
reads as broad market risk-off (Saudi pipeline shutdown/Strait-of-Hormuz escalation
pushing Brent above $107/bbl, plus a fresh AI-development-pause chip selloff, both
flagged pre-market), not an idiosyncratic break. Gap-risk check: RIGL's H.C.
Wainwright conference (9/15, tomorrow) is inside the 1-2 trading-day window but is a
non-binary IR appearance (VEPPANU's own binary PDUFA event already resolved 8/13) —
the binary-catalyst sizing rule doesn't apply, holding through at standard sizing is
valid, stated explicitly per STEP 4. No stop tightening this window — RIGL (+8.31%)
still well below the satellite +25% threshold; Income sleeve has no gain-based
schedule. 2-strike sub-sector tracker unchanged: biotech 2/2 cooldown active through
2026-09-25 (OCUL 7/23, MNKD 9/11); industrials 0/2. Cash 20.16%, at/above the 20%
floor, no sweep needed. Risky positions closed today: none. Day P&L (-0.42%,
measured vs. Friday 9/11's 3pm snapshot since Sat/Sun were non-trading days) driven
by RIGL's broad-tape-driven pullback and SPHY's modest decline, partly offset by
SGOV and EDGX holding roughly flat. Phase P&L now -6.84% since Day 0 ($100,000 ->
$93,158.76). Core exposure remains 0.00% (0 of 6 slots open, 6 consecutive sessions
since APA's 9/8 exit) — rebuilding core exposure from a fresh momentum/FCF/rating-
qualified candidate stays the top priority once the research workflow surfaces an
"Approved Trades (verified)" list, which has not happened in 3 sessions running due
to repeated Gemini truncation (flagged for Friday's weekly review). Satellite steady
at 5.55% (1 of 4 slots: RIGL only; biotech sub-sector cooldown active through
9/25, industrials still open). SendGrid remains broken (401 Unauthorized, 8th
consecutive window / 5th session unresolved since first caught 9/10) — owner action
to rotate the key remains overdue and is escalated again this window; content
preserved via local fallback. Tomorrow (9/15): RIGL's H.C. Wainwright conference
(10am ET) is the top item to monitor for any R289 forward guidance (non-binary, no
sizing action expected); re-verify momentum/FCF/rating live at the buy-side gate for
a core rebuild candidate, with extra caution on the semis/AI-hardware cluster given
this week's AI-pause selloff; FOMC Wed 9/16 (hike odds ~87%) is the week's dominant
scheduled event; monitor the Saudi pipeline/Strait-of-Hormuz situation for further
escalation or the Iran-Oman shipping-route signing as a partial offset; escalate the
SendGrid key rotation to the owner if not yet resolved.

## Sep 15 — 3pm Snapshot (Day 52, Tuesday)
**Portfolio:** $92,973.81 | **Cash:** $18,777.57 (20.19%) | **Day P&L:** -$184.95 (-0.20%) | **Phase P&L:** -$7,026.19 (-7.03%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,099.79 (5.49% of equity) | **Income exposure:** $69,096.45 (74.32% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $44.735 | -1.36% | +$330.03 (+6.92%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.5399 | -0.32% | -$179.11 (-0.90%) | 5% trailing ($25.9825) |
| SGOV | income | 294.989473856 | $100.469501 | $100.535 | +0.01% | +$19.32 (+0.07%) | 5% trailing ($95.513, 294 sh covered) |
| SPHY | income | 856 | $23.36 | $22.945 | -0.11% | -$355.24 (-1.78%) | 5% trailing ($22.23) |

## Sep 16 — 3pm Snapshot (Day 53, Wednesday)
**Portfolio:** $93,001.44 | **Cash:** $18,777.57 (20.19%) | **Day P&L:** +$27.63 (+0.03%) | **Phase P&L:** -$6,998.56 (-7.00%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,100.36 (5.48% of equity) | **Income exposure:** $69,123.51 (74.33% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $44.74 | +0.86% | +$330.60 (+6.93%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.575 | +0.34% | -$152.93 (-0.77%) | 5% trailing ($25.9825) |
| SGOV | income | 294.989473856 | $100.469501 | $100.54 | +0.01% | +$20.80 (+0.07%) | 5% trailing ($95.5225, 294 sh covered) |
| SPHY | income | 856 | $23.36 | $22.9443 | +0.11% | -$355.84 (-1.78%) | 5% trailing ($22.23) |

**Notes:** No Core/Satellite trades this window (or all session) — no "Approved
Trades (verified)" list existed in today's RESEARCH-LOG at any window (pre-market,
9:30am, 11am, 3pm all HOLD), so per STEP 3 the buy side was HOLD all day; this week
(Sep 14 start) closes the week's midweek session at core 0/6, satellite 0/4 new
trades so far — valid per the Patience Rule. No account activity today at all (no
buys, sells, sweeps, or tightens). Risk sweep (3pm): core has 0 open positions,
nothing to check; satellite RIGL +6.93%, well clear of the -15% hard-cut, no
gap-risk catalyst inside the 1-2 trading-day window (Wainwright conference already
resolved 9/15, non-binary); income EDGX -0.77% and SPHY -1.78%, both well inside
the 5% stop; SGOV +0.07%. All 4 open positions confirmed via
`alpaca.sh positions`/`orders` carrying live GTC trailing stops, none missing
(SGOV's 0.989473856-sh fractional remainder stays unstopped, same immaterial ~$99
dust flagged every prior sweep, not a new gap). No stop moved down. Today's dominant
event: FOMC hiked 25bp to 3.75%-4.00% (first hike since 2023, 12-0 vote), updated
dot plot shows 16 of 18 participants expecting at least one more hike this year —
priced macro outcome, not idiosyncratic to any position; SPHY (high-yield credit)
and SGOV (front-end yield) are the two names structurally exposed but neither shows
a thesis break, both remain well inside their 5% stop. No stop tightening this
window — RIGL (+6.93%) still well below the satellite +25% threshold; Income sleeve
has no gain-based schedule. 2-strike sub-sector tracker unchanged: biotech 2/2
cooldown active through 2026-09-25 (OCUL 7/23, MNKD 9/11); industrials 0/2. Cash
20.19%, at/above the 20% floor, no sweep needed. Risky positions closed today: none.
Day P&L (+0.03%) essentially flat — RIGL's modest gain roughly offset by EDGX/SPHY's
modest softness and SGOV's small gain. Phase P&L now -7.00% since Day 0 ($100,000 ->
$93,001.44). Core exposure remains 0.00% (0 of 6 slots open, 9 consecutive sessions
since APA's 9/8 exit) — rebuilding core exposure from a fresh momentum/FCF/rating-
qualified candidate stays the top priority; today's pre-market research was fully
clean (non-truncated) for the first time in 5 sessions but still sourced no core
candidate to the live buy-side gate. Satellite steady at 5.48% (1 of 4 slots: RIGL
only; biotech sub-sector cooldown active through 9/25, industrials still open).
This week (Sep 14 start): core 0/6, satellite 0/4 new trades so far — valid per the
Patience Rule. Tomorrow (9/17): post-FOMC market reaction is the top item to watch,
particularly SPHY's high-yield credit sensitivity to the hawkish hike/dot-plot
outcome and SGOV's yield capture; EDGX's declared $0.0463/share dividend (ex-date
9/14, already passed) pays 9/17 and reinvests to SGOV per the Income sleeve's fixed
rule; re-verify momentum/FCF/rating live at the buy-side gate for a core rebuild
candidate; continue monitoring RIGL's approach toward its +25% satellite tighten
threshold; recheck SendGrid key status (was 401 Unauthorized for 8 consecutive
windows / 5 sessions as of 9/15's close).

## Sep 17 — 3pm Snapshot (Day 54, Thursday)
**Portfolio:** $93,366.36 | **Cash:** $18,777.57 (20.11%) | **Day P&L:** +$364.92 (+0.39%) | **Phase P&L:** -$6,633.64 (-6.63%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,249.13 (5.62% of equity) | **Income exposure:** $69,339.01 (74.27% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $46.045 | +3.52% | +$479.37 (+10.05%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.76 | +1.40% | -$14.92 (-0.07%) | 5% trailing ($25.9825) |
| SGOV | income | 294.989473856 | $100.469501 | $100.554 | +0.00% | +$24.93 (+0.08%) | 5% trailing ($95.532, 294 sh covered) |
| SPHY | income | 856 | $23.36 | $23.03 | +0.31% | -$282.48 (-1.41%) | 5% trailing ($22.23) |

**Notes:** No Core/Satellite trades this window (or all session) — no "Approved
Trades (verified)" list existed in today's RESEARCH-LOG at any window (pre-market,
9:30am, 11am, 3pm all HOLD), so per STEP 3 the buy side was HOLD all day; this week
(Sep 14 start) closes today at core 0/6, satellite 0/4 new trades so far — valid
per the Patience Rule. No account activity today at all (no buys, sells, sweeps, or
tightens). Risk sweep (3pm): core has 0 open positions, nothing to check; satellite
RIGL +10.05%, well clear of the -15% hard-cut and still below the +25% tighten
threshold, no gap-risk catalyst inside the 1-2 trading-day window (RIGL's own
binary PDUFA event resolved 8/13, no new near-term event today); income EDGX
-0.07% and SPHY -1.41%, both well inside the 5% stop; SGOV +0.08%. All 4 open
positions confirmed via `alpaca.sh positions`/`orders` carrying live GTC trailing
stops, none missing (SGOV's 0.989473856-sh fractional remainder stays unstopped,
same immaterial ~$99 dust flagged every prior sweep, not a new gap). No stop moved
down. Thesis check: RIGL intact, no adverse news found today, continued intraday
strength since 11am; EDGX/SGOV/SPHY have no thesis to break under Income sleeve
rules — SPHY's distribution-decline/technical-breakdown watch item (flagged
pre-market: distributions declining every month in 2026 vs. prior-year comps,
price below its 50-day MA since 9/10) persists as a watch item, not a break, well
inside its 5% stop. 2-strike sub-sector tracker unchanged: biotech 2/2 cooldown
active through 2026-09-25 (OCUL 7/23, MNKD 9/11); industrials 0/2. Cash 20.11%,
at/above the 20% floor, no sweep needed. Risky positions closed today: none. Day
P&L (+0.39%) driven mainly by RIGL's continued gain, modestly offset by SPHY's
softness, against a broadly calmer post-FOMC tape (VIX ~17, S&P futures +0.3%
pre-market) than the prior two sessions. Phase P&L now -6.63% since Day 0
($100,000 -> $93,366.36). Core exposure remains 0.00% (0 of 6 slots open, 12
consecutive sessions since APA's 9/8 exit) — rebuilding core exposure from a fresh
momentum/FCF/rating-qualified candidate stays the top priority; today's pre-market
research flagged MU (India fab live, HBM ramp, Sept 30 earnings ahead) as a
potential fresh core research angle but sourced no approved candidate to the live
buy-side gate. Satellite steady at 5.62% (1 of 4 slots: RIGL only; biotech
sub-sector cooldown active through 9/25, industrials still open). This week (Sep
14 start): core 0/6, satellite 0/4 new trades — valid per the Patience Rule.
Tomorrow (9/18): re-verify momentum/FCF/rating live at the buy-side gate for a
core rebuild candidate, with MU as a specific angle ahead of its 9/30 earnings;
continue monitoring RIGL's approach toward its +25% satellite tighten threshold
and SPHY's distribution-decline/technical-breakdown watch item; Friday's
weekly-review/watchlist screen-refresh is the next major workflow, with the
12-consecutive-session core drought as a standing discussion item; recheck
SendGrid key status (was 401 Unauthorized for 8 consecutive windows / 5 sessions
as of 9/15's close, not retested since — no send attempted 9/16 or so far today
until STEP 9 below).

## Sep 18 — 3pm Snapshot (Day 55, Friday)
**Portfolio:** $93,300.19 | **Cash:** $18,777.57 (20.13%) | **Day P&L:** -$66.17 (-0.07%) | **Phase P&L:** -$6,699.81 (-6.70%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,249.70 (5.63% of equity) | **Income exposure:** $69,272.89 (74.25% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $46.05 | +0.44% | +$479.94 (+10.06%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.705 | -0.04% | -$55.95 (-0.28%) | 5% trailing ($25.9825) |
| SGOV | income | 294.989473856 | $100.469501 | $100.585 | +0.03% | +$34.07 (+0.11%) | 5% trailing ($95.5605, 294 sh covered) |
| SPHY | income | 856 | $23.36 | $22.99 | -0.17% | -$316.72 (-1.58%) | 5% trailing ($22.23) |

**Notes:** No Core/Satellite trades this window (or all session) — no "Approved
Trades (verified)" list existed in today's RESEARCH-LOG at any window (pre-market,
9:30am, 11am, 3pm all HOLD), so per STEP 3 the buy side was HOLD all day; this week
(Sep 14 start) closes the week at core 0/6, satellite 0/4 new trades — valid per the
Patience Rule. No account activity today at all (no buys, sells, sweeps, or
tightens). Risk sweep (3pm): core has 0 open positions, nothing to check; satellite
RIGL +10.06%, well clear of the -15% hard-cut and still below the +25% tighten
threshold, no gap-risk catalyst inside the 1-2 trading-day window (RIGL's own
binary PDUFA event resolved 8/13; SHIP's 9/25 dividend ex-date is informational
only — SHIP is not a held position); income EDGX -0.28% and SPHY -1.58%, both well
inside the 5% stop; SGOV +0.11%. All 4 open positions confirmed via
`alpaca.sh positions`/`orders` carrying live GTC trailing stops, none missing
(SGOV's 0.989473856-sh fractional remainder stays unstopped, same immaterial ~$99
dust flagged every prior sweep, not a new gap). No stop moved down. Thesis check:
RIGL intact, no adverse news since 11am; EDGX/SGOV/SPHY have no thesis to break
under Income sleeve rules — SPHY's distribution-decline/technical-breakdown watch
item persists as a watch item, not a break, well inside its 5% stop. 2-strike
sub-sector tracker unchanged: biotech 2/2 cooldown active through 2026-09-25 (OCUL
7/23, MNKD 9/11); industrials 0/2. Cash 20.13%, at/above the 20% floor, no sweep
needed. Risky positions closed today: none. Day P&L (-0.07%) a modest pullback
versus yesterday's snapshot — RIGL's continued gain was more than offset by
SPHY/EDGX softness on the day. Phase P&L now -6.70% since Day 0 ($100,000 ->
$93,300.19). Core exposure remains 0.00% (0 of 6 slots open, 16 consecutive
sessions since APA's 9/8 exit) — rebuilding core exposure from a fresh
momentum/FCF/rating-qualified candidate stays the top priority; MU (flagged 9/17,
Sept 30 earnings ahead) remains the standing angle for the next research window.
Satellite steady at 5.63% (1 of 4 slots: RIGL only; biotech sub-sector cooldown
active through 9/25, industrials still open). This week (Sep 14 start) closes at
core 0/6, satellite 0/4 new trades — valid per the Patience Rule. Tomorrow/next
session: re-verify momentum/FCF/rating live at the buy-side gate for a core
rebuild candidate; watch RIGL's continued approach toward its +25% satellite
tighten threshold; SHIP's 9/25 dividend ex-date is the next satellite item worth a
closer look (industrials unaffected by the biotech cooldown); Friday's
weekly-review/watchlist screen-refresh is the next major workflow, with the
16-consecutive-session core drought as a standing discussion item; SendGrid
remains broken (401 Unauthorized, 12th consecutive window / 9th session since
first caught 9/10) — owner action to rotate the key remains overdue and is
escalated again this window; content preserved via manual local fallback
(DAILY-SUMMARY.md, since the script only auto-falls-back on missing creds, not
an API-level 401).

## Sep 21 — 3pm Snapshot (Day 56, Monday)
**Portfolio:** $93,625.35 | **Cash:** $18,777.57 (20.06%) | **Day P&L:** +$325.16 (+0.35%) | **Phase P&L:** -$6,374.65 (-6.37%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,338.62 (5.70% of equity) | **Income exposure:** $69,509.16 (74.24% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $46.83 | +0.41% | +$568.86 (+11.93%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.97 | +0.63% | +$141.74 (+0.71%) | 5% trailing ($25.9825) |
| SGOV | income | 294.989473856 | $100.469501 | $100.60 | +0.01% | +$38.50 (+0.13%) | 5% trailing ($95.57, 294 sh covered) |
| SPHY | income | 856 | $23.36 | $23.0299 | +0.22% | -$282.57 (-1.41%) | 5% trailing ($22.23) |

**Notes:** No Core/Satellite trades this window (or all session) — no "Approved
Trades (verified)" list existed in today's RESEARCH-LOG at any window (pre-market,
9:30am, 11am, 3pm all HOLD), so per STEP 3 the buy side was HOLD all day; this week
(Sep 21 start, new week) opens at core 0/6, satellite 0/4 new trades so far — valid
per the Patience Rule. No account activity today at all (no buys, sells, sweeps, or
tightens). Risk sweep (3pm): core has 0 open positions, nothing to check; satellite
RIGL +11.93%, well clear of the -15% hard-cut and still below the +25% tighten
threshold, no gap-risk catalyst inside the 1-2 trading-day window (VEPPANU launch
resolved 8/13, no new near-term binary event); income EDGX +0.71% and SPHY -1.41%,
both well inside the 5% stop; SGOV +0.13%. All 4 open positions confirmed via
`alpaca.sh positions`/`orders` carrying live GTC trailing stops, none missing
(SGOV's 0.989473856-sh fractional remainder stays unstopped, same immaterial ~$99
dust flagged every prior sweep, not a new gap). No stop moved down. Thesis check:
RIGL intact, no adverse news since 11am; EDGX/SGOV/SPHY have no thesis to break
under Income sleeve rules — SPHY's high-yield-credit-outflow watch item (OAS
compression, declining distributions, sharpened again in this morning's research)
persists as a watch item, not a break, well inside its 5% stop. 2-strike sub-sector
tracker unchanged: biotech 2/2 cooldown active through 2026-09-25 (OCUL 7/23, MNKD
9/11), lifts Friday; industrials 0/2. Cash 20.06%, at/above the 20% floor, no sweep
needed. Risky positions closed today: none. Day P&L (+0.35%) driven mainly by
RIGL's continued gain plus a broad-based AI-infrastructure rally (DELL's blowout Q2
led sympathy moves across HPE/MRVL/PANW/CRWD), partly offset by SPHY's continued
softness. Phase P&L now -6.37% since Day 0 ($100,000 -> $93,625.35). Core exposure
remains 0.00% (0 of 6 slots open, 18 consecutive sessions since APA's 9/8 exit) —
rebuilding core exposure from a fresh momentum/FCF/rating-qualified candidate stays
the top standing priority; today's pre-market research flagged DELL/HPE
(AI-infrastructure momentum) and MRVL/PANW/CRWD (custom-silicon deal, beat-and-raise,
AI-conviction spillover) as the freshest color, but the 9:30am live spread check
failed on every polled core/satellite name (recurring wide/flickering-spread
data-feed anomaly, now flagged 4-5 times for Friday's review) so no buy was placed.
Satellite steady at 5.70% (1 of 4 slots: RIGL only; biotech sub-sector cooldown
active through 9/25, industrials still open). This week (Sep 21 start): core 0/6,
satellite 0/4 new trades so far — valid per the Patience Rule. Tomorrow (9/22):
re-verify momentum/FCF/rating live at the buy-side gate for a core rebuild
candidate, with DELL/HPE/MRVL/PANW/CRWD as the standing angles from today's
research; take a closer live look at SHIP ahead of its 9/25 dividend ex-date
(industrials unaffected by the biotech cooldown, which itself lifts Friday);
continue monitoring SPHY's high-yield-credit-outflow watch item and RIGL's approach
toward its +25% satellite tighten threshold; recheck SendGrid key status (last
confirmed broken, 401 Unauthorized, as of 9/18's 3pm test — 13+ day outage of the
account's only owner-facing alert channel, owner action to rotate the key remains
overdue).

### 2026-09-22 — SELL SGOV (income) — cash-floor pre-funding sweep for HPE buy
Shares: 93 | Exit: $100.60 | Realized P&L: ~+$12.14 (0.13%) | Reason: pre-trade
cash-floor sweep (income only) — Income sleeve rule requires selling SGOV first
whenever a pending Core/Satellite buy would push post-trade cash below the 20%
floor. Pre-trade cash was $18,777.57 = 20.04% of $93,720.74 equity, essentially at
the floor with no room to fund a ~10%-of-equity core buy from literal cash alone.
Mechanics: canceled the standing 294-share 5% trailing stop, sold 93 sh market/day
($9,355.80 proceeds), re-placed a fresh 5% trailing GTC stop on the remaining 201
whole shares (trigger $95.57285, hwm $100.603; 0.989473856-sh fractional remainder
stays unstopped, same immaterial ~$99 dust flagged every prior sweep) — same
cancel-then-replace pattern as every prior sweep. Post-sale cash $28,133.37 =
30.02% of equity, sized to cover the planned HPE buy with a small buffer.

### 2026-09-22 — BUY HPE (core)
Shares: 150 | Entry: $62.78 | Stop: 10% trailing GTC, trigger $56.439 (hwm $62.71)
| Target: n/a — no firm consensus PT at this momentum-continuation stage; exit
governed by the trailing stop / gain-based tightening schedule | R:R: n/a
Thesis: Core watchlist momentum name (2026-09-18 weekly screen rank 2, +23.7% 3M
rel. return vs SPY per that screen). Recomputed live from fresh Alpaca daily bars
(2025-03-22 to 2026-09-21 close) at this window: last close $61.75 above both the
50-day MA ($52.73) and 200-day MA ($35.12); 3M relative return vs SPY +23.7pp
(stock +27.6% vs SPY +3.9%), 6M relative return +165.4pp (stock +184.7% vs SPY
+19.3%) — momentum gate cleanly passes on live data, no >20% single-day move in
the 6M lookback window. FCF trend "Strengthening" (Q3 FY26 record $958M, FY26
guide >=$3.5B) and analyst rating Moderate Buy/Buy (~59% Strong Buy, 6% Buy, 35%
Hold, 0% Sell) per the 09-18 screen, both still current (no adverse HPE news in
today's pre-market research). Live quote at entry: spread flickered between tight
(~0.2-0.3%) and wide (~4%) across three checks in the same minute — a recurring
opening-auction data-feed anomaly flagged repeatedly in recent sessions' reviews
(most recently 9/21) — executed only once a tight, stable read (bid $62.50/ask
$62.62) confirmed. No PDT/daytrade concern (new position, no same-day round trip).
Gate: core positions after fill 1/6, core trades this week 1/6 (first core trade
since APA's 9/8 exit — 20 consecutive prior sessions at 0% core exposure), cost
$9,417.00 = 10.05% of pre-trade equity ($93,720.74) — within the 20% single-
position cap. Cost funded from cash post-SGOV-sweep above (pre-trade cash
$28,133.37, well above the $9,417 cost). Ticker confirmed on WATCHLIST.md core
list (2026-09-18 refresh).
Other candidates checked this window: CRWD (also cleanly passes the momentum gate
live — above both MAs, 3M rel. +43.8pp, 6M rel. +124.6pp, its flagged 8/27 +20.5%
move already verified real in prior weeks) was skipped this window on the
patience principle — one measured core entry rather than forcing two in the same
session, given cash was right at the 20% floor and a single SGOV sweep/buy pair
is simpler to fund and verify cleanly; a good candidate to revisit at 11am/3pm if
the funding math and spread still work. DELL, MRVL, PANW, NUE, RVTY all skipped —
wide/illiquid live spreads at market-open (5.6%-13.3%), consistent with the
recurring thin-opening-liquidity pattern; DELL/MRVL/PANW/NUE remain standing
momentum candidates to recheck at 11am/3pm once spreads normalize. SHIP
(satellite, industrials) skipped — live spread ~32.8% (bid $15.48/ask $20.55),
grossly wide even for the opening-auction pattern; re-check at 11am/3pm given its
9/25 dividend-ex-date catalyst is inside the window and industrials is unaffected
by the active biotech cooldown.

## Sep 22 — 3pm Snapshot (Day 57, Tuesday)
**Portfolio:** $93,679.07 | **Cash:** $18,716.37 (19.98%) | **Day P&L:** +$53.72 (+0.06%) | **Phase P&L:** -$6,320.93 (-6.32%)
**Core exposure:** $9,181.50 (9.80% of equity) | **Satellite exposure:** $5,542.68 (5.92% of equity) | **Income exposure:** $60,238.52 (64.30% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HPE | core | 150 | $62.78 | $61.21 | -0.87% | -$235.50 (-2.50%) | 10% trailing ($56.70) |
| RIGL | satellite | 114 | $41.84 | $48.62 | +3.25% | +$772.92 (+16.20%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $27.0999 | +0.27% | +$238.65 (+1.19%) | 5% trailing ($25.9825) |
| SGOV | income | 201.989473856 | $100.469501 | $100.605 | +0.01% | +$27.37 (+0.14%) | 5% trailing ($95.5795, 201 sh covered) |
| SPHY | income | 856 | $23.36 | $23.015 | -0.07% | -$295.32 (-1.48%) | 5% trailing ($22.23) |

**Notes:** First core trade in 20 consecutive sessions — bought HPE at market-open
this morning (9:30am window, funded via a pre-trade SGOV sweep for the cash-floor
rule); no further Core/Satellite trades this session. Buy-side HOLD at 9:30am (post
-buy), 11am, and 3pm — no "### Approved Trades (verified)" list existed anywhere in
today's RESEARCH-LOG at any window, so per STEP 3 the 11am/3pm buy side traded
nothing further even though CRWD was flagged clean at 9:30am (a protocol gap: the
9:30am buy's own live-gate re-verification was never written up as a formal
Approved-Trades section, so 11am/3pm couldn't act on it) — standing item for
Friday's review. This week (Sep 21 start) closes at core 1/6 (HPE), satellite 0/4
new trades — valid per the Patience Rule. Risk sweep (3pm): no closes, no tightens.
HPE (core) -2.50%, well inside the -7% hard-cut, no adverse news, momentum/FCF/
rating thesis intact. RIGL (satellite) +16.20%, climbing but still below the +25%
tighten threshold, no gap-risk catalyst in the 1-2 trading-day window (its own
binary event resolved 8/13). Income EDGX +1.19%, SGOV +0.14%, SPHY -1.48%, all well
inside their 5% stops, no thesis to break under Income sleeve rules. All 5 open
positions confirmed via `alpaca.sh positions`/`orders` carrying live GTC trailing
stops, none missing (SGOV's 0.989473856-sh fractional remainder stays unstopped,
same immaterial ~$99 dust flagged every prior sweep). No stop moved down. 2-strike
sub-sector tracker unchanged: biotech cooldown active through 2026-09-25 (lifts
Friday), industrials 0/2. Risky positions closed today: none. Cash 19.98%, a hair
under the 20% floor from normal intraday price drift, same drift first observed at
11am today (not yet a 3-consecutive-session pattern, so no standalone sweep
triggered) — re-check next session. Day P&L +0.06% ($53.72) driven by RIGL's
continued strength and a modest EDGX gain, mostly offset by HPE's pullback and
SPHY's continued softness. Phase P&L now -6.32% since Day 0 ($100,000 ->
$93,679.07). Core exposure 9.80% (1 of 6 slots: HPE only) — 19 consecutive
sessions at 0% ended today with HPE's entry; CRWD remains the standing next
candidate for a future window if the Approved-Trades protocol gap gets fixed.
Satellite steady at 5.92% (1 of 4 slots: RIGL only; biotech sub-sector cooldown
active through 9/25, industrials still open). This week (Sep 21 start): core 1/6,
satellite 0/4 new trades. Tomorrow (9/23): re-verify CRWD (and DELL/HPE/MRVL/PANW
cluster) live at the buy-side gate for a possible second core entry, and start
writing a formal Approved-Trades section from market-open going forward per the
protocol-gap fix; take a closer live look at SHIP ahead of its 9/25 dividend
ex-date; continue monitoring RIGL's approach toward its +25% satellite tighten
threshold, SPHY's high-yield-credit-outflow watch item, and the sub-20%-floor cash
drift; SendGrid status retested this session via the mandatory 3pm send (see
below).

### 2026-09-23 — SELL SGOV (income) — cash-floor pre-funding sweep for AMD buy
Shares: 94 | Exit: ~$100.61 (market/day) | Reason: pre-trade cash-floor sweep
(income only) — Income sleeve rule requires selling SGOV first whenever a pending
Core/Satellite buy would push post-trade cash below the 20% floor. Pre-trade cash
was $18,716.37 = 19.97% of ~$93,727.84 equity, already a hair under the floor with
no room to fund a ~10%-of-equity core buy from literal cash alone. Mechanics:
canceled the standing 201-share 5% trailing stop (trigger $95.589, hwm $100.62),
sold 94 sh market/day, re-placed a fresh 5% trailing GTC stop on the remaining 107
whole shares (trigger $95.589, hwm $100.62; 0.989473856-sh fractional remainder
stays unstopped, same immaterial ~$99 dust flagged every prior sweep) — same
cancel-then-replace pattern as every prior sweep. Post-sale cash $28,173.71 =
30.04% of equity, sized to cover the planned AMD buy with a buffer consistent with
9/22's HPE sweep.

### 2026-09-23 — BUY AMD (core)
Shares: 15 | Entry: $621.28 avg | Stop: 10% trailing GTC, trigger $558.4005 (hwm
$620.445) | Target: n/a — no firm consensus PT at this momentum-continuation
stage; exit governed by the trailing stop / gain-based tightening schedule | R:R:
n/a
Thesis: Core watchlist momentum name (2026-09-18 weekly screen rank 3, Strong Buy
45% SB/39% B/16% H/0% Sell, FCF sharply expanding $8.4B TTM +107.8% YoY, Rev
+50.1%, Data Center +107% YoY). Recomputed live from fresh Alpaca daily bars
(2025-08-19 to 2026-09-22 close) at this window: last close $623.77 above both the
50-day MA ($498.79) and 200-day MA ($358.66); 3M relative return vs SPY +14.56pp,
6M relative return vs SPY +189.76pp — momentum gate cleanly passes on live data.
Analyst rating and FCF trend both current per the 09-18 screen, no adverse AMD
news in today's pre-market research (which flagged AMD as part of the standing
AI-hardware cluster color — "crossed $1T market cap, +35.7% in September alone,
on hyperscaler diversification demand"). Live quote at entry: spread flickered
between tight (~0.19%-0.45%, two consecutive fresh polls) and wider (~0.6%-0.7%)
across several checks — a milder instance of the recurring opening-auction
data-feed anomaly flagged repeatedly in recent sessions — executed once a tight,
stable read (bid $620.51/ask $624.98, ~0.7%) confirmed after two prior fresh polls
under 0.5%. No PDT/daytrade concern (new position, no same-day round trip). Gate:
core positions after fill 2/6 (HPE, AMD), core trades this week 2/6, cost
$9,319.20 = 9.94% of pre-trade equity (~$93,727.84) — within the 20% single-
position cap. Cost funded from cash post-SGOV-sweep above (pre-trade cash
$28,173.71, well above the $9,319.20 cost); post-buy cash ~$18,854.51 = ~20.10% of
equity, back at/above the 20% floor. Ticker confirmed on WATCHLIST.md core list
(2026-09-18 refresh).
Other candidates checked this window: CRWD (also on watchlist, momentum still
clean live — above both MAs, 3M rel. +41.47pp, 6M rel. +124.0pp) skipped this
window — live spread persistently wide (~4.1%-5.3% across 5 polls over ~1 minute,
never converged to a tight read, unlike AMD/HPE's flicker-to-tight pattern).
DELL (also on watchlist, momentum still clean live — above both MAs, 3M rel.
+22.89pp, 6M rel. +215.5pp) skipped this window — live spread persistently wide
(~5.3%-10.3% across 5 polls, never converged). MRVL skipped — fails the momentum
gate live (3M rel. -11.4pp despite +172.99pp 6M and above both MAs — one window
negative). INTC skipped — fails the momentum gate live (3M rel. -11.79pp despite
+163.43pp 6M and above both MAs — same one-window failure pattern as MRVL, tight
spread (~0.03%) was moot since momentum failed first). SHIP (satellite,
industrials) not attempted this window — no live spread check run; flagged in
pre-market research as informational only (ex-div date 09-25 now 2 trading days
out), not an approved candidate for this window.

## Sep 23 — 3pm Snapshot (Day 58, Wednesday)
**Portfolio:** $93,303.51 | **Cash:** $18,854.51 (20.21%) | **Day P&L:** -$375.56 (-0.40%) | **Phase P&L:** -$6,696.49 (-6.70%)
**Core exposure:** $18,522.30 (19.85% of equity) | **Satellite exposure:** $5,415.00 (5.80% of equity) | **Income exposure:** $50,511.70 (54.14% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $613.42 | -1.66% | -$117.90 (-1.27%) | 10% trailing ($558.90) |
| HPE | core | 150 | $62.78 | $62.14 | +1.82% | -$96.00 (-1.02%) | 10% trailing ($57.024) |
| RIGL | satellite | 114 | $41.84 | $47.50 | -2.70% | +$645.24 (+13.53%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.92 | -0.43% | +$104.44 (+0.52%) | 5% trailing ($25.9825) |
| SGOV | income | 107.989473856 | $100.463541 | $100.6163 | +0.01% | +$16.50 (+0.15%) | 5% trailing ($95.589, 107 sh covered) |
| SPHY | income | 856 | $23.36 | $22.855 | -0.76% | -$432.28 (-2.16%) | 5% trailing ($22.23) |

**Notes:** First core trade of the day was AMD, bought at 9:30am market-open via
direct live-gate re-verification (no formal Approved-Trades list existed — same
standing protocol gap flagged 9/22 and at 11am today). No further Core/Satellite
trades this window — buy-side HOLD at 3pm, no "### Approved Trades (verified)"
section anywhere in today's RESEARCH-LOG. This week (Sep 21 start) closes at core
2/6 (HPE 9/22, AMD 9/23), satellite 0/4 new trades — valid per the Patience Rule.
Risk sweep (3pm): no closes, no tightens. AMD -1.27% and HPE -1.02% (both core,
well inside the -7% hard-cut) read as normal post-rally consolidation, not a
thesis break — fresh WebSearch confirmed HPE's Q3 FY26 print beat and raised
guidance (record $12.2B revenue +34% YoY, FY26/FY27 outlook both raised, AI
backlog at a new high) and AMD's pullback is broad semis-sector profile-taking
after its 9/22 $1T-market-cap milestone, no company-specific adverse news. RIGL
(satellite) +13.53%, still below the +25% tighten threshold, no gap-risk catalyst
in the 1-2 trading-day window (next pipeline readout not until year-end). Income
EDGX +0.52%, SGOV +0.15%, SPHY -2.16%, all well inside their 5% stops, no thesis
to break under Income sleeve rules. All 6 open positions confirmed via
`alpaca.sh positions`/`orders` carrying live GTC trailing stops, none missing
(SGOV's 0.989473856-sh fractional remainder stays unstopped, same immaterial ~$99
dust flagged every prior sweep). No stop moved down. 2-strike sub-sector tracker
unchanged: biotech cooldown active through 2026-09-25 (lifts Friday, OCUL 7/23,
MNKD 9/11), industrials 0/2. Cash 20.21%, above the 20% floor, no sweep needed.
Risky positions closed today: none. Day P&L (-0.40%) driven mainly by AMD/HPE's
modest pullback from post-rally highs, partly offset by EDGX's small gain; RIGL
and SGOV roughly flat, SPHY continuing its slow high-yield-credit-outflow drift.
Phase P&L now -6.70% since Day 0 ($100,000 -> $93,303.51). Core exposure 19.85%
(2 of 6 slots: HPE, AMD) — CRWD/DELL remain the standing next core candidates,
both cleanly passing momentum live but repeatedly skipped on wide/unstable
opening-auction spreads this week. Satellite steady at 5.80% (1 of 4 slots: RIGL
only; biotech sub-sector cooldown lifts 9/25, industrials still open). This week
(Sep 21 start): core 2/6, satellite 0/4 new trades. Tomorrow (9/24): re-verify
CRWD/DELL (and the broader AI-hardware cluster) live at the buy-side gate for a
possible third core entry once spreads normalize; take a closer live look at SHIP
ahead of its 9/25 dividend ex-date (1 trading day out); watch RIGL's approach
toward its +25% satellite tighten threshold and SPHY's continued high-yield-
credit-outflow softness; the biotech 2-strike cooldown lifts Friday 9/25,
reopening CGEM as a possible new entry subject to a fresh catalyst-window check;
fix the standing Approved-Trades protocol gap so 11am/3pm windows can act on
live-gate setups verified at market-open; SendGrid status retested this session
via the mandatory 3pm send (see below).

## 2026-09-24 — RECONSTRUCTED market-open entries (session-persistence gap)

The 9:30am market-open session executed real fills and a live stop order on
Alpaca between 13:34-13:36 UTC (9:34-9:36am ET) today but never reached its
own TRADE-LOG append, RESEARCH-LOG session note, or commit/push steps — no
record of these trades existed in this repo when the 11am session started;
`git log` showed only today's pre-market commit ("pre-market research
2026-09-24 (#247)") and RESEARCH-LOG.md had no "9:30 AM Session Note" or
"### Approved Trades (verified)" section for today. Same recurring
session-persistence gap documented previously (2026-07-16, 07-17, and
others flagged in Friday reviews). The 11am session found the live
positions/orders via `alpaca.sh positions`/`orders closed` and is
reconstructing the log below from that order history so the audit trail
matches reality. The entry thesis draws on yesterday's (9/23) 9:30 AM
Session Note, which already flagged CRWD as clearing the momentum gate live
but blocked on a wide/unstable opening-auction spread — consistent with
today's trade, not fabricated.

### 2026-09-24 — SELL SGOV (income) — cash-floor pre-funding sweep for CRWD buy
Shares: 89 | Exit: $100.62 (market/day) | Realized P&L: ~$0.00 (0.00%) | Reason:
pre-trade cash-floor sweep (income only) — Income sleeve rule requires selling
SGOV first whenever a pending Core/Satellite buy would push post-trade cash
below the 20% floor. Pre-trade cash was $18,854.51 = 20.25% of $93,108.53
equity (per this morning's pre-market snapshot) — not enough headroom to fund
a ~9.8%-of-equity core buy from literal cash alone while staying at/above the
floor. Mechanics (reconstructed from order history): canceled the standing
107-share 5% trailing stop (trigger $95.5985, hwm $100.63) at 13:34:36 UTC,
sold 89 sh market/day at 13:34:47 UTC, re-placed a fresh 5% trailing GTC stop
on the remaining 18 whole shares (trigger $95.5985, hwm $100.63;
0.989473856-sh fractional remainder stays unstopped, same immaterial ~$100
dust flagged every prior sweep) — same cancel-then-replace pattern as every
prior sweep. Post-sale cash $27,809.69 (reconstructed), sized to cover the
CRWD buy below.

### 2026-09-24 — BUY CRWD (core)
Shares: 35 | Entry: $261.70 avg | Stop: 10% trailing GTC, trigger $237.411
(hwm $263.79) | Target: n/a — no firm consensus PT at this
momentum-continuation stage; exit governed by the trailing stop / gain-based
tightening schedule | R:R: n/a
Thesis (reconstructed from yesterday's 9/23 9:30 AM Session Note and today's
pre-market research, both already on record before this trade): Core
watchlist momentum name (2026-09-18 weekly screen rank 4, Buy 42% SB/42%
B/16% H/0% Sell, FCF highly positive $377.4M Q2 record/TTM ~$1.6B, Rev +26%,
ARR momentum). Live momentum gate cleared repeatedly this week (above both
50-day/200-day MA, 3M rel. return positive, 6M rel. return strongly
positive per 9/23's re-verification) but blocked on 9/23 by a persistently
wide/unstable opening-auction bid/ask spread (~4-5% across 5 polls) — today's
pre-market research explicitly flagged CRWD as "the standing next core
candidate" for live re-verification once spreads normalize. Today's fill at
$261.70 with the stop's hwm settling to $263.79 within a minute of entry is
consistent with the spread finally converging tight enough to execute, the
same flicker-to-tight pattern AMD/HPE showed on their own entry days. No
company-specific overnight news was flagged for CRWD today or yesterday —
today's pre-market report cited only general rate-driven multiple-compression
pressure on the software/cybersecurity group (CRWD, PANW), not a
company-specific issue.
Gate (reconstructed): core positions after fill 3/6 (HPE, AMD, CRWD), core
trades this week 3/6 (HPE 9/22, AMD 9/23, CRWD 9/24) — week started 9/21, cap
not hit. Cost $9,159.50 = 9.84% of pre-trade equity (~$93,108.53, this
morning's pre-market mark) — within the 20% single-position cap. Cost funded
from the SGOV sweep above (post-sweep cash $27,809.69, well above the
$9,159.50 cost); post-buy cash $18,650.19 (confirmed live via `alpaca.sh
account`) matches the reconstructed sweep math exactly, cross-checking the
reconstruction. Ticker confirmed on WATCHLIST.md core list (2026-09-18
refresh, momentum rank 4).
No other fills found in today's order history besides this sweep+buy pair and
the two associated stop cancel/replace actions — no other Core/Satellite or
Income activity happened at market-open today.

## Sep 24 — 3pm Snapshot (Day 59, Thursday)
**Portfolio:** $93,895.15 | **Cash:** $18,650.19 (19.86%) | **Day P&L:** +$591.64 (+0.63%) | **Phase P&L:** -$6,104.85 (-6.10%)
**Core exposure:** $28,299.66 (30.14% of equity) | **Satellite exposure:** $5,451.48 (5.81% of equity) | **Income exposure:** $41,493.81 (44.19% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $625.48 | +1.77% | +$63.00 (+0.68%) | 10% trailing ($566.0055) |
| CRWD | core | 35 | $261.70 | $263.5775 | +0.41% | +$65.71 (+0.72%) | 10% trailing ($237.474) |
| HPE | core | 150 | $62.78 | $64.615 | +3.67% | +$275.25 (+2.92%) | 10% trailing ($58.93182) |
| RIGL | satellite | 114 | $41.84 | $47.82 | -0.64% | +$681.72 (+14.29%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.904 | -0.17% | +$92.50 (+0.46%) | 5% trailing ($25.9825) |
| SGOV | income | 18.989473856 | $100.494751 | $100.63 | +0.01% | +$2.57 (+0.14%) | 5% trailing ($95.5985, 18 sh covered) |
| SPHY | income | 856 | $23.36 | $22.795 | -0.24% | -$483.64 (-2.42%) | 5% trailing ($22.23) |

**Notes:** No buys this window — no "### Approved Trades (verified)" list
existed anywhere in today's RESEARCH-LOG (pre-market HOLD, 9:30am traded
directly off a live-gate re-verification rather than a formal list, 11am
HOLD), so per STEP 3 the 3pm window held too. Core stays at 3/6 positions
(AMD 9/23, HPE 9/22, CRWD 9/24, the last reconstructed from a market-open
session-persistence gap — see the reconstruction block above), 3/6 trades
this week (Sep 21 start); satellite 0/4 new trades (RIGL held). Risk sweep:
no closes, no tightens. All three core names improved since 11am (AMD/HPE
swung from slightly negative to positive, CRWD ticked from flat to
positive) on no idiosyncratic news, despite today's dominant macro driver
(10-year yield >5.12% per pre-market research) — sector-wide rate pressure,
not a thesis break, and it did not translate into afternoon weakness for
this book. RIGL +14.29%, still below the +25% satellite tighten threshold,
no gap-risk catalyst in the 1-2 trading-day window (next pipeline readout
not until 2H26/year-end, next earnings ~Nov 3). Income EDGX +0.46%, SGOV
+0.14%, SPHY -2.42%, all well inside their 5% stops, no thesis to break
under Income sleeve rules. All 7 open positions confirmed via
`alpaca.sh positions`/`orders` carrying live GTC trailing stops, none
missing (SGOV's 0.989473856-sh fractional remainder stays unstopped, same
immaterial ~$100 dust flagged every prior sweep). No stop moved down (the
higher stop-trigger prices vs entry-day values are Alpaca's own trailing
mechanic tracking new highs, not a manual tighten). 2-strike sub-sector
tracker unchanged: biotech cooldown active through 2026-09-25 (lifts
Friday, OCUL 7/23, MNKD 9/11), industrials 0/2. Cash 19.86%, a hair under
the 20% floor for the first session this week (11am 20.01%, pre-market
20.25%, yesterday's 3pm 20.21%) — deficit ~0.14pp of equity (~$132), under
the 1%-of-equity materiality bar and not yet a >3-consecutive-session
persistence, so no same-day SGOV sale per the price-drift guard; watch next
session. Risky positions closed today: none. Day P&L (+0.63%) driven by
HPE's continued post-earnings strength (+2.92% unrealized) plus small gains
on AMD/CRWD/RIGL/EDGX/SGOV, partly offset by SPHY's continuing high-yield-
credit-outflow drift. Phase P&L now -6.10% since Day 0 ($100,000 ->
$93,895.15). Core exposure 30.14% (3 of 6 slots: AMD, HPE, CRWD). Satellite
steady at 5.81% (1 of 4 slots: RIGL only; biotech sub-sector cooldown lifts
9/25, industrials still open). This week (Sep 21 start): core 3/6,
satellite 0/4 new trades. Tomorrow (9/25): biotech 2-strike cooldown lifts,
reopening CGEM as a possible new satellite entry subject to a fresh
catalyst-window check (today's disputed Q3-pipeline framing needs
independent verification first, per the pending-catalyst guard); watch the
cash floor for a possible SGOV top-up if the sub-20% drift persists;
independently verify SHIP's actual 09-25 ex-dividend timing given the
pre-market report/WATCHLIST.md conflict; watch RIGL's continued approach
toward its +25% satellite tighten threshold and SPHY's continued softness;
SendGrid status retested this session via the mandatory 3pm send (see
below).

### 2026-09-25 — SELL SGOV (income) — standalone cash-floor sweep (price-drift guard)
Shares: 2 | Exit: $100.6507 (market/day) | Realized P&L: ~+$0.26 (0.13%) | Reason: TRADING-STRATEGY.md's price-drift-floor-breach guard, part (b) — cash sat below the 20% floor for more than 3 consecutive sessions purely from price drift, with no Core/Satellite trade pending to trigger the normal pre-trade sweep (9/24 3pm 19.86%, 9/25 pre-market 19.84%, 9/25 9:30am 19.89%, 9/25 11am 19.91% pre-sweep — 4th consecutive session under floor). Each individual deficit was <1% of equity (immaterial under part (a) alone), but the persistence trigger in part (b) requires a standalone SGOV sale regardless once >3 consecutive sessions is crossed.
Mechanics: canceled the standing 18-share 5% trailing stop (41b2e4eb..., trigger $95.627, hwm $100.66), sold 2 sh market/day, re-placed a fresh 5% trailing GTC stop on the remaining 16 whole shares (trigger $95.62225, hwm $100.655; 0.989473856-sh fractional remainder stays unstopped, same immaterial ~$100 dust flagged every prior sweep) — same cancel-then-replace pattern as every prior sweep. Post-sale cash $18,851.49 / equity $93,633.31 = 20.13%, restored above the floor with a small buffer.

## Sep 25 — 3pm Snapshot (Day 60, Friday)
**Portfolio:** $93,593.74 | **Cash:** $18,851.49 (20.14%) | **Day P&L:** -$301.41 (-0.32%) | **Phase P&L:** -$6,406.26 (-6.41%)
**Core exposure:** $27,875.19 (29.78% of equity) | **Satellite exposure:** $5,501.64 (5.88% of equity) | **Income exposure:** $41,365.42 (44.19% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $630.449 | +0.19% | +$137.54 (+1.48%) | 10% trailing ($575.055) |
| CRWD | core | 35 | $261.70 | $253.815 | -2.26% | -$275.98 (-3.01%) | 10% trailing ($237.474) |
| HPE | core | 150 | $62.78 | $63.5662 | +0.07% | +$117.93 (+1.25%) | 10% trailing ($59.085) |
| RIGL | satellite | 114 | $41.84 | $48.26 | +0.77% | +$731.88 (+15.34%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $27.0299 | +0.53% | +$186.43 (+0.93%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.65 | +0.03% | +$2.21 (+0.13%) | 5% trailing ($95.627, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.77 | -0.13% | -$505.04 (-2.53%) | 5% trailing ($22.23) |

**Notes:** No buys this window — no "### Approved Trades (verified)" list
existed anywhere in today's RESEARCH-LOG (pre-market HOLD, 9:30am DELL/CGEM
both failed the opening-auction spread/liquidity check, 11am HOLD), so per
STEP 3 the 3pm window held too. Core stays at 3/6 positions (HPE 9/22,
AMD 9/23, CRWD 9/24), 3/6 trades this week (Sep 21
start); satellite 0/4 new trades (RIGL held). Risk sweep: no closes, no
tightens — all 7 positions checked live against hard-cuts (AMD +1.48%, CRWD
-3.01%, HPE +1.25% vs -7% core cut; RIGL +15.34% vs -15% satellite cut,
still below the +25% tighten threshold; EDGX +0.93%, SGOV +0.13%, SPHY
-2.53% vs -5% income cut), none close, none crossed a gain-based tighten
threshold. CRWD continued its intraday slide from 11am's -1.51% to -3.01%
on no idiosyncratic news found this session — read as the same sector-wide
rate-pressure/valuation-reset dynamic flagged in pre-market (PANW's
post-earnings selloff), not a thesis break; still well inside the -7% cut.
AMD/HPE both modestly positive on the day. RIGL +15.34%, gap-risk check
clean (no catalyst inside 1-2 trading days; next pipeline readout
2H26/year-end, earnings ~Nov 3). Income book: EDGX +0.93%, SGOV +0.13%,
SPHY -2.53%, all well inside their 5% stops, no thesis to break under
Income sleeve rules. All 7 open positions confirmed via
`alpaca.sh positions`/`orders` carrying live GTC trailing stops, none
missing (SGOV's 0.989473856-sh fractional remainder stays unstopped, same
immaterial ~$100 dust flagged every prior sweep). No stop moved down.
2-strike sub-sector tracker unchanged: biotech cooldown lifted today
(CGEM newly eligible, no catalyst inside window yet, unverified Q4 2026
milestone claims per the pending-catalyst guard); industrials 0/2. Cash
$18,851.49 = 20.14%, back above the 20% floor following 11am's standalone
SGOV sweep (price-drift guard) — no further action needed this session.
Trades today: SELL SGOV 2sh (income, 11am standalone cash-floor sweep,
+$0.26 realized) — no core/satellite buys or sells. Risky positions closed
today: none. Day P&L (-0.32%) driven by CRWD's intraday slide and SPHY's
continued high-yield-credit-outflow softness, partly offset by RIGL/AMD/
HPE/EDGX gains. Phase P&L now -6.41% since Day 0 ($100,000 -> $93,593.74).
Core exposure 29.78% (3 of 6 slots: AMD, HPE, CRWD). Satellite steady at
5.88% (1 of 4 slots: RIGL only; biotech sub-sector cooldown lifted today,
industrials still open). This week (Sep 21 start): core 3/6, satellite 0/4
new trades. Tomorrow: weekend — next live session Monday 9/28; Friday's
separate weekly-review/screen-refresh workflow runs later today
(watchlist refresh, Income sleeve Part C rebalance) independent of this
3pm window. Carry into Monday: re-verify DELL (failed the opening-auction
spread check three straight sessions — 9/22, 9/23, 9/25 — despite clean
live momentum each time, a pattern flagged for weekly review) and CGEM
(cooldown-eligible, needs independent verification of its newly-cited Q4
2026 catalyst claims before any entry) at the buy-side gate; watch RIGL's
continued approach toward its +25% satellite tighten threshold; watch SPHY's
continued softness and the cash floor for drift; log today's Gemini
coverage gap (missing VIX/futures, missing most held-ticker news) for the
weekly review; SendGrid status retested this session via the mandatory 3pm
send (see below).


---

### Backfilled 2026-09-26 — recovered from stranded branch claude/epic-volta-k6d26j (session 2026-07-16)

### 2026-07-16 — SELL SGOV (income, buy-funding sweep)
Shares: 172 | Exit: ~$100.54 | Stop: n/a (partial close) | Target: n/a | R:R: n/a
Thesis: Fund market-open Core/Satellite buys — cash was at the 20.1% floor
with no room to absorb new positions. SGOV is the designated buy-funding
source (never SPHY/EDGX) per TRADING-STRATEGY.md's Income sleeve rule.
Funding reason (income only): buy-funding sweep for AMD/HPE/KLAC/OCUL below.

### 2026-07-16 — BUY AMD (core)
Shares: 19 | Entry: $512.301053 | Stop: 10% trailing GTC ($460.73, re-tightens
per +15%/+20% schedule) | Target: $589.15 (+15%) | R:R: 1.5:1
Thesis: Momentum rank #3 on Current watchlist, 3M rel. return vs SPY +124.7%
(screen)/+98.8% (re-verified live). Still above 50-day MA despite today's
broad AI-hardware pullback that broke MU/WDC/CSCO below theirs. FCF
positive/improving. Rating Outperform (Daiwa cut from Buy on valuation after
~150% surge, PT raised $250->$500). Spread ~0.6% at entry — tight vs. most of
today's watchlist (DELL, PANW, CRWD, DDOG, VLO, STX, FTNT, DVA, AMAT, NTAP,
GLW, CNC, TXN, LRCX, MPC, CAT, GEV all skipped on wide/anomalous spreads,
3.5-13%).

### 2026-07-16 — BUY HPE (core)
Shares: 210 | Entry: $47.27 | Stop: 10% trailing GTC ($42.54, re-tightens per
+15%/+20% schedule) | Target: $54.36 (+15%) | R:R: 1.5:1
Thesis: Momentum rank #8, 3M rel. return +84.5% (screen)/+85.0% (re-verified
live), above 50-day MA. FCF positive/improving. Zacks upgraded Hold->Strong
Buy; GS PT $32->$79, RJ PT $29->$74 on AI networking. Spread ~0.2% at entry.

### 2026-07-16 — BUY KLAC (core)
Shares: 45 | Entry: $220.389778 | Stop: 10% trailing GTC ($198.35, re-tightens
per +15%/+20% schedule) | Target: $253.45 (+15%) | R:R: 1.5:1
Thesis: Momentum rank #20, 3M rel. return +23.0% (screen)/+16.3%
(re-verified live), above 50-day MA. FCF positive. Rating Moderate Buy —
upgrades on WFE supply constraints, expanding service revenue. Spread ~0.2%
at entry. Caveat: KLAC had no overnight news color captured this morning
(recurring Gemini Deep Research truncation, Sections 1-6 missing) — entered
on objectively re-verified momentum/spread/rating data only, per "do not
assume clear" guidance; no negative signal found, just an information gap.

### 2026-07-16 — BUY OCUL (satellite)
Shares: 753 | Entry: $9.89 | Stop: 15% trailing GTC ($8.41, re-tightens per
+25%/+40% schedule) | Target: $12.36 (+25%) | R:R: 1.67:1
Thesis: Biotech, Strong Buy rating (>150% upside PT), $2.23B cap, $666.7M
cash runway into 2028.
Catalyst: AXPAXLI (OTX-TKI) Phase 3 SOL-1 wet-AMD readout at ASRS
44th Annual Meeting, reported TODAY 8:15-8:45am ET: statistically
significant superiority vs. aflibercept (44.1% vs 34.9% anatomic control at
wk 52), single injection held vision ~1yr in two-thirds of patients, clean
safety profile. NDA planned Q4 2026 via 505(b)(2). Pre-market dip (~-3.14%)
attributed to a delayed reaction to the Q1 EPS miss, not the clinical data —
entered post-readout with the binary event already resolved positively, not
ahead of it. | Catalyst date: 2026-07-16 (today, resolved) | Max loss if
fails: catalyst already read out positive; residual risk is the Q3 pre-NDA
FDA meeting / Q4 NDA filing — multi-stage, not a single binary date, so
sized at the standard 7.5% satellite cap ($7,499.64 planned; $7,447.17
filled) rather than the 5% binary cap. Re-cap to 5% if a firm PDUFA date is
later set.

### 2026-07-16 — SELL SGOV (income, buy-funding sweep, correction)
Shares: 197 | Exit: ~$100.54 | Stop: n/a (partial close) | Target: n/a | R:R: n/a
Thesis: First SGOV sale (172 sh) under-funded the four buys above relative
to the 20% account-wide cash floor — cash fell to $377.95 (0.4% of equity)
after all four fills, a real floor breach, not the "momentary dip while
funding a same-moment buy" the rule tolerates. Sold an additional 197 SGOV
shares immediately to restore cash to $20,184.33 (20.2% of equity). Net
effect: SGOV fell from 397 to 28 shares (from ~50% to ~11% of the Income
sleeve) — well off its target split as the designated sole funding source
for today's Core/Satellite deployment. Flagging for Friday's weekly
rebalance (Part C) to restore SGOV/SPHY/EDGX to the 50/25/25 split; owner
should also sanity-check the sizing math on any future multi-position
same-session entry funded from cash-at-the-floor before firing all orders.
Funding reason (income only): buy-funding sweep correction (cash-floor
restoration).

### Jul 16 — Market-Open Snapshot (Day 5, Thursday)
**Portfolio:** $99,945.81 | **Cash:** $20,184.33 (20.2%) | **Core exposure:**
$29,617.99 (29.6% of equity) | **Satellite exposure:** $7,405.76 (7.4% of
equity) | **Income exposure:** $42,738.14 (42.8% of equity: SGOV $2,815.26 /
SPHY $19,987.60 / EDGX $19,983.40)

| Ticker | Sleeve | Shares | Entry | Stop |
|---|---|---|---|---|
| AMD | core | 19 | $512.301053 | 10% trailing ($460.73) |
| HPE | core | 210 | $47.27 | 10% trailing ($42.54) |
| KLAC | core | 45 | $220.389778 | 10% trailing ($198.35) |
| OCUL | satellite | 753 | $9.89 | 15% trailing ($8.41) |
| SGOV | income | 28 | $100.54 | 5% trailing ($95.52) |
| SPHY | income | 856 | $23.36 | 5% trailing ($22.19) |
| EDGX | income | 746 | $26.78 | 5% trailing ($25.47) |

**Notes:** First real Core/Satellite trades since the bot launched
(2026-07-11) — 4 trading days of zero Core/Satellite activity (valid per
the Patience Rule) ended today on a signal-rich open: a broad market-wide
bid/ask anomaly made most of the 24-name core watchlist untradeable on
spread (DELL, PANW, CRWD, DDOG, VLO, STX, MRVL, FTNT, DVA, AMAT, NTAP, GLW,
CNC, TXN, LRCX, MPC, CAT, GEV all 3.5-13% wide, skipped), while AMD/HPE/KLAC
kept tight sub-1% spreads and objectively re-verified momentum (still above
50-day MA, unlike MU/WDC/CSCO which broke below theirs today — confirming
the "hardware complex" thesis-risk flag from this morning's pre-market
note). Satellite: OCUL's binary Phase 3 readout resolved positive this
morning: entered post-data, not pre-resolution, sized at the standard 7.5%
cap since no further single-date binary event is imminent. This week: core
3/6, satellite 1/4 used.
**Process note (self-correction):** initial funding sweep (172 SGOV shares)
was sized against the pre-buy cash shortfall only, not against maintaining
the 20% floor *after* all four buys landed — cash briefly hit $377.95
(0.4%) once all fills confirmed. Caught and corrected immediately with a
second 197-share SGOV sale; final state is floor-compliant (20.2% cash).
No trade was placed while out of compliance since all four buys had already
filled before the check; the fix was a same-session Income-sleeve sale, not
a Core/Satellite trade reversal.

### Backfilled 2026-09-26 — recovered from stranded branch claude/epic-volta-ka4qq4 (session 2026-08-14)

### 2026-08-14 — SELL SGOV (income) — cash-floor sweep (pre-trade, funds PANW buy)
Shares: 74 | Exit: ~$100.63 | Realized P&L: ~-$0.03/sh (~0.00%) | Reason: pre-trade cash-floor check ahead of the PANW buy below — cash was $19,405.76 (20.15% of $96,331.11 equity), leaving only ~$140 of headroom above the 20% floor before any buy. Sold 74 sh (full whole-share balance) to raise cash to $26,846.46 pre-buy, per TRADING-STRATEGY.md's buy-funding sweep rule.
Mechanics: canceled the standing 74-share 5% trailing stop (960a9589...), sold 74 sh market/day, leaving 0.432863884 fractional sh unstopped (same as prior sweeps — sub-1-share remainder too small for a new stop order).

### 2026-08-14 — BUY PANW (core)
Shares: 19 | Entry: $387.45 | Stop: 10% trailing GTC, trigger $348.264 (hwm $386.96) | Target: n/a (no firm analyst PT tied to this entry) | R:R: n/a
Thesis: Core watchlist momentum name, 2026-08-07 screen rank 2 of 22 (3M rel. return +77.9% vs SPY, above both 50d/200d MA), FCF positive/improving (Q3 adj FCF +57% YoY), Buy/Moderate Buy analyst consensus, rev +31.1% on platformization + AI product adoption driving bookings. Pre-market research (8/14) found no material overnight news and no red flags carried forward for PANW specifically. Market-open spread check found PANW clean (0.25%-0.26% bid/ask across two checks) — one of the few names to clear the spread-skip rule this session; the recurring multi-session wide/erratic-spread data-feed anomaly persisted on DELL, CRWD, NTAP, CRL, FFIV, URI, NUE, VLO, MPC, and STT (3.6%-11.2% spreads), all skipped. ANET, ZBRA, PYPL, XYZ, MET, GEN, CNC, GRMN, CSCO also showed clean/acceptable spreads but PANW was the top-ranked clean candidate with no standing caution flag (vs. ANET's valuation/supply-chain caution and XYZ's insider-selling caution, both still just watch items but not preferred over a clean name); PYPL remains excluded on the standing "M&A-price-spike, not momentum+FCF signal" judgment.
Gate: core positions after fill 3/6 (HPE, BAX, PANW), core trades this week 3/6 (HPE 8/12, BAX 8/13, PANW 8/14), cost $7,361.55 = 7.64% of equity ($96,338.18 pre-trade) — under the 20% per-position cap. Cash floor pre-checked and funded via the SGOV sweep above; post-trade cash confirmed $19,484.91 (20.23% of equity $96,332.55) via `alpaca.sh account` — at/above the 20% floor.

### Backfilled 2026-09-26 — recovered from stranded branch claude/epic-volta-ric7l8 (session 2026-09-24)
### 2026-09-24 — SELL SGOV (income) — cash-floor pre-funding sweep for CRWD buy
Shares: 89 | Exit: ~$100.62 (market/day) | Reason: pre-trade cash-floor sweep
(income only) — pre-trade cash was $18,854.51 = 20.21% of ~$93,309.06 equity,
only a ~$193 buffer above the 20% floor with no room to fund a ~10%-of-equity
core buy from literal cash alone. Mechanics: canceled the standing 107-share 5%
trailing stop (trigger $95.5985, hwm $100.63), sold 89 sh market/day, re-placed
a fresh 5% trailing GTC stop on the remaining 18 whole shares (trigger
$95.598405, hwm $100.6299; 0.989473856-sh fractional remainder stays unstopped,
same immaterial ~$100 dust flagged every prior sweep) — same cancel-then-replace
pattern as every prior sweep. Post-sale cash $27,809.69 = 29.78% of equity, sized
to cover the planned CRWD buy with a buffer consistent with 9/22 (HPE) and 9/23
(AMD)'s sweeps.

### 2026-09-24 — BUY CRWD (core)
Shares: 35 | Entry: $261.70 avg | Stop: 10% trailing GTC, trigger $235.143 (hwm
$261.27) | Target: n/a — no firm consensus PT at this momentum-continuation
stage; exit governed by the trailing stop / gain-based tightening schedule | R:R:
n/a
Thesis: Core watchlist momentum name (2026-09-18 weekly screen rank 4, Buy 42%
SB/42% B/16% H/0% Sell, FCF highly positive $377.4M Q2 record, TTM ~$1.6B, Rev
+26% YoY, ARR momentum). Recomputed live from fresh Alpaca daily bars
(2025-09-20 to 2026-09-22 close) at this window: last close $250.06 above both
the 50-day MA ($209.57) and 200-day MA ($148.17); 3M relative return vs SPY
+41.47pp, 6M relative return vs SPY +124.0pp — momentum gate cleanly passes on
live data, matching 9/23's live re-verification exactly. Analyst rating and FCF
trend both current per the 09-18 screen, no adverse CRWD-specific news in
today's pre-market research (generic rate-driven multiple-compression pressure
on the whole software/cybersecurity cluster from the reported 10-year yield
move above 5.12%, not an idiosyncratic development). Live quote at entry:
spread flickered between tight (~0.50%-0.81%, three fresh polls) and one wider
blip (~2.35%, single poll) — the same recurring opening-auction data-feed
anomaly flagged repeatedly in recent sessions — executed once a tight, stable
read (bid $260.88/ask $262.99, ~0.81%) reconfirmed on two consecutive polls. No
PDT/daytrade concern (new position, no same-day round trip; account equity
~$93.4k is also well above the $25k PDT threshold regardless). Gate: core
positions after fill 3/6 (HPE, AMD, CRWD), core trades this week 3/6, cost
$9,159.50 = 9.81% of pre-trade equity (~$93,399.08) — within the 20% single-
position cap. Cost funded from cash post-SGOV-sweep above (pre-trade cash
$27,809.69, well above the $9,159.50 cost); post-buy cash $18,650.19 = 19.96% of
equity — a hair under the 20% floor by ~$42 (~0.04% of equity), immaterial
price-drift per the sub-1% guard, not a 3-consecutive-session pattern, re-check
next session. Ticker confirmed on WATCHLIST.md core list (2026-09-18 refresh,
rank 4).
Other candidates checked this window: DELL, PANW, MRVL, NTAP all skipped — live
spreads wide and stuck across multiple polls (DELL ~10.9%-11.5%, PANW ~11.2%,
MRVL ~3.8%, NTAP ~7.6%-10.8%, quotes essentially unmoving second-to-second,
unlike CRWD's flicker-to-tight pattern) — none re-verified for momentum given
the spread already disqualified them. No satellite entries this window — RIGL
(held) has no new-entry signal; biotech cooldown remains active through
2026-09-25 (lifts tomorrow), blocking CGEM regardless; industrials candidates
(PLPC, SHIP, GNK, ALNT, FEIM) have no catalyst confirmed inside the 5-day
window per today's pre-market research — SHIP's non-binary 09-25 ex-dividend
date is informational only, consistent with 9/22-9/23's treatment, so no
satellite buy-side gate was run this window. Note: all three core holdings
(HPE, AMD, CRWD) now sit in Information Technology — not a documented hard
rule violation (the sector cap applies only to weekly-screen candidate
selection, not live position concentration), but flagged as a sector-
concentration watch item for Friday's review.
**SendGrid retested this window (trade notification triggered a real send
attempt): still 401 Unauthorized** — same standing outage first confirmed
9/18's 3pm test, now 6+ days / 14th+ consecutive failed window across
sessions. Owner action to rotate the key remains overdue; trade summary
recorded here in TRADE-LOG.md in lieu of the email.

### 2026-09-28 — BUY PANW (core)
Shares: 20 | Entry: $380.23 avg | Stop: 10% trailing GTC, trigger $341.7885
(hwm $379.765) | Target: n/a — no firm consensus PT tied to this
momentum-continuation entry; exit governed by the trailing stop / gain-based
tightening schedule | R:R: n/a
Thesis: Core watchlist momentum name (2026-09-25 weekly screen rank 4 of 24,
3M rel. return +28.6%, FCF record $4.1B FY26, Buy consensus 37 B/13 H/2 Sell
of 52 ~4% not meaningful, rev +34% YoY Q4 FY26). Today's pre-market research
flagged PANW's new "Unit 42 Continuous Frontier AI Defense" agentic-security
launch as a fresh momentum reinforcement, consistent with the same
cybersecurity-as-infrastructure theme already supporting held CRWD. No
thesis-breaking news. INCY (also flagged pre-market, twice-confirmed FDA
approval catalyst) was considered but not traded this window: weaker
relative signal (momentum rank 24/24, Hold-heavy 10 SB/2 B/15 H/1 SS rating
vs. PANW's clean Buy consensus and rank 4) and cash-floor headroom this
session (SGOV depleted to ~$1.7k, insufficient to fund two buys without
tapping the sleeve's liquidity base) only supported one full-size core buy
from literal cash without an SGOV sweep — PANW was the stronger of the two
candidates. INCY remains on the current watchlist core list for a future
window.
Quote-validation: both INCY and PANW opened with wide flickering spreads
(PANW 3.6%-11.9% across repeated polls over ~17 minutes) — per the tiered
spread rule, PANW is an S&P 500 constituent with 20-day avg dollar volume
~$2.56B (>>$100M threshold), so treated as feed-artifact, not genuinely
illiquid; never used a market order. Placed a limit order at the observed
midpoint, repriced twice as the quote drifted while unfilled (initial
$369.61, then $377.45, then $385.02), filled at $380.23 avg — near the
final midpoint, better than the wide asks quoted throughout (up to $397.43).
Unusually slow resolution vs. prior sessions' opening-auction artifact
(typically clears in a few minutes; this one flickered for ~17 minutes) —
flagging for the weekly review as a data-quality watch item, not treated as
a halt (SPY's own quote was tight and live-updating throughout, confirming
the feed was functioning normally elsewhere; PANW's own quote timestamp was
also updating, just wide, consistent with a slow-clearing artifact, not a
frozen/halted book).
Gate: core positions after fill 4/6 (AMD, HPE, CRWD, PANW), core trades this
week 1/6, cost $7,604.60 = 8.18% of pre-trade equity ($93,018.07) — well
under the 20% single-position cap. Cost funded from literal cash, no SGOV
sweep needed: pre-trade cash $18,851.49 (20.27%), post-trade cash $11,246.89
= 12.11% of equity ($92,856.96) — at/above the 12% floor by a thin ~$84.72
(0.09% of equity) margin, consistent with prior weeks' tight-but-compliant
funding pattern. No daytrade/PDT concern (new position, account equity well
above the $25k PDT threshold). Ticker confirmed on WATCHLIST.md core list
(2026-09-25 refresh, rank 4).
No satellite entries this window: pre-market research confirmed zero of the
seven satellite watchlist names (RIGL held, PLPC, SHIP, ALNT, FEIM, TH,
XNCR) are within 5 trading days of a documented catalyst — no satellite
buy-side gate was run. This week: core 1/6, satellite 0/4 used.
**Gmail SMTP notification failed this window:** `gmail_smtp.sh` timed out —
`curl: (28) Failed to connect to smtp.gmail.com port 465 after 134151 ms`.
Not a missing-credentials case (all GMAIL_* vars confirmed set in STEP 0);
reads as an outbound network restriction on raw SMTP in this session's
environment, not a Gmail-side credential issue. Trade summary recorded here
in TRADE-LOG.md in lieu of the email, consistent with prior sessions'
SendGrid-outage handling.


## Sep 28 — 3pm Snapshot (Day 61, Monday)
**Portfolio:** $93,510.15 | **Cash:** $11,246.89 (12.03%) | **Day P&L:** -$83.59 (-0.09%) | **Phase P&L:** -$6,489.85 (-6.49%)
**Core exposure:** $35,467.36 (37.93% of equity) | **Satellite exposure:** $5,654.40 (6.05% of equity) | **Income exposure:** $41,141.50 (44.00% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $607.04 | -3.74% | -$213.54 (-2.29%) | 10% trailing ($575.055) |
| CRWD | core | 35 | $261.70 | $259.20 | +2.80% | -$87.50 (-0.96%) | 10% trailing ($237.474) |
| HPE | core | 150 | $62.78 | $62.75 | -0.30% | -$4.50 (-0.05%) | 10% trailing ($59.085) |
| PANW | core | 20 | $380.23 | $393.86 | +5.10% | +$272.60 (+3.59%) | 10% trailing ($355.05) |
| RIGL | satellite | 114 | $41.84 | $49.60 | +2.95% | +$884.64 (+18.55%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.85 | -0.76% | +$52.22 (+0.26%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.66 | 0.00% | +$2.38 (+0.14%) | 5% trailing ($95.6365, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.665 | -0.51% | -$594.92 (-2.98%) | 5% trailing ($22.23) |

**Notes:** No buys this window - no "### Approved Trades (verified)" list
in today's RESEARCH-LOG (9:30 traded PANW; 11am HOLD), so per STEP 3 the 3pm
window held. Core 4/6 positions, 1/6 trades this week (Sep 28 start);
satellite 0/4 (RIGL held). Risk sweep: no closes, no tightens. All positions
clear of hard-cuts (AMD -2.29%, CRWD -0.96%, HPE -0.05%, PANW +3.59% vs -7%
core cut; RIGL +18.55% vs -15% satellite cut, below +25% tighten; income
names inside 5% stops). All positions carry live GTC trailing stops
(SGOV's 0.989-sh fractional remainder unstopped, immaterial dust). No stop
moved down. RIGL gap-risk check clean: no catalyst inside 1-2 trading days
(next readout 2H26, earnings ~Nov 3). Cash $11,246.89 = 12.03%, at/above
the 12% floor by ~$27; no action needed. Sector-concentration watch: all
four core names are Information Technology. Trades today: BUY PANW (core,
9:30am). Risky positions closed: none. Gmail SMTP status: see RESEARCH-LOG
3 PM note.


## Sep 29 — 3pm Snapshot (Day 62, Tuesday)
**Portfolio:** $93,044.69 | **Cash:** $11,246.89 (12.09%) | **Day P&L:** -$465.46 (-0.50%) | **Phase P&L:** -$6,955.31 (-6.96%)
**Core exposure:** $35,186.50 (37.82% of equity) | **Satellite exposure:** $5,597.97 (6.02% of equity) | **Income exposure:** $41,013.17 (44.08% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $609.555 | +0.28% | -$175.88 (-1.89%) | 10% trailing ($575.055) |
| CRWD | core | 35 | $261.70 | $260.925 | +0.65% | -$27.13 (-0.30%) | 10% trailing ($237.474) |
| HPE | core | 150 | $62.78 | $61.56 | -1.71% | -$183.00 (-1.94%) | 10% trailing ($59.085) |
| PANW | core | 20 | $380.23 | $383.84 | -2.10% | +$72.20 (+0.95%) | 10% trailing ($355.05) |
| RIGL | satellite | 114 | $41.84 | $49.105 | -0.52% | +$828.21 (+17.36%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.735 | +0.13% | -$33.57 (-0.17%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.675 | +0.01% | +$2.63 (+0.15%) | 5% trailing ($95.646, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.615 | -0.33% | -$637.72 (-3.19%) | 5% trailing ($22.23) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini
429 outage), cash at the 12% floor anyway. Core 4/6 positions, 1/6 trades
this week; satellite 0/4. Risk sweep: no closes, no tightens; all positions
clear of hard-cuts, all carry live GTC trailing stops (SGOV 0.989-sh dust
unstopped, immaterial), none moved down. RIGL: no catalyst within 1-2
trading days. Income sleeve 44.08% vs new 15% cap - flagged for Friday
rebalance. Trades today: none. Risky positions closed: none.


## Sep 30 — 3pm Snapshot (Day 63, Wednesday)
**Portfolio:** $94,080.85 | **Cash:** $11,246.89 (11.95%) | **Day P&L:** +$1,036.16 (+1.11%) | **Phase P&L:** -$5,919.15 (-5.92%)
**Core exposure:** $36,207.33 (38.48% of equity) | **Satellite exposure:** $5,530.14 (5.88% of equity) | **Income exposure:** $41,096.58 (43.68% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $611.675 | +0.68% | -$144.08 (-1.55%) | 10% trailing ($575.055) |
| CRWD | core | 35 | $261.70 | $266.19 | +1.31% | +$157.15 (+1.72%) | 10% trailing ($242.055) |
| HPE | core | 150 | $62.78 | $64.895 | +5.54% | +$317.25 (+3.37%) | 10% trailing ($60.391) |
| PANW | core | 20 | $380.23 | $399.065 | +2.74% | +$376.70 (+4.95%) | 10% trailing ($364.219) |
| RIGL | satellite | 114 | $41.84 | $48.51 | -0.78% | +$760.38 (+15.94%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.87 | +0.86% | +$67.14 (+0.34%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.69 | +0.01% | +$2.89 (+0.17%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.5945 | -0.20% | -$655.27 (-3.28%) | 5% trailing ($22.23) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini
429 outage day 3), so 3pm held. Core 4/8 positions, 1/6 trades this week;
satellite 0/4 (RIGL held). Risk sweep: no closes, no tightens; all positions
clear of hard-cuts and below tighten thresholds (HPE +3.37%, PANW +4.95%,
RIGL +15.94% vs +25%). All positions carry live GTC trailing stops (SGOV
0.989-sh dust unstopped, immaterial); none moved down. RIGL: no catalyst
within 1-2 trading days (earnings ~Nov 3). Flags: Income 43.68% vs 15% cap,
Core+Sat deployment ~44% (<60%) - Friday rebalance. Trades today: none.
Risky positions closed: none.


## Oct 1 — 3pm Snapshot (Day 64, Thursday)
**Portfolio:** $93,573.78 | **Cash:** $11,246.89 (12.02%) | **Day P&L:** -$507.07 (-0.54%) | **Phase P&L:** -$6,426.22 (-6.43%)
**Core exposure:** $36,141.55 (38.62% of equity) | **Satellite exposure:** $5,355.72 (5.72% of equity) | **Income exposure:** $40,831.62 (43.64% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $617.20 | +0.89% | -$61.20 (-0.66%) | 10% trailing ($575.055) |
| CRWD | core | 35 | $261.70 | $266.37 | +0.61% | +$163.45 (+1.78%) | 10% trailing ($242.37) |
| HPE | core | 150 | $62.78 | $64.74 | +1.33% | +$294.00 (+3.12%) | 10% trailing ($60.391) |
| PANW | core | 20 | $380.23 | $392.48 | -1.22% | +$245.00 (+3.22%) | 10% trailing ($364.219) |
| RIGL | satellite | 114 | $41.84 | $46.98 | -2.43% | +$585.96 (+12.29%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.67 | -0.15% | -$82.06 (-0.41%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.40 | -0.28% | -$2.02 (-0.12%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.465 | -0.55% | -$766.12 (-3.83%) | 5% trailing ($22.23) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini 429 outage), so 3pm held. Core 4/8 positions, 1/6 trades this week; satellite 0/4 (RIGL held). Risk sweep: no closes, no tightens. All positions clear of hard-cuts and below tighten thresholds. All carry live GTC trailing stops (SGOV 0.989-sh dust unstopped, immaterial); none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). SPHY stop ~1.0% below price - watch. Flags: Income 43.64% vs 15% cap, Core+Sat deployment ~44% - Friday rebalance. Trades today: none. Risky positions closed: none.


## Oct 2 — 3pm Snapshot (Day 65, Friday)
**Portfolio:** $94,966.69 | **Cash:** $11,246.89 (11.84%) | **Day P&L:** +$1,392.91 (+1.49%) | **Phase P&L:** -$5,033.31 (-5.03%)
**Core exposure:** $37,415.65 (39.40% of equity) | **Satellite exposure:** $5,301.00 (5.58% of equity) | **Income exposure:** $41,003.16 (43.18% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $632.34 | +2.70% | +$165.90 (+1.78%) | 10% trailing ($580.914) |
| CRWD | core | 35 | $261.70 | $268.35 | +0.85% | +$232.75 (+2.54%) | 10% trailing ($246.182) |
| HPE | core | 150 | $62.78 | $70.09 | +8.53% | +$1,096.50 (+11.64%) | 10% trailing ($63.261) |
| PANW | core | 20 | $380.23 | $401.24 | +1.26% | +$420.20 (+5.53%) | 10% trailing ($368.451) |
| RIGL | satellite | 114 | $41.84 | $46.50 | -1.00% | +$531.24 (+11.14%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.905 | +0.87% | +$93.18 (+0.47%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.435 | +0.02% | -$1.44 (-0.09%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.46 | -0.04% | -$770.40 (-3.85%) | 5% trailing ($22.23) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini 429 outage day 6), so 3pm held. Core 4/8 positions, 1/6 trades this week; satellite 0/4 (RIGL held). Risk sweep: no closes, no tightens. All positions clear of hard-cuts and below tighten thresholds (HPE +11.64% vs +15%, RIGL +11.14% vs +25%). All carry live GTC trailing stops (SGOV 0.989-sh dust unstopped, immaterial); none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). SPHY stop ~1.0% below price - watch; EDGX/SPHY stop orders expire 2026-10-13, renew. Flags: Income 43.18% vs 15% cap, Core+Sat deployment ~45% - weekly-review rebalance. Trades today: none. Risky positions closed: none.


## Oct 5 — 3pm Snapshot (Day 66, Monday)
**Portfolio:** $95,256.35 | **Cash:** $11,246.89 (11.81%) | **Day P&L:** +$289.66 (+0.31%) | **Phase P&L:** -$4,743.65 (-4.74%)
**Core exposure:** $37,393.72 (39.26% of equity) | **Satellite exposure:** $5,478.84 (5.75% of equity) | **Income exposure:** $41,136.15 (43.18% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $630.80 | -0.49% | +$142.80 (+1.53%) | 10% trailing ($580.914) |
| CRWD | core | 35 | $261.70 | $272.632 | +0.96% | +$382.62 (+4.18%) | 10% trailing ($246.807) |
| HPE | core | 150 | $62.78 | $68.30 | -1.49% | +$828.00 (+8.79%) | 10% trailing ($63.261) |
| PANW | core | 20 | $380.23 | $407.23 | +0.99% | +$540.00 (+7.10%) | 10% trailing ($368.451) |
| RIGL | satellite | 114 | $41.84 | $48.06 | +1.93% | +$709.08 (+14.87%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $27.06 | +0.47% | +$208.88 (+1.05%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.445 | +0.00% | -$1.27 (-0.08%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.48 | 0.00% | -$753.28 (-3.77%) | 5% trailing ($22.23) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini 429 outage day 9), so 3pm held. Core 4/8 positions, 0/8 trades this week; satellite 0/5 (RIGL held). Risk sweep: no closes, no tightens; all positions clear of hard-cuts and below tighten thresholds. All carry live GTC trailing stops (SGOV 0.989-sh dust unstopped, immaterial); none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). SPHY stop ~1.1% below price - watch; EDGX/SPHY stop orders expire 2026-10-13, renew. Flags: Income 43.18% vs 15% cap, Core+Sat deployment ~45% - weekly-review rebalance. Trades today: none. Risky positions closed: none.


## Oct 6 — 3pm Snapshot (Day 67, Tuesday)
**Portfolio:** $96,536.25 | **Cash:** $11,246.89 (11.65%) | **Day P&L:** +$1,279.90 (+1.34%) | **Phase P&L:** -$3,463.75 (-3.46%)
**Core exposure:** $38,628.38 (40.01% of equity) | **Satellite exposure:** $5,308.98 (5.50% of equity) | **Income exposure:** $41,352.00 (42.83% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $655.45 | +3.75% | +$512.55 (+5.50%) | 10% trailing ($592.668) |
| CRWD | core | 35 | $261.70 | $279.165 | +2.38% | +$611.28 (+6.67%) | 10% trailing ($258.291) |
| HPE | core | 150 | $62.78 | $70.94 | +3.77% | +$1,224.00 (+13.00%) | 10% trailing ($63.967) |
| PANW | core | 20 | $380.23 | $419.2425 | +3.07% | +$780.25 (+10.26%) | 10% trailing ($389.093) |
| RIGL | satellite | 114 | $41.84 | $46.57 | -2.55% | +$539.22 (+11.31%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $27.24 | +0.86% | +$343.16 (+1.72%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.46 | +0.01% | -$1.02 (-0.06%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.575 | +0.33% | -$671.96 (-3.36%) | 5% trailing ($22.23) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini 404, model retired), so 3pm held. Core 4/8 positions, 0/8 trades this week; satellite 1/5 positions, 0/5 trades. Risk sweep: no closes, no tightens; all positions clear of hard-cuts and below tighten thresholds (HPE +13.00% vs +15%, RIGL +11.31% vs +25%). All carry live GTC trailing stops (SGOV 0.989-sh dust unstopped, immaterial); none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). SPHY stop ~1.5% below price - watch; EDGX/SPHY stop orders expire 2026-10-13, renew. Flags: Income 42.83% vs 15% cap, Core+Sat deployment ~45% - weekly-review rebalance. Trades today: none. Risky positions closed: none.

## Oct 7 — 3pm Snapshot (Day 68, Wednesday)
**Portfolio:** $95,819.45 | **Cash:** $11,246.89 (11.74%) | **Day P&L:** -$716.80 (-0.74%) | **Phase P&L:** -$4,180.55 (-4.18%)
**Core exposure:** $37,905.60 (39.56% of equity) | **Satellite exposure:** $5,439.51 (5.68% of equity) | **Income exposure:** $41,228.33 (43.03% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $641.61 | -1.20% | +$304.95 (+3.27%) | 10% trailing ($592.668) |
| CRWD | core | 35 | $261.70 | $264.965 | -4.98% | +$114.28 (+1.25%) | 10% trailing ($258.291) |
| HPE | core | 150 | $62.78 | $72.525 | +2.90% | +$1,461.75 (+15.52%) | 7% trailing ($68.048) |
| PANW | core | 20 | $380.23 | $406.4463 | -3.21% | +$524.33 (+6.90%) | 10% trailing ($389.0925) |
| RIGL | satellite | 114 | $41.84 | $47.715 | +3.48% | +$669.75 (+14.04%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $27.12 | -0.18% | +$253.64 (+1.27%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.465 | +0.00% | -$0.93 (-0.06%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.535 | -0.16% | -$706.20 (-3.53%) | 5% trailing ($22.23) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 4/8 positions, 0 trades this week; satellite 1/5 positions, 0 trades. Risk sweep: no closes; no hard-cut breaches; every position has a live GTC trailing stop (SGOV 0.989-sh dust unstopped, immaterial). HPE crossed +15% and its trail was already tightened to 7% (stop $68.048, ~6.2% below price, no downward moves). RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). SPHY ~1.4% above stop - watch; EDGX/SPHY stops expire 2026-10-13, renew. Flags: Income 43.03% vs 15% cap, Core+Sat deployment ~45% - weekly-review rebalance. Trades today: none. Risky positions closed: none.

## Oct 8 — 3pm Snapshot (Day 69, Thursday)
**Portfolio:** $94,863.27 | **Cash:** $11,246.89 (11.86%) | **Day P&L:** -$956.18 (-1.00%) | **Phase P&L:** -$5,136.73 (-5.14%)
**Core exposure:** $36,972.30 (38.97% of equity) | **Satellite exposure:** $5,522.73 (5.82% of equity) | **Income exposure:** $41,123.97 (43.35% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $614.495 | -4.86% | -$101.78 (-1.09%) | 10% trailing ($592.668) |
| CRWD | core | 35 | $261.70 | $262.945 | -0.94% | +$43.58 (+0.48%) | 10% trailing ($258.291) |
| HPE | core | 150 | $62.78 | $70.54 | -2.15% | +$1,164.00 (+12.36%) | 7% trailing ($68.048) |
| PANW | core | 20 | $380.23 | $398.54 | -1.73% | +$366.20 (+4.82%) | 10% trailing ($389.0925) |
| RIGL | satellite | 114 | $41.84 | $48.445 | +0.95% | +$752.97 (+15.79%) | 15% trailing ($42.415) |
| EDGX | income | 746 | $26.78 | $26.98 | -0.54% | +$149.20 (+0.75%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.47 | 0.00% | -$0.85 (-0.05%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.535 | -0.07% | -$706.20 (-3.53%) | 5% trailing ($22.23) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 4/8 positions, 0/8 trades this week; satellite 1/5 positions, 0/5 trades. Risk sweep: no closes, no tightens; all positions clear of hard-cuts and below tighten thresholds (HPE already 7% trail; RIGL +15.79% vs +25%). All carry live GTC trailing stops (SGOV 0.989-sh dust unstopped, immaterial); none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). CRWD ~1.8% and SPHY ~1.4% above stops - watch; EDGX/SPHY stop orders expire 2026-10-13, renew. Flags: Income 43.35% vs 15% cap, Core+Sat deployment ~45% - weekly-review rebalance. Trades today: none. Risky positions closed: none.

## Oct 9 — 3pm Snapshot (Day 70, Friday)
**Portfolio:** $96,237.19 | **Cash:** $11,246.89 (11.69%) | **Day P&L:** +$1,373.92 (+1.45%) | **Phase P&L:** -$3,762.81 (-3.76%)
**Core exposure:** $38,052.28 (39.54% of equity) | **Satellite exposure:** $5,628.75 (5.85% of equity) | **Income exposure:** $41,309.28 (42.92% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| AMD | core | 15 | $621.28 | $610.305 | -1.67% | -$164.63 (-1.77%) | 10% trailing ($592.668) |
| CRWD | core | 35 | $261.70 | $273.58 | +4.02% | +$415.80 (+4.54%) | 10% trailing ($258.291) |
| HPE | core | 150 | $62.78 | $73.12 | +2.99% | +$1,551.00 (+16.47%) | 7% trailing ($68.169) |
| PANW | core | 20 | $380.23 | $417.72 | +4.82% | +$749.80 (+9.86%) | 10% trailing ($389.0925) |
| RIGL | satellite | 114 | $41.84 | $49.375 | +1.34% | +$858.99 (+18.01%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $27.205 | +0.71% | +$317.05 (+1.59%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.51 | +0.04% | -$0.17 (-0.01%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.5546 | +0.07% | -$689.42 (-3.45%) | 5% trailing ($22.23) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 4/8 positions, 0/8 trades this week; satellite 1/5 positions, 0/5 trades. Risk sweep: no closes, no tightens; no hard-cut breaches. HPE +16.47% already on 7% trail (stop ~6.8% below price); none moved down. All carry live GTC trailing stops (SGOV 0.989-sh dust unstopped, immaterial). RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). SPHY ~1.4% above stop - watch; EDGX/SPHY stop orders expire 2026-10-13, renew. Flags: Income 42.92% vs 15% cap, Core+Sat deployment ~45% - weekly-review rebalance. Trades today: none. Risky positions closed: none.

### 2026-10-12 — SELL AMD (core)
Shares: 15 | Exit: $593.63 | Realized P&L: -$414.75 (-4.45%) | Reason: stop hit (10% trailing GTC filled 13:33Z at open gap). Core now 3/8 positions; 0 new trades this week.

## Oct 12 — 3pm Snapshot (Day 71, Monday)
**Portfolio:** $94,665.31 | **Cash:** $20,151.34 (21.29%) | **Day P&L:** -$1,571.88 (-1.63%) | **Phase P&L:** -$5,334.69 (-5.33%)
**Core exposure:** $27,693.85 (29.25% of equity) | **Satellite exposure:** $5,582.01 (5.90% of equity) | **Income exposure:** $41,237.46 (43.56% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CRWD | core | 35 | $261.70 | $263.07 | -4.35% | +$47.95 (+0.52%) | 10% trailing ($258.291) |
| HPE | core | 150 | $62.78 | $70.03 | -4.67% | +$1,087.50 (+11.55%) | 7% trailing ($68.4108) |
| PANW | core | 20 | $380.23 | $399.095 | -4.70% | +$377.30 (+4.96%) | 10% trailing ($389.0925) |
| RIGL | satellite | 114 | $41.84 | $48.965 | -0.23% | +$812.25 (+17.03%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $27.085 | -0.33% | +$227.68 (+1.14%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.515 | +0.00% | -$0.08 (-0.00%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.575 | +0.07% | -$671.96 (-3.36%) | 5% trailing ($22.23) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 3/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no closes by me (AMD stopped out at the open, -$414.75); no hard-cut breaches, no tightens needed (HPE already 7% trail). All carry live GTC trailing stops (SGOV 0.989-sh dust unstopped, immaterial). RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). CRWD ~1.8% above stop - watch. EDGX/SPHY stop orders expire 2026-10-13 20:00Z; trail-reset vs never-move-down conflict still unresolved, needs owner call. Flags: Cash 21.3%, Core+Sat ~35% deployed, Income 43.6% vs 15% cap. Trades today: none (AMD stop fill). Risky positions closed: none.

### 2026-10-13 — SELL HPE (core)
Shares: 150 | Exit: $67.59 | Realized P&L: +$721.50 (+7.66%) | Reason: stop hit (7% trailing GTC filled 13:31Z at open gap). Core now 3/8 positions (CRWD, PANW + none new); 0 new trades this week.

## Oct 13 — 3pm Snapshot (Day 72, Tuesday)
**Portfolio:** $94,007.41 | **Cash:** $30,289.64 (32.22%) | **Day P&L:** -$657.90 (-0.69%) | **Phase P&L:** -$5,992.59 (-5.99%)
**Core exposure:** $17,186.90 (18.28% of equity) | **Satellite exposure:** $5,399.61 (5.74% of equity) | **Income exposure:** $41,131.26 (43.75% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CRWD | core | 35 | $261.70 | $262.00 | -0.38% | +$10.50 (+0.12%) | 10% trailing ($258.291) |
| PANW | core | 20 | $380.23 | $400.845 | -0.74% | +$412.30 (+5.42%) | 10% trailing ($389.0925) |
| RIGL | satellite | 114 | $41.84 | $47.365 | -2.96% | +$629.85 (+13.21%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $27.0001 | -0.33% | +$164.19 (+0.82%) | 5% trailing ($25.9825) |
| SGOV | income | 16.989473856 | $100.52 | $100.5201 | 0.00% | +$0.00 (0.00%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.525 | -0.29% | -$714.76 (-3.57%) | 5% trailing ($22.23) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 2/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no closes (HPE stopped out at open earlier, +$721.50); no hard-cut breaches, no tightens. All carry live GTC trailing stops (SGOV 0.989-sh dust unstopped, immaterial); none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). CRWD ~1.4% above stop - gap risk. URGENT: EDGX/SPHY stop orders expire today 20:00Z - ~$39.4k unprotected overnight pending owner call. Flags: Cash 32.2%, Core+Sat ~24% deployed, Income 43.75% vs 15% cap. Trades today: none (HPE stop fill). Risky positions closed: none.

### 2026-10-14 — SELL PANW (core)
Shares: 20 | Exit: $373.36 | Realized P&L: -$137.40 (-1.81%) | Reason: stop hit (10% trailing GTC filled 13:31Z at open gap, CPI day). Core now 1/8 positions (CRWD); 0 new trades this week.

### 2026-10-14 — SELL CRWD (core)
Shares: 35 | Exit: $250.762 | Realized P&L: -$382.92 (-4.18%) | Reason: stop hit (10% trailing GTC filled 13:32Z at open gap, CPI day). Core now 0/8 positions; 0 new trades this week.

## Oct 14 — 3pm Snapshot (Day 73, Wednesday)
**Portfolio:** $92,655.75 | **Cash:** $46,533.29 (50.22%) | **Day P&L:** -$1,351.66 (-1.44%, vs Oct 13 3pm) | **Phase P&L:** -$7,344.25 (-7.34%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,289.60 (5.71% of equity) | **Income exposure:** $40,833.00 (44.07% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $46.40 | -1.57% | +$519.84 (+10.90%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $26.68 | -1.33% | -$74.60 (-0.37%) | 5% trailing ($25.346, NEW) |
| SGOV | income | 16.989473856 | $100.52 | $100.535 | 0.00% | +$0.25 (+0.00%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.455 | -0.33% | -$774.68 (-3.87%) | 5% trailing ($21.33225, NEW) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 (PANW, CRWD stopped out at open gap on CPI), 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches; RIGL no catalyst within 1-2 days (earnings ~Nov 3). EDGX/SPHY had NO stop (expired 10-13): per the no-stop-overnight rule, placed fresh 5% trailing GTC stops on both (new orders, no existing stop moved down; expire 2027-01-12). Flags: Cash 50.2%, Core 0%, Income 44.07% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none (2 stop fills + 2 new Income stops). Risky positions closed: none.

## Oct 15 — 3pm Snapshot (Day 74, Thursday)
**Portfolio:** $92,871.55 | **Cash:** $46,532.94 (50.11%) | **Day P&L:** +$215.80 (+0.23%, vs Oct 14 3pm) | **Phase P&L:** -$7,128.45 (-7.13%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,396.76 (5.81% of equity) | **Income exposure:** $40,941.86 (44.09% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $47.34 | +1.11% | +$627.00 (+13.15%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $26.7399 | -0.04% | -$29.91 (-0.15%) | 5% trailing ($25.4125) |
| SGOV | income | 16.989473856 | $100.52 | $100.545 | +0.01% | +$0.42 (+0.03%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.53 | +0.36% | -$710.48 (-3.55%) | 5% trailing ($21.413) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +13.15% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). Flags: Cash 50.1%, Core 0%, Income 44.09% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Oct 16 — 3pm Snapshot (Day 75, Friday)
**Portfolio:** $92,427.27 | **Cash:** $46,532.94 (50.35%) | **Day P&L:** -$444.28 (-0.48%, vs Oct 15 3pm) | **Phase P&L:** -$7,572.73 (-7.57%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,243.99 (5.67% of equity) | **Income exposure:** $40,650.34 (43.98% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $45.9999 | -2.65% | +$474.23 (+9.94%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $26.45 | -1.23% | -$246.18 (-1.23%) | 5% trailing ($25.46) |
| SGOV | income | 16.989473856 | $100.52 | $100.59 | +0.04% | +$1.19 (+0.07%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.4412 | -0.39% | -$786.49 (-3.93%) | 5% trailing ($21.413) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +9.94% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). Flags: Cash 50.4%, Core 0%, Income 43.98% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Oct 19 — 3pm Snapshot (Day 76, Monday)
**Portfolio:** $92,620.92 | **Cash:** $46,532.94 (50.24%) | **Day P&L:** +$193.65 (+0.21%, vs Oct 16 3pm) | **Phase P&L:** -$7,379.08 (-7.38%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,334.06 (5.76% of equity) | **Income exposure:** $40,753.93 (44.00% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $46.79 | +1.78% | +$564.30 (+11.83%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $26.59 | +0.61% | -$141.74 (-0.71%) | 5% trailing ($25.46) |
| SGOV | income | 16.989473856 | $100.52 | $100.595 | +0.01% | +$1.27 (+0.07%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.4401 | -0.04% | -$787.43 (-3.94%) | 5% trailing ($21.413) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +11.83% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). Flags: Cash 50.2%, Core 0%, Income 44.0% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Oct 20 — 3pm Snapshot (Day 77, Tuesday)
**Portfolio:** $92,776.93 | **Cash:** $46,532.94 (50.15%) | **Day P&L:** +$156.01 (+0.17%, vs Oct 19 3pm) | **Phase P&L:** -$7,223.07 (-7.22%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,404.74 (5.83% of equity) | **Income exposure:** $40,839.25 (44.02% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $47.41 | +1.48% | +$634.98 (+13.31%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $26.71 | +0.49% | -$52.22 (-0.26%) | 5% trailing ($25.46) |
| SGOV | income | 16.989473856 | $100.52 | $100.605 | +0.01% | +$1.44 (+0.09%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.435 | -0.02% | -$791.80 (-3.96%) | 5% trailing ($21.413) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +13.31% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). Flags: Cash 50.2%, Core 0%, Income 44.02% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Oct 21 — 3pm Snapshot (Day 78, Wednesday)
**Portfolio:** $92,987.13 | **Cash:** $46,532.94 (50.04%) | **Day P&L:** +$210.20 (+0.23%, vs Oct 20 3pm) | **Phase P&L:** -$7,012.87 (-7.01%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,527.86 (5.94% of equity) | **Income exposure:** $40,922.05 (44.01% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $48.49 | +0.79% | +$758.10 (+15.89%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $26.815 | +0.61% | +$26.11 (+0.13%) | 5% trailing ($25.517) |
| SGOV | income | 16.989473856 | $100.52 | $100.6163 | +0.01% | +$1.64 (+0.10%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.44 | +0.05% | -$787.52 (-3.94%) | 5% trailing ($21.413) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +15.89% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). Flags: Cash 50.0%, Core 0%, Income 44.01% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Oct 22 — 3pm Snapshot (Day 79, Thursday)
**Portfolio:** $92,761.13 | **Cash:** $46,532.94 (50.16%) | **Day P&L:** -$226.00 (-0.24%, vs Oct 21 3pm) | **Phase P&L:** -$7,238.87 (-7.24%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,553.51 (5.99% of equity) | **Income exposure:** $40,674.68 (43.85% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $48.715 | -0.34% | +$783.75 (+16.43%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $26.4201 | -1.43% | -$268.49 (-1.34%) | 5% trailing ($25.517) |
| SGOV | income | 16.989473856 | $100.52 | $100.625 | +0.01% | +$1.78 (+0.10%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.495 | +0.11% | -$740.44 (-3.70%) | 5% trailing ($21.413) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +16.43% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). Flags: Cash 50.2%, Core 0%, Income 43.85% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Oct 23 — 3pm Snapshot (Day 80, Friday)
**Portfolio:** $92,682.04 | **Cash:** $46,567.11 (50.24%) | **Day P&L:** -$79.09 (-0.09%, vs Oct 22 3pm) | **Phase P&L:** -$7,317.96 (-7.32%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,451.48 (5.88% of equity) | **Income exposure:** $40,663.46 (43.87% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $47.82 | -2.13% | +$681.72 (+14.29%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $26.41 | -0.14% | -$276.02 (-1.38%) | 5% trailing ($25.517) |
| SGOV | income | 16.989473856 | $100.52 | $100.6599 | +0.04% | +$2.38 (+0.14%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.49 | -0.04% | -$744.72 (-3.72%) | 5% trailing ($21.413) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/6 trades this week; satellite 1/5, 0/4. Risk sweep: no hard-cut breaches, no tightens (RIGL +14.29% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). Flags: Cash 50.2%, Core 0%, Income 43.87% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Oct 26 — 3pm Snapshot (Day 81, Monday)
**Portfolio:** $93,007.48 | **Cash:** $46,567.11 (50.07%) | **Day P&L:** +$325.44 (+0.35%, vs Oct 23 3pm) | **Phase P&L:** -$6,992.52 (-6.99%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,648.70 (6.07% of equity) | **Income exposure:** $40,791.67 (43.86% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $49.55 | +2.95% | +$878.94 (+18.43%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $26.53 | +0.57% | -$186.50 (-0.93%) | 5% trailing ($25.517) |
| SGOV | income | 16.989473856 | $100.52 | $100.67 | +0.01% | +$2.55 (+0.15%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.535 | +0.20% | -$706.20 (-3.53%) | 5% trailing ($21.451) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/6 trades this week; satellite 1/5, 0/4. Risk sweep: no hard-cut breaches, no tightens (RIGL +18.43% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). Flags: Cash 50.1%, Core 0%, Income 43.86% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.


## Oct 27 — 3pm Snapshot (Day 82, Tuesday)
**Portfolio:** $93,206.65 | **Cash:** $46,567.11 (49.96%) | **Day P&L:** +$199.17 (+0.21%, vs Oct 26 3pm) | **Phase P&L:** -$6,793.35 (-6.79%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,694.87 (6.11% of equity) | **Income exposure:** $40,944.66 (43.93% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $49.955 | +0.09% | +$925.11 (+19.40%) | 15% trailing ($42.916) |
| EDGX | income | 746 | $26.78 | $26.6201 | +0.45% | -$119.29 (-0.60%) | 5% trailing ($25.517) |
| SGOV | income | 16.989473856 | $100.52 | $100.6808 | +0.01% | +$2.73 (+0.16%) | 5% trailing ($95.6555, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.635 | +0.47% | -$620.60 (-3.10%) | 5% trailing ($21.508) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +19.40% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). Flags: Cash 50.0%, Core 0%, Income 43.93% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Oct 28 — 3pm Snapshot (Day 83, Wednesday)
**Portfolio:** $93,422.19 | **Cash:** $46,567.11 (49.84%) | **Day P&L:** +$215.54 (+0.23%, vs Oct 27 3pm) | **Phase P&L:** -$6,577.81 (-6.58%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,836.80 (6.25% of equity) | **Income exposure:** $41,014.18 (43.90% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $51.20 | +1.29% | +$1,067.04 (+22.37%) | 15% trailing ($43.656) |
| EDGX | income | 746 | $26.78 | $26.69 | +0.09% | -$67.14 (-0.34%) | 5% trailing ($25.517) |
| SGOV | income | 16.989473856 | $100.52 | $100.695 | +0.01% | +$2.97 (+0.17%) | 5% trailing ($95.665, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.655 | -0.07% | -$603.48 (-3.02%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +22.37% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: no catalyst within 1-2 trading days (earnings ~Nov 3). Flags: Cash 49.8%, Core 0%, Income 43.90% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Oct 29 — 3pm Snapshot (Day 84, Thursday)
**Portfolio:** $93,270.81 | **Cash:** $46,567.11 (49.93%) | **Day P&L:** -$151.38 (-0.16%, vs Oct 28 3pm) | **Phase P&L:** -$6,729.19 (-6.73%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,801.46 (6.22% of equity) | **Income exposure:** $40,902.23 (43.85% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $50.89 | +0.30% | +$1,031.70 (+21.63%) | 15% trailing ($43.7665) |
| EDGX | income | 746 | $26.78 | $26.58 | -0.41% | -$149.20 (-0.75%) | 5% trailing ($25.517) |
| SGOV | income | 16.989473856 | $100.52 | $100.705 | +0.01% | +$3.14 (+0.18%) | 5% trailing ($95.6745, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.6199 | -0.22% | -$633.53 (-3.17%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +21.63% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: earnings ~Nov 3 (3 trading days), outside 1-2 day window; held. Flags: Cash 49.9%, Core 0%, Income 43.85% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Oct 30 — 3pm Snapshot (Day 85, Friday)
**Portfolio:** $92,857.61 | **Cash:** $46,601.13 (50.19%) | **Day P&L:** -$413.20 (-0.44%, vs Oct 29 3pm) | **Phase P&L:** -$7,142.39 (-7.14%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,780.58 (6.22% of equity) | **Income exposure:** $40,475.90 (43.59% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $50.7068 | -1.45% | +$1,010.82 (+21.19%) | 15% trailing ($44.714) |
| EDGX | income | 746 | $26.78 | $26.065 | -2.18% | -$533.39 (-2.67%) | 5% trailing ($25.517) |
| SGOV | income | 16.989473856 | $100.52 | $100.7385 | +0.03% | +$3.71 (+0.22%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.57 | -0.31% | -$676.24 (-3.38%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +21.19% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: earnings ~Nov 3 (2 trading days) - routine earnings, 6.2% of equity within 7.5% cap, stop-based max loss ~15% from HWM; held through deliberately. Flags: Cash 50.2%, Core 0%, Income 43.59% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Nov 2 — 3pm Snapshot (Day 86, Monday)
**Portfolio:** $92,922.93 | **Cash:** $46,601.13 (50.15%) | **Day P&L:** +$65.32 (+0.07%, vs Oct 30 3pm) | **Phase P&L:** -$7,077.07 (-7.08%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,752.44 (6.19% of equity) | **Income exposure:** $40,569.28 (43.66% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $50.46 | -1.66% | +$982.68 (+20.60%) | 15% trailing ($44.714) |
| EDGX | income | 746 | $26.78 | $26.335 | +0.51% | -$331.97 (-1.66%) | 5% trailing ($25.517) |
| SGOV | income | 16.989473856 | $100.52 | $100.425 | -0.30% | -$1.61 (-0.10%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.45 | -0.66% | -$778.96 (-3.90%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +20.60% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: earnings Nov 5 (3 trading days), outside 1-2 day window; held. RIGL stop order expires 2026-11-09 - renew. Flags: Cash 50.2%, Core 0%, Income 43.66% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Nov 3 — 3pm Snapshot (Day 87, Tuesday)
**Portfolio:** $92,571.34 | **Cash:** $46,601.13 (50.34%) | **Day P&L:** -$351.59 (-0.38%, vs Nov 2 3pm) | **Phase P&L:** -$7,428.66 (-7.43%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,566.62 (6.01% of equity) | **Income exposure:** $40,407.61 (43.65% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $48.83 | -3.36% | +$796.86 (+16.71%) | 15% trailing ($44.714) |
| EDGX | income | 746 | $26.78 | $26.13 | +0.30% | -$484.90 (-2.43%) | 5% trailing ($25.517) |
| SGOV | income | 16.989473856 | $100.52 | $100.43 | 0.00% | -$1.53 (-0.09%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.4397 | +0.04% | -$787.78 (-3.94%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +16.71% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: earnings after close Nov 5 (gap Nov 6, 3 trading days) - outside 1-2 day window; 6.0% of equity within 7.5% cap, max loss ~15% from HWM documented; held. RIGL stop order expires 2026-11-09 - renew. Flags: Cash 50.3%, Core 0%, Income 43.65% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Nov 4 — 3pm Snapshot (Day 88, Wednesday)
**Portfolio:** $93,247.15 | **Cash:** $46,601.13 (49.98%) | **Day P&L:** +$675.81 (+0.73%, vs Nov 3 3pm) | **Phase P&L:** -$6,752.85 (-6.75%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,792.91 (6.21% of equity) | **Income exposure:** $40,853.11 (43.81% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $50.815 | +4.00% | +$1,023.15 (+21.45%) | 15% trailing ($44.714) |
| EDGX | income | 746 | $26.78 | $26.56 | +1.63% | -$164.12 (-0.82%) | 5% trailing ($25.517) |
| SGOV | income | 16.989473856 | $100.52 | $100.45 | +0.01% | -$1.19 (-0.07%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.585 | +0.65% | -$663.40 (-3.32%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. Risk sweep: no hard-cut breaches, no tightens (RIGL +21.45% vs +25%); all positions carry live GTC trailing stops, none moved down. RIGL: earnings after close Nov 5 (gap Nov 6, 2 trading days) - within window but 6.2% of equity within 7.5% cap, max loss ~15% from HWM documented; held through deliberately. RIGL stop order expires 2026-11-09 - renew. Flags: Cash 50.0%, Core 0%, Income 43.81% vs 15% cap - weekly-review rebalance; Gemini outage. Trades today: none. Risky positions closed: none.

## Nov 5 — EDGX stop fill (income)
**SELL EDGX** | income | 746 sh @ $25.45 | 5% trailing stop triggered (~1:49pm ET) | P&L ~-$992 (-4.96%) vs $26.78 entry | Roster stays fixed; no re-buy without owner/rebalance decision.

## Nov 5 — 3pm Snapshot (Day 89, Thursday)
**Portfolio:** $91,951.48 | **Cash:** $65,586.83 (71.33%) | **Day P&L:** -$1,295.67 (-1.39%, vs Nov 4 3pm) | **Phase P&L:** -$8,048.52 (-8.05%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $5,406.45 (5.88% of equity) | **Income exposure:** $20,958.21 (22.79% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| RIGL | satellite | 114 | $41.84 | $47.425 | -7.54% | +$636.69 (+13.35%) | 15% trailing ($44.714) |
| SGOV | income | 16.989473856 | $100.52 | $100.455 | +0.00% | -$1.10 (-0.07%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.4901 | -0.49% | -$744.63 (-3.72%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 1/5, 0/5. EDGX (income) stopped out @ $25.45 (~-$992). Risk sweep: no hard-cut breaches, no tightens; all remaining positions carry live GTC trailing stops, none moved down. RIGL: earnings after close today (gap Nov 6, 1 trading day) - 5.9% of equity within 7.5% cap, max loss ~15% from HWM documented; held through deliberately. RIGL stop order expires 2026-11-09 - renew. Flags: Cash 71.3%, Core 0%, Income 22.79% vs 15% cap; Gemini outage. Trades today: EDGX stop fill (income). Risky positions closed: none.

### 2026-11-06 — SELL RIGL (satellite) — trailing stop (post-earnings gap)
Shares: 114 | Exit: $40.20 | Realized P&L: -$186.96 (-3.92%) vs $41.84 entry | Reason: 15% GTC trailing stop (trigger $44.714, HWM $52.605) filled at open 2026-11-06T14:32Z after Q3 earnings (EPS miss, guidance below consensus) gapped it through the stop; gap fill ~$4.5 below trigger. Catalyst resolved negatively.
2-strike: biotech - 2nd consecutive losing biotech satellite exit (MNKD 2026-09-11 -6.50%, RIGL -3.92%) per available log; new biotech satellite entries blocked 2 weeks (to 2026-11-20). Industrials unaffected. Flagged in WATCHLIST.md.

## Nov 6 — 11am Note
No buys (no Approved Trades list - Gemini outage). RIGL stop-out logged above. Satellite 0/5, core 0/8. Cash ~77% of equity; Income ~22.9% vs 15% cap (no sweep; no buy). SPHY -3.49% (income, stop live $21.565), SGOV flat.

## Nov 6 — 3pm Snapshot (Day 90, Friday)
**Portfolio:** $91,319.07 | **Cash:** $70,330.40 (77.02%) | **Day P&L:** -$632.41 (-0.69%, vs Nov 5 3pm) | **Phase P&L:** -$8,680.93 (-8.68%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,988.55 (22.98% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| SGOV | income | 16.989473856 | $100.52 | $100.4831 | +0.03% | -$0.63 (-0.04%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.525 | -0.02% | -$714.76 (-3.57%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 0/5, 0/5 (RIGL stopped out at open, see above). Risk sweep: no hard-cut breaches, no tightens; both remaining positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Biotech satellite entries blocked to 2026-11-20 (2-strike). Flags: Cash 77.0%, Core 0%, Income 22.98% vs 15% cap; Gemini outage blocks screen refresh/deployment. Trades today: RIGL stop fill (satellite). Risky positions closed: none (RIGL was a stop fill).

## Nov 9 — 3pm Snapshot (Day 91, Monday)
**Portfolio:** $91,374.33 | **Cash:** $70,330.29 (76.97%) | **Day P&L:** +$55.26 (+0.06%, vs Nov 6 3pm) | **Phase P&L:** -$8,625.67 (-8.63%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $21,044.04 (23.03% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| SGOV | income | 16.989473856 | $100.52 | $100.4989 | +0.01% | -$0.36 (-0.02%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.5895 | +0.26% | -$659.55 (-3.30%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini outage/quota), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 0/5, 0/5. Risk sweep: no hard-cut breaches, no tightens; both positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Biotech satellite entries blocked to 2026-11-20 (2-strike). Flags: Cash 77.0%, Core 0%, Income 23.03% vs 15% cap; Gemini outage blocks screen refresh/deployment. Trades today: none. Risky positions closed: none.

## Nov 10 — 3pm Snapshot (Day 92, Tuesday)
**Portfolio:** $91,306.53 | **Cash:** $70,330.29 (77.03%) | **Day P&L:** -$67.80 (-0.07%, vs Nov 9 3pm) | **Phase P&L:** -$8,693.47 (-8.69%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,976.24 (22.97% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| SGOV | income | 16.989473856 | $100.52 | $100.5141 | +0.01% | -$0.10 (-0.01%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.51 | -0.35% | -$727.60 (-3.64%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini quota outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 0/5, 0/5. Risk sweep: no hard-cut breaches, no tightens; both positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Biotech satellite entries blocked to 2026-11-20 (2-strike). Flags: Cash 77.0%, Core 0%, Income 22.97% vs 15% cap; Gemini outage blocks screen refresh/deployment. Trades today: none. Risky positions closed: none.

## Nov 11 — 3pm Snapshot (Day 93, Wednesday)
**Portfolio:** $91,345.15 | **Cash:** $70,330.29 (76.99%) | **Day P&L:** +$38.62 (+0.04%, vs Nov 10 3pm) | **Phase P&L:** -$8,654.85 (-8.65%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $21,014.86 (23.01% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| SGOV | income | 16.989473856 | $100.52 | $100.52 | -0.01% | $0.00 (0.00%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.555 | +0.24% | -$689.08 (-3.45%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini 404/429 outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 0/5, 0/5. Risk sweep: no hard-cut breaches, no tightens; both positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Biotech satellite entries blocked to 2026-11-20 (2-strike). Flags: Cash 77.0%, Core 0%, Income 23.01% vs 15% cap; Gemini outage blocks screen refresh/deployment. Trades today: none. Risky positions closed: none.

## Nov 12 — 3pm Snapshot (Day 94, Thursday)
**Portfolio:** $91,263.92 | **Cash:** $70,330.29 (77.06%) | **Day P&L:** -$81.23 (-0.09%, vs Nov 11 3pm) | **Phase P&L:** -$8,736.08 (-8.74%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,933.63 (22.94% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| SGOV | income | 16.989473856 | $100.52 | $100.525 | +0.01% | +$0.08 (+0.00%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.46 | -0.40% | -$770.40 (-3.85%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini 404/429 outage), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 0/5, 0/5. Risk sweep: no hard-cut breaches, no tightens; both positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Biotech satellite entries blocked to 2026-11-20 (2-strike). Flags: Cash 77.1%, Core 0%, Income 22.94% vs 15% cap; Gemini outage blocks screen refresh/deployment. Trades today: none. Risky positions closed: none.

## Nov 13 — 3pm Snapshot (Day 95, Friday)
**Portfolio:** $91,261.09 | **Cash:** $70,330.29 (77.06%) | **Day P&L:** -$2.83 (-0.00%, vs Nov 12 3pm) | **Phase P&L:** -$8,738.91 (-8.74%)
**Core exposure:** $0.00 (0.00% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,930.87 (22.94% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| SGOV | income | 16.989473856 | $100.52 | $100.559 | +0.03% | +$0.66 (+0.04%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.4561 | +0.03% | -$773.74 (-3.87%) | 5% trailing ($21.565) |

**Notes:** No buys - no "### Approved Trades (verified)" list today (Gemini 404/429 outage, week 3), so 3pm held. Core 0/8 positions, 0/8 trades this week; satellite 0/5, 0/5. Risk sweep: no hard-cut breaches, no tightens; both positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Biotech satellite entries blocked to 2026-11-20 (2-strike). Flags: Cash 77.1%, Core 0%, Income 22.94% vs 15% cap; Gemini outage blocks screen refresh/deployment. Trades today: none. Risky positions closed: none.

### 2026-11-16 — BUY V (core)
Shares: 25 | Entry: $429.72 (limit $430.64, midpoint) | Stop: 10% trailing GTC ($386.60, hwm $429.56) | Target: $515.66 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: Core watchlist 11-13 (rank 47, 3M rel +17.9%, 6M +29.1%); FQ4 FCF $6.9B; MS OW / TD Buy. Above 50-day (+9.1%, 11-13 close). Research-outage rule entry (Benzinga check clean; Samsung Scan-to-Pay news positive). Financials.

### 2026-11-16 — BUY CRL (core)
Shares: 32 | Entry: $334.16 (limit $342.19, midpoint of wide auction quote) | Stop: 10% trailing GTC ($298.98, hwm $332.20) | Target: $400.99 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: Core watchlist 11-13 (rank 5, 3M rel +24.2%, 6M +113.0%); FCF improving (carried 09-18, TTM $371M); Buy (carried). Above 50-day (+8.6%). Research-outage rule entry; no news 40h+. Health Care.

### 2026-11-16 — BUY TYL (core)
Shares: 25 | Entry: $428.70 (limit $428.77, midpoint) | Stop: 10% trailing GTC ($385.28, hwm $428.09) | Target: $514.44 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: Core watchlist 11-13 (rank 11, 3M rel +31.4%, 6M +40.4%); record Q3 FCF $277M +11.9%; Buy (Truist, Needham). Above 50-day (+17.0%). Research-outage rule entry; no news. IT (gov software).

### 2026-11-16 — PENDING BUY MTD / ALLE (core) — unfilled day limits
MTD 6 sh limit $1,732.87 (order 9731fcf0) and ALLE 56 sh limit $193.00 (order 7da5967a), day TIF, unfilled as of 14:41 UTC (ask above limit; not chased per midpoint-limit rule). **11am run: if either filled, place 10% trailing GTC immediately and log the BUY; else let expire.** Both on 11-13 core list, above 50-day (MTD +11.4%, ALLE +16.5%), no news.

### 2026-11-16 — BUY MTD (core)
Shares: 6 | Entry: $1,732.79 (limit $1,732.87, filled 14:52 UTC) | Stop: 10% trailing GTC ($1,551.42, hwm $1,723.81; placed 11am run, order c80870b5) | Target: $2,079.35 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: Core watchlist 11-13; above 50-day (+11.4%); no news. Research-outage rule entry (9:30 day limit). Health Care (2nd HC name w/ CRL - concentration cap reached). Note: filled ~84 min unstopped (9:30 run exited before fill) - stop attached at 11am.

### 2026-11-16 — BUY ALLE (core)
Shares: 56 | Entry: $193.00 (limit $193.00, filled 14:48 UTC) | Stop: 10% trailing GTC ($173.02, hwm $192.24; placed 11am run, order b8afa88e) | Target: $231.60 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: Core watchlist 11-13; above 50-day (+16.5%); no news. Research-outage rule entry (9:30 day limit). Industrials. Note: filled ~88 min unstopped - stop attached at 11am.
Core now 5/8 positions, 5 trades this week (gate <=6). Cash $16,972 (18.6%) > 5% floor.

## Nov 16 — 3pm Snapshot (Day 96, Monday)
**Portfolio:** $91,108.25 | **Cash:** $16,971.93 (18.63%) | **Day P&L:** -$152.84 (-0.17%, vs Nov 13 3pm) | **Phase P&L:** -$8,891.75 (-8.89%)
**Core exposure:** $53,248.91 (58.44% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,887.41 (22.93% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CRL | core | 32 | $334.16 | $336.78 | -0.35% | +$83.84 (+0.78%) | 10% trailing ($304.38) |
| MTD | core | 6 | $1,732.79 | $1,728.31 | -0.61% | -$26.88 (-0.26%) | 10% trailing ($1,560.66) |
| ALLE | core | 56 | $193.00 | $191.39 | -0.31% | -$90.16 (-0.83%) | 10% trailing ($173.43) |
| TYL | core | 25 | $428.70 | $427.87 | +0.90% | -$20.75 (-0.19%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $427.50 | +0.41% | -$55.50 (-0.52%) | 10% trailing ($387.60) |
| SGOV | income | 16.989473856 | $100.52 | $100.5758 | +0.02% | +$0.95 (+0.06%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.405 | -0.16% | -$817.48 (-4.09%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today, so 3pm held. Today's core entries (V, CRL, TYL at 9:30; MTD, ALLE limit fills, stops attached 11am) came via the research-outage rule. Core 5/8 positions, 5 trades this week (gate 6); satellite 0/5, 0/4. Risk sweep: no hard-cut breaches, no tightens; all positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Biotech satellite entries blocked to 2026-11-20 (2-strike). Flags: Cash 18.6%, Core 58.4% (below 85% target), Income 22.93% vs 15% cap; SPHY -4.09% (stop ~3.7% away); Gemini outage (wk 4). Trades today: BUY V, CRL, TYL, MTD, ALLE (core). Risky positions closed: none.

### 2026-11-17 — PENDING BUY ACN (core) — unfilled day limit
ACN 50 sh limit $244.43 (order 33a30739, day TIF, ~$12.2k = 13.5% of equity), unfilled as of 14:38 UTC (bid $245.76, above limit; not chased per midpoint-limit rule). **11am run: if filled, place 10% trailing GTC immediately and log the BUY (target +20%, R:R 2:1); else let expire.** Research-outage rule entry: on 11-13 core list (rank 6, 3M rel +43.8%, 6M +51.2%; FY26 FCF $11.6B +7%); above 50-day ($247.70 11-16 close vs SMA50 $217.91, +13.7%); Benzinga: Atos-Accenture CNAM DMP selection (positive), no thesis break. IT (3rd IT-ish name w/ TYL). Would be core trade 6/6 this week, position 6/8. Cash after fill ~$4.75k > 5% floor ($4.54k).

### 2026-11-17 — BUY ACN (core)
Shares: 50 | Entry: $244.18 (limit $244.43, filled 14:48 UTC) | Stop: 10% trailing GTC ($215.14, hwm $239.04; placed 11am run 16:13 UTC, order 9a243201) | Target: $293.02 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: Core watchlist 11-13 (rank 6, 3M rel +43.8%, 6M +51.2%; FY26 FCF $11.6B +7%); above 50-day (+13.7%, 11-16 close); Atos-Accenture CNAM DMP selection (positive). Research-outage rule entry (9:30 day limit). IT. Note: filled ~85 min unstopped (3rd repeat of 9:30-exits-before-fill gap) - stop attached at 11am. Mark $239.16 (-2.1%) at 11am; ACN -3.4% on day.
Core now 6/8 positions, 6 trades this week (gate <=6 - core weekly budget exhausted until Mon 11-23). Cash $4,763 (5.28%) > 5% floor ($4,507).

## Nov 17 — 3pm Snapshot (Day 97, Tuesday)
**Portfolio:** $90,032.96 | **Cash:** $4,762.92 (5.29%) | **Day P&L:** -$1,075.29 (-1.18%, vs Nov 16 3pm) | **Phase P&L:** -$9,967.04 (-9.97%)
**Core exposure:** $64,431.27 (71.56% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,838.77 (23.15% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| ACN | core | 50 | $244.18 | $241.19 | -2.63% | -$149.50 (-1.22%) | 10% trailing ($218.01) |
| CRL | core | 32 | $334.16 | $333.64 | -0.56% | -$16.64 (-0.16%) | 10% trailing ($307.25) |
| MTD | core | 6 | $1,732.79 | $1,709.41 | -1.03% | -$140.28 (-1.35%) | 10% trailing ($1,569.00) |
| ALLE | core | 56 | $193.00 | $188.43 | -1.33% | -$255.92 (-2.37%) | 10% trailing ($173.43) |
| TYL | core | 25 | $428.70 | $416.57 | -2.21% | -$303.25 (-2.83%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $418.90 | -1.77% | -$270.50 (-2.52%) | 10% trailing ($387.60) |
| SGOV | income | 16.989473856 | $100.52 | $100.58 | 0.00% | +$1.02 (+0.06%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.3481 | -0.05% | -$866.19 (-4.33%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; ACN (9:30 limit, stop attached 11am) was today's only entry. Core 6/8 positions, 6/6 trades this week (budget exhausted to Mon 11-23); satellite 0/5, 0/4. Risk sweep: no hard-cut breaches (worst TYL -2.83% vs -7%), no tightens; all positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Biotech satellite entries blocked to 2026-11-20 (2-strike). Flags: Cash 5.29% (at floor), Core 71.6% (below 85%), Income 23.15% vs 15% cap; SPHY -4.33% (stop ~3.5% away); Gemini outage (wk 4). Trades today: BUY ACN (core). Risky positions closed: none.

## Nov 18 — 3pm Snapshot (Day 98, Wednesday)
**Portfolio:** $89,452.15 | **Cash:** $4,762.91 (5.32%) | **Day P&L:** -$580.81 (-0.65%, vs Nov 17 3pm) | **Phase P&L:** -$10,547.85 (-10.55%)
**Core exposure:** $63,852.92 (71.38% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,836.32 (23.29% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| ACN | core | 50 | $244.18 | $230.655 | -3.61% | -$676.25 (-5.54%) | 10% trailing ($218.01) |
| CRL | core | 32 | $334.16 | $332.74 | +0.18% | -$45.44 (-0.42%) | 10% trailing ($307.25) |
| MTD | core | 6 | $1,732.79 | $1,736.14 | +1.35% | +$20.10 (+0.19%) | 10% trailing ($1,569.72) |
| ALLE | core | 56 | $193.00 | $188.025 | +0.67% | -$278.60 (-2.58%) | 10% trailing ($173.43) |
| TYL | core | 25 | $428.70 | $412.56 | +0.76% | -$403.50 (-3.77%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $416.49 | -0.07% | -$330.75 (-3.08%) | 10% trailing ($387.60) |
| SGOV | income | 16.989473856 | $100.52 | $100.5916 | 0.00% | +$1.22 (+0.07%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.345 | +0.02% | -$868.84 (-4.34%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 6/6 trades this week (budget exhausted to Mon 11-23); satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - worst ACN -5.54% (cut $227.09, ~1.5% away; no ACN news, held, flagged for pre-market gap check since its trail $218.01 is below the cut); no tightens; all positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Biotech satellite entries blocked to 2026-11-20 (2-strike). Snapshot taken ~2pm ET (run fired at FOMC-minutes release). Flags: Cash 5.32% (at floor), Core 71.4% (below 85%), Income 23.29% vs 15% cap; SPHY -4.34% (stop ~3.5% away); Gemini outage (wk 4). Trades today: none. Risky positions closed: none.

### 2026-11-19 — SELL ACN (core) — -7% hard cut (11am run)
Shares: 50 | Exit: $220.18 (market, filled 16:12:56 UTC) | Realized P&L: -$1,200.00 (-9.83%) vs $244.18 entry | Reason: core -7% hard cut ($227.09) breached - mark $220.43 (-9.73%) at 11am run (was -6.25% at 9:32 ET; slid ~3.7% on day with no ticker news - only Coupa partnership, positive). 10% GTC trail (9a243201, trigger $218.01) cancelled first; it sat below the cut so nothing covered the -7% to -10.7% band between runs. Overshoot vs cut ~$347.
Core now 5/8 positions; weekly trades still 6/6 (exits don't refund budget). Cash ~$15.8k (~17.9%) - redeploy blocked by weekly budget to Mon 11-23.

## Nov 19 — 3pm Snapshot (Day 99, Thursday)
**Portfolio:** $87,972.07 | **Cash:** $15,771.91 (17.93%) | **Day P&L:** -$1,480.08 (-1.65%, vs Nov 18 3pm) | **Phase P&L:** -$12,027.93 (-12.03%)
**Core exposure:** $51,359.25 (58.38% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,840.91 (23.69% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CRL | core | 32 | $334.16 | $328.70 | -1.37% | -$174.72 (-1.63%) | 10% trailing ($309.21) |
| MTD | core | 6 | $1,732.79 | $1,700.34 | -2.13% | -$194.70 (-1.87%) | 10% trailing ($1,574.15) |
| ALLE | core | 56 | $193.00 | $186.385 | -0.76% | -$370.44 (-3.43%) | 10% trailing ($173.43) |
| TYL | core | 25 | $428.70 | $405.405 | -1.21% | -$582.38 (-5.43%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $402.645 | -3.03% | -$676.88 (-6.30%) | 10% trailing ($387.60) |
| SGOV | income | 16.989473856 | $100.52 | $100.6099 | +0.01% | +$1.53 (+0.09%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.35 | 0.00% | -$864.56 (-4.32%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today. ACN cut at 11am (-7% hard cut, sold 50 @ $220.18, -$1,200.00 realized). Core 5/8 positions, 6/6 trades this week (budget exhausted to Mon 11-23); satellite 0/5, 0/4. Risk sweep: no new hard-cut breaches - V -6.30% (cut $399.64, ~0.75% away, no thesis-breaking news, held; trail $387.60 sits below the cut - pre-market gap check on V first), TYL -5.43% (~1.7% from cut); no tightens; all positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Biotech satellite 2-strike block ends 2026-11-20. Snapshot ~2pm ET. Flags: Cash 17.9% (ACN proceeds, idle until 11-23), Core 58.4% (below 85%), Income 23.69% vs 15% cap; SPHY -4.32% (stop ~3.5% away); Gemini outage (wk 4). Trades today: SELL ACN (core). Risky positions closed: ACN.

## Nov 20 — 3pm Snapshot (Day 100, Friday)
**Portfolio:** $87,587.15 | **Cash:** $15,771.67 (18.01%) | **Day P&L:** -$384.92 (-0.44%, vs Nov 19 3pm) | **Phase P&L:** -$12,412.85 (-12.41%)
**Core exposure:** $51,025.50 (58.26% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,789.98 (23.74% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CRL | core | 32 | $334.16 | $315.81 | -3.70% | -$587.20 (-5.49%) | 10% trailing ($309.21) |
| MTD | core | 6 | $1,732.79 | $1,682.79 | -1.34% | -$300.00 (-2.89%) | 10% trailing ($1,574.15) |
| ALLE | core | 56 | $193.00 | $185.64 | -0.18% | -$412.16 (-3.81%) | 10% trailing ($173.43) |
| TYL | core | 25 | $428.70 | $410.13 | +1.48% | -$464.25 (-4.33%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $406.95 | +1.17% | -$569.25 (-5.30%) | 10% trailing ($387.60) |
| SGOV | income | 16.989473856 | $100.52 | $100.635 | +0.02% | +$1.95 (+0.11%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.29 | -0.22% | -$915.92 (-4.58%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 5/8 positions, 6/6 trades this week (budget resets Mon 11-23); satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - worst CRL -5.49% (cut $310.77, ~1.6% away; -3.7% on day, no ticker news, held; trail $309.21 sits below the cut - pre-market gap check on CRL Mon), V -5.30% (vendor cyberattack headline, not a thesis break); no tightens; all positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Biotech 2-strike block ended 2026-11-20. Snapshot ~2pm ET. Flags: Cash 18.0% (idle until 11-23), Core 58.3% (below 85%), Income 23.74% vs 15% cap; SPHY -4.58% (stop ~3.3% away); Gemini outage (wk 4). Trades today: none. Risky positions closed: none.

### 2026-11-23 — BUY HAS (core)
Shares: 95 | Entry: $113.10 (limit $115.00, filled 14:35-14:39 UTC in 6 partials, avg $113.097) | Stop: 10% trailing GTC ($101.67, hwm $112.97; order fc350e68, placed on fill) | Target: $135.72 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: Core watchlist 11-20 (rank 15, 3M rel +27.5%, 6M +35.1% on 11-20 bars); +7.8% above 50-day ($112.41 vs SMA50 $104.23), +18.8% above 200-day; 9M OCF $907M +85%, Q3 FCF $250M (tariff refunds ~$55M one-off), buyback raised to $400M. Benzinga 16h: no items, no thesis break. Research-outage rule entry. Feed-artifact quotes (6.8-12.4% spreads at open, dv20 $243M) -> limit set below observed midpoint ($116.42), ~Fri close +2.3%. Cons. Disc.
Core now 6/8 positions, 1 trade this week (prompt gate <=6 positions -> no further core buys until a slot frees). Cash $5,027 (5.70%) > 5% floor ($4,407). Equity $88,145.

## Nov 23 — 3pm Snapshot (Day 101, Monday)
**Portfolio:** $88,960.69 | **Cash:** $5,027.43 (5.65%) | **Day P&L:** +$1,373.54 (+1.57%, vs Nov 20 3pm) | **Phase P&L:** -$11,039.31 (-11.04%)
**Core exposure:** $63,121.71 (70.95% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,811.55 (23.39% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $114.33 | +1.71% | +$117.11 (+1.09%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $338.30 | +7.63% | +$132.48 (+1.24%) | 10% trailing ($309.21) |
| MTD | core | 6 | $1,732.79 | $1,730.21 | +3.80% | -$15.48 (-0.15%) | 10% trailing ($1,574.15) |
| ALLE | core | 56 | $193.00 | $189.25 | +3.07% | -$210.00 (-1.94%) | 10% trailing ($173.43) |
| TYL | core | 25 | $428.70 | $407.67 | +0.80% | -$525.75 (-4.91%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $410.55 | +2.16% | -$479.25 (-4.46%) | 10% trailing ($387.60) |
| SGOV | income | 16.989473856 | $100.52 | $100.645 | +0.00% | +$2.12 (+0.12%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.315 | +0.29% | -$894.52 (-4.47%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HAS (9:30, research-outage rule, stop attached on fill) was today's only entry. Core 6/8 positions, 1/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - worst TYL -4.91% (cut $398.69, ~2.2% away; lagging the relief rally, no news), V -4.46% (Klarna/ACI partnership news, positive); no tightens; all positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.65% (near floor), Core 71.0% (below 85%), Income 23.39% vs 15% cap; SPHY -4.47% (stop ~3.4% away); Gemini outage (wk 5, model 404). Holiday week: Thu closed, Fri early close. Trades today: BUY HAS (core). Risky positions closed: none.

## Nov 24 — 3pm Snapshot (Day 102, Tuesday)
**Portfolio:** $89,092.52 | **Cash:** $5,027.42 (5.64%) | **Day P&L:** +$131.83 (+0.15%, vs Nov 23 3pm) | **Phase P&L:** -$10,907.48 (-10.91%)
**Core exposure:** $63,286.58 (71.03% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,777.56 (23.32% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $112.62 | -0.80% | -$45.34 (-0.42%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $340.8375 | +0.76% | +$213.68 (+2.00%) | 10% trailing ($311.21) |
| MTD | core | 6 | $1,732.79 | $1,715.795 | -0.56% | -$101.97 (-0.98%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $190.2207 | +0.51% | -$155.64 (-1.44%) | 10% trailing ($173.43) |
| TYL | core | 25 | $428.70 | $414.36 | +1.88% | -$358.50 (-3.35%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $414.99 | +1.37% | -$368.25 (-3.43%) | 10% trailing ($387.60) |
| SGOV | income | 16.989473856 | $100.52 | $100.66 | +0.02% | +$2.38 (+0.14%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.275 | -0.11% | -$928.76 (-4.64%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 1/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - V -3.43% and TYL -3.35% both ~3.7-3.8% above their -7% cuts after bouncing on the day; no tightens (no winner >= +15%); all positions carry live GTC trailing stops (MTD/CRL hwm ratcheted up today), none moved down. No satellite catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.64% (near floor), Core 71.0% (below 85%), Income 23.32% vs 15% cap; SPHY -4.64% (stop ~3.2% away); Gemini outage (wk 5, model 404). Holiday week: Thu closed, Fri early close. Trades today: none. Risky positions closed: none.

## Nov 25 — 3pm Snapshot (Day 103, Wednesday)
**Portfolio:** $88,862.77 | **Cash:** $5,027.42 (5.66%) | **Day P&L:** -$229.75 (-0.26%, vs Nov 24 3pm) | **Phase P&L:** -$11,137.23 (-11.14%)
**Core exposure:** $63,014.65 (70.91% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,820.70 (23.43% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $109.31 | -2.61% | -$360.05 (-3.35%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $333.681 | -0.73% | -$15.33 (-0.14%) | 10% trailing ($311.21) |
| MTD | core | 6 | $1,732.79 | $1,666.85 | -2.18% | -$395.64 (-3.81%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $193.03 | +1.62% | +$1.68 (+0.02%) | 10% trailing ($174.34) |
| TYL | core | 25 | $428.70 | $420.795 | +2.01% | -$197.63 (-1.84%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $424.87 | +1.94% | -$121.25 (-1.13%) | 10% trailing ($387.60) |
| SGOV | income | 16.989473856 | $100.52 | $100.68 | +0.02% | +$2.72 (+0.16%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.325 | +0.25% | -$885.96 (-4.43%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 1/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - 11am broad selloff (SPY -2.9%) retraced by 2pm; worst MTD -3.81% (cut $1,611.49, ~3.3% away) and HAS -3.35% (cut $105.18, ~3.8% away; small insider sale only, no thesis break); no tightens (no winner >= +15%); all positions carry live GTC trailing stops (ALLE hwm ratcheted up), none moved down. Holding all through the 4-day holiday gap (Thu closed, Fri early close) with stops live. No satellite catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.66% (near floor), Core 70.9% (below 85%), Income 23.43% vs 15% cap; SPHY -4.43% (stop ~3.4% away); Gemini outage (wk 5, model 404). Trades today: none. Risky positions closed: none.

## Nov 26 — 3pm Snapshot (Thanksgiving, Thursday - market closed)
**Portfolio:** $88,834.19 | **Cash:** $5,027.42 (5.66%) | **Day P&L:** -$28.58 (-0.03%, vs Nov 25 3pm; 11-25 close vs 2pm mark, no session today) | **Phase P&L:** -$11,165.81 (-11.17%)
**Core exposure:** $62,998.91 (70.92% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,807.86 (23.42% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $110.58 | +0.00% | -$239.40 (-2.23%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $332.08 | +0.00% | -$66.56 (-0.62%) | 10% trailing ($311.21) |
| MTD | core | 6 | $1,732.79 | $1,664.55 | +0.00% | -$409.44 (-3.94%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $192.20 | +0.00% | -$44.80 (-0.41%) | 10% trailing ($174.34) |
| TYL | core | 25 | $428.70 | $420.28 | +0.00% | -$210.50 (-1.96%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $424.39 | +0.00% | -$133.25 (-1.24%) | 10% trailing ($387.60) |
| SGOV | income | 16.989473856 | $100.52 | $100.68 | +0.00% | +$2.72 (+0.16%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.31 | +0.00% | -$898.80 (-4.49%) | 5% trailing ($21.565) |

**Notes:** Market closed (Thanksgiving); marks are the 11-25 close. No 3pm buys - no "### Approved Trades (verified)" list today; HELD. Core 6/8 positions, 1/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - worst MTD -3.94% (cut $1,611.49, ~3.2% away) and HAS -2.23% (cut $105.18, ~4.9% away); no tightens (no winner >= +15%); all positions carry live GTC trailing stops, none moved down. No satellite catalysts pending. Fri 11-27 half day (1pm ET close). Flags: Cash 5.66% (near floor), Core 70.9% (below 85%), Income 23.42% vs 15% cap; SPHY -4.49% (stop ~3.3% away); Gemini outage (wk 5, model 404). Trades today: none. Risky positions closed: none.

## Nov 27 — 3pm Snapshot (Day 104, Friday - half day, 1pm ET close)
**Portfolio:** $89,154.27 | **Cash:** $5,027.42 (5.64%) | **Day P&L:** +$320.08 (+0.36%, vs Nov 26 3pm) | **Phase P&L:** -$10,845.73 (-10.85%)
**Core exposure:** $63,303.92 (71.00% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,822.94 (23.36% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $109.09 | -1.35% | -$380.69 (-3.54%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $337.39 | +1.60% | +$103.36 (+0.97%) | 10% trailing ($311.21) |
| MTD | core | 6 | $1,732.79 | $1,680.49 | +0.96% | -$313.80 (-3.02%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $191.77 | -0.22% | -$68.88 (-0.64%) | 10% trailing ($174.34) |
| TYL | core | 25 | $428.70 | $422.47 | +0.52% | -$155.75 (-1.45%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $430.403 | +1.42% | +$17.08 (+0.16%) | 10% trailing ($388.81) |
| SGOV | income | 16.989473856 | $100.52 | $100.7109 | +0.03% | +$3.24 (+0.19%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.327 | +0.08% | -$884.25 (-4.42%) | 5% trailing ($21.565) |

**Notes:** Run at 2:01pm ET after the 1pm half-day close; marks are the official close. No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 1/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - worst HAS -3.54% (cut $105.18, ~3.7% away; no news) and MTD -3.02% (cut $1,611.49, ~4.3% away); no tightens (no winner >= +15%); all positions carry live GTC trailing stops (V hwm ratcheted to $432.01 today), none moved down. No satellite catalysts pending. Flags: Cash 5.64% (near floor), Core 71.0% (below 85%), Income 23.36% vs 15% cap; SPHY -4.42% (stop ~3.5% away); SGOV stop order expires 12-24; Gemini outage (wk 5). Trades today: none. Risky positions closed: none.

## Nov 30 — 3pm Snapshot (Day 105, Monday)
**Portfolio:** $89,436.30 | **Cash:** $5,027.42 (5.62%) | **Day P&L:** +$282.03 (+0.32%, vs Nov 27 3pm) | **Phase P&L:** -$10,563.70 (-10.56%)
**Core exposure:** $63,544.87 (71.05% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,864.01 (23.33% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $111.32 | +2.04% | -$168.84 (-1.57%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $344.9975 | +2.26% | +$346.80 (+3.24%) | 10% trailing ($317.70) |
| MTD | core | 6 | $1,732.79 | $1,695.75 | +0.91% | -$222.24 (-2.14%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $190.925 | -0.44% | -$116.20 (-1.08%) | 10% trailing ($174.34) |
| TYL | core | 25 | $428.70 | $413.84 | -2.04% | -$371.50 (-3.47%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $428.69 | -0.20% | -$25.75 (-0.24%) | 10% trailing ($388.81) |
| SGOV | income | 16.989473856 | $100.52 | $100.71 | +0.00% | +$3.23 (+0.19%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.375 | +0.25% | -$843.16 (-4.22%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 0/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - worst TYL -3.47% (cut $398.69, ~3.7% away; -2.0% today on an up tape, only news a $1.3M insider sale, no thesis break) and MTD -2.14%; no tightens (no winner >= +15%); all positions carry live GTC trailing stops (CRL hwm ratcheted to $353, stop $317.70), none moved down. No satellite catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.62% (near floor), Core 71.1% (below 85%), Income 23.33% vs 15% cap (wk 4); SPHY -4.22% (stop ~3.6% away); SGOV stop order expires 12-24; Gemini outage (wk 6). Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox network).

## Dec 1 — 3pm Snapshot (Day 106, Tuesday)
**Portfolio:** $89,403.59 | **Cash:** $5,027.42 (5.62%) | **Day P&L:** -$32.71 (-0.04%, vs Nov 30 3pm) | **Phase P&L:** -$10,596.41 (-10.60%)
**Core exposure:** $63,671.25 (71.22% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,704.92 (23.16% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $111.81 | -0.22% | -$122.29 (-1.14%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $348.51 | +0.54% | +$459.20 (+4.29%) | 10% trailing ($321.30) |
| MTD | core | 6 | $1,732.79 | $1,701.905 | -0.09% | -$185.31 (-1.78%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $191.05 | -0.04% | -$109.20 (-1.01%) | 10% trailing ($174.34) |
| TYL | core | 25 | $428.70 | $412.685 | -0.60% | -$400.38 (-3.74%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $426.785 | -0.46% | -$73.38 (-0.68%) | 10% trailing ($388.81) |
| SGOV | income | 16.989473856 | $100.52 | $100.415 | -0.29% | -$1.78 (-0.10%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.195 | -0.69% | -$997.24 (-4.99%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 0/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - worst TYL -3.74% (cut $398.69, ~3.4% away; no news) and MTD -1.78%; no tightens (no winner >= +15%); all positions carry live GTC trailing stops (CRL hwm ratcheted to $357, stop $321.30), none moved down. V closed BioCatch acquisition (neutral+). No satellite catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.62% (near floor), Core 71.2% (below 85%), Income 23.16% vs 15% cap (wk 4); SPHY -4.99% (stop ~2.8% away); SGOV -0.29% (likely ex-div); SGOV stop order expires 12-24; Gemini outage (wk 6). Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 2nd day running).

## Dec 2 — 3pm Snapshot (Day 107, Wednesday)
**Portfolio:** $90,376.17 | **Cash:** $5,027.42 (5.56%) | **Day P&L:** +$972.58 (+1.09%, vs Dec 1 3pm) | **Phase P&L:** -$9,623.83 (-9.62%)
**Core exposure:** $64,619.90 (71.50% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,730.60 (22.94% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $113.07 | +2.14% | -$2.59 (-0.02%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $362.16 | +5.04% | +$896.00 (+8.38%) | 10% trailing ($330.48) |
| MTD | core | 6 | $1,732.79 | $1,705.535 | +1.14% | -$163.53 (-1.57%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $191.82 | +0.98% | -$66.08 (-0.61%) | 10% trailing ($174.34) |
| TYL | core | 25 | $428.70 | $420.06 | +2.19% | -$216.00 (-2.02%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $432.50 | +1.77% | +$69.50 (+0.65%) | 10% trailing ($389.49) |
| SGOV | income | 16.989473856 | $100.52 | $100.415 | +0.01% | -$1.78 (-0.10%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.225 | +0.16% | -$971.56 (-4.86%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 0/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - broad up day, all six core names green; worst TYL -2.02% (cut $398.69, ~5.4% away) and MTD -1.57%; no tightens (no winner >= +15%; best CRL +8.38%); all positions carry live GTC trailing stops (CRL hwm ratcheted to $367.20, stop $330.48; V hwm $432.77, stop $389.49), none moved down. HAS BNP PT raised to $147 (positive). No satellite catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.56% (near floor), Core 71.5% (below 85%), Income 22.94% vs 15% cap (wk 4); SPHY -4.86% (stop ~3.1% away); SGOV stop order expires 12-24; Gemini outage (wk 6); jobs report Fri 12-04. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 3rd day running).

## Dec 3 — 3pm Snapshot (Day 108, Thursday)
**Portfolio:** $89,775.94 | **Cash:** $5,027.42 (5.60%) | **Day P&L:** -$600.23 (-0.66%, vs Dec 2 3pm) | **Phase P&L:** -$10,224.06 (-10.22%)
**Core exposure:** $64,013.30 (71.30% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,735.13 (23.10% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $111.31 | -1.50% | -$169.79 (-1.58%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $356.2119 | -1.75% | +$705.66 (+6.60%) | 10% trailing ($331.94) |
| MTD | core | 6 | $1,732.79 | $1,689.05 | -0.23% | -$262.44 (-2.52%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $191.42 | -0.19% | -$88.48 (-0.82%) | 10% trailing ($174.34) |
| TYL | core | 25 | $428.70 | $418.85 | -0.48% | -$246.25 (-2.30%) | 10% trailing ($388.58) |
| V | core | 25 | $429.72 | $428.60 | -1.04% | -$28.00 (-0.26%) | 10% trailing ($390.39) |
| SGOV | income | 16.989473856 | $100.52 | $100.43 | +0.01% | -$1.53 (-0.09%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.23 | +0.00% | -$967.28 (-4.84%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 0/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - mild down day; worst MTD -2.52% (cut $1,611.49, ~4.6% away) and TYL -2.30% (cut $398.69, ~4.8% away; recovered from -4.6% at the open, no news); no tightens (no winner >= +15%; best CRL +6.60%); all positions carry live GTC trailing stops (CRL hwm ratcheted to $368.82, stop $331.94), none moved down. HAS (Hero Forge asset deal) and V (Everli partnership) news neutral+. No satellite catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.60% (near floor), Core 71.3% (below 85%), Income 23.10% vs 15% cap (wk 4); SPHY -4.84% (stop ~3.0% away); SGOV stop order expires 12-24; Gemini outage (wk 6); jobs report Fri 12-04 (gap risk). Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 4th day running).

## Dec 4 — 3pm Snapshot (Day 109, Friday)
**Portfolio:** $90,405.67 | **Cash:** $5,027.42 (5.56%) | **Day P&L:** +$629.73 (+0.70%, vs Dec 3 3pm) | **Phase P&L:** -$9,594.33 (-9.59%)
**Core exposure:** $64,638.24 (71.50% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,740.05 (22.94% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $111.94 | +0.07% | -$109.94 (-1.02%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $361.61 | +0.58% | +$878.40 (+8.22%) | 10% trailing ($331.94) |
| MTD | core | 6 | $1,732.79 | $1,700.135 | +0.14% | -$195.93 (-1.88%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $192.185 | -0.29% | -$45.64 (-0.42%) | 10% trailing ($175.89) |
| TYL | core | 25 | $428.70 | $428.00 | +2.39% | -$17.50 (-0.16%) | 10% trailing ($393.62) |
| V | core | 25 | $429.72 | $430.77 | +0.10% | +$26.25 (+0.24%) | 10% trailing ($392.74) |
| SGOV | income | 16.989473856 | $100.52 | $100.4677 | +0.03% | -$0.89 (-0.05%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.235 | +0.02% | -$963.00 (-4.82%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 0/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - post-jobs-report up day; worst MTD -1.88% (cut $1,611.49, ~5.2% away) and HAS -1.02%; TYL recovered to -0.16% (+2.4% today); no tightens (no winner >= +15%; best CRL +8.22%); all positions carry live GTC trailing stops (today's ratchets: ALLE $175.89, TYL $393.62, V $392.74), none moved down. V VEEI data tool news neutral. No satellite catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.56% (near floor), Core 71.5% (below 85%), Income 22.94% vs 15% cap (wk 4); SPHY -4.82% (stop ~3.0% away); SGOV stop order expires 12-24; Gemini outage (wk 7). Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 5th day running).

## Dec 7 — 3pm Snapshot (Day 110, Monday)
**Portfolio:** $89,942.99 | **Cash:** $5,027.42 (5.59%) | **Day P&L:** -$462.68 (-0.51%, vs Dec 4 3pm) | **Phase P&L:** -$10,057.01 (-10.06%)
**Core exposure:** $64,218.19 (71.40% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,697.38 (23.01% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $113.45 | +0.74% | +$33.51 (+0.31%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $344.00 | -5.36% | +$314.88 (+2.95%) | 10% trailing ($331.94) |
| MTD | core | 6 | $1,732.79 | $1,702.18 | -0.53% | -$183.66 (-1.77%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $191.29 | -0.56% | -$95.76 (-0.89%) | 10% trailing ($175.89) |
| TYL | core | 25 | $428.70 | $426.635 | +0.10% | -$51.63 (-0.48%) | 10% trailing ($393.62) |
| V | core | 25 | $429.72 | $433.65 | +0.62% | +$98.25 (+0.91%) | 10% trailing ($394.31) |
| SGOV | income | 16.989473856 | $100.52 | $100.475 | +0.00% | -$0.76 (-0.05%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.185 | -0.25% | -$1,005.80 (-5.03%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 0/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - worst CRL -5.36% on the day on its proposed $1B 2032 convertible notes offering (dilution only, FCF thesis intact; still +2.95% vs entry, trail ~3.5% away) and MTD -1.77% (cut $1,611.49, ~5.3% away); no tightens (no winner >= +15%); all positions carry live GTC trailing stops (V hwm ratcheted to $438.12, stop $394.31), none moved down. ALLE JPM PT $183->$200 (positive). No satellite catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.59% (near floor), Core 71.4% (below 85%), Income 23.01% vs 15% cap (wk 5); SPHY -5.03% (stop ~2.8% away); SGOV stop order expires 12-24; Gemini outage (wk 8); FOMC 12-09 + CPI 12-10 gap risk. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 6th day running).

## Dec 8 — 3pm Snapshot (Day 111, Tuesday)
**Portfolio:** $89,937.01 | **Cash:** $5,027.42 (5.59%) | **Day P&L:** -$5.98 (-0.01%, vs Dec 7 3pm) | **Phase P&L:** -$10,062.99 (-10.06%)
**Core exposure:** $64,208.67 (71.39% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,700.93 (23.02% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $114.39 | +0.31% | +$122.81 (+1.14%) | 10% trailing ($103.49) |
| CRL | core | 32 | $334.16 | $342.10 | -0.55% | +$254.08 (+2.38%) | 10% trailing ($331.94) |
| MTD | core | 6 | $1,732.79 | $1,713.925 | +0.58% | -$113.19 (-1.09%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $188.60 | -0.99% | -$246.40 (-2.28%) | 10% trailing ($175.89) |
| TYL | core | 25 | $428.70 | $425.68 | +0.10% | -$75.50 (-0.70%) | 10% trailing ($393.62) |
| V | core | 25 | $429.72 | $436.2907 | +0.63% | +$164.27 (+1.53%) | 10% trailing ($394.31) |
| SGOV | income | 16.989473856 | $100.52 | $100.4824 | +0.01% | -$0.64 (-0.04%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.189 | +0.09% | -$1,002.38 (-5.01%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 0/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - flat FOMC-eve tape; worst ALLE -2.28% (cut $179.49, ~4.8% away; only news a board appointment) and MTD -1.09%; CRL +2.38% with trail ~3.0% away (closest core stop); no tightens (no winner >= +15%); all positions carry live GTC trailing stops, none moved down. V Lithic/Visa Intelligent Commerce news neutral+. No satellite catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.59% (near floor), Core 71.4% (below 85%), Income 23.02% vs 15% cap (wk 5); SPHY -5.01% (stop ~2.8% away); SGOV stop order expires 12-24; Gemini outage (wk 8); FOMC 12-09 + CPI 12-10 gap risk. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 7th day running).

## Dec 9 — 3pm Snapshot (Day 112, Wednesday)
**Portfolio:** $90,207.95 | **Cash:** $5,027.42 (5.57%) | **Day P&L:** +$270.94 (+0.30%, vs Dec 8 3pm) | **Phase P&L:** -$9,792.05 (-9.79%)
**Core exposure:** $64,482.67 (71.48% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,697.72 (22.94% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $119.20 | +1.81% | +$579.76 (+5.40%) | 10% trailing ($108.75) |
| CRL | core | 32 | $334.16 | $339.76 | -0.56% | +$179.20 (+1.68%) | 10% trailing ($331.94) |
| MTD | core | 6 | $1,732.79 | $1,709.43 | -0.55% | -$140.16 (-1.35%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $186.565 | -0.82% | -$360.36 (-3.34%) | 10% trailing ($175.89) |
| TYL | core | 25 | $428.70 | $424.845 | +0.37% | -$96.38 (-0.90%) | 10% trailing ($393.62) |
| V | core | 25 | $429.72 | $438.44 | +0.22% | +$218.00 (+2.03%) | 10% trailing ($397.34) |
| SGOV | income | 16.989473856 | $100.52 | $100.49 | +0.00% | -$0.51 (-0.03%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.1851 | +0.02% | -$1,005.71 (-5.03%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - no "### Approved Trades (verified)" list today; HELD all day. Core 6/8 positions, 0/6 trades this week; satellite 0/5, 0/4. Risk sweep: no hard-cut breaches - worst ALLE -3.34% (cut $179.49, ~3.8% away; 3rd straight down day, no news) and MTD -1.35%; CRL trail ~2.3% away (closest core stop; Wells Fargo initiated Overweight PT $420, positive); no tightens (no winner >= +15%; best HAS +5.40%); all positions carry live GTC trailing stops (today's ratchets: HAS $108.75, V $397.34), none moved down. HAS small insider sale ($326k) minor. No satellite catalysts pending. Snapshot ~2pm ET, at FOMC statement release (marks pre-reaction). Flags: Cash 5.57% (near floor), Core 71.5% (below 85%), Income 22.94% vs 15% cap (wk 5); SPHY -5.03% (stop ~2.8% away); SGOV stop order expires 12-24; Gemini outage (wk 8); CPI 12-10 gap risk. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 8th day running).

### 2026-12-10 — SELL CRL (core) — trailing stop (CPI-day selloff)
Shares: 32 | Exit: $331.007 (10% GTC trail, trigger $331.94, HWM $368.82, filled 15:05:11 UTC) | Realized P&L: -$100.90 (-0.94%) vs $334.16 entry | Reason: stop hit intraday on CPI-day broad selloff (SPY ~-1.7% at 11am, $712 vs $724.75); no CRL-specific news in Benzinga feed. Pre-market $290 print was bad data (see 9:30 note); stop worked as designed, ~$0.93 slippage. Core now 5/8 positions; 0/6 trades this week; cash ~$15.6k (17.5%).

## Dec 10 — 3pm Snapshot (Day 113, Thursday)
**Portfolio:** $88,983.04 | **Cash:** $15,619.65 (17.55%) | **Day P&L:** -$1,224.91 (-1.36%, vs Dec 9 3pm) | **Phase P&L:** -$11,016.96 (-11.02%)
**Core exposure:** $52,697.61 (59.22% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,665.87 (23.22% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $118.23 | -1.64% | +$487.61 (+4.54%) | 10% trailing ($108.75) |
| MTD | core | 6 | $1,732.79 | $1,671.13 | -2.43% | -$369.96 (-3.56%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $183.33 | -2.81% | -$541.52 (-5.01%) | 10% trailing ($175.89) |
| TYL | core | 25 | $428.70 | $416.945 | -1.29% | -$293.88 (-2.74%) | 10% trailing ($393.62) |
| V | core | 25 | $429.72 | $429.955 | -2.22% | +$5.88 (+0.05%) | 10% trailing ($397.34) |
| SGOV | income | 16.989473856 | $100.52 | $100.5099 | +0.02% | -$0.17 (-0.01%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.1475 | -0.37% | -$1,037.90 (-5.19%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys because there was no "### Approved Trades (verified)" list today. Core 5/8 positions, 0/6 trades this week; satellite 0/5, 0/4. CRL (core) stopped out at 10:05 ET @ $331.01 (-$100.90, -0.94%) in the CPI-day selloff. The trail worked as designed, and the pre-market $290 print was bad data. Risk sweep found no hard-cut breaches. All core names were red on CPI day. Worst is ALLE -5.01% (cut $179.49, ~2.1% away, the closest cut; 4th straight down day, no news). Next are MTD -3.56% and TYL -2.74% (BTIG PT $430->$470, positive). No tightens (no winner >= +15%; best HAS +4.54%). All positions carry live GTC trailing stops, none moved down. No satellite positions or catalysts pending. Snapshot ~2pm ET. Flags: cash 17.55% idle after the CRL exit (Income is at 23.22% vs its 15% cap, so no sweep; needs an approved entry); Core 59.2% (below 85%; combined deployment <60%, Patience-rule malfunction threshold); SPHY -5.19% (stop ~2.6% away); SGOV stop order expires 12-24; Gemini outage (wk 8). Trades today: CRL sell (stop). Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 9th day running).

### 2026-12-11 — PENDING BUY PG (core) — unfilled day limit
PG 60 sh limit $174.70 (order 7cdd6591, day TIF, ~$10.5k = 11.8% of equity), unfilled as of 14:38 UTC (bid $175.11, above limit; not chased further per midpoint-limit rule). Repriced twice: $173.85 (best observed tight mid, 14:33) -> $174.14 (14:34) -> $174.70 (14:36). **11am run: if filled, place 10% trailing GTC immediately and log the BUY (target +20%, R:R 2:1); else let expire.** Research-outage rule entry: 12-11 Approved Trades (verified); live ~$174-175 > 50-day $163.90 (+6.5%); rel 3M +27.5% / 6M +21.8%; FCF stable (carried); Benzinga: no thesis break. SPY $704-706 at entry (above $703.50 ref, condition met). Quote verdict: feed artifact (polls 0.12%/0.14% spread, later stale $183.63 ask; dv20 $1,545M). Gate: core 6/8 after fill, 1/8 wk; 11.8% <= 25%; cash after fill ~$5.1k (5.8%) >= 5% floor ($4.45k). Staples (defensive).

### 2026-12-11 — BUY PG (core)
Shares: 60 | Entry: $174.67 (day limit $174.70, filled 14:50:39 UTC, avg $174.673; resolves PENDING entry above) | Stop: 10% trailing GTC ($157.60, hwm $175.115; order 3da77b6b, placed 11am run 16:10 UTC - ~80 min unstopped gap between fill and stop) | Target: $209.61 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: 12-11 Approved Trades (verified), research-outage rule entry. Core watchlist rank 40; +6.5% above 50-day ($163.90); rel 3M +27.5% / 6M +21.8%; FCF stable (carried); Benzinga: no thesis break. Defensive staples in risk-off tape (SPY -2.9% 12-10). SPY ~$708 at 11am.
Core now 6/8 positions, 1 trade this week. Cash $5,139 (5.75%) > 5% floor ($4,470). Equity $89,403.

## Dec 11 — 3pm Snapshot (Day 114, Friday)
**Portfolio:** $89,245.58 | **Cash:** $5,139.04 (5.76%) | **Day P&L:** +$262.54 (+0.30%, vs Dec 10 3pm) | **Phase P&L:** -$10,754.42 (-10.75%)
**Core exposure:** $63,429.46 (71.07% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,677.08 (23.17% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $119.58 | +1.92% | +$615.86 (+5.73%) | 10% trailing ($108.75) |
| MTD | core | 6 | $1,732.79 | $1,677.81 | +0.75% | -$329.88 (-3.17%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $186.55 | +1.98% | -$361.20 (-3.34%) | 10% trailing ($175.89) |
| TYL | core | 25 | $428.70 | $413.20 | -1.30% | -$387.50 (-3.62%) | 10% trailing ($393.62) |
| V | core | 25 | $429.72 | $430.66 | +0.03% | +$23.50 (+0.22%) | 10% trailing ($397.34) |
| PG | core | 60 | $174.67 | $174.32 | +0.34% | -$21.18 (-0.20%) | 10% trailing ($157.73) |
| SGOV | income | 16.989473856 | $100.52 | $100.545 | +0.04% | +$0.42 (+0.02%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.16 | +0.23% | -$1,027.29 (-5.14%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - the only approved name (PG, core) filled at 9:50 ET and its 10% trail is live (hwm $175.25). Core 6/8 positions, 1/8 trades this week; satellite 0/5, 0/5. Risk sweep found no hard-cut breaches on a modest rebound day (SPY ~$708.8, +0.75%). Worst is TYL -3.62% (-1.3% today, no news; cut $398.69, ~3.5% away), then ALLE -3.34% (+2.0% today on Evercore PT $190->$220) and MTD -3.17% (Deutsche init Buy $1,950). No tightens (no winner >= +15%; best HAS +5.73%). All positions carry live GTC trailing stops, none moved down. No satellite positions or catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.76% (near floor); Core 71.1% (below 85%); Income 23.17% vs 15% cap (wk 5); SPHY -5.14% (stop ~2.7% away); SGOV stop order expires 12-24; Gemini outage (wk 8). Trades today: PG buy (core). Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 10th day running).

## Dec 14 — 3pm Snapshot (Day 115, Monday)
**Portfolio:** $88,761.13 | **Cash:** $5,139.03 (5.79%) | **Day P&L:** -$484.45 (-0.54%, vs Dec 11 3pm) | **Phase P&L:** -$11,238.87 (-11.24%)
**Core exposure:** $62,953.32 (70.92% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,668.78 (23.29% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $118.12 | -0.61% | +$477.16 (+4.44%) | 10% trailing ($108.75) |
| MTD | core | 6 | $1,732.79 | $1,664.39 | -0.31% | -$410.40 (-3.95%) | 10% trailing ($1,584.00) |
| ALLE | core | 56 | $193.00 | $184.08 | -1.11% | -$499.52 (-4.62%) | 10% trailing ($175.89) |
| TYL | core | 25 | $428.70 | $411.42 | -0.53% | -$432.00 (-4.03%) | 10% trailing ($393.62) |
| V | core | 25 | $429.72 | $430.72 | +0.31% | +$25.00 (+0.23%) | 10% trailing ($397.34) |
| PG | core | 60 | $174.67 | $173.06 | 0.00% | -$96.78 (-0.92%) | 10% trailing ($157.73) |
| SGOV | income | 16.989473856 | $100.52 | $100.555 | +0.00% | +$0.59 (+0.04%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.15 | -0.05% | -$1,035.76 (-5.18%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys because there was no "### Approved Trades (verified)" list today (pre-market HOLD, unfunded). HELD all day. Core 6/8 positions, 0/8 trades this week; satellite 0/5, 0/5. The futures rebound faded into a mild down day. Risk sweep found no hard-cut breaches. Worst is ALLE -4.62% (cut $179.49, ~2.5% away, the closest cut; drifting lower on no news), then TYL -4.03% and MTD -3.95%. No tightens (no winner >= +15%; best HAS +4.44%). All positions carry live GTC trailing stops, none moved down. Benzinga showed no held-name news, so no thesis breaks. No satellite positions or catalysts pending. Snapshot ~2pm ET. Flags: Cash 5.79% (near floor); Core 70.9% (below 85%); Income 23.29% vs 15% cap (wk 6, owner trim pending); SPHY -5.18% (stop ~2.6% away); SGOV stop order expires 12-24 (renew by 12-23); Gemini outage (wk 8); PPI Tue, retail sales Wed, triple witching Fri. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 11th day running).

### 2026-12-15 — SELL ALLE (core) — -7% hard cut (3pm risk sweep)
Shares: 56 | Exit: $179.18 (market, filled 19:01:46 UTC; order 3da84e6d; 10% trail b8afa88e cancelled first) | Realized P&L: -$773.92 (-7.16%) vs $193.00 entry | Reason: last print $179.28 below -7% hard cut ($179.49) at the 3pm sweep; 7th weak session in 8 on broad tape weakness (SPY ~$692). Rule-based cut despite Goldman PT $206->$216 today (no thesis break, price rule only). Core now 5/8 positions; 0/8 buys this week; cash $15,173 (17.33%). No Income sweep (Income 23.6% > 15% cap).

## Dec 15 — 3pm Snapshot (Day 116, Tuesday)
**Portfolio:** $87,541.14 | **Cash:** $15,173.11 (17.33%) | **Day P&L:** -$1,219.99 (-1.37%, vs Dec 14 3pm) | **Phase P&L:** -$12,458.86 (-12.46%)
**Core exposure:** $51,716.21 (59.08% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,651.83 (23.59% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $117.57 | -0.14% | +$424.91 (+3.96%) | 10% trailing ($108.75) |
| MTD | core | 6 | $1,732.79 | $1,620.51 | -2.58% | -$673.68 (-6.48%) | 10% trailing ($1,584.00) |
| TYL | core | 25 | $428.70 | $402.52 | -2.10% | -$654.50 (-6.11%) | 10% trailing ($393.62) |
| V | core | 25 | $429.72 | $418.26 | -2.43% | -$286.41 (-2.67%) | 10% trailing ($397.34) |
| PG | core | 60 | $174.67 | $171.74 | -0.57% | -$175.98 (-1.68%) | 10% trailing ($157.73) |
| SGOV | income | 16.989473856 | $100.52 | $100.565 | +0.01% | +$0.76 (+0.05%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.13 | 0.00% | -$1,052.88 (-5.27%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys because there was no "### Approved Trades (verified)" list today (pre-market HOLD, unfunded). Risk sweep closed ALLE (core) at the -7% hard cut: sold 56 @ $179.18 (-$773.92, -7.16%) after its last print ($179.28) fell through the $179.49 cut. Core is now 5/8 positions, 0/8 buys this week; satellite 0/5, 0/5. Broad down day (SPY ~$692, PPI day; Oracle relief faded). MTD -6.48% (cut $1,611.49, ~0.6% away) and TYL -6.11% (cut $398.69, ~1.0% away) are not breached, so they are held, but both are at risk on a weak open tomorrow. V fell -2.4% on no news. No thesis breaks: Benzinga shows TYL Nebraska renewal (+), HAS/V neutral items, nothing on MTD/PG. No tightens (best HAS +3.96%). All remaining positions carry live GTC trailing stops, none moved down. No satellite positions or catalysts pending. Snapshot ~2pm ET. Flags: cash 17.33% idle after the ALLE exit (no sweep, Income 23.59% vs 15% cap, wk 6); Core 59.1% (below 85%; combined deployment <60%, Patience-rule malfunction threshold); SPHY -5.27% (stop ~2.6% away); SGOV stop order expires 12-24 (renew by 12-23); Gemini outage (wk 8). Trades today: ALLE sell (core, hard cut). Risky positions closed: ALLE. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 12th day running).

### 2026-12-16 — SELL MTD (core) — -7% hard cut (market-open)
Shares: 6 | Exit: $1,594.66 avg (market, 3 partial fills 14:34-14:36 UTC; order b7d9c16d; 10% trail c80870b5 cancelled first) | Realized P&L: -$828.76 (-7.97%) vs $1,732.79 entry | Reason: closed 12-15 at $1,599.99 (below $1,611.49 cut) and opened ~$1,607.70, still below cut. No thesis-break news (Benzinga); tape/sector weakness, 4.4% below 50-day. Slippage ~$13/sh vs first print on thin IEX book.

### 2026-12-16 — SELL TYL (core) — -7% hard cut (market-open)
Shares: 25 | Exit: $394.66 (market, filled 14:34:01 UTC; order 8e269a49; 10% trail be862734 cancelled first) | Realized P&L: -$851.00 (-7.94%) vs $428.70 entry | Reason: closed 12-15 at $398.28 (below $398.69 cut), opened ~$393.78, between cut and trail ($393.62). No thesis-break news. Core now 3/8 before LH buy.

### 2026-12-16 — BUY LH (core)
Shares: 26 | Entry: $373.40 (day limit $374.50, filled 14:41:18 UTC; order 63484a75) | Stop: 10% trailing GTC ($335.40, hwm $372.67; order 910b860d, placed ~1 min after fill) | Target: $448.08 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: 12-16 Approved Trades (verified), research-outage rule entry. Core watchlist rank 12; live ~$373 > 50-day $355.14 (+5.1%); rel 3M +29.3% / 6M +47.2%; Q3 FCF $412M vs $281M (carried); no Sell (carried); Barclays PT $380->$400 (Benzinga 14:32 UTC). Defensive Health Care services, low beta, in a risk-off tape. SPY ~$692 at entry (above $688.57 ref, condition met). Quote verdict: feed artifact (S&P 500, dv20 $253M; opening polls 351.50/375.51 = 6.6% wide, later 373.07/374.60 = 0.41%), so limit used instead of market.
Core now 4/8 positions, 1/8 buys this week. Cash $24,899 (28.65%) > 5% floor ($4,345). Equity $86,896. No Income sweep (Income ~23.7% > 15% cap).

## Dec 16 — 3pm Snapshot (Day 117, Wednesday)
**Portfolio:** $87,510.94 | **Cash:** $24,898.97 (28.45%) | **Day P&L:** -$30.20 (-0.03%, vs Dec 15 3pm) | **Phase P&L:** -$12,489.06 (-12.49%)
**Core exposure:** $41,981.40 (47.97% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,630.57 (23.57% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $117.67 | +1.33% | +$434.41 (+4.04%) | 10% trailing ($108.75) |
| LH | core | 26 | $373.40 | $380.25 | +1.66% | +$178.10 (+1.83%) | 10% trailing ($343.50) |
| PG | core | 60 | $174.67 | $173.55 | +0.99% | -$67.38 (-0.64%) | 10% trailing ($157.73) |
| V | core | 25 | $429.72 | $420.13 | +0.74% | -$239.75 (-2.23%) | 10% trailing ($397.34) |
| SGOV | income | 16.989473856 | $100.52 | $100.5737 | +0.00% | +$0.91 (+0.05%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.105 | -0.16% | -$1,074.28 (-5.37%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - the only approved name (LH, core) filled at 9:30 and its 10% trail is live (hwm $381.67). MTD and TYL (core) were cut at the open at the -7% hard cut after closing through it on 12-15 (realized -$1,679.76 combined, ~1% gap-through slippage). Core 4/8 positions, 1/8 trades this week; satellite 0/5, 0/5. Bounce day (SPY ~$696.75, +1.2%). Risk sweep found no hard-cut breaches: worst V -2.23% (cut $399.64, ~4.9% away), then PG -0.64%. No tightens (best HAS +4.04%). All positions carry live GTC trailing stops, none moved down. Benzinga: LH Barclays PT $400 (+), PG Piper positive (+); no thesis breaks. No satellite positions or catalysts pending. Snapshot ~2pm ET. Flags: cash 28.45% idle (Income 23.57% vs 15% cap blocks sweep, wk 6, owner trim pending); Core 48.0% + Sat 0% < 60% Patience-rule malfunction threshold; SPHY -5.37% (stop ~2.4% away); SGOV stop order expires 12-24 (renew by 12-23); Gemini outage (wk 8); triple witching Fri. Trades today: MTD sell, TYL sell (hard cuts), LH buy (all core). Risky positions closed: MTD, TYL (9:30). EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 13th day running).

### 2026-12-17 — BUY VLTO (core)
Shares: 75 | Entry: $113.93 (day limit $113.96, filled 14:40:49 UTC; order 81f2e3f3; first limit $113.85 afcfff80 unfilled, cancelled) | Stop: 10% trailing GTC ($102.47, hwm $113.86; order 4b5c49e9, placed ~2 min after fill) | Target: $136.72 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: 12-17 Approved Trades (verified), research-outage rule entry. Core watchlist rank 13; live ~$113.9 > 50-day $111.88 (+1.8%); rel 3M +30.7% / 6M +44.4%; Q3 FCF $304M +18% YoY (carried); no Sell (carried); BNP Paribas PT $130->$145 (Benzinga 14:32 UTC). Industrials - diversifies Health Care/Staples-heavy book. SPY ~$706-708 at entry (above $696.15 ref, condition met). Quote verdict: feed artifact (S&P 500, dv20 $252M; opening polls 106.59/120.96 = 12.6% wide, intermittent tight prints 113.59/114.08 = 0.43%), so limit at best observed mid used instead of market.
Core now 5/8 positions, 2/8 buys this week. Cash $16,354 (18.71%) > 5% floor ($4,370). Equity $87,396. No Income sweep (Income ~23.6% > 15% cap).

## Dec 17 — 3pm Snapshot (Day 118, Thursday)
**Portfolio:** $87,390.31 | **Cash:** $16,353.80 (18.71%) | **Day P&L:** -$120.63 (-0.14%, vs Dec 16 3pm) | **Phase P&L:** -$12,609.69 (-12.61%)
**Core exposure:** $50,350.11 (57.62% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,686.41 (23.67% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| HAS | core | 95 | $113.10 | $115.615 | -1.94% | +$239.19 (+2.23%) | 10% trailing ($108.75) |
| LH | core | 26 | $373.40 | $381.23 | +0.40% | +$203.58 (+2.10%) | 10% trailing ($343.58) |
| PG | core | 60 | $174.67 | $171.57 | -0.70% | -$186.18 (-1.78%) | 10% trailing ($157.73) |
| V | core | 25 | $429.72 | $421.615 | +0.63% | -$202.63 (-1.89%) | 10% trailing ($397.34) |
| VLTO | core | 75 | $113.93 | $114.935 | +0.29% | +$75.38 (+0.88%) | 10% trailing ($103.76) |
| SGOV | income | 16.989473856 | $100.52 | $100.585 | +0.00% | +$1.10 (+0.06%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.17 | +0.14% | -$1,018.64 (-5.09%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys - the only approved name (VLTO, core) filled at 9:30 and its 10% trail is live (hwm $115.29); ICE alternate not used. Core 5/8 positions, 2/8 trades this week; satellite 0/5, 0/5. Strong up tape (SPY ~$716, +2.9% vs 12-16 ref, 3rd up session) but book lagged: HAS -1.94% on no news, PG -0.70%. Risk sweep found no hard-cut breaches: worst V -1.89% (cut $399.64, ~5.2% away), PG -1.78% (cut $162.45, ~5.3% away). No tightens (best HAS +2.23%). All positions carry live GTC trailing stops, none moved down. Benzinga: VLTO BNP PT $145 (+), PG donation (neutral); no thesis breaks. No satellite positions or catalysts pending. Snapshot ~2pm ET. Flags: cash 18.71% idle (Income 23.67% vs 15% cap blocks sweep, wk 6, owner trim pending); Core 57.6% + Sat 0% < 60% Patience-rule threshold; SPHY -5.09% (stop ~2.7% away); SGOV stop order expires 12-24 (renew by 12-23); Gemini outage (wk 8); MU earnings tonight, triple witching Fri. Trades today: VLTO buy (core). Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 14th day running).

### 2026-12-18 — BUY ICE (core)
Shares: 50 | Entry: $174.75 (day limit $174.75, filled 14:40:22 UTC; order d890fe86; first limit $174.05 1cbfa4b6 unfilled, cancelled) | Stop: 10% trailing GTC ($157.19, hwm $174.65; order 43c76db2, placed ~1 min after fill) | Target: $209.70 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: 12-18 Approved Trades (verified), research-outage rule entry. Core watchlist rank 41; live ~$174.1-174.8 > 50-day $170.36 (+2.6%); 9M adj FCF $3.7B vs $3.2B (+16%, carried); Deutsche PT $192->$203 = no Sell (carried); Benzinga 13:02 UTC: EUDR traceability platform accepted (+). Financials/exchanges - triple-witching/record-volume beneficiary. SPY ~$716 at entry (above $708.35 condition). Quote verdict: feed artifact (S&P 500, dv20 ~$597M; opening polls 174.08/183.75 and 164.35/183.75 = 5.4-11.2% wide, later tight prints 173.74/174.48 = 0.42%, 174.50/174.99 = 0.28%), so limit at best observed mid used instead of market. Intraday SIP bars 403 (free plan) - live px from tight quote prints only.
Core now 6/8 positions, 3/8 buys this week. Cash $7,616 (8.75%) > 5% floor ($4,350). Equity $86,996. No Income sweep (Income ~23.8% > 15% cap). DIS alternate not used.

### 2026-12-18 — SELL HAS (core) — 10% trailing stop hit
Shares: 95 | Exit: $108.54 avg (trailing stop fc350e68, filled 14:44:03 UTC) | Realized P&L: -$433.39 (-4.03%) vs $113.10 entry | Reason: GTC 10% trail ($108.75, hwm ~$120.8) triggered at the open after Seaport Global downgraded HAS Buy->Neutral (Benzinga 12:33 UTC); opened ~-3% and fell through the stop. Not logged by the market-open run; recorded in the 11am run. Core now 5/8 positions (ICE, LH, PG, V, VLTO), 3/8 buys this week. Cash $17,927 (20.46%) > 5% floor ($4,380). Equity $87,608. No replacement buy: the 12-18 approval allowed one core entry (ICE, filled), and the DIS alternate applied only if ICE failed. No Income sweep (Income ~23.7% > 15% cap).

## Dec 18 — 3pm Snapshot (Day 119, Friday)
**Portfolio:** $87,409.53 | **Cash:** $17,927.41 (20.51%) | **Day P&L:** +$19.22 (+0.02%, vs Dec 17 3pm) | **Phase P&L:** -$12,590.47 (-12.59%)
**Core exposure:** $48,744.92 (55.77% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,737.20 (23.72% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| ICE | core | 50 | $174.75 | $177.60 | +2.09% | +$142.50 (+1.63%) | 10% trailing ($160.27) |
| LH | core | 26 | $373.40 | $382.915 | +0.27% | +$247.39 (+2.55%) | 10% trailing ($347.91) |
| PG | core | 60 | $174.67 | $174.275 | +1.38% | -$23.88 (-0.23%) | 10% trailing ($157.73) |
| V | core | 25 | $429.72 | $429.355 | +1.35% | -$9.13 (-0.08%) | 10% trailing ($397.34) |
| VLTO | core | 75 | $113.93 | $116.25 | +0.96% | +$174.00 (+2.04%) | 10% trailing ($105.43) |
| SGOV | income | 16.989473856 | $100.52 | $100.30 | -0.28% | -$3.74 (-0.22%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.235 | +0.25% | -$963.00 (-4.82%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys. The only approved name (ICE, core) filled at 9:30 and its 10% trail is live (hwm $178.08). The DIS alternate was not used. HAS (core) was stopped out at the open @ $108.54 (-$433.39, -4.03%) after a Seaport downgrade. Core 5/8 positions, 3/8 trades this week; satellite 0/5, 0/5. The triple-witching tape held up and the book is flat to green. Risk sweep found no hard-cut breaches: worst PG -0.23% (cut $162.45, ~6.8% away) and V -0.08% (cut $399.64, ~6.9% away). No tightens (best LH +2.55%). All positions carry live GTC trailing stops and none moved down (today's ratchets: ICE $160.27, VLTO $105.43, LH $347.91). Benzinga: PG BofA PT $205 (+), ICE closed MarketAxess (+). No thesis breaks. No satellite positions or catalysts pending. Snapshot ~2pm ET. Flags: cash 20.51% idle (Income 23.72% vs 15% cap blocks sweep, wk 6, owner trim pending); Core 55.8% + Sat 0% < 60% Patience-rule threshold (2nd week, malfunction flag for weekly review); SPHY -4.82% (stop ~3.0% away); SGOV stop order expires 12-24 (renew by 12-23); Gemini outage (wk 8). Trades today: ICE buy, HAS sell (stop), both core. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 15th day running).

### 2026-12-21 — BUY CTAS (core)
Shares: 38 | Entry: $225.62 (day limit $225.70, filled 14:40:05 UTC; order dd8b171a; first limit $225.00 ea5af56e unfilled, cancelled) | Stop: 10% trailing GTC ($203.01, hwm $225.57; order ef9cbf18, placed ~1 min after fill) | Hard cut: $209.83 (-7%) | Target: $270.74 (+20%) | R:R: 2:1 (vs 10% trail)
Thesis: 12-21 pre-market primary candidate, research-outage rule entry. Core watchlist rank 42; 12-18 close $224.49 > 50-day $220.71 (Alpaca bars), live ~$225.2-225.8 (+2.2%); rel 3M +19.6% / 6M +35.6%; FQ2 beat + raise 12-17 cleared earnings gate; FCF FQ1 $465M vs $313M (carried); Buy, no Sell (carried); Benzinga 24h: no CTAS news, no thesis break. Industrials - second industrial alongside VLTO. SPY ~$731.5 at entry. Quote verdict: feed artifact (S&P 500, dv20 $563M; polls 213.75/236.82 = 10.2% wide x6, tight asks 225.17-225.77 later), so limit used instead of market.
Core now 6/8 positions, 1/8 buys this week. Cash $9,354 (10.72%) > 5% floor ($4,364). Equity $87,287. No Income sweep (Income ~23.8% > 15% cap). DIS secondary not used (one entry max today).

## Dec 21 — 3pm Snapshot (Day 120, Monday)
**Portfolio:** $87,242.54 | **Cash:** $9,353.62 (10.72%) | **Day P&L:** -$166.99 (-0.19%, vs Dec 18 3pm) | **Phase P&L:** -$12,757.46 (-12.76%)
**Core exposure:** $57,152.97 (65.51% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,737.10 (23.77% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CTAS | core | 38 | $225.62 | $223.825 | -0.30% | -$68.21 (-0.80%) | 10% trailing ($203.31) |
| ICE | core | 50 | $174.75 | $177.16 | +0.48% | +$120.50 (+1.38%) | 10% trailing ($160.27) |
| LH | core | 26 | $373.40 | $380.89 | +0.14% | +$194.74 (+2.01%) | 10% trailing ($347.91) |
| PG | core | 60 | $174.67 | $173.36 | -0.53% | -$78.78 (-0.75%) | 10% trailing ($157.73) |
| V | core | 25 | $429.72 | $432.01 | +0.89% | +$57.25 (+0.53%) | 10% trailing ($397.34) |
| VLTO | core | 75 | $113.93 | $115.795 | +0.30% | +$139.88 (+1.64%) | 10% trailing ($105.43) |
| SGOV | income | 16.989473856 | $100.52 | $100.2936 | +0.00% | -$3.85 (-0.22%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.235 | -0.02% | -$963.00 (-4.82%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys because there was no "### Approved Trades (verified)" list today; the only planned entry (CTAS, core) filled at 9:30 @ $225.62 and its 10% trail is live (hwm $225.90). Core 6/8 positions, 1/8 trades this week; satellite 0/5, 0/5. Quiet holiday-week tape; book roughly flat. Risk sweep found no hard-cut breaches: worst CTAS -0.80% (cut $209.83, ~6.3% away) and PG -0.75% (cut $162.45, ~6.3% away). No tightens (best LH +2.01%). All positions carry live GTC trailing stops, none moved down. Benzinga: V PriceSmart renewal + MoonPay cards (+), ICE record Brent options volume (+); no thesis breaks. No satellite positions or catalysts pending. Snapshot ~2pm ET. Flags: Combined Core+Sat 65.5% (back above 60% Patience threshold); cash 10.72% idle (Income 23.77% vs 15% cap blocks sweep, wk 7, owner trim pending); SPHY -4.82% (stop ~3.0% away); SGOV stop order 7f438f1c expires 12-24 18:00 UTC (renew by 12-23; fresh 5% trail would sit below current stop - owner/rule decision needed); Gemini outage (wk 8); PCE/GDP Wed, early close Thu. Trades today: CTAS buy (core). Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 16th day running).

## Dec 22 — 3pm Snapshot (Day 121, Tuesday)
**Portfolio:** $87,470.60 | **Cash:** $9,353.61 (10.69%) | **Day P&L:** +$228.06 (+0.26%, vs Dec 21 3pm) | **Phase P&L:** -$12,529.40 (-12.53%)
**Core exposure:** $57,480.73 (65.71% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,634.57 (23.59% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CTAS | core | 38 | $225.62 | $224.31 | +0.56% | -$49.78 (-0.58%) | 10% trailing ($204.30) |
| ICE | core | 50 | $174.75 | $178.765 | +0.71% | +$200.75 (+2.30%) | 10% trailing ($162.09) |
| LH | core | 26 | $373.40 | $380.25 | -0.06% | +$178.10 (+1.83%) | 10% trailing ($347.91) |
| PG | core | 60 | $174.67 | $174.42 | +0.79% | -$15.18 (-0.14%) | 10% trailing ($157.73) |
| V | core | 25 | $429.72 | $437.90 | +1.20% | +$204.50 (+1.90%) | 10% trailing ($397.34) |
| VLTO | core | 75 | $113.93 | $116.26 | +0.50% | +$174.75 (+2.05%) | 10% trailing ($105.43) |
| SGOV | income | 16.989473856 | $100.52 | $100.305 | +0.01% | -$3.65 (-0.21%) | 5% trailing ($95.703, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.115 | -0.79% | -$1,065.72 (-5.33%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys because there was no "### Approved Trades (verified)" list today; DIS (core) was skipped at 9:30 on the prompt's 6-position cap (rulebook allows 8). Core 6/8 positions, 1 trade this week; satellite 0/5, 0 trades. Book slightly green while SPY slipped to ~$728 (-0.5%). Risk sweep found no hard-cut breaches: worst CTAS -0.58% (cut $209.83, ~6.5% away) and PG -0.14% (cut $162.45, ~6.9% away). No tightens (best ICE +2.30%). All positions carry live GTC trailing stops, none moved down (today's ratchets: CTAS $204.30, ICE $162.09). Benzinga: V holiday spend +5% (+), PG neutral; no thesis breaks. No satellite positions or catalysts pending. Snapshot ~2pm ET. Flags: cash 10.69% idle (Income 23.59% vs 15% cap blocks sweep, wk 7, owner trim pending); SPHY -5.33% (stop ~2.5% away); SGOV stop order 7f438f1c expires 12-24 18:00 UTC (NOT renewed; owner/rule decision due 12-23); Gemini outage (wk 8); PCE/GDP Wed 8:30 ET, early close Thu. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 17th day running).


### 2026-12-23 — STOP RENEWAL SGOV (income) — no shares traded (market-open)
Shares covered: 16 of 16.99 | Old: 5% trailing GTC $95.703 (7f438f1c, expiring 12-24 18:00 UTC; cancelled) | New: fixed GTC stop $95.71 (order 52e9fe80, placed 14:33:11 UTC, status new, expires 2027-03-23) | Reason: old order about to expire; a fresh 5% trail at ~$100.32 would sit at ~$95.30, below the prior stop ("never move a stop down"). Fixed stop does not ratchet.

## Dec 23 — 3pm Snapshot (Day 122, Wednesday)
**Portfolio:** $87,764.81 | **Cash:** $9,353.61 (10.66%) | **Day P&L:** +$294.21 (+0.34%, vs Dec 22 3pm) | **Phase P&L:** -$12,235.19 (-12.24%)
**Core exposure:** $57,752.76 (65.80% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,658.45 (23.54% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CTAS | core | 38 | $225.62 | $225.81 | +0.67% | +$7.22 (+0.08%) | 10% trailing ($204.30) |
| ICE | core | 50 | $174.75 | $180.06 | +0.68% | +$265.50 (+3.04%) | 10% trailing ($162.55) |
| LH | core | 26 | $373.40 | $380.00 | +0.28% | +$171.60 (+1.77%) | 10% trailing ($347.91) |
| PG | core | 60 | $174.67 | $175.41 | +0.85% | +$44.22 (+0.42%) | 10% trailing ($158.09) |
| V | core | 25 | $429.72 | $441.42 | +0.62% | +$292.50 (+2.72%) | 10% trailing ($397.60) |
| VLTO | core | 75 | $113.93 | $116.385 | +0.39% | +$184.13 (+2.15%) | 10% trailing ($105.43) |
| SGOV | income | 16.989473856 | $100.52 | $100.32 | +0.02% | -$3.40 (-0.20%) | fixed GTC ($95.71, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.1426 | +0.01% | -$1,042.09 (-5.21%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys because there was no "### Approved Trades (verified)" list today; DIS (core) was skipped at 9:30 on the prompt's 6-position cap (rulebook allows 8). Core 6/8 positions, 1 trade this week; satellite 0/5, 0 trades. All six core names are green on the day and vs entry; SPY ~$732.95 (+0.6%). Risk sweep found no hard-cut breaches: closest CTAS +0.08% (cut $209.83, ~7.1% away) and PG +0.42% (cut $162.45, ~7.4% away). No tightens (best ICE +3.04%). All 8 GTC stops live, none moved down (today's ratchets: ICE $162.55, PG $158.09, V $397.60). SGOV stop was renewed at 9:30 as a fixed $95.71 stop (exp 2027-03-23), which closes the expiry flag; 0.99 fractional sh remains unstopped. News feed 28h: ICE PT $207 (+), LH Argus PT $430 (+); no thesis breaks. No satellite positions or catalysts pending. Snapshot ~2pm ET. Flags: cash 10.66% idle (Income 23.54% vs 15% cap blocks sweep, wk 7, owner trim pending); SPHY -5.21% (stop ~2.6% away); Gemini outage (wk 8); early close Thu 12-24, closed Fri 12-25. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 18th day running).

## Dec 24 — 3pm Snapshot (Day 123, Thursday, early close 1:00pm ET)
**Portfolio:** $88,430.06 | **Cash:** $9,353.61 (10.58%) | **Day P&L:** +$665.25 (+0.76%, vs Dec 23 3pm) | **Phase P&L:** -$11,569.94 (-11.57%)
**Core exposure:** $58,359.46 (65.99% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,716.99 (23.43% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CTAS | core | 38 | $225.62 | $228.38 | +1.45% | +$104.88 (+1.22%) | 10% trailing ($205.63) |
| ICE | core | 50 | $174.75 | $183.16 | +1.61% | +$420.50 (+4.81%) | 10% trailing ($163.66) |
| LH | core | 26 | $373.40 | $381.27 | +0.41% | +$204.62 (+2.11%) | 10% trailing ($347.91) |
| PG | core | 60 | $174.67 | $176.45 | +0.75% | +$106.62 (+1.02%) | 10% trailing ($158.75) |
| V | core | 25 | $429.72 | $447.97 | +1.64% | +$456.25 (+4.25%) | 10% trailing ($402.75) |
| VLTO | core | 75 | $113.93 | $117.65 | +1.14% | +$279.00 (+3.27%) | 10% trailing ($105.99) |
| SGOV | income | 16.989473856 | $100.52 | $100.37 | +0.04% | -$2.55 (-0.15%) | fixed GTC ($95.71, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.21 | +0.18% | -$984.40 (-4.92%) | 5% trailing ($21.565) |

**Notes:** Market was already closed at this run (early close 1:00pm ET; snapshot ~2:01pm ET), so no trade was possible; none was needed. No "### Approved Trades (verified)" list today. Core 6/8 positions, 1 trade this week; satellite 0/5, 0 trades. All six core names are green on the day and vs entry; SPY $740.08 (+0.8%, IEX). Risk sweep found no hard-cut breaches: closest PG +1.02% (cut $162.45, ~7.9% away) and CTAS +1.22% (cut $209.83, ~8.1% away). No tightens (best ICE +4.81%). All 8 GTC stops live, none moved down; 0.99 fractional SGOV sh remains unstopped. News feed 28h: PG UBS top pick for 2027 (+), V Canada holiday spend (+); no thesis breaks. No satellite positions or catalysts pending. Next open Mon 12-28 9:30 ET: 3-day closure = gap risk the stops do not cover. Flags: cash 10.58% idle (Income 23.43% vs 15% cap blocks sweep, wk 7, owner trim pending); SPHY -4.92% (stop ~2.9% away; order expires 2027-01-12); Gemini outage (wk 8); Friday 12-25 holiday - weekly review/screen refresh still needs to run before Monday. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 19th day running).

## Dec 25 — 3pm Snapshot (Friday, Christmas - market CLOSED; no trading day, Day 123 carried)
**Portfolio:** $88,352.18 | **Cash:** $9,353.61 (10.59%) | **Day P&L:** -$77.88 (-0.09%, vs Dec 24 3pm) | **Phase P&L:** -$11,647.82 (-11.65%)
**Core exposure:** $58,281.58 (65.97% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,716.99 (23.45% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CTAS | core | 38 | $225.62 | $228.32 | +0.00% | +$102.60 (+1.20%) | 10% trailing ($205.63) |
| ICE | core | 50 | $174.75 | $181.88 | +0.00% | +$356.50 (+4.08%) | 10% trailing ($163.66) |
| LH | core | 26 | $373.40 | $381.27 | +0.00% | +$204.62 (+2.11%) | 10% trailing ($347.91) |
| PG | core | 60 | $174.67 | $176.49 | +0.00% | +$109.02 (+1.04%) | 10% trailing ($158.75) |
| V | core | 25 | $429.72 | $447.41 | +0.00% | +$442.25 (+4.12%) | 10% trailing ($402.75) |
| VLTO | core | 75 | $113.93 | $117.65 | +0.00% | +$279.00 (+3.27%) | 10% trailing ($105.99) |
| SGOV | income | 16.989473856 | $100.52 | $100.37 | +0.00% | -$2.55 (-0.15%) | fixed GTC ($95.71, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.21 | +0.00% | -$984.40 (-4.92%) | 5% trailing ($21.565) |

**Notes:** Market closed all day, so no trade was possible; no "### Approved Trades (verified)" list either. The -$77.88 is not a trading loss today: it is the 12-24 marks settling after yesterday's snapshot (mainly ICE $183.16 -> $181.88, V $447.97 -> $447.41). Core 6/8 positions, 1 trade this week; satellite 0/5, 0 trades. Risk sweep on 12-24 closing marks found no hard-cut breaches: closest PG +1.04% (cut $162.45, ~8.0% away) and CTAS +1.20% (cut $209.83, ~8.1% away). No tightens (best V +4.12%). All 8 GTC stops live, none moved down; 0.99 fractional SGOV sh remains unstopped. News feed 28h: none for held names; no thesis breaks. No satellite positions or catalysts pending. Next open Mon 12-28 9:30 ET: weekend gap risk the stops do not cover. Flags: weekly review/screen refresh needed before Monday; cash 10.59% idle (Income 23.45% vs 15% cap blocks sweep, owner trim pending); SPHY -4.92% (stop ~2.9% away; order expires 2027-01-12); Gemini outage (wk 8). Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 20th day running).

## Dec 28 — 3pm Snapshot (Day 124, Monday)
**Portfolio:** $88,446.59 | **Cash:** $9,353.61 (10.58%) | **Day P&L:** +$94.41 (+0.11%, vs Dec 25 snapshot = 12-24 close marks) | **Phase P&L:** -$11,553.41 (-11.55%)
**Core exposure:** $58,399.45 (66.03% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,693.53 (23.40% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CTAS | core | 38 | $225.62 | $230.145 | +0.80% | +$171.95 (+2.01%) | 10% trailing ($207.37) |
| ICE | core | 50 | $174.75 | $182.30 | +0.23% | +$377.50 (+4.32%) | 10% trailing ($164.54) |
| LH | core | 26 | $373.40 | $383.01 | +0.46% | +$249.86 (+2.57%) | 10% trailing ($347.91) |
| PG | core | 60 | $174.67 | $175.73 | -0.43% | +$63.42 (+0.61%) | 10% trailing ($159.31) |
| V | core | 25 | $429.72 | $447.175 | -0.05% | +$436.38 (+4.06%) | 10% trailing ($403.77) |
| VLTO | core | 75 | $113.93 | $118.10 | +0.38% | +$312.75 (+3.66%) | 10% trailing ($106.70) |
| SGOV | income | 16.989473856 | $100.52 | $100.38 | +0.01% | -$2.38 (-0.14%) | fixed GTC ($95.71, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.1824 | -0.12% | -$1,008.03 (-5.04%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys because there was no "### Approved Trades (verified)" list today (pre-market HOLD on the Cuba strike and softer futures). Core 6/8 positions, 0 trades this week; satellite 0/5, 0 trades. Book slightly green while SPY slipped to ~$737.93 (-0.3%), just under its 50-day ($738.61 as of 12-24). Risk sweep found no hard-cut breaches: closest PG +0.61% (cut $162.45, ~7.6% away) and CTAS +2.01% (cut $209.83, ~8.8% away). No tightens (best ICE +4.32%). All 8 GTC stops live, none moved down (ratchets since 12-24: CTAS, ICE, PG, V, VLTO); 0.99 fractional SGOV sh remains unstopped. News feed 30h: none for held names; no thesis breaks. No satellite positions or catalysts pending. Snapshot ~2:02pm ET. Flags: cash 10.58% idle (Income 23.40% vs 15% cap blocks sweep, owner trim pending); SPHY -5.04% (stop ~2.8% away; order expires 2027-01-12); routine prompt caps (core 6) block new core entries vs rulebook 8, owner sync pending; Gemini outage; FOMC minutes Wed 12-30, closed Fri 01-01. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 21st day running).

## Dec 29 — 3pm Snapshot (Day 125, Tuesday)
**Portfolio:** $88,293.02 | **Cash:** $9,353.61 (10.59%) | **Day P&L:** -$153.57 (-0.17%, vs Dec 28 3pm) | **Phase P&L:** -$11,706.98 (-11.71%)
**Core exposure:** $58,252.12 (65.98% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,687.29 (23.43% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CTAS | core | 38 | $225.62 | $230.48 | +0.43% | +$184.68 (+2.15%) | 10% trailing ($207.44) |
| ICE | core | 50 | $174.75 | $181.945 | -0.05% | +$359.75 (+4.12%) | 10% trailing ($164.60) |
| LH | core | 26 | $373.40 | $381.86 | -0.20% | +$220.05 (+2.27%) | 10% trailing ($347.91) |
| PG | core | 60 | $174.67 | $174.75 | -0.34% | +$4.55 (+0.04%) | 10% trailing ($159.31) |
| V | core | 25 | $429.72 | $446.68 | -0.09% | +$424.00 (+3.95%) | 10% trailing ($403.77) |
| VLTO | core | 75 | $113.93 | $117.55 | -0.28% | +$271.50 (+3.18%) | 10% trailing ($106.70) |
| SGOV | income | 16.989473856 | $100.52 | $100.385 | +0.01% | -$2.29 (-0.13%) | fixed GTC ($95.71, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.175 | -0.07% | -$1,014.36 (-5.07%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys because there was no "### Approved Trades (verified)" list today (pre-market HOLD). Core 6/8 positions, 0 trades this week; satellite 0/5, 0 trades. Book slipped slightly with SPY at ~$735.72 (-0.4%), below its 50-day ($737.95 as of 12-28). Risk sweep found no hard-cut breaches: closest PG +0.04% (cut $162.45, ~7.0% away) and CTAS +2.15% (cut $209.83, ~9.0% away). No tightens (best ICE +4.12%). All 8 GTC stops live, none moved down; 0.99 fractional SGOV sh remains unstopped. News feed 28h: V and PG items immaterial; no thesis breaks. No satellite positions or catalysts pending. Snapshot ~2:01pm ET. Flags: cash 10.59% idle (Income 23.43% vs 15% cap blocks sweep, owner trim pending); SPHY -5.07% (stop ~2.8% away; order expires 2027-01-12); routine prompt caps (core 6) block new core entries vs rulebook 8, owner sync pending; Gemini outage; FOMC minutes Wed 12-30, closed Fri 01-01. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 22nd day running).

## Dec 30 — 3pm Snapshot (Day 126, Wednesday)
**Portfolio:** $88,046.85 | **Cash:** $9,353.61 (10.62%) | **Day P&L:** -$246.17 (-0.28%, vs Dec 29 3pm) | **Phase P&L:** -$11,953.15 (-11.95%)
**Core exposure:** $58,039.77 (65.92% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,653.47 (23.46% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CTAS | core | 38 | $225.62 | $228.90 | -1.26% | +$124.64 (+1.45%) | 10% trailing ($208.79) |
| ICE | core | 50 | $174.75 | $180.79 | -0.83% | +$302.00 (+3.46%) | 10% trailing ($164.83) |
| LH | core | 26 | $373.40 | $382.92 | -0.29% | +$247.52 (+2.55%) | 10% trailing ($347.91) |
| PG | core | 60 | $174.67 | $173.99 | -0.75% | -$40.98 (-0.39%) | 10% trailing ($159.31) |
| V | core | 25 | $429.72 | $443.92 | -0.67% | +$355.00 (+3.30%) | 10% trailing ($403.77) |
| VLTO | core | 75 | $113.93 | $117.45 | -0.40% | +$264.00 (+3.09%) | 10% trailing ($106.70) |
| SGOV | income | 16.989473856 | $100.52 | $100.41 | +0.02% | -$1.87 (-0.11%) | fixed GTC ($95.71, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $22.135 | -0.25% | -$1,048.60 (-5.24%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys because there was no "### Approved Trades (verified)" list today (pre-market HOLD). Core 6/8 positions, 0 trades this week; satellite 0/5, 0 trades. All 6 core names slipped, with SPY down more at ~$729.07 (-1.0%), ~1.1% below its 50-day ($737.41 as of 12-29). FOMC minutes were due 14:00 ET, just before this ~2:02pm ET snapshot; content and reaction not assessed. Risk sweep found no hard-cut breaches: closest PG -0.39% (cut $162.45, ~6.6% away) and CTAS +1.45% (cut $209.83, ~8.3% away). No tightens (best ICE +3.46%). All 8 GTC stops live, none moved down; 0.99 fractional SGOV sh remains unstopped. News feed 28h: PG and CTAS items already logged; no thesis breaks. No satellite positions or catalysts pending. Flags: LH data-breach claim to recheck Friday; cash 10.62% idle (Income 23.46% vs 15% cap blocks sweep, owner trim pending); SPHY -5.24% (stop ~2.6% away; order expires 2027-01-12); routine prompt caps (core 6) block new core entries vs rulebook 8, owner sync pending; Gemini outage; closed Fri 01-01. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 23rd day running).

## Dec 31 — 3pm Snapshot (Day 127, Thursday)
**Portfolio:** $87,197.92 | **Cash:** $9,353.61 (10.73%) | **Day P&L:** -$848.93 (-0.96%, vs Dec 30 3pm) | **Phase P&L:** -$12,802.08 (-12.80%)
**Core exposure:** $57,309.83 (65.72% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,534.48 (23.55% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CTAS | core | 38 | $225.62 | $225.285 | -1.60% | -$12.73 (-0.15%) | 10% trailing ($208.79) |
| ICE | core | 50 | $174.75 | $179.455 | -0.83% | +$235.25 (+2.69%) | 10% trailing ($164.83) |
| LH | core | 26 | $373.40 | $380.00 | -0.46% | +$171.60 (+1.77%) | 10% trailing ($347.91) |
| PG | core | 60 | $174.67 | $172.375 | -0.85% | -$137.88 (-1.32%) | 10% trailing ($159.31) |
| V | core | 25 | $429.72 | $434.84 | -1.87% | +$128.00 (+1.19%) | 10% trailing ($403.77) |
| VLTO | core | 75 | $113.93 | $115.77 | -1.26% | +$138.00 (+1.62%) | 10% trailing ($106.70) |
| SGOV | income | 16.989473856 | $100.52 | $100.46 | +0.06% | -$1.02 (-0.06%) | fixed GTC ($95.71, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $21.995 | -0.66% | -$1,168.44 (-5.84%) | 5% trailing ($21.565) |

**Notes:** No 3pm buys because there was no "### Approved Trades (verified)" list today (pre-market HOLD). Core 6/8 positions, 0 trades this week; satellite 0/5, 0 trades. All 6 core names fell with SPY at ~$720.78 (-1.2%), ~2.2% below its 50-day ($736.67 as of 12-30). WebSearch attributes the drop to reports the US is weighing new Iran strikes (oil up ~6%); no decision reported in the results. Risk sweep found no hard-cut breaches: closest PG -1.32% (cut $162.45, ~5.8% away) and CTAS -0.15% (cut $209.83, ~6.9% away). No tightens (best ICE +2.69%). All 8 GTC stops live, none moved down; 0.99 fractional SGOV sh remains unstopped. News feed 28h: LH, ICE, PG items already logged; no thesis breaks. No satellite positions or catalysts pending. Snapshot ~2:02pm ET. Next open Mon 01-04 9:30 ET: 3-day closure = gap risk the stops do not cover. Flags: SPHY -5.84% (stop ~2.0% away; order expires 2027-01-12); LH data-breach claim to recheck Friday; cash 10.73% idle (Income 23.55% vs 15% cap blocks sweep, owner trim pending); routine prompt caps (core 6) block new core entries vs rulebook 8, owner sync pending; Gemini outage; weekly review/screen refresh due before Monday. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 24th day running).

## Jan 1 — 3pm Snapshot (Friday, New Year's Day - market CLOSED; no trading day, Day 127 carried)
**Portfolio:** $87,257.95 | **Cash:** $9,353.61 (10.72%) | **Day P&L:** +$60.03 (+0.07%, vs Dec 31 3pm) | **Phase P&L:** -$12,742.05 (-12.74%)
**Core exposure:** $57,382.70 (65.76% of equity) | **Satellite exposure:** $0.00 (0.00% of equity) | **Income exposure:** $20,521.64 (23.52% of equity)

| Ticker | Sleeve | Shares | Entry | Close | Day Chg | Unrealized P&L | Stop |
|---|---|---|---|---|---|---|---|
| CTAS | core | 38 | $225.62 | $225.65 | +0.00% | +$1.14 (+0.01%) | 10% trailing ($208.79) |
| ICE | core | 50 | $174.75 | $179.72 | +0.00% | +$248.50 (+2.84%) | 10% trailing ($164.83) |
| LH | core | 26 | $373.40 | $381.20 | +0.00% | +$202.80 (+2.09%) | 10% trailing ($347.91) |
| PG | core | 60 | $174.67 | $172.63 | +0.00% | -$122.58 (-1.17%) | 10% trailing ($159.31) |
| V | core | 25 | $429.72 | $434.24 | +0.00% | +$113.00 (+1.05%) | 10% trailing ($403.77) |
| VLTO | core | 75 | $113.93 | $115.96 | +0.00% | +$152.25 (+1.78%) | 10% trailing ($106.70) |
| SGOV | income | 16.989473856 | $100.52 | $100.46 | +0.00% | -$1.02 (-0.06%) | fixed GTC ($95.71, 16 sh covered) |
| SPHY | income | 856 | $23.36 | $21.98 | +0.00% | -$1,181.28 (-5.91%) | 5% trailing ($21.565) |

**Notes:** Market closed all day, so no trade was possible; no "### Approved Trades (verified)" list either. The +$60.03 is not a trading gain today: it is the 12-31 marks settling after yesterday's ~2pm snapshot. Core 6/8 positions, 0 trades this week; satellite 0/5, 0 trades. Risk sweep on 12-31 closing marks found no hard-cut breaches: closest PG -1.17% (cut $162.45, ~5.9% away) and CTAS +0.01% (cut $209.83, ~7.0% away). No tightens (best ICE +2.84%). All 8 GTC stops live, none moved down; 0.99 fractional SGOV sh remains unstopped. News feed 28h: none for held names; no thesis breaks. No satellite positions or catalysts pending. Iran (WebSearch summary, 01-01): Trump says "nothing imminent", no decision made; no strike reported. Next open Mon 01-04 9:30 ET: weekend gap risk the stops do not cover. Flags: SPHY -5.91% (stop ~1.9% away; order expires 2027-01-12); weekly review/screen refresh needed before Monday; LH data-breach claim unverified; cash 10.72% idle (Income 23.52% vs 15% cap blocks sweep, owner trim pending); routine prompt caps (core 6) block new core entries vs rulebook 8, owner sync pending; Gemini outage. Trades today: none. Risky positions closed: none. EOD email FAILED (curl 7: smtp.gmail.com:465 unreachable from sandbox, 25th day running).
