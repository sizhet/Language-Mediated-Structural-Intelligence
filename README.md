# Language-Mediated Structural Intelligence (LMSI)

### Language Scaling — A New Dimension of AI Intelligence Growth

*Reinterpreting and Extending Large Language Models through Artificial Intelligence Languages, Method Learning, and World Model Ecology*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · **Research date:** 2026-11-29  
**License:** Apache-2.0 · **Status:** Open research proposal; empirical LLM validation pending

> **Do not only scale the learner. Scale the language it learns.**

[Start here](START-HERE.md) · [Contents](CONTENTS.md) · [Glossary](GLOSSARY.md) · [Evidence](research/CLAIMS-AND-EVIDENCE.md) · [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) · [Relay invitation](RELAY-INVITATION.md)

## 1. Begin with a familiar question

We know a great deal about how large language models are built: tokenization, embeddings, Transformer attention, next-token prediction, and scaling of parameters, data and computation. These mechanisms are indispensable to understanding LLMs.

But consider a complementary question. Why can a learner trained on language discuss mechanical diagnosis, database analysis, mathematical structures, strategic decisions and methods for discovering new methods? Why does it sometimes recover remarkably useful intelligence, yet sometimes fail at exact calculation, graphical interpretation or physical interaction?

Before looking for another explanation entirely inside the model, ask what was already present in the language before the model learned it.

A master mechanic might tell an apprentice:

> Compare today's vibration with the machine's normal baseline. If the sound becomes sharper while temperature rises, inspect lubrication first. If the vibration remains abnormal after correction, investigate alignment rather than repeating the same intervention.

This short passage carries a metric comparison, temporal differences, combined evidence, conditional priorities, a diagnostic calling path and a feedback-driven revision method. The language is not itself a vibration sensor or a physical simulator. Nevertheless, it carries intelligence about how to use both.

Human language has accumulated enormous amounts of such intelligence across generations and domains. Learning language may therefore recover more than linguistic fluency: it may recover, reconstruct, integrate and transfer portions of the structural and methodological intelligence expressed through language.

This is the starting point of LMSI. It is a complementary explanatory framework, not a demonstrated account of all internal LLM mechanisms.

## 2. Separate the carrier from the intelligence it carries

A computational carrier and the target intelligence structures it supports are different analytical objects. Vector and tensor computations can support representations of graphs, rules, metrics, perspectives, state transitions and methods. The mathematical form of the carrier does not require every represented problem to have that same form.

LMSI distinguishes three layers:

| Layer | Role |
|---|---|
| Computational carrier | Model architecture, numerical representations and computation |
| Language-mediated representation | Natural, formal or engineered expressions of intelligence |
| Target intelligence structures | Metrics, relations, rules, graphs, methods, perspectives and world dynamics |

Natural language acts as a broad intelligence intermediate representation (IR). It is neither lossless nor universally executable. Some intelligence requires formal notation, parallel visual representation, native computation or interaction with the world.

This distinction opens a research question that is not exhausted by improving the carrier: can we improve the intelligence representation that the carrier learns?

Read [LMSI-002](papers/LMSI-002-Computational-Carrier-and-Target-Intelligence-Spaces.md), [LMSI-003](papers/LMSI-003-Natural-Language-as-a-Universal-Intelligence-IR.md) and [LMSI-004](papers/LMSI-004-Intelligence-Recovery-Reconstruction-and-Spillover.md).

## 3. The strategic transition: Language Scaling

If language carries intelligence, why should AI learn only the languages that humans have already developed?

We can deliberately design language extensions that expose intelligence structures, operators, methods and methods for generating methods. The aim is not simply a larger vocabulary or more complicated grammar. It is to make useful intelligence easier to recover, compose, execute, verify, transfer and evolve.

| Scaling dimension | Primary engineering variable |
|---|---|
| Parameter Scaling | Capacity of the learner |
| Data Scaling | Amount and coverage of learning material |
| Compute Scaling | Training and inference resources |
| **Language Scaling** | Structural and generative intelligence expressed by learning material |

These dimensions interact. Language Scaling is a proposed engineering dimension, not an established quantitative scaling law or a claim of statistical independence from data and compute.

We distinguish five forms: structural, operational, method, generative and evolutionary scaling. A useful extension may improve one while imposing costs on another. The net benefit must be measured rather than assumed.

### Start Your Own Language Scaling Experiment

You do not need to train a new foundation model to begin investigating Language Scaling.

Choose a familiar intelligence structure, design a more expressive representation or method language, and compare its effectiveness against an information-matched natural-language baseline using an existing LLM.

Start with a small, measurable experiment:

- [Language-to-Scoring-Tree Round Trip](examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md)
- [SQL Perspective Representation Lab](examples/EX-003-SQL-Perspective-Representation-Lab.md)
- [SQL Perspective Generation and Transfer Lab](examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md)

A verified improvement, a negative result, or a newly localized residual can all become valuable contributions to Language Scaling.

## 4. A concrete example: beyond SQL query generation

SQL is a powerful executable language for relational operations. But a query often implements a perspective that has already been selected. Who selected that perspective? Why is it useful? How can another perspective be generated when the first is insufficient?

Consider an illustrative perspective definition:

```yaml
Perspective: RegionalRevenueDivergence
Subject: BusinessManager
Purpose: Discover regional revenue changes
Object: Region
Metric: Revenue
Baseline: PreviousPeriod
Operation: SignedDifference
Evidence: ComparablePeriodRecords
Residual: MissingOrNonComparableData
```

Now express a method for generating additional perspectives:

```yaml
Method: GenerateDivergencePerspectives
Input: ExistingPerspective
Transformations:
  - ChangeBaseline
  - ChangeTimeWindow
  - ChangeGranularity
  - ReverseDirection
  - DecomposeByProduct
Evaluation:
  - EvidenceStrength
  - DecisionRelevance
  - ExecutionCost
Output: CandidatePerspectives
```

These are illustrative expressions, not a finalized grammar. The first describes a perspective; the second describes how to generate perspectives. SQL remains the native execution anchor. Semantic checks must establish that the query actually implements the intended perspective, and missing observations must not silently become zero.

The second expression is particularly important: it exposes method intelligence as a learning resource, rather than providing only examples of successful outputs.

Try [EX-003: SQL Perspective Representation](examples/EX-003-SQL-Perspective-Representation-Lab.md) and [EX-004: Perspective Generation and Transfer](examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md).

## 5. From representation languages to generation languages

Intelligence-Oriented Language Engineering (IOLE) investigates how to design languages for AI intelligence recovery and growth.

An **Intelligence Representation Language** expresses what a structure, operation or method is. An **Intelligence Generation Language** expresses how candidate structures and methods can be discovered, transformed, selected, tested and revised. The distinction is functional; one language may support both roles.

A method should carry more than a successful calling path. Its applicability, input bindings, invariants, alternative branches, failure conditions, evidence and residuals are part of its reusable intelligence.

A familiar preliminary example is our bilingual SI research practice: Chinese natural language, English technical vocabulary, evolving SI terminology and structured specifications work together. Terms such as Residual Localization and Calling Path can serve as compact addresses to richer definitions when the shared context is available. This is an observation motivating controlled experiments, not evidence that bilingual prompting universally improves intelligence or changes model parameters.

See [EX-001](examples/EX-001-Bilingual-SI-Research-as-Language-Extension.md), [LMSI-007](papers/LMSI-007-Intelligence-Oriented-Language-Engineering.md) and [EXT-004](extensions/EXT-004-Artificial-Languages-as-Method-Learning-Resources.md).

## 6. UTN: organize intelligence as language grows

Universal Type and Name (UTN) provides a proposed organization and addressing layer for growing intelligence languages. An intelligence unit may have a stable identity, contextual types, aliases, semantic definition, calling interface, native execution bindings, evidence, residuals and version history.

A single method can be indexed in semantic, operational, method, perspective, evidence and evolution planes without duplicating its canonical identity. Approximate matches and competing interpretations remain candidates until their applicability is established.

Universal does not mean uniform. Domain languages can retain their native structures while sharing resolution and interoperability contracts.

Language extension provides new types and methods for UTN to organize; UTN may in turn improve language composition, discovery and reuse. This reciprocal relationship is the UTN–Language Co-Evolution hypothesis.

See [SPEC-005](specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md) and [EXT-005](extensions/EXT-005-UTN-Language-Co-Evolution-and-Multi-Plane-Organization.md).

## 7. LLM NX: an incremental, open development path

| Conceptual level | Capability emphasis |
|---|---|
| LLM 1X | Recover intelligence from existing language |
| LLM 2X | Learn and use engineered structural expressions |
| LLM 3X | Recover and generate methods through method languages |
| LLM 4X | Evaluate, falsify and evolve intelligence resources |
| LLM NX | Open, growing, multi-language and multi-carrier intelligence ecology |

These labels are conceptual capability profiles, not numerical multipliers, model product names or mandatory chronological stages. Initial extensions may use in-context learning, retrieval, external registries and tools without changing base-model parameters. Fine-tuning and continued pretraining are additional research options.

## 8. Respect the language boundary

LMSI distinguishes six capability questions: describability, representability, recoverability, operability, verifiability and evolvability. Success at one does not guarantee success at the next.

A language summary can omit an important graphical perspective. A plausible proof can contain an invalid step. A robot action description cannot substitute for sensor feedback. A correct SQL syntax does not guarantee a correct business interpretation.

These residuals motivate a bidirectional relationship between LLMs and Structural Intelligence (SI): language-mediated discovery and generation on one side, explicit structures, native computation and independent verification on the other. Neither side is assumed sufficient by itself.

## 9. Repositioning world models: inherit before relearning

World models are important. The open question is how to develop them efficiently and reliably.

LLMs already contain portions of language-mediated world knowledge and methods for investigating the world. These resources may help select models, propose hypotheses and design experiments. They cannot replace necessary grounding, physical observation or validated dynamics.

LMSI proposes a competing development route: inherit useful intelligence, select models according to subject objectives, integrate native simulation and interaction, localize residuals, and return verified discoveries to language resources. A world model ecology may contain multiple specialized models rather than requiring a single comprehensive model.

This is the strategy of riding the existing LLM toward next-generation intelligence: preserve useful intelligence without committing permanently to its current architecture. Independent world-model learning remains a serious competitor, especially for continuous dynamics and embodied skills.

See [LMSI-012](papers/LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md), [LMSI-013](papers/LMSI-013-Selective-World-Modeling-and-World-Model-Ecology.md) and [EXT-006](extensions/EXT-006-World-Intelligence-Relearning-Cost.md).

## 10. Language–Intelligence Co-Evolution

![Fig. 012 — Language–Intelligence Co-Evolution](figures/Fig-012-Language-Intelligence-Co-Evolution.png)

*Conceptual research architecture; the proposed gains require empirical validation.*

```mermaid
flowchart LR
 A[Inherited intelligence] --> B[Localize residual]
 B --> C[Propose language or method extension]
 C --> D[Organize and recover structure]
 D --> E[Native execution and independent verification]
 E --> F{Acceptance gates met?}
 F -->|Yes| G[Versioned intelligence delta]
 F -->|No| H[Counterexample and explicit residual]
 G --> I[Collective Relay]
 H --> I
 I --> A
```

Each verified SI result may provide three value channels: native digital computation, language-mediated learning resources, and UTN-addressable intelligence for collective relay. Failed proposals also have value when their counterexamples and boundaries are preserved.

## 11. What has and has not been demonstrated

The repository contains 14 papers, eight draft specifications, eight examples, eight extensions and six research governance documents. The evidence ledger records deterministic synthetic fixtures and structural demonstrations. It does not establish actual LLM learning improvements.

The central empirical question is the Language Extension Intelligence Dividend (LEID): does an engineered language improve effective intelligence when the base model, task, semantic information and resource conditions are appropriately controlled? Gains may be negative after definition, integration, verification and maintenance costs are counted.

The initial comparison should include ordinary natural language, information-matched detailed natural language, structured perspective language, generation/method language, UTN plus verification, and competitive conventional DSL/code/tool baselines. Ablations should isolate each added component. Use held-out tasks and independent oracles; retain failures and report uncertainty.

Six evidence levels distinguish proposals (E0), observations (E1), structural demonstrations (E2), controlled empirical experiments (E3), independent replication (E4) and cross-domain validation (E5). Current strategic hypotheses remain unconfirmed. Illustrative figures are not experimental evidence. In particular, numeric examples in diagrams must not be interpreted as measured LLM results.

- [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md)
- [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md)
- [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md)
- [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md)
- [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md)
- [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md)

## 12. Choose your reading path

| Reader objective | Recommended path |
|---|---|
| Understand the conceptual transition | [START-HERE](START-HERE.md) → [LMSI-001](papers/LMSI-001-Reinterpreting-the-Intelligence-of-LLMs.md) |
| Design intelligence languages | [LMSI-007](papers/LMSI-007-Intelligence-Oriented-Language-Engineering.md) → [SPEC-001](specs/SPEC-001-Language-Intelligence-Unit.md) → [SPEC-004](specs/SPEC-004-Perspective-Generation-and-Method-Language.md) |
| Run a small experiment | [EX-002](examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md) → [EX-003](examples/EX-003-SQL-Perspective-Representation-Lab.md) → [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) |
| Explore world intelligence | [LMSI-012](papers/LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md) → [EX-007](examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md) |
| Challenge or extend the research | [Related work](research/BASELINES-AND-RELATED-WORK.md) → [Open residuals](research/OPEN-RESIDUALS-AND-RELAY.md) → [Relay invitation](RELAY-INVITATION.md) |

## 13. Repository organization

```text
Language-Mediated-Structural-Intelligence/
├── README.md                 # Conceptual entry point
├── START-HERE.md             # Guided cognitive transition
├── CONTENTS.md               # Complete navigation
├── GLOSSARY.md
├── FIGURE-INDEX.md
├── FUTURE-DIRECTIONS.md
├── RELAY-INVITATION.md
├── CHANGELOG.md
├── CITATION.cff
├── LICENSE
├── .zenodo.json              # Zenodo publication metadata 
├── GitHub-Release-Notes-v0.1.0.md
├── ResearchGate-Description.txt
├── LMSI-v0.1.0-ResearchGate-Overview.pdf
├── papers/                   # 14 conceptual papers
├── specs/                    # 8 draft specifications
├── examples/                 # 8 bottom-up labs
├── extensions/               # 8 research extensions
├── research/                 # 6 evidence and validation documents
├── figures/                  # 12 conceptual figures
├── implementation/          # Planned implementation entry point
└── relay/                   # Collective research contributions
```

The release layout above includes the publication assets for v0.1.0.

## 14. Open research invitation

Language Scaling need not begin with a new foundation model or a large training budget. A domain expert can express a useful method. An individual researcher can compare two language representations. An engineering team can build a parser and independent oracle. A research group can test transfer, learning cost and alternative explanations.

Start with a small language extension and a measurable residual. Publish the definition, task, baseline, resource budget, evidence, counterexamples and reproduction instructions. Preserve the cognitive path that led to the discovery so another researcher can reconstruct, challenge or extend it.

The project welcomes negative results, equivalent prior work and competing implementations. The purpose of Collective Learning is to accumulate verified intelligence, not to protect terminology or architectural preferences.

See [RELAY-INVITATION.md](RELAY-INVITATION.md) and [EXT-008](extensions/EXT-008-Open-Intelligence-Language-Ecology-and-Research-Opportunities.md).

## 15. Citation and license

Suggested citation (DOI to be added after archival publication):

Sizhe Tan & GPT-Obot. (2026). *Language-Mediated Structural Intelligence (LMSI): Reinterpreting and Extending Large Language Models through Artificial Intelligence Languages, Method Learning, and World Model Ecology*. Version 0.1.0.

See [CITATION.cff](CITATION.cff) and [LICENSE](LICENSE). The intended repository license is Apache-2.0. No DOI or release date is asserted before publication.

---

## 📚 DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**Language Scaling.**

We can improve the learner. We can improve what is learned. We can improve how intelligence is expressed, generated, verified and relayed. And we can investigate how language and intelligence co-evolve.

**Do not only scale the learner. Scale the language it learns.**
