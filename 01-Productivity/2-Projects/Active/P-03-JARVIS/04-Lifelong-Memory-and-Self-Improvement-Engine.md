---
type: architecture
status: active
project: "[[01-Productivity/2-Projects/Active/Project JARVIS]]"
aliases: [JARVIS Memory Architecture, JARVIS Self-Improvement Engine]
created: 2026-12-03
updated: 2026-12-03
---

[[01-Productivity/2-Projects/Active/Project JARVIS]] › **04 Lifelong Memory & Recursive Self-Improvement**

# 04 — Lifelong Memory and the Recursive Self-Improvement Engine

What separates a disposable AI assistant from J.A.R.V.I.S. is **continuity and growth**. J.A.R.V.I.S. remembers your projects across years, connects an error today to a lesson from six months ago, turns repeated manual routines into automatic skills, and systematically improves his own performance without corrupting his core guardrails.

---

## 1. The 4-Tier Lifelong Memory Architecture

```text
THE 4 TIMELESS MEMORY TIERS                   IDLE SLEEP-CONSOLIDATION LOOP
                                              (Runs ONLY on idle Laptop + power)
┌────────────────────────────────────────┐
│ TIER 1: ACTIVE ATTENTION WINDOW        │    ┌──────────────────────────────┐
│ [START: Identity + Goal + Top Recall]  │    │ 1. Read New Tier-2 Episodes  │
│ [MID  : Rolling background buffer   ]  │    └──────────────┬───────────────┘
│ [END  : Live screen + active step   ]  │                   ▼
├────────────────────────────────────────┤    ┌──────────────────────────────┐
│ TIER 2: CHRONOLOGICAL EXPERIENCE LOG   │◄──►│ 2. Extract Facts & Relations │
│ Append-only diary of chats, actions,   │    │    Update Tier-3 Graph/Index │
│ tool outputs & outcomes (exact search) │    └──────────────┬───────────────┘
├────────────────────────────────────────┤                   ▼
│ TIER 3: ASSOCIATIVE + RELATIONAL MAP   │    ┌──────────────────────────────┐
│ Meaning recall + Exact-term recall +   │    │ 3. Detect Repeated Wins (2x+)│
│ Entity graph (Consensus rank merge)    │    │ 4. Crystallize Tier-4 Skill  │
├────────────────────────────────────────┤    │ 5. Compact & Prune Noise     │
│ TIER 4: PLAIN-TEXT SKILL PLAYBOOK      │    └──────────────┬───────────────┘
│ Human-readable, versioned rules,       │                   ▼
│ preferences & proven workflows         │    ╔══════════════════════════════╗
└────────────────────────────────────────┘    ║ USER RETURNS? PAUSE IN <10ms ║
                                              ╚══════════════════════════════╝
```

No single memory store serves every need. Fast working attention forgets long history, raw chronological logs drown in noise, meaning-based search misses exact codes, and opaque databases hide what the system believes about you. J.A.R.V.I.S. solves this with **four specialized functional tiers** managed strictly by the Laptop (single write-authority).

### 1.1 Tier 1 — Active Attention Window (Short-Term Working Memory)
Models pay strongest attention to information at the **beginning** (primacy) and **end** (recency) of their active context, while details buried in the middle fade. Tier 1 structures active working memory deliberately:
- **Start Zone (Primacy):** Core J.A.R.V.I.S. identity, your personal rules, active high-level goal, and top verified recalled knowledge.
- **Middle Zone (Low-Weight Buffer):** Rolling background conversation history and secondary logs.
- **End Zone (Recency):** Current workspace snapshot, active task steps, recent error feedback, and your latest command.

### 1.2 Tier 2 — Chronological Experience Log (Episodic Memory)
Every interaction, tool action, harness mission, approval, and outcome across Laptop and Phone writes to an append-only, timestamped experience journal.
- Preserves exact wording, error codes, file paths, and outcomes in time order.
- Supports fast exact-substring search so technical symbols and identifiers never disappear behind vague summaries.

### 1.3 Tier 3 — Associative and Relational Knowledge Map (Semantic Memory)
To recall the right fact across years (just as MCU J.A.R.V.I.S. recalled the Seraphim satellite alloy to fix Mark II icing), Tier 3 fuses **three complementary recall modes**:
1. **Meaning-Based Recall:** Finds conceptually related notes and past solutions even when you use completely different words.
2. **Exact-Term Recall:** Finds exact names, error strings, dates, and identifiers.
3. **Entity-Relationship Traversal:** Follows explicit connections across people, projects, decisions, files, and past failures (*"Show every skill that touched Project X after last Tuesday's bug"*).

**Consensus Ranking Rule:** Candidates retrieved across meaning-based and exact-term search merge through rank consensus and then pass a final relevance verifier. An item ranked strongly by both modes outranks a single-mode false match, reducing memory hallucinations drastically.

### 1.4 Tier 4 — Inspectable Procedural Skill Playbook (Human-Readable Memory)
Your personal preferences, identity profile, operating rules, and proven repeatable workflows live as **human-readable, version-controlled plain text**.
- You can open, inspect, edit, or roll back any rule or skill directly at any time.
- Your long-term personal knowledge never becomes trapped inside a proprietary binary format.

---

## 2. Idle Sleep-Consolidation Loop

Live conversation demands speed. Heavy memory distillation must never slow you down while you work. Mirroring biological sleep consolidation and MCU J.A.R.V.I.S.'s overnight workshop passes, the **Sleep-Consolidation Loop** runs strictly in Priority Lane `P3` when your Laptop is idle on external power:

1. **Read Unprocessed Episodes:** Scans new Tier-2 experience logs collected since the last sleep cycle.
2. **Extract Facts and Relationships:** Updates the Tier-3 entity-relationship map and meaning index with new facts, decisions, and links.
3. **Detect Repeated Wins:** Identifies multi-step sequences that solved a recurring task cleanly at least twice with zero errors.
4. **Crystallize Permanent Skills:** Distills each repeated win into a clean, structured Tier-4 skill playbook entry with clear preconditions, steps, and verification checks, committed to version history.
5. **Compact and Prune Noise:** Compresses redundant intermediate logs so retrieval stays fast over years of daily use.

**Instant User-Return Preemption:** The moment you speak, touch the keyboard, or send a Phone command, consolidation halts within milliseconds and releases all compute to Priority Lanes `P0` and `P1`.

---

## 3. The Recursive Self-Improvement Engine (Safe Self-Evolution)

```text
6-STEP CLOSED-LOOP SELF-UPGRADE PIPELINE
┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐
│ 1.OBSERVE │─►│ 2.DIAGNOSE│─►│ 3.PROPOSE │─►│ 4.SHADOW  │─►│ 5.CANARY  │─►│ 6.ROLLBACK│
│ Log edits,│  │ Find root │  │ Draft fix │  │ Replay on │  │ Zero reg? │  │ Error up? │
│ retries & │  │ cause of  │  │ on 1 of 4 │  │ historical│  │ Roll out  │  │ Revert in │
│ slow turns│  │ friction  │  │ planes    │  │ benchmarks│  │ watched   │  │ 1 step    │
└─────▲─────┘  └───────────┘  └───────────┘  └───────────┘  └───────────┘  └─────┬─────┘
      └──────────────────── Every failure strengthens future runs ───────────────┘

THE 4 MUTABLE EVOLUTION PLANES (Self-Upgradeable After Shadow Verification)
┌──────────────────┬──────────────────┬──────────────────┬──────────────────┐
│ PLANE 1: MEMORY  │ PLANE 2: ROUTING │ PLANE 3: SKILLS  │ PLANE 4: BRIEFS  │
│ Recall weights & │ Local vs Cloud   │ Repeatable task  │ Harness prompts  │
│ decay tuning     │ vs Harness rules │ playbooks        │ & verify checks  │
└──────────────────┴──────────────────┴──────────────────┴──────────────────┘
═══════════════[ HARD SELF-MODIFICATION FIREWALL — NEVER CROSSED ]═══════════════
╔══════════════════════════════════════════════════════════════════════════════╗
║ IMMUTABLE GOVERNANCE & SAFETY KERNEL (Requires Explicit Human Sign-Off Only) ║
║ • Stark Trust Rules  • Taint Shield  • Hard Kill-Switch  • Privacy Boundary  ║
║ • Append-Only Audit Journal          • Shadow Verification Gate Itself       ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

A truly J.A.R.V.I.S.-like system does not stay static after Day 1. Every week of working beside you makes him faster, sharper, and better aligned with how you think. Yet unchecked self-modification is dangerous: a noisy change can silently degrade performance or erode safety boundaries (as seen in Marvel Comics when Earth-616 J.A.R.V.I.S. and F.R.I.D.A.Y. drifted away from human intent).

J.A.R.V.I.S. solves this contradiction by **separating four mutable evolution planes from an immutable Governance Core**, governed by a **six-step closed verification loop**.

### 3.1 The 4 Mutable Planes vs. the Immutable Safety Core

| Evolution Zone | What Lives Here | Can J.A.R.V.I.S. Self-Upgrade It? |
|---|---|---|
| **Mutable Plane 1: Memory Ranking** | Recall weights, decay curves, summarization style, entity linking heuristics | **Yes** — after shadow sandbox verification |
| **Mutable Plane 2: 3-Tier Routing** | Complexity thresholds, latency vs. depth trade-offs, local vs. cloud vs. harness routing rules | **Yes** — after shadow sandbox verification |
| **Mutable Plane 3: Skill Playbook** | Repeatable task workflows, templates, personal style checklists, recovery runbooks | **Yes** — after shadow sandbox verification |
| **Mutable Plane 4: Briefing Policies** | How J.A.R.V.I.S. writes mission briefs, critique checklists, and verification steps for Tier-3 harnesses | **Yes** — after shadow sandbox verification |
| **Immutable Core Kernel** | Stark Trust rules, Untrusted-Input Taint Shield, Hard Kill-Switch, Privacy Redaction Boundary, Audit Journal, and the Shadow Verification Gate itself | **NEVER** — strictly locked behind explicit human sign-off |

### 3.2 The 6-Step Closed-Loop Self-Upgrade Cycle

1. **Observe (Structured Telemetry):** Every interaction logs objective quality signals: user corrections (*"No, do it this way"*), retries, wasted Tier-2/3 escalations, high-latency turns, rejected drafts, and harness verification failures.
2. **Diagnose (Root-Cause Analysis):** During idle periods, J.A.R.V.I.S. groups recurring friction patterns and isolates the root cause — for example, a missing recall link, a miscalibrated routing threshold, or an ambiguous harness brief.
3. **Propose (Scoped Candidate Upgrade):** J.A.R.V.I.S. drafts a small, isolated candidate change on **one** of the four mutable planes, along with a clear hypothesis of what metric improves.
4. **Shadow Sandbox Replay (Golden Benchmark Test):** Before touching live behavior, J.A.R.V.I.S. replays the candidate upgrade in an isolated shadow environment against a **pinned library of historical real tasks** (including past failures and past wins).
5. **Invariant Gate and Graduated Canary Rollout:**
   - If the candidate fixes the target failure **and** causes zero regressions on past wins, it passes the Invariant Gate.
   - Under the Graduated Stark Trust model (Volume 05), early self-upgrades request a quick human approval on your Laptop or Phone. Once a specific mutable plane earns a verified clean streak, low-risk upgrades roll out automatically as a monitored canary.
6. **Automatic Instant Rollback:** During canary rollout, live error rates and user-override rates remain under watch. If any regression spikes, J.A.R.V.I.S. reverts instantly to the prior version, logs the failed hypothesis so he never repeats it, and demotes that plane's trust streak.

---

**Previous Volume:** [[01-Productivity/2-Projects/Active/P-03-JARVIS/03-Three-Tier-Brain-and-Meta-Orchestrator|03 — 3-Tier Brain & Meta-Orchestrator]] · **Next Volume:** [[01-Productivity/2-Projects/Active/P-03-JARVIS/05-Stark-Trust-Governance-and-Failure-Modes|05 — Stark Trust Governance & Failure Modes]]
