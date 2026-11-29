# LMSI-010 — UTN-Based Growing Intelligence Languages

**Language Scaling through Addressable, Composable, and Evolving Intelligence Units**

| Field | Value |
|---|---|
| Research program | Language-Mediated Structural Intelligence (LMSI) |
| Authors | Sizhe Tan & GPT-Obot |
| Version | v0.1.0 |
| Research date | 2026-11-29 |
| Status | Research proposal and conceptual architecture |
| License | Apache-2.0 |

## Abstract

If language can carry structural intelligence, engineering a richer language becomes a possible means of extending the effective intelligence of a language model. Yet a growing family of artificial intelligence languages introduces a second problem: how can their intelligence units be identified, discovered, interpreted, composed, executed, validated, and evolved without repeatedly reconstructing their meaning? This paper proposes Universal Type and Name (UTN) as an organizational infrastructure for Intelligence-Oriented Language Engineering (IOLE). A UTN-based intelligence lexicon extends the role of vocabulary from lexical reference to addressable structural and methodological resources. Types describe semantic and operational contracts; names identify resources; resolution connects requests to candidate implementations; evidence and residuals govern their use and evolution. Conversely, artificial language engineering supplies UTN with new types, names, methods, perspectives, and organizational relationships. We formulate this reciprocal process as the UTN–Language Co-Evolution Hypothesis, distinguish universality from uniformity, and propose a bottom-up SQL perspective laboratory with information-matched controls. The architecture is a research proposal, not a demonstrated interoperability standard or an established scaling law.

**Keywords:** Language Scaling, UTN, intelligence lexicon, method learning, semantic addressability, structural intelligence, language evolution, collective relay.

## 1. From familiar words to intelligence addresses

A researcher who says “localize the residual” may intend much more than the dictionary meanings of three words. Within an established research practice, the expression can invoke a comparison, a discrepancy, a search for its source, a refinement of granularity, and a decision about the next experiment. The expression becomes useful because its participants share a body of operational knowledge.

The same phenomenon occurs in engineering. A database analyst may request a year-over-year comparison without restating the entire procedure for constructing time windows, aligning populations, computing differences, and handling missing observations. A short expression activates a larger structure.

Natural language already provides this kind of compression. Artificial intelligence languages could make the relationship between expression and structure more explicit, inspectable, and reusable. The opportunity is not simply to invent additional words. It is to establish a growing correspondence between language units and intelligence units.

The preceding papers establish the motivation: [LMSI-007](LMSI-007-Intelligence-Oriented-Language-Engineering.md) introduces IOLE; [LMSI-008](LMSI-008-Intelligence-Representation-and-Generation-Languages.md) distinguishes representation from generation languages; [LMSI-009](LMSI-009-Language-Extension-Intelligence-Dividend.md) proposes measuring the resulting dividend. This paper asks how the resources of such languages can be organized over time.

## 2. Why a growing intelligence language needs organization

Consider independently developed languages for SQL perspectives, mechanical diagnosis, robot control, scientific experiments, and method learning. Each may be useful in isolation. As their vocabularies grow, however, several problems arise:

- Different names may refer to operationally similar methods.
- Identical names may conceal incompatible assumptions or units.
- A general method may have multiple domain-specific implementations.
- A valid representation may not identify an executable implementation.
- A newly discovered method may have insufficient evidence for promotion.
- A revised definition may invalidate an earlier calling path.

These are not merely parsing problems. They concern the organization and governance of intelligence. A language extension that ignores them can increase ambiguity, integration costs, and verification burdens even while increasing expressivity.

UTN is proposed as a means of making such distinctions explicit. Its value must be measured against simpler alternatives, including ordinary documentation, typed function registries, and existing ontology systems.

## 3. Universal Type and Universal Name

For this paper, UTN is treated as an architectural principle with two complementary responsibilities.

**Universal Type** specifies the structural meaning and expected contract of an intelligence unit. A type can describe required inputs, output forms, relations, applicable operators, constraints, and validation obligations. It may also specify whether a unit represents an object, a perspective, an operation, a method, or a method-generation procedure.

**Universal Name** provides a resolvable identity for a particular intelligence resource. A name can refer to a definition, implementation, method variant, or versioned artifact. Its scope and provenance must be explicit; a human-readable name alone is not necessarily globally unique.

Type and name should not be conflated. Two implementations may satisfy the same type while differing in performance, cost, or evidence. Conversely, two resources with similar names may satisfy different contracts.

| Organizational concern | Proposed responsibility |
|---|---|
| Identity | Stable resource identifier and version |
| Type | Semantic and operational contract |
| Discovery | Candidate retrieval by name, type, purpose, or evidence |
| Resolution | Context-dependent selection or explicit ambiguity |
| Composition | Contract compatibility and constraint checking |
| Governance | Evidence, confidence, provenance, and residuals |
| Evolution | Versioned changes, compatibility, and relay |

A name is an address to intelligence, not proof that intelligence exists at that address. A type declaration is a claim about a contract, not proof of conformance.

## 4. Universal does not mean uniform

The proposed universality concerns interoperability and discoverability, not the imposition of one grammar, ontology, or type tree on every domain.

A robot action language may require continuous state and timing constraints. A SQL perspective language may require relational schemas and aggregation semantics. A mathematical proof language may require formal inference rules. Each should retain its native strengths.

UTN can provide mappings among these resources where meaningful. A mapping may be exact, conditional, approximate, directional, or unresolved. For example, detecting a deviation from a historical baseline may be a transferable method family, while the definition of a valid baseline differs across customer analytics and machine monitoring.

Multiple classification planes may coexist: structural type, functional purpose, domain, execution substrate, evidence maturity, and subject perspective. None is assumed to provide a complete organization by itself. The multi-plane principle avoids forcing every resource into a single inheritance hierarchy.

## 5. The UTN-based intelligence lexicon

A conventional dictionary primarily explains expressions. A UTN-based intelligence lexicon is proposed to connect expressions to structured resources, including their operational and evolutionary interfaces.

![UTN-Based Growing Intelligence Lexicon](../figures/Fig-008-UTN-Based-Growing-Intelligence-Lexicon.png)

*Figure 8. Proposed organization of language units, UTN identities, method resources, native execution, and evolutionary feedback.*

An entry may contain the following groups of information:

| Group | Illustrative fields |
|---|---|
| Identity | Name, Type, Version, Namespace |
| Semantics | Purpose, Definition, Context, Applicability |
| Structure | Inputs, Relations, Operators, Outputs |
| Method | CallingPath, GenerationMethods, TransferMethods |
| Execution | NativeInterfaces, Constraints |
| Validation | Evidence, Confidence, Conformance, Residuals |
| Evolution | Provenance, DeltaHistory, RelayInterfaces |

This is a conceptual schema aligned with [SPEC-001](../specs/SPEC-001-Language-Intelligence-Unit.md) and [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md). Not every entry requires every field. A lightweight alias and a safety-critical executable method should have different admission requirements.

The lexicon should distinguish a definition from an implementation and a proposed implementation from a validated one. Otherwise, the appearance of structure may conceal a lack of operational intelligence.

## 6. Bottom-up example: temporal divergence

Suppose an analyst wants to discover customers whose recent behavior diverges from their historical behavior. Ordinary SQL can implement a selected comparison, but does not by itself specify why the comparison is valuable, which alternatives should be considered, or when the result should be rejected.

A conceptual intelligence-language entry could be:

```yaml
Name: Perspective.Temporal.Divergence
Type: PerspectiveGenerationMethod
Version: 0.1.0
Purpose: Discover meaningful temporal divergence
Inputs:
  - Object
  - Metric
  - TimeWindow
  - Baseline
  - SubjectObjective
Operations:
  - ChangeTimeWindow
  - CompareBaseline
  - DetectDelta
  - ScoreSignificance
Outputs:
  - CandidatePerspectives
  - SupportingEvidence
  - Residuals
NativeInterfaces:
  - SQL
  - TimeSeriesEngine
Validation:
  - BaselineConsistency
  - EvidenceSufficiency
  - DecisionRelevance
Evolution:
  - MethodTransfer
  - ResidualLocalization
  - TypeRefinement
Status: Proposed
```

The notation is illustrative, not a runnable specification. In particular, `ScoreSignificance` must be resolved to an explicit statistical or decision-oriented scoring method; the name does not define one.

A model receiving this entry can attempt to construct a perspective, propose an implementation, and identify missing information. The native engine can execute the selected computation. A validator can check whether the result satisfies the intended comparison.

The same entry may support machine-monitoring perspectives, but transfer requires new bindings for measurement units, sampling rates, operating regimes, and the cost of false alarms. The transferable structure is a candidate method, not a guarantee of domain equivalence.

## 7. Intelligence units beyond words

A growing intelligence language may contain several families of units:

- Object units identify entities and their relevant state.
- Metric units define measurements, scales, units, and comparison rules.
- Operator units define transformations and constraints.
- Perspective units describe subject-dependent views of a structure.
- Method units organize operations into conditional calling paths.
- Generation units produce candidate structures or methods.
- Evaluation units judge evidence, conformance, and utility.
- Evolution units govern revision, falsification, and relay.

These families are neither exhaustive nor necessarily disjoint. A perspective may itself be an operator; a method may become an object of a meta-method. A UTN system should permit these roles to be represented without losing the distinction between describing, generating, and executing a resource.

The central extension is from a word as a semantic reference to a language unit as a potential calling address for a structured intelligence resource.

## 8. Name resolution as an intelligence operation

A useful resolver must do more than match strings. Given a request, it should identify candidate resources, assess applicability, and preserve uncertainty when selection is underdetermined.

A proposed resolution path is:

```text
Request + Subject Objective + Context
    -> Candidate Names and Types
    -> Semantic and Contract Filtering
    -> Evidence / Cost / Applicability Evaluation
    -> Selected Resource or Candidate Set
    -> Native Execution or Clarification
    -> Validation and Explicit Residual
```

Exact identifiers may permit deterministic lookup. Approximate requests may require LLM-assisted interpretation or retrieval. Contract checks should be performed independently where possible. A high semantic similarity score must not override incompatible units, missing permissions, or failed preconditions.

For example, a request for “growth” could refer to absolute difference, percentage change, compound growth, or growth relative to a peer group. If the choice materially affects a decision, the resolver should expose the alternatives rather than silently selecting one.

Resolution can itself become a learnable method: successful and failed resolutions provide evidence for improving candidate retrieval, disambiguation, and context-sensitive ranking.

## 9. Composition and native conformance

Addressable resources become more valuable when they can be composed. A candidate calling path might combine cohort selection, baseline construction, delta computation, evidence scoring, and perspective ranking.

Composition requires more than compatible-looking names. Output schemas, measurement units, temporal alignment, assumptions, side effects, and resource budgets must be checked. A method expecting a normalized rate should not silently consume a raw count.

The LLM can propose a calling path; a structural controller can check contracts; native engines can execute the operations; independent tests can evaluate the outcome. This division preserves the distinction between language-mediated intelligence and native computation established in [LMSI-005](LMSI-005-Language-Mediated-Metric-and-Structural-Computation.md).

A failed contract check is not simply an error to suppress. It is an explicit residual that may reveal a missing conversion method, an overly broad type, or an incorrect assumption about equivalence.

## 10. UTN gains a new growth environment

The relationship is reciprocal. UTN may help organize artificial intelligence languages, but those languages also supply UTN with new resources for growth.

Natural language contains implicit structural patterns that an LLM can help identify. Domain language engineering makes some of these patterns explicit. Method learning produces candidate calling paths and generation procedures. Native computation reveals missing contracts and operational residuals. Cross-domain transfer exposes both shared structures and important differences. Collective learning supplies alternative definitions, counterexamples, and implementations.

The resulting growth environment is broader than a manually maintained naming system. UTN can become a participant in the organization of emerging intelligence resources, while remaining subject to independent evidence and governance.

## 11. The UTN–Language Co-Evolution Hypothesis

We propose the following feedback loop:

```text
Natural and Artificial Language Intelligence Stock
    -> Structural Discovery
    -> Candidate UTN Types and Names
    -> Language Extension and Organization
    -> LLM Learning, Retrieval, and Method Generation
    -> Native Computation and Independent Validation
    -> Evidence, Residuals, and Versioned Evolution
    -> Enriched Language Intelligence Stock
```

The hypothesis is that this loop can improve effective intelligence by reducing repeated reconstruction, enabling composition, and accumulating validated methods. The reverse direction is equally important: improved language expression may reveal structures that require new UTN types, mappings, or organizational planes.

This is not a claim that the loop necessarily converges or that vocabulary growth automatically improves intelligence. Without falsification, it could accumulate redundant names, incorrect abstractions, or self-reinforcing model-generated errors.

A successful loop must demonstrate improvement on independent tasks, not merely increasing registry size or agreement among models exposed to the same definitions.

## 12. Growing types, confidence, and explicit leftovers

Early language units may be incomplete. Requiring mature definitions before recording any candidate would discard useful weak evidence. Promoting every candidate immediately would contaminate the shared lexicon.

A proposed lifecycle is `Proposed -> Experimental -> Validated within Scope -> Deprecated or Superseded`, with rejection possible at any stage. Validation is scoped to a contract, implementation, and test environment; it is not universal certification.

Competing types and approximate mappings should coexist when evidence is insufficient. An explicit OTHERS or unresolved category can preserve observations that do not fit current definitions. Confidence should attach to specific claims and contexts rather than to a name as an undifferentiated scalar.

LLM-assisted evaluation may propose type refinements or identify a structural delta during registry construction. Such judgments are candidate evidence, not independent confirmation. Controlled imitation, transfer experiments, and native validation can help mature the corresponding resources.

Versioned deltas should record what changed, why, which tests were affected, and whether earlier calling paths remain compatible. Silent semantic changes undermine both reproducibility and collective relay.

## 13. UTN and incremental LLM NX

UTN offers a possible organizational foundation for the conceptual LLM NX progression developed in [LMSI-011](LMSI-011-LLM-NX-and-Intelligence-Oriented-Language-Scaling.md).

| Conceptual layer | Potential UTN contribution |
|---|---|
| LLM 1X | Recover and identify implicit language intelligence |
| LLM 2X | Organize explicit structural representation languages |
| LLM 3X | Resolve and compose method and generation resources |
| LLM 4X | Organize evaluation, falsification, and evolution methods |
| LLM NX | Coordinate a growing ecology of domain languages |

These labels describe capabilities, not measured performance multipliers or required model generations. An existing model may access new lexicon entries through context, retrieval, or tools. Persistent parameter learning would require separate evidence, such as successful held-out evaluation after external resources are removed.

The incremental route is attractive because a language unit can be developed and validated without retraining the entire model. Whether external access or internalized learning is preferable depends on frequency of use, reliability, latency, and lifecycle cost.

## 14. Bottom-up validation laboratory

The initial experiment should use a small relational database, a fixed base model, a defined set of perspective-generation tasks, and independently specified expected properties. Begin with temporal divergence and cohort comparison, then transfer to a held-out schema.

| Group | Resources |
|---|---|
| A | Ordinary natural-language request and SQL tools |
| B | Detailed natural-language descriptions of perspectives and methods |
| C | Information-matched structured language without UTN resolution |
| D | Same structured resources with UTN identity and resolution |
| E | Group D plus versioned evidence, validation, and residual feedback |

Groups B and C should contain equivalent substantive information. Groups C and D should share the same resource contents, native tools, and retrieval budget wherever possible. A separate ablation can compare exact-name lookup, semantic retrieval, and type-aware resolution. Group E evaluates the combined governance loop rather than isolating naming alone.

Use held-out tasks with ambiguous names, incompatible units, competing implementations, and revised definitions. Record model version, prompts, registry snapshots, execution traces, and token and tool budgets. Repeat trials to estimate variability. A blinded evaluator should assess decision relevance using a predefined rubric; executable SQL correctness should be tested against independent fixtures.

Primary measures include correct resolution rate, ambiguity detection, valid composition rate, native conformance, transfer performance, and cost per verified result. Secondary measures include token consumption, registry construction and maintenance effort, and the number of useful residuals discovered.

The experiment is proposed, not executed. [EX-006](../examples/EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md) is intended to provide a concrete laboratory companion.

## 15. Testable hypotheses and falsification

| Hypothesis | Prediction | Evidence against the hypothesis |
|---|---|---|
| Addressability | UTN reduces repeated explanation and resolution cost | No cost reduction at matched correctness |
| Composition | Type-aware resolution improves valid calling paths | Equal or worse conformance than simpler registries |
| Transfer | Explicit method identities improve held-out schema transfer | Gains disappear when information and retrieval are matched |
| Evolution | Versioned evidence and residuals improve later task performance | Registry growth produces no improvement or increases errors |
| Multi-plane organization | Multiple views improve discovery of applicable resources | Additional planes add cost without useful retrieval gains |

The relevant dividend is net of construction, maintenance, resolution, and verification costs. A positive result in one domain would not establish universal effectiveness. Negative results should be preserved as relay resources rather than removed from the record.

Existing approaches in ontology engineering, semantic web identifiers, type systems, package registries, API schemas, and tool discovery are important baselines. UTN's proposed contribution here is their integration into a growing intelligence-language and method-learning loop. Novelty relative to specific prior systems requires a separate literature review and empirical comparison.

## 16. Open residuals and collective relay

Several questions remain open. How should independently developed namespaces interoperate? Which equivalence mappings can be checked automatically? How can a resolver distinguish genuine structural transfer from superficial analogy? What is the appropriate granularity of an intelligence unit? When should a frequently called resource be internalized into model parameters? How should conflicting subject perspectives be represented without treating one as universally correct?

A minimal relay contribution need not introduce a complete language. It may consist of a type definition, a method entry, a counterexample, an executable adapter, or a measured comparison against a simpler registry. Each contribution should identify its scope, provenance, evidence, and unresolved residuals.

This provides three potential value channels for structural intelligence research: executable native computation, language-mediated learning resources, and UTN-based organization and relay. A single validated method may contribute to all three without requiring them to be identical.

See [EXT-005](../extensions/EXT-005-UTN-Language-Co-Evolution-and-Multi-Plane-Organization.md), [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md), and the [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) for the intended continuation.

## 17. Conclusion

Language Scaling raises a question beyond the size of a vocabulary: how can a growing language organize the intelligence that its expressions carry? UTN offers a candidate infrastructure for addressing, resolving, composing, validating, and evolving those resources while preserving domain diversity and uncertainty.

Artificial intelligence languages may provide UTN with a broad new growth environment. UTN may in turn help those languages become more reusable, interoperable, and capable of collective evolution. The reciprocal benefit remains a hypothesis to be tested through small, controlled, independently verifiable experiments.

> In the past, UTN organized existing intelligence. Through the organization of growing intelligence languages, UTN may also participate in the generation of intelligence itself.

**Do not only scale the learner. Scale the language it learns — and organize the intelligence that language carries.**

---

*Repository note: figure and companion-document links follow the planned LMSI repository structure. They are intended to resolve as the corresponding artifacts are completed. No experimental results are asserted in this paper.*
