# LMSI — Testable Hypotheses

**Language-Mediated Structural Intelligence (LMSI)**  
**Version:** 0.1.0 | **Research date:** 2026-11-29  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Proposed empirical protocols; no new LLM experiment reported.

> Do not only scale the learner. Scale the language it learns.

## 1. From cognitive transition to experimental intervention

A conventional account of LLM capability emphasizes tokenization, embeddings, attention, prediction and scaling. LMSI adds a complementary question: how much of the intelligence recovered by a model is already organized within the language it learns? Human language carries not only facts but also relations, operations, perspectives, methods and accounts of how those methods evolve. This observation motivates a controllable intervention: deliberately improve the representation and generation of intelligence within the learning resource.

Consider a database analyst. A SQL query can implement a selected perspective, but the reasons for selecting that perspective, the alternatives considered, and the method for generating a better perspective are often absent from the query. An intelligence language could explicitly encode these elements. Whether that encoding helps a learner recover and transfer intelligence is an empirical question, not a consequence of the encoding's existence.

Language Scaling is therefore a proposed engineering dimension, not an established quantitative scaling law. This document translates it into ten testable hypotheses, preserving the identifiers in [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md).

## 2. Common experimental contract

Use a frozen model checkpoint or documented API version, fixed task splits, documented sampling settings and comparable information access. Separate in-context use, retrieval-assisted use, fine-tuning and continued pretraining; evidence for one does not automatically establish another. In API experiments, record possible provider-side version changes and unavailable internal measurements.

The primary experimental unit is a held-out task or task family, not an individual assertion, token or repeated completion. Pair conditions on the same tasks and use multiple independent seeds where supported. Cluster uncertainty estimates by task family when tasks share templates. Reserve entire schemas, method families or environments for transfer tests. Prevent leakage through examples, retrieval, evaluator prompts and feedback.

A common SQL comparison ladder is:

| Arm | Intervention | Attribution |
|---|---|---|
| A | Ordinary natural language plus SQL | Practical starting baseline |
| B | Detailed natural language with the same semantic content as C | Information-matched control |
| C | Structured Perspective Representation Language (PRL) | Representation contrast C–B |
| D | C plus Perspective Generation and Method Language (PGML) | Method-resource contrast; add a matched natural-language method arm |
| E | D plus UTN, native verification and residual feedback | System extension; ablate each component |
| F | Strong conventional DSL, code or tool-assisted baseline | Alternative engineering approach |

Equal information is an operational approximation: independent reviewers check semantic propositions, constraints, examples and available operators before the test. Equal token count and equal semantic content may not be simultaneously achievable. Run separate information-matched and resource-matched comparisons, reporting both. Do not truncate a control in a way that removes essential information. Include the cost of generating, retrieving, parsing, executing and maintaining the intervention.

## 3. H-001 — Structural recovery fidelity

**Claims:** C-002, C-006, C-007. **Status:** E0 empirical hypothesis; E2 constructive fixtures.

**Prediction.** Explicit structural representations improve recovery of task-relevant operators, relations, constraints and boundaries relative to information-matched natural language.

**Protocol.** Generate source scoring trees, rule graphs and perspective definitions. Encode each in reviewed natural language and a structured language. Ask the same model to reconstruct executable structures without seeing the source. Use independent oracles and boundary cases to compare reconstructed structures and their behavior. Hold out graph shapes and operator combinations.

**Primary outcome:** proportion of tasks passing the prespecified structural and operational conformance profile. Secondary outcomes include operator fidelity, missing constraints, correct abstention, token use and recovery residuals. A high node-match score cannot compensate for a critical operator error.

**Falsifier:** no practically meaningful improvement over the matched control, or increased critical errors. A result limited to familiar templates narrows the claim to those templates.

**Starting resources:** EX-002, EX-005, SPEC-002 and SPEC-006.

## 4. H-002 — Generation language and method transfer

**Claim:** C-008. **Status:** E0; authored transfer demonstrations at E2.

**Prediction.** Explicit generation methods, including applicability, binding, invariants and counterexamples, improve valid method transfer beyond instance representations and equally informative prose methods.

**Protocol.** Compare example-only resources, detailed prose methods, structured method units and a conventional executable method library. Use unseen SQL schemas and an additive contribution task in a different domain. Separate selecting a known method, binding its variables, composing methods and proposing a genuinely new method. Include non-additive, overlapping, incompatible-unit and missing-data cases.

**Primary outcome:** held-out task success with all critical method gates satisfied. Secondary outcomes: valid novel perspectives, transfer coverage, invalid calls, adaptation effort and independent verification cost. Novelty means new relative to the supplied library and task history, not necessarily new to science.

**Falsifier:** no advantage over prose or code controls, or negative transfer on boundary cases. If execution alone accounts for improvement, attribute it to execution rather than model method learning.

**Starting resources:** EX-004, EXT-004, SPEC-004.

## 5. H-003 — UTN organization and lifecycle cost

**Claims:** C-010, C-011. **Status:** E0 comparative hypothesis; E2 local registry mechanics.

**Prediction.** Typed, versioned UTN addresses reduce ambiguity and total reuse cost as intelligence resources grow, without unacceptable resolution errors.

**Protocol.** Compare flat search, conventional ontology or typed registry, and UTN multi-plane organization over the same method inventory. Vary alias ambiguity, inventory size, domain shift, version changes and number of consumers. Include bilingual names, approximate mappings, incompatible units and deliberately conflicting definitions. Test both deterministic and learned resolvers separately.

**Primary outcomes:** correct resolution and dispatch rate; total lifecycle cost at matched quality. Count registration, disambiguation, indexing, migration, validation and maintenance. Measure the cost crossover rather than assuming one exists.

**Falsifier:** persistent wrong dispatch, fragmentation, or higher lifecycle cost without compensating quality. A conventional registry matching UTN performance weakens any claim of UTN-specific advantage.

**Starting resources:** EX-006, EXT-005, SPEC-005.

## 6. H-004 — Fixed-model Language Extension Intelligence Dividend

**Claims:** C-007, C-012. **Status:** E0.

**Prediction.** A fixed base model supplied with an engineered intelligence language achieves higher verified task utility than an information-matched natural-language control at a comparable resource budget.

**Protocol.** Start with the SQL ladder A–F. Use C–B as the primary representation contrast. Test D against an equally informative prose-method arm. Compare E with E minus each component. Keep database access, tool permissions and evaluator constant. Record actual prompt, completion and tool-call tokens, wall time and external computation.

Define LEID as a vector of paired differences in verified utility, resource consumption, critical error rate and transfer. A scalar net dividend is optional and requires prespecified stakeholder weights and units. Report raw components even when using a scalar. At fixed budget, compare utility; at matched utility, compare cost. Include one-time language design and recurring maintenance in amortized analyses.

**Falsifier:** the representation contrast fails to exceed the practical margin, gains disappear under information matching, or the total cost exceeds the accepted benefit. System gains may still exist without demonstrating representation gains.

**Starting resources:** EX-001, EX-003, EXT-003, LMSI-009.

## 7. H-005 — Structural intelligence density and language scaling

**Claim:** C-009. **Status:** E0; E2 accounting model.

**Prediction.** Some engineered representations increase verified structural intelligence per measured expression or resource unit, independently of merely adding more information.

**Protocol.** Use a fixed inventory of task-relevant structural units and prespecified weights. Vary representation, model size where available, information amount and inference budget in a factorial or staged design. Measure nominal, recovered, operational and generative density separately. Use the actual model tokenizer; account for shared definitions and retrieval overhead.

**Primary outcome:** verified weighted structural units per total measured token at a fixed task scope, alongside absolute verified utility and critical conformance. Report amortized cost over reuse counts. A tiny representation that omits required structure must not win through compression alone.

**Falsifier:** density gains vanish after counting definitions, retrieval and verification, or reduce absolute utility below the acceptance gate. Interactions with model size may limit the effect to particular carriers. No power law is assumed.

**Starting resources:** EXT-003, LMSI-011.

## 8. H-006 — Structural completeness threshold

**Claims:** C-006, C-009. **Status:** E0; E2 task-contract demonstration.

**Prediction.** Some tasks exhibit a nonlinear transition in verified functional success when complementary components and interfaces become sufficiently complete.

**Protocol.** Prespecify task-required components and alternative sufficient configurations. Independently vary availability and fidelity of operators, bindings, constraints, interfaces and verification. Compare additive, interaction and threshold models on held-out configurations. Measure continuous intermediate quality as well as binary task success to distinguish real interactions from evaluator thresholding.

**Primary outcome:** out-of-sample predictive advantage of a prespecified interaction or threshold model over an additive baseline. Report uncertainty in threshold location and alternative sufficient configurations.

**Falsifier:** additive effects explain the data equally well, thresholds arise solely from binary scoring, or the proposed components fail to predict held-out success. A toy AND gate is not evidence of emergent LLM capability.

**Starting resources:** EXT-001, EXT-002, SPEC-006.

## 9. H-007 — World intelligence inheritance and relearning cost

**Claim:** C-013. **Status:** E0; E2 synthetic world and cost models.

**Prediction.** Relevant inherited language-mediated world knowledge and methods reduce avoidable discovery cost at the same verified world-learning criterion, without replacing necessary grounding.

**Protocol.** Compare observation-only learning, inherited language priors, structured World Intelligence Language (WIL), and WIL plus native model execution and verification. Include a strong pretrained non-language baseline where feasible. Give all arms the same interaction opportunities and acceptance criteria. Randomize environments with correct, incomplete and misleading priors. Reserve unseen dynamics for transfer.

**Primary outcome:** total cost to reach the same held-out prediction and task-success threshold, with failures to reach it recorded as censored or failed outcomes. Report observations, actions, model proposals, verification, prior preparation and recovery from wrong priors separately. Equal observation requirements are a legitimate result.

**Falsifier:** inheritance increases total cost, fails under modest prior mismatch, or reduces verified performance. Distinguish avoidable rediscovery from unavoidable observation; do not assume independent models start from scratch.

**Starting resources:** EX-007, EXT-006, EXT-007, SPEC-007.

## 10. H-008 — Selective world modeling and model ecology

**Claims:** C-014, C-015. **Status:** E0.

**Prediction.** Subject-driven model selection and modular model ecology improve resource-conditioned performance for heterogeneous objectives when coordination costs are included.

**Protocol.** Compare a comprehensive unified model, a fixed specialist model, a selective model portfolio and an oracle selector. Use multiple goals over the same environment, including goal changes and hidden cross-model dependencies. Keep access to observations and available model capacity comparable. Measure the selector separately from the selected model.

**Primary outcome:** verified task utility at a fixed total resource budget. Secondary outcomes: critical state omissions, model-switching latency, coordination cost, cross-model inconsistency and adaptation to new goals.

**Falsifier:** a unified baseline dominates after coordination costs, selective models omit critical variables, or performance collapses when goals change. A portfolio is not presumed superior for every task.

**Starting resources:** LMSI-013, EX-007, SPEC-007.

## 11. H-009 — Native computation and conformance

**Claims:** C-006, C-012. **Status:** E0 comparative hypothesis; E2 deterministic examples.

**Prediction.** Explicit native execution interfaces and independent verification reduce critical end-to-end errors relative to language-only execution and conventional tool use without equivalent conformance contracts.

**Protocol.** Compare language-only answers, ordinary tool calling, typed native interfaces and typed interfaces with independent conformance verification. Use exact arithmetic, SQL missing-versus-zero cases, scoring boundaries and unit mismatches. Include tool failures, stale versions and malformed outputs. Keep tool availability matched for the interface-only contrast.

**Primary outcome:** critical error rate among all assigned tasks, with coverage and verified task success reported separately. Measure false acceptance, false rejection, repair attempts and cost. An UNKNOWN response is not a correct numeric answer; evaluate abstention explicitly.

**Falsifier:** no reduction in critical errors, excessive rejection of valid tasks, or verifier errors that offset gains. Native execution correctness does not establish that the model internally learned the operation.

**Starting resources:** EX-002, EX-003, EX-006, SPEC-006.

## 12. H-010 — Verified language–intelligence co-evolution

**Claim:** C-016. **Status:** E0; E2 authored evolution fixtures.

**Prediction.** Versioned, independently verified language and method deltas yield cumulative held-out capability gains across rounds while preserving prior critical capabilities at acceptable cost.

**Protocol.** Compare a frozen resource, append-only unverified growth, verified delta growth, and a conventional curated resource baseline. Use successive development batches and untouched final holdouts. Give each arm comparable human and model intervention budgets. Preserve provenance, rejected candidates, predecessor versions and regression tests. Test transfer to a second domain without exposing its final evaluation tasks.

**Primary outcome:** trajectory of verified held-out utility across rounds, subject to regression and cost gates. Record new valid units, obsolete units, drift, rollback frequency, maintenance and cumulative cost. Use multiple independent trajectories rather than treating rounds as independent samples.

**Falsifier:** stagnation, negative transfer, catastrophic regression, unbounded maintenance, or gains explained by test leakage. Verified evolution may be useful locally without producing indefinite cumulative growth.

**Starting resources:** EX-008, EXT-008, SPEC-008.

## 13. Measurement, decision rules and uncertainty

Before observing confirmatory results, register the task population, primary contrast, primary outcome, minimum practically meaningful effect, critical gates, sample-size rationale, exclusion rules and analysis method. Pilot data may determine feasible margins and variance; keep pilot tasks out of confirmatory evaluation. No universal numerical margin is asserted in v0.1.0.

For paired binary success, report the paired risk difference and a task-family-aware confidence interval; for continuous utility and cost, report paired differences and distribution summaries. Use a prespecified multiplicity procedure when testing several confirmatory contrasts. Report exploratory analyses as exploratory. For cost-to-target, include non-attainment and the budget horizon rather than comparing only successful runs.

A positive result requires the prespecified practical margin and critical gates to be met, with uncertainty supporting the claimed direction. A sufficiently precise interval excluding the practical benefit weakens that hypothesis in the tested scope. An inconclusive interval is not evidence of equivalence or a successful falsification. Publish negative results and revise scope rather than silently changing endpoints.

## 14. Priority and resource allocation

| Stage | Hypotheses | Minimal deliverable |
|---|---|---|
| P0 | H-001, H-004 | Frozen-model round-trip and information-matched SQL pilot |
| P1 | H-002, H-005, H-009 | Held-out method transfer, token accounting and conformance ablation |
| P2 | H-003, H-010 | Versioned registry and multi-round regression experiment |
| P3 | H-007, H-008 | Small simulated world with matched learning criteria |
| Parallel | H-006 | Component intervention study and threshold-model comparison |

C-003, intelligence recovery as an explanatory account of LLM capability, remains a strategic priority. The experiments above test observable recovery and engineering consequences, not the causal internal origin of all LLM intelligence. A separate provenance-controlled training study would be required to distinguish recovery, reconstruction and spillover as internal mechanisms.

## 15. Experiment record and Collective Relay

```yaml
ExperimentID: EXP-PENDING-001
HypothesisIDs: [H-001, H-004]
ClaimIDs: [C-002, C-006, C-007, C-012]
Status: planned
ProtocolVersion: null
RepositoryCommit: null
ModelAndSettings: null
TaskPopulationAndSplits: null
PrimaryContrast: C_vs_B
PrimaryOutcome: verified_task_success
PracticalMargin: null
SampleSizeRationale: null
CriticalGates: []
ResourceAccounting: null
AnalysisPlan: null
Results: null
Uncertainty: null
Counterevidence: []
Residuals: []
Replication: null
```

Null fields are unresolved obligations, not zero-valued results. Link completed experiments to evidence records and stable claim versions. Preserve raw outputs, evaluator code, failed runs and resource logs where licensing and privacy permit. A controlled empirical result may qualify for E3 within its scope; independent replication and cross-domain validation require additional evidence. The existing synthetic fixtures remain E2 and do not supply statistical samples for these hypotheses.

Invite readers to reproduce the cognitive transition from ordinary language to perspective representation, then generation methods, and finally verified evolution. A useful Relay Piece may be a successful language extension, a stronger baseline, a failed transfer, a counterexample or a more precise experimental question. All are potential resources for Collective Learning.

**Research principle:** Scale the language as an intervention, not as an assumption. Measure the intelligence recovered, isolate the source of the gain, and relay the evidence that survives verification.
