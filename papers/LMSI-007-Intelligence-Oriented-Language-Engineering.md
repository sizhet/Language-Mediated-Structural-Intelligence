# LMSI-007 — Intelligence-Oriented Language Engineering

**Language-Mediated Structural Intelligence (LMSI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Research date:** 2026-11-29  
**Status:** Conceptual framework, illustrative design, and proposed validation  
**License:** Apache-2.0

## Abstract

Large language models learn from languages that already carry substantial human knowledge, structural intelligence, and method intelligence. If the learned language is itself a carrier of intelligence, its design becomes an engineering variable rather than a fixed environmental condition. This paper proposes Intelligence-Oriented Language Engineering (IOLE): the deliberate design, extension, organization, and evolution of languages to improve the recovery, composition, generation, execution, and verification of intelligence. IOLE complements rather than replaces model, data, and compute scaling. A relational database example illustrates the progression from ordinary SQL to explicit perspective representations and reusable perspective-generation methods. A growing intelligence lexicon organized through Universal Type and Name (UTN), native computational interfaces, and residual-driven revision provides a proposed architecture for incremental development. Controlled experiments distinguish the benefits of additional information from those of representation and method organization. The resulting research direction is Language Scaling: improving the intelligence resources expressed in the languages that AI learns and uses. Neither a quantitative scaling law nor a general performance advantage is established by this proposal.

**Keywords:** Language Scaling; IOLE; artificial intelligence languages; structural intelligence; perspective generation; method learning; UTN; native computation; language evolution; collective relay.

## 1. From understanding the learner to engineering what is learned

Consider a master technician teaching an apprentice how to diagnose an unfamiliar machine. Ordinary language can communicate comparisons, causal hypotheses, operating constraints, exceptions, and the order in which tests should be attempted. The apprentice need not share the teacher's internal computational representation to acquire part of the method.

The preceding LMSI papers use this observation to distinguish computational carriers from target intelligence structures. They also distinguish intelligence recovery from reconstruction, integration, transfer, and spillover. The resulting interpretation changes the engineering question.

If an LLM can recover intelligence from a language developed primarily for human communication, could a language deliberately designed for AI learning make additional intelligence more accessible? Could it express not only the products of reasoning but the methods that generate those products, the conditions under which methods apply, and the evidence by which they are corrected?

This is the transition from explaining existing capabilities to actively designing resources for new capabilities. It does not require abandoning natural language or building a new foundation model before conducting useful experiments.

**Do not only scale the learner. Scale the language it learns.**

## 2. Definition and scope of IOLE

Intelligence-Oriented Language Engineering is the design and controlled evolution of representational systems whose explicit objective is to improve the accessibility and effective use of intelligence by learners, interpreters, and collaborating agents.

An intelligence language may be a controlled natural language, a domain-specific notation, a typed vocabulary, a structured document format, a formal grammar, or a combination of these. It may be interpreted by an LLM, a deterministic parser, a native computational engine, or several cooperating components.

The term artificial intelligence language here denotes a language designed to carry intelligence for AI learning and use. It does not imply that every such language is independently intelligent, nor that it must replace a human language.

IOLE emphasizes five design targets:

- Structural accessibility: expose objects, relations, metrics, constraints, and perspectives.
- Operational accessibility: expose operators, operands, preconditions, and effects.
- Method accessibility: expose reusable calling paths and applicability conditions.
- Generative accessibility: expose methods for constructing and adapting structures and methods.
- Evolutionary accessibility: expose evidence, failures, residuals, revisions, and provenance.

These are design dimensions rather than mandatory stages. A small vocabulary extension may be useful without implementing all five. Conversely, a syntactically rich language may offer little benefit if its semantics are unclear or its interpreter cannot use them.

## 3. Language Scaling as an engineering direction

Parameter scaling changes the capacity of the learner. Data scaling changes the quantity and distribution of learning material. Compute scaling changes the resources available for training or inference. Language Scaling changes the organization and accessible intelligence content of the representations through which learning and operation occur.

These variables are not independent in practice. A new language can alter tokenization, training distributions, inference costs, and the data required for competence. Their separation is analytical: it makes different engineering interventions and their costs visible.

Language Scaling is not the mere addition of words, syntactic rules, or tokens. A successful extension should make a relevant structure or method easier to recover, call, compose, transfer, execute, or validate under specified conditions.

A proposed language can therefore be smaller than the natural-language descriptions it replaces. A compact, well-defined operator may remove repeated explanation while preserving access to its underlying method. Alternatively, an explicit representation may be longer but reduce ambiguity and expensive downstream repair. Both are possible benefits; neither should be assumed without measurement.

The LLM-NX framing developed in LMSI-011 describes successive or overlapping capability extensions, not measured multiples of intelligence. IOLE supplies one engineering route toward those extensions.

## 4. Residual-driven language design

The six capability boundaries and residual families in LMSI-006 provide starting points for language engineering. The objective is not to formalize everything. It is to identify which missing distinctions repeatedly prevent useful intelligence from being recovered or applied.

For each observed failure, record the task, subject, available information, language representation, model behavior, expected outcome, and resource budget. Localize the failure before choosing an intervention.

For example, a model that chooses an inappropriate comparison baseline may need a more explicit perspective representation. A model that selects the correct baseline but calculates an incorrect aggregate may need native execution. A model that lacks the required observations needs evidence acquisition, not a more elaborate grammar. A model that cannot transfer a successful procedure may need a method representation with explicit invariants and adaptation conditions.

The proposed design loop is:

1. Observe and localize a recurring residual.
2. Identify the structural or methodological distinction that matters.
3. Propose a minimal language extension and competing alternatives.
4. Define semantics, examples, counterexamples, and native interfaces.
5. Test interpretation, generation, execution, and transfer.
6. Compare benefits with learning, execution, and maintenance costs.
7. Retain, revise, branch, or retire the extension and relay unresolved residuals.

![Fig-005 — Intelligence-Oriented Language Engineering](../figures/Fig-005-Intelligence-Oriented-Language-Engineering.png)

*Figure 5. Proposed residual-driven language engineering loop. The figure is a planned repository artifact.*

## 5. An intelligence language unit

The unit of design need not be a word in the conventional linguistic sense. It may be an addressable intelligence structure with a name, a type, a semantic definition, an operational interface, and a revision history.

A conceptual unit schema is shown below. It is illustrative, not a finalized serialization standard.

```yaml
IntelligenceLanguageUnit:
  Identity: {Name, Type, Version}
  Semantics: {Purpose, Definition, Context, Applicability}
  Structure: {Inputs, Relations, Operators, Outputs}
  Method: {CallingPath, GenerationMethods, TransferMethods}
  Execution: {NativeInterfaces, Constraints}
  Validation: {Evidence, Confidence, Conformance, Residuals}
  Evolution: {Provenance, DeltaHistory, RelayInterfaces}
```

The braces in this schematic notation enumerate fields rather than supply field values. Concrete units should use a documented serialization and typed values. Fields may be omitted when inapplicable; omission must not silently mean that a precondition or validation requirement has been satisfied.

A unit can represent a metric, an operator, a rule, a perspective, a method, or a meta-method. Its name may function as a calling address to a richer definition. This enables semantic compression without requiring the learner to reconstruct the entire definition from the name alone.

The operational contract is more important than the label. Two units with similar names may have different baselines, scopes, or effects. Conversely, different names may resolve to equivalent or approximately equivalent structures. Such relations require explicit evidence and context.

## 6. A concrete starting point: SQL and perspective intelligence

A relational database is an attractive laboratory because its native operations are mature, execution is relatively inexpensive, and many outputs can be independently checked.

SQL already expresses powerful set-oriented operations. However, a valid query does not necessarily reveal why a particular view was selected, whose decision it serves, which alternatives were considered, or how another useful perspective should be generated.

Suppose a business manager asks which customers may be disengaging. A query might calculate the change in purchase frequency between two periods. That query is one implementation of a selected perspective. The broader intelligence includes the choice of time windows, customer eligibility, seasonal baseline, missing-data treatment, supporting metrics, and the decision that the result is intended to inform.

An LLM may infer these distinctions from ordinary language. IOLE asks whether an explicit perspective language can make their recovery and reuse more reliable or economical.

The purpose is not to claim that SQL cannot represent these distinctions through additional tables, metadata, or programs. It is to expose them as first-class learning and generation objects, regardless of the eventual implementation language.

## 7. Designing a perspective representation language

The following conceptual notation expresses a perspective before committing to a particular SQL dialect or database schema.

```text
PERSPECTIVE Customer_Retention_Risk
  SUBJECT Business_Manager
  OBJECT Customer
  PURPOSE Discover_Early_Disengagement_Signals
  METRICS Purchase_Frequency, Purchase_Interval,
          Revenue_Delta, Engagement_Delta
  BASELINES Historical_Self, Peer_Group, Seasonal_Pattern
  OPERATIONS Compare, Detect_Divergence,
             Aggregate_Weak_Evidence, Rank_Risk
  OUTPUT Ranked_Customers, Supporting_Evidence,
         Confidence, Residuals
  NEXT_PERSPECTIVES Revenue_Impact, Churn_Cause,
                    Intervention_Opportunity
END
```

This representation is deliberately incomplete as an executable specification. It does not yet define the metric formulas, thresholds, aggregation policy, data permissions, or statistical meaning of confidence. These are binding obligations rather than details the interpreter may invent.

A concrete binding could define purchase frequency as the number of distinct completed orders per eligible customer in each of two non-overlapping 30-day windows. A native SQL adapter could then implement the comparison. A seasonal baseline would require appropriate historical data and a separately defined comparison procedure.

The output should distinguish measured signals from predictions. A frequency decline is not proof of churn or its cause. If historical data are unavailable, the corresponding baseline should remain an explicit residual rather than be replaced by an undocumented assumption.

This distinction allows the perspective to be transferred across schemas while preserving the semantics that matter to the subject.

## 8. From representation language to generation language

A library of perspective descriptions is valuable, but a library of methods for generating perspectives can support a different capability. Instead of asking the model to recall a known view, we can ask it to adapt, combine, or generate views under explicit constraints.

```text
METHOD Generate_Divergence_Perspectives
  INPUT Existing_Perspective, Available_Metrics,
        Subject_Objective, Resource_Budget
  TRANSFORM Change_Baseline, Change_Time_Window,
            Change_Granularity, Regroup_Objects,
            Reverse_Comparison, Add_Comparison_Subject
  EVALUATE Evidence_Strength, Decision_Relevance,
           Information_Gain, Execution_Cost
  CONTROL Reject_Redundant_Candidates,
          Preserve_Unresolved_Residuals,
          Expand_Promising_Branches
  LEARN Record_Successful_Transformations,
        Record_Failed_Transformations,
        Propose_Confidence_Updates
END
```

This method language exposes a candidate-generation process. It does not guarantee that every generated perspective is meaningful. Each transformation needs applicability conditions: changing a time window may introduce seasonality; regrouping may conceal subgroup differences; reversing a comparison may change its interpretation.

Evaluation criteria must also be operationalized. Information gain may refer to reduction in uncertainty about a defined target, or to another explicitly specified measure. Decision relevance depends on the subject and intended action. A model's preference score alone does not establish either.

The generation method should produce candidate perspectives, their provenance, and unresolved questions. Native execution and independent assessment determine which candidates deserve retention.

LMSI-008 develops this distinction between Intelligence Representation Languages and Intelligence Generation Languages in greater depth.

## 9. Universal Type and Name as language infrastructure

As intelligence languages grow across domains, incompatible naming and implicit semantic assumptions can undermine transfer. Universal Type and Name (UTN) offers a proposed organizational layer for addressing this problem.

A type identifies structural semantics and expected interfaces. A name addresses a particular unit or family of units. Versioned resolution connects the name to definitions, examples, implementations, and evidence. The same unit may participate in multiple classifications or organizational planes.

For instance, `Perspective.Temporal.Divergence` might resolve to a perspective-generation method with explicit time-window, baseline, and comparison contracts. A SQL implementation and a sensor-analysis implementation could share some structural semantics without sharing a grammar or execution engine.

Universal does not mean uniform. UTN should permit local languages, uncertain classifications, competing definitions, aliases, and partial equivalences. A type hierarchy must not force unrelated perspectives into a single rigid tree.

Language engineering also provides new growth resources for UTN. Natural-language corpora, domain languages, method traces, and execution residuals can expose previously unnamed structures. LLMs may propose candidate names and types; validation and governance determine whether they enter the shared lexicon.

## 10. Learning and serving without mandatory retraining

IOLE can be investigated at several implementation levels.

At the lowest-cost level, an existing model receives a small glossary, examples, and a structured output contract in context. Retrieval can supply additional definitions and method units when needed. A parser or tool interface can enforce selected structural constraints.

At a subsequent level, repeated examples and verified traces can become training or fine-tuning resources. Continued pretraining or tokenizer changes may be investigated when the language is mature enough and the expected benefits justify the expense.

These alternatives should not be conflated. Improved in-context performance does not establish parameter learning. Fine-tuning on a fixed grammar does not establish general method transfer. Successful parsing does not establish semantic understanding.

A useful early design principle is to keep language definitions external, versioned, and inspectable. This permits rapid revision and comparison without requiring a new model for every vocabulary change. Whether later internalization improves efficiency or generalization remains an empirical question.

## 11. Native computation and conformance

A language can express a method without being the engine that executes it. IOLE should therefore provide explicit interfaces to native computation rather than relying on linguistic plausibility as evidence of correctness.

A proposed serving path is: interpret request; resolve language units; bind inputs; check preconditions; generate a candidate plan; execute through an authorized native interface; compare results against acceptance criteria; record evidence and residuals.

For SQL, the adapter should check schema compatibility, metric definitions, join cardinality, null handling, permissions, and query cost. Early experiments can use read-only synthetic databases and bounded queries. A syntactically valid statement that computes the wrong metric fails semantic conformance even if it executes successfully.

For dynamic systems, the adapter may require fresh state observations, time constraints, and feedback. For formal reasoning, it may require a proof checker or exact arithmetic. These are not interchangeable verification mechanisms.

Conformance Before Runtime means checking what can be checked before execution, while retaining runtime and post-execution checks for properties that cannot be established in advance. An unresolved obligation should remain visible in the output.

## 12. Language Extension Intelligence Dividend

The Language Extension Intelligence Dividend (LEID) is a proposed evaluation concept: the change in effective task capability attributable to a language intervention under a specified comparison protocol.

Potential dividends include semantic compression, structural recovery, addressability, composability, method transfer, learning efficiency, and collaboration. They should be reported alongside costs rather than combined into an unexplained intelligence score.

For example, a structured perspective language might increase the proportion of semantically correct queries while increasing prompt length. A UTN lexicon might reduce repeated explanation after an initial learning cost. A generation language might improve held-out perspective discovery while requiring more native executions. Each result has a different engineering interpretation.

Structural Intelligence Density is likewise a proposed measurement direction, not an intrinsic property of a string. It depends on the learner, the task, the available definitions, and the resource accounting boundary. Compression that hides essential assumptions is not a dividend.

The relevant question is whether a language extension yields a favorable capability–cost tradeoff over its intended lifetime and use distribution.

## 13. A bottom-up SQL validation laboratory

A controlled experiment can use a synthetic relational database with customers, orders, products, and engagement events. Construct training examples and held-out tasks that require different baselines, groupings, temporal comparisons, and decision perspectives. Keep reference metric definitions and expected results independent of model-generated answers.

| Group | Available representation and support |
|---|---|
| A | Ordinary natural-language task and SQL interface |
| B | Detailed natural-language descriptions matched to the semantic information in C |
| C | Explicit perspective representation language |
| D | C plus perspective-generation methods |
| E | D plus UTN resolution, native conformance checks, and residual feedback |

Use the same base model, database snapshot, task distribution, and comparable resource limits. Provide equivalent basic execution access where the representation itself is the variable. Record the extra feedback and tool calls in E rather than attributing the entire improvement to language syntax.

The B–C comparison is central: it helps distinguish the value of organization from the value of simply supplying more information. To isolate the D–C effect, add a detailed natural-language method control containing the same transformations. To isolate E, ablate UTN resolution, conformance checks, and feedback separately where resources permit.

Measure semantic SQL correctness, execution-result agreement, valid nonredundant perspective coverage, held-out schema transfer, decision relevance under a predefined rubric, residual localization, token consumption, latency, tool calls, and authoring effort. Use repeated trials and report uncertainty and failures. For open-ended perspectives, use blinded assessment and disclose inter-rater disagreement rather than assuming a complete gold list.

A minimal first experiment needs no retraining: compare B and C on a small set of fixed perspectives, then introduce generation methods only after the representation contract is stable.

## 14. Testable hypotheses and falsification

The following local hypotheses operationalize the proposed IOLE direction. They are not replacements for the repository-wide hypothesis registry.

- IOLE-H1: explicit structural representations improve semantic recovery relative to information-matched natural language for selected tasks.
- IOLE-H2: explicit generation methods improve valid perspective discovery and transfer relative to representation-only support and matched natural-language method controls.
- IOLE-H3: versioned UTN resolution reduces repeated definition and adaptation costs over a sufficiently repeated task distribution.
- IOLE-H4: residual-driven revision improves held-out conformance without disproportionate growth in language complexity or regression rates.

Predefine meaningful effect sizes and resource limits for each laboratory. A null result, an advantage that disappears under information matching, or a gain that is outweighed by maintenance cost weakens the corresponding hypothesis. A benefit confined to familiar examples does not establish transfer. A syntactic advantage without semantic improvement supports only a narrower claim.

Record negative results and alternative explanations as first-class research outputs. In particular, distinguish representation benefits from extra examples, retrieval, native execution, feedback, and additional inference computation.

## 15. Language–intelligence co-evolution and governance

A mature intelligence language should not be treated as a permanently frozen ontology. New observations and methods may reveal missing types, inadequate operators, or previously unrecognized perspectives. The learner can participate in proposing extensions to its own language resources.

The proposed co-evolution cycle connects human experts, LLMs, native computational engines, and collective contributors. A candidate extension begins with a residual or opportunity, receives a provisional identity, undergoes semantic and operational tests, and is promoted only within its validated scope. Failed proposals remain available as evidence rather than disappearing from the research history.

A practical registry should distinguish experimental, accepted, deprecated, and rejected units; preserve versioned dependencies; and allow rollback. Competing units may coexist when their applicability differs or evidence remains inconclusive. Changes to definitions must trigger appropriate regression checks on dependent methods.

This is where SI contributes beyond external computation. A verified SI algorithm can serve simultaneously as a native executable capability, a language-mediated learning resource, and a UTN-addressable unit for collective relay. Method learning can produce new language resources; language engineering can in turn make methods more accessible to learners.

The loop is not self-validating. Independent evidence, held-out tasks, and external criticism are needed to prevent generated definitions and synthetic examples from reinforcing the same errors.

## 16. Boundaries, related directions, and research openings

IOLE overlaps with controlled natural languages, domain-specific languages, knowledge representation, ontologies, semantic parsing, program synthesis, tool learning, and synthetic training-data design. Its proposed emphasis is the joint engineering of intelligence representation, method generation, native validation, and language evolution as a Language Scaling program. This paper does not establish historical priority; a systematic comparison belongs in the related-work research artifact.

Expressivity does not imply learnability. A more formal language can increase cognitive or computational burden. A rigid grammar can suppress useful unexpected perspectives. A compact vocabulary can conceal ambiguity. A model may imitate the surface form of a method without recovering its operational semantics.

Accordingly, preserve natural-language interaction, explicit unknown or OTHERS cases, competing interpretations, and routes to new observations. Prefer minimal extensions that address demonstrated residuals over speculative universal grammars. Evaluate whether a deterministic tool, richer data, or a better model is a more economical intervention.

The same caution applies to world intelligence. A language describing spatial relations, state changes, and actions can organize learning and model selection, but cannot supply missing physical evidence or replace every continuous simulation and control mechanism. LMSI-012 and LMSI-013 develop the complementary world-model ecology.

Open questions include how to choose a useful granularity for language units, how to measure long-term learning and maintenance costs, when to internalize an external lexicon into model parameters, and how to govern cross-domain semantic transfer without premature unification.

## 17. Conclusion and relay

The intelligence accumulated in natural language is not merely a historical resource that AI must passively inherit. It suggests an engineering opportunity: deliberately improve the languages through which intelligence is represented, generated, learned, executed, and evolved.

IOLE proposes a low-cost entry into that opportunity. Start with a concrete residual, construct a minimal extension, compare it with information-matched alternatives, bind it to native computation, and retain only the improvements supported by evidence. A small domain language can become a useful research contribution without a new foundation model or a universal grammar.

The next step is to distinguish languages that represent intelligence structures from languages that express the methods by which those structures are generated. This transition is developed in [LMSI-008 — Intelligence Representation and Generation Languages](LMSI-008-Intelligence-Representation-and-Generation-Languages.md).

**Language Scaling is not simply learning more language. It is engineering more accessible, generative, and verifiable intelligence into the languages that learners use.**

### Repository connections

- [LMSI-003 — Natural Language as a Universal Intelligence IR](LMSI-003-Natural-Language-as-a-Universal-Intelligence-IR.md)
- [LMSI-006 — Language Intelligence Boundaries and Residuals](LMSI-006-Language-Intelligence-Boundaries-and-Residuals.md)
- [LMSI-009 — Language Extension Intelligence Dividend](LMSI-009-Language-Extension-Intelligence-Dividend.md)
- [LMSI-010 — UTN-Based Growing Intelligence Languages](LMSI-010-UTN-Based-Growing-Intelligence-Languages.md)
- [SPEC-001 — Language Intelligence Unit](../specs/SPEC-001-Language-Intelligence-Unit.md)
- [SPEC-003 — Perspective Representation Language](../specs/SPEC-003-Perspective-Representation-Language.md)
- [SPEC-004 — Perspective Generation and Method Language](../specs/SPEC-004-Perspective-Generation-and-Method-Language.md)
- [EX-003 — SQL Perspective Representation Lab](../examples/EX-003-SQL-Perspective-Representation-Lab.md)
- [EX-004 — SQL Perspective Generation and Transfer Lab](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Links to planned artifacts are intentional forward references. The language notations are illustrative proposals, not executable standards. Experiments have not been run, and no empirical scaling law or comparative performance advantage is established.
