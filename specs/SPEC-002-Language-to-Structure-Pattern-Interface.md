# SPEC-002 — Language-to-Structure Pattern Interface

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Status:** Proposed engineering specification; implementation and validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

Language Scaling requires more than a growing vocabulary. It requires a recoverable relationship between language expressions and the intelligence structures that those expressions carry. This specification defines an interface for discovering, representing, resolving, testing, and evolving such relationships.

A Language-to-Structure Pattern (LSP) is a reusable, conditional mapping between a language expression family and a target structural interpretation. It may also describe the reverse mapping from a structure to a language expression. Neither direction is assumed to be unique, complete, or lossless.

The interface supports natural language, bilingual technical discourse, controlled language extensions, and domain-specific intelligence languages. It does not prescribe a universal grammar or require all intelligence to be expressed in language.

Dependencies: [SPEC-001](SPEC-001-Language-Intelligence-Unit.md), [LMSI-003](../papers/LMSI-003-Natural-Language-as-a-Universal-Intelligence-IR.md), [LMSI-005](../papers/LMSI-005-Language-Mediated-Metric-and-Structural-Computation.md), and [LMSI-006](../papers/LMSI-006-Language-Intelligence-Boundaries-and-Residuals.md).

![Language as an intelligence IR](../figures/Fig-002-Language-as-a-Universal-Intelligence-IR.png)

## 2. Normative conventions and boundaries

MUST denotes a requirement for conformance to this proposed specification; SHOULD denotes a recommended default; MAY denotes an optional capability. These terms specify proposed behavior, not claims about existing implementations.

An implementation MUST distinguish the computational carrier, the language representation, and the target intelligence structure. Similarity in an embedding space MUST NOT by itself establish structural equivalence or operational correctness.

The interface separates six capabilities: description, representation, recovery, operation, verification, and evolution. A pattern may support one without supporting the others. A successful parse is not an authorization to execute, and successful execution is not proof that the recovered interpretation matches the original intent.

## 3. Architectural contract

```text
Language expression + subject + context + objective
                    |
          Pattern discovery / retrieval
                    |
       Candidate structural interpretations
                    |
      Binding / constraints / disambiguation
                    |
       Conformance gate + explicit residuals
                    |
       Target structure / native interface
                    |
       Execution evidence / reverse rendering
                    |
       Differential validation / pattern delta
```

Discovery MAY be performed by an LLM, deterministic parser, retrieval engine, human expert, or a combination. The interface MUST preserve the distinction between proposed structure and validated structure. Native execution is optional for descriptive patterns but requires an explicit execution contract when enabled.

## 4. Pattern families

The initial library SHOULD support the following non-exhaustive families. A pattern MAY belong to multiple families.

| Family | Example language expression | Target structure |
|---|---|---|
| Metric | Higher than its historical baseline | Metric binding, baseline, comparison |
| Evidence | Several weak signs point toward a fault | Evidence graph or scoring tree |
| Relational | A depends on B through C | Typed graph and path |
| Rule | If A holds unless B, consider C | Conditional rule with exception |
| State evolution | After action A, state S changes | State–Delta transition |
| Method | Try a cheaper test before disassembly | Conditional calling path |
| Perspective | Compare each region with its own history | Subject-oriented projection and grouping |
| Meta-intelligence | Change the baseline if the comparison is misleading | Method-selection or generation rule |

These are interface categories, not a claim of a complete ontology. In particular, a metric-indexed structure need not satisfy the axioms of a mathematical metric space.

## 5. Pattern information model

An LSP SHOULD be represented as a Language Intelligence Unit (LIU) or as a versioned component referenced by an LIU. The seven common information groups of SPEC-001 remain authoritative. The following illustrative YAML profile specializes them; it is not a finalized serialization grammar.

```yaml
identity:
  name: Pattern.Metric.BaselineDivergence
  type: LanguageToStructurePattern
  version: 0.1.0
semantics:
  purpose: Recover a baseline-relative comparison
  definition: Compare an observed metric with a contextual reference
  applicability: Comparable observations with compatible units
structure:
  inputs: [object, metric, observation, baseline, comparison]
  relations: [observation_of, reference_for]
  operators: [compare]
  outputs: [comparison_structure]
method:
  calling_path: [identify_metric, resolve_baseline, bind_operator, check_units]
execution:
  native_interfaces: [MetricComparisonEngine]
  constraints: [compatible_units, defined_baseline, defined_operator]
validation:
  evidence: []
  confidence: unassessed
  conformance: untested
  residuals: []
evolution:
  provenance: LMSI-SPEC-002
  delta_history: []
  relay_interfaces: [pattern_review, counterexample_submission]
pattern_interface:
  expression_examples:
    - Temperature is above its historical baseline.
    - Temperature exceeds its reference level.
  required_slots: [metric, observation, baseline, comparison]
  optional_slots: [subject, time_window, tolerance]
  reverse_template: '{metric} is {comparison} its {baseline}.'
  ambiguity_policy: retain_competing_candidates
```

An implementation MUST record pattern identity, version, intended target type, required bindings, applicability, and unresolved constraints. Other fields MAY be deferred for lightweight patterns. Missing values MUST NOT be silently replaced by fabricated defaults.

## 6. Request and response interface

A recovery request SHOULD carry the source expression, language or notation, subject, objective, context references, available target schemas, allowed native interfaces, and resource budget. Context MAY be partial. The request SHOULD distinguish user-supplied facts from inferred facts.

A recovery response MUST return zero or more candidate structures and an explicit outcome. Each candidate SHOULD include its pattern reference, bindings, source spans or provenance, assumptions, evidence, confidence assessment, constraint results, and residuals.

```yaml
outcome: clarification_required
candidates:
  - pattern: Pattern.Metric.BaselineDivergence@0.1.0
    bindings:
      metric: temperature
      comparison: greater_than
      baseline: historical_reference
    missing: [baseline_value, observation_value, time_window]
    conformance: incomplete
    confidence: unassessed
residuals:
  - type: BaselineDefinitionResidual
    blocking: true
    question: Which historical interval defines the baseline?
execution_authorized: false
```

Permitted outcome classes SHOULD include `resolved`, `ambiguous`, `clarification_required`, `unsupported`, and `rejected`. Resolution means a structural interpretation has been selected; it does not imply verified execution. An empty candidate set MUST be representable without inventing a match.

## 7. Discovery, matching, and structural recovery

The recommended pipeline is:

1. Preserve the source expression and identify relevant context.
2. Retrieve candidate patterns by UTN type, name, semantic similarity, examples, or structural signature.
3. Bind explicit and inferred slots separately.
4. Generate competing interpretations when the evidence is insufficient.
5. Check target schema, units, scope, dependencies, and applicability.
6. Select a candidate only when the selection policy permits it; otherwise request clarification or return a residual.
7. Produce a typed structure and its provenance record.

LLM-assisted recovery MAY propose new patterns, but a newly proposed pattern MUST NOT automatically enter the validated library. Retrieval scores, semantic similarity, evidence strength, and operational conformance SHOULD remain distinct quantities.

## 8. Composition and granularity

Patterns MAY be composed into graphs, scoring trees, rule systems, or calling paths. Composition MUST check input/output compatibility, variable scope, units, temporal alignment, and relevant subject or perspective boundaries.

For example, “temperature is rising, vibration is normal, and inspect lubrication first if the trend persists” combines temporal comparison, negative evidence, a persistence condition, and a conditional method preference. It does not justify inventing numerical thresholds, weights, or a diagnostic conclusion.

A coarse interpretation MAY be sufficient for explanation while a finer interpretation is required for execution. Granularity refinement SHOULD localize the missing structure rather than regenerate unrelated parts. Recursive composition MUST have a termination or resource-bound policy.

## 9. Competing interpretations and Explicit Leftover

Consider “sales are unusually low.” Plausible interpretations include a comparison with the same period last year, a seasonal forecast, a peer group, or a target. The language alone does not select a unique baseline.

The interface MUST preserve materially different interpretations until context, evidence, or an authorized decision resolves them. A ranking MAY assist selection but MUST NOT convert uncertainty into fact. Confidence values, if numerical, SHOULD document their meaning and calibration status.

Unsupported expressions, unknown operators, and unclassified structures MUST remain expressible as OTHERS or explicit residuals. A residual SHOULD record its location, affected capability, blocking status, evidence, and proposed next action.

## 10. Native computation and conformance gate

A recovered structure MAY be translated to SQL, a scoring engine, a rule engine, a graph engine, or another native computational interface. Before execution, the implementation MUST check applicable schema constraints, required bindings, operator semantics, permissions, and resource limits.

For SQL, the gate SHOULD verify table and column existence, aggregation grain, join cardinality assumptions, null handling, time windows, and permitted query operations. Read-only execution SHOULD be the default for analytical experiments.

A language model's explanation of an operation is not a substitute for native execution evidence. Native results MUST be associated with the structure version and input snapshot used to obtain them. Side-effecting execution requires separate authorization.

## 11. Reverse rendering and round-trip validation

The reverse interface SHOULD render a target structure into natural or artificial language while identifying omitted information. Round-trip validation is defined by the following experiment:

```text
S0 -> render -> L -> recover -> S1
 |                            |
 native execution             native execution
 |                            |
 R0 -------- compare -------- R1
```

Structural equivalence SHOULD be assessed under declared criteria rather than textual equality. Operational comparison MUST use matched inputs, execution semantics, and tolerances. Equivalent outputs on one dataset do not establish general equivalence.

Validation SHOULD include boundary cases, counterexamples, missing bindings, alternative perspectives, and deliberately perturbed structures. Reverse rendering and recovery SHOULD be separated where feasible to reduce correlated errors. See [SPEC-006](SPEC-006-Language-Structure-Round-Trip-and-Conformance.md).

## 12. Worked example: SQL perspective recovery

Source: “Find regions whose monthly revenue has fallen compared with the previous month, and rank the largest declines.”

The target structure contains a regional grouping, monthly time grain, revenue aggregation, previous-month baseline, signed delta, negative-delta filter, and ascending delta ranking. The revenue definition, currency, calendar, missing-month policy, and comparison period remain bindings to be resolved.

A candidate structure can be expressed as:

```yaml
perspective: RegionalRevenueDecline
subject: business_analyst
object: region
metric: monthly_revenue
baseline: previous_calendar_month
operator: current_minus_baseline
filter: delta_less_than_zero
ranking: delta_ascending
residuals: [revenue_definition, currency, missing_month_policy]
```

For an illustrative dataset with comparable monthly revenue values, region A changes from 100 to 80 and region B from 200 to 190. The expected absolute deltas are -20 and -10, respectively; A ranks first. A percentage-decline perspective would yield -20% and -5%. The two perspectives are different operators even though their ranking happens to agree in this example. A counterexample is A: 1000 to 950 and B: 100 to 80; absolute decline ranks A first while percentage decline ranks B first.

These are manually derived expected results, not executed SQL tests. See [SPEC-003](SPEC-003-Perspective-Representation-Language.md) and [EX-003](../examples/EX-003-SQL-Perspective-Representation-Lab.md).

## 13. Pattern library growth and UTN organization

The library SHOULD support versioned names, aliases, domain-specific types, cross-domain mappings, and multiple organizational planes. Universal naming does not require uniform domain semantics.

Pattern growth follows a governed cycle: observe an unresolved expression, localize its residual, propose a pattern or delta, collect positive and negative examples, check structural and operational conformance, review compatibility, and publish or reject the candidate.

A pattern MAY be experimental, reviewed, validated for a declared scope, deprecated, or rejected. These statuses MUST NOT be interpreted as global guarantees. Historical versions and counterexamples SHOULD remain accessible. Breaking semantic changes MUST be distinguishable from compatible extensions. See [SPEC-005](SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md) and [SPEC-008](SPEC-008-Language-Intelligence-Evolution-and-Relay.md).

## 14. Method learning and Language Scaling

A pattern library is not limited to static mappings. The methods that discover, select, compose, refine, and falsify patterns can themselves be represented as LIUs. This creates a second-order learning resource: a learner can acquire not only a structural expression but also a method for recovering or generating similar structures.

For instance, a method may propose alternative baselines, evaluate their decision relevance, and retain unresolved differences for later investigation. The method's applicability and evaluation criteria MUST be explicit.

The proposed Language Scaling benefit is improved recoverability, transfer, and operational fidelity at a controlled cost. External library use, in-context adaptation, and persistent parameter learning MUST be distinguished in evaluation. More patterns alone do not establish an intelligence dividend.

## 15. Conformance test suite

The following are proposed acceptance tests; none has been executed as part of this document.

| ID | Test | Expected behavior |
|---|---|---|
| LSP-T01 | Required metadata missing | Reject or mark incomplete |
| LSP-T02 | Equivalent paraphrases | Recover equivalent structures under declared criteria |
| LSP-T03 | Ambiguous baseline | Preserve alternatives or request clarification |
| LSP-T04 | Incompatible units | Block native execution |
| LSP-T05 | Negated evidence | Preserve polarity and scope |
| LSP-T06 | Conditional exception | Preserve exception in rule structure |
| LSP-T07 | Unknown operator | Emit explicit residual |
| LSP-T08 | Invalid composition | Reject incompatible binding |
| LSP-T09 | Missing SQL column | Fail conformance before execution |
| LSP-T10 | Round-trip perturbation | Detect material structural or behavioral delta |
| LSP-T11 | Pattern version change | Preserve provenance and report incompatibility |
| LSP-T12 | Recursive pattern expansion | Terminate or report budget exhaustion |
| LSP-T13 | Untrusted source instruction | Treat source as data; do not bypass authorization |
| LSP-T14 | Absolute versus relative decline | Preserve distinct perspective semantics |

A conformance report MUST identify tested profiles, versions, inputs, expected results, actual results, failures, and untested requirements. Passing this suite is not evidence of general language understanding.

## 16. Bottom-up MVP and evaluation

Start with a small library of metric, evidence, rule, and perspective patterns. Implement a typed intermediate structure, a deterministic validator, a native read-only execution adapter, and a residual log. Use LLM recovery as one replaceable component rather than as the sole source of truth.

Compare ordinary natural language, information-matched detailed natural language, structured pattern language, and structured language plus pattern-generation methods. Hold model, task distribution, tool access, and inference budget constant where feasible; separately account for library construction and maintenance costs.

Measure required-slot recovery, structural equivalence, native result agreement, ambiguity detection, false acceptance, held-out transfer, latency, token cost, and human correction effort. Include adversarial paraphrases and independently authored target structures. A useful hypothesis is that structured patterns improve recovery or reduce lifecycle cost without unacceptable loss of flexibility. Equal or worse performance under matched conditions would weaken that hypothesis.

See [EX-002](../examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md), [EX-004](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md), and the [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 17. Open residuals and relay invitation

Open questions include cross-language equivalence, pattern discovery under weak evidence, implicit context recovery, graph and trajectory perspectives that are lost in serialization, confidence calibration, cross-domain transfer, and the economics of maintaining growing pattern libraries.

Contributors are invited to submit a source expression, a proposed target structure, competing interpretations, native test cases, counterexamples, and a versioned pattern delta. A failed recovery with well-localized residuals is a valuable contribution, not merely an unsuccessful parse.

This specification deliberately leaves grammar standardization, transport protocol, confidence calibration, and implementation choices open. Its interfaces and tests are proposals awaiting implementation and independent validation.

**Language Scaling requires not only richer expressions, but also recoverable, verifiable, and evolvable connections between language and intelligence structures.**
