---
title: Singularity — A first-principles audit
date: 2026-12-13
tags:
  - singularity
  - research/audit
---

# Singularity — A first-principles audit

[[03-Knowledge/1-Singularity/README|Singularity home]] · [[#File register|Find a source]] · [[#The scorecards under test|Check the numbers]]

> [!note] Reading the source references
> File counts, line numbers and quoted claims describe the versions reviewed before the corrections. Follow the section titles in the updated notes. Count each claim once in the active tables. Folded notes keep superseded explanations without repeating unchanged verdict rows. The earlier assessment of the two Newzoo forecasts is preserved under the disputed forecasts table.

> [!abstract] What survives the audit
> AI can lower the cost of specific tasks. The effect on wages depends on how much work remains and how many more units customers buy. The effect on wealth depends on who can keep the savings.
>
> The best supported personal strategy is to test those three questions on a small paid project. The weakest part of the plan is using an AGI date to justify precise business rankings and personal wealth forecasts.

## Findings that change the plan

| Decision | What the audit found | Where to look |
|---|---|---|
| How much time is left? | Faster research can leave deployment, testing and financing as constraints. No single AGI date follows. | [[#Takeoff and the twenty signals]] |
| Which offer comes first? | Only MC-06 matches its stated calculation. Of 40 scores, 29 cannot even be reproduced by varying the allowed inputs. One additional row lacks inputs. | [[#The scorecards under test]] |
| Does the 95-point filter work? | A five-point downgrade still leaves three numerical passes. None of the scores demonstrates a purchase. | [[#The offer scores and financial waterfall]] |
| Can one operator manage the work? | One thousand six-minute runs use 100 agent-hours. Human review capacity depends on actual exceptions and consequences. | [[#Delegation and oversight]] |
| Can the plan create lasting wealth? | The model mixes annualized sales, recurring fees and founder wealth. Check each separately. | [[#The seven business equations]] |
| Which forecasts matter? | A revised projection can differ from the previous forecast before an outcome exists. | [[#Disputed forecasts and corrections]] |

> [!quote]- Earlier explanations
> **Which offer comes first?** 29 of 40 testable money scores need more than the published formula. The other row lacks inputs. [[#The scorecards under test]]

**Reading routes** · [[#The 148 markets|Markets]] · [[#The 41 opportunities|Business ideas]] · [[#Three versions of the 25 offers|Offer tests]] · [[#Fifty detailed profile arguments|People]] · [[#The nineteen proposed skills|Skills]] · [[#What evidence changes the conclusion|What to measure]]


## The first question to ask

Suppose a firm handles 100 refunds per day. Each case takes 60 minutes, including ten minutes to write the reply. AI cuts the writing time to one minute. The firm saves 15 hours daily before extra review.

| Daily volume | Minutes per case | Total hours | Change from baseline |
|---|---:|---:|---:|
| Original 100 cases | 60 | 100 | — |
| Same 100 cases with AI | 51 | 85 | −15 |
| 120 cases with AI | 51 | 102 | +2 |

The same technical improvement supports opposite employment stories. Demand needs to rise by about 17.65% to keep hours constant. Even then, the wage depends on alternatives available to employers and workers.

**The test for a business** starts with the value of a correct result. Subtract execution, review, integration, expected error losses and the cost of gaining the customer. Then ask who controls the remaining surplus and whether they can collect it again.

## How to read the verdicts

**Correct** means the conclusion follows under stated assumptions. **Partial** means the mechanism works under conditions the claim can hide. **Incorrect** identifies a contradiction, counterexample or invalid inference. **Unproven** means the evidence does not settle the claim.

This audit covers the 35 Markdown files and two CSVs in the domain before this note. I group repeated arguments by mechanism. The tables paraphrase the proposition under test, including strong versions that later passages already question. A negative verdict on an early claim can agree with a later correction.

I checked selected empirical claims against the linked external sources. I treated the directories, prices, legal examples and personal plans as evidence to evaluate. I did not independently authenticate every profile, quotation, market figure, regulatory feed or source outside this folder. The tests below concern reasoning and evidence. They do not authorize financial, medical or legal action.

1. [[#Intelligence and cost]]
2. [[#Takeoff and the twenty signals]]
3. [[#Employment and who pays]]
4. [[#Scarcity and market power]]
5. [[#Delegation and oversight]]
6. [[#The self-improving company]]
7. [[#Forecasts and the people behind them]]
8. [[#Personal strategy and skills]]
9. [[#Wealth and business scale]]
10. [[#The scorecards under test]]
11. [[#The 148 markets]]
12. [[#New and uncertain markets]]
13. [[#Technology and pricing]]
14. [[#The 41 opportunities]]
15. [[#Three versions of the 25 offers]]
16. [[#Disputed forecasts and corrections]]
17. [[#File register]]

The three-column claim tables contain **436 verdicts**. They include 431 main tests and five tests of inferences across profiles. Together there are **34 correct**, **223 partial**, **101 incorrect** and **78 unproven**. These verdicts apply to the propositions as stated. Repeated tests can address different steps in one argument.

> [!quote]- Earlier wording
> There are **431 verdicts** in the three-column claim tables. They break down into **34 correct**, **222 partial**, **100 incorrect** and **75 unproven**. These counts describe the versions of arguments tested here. They are not a percentage grade for the vault. Several tests address different steps in the same argument.

The 148 market entries, 18 emerging or uncertain markets, 41 opportunity records, money ranking and three offer lists have separate tables. Those rows are outside the 436 verdicts. For the 968 short profiles, the audit tests shared inferences by group. It does not provide 968 individual fact checks.

> [!quote]- Earlier wording
> The 148 market entries, 18 emerging or uncertain markets, 41 opportunity records, money ranking and three offer lists have separate tables. Those rows are outside the 431 count. For the 968 short profiles, the audit tests shared inferences by group. It does not provide 968 individual fact checks.

## Intelligence and cost

[[03-Knowledge/1-Singularity/01-Foundations/01-Intelligence-and-Computation|Intelligence and Computation]] · [[03-Knowledge/1-Singularity/01-Foundations/02-Trajectories-RSI-and-Scenarios|Trajectories RSI and Scenarios]] · [[03-Knowledge/1-Singularity/01-Foundations/03-Post-Labor-Economics-and-Demand|Post Labor Economics and Demand]] · [[03-Knowledge/1-Singularity/01-Foundations/05-The-Post-Labor-Singularity-Bible|The Post Labor Singularity Bible]] · [[03-Knowledge/1-Singularity/01-Foundations/06-The-Complete-Singularity-Compendium|The Complete Singularity Compendium]]

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Intelligence is compression and prediction | **Partial** | A short rule can explain many cases. A lookup table can also predict familiar cases. Test learning, planning and adaptation on unseen tasks. |
| Prediction alone determines judgment and taste | **Incorrect** | Two people can agree on the consequences of a refund and disagree about fairness. A decision also needs priorities and authority. |
| All creativity and reasoning use one mechanism | **Unproven** | Search, selection and sampling can reach the same answer. Successful machine performance establishes feasibility for that task only. |
| Generality comes free | **Incorrect** | With a 90/10 task mix, scores of 99 and 50 average 94.1. They beat 90 and 90 overall while math deteriorates. See [inverse scaling](https://arxiv.org/abs/2306.09479). |
| Broad competence is necessary and sufficient for displacement | **Incorrect** | A calculator replaces arithmetic. An expensive general system can lose on cost. Compare tasks at equal quality and price. |
| Training exposure guarantees perfect recall | **Incorrect** | Compression can discard rare facts. Stable weights can preserve omissions. Measure accurate retrieval and abstention. |
| Large context means superior working memory | **Partial** | Position affects retrieval in [long-context experiments](https://aclanthology.org/2024.tacl-1.9/). Test integration of facts across document lengths. |
| Months to days proves a 10,000–1,000,000× speedup | **Incorrect** | Ninety days to three is 30×. Count education and model training consistently, or exclude both. |
| Humans lead universally in novelty, transfer and self-knowledge | **Unproven** | Compare unfamiliar environments with equal feedback. Check whether 80% confidence predicts 80% success in each domain. |
| Intellectual peers protect judgment | **Partial** | Feedback can expose mistakes. Shared assumptions can reinforce them. Seek independent criticism and track actual calibration. |
| Computable implies affordable | **Incorrect** | A program can finish centuries too late. Require feasible time, memory, energy and deployment budgets. |
| Weights can serve repeated queries | **Correct** | A request leaves the weights intact. Concurrent inference still requires hardware, computation and power. |
| Wages converge to the price of electricity | **Incorrect** | The wage covers time across several tasks. Electricity covers one input to one alternative. Compare complete services and labor demand. |
| A benchmark winner can lose on cost | **Correct** | A \$0.10 draft plus \$2 review and a 1% chance of losing \$400 costs \$6.10 on average. A \$5 all-in alternative wins. |
| Half-successful one-cent attempts cost two cents per success | **Partial** | Independent retries with detectable success take two tries on average. Exactly two attempts succeed at least once with probability 75%. Shared errors defeat this model. |
| Inference falls tenfold every year | **Partial** | [Stanford](https://hai.stanford.edu/ai-index/2025-ai-index-report/research-and-development) reports a drop greater than 280-fold for one fixed benchmark. Different tasks have different rates. Reprice a fixed outcome each period. |
| Cheaper tokens guarantee lower bills | **Incorrect** | A tenfold price cut with twenty times the tokens doubles the bill. Include retries, tools and model mix. |
| A \$100 plan replaces \$100,000 of annual work | **Incorrect** | The 1,000× ratio requires equal periods and output. Price a year of correct results with deadlines and recovery. |
| AI removes employment overhead | **Partial** | Some hiring costs disappear. Integration, oversight, liability and vendor changes remain. Compare total incremental costs for both routes. |
| Verification and liability exhaust human value | **Incorrect** | Customers can pay for relationships, presence, authority or personal preference. Test each premium against credible substitutes. |


## Takeoff and the twenty signals

[[03-Knowledge/1-Singularity/01-Foundations/02-Trajectories-RSI-and-Scenarios|Trajectories RSI and Scenarios]] · [[03-Knowledge/1-Singularity/01-Foundations/04-Scarcity-Axioms-and-Verdict-Theory|Scarcity Axioms and Verdict Theory]] · [[03-Knowledge/1-Singularity/01-Foundations/05-The-Post-Labor-Singularity-Bible|The Post Labor Singularity Bible]] · [[03-Knowledge/1-Singularity/01-Foundations/06-The-Complete-Singularity-Compendium|The Complete Singularity Compendium]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/04-Tao-Lin-Anthropic-and-Palisade|Tao Lin Anthropic and Palisade]] · [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/01-Failure-Modes-and-The-Macro-Case-Against|Failure Modes and The Macro Case Against]]

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Seven futures can stress-test a plan | **Correct** | Fast, gradual, stalled, regulated, fragmented, shared and AI 2027 scenarios expose different constraints. They can overlap. They cannot automatically form a probability distribution. |
| Treating a date as immune to evidence establishes it | **Incorrect** | P1–P4 define a scenario. A plan built around it cannot independently support the starting assumptions. |
| AGI by early 2027 and ASI by December 2027 | **Unproven** | Define tasks, reliability, deadline, costs and replication in advance. Different definitions make the forecasts incomparable. |
| 60/25/15 or 55/30/10/5 establish calibrated odds | **Unproven** | Adding to 100 shows normalization. Define exclusive outcomes and compare many forecasts with results. |
| AI 2027 demonstrates a possible path | **Partial** | The narrative assumes research multipliers and transfer from verifiable problems to open research. Tabletop exercises test coherence. Test each multiplier against actual cycle times. |
| AI research accelerates the next cycle | **Partial** | One design day plus nine testing days can improve by at most 10/9 from design alone. Measure time between validated successors. |
| Positive feedback guarantees runaway improvement | **Incorrect** | Each generation can halve remaining design time with fixed testing delays. Growth depends on whether improvements remove the next constraint. |
| A capable research agent makes takeoff irreversible | **Incorrect** | A prototype can lack resources, access or sound evaluation. Require sustained independent improvements at deployment scale. |
| Competition makes racing the only equilibrium | **Incorrect** | If expected losses exceed the advantage of speed, even one actor can prefer delay. Specify payoffs, monitoring and enforcement. Verify actual negotiations separately. |
| Opacity eliminates accountability | **Incorrect** | The [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng) assigns duties and specifies records and oversight. Evaluate responsibility separately from full model interpretability. |
| More power enables more intelligence | **Partial** | Energy and cooling constrain facilities. Efficiency changes work per watt. The Kardashev scale classifies energy use without predicting intelligence. See [IEA scenarios](https://www.iea.org/reports/energy-and-ai/executive-summary). |
| Simulation is likely because simulated observers can be numerous | **Unproven** | [Bostrom’s argument](https://simulation-argument.com/simulation.pdf) depends on consciousness, simulation counts and observer selection. Near-even priors remain assumptions. |
| Physics demonstrates rendering on demand | **Incorrect** | Pixel and clock analogies fit existing observations. Require a distinctive prediction that differs from standard physics. |
| A pause or plateau refutes the thesis | **Partial** | A pause challenges inevitable racing. A plateau challenges fast progress. Neither stops existing automation. Test capability, cost and adoption separately. |

### The twenty gates

The thresholds in trajectory lines 335–381 are proposed signals. Each needs a link to the outcome it predicts.

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| T1a · Half the office battery | **Partial** | Weight by time and consequences. The [METR 50% horizon](https://metr.org/time-horizons/) estimates the human task duration at which the model has a 50% chance of success on the tested task mix. An office benchmark needs its own measurements. |
| T1b · One hundred physical tasks | **Partial** | Measure uptime, intervention and recovery in varied sites. A practiced list can hide brittle performance. |
| T1c · AI supplies 30% of code so research accelerates | **Incorrect** | Code share measures participation. Compare complete research cycles with and without assistance. |
| T1d · Scientific milestones | **Partial** | More candidates can congest validation. Compare independently validated benefits per research dollar. |
| T2a · Ten cents per million tokens determines profitability | **Incorrect** | A paid product can earn above that cost. A free product can lose below it. Test realized margin. |
| T2b · Cheaper robot hours | **Partial** | Compare equivalent useful output per hour after supervision, downtime and service. |
| T2c · 70% internal funding | **Partial** | Cash flow reduces borrowing exposure. Renewal capital and competing uses can still bind. |
| T2d · Two sectors show deflation | **Partial** | Weight sectors by expenditure and isolate other price drivers before inferring economy-wide effects. |
| T3a · Enterprise write access | **Partial** | Permission can sit idle. Count accepted transactions and avoided effort. |
| T3b · One million robots | **Partial** | Installed stock omits utilization. Count productive hours relative to eligible work. |
| T3c · Weekly delegation | **Partial** | Small frequent purchases can shift little spending. Track value and retention. |
| T3d · Twenty governments | **Partial** | A single service per country leaves large differences. Check population coverage, costs and appeals. |
| T4a · Clear liability | **Partial** | Responsibility can be clear while coverage remains unaffordable. Obtain actual terms and exclusions. |
| T4b · Reporting coverage | **Partial** | Visibility alone cannot establish compliance. Test actual regulatory outcomes. |
| T4c · Safety coverage | **Partial** | Provider counts omit volume and quality. Require independent evidence of reduced harm. |
| T4d · Transfer pilots | **Partial** | Enrollment leaves replacement income and sustained funding unresolved. Track outcomes after pilots. |
| T5a · Public approval | **Partial** | Stated trust can differ from reliance. Track use and outcomes by affected group. |
| T5b · Low appeal reversal proves legitimacy | **Incorrect** | High appeal costs can suppress challenges. Independently sample decisions including unappealed cases. |
| T5c · Workers report acceptance | **Partial** | Displaced workers can leave the sample. Track the same cohort over time. |
| T5d · Commons membership establishes consent | **Partial** | Member count omits rights. Test actual voting, exit and payouts. |

> [!quote]- Earlier explanations
> **T1a · Half the office battery.** Weight by time and consequences. A 50% [METR horizon](https://metr.org/time-horizons/) allows half the tasks to fail at that expert duration.

## Employment and who pays

[[03-Knowledge/1-Singularity/01-Foundations/03-Post-Labor-Economics-and-Demand|Post Labor Economics and Demand]] · [[03-Knowledge/1-Singularity/01-Foundations/05-The-Post-Labor-Singularity-Bible|The Post Labor Singularity Bible]] · [[03-Knowledge/1-Singularity/01-Foundations/06-The-Complete-Singularity-Compendium|The Complete Singularity Compendium]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/05-The-Intelligence-Curse-Drago-and-Laine|The Intelligence Curse Drago and Laine]] · [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/01-Failure-Modes-and-The-Macro-Case-Against|Failure Modes and The Macro Case Against]] · [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/02-Quarantined-Claims-and-Research-Queue|Quarantined Claims and Research Queue]]

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Less labor per unit can coexist with more jobs | **Correct** | Output growth and new tasks can offset substitution. See the opening example and [automation research](https://www.nber.org/papers/w25684). |
| Most paid hours already consist of replaceable retrieval | **Unproven** | A job can have many short routine tasks. Weight by hours and feasible adoption. [ILO exposure](https://www.ilo.org/resource/news/one-four-jobs-risk-being-transformed-genai-new-ilo%E2%80%93nask-global-index-shows) measures potential effects. |
| Everyone gets a 10–50× or 2–3× multiplier | **Incorrect** | [Support agents](https://academic.oup.com/qje/article/140/2/889/7990658) resolved 15% more issues per hour. [METR developers](https://metr.org/Early_2025_AI_Experienced_OS_Devs_Study-paper.pdf) took 19% longer in an early 2025 trial. Test each workflow. |
| The Stanford result is a 19% hiring cut | **Incorrect** | [Stanford’s revision](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/) describes a relative employment gap for ages 22–25. Slower hiring contributes. The study alone cannot establish causality. |
| Fewer junior jobs will destroy expertise | **Partial** | Practice matters. Supervised simulations can replace some entry tasks. Follow cohorts through independent performance. |
| Agriculture proves reallocation will save everyone | **Incorrect** | A historical case establishes possibility. Measure new tasks, entry barriers and transition times across other sectors. |
| Consumer demand vanishes with wages | **Incorrect** | Transfers, other jobs, savings, assets and lower prices can sustain demand. Model real income by household and limits to borrowing. |
| Rising e-commerce refutes all consumer weakness | **Incorrect** | A channel can gain share in a shrinking market. Match geography, dates, inflation and product mix. |
| Need alone cannot fund a market | **Correct** | A family can need care without cash. Identify the beneficiary, buyer, authorized payer and collection date. |
| Four or five independent payer pools survive | **Partial** | Agents can spend a principal’s money. Separate transaction channels from sources. Count each budget once. |
| Adding 52%, 48% and 35.9% double counts | **Correct** | Income and expenditure overlap. [BEA](https://bea.gov/help/faq/552) distinguishes public purchases from transfers. The residual after labor need not be spendable capital income. |
| GDP shares imply 1,000× fewer buyers and a \$250,000 contract floor | **Incorrect** | One million dollars funds 1,000 contracts at \$1,000 or four at \$250,000. Derive tickets from reachable buyers and economics. |
| Demand settles at 29–48% of GDP | **Unproven** | Taxes, saving, transfers, credit and prices can all change. Show consumption assumptions by household. |
| Selling into a shrinking payroll destroys the seller | **Partial** | A supplier can capture savings as employment shrinks. Test renewal against the next cheapest option. |
| Governments and firms retain purchasing power | **Partial** | Sales and tax bases can depend on household earnings. Trace each budget to final demand and financing. |
| Efficiency raises total usage | **Partial** | A 50% price cut requires more than double the volume for spending growth. Estimate elasticity and resources per unit. |
| Firms concentrate below and fragment above | **Partial** | Fixed costs favor infrastructure scale. Network effects can also concentrate apps. Measure entry and switching at each layer. |
| Cheap coordination dissolves firms | **Incorrect** | Both internal and external contracting can improve. Compare relative cost, control and disputes. |
| Care becomes relatively expensive | **Partial** | When wages rise elsewhere and care hours stay fixed, costs increase. Check reimbursement, productivity and substitution. |
| Labor loss weakens political bargaining | **Partial** | Employers can rely less on workers. States still face voters, legitimacy and organized opposition. Test each dependency separately. |
| Concentrated intelligence guarantees permanent elite control | **Incorrect** | Competition, taxation and public ownership can change rights. The resource-curse analogy identifies risk. Check effective concentration and votes. |
| Universal income either solves everything or must fail | **Incorrect** | Cash can improve access without conveying control or meaning. Test purchasing power, funding and participation separately. |
| Equity, compute and cash dividends are equivalent | **Partial** | Cash is flexible. Equity fluctuates. Compute requires productive use. Compare liquidity, access and who benefits. |
| Wage-tax erosion forces currency collapse | **Unproven** | Spending, interest, borrowing, tax changes and productivity affect the result. Model the full fiscal balance. |
| Antitrust ensures dominant firms will lose power | **Incorrect** | Authority does not guarantee action or efficacy. Measure entry, prices and switching after remedies. |
| Network communities replace territorial institutions | **Partial** | Members can coordinate services while assets remain subject to local authority. Separate membership from legal jurisdiction. |
| Employment supplies identity and purpose | **Partial** | Jobs can supply both or impose drudgery. Measure security, autonomy, craft and relationships separately. |
| Civil unrest exceeds 92% within 6–24 months | **Unproven** | Compendium line 872 also gives 35–57%. Neither has a calibrated model. Specify place, event and deadline. One outcome alone cannot refute a probability. |

## Scarcity and market power

[[03-Knowledge/1-Singularity/01-Foundations/04-Scarcity-Axioms-and-Verdict-Theory|Scarcity Axioms and Verdict Theory]] · [[03-Knowledge/1-Singularity/01-Foundations/05-The-Post-Labor-Singularity-Bible|The Post Labor Singularity Bible]] · [[03-Knowledge/1-Singularity/01-Foundations/06-The-Complete-Singularity-Compendium|The Complete Singularity Compendium]] · [[03-Knowledge/1-Singularity/02-Markets-and-Industries/01-Human-Needs-and-Value-Chains|Human Needs and Value Chains]] · [[03-Knowledge/1-Singularity/02-Markets-and-Industries/02-Technology-Models-and-Infrastructure|Technology Models and Infrastructure]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/03-Survival-Screen-Scale-and-Ranked-Bets|Survival Screen Scale and Ranked Bets]] · [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/03-Sources-Coverage-Audits-and-Versions|Sources Coverage Audits and Versions]]

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| A1 − Rent requires a rival input | **Incorrect** | A license can exclude buyers while one person’s use leaves another copy available. Separate rivalry, exclusion, bargaining and differentiation. |
| A2 · Exactly eight rival inputs exist | **Incorrect** | Trust can serve many clients at once. A permit can be nonexclusive. R1–R8 overlap and lack an exhaustiveness proof. Use them as prompts. |
| Matter, energy and presence protect profit | **Partial** | A local site can constrain supply. Competition or price limits can transfer the gain. Estimate alternatives and control. |
| Rights and liability capacity protect prices | **Partial** | A right with substitutes confers little power. A guarantee needs a solvent party. Estimate incremental benefit and payout separately. |
| Trust, attention and provenance command premiums | **Partial** | Time is finite. Reputation can scale. Human origin matters only to some buyers. Test repeat purchases at a premium. |
| A3 · Substitution requires H / (Y + Q) above three | **Partial** | With equal outcomes and zero switching cost, a ratio above one saves money. Large transition costs can defeat three. Model savings over actual volume. |
| Verification always gets expensive relative to generation | **Unproven** | A deterministic test can become cheap. A review share can rise while absolute cost falls. Track both. |
| A4 · A fixed two-to-four-year regulatory shelter | **Unproven** | Institutions can change slowly or delegate quickly. Follow the actual duty, effective date and eligible signer. |
| A5 · Demand needs a payer | **Correct** | Tie each sale to a budget and paid renewal. Stable consumer spending cannot refute this requirement. |
| A6 · Margin accumulates at the constraint | **Partial** | A utility can constrain throughput yet earn a capped return. Establish who can set terms and keep the surplus. |
| A7 · Anything a platform can copy is doomed | **Incorrect** | A copy can lack service, relationships and integrations. Measure retention after a credible bundled release. |
| A8 · Durability equals switching cost | **Incorrect** | A restaurant can earn repeat business despite free switching. Separate preference, cost advantages and exit friction. |
| Seven verdicts identify one fate per market | **Partial** | A declining fee and a new subscription can coexist. Define the fee, place, date and material share. A tiny residual can hide a large collapse. |
| Workflow change proves business transformation | **Incorrect** | A new process can leave buyer, unit and price unchanged. Identify which paid unit changes and how much revenue moves. |
| Survival differs from scale and entry | **Correct** | A viable local practice can be inaccessible to outsiders. Test demand, collection, entry, margins and expansion independently. |
| Sixteen needs are distinct markets | **Partial** | Food overlaps survival. Care overlaps health and security. Use needs to identify benefits. Count each transaction once. |
| Eight value chains identify permanent profit pools | **Partial** | Operators can integrate stages. Follow contracts in trades, compliance, software, attention, goods, care, energy and capital. |
| Public value predicts private revenue | **Partial** | Prevention benefits people who never pay the provider. Estimate the share transferred by contract or public budget. |

## Delegation and oversight

[[03-Knowledge/1-Singularity/03-Humanity-Agency-and-Skills/01-Getting-Away-From-Labor-Thesis|Getting Away From Labor Thesis]] · [[03-Knowledge/1-Singularity/03-Humanity-Agency-and-Skills/02-Getting-Away-From-Labor-Guide|Getting Away From Labor Guide]] · [[03-Knowledge/1-Singularity/03-Humanity-Agency-and-Skills/03-Post-AI-Skills-Master-Guide|Post AI Skills Master Guide]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/04-The-Self-Improving-Company|The Self Improving Company]]

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Work is independent of the performer | **Partial** | Identical objects can satisfy specifications. Personal promises and authorized decisions can depend on identity. Include provenance and consent. |
| Labor is interchangeable unencoded work | **Incorrect** | A unique performer earns wages. A written process can still need paid execution. Separate skill, repetition, documentation and compensation. |
| A decision has four stages | **Partial** | Generation, evaluation and selection describe choices. Accountability can precede them or fail entirely. Assign it explicitly. |
| Accountability requires a party able to bear losses | **Partial** | Compensation needs resources. Answerability can also require correction, disclosure or removal. Name the remedy and funded party. |
| An informed veto needs visibility, time, authority and competence | **Correct** | A reviewer lacking any one can approve by ritual. Test whether someone can detect and stop an error before commitment. |
| Competence decays without practice | **Partial** | Decay varies. Repeat blind, unaided cases at intervals and compare error rates. |
| Reversibility and visibility make autonomy safe | **Partial** | Reversing an entry can leave downstream harm. Measure residual exposure after a tested response. |
| Human attention limits manual review | **Correct** | One hour at three minutes per case allows 20 reviews. Automation can improve triage. Measure missed cases too. |
| Security is necessary for control | **Partial** | An outside message can matter through its effect on authorized outcomes. Limit permissions and test recovery. See [NIST](https://www.nist.gov/itl/ai-risk-management-framework). |
| A seven-day labor log identifies all waste | **Partial** | A week can miss seasonal work and interruptions. Compare logs with calendars and output across a representative cycle. |
| Kept work preserves agency | **Partial** | Specification, craft, relationships and authorship can matter independently of wages. Check whether chosen time actually increases. |
| Everyone needs the same hours of kept work | **Unproven** | A personal goal supplies no universal dose. Compare satisfaction, skill and opportunity cost. |
| See, stop, judge and author are distinct functions | **Correct** | Seeing a report does not grant authority. Test intent, permissions, escalation, evidence and revision together. |
| Six boundaries are enough | **Partial** | Spend, reversal, visibility, data, counterparty and time cover common risks. Valid actions can conflict. Check cumulative effects and unknown cases. |
| A per-action cap alone cannot bound total loss | **Correct** | One thousand \$10 commitments create \$10,000 of exposure. Apply aggregate controls across the relevant period. |
| Sent messages are reversible for seconds | **Incorrect** | A recipient can already hold a copy. Classify disclosure at release. |
| More agents mean more capacity | **Partial** | Roles, runs and concurrent workers differ. Measure validated throughput, queue age, peak load and review time. |
| One thousand six-minute runs equal 100 agent-hours | **Correct** | Dividing by 24 gives 4.17 average simultaneous runs. One thousand registered agents at 10% duty instead average 100 simultaneous runs. |
| Daily cost is \$170 | **Partial** | 100 × \$0.50 + \$20 + \$100 works for distinct costs. G8 also includes orchestration in its hourly definition. Reconcile to one bill. |
| Random checks can detect a recurring defect | **Correct** | For independent events with perfect recognition, detection = 1 − (1 − p)ⁿ. At 2%, 50 checks give 63.6% and 200 give 98.2%. |
| All 18 sample sizes are exact minima | **Incorrect** | Use the ceiling of log(1 − confidence) / log(1 − rate). At 2% and 99% use 228. At 0.1% and 90% use 2,302. See the table below. |
| A smaller sample teaches nothing | **Incorrect** | At 2%, ten checks still have 18.3% detection probability. Report low power. A clean small sample cannot establish safety. |
| Divide detected rate by recognition probability | **Partial** | This assumes zero false alarms. With sensitivity q and false-positive rate f, observed rate = pq + (1 − p)f. Estimate both. |
| Review everything whenever pL exceeds review cost | **Incorrect** | At 2% × \$5,000, gross risk is \$100. A review preventing 10% saves \$10 against \$25 cost. Compare preventable loss with cost, subject to mandatory duties. |
| Full review removes all losses | **Incorrect** | At 80% prevention, 1,000 cases still carry \$20,000 expected loss plus \$25,000 review cost. The worked example assumes perfect prevention. |
| Stratified audits reveal fleet reliability | **Partial** | Oversampling rare groups distorts a simple average. Weight by actual volumes. Sample different dates and systems to expose shared errors. |
| Alarms solve rare failures | **Partial** | A fixed rule can miss unfamiliar errors. Combine targeted controls with independent samples and downstream reports. |
| Twenty predictions monthly detect meaningful drift | **Unproven** | At 50% success, the standard error over 20 independent outcomes is about 11 percentage points. Define the minimum relevant change first. |
| Fewer escalations justify autonomy | **Partial** | A system can stop recognizing problems. Measure missed escalations and downstream losses on blind cases. |
| Backups, logging and external stops guarantee recovery | **Partial** | Records can omit actions. A stop cannot reverse prior commitments. Test restoration and unresolved obligations. |
| Templates and a 90-day calendar prove readiness | **Partial** | Worked cases show internal feasibility. Advance only after a bounded trial saves time and passes recovery checks. |

### Correct minimum sample sizes

Field guide G6, lines 2267–2282. Each entry gives the smallest independent sample with the requested probability of seeing at least one defect.

| Defect rate | 90% | 95% | 99% |
|---|---:|---:|---:|
| 10% | 22 | 29 | 44 |
| 5% | 45 | 59 | 90 |
| 2% | 114 | 149 | **228** |
| 1% | 230 | 299 | 459 |
| 0.5% | 460 | 598 | 919 |
| 0.1% | **2,302** | 2,995 | 4,603 |

The guide gives 229 and 2,301 in the highlighted cells. The first is conservative by one. The second falls just short. For a fixed batch without replacement, use the finite-population calculation in the thesis.

### Additional tests of the operating guide

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| The small worked cases have wide uncertainty | **Correct** | Approximate 95% Wilson intervals for 1/12, 2/24 and 2/20 are 1.5–35.4%, 2.3–25.8% and 2.8–30.1%. A one-tenth-point rounding difference is immaterial. |
| A successful holdout establishes readiness | **Incorrect** | One success cannot bound the miss rate tightly. Test more independent cases before expanding authority. |
| An operator-hour equals validated actions times unit value less cost | **Partial** | Use incremental value before costs. Avoid double counting gains from earlier actions. Deduct alternative uses of time. |
| Encoding work creates capital | **Partial** | Future savings must exceed specification, maintenance and retraining costs before the process changes. Estimate useful life and reuse. |
| A good brief pays for every error prevented | **Partial** | Only incremental prevented errors count. Compare similar work before and after changing the brief. |
| Testing two time horizons makes a policy durable | **Partial** | A rule can survive both scenarios because they share assumptions. Test loss of access, noisy evidence and different operator capacity. |
| Passing the written checks proves the desired result | **Incorrect** | A specification can omit a requirement. The delivery case records a defect without a failed check. Audit outcomes independently. |


## The self-improving company

[[03-Knowledge/1-Singularity/01-Foundations/06-The-Complete-Singularity-Compendium|The Complete Singularity Compendium]] · [[03-Knowledge/1-Singularity/03-Humanity-Agency-and-Skills/01-Getting-Away-From-Labor-Thesis|Getting Away From Labor Thesis]] · [[03-Knowledge/1-Singularity/03-Humanity-Agency-and-Skills/02-Getting-Away-From-Labor-Guide|Getting Away From Labor Guide]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/04-The-Self-Improving-Company|The Self Improving Company]] · [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/01-Failure-Modes-and-The-Macro-Case-Against|Failure Modes and The Macro Case Against]]

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| A firm is a policy loop | **Partial** | Feedback describes learning. The firm also has ownership, contracts and competing objectives. Follow changes through durable outcomes. |
| A proposal alone is no improvement | **Correct** | Unshipped ideas cannot change results. Retained policies can also cause harm. Compare effects with a credible alternative over time. |
| Every scalar objective fails | **Incorrect** | A bounded task can have one objective such as minimizing distance. Use hard limits for unacceptable outcomes and explicit trade-offs elsewhere. |
| More than one change teaches nothing | **Incorrect** | A randomized factorial experiment can measure interactions. For interacting factors, use planned comparisons. |
| Improving a nonbinding process destroys value | **Incorrect** | An idle step can still waste energy or create peak delays. Compare total benefit with opportunity cost. |
| Learning costs cannot decline with model cost | **Incorrect** | If generation costs 80 of 100 units and halves, total cost falls to 60 with other costs fixed. |
| A policy competition selects winners | **Partial** | Repeated comparisons favor lucky candidates. Use independent tests and measure profit after deployment. |
| Two rising scores prove real learning | **Incorrect** | Both samples can share leakage or seasonality. Use fresh cases and concurrent comparisons. |
| A flat holdout proves gaming | **Incorrect** | Noise and different case mixes can explain divergence. Examine incentives and data quality before assigning intent. |
| Cash buffers eliminate ruin | **Partial** | Correlated obligations can exceed a modeled cap. Stress simultaneous refunds, delayed collections and operating losses. |
| Founder cash per review hour is an internal rate of return | **Incorrect** | Cash per hour measures productivity. Financial IRR solves for a discount rate over timed cash flows. Track both. |
| Four hours is a universal biological limit | **Unproven** | A personal schedule lacks a universal dose-response demonstration. Track sustainable performance and errors. |
| More agents improve results | **Partial** | Independent work can run in parallel. Shared queues and conflicting changes consume time. Compare with one agent at equal cost. |
| A firm can automate oversight of itself | **Partial** | The optimizer can influence its own score. Keep authority over objectives, evaluation and risk limits independent. |
| Cash first, measurement later | **Partial** | Sales expose real problems. A missing baseline makes improvement hard to prove. Record costs and permissions before the trial. |

## Forecasts and the people behind them

[[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/01-AI-Leaders-and-Disagreement-Map|AI Leaders and Disagreement Map]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/02-Outside-Hypotheses-and-Signals|Outside Hypotheses and Signals]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/03-Salim-Ismail-Organizational-Singularity|Salim Ismail Organizational Singularity]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/04-Tao-Lin-Anthropic-and-Palisade|Tao Lin Anthropic and Palisade]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/05-The-Intelligence-Curse-Drago-and-Laine|The Intelligence Curse Drago and Laine]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/06-Neil-McDevitt-Two-Year-Archive|Neil McDevitt Two Year Archive]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/07-Builders-Map-and-Profiles-Directory|Builders Map and Profiles Directory]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/4.4-Builders-Map.csv|4.4 Builders Map.csv]]

These verdicts test the inference drawn from each account. A person’s published prediction is evidence of their position. Its truth requires an independent test.

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Altman, Amodei, Hassabis and Musk establish a consensus date | **Unproven** | Definitions and incentives differ. Match original dates, milestones and accuracy. Shared assumptions weaken independence. |
| Sutskever, Hassabis and Liang establish continual learning as the missing ingredient | **Unproven** | Research interest establishes neither necessity nor sufficiency. Test retention against retrieval and retraining. |
| LeCun establishes an architectural ceiling | **Unproven** | A current failure cannot prove impossibility. A tool-assisted result changes the architecture. Specify the disqualifying task first. |
| Bengio and Hinton identify control risks | **Partial** | A demonstrated failure mechanism warrants study. It does not quantify real-world frequency. [Anthropic](https://alignment.anthropic.com/2026/agentic-misalignment-summer-2026/) separates simulations from field incidents. |
| H01 − Agent reliability governs adoption | **Partial** | Reliable agents can lack data access, authority or a paying customer. Compare actual reasons for stalled deployments. |
| H02–03 · World-model gaps and ARC create durable evaluation firms | **Unproven** | A hard problem can be solved or tested internally. Check external paid renewals after model upgrades. |
| H04–05 · Concentration and compute spending sustain returns | **Partial** | Capacity growth can also reduce prices. Compare collections, utilization and financing with announced commitments. |
| H06 · Abundance depends on distribution | **Partial** | Supply can grow while some groups lose access. Measure delivered cost and real disposable income by group. |
| H07–08 · AI speeds scientific progress | **Partial** | Candidate generation can congest validation. Compare accepted results per dollar and time to verified application. |
| H09 · Continual learning determines takeoff | **Unproven** | Better adaptation can coexist with fixed physical delays. Measure end-to-end research time. |
| H10–12 · Governance risks generate commercial demand | **Partial** | Concern can produce internal controls or abandonment. Require a funded obligation, eligible supplier and measurable remedy. |
| H13–17 · Archive leads support a prediction | **Unproven** | Missing Karpathy posts, selected social samples, McDevitt and LeCun extracts and secondary income claims need dated originals. Check selection bias separately. |
| H18 · Emulation economics predicts wages | **Partial** | Cheap copies can compete for tasks under free entry. Specify feasibility, rights, replication costs and resource limits. |
| H19 · Spatial models unlock physical labor | **Partial** | Perception helps. Reliability, lifetime and maintenance still constrain cost. Measure useful work per paid hour across sites. |
| Ismail’s 74% coordination share is recoverable | **Unproven** | Coordination can prevent errors. Removing meetings can move work to exceptions. Time complete processes before and after redesign. |
| Fast handling plus escalation cuts cost | **Partial** | Confidence can mislead. Route by measured accuracy within each class and the consequence of failure. |
| Hierarchy exists solely because information travels slowly | **Incorrect** | Organizations also allocate ownership, dispute resolution and capital. Measure what each approval protects. |
| Earlier transitions predict an eight-to-ten-year adjustment | **Unproven** | Few historical cases cannot determine a stable acceleration factor. Compare diffusion, retraining and real wages separately. |
| Reinvesting freed capacity always beats layoffs | **Partial** | New work needs buyers. Compare incremental profit, retention value and cash runway. |
| Tao Lin’s timeline implies permanent unemployment | **Unproven** | Velocity alone establishes neither comprehensive substitution nor adoption. Require sustained cost advantages across occupations. |
| Dependence on US and Chinese suppliers weakens other states | **Partial** | Concentration increases exposure. Local capability and alliances affect bargaining. Check actual alternatives. |
| Gradual delegation can erode control | **Partial** | Individually reasonable transfers can remove practice and authority. Track important decisions that humans can still evaluate and reverse. |
| A fourfold slowdown or unilateral pause resolves risk | **Unproven** | Effects depend on other actors and how the extra time is used. Compare actual risk reduction and diffusion. |
| The intelligence curse weakens citizens’ leverage | **Partial** | Firms can depend less on labor while states still need legitimacy, consumption and cooperation. Track each channel independently. |
| Avert, diffuse and democratize preserve agency | **Partial** | Access can spread capability and risk. Ownership without votes can leave control concentrated. Test rights, safeguards, exit and use. |
| McDevitt’s four defenses are exhaustive and networks last forever | **Incorrect** | Members can leave or join several groups. Check retention, rights and continued service cost. |
| Private tuning and six to nine models produce the best system | **Unproven** | More components add latency and shared errors. Measure each incremental improvement against a simpler baseline. |
| A large service economy implies 100× software growth | **Incorrect** | A \$100 service replaced by \$5 software transfers only \$5 in revenue. Estimate adoption and retained spending. |
| Agent purchasing eliminates websites | **Partial** | Discovery can change while supplier sites remain sources of proof, terms and transactions. Track assisted sales and conversion. |
| Executable communities replace service firms | **Partial** | A community can share process and reach. Validate paid transactions, repeat use, refunds and organizer dependence. |
| A sparse directory reveals uncontested markets | **Incorrect** | The sample can miss contractors, auditors and providers. Identify incumbents in the buyer’s actual procurement process. |
| The contract grid has 30 empty cells | **Correct** | The 12 × 4 grid contains 30 empty, eight thin and ten occupied classifications. It measures this directory only. |
| The CSV documents 1,018 independent beliefs | **Incorrect** | All 1,018 rows mark future, thrive, build and incentive fields pending. Only 33 include a second source field. Use dated profile evidence separately. |
| The India counts can coexist | **Correct** | 72 rows belong to the India cluster. The India flag covers 81, including nine in other clusters. Select the correct denominator. |

### What the profile directory can establish

The 30 deep profiles, 20 operator profiles, 150 selected profiles and 818 compact profiles add to 1,018. Parts III and IV often label statements as inferences. A company strategy can show what its leaders funded. It cannot establish what a particular person predicted or what an outsider can profitably copy.

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Frontier labs · A roadmap proves future performance | **Unproven** | Check independent cost, task reliability and matched release dates. A target is not a measured result. |
| AI apps · Adoption demonstrates pricing power | **Partial** | Compare paid retention after competing models improve. Free usage can grow during margin declines. |
| Compute · Announced demand implies durable chip margins | **Partial** | Orders can overlap or move. Test deliveries, utilization and realized pricing after capacity expands. |
| Energy · Grid pressure makes every project viable | **Partial** | A region can face shortages while a site lacks access. Check connection, funding and contracted demand. |
| Robotics · Demos imply scalable generality | **Partial** | Track paid uptime, maintenance, human intervention and task variety in unfamiliar environments. |
| Space and public projects · Ambition converts to procurement | **Unproven** | Check actual awards, milestone receipts and delivery cost. Product ambition leaves procurement unresolved. |
| Health · Data access assures leadership | **Partial** | Rights, representativeness, validation and acceptance determine value. Compare outcomes independently. |
| Finance · Transfer volume translates to income | **Partial** | Compute retained fees after settlement cost, losses and customer incentives. |
| Vertical software · Installed access prevents switching | **Partial** | Test retention after export, interoperability and competing integrations become practical. |
| India · The sample predicts national opportunity | **Unproven** | A curated directory lacks representative sampling. Compare actual local contracts and qualified suppliers. |
| Investors · A portfolio proves a growth thesis | **Unproven** | Funding shows commitment. Measure net realized returns across successes and failures. |
| Public commentators · Visibility equals accuracy | **Unproven** | Score dated statements against predefined outcomes, including misses and revisions. |

## Personal strategy and skills

[[03-Knowledge/1-Singularity/01-Foundations/01-Intelligence-and-Computation|Intelligence and Computation]] · [[03-Knowledge/1-Singularity/01-Foundations/05-The-Post-Labor-Singularity-Bible|The Post Labor Singularity Bible]] · [[03-Knowledge/1-Singularity/01-Foundations/06-The-Complete-Singularity-Compendium|The Complete Singularity Compendium]] · [[03-Knowledge/1-Singularity/03-Humanity-Agency-and-Skills/01-Getting-Away-From-Labor-Thesis|Getting Away From Labor Thesis]] · [[03-Knowledge/1-Singularity/03-Humanity-Agency-and-Skills/02-Getting-Away-From-Labor-Guide|Getting Away From Labor Guide]] · [[03-Knowledge/1-Singularity/03-Humanity-Agency-and-Skills/03-Post-AI-Skills-Master-Guide|Post AI Skills Master Guide]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/06-Neil-McDevitt-Two-Year-Archive|Neil McDevitt Two Year Archive]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/05-Sovereignty-Doctrine-and-Prep-Playbook|Sovereignty Doctrine and Prep Playbook]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/06-Phase-1-and-2-Post-Labor-Playbooks|Phase 1 and 2 Post Labor Playbooks]]

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Ownership beats wages by arithmetic | **Partial** | Reinvested gains compound. Losses compound too. Wages can rise and fund ownership. Compare liquidity, risk and after-cost returns. See [Investor.gov](https://www.investor.gov/introduction-investing/getting-started/asset-allocation). |
| Distribution beats creation | **Partial** | Abundant products increase the value of discovery. Outstanding products can attract demand directly. Compare the next dollar of quality with the next dollar of reach. |
| Trust outranks content | **Partial** | Reputation lowers checking costs. Independent proof can substitute. Measure the premium after controlling for quality. |
| Physical scarcity guarantees appreciation | **Incorrect** | An unused building costs money. A digital right can earn fees. Require demand, control and after-maintenance returns. |
| Speed beats timing | **Partial** | Reversible trials generate information. Early irreversible bets destroy options. Compare learning benefits with waiting. |
| Selling outcomes beats selling hours | **Partial** | Buyers can control results. Define attributable changes and limit scope for outcomes under external control. |
| Productizing removes labor constraints | **Partial** | Support and sales can grow with volume. Track contribution and staff hours per customer after expansion. |
| Delivery is the sole credible signal | **Incorrect** | References, funded guarantees and independent audits also convey information. Make credible promises and compare delivery. |
| Presence, shipping and direction are human by necessity | **Incorrect** | Robots act, software delivers and optimizers choose subgoals. Identify what people prefer or require humans to retain. |
| Today is the last paid implementation gap | **Unproven** | New tools can generate migration and coordination jobs. Monitor renewals, price and substitution. |
| Daily posting and one fixed learning order are optimal | **Unproven** | More posts can reduce research time. Compare paid conversations and independent competence per hour. |
| Routine skills and coding become worthless within 36 months | **Incorrect** | Details help reviewers find errors. Separate learning value from market price. Practice enough to specify, test and recover work. |
| Four daily hours suffice for an 8–12-hour founder plan | **Partial** | Fewer hours reduce capacity. Use one time budget across selling, delivery, supervision and recovery. |
| Accessibility reports, Shopify, fleet compliance or billing repair is the unique best entry | **Unproven** | Each needs a different buyer and authority. Compare actual access, paid scope and net delivery time under identical constraints. |
| Cold email produces modest expected sales at the stated rates | **Correct** | 125 × 0.0045 × 0.5 × (0.25 to 0.50) gives 0.070–0.141 weekly sales. At \$1,490, expected monthly gross is about \$454–908. |
| Warm contacts and short videos rescue the funnel | **Unproven** | Weekly introductions can run out. Deduplicate buyers and track collected cash per hour by channel. |
| Stop after zero sales in 50 attempts | **Partial** | At a true 2% conversion rate, zero wins still occurs about 36% of the time. A budget stop cannot establish zero demand. |
| Billing errors create a sale | **Partial** | A mismatch can be harmless or already refundable. Measure incremental recovery after false alarms and existing remedies. |
| A fee under \$10,000 bypasses procurement | **Incorrect** | Sensitive data and vendor policies can trigger review at any price. Obtain the actual approval path. |
| A 5% API bill ensures 90% gross margin | **Incorrect** | With 12% other direct costs the margin is 83%. Include support, review, payment fees and rework. |
| All-inclusive pricing protects small buyers | **Partial** | Scope and usage risk move to the seller. Bound volumes, price exceptions and check real invoices. |
| A client signature eliminates provider exposure | **Incorrect** | A signature can assign a decision. It cannot establish immunity for other conduct. Separate preparation, approval and regulated duties. |
| Avoiding filing makes offshore tax support permissible | **Incorrect** | Disclosure and use can matter separately. [IRS guidance](https://www.irs.gov/pub/irs-drop/rp-13-14.pdf) addresses consent and offshore disclosures. Verify actual applicability before data transfer. |
| A zero-cost India launch and fixed tax rules work for all cases | **Unproven** | Customer terms, service classification, residence and payment route vary. The notes do not establish a particular transaction’s clearance or current fees. |
| Each engagement creates reusable data rights | **Incorrect** | Access for delivery differs from permission to retain, combine or license records. Establish allowed uses before assigning resale value. |
| Data leads automatically to community and assets | **Partial** | Users need reciprocal value. Acquisitions need financing and operating skill. Test each transition separately. |
| Seller financing guarantees control | **Unproven** | Sellers can reject terms. Model control, debt priority, working capital and integration failure. |
| No personal guarantee means no downside | **Incorrect** | Claims, time, expenses and locked funds remain. Separate company obligations and personal exposure. |
| A fixed 30% allocation or full hard-asset conversion is optimal | **Unproven** | These rules ignore liabilities, horizon and liquidity. Compare access and risk under combined shocks. The notes supply no universal allocation. |
| Forced selling is the main wealth risk | **Partial** | Sound assets can be sold before recovery. Permanent impairment can also destroy value. Test asset quality and funding duration. |
| Three regimes exhaust all wealth risks | **Incorrect** | Inflation, deflation and access restrictions can affect several holdings together. Check concentration, enforceable rights and liquidity. |
| Local tools, community and mobility create independence | **Partial** | Local models need power. Banks can share a payment network. Test recovery paths for common dependencies. |
| Standard health panels optimize performance | **Unproven** | Individual risks and false positives affect screening value. [WHO guidance](https://www.who.int/publications/i/item/9789289054782) weighs benefits against harms. Business goals cannot establish an individual clinical protocol. |

### What the preparation score measures

The personal playbook at lines 567–577 assigns 20 points each to runway and owned income. It assigns 15 each to jurisdictions, trust, health and documentation. The weights add to 100.

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| The score stays between zero and 100 | **Partial** | Use fractions from zero to one for percentages. Count distinct documents against the stated six. Specify treatment of zero income and negative balances. |
| A high score guarantees independence | **Incorrect** | A person can receive 80 points with no runway. A missing document can block a deal despite a high score. Separate critical conditions. |
| Ten contacts or three jurisdictions guarantee resilience | **Unproven** | Contacts can face the same disruption. Legal options can share dependencies. Check availability, costs and response time. |
| A service must become an asset immediately | **Partial** | A profitable service can fund a later asset. Track time, recurring cash and client dependence. Early asset acquisition can shorten runway. |


## Wealth and business scale

[[03-Knowledge/1-Singularity/01-Foundations/04-Scarcity-Axioms-and-Verdict-Theory|Scarcity Axioms and Verdict Theory]] · [[03-Knowledge/1-Singularity/01-Foundations/06-The-Complete-Singularity-Compendium|The Complete Singularity Compendium]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/01-The-41-Opportunities-Census|The 41 Opportunities Census]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/02-Opportunity-Rankings-and-Capital-Ladder|Opportunity Rankings and Capital Ladder]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/03-Survival-Screen-Scale-and-Ranked-Bets|Survival Screen Scale and Ranked Bets]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/04-The-Self-Improving-Company|The Self Improving Company]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/05-Sovereignty-Doctrine-and-Prep-Playbook|Sovereignty Doctrine and Prep Playbook]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/06-Phase-1-and-2-Post-Labor-Playbooks|Phase 1 and 2 Post Labor Playbooks]] · [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/01-Failure-Modes-and-The-Macro-Case-Against|Failure Modes and The Macro Case Against]] · [[03-Knowledge/1-Singularity/Glossary-and-Ontology|Glossary and Ontology]]

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Market size, revenue, profit and owner cash differ | **Correct** | A payment can fund suppliers, taxes, debt and reinvestment before the owner receives anything. Reconcile actual distributions separately. |
| Profit equals retained cash and net worth equals gross assets | **Incorrect** | An unpaid invoice can show profit. A \$100 asset with \$90 debt contributes \$10 of net worth. Use cash flow and assets less liabilities. |
| Nine capital bands form an ordered path | **Partial** | Deposits, partnerships and financing can change the order. Require actual cash, rights and repeatable economics at each transition. |
| Personal interest predicts execution | **Unproven** | Interest can sustain effort. It cannot establish sales access or credentials. Compare actual paid work, retention and hours. |
| Reaching \$500M from \$1M in 36 months requires 18.84% monthly | **Correct** | The constant rate is 500^(1/36) − 1. It implies a four-month doubling. Survival probability requires a starting cohort. |
| The doubling time applies to every base | **Incorrect** | From \$30M the requirement is 8.13% monthly and an 8.87-month doubling. Growth from zero has no compound rate. |
| Revenue per worker implies 144 people at \$500M | **Partial** | At \$3.48M each the division works. At \$610,000 it gives 820. Include contractors and outsourced costs before estimating staff. |
| Time among winners predicts a newcomer’s odds | **Incorrect** | Conditioning on hitting \$30M removes failures. Measure the fraction of an entry cohort reaching it by a deadline. |
| Zero of eleven examples proves a universal funding floor | **Incorrect** | The sample can miss bootstrapped outliers. Check selection, financing definitions and historical cash reinvestment. |
| Contract size changes the customer count | **Correct** | At \$250,000 annually, \$500M requires 2,000 full accounts. At \$10,000 it needs 50,000. Model churn, ramp and achievable share. |
| A franchise needs \$104M revenue for \$20M in owner cash | **Partial** | At 19.3 cents per dollar the result is \$103.63M. Test the fraction after financing, tax, reinvestment and dilution. |
| A large liability provider is a \$500M business by definition | **Incorrect** | A well-capitalized insurer can serve a small niche. Estimate premium, volume and renewal. |
| Reserve needs become \$125M or \$17.7M | **Partial** | The \$17.68M and \$125M figures illustrate the standard deviation of losses across 50 copies of a block with assumed \$2.5M loss standard deviation. The cases assume zero and perfect positive correlation between blocks. The original reserve figure does not establish that assumption. |
| A shared model makes all losses perfectly correlated | **Incorrect** | Different clients can fail independently. With equal variances and common pairwise correlation, variance of the sum is nσ²[1 + (n − 1)ρ]. |
| Multiple vendors ensure diversification | **Partial** | Vendors can share data, infrastructure and customers. Stress common causes and extreme losses. |
| Positive illustrative margin proves capital feasibility | **Incorrect** | The 33.5% margin and 4% capital cost are assumed. Obtain actual coverage, exclusions and financing terms. |
| Data licensing alone has zero reserves | **Incorrect** | Removing a guarantee removes one exposure. Rights, continuity and accuracy obligations remain. Model loss and working capital for each contract. |
| Compliance records, physical licenses and title verification rank first | **Unproven** | Low-price incumbents, local staffing and trusted registries can block entry. Compare attainable prices for the same operator. |
| Grid brokerage and urgent incidents pay quickly | **Partial** | Incumbents can control access. Measure procurement and first payment. A hard 2032 expiry has no demonstrated clock. |
| Workers’ compensation survives labor displacement | **Partial** | At fixed rates, payroll-linked premiums decline with covered payroll. Changing rates can offset losses. This conflicts with an absolute no-payroll rule. |
| A trucking insurance cycle turns in mid-2027 | **Unproven** | A date cannot establish future severity or premiums. Use renewal quotes and mature losses. |
| Franchises must fail as unit growth slows | **Incorrect** | A firm can gain share or change fees. Test operator returns, closures and retention. |
| A \$20–149 product refutes a \$2,000–5,000 service | **Partial** | Compare identical scope and responsibility. Ratios across the quoted extremes span 13.4× to 250×. Distinct managed work needs a separate quote. |
| Asset-linked premiums always grow with automation | **Partial** | Automation can cut contract value per job. Cargo, machinery, surety and verification fees depend on volume, rates and who accepts the evidence. |
| \$99,323 cash, \$4.05M and \$121.56M net worth are medians | **Unproven** | A modeled path lacks percentiles without distributions of sales, losses, dilution and exits. Include failed acquisitions and reconcile cash flows. |

> [!quote]- Earlier explanations
> **Reserve needs become \$125M or \$17.7M.** Multiplying \$2.5M by 50 or √50 produces the endpoints. Expected loss grows with volume even under independence. Apply square-root scaling to uncertainty only.

### Fifteen candidate businesses

The scale note lists these candidates at lines 857–899. Each test identifies what a buyer values and what can defeat the proposed advantage.

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| 1 · Custody protects asset owners | **Partial** | Title and protection have value. Customer safeguards, operating capital and access to established custodians constrain entry. |
| 2 · Title verification is easy to enter | **Partial** | An independent check helps where records conflict. Acceptance by a lender or buyer matters more than producing a report. |
| 3 · Liability structuring commands durable fees | **Partial** | Allocation of loss matters. Local authority, enforceability and existing counsel determine what remains for a newcomer. |
| 4 · Protection services resist automation | **Partial** | A buyer can need protection while buying less human labor. Test service obligations and bundled alternatives. |
| 5 · Compliance records create lock-in | **Partial** | Deadlines support demand. Portability and inexpensive incumbents limit price. Measure actual switching and avoided work. |
| 6 · State-funded care has a floor | **Partial** | Need persists. Reimbursement, staffing and payment delays determine whether delivery covers cost. |
| 7 · Public procurement offers large contracts | **Partial** | Headline spending leaves eligibility, payment cycles and competition unresolved. Require a viable procurement route. |
| 8 · Licensed trade operations scale cheaply | **Partial** | Partner labor expands capacity. Unit economics must cover royalties, training, quality failures and supervision. |
| 9 · Certification sells a signature | **Partial** | A signature has value where buyers recognize the issuer and accept its scope. Test accreditation and audit cost. |
| 10 · Grid access pays a broker | **Partial** | Scarcity rewards holders of usable rights. Introductions alone do not control capacity. |
| 11 · Professional accountability keeps work human | **Partial** | A duty can remain while preparation automates. Track billable involvement and the actual required credential. |
| 12 · Machine attestation combines high margin and scale | **Unproven** | A buyer must value independent review. Compare fees with insurance, correlated harm and staff time. |
| 13 · Live participation is durable | **Partial** | Finite venues support premiums with sufficient attendance. Test occupancy and repeat spending under weaker income. |
| 14 · Human origin automatically earns a premium | **Unproven** | A certificate creates information. Value requires buyers who prefer it enough to pay for verification. |
| 15 · An installed base guarantees repair demand | **Partial** | Physical assets deteriorate. Replacement costs, parts and contracts determine the serviceable share. |


## The scorecards under test

[[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/01-The-41-Opportunities-Census|The 41 Opportunities Census]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/02-Opportunity-Rankings-and-Capital-Ladder|Opportunity Rankings and Capital Ladder]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/03-Survival-Screen-Scale-and-Ranked-Bets|Survival Screen Scale and Ranked Bets]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/07-Sovereign-25-Offers-and-Adversarial-Audits|Sovereign 25 Offers and Adversarial Audits]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/3.1-Records-41.csv|3.1 Records 41.csv]] · [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/03-Sources-Coverage-Audits-and-Versions|Sources Coverage Audits and Versions]]

### Can another reader reproduce the money scores?

**Two tests give different answers.** If I try every allowed payment speed and every WOUNDED adjustment, 11 of 40 scores are possible and 29 are outside the permitted choices. If I use the four inputs printed in each worked example, only MC-06 rounds to its published score. The other 39 differ. The separate RS-04 care offer has no inputs. The gap shows where the score departs from the calculation. It does not identify the reason.

The formula ranks MC-04 first at 96 and MC-06 second at 92.67. The published list reverses them after a four-point deduction for MC-04. CAP-N1 has the fourth-highest calculated score at 83.5. Its published 33 reflects a view about its scale. A score alone cannot establish demand or earnings. [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/02-Opportunity-Rankings-and-Capital-Ladder#Recalculation with the stated inputs|Full calculation for every row]].

> [!quote]- Earlier wording
> **29 of 40 testable rows cannot be reconstructed from the four published factors alone.** One additional row lacks inputs. Some prose explicitly changes the result after calculation. This is a test of the formula, not an accusation of fabrication.

Holding the stated commercial adjustments fixed and varying only payment speed gives 33 mismatches in 40 rows. RS-07, MC-05, SW-02 and RS-06 lose their possible matches. Fixing the payment speed as well gives 39 mismatches.

The ranking states weights of 40% for commercial status, 30% for execution, 20% for entry band and 10% for cash speed. I used the leading execution number shown for each ranked variant. I allowed all three impaired commercial values and all five published speed scores. I used 50 for tuition. I allowed either direction at a rounding tie.

“Possible” means at least one combination produces the printed score. The range spans the lowest and highest results. Scores between the endpoints can still be impossible because the inputs are discrete. Impact rank and score come from the separate impact table. They describe preferences without enough per-factor inputs to reproduce them.

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| MC-06 rounds to 93 | **Correct** | Lines 560–562 use 36 + 26.67 + 20 + 10 = 92.67. The fastest cash tier is a judgment for a 7–30 day cycle. |
| MC-04 gets 92 by the formula | **Incorrect** | Line 579 calculates 96 then subtracts four points for limited scale. Separate the override from the calculation. |
| RS-01 rounds from 90.2 to 91 | **Incorrect** | Line 600 rounds upward. Nearest-integer rounding gives 90. Record the extra point as judgment. |
| CAP-N1 gets 33 by the formula | **Incorrect** | Line 1067 reports 83.5 then reduces it to 33 because of scale. The change from the exact score is −50.5 points. The gap from the rounded 84 is −51. |
| High impact and high cash identify a uniquely best option | **Partial** | Different priorities produce different ranks. Energy moves from cash rank 25 to impact rank 1. Specify founder, timeframe and objective before combining scores. |
| Record and ranking counts differ in composition | **Correct** | The rankings remove CAP-X1 and split RS-04. Compare identical variants. The second RS-04 row covers standalone care. |

| Cash rank | ID | Score | Formula range | Broad range test | Impact rank | Impact |
|---|---|---|---|---|---|---|
| 1 | MC-06 | 93 | 84.2–92.7 | Possible | 34 | 26 |
| 2 | MC-04 | 92 | 87.5–96.0 | Mismatch | 38 | 16 |
| 3 | RS-01 | 91 | 84.2–92.7 | Mismatch | 32 | 30 |
| 4 | RS-04 | 80 | 67.5–80.0 | Possible | 19 | 56 |
| 5 | BIO-02 | 78 | 73.5–82.0 | Mismatch | 2 | 90 |
| 6 | RS-07 | 77 | 68.2–80.7 | Possible | 36 | 22 |
| 7 | P-INF | 75 | 73.5–82.0 | Possible | 13 | 68 |
| 8 | RS-05 | 72 | 68.2–80.7 | Possible | 29 | 36 |
| 9 | RS-02 | 68 | 57.5–70.0 | Possible | 20 | 54 |
| 10 | SW-06 | 66 | 54.2–66.7 | Mismatch | 22 | 50 |
| 11 | MC-05 | 64 | 54.2–66.7 | Possible | 23 | 48 |
| 12 | SW-02 | 62 | 57.5–70.0 | Possible | 26 | 42 |
| 13 | RS-03 | 60 | 57.5–70.0 | Possible | 25 | 44 |
| 14 | SW-01 | 58 | 54.2–66.7 | Possible | 21 | 52 |
| 15 | RS-06 | 57 | 50.8–63.3 | Possible | 16 | 62 |
| 16 | SW-05 | 56 | 64.8–77.3 | Mismatch | 33 | 28 |
| 17 | P-ROB | 55 | 57.5–70.0 | Mismatch | 7 | 80 |
| 18 | MC-01 | 54 | 57.5–70.0 | Mismatch | 30 | 34 |
| 19 | MC-02 | 53 | 64.8–77.3 | Mismatch | 35 | 24 |
| 20 | BIO-03 | 52 | 64.8–77.3 | Mismatch | 11 | 72 |
| 21 | SW-03 | 51 | 50.2–62.7 | Mismatch | 9 | 76 |
| 22 | P-MFG | 48 | 50.2–62.7 | Mismatch | 10 | 74 |
| 23 | P-GOV | 47 | 50.2–62.7 | Mismatch | 3 | 88 |
| 24 | CAP-I2 | 46 | 54.2–66.7 | Mismatch | 31 | 32 |
| 25 | P-ENR | 44 | 46.8–59.3 | Mismatch | 1 | 92 |
| 26 | BIO-01 | 42 | 50.8–63.3 | Mismatch | 4 | 86 |
| 27 | CAP-A1 | 41 | 47.8–56.3 | Mismatch | 18 | 58 |
| 28 | SW-07 | 38 | 50.2–62.7 | Mismatch | 6 | 82 |
| 29 | BIO-04 | 36 | 50.8–63.3 | Mismatch | 8 | 78 |
| 30 | CAP-N1 | 33 | 77.5–86.0 | Mismatch | 37 | 20 |
| 31 | CAP-I1 | 28 | 47.5–60.0 | Mismatch | 24 | 46 |
| 32 | CAP-P1 | 26 | 40.2–52.7 | Mismatch | 5 | 84 |
| 33 | CAP-A2 | 25 | 31.8–44.3 | Mismatch | 28 | 38 |
| 34 | RS-04 | 20 | — | Missing | 40 | 12 |
| 35 | SW-04 | 18 | 29.5–38.0 | Mismatch | 15 | 64 |
| 36 | MC-03 | 16 | 36.8–45.3 | Mismatch | 39 | 14 |
| 37 | P-CMP | 15 | 46.8–55.3 | Mismatch | 27 | 40 |
| 38 | P-SPC | 14 | 32.8–41.3 | Mismatch | 14 | 66 |
| 39 | BIO-05 | 12 | 26.2–34.7 | Mismatch | 17 | 60 |
| 40 | CAP-U1 | 10 | 44.2–52.7 | Mismatch | 12 | 70 |
| 41 | CAP-T1 | 8 | 24.2–32.7 | Mismatch | 41 | 8 |

### The offer scores and financial waterfall

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Eight of 2,187 combinations reach 95 | **Correct** | With seven three-level dimensions, only a perfect result or one five-point deduction qualifies. At 97 one combination qualifies. These counts give no probability of success. |
| Decimal scores like 98.5 follow the discrete rubric | **Incorrect** | The early table uses half-points. The later rubric removes at least five. Compare only under common definitions. |
| F1–F7 mean the same thing in every draft | **Incorrect** | The original proposal uses F4 for frictionless payment. Lines 931–935 use formal verification. Compare definitions before totals. |
| All final 25 reach 95 by addition | **Correct** | Summing rows 394–418 gives 22 scores of 95 and three of 100. Addition cannot establish admissibility or demand. |
| Removing five F7 points leaves no passes | **Incorrect** | Subtracting five leaves one pass out of 18 in §14.6 (NYC) and three out of 25 in §15.4 (rows 10, 23 and 25). Each starts at 100 and finishes at 95. The other scores fall to 90. |
| The final slate validates the original | **Incorrect** | Scope and membership changed. Only nine of the first paper table’s 25 rows carry its V label. Track versions by specific buyer and offer. |
| A registry establishes a paying buyer pool | **Incorrect** | Count distinct eligible entities with an open issue, remaining time, contact permission and a budget. Exclude duplicates and settled cases. |
| A hash and solver prove compliance | **Partial** | A hash binds a snapshot. A solver checks encoded premises. Independently test facts, exceptions, wrong inputs and authority. |
| A partner unlocks remote execution | **Partial** | The buyer can still reject the subcontract or insurance. Require actual onboarding, written duties and collection. |
| Month 36 sales add up | **Correct** | 550 × \$1,000 + 20 × \$2,500 = \$600,000. Annualized sales are \$7.2M. Retainers alone supply \$6.6M ARR. Over \$20M ARR needs more than \$13.4M extra recurring commitments. |
| \$575,500 establishes 98% margin and owner profit | **Incorrect** | After two listed costs the remainder is 95.92%. Month one gives 99.1% on the same basis. Reconcile other direct costs, tax, overhead and draws. |
| A 40% annual decline takes \$45 to \$2.50 | **Incorrect** | At 40% annual decline, \$45 falls to \$16.20 in two years, \$10.14 in 35 months or \$9.72 in three years. To reach \$2.50 over those intervals requires 76.43%, 62.88% or 61.84% per year, respectively. |
| Twenty monthly projects explain 200 to 550 retainers in one year | **Unproven** | The reported months do not show intermediate volumes. If project counts never fall and each project creates at most one retainer, cumulative projects are capped at 260 by month 24 and 500 by month 36. After the first 200 retainers, at most 60 delayed conversions can supplement 240 new projects. The plan still needs at least 50 more retainers from a different source or higher intermediate volumes. This assumes no starting pipeline and no churn. |
| Four hours daily support 550 clients | **Unproven** | At 22 days, that leaves 9.6 minutes per client monthly before sales or projects. Measure exceptions and partner labor. |
| Maximum penalty proves willingness to pay | **Incorrect** | A buyer can already have a remedy. Estimate incremental avoidable loss and delay against the next best option. |
| Enumeration differs from commercial validation | **Correct** | The HVAC record reports 50 documented problems with zero independent commercial validations. Require paid evidence before treating the trial as revenue. |

> [!quote]- Earlier explanations
>
> **A 40% annual decline takes \$45 to \$2.50.** 45 × 0.6³ = \$9.72. Over 35 months it is about \$10.14. Reaching \$2.50 in three years needs 61.84% annual decline or additional efficiency.
>
> **Twenty monthly projects explain 200 to 550 retainers in one year.** The increase needs 29.17 net additions monthly. At most 20 conversions monthly leave 110 others even with zero churn. Intermediate volumes are missing.
>
> **Removing five F7 points leaves no passes.** Line 447 overlooks rows 10, 23 and 25. They drop from 100 to 95. The other 22 fall to 90. Three still pass.
>
> **Twenty monthly projects explain 200 to 550 retainers in one year.** From month 18 to 24, retainers rise from 95 to 200. With at most 15 projects each month, six months supply at most 90 conversions, leaving 15 unexplained. From month 24 to 36, 200 to 550 requires 350 additions. At most 20 projects per month supply 240, leaving 110 unexplained. This assumes one new retainer per project, immediate conversion, no churn and no other sales. The milestone rows do not prove either monthly cap. Earlier cohorts, higher intermediate volume or direct sales could close the gaps. Check monthly records.

## The 148 markets

[[03-Knowledge/1-Singularity/02-Markets-and-Industries/01-Human-Needs-and-Value-Chains|Human Needs and Value Chains]] · [[03-Knowledge/1-Singularity/02-Markets-and-Industries/03-Inventory-of-148-Markets|Inventory of 148 Markets]] · [[03-Knowledge/1-Singularity/02-Markets-and-Industries/04-Markets-That-Survive|Markets That Survive]] · [[03-Knowledge/1-Singularity/02-Markets-and-Industries/05-Markets-That-Die|Markets That Die]] · [[03-Knowledge/1-Singularity/02-Markets-and-Industries/06-Markets-That-Emerge|Markets That Emerge]]

The inventory supplies the market name. The source column gives the existing verdict and the line in the survival or decline note. **Partial** means the mechanism is plausible under the condition in the last column. It leaves the size, timing and profitability open. **Correct** on a structural row endorses the accounting or scope distinction only.

The survival note has 135 entries. The decline note has 24. They overlap on 22 IDs. That gives 137 unique markets with explicit verdicts. The other 11 are institutional, unpaid or excluded. ECO-7 and ECO-28 appear only in the decline list. The manifest that describes a surviving ECO-7 entry needs qualification.

### Production and utilities

| Market | Source | Audit | What determines the result |
|---|---|---|---|
| ECO-1 · Crop production | Survives L104 | Partial | Calories sustain demand. Yield and buyer power decide farm margins. |
| ECO-2 · Livestock, dairy, poultry, eggs | Survives L121 | Partial | Diets can shift between proteins. Track paid volume and feed costs by category. |
| ECO-3 · Forestry and logging | Survives L140 | Partial | Trees take time to grow. Recycling and substitution change timber prices. |
| ECO-4 · Fishing, hunting, trapping, aquaculture | Survives L157 | Partial | Aquaculture can replace wild catch. Compare delivered cost and permitted capacity. |
| ECO-5 · Agricultural support services | Transforms L176 | Partial | Advice can move into equipment prices. Field work can still carry a separate fee. |
| ECO-6 · Oil and gas extraction | Conditional L195 | Partial | Uses without cheap substitutes support demand. Compare the marginal barrel with extraction cost. |
| ECO-7 · Coal mining | Shrinks L600 | Partial | Power alternatives can displace thermal coal. Industrial coal has different buyers. |
| ECO-8 · Metal ore mining | Survives L214 | Partial | Electrification can raise ore demand. Recycling and new mines can erase scarcity rents. |
| ECO-9 · Nonmetallic mineral mining and quarrying | Survives L231 | Partial | Weight makes distance costly. Local construction must continue to support a quarry. |
| ECO-10 · Mining and oilfield support services | Survives L248 | Partial | Support follows drilling budgets. Remote diagnostics can reduce visits before extraction declines. |
| ECO-11 · Electric power generation, transmission, distribution | Survives L267 | Partial | Physical delivery persists. A regulated grid can face return limits even in shortages. |
| ECO-12 · Natural gas distribution and pipeline transport | Conditional L286 | Partial | Fixed pipelines need throughput. Electrification can strand assets before gas demand disappears. |
| ECO-13 · Water supply, irrigation, and sewage treatment | Survives L303 | Partial | Water is essential. Public supply can displace a private margin. |
| ECO-14 · Waste collection, treatment, disposal, and materials recovery | Survives L320 | Partial | Collection remains physical. Recovery revenue depends on commodity prices and contamination. |
| ECO-15 · Environmental remediation and carbon/offset services | Conditional L337 / Shrinks L579 | Partial | Mandated cleanup has a payer. Voluntary credits need credibility and buyer commitments. |
| ECO-16 · Residential building construction | Survives L356 | Partial | Housing needs persist. Financing and vacancies can halt profitable new construction. |
| ECO-17 · Nonresidential and commercial building | Survives L373 | Partial | Offices and data centers diverge. Test signed occupancy and financing by use. |
| ECO-18 · Civil and heavy infrastructure | Survives L390 | Partial | Public works need budgets. Deferred maintenance can outlast a contractor. |
| ECO-19 · Specialty trade contractors | Survives L407 | Partial | Site variation limits automation. Prefabrication can reduce hours per job. |
| ECO-20 · Land subdivision, development, and site preparation | Conditional L426 | Partial | Land rights earn premiums where demand exceeds available approved sites. |
| ECO-21 · Building finishing, retrofit, energy-efficiency, and restoration services | Survives L443 | Partial | Energy savings must cover financing. The owner can pay while tenants benefit. |

### Manufacturing

| Market | Source | Audit | What determines the result |
|---|---|---|---|
| ECO-22 · Food processing and beverage manufacturing | Survives L464 | Partial | Processing remains useful. Retailers can capture savings through purchasing power. |
| ECO-23 · Textile mills and textile products | Transforms L481 | Partial | Labor per meter can decline while the fee per meter remains. Test actual contracts. |
| ECO-24 · Apparel, footwear, and accessories manufacturing | Transforms L498 | Partial | Faster design reduces some inventory risk. Returns and brand demand decide capture. |
| ECO-25 · Leather, fur, and allied products | Conditional L515 | Partial | Substitutes can gain share even with stable demand for finished goods. |
| ECO-26 · Wood products and lumber | Survives L534 | Partial | Timber competes with other materials. Compare delivered building cost. |
| ECO-27 · Paper, pulp, and converted paper products | Survives L551 | Partial | Packaging and print paper diverge. Measure tonnage separately. |
| ECO-28 · Printing and recorded-media reproduction | Dies L73 | Incorrect as absolute | Digital files displace ordinary copies. Collectible books and physical releases defeat universal extinction. |
| ECO-29 · Petroleum refining and fuel products | Conditional L568 | Partial | Fuel and feedstock volumes diverge. Refinery utilization governs viability. |
| ECO-30 · Chemicals | Survives L587 | Partial | Buyers still need specified products. Specialty and commodity margins differ. |
| ECO-31 · Pharmaceuticals and medicines | Survives L606 | Partial | Treatment demand persists. Patent expiry and reimbursement can erase supplier rents. |
| ECO-32 · Plastics and rubber products | Survives L625 | Partial | Recycling and substitutes change virgin material demand. Test each use separately. |
| ECO-33 · Nonmetallic mineral products | Survives L644 | Partial | Cement freight supports local supply. New methods can reduce material per building. |
| ECO-34 · Primary metals | Survives L663 | Partial | Rising output can coexist with excess capacity. Compare margins across cycles. |
| ECO-35 · Fabricated metal products, tools, hardware | Survives L682 | Partial | Standard components transfer bargaining power to large buyers. Test customization premiums. |
| ECO-36 · Machinery and industrial equipment | Survives L699 | Partial | Durable machines can reduce new sales while supporting maintenance. |
| ECO-37 · Computers, electronics, semiconductors, communications gear | Survives L716 | Partial | Hardware demand depends on workload growth relative to efficiency. Shortages can reverse. |
| ECO-38 · Electrical equipment, appliances, batteries | Survives L735 | Partial | Appliances and batteries have different replacement cycles. Compare installed stock and orders. |
| ECO-39 · Motor vehicles, parts, trailers, bodies | Conditional L752 | Partial | Transport survives drivetrain shifts. Some parts can lose almost all buyers. |
| ECO-40 · Other transport equipment | Conditional L771 | Partial | Fleet renewal depends on finance and utilization. Backlogs can cancel. |
| ECO-41 · Furniture, fixtures, and home goods | Transforms L790 | Partial | Design becomes cheaper. Fit, shipping and returns still determine delivered cost. |
| ECO-42 · Medical devices, instruments, and assistive equipment | Survives L807 | Partial | Approved devices can keep demand. Competing treatments and reimbursement limit price. |

### Trade and movement

| Market | Source | Audit | What determines the result |
|---|---|---|---|
| ECO-43 · Durable-goods wholesale and distribution | Transforms L826 | Partial | Direct ordering displaces search. Inventory and short delivery times can support a spread. |
| ECO-44 · Nondurable-goods wholesale | Survives L843 | Partial | Perishability rewards distribution. Retail integration can absorb the wholesaler’s fee. |
| ECO-45 · Agents, brokers, and electronic B2B marketplaces | Transforms L860 / Shrinks L285 | Partial | Search fees face pressure. Settlement and guarantees pay where they reduce losses. |
| ECO-46 · Grocery and food retail | Survives L877 | Partial | Food demand persists. Local density and spoilage govern profit. |
| ECO-47 · Fuel stations, convenience, liquor, tobacco retail | Survives L896 | Partial | Fuel traffic and convenience purchases can diverge. Measure each basket. |
| ECO-48 · Apparel, footwear, and personal-goods retail | Conditional L913 | Partial | Fit and discovery can support stores. Compare conversion gains with occupancy costs. |
| ECO-49 · General merchandise, department, warehouse clubs, variety stores | Survives L930 | Partial | Bulk purchasing can reduce costs. Membership renewals and basket size determine capture. |
| ECO-50 · E-commerce and remote/direct retail | Survives L947 / Shrinks L302 | Partial | Generic resale spreads shrink under price comparison. Exclusive supply and fulfillment can still earn fees. |
| ECO-51 · Specialty retail | Conditional L964 | Partial | Demonstrations help conversion. Customers can take advice and buy elsewhere. |
| ECO-52 · Used-goods, pawn, auction, and recommerce | Survives L981 | Partial | Uncertainty supports inspection. Standard grades can compress the fee. |
| ECO-53 · Scheduled and charter air transport | Conditional L999 | Partial | A need for travel does not fill every flight. Measure revenue per route against cost. |
| ECO-54 · Rail transport | Survives L1025 | Partial | Fixed costs favor dense rail routes. Sparse routes can require subsidy. |
| ECO-55 · Water transport | Survives L1051 | Partial | Bulk shipping persists. Excess fleet capacity can erase margins. |
| ECO-56 · Road freight, moving, and last-mile delivery | Transforms L1067 | Partial | Driver hours can decline as freight grows. Compare cost per delivered load. |
| ECO-57 · Urban transit, taxis, ride-hail, and ground passenger services | Transforms L1089 | Partial | Cheaper rides can expand trips. The driver, fleet and platform compete for savings. |
| ECO-58 · Pipeline transport | Survives L1115 | Partial | Dedicated routes can earn tolls. Commodity changes can strand assets. |
| ECO-59 · Warehousing, storage, cold chain, and fulfillment | Survives L1139 | Partial | Faster inventory turnover can offset rising shipments. Measure occupied space. |
| ECO-60 · Postal, courier, freight forwarding, and customs brokerage | Survives L1161 | Partial | Parcels need delivery. Digital clearance can shrink paperwork fees independently. |
| ECO-61 · Accommodation | Survives L1189 | Partial | Travel creates demand for nights. Occupancy and local supply determine rates. |
| ECO-62 · Restaurants, cafés, bars, street food, and takeaway | Survives L1213 | Partial | Diners buy convenience and experience. Savings can pass through to diners. |
| ECO-63 · Catering, canteens, institutional food, and event hospitality | Survives L1243 | Partial | Catering contracts supply volume until renewal. Compare delivered cost and service. |

### Information, finance and property

| Market | Source | Audit | What determines the result |
|---|---|---|---|
| ECO-64 · Publishing | Transforms L1273 / Shrinks L108 | Partial | Routine directories lose value. Editorial choice and rights can keep paying readers. |
| ECO-65 · Film, TV, video, music, sound recording, and games | Transforms L1301 / Shrinks L239 | Partial | Generic media faces substitution. Exclusive franchises and live rights can earn fees. |
| ECO-66 · Broadcasting, cable, streaming distribution, and cinemas/exhibition | Conditional L1327 | Partial | Rights support subscriptions. Direct channels can displace intermediaries. |
| ECO-67 · Telecommunications and internet access | Survives L1349 | Partial | Traffic needs connections. Unit prices can fall faster than traffic rises. |
| ECO-68 · Data processing, hosting, cloud infrastructure, CDNs, colocation | Survives L1373 | Partial | Hosting needs equipment. Higher utilization can reduce capacity per customer. |
| ECO-69 · Software products: operating systems, applications, SaaS, security software | Transforms L1399 | Partial | Code gets cheaper. Support and integration can preserve a subscription. |
| ECO-70 · Platforms: search, social, marketplaces-as-media, app stores, gig-work matching | Survives L1425 | Partial | Networks support platforms. Agents can reroute discovery. |
| ECO-71 · Data brokerage, analytics, credit bureaus, and geospatial/intelligence feeds | Conditional L1447 / Shrinks L218 | Partial | Generic records lose value. Licensed, current data can still improve decisions. |
| ECO-72 · News agencies, syndication, and fact/verification services | Survives L1473 | Partial | Reporting supplies new information. Social value alone cannot ensure payment. |
| ECO-73 · Central banking, monetary operations, and public debt management | Structural | Correct | Central banking belongs in institutional accounts. Separate contracts from the public mandate. |
| ECO-74 · Commercial banking, credit unions, and direct lending | Survives L1491 | Partial | Credit demand persists. Funding cost, defaults and capital govern returns. |
| ECO-75 · Payments: card rails, transfers, remittances, merchant acquiring, mobile money | Survives L1517 | Partial | Transfers persist. Interoperability can cut the fee per payment. |
| ECO-76 · Securities, brokerage, exchanges, clearing, and investment banking | Conditional L1543 | Partial | Execution fees can decline while clearing survives. Split the two revenues. |
| ECO-77 · Asset management, pension funds, sovereign funds, private equity/credit, venture | Conditional L1569 | Partial | Administration persists as management fees decline. Test net assets and rates together. |
| ECO-78 · Insurance carriers: life, health, property-casualty, reinsurance | Transforms L1595 | Partial | Risk transfer survives automation. Correlated losses can exhaust capital. |
| ECO-79 · Insurance agents, brokers, adjusters, and third-party administrators | Transforms L1621 / Shrinks L348 | Partial | Simple distribution can automate. Complex placement pays where advice changes terms or recovery. |
| ECO-80 · Fintech overlays: embedded finance, robo-advice, fraud-prevention tooling, compliance infra | Survives L1649 | Partial | Embedded finance expands access. Funding partners can capture the margin. |
| ECO-81 · Property sales, brokerage, and development-for-sale | Transforms L1675 / Shrinks L371 | Partial | Listings reduce search fees. Complicated transactions can still pay for negotiation. |
| ECO-82 · Property leasing, management, and income-producing real estate | Survives L1703 | Partial | Rent requires occupants. Deduct vacancy, repairs and finance. |
| ECO-83 · Machinery, equipment, and industrial rental/leasing | Survives L1729 | Partial | Rental shares unused capacity. Revenue must cover depreciation and service. |
| ECO-84 · Vehicle, aircraft, and transport-equipment rental and leasing | Survives L1755 | Partial | Fleet sharing spreads fixed costs. Downtime and resale prices determine returns. |
| ECO-85 · Intellectual-property licensing, franchising systems, and royalties | Survives L1779 | Partial | License fees persist where rights are enforceable and alternatives weak. |

### Professional services and education

| Market | Source | Audit | What determines the result |
|---|---|---|---|
| ECO-86 · Legal services | Transforms L1805 | Partial | Drafting gets cheaper. Representation and negotiation have different economics. |
| ECO-87 · Accounting, audit, tax, payroll, and bookkeeping | Transforms L1831 / Shrinks L501 | Partial | Bookkeeping can automate. Audits and tax judgment have distinct buyers. |
| ECO-88 · Architecture, engineering, surveying, and technical design | Transforms L1859 | Partial | Design iterations get cheap. Site validation and responsibility can sustain fees. |
| ECO-89 · Scientific research, testing laboratories, and certification | Survives L1885 | Partial | More hypotheses can increase testing. Shared facilities can cut price per test. |
| ECO-90 · Management, strategy, operations, and HR consulting | Transforms L1909 / Shrinks L522 | Partial | Generic advice faces substitution. Implementation earns where change produces results. |
| ECO-91 · Advertising, marketing, PR, and creative agencies | Transforms L1935 / Shrinks L455 | Partial | Production prices face pressure. Distribution and incremental sales can support fees. |
| ECO-92 · IT services, systems integration, cloud migration, managed services | Transforms L1961 / Shrinks L541 | Partial | Standard tools reduce integration time. Legacy migration and service guarantees can remain valuable. |
| ECO-93 · Cybersecurity services, vCISO, audits, and trust/safety tooling | Survives L1989 | Partial | Risk supports protective spending. Bundling can reduce independent supplier revenue. |
| ECO-94 · Specialized design, photography, translation, and veterinary services | Transforms L2017 / Shrinks L135 | Partial | Routine edits and translations face substitution. Context, rights and original access can still matter. |
| ECO-95 · Market research, polling, and economic/statistics services | Transforms L2041 / Shrinks L476 | Partial | Synthetic responses do not establish buyer behavior. Representative samples can retain value. |
| ECO-96 · Employment placement, temporary staffing, and employer-of-record | Transforms L2069 / Shrinks L394 | Partial | Matching automates more easily than employment administration. Track fees per successful placement. |
| ECO-97 · Facilities management, building maintenance, and property operations | Survives L2093 | Partial | Facilities need upkeep. Sensors can reduce visits at the same quality. |
| ECO-98 · Private security, investigation, and cash-handling | Survives L2119 | Partial | Some contracts need presence. Permitted alternatives determine paid staffing. |
| ECO-99 · Cleaning, pest control, landscaping, and waste-adjacent site services | Survives L2145 | Partial | Site work persists. Equipment and routing change cost per visit. |
| ECO-100 · Call centres, BPO, collection agencies, and back-office outsourcing | Transforms L2171 / Shrinks L560 | Partial | Routine contacts automate. Count exceptions and full resolution costs separately. |
| ECO-101 · Travel arrangement, tour operators, events, and exhibitions | Conditional L2199 / Shrinks L413 | Partial | Self-service cuts booking fees. Disruption management and complex itineraries can still sell. |
| ECO-102 · Document, printing-support, records, shredding, and business-support micro-services | Transforms L2223 / Dies L260 | Partial | Routine copies can disappear locally. Retention and certified disposal survive. Specify which exact fee disappears. |
| ECO-103 · Pre-primary, primary, and secondary schooling | Conditional L2251 | Partial | Teaching competes with software. Supervision and public funding follow separate pressures. |
| ECO-104 · Higher education, universities, and professional schools | Transforms L2276 | Partial | Cheap content can coexist with valuable credentials. Compare outcomes and total cost. |
| ECO-105 · Vocational, trade, apprenticeship, and professional training | Survives L2303 | Partial | Practice can need equipment. Simulation can reduce supervised hours. |
| ECO-106 · Tutoring, test prep, coaching, cohorts, and outcome-claim-free info products | Transforms L2328 / Shrinks L172 | Partial | Routine drills face substitution. Feedback pays where it improves measured learning. |

### Care, culture and personal services

| Market | Source | Audit | What determines the result |
|---|---|---|---|
| ECO-107 · Hospitals and inpatient care | Survives L2353 | Partial | Hospitals provide physical care. Outpatient substitution can reduce bed demand. |
| ECO-108 · Physician, dental, and specialist offices | Survives L2378 | Partial | Procedures persist. Remote triage can change visits and reimbursement. |
| ECO-109 · Diagnostic laboratories, imaging centres, and blood/organ banks | Survives L2405 | Partial | Samples require collection. Central processing can cut prices. |
| ECO-110 · Nursing, residential elder/disability care, and sheltered housing with care | Survives L2434 | Partial | Physical care persists. Benefits and household budgets limit paid hours. |
| ECO-111 · Home health, domestic care staffing, and care-coordination services | Survives L2459 | Partial | Home visits can replace facilities. Travel time and staffing constrain returns. |
| ECO-112 · Pharmacies, optical, and therapeutic retail/appliance dispensing | Survives L2484 | Partial | Dispensing continues. Delivery and payment terms can displace local stores. |
| ECO-113 · Child daycare, after-school, youth services, and family social assistance | Conditional L2507 | Partial | Supervision takes time. Family care and subsidies affect enrollment. |
| ECO-114 · Fitness, wellness, elective aesthetics, and non-clinical longevity services | Survives L2536 | Partial | Optional wellness depends on income. Free tools compete with routine guidance. |
| ECO-115 · Performing arts, spectator sports, leagues, and live venues | Survives L2561 | Partial | Finite seats earn a premium only with an audience. |
| ECO-116 · Museums, heritage sites, zoos, parks, and cultural institutions | Conditional L2588 | Partial | Visitors value some originals. Donations and public budgets can matter more than tickets. |
| ECO-117 · Gambling, betting, lotteries, and casinos | Survives L2613 | Partial | Demand guarantees neither permission nor profitability. Assess lawful segments separately. |
| ECO-118 · Recreation, amusement parks, arcades, hobby and gaming venues | Survives L2640 | Partial | Shared recreation differentiates venues. Alternatives and occupancy limit fees. |
| ECO-119 · Creator economy services: channels, DFY production, fan communities, sponsorship intermediation | Transforms L2667 / Shrinks L434 | Partial | Routine editing faces substitution. Audience relationships can shift income to creators. |
| ECO-120 · Repair and maintenance: vehicles, electronics, appliances, garments, equipment | Survives L2698 | Partial | Repair competes with replacement. Parts, access and new prices determine the crossover. |
| ECO-121 · Personal care: hair, beauty, grooming, tailoring, laundry, domestic help | Survives L2723 | Partial | Physical service can retain demand. Income and self-service determine visit frequency. |
| ECO-122 · Membership, religious, civic, professional, and advocacy organizations | Conditional L2748 | Partial | Groups supply belonging. Free alternatives limit paid membership. |
| ECO-123 · Funeral, death-care, and memorial services | Survives L2773 | Partial | Death creates demand for arrangements. Simpler ceremonies can reduce revenue per event. |

### Public systems and other layers

| Market | Source | Audit | What determines the result |
|---|---|---|---|
| ECO-124 · General public administration, revenue collection, and civic registries | Structural | Correct | Public administration is a function. Separate purchases from tax receipts. |
| ECO-125 · Justice, public order, courts, policing, emergency response, fire services | Survives L2804 | Partial | Courts and emergency services need public budgets. A mandate does not guarantee outsourcing. |
| ECO-126 · National defence, veterans' services, and strategic reserves | Structural | Correct | Public defense spending is a source of demand. Count purchases once in the supplying sector. |
| ECO-127 · Public health systems, disease control, sanitation programs, and vaccination campaigns | Survives L2833 | Partial | Prevention has spillovers. Its value can exceed the private supplier budget. |
| ECO-128 · Publicly funded education, student aid, and workforce programs | Conditional L2860 | Partial | School funding depends on enrollment and policy. Money can move between providers. |
| ECO-129 · Social protection: pensions, unemployment, disability, housing benefits, food assistance, disaster relief | Conditional L2879 | Partial | Benefit programs depend on eligibility and budgets. Payment volume differs from administration fees. |
| ECO-130 · Unregistered street vending, hawking, and cash-now flips | Survives L2910 | Partial | Convenience supports street trade. Rules and substitutes change seller income. |
| ECO-131 · Informal transport, ride, and haulage | Survives L2937 | Partial | Informal transport fills gaps. Formal services can close them. |
| ECO-132 · Informal repair, domestic work, day labour, and off-platform gig supply | Survives L2966 | Partial | Availability supports local repairs. Formal networks can absorb workers and buyers. |
| ECO-133 · Informal credit, savings groups | Conditional L2995 | Partial | Local information can support credit. Common shocks weaken informal guarantees. |
| ECO-134 · Household production: cooking, cleaning, maintenance, subsistence plots | Structural | Correct | Household output has value without sales. Count only purchased substitutes as revenue. |
| ECO-135 · Unpaid care: childrearing, eldercare, disability support by family | Structural | Correct | Unpaid care takes time. Paid alternatives require funding and acceptance. |
| ECO-136 · Community, volunteer, and mutual-aid work | Structural | Correct | Volunteers substitute for purchases. Separate donations and service fees. |
| ECO-137 · Open-source, commons, and volunteer digital production | Structural | Correct | Open contributions create value. Hosting and support can carry separate prices. |
| ECO-138 · Narcotics production and trafficking networks | Structural | Correct | Exclusion is a scope decision. Harm and transaction volume are different questions. |
| ECO-139 · Smuggling, contraband, counterfeit-goods, and sanctions-evasion flows | Structural | Correct | Illicit trade is outside the investable set. No legitimate income follows from its existence. |
| ECO-140 · Fraud, cybercrime, phishing/ransomware, and illicit-finance webs | Structural | Correct | Fraud losses measure harm. A prevention budget requires a separate decision. |
| ECO-141 · Unlicensed vice, illegal gambling, and protection/extortion rackets | Structural | Correct | Exclusion reflects ethical limits. It makes no forecast of disappearance. |
| ECO-142 · AI model provision, inference APIs, and agent-runtime tolls | Survives L3026 | Partial | Inference use can rise as price declines. Compare volume with price erosion and capital needs. |
| ECO-143 · Freelance/gig-work intermediation and AI-integration services | Survives L3055 | Partial | Platforms can retain dispute functions. Direct repeat hiring can bypass fees. |
| ECO-144 · Adtech intermediation: networks, exchanges, attribution, retail media | Transforms L3084 / Shrinks L323 | Partial | Targeting can commoditize. Exclusive inventory and credible measurement can still earn fees. |
| ECO-145 · E-learning platforms, credential marketplaces, and skills verification | Transforms L3113 / Shrinks L199 | Partial | Lessons face substitution. Accreditation and measured completion can support payment. |
| ECO-146 · Telehealth intermediation, pharmacy delivery, and care-navigation platforms | Conditional L3142 | Partial | Remote care saves travel. Eligibility, continuity and reimbursement determine demand. |
| ECO-147 · Proptech, short-stay, and space-matching platforms | Transforms L3169 | Partial | Searchable listings reduce friction. Local supply and guarantees can sustain fees. |
| ECO-148 · Fintech rails, crowdfunding, and revenue-based micro-finance | Conditional L3194 | Partial | Visible cash flows help underwriting. Defaults, funding and collection costs determine viability. |


## New and uncertain markets

[[03-Knowledge/1-Singularity/02-Markets-and-Industries/06-Markets-That-Emerge|Markets That Emerge]]

Each of these 18 conclusions concerns a viable new paid market. The six uncertain cases deserve to remain open. Line numbers refer to the emerging markets note.

| Market | Source | Audit | What determines the result |
|---|---|---|---|
| EM-1 · Agent-output verification and sign-off audits | Emerges L54 | Unproven | External audits need customers who pay beyond the platform guarantee. |
| EM-2 · Provenance, watermarking, and AI-content labeling infrastructure | Emerges L83 | Unproven | Labels need adoption. A free standard can eliminate the fee. |
| EM-3 · Agent-incident response and containment retainers | Emerges L106 | Unproven | Incident retainers require enough risk to justify an outside provider. |
| EM-4 · Liability-holder-as-a-service | Emerges L130 | Unproven | Liability transfer needs authority, capital and a credible remedy. |
| EM-5 · Managed agent fleets for SMBs | Emerges L149 | Unproven | Managed fleets need recurring exceptions after built-in tools improve. |
| EM-6 · Complement-credentialing: proctored, oral, and provenance-bound assessment | Emerges L170 | Unproven | Employers must pay for assessment or reward its credential. |
| EM-7 · Grid-interconnection and power-brokerage services for compute loads | Emerges L196 | Unproven | A queue creates delay. Brokers need lawful ability to change outcomes. |
| EM-8 · Inference-operations resale: colo, margin-gated API resale, and latency arbitrage | Emerges L217 | Unproven | Resale needs utilization and a spread after idle time and depreciation. |
| EM-9 · Physical-node services: supervised robotics deployment in uncontrolled sites | Emerges L236 | Unproven | Installation can pay before autonomy scales. Track repeat deployments. |
| EM-10 · Proprietary-workflow data cartels | Emerges L264 | Unproven | Shared data need rights and incremental value. Coordination confers no exclusive claim. |
| EM-11 · Outcome-priced integration practices | Emerges L285 | Unproven | Outcome pricing requires attribution and collection. Measure dispute losses. |
| EM-12 · Human-proof live experience and fandom operations | Emerges L302 | Unproven | A human origin premium needs repeat sales against comparable synthetic alternatives. |
| U-1 · General-purpose humanoid labor-as-a-service | Unclear L334 | Unproven | Compare reliable productive hours with rental, service, oversight and downtime. |
| U-2 · Fully synthetic studios | Unclear L353 | Unproven | Cheap production leaves audience retention and rights costs unresolved. |
| U-3 · Compute dividends, UBI rails, and redistribution-response transfers | Unclear L376 | Unproven | Transfers need funded policy. Existing payment systems can serve a program. |
| U-4 · Zero-human SaaS | Unclear L395 | Unproven | Include contractors, oversight and incident response before claiming human-free software. |
| U-5 · World-model-native planning stacks | Unclear L416 | Unproven | Test new planning environments against cheaper alternatives with equal budgets. |
| U-6 · Full-driverless and eVTOL revenue at scale | Unclear L437 | Unproven | Road and air services face different constraints. Test paid routes separately. |


## Technology and pricing

[[03-Knowledge/1-Singularity/02-Markets-and-Industries/01-Human-Needs-and-Value-Chains|Human Needs and Value Chains]] · [[03-Knowledge/1-Singularity/02-Markets-and-Industries/02-Technology-Models-and-Infrastructure|Technology Models and Infrastructure]]

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Language models | **Partial** | Check cost per correct response after review, revisions and exceptions. |
| Workflow agents | **Partial** | Count accepted outcomes. Extra steps introduce additional failure opportunities. |
| Dispatch | **Partial** | Routing helps with spare capacity. Extra bookings can overwhelm a full team. |
| Audit trails | **Partial** | Records pay where reviewers accept completeness and can act on the results. |
| Data collection | **Partial** | Refresh costs, rights and additional accuracy determine the value of another feed. |
| Generated media | **Partial** | Low production cost depresses prices. Measure paid sales after distribution. |
| Storefronts | **Partial** | Low launch cost invites competition. Measure repeat contribution after returns. |
| Research tools | **Partial** | Faster analysis can shift delays to validation. Count accepted outcomes. |
| Metering | **Partial** | Measurement reveals usage. Savings need an effective intervention and agreement. |
| Rented inference | **Partial** | Gross spread must cover idle capacity and support. |
| Visual inspection | **Partial** | Measure missed defects and false rejections across changing conditions. |
| Satellite feeds | **Partial** | An observation must change a funded decision in time. |
| Permit monitoring | **Partial** | An early alert helps only where action can still affect completion. |
| Tutors | **Partial** | Engagement can rise without learning. Test independent recall and transfer. |
| Intake | **Partial** | Submitted forms can hide omissions. Count usable records after correction. |
| Payments | **Partial** | Faster settlement helps cash flow. Reconciliation and losses can offset it. |
| Retainers | **Partial** | Check voluntary renewal after the initial problem disappears. |
| Per-job charges | **Partial** | Define acceptance and disputes. Leads alone cannot guarantee incremental jobs. |
| Sprint plus care | **Partial** | A fix can remove repeat work. Test continued service demand. |
| Project fee | **Partial** | Scope stability supports margin. Bound revisions and cleanup. |
| Cohorts | **Partial** | Group instruction spreads cost. Individual support can scale with enrollment. |
| Seats | **Partial** | Smaller teams need fewer licenses. Expanded use can offset reductions. |
| Usage toll | **Partial** | Volume supports a toll only while bypass costs more. |
| API licensing | **Partial** | Continuity, rights and freshness support renewal. Replication erodes the fee. |
| Sponsorship | **Partial** | Measure attributable demand, concentration and renewal. |
| Commerce | **Partial** | Deduct inventory losses, returns and acquisition before projecting cash. |
| Matching | **Partial** | A repeated commission requires value after introduction. |
| Revenue share | **Partial** | A visible revenue stream can still be unprofitable. Check sustainability. |
| Diligence and carry | **Partial** | Fees pay for work. Carry depends on realized performance. |
| Book purchase | **Partial** | Value the retained transferable cash after departure of the owner. |
| Public pilot | **Partial** | A funded trial can lack a route to larger procurement. |
| Trading tuition is income | **Incorrect** | Learning has value. A bounded expense establishes no positive expected return. |

## The 41 opportunities

[[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/01-The-41-Opportunities-Census|The 41 Opportunities Census]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/02-Opportunity-Rankings-and-Capital-Ladder|Opportunity Rankings and Capital Ladder]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/03-Survival-Screen-Scale-and-Ranked-Bets|Survival Screen Scale and Ranked Bets]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/3.1-Records-41.csv|3.1 Records 41.csv]]

The 41 original records include eight HOLDS, 26 WOUNDED and seven KILLED labels. Line 53 of the census reports zero live receipts. Here **Partial** supports a plausible mechanism under the named condition. **Unproven** identifies a missing premise. Neither means that a customer has already paid.

| ID and proposal | Source | Audit | First test or correction |
|---|---|---|---|
| RS-01 · Deadline-assist micro-retainer | HOLDS | Partial | Deadlines create urgency. Test paid renewal outside the rush and who can submit. |
| RS-02 · Trade-niche acquisition agency | WOUNDED | Partial | The buyer needs additional profitable jobs. Compare collected profit with routing cost and refunds. |
| RS-03 · Practitioner overflow white-label | WOUNDED | Partial | Overflow needs permission for the actual data flow. Check orders after peak season. |
| RS-04 · Agent-build / workflow-automation one-off + care retainer | WOUNDED | Partial | A one-off build can save time without requiring care. Measure recurring exceptions. |
| RS-05 · Content + authority engine | WOUNDED | Unproven | Content can attract nonbuyers. Attribute repeat paid pipeline to the channel. |
| RS-06 · vCISO-lite / compliance-prep retainer | WOUNDED | Partial | Assistance can reduce audit effort. Check acceptance by buyer and qualified reviewer. |
| RS-07 · Ops/back-office + sprint-accountability retainer | WOUNDED | Partial | Assistance clears backlogs. Track recurring work separately from founder fatigue. |
| SW-01 · Outcome-priced ops SaaS for field SMBs | WOUNDED | Partial | Recovered field jobs can fund software. Compare collected profit with an untreated baseline. |
| SW-02 · AI-enabled cleanup/intake service for practitioners | WOUNDED | Partial | Messy inputs create cleanup work. Check correction time after standardized intake. |
| SW-03 · Micro-compliance prep SaaS | WOUNDED | Unproven | A paid sprint does not imply subscription demand. Require a second paid cycle. |
| SW-04 · Proprietary vertical dataset + API license | KILLED | Unproven | Unique data need reuse rights and incremental value. Test renewal against public alternatives. |
| SW-05 · Outcome-adjacent info product + license | WOUNDED | Partial | Information saves time only with use. Check implementation and repeat licensing. |
| SW-06 · Workflow control-point plugin | WOUNDED | Partial | Integrations can retain value. Test renewal after a competing platform feature appears. |
| SW-07 · Agent audit and trust SaaS | WOUNDED | Unproven | Logs need an accepting reviewer and a funded renewal after the audit. |
| MC-01 · Trade/operator niche authority channel | WOUNDED | Partial | Sponsors can pay for a narrow audience. Compare repeat placements with production cost. |
| MC-02 · Niche operator playbook + cohort-lite | WOUNDED | Partial | Groups supply feedback. Compare completion and results with cheaper self-study. |
| MC-03 · Single-problem DTC test (private-label-or-kill) | KILLED | Unproven | Paid clicks can hide losses. Include acquisition, returns, inventory and refunds. |
| MC-04 · Local resell flips funding sourcing retainers | HOLDS | Partial | Trading spreads can generate cash. Include unsold stock and labor. Test sourcing retainers separately. |
| MC-05 · One-trade, one-metro match layer | WOUNDED | Partial | Concierge matches can work without a liquid platform. Track fill times, disputes and repeat bypass. |
| MC-06 · Editing + distribution retainers for niche creators | HOLDS | Partial | Editing can pay quickly. Test repeat fees after automation against attributable audience growth. |
| P-ROB · Robotics: trades-copilot + deployment services | WOUNDED | Partial | Scheduling and robot deployment differ in capital needs. Measure jobs and callbacks separately. |
| P-ENR · Energy: audit/aggregation/VPP-enrollment services | WOUNDED | Partial | Audits can identify savings without enrollment. Count paid enrollments and verified savings. |
| P-CMP · Compute: services on rented infra | KILLED | Unproven | Rented infrastructure needs a spread after downtime and support. Separate service revenue. |
| P-MFG · Manufacturing: sourcing/QA-agent services | WOUNDED | Partial | Inspection can reduce defects. Compare avoided loss with delay and false rejection. |
| P-SPC · Space: downstream data services only | KILLED | Unproven | Satellite information needs recurring buyer decisions. Establish access rights and decision value. |
| P-INF · Infrastructure: permit/deal/brokerage edge | HOLDS | Partial | Permit information can save time. A lead conveys no project right. Test paid completion. |
| P-GOV · Governance/resilience: compliance + care-continuity | WOUNDED | Partial | Public resilience has value. Identify funded procurement or recurring private payment. |
| BIO-01 · Validation-adjacent biotech services | WOUNDED | Unproven | Acceptance by qualified reviewers matters. Test funded demand within a permitted scope. |
| BIO-02 · Home-care and caregiver-augmentation services | HOLDS | Partial | Families can pay for filled shifts. Measure staff availability, cancellations, travel and retention. |
| BIO-03 · Cognitive-function navigation and coaching (non-clinical) | WOUNDED | Unproven | Coaching needs observable nonclinical benefit. Separate adherence from health claims. |
| BIO-04 · Fertility and family-formation navigation (non-clinical) | WOUNDED | Unproven | Administrative relief can matter. Test consent, acquisition cost and payment for coordination. |
| BIO-05 · Longevity and health-optimization intake (elective, non-clinical) | KILLED | Unproven | Elective intake lacks assured reimbursement. Measure repeat self-funded purchases. |
| CAP-I1 · Revenue-share micro-notes on boring-service operators | WOUNDED | Unproven | A revenue claim requires verifiable receipts and default pricing. Model shared distress. |
| CAP-I2 · Carry-adjacent seat: paid deal-flow/diligence | WOUNDED | Partial | Paid diligence can generate cash. Carry requires enforceable terms and an actual exit. |
| CAP-A1 · Micro-acquire one boring-service customer book | HOLDS | Partial | A customer book needs transferable contracts. Stress churn and departure of the owner. |
| CAP-A2 · Bolt-on roll-up: combine 2-3 adjacent books | WOUNDED | Unproven | Combining books can amplify churn. Compare integration costs with retained cash. |
| CAP-T1 · Small-account systematic trading (tuition + tooling) | KILLED | Unproven | Income requires a repeatable advantage after costs and drawdowns. A loss cap creates no edge. |
| CAP-N1 · Formalizing-edge services (informal economy) | HOLDS | Partial | Formalization can unlock payments and impose overhead. Compare net income after recurring costs. |
| CAP-P1 · Public-systems augmentation (B2G) | WOUNDED | Partial | A funded public pilot can work. Check timing and a route to repeat procurement. |
| CAP-U1 · Unpaid-work augmentation tools (dividend rails watchlist) | KILLED | Unproven | Household tools can sell. A dividend system requires its own funded program. |
| CAP-X1 · Illicit markets (STRUCTURAL EXCLUSION - not an opportunity) | HOLDS | Correct | This exclusion follows the ethical boundary. Count no commercial return from excluded activities. |

## Three versions of the 25 offers

[[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/07-Sovereign-25-Offers-and-Adversarial-Audits|Sovereign 25 Offers and Adversarial Audits]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/06-Phase-1-and-2-Post-Labor-Playbooks|Phase 1 and 2 Post Labor Playbooks]] · [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/03-Survival-Screen-Scale-and-Ranked-Bets|Survival Screen Scale and Ranked Bets]]

**Commercial verdict for each row — Unproven.** A law or public record can explain urgency. The missing step is a specific buyer who can hire this operator and pays for an accepted result. The three lists use different definitions. The audit tests each proposal against its own buyer and claim.

### Final list and recalculated sums

The sums reproduce the entered scores. They do not verify the source feeds or the rules in the external solver. For rows 22 and 23, [HHS OIG](https://www.oig.hhs.gov/exclusions/leie-quick-tips-instructions/) and the [International Trade Administration](https://developer.trade.gov/terms-of-service) describe further checks for possible matches. A match alone cannot settle identity or create a sale.

| # · line | Offer | Sum | What the evidence still needs to show |
|---|---|---|---|
| 1 · L394 | FMCSA out-of-service order remediation | 95 | Count open orders with an eligible payer and a document problem that remains unresolved. |
| 2 · L395 | EPA RCRA SNC remediation | 95 | A serious flag can group different events. Check the current duty and existing provider. |
| 3 · L396 | CAA Title V / HPV remediation | 95 | A priority case can involve several sites. Resolve the payer and current stage. |
| 4 · L397 | CAA Part 63 NESHAP remediation | 95 | Rules cover different facilities. Check applicability and gaps left by existing specialists. |
| 5 · L398 | MSHA Part 46/50 remediation | 95 | A small annual pool limits reach. Compare attainable fees with qualified review costs. |
| 6 · L399 | SDWA SNC remediation | 95 | Public purchasing can delay payment. Check authority and budget timing. |
| 7 · L400 | CWA SNC remediation | 95 | The issue can require physical work. Identify what an outside provider can deliver. |
| 8 · L401 | NPDES QNCR-D | 95 | A delayed report can reflect publication lag. Compare the deadline with actual submission status. |
| 9 · L402 | FDA Seafood HACCP/Import Alert 16-105 | 95 | Many products can belong to few firms. Count eligible importers and accepted records. |
| 10 · L403 | NYC ECB active violations | 100 | Multiple cases can belong to one respondent. Check open matters and representation. |
| 11 · L404 | ClinicalTrials FDAAA 801 | 95 | Missing results can have timing explanations. Identify sponsor and applicable duty. |
| 12 · L405 | FDA Warning Letters response | 95 | A letter can appear after work begins. Check remaining response time and relevant expertise. |
| 13 · L406 | Cal/OSHA citation abatement | 95 | A citation can require on-site correction. Separate repairs from evidence preparation. |
| 14 · L407 | TCEQ NOV response | 95 | An early notice can close without a sale. Count remaining response windows. |
| 15 · L408 | TCEQ NOE response | 95 | One event can generate earlier notices too. Deduplicate the pipeline. |
| 16 · L409 | TCEQ Administrative Orders | 95 | Orders can have retained providers. Check unassigned milestones and budgets. |
| 17 · L410 | TCEQ Violation Citations | 95 | The stated 66.9% join omits cases. Validate matches and remove overlap with notices. |
| 18 · L411 | NY Food Service Inspections | 95 | Operators can change after inspection. Match the current operator and unresolved need. |
| 19 · L412 | CPSC §15(b) / recall response | 95 | Recall records can describe events already underway. Test follow-up demand separately. |
| 20 · L413 | FDA refused-admission remediation | 95 | Shipment records can share an importer. Count distinct firms with correctable cases. |
| 21 · L414 | CT UST enforcement response | 95 | Most historical rows are closed in the cited count. Check eligible sites and partners. |
| 22 · L415 | HHS OIG LEIE exclusion screening | 95 | Excluded parties need not be buyers. Identify paying screening organizations and the cost of identity resolution. |
| 23 · L416 | BIS/OFAC Consolidated Screening List | 100 | A potential match needs review. Test false matches and paid value beyond official tools. |
| 24 · L417 | Chicago DOE environmental enforcement | 95 | Open cases outnumber respondents. Identify responsible parties and remaining work. |
| 25 · L418 | Chicago building-violation abatement | 100 | Several defects can concern one site. Validate owner matches and separate repair from records. |

### International revision

| # · line | Offer | What the evidence still needs to show |
|---|---|---|
| 1 · L655 | EA enforcement-notice remediation | Notices can cover settled cases. Count active work and approved suppliers. |
| 2 · L656 | CQC enforcement-action remediation | Care enforcement can require operating changes. Isolate the document contribution. |
| 3 · L657 | HMRC NMW naming response | Public naming can follow resolution. Check work still open. |
| 4 · L658 | Safety Gate recall/withdrawal response | Alerts can cover several distributors. Identify the responsible firm and response status. |
| 5 · L659 | RASFF border-rejection remediation | Rejected shipments need a reachable buyer. Check repeat incidents. |
| 6 · L660 | REACH enforcement dossier | A dossier needs rights to evidence. Check the incumbent provider. |
| 7 · L661 | SafeWork NSW prosecution/notice response | Prosecution can follow remediation. Separate open notices and closed actions. |
| 8 · L662 | WorkSafe Victoria enforceable-undertaking response | An undertaking can have a named provider. Check unassigned obligations. |
| 9 · L663 | EPA NSW prevention-notice response | A prevention order can require local work. Measure documentation gaps. |
| 10 · L664 | WorkSafe NZ prosecution/notice response | Events can have several entries. Deduplicate employers and check dates. |
| 11 · L665 | Form 5500 late 401(k) remittance/VFCP | A late filing can reveal a past event. Check current status and practitioner access. |
| 12 · L666 | CMS hospital price transparency | An available hospital file does not establish a defect. Check current applicability. |
| 13 · L667 | CMS SNF 2567 → plan of correction | Care correction can require staffing changes. Test value of document support. |
| 14 · L668 | FMCSA DVIR/SMS violation node | An inspection alone provides little evidence of an unresolved paid task. |
| 15 · L669 | ClinicalTrials.gov FDAAA 801 late results | Missing results require a sponsor and applicable deadline. Check exceptions. |
| 16 · L670 | EPA CAA Part 75 ECMPS | Public measurements cannot establish access to internal corrections. |
| 17 · L671 | CWA NPDES DMR/SNC | Status flags can overlap with reporting gaps. Count distinct open assignments. |
| 18 · L672 | RCRA e-Manifest SNC | A broad noncompliance flag cannot isolate a manifest problem. Check specific reasons. |
| 19 · L673 | CPSC §15(b) hazard reporting | Published recalls arrive after detection. Determine remaining follow-up. |
| 20 · L674 | MSHA Part 46/50 training/employment | A training gap can require instruction. Identify who can deliver it. |
| 21 · L675 | Ofgem enforcement response | A small regulated pool can already retain advisers. Test procurement access. |
| 22 · L676 | MCA port-state detention response | Detention creates urgency. Resolution can require local action. Isolate the document gap. |
| 23 · L677 | CPC consumer-law alert response | Multiple authorities can share one alert. Identify one paying party per assignment. |
| 24 · L678 | WorkSafeBC order/penalty response | A public penalty can follow remediation. Count cases still open. |
| 25 · L679 | MOM/WSH enforcement response | Public action cannot authorize remote work. Establish local partner and buyer terms. |

### Original service dossiers

| # · line | Offer | What the evidence still needs to show |
|---|---|---|
| 1 · L3056 | NERC CIP Critical Cyber Asset Baseline & Patch Verification Engine | Asset data can be restricted. Confirm buyer permission and reviewer acceptance. |
| 2 · L3154 | California DIR eCPR & Public Works Attestation Node | Employer registration does not prove a missing filing. Measure unpaid administrative work. |
| 3 · L3252 | New York State Labor Law Article 8 Prevailing Wage Node | A contractor list cannot show wage discrepancies. Establish access to job classifications. |
| 4 · L3328 | Underground Storage Tank (UST) Red-Tag Defense Engine | Local corrective work can dominate. Isolate document work from site intervention. |
| 5 · L3407 | PHMSA Pipeline Cathodic Protection Rectifier Reconciler | A public event lacks underlying maintenance history. Test authorized access. |
| 6 · L3486 | PURPA / FERC Form 556 QF Status Drift & Recertification Engine | An old filing does not show a current change. Count qualifying changes. |
| 7 · L3579 | UFLPA Supply Chain Traceability Dossier & Detention Rebuttal | A dossier can need supplier cooperation. Test completeness and independent acceptance. |
| 8 · L3656 | FSMA Foreign Supplier Verification Program (FSVP) Audit Shield | The buyer can already retain a qualified provider. Establish the unfilled task. |
| 9 · L3732 | CBP Prior Disclosure (19 U.S.C. § 1592) Classification Reconciler | Classification disputes need authoritative judgment. Test bounded record preparation. |
| 10 · L3807 | Subcontractor COI & Additional Insured Endorsement Engine | Certificates alone do not prove coverage. Check acceptance of underlying terms. |
| 11 · L3887 | Freight Broker BMC-91X Pre-Dispatch Due Diligence Node | Public records can lag. Check timeliness and actual buyer reliance. |
| 12 · L3984 | DCAA Public Voucher (SF 1034/1035) Interim Billing Node | A voucher can need restricted records and approvals. Establish what outsiders can perform. |
| 13 · L4059 | Workers' Comp E-Mod (NCCI/WCIRB) Reserve Reconciler | A score can change for several reasons. Measure corrections the carrier accepts. |
| 14 · L4137 | FMCSA Fleet Safety & Maintenance Attestation Node (The Core Winner) | Inspection information misses some maintenance gaps. Count open cases needing a paid remedy. |
| 15 · L4217 | Federal Davis-Bacon (DBRA) & IRA Prevailing Wage Node (Sister Wedge) | A schedule needs the right project and worker category. Test the records burden. |
| 16 · L4293 | FAA 14 CFR Part 135 Air Charter Maintenance & Crew Rest Node | Separate systems hold crew and maintenance data. Check authorization and actual access. |
| 17 · L4373 | Clean Water Act (CWA) NPDES Stormwater DMR Defense Engine | Site conditions affect reports. Separate filing errors from physical performance. |
| 18 · L4452 | MetroSkyline NYC Chapter 33 High-Rise Site Safety Node | Local evidence can be necessary. Check which documents a reviewer accepts. |
| 19 · L4528 | FleetShield Heavy Earthmoving ISO 15143-3 Telematics Engine | A common data format does not create access rights. Measure net savings across fleets. |
| 20 · L4605 | FCC ASR & FAA Part 77 Tower Obstruction Telemetry Engine | An alert can omit the responsible payer. Test ownership matching and contract duties. |
| 21 · L4684 | FDA Seafood HACCP Cold Chain Continuous Telemetry Engine | Incomplete sensor records limit verification. Check reviewer acceptance. |
| 22 · L4767 | FSMA Rule 204 Food Traceability 24-Hour Electronic Engine | Deadlines can move. Test retrieval and the population actually in scope. |
| 23 · L4849 | FAR Part 31 ICE Model Unallowable Cost Attestation Node | Cost classification can require specialist judgment. Define authority and funding. |
| 24 · L4934 | Multi-State Corporate Entity Annual Report & Good Standing Maintenance Engine | Cheap reminders compete. Test renewal for exceptions beyond standard reminders. |
| 25 · L5019 | Telehealth Multi-State Medical Licensure & CME Tracking Engine under IMLC | Rules vary across locations. Compare privacy burden, price and existing employer systems. |

## Disputed forecasts and corrections

[[03-Knowledge/1-Singularity/01-Foundations/02-Trajectories-RSI-and-Scenarios|Trajectories RSI and Scenarios]] · [[03-Knowledge/1-Singularity/01-Foundations/05-The-Post-Labor-Singularity-Bible|The Post Labor Singularity Bible]] · [[03-Knowledge/1-Singularity/01-Foundations/06-The-Complete-Singularity-Compendium|The Complete Singularity Compendium]] · [[03-Knowledge/1-Singularity/02-Markets-and-Industries/06-Markets-That-Emerge|Markets That Emerge]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/01-AI-Leaders-and-Disagreement-Map|AI Leaders and Disagreement Map]] · [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/07-Builders-Map-and-Profiles-Directory|Builders Map and Profiles Directory]] · [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/01-Failure-Modes-and-The-Macro-Case-Against|Failure Modes and The Macro Case Against]] · [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/02-Quarantined-Claims-and-Research-Queue|Quarantined Claims and Research Queue]] · [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/03-Sources-Coverage-Audits-and-Versions|Sources Coverage Audits and Versions]]

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Macro impact equals affected cost share times savings | **Partial** | A 20% saving on 5% of spending gives 1% direct savings. Spillovers and new work change the result. [Acemoglu](https://www.nber.org/papers/w32487) models specific assumptions. |
| A productivity lag can conceal gains | **Partial** | Complementary investments absorb resources. Failure can produce the same pattern. Compare mature cohorts. See the [productivity J-curve](https://www.nber.org/papers/w25148). |
| Diffusion must take 20–40 years | **Unproven** | Software, institutions and physical construction have different limits. Use separate curves. Past ranges inform a prior. |
| A revised forecast proves the old one false | **Incorrect** | Two forecasts for 2035 can disagree without any 2035 outcome. Preserve vintages and compare with matched observations. |
| Weak profits in one survey disprove another survey’s expectations | **Incorrect** | Match firms, period, ROI definition and spending. A survey of belief measures belief. |
| Compute capex measures AI opportunity | **Partial** | Separate guidance, AI-specific purchases and actual cash spent. Suppliers receive only part of the total. |
| Projected data center load determines local demand | **Partial** | A 2030 forecast has uncertainty. Location, timing, connection and utilization determine individual projects. |
| Chip revenue establishes hardware volume | **Partial** | Memory prices and product mix can change revenue without equal unit growth. Compare equivalent products. |
| Total security spend estimates the verification market | **Unproven** | Identify the portion transferred to the new service. Some purchases replace existing budgets. |
| \$40.8B is 74% of \$49.1B | **Incorrect** | Disputed claims line 73 gives 83.1% by division. A 74% share needs about \$55.14B as denominator. Compare like periods and distinguish investment from sales. |
| Robot shipments determine commercial adoption | **Unproven** | Shipments, installed stock and paid hours are different. A changed outlook cannot settle future deployment. |
| Broad research service estimates establish software demand | **Unproven** | Services and software overlap. Compare paid revenue under common definitions. |
| Stablecoin supply, transfer volume and revenue measure the same thing | **Incorrect** | Supply is a stock. Transfers are flows. Revenue depends on net fees and other income. |
| Consumer AI activity signals payments | **Partial** | Concentrated spending and heavy free usage can coexist. Check paid retention by cohort. |
| \$188.8B to \$213.9B is a cut in the games forecast | **Incorrect** | Newzoo forecast [\$188.8B for 2025](https://new.newzoo.com/articles/global-games-market-189-billion-2025) and [\$213.9B for 2026](https://newzoo.com/articles/executive-summary-ggmr-2026-free-edition). The forecasts cover different years. Their difference cannot establish a revision to the same forecast or the size of AI games. |
| Agent revenue forecasts size the assurance segment | **Unproven** | Bundled checks compete. Measure independent external contracts directly. |
| Rising cyber premiums mean rising profit | **Unproven** | Higher losses or rates can explain premiums. Compare exposure and underwriting margin. |
| All EU high-risk duties began in August 2026 | **Incorrect** | The [consolidated EU text](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng) distinguishes 2 December 2027 for Article 6(2) and 2 August 2028 for Article 6(1) for relevant provisions. Check scope and exceptions. |
| A verified label guarantees a number | **Partial** | A credible publication can contain estimates and vendor statements. Record date, denominator, observed value and uncertainty separately. |
| Coverage validates the synthesis | **Partial** | A directory can list all declared files and miss relevant outside evidence. Count independent observations once. Propagate corrections through dependent calculations. |
| An outage narrative estimates collapse odds | **Unproven** | A possible sequence establishes a scenario only. Check local incidence, shared dependencies and restoration. [DOE](https://www.energy.gov/cmei/systems/solar-and-resilience-basics) explains why solar alone cannot guarantee continuity. |
| Monetary resets, coordinated world control and other quarantined predictions | **Unproven** | Compatible events can follow ordinary incentives and independent errors. Require independent records and distinctive predictions before relying on these narratives. |

> [!quote]- Earlier explanations
> **\$188.8B to \$213.9B is a cut in the games forecast.** Line 78 mixes a 2025 result with 2026 predictions. The two 2026 estimates differ by +\$25.1B or +13.3%. Total games growth cannot isolate AI games.

### Fifty detailed profile arguments

These rows test the inference in the directory, including views marked as indirect. The line number identifies the start of the profile. Each claim is a paraphrase to test, not a quotation. The shorter profiles share the evidence tests in [[#Forecasts and the people behind them]].

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| Amjad Masad L564 · Autonomous firm | **Partial** | Agents can execute tasks. Track unresolved exceptions and the human authority still needed per transaction. |
| Aravind Srinivas L580 · Orchestration wins | **Partial** | Specialization gains must exceed coordination and switching costs. |
| Michael Truell L596 · Most development passes to agents within a year | **Unproven** | Measure accepted production changes and maintenance hours, including review. Generated lines overstate substitution. |
| Demis Hassabis L616 · Two to three years to AGI | **Unproven** | A revised date signals changed belief. Require agreed milestones and an out-of-sample record. |
| C.C. Wei L630 · Accelerator growth stays above 50% | **Unproven** | Orders can reflect shortages or inventory. Compare final deployment with cancellations and base effects. |
| Jensen Huang L646 · Compute demand stays exponential | **Unproven** | Workload growth competes with efficiency. Fit demand at constant price across several periods. |
| Lisa Su L660 · Server revenue doubles | **Unproven** | Units, price and share all matter. Compare audited segment revenue for matching periods. |
| Alex Karp L678 · Every industry must transform or vanish | **Incorrect** | A protected local provider can adopt one tool and keep its business model. Compare unit costs by sector. |
| Gwynne Shotwell L696 · Orbital data centers are viable | **Unproven** | Compare delivered compute after launch, cooling, communication, replacement and failure costs. |
| Palmer Luckey L715 · Domestic computing improves resilience | **Partial** | A local supplier reduces one dependency. Trace upstream components and actual alternatives. |
| Peter Beck L735 · Launch ownership creates application value | **Partial** | Integration can save fees. Check customer demand and utilization against external launch options. |
| Bill Gates L749 · Firm low-carbon power limits AI | **Partial** | Check power commitments at each site. Construction lead times can matter more than generation cost. |
| Arthur Mensch L763 · Foreign model access implies permanent dependency | **Incorrect** | A tenant can switch or host alternatives. Measure migration cost, rights and fallback capacity. |
| Dario Amodei L782 · Most major diseases become curable in a decade | **Unproven** | Faster discovery leaves validation and access unresolved. Specify conditions and independently observed outcomes. |
| Elon Musk L799 · Physical AI guarantees abundance | **Unproven** | More output can coexist with concentrated access. Measure delivered prices and real consumption. |
| Fei-Fei Li L820 · One world model is the endpoint | **Unproven** | Specialized systems can match a unified one. Compare transfer and cost under the same inputs. |
| Ilya Sutskever L839 · Safe superintelligence is within reach | **Unproven** | A research objective establishes neither capability nor control. Require separate evidence for both. |
| Liang Wenfeng L853 · A six-stage roadmap orders progress | **Partial** | Embodiment and continual learning can develop in parallel. Test actual prerequisites at each stage. |
| Mira Murati L871 · Ownership splits between labs and users | **Partial** | Hybrid licenses and public institutions add possibilities. Compare actual control and revenue rights. |
| Sam Altman L888 · Demand is essentially unlimited | **Incorrect** | Budgets and substitutes constrain paid use. Test willingness to pay across prices. |
| Yann LeCun L905 · Physical understanding is harder than text | **Partial** | Feedback and partial observation matter. Match task complexity, examples and inference budgets. |
| Nandan Nilekani L923 · India leads tangible deployment | **Unproven** | A large potential population cannot establish paid use. Compare active deployments and benefits per eligible user. |
| Sridhar Vembu L937 · AI commoditizes desk work | **Partial** | Routine tasks face exposure. Review and customer demand determine paid hours after adoption. |
| Marc Andreessen L951 · Early adopters see more opportunities | **Partial** | Selection and incentives can inflate impressions. Measure sustained results after support ends. |
| Peter Thiel L967 · Progress is faster in bits than atoms | **Partial** | Physical deployment can lag design. Compare productivity and quality across matched sectors. |
| Vinod Khosla L984 · 80% of work in 80% of jobs equals 64% of all labor | **Incorrect** | Multiplication requires the affected jobs to represent 80% of the weighted labor denominator. Count hours or value separately. |
| Brett Adcock L1003 · Home humanoids replace domestic services | **Unproven** | Measure accepted tasks, household intervention, maintenance and total cost in unfamiliar homes. |
| Marc Raibert L1022 · Learning methods unlock urban robots | **Partial** | Transfer from controlled sites can fail. Compare service reliability and unit costs across settings. |
| Pieter Abbeel L1040 · Current methods solve decades of problems in a few years | **Unproven** | Define the tasks in advance. Replicate on unfamiliar sites and report unresolved cases. |
| Sergey Levine L1057 · Robot generalization becomes superlinear | **Unproven** | A threshold on one task can mimic a general jump. Measure transfer across workloads at fixed evaluation quality. |
| Bret Taylor L1080 · A single agent interface replaces customer channels | **Partial** | Track resolutions, repeat contacts and accessibility across channels. Some requests require escalation. |
| Saar Yoskovitz L1100 · Plant autonomy is the operator’s stated view | **Unproven** | The note itself lacks a dated personal statement. Treat the company direction as an inference. |
| Sanjit Biswas L1116 · Physical operations become the largest AI opportunity | **Partial** | Large sector spending includes assets and materials. Isolate attributable operating savings and the supplier share. |
| Eric Lefkofsky L1132 · Health data and distribution decide the winner | **Partial** | Rights and distribution help. Independent outcomes, approval and trust can still decide adoption. |
| Giordano Albertazzi L1146 · Infrastructure growth accelerates continuously | **Unproven** | Backlogs can represent temporary shortages. Check delivered capacity and utilization after additions. |
| Qasar Younis L1165 · One platform reaches a billion machines | **Unproven** | A stated ambition supplies no adoption curve. Count active devices, renewals and useful work. |
| Doron Blachar L1184 · Geothermal economics require local evidence | **Correct** | Performance at one site does not establish the next. Compare realized production and full costs across sites. |
| Zach Dell L1202 · Household storage solves grid strain | **Partial** | Peak timing, tariffs and usable capacity affect savings. Check lifecycle cost and benefits by household. |
| David Cahn L1220 · Capital spending implies required future revenue | **Partial** | Recovering capital needs future cash flow. The exact multiple depends on margins, asset life, utilization and financing. |
| Hemant Taneja L1242 · Stronger AI concentrates scarce inputs | **Partial** | Efficiency and entry can change concentration. Measure cost and supplier shares at fixed capability. |
| Jerry Chen L1256 · Agentic coding follows bundling cycles | **Partial** | Distribution encourages bundling. Interoperability and specialist demand can favor separation. Compare retention after actual releases. |
| Joshua Kushner L1275 · Investment choices reveal a specific personal forecast | **Unproven** | A portfolio can hedge conflicting paths. Obtain a dated statement before attributing the prediction. |
| Konstantine Buhler L1291 · Historical physical automation implies 99.9% cognitive automation | **Incorrect** | Physical power and economic task shares use different denominators. Compare economically substitutable hours. |
| Philippe Botteri L1308 · Everyone adopts agents like advanced engineers | **Unproven** | Differences in incentives, tasks and access matter. Compare representative cohorts over time. |
| Eliot Horowitz L1327 · Software defines industrial automation | **Partial** | Software can coordinate equipment. Hardware, installation and service remain constraints. |
| James Kuffner L1345 · Warehouse systems gain from shared coordination | **Partial** | Test full-site throughput, downtime and total cost against independently optimized machines. |
| Wang Xingxing L1365 · An 80-by-80 threshold defines a robotics breakthrough | **Partial** | This is a proposed benchmark. Weight tasks, verify unfamiliar settings and include errors with serious consequences. |
| Christina Cacioppo L1384 · AI increases demand for trust software | **Partial** | More claims can raise review needs. Existing systems can absorb them. Test incremental paid adoption. |
| Julie Iskow L1406 · Automation raises the value of records | **Partial** | As activity grows, trusted records can help. Check avoided losses and retention after substitution. |
| Raul Villar Jr. L1424 · Risk extends beyond internal audit | **Partial** | Additional affected departments can share an existing budget. Measure incremental contracts and verified risk reduction. |

### Can the profiles establish an expert consensus?

**The directory covers its CSV.** All 1,018 names match after accounting for three differences in accent marks. Of these records, 350 carry V and 668 carry H. Those labels describe the source review. They do not authenticate every downstream inference.

Among the 968 shorter profiles, 724 lines labeled Future contain the word “inference.” This is a wording count. The remaining entries also need attribution checks. The 150 selected profiles are shorter treatments, even though an earlier index calls the combined set “200 deep.”

| Inference repeated across profiles | Verdict | Evidence needed |
|---|---|---|
| What a company builds reveals its leader’s beliefs | **Unproven** | A dated personal statement that distinguishes conviction from a commercial hedge. |
| What helped the winner will work for me | **Unproven** | Comparable losing firms and a check on access to capital, talent, data and distribution. |
| A possible project is a customer opportunity | **Unproven** | A named budget, permission to deliver and a paid comparison against the incumbent. |
| A financial incentive makes the speaker wrong | **Incorrect** | An incentive changes how independently to check the claim. Evidence can still support it. |
| Multiple profiles establish independent support | **Partial** | Remove repeated companies, shared investor theses and repeated sources before counting agreement. |


I matched each profile name to a CSV row. “Marked” means the named field contains the word “inference.” Different fields on the same profile can carry that label. A second source field does not establish independence.

| Cluster | Total | Detailed | Short | Future marked | Work marked | Two URLs |
|---|---|---|---|---|---|---|
| ai-apps | 166 | 6 | 160 | 111 | 53 | 4 |
| bio-health | 51 | 2 | 49 | 40 | 20 | 1 |
| compute-semis | 119 | 4 | 115 | 87 | 7 | 3 |
| defence-space | 84 | 5 | 79 | 62 | 15 | 4 |
| energy | 78 | 3 | 75 | 61 | 10 | 1 |
| fintech-crypto | 70 | 0 | 70 | 47 | 4 | 0 |
| frontier-labs | 116 | 9 | 107 | 86 | 36 | 9 |
| india | 72 | 2 | 70 | 43 | 15 | 2 |
| investors | 81 | 9 | 72 | 62 | 17 | 3 |
| robotics | 88 | 7 | 81 | 56 | 13 | 6 |
| shapers | 31 | 0 | 31 | 18 | 1 | 0 |
| vertical-ai | 62 | 3 | 59 | 51 | 0 | 0 |


### The seven business equations

Compendium lines 357–387. These tests separate identities from business assumptions.

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| 1 · Buyer hurdle | **Partial** | H / C compares old cost with new cost. Savings divided by new cost equals H / C − 1. Do not confuse those ratios. Use costs for the same period and output. |
| 2 · Vendor price bound | **Correct** | Assume positive costs and k. H / (P + Y + Q + αH) > k implies P < H/k − Y − Q − αH. A negative bound leaves no feasible positive fee under that hurdle. |
| 3 · Oversight ceiling | **Correct** | With oversight at 34% of baseline cost, zero other cost gives 1 / 0.34 = 2.94. This misses the chosen 3× hurdle but still saves 66%. |
| 4 · Self-service constraint | **Partial** | Include the buyer’s retained oversight and integration on the vendor side too. Monetize delays before adding them to costs. Compare equivalent outcomes and residual risks. |
| 5 · Tail-risk formula | **Partial** | The square-root expression measures standard deviation under common variance and correlation. A solvency target also needs the loss distribution, confidence level and exposure term. |
| 6a · Savings compound at a constant return | **Partial** | The sum assumes end-period contributions, no initial balance and constant net returns. Add existing wealth, withdrawals and actual returns for a personal balance sheet. |
| 6b · EBITDA times a multiple equals founder wealth | **Incorrect** | An [enterprise multiple](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/definitions.html) values operations. Subtract debt and other claims, add appropriate cash, then apply the owner’s share. Sale proceeds can differ again. |
| 6c · Half Kelly gives half the variance | **Incorrect** | For a fixed random return X, Var(0.5X) = 0.25 Var(X). Standard deviation halves. The [75% growth illustration](https://www.mdpi.com/1099-4300/25/2/202) relies on a specified return model. |
| 6d · Any risk means eventual ruin | **Partial** | The limit follows for infinitely many independent trials with fixed positive ruin probability. Finite trials and changing exposures require their own calculation. |
| 7 · Twenty people need 190 links | **Partial** | There are 20 × 19 / 2 possible pairs. A team need not use every pair. A hub reduces links but can overload the reviewer. Compare delays and rework. |

### The nineteen proposed skills

| Claim under test | Verdict | Reason and corrected argument |
|---|---|---|
| 1 · Outcome specification | **Correct** | An acceptance condition gives a reviewer a way to distinguish success from a plausible draft. |
| 2 · Live discovery | **Partial** | Conversations reveal constraints. A paid commitment tests buying intent. |
| 3 · Value pricing | **Partial** | A benefit supports a fee to the extent the buyer credits it to the seller. |
| 4 · Deterministic verification | **Partial** | Rules make repeated checks cheap. They can implement an incorrect rule consistently. |
| 5 · Owned distribution | **Partial** | Contact permission reduces dependence. A platform account remains revocable. |
| 6 · Data rights | **Partial** | Check scope, exclusivity, expiry and incremental value before counting a durable asset. |
| 7 · Capital allocation | **Partial** | Reading accounts exposes cash needs. It cannot guarantee investing skill. |
| 8 · Legal literacy | **Partial** | Recognizing an issue aids escalation. Knowledge grants no professional authority. |
| 9 · Physical constraints | **Partial** | Field knowledge helps identify missing inputs. Validate with an actual operator. |
| 10 · Public speaking | **Partial** | A visible presenter can signal accountability. Measure qualified inquiries and trust. |
| 11 · Community | **Partial** | Test repeated member value and retention without constant founder intervention. |
| 12 · Appearance and voice determine authority | **Unproven** | Audience norms differ. Measure clarity and trust independently of superficial signals. |
| 13 · Negotiation and character assessment | **Partial** | A confident impression can mislead. Compare references, alternatives and staged performance. |
| 14 · Inversion | **Correct** | A single valid counterexample defeats a universal claim. It does not estimate frequency. |
| 15 · Informed veto | **Correct** | Refusal works only with evidence, time, authority and an effective alternative. |
| 16 · Security literacy | **Partial** | Knowledge cannot replace limited permissions and recovery tests. |
| 17 · Decisions under uncertainty | **Partial** | Record expected outcomes before results arrive. Score decisions across repeated cases. |
| 18 · Physical health and attention | **Partial** | Sustainable effort matters. Separate personal observations from universal health prescriptions. |
| 19 · Psychological independence | **Partial** | Self-direction can limit imitation. Independent feedback protects against overconfidence. |

### What evidence changes the conclusion

| Question | Test | What changes the plan |
|---|---|---|
| Does AI actually reduce cost? | Compare matched cases with the same deadlines and error limits. Count review and failures. | If the savings disappear, redesign the workflow before forecasting job losses. |
| Do savings reduce paid work? | Track hours per unit, total units, paid hours, hiring and real wages against comparable groups. | If demand absorbs the savings, revise the displacement forecast for that sector. |
| Who keeps the savings? | Track prices paid, gross profit, retention and supplier costs across a renewal. | If customers or platform owners capture the gains, lower the operator’s profit estimate. |
| Is there a business here? | Verify eligibility, a funded buyer, a paid pilot and repeat collection at positive contribution. | If a required permission or buyer is absent, keep the idea at the research stage. |
| Can it create personal wealth? | Reconcile distributable cash, ownership, debt, taxes and exit assumptions under adverse scenarios. | If the forecast relies on an unpriced exit, keep it separate from liquid reserves. |

**The corrected thesis** is that cheap cognitive work can change the value of other inputs. Each market needs a separate test of demand, substitution and ownership. A household can benefit from cheaper services and lose income at the same time. Those outcomes can coexist without a precise date for AGI.


## File register

The register describes the source snapshot. Line numbers refer to the original Markdown text. The home page and cross-vault directory are indexes. Neither adds an independent observation for each repeated claim.

| Source file | Read in this audit | Main finding or scope |
|---|---|---|
| [[03-Knowledge/1-Singularity/01-Foundations/01-Intelligence-and-Computation\|01 Intelligence and Computation]] | [[#Intelligence and cost]] · [[#Takeoff and the twenty signals]] | Refund example and capability ladder, lines 13–119. Keep the cost comparison. Reject wage inevitability. |
| [[03-Knowledge/1-Singularity/01-Foundations/02-Trajectories-RSI-and-Scenarios\|02 Trajectories RSI and Scenarios]] | [[#Takeoff and the twenty signals]] · [[#The scorecards under test]] | Research cycles, AI 2027, the November update and scenarios. Distinguish the 20 signals from necessary conditions. |
| [[03-Knowledge/1-Singularity/01-Foundations/03-Post-Labor-Economics-and-Demand\|03 Post Labor Economics and Demand]] | [[#Employment and who pays]] · [[#Intelligence and cost]] | Paying for finished work and funding consumption. The later household analysis narrows the earlier collapse claim. |
| [[03-Knowledge/1-Singularity/01-Foundations/04-Scarcity-Axioms-and-Verdict-Theory\|04 Scarcity Axioms and Verdict Theory]] | [[#Scarcity and market power]] · [[#Wealth and business scale]] | P1–P4, A0–A8 and seven verdicts. The assumed dates cannot prove the forecast. |
| [[03-Knowledge/1-Singularity/01-Foundations/05-The-Post-Labor-Singularity-Bible\|05 The Post Labor Singularity Bible]] | [[#Employment and who pays]] · [[#Personal strategy and skills]] | The business, skills and wealth synthesis. Treat the ten tripwires as prompts to remeasure exposure. |
| [[03-Knowledge/1-Singularity/01-Foundations/06-The-Complete-Singularity-Compendium\|06 The Complete Singularity Compendium]] | [[#Wealth and business scale]] · [[#Disputed forecasts and corrections]] | Twelve acts. Key checks include the payer theorem, equations, forecasts and quarantined scenarios. |
| [[03-Knowledge/1-Singularity/02-Markets-and-Industries/01-Human-Needs-and-Value-Chains\|01 Human Needs and Value Chains]] | [[#Scarcity and market power]] · [[#Technology and pricing]] | Sixteen needs, eight chains and institutions. Count beneficiaries and payments separately. |
| [[03-Knowledge/1-Singularity/02-Markets-and-Industries/02-Technology-Models-and-Infrastructure\|02 Technology Models and Infrastructure]] | [[#Technology and pricing]] · [[#Takeoff and the twenty signals]] | Technology and revenue mechanisms. Recheck institutions, capacity and the actual contracting party. |
| [[03-Knowledge/1-Singularity/02-Markets-and-Industries/03-Inventory-of-148-Markets\|03 Inventory of 148 Markets]] | [[#The 148 markets]] | ECO-1 through ECO-148. Inventory IDs classify activities without measuring their value. |
| [[03-Knowledge/1-Singularity/02-Markets-and-Industries/04-Markets-That-Survive\|04 Markets That Survive]] | [[#The 148 markets]] | 135 survival or transformation entries. 79 continuing, 25 conditional and 31 changing models. |
| [[03-Knowledge/1-Singularity/02-Markets-and-Industries/05-Markets-That-Die\|05 Markets That Die]] | [[#The 148 markets]] | 24 decline entries. 22 shrinking and two dying fees. Check overlap by activity. |
| [[03-Knowledge/1-Singularity/02-Markets-and-Industries/06-Markets-That-Emerge\|06 Markets That Emerge]] | [[#New and uncertain markets]] · [[#Disputed forecasts and corrections]] | EM-1–12, U-1–6 and the growth claims. A proposed market still needs a payer. |
| [[03-Knowledge/1-Singularity/03-Humanity-Agency-and-Skills/01-Getting-Away-From-Labor-Thesis\|01 Getting Away From Labor Thesis]] | [[#Delegation and oversight]] · [[#The self-improving company]] | Ten axioms, control, retained work and the operator’s hour. Preserve authority and measure opportunity cost. |
| [[03-Knowledge/1-Singularity/03-Humanity-Agency-and-Skills/02-Getting-Away-From-Labor-Guide\|02 Getting Away From Labor Guide]] | [[#Delegation and oversight]] | G2–G15. Audit logs, boundaries, staffing, sample sizes, worked examples and scheduling. |
| [[03-Knowledge/1-Singularity/03-Humanity-Agency-and-Skills/03-Post-AI-Skills-Master-Guide\|03 Post AI Skills Master Guide]] | [[#Personal strategy and skills]] | Nineteen skills, three horizons and five exclusions. Skill value differs from the price of routine output. |
| [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/01-AI-Leaders-and-Disagreement-Map\|01 AI Leaders and Disagreement Map]] | [[#Forecasts and the people behind them]] | Nine leadership accounts. Compare definitions before reading disagreement as evidence. |
| [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/02-Outside-Hypotheses-and-Signals\|02 Outside Hypotheses and Signals]] | [[#Forecasts and the people behind them]] | H01–H19. Distinguish hypotheses, research leads and observations. |
| [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/03-Salim-Ismail-Organizational-Singularity\|03 Salim Ismail Organizational Singularity]] | [[#Forecasts and the people behind them]] · [[#The self-improving company]] | Five organizational talks. Coordination can prevent errors as well as consume time. |
| [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/04-Tao-Lin-Anthropic-and-Palisade\|04 Tao Lin Anthropic and Palisade]] | [[#Forecasts and the people behind them]] · [[#Takeoff and the twenty signals]] | Palisade interview. Separate a forecast, a controlled demonstration and a deployed incident. |
| [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/05-The-Intelligence-Curse-Drago-and-Laine\|05 The Intelligence Curse Drago and Laine]] | [[#Employment and who pays]] · [[#Forecasts and the people behind them]] | Labor bargaining and the social contract. Concentration is a risk with several possible institutional responses. |
| [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/06-Neil-McDevitt-Two-Year-Archive\|06 Neil McDevitt Two Year Archive]] | [[#Forecasts and the people behind them]] · [[#Personal strategy and skills]] | McDevitt archive. Test the four defenses and channel claims at the paid outcome. |
| [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/07-Builders-Map-and-Profiles-Directory\|07 Builders Map and Profiles Directory]] | [[#Forecasts and the people behind them]] · [[#Disputed forecasts and corrections]] | Builder grid and directory. Fifty detailed views appear separately. The shorter profiles share tests by sector and evidence type. |
| [[03-Knowledge/1-Singularity/04-Voices-and-Thinkers/4.4-Builders-Map.csv\|4.4 Builders Map.csv]] | [[#Forecasts and the people behind them]] · [[#Disputed forecasts and corrections]] | 1,018 CSV records. Names, empty fields and category counts checked separately from founder beliefs. |
| [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/01-The-41-Opportunities-Census\|01 The 41 Opportunities Census]] | [[#The 41 opportunities]] · [[#The scorecards under test]] | 41 proposals. A commercial label cannot substitute for a receipt. |
| [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/02-Opportunity-Rankings-and-Capital-Ladder\|02 Opportunity Rankings and Capital Ladder]] | [[#The scorecards under test]] · [[#Wealth and business scale]] | Cash, impact, combined ranking and capital ladder. The cash formula fails to reproduce material rank adjustments. |
| [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/03-Survival-Screen-Scale-and-Ranked-Bets\|03 Survival Screen Scale and Ranked Bets]] | [[#Wealth and business scale]] · [[#The scorecards under test]] | Twelve survivors, five transition plays, fifteen candidates and the dual-world review. Entry depends on founder constraints. |
| [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/04-The-Self-Improving-Company\|04 The Self Improving Company]] | [[#The self-improving company]] · [[#Delegation and oversight]] | Four operating laws, policy selection, risk limits and staged rollout. Check outcomes against an independent baseline. |
| [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/05-Sovereignty-Doctrine-and-Prep-Playbook\|05 Sovereignty Doctrine and Prep Playbook]] | [[#Personal strategy and skills]] · [[#Wealth and business scale]] | Sovereignty plan. Recalculate acquisition, available hours, exposure and liquidity before treating targets as feasible. |
| [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/06-Phase-1-and-2-Post-Labor-Playbooks\|06 Phase 1 and 2 Post Labor Playbooks]] | [[#Personal strategy and skills]] · [[#Wealth and business scale]] | Two phases. The missing links are permission to serve, collections, data rights and durable renewals. |
| [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/07-Sovereign-25-Offers-and-Adversarial-Audits\|07 Sovereign 25 Offers and Adversarial Audits]] | [[#Three versions of the 25 offers]] · [[#The scorecards under test]] | Original, revised and final offers plus the financial waterfall. The final sum is reproducible. Demand remains open. |
| [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/3.1-Records-41.csv\|3.1 Records 41.csv]] | [[#The 41 opportunities]] · [[#The scorecards under test]] | 41 CSV IDs. Keep the exclusion and the split service variants straight. |
| [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/01-Failure-Modes-and-The-Macro-Case-Against\|01 Failure Modes and The Macro Case Against]] | [[#Disputed forecasts and corrections]] · [[#Wealth and business scale]] | Nine objections and the macro case. A delay changes the forecast without settling eventual displacement. |
| [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/02-Quarantined-Claims-and-Research-Queue\|02 Quarantined Claims and Research Queue]] | [[#Disputed forecasts and corrections]] · [[#The scorecards under test]] | Growth estimates, rejected forecasts and five research questions. Several revisions do not qualify as falsifications. |
| [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/03-Sources-Coverage-Audits-and-Versions\|03 Sources Coverage Audits and Versions]] | [[#The scorecards under test]] · [[#Scarcity and market power]] | Coverage, 17 tensions, version history and HVAC. Follow corrections through dependent claims. |
| [[03-Knowledge/1-Singularity/Glossary-and-Ontology\|Glossary and Ontology]] | [[#Wealth and business scale]] · [[#Scarcity and market power]] | Money definitions, confidence and founder assumptions. Explicitly subtract liabilities from net worth. |
| [[03-Knowledge/1-Singularity/README\|README]] | [[#Employment and who pays]] · [[#Intelligence and cost]] | The 36 links in the All notes section covered the other source files at audit time. The central scarcity question is sound. |
| [[03-Knowledge/1-Singularity/Related-Notes-Across-the-Vault\|Related Notes Across the Vault]] | [[#Forecasts and the people behind them]] · [[#Disputed forecasts and corrections]] | 29 cross-vault entries. Treat repeated claims as pointers. A linked source outside this domain requires its own evidence review. |
