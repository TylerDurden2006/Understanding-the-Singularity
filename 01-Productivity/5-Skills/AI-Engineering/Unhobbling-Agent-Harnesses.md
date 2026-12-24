---
title: "Unhobbling Agent Harnesses"
aliases:
  - Unhobbling Agent Harnesses
  - Agent Harness Anti-Patterns
  - Claude Harness Audit Playbook
tags:
  - skill
  - ai-engineering
  - agents
  - harness-engineering
  - context-engineering
  - evaluation
type: reference
skill: "[[01-Productivity/5-Skills/AI Engineering|AI Engineering]]"
source: "https://claude.dev/blog/unhobbling-agent-harnesses/"
author: "Lance Martin"
published: 2026-12-08
status: active
created: 2026-12-12
updated: 2026-12-12
---

[[LIFE OS -- Command Center|Command Center]] › [[01-Productivity/5-Skills/README|Skills]] › [[01-Productivity/5-Skills/AI Engineering|AI Engineering]] › **Unhobbling Agent Harnesses**

# Unhobbling Agent Harnesses

> [!abstract] Source and Core Thesis
> **Source:** [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) by Lance Martin (`claude.dev` Playbooks, `2026-12-08`).
>
> Agent harnesses add structure to patch model weaknesses. As frontier models improve, old scaffolding turns into a drag. Effective harness engineering removes outdated structure so the model can solve tasks faster and at lower cost.

```mermaid
flowchart TD
    A["Legacy Harness Structure"] --> B["1. Patched Gaps\nVerification rituals\nPer-call reviewers\nReasoning scaffolds"]
    A --> C["2. Prescribed Methods\nFixed steps and rules\nNarrow tools\nMandatory sub-agents"]
    A --> D["3. Distorted Signals\nUndersized token budgets\nHidden timeouts\nAll-caps boosters"]
    B --> E["Measured Drag\n+11% to +89% ticket cost\n-59 pts late-shift resolution"]
    C --> E
    D --> E
    E --> F["Audit Commands\n/doctor prompt-audit\n/claude-api prompt-audit\n/claude-api harness-audit"]
    F --> G["Before and After Eval\nMeasure Score and Cost"]
    G --> H["Pruned Harness\nKeep Final Checks and Hard Limits"]
```

---

## 1. Core Model: The Shifting Goldilocks Zone

Harness engineering balances two forces: adding helpful structure and staying out of the way of the model. Developers add rules, reviewers, and fixed workflows when an older model fails on a task. That structure forms the "Goldilocks zone" for that model generation.

When a stronger model arrives, the performance curve moves up and to the left. The newer model reaches higher accuracy with less harness structure. Structure that helped an older model now over-constrains the newer model.

> [!warning] Alignment with the S-02 Bridge Rule
> In [[01-Productivity/5-Skills/AI Engineering|AI Engineering]], agent harnesses are a `0-18` month cash bridge. Prompt patches and scaffolding depreciate with every model release. Your durable assets are your eval sets (`R5`), your switching costs (`A8`), and your hard liability boundaries (`R3`).

---

## 2. The Nine Harness Anti-Patterns

Anthropic groups harness anti-patterns into three failure buckets. Most benchmark figures below come from Anthropic's `44`-ticket toy support-desk benchmark on `Claude Opus 5.5`.

| Bucket | Anti-Pattern | Legacy Patch Purpose | Observed Impact on Newer Models |
| :--- | :--- | :--- | :--- |
| **Patched Gaps** | Verification rituals | Force older models to inspect finished work | `+23%` cost per ticket (`1.59¢` to `1.95¢`), zero gain |
| **Patched Gaps** | Redundant review steps | Catch drift during long-horizon builds | `+89%` cost per ticket (`1.81¢` to `3.42¢`), zero gain |
| **Patched Gaps** | Reasoning scaffolds | Force visible reasoning before native thinking | Unnecessary in Claude 4+. Request declines on `Claude Opus 5.5` |
| **Prescribed Methods** | Fixed process guidance | Prevent mistakes through static steps and rules | Over `80%` of Claude Code prompt removed with zero eval loss. `1/3` output tokens in FLT |
| **Prescribed Methods** | Narrow tools | Guide weaker models toward one specific action | Caps emergent coordination and problem solving |
| **Prescribed Methods** | Mis-calibrated sub-agents | Split context across pre-defined specialist roles | `+55%` cost per ticket (`1.63¢` to `2.52¢`) from duplicate queries |
| **Distorted Signals** | Undersized token budgets | Cap runaway generation on older models | `-59` points late-shift resolution (`100%` to `41%`) |
| **Distorted Signals** | No sense of time | Enforce a hidden wall-clock timeout | Poor pacing, premature stops, or unfinished tasks |
| **Distorted Signals** | Instruction boosters | Force compliance via `IMPORTANT` or `MUST` | `+11%` cost per ticket (`1.59¢` to `1.77¢`) from extra checks |

### Bucket A: Patching a Gap That the Model No Longer Has

#### 1. Verification Rituals
Earlier models often marked a task complete without an inspection of the result. Developers added prompt rules such as "double-check your work." Starting with `Claude Opus 5`, models inspect their own work without a prompt rule.

On Anthropic's `44`-ticket support-desk benchmark, a ritual told `Claude Opus 5.5` to query an order again after any refund or escalation. This rule raised average ticket cost by `~23%`, from `1.59¢` to `1.95¢`. Accuracy did not improve.

#### 2. Redundant Review Steps
Earlier models lost coherence across long tasks, so harnesses added intermediate review agents. In Anthropic's game-maker build on `Claude Opus 4.5`, an evaluator agent tested the app after each build stage. By `Claude Opus 4.6`, Anthropic moved that evaluator to a single completion check at the end of the build.

Current harnesses support final completion checks directly through `/goal` in Claude Code and dynamic workflows in Claude Managed Agents (beta). On the support-desk benchmark, a reviewer model on every tool call raised average ticket cost by `~89%`, from `1.81¢` to `3.42¢`. Accuracy did not improve.

#### 3. Reasoning Scaffolds
Before native thinking existed, models reasoned only inside visible output. Harnesses added `<brainstorm>` tags or dedicated "think" tools to hold intermediate reasoning between tool calls. Starting with Claude 4 models, native interleaved thinking handles reasoning between tool calls automatically.

Dedicated think tools are unnecessary in most harnesses now. On `Claude Opus 5.5`, instructions that tell the model to write out its reasoning can cause a request decline.

### Bucket B: Telling the Model How to Solve Problems

#### 4. Fixed Process Guidance
Harnesses often hard-code step sequences in code or static prompt rules. On `Claude Opus 4.5`, Anthropic split long builds into fixed sprints, and Claude Code used strict rules to stop file deletion. For `Claude Opus 5` and `Claude Fable 5`, Claude Code deleted over `80%` of its system prompt with zero measurable loss on coding evals.

The old Claude Code prompt told the model to avoid code comments by default. The replacement prompt tells the model to match the surrounding codebase in comment density, naming, and idiom. This change moves judgment from a static rule to the model.

Anthropic saw the same pattern in its formalization of Fermat's Last Theorem (FLT). An early run used `Prove2Me` to enforce work splits for a model comparable to `Claude Fable 5.1`. A later run replaced `Prove2Me` with general tools (`git` and a SQL database) for an early version of `Claude Fable 5.2`.

Without schema instructions, the lead agent created tables named `announce`, `assign`, `notes`, `subtasks`, and `landed`. Over `30` hours, `1,000` agents made `36,612` writes and `311,734` reads (`notes` alone had `20,625` writes and `177,177` reads). That team began from parts of the earlier proof, finished faster, and used one-third of the output tokens.

#### 5. Narrow Tools
Narrow tools expose one fixed action, such as a custom messaging tool. They help weaker models find the right action. For stronger models, a narrow tool sets a ceiling because the tool author decides every possible action in advance.

General tools with simple interfaces, such as shell, `git`, or SQL, give stronger models far more range. In the FLT run, a shared SQL database beat a fixed messaging tool because the agents designed their own coordination schema.

#### 6. Mis-Calibrated Sub-Agents
Older harnesses split context across fixed sub-agent roles and required mandatory handoffs. Newer Claude models manage context well and delegate to sub-agents when useful. Across several enterprise deployments, a single agent with skills often outperformed a fixed team of specialist sub-agents.

On the support-desk benchmark, Anthropic required Claude to send fact-finding to a specialist instead of making the specialist optional. Average cost per ticket rose `~55%`, from `1.63¢` to `2.52¢`. The specialist queried orders on its own, and the main agent queried the same orders again anyway.

### Bucket C: Hiding or Distorting Resource Signals

#### 7. Undersized Token Budgets
Token usage changes across model generations. Thinking was off by default in `Claude Opus 4.8` and earlier Opus models, while thinking is always on in `Claude Opus 5.5`. A fixed token budget sized for an older model starves a newer model.

On the support-desk benchmark, Anthropic gave Claude a `6,000`-token budget for a `12`-ticket shift and showed a countdown. Nothing enforced the limit in code. As the countdown shrank, Claude stopped early and wrote hand-off notes that no system collected.

Across `18` shifts (`90` late-shift tickets, defined as the last five tickets per shift), Claude resolved `37` of `90` tickets (`41%`). With the same countdown from `40,000` tokens, Claude resolved `90` of `90` tickets (`100%`). The undersized budget caused a `59`-point drop in resolution rate.

#### 8. No Sense of Time
Many harnesses enforce a wall-clock timeout without a visible clock. Without elapsed-time feedback, the model misjudges its remaining window. It starts large tasks it cannot finish before the timeout, or it stops early with time still available.

`Claude Opus 5.5` responds well to elapsed-time signals. When a harness shows elapsed time against a time budget, the model paces its steps and runs more sub-agents in parallel to finish on time.

#### 9. Instruction Boosters
Earlier models needed strong emphasis to follow rules. Developers added all-caps boosters such as `IMPORTANT`, `MUST`, and `CRITICAL`. They also added lines such as "be extra careful." Newer models follow plain system prompts reliably and expose an explicit `effort` parameter.

Boosters now act as an uncalibrated effort signal. On the support-desk benchmark, the line "be extra careful on every ticket" triggered an extra check of customer refund history on refund tickets. Average cost per ticket rose `~11%`, from `1.59¢` to `1.77¢`.

> [!caution] Benchmark Caveat
> Anthropic planted `8` anti-patterns (`5` prompt patterns and `3` harness patterns) one at a time on its toy `44`-ticket support-desk benchmark. Running the audit commands reduced average ticket cost by `~23%` (`2.23¢` to `1.72¢`) and increased accuracy by `0.8` points (`99.1%` to `99.9%`). Treat these figures as directional evidence and measure every change on your own eval set.

---

## 3. Six Design Rules: What to Keep and What to Remove

Anthropic's playbook replaces ad-hoc patches with six design rules. Each rule keeps hard boundaries while it removes needless friction.

| Domain | Keep and Build | Remove and Avoid |
| :--- | :--- | :--- |
| **Verification** | Final completion checks against clear criteria · Specific failure feedback · Retry caps | Redundant verification rituals · Intermediate per-call review steps |
| **Effort** | Explicit `effort` parameter · Raise effort first when output looks shallow | All-caps boosters (`IMPORTANT`, `MUST`, `CRITICAL`) · Scripted reasoning tags |
| **Process Guidance** | Goal, rationale, and completion criteria · Conditions and reasons for kept rules | Fixed step sequences unless order or completeness is mandatory · Stale rules |
| **Tool Design** | General tools with simple interfaces (shell, `git`, SQL) · Narrow tools that enforce a real boundary or pass testing | Overlapping, single-purpose tools |
| **Multi-Agent** | Optional delegation guidance · Context-driven task splits | Mandatory delegation · Fixed sub-agent roles copied from an org chart |
| **Resource Signals** | Visible real time and token limits · Explicit finish-fast or use-budget goal · Hard backstops and required approvals | Hidden timeouts · Undersized budgets · Ambiguous stop conditions |

---

## 4. Audit and Unhobbling Procedure

Follow this procedure when you upgrade a frontier model or tune an existing agent harness.

### Audit Claude Code Instructions (`CLAUDE.md` and Skills)

1. Update Claude Code in your terminal.
2. Start a Claude Code session in the target repository.
3. Run `/doctor prompt-audit` to scan `CLAUDE.md` and local skill files for legacy anti-patterns.

```bash
claude update
claude
> /doctor prompt-audit
```

### Audit Custom Claude Platform Harnesses

1. Open a Claude Code session inside the working directory of your custom harness.
2. Run `/claude-api prompt-audit` to inspect system prompts, tool descriptions, and skills.
3. Run `/claude-api harness-audit` to inspect the harness code for structural anti-patterns.

```bash
claude update
claude
> /claude-api prompt-audit
> /claude-api harness-audit
```

### Instrument Unattended Harnesses

1. If an agent runs without human supervision, add a problem-reporting tool to its harness.
2. Allow the model to log missing files, broken credentials, and silent tool failures through this tool.
3. Store those reports in your project directory so `/claude-api harness-audit` can read them as evidence.

### Measure Before You Ship Deletions

1. Run your task eval suite before you apply any audit change.
2. Record both the task score and the cost per run as your baseline.
3. Apply the selected prompt and harness deletions.
4. Run the same eval suite again and compare score and cost against your baseline.
5. If score drops or a safety boundary weakens, restore the specific check that protected that boundary.
6. When you upgrade to a newer model generation, repeat this audit from Step 1.

> [!tip] Keep Hard Safety Backstops
> Remove soft prompt rituals, not hard execution controls. Keep spend caps, sandboxes, credential isolation, and approval gates for irreversible actions in deterministic code.

---

## 5. Integration with Your AI Engineering Stack

This playbook maps directly onto your active AI Engineering curriculum and system builds:

- **Skill Hub:** [[01-Productivity/5-Skills/AI Engineering|AI Engineering]] — directly supports your weekly practice reps (audit agent output against raw artifacts, ship deterministic checks, and keep spend caps and kill-switches in code).
- **Stage 5 (Harness and Loop):** [[03-Knowledge/2-Mind/6-Self-and-Learning/6.71-Learning-AI#Stage 5 — Harness and loop|6.71 Learning AI — Stage 5]] — directly operationalizes the topic *Long-horizon stability* ("detect when a harness assumption has gone stale and remove it").
- **Stage 6 (Evaluation and Reliability):** [[03-Knowledge/2-Mind/6-Self-and-Learning/6.71-Learning-AI#Stage 6 — Evaluation and reliability|6.71 Learning AI — Stage 6]] — reinforces A/B comparison and regression suites as the only valid gate for harness deletions.
- **Project JARVIS:** See [[01-Productivity/2-Projects/Active/P-03-JARVIS/03-Three-Tier-Brain-and-Meta-Orchestrator|03 Three-Tier Brain and Meta-Orchestrator]] and [[01-Productivity/2-Projects/Active/P-03-JARVIS/05-Stark-Trust-Governance-and-Failure-Modes|05 Stark Trust Governance]]. Keep hard governance and approval gates in code while you prune stale prompt rules and mandatory sub-agent handoffs.

### External References

- [Unhobbling agent harnesses (claude.dev)](https://claude.dev/blog/unhobbling-agent-harnesses/)
- [Anthropic `claude-api` Skill Repository (GitHub)](https://github.com/anthropics/skills/tree/main/skills/claude-api)
- [How the Claude Code team thinks about verification (claude.dev)](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)
- [The new rules of context engineering for Claude 5 generation models (claude.dev)](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/)
- [Safely scaling multi-agent teams with Claude Fable 5.2 (claude.dev)](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/)
- [When to fold subagents into your main agent loop (claude.com)](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)

---

**Up:** [[01-Productivity/5-Skills/AI Engineering|AI Engineering]] · **Skills:** [[01-Productivity/5-Skills/README|5-Skills]] · **Command Center:** [[LIFE OS -- Command Center]]
