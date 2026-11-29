# LMSI-008 — Intelligence Representation and Generation Languages

**Language-Mediated Structural Intelligence (LMSI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Research date:** 2026-11-29  
**Status:** Conceptual framework, illustrative design, and proposed validation  
**License:** Apache-2.0

## Abstract

Language Scaling becomes substantially more interesting when the object of language engineering is not only an intelligence structure but also the method that generates it. This paper distinguishes Intelligence Representation Languages (IRLs), which expose structures, perspectives, and operations, from Intelligence Generation Languages (IGLs), which expose reusable transformations, search policies, applicability conditions, evaluation methods, and revision mechanisms. The distinction is functional rather than syntactic: both roles may coexist in one language. A relational database example develops the progression from SQL queries to explicit perspectives, perspective-generation methods, meta-methods, and evidence-governed method evolution. Universal Type and Name (UTN) provides a proposed organization and calling infrastructure, while native computation and independent conformance checks distinguish plausible generation from validated intelligence. The paper connects Intelligence-Oriented Language Engineering (IOLE) to method learning and proposes controlled experiments that separate information availability, representation, method transfer, and feedback effects. The central hypothesis is that explicitly learnable generation methods can extend the effective intelligence of an existing LLM beyond the recovery of previously represented structures. This hypothesis remains open to experimental verification and falsification.

**Keywords:** Language Scaling; intelligence representation; intelligence generation; IOLE; perspective generation; method learning; UTN; calling paths; native computation; residual-driven evolution.

## 1. From learning an answer to learning how answers are generated

A database analyst can show an apprentice a query that identifies customers whose purchasing activity has declined. The apprentice may reproduce that query accurately without understanding why this particular perspective was selected, which alternative perspectives deserve attention, or how to construct a useful perspective for an unfamiliar database.

A more informative lesson explains the method: select a subject and objective, identify relevant metrics, establish a comparison baseline, vary the time window, examine divergence, and test whether the resulting evidence warrants action. The apprentice can then attempt to apply the method to inventory, machine maintenance, or service demand.

The difference is not simply that the second lesson contains more words. It makes a generative relationship explicit: a family of intelligence structures can be constructed from a method under specified conditions.

An LLM already learns many such relationships implicitly from natural language, code, and examples. The question raised by IOLE is whether deliberately designed languages can make them more accessible, reusable, and verifiable.

**Do not only teach the learner intelligence structures. Teach it how those structures can be generated.**

## 2. Two complementary language roles

An **Intelligence Representation Language (IRL)** describes an intelligence structure at a selected granularity. It may specify an object, metric, relation, rule, perspective, state, operator, or calling path. Its purpose is to make the represented intelligence recoverable and usable.

An **Intelligence Generation Language (IGL)** describes how candidate intelligence structures are constructed, adapted, evaluated, and revised. Its purpose is to make generative methods themselves available as learning and calling resources.

| Dimension | Representation role | Generation role |
|---|---|---|
| Primary object | A structure or perspective | A method that constructs structures |
| Inputs | Objects, metrics, evidence | Existing structures, objectives, residuals |
| Output | Explicit intelligence artifact | Candidate artifacts and generation trace |
| Main question | What is this intelligence? | How and when can it be generated? |
| Validation | Semantic and operational conformance | Candidate quality, transfer, cost, failure behavior |
| Evolution | Revise the represented structure | Revise the generation method and its applicability |

These roles do not require separate grammars or separate models. A method can itself be represented as an IRL object and invoked as an IGL operation. Existing programming languages, rule systems, and natural language already support portions of both roles. The proposal is to organize these capabilities explicitly around intelligence learning and evolution, not to claim that generative notation is new in itself.

## 3. Five levels of intelligence expression

A relational database provides a useful cognitive transition because its native operations are relatively well specified.

1. **Data expression:** represent customers, orders, dates, and amounts.
2. **Operational expression:** specify filtering, joining, grouping, and aggregation in SQL.
3. **Perspective expression:** identify the subject, objective, metrics, baseline, and interpretation of an analysis.
4. **Perspective-generation expression:** specify transformations that construct alternative useful perspectives.
5. **Evolutionary expression:** specify how evidence, failures, costs, and residuals revise the generation methods.

A SQL query can encode parts of the third level and a SQL-generating program can implement parts of the fourth. The levels distinguish functions, not limitations imposed by a particular language. They also need not form a mandatory linear sequence: a discovered failure at level five can require changes to a data definition at level one.

The strategic transition occurs when a learner can recover and apply the fourth and fifth levels rather than merely reproduce outputs from the first three.

![SQL perspective and generation languages](../figures/Fig-006-SQL-Perspective-and-Generation-Languages.png)

*Figure 6. Proposed progression from native data operations to explicit perspective intelligence, generation methods, and evidence-governed evolution.*

## 4. A perspective as an intelligence object

Consider a business manager seeking early signs of declining customer engagement. The following illustrative notation exposes the analytical intent before a query is generated.

```yaml
perspective: Customer.Retention.ActivityDecline
subject: BusinessManager
object: Customer
purpose: Identify candidates for retention investigation
metric: CompletedOrderCount
windows:
  current: 30 days before cutoff
  baseline: preceding 30 days
comparison: baseline_count - current_count
eligibility: baseline_count >= 2
selection: decline >= 2
output: [customer_id, baseline_count, current_count, decline]
interpretation: Activity decline, not a calibrated churn probability
residuals: [seasonality, customer_tenure, missing_transactions]
```

This is not merely an alternative spelling of SQL. It exposes decisions that may otherwise remain implicit: whose objective is served, what comparison is meaningful, and which interpretation is justified. It also preserves the distinction between a measurable indicator and a causal or predictive claim.

A perspective can be treated as an object with identity, applicability, evidence, and operational bindings. Several perspectives may use the same native query while differing in subject or decision context. Conversely, one perspective may require different queries on different database schemas.

## 5. Binding perspective intelligence to native computation

Assume a PostgreSQL-style table `orders(customer_id, ordered_at, status)` with non-null customer identifiers and UTC timestamps. Each row represents one order. Let the cutoff be midnight UTC on 2026-11-29. The two windows are half-open and non-overlapping.

```sql
WITH counts AS (
  SELECT customer_id,
    COUNT(*) FILTER (WHERE ordered_at >= TIMESTAMPTZ '2026-10-30 00:00:00+00'
      AND ordered_at < TIMESTAMPTZ '2026-11-29 00:00:00+00') AS current_count,
    COUNT(*) FILTER (WHERE ordered_at >= TIMESTAMPTZ '2026-09-30 00:00:00+00'
      AND ordered_at < TIMESTAMPTZ '2026-10-30 00:00:00+00') AS baseline_count
  FROM orders
  WHERE status = 'completed'
    AND ordered_at >= TIMESTAMPTZ '2026-09-30 00:00:00+00'
    AND ordered_at < TIMESTAMPTZ '2026-11-29 00:00:00+00'
  GROUP BY customer_id
)
SELECT customer_id, baseline_count, current_count,
       baseline_count - current_count AS decline
FROM counts
WHERE baseline_count >= 2 AND baseline_count - current_count >= 2
ORDER BY decline DESC, customer_id;
```

For an illustrative fixture, suppose customers A, B, C, and D have baseline/current completed order counts of (5, 2), (2, 0), (1, 0), and (3, 4). The expected output is A with decline 3 and B with decline 2. C is ineligible; D does not satisfy the decline threshold. These expectations are manually derived, not execution results.

Conformance requires checking timestamp boundaries, order identity, status semantics, missing data, and schema compatibility. The query result does not establish churn, causation, or the value of an intervention. Those require separate evidence.

The IRL makes the intent available to the learner; the native engine computes the specified result; independent checks assess whether the binding preserves the intent.

## 6. From a perspective to a perspective-generation method

A single perspective is a point in a larger space of possible analyses. A generation method describes how to explore that space purposefully.

```yaml
method: Perspective.Generate.Divergence
inputs: [seed_perspective, available_metrics, subject_objective, budget]
preconditions:
  - Comparable observations or an explicit normalization method exist
transformations:
  - ChangeTimeWindow
  - ChangeBaseline
  - ChangeMetric
  - ChangeObjectGrouping
  - ReverseComparisonDirection
  - IntroduceComparisonSubject
constraints:
  - Preserve metric units or declare conversion
  - Reject unsupported joins and temporal leakage
  - Record changes to interpretation and eligibility
candidate_evaluation:
  hard_gates: [schema_conformance, semantic_conformance, privacy_policy]
  soft_criteria: [decision_relevance, evidence_strength, novelty, cost]
control:
  - Deduplicate equivalent candidates
  - Retain useful complementary perspectives
  - Stop at declared budget or exhaustion
outputs: [candidate_perspectives, calling_paths, evidence, residuals]
```

The method is not a promise that every transformation produces value. Changing a baseline may introduce seasonality bias; changing a grouping may hide minority patterns; reversing a comparison may answer a different question. The generation language must preserve these possibilities rather than silently assume validity.

Candidate evaluation can use a scoring tree, human review, deterministic checks, or a combination. Hard constraints should not be overridden by high soft scores. Soft criteria and their weights are subject-dependent and must be declared rather than treated as universal.

## 7. Perspective generation as constrained search

Let a perspective be a structured object P and a transformation T produce a candidate P' = T(P). A method M defines an admissible transformation family, a candidate evaluation procedure, and a stopping policy.

The search state includes the current perspective, visited candidates, remaining budget, and unresolved residuals. Transformations can be composed, but composition is not automatically valid: changing a metric may invalidate a baseline or require a different native engine.

A practical search loop is:

```text
Initialize frontier with the seed perspective.
While frontier is nonempty and budget remains:
    Select a candidate and an applicable transformation.
    Construct a new candidate and record its parent and delta.
    Check hard constraints and semantic compatibility.
    If rejected, record the reason and continue.
    Bind to native computation when feasible.
    Evaluate evidence, relevance, novelty, and cost.
    Retain useful candidates and expand promising branches.
Return retained candidates, rejected branches, and unresolved residuals.
```

This connects generation languages to constrained delta evolution and calling-path intelligence. A search can be implemented using several algorithms; the language should specify required behavior without prematurely fixing one implementation. A bounded search cannot guarantee global completeness. Explicit leftovers preserve what was not explored.

## 8. Method transfer across target intelligence spaces

Suppose the same divergence method is transferred from customer retention to machine maintenance. Customers become machines, completed orders become operating measurements, and the business objective becomes early fault investigation.

The transferable structure is not the original SQL syntax. It is the relationship between an object, metric, comparison baseline, direction of divergence, eligibility, evidence, and decision objective.

The transfer must nevertheless be conditional. Machine vibration measurements may require frequency-domain processing, sampling alignment, and operating-load normalization. A customer-order threshold has no direct authority in the new domain. The generation language should distinguish invariant method structure from domain-specific bindings and unresolved assumptions.

This is a candidate bridge to imitation-based method transfer: a method may be useful before strong equivalence is established, provided the differences are made explicit and native validation determines whether the adaptation works.

A successful transfer is stronger evidence of method accessibility than reproducing the original query, but it does not by itself establish that the model has acquired a durable internal method.

## 9. Meta-methods and method-generation intelligence

A method may itself become the target of generation. For example, a meta-method could propose a new divergence-search method when the existing method repeatedly produces redundant or misleading perspectives.

```yaml
meta_method: Method.Adapt.FromResidual
inputs: [method_version, failure_records, validated_examples, budget]
operations:
  - LocalizeRecurringFailure
  - ProposeApplicabilityRefinement
  - ProposeTransformationAdditionOrRemoval
  - GenerateCounterexampleTasks
  - CompareCandidateMethodWithParent
acceptance:
  - Pass required conformance checks
  - Improve declared held-out objectives within budget
  - Preserve mandatory regression cases
  - Record tradeoffs and remaining residuals
outputs: [candidate_method_version, validation_report, rollback_reference]
```

This introduces a recursive relationship: representation languages expose methods as objects, generation languages construct candidate methods, and evolutionary interfaces govern their acceptance.

Recursion should be controlled. A meta-method does not receive authority to redefine its own acceptance criteria without review. Versioning, bounded resources, independent test sets, and rollback prevent unrestricted self-modification from being mistaken for learning.

## 10. Calling paths as learnable generation resources

A generated artifact is only one part of the intelligence produced during a search. The calling path records why transformations were attempted, what alternatives were rejected, which native checks were invoked, and what evidence changed the direction of search.

A useful path record contains a method identifier and version, input context, chosen transformation, parent and child structures, evidence references, decision, cost, and residual. Failed branches can be valuable learning resources because they reveal applicability boundaries.

Such a record is not equivalent to a model's hidden reasoning process. It is an observable operational trace designed for replay, evaluation, and method learning. The trace can be represented in a language accessible to both LLMs and deterministic components.

Method learning can then target not only individual nodes but reusable path fragments, branching policies, and conditions for stopping or switching methods. Granularity remains an engineering variable: excessive detail may increase cost without improving transfer.

## 11. UTN organization and composability

Universal Type and Name (UTN) can provide stable calling addresses for perspectives, transformations, methods, and meta-methods. An illustrative lexicon might contain:

| Name | Type | Role |
|---|---|---|
| `Perspective.Customer.ActivityDecline` | Perspective | Represent an analytical objective |
| `Operator.Baseline.Change` | Transformation | Construct a candidate comparison |
| `Method.Perspective.Divergence` | GenerationMethod | Explore a perspective family |
| `Method.Adapt.FromResidual` | MetaMethod | Propose method revisions |

Names are not evidence of equivalence. Resolution must consider version, domain, input and output contracts, applicability, and ambiguity. Competing definitions and approximate matches should remain visible rather than being forced into a single hierarchy.

UTN can organize intelligence language growth across multiple planes: semantic classification, native execution, method calling, evidence, and evolution. A language unit may participate in several planes without requiring a universal syntax for every domain.

The detailed interface is reserved for SPEC-005 and LMSI-010. The examples here are conceptual, not registered identifiers.

## 12. LLM participation and native responsibility

The LLM can propose perspectives, interpret domain language, suggest transformations, translate candidate structures into native operations, and explain residuals. Native components can enforce formal constraints, execute SQL, compute scores, replay state transitions, and check invariants. Human or independently grounded evaluation can assess whether the results actually serve a subject's objective.

A useful architecture is bidirectional. The LLM supplies candidate intelligence to native systems; native results supply evidence and counterexamples to the LLM and the growing language library. Neither side is assumed infallible. A deterministic engine may faithfully execute a wrong specification, and an LLM may plausibly explain a wrong result.

Conformance Before Runtime means that contracts and safety conditions should be checked before consequential execution wherever feasible. For the database MVP, use read-only access, synthetic or authorized data, bounded query resources, and explicit validation of generated queries.

## 13. Language Scaling and the distinction between use and learning

An IRL can increase the accessibility of represented intelligence. An IGL may increase the accessibility of the methods that generate intelligence. Together they motivate a broader interpretation of Language Scaling: improve not only the stock of expressible structures but also the generative and evolutionary resources available to learners.

Several deployment mechanisms are possible: in-context examples, retrieval from a method library, tool interfaces, fine-tuning, or continued pretraining. They should not be conflated. Improved performance with an external method library demonstrates system-level access to intelligence, not necessarily parameter learning. Durable internal acquisition requires separate retention and transfer tests without the original scaffolding.

The LLM NX framing is a conceptual progression of capabilities, not a numerical performance multiplier. Representation, generation, and evolution may be introduced incrementally on the same base model. Whether the resulting benefit exceeds the cost of language design, interpretation, and maintenance is an empirical question.

## 14. Bottom-up validation program

Use synthetic relational databases with controlled semantics, a fixed base model, and held-out schemas. Include tasks requiring known perspectives, discovery of useful alternatives, and transfer to new domains. Establish an independent reference set of valid perspectives and permit novel candidates to be evaluated by blinded reviewers rather than automatically marking them wrong.

| Arm | Available resources |
|---|---|
| A | Ordinary natural language and SQL |
| B | Detailed natural language containing matched perspective and method information |
| C | Structured perspective representations, with equivalent perspective information in a matched B subset |
| D | Structured perspectives plus generation methods, compared with B containing equivalent method information |
| E | D plus UTN resolution, native conformance feedback, and residual-driven revision |

The comparisons have different meanings. A versus B measures additional guidance; matched B versus C or D tests representation effects; C versus D tests added method resources; D versus E measures a bundled feedback intervention. Additional ablations should isolate UTN, native feedback, and revision. Match token and compute budgets where possible, report deviations, and also report end-to-end costs including external computation and language preparation.

Randomize task order, repeat model calls with documented settings, freeze the test set before evaluation, and report uncertainty and failure cases. Avoid leaking held-out tasks through examples or method revisions.

## 15. Measures, hypotheses, and falsification

Primary outcomes should include native query correctness, semantic fidelity to the declared perspective, valid nonredundant perspective coverage, and held-out method transfer. Secondary outcomes include decision relevance, invalid candidate rate, residual discovery, token usage, latency, execution cost, and human review effort.

Define valid perspective coverage against a declared reference set, with separately reported validated novel perspectives. Define transfer success as satisfying a held-out task's semantic and operational acceptance criteria, not merely generating syntactically valid SQL. Measure decision relevance with a predeclared rubric or downstream outcome where available.

The central hypothesis, aligned with the repository's H-002, is that explicit generation-method resources improve held-out transfer relative to representation-only resources under comparable budgets. A stronger hypothesis is that structured generation language improves performance relative to information-matched prose. Neither follows automatically from the other.

Evidence against the stronger hypothesis includes equivalent or superior prose performance, increased invalid candidates, excessive maintenance costs, or improvements that disappear on unfamiliar schemas. If native feedback accounts for all gains, attribute the gains to feedback rather than to language structure. If transfer fails when scaffolding is removed, report assisted use rather than durable internal learning.

No experimental effect size is claimed in this paper.

## 16. Open residuals and research opportunities

The proposal leaves important questions open. What is the smallest useful generation-language unit? Which method components should be explicit and which are better left to flexible natural language? How should incompatible subject objectives be represented? How can generation policies avoid redundant search without suppressing valuable novelty? How should approximate method equivalence be evaluated across domains?

There is also a risk of language overengineering. A grammar may make existing methods easy to express while making unexpected methods difficult to propose. Natural-language escape paths, explicit OTHERS categories, competing definitions, and residual records should remain available. Language evolution should be governed by evidence rather than by a preference for increasingly elaborate notation.

Related research areas include domain-specific languages, program synthesis, query-by-example, automated feature engineering, planning, meta-learning, ontologies, and neuro-symbolic systems. A systematic literature comparison is needed before asserting novelty or superiority. The specific research emphasis here is the integration of learnable intelligence representation, generation, native verification, and collective evolution under Language Scaling.

A small team can investigate this direction with a single database, a few perspectives, a handful of transformations, and a reproducible benchmark. The useful contribution may be a negative result, a validated method, a compact language unit, or a localized residual that another researcher can extend.

## 17. Conclusion and relay

The distinction between representation and generation changes what it means to extend a language for AI. A language can expose not only what an intelligence structure is, but how it can be constructed, adapted, evaluated, and improved. Generation methods can themselves become representable intelligence objects, enabling controlled recursive method learning.

The proposed architecture preserves the strengths of existing LLMs while connecting them to explicit method resources, UTN organization, native computation, and independent evidence. It does not require a new foundation model to begin experimentation, nor does it guarantee that a richer language produces a more capable system.

The next paper examines how to measure the resulting benefits and costs through the Language Extension Intelligence Dividend (LEID).

**Language Scaling should extend not only the intelligence a language can represent, but also the intelligence it can help a learner generate.**

### Repository connections

- [LMSI-007 — Intelligence-Oriented Language Engineering](LMSI-007-Intelligence-Oriented-Language-Engineering.md)
- [LMSI-009 — Language Extension Intelligence Dividend](LMSI-009-Language-Extension-Intelligence-Dividend.md)
- [LMSI-010 — UTN-Based Growing Intelligence Languages](LMSI-010-UTN-Based-Growing-Intelligence-Languages.md)
- [SPEC-003 — Perspective Representation Language](../specs/SPEC-003-Perspective-Representation-Language.md)
- [SPEC-004 — Perspective Generation and Method Language](../specs/SPEC-004-Perspective-Generation-and-Method-Language.md)
- [SPEC-005 — UTN Intelligence Lexicon and Name Resolution](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md)
- [SPEC-006 — Language Structure Round Trip and Conformance](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md)
- [EX-003 — SQL Perspective Representation Lab](../examples/EX-003-SQL-Perspective-Representation-Lab.md)
- [EX-004 — SQL Perspective Generation and Transfer Lab](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md)
- [EXT-004 — Artificial Languages as Method Learning Resources](../extensions/EXT-004-Artificial-Languages-as-Method-Learning-Resources.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Forward references are intentional. The notations are illustrative, the SQL fixture has not been executed, and the proposed experiments have not been performed. No quantitative scaling law or general performance advantage is established.
