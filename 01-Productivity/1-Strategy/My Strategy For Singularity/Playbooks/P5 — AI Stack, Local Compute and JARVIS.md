---
type: strategy-playbook
status: active
updated: 2026-12-19
summary: "AI stack, API limits, local compute, and JARVIS gates."
tags:
  - singularity
  - strategy
  - playbook
---

[[01-Productivity/1-Strategy/My Strategy For Singularity/README|Singularity Strategy]] › **AI Stack, Local Compute, Agent OS & JARVIS**

# AI Stack, Local Compute, Agent OS & JARVIS

**Bottom line: Keep AI spend at `5%` target (`8%` max) and run Tier-0 scripts for `80%–92%` of routine checks. Spend `0%` on JARVIS before Deal #1 clears, and zero on GPUs before Post-June Hardware Gate.**

| Goal / Target | Work hours | Primary focus | Key cutoff or gate | Next move |
| --- | --- | --- | --- | --- |
| API COGS `5%` target, `8%` max (`<=$1,000/mo` pre-scale) | `<=10%` of Deep Work (`<=4.8h/wk`) on JARVIS after Deal #1 | Tier-0 scripts, bounded agents, and 6-Boundary Envelope | Dec 24 pause if `$0` cash · Post-June Hardware Gate (`$25,000+` liquid) | Keep current plans (`~$50–$60/mo`) and spend `$0` new API before cash clears |

**Jump to:** [[#18. Frontier models, Tier-0 CPU shield and the AI budget ceiling|18. Models and budget]] · [[#19. Local compute decision|19. Local compute]] · [[#20. AI throughout my day|20. Daily AI]] · [[#21. How an automated service company works|21. Automated company]] · [[#22. JARVIS, robotics and physical systems|22. JARVIS and robotics]]

Tracks 1–4 live in [[01-Productivity/1-Strategy/My Strategy For Singularity/Preparing for Singularity|Preparing for Singularity]] and Stages 1–5. Playbooks P5–P7 cover Tracks 5–10. Section numbers 18–22 match the archived original playbook.

## 18. Frontier models, Tier-0 CPU shield and the AI budget ceiling

**Current subscriptions (`~$50–$60/mo` combined):**

- Keep ChatGPT Plus, Google AI Pro, and OpenCode Go while useful inside the pre-scale `$1,000/mo` ceiling.
- If `$0` cleared cash persists past December 24, pause or cancel non-essential renewals.
  - See [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#December cash decision|Stage 3 pivot checkpoint]].
- Fund upgrades only from collected cash after the [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#Why I chose a cash floor|cash floor]] holds.
- Use only publicly released models and supported APIs. Zero account rotation and zero employer capacity for personal work.

**API cost limits and local checks (Tier-0 CPU shield):**

Tier-0 means local rules and scripts using zero paid tokens. Start with arithmetic, comparisons, and duplicate checks.

Use a model only for ambiguous cases. Treat `80%–92%` as a test target and measure errors first.

- **Monthly cost rule:** Divide monthly API costs (including retries, review, and failed bids) by cleared fees after partner shares and refunds.
  - Aim for **`5%`**. Stop before any call pushes monthly cost above **`8%`** or any lower cap.
  - With zero cleared fees, spend **`$0`** on new API calls from your accounts.
  - Examples at `8%`: `$9.60` on `$120`, `$16` on `$200`, `$40` on `$500`, `$400` on `$5,000`.
- **Per-job check:** Compare expected API cost with your agreed fee before quoting. Reserve budget for repairs.
  - At the monthly limit, shift to local checks, manual review, or a buyer account.
  - If two jobs exceed `8%` of their own fees, redesign the method before repeating it.
  - Record buyer-paid usage separately and count it when testing buyer value.
- **Buyer accounts (BYOK):** Above **`$10,000`** per contract or for high-volume monitoring, require buyer-funded API access.
  - Use a restricted account with a spending limit. Keep keys out of messages, notes, and model inputs.

| Job | First choice | Limit to watch |
| --- | --- | --- |
| Deterministic scans, arithmetic, reconciliation and SQL checks (`80%–92%` of steps) | Local `Python` and `DuckDB` scripts (`$0` tokens) | Test every formula against a hand-worked example. A wrong rule repeats at full speed. |
| Scope, edge-case reasoning and final judgment | Best available frontier reasoning in existing plans (`ChatGPT Plus` / `OpenAI`) | [ChatGPT and Codex share some usage](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits). Check remaining allowance. |
| Independent review | Approved second provider with original evidence and tests. Hide the first answer. | If permission is missing, use local checks and manual review. Decline if essential review is unavailable. |
| Routine extraction, boilerplate and formatting | [OpenCode Go](https://opencode.ai/docs/console/go) or low-cost API after testing on own cases | Paid models share an allowance. Keep automatic paid fallback off until budgeted. |

**Budget caps by cleared monthly revenue:**

- **Before first cleared cash:** Spend `$0` on API calls from your accounts. Keep the first paid test below `$25`.
- **Up to `$20,000`/mo cleared fees:** Cap all AI spend at **`$1,000`/mo** (subscriptions, compute, calls, review).
  - Cap calls and review at the lower of **`$750`** or **`8%`** of collected fees (`$750` needs at least `$9,375` collected).
- **Above `$20,000`/mo cleared fees:** Keep API costs within `8%` and all operating costs within the [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements#Cash stress test|20% planning budget]].
- **Independent checks:** Apply BYOK separately from monthly revenue. Run the [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 4 — Distribution, skills and ownership#Which model deserves the money?|upgrade test]] before adding subscriptions.

**Concurrency and coordinator-cliff rule:**

- Keep `10–25` configs on demand, but run only **`1–3` active producers + `1` approved independent review**.
- Start with one producer. Add up to two more for independent jobs only.
- If added agents increase total time or errors, return to the simpler method. A model change triggers a fresh test.

**Worked example of API costs** (illustrative heavy batch, zero cache discount: `200k` in / `20k` out frontier + `1M` in / `150k` out routine + `200k` in / `20k` out approved independent review):

- **First model (`$8`/`$40` per million):** `$2.40`. **Routine model (`$0.10`/`$0.50` per million):** `$0.175`. Production total: **`$2.575`**.
- **Review pass (`$4`/`$20` per million):** Adds `$1.20`. Total: **`$3.775`** before retries, or **`$4.53`** with a `20%` retry buffer.
- **Scale check:** Ten batches/day for 30 days = **`$1,359`**. A `$750` cap covers `165` batches at `$4.53`.
- **Live prices:** Check [OpenAI pricing](https://developers.openai.com/api/docs/pricing) and [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing) before spending. Replace estimates with real usage.

**When a usage limit hits:** Checkpoint the decision, evidence, and remaining task.

- Shift routine steps to Tier-0 scripts or low-cost models. Queue final judgment for a frontier slot. Never buy duplicate plans to evade quotas.

## 19. Local compute decision

- **Current hardware:** `i5-12450H`, ~`16 GB` RAM, Intel UHD graphics. Keep it for local records, scripts, and small experiments.
- **Synthetic check:** If privacy or outages justify a small quantized model, compare it against a manual answer. A model that fits can still run too slow.
- **Target reference model:** [DeepSeek-V4.1-Flash-1214](https://api-docs.deepseek.com/news/news261214/) (planning figures only, not required for the first service).

| Option | Approximate footprint | Practical implication |
| --- | ---: | --- |
| [Official repository](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/tree/main) | `510 GB` of files | Plan for `640 GB+` compatible aggregate accelerator memory, sufficient host RAM, and `1 TB+` fast free storage. Test runtime first. |
| [Third-party Q4 and Q2 files](https://huggingface.co/OpenferenceLabs/DeepSeek-V4.1-Flash-1214-GGUF/tree/main) | ~`445 GB` / `265 GB` | Candidate for `512 GB` / `384 GB` short-context trial. Quantization changes accuracy and never guarantees speed. |
| Hosted inference | No local weights | Compare [published API price](https://api-docs.deepseek.com/quick_start/pricing) with total accepted local cost. Use only permitted data. |

File sizes exclude working memory, OS overhead, context caches, and parallel sessions. A `512 GB` box leaves almost no room for `510 GB` of weights. Split memory requires compatible software.

**Rent only to answer one question:**

- [Lambda lists eight 80 GB H100s at `$4.59` per GPU-hour](https://lambda.com/instances).
- Total group cost: **`$36.72`/h**, **`$73.44`** for two hours, or **`$26,438.40`** for 30 continuous days before extras.
- Continuous rental exceeds budget. Verify runtime, storage, availability, and billing increments before any trial.

**Equipment rule:**

- **Months 0–6:** Exclude dedicated GPUs, servers, and speculative hardware. The planned work laptop is the sole exception.
- **Funding source:** Pay only from cleared earnings after protecting essentials and obligations. Never touch the move fund.
- **After June 30 (Post-June Hardware Gate):** Requires **`$25,000+`** liquid unrestricted cash plus signed demand. Compare hosted vs rented on the same 20 cases including setup, power, outages, and resale value.

## 20. AI throughout my day

| Domain | Delegate | Keep personal |
| --- | --- | --- |
| Work | Research, lead deduplication, alternative offers, drafts, reconciliation, and routine checks | Choose the buyer, accept obligations, and resolve disputes |
| Learning | Practice problems, counterexamples, mock objections, and spaced review | Attempt the task independently and explain mistakes |
| Money | Categorize redacted entries, reconcile invoices, and flag irregularities | Control accounts, pay bills, and approve all transfers |
| Health and household | Shopping lists, appointment prep, meal options, and training logs | Exercise, observe symptoms, and consult qualified professionals |
| Travel | Compare routes, costs, accessibility, and local events | Confirm restrictions, decide, book, and meet people |
| Relationships | Reminders with consent, conversation practice, and reflection | Speak in own voice, keep confidences, and make commitments |
| Creativity and identity | Supply alternatives, criticism, and unfamiliar subjects | Decide what you enjoy and spend time doing it unassisted |

Ask daily which completed action improved because of AI. Stop automations that add interruptions or cost more attention than they save.

Keep private records separate from commercial jobs and never send raw PII to consumer tools.

## 21. How an automated service company works

- Read [[01-Productivity/1-Strategy/My Strategy For Singularity/How to run a self-improving company|the thesis and worked billing example]].
- **Evaluation metric (critical):** Reward **retained net cash per total human hour**, not policy counts.
- **No premature stops:** Do not trigger a two-cycle zero-SIR stop before 30-day retention matures.
- **Human ownership:** You own permission, final checks, release, and repair. No fixed review percentage proves an order is safe.

| Step | Machine responsibility | My responsibility |
| --- | --- | --- |
| Find demand | Sort active buyer requests and remove duplicates | Check authority, budget, deadline, and reason to hire |
| Generate, evaluate and select | Produce drafts, run `Python`/`DuckDB` checks, and score net cash | Write the specification first. Set risk limits and walk-away lines. |
| Sell | Match existing examples and draft replies (no unpaid December demos) | Approve sends, lead live calls, and make all commitments |
| Intake | Verify invoice fields, payment logs, and required inputs | Confirm authority, consent, and funded terms. Reconcile bank credit. |
| Produce | Run isolated Tier-0 scripts and bounded agents inside client folders | Authorize production writes, rollback plans, and access |
| Check | Compare results with source records and agreed tests | Check errors and permissions before outside review |
| Deliver and learn | Package evidence and list proposed improvements | Obtain acceptance and handle repairs. Keep examples only with reuse rights. |

**Outside-model security and 6-Boundary Envelope (mandatory before scaling autonomy):**

A security rule exists **only** when enforced outside the LLM by deterministic code (`decide()` gate). A polite model refusal is `FAIL`. An executor permission error blocking an out-of-scope action is `PASS`.

1. **Per-job dollar and token cap** (hard halt at cap).
2. **Explicit action allowlist** (default deny on unlisted tools).
3. **Isolated per-client write scope** (zero cross-client file reads).
4. **Data-egress boundary** (single vetted egress, zero raw PII to consumer tools).
5. **Strict retry cap** (`<=2` retries, zero auto-retry on uncertain external actions).
6. **Daily aggregate ceiling** (stops small caps from compounding into large loss).

**Autonomy ladder, auto-demotion, and `<60s` kill switch:**

- **Permission levels:**
  - `L0`: observes only.
  - `L1`: prepares local drafts.
  - `L2`: runs approved, reversible changes.
  - `L3`: requires explicit approval for messages, publishing, spending, deletion, and commitments.
  - `L4`: stops work and revokes access.
- **Auto-demotion rule:** Any silent vendor model update, defect, or spend spike demotes that workflow to `L1` until it passes a seeded-error replay.
- **Monthly `<60s` kill switch drill:** Test killing active jobs, revoking API tokens, and halting outbound sends in under 60 seconds.

**8-Metric Solo Scoreboard (checked every Friday):**

1. Cleared spendable cash per total hour
2. Days from contact to bank credit
3. API COGS as `%` of collected fees (`5%` target, `8%` max)
4. First-pass acceptance rate
5. Human review minutes per job
6. Defect and rework hours
7. Repeat and partner revenue share
8. Approved independent review disagreement rate

**Sampling limit:** At an independent `2%` defect rate, 20 random cases have a `1 − 0.98²⁰ ≈ 33%` chance of catching a defect.

- Shared failures break independence. The `15/20` test checks judgment, never authorizes shipping known defects.

## 22. JARVIS, robotics and physical systems

**Revenue-gated JARVIS rule (anti-procrastination lock):**

- **Before Deal #1 clears:** Spend **`0%`** of time building standalone JARVIS infrastructure.
- **After Deal #1 clears:** Cap orchestration upgrades at **`<=10%` of weekly Deep Work (`<=4.8h/week` inside the `6h/wk` ops slot)**.
- **Source rule:** Extract automation **only** from scripts already proven on paid client work.

**Day-1 operating system:** Use a plain local `CSV` or Markdown queue tracking customer, objective, permitted inputs, owner, deadline, cost cap, acceptance test, status, and evidence.

- **Morning view:** Today's cash gap, blocked payments, and active buyer replies.
- **Evening view:** Completed deliverables, failures, and tomorrow's first cash action.

Use your current laptop and deterministic scripts first. Add parallel workers only for independent tasks when review stays well below capacity. Keep 24/7 jobs strictly for verified recurring watches with hard cost caps.

**Physical systems:** Start with a funded operator and existing equipment. See [[01-Productivity/1-Strategy/My Strategy For Singularity/Preparing for Singularity#What stays fixed|funding rules]]. After `$6,600` locks, allow one zero-cost operator visit per month. Post-June hardware and GPU limits still apply.

---

**Navigation:** [[01-Productivity/1-Strategy/My Strategy For Singularity/Month 6 — June 2027|Prev: Month 6 — June 2027]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/README|Singularity Strategy]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/Playbooks/P6 — Skills and Personal Resilience|Next: Playbook P6]]
