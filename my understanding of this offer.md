---
title: My Understanding of This Offer — Boutique Shopify Agency 72h White-Label Rescue
type: offer-understanding-guide
status: reference
offer: Primary Offer (Boutique Shopify Agency 72h White-Label Rescue)
tags:
  - business/history
  - business/primary-offer
  - business/overview
updated: 2026-12-11
---

# My Understanding of This Offer — Boutique Shopify Agency `72h` White-Label Rescue

**Hubs:** [[04-Business/1-Current-Business/Previous decisions#Shopify agency|Primary Offer Home]] · [[04-Business/1-Current-Business/Previous decisions#Shopify agency|Week 1 Strategy Hub]] · [[04-Business/1-Current-Business/Previous decisions#Old campaigns|3–7 Days Fast Cash Plan]]

> [!abstract] One-Sentence Summary
> We act as a behind-the-scenes specialist engineer for small Western Shopify agencies (`5–30` people). In `72` hours, we fix broken ad tracking and March 1, 2027 Shopify script cutoffs across `2–5` of their client stores on a safe staging copy for `$3,000–$6,000` wholesale, so they bill their clients `$6,000–$20,000` retail without pulling senior developers off holiday launches.

---

## 1. The Big Picture (How This Business Actually Works)

Most beginners try to sell `$2,500` tracking fixes to individual store owners one by one. That path is slow because each founder has to learn the problem from scratch and trust a cold stranger.

Instead, we sell **wholesale and white-label** to boutique Shopify agencies:
- **White-label** means we work quietly behind the agency's brand. We never contact their end-clients and we never put our name on any file or line of code.
- **Wholesale** means the agency pays us `$1,200–$1,500` per store in a `2–5` store batch, then bills each client `$3,000–$4,500` retail and keeps `55%–70%` gross profit.
- **Proof-first** means we never ask for trust blindly. Before sending email `#1`, our free Python scanner checks real live client stores listed on the agency's own `/work` page and finds exact broken tag IDs and ticking March 1 scripts.

```mermaid
flowchart LR
    A["1. Source 5-30 FTE Western Agencies"] --> B["2. Scan 5-8 /work Client Stores"]
    B --> C["3. Send Plain-Text Proof Pitch (Zero Links)"]
    C --> D["4. Host Unlisted HTML Audit on Reply"]
    D --> E["5. Close 50/50 Email SOW ($3K-$6K)"]
    E --> F["6. Fix on Staging Theme + Staged GTM"]
    F --> G["7. Deliver Unbranded QA PDFs + Collect Final 50%"]
    G --> H["8. Attach Free Roster Scan -> Upsell $10K-$16.5K"]
```

- **Go Deeper:** [[04-Business/1-Current-Business/Previous decisions#Shopify agency|Primary Offer Home]]

---

## 2. Who Buys, Real Market Size & Buyer Psychology

We target **`5–30` person Shopify and Shopify Plus service agencies** in the **United States, United Kingdom, Canada, and Australia**.

### Verified Market Size (`Dec 9, 2026` Full Directory Census)

Do not use the old `850–1,400` estimate. A full December 9, 2026 census of Shopify's relaunched Partner Directory gave the real numbers:

| Market Layer (`US / UK / CA / AU` Unless Global) | Verified Count | What It Means for Us |
|---|---:|---|
| **Global Public Partner Directory (`Select+`)** | **`4,239`** | `2,848` Select (`67%`), `1,065` Plus (`25%`), `185` Premier (`4%`), `145` Platinum (`3%`). |
| **Tiered Directory Agencies in `US/UK/CA/AU`** | **`1,818`** (`42.9%`) | US `1,014`, UK `373`, AU `220`, CA `211`. India is `#2` globally (`436`, `87%` Select). |
| **Active Western `5–30` FTE Dev/Tracking Tiered ICP** | **`~440 – 710`** | After removing `<5` solos, `50+` enterprise firms, `9%` with `0` active projects, offshore LLC shells, and pure branding shops. |
| **Immediately `/work`-Scannable & Qualified Tiered ICP** | **`~185 – 450`** | Agencies with `>=3` reachable live Shopify URLs that pass our scanner defect gate. |
| **Non-Tiered Western `5–30` FTE Shopify Shops** | **`~1,200 – 2,500`** | Real Shopify dev, CRO, and DTC paid-media shops on Clutch/LinkedIn outside the directory. |
| **Combined Addressable Western Boutique Pool** | **`~1,650 – 3,200`** | Plenty for Week 1 (`1` close) and December (`3–4` closes), but finite in Months `2–3`. |

### Why Agency Owners Care (Their Money Math)

- Boutique agencies bill **`$150–$250+/hr`** for senior architects, manage **`10–35` active client stores**, earn only **`~13%` average net profit**, and suffer **`40%+` annual client churn** when technical delivery slips.
- Pulling a `$200/hr` senior developer for `15–25` hours to clean `3` stores costs `$3,000–$5,000` in lost billable work right before Christmas PTO. Paying us `$4,000` for `3` stores turns an internal headache into `$5,000–$8,000` of clean agency profit.
- **Three buyers inside an agency:** The **Founder / Managing Partner** signs the check to protect retainers and margin. The **CTO / Head of Engineering** checks our technical honesty and staging safety. The **Account Director** wants clean white-label QA receipts to calm clients.
- **Who we skip immediately:** Germany (`DE`) and Austria (`AT`) due to strict cold-email laws, `50+` FTE enterprise agencies (slow procurement), offshore dev shops using a US/UK sales office (they are competitors, not buyers), `<5` solos, and pure branding studios.

- **Go Deeper:** [[04-Business/1-Current-Business/Previous decisions#Shopify agency|01 — Target Market, ICP Size and Buyer Psychology]]

---

## 3. What Is Actually Broken on Shopify Right Now

Four real technical and calendar problems hit agency portfolios at the same time in December 2026:

### Problem 1: Tag Collisions (`Web Pixels` vs. `GTM`) — The "Two Cash Registers" Bug
- **Plain English:** Shopify forced stores onto its new sandboxed tracking system (**Web Pixels** / `Customer events`). Many stores turned on the new Shopify channels (**Facebook & Instagram**, **Google & YouTube**) while leaving old **Google Tag Manager (`GTM`)** tags running at the same time.
- **Analogy:** Imagine two cash registers ringing up the exact same `$100` sale. The store thinks it made `$200`. When Meta Advantage+ and Google PMax see fake double conversions after a record **`$18.1B` BFCM 2026** (`94M+` shoppers, `$6.8M/min` peak), the ad algorithms bid aggressively on false signals through the December 20 shipping cutoff.

### Problem 2: Dead `UA-` Tags & Leftover `theme.liquid` Clutter
- **Plain English:** Google shut down Universal Analytics (`UA-` / `analytics.js`), yet many Shopify themes and GTM containers still fire dead `UA-` requests plus hardcoded `<script>`, `fbq(`, and `gtag(` code left in `theme.liquid` and `snippets/`.
- **Analogy:** Unplugged appliances and old extension cords still cluttering the breaker box, slowing pages and colliding with newer tracking.

### Problem 3: Broken Meta CAPI Deduplication (`event_id`) & Weak `EMQ`
- **Plain English:** Modern Shopify stores send each Meta event twice on purpose: once from the shopper's browser (`Meta Pixel`) and once from the server (`Conversions API` / `CAPI`). Meta avoids double-counting only when both copies carry the **exact same case-sensitive `event_name`** and **identical `event_id`** within **`48` hours**.
- **Analogy:** Think of matching numbered coat-check tickets. If the browser sends ticket `#8841` and the server sends no ticket number (or a different one), Meta counts two coats instead of one.
- **Event Match Quality (`EMQ`):** Meta grades server match strength from `1` to `10` (minimum floor `6.0`). Shopify's native Facebook & Instagram channel (`Maximum` setting) realistically hits **`6.5–7.8/10`** on `Purchase` (`4.5–6.0` on `AddToCart`, `3.5–5.0` on `PageView`). Pushing past `8.5+` normally requires server-side GTM (`Stape`).

### Problem 4: The Hard March 1, 2027 `asyncLoad` ScriptTag Shutdown
- **Plain English:** Older Shopify apps injected storefront JavaScript using **ScriptTags**, which Shopify loads in a single `asyncLoad` URL list inside `{{ content_for_header }}`.
  - On **October 1, 2026**, Shopify blocked `scriptTagCreate` and `scriptTagUpdate` across all API versions.
  - On **March 1, 2027**, Shopify permanently stops injecting all `asyncLoad` ScriptTags on online storefronts — silently, with zero admin warning banner. Reviews, popups, loyalty widgets, upsells, and legacy trackers stop working overnight.
- **Why Vendors Cannot Fix This Alone (Key Technical Edge):** Shopify's security model **forbids third-party apps from auto-enabling `App Embed Blocks` via API**. Even when a SaaS vendor ships a modern Theme App Extension, a human engineer must manually open the Theme Editor on each store's theme, toggle the App Embed ON, and test storefront parity.
- **App-Uninstall vs. Leftover Code:** When a merchant uninstalls an app, Shopify automatically deletes its `asyncLoad` ScriptTags. Two different mess layers remain: (1) **still-installed unused apps** still injecting `asyncLoad` scripts until uninstalled, and (2) **hardcoded Liquid snippets** in `theme.liquid` left behind by previously uninstalled apps.
- **Why Our Passive Scanner Beats Shopify's Admin API:** Shopify's GraphQL `scriptTags` query and `scriptTagDelete` mutation are strictly **app-scoped** (one app cannot list another app's ScriptTags). Because `asyncLoad` sits in public storefront HTML, our Python scanner inspects `3–5` client stores in `30` seconds with zero logins.

### Calendar Multiplier: Jan 1, 2027 Partner Tier Reset & Nov 9 Directory Relaunch
- On **January 1, 2027**, Shopify retires Select, Plus, and Premier for **Attributed GMV + Attributed Shops** tiers (`Silver $25K/1` over `1` yr, and `Gold $5M/5`, `Platinum $50M/20`, `Diamond $500M/25` over `4` yrs).
- **Honest nuance:** Attributed Shops count stores the agency launched or transferred for revenue share, not ordinary third-party retainers. Churn still hurts because losing launched clients slows future `4`-year GMV, and Shopify's **Nov 9, 2026** Directory relaunch removed star reviews and replaced them with Shopify-tracked active project counts and verified client links.

### Live Proof From Real Stores (`Dec 9, 2026` Probes)
- Across `8` reachable DTC stores, **`75%`** had active `asyncLoad`, **`37.5%`** had dead `UA-`, and **`25%`** had GA4 collisions.
- Across `12` real client domains harvested from actual boutique agency `/work` pages (`DigitlHaus`, `Eleven`, `By Association Only`, `Exhibea`), `25%` hit `HTTP 403` WAF blocks and `17%` were non-Shopify. Among the `7` reachable Shopify stores, **`100%` (`7/7`)** carried `1–13` active `asyncLoad` scripts and **`28.6%` (`2/7`)** had exact GA4 collisions, with **`0`** shared-CDN false positives.

- **Go Deeper:** [[04-Business/1-Current-Business/Previous decisions#Shopify agency|02 — Bleeding-Neck Problem and Empirical Verification]]

---

## 4. Why Agencies Buy From Us Instead of Competitors

Agencies know six alternatives. Here is the honest comparison (`Dec 9, 2026` live-verified pricing):

| Alternative | Real `2026` Cost | Honest Weakness vs. Our `72h` Rescue |
|---|---|---|
| **Elevar** | `$225–$1,250/mo` (`$0.10–$0.50` overages) | Recurring `$8.1K–$39K+/yr` rent across `3–5` stores. Does not clean legacy Liquid or third-party `asyncLoad` UI widgets. |
| **Analyzify** | `$145–$575/mo` (`$1,305+/yr` annual) + `$1,490–$2,790` sGTM | No longer `$749` one-time. Recurring SaaS cost every year and skips non-Analyzify `asyncLoad` widgets. |
| **Stape (`sGTM`)** | `$0–$200/mo` | Pure server hosting pipe, not a white-label engineer. Complementary to us. |
| **Littledata / Blotout / Triple Whale** | Littledata `$159–$990/mo`, Blotout `$30–$500/mo`, TW custom GMV `12`-mo | Pipes or dashboards only. Stacking a dashboard on top of colliding GTM and Web Pixels still feeds corrupted data. |
| **Upwork / Fiverr** | `$200–$600` cheap · `$600–$1,500+/store` senior | Cheap gigs edit live themes with zero rollback JSON and break checkout. Vetted seniors cost the same without a `72h` batch SLA. |
| **India White-Label (`E2M`, `Uplers`, `Mavlers`)** | `E2M` `$799–$3,999/mo` month-to-month, `Uplers` `$2.5K–$5K+/mo` FTE | Built for ongoing generalist monthly hour-buckets or staffing, requiring scoping and management. We ship a focused `72h` specialist sprint with zero monthly retainer. |

**Why this offer beat `122` other offers in our Dec 6 tournament:** Unlike SaaS/cloud migrations that have `$0` native migrators, federal tax laws (`IRC §7216`), or zero public proof, Shopify has no auto-migrator, agencies publish client URLs openly on `/work`, and our scanner is already built and live at `$0` cost.

- **Go Deeper:** [[04-Business/1-Current-Business/Previous decisions#Shopify agency|03 — Competitor Landscape and Why Other 122 Offers Lost]]

---

## 5. Offer Structure, Monotonic Pricing & Guarantees

Every larger batch lowers the per-store wholesale price cleanly:

| Batch Tier | Wholesale Price | Per Store | Solo Hours | Agency Retail (`2.5x–3x`) | Delivery Window |
|---|---:|---:|---:|---:|---|
| **`1`-Store Express (Hard Floor)** | **`$2,000`** | `$2,000` | `4–6h` | `$3,500–$5,000` | `24–48h` |
| **`2`-Store Starter Pilot** | **`$3,000`** | `$1,500` | `8–12h` | `$6,000–$8,000` | `48–72h` |
| **`3`-Store Core Batch (Primary Pitch)** | **`$4,000`** | `$1,333` | `12–18h` | `$9,000–$12,000` | `72h` |
| **`4`-Store Portfolio Batch** | **`$5,000`** | `$1,250` | `15–20h` | `$12,000–$16,000` | `96–120h` |
| **`5`-Store Portfolio Batch** | **`$6,000`** | `$1,200` | `18–24h` | `$15,000–$20,000` | `96–120h` |
| **Feb 15 Rush Pricing (`1.5x`)** | **`$4.5K / $6K / $9K`** | `$1,800–$2,250` | `8–24h` | `$10K–$30K` | `48–120h` |

### What Every Store Gets (`6` Deliverables) & Risk Reversal
1. **Pre-Edit Rollback Vault:** Exported live GTM `.json` backup + duplicated unpublished staging theme + staged GTM workspace.
2. **Tag-Collision Surgery:** One clean master stack across Meta, GA4 (`G-`), and Google Ads (`AW-`), with strictly one Primary Purchase action in Google Ads.
3. **Dead `UA-` & Leftover Liquid Purge:** Pause dead `UA-` tags in staged GTM and strip hardcoded `<script>` clutter from staging `theme.liquid`.
4. **Meta CAPI `event_id` & EMQ Audit:** Live `Deduplicated` proof in Meta `Test Events` plus parameter gap report (`em`, `fbc`, `ph`, `fbp`, `external_id`).
5. **March 1 `asyncLoad` Remediation:** Full script inventory, vendor `App Embed Blocks` toggled on and tested on staging, list of unused apps for uninstall, and app-scoped GraphQL `scriptTagDelete` for custom agency apps.
6. **Unbranded White-Label QA Receipt PDF:** Before/after screenshots and staging preview URL ready for the agency to forward under its own brand.

### Three Guarantees & Three Hard Rules
- **Guarantees:** (1) Zero production risk (all edits stay on staging theme + staged GTM workspace), (2) `50/50` proof gate (agency holds the final `50%` until seeing live QA screenshots), and (3) `30`-day regression warranty.
- **Hard Rules:** Never go below the **`$2,000`** floor, never accept **`$300–$500` paid tests**, and never accept **Net-15 or Net-30** terms. Never claim we rewrite third-party SaaS apps like Awin or Recharge from scratch.

- **Go Deeper:** [[04-Business/1-Current-Business/Previous decisions#Shopify agency|04 — Grand Slam Offer, Value Stack, Pricing and Guarantee]]

---

## 6. How We Find, Pitch & Close Agencies (`$0` Async Stack)

Everything runs asynchronously on your laptop at **`$0` upfront spend** (zero cold calls) until Deal `#1` clears the bank.

1. **Source & Filter (`$0`):** Filter `5–30` FTE US/UK/CA/AU agencies in the **Shopify Partner Directory** (profiles show Shopify-estimated team size, active projects, and `21%` verified clients) plus Google job-board dorks (`Ashby`/`Greenhouse` open Shopify Dev roles prove funded overflow). Later in December, expand into `31–50` FTE agencies and non-tiered **Clutch/LinkedIn** shops.
2. **Harvest & Scan:** Copy **`5–8` client URLs** per agency from `/work` (absorbs `~25%` `HTTP 403` WAF blocks and non-Shopify sites) and run `shopify_tag_collision_scanner.py --agency-mode` plus `shopify_asyncload_scanner.py` (each in a unique `--out` folder). Note that the `asyncLoad` scanner deduplicates repeated URLs while the collision scanner counts raw entries (`1–2` URL difference).
3. **Mandatory `2`-Min DevTools Spot-Check:** Static GTM files include paused tags. Always open `1` flagged store per agency in Chrome Incognito (`F12 -> Network -> Preserve log`) to make sure that hits fire live before emailing.
4. **Verify Emails (`<2%` Bounces):** Find Founders/CTOs via Google `site:linkedin.com/in` X-ray. Check `firstname@agency.com` in **Reoon Free** (`100` signup + `20/day`) first, then **Prospeo Free** (`100/mo` web UI) or **Snov.io Free** (`50/mo`). Email Reoon `valid/safe` freely, and `catch_all` ONLY when Prospeo matches the exact founder.
5. **Respect Strict Free-Tier Channel Caps:**
   - **Gmail (`<=15/day`):** Pure plain text, zero links, zero attachments, zero open-tracking pixels in Touch `#1`, pre-scheduled Day `2` bump via Gmail Schedule Send.
   - **LinkedIn (`15–20` blank connects/day):** LinkedIn Free caps personalized notes at `3–5/month` (`200` chars). Send blank requests, then send the pitch DM after acceptance.
   - **X (`<=5` cold DM requests/day):** X Free caps non-follower DM requests at `7` per rolling `24` hours. Pair open DMs with `1`-line public replies that never expose client store names.
6. **Host Proof & Close in `<24h`:** When a buyer replies `"yes"`, copy their HTML audit into `C:\Temp\cf_audits\` (never erase active files because Direct Upload replaces the folder) and deploy to your dedicated **`private-audits` Cloudflare Pages** project (protected by both HTML `<meta name="robots" content="noindex, nofollow">` and ASCII `_headers`). Never host private audits on GitHub Pages Free (public repos). If a buyer asks for a call or stalls, send a `90`-second **OBS Studio (`1080p` + RNNoise) + YouTube Unlisted** video first. Handle CTO objections factually and close via plain-text email SOW + `50%` payment link.

- **Go Deeper:** [[04-Business/1-Current-Business/Previous decisions#Shopify agency|05 — Sourcing & Scanner SOP]] · [[04-Business/1-Current-Business/Previous decisions#Shopify agency|06 — Outreach Scripts]] · [[04-Business/1-Current-Business/Previous decisions#Shopify agency|07 — Objection Handling]] · [[04-Business/1-Current-Business/Previous decisions#Shopify agency|Week 1 Task Checklist]]

---

## 7. How We Deliver Safely Without Touching Live Checkout

> [!warning] The Two-Stage Practice Rule
> Duplicating a Shopify theme does NOT protect live Google Tag Manager. If you publish GTM early, it changes the live store immediately. Always use **both** a duplicated unpublished **Shopify Staging Theme** AND a named unpublished **GTM Workspace (`WL-Rescue-Staging-YYYY-MM-DD`)**. Think of it like rehearsing a play on a separate stage and opening the curtain only after the director approves and pays the final `50%`.

1. **Least-Privilege Access Only:** Request a 4-digit Shopify Partner Collaborator code scoped ONLY to `Online Store > Themes`, `Settings > Customer events`, and targeted `Apps` (zero Payouts, Orders, Billing, or Customer PII), plus GTM `Edit`/`Publish` and Read-Only access to GA4, Meta Events Manager, and Google Ads.
2. **Rollback Vault First:** Duplicate each live theme, export each live GTM `.json` container backup, open the staged GTM workspace, and capture baseline DevTools screenshots before touching one line.
3. **Clean One Master Stack:** Prefer **App-Led** (official Shopify Facebook & Instagram + Google & YouTube channels) and pause duplicate GTM tags. When debugging a custom **Shopify Web Pixel** (`analytics.subscribe()`), remember it runs inside an isolated glass box (sandbox): **GTM Preview and Google Tag Assistant are blind inside that sandbox**, `window.dataLayer` is hidden from the main console, and DOM triggers fail. Verify sandboxed pixels using **Shopify Pixel Helper**, Chrome DevTools `Network` (`collect?v=2`, `facebook.com/tr`), `GA4 DebugView`, and `Meta Test Events`.
4. **Fix Meta CAPI, Google Ads & `asyncLoad`:** Verify Meta `Deduplicated` status (`48h` window, realistic native `Purchase` EMQ `6.5–7.8/10`), lock `1` Primary Purchase action in Google Ads, preserve existing Shopify Customer Privacy API / Consent Mode v2 settings, toggle active vendor `App Embed Blocks` ON inside the staging theme, list unused apps for agency uninstall, strip leftover Liquid from staging `theme.liquid`, and run app-scoped GraphQL `scriptTagDelete` for authorized custom agency apps.
5. **Pass All `7` Binary QA Gates & Hand Over:** Confirm single-hit GA4, `Deduplicated` Meta (with temporary `test_event_code` removed), `0` `UA-` requests, clean Google Ads, intact Consent Mode v2, clean staging storefront, and untouched production. Export unbranded PDF QA receipts (`Chrome Print -> Save as PDF`), attach Rollback Vault `.zip` + a free `10–15` store **Bonus Roster Scan** CSV, collect the final `50%`, and confirm access revocation after live publish.

- **Go Deeper:** [[04-Business/1-Current-Business/Previous decisions#Shopify agency|09 — 72-Hour Delivery Runbook and Staging QA Checklist]]

---

## 8. Contracts, Payment Rails & India Export Compliance

### Binding Email SOW (Zero Multi-Day DocuSign Delays)
- Under **India's IT Act Section `10A`** and the **US ESIGN Act**, an email reply of `"Approved"` is legally binding when the email contains complete terms with zero `"TBD"` blanks and zero `"subject to formal contract"` phrasing.
- **Core protections inside our `1`-page SOW:** Explicit **access-delay clock pause** (clock starts only after deposit AND access), `5`-business-day deemed acceptance, IP transfers strictly upon full payment, `30`-day regression warranty, Data Controller split (zero raw PII downloaded, Consent Mode v2 preserved), `24`-month end-client non-solicitation, white-label NDA, and `1x` fee liability cap.

### Payment Rails & Export Law (`Dec 9, 2026` Verified)
- **Skydo Virtual US Bank (ACH):** `$22.42` (`<=$2K`), `$34.22` (`$2K–$10K`), `0.354%` (`>$10K`) incl. `18%` GST, `0%` FX markup, instant free `e-FIRA`.
- **BriskPe (ACH & Card Link):** `$18.88` (`<=$2K`) / `$29.50` (`$2K–$10K`) ACH (`0%` FX), OR **`3.245%` International Card Link** (`2.75% + 18%` GST), free `e-FIRA` within `24h`. Both hold RBI PA-CB authorization.
- **Friday Cutoff Rule:** Send **Skydo/BriskPe ACH** before **`Fri 12:00 ET` (`22:30 IST`)**. After `Fri 22:30 IST`, send **BriskPe Card Link ONLY** to avoid weekend ACH delays. Keep parallel deals `<=40%` per rail.
- **India Tax & FEMA Compliance:**
  - Tag every invoice with RBI Purpose Code **`P0802`** (*Software consultancy/implementation*) and **SAC `998313`/`998314`**.
  - Under RBI's **October 1, 2026 FEMA Export/Import Regulations** (`Notification No. FEMA 23(R)/(8)/2026-RB`), foreign-currency export proceeds must be realized within **`9` months** from invoice date (`12` months applies only to INR-invoiced exports and GST zero-rating).
  - Under **Notification No. 10/2017-Integrated Tax**, GST registration is optional below **`₹20 Lakh`** aggregate turnover — which at December 2026 `₹92.40–₹92.85/USD` equals **`~$21,500–$21,650`** (right at December's `$21.5K` gross target). Register GSTIN and file **Form GST RFD-11 (LUT)** before crossing `₹20 Lakh` to bill at **`0%` zero-rated IGST**.
  - Archive **`Export Invoice PDF` + `Signed Email SOW PDF` + `e-FIRA PDF`** together for **`6` years**.

- **Go Deeper:** [[04-Business/1-Current-Business/Previous decisions#Shopify agency|08 — SOW, NDA & Legal Guardrails]] · [[04-Business/1-Current-Business/Previous decisions#Cash and compliance|Payment Rails & Export Compliance]]

---

## 9. Funnel Math, Safety Nets & `6`-Month Scale Bridge

### Realistic Cold Funnel (`2026` Verified Benchmarks)
- Broad cold email averages `2%–3.4%`, while tightly targeted proof-first outreach achieves **`4.5%–6.0%` warm replies** (`5%–8%` total, with `40%–42%` coming from `T2–T4` follow-ups).
- Across a `5`-day `$0` sprint (`60–75` Gmail + `20–35` post-accept LinkedIn DMs + `10–20` X touches = **`90–130` delivered pitches**), expect **`5–8` warm replies -> `3–5` hosted audits -> `2–3` SOWs -> `1` paid deal (`$3,000–$4,000`)**.

### Two Built-In Safety Nets
1. **Same-Scanner Direct DTC Overflow (`20%` of Outreach):** Whenever our scanner catches a founder-led `$1M–$8M` DTC store (`15–50` active ads) with live collisions, pitch the founder directly at **`$2,500–$3,000` flat** (`48h`, `$2,000` floor) using the exact same scanner and zero extra tooling.
2. **Binary `60`-Pitch Pivot Gate (`L5-01` Backup):** Count **delivered pitch messages only** (never count blank LinkedIn requests). If you get **`<2` warm replies AND `0` audit requests after `>=60` delivered pitches**, stop Shopify outreach and pivot immediately to **Barbell Slot `#2` (`L5-01` Industrial Distributor Jan 1 OEM Catalog-to-PIM Sprint, `$3,500` pilot)**.

### From Deal `#1` (`$3K`) to `$508,916` Net Cash (`Dec -> Jun 7, 2027`)
- **Cash Gate:** Stay strictly `$0` upfront until Deal `#1` clears the bank, then fund Stage 1 infrastructure (`$641` outreach infra with `10` Zapmail boxes warming for January, laptop powerbank, CA tax review, IEC, free Udyam).
- **Why We Expand Beyond Tiered Agencies in Jan–Feb:** Because the Western boutique agency universe is finite (`~1,650–3,200` total), hitting **Dec `$21.5K` -> Jan `$55K` -> Feb `$110K`** (`1.5x` rush pricing Feb 15) relies on **three levers**:
  1. Upselling closed pilot agencies into **`$10K–$16.5K` full-roster (`10–15` store) March 1 cleanups**.
  2. Routing high-volume Zapmail outreach to **Direct DTC stores (`18K–25K` SAM)** and `31–50` FTE / non-tiered agencies.
  3. **Transitioning into AI-Resistant Physical-Economy Moats (`Jan 5+`):** Shopify tracking cleanup is a fast cash bridge, not a forever moat. Starting January 5, layer **`L5-01` (Industrial OEM PDF Catalog-to-PIM)** and **`L3-01` (PE Multi-Trade Roll-Up Dossiers)** to compound into proprietary physical-economy datasets (`R4 + R5 + R6`) and hit `$508,916` net cash by June 7, 2027.

- **Go Deeper:** [[04-Business/1-Current-Business/Previous decisions#Shopify agency|10 — Scale Roadmap]] · [[04-Business/1-Current-Business/Previous decisions#Shopify agency|11 — Daily Pipeline Tracker]] · [[04-Business/1-Current-Business/Previous decisions#Shopify ads|Offer 1 Direct DTC]] · [[04-Business/1-Current-Business/Previous decisions#Earlier research|123-Offer Tournament Dossier]]

---

## 10. Quick File Map (Where to Go When You Need Details)

| If You Want To... | Open This Main File |
|---|---|
| Follow the daily step-by-step `$0` task checklist (`Phases 1–7`) | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|02 — Execution Task Checklist (Week 1)]] |
| Check the locked `$0` tool stack and free-tier traps | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|01 — General Strategy (Week 1)]] |
| Review exact agency market numbers, P&L stats, and buyer personas | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|01 — Target Market & ICP]] |
| Check platform deadlines, App Embed rules, and live scan proofs | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|02 — Problem & Proof]] |
| Compare Elevar, Analyzify, Stape, E2M, and why `122` offers lost | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|03 — Competitor Landscape]] |
| Review exact batch pricing, value stack, and guarantees | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|04 — Grand Slam Offer]] |
| Run the Python scanners and host private audits on Cloudflare Pages | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|05 — Sourcing & Scanner SOP]] |
| Copy-paste cold emails, LinkedIn/X DMs, and `90s` video outline | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|06 — Outreach Scripts]] |
| Answer CTO/Founder objections and close deals in `<24h` | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|07 — Objection Handling]] |
| Copy-paste the `1`-page White-Label SOW and check GST/FEMA rules | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|08 — SOW, NDA & Legal]] |
| Execute the `72h` staging cleanup, QA gates, and PDF QA receipts | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|09 — 72h Delivery Runbook]] |
| Plan full-roster `$12K` upsells and the Jan–Jun `L5-01`/`L3-01` shift | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|10 — Scale Roadmap]] |
| Track daily outreach volume, funnel KPIs, and pipeline CRM rows | [[04-Business/1-Current-Business/Previous decisions#Shopify agency\|11 — Daily Pipeline Tracker]] |
| Check cross-offer writing rules, deliverability, and payment rails | [[04-Business/1-Current-Business/Previous decisions#Cash and compliance\|00 — Shared Infra Index]] |
