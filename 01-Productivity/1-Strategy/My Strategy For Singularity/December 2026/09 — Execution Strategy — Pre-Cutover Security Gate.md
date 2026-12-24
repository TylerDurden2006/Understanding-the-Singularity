---
type: strategy-execution
month: 0
module: execution-strategy
parent: "[[01-Productivity/1-Strategy/My Strategy For Singularity/Month 0 — December 2026]]"
updated: 2026-12-24
status: active
tags:
  - singularity
  - strategy
  - december-2026
  - execution
  - security-gate
---

> [!important] Latest owner rules · Dec 24, 2026
> Cold outreach is allowed if it is viable, starting with `$0` spend. The owner can build anything that can be done on a computer. Payment counts for December when the client-side payment is confirmed cleared by Dec 31, 2026, 18:00 IST. Payment processors may take a couple of business days to deposit to the bank after that. This note overrides older lines below that ban cold outreach or wait for a bank deposit by Dec 31.

[[01-Productivity/1-Strategy/My Strategy For Singularity/Month 0 — December 2026|← December Hub]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/01 — Goals and Daily Plan|01 Goals]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/02 — Offers and Pricing|02 Offers]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/03 — Strategy and Leads|03 Strategy]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/04 — Sales Scripts and Closing|04 Scripts]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/05 — Delivery and Cash Log|05 Delivery & Cash]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/06 — Buyer-First Research Plan|06 Research Plan]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/07 — Goals and Work Register|07 Register]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/08 — Offer Research Dossier — 900+ Offers, Process and Learnings|08 Research Dossier]] · **09 Execution Strategy** · [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/10 — Hub Archive — Retired Plans, Paused Tracks and Historical References|10 Archive]]

# 09 · Execution Strategy — Pre-Cutover Security Gate

> [!important] Mission (Dec 24–31, 2026)
> Clear `$4,200` gross after refunds (`₹3,78,000` at `₹90/$`) by **Thu Dec 31, 18:00 IST**. Use **Dec 31** for the final bank check and books. The path is **1–3 sales** of the **Pre-Cutover Security Gate**: two `$2,100` Gate Sprints, or one `$4,500` Gate Rescue with December-cleared cash. Keep `₹1,50,000` untouched. Spend `$0`.

> [!warning] Status at Dec 24, 07:00 IST
> **Cleared:** `$0`. **Confirmed buyers:** `0`. **Gap:** `$4,200`. The goal is **OFF TRACK** until a qualified buyer pays cleared funds.
> The `$10,000` proof buyer is US-only, pays by Upwork escrow, and is now five days old. It is evidence, not a sellable lead.
> **Rails:** the overseas cutoff passed on Dec 23 at 18:00 IST. India IMPS and NEFT run 24x7. FX is closed Dec 25–27. A Dec 24 Gate Rescue start runs up to 10 days into January, so full December cash requires 100% prepay.

---

## 1. The five moves that matter

1. **Publish the proof.** A sanitized `launch-gate-demo/` copy is in the public research repo. Record a 90-second walkthrough. Send the repo link only after you confirm it is public.
2. **Make warm first touches today.** Send 15–25 personal Script 1 messages to founders, school operators, agency owners, developers, and SMB contacts. Prioritize India buyers with a launch or cutover inside 14 days.
3. **Run a logged-in `<48h` sweep.** Use X, Reddit, LinkedIn, Threads, Indie Hackers, and founder groups. If access is blocked, mark it blocked and move on.
4. **Qualify hard and quote once.** Use `Q = P x U x B x R x D`. Quote only when the buyer has a date, a budget, an approver, and a direct rail.
5. **Collect cash before starting.** Prefer 100% prepay for a Gate Sprint. For December cash, a Gate Rescue also needs 100% prepay. Count cleared bank credits only.

---

## 2. The only offer you sell

### 2.1 In one sentence

> "Your app is cut over or launches in the next 14 days, and a vendor, board, or partner requires an independent security check before go-live. I deliver the go/no-go memo in 48–72 hours."

### 2.2 Tiers

| Tier | Price | Deliverable | Timing | December cash note |
|---|---:|---|---:|---|
| **Gate Sprint** | `$2,100` or `₹1,89,000` fixed | Five-surface review, severity-ranked go/no-go memo, reproduction steps, 30-minute walkthrough | 48–72 hours | 100% prepaid, or 50% cleared today with access today and balance on `ACCEPTED` by Dec 31 |
| **Gate Rescue** | `$4,500` or `₹4,05,000` fixed | Gate Sprint plus tested fixes for up to 5 critical or high blockers, retest, and closure memo | Up to 10 days | A Dec 24 start can run into January. Full December cash needs 100% prepay. A 50/50 split leaves `$2,250` in December and `$2,250` in January |
| **48h Incident Review** | `$250` or `₹15,000` | 48-hour paid review, credited 100% into a tier within 14 days | 48 hours | 100% prepaid. It is a bridge, not the goal path |

### 2.3 What is inside the Gate Sprint

| Surface | Checks |
|---|---|
| Authorization and isolation | Roles, tenant rows, IDOR on invoices and exports, Supabase RLS, grants, and server auth |
| Payment callbacks | Forged signatures, replays, duplicate events, out-of-order events, tampered amounts, and entitlement state |
| Secrets and dependencies | Service keys in client code or repo history, env hygiene, and critical CVEs |
| Deploy configuration | Vercel or Neon firewall, region, access, spend controls, and backups |
| Detection and rollback | Scanning, uptime alerts, incident owner, and rollback path |

### 2.4 What you must never claim

- This is **not** a certified penetration test. You do not hold OSCP, OSWE, CREST, ASVS, HECVAT, SOC 2, or HIPAA attestation.
- If a buyer or contract requires certification or a US-based tester, decline. Offer to work with their certified tester if asked.
- Do not phrase around a certification requirement. Treat it as a no-fit.

---

## 3. Who buys now

| Gate | Must be true | Stop or watchlist if |
|---|---|---|
| Date | Launch or cutover inside 14 days, with a dated consequence | No date, or date beyond 14 days |
| Gate owner | A vendor, board, partner, investor, or security team requires the check | Only "it would be nice to audit" |
| Budget | Approver states at least `$2,100` or `₹1.5L+`, or a paid rate that reaches it | No stated budget. Never infer from company size |
| Reach | Direct access to the buyer or approver who pays | Committee, procurement, agency gatekeeper, or paid platform |
| Rail | India buyer can pay by IMPS or NEFT. Overseas buyer can pay only with written confirmation of a Dec 31 credit | Upwork escrow, 14-day holds, or a January payout |
| Fit | Next.js, React, TypeScript, Supabase or Postgres, Stripe or other callbacks, Vercel, or Neon | Legacy Java, .NET, or WordPress sites. Needs a certified pentest or a full rebuild |

---

## 4. Cash math and deal paths

| Path | Deals | Gross | December condition |
|---|---|---:|---|
| **A. Two Gate Sprints** | 2 × `$2,100` | `$4,200` | Two buyers. Both pay by Dec 31. At least one pays today. About 30 delivery hours. |
| **B. One Gate Rescue** | 1 × `$4,500` | `$4,500` | 100% prepaid clears the target. A standard 50/50 starting Dec 24 finishes in January: only `$2,250` counts in December. |
| **C. Bridge** | 1 × Incident Review plus a later gate | `$250` now | Not enough alone. Use it only to open a gate. |

**Sequencing:**

1. **Gate Sprint #1:** require 100% prepaid `$2,100` today. Or take `$1,050` today with access today, deliver the memo in 48–72 hours, and collect `$1,050` on written `ACCEPTED` by Dec 31.
2. **Gate Sprint #2:** start only after Deal #1 is paid and in delivery. Require 100% prepay, or 50% cleared with access the same day and the accepted balance by Dec 31.
3. **Gate Rescue:** for a December start, require 100% prepaid `$4,500`. The term is up to 10 days, so delivery can finish in January.
4. **No unbacked starts.** If a deal slips past Dec 31 payment, it counts in January. Do not start a third unpaid build.

**Ask at quote time:**

- "For December cash, please prepay 100% of Gate Sprint. The alternative is 50% today with access today and 50% on accepted delivery by Dec 31."
- "For Gate Rescue, 100% upfront is required for December. A 50/50 split that finishes in January counts `$2,250` in December and `$2,250` in January."
- "The clock starts when funds and access arrive. Send the read-only repo, staging URL, and two synthetic test accounts."

---

## 5. Channels and daily actions

### 5.1 Warm network (primary)

Send personal 1-to-1 messages to:

- Founders and CTOs of Next.js, Supabase, or Stripe SaaS apps with a launch in January.
- School and clinic operations leaders with a site cutover.
- Agency owners and white-label developers with a client go-live.
- SMB contacts who know of an app or checkout launch.
- Former colleagues, alumni, and freelancers who can refer.

Ask for a referral or an intro. Do not send a cold blast.

**Script 1 — warm network with 15% fee:**

> Quick ask. I have two fixed-price gate slots this month (₹1,89,000 or $2,100 for a 48–72 hour Gate Sprint, or ₹4,05,000 or $4,500 with tested fixes). It is for a team with a launch or cutover inside 14 days that needs an independent security check. If you know a founder, school, or agency in that spot, introduce us. I pay a 15% cash finder's fee after their payment clears and the work is accepted.

**Script 2 — agency or overflow partner:**

> If your team has a Next.js, Supabase, or Stripe launch inside 14 days and a client or partner needs an independent security sign-off, I can take that gate. Fixed price $2,100 in 48–72 hours, or $4,500 with tested fixes and retest. You get a written go/no-go memo with reproduction steps. Here is my working demo [public GitHub link plus 90-second clip]. Does one live launch need this before the date?

### 5.2 Logged-in live feeds (`<48h` only)

Use your logged-in sessions. Search by Latest or New.

- `"pre-launch" OR "cutover" OR "launch date" ("security review" OR "security audit" OR "pentest") ("budget" OR "$" OR "pay")`
- `"vendor contract" OR "HECVAT" OR "security review" ("Next.js" OR "Supabase" OR "Lovable" OR "Claude Code")`
- `"about to launch" OR "launching next week" ("RLS" OR "Stripe webhook" OR "Supabase") ("audit" OR "review")`
- `"need a security review" OR "independent review" ("budget" OR "paying")`

Reply only when the post is less than 48 hours old and states a budget and a dated gate. Use Script 3 in [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/04 — Sales Scripts and Closing|04 Sales Scripts and Closing]].

### 5.3 Public boards — watch only

Vollna public category pages show live Upwork jobs with budgets. Use them to confirm demand and to learn wording. Do not plan a December sale through Upwork. Upwork needs paid Connects and escrow, and a US-only rule may block the buyer. Freelancer free bids do not solve the 15-day first withdrawal delay. Log any useful lead in `05 Delivery and Cash Log` and move on.

---

## 6. The 10-minute qualification call

Ask these four groups in order. Stop when a gate fails.

1. **Date and gate:** "What is the launch or cutover date? What happens if it slips? Who requires the security check?"
2. **Stack and access:** "What stack is it? Do you have a staging copy, a repo, and two synthetic test accounts ready today?"
3. **Acceptance:** "What evidence does the vendor, board, or partner need to accept the gate? Do they require a certified penetration tester?"
4. **Money:** "Who approves the invoice? What budget is ready? Which rail and date can clear payment?"

Quote only after the answers pass. Use one scope, one price, one test, and one date. Then send the written agreement and invoice.

---

## 7. Action plan — Thu Dec 24 to Thu Dec 31

### Thu Dec 24 — baseline, proof, first touches

| Time (IST) | Action | Record |
|---|---|---|
| 07:00–07:30 | Check bank credits. Write `$0`. Confirm the rail for each open lead. | Bank screenshot and baseline |
| 07:30–08:30 | Push a sanitized `launch-gate-demo/` to public GitHub. Record the 90-second walkthrough: NO-GO, 12/12 PASS, Playwright 8/8. | Public repo URL and clip file |
| 08:30–09:30 | Build a warm list of 20–30 real names. Send 15–25 personalized Script 1 messages. Priority: India contacts with a launch inside 14 days. | Messages sent |
| 09:30–10:15 | Run the logged-in `<48h` sweep if access works. If it fails, mark it blocked. | Leads and replies logged |
| 10:15–12:30 | Follow genuine replies. Book and run 10-minute calls. Qualify on `Q`. Send scopes and invoices. | Calls and scopes sent |
| 12:30–13:30 | Lunch. | |
| 13:30–15:30 | Calls and negotiation. Quote Gate Sprint `$2,100` prepaid, or Gate Rescue `$4,500` only with 100% prepay for December. | Quotes sent |
| 15:30–17:00 | Collect advances by IMPS or NEFT. Start funded work only. | Cleared advances |
| 17:00–17:30 | Checkpoint. If there is no qualified buyer and no cleared advance, record the Dec 31 goal **OFF TRACK** and keep working the plan. | Status note |
| 17:30–19:00 | Genuine warm follow-ups only. No cold blasts. Prepare the Dec 31 close and January. | Follow-up log |
| 21:30 | Fedwire exception only with written provider confirmation of a Dec 31 credit. Count only on bank credit. | Rail note |

### Fri Dec 25 — bank holiday, FX closed

- Use India IMPS and NEFT only. Overseas FX is closed.
- Work funded scopes only. Run synthetic-account checks on staging.
- Reply to genuine warm posts and leads. Do not start unbacked builds.
- If there is no funded work, rest and prepare Dec 26 follow-ups.

### Sat Dec 26 — paid work and follow-ups

- Check bank credits and open revision notes.
- Deliver any funded Gate Sprint memo. Give the walkthrough. Ask for written `ACCEPTED`.
- Collect the final 50% by IMPS or NEFT. Ask for one referral.
- Keep selling 100% prepaid Gate Sprints through Dec 31. A 50/50 deal needs access today and the balance on written `ACCEPTED` by Dec 31.
- A Gate Rescue that must count in December needs 100% prepay.
- No unpaid starts at any point. Plan January.

### Sun Dec 27 — FX closed, India rails open

- Check credits and open balances.
- Finish funded memos and request written `ACCEPTED`.
- Collect all balances by IMPS or NEFT.
- Send one clean follow-up only to a genuinely warm India buyer for a 100% prepaid Gate Sprint.
- **17:30 IST:** update the scoreboard. Keep selling until Dec 31.

### Mon Dec 28 – Tue Dec 29 — final week, funded work and prepaid sales

- **Dec 28:** FX reopens. Check actual credits. Do not assume late wires. Deliver funded work. Collect India balances. Sell 100% prepaid Gate Sprints that can finish in January. Zero new unbacked starts.
- **Dec 29:** Funded work. One revision round. Collect written `ACCEPTED`. Chase IMPS and NEFT balances. Ask for referrals. Prepare January.

### Wed Dec 30 — last full selling day

- Finish handovers, acceptance, and balance collection.
- Collect balances. Any 50/50 balance must clear by Dec 31.
- Mark every deal `Accepted`, `Unresolved`, or `Scheduled for January`.
- A 50/50 Gate Rescue that finishes in January leaves `$2,250` in December and `$2,250` as a January receivable.

### Thu Dec 31 — goal day and books, 18:00 IST

- Check bank credits through the day. Record cleared gross and the gap. At 18:00 set final status.
- No unpaid starts. Paid delivery may finish in January.
- Reconcile cleared bank credits, fees, 10% TDS, and refunds.
- Pay referral fees only after cleared payment and acceptance.
- Protect `₹1,50,000`. Record the first Jan 4 action.

---

## 8. Daily scoreboard

Update at 17:30 IST each day. Count bank credits only. Start from the recorded baseline: `$0`.

| Metric | Thu Dec 24 | Fri Dec 25 | Sat Dec 26 | Sun Dec 27 | Mon Dec 28 | Tue Dec 29 | Wed Dec 30 | Thu Dec 31 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Warm messages sent | | | | | | | | |
| Live post replies sent | | | | | | | | |
| Live 10-minute calls | | | | | | | | |
| Written scopes sent | | | | | | | | |
| Advances cleared (₹) | | | | | | | | |
| Acceptances delivered | | | | | | | | |
| Total cleared (₹) | `₹0` | | | | | | | |
| Gap to ₹3,78,000 | `₹3,78,000` | | | | | | | |

---

## 9. Risks and controls

| Risk | Signal | Control |
|---|---|---|
| No live buyer | 0 qualified buyers by Dec 24 17:30 | Record the goal OFF TRACK. Keep genuine warm follow-ups through Dec 31 and prepare January. Do not cold-blast. |
| Buyer needs certification | Asks for OSCP, CREST, ASVS, or a US-only tester | Decline. Offer to work with their certified tester. |
| Buyer wants a free test | Asks for custom work before payment | Show the public demo and sample memo. Offer only the paid `$250` 48h review. |
| Access delay | Repo or accounts not ready | The clock starts only when access and funds arrive. Do not promise a date before access. |
| Scope creep | New app, role, or blocker | Quote a new scope. Cap Gate Rescue at one app and five blockers. |
| Overseas rail misses | No written confirmation of Dec 31 credit | Use India IMPS or NEFT, or drop the December claim. Do not count a pending wire. |
| Bank holiday | Dec 25–27 | Use IMPS and NEFT. Do not wait for wires. |
| Proof not live | No public repo | Do not send links until the repo is pushed and the clip is recorded. |
| Time short | About 7 days 11 hours to Dec 31 | One active Gate Sprint at a time. Work only on funded scopes. |

---

## 10. Stop rules and pivot

- **Dec 24 17:30 IST:** if there is no qualified buyer and no cleared advance, record the Dec 31 goal **OFF TRACK** and keep working the Dec 24–31 plan. Offer a `₹15,000` 48h Incident Review only to a real warm buyer. Do not lower the Gate Sprint below `$2,100`.
- **Dec 30 17:30 IST:** last full selling day. Accept a new Gate Sprint only with 100% prepay, or 50% cleared with access the same day and the balance cleared by Dec 31. A Gate Rescue that must count in December needs 100% prepay.
- **Dec 31 18:00 IST:** goal and books deadline. Record cleared gross, the gap, and final status. Stop December-goal selling. No unpaid starts. Paid delivery may finish in January.
- **Jan 2:** keep the offer live for January. Watchlist from the Dec 23 scan: the Australian LMS pentest (`$1,600`), the Colorado capped review (`$1,500`), and the public-sector Next.js/Supabase pentest (`$2,000`). None pays by Dec 31.

---

## 11. What to do today if you have only one hour

1. Check bank credits and record `$0`. 5 minutes.
2. Confirm the proof demo copy in the research repo is public. Record the 90-second clip. 20 minutes.
3. Send 10 warm first-touch Script 1 messages. 20 minutes.
4. Run 15 minutes of logged-in `<48h` search and reply to any post with a dated gate and budget.
5. Log every touch in [[01-Productivity/1-Strategy/My Strategy For Singularity/December 2026/05 — Delivery and Cash Log|05 Delivery and Cash Log]].

> [!todo] What only you can do
> The offer and proof assets exist. A copy of the proof demo is public in the research repo. The 90-second walkthrough is still missing. You must provide the warm contacts, the logged-in feed access, and the invoice and payment action. The agent can draft scopes, memos, and follow-ups after a buyer replies. It cannot send messages or accept payments.
