---
title: "Oration Apps Stack"
aliases:
  - B-07 Oration Apps Stack
  - Ideal Oration Software Blueprint
  - Oration Software Spec
type: build
id: B-07
status: active
horizon: week
lane: build
priority: P1
gate: "Day-1 MVP (4-6h max), then strict anti-coding-escape lock outside 120m speaking blocks"
source_hub: "[[01-Productivity/5-Skills/Oration/README|Oration]]"
next: "Build the 4-slice Day-1 MVP from the Software Blueprint below and immediately record DAY-01-BASELINE.mp4"
created: 2026-11-19
updated: 2026-12-16
---

[[01-Productivity/README|01-Productivity]] › [[01-Productivity/2-Projects/Builds/README|09 BUILDS]] › **B-07 Oration Apps Stack**

# Oration Apps Stack

**What it is:** The local-first Oration trainer: spoken SRS, `120 m` wave timer and camera studio, local acoustic analysis, locked bottom-up review, and blind A/B export. This note is now the canonical software specification for the Oration sub-domain.

**Activation gate:** Ship the `4–6 h` Day-1 MVP from the blueprint below. All later upgrades run strictly outside the daily `120 m` speaking block. If coding continues for `3+` days with `0` logged speaking reps, freeze coding for `7` straight spoken days.

## Milestones

- [ ] Build the `4`-slice Day-1 MVP from the Software Blueprint below (Spoken SRS + Auto-Injector, `120 m` Wave and Camera Studio, local Whisper + `> 250 ms` pause linter, locked Bottom-Up AAR + Countable AI Audit).
- [ ] Record `DAY-01-BASELINE.mp4` and log Day 1 in [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/01-Practice-Design-and-Regimen|07.01 Practice Design & Regimen]].
- [ ] Defer the AI Voice Simulator and Blind A/B exporter until the scheduled Week-2 and Week-4 upgrades.

## Canonical Links

- [[01-Productivity/5-Skills/Oration/README|Oration Sub-Domain Hub]]
- [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/01-Practice-Design-and-Regimen|07.01 Practice Design & Regimen]]
- [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/02-Measurement-Rubric-and-Blind-Verification|07.02 Measurement, Rubric & Blind Verification]]
- [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/03-Mastery-Roadmap-Gates-and-Maintenance|07.03 Mastery Roadmap, Gates & Maintenance]]
- [[01-Productivity/5-Skills/S-01 Oration and Sales|S-01 Oration and Sales]]

## Log

- 2026-11-19: wired into the `BUILDS` registry.
- 2026-12-09: replaced the `LexiFlow` track with the canonical Oration software blueprint.
- 2026-12-16: blueprint moved here from `5-Skills/Oration/04-Ideal-Oration-Software-Blueprint.md` during the Oration sub-domain rewrite. This note is now the single source for the software spec.

---

## Software Blueprint
This file specifies the exact software architecture for mastering **Thought Articulation**, **Huge Situational Active Vocabulary (`2,000–2,500` active words/year)**, and **Phenomenal Oration** inside one unbroken **`120-minute` daily block**. Every feature enforces a verified law from [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/01-Practice-Design-and-Regimen|07.01 Practice Design & Regimen]] and [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/03-Mastery-Roadmap-Gates-and-Maintenance|03 Mastery Roadmap, Gates & Maintenance]].

> [!warning] Day-1 MVP Cutline and Anti-Coding-Escape Lock (`6.35`)
> Build ONLY the `4–6 hour` **Day-1 MVP** (Section 4) on Day 1 so you start recording and speaking immediately. Defer Phase-2 polish to dedicated software windows strictly *outside* your `120 m` daily speaking block. If code commits occur on `3` consecutive days with `0` logged speaking sessions, freeze all coding immediately for `7` straight logged speaking days.

---

## 1. Ten Non-Negotiable Learning-Science Invariants (Hard-Coded)

Generic flashcard and AI chat apps fail because they permit passive tapping, synonym cramming, skipped reviews, and ego-flattering verdicts. The ideal software makes bad practice structurally impossible:

| # | Cognitive / CIA Law | Hard Software Constraint |
| :---: | :--- | :--- |
| **1** | **Under-Glass Lock (`CIA-092/155`, `Maie & Uchihara 81%`)** | The card reveal button stays disabled until the microphone records an original spoken sentence (`>= 2.0 s` speech audio) and logs speech-onset latency (`<= 3.0 s` target). |
| **2** | **Anti-Synonym Blocking (`Brunmair g = -0.39`, `Nakata 2019`)** | The daily new-word queue builder rejects any second new item sharing a `synonym_cluster_id` in the same session. Contrast pairs interleave only *after* `D3` encoding. |
| **3** | **Queue Circuit Breaker (`CIA-143`, `C13`, Simulated Math)** | If `due_count > 90` (or during `W5` / `W12` / `Emergency` / `Maintenance` modes), the app locks `new_daily_intake = 0` until `due_count <= 65` (calibrated for `8–10` new/day inside a `25 m` cold spoken slot). |
| **4** | **Two-Track Graduation + Overnight SWS Gate (`Cepeda`, `Newbury`, `2.52`)** | New items encode in Wave 4B (`encoded_date = today_local`) and unlock for `D1` cold retrieval ONLY on a later local calendar day after sleep (`g = 0.98`). `P` items graduate at `6` clean spoken recalls (`D1->D2->D5->D12->D30->D75`) AND `>= 1` live Wave-2 hit. `C/U` items graduate at `10` clean recalls (`D1->D2->D3->D5->D10->D20->D35->D56->D90->D150`) AND `>= 1` live hit. Items reaching final step with `0` live hits hold in `pending_transfer`. Both tracks keep `D240/D365` maintenance. |
| **5** | **Wave-1 -> Wave-2 Load-Aware Transfer Forcing (`2.52`)** | At the end of Wave 1 (via session checkpoint), the app pins `3–5` freshly retrieved `D1–D12` post-sleep words onto the Wave 2 HUD for structured Spine/Definition/Brief drills (`0` forced during `Zero-Translation`, `1–3` `D5–D35` or `0` during `S3`/Whole-Task drills), verifies spontaneous use in Wave 2 transcripts, and increments `live_transfer_hits`. |
| **6** | **Forced `8 m` Mid-Block Reset (`Sun 2021`, `Ericsson`)** | At minute `60`, the app locks the recording studio and displays a clean `8:00` countdown screen ("Stand up, walk, zero screens") before unlocking Wave 3. |
| **7** | **Forced `60 s` `4/3/2` Correction Lock (`Tran & Saito 2021`)** | Between `4:00 -> 3:00` and `3:00 -> 2:00` runs, the timer cannot start the next run until a `60 s` lock completes (drilling `1–2` broken phrases aloud `3x` before the next pass). |
| **8** | **Mandatory Bottom-Up AAR Gate (`TC 25-20`, `Southwick 5.1x`)** | The Countable AI Audit tab stays locked until the user plays the clip at `1.0x` and submits all `5` lines of the Bottom-Up Self-AAR. |
| **9** | **No Hallucinated Human Scores (`2.0`, `CIA-252`, `OSS 1948`)** | AI audits score strictly `/16` countable items (`N/A`-scaled) with mandatory verbatim quotes. AI Voice Simulator sessions carry a permanent `SIMULATED` badge and are database-blocked from counting toward Blind Human Gates (`/20`). |
| **10** | **Scaffold Guillotines and Leech Rewrite (`Kalyuga`, `CIA-092`)** | Fluency stem overlays disable automatically on Day 29+, and outline/completion cards disable automatically on Day 40+ (Week 6 Friday Zero-Notes Test onward). Any vocab card with `>= 30%` miss rate (`>= 5` reps since last rewrite) moves to a mandatory Cue Rewrite queue that resets its post-rewrite counters. |

---

## 2. Core `6`-Module System Architecture

```mermaid
flowchart TD
    UI["Local Web UI (React + Vite)\n120m Wave Orchestrator & Camera HUD"] --> API["Python 3.14 FastAPI Backend"]
    API --> M1["M1: Spoken SRS + Auto-Injector\nA/P/C/U · 8 Arenas · D1-D365"]
    API --> M2["M2: Camera & Drill Studio\nWave Timer · 4/3/2 Lock · Interrupts"]
    API --> M3["M3: Local Acoustic Pipeline\nfaster-whisper + Silero VAD (>250ms)\nDeterministic Bans 1-4 Linter"]
    API --> M4["M4: 1.0x Playback & AAR Gate\nLocked AI Audit (/16) + Re-Record"]
    API --> M5["M5: Month-1 AI Voice Simulator\nSIMULATED Badge · Phase-2 Import"]
    API --> M6["M6: Blind A/B Exporter & Decay\nRandomized Clips + Monthly Probes"]
    M1 & M2 & M3 & M4 & M5 & M6 --> DB[("SQLite Database +\nC:\\Oration\\Recordings\\")]
```

### Module 1 — Two-Track Cold Spoken SRS Engine (`Wave 1: 25 m` Retrieval + `Wave 4B: 6 m` Encoding)
- **`A/P/C/U` Triage Studio:** Fast keyboard triage (`A` skip, `P` passive target `70%`, `C` confusable contrast `20%`, `U` unknown `<= 10%`) tagged across the **8 Situational Arenas** (`02` Section 4) and `5` Layers (`L1–L4`).
- **High-Constraint Card Front:** Displays strictly `[Real-Life Situation + Exact Distinction Boundary + Taboo Simple Word]`. Never displays dictionary definitions or native-language translations. Optional `CIA-099` visual hook field applies only to `U` items on Reps `0–2` and hides automatically at Rep `3`.
- **Spoken Verification & Error Branching:** Captures mic audio, times speech onset (`> 3.0 s` auto-flags hesitation), runs instant local Whisper check to confirm the target word was spoken inside a fresh `12–20 w` sentence (blocking repeat of the stored anchor sentence), and requires diagnostic miss tags (`a` forgot, `b` blurred contrast, `c` hesitated, `d` near-miss).
- **Overnight SWS Encoding & Auto-Injector:** Wave 4B encodes `8–10` blocked queued items (`status = 'learning'`, `encoded_date = today_local`, `next_due_date = tomorrow_local`) so they appear for `D1` cold retrieval only after overnight sleep. At the end of Wave 1, the Auto-Injector pins `3–5` freshly retrieved `D1–D12` words into Module 2's live speaking HUD (load-aware per Invariant `5`) and updates `live_transfer_hits` automatically when Module 3 detects natural use.

### Module 2 — `120-Min` Wave Orchestrator and Camera Drill Studio (`Waves 2 & 4`)
- **Single-Block State Machine:** Drives the exact sleep-consolidated `120 m` runbook (`3m -> 25m Cold Vocab -> 32m Peak Camera -> 8m Reset -> 30m Review -> 12m 4/3/2 -> 10m Encode & Stage`), the Month-2+ `live_room` `120 m` Weekday Swap (`2m -> 25m -> 45m Live -> 8m Reset -> 30m AAR -> 10m Encode`), plus `60 m` / `30 m` / `15 m` / `2 m` / `maintenance` modes.
- **Media Capture:** Records synced webcam + microphone directly to `C:\Oration\Recordings\YYYY-MM-DD_HHMM_drill_S#.mp4` via WebRTC MediaRecorder + `ffmpeg` remuxing.
- **Phase-Gated Drill Engines:**
  - *Phase 1:* Blocked `Zero-Translation`, `Definition Supply`, `4/3/2` same-topic with mandatory `60 s` correction locks, and `5 m` light prosody timer.
  - *Phase 2:* `ABABAB` zero-filler prompt alternator, Stage 2 Completion Cards (auto-disabled Day 40+), `Compression`, *Copia*, `8-Head Chreia`, and `12`-Objection Ventriloquy deck.
  - *Phase 3:* Random Interleaving shuffler, random **`35–55 s` Hostile Interruption Pop-Up** (`A7` repair), `0:45` Deliberate Script Deviation trigger, `3:00` CIA Executive Brief countdown, `15`-Fallacy `5 s` shot-clock, and `8–10 m` Whole-Task Reassembly mode.

### Module 3 — Local Acoustic and Disfluency Telemetry Pipeline (Zero Cloud Cost)
- **Disfluency-Preserving Transcription:** Runs local `faster-whisper` (`small.en` or `medium.en` with word-level timestamps) using an explicit disfluency-preserving prompt (`"Umm, uh, like, you know, I mean, sort of, kind of..."`) so fillers are never stripped.
- **Objective `> 250 ms` Pause Classifier:** Combines Silero VAD silence segments (`>= 250 ms`) with Whisper word/punctuation timestamps to separate **mid-clause silent pauses** (target `<= 2.5 / 100 w`, `r = -.59`) from deliberate **clause-boundary pauses**.
- **Deterministic Hygiene Linter (Zero LLM Guesswork):** Computes WPM, mean/median words per sentence, claim latency (words before first main clause), Wave-1 target-word hit detection, `300`-word formulaic chunk ratio helper, and exact regex flagging for **Ban 1 (`30` `A10` words)**, **Ban 2 (Kent/modifiers on `"possible"` / missing `"because"`)**, **Ban 3 (`15` `CIA-005` clichés)**, and **Ban 4 (nominalizations and litotes)**.

### Module 4 — Mandatory `1.0x` Playback, Bottom-Up AAR Gate and Countable AI Auditor (`Wave 3: 30 m`)
- **Interactive `1.0x` Timeline:** Locks default playback speed at `1.0x` and marks every `> 250 ms` mid-clause freeze, Ban `1–4` slip, and Wave-1 target word hit directly on the video scrub bar.
- **Locked AI Gate:** Keeps the LLM audit panel collapsed until the user types all `5` lines of the Bottom-Up Self-AAR (`03` Section 5).
- **Countable-Only LLM Adapter:** Sends the verbatim transcript + Module 3's deterministic metrics to an OpenAI-compatible endpoint (supporting local/hosted **`Qwen3 80B`** or frontier models) using `03` Section 5's exact prompt, parsing the `/16` `N/A`-scaled rubric, verbatim evidence quotes, top `3` rewrites, and tomorrow's `1` fix.
- **Surgical Re-Record Loop:** Offers a one-click `Re-Record Worst 60 s` button directly beside the playback player and logs each clean fix as a counted **Error-Correction Event**.
- **AI-vs-Human Calibration Tracker:** Logs monthly dual-scored clips and raises an alert whenever AI and Human diverge by `> 2` points.

### Module 5 — Month-1 AI Voice Simulator and Month-2+ Live Arena Bridge
- **Month-1 Voice Sparring:** Push-to-talk / VAD turn-taking voice loop using local Whisper -> LLM skeptical interlocutor (`Qwen3 80B` / API) -> low-latency local TTS (`Kokoro` / `Piper`). Permanently displays a **`SIMULATED`** banner and never unlocks human certification gates.
- **Month-2+ Live Import:** Imports external `Agora Speakers` / Discord / Zoom audio files straight into Module 3 & Module 4 for `1.0x` AAR auditing and supports `20+10` Revise-and-Re-Brief timing.

### Module 6 — Calibrated Blind A/B Exporter and Decay Scheduler
- **Blind Human A/B Pack:** Selects `DAY-01-BASELINE.mp4` and the current audit clip, strips filenames and metadata, randomizes order as `Clip_A.mp4` / `Clip_B.mp4`, generates the printable `4`-item written anchor card, and records the listener's blinded `4/4` Comparative and `4/4` Cold Content Recall scores before revealing which clip won.
- **Automated Decay Probes (`2.95`, `CIA-184`):** Triggers a monthly `20`-item blind spoken vocab probe (`< 80%` regresses missed `A` items to `D1`) and flags `2` consecutive monthly speaking score drops for an automatic `2`-week tune-up.

---

## 3. Build-Ready Local Windows Stack and SQLite Data Schema

### Local-First Technical Stack (Zero SaaS Lock-In)
- **Backend:** Python `3.14` + `FastAPI` + `uvicorn` + `SQLite` (`WAL` mode, single local file `C:\Oration\oration.db`).
- **Frontend:** `React` + `Vite` + `TypeScript` (runs locally at `http://127.0.0.1:5173`, clean dark zero-distraction studio UI).
- **Audio / Video Engine (Python `3.14` Windows Wheel-Safe):** Browser `MediaRecorder` API -> `ffmpeg` (WAV extraction) + `silero-vad` via lightweight `onnxruntime` (never full PyTorch) + `faster-whisper` (local GPU/CPU). **Day-1 Wheel Escape Hatch:** If `faster-whisper` (`ctranslate2`/`av`) lacks a prebuilt Python `3.14` Windows wheel during the `4–6 h` MVP window, call prebuilt `whisper-cli.exe` (`whisper.cpp`) via `subprocess` (or isolate the audio worker in a Python `3.12` venv) so Day-1 shipping never stalls on C++ compilation.
- **LLM Adapter:** Single OpenAI-compatible client module (`llm_client.py`) configured via `.env` (supports local `llama-server` / hosted **`Qwen3 80B`** or any OpenAI-compatible endpoint) with strict JSON schema validation on audit responses.

### Core SQLite Schema (`C:\Oration\oration.db`)

```sql
CREATE TABLE program_state (
    id INTEGER PRIMARY KEY CHECK (id = 1),
    start_date TEXT NOT NULL,                                -- local YYYY-MM-DD
    current_phase INTEGER NOT NULL DEFAULT 1 CHECK (current_phase IN (1,2,3,4)), -- 1-3 = Months 1-3, 4 = Months 4+ Compounding/Maintenance
    stem_guillotine_active INTEGER NOT NULL DEFAULT 0,       -- auto 1 on Day 29+
    outline_guillotine_active INTEGER NOT NULL DEFAULT 0,    -- auto 1 on Day 40+ (Week 6 Friday onward)
    intake_frozen INTEGER NOT NULL DEFAULT 0,                -- auto 1 when due > 90 until due <= 65
    coding_freeze_until TEXT
);

CREATE TABLE vocab_items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    term TEXT NOT NULL UNIQUE,
    layer TEXT NOT NULL CHECK (layer IN ('L1','L2','L3','L4')),
    arena TEXT NOT NULL,
    triage_track TEXT NOT NULL CHECK (triage_track IN ('A','P','C','U')), -- immutable original track
    status TEXT NOT NULL DEFAULT 'queued' CHECK (status IN ('skipped_known','queued','learning','pending_transfer','maintenance')),
    synonym_cluster_id TEXT,
    situation_cue TEXT,                                      -- required non-null on Wave 4B encode
    contrast_boundary TEXT,                                  -- required non-null on Wave 4B encode
    taboo_simple_word TEXT,                                  -- required non-null on Wave 4B encode
    anchor_sentence TEXT,                                    -- required non-null on Wave 4B encode
    visual_hook TEXT,                                        -- optional U-only Reps 0-2, hidden at Rep 3
    target_graduation_reps INTEGER CHECK (target_graduation_reps IS NULL OR target_graduation_reps IN (6, 10)),
    step_index INTEGER NOT NULL DEFAULT 0 CHECK (step_index BETWEEN 0 AND 10), -- 0=encoded awaiting D1; 1..6 (P) or 1..10 (C/U)
    maintenance_step INTEGER NOT NULL DEFAULT 0 CHECK (maintenance_step IN (0, 1)), -- 0=D240, 1=D365 recurring
    encoded_date TEXT,                                       -- local YYYY-MM-DD set in Wave 4B (NULL while queued/skipped)
    next_due_date TEXT,                                      -- local YYYY-MM-DD
    total_reps INTEGER NOT NULL DEFAULT 0,
    total_misses INTEGER NOT NULL DEFAULT 0,
    reps_since_rewrite INTEGER NOT NULL DEFAULT 0,           -- resets to 0 on cue rewrite
    misses_since_rewrite INTEGER NOT NULL DEFAULT 0,         -- resets to 0 on cue rewrite
    live_transfer_hits INTEGER NOT NULL DEFAULT 0,           -- >= 1 required before maintenance graduation
    is_leech INTEGER NOT NULL DEFAULT 0,                     -- auto 1 if reps_since_rewrite >= 5 and miss_rate >= 0.30
    created_at TEXT NOT NULL
);

CREATE TABLE vocab_reviews (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    vocab_item_id INTEGER NOT NULL REFERENCES vocab_items(id),
    reviewed_at TEXT NOT NULL,
    onset_ms INTEGER NOT NULL,
    spoken_transcript TEXT NOT NULL,
    passed INTEGER NOT NULL CHECK (passed IN (0, 1)),
    miss_code TEXT CHECK (miss_code IS NULL OR miss_code IN ('a','b','c','d')),
    audio_path TEXT
);

CREATE TABLE sessions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_date TEXT NOT NULL,                              -- local YYYY-MM-DD
    mode TEXT NOT NULL CHECK (mode IN ('120m','live_room','60m','30m','15m','2m','maintenance')),
    phase INTEGER NOT NULL CHECK (phase IN (1,2,3,4)),
    sleep_hours REAL NOT NULL,
    target_variable TEXT NOT NULL,
    pass_bar TEXT NOT NULL,
    feedback_source TEXT NOT NULL,
    reset_completed INTEGER NOT NULL DEFAULT 0,
    error_fixes_count INTEGER NOT NULL DEFAULT 0,
    target_words_json TEXT NOT NULL DEFAULT '[]',            -- populated at end of Wave 1 via checkpoint
    created_at TEXT NOT NULL
);

CREATE TABLE recordings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id INTEGER NOT NULL REFERENCES sessions(id),
    drill_name TEXT NOT NULL,
    stakes_level TEXT NOT NULL CHECK (stakes_level IN ('S0','S1','S2','S3')),
    is_simulated INTEGER NOT NULL DEFAULT 0,                 -- 1 = AI Voice Sim (blocked from Human Gates)
    media_path TEXT NOT NULL,
    duration_sec REAL NOT NULL,
    transcript TEXT,
    wpm REAL,
    median_sentence_words REAL,
    claim_latency_words REAL,
    formulaic_ratio REAL,
    mid_clause_pauses_per_100w REAL,
    fillers_per_100w REAL,
    ban_hits_json TEXT,
    target_words_hit_json TEXT,
    created_at TEXT NOT NULL
);

CREATE TABLE aar_audits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    recording_id INTEGER NOT NULL UNIQUE REFERENCES recordings(id),
    self_aar_target TEXT NOT NULL,
    self_aar_timestamp TEXT NOT NULL,
    self_aar_root_cause TEXT NOT NULL,
    self_aar_honesty TEXT NOT NULL,
    self_aar_next_fix TEXT NOT NULL,
    ai_solo_score_16 REAL,
    ai_audit_json TEXT,
    surgical_rerecord_path TEXT,
    human_shared_score_16 REAL,
    human_total_score_20 REAL,
    created_at TEXT NOT NULL
);

CREATE TABLE blind_verdicts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    baseline_recording_id INTEGER NOT NULL REFERENCES recordings(id),
    current_recording_id INTEGER NOT NULL REFERENCES recordings(id),
    listener_label TEXT NOT NULL,
    comparative_score_4 INTEGER NOT NULL CHECK (comparative_score_4 BETWEEN 0 AND 4),
    content_recall_score_4 INTEGER NOT NULL CHECK (content_recall_score_4 BETWEEN 0 AND 4),
    rubric_reason TEXT NOT NULL,
    passed INTEGER NOT NULL CHECK (passed IN (0, 1)),
    created_at TEXT NOT NULL
);

CREATE TABLE decay_probes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    probe_date TEXT NOT NULL,
    vocab_probe_pct REAL NOT NULL,
    speaking_probe_verdict TEXT NOT NULL CHECK (speaking_probe_verdict IN ('Better','Equal','Drop')),
    tuneup_triggered INTEGER NOT NULL DEFAULT 0
);
```

- **State Transition Rule (`vocab_items`):** Triage inserts `'A'` as `status = 'skipped_known'` (`target_graduation_reps = NULL`) and `'P'`/`'C'`/`'U'` as `status = 'queued'` (`target_graduation_reps = 6` for `'P'`, `10` for `'C'/'U'`). Wave 4B encode validates all `4` cue columns non-null, flips `status = 'learning'`, sets `step_index = 0`, `encoded_date = today_local`, and `next_due_date = tomorrow_local`. Each clean spoken recall increments `step_index` along the track's interval array (`P`: `[1,2,5,12,30,75]`, `C/U`: `[1,2,3,5,10,20,35,56,90,150]`). When `step_index = target_graduation_reps`: if `live_transfer_hits = 0`, set `status = 'pending_transfer'` (repeating the final interval until a live Wave-2 hit occurs). If `live_transfer_hits >= 1`, set `status = 'maintenance'` (`maintenance_step = 0` -> `D240`, then `1` -> `D365` recurring). On any monthly decay probe miss, regress back to `status = 'learning'` with `step_index = 0` (`D1`) while preserving immutable `triage_track`.

### Day-1 MVP REST API Contract (`9` Focused Endpoints)

| Method and Route | Purpose and Enforced Invariant |
| :--- | :--- |
| `POST /api/vocab/triage` | Bulk-ingests `A/P/C/U` items (`skipped_known` or `queued`) tagged by layer and arena (`0` items leaked into Wave 1 until Wave 4B encode). |
| `GET /api/vocab/queue` | Returns today's cold due items (`status IN ('learning','pending_transfer','maintenance') AND encoded_date < today_local AND next_due_date <= today_local`), `due_count`, and `intake_frozen` (`> 90` / `<= 65`). |
| `POST /api/vocab/review` | Requires uploaded spoken audio + `onset_ms`, verifies fresh sentence, advances `P` (`6`-step) or `C/U` (`10`-step) or `maintenance` schedule, and flags `is_leech` via `reps_since_rewrite` / `misses_since_rewrite`. |
| `POST /api/vocab/encode` | Wave 4B batch encoder (`8–10` max): blocks when `intake_frozen = 1`, validates non-null cues, rejects duplicate `synonym_cluster_id`, and sets `encoded_date = today_local` and `next_due_date = tomorrow_local`. |
| `POST /api/sessions/start` | Minute `00:00` Pre-Flight Gate: enforces Sleep Gate (`< 6.5 h` -> `15 m` floor), logs `target_variable` + `pass_bar`, and returns active guillotine flags from `program_state`. |
| `POST /api/sessions/{id}/checkpoint` | End of Wave 1: populates `sessions.target_words_json` with `3–5` freshly retrieved post-sleep words (load-aware). Minute `60`: records `reset_completed = 1` before unlocking Wave 3. |
| `POST /api/recordings/analyze` | Saves media to `C:\Oration\Recordings\`, runs `ffmpeg` + Whisper + `onnxruntime` Silero VAD `> 250 ms` pause counter + Bans `1–4` / `claim_latency_words` / `formulaic_ratio` linter + increments `live_transfer_hits`. |
| `POST /api/aar/submit` | Saves mandatory `5`-line Bottom-Up Self-AAR first, then unlocks and calls the countable-only `Qwen3 80B` / OpenAI-compatible `/16` auditor. |
| `POST /api/aar/{id}/rerecord` | Saves `aar_audits.surgical_rerecord_path` for the clean `30–60 s` re-record and increments `sessions.error_fixes_count` (Primary KPI). |

---

## 4. Hard Day-1 MVP Cutline (`4–6 Hours` Max)

Build ONLY these `4` slices on Day 1 so you finish the MVP and immediately record `DAY-01-BASELINE.mp4`:

| Build Slice | Target Time | Exact Day-1 Deliverable |
| :--- | :---: | :--- |
| **Slice 1 — SQLite + Two-Track Spoken SRS** | `90 m` | `program_state` + `vocab_items` + `vocab_reviews` tables, `A/P/C/U` triage route, `synonym_cluster_id` guard, `due > 90 / <= 65` circuit breaker, overnight `encoded_date` gate, `P` (`6`-step) / `C/U` (`10`-step) / `pending_transfer` / `maintenance` scheduler, mic Under-Glass Lock, `a/b/c/d` tagging, and post-rewrite leech reset. |
| **Slice 2 — `120 m` Wave Timer + Camera Recorder** | `75 m` | Guided Wave `1–4` sleep-consolidated timer (+ `live_room` & fallback modes), WebRTC webcam/mic capture saving to `C:\Oration\Recordings\`, Wave-1 checkpoint HUD overlay, forced `8 m` reset screen at min `60`, and `4/3/2` timer with `60 s` correction lock. |
| **Slice 3 — Local Transcription, Pause & Ban Pipeline** | `75 m` | FastAPI endpoint running `ffmpeg` + `faster-whisper` (or `whisper-cli.exe` wheel fallback) + `onnxruntime` Silero VAD `> 250 ms` mid-clause pause counter + deterministic Python linter for Bans `1–4`, `claim_latency_words`, `formulaic_ratio`, and `live_transfer_hits`. |
| **Slice 4 — `1.0x` Playback + Locked AAR Gate + AI Audit** | `60 m` | `1.0x` video player with pause/ban markers, `5`-Line Self-AAR form unlocking the Countable AI Audit button (`Qwen3 80B` / OpenAI-compatible client), Surgical Re-Record endpoint incrementing `error_fixes_count`, and Daily Rep Log view. |

### Explicitly Deferred Until After Day 1 (Build Strictly Outside `120 m` Speaking Blocks)
- **Week 2 Upgrade:** Module 5 Realtime AI Voice Simulator (`Kokoro`/`Piper` TTS turn loop with `SIMULATED` badge) + `35–55 s` random interruption pop-ups.
- **Week 4 Upgrade:** Module 6 One-Click Blind A/B Zip Exporter + written `4`-item anchor card PDF + Monthly Decay Probe dashboard.

---

**Oration Hub:** [[01-Productivity/5-Skills/Oration/README|Oration]] · **Daily Practice:** [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/01-Practice-Design-and-Regimen|07.01 Practice Design & Regimen]] · **Roadmap & Gates:** [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/03-Mastery-Roadmap-Gates-and-Maintenance|07.03 Mastery Roadmap, Gates & Maintenance]] · **Skill Tracker:** [[01-Productivity/5-Skills/S-01 Oration and Sales|S-01]]
