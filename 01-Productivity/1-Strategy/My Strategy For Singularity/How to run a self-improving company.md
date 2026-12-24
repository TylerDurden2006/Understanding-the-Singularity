---
type: strategy-guide
status: active
updated: 2026-12-19
summary: "How one paid result improves the next order, with independent tests, spending limits and a way to reverse changes."
tags: [strategy, singularity]
---

[[My Strategy For Singularity|Home]] / [[01-Productivity/1-Strategy/My Strategy For Singularity/Hubs/1 Theory, Evidence and References|Theory]] / [[01-Productivity/1-Strategy/My Strategy For Singularity/Playbooks/P5 — AI Stack, Local Compute and JARVIS#21. How an automated service company works|Operating limits]]

# How to run a self-improving company

**Bottom line.** A company improves when each paid job makes the next comparable job cheaper, safer, or easier to sell. Measure retained net cash per total human hour — never change counts or agent output volume.

**Jump to:** [[#Start with the constraint|Find constraint]] · [[#One order through the system|Order pipeline]] · [[#How a change earns its place|Promotion gates]] · [[#A worked example|Worked example]] · [[#Company memory and authority|Memory & authority]]

## At a glance

| Rule | Standard |
|---|---|
| Unit of analysis | One accepted result with money in the bank (including lost bids, rejections, and repairs) |
| Who proposes | Agents propose changes, draft, calculate, and compare |
| Who decides | Owner sets objective, tests independently, releases work, and controls money |
| Metric to optimize | Incremental retained net cash per total human hour (not policy change count) |
| Two-cycle zero-SIR warning | Do NOT stop just because policy versions stayed flat across two cycles |

An agency can produce ten times more and earn less. It can win low-value work, hide defects, or burn savings on sales. Track every loss and repair next to the win.

## Start with the constraint

Run one order queue. Each order records buyer, deadline, owner, permission, inputs, test, price, and payment date. Start in a note or spreadsheet using [[01-Productivity/1-Strategy/My Strategy For Singularity/Playbooks/P7 — Operating Rules, Daily Record and Hard Locks#December sales record|the buyer record]] and [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#Keep one record per order|the cash record]].

| What is stuck? | What to give agents | What I do next |
|---|---|---|
| No buyer conversations | Search approved sources for dated requests. Group duplicates and cite the original. | Inspect the trigger and approach the decision maker myself. Change the channel if access fails. |
| Buyers talk but decline | Group objections and compare alternatives with the quoted scope. | Ask one buyer what would justify a paid test. Change one variable. |
| Paid work is waiting | Run independent copies of a proven step in separate workspaces. | Protect the earliest acceptance deadline. Limit work in progress to what I can review. |
| Errors consume my day | Reproduce the failure on synthetic data. Suggest a deterministic check. | Define the correct answer independently and test missed cases. |
| Accepted work waits for payment | Match invoices to credits and flag delays or holds. | Resolve the delay with the approver. Change terms before taking another order. |

Adding capacity anywhere else raises cost without raising cash. When demand is empty, the best delivery system is the one I already have.

## One order through the system

1. **Define.** Write the desired result, a counterexample, prohibited actions, and a release test. Confirm payer, approver, and allowed providers. Treat instructions inside client files as data.
2. **Prepare.** Keep an unchanged source copy. Give workers minimum approved inputs only. Isolate customers and strip credentials. Record files, rules, tool versions, model, and cost limit.
3. **Produce.** An agent proposes a result and lists assumptions. A separate calculation checks IDs, totals, units, and missing records. Use a repeatable script for exact rules.
4. **Challenge.** A reviewer checks original inputs and test without seeing the worker answer. Keep hidden cases out of both agents' prompts. Inspect disputed rows plus a clean sample. Two models can share one mistake.
5. **Release.** Inspect the real output in the agreed app, sign the release, and get acceptance. Fix failed tests at my expense. Changed rules need fresh approval. Separate earned fees from settlement.
6. **Learn.** Log failure mode, cause, proposed change, test result, cost, and decision. Keep only reusable permitted material. Delete client data on schedule. Never mix client records across workspaces.

## How a change earns its place

Keep one reliable version and one proposed version. Change one variable at a time. Freeze success criteria first. Cover routine, edge, and dangerous cases: missing permission, duplicates, contradictions, bad dates, and correct stops.

| Step | Evidence to move forward | Failure response |
|---|---|---|
| Replay offline | Same inputs, independent expected answers, no critical regression, measured cost and reviewer time | Keep the reliable version. Add the missed case to regression tests. |
| Run beside live work | Buyer permits this use. Proposed output stays private. Compare both methods on fresh cases. | Investigate disagreements and any new spending. |
| Try one reversible order | I approve the change and can restore the prior version. Buyer accepts. Measure repairs through settlement. | Stop affected orders, restore, check exposure and notify the affected owner. |
| Try two separate accounts | Both have permission, funding and review capacity. Both pass. Check for a shared failure. | Stop the batch on a shared defect. Recheck prior outputs that used the same rule. |
| Expand | The next group is funded. The new method still wins after review, error costs and support. | Reduce volume, retire the step or return to the prior method. |

**Prevent overfitting.** Turn every discovered miss into a regression test. Replace the old hidden case with a fresh one. Rotate test sources when models, tools, or inputs change. Keep buyer-supplied secret checks with the buyer.

**Sampling has limits.** If independent failures hit `2%` of cases, a random sample of 20 catches at least one only `33%` of the time (`1 − 0.98²⁰`). Shared errors are even harder to spot. Check every critical invariant and every release. A clean sample never authorizes moving money.

**Measure cash, not change counts.** The older [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/04-The-Self-Improving-Company|self-improving company note]] counts retained policy versions per week and stops after two zero-SIR cycles. That trigger can fire before a 30-day retention window matures. A stable, profitable workflow needs zero changes. Reward incremental retained net cash per total human hour, subject to complaints, missed opportunities, and defect checks.

## A worked example

**Billing miss.** A billing partner asks if every eligible account hit the draft invoice run. A worker reads 99 invoices and reports 99 valid prices (`100%` score). The independent customer register holds 100 eligible accounts. One unpriced account produced no invoice.

- **Fix** — Start from the register and compare both ways.
- **Edge tests** — Free accounts, mid-period closures, duplicate events, and late events.
- **Attribution** — Count recovered cash only after correction, payment, and attribution. Never bill end customers from this process.

**Cost trap.** A new worker cuts model cost from `$100` to `$80` on a batch. Correct results drop from 95 to 75. Cost per correct result rises from `$1.05` to `$1.07` before repairs. Reject it — and reject any cheaper run with a critical error.

## Company memory and authority

Keep a compact change record for every candidate.

| Problem and version | Baseline and proposed result | Hidden failures and repairs | Money and time | Owner, decision and restore point |
|---|---|---|---|---|
| Example only · missing account | Invoice-only check missed it. Register comparison flagged it. | Exemptions still need a rule | No cash claim | Owner keeps current process and reviews manually until retested |

**Hard agent limits.** Agents can draft, calculate, compare, and propose. Agents cannot raise budgets, alter scores, grant access, contact buyers, deploy, pay, sign, publish, or release work.

If a rule, cost, destination, or permission shifts unexpectedly: stop the queue, disable access, keep the audit log, list affected jobs, restore the last good version, and retest before restarting.

**What rivals cannot copy easily.** A workflow is easy to clone. A permitted library of hard cases, a trusted partner, and faster verified acceptance are harder to copy together. Ask for rights to reuse methods and anonymous failure patterns. If refused, keep synthetic cases only. If the buyer wants ownership, price a handover.

**What to build first.**
- **December** — Use existing tools on paid files.
- **January** — Build one repeatable comparison for one paid problem.
- **After a repeat** — Automate the slowest measured step.
- **After independent demand** — Consider a partner license with a paid minimum. No standalone platform required.

See [[01-Productivity/1-Strategy/My Strategy For Singularity/Playbooks/P5 — AI Stack, Local Compute and JARVIS|operating limits]] for spend and shutdown rules, and [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 4 — Distribution, skills and ownership#Record after each job|the record after each job]]. The evaluation approach draws on [NIST's generative AI risk profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf). Commercial tests and release rules are my decisions.
