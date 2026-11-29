# LMSI-004 — Intelligence Recovery, Reconstruction, and Spillover

**Language-Mediated Structural Intelligence (LMSI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Research date:** 2026-11-29  
**Status:** Conceptual research and testable hypotheses  
**License:** Apache-2.0

## Abstract

The breadth of large language model (LLM) capabilities is often discussed in terms of emergence, generalization, and intelligence spillover. These concepts are valuable, but they do not by themselves distinguish intelligence inherited from human language from intelligence reconstructed, integrated, transferred, or newly generated through learning and inference. Building on the LMSI distinction between computational carriers, language intermediate representations, and target intelligence spaces, this paper proposes a five-mechanism analytical framework: Intelligence Recovery, Structural Reconstruction, Intelligence Integration, Intelligence Transfer, and Intelligence Spillover. The mechanisms are overlapping explanatory categories rather than mutually exclusive internal processes. We develop an operational attribution protocol, distinguish behavioral novelty from historical novelty, and introduce residual-driven experiments using scoring trees, SQL perspectives, and method transfer. The framework motivates Language Scaling: deliberately enriching the intelligence carried by learning languages rather than relying exclusively on increasing learner capacity or waiting for unplanned capabilities to appear. No empirical attribution of existing model capabilities or quantitative scaling law is claimed.

**Keywords:** Language Scaling; intelligence recovery; structural reconstruction; intelligence integration; method transfer; spillover; emergence; residual; LLM; structural intelligence.

## 1. Begin with the surprise

A model trained to predict tokens can explain a diagnostic procedure, propose a database analysis, write a program, or suggest an experiment. The distance between its training objective and its downstream behavior is striking. It is natural to ask how a relatively general learning objective can produce such heterogeneous competencies.

One explanation is that intelligence spills over from the primary learning task into other tasks. This is a useful starting point, especially when a capability was not explicitly targeted by the training objective. But consider a familiar case. An apprentice reads a manual explaining how to identify a mechanical fault. Later, the apprentice applies the procedure to a machine. We would not ordinarily attribute the entire competence to an unexpected spillover from reading. Part of the explanation is that the manual already contained a method.

The same question deserves attention in LLM research. When a model generates a useful procedure, how much of the relevant intelligence was already present in its learning material? How much was reconstructed from incomplete descriptions? How much required combining separate methods or transferring them to a new context? What remains unexplained by these mechanisms?

The aim is not to diminish the achievement of language learning. Recovering a method from distributed linguistic evidence is itself a substantial capability. The aim is to make the explanation more discriminating and the resulting research program more actionable.

## 2. Continuity with the earlier spillover framework

The earlier SI research program [Intelligence Spillover, Generalization, Fluidity, Transfer and Relay (ISGFTR)](https://github.com/sizhet/Intelligence-Spillover-Generalization-Fluidity-Transfer-and-Relay) emphasized the possibility that intelligence acquired in one setting can become useful beyond its initial setting. LMSI retains that research direction while refining the attribution question.

The refinement follows from [LMSI-002](LMSI-002-Computational-Carrier-and-Target-Intelligence-Spaces.md) and [LMSI-003](LMSI-003-Natural-Language-as-a-Universal-Intelligence-IR.md). A computational carrier may learn a linguistic representation of a structure whose native operations belong to another space. Consequently, the appearance of a nonlinguistic competence does not establish that the underlying intelligence was absent from the learning material.

Two questions must be separated:

- **Objective-relative spillover:** Did a useful capability arise beyond the explicitly optimized task?
- **Source-relative attribution:** Was the intelligence already represented in available material, reconstructed from fragments, integrated, transferred, or generated through another mechanism?

A capability may count as spillover under the first definition while being substantially explained by recovery under the second. For example, SQL generation may be beyond a next-token prediction objective while still drawing on abundant examples of SQL and database reasoning. There is no contradiction.

LMSI therefore treats spillover as a useful relational concept, not a universal explanation for every downstream capability.

## 3. Intelligence stock and the reference boundary

Intelligence stock denotes task-relevant knowledge, structures, operators, methods, evaluation procedures, and experience available within a specified resource boundary. It may be explicit in a manual, distributed across examples, implicit in a trained model, or accessible through external tools.

The boundary must be declared. For an experiment, let B identify the model checkpoint, accessible context, retrieval corpus, demonstrations, tools, and permitted interaction history. Let T identify a target task and its evaluation conditions. A claim about recovery or novelty is always relative to B and T.

Distinguish at least four stocks: human-expressed intelligence, model-encoded competence, inference-time supplied resources, and externally executable intelligence. They are not interchangeable. A document may contain a method that the model cannot recover. A model may propose a method that an external engine executes. An engine may produce a correct result without the model possessing the corresponding execution competence.

The full pretraining corpus of many deployed models is not observable to researchers. In those settings, source attribution is uncertain. Controlled context experiments can identify the effect of supplied information, but cannot prove that the underlying capability was absent from pretraining.

## 4. Five mechanisms: an operational vocabulary

| Mechanism | Central question | Illustrative evidence |
|---|---|---|
| Intelligence Recovery | Can an available intelligence structure be retrieved or expressed? | Faithful reproduction of a supplied rule under paraphrase |
| Structural Reconstruction | Can an incomplete or distributed expression be assembled into a usable structure? | Recovery of a graph from separated relational descriptions |
| Intelligence Integration | Can multiple intelligence units be coordinated into a functioning composite? | Combining a baseline comparison with evidence aggregation and validation |
| Intelligence Transfer | Can a structure or method be adapted to a different target setting? | Applying a diagnostic method to a held-out object class |
| Intelligence Spillover | Does a competence extend beyond a declared objective or source-task boundary? | Reliable improvement on a distinct task not directly optimized in a controlled learning intervention |

These categories describe observable relationships between resources, tasks, and outputs. They are not a claim that a Transformer contains five corresponding modules. A single response may involve all five. An attribution should therefore record multiple supported labels and unresolved alternatives rather than force a unique classification.

![Intelligence Recovery and Spillover](../figures/Fig-003-Intelligence-Recovery-and-Spillover.png)

*Figure 3. Conceptual relationships among recovery, reconstruction, integration, transfer, and spillover. The mechanisms may coexist and need not occur in a fixed order.*

## 5. Intelligence Recovery: recognizing what language already carries

Consider a natural-language rule: when demand rises and inventory falls below a threshold, review replenishment needs, subject to supplier lead time. A model that extracts the conditions, action, and constraint is recovering an available intelligence structure.

Recovery is not identical to verbatim reproduction. It may preserve semantics under changes of wording, notation, or representation. A recovered rule can be expressed as prose, a decision table, a typed object, or an executable predicate. What matters is the preservation of relevant invariants.

Recovery quality can be evaluated through condition coverage, preservation of exceptions, correct argument binding, provenance, and behavior on positive and negative cases. A fluent paraphrase that drops the lead-time constraint is a partial recovery with a constraint residual.

Recovery also has granularity. A model may recover the name of a method without recovering its procedure, or recover a procedure without its applicability conditions. The difference matters when a name becomes a Calling Address in a UTN lexicon. Successful name resolution should not be mistaken for reliable execution.

## 6. Structural Reconstruction: from fragments to a usable structure

Language frequently distributes a structure across multiple sentences, documents, or perspectives. A diagnostic manual may discuss symptoms in one section, thresholds in another, and exceptions in a third. The model must reconstruct a coherent representation rather than simply repeat a complete supplied object.

Reconstruction can include entity alignment, relation recovery, variable binding, graph construction, condition normalization, and the localization of contradictory evidence. In SI terms, the resulting structure should expose its unresolved residuals instead of silently filling every gap.

Suppose three statements specify that A supports B, B supports C only under condition D, and C is invalid when E holds. A candidate reconstruction is a conditional graph. It is incomplete if D is unknown and misleading if E is omitted. Multiple graphs may be compatible with ambiguous source statements; the output should preserve alternatives where the evidence does not select one.

Reconstruction quality should be evaluated at both structural and operational levels. Exact graph equality may be inappropriate when two graphs implement equivalent behavior. Conversely, agreement on a handful of outputs does not prove structural equivalence. Tests should specify which invariants and behaviors matter, including counterexamples that discriminate competing reconstructions.

## 7. Intelligence Integration: composition is not mere accumulation

A collection of individually useful intelligence units does not automatically constitute a usable method. A diagnostic system may need a baseline estimator, an anomaly detector, an evidence scorer, a hypothesis generator, and a verification procedure. Their interfaces, ordering, resource constraints, and feedback relationships must be compatible.

Integration is the construction or recovery of such a functioning composite. It may involve a Calling Graph, typed input-output contracts, conflict resolution, and a control policy. In the SI framework, native computation can validate the behavior of the integrated structure while the LLM proposes alternative compositions.

Integration residuals include incompatible units, missing transitions, circular dependencies, duplicated evidence, and conflicting objectives. A composite that combines two correlated signals as if independent may appear more confident without becoming more accurate.

The Structural Completeness Threshold hypothesis proposes that a task may become reliably solvable only after several necessary components and interfaces reach sufficient maturity. This can produce nonlinear behavioral improvements without requiring a claim of a fundamentally new internal mechanism. The hypothesis must be tested against smooth improvement, benchmark threshold effects, and changes in evaluation sensitivity; see [EXT-002](../extensions/EXT-002-Structural-Completeness-Threshold-and-Emergence.md).

## 8. Intelligence Transfer: preserve the method, adapt the setting

Transfer is more than copying a solution. It requires identifying what remains invariant and what must change between source and target tasks.

For example, a method for detecting abnormal machine temperature may compare an object with its historical baseline, control for operating load, and investigate persistent deviations. A business analyst might adapt this pattern to customer purchasing activity: compare with historical behavior, control for seasonality, and investigate persistent changes. The objects, metrics, causal assumptions, and costs differ; the comparison-and-investigation structure may be reusable.

A transfer record should identify the source method, target objective, candidate correspondence, preserved invariants, changed assumptions, native validation procedure, and residuals. Similar vocabulary is not sufficient evidence of a valid correspondence. Negative transfer must remain visible.

This connects LMSI to Imitation-Based Method Transfer (IBMT) and the SI method-learning program. A language that expresses not only successful solutions but also adaptation operators and applicability conditions may make transfer easier to learn and evaluate. That possibility is a hypothesis, not a guarantee that explicit method descriptions always outperform examples.

## 9. Spillover: retain the concept, sharpen the claim

Spillover is meaningful when a reference boundary is specified. A learner optimized for task A may improve on task B without direct optimization for B. A method learned in one structural space may become useful in another. A language-learning intervention may improve an untrained downstream reasoning task.

Three distinctions are important:

- Unanticipated behavior is not necessarily historically novel intelligence.
- Novel composition relative to a supplied corpus does not prove absence from pretraining.
- Successful downstream behavior does not establish reliable, general competence outside the evaluated conditions.

A stronger experimental spillover claim compares a controlled intervention against a baseline, documents the separation between training and target tasks, checks contamination and alternative explanations, and measures transfer to multiple held-out cases. Even then, the result establishes an operational effect under specified conditions, not a complete account of internal cognition.

Recovery, reconstruction, integration, and transfer may explain how objective-relative spillover occurs. Source-relative unexplained gains should be recorded as attribution residuals, not automatically labeled new intelligence.

## 10. A worked SQL example: from query recovery to method generation

Consider a database containing monthly customer purchases. A manager wants to identify emerging retention risks. The following illustrative stages are not experimental results.

| Stage | Candidate behavior | Attribution question |
|---|---|---|
| Recovery | Reproduce a supplied query calculating purchase intervals | Is the query faithful to the source? |
| Reconstruction | Assemble a retention perspective from scattered metric definitions and constraints | Are the relevant relationships and exceptions preserved? |
| Integration | Combine frequency decline, revenue change, and baseline comparisons | Do the components form a valid decision-support structure? |
| Transfer | Adapt the method to a subscription or service-usage schema | Are the method invariants preserved under changed semantics? |
| Spillover | Improve on a distinct, held-out perspective-discovery task after a controlled method-language intervention | Is the gain attributable to the intervention rather than leakage or extra resources? |

A SQL query implements a selected perspective. A perspective representation additionally expresses the subject, objective, metrics, baselines, evidence, and interpretation. A generation-method language describes how to construct alternative perspectives: change the time window, grouping, baseline, direction, or comparison subject, then evaluate decision relevance and redundancy.

The important shift is from learning examples of intelligence to learning ways of generating intelligence. A model can propose new perspectives, but the database engine must execute the queries and independent evaluation must establish whether the results are correct and useful. Novelty alone is not decision value.

See [LMSI-008](LMSI-008-Intelligence-Representation-and-Generation-Languages.md) and [EX-004](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md).

## 11. From explanation to Language Scaling

If a significant portion of LLM competence is mediated by the intelligence already expressed in language, the language becomes an engineering variable. Rather than relying solely on more parameters, more tokens, or unplanned spillover, researchers can deliberately improve the representation of intelligence available to the learner.

Language Scaling, as used in LMSI, includes richer structural expression, explicit operators, method and meta-method representation, typed addressing, validation interfaces, and mechanisms for language evolution. It does not mean merely increasing vocabulary size or corpus volume.

Different mechanisms suggest different design interventions. Recovery benefits may come from clearer definitions and identifiers. Reconstruction benefits may come from explicit relationships and constraints. Integration benefits may come from typed interfaces and composition rules. Transfer benefits may come from invariants, adaptation operators, and failure cases. Spillover can be investigated through deliberately designed learning interventions and held-out tasks.

The resulting Language Extension Intelligence Dividend (LEID) should be measured against appropriate controls. An extension that improves accuracy but requires substantial authoring, retrieval, or validation overhead may have a different practical value from a compact extension with modest accuracy gains. Language Scaling is an additional research dimension, not a demonstrated scaling law or substitute for model and compute scaling.

## 12. UTN and the relay of intelligence units

Universal Type and Name (UTN) offers a candidate organization layer for growing intelligence languages. A typed name may identify a rule, metric, perspective, operator, method, or generation method. Its definition can link to native execution, evidence, applicability, and evolution records.

A minimal attribution record might take the following form:

```yaml
unit: Perspective.Temporal.Divergence
version: 0.1.0
source_boundary: declared_experimental_resources
candidate_mechanisms:
  - recovery
  - transfer
preserved_invariants:
  - compare_against_declared_baseline
adapted_elements:
  - object_type
  - time_window
validation_status: pending
residuals:
  - baseline_appropriateness_unverified
  - source_attribution_incomplete
```

This is an illustrative record, not a normative UTN specification. Names should not imply universal agreement or verified competence. Competing definitions, version differences, approximate correspondences, and unresolved types must be representable. See [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md).

A validated method can be relayed as a language unit, a native implementation, or both. Failures can likewise become learning resources. This enables an open cycle in which language supports intelligence recovery and newly validated intelligence enriches language.

## 13. Bottom-up experiment A: recovery versus reconstruction

Construct a small synthetic scoring-tree family with known rules, weights, dependencies, missing-value policies, and exceptions. Generate fresh randomized instances after selecting the model checkpoint. Retain the native reference implementation and hidden test cases.

Compare four conditions using the same model and inference configuration:

1. Task description without the target rule information.
2. Complete rule information in ordinary prose.
3. The same information distributed across several prose fragments.
4. Information-matched structured language with explicit identifiers and relations.

Require each condition to produce a machine-readable candidate tree and uncertainty report. Validate the output against the reference structure and execute both on hidden inputs, including boundary and contradiction cases. Repeat with paraphrases and randomized names. Score condition coverage, relation accuracy, exception preservation, execution agreement, invalid outputs, abstention quality, and total cost.

The difference between conditions 1 and 2 estimates the benefit of supplied rule information. Conditions 2 and 3 probe reconstruction under fragmentation. Conditions 2 and 4 compare representation formats, subject to information-equivalence checks. These contrasts do not isolate the model's internal mechanisms, but they provide behavioral evidence about resource-dependent recovery and reconstruction.

See [EX-002](../examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md) and [SPEC-006](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md).

## 14. Bottom-up experiment B: integration, transfer, and spillover

Create several synthetic relational schemas and a family of perspective-generation tasks. Separate development schemas from held-out schemas by semantic structure, not merely by table names. Include incompatible targets where transfer should be rejected.

Compare instance-only examples, examples plus natural-language method descriptions, information-matched structured method language, and structured method language with UTN resolution and native validation. Use additional ablations to separate the effects of identifiers, method information, representation format, and validation access. Keep the model fixed; report token budgets, tool calls, and authoring costs rather than assuming they are equal.

Evaluate valid SQL execution, semantic correctness, perspective coverage, nonredundancy, applicability judgment, and decision relevance using a predefined rubric and blinded review where feasible. Use repeated trials and report uncertainty intervals. An additional held-out task, such as generating anomaly-investigation perspectives in a different domain, can probe objective-relative spillover from the intervention.

A gain from supplying a method is not evidence that the language format alone caused the gain. A gain on a new schema is not necessarily evidence of cross-domain spillover. Report each contrast separately and preserve failed transfers.

## 15. Attribution, falsification, and research governance

A useful attribution workflow is: declare the boundary; identify candidate mechanisms; specify observable invariants; construct competing explanations; perform targeted interventions; validate natively; record residuals; and relay the evidence.

| Research proposition | Status | Potential counterevidence or limitation |
|---|---|---|
| Some apparent spillover can be explained through language-mediated recovery | Conceptual explanation; empirical extent unknown | Controlled cases where supplied structural information fails to explain the observed gain |
| Explicit structural language improves reconstruction | Testable hypothesis | No gain over information-matched prose or increased structural errors |
| Method language improves held-out transfer | Testable hypothesis | No improvement over matched examples or systematic negative transfer |
| Typed composition improves integration | Testable hypothesis | Interface overhead or composition failures outweigh benefits |
| Language Scaling produces measurable LEID | Testable hypothesis | Gains disappear under information, resource, and validation controls |

No single benchmark can establish the relative contribution of these mechanisms across all LLM capabilities. Historical training provenance, latent representations, memorization, inference-time search, and tool contributions may remain confounded. Behavioral evidence should not be presented as direct mechanistic interpretability evidence.

Related research includes transfer learning, compositional generalization, in-context learning, emergent abilities, knowledge extraction, program synthesis, and mechanistic interpretability. The proposed vocabulary is a synthesis for SI research, not a claim of priority over these fields. A systematic comparison is reserved for [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md).

## 16. Beyond language: new intelligence and world interaction

Language-mediated recovery cannot supply observations that have never been made or guarantee reliable execution of physical dynamics. A model may propose a world hypothesis from inherited knowledge, while sensors, simulations, or experiments supply evidence that confirms or refutes it.

The LMSI strategy is to inherit useful stock, localize the residual, and select the appropriate native computation or world model. New evidence may support a revised rule or method. After validation, that intelligence can be expressed in a language extension and relayed to other learners. This is a route for genuinely new knowledge to enter the language ecosystem, rather than a closed loop of model-generated assertions.

Specialized world models may also acquire competencies that are difficult to verbalize and may exhibit their own spillover. The comparative advantage of language-mediated and nonlinguistic learning must be assessed by task, cost, and evidence. See [LMSI-012](LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md) and [LMSI-013](LMSI-013-Selective-World-Modeling-and-World-Model-Ecology.md).

## 17. Conclusion and relay invitation

The surprise of LLM intelligence remains scientifically important. LMSI proposes that the surprise can be investigated more precisely by asking what intelligence was available, what was recovered, what had to be reconstructed, what was integrated, what was transferred, and what extended beyond a declared learning boundary.

The framework does not reduce intelligence to retrieval, nor does it deny emergence or spillover. It recognizes the rich intelligence already carried by language and the substantial work required to recover and transform it. It also preserves a research opening for capabilities that cannot be explained by the available evidence.

For a reader wishing to participate, begin with one method in a familiar domain. Separate its instances from its generative procedure. Express both in ordinary language and in a small structured extension. Test recovery, reconstruction, integration, and transfer against matched baselines. Publish the failed cases, costs, and unresolved attribution questions alongside successful results.

The strategic opportunity is to move from observing intelligence growth to deliberately improving the resources through which intelligence can be learned, generated, validated, and relayed.

**Do not only scale the learner. Scale the language it learns.**

---

**Navigation:** [Previous: LMSI-003](LMSI-003-Natural-Language-as-a-Universal-Intelligence-IR.md) · [Next: LMSI-005](LMSI-005-Language-Mediated-Metric-and-Structural-Computation.md) · [Repository overview](../README.md)

*Repository-relative references follow the planned v0.1.0 structure. Some linked artifacts may not yet exist during manuscript preparation. The external ISGFTR link identifies an earlier research direction; its contents have not been independently reviewed for this manuscript. No experiments reported in this paper have been executed.*
