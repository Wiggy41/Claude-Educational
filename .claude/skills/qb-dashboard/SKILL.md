---
name: qb-dashboard
description: Build a financial dashboard or forward forecast for the user's connected QuickBooks company. Use when the user asks for a "QuickBooks dashboard", "QB dashboard", "financial dashboard", "show my financials", "forecast next month/quarter/6 months", "project June", or any request to visualize their company's P&L, cash flow, benchmarking, or forward-looking projections. Supports two render modes — stitched native widgets or a unified custom HTML page — and a forecast mode.
---

# QuickBooks Dashboard Skill

Builds a consolidated financial dashboard for the user's connected QuickBooks
company by orchestrating the QuickBooks MCP connector
(`mcp__*__company-info`, `profit-loss-quickbooks-account`,
`cash-flow-quickbooks-account`, `benchmarking-quickbooks-account`).

## Arguments

Parse from the user's invocation. All optional.

- `mode`: `stitched` (default), `unified`, or `forecast`
  - `stitched` — render each native QB widget sequentially in one response.
    Fastest path; preserves QuickBooks' interactive visuals.
  - `unified` — extract the numbers from each tool result and render a single
    self-contained HTML dashboard (one pane, custom layout).
  - `forecast` — project P&L and cash for the next N months using YTD run-rate,
    open A/R, seasonality, and any user-supplied scenario levers (price, OT,
    headcount). See the Forecast section below.
- `period`: `ytd` (default), `last-quarter`, `ttm` (trailing 12 months), or an
  explicit `YYYY-MM-DD..YYYY-MM-DD` range. Used by stitched/unified modes.
- `horizon`: forecast modes only — `1m`, `3m` (default), `6m`, or `12m`.
- `sections`: comma-separated subset of `pnl,cashflow,benchmark`. Default: all.
- `accounting_basis`: `cash` (default) or `accrual`. **Always confirm** with
  the user — the connector returns whatever the QB account is set to and it
  materially changes interpretation of revenue timing.
- `scenario`: optional named scenario for forecast mode, e.g.
  `min_price=95,ot_cap_hrs_per_week=5,churn_pct=5`.

If the user said "dashboard" without specifying, default to
`mode=stitched`, `period=ytd`, all sections.
If the user said "forecast" / "project" / "predict next month", default to
`mode=forecast`, `horizon=3m`, `accounting_basis=cash`.

## Procedure

1. **Establish the connection.** Call `company-info` first (required by the
   downstream tools to attach OAuth). Capture `Company Name` and `Industry`
   (NAICS code) — you'll need them for benchmarking and the header.

2. **Resolve the period** to `periodStart` / `periodEnd` (YYYY-MM-DD):
   - `ytd` → Jan 1 of current year through today.
   - `last-quarter` → previous full calendar quarter.
   - `ttm` → today minus 365 days through today.
   - explicit range → split on `..`.

3. **Fetch sections in parallel** (single message, multiple tool calls):
   - `profit-loss-quickbooks-account` with the resolved period.
   - `cash-flow-quickbooks-account` with the resolved period.
   - `benchmarking-quickbooks-account` with `metricType=profit`,
     `aggregationPeriod=yearly` (do not pass extra args — the tool reads
     industry from the QB profile).

   Skip any section the user excluded via `sections`.

4. **Render based on mode:**

   ### Mode: `stitched` (default)
   Output a short header (company name, period, generated date), then let each
   tool's native widget render in turn. Add a one-line caption above each
   widget. Close with a brief plain-text takeaway (2–3 bullets) drawn from the
   numbers in the tool results.

   ### Mode: `unified`
   Extract these key figures from the tool outputs:
   - P&L: total revenue, total COGS, gross profit, gross margin, total
     operating expenses, net profit, net margin, monthly revenue series.
   - Cash flow: operating cash, investing cash, financing cash, net cash
     change, ending cash balance.
   - Benchmark: peer median for the chosen metric, company value, percentile
     band.

   Then write a single self-contained HTML file to
   `./qb-dashboard-output/dashboard-<YYYYMMDD-HHMM>.html` containing:
   - A header with company name, NAICS industry label, period covered.
   - A KPI strip (Revenue, Gross Margin, Net Profit, Net Margin, Ending Cash).
   - A revenue trend chart (inline SVG; no external JS/CSS).
   - A cash flow waterfall (inline SVG).
   - A benchmark bar (company vs peer median, inline SVG).
   - A short auto-generated narrative summary at the bottom.

   Use only inline CSS and inline SVG — no CDN, no external fetches. The file
   must open standalone in a browser. Print the absolute file path in the
   reply so the user can open it.

5. **Always end** with a one-line offer: "Want me to drill into any section,
   change the period, or switch render modes?"

## Forecast mode

Used when `mode=forecast`. Build a forward-looking month-by-month projection
of revenue, expenses, net income, and ending cash position. Always be explicit
about assumptions — never bury a guess inside a number.

### Known inputs for Yarddogs (confirmed 2026-09-09 — use unless user updates)
- Accounting basis: **cash**
- Monthly contract book: **$19,200/mo** (13+ locked-rate accounts incl. Laureate)
- Crew: reduced by one person Sep 2026; crew rate now **~$33/hr** (was $48/hr)
- Fully-loaded monthly payroll estimate: **~$11,700** (was ~$15,400)
- ASA Construction $8,158 A/R: **written off** — exclude from all forecasts
- Cash-basis rhythm: contract checks land days 10–20; payroll bi-weekly;
  judge any month only after day ~20

### LOC 7903 tracking (bank register, not QB)
QB's "Lines of credit" account does **not** reflect the real LOC. Track
from the bank export instead.
- History lives in `qb-dashboard-output/loc-7903-history.csv` (columns:
  date, description, debit_draw, credit_payment, status, bank_class, tag,
  running_balance). Debit = draw (balance up). Credit = payment (balance down).
- When the user uploads a new bank export (.xls/.csv), parse it, **append
  only rows newer than the last date in the CSV**, recompute running balance,
  and refresh the LOC panel on the dashboard.
- Tag rules: `WIGINGTON_GROUP` (memo mentions Wigington), `CAPEX` (named
  equipment), `FEE`, `SCHEDULED_PAYMENT` ("Payment Extra to Principal"),
  `REVERSAL_PAIR` (same-day, same-amount debit+credit — exclude from flow
  totals and flag), else `DRAW` / `PAYMENT`.
- Account map: 7903 LOC · 0514 Yarddogs checking · 0535 payroll/payroll tax
  · 5875 Ross personal. Only 0514→7903 and 7903→0514 are business flow.
- Known structure: Feb 9 2026 Yarddogs assumed $204,234 of which $185,638
  was Wigington Group's; WG has paid $29,480 since. Mar 2026 $45,500 of
  equipment (skid steer, trailer) sits on the LOC.
- Always state the register-cumulative balance **needs anchoring** to a
  statement balance; ask for the credit limit and current statement balance
  if not in context.

### Breakeven (method, recompute when asked)
- Pull `reports_profit_and_loss` (QuickBooks Labs) with `summarize_by: Month`,
  cash basis, YTD.
- Fixed: payroll + payroll taxes + benefits + insurance + office/software +
  advertising + general + meals + repairs + vehicle repairs. Variable:
  supplies & materials, fuel, equipment rental, card fees, contract labor,
  purchases/COGS. Debt: loan interest (normalize YTD ÷ months — QB books it
  in lumps), LOC scheduled principal (~$2,400/mo from the bank register).
- Use the trailing-3-month window for the cost structure (crew changed Sep
  2026). Contribution margin = 1 − variable/revenue.
- Report three breakevens: operating (fixed ÷ CM), P&L (+ interest), cash
  (+ LOC principal). Show per month, week (÷4.345), calendar day (÷30.4),
  working day (÷21.7).
- **Use the owner's stated payroll, not the QB trailing average** when they
  give one. As of Nov 30 2026: payroll **$12,300/mo** (4 employees, 3 paid).
- Treat project-specific crew (e.g. Nov 2026 $8,800 contract labor on a
  $10,000 job) as variable and pair it with its revenue; exclude it from
  the structural variable ratio. Structural VCR ≈ 15.0% (CM 85%).
- Annualize (×12), then divide by 52 weeks, 365 calendar days, and 250
  working days (show 260 and 230 as sensitivity).
- **QB "Business loan interest" (acct 113) held LOC paydowns, not interest.**
  Nov 30 2026: all 14 transactions ($46,578 YTD) were 0514→7903 transfers
  memo'd "Principal Reduction"/"pay down". **Reclassified 14/14 to "Lines of
  credit" (acct 50) via `transactions_reclassify_lines`** with owner approval;
  log in `qb-dashboard-output/qb-reclass-interest-to-loc.csv`. QB YTD net
  moved −$19,494 → +$27,084. Going forward: any 0514→7903 transfer belongs
  to acct 50, never to 113. If new lines appear in 113, verify the memo
  before treating them as interest. Real LOC interest is in neither QB nor
  the 7903 register — ask for the statement; each $1,000/mo adds $1,176/mo
  to breakeven at CM 85%.
- **LOC interest: $2,200/mo (owner, Nov 30 2026).** Not in QB yet; include
  it as a fixed debt cost. Recommend booking it monthly to an interest
  expense account (not acct 113 until that account is cleaned).
- As of Nov 30 2026: fixed burn $22,008/mo (payroll 12,300 + overhead
  5,108 full-year avg + interest 2,200 + LOC principal 2,400); **cash
  breakeven $25,892/mo = $310,701/yr = $5,975/wk = $851/cal day =
  $1,243/working day (250)**; P&L $23,068/mo; operating $20,480/mo.
  Contract book covers 74%; non-contract needed ≈ $6,692/mo ≈ $321/working
  day. Use full-year overhead average, not trailing-3 (Sep–Nov carried a
  $3,309 repair and a $2,336 premium).

### Bank-based P&L (owner prefers this over QB)
- Revenue = non-transfer credits into 0514 + 0535 (deposits, Intuit/QB
  Payments, ACH). Exclude any "Transfer From ####".
- Payroll = **all** non-transfer debits out of 0535: Intuit, checks, and the
  Nov 2 2026 Guild Mortgage (owner: payroll, one-time coding error — count
  it as payroll).
- Operating = 0514 debits by bank classification (Gas→fuel, Service &
  Parts→vehicle repairs, Lawn & Garden/Home Improvement/Shopping→supplies,
  Food→meals, Financial→loan interest, Check/Uncategorized→flag).
- Scheduled LOC principal is a financing line below net operating.
- Always show QB vs bank for the same month; the gap is almost all revenue
  timing (QB books cash revenue at Undeposited Funds, bank at deposit).

### Bank account registers (0514 checking, 0535 payroll)
- Histories in `qb-dashboard-output/acct-0514-history.csv` and
  `acct-0535-history.csv` (date, description, debit, credit, status,
  bank_balance, bank_class, kind). Both carry the bank's running balance —
  **use that as the real cash position, not QB's "Checking" account.**
- Transfer descriptions are "Transfer From ####" / "Transfer To ####";
  match the 4-digit tail to the account map.
- **"Intuit" credits into 0514 are QuickBooks Payments customer deposits
  (revenue), not payroll.** "Intuit" debits out of 0535 are payroll.
- LOC draw matching: pair each 7903 "Principal Advance" with a same-amount
  credit in **0514, 0535, or 5875** within ±2 days (prefer rows whose
  description names 7903) → tag `DRAW_TO_<acct>`; do the same for LOC
  payments against debits. Draws matched to 5875 are Wigington Group;
  payments from 5875 are WG repayments. Anything unmatched stays on
  Yarddogs' side and is listed for the owner to place.
- **Do not** assume unmatched = WG (that overstated the receivable by $79K
  before the 5875 register was available).
- WG receivable ledger: `qb-dashboard-output/wigington-group-receivable.csv`
  = $185,638 WG share of the Feb 9 refinance + LOC→5875 draws − 5875→LOC
  repayments. As of Nov 7 2026: **$217,590**. Yarddogs' own LOC share =
  register cumulative − WG receivable (≈ $224,801).
- Account histories also saved: `acct-5875-history.csv` (personal/WG),
  `acct-boa-history.csv` (household, W-2 funded, no LOC activity),
  `loc-7903-matched.csv` (every advance/payment with its matched account).
- The Feb 9 $204,234 is a refinance pass-through (deposit into 5875, same-day
  check out). Not spending.
- **Apr 9 2026 $25,000 LOC advance → 5875** as a $22,900 mobile check deposit
  the same day; Apr 13 5875 → LOC $22,000 labeled "Wigington Group balance
  reduction." Treat as a WG draw; the $22,000 "paydown" was LOC-funded.
  Receivable as of Nov 7 2026: **$242,590**; Yarddogs' own share ≈ $199,801.
- Every "Wigington"-labeled LOC payment came from 5875 the same day. When an
  LOC advance is disbursed by check, it lands in 5875 as "Mobile Deposit" /
  "Regular Deposit", not as "Transfer From 7903" — match on amount ±2 days,
  not on the memo.
- Unknown accounts seen in transfer memos: **2869** (Jan 2026, in/out of 0514
  and 5875) and **4076** (0514 → 4076 $200, Nov 2). Ask for their registers
  when LOC advances remain unmatched ($26,737 as of Nov 7: Jan 29 $9,400 +
  16 small Jun–Nov).
- Same append-only procedure as the LOC CSV when new exports arrive.
- Known as of Nov 6 2026: 0535 is ~85% LOC-funded; ~$35K of LOC draws
  since Jul 1 did not land in 0514/0535; QB Undeposited Funds ($71.7K) is an
  unmatched-deposit backlog, not real cash.

### Inputs to gather (ask the user once if not in context)
- **Accounting basis** of the QB account (`cash` or `accrual`). Critical:
  cash basis means open A/R is unrecognized revenue waiting to land.
- **Open A/R schedule**: amount + expected collection month per project /
  customer. If user gives a lump sum, ask for collection-month guess.
- **Cost-already-paid flag** per A/R item — under cash basis, projects whose
  costs are already in YTD expenses produce near-pure-margin revenue when
  collected.
- **Recurring contract revenue** — combined monthly $ from the locked-rate
  contract book. Used as the floor.
- **Variable book volume** — yard count × visit cadence × current price.
- **Crew config** — daily fully-loaded labor cost, overtime hours, day count.
- **Seasonality** — peak / shoulder / off months for the industry. For
  landscaping in the US Southeast: peak Apr–Sep, shoulder Mar/Oct, off Nov–Feb.

### Method (cash-basis forecast)
For each forecast month `m`:
1. **Operational revenue** = recurring contract revenue + (variable yards ×
   visit cadence × price) × seasonality factor.
2. **A/R collections** = sum of open A/R expected to land in `m` × user's
   collection probability (default 90% if unspecified).
3. **Total cash revenue (m)** = operational + A/R collections.
4. **Variable costs** = operational revenue × YTD variable cost ratio.
   (Do **not** apply variable costs to A/R collections — those costs are
   already in YTD expenses under cash basis. *Do* deduct any pending unpaid
   project costs separately.)
5. **Fixed costs (m)** = YTD fixed costs / YTD months.
6. **Net income (m)** = total revenue − variable − fixed − pending project
   costs.
7. **Ending cash (m)** = beginning cash + net income (+ any financing draws
   the user names).

### Sensitivities to surface
- ±$5/yard on the minimum price.
- ±5% / ±10% A/R collection slippage.
- OT hours/week (current vs. capped).
- One-truck-down scenario (drop ~10% variable + small fixed savings).

### Output
- Month-by-month table: revenue, var cost, fixed, net, cash position.
- A "drivers" panel: top 3 levers by impact, with $ effect.
- A "watch list": specific risks with trigger thresholds (e.g., "if A/R
  collection drops below 70%, June net flips negative").
- For 1-month detail mode, also include: working-day count, daily revenue
  required to hit projection, daily breakeven, and per-yard contribution
  at current and recommended pricing.

## Failure modes

- If `company-info` reports the user is not signed in, stop and tell them to
  authorize the QuickBooks connector — do **not** fall back to the
  pre-auth (`*-generator`) tools, since those need pasted transactions.
- If a section returns an error but others succeed, render what you have and
  note the missing section in the takeaway.
- If the user has not provided transactions in their message and is not
  signed in, never fabricate numbers.

## Notes

- The QB MCP tools return interactive widgets in `stitched` mode — do not
  re-describe what's already visible in the widget; keep narration tight.
- For `unified` mode, never invent figures the tool didn't return. If a
  number is missing, omit that tile rather than guessing.
- The benchmarking tool reads industry from the QB profile; if Industry comes
  back as "Unknown" from `company-info`, prompt the user to set it before
  running the benchmark section (or skip that section).
