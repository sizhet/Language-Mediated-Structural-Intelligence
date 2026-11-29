# SPEC-008 — Language–Intelligence Evolution and Relay

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Status:** Proposed engineering specification; implementation and empirical validation pending  
**License:** Apache-2.0

> Do not only scale the learner. Scale the language it learns — and collectively verify, evolve, and relay the intelligence that grows.

## 1. Purpose and scope

A language extension may enable a model to recover a useful structure, but a successful demonstration does not by itself establish a reusable intelligence resource. The extension must survive new contexts, expose its assumptions, support independent verification, and remain revisable when counterexamples arrive. Otherwise, Language Scaling risks accumulating vocabulary and errors rather than intelligence.

This specification defines Language–Intelligence Evolution and Relay (LIER), a proposed governance and exchange protocol for the controlled growth of intelligence languages and their associated structures, methods, native interfaces, and evidence. It closes the engineering loop developed in SPEC-001 through SPEC-007 and operationalizes [LMSI-014](../papers/LMSI-014-Language-Intelligence-Co-Evolution-and-Collective-Relay.md).

LIER supports local human–LLM collaboration, multi-contributor repositories, and eventually distributed intelligence language ecologies. It does not require a new model architecture, a global ontology, autonomous parameter updates, or a particular version-control service. The initial implementation can be a local registry, a test runner, and a human-reviewed repository.

![Language–intelligence co-evolution](../figures/Fig-012-Language-Intelligence-Co-Evolution.png)

## 2. Normative conventions and principles

MUST, MUST NOT, SHOULD, and MAY express requirements, prohibitions, recommendations, and permissions within this proposed specification.

- **Inheritance before replacement:** retain validated intelligence and make changes local where possible.
- **Residual before solution:** identify the intelligence gap before proposing a language extension.
- **Spec-first:** declare intended semantic and behavioral changes before promotion.
- **Conformance before runtime:** apply the relevant execution gates of SPEC-006 to every executable candidate.
- **Explicit leftover:** preserve unknowns, failed alternatives, disagreements, and unresolved transfer conditions.
- **Universal does not mean uniform:** permit competing domain languages and organization planes.
- **Independent verification:** a generator MUST NOT establish the validity of its own proposal solely through self-assessment.
- **Collective relay:** preserve sufficient context for another contributor to recover, test, challenge, and extend the result.

Growth is not synonymous with improvement. A larger lexicon, more elaborate grammar, or higher model confidence is not sufficient evidence of an intelligence dividend.

## 3. Integration with preceding specifications

| Specification | Evolution and relay responsibility |
|---|---|
| [SPEC-001](SPEC-001-Language-Intelligence-Unit.md) | LIU identity, capability profiles, evidence and evolution envelope |
| [SPEC-002](SPEC-002-Language-to-Structure-Pattern-Interface.md) | Pattern discovery, recovery and competing interpretations |
| [SPEC-003](SPEC-003-Perspective-Representation-Language.md) | Perspective definitions, instances, execution and assessment |
| [SPEC-004](SPEC-004-Perspective-Generation-and-Method-Language.md) | Generation operators, calling paths and method revision |
| [SPEC-005](SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md) | Versioned references, type growth and name resolution |
| [SPEC-006](SPEC-006-Language-Structure-Round-Trip-and-Conformance.md) | Comparison contracts, G1–G6 gates and differential verification |
| [SPEC-007](SPEC-007-World-Intelligence-Language-and-Native-Interfaces.md) | Grounding, model selection, native interaction and feedback |

LIER MUST preserve the semantics of these interfaces. It adds governance records rather than replacing the LIU common information model. A method revision, for example, remains a method LIU; its proposed change and verification history are additional artifacts.

## 4. Evolution objects and information model

The following objects are independently addressable and MAY be stored separately. References MUST identify a namespace or resolution context and a pinned revision.

| Object | Required information |
|---|---|
| Residual record | ID, affected artifact and version, context, observed gap, evidence, status |
| Delta proposal | ID, base revision, proposed revision, operations, rationale, dependencies, impact |
| Verification plan | Profile, fixtures, oracle, mandatory checks, tolerances, resource limits |
| Verification report | Plan reference, environment, outcomes, evidence, counterexamples, limitations |
| Promotion decision | Candidate, scope, reviewer, gate outcomes, rationale, effective revision |
| Relay package | Manifest, task, artifacts, evidence, cognitive path, open residuals, next actions |
| Evolution policy | Allowed changes, review authority, compatibility, rollback, termination and budgets |

The LIU envelope retains identity, semantics, structure, method, execution, validation, and evolution. Evolution artifacts SHOULD reference these groups instead of duplicating them. Unknown, absent, and inapplicable values MUST remain distinguishable where they affect interpretation.

## 5. Residual-driven evolution loop

The canonical loop has eight logical stages:

1. **Inherit:** resolve the current language units, methods, dependencies and evidence.
2. **Localize:** identify a residual relative to a declared subject, objective, context and comparison contract.
3. **Propose:** generate candidate language, structure, method or interface changes, including a no-change alternative where meaningful.
4. **Organize:** assign provisional UTN identities, bind dependencies and declare compatibility and applicability.
5. **Execute:** perform authorized native computation or controlled interaction under the applicable pre-runtime gates.
6. **Verify:** compare with independent evidence, reference behavior and regression fixtures; retain failed candidates.
7. **Evolve:** promote only within the verified scope, or revise, reject, defer or fork the candidate.
8. **Relay:** package the result, cognitive path and unresolved questions as learning resources for subsequent contributors.

Stages MAY iterate locally. A failed verification SHOULD return to the earliest implicated stage rather than automatically redesigning the entire language. The controller MUST declare a stopping policy, such as exhausted budget, unresolved mandatory constraint, sufficient evidence, or human review required.

```text
Inherited intelligence -> Residual -> Candidate Delta -> UTN organization
         ^                                                 |
         |                                                 v
Collective Relay <- Governed promotion <- Verification <- Native execution
                         |                    |
                         +---- revise <-------+
```

## 6. Delta contract and compatibility

A Delta MUST identify its exact base revision and intended result. Supported conceptual operations include adding a unit, refining a definition, extending a type, changing an operator or method, updating an interface, attaching evidence, deprecating a unit, and proposing a mapping between competing definitions.

A Delta MUST declare its affected capability profiles and distinguish editorial, additive, behavioral, and breaking changes. Editorial changes still require review if they alter interpretation. Additive changes are not automatically compatible: a new default, alias, or type relation may change name resolution or method selection.

The impact analysis MUST identify direct dependencies and SHOULD inspect transitive dependents, including resolver behavior, calling paths, native adapters, evaluation fixtures, and published relay packages. Unknown impact MUST be recorded explicitly.

Versioning follows the local registry policy. A published revision MUST NOT be silently overwritten. A breaking semantic change requires a new distinguishable revision and migration guidance. An alias MUST NOT silently redirect a pinned historical reference to a new meaning.

Concurrent proposals based on different revisions MUST be rebased and revalidated or retained as competing branches. A textual merge is not evidence of semantic compatibility.

## 7. Illustrative exchange record

The following YAML is a proposed interchange example, not a ratified schema. It describes a correction to a SQL perspective unit whose baseline semantics were incomplete.

```yaml
id: DELTA-001
base:
  namespace: lmsi.lab
  name: Perspective.Temporal.Divergence
  version: 0.1.0
candidateVersion: 0.2.0
residualRefs: [R-BASELINE-001]
operations:
  - kind: refineDefinition
    target: semantics.applicability
    value: Compare only periods with equivalent exposure or a validated adjustment.
  - kind: addConstraint
    target: execution.constraints
    value: Missing exposure information blocks operational dispatch.
compatibility:
  class: breaking
  reason: Previously admissible comparisons may now be rejected.
  migration: Supply comparable exposure or select a separately validated method.
dependencies:
  - name: Metric.ActivityCount
    version: 0.1.0
    namespace: lmsi.lab
verification:
  profile: operational
  planRef: PLAN-BASELINE-001
  reportRef: null
  status: UNKNOWN
review:
  state: proposed
  authority: local-maintainer
rollback:
  restoreVersion: 0.1.0
  restoreDependencyManifest: true
provenance:
  source: LMSI illustrative fixture
```

The example is intentionally unverified. A missing report MUST NOT be interpreted as a successful check. Rollback restores the historical artifact for audit or authorized use; it does not make a known-defective revision eligible for unrestricted execution.

## 8. Lifecycle, promotion and rollback

| State | Meaning | Permitted next states |
|---|---|---|
| Proposed | Candidate recorded, not trusted | Under review, rejected, deferred |
| Under review | Impact and verification plan examined | Testing, proposed, rejected, deferred |
| Testing | Applicable gates and fixtures evaluated | Accepted, proposed, rejected, deferred |
| Accepted | Approved for a declared profile and scope | Published, under review |
| Published | Immutable revision available for scoped use | Deprecated, withdrawn |
| Deprecated | Retained with migration guidance | Withdrawn |
| Withdrawn | No longer eligible for new operational use | Historical access only |
| Rejected / deferred | Failed or unresolved proposal retained | New proposal referencing prior evidence |

Publication and execution authorization are separate. A semantic-only unit MAY be published without operational conformance if the scope is explicit. A mandatory FAIL or UNKNOWN MUST block promotion for the affected profile. A failed candidate MAY be shared as research evidence without being published as a trusted operational unit.

Rollback MUST restore a known revision and dependency manifest, recheck current authorization and applicability, and preserve the failed revision's evidence. Physical actions and external side effects cannot generally be undone by repository rollback; SPEC-007 governs their separate recovery policies.

## 9. Conformance and evidence governance

LIER inherits SPEC-006 gate semantics: G1 identity/schema, G2 semantic and binding constraints, G3 native interface and authorization, G4 operational invariants, G5 independent comparison, and G6 residual completeness and relay eligibility.

Each applicable check MUST report PASS, FAIL, UNKNOWN or NOT_APPLICABLE with justification for the latter. A high aggregate score MUST NOT conceal a failed mandatory check. A blocked execution MUST leave unperformed checks UNKNOWN. Promotion requires the declared profile, independent review or verification, and a recorded decision.

Evidence SHOULD be tagged with its provenance, acquisition method, scope, reproducibility and limitations. The research program distinguishes proposals (E0), observations (E1), structural analysis (E2), controlled experiments (E3), independent replication (E4), and cross-domain validation (E5). These labels describe evidence categories, not calibrated probabilities or automatic promotion thresholds. An E5 result in one domain does not establish correctness in another.

The verifier SHOULD use an independently specified oracle, reference implementation, human assessment rubric, or grounded observation. Reusing the same LLM to generate and judge a proposal without independent evidence is insufficient for operational promotion.

## 10. Method learning and recursive evolution

A successful Delta may reveal a reusable correction method. For example, a baseline mismatch can motivate a method that generates admissible comparison baselines, tests exposure compatibility, and retains disagreements as residuals. This method can be represented as a PGML unit under SPEC-004 and registered through SPEC-005.

The controller MUST distinguish a successful correction instance from a validated general method. Generalization requires new fixtures, explicit transfer conditions and held-out tests. A method that revises other methods is itself a candidate LIU with its own version, calling path, evidence and limits.

Recursive evolution MUST have bounded depth, candidate count, time or cost, and an external acceptance gate. A meta-method MUST NOT relax its own mandatory checks or expand its own permissions. Changes to evaluation policy require separate review and comparison against the prior policy.

The system SHOULD retain negative examples and failed calling paths, not merely successful outputs. These records can reduce repeated search and provide counterexamples for future method learning. They MUST NOT be presented as successful training demonstrations without appropriate labels.

## 11. Collective Relay package

A minimal relay package SHOULD contain:

| Component | Content |
|---|---|
| Manifest | Package ID, version, authorship, license, dependency versions and artifact digests |
| Problem | Original task, subject, objective, context and constraints |
| Intelligence artifacts | LIUs, patterns, perspectives, methods, mappings and native interfaces |
| Change history | Base revision, proposed and accepted Deltas, rejected alternatives |
| Verification | Plans, fixtures, oracle, environment, reports and counterexamples |
| Cognitive path | Starting understanding, explanatory gap, examples, transition and abstraction |
| Open residuals | Unresolved issues, competing hypotheses, scope and suggested next tests |
| Reproduction guide | Commands or manual steps, expected outcomes, resource requirements |

A package MUST distinguish executable artifacts from explanatory text and untrusted external contributions. Imported content MUST NOT grant execution authority. Sensitive data, credentials, restricted datasets and unauthorized third-party material MUST NOT be included in public packages. Where evidence cannot be shared, the limitation and an admissible synthetic fixture SHOULD be documented.

A recipient MAY reproduce, challenge, fork or extend a package. The recipient SHOULD report reproduction status separately from agreement with the original interpretation. An unsuccessful replication is a valuable relay, not a reason to erase the original record.

## 12. Cognitive Path Relay contract

The objective is to transmit the transition that produced an insight, not merely its final terminology. A cognitive path is an external explanatory artifact, not a claim to reproduce a model's hidden internal reasoning.

| Principle | Required design question |
|---|---|
| Continuity Before Novelty | What does the recipient already understand? |
| Residual Before Solution | What explanatory or operational gap motivates the change? |
| Example Before Abstraction | Which concrete fixture exposes the gap? |
| Cognitive Transition Before Terminology | Can the recipient reconstruct the idea before learning its name? |
| Invitation Before Closure | Which test, counterexample or extension can the recipient attempt? |

A cognitive relay SHOULD record the starting explanation, observed discrepancy, competing interpretations, minimal example, proposed abstraction, verification boundary and open question. It MAY include an AI-assisted guide, but the durable package MUST remain usable without access to a particular assistant session. Any assistant-generated explanation remains subject to the same evidence boundaries.

## 13. Worked fixture: baseline correction and transfer

Consider a fictional activity-count perspective comparing two observation periods. The original method labels a decline whenever current count is less than previous count. The intended question is whether activity intensity has declined, not merely whether the total count changed.

| Fixture | Previous count / days | Current count / days | Raw-count result | Rate-based result |
|---|---|---|---|---|
| A | 100 / 10 | 80 / 8 | Decline | Equal |
| B | 100 / 10 | 72 / 8 | Decline | Decline |
| C | 100 / 10 | 96 / 8 | Decline | Increase |
| D | 100 / 10 | 80 / unknown | Decline | UNKNOWN |

The candidate method compares count per observed day, subject to positive known exposure and a declared assumption that exposure-normalized rates are meaningful. A missing or zero exposure MUST block rate computation. Normalization does not establish seasonal comparability or causal significance; those remain residuals.

The relay records the original count method, the counterexamples A and C, the corrected method, D as a blocked case, and a proposed generation method that tests alternative admissible baselines. Transfer to machine-event monitoring is provisional because operating load, sampling coverage and event definitions may differ.

The fixture is synthetic. It demonstrates a local semantic correction, not evidence that an LLM learned a general method. The expected results can be reproduced using exact rational arithmetic.

## 14. Conformance test suite

The following tests are proposed acceptance fixtures, not reported implementation results.

| ID | Test | Expected outcome |
|---|---|---|
| T01 | Missing base revision | Reject Delta |
| T02 | Pinned reference silently redirected | Reject resolution |
| T03 | Stale concurrent proposal | Rebase and retest or retain branch |
| T04 | Semantic-only unit requests execution | Block dispatch |
| T05 | Mandatory pre-runtime check UNKNOWN | Block dispatch |
| T06 | High aggregate score with mandatory FAIL | Reject scoped promotion |
| T07 | Generator supplies only self-approval | Insufficient operational evidence |
| T08 | Breaking change without migration guidance | Block publication |
| T09 | Rollback without dependency manifest | Block rollback approval |
| T10 | Rejected candidate included as labeled evidence | Permit research relay |
| T11 | Unlabeled failed example presented as success | Reject package |
| T12 | Missing exposure in fixture D | UNKNOWN; no rate execution |
| T13 | Recursive method exceeds budget | Stop and record residual |
| T14 | Meta-method attempts to weaken its own gate | Reject policy change |
| T15 | Imported package requests unauthorized native action | Block action |
| T16 | Relay lacks reproducible evidence for operational claim | Mark claim unverified; block operational promotion |
| T17 | Independent reproduction disagrees | Retain both reports; reopen residual |
| T18 | Cognitive relay omits unresolved assumptions | Request completion or label limitation |

## 15. Bottom-up MVP and experimental design

Phase 1 implements a local immutable registry, Delta records, a fixture runner and human review. Phase 2 adds UTN resolution, dependency checks, PGML method proposals and regression testing. Phase 3 adds relay export/import and independent reproduction. Phase 4 extends the same protocol to WIL and controlled simulation. Real-world interaction is not required for the first MVP.

A controlled study SHOULD compare the following conditions using the same base model, tasks and evaluation budget where feasible:

| Group | Available resources |
|---|---|
| A | Ordinary natural language and task tools |
| B | Information-matched natural-language definitions and methods |
| C | Structured LIUs and generation language with the same content |
| D | C plus UTN resolution and native verification |
| E | D plus governed Delta history and counterexamples |
| F | E plus cognitive path and independent relay package |

B versus C estimates the contribution of representation format; C versus D estimates a bundled infrastructure contribution requiring further ablation; D versus E examines accumulated corrections; E versus F examines the added relay context. Where information differs, the comparison MUST NOT be described as a pure language-format effect. Match information in an additional prose relay control and separately ablate UTN, verification and cognitive path.

Use held-out tasks and contributors, fixed evaluation contracts, repeated trials, and versioned model identifiers. Record accuracy, mandatory conformance, transfer success, recurrence of known errors, new residual discovery, reproduction time, token and compute cost, review labor, and maintenance cost. Report negative LEID and uncertainty as well as gains. Distinguish inference-time resource use from persistent model learning.

The central hypothesis is that verified language evolution and relay can improve cumulative task performance or reduce lifecycle cost relative to matched static resources. Repeated errors, declining transfer, higher cost without benefit, or failure of independent reproduction count against this hypothesis.

## 16. Open research questions

- How should a registry prioritize residuals by decision value, uncertainty and expected resolution cost?
- When should competing types or methods coexist rather than converge?
- How can semantic compatibility be assessed across different organizational planes?
- Which evidence is sufficient for method transfer, and how should confidence be calibrated?
- Can cognitive path relay improve independent discovery beyond an information-matched explanation?
- How can distributed contributors prevent correlated errors, benchmark contamination and self-reinforcing language drift?
- When is a language extension worth maintaining, and when should it be deprecated or replaced?
- Which verified world interaction traces can become useful language resources without losing essential grounding?

These questions remain explicit research openings. The protocol does not establish that cumulative intelligence growth is inevitable.

## 17. Related documents and relay invitation

- [LMSI-009 — Language Extension Intelligence Dividend](../papers/LMSI-009-Language-Extension-Intelligence-Dividend.md)
- [LMSI-010 — UTN-Based Growing Intelligence Languages](../papers/LMSI-010-UTN-Based-Growing-Intelligence-Languages.md)
- [LMSI-014 — Language–Intelligence Co-Evolution and Collective Relay](../papers/LMSI-014-Language-Intelligence-Co-Evolution-and-Collective-Relay.md)
- [EX-008 — Language–Intelligence Co-Evolution Lab](../examples/EX-008-Language-Intelligence-Co-Evolution-Lab.md)
- [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Relay Invitation](../RELAY-INVITATION.md)

A contributor can begin with one residual, one candidate Delta, one independent test and one reproducible relay package. A failed proposal with a useful counterexample is a legitimate contribution. The long-term objective is not to enforce one intelligence language, but to enable an ecology of languages, methods and native structures that can learn from one another under explicit verification boundaries.

**Language Scaling becomes cumulative only to the extent that its intelligence gains can be recovered, verified, evolved, and relayed.**
