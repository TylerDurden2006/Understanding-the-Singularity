---
type: strategy-month-module
month: 0
module: offers-and-pricing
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

[[01-Productivity/1-Strategy/My Strategy For Singularity/Month 0 — December 2026|← December Hub]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/01 — Goals and Daily Plan|01 Goals & Daily Plan]] · **02 Offers & Pricing** · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/03 — Strategy and Leads|03 Strategy]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/04 — Sales Scripts and Closing|04 Scripts]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/05 — Delivery and Cash Log|05 Delivery & Cash]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/06 — Buyer-First Research Plan|06 Research Plan]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/07 — Goals and Work Register|07 Register]]

# 02 · Offers, Pricing and Payment Rails

> [!important] Locked offer · Wed Dec 23, 2026 · **Pre-Cutover Security Gate**
> **Bleeding-neck problem:** an app rebuilt fast, by an outside firm or with heavy AI help, must pass an independent security check before a hard launch or cutover date inside 14 days. A vendor contract, partner agreement, board, or enterprise review blocks go-live until the check is done.
> **Proof:** Dec 19 Upwork post from a Texas online K–12 school. Stated **`$10,000` fixed budget**. "Urgent pre-launch security check (Dec 26–Jan 2)" with cutover before Jan 4, 2027. "This is required by our vendor contract and by our agreements with partner school districts." Award intended within 48 hours of posting.
> **Promise:** deliver an evidence-backed go/no-go security memo in 48–72 hours. In the Gate Rescue tier, ship tested fixes that turn NO-GO into PASS before the date.
> **Price:** **`$2,100` fixed** (Gate Sprint, 48–72 hours) · **`$4,500` fixed** (Gate Rescue, up to 10 days).
> **Goal math:** `2 × $2,100 = $4,200`. One `$4,500` sale clears the target.

> [!warning] Why this replaces the earlier "AI-App Emergency Rescue" framing
> The earlier offer did not pass the strict bleeding-neck test at `$2,000+`. The urgent live-fix posts found on Dec 16–23 were low-budget, closed, or saturated: a Dec 20 Upwork Christmas-coverage role at `$15–$30/hour` with 50+ proposals, a Dec 17 Freelancer emergency booking-site post closed with 238 proposals, and a detailed Emergent-app repair whose listing budget was `₹1,500–₹12,500`. Meanwhile the `$2,000–$5,000` AI-app posts named rebuilds, migrations, or new builds without a stated deadline or active loss. Keep those as ordinary January work. Do not call them bleeding necks.

---

## The bleeding-neck problem

A fast-rebuilt app reaches a fixed go-live date, then a vendor, partner, board, or enterprise buyer requires an independent security sign-off first.

- **What bleeds:** without the independent check, the cutover or launch cannot proceed on the promised date. High or critical findings in role authorization, tenant isolation, payment callbacks, secrets, or deployment configuration can stop the launch after the date is announced.
- **Who feels it:** a founder, CTO, school, agency, or operator who already has a contract, board date, partner commitment, or paid launch traffic that depends on the go-live.
- **What it costs to wait:** a slipped cutover, broken vendor or district commitments, a lost launch window, paid traffic pointed at a launch that cannot happen, and emergency rework after the gate fails.
- **Why a generic checklist does not stop it:** the gate needs an independent reviewer who can hand over a written go/no-go memo with reproduction steps that the vendor, board, or partner can accept. For buyers who need the blockers gone before the date, the fixes must ship and pass a retest.
- **Honest boundary:** this offer is a code, configuration, and focused manual security review plus fixes. It is not a certification-backed penetration test or a compliance opinion. When a buyer requires OSCP, CREST, ASVS, HECVAT, SOC 2, or HIPAA attestation, say so and decline or bring a certified partner.

### Bleeding-neck test

| Test | Requirement to sell | Evidence from the Dec 19 buyer post |
|---|---|---|
| Acutely conscious pain | Buyer states the gate and why the date is fixed | "Urgent pre-launch security check (Dec 26–Jan 2)" for a site rebuilt by an outside firm |
| Immediate urgency | Dated consequence inside 14 days | "We are cutting over to the new site before January 4, 2027". "We decide the cutover date based on it". "We intend to award within 48 hours of posting" |
| Low price sensitivity | Stated fixed budget at `$2,000+` | "`$10,000` total, fixed price, paid by milestone". Expected split: about `$2,500` Phase 1, `$6,000` Phase 2, `$1,500` retest |
| Tourniquet, not vitamin | The check is a required gate, not a nice-to-have | "This is required by our vendor contract and by our agreements with partner school districts" |

> [!warning] Hard qualification rule
> Quote this offer only when the buyer states a dated launch, cutover, or security gate inside 14 days, or an active revenue or launch loss, plus a stated budget of `$1,500` or more. If the buyer only wants a general audit after the date, or has not named a budget, treat it as a normal January project and do not call it a bleeding neck. Do not invent a deadline.

---

## The offer

### Tier 1 · Gate Sprint · `$2,100` fixed

- **Trigger:** a hard launch or cutover inside 14 days, and an independent security check is required before go-live.
- **Terms:** 50% upfront (`$1,050`) and 50% on delivery of the accepted memo. 48–72 hours from cleared funds and access.
- **Response:** first reply and triage within 2 business hours during working hours. Out-of-hours coverage is quoted separately.
- **Deliverables:**
  1. 30-minute scope call and access checklist. Read-only repo, staging or preview environment, and synthetic test accounts. No live student, patient, or customer records.
  2. Five-surface review:
     - Authorization and isolation across every role, tenant rows, IDOR on invoices, documents, and exports, plus Supabase RLS policies and grants.
     - Payment callback and webhook flows: forged signatures, replays, duplicates, out-of-order events, tampered amounts, and order or entitlement state.
     - Secrets and dependency hygiene in the repo and its history, environment files, and client bundles.
     - Hosting and database configuration: Vercel, Neon, or Supabase firewall, region pinning, access, spend controls, and backups.
     - Monitoring, automated scanning, uptime alerts, and the rollback path.
  3. Written go/no-go memo ranked by severity. Every high or critical finding has reproduction steps and fix guidance. Delivered within 24 hours of finishing the review.
  4. 30-minute walkthrough with the buyer and their developer.
- **Scope cap:** one app, up to 15 hours, 48–72 hours from cleared funds and access. This tier is a review and memo. Fixes move to Tier 2.

### Tier 2 · Gate Rescue · `$4,500` fixed

- **Trigger:** the launch or cutover is inside 14 days and the buyer needs the high or critical blockers fixed, tested, and retested before the date, not only listed.
- **Terms:** 50% upfront (`$2,250`) and 50% on accepted staging. Up to 10 days from cleared funds and access.
- **Deliverables:**
  1. Everything in Gate Sprint.
  2. Up to 5 critical or high fixes as tested pull requests in the buyer's repo: server auth guards, RLS policies and grants, RPC and `search_path` hardening, signed webhook verification and event idempotency, secret removal from client code and history, redirect allowlists, security headers, and private storage policies.
  3. Automated regression test for every fixed flow, using Playwright and a CI check.
  4. Before and after audit evidence, including the 12-check launch-gate result.
  5. Retest of the fixes and a closure memo suitable for the board, vendor, or partner.
  6. 30-day warranty on the fixed paths.
- **Scope cap:** one app, up to 10 days, up to 5 blockers. Extra blockers or a rebuild are quoted separately.

### Optional add-ons

| Item | Price | Terms |
|---|---:|---|
| **48-hour Incident Review** for hesitant buyers | `$250` or `₹15,000` | 100% prepaid. Credited 100% into Gate Sprint or Gate Rescue within 14 days. It does not replace the gate |
| **Care Plan** after acceptance | `$750/month` | Monitoring, security updates, and up to 8 hours of fixes a month |

### Not included on any tier

Formal penetration-test attestation (OSCP, OSWE, CREST, ASVS, HECVAT, SOC 2, HIPAA, or ISO), legal or compliance advice, attack traffic against production, unlimited findings, new features, full visual redesign, content or data entry, app rebuild, third-party API or hosting costs, and a "zero findings" guarantee. Extra flows are quoted separately.

---

## Evidence the pain is real

### Primary bleeding-neck proof: dated consequence and `$2,000+` budget

| Date | Buyer post | Stated budget | Dates and buyer words |
|---|---|---|---|
| Dec 19, 2026, 01:38 UTC | [Upwork via Vollna: Next.js Web App Security Check](https://www.vollna.com/freelance-security-analysis-jobs) (project id `75654189`) | **`$10,000` fixed**. Expected split: about `$2,500` Phase 1, `$6,000` Phase 2, `$1,500` retest | Accredited online K–12 school in Texas, operating since 1999. Outside development firm rebuilt the site. "Urgent pre-launch security check (Dec 26–Jan 2)". "We are cutting over to the new site before January 4, 2027". "This is required by our vendor contract and by our agreements with partner school districts". "We intend to award within 48 hours of posting". Phase 1 is 2–3 days on staging and the GitHub repo: role authorization, payment callbacks, secrets, Vercel and Neon configuration, and scanning. "Located in the United States (required by our data agreements)" |

> [!note] Read this as market proof, not as our lead
> The exact buyer cannot buy from us in December: location is restricted to the United States by data agreements, OSCP or OSWE is preferred, a redacted sample report is requested, and payment runs through Upwork escrow with paid Connects. It was five days old on Dec 24 with an intended 48-hour award window, so it is likely closed. It proves the problem and the price. The offer above packages the same gate for buyers without those restrictions.

### Same problem: near-window or smaller proof

| Date | Buyer post | Stated budget | What it proves |
|---|---|---|---|
| Dec 23, 2026 | [Upwork via Vollna: Web Application Penetration Testing: React/Supabase LMS](https://www.vollna.com/freelance-react-jobs) (id `75666857`) | `$1,600` fixed | Australian business preparing to launch a multi-tenant SaaS LMS. Pre-launch assessment of roles, RLS and tenant isolation, MFA, SCORM package isolation, and deployment configuration. Report by Feb 12, retest by Feb 26, end-February launch. "OSCP, OSWE, BSCP or OSWA certification is preferred, or equivalent demonstrable application-security assessment experience" |
| Dec 22, 2026 | [Upwork via Vollna: Capped security review (6 hours) of a Next.js + Supabase + Stripe web app](https://www.vollna.com/freelance-stripe-jobs) (id `75663715`) | Up to `$1,500` fixed | Small Colorado startup. "Before our first paying customers, we want one independent, hands-on human security review". Scope covers sign-in, owner data separation under Postgres RLS, door-code handling, Stripe webhooks, secrets, and kill switches. "Built mostly with AI coding help". Timing is early February |
| Dec 18, 2026 | [Upwork via Vollna: Application Security Engineer](https://www.vollna.com/freelance-security-analysis-jobs) (id `75650470`) | `$16–$40/hour` | Independent developer built a Claude API agent connected to Postgres, CRM, and email MCP servers. "A few people use it now, and I plan to open it to many more users soon." Wants prompt-injection, tool-permission, and secret review plus fixes. Rate is too low for a `$2k` sale |
| Dec 5, 2026 (outside 7 days) | [Upwork: Independent Penetration Tester for Next.js / Supabase web platform](https://www.upwork.com/freelance-jobs/apply/Independent-Penetration-Tester-for-Next-Supabase-web-platform-test-report-retest_~022129101009374490127/) | `$2,000` fixed | Independent security test "before it goes live with a public-sector client". Next.js on Vercel with Supabase PostgreSQL and RLS. Start is early 2027 |
| Nov 17, 2026 (outside 7 days) | [Upwork: Senior Next.js + Supabase developer for security audit and hardening of a live AI app](https://www.upwork.com/freelance-jobs/apply/Senior-Next-Supabase-developer-security-audit-and-hardening-live-app_~022122823990989547717/) | `$10,000` fixed | Therapy Trainer. Live AI app built largely with Claude Code, takes payments, piloted by universities, and goes through HECVAT reviews. Fixed-price audit first, then quoted fixes, then a retainer. North America base and US Eastern overlap are asked |

### What the Dec 23 window scan showed

- **Vollna public Upwork mirror:** 49 category pages, `944` unique live jobs, `868` dated Dec 16–23. `587` had a fixed budget. `59` fixed posts were at `$1,500+`, `39` at `$2,000+`, and `43` hourly posts were at `$60+/hr`.
- **Freelancer.com public projects API:** 87 query terms, `1,213` unique active projects. High-priority urgent keywords returned low fixed budgets or new builds with hundreds of proposals.
- **Only one post combined a hard date inside 14 days, a security gate, and a `$2,000+` budget:** the Dec 19 Texas school check.

### Market price anchors

| Provider | Price | What it validates |
|---|---:|---|
| [Texas school post, Dec 19](https://www.vollna.com/freelance-security-analysis-jobs) | `$10,000` total. Expected `$2,500` Phase 1, `$6,000` Phase 2, `$1,500` retest | Top anchor for a date-critical pre-cutover gate |
| [Therapy Trainer, Nov 17](https://www.upwork.com/freelance-jobs/apply/Senior-Next-Supabase-developer-security-audit-and-hardening-live-app_~022122823990989547717/) | `$10,000` fixed audit | A second `$10k` AI-app security audit anchor |
| [Base44Devs urgent rescue](https://www.base44devs.com/hire-urgent-base44-developer) | `$3,099` fixed, 3–8 defects, 1–2 weeks | Productized rescue sells above `$3k` |
| [SoftDoes Vibe Coding Cleanup](https://softdoes.com/products/vibe-coding-cleanup) | `$6,000` with 1 week of fixes, `$10,500` with 2 weeks | High-end fix-included rescue |
| [App369 Launch Check and Rescue Sprint](https://app369.com/fixed-price/ai-app-rescue/) | `$450` check, then `$1,950` for 7 business days | Lower bound for productized AI-app rescue |
| [Backstop rescue](https://getbackstop.app/rescue) | `$500–$2,500` flat | Mid-market band |
| [FixLoop Lovable plus Supabase tiers](https://fixloop.dev/) | `$69–$209` launch pricing | Low-end competition. Do not price against it |
| Upwork productized security reviews | `$99–$800` | Cheap report tier. The gate is not a `$99` report |

**Honest read:** the anchor buyer budgets about `$2,500` for a 2–3 day pre-cutover check inside a `$10,000` total review when a date and a contract depend on it. The `$99–$800` Upwork product listings are a different, slower product. Lead with the date-bound gate and the go/no-go memo, not a generic audit. Our `$2,100` Gate Sprint sits under the `$2,500` Phase 1 expectation. Our `$4,500` Gate Rescue sits far below the `$8,500` Phase 1 plus Phase 2 total.

---

## Acceptance tests for the Gate Sprint and Gate Rescue

1. Two test users in different roles or tenants cannot read or change each other's records. Owner A cannot see Owner B's homes, guests, or door codes, and a restricted content-editor role cannot read student records.
2. Escalation to admin or to a higher plan is blocked on the server or in the database, not only in the UI.
3. Payment callbacks: a forged signature is rejected, a replayed event does not double-credit, a duplicate event creates one entitlement, and a tampered amount is not honored.
4. Failed payment or webhook events are logged and visible to the buyer.
5. No service-role or secret key appears in the browser bundle or git history. Only the public or publishable key is used on the client.
6. Private storage and export URLs require an authorized session and expire as designed.
7. Secrets are absent from the repo, `.env*` files are ignored, and no unresolved critical dependency vulnerability remains.
8. The go/no-go memo lists every high or critical finding with reproduction steps and gives a clear GO or NO-GO verdict.
9. In Gate Rescue, every fixed blocker has a regression test and a before-and-after result. The launch-gate demo moves from NO-GO with 6 FAIL to PASS with 12/12.
10. Rollback steps are written, and the buyer controls all accounts and code.
11. The walkthrough is delivered, the handover is complete, and the 30-day warranty starts on acceptance.

---

## Proof to show before selling

- Proof demo: `04-Business/1-Current-Business/Tools/launch-gate-demo/`. Verified locally: the real `launch_gate_check.py` audit moves the simulated app from NO-GO to `12/12` PASS, and `tests/playwright_smoke.py` passes `8/8`. The audit script lives at `04-Business/1-Current-Business/Tools/launch_gate_check.py` (`v1.0.0`).
- This is a simulated fictional app, not a paid client engagement, and it is not a certified penetration test. A copy is public in this research repo. A standalone proof repo and a 90-second walkthrough are still missing. Send the research repo link only after you confirm it is public, and never present the demo as a paid client job.
- Synthetic sample reports: [[01-Productivity/1-Strategy/My Strategy For Singularity/Reference/Launch-Gate Audit - synthetic example.pdf|Launch-Gate Audit sample]] and [[01-Productivity/1-Strategy/My Strategy For Singularity/Reference/Order check - working example.xlsx|Order Check sample]].

---

## Terms, payment and rails

1. **Clock start:** the response and delivery clock starts only when cleared funds and access arrive.
2. **Refund rule:** if the agreed acceptance test still fails after one revision, waive the remaining balance. For Gate Sprint, if the memo misses the agreed delivery window without a written extension, refund the advance in full.
3. **Ownership:** source code, accounts, and data belong to the buyer. Never store credentials in chat.
4. **Data hygiene:** delete supplied code copies, exports, and access within 14 days unless written retention is agreed. Never request live student, patient, or customer records. Use synthetic test accounts.
5. **Payment rails:** India buyers pay by IMPS or NEFT (`₹0` fee, 24x7). Overseas buyers pay by Skydo, Infinity, or BriskPe. Upwork and Freelancer rules, fees, and holds apply when they are the lead source. Never split an invoice to dodge a fee tier.
6. **TDS and GST:** Indian corporates above the aggregate threshold may deduct 10% TDS under Section 194J. Count only cleared bank credits.

### How much this offer can make

| Path | Deals | Gross | December condition |
|---|---:|---:|---|
| **Plan target** | 2 × Gate Sprint at `$2,100` | **`$4,200`** | Two buyers. Both pay by Dec 31. At least one pays today. About 30 delivery hours. |
| **Single-sale target** | 1 × Gate Rescue at `$4,500` | **`$4,500`** | 100% prepaid. A 50/50 starting Dec 24 finishes in January and leaves only `$2,250` in December. |
| **Stretch** | 1 × Gate Rescue + 1 × Gate Sprint | **`$6,600`** | Both paid by Dec 31. Tight on solo time. Use only with fast prepaid buyers. |
| **Scale path** | 2 × Gate Rescue | **`$9,000`** | Not realistic in the Dec 24–31 window. Each takes up to 10 days. Treat it as a full-month target. |
| **Recurring add-on** | Care Plan at `$750/month` per client | **`$750/mo` each** | Starts after acceptance. Adds January recurring revenue, not December cash. |
| **Bridge** | 48h Incident Review at `$250` or `₹15,000` | `$250` | Credited 100% into a gate. Not extra profit. |

**Honest read:** the best realistic December result is `$4,500` from one 100% prepaid Gate Rescue, or `$4,200` from two Gate Sprints. The stretch is `$6,600`. The `$9,000` scale path is a full-month target, not a December one. Status Thu Dec 24: `$0` cleared, no confirmed buyer, goal OFF TRACK. All figures are gross before bank fees and any 10% TDS withheld by an Indian corporate client. TDS is creditable. There is no material delivery cost, so gross margin is high.

**Price room for later:** the proof buyer expected about `$2,500` for Phase 1 and `$6,000` for Phase 2. At those prices, two Sprints would be `$5,000` or one Rescue `$6,000`. Keep `$2,100` and `$4,500` as the entry price until the first paid proof.

---

## How to get leads

1. **Urgent buyer posts on Upwork, Vollna's public mirror, and Freelancer:** search daily for `"pre-launch security check"`, `"security review before launch"`, `"penetration test" "before go-live"`, `"Next.js" "Supabase" "RLS" "before"`, `"cutover"`, `"HECVAT"`, `"vendor contract" "security"`, and `"launch" "security audit" "fixed price"`. Upwork needs paid Connects and escrow. Vollna is read-only. Freelancer gives 6 free bids a month, but its first withdrawal waits 15 days.
2. **Warm founder and agency network:** ask who has a launch or cutover inside 14 days and needs an independent security gate for a client, vendor, board, or partner. Offer a 15% cash finder's fee after the client's advance clears.
3. **Logged-in search:** X Latest, Reddit New, LinkedIn, Threads, Indie Hackers, and founder groups. Search:
   - `"pre-launch" OR "cutover" OR "launch date" ("security review" OR "security audit" OR "pentest") ("budget" OR "$" OR "pay")`
   - `"vendor contract" OR "HECVAT" OR "security review" ("Next.js" OR "Supabase" OR "Lovable" OR "Claude Code")`
   - `"about to launch" OR "launching next week" ("RLS" OR "Stripe webhook" OR "Supabase") ("audit" OR "review")`
4. **Do not use:** cold Gmail, cold WhatsApp, cold calls or SMS, paid lead unlocks, unpaid custom demos, or paid Connects without approval.

> [!todo] Remaining manual step
> The Dec 19 proof is Upwork-only and US-restricted. To sell this offer in December, find a buyer with the same gate who can pay directly: a founder, school, or agency with a launch or cutover inside 14 days and a stated budget of ₹1.25L or `$1,500+`. Run the logged-in sweep or attach your browser session so the run can read X, Reddit, LinkedIn, Threads, and founder groups. Qualify budget and date before quoting. Never sell it as a certified penetration test.

---

**Navigation:** [[01-Productivity/1-Strategy/My Strategy For Singularity/Month 0 — December 2026|← December Hub]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/03 — Strategy and Leads|03 Strategy and Leads]]
