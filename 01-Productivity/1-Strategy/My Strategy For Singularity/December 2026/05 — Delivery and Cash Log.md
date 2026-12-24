---
type: strategy-month-module
month: 0
module: delivery-and-cash-log
parent: "[[01-Productivity/1-Strategy/My Strategy For Singularity/Month 0 — December 2026]]"
updated: 2026-12-24
status: active
tags:
  - singularity
  - strategy
  - december-2026
---

> [!important] Latest owner rules · Dec 24, 2026
> Cold outreach is allowed if it is viable, starting with `$0` spend. The owner can build anything that can be done on a computer. Payment counts for December when the client-side payment is confirmed cleared by Dec 31, 2026, 18:00 IST. Payment processors may take a couple of business days to deposit to the bank after that. This note overrides older lines below that ban cold outreach or wait for a bank deposit by Dec 31.

[[01-Productivity/1-Strategy/My Strategy For Singularity/Month 0 — December 2026|← December Hub]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/01 — Goals and Daily Plan|01 Goals & Daily Plan]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/02 — Offers and Pricing|02 Offers]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/03 — Strategy and Leads|03 Strategy]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/04 — Sales Scripts and Closing|04 Scripts]] · **05 Delivery & Cash** · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/06 — Buyer-First Research Plan|06 Research Plan]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/07 — Goals and Work Register|07 Register]]

# 05 · Delivery Checklists and Cash Log

> [!important] Locked offer · Pre-Cutover Security Gate
> Gate Sprint `$2,100` fixed (48–72 hours) or Gate Rescue `$4,500` fixed (up to 10 days). Proof is the Dec 19 `$10,000` Texas online K–12 school pre-cutover security check. Scope, acceptance tests, terms, and evidence live in [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/02 — Offers and Pricing|02 Offers and Pricing]].

> [!warning] Status Thu Dec 24
> **Cleared:** `$0`. **Confirmed buyers:** `0`. **Proof copy:** public in the research repo. The 90-second walkthrough is still missing. The Buyers, Orders, and Payments tables below are empty. Record only cleared bank credits. A Gate Rescue started Dec 24 can finish in January. For December cash, prefer 100% prepay.

Work ONLY on an authorized staging copy or redacted data. Never ask for passwords in messages, run live retries, post to a ledger, or deploy directly to production. The client's owner controls merge, release, and rollback.

---

## Proof assets ready (push `launch-gate-demo/` live first!)

- `04-Business/1-Current-Business/Tools/launch-gate-demo/` (26 files, `before-report.md` NO-GO, `after-report.md` 12/12 PASS, `playwright_smoke.py` 8/8 PASS). **Status: copy is public in the research repo. The 90-second walkthrough is still missing.** Record the walkthrough and confirm the repo link before sending it.
- `Launch-Gate Audit - synthetic example.pdf` — synthetic sample memo for the gate offer.
- `Order check - working example.xlsx` and `Order sync repair - synthetic example.pdf` — adjacent proof assets.
- `04-Business/1-Current-Business/Tools/launch_gate_check.py` (`v1.0.0`), `order_sync_check.py`, `finance_reconcile_check.py` (16/16 PASS).
- `engineer-profile/build_profile_pdf.py` (1-page A4 PDF generator).

---

## Delivery checklists

> [!note]- Pre-Cutover Security Gate checklist (12 checks)
> Record expected result, evidence, status, and owner before requesting `ACCEPTED`:
> 1. Scope and gate owner confirmed · 2. Role permissions across every role · 3. Tenant and row isolation (`RLS`, grants, views, RPC) · 4. Secrets absent from client bundle and git history (`sb_secret_` / `service_role` never in browser) · 5. Auth, redirects, sessions, and MFA · 6. Record ownership and IDOR on invoices, documents, and exports · 7. Server actions, API routes, and input validation · 8. File storage, private buckets, and upload limits · 9. Rate limits, usage limits, and spend controls · 10. Payment webhook signatures, replay, duplicate events, and order state · 11. Error, log, and PII privacy · 12. Hosting config, scanning, backups, rollback, and release settings.
>
> **Pass rule:** Failure on **2, 3, 4, 5, or 10** = NO-GO recommendation. Stop the cutover recommendation. Submit staging PRs with tests, before-and-after evidence, and a walkthrough. Never claim a certified penetration test.

> [!note]- Gate Sprint memo checklist (48–72 hours)
> 1. Written scope names the launch or cutover date, the gate owner, the five surfaces, the price, the rail, and exclusions.
> 2. Access is read-only repo, staging or preview, and synthetic test accounts. No live student, patient, or customer records.
> 3. Five-surface review is complete: authorization and tenant isolation, payment callbacks, secrets and dependencies, hosting and database configuration, monitoring and rollback.
> 4. Every high or critical finding has reproduction steps and an exact file, route, or policy reference.
> 5. Verdict is explicit: GO or NO-GO. If NO-GO, list the blockers that hold the cutover.
> 6. Memo is delivered within 24 hours of finishing the review. The 30-minute walkthrough is booked.
> 7. Working copies and access are deleted within 14 days unless written retention is agreed.

> [!note]- Gate Rescue delivery checklist (up to 10 days)
> 1. Everything in the Gate Sprint checklist is complete.
> 2. Up to 5 critical or high fixes ship as tested pull requests in the buyer's repo.
> 3. Each fixed flow has an automated regression test and a before-and-after result.
> 4. The audit runs from NO-GO to PASS with the fixed blockers closed.
> 5. Retest is complete and the closure memo is delivered.
> 6. The 30-day warranty starts on written acceptance.

> [!note]- Automation & data-pipeline delivery checklist (adjacent work only)
> 1. Lock exact input schema, target output, edge cases, and idempotency test on redacted/sample data first.
> 2. Build deterministic script or workflow with explicit error logs, rate limits, and retry caps.
> 3. Run the identical input twice on staging — prove zero duplicate rows/actions and matching totals.
> 4. Deliver code/JSON, setup doc, test evidence, and a short Loom walkthrough. Owner deploys to production.

> [!note]- AI delegation prompts (human keeps final call)
> **Drafting agent:** “Using only approved material, extract problem, deadline, inputs, exclusions, acceptance test, owner, and price. Mark unknowns. Draft one reply. Do not send it or assume approval.”  
> **Reviewer agent:** “Compare delivered output against original acceptance test and redacted evidence. Recalculate totals independently. List every unmet condition or missing proof.”

---

## Working logs (buyers, orders, payments)

Use short IDs. Never store passwords or bank account numbers here. Never double-count records.

### Buyers

| Buyer ID & channel | Problem & Q-score (`P/U/B/R/D`) | Approver, budget, deadline | Pay date & status | Next action |
|---|---|---|---|---|
| | | | | |

### Orders *(your share after any 15% referral fee)*

| Order ID & buyer | Gross fee & currency | Test, owner, due date | Acceptance / refund status | Hours & referral/rail cost |
|---|---|---|---|---|
| | | | | |

### Payments *(one row per bank event)*

| Date & order ID | Gross & currency | Fees, TDS, or refunds | Bank credit / debit | Amount restricted | Balance due & date |
|---|---|---|---|---|---|
| | | | | | |

---

## Cash reconciliation & Dec 31 month close

Keep three numbers separate:
1. **Gross collected:** Cleared customer payments before fees/TDS, minus refunds. Scores the **$4,200 (₹3,78,000)** goal. Excludes pending wires and screenshots.
2. **Available for new spending:** Net bank credit minus unearned/refundable advances, referral fees owed, and obligations (counted once), minus a 25% planning holdback on earned surplus.
3. **Unrestricted cash for June:** Personal plus wholly owned business balances minus restricted advances, unpaid obligations, taxes owed, debt, ₹1,50,000 move fund, and $6,600 reserve (counted once).

| Dec 31 Close (one currency) | Amount |
|---|---:|
| Personal balance + wholly owned business balance | |
| Less restricted advances, referral fees owed, and unpaid obligations | |
| Less protected reserves still in those balances (incl. ₹1,50,000 move fund) | |
| **Unrestricted cash (or shortfall if negative)** | |

### Month-end summary

| Measure | Actual | Compare against |
|---|---:|---|
| Gross cleared after refunds | | **$4,200 (₹3,78,000 at ₹90/$)** |
| Earned funds available after holds | | Deduct fees, TDS, referral fees, restricted advances once |
| Unrestricted balance at Dec 31 | | Excludes ₹1,50,000 move fund, debt, reserves |
| Qualified buyers / paid gates / live E4 leads | | Count distinct buyers and orders only |
| First Jan 4 action | | Exact buyer, offer, dollar amount, and date |

| Date | Cleared cash | Shipped | Gate status | Note |
|---|---:|---|---|---|
| | | | | |
