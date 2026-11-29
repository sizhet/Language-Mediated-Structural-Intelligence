# LMSI-003 — Natural Language as a Universal Intelligence IR

**Language-Mediated Structural Intelligence (LMSI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Research date:** 2026-11-29  
**Status:** Conceptual research and testable hypotheses  
**License:** Apache-2.0

## Abstract

Why can a system trained to predict language exhibit competence in domains whose native structures are not linguistic? This paper proposes that part of the answer lies in the intelligence already embedded in human language. Natural language is not merely a sequence of symbols: it is a historically accumulated medium for expressing objects, relations, metrics, constraints, perspectives, operations, methods, and the discovery of new methods. We characterize it as a broadly applicable intelligence intermediate representation (IR), while distinguishing its expressive reach from exact representation, recoverability, executable semantics, verification, and grounding. This perspective complements computational explanations of large language models (LLMs) rather than replacing them. It also motivates Language Scaling: the deliberate extension of the structural and methodological intelligence carried by languages available to AI systems. We propose a growing language-to-structure pattern library, operational measures of representation residuals, and controlled round-trip experiments. Universal here denotes cross-domain applicability, not lossless encoding of every intelligence structure. The framework is a research proposal, not an established empirical law.

**Keywords:** Language Scaling; intelligence IR; structural intelligence; natural language; structural recovery; method learning; representation residual; LLM; UTN.

## 1. Begin with a familiar experience

Imagine a maintenance engineer teaching an apprentice how to diagnose a machine. The engineer says:

> If vibration increases relative to its normal operating baseline, inspect the bearings. If temperature also rises while the load remains stable, give the bearing hypothesis more attention. If lubrication restores the temperature but not the vibration, reconsider whether the two symptoms share a cause.

The apprentice has received more than a description of a machine. The instruction contains a baseline comparison, conditional branching, evidence aggregation, a control variable, an intervention, a residual, and a method for revising a hypothesis.

No explicit graph, scoring tree, or differential equation was required to communicate these structures. Yet an apprentice may reconstruct such structures and use them in practice. The reconstruction is not guaranteed to be complete: the meaning of “normal,” the measurement procedure, the safety constraints, and the causal assumptions may require additional instruction or observation.

Now consider an LLM exposed to many such explanations. Is it learning only linguistic regularities, or can those regularities support partial recovery of the structures behind the explanations?

This is the explanatory question motivating LMSI. It does not require attributing human understanding or consciousness to a model. It asks what structural competencies can be recovered and demonstrated through behavior.

## 2. The missing explanatory dimension

Transformer architectures, token prediction, distributed representations, training data, and computational scaling are indispensable to explaining LLM capabilities. But an account of the learner does not exhaust an account of what is learned.

Human language has been used for generations to communicate geometry, diagnosis, economic reasoning, social relationships, algorithms, experimental procedures, and practical skills. Its contents are shaped by accumulated attempts to understand and act on the world. Consequently, a language corpus may contain both descriptions of intelligence and examples of intelligence in operation.

The LMSI proposal is that the structural content of this learning material deserves independent attention. Some capabilities attributed broadly to emergence or spillover may instead involve recovery, recombination, or transfer of structures already expressed in the corpus. These mechanisms can coexist; their relative contributions are empirical questions.

This paper develops the language side of the three-space distinction introduced in [LMSI-002](LMSI-002-Computational-Carrier-and-Target-Intelligence-Spaces.md).

## 3. Three spaces and the role of language

We distinguish:

| Space | Role | Example |
|---|---|---|
| Computational carrier | Implements learning and inference | Tensor operations and attention |
| Language IR | Mediates the expression and reconstruction of intelligence | A diagnostic instruction |
| Target intelligence structure | Defines the domain-specific objects, relations and operations | A causal hypothesis graph or scoring tree |

A vector-based implementation can represent information about graphs, rules, or discrete programs without making those target structures identical to Euclidean geometry. Conversely, the ability to produce a description of a graph does not establish the ability to execute graph algorithms reliably.

![Language as a universal intelligence IR](../figures/Fig-002-Language-as-a-Universal-Intelligence-IR.png)

*Figure 2. Language mediates between heterogeneous target intelligence structures and learners. Native computation and feedback remain distinct from linguistic expression.*

The IR analogy is functional rather than literal. Unlike a compiler IR, ordinary natural language has no single formal grammar with deterministic executable semantics. It permits ambiguity, context dependence, partial specification, metaphor, and competing interpretations. These properties can support flexible communication but also create residuals.

## 4. What universal means — and does not mean

We use **Universal Intelligence IR** to denote a medium capable of expressing and relating a wide variety of intelligence structures across domains and levels of abstraction.

Universality is a working characterization of breadth, not a mathematical theorem. It does not imply a bijection between sentences and world states, a universal metric, a lossless encoding, or a guarantee that every expressed operation can be executed by an LLM. Nor does it imply that all human knowledge has already been verbalized.

A diagram can preserve spatial relations that a verbal description omits. A physical demonstration can convey timing and force that words underspecify. A formal program can fix operational details that prose leaves ambiguous. Language may refer to these representations, explain them, and coordinate their use without replacing them.

The useful question is therefore not whether language is universally sufficient, but where it is sufficient for a particular subject, purpose, tolerance, and resource budget.

## 5. Language carries structures and operations

The following examples illustrate a candidate pattern library. The patterns are not an exhaustive ontology and may overlap.

| Pattern family | Linguistic example | Candidate target structure |
|---|---|---|
| Object and attribute | The motor has a rated load | Typed object and attribute |
| Metric and comparison | Temperature exceeds its baseline | Metric index, baseline, comparator |
| Evidence | Two independent observations support the hypothesis | Evidence graph with provenance |
| Relation | A depends on B | Directed dependency edge |
| Rule | If the constraint fails, reject the candidate | Conditional rule |
| State and delta | Undo the last change if the error increases | State transition and reversible delta |
| Perspective | Compare profitability from the supplier's viewpoint | Subject-conditioned view |
| Method | Test the cheapest discriminating hypothesis first | Search policy or calling path |
| Meta-method | Change the baseline when seasonal variation dominates | Method transformation |
| Evolution | Retain successful revisions and record failures | Versioned learning loop |

The distinction between metric and structural spaces matters. A metric in the strict mathematical sense satisfies specific axioms; many scores, preferences, and evidence relations do not. The term structural space is used here more broadly to include such heterogeneous organizations.

Language can express both a structure and operations on that structure. It can also express how to select, compose, test, or modify those operations. This last capability connects language directly to method learning.

## 6. From intelligence instances to intelligence generation

Consider three statements about a sales database:

1. Revenue declined in region A this quarter.
2. Compare each region against its own historical baseline and against comparable regions.
3. When investigating a decline, generate alternative perspectives by changing the time window, grouping, baseline, or metric; retain those that discriminate plausible explanations.

The first expresses an observation. The second expresses a method for producing a view. The third expresses a method for generating and evaluating methods or perspectives.

These levels should not be collapsed into one category of training data. Learning a collection of successful views may support imitation. Learning the transformations that generate views may support systematic adaptation to unfamiliar schemas. Whether this produces better transfer under matched budgets is a central LMSI hypothesis.

A natural language instruction can therefore serve as a candidate representation of generative intelligence, not merely as a record of an intelligent result. See [LMSI-008](LMSI-008-Intelligence-Representation-and-Generation-Languages.md).

## 7. A formal working model of mediation

Let S denote a target structure, c its context, and p a subject's purpose. Let E encode selected aspects of S into a linguistic expression l. Let R reconstruct a candidate structure from l and available context.

```text
l = E(S, c, p)
S_hat = R(l, c', p')
```

The reconstructed structure S_hat need not equal S. Context c' may differ from c, and the receiver's purpose p' may differ from p. A single expression may support several plausible reconstructions. E and R may be stochastic, partial, or many-to-many.

Let A be a domain-native operation and Q a task-specific comparison procedure. An operational residual can be evaluated by comparing A(S, x) with A(S_hat, x) on a set of inputs x, where both operations are defined. Structural similarity and operational agreement should be measured separately. Two different structures may agree on tested cases while diverging on unseen cases.

This notation is a conceptual interface, not a claim that LLM internals explicitly implement E or R. Reconstruction may be externalized as a graph, program, or structured record to make it testable.

## 8. Six capability boundaries

| Capability | Question |
|---|---|
| Describability | Can the structure or operation be discussed? |
| Representability | Can relevant details be encoded at the required granularity? |
| Recoverability | Can a receiver reconstruct the intended structure? |
| Operability | Can the reconstructed structure produce correct results? |
| Verifiability | Can correctness and conformance be independently checked? |
| Evolvability | Can the structure be revised while preserving relevant constraints and provenance? |

These are evaluation dimensions, not a guaranteed sequence of model capabilities. An externally supplied verifier may be reliable even when a model's own reconstruction is poor. A model may also execute a familiar operation correctly without being able to explain its method faithfully.

For example, prose can describe matrix inversion, but that does not guarantee accurate inversion of a particular matrix. A native numerical solver and residual check can supply capabilities that linguistic generation alone does not guarantee.

## 9. Representation residuals and unselected perspectives

Every expression is potentially selective. A chart of daily sales can support inspection of trend, volatility, discontinuities, seasonality, and local anomalies. A sentence summarizing its trend may omit the other perspectives. The omitted views are not necessarily errors: they may be irrelevant to the current purpose. They become residuals when a later task requires them.

We call this an **Unselected Perspective Residual**. It is particularly important when translating graphs, images, trajectories, relational datasets, or simulations into prose.

A practical representation should preserve links to source data, the selection criteria, and known omissions. It should allow a receiver to request additional views rather than pretending that the original summary is complete.

Other residual families include missing entities or relations, ambiguous references, unspecified operators, lost granularity, unsupported causal assumptions, ungrounded states, and missing validation conditions. Residuals should be recorded as explicit research or engineering objects rather than silently repaired by plausible generation.

## 10. Language as accumulated intelligence stock

A language corpus may carry at least four kinds of intelligence resources:

- Declarative knowledge: what is reported to be true.
- Structural knowledge: how entities, constraints, and evidence are organized.
- Procedural knowledge: how a task is performed.
- Generative and evaluative knowledge: how methods are created, selected, tested, and revised.

These resources are not uniformly reliable. Corpora contain errors, contradictory perspectives, obsolete practices, and descriptions of methods that fail. Frequency is not truth, and linguistic plausibility is not verification.

LMSI therefore distinguishes the availability of intelligence-bearing material from its successful acquisition and validated use. A model may reproduce a method, reconstruct it in a new representation, combine it with another method, or transfer it to a new problem. It may also fail in each of these ways.

The companion [LMSI-004](LMSI-004-Intelligence-Recovery-Reconstruction-and-Spillover.md) develops these distinctions. Behavioral success alone may not identify whether a method was memorized, recovered, recombined, or newly discovered; attribution requires carefully designed evidence.

## 11. Language Scaling: the engineering consequence

If the language being learned already carries intelligence, then its design becomes a candidate engineering variable.

**Do not only scale the learner. Scale the language it learns.**

Language Scaling in LMSI means deliberately expanding the structural, operational, methodological, generative, and evolutionary intelligence that a language can convey and make usable. It does not mean merely increasing vocabulary size or token count.

An extension may consist of a controlled vocabulary, a structured schema, a domain-specific language, executable references, worked examples, or a combination of these. Natural language can remain the surrounding interface.

For example, a perspective language might explicitly encode subject, purpose, object, metric, baseline, evidence, output, and residual. A generation language might additionally encode transformations over those fields and criteria for selecting useful perspectives.

A richer representation can also impose costs: unfamiliar syntax, context overhead, brittle parsing, maintenance, or reduced flexibility. Its net benefit must be measured against information-matched natural language and other strong baselines. Language Scaling is not yet a quantitative scaling law.

## 12. UTN and the growing intelligence lexicon

Universal Type and Name (UTN) offers a candidate organization mechanism for intelligence-bearing language units. A name can address a defined structure or method; a type can specify its semantic family and expected interface. Versioning, applicability, native execution references, and validation records can make a language unit more useful than a bare label.

For example, `Perspective.Temporal.Divergence` could address a method that compares time windows and baselines, identifies changes, and scores their relevance to a subject's objective. Its definition must remain accessible; naming it does not confer competence on the learner.

UTN should permit competing definitions, approximate mappings, multiple classifications, and unresolved residuals. Universal organization need not mean uniform syntax or a single rigid hierarchy.

The language can grow by discovering new structures; the lexicon can grow by organizing them; validated methods can return to the language as learning resources. See [LMSI-010](LMSI-010-UTN-Based-Growing-Intelligence-Languages.md) and [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md).

## 13. A growing language-to-structure pattern library

Rather than attempting to enumerate all intelligence structures in advance, LMSI proposes a bottom-up library. Each pattern should contain a natural language example, a candidate target representation, required context, permitted operations, a native validation procedure where available, and known failure cases.

A minimal illustrative entry is:

```yaml
name: Evidence.Baseline.Divergence
version: 0.1.0
expression: Compare an observation with its relevant baseline.
inputs: [observation, baseline, metric, context]
output: divergence_evidence
constraints:
  - compatible_units
  - comparable_operating_conditions
validation: native_difference_and_context_check
residuals:
  - missing_baseline
  - uncertain_measurement
  - noncomparable_context
```

This is a candidate record, not a normative schema. A library should retain failed mappings as well as successful ones. Patterns can be split, merged, transferred, or deprecated when counterexamples reveal their boundaries. The interface is developed further in [SPEC-002](../specs/SPEC-002-Language-to-Structure-Pattern-Interface.md).

## 14. Bottom-up validation: a language-to-structure round trip

A first experiment requires no new model training. Construct small, executable scoring trees or rule graphs with known outputs. Encode each in natural language and ask an independent model session to reconstruct the structure. Execute the reconstructed artifact and compare it with the original.

Use four conditions:

| Condition | Representation supplied |
|---|---|
| A | Ordinary natural language |
| B | Detailed natural language with matched semantic information |
| C | Structured intelligence language carrying the same information |
| D | Structured language plus explicitly supplied generation methods |

A versus B tests the effect of added detail. B versus C targets representation format. C versus D tests the contribution of additional method knowledge; it does not isolate syntax alone. An additional method-matched prose condition is needed to isolate the representation of methods.

Freeze the model version, decoding settings where possible, task distribution, tool access, and evaluation protocol. Report token budgets and actual consumption; equal information and equal token length may not both be achievable, so evaluate these controls separately. Use held-out structures, randomized presentation, multiple runs, and independent native checks. Prevent access to reference answers during reconstruction.

Measure required-field coverage, relation and rule fidelity, execution agreement, unsupported additions, ambiguity handling, cost, and transfer to unseen structures. For weighted scoring trees, compare both structure and output under perturbations, not just one nominal input. Report failures and uncertainty rather than selecting only successful examples.

See [EX-002](../examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md) and [SPEC-006](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md).

## 15. Claims, falsification, and research boundaries

| Proposition | Status | Evidence that would challenge it |
|---|---|---|
| Language can mediate heterogeneous structural intelligence | Conceptual characterization supported by familiar examples | Systematic inability to recover task-relevant structures in specified domains |
| Structured extensions improve recovery under matched conditions | Testable hypothesis | No improvement or persistent degradation against matched prose |
| Generation-method language improves transfer | Testable hypothesis | No held-out transfer gain after controlling for method information |
| UTN reduces addressing and composition cost | Testable hypothesis | Definition and resolution overhead exceeds measured benefit |
| Language Scaling provides an additional growth dimension | Research program | Gains explained entirely by added information, compute, or other uncontrolled factors in the tested setting |

A negative result in one domain need not invalidate every language extension. It should localize the boundary of the particular representation, learner, task, and evaluation regime. Conversely, success on a narrow benchmark does not establish universal effectiveness.

Relevant neighboring research includes knowledge representation, controlled natural languages, semantic parsing, domain-specific languages, program synthesis, and neuro-symbolic systems. LMSI seeks to connect these concerns to a broader intelligence-growth and method-learning program. No priority claim or comprehensive literature review is made here; see [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md) for the planned comparative analysis.

## 16. Beyond language: native intelligence and world grounding

Language can transmit an explanation of a physical process without supplying current sensor readings or a reliable dynamics model. It can propose a diagnostic method without verifying the machine's condition. The distinction is central to the relationship between LLMs and world models.

LMSI proposes a complementary organization: language mediates existing knowledge, candidate structures, and methods; native computation executes domain operations; observations and experiments ground and challenge the results. New validated intelligence can then be expressed in language and relayed back into the learning ecosystem.

This is not an argument against independent world-model research. It is a proposal to evaluate how much existing language-mediated intelligence can be inherited, where it fails, and which specialized models or interactions are needed to resolve the remaining residuals. See [LMSI-012](LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md).

## 17. Conclusion and relay invitation

The initial cognitive transition is simple but consequential. Instead of asking only how a language model learns, ask what intelligence the language already carries. Instead of treating all successful behavior as a consequence of a single learning mechanism, distinguish recovery, reconstruction, integration, transfer, and spillover. Instead of assuming the language is a fixed resource, investigate how its intelligence content and expressive organization can be deliberately improved.

Natural language is a powerful, flexible, but incomplete intelligence IR. Its limitations are not reasons to discard it; they are opportunities to localize residuals and design better representations, native interfaces, and learning methods.

A reader can begin with one familiar domain: select a method that experts communicate in prose, identify its underlying structures and operations, design a small language extension, and compare its performance against an information-matched baseline. Publish the definitions, failures, costs, and validation cases so that others can reproduce and extend the result.

That is a concrete entry point into Language Scaling.

**Do not only scale the learner. Scale the language it learns.**

---

**Navigation:** [Previous: LMSI-002](LMSI-002-Computational-Carrier-and-Target-Intelligence-Spaces.md) · [Next: LMSI-004](LMSI-004-Intelligence-Recovery-Reconstruction-and-Spillover.md) · [Repository overview](../README.md)

*Repository-relative references follow the planned v0.1.0 structure. Some linked artifacts may not yet exist during manuscript preparation. No experiments reported in this paper have been executed.*
