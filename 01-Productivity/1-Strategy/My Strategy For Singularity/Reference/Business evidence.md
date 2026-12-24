---
type: strategy-guide
status: active
updated: 2026-12-22
summary: "December 21 v2.0 three-rail reset, historical conditional Monte Carlo scenarios (not observed odds or a budget basis), policy and platform evidence, payment-rail audit, December 20 and 19 evidence, Neil McDevitt citations, and 94 sources."
tags: [singularity, strategy]
---

[[01-Productivity/1-Strategy/My Strategy For Singularity/Hubs/1.4 Research and Sources|Research]] / Decision evidence

# What supports the plan?

> [!note] Current business plan
> Use [[04-Business/1-Current-Business/README|Current Business]] for the next action, [[01-Productivity/1-Strategy/My Strategy For Singularity/December 21 decision|offer terms]] for prices and [[04-Business/1-Current-Business/Monthly decisions|monthly decisions]] for switch dates. Dated research and simulations describe earlier assumptions.

**What the evidence supports** — The December review identified two offers worth testing. It did not establish a paying customer or a reliable forecast. Use [[01-Productivity/1-Strategy/My Strategy For Singularity/December 21 decision|offer terms]] for scope and [[01-Productivity/1-Strategy/My Strategy For Singularity/Playbooks/P7 — Operating Rules, Daily Record and Hard Locks#December sales record|sales record]] for actual results.

**Jump to:** [[#December 21 red-team reset and live evidence|Dec 21 reset and evidence]] · [[#Payment rails and platform holds|Rails and holds]] · [[#Live agency benches for January seeding|8 agency benches]] · [[#What the December 20 live research changes|Dec 20 historical]] · [[#What the December 19 evidence changes|Dec 19 historical]] · [[#What changed the choice|Old verdict]] · [[#Who is actually reachable|Reachable leads]] · [[#Can these tests reach a bigger budget?|Big-budget tests]] · [[#What supports the long view|Long view]] · [[#How to verify a sale|Verify a sale]] · [[#Sources|94 sources]]

## December 21 red-team reset and live evidence

The December 21 red-team audit and live policy, platform, and payment-rail checks replace the December 20 three-offer plan. The compliance rule is fixed. No cold Gmail, no cold WhatsApp, no cold calls, no generic forms, no crawling, no unpaid custom work, and no fake portfolio. [75][76][77]

| Finding (Dec 21, 2026) | Verified evidence | Decision impact |
| --- | --- | --- |
| **Policy lock** | Gmail Program Policies ban spam and unsolicited commercial mail at any volume. The Google Workspace AUP bans unsolicited mass email. The WhatsApp Business Messaging Policy requires a saved number and opt-in before contact. India TRAI TCCCPR 2018 has no B2B exemption. The Third Amendment (Sept 18, 2026) adds AI detection and staged enforcement. [75][76][77] | Zero cold Gmail, zero cold WhatsApp, zero cold calls, zero generic forms. Use invited replies, warm referrals, and listed applications only. |
| December decisions | The review narrowed the offers to a launch review and a check for missing or duplicate orders. | Screen eligible requests in [[01-Productivity/1-Strategy/My Strategy For Singularity/Month 0 — December 2026\|December]]. Keep custom work paid. |
| January decisions | Repeat orders and referral access remain unverified. | Use the [[01-Productivity/1-Strategy/My Strategy For Singularity/Month 1 — January 2027\|January plan]] to test both. Track the gap between signed work and bank credits. |
| **HubSpot Legacy Serverless sunset** | Creation blocks started Nov 3, 2026. Edit blocks started Nov 17, 2026. Functions stop on **Feb 1, 2027**, and `/_hcms/api/` requests fail. Content Hub Enterprise is required. HubSpot cannot auto-migrate. Build on `2026.09` or `2026.03`. `2025.1` is sunset. **`2025.2` has no serverless support.** Use `hs project migrate` for older projects. [78] | Inbound referral and agency-bench add-on only (`0%` active quota). Keep the `$495` triage (48h turnaround) and the `$2,500–$3,500` remediation floor ready only if an agency bench or named partner invites the work. Never target `2025.2`. |
| **Shopify ScriptTag and app-owner split** | ScriptTag create and update stopped Oct 1, 2026. Storefront injection stops **Mar 1, 2027**. The `scriptTags` query returns only tags created by the requesting app. [79] App-vendor work anchors at `$600–$1,200` for tokens, `$1,500–$3,000` for ScriptTag migration, and `$400–$900` for IP allowlist. Generic merchant cleanup anchors at `$39–$129`. [80] | Defer Shopify to Feb 1. Reopen only with a warm Shopify partner or agency and a funded primary lane. Do not sell generic store cleanup as a flagship. |
| **Meta WhatsApp INR cutoff** | Meta stops messages on Jan 1, 2027 for eligible India Sold-To customers on non-INR Messaging accounts. The deadline is Dec 31, 2026. Meta runs a Currency Migration API. Zoho handles migration for its own accounts. [81][82] | Kill W-INR as an active lane. Inbound residual failures only after the provider path, with full prepay. Do not forecast it. |
| **Supabase API keys** | New publishable keys use `sb_publishable_...`. Secret keys use `sb_secret_...` and bypass RLS. Legacy `anon` and `service_role` JWTs are deprecated starting early 2027. Secret keys must never enter a browser bundle or source control. [83] | Check both key formats in every invited MVP audit. Treat a leaked `sb_secret_` or `service_role` key as a critical finding. |

### Payment rails and platform holds

Fee figures below are all-in USD including GST unless noted. Actual settlement uses the bank credit.

| Rail | Verified fee and timing (Dec 21, 2026) | Cash role |
| --- | --- | --- |
| **Infinity** | 0.5% GST-inclusive fee: `$0.50` on `$99`, `$2.48` on `$495`, `$17.50` on `$3,500`. Account activation is about 1 business day. Bank credit is within 24h. [85] | Cheapest audited fee from `$99` to `$3,500`. Activate now for January. |
| **BriskPe** | `$16` or `$25` plus 18% GST. `$18.88` on `$99`, `$395`, and `$495`. `$29.50` on `$3,500`. KYC takes under 5 minutes. Bank credit is T+1. [86] | Usable now for a fast virtual account. |
| **Skydo** | `$19` plus GST on `$0–$2,000` (`$22.42`). `$29` plus GST on `$2,001–$10,000` (`$34.22`). Credit is T+1 to T+3 business days after screening. [84] | US domestic ACH and Fedwire collection. Never promise a date. Overseas December cash needs screening by Dec 23. |
| **Razorpay MoneySaver** | 1% plus 18% GST. Flat `₹1,000` plus GST below `₹1L`. `$12.33` on `$99`, `$395`, or `$495`. `$17.70` on `$1,500`. `$41.30` on `$3,500`. Settlement is T+1 from capture or invoice upload, whichever is later. Non-CKYC activation takes 3–4 business days. [88] | Activate for January. Do not count it for December cash without completed KYC. |
| **Wise Business India** | About `$3.01` on `$99`, `$10.35` on `$495`, and `$66.02` on `$3,500`. Activation takes 2–10 working days. Bank arrival takes 0–3 working days local or 2–6 working days SWIFT. [87] | January or February only. Skip for December cash. |
| **PayPal India** | About 7.3% all-in. `$7.49` on `$99`, `$36.27` on `$495`, and `$254.67` on `$3,500`. KYC takes 2–3 days. Bank arrival takes up to 5 business days. [89] | Use only when a client insists. Never count it for December. |
| **India IMPS / NEFT** | IMPS runs 24×7 with a `₹5L` per-transaction limit. NEFT runs 24×7 in half-hour batches with no RBI limit. RBI bank holidays are Dec 25, Dec 26 (fourth Saturday), and Dec 27. [90] | Preferred domestic rail. Do not rely on UPI `₹1L/day` for large invoices. |

| Platform | Verified hold, fee, and timing (Dec 21, 2026) | December and January role |
| --- | --- | --- |
| **Upwork** | Fixed-price milestones have client review up to 14 days, then a 5-day security hold. Hourly funds release 10 days after the weekly billing period. Faster payouts apply only to eligible Top Rated hourly contracts. Connects cost `$0.15` each. [91] | Zero December cash. Treat proposals as February pipeline unless a milestone is released and withdrawal starts by Jan 22. |
| **Fiverr** | Standard 14-day safety clearance. Sellers keep 80%. Withdrawal minimums and fees apply by method. [92] | Not a December rail. Passive January channel only. |
| **Contra** | Standard payouts have a 4-day safety clearance. ACH adds 3–5 business days. SEPA adds 7–10. The free plan charges `$15` on `$1–$499` and `$29` on `$500+`. [93] | January pipeline only. A `$99` check nets about `$82` after fees before tax. |
| **eGig** | 0% commission and free to bid. Direct payment only. eGig holds no money and gives no payment guarantee. [94] | Passive India profile only. No visible order-sync demand. Do not count it as cash. |

### Live agency benches for January seeding

Capped at 30 min/day through Dec 24. Zero cold DMs, emails, or calls. Use only the application route each bench publishes. These are eight live benches. They do not prove paid demand.

- [Amplifirm — Integration Developer](https://www.amplifirm.com/careers/integration-developer/) — Remote integration developer for orders, warehouses, and payments. Form only. No email applications.
- [Bejamas — Freelance Hub](https://bejamas.com/freelance-hub) — Next.js and composable builds talent pool. B2B contract. 14-day payment cycle. Form only.
- [Sidekick Strategies — Sidekick Network](https://www.sidekickstrategies.com/network/join) — HubSpot Platinum partner-backed bench. No fee. Paid trial at your rate. Net 30.
- [Market Veep — Fractional Integration Specialist](https://www.marketveep.com/careers/fractional-integration-specialists) — HubSpot Diamond partner. Remote. 1099 contract.
- [revpack — Freelance HubSpot Admin](https://www.revpack.co/careers/freelance-hubspot-admin) — HubSpot Platinum partner bench. Per-project rate.
- [Steadman Hub — HubSpot Contractor Community](https://www.steadmanhub.com/hubspot-contractor-community-/) — HubSpot recruitment specialist talent pool.
- [The Taproom — Freelance Shopify Developer](https://thetaproom.myshopify.com/pages/freelance-shopify-developer-remote-worldwide) — Shopify Plus partner. Remote worldwide. ET overlap.
- [Storetasker — Become an Expert](https://www.storetasker.com/become-an-expert) — Shopify and ecommerce talent network. Takes a share of billings down to 10%. Paid from 200+ countries.

Additional slow bench options not in the active 8: Sales Operations OÜ ([HubSpot Talent](https://www.salesoperations.ee/are-you-a-hubspot-talent), certifications and skills test required) and Goonline ([Become an Expert](https://www.goonline.agency/become-an-expert), Shopify expert network). Excluded: Clickx (US, Canada, UK, NZ, and Australia only), Lobo Digital and Sphere Digital (UK only), 1min30 (French language barrier), and AB Global Studio (applications unavailable).

## What the December 20 live research changes

> [!warning] Historical research only. The three practical offers below (`3C`, `W-INR`, `ST-Mar1`) are superseded by the December 21 locked v2.0 three-rail plan.

The December 20 update adds live 2026 platform cliffs, settlement holidays, M&A absorption waves, and Track B benchmarks to the December 18–19 sources below. Older searches live in [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 5 — Offer research and buyer evidence|the research notebook]]. Listings expire. Vendor pages show substitutes or rules. Neither proves a buyer will hire me.

**December pivot.** Only two cold offers clear the `$2,000+` bleeding-neck filter with `$0` upfront spend and no cold calling. Both require proof before ask and fast direct wires before Thursday, December 31 IST.

| Finding (Dec 20, 2026) | Verified evidence | Decision impact |
|---|---|---|
| **Adversarial reset — Best 3 Dec offers** | Audit killed blind `D-Primary` (`2/10`, no public API, `0/18` GitHub emails) and `D-Backup` (`1/10`, closed SaaS bots), plus FMCSA (`1/10` wire, Motus phishing panic) and Hacked/GBP/DMARC (`$229–$890/yr`). Verified **3 practical winners** with **72 live HTTP-200 targets**: `3C` Agency Overflow (`8.0/10`), `W-INR` Meta WhatsApp India INR (`7.0/10`, Jan 1 halt, 24/7 IMPS), and `ST-Mar1` Shopify `ScriptTag` (`6.5/10`, `83/105` live `asyncLoad` hits).[69][70][71][72][73][74] | Replaces `D-Primary`/`D-Backup` cold sprint. Skydo issues US virtual ACH/Fedwire account |
| **Killed December candidates** | Old `$120`/`$200` offers, Dec 31 payout recon (`$21–$29/mo` SaaS, `$245/mo` Finaloop), GA4/CAPI (`$17–$225/mo`), GMC (`$600–$1k` ceiling), Visa VAMP, Jan 1 statutory/privacy/e-invoicing laws, CPSC recalls, SOC2 questionnaires, and HN Freelancer (20 seeking work, 0 buyers).[63] | Retired or killed for Dec 21–31 cold sprint |
| December 21–31 payment planning | Holidays and provider checks can delay a transfer. Two separate $2,250 payments less two assumed fees of $34.22 leave $4,431.56 before other costs.[58] | Verify settlement and review requirements for each payment. No amount guarantees clearance. |
| **`$0` outreach and video limits** | Loom Free caps at 25 lifetime videos (deleted still count). Zoho Mail bans cold email. Gmail safe cap is `10–15` new/day plain text.[59][60][61] | Use **OBS Studio + YouTube Unlisted**. No links in Touch 1. Verify UK Ltd/LLP status |
| **2026 M&A kills standalone `J1`/`J2`** | Stripe bought Metronome (`~$1B`), Adyen bought Orb (`$335M`), Salesforce bought m3ter, Airwallex bought Leapfin. Flexera bought ProsperOps, Palo Alto bought Portkey, Helicone entered maintenance, LiteLLM hit PyPI attacks.[64] | Retire standalone `J1`/`J2`. Absorb as Tier-0 DuckDB/Python modules inside **`A3`** |
| **Track B and oracle buyer checks** | ServiceTitan (`$961M` FY26, Max AI) and Thrive (`$12B`) lock cold India `B1` entry. India JJM hits `180–270+` day delays. Bessemer AI GM sits at `25%`/`60%`.[49][65][66][67] | Win with **`A3` → `B3` hybrid → `Moat 3` oracle** (Armilla AI, AIUC-1, Munich Re aiSure) + **`B4` Guild wrapper** (`$25k–$120k` realistic 6m) |

See [[01-Productivity/1-Strategy/My Strategy For Singularity/Dec-Jan Live Research and Execution Pack|Dec-Jan Live Research and Execution Pack]] for full target lists, scripts, and the exact `$500.00` January ledger.

## What the December 19 evidence changes

**Keep the two cheap-to-test offers. Change the buyer and ask size.** One urgent file tests trust. A producer with several similar files can place a batch. The first paid job must prove speed and scope.

Current baseline: zero approaches and zero verified funded buyers.

| Evidence | What it supports | What it cannot establish |
|---|---|---|
| [December 17 bank reconciliation request](https://www.upwork.com/freelance-jobs/apply/Automate-bank-reconciliation-across-our-QuickBooks-Online-and-Xero-client-files_~022133557989796875221/) | A `$1,500` brief proposed a five-file pilot across two accounting systems. One buyer can have a portfolio problem. | Required API experience and production automation. The budget cannot transfer to my simpler file check. |
| [Agency reporting request](https://www.upwork.com/freelance-jobs/apply/Set-Monthly-Client-Marketing-Reports-for-Our-Agency_~022092413203595351673/) and [AgencyAnalytics pricing](https://agencyanalytics.com/pricing) | Agencies need multi-client reporting. Standard automation already exists. | Recurring work is conditional. Ask about failed totals, broken links, or deadlines the existing tool still misses. |
| [A paid reporting test](https://www.upwork.com/freelance-jobs/apply/Weekly-Sales-KPI-Reports-CRM-Data-Reconciliation-Monthly-Retainer-Zoho-Excel-Google-Sheets_~022084836243390832252/) | A buyer explicitly described a small paid test and requested an existing example. | Listed `$160` budget warns on price. Does not establish a `$120` fee per file. |
| [December 3 urgent slide request](https://www.upwork.com/freelance-jobs/apply/Urgent-PowerPoint-Document-Designer-Needed-Start-Immediately_~022128634455365453878/) and [a template transfer listing](https://www.freelancer.com/projects/editing/transfer-slides-new-template) | First listed `$15`. Second listed `$10–30`. Deadlines coexist with low pay. | Zero support for assuming a `$200` sale. Seek approval ownership, source checks, and editable handoff. Decline simple reformatting. |
| [Skydo US guide](https://www.skydo.com/send-money-to-india/from-usa), [terms](https://www.skydo.com/terms-of-use) and [FedACH holiday dates](https://www.frbservices.org/about/holiday-schedules) | Model transfer, screening, payout, and closures separately. | Past use proves neither current activation nor a guaranteed credit date. |
| [Ravus](https://ravusinc.com/partners/stripe/) and the [FinOps provider landscape](https://www.finops.org/wg/finops-tools-and-services/) | Implementation partners and providers can already deliver much of the proposed work. | Zero proof they need to subcontract to me. Require a live deadline and a real gap. |

**Why I pass on other builds in December.** Generic web builds and automation consulting have open scope. New SaaS needs distribution and support. Outcome fees need baselines and wait time. Physical services need operators. I will take any of them sooner if a real buyer funds a bounded result with faster net cash.

See [[01-Productivity/1-Strategy/My Strategy For Singularity/Markets worth testing|the four-market comparison]], [[01-Productivity/1-Strategy/My Strategy For Singularity/December offers|December offers]], and [[01-Productivity/1-Strategy/My Strategy For Singularity/The June decision — What to build and sell#January experiments|January tests]].

## What changed the choice

**Verdict.** Run two small tests. Zero candidates passed all four emergency tests (visible damage, hard deadline, low price sensitivity, immediate fix). Confirmed December revenue from this research is `$0`.

| Candidate | Buyer evidence and competing option | Decision and what can reverse it |
|---|---|---|
| Report repair | A completed formula request listed £20–250 and showed 60 bidders.[11] An urgent pivot request listed only USD 2–8 per hour.[12] Live paid help also exists.[13] | Test A where the expected totals and deadline are known. Decline routine typing, opaque models and cases a cheaper quick fix solves |
| Editable meeting slides | A conference request listed AUD 250–750 for 15 slides, with 96 bids displayed.[14] Another asked for editable charts.[15] A supplier displays USD 16 for cleanup and USD 43 for redesign per slide, with varying deadlines.[16] | Test B on final content only. A fixed meeting gives a review date. Reject requirements for unproven experience or extensive creative work |
| WordPress support | A broad repair request showed 398 bidders and lacked a bounded fault.[31] | Defer. Reconsider a single reproducible issue with a safe test environment and funded scope |
| Shopify import or redirect review | An import request included implementation.[32] A blank imported field can erase an existing value under overwrite settings.[37] | A file audit alone can leave the job unfinished. Reconsider with buyer-run import, a backup and a funded file-only request |
| Contractor reminders | A platform already offers automated estimate follow-up on one plan.[10] | Defer setup. Reopen for a proven exception, spare crews, lawful access and reliable contribution records |
| Cloud and AI spend | A published SaaS problem included repeated API calls, yet the listing budget was INR 1,500–12,500.[33] An infrastructure review demanded production expertise.[34] | January test on one workload with an authorized specialist. The market can be real and the accessible fee tiny |
| Usage and invoices | Stripe processes events asynchronously.[38] An adjacent subscription repair request wanted experienced implementation at USD 15–25 per hour.[40] | Test with an integration partner. The request does not validate our precise reconciliation service or its price |

**Why this pair.** Both run on isolated files without production access. They test two distinct triggers: a wrong total and a booked meeting. Both face cheap rivals and built-in AI.[6] Failing the native-file check pauses that offer.

## Who is actually reachable

These are screened starting points, not a contact quota. Zero applications submitted. Recheck live status, country rules, portfolio needs, apply cost, and payout terms before acting. Count only qualified invited eligible paid work.

| Lead or surface | Contact route and limitation | Count for December |
|---|---|---|
| A · [Mighty Excel](https://www.mightyexcel.com/work-with-us) | Remote application address on its own page. Existing samples requested. Ask about paid overflow only if the requirements fit | No confirmed urgent job |
| A · [FreeUp](https://freeup.net/freelancer-jobs/excel-expert) | Apply before access to client jobs | No credit for a pending application |
| A · [Flexing It](https://www.flexingit.com/project/technology/a-leading-global-specialist-in-energy-management-and-automation/87ny1g5I) and [Excel role](https://yoailabs.com/roles/excel-expert-afterquery) | Six-month VBA work or advanced professional experience. Different buyer need | Reject as rapid file work |
| B · [The Client Voice](https://theclientvoice.com/about-us/work-with-the-client-voice/freelance-powerpoint-designer-vacancy) | Associate application requires demonstrated past work. Verify experience and location first | No verified current assignment |
| B · [Pixel Presentation](https://pixelpresentation.com/careers) and [OtherFolk](https://www.otherfolk.studio/join-us/freelance-senior-presentation-designers) | The first reported no openings. The second required UK residence | Exclude both |
| B · [Client presentation request](https://www.freelancer.com/projects/data-visualization/powerpoint-client-pitch-deck) | Check the project status in the marketplace. Only bid there if qualified. The displayed request requires earlier examples | Exclude a first withdrawal from December |
| January · [Stripe partners](https://stripe.com/in/partners), [ProsperOps](https://www.prosperops.com/become-a-partner) and [Jobber](https://www.getjobber.com/partners) | Identify billing integrators, managed service providers or authorized operators. Check each supplier’s own application rules | Partner programs and directories confer no buyer access by themselves |

Verified direct buyers with timely payout here: **`0`**. Next measurable output: one qualified conversation or documented channel failure.

## Can these tests reach a bigger budget?

- **Billing (J1).** m3ter reports Onfido found customers with zero invoices due to missing pricing.[44] Real problem, zero fee benchmark. Ask integrators for the independent account register and current control first.
- **Cost share (J2).** ProsperOps ties fees to cloud savings.[45] Valid precedent for discount management, not an assumed fee rate for J2. Measure incremental value past built-in tools.

Check [[01-Productivity/1-Strategy/My Strategy For Singularity/The June decision — What to build and sell#Can either test lead to millions?|required volume for both routes]].

## What supports the long view

- Sharp drops in inference price at one performance level[1] coexist with low reliability on long tasks.[2] Treat AGI dates as scenarios.
- Adoption measures disagree.[3] Support productivity gains[4] and occupational exposure[5] do not time mass displacement.
- FinOps survey ranks AI cost management high,[7] skewed toward large enterprises — not small SaaS founders.
- Native cloud tools bundle opportunities[8] and discounts.[9] Partner reviews also allocate costs by business unit.[30] Test incremental value only.

## How to verify a sale

Run [[01-Productivity/1-Strategy/My Strategy For Singularity/December offers#Can the money clear|the payment checklist]] before counting revenue:

- **Direct rails:** Skydo transfer speed[21], PayPal holds[22], Razorpay settlement schedule[23], Payoneer terms[24].
- **Marketplaces:** first withdrawals[25], approval holds[26], transfer cutoffs[27], clearing delays[28].
- **Compliance:** FTC commercial email guide.[29]

For every new claim, log date, buyer wording, currency, decision maker, funding, and settlement date. Bid averages are neither awards nor expected rates.

## Sources

- [1] [Stanford AI Index · inference prices](https://hai.stanford.edu/ai-index/2025-ai-index-report/research-and-development)
- [2] [METR · reliability and time horizons](https://metr.org/notes/2026-01-22-time-horizon-limitations)
- [3] [US Census Bureau · firm adoption](https://www.census.gov/library/working-papers/2026/adrm/CES-WP-26-25.html)
- [4] [Quarterly Journal of Economics · Generative AI at Work](https://academic.oup.com/qje/article/140/2/889/7990658?login=false)
- [5] [ILO · occupational exposure](https://www.ilo.org/publications/generative-ai-and-jobs-refined-global-index-occupational-exposure)
- [6] [Microsoft · editing in Office](https://support.microsoft.com/en-us/office/copilot-frontier/get-started-editing-with-copilot-in-office)
- [7] [FinOps Foundation · 2026 survey](https://data.finops.org/)
- [8] [AWS · Cost Optimization Hub](https://docs.aws.amazon.com/cost-management/latest/userguide/cost-optimization-hub.html)
- [9] [AWS · how savings estimates use discounts](https://docs.aws.amazon.com/cost-management/latest/userguide/coh-estimated-monthly-savings.html)
- [10] [ServiceTitan · automatic follow-up](https://help.servicetitan.com/release-hub/docs/recover-unsold-estimates-automatically-with-your-virtual-agent)
- [11] [Request · Excel formula repair](https://www.freelancer.com/projects/excel-macros/fix-excel-formula-errors-40871403)
- [12] [Request · urgent pivot repair](https://www.freelancer.com/projects/excel-macros/Urgent-Excel-Pivot-Formula-Fix)
- [13] [Geeker · Excel rates](https://geeker.co/expert-excel-projects)
- [14] [Request · conference deck](https://www.freelancer.com/projects/data-visualization/urgent-conference-powerpoint-deck-hours)
- [15] [Request · editable client charts](https://www.freelancer.com/projects/data-visualization/powerpoint-client-pitch-deck)
- [16] [24Slides · pricing](https://24slides.com/pricing)
- [17] [FreeUp · Excel application](https://freeup.net/freelancer-jobs/excel-expert)
- [18] [The Client Voice · associate requirements](https://theclientvoice.com/about-us/work-with-the-client-voice/freelance-powerpoint-designer-vacancy)
- [19] [OtherFolk · location restriction](https://www.otherfolk.studio/join-us/freelance-senior-presentation-designers)
- [20] [Pixel Presentation · open application](https://pixelpresentation.com/careers)
- [21] [Skydo · ACH and INR payout](https://www.skydo.com/blog/accept-ach-payments-v1)
- [22] [PayPal India · seller holds](https://www.paypal.com/in/cshelp/article/new-paypal-account-%E2%80%93-payments-on-hold-and-accessing-your-money-quicker-help848)
- [23] [Razorpay · international settlement](https://razorpay.com/blog/international-payment-settlement-explained)
- [24] [Payoneer India · withdrawal](https://www.payoneer.com/en-in/resources/how-to-use-payoneer/how-to-use-payoneer-guide)
- [25] [Freelancer · first withdrawal](https://www.freelancer.com/support/payments/15-day-delay-for-withdrawals?w=f)
- [26] [Upwork · approval and security](https://support.upwork.com/hc/en-us/articles/211063718-How-payments-for-milestones-and-fixed-price-contracts-work)
- [27] [Upwork · local bank withdrawal](https://support.upwork.com/hc/en-us/articles/211060578-What-are-the-fees-limits-and-timing-of-Direct-to-Local-Bank-payments)
- [28] [PeoplePerHour · clearing](https://support.peopleperhour.com/hc/en-us/articles/205218447-Withdrawing-Money)
- [29] [FTC · US commercial email](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business)
- [30] [AWS · partner evaluation](https://docs.aws.amazon.com/wellarchitected/latest/management-and-governance-guide/integrated-cloud-financial-management-partners.html)
- [31] [Request · WordPress issues](https://www.freelancer.com/projects/website-development/fix-wordpress-site-functionality-issues)
- [32] [Request · Shopify import](https://www.freelancer.com/projects/data-entry/shopify-bulk-product-import-40447897)
- [33] [Request · reducing repeated SaaS calls](https://www.freelancer.com/projects/saas/saas-cloud-cost-optimization-specialist)
- [34] [Request · architecture review](https://www.freelancer.com/projects/postgresql/aws-architect-needed-for-infrastructure)
- [35] [ProsperOps · MSP program](https://www.prosperops.com/become-a-partner)
- [36] [Jobber · partnership types](https://www.getjobber.com/partners)
- [37] [Shopify · overwrite rules](https://help.shopify.com/en/manual/products/import-export/import-products)
- [38] [Stripe · asynchronous usage processing](https://docs.stripe.com/billing/subscriptions/usage-based/recording-usage)
- [39] [Stripe · partner directory](https://stripe.com/in/partners)
- [40] [Request · subscription correction](https://www.my.freelancer.com/projects/stripe/fix-stripe-subscription-issues-quickly)
- [41] [Mighty Excel · remote applications](https://www.mightyexcel.com/work-with-us)
- [42] [Flexing It · India contract scope](https://www.flexingit.com/project/technology/a-leading-global-specialist-in-energy-management-and-automation/87ny1g5I)
- [43] [YO AI Labs · Excel role requirements](https://yoailabs.com/roles/excel-expert-afterquery)
- [44] [m3ter · Onfido billing case](https://www.m3ter.com/guides/a-guide-to-revenue-leakage)
- [45] [ProsperOps · how the savings share works](https://help.prosperops.com/how-does-prosperops-bill)
- [46] [Stripe · SaaS platform transaction recovery](https://stripe.com/blog/saas-platforms-are-surging-despite-the-saaspocalypse)
- [47] [World Bank · services value added definition](https://databank.worldbank.org/metadataglossary/africa-development-indicators/series/NV.SRV.TOTL.CN)
- [48] [Wix 2025 SEC filing · Note 3 (Base44 cash vs contingent)](https://www.sec.gov/Archives/edgar/data/1576789/000162828026015222/wix-20251231.htm)
- [49] [Bessemer · State of AI 2025 (25% vs 60% gross margin)](https://www.bvp.com/atlas/the-state-of-ai-2025)
- [50] [Pew Research · March 2025 AI summary link clicks (8% vs 15%)](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/)
- [51] [FRED · INR/USD annual average (`AEXINUS`, 2015–2025)](https://fred.stlouisfed.org/series/AEXINUS)
- [52] [RBI · EEFC FAQ](https://www.rbi.org.in/Scripts/FAQView.aspx?Id=21) and [Export Direction A.6](https://www.rbi.org.in/Scripts/BS_ViewMasterDirections.aspx?id=10395)
- [53] [RBI · LRS outbound remittance FAQ (`$250,000`/FY)](https://www.rbi.org.in/Scripts/FAQView.aspx?Id=115) and [Payment Systems Report 5.8 (`PA-CB` ₹25 lakh)](https://rbi.org.in/SCRIPTs/PublicationsView.aspx?id=23813)
- [54] Shopify Developer Docs · expiring offline access tokens and `[network_access]` `allowed_sources` Jan 1, 2027 enforcement (`shopify.dev`, observed Dec 20, 2026)
- [55] [Shopify Dev Community · Authentication & Access forum](https://community.shopify.dev/c/authentication-access/f-11) and [Shopify App Store](https://apps.shopify.com) (~26,820 active apps via `appstorepulse.com`, Nov 2026)
- [56] Stripe Terminal Docs · Mobile SDKs v1.x–v3.x Jan 2027 hard block (`docs.stripe.com`, `github.com/BreX900/mek-packages`, observed Dec 20, 2026)
- [57] Gorgias AI (`gorgias.com`) and Intercom Fin (`intercom.com`) resolution pricing (`$0.85–$1.00`) vs human LLM audit benchmarks (`reverbico.com`, `aivyuh.com`, observed Dec 20, 2026)
- [58] [Skydo pricing](https://www.skydo.com/pricing) for the example. Confirm current account terms and dates before relying on them.
- [59] Google Workspace / Gmail sender limits (`support.google.com`), [FTC CAN-SPAM guide](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business) (`$53,088`/email max), and UK ICO/PECR corporate-only rule (`ico.org.uk`, observed Dec 20, 2026)
- [60] Zoho Mail anti-spam cold-email prohibition (`zoho.com`, observed Dec 20, 2026)
- [61] Loom Free 25-video lifetime cap (`atlassian.com`, `loom.com`) vs free unlimited OBS Studio + YouTube Unlisted workflow (observed Dec 20, 2026)
- [62] Cloudflare Registrar `.com` (`$11.17`, `cloudflare.com`), Hetzner CX23 VPS (`$5.99/mo`, `hetzner.com`), MillionVerifier PAYG (`$39/10k`), Smartlead Base (`$39/$32`), and DGFT IEC `₹500` (`dgft.gov.in`, observed Dec 20, 2026)
- [63] [HN Who is hiring (Dec 2026)](https://news.ycombinator.com/item?id=50716606) (`395` comments) and [HN Seeking freelancer (Dec 2026)](https://news.ycombinator.com/item?id=50716611) (`20` seeking work, `0` buyers, verified via Algolia API Dec 20, 2026)
- [64] 2026 billing/FinOps M&A absorption wave (Metronome/Stripe, Orb/Adyen, m3ter/Salesforce, Leapfin/Airwallex, ProsperOps/Flexera, Portkey/Palo Alto, Helicone maintenance mode, LiteLLM PyPI attacks) and AI-insurance oracle buyers (`armilla.ai`, `munichre.com`, `aiuc.com`, observed Dec 20, 2026)
- [65] ServiceTitan Q4 FY26 earnings (`investors.servicetitan.com`, `$961.0M` FY26, Max agentic OS), Thrive Holdings (`$12B` val, `$15.3B` ADT), Apex Service Partners (`$3B+`), and Honor/Home Instead fees (observed Dec 20, 2026)
- [66] [KEC International Oct 2026 order release](https://www.kecrpg.com/press-release/orders/kec-wins-substantial-orders-of-rs.-2%2C872-crores-from-pgcil-24-10-26) (NWC `122d → 137d`), Jal Jeevan Mission `180–270+` day delays, UK AMP8 (`£104B`, NEC4 `28d`), and [US EPA WIFIA closed loans](https://www.epa.gov/wifia/wifia-closed-loans) (observed Dec 20, 2026)
- [67] Sierra AI (`sierra.ai`, `$400M+` ARR) and Chargeflow (`chargeflow.io`, `$49M` raised, `25%` recovery fee, observed Dec 20, 2026)
- [68] Skool pricing and retention benchmarks (`skool.com`, `15–20%` unoptimized M1 churn vs `2–5%` elite, observed Dec 20, 2026)
- [69] [Shopify ScriptTags deprecation changelog](https://shopify.dev/changelog/posts/online-store-script-tags-deprecation) and [storefront doc](https://shopify.dev/docs/apps/build/online-store/script-tag-deprecation/storefront) (Oct 1, 2026 write block, Mar 1, 2027 injection halt, no warning banner, observed live Dec 20, 2026)
- [70] [Meta WhatsApp pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) and [change billing currency API](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/change-billing-currency) (Dec 31, 2026 India INR cutoff, Jan 1, 2027 halt, HTTP 200 Dec 20, 2026)
- [71] [OpenAI API deprecations](https://developers.openai.com/api/docs/deprecations) (`gpt-4o`/`4.1` Jan 14, 2027), [Anthropic model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) (`claude-opus-4-5` Jan 22, 2027), and [Next.js support policy](https://nextjs.org/support-policy) (v15 EOL Jan 31, 2027, HTTP 200 Dec 20, 2026)
- [72] [Stripe Terminal SDK versioning](https://docs.stripe.com/terminal/references/sdk-versioning) (v1–v3 Jan 2027 hard block, HTTP 200 Dec 20, 2026) and [STL Sites live n8n/Make post](https://community.n8n.io/t/hiring-long-term-n8n-ai-voice-developer-for-a-us-home-services-agency-remote-freelance/336171)
- [73] [Shopify Dev Forum `#40479`](https://community.shopify.dev/t/custom-apps-installed-outside-the-owners-org-what-happens-to-existing-installs-on-jan-1-2027/40479) (`@Hanad-Shopify` no public API check) and [`#40505`](https://community.shopify.dev/t/deprecated-offline-access-tokens-issue-still-detected-after-multiple-fixes/40505) (`@Muhammed_Qasim` stuck Dec 9, 2026)
- [74] FMCSA `data.transportation.gov` live files (`az4n-8mr2` Dec 18, `kjg3-diqy` Dec 13, `p2mt-9ige` Dec 16, Motus rollout phishing warnings) and Sucuri (`$229/yr`) / MalCare (`$149–$299/yr`) / Wordfence Care (`$890/yr`) / GBP (`$297–$800`) price ceilings (observed Dec 20, 2026)
- [75] [Gmail Program Policies](https://support.google.com/mail/answer/16734397?hl=en) (updated Oct 20, 2026; no unsolicited commercial mail at any volume) and [Google Workspace Acceptable Use Policy](https://workspace.google.com/terms/use_policy/) (no unsolicited mass email)
- [76] [WhatsApp Business Messaging Policy](https://business.whatsapp.com/policy) (updated Sept 23, 2026; contact only with a saved number and opt-in; enforcement can block or disable the account)
- [77] [TRAI TCCCPR 2018 consolidated](https://www.trai.gov.in/node/3199) and [TCCCPR Third Amendment 2026](https://www.trai.gov.in/sites/default/files/2026-09/Regulation_18092026.pdf) (Sept 18, 2026; no B2B exemption; unregistered senders and UTMs breach Reg 3(2) and 32; adds AI detection and staged enforcement)
- [78] [HubSpot changelog · sunsetting Design Manager serverless functions and older Node.js runtimes](https://developers.hubspot.com/changelog/sunsetting-design-manager-serverless-functions-and-older-node.js-runtimes-for-custom-code-actions), [migration guide](https://developers.hubspot.com/docs/cms/reference/serverless-functions/migrate-design-manager-serverless-to-projects), and [developer platform versioning](https://developers.hubspot.com/docs/developer-tooling/platform/versioning) (Nov 3 and Nov 17, 2026 blocks; Feb 1, 2027 stop for `/_hcms/api/`; Content Hub Enterprise; no auto-migration; `2026.03` and `2026.09` run Node.js 24; `2025.1` sunset; `2025.2` has no serverless support; `hs project migrate`)
- [79] [Shopify ScriptTag deprecation changelog](https://shopify.dev/changelog/posts/online-store-script-tags-deprecation), [storefront deprecation doc](https://shopify.dev/docs/apps/build/online-store/script-tag-deprecation/storefront), and [`scriptTags` GraphQL query](https://shopify.dev/docs/api/admin-graphql/latest/queries/scriptTags) (creation and update stopped Oct 1, 2026; injection stops Mar 1, 2027; query returns only tags created by the requesting app)
- [80] [Quantdesk · Shopify app-vendor pricing](https://quantdeskhq.com/shopify/app-vendors/) (expiring tokens `$600–$1,200`; ScriptTag to app embed `$1,500–$3,000`; IP allowlist `$400–$900`), [Hamza Ahmad Aslam · ScriptTag migration](https://hamzaahmadaslam.com/services/shopify-script-tag-migration) (`$39` audit, `$79` audit and cleanup, `$129` migration support), and [Arm Logic · ScriptTag migration](https://www.arm-logic.com/services/shopify-script-tag-migration) (`$290–$390`)
- [81] [Meta WhatsApp pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) and [change billing currency API](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/change-billing-currency) (Dec 31, 2026 India INR cutoff; Jan 1, 2027 stop for non-INR accounts; Currency Migration API)
- [82] [Zoho · WhatsApp INR migration required actions for pending accounts](https://help.zoho.com/portal/en/community/topic/whatsapp-inr-migration-required-actions-for-pending-accounts) (Zoho handles migration for its accounts)
- [83] [Supabase API keys](https://supabase.com/docs/guides/getting-started/api-keys) and [migrating to publishable and secret API keys](https://supabase.com/docs/guides/getting-started/migrating-to-new-api-keys) (`sb_publishable_...` and `sb_secret_...` keys; `sb_secret_` bypasses RLS and must never enter a browser bundle; legacy `anon` and `service_role` JWTs deprecated starting early 2027)
- [84] [Skydo pricing](https://www.skydo.com/pricing), [Skydo terms](https://www.skydo.com/terms-of-use), and [Skydo sign-up guide](https://www.skydo.com/blog/how-to-sign-up-on-skydo) (`$22.42` on up to `$2,000`; `$34.22` on `$2,001–$10,000`; credit T+1 to T+3 business days after screening; activation 5–15 minutes with manual review possible)
- [85] [Infinity pricing FAQ](https://www.infinityapp.in/faqs/articles/how-infinity-pricing-works) and [Infinity account setup](https://www.infinityapp.in/faqs/articles/how-to-create-your-infinity-account) (0.5% GST-inclusive fee; activation about 1 business day; credit within 24h)
- [86] [BriskPe](https://briskpe.com/) and [BriskPe virtual account setup](https://www.briskpe.com/how-to-create-an-international-virtual-account-in-just-5-mins/) (`$16`/`$25` plus 18% GST; KYC under 5 minutes; T+1 bank credit)
- [87] [Wise Business India setup](https://wise.com/in/blog/how-to-open-wise-business-account) and [Wise India receiving payments help](https://wise.com/help/articles/71lNXW0Ls3gEFhUH8PtodV/receiving-payments-for-indian-businesses) (activation 2–10 working days; 0–3 working days local or 2–6 working days SWIFT; eFIRC within 3 working days)
- [88] [Razorpay MoneySaver international bank transfer](https://razorpay.com/docs/payments/international-payments/international-bank-transfer), [Razorpay setup](https://razorpay.com/docs/payments/set-up), and [Razorpay payments FAQ](https://razorpay.com/docs/payments/faqs) (1% plus 18% GST; flat `₹1,000` plus GST below `₹1L`; T+1 from capture or invoice upload; non-CKYC KYC 3–4 business days)
- [89] [PayPal India business fees](https://www.paypal.com/in/business/paypal-business-fees), [PayPal India KYC](https://zettleintegrations.paypal.com/in/webapps/mpp/know-your-customer), and [PayPal India receiving payments help](https://pep.paypal.com/in/cshelp/article/how-do-i-receive-payments-through-paypal-help667) (about 4.4% plus `$0.30` plus 3% conversion; KYC 2–3 days; up to 5 business days to bank)
- [90] [RBI holiday matrix · December 2026](https://www.rbi.org.in/Scripts/HolidayMatrixDisplay.aspx?drMonth=12&drRegionalOffice=0&drYear=2026), [NPCI IMPS](https://www.npci.org.in/product/imps) (24×7; `₹5L` per transaction), and [RBI NEFT FAQ](https://www.rbi.org.in/commonman/Upload/English/FAQs/PDFs/FAQNEFT20112026.pdf) (24×7×365 in half-hour batches; no RBI limit)
- [91] [Upwork fixed-price and milestone payments](https://support.upwork.com/hc/en-us/articles/211063718-How-payments-for-milestones-and-fixed-price-contracts-work), [Upwork faster payouts](https://support.upwork.com/hc/en-us/articles/360047676133-How-to-get-faster-payouts-on-Upwork), [Upwork how to get paid](https://support.upwork.com/hc/en-us/articles/211060918-How-to-get-paid-on-Upwork), and [Upwork Connects](https://support.upwork.com/hc/en-us/articles/211062898-About-Connects-costs-uses-balances-and-expiration) (14-day client review plus 5-day hold for fixed-price; hourly release 10 days after the billing period; Connects `$0.15`)
- [92] [Fiverr earnings](https://help.fiverr.com/hc/en-us/articles/9234443621137-Your-earnings-page), [Fiverr 14-day clearance](https://help.fiverr.com/hc/en-us/articles/360049982453-Tipping-your-freelancer), and [Fiverr withdrawals and payout methods](https://help.fiverr.com/hc/en-us/articles/360010530058-Withdrawing-your-earnings-managing-payout-methods) (standard 14-day safety clearance; sellers keep 80%; withdrawal minimums and fees vary by method)
- [93] [Contra fees overview](https://help.contra.com/en/articles/9322934-fees-overview) and [Contra payouts](https://help.contra.com/en/articles/10008642-payouts) (4-day safety clearance; ACH 3–5 business days; SEPA 7–10; free plan charges `$15` on `$1–$499` and `$29` on `$500+`; India payout `$1.25` plus 0.40% FX)
- [94] [eGig home](https://www.egig.in/), [eGig terms](https://www.egig.in/terms), and [eGig projects](https://www.egig.in/projects) (0% commission; direct payment; no escrow or payment guarantee; thin visible order-sync demand)
