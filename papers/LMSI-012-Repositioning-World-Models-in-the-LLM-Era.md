# LMSI-012 — Repositioning World Models in the LLM Era

**Language-Mediated Structural Intelligence (LMSI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research date:** 2026-11-29  
**Status:** Strategic research proposal; comparative empirical validation pending.

> Inherit the intelligence already available. Extend it where the world demands more.

## Abstract

World models are an important direction for artificial intelligence, particularly where prediction, physical dynamics, spatial structure, action, and environmental feedback cannot be reliably reduced to language generation. However, the importance of world-model capabilities does not by itself establish that a relatively independent world-model architecture is the most economical route toward broader intelligence. Large language models (LLMs) already provide access to substantial human world knowledge and implicit structural and method intelligence accumulated through language. This paper proposes to distinguish the functional need for world modeling from the strategic choice of how to acquire that capability.

Within LMSI, Intelligence-Oriented Language Engineering (IOLE), Language Scaling, Universal Type and Name (UTN), and native structural computation provide an incremental route from inherited language intelligence toward grounded world intelligence. We distinguish world knowledge, structural representation, dynamics and simulation, and grounded interaction; introduce World Intelligence Relearning Cost as an evaluation construct; and compare relatively independent, LLM-extended, and hybrid pathways. A controlled interactive benchmark is proposed to test whether inherited intelligence and artificial world intelligence languages reduce the cost of acquiring validated world capabilities. The proposal does not assert that language replaces physical experience, or that LLM-centered architectures are universally superior. It identifies a research strategy that preserves existing intelligence while directing new investment toward explicit residuals.

**Keywords:** world models, Language Scaling, LLM NX, world intelligence, IOLE, UTN, native computation, grounding, residual localization, method learning.

## 1. The reader's starting point: why world models matter

Consider a robot asked to pick up a cup from a crowded table. A language model may explain grasping, friction, obstacles, fragile materials, and the consequences of spilling liquid. Yet an explanation does not determine the cup's actual pose, the robot's joint state, the available grip force, or the motion required to avoid nearby objects.

A system that must act needs more than a plausible description. It needs observations, state estimates, predictions of consequences, feasible actions, and feedback. Some of these capabilities may be provided by learned predictive models; others by geometric representations, physics simulators, symbolic transition systems, or conventional controllers.

The need for these capabilities is not disputed here. The question is whether their acquisition requires abandoning the intelligence already accessible through LLMs.

A human apprentice does not learn mechanics solely by observing moving objects. The apprentice also receives instructions, concepts, diagnostic methods, and warnings accumulated by earlier generations. These resources do not eliminate the need for practical experience. They can, however, direct that experience toward informative experiments and away from avoidable mistakes.

The analogy motivates a testable question rather than a proof: can inherited language intelligence similarly reduce the cost of acquiring grounded artificial intelligence?

## 2. Separate the capability from the architectural route

The term *world model* has multiple meanings. In this paper it refers broadly to a representation or learned mechanism supporting inference about environmental states, relations, transitions, or consequences of actions. This working definition includes explicit and latent representations and does not require a complete simulation of reality.

Two propositions must be evaluated independently:

- **Functional proposition:** intelligence that predicts and acts in the world benefits from appropriate world-model capabilities.
- **Strategic proposition:** a particular architectural and learning route is the most effective way to acquire those capabilities under given resource and reliability constraints.

The first proposition does not imply the second. A predictive model trained on sensor sequences, a language-conditioned simulator, and an LLM coordinating specialized native models may all provide useful world-model functions.

Nor are LLMs and world models mutually exclusive categories. An LLM may contain implicit representations of aspects of the world; a multimodal model may combine language and perceptual learning; a predictive world model may use language as an interface or training resource. The distinction developed here concerns the allocation of learning and engineering effort, not a rigid taxonomy of model families.

## 3. Four dimensions of world intelligence

LMSI distinguishes four capability dimensions. They are not mandatory chronological stages.

| Dimension | Primary capability | Illustrative evidence of competence |
|---|---|---|
| World Knowledge | Recover facts, concepts, regularities, and methods | Explain why a wet surface may alter traction |
| World Structural Representation | Identify entities, relations, states, constraints, and perspectives | Recover a consistent scene graph from observations |
| World Dynamics and Simulation | Predict transitions and consequences under specified conditions | Forecast the result of an action with calibrated uncertainty |
| Grounded World Interaction | Observe, act, measure, correct, and learn in an environment | Complete a task under disturbances and revise failed assumptions |

An LLM can provide useful capabilities in the first two dimensions and sometimes support the third through learned reasoning or tool use. Its language output alone is not sufficient evidence of reliable dynamics or grounded interaction.

Conversely, a specialized predictive model may perform strongly in dynamics while lacking the ability to explain its applicability, generate diagnostic questions, or transfer a method to a different domain.

A system-level architecture should therefore evaluate the dimensions separately. The objective is validated competence, not the attribution of every capability to one component.

## 4. The inherited world intelligence stock

Human language contains more than statements about the world. It contains methods for investigating it: how to isolate a variable, distinguish correlation from causation, recognize a faulty instrument, select a baseline, design a counterexample, and revise a hypothesis.

LMSI-003 describes natural language as a broad intelligence intermediate representation. LMSI-004 distinguishes intelligence recovery, reconstruction, integration, transfer, and spillover. Applied to world modeling, these distinctions reveal several possible sources of inherited capability:

- descriptive world knowledge and domain concepts;
- structural patterns such as containment, dependency, topology, and state transitions;
- operational methods for measurement, comparison, and intervention;
- perspective-selection and granularity-control methods;
- meta-methods for experiment design, error localization, and model revision.

A pretrained LLM may recover or reconstruct portions of this stock. Recovery is neither guaranteed nor complete. Training data may be contradictory, obsolete, biased, or disconnected from the current environment. The recovered intelligence must be treated as a source of candidates, not as a substitute for evidence.

The strategic opportunity is to reuse what is useful while identifying precisely what must be learned again or learned for the first time.

## 5. World Intelligence Relearning Cost

We introduce **World Intelligence Relearning Cost (WIRC)** as a proposed evaluation construct: the avoidable resources spent reacquiring a world capability that could have been inherited, transferred, or reconstructed from available intelligence resources under an equivalent validation standard.

For a task family T, a reliability threshold q, and a specified resource accounting policy, compare the cost of acquisition with and without access to a candidate intelligence stock S:

```
Inheritance benefit(T, q, S) = Cost_without_S(T, q) - Cost_with_S(T, q)
```

This difference is an empirical estimand, not an established law. Both costs must include relevant adaptation, inference, environment interactions, verification, and maintenance. Pretraining costs should be reported separately and, where appropriate, amortized under explicit assumptions. A comparison that treats a pretrained model as free while charging all training costs to its competitor answers only a marginal deployment question.

The difference may be negative. Incorrect inherited assumptions can increase exploration cost, induce systematic errors, or discourage the discovery of unfamiliar dynamics. If a system never reaches q within its budget, report that failure rather than inventing a cost to threshold.

WIRC therefore motivates selective inheritance. It does not imply that all world intelligence can be recovered from language, nor that learning from observation is redundant.

## 6. Three development pathways

![Fig-010 — LLM extension and world-model pathways](../figures/Fig-010-LLM-Extension-and-World-Model-Pathways.png)

| Pathway | Starting resource | Main investment | Potential comparative advantage | Principal risk |
|---|---|---|---|---|
| Relatively independent world modeling | Observations, actions, trajectories, simulation | Predictive representation and dynamics learning | Continuous dynamics, perceptual regularities, control | Reacquisition of transferable methods; expensive exploration |
| LLM-native extension | Pretrained language intelligence | Artificial languages, structural recovery, native interfaces | Rapid task specification, method reuse, low-cost incremental prototypes | Weak grounding, incorrect priors, interface overhead |
| Hybrid co-evolution | Language intelligence and learned/native world models | Joint representation, routing, feedback, validation | Complementary capabilities and cross-modal transfer | Integration complexity, conflicting state, difficult attribution |

These are idealized comparison arms, not claims about all existing world-model projects. Independent models may already inherit substantial knowledge from pretrained visual or multimodal encoders. LLM-native systems may themselves train predictive models. Hybrid systems may share parameters or remain modular.

The strategic preference of LMSI is to test inheritance-first extensions early, especially where mature LLM capabilities and existing native computation can be reused. This is a resource-allocation hypothesis, not a universal ranking.

## 7. Riding the LLM toward next-generation intelligence

The metaphor of riding the existing vehicle while searching for a better one captures an incremental strategy. It does not mean preserving the current Transformer architecture indefinitely.

The strategy has four commitments:

1. Preserve useful validated capabilities rather than discarding them merely because a new architecture is available.
2. Localize the residual that prevents the current system from solving a task reliably.
3. Select the least costly credible extension, including a new model when necessary.
4. Preserve the resulting method, evidence, and interfaces so that later architectures can inherit them.

A successful extension may ultimately replace its original carrier. What matters is continuity of useful intelligence, not loyalty to a model family.

This strategy is especially relevant to small research teams. A narrowly scoped language extension and a simulator can provide a meaningful experiment without requiring a new foundation-model training program. A negative result can still identify the conditions under which a specialized predictive model is indispensable.

## 8. Artificial world intelligence languages

Language Scaling provides a way to make the inherited intelligence more explicit and more operationally connected. Rather than attempting to describe the entire world in one universal grammar, develop domain languages around concrete capability residuals.

Candidate language families include:

| Language family | Representative units |
|---|---|
| World Entity Language | Entity identity, attributes, relations, provenance |
| Spatial Structure Language | Frame, pose, containment, topology, clearance |
| State–Delta Language | State version, transition, precondition, reversible update |
| Action–Feedback Language | Action, expected observation, outcome, failure |
| Causal and Constraint Language | Intervention, dependency, invariant, applicability |
| Perspective Language | Subject, objective, selected variables, granularity |
| World Learning Method Language | Probe, compare, falsify, localize, revise |
| Residual Language | Unknown variable, contradiction, uncertainty, unresolved evidence |

The languages may be implemented as structured text, schemas, domain-specific languages, or mixed natural-language and machine-readable interfaces. Their value depends on whether they improve learning, execution, or validation, not on syntactic novelty.

For example, a candidate language unit might express the following conceptual contract:

```yaml
name: World.Method.TestActionPrecondition
type: WorldLearningMethod
purpose: Resolve an uncertain action precondition
inputs: [state_ref, action_ref, uncertain_predicate]
method:
  - select_low_cost_discriminating_probe
  - obtain_observation
  - compare_competing_predictions
  - update_candidate_precondition
constraints: [environment_permission, probe_budget, safety_envelope]
outputs: [evidence_ref, candidate_delta, unresolved_residuals]
validation: independent_observation_or_replay
```

The record expresses a method for learning about the world, not merely a world fact. It is illustrative and does not define an executable grammar. The actual observation, intervention, and validation require appropriate native interfaces.

## 9. UTN and native world interfaces

Universal Type and Name (UTN) can organize world intelligence units across heterogeneous models. A named spatial constraint, transition method, or diagnostic probe can become an addressable resource with declared applicability and execution interfaces.

A resolution request should distinguish semantic compatibility from operational compatibility. Two models may use the word *position* while referring to different coordinate frames, units, timestamps, or uncertainty representations. A common name is not evidence of equivalence.

A minimal interface should preserve:

- identity, type, version, and provenance;
- reference frame, units, timestamp, and state version where applicable;
- preconditions, supported operations, and uncertainty;
- native execution binding and validation requirements;
- unresolved residuals and permitted evolution operations.

The LLM may propose candidate mappings, but a resolver and native checks should reject incompatible bindings. Competing mappings can remain explicit until evidence resolves them. UTN is an organizational proposal, not a claim that all representations must share one ontology.

## 10. A division of labor between language and the world

An LLM-extended world system can be organized as a feedback loop:

```text
Subject objective and current observations
    -> language-mediated hypothesis and method proposal
    -> UTN resolution and model/interface selection
    -> native prediction or permitted action
    -> observation and independent validation
    -> residual localization and candidate state/method delta
    -> governed update or explicit unresolved residual
```

The LLM contributes semantic recovery, question generation, candidate methods, and interpretation. Native components contribute state estimation, geometry, numerical dynamics, constraint checking, and action execution. Observations provide evidence that may contradict either component.

A proposed state update is not automatically an accepted state update. Preserve the original observation, candidate interpretation, confidence, validation outcome, and version history. Where a model prediction conflicts with observation, localize the discrepancy before revising a global rule.

For real physical systems, a language model should not be the sole authority for safety-critical actions. Independent controllers, permitted action envelopes, and fail-safe behavior are required. The initial experiments proposed here are simulated and do not require physical actuation.

## 11. Selective world modeling and model ecology

The relevant world model depends on the subject and objective. A cup can be a rigid body for grasp planning, a thermal object for safe handling, a container for spill prediction, or an inventory entity for logistics. Each model omits information that another may require.

This motivates **Subject-Driven Selective World Modeling**: choose a representation and granularity sufficient for the current task, then extend it when residuals reveal insufficiency. A model-selection mechanism must account for applicability, uncertainty, cost, and the consequences of omission.

A World Model Ecology may combine physical, spatial, relational, causal, agent, and control models. Some may be learned; others may be explicit computational structures. The ecology must manage disagreement, shared state, and cross-model validation rather than assuming that composition is automatically correct.

LMSI-013 develops this architecture in greater detail. Here the key strategic implication is that acquiring world intelligence may involve learning how to select, organize, and evolve models, not only learning a larger model of the world.

## 12. LLM NX and world intelligence extension

The conceptual LLM NX framework can be interpreted in the world-model domain:

| Capability extension | World intelligence contribution |
|---|---|
| LLM 1X | Recover natural-language world knowledge and investigative methods |
| LLM 2X | Represent entities, states, constraints, and perspectives explicitly |
| LLM 3X | Generate hypotheses, probes, models, and learning methods |
| LLM 4X | Evaluate, falsify, correct, and evolve world intelligence units |
| LLM NX | Coordinate a growing ecology of languages, models, and native interfaces |

These labels do not denote measured performance multiples or mandatory stages. Grounded feedback may be needed from the first experiment onward. The model parameters may remain fixed while external language resources and native components evolve; this constitutes system-level capability growth, not necessarily persistent learning inside the LLM.

## 13. Bottom-up validation: an interactive world laboratory

Use a small simulated grid environment with movable objects, barriers, and hidden transition rules. Actions include movement, inspection, and pushing. Some objects require an additional precondition before movement; some tiles alter transitions. Rules are randomized across episodes to prevent memorization of a single world.

The task is to reach a goal while discovering relevant rules within a fixed interaction budget. The simulator exposes only permitted observations and actions. Hidden rules and the reference transition function are available to the evaluator, not to the agents.

Compare the following arms:

| Arm | Available resources |
|---|---|
| A | Observation-driven learner and interaction interface, without LLM method proposals |
| B | Fixed LLM, ordinary language instructions, same interaction interface |
| C | Same LLM, information-matched detailed natural-language descriptions of state and method resources |
| D | Same LLM and information as C, expressed in structured world intelligence language |
| E | D plus UTN resolution, native prediction/checking, and residual feedback |

A is a strategic baseline, not an isolated language-format comparison. B versus C tests additional explicit resources; C versus D isolates representation more closely; D versus E tests integration. Add a matched native-tool control and component ablations for E to separate resolver, predictor, and feedback effects. Give all arms the same observation/action permissions; do not expose hidden rules through tools. Compare both fixed interaction budgets and fixed total resource budgets.

Use held-out rule combinations, unfamiliar object names, and changed spatial layouts. Include misleading prior descriptions and environments where familiar physical analogies fail. Record model version, prompts, seeds, simulator version, and all tool calls. Report paired results across shared environment seeds with uncertainty intervals.

Primary outcomes are task success, interactions to a preregistered competence threshold, transition prediction accuracy on held-out states, and total acquisition cost. Secondary outcomes include calibration, invalid actions, rule discovery, transfer, recovery after contradictory evidence, and language maintenance cost. No experimental results are claimed here.

## 14. Testable hypotheses and falsification

| Hypothesis | Expected observation | Evidence against the hypothesis |
|---|---|---|
| H-W1: Inherited method intelligence reduces acquisition cost | B reaches a matched threshold with fewer interactions or lower marginal cost than A | No improvement or increased cost across held-out tasks |
| H-W2: Structured world language improves recovery | D produces more conformant state and method records than information-matched C | Equal or worse fidelity after controlling for budget |
| H-W3: Native interfaces reduce operational residuals | E reduces invalid predictions/actions relative to matched controls | Integration adds cost without improving reliability |
| H-W4: Method inheritance supports transfer | Learned probe methods help on new rule combinations | Gains disappear outside familiar layouts or labels |
| H-W5: Selective inheritance improves robustness | Explicit residual feedback reduces persistence of misleading priors | Contradictory evidence is ignored or errors become entrenched |

These local identifiers support this paper's experiment design; the repository-wide hypothesis registry should map them to its canonical entries. Negative results should be retained with their task distribution and resource assumptions. Success in a discrete simulator would not establish superiority in continuous physical control or open-world robotics.

## 15. Limitations and strategic counterarguments

Language cannot supply measurements that have never been made. Tacit skills, perceptual invariances, contact dynamics, and high-frequency control may be better acquired through direct observation, specialized architectures, or physical interaction. A language-mediated representation may introduce discretization errors, latency, and information loss.

Independent world-model research may discover useful representations and learning mechanisms that language-centric research would not anticipate. Its own intelligence spillover may become a valuable resource for LLM extension. Conversely, inherited language priors can impede discovery when a world differs from familiar descriptions.

The cost advantage of reuse depends on the accounting boundary, task family, available tools, and reliability threshold. A marginal-cost advantage for an existing LLM does not establish a lifetime-cost advantage for all deployments. Nor does a successful hybrid system establish that language was the decisive component.

Related research includes model-based reinforcement learning, learned latent dynamics, predictive representation learning, multimodal foundation models, neuro-symbolic systems, and language-conditioned robotics. A systematic literature comparison is reserved for the related-work document. No claim of priority or comprehensive coverage is made here.

## 16. Research relay: from world experience back to language

The relationship should be bidirectional. A native world model may discover a transition pattern, a simulator may falsify a language-derived hypothesis, and an interactive agent may discover a more efficient probing method. These results can become new language resources if their scope, evidence, and limitations are preserved.

A relay record should contain the original question, candidate method, environmental assumptions, execution trace, observed outcome, counterexamples, validated delta, and remaining residuals. UTN can provide stable addresses and versioned relationships. Independent replication should precede promotion from a provisional observation to a trusted method.

This creates a possible Language–Intelligence Co-Evolution loop: language directs world learning; world learning produces evidence; evidence improves structures and methods; validated structures and methods enrich the language available to future learners.

## 17. Conclusion

World-model capabilities are indispensable for many grounded tasks. The strategic question is how to acquire them while preserving useful intelligence and controlling cost, uncertainty, and risk.

LMSI proposes an inheritance-first research pathway: recover available language intelligence, extend its structural and method expression through Language Scaling, connect it to native world models and interaction, and let independently validated residuals guide further growth. Relatively independent world-model research remains a complementary and sometimes preferable route. The comparative advantage of each pathway must be established experimentally.

The objective is not to make language replace the world. It is to make inherited intelligence help us learn the world more effectively, and to make what we learn from the world available for future intelligence growth.

**Do not only scale the learner. Scale the language it learns — and ground the intelligence that grows.**

### Repository navigation

- [LMSI-006 — Language Intelligence Boundaries and Residuals](LMSI-006-Language-Intelligence-Boundaries-and-Residuals.md)
- [LMSI-011 — LLM NX and Intelligence-Oriented Language Scaling](LMSI-011-LLM-NX-and-Intelligence-Oriented-Language-Scaling.md)
- [LMSI-013 — Selective World Modeling and World Model Ecology](LMSI-013-Selective-World-Modeling-and-World-Model-Ecology.md)
- [LMSI-014 — Language Intelligence Co-Evolution and Collective Relay](LMSI-014-Language-Intelligence-Co-Evolution-and-Collective-Relay.md)
- [SPEC-007 — World Intelligence Language and Native Interfaces](../specs/SPEC-007-World-Intelligence-Language-and-Native-Interfaces.md)
- [EX-007 — LLM-Assisted Selective World Modeling Lab](../examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md)
- [EXT-006 — World Intelligence Relearning Cost](../extensions/EXT-006-World-Intelligence-Relearning-Cost.md)
- [EXT-007 — Riding the LLM Toward Next-Generation Intelligence](../extensions/EXT-007-Riding-the-LLM-Toward-Next-Generation-Intelligence.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md)

Links follow the planned v0.1.0 repository layout; some targets remain to be created.
