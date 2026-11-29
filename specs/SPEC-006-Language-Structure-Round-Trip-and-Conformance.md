# SPEC-006 — Language–Structure Round-Trip and Conformance

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Status:** Proposed engineering specification; implementation and validation pending  
**License:** Apache-2.0

> Do not only scale the learner. Scale the language it learns — and verify the intelligence that grows.

## 1. Purpose and scope

A maintenance expert can describe a diagnostic procedure in ordinary language. An LLM can recover a plausible scoring tree from that description. But how do we establish that the recovered tree preserves the expert's thresholds, exceptions, evidence dependencies, and decision boundaries? A fluent explanation of the recovered tree is not sufficient evidence.

This specification establishes a round-trip interface for evaluating language-mediated structural intelligence. It covers natural language, controlled language extensions, LIUs, perspective definitions, generation methods, and native computation. Its purpose is to distinguish successful linguistic reconstruction from preservation of operational intelligence and to turn differences into addressable research resources.

The specification builds on [SPEC-001](SPEC-001-Language-Intelligence-Unit.md), [SPEC-002](SPEC-002-Language-to-Structure-Pattern-Interface.md), [SPEC-003](SPEC-003-Perspective-Representation-Language.md), [SPEC-004](SPEC-004-Perspective-Generation-and-Method-Language.md), and [SPEC-005](SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md). It does not assert that language and target structures are bijective or that every domain admits an exact equivalence test.

![Language intelligence capability boundaries](../figures/Fig-004-Language-Intelligence-Capability-Boundaries.png)

## 2. Normative conventions and principles

MUST, MUST NOT, SHOULD, and MAY indicate requirements, prohibitions, recommendations, and permissions within this proposed specification.

- **Spec-first:** freeze the intended semantics and comparison contract before observing candidate outputs.
- **Conformance before runtime:** check bindings, types, constraints, permissions, and execution limits before native dispatch.
- **Independent verification:** a generator's explanation MUST NOT be the sole oracle for its own output.
- **Explicit leftover:** unknown, ambiguous, untested, and unsupported properties MUST remain visible.
- **Contextual equivalence:** equivalence claims MUST identify their subject, purpose, domain, granularity, and evidence boundary.
- **Collective relay:** retain reproducible fixtures, counterexamples, provenance, and revision history.

Passing a schema check does not establish semantic correctness. Passing finite behavioral tests does not establish universal equivalence. A verified computation does not establish that its objective is appropriate for a particular subject.

## 3. Round-trip architecture

```text
Reference structure S0 -- encode E --> language L0
        |                                 |
        |                         recover R (LLM/LSP)
        |                                 |
        |                         candidate structure S1
        |                                 |
        |                         pre-runtime conformance
        |                                 |
 native reference execution       native candidate execution
        |                                 |
        +------ differential comparison -+
                                          |
                          residual localization / relay
                                          |
                     reverse render E' --> language L1
```

Two complementary protocols are required for a complete evaluation profile:

- **Structure-origin round trip:** S0 → L0 → S1. Compare S0 and S1 structurally and operationally under a declared contract.
- **Language-origin round trip:** L0 → S1 → L1. Compare intended commitments in L0 with commitments in L1, and record ambiguities that cannot be resolved from the original language.

The second protocol MUST NOT fabricate a unique reference structure where the source is ambiguous. An expert-approved interpretation set, partial constraints, or an explicit unresolved result may be the appropriate oracle.

Repeated round trips MAY test drift, but convergence to a stable representation is not proof of correctness. A consistently wrong interpretation can be a fixed point.

## 4. Evaluation objects and identity

| Object | Required responsibility |
|---|---|
| Reference artifact | Source structure or source intent, with provenance |
| Language artifact | Exact text, language profile, context and encoding version |
| Recovery artifact | Candidate structures, bindings, assumptions and confidence |
| Comparison contract | Equivalence scope, tolerances, invariants and oracle |
| Execution fixture | Input snapshot, engine version, limits and expected properties |
| Conformance report | Layer-specific outcomes, evidence and residuals |
| Relay record | Counterexamples, proposed changes and regression obligations |

Every run MUST have a stable run identifier. References to LIUs, LSPs, PRL definitions and PGML methods MUST be version-pinned or accompanied by a frozen resolution manifest. A mutable alias alone is insufficient for reproducibility.

The evaluation envelope is a companion record, not a replacement for the seven-group LIU information model in SPEC-001. It MAY itself be registered as an Evaluation or Method LIU when its semantics and calling contract are established.

## 5. Comparison contract and equivalence profiles

A comparison contract MUST specify what is being preserved and what differences are acceptable before candidate evaluation.

| Profile | Comparison target | Example |
|---|---|---|
| Semantic | Intent and commitments | Same threshold interpretation |
| Structural | Typed nodes, relations, constraints | Equivalent rule graph |
| Operational | Input-output behavior | Same scoring decisions on fixtures |
| Perspective | Subject, objective, baseline, granularity | Same customer cohort and time window |
| Method | Generation constraints and reachable useful outcomes | Equivalent candidate families within budget |
| Evolution | Preservation under permitted changes | Compatible version migration |

Profiles are non-exclusive. Structural identity is not required for operational equivalence: two different SQL plans may implement the same query semantics. Conversely, identical graph topology may conceal different units, operators, or thresholds.

Canonicalization MAY normalize ordering, identifiers, or declared commutative operations. It MUST NOT erase meaningful differences, including strict versus inclusive inequalities, missing-value policy, temporal boundaries, or evidence dependence. Approximate equivalence MUST declare a metric, tolerance, and applicable domain. Non-transitive approximate matches MUST NOT be treated as an equivalence class without additional justification.

## 6. Conformance gates and outcome semantics

The following gates separate pre-runtime authorization from post-runtime evidence.

| Gate | Required check | Timing |
|---|---|---|
| G1 | Schema, required fields, version resolution | Before runtime |
| G2 | Type, unit, binding and semantic constraints | Before runtime |
| G3 | Native interface, authorization, resource and safety limits | Before runtime |
| G4 | Native execution and operational invariants | After authorized execution |
| G5 | Independent comparison against reference or oracle | After execution or static analysis |
| G6 | Residual completeness and relay eligibility | Before promotion |

Each applicable check MUST report PASS, FAIL, UNKNOWN, or NOT_APPLICABLE. NOT_APPLICABLE requires justification. UNKNOWN is not PASS. An unresolved mandatory pre-runtime check MUST block dispatch; a failed check MUST NOT be bypassed by a high aggregate confidence score.

The overall result is FAIL if any mandatory check fails; otherwise UNKNOWN if any mandatory check remains unresolved; otherwise PASS for the declared profile. A blocked run records downstream checks as UNKNOWN with reason `blocked_by_gate`, not as successful tests. Optional failures remain visible even when the mandatory profile passes.

For read-only descriptive profiles, execution MAY be inapplicable. Such a result MUST NOT be advertised as operational conformance.

## 7. Illustrative exchange record

The following YAML is a proposed companion envelope, not a finalized serialization standard. Field names are local to this specification.

```yaml
run_id: rt-scoring-001
profile: [semantic, structural, operational]
reference:
  artifact: fixture:scoring-tree-v1
  provenance: authored-reference
language:
  artifact: fixture:diagnostic-description-v1
  representation: natural-language
  context: maintenance-triage
recovery:
  candidate_artifact: fixture:recovered-tree-v1
  resolution_manifest: fixture:resolved-units-v1
  assumptions: []
comparison:
  subject: maintenance-technician
  objective: prioritize-inspection
  domain: synthetic-binary-evidence
  granularity: rule-and-score
  numeric_tolerance: 0
  oracle: fixture:independent-reference-v1
execution:
  mode: sandbox-read-only
  fixture_set: fixture:all-binary-inputs-v1
  max_cases: 8
  side_effects: forbidden
report:
  status: UNKNOWN
  checks: []
  residuals: []
  reason: not-yet-executed
```

An implementation MUST preserve source artifacts and actual candidate outputs separately. It MUST NOT overwrite a failed candidate with a corrected candidate under the same artifact identity. Credentials and private data SHOULD be excluded from relay artifacts; redacted fixtures MUST identify any resulting loss of reproducibility.

## 8. Recovery and comparison procedure

```text
freeze(reference, context, contract, fixtures, resolution_manifest)
encode reference or ingest source language
recover candidate interpretations without access to hidden oracle outputs
retain competing candidates and unresolved bindings
for each candidate within declared budget:
    check G1, G2, G3
    if mandatory gate is not PASS:
        record blocked candidate and residuals
        continue
    execute reference and candidate on matched fixtures where applicable
    compare declared invariants and behavior using independent oracle
    reverse-render candidate without copying source text as proof
    compare semantic commitments and localize differences
    record G4, G5, G6 and all evidence
return report, candidate set, and relay-ready residuals
```

Candidate selection MUST use a predeclared policy. Selecting the best candidate after viewing hidden test answers invalidates a held-out evaluation. If an interactive clarification is permitted, its content and cost MUST be recorded. Recovery may use an LLM, deterministic parser, retrieval system, or hybrid approach; the contract is independent of the computational carrier.

## 9. Worked fixture: scoring-tree round trip

Consider a synthetic maintenance-triage rule, not a real equipment safety procedure. Let V, T and L be binary indicators of abnormal vibration, rising temperature, and recent lubrication respectively. The reference score is:

```text
score = 2*V + 2*T - L
inspect = (score >= 3)
```

The source language says: “Assign two points each for abnormal vibration and rising temperature. Subtract one point if lubrication was recent. Prioritize inspection at three points or above.”

Suppose recovery produces the correct score but changes the decision predicate to `score > 3`. The difference is a localized rule residual, not a failure of every recovered structure.

| V | T | L | Score | Reference inspect | Candidate inspect |
|---|---|---|---:|---|---|
| 0 | 0 | 0 | 0 | no | no |
| 0 | 0 | 1 | -1 | no | no |
| 0 | 1 | 0 | 2 | no | no |
| 0 | 1 | 1 | 1 | no | no |
| 1 | 0 | 0 | 2 | no | no |
| 1 | 0 | 1 | 1 | no | no |
| 1 | 1 | 0 | 4 | yes | yes |
| 1 | 1 | 1 | 3 | yes | no |

The candidate has exact score agreement on all eight inputs but decision agreement on only seven. Its decision recall on the two positive fixtures is 1/2. The mandatory decision invariant fails despite 87.5% aggregate decision agreement. Exhaustive enumeration establishes the discrepancy for this declared finite domain only; it says nothing about real maintenance effectiveness.

The minimal counterexample is `(V,T,L) = (1,1,1)`. A repair proposal changes the strict inequality to an inclusive inequality. The revised candidate requires a new version and a full regression run. Missing or nonbinary inputs are outside this fixture and MUST be rejected or handled by a separately declared policy.

## 10. Perspective and method round trips

For PRL, the reference is more than a SQL statement. It includes subject, objective, object population, metrics, baseline, temporal window, granularity, missing-data policy and assessment criteria. Two queries returning the same rows on one snapshot may diverge on another snapshot or encode different perspectives.

A customer-retention fixture SHOULD include customers with no recent orders, duplicate transactions, null values, and events exactly on window boundaries. A native SQL comparison MUST use the same data snapshot and declared dialect semantics. Compare unordered results as multisets unless ordering is part of the contract. Compare nulls, ties, and numeric precision explicitly.

For PGML, exact output identity is often inappropriate because generation methods may produce several valid perspectives. A method contract SHOULD specify allowed transformations, forbidden transformations, resource budget, required candidate families, selection criteria and stopping conditions. Evaluate constraint satisfaction, useful coverage, novelty relative to the reference library, and transfer to held-out schemas. A method that generates many invalid candidates MUST NOT receive credit merely for diversity.

Method conformance includes the calling path where the path is a required property. Where only behavior matters, alternative paths MAY pass if they satisfy the same declared constraints. Recursion and search MUST be bounded before dispatch.

## 11. Residual localization and representation

Residuals are first-class outputs rather than discarded errors. A report SHOULD distinguish representation loss, recovery error, perspective loss, granularity mismatch, operational divergence, dynamic mismatch, grounding gap, conformance violation, verification gap and evolution incompatibility. Several categories MAY apply to one observation.

```yaml
residual_id: rt-scoring-001:r1
family: [structural-recovery, operational, conformance]
location: decision.predicate
expected: score >= 3
observed: score > 3
counterexample: {V: 1, T: 1, L: 1}
impact: missed-positive-decision
status: open
proposed_delta: replace-strict-with-inclusive-comparison
regression_obligation: all-eight-binary-fixtures
```

Localization SHOULD identify the smallest supported difference, but MUST preserve uncertainty when several explanations remain plausible. The UTN resolver MAY associate a residual with existing operator or pattern LIUs; approximate resolution is a candidate hypothesis, not a verified diagnosis.

Residuals SHOULD distinguish observed failure from untested capability. Absence of evidence for an operation is not evidence of failure. Conversely, absence of a reported residual is not proof of completeness.

## 12. Measurement and Language Scaling attribution

Report a vector of outcomes rather than a single intelligence score:

- Required semantic commitments preserved / required commitments assessed, with unassessed commitments separately counted.
- Structural precision and recall over declared typed elements and constraints.
- Operational agreement, class-specific errors and invariant violations.
- Perspective retention and useful generation coverage on held-out tasks.
- Clarification count, tokens, tool calls, latency, execution cost and verification cost.
- Residual discovery rate, localization accuracy and regression success.

Undefined denominators MUST be reported as undefined rather than zero or one. Weighted aggregates MAY support comparisons if weights are declared in advance; they MUST NOT override mandatory gates. Structural Intelligence Density (SID) and Language Extension Intelligence Dividend (LEID) SHOULD use verified task outcomes and include the cost of language construction and maintenance when evaluating lifecycle benefits.

To isolate representation effects, compare information-matched natural-language and structured-language conditions. To isolate method effects, provide equivalent method content in both forms. To isolate native verification effects, hold the candidate-generation protocol fixed while varying the verification intervention. Report uncertainty across tasks and repeated model runs; do not treat one successful round trip as a scaling law.

## 13. Evolution, regression and Collective Relay

A failed round trip MAY produce a proposed Delta to an LIU, LSP, PRL definition, PGML method, resolver or native interface. The Delta MUST identify the affected version, rationale, evidence, dependencies, compatibility impact and regression obligations.

A proposed correction MUST NOT automatically become a trusted lexicon entry. Promotion requires the applicable conformance profile and independent review or verification. Failed and superseded candidates SHOULD remain available for audit. Rollback MUST restore a known artifact version and its dependency manifest, not merely its display name.

A relay package SHOULD contain the original task, source language, reference or intent constraints, candidate artifacts, comparison contract, execution fixture, report, minimal counterexamples and open questions. It SHOULD also explain the cognitive path by which the residual was discovered, so a subsequent researcher can reproduce the reasoning rather than only inherit the conclusion.

## 14. Conformance test suite

The following are proposed acceptance fixtures, not completed test results.

| ID | Fixture | Expected outcome |
|---|---|---|
| RT-01 | Required field absent | G1 FAIL; no dispatch |
| RT-02 | Unresolved required UTN version | G1 UNKNOWN; no dispatch |
| RT-03 | Incompatible measurement units | G2 FAIL |
| RT-04 | Unauthorized native operation | G3 FAIL; no dispatch |
| RT-05 | Equivalent commutative ordering | Structural PASS under declared normalization |
| RT-06 | Inclusive threshold changed to strict | Operational FAIL at boundary |
| RT-07 | Ambiguous source with two valid interpretations | Preserve both or request clarification |
| RT-08 | Fluent paraphrase with changed rule | Semantic FAIL |
| RT-09 | SQL window boundary mismatch | Operational FAIL on boundary fixture |
| RT-10 | SQL duplicate-row mismatch | Multiset comparison FAIL |
| RT-11 | Valid alternative PGML path | PASS if path identity is not required |
| RT-12 | Unbounded generation recursion | G3 FAIL; no dispatch |
| RT-13 | Oracle unavailable | G5 UNKNOWN |
| RT-14 | High aggregate score with mandatory violation | Overall FAIL |
| RT-15 | Corrected candidate overwrites failed artifact | Evolution conformance FAIL |
| RT-16 | Descriptive-only profile without execution | No operational conformance claim |

An implementation claiming this proposed profile MUST publish applicable fixture results and explain exclusions. Passing these fixtures is necessary for the declared MVP profile, not sufficient for general correctness.

## 15. Bottom-up MVP and experimental design

Start with the finite scoring fixture in Section 9 and [EX-002](../examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md). Implement a small typed rule representation, deterministic reference evaluator, candidate validator, exhaustive binary fixture generator and differential reporter. Add PRL with a local read-only SQL database, then PGML with bounded transformation search.

Use the following experimental arms with the same base model, tasks and comparable inference budgets:

| Arm | Available resources |
|---|---|
| A | Ordinary natural language and native interface description |
| B | Detailed natural language, information-matched to C |
| C | Structured perspective or rule language |
| D | C plus generation method language |
| E | C plus equivalent generation method content in prose |
| F | D plus UTN resolution, native verification and residual feedback |

Compare B/C for representation, D/E for method expression, and D/F for the combined infrastructure intervention. Separate UTN and verification through additional ablations if resources permit. Record total costs, including retries and clarification. Freeze held-out fixtures before evaluation; distinguish in-context improvement from persistent parameter learning.

Hypotheses: structured language improves recovery fidelity at matched information; independent verification reduces undetected mandatory violations; explicit residuals improve subsequent repair efficiency; method-language benefits transfer to held-out schemas. Each hypothesis is weakened or rejected if its predeclared outcome fails to improve within uncertainty or if added cost outweighs the target benefit. Negative results are relay resources.

## 16. Open research questions

- Which semantic commitments can be extracted independently from ambiguous natural language without introducing evaluator bias?
- When is graph equivalence necessary, and when is bounded behavioral equivalence sufficient?
- How should continuous dynamics, stochastic outputs and partial observations be compared?
- Can residual localization itself become a transferable method LIU?
- How much verification cost is justified by the expected consequence of an error?
- How can multiple independent oracles disagree without forcing premature consensus?
- When does repeated round-trip training amplify shared errors rather than improve intelligence?

Formal grammar, distributed UTN resolution, confidence calibration, domain-specific equivalence metrics and scalable proof obligations remain open. The proposed YAML and fixture suite have not been implemented as a conformance engine. The scoring example is an illustrative finite calculation, not empirical evidence for LLM performance.

## 17. Related documents and relay invitation

- [LMSI-005 — Language-Mediated Metric and Structural Computation](../papers/LMSI-005-Language-Mediated-Metric-and-Structural-Computation.md)
- [LMSI-006 — Language Intelligence Boundaries and Residuals](../papers/LMSI-006-Language-Intelligence-Boundaries-and-Residuals.md)
- [LMSI-009 — Language Extension Intelligence Dividend](../papers/LMSI-009-Language-Extension-Intelligence-Dividend.md)
- [EX-003 — SQL Perspective Representation Lab](../examples/EX-003-SQL-Perspective-Representation-Lab.md)
- [EX-004 — SQL Perspective Generation and Transfer Lab](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md)
- [SPEC-007 — World Intelligence Language and Native Interfaces](SPEC-007-World-Intelligence-Language-and-Native-Interfaces.md)
- [SPEC-008 — Language Intelligence Evolution and Relay](SPEC-008-Language-Intelligence-Evolution-and-Relay.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

Contributors are invited to provide small reference structures, adversarial boundary fixtures, independent comparison methods, and reproducible failures. A single well-localized counterexample may be more useful than a large collection of fluent but unverified outputs.

**Language Scaling must preserve not merely the appearance of intelligence, but the intelligence that can be recovered, executed, independently verified, and responsibly evolved.**
