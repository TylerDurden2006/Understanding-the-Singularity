---
title: "Measurement, Rubric and Blind Verification"
aliases:
  - Measurement Rubric and Blind Verification
  - Oration Measurement System
tags:
  - skill
  - oration
  - oration/practice-verification
  - type/topic
type: topic
status: canon
evidence_grade: "[B] / [B:CIA] / [C]"
created: 2026-12-16
updated: 2026-12-16
---

[[01-Productivity/5-Skills/Oration/README|Oration]] › [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/README|07 Practice & Verification]] › **02 Measurement, Rubric & Blind Verification**

# Measurement, Rubric and Blind Verification

**How do you know you are getting better without trusting your own ears alone?**

Self-rating is corrupted by fluency, familiarity, and flattery. External scores can also be gamed or inflated. This note defines the feedback hierarchy, the 20-point rubric, the blind human protocol, the limits of AI auditing, and the eight alarms that force a redesign.

## Why Self-Report Fails

- In the 1966–71 CIA verification audit, about `75%` of employees who claimed oral proficiency declined to take the exam (`CIA-252`). A claimed skill was not treated as usable until tested.
- Eight alumni of a celebrated audio method failed blind oral testing (`0/8`, `CIA-254`).
- Smooth delivery produces a fluency halo: listeners infer knowledge from confidence. Separate **what was said** from **how it sounded**.
- Self-ratings drift toward recent performance and mood. That is why every formal decision uses a recorded clip and a second listener.

## The Five-Level Feedback Hierarchy

1. **Reality:** Did the listener understand, decide, or change their mind?
2. **Trained human:** a coach or calibrated debate judge, when available.
3. **Calibrated blind human listener:** the certification source. Hears randomized clips with a written anchor card.
4. **Bottom-up self-AAR:** the learner watches at `1.0x` and fills five lines before opening AI.
5. **Countable AI audit:** checks counts and bans only. It never scores warmth, charisma, listening, or humour.

> [!warning] AI Is a Linter, Not a Judge
> An AI auditor can count words, pauses, vague phrases, and sentence length. It cannot reliably hear warmth, status, room awareness, or trust. A `SIMULATED` AI voice session never counts toward a human gate.

## The 20-Point Rubric

### Counted Metrics (Nine Objective Inputs)

| Metric | Target |
| :--- | :--- |
| Mid-clause silent pauses over `250 ms` | `<= 2.5 / 100 w` by Day 84; `<= 2.0` by Month 12 |
| Fillers | `<= 3 / 100 w` conversational; `<= 1 / 100 w` formal as a stretch target |
| Words per minute | `140–170` conversational; `125–150` formal or stage |
| Median sentence length | `9–14` words |
| Claim latency | Core claim within `5 s` and `25` words (`< 20` words preferred) |
| `A10` vague words | `0` |
| Probability or bestiary slips | `0` |
| Topic changes after an objection | `0` |
| Formulaic ratio | `20%–30%` on a `300`-word clip |

### Solo / AI Countable Score (`8` Items, `0–2` Each)

Each item scores `0` (absent), `1` (partial or flawed), or `2` (clean). Items marked `N/A` are removed from the denominator.

1. **Claim** (`F2`): early, falsifiable, under 20 words.
2. **Mechanism** (`F3`): clear cause-to-effect path.
3. **Quantity or Concrete Grounding** (`F4`): example or sourced number with unit, source, date, range.
4. **Concession** (`F5`): clean steelman of the true part; `N/A` if non-adversarial.
5. **Refutation** (`F6`): attacks the broken premise; `N/A` if non-adversarial.
6. **Repair** (`F8`): one-clause grammatical fix; `N/A` if no error or interruption.
7. **Landing / Ask** (`F7`): short closing line or dated next step.
8. **Precision and Hygiene** (`F1`): exact distinctions, zero Bans 1–4 slips, median 9–14 words.

**Normalized Solo Score:** `(Earned ÷ Applicable Max) × 16`.

### Human-Only Items (`+4`)

Items 9 and 10 are scored only by a human listener or by a human-rated recording:

9. **Vocal delivery, intelligibility, and pause control.**  
10. **Room presence, perceptible listening, and congruence.**

Total human score: `/20`. The solo ceiling is intentionally lower than the human ceiling; do not self-award the human items.

## Blind Human A/B Protocol

The blind check compares `DAY-01-BASELINE` with a current clip. The listener must not know which is which.

1. **Select clips:** same task type and roughly the same duration. Do not compare a rehearsed capstone against a cold baseline unless the capstone is also cold.
2. **Strip identifiers:** rename to `Clip_A.mp4` and `Clip_B.mp4`; remove metadata. Randomize order with a coin flip.
3. **Give the listener the written anchor card before playback.** Do not explain what you hope they hear.
4. **Play each clip once.** Ask for the comparative card and the cold recall card.
5. **Record verbatim reason.** A score without a reason is not usable feedback.

### Comparative A/B Card (`0–4`)

- Clarity: could you follow every main point?
- Pauses and composure: did the speaker sound steady rather than frozen?
- Word precision: were the words exact rather than vague?
- Want to keep listening: did the speaker hold attention?

### Cold Content Recall Card (`0–4`)

Play the current clip once, then ask the listener to recall:

- Claim
- Mechanism
- Example or number
- Conclusion

The listener scores each recalled item `0` or `1`.

### Pass Bars

- **Day 28:** blind listener chooses the current clip at least `3/4` times with a rubric-matched reason.
- **Day 84 capstone:** Dual `4/4`: current clip wins `4/4` comparative items and `4/4` cold recall items.
- **Month 12:** at least `17/20` on the human score across calm and pressure conditions.

## Countable AI Audit Rules

If an AI audit is used:

- Provide the verbatim transcript and audio measurements. Keep every filler and false start.
- Ask only for countable items, ban hits with quotes, and the eight-item N/A-scaled rubric.
- Require a verbatim quote for every score below two.
- Do not ask it to rate warmth, charisma, humour, status, or listening.
- Run a **monthly calibration:** compare the AI's `/16` with a human's `/16` on the same clip. If the gap exceeds two points, trust the human and tighten the prompt.
- AI feedback generates tomorrow's target variable. It does not certify a gate.

## Acoustic Measurement

- **Mid-clause pause rate:** count silent intervals over `250 ms` that fall inside a clause, divide by words, multiply by `100`. Use a consistent transcription method and a quiet recording.
- **Boundary pauses:** deliberate pauses between clauses are not faults.
- **Fillers:** count *um*, *uh*, *like*, *you know*, and false starts separately from silent pauses.
- **Formulaic ratio:** mark recognised chunks on a `300`-word transcript; divide chunk words by total words.

## The Eight Hard Redesign Alarms

| Alarm | Trigger | Required response |
| :--- | :--- | :--- |
| **F1 Queue avalanche** | `due > 90` | Freeze new intake until `due <= 65` |
| **F2 Recall collapse** | `< 65%` at `D7–D14` or zero live transfer | Cut new words to `5–6/day`; rewrite leeches; force `3–5` post-sleep words into Wave 2 |
| **F3 Acoustic stall** | Pauses not down `>= 30%` by Day 28 | Keep one topic for five days; strict `60 s` correction locks |
| **F4 Long cadence** | Median sentence `> 15` words at Day 28 | Drill Compression and six-word landings for seven days |
| **F5 Cadence erosion** | More than two unrecorded days in a week | Drop to a floor mode until fourteen consecutive recorded days pass |
| **F6 Rubric gaming** | Rubric rises while blind human tests fail | Redesign the drill; the score is measuring the wrong thing |
| **F7 Sleep or escape** | Average sleep `< 6.5 h`, or notes/code replace reps | Emergency floor until sleep recovers; freeze reading or coding for seven speaking sessions |
| **F8 Decay drop** | `< 80%` on monthly probe or two consecutive speaking drops | Return missed items to `D1`; run a two-week tune-up |

## Trackers

### Daily Rep Log

| Date | Block minutes | Error fixes | Wave-1 words used (`3–5`) | Drill and stakes | Solo `/16` | Human `/20` | Root fault and next fix |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: | :--- |

### Weekly Scorecard

| Week | Phase | Pauses `/100 w` | Median words | Error fixes | Live rooms | Solo / Human | Gate result |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |

### AI-vs-Human Calibration Log

| Check | Clip | AI solo `/16` | Human `/16` | Gap | Prompt change |
| :--- | :--- | :---: | :---: | :---: | :--- |

### Monthly Decay Probe Log

| Date | `20`-item blind vocab `%` | `5 min` cold speaking blind verdict | Triggered action |
| :--- | :---: | :---: | :--- |

## Sources and Evidence

- [[03-Knowledge/2-Mind/2-Persuasion-and-Rhetoric/2.25-The-Measurement-Sheet|2.25 The Measurement Sheet]] · [[03-Knowledge/2-Mind/2-Persuasion-and-Rhetoric/2.90-Measurement|2.90 Measurement]]
- [[03-Knowledge/2-Mind/2-Persuasion-and-Rhetoric/2.3-The-Orators-Instrument-Complete|2.3 The Orator's Instrument]] — rubric, rubrics-gaming, and blind testing.
- [[03-Knowledge/2-Mind/2-Persuasion-and-Rhetoric/how to become a master orator|How to Become a Master Orator]] — feedback hierarchy and evidence grades.
- [[03-Knowledge/2-Mind/6-Self-and-Learning/6.73-CIA-Corpus-Index|6.73 CIA Corpus Index]] — oral testing and operational evaluation records.

**Prev:** [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/01-Practice-Design-and-Regimen|01 Practice Design & Regimen]] · **Up:** [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/README|07 Practice & Verification]] · **Next:** [[01-Productivity/5-Skills/Oration/07-Practice-and-Verification/03-Mastery-Roadmap-Gates-and-Maintenance|03 Mastery Roadmap, Gates & Maintenance]]
