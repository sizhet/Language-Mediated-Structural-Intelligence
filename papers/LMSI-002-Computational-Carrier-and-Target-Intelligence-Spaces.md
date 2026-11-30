# LMSI-002 — Computational Carrier and Target Intelligence Spaces

**Language-Mediated Structural Intelligence (LMSI)**  
**Subtitle:** Separating Computational Substrate, Linguistic Representation, and Structural Intelligence  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research date:** 2026-11-29  
**Status:** Conceptual framework and testable research proposals  
**License:** Apache-2.0

## Abstract

Large language models (LLMs) implement computation through numerical representations, learned transformations, attention mechanisms, and token prediction. Yet their observable capabilities concern heterogeneous structures: metric comparisons, graphs, rules, causal hypotheses, state transitions, perspectives, and methods. This paper argues that the computational carrier of intelligence should not be identified with the target structure of intelligence. It introduces a three-space analytical framework distinguishing computational carrier space, language-mediated representation space, and target intelligence spaces. Natural language is treated as a broad, imperfect intermediate representation through which accumulated human structural intelligence can become accessible to learned models. The framework distinguishes representation from recovery, execution, verification, and evolution; it explains why numerical computation can support non-Euclidean and non-geometric semantic structures without guaranteeing their faithful recovery. It further motivates Language Scaling: deliberately expanding the structural and methodological content of the languages available to AI. The proposed distinctions are conceptual, while claims about improved performance, learning efficiency, and capacity require controlled experiments.

**Keywords:** computational carrier, target intelligence space, language IR, structural intelligence, Language Scaling, LLM, structural recovery, native computation, UTN, residual

## 1. Starting from the Familiar Explanation

A familiar explanation of LLM intelligence begins with tokenization, embeddings, Transformer layers, and next-token prediction. These mechanisms are indispensable to understanding how contemporary autoregressive language models operate. Their success, however, leaves an additional explanatory question: why does learning linguistic sequences support useful behavior in domains whose native structures are so different from linguistic sequences?

Consider a technician teaching an apprentice to diagnose a machine. The technician says that increasing vibration relative to a historical baseline, together with rising temperature and a change in sound, may justify checking lubrication before replacing a bearing. The apprentice is not merely learning a sequence of words. The instruction communicates a baseline comparison, temporal changes, evidence combination, a conditional hypothesis, an ordered diagnostic method, and a stopping or escalation decision.

An LLM exposed to such instructions may recover some of those structures. It may also omit a condition, confuse a correlation with a cause, or invent a measurement. The distinction between the language and the intelligence expressed through it is therefore essential both to explaining capability and to locating failure.

This paper does not replace the computational explanation of LLMs. It adds an explanatory layer concerning what their computation can represent, recover, and use.

## 2. The Three-Space Framework

![Computational carrier and intelligence spaces](../figures/Fig-001-Computational-Carrier-and-Intelligence-Spaces.png)

*Figure 1. Conceptual separation of computational carrier, linguistic representation, and target intelligence spaces. The interfaces are generally context-dependent and lossy; the diagram does not assert a bijection.*
*The containing relations in the figure are conceptual.*

| Space | Primary concern | Illustrative contents |
|---|---|---|
| Computational Carrier Space (CCS) | How computation is implemented | Token IDs, embeddings, activations, tensors, attention, learned transformations |
| Language Representation Space (LRS) | How intelligence is communicated | Natural language, technical vocabulary, DSLs, structured descriptions, method expressions |
| Target Intelligence Space (TIS) | What structure or capability a task requires | Graphs, metrics, constraints, rules, state transitions, perspectives, methods |

The term *space* is used here in a broad organizational sense. A TIS need not be a vector space, a metric space, or even a single mathematical object. It may be a family of typed structures and operations with task-dependent equivalence criteria.

The three spaces are analytical roles, not necessarily separate physical modules. A learned representation may encode aspects of a target structure internally, while a structured language may itself be executable. The distinction remains useful because the correctness criteria of each role differ.

## 3. Computational Carrier Space: Necessary but Not Sufficient as an Explanation

Transformer computation operates on numerical arrays. Attention commonly uses scaled dot products followed by normalization, while feed-forward layers and nonlinear transformations modify representations. These operations are not reducible to nearest-neighbor search in a fixed Euclidean embedding space. Positional information, contextual transformations, learned parameters, and decoding all matter.

It is reasonable to describe many internal representations as vectors in finite-dimensional real coordinate spaces. It is not reasonable to infer from this alone that the model can only express Euclidean relations, or that its semantic organization is globally Euclidean.

A graph can be encoded in a matrix; a Boolean formula can be encoded as a string; a program can be encoded as bytes. None of these encodings makes graph reachability, logical entailment, or program execution identical to ordinary geometric proximity. Likewise, a numerical carrier may encode or approximate structures with different native operations.

The reverse inference is equally invalid: because a structure is encodable in a numerical carrier, a particular trained model does not necessarily learn it, generalize it, or execute its operations reliably. Expressive possibility, learned capability, and operational correctness are separate questions.

## 4. Language Representation Space: The Missing Explanatory Layer

Human language already mediates the transfer of intelligence across individuals, generations, and disciplines. It can express objects, comparisons, conditional rules, procedures, counterexamples, goals, and methods for discovering new methods.

A technical instruction such as “compare each region with its own seasonal baseline, then investigate the largest unexplained deviations” communicates more than a descriptive statement. It specifies a grouping operation, a baseline-selection rule, a comparison, a ranking criterion, and a subsequent investigative method.

Language can therefore serve as an intermediate representation (IR) between heterogeneous target structures and a general-purpose learner. Its breadth is remarkable, but its fidelity is conditional. Shared context, conventions, diagrams, demonstrations, and formal notation often supply information that prose leaves implicit.

LMSI uses *universal intelligence IR* as an aspirational description of this cross-domain mediation, not as a claim that every possible structure can be encoded losslessly in ordinary language. See [LMSI-003](LMSI-003-Natural-Language-as-a-Universal-Intelligence-IR.md).

## 5. Target Intelligence Spaces and Their Native Operations

| Target space | Representative structure | Native operation or correctness criterion |
|---|---|---|
| Metric and scoring | Measurements, baselines, weighted criteria | Comparison, aggregation, calibrated scoring |
| Relational and graph | Nodes, edges, typed relations | Traversal, reachability, dependency analysis |
| Logical and rule | Predicates, premises, exceptions | Entailment, consistency, counterexample checking |
| State and evolution | States, deltas, transitions | State update, rollback, constraint preservation |
| Subject and perspective | Subject, goal, selected objects and metrics | Relevance, decision value, perspective transformation |
| Method and calling path | Preconditions, operators, branches | Execution, adaptation, failure localization |
| Spatial and dynamic | Geometry, trajectories, physical state | Simulation, prediction, feedback control |
| Meta-intelligence | Methods for generating or revising methods | Search, evaluation, falsification, controlled evolution |

These categories overlap. A diagnostic method may combine a graph, scoring rules, and state transitions. The framework does not require forcing all intelligence into one universal representation or one type hierarchy.

A strict mathematical metric requires non-negativity, identity of indiscernibles, symmetry, and the triangle inequality. Many useful scoring functions, asymmetric relations, and subject-dependent comparisons do not satisfy these axioms. LMSI therefore distinguishes metric spaces in the mathematical sense from broader structural intelligence spaces.

## 6. A Formal Sketch of the Interfaces

Let `T` denote a target structure, `L` a linguistic representation, `C` the relevant computational state, and `k` the available context. Let `g` denote a subject goal or task.

```text
T -- express(T, k, g) --> L
L -- encode/process(L, k) --> C
C -- decode/reconstruct(C, k, g) --> T_hat
T_hat -- native_execute(T_hat, input) --> result_hat
```

The reconstructed structure `T_hat` may be explicit, such as a graph or executable program, or operationally inferred from behavior. Behavioral success alone does not establish that the model internally uses a particular representation.

Define a task-specific structural discrepancy `D_g(T, T_hat)` and an operational discrepancy `D_op(result, result_hat)`. These need not be mathematical distances. They may be vectors of missing nodes, incorrect edges, violated constraints, incorrect outputs, and unrepresented perspectives.

A useful research objective is to reduce both discrepancies under explicit resource constraints. Neither low linguistic reconstruction error nor fluent output guarantees low operational discrepancy.

The expression and reconstruction interfaces are generally many-to-many. Different texts can express equivalent structures, and one text can admit several plausible interpretations. Context and subject goals can change which distinctions matter. Consequently, LMSI does not assume a one-to-one or onto mapping between natural language and target intelligence.

## 7. Worked Example: Recovering a Diagnostic Structure

Consider the following illustrative instruction, not a validated maintenance procedure:

> If vibration increases relative to the machine's own baseline and temperature rises, investigate lubrication. If the sound changes but temperature remains stable, inspect other plausible causes before concluding that lubrication is responsible.

A candidate structured representation is:

```yaml
name: Diagnostic.BaselineEvidence
subject: MaintenanceEngineer
object: Machine
observations:
  - VibrationDelta
  - TemperatureDelta
  - SoundChange
baseline: HistoricalSelf
rules:
  - when: [VibrationIncrease, TemperatureIncrease]
    propose: InspectLubrication
  - when: [SoundChange, TemperatureStable]
    propose: ExploreAlternativeCauses
constraints:
  - DoNotTreatEvidenceAsConfirmedCause
residuals:
  - ThresholdsUnspecified
  - SensorReliabilityUnknown
  - AlternativeCausesUnenumerated
```

The YAML exposes some intelligence that was implicit in prose. It also makes missing information easier to locate. It does not establish physical correctness or authorize a maintenance action. A domain-specific validation process remains necessary.

The example illustrates three different achievements: recognizing the relevant structure, expressing it explicitly, and obtaining reliable native behavior. Each deserves its own evaluation.

## 8. Worked Example: SQL and the Perspective Residual

A relational database can execute a query comparing revenue across regions. But selecting that comparison as a useful perspective is a different intelligence task from executing the query.

```text
Subject objective: Detect emerging regional performance divergence.
Perspective: Compare each region with its own historical baseline.
Generation method: Vary the baseline, time window, grouping, or metric.
Native execution: Compile validated perspective into SQL.
Evaluation: Check correctness, redundancy, and decision relevance.
```

The computational carrier may be an LLM; the representation may be prose or a perspective DSL; the target spaces include relational operations, subject-dependent evaluation, and method generation. SQL execution supplies a native operational check, but query correctness does not prove that a perspective is valuable.

The example motivates the distinction between an intelligence representation language and an intelligence generation language. See [LMSI-008](LMSI-008-Intelligence-Representation-and-Generation-Languages.md) and [SPEC-003](../specs/SPEC-003-Perspective-Representation-Language.md).

## 9. Six Capability Boundaries

| Capability | Question | Typical residual |
|---|---|---|
| Describability | Can the intelligence be discussed in language? | Missing concepts or observations |
| Representability | Can a sufficiently faithful representation be constructed? | Ambiguity, omitted relations, granularity loss |
| Recoverability | Can a learner reconstruct the intended structure? | Incorrect bindings, missing constraints |
| Operability | Can the intended operations be executed reliably? | Arithmetic, logic, or state-transition errors |
| Verifiability | Can correctness be independently checked? | Missing oracle, evidence, or conformance criteria |
| Evolvability | Can the structure or method be improved and governed? | Unvalidated deltas, regressions, provenance loss |

These are analytical dimensions, not mandatory sequential stages. A system may execute an operation without explaining it well, or describe a method without executing it. A native tool may improve operability while leaving perspective selection unresolved.

The distinctions prevent a common category error: interpreting a model's ability to describe a computation as proof that it can perform that computation correctly. See [LMSI-006](LMSI-006-Language-Intelligence-Boundaries-and-Residuals.md).

## 10. Reinterpreting Intelligence Recovery and Spillover

The three-space framework motivates several distinct candidate mechanisms of LLM capability:

- **Recovery:** reconstructing intelligence already expressed in learning resources.
- **Reconstruction:** assembling an explicit structure from distributed or incomplete expressions.
- **Integration:** combining structures from several sources or domains.
- **Transfer:** adapting a structure or method to a different task.
- **Spillover:** useful capabilities arising beyond the directly targeted learning task.

These mechanisms may coexist and are not mutually exclusive. A novel output is not by itself proof of novel intelligence, and a familiar output is not proof of memorization. Distinguishing mechanisms empirically requires controlled training or evaluation conditions, provenance where available, and held-out tasks.

The framework suggests that some capabilities attributed broadly to emergence or spillover may be better explained in part by the recovery and integration of accumulated human intelligence. This is an explanatory hypothesis, not an estimate of how much intelligence each mechanism contributes. See [LMSI-004](LMSI-004-Intelligence-Recovery-Reconstruction-and-Spillover.md).

## 11. Language Scaling as an Engineering Consequence

If the representation space mediates access to target intelligence, then it becomes an engineering variable rather than merely a passive training resource.

**Language Scaling** denotes the proposed expansion of the structural, operational, methodological, generative, and evolutionary intelligence available through language. It is not simply an increase in vocabulary size or corpus volume.

A language extension might make a previously implicit operator explicit, give a reusable method a stable name, preserve a missing perspective, or encode the conditions under which a method should be generated or revised.

```text
Existing target intelligence
    -> identify representation or recovery residual
    -> design a language extension
    -> expose it to the learner
    -> recover and call the target structure
    -> validate through native computation
    -> revise the language and method
```

This loop may be implemented through context, retrieval, structured interfaces, fine-tuning, or continued pretraining. These mechanisms must be distinguished experimentally: supplying an external definition is not evidence of persistent parameter learning.

Language Scaling is complementary to parameter, data, and compute scaling. No quantitative scaling law is claimed here. See [LMSI-007](LMSI-007-Intelligence-Oriented-Language-Engineering.md) and [LMSI-011](LMSI-011-LLM-NX-and-Intelligence-Oriented-Language-Scaling.md).

## 12. UTN and the Organization of Target Intelligence

Universal Type and Name (UTN) offers a candidate interface between linguistic units and target intelligence structures. A type can describe a family of structures or methods; a name can address a particular unit and version. Resolution may return definitions, applicability conditions, native interfaces, and validation requirements.

For example, `Perspective.Temporal.Divergence` could address a reusable perspective-generation method rather than merely label a topic. The unit could be composed with other methods and tested in multiple domains.

UTN does not make naming equivalent to intelligence. Ambiguous names, competing types, uncertain mappings, and unresolved structures must remain explicit. Universal organization should support interoperability without requiring uniform semantics or a single hierarchy.

See [LMSI-010](LMSI-010-UTN-Based-Growing-Intelligence-Languages.md) and [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md).

## 13. Native Computation and World Intelligence

The distinction between carrier and target spaces also clarifies the role of world models. Language can communicate physical constraints, causal hypotheses, and methods of observation, but cannot supply all missing measurements or replace real interaction. Continuous dynamics, sensor feedback, and embodied skills may require specialized learned models, simulators, or control systems.

A general language model can help select, configure, and interpret such systems without being their sole computational carrier. Conversely, native world computation can generate evidence that improves linguistic representations and methods.

This motivates an ecology of cooperating carriers and target structures rather than an assumption that one model must execute every operation. The preferred engineering strategy is conditional: inherit useful existing intelligence, localize residuals, and introduce specialized computation where it produces measurable value. See [LMSI-012](LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md).

## 14. Bottom-Up Validation Protocol

A first experiment should use a small set of explicitly defined scoring trees, rule graphs, and perspective-generation methods. Each source structure should have a reference implementation or independently checkable expected behavior.

| Condition | Representation supplied to the same base model |
|---|---|
| A | Ordinary natural-language description |
| B | Information-matched detailed prose |
| C | Structured language extension with explicit operators |
| D | C plus UTN resolution and reusable method definitions |

Use held-out structures and tasks, multiple prompt paraphrases, repeated runs, and matched tool access. Report token and computation budgets; where information matching and token matching conflict, report both comparison regimes separately. Keep reference outputs hidden from the reconstruction process. For D, ablate UTN and method definitions separately to avoid attributing their combined effect to language syntax alone.

Evaluate:

- Structural fidelity: typed nodes, edges, parameters, and constraints recovered.
- Operational fidelity: agreement with reference execution on normal and adversarial inputs.
- Perspective retention: preservation of task-relevant distinctions and alternatives.
- Transfer: success on unseen structures and schemas.
- Resource cost: tokens, latency, tool calls, human correction, and language maintenance.
- Residual localization: accuracy of identified omissions, ambiguity, and unsupported claims.

Predefine scoring and equivalence criteria. Use exact matching only where canonical representations exist; otherwise use behavioral tests and blinded structural review. Record failures as first-class outputs. No experimental results are asserted in this paper.

See [SPEC-006](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md), [EX-002](../examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md), and the [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 15. Claims, Falsification, and Open Residuals

| Claim | Status | Challenge or validation route |
|---|---|---|
| Carrier and target structures are analytically distinct (C-001) | Conceptual distinction | Test whether the distinction improves failure localization and interface design |
| Language mediates heterogeneous structural intelligence (C-002, C-005) | Conceptual and motivating observations | Identify domains where representation is insufficient or context-dependent |
| LLM capability partly reflects intelligence recovery (C-003, C-004) | Explanatory hypothesis | Compare memorization, reconstruction, transfer, and alternative explanations |
| Language extensions can improve structural recovery (H-001) | Untested empirical hypothesis | Information-matched controls and held-out tasks |
| Language extensions can yield net intelligence dividends (H-004) | Untested empirical hypothesis | Include design, learning, resolution, execution, and maintenance costs |
| Native interfaces can improve conformance (H-009) | Untested engineering hypothesis | Compare matched tool access and independent verification |

A negative result is informative. If structured language provides no improvement over information-matched prose, the proposed representation advantage is weakened for that task. If improvements disappear on unseen structures, transfer claims must be narrowed. If maintenance and interpretation costs exceed benefits, the net dividend may be negative.

The single-carrier capacity hypothesis remains open. Numerical representation does not establish either unlimited practical capability or an imminent capacity ceiling. Such claims require explicit task classes, resource budgets, model families, and empirical or theoretical bounds.

## 16. Related Research and Positioning

This framework is adjacent to established work on representation learning, programming languages, knowledge representation, semantic parsing, neuro-symbolic systems, and model-based reasoning. The distinction between implementation and represented content is not claimed as a new general discovery. The proposed LMSI contribution is its use as a unified research interface connecting LLM reinterpretation, language engineering, method learning, UTN organization, native computation, and residual-driven evolution.

Foundational orientation references include:

- Vaswani et al. (2017), *Attention Is All You Need*, NeurIPS. https://arxiv.org/abs/1706.03762
- Bengio, Courville, and Vincent (2013), *Representation Learning: A Review and New Perspectives*, IEEE TPAMI. https://doi.org/10.1109/TPAMI.2013.50
- Marr (1982), *Vision: A Computational Investigation into the Human Representation and Processing of Visual Information*, W. H. Freeman. The distinction among computational, algorithmic, and implementational explanations is relevant, but is not identical to the LMSI three-space framework.

These are orientation references, not a comprehensive literature review or a novelty determination. Further comparison belongs in [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md).

## 17. Conclusion and Relay

The numerical carrier of a language model is not the same thing as the intelligence it may represent. Language mediates access to a heterogeneous stock of human structures and methods, but recovery, execution, verification, and evolution each introduce their own boundaries.

This distinction changes the research question. Rather than asking only how to scale the learner, we can ask how to improve the language through which the learner encounters intelligence, how to connect that language to native operations, and how to preserve the residuals that guide further learning.

A reader can begin a Relay by choosing one familiar domain, identifying a structure that ordinary prose communicates imperfectly, designing a small language extension, and testing it against information-matched prose with the same base model. The result may support, refine, or falsify a local Language Scaling hypothesis.

**Do not only scale the learner. Scale the language it learns.**

---

**Reading path:** [LMSI-001](LMSI-001-Reinterpreting-the-Intelligence-of-LLMs.md) → LMSI-002 → [LMSI-003](LMSI-003-Natural-Language-as-a-Universal-Intelligence-IR.md) → [LMSI-004](LMSI-004-Intelligence-Recovery-Reconstruction-and-Spillover.md).

**Repository navigation:** [README](../README.md) · [START-HERE](../START-HERE.md) · [Claims registry](../research/STRUCTURAL-CLAIMS-REGISTRY.md) · [Open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md)

*Repository-relative links and the figure reference follow the planned v0.1.0 structure; their targets may not yet exist during incremental authoring.*
