---
aliases: [How to get the most work done, Getting the most work done, Maximum output]
tags: [group/operating-principles, topic/productivity]
status: active
created: 2026-11-04
updated: 2026-11-04
---

# How to get the most work done

> A first-principles inventory of every variable between you and finished work that matters — the fixed machine, the inputs you can move, the drugs, the traps, and the arithmetic that keeps the plan honest.

## What this file answers

The question is not "how do I work more hours." Hours are capped, and the cap is lower than most people think: high-grade attention runs out somewhere around two to four hours a day, total output flattens near fifty hours a week, and one night of short sleep subtracts from the next day's capacity with no invoice. The question is: **given a fixed, degrading, serial machine and a finite life, which variables actually change how much finished work comes out the other end, and by how much?**

Everything below is one of three things:

- a **constraint** you cannot remove, only design around;
- a **lever** you can move, with an estimate of its size;
- a **trap** that looks like a lever and is not.

### The accounting identity

Output is multiplicative, not additive. Write it once, then use it as the map for the rest of the file:

$$\text{Output} \;=\; D \;\times\; T_e \;\times\; I \;\times\; C \;\times\; L \;-\; R$$

| Term | Meaning | Moves when you… |
|---|---|---|
| **D** — Direction | Value produced per hour of correct work | choose better tasks; say no |
| **T_e** — Effective time | Clock hours actually available | sleep, health, logistics |
| **I** — Intensity | Quality per hour while working | sleep, stimulants, environment |
| **C** — Continuity | Fraction of hours not lost to switching | single-tasking, interruption firewall |
| **L** — Leverage | Parallel or outsourced capacity | agents, delegation, automation |
| **R** — Rework | Work that has to be done twice | verification, clarity, standards |

Three consequences follow immediately, and they organize everything else:

1. **A zero anywhere zeroes the product.** The best drug stack pointed at the wrong task produces a very efficient zero. The best task list executed in a room full of interruptions produces an expensive zero.
2. **The largest terms are the least discussed.** Direction is unbounded and largely free. Drugs are bounded at roughly 0.1 to 0.3 standard deviations and cost money, sleep, and risk. The field's attention is inverted relative to the arithmetic.
3. **Terms interact.** Sleep multiplies I and T_e. Caffeine raises I and taxes T_e tonight. Leverage raises L and adds to R unless verification is designed in.

### Evidence grades used in this file

| Grade | Means |
|---|---|
| **[Strong]** | Meta-analysis or replicated RCT with a named effect size; vault canon agrees |
| **[Moderate]** | Consistent small trials or one good RCT; direction reliable, magnitude approximate |
| **[Weak]** | Mechanistically plausible, single study, or practitioner claim only |
| **[Est.]** | Arithmetic or reasoning from stated assumptions, not a measured effect |
| **[Canon]** | A rule from your own health system, binding regardless of the research |

Where the vault and the literature disagree, both are stated. Nothing here is softened to make a section flow.

### Roadmap

Part I states the machine's fixed constraints, because every lever is defined by which constraint it relieves. Part II covers the multiplier nobody optimizes: choosing the right work. Part III is the biological floor — sleep, light, movement, food, water, temperature, naps — where the largest measured effects live. Part IV is pharmacology, with effect sizes and honest limits. Part V is attention architecture; Part VI is time; Part VII is the initiation problem; Part VIII is leverage. Part IX is recovery, Part X is the traps and interactions, Part XI applies all of it to your own canon, Part XII describes how to test whether any of it works for you, and Part XIII is the one-page ranked list.

A hurried reader can read the opening, Part II, and Part XIII, then stop. That is the honest 80/20 of this document.

---

## Part I — The machine you are operating

Every lever below is a response to one of these constraints. They are not obstacles to a better system; they *are* the system's specification.

### 1. One operator, not a GPU

The executive level of the brain is a dispatch queue. Despite massive parallel sensory processing, humans can barely attend to more than one object at a time, with at least three serial bottlenecks: the attentional blink, a visual working memory of three to four items, and a serial response-selection stage where even two trivial tasks queue for one output gate (Marois & Ivanoff 2005, *Trends in Cognitive Sciences*; Dux et al. 2006, *Neuron*). **[Strong]**

**What this forbids:** planning a day as if two things can be in progress. There is exactly one operator job active at any moment. Everything else is a hand-off, and every hand-off is paid for in Part I.2.

### 2. The switch tax is charged twice

Switching is not free even when it is fast: executive switching has serial stages whose cost grows with task complexity (Rubinstein, Meyer & Evans 2001). In the field, knowledge workers switch tasks roughly every eleven minutes, and interrupted work resumes on average about twenty-five minutes later, after two or more intervening tasks (Mark, Gonzalez & Harris 2005, *CHI*). People respond to interruption by working faster — at measurably higher stress, frustration, and effort (Mark, Gudith & Klocke 2008). And residue lingers: part of working memory stays assigned to the previous task and degrades the next one, especially when the first was left unfinished (Leroy 2009); writing a concrete ready-to-resume plan before switching substantially reduces it (Leroy & Glomb 2018). **[Strong]**

**The arithmetic [Est.]:** one avoidable interruption per hour at twenty-five minutes of repagination is not a 20% tax, it is a day that never reaches depth. Ten unparked open loops can cost more capacity than the work itself.

### 3. Four slots of working memory

Cowan's consolidation of a century of findings: the core capacity limit is about four chunks, range three to five; Miller's "7 ± 2" was a rhetorical estimate, not a measurement (Cowan 2001, *Behavioral and Brain Sciences*). Expertise compresses the world into fewer, larger chunks, which is why skill feels like magic. **[Strong]**

**What this means operationally:** whatever is visible is queued into those four slots whether you want it or not. A screen with thirty-five tasks spends inhibitory capacity suppressing thirty-four of them every second. Clarity is not a feeling; it is the absence of competing stimuli.

### 4. The metabolic budget is nearly fixed

The brain is 2% of body mass and burns roughly 20% of resting energy, and that budget is remarkably constant across wildly different mental activity; task-evoked increases in total metabolism are small, often under 5% over baseline (Raichle & Gusnard 2002, *PNAS*; Raichle 2010). You cannot buy throughput by "trying harder" in a metabolic sense. **[Strong]**

What does degrade across a heavy day is measurable: a hard ~6-hour cognitive workday raised glutamate-related signal in lateral prefrontal cortex versus an easy day, and the shift toward low-effort, short-term-reward choices tracked it (Wiehler et al. 2022, *Current Biology*). The authors call it correlational, and the regulated substance may not be glutamate. **[Moderate]**

And the old story of willpower as an emptying battery is dead: a registered replication of the ego-depletion paradigm (k = 23, N = 2,141) measured an effect indistinguishable from zero (Hagger et al. 2016, *Perspectives on Psychological Science*). What replaced it is reallocation: fatigue is your brain's computed opinion that another use of effort has better payoff, not an empty tank (Inzlicht & Schmeichel 2012; Kurzban et al. 2013). **[Strong]**

**Consequence:** never plan and execute in the same cognitive window. Planning belongs at the end of the day, when stamina is spent and off-peak cognition is comparatively better at sorting (Part VI.2). Morning peak belongs to execution of yesterday's already-locked decision.

### 5. Initiation is emotionally gated

Procrastination is short-term mood repair: when a task is ambiguous and has no clear first move, the emotion on offer (boredom, anxiety, overwhelm) is traded for something that feels better now (Sirois & Pychyl 2013; Tice, Bratslavsky & Baumeister 2001). Steel's meta-analysis of 691 correlations organizes the drivers into Temporal Motivation Theory:

$$\text{Motivation} = \frac{E \times V}{1 + (\Gamma \times D)}$$

Expectancy (E) is the perceived probability the *next step* succeeds; Value (V) is the worth of the outcome; Impulsiveness (Γ) is distractibility; Delay (D) is the felt distance to payoff (Steel & König 2006; Steel 2007, *Psychological Bulletin*). **[Strong]** Every term is manipulable, which is the entire content of Part VII.

Two corollaries with names: dopamine tracks forward velocity toward a bounded, visible milestone, so vague open-ended work produces negative prediction error and collapsing drive; and when you triage by feeling, urgency beats stated importance even when the payoffs are printed on the tasks — the mere urgency effect (Zhu, Yang & Hsee 2018, *Journal of Consumer Research*). **[Moderate]**

### 6. Sleep debt is invisible from the inside

Adults need seven or more hours (Watson et al. 2015, AASM/Sleep Research Society). Six hours a night for fourteen consecutive nights produces lapses equivalent to up to two nights of total deprivation, while subjects rate themselves only mildly sleepy (Van Dongen et al. 2003, *SLEEP*). Three recovery nights did not fully restore baseline in the moderate-restriction arm (Belenky et al. 2003). Sleep loss also severs prefrontal control over the amygdala (Yoo et al. 2007, *Current Biology*), which is why a short-slept day is emotionally louder *and* cognitively weaker at once. **[Strong]**

### 7. The four-hour ceiling and the weekly flattening

Elite violinists concentrated deliberate practice at roughly 3.5 hours per day in short bouts, with an effort constraint that makes full-effort practice unproductive much beyond four hours (Ericsson, Krampe & Tesch-Römer 1993, *Psychological Review*). At the population level, munitions output tracked hours roughly linearly to about fifty per week, then flattened; a 70-hour week produced about what a 55-hour week did (Pencavel 2015, *Economic Journal*). The honest caveat: deliberate practice explains only about 12% of performance variance pooled across domains, and under 1% in professions (Macnamara, Hambrick & Oswald 2014). **[Strong] for the ceiling; [Moderate] for any single explanation of expertise.**

### 8. The clock is biological, not moral

Peak alertness is set by chronotype and wake time, not a universal hour grid; there is a genuine endogenous mid-afternoon dip even without lunch (Monk 2005), and a second alertness rise later. Reduced cognitive control hurts analysis but *helps* insight: participants solved insight problems better at their non-optimal time of day, about 42% versus 33%, with no difference on analytical problems (Wieth & Zacks 2011, n = 428). **[Moderate]**

**The inversion this forces:** the trough is not for shallow chores only. It is the honest home for associative, creative work. Analysis gets the peak; synthesis gets the trough.

### 9. Arrivals exceed service by default

The median knowledge worker was estimated to spend about 61% of the week on coordination: 28% email, 19% searching and gathering, 14% internal communication (McKinsey Global Institute 2012). **[Est.]** The queue is not something you opt into; it is the default state of being reachable. Little's Law does the rest: if arrival rate exceeds service rate, waiting time grows without bound, and the cheapest work wins by default because it is the easiest to start.

### 10. The ceiling is high-grade hours, not hours

Combine the constraints and the definition of capacity falls out: **2 to 4.5 hours of genuinely demanding work per day, in one or two blocks, inside a circadian window, on a substrate that sleep and health set, interrupted as little as possible.** Everything you do to "work more" either raises that number, protects it, or spends it.

---

## Part II — Direction: the multiplier nobody optimizes

If output is D × everything else, then doubling D doubles output with no additional hours, no drug, and no risk. This is the only free lunch in the document, and it is the one most people skip because choosing is uncomfortable and executing feels productive.

### 1. What "matters" means, operationally

"Important work" is not a feeling. Score a task against five properties, and prefer tasks that hit more than one:

| Property | Test | Why it compounds |
|---|---|---|
| **Compounding** | Does finishing this make future work cheaper or better? | Assets: code, templates, audience, reputation, systems |
| **Unblocking** | Does someone or something wait on this? | Removes a queue that is costing someone else time |
| **Irreversible window** | Does the opportunity expire? | Deadlines, launches, seasons, negotiations |
| **Learning rate** | Does it build a skill you will reuse? | Raises the ceiling, not just the week |
| **Option value** | Does it create choices you do not yet have? | New markets, new clients, new capabilities |

Anything scoring zero on all five is maintenance. Maintenance is necessary; it is not where the multiplier lives. **[Est.]** — this is a decision rule, not a measured effect.

### 2. Cost of delay, not importance

Ranking by "importance" decays into ranking by anxiety. Rank by **cost of delay per hour of work**: how much value is lost per unit of time the task waits, divided by how long it takes to finish. That is Smith's rule (1956) — highest weight-per-processing-time first — which Reinertsen (2009) repopularized as Weighted Shortest Job First.

A workable hand formula, from the pre-2026-11-04 version of this note and still sound:

$$\text{CoD} = 2.5V + D_{\text{urg}} + U_{\text{block}}, \qquad \text{Score} = \frac{\text{CoD}}{T_{\text{hours}}}$$

V ∈ 1–5 strategic value (weighted 2.5× so importance beats loudness); D_urg = 0 / 2 / 6 for no deadline, 3–14 days, under 3 days; U_block = 4 if finishing unblocks a person or revenue bottleneck. The absolute numbers do not matter. The ordering does. **[Est.]**

### 3. Subtraction beats addition

The strongest direction move is not doing more of the right thing; it is deleting the wrong things. Every task removed frees attention, queue space, and the cognitive rent that open loops charge (Part I.3). The 80/20 rule is often misstated as a law — it is a distributional heuristic, not a theorem — but the underlying logic is robust: value is heavy-tailed in almost every domain, so the top few tasks carry most of the outcome. **[Moderate]**

The practical pass, once a week: for every item on the list, ask *what happens if this never gets done?* If the honest answer is "nothing measurable in ninety days," it goes to WON'T with a review date. A task that cannot survive that question is not a task; it is an obligation someone else wrote.

### 4. Control arrivals

You cannot triage your way out of a flood. Three structural moves:

1. **Default to no.** Every yes is a future interruption with your name on it.
2. **Batch the coordination layer.** Email, messages, and admin in two defined slots, never continuously (Part V.7).
3. **Cap work in progress.** If the backlog holds more than about three weeks of your demonstrated throughput, it is not a plan, it is an anxiety with a scroll bar. Purge the bottom quartile into PARKED.

### 5. The fake-work taxonomy

Work that feels like work and produces nothing:

- **Inbox and messages** — coordination, not production, and it regenerates.
- **Research without a decision** — reading that never terminates in a written claim or a changed action.
- **Tooling and systems** — building the productivity system instead of doing the work; this file is a potential instance.
- **Meetings that could be a document.**
- **Planning theater** — re-planning a task as a way of avoiding it.
- **Urgent trivia** — the mere urgency effect in its natural habitat.

The test that catches all six: *what artifact exists at the end?* If the answer is "a feeling of having worked," it was not work.

### 6. The direction question

One question, asked weekly, outranks every technique in this document:

> **If I could finish only one thing this week, which task would make the other tasks smaller, unnecessary, or cheaper?**

Answer it before looking at the list. The list is designed to hide the answer.

---

## Part III — The biological floor

These levers set the ceiling that Part II's choices execute inside. They are ordered by effect size, and the ordering is not close: sleep dominates, movement and light follow, food and water are smaller but nearly free, temperature and naps are situational. No drug in Part IV compensates for a broken floor — that is the single most important sentence in the pharmacology section, and it is stated here so it is read first.

### 1. Sleep — the substrate

| Finding | Number | Source |
|---|---|---|
| Recommended duration | 7+ hours nightly | Watson et al. 2015 **[Strong]** |
| Acute total deprivation | Attention −0.76, working memory −0.55 | Lim & Dinges 2010 **[Strong]** |
| Chronic restriction below ~6 h | Overall cognition −0.38 | Lowe et al. 2017 **[Moderate]** |
| 6 h × 14 nights | Equivalent to up to 2 nights total deprivation, unfelt | Van Dongen et al. 2003 **[Strong]** |
| Regularity | Predicts mortality better than duration; 60,977 UK Biobank participants | Windred et al. 2023, *SLEEP* **[Strong]** |
| Recovery | Three nights did not restore baseline after moderate restriction | Belenky et al. 2003 **[Moderate]** |

**Protocol:** 7–9 hours, floor 7 on any day with executive load. Wake time fixed within ±30–60 minutes, all seven days. Sleep debt is avoided, not repaid.

**Failure mode:** treating sleep as a variable to trade for hours. It is the denominator of every other term; trading it is borrowing at a rate you cannot see. Alcohol is not a sleep aid: it is a sedative that fragments the second half of the night and suppresses REM, so the night it "helps" you fall asleep is the night it taxes the cognition you were protecting. **[Moderate]**

### 2. Light — the phase setter

Morning bright light speeds reaction time, promotes wakefulness, and advances circadian phase; evening light suppresses melatonin for two or more hours and delays the phase, cumulatively shifting the windows everything else hangs on (Blume et al. 2019; Tähkämö et al. 2018; Chellappa et al. 2011). **[Moderate–Strong]**

**Protocol:** 10–30 minutes of outdoor-level light within 1–2 hours of waking, on eyes and skin. Evening: dim, warm, low for the 2–3 hours before sleep; blackout bedroom. Your canon already fixes this at "within 30 minutes of waking" **[Canon]**.

### 3. Movement — the largest non-sleep subsidy

| Timescale | Effect | Source |
|---|---|---|
| Acute aerobic bout | Response speed g ≈ 0.27, executive function g ≈ 0.18; best right after, stronger when vigorous | Garrett et al. 2024, *Communications Psychology*, 113 studies **[Strong]** |
| Chronic training | General cognition SMD 0.42, executive 0.24 | Singh et al. 2025, *BJSM*, 133 reviews, 258,279 people **[Strong]** |
| Structural | Six months of aerobic exercise grew anterior hippocampus ~2% in older adults | Erickson et al. 2011, *PNAS* **[Moderate]** |

**Protocol:** 3–5 aerobic sessions weekly, with resistance training alongside it — the cognitive evidence is strongest for aerobic work, but resistance training shows smaller positive effects and protects the substrate that carries everything else. Acute sessions can open a day; heavy training on deep-work days lands 1–3 hours before the peak block, never inside it. Walking is a separate instrument (Part IX), not a substitute for training. Your canon sets 15,000 steps with an 8,000 floor **[Canon]**.

### 4. Food — the trough is partly chosen at the plate

The post-lunch dip is endogenous; it happens without lunch (Monk 2005). What the meal changes is its depth: large, high-fat, high-carbohydrate lunches worsen sleepiness and performance in the hours after, in lab tasks and in driving simulations alike (Smith et al. 1991; Kanarek 1997; Orr et al. 2012). **[Moderate]**

**Protocol:** midday meal light and protein-forward when the afternoon carries load. No analytical work in the first 30–90 minutes after a large meal; put the walk, the nap, or shallow tasks there instead. Your canon's eating pattern (frequent small raw meals) already avoids the large-lunch spike **[Canon]**.

### 5. Water — the cheapest fix in the document

Just over 1% dehydration produces measurable impairment, with attention taking the largest hit (attention ES ≈ −0.52; executive ≈ −0.24 beyond 2% loss; Wittbrodt & Millard-Stafford 2018). **[Strong]** Glass of water at the start of every block. Mild thirst is a savannah signal, not an air-conditioned one.

### 6. Temperature

Heat degrades working memory and vigilance, and combined heat, intelligible speech, and poor ventilation measurably worsen working-memory task performance (Varjo et al. 2015). **[Moderate]** Your canon fixes the bedroom at 18–19 °C **[Canon]**; for work, the useful range is cool enough to prevent drowsiness and warm enough to prevent tension — roughly 21–23 °C for seated desk work is the common recommendation. **[Est.]**

### 7. Naps and eyes-closed rest

| Form | Effect | Source |
|---|---|---|
| 10-minute nap | Immediate gain, little inertia, benefits to ~155 minutes | Brooks & Lack 2006; Tietzel & Lack 2001 **[Moderate]** |
| ~26-minute cockpit nap | +34% performance, +54% physiological alertness, sustained into landing | Rosekind et al. 1994 (NASA) **[Moderate]** |
| Eyes-closed wakeful rest | Consolidation benefit, d ≈ 0.38 | Humiston et al. 2019 **[Moderate]** |

**Protocol:** 10–20 minutes in the trough, before ~15:00. Later risks the night ledger. If sleep is impossible, ten-plus minutes dark and eyes closed. Never a substitute for nightly sleep.

### 8. Stress — the load that is not on the task list

Chronic stress is not an emotional refinement; it is a cognitive tax with a mechanism. Sustained glucocorticoid elevation impairs prefrontal working memory and control while strengthening amygdala-driven threat reactivity — the same circuitry Part I says you need for the task (Sapolsky 2017; the vault's stress notes). **[Moderate–Strong]** The practical consequence: a mind carrying an unresolved threat (money, a relationship, a looming conversation, a client you are avoiding) has less working memory for the work, and no amount of caffeine restores it.

**Protocol:** treat the stressor, not the symptom. The levers, in order of effect: sleep (Part III.1), movement (Part III.3), daylight (Part III.2), social contact, and — where the stressor is a specific unresolved thing — the ten-minute conversation or letter that ends the open loop. Breathing practices (slow exhale, longer out than in) lower acute arousal and are useful before a hard block; they do not fix a chronic load. **[Moderate]**

### 9. The floor's ordering rule

**Sleep > light > movement > food > water > temperature > naps > stress management.** Fix in that order. A perfect nap schedule on six hours of sleep is decoration.

---

## Part IV — Pharmacology: what drugs can and cannot do

> **Read this first.** This is general information about published evidence, not medical advice and not a prescription. Modafinil is prescription-only in India (Schedule H), and methylphenidate is controlled more tightly still; obtaining either outside a prescription is illegal and carries adulteration risk. Caffeine and nicotine are legal but not risk-free. Nothing here is a recommendation to take anything. Individual contraindications — cardiovascular, psychiatric, sleep, fertility — are between you and a clinician. Your canon admits exactly two pharmacological agents (modafinil, tadalafil) and forbids supplements; the collision with caffeine and creatine is addressed in Part IV.8.

### 1. The four things a drug can do

1. **Raise arousal** — make a tired brain perform like a rested one, briefly.
2. **Raise salience and motivation** — make the task feel worth doing.
3. **Extend endurance at a fixed intensity** — hold hour-twelve quality near hour-four quality.
4. **Mask fatigue signals** — the dangerous one, because the signals are data.

And four things no drug does: create skill, choose the right task, restore lost sleep, or build trait capacity. The distinction that matters is **borrowed versus created**: a stimulant borrows tomorrow's alertness and charges it to tonight's sleep; training, sleep, and skill create capacity that is yours.

### 2. Caffeine

**Mechanism.** Adenosine receptor antagonism, which reduces the homeostatic sleep pressure signal rather than removing the pressure. The vault's caffeine note is careful that its bundle does not state the mechanism; the mechanism is standard pharmacology, the effect sizes below are what the vault actually sources.

**Effect.** Meta-analysis of 1,455 participants: accuracy g = 0.27, reaction time g = 0.28 (Kløve & Petersen 2025). Effects are larger under sleep restriction, where caffeine improved response speed on logical reasoning across three overnight testing periods (Kamimori et al. 2015). **[Strong] for acute; [Weak] for any claim beyond hours.**

**Dose.** Roughly 1–3 mg/kg for a typical adult; 100–200 mg is the practical single dose. Side-effect rates run 0–34% at moderate doses and 8–83% at high doses (de Souza et al. 2022). **[Moderate]**

**Timing — the part people get wrong.** Half-life ranges 2–10 hours across individuals. A typical coffee (~107 mg) needs about 8.8 hours before bed; a pre-workout load (~217 mg) more than 13 hours (Gardiner et al. 2023, *Sleep Medicine Reviews*). Average caffeine intake cuts total sleep by ~45 minutes and deep sleep by ~11 minutes. **[Strong]** For a 22:45 lights-out, that puts the last dose around 13:00–14:00 at the latest, and earlier if you are a slow metabolizer.

**Tolerance.** Daily use produces tolerance requiring escalation; a one-week washout resets much of it (vault practice note; Smith 2017). **[Moderate]**

**Protocol if used:** pill rather than liquid for dose precision; morning to early afternoon only; total ≤ 3–4 mg/kg/day; never to repay sleep debt; one week off per quarter. Pairing caffeine with a 15–20 minute nap beats either alone. **[Moderate]**

**Canon collision.** Aajonus treats caffeine as a toxic high, and your health system admits no caffeine exception. This is a decision for you, not a fact the evidence settles: the measured benefit is real but small, and it is borrowed alertness. If you keep the canon, skip this section.

### 3. Modafinil and armodafinil

**Mechanism.** A weak dopamine transporter inhibitor with orexinergic, histaminergic, and noradrenergic activation — a wakefulness-promoting agent, not an amphetamine (Battleday & Brem 2015; Cope et al. 2017). **[Strong] for mechanism.**

**Effect — the number that matters.** Kredlow et al. (2019), 19 single-dose trials yielding 67 domain-specific effect sizes: g = 0.10 (95% CI 0.05–0.15). Roberts et al. (2020), 14 studies: SMD = 0.12. Effects concentrate in attention and recall, not broad intelligence. **[Strong]**

Read that against the felt effect. Practitioners describe twelve-hour tunnel vision, and the drug does reliably extend time-on-task; what the literature does not support is a large gain in *ability*. The most defensible claim is the one the vault records as a practitioner framing: **modafinil is cognitive endurance, not focus creation** — it stretches the focus you already have. **[Weak]** Treat the felt magnitude as a poor proxy for the measured one, the same self-report gap METR found for AI tools (Part VIII.2).

**Who benefits most [Moderate]:** sleep-deprived or high-load users, and people doing long, low-novelty, attention-heavy work. Who benefits least: well-rested people doing creative or judgment-heavy work, where tunnel vision is a liability rather than an asset.

**Dose.** 50–200 mg modafinil; armodafinil ~150 mg is often described as equivalent to 200 mg with a longer tail. Your canon is deliberately conservative: 50–100 mg on waking, within 15 minutes, before the phone, sprint days only (Mon–Wed), 3 on / 1 off, never after 09:00 **[Canon]**. That protocol is defensible: the low dose reduces the sleep-disruption tail, and the morning cutoff protects the night.

**Risks.** Insomnia if dosed late; headache, especially early; anxiety and irritability; appetite suppression; blood-pressure elevation. Tolerance is contested but reported. There is no long-term safety data in healthy young adults, and the vault's note flags the absence of fertility data explicitly. Prescription status is not a formality.

**Protocol if used:** morning only, low dose first, never to repay sleep debt, never on a day you have not decided what to work on (it amplifies direction, including a bad one), cycle as canon says, and stop on any sign of persistent anxiety or sleep disruption.

### 4. Methylphenidate and amphetamines — why the bigger number is the worse deal

The same meta-analysis puts methylphenidate at SMD = 0.21 overall, driven by recall 0.43, sustained attention 0.42, and inhibitory control 0.27 (Roberts et al. 2020). That is roughly double modafinil's effect, and it is the number people quote when they choose the stronger drug.

What the number omits: dependence risk, cardiovascular load, rebound and crash, appetite and sleep disruption, prescription and legal exposure, and the tolerance curve that makes the first month unrepresentative of the first year. For a healthy person optimizing decades rather than a week, a doubled acute effect with a worse risk profile is not a better trade. **[Est.]** — this is a risk-weighted judgment, not a measured comparison.

### 5. Nicotine

Acute nicotine facilitates sensory processing, vigilance, and perceptual learning consolidation (Beer et al. 2013), and it raises heart rate, vascular resistance, and arterial stiffness even in smokeless form (vault: 4.50, 4.51). **[Moderate] for cognition; [Strong] for cardiovascular cost.**

The trade is bad for a non-smoker: a small acute attentional gain against a dependence liability that is among the strongest of any common substance. Not recommended; if the question is "what would a rational stack include," the answer is "not this one."

### 6. Creatine

Creatine buffers ATP via phosphocreatine, and brain tissue is energy-hungry, so the mechanism is plausible. The evidence in the vault is thinner than the reputation: one preregistered crossover RCT (n = 123, 5 g/day, six weeks) reported side effects significantly more often than placebo (RR = 4.25) and the vault's card does not quote a cognitive effect size (Sandkühler et al. 2023). **[Weak–Moderate]** The mainstream literature is more positive than the vault note, particularly under sleep deprivation and in vegetarians; neither settles the healthy, well-fed case.

**Canon collision:** it is a supplement, and the canon forbids supplements. Food-first (meat) is the canon-compatible route.

### 7. The supporting cast

| Compound | Realistic effect | Verdict |
|---|---|---|
| **L-theanine** | Smooths caffeine jitters, alpha-wave shift; small | Useful only stacked with caffeine; reduce theanine when stacking (Smith 2017) **[Moderate]** |
| **L-tyrosine** | Restores performance only under depletion (stress, cold, sleep loss) | Not a general enhancer **[Moderate]** |
| **Alpha-GPC / citicoline** | Choline donor; practitioners use it to blunt modafinil headaches | Thin evidence; plausible for headache **[Weak]** |
| **Taurine** | Modest, mostly alongside caffeine | Marginal **[Weak]** |
| **Bacopa** | Delayed verbal recall, reaction time −10.6 ms after 8–12 weeks | Real but slow and small **[Moderate]** |
| **Racetams** | Minimal effect in healthy young adults | Skip **[Moderate]** |
| **Adaptogens (ashwagandha etc.)** | Cortisol and anxiety, not cognition | Stress tool, not a work tool **[Moderate]** |
| **Bromantane, phenibut, research chemicals** | Unregulated, thin human data, withdrawal risk | Avoid; sourcing risk is the real hazard **[Weak]** |

### 8. Stacking, tolerance, and the canon collision

**Stacking rules that survive contact with evidence:**

1. One new variable at a time, two-week blocks, or you learn nothing (Part XII).
2. Stimulants in the morning, restorative compounds in the evening — never the reverse (vault: 4.63).
3. Total stimulant load is the variable, not the number of substances: caffeine plus modafinil plus nicotine is one large dose with three names.
4. Cycle anything that downregulates its own receptor; tolerance is a signal to stop, not to escalate.
5. Sleep is the constraint the stack must fit inside. A stack that costs sleep is negative-sum.

**The canon collision, stated plainly:** your health system permits modafinil and tadalafil, forbids supplements, and treats stimulant energy as a signal that something is wrong (principles 2, 11, 16). Caffeine and creatine are outside the exceptions. The research does not resolve this for you; it says the effects are small, the costs are real, and the direction you point the drug at matters more than the drug. If you use caffeine, use it as a tool with a cutoff, not a habit with a refill.

---

## Part V — Attention architecture

If Part III sets the ceiling, this part stops you leaking below it. The mechanisms are cheap, boring, and larger than most drugs.

### 1. Single-tasking is not a virtue; it is the only executable mode

Given Part I.1, "multitasking" is time-slicing with overhead in both directions. The correct model of a day is one operator job at a time with deliberate hand-offs. Any plan that assumes overlap is wrong before it starts.

### 2. The phone: absence beats discipline

The mere physical presence of a smartphone reduces available cognitive capacity (Ward et al. 2017) — though the effect has had replication trouble, so treat the size as uncertain **[Moderate/Contested]**. The behavioral case does not depend on the effect size: a device that can interrupt at any second keeps a background process allocated to *not checking it*. Out of the room beats face-down; face-down beats in-hand.

### 3. Notifications and the interrupt cost

External digital interrupts force task-state eviction and require roughly 15–20 minutes to restore full depth (vault: 4.74). The fix is structural, not motivational: notifications off by default, channels batched into two slots, phone in another room during blocks.

### 4. The environment

| Factor | What the evidence says | Move |
|---|---|---|
| Speech noise | Irrelevant speech is the most damaging office noise for concentration and verbal reasoning (James et al. 2021, 31 studies; Varjo et al. 2015) | Quiet room or active noise cancellation; instrumental audio at most |
| Open plan | Negative for satisfaction and self-rated productivity across 31 studies | Do not choose it; if stuck, headphones and a corner |
| Green view | A 40-second glance at a genuine green view sustained attention versus a concrete view (Lee et al. 2015) | Plant or window in eye-line; 40 seconds is a micro-break |
| Desk state | Visible tasks occupy working-memory slots (Part I.3) | One card, one pad, water; everything else closed |

### 5. Open loops and the capture pad

Specific plans, not finished tasks, are what silence intrusive thoughts and restore working memory (Masicampo & Baumeister 2011). During a block, every incoming thought goes to a pad in about three seconds — enough for Future You to reconstruct it. A vague "later" does not clear the loop; a specific breadcrumb does. **[Strong]**

### 6. Digital design traps

Variable-ratio reinforcement schedules (the slot machine), infinite scroll without closure cues, and algorithmic feeds optimized for outrage and novelty are not neutral tools (vault: 4.73, 4.76, 4.77). Grayscale measurably reduces compulsive unlocking (vault: 4.78). The general rule: **remove the cue, not the urge.** Design the environment so the tempting action takes more than twenty seconds, and the non-tempting action takes fewer than two.

### 7. The interruption firewall

A written policy, not a mood:

- Phone in another room during deep blocks; notifications off system-wide by default.
- Communication checked at two defined slots, never continuously.
- Meetings batched to one part of the day; no meeting inside the peak block.
- Anyone who needs you urgently has a channel that is not the one you are ignoring.
- The block does not end early because it is going well; it ends when the timer or the task says so.

### 8. The cost of filtering

Active suppression of distractors consumes prefrontal resources (vault: 4.69). This is why a noisy room tires you even when you "tune it out": the tuning is the cost. Every distractor removed is capacity returned, not merely annoyance avoided.

### 9. Attention training

Focused-attention practice is the only non-pharmacological intervention with a plausible *training* effect on attention itself: returning attention to a single object, repeatedly, is the repetition the capacity responds to. The honest claim is moderate and dose-dependent — improved sustained attention and reduced mind-wandering in practitioners, with small studies and modest effects (vault: the attention track, 4.65–4.69; Wallace 2006). **[Moderate]** The unrealistic claim is that ten minutes a day replaces sleep or produces large gains in a month. If you do it, put it in the trough, not the peak: it is restorative work, not production.

---

## Part VI — Time architecture

### 1. Map your own chronotype, not a table

Log two weeks of your actual deep-work windows — when focus starts, when it breaks, when it returns. Do not import a universal hour grid. The variables are wake time, light exposure, meal timing, and caffeine, and they are yours.

### 2. Peak for analysis, trough for synthesis

The synchrony effect: work that needs control gets the peak; associative work does better off-peak (Wieth & Zacks 2011: 42% vs 33% insight solutions at non-optimal times). **[Moderate]** This is the one scheduling rule that is both counterintuitive and evidence-backed: do not waste the trough on email if you have creative work pending; do not spend the peak on brainstorming.

### 3. The block

60–120 minutes of one task, a timer that permits exactly one +15-minute wrap-up, a real break after. The block is task-driven, not mystical: "90 minutes" is a convention, not a law. What matters is that the block has one task, one surface, and one definition of done.

### 4. Definition of done and the first physical step

Every task that enters a block carries two sentences: what "finished" means, binary; and the first physical action, under two minutes, concrete enough that your hands know where to go. The second is a direct expenditure of the implementation-intention effect, d = 0.65 across 94 tests and 8,461 participants (Gollwitzer & Sheeran 2006). **[Strong]**

### 5. The 1-3-5 day

One apex task (60–120 minutes, peak), three core tasks (30–60 minutes each, second wave), five micro-tasks (under 15 minutes, batched into one 45-minute box in the trough). Caps are the anti-arrival machinery: they make the queue smaller than the day by construction.

### 6. Sequence by weight per minute

When several tasks compete for the same window, run the highest value-per-hour first (Smith's rule). The exception is momentum: a very short task that clears a dependency can be worth running first (shortest-processing-time), because it unblocks everything behind it. Both are theorems about queues, not moods.

### 7. Backlog arithmetic

Count completed deep tasks per week (λ). Count what is waiting (L). Waiting time W = L/λ. If W exceeds three weeks, the backlog is holding more future than you have, and low-value items are dead weight rather than options. Purge the bottom quartile into PARKED with review dates. **[Est.]** — arithmetic, not research.

### 8. Calibrate durations, do not trust them

The planning fallacy is measured, not anecdotal: students predicted a thesis would take 33.9 days and took 55.5, and even their "pessimistic" forecasts missed (Buehler, Griffin & Ross 1994). Fix it with a reference-class multiplier from your own history: median(actual/estimated) per category, updated monthly, applied before anything enters the day. **[Strong]**

### 9. Plan to 70%

Commit to about 70% of your measured capacity. The remaining 30% is not slack; it is the measured cost of context recovery, breaks, and reality. A day planned to 100% is a day that fails by 10 a.m. and spends the rest of its attention on the failure.

### 10. Shut down deliberately

Psychological detachment predicts recovery, sleep, and next-day energy (Karabinski et al. 2021, d = 0.36 for detachment interventions). **[Strong]** The ritual: for every incomplete task, write the resumption breadcrumb (exact file, line, next action); process the capture pad to zero; lock tomorrow's 1-3-5; say the day is over, out loud if needed. Ten minutes, every day.

---

## Part VII — Initiation: the gate, not the fuel

The most common failure is not running out of energy. It is not starting. TMT gives four variables; here is what moves each.

| Variable | Manipulation | Evidence |
|---|---|---|
| **Expectancy** (probability the next step works) | Shrink the unit until the first step is trivial; write the first physical action; remove ambiguity about *how* | Implementation intentions, d = 0.65 (Gollwitzer & Sheeran 2006) **[Strong]** |
| **Value** (worth of the outcome) | Make the outcome concrete and visible: the artifact, the person who receives it, the number it moves | Progress principle (Amabile & Kramer 2011, 11,637 diary entries) **[Moderate]** |
| **Impulsiveness** (distractibility) | Remove cues; phone elsewhere; one surface; blockers; grayscale | Part V **[Moderate]** |
| **Delay** (felt distance to payoff) | Deadlines, stakes, public commitment, timeboxed completion | Monitoring d = 0.40 (Harkin et al. 2016); stakes contracts in field experiments **[Moderate]** |

### 1. The two-minute ignition

A first action under two minutes — open the file, write the heading, put on the shoes. The point is not the two minutes; it is that starting converts an ambiguous threat into a concrete task, which is exactly what the mood-repair model says procrastination is avoiding.

### 2. If-then cues

"After coffee at 07:45, I will open X and write the first paragraph." The cue must be a real event in your day, not a time on a clock you ignore. This is the highest-yield sentence in the entire system per unit of effort. **[Strong]**

### 3. Stakes and accountability

Self-set deadlines alone do not reliably fix initiation. What does work: monitoring (d = 0.40), stakes, and forcing functions. Field experiments with real money produce behavior change in the 3×–6× range (Giné, Karlan & Zinman 2010). **[Moderate]** Use sparingly and honestly: a stake you will actually pay.

### 4. Progress made visible

Recording progress raises goal attainment (Harkin et al. 2016, d = 0.40), larger when the record is physical or public. **[Strong]** A tally of completed blocks on a wall is a lever, not decoration.

### 5. The three-rollover rule

Every time a task appears on the day sheet and is unfinished at shutdown, increment a counter. At three, it must mutate: split it (raise expectancy), promote it to apex (raise stakes), or declare it WON'T with a date (admit the value was fictional). A task that rolls three times is telling you something true about the gap between your printed values and your real ones.

### 6. Mood repair is not weakness

The urge to avoid is a signal about the task's structure, not your character. When you catch yourself avoiding, the question is not "how do I force this" but "what about this task is ambiguous, threatening, or unrewarding?" Fix the structure. Willpower is not a fuel tank; it is a story about one.

---

## Part VIII — Leverage: the only unbounded multiplier

Everything above optimizes one human's hours. Leverage changes the coefficient on those hours, which is why it is the only term in the identity with no natural ceiling — and the only one that can multiply a mistake.

### 1. The evidence that delegation works

| Study | Setting | Result |
|---|---|---|
| Peng et al. 2023 | GitHub Copilot RCT, n = 95 | 55.8% faster on a greenfield task |
| Noy & Zhang 2023, *Science* | Writing RCT, n = 453 | −40% time, +18% quality |
| Dell'Acqua et al. 2023 | 758 BCG consultants | +12.2% tasks, −25.1% time, >40% quality inside the frontier |
| Brynjolfsson, Li & Raymond 2025, *QJE* | 5,172 support agents | +15% throughput, +34% for novices |

**[Strong] for the direction; [Moderate] for transfer to your specific work.**

### 2. The evidence that it fails

- **The context cliff.** Experienced developers on their own mature repositories were 19% *slower* with AI tools while believing they were 20% faster (Becker et al., METR 2025). Trust the log, not the mirror.
- **The jagged frontier.** The same assistance that helped inside the frontier made consultants 19 percentage points more likely to be wrong just outside it (Dell'Acqua et al. 2023).
- **Cognitive debt.** Writers using LLMs showed weaker neural engagement and could not quote their own essays minutes later (Kosmyna et al. 2025). Raw output never ships.
- **The verification bottleneck.** Confident use shifts human effort from execution to verification; fleets of agents queue at a serial human gate (Lee et al. 2025, *CHI*, 319 workers, 936 use cases). Cap agent work-in-progress by your verification capacity, not your ambition.

### 3. What to delegate

Three tests, any one sufficient: **cheap to verify** (you can check it in seconds), **machine-verifiable** (a test suite, a calculation, a source check), or **shallow by nature** (the under-15-minute chore class). Greenfield and fresh-context work is the first to hand over; deep tacit-context work is the last.

### 4. What never to delegate

- **Importance assignment** — which task is the apex is a judgment, and the judgment is the job.
- **Anything with your name on it**, until you have read, edited, and signed it.
- **The final quality gate.**
- **Relationships** — client trust, family, friendship. Delegation there is not efficiency; it is absence.

### 5. The throughput ceiling

$$\text{Throughput}_{\max} \approx \min(\text{judgment hours},\ \text{verification-feasible agent work})$$

Hours still cap the human. The fleet raises the coefficient on those hours, up to the point where verification becomes the new single server. Scale only where the log shows clean gains.

---

## Part IX — Recovery at larger scales

The four-hour ceiling has three clocks: daily, weekly, multi-year.

- **Daily:** naps, walks, eyes-closed rest (Part III.7).
- **Weekly:** one genuinely detached day. Vacations fade in days to weeks, so their value is in frequency, not annual size (Kühnel & Sonnentag 2010; de Bloom et al.). Detachment is a trainable skill (Karabinski et al. 2021).
- **Multi-year:** deliberate deep-dive and renewal cycles. Sabbaticals pay in direction-setting more than raw output: a matched quasi-experiment found resource and well-being gains, and one institution's 125 sabbatical reports yielded 42 books, 91 articles, and $1.3M in grants (Sima & Denton 1995). **[Moderate]**

**Walking as an instrument.** Walking raises divergent-thinking ideation indoors or outdoors, and the effect persists briefly after (Oppezzo & Schwartz 2014, four experiments). Nature restores directed attention (Berman, Jonides & Kaplan 2008), and a 2025 meta-analysis finds nature beats built environments for attentional control, with the largest effects around thirty minutes. Phone-free is the operative condition; a podcast walk dilutes the gain (Crossan & Salmoni 2019). **[Moderate–Strong]**

**Burnout signals:** sleep that does not restore, dread at the start of every block, shrinking tolerance for ambiguity, and work that is all maintenance. These are data, not character flaws. The response is a week of floor repair (Part III) and a direction review (Part II), not more stimulants.

---

## Part X — Interactions, second-order effects, and traps

### 1. The interaction matrix

| Combination | Effect | Rule |
|---|---|---|
| Sleep × stimulants | A stimulant restores performance on a sleep-deprived brain without restoring the brain | Never use to repay debt; the debt compounds |
| Caffeine × sleep | ~45 min less total sleep, ~11 min less deep, at average intake | Cutoff ~13:00–14:00 |
| Modafinil × caffeine | Additive arousal, additive cardiovascular and anxiety load | One stimulant per day where possible |
| Exercise × sleep | Training improves sleep; late vigorous training can delay it | Heavy sessions 1–3 h before peak, not before bed |
| Stress × working memory | High glucocorticoids impair prefrontal function (Sapolsky 2017) | Stress reduction is a cognitive intervention |
| Drugs × direction | Amplify whatever you point them at | Decide the task before the dose |
| Leverage × verification | Every delegated task adds a review obligation | Cap by verification capacity |

### 2. The traps

- **The optimization trap.** Time spent optimizing the system is not work. If a change takes more than an hour to install, it must save more than an hour a week to be worth it.
- **The measurement trap.** Tracking can displace the tracked behavior, and your canon forbids tracking for good reason. Measure one number, not a dashboard.
- **The tool trap.** A new app is a decision, not a system. The system is the paper card on the desk.
- **The motivation trap.** Waiting to feel like it is a strategy with a zero success rate. Start with the two-minute step; the feeling follows the action, not the reverse.
- **The all-or-nothing trap.** A red day is maintenance, not failure. Doing four things beats doing zero by infinity.
- **The identity trap.** "I am a person who works twelve hours" is a story that makes the ceiling feel like a moral failing. The ceiling is biological; the story is optional.
- **The substitution trap.** Optimizing the inputs (stack, schedule, tools) while avoiding the one task that would change the year. This is the most expensive trap in the document, and this file is one of its instruments.

### 3. The honest limits of all of this

Most of the measured effects here are small to moderate: g ≈ 0.1–0.4. The exceptions are sleep loss (−0.4 to −0.76), direction (unbounded by construction), and interruption cost (minutes per event, compounding). A person who sleeps well, chooses one valuable task a day, and protects two uninterrupted hours will outperform a person with a better stack, a worse direction, and a fragmented day — reliably, and by more than any drug in Part IV can close. That is the whole finding, and everything else is detail.

---

## Part XI — Your configuration

This section maps the levers onto the existing canon rather than inventing a second system. Where the canon and the research disagree, the canon wins by your own rule, and the disagreement is named.

### 1. The day types

| | Sprint day (Mon–Wed) | Recovery day (Thu–Fri) | Weekend |
|---|---|---|---|
| **Modafinil** | 50–100 mg on waking, before phone, none after 09:00 **[Canon]** | Off **[Canon]** | Off |
| **Deep block** | 08:30–11:00, 2.5 h, offline, standing desk **[Canon]** | Lighter; one 60–90 min block if capacity allows | None |
| **Second block** | 14:00–17:30, 3.5 h, replies/outreach/agents **[Canon]** | 2 h max | None |
| **Work cap** | 6 h **[Canon]** | 4 h **[Est.]** | 0–2 h |
| **Movement** | 15k steps, gym 11:30–13:00 **[Canon]** | 15k steps, lighter training | 15k steps, walk |
| **Sleep** | 22:45 lights out, 06:00 wake, 18–19 °C **[Canon]** | Same | Same |

### 2. The non-negotiables

1. **Sleep before everything.** 7–8 hours, fixed wake, cool dark room. No drug compensates; the canon and the evidence agree.
2. **Sun within 30 minutes** of waking, then the walk. Light sets the phase the whole day runs on.
3. **Phone on airplane mode for the first six hours** — the canon's own rule, and the single highest-leverage attention intervention available to you at zero cost.
4. **One card in front of you** during the deep block. Everything else closed.
5. **The 6-hour work cap.** Past it, the marginal hour is negative. The cap is a feature of the system, not a limitation to route around.

### 3. Decision rules for the day

| Situation | Action |
|---|---|
| Slept under 6 h | Downgrade to recovery day; no modafinil; cap work at 2–3 h; nap |
| Cannot start | Two-minute first step; if still stuck, split the task; if still stuck, the task is wrong |
| Distracted | Phone out of room, one card, 25-minute timer, capture pad |
| Afternoon crash | 10–20 min nap or eyes-closed rest before 15:00; walk; no caffeine |
| Overwhelmed | Empty the list onto paper, pick one, close the rest; the list is not the work |
| Big meal at lunch | No analytical work for 60 minutes; walk or admin instead |
| Three rollovers on one task | Split, promote, or park it — with a date |
| Tempted to work past 18:00 | Write tomorrow's breadcrumb, lock the plan, stop; the night is the next day's capacity |

### 4. Where the canon and the evidence disagree

| Point | Canon | Evidence | Resolution |
|---|---|---|---|
| Caffeine | Forbidden (Aajonus) | Real but small acute benefit; sleep cost | Canon wins by default; if used, cutoff and dose rules apply |
| Creatine | Forbidden (supplements) | Plausible, thin, side-effect signal | Food-first; skip the powder |
| Modafinil | Permitted, sprint days | g = 0.10–0.12, endurance not ability | Canon's low-dose, morning-only, 3-on/1-off protocol is well matched to the evidence |
| "No tracking" | Forbidden as a scoreboard | Monitoring d = 0.40 | One daily number (deep minutes) is a self-check, not a dashboard — the canon already allows one |
| Work cap 6 h | Hard rule | 4 h ceiling for high-grade work; 50 h/week flattening | The cap is consistent; the 2.5 h deep block is the part that matters |

### 5. The stack question, answered directly

Given the canon, the evidence, and the risk: **no daily stack**. Modafinil on sprint days as prescribed by the canon is the one pharmacological lever with a defensible risk-benefit ratio for your situation, and its measured effect is small enough that it should be treated as endurance support, not as the engine. Caffeine is optional and outside the canon; if kept, keep it early, small, and occasional. Everything else in Part IV is either unproven, illegal, or a supplement the canon excludes — and none of it is worth the attention it costs.

The engine is: sleep, one valuable task, two protected hours, no phone, and a shutdown ritual. That is the whole list, and it is free.

---

## Part XII — How to know if any of it works

Your canon forbids tracking as a lifestyle. A test is not a lifestyle.

### 1. Two numbers

- **Daily:** deep minutes actually worked (from the block timer). One number, written at shutdown.
- **Weekly:** finished artifacts (things that exist that did not exist last week). Count them Sunday.

These two answer the only question that matters: did the week produce more finished work than the last one, and did it cost less sleep or more?

### 2. The N-of-1 protocol

1. Pick one lever. Write the outcome and the threshold *before* starting ("deep minutes per day ≥ 150").
2. Run two weeks on, two weeks off, same days of the week. Washout matters for anything with tolerance.
3. Change one variable. If you change two, you have learned nothing and will believe something.
4. Judge by the log, not the felt difference. The felt difference is precisely the thing that misled the developers in METR and the subjects in Van Dongen.
5. Keep what clears the threshold; drop what does not, without ceremony.

### 3. What not to measure

Body composition, sleep scores, HRV dashboards, step counts as a scoreboard, supplement response curves. They consume attention, produce anxiety, and the canon already ruled them out for good reasons.

---

## Part XIII — The ranked list

Ranked by expected effect on finished valuable work per unit of cost, for a healthy adult with a fixed schedule. The confidence column is the honest one.

| # | Lever | Term moved | Expected size | Confidence | Cost |
|---|---|---|---|---|---|
| 1 | Choose the highest-value task (direction) | D | 2–10× on the week | **[Est.]** high | Free; uncomfortable |
| 2 | Protect 7–8 h sleep, fixed wake | T_e, I | Large; −0.4 to −0.76 SD when short | **[Strong]** | Free; social |
| 3 | Remove interruptions; single-task | C | ~25 min per switch saved | **[Strong]** | Free; political |
| 4 | Delegate shallow + verifiable work | L | +15–55% in-domain | **[Strong]** | Setup time |
| 5 | Two protected deep blocks, peak hours | I, C | 2–4× vs fragmented day | **[Moderate]** | Scheduling |
| 6 | Morning light + daily movement | T_e, I | g ≈ 0.2–0.4 | **[Strong]** | 30–60 min |
| 7 | Phone out of the room, notifications off | C | Large behavioral effect | **[Moderate]** | Free |
| 8 | Definition of done + first physical step | Initiation | d = 0.65 on follow-through | **[Strong]** | 2 min per task |
| 9 | Shutdown ritual + next-day lock | C, T_e | d = 0.36 on detachment | **[Strong]** | 10 min/day |
| 10 | Light protein lunch; walk after | I | Small but consistent | **[Moderate]** | Free |
| 11 | Hydration at every block | I | ES ≈ −0.5 when dehydrated | **[Strong]** | Free |
| 12 | 10–20 min nap in the trough | I | +0.2–0.5 SD acute | **[Moderate]** | 20 min |
| 13 | Modafinil, low dose, sprint days | I | g = 0.10–0.12 | **[Strong]** | Prescription; sleep risk |
| 14 | Caffeine, early, ≤200 mg | I | g ≈ 0.27 | **[Strong]** | Sleep cost; canon conflict |
| 15 | Duration calibration (reference class) | Planning | Fixes 33.9 → 55.5 days class of error | **[Strong]** | Weekly review |
| 16 | Backlog caps and bankruptcy | C, D | Prevents queue death | **[Est.]** | Weekly 60 s |
| 17 | Walking, phone-free, 20–30 min | I, creativity | Divergent thinking up | **[Moderate]** | 30 min |
| 18 | Creatine 5 g | I | Small, contested | **[Weak]** | Supplement; canon conflict |
| 19 | Theanine with caffeine | I | Jitter smoothing | **[Weak]** | Cheap |
| 20 | Nicotine, methylphenidate, racetams | I | Acute gains, worse trade | **[Weak]** net | Dependence, legal |

The list is deliberately bottom-heavy: the top eight are free, boring, and structural. The bottom six are what the internet talks about.

---

## The one-sentence system

Sleep seven to eight hours at a fixed time, put the phone in another room, decide the single most valuable task before the day starts, protect two uninterrupted hours for it at your peak, stop at six hours, write tomorrow's first step before you close the laptop, and never let a drug or a tool substitute for the decision about what the work is.

Everything else in this file is a footnote to that sentence, including the parts that took the longest to write.

---

## Sources in this vault

- Modafinil for Cognitive Enhancement
- Caffeine for Attention and Reaction Time
- The Dose Response Curve of Caffeine
- Creatine and Cognitive Performance
- The Four Hour Ceiling
- Media Multitasking and the Brain Drain Effect
- Notification Design and the Interrupt Cost
- Attention Restoration Theory and Nature
- [[02-Body/README|Health System canon]]

## Method and provenance

Synthesized 2026-11-04 from the vault's Body canon (health system, nootropics and attention tracks), the Work canon, and the pre-deletion thesis recovered from git history (`SOURCES/Inbox/getting most work done.md` at HEAD). Effect sizes are quoted from the papers named; where the vault's curated note is more skeptical than the broader literature — creatine, most notably — the skepticism is preserved and labelled. Nothing here was measured on you.

**Up:** [[03-Knowledge/7-Business-Knowledge/README|Work]]
