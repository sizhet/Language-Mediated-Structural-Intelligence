# LMSI-013 — Selective World Modeling and World Model Ecology

**Language-Mediated Structural Intelligence (LMSI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research date:** 2026-11-29  
**Status:** Research framework and proposed experiments; empirical validation pending.

> Intelligence is not only the ability to model the world. It is also the ability to decide which world to model, for whom, for what purpose, and at what resolution.

## Abstract

A world model can support prediction, planning, explanation, or interaction without representing every aspect of the environment. Different subjects confronting the same world entity may require different models, resolutions, prediction horizons, and evidence. This paper proposes Subject-Driven Selective World Modeling and World Model Ecology as complementary directions within Language-Mediated Structural Intelligence (LMSI). The first treats model selection, construction, refinement, and retirement as intelligence operations conditioned on objectives, uncertainty, and resources. The second treats heterogeneous world models as a growing, interoperable population rather than assuming that all world intelligence must reside in one representation. Large language models (LLMs) can contribute inherited knowledge, candidate perspectives, and model-generation methods; artificial intelligence languages and Universal Type and Name (UTN) can organize these resources; native engines and environmental feedback can establish operational validity. A residual-driven control loop, explicit model contracts, and controlled experiments are proposed. The framework does not establish the superiority of modular architectures over unified learned models. It makes their comparative value a testable question and positions Language Scaling as a means of improving the intelligence with which models are selected, generated, and evolved.

**Keywords:** selective world modeling, world model ecology, subject intelligence, perspective, Language Scaling, UTN, native computation, model selection, residual localization, method learning.

## 1. The reader's starting point: one car, many worlds

Consider a car parked outside a building. A driver needs a model of maneuverability, nearby obstacles, and stopping distance. A mechanic needs a model of components, wear, fault propagation, and diagnostic evidence. A fleet manager needs a model of availability, operating cost, and maintenance schedules. A designer studying a collision needs a model of material deformation and energy transfer.

These subjects share a physical entity but not necessarily a useful representation of it. The mechanic's component graph does not need to reproduce the appearance of every surface. The fleet manager's scheduling model need not simulate combustion. The collision model may require details irrelevant to routine driving.

The differences are not merely differences in data quantity. They concern the choice of variables, relations, operators, boundaries, and acceptable error. A highly accurate model of an irrelevant property can have little decision value.

This observation motivates a shift from asking how to construct a complete world model to asking how an intelligent system determines the model it needs. A unified representation might support all these perspectives through suitable projections. Alternatively, specialized models might be cheaper or easier to validate. Neither architecture is assumed superior in advance.

## 2. From world-model capability to modeling intelligence

[LMSI-012](LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md) separates the need for world-model capabilities from the architectural route used to acquire them. This paper adds a second separation: possessing a model is not the same as possessing the intelligence required to select and improve models.

We distinguish three objects of learning:

| Object | Illustrative capability |
|---|---|
| World model | Predict the movement of an object under an action. |
| Modeling method | Construct or calibrate a suitable transition model. |
| Model-selection method | Decide whether a transition model, geometric model, or more detailed simulator is warranted. |

The third object is a form of meta-intelligence. It can itself be expressed, learned, tested, and revised. A system that selects models poorly can waste computation, ignore decisive constraints, or apply an accurate model outside its validity region.

The proposal therefore extends the intelligence-generation language of [LMSI-008](LMSI-008-Intelligence-Representation-and-Generation-Languages.md) to the generation and selection of world models.

## 3. Subject-driven selective world modeling

A modeling request is conditioned on a subject, an objective, a decision context, and available resources. The subject may be a human, an agent, or an explicitly represented organizational role. Its objective need not coincide with the interests of other subjects.

A conceptual request is:

```yaml
Subject: WarehouseRobot
Objective: MoveCupToTray
WorldEntity: Cup_17
Perspective: SafeManipulation
DecisionHorizon: CurrentTask
RequiredEvidence: [Pose, Clearance, GraspFeasibility]
Constraints: [CollisionAvoidance, ForceLimit]
Budget: {ModelCalls: 12}
Unknowns: [Mass, Contents, SurfaceFriction]
```

This is an illustrative language fragment, not a standardized executable schema. The model-call budget is an example, not a recommended physical safety threshold.

The request defines what must be known for a decision, rather than requiring a complete description of the cup. Unknown mass may be irrelevant to a visual inventory task but decisive for manipulation. The same unknown can therefore have different priority under different objectives.

Subject dependence does not make physical facts subjective. It determines which facts are needed, how they are organized, and which uncertainties warrant further investigation. Shared observations and hard safety constraints must remain independently accountable.

## 4. Perspective as a model-generation operator

A perspective is more than a view of an already constructed model. It may determine which model should be constructed in the first place.

Let a perspective transformation select or introduce entities, attributes, relations, time windows, aggregation levels, and operators. A spatial perspective may produce an occupancy representation. A mechanical perspective may produce a force and contact representation. A scheduling perspective may produce a resource and precedence graph.

Such transformations can be organized as reusable methods:

- Change the subject or decision objective.
- Expand or contract the spatial or temporal boundary.
- Change granularity or aggregation.
- Introduce a causal, comparative, or counterfactual relation.
- Replace an approximate operator with a native higher-fidelity operator.
- Expose an omitted variable when residual evidence warrants it.

These transformations do not guarantee a valid model. They generate candidates whose applicability and consequences must be tested. A projection that discards information should record the discarded dimensions when they might become relevant later.

## 5. Resource-constrained model sufficiency

Model sufficiency is relative to a decision, a declared validity region, and an acceptable risk level. It is not a claim of complete world knowledge.

A conceptual selection objective is:

```text
Select model set S and resolution g to maximize:
    ExpectedDecisionValue(S, g | subject, evidence)
    - AcquisitionCost(S, g)
    - ExecutionCost(S, g)
    - CoordinationCost(S, g)
subject to:
    required evidence and conformance checks
    resource limits
    hard safety constraints
    declared uncertainty limits
```

Terms must be operationalized in each experiment. Costs cannot be subtracted from utility without a common scale or an explicitly chosen trade-off. Where that is inappropriate, retain a Pareto frontier or use constrained optimization. Safety constraints must not be traded away for average task performance.

A practical stopping criterion is that the available model set supports a validated decision within the declared scope, and that further refinement has insufficient expected value under the budget. If critical uncertainty remains, the appropriate output is abstention, escalation, or a request for evidence rather than a fabricated answer.

## 6. Granularity relay and local model refinement

Selective modeling should not freeze a coarse representation. It should support transitions between resolutions when new evidence makes them valuable.

For the cup example, a coarse geometric model may suffice to choose an approach direction. If the handle creates an ambiguous collision region, a local geometric refinement may be needed. If the object moves unexpectedly under contact, a dynamics model or additional observation may become necessary.

The proposed granularity relay preserves the original model, the refinement request, the new representation, and the relationship between their predictions. Coarse-to-fine projection and fine-to-coarse aggregation should have explicit semantics; neither is assumed lossless.

A residual should be localized before a whole model is replaced. A pose error, an omitted obstacle, and an incorrect friction assumption require different repairs. Local refinement is a candidate efficiency mechanism, not a guarantee: globally coupled dynamics may require broad recomputation.

## 7. World model ecology

A World Model Ecology is a collection of models, model-generation methods, selection policies, interfaces, and evidence resources that can be discovered, composed, compared, and evolved.

![Fig-011 — Selective World Modeling and Model Ecology](../figures/Fig-011-Selective-World-Modeling-and-Model-Ecology.png)

*Figure 11. Conceptual architecture connecting subject-driven requests, model selection, heterogeneous native models, evidence, and residual-driven evolution.*

Candidate model families include geometric and spatial models, physical dynamics models, object-relation graphs, causal models, agent behavior models, resource and scheduling models, and learned latent predictors. A model may be local or global, learned or analytical, persistent or temporary.

The ecology is not simply a collection of tools. Its distinctive research object is the intelligence governing the collection: discovering available models, estimating their applicability, selecting combinations, resolving disagreement, and learning when to create a new model.

A unified learned world model can participate in this ecology as a broad predictive resource. Its internal representations may also support selective computation. The distinction between unified and ecological approaches is therefore not absolute.

## 8. Multi-plane organization and model contracts

The same entity can participate in multiple organizational planes without duplicating its identity. A cup can be indexed by location, material, ownership, manipulation affordance, and task membership. Each plane supports different queries and operators.

UTN (Universal Type and Name) provides a proposed organization layer, not a mandatory universal ontology. A stable entity reference can connect multiple model-specific representations while preserving their independent semantics.

A minimal model contract should declare:

| Contract field | Purpose |
|---|---|
| Identity and version | Resolve the exact model and its provenance. |
| Applicability | State supported tasks, domains, and validity region. |
| Inputs and outputs | Specify types, units, frames, and uncertainty. |
| State and time | Identify snapshot, update time, and prediction horizon. |
| Native interface | Declare executable operations and resource needs. |
| Validation | Record tests, evidence, failure modes, and residuals. |
| Evolution | Record compatible revisions and migration requirements. |

A shared name does not imply semantic equivalence. Coordinate frames, units, temporal alignment, and uncertainty semantics must be checked before composing outputs. Adapters must expose approximation and information loss.

## 9. Artificial world intelligence languages

Language Scaling can extend not only the description of the world but the intelligence of modeling it. An Intelligence Representation Language may express model contracts, entity relations, state transitions, and evidence. An Intelligence Generation Language may express methods for choosing, constructing, testing, and revising models.

```yaml
Name: Method.WorldModel.RefineOnContactResidual
Type: ModelRefinementMethod
Applicability: ManipulationPredictionMismatch
Inputs: [CurrentModel, ObservedState, PredictedState, TaskObjective]
CandidateActions:
  - VerifyObservationAlignment
  - ReestimateObjectPose
  - ProbeMissingPhysicalParameter
  - RequestHigherFidelityDynamicsModel
Evaluation: [ResidualReduction, DecisionValue, Cost, Conformance]
Output: [CandidateModelDelta, SupportingEvidence, RemainingResidual]
```

This method is a candidate search policy, not an instruction to execute physical probing without authorization. Native controllers and safety checks govern any real-world action.

The language fragment is useful to the extent that it enables reliable interpretation, selection, and transfer. Its formal appearance alone does not establish intelligence or correctness. An equivalent natural-language description may perform equally well and should be included as a baseline.

## 10. LLM, native computation, and environmental feedback

The LLM can recover inherited world knowledge, propose perspectives, retrieve modeling methods, and formulate questions. Native models provide computations appropriate to their target spaces. Environmental observations test whether the combined system remains grounded.

A proposed calling path is:

```text
Subject objective + current evidence
  -> LLM / method library: propose modeling requests
  -> UTN resolver: discover candidate models and contracts
  -> selection policy: evaluate applicability and cost
  -> native engines: compute candidate predictions
  -> conformance gate: check constraints and consistency
  -> authorized action or evidence request
  -> observation and residual localization
  -> revise model, selection policy, or language unit
```

This is a logical decomposition, not a requirement that every step use a separate service. Some stages can be combined in a learned system. The separation is valuable for experimental attribution and independent validation.

The LLM must not be treated as an authoritative sensor or physics engine merely because it produces fluent explanations. Conversely, a native simulator is not automatically correct about the actual environment. Its assumptions and calibration remain subject to evidence.

## 11. Bottom-up example: a cup on a cluttered table

Consider a simulated robot moving a cup to a tray. Initially the cup pose and nearby obstacles are known with bounded observation error. The contents and friction are unknown. The simulator supplies ground truth for evaluation but does not expose hidden parameters to the tested agent.

A selective policy might proceed as follows:

1. Use a geometric model to determine candidate collision-free approaches.
2. Use an affordance model to identify candidate grasp regions.
3. Check whether uncertainty in mass or friction changes the feasible decision.
4. If it does, request a safe simulated observation or a higher-fidelity model.
5. Validate the proposed action against the simulator's constraints.
6. Compare predicted and observed transitions, then localize any mismatch.

Suppose a geometric prediction is consistent with observations but a simulated grasp fails because the friction assumption was wrong. The relevant residual is not necessarily a failure of geometric representation. It may be a physical parameter or model-selection residual. The system should preserve the successful geometric component and revise the affected assumption.

A second task, counting cups for inventory, may need only identity and visibility. Reusing the full manipulation stack would be unnecessary if the simpler model satisfies the task. This paired-task design makes subject-conditioned selection measurable.

## 12. Cross-model disagreement and residual governance

Model disagreement is evidence of a question, not proof that one model is wrong. Predictions may refer to different horizons, frames, assumptions, or abstraction levels. Before combining or voting on them, establish that they address a comparable proposition.

Residual records should distinguish observation mismatch, state synchronization, interface incompatibility, omitted perspective, inadequate granularity, model applicability, and selection-policy failure. More than one cause may remain plausible.

A residual-driven policy may request additional evidence, maintain competing models, refine a local region, change the perspective, or escalate to a broader model. It should preserve unresolved alternatives rather than force agreement through a single confidence score.

When a model is updated, dependent predictions and cached decisions must be invalidated or rechecked according to their contracts. A versioned delta with rollback support helps prevent a local improvement from silently damaging other tasks. This is consistent with the broader SI emphasis on constrained evolution and explicit leftovers.

## 13. Learning the intelligence of model selection

A successful modeling episode can become a reusable learning resource. The useful record is not merely the final model; it includes the initial objective, alternatives considered, rejected models, evidence requests, refinement decisions, costs, and validated outcome.

A method-learning unit might capture the conditional pattern: when geometric predictions remain valid but contact outcomes diverge, investigate physical parameters before replacing the entire spatial representation. This pattern is a hypothesis about a useful diagnostic order, not a universal causal rule.

Transfer to another domain requires checking the structural correspondence. For example, a scheduling model may fail because a resource availability assumption changed while its precedence graph remains valid. The shared method is localizing a failed assumption before rebuilding the whole representation. The native operations differ.

Language Scaling can make these model-selection and refinement methods explicit and callable. UTN can organize their identities and applicability. Held-out transfer tests are necessary to determine whether the learner acquires a general method rather than memorizing a task-specific script.

## 14. Controlled validation program

A first MVP should use a small deterministic or seeded stochastic simulator with paired tasks, hidden parameters, and a fixed library of native models. No physical robot or model retraining is required initially.

| Arm | Configuration |
|---|---|
| A | Fixed broad model with conventional planning. |
| B | Fixed task-specific model selected by a predefined rule. |
| C | Adaptive selection using ordinary language and the same model library. |
| D | Adaptive selection using information-matched structured world intelligence language. |
| E | D plus explicit model-generation methods, UTN resolution, and residual-driven refinement. |

Use the same base LLM for C–E, the same available observations and native operators, and matched resource budgets where feasible. Add an ordinary-language equivalent of E to distinguish method content from representation form. A unified learned predictor may be added as a separate baseline if training data and cost can be accounted for fairly.

Evaluate task success, constraint violations, prediction error, observation count, native computation cost, model-selection overhead, latency, abstention quality, and transfer to unseen task–environment combinations. Report both average and tail performance. Count all model calls, including failed proposals and verification. Repeat across seeds and report uncertainty intervals; select acceptance margins before examining held-out results.

An oracle selector with access to hidden simulator state may provide an analytical upper bound but must not be presented as a deployable competitor. An independent evaluator should assess whether the selected model actually meets the decision requirements.

## 15. Testable hypotheses and falsification

The following local hypotheses refine the selective modeling and ecology claims in the repository-wide registry. They are not experimental findings.

| ID | Hypothesis | Evidence against the hypothesis |
|---|---|---|
| SWM-H1 | Subject-conditioned selection reduces total cost at matched task success and safety. | Selection overhead eliminates savings or task quality declines beyond the predeclared margin. |
| SWM-H2 | Structured model contracts reduce incompatible model composition. | Information-matched ordinary language performs equally well or better. |
| SWM-H3 | Local residual-driven refinement is cheaper than full reconstruction in locally separable tasks. | Refinement repeatedly misses coupled errors or costs more than rebuilding. |
| SWM-H4 | Explicit model-generation methods improve transfer to unseen tasks. | Gains disappear under held-out environments or method-content controls. |
| SWM-H5 | A heterogeneous ecology improves coverage across diverse tasks at a matched lifecycle budget. | A unified or fixed model achieves comparable coverage, reliability, and cost. |

Negative results should be retained as research resources. A finding that fixed selection outperforms adaptive selection in a stable environment would help identify the boundary of the proposed intelligence, rather than invalidate every use of selective modeling.

## 16. Strategic boundaries and open research

Selective modeling can introduce its own blind spots. A subject's objective may be incomplete, an important perspective may never be proposed, and an apparently irrelevant variable may become decisive. An ecology can suffer from fragmented semantics, stale state, incompatible interfaces, and excessive orchestration cost. A broad model may sometimes provide better cross-task generalization or capture interactions missed by specialized models.

These limitations motivate broad anomaly monitoring, explicit unknowns, competing perspectives, periodic reassessment, and fallback models. They do not establish that modularity is intrinsically safer or more efficient.

The proposal overlaps with hierarchical planning, adaptive fidelity simulation, model-based reinforcement learning, mixture-of-experts systems, ontology engineering, and active information acquisition. A systematic comparison with those traditions remains necessary; no priority or novelty claim over them is established here.

The strategic opportunity is to treat modeling intelligence as an open learning resource. Domain experts can contribute a model contract, a perspective-generation method, a validation procedure, or a counterexample without constructing an entire foundation model. Collective Relay can connect such contributions while preserving their scope and evidence. This is an incremental research path, not a prediction that all future world models will adopt this architecture.

## 17. Conclusion

World intelligence involves more than representing and predicting environmental states. It also involves deciding which representations, resolutions, and modeling methods are appropriate to a subject's task, and recognizing when those choices must change.

LMSI proposes a World Model Ecology in which inherited language intelligence, artificial world intelligence languages, UTN organization, native computation, and environmental feedback cooperate. Selective modeling supplies a resource-aware control principle; residual localization supplies a direction for growth; method learning supplies a way to accumulate and transfer the intelligence of modeling itself.

The comparative value of this framework remains an empirical question. Its immediate contribution is to make model-selection intelligence an explicit, addressable, and testable research object.

**Do not only scale the learner. Scale the language it learns — including the language of deciding how to model the world.**

### Repository navigation

- [LMSI-006 — Language Intelligence Boundaries and Residuals](LMSI-006-Language-Intelligence-Boundaries-and-Residuals.md)
- [LMSI-008 — Intelligence Representation and Generation Languages](LMSI-008-Intelligence-Representation-and-Generation-Languages.md)
- [LMSI-010 — UTN-Based Growing Intelligence Languages](LMSI-010-UTN-Based-Growing-Intelligence-Languages.md)
- [LMSI-012 — Repositioning World Models in the LLM Era](LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md)
- [LMSI-014 — Language Intelligence Co-Evolution and Collective Relay](LMSI-014-Language-Intelligence-Co-Evolution-and-Collective-Relay.md)
- [SPEC-007 — World Intelligence Language and Native Interfaces](../specs/SPEC-007-World-Intelligence-Language-and-Native-Interfaces.md)
- [EX-007 — LLM-Assisted Selective World Modeling Lab](../examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md)
- [EXT-005 — UTN–Language Co-Evolution and Multi-Plane Organization](../extensions/EXT-005-UTN-Language-Co-Evolution-and-Multi-Plane-Organization.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md)

Links follow the planned v0.1.0 repository layout; some targets remain to be created.
