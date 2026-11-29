# LMSI-009 — Language Extension Intelligence Dividend

**Measuring the Intelligence Gains of Language Scaling without Necessarily Scaling the Learner**

Authors: Sizhe Tan & GPT-Obot  
Research date: 2026-11-29  
Version: v0.1.0  
Status: Research proposal; empirical validation pending  
License: Apache-2.0

## Abstract

Can an existing language model become a more effective intelligence system simply by changing the language through which intelligence is represented, organized, called, and learned? Language-Mediated Structural Intelligence (LMSI) proposes that language is not merely an input channel but a carrier of accumulated structural and method intelligence. This paper introduces the Language Extension Intelligence Dividend (LEID): the measurable difference in effective intelligence attributable to a specified language extension under controlled conditions. Starting from bilingual human–AI research and the gradual formation of a shared Structural Intelligence (SI) vocabulary, we develop seven candidate dividend dimensions, distinguish representation gains from additional information and external computation, and propose controlled experiments using SQL perspective discovery and method transfer. Universal Type and Name (UTN) provides a candidate organizational infrastructure. LEID is intended as an evaluation framework for Language Scaling, not an established empirical law or a claim that vocabulary alone creates intelligence.

**Keywords:** Language Scaling, LEID, intelligence-oriented language engineering, structural intelligence density, UTN, method learning, cognitive relay, conformance.

## 1. A familiar experience with an unfamiliar implication

A researcher and a language model may begin a collaboration using ordinary natural language. As the collaboration proceeds, recurring distinctions acquire names. A lengthy explanation of how to isolate a discrepancy becomes *Residual Localization*. A reusable sequence of method calls becomes a *Calling Path*. A transferable research contribution becomes a *Relay*.

These expressions are not necessarily new words. Their operational meanings, however, become richer within the collaboration. A short expression may eventually identify an entire family of structures, constraints, methods, and expectations.

Our bilingual SI research provides a motivating observation. Chinese supports exploratory discussion and intuitive reformulation; English technical terminology connects the discussion to existing technical discourse; SI-specific terms stabilize newly developed distinctions; specifications and executable structures make selected distinctions explicit. This is a description of a collaborative practice, not evidence that one natural language is intrinsically superior to another.

The question is whether the observed convenience can be converted into a reproducible engineering advantage. Can a deliberately designed language extension improve the ability of an unchanged model to recover structures, discover perspectives, and transfer methods?

This question shifts attention from scaling the learner alone to scaling the language it learns.

## 2. Definition and scope of LEID

Let a language extension L1 augment a baseline language L0 with explicitly defined vocabulary, structural expressions, method descriptions, or composition and resolution conventions. Let M be a fixed model configuration and T a distribution of tasks. Let R denote the available evidence, tools, context, and resource budget.

For a predeclared evaluation function Q, define the conditional dividend:

```
LEID_Q = E_T[Q(M, L1, R) - Q(M, L0, R)]
```

The expectation is over tasks and, where applicable, repeated stochastic runs. This is an estimand, not a prediction of a positive result. The evaluation function must specify what counts as improvement and which costs it includes.

In practice, the dividend should first be reported as a vector rather than a universal scalar. An extension may improve accuracy while increasing latency, or improve transfer while making onboarding more expensive. A negative dividend is a legitimate outcome.

A language extension can operate through in-context definitions, a shared lexicon, retrieved method descriptions, a controlled grammar, or persistent model adaptation. These interventions must be identified separately. The fixed-model experiment is the initial research target, not a restriction on the eventual scope of Language Scaling.

## 3. Why language extension is not simply vocabulary expansion

A new label is valuable only when its interpretation and use can be recovered reliably. Renaming an ordinary comparison does not necessarily add intelligence. A language unit may instead package a comparison together with its baseline, scope, direction, uncertainty, applicability conditions, and verification procedure.

Three distinctions matter:

- **Lexical extension:** introduces an address for a concept.
- **Structural extension:** makes relations, operators, constraints, and composition explicit.
- **Generative extension:** represents methods for producing, evaluating, correcting, and evolving structures.

The latter two can be expressed in natural language as well as in a DSL. The research question is not whether artificial syntax is inherently superior, but whether particular representations make useful intelligence more accessible and transferable.

See [LMSI-007](LMSI-007-Intelligence-Oriented-Language-Engineering.md) and [LMSI-008](LMSI-008-Intelligence-Representation-and-Generation-Languages.md).

## 4. Seven candidate dividend dimensions

| Dimension | Candidate benefit | Operational measure | Possible negative result |
|---|---|---|---|
| Semantic compression | Less repeated explanation | Total tokens per accepted result, including definitions | Glossary overhead exceeds savings |
| Intelligence addressability | Reliable retrieval and invocation | Correct unit resolution and invocation rate | Ambiguous names or wrong versions |
| Structural composability | More valid combinations | Valid novel compositions on held-out tasks | Incompatible units combined fluently |
| Method transfer | Reuse across tasks and domains | Verified transfer success on unseen schemas | Superficial analogy without operational fidelity |
| Learning efficiency | Faster acquisition of usable behavior | Examples, trials, or tokens to a fixed criterion | Brittle dependence on exact syntax |
| Human–AI collaboration | Less repair and clarification | Human time, clarification turns, accepted outputs | Higher review burden or false confidence |
| Collective relay | Reuse by independent participants | Independent reconstruction and adaptation rate | Local jargon fails outside original context |

These dimensions are overlapping rather than additive. For example, improved addressability may reduce tokens and improve transfer simultaneously. Reporting all three as independent monetary gains would double-count benefits.

![Language Extension Intelligence Dividend](../figures/Fig-007-Language-Extension-Intelligence-Dividend.png)

*Figure 7. Planned conceptual illustration of dividend channels and validation boundaries.*

## 5. Semantic compression and intelligence density

A shared term can compress a long explanation, but only relative to a decoder that knows its meaning. A term that saves 100 tokens in a familiar conversation may require 500 tokens of explanation in a new session. Compression must therefore be evaluated across the lifecycle of the language resource.

A candidate measure of Structural Intelligence Density (SID) is the number of independently validated task-relevant structural obligations recovered per unit of representation cost. Obligations might include a correct baseline, aggregation scope, comparison direction, or constraint. Their definitions and weights must be specified before evaluation; otherwise the measure rewards arbitrary decomposition.

SID is not the number of technical terms per token. A dense but ambiguous representation may reduce recovery fidelity. Nor is SID a universal measure of intelligence. It is a task-conditioned measure of recoverable structure.

A useful experiment varies representation length while holding semantic obligations constant and measures the resulting recovery–cost frontier. See [EXT-003](../extensions/EXT-003-Structural-Intelligence-Density-and-Language-Scaling.md).

## 6. UTN and intelligence addressability

Universal Type and Name (UTN) can turn a language unit into an address for an explicit intelligence resource. The type identifies its structural role; the name identifies a particular unit; a version identifies the definition used in a run.

For example, a candidate unit may be named `Perspective.Temporal.Divergence` and typed as a perspective-generation method. Its definition identifies required metrics, time windows, comparison baselines, native execution interfaces, and validation obligations.

The address alone is insufficient. A resolution service or supplied lexicon must recover the correct definition, including its version and scope. Unresolved or competing meanings should produce an explicit residual rather than a fabricated definition.

UTN may reduce repeated explanation and support composition, but its own creation, indexing, resolution, and maintenance costs must enter the evaluation. Universal interoperability does not require a single universal grammar or rigid type hierarchy.

See [LMSI-010](LMSI-010-UTN-Based-Growing-Intelligence-Languages.md) and [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md).

## 7. A bottom-up SQL example

Consider a database containing customer identifiers, order dates, and order amounts. A manager asks which customers warrant retention investigation. A baseline model may generate a plausible SQL query, yet omit the distinction between declining frequency, declining revenue, seasonal behavior, and insufficient observation history.

A candidate language extension represents the selected perspective explicitly:

```yaml
name: Perspective.Customer.RetentionSignal
subject: BusinessManager
purpose: PrioritizeRetentionInvestigation
object: Customer
metrics: [OrderFrequency, Revenue]
baseline: PreviousComparableWindow
operators: [Aggregate, Compare, Rank]
constraints: [CompleteWindows, MinimumHistory]
output: [Candidate, Evidence, Residual]
```

This is illustrative notation, not a finalized grammar. The perspective describes a signal, not a verified probability of churn. A native SQL engine computes aggregates; a validation procedure checks date boundaries, null handling, joins, and denominator semantics.

Suppose a customer has four orders in the previous complete window and two in the current complete window. The frequency delta is minus two orders, or minus 50 percent relative to the previous window. This arithmetic example is constructed, not an observed experiment. If the previous window has zero orders, the percentage change is undefined and must be handled explicitly. If the current window is incomplete, the comparison is not automatically valid.

The language extension may help a model preserve these obligations across query generation. It may also fail: a model can reproduce the notation correctly while generating an incorrect join. Structural expression and operational conformance must be scored independently.

## 8. From perspective expression to perspective generation

The larger potential dividend arises when the language also represents how to generate useful perspectives. A method unit might propose changing the baseline, grouping, time window, comparison subject, or metric, then evaluate each candidate against decision relevance, evidence sufficiency, redundancy, and cost.

A held-out task could ask the same model to investigate equipment degradation using sensor observations rather than customer orders. A transferable method would preserve the abstract comparison and evidence logic while replacing domain-specific entities and constraints. It would not mechanically equate customer churn with machine failure.

The method must identify which assumptions transfer and which require new evidence. A successful transfer is one whose resulting structure and native operations satisfy independently defined target-domain criteria.

This is the distinction between giving the model more answers and giving it reusable resources for generating answers. It connects LEID directly to Method Learning and Calling Path Intelligence.

## 9. The attribution problem

An apparent dividend can arise from several sources:

1. Additional facts or instructions supplied only to the extended-language condition.
2. Better organization of equivalent information.
3. Access to reusable methods not supplied to the baseline.
4. Additional retrieval, tool calls, or native computation.
5. Familiarity with the syntax from pretraining or earlier context.
6. Persistent adaptation of model parameters.

These sources are all potentially useful in engineering, but they answer different scientific questions. A system-level dividend may include them; a representation-only dividend must control them.

An information-matched natural-language control is essential. It should express the same facts, constraints, and method steps as the structured representation, with comparable examples and access to tools. Exact semantic equivalence is difficult to guarantee; independent review and a checklist of semantic obligations can reduce this uncertainty. Report remaining mismatches rather than treating the control as perfect.

## 10. Experimental design

Use a fixed model snapshot where available, fixed decoding settings, randomized task order, independent sessions, and a versioned database fixture. Separate development tasks from held-out evaluation tasks. Freeze the language definitions before the held-out evaluation.

| Arm | Intervention | Primary contrast |
|---|---|---|
| A | Ordinary task request and SQL | Practical baseline |
| B | Detailed natural language containing the same perspective obligations as C | Information enrichment: B vs A |
| C | Structured perspective language | Representation: C vs B |
| D | C plus perspective-generation methods | Added method resource: D vs C |
| E | D plus UTN resolution, native validation and residual feedback | Integrated system: E vs D |
| F | B plus natural-language descriptions of the same generation methods as D | Method representation: D vs F |

The additional F arm is a refinement of the five-arm core protocol, designed to separate method content from method notation. E is a bundled intervention and cannot isolate the effect of UTN without further ablations. Run E variants removing resolution, validation feedback, or residual recording individually when resources permit.

All arms should have access to the same SQL execution environment when measuring query correctness. If one arm receives automated repair feedback, report this as a separate intervention. Use equal-budget and actual-cost comparisons: the former tests performance under a resource ceiling, the latter measures practical efficiency.

## 11. Evaluation and statistical reporting

Predefine one primary endpoint, such as the proportion of tasks producing a correct native result and satisfying all mandatory perspective obligations. Secondary endpoints include valid nonredundant perspectives, decision relevance, transfer fidelity, residual detection, and total cost.

Use deterministic fixtures for executable correctness. Use blinded independent reviewers for decision relevance and novelty where feasible, with an explicit rubric and disagreement reporting. A model judge may supplement but should not be the sole source of validation for the model being evaluated.

Report paired task-level differences, uncertainty intervals, sample size, missing outputs, failures, and the distribution of costs. Resample by task rather than treating repeated generations of the same task as independent evidence. A small pilot can estimate variance and reveal protocol flaws before a larger confirmatory experiment. Avoid selecting only successful examples or tuning on the held-out set.

## 12. Lifecycle economics and break-even

A practical dividend must include the cost of creating and maintaining the language extension. For N comparable tasks, a simplified cost model is:

```
C0(N) = N * c0
C1(N) = F + N * c1
Break-even N = F / (c0 - c1), when c0 > c1
```

Here F is the incremental setup cost and c0 and c1 are per-task costs measured at a comparable quality threshold. Costs must use a common unit, such as dollars or human minutes; token counts cannot be directly added to minutes without an explicit conversion.

For illustration only, if defining and testing a lexicon takes 120 human minutes and saves three minutes per accepted task, the simplified break-even point is 40 tasks. Maintenance, version migration, and failed invocations may increase it. If per-task savings are nonpositive, no finite break-even exists under this model.

Quality improvements can still justify additional cost. In that case report the quality–cost frontier rather than claiming a cost-saving dividend.

## 13. Learning, collaboration, and relay

A model's successful use of a newly defined language in one conversation does not demonstrate persistent parameter learning. Test immediate comprehension, reuse in a fresh context with the lexicon, transfer to unseen tasks, and retention after removing the lexicon as distinct conditions. The last condition must not assume access to hidden model state or training records.

The human participant also learns. A shared lexicon may improve question formulation, error localization, and review. Measure human onboarding and correction effort, not just model tokens. A randomized crossover study can compare ordinary language and extended language, but must account for carryover: once a participant learns a distinction, it may influence later baseline tasks.

Collective Relay extends the test to independent researchers and models. Can a recipient recover the intended method from its versioned definition and examples without the original conversation? Can they identify a failure, propose a Delta, and preserve compatibility with existing validated cases? This tests whether a local collaboration resource becomes a transferable intelligence resource.

See [EX-001](../examples/EX-001-Bilingual-SI-Research-as-Language-Extension.md) and [LMSI-014](LMSI-014-Language-Intelligence-Co-Evolution-and-Collective-Relay.md).

## 14. Negative dividends and governance

Language extensions can become liabilities. Overloaded terminology, excessively rigid grammars, stale definitions, circular validation, and excessive abstraction may reduce effective intelligence. A model may learn to emit convincing structural labels without recovering the intended operations. A shared vocabulary can also stabilize shared misconceptions.

Preserve ordinary-language escape routes, explicit OTHERS categories, competing definitions, and unresolved residuals. Maintain versioned definitions, provenance, executable conformance cases, and rollback paths. Do not promote a newly generated unit solely because a model assigns it high confidence. Require evidence appropriate to its operational consequences.

A failed extension is useful research evidence when the failure is localized: ambiguity, poor learnability, incorrect native binding, invalid transfer, or maintenance overhead. Such residuals guide the next language-design iteration rather than being hidden by aggregate scores.

## 15. Testable hypotheses and falsification

The following are local hypotheses supporting the repository-level LEID and Language Scaling research program, not established findings.

| Hypothesis | Expected observation | Counterevidence |
|---|---|---|
| LEID-H1 | C improves structural recovery over information-matched B | No reproducible improvement or worse recovery |
| LEID-H2 | D improves held-out method transfer over C | Gains restricted to copied examples |
| LEID-H3 | D improves transfer or cost over information-matched F | Natural-language methods perform equally well or better |
| LEID-H4 | UTN resolution reduces repeated invocation cost at scale | Resolution and maintenance overhead dominate |
| LEID-H5 | Independent recipients recover and adapt units more reliably | Benefits disappear outside original collaboration |
| LEID-H6 | Validated language revisions improve held-out conformance | Revisions overfit development cases or introduce regressions |

Null results narrow the domain of applicability. A result showing that detailed natural language performs as well as a DSL would weaken a syntax-specific claim but could still support the value of explicitly representing method intelligence. Conversely, a positive integrated-system result does not by itself establish a representation-only effect.

## 16. Relationship to Language Scaling and LLM NX

Language Scaling treats the structural, operational, methodological, generative, and evolutionary content of language as an engineering variable. LEID supplies an evaluation interface for that variable. IOLE supplies a design process; UTN supplies a candidate organization and addressing infrastructure; native SI computation supplies operational and verification interfaces.

The conceptual LLM NX framework describes increasingly rich language-mediated capabilities: structural expression, method generation, evaluation, and evolution. NX is not a measured multiplier. LEID experiments can determine whether a particular extension actually yields a benefit, at what cost, and under which conditions.

The strategic implication is conditional but important: if reproducible dividends can be obtained without changing the base model, language engineering becomes an accessible research direction for individuals and small teams. Larger-scale adaptation may subsequently amplify or internalize successful extensions. Neither outcome is guaranteed.

## 17. Conclusion and relay invitation

The motivating observation is simple: a growing shared research language can make complex intelligence easier to discuss and call. The scientific challenge is to determine whether this convenience becomes measurable structural, operational, methodological, and collaborative improvement.

Begin with one recurring problem, one explicit residual, and one small language extension. Compare it against an information-matched natural-language alternative. Execute the resulting structures in their native environment. Record both benefits and failures, including the cost of maintaining the extension. Invite independent participants to reconstruct and improve it.

**Do not only scale the learner. Scale the language it learns — and measure the dividend.**

### Related repository resources

- [LMSI-001 — Reinterpreting the Intelligence of LLMs](LMSI-001-Reinterpreting-the-Intelligence-of-LLMs.md)
- [LMSI-006 — Language Intelligence Boundaries and Residuals](LMSI-006-Language-Intelligence-Boundaries-and-Residuals.md)
- [LMSI-011 — LLM NX and Intelligence-Oriented Language Scaling](LMSI-011-LLM-NX-and-Intelligence-Oriented-Language-Scaling.md)
- [EX-004 — SQL Perspective Generation and Transfer Lab](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md)
- [SPEC-006 — Language Structure Round Trip and Conformance](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md)
- [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Related-work comparison should include controlled natural languages, DSLs, ontologies, program synthesis, tool learning, and in-context learning. This paper does not establish priority over those fields; a systematic literature comparison is deferred to the repository's planned [related-work document](../research/BASELINES-AND-RELATED-WORK.md).

**Evidence status:** motivating collaborative observations and conceptual analysis only. No controlled experimental results are reported. Examples and numerical values are illustrative. Figure and companion-document links follow the planned repository structure and may remain unresolved until those assets are generated.
