# SPEC-007 — World Intelligence Language and Native Interfaces

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Status:** Proposed engineering specification; implementation and empirical validation pending  
**License:** Apache-2.0

> The objective is not to make language replace the world, but to make inherited intelligence help us learn the world more effectively.

## 1. Purpose and scope

An LLM can explain why a cup may slip during manipulation, propose a geometric representation, and suggest an experiment. None of these capabilities establishes the cup's actual pose, the current friction coefficient, or the safety of a proposed movement. Conversely, a native simulator can predict trajectories without knowing which prediction matters to the subject or how to discover a better modeling method.

World Intelligence Language (WIL) is a proposed family of intelligence languages connecting inherited linguistic intelligence to explicit world structures, model-selection methods, native computation, observation, and controlled interaction. Its purpose is to make world intelligence available for learning, calling, verification, and evolution without requiring all world intelligence to be represented or executed in language.

This specification operationalizes [LMSI-012](../papers/LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md) and [LMSI-013](../papers/LMSI-013-Selective-World-Modeling-and-World-Model-Ecology.md). It inherits the LIU envelope from [SPEC-001](SPEC-001-Language-Intelligence-Unit.md), pattern recovery from [SPEC-002](SPEC-002-Language-to-Structure-Pattern-Interface.md), perspective and generation contracts from SPEC-003/004, UTN resolution from SPEC-005, and conformance from SPEC-006. It does not prescribe a simulator, robotics middleware, learned model architecture, or universal physical ontology.

![Selective world modeling and model ecology](../figures/Fig-011-Selective-World-Modeling-and-Model-Ecology.png)

## 2. Normative conventions and design principles

MUST, MUST NOT, SHOULD, and MAY express requirements, prohibitions, recommendations, and permissions within this proposed specification.

- **Inheritance before replacement:** reuse relevant language intelligence as candidate knowledge, not as ground truth.
- **Subject-driven selectivity:** model the properties required by a declared objective and decision horizon.
- **Universal does not mean uniform:** preserve heterogeneous model representations and native engines.
- **Conformance before runtime:** validate bindings, units, constraints, permissions, and execution limits before dispatch.
- **Explicit leftover:** preserve unknown state, competing hypotheses, unsupported transitions, and unverified assumptions.
- **Grounding before assertion:** distinguish observations, predictions, estimates, and linguistic proposals.
- **Collective relay:** preserve evidence, failed methods, counterexamples, and versioned changes.

A valid language record is not necessarily a valid model of reality. A valid simulation is not authorization to act in reality.

## 3. World intelligence language families

| Family | Primary content | Illustrative native interface |
|---|---|---|
| World Entity | Identity, properties, part relations | Entity registry |
| Spatial Structure | Geometry, pose, frames, topology | Geometry engine |
| State–Delta | State, transitions, time, invariants | State store or transition engine |
| Action–Feedback | Action contracts and observed outcomes | Simulator or controlled adapter |
| Causal Structure | Hypotheses, interventions, dependencies | Causal analysis engine |
| Physical Constraint | Bounds, conservation, feasibility | Constraint solver |
| Perspective | Subject, objective, resolution, value | Model selection or projection |
| World Learning Method | Experiment, calibration, model generation | Experiment controller |
| Residual | Missing evidence, mismatch, uncertainty | Evidence and residual registry |

Families are extensible and non-exclusive. A physical constraint may also be a Rule LIU. A model-selection method may be a Method or Meta-method LIU. The same world entity MAY have multiple subject-specific representations without forcing their semantic equivalence.

## 4. Common information model

WIL records MUST preserve the seven LIU groups and minimum required fields of SPEC-001. The following additions are conceptual interchange fields, not a finalized grammar.

| Group | WIL additions |
|---|---|
| Identity | entityRef, modelRef, namespace |
| Semantics | subject, objective, perspective, decisionHorizon, validityRegion |
| Structure | stateSchema, units, referenceFrames, transitionRelations, observationSchema |
| Method | modelSelection, calibration, experimentPlan, refinementMethod |
| Execution | nativeInterfaces, mode, resourceBudget, permissions, stopConditions |
| Validation | observationRefs, predictionRefs, uncertainty, conformance, residuals |
| Evolution | provenance, modelRevision, deltaHistory, relayInterfaces |

Required additions depend on capability. A descriptive entity need not expose an action interface. A predictive model MUST declare inputs, outputs, horizon, assumptions, and validity region. An actionable model MUST additionally declare authorization, preconditions, postconditions, execution limits, and feedback requirements. Missing information MUST NOT silently acquire default physical meaning.

## 5. World state, observation, and grounding

A state assertion MUST identify its entity, property, value or unknown status, units where applicable, reference frame where applicable, time or validity interval, source, and epistemic status. The following statuses are distinct: observed, estimated, predicted, assumed, proposed, unknown. An observed value can still be erroneous; observation provenance does not eliminate uncertainty.

An observation record SHOULD retain sensor or dataset identity, acquisition time, calibration reference, quality flags, and uncertainty representation. A derived estimate MUST reference its observations and estimation method. Predictions MUST identify the model revision and initial-state snapshot. LLM-generated statements MUST remain proposals unless supported by appropriate evidence.

State synchronization MUST reject or explicitly reconcile stale snapshots, incompatible frames, conflicting entity identities, and missing unit conversions. A transition Delta MUST declare its base state, affected properties, expected result, and whether reversal is possible. Physical actions MUST NOT be treated as reversible merely because their digital descriptions can be rolled back.

## 6. Selective world-model request

A request MUST declare the subject, objective, entity or environment scope, decision horizon, required evidence, acceptance criteria, and resource limits. A request SHOULD identify the preferred perspective and resolution but MAY delegate their selection to a method.

The model selector MUST distinguish required constraints from preferences. It SHOULD compare candidates by applicability, expected decision value, evidence sufficiency, uncertainty, computational cost, and integration cost. Scores MAY guide selection but MUST NOT override hard constraints. If no candidate satisfies mandatory conditions, the selector MUST return an unresolved result, request evidence, or propose a bounded refinement rather than claim sufficiency.

Model selection itself is a learnable LIU. Its calling path, successful choices, rejected alternatives, and failure cases SHOULD be retained as generation-language resources.

## 7. Model contract and ecology

Each callable model MUST expose a versioned contract containing its state and action schemas, supported operations, assumptions, validity region, prediction horizon, uncertainty representation, resource requirements, and evidence references. A model registry SHOULD distinguish geometric, relational, physical, causal, agent, and control models without requiring a single taxonomy.

A composition MUST specify how outputs become inputs, including identity mapping, units, coordinate transformations, temporal alignment, and uncertainty propagation. Conflicting model outputs MUST remain visible until reconciled by an explicit method. A high-confidence prediction from one model MUST NOT automatically invalidate another model operating at a different resolution or under different assumptions.

The ecology MAY contain a unified learned model alongside specialized engines. Its comparative advantage is an empirical question. Granularity Relay permits local refinement when a coarse model leaves a decision-critical residual; refinement MUST preserve the parent model's applicable commitments or record the differences.

## 8. Native interface contract

A native adapter MUST declare the following before execution:

| Contract field | Requirement |
|---|---|
| interfaceRef | Resolved engine and version |
| operation | Supported operation and typed inputs/outputs |
| mode | Read-only, simulation, or authorized interaction |
| stateRef | Versioned initial state and freshness requirements |
| constraints | Domain invariants, bounds, permissions |
| budget | Time, computation, action count or other limits |
| stopConditions | Failure, timeout, constraint violation, uncertainty limit |
| feedback | Result schema, observations, diagnostics, evidence |

The adapter MUST reject unsupported operations, invalid bindings, or missing mandatory constraints. Simulation and physical interaction MUST use distinguishable modes and result provenance. A simulator MUST NOT be presented as a sensor. A language model MUST NOT be treated as an actuator or sole verifier.

A response SHOULD distinguish completed, rejected, failed, timed-out, and unresolved outcomes. A timeout or missing observation MUST NOT be interpreted as successful execution. Retrying an operation with external effects requires explicit idempotency or a fresh state check.

## 9. Action and feedback governance

The proposed lifecycle is:

```text
Propose → Resolve → Bind → Check → Simulate (when applicable)
        → Authorize → Execute → Observe → Verify → Relay
```

Authorization is required for physical or externally consequential actions; a simulation-only request MUST NOT escalate into physical execution. Execution MUST be bounded by the approved action envelope. A native controller, rather than an unconstrained language-generation loop, SHOULD enforce real-time limits and emergency stopping where relevant.

Post-execution feedback MUST identify the action actually performed, resulting observations, timestamps, deviations, and termination status. Predicted and observed state MUST be stored separately. If feedback is unavailable, the result remains unverified. Safety-critical deployments require domain-specific assurance beyond this research specification.

## 10. Illustrative WIL record

The following YAML is a proposed local interchange example. It represents a deliberately simplified one-dimensional simulation, not a physical robot control program.

```yaml
identity:
  name: demo.world.CupTranslation
  type: WorldModel
  version: 0.1.0
semantics:
  definition: Bounded one-dimensional cup translation model
  subject: SimulatedRobot
  objective: ReachTrayWithoutCrossingBoundary
  perspective: SafeTranslation
  decisionHorizon: OneStep
  validityRegion: IdealizedDiscreteSimulation
structure:
  inputs: [position_cm, displacement_cm]
  operators: [Add, CheckClosedInterval]
  outputs: [next_position_cm, feasible]
  stateSchema: {position_cm: number}
  units: {position_cm: cm, displacement_cm: cm}
  referenceFrames: [TrackOrigin]
method:
  callingPath: [ResolveState, Predict, CheckBounds, CompareFeedback]
execution:
  nativeInterfaces: [demo.sim.Translation@0.1.0]
  mode: simulation
  constraints:
    positionInterval_cm: [0, 10]
    maxAbsDisplacement_cm: 3
  resourceBudget: {maxActions: 1}
  stopConditions: [InvalidState, OutOfBounds, BudgetExceeded]
validation:
  evidence: []
  confidence: unknown
  conformance: pending
  residuals: [FrictionNotModeled, PhysicalGroundingUnavailable]
evolution:
  provenance: LMSI-SPEC-007 illustrative fixture
  deltaHistory: []
  relayInterfaces: [ModelResidual, MethodRevision]
```

The example's native contract accepts a finite position x and displacement d only when 0 ≤ x ≤ 10, |d| ≤ 3, and 0 ≤ x+d ≤ 10. A rejected operation leaves the simulated state unchanged. The model has no claim about grasping, friction, collision geometry, or actual robot safety.

## 11. Worked native fixture and residual localization

| Initial x (cm) | Proposed d (cm) | Expected outcome | Final x (cm) |
|---:|---:|---|---:|
| 4 | 3 | Accepted | 7 |
| 7 | 3 | Accepted, boundary included | 10 |
| 8 | 3 | Rejected, position bound | 8 |
| 4 | 4 | Rejected, action bound | 4 |
| 1 | -2 | Rejected, position bound | 1 |
| 0 | 0 | Accepted | 0 |

These are analytical expected results. A candidate model using a strict upper bound would incorrectly reject the second case. A candidate checking only displacement would incorrectly accept the third and fifth cases. Both differences are localizable operational residuals, not merely linguistic differences.

Suppose a simulated feedback adapter reports 6.8 cm after a predicted move from 4 to 7 cm. With a declared absolute tolerance of 0.1 cm, the 0.2 cm discrepancy fails the comparison. The system MUST preserve the prediction and feedback separately and investigate measurement error, transition-model error, or state mismatch. It MUST NOT infer friction as the unique cause from this discrepancy alone.

## 12. World-model selection and generation method

A model-generation LIU SHOULD expose a constrained calling path:

1. Recover the subject's objective and decision-critical constraints.
2. Resolve relevant entities, available observations, and candidate models through UTN.
3. Select a coarse model whose declared validity covers the request.
4. Identify missing properties and estimate the value of additional evidence.
5. Propose bounded refinements or competing models.
6. Evaluate candidates using independent fixtures and resource budgets.
7. Retain accepted models and explicit rejected or unresolved alternatives.

The method MAY use PGML operators such as granularity change, object change, evidence expansion, and counter-perspective generation. A model refinement MUST NOT be promoted merely because it increases detail. It should improve a declared prediction, decision, or verification objective sufficiently to justify its cost.

## 13. Round-trip and native conformance

SPEC-006 applies to both world-model descriptions and modeling methods. Structure-origin tests encode a reference model into language, recover a candidate, and compare contracts and native outputs. Language-origin tests recover a model from a request and render its commitments back to the subject, preserving ambiguity where necessary.

Verification MUST separate semantic, structural, operational, perspective, method, and evolution profiles. World-specific checks additionally include grounding, time synchronization, frame consistency, action feasibility, and prediction-versus-observation agreement. A mandatory constraint failure MUST NOT be hidden by aggregate performance. Finite tests establish only their declared coverage.

## 14. UTN resolution and governed evolution

UTN references SHOULD address entities, model definitions, model instances, native adapters, selection methods, evidence, and residuals independently. Resolution MUST preserve semantic version and context under SPEC-005. Approximate matches MAY propose candidates but MUST NOT silently authorize execution.

A model update MUST identify its base revision, changed assumptions or operators, supporting evidence, affected dependents, and regression tests. Failed updates SHOULD be archived as counterexamples. Digital rollback MAY restore a previous model revision but cannot undo real-world consequences.

Verified world-model knowledge MAY be rendered into natural language, WIL, or method-language resources for LLM learning. The rendered resource MUST preserve its validity boundary and evidence provenance. Repeated generation of the same claim does not constitute independent confirmation. SPEC-008 will extend this lifecycle into collective evolution and relay.

## 15. Conformance test suite

| ID | Test | Required outcome |
|---|---|---|
| WIL-01 | Minimum LIU envelope absent | Reject record |
| WIL-02 | Proposed state labeled observed without source | Reject grounding claim |
| WIL-03 | Stale state snapshot | Reject or explicitly reconcile |
| WIL-04 | Incompatible units or frames | Reject until mapped |
| WIL-05 | Model outside validity region | Reject or refine |
| WIL-06 | Ambiguous UTN model reference | Preserve candidates; block dispatch |
| WIL-07 | Missing mandatory constraint | Block execution |
| WIL-08 | Simulation request targets physical adapter | Reject mode escalation |
| WIL-09 | Inclusive position boundary | Accept valid boundary fixture |
| WIL-10 | Action or position limit exceeded | Reject; preserve simulated state |
| WIL-11 | Action budget exhausted | Stop dispatch |
| WIL-12 | Feedback missing | Mark unverified |
| WIL-13 | Prediction outside tolerance | Record operational residual |
| WIL-14 | Conflicting model outputs | Preserve conflict and provenance |
| WIL-15 | Revision breaks mandatory regression | Block promotion |
| WIL-16 | Relay omits validity region | Reject verified-resource promotion |

These are proposed acceptance tests, not a report of completed conformance testing.

## 16. Bottom-up MVP and comparative evaluation

Start with a local registry, one deterministic transition engine, two model resolutions, a fixed observation fixture, and a read-only evidence store. Implement schema checks, bounded simulation, differential comparison, and residual logging before introducing LLM-generated model proposals. No physical actuator is needed for the MVP.

Compare five conditions: A, environment learning without LLM assistance; B, fixed LLM with ordinary language and the same interaction tools; C, B with information-matched WIL representations; D, C with model-selection and generation methods; E, D with UTN resolution and governed residual feedback. Add a prose-method control to distinguish method content from its structured encoding. Freeze model versions, environment seeds, task distributions, and acceptance criteria; report interaction, token, computation, construction, and verification costs separately. The non-LLM baseline should be a competent domain learner, not an intentionally weak comparator.

Measure decision success, prediction error, constraint violations, interactions to reach a target accuracy, model-selection cost, transfer to held-out environments, and residual localization accuracy. Compare selective models against a sufficiently capable unified-model baseline under matched budgets. Report failures and uncertainty, including cases where language inheritance introduces misleading priors. The hypotheses that WIL reduces relearning cost, that selective modeling reduces total cost, and that verified feedback improves transfer remain falsifiable; no positive result is assumed.

## 17. Dependencies, open residuals, and relay

- [SPEC-003 — Perspective Representation Language](SPEC-003-Perspective-Representation-Language.md)
- [SPEC-004 — Perspective Generation and Method Language](SPEC-004-Perspective-Generation-and-Method-Language.md)
- [SPEC-005 — UTN Intelligence Lexicon and Name Resolution](SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md)
- [SPEC-006 — Language–Structure Round-Trip and Conformance](SPEC-006-Language-Structure-Round-Trip-and-Conformance.md)
- [SPEC-008 — Language Intelligence Evolution and Relay](SPEC-008-Language-Intelligence-Evolution-and-Relay.md)
- [EX-007 — LLM-Assisted Selective World Modeling Lab](../examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md)
- [EXT-006 — World Intelligence Relearning Cost](../extensions/EXT-006-World-Intelligence-Relearning-Cost.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Open residuals include uncertainty propagation across heterogeneous models, continuous-time semantics, observation identity across sensors, resource-aware model selection, causal identification, and safe adaptation to nonstationary environments. Formal grammar, adapter implementations, calibration procedures, and independent experimental results remain future work. Forward references are planned repository assets.

**Language Scaling should make world intelligence more learnable and addressable without confusing linguistic knowledge, simulated behavior, and grounded reality.**

A world model is a resource for intelligence. The methods that select, generate, verify, and evolve world models are also resources for intelligence. WIL provides a proposed interface through which both can participate in Language–Intelligence Co-Evolution.
