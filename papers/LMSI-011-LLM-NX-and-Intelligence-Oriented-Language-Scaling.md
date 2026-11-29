# LMSI-011 — LLM NX and Intelligence-Oriented Language Scaling

**Language-Mediated Structural Intelligence (LMSI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research date:** 2026-11-29  
**Status:** Research proposal and conceptual architecture; empirical validation pending.

> Do not only scale the learner. Scale the language it learns.

## Abstract

The growth of large language models is commonly discussed in terms of model capacity, training data, and computational resources. This paper proposes a complementary engineering dimension: Intelligence-Oriented Language Scaling, or Language Scaling. Its central premise is that a language is not merely a communication channel but a carrier of accumulated structural, operational, and method intelligence. If the intelligence carried by a language can be deliberately improved, the effective capabilities of a language-mediated system may grow even when its underlying model remains unchanged.

We introduce LLM NX as an open-ended capability architecture progressing from natural-language-mediated intelligence recovery toward explicit structural representation, method generation, verification, and evolving intelligence-language ecologies. The X notation denotes conceptual capability extensions, not numerical performance multipliers. Universal Type and Name (UTN), native structural computation, and residual-driven method learning provide organizational and operational support. A controlled SQL perspective-generation experiment is proposed to distinguish the effects of additional information, representation, method resources, and execution interfaces. Language Scaling is presented as a testable research direction, not an established quantitative scaling law.

**Keywords:** Language Scaling, LLM NX, LMSI, IOLE, LEID, UTN, method learning, structural intelligence, native computation, collective relay.

## 1. From scaling the learner to scaling what is learned

A reader familiar with modern LLMs may begin with a reasonable intuition: a stronger model trained on more data with more computation should acquire more capabilities. This intuition does not need to be discarded. It needs an additional question.

What if two learners of comparable capacity are given languages that differ substantially in their ability to express useful intelligence?

A mechanical apprentice can learn from ordinary descriptions of machine failures. The same apprentice may learn more systematically from a language that explicitly distinguishes symptoms, baselines, evidence strength, diagnostic branches, operating constraints, and corrective actions. A further extension can express how diagnostic methods are generated, compared, and revised.

The learner has not necessarily changed. The learning resource has changed.

The analogy does not establish that an LLM will benefit in the same way. It identifies an experimentally accessible possibility: improve the organization and generative content of what the model encounters, rather than relying exclusively on improvements to the model itself.

The preceding papers establish the distinction between computational carrier, language representation, and target intelligence structure. This paper turns that distinction into an incremental engineering strategy.

## 2. Language Scaling as an engineering variable

Language Scaling is the deliberate extension of a language's capacity to represent, organize, generate, evaluate, and evolve useful intelligence structures.

It is not simply vocabulary growth, multilingual coverage, longer prompts, more training tokens, or greater grammatical complexity. A larger language may be less useful if its definitions are ambiguous, its operators redundant, or its learning cost excessive.

| Scaling dimension | Primary engineering variable |
|---|---|
| Parameter scaling | Model capacity |
| Data scaling | Quantity, quality, and coverage of learning examples |
| Compute scaling | Training and inference resources |
| Language Scaling | Structural and generative content, organization, and interfaces of learning languages |

These dimensions interact. A new language may require additional examples, tokenizer adaptation, inference computation, or model training. Language Scaling is therefore analytically distinguishable but not necessarily statistically independent of other scaling dimensions.

The research objective is to identify language interventions that produce useful capability gains under explicitly measured resource constraints.

## 3. Five axes of Language Scaling

Language growth can occur along several complementary axes:

1. **Structural Scaling:** express objects, relations, metrics, constraints, perspectives, and state structures with greater recoverability.
2. **Operational Scaling:** express operators, preconditions, execution interfaces, and expected effects.
3. **Method Scaling:** express reusable calling paths, search strategies, applicability conditions, and failure modes.
4. **Generative Scaling:** express methods for generating new perspectives, structures, and methods.
5. **Evolutionary Scaling:** express evidence, confidence, falsification, versioned deltas, and controlled revision.

The axes are not a mandatory sequence. A language may have mature operational semantics but weak method-generation semantics. Another may support rich method descriptions while lacking reliable execution interfaces.

A language extension should be evaluated against the residual it is intended to reduce, rather than against an abstract goal of maximum expressivity.

## 4. LLM NX: an open-ended capability architecture

LLM NX denotes a family of language-mediated systems with progressively extended intelligence resources. It does not denote a particular model architecture or a claim of N-fold intelligence.

| Conceptual layer | Capability extension | Representative resource |
|---|---|---|
| LLM 1X | Recover and reconstruct intelligence from natural language | Existing language stock |
| LLM 2X | Explicitly represent and organize structural intelligence | Intelligence Representation Language (IRL) |
| LLM 3X | Generate structures and methods through reusable methods | Intelligence Generation Language (IGL) |
| LLM 4X | Evaluate, falsify, revise, and govern generated intelligence | Evidence, conformance, and evolution language |
| LLM NX | Compose and evolve multiple domain languages and native intelligence units | Growing language ecology, UTN, and Collective Relay |

![LLM NX and Language Scaling](../figures/Fig-009-LLM-NX-and-Language-Scaling.png)

*Figure 9. Planned conceptual illustration of capability extensions, not measured performance levels.*

The layers describe system capabilities rather than mutually exclusive model generations. A present-day LLM may already exhibit elements of every layer. The proposal is to make these capabilities more explicit, addressable, reproducible, and extensible.

A system may skip layers, use them concurrently, or regress when a language extension introduces excessive overhead. NX is an open architecture, not a maturity certification.

## 5. LLM 1X: preserve the intelligence inheritance

Natural language contains accumulated descriptions of scientific reasoning, engineering practices, social coordination, mathematics, and methods of discovery. LLMs can recover and recombine portions of this stock, although the fidelity and provenance of recovered intelligence are variable.

The first engineering principle is inheritance before replacement. An extension should preserve access to natural-language knowledge and the model's existing capabilities. A new domain language should not become a closed vocabulary that prevents the learner from noticing an unfamiliar pattern.

Natural language remains an interface for explaining new units, expressing exceptions, questioning definitions, and recording unresolved residuals.

The distinction between intelligence recovery, reconstruction, integration, transfer, and spillover is developed in [LMSI-004](LMSI-004-Intelligence-Recovery-Reconstruction-and-Spillover.md). An apparent new capability must not automatically be attributed to a new language when the base model already possesses it.

## 6. LLM 2X: make structural intelligence explicit

Consider a business analyst who asks for a SQL query identifying customers at risk of churn. A conventional answer may provide executable SQL without making the analytical perspective explicit.

An illustrative representation-language unit could be:

```yaml
name: Perspective.Customer.RetentionRisk
subject: RetentionAnalyst
purpose: Identify declining customer engagement
object: Customer
metrics: [PurchaseFrequency, PurchaseInterval]
baseline: HistoricalSelf
window: 30_days
operations: [Compare, DetectDivergence, Rank]
outputs: [CustomerId, Evidence, RiskScore, Residuals]
constraints: [MinimumHistory, ExplicitMissingDataPolicy]
```

This is a conceptual schema, not a standardized executable language. Its value is the separation of analytical purpose, perspective, and operational realization. SQL becomes a native implementation of a selected perspective rather than the sole representation of the intelligence involved.

The language may help a model reconstruct a perspective, compare alternatives, or explain why a query is unsuitable. These potential benefits must be compared against an equally informative natural-language description.

## 7. LLM 3X: scale the generation of intelligence

The next question is not merely how to represent a useful perspective, but how to discover one that has not yet been specified.

```yaml
name: Method.Perspective.GenerateDivergence
inputs: [ExistingPerspective, AvailableMetrics, SubjectObjective]
transformations:
  - ChangeBaseline
  - ChangeTimeWindow
  - ChangeGranularity
  - ChangeComparisonGroup
  - ReverseDirection
  - IntroduceComplementaryMetric
selection:
  criteria: [DecisionValue, EvidenceStrength, Novelty, Cost]
  retain: [PromisingCandidates, UnresolvedResiduals]
outputs: [CandidatePerspectives, CallingPaths, RejectedCandidates]
```

This unit expresses a method for generating perspectives rather than a single perspective. Its output is itself a set of intelligence structures that can be represented, evaluated, and reused.

The method can potentially transfer to machine diagnosis by replacing customer engagement with machine operating metrics, and customer history with machine-specific baselines. Transfer is conditional: domain constraints, physical causality, sampling frequency, and safety requirements cannot be inherited merely by renaming fields.

Method generation can be recursive. A meta-method may propose new transformations or revise the candidate-selection strategy. Recursion requires explicit budgets, stopping criteria, and validation gates. Otherwise, language-mediated generation can produce increasingly elaborate but unproductive structures.

## 8. LLM 4X: make correction and evolution first-class

Generating a plausible structure is not equivalent to generating a valid structure. A growing language must express how its intelligence is checked and corrected.

A proposed evolution unit records:

```yaml
candidate: Method.Perspective.GenerateDivergence
version: 0.1.0
status: proposed
evidence: []
confidence: unassessed
validation:
  - SchemaConformance
  - NativeExecution
  - IndependentOutcomeCheck
residuals:
  - UnvalidatedDecisionValue
  - UnknownTransferBoundary
revision_policy: ProposeDeltaThenValidate
```

Confidence should not be inferred from fluent language alone. Conformance checks can establish whether a candidate satisfies a specified interface; native execution can establish whether it runs; independent outcome checks are needed to establish whether it serves its intended purpose.

Failed candidates are valuable learning resources when their failure conditions are preserved. A revision must retain provenance and support rollback. A language that records only successful-looking results may amplify error rather than intelligence.

## 9. UTN and the organization of LLM NX

Universal Type and Name (UTN) provides a proposed organizational substrate for growing intelligence languages. A name can serve as a calling address for a versioned structure, method, or validation unit; a type can describe its semantics and composition constraints.

A resolution operation should return candidate units, their versions, applicability conditions, evidence, and unresolved ambiguity. It should not silently equate similarly named units.

Universal does not mean uniform. SQL perspective languages, robot control languages, and scientific method languages may retain distinct grammars and native execution semantics while exposing interoperable UTN interfaces. Multiple classification planes may coexist.

The language supplies new candidate types and methods to UTN; UTN supplies organization and addressability to the language. This reciprocal growth is the UTN–Language Co-Evolution hypothesis developed in [LMSI-010](LMSI-010-UTN-Based-Growing-Intelligence-Languages.md).

A name is not itself a capability. The associated definition, method resource, execution interface, and evidence must be available to the system.

## 10. Incremental deployment without mandatory retraining

Language Scaling can begin outside the model's parameters.

| Deployment mechanism | What changes | Principal limitation |
|---|---|---|
| In-context examples | Current inference context | Context cost and limited persistence |
| Retrieved lexicon and methods | Accessible external resources | Retrieval and resolution errors |
| Structured outputs and tools | Interfaces and executable actions | Grammar compliance does not ensure semantic correctness |
| Fine-tuning | Selected model behavior | Training cost and possible regressions |
| Continued pretraining | Model's learned distribution | Higher cost and uncertain retention |
| Tokenizer or architecture changes | Computational representation | Compatibility and retraining requirements |

The preferred initial strategy is to establish a measurable benefit using a fixed model and external resources. Persistent model learning can be investigated after the value of the language extension has been demonstrated.

External resource use must not be described as parameter learning. A model that performs well only when a method definition is retrieved has acquired a useful system-level capability, but persistent internalization has not been demonstrated.

## 11. Native computation and the limits of language extension

Language can express an operation without being its native execution engine. SQL engines, graph algorithms, constraint solvers, physical simulators, and control systems may provide the operational fidelity that language-mediated inference alone cannot guarantee.

A proposed NX calling path is:

```text
Subject objective
  -> recover relevant intelligence
  -> resolve structural and method units
  -> generate candidate perspectives
  -> check applicability and constraints
  -> execute through native interfaces
  -> independently evaluate outcomes
  -> localize residuals
  -> propose versioned language or method deltas
```

The LLM can propose, interpret, and coordinate; native engines can execute specified operations; validation can reject invalid outcomes. These roles are not exclusive and may be implemented by different components.

Some residuals require new observations rather than new language. Others require more capable native computation or a better model. Language Scaling must not be treated as a universal substitute for perception, grounding, physical interaction, or exact calculation.

## 12. Measuring the Language Extension Intelligence Dividend

Language Extension Intelligence Dividend (LEID) measures the difference in effective capability attributable to a specified language intervention under stated comparison conditions.

Let Q be a predeclared task-quality measure and C a vector of lifecycle costs. For a baseline B and intervention L, report:

```text
Delta_Q = Q(L) - Q(B)
Delta_C = C(L) - C(B)
```

Costs include language design, learning examples, context tokens, inference, retrieval, native execution, verification, and maintenance. Where a scalar utility is appropriate, define its weights before evaluation. Otherwise, report the quality-cost frontier rather than collapsing incompatible metrics into a single score.

Structural Intelligence Density (SID) can be operationalized for a particular benchmark as validated structural content recovered per unit of expression cost. The numerator must be defined using task-specific structural units and independent checks. Token count alone is not intelligence density.

A conceptual relationship is:

```text
Effective capability = F(model, data, compute, language,
                         method resources, native execution, validation, task)
```

This is a dependency model, not a fitted scaling equation. No exponent, monotonicity, or multiplicative gain is assumed. Language Scaling may yield zero or negative dividends.

## 13. Bottom-up MVP: SQL perspective generation

Use a fixed model, a synthetic relational database, and a task suite asking for useful analytical perspectives and correct executable queries. Include retention, revenue divergence, seasonality, and anomaly discovery. Reserve unseen schemas and objectives for transfer evaluation.

| Arm | Resources |
|---|---|
| A | Ordinary natural-language task and SQL interface |
| B | Detailed natural-language perspective descriptions |
| C | Information-matched structured perspective language |
| D | C plus structured perspective-generation methods |
| E | D plus UTN resolution, native validation, and residual feedback |
| F | C plus the same generation-method content as D in ordinary prose |

B versus C isolates representation as far as practical; D versus F tests method-language form with method content matched; C versus D estimates the combined contribution of additional method resources and their representation. D versus E measures a system bundle and requires further ablations to isolate UTN, validation, and feedback.

Use the same database, model version, decoding settings, task distribution, and execution permissions. Record actual token and tool costs. Run both matched-budget and unconstrained-resource comparisons. Randomize task order and repeat stochastic trials. Freeze the evaluation set before language refinement; use a separate development set for revisions.

Metrics include SQL execution correctness, semantic agreement with task intent, valid nonredundant perspective coverage, decision relevance, transfer to held-out schemas, residual discovery, and lifecycle cost. Decision relevance should be assessed with a predeclared rubric and blinded reviewers where feasible. Native SQL execution alone cannot establish analytical value.

Report uncertainty across tasks and runs, paired comparisons, failure categories, and representative counterexamples. Do not use the generating model as the sole judge of its own outputs.

## 14. Testable hypotheses and falsification

| Hypothesis | Expected observation | Evidence against the hypothesis |
|---|---|---|
| NX-H01: Structural representation dividend | C improves structural recovery relative to B | No gain or worse quality at comparable cost |
| NX-H02: Method-language dividend | D improves transfer relative to F | Prose performs equally well or better |
| NX-H03: Incremental capability extension | Fixed-model interventions improve held-out tasks | Gains vanish outside development examples |
| NX-H04: UTN addressability dividend | Resolution reduces repeated description and selection errors | Resolution and maintenance costs exceed savings |
| NX-H05: Evolutionary dividend | Verified deltas improve later held-out performance | Revisions accumulate errors or overfit |
| NX-H06: Complementarity | Native execution reduces operational residuals | Interfaces introduce equivalent or greater errors |

These are local hypotheses, not claims of universal superiority. A negative result should localize the failed mechanism: insufficient expressivity, poor learnability, missing information, excessive context cost, invalid methods, weak grounding, or unreliable verification.

A particularly informative result would be that structured language improves conformance but not decision quality. It would indicate that the representation intervention has solved only one part of the intelligence problem.

## 15. Strategic implications: an open language ecology

Language Scaling creates a research entry point that does not necessarily require ownership of a frontier training cluster. A domain expert and an LLM can begin by defining a small lexicon, expressing reusable methods, and constructing a reproducible benchmark. Larger teams can investigate corpus design, persistent learning, and model adaptation.

The resulting artifacts may have three complementary values: native executable intelligence, language-mediated learning resources, and UTN-addressable relay units. Collective Learning can connect these artifacts across domains, provided provenance, licensing, compatibility, and evidence are preserved.

An open ecology also needs governance. Competing definitions should remain distinguishable; unsupported equivalences should be marked; unknown cases should have explicit leftovers. Natural-language explanations should accompany formal units so that readers can understand and challenge their assumptions.

The objective is not to force every domain into one artificial language. It is to enable useful languages to grow, interact, and transfer intelligence without losing their operational boundaries.

## 16. Riding the LLM toward next-generation intelligence

The NX strategy favors incremental inheritance: reuse the intelligence already accessible through LLMs, identify residuals, extend the language and method resources, and add native capabilities where required.

This strategy is especially relevant to world intelligence. Language can carry accumulated knowledge of entities, causal relations, actions, and learning methods. It cannot guarantee grounded state estimates or accurate physical simulation. An ecology of selectively called world models may therefore complement rather than replace language-mediated intelligence.

The comparative advantage of incremental extension over relatively independent world-model development remains an empirical question. Continuous dynamics, perception, and real-time control may favor architectures that are not primarily language-mediated. The strategic proposal is to test inheritance and selective extension before paying unnecessary relearning costs, not to rule out alternative architectures.

See [LMSI-012](LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md) and [LMSI-013](LMSI-013-Selective-World-Modeling-and-World-Model-Ecology.md).

## 17. Conclusion and research relay

The central shift proposed by LMSI is from treating language solely as material consumed by an intelligence learner to treating language itself as an engineering variable for intelligence growth.

LLM NX gives this shift an open-ended architectural interpretation. Natural-language intelligence inheritance, explicit representation, method generation, verification, and language evolution can be combined incrementally. UTN can organize the growing units; native computation can address operational residuals; independent evidence can govern their evolution.

The proposal does not establish a new scaling law, numerical intelligence multipliers, or guaranteed superiority over other AI development pathways. Its value lies in a concrete research question that can be tested today: can a better-organized and more generative learning language produce more validated intelligence from a comparable learner?

A useful relay begins with one domain, one residual, one language extension, and one controlled experiment. Preserve the negative results as carefully as the positive ones. Let the language grow only where evidence supports the growth.

**Do not only scale the learner. Scale the language it learns — and verify the intelligence that grows.**

### Repository navigation

- [LMSI-007 — Intelligence-Oriented Language Engineering](LMSI-007-Intelligence-Oriented-Language-Engineering.md)
- [LMSI-008 — Intelligence Representation and Generation Languages](LMSI-008-Intelligence-Representation-and-Generation-Languages.md)
- [LMSI-009 — Language Extension Intelligence Dividend](LMSI-009-Language-Extension-Intelligence-Dividend.md)
- [LMSI-010 — UTN-Based Growing Intelligence Languages](LMSI-010-UTN-Based-Growing-Intelligence-Languages.md)
- [SPEC-004 — Perspective Generation and Method Language](../specs/SPEC-004-Perspective-Generation-and-Method-Language.md)
- [SPEC-008 — Language Intelligence Evolution and Relay](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md)
- [EX-004 — SQL Perspective Generation and Transfer Lab](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md)
- [EXT-003 — Structural Intelligence Density and Language Scaling](../extensions/EXT-003-Structural-Intelligence-Density-and-Language-Scaling.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md)

Related research areas include controlled natural languages, domain-specific languages, ontology engineering, program synthesis, tool learning, and synthetic training curricula. A systematic comparison is reserved for the related-work document; no priority or novelty claim over these fields is established here. Repository links follow the planned v0.1.0 layout and may remain unresolved until the corresponding artifacts are created.
