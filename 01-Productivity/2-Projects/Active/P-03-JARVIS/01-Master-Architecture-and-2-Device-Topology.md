---
type: architecture
status: active
project: "[[01-Productivity/2-Projects/Active/Project JARVIS]]"
aliases: [JARVIS Master Architecture, JARVIS 2-Device Topology]
created: 2026-12-03
updated: 2026-12-03
---

[[01-Productivity/2-Projects/Active/Project JARVIS]] › **01 Master Architecture & 2-Device Topology**

# 01 — Master Architecture and Strict 2-Device Topology

```text
╔══════════════════════════════════════════════╗       ╔══════════════════════╗
║  LAPTOP NODE — PRIMARY SOVEREIGN HOST        ║       ║  PHONE NODE          ║
║  (Single Canonical Write-Authority)          ║       ║  (Mobile Companion)  ║
╠══════════════════════════════════════════════╣       ╠══════════════════════╣
║ ┌─────────────┐┌─────────────┐┌────────────┐ ║       ║ ┌──────────────────┐ ║
║ │ 1. VOICE    ││ 2. SCREEN   ││ 3. HUD     │ ║       ║ │ Mobile Voice &   │ ║
║ │ Full-duplex ││ Change-gate ││ Glance +   │ ║  HUD  ║ │ Silent Text Bus  │ ║
║ │ <100ms cut  ││ + Privacy   ││ Inspect    │ ╠══════►║ └──────────────────┘ ║
║ └──────┬──────┘└──────┬──────┘└─────▲──────┘ ║ Sync  ║ ┌──────────────────┐ ║
║        └──────────────┼─────────────┘        ║       ║ │ Live-Watch HUD   │ ║
║                       ▼                      ║       ║ │ Glance & Inspect │ ║
║ ┌─────────────────────┴────────────────────┐ ║       ║ │ Mid-flight steer │ ║
║ │ 4. PRIORITY-PREEMPTIVE EVENT BUS         │ ║Intent ║ └──────────────────┘ ║
║ │ P0 Kill/Cut > P1 User > P2 Swarm > P3 Idl│◄╠═══════╣ ┌──────────────────┐ ║
║ └─────────────────────┬────────────────────┘ ║& Appr.║ │ Approval & Kill  │ ║
║                       ▼                      ║       ║ │ Biometric L2/L3  │ ║
║ ┌────────────────────┐┌────────────────────┐ ║  P0   ║ │ 1-Tap KILL-SW    │ ║
║ │ 5. 3-TIER ROUTER   ││ 7. STARK TRUST     │◄╠═══════╣ └──────────────────┘ ║
║ │ T1 Local GPU       ││ Graduated Streaks  │ ║ Halt  ║ ┌──────────────────┐ ║
║ │ T2 Frontier Cloud  ││ Taint Shield       │ ║       ║ │ Offline Cache &  │ ║
║ │ T3 Ext. Harnesses  ││ Hard Kill-Switch   │ ║ ZERO  ║ │ Expiring Outbox  │ ║
║ └─────────┬──────────┘└────────────────────┘ ║  3RD  ║ │ (TTL + Unique ID)│ ║
║           ▼                                  ║SERVER ║ │ Read-Only Mirror │ ║
║ ┌──────────────────────────────────────────┐ ║       ║ └──────────────────┘ ║
║ │ 6. LIFELONG MEMORY + SELF-IMPROVEMENT    │ ║       ║                      ║
║ │ 4-Tier Vault | Sleep Loop | Shadow Evals │ ║       ║                      ║
║ └──────────────────────────────────────────┘ ║       ║                      ║
╚══════════════════════════════════════════════╝       ╚══════════════════════╝
```

## 1. Why J.A.R.V.I.S. Is an Operating System, Not a Chatbot

A standard chatbot uses a strict turn-based loop. The human types a prompt, waits while the model thinks, reads the reply, and repeats. Nothing happens between turns, the model cannot see live work, and the human cannot interrupt mid-thought.

A J.A.R.V.I.S.-class system replaces that turn-based loop with an **asynchronous, event-driven cognitive operating system**. Multiple streams operate at the same time:
- Sensory inputs (voice, text, screen changes, and phone signals) arrive continuously.
- Urgent human signals preempt active output in milliseconds.
- Background workers execute long tasks while you continue other work.
- Memory consolidates and improves during idle periods without blocking live conversation.

Because this document defines **how the system works functionally**, it names zero transient tools, databases, frameworks, or operating-system APIs. Technologies change every year. These functional laws remain valid for decades.

---

## 2. The 7 Timeless Functional Layers and Permanent Boundaries

To keep the system immune to technological churn, every capability sits behind a **permanent functional boundary**. You can replace the underlying voice engine, reasoning model, memory store, or external agent harness at any time without redesigning the rest of the system.

| Layer | Functional Responsibility | Inputs Accepted | Outputs Produced |
|---|---|---|---|
| **1. Interaction & Voice Bus** | Handles continuous voice listening, echo removal, instant interruption, and text input across Laptop and Phone. | Raw microphone audio, typed text, quick taps, barge-in interrupts. | Normalized user intent events and spoken audio output. |
| **2. Workspace Perception** | Watches active digital work efficiently while shielding private data locally. | Changed screen regions, active interface structure, mobile context. | Redacted structured workspace snapshots for reasoning. |
| **3. Live-Watch HUD** | Shows what J.A.R.V.I.S. and background workers do right now without stealing focus. | Worker status streams, alerts, approval requests, diff previews. | Calm Glance strip and on-demand Inspect view on Laptop and Phone. |
| **4. Priority Event Bus** | Coordinates all subsystems under strict priority preemption (`P0` through `P3`). | Interrupts, user turns, worker events, proactive triggers, idle signals. | Ordered work dispatches with instant preemption guarantees. |
| **5. 3-Tier Meta-Orchestrator** | Routes tasks across local GPU models, remote frontier subscriptions, and pluggable external agent harnesses. | User intents, workspace context, recalled memory, resource and quota state. | Direct answers, task plans, harness missions, and verified outcomes. |
| **6. Memory & Self-Improvement** | Stores lifelong experience across four tiers and upgrades mutable rules safely through shadow tests. | Conversations, tool outcomes, user corrections, failure telemetry. | Ranked context bundles, permanent skills, and verified upgrades. |
| **7. Stark Trust Governance** | Enforces graduated autonomy, untrusted-input taint defense, audit logging, rollback, and emergency kill. | Proposed actions, input provenance tags, clean-streak records, kill signals. | Allow, Require-Confirmation, Deny, or Immediate-Halt rulings. |

---

## 3. Strict 2-Device Topology (Laptop + Phone, Zero Third Server)

This architecture runs strictly on two personal devices: **your Laptop** and **your Phone**. There is no always-on third server to maintain, secure, or rent.

Eliminating a third server creates one major engineering constraint: **laptops sleep, close their lids, and leave Wi-Fi networks**. The architecture solves this constraint through strict role division rather than fragile two-way merging.

### 3.1 Role Division Between Laptop and Phone

| Dimension | Laptop Node (Primary Sovereign Host) | Phone Node (Mobile Presence & Companion) |
|---|---|---|
| **Authority** | **Single canonical write-authority** for all lifelong memory, skills, trust ledgers, and audit logs. | **Read-only state mirror** plus append-only intent submission. Never commits canonical memory directly. |
| **Cognition & Execution** | Runs Tier-1 local GPU models, routes Tier-2 frontier queries, dispatches Tier-3 external harnesses, and operates local OS workspaces. | Runs lightweight voice/text capture, displays Live-Watch HUD, handles fast approvals, and provides optional light cloud Q&A when Laptop sleeps. |
| **Sensors & Context** | Active desktop screen, open files, terminals, browsers, local microphone, and speaker. | Mobile voice, quick text capture, urgent notifications, biometric approval, and remote Kill-Switch. |
| **Idle Processing** | Executes sleep-cycle memory consolidation and shadow-tested self-improvement when idle on external power. | Never executes heavy consolidation; protects battery life strictly. |

---

## 4. Synchronization, Sleep Degradation, and Stale-Intent Expiry

```text
┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
│ 1. ACTIVE DESK   │   │ 2. AWAY-AWAKE    │   │ 3. LAPTOP ASLEEP │   │ 4. RECONCILE     │
│ Laptop open &    │──►│ Laptop awake on  │──►│ Lid closed / off │──►│ Laptop wakes up  │
│ live beside you  │   │ power; Phone in  │   │ Phone uses cache │   │ Checks queue TTL │
│ Full 7 layers    │   │ your pocket      │   │ + light cloud QA │   │ Drops stale jobs │
│ Phone mirrors    │   │ Streams voice &  │   │ Heavy tasks go   │   │ Runs valid IDs   │
│ HUD & approvals  │   │ remote approvals │   │ to Outbox Queue  │   │ once (idempotent)│
└────────▲─────────┘   └──────────────────┘   └──────────────────┘   └────────┬─────────┘
         │                                                                    │
         └────────── Laptop pushes fresh read-only snapshot to Phone ─────────┘

THREE MANDATORY 2-DEVICE INVARIANTS:
  [A] Single Write-Authority : Only Laptop writes canonical memory (zero split-brain).
  [B] Stale-Intent Expiry    : Expired queued commands become a briefing, never misfire.
  [C] Idempotent Delivery    : Every Phone event has a unique ID (never runs twice).
```

The two devices move smoothly through four operational states:

1. **Active Desk Mode:** The Laptop is open in front of you. All seven layers run at full speed. The Phone acts as a secondary mirror for quick glances, out-of-band confirmations, or emergency halt.
2. **Away-Awake Mode:** The Laptop remains awake on power while you walk away with your Phone. Your Phone streams voice commands, receives Live-Watch HUD updates, and approves actions over an encrypted direct peer connection while the Laptop runs heavy background workers.
3. **Laptop-Asleep Degraded Mode:** The Laptop lid closes or loses connectivity. The Phone does not crash or freeze. It switches cleanly into degraded companion mode:
   - You can still read your cached memory snapshot, review recent notes, and browse past results.
   - If the Phone has internet access, it can answer simple low-risk questions using lightweight remote reasoning without touching canonical Laptop state.
   - Any task that needs Laptop files, local tools, or external harnesses enters the **Durable Outbox Queue**.
4. **Reconnect and Reconciliation Mode:** When the Laptop wakes and reconnects, it pulls the Phone's Outbox Queue, checks every queued item against three safety invariants, executes valid work, and pushes a fresh read-only memory snapshot back to the Phone.

### 4.1 Three Mandatory 2-Device Consistency Invariants

1. **Invariant A — Single Write-Authority:** Only the Laptop writes to canonical memory, procedural skills, and trust records. The Phone submits timestamped intent requests only. This rule eliminates split-brain state and merge corruption completely.
2. **Invariant B — Stale-Intent Expiry (Time-To-Live):** Every command queued on the Phone while the Laptop sleeps carries an explicit expiry deadline. Urgent actions expire quickly. If you asked J.A.R.V.I.S. to send a meeting follow-up eight hours ago while the Laptop was closed, the Laptop does **not** fire that stale action blindly on wake. Instead, it downgrades the expired item into a briefing prompt: *"You requested this eight hours ago. Do you still want me to run it?"*
3. **Invariant C — Idempotent Event Delivery:** Mobile networks drop packets and retry requests frequently. Every Phone intent and approval carries a unique event identifier. The Laptop records every processed identifier and ignores duplicates. As a result, a flaky connection can never trigger the same file edit, message, or harness job twice.

---

**Previous Volume:** [[01-Productivity/2-Projects/Active/P-03-JARVIS/00-Canon-Research-How-JARVIS-Operates-in-Movies-and-Comics|00 — Canon Research]] · **Next Volume:** [[01-Productivity/2-Projects/Active/P-03-JARVIS/02-Sensory-Voice-and-Workspace-Perception|02 — Sensory Voice & Workspace Perception]]
