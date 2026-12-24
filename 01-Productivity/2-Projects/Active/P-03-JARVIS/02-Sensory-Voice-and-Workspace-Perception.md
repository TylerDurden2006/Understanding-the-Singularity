---
type: architecture
status: active
project: "[[01-Productivity/2-Projects/Active/Project JARVIS]]"
aliases: [JARVIS Voice and Perception, JARVIS Sensory Architecture]
created: 2026-12-03
updated: 2026-12-03
---

[[01-Productivity/2-Projects/Active/Project JARVIS]] › **02 Sensory Voice, Workspace Perception & HUD**

# 02 — Sensory Voice, Workspace Perception, and Live-Watch HUD

For J.A.R.V.I.S. to work beside you like an engineering partner rather than a slow tool, three perceptual capabilities must operate together: **human-speed interruptible voice**, **live workspace awareness**, and a **transparent Live-Watch HUD** shared across your Laptop and Phone.

---

## 1. Full-Duplex Conversational Voice and Instant Barge-In

```text
1. HUMAN-SPEED TURN-TAKING LATENCY BUDGET (TARGET <= 250ms LOCAL REFLEX)
┌────────────────────────────┬─────────────────────────────────────┬────────┐
│ PIPELINE STAGE             │ LATENCY BAR (1 block = ~5ms)        │  TIME  │
├────────────────────────────┼─────────────────────────────────────┼────────┤
│ Sound Capture              │ ██                                  │  10 ms │
│ Echo Removal & Speech Gate │ ██████                              │  30 ms │
│ Incremental Speech-to-Text │ ██████████████                      │  70 ms │
│ Tier-1 Local Reflex Start  │ ████████████                        │  60 ms │
│ Incremental Voice Output   │ █████████                           │  45 ms │
├────────────────────────────┼─────────────────────────────────────┼────────┤
│ TOTAL LOCAL REFLEX         │ ███████████████████████████████████ │ 215 ms │
│ HUMAN CONVERSATION CEILING │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │ 250 ms │
└────────────────────────────┴─────────────────────────────────────┴────────┘

2. SUB-100ms BARGE-IN GATE & HEARD-WORD MEMORY ROLLBACK
┌────────────────┐   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
│ A. ECHO SUB    │──►│ B. STAGE 1     │──►│ C. STAGE 2     │──►│ D. ROLLBACK    │
│ Subtract own   │   │ (<10ms onset)  │   │ (~35ms verify) │   │ Find exact     │
│ speaker audio  │   │ Smooth fade    │   │ Cough -> resume│   │ heard word &   │
│ from live mic  │   │ mute (no pop)  │   │ Voice -> P0 cut│   │ erase unsaid   │
└────────────────┘   └────────────────┘   └────────────────┘   └────────────────┘

HEARD-WORD ROLLBACK TIMELINE:
  JARVIS GENERATED : [ "I finished scanning the report and..." | "...found 3 bugs." ]
  USER INTERRUPTS  : ────────────────────────────────────────▲ "Skip to pricing."
  KEPT IN MEMORY   : [ "I finished scanning the report and..." ]  (unsaid tail pruned)
```

### 1.1 Why Sub-250ms Response Physics Matters
In natural human conversation, the pause between one speaker finishing and the other starting averages around **200 to 250 milliseconds**. When an AI waits two or three seconds before answering, the human brain stops treating it as a collaborator and starts treating it as a slow machine.

To hit human-speed turn-taking without depending on any single vendor, the voice layer operates as a **streaming pipeline** rather than a wait-until-finished chain:
1. **Continuous Low-Latency Sound Capture:** Audio arrives in tiny fixed frames (a few milliseconds each) rather than waiting for full sentences.
2. **Acoustic Echo Subtraction:** The system subtracts J.A.R.V.I.S.'s own outgoing voice from the microphone signal in real time. This separation lets J.A.R.V.I.S. listen continuously while speaking without hearing himself.
3. **Voice Activity and Turn Endpointing:** A fast speech detector distinguishes your voice from room noise and estimates when you finished a thought versus paused to breathe.
4. **Incremental Speech-to-Text:** Words transcribe continuously as you speak so the final word finishes milliseconds after you stop.
5. **Fast Tier-1 Reflex Start:** Simple answers and immediate acknowledgments begin on local compute within tens of milliseconds. For heavy Tier-2 or Tier-3 jobs, Tier-1 speaks a brief acknowledgment immediately (*"On it — checking the test logs now"*) while deep reasoning starts in parallel.
6. **Incremental Speech Synthesis:** J.A.R.V.I.S. begins speaking the first phrase before the rest of the sentence finishes generating.

### 1.2 How Sub-100ms Interruption (Barge-In) Works
In *Iron Man*, Tony constantly cuts J.A.R.V.I.S. off mid-sentence to steer him. Naive voice systems fail here in two ways: either they ignore you until they finish talking, or they misfire on every cough and background thud.

A reliable barge-in system uses a **two-stage interruption gate** paired with **heard-word memory rollback**:

1. **Stage 1 — Instant Onset Pause (under 10 milliseconds):** A fast energy detector spots a sudden sound above the noise floor after echo subtraction. It immediately applies a brief smooth fade-out to the speaker output (preventing harsh audio clicks) and pauses playback.
2. **Stage 2 — Speech Confirmation (roughly 30 to 40 milliseconds):** A speech classifier evaluates the short audio window.
   - If the sound is a cough, keyboard clack, or door slam, the system unpauses smoothly with zero disruption.
   - If the sound is confirmed human speech, the system fires a **Priority-0 (`P0`) Cancellation Signal** across the Event Bus, stopping active text generation and downstream speech synthesis immediately.
3. **Heard-Word Memory Rollback:** This step separates polished systems from broken ones. Because generation runs ahead of audio playback, J.A.R.V.I.S. often generates three sentences before his voice speaks the first half of sentence one. On barge-in, the voice layer queries the exact audio timestamp played to the speaker, maps it to the exact word you actually heard, and **prunes the unsaid remainder from active conversation memory**. J.A.R.V.I.S. never hallucinates that he told you something you never heard.

### 1.3 Seamless Modality Switching (Voice and Silent Text)
You cannot speak aloud in every environment (meetings, cafes, late nights). Every input source — Laptop microphone, Laptop keyboard, Phone microphone, and Phone touch screen — feeds the **same unified intent stream** and shares one active session thread.

You can begin a complex design discussion by voice at your desk, switch to silent text on your Laptop during a call, and finish with a quick voice confirmation on your Phone while walking outside. Context never resets when the modality changes.

---

## 2. Live Workspace Awareness (How J.A.R.V.I.S. Sees Your Work)

```text
HOW J.A.R.V.I.S. SEES YOUR WORKSPACE (4-STAGE PERCEPTION FUNNEL)

                                 ┌──────────────────────┐
                             ┌──►│ 3A. STRUCTURAL TREE  │──┐
┌────────────┐ ┌───────────┐ │   │ Exact text & focus   │  │ ┌────────────────┐
│ 1. ACTIVE  │►│ 2. CHANGE │─┤   └──────────────────────┘  ├►│ 4. LOCAL       │
│ WORKSPACE  │ │    GATE   │ │   ┌──────────────────────┐  │ │ PRIVACY SHIELD │
│ Screen &   │ │ Static=0% │ └──►│ 3B. VISUAL READER    │──┘ │ Masks secrets, │
│ phone ctx  │ │ Changed   │     │ Charts, diagrams     │    │ logins & banks │
└────────────┘ └───────────┘     └──────────────────────┘    └───────┬────────┘
                                                                     ▼
┌──────────────────────────────────────┬──────────────────────────────────────┐
│ GLANCE MODE (Default — Zero Clutter) │ INSPECT MODE (On-Demand — Live View) │
├──────────────────────────────────────┼──────────────────────────────────────┤
│ ● 2 Workers Live | Res 70% | Test OK │ > Worker 1: Analyzing pricing diff.. │
│ [Expand] [Mute] [1 Pending Approval] │ > Worker 2: All 14 tests passing     │
│                                      │ ! Taint Alert: External email draft  │
│ Never steals focus or blocks typing  │ [Voice Steer] [Pause] [Approve][KILL]│
└──────────────────────────────────────┴──────────────────────────────────────┘
```

Constantly streaming full high-resolution screenshots to a heavy vision model wastes compute, drains battery, and leaks sensitive data. J.A.R.V.I.S. sees your digital workspace through a **four-stage perception funnel**.

### 2.1 Stage 1 — Change-Gated Observation
When your screen is static, perception consumes **zero reasoning compute**. The system monitors lightweight window-focus changes and pixel-change regions. Only when you switch windows, scroll, receive an error, or explicitly ask *"look at this"* does the system capture the changed area.

### 2.2 Stage 2 — Dual-Channel Grounding (Structure + Vision)
Screens contain two distinct kinds of information. Vision alone misreads tiny text and wastes compute. Text trees alone miss charts and diagrams. The perception layer fuses both:
- **Channel A — Structural Interface Tree (Primary):** Reads exact window titles, active text buffers, buttons, tabs, and focused input fields directly from the operating system accessibility structure. This channel is fast, exact, and requires no visual guessing.
- **Channel B — Visual and Diagram Reader (Targeted Fallback):** Invoked strictly on cropped regions where structural text does not exist — charts, images, design mockups, scanned documents, or non-standard graphical windows.

### 2.3 Stage 3 — Local Privacy Shield (Mandatory Before Escalation)
Because workspace perception sees everything on your screen, **privacy filtering runs strictly on-device on Tier-1 local compute** before any frame or text leaves your Laptop:
- Detects password fields, secret keys, private-browsing windows, banking portals, and user-defined blackout applications.
- Masks sensitive strings or blocks external transmission entirely.
- Enforces an instant **Privacy Pause** toggle (on both Laptop and Phone) that stops all screen reading and microphone listening immediately with a clear visual indicator.

---

## 3. Unified Live-Watch HUD (Laptop Overlay + Phone Companion)

When J.A.R.V.I.S. dispatches background workers or external specialist harnesses, blind waiting destroys trust. You must be able to see what your agents are doing live without losing focus on your own work.

Instead of rendering raw video streams across devices, the Laptop publishes a lightweight **semantic HUD state stream** (structured status updates, active steps, progress bars, file diffs, and pending approvals). Both your Laptop overlay and your Phone companion display this same stream in two modes:

| HUD Mode | When Used | What It Shows | Operator Controls |
|---|---|---|---|
| **Glance Mode** *(Default)* | During active deep work or mobile walking | Compact non-intrusive status strip: count of active workers, current phase, elapsed time, and urgent approval badge if needed. Never steals keyboard focus. | Expand to Inspect, Mute Voice, or Quick Approve. |
| **Inspect Mode** *(On-Demand)* | When reviewing live work, debugging, or approving complex changes | Full live step-by-step worker log, file diffs, research summaries, confidence warnings, and untrusted-input taint alerts. | Live Voice Barge-In, Text Steer, Pause, Approve, Reject, or Hard Kill-Switch. |

---

**Previous Volume:** [[01-Productivity/2-Projects/Active/P-03-JARVIS/01-Master-Architecture-and-2-Device-Topology|01 — Master Architecture & 2-Device Topology]] · **Next Volume:** [[01-Productivity/2-Projects/Active/P-03-JARVIS/03-Three-Tier-Brain-and-Meta-Orchestrator|03 — 3-Tier Brain & Meta-Orchestrator]]
