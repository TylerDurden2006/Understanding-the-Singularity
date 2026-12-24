---
type: strategy-decision
status: active
updated: 2026-12-22
as_of: 2026-12-21
cash_deadline: 2027-06-30
summary: "Offer choices, competing orders, and payer comparisons."
tags:
  - singularity
  - strategy
---

[[01-Productivity/1-Strategy/My Strategy For Singularity/Preparing for Singularity|Preparing for Singularity]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#Recalculate at every month end|Cash ledger]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 5 — Offer research and buyer evidence|Other offers]]

# What to build and sell before June 30

> [!note] Current business plan
> Use [[04-Business/1-Current-Business/README|Current Business]] for the next action, [[01-Productivity/1-Strategy/My Strategy For Singularity/December 21 decision|offer terms]] for prices and [[04-Business/1-Current-Business/Monthly decisions|monthly decisions]] for switch dates. Dated research and simulations describe earlier assumptions.

**Decision** — Try paid launch reviews and order checks first. Keep only work that earns enough after delivery, collection delays and rework. Use [[04-Business/1-Current-Business/Monthly decisions|monthly decisions]] to decide when to switch. The [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#Monthly cash checkpoints|cash model]] shows how far these offers are from funding the June goal.

**Jump to:** [[#January experiments|January tests]] · [[#J1. Find usage that does not match an invoice|J1 Billing]] · [[#J2. Reduce cost per correct result|J2 Cost]] · [[#Can either test lead to millions?|Scale math]] · [[#Choose among competing orders|Choose orders]] · [[#What I think happens next|Next phase]] · [[#The first thing to build|Operator example]] · [[#How to win the first partner|Partner route]] · [[#Measure the value before asking for a share|Lift test]] · [[#Choose the business before building software|Route table]] · [[#Work backward from unrestricted cash|Reverse math]] · [[#Stop or redirect|Stop rules]]

## At a glance

| Window | Primary move | Gate to advance |
|---|---|---|
| December 2026 | [[01-Productivity/1-Strategy/My Strategy For Singularity/December 21 decision\|Locked Dec 21 v2.0 three-rail plan]]: Launch-Gate Rescue (80%) + Finance & Ops Reconciliation Desk (20%) + direct contracts (≤30 min/day) | Historical conditional Dec 21–31 scenario (assumes modeled outreach volume; not observed odds): P50 `₹0`, P90 `₹15,000`, Mean `₹3,258`, `P(net > ₹0) = 12.74%`; combined 41-day Base P50 `₹84,511/$939`, `89.17%` any cash, `66.41%` ≥₹50,000; cleared INR via IMPS/NEFT or Skydo screened by Dec 23. Budget new commitments only from earned cash actually available after holds; keep protected money untouched. No forced quota; count only qualified invited eligible paid work. |
| January 2027 | [[01-Productivity/1-Strategy/My Strategy For Singularity/Month 1 — January 2027\|Locked Jan v2.0 three-rail plan]]: Launch-Gate Rescue (80%) + Finance & Ops Desk scale tier (20%) + direct contracts (≤30 min/day); HubSpot inbound referral only (no active selling quota; target `2026.03+`/`2026.09`, never `2025.2`) | Historical conditional Jan scenario: P50 gross `$916`, P50 spendable `$664`, Mean spendable `$821`; `P(spendable ≥ $2,200) = 5.16%` Base (`93.40%` Optimistic), a right-tail stretch outcome, NOT a base-case budget floor; Feb 1 HubSpot cutoff. 192 operating hours from Jan 4 (208 theoretical from Jan 1 only if Jan 1–2 worked). |
| Feb–Jun 2027 | [[01-Productivity/1-Strategy/My Strategy For Singularity/Hubs/2 Month-by-Month Plan\|Open the active month]] | Evidence from the last cleared payment — never assume rollouts |
| Reserve | Heating/cooling operator example (`B1` deferred M9–15+) | Only open after `$75k–$100k+` cash + onshore partner |

## January experiments

> [!warning] Historical research only (December 20). The active January plan is the locked v2.0 three-rail plan in [[01-Productivity/1-Strategy/My Strategy For Singularity/December 21 decision|December 21 decision]]. Standalone `A3`, `B4`, `J1`, `J2`, and the `$500` stack are not active January lanes.

**Historical December 20 update:** Standalone `J1` (`$500` metered billing) and `J2` (`$750` AI FinOps) are **retired as standalone offers** after 2026 M&A absorption (Stripe/Metronome, Adyen/Orb, Salesforce/m3ter, Airwallex/Leapfin, Flexera/ProsperOps, Palo Alto/Portkey, Helicone maintenance mode, LiteLLM PyPI attacks). They were folded as **Tier-0 DuckDB/Python modules (`<3%` API COGS)** inside `A3` Cross-System Exception Forensics and `B4` on-camera proof research. That plan is superseded by the locked two-lane plan. See [[01-Productivity/1-Strategy/My Strategy For Singularity/Dec-Jan Live Research and Execution Pack#5. January 2027 Track A vs Track B decision matrix|the historical Track A vs B decision matrix]].

Keep the December winner available for cash. If neither December offer sells, take the best current funded request to protect bills.

### J1. Find usage that does not match an invoice

> **Status (Dec 20, 2026):** Retired as a standalone `$500` offer. Preserved below as the **Tier-0 DuckDB billing tie-out module** inside `A3`.

**First search.** Check the [Stripe partner directory](https://stripe.com/in/partners) for billing integrators. Look on their own pages for subcontracting, metered pricing migrations, or client launches. Search open briefs for “usage billing reconciliation”, “metered billing migration”, and “subscription invoice mismatch”.

An [earlier subscription repair brief](https://www.my.freelancer.com/projects/stripe/fix-stripe-subscription-issues-quickly) asked for full implementation. Decline production builds outside proven competence.

**Offer.** Ask the delivery lead for a paid, read-only close check on one product, one pricing rule, and one closed billing period. Test **`$500`** for up to 100 anonymized account totals. Confirm budget and approver before asking for data.

> When is the next invoice close? Can your team compare its expected usage with the draft charges? I can return a reconciled copy, exceptions and a rerun test for one period. Who can approve a paid check and a second account if it passes?

**Test method.**
- Start from an authorized list of eligible accounts independent of the invoice export. Missing invoices vanish from invoice-only samples. [The Onfido case reported by m3ter](https://www.m3ter.com/guides/a-guide-to-revenue-leakage) describes accounts missed when pricing was absent.
- Use anonymized keys and approved local copies covering quantities, rates, credits, cutoffs, and invoice totals. Confirm exempt, inactive, and free accounts.
- Ask the buyer to hold back one known exception. Recalculate expected charges independently and match each row once.
- Separate duplicates, missing records, overcharges, and undercharges. Resolve timing and rounding first. [Stripe warns that recent events can take time to appear](https://docs.stripe.com/billing/subscriptions/usage-based/recording-usage). Never call timing gaps recovered money.

**Flat-rate example.** Usage is 100 units at `$2`. A `$20` credit leaves `$180`. A `$160` draft shows a `$20` gap. If 10 units belong in next period, the gap disappears.

**Pass.** Buyer reproduces totals, confirms the exception, and accepts the report. Zero live charges or legal claims. If internal checks catch everything on time, retire J1. On a paid repeat, quote a capped batch by account count and complexity.

### J2. Reduce cost per correct result

> **Status (Dec 20, 2026):** Retired as a standalone `$750` offer. Preserved below as the **Tier-0 deterministic replay module** inside `A3`.

**First search.** Find paid software operators with a usage spike, repeated API calls, or failed retries. Search “duplicate API calls”, “LLM cost per request”, and “cloud cost audit”. Ask a managed service provider who owns the bill.

- [A SaaS request describes repeated calls](https://www.freelancer.com/projects/saas/saas-cloud-cost-optimization-specialist) with a modest budget.
- [An architecture request demands real production experience](https://www.freelancer.com/projects/postgresql/aws-architect-needed-for-infrastructure).

Screen both conditions before pitching.

**Offer.** Test **`$750`** for one replay of up to 100 approved historical cases in a buyer-funded sandbox with a spend cap. Compare one change (such as removing duplicate calls) against the cheapest working baseline.

[ProsperOps charges against measured savings](https://help.prosperops.com/how-does-prosperops-bill) in cloud purchasing. That supports the mechanism only — buyers still must approve a fee for this task. Deployment needs separate approval.

> Which workflow got more expensive per completed customer job? Can we test the same cases against the current configuration and one cheaper version? I will report cost per accepted result, errors and response time. Who can authorize the test and the next rollout?

**Pass.** Freeze quality, latency, critical failure, and cost limits first. Keep hidden cases. Count rejected runs, retries, and human repairs. Replay via a second process. One critical error blocks deployment.

**Counterexample.** Baseline spends `$100` for 95 accepted results (`$1.05`/each). New version spends `$80` for 75 (`$1.07`/each). Reject it — and reject any run failing the quality bar even at lower cost.

Count cash savings only on variable usage that changes before settlement. Compare against the cheapest feasible alternative and deduct migration and review once. [AWS already recommends changes](https://docs.aws.amazon.com/cost-management/latest/userguide/cost-optimization-hub.html) and [accounts for discounts](https://docs.aws.amazon.com/cost-management/latest/userguide/coh-estimated-monthly-savings.html). Get a paid repeat before building monitoring tools.

### Which opportunity can grow?

For every buyer, get **one authority, one number, and one date**: who signs expansion, how many units they fund, and when cash clears.

| Route | Illustrative check on scale | What changes the decision |
|---|---|---|
| J1 · Paid account checks | At `$500` per check, the [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#What the target requires\|43% retention example]] requires 9,427 checks. A partner with 100 checks can authorize only `$50,000` | A larger batch with staged acceptance or a license with real minimum orders. Count paid stages only as earned |
| J2 · Paid cost comparisons | At `$750` per test, even 100 tests give just `$75,000` in fees | A measured gain on a large bill plus a contract for a share of realized savings |
| Existing operator | A network may introduce many crews yet control none of their budgets | Reopen only with a funded operator, spare slots, usable records and a credible comparison |
| License or distribution agreement | A large installed base can yield zero sales | Seek an enforceable minimum, acceptance dates and evidence of actual use. Check whether the platform can bundle the same result |

### Can either test lead to millions?

**Neither small test is a plan for millions.** Each searches for a payer controlling a far larger problem. Compare against [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#What the target requires|the illustrative `$4,713,024` fee requirement]] using favorable, unverified assumptions.

| Example after a successful pilot | Fee I could earn | Eligible volume needed for the full target |
|---|---|---|
| J1 · 1% of billings represents genuinely additional net collections. I keep 20% of that improvement | 0.2% of eligible billings | About `$2.36 billion` in billings |
| J2 · My change saves two additional percentage points after the buyer’s own fix. I keep 20% of that improvement | 0.4% of eligible spending | About `$1.18 billion` in spending |
| Fixed rollout · I keep `$50,000` per accepted agreement after partner shares | 95 agreements under the illustrative cash model | About 12.88 hours of my time per win, including failed bids and repairs |

If a partner takes half my share, double the required volume in rows 1–2. Fixed fees skip long measurement windows, yet still need budget and proof.

**Ask before building.** “How many accounts can you put under one paid order? What is the maximum you can approve for an accepted rollout? Who pays my fee, and which payment run can include it?” Introductions without signing power carry zero rollout volume.

**Decision by January 31.** Record largest supported fee, authorized units, remaining hours, and dated bank credit for each route. Calculate a post-cost ceiling. If small, keep the route for cash only and seek a distributor buying minimums directly.

- **If both fail** — Approach a distributor with a contractual rollout deadline. Ask which tasks stay unfilled and how many sites one signer controls. Require a paid stage.
- **When a model changes** — Rerun the buyer baseline. Drop repeats it beats. Rerun hidden tests before quoting batches. If zero digital edge remains, test operator capacity rights.

## Which opportunity deserves the next test?

Look for a current request, spending authority, amount at risk, and credible bank date. Use small paid tests to resolve missing facts. Never weight untested deals equal to accepted invoices.

### Choose among competing orders

1. **Protect accepted obligations.** Put bills, approvals, job costs, and bank credits on one timeline. Reject mixes needing personal debt or protected cash.
2. **Close the earliest shortfall.** If no mix covers essentials, seek earlier paid stages, buyer-paid inputs, or another buyer. Keep remaining gaps visible.
3. **Stress-test `$2 million`.** Among feasible mixes, test what survives a 30-day delay, one missing payer, and an early AI substitute. Prefer resilient mixes.
4. **Rank repeatable work by cash per personal hour.** Include lost bids, review, and rework. For one-off jobs, count total cash earned in remaining hours.

**Why a fast job can lose.** One buyer offers `$400` for 2 hours. Another offers `$1,500` for 10 hours (both net). With 10 hours left and no other work, the second adds `$1,100` more despite lower hourly rate. Take the first only if it covers a bill due tomorrow. Five copies of job one need five real orders.

| Candidate | First evidence to request | What to sell now | Reason to stop |
|---|---|---|---|
| Urgent digital work | A live request I qualify for, approval time and payment route | A bounded correction to a file or workflow | It cannot clear before the bill it was meant to fund |
| Agency or operator network | Masked counts of unresolved cases, spare capacity and funded locations | One paid check of a failure the built-in system missed | No reproducible failure, no permission or too little total volume |
| Software vendor with a large recurring bill | Authorized usage, invoices, existing discounts and quality targets | A paid comparison of cost per correct result on a sample | Savings disappear against the best available alternative or take too long to measure |
| License or transaction rights | Permission to resell, named buyers and enforceable payment terms | One accepted deployment or an earned share of completed work | A listing, audience or option has no funded minimum or timely payout |

**Reserve candidate: heating and cooling.** Cheap to demo on fake data, yet [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 5 — Offer research and buyer evidence#Where buyers have named a problem|related briefs]] show zero purchases of this exact check from me. Run [[01-Productivity/1-Strategy/My Strategy For Singularity/December offers|December]] and [[#January experiments|January]] tests first.

### Compare the two largest credible opportunities

Compare any reserve operator route against software savings using real payer limits. For J1, count only incremental collections after credits, cutoffs, disputes, and costs. See [[#Can either test lead to millions?|the three volume tests]].

1. **Operator network.** Multiply eligible demand by measured completion lift (estimate only). Cap gains at spare slots. Subtract refunds, displaced jobs, and program costs before my share. Count settled work only.
2. **Software vendor.** Compare equal work and quality against the cheapest workable alternative. Subtract migration and review before my fee. Exclude fixed costs. Apply my share to positive, measurable savings only.
3. **Compare both.** Cap fees at authorized budgets. Deduct my costs and obligations. Compare against [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#Keep one record per order|the remaining gap]] and displaced work. Count shared accounts once.

**Hypothetical worked comparison.**
- Operator: 10,000 eligible quotes, 150 spare jobs max. At `$2,500` extra contribution/job and 10% share → **`$37,500` cap**.
- Vendor: `$2M` eligible spend. Own tools save 8%. Mine saves 10% (`$40,000` extra). At 20% share → **`$8,000` cap** before costs.
- Combined **`$45,500`** leaves most of the target unexplained.

**Decision rule.** Log bounded caps honestly. If combined opportunities fall short, pursue a larger budget owner now. Never extrapolate a small buyer into a large one. Spend zero cash on speculative builds.

## What I think happens next

Cheaper agents lower setup value while helping me test more accounts. Whoever controls customer requests, permissions, crew schedules, and payment records keeps most gains.

| Observation | What to offer next | What ends the offer |
|---|---|---|
| Staff still move records by hand | Reconcile one file and list unresolved cases | The buyer imports cleanly without help |
| AI can build the workflow | Test a real transfer across two systems and repair exceptions | The standard feature passes the same test |
| The buyer already runs its own agent | Test whether a specific change increases paid jobs at the same cost | No extra profit after displacement, fees and repairs |
| AI can do the whole digital job | Use a contractual right to supply demand or reserve a service slot. Earn only on accepted transactions | No rights, no spare capacity or no independent payer |

If the last step disappears too, collect owed cash. Accountability can stay inside the operator.

## The first thing to build

**Operator case only.** Run [[01-Productivity/1-Strategy/My Strategy For Singularity/December offers|December]] or [[#January experiments|January]] tests first. Show these six **fictional** rows only when a buyer has a matching problem.

| Quote | Estimate file | Other record | Expected action |
|---|---|---|---|
| Q01 | Open | No owner, eligible for review | Assign to a person for review |
| Q02 | Open | Appointment exists | Suppress further reminders |
| Q03 | Open | Payment recorded | Flag the stale status. Reconcile payment |
| Q04 | Open | Same job as Q01 | Flag duplicate. Keep both source IDs |
| Q05 | Open | Contact permission withdrawn | Block contact |
| Q06 | Open | Two conflicting job IDs | Hold for manual review |

**Acceptance test.** Account for all six rows once. Treat `Q01` and `Q04` as one job. Keep all source IDs, flag all six decisions, and send zero messages. On an authorized copy, add one normal case and one hidden buyer example. Return corrected copy, exceptions, totals, and a replay guide.

**Offer to test.** “I can compare one estimate export with your booking and payment records. You get a corrected copy and a list of cases your team needs to decide. Can you fund one small batch and check it against your own examples?”

Price experiments: **`$100`** for up to 50 rows across two exports, or **`$500`** for one sandbox correction and test. Exclude live messaging and missing access. If delivery eats the margin, finish fixes and decline repeats at that price.

## How to win the first partner

**Contractor alternative only.** Apply the same permission and payment checks to other partners.

1. Search open briefs for “CRM cleanup”, “estimate follow up”, “HighLevel testing”, and “booking workflow repair”. Confirm live project, decision maker, deadline, location rules, and payment route.
2. Check agencies in [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 5 — Offer research and buyer evidence#What the new evidence changes|provider directories]] via open calls or permitted applications. Listings alone grant zero permission to pitch.
3. Match one example to a stated problem. Request a masked export, test account, funded milestone, and acceptance date. Leave regulated work and live contact to the operator.
4. After acceptance, ask which other account shares the fault, how many are affected, and who controls budget. Secure a paid repeat before building software.
5. If the agency keeps the client, lock scope, payment dates, audit rights, refunds, and a nonexclusive trial. Reject unauditable fees.

**Early stop rules (not market stats):**
- After ten distinct eligible approaches without a qualified conversation, check fit and visibility. In January, drop the source at fifteen without a qualified conversation. Apply the January 9 switch independently.
- **5 real talks, 0 funded tests** → Ask what they use today and change one variable.
- **2 paid trials, 0 repeats** → Stop investing in reusable systems.

## Measure the value before asking for a share

Charge a fixed fee first. Agency project budgets differ from operator gain-share agreements. If either side refuses records or terms, set the bonus to zero.

1. Lock eligibility, baseline, costs, refunds, split, and end date in writing. Allow time for completion, cancellations, buyer payment, disputes, and bank credit.
2. Group quotes by customer and job. Randomly assign comparable groups to normal or changed process. Count all assigned customers, including non-replies. Operators control contact and opt-outs.
3. Measure cleared receipts minus direct costs and refunds per assigned customer. Multiply the difference by changed group size. Deduct program costs and displaced jobs once.
4. Check whole-branch output too. Shared crews turn gains in one group into losses in another. If unreliable, keep the fixed fee only.
5. Freeze minimum lift, sample size, and decision date upfront. Never extrapolate from one big job or short window. Exclude slow tests from June.

**Sample-size example.** Baseline closes 20/200 (`10%`). Change closes 26/200 (`13%`). Observed gap: `+3` points. Rough 95% interval spans **`−3.2` to `+9.2` points** (`0.03 ± 1.96 × √[(0.10 × 0.90 + 0.13 × 0.87) ÷ 200]`). That still allows a loss.

**Displacement counterexample.** Six jobs at `$1,000` contribution look like `$6,000` gain. If crews displaced six equal jobs, net gain is `$0`. Even on true `$6,000` gain, a 20% fee pays `$1,200`, or `$600` before costs if split 50/50.

**Profit split vs revenue split.** On `$1,200` revenue and `$400` cost, half of profit pays `$400` each. Half of revenue minus all `$400` cost leaves me `$200`. Always compare dollars kept, time, and risk.

## Choose the business before building software

| Route | Source of money | Why pursue or defer | Evidence that changes the choice |
|---|---|---|---|
| Urgent file correction | A buyer with a blocked deadline | Easy to demonstrate. Check the actual time to payment | Switch if the alternative covers bills and leaves more total cash by June |
| Contractor agency rollout | Existing client contracts | Alternative repeat test after a funded operator trial | Test a second account. Expand only within measured margin and review capacity |
| Paid jobs through an operator | Incremental job profit | Crews can still be scarce. An operator can also use AI and keep all the gains | Require verified lift, available crews and payment records |
| License a reusable check | A platform or agency with many accounts | Low marginal effort. Built-in software can copy it | Require rights, a minimum paid order and real usage before product work |
| Supply qualified customer demand | Buyers paying for exclusive, eligible requests | Harder to copy with genuine distribution. I start without traffic | Require a partner with permission, existing traffic and funded capacity. No speculative ads |
| Reduce AI or cloud costs | Owner of a large recurring bill | Strong alternative where a buyer can measure a saving. Existing tools compete | Switch for authorized billing data, a funded trial and savings beyond automated tools |
| Operate a physical service directly | Paying customer for completed work | Equipment, staff, quality and settlement can absorb the entire margin | Require funded demand, covered costs, qualified delivery and a better return than partnering |

### What a large sale must be worth

Test large buyers from the very first relevant call. Ask how much volume sits under their authority, and pair one paid sample with a conditional batch price.

**Return-hurdle math.** If a software buyer needs `4×` return before fees:
- Direct `$250,000` fee needs **`$1M`** in benefit.
- Through a 50/50 partner, the buyer pays `$500,000` — needing **`$2M`** in benefit.

**Could either route fund `$4,713,024` in accepted fees?** (Assumes zero partner cut, equal costs.)
- **Operator.** At `$250`/extra job → `18,853` extra jobs → `~377,060` eligible quotes at 5-point lift → **`126` networks** at 150 spare jobs each.
- **Software.** At `0.4%` of eligible spend → **`$1.18B`** in spend → **`590` buyers** at `$2M` each. Exclude locked annual commitments.

Use these bounds before building. Small orders still pay cash. Large claims need real reach.

### Test a large channel without waiting for small jobs to scale

Check [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 5 — Offer research and buyer evidence#Three routes to larger orders|agency, vendor, and marketplace access]] alongside the first cash job.

> How many locations can you authorize under one agreement? How many eligible quotes, spare appointments and paid jobs did those locations have last month? Who can approve a second batch? What fee can they authorize? When will it reach the bank?

Advance as soon as evidence arrives (month labels are review dates):

1. **January · Reach.** Find an open supplier route and named payer. Zero permission equals zero value.
2. **February · Terms.** Lock pilot fee, acceptance test, per-account price, and payout wait. Nonbinding options stay in upside only.
3. **March · Capacity.** Set max fee per branch from paid results. Multiply by authorized, deliverable branches only.
4. **April · Commitments.** Seek funded group orders with separate acceptance dates. Count individual member wins separately.
5. **May and June · Settlement.** Prefer completed stages to annual prepayments. Strip balances tied to delivery or refunds.

**Worked rejection.** A network advertises 1,000 locations, controls 100, and only 40 have spare slots. At `$500`/location, ceiling is `$20,000` (`$40,000` across two rounds). Reaching `$5M` requires 125 networks. Keep as a cash job only.

## Work backward from unrestricted cash

Four independent checks against the [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#What the target requires|`$5M` example]] (all prices hypothetical):

- **Transaction share.** At 10% share → `$50M` added contribution → `20,000` extra jobs at `$2,500` → `400,000` treated quotes at 5-point lift (plus controls).
- **Licensing.** At `$100`/location/month → `50,000` paid location-months (`~16,667`/month across 3 months, or `25,000` across April–May).
- **Large releases.** At `$250,000` net after partners → `20` accepted orders. Two buyers at one order each cap at `$500,000`.
- **Savings share.** At 20% share → `$25M` saved → `$250M` eligible spend at 10% extra savings.

**Conclusion.** A small agency earns proof and cash. Reaching `$2M` requires an unusually large distributor, budget, or transaction stream. Keep the target marked unsupported until signed orders exist.

## Monthly decisions and cash requirements

Use [[01-Productivity/1-Strategy/My Strategy For Singularity/Preparing for Singularity#Month-by-month money plan|the seven decisions]] and [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#Monthly burden at that price mix|the monthly cash test]]. Keep [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#Recalculate at every month end|the bank ledger]] separate.

## Stop or redirect

If operators lack capacity or data, retire that path. Compare [[#January experiments|J1 and J2]] against live cash work. If agencies lack repeat volume, pursue funded software cost tests or another buyer with real demand. Use [[#Choose among competing orders|the order comparison]] to protect cash and report gaps honestly.

Earlier analysis lives in [[01-Productivity/1-Strategy/My Strategy For Singularity/Archive/The June decision — What to build and sell — digital scenario (2026-12-17)|the December 17 comparison]].
