# LMSI-001 — Reinterpreting the Intelligence of LLMs

## From Language-Mediated Intelligence Recovery to Language Scaling

**Research program:** Language-Mediated Structural Intelligence (LMSI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research date:** 2026-11-29  
**Status:** Conceptual research and engineering proposal; empirical validation pending  
**License:** Apache-2.0

> Do not only scale the learner. Scale the language it learns.

## Abstract

Large language models (LLMs) are commonly explained through their computational architecture, next-token prediction objectives, training data, and scaling behavior. These explanations are indispensable, but they leave an important complementary question: what intelligence is already embedded in the language being learned? Human language carries accumulated knowledge of heterogeneous structures, operations, perspectives, rules, methods, and methods for generating new methods. Learning language may therefore recover, reconstruct, integrate, and transfer portions of this accumulated intelligence, rather than producing every capability as a wholly new consequence of prediction.

Language-Mediated Structural Intelligence (LMSI) distinguishes the computational carrier, the language-mediated representation, and the target intelligence structure. This distinction motivates Intelligence-Oriented Language Engineering (IOLE): deliberately designing language extensions that expose structural and methodological intelligence to AI learners. We call the resulting proposed dimension of capability growth **Language Scaling**. Universal Type and Name (UTN), native computation, method learning, and explicit residual management provide candidate mechanisms for organizing and validating such extensions. The same perspective motivates an incremental approach to world intelligence that inherits existing LLM capabilities while selectively integrating specialized world models and grounded interaction. This paper establishes the conceptual framework, its limits, and a falsifiable research agenda rather than claiming a demonstrated scaling law.

**Keywords:** Language Scaling, structural intelligence, large language models, intelligence recovery, artificial intelligence languages, method learning, UTN, world model ecology, collective learning.

## 1. Begin Where the Reader Is

A reader familiar with contemporary AI may reasonably explain LLM capabilities through embeddings, Transformer layers, attention, next-token prediction, and the scaling of parameters, data, and computation. LMSI does not discard these explanations. They describe essential mechanisms by which models learn and generate.

Yet an explanatory residual remains. Why can a system trained on linguistic sequences discuss mechanical diagnosis, database analysis, mathematical reasoning, strategic decisions, and unfamiliar combinations of methods? Why do some of these capabilities transfer while others fail when exact computation or grounded feedback is required?

One answer is that prediction induces useful internal representations. Another is that capabilities spill over from the training task. Both are plausible and compatible with LMSI. But consider a complementary question before introducing another architectural explanation:

**What was already present in the language before the model learned it?**

This question changes the research starting point. The intelligence of the learner and the intelligence carried by its learning material must be investigated together.

## 2. Rediscovering the Intelligence of Language

Consider an experienced engineer teaching an apprentice to diagnose a machine. The engineer explains that rising temperature relative to a historical baseline, a sharper sound, and changing vibration may jointly suggest a developing fault. The apprentice is instructed to inspect lubrication first, compare alternative explanations, and avoid treating a single weak signal as decisive.

No explicit high-dimensional metric space is required in the conversation. Nevertheless, the instruction conveys baseline selection, temporal differences, evidence aggregation, conditional reasoning, competing hypotheses, inspection priority, and a diagnostic method.

Language is not merely describing a machine. It is transmitting a way of investigating the machine.

The distinction matters when an LLM learns many such descriptions. Its training material contains not only linguistic regularities but also human attempts to encode structural relationships and procedures. The extent to which the model recovers these structures is an empirical question; the existence of such learning material is the motivating observation.

The same reasoning applies to a teacher explaining a proof, an analyst explaining a database perspective, or a craftsperson describing how to recognize and correct a failure. Language can communicate intelligence whose native execution is not itself linguistic.

## 3. Three Spaces, Not One

LMSI distinguishes three analytical layers.

| Layer | Role | Examples |
|---|---|---|
| Computational carrier | Implements learning and inference | Tensors, embeddings, attention, nonlinear transformations |
| Language-mediated representation | Encodes and communicates intelligence | Natural language, technical vocabulary, structured expressions, DSLs |
| Target intelligence structure | The structure or operation being represented | Graphs, metrics, rules, state transitions, methods, perspectives |

A vector-based computational carrier does not imply that the target intelligence is restricted to Euclidean geometry. Nor does successful linguistic expression establish that the target operation has been faithfully implemented. Transformer computation itself involves more than Euclidean similarity.

A graph may be serialized into text; a procedure may be described in sentences; a state transition may be expressed as a rule. In each case the representation can preserve some properties and lose others. The relevant research question is which properties survive encoding, learning, reconstruction, and execution.

![Computational carrier and intelligence spaces](../figures/Fig-001-Computational-Carrier-and-Intelligence-Spaces.png)

*The containing relations in the figure are conceptual.*

## 4. Language as a Broad Intelligence Intermediate Representation

LMSI proposes treating language as a broad, extensible intelligence intermediate representation (IR). The word universal denotes an aspiration toward cross-domain coverage, not a proof that every structure is losslessly expressible in natural language.

Language can convey objects and relationships, comparison and scoring, constraints and logical rules, temporal changes, subject-dependent perspectives, and calling paths. It can also convey how to generate, select, evaluate, or revise these structures.

The IR is often ambiguous, context-dependent, selective, and incomplete. A diagram may preserve spatial relationships that prose omits. A database engine may compute a set operation that a linguistic description only specifies. A controller may require timing and feedback unavailable in a static instruction.

Accordingly, representation quality should be assessed through structural coverage, semantic fidelity, recoverability, operational fidelity, context dependence, and explicit residuals. No assumption of a one-to-one mathematical correspondence between sentences and intelligence structures is required.

![Language as an intelligence IR](../figures/Fig-002-Language-as-a-Universal-Intelligence-IR.png)

## 5. Distinguishing Sources of LLM Capability

LMSI proposes a mechanism taxonomy rather than a chronological sequence of model development.

| Mechanism | Working interpretation |
|---|---|
| Intelligence recovery | Recover intelligence already encoded in learning material |
| Structural reconstruction | Reassemble a structure from incomplete or distributed expressions |
| Intelligence integration | Combine complementary structures or methods |
| Intelligence transfer | Apply a recovered structure or method in a different context |
| Intelligence generation and spillover | Produce capabilities or useful structures beyond directly specified learning tasks |

These mechanisms can overlap. A novel answer may combine recovered methods with genuine new composition. Observing a successful answer does not identify its mechanism or prove novelty. Training provenance, controlled tasks, held-out compositions, and behavioral tests are needed to distinguish explanations.

This taxonomy complements the earlier SI research direction on intelligence spillover. It prevents us from attributing every apparently surprising capability to emergence when substantial intelligence may already be present in the learning material.

![Recovery and spillover](../figures/Fig-003-Intelligence-Recovery-and-Spillover.png)

## 6. The Boundary Between Expression and Intelligence Execution

LMSI distinguishes six capability dimensions. They are analytical dimensions, not necessarily a strict developmental ladder.

| Dimension | Question |
|---|---|
| Describability | Can the intelligence be described? |
| Representability | Can its relevant structure be encoded? |
| Recoverability | Can a learner reconstruct that structure? |
| Operability | Can the intended operation be performed reliably? |
| Verifiability | Can correctness and applicability be checked? |
| Evolvability | Can the structure or method be revised from evidence? |

An LLM may explain matrix inversion without reliably computing every inverse. It may describe a trajectory without preserving all spatial and temporal relationships. It may generate SQL without discovering the most valuable business perspective or guaranteeing query correctness.

Important residual classes include representation loss, structural recovery failure, unselected perspectives, granularity mismatch, operational error, dynamic state mismatch, grounding failure, conformance failure, verification gaps, and evolution failure.

These residuals are not all model defects of the same kind. Some call for better language; some for improved learning; others for native computation, observation, or independent verification. Localization should precede intervention.

![Capability boundaries](../figures/Fig-004-Language-Intelligence-Capability-Boundaries.png)

## 7. The Engineering Leap: Why Not Design the Language?

Once language is recognized as a carrier of intelligence, an additional engineering variable becomes visible.

Instead of improving only the learner, we can also improve what the learner learns.

Intelligence-Oriented Language Engineering (IOLE) is the proposed practice of designing language extensions that make useful intelligence structures, operations, methods, applicability conditions, and residuals easier to express, learn, recover, and validate.

This is not a claim that domain-specific languages, formal notation, ontologies, or controlled natural languages are new inventions. LMSI asks how these and related techniques can be systematically organized around measurable intelligence growth in LLM-centered systems, including the learning of generation methods and the evolution of the language itself.

A useful extension need not replace natural language or require a new tokenizer. It may begin as a small vocabulary, structured schema, example library, or external lexicon. Its value depends on demonstrated capability improvement, not syntactic novelty.

## 8. From Representing Perspectives to Generating Them

Consider SQL. A query can compute revenue by region, but the choice to compare regions, examine divergence, change the baseline, or investigate a previously unselected customer segment is a distinct intelligence task.

A perspective representation language might express:

```yaml
perspective: RegionalRevenueDivergence
subject: BusinessAnalyst
purpose: Discover meaningful regional differences
object: Region
metrics: [Revenue, RevenueDelta]
baselines: [HistoricalSelf, PeerGroup]
operations: [Compare, Rank, DetectDivergence]
outputs: [RankedRegions, Evidence, Residuals]
```

A generation method language might additionally express:

```yaml
method: GenerateAlternativePerspectives
inputs: [ExistingPerspective, AvailableMetrics, SubjectObjective]
transformations:
  - ChangeBaseline
  - ChangeTimeWindow
  - ChangeGranularity
  - ChangeGrouping
  - ReverseComparison
criteria: [DecisionValue, EvidenceStrength, Novelty, Cost]
validation: [SchemaCompatibility, NativeQueryExecution]
```

These are illustrative expressions, not normative specifications. The first represents an intelligence instance. The second represents a method for generating candidate intelligence instances. Native SQL execution and independent evaluation remain necessary.

This is the central transition from intelligence representation language to intelligence generation language. A further extension can express how to revise generation methods after failure. The learner can then be exposed not only to solutions, but also to reusable ways of discovering solutions.

![SQL perspective and generation languages](../figures/Fig-006-SQL-Perspective-and-Generation-Languages.png)

## 9. Language Scaling: A Proposed Dimension of Intelligence Growth

**Language Scaling is the deliberate expansion and improvement of the structural, operational, methodological, generative, and evolutionary intelligence carried by languages available to an AI learner.**

| Scaling dimension | Primary intervention |
|---|---|
| Parameter scaling | Model capacity |
| Data scaling | Quantity, diversity, and coverage of learning material |
| Compute scaling | Training or inference resources |
| Language Scaling | Intelligence representation and generation resources |

These dimensions interact; they are not mathematically independent. Language Scaling is not simply more tokens, vocabulary, or grammar. It may change data composition, training requirements, retrieval cost, or inference behavior.

The proposed Language Extension Intelligence Dividend (LEID) is the measurable capability difference attributable to a language extension under a specified comparison protocol. For a task metric Q, a basic contrast is:

`LEID_Q = Q(extended language condition) - Q(matched baseline condition)`

The protocol must report the model, information available, examples, token budget, tool access, evaluation tasks, and costs. Accuracy, transfer, verification, and cost should normally be reported separately rather than collapsed into an arbitrary scalar.

Our bilingual Chinese-English SI research practice motivates this hypothesis: specialized vocabulary can compress complex ideas into reusable addresses. It is an observation, not a controlled demonstration of LEID or evidence of model weight updates.

Language Scaling is a proposed research dimension, not an established quantitative scaling law. Structural Intelligence Density, capacity limits, and structural completeness thresholds remain open hypotheses.

![Language extension intelligence dividend](../figures/Fig-007-Language-Extension-Intelligence-Dividend.png)

## 10. UTN and the Growing Intelligence Lexicon

Universal Type and Name (UTN) offers a candidate organization mechanism for artificial intelligence languages. A language unit may identify a metric, operation, perspective, rule, method, or generation method through a stable name and an evolving type definition.

A UTN-based intelligence lexicon may associate a unit with semantics, inputs, outputs, applicability, native interfaces, evidence, confidence, provenance, and residuals. Simple units should remain simple; richer units may carry executable or evaluative interfaces.

A name is not a capability. A type declaration is not proof of equivalence. Resolution must account for version, context, ambiguity, and incompatible definitions. Multiple type memberships and competing low-confidence definitions should remain possible.

The proposed UTN–Language Co-Evolution hypothesis is bidirectional: language extensions supply candidate types and methods to UTN, while UTN improves the organization, addressability, composition, and transfer of language units. Native validation and explicit residuals govern admission and revision.

Universal does not mean uniform. Different domains may retain different languages and native computational structures while sharing interoperable semantic addresses.

## 11. LLM NX: Incremental Extension Rather Than Mandatory Replacement

The following labels describe conceptual capability-extension layers, not measured performance multipliers or required model generations.

| Layer | Emphasis |
|---|---|
| LLM 1X | Recover intelligence from existing natural and technical language |
| LLM 2X | Add explicit structural and perspective languages |
| LLM 3X | Add generation methods and transferable method languages |
| LLM 4X | Add evaluation, falsification, and evolution languages |
| LLM NX | Sustain an open ecology of growing languages and intelligence units |

An extension can initially be supplied through context, retrieval, tools, or external method libraries. Persistent learning through fine-tuning or continued pretraining is a separate engineering choice. Context-conditioned performance should not be confused with durable parameter learning.

The strategic principle is to preserve useful existing intelligence while selectively addressing residuals. It does not rule out future changes to model architecture or specialized learning carriers.

## 12. Repositioning World Models

World intelligence is not absent from LLMs: language contains substantial human knowledge about objects, relationships, causal explanations, actions, and methods. That knowledge is incomplete, sometimes wrong, and not equivalent to grounded predictive or control capability.

LMSI distinguishes world knowledge, world structural representation, world dynamics and simulation, and grounded interaction. These are complementary functions that may require different learning resources and native engines.

Rather than treating world models as necessarily replacing LLMs, LMSI proposes comparing alternative acquisition pathways: environment-first learning, language-informed learning, and hybrid systems using artificial world languages, UTN, specialized models, and feedback.

The World Intelligence Relearning Cost hypothesis asks whether existing linguistic knowledge and methods can reduce the samples, interactions, and computation needed to acquire particular world capabilities. Negative transfer and incorrect priors must also be measured.

Subject-Driven Selective World Modeling proposes selecting objects, state variables, model granularity, and dynamics according to the task, risk, evidence, and residuals. World Model Ecology proposes organizing multiple specialized models rather than requiring one model to implement all world computations.

Specialized world models may be superior for continuous dynamics, perception, or real-time control. Language cannot manufacture missing observations. The proposed incremental strategy is therefore a resource-allocation hypothesis, not a universal ranking of architectures.

![World intelligence pathways](../figures/Fig-010-LLM-Extension-and-World-Model-Pathways.png)

## 13. SI and LLM: Bidirectional Intelligence Resources

Structural Intelligence research can contribute in three forms: native executable computation, language-mediated learning resources, and UTN-addressable intelligence units. Conversely, LLMs can propose structural patterns, candidate rules, methods, language extensions, and residual localizations for SI systems to evaluate.

Scoring trees, constrained delta evolution, calling paths, world entity representations, and growing rule structures are candidate resources. Their existence does not establish that language-mediated learning of them will improve performance; that is a central experimental question.

The intended architecture is neither an LLM-only system nor a fixed symbolic wrapper. It is a potentially co-evolving organization of heterogeneous intelligence carriers, explicit interfaces, independent validation, and collective relay.

## 14. A Minimal Falsifiable Research Program

Begin with a fixed base model and lightweight tasks. Do not require new model training before testing the central proposition.

### 14.1 Language-to-structure round trip

Construct a reference scoring tree or rule graph. Encode it in natural language and in a structured extension. Ask independent model sessions to reconstruct it. Compare structural properties and execute both reconstructions on held-out cases, including counterexamples. Record losses rather than silently repairing them.

### 14.2 SQL perspective and method learning

Use a small database with held-out schemas and analyst objectives. Compare the following conditions:

| Group | Available resources |
|---|---|
| A | Ordinary task language and SQL |
| B | Detailed natural language with matched substantive information |
| C | Structured perspective language |
| D | Perspective language plus generation methods |
| E | D plus UTN resolution and native verification feedback |

Match model version, task distribution, examples, and resource budgets where feasible. Report unavoidable differences. Add a natural-language generation-method control matched to D and a tool-access control matched to E to isolate language form from added methods and verification. Randomize task order, repeat trials, and use blinded or deterministic scoring where possible.

Measure structural fidelity, SQL correctness, nonredundant useful perspectives, transfer, residual discovery, token use, latency, and validation cost. Use independent task-specific criteria for decision relevance.

### 14.3 World intelligence acquisition

In a small simulated environment, compare environment-only learning, LLM-informed learning, structured world language, and hybrid native-model learning. Measure interactions, prediction error, task success, safety constraint violations, transfer, and total resource cost. Separate prior knowledge advantages from language-format effects.

### 14.4 Failure criteria

The central proposal is weakened if information-matched natural language consistently performs as well as or better than the extension, if gains disappear on held-out tasks, or if maintenance and execution costs outweigh the gains. A useful result may be domain-specific rather than universal. Publish negative findings and unresolved residuals.

## 15. Claims and Evidence Discipline

| Claim family | Current status |
|---|---|
| Carrier, representation, and target distinction | Analytical framework |
| Language carries heterogeneous human intelligence | Motivating observation and structural analysis |
| Recovery contributes to LLM capabilities | Explanatory hypothesis; mechanism attribution requires evidence |
| IOLE and UTN lexicon | Proposed engineering interfaces |
| LEID and Language Scaling | Testable capability-growth hypotheses |
| LLM NX | Conceptual extension roadmap |
| Selective world modeling and model ecology | Proposed architecture and resource strategy |
| Language–intelligence co-evolution | Research hypothesis |

No controlled experiment or independent replication is reported in this paper. Related work in formal languages, DSLs, ontologies, semantic parsing, program synthesis, tool learning, neuro-symbolic systems, and world models must be examined before asserting novelty or comparative superiority.

## 16. Cognitive Path Relay: An Invitation to the Reader

The research path of this paper is itself part of the contribution. We began with familiar explanations of LLMs, identified an explanatory residual, rediscovered the intelligence already carried by language, distinguished expression from execution, and asked whether the language itself could become an engineering variable.

A reader need not adopt every LMSI term to participate. Choose a domain you understand. Identify a recurring intelligence structure that ordinary language expresses inefficiently. Design a small extension. Express both examples and their generation methods. Test whether an existing LLM can recover, transfer, and execute the intended structure more reliably. Preserve the failures and invite others to improve the language.

This is Cognitive Path Relay: transmitting not only a conclusion but also a path by which another subject can rediscover, challenge, and extend it. The path is a guide, not a requirement to agree.

![Language–intelligence co-evolution](../figures/Fig-012-Language-Intelligence-Co-Evolution.png)

## 17. Conclusion

The intelligence of LLMs should be investigated not only through the computational mechanisms of the models but also through the structural intelligence accumulated in the languages they learn.

If language carries intelligence, language itself can become an engineering variable for intelligence growth. We can explore better representations, better generation methods, better semantic organization, and better interfaces to native computation and grounded feedback. These extensions may preserve the benefits of existing models while opening new routes to intelligence acquisition.

The strategic proposal is not to stop scaling models, nor to reject world models. It is to add another research direction: **Language Scaling**, evaluated through explicit residuals, controlled comparisons, and collective learning.

If the reader remembers only one idea, let it be this:

> Do not only scale the learner. Scale the language it learns.

## Repository Navigation

The following companion documents are planned for the initial LMSI release; links and figures are to be resolved during repository assembly.

- [START-HERE — Guided cognitive transition](../START-HERE.md)
- [LMSI-002 — Computational carrier and target intelligence spaces](LMSI-002-Computational-Carrier-and-Target-Intelligence-Spaces.md)
- [LMSI-003 — Natural language as a universal intelligence IR](LMSI-003-Natural-Language-as-a-Universal-Intelligence-IR.md)
- [LMSI-007 — Intelligence-oriented language engineering](LMSI-007-Intelligence-Oriented-Language-Engineering.md)
- [LMSI-008 — Intelligence representation and generation languages](LMSI-008-Intelligence-Representation-and-Generation-Languages.md)
- [LMSI-011 — LLM NX and intelligence-oriented language scaling](LMSI-011-LLM-NX-and-Intelligence-Oriented-Language-Scaling.md)
- [LMSI-012 — Repositioning world models](LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md)
- [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [Baselines and related work](../research/BASELINES-AND-RELATED-WORK.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Relay invitation](../RELAY-INVITATION.md)

---

*LMSI is an open research proposal. Definitions, interfaces, and hypotheses are intended to evolve through evidence, falsification, implementation, and collective relay.*
