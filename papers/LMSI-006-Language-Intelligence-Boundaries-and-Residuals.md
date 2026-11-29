# LMSI-006 — Language Intelligence Boundaries and Residuals

**Language-Mediated Structural Intelligence (LMSI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Research date:** 2026-11-29  
**Status:** Conceptual framework, illustrative cases, and proposed validation  
**License:** Apache-2.0

## Abstract

The breadth of intelligence carried by natural language helps explain the diverse capabilities of large language models (LLMs), but does not imply that language is a complete or reliable execution medium for every intelligence structure. This paper distinguishes six capability boundaries: describability, representability, recoverability, operability, verifiability, and evolvability. It develops a residual taxonomy spanning representation, structural recovery, perspective, granularity, operation, dynamics, grounding, conformance, verification, and evolution. Examples involving visual graphs, relational databases, moving agents, formal mathematics, and world models illustrate how these residuals arise and how they may be localized. Rather than treating every failure as a reason to enlarge or replace the model, LMSI proposes a differentiated response: improve the language, recover the structure, call a native computational engine, obtain new evidence, or revise the method. This approach positions Language Scaling as a residual-driven research program complementary to model scaling and native computation. The framework is a proposal, not an empirically established taxonomy or scaling law.

**Keywords:** Language Scaling; language intelligence; structural residual; perspective; native computation; conformance; grounding; world models; UTN; method learning.

## 1. From the power of language to its boundaries

A technician can explain how to diagnose a machine using vibration, temperature, sound, and operating history. A reader can reconstruct a meaningful diagnostic procedure from that explanation. An LLM may likewise recover much of its structure and propose a reasonable investigation.

Now imagine that the technician supplies only the sentence, “The vibration is becoming irregular.” What is its frequency spectrum? Does the change coincide with load? Is the sensor calibrated? Which component is responsible? The sentence does not determine these answers. A more capable language model may suggest better questions, but it cannot recover a measurement that was never supplied simply by generating a plausible value.

This is not a contradiction of the language intelligence argument. It reveals its boundary. Language can transmit the intelligence of a method while leaving the operands, evidence, and execution of that method unresolved.

The preceding papers distinguish the computational carrier from target intelligence spaces, explain natural language as a broadly applicable intelligence intermediate representation (IR), and analyze language-mediated operations. The next question is where that mediation fails, becomes expensive, or requires another computational or observational resource.

The purpose of boundary analysis is constructive. A well-localized limitation identifies an engineering opportunity more precisely than a general claim that LLMs lack intelligence.

## 2. What constitutes a boundary?

A boundary is relative to a task, a subject, an available representation, a learner, a resource budget, and an acceptance criterion. It is not necessarily an absolute limit of language or a permanent limit of a model architecture.

For a task T, let S denote the relevant target structure, L its linguistic representation, M the learner or interpreter, E the available execution and evidence environment, and B the resource budget. A capability claim should identify which transformation is expected to succeed and what counts as success under these conditions.

For example, a graph may be perfectly representable as an adjacency list, yet difficult for a particular model to reconstruct from a long serialization within its context budget. A matrix operation may be correctly reconstructed as a program but executed incorrectly by mental arithmetic. A physically accurate simulation may still be inappropriate because its initial state is stale.

These are different failures. They call for different interventions.

Three distinctions are essential:

- An information boundary concerns what is actually available in the representation or observations.
- A learner boundary concerns what can be recovered or generalized by the available model and learning procedure.
- An operational boundary concerns what can be executed and independently checked within the environment and budget.

A single failure can cross several boundaries. The purpose of the framework is localization, not forced assignment to exactly one category.

## 3. Six capability boundaries

![Six capability boundaries](../figures/Fig-004-Language-Intelligence-Capability-Boundaries.png)

| Boundary | Research question | Example of a failure |
|---|---|---|
| Describability | Can relevant aspects of the intelligence be communicated? | A skilled operator cannot fully articulate a tactile adjustment. |
| Representability | Can the task-relevant distinctions be encoded with defined semantics? | A report omits the time axis or measurement units. |
| Recoverability | Can a learner reconstruct the intended structure from the representation? | A conditional exception becomes an unconditional rule. |
| Operability | Can the recovered structure be executed to the required standard? | A correct algorithm description yields an incorrect numerical result. |
| Verifiability | Can correctness and applicability be independently assessed? | A plausible causal explanation lacks discriminating evidence. |
| Evolvability | Can the structure or method be revised without losing validated behavior? | A new rule fixes one case but silently breaks earlier cases. |

These boundaries are analytical dimensions rather than a strict maturity ladder. An external engine may execute a formal expression without any natural-language explanation. A black-box controller may be empirically validated without recovering its complete internal method. A learner may generate a useful candidate before it can explain it.

Representability also depends on the selected scope. A finite graph can be serialized exactly; this does not imply that a compact description preserves every useful view of it. Recoverability depends on conventions, context, and the learner. Operability may be achieved by delegation rather than internal computation. Verification must be distinguished from a second fluent explanation of the same answer.

The six dimensions therefore provide a capability profile, not a single intelligence score.

## 4. Residuals as explicit research objects

A residual is an unresolved difference between a task-relevant requirement and the available representation, recovered structure, execution, evidence, or validated capability. A residual can also record uncertainty about whether such a difference exists.

For a reference structure S and a reconstructed structure S_hat, a structural residual may be expressed as a task-specific comparison R_S = D_T(S, S_hat). D_T need not be a mathematical distance. It may return missing edges, changed predicates, unit inconsistencies, or violated constraints.

When no reference is available, the residual should be recorded as an open question or a suspected discrepancy, not a measured error. Unknown is not zero, and a lack of detected error is not proof of correctness.

A residual record should distinguish the observation, expected behavior, evidence, suspected localization, proposed remedy, and verification status. It should also retain provenance and the scope under which it was identified.

The following taxonomy is deliberately non-exclusive:

| Residual family | Typical unresolved difference |
|---|---|
| Representation | Missing or ambiguous distinctions in the encoding |
| Structural recovery | Incorrect reconstruction of an encoded structure |
| Perspective | Omitted or undiscovered subject-relevant views |
| Granularity | Detail too coarse, too fine, or inconsistently aligned |
| Operational | Incorrect or unavailable execution |
| Dynamic | Missing temporal transitions, feedback, or timing guarantees |
| Grounding | Missing connection to actual objects, observations, or states |
| Conformance | Violation of declared types, rules, or constraints |
| Verification | Insufficient independent evidence of correctness |
| Evolution | Inability to revise and retain validated intelligence |

A residual is not merely a negative score. It is a potential Calling Address for a repair method, an evidence request, a language extension, or a new research Relay.

## 5. Graphs, images, and unselected perspectives

Consider a chart of a time series. One reader notices an upward trend, another notices periodicity, and a third notices an abrupt regime change. A fourth asks whether the apparent pattern is an artifact of the sampling interval.

A linguistic summary often selects one of these perspectives in advance. “The series increased overall” may be true while failing to preserve the information required to discover the other views. This is an **Unselected Perspective Residual**: a task-relevant perspective remains available in the source but is not preserved or made discoverable in the selected representation.

This distinction is not an absolute opposition between visual and linguistic media. A chart itself selects axes, scales, aggregation, and visual encoding. A textual table or a complete graph serialization may retain more information than a simplified image. Multimodal models may also recover perspectives directly from visual inputs. The comparison concerns the actual representations and their costs, not an intrinsic superiority of one medium.

Suppose a trajectory has values 10, 15, 11, 16, 12 at equally spaced times. The sentence “the value increased by two” preserves the endpoint difference but not the oscillation. A lossless sequence preserves both, while a perspective language could additionally express trend, reversals, local extrema, and candidate periodicity. Five observations are insufficient to establish a stable periodic law.

A useful language extension should preserve access to the source and enable the generation of alternative perspectives, rather than simply replace one selected summary with another. The planned [EX-005](../examples/EX-005-Graph-and-Trajectory-Perspective-Residual-Lab.md) will investigate this distinction.

## 6. SQL and the set-operational residual

A database contains customers, orders, products, dates, prices, and costs. SQL can express joins, filters, grouping, aggregation, and many other operations with precise semantics. Yet a correct query is not necessarily a valuable perspective.

A manager may ask which customers are at risk of leaving. A query that counts orders in the last month can be syntactically valid and numerically correct, while failing to distinguish seasonality, customer tenure, changes in purchase intervals, or missing data.

Two residuals should be separated:

**Set-Operational Residual:** the generated query does not implement the intended set or aggregation semantics. Examples include duplicate rows after a join, inappropriate denominators, NULL handling, and incorrect time windows.

**Perspective Discovery Residual:** the system has not identified a useful view or comparison in the first place. Correct execution of an uninformative query does not resolve this residual.

A perspective language could specify the subject, objective, population, metric, baseline, transformation, evidence, and output. A generation-method language could specify how to vary time windows, comparison groups, aggregation levels, and metrics, and how to reject redundant or misleading perspectives.

The native SQL engine remains responsible for query execution. Independent fixtures, expected outputs, and business constraints remain necessary for conformance. A generated perspective must also be assessed for decision relevance; SQL correctness alone cannot establish that value.

This case motivates [SPEC-003](../specs/SPEC-003-Perspective-Representation-Language.md) and [SPEC-004](../specs/SPEC-004-Perspective-Generation-and-Method-Language.md). It illustrates why Language Scaling should extend methods for generating intelligence, not only the vocabulary used to describe existing results.

## 7. Moving agents and native dynamic computation

A language instruction can tell a robot to approach an object, adjust its grip, and stop if resistance increases. The instruction contains meaningful control intelligence. It does not specify every actuator command or guarantee that the next sensor sample will arrive before a safety deadline.

The **Native Dynamic Computation Residual** concerns the gap between a linguistic or structural plan and the time-dependent computation needed to maintain a valid interaction with an evolving environment.

A dynamic system may require state estimation, continuous or discrete transition models, feedback control, uncertainty propagation, and timing constraints. A language model may help choose a controller, explain a failure, or propose a new strategy. A dedicated controller may be better suited to high-frequency feedback. Which division is appropriate depends on latency, reliability, and task requirements.

A state-transition representation can make the boundary explicit:

```yaml
ActionIntent:
  objective: move_object_to_target
  preconditions: [object_identified, path_available]
  state_source: timestamped_sensor_observations
  native_interface: motion_controller
  feedback: [position_error, contact_status]
  stop_conditions: [constraint_violation, stale_state, timeout]
  residuals: [unknown_friction, uncertain_object_pose]
```

This is an illustrative interface, not a validated robot controller. Its value is to separate intent, state, native execution, and feedback. A language extension cannot substitute for unavailable observations or establish a real-time guarantee merely by naming one.

## 8. Formal mathematics and exact computation

An LLM can often explain mathematical definitions, suggest proof strategies, and generate executable algorithms. It can also produce incorrect derivations or plausible but invalid proofs. It is inaccurate to characterize every mathematical response as guessing, just as it is inaccurate to infer a general correctness guarantee from successful examples.

Consider the matrix A = [[1, 2], [3, 4]]. Its determinant is -2, and its inverse is [[-2, 1], [1.5, -0.5]]. Multiplying A by the proposed inverse yields the identity matrix. A language model may recover the inverse formula and compute the result, but the multiplication provides a separate check.

For larger problems, native numerical or symbolic engines may be more appropriate. Exact rational arithmetic, floating-point approximation, and formal proof checking have different semantics. A numerical residual within tolerance is not a formal proof; a proof checked against a specification does not establish that the specification matches the intended real-world problem.

Three residuals deserve separate records:

- **Exact Computation Residual:** an incorrect result or an unmet precision requirement.
- **Formal Conformance Residual:** a violation of the declared logical or mathematical rules.
- **Verification Residual:** a missing or inadequate independent check of the result or assumptions.

Language Scaling can enrich the expression of proof strategies, algorithm selection, assumptions, and verification methods. It does not eliminate the need for native execution or independent checking where these are required.

## 9. World intelligence and grounding

Language carries substantial human knowledge of objects, causal relations, actions, and methods for investigating the world. That stock is a valuable prior, not a live measurement of a particular environment.

A model may know that a cup can contain liquid. It cannot infer with certainty that a particular cup is currently full without relevant evidence. A simulator may predict what happens if the cup tilts, but the prediction depends on its assumptions and state initialization.

World intelligence therefore requires distinctions among general knowledge, object identity, current state, causal dynamics, and actual feedback. Grounding residuals arise when a linguistic claim is not connected to the relevant observation or when the connection is uncertain. State synchronization residuals arise when an otherwise correct representation no longer reflects the current environment.

A subject-driven system can first identify what must be known for its objective, then request only the necessary observations or specialized models. It need not reconstruct the entire environment at maximum resolution. However, selective modeling must include escalation conditions for unexpected events and neglected variables.

The strategic implication is not that language replaces world models. It is that existing linguistic intelligence can help select, initialize, interrogate, and learn from them. The comparative cost and benefit of this approach remain empirical questions, developed in [LMSI-012](LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md) and [LMSI-013](LMSI-013-Selective-World-Modeling-and-World-Model-Ecology.md).

## 10. Granularity and subject-dependent sufficiency

A representation can be accurate at one granularity and insufficient at another. A daily sales total may be adequate for a monthly report but conceal an hourly operational failure. A component-level machine model may suffice for maintenance scheduling but not for stress analysis.

Sufficiency is relative to the subject and objective. The same information can have different value for different subjects, and the same subject may need a different granularity as evidence accumulates.

Granularity control should therefore be an explicit operation: refine, aggregate, change the time window, split an object, or switch the organizational plane. Each operation should preserve provenance and identify what information is lost or newly required.

The objective is not maximal detail. It is the least costly representation that satisfies the task requirements, with a mechanism for escalating when the current representation fails. This principle connects perspective generation, Calling Path intelligence, and selective world modeling.

## 11. Residual localization and intervention selection

A useful residual workflow begins with a failed requirement rather than a preferred remedy. The following proposed routing table illustrates the approach.

| Diagnostic observation | Candidate intervention | Acceptance check |
|---|---|---|
| Required information absent | Request evidence or preserve source data | Required fields supported by observations |
| Information present but ambiguous | Clarify or extend language semantics | Independent interpreters recover intended distinctions |
| Structure encoded but incorrectly recovered | Improve examples, retrieval, or reconstruction method | Structural comparison passes |
| Structure correct but execution fails | Invoke or repair native computation | Reference execution or invariant passes |
| Result correct but perspective unhelpful | Generate alternative perspectives | Subject-specific evaluation improves |
| State stale or feedback missing | Refresh observations or call a dynamic model | Freshness and feedback requirements pass |
| Repair breaks earlier behavior | Roll back or revise the method | Regression suite passes |

Several interventions may be necessary. A system should retain competing explanations when localization confidence is low. For example, an incorrect SQL result could originate in an ambiguous metric definition, a faulty query, or corrupt input data. Repeated prompting alone may not distinguish them.

The intervention should be evaluated against the original requirement and against relevant regressions. Unresolved residuals remain explicit rather than being hidden by a polished final response.

## 12. UTN and residual-driven language growth

Universal Type and Name (UTN) offers a candidate organizational layer for naming residuals, their affected intelligence units, and available repair methods. A name is useful when it resolves to a definition, applicability conditions, evidence, and a callable interface; naming alone does not resolve the underlying problem.

```yaml
ResidualRecord:
  name: Residual.Perspective.Unselected.Temporal
  type: PerspectiveResidual
  affected_unit: Perspective.Temporal.Trend
  requirement: preserve_discoverability_of_reversals
  observed: endpoint_summary_only
  evidence: source_series_available
  localization_confidence: provisional
  candidate_methods:
    - Method.Perspective.Generate.LocalExtrema
    - Method.Perspective.Generate.WindowVariation
  validation: compare_against_source_and_task_rubric
  status: open
```

This conceptual record illustrates how a failure can become an addressable learning object. A recurring residual may motivate a new language unit, a new operator, or a method for generating perspectives. Competing types and uncertain resolutions should be allowed; a universal naming infrastructure need not impose a single uniform taxonomy.

The proposed UTN lexicon is developed in [LMSI-010](LMSI-010-UTN-Based-Growing-Intelligence-Languages.md). Residual records should retain links to evidence and versioned definitions so that later Relay participants can challenge or refine them.

## 13. Language Scaling as targeted boundary expansion

Language Scaling is the deliberate enrichment of the intelligence carried by a language and its associated semantic resources. It is not simply the addition of tokens or terminology.

A residual-driven program can ask which boundary an extension is intended to improve. A precise metric definition may improve representability; examples and typed relations may improve recoverability; executable interfaces may improve operability at the system level; explicit validation protocols may improve verifiability; versioned method definitions may improve evolvability.

These gains must not be conflated. Adding a tool can improve system-level execution without improving the model's internal computational ability. Supplying more facts can improve accuracy without demonstrating a benefit attributable to the representation format. A language extension can even increase ambiguity, maintenance cost, or learning difficulty.

Language Scaling should therefore be evaluated as a multidimensional change in capability and cost. Its objective is not to eliminate every residual through language, but to improve the division of work among language, learning, native computation, and observation.

## 14. Round-trip validation protocol

A proposed validation procedure begins with a reference structure and a task-specific acceptance criterion:

1. Construct or select a reference structure, source data, and expected behaviors.
2. Encode it in ordinary language and in one or more extended representations.
3. Ask independent model sessions to reconstruct the structure without access to the reference implementation.
4. Compare reconstructed types, relations, constraints, and methods with the reference.
5. Execute reconstructed structures in the same native environment where feasible.
6. Compare outputs, invariants, and behavior on held-out cases.
7. Localize residuals and propose targeted repairs.
8. Repeat with versioned changes and regression tests.

Structural equivalence need not require identical serialization. Two programs may implement the same specified behavior; two differently named perspectives may be equivalent for a particular objective. Conversely, identical outputs on a small fixture do not establish general equivalence.

The protocol should record both successes and failures, including abstentions, unresolved ambiguity, tool errors, and resource costs. See [SPEC-006](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md) for the planned conformance interface.

## 15. Controlled experiments and falsification

The following experiments are proposed, not completed.

| Experiment | Comparison | Primary outcomes |
|---|---|---|
| Visual perspective recovery | Selected summary vs full serialization vs perspective language | Recoverable views, false discoveries, token cost |
| SQL perspective generation | Ordinary prose vs information-matched structured language vs generation methods | Query correctness, useful nonredundant views, held-out schema transfer |
| Formal computation | Model-only vs same model with native execution and independent checks | Exactness, constraint violations, verification coverage |
| Dynamic world task | Observation-only learner vs language prior vs structured language and native interfaces | Interaction cost, task success, state errors, transfer |
| Evolution | Unversioned repairs vs versioned residual-driven repairs | Regression failures, repair cost, retained capability |

Where feasible, hold the base model, task distribution, evidence access, and inference budget constant. Report unavoidable differences separately. Use information-matched prose controls to distinguish the benefit of a representation from the benefit of additional knowledge. Separate tool availability from language format through factorial comparisons where practical.

Predefine acceptance criteria and use held-out tasks. For perspective discovery, use independent evaluators and an explicit rubric rather than counting every generated view as useful. For dynamic tasks, distinguish simulated results from real-world evidence. Report uncertainty and variation across runs rather than only favorable examples.

The framework would require revision if its categories do not improve localization over simpler error classifications, if proposed language extensions fail to improve outcomes against matched controls, or if the cost of maintaining them exceeds their task-specific benefit. Negative results should be retained as Relay resources.

## 16. Research boundaries and open questions

The six-boundary framework is not a claim that language intelligence has six natural, exhaustive stages. The residual taxonomy may overlap with established work on semantic parsing, representation learning, formal verification, uncertainty estimation, multimodal learning, database semantics, and control theory. Its proposed contribution is the organization of these distinctions into a residual-driven Language Scaling program. Historical priority and comparative effectiveness require further investigation.

Several questions remain open. Which structural distinctions are most efficiently expressed in natural language, formal languages, or multimodal representations? When does a richer language improve learning rather than burden it? How can perspective coverage be measured without assuming a complete list of valuable perspectives? Which residuals can be localized reliably before expensive execution? How should uncertain types and competing repair methods evolve without fragmenting a shared lexicon?

A further question concerns the capacity of the underlying learner. Better representations may reveal latent capabilities, but may also encounter limits of context, architecture, training, or computation. No result in this paper establishes a universal single-carrier limit or guarantees that language engineering can overcome it.

These questions should be treated as research openings rather than reasons to postpone all engineering. Small, controlled experiments can establish local benefits while leaving larger claims unresolved.

## 17. Conclusion and relay

The breadth of language-mediated intelligence and the existence of language intelligence boundaries are complementary observations. Language can carry structures and methods that exceed the native computational form of its carrier, while still leaving important representation, recovery, execution, grounding, and verification residuals.

The engineering opportunity is to make those residuals explicit, localize them, and select the appropriate intervention. Some call for richer language. Some call for better learning or method generation. Others call for native computation, specialized world models, or new observations. Validated improvements can be organized through UTN and returned to the growing language intelligence stock.

This paper completes the foundational boundary analysis and prepares the transition to [LMSI-007 — Intelligence-Oriented Language Engineering](LMSI-007-Intelligence-Oriented-Language-Engineering.md).

**Do not only scale the learner. Scale the language it learns — and make explicit the intelligence that language alone cannot reliably supply.**

### Repository connections

- [LMSI-002 — Computational Carrier and Target Intelligence Spaces](LMSI-002-Computational-Carrier-and-Target-Intelligence-Spaces.md)
- [LMSI-003 — Natural Language as a Universal Intelligence IR](LMSI-003-Natural-Language-as-a-Universal-Intelligence-IR.md)
- [LMSI-005 — Language-Mediated Metric and Structural Computation](LMSI-005-Language-Mediated-Metric-and-Structural-Computation.md)
- [SPEC-007 — World Intelligence Language and Native Interfaces](../specs/SPEC-007-World-Intelligence-Language-and-Native-Interfaces.md)
- [EX-007 — LLM-Assisted Selective World Modeling Lab](../examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md)
- [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Links to planned artifacts are intentional forward references. The cases are illustrative and the experiments have not been executed. No empirical scaling law or comparative performance claim is established here.
