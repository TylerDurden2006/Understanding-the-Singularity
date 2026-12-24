---
type: architecture
status: active
project: "[[01-Productivity/2-Projects/Active/Project JARVIS]]"
aliases: [JARVIS 3-Tier Brain, JARVIS Meta-Orchestrator, JARVIS Proactivity]
created: 2026-12-03
updated: 2026-12-03
---

[[01-Productivity/2-Projects/Active/Project JARVIS]] › **03 3-Tier Brain, Meta-Orchestrator & Proactivity**

# 03 — The 3-Tier Cognitive Brain, Meta-Orchestrator, and Proactivity

A common mistake in personal AI design is trying to solve every problem with one model or rebuilding every specialist coding and research agent from scratch. J.A.R.V.I.S. avoids both traps by operating as a **3-Tier Sovereign Meta-Orchestrator**.

---

## 1. The 3-Tier Cognitive and Execution Structure

```text
                 ┌──────────────────────────────────────────────┐
                 │  EXECUTIVE COMPLEXITY, PRIVACY & QUOTA ROUTER│
                 │  Scores: Complexity | Latency | Privacy |    │
                 │          Local GPU Load | Subscription Quota │
                 └───────┬──────────────────────┬───────────────┘
             ┌───────────┘                      │               └───────────┐
             ▼                                  ▼                           ▼
┌────────────────────────┐      ┌────────────────────────┐     ┌────────────────────────┐
│ TIER 1: LOCAL GPUs     │      │ TIER 2: FRONTIER CLOUD │     │ TIER 3: EXT. HARNESSES │
│ [FAST / PRIVATE / OFF] │      │ [DEEP REASONING]       │     │ [META-ORCHESTRATOR]    │
├────────────────────────┤      ├────────────────────────┤     ├────────────────────────┤
│ • <250ms voice reflex  │      │ • Hard architecture    │     │ • Full repo coding     │
│ • Screen privacy mask  │      │ • Ambiguous strategy   │     │ • Deep web research    │
│ • Routine file/note ops│      │ • Deep synthesis       │     │ • Multi-app workflows  │
│ • Full offline survival│      │ • Critique & planning  │     │ • Parallel specialist  │
│ Cost: $0 marginal      │      │ Gate: Redact + Quota   │     │   mission execution    │
└────────────────────────┘      └────────────────────────┘     └───────────┬────────────┘
                                                                           │
   5-STEP TIMELESS EXTERNAL HARNESS SUPERVISION CONTRACT                   ▼
┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│ 1. PACKAGE  │─►│ 2. DISPATCH │─►│ 3. STREAM   │─►│ 4. STEER    │─►│ 5. VERIFY   │
│ Minimal     │  │ Isolated    │  │ Normalize   │  │ Forward     │  │ Independent │
│ redacted    │  │ workspace + │  │ progress to │  │ voice/phone │  │ test & rule │
│ brief+goal  │  │ wave limits │  │ Live HUD    │  │ cuts live   │  │ check first │
└─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘
```

J.A.R.V.I.S. owns the continuous human relationship, memory, workspace perception, and trust governance. For actual thinking and heavy work, an **Executive Router** dispatches each task to the optimal tier among three abstract backends.

### 1.1 Tier 1 — Local On-Device Compute (Local GPUs)
Tier 1 runs strictly on your Laptop hardware. It provides zero marginal cost, instant speed, total privacy, and offline survival.
- **What Tier 1 handles:** Fast conversational reflexes (under 250 milliseconds), simple commands, local screen filtering, privacy redaction, routine file or note edits, memory tagging, and full degraded operation when the internet is offline.
- **Resource Protection:** A local resource arbiter watches GPU memory and system load continuously. If local memory pressure spikes during concurrent voice, vision, and model work, the arbiter steps down non-essential background tasks smoothly with hysteresis bands so models do not thrash in and out of memory.

### 1.2 Tier 2 — Remote Frontier Intelligence (Subscriptions / Cloud)
When a question involves high ambiguity, hard strategic trade-offs, deep synthesis across many documents, or complex architecture planning, the router escalates to Tier 2 remote frontier models available through your subscriptions.
- **Mandatory Gates Before Escalation:**
  1. **Privacy Redaction Gate:** Strips secrets, credentials, personal identifiers, and user-blacklisted context locally before transmission.
  2. **Quota and Budget Governor:** Tracks subscription rate limits and concurrency caps. If a remote provider throttles or reaches its limit, the router automatically shifts to an alternate frontier provider or degrades cleanly to Tier 1 local reasoning.

### 1.3 Tier 3 — Pluggable External Specialist Agent Harnesses (Meta-Orchestrator)
Specialist autonomous agent harnesses (for full codebase engineering, deep multi-source research, or complex browser workflows) improve rapidly every year. Rather than reinventing those harnesses internally, J.A.R.V.I.S. acts as the **Executive Meta-Orchestrator** that commands them through a timeless **5-Step Delegation and Supervision Contract**:

1. **Context Packaging:** J.A.R.V.I.S. extracts only the minimal, redacted project context, personal constraints, and explicit done-criteria from lifelong memory and writes a clean mission brief.
2. **Isolated Dispatch and Wave Throttling:** J.A.R.V.I.S. launches external harnesses inside isolated workspaces and throttles parallel concurrency in adaptive waves so subscription limits and local machine resources never saturate.
3. **Live Telemetry Normalization:** Every external harness emits its own raw logs. A thin adapter translates those logs into J.A.R.V.I.S.'s unified **Live-Watch HUD** format so you watch progress cleanly on both Laptop and Phone.
4. **Mid-Flight Steering and Interruption:** When you speak a correction (*"Wait — stop agent two and keep the old database layout"*) or tap Pause on your Phone, J.A.R.V.I.S. translates your intent into a live steering message or immediate halt for that harness.
5. **Independent Verification:** J.A.R.V.I.S. never trusts a harness's self-report blindly. Before notifying you that a mission succeeded, J.A.R.V.I.S. verifies concrete outputs (tests pass, files exist, constraints hold, safety checks pass). If verification fails, J.A.R.V.I.S. feeds the exact failure evidence back into a bounded retry or escalates to you.

> [!TIP] Why This Meta-Orchestrator Pattern Never Ages
> When a stronger coding or research harness arrives two years from now, you plug it into Tier 3 behind the same 5-step adapter. J.A.R.V.I.S. keeps your voice, memory, personal rules, Laptop-Phone continuity, and Stark Trust governance unchanged while instantly absorbing the new capability.

---

## 2. How the Executive Router Decides Where Work Goes

Before executing any request, the router scores the task along five timeless axes:

| Routing Axis | Routes to Tier 1 (Local GPU) | Routes to Tier 2 (Frontier Cloud) | Routes to Tier 3 (External Harness) |
|---|---|---|---|
| **Complexity & Ambiguity** | Low (clear, routine, familiar pattern) | High (deep analysis, trade-offs, planning) | Multi-step project execution (many files, tools, or web hops) |
| **Latency Need** | Instant conversational turn (`<=250ms`) | Seconds acceptable (deliberate reply) | Minutes to hours (asynchronous background mission) |
| **Privacy Sensitivity** | High (secrets, private files, unredacted screen) | Medium (only after local redaction passes) | Scoped (isolated workspace + redacted brief only) |
| **State Impact** | Read-only or simple reversible action | Planning and advice (no direct mutation) | Heavy build, refactor, research, or multi-app execution |
| **Connectivity & Quota** | Works 100% offline; zero quota cost | Requires online access + available quota | Requires online access + wave slot + verified adapter |

---

## 3. Priority-Preemptive Executive Control Loop

To prevent background tasks from ever freezing voice interaction or emergency halts, the central Event Bus enforces **strict non-random priority preemption** across four lanes:

| Priority Lane | Event Class | Preemption Rule |
|---|---|---|
| **`P0` — Emergency & Barge-In** | Hard Kill-Switch, user voice barge-in, critical security halt | Evaluated **first on every cycle**. Immediately cancels active generation, fades audio, and halts targeted sandboxes. |
| **`P1` — Live Human Turn** | Active Laptop or Phone dialogue, live steering, approval taps | Preempts background work immediately so J.A.R.V.I.S. feels responsive at all times. |
| **`P2` — Active Mission Swarm** | Parallel local workers, Tier-3 harness monitoring, verification checks | Runs asynchronously in bounded waves; yields compute whenever `P0` or `P1` arrives. |
| **`P3` — Idle Maintenance** | Sleep-cycle memory consolidation, shadow self-improvement tests, cleanup | Runs **only** when Laptop is idle on external power; pauses within milliseconds on any user activity. |

### 3.1 Anti-Loop Self-Critique and Atomic Rollback
When a multi-step plan encounters an error, J.A.R.V.I.S. does not retry the same broken step repeatedly. The executive loop enforces a strict **Differentiation Gate**:
- Extract the concrete failure evidence and write a brief root-cause diagnosis.
- Verify that the next proposed attempt differs meaningfully from the failed attempt (different hypothesis, tool path, or structure).
- Enforce a strict retry ceiling (typically three attempts). If the task still fails, restore the clean workspace snapshot automatically and report the exact blocker to you.

---

## 4. Gated Proactive Intelligence (The Cognitive Economy Engine)

```text
PROACTIVE COGNITIVE ECONOMY DECISION HEATMAP
(Utility = Urgency x Impact x Deadline Sensitivity - User Focus Cost)

                 │ IDLE / BETWEEN     │ LIGHT WORK /       │ DEEP FOCUS /
   URGENCY       │ TASKS (Low Cost)   │ MOBILE (Med Cost)  │ CALL (High Cost)
─────────────────┼────────────────────┼────────────────────┼────────────────────
 CRITICAL        │ [████] SPOKEN      │ [████] SPOKEN      │ [███░] URGENT CARD
 (Loss imminent) │ INTERRUPT + HUD    │ ALERT + PHONE PING │ (Speak ONLY if
                 │ Security / Failure │ Imminent deadline  │ irreversible loss)
─────────────────┼────────────────────┼────────────────────┼────────────────────
 MEDIUM          │ [███░] SPOKEN      │ [██░░] GLANCE      │ [█░░░] WAIT FOR
 (Important)     │ BRIEFING           │ BADGE + PHONE      │ BREAK (Queue until
                 │ Mission finished   │ Draft ready review │ deep focus ends)
─────────────────┼────────────────────┼────────────────────┼────────────────────
 LOW             │ [██░░] GLANCE      │ [░░░░] SILENT LOG  │ [░░░░] SILENT LOG
 (Routine)       │ BADGE ONLY         │ Record in memory   │ Zero interruption
                 │ Sync completed     │ No visual or audio │ Indexing complete
─────────────────┴────────────────────┴────────────────────┴────────────────────
```

In the *Iron Man* movies, J.A.R.V.I.S. knows when to interrupt Tony mid-sentence and when to stay quiet. An unrestrained proactive AI becomes an unbearable notification machine.

J.A.R.V.I.S. governs every unprompted alert through a **Cognitive Economy Decision Law**:

$$\text{Interrupt Utility} = (\text{Urgency} \times \text{Impact} \times \text{Deadline Sensitivity}) - \text{Current User Focus Cost}$$

### 4.1 How Focus Cost Is Estimated
J.A.R.V.I.S. infers your current cognitive load from simple digital signals on your Laptop and Phone:
- **High Focus Cost:** Active voice/video call, sustained rapid typing/coding, presentation mode, or explicit Do-Not-Disturb mode.
- **Medium Focus Cost:** Casual browsing, reading, light messaging, or walking with Phone.
- **Low Focus Cost:** Between tasks, idle screen, or explicit end-of-session transition.

### 4.2 Four Calibrated Interruption Channels
Based on the net Interrupt Utility score, J.A.R.V.I.S. selects one of four output channels:
1. **Silent Log:** Records the finding in memory with zero visual or audio disruption.
2. **Glance Badge:** Updates the calm ambient HUD strip silently for you to notice whenever you look up.
3. **Phone Notification / Wait-For-Break:** Pings your Phone gently or holds the update in a short queue until your current deep-work block ends.
4. **Spoken Interruption:** Speaks concisely right away — reserved strictly for critical risks (security breach, imminent deadline, failing live deployment, or severe anomaly) where staying silent causes real harm.

---

**Previous Volume:** [[01-Productivity/2-Projects/Active/P-03-JARVIS/02-Sensory-Voice-and-Workspace-Perception|02 — Sensory Voice & Workspace Perception]] · **Next Volume:** [[01-Productivity/2-Projects/Active/P-03-JARVIS/04-Lifelong-Memory-and-Self-Improvement-Engine|04 — Lifelong Memory & Self-Improvement Engine]]
