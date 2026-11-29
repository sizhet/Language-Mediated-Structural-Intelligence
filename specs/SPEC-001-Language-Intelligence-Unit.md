# SPEC-001 — Language Intelligence Unit

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Status:** Proposed research specification; not a ratified interoperability standard  
**License:** Apache-2.0

> Do not only scale the learner. Scale the language it learns.

## 1. Purpose and scope

A conventional word can name a concept without specifying how to recover its structure, execute its operations, generate related concepts, or verify its application. Language Scaling proposes that these additional capabilities can become deliberately engineered language resources.

A Language Intelligence Unit (LIU) is a versioned, addressable semantic resource that expresses an identifiable fragment of intelligence for interpretation, learning, composition, or controlled execution. An LIU may be as small as a defined comparison operator or as extensive as a perspective-generation method. Its intelligence is not established by its name or schema alone: its claims and operational capabilities require evidence appropriate to their scope.

This specification defines a common envelope, capability profiles, lifecycle rules, and conformance requirements. It does not prescribe a universal grammar, tokenizer, storage engine, or model architecture. Domain languages may retain their native syntax.

## 2. Design principles

- **Continuity before novelty:** preserve natural-language explanations and existing domain knowledge.
- **Universal does not mean uniform:** shared interfaces need not imply a single ontology or representation.
- **Granularity flexibility:** permit atomic, composite, and recursively defined units.
- **Spec-first:** declare semantics and constraints before implementation.
- **Conformance before runtime:** validate the applicable execution contract before dispatch.
- **Explicit leftover:** retain unresolved meanings, unsupported operations, and contradictory evidence.
- **Native computation:** distinguish linguistic interpretation from execution in an appropriate computational space.
- **Collective relay:** preserve provenance, evidence, dependencies, and revision history.

## 3. Terminology and normative language

MUST, MUST NOT, SHOULD, and MAY indicate requirements, prohibitions, recommendations, and permissions within this proposed specification.

| Term | Meaning |
|---|---|
| LIU | Language Intelligence Unit |
| UTN | Universal Type and Name; proposed organization and resolution infrastructure |
| IRL | Intelligence Representation Language |
| IGL | Intelligence Generation Language |
| Native interface | Contract with a domain computation or interaction engine |
| Residual | Explicit unresolved difference between intended and supported intelligence |
| Conformance | Satisfaction of declared structural or behavioral requirements |
| LEID | Language Extension Intelligence Dividend |

A conforming record is not necessarily a correct theory, a successful method, or a safe executable operation. Those judgments require separate evidence.

## 4. Unit families and granularity

| Family | Example | Primary contribution |
|---|---|---|
| Object | Customer | Entity semantics |
| Metric | PurchaseInterval | Measurement semantics |
| Relation | DependsOn | Structural linkage |
| Operator | CompareBaseline | Transformation |
| Rule | EvidenceThreshold | Conditional inference |
| Perspective | TemporalDivergence | Subject-oriented selection |
| Method | GenerateDivergencePerspectives | Controlled generation |
| Meta-method | ReviseGenerationStrategy | Method generation or revision |
| Evaluation | EvidenceSufficiency | Assessment |
| Evolution | RefineType | Versioned structural change |

Families are extensible and non-exclusive. A unit MAY have several type memberships with explicit context. Composite units SHOULD reference reusable components rather than duplicate their definitions. Recursive definitions MUST declare termination or bounded evaluation conditions before execution.

## 5. Common information model

The canonical conceptual envelope contains seven groups. Field names below are proposed interchange names, not a mandatory serialization grammar.

| Group | Fields | Responsibility |
|---|---|---|
| Identity | name, type, version | Stable identification and revision |
| Semantics | purpose, definition, context, applicability | Meaning and boundary |
| Structure | inputs, relations, operators, outputs | Recoverable structure |
| Method | callingPath, generationMethods, transferMethods | Procedural intelligence |
| Execution | nativeInterfaces, constraints | Controlled realization |
| Validation | evidence, confidence, conformance, residuals | Evidence and unresolved differences |
| Evolution | provenance, deltaHistory, relayInterfaces | Governed growth |

Every record MUST provide identity.name, identity.type, identity.version, semantics.definition, evolution.provenance, and validation.residuals. An empty residual array means no residual has been recorded, not that none exists. A record MUST distinguish absent, unknown, and inapplicable information when the distinction affects interpretation or execution.

Identity.type MAY initially be a local type reference. Global UTN resolution is not a prerequisite for a local MVP. References MUST identify their namespace or resolution context and MUST NOT silently resolve to a different semantic revision.

## 6. Capability profiles

Profiles describe declared interfaces rather than intelligence rankings. A unit MAY implement several profiles.

| Profile | Additional requirements |
|---|---|
| Semantic | Definition, context where ambiguous, provenance |
| Structural | Typed inputs and outputs, relevant relations and constraints |
| Operational | Structural profile, operation semantics, native interface, preconditions, postconditions, tests |
| Generative | Structural profile, candidate generation method, evaluation and stopping policy |
| Evolutionary | Revision policy, delta representation, evidence gate, compatibility and rollback policy |

An operational unit MUST NOT be dispatched solely because its record parses. A generative unit MUST distinguish proposed candidates from accepted results. An evolutionary unit MUST NOT promote its own output without the declared acceptance process.

## 7. Minimal and composite examples

The following YAML is illustrative; a parser and formal schema are future implementation work.

```yaml
identity:
  name: Metric.PurchaseInterval
  type: Metric
  version: 0.1.0
semantics:
  definition: Elapsed time between consecutive qualifying purchases.
  context: Retail transaction analysis
  applicability: Customers with at least two qualifying purchases
validation:
  residuals:
    - id: R-001
      description: Treatment of returns and duplicate transactions is unspecified.
      status: open
evolution:
  provenance:
    source: LMSI illustrative example
```

This semantic unit is useful for discussion but does not yet authorize numerical execution. A composite perspective unit can reference a more mature revision of this metric and additional operations:

```yaml
identity:
  name: Perspective.Temporal.Divergence
  type: Perspective
  version: 0.1.0
semantics:
  definition: Compare recent behavior against a declared historical baseline.
  purpose: Identify candidates for investigation.
  context: Retail customer analysis
  applicability: Comparable observation windows and sufficient records
structure:
  inputs:
    - {name: recentRate, type: Decimal, unit: purchases_per_day}
    - {name: baselineRate, type: Decimal, unit: purchases_per_day}
  operators:
    - {ref: Operator.SignedDifference, version: 0.1.0}
  outputs:
    - {name: delta, type: Decimal, unit: purchases_per_day}
execution:
  nativeInterfaces:
    - {engine: SQL, operation: signed_difference, status: proposed}
  constraints:
    - Both rates must be nonnegative and use identical units.
    - Missing rates must not be replaced silently by zero.
validation:
  conformance: untested
  residuals:
    - id: R-002
      description: Seasonality and causal interpretation remain unresolved.
      status: open
evolution:
  provenance:
    source: LMSI illustrative example
```

For recentRate = 0.1 and baselineRate = 0.2, the expected signed difference is -0.1 purchases/day. This is a hand-derived fixture, not a measured experiment. A negative difference is evidence of decline under the specified comparison, not proof of churn or its cause. The proposed native interface is not yet dispatchable.

## 8. Identity, type, and name resolution

Resolution SHOULD return a candidate set, not force an exact match when evidence is weak. Each candidate SHOULD carry a version, context, provenance, compatibility status, and explanation of the match.

The resolution procedure is: identify the namespace and requested capability; retrieve candidates; check version and type compatibility; assess semantic applicability; select a justified candidate or return ambiguity; record unresolved alternatives. Exact string equality MUST NOT substitute for semantic compatibility. Approximate matches MAY support exploration but MUST NOT authorize an incompatible native operation.

Type growth MAY introduce provisional types, competing definitions, aliases, and cross-domain mappings. The OTHERS category preserves material that does not fit current types. Type consolidation MUST preserve relevant differences and historical references. Detailed resolution rules are delegated to [SPEC-005](SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md).

## 9. Composition and calling paths

Composition requires compatible input/output semantics, units, context, constraints, and capability profiles. A composite method SHOULD represent its calling path as a graph with node references, guarded edges, failure branches, and stopping conditions.

For example, a temporal-divergence generation method may select an object, propose a baseline, select comparable windows, call a difference operator, evaluate evidence sufficiency, and retain a candidate perspective or record a residual. Alternative baselines remain explicit candidates rather than being overwritten by the first successful branch.

Composition MUST NOT infer global correctness from local conformance alone. Cross-unit invariants, state effects, and interactions require separate checks. Cycles MUST have an execution budget or termination contract. Unresolved dependencies MUST prevent operational dispatch while remaining available for research.

## 10. Native execution contract

An operational interface MUST declare the engine and operation identity, input/output schema, units, preconditions, postconditions, failure semantics, and permitted state effects. Where relevant it MUST declare permissions, time and resource limits, and rollback or compensation behavior.

The execution sequence is:

1. Resolve the unit and pin its revision.
2. Check the requested capability and dependency closure.
3. Validate inputs, context, permissions, and constraints.
4. Dispatch only to an authorized compatible native interface.
5. Check outputs and postconditions; capture evidence and failures.
6. Return results with provenance and residuals.

LLM-generated arguments are proposals until validated. An LLM explanation of an operation is not evidence that the operation was executed. External state changes require explicit authorization under the host application's policy. Failed or partial execution MUST be reported as such.

## 11. Evidence, confidence, and residuals

Evidence records SHOULD identify the claim, source, test conditions, observed result, evaluator, and applicable revision. Confidence MUST identify what is being assessed: semantic interpretation, name resolution, applicability, execution correctness, or another defined claim. A numeric score without a declared interpretation MUST NOT be treated as a calibrated probability.

The proposed research evidence ladder is E0 proposal, E1 observation, E2 structural analysis, E3 controlled experiment, E4 independent replication, and E5 cross-domain validation. Higher labels do not automatically establish correctness outside the tested scope.

A residual record SHOULD include an identifier, affected unit and revision, expected and observed behavior where available, category, impact, status, evidence references, and candidate next actions. Residuals may concern representation, recovery, perspective, granularity, operation, dynamics, grounding, conformance, verification, or evolution. A residual MUST NOT be marked resolved merely because an explanation was generated.

## 12. Lifecycle and governed evolution

The proposed lifecycle is draft → candidate → reviewed → validated-for-scope → deprecated or superseded. Rejection and quarantine are available from any applicable state. Validation applies to a particular capability and scope, not to every conceivable use of a unit.

A revision SHOULD record its parent, changed fields, rationale, evidence, compatibility implications, and unresolved differences. Semantic changes require a new version; incompatible changes require explicit migration or coexistence. Published historical versions SHOULD remain resolvable. Rollback restores a known version but does not undo external side effects automatically.

LLMs MAY propose definitions, mappings, methods, and deltas. Acceptance requires the relevant independent checks or accountable review. Failed candidates remain useful learning resources when their failure conditions and provenance are preserved.

## 13. Conformance test suite

| Test | Fixture or action | Expected outcome |
|---|---|---|
| T01 | Missing identity.version | Reject record |
| T02 | Minimal semantic example in section 7 | Accept semantic profile only |
| T03 | Request execution of proposed SQL interface | Block dispatch |
| T04 | Two equally plausible incompatible type matches | Return ambiguity |
| T05 | Compose purchases/day with purchases/month without conversion | Reject composition |
| T06 | Missing baseline rate | Return missing-input failure, not zero |
| T07 | Valid signed-difference fixture | Expected -0.1, subject to implementation test |
| T08 | Recursive calling path without bound | Block operational dispatch |
| T09 | Generated candidate without acceptance evidence | Retain candidate status |
| T10 | Incompatible revision under old pinned reference | Preserve old resolution or report unavailable |
| T11 | Attempt to close residual using explanation alone | Reject closure |
| T12 | Native execution failure after partial state change | Report partial failure and compensation status |

These are proposed acceptance tests. None has been executed against an implementation in this release.

## 14. MVP implementation path

Begin with a small local lexicon for SQL perspectives: one object, two metrics, two operators, one perspective, one generation method, and one evaluation unit. Store versioned YAML or JSON records. Implement a schema validator, deterministic local resolver, typed composition checker, read-only SQL adapter, and evidence log. Keep LLM generation outside the trusted execution boundary.

Compare ordinary natural-language instructions, information-matched detailed prose, and LIU-based representation under the same model and task conditions. Add method-language and UTN-resolution treatments separately to isolate their contributions. Measure structural recovery, valid execution, held-out transfer, ambiguity rate, token and maintenance costs, and residual discovery. Report negative dividends as well as improvements.

A successful local MVP does not establish universal interoperability. Expand only after identifying which interfaces transfer across domains and which require local extensions.

## 15. Open research questions

- What is the smallest useful intelligence unit for a given learner and task?
- When does explicit structure improve learning rather than add cognitive or token overhead?
- How should competing type systems coexist without losing addressability?
- Which calling-path abstractions transfer across native computational spaces?
- How can confidence and evidence be compared without conflating different claims?
- When should an LIU remain an external resource rather than enter model training?
- Can independently developed language units compose reliably under bounded integration cost?

These questions are deliberate research openings, not omitted implementation promises.

## 16. Related repository interfaces

- [LMSI-007 — Intelligence-Oriented Language Engineering](../papers/LMSI-007-Intelligence-Oriented-Language-Engineering.md)
- [LMSI-008 — Intelligence Representation and Generation Languages](../papers/LMSI-008-Intelligence-Representation-and-Generation-Languages.md)
- [LMSI-010 — UTN-Based Growing Intelligence Languages](../papers/LMSI-010-UTN-Based-Growing-Intelligence-Languages.md)
- [SPEC-002 — Language-to-Structure Pattern Interface](SPEC-002-Language-to-Structure-Pattern-Interface.md)
- [SPEC-003 — Perspective Representation Language](SPEC-003-Perspective-Representation-Language.md)
- [SPEC-004 — Perspective Generation and Method Language](SPEC-004-Perspective-Generation-and-Method-Language.md)
- [SPEC-006 — Language-Structure Round Trip and Conformance](SPEC-006-Language-Structure-Round-Trip-and-Conformance.md)
- [SPEC-008 — Language Intelligence Evolution and Relay](SPEC-008-Language-Intelligence-Evolution-and-Relay.md)
- [EX-006 — UTN Intelligence Lexicon and Method Calling Lab](../examples/EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md)

![UTN-based growing intelligence lexicon](../figures/Fig-008-UTN-Based-Growing-Intelligence-Lexicon.png)

## 17. Closing specification statement

The LIU is intended to make intelligence expressible, recoverable, addressable, composable, and, where justified, executable and evolvable. It is not a requirement to encode every aspect of intelligence into a rigid record. Its value must be demonstrated through the intelligence that learners can recover and generate, the operations that native engines can verify, and the residuals that collective research can continue to resolve.

Language Scaling begins with better learning resources, not merely more elaborate syntax.
