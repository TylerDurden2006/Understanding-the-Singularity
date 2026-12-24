---
title: December 21 first payment
updated: 2026-12-22
tags:
  - strategy
  - playbook
---

# December 21 first payment

[[My Strategy For Singularity]]

Execution playbook for the locked **v2.0 three-rail plan** for **December 21–31, 2026** and **January 1–31, 2027**. Primary (80%) is **Launch-Gate Rescue: Audit + Staging Fix PRs (owner merges) + Playwright Acceptance Tests**. Secondary (20%) is the **Finance & Ops Reconciliation Desk** (non-tax, non-GST). Opportunistic (≤30 min/day) is direct part-time or paid-trial contracts. HubSpot is inbound referral only. Start only from an eligible, open, paid request via an invited channel, an invited live failure, or an open listing that accepts applications. Never cold-pitch, spend, or request a live retry. Master plan: [[01-Productivity/1-Strategy/My Strategy For Singularity/December 21 decision|December 21 decision]].

> [!warning] Hard boundary
> No cold Gmail, no cold WhatsApp, no cold calls or SMS, no generic contact forms, no scraped lists, no automated DMs, no AI-generated posts, and no unpaid demos. No fake clients, logos, testimonials, merged PR claims, paid-launch claims, or certifications. Demo material is a self-built local before/after sample. It is not proof of paid launches, merged PRs, or clients. Invoice first. Start only after the bank credit clears and the inputs arrive. Fix work is branch-only on staging. The owner merges and deploys.

## Tuesday, December 22 — Day 1 live execution runbook (08:30 IST start)

This is the active Day 1 runbook. It replaces the archived Monday 12:00 IST start and the old December 22 table. The day has 8 work hours: 08:30–12:30 (4.0h) and 13:30–15:30 plus 16:00–18:00 (4.0h), with explicit breaks at 12:30–13:30 and 15:30–16:00. The 3-command launch is recommended, but it is not a blocker for every reply. If the buyer accepts a truthful attached CV or portfolio, send that instead. Never send a placeholder link or a false claim.

| Time (IST) | Hours | Block | Output |
| --- | ---: | --- | --- |
| 08:30–09:05 | 0.58 | 3-Command Turnkey Launch (recommended; not a blocker for every reply) | Publish the self-built local sample repo if you use a link, deploy the proof page if you use it, and generate the 1-page A4 Engineer Profile PDF. If the buyer accepts a truthful attached CV or portfolio, deployment is not required before the reply. |
| 09:05–09:45 | 0.67 | Check Ignite Edu Future | Choose one role only if eligible. Use the matching subject and the requested evidence below. Aim for 10:00 IST. Skip if closed or past 12:51 IST on December 22. |
| 09:45–11:30 | 1.75 | Screen candidates 2–8 | Check the log first. Count Ignite once. Apply only to open paid requests where you meet the requirements. Log the actual result, including zero. |
| 11:30–12:30 | 1.0 | Buyer replies and optional public example | Handle buyer questions first. Share your own example only where permitted. If no example is ready, use this hour for eligible paid requests. |
| 12:30–13:30 | — | Lunch and walk (break) | No work. |
| 13:30–15:30 | 2.0 | Invoice pre-send check and bench forms | Verify the invoice pre-send checklist. Submit the agency bench forms only with live, truthful links or a truthful attached CV/portfolio where the form accepts it. |
| 15:30–16:00 | — | Afternoon break | No work. |
| 16:00–18:00 | 2.0 | Eligible invited requests, P7 log, and 18:00 gate | Reply or apply only to eligible, open, paid requests via invited channels. No forced daily quota. Log every send in P7. Complete the 18:00 gate. |

### 08:30–09:05 IST — 3-Command Turnkey Launch (recommended; not a blocker for every reply)

Run these three commands in order when you use live links. This launch is recommended, but it is not required for every reply. If the buyer accepts a truthful attached CV or portfolio, send that instead. Never send a placeholder link or a false claim.

1. **Optionally publish the self-built local sample repo to GitHub.** Run from `04-Business/1-Current-Business/Tools/launch-gate-demo/`:
   ```powershell
   git remote add origin <repo-url>
   git push -u origin main
   ```
   If you publish it, confirm the repo URL and the sample links return HTTP 200. The repo is a self-built local before/after sample. It is not proof of paid launches, merged PRs, or clients.

2. **Configure and deploy the proof page (optional if you attach a truthful CV or portfolio).** The script fills the contact URLs and copies all 4 `./proof-assets/` files into the output folder. The 4 assets are already bundled: the Launch-Gate Audit PDF, the HubSpot Serverless Triage PDF, the Order check `.xlsx` workbook, and the Order sync repair PDF. Run:
   ```powershell
   cd "C:\Rishi's Second Brain\04-Business\1-Current-Business\Tools\proof-page"
   python configure_proof_page.py --email <your-email> --github-url <your-github-url> --demo-url <your-demo-url> --out-dir <deploy-folder>
   ```
   Expected output: `READY: ... index.html + 4 proof assets verified; 0 placeholders remaining.` Drag and drop the output folder to Cloudflare Pages Direct Upload (no build command) or push it to GitHub Pages (main / root). If you deploy it, confirm the proof page URL loads in a private window and all 4 asset links return HTTP 200.

3. **Generate the truthful 1-page A4 Engineer Profile PDF.** Use this PDF for Lead A (Ignite) and direct contracts. Run:
   ```powershell
   cd "C:\Rishi's Second Brain\04-Business\1-Current-Business\Tools\engineer-profile"
   python build_profile_pdf.py --name "<your-name>" --email <your-email> --location "India (IST, UTC+5:30) · daily UK/EU overlap" --github-url <your-github-url> --demo-url <your-demo-url> --proof-page-url <your-proof-page-url> --availability "Available from 22 Dec 2026 · 10–20 h/week remote" --out-pdf "<your-profile-pdf-path>"
   ```
   The builder checks the email and URL formats, confirms no `[INSERT ...]` placeholder remains, confirms the PDF is exactly one A4 page with embedded fonts and no overflow, and checks that the name and main sections are in the text. Use only real values. Do not add client logos, employers, degrees, certifications, merged PR claims, paid-launch claims, or metrics without a real source. Sample reports and the demo app use synthetic data.

**Send gate:** Never send a placeholder link or a false claim. Send a live URL only when it returns HTTP 200. If the sample repo URL, proof page URL, or Profile PDF is missing or returns an error, either fix it or, if the buyer accepts a truthful attached CV or portfolio, send that attachment instead. Skip any draft whose line cannot be filled truthfully.

### 09:05–09:45 IST — TIME-CRITICAL SEND #1: Ignite Edu Future (only if open and eligible)

- **Send to:** `outreach@ignitededufuture.com`
- **Subject:** `Senior Freelancer – MVP Review` (or `Technical Intern – MVP Review` for the junior-role alternative in Lead A)
- **Attach:** your generated 1-page A4 Engineer Profile PDF or truthful CV/portfolio if the buyer accepts it.
- **Include:** a live sample link only if it returns HTTP 200, plus the live proof page URL only if it is live. If the buyer accepts a truthful attached CV or portfolio, deployment is not required before this reply.
- **Timing:** internal aim is **10:00 IST**. The Torre listing cut-off is **12:51 IST on December 22, 2026 only**. Skip Ignite if the listing is closed or you are not eligible.
- **Copy:** use Draft 1 below, or the one-paragraph junior-role alternative in Lead A if you have no senior evidence and can commit for one month. Replace every placeholder with a real link or fact. The buyer asks for CV, GitHub or portfolio, own-contribution projects, availability, and expected fees. Offer one MVP first at Tier 2, the two-MVP Tier 3 bundle, or the ₹15,000 Fast Triage. State once that this is independent self-built sample work, not paid launch, merged PR, or client proof, with no client logos, paid history, or penetration-test certification.

### 09:45–11:30 IST — Top 8 Tuesday Dec 22 candidates (eligible open paid requests via invited channels; Ignite counted once)

Send only through the listed route. Send only to eligible, open, paid requests via invited channels. Skip any listing that is closed, unpaid, or ineligible. Lead with the self-built local before/after sample or a truthful attached CV or portfolio where the buyer accepts it. 5–7 lines. Include every buyer-requested field. State a fixed scope or paid trial. Claim zero fake logos, paid history, merged PRs, or certifications. Replace all `[INSERT ...]` placeholders with real links or facts before sending. If a placeholder cannot be filled truthfully, delete that line and adjust. No forced daily quota.

**The 8 candidates (Ignite counted once):**
1. Ignite Edu Future — Draft 1. Send at 09:05 only if the listing is open and you are eligible. Internal aim: 10:00 IST. Listing cut-off: 12:51 IST on Dec 22 only. Junior-role alternative in Lead A if suitable.
2. Vinyl-Fencing.ca — Draft 2.
3. n8n Jobs 336010, `@Sash` — Draft 3.
4. STL Sites / Evan, keyword `PIEDMONT` — Draft 5.
5. Insiders (HasJob) — Draft 4.
6. r/forhire `u/sumitbmit` worldwide tech roles — Draft 7.
7. Carla (Make Hire Help) — Draft 6.
8. genieX (Wellfound contract) — Draft 8.

**Alternates (not in the 8):** JWC Distribution quick draft and the Gravity Forms note below. Use only if open, paid, and eligible.

#### Draft 1 — Ignite Edu Future (Rail 1, Primary · internal aim 10:00 IST; listing cut-off 12:51 IST on Dec 22 only; skip if closed or ineligible)

**Route:** Email to `outreach@ignitededufuture.com`  
**Subject:** `Senior Freelancer – MVP Review`  
**Buyer-requested fields included:** CV/portfolio link, own-contribution projects, availability, expected fees.

```text
Hi Ignite Edu Future team, I’m interested in reviewing one of your two MVPs. My relevant production experience is [PROJECT, PERSONAL ROLE AND CHECKABLE RESULT].
I can start with a ₹15,000 review of one MVP. Within 48 hours of cleared payment and access, I’ll deliver a ranked list of issues and walk you through it in a 20-minute call.
If you need fixes, I can quote a separate ₹49,000–₹59,000 package for the same MVP. It includes one 45-minute walkthrough with your intern. I’ll credit the review fee if you upgrade within 14 days. Ongoing mentoring and the second MVP need separate agreement.
I’ve attached my CV. My portfolio is [LINK]. [PROJECT AND PERSONAL CONTRIBUTION]. The before-and-after demo uses a fictional app.
I can start [DATE] for [HOURS PER WEEK] in IST. Could you confirm which MVP takes priority and whether the practical assessment is paid?
Rishi
```

#### Draft 2 — Vinyl-Fencing.ca (Rail 1, Primary · public application; send only with real site examples and real AI experience)

**Route:** Public application through the route listed on the WordPress Jobs post (`vinylfencing@me.com`)  
**Subject:** `Website developer application — staging-first sprint`  
**Buyer-requested fields included:** Real site examples, AI experience, location, hourly rate, monthly options, availability. Quote the initial fee only after scoping.

**Eligibility gate:** Send only if you have real site examples and real AI experience. Skip Vinyl if either is missing. Do not quote an initial fee, hourly rate, or monthly option that is not real.

```text
Sample: [INSERT SELF-BUILT LOCAL SAMPLE LINK OR ATTACHMENT]. It is a before/after 12-check audit on a synthetic app and an 8/8 Playwright smoke test. It is my own self-built local work, not a paid launch, merged PR, or client project.
I apply for your public WordPress developer role. I can take over your Codex audit and Bolt.new design on a fixed-scope first sprint on staging.
The sprint covers redundant code cleanup, form repair and tests, speed and mobile fixes, and SEO-safe staging PRs for your approval.
Real site examples: [INSERT REAL SITE EXAMPLES]. AI experience: [INSERT REAL AI EXPERIENCE].
Location: India (IST, UTC+5:30). Hourly rate: [INSERT REAL HOURLY RATE]. Monthly options: [INSERT REAL MONTHLY OPTIONS]. Availability: [INSERT REAL START DATE AND HOURS/WEEK].
Initial fee: quoted only after I scope the site. I have no client logos, certifications, or prior paid launches to claim.
```

#### Draft 3 — n8n Jobs 336010, `@Sash` (Rail 1, Primary · Docker + n8n + Playwright/Lighthouse audit microservice)

**Route:** Direct message to `@Sash` on `community.n8n.io` (replies are closed; new accounts need 10–15 minutes of reading first)  
**Buyer-requested fields included:** Fixed Phase 1 quote, turnaround, Fastify vs FastAPI preference, answers to both technical questions.

**Contract note (internal):** Astra verified this n8n 336010 body at `$300` fixed. The posted title range is a range only. Payment is Contra or Upwork Direct Contract escrow: 30% (`$90`) after first deliverables, not an advance, and 70% (`$210`) after acceptance. Exclude it from December cash.

```text
Sample: [INSERT SELF-BUILT LOCAL SAMPLE LINK OR ATTACHMENT]. It is my own self-built local before/after audit on a synthetic app, with a Playwright smoke suite at 8/8 and a local staging fix-PR pattern. It is not a paid launch, merged PR, or client project.
Phase 1 fixed quote: $300 (title range only), delivered in 4 days. Preferred audit-api stack: FastAPI. Payment via Contra or Upwork Direct Contract escrow: 30% ($90) after first deliverables, not an advance; 70% ($210) after acceptance.
Q1: I use --disable-dev-shm-usage, shm_size: 1gb, a strict container memory limit, and a hard cap of 2 Chromium instances.
Q2: I bind all new Docker services to 127.0.0.1 and add TLS virtual-host blocks for audit.* and n8n.* in the existing web server. I do not touch host ports 80/443.
Acceptance: 5 concurrent URLs return Lighthouse + axe-core PDFs in under 60 seconds each, the SSRF test returns 400, and host RAM stays under 6.5 GB.
Phase 2 and Phase 3: I am interested on the same fixed-scope terms after Phase 1 passes.
```

#### Draft 4 — Insiders, AI Engineer / Applied AI Builder (Rail 3, Cash-Floor · HasJob)

**Route:** Log in to HasJob with Google or GitHub, then paste into the application instructions shown  
**Buyer-requested fields included:** GitHub (original work, not only forks/notebooks), stack, availability for the paid test, 40 h/week exclusive commitment.

```text
Sample: [INSERT SELF-BUILT LOCAL SAMPLE LINK OR ATTACHMENT]. It is my own self-built local before/after 12-check audit on a synthetic app, with an 8/8 Playwright smoke test. It is not a paid launch, merged PR, or client project.
My relevant work is [project, stack and personal contribution]. I can demonstrate [specific result you can show].
I am based in India. I can start the paid $150 test on [confirmed date].
[Only if true and compatible with existing work] I can give this role 40 hours per week exclusively for three months. Please confirm the start date and the exact terms of exclusivity.
GitHub: [INSERT GITHUB PROFILE URL].
Availability: [INSERT START DATE]. Rate: $2,000–$2,500/month as posted.
```

**Note on Draft 4:** Fill the GitHub field only with a real profile that shows original projects. If the profile does not show original work, do not claim it.

#### Draft 5 — STL Sites / Evan, n8n freelance role, job 336171 (Rail 1 / automation · email)

**Route:** Email to `info@speedtoleadsites.com`  
**Subject:** `n8n build pieces — PIEDMONT`  
**Buyer-requested fields included:** Keyword `PIEDMONT`, live comparable demo or video, actual Jobber/HCP/STI platform integration status, build + monthly prices, timezone, weekend response.

**Eligibility gate:** STL 336171 requires a live comparable demo and actual platform integration. The client pays the agency first. Skip STL when that proof is missing. Do not claim a connection you do not have.

```text
PIEDMONT — application for the n8n freelance role. I quote the n8n pieces only, as your post allows.
Sample: [INSERT SELF-BUILT LOCAL SAMPLE LINK OR ATTACHMENT] is my own self-built local before/after audit on a synthetic app, with webhook tests and an 8/8 Playwright smoke suite. Separately, my live comparable demo: [INSERT LIVE COMPARABLE DEMO URL]. Neither is a paid launch, merged PR, or client project.
Build price: $450 for web-lead intake, consent check, one-minute missed-call text-back, and the owner call-summary workflow. Monthly care: $150/month.
Actual platform integration: [INSERT REAL JOBBER/HCP/STI INTEGRATION STATUS AND PROOF].
Workflow video: [INSERT REAL VIDEO LINK]. I do not have a callable client phone number yet.
Timezone: IST (UTC+5:30). Weekend dead-line response: first check within 4 hours.
I have no client logos, certifications, or prior paid launches to claim.
```

#### Draft 6 — Carla, Shopify + Lulu POD automation (Rail 2, Secondary · email)

**Route:** Email to `projectcreation2027@gmail.com`  
**Subject:** `Coloring-book automation — Option A vs B, fixed quote`  
**Buyer-requested fields included:** Option assessment, fixed quote, monthly costs/per-order fees, tools, maintenance, similar-project honesty.

```text
Sample: [INSERT SELF-BUILT LOCAL SAMPLE LINK OR ATTACHMENT] is my own self-built local before/after sample on a synthetic app, with a duplicate-order guard pattern and an 8/8 Playwright smoke test. finance_reconcile_check.py is my own local Python check for order and payout mismatches. It is not a paid launch, merged PR, or client project.
My recommendation is Option A. Customily layers are fixed inputs, so PDF generation is cheaper and more reliable than a photo-to-line-art pipeline.
Fixed price for Option A: $480. Scope: Shopify order webhook, cover and interior PDF assembly, Lulu Print API sandbox submit, tracking updates, duplicate-order guard, and error alerts. Timeline: 10 business days from access.
I have not shipped a Lulu or Customily build before. I will prove the flow in the Lulu sandbox first and share the test log before go-live.
Estimated running cost: Make or n8n free tier if volumes fit, plus your existing Customily and Lulu fees. I will confirm current per-order fees before start.
Maintenance: $60/month for monitoring and fixes, or $50 per incident. Tools: Make or n8n + Shopify webhooks + Lulu Print API.
```

#### Draft 7 — r/forhire `u/sumitbmit`, Remote Tech Roles (Rail 3, Cash-Floor · Reddit DM)

**Route:** Reddit direct message to `u/sumitbmit`  
**Buyer-requested fields included:** Role applied for, stack, availability, location/timezone, rate expectation.

```text
Hi — I am applying for the Senior AI / Full Stack Engineer role ($3,500–$5,500/month) from your December 16 post.
Sample: [INSERT SELF-BUILT LOCAL SAMPLE LINK OR ATTACHMENT]. It is my own self-built local before/after 12-check audit on a synthetic app, with an 8/8 Playwright smoke test. It is not a paid launch, merged PR, or client project.
My stack: React/Next.js, TypeScript, Python, Supabase/PostgreSQL, Playwright, and daily Claude/Codex use.
I am in India (IST, UTC+5:30) and can overlap US Eastern mornings. I can start [INSERT START DATE].
Availability: [INSERT HOURS/WEEK]. Rate: [INSERT RATE WITHIN YOUR POSTED RANGE].
I have no client logos, certifications, or prior paid launches to claim. The sample above is my own self-built local work.
```

#### Draft 8 — genieX, AI Solution Architect Contract (Rail 3, stretch · Wellfound)

**Route:** Wellfound job 5101370 → Apply Now (free Wellfound account)  
**Buyer-requested fields included:** Relevant proof, contract availability, hourly rate, honest seniority gap.

```text
Sample: [INSERT SELF-BUILT LOCAL SAMPLE LINK OR ATTACHMENT]. It is my own self-built local before/after 12-check audit on a synthetic app, with an 8/8 Playwright smoke test. finance_reconcile_check.py is my own local Python data check. It is not a paid launch, merged PR, or client project.
I focus on checks for AI-built apps: RLS, auth, webhook idempotency, and AI cost controls.
I have [INSERT X] years in software and have not led enterprise GenAI architecture at the 8-year level your post requests. I can own the evaluation, RAG and guardrail test plan plus the Playwright verification suite.
Rate: $30/hour, contract, remote from India. Availability: [INSERT HOURS/WEEK], with overlap for US Central and Eastern mornings.
Paid trial offer: a fixed $250 one-week architecture and test-gap review of one GenAI module.
Ready to start [INSERT DATE]. No client logos, certifications, or prior paid launches claimed.
```

#### Alternate quick draft — JWC Distribution, Amazon Account Health Specialist (Rail 2 ops · Himalayas)

Use only if you want a fast India-eligible contractor application and can truthfully describe e-commerce casework discipline. This is the live India-only variant at `$9–$14/hr`; it is e-commerce ops, not finance reconciliation, and it is below the target hourly band.

```text
Sample: [INSERT SELF-BUILT LOCAL SAMPLE LINK OR ATTACHMENT]. It is my own self-built local before/after audit documentation on a synthetic app, with an 8/8 Playwright smoke test. It is not a paid launch, merged PR, or client project.
I apply for the Amazon Account Health and Case Management Specialist role (Remote, India, $9–$14/hour, contractor).
I build clear case files with evidence, dates, root cause, and next action. I write short, accurate updates for busy owners.
Availability: [INSERT HOURS/WEEK] IST, with [INSERT OVERLAP] US Eastern overlap. Start: [INSERT DATE].
My work history is software and automation, not Amazon Seller Central casework. I will not claim account-health experience I do not have.
```

#### Gravity Forms / ANB Australasia alternate (live, low priority)

- **Route:** Email `Info@anb.com.au`. Source: [WordPress Jobs post](https://jobs.wordpress.net/job/gravity-form-specific-and-word-press-specific/), posted December 12, 2026, live HTTP 200.
- **Buyer asks for:** an AUD fixed quote, availability, and two examples (one Gravity Forms/CRM fix).
- **Why it is low priority:** outside the verified stack. There is no pre-written draft. Send only if you have truthful Gravity Forms/CRM examples before the December 23 overseas cutoff. State the gap plainly and do not claim Gravity Forms or CRM client history, paid launches, or merged PRs.

### 11:30–12:30 IST — Publish Week 1 Teardown #1 and live showcase comments

- **Optional publication.** Use the Week 1 examples as background. Write your own account of work you can explain. Use only verified links and mark synthetic examples clearly. Skip posting if you lack permission or a relevant result.
- **Post 1–2 genuinely helpful comments** on the verified live showcase threads in the same pack. Answer the technical question first. Use architecture-level advice only. No payloads, no live probing, no exploit steps, no hard sales pitch, and no links unless the founder asks for a checklist. Good first choices are Thread 1 (HN Winter Post) and Thread 3 (Dev.to CineHindi).
- **Accounts:** HN, Dev.to, Indie Hackers, and GitHub all need a signed-in account to publish. Leave the first 10 minutes after posting free to reply to early comments.

### 12:30–13:30 IST — Lunch and walk (break)

No work.

### 13:30–15:30 IST — Invoice pre-send check and bench forms

- **Invoice pre-send checklist:** complete every box in the invoice block below before any invoice leaves. Confirm legal name as on PAN, PAN, address, invoice number (`INV-2026-27-001`), invoice date, buyer legal name and address, one SAC code (`998313` or `998314`), amount and payment schedule that match the scope note, GST wording, IMPS/NEFT bank details, UPI fallback only up to `₹1,00,000/day`, and authorized signatory. Never send an invoice before the buyer agrees to the scope and terms. Confirm any TDS withholding directly with the payer. Do not assume a single triage ticket avoids TDS.
- **Agency bench forms:** submit only with live, truthful links or a truthful attached CV/portfolio where the form accepts it. If you include the self-built sample repo, proof page, 1-page Profile PDF, or LinkedIn URL, each must be live and truthful. Prioritize **Amplifirm** ([Integration Developer](https://www.amplifirm.com/careers/integration-developer/)), **Bejamas** ([Freelance Hub](https://bejamas.com/freelance-hub)), and **Steadman Hub** ([HubSpot Contractor Community](https://www.steadmanhub.com/hubspot-contractor-community-/), note the extra hyphen before the trailing slash). Use the pre-filled form answers in the Lead C section. The remaining verified benches are Sidekick Strategies, Market Veep, The Taproom, revpack, and Storetasker. These are January pipeline only. No December cash.

### 15:30–16:00 IST — Afternoon break

No work.

### 16:00–18:00 IST — Eligible invited requests, P7 log, and 18:00 gate

- **Eligible requests only:** scan only invited channels and open public application routes that state a direct route. Send or apply only to eligible, open, paid requests. Skip closed, unpaid, or ineligible posts. No forced daily quota. Log every send in P7. Do not buy Upwork Connects. Do not send cold Gmail, cold WhatsApp, cold calls, generic forms, or unsolicited DMs.
- **18:00 IST gate:** record in writing which leads have a named approver, written scope, and payment path. Decide the warm-CA GSTR-9 exception. Keep it only if a known CA commits in writing by 18:00 IST to one single-GSTIN ITC working-paper job at `₹15,000–₹35,000` with 100% advance and CA filing. If not, kill GSTR-9 for December.
- **Risk reminders:** treat every lead as an unconfirmed buyer claim until payment terms are in writing. Do not pay for Connects, accounts, or trial access. Do not do unpaid tests. Reply only through the routes listed in the drafts. Do not spend more than 10 minutes on old targets (Startupbricks form, Weekday-1 form, WebIndia form).

## Archived — Monday, December 21 — historical schedule from 12:00 IST (do not execute)

> [!warning] Archived historical schedule. Do not execute this section. Old copy, old claims, old quota, and old deployment gates in this archived section do not apply. The active Day 1 runbook is **Tuesday, December 22 — Day 1 live execution runbook (08:30 IST start)** at the top of this note.

This schedule replaced the old 08:30 start. The 90-second video clips are cut from today's critical path. Do not send old copy. Do not send Lead A or Lead C until the public proof repo is published. The repo at `04-Business/1-Current-Business/Tools/launch-gate-demo/` is already **BUILT & VERIFIED locally** (26 files, git `main`, `before-report.md` NO-GO, `after-report.md` 12/12 PASS, `tests/playwright_smoke.py` 8/8 PASS). It only needs `git remote add origin <repo-url> && git push -u origin main` to go live.

| Time (IST) | Hours | Block | Output |
| --- | ---: | --- | --- |
| 12:00–12:45 | 0.75 | Publish proof repo and pre-fill invoice sheet | The repo at `04-Business/1-Current-Business/Tools/launch-gate-demo/` is **BUILT & VERIFIED locally** (26 files, git `main`, `before-report.md` NO-GO, `after-report.md` 12/12 PASS, `tests/playwright_smoke.py` 8/8 PASS). Run `git remote add origin <repo-url> && git push -u origin main` to publish it. Confirm the live URL and every proof link return HTTP 200. Replace every placeholder. Open the private invoice sheet and fill legal name, PAN, address, invoice number, date, SAC choice, IMPS/NEFT bank details, and UPI fallback (`≤ ₹1L/day`). |
| 12:45–13:15 | 0.5 | Send Lead A and Lead B | Send the corrected Ignite Edu Future email and the rewritten Vinyl-Fencing reply. Lead A offers one MVP first at Tier 2, or both MVPs as a ₹95,000 Tier 3 bundle, or a ₹15,000 Fast Triage. Plain text. Include one public proof URL. Log sent times. |
| 13:15–13:30 | 0.25 | Log and reply check | Record sends in P7. Answer any fast reply. |
| 13:30–15:30 | 2.0 | Zero-connect direct hunt and 2 public teardowns | Scan zero-connect invited boards and direct contract sources. Reply or apply to at most 3 qualified posts. Publish 2 compliant public value teardowns on public Lovable/Bolt/Supabase/Next.js showcase apps or repos where the community allows it. |
| 15:30–17:00 | 1.5 | Submit top agency benches and direct part-time contract roles | Submit Lead C forms only if the proof repo, LinkedIn URL, and 1-page PDF CV are all live and truthful. Otherwise skip and return December 22. Apply to 2 direct part-time or paid-trial roles at `$1,200–$2,500/mo` or `₹50k–₹1.2L/mo`. |
| 17:00–18:00 | 1.0 | Delivery reserve or invited-request replies | Deliver any paid scope that arrives first. If none, reply to invited requests only. Zero cold sends. |
| 18:00–19:00 | 1.0 | Reply check, payment watch, P7 log, Tuesday queue | Answer any reply. Record sends, proof links, teardowns, hours, and `₹0` cash. Queue Tuesday blocks and the one permitted follow-up window. |
| 19:00–20:00 | 1.0 | Buffer and close | Finish delivery overflow. Close at 20:00. |

**Monday 19:55 check:** Proof repo published from the BUILT & VERIFIED local folder and live with HTTP 200, invoice sheet ready, Lead A sent, Lead B sent, 2 public teardowns published, top agency benches submitted only if all links are live, and 2 direct contract applications logged. If any item is not done, use the 19:00 buffer. Do not move it into Tuesday selling time.

## December 22–31 — hour-by-hour and gates

### Tuesday, December 22 — 8h

> [!important] Active Day 1 runbook
> This table is the summary. Use the full **Tuesday, December 22 — Day 1 live execution runbook (08:30 IST start)** section at the top of this note for commands, drafts, and gates.
> Paid delivery replaces lower-priority work in these daily tables. Use up to four hours on each of Dec 22, 23, 24 and 26. If staying home, the same limit applies Dec 28–30. Check remaining hours before each quote. Keep the day within eight hours. Never count these hours twice.

| Time (IST) | Hours | Block | Output |
| --- | ---: | --- | --- |
| 08:30–09:05 | 0.58 | 3-Command Turnkey Launch (recommended; not a blocker for every reply) | Publish the self-built local sample repo if you use a link, deploy `proof-page/` if you use it, and generate the 1-page A4 Engineer Profile PDF. If the buyer accepts a truthful attached CV or portfolio, deployment is not required. |
| 09:05–09:45 | 0.67 | Check Ignite Edu Future | Choose one role only if eligible. Use the matching subject and the requested evidence below. Aim for 10:00 IST. Skip if closed or past 12:51 IST on December 22. |
| 09:45–11:30 | 1.75 | Top 8 Tuesday candidates (Ignite counted once) | Eligible open paid requests via invited channels or open public application routes only. Ignite (Draft 1), Vinyl (Draft 2, only with real site examples and AI experience), n8n 336010 (Draft 3, $300 escrow; exclude from Dec cash), STL 336171 (Draft 5, skip if live demo or actual integration missing), Insiders (Draft 4), r/forhire (Draft 7), Carla (Draft 6), genieX (Draft 8). Ignite is sent at 09:05 if eligible. No forced daily quota. |
| 11:30–12:30 | 1.0 | Buyer replies and optional public example | Handle buyer questions first. Share your own example only where permitted. If no example is ready, use this hour for eligible paid requests. |
| 12:30–13:30 | — | Lunch and walk (break) | No work. |
| 13:30–15:30 | 2.0 | Invoice pre-send check and bench forms | Verify the invoice pre-send checklist. Submit Amplifirm, Bejamas, Steadman Hub, and other verified bench forms only with live, truthful links or a truthful CV/portfolio where accepted. |
| 15:30–16:00 | — | Afternoon break | No work. |
| 16:00–18:00 | 2.0 | Eligible invited requests, P7 log, and 18:00 gate | Reply or apply only to eligible, open, paid requests via invited channels or open public application routes. No forced daily quota. Log sends. Complete the 18:00 gate. |

**December 22, 12:51 IST — Lead A listing cut-off:** The Ignite Edu Future Torre listing expires. Apply by email before this time only if the listing is open and you are eligible. The 10:00 IST target is the internal aim only. **December 22, 18:00 IST — lead and warm-CA gate:** Record in writing which leads have scope, approver, and payment path. Decide the warm-CA GSTR-9 exception. If no known CA commits in writing to one single-GSTIN ITC working-paper job at `₹15,000–₹35,000` with 100% advance and CA filing, kill GSTR-9 for December. **Rail cutoff:** 03:30 IST was the planning cutoff for US ACH to Skydo (December 21, 17:00 ET). Log it. Do not promise US ACH credit after it.

### Wednesday, December 23 — 8h

| Time (IST) | Hours | Block | Output |
| --- | ---: | --- | --- |
| 08:30–09:00 | 0.5 | Open | Bank check and replies. |
| 09:00–10:30 | 1.5 | Selling | Send one follow-up only where the buyer replied or the listing invites it. Otherwise apply or reply to invited requests. Log every send. |
| 10:30–12:00 | 1.5 | Optional proof | Use an existing synthetic example if it helps an eligible buyer. Publish only with permission. Otherwise return to paid work or invited requests. |
| 12:00–12:30 | 0.5 | Sample repo | Add captions and links. Verify zero client names, keys, or personal data. |
| 12:30–13:30 | — | Lunch and walk | No work. |
| 13:30–15:00 | 1.5 | Delivery reserve | Paid scope first. If empty, run the Rescue Pack runbook against a timer. |
| 15:00–16:00 | 1.0 | Invited requests for January | Reply only to eligible requests. If none qualify, follow up on current commitments. |
| 16:00–17:00 | 1.0 | Finance & Ops sample | Build the synthetic multi-system tie-out fixture for the January Desk tier. Confirm the exception ledger columns and replay guard. |
| 17:00–17:30 | 0.5 | P7 and cutoff log | Log the evidence available. Apply the 18:00 decision rule to replies received by that time when opening the next workday. |

**December 23 at 18:00 IST** — Check for written confirmation of the scope, budget, approver and payment date. If no buyer confirms all four, use your next sales block for a one-day domestic request. Offer a ₹4,900 check of two redacted order exports or seek a paid trial. If there is no suitable request, log zero. Treat the overseas screening date as a planning cutoff. Count money only when the bank credits it.

### Thursday, December 24 — 8h, travel gate, US early close

| Time (IST) | Hours | Block | Output |
| --- | ---: | --- | --- |
| 08:30–09:00 | 0.5 | Open | Bank check and replies. |
| 09:00–10:30 | 1.5 | Delivery reserve | Paid scope or scoped replies. |
| 10:30–12:30 | 2.0 | Rescue Pack timed dry run | Run the audit + fix PR + Playwright smoke test runbook start to finish with a timer. Fix slow steps. |
| 12:30–13:30 | — | Lunch and walk | No work. |
| 13:30–15:00 | 1.5 | Paid requests and replies | If the December 23 fallback applies, look for a one-day domestic order check or paid trial. Otherwise handle qualified replies. Skip unrequested pitches. |
| 15:00–16:00 | 1.0 | **Travel gate** | Write the decision in P7. See the rule below. |
| 16:00–17:00 | 1.0 | Bank and P7 close | Record any cleared credit and fees. Confirm no US payment is promised after 21:30 IST. |
| 17:00–17:30 | 0.5 | January Week 1 queue | Queue January 4–9 partner list and blocks. Close at 17:30. |

**December 24, 15:00 IST — travel gate:**
- **GO** only if both are true: cleared business cash in the bank by 15:00 IST is at least `₹1,50,000` excluding the ring-fenced move fund, and no paid delivery is due December 28–31.
- **NO-GO** if either test fails. Stay and work normal days December 28–31. The default expectation is **NO-GO**.
- If traveling, use December 28–30 for scouting and agreed check-ins only. No client delivery or new starts. Leave the move fund untouched by business expenses.
- **December 24, 21:30 IST** — Consider a US Fedwire transfer for the December forecast only if Skydo confirms the expected timing in writing. Count only actual bank credit.

### Friday, December 25 — holiday freeze (IMPS and NEFT stay open)

| Time (IST) | Hours | Block | Output |
| --- | ---: | --- | --- |
| 08:30–09:00 | 0.5 | Open | Bank check by IMPS and NEFT only. Replies. |
| 09:00–11:00 | 2.0 | Optional buyer replies | Answer invited requests only. Skip publication if there is no useful example. |
| 11:00–12:30 | 1.5 | Optional admin | Keep the holiday free of delivery commitments. Review bank records if needed. |
| 12:30–13:30 | — | Lunch and walk | No work. |
| 13:30–15:30 | 2.0 | Finance & Ops sample build | Build the synthetic Shopify/Stripe/payout reconciliation sample and exception ledger. |
| 15:30–17:00 | 1.5 | Prep Saturday | Queue December 26 blocks. Read the January plan. |
| 17:00–17:30 | 0.5 | P7 | Log actual receipts only. Close. |

### Saturday, December 26 — fourth Saturday, bank holiday (IMPS and NEFT only)

| Time (IST) | Hours | Block | Output |
| --- | ---: | --- | --- |
| 08:30–09:00 | 0.5 | Open | IMPS check and replies. |
| 09:00–10:30 | 1.5 | Invited requests | Respond to matching paid domestic requests or use this block for funded delivery. |
| 10:30–12:00 | 1.5 | Delivery | Prioritize accepted work. If there is none, review outstanding quotes and invoices. |
| 12:00–12:30 | 0.5 | Reply check | Answer any reply. |
| 12:30–13:30 | — | Lunch and walk | No work. |
| 13:30–15:30 | 2.0 | Delivery or January prep | Use up to four delivery hours across the day. Use the remaining time to review the existing synthetic example. |
| 15:30–17:00 | 1.5 | Weekly review | Count invited requests sent, replies, real conversations, teardowns, paid orders, and cleared cash. Update P7. |
| 17:00–17:30 | 0.5 | Buffer | Close at 17:30. |

**Saturday 17:00 check** — Reconcile actual bank credits. Exclude payment promises. Follow the December 24 travel decision.

### Sunday, December 27 — 0h business work

Rest and sleep. Travel only if the December 24 gate was GO. No messages, outreach, or proof work.

### Monday, December 28 – Wednesday, December 30 — NO-GO branch (8h each day)

| Day | Time (IST) | Hours | Block | Output |
| --- | --- | ---: | --- | --- |
| Mon 28 | 08:30–09:00 | 0.5 | Open | Bank, replies, P7. |
| | 09:00–11:00 | 2.0 | Selling | Replies and invited requests. Permitted follow-ups only. |
| | 11:00–12:30 | 1.5 | Delivery | Paid scope first. **No new builds without cleared advance.** |
| | 12:30–13:30 | — | Lunch and walk | No work. |
| | 13:30–15:30 | 2.0 | January Week 1 build | Finance & Ops synthetic tie-out on test exports. List 10 invited partner targets: accounting and RevOps firms, Shopify and Stripe agencies. |
| | 15:30–16:30 | 1.0 | Rescue proof pack | Add a fix-included Rescue Pack example with before/after Playwright test output. |
| | 16:30–17:30 | 1.0 | P7 and cutoff note | Record the 22:30 IST hard-stretch Fedwire cutoff. Do not promise December credit. Close. |
| Tue 29 | 08:30–09:00 | 0.5 | Open | Bank, replies. |
| | 09:00–11:00 | 2.0 | Selling | Replies and invited requests. |
| | 11:00–12:30 | 1.5 | Delivery | Paid scope first. |
| | 12:30–13:30 | — | Lunch and walk | No work. |
| | 13:30–15:30 | 2.0 | January partner prep | Write the 5-line Finance & Ops Desk pilot scope and pass or fail checklist. |
| | 15:30–16:30 | 1.0 | Public sample refine | Keep clips Unlisted until December 30 unless the community allows public posting. |
| | 16:30–17:30 | 1.0 | P7 | Reconcile any cleared credit. |
| Wed 30 | 08:30–09:00 | 0.5 | Open | Bank, replies. |
| | 09:00–10:00 | 1.0 | Review proof and replies | Follow up on active requests. Share an example only if it is useful and permitted. |
| | 10:00–12:00 | 2.0 | Selling | Replies and invited requests only. |
| | 12:00–12:30 | 0.5 | Reply check | Answer any reply and log. |
| | 12:30–13:30 | — | Lunch and walk | No work. |
| | 13:30–15:30 | 2.0 | Delivery | Paid scope first. **18:00 IST delivery cutoff.** |
| | 15:30–16:30 | 1.0 | January Week 1 calendar | Put the January 4–9 blocks and checkpoints on the calendar. |
| | 16:30–17:30 | 1.0 | P7 and December 31 prep | Close prep. |

**December 28 rule:** No advance credited means no new December builds. Only small same-day domestic checks or January deposits can start. **December 30, 18:00 IST:** finish all paid delivery. No new starts after this cutoff.

### Thursday, December 31 — books only

| Time (IST) | Hours | Block | Output |
| --- | ---: | --- | --- |
| 08:30–09:00 | 0.5 | Open | Bank and IMPS check. |
| 09:00–11:00 | 2.0 | Acceptance records | Check written sign-off and outstanding balances for completed jobs. No new delivery. |
| 11:00–12:30 | 1.5 | Reconcile | Cleared INR, fees, refunds, e-FIRAs. Protect the entire refundable or unearned advance. `$70–$100` is never a cap. |
| 12:30–13:30 | — | Lunch and walk | No work. |
| 13:30–15:00 | 1.5 | Close December | Close P7. Log gross, net, hours, and actual cash. |
| 15:00–16:30 | 1.5 | Activate January | Verify essentials first. Keep `$0` default spend. Do not buy Smartlead, mailboxes, or Connects. |
| 16:30–17:30 | 1.0 | January opening | Save the closing balance, unpaid invoices and next bill. Keep January 1–3 free. |

### December rail cutoffs (IST)

| Cutoff | Time | Coverage |
| --- | --- | --- |
| US ACH to Skydo | December 22, 03:30 IST (December 21, 17:00 ET) | Internal planning cutoff. Confirm timing with the provider. |
| UK FPS, EU SEPA, direct SWIFT | December 23, 17:30 IST (12:00 GMT, 13:00 CET) | Confirm the sending bank’s cutoff. Settlement may be later. |
| US wire | Dec 23 at 22:30 IST (12:00 ET) | Example sending time after the 18:00 screening cutoff. Exclude it from the December forecast. Only the documented Fedwire exception below can extend screening. |
| US Fedwire exception | December 24, 21:30 IST (11:00 ET) | Exception only with written Skydo confirmation of credit by December 31. |
| US Fedwire hard-stretch | December 28, 22:30 IST (12:00 ET) | Do not promise December credit. Exclude from December planning. |
| India IMPS and NEFT | Through December 31 | Confirm the payer’s bank limits and count only actual credits. |

## January 2027 — Weeks 1–4 cadence

**January capacity** — Work January 4–30 for 24 days at eight hours a day. The four weeks total 192 hours. Inside sales time allow up to 30 minutes daily for contracts. Split the remaining sales time 80% for launch work and 20% for reconciliation until a switch applies. January 17 and 24 are Sunday cutoffs. Prepare each review on Saturday within the eight hours. Check any new bank credits on Monday before acting. Sunday stays free.

| Week | Dates | Hours | Focus | Deliverable | Gate |
| --- | --- | ---: | --- | --- | --- |
| Rest | Jan 1–3 | 0h | No starts or admin. | Use the Dec 31 closing record. | Check balances in the Jan 4 opening block. |
| Week 1 | Jan 4–9 | 48h | Start with 80% of selling time on launch work and 20% on reconciliation. Allow up to 30 minutes per day for optional contract searches within the day. | Record payments and distinct written buyer conversations. | **Jan 9** — With no paid job and fewer than three buyers confirming the problem, budget, approver and payment date, shift half of next week’s launch prospecting time to paid trials or short domestic work. Stop a source after 15 eligible attempts with zero qualified conversations. |
| Week 2 | Jan 11–16 | 48h | Prioritize paid delivery. | Use the deadline for the job. A review takes 24–48 hours. Rescue takes 72 hours. | Jan 12 — If three buyers discuss Rescue and no review is paid, offer a paid review. |
| Week 3 | Jan 18–23 | 48h | Scale Finance & Ops if the Jan 17 gate passes. Deliver. Send one referral ask to every buyer. | First Finance & Ops pilot or second Rescue Pack signed. Referral asks logged. | **Jan 17:** One paid Finance & Ops agency pilot or 2+ repeat-capable agency conversations → shift up to 30% of selling time to the Desk. Else keep it inbound only. |
| Week 4 | Jan 25–30 | 48h | Collect and finish delivery. Close January records. Run Continuity Drill #1 on January 30. | January close and drill log. | **Jan 24:** Gross bank-cleared cash below `$1,000` → freeze new builds over 6 hours; sell only Triage tickets, Finance & Ops checks, and paid-trial contract work. **Jan 25:** collection and screening cutoff. **Jan 30:** close and drill. |
| Month end | Jan 31 | 0h | Sunday off. | Prepare the close on Saturday. | Check Jan 31 credits on Feb 1. |

### January daily blocks (8h max, Monday to Saturday)

| Time (IST) | Hours | Block |
| --- | ---: | --- |
| 08:30–09:00 | 0.5 | Open: bank, replies, P7. |
| 09:00–11:30 | 2.5 | Paid delivery or Primary Lane build. |
| 11:30–12:30 | 1.0 | Selling: invited requests, replies, and warm asks. Primary 80%, Finance & Ops 20%. |
| 12:30–13:30 | — | Lunch and walk. No work. |
| 13:30–15:00 | 1.5 | Paid delivery or partner calls. |
| 15:00–16:00 | 1.0 | Check paid requests and respond to buyers. Share a public example only when useful and allowed. |
| 16:00–16:30 | 0.5 | Optional search for a paid trial or part-time role. Use any remaining time for replies. |
| 16:30–17:30 | 1.0 | Records, collections, next-day queue, gate checks. |

Call days shift to 11:30–20:00 IST with a 30-minute break. Never exceed 8 hours. Sunday is 0h.

## Ready-to-send proposals

**Send rules before any message:**
- Re-open the original post or thread. Confirm the recipient, the terms, and that the post is still open and paid. Skip any listing that is closed, unpaid, or ineligible. No forced daily quota.
- Use plain text only. For invited job posts and open public application routes, include **one** link to the self-built local before/after sample if it returns HTTP 200, or attach a truthful CV or portfolio if the buyer accepts it. Attach a CV or portfolio only when the buyer's route or reply accepts it. Keep unprompted cold-style email link-free.
- **Show the sample FIRST.** Lead with the self-built local before/after sample or a truthful attached CV or portfolio. Then state the honest line: "I do not claim third-party client logos, partner status, merged PRs, paid launches, or a pen-test certificate." The sample is not proof of paid launches, PRs, or clients.
- Follow the buyer's stated application route when it asks for a CV, GitHub or portfolio link, relevant projects, availability, or expected fees.
- Add the real phone number or postal address only if Rishi wants it on the invoice. Never invent an address.
- One follow-up only, and only if the buyer replied or the listing invites it.
- Disclose the boundary once, neutrally: code and config audit plus staging fixes, not a certified penetration test. Before promising any refund on an overseas payment, confirm the return route and fees in Skydo's refund policy: https://www.skydo.com/refund-policy.

### Lead A — Ignite Edu Future (Chennai) — Launch-Gate Rescue (one MVP first)

**Send to:** `outreach@ignitededufuture.com`  
**Subject:** `Senior Freelancer – MVP Review`  
**Source:** [Torre job canonical post](https://torre.ai/post/DWVBRLqW-ignite-edu-future-technical-intern-junior-full-stack-developer-senior-full-stack-engineer-technical-auditor), posted December 19, 2026. **Listing cut-off: December 22, 2026 at 12:51 IST.** The old `/jobs/` URL redirects to `/post/`.

**Attach or link:** the generated truthful 1-page A4 Engineer Profile PDF from `engineer-profile/build_profile_pdf.py`. **Include:** a live sample repo URL or proof page URL only if it returns HTTP 200. If the buyer accepts a truthful attached CV or portfolio, attach it; deployment of the sample repo and proof page is not required before this reply. **Timing:** internal aim is **10:00 IST on Tuesday, Dec 22**. The listing cut-off is **12:51 IST on Dec 22 only**. Skip Ignite if the listing is closed or you are not eligible. The short Draft 1 in the Tuesday runbook above is the exact send copy. Before you promise any overseas refund, confirm the return route and fees in Skydo's refund policy: https://www.skydo.com/refund-policy.

```text
Subject: Senior Freelancer – MVP Review

Hi Ignite Edu Future team,

You asked for a senior freelancer to review BloodBridge and MOI (Lovable / React / TypeScript / Supabase), with CV, GitHub or portfolio, relevant projects, availability, and expected fees.

Sample first — self-built local before/after sample, clearly marked:
- Sample repo or attachment: [SELF-BUILT LOCAL SAMPLE LINK OR ATTACHMENT]
- Synthetic sample report: [SIMULATED LAUNCH-GATE PDF URL OR ATTACHMENT] (marked SIMULATED, fictional data)
This is not proof of paid launches, merged PRs, or clients.

I do not claim third-party client logos, partner status, or a pen-test certificate. This is a code and configuration audit plus staging fixes, not a certified penetration test.

Recommended: take one MVP first through a fixed-scope 72-hour Launch-Gate Rescue Pack.
- 12-check audit: RLS and grants on every public table, publishable-key access, service-role or secret keys in the client bundle, auth redirects and JWT claims, exposed RPCs, storage buckets, rate limits, Stripe/Razorpay webhook signatures and idempotency, error leaks, and CORS/security headers.
- Staging fix PRs for the critical RLS, auth, key, and webhook blockers, ready for your review and merge.
- Playwright smoke test for the critical flow, with a check you can rerun.
- 45-minute walkthrough with your intern.

Fees (one MVP at Tiers 1–2; explicit two-MVP bundle below):
- Fast Launch Triage: ₹15,000, 24 hours, read-only scan plus ranked fix plan plus 20-minute call. 100% credited toward the Rescue Pack if you continue within 14 days.
- Launch-Gate Rescue (Audit + Fix Pack): ₹49,000–₹59,000 for ONE MVP. 50% advance by IMPS or NEFT (₹24,500–₹29,500), balance when the fix PRs pass staging checks.
- Both BloodBridge and MOI as a two-MVP bundle: ₹95,000, delivered as a Full Hardening & Launch Sprint over 5–7 days with one report per MVP.

The 72-hour clock starts when the advance clears and read-only repo access is active. If I miss the clock, I refund the advance in full by the agreed return route. Your team merges and deploys; I do not write to production.

My relevant production work includes [PROJECT, YOUR ROLE AND RESULT]. The separate portfolio demo uses synthetic data. My contribution to that demo was [YOUR ACTUAL WORK AND HOW YOU VERIFIED IT].

I’ve attached my CV and included my portfolio at [LINK]. I’m available from [DATE] for [HOURS PER WEEK] in IST. The package includes one 45-minute walkthrough. We can agree on a separate fee for ongoing mentoring.

If useful, reply with the repo link for one MVP and the named approver. I will send the one-MVP scope note and invoice first. Read-only access is requested only after the advance clears.

Rishi
```

**If they reply or ask for proof:** Send the self-built local sample repo and `Launch-Gate-Report-SIMULATED.pdf`. State plainly: "Synthetic demo, not client work." Quote the Tier 3 Full Hardening Sprint only for the explicit two-MVP bundle above, or after a Rescue Pack is delivered. A second MVP is not included in a Tier 2 fee. The `₹15,000` Fast Launch Triage is visible in the first message, not hidden. **One follow-up only:** "Still open for the 72-hour Launch-Gate Rescue Pack on one MVP this week. Reply with the repo link and approver, and I will send the scope note and invoice." Nothing else.

#### Junior-role alternative — Ignite Edu Future (same route, subject `Technical Intern – MVP Review`)

Use this one-paragraph alternative only if you have no senior evidence and you are available for one month. Send only if the listing is open and you are eligible. Skip Ignite if the listing is closed or you are not eligible. Keep the original route `outreach@ignitededufuture.com` and the buyer-requested fields: CV/portfolio, own-contribution projects, availability, expected fees. Replace all placeholders with real facts before sending.

```text
Subject: Technical Intern – MVP Review

Hi Ignite Edu Future team, I’m applying for the paid one-month junior developer role. I’ve attached my CV. At [PROJECT LINK], I personally [CONTRIBUTION] and verified it by [CHECK]. My portfolio is [LINK]. I’m available for [HOURS] per week from [START DATE] for one month, and my expected stipend is [AMOUNT]. Could you confirm the assessment terms and first payment date?
```

### Lead B — Vinyl-Fencing.ca — public WordPress + Codex/Bolt application (real site examples and AI experience required)

**Send to:** `vinylfencing@me.com` (listed as the application route on the post)  
**Subject:** `Re: WordPress Jobs — Codex/Bolt site takeover, staging-first`  
**Source:** [WordPress Jobs post](https://jobs.wordpress.net/job/website-developer-freelancer/), posted December 18, 2026. This is a public application, not an invited reply. Send only if you have real site examples and real AI experience. Skip Vinyl if either is missing. Quote the initial fee only after scoping.

```text
Hello Jerry,

I saw your December 18 WordPress Jobs post for vinyl-fencing.ca. You have already run an OpenAI Codex audit and built a modern site direction with Bolt.new. I can take over the technical side and work through that existing audit rather than restart.

Sample first: my self-built local sample is [SAMPLE REPO URL OR ATTACHMENT]. It is a local before/after sample of the audit, staging fix-PR pattern, and Playwright smoke test. It is self-built, local, and not client work. I do not claim client logos, paid launches, merged PRs, or partner status.

Real site examples: [INSERT REAL SITE EXAMPLES]. AI experience: [INSERT REAL AI EXPERIENCE]. I test every change on staging before it goes near the live site.

A sensible first paid milestone:
- Clean redundant and repetitive code from the takeover.
- Repair and test the site forms.
- Improve speed and mobile behavior without disturbing the existing SEO structure.
- Ship it as a staging PR with a short change note and a pass test you can rerun.
If the staging pass test fails, I refund the fee in full by the agreed return route. If it passes, we can agree a fixed monthly block for ongoing maintenance.

About me: I am in India (IST, UTC+5:30) and can overlap UK hours. I do not claim WordPress client history beyond the real examples above. We agree the scope, fee, and pass test in writing before I start. Location: India (IST). Hourly rate: [REAL HOURLY RATE]. Monthly options: [REAL MONTHLY OPTIONS]. Availability: [REAL START DATE AND HOURS/WEEK]. The initial fee is quoted only after I scope the site.

To quote the initial fee, please send the site URL, a staging or repo link if you have one, your WordPress and plugin versions, the one task that is blocking you, and the result you want.

Rishi
```

**Send rules:**
- This is a public application only. WordPress is not an active lane. Do not count it as December cash unless a fixed scope is agreed and payment clears.
- Send only with real site examples and real AI experience. The sample repo is a generic local Launch-Gate sample, not a WordPress demo. Do not claim WordPress client work or a WordPress demo that does not exist. **There is no WordPress clip offer in this v2.0 script.** Do not promise a clip that does not exist.
- Include location, hourly rate, monthly options, and availability only with real values. Do not quote the initial fee before you scope the site. Scope first, then one fixed fee.
- Never ask for a WordPress admin password by email. Ask for a staging account or temporary login only after scope acceptance and payment.
- Before you promise a refund on an overseas payment, confirm the return route and fees in Skydo's refund policy: https://www.skydo.com/refund-policy.
- When they answer, use this shape:

```text
Scope: [one task only].
Deliverable: [the changed page or fix on staging, plus a short change note and PR link].
Pass test: [one test the buyer can run].
Fee: ₹[X] fixed. Time: [N] hours after payment and site access.
If the pass test fails on staging, the fee is refunded in full by the original or agreed return route.
Monthly block after it passes: ₹[Y]/month for [N] tasks or [N] hours. Agreed only after the pilot passes.
```

### Lead C — Amplifirm Integration Developer and Bejamas Freelance Hub (January bench)

**Pre-flight checklist — complete every box before submitting either form:**
- [ ] Self-built local sample folder is ready (`04-Business/1-Current-Business/Tools/launch-gate-demo/`; 26 files, git `main`, before NO-GO, after 12/12 PASS, Playwright 8/8 PASS). Publish it only if you include a URL; if you include a URL, it returns HTTP 200. If the form accepts a truthful CV or portfolio, deployment is not required.
- [ ] `order_sync_check.py` is included where you send the sample and runs on the synthetic workbook.
- [ ] 1-page PDF CV is exported and is under 3.5 MB.
- [ ] LinkedIn URL is real and opens in a private window.
- [ ] No placeholders remain in any form field and every claim is truthful. If any box is unchecked, skip Lead C today and return tomorrow.

**How to apply:** Both companies accept applications only through their own web forms. Amplifirm does not accept email applications. Submit both forms with only live, truthful links or a truthful CV/portfolio where the form accepts it. A public sample repo is optional when the form accepts a truthful CV or portfolio. If you include a repo URL, publish it first with `git remote add origin <repo-url> && git push -u origin main` and confirm HTTP 200. The CV/profile and LinkedIn URL must be real.

#### Shared contractor profile summary (paste into "Why this role" or profile)

```text
Independent integration engineer based in India. Self-built local sample: [SELF-BUILT SAMPLE REPO URL OR ATTACHMENT] shows a before/after Launch-Gate audit, staging fix-PR pattern, and Playwright smoke test on a synthetic app. It is my own local work, not client work, paid launches, or merged PRs. Stack: Node.js, TypeScript, Python, SQL, REST and GraphQL APIs. I do not claim third-party client logos, partner status, certifications, or paid history. I work best with one fixed-scope paid milestone and a written pass/fail test. Available for contract or part-time work from January 2027, with a daily UK overlap of 09:00–12:00 GMT (14:30–17:30 IST).
```

Delete any line that is not in the sample you attach or publish. Do not claim the HubSpot fixture unless it is in that sample.

#### Amplifirm — Integration Developer form answers

Source page: [amplifirm.com/careers/integration-developer/](https://www.amplifirm.com/careers/integration-developer/). Posted December 5, 2026. Remote. UK hours overlap. Contract, part-time, or freelance accepted. Apply through the page form only.

| Form field | Paste or select |
| --- | --- |
| Full name | Your real name |
| Email | Your real email |
| LinkedIn, CV, or portfolio link | Your real LinkedIn and, if you use it, the live self-built sample repo URL, or a truthful CV/portfolio. No placeholder. |
| Where you are based | India (IST) |
| Full-time, part-time, or contract | Contract or freelance |
| When could you start | January 2027, or a paid scoped pilot earlier |
| Day rate or salary expectation (optional) | Leave blank until scope is agreed, or enter your real day rate |
| Why this role (optional) | Paste the profile summary, then add: "Your Integration Developer role fits my focus: Shopify, ERP, order, stock, and payment flows with webhooks, retries, and error handling. I can work inside your written methods and keep a daily UK overlap of 09:00–12:00 GMT." |

**Gap to state if asked:** No production C#, Business Central, NetSuite, or Azure Logic Apps history. Do not claim it. Offer Node.js, TypeScript, SQL, REST and GraphQL, plus the self-built local reconciliation harness and local sample tests only.

#### Bejamas — Freelance Hub form answers

Source page: [bejamas.com/freelance-hub](https://bejamas.com/freelance-hub). Remote. B2B contract. 14-day payment cycle. 3–6 month engagements. No unpaid tasks. Reply in 3 business days. Form only.

| Form field | Paste or select |
| --- | --- |
| First and last name | Your real name |
| Email | Your real email |
| LinkedIn profile URL | Your real LinkedIn URL |
| Portfolio, personal site, or GitHub URL | Your real portfolio, personal site, or live self-built sample repo URL. Use only truthful links. |
| CV PDF | Your real 1-page PDF CV, 3.5 MB maximum |
| Current location (country) | India |
| Country of tax residence | India |
| Position | Freelancer Talent Pool – Multiple Roles |
| When are you available? | Within 1–2 weeks (January 2027) |
| Hours per month | 50–100 hours |
| Interested in a long-term collaboration? | Yes |
| B2B confirmation checkbox | Tick only if Rishi operates as a sole proprietor or solo company and can invoice under a B2B agreement. If not, do not tick it. Ask `hr@bejamas.com` first. |
| Why / profile note (if offered) | Paste the profile summary. Add: "Also relevant for front-end and integration work on Next.js and composable builds. The sample is synthetic and self-built. No paid launch, merged PR, or client work is claimed until a first paid pilot is complete." |

**Do not claim:** HubSpot Solutions Partner status, Shopify Partner status, Contentful, Storyblok, or Sanity experience, or any unnamed client work.

### Order-Sync invited-reply script (Secondary Lane — December entry)

Use only where the post or thread invites replies or proposals. Disclose the commercial interest. Do not send unsolicited DMs or email. **Never mention a 4-hour cap in buyer-facing copy.** The 4-hour limit is an internal capacity guardrail only.

**Public buyer post or invited order-sync request:**

```text
Hi [Name] — you wrote on [date] that [specific failure] after [last sync or retry]. Before I pitch: what did [Shopify / ShipRocket / Make]'s own retry already fix, and what is still missing after the last sync?

I'm Rishi, an independent engineer in India offering fixed-scope order-sync checks. I do one fixed, read-only check: one route, one 24-hour window, two redacted exports (max 100 rows each), hand-reviewed. Fee: ₹4,900 in India or $99 overseas, paid before the check; full refund if I do not deliver the written exception list within the agreed shift by the agreed return route. If a staging repair is needed, the total is ₹24,500 or $395 including this check: a staging-branch patch or PR, before/after reconciliation counts, and one revision. You deploy and roll back. If the staging pass fails, the balance is void and the first fee stays earned. No admin access, no customer personal data, no live retry.

Commercial interest: I am offering this paid service. If useful, reply here with: (1) platform and route, (2) what is still missing, and (3) who approves payment and when you can share the two redacted files.
```

**Agency overflow or partner route:**

```text
Hi [Name] — I saw your [date] post for [Make / n8n / Shopify] overflow work. I'm Rishi, an India-based independent engineer. Sample first: my self-built local sample is [SAMPLE REPO URL OR ATTACHMENT], and I can show a clearly marked synthetic reconciliation sample and the exact row-level check I would run. I do not claim client logos, paid launches, merged PRs, or client work.

I can take one narrow piece off your bench: a read-only order-sync audit on one route and one 24-hour window — two redacted exports (max 100 rows each), hand-mapped to reached / missing / duplicate / hold, with a written exception list and hold-before-retry note. Your agency pays $99 directly before the audit; one agreed shift after funds clear and files arrive; full refund by the original or agreed return route if I do not deliver. Your client stays yours; I do not contact them.

If that fits, tell me the route and who approves scope, and I will send the one-page scope and invoice.
```

**Scope confirm shape:** One route, one 24-hour window, two redacted exports, maximum 100 rows each, agreed columns. India `₹4,900` check or `₹24,500` total with repair. Overseas `$99` check or `$395` total with repair. Payment first. First fee refunded for non-delivery by the original or agreed return route. Protect the entire refundable or unearned advance; `$70–$100` is never a cap. Before promising any overseas refund, confirm the return route and fees in Skydo's refund policy: https://www.skydo.com/refund-policy. Staging repair includes a staging-branch patch or PR, before/after reconciliation counts, and one revision. The owner deploys and rolls back. Never ask for live retry, admin access, or customer personal data.

### Finance & Ops Reconciliation Pipeline invited-reply script (Secondary Lane — January scale tier)

Use only with an invited request, a warm agency reply, or a buyer who states a multi-system reconciliation pain. Non-tax, non-GST, non-filing. No ledger posting.

```text
Hi [Name] — you mentioned [Shopify / Stripe / Razorpay / QBO / Xero / warehouse export] records do not tie out each close. I'm Rishi, an India-based independent engineer. Sample first: my self-built local sample is [SAMPLE REPO URL OR ATTACHMENT] with a clearly marked synthetic exception sample. I do not claim client logos, paid launches, merged PRs, or client work.

I build a fixed-scope Python reconciliation pipeline across your chosen systems: matched, missing, duplicate, and held rows in one exception ledger, plus a replay guard so a rerun does not double-post or double-alert. Sample or redacted CSV/XLSX first. You approve every accounting treatment. Scope is non-tax, non-GST, and non-filing; no ledger posting in v1.

Bands: $790 single-source build, $1,590 core build, $2,990 full multi-system build (India ₹65,000–₹2,25,000). Optional monitoring after delivery. 50% to start, 50% when the agreed sample period ties out to control totals.

If useful, reply with the systems, one period, and who owns sign-off. I will send the one-page scope and invoice first.
```

## 12-point Launch-Gate Audit checklist

**Variables:** `SUPA_URL` is the project URL (`http://127.0.0.1:54321` locally or `https://<ref>.supabase.co`). `PUBLISHABLE_KEY` is the publishable key (`sb_publishable_...`) or the legacy `anon` JWT. It is designed to be public. **Never print or store** a secret key (`sb_secret_...`), a `service_role` JWT, a Stripe secret, or an app token in a report, chat, or script. For signed-in tests, add `Authorization: Bearer <user_jwt>`.

**Pass rule:** Launch-gate PASS requires all 12 checks to PASS. Any FAIL on checks **1, 3, 4, 7, or 10** is a NO-GO. Any other FAIL is a blocker with an owner.

1. **RLS enabled on every public table (auto, SQL).**
   ```sql
   select tablename, rowsecurity
   from pg_tables
   where schemaname = 'public'
   order by 1;
   ```
   Fail if any table shows `rowsecurity = false`. Also flag views in `public` without `security_invoker=on`. Fix: enable RLS and add owner-scoped policies.

2. **RLS policy coverage and permissive policies (auto SQL plus manual).**
   ```sql
   select c.relname, p.polname, p.polpermissive, p.polcmd,
          pg_get_expr(p.polqual, p.polrelid) as using_expr,
          pg_get_expr(p.polwithcheck, p.polrelid) as check_expr
   from pg_policy p
   join pg_class c on c.oid = p.polrelid
   join pg_namespace n on n.oid = c.relnamespace
   where n.nspname = 'public'
   order by c.relname, p.polname;
   ```
   Also check role grants to `anon`, `authenticated`, and `PUBLIC` in `information_schema.role_table_grants`. Fail if a private table has RLS but zero policies, if an `anon` or `PUBLIC` policy uses `true` for `USING` or `WITH CHECK`, or if `anon` has broad write grants. Fix: use `to authenticated` policies with `auth.uid() = user_id` in both clauses. Revoke write grants from `anon`.

3. **Publishable (`anon`) key privilege leak (auto REST probe, read-only).**
   ```bash
   while read -r t; do
     code=$(curl -s -o /tmp/probe.json -w '%{http_code}' \
       "$SUPA_URL/rest/v1/$t?select=*&limit=3" -H "apikey: $PUBLISHABLE_KEY")
     rows=$(python -c "import json;d=json.load(open('/tmp/probe.json'));print(len(d) if isinstance(d,list) else 0)" 2>/dev/null || echo 0)
     echo "$t,http=$code,rows=$rows"
   done < tables.txt
   ```
   Fail if HTTP 200 returns rows from a private table. Pass on 401, 403, or `[]`. A call with no `apikey` header must return 401. Record only status and row count. Never paste row values. Fix: enable RLS, revoke `anon` grants, or expose a public-column view.

4. **`service_role`, `sb_secret_`, or any other secret key in the client bundle (auto grep plus JWT decode).**
   ```bash
   npm run build
   grep -RInE "service_role|SERVICE_ROLE|sb_secret_|sk_live_|sk_test_|STRIPE_SECRET|SUPABASE_SECRET|PRIVATE_APP_ACCESS_TOKEN|OPENAI_API_KEY|ANTHROPIC_API_KEY" dist/ | cut -c1-180
   grep -RohE "eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+" dist/ | sort -u
   ```
   Decode the middle segment of each JWT. Fail if `dist/` contains any secret name or any JWT whose decoded `role` is not `anon`, especially `service_role`. The publishable key (`sb_publishable_...` or legacy `anon` JWT) is expected in the bundle and is not a failure. Check for `sb_secret_`. Check `VITE_`, `NEXT_PUBLIC_`, and `PUBLIC_` variables because they compile into the client. Confirm `.env*` is in `.gitignore` and production source maps are off. Fix: revoke and rotate the exposed key immediately. Move privileged calls to an Edge Function or server route that reads a server-only env variable. Record only file name and match count, never the value.

5. **Auth redirects, sessions, and JWT claims (manual code and browser plus URL probe).**
   Check Authentication → URL Configuration. Record Site URL and every Redirect URL. Fail on a wildcard or arbitrary origin in production. Probe in staging:
   ```bash
   curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' \
     "$SUPA_URL/auth/v1/authorize?provider=<provider>&redirect_to=https://evil.example"
   ```
   Grep for `redirect_to`, `redirectTo`, `emailRedirectTo`, `next=`, `returnTo`, `router.push(`, and `window.location`. Fail if a user-controlled value reaches a redirect without an allowlist. Fail if server code trusts `getSession()` without `getUser()`, or authorizes from `user_metadata`. Fix: exact redirect allowlist, validate `next` as a relative path, verify with `auth.getUser()` on every protected route, and authorize from `app_metadata` or RLS only.

6. **Client writes, ownership filters, and mass assignment (manual code).**
   Grep for `.insert(`, `.update(`, `.upsert(`, `.delete(`, `.rpc(`. Fail if a client payload can set `role`, `is_admin`, `plan`, `credits`, `balance`, `price`, `amount`, `paid`, `user_id`, `owner_id`, or `org_id`. Fail if an update or delete on a shared table lacks an ownership filter, or if an API route trusts `userId` from the request body. Fix: allowlist writable columns, move privileged writes to a server route or Edge Function, and derive the user from the verified JWT.

7. **RPC exposure and SQL injection (auto SQL plus manual).**
   ```sql
   select p.proname, p.prosecdef as security_definer, p.proconfig,
          has_function_privilege('anon', p.oid, 'EXECUTE') as anon_exec
   from pg_proc p
   join pg_namespace n on n.oid = p.pronamespace
   where n.nspname = 'public' and p.prokind = 'f'
   order by 1;
   ```
   Fail if any `SECURITY DEFINER` function is executable by `anon` and reads or writes private data. Fail if a `SECURITY DEFINER` function lacks a pinned `search_path` in `proconfig`. Fail on dynamic SQL in `prosrc` with `||` or `format(`, or on client-built `.or(`, `.filter(`, or `.rpc(` calls that pass raw request parameters. Fix: `revoke execute ... from public, anon`, grant to `authenticated` only, pin `search_path = ''`, add a role check inside, and use parameters.

8. **Storage buckets and upload paths (auto SQL and REST plus manual).**
   ```sql
   select id, name, public, file_size_limit, allowed_mime_types from storage.buckets order by name;
   select polname, polcmd, pg_get_expr(polqual, polrelid) as using_expr
   from pg_policy where polrelid = 'storage.objects'::regclass;
   ```
   Also list objects through the REST endpoint for each bucket with the publishable key. Fail if a sensitive bucket is `public = true` (invoices, IDs, medical or school files), if anonymous listing shows object names, if any signed-in user can upload or overwrite any path, or if code trusts `file.name` or the client MIME type. Fix: private bucket, owner-folder policy `(storage.foldername(name))[1] = auth.uid()::text`, signed URLs, size and MIME limits, random object names.

9. **Rate limits and abuse controls (manual config and code plus fixture burst).**
   Check Auth rate limits, CAPTCHA or Turnstile on signup, login, OTP, password reset, and public forms. Check per-user or per-IP limits on AI calls, exports, and paid actions. Check request body size caps and 429 handling. Send 25 rapid requests to one expensive endpoint on the fixture only. Fail if OTP, email sends, AI calls, or public writes have no limit, or if a client loop can repeat a paid call. Fix: server-side limits keyed by user and IP, CAPTCHA, quotas, log, and return 429.

10. **Stripe and webhook signature verification plus idempotency (manual code plus probe).**
    Grep for `constructEvent`, `stripe-signature`, `express.raw`, `bodyParser.raw`, `req.text()`, `event.id`, `idempotenc`, `checkout.session.completed`, `price_`, `unit_amount`. For India check `razorpay`, `x-razorpay-signature`, `hmac`, `sha256`. For Shopify check `x-shopify-hmac-sha256`. Fail if JSON is parsed before signature check, if the signature is not checked, if a secret key is in the client, if amount, price, credits, or plan comes from the request body, if there is no unique record for `event.id`, or if the webhook returns 200 to an unsigned request. Probe on staging or fixture: `curl -i -X POST "$APP_URL/api/webhook" -H 'Content-Type: application/json' -d '{}'` must return 400 or 401. Replay the same signed test event twice. The second must be a no-op. Note: Stripe retries live webhooks for up to 3 days. Shopify does not guarantee delivery, so add a reconciliation job. Fix: verify the raw-body signature, reject invalid signatures, store processed `event.id` with a unique key, derive price and credits server-side, and keep test and live keys separate.

11. **Error handling and data leaks (auto malformed probes plus manual logs).**
    ```bash
    curl -s -o /tmp/e1.json -w 'col http=%{http_code}\n' "$SUPA_URL/rest/v1/<table>?select=does_not_exist&limit=1" -H "apikey: $PUBLISHABLE_KEY"
    curl -s -o /tmp/e2.json -w 'fn http=%{http_code}\n' -X POST "$SUPA_URL/functions/v1/<fn>" -H "apikey: $PUBLISHABLE_KEY" -H 'Content-Type: application/json' -d '{bad'
    ```
    Fail if a response contains a stack trace, SQL error text, `PostgrestException`, hosting file paths, internal host names, or key fragments. Fail if logs print sessions, tokens, or full emails, if production shows debug overlays, or if source maps are public. Fix: return a generic body with a request ID, log details server-side only, redact logs, turn off debug, and remove public source maps.

12. **CORS, security headers, exposed files, and deploy settings (auto curl plus manual).**
    ```bash
    curl -sI "$APP_URL/" | grep -iE 'strict-transport-security|content-security-policy|x-content-type-options|referrer-policy|permissions-policy|x-frame-options'
    curl -sI -H 'Origin: https://evil.example' "$APP_URL/api/<route>" | grep -iE 'access-control-allow-origin|access-control-allow-credentials'
    for p in /.env /.git/config /config.json /api/debug; do echo "$p $(curl -s -o /dev/null -w '%{http_code}' "$APP_URL$p")"; done
    ```
    Fail if `Access-Control-Allow-Origin: *` appears with credentials, or if an arbitrary origin is reflected on an authenticated route. Fail if `.env` or `.git/config` returns 200. Warn if HSTS or CSP is missing on a custom domain, or if framework debug headers are on. For Lovable-hosted apps, test the published custom domain, not the preview URL. Fix: explicit origin allowlist, security headers, 404 for dotfiles, and no debug headers.

### Two-page SIMULATED Launch-Gate report structure

Print to PDF on **two pages**. Put `SIMULATED` in the header and footer. Never show key values or customer data. Keep check numbers aligned with the canonical 12-point list above.

```markdown
LAUNCH-GATE REPORT — SIMULATED SAMPLE
App: Demo Clinic Booking MVP (synthetic fixture, no real users)
Date: 21 Dec 2026
Scope: read-only source review and publishable-key REST probes against a local synthetic React + Supabase stack
Not a penetration test

Verdict: NOT READY — 4 FAIL · 3 WARN · 5 PASS. Fix F1, F4, F7, and F10 before public launch.

| ID | Check | Result | Evidence (no values shown) | Fix |
|---|---|---|---|---|
| F1 | 1. RLS on public tables | FAIL | `patients`, `invoices`: `rowsecurity=false`. Anon probe: HTTP 200, 3 synthetic rows each. | Enable RLS. Add owner policies with `auth.uid()`. Re-run the probe. |
| F4 | 4. Secret key in client bundle | FAIL | `dist/assets/index-*.js` holds a JWT with decoded role `service_role`. Value not shown. | Revoke and rotate the key. Remove the `VITE_` prefix. Move the call to an Edge Function. |
| F7 | 7. RPC exposure | FAIL | `admin_stats()`: `prosecdef=true`, executable by `anon`, no `search_path` in `proconfig`. | Revoke from `public, anon`. Pin `search_path`. Add a role check. |
| F10 | 10. Webhook signature | FAIL | `/api/webhook` returns HTTP 200 to a POST with no `stripe-signature` header. | Verify the raw-body signature. Return 400 on failure. Store `event.id` for idempotency. |
| W1 | 2. RLS policy | WARN | `bookings` has an `anon` policy with `USING (true)`. | Scope to the owner, or expose a public-column view. |
| W2 | 5. Redirect and JWT claims | WARN | A client component reads `user_metadata.role` and passes an unchecked `next` URL. | Authorize from `app_metadata` or RLS. Allowlist redirects. |
| W3 | 11. Error leak | WARN | An invalid column returns raw Postgres error text. | Return a generic error with a request ID. |
| — | 3, 6, 8, 9, 12 | PASS | Anon probe, write model, storage, rate limit, and header checks passed with raw outputs saved in `out/`. | Keep as regression checks. |

Fix order (72 hours): 1) Rotate the exposed key and redeploy (F4). 2) Enable RLS and owner policies on the two tables (F1). 3) Close `admin_stats()` (F7). 4) Verify webhook signatures and idempotency (F10). 5) Close W1–W3 and re-run checks 1, 2, 4, 5, 7, 10, 11.

Not tested: load or stress, dependency CVE scan, live payment charges, third-party vendor internals, email deliverability, legal or privacy compliance. No penetration-test certificate is issued. Evidence contains no customer data. Rows are synthetic.

SIMULATED SAMPLE — synthetic fixture and numbers only. No client engagement.
```

## $495 HubSpot Serverless Sunset Triage (inbound referral only)

**Status:** inbound referral only. Zero active selling quota. Use only if an agency bench invites the work or a named HubSpot partner brings a qualified Content Hub Enterprise account.

**Scope and dates (verified December 21, 2026):** Read-only triage for HubSpot **Content Hub Enterprise** accounts. New Design Manager serverless functions were blocked on November 3, 2026. Edits to existing functions were blocked on November 17, 2026. All `/_hcms/api/` requests stop on **February 1, 2027**. The new path prefix is `/hs/serverless/<path>`. Workflow custom-code actions on Node 20 had creation blocked November 3 and edits blocked November 17, 2026. Node 24 is supported. Target platform version **`2026.03+`**, currently `2026.09`. **Never target `2025.2`** because it has no serverless support. `2025.1` is sunset. Use `hs project migrate` for older projects. CLI must be 8.4.0 or later.

**Price and credit:** `$495` flat, 2–3 hours, delivered inside **48 hours**. India equivalent: `₹40,000` plus GST if registered, or `₹40,000` flat if unregistered. The triage fee is 100% credited into a fixed-scope remediation of **`$2,500–$3,500`** signed within 14 days. Same-client total equals the remediation fee, not the fee plus `$495`. Separate clients can total `$3,995`. A named HubSpot partner or experienced delivery partner must hold or co-own portal access and review production cutover and rollback. Remediation payment schedule: 50% of the remaining balance to book, 50% after the staging pass.

### 5-question intake (2 minutes)

Ask in this order. Record the answer next to each number.

1. **Surface.** "Is a HubSpot Design Manager serverless function served from `/_hcms/api/` live in your account today, or a HubSpot workflow custom-code action on Node 16 or 20, or both?"
2. **Ownership.** "Who owns admin or owner access to the HubSpot account, and who signs off on the fix and the invoice?"
3. **Deadline.** "What breaks first, and on what date: a live `/_hcms/api/` flow on February 1, or a workflow custom-code action?"
4. **Budget and rail.** "Is a `$495` triage and, if needed, a `$2,500–$3,500` fixed remediation approved or budgeted this quarter? Which rail clears it: US ACH or Fedwire via Skydo, UK FPS, EU SEPA, or India IMPS or NEFT?"
5. **Access.** "Can you give a screen-share or a read-only path today: HubSpot CLI signed in while I observe? I ask for no secrets by email and I change nothing."

**Qualify rule:** Invoice only when Q1 is specific, Q2 names an approver who can sign, Q3 has a date or a live failure, Q4 is yes, and Q5 is possible. If Q2 or Q4 is missing, send the sample page only. If the account is not Content Hub Enterprise, close as "nothing to migrate". Do not quote a workaround you cannot perform. Shopify is deferred to February 1 and is not an active lane.

### H1–H7 checklist

- [ ] **H1. Entitlement.** Confirm Content Hub Enterprise. If not, stop. The migration does not apply.
- [ ] **H2. Inventory.** Confirm `hs --version` is 8.4.0 or later. Run `hs accounts list`, `hs accounts use <account>`, then `hs cms function list --json`. Record every endpoint path, method, source file, runtime, secret name, and environment variable name. Optionally run `hs cms function logs <endpoint>` for recent usage. Never print values.
- [ ] **H3. Caller map.** Back up to a copy, not on the client account. Run `hs cms list /`, then `hs cms fetch <folder> ./dm-backup/<folder>` for every folder except `@hubspot`. Never fetch `/`. Search the backup for `_hcms/api`, each endpoint's last path segment, and `portalid`. Check site and blog header and footer HTML, page and post head and footer HTML, rich text, HTML modules, and external apps. Use `hs api "/cms/v3/pages/site-pages?limit=100"` and the landing-pages endpoint to scan `headHtml` and `footerHtml`. Open live pages and filter the Network tab for `_hcms/api`. List every published and draft page that uses each caller.
- [ ] **H4. Code, secrets, and HubSpot API calls.** Search function source for `context.secrets`, `process.env`, hard-coded keys, `hapikey`, `api.hubapi.com`, `api.hubspot.com`, versioned paths (`/v3/`, `/v4/`), and `@hubspot/api-client`. `hs secret list` gives names only. Record the authentication used. `hapikey` has failed since November 30, 2022. A hard-coded key means "rotate after migration". Never print a value.
- [ ] **H5. Platform version map.** Read `platformVersion` in `hsproject.json` for every project. Map state to action:
  - Design Manager `.functions` folder with any runtime (`nodejs12.x`, `nodejs18.x`, `nodejs20.x`): served from `/_hcms/api/`, cannot edit since November 17, 2026, stops February 1, 2027. Inventory, then rebuild in a project. Do not change runtime on the old folder to force an upload.
  - Project `platformVersion` `2023.1`, `2023.2`, or `2025.1`: runs Node 18 or 20, builds and deploys are blocked. Run `hs project migrate`, validate, and redeploy.
  - Project `platformVersion` `2025.2`: no serverless support. Do not target it. Rebuild on the current version.
  - Project `platformVersion` `2026.03`: runs Node 24. No migration needed now. Keep it, or add functions. Confirm functions are not still in Design Manager.
  - Project `platformVersion` `2026.09` (current, December 2026): runs Node 24. Target for new and migrated functions. Use `hs project create ... --platform-version 2026.09` if starting new.
  - Workflow custom-code action on Node 16 or 20: rebuild or update to Node 24. Remove callback handlers. Retest libraries.
- [ ] **H6. Port flags.** Record each risk for the rebuild: `context.query` is undefined, so use `context.params` (arrays of strings). `context.limits` is gone, so handle `429`. `context.secrets` and `context.endpoint` are gone, so use `process.env.NAME` and list names in `secretKeys`. `context.body` is `{}` on an empty body. Use `true-client-ip`, not `x-client-ip`. `sendResponse` becomes `async (context)` with `return` and `try/catch`. Await every call. Cap every retry or polling loop. Function timeout is 15 seconds. Send JSON only because a form-urlencoded POST returns `415`. `Set-Cookie` goes through `multiValueHeaders`. `PRIVATE_APP_ACCESS_TOKEN` is empty until `hs project install-app`, and scope changes need a reinstall. `context.contact` exists only for known visitors. `console.log` is not visible in the CLI. Never return or log secrets.
- [ ] **H7. Switch and rollback plan.** Keep each old function untouched as the fallback. Target one project for one to three related functions. Keep the same endpoint path after the prefix. Test the new `/hs/serverless/<path>` against the old `/_hcms/api/<path>` with the same method, query, and body. Change one caller at a time. Save every caller's original text. Switch, test live pages, then mark verified. One canary page or function at a time.

## Order-Sync backup rules

- **Check:** `₹4,900` India or `$99` overseas. One route, one 24-hour window, two redacted exports of at most 100 rows each. Map each row once as reached, missing, duplicate, or hold. Include cancellations and the buyer's eligible-order rule. Deliver a written exception list, evidence, no-blind-replay steps, and the next decision. If zero issues remain, the buyer keeps the clean result.
- **Staging repair:** `₹24,500` or `$395` total including the check. Balance `₹19,600` or `$296` after the staging pass and before release. One reproducible client-owned mapping or rule. One staging-branch patch or PR, before/after reconciliation counts, and one revision. Owner approves. Compare ordinary and negative fixtures. Replay the approved event twice in isolation with no real changes, live charges, or sends. Test rollback. The owner deploys and rolls back. **The 4-hour delivery limit is an internal capacity guardrail only. Never put it in buyer-facing copy.**
- **Refunds:** First fee refunded by the original or agreed return route if the written exception list misses the agreed shift. If staging still fails after one revision, waive the balance. Keep the check fee only for an on-time written report. Never promise recovery. Before you promise any overseas refund, confirm the return route and fees in Skydo's refund policy: https://www.skydo.com/refund-policy.
- **Sample on request only:** [[01-Productivity/1-Strategy/My Strategy For Singularity/Reference/Order check - working example.xlsx|Order check - working example]] and [[01-Productivity/1-Strategy/My Strategy For Singularity/Reference/Order sync repair - synthetic example.pdf|Order sync repair - synthetic example]]. Clearly state they are synthetic samples.
- **Never:** live retry, admin access, customer personal data, API secrets, production writes, or payment-after-delivery without a cleared advance.

## One-page scope notes, invoice blocks, and handover sign-off

**Use in 2 minutes:** Pick the template. Fill every `[bracket]`. Delete the currency or rail lines that do not apply. Paste the scope note into the email. Attach or paste the matching invoice.

**Rules before every send:**
- Claim no third-party client logos, client names, testimonials, partner status, merged PRs, paid launches, or pen-test certificate.
- Show the self-built local before/after sample or a truthful attached CV/portfolio first. Use synthetic samples only. Never claim merged PRs, paid launches, or clients.
- Never ask for secrets by email. Use read-only access or a screen-share. Fix work is branch-only on staging. The owner merges and deploys.
- Protect the entire refundable or unearned advance. `$70–$100` is never a cap. Before you promise any refund on an overseas payment, confirm the return route and fees in Skydo's refund policy: https://www.skydo.com/refund-policy.
- Start work only after the money clears in the bank and access is active.
- This pack is not tax or legal advice. Confirm all GST, TDS, LUT, and FEMA positions with a qualified CA. Confirm withholding with each payer; do not assume a single triage ticket avoids TDS.

### Scope note template 1 — Launch-Gate Rescue (Audit + Fix Pack)

Copy the block. Keep the India fee or the overseas fee. Delete the other one. Pick Tier 1, Tier 2, or Tier 3.

```text
SCOPE NOTE — LAUNCH-GATE RESCUE (AUDIT + FIX PACK)
Buyer: [Client legal name]
Project: [App name] — [repo or project URL] (one MVP only at Tier 1 and Tier 2)
Date: [DD Mon 2026]
Engineer: [Rishi legal name], independent engineer, India

1. FIXED DELIVERABLES
A. Read-only code and config audit against 12 checks:
1. RLS enabled on every public table.
2. RLS policy coverage and permissive policies.
3. Publishable (anon) key privilege leak.
4. Secret key in the client bundle.
5. Auth redirects, sessions, and JWT claims.
6. Client writes, ownership filters, and mass assignment.
7. RPC exposure and SQL injection.
8. Storage buckets and upload paths.
9. Rate limits and abuse controls.
10. Payment webhook signature and idempotency.
11. Error handling and data leaks.
12. CORS, security headers, exposed files, and deploy settings.
B. One written report ranked by blocker. Each finding gives the location, risk, and exact fix.
C. Tier 2 only: staging fix PRs for critical RLS, auth, key, and webhook blockers, ready for owner review and merge, each with a reproducible check or Playwright smoke test, plus one re-check after the fixes pass.
D. Tier 2 only: Playwright smoke test for the critical flow in scope.
E. One 45-minute walkthrough call and one revision.

2. EXCLUSIONS
- Not a certified penetration test. No pen-test certificate is issued.
- No production writes, no production deploys, and no production credentials. Fixes are branch-only on staging. The owner merges and deploys.
- No new features, no full rewrite, no load test, dependency CVE scan, legal review, or privacy compliance review.
- No secrets by email. Use read-only access or a screen-share.
- No client data is retained after handover. Evidence shows status and counts only, never row values.
- No third-party client logos, testimonials, paid launches, merged PRs, or clients are claimed. The sample is a self-built local before/after sample marked SIMULATED. It is not proof of paid launches, PRs, or clients.

3. CLOCK RULE
- The 72-hour clock starts only when both are true: the advance clears in Rishi's bank, and read-only repo or project access is active.
- Buyer duty: read-only access, one named contact, and one approver for staging acceptance.
- The 72 hours include nights and Sundays. Before accepting payment, check that the work fits the available hours and the December cutoff. Sunday remains a rest day. Decline the start if timely delivery is impossible.

4. FEE — INDIA (INR) [delete if overseas]
- Tier 1 Fast Launch Triage: ₹15,000, 100% upfront. 24–48h read-only 12-check scan of one repo or staging + ranked fix plan + 20-minute call. 100% credited toward Tier 2 or Tier 3 if upgraded within 14 days.
- Tier 2 Launch-Gate Rescue (Audit + Fix Pack): ₹49,000–₹59,000 for one MVP. Advance ₹24,500–₹29,500 by IMPS or NEFT. Balance ₹24,500–₹29,500 when the staging fix PRs and Playwright smoke test pass. Full advance refund by the original or agreed return route if the 72-hour clock is missed. 100% credited toward Tier 3 if upgraded within 14 days.
- Tier 3 Full Hardening & Launch Sprint: ₹95,000–₹1,10,000 for one multi-module app or a two-MVP bundle. 50% before start, 50% on staging acceptance. 5–7 days. Complete remediation + Playwright critical-flow suite + owner-gated deploy and rollback runbook + 45-minute handover.

5. FEE — OVERSEAS (USD) [delete if India]
- Tier 1 Fast Launch Triage: $250, 100% upfront. Same scope as India Tier 1.
- Tier 2 Launch-Gate Rescue (Audit + Fix Pack): $650–$750 for one MVP. Advance 50% ($325–$375) by US ACH or transfer. Balance on staging acceptance. Full advance refund by the original or agreed return route if the 72-hour clock is missed. 100% credited toward Tier 3 if upgraded within 14 days.
- Tier 3 Full Hardening & Launch Sprint: $1,250–$1,500 for one multi-module app or a two-MVP bundle. 50% before start, 50% on staging acceptance. 5–7 days.

6. REFUND AND CREDIT
- If the written report and, at Tier 2, the staging fix PRs miss the agreed clock, Rishi refunds 100% of the advance by the original or agreed return route. No balance is due.
- For Tier 2 delivered on time, one revision is included. If the agreed tests still fail after that revision, waive the balance. The advance covers the on-time work. A missed deadline takes priority and requires the agreed refund.
- Protect the entire refundable or unearned advance. `$70–$100` is never a cap. Before you promise an overseas refund, confirm the return route and fees in Skydo's refund policy: https://www.skydo.com/refund-policy.
- Same-client credit does not stack.
- The balance is due on staging acceptance.

7. ACCEPTANCE
- Reply "Approved" to accept this scope and these terms.
- Work starts when the advance clears and read-only access is active.
```

### Scope note template 2 — Finance & Ops Reconciliation Pipeline (January scale tier)

```text
SCOPE NOTE — MULTI-SYSTEM FINANCE & OPS RECONCILIATION PIPELINE
Buyer: [Agency or client legal name]
Period: [one sample period]
Systems: [Shopify / Stripe / Razorpay / QBO / Xero / warehouse export]
Date: [DD Mon 2026]
Engineer: [Rishi legal name], independent engineer, India

1. FIXED DELIVERABLES
- Python reconciliation across the named systems and one agreed period.
- Exception ledger: matched, missing, duplicate, and held rows with row-level evidence.
- Replay guard so a rerun does not double-post or double-alert.
- Review workbook and handover note with control totals.
- Optional monitoring after delivery at $250–$500/mo or ₹20,000–₹40,000/mo.

2. SCOPE BOUNDARY
- Non-tax, non-GST, non-filing, no ledger posting, no accounting treatment decisions, no live ledger writes in v1.
- Sample or redacted CSV/XLSX first. No customer PII beyond agreed columns. No secrets by email.
- The owner or accountant approves every treatment and posts any journal entry.

3. PRICE
- Overseas: $790 single-source build / $1,590 core build / $2,990 full multi-system build.
- India: ₹65,000–₹2,25,000 by scope.
- 50% to start, 50% when the agreed sample period ties out to control totals.

4. ACCEPTANCE
- Sample period ties out to control totals. Exception ledger columns are accepted.
- Reply "Approved" to accept. Work starts when the advance clears and files arrive.
```

### Scope note template 3 — HubSpot February 1 Serverless Sunset Triage ($495, inbound referral only)

```text
SCOPE NOTE — HUBSPOT FEB 1 SERVERLESS SUNSET TRIAGE (READ-ONLY)
Buyer: [Client legal name]
HubSpot portal: [Portal ID and name]
Date: [DD Mon 2026]
Engineer: [Rishi legal name], independent engineer, India

1. DEADLINE
- On 1 Feb 2027, HubSpot Design Manager serverless functions stop. Requests to /_hcms/api/ fail.
- The new path is /hs/serverless/<path>.
- Workflow custom-code actions on Node 20 are blocked for new actions and edits. Node 24 is the target and does not accept callback handlers.

2. ELIGIBILITY
- Content Hub Enterprise is required. If the account is not Content Hub Enterprise, stop. There is nothing to migrate.
- The account must have at least one suspected /_hcms/api/ endpoint.

3. FIXED DELIVERABLES (READ-ONLY)
- Function inventory: every Design Manager serverless endpoint, method, runtime, source file, and secret names only.
- Caller map: published and draft pages, templates, modules, and external apps that call /_hcms/api/.
- Migration map: target platformVersion 2026.03+ or 2026.09 with hs project migrate.
- Version flags: platformVersion 2025.2 has no serverless support. Never target it. Versions 2023.1, 2023.2, and 2025.1 need hs project migrate.
- Workflow custom-code action list: runtime and callback handler flag.
- One-page risk register: what breaks, on what date, where, blast radius, and owner.
- Fixed-scope remediation quote: $2,500 to $3,500.

4. EXCLUSIONS
- Read-only. No deletes, uploads, deploys, or edits.
- Secret names only. No secret values, and no secrets by email. Use a screen-share or a scoped read-only credential through your own channel.
- Independent engineer. Not a HubSpot Solutions Partner. No official HubSpot partner claim is made.
- No third-party client logos or testimonials are claimed.

5. TURNAROUND AND CLOCK
- 48 hours after the fee clears in Rishi's bank and read-only access is active.
- The 48-hour clock runs in elapsed hours. I work Monday to Saturday, 08:30–17:30 IST, and keep Sunday at 0 business hours. We must agree on a start time that puts the deadline inside working time before invoicing; if not, we agree an earlier delivery or a written extension.

6. FEE
- $495 USD, 100% upfront by US ACH or transfer. Payment rail and account details are on the invoice.
- India buyer: ₹40,000 flat if unregistered, or ₹40,000 plus GST if registered.
- If remediation is signed within 14 days, 100% of the $495 credits toward a $2,500–$3,500 remediation. The same-client total equals the remediation fee. The credit does not stack with other credits.
- Remediation payment schedule: 50% of the remaining balance to book, 50% after the staging pass.

7. ACCEPTANCE
- Reply "Approved" to accept this scope and these terms.
- Work starts when the fee clears and read-only access is active.
```

### India domestic invoice block (non-GST sole proprietor)

**Not tax or legal advice. Confirm every tax line with a qualified CA before you send the first invoice.**

**Pre-send fillable checklist — complete before any invoice leaves:**
- [ ] Legal name as on PAN: `[Legal name]`
- [ ] PAN: `[PAN]`
- [ ] Address, city, state, PIN: `[Address]`
- [ ] Seller email: `[email]`
- [ ] Invoice number (one FY series, never reused): `INV-2026-27-001`
- [ ] Invoice date: `[DD Mon 2026]`
- [ ] Buyer legal name, address, GSTIN if any: `[Client legal name]`, `[Client address]`, `[Client GSTIN]`
- [ ] Line item matches the sent offer: `[Fast Launch Triage / Launch-Gate Rescue — one MVP / Full Hardening & Launch Sprint / Order-Sync Check / Finance & Ops Pipeline]`
- [ ] One SAC code selected: `998313` (IT consulting and support) or `998314` (IT design and development)
- [ ] Amount and payment schedule match the scope note
- [ ] GST status confirmed and wording chosen
- [ ] Primary bank rail filled: account name, bank and branch, account number, IFSC (IMPS/NEFT)
- [ ] Fallback UPI filled only if chosen: UPI ID, allowed only up to `₹1,00,000/day`
- [ ] Authorized signatory: `[Legal name]`

```text
INVOICE — [INV-2026-27-001]
Date: [DD Mon 2026]

FROM
[Legal name], sole proprietor
PAN: [PAN]
Address: [Address, city, state, PIN]
Email: [email]

BILL TO
[Client legal name]
[Client address]
GSTIN (if any): [Client GSTIN]

DESCRIPTION
[Fast Launch Triage — one MVP] / [Launch-Gate Rescue (Audit + Fix Pack) — one MVP] / [Full Hardening & Launch Sprint] / [Order-Sync Exception Check] / [Finance & Ops Reconciliation Pipeline]
SAC, if required: [verified code for the actual service].
Amount: ₹[amount]
Payment terms: [agreed schedule for this job]. Total fee [amount]. Payments already credited [amount]. Due now [amount]. Due on [specific acceptance event] [balance].
GST: [insert the verified registration status and applicable tax details for this invoice].

PAYMENT
Primary rail: IMPS or NEFT.
Account name: [Legal name]
Bank and branch: [Bank, branch]
Account number: [Account number]
IFSC: [IFSC]
Fallback only if agreed in writing: UPI ID [UPI ID], allowed only up to ₹1,00,000 per day. Do not use UPI for a single large invoice above ₹1,00,000.
Reference: [INV-2026-27-001]
Work starts only after the payment clears.

TDS: If the payer is a company or CA firm, 10% TDS under Section 194J can apply. Share Form 16A after payment.

Authorized signatory: [Legal name]
```

**India pre-send checklist:**
- **Fields:** legal name as on PAN, PAN, address, invoice number, invoice date, buyer legal name and address, line item, one SAC code, amount, payment schedule, bank details, and signatory.
- **SAC:** use `998313` (IT consulting and support) or `998314` (IT design and development). Pick the one that fits the work.
- **Invoice numbers:** use one series per financial year (for example `INV-2026-27-001`). Never reuse a number.
- **GST:** registration is optional below `₹20 lakh` aggregate turnover (Notification No. 10/2017-Integrated Tax). Section 44ADA does not change the `₹20 lakh` GST threshold. If you register, replace the GST line with GSTIN and 0% IGST under LUT (Form GST RFD-11). Confirm with CA.
- **TDS:** Section 194J at 10% can apply for corporate and CA payers. Ask for Form 16A. Confirm the threshold, credit, and 44ADA position with your CA.
- **Payment:** accept money only from the client's own bank account. **IMPS or NEFT is the primary rail. UPI is a fallback only up to `₹1,00,000/day` and needs the real UPI ID on the invoice.**
- **Records:** save the invoice, signed scope, and bank proof for 6 years.

### Overseas USD invoice block (export of services)

```text
EXPORT INVOICE — [INV-2026-27-001]
Date: [DD Mon 2026]

FROM
[Legal name], sole proprietor, India
PAN: [PAN]
Address: [Address, city, state, PIN], India
Email: [email]

BILL TO
[Client legal name]
[Client address]
Country: [country]

DESCRIPTION
[Software consultancy / Off-site software implementation]: [Fast Launch Triage / Launch-Gate Rescue (Audit + Fix Pack) — one MVP / Full Hardening & Launch Sprint / Order-Sync Check / Finance & Ops Pipeline / HubSpot Serverless Sunset Triage], remote. Staging branch-only fixes where scoped.
SAC, if required: [verified code for the actual service].
Amount: $[amount] USD
Payment terms: [agreed schedule for this job]. Total fee [amount]. Payments already credited [amount]. Due now [amount]. Due on [specific acceptance event] [balance].
Payment purpose code, if required: [code confirmed for the actual service by the bank or provider].
Export note: [insert the applicable statement and verified registration or filing details for this invoice].

PAYMENT — SKYDO VIRTUAL USD ACCOUNT (for invoices of $1,000+)
Account holder: [Skydo account holder name]
Bank: [Skydo partner bank], USA
Routing number (ABA): [routing number]
Account number: [account number]
SWIFT / BIC (if wire): [SWIFT]
Reference: [INV-2026-27-001]
Payment type: US ACH or Fedwire. Direct commercial payment, not escrow.

SMALL INVOICES — $99 TO $750
Rail: verify an active low-fee route before quoting (for example Infinity at 0.5% per payment, about 24h, or Wise Business).

Authorized signatory: [Legal name]
```

**Overseas pre-send checklist:**
- For overseas jobs of $1,000 or more, check Skydo first. Confirm the current fee for each receipt. For smaller jobs, verify a lower-cost route before quoting. Do not assume activation, settlement or a working refund route. Never split an invoice to avoid review or fees.
- Confirm the transaction description and any required purpose code with the receiving bank. See [[01-Productivity/1-Strategy/My Strategy For Singularity/Hubs/Tracks/Finance Tax Legal and Identity|payment rules]].
- **LUT and export note:** export of services is 0% IGST with a Letter of Undertaking (Form GST RFD-11) once GST-registered. Below `₹20 lakh` aggregate turnover, GST registration is optional. Confirm with CA.
- **FEMA:** foreign-currency export proceeds must arrive within 9 months of the invoice date under the October 1, 2026 rules. Confirm with CA.
- **Records:** save the export invoice, signed scope, and e-FIRA for 6 years.

### Payment Received & Clock-Started Confirmation (copy-paste email template)

Use this receipt when funds clear. Select the applicable wording and remove unused options. Confirm the start only when all agreed inputs are ready. Use 72 elapsed hours for Rescue alone. Reviews take 24–48 hours, the full sprint takes 5–7 days and an order check has an agreed shift.

```text
Subject: Payment received for [project] — [invoice number] — [waiting for inputs / delivery due on date]

Hi [Name],

I received [amount and currency] on [date] against invoice [number]. Including earlier credits, you have paid [amount] toward the agreed total of [total].

The agreed scope covers [service, deliverable and acceptance test].
[The balance of amount and currency is due on the agreed acceptance event. / Your payment covers the full fee.]

[I still need the following inputs before work starts — list them. I will confirm the deadline when they arrive. / Your payment and all agreed inputs were ready on date and time IST. Work started then. Delivery is due on date and time IST.]

Please use the agreed secure channel for inputs. Keep passwords and secrets out of email. Your team controls each merge, release and rollback.

[Include the exact refund terms agreed in the signed scope, if applicable.]

Rishi
```

### 3-line acceptance and handover sign-off email

Send after handing over the agreed result and test evidence. Include only the relevant credit option. Save written acceptance with the invoice. Check any outstanding refund obligations separately.

```text
Subject: [Project] — delivery sign-off (reply ACCEPTED)

1. I delivered [result and evidence] on [date]. Please reply ACCEPTED if the agreed tests pass, or identify the failed test. [The balance due on acceptance is amount and currency. / You have paid in full.]
2. [For the same project, sign within 14 days to credit your launch review toward Rescue or the full sprint, or Rescue toward the full sprint. / Sign within 14 days to credit the $495 HubSpot review toward the related remediation.] We apply each payment once.
3. If this helped, would you introduce me to someone facing a similar problem?
```

## Week 1 Public Teardown Pack (Dec 22–28)

> [!tip] Self-contained Week 1 pack
> These optional examples cover Tuesday Dec 22 through Monday Dec 28. Nothing was posted. Publish only when allowed. Use an existing work block. Skip holidays, travel and paid deadlines.

**Prepared:** December 21, 2026 night UTC / December 22, 2026 IST. **Scope:** Week 1 compliant public teardowns and distribution pack.

### Grounding and honesty rules

- All code, SQL, CLI output, and test output come from `04-Business/1-Current-Business/Tools/launch-gate-demo/` and `launch_gate_check.py` v1.0.0.
- `PulseTrack MVP` is a **SIMULATED FICTIONAL APP** (synthetic users, records, keys, and findings). Every teardown that shows it says so in the body.
- No real client logos, testimonials, case studies, or live targets are used.
- Scope boundary is stated where relevant: automated static and configuration pre-check, not a certified penetration test, no "zero vulnerabilities" claim.
- Replace both placeholders before publishing: `[INSERT GITHUB DEMO URL]` and `[INSERT PROOF PAGE URL]`.
- Posting accounts: HN, Dev.to, Indie Hackers, and GitHub all require a signed-in account to publish. Nothing was posted.

### Week 1 publishing calendar (Dec 22-28, 2026)

| Slot | Teardown | Topic | Primary channel | Cross-post | Availability |
|---|---|---|---|---|---|
| Tue Dec 22 | T1 | Supabase + key bugs: NO-GO to 12/12 PASS | Dev.to | Indie Hackers | Inside an existing work block only |
| Wed Dec 23 | T2 | Stripe & Razorpay webhook signature + idempotency | Dev.to | Indie Hackers | Inside an existing work block only |
| Thu Dec 24 | T3 | Auth callback redirects, rate limits, 8-check Playwright test | Dev.to | LinkedIn | Inside an existing work block only |
| Fri Dec 25 | T4 | Shopify / Stripe / Razorpay payout tie-out (Ops, non-tax) | LinkedIn | Indie Hackers | Skip on the holiday |
| Sat Dec 26 | T5 | Audit + local staging fix diff + smoke test vs PDF-only report | Indie Hackers | LinkedIn | Inside an existing work block only |

If Friday is free of work, skip T4 or use Saturday instead. Use T5 on Monday Dec 28 only if staying home. Keep Sunday free. Skip missed slots.

**Before you publish (same for every teardown):**
1. Replace both placeholders. Open both links in a private window and confirm they load.
2. Confirm the word count stays inside 250-450 after your edits.
3. Keep the `SIMULATED FICTIONAL APP` label on every fixture excerpt or output.
4. Add one honest disclosure line where the platform expects it: "Disclosure: I sell the audit service described here." (On Indie Hackers, disclose AI assistance if you used it to draft.)
5. Do not add screenshots of real dashboards, real keys, or other people's apps.

---

### Part 1: Five Complete Week 1 Teardowns

#### Teardown 1 - Tuesday, Dec 22, 2026

**Target channels:** Dev.to (primary, tags: `#webdev`, `#supabase`, `#security`, `#showdev`) + Indie Hackers (secondary) + LinkedIn short post linking the Dev.to URL.

**Title:** 4 Launch-Blocking Supabase & Key Bugs I Built Into a Synthetic Lovable MVP - and How a 12-Check Script + 1 Local Fix Diff Clears Them

**Copy-paste body:**

```text
SIMULATED FICTIONAL APP: PulseTrack is a demo I built to test a launch checklist. It is not a client codebase. It has no real users, keys, or payments.

I seeded four bugs that show up in many AI-built React + Supabase MVPs. Then I ran the same 12-check script before and after the local fix diff.

Before, the CLI printed:
LAUNCH-GATE VERDICT: NO-GO
Counts: FAIL=6 WARN=3 PASS=1 MANUAL_VERIFY=2
Findings: FAIL=11 WARN=8 INFO=0 | Files scanned: 8

After the fix:
LAUNCH-GATE VERDICT: PASS
Counts: FAIL=0 WARN=0 PASS=12 MANUAL_VERIFY=0
Findings: FAIL=0 WARN=0 INFO=0 | Files scanned: 12

Here are the four launch blockers.

1. Service-role key in client code
`src/lib/supabaseClient.ts` referenced `SUPABASE_SERVICE_ROLE_KEY` and held a fake secret-shaped value. The report masked it as `[REDACTED]`. A privileged key in browser code can bypass Row-Level Security. The fix removed the key and kept only `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` in the browser client.

2. Missing RLS and a broad policy
`public.patient_records` had no `ENABLE ROW LEVEL SECURITY`. `public.invoices` had:
create policy "invoices_all_authenticated" on public.invoices
  for all to authenticated using (true) with check (true);
That lets any signed-in user read or change every invoice. The fix enabled RLS on all three public tables and replaced the policy with owner checks:
using (auth.uid() = user_id) with check (auth.uid() = user_id);

3. Unhardened SECURITY DEFINER RPC
`public.get_patient_records` was `SECURITY DEFINER` with no fixed `search_path` and default PUBLIC execute. The fix replaced it with `public.get_invoice_for_user`, pinned `set search_path = public, pg_temp`, filtered by `auth.uid() = user_id`, and ran:
revoke all on function public.get_invoice_for_user(uuid) from public, anon;
grant execute on function public.get_invoice_for_user(uuid) to authenticated;

4. Open redirect in the auth callback
`app/api/auth/callback/route.ts` trusted `getSession()` and redirected to `new URL(next, request.url)`. The fix exchanges the code, calls `getUser()`, and allows only three relative paths.

The script is a static and configuration pre-check. It is not a certified penetration test. Live RLS probes, webhook replay, and redirect tests still belong on staging.

My self-built local sample repo shows the before and after folders, generated reports, and fix pattern: [INSERT GITHUB DEMO URL]

If you are about to launch an AI-built MVP, start with Fast Triage (₹15k / $250, credited toward Launch-Gate Rescue) or the Launch-Gate Rescue (₹49k-₹59k / $650-$750): [INSERT PROOF PAGE URL]
```


**Pre-publish notes:** Replace placeholders. Add the disclosure line. Keep code fences when pasting to Dev.to. The phrase "fake secret-shaped value" is required honesty for the demo.

---

#### Teardown 2 - Wednesday, Dec 23, 2026

**Target channels:** Dev.to (primary, tags: `#webdev`, `#stripe`, `#nextjs`, `#security`) + Indie Hackers (secondary) + optional 4-post X thread quoting the code blocks.

**Title:** Why Stripe & Razorpay Webhooks Silently Double-Charge or Drop Orders in AI-Built MVPs (Exact Signature + Idempotency Fix)

**Copy-paste body:**

```text
SIMULATED FICTIONAL APP: The code below comes from PulseTrack, a synthetic Next.js + Supabase demo. No real customers, keys, or charges are involved.

An AI builder often writes a webhook handler that handles only the happy path: parse JSON, update the order, return 200. Two problems follow.

Problem 1: anyone can POST a fake payment event.
In the vulnerable demo, `app/api/webhooks/stripe/route.ts` starts with:
const event = await req.json();
There is no signature check. A forged `checkout.session.completed` body marks an invoice as paid. The handler also returns `error.stack` to the caller.

Problem 2: the same real event can run twice.
Stripe and Razorpay retry deliveries. A timeout, a deploy, or two workers can process one event twice. Two refunds, two credit grants, or two warehouse jobs are the result.

The fix has two parts.

Verify the raw body signature first:
const signature = request.headers.get('stripe-signature');
if (!signature) return NextResponse.json({ error: 'Missing stripe-signature' }, { status: 400 });
const rawBody = await request.text();
event = stripe.webhooks.constructEvent(rawBody, signature, webhookSecret);

Do not call `request.json()` before this step. Re-serialized JSON breaks the HMAC.

Record the event id before fulfillment:
const { error } = await supabase.from('processed_webhooks').insert({ event_id: event.id });
if (error?.code === '23505') return NextResponse.json({ received: true, duplicate: true });
`event_id` is the primary key, and the table is restricted to the server role. On a second delivery, Postgres returns unique violation `23505`, and the handler exits as a no-op.

For Razorpay, the same pattern applies. Compute HMAC-SHA256 over the raw body with the webhook secret, compare it with `x-razorpay-signature` using a timing-safe compare, and store the event id in the same table.

One production caveat: in this demo the event row is written before fulfillment. If fulfillment then fails, a retry looks like a duplicate. Add a status column (`received`, `processed`) and allow retries until the row is marked processed.

Replay one signed event twice on staging and confirm the second response is a 200 no-op. The demo repo has the before and after handler: [INSERT GITHUB DEMO URL]

If you want the same 12-check pass on your repo, see Fast Triage (₹15k / $250) and Launch-Gate Rescue (₹49k-₹59k / $650-$750): [INSERT PROOF PAGE URL]
```


**Pre-publish notes:** Replace placeholders. Add disclosure. Do not name real merchants or include real webhook payloads.

---

#### Teardown 3 - Thursday, Dec 24, 2026

**Target channels:** Dev.to (primary, tags: `#webdev`, `#nextjs`, `#supabase`, `#testing`) + LinkedIn (secondary, paste the test output and link the post) + optional X thread.

**Title:** Auth Callback Open Redirects & Missing Rate Limits in Next.js + Supabase MVPs (and How to Prove the Fix with an 8-Check Playwright Smoke Test)

**Copy-paste body:**

```text
SIMULATED FICTIONAL APP: The code and test output below are from PulseTrack, a synthetic Next.js + Supabase demo. It is not a client app.

Two quiet launch bugs appear in AI-built auth flows.

1. The callback trusts a cookie and redirects anywhere.
The vulnerable `app/api/auth/callback/route.ts` reads `next` and does:
const { data: { session } } = await supabase.auth.getSession();
return NextResponse.redirect(new URL(next, request.url));
`getSession()` reads the cookie without checking it with Supabase Auth. A forged cookie can look valid. Passing `next=https://other-site.example` turns the login link into an open redirect.

The fixed handler does four things:
- Exchanges the code with `supabase.auth.exchangeCodeForSession(code)`
- Verifies the user with `supabase.auth.getUser()`
- Allows only three relative paths: `/dashboard`, `/billing`, `/reports`
- Rejects `//` and backslash targets

2. Protected routes have no rate limit.
The fixed `GET /api/reports` calls `checkRateLimit('reports:' + clientKey, 60, 60_000)`. It returns HTTP 429 with `Retry-After` before any database work. Then it calls `getUser()` and returns 401 with no user.

One honest limit: the limiter uses an in-memory `Map`. That works for one process. On serverless or multiple instances, use a shared store or platform edge limits.

How do you prove the fix without clicking around?

Run:
python tests/playwright_smoke.py

Real output from the demo:
PASS  source guard: fixed auth callback uses getUser and an allowlisted relative redirect
PASS  source guard: fixed reports route enforces auth and rate limiting
PASS  mock API: unauthenticated GET /api/reports returns 401
PASS  Playwright auth guard: signed-out view shows 401 guard and hides reports
PASS  Playwright XSS guard: payload rendered as text, zero execution, zero injected elements
ALL PLAYWRIGHT SMOKE CHECKS PASSED

That is eight checks in total. Five are source guards. Three drive Chromium against a local mock staging server. The test does not call live Supabase or Stripe, and it is not a penetration test.

The demo repo shows the vulnerable before folder, the fixed after folder, and the test: [INSERT GITHUB DEMO URL]

For a read-only look at your own Next.js + Supabase repo, Fast Triage is ₹15k / $250 and is credited toward Launch-Gate Rescue (₹49k-₹59k / $650-$750): [INSERT PROOF PAGE URL]
```


**Pre-publish notes:** Replace placeholders. Add disclosure. Do not add a real testing payload beyond the inert demo payload.

---

#### Teardown 4 - Friday, Dec 25, 2026 (alternate: Sat Dec 26)

**Target channels:** LinkedIn (primary, finance and ops founders; paste the rule list and CLI block) + Indie Hackers (secondary) + optional Dev.to cross-post under `#operations`.

**Title:** Why Shopify, Stripe & Razorpay Payouts Stop Matching Your Accounting Sheet - A Read-Only Python Tie-Out Pattern (Non-Tax / Ops)

**Copy-paste body:**

```text
Non-tax, non-GST operations note. The sample command below is a synthetic tie-out pattern. No client data is shown.

A payout sheet does not have to be wrong to stop matching your books. It only has to use a different key, a different cutoff, or a different status rule.

Common causes in Shopify, Stripe, and Razorpay flows:
- One paid order creates two warehouse jobs because a retry ran.
- One job is missing because the order was paid after the daily cutoff.
- A pending or cancelled order sits in the sheet and looks like a missing job.
- A payout fee, refund, or chargeback changes the net amount while the gross amount still matches.

A read-only tie-out should answer one question for every row: reached, missing, duplicate, hold, or orphan.

The local `order_sync_check.py` tool uses explicit rules:
- One Paid order strictly after the cutoff equals one expected job.
- Repeated order lines with the same order id count once.
- Two different Job IDs for one order is `DUPLICATE_JOB`.
- A paid order with zero destination jobs is `MISSING_JOB`.
- Pending, unpaid, or unknown orders go to `HELD_CHECK`, not to missing.
- A destination job with no source order is `ORPHAN_JOB`.
- The exact cutoff boundary is excluded.

Run it on two CSV or Excel exports:
python order_sync_check.py --orders orders.csv --dest dest.csv \
  --cutoff-time 18:00 --out-md report.md --out-json report.json

The console report ends with queues you can act on:
MISSING_JOB: ...
DUPLICATE_JOB: ...
HELD_CHECK: ...
ORPHAN_JOB: ...
OK_1_JOB: ...

The tool makes no network calls and writes nothing back to Shopify, Stripe, Razorpay, or your warehouse. It warns above 100 rows. It never reads or prints email and phone-like fields, and it gives a hold instruction instead of automatic replay.

For payouts, use the same shape: one payment or order id per row, a status, a cutoff, and a fee or refund column. Match gross first, then net. Put every exception in a written list with one next decision.

This is the Finance & Ops Reconciliation Desk pattern:
- Order-Sync Exception Check: ₹4,900 / $99. One route, one 24-hour window, two redacted exports of up to 100 rows each.
- Staging Repair: ₹24,500 / $395 total, including the check.
- Multi-system pipeline: Shopify, Stripe, Razorpay, QBO, Xero, or warehouse, ₹65,000-₹2,25,000 / $790-$2,990.

Sample commands and reports are synthetic. See the demo lab for the same read-only evidence style: [INSERT GITHUB DEMO URL]

If the problem is your app repo instead, Fast Triage (₹15k / $250) and Launch-Gate Rescue (₹49k-₹59k / $650-$750) are on the proof page: [INSERT PROOF PAGE URL]
```


**Pre-publish notes:** Keep "Non-tax, non-GST" and "synthetic" lines. Replace placeholders. Add disclosure. Never show real merchant exports, customer names, or PII.

---

#### Teardown 5 - Saturday, Dec 26, 2026 (alternate: Mon Dec 28 if staying)

**Target channels:** Indie Hackers (primary) + LinkedIn (secondary) + optional Dev.to cross-post.

**Title:** Don't Pay for a PDF Security Report That Leaves You With 20 Unfixed Tickets: What an Audit + Local Staging Fix Diff + Smoke Test Delivery Looks Like

**Copy-paste body:**

```text
A PDF that lists 20 findings is not a fixed app. It shifts the work back to you: triage, patch, test, and prove the fix.

Here is what the Launch-Gate Rescue pattern looks like on my self-built local synthetic Next.js + Supabase MVP. SIMULATED FICTIONAL APP: PulseTrack is a demo, not a client codebase. All findings and values are synthetic.

Step 1: A ranked audit with locations and exact fixes.
The 12-check script returns:
LAUNCH-GATE VERDICT: NO-GO
Counts: FAIL=6 WARN=3 PASS=1 MANUAL_VERIFY=2
Findings: FAIL=11 WARN=8 INFO=0
Every finding names the file and line, the risk, and the fix. Example: `src/lib/supabaseClient.ts:6` referenced a service-role key in client code. The report masks secret-shaped values as `[REDACTED]`.

Step 2: A local staging fix diff for the top blockers.
The local after folder shows the sample diff. No merged PR or client work is claimed:
- Browser client uses only `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
- RLS is enabled on all 3 public tables, with owner policies using `auth.uid() = user_id`
- `SECURITY DEFINER` RPC pins `search_path` and revokes execute from `public, anon`
- Auth callback exchanges the code, calls `getUser()`, and allows 3 relative redirect paths
- Stripe webhook verifies `stripe-signature` on the raw body with `constructEvent` and records `event.id` in `processed_webhooks`
- Report UI drops `dangerouslySetInnerHTML`
- `tsconfig.json` sets `strict: true`, and `package.json` adds `build`, `typecheck`, and `test`
- A private storage bucket limits files to 5 MB and `application/pdf`
- README adds deploy and rollback steps

Step 3: A passing smoke test.
The same audit now returns:
LAUNCH-GATE VERDICT: PASS
Counts: FAIL=0 WARN=0 PASS=12 MANUAL_VERIFY=0
Findings: FAIL=0 WARN=0 INFO=0
`python tests/playwright_smoke.py` prints 8 PASS lines and ends with `ALL PLAYWRIGHT SMOKE CHECKS PASSED`.

What this is not: a certified penetration test, a "zero vulnerabilities" promise, or a production write. Fix work goes to staging as PRs for owner review and merge. Live RLS probes, webhook replay, redirect checks, headers, and rollback drills stay on the manual checklist. The 72-hour clock starts when cleared funds and read-only access arrive, with a full refund of the advance by the agreed return route if the clock is missed.

The self-built local sample repo is here: [INSERT GITHUB DEMO URL]

If you want this on one MVP: Fast Triage is ₹15k / $250 (100% credited within 14 days), or book the Launch-Gate Rescue at ₹49k-₹59k / $650-$750: [INSERT PROOF PAGE URL]
```


**Pre-publish notes:** Replace placeholders. Add disclosure. Keep the "What this is not" paragraph. Do not name or mock a specific competitor.

---

### Part 2: Five Live Verified Community Showcase / Feedback Threads

**Verification window:** Dec 21, 2026 evening UTC (Dec 22, 2026 early IST). Every primary URL below was fetched live with the web fetch tool and returned the post content shown.

**Selection rule:** Each thread is dated Dec 15-22, 2026, shares a live app, demo, or repo, and explicitly asks for feedback or architectural input.

**Comment rule:** Comments are 4-6 lines, constructive, and architecture-level only. No payloads, no live probing, no exploit steps against anyone's production app. No hard sales pitch. Do not drop links unless the founder asks for a checklist. All comments are drafts; nothing was posted.

#### Thread 1 - Hacker News `Show HN: We built a multiplayer party game in one week using AI agents`

- **URL:** https://news.ycombinator.com/item?id=50991117
- **Posted:** Dec 21, 2026, 14:31 UTC (was 3 hours old at fetch)
- **Author:** florianrudaj
- **Live app:** https://playwinterpost.com/
- **Feedback signal:** "Would love to hear your feedback!"
- **Activity at fetch:** 4 comments, 2 points
- **Verify status:** Live, content fetched.

**Draft comment (5 lines):**

> Congrats on shipping in a week. The orchestrator/solver split is clear, and server-authoritative multiplayer is the right call for a race game.
> For the public launch this week, two checks I would run first: a smoke test where two browsers join the same room and finish one round, and a simple cap on room and event creation per session so one script cannot flood the lobby.
> Also test the reconnect path: close a tab mid-round and confirm the server state is still consistent when the player returns.
> Curious how you handle late joiners and a host disconnect during a match.

#### Thread 2 - Hacker News `Show HN: We built an ML engineer agent that topped OpenAI's MLE-bench`

- **URL:** https://news.ycombinator.com/item?id=50936869
- **Posted:** Dec 17, 2026, 15:08 UTC
- **Author:** ecballer17
- **Live demo and repo:** https://mlebench.impulselabs.ai/#open/1 and https://github.com/impulse-ai/mlebench-medals
- **Feedback signal:** "Please try it and offer feedback!"
- **Activity at fetch:** 32 points, 3 comments
- **Verify status:** Live, content fetched.

**Draft comment (5 lines):**

> Congrats on the MLE-bench numbers, and thanks for publishing the repro repo.
> The part I would want to see next is the leakage guard: a short test or note that shows how the agent checks split integrity and detects target leakage before training.
> On the data-access question upthread, a one-diagram answer would help: what leaves the user's environment, what stays local, and where the deployed endpoint lives.
> A minimal example task with a small public CSV would also let people reproduce one medal end to end.
> I would also like to see the failure cases from High, not only the medal count.

#### Thread 3 - Dev.to `My analytics trusts any UUID-shaped cookie - so one script can mint 180 visitors a minute under my own rate limit`

- **URL:** https://dev.to/krish_verma_77e28d3fd63ca/my-analytics-trusts-any-uuid-shaped-cookie-so-one-script-can-mint-180-visitors-a-minute-under-my-mjp
- **Posted:** Dec 21, 2026, 15:52 UTC
- **Author:** Krish Verma (CineHindi)
- **Live demo and repo:** https://cine-hindi.vercel.app/ and https://github.com/akyourowngames/movix
- **Feedback signal:** "Feedback welcome, especially from people who have signed analytics cookies and regretted it."
- **Activity at fetch:** 0 comments
- **Verify status:** Live, content fetched.

**Draft comment (5 lines):**

> Good write-up. Your instinct to sign `uuid.hmac` is right, and it stays stateless: HMAC the UUID with a server-only secret, compare on read, and treat a bad signature like no cookie.
> Two small additions that cost little: return 204 for unknown event names before touching the RPC, and add one unit test that sends a made-up UUID and confirms the server issues a fresh signed cookie.
> For the session reset question, separate the two ages: keep a fixed `session_started_at` inside the signed cookie and extend only the visitor TTL.
> On whether it matters: sign it once the numbers drive any decision, even a roadmap choice. Before that, a README note saying "anonymous visitor id is client-asserted" is honest enough.

#### Thread 4 - GitHub Discussion `vercel/next.js #103432`: Open-source Next.js App Router + Stripe prepaid credits starter

- **URL:** https://github.com/vercel/next.js/discussions/103432
- **Posted:** Dec 16, 2026 (active through Dec 21, 2026)
- **Author:** allenling
- **Repo and product:** https://github.com/creditferry/examples/tree/main/nextjs-stripe and https://creditferry.dev
- **Feedback signal:** "Would love any feedback on the App Router route patterns or edge cases you've run into building prepaid credit systems in Next.js!"
- **Activity at fetch:** 2 comments, 1 reply, active Dec 21, 2026
- **Verify status:** Live, content fetched.

**Draft comment (5 lines):**

> Solid starter. Raw-body verification with `request.arrayBuffer()` and deterministic wallet keys are the two details people usually miss.
> One edge case I would test explicitly: a failure after the webhook records the event id but before the credit grant commits. If the retry is treated as a duplicate, credits are silently dropped. Mark the event processed only after the ledger commit, or keep a `received` to `processed` status column.
> Second: replay the same Stripe event twice in staging and assert the ledger has one entry and the balance moves once.
> A short README section on what happens when the buyer closes the tab before polling would also help.

#### Thread 5 - Supabase GitHub Discussion `#55366`: Guest approvals without client accounts (ReviewFlow)

- **URL:** https://github.com/supabase/supabase/discussions/55366
- **Posted:** Dec 16, 2026 (active through Dec 19, 2026)
- **Author:** benweb3
- **Live demo:** https://app.frogse.com/review/demo
- **Feedback signal:** "I'm curious how other teams handle that window for client work. Do you use shorter lifetimes and refresh images, or serve them through a route that checks access on every request?"
- **Activity at fetch:** 2 comments, active Dec 19, 2026
- **Verify status:** Live, content fetched.

**Draft comment (5 lines):**

> Clean split between review-link access and screenshot access. For the revocation window, I would proxy the screenshots through your Next.js route and check the link on every request, with `Cache-Control: private, no-store`.
> If you want to keep bytes off the server, redirect to a signed URL with a 60-second TTL instead of 15 minutes. The trade-off is that you cannot revoke one signed URL early.
> Also add `Referrer-Policy: no-referrer` on the review route so the raw token never leaks to third-party assets, and rate limit token lookups and signed-URL minting.
> One test worth adding: revoke the link, then confirm a fresh image request returns 403 while an already-loaded image stays in the browser cache.

#### Verified reserve threads (not in the main five)

- **Indie Hackers, Dec 19, 2026 - "Launching on Product Hunt today: Botato"** - https://www.indiehackers.com/post/launching-on-product-hunt-today-botato-YsiJ69DcE6k4sgnkMccs - live app https://bota.to/ - "Feedback and comments welcome" - 14 comments. Verified live. Use if one of the five closes comments.
- **Indie Hackers, Dec 20, 2026 - "After Launchline feedback, I built Trustline"** - https://www.indiehackers.com/post/after-launchline-feedback-i-built-trustline-five-one-file-trust-pages-azDpeW6AVfEsrqqZsobQ - live demo linked in post - asks two explicit feedback questions - 13 comments. Verified live.
- **GitHub Discussion vercel/next.js #103491, Dec 17, 2026 - Playwright starter for Next.js + Stripe Checkout downloads** - https://github.com/vercel/next.js/discussions/103491 - MIT repo linked in post. Verified live.

#### Platform verification log and honest limits

- Direct page fetches succeeded for all five primary threads and all three reserves.
- Hacker News Show HN threads for Dec 15-21 were enumerated with the public HN Algolia API (`search_by_date` for `show_hn`).
- Two later web searches returned HTTP 429 (rate limited). Discovery after that used direct category pages (GitHub Discussions Show and tell for `vercel/next.js` and `supabase/supabase`) and the HN API.
- X/Twitter and Reddit were not verified with a primary fetch. Do not count them as verified sources.
- The Lovable community gallery was skipped because a third-party blog said it is closed. That claim was not primary-verified.
- Posting on HN, Dev.to, Indie Hackers, and GitHub needs a signed-in account. No comment was posted. No live vulnerability test was run on any shared app.

---

### Part 3: Weekly Teardown SOP - 15-Minute Repeatable Loop (Weeks 2-5 through Jan 31, 2027)

All publication is optional. Use at most one slot on an available working day. Keep Sundays and January 1–3 free.

**Core rule:** A teardown uses our own `SIMULATED` PulseTrack fixture, our own CLI output, and public provider documentation. Never tear down a stranger's live app or publish live exploit steps. That rule removes most legal, ethical, and platform risk.

#### The 15-minute loop (one teardown per slot)

**Step 1 - Pick the slot topic (2 minutes).**
Use the weekday theme. Do not invent a new topic from scratch.

| Day | Topic theme | Proof asset to reuse |
|---|---|---|
| Monday | Supabase RLS, policies, or key exposure | T1 before/after report |
| Tuesday | Stripe or Razorpay webhook signature and idempotency | T2 handler diff |
| Wednesday | Auth redirects, session checks, rate limits, Playwright test | T3 callback diff + smoke test output |
| Thursday | Finance and ops tie-out (non-tax, non-GST) | `order_sync_check.py` rules and CLI |
| Friday | Delivery scope: audit + staging PR + test vs report-only | T5 scorecard and file list |
| Saturday (optional) | Checklist explainer, one real CLI snippet, or FAQ answer | Latest verified report |
| Sunday | Rest | None |

**Step 2 - Adapt the hook and channel (6 minutes).**
Open the matching Week 1 teardown as the base. Change only these items:
- One new opening hook tied to the platform audience (for example, a Lovable founder on Indie Hackers vs an ops lead on LinkedIn).
- Channel length and formatting. Dev.to gets headings and code fences. LinkedIn gets a short hook, 5 bullets, and the link in the first comment or end of post. Indie Hackers gets the story plus one question.
- One fresh proof line from a real re-run of the CLI or test, if the date or version changed.

Keep these fixed in every teardown:
- 250-450 words.
- One `SIMULATED FICTIONAL APP` label on any PulseTrack excerpt or output.
- One real code, SQL, or CLI excerpt.
- One scope line: static and configuration pre-check, not a certified penetration test.
- Both links: `[INSERT GITHUB DEMO URL]` and `[INSERT PROOF PAGE URL]`.
- Offer line: Fast Triage ₹15k / $250, or Launch-Gate Rescue ₹49k-₹59k / $650-$750; for ops topics, the Finance & Ops Reconciliation Desk ladder.

**Step 3 - Run the compliance gate (3 minutes).**
Do not publish if any answer is "no".

- [ ] Is every synthetic fixture clearly labeled `SIMULATED`?
- [ ] Is any real client, user, merchant, or stranger's live app named or shown? (Must be no.)
- [ ] Are there real secrets, tokens, customer rows, or PII? (Must be no.)
- [ ] Did I claim "certified penetration test" or "zero vulnerabilities"? (Must be no.)
- [ ] Do prices match the current proof page exactly?
- [ ] Are both placeholder links replaced and loading in a private window?
- [ ] Is the call to action one soft paragraph, not repeated in every paragraph?
- [ ] Is the disclosure line present where the platform expects it?
- [ ] Does the body stay inside 250-450 words?
- [ ] Is the post standalone value first, offer second?

**Step 4 - Publish one primary plus at most one cross-post (2 minutes).**
- Post the primary on schedule. Cross-post an adapted version, not an identical copy with the same title, on one secondary channel at least 2 hours later.
- Never post the same teardown to more than 2 channels on the same day.
- Never submit a teardown as a Hacker News `Show HN` link. It is not a product launch. Use relevant discussion replies only if the post directly answers the question.
- Never post unsolicited links in comments or DMs. On GitHub Discussions and community threads, answer the technical question first. Add the demo link only if the founder asks for the checklist.
- Leave the first 10 minutes after posting free to reply to early comments. If life interrupts, reply once within 24 hours.

**Step 5 - Log the result and close the loop (2 minutes).**
Add one row to the teardown tracker:

`date | platform | URL | topic | word count | views | comments | inbound replies | next action`

Copy any inbound reply into the pipeline within 24 hours. Then stop. Do not refresh metrics more than once a day.

#### Weekly cadence (Weeks 2-5 plus the Jan 31 finish)

Use up to 15 minutes inside scheduled proof time. Review results on Saturday only if useful. Never extend the business day to publish.

| Week | Dates | Optional slots | Slots (primary + cross-post) | Notes |
|---|---|---|---|---|
| Week 1 | Dec 22–28 | Up to 5 | Dec 22–24, 26 and 28 | Skip Dec 28 if traveling. |
| Week 2 | Dec 29–Jan 4 | Up to 3 | Dec 29–30 and Jan 4 | Skip travel days. Reserve Dec 31 for the books. |
| Week 3 | Jan 5–11 | Up to 6 | Jan 5–9 and 11 | Answer one recurring buyer question. |
| Week 4 | Jan 12–18 | Up to 6 | Jan 12–16 and 18 | Use a verified example. |
| Week 5 | Jan 19–25 | Up to 6 | Jan 19–23 and 25 | Keep only topics that start eligible conversations. |
| Week 6 | Jan 26–31 | Up to 5 | Jan 26–30 | Skip holidays and month-end work. |

These are possible dates. Zero posts is acceptable. Never displace paid work, rest, travel or collections to hit a publication count.

#### Burnout and policy guardrails for Weeks 2-5

1. Skip missed slots. Do not double-post.
2. **Batch only the proof refresh.** Re-run `launch_gate_check.py`, `playwright_smoke.py`, and `order_sync_check.py` once at the start of each week. Write down the exact date and output. Do not re-run for every post.
3. Save new ideas for the next working review.
4. **Cap engagement time.** Replies are 5 minutes per day in the morning, plus 10 minutes after posting. Do not argue in comments. If a comment is hostile, reply once with a scope fact or ignore it.
5. **Keep the template library.** By Week 3 you should have five reusable outlines and one shared disclosure block. Writing from a template is expected and faster.
6. **Platform rules stay fixed.** No fake logos, no fake testimonials, no live-app exploitation, no secret or PII exposure, no spam DMs, no repeated identical cross-posts, no "guaranteed security" claims.
7. Check whether a post led to a qualified buyer conversation. Stop or change the topic when publishing takes time away from better opportunities.

#### Copy-paste disclosure block

Use where transparency helps (Indie Hackers, Dev.to, LinkedIn):

> Disclosure: I build and sell the Launch-Gate Rescue audit shown here. The demo app is synthetic and shared so you can check the work before hiring anyone. This is a static and configuration pre-check, not a certified penetration test.

## Ready-to-Run Local Proof & Delivery Toolkit

All proof files are self-built and synthetic. Every sample says `SIMULATED`. No client names, keys, or personal data appear in the proofs. The local CLIs run on local files only.

| Asset | Lane and purpose | Link |
| --- | --- | --- |
| Self-built local sample repo (optional public link) | Primary Lane — self-built local before/after sample, **BUILT & VERIFIED locally** (26 files, git `main`, `before-report.md` NO-GO, `after-report.md` 12/12 PASS, `tests/playwright_smoke.py` 8/8 PASS). Not proof of paid launches, merged PRs, or clients. Publish with `git remote add origin <repo-url> && git push -u origin main` only if you want a public link; deployment is not required for every reply if the buyer accepts a truthful attached CV/portfolio. | `04-Business/1-Current-Business/Tools/launch-gate-demo/` |
| Synthetic Launch-Gate audit report | Primary Lane — 2-page A4 `SIMULATED` proof PDF | [[01-Productivity/1-Strategy/My Strategy For Singularity/Reference/Launch-Gate Audit - synthetic example.pdf\|Launch-Gate Audit - synthetic example.pdf]] |
| Synthetic HubSpot Serverless Triage report | Inbound referral only — A4 `SIMULATED` proof PDF | [[01-Productivity/1-Strategy/My Strategy For Singularity/Reference/HubSpot Serverless Triage - synthetic example.pdf\|HubSpot Serverless Triage - synthetic example.pdf]] |
| Synthetic Order-Sync repair report and working workbook | Secondary Lane — repair PDF and `.xlsx` workbook | [[01-Productivity/1-Strategy/My Strategy For Singularity/Reference/Order sync repair - synthetic example.pdf\|Order sync repair - synthetic example.pdf]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/Reference/Order check - working example.xlsx\|Order check - working example.xlsx]] |
| `launch_gate_check.py` | 12-check Supabase/React/Lovable static audit CLI | [[04-Business/1-Current-Business/Tools/launch_gate_check.py\|launch_gate_check.py]] |
| `hubspot_serverless_triage.py` | HubSpot `/_hcms/api/` to `2026.03+`/`2026.09` triage CLI. Inbound referral only. | [[04-Business/1-Current-Business/Tools/hubspot_serverless_triage.py\|hubspot_serverless_triage.py]] |
| `order_sync_check.py` | Read-only CSV/XLSX order-sync reconciliation CLI | [[04-Business/1-Current-Business/Tools/order_sync_check.py\|order_sync_check.py]] |
| `finance_reconcile_check.py` | Read-only 3-way reconciliation CLI for orders, gateway payouts, and ledger entries. Python stdlib only, exact `Decimal` math, PII-column guardrail, non-tax and non-GST. **16/16 PASS.** | [[04-Business/1-Current-Business/Tools/finance_reconcile_check.py\|finance_reconcile_check.py]] |
| `finance-reconcile-demo/` | Synthetic 3-way demo: 12 orders, 10 payouts, 20 ledger rows, 6 exception buckets, `INR 9,455.00` at risk. Reproducible proof for the Rail 2 offer. **16/16 PASS.** | `04-Business/1-Current-Business/Tools/finance-reconcile-demo/` · [[04-Business/1-Current-Business/Tools/finance-reconcile-demo/README.md\|README]] · [[04-Business/1-Current-Business/Tools/finance-reconcile-demo/reports/reconciliation-report.md\|reconciliation-report.md]] |
| `proof-page/index.html` | `$0` static proof and fixed-scope offer page (template with `[INSERT ...]` contact placeholders) | [[04-Business/1-Current-Business/Tools/proof-page/index.html\|proof-page/index.html]] |
| `proof-page/configure_proof_page.py` | Fills the contact placeholders, copies the 4 bundled proof assets, and writes a ready-to-deploy folder for Cloudflare Pages Direct Upload or GitHub Pages. | [[04-Business/1-Current-Business/Tools/proof-page/configure_proof_page.py\|proof-page/configure_proof_page.py]] |
| `proof-page/proof-assets/` | The 4 bundled `./proof-assets/` files: Launch-Gate Audit PDF, HubSpot Serverless Triage PDF, Order check `.xlsx` workbook, and Order sync repair PDF. | `04-Business/1-Current-Business/Tools/proof-page/proof-assets/` |
| `engineer-profile/profile-template.html` | Truthful 1-page A4 profile template (no external fonts, scripts, or network requests). | [[04-Business/1-Current-Business/Tools/engineer-profile/profile-template.html\|engineer-profile/profile-template.html]] |
| `engineer-profile/build_profile_pdf.py` | Fills the profile template, renders the 1-page A4 PDF with Playwright Chromium, and verifies one page, A4 size, embedded fonts, no overflow, and no placeholders. Use for Lead A and direct contracts. | [[04-Business/1-Current-Business/Tools/engineer-profile/build_profile_pdf.py\|engineer-profile/build_profile_pdf.py]] |

## Hard payment, refund, and compliance guardrails

- **No cold Gmail.** [Gmail Program Policies](https://support.google.com/mail/answer/16734397?hl=en) prohibit using Gmail to distribute spam or unsolicited commercial mail. Use Gmail only for replies to invited requests, open public application routes, and transactional invoices.
- **No cold WhatsApp.** [WhatsApp Business Messaging Policy](https://whatsappbusiness.com/policy/) permits contact only when the person gave the number and opted in. Never use broadcast lists or scraped numbers.
- **No cold calls or SMS in India.** [TRAI TCCCPR 2018](https://www.trai.gov.in/node/3199) has no B2B exemption. The [Third Amendment 2026](https://www.trai.gov.in/sites/default/files/2026-09/Regulation_18092026.pdf) adds AI detection and staged enforcement. Do not call published office numbers cold.
- **No generic forms, scraped lists, bots, or automated DMs.** The [LinkedIn User Agreement](https://www.linkedin.com/legal/user-agreement) and [X automation rules](https://help.x.com/en/rules-and-policies/x-automation) prohibit bots and unsolicited automated messages. [Reddit spam policy](https://support.reddithelp.com/hc/en-us/articles/360043504051-Spam) bans repeated unsolicited private messages. Manual public replies to genuine hiring posts are allowed where the rules permit.
- **Public value teardowns.** Post only on public showcase apps, repos, and communities where the rules allow it. Zero spam. No unsolicited DMs or cold email. Use public data only. Label the work as an independent public teardown.
- **Community board rules.** Make: one human-written Offer Help listing only. No links, contact details, or AI posts in Hire Help. Read the [Make guidelines](https://community.make.com/guidelines). n8n: reply only through the route in the listing. Read the [n8n Jobs guidelines](https://community.n8n.io/t/jobs-category-guidelines-posting-and-applying/941). Shopify Ask & Offer: no promotional links or contact details. Read the [Shopify guidelines](https://community.shopify.com/guidelines).
- **No fake proof.** Never claim third-party client logos, paid history, testimonials, partner status, merged PRs, paid launches, or penetration-test certification. Every demo says `SIMULATED`. Never imply a client relationship exists. Show the self-built local before/after sample or a truthful attached CV/portfolio first, then the honest no-logos line. The sample is not proof of paid launches, PRs, or clients.
- **Invoice first.** Start only after the advance or full fee clears in the bank and the inputs arrive. Overseas: pass screening by December 23 for December cash, or treat as January. Never split an invoice to avoid fees or review.
- Protect all unearned or refundable funds. Confirm the refund route before quoting. Apply the signed scope. For Rescue, a missed delivery deadline requires an advance refund and no balance. If delivery was on time but staging still fails after the included revision, waive the balance. Keep any other open obligations reserved.
- **Data limits.** No secrets by email. No admin or service-role keys. No customer personal data. One MVP or codebase per fee at Tier 1 and Tier 2. Fix work is branch-only on staging. The owner approves every merge, production change, deploy, and rollback.
- Domestic payments use IMPS or NEFT. For overseas jobs of $1,000 or more, check Skydo first. Confirm the current fee for each receipt. For smaller jobs, verify a lower-cost route before quoting. Do not assume activation, settlement or a working refund route. Never split an invoice to avoid review or fees. Protect the ₹1,50,000 move fund and essential expenses.
- **Upwork Connects Trap.** All 12 fresh Upwork radar leads require paid Connects (`$18–$43` for all 12). Never rely on Upwork for base cash under `$0` spend. Use free Connects only if available. Unlock `$15` of Connects only after the first domestic cash clears, and count any result as February pipeline.
- **Taxes.** A 10% Section 194J TDS can apply when a corporate payer crosses the `₹50,000` aggregate threshold. Single `₹15,000` Triage tickets do not automatically avoid TDS. Confirm withholding with the payer before invoicing. GST collected after registration is government money, not revenue. Finance & Ops work is non-tax, non-GST, and non-filing.

## Sources

- Lead A: [Ignite Edu Future Torre canonical post](https://torre.ai/post/DWVBRLqW-ignite-edu-future-technical-intern-junior-full-stack-developer-senior-full-stack-engineer-technical-auditor).
- Lead B: [Vinyl-Fencing.ca WordPress Jobs post](https://jobs.wordpress.net/job/website-developer-freelancer/).
- Lead C: [Amplifirm Integration Developer](https://www.amplifirm.com/careers/integration-developer/) and [Bejamas Freelance Hub](https://bejamas.com/freelance-hub).
- Benches: [Sidekick Network](https://www.sidekickstrategies.com/network/join), [Market Veep](https://www.marketveep.com/careers/fractional-integration-specialists), [Steadman Hub contractor community](https://www.steadmanhub.com/hubspot-contractor-community-/), [Taproom freelance page](https://thetaproom.myshopify.com/pages/freelance-shopify-developer-remote-worldwide), [revpack freelance HubSpot admin](https://www.revpack.co/careers/freelance-hubspot-admin), [Storetasker](https://www.storetasker.com/become-an-expert).
- Direct contract sources: [Wellfound](https://wellfound.com/jobs), [HN Who is hiring December 2026](https://news.ycombinator.com/item?id=50716606), [WordPress Jobs](https://jobs.wordpress.net/), [Startupbricks](https://www.startupbricks.in/careers/whatsapp-lifecycle-automation-specialist), [Torre](https://torre.ai/).
- Supabase keys and RLS: [API keys guide](https://supabase.com/docs/guides/api/api-keys), [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security).
- Stripe webhooks: [Webhooks documentation](https://docs.stripe.com/webhooks). Shopify webhooks: [Webhooks overview](https://shopify.dev/docs/apps/build/webhooks).
- HubSpot: [Sunset changelog](https://developers.hubspot.com/changelog/sunsetting-design-manager-serverless-functions-and-older-node.js-runtimes-for-custom-code-actions), [migration guide](https://developers.hubspot.com/docs/cms/reference/serverless-functions/migrate-design-manager-serverless-to-projects).
- Shopify ScriptTag sunset (deferred to February 1; research only): [Deprecation changelog](https://shopify.dev/changelog/posts/online-store-script-tags-deprecation), [`scriptTags` query](https://shopify.dev/docs/api/admin-graphql/latest/queries/scriptTags).
- Payments: [Skydo pricing](https://www.skydo.com/pricing), [Skydo terms](https://www.skydo.com/terms-of-use), [Skydo refund policy](https://www.skydo.com/refund-policy), [Infinity pricing](https://www.infinityapp.in/faqs/articles/how-infinity-pricing-works), [BriskPe](https://briskpe.com/), [Wise India setup](https://wise.com/in/blog/how-to-open-wise-business-account), [RBI holiday matrix](https://www.rbi.org.in/Scripts/HolidayMatrixDisplay.aspx?drMonth=12&drRegionalOffice=0&drYear=2026).
- Finance & Ops market anchors: [Storedesignexpert payout reconciliation](https://storedesignexpert.com/shopify-payout-and-payment-gateway-reconciliation-automation/), [Pynabyte accounting automation](https://www.pynabyte.com/), [LZ Financial Shopify payout reconciliation](https://www.lzfinancial.ca/shopify-payout-reconciliation-service-canada/).
- Offer competitors: [Lovable2Live audit](https://lovable2live.com/lovable-security-audit/), [Luca Gennaro security audit](https://lucagennaro.com/security-audit), [App369 AI-built app costs](https://app369.com/blog/cost-to-finish-ai-built-app-2026/), [NotJuzApp Lovable fix costs](https://notjuzapp.com/blogs/how-much-does-it-cost-to-fix-a-lovable-app), [Zer0xception automation repair](https://zer0xception.com/automation-repair), [AppRescueDesk](https://apprescuedesk.com/n8n-fix-service).
- Upwork Connects: [Connects costs, uses, balances](https://support.upwork.com/hc/en-us/articles/211062898-About-Connects-costs-uses-balances-and-expiration), [Respond to an invitation](https://support.upwork.com/hc/en-us/articles/211063018-How-to-respond-to-an-invitation-to-apply-on-Upwork).
