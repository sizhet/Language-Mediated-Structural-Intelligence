# LMSI-005 — Language-Mediated Metric and Structural Computation

**Language-Mediated Structural Intelligence (LMSI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Research date:** 2026-11-29  
**Status:** Conceptual research, illustrative algorithms, and proposed validation  
**License:** Apache-2.0

## Abstract

Natural language carries not only descriptions of objects and relationships but also instructions for comparing, aggregating, transforming, selecting, and evolving structures. This paper investigates how large language models (LLMs) may recover such operational intelligence from language and how Structural Intelligence (SI) can make it explicit, executable, and verifiable. We distinguish mathematical metric spaces from the broader metric-indexed and structural spaces used in practical reasoning. A language-to-structure pattern library is proposed for measurement, evidence, relations, rules, state transitions, perspectives, methods, and meta-methods. Worked diagnostic and SQL examples illustrate the separation of linguistic interpretation, structural reconstruction, native execution, and validation. A residual-driven round-trip protocol and controlled experiments establish a route toward testing Language Scaling through deliberately enriched operational languages. The proposed interfaces are conceptual; no experimental performance or universal computational equivalence is claimed.

**Keywords:** Language Scaling; metric intelligence; structural computation; language IR; native execution; weak evidence; perspective; Calling Path; UTN; method learning; conformance.

## 1. From describing intelligence to expressing operations

Consider a technician teaching an apprentice how to diagnose a machine. The technician says: compare the vibration with the machine's normal operating baseline; check whether temperature is rising under comparable load; if both signals persist, investigate the bearing before replacing unrelated components; if lubrication is inadequate, inspect it before committing to a bearing diagnosis.

The apprentice receives much more than a collection of facts. The instruction specifies measurements, reference conditions, temporal comparisons, evidence combinations, conditional branches, and a provisional order of investigation. It also implicitly limits the conclusions that may be drawn from the observations.

No explicit matrix, graph, or program is necessary for the technician to communicate this operational structure. Yet an implementation could use all three. This is a useful starting point for understanding why language learning may yield competence in tasks that do not appear linguistic at their native computational level.

The central question is not whether language itself performs every operation it describes. It is whether language carries enough operational intelligence for a learner to reconstruct, select, and coordinate the appropriate operations.

[LMSI-003](LMSI-003-Natural-Language-as-a-Universal-Intelligence-IR.md) develops the representation argument. The present paper extends it from structural description to structural computation. This extension provides a bridge to [Intelligence-Oriented Language Engineering](LMSI-007-Intelligence-Oriented-Language-Engineering.md).

## 2. Metric space and metric-indexed intelligence

A mathematical metric space is a pair (X, d), where d is a nonnegative, symmetric distance satisfying identity of indiscernibles and the triangle inequality. A Euclidean space is one familiar instance. Not every practical score, similarity, directional relation, or preference satisfies these axioms.

LMSI therefore distinguishes three concepts:

- **Mathematical metric space:** a domain with a distance satisfying the metric axioms.
- **Metric-indexed structure:** objects characterized by measurements, scores, uncertainties, reference values, or other named indices.
- **Target structural space:** a domain with its own objects, relations, admissible transformations, constraints, and evaluation semantics, whether or not it has a mathematical metric.

A customer's purchase frequency, a machine's vibration amplitude, and a rule's confidence may all be called metrics in engineering discourse. They are not necessarily distances. Likewise, a directed dependency graph or a Boolean rule system need not be treated as a Euclidean space to be represented by language.

This distinction matters because the computational carrier of an LLM can use vectors and tensors without forcing the target intelligence to adopt vector-distance semantics. Conversely, the ability to discuss a graph or a metric does not establish that the model internally implements its native algorithms.

See [LMSI-002](LMSI-002-Computational-Carrier-and-Target-Intelligence-Spaces.md) for the three-space framework.

## 3. The anatomy of a language-mediated operation

An operational expression can be analyzed into a subject, purpose, operands, reference conditions, operator, constraints, output, and validation procedure. Some fields may be implicit in ordinary language.

For example, “find customers whose purchasing frequency has declined relative to their own history” contains an object class, a measurement, a comparison direction, and a baseline. It leaves the time windows, exposure normalization, missing-data policy, and significance threshold unresolved.

A conceptual representation is:

```yaml
Operation:
  Name: Compare.Customer.PurchaseFrequency
  Subject: RetentionAnalyst
  Purpose: IdentifyCandidatesForReview
  Object: Customer
  Metric: PurchasesPerObservedDay
  Reference: HistoricalSelf
  Operator: DirectionalDelta
  Parameters:
    CurrentWindow: unresolved
    BaselineWindow: unresolved
    Threshold: unresolved
  Output: CandidateCustomersWithEvidence
  Residuals:
    - WindowSelection
    - MissingObservationPolicy
    - DecisionThreshold
```

The unresolved fields are not defects to be silently filled by a model. They are addressable residuals. A question, a declared default, a sensitivity analysis, or a native computation may resolve them. The appropriate response depends on the cost and consequences of an incorrect assumption.

A language extension can make frequently implicit fields explicit without requiring every ordinary sentence to become a formal program.

## 4. A growing language-to-structure pattern library

The following pattern families are proposed as starting points, not as an exhaustive ontology. A single utterance may instantiate several families simultaneously.

| Family | Typical linguistic expression | Target operation | Native verification |
|---|---|---|---|
| Metric | Higher than its historical baseline | Compare, normalize, rank | Units, arithmetic, reference checks |
| Evidence | Several weak signs support a hypothesis | Aggregate, discount, challenge | Provenance and calibration |
| Relational | A depends on B through C | Traverse, join, propagate | Graph or relational queries |
| Rule | If A and B, consider C unless D | Evaluate predicates and exceptions | Logic and rule tests |
| State | After this action, the object changes | Apply delta, branch, rollback | Transition invariants |
| Perspective | From the maintenance team's viewpoint | Select metrics, scope and purpose | Relevance and coverage |
| Method | First inspect, then compare, then test | Construct or call a procedure | Execution trace and outcomes |
| Meta-method | Change the baseline when seasonality dominates | Generate or revise methods | Held-out tasks and falsification |

The library should grow through observed examples, counterexamples, and successful transfers. Each pattern should record its applicability conditions, ambiguity, candidate mappings, native interface, and known residuals. Competing interpretations should remain available when evidence is insufficient.

![Language as a Universal Intelligence IR](../figures/Fig-002-Language-as-a-Universal-Intelligence-IR.png)

*Figure 2. Language mediates heterogeneous target structures. The mediation does not imply identical native operations or lossless translation.*

## 5. Metric operations: more than numerical proximity

Practical metric reasoning involves choosing what to measure, determining comparability, establishing a baseline, computing a difference, and interpreting that difference relative to a purpose.

Suppose vibration changes from 2 to 3 mm/s. The absolute delta is 1 mm/s and the relative increase is 50 percent. Neither value alone establishes a fault. Load, sensor placement, measurement uncertainty, and operating regime may alter the interpretation.

Language can express these conditions: “compare under equivalent load,” “ignore the startup transient,” or “use the previous stable period as reference.” These are computationally consequential instructions, even when expressed informally.

A metric operation should therefore preserve units, direction, baseline identity, observation window, missingness, and uncertainty. A native engine should perform arithmetic where exactness matters. An LLM may propose a suitable comparison, explain its significance, or identify missing context, but numerical plausibility is not a substitute for computation.

The same distinction applies to scoring trees. A score is meaningful only relative to its definition, aggregation rule, evidence quality, and subject objective. A weighted score is not automatically a probability, distance, or calibrated confidence.

## 6. Evidence and rule computation

Language frequently encodes weak evidence and defeasible rules. “A temperature rise and unusual noise may indicate bearing wear, but insufficient lubrication is an alternative explanation” is not a strict implication.

A structural recovery should preserve at least the candidate hypotheses, supporting observations, alternative explanations, and the distinction between absence of evidence and evidence of absence. Repeated observations from the same sensor should not automatically be counted as independent evidence.

A simple illustrative scoring rule might assign weights 0.5, 0.3, and 0.2 to normalized vibration, temperature, and acoustic anomalies. For values 0.8, 0.6, and 0.5, the weighted score is 0.68. If a proposed review threshold is 0.65, the case becomes a candidate for inspection. This is an invented test fixture, not a validated diagnostic rule or probability of failure.

An explicit rule layer can separately require a valid sensor, comparable load, and persistent observations. If load comparability is unknown, the system may defer the decision even when the score exceeds the threshold. Negative evidence can initiate a competing hypothesis rather than merely subtracting an arbitrary weight.

This separation of evidence, rule, and decision supports the growing rule intelligence direction. It also enables reverse evaluation: what evidence would undermine the candidate conclusion? Boolean combinations of rules can be tested independently of the language that originally expressed them.

## 7. Relational and state–delta computation

Natural language can express relational traversal: “inspect components upstream of the failed pump that share the same supply line.” A graph or relational engine can execute the traversal after the relevant relation types and direction are resolved.

Language can also express state evolution: “try the alternative allocation, retain the original state, and revert if the constraint is violated.” Such a sentence specifies a branch, an attempted transformation, a constraint, and a rollback condition.

In a conceptual CDE-style interface, a transition is represented as an initial state S, a candidate delta D, a resulting state S', and a conformance predicate. An accepted transition must satisfy the relevant invariants. A reversible delta requires an inverse or a stored checkpoint; reversibility must not be assumed merely because the instruction says to undo the action.

Physical actions may be irreversible. In that case, rollback may mean compensation or simulation rather than restoration of the original world. Language-mediated planning must preserve this distinction.

These examples show how existing SI algorithms can serve both as native computational plugins and as semantic resources for artificial operational languages.

## 8. Perspective as an operator over structural spaces

A perspective is more than a label attached to a report. It selects objects, metrics, relationships, reference conditions, granularity, and evaluation criteria according to a subject and purpose.

A database can support many perspectives over the same records. A retention analyst may examine declining purchase frequency; a finance analyst may examine margin deterioration; an operations manager may examine delivery variability. None is necessarily the uniquely correct view.

Perspective operations include changing the baseline, changing the time window, regrouping objects, altering granularity, reversing comparison direction, and introducing a new subject objective. These operations can generate new candidate views without inventing new underlying observations.

A language model may propose perspectives from its learned intelligence stock. Native database computation determines the actual values. Subject-specific evaluation determines whether the resulting view is useful. A syntactically valid SQL query does not establish either semantic correctness or decision value.

This distinction leads directly to the proposal for separate perspective representation and perspective generation languages in [LMSI-008](LMSI-008-Intelligence-Representation-and-Generation-Languages.md).

## 9. Worked example: from a perspective to SQL

Assume an illustrative SQLite database with a `customers(customer_id)` table and an `orders(customer_id, order_date)` table containing one row per completed order, with ISO date strings. Assume complete observation coverage for all listed customers during two equal 30-day windows. These assumptions are part of the fixture, not general facts about commercial data.

The requested perspective is: identify customers whose recent order count has declined relative to their own preceding window, among customers with at least four baseline orders.

```sql
WITH counts AS (
  SELECT c.customer_id,
    SUM(CASE WHEN o.order_date >= '2026-10-01'
              AND o.order_date < '2026-10-31' THEN 1 ELSE 0 END) AS baseline,
    SUM(CASE WHEN o.order_date >= '2026-10-31'
              AND o.order_date < '2026-11-30' THEN 1 ELSE 0 END) AS recent
  FROM customers c
  LEFT JOIN orders o ON o.customer_id = c.customer_id
  GROUP BY c.customer_id
)
SELECT customer_id, baseline, recent,
       recent - baseline AS delta,
       1.0 * (recent - baseline) / baseline AS relative_delta
FROM counts
WHERE baseline >= 4 AND recent < baseline
ORDER BY relative_delta ASC, customer_id;
```

For fixture counts A=(8,4), B=(4,0), C=(3,1), and D=(5,6), the expected output contains B then A, with relative deltas -1.0 and -0.5. C is excluded by the baseline threshold and D by the direction condition. These expected values are hand-derived; the query has not been executed in this research artifact.

The query retains customers with zero recent orders through a left join. In a real database, incomplete observation, duplicate orders, cancellations, customer enrollment dates, time zones, and seasonal effects require explicit treatment. A decline is not equivalent to churn, and a ranking is not an intervention recommendation.

A generation method could produce alternative perspectives using seasonal baselines, revenue-weighted changes, peer cohorts, or different thresholds. Each alternative must be independently checked for validity and relevance. This is the difference between learning one perspective and learning how to generate perspectives.

## 10. Calling Path and method intelligence

A method is not simply a sequence of named operations. It includes conditions for choosing operations, dependencies, branch decisions, termination criteria, and procedures for responding to failure.

Consider the diagnostic Calling Path:

```text
Check measurement validity
  -> compare with operating baseline
  -> evaluate competing hypotheses
  -> select a discriminating inspection
  -> collect new evidence
  -> update or reject candidate diagnosis
  -> stop, escalate, or generate another inspection
```

A learner may recover this path from language, but recovering the path is distinct from demonstrating that it works. A path may also contain unnecessary steps, unsafe assumptions, or hidden prerequisites. Method learning should preserve successful and failed branches, not only a polished final explanation.

A meta-method can specify how to generate a new diagnostic path: identify unresolved competing hypotheses, propose observations that distinguish them, estimate cost and risk, and select an admissible observation. This is a candidate form of operational language that can support AQSI and residual-driven method learning.

A generated explanation is not reliable evidence of the model's internal reasoning process. Evaluation should use observable actions, explicit intermediate artifacts, and independently checked results.

## 11. Native computation and the six capability boundaries

Language-mediated computation should distinguish six capabilities: describing an operation, representing it with sufficient structure, recovering that structure, executing the operation, verifying its result, and evolving the method.

These are analytical dimensions rather than a mandatory linear maturity ladder. A system can execute a supplied program without recovering it from language, or describe a method without being able to verify it.

| Task | Language-mediated role | Native role |
|---|---|---|
| Arithmetic | Select formula and interpret units | Compute exact or bounded-error result |
| SQL | Propose perspective and query | Execute against authorized data |
| Graph | Resolve relation semantics | Traverse and test reachability |
| Formal logic | Propose rules and proof strategy | Check inference or proof |
| Dynamic control | Select goals and constraints | Update state and enforce safety limits |
| Method evolution | Propose alternatives and residuals | Test, compare, and validate changes |

The boundary is functional, not architectural. A future learned model may reliably implement some native operations internally. What matters is whether the required conformance can be demonstrated, not whether the operation occurs inside or outside a neural network.

## 12. UTN and operational language units

Universal Type and Name (UTN) offers a candidate organization mechanism for growing operational vocabularies. A named unit should resolve to a versioned semantic contract, not merely a familiar phrase.

For example, `Metric.Compare.HistoricalSelf` could identify an operation family with typed inputs, a baseline contract, output semantics, and a validation interface. Domain-specific implementations may use different native engines while sharing some semantic commitments.

Resolution must handle aliases, competing definitions, contextual applicability, and version compatibility. A universal naming scheme need not impose a single universal grammar or force every unit into one hierarchy. Multiple classifications may coexist.

The proposed operational vocabulary should include an explicit unresolved or OTHERS mechanism. Unknown patterns should not be forced into the nearest available type when that would erase meaningful residuals.

See [LMSI-010](LMSI-010-UTN-Based-Growing-Intelligence-Languages.md) and the planned [UTN lexicon specification](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md).

## 13. Residual-driven round-trip validation

A language-to-structure round trip provides a practical way to locate information loss and operational disagreement.

1. Establish a reference structure S with explicit inputs, operators, constraints, and test cases.
2. Encode S into natural language or an artificial operational language L.
3. Ask an independent reconstruction process to recover a candidate structure S_hat from L.
4. Compare structural fields, operator semantics, and applicability conditions.
5. Execute both structures on common fixtures and held-out cases using appropriate native engines.
6. Localize discrepancies and classify them as representation, recovery, perspective, granularity, operational, grounding, conformance, or verification residuals.
7. Propose a language or method delta, validate it independently, and retain a versioned record of the change.

Structural equality is not always required: two implementations may be operationally equivalent on a declared domain. Conversely, matching outputs on a small fixture do not establish general equivalence. Tests should include boundary cases and counterexamples designed to distinguish competing structures.

The reference structure itself may be wrong. Independent domain checks must therefore complement round-trip agreement. See the planned [round-trip specification](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md).

## 14. Language Scaling as operational enrichment

If ordinary language already conveys operational intelligence, deliberately designed extensions may increase the recoverability and composability of that intelligence. The engineering target is not a larger vocabulary alone, but a language that carries more useful, accessible, and verifiable structure and method information.

An extension might add explicit baseline operators, evidence aggregation contracts, state-delta semantics, perspective transformations, or method-generation primitives. Such units can be introduced through context, retrieval, demonstrations, or training. These mechanisms should be distinguished experimentally: an in-context improvement is not evidence of persistent parameter learning.

A useful Language Scaling intervention should improve outcomes after accounting for definition overhead, tokenization, training or retrieval costs, native execution costs, and validation effort. A compact symbol that requires extensive explanation may not provide a net dividend. A longer but less ambiguous representation may provide one.

This motivates the Language Extension Intelligence Dividend (LEID) and the Structural Intelligence Density hypothesis. Neither is an established quantitative scaling law. See [LMSI-009](LMSI-009-Language-Extension-Intelligence-Dividend.md) and [LMSI-011](LMSI-011-LLM-NX-and-Intelligence-Oriented-Language-Scaling.md).

## 15. Proposed controlled experiments

Begin with two low-cost domains: scoring-tree reconstruction and SQL perspective generation. Use a fixed model checkpoint where possible, fixed tool permissions, recorded decoding settings, and matched task distributions. Compare:

- A: ordinary task instructions;
- B: detailed natural-language instructions containing the same operational information as C;
- C: explicit operational language with definitions and examples;
- D: C plus generation methods;
- E: D plus UTN resolution and native feedback.

A versus B measures the effect of added information; B versus C more directly probes representation format; C versus D probes method resources; D versus E probes the combined integration intervention. Further ablations are needed to isolate UTN from native feedback. Report both matched-token and matched-information comparisons when feasible, rather than pretending the two controls are identical.

Use held-out structures, paraphrases, unseen schema names, altered baselines, missing observations, and contradictory rules. Score structural field recovery, executable validity, result correctness, constraint violations, useful perspective diversity, residual detection, and total resource cost. Record abstentions and clarification requests separately from incorrect guesses.

For a declared utility function U and resource cost C, a candidate net dividend is the difference in expected utility minus a predeclared cost penalty between intervention and baseline. Report raw metrics as well, because a single utility function may conceal subject-dependent tradeoffs. Repeat trials and report uncertainty; do not select only successful demonstrations.

The operational enrichment hypothesis is weakened if information-matched natural language performs equally well at equal cost, if gains disappear on held-out tasks, or if the new vocabulary increases confident structural errors. Negative results should be retained as language design evidence.

## 16. Open residuals and research boundaries

Several problems remain unresolved. How should structural equivalence be defined across different native implementations? Which linguistic patterns are recoverable without domain grounding? When does a vocabulary become too rigid to accommodate new perspectives? How should uncertain type resolution be scored? Can learned method-generation operators transfer across domains without importing invalid assumptions?

The language interface must also preserve the distinction between a proposed action and authorized execution. Real-world state changes require appropriate permissions, independent checks, and domain-specific safeguards. A model's fluent instruction is not an execution authorization.

Related research includes semantic parsing, controlled natural languages, domain-specific languages, program synthesis, knowledge representation, neuro-symbolic reasoning, and tool-augmented language models. LMSI proposes a unifying research orientation and specific residual-driven interfaces; it does not claim that these constituent ideas are historically new. A systematic comparison belongs in the planned related-work document.

The proposed pattern library is deliberately open. New pattern families should be added when evidence shows that existing ones cannot adequately represent a useful operational distinction. A failed reconstruction may be a source of language evolution rather than merely a model error.

## 17. Conclusion and relay

Language can convey the intelligence of an operation without itself being the native engine that executes that operation. Recognizing this distinction helps explain the breadth of LLM capabilities while preserving the need for exact computation, grounding, and independent validation.

SI structures can serve two complementary purposes: they can execute operations directly, and they can provide semantic material from which richer artificial languages are constructed. UTN can help organize and address these resources. Method learning can extend them from descriptions of existing operations to procedures for generating new ones.

The next step is to locate the boundaries of language-mediated intelligence in [LMSI-006](LMSI-006-Language-Intelligence-Boundaries-and-Residuals.md), then turn those residuals into engineering opportunities through IOLE.

**Do not only scale the learner. Scale the language it learns — including the operations and methods that language can carry.**

### Repository connections

- [LMSI-001 — Reinterpreting the Intelligence of LLMs](LMSI-001-Reinterpreting-the-Intelligence-of-LLMs.md)
- [LMSI-004 — Intelligence Recovery, Reconstruction, and Spillover](LMSI-004-Intelligence-Recovery-Reconstruction-and-Spillover.md)
- [SPEC-002 — Language-to-Structure Pattern Interface](../specs/SPEC-002-Language-to-Structure-Pattern-Interface.md)
- [EX-002 — Language-to-Scoring-Tree Round-Trip](../examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md)
- [EX-003 — SQL Perspective Representation Lab](../examples/EX-003-SQL-Perspective-Representation-Lab.md)
- [EX-004 — SQL Perspective Generation and Transfer Lab](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Links to planned repository artifacts are intentional forward references. The examples and experiments in this paper are illustrative proposals, not reported empirical results.
