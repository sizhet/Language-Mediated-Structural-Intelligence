# SPEC-004 — Perspective Generation and Method Language

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Status:** Proposed engineering specification; implementation and validation pending  
**License:** Apache-2.0

> A perspective language preserves a way of seeing. A generation language preserves and grows the methods by which new ways of seeing are discovered.

## 1. Purpose and scope

An analyst who observes declining regional revenue may investigate product contributions, customer cohorts, reporting coverage, seasonal baselines, or changes in transaction frequency. The intelligence lies not only in executing these views but also in deciding which views to generate, in what order, and under which evidence and resource constraints.

Perspective Generation and Method Language (PGML) is a proposed Intelligence Generation Language (IGL) for expressing this intelligence as reusable Language Intelligence Units (LIUs). Its initial domain is SQL analytics; its abstract interfaces are intended to support transfer to graphs, engineering diagnostics, and selective world modeling.

PGML complements rather than replaces natural language, PRL, SQL, or native computation. Its purpose is to make generation methods learnable, addressable, callable, testable, and evolvable. A model can use such resources in context without necessarily acquiring persistent parameter-level learning.

Dependencies: [SPEC-001](SPEC-001-Language-Intelligence-Unit.md), [SPEC-002](SPEC-002-Language-to-Structure-Pattern-Interface.md), [SPEC-003](SPEC-003-Perspective-Representation-Language.md), and [LMSI-008](../papers/LMSI-008-Intelligence-Representation-and-Generation-Languages.md).

![Perspective representation and generation languages](../figures/Fig-006-SQL-Perspective-and-Generation-Languages.png)

## 2. Normative conventions and boundaries

MUST, MUST NOT, SHOULD, and MAY indicate requirements, prohibitions, recommendations, and permissions within this proposed specification. They do not imply an implemented standard.

A generated perspective is a candidate, not an established finding. A method MUST NOT confer execution authority on its output. Syntactic validity, structural conformance, empirical correctness, and decision relevance are separate judgments. A method MUST preserve unresolved alternatives when available evidence does not justify a unique choice.

## 3. Intelligence objects and interfaces

PGML distinguishes the following artifacts:

| Artifact | Responsibility |
|---|---|
| Method definition | Reusable generation semantics and constraints |
| Method invocation | Bound seed, subject, objective, resources, and context |
| Candidate | Proposed PRL definition or instance, with derivation |
| Calling path | Ordered or branching record of attempted transformations |
| Assessment | Evidence, conformance, relevance, cost, and residuals |
| Method delta | Proposed revision to a generation or selection method |

Conceptual interface:

```text
Generate(seed, subject, objective, availableStructures, evidence, budget)
  -> Candidates + CallingPath + Residuals + ProposedMethodDeltas
```

A seed MAY be a PRL definition, an assessed view, an explicit question, or a residual. A seed-free discovery method MUST still declare its objective and admissible search space. The candidate output MUST satisfy the PRL contract before operational use. Method deltas require a separate acceptance process.

## 4. Common information model

PGML inherits the seven-group LIU envelope. The following are proposed interchange fields, not a finalized grammar.

| LIU group | PGML specialization |
|---|---|
| identity | name, type, version |
| semantics | definition, purpose, context, applicability, subjectScope |
| structure | inputs, relations, operators, outputs, candidateType |
| method | callingPath, generationMethods, transferMethods, transformations, searchPolicy, stoppingPolicy |
| execution | nativeInterfaces, constraints, preconditions, postconditions, budget |
| validation | evidence, confidence, conformance, residuals, evaluation, acceptancePolicy |
| evolution | provenance, deltaHistory, relayInterfaces, revisionPolicy |

All mandatory fields from SPEC-001 remain mandatory. A generative PGML unit MUST declare typed inputs and outputs, transformation semantics, evaluation criteria, and a stopping policy. Operational units MUST additionally satisfy the operational profile. Evolutionary units MUST satisfy the evolutionary profile, including rollback and evidence gates.

An unknown metric, unavailable relation, or unresolved type MUST remain distinguishable from an inapplicable transformation. Missing mandatory bindings block dispatch, not candidate preservation.

## 5. Transformation operators

A transformation maps a seed or candidate into zero or more new candidate definitions. It MUST declare what it changes, what it preserves, and its applicability conditions.

| Operator family | Example | Required check |
|---|---|---|
| Baseline change | Previous month to seasonal reference | Comparable population and period |
| Temporal change | Month to week | Available temporal grain |
| Granularity change | Region to region/product | Valid keys and aggregation |
| Object change | Region to customer cohort | Defined object relation |
| Direction reversal | Decline to growth opportunity | Objective relevance |
| Metric substitution | Revenue to margin | Metric availability and meaning |
| Evidence expansion | Add reporting coverage | Independent evidence source |
| Composition | Combine divergence and coverage | Compatible grains and semantics |
| Counter-perspective | Test alternative explanation | Distinguish hypothesis from evidence |

A transformation MUST NOT silently invent data or assume that a more detailed view is more valuable. Cross-domain transfer SHOULD preserve operator intent while explicitly rebinding domain semantics.

## 6. Constrained generation and Calling Path Intelligence

Generation is a bounded search over candidate structures, not unrestricted text expansion. A method MAY use deterministic enumeration, LLM proposals, rules, scoring trees, or a hybrid strategy.

Each search state SHOULD retain the current candidate, parent reference, transformation, bindings, evidence, cost, and unresolved residuals. A CDE-inspired implementation MAY represent a transformation as a reversible delta against a versioned candidate. Reversal applies to candidate state; it does not imply that external actions or observations can be undone.

```text
Bind seed and objective
  -> propose transformations
  -> apply candidate deltas
  -> resolve types and bindings
  -> check PRL conformance
  -> deduplicate under declared equivalence
  -> evaluate / optionally execute authorized plans
  -> retain, defer, reject, or expand
  -> stop and preserve residuals
```

The calling path MUST record rejected and deferred branches with reasons. Deduplication MUST consider semantic identity, subject, grain, baseline, and bindings rather than textual similarity alone. Approximate equivalence MAY prioritize review but MUST NOT silently merge distinct views.

## 7. Evaluation, selection, and stopping

Evaluation SHOULD distinguish predicted utility from observed utility. A proposal score is not evidence of successful execution or calibrated confidence.

An illustrative ranking function for eligible candidates is:

```text
U = wR*relevance + wI*expectedInformationGain
    + wE*evidenceAvailability - wC*estimatedCost - wD*redundancy
```

Components MUST have declared scales and weights. The function is a configurable heuristic, not an established intelligence metric. Hard constraints such as authorization, incompatible grain, or exhausted budget MUST NOT be overridden by a high utility score. Unknown components SHOULD trigger deferral or explicit uncertainty rather than an invented zero.

A stopping policy MUST include finite candidate, depth, or resource limits. It SHOULD support early stopping when marginal expected value is low, sufficient evidence has been obtained, or further progress requires unavailable data. Unexplored branches MUST remain distinguishable from rejected branches.

## 8. Illustrative PGML record

The following local YAML record extends the regional revenue example in SPEC-003. Registry names and interfaces are illustrative and require resolution before use.

```yaml
identity:
  name: Method.Perspective.GenerateRegionalDivergence
  type: Method
  version: 0.1.0
semantics:
  definition: Generate bounded follow-up perspectives for regional revenue divergence.
  purpose: Prioritize investigation without asserting causation.
  context: Monthly USD booked revenue analytics
  applicability: Assessed regional comparison with declared coverage
structure:
  inputs: [seedPerspective, seedAssessment, subject, objective, catalog, budget]
  relations: [RegionHasMonthlyRevenue, RegionHasProductRevenue]
  operators: [ExpandCoverage, RefineGrain, ChangeBaseline]
  outputs: [candidates, callingPath, residuals, proposedMethodDeltas]
  candidateType: Perspective
method:
  callingPath: [Bind, Propose, Resolve, Check, Rank, Select, Assess, Stop]
  generationMethods: []
  transferMethods: []
  transformations:
    - {operator: ExpandCoverage, when: MissingCoverage}
    - {operator: RefineGrain, target: RegionProduct, when: ValidDecline}
    - {operator: ChangeBaseline, target: Seasonal, when: SeasonalDataAvailable}
  searchPolicy: {strategy: bounded_best_first, maxDepth: 2}
  stoppingPolicy: {maxCandidates: 8, maxNativeCalls: 3}
execution:
  nativeInterfaces: [LocalSQL.MonthlyRevenueComparison.v1]
  constraints: [ReadOnly, AuthorizedDataset, NoCausalAssertion]
  preconditions: [ResolvedSeed, BoundObjective, ValidBudget]
  postconditions: [TraceableCandidates, ExplicitResiduals, BudgetRespected]
  budget: {maxCandidates: 8, maxNativeCalls: 3}
validation:
  evidence: []
  confidence: {status: unassessed}
  conformance: proposed
  residuals: [ProductCoverageUnknown, SeasonalHistoryUnknown]
  evaluation: [Relevance, EvidenceAvailability, Cost, Redundancy]
  acceptancePolicy: IndependentReviewBeforePromotion
evolution:
  provenance: {source: LMSI-SPEC-004, kind: illustrative}
  deltaHistory: []
  relayInterfaces: [MethodDefinition, CallingPath, Assessment, MethodDelta]
  revisionPolicy: VersionedEvidenceGatedRevision
```

The budget is shared across branches, not reset at each recursive invocation. A native interface listed here is not an authorization token. The execution environment MUST independently enforce access and resource limits.

## 9. Bottom-up SQL worked example

Reuse the SPEC-003 fixture: North declines from 100 to 80 USD, South grows from 100 to 120, East has a zero baseline, and West has missing current coverage. The method should not treat all four observations as equivalent evidence.

For North, assume an additional authorized product-grain relation with complete comparable coverage:

| Product | Previous USD | Current USD | Delta USD |
|---|---:|---:|---:|
| A | 60 | 35 | -25 |
| B | 40 | 45 | +5 |
| Total | 100 | 80 | -20 |

A generated product-contribution perspective can use the following parameterized query, after verifying uniqueness, completeness, currency, and period alignment:

```sql
WITH paired AS (
  SELECT product,
    MAX(CASE WHEN month_start = :current_month THEN revenue_usd END) AS cur,
    MAX(CASE WHEN month_start = :previous_month THEN revenue_usd END) AS prev
  FROM monthly_product_revenue
  WHERE region = :region
    AND month_start IN (:current_month, :previous_month)
  GROUP BY product
)
SELECT product, cur, prev, cur - prev AS delta,
  CASE WHEN cur IS NULL OR prev IS NULL THEN 'missing_coverage'
       ELSE 'comparable' END AS status
FROM paired
ORDER BY CASE WHEN cur IS NULL OR prev IS NULL THEN 1 ELSE 0 END,
         cur - prev, product;
```

Expected result: A contributes -25 USD and B offsets 5 USD; their net delta reconciles to -20 USD. The reconciliation is an accounting decomposition, not a causal explanation. A coverage mismatch blocks that conclusion.

Illustrative branch decisions:

| Seed observation | Generated candidate | Disposition |
|---|---|---|
| North decline | Product contribution | Eligible under stated fixture assumptions |
| North decline | Seasonal comparison | Deferred: seasonal history absent |
| West missing row | Coverage investigation | Prioritize; do not infer zero revenue |
| East zero baseline | Absolute delta view | Eligible if objective permits; relative ratio remains undefined |
| South growth | Growth opportunity | Deferred if outside current objective |

The example results are manually derived. No SQL execution or LLM benchmark is claimed.

## 10. UTN resolution and composition

A method reference SHOULD identify its namespace, name, type, and semantic version. Local registries are sufficient for the MVP. [SPEC-005](SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md) will address broader resolution.

Methods MAY compose operators, evaluation units, other generation methods, and native adapters. Composition MUST check input/output compatibility, applicability, budget propagation, and termination. Competing resolutions MUST be retained when ambiguity affects behavior. A familiar name MUST NOT substitute for a verified semantic contract.

## 11. Native execution and conformance

The runtime MUST separate candidate generation from dispatch. Before dispatch, it MUST resolve references, bind parameters, check PRL conformance, validate data grain and access, enforce read-only constraints for this MVP, and reserve resources. After execution, it MUST check postconditions, record provenance, and assess evidence against the objective.

A failed check produces a localized residual and a blocked or deferred state. It MUST NOT be repaired by silently changing the objective or fabricating results. [SPEC-006](SPEC-006-Language-Structure-Round-Trip-and-Conformance.md) provides the planned round-trip interface.

## 12. Transfer and meta-method learning

The method `RefineGrain` can transfer from region/product analysis to machine/subsystem diagnostics. Its transferable structure is the controlled decomposition of an observed aggregate divergence into finer contributions. Its domain assumptions are not automatically transferable: physical coupling may prevent additive decomposition.

A transfer record MUST identify source and target, preserved structure, changed bindings, assumptions, and target-specific tests. A failed transfer is a learning resource, not proof that all related transfers fail.

A meta-method MAY propose new operators, revise ordering, adjust evaluation weights, or refine applicability. It MUST record the evidence motivating the change and preserve the previous method revision. Recursive meta-method invocation MUST share finite resource limits and MUST NOT promote its own proposal without the declared acceptance gate.

## 13. Explicit leftovers and evolution governance

Residual families include unresolved intent, missing data, ambiguous type, invalid transformation, unsupported native operation, weak evidence, unselected perspective, and untested transfer. Records SHOULD identify the affected candidate or method, severity, evidence, status, and next investigation.

A proposed method delta MUST specify the base version, changed fields, rationale, expected benefit, regression tests, and rollback target. Promotion SHOULD require independent evidence and comparison against the prior revision. Failed revisions and negative results SHOULD remain accessible through Collective Relay. See [SPEC-008](SPEC-008-Language-Intelligence-Evolution-and-Relay.md).

## 14. Conformance test suite

These are proposed acceptance tests, not executed results.

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Missing LIU identity | Reject conforming status |
| T02 | Missing stopping policy | Block generative invocation |
| T03 | Unknown seed type | Preserve unresolved candidate; block dispatch |
| T04 | Ambiguous method reference | Retain alternatives or request resolution |
| T05 | Incompatible grain | Reject or explicitly reconcile |
| T06 | Missing seasonal data | Defer seasonal comparison |
| T07 | Zero baseline | Do not produce undefined ratio as a number |
| T08 | Missing coverage | Do not infer zero |
| T09 | Duplicate semantic candidate | Merge only under declared equivalence |
| T10 | Unauthorized query | Block execution regardless of score |
| T11 | Exhausted shared budget | Stop expansion and preserve frontier |
| T12 | Recursive method cycle | Terminate within declared limits |
| T13 | Product decomposition | Reconcile -25 + 5 to -20 under fixture assumptions |
| T14 | Unsupported causal claim | Reject causal interpretation |
| T15 | Self-promoted method delta | Block promotion |
| T16 | Failed transfer | Preserve evidence and target residual |

## 15. Language Scaling validation protocol

Use a fixed base model, held-out schemas and tasks, comparable inference budgets, and the same authorized native tools. Compare ordinary natural language plus SQL; detailed natural language with matched perspective information; PRL; PRL plus natural-language generation methods; PRL plus PGML with matched method content; and PGML plus UTN resolution and governed feedback. Record any unmatched information or tooling differences.

Measure valid distinct perspectives, decision relevance assessed independently, native correctness, transfer success, residual discovery, token use, execution cost, and lifecycle maintenance cost. Report uncertainty and failures. Ablate individual operators, evaluation policies, and feedback to localize gains. A benefit from extra method information alone is not evidence of a representation-format dividend. Persistent model learning requires separate retention tests without the external resource.

The hypothesis is that explicit generation language improves reusable method intelligence under some task and resource conditions. Equal or worse performance than matched natural-language methods, excessive overhead, or poor held-out transfer would limit or falsify the corresponding claim.

## 16. MVP implementation sequence

Start with a local registry, one PRL seed, three transformation operators, a deterministic fixture, and a bounded candidate queue. Implement structural checks before adding LLM proposal generation. Then introduce assessment, trace storage, a second schema for transfer, and evidence-gated method revisions. Do not require a global UTN registry, new tokenizer, or model retraining for the first experiment.

Deliverables SHOULD include versioned method records, candidate PRL records, fixtures, expected and actual results, calling paths, residuals, and a reproducible comparison report. See [EX-004](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md) and [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 17. Open research and relay

Open questions include how to discover high-value transformations, how to estimate information gain before execution, how to represent non-additive perspectives, how to balance exploration against cost, and how to learn reliable generation methods from failed paths. A further question is whether a compact artificial method language improves transfer beyond equally informative natural-language instructions.

The specification deliberately leaves grammar, scoring weights, global type resolution, and learning architecture open. Future implementations should relay evidence and counterexamples alongside successful methods. The objective is not merely to generate more perspectives, but to make the intelligence of perspective generation itself a growing learning resource.

**Language Scaling extends what a learner can generate, not only what a language can describe.**
