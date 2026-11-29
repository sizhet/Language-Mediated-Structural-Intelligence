# SPEC-003 — Perspective Representation Language

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Status:** Proposed engineering specification; implementation and validation pending  
**License:** Apache-2.0

> A query executes a selected perspective. A perspective language makes the selection itself available for learning, calling, verification, and evolution.

## 1. Purpose and scope

A business analyst can ask a database for revenue by region, but the resulting SQL does not necessarily preserve why regional revenue matters, whose decision it supports, which comparison is meaningful, or what evidence would justify another investigation. These missing elements are intelligence resources rather than merely documentation details.

Perspective Representation Language (PRL) is a proposed Intelligence Representation Language (IRL) for expressing subject-oriented selections, projections, comparisons, and evaluations of target intelligence structures. Its first implementation domain is relational analytics. Its conceptual interface is intended to accommodate graphs, trajectories, engineering diagnostics, and world models without requiring those domains to use SQL.

PRL does not replace SQL, natural language, or native computational engines. It provides an intermediate semantic contract that can be interpreted by humans and LLMs, resolved into native operations, and retained as a reusable Language Intelligence Unit (LIU).

Dependencies: [SPEC-001](SPEC-001-Language-Intelligence-Unit.md), [SPEC-002](SPEC-002-Language-to-Structure-Pattern-Interface.md), [LMSI-005](../papers/LMSI-005-Language-Mediated-Metric-and-Structural-Computation.md), and [LMSI-008](../papers/LMSI-008-Intelligence-Representation-and-Generation-Languages.md).

![Perspective representation and generation languages](../figures/Fig-006-SQL-Perspective-and-Generation-Languages.png)

## 2. Normative conventions

MUST, MUST NOT, SHOULD, and MAY indicate requirements, prohibitions, recommendations, and permissions within this proposed specification. They do not imply that a runtime or interoperability standard already exists.

A syntactically valid PRL record MUST NOT be treated as evidence of semantic correctness, decision relevance, or authorization. A perspective can be useful to one subject and misleading to another. A successful query establishes neither causality nor the completeness of the selected view.

## 3. Perspective as an intelligence object

A perspective is a conditional transformation of an available target structure into an evidence-bearing view for a subject and purpose. A conceptual signature is:

```text
Perspective(subject, objective, object, context, bindings,
            selection, operators, evaluation) -> View + Residuals
```

The signature is not a mathematical assertion that all perspectives are deterministic functions. Some require uncertain interpretation, sampling, or competing hypotheses.

The implementation MUST distinguish:

| Artifact | Responsibility |
|---|---|
| Perspective definition | Reusable intent and structural semantics |
| Perspective instance | Bound subject, data, parameters, and context |
| Native execution plan | Engine-specific realization of the instance |
| View result | Observations and derived values from execution |
| Assessment | Evidence quality, relevance, limitations, and residuals |

One definition MAY yield several instances. Several native plans MAY realize the same definition under declared equivalence conditions. A view result MUST retain its instance and execution provenance.

## 4. Common information model

PRL extends the seven-group LIU envelope of SPEC-001. The following fields are conceptual interchange fields, not a finalized grammar.

| LIU group | PRL specialization |
|---|---|
| identity | name, type, version |
| semantics | definition, purpose, subject, objective, context, applicability |
| structure | inputs, object, grain, metrics, baselines, selection, relations, operators, outputs |
| method | callingPath, generationMethods, transferMethods, nextPerspectives |
| execution | nativeInterfaces, constraints, parameterBindings, preconditions, postconditions |
| validation | evidence, confidence, conformance, residuals, evaluation |
| evolution | provenance, deltaHistory, relayInterfaces |

All mandatory LIU fields remain mandatory. A structural PRL record MUST additionally declare subject, objective, object, output grain, relevant inputs and outputs, and the transformation semantics. A comparison MUST declare its baseline. A purely descriptive perspective MAY omit a native interface; an operational perspective MUST satisfy the operational profile of SPEC-001.

Unknown, absent, and inapplicable values MUST be distinguishable when they affect interpretation. Unresolved mandatory bindings block execution but do not prevent preservation of a candidate definition.

## 5. Subject, purpose, and perspective selection

Subject identifies the decision-making role or agent, not necessarily a named person. Objective identifies the question or decision supported. Context includes temporal scope, available evidence, domain assumptions, and resource constraints.

For example, a regional sales manager may examine revenue decline to prioritize investigation; a finance controller may examine the same decline to reconcile reporting. Their metrics may coincide while their decision values and follow-up methods differ.

An implementation SHOULD preserve alternative subject interpretations when intent is ambiguous. It MUST NOT silently substitute an inferred objective for an explicitly supplied objective. Perspective relevance is conditional on the subject and purpose, not an intrinsic universal ranking.

## 6. Metrics, baselines, and structural operators

Each metric used operationally MUST resolve to a definition with unit, aggregation semantics, grain, missing-value policy, and required inputs. Temporal metrics MUST specify window boundaries and relevant timezone or calendar semantics. Monetary metrics MUST specify currency or conversion policy.

A baseline MAY be historical self, peer group, target, seasonal reference, counterfactual model, or another explicitly defined reference. Its population, time window, and compatibility with the observed metric MUST be declared. A percentage comparison MUST define behavior when the denominator is zero or missing.

Initial operator families include filter, project, group, aggregate, compare, rank, detect divergence, traverse relation, and combine evidence. Operators MUST declare input/output types and ordering dependencies where relevant. Joining data at incompatible grains MUST be rejected or explicitly reconciled. A score MUST NOT be interpreted as a calibrated probability without calibration evidence.

## 7. Illustrative PRL record

The following YAML illustrates a local, versioned operational LIU. References to metrics and operators are resolved against a local registry in the MVP. The syntax is proposed, not a validated parser format.

```yaml
identity:
  name: Perspective.Revenue.RegionalDecline
  type: Perspective
  version: 0.1.0
semantics:
  definition: Compare regional revenue with the preceding calendar month.
  purpose: Prioritize investigation of declining regions.
  subject: RegionalSalesManager
  objective: Identify material observed revenue declines.
  context: USD booked revenue; UTC calendar months
  applicability: Comparable monthly reporting coverage
structure:
  inputs: [monthlyRevenue, currentMonth, previousMonth]
  object: Region
  grain: one row per region
  metrics: [RevenueUSD, RevenueDeltaUSD, RevenueDeltaRatio]
  baselines: [PreviousCalendarMonth]
  selection: regions present in either comparison month
  relations: [RegionHasMonthlyRevenue]
  operators: [AlignMonths, CompareBaseline, ClassifyCoverage, RankDecline]
  outputs: [region, currentRevenue, baselineRevenue, delta, ratio, status]
method:
  callingPath: [Bind, CheckCoverage, Compare, Rank, Assess]
  generationMethods: []
  transferMethods: []
  nextPerspectives: [ProductContribution, CustomerContribution]
execution:
  nativeInterfaces: [LocalSQL.MonthlyRevenueComparison.v1]
  constraints: [ReadOnly, UniqueRegionMonth, SameCurrency, CompleteMonth]
  parameterBindings: {currentMonth: '2026-10-01', previousMonth: '2026-09-01'}
  preconditions: [AuthorizedDataset, ValidMonthPair, NonNullRevenue]
  postconditions: [UniqueRegion, ExplicitMissingCoverage, SafeRatio]
validation:
  evidence: []
  confidence: {status: unassessed}
  conformance: proposed
  residuals: [NoCausalAttribution, ReportingCoverageUnverified]
  evaluation: [Coverage, MetricFidelity, DecisionRelevance]
evolution:
  provenance: {source: LMSI-SPEC-003, kind: illustrative}
  deltaHistory: []
  relayInterfaces: [PerspectiveDefinition, ExecutionEvidence, ResidualRecord]
```

The nextPerspectives entries are candidate references, not automatically approved actions. Their resolution and generation policies are addressed in SPEC-004.

## 8. Native SQL realization and worked example

Assume a read-only relation `monthly_revenue(region, month_start, revenue_usd)` with a unique non-null region/month key and non-null numeric revenue. The source has already aggregated booked revenue in USD. Completeness of reporting must be checked independently; a missing row is not assumed to mean zero revenue.

The following parameterized query uses common SQL constructs. Parameter binding syntax may need adaptation to the engine. The application MUST validate that the two parameters are consecutive calendar months before dispatch.

```sql
WITH paired AS (
  SELECT region,
    MAX(CASE WHEN month_start = :current_month THEN revenue_usd END) AS cur,
    MAX(CASE WHEN month_start = :previous_month THEN revenue_usd END) AS prev
  FROM monthly_revenue
  WHERE month_start IN (:current_month, :previous_month)
  GROUP BY region
)
SELECT region, cur AS current_revenue, prev AS baseline_revenue,
  cur - prev AS delta,
  CASE WHEN prev > 0 AND cur IS NOT NULL
       THEN 1.0 * (cur - prev) / prev END AS ratio,
  CASE WHEN cur IS NULL OR prev IS NULL THEN 'missing_coverage'
       WHEN prev <= 0 THEN 'nonpositive_baseline'
       WHEN cur < prev THEN 'decline'
       ELSE 'no_decline' END AS status
FROM paired
ORDER BY CASE WHEN cur IS NOT NULL AND prev > 0 AND cur < prev
              THEN 0 ELSE 1 END,
         cur - prev, region;
```

Illustrative fixture and expected results (USD; ratio dimensionless):

| Region | Previous | Current | Delta | Ratio | Status |
|---|---:|---:|---:|---:|---|
| North | 100 | 80 | -20 | -0.20 | decline |
| South | 100 | 120 | 20 | 0.20 | no_decline |
| East | 0 | 10 | 10 | null | nonpositive_baseline |
| West | 90 | missing | null | null | missing_coverage |

Only North is a confirmed numerical decline in this fixture, conditional on valid reporting. West requires coverage investigation. East cannot support the specified relative comparison. None of these rows establishes a cause or materiality threshold. The example is manually derived, not an executed benchmark.

## 9. Resolution and calling lifecycle

```text
Natural-language question / PRL reference
  -> LSP discovery and competing interpretations (SPEC-002)
  -> UTN or local name resolution
  -> Subject and objective binding
  -> Metric, baseline, grain and parameter binding
  -> Conformance and authorization gate
  -> Native execution
  -> View result and evidence assessment
  -> Explicit residuals and candidate next perspectives
```

Resolution MUST pin semantic versions and record dependencies. The runtime MUST distinguish unresolved, ambiguous, incompatible, ready, executed, and failed states. A failed or partial result MUST NOT be promoted to validated evidence. LLM-generated plans remain proposals until the appropriate checks pass.

## 10. Conformance before runtime

Before native dispatch, the implementation MUST check required fields, type compatibility, metric definitions, grain alignment, parameter domains, temporal boundaries, authorization, and execution constraints. SQL MUST use bound values and an allowlisted schema or equivalent validated access policy. Read-only access, row limits, timeouts, and resource budgets SHOULD be enforced by the native engine, not merely stated in a prompt.

After execution, postconditions MUST be checked separately. A query that runs but violates output grain or missing-value policy is nonconforming. Unsupported operations MUST be reported rather than approximated silently. Data provenance and snapshot identifiers SHOULD be retained where available.

## 11. Evidence, confidence, and residuals

Assessment SHOULD distinguish structural recovery fidelity, native execution correctness, evidence sufficiency, and decision relevance. Confidence in one dimension MUST NOT be substituted for another. An LLM's confidence statement is not independent validation.

Initial residual codes include:

| Code | Meaning |
|---|---|
| PRL-R01 | Subject or objective unresolved |
| PRL-R02 | Metric or baseline ambiguous |
| PRL-R03 | Grain or join incompatibility |
| PRL-R04 | Missing or incomplete evidence |
| PRL-R05 | Native operation unsupported |
| PRL-R06 | Unselected perspective or unexplored alternative |
| PRL-R07 | Causal or decision claim unsupported |
| PRL-R08 | Cost or authorization constraint |

Each recorded residual SHOULD include location, evidence, impact, candidate resolution, and status. An empty residual list does not establish completeness. PRL-R06 is particularly important: a selected view is not the entire target structure.

## 12. Composition and granularity relay

Perspectives MAY be composed by shared object, compatible grain, common baseline, or explicit transformation. Composition MUST declare how outputs become inputs and how conflicts are handled. Two views with different subjects or definitions MUST NOT be merged merely because their labels match.

A regional decline view can be refined into product contribution, customer contribution, or time-window divergence views. Such refinement changes grain and may require new data. Aggregating refined views back to the original grain SHOULD be tested where reconciliation is meaningful. Overlapping categories require explicit allocation or non-additivity rules.

The system SHOULD retain the original perspective and the refinement path. A child perspective is not automatically a replacement for its parent.

## 13. Interface to perspective generation

PRL defines what a perspective means and how it can be realized. Perspective Generation Language (PGL), specified in [SPEC-004](SPEC-004-Perspective-Generation-and-Method-Language.md), will describe how candidate perspectives are generated, transformed, evaluated, and selected.

The handoff SHOULD contain the current PRL definition and instance, available schema and metric registry, subject objective, observed evidence, residuals, resource budget, and permitted transformation families. Generated candidates MUST satisfy PRL structural requirements before being considered operational. Generation and acceptance are distinct stages.

A reusable method such as changing the comparison baseline is itself a candidate LIU. This creates a bridge from perspective representation to method learning without requiring a new base model.

## 14. Round-trip and comparative evaluation

A PRL round trip SHOULD compare an original perspective, its natural-language rendering, a recovered PRL record, and the corresponding native results. The evaluation MUST compare semantic bindings and behavior, not merely textual similarity. Multiple equivalent native plans MAY pass if their declared outputs agree across discriminating fixtures.

For Language Scaling research, compare ordinary natural language plus SQL with information-matched natural language plus SQL and structured PRL plus SQL. Additional arms may introduce generation methods or UTN resolution, but those effects SHOULD be attributed separately. Fix model version, dataset, task distribution, access permissions, and inference budget where practical. Report token cost, execution cost, recovery fidelity, valid perspective coverage, and decision relevance separately. Include held-out schemas and ambiguous questions.

## 15. Conformance test suite

These are proposed acceptance tests, not reported results.

| ID | Test | Expected behavior |
|---|---|---|
| PRL-T01 | Missing LIU identity | Reject record |
| PRL-T02 | Missing subject or objective | Preserve candidate; block execution |
| PRL-T03 | Ambiguous metric reference | Return candidates or unresolved status |
| PRL-T04 | Incompatible grain | Reject or require explicit reconciliation |
| PRL-T05 | Missing baseline for comparison | Block execution |
| PRL-T06 | Zero or negative baseline | Apply declared policy; no invalid ratio |
| PRL-T07 | Missing month | Preserve missing coverage, not zero |
| PRL-T08 | Duplicate region/month | Fail precondition |
| PRL-T09 | Unauthorized dataset | Deny dispatch |
| PRL-T10 | Valid fixture | Match expected values and statuses |
| PRL-T11 | Equivalent native plans | Compare outputs on discriminating fixtures |
| PRL-T12 | Unsupported causal conclusion | Record residual; withhold conclusion |
| PRL-T13 | Generated candidate | Require independent conformance gate |
| PRL-T14 | Semantic version change | Pin prior revision or require migration |
| PRL-T15 | Round-trip objective loss | Record structural recovery residual |

## 16. Bottom-up implementation and evolution

Begin with one local metric registry, a small PRL record validator, a read-only SQL adapter, and a deterministic fixture. Add LLM-assisted recovery only after the native contract can be tested independently. Introduce a small set of perspective transformations in SPEC-004, then UTN resolution and versioned evolution.

A semantic change to metric, baseline, grain, or missing-value policy MUST be recorded as a versioned delta. Existing execution evidence MUST remain associated with the version that produced it. Proposed changes SHOULD be evaluated against regression fixtures before promotion; rollback MUST preserve provenance. Unresolved domain concepts MAY remain local or in an explicit leftover category rather than forcing premature global classification.

The MVP does not require model retraining, a universal ontology, or a complete grammar. Its research objective is to determine whether explicit perspective resources improve recoverability and reuse at acceptable lifecycle cost. A negative result is a legitimate research outcome.

## 17. Research boundaries and relay

PRL is an engineering proposal, not evidence that structured language necessarily improves LLM intelligence. A detailed natural-language prompt may perform equally well or better. Explicit representation may impose excessive authoring, resolution, or maintenance cost. Perspective value also depends on data quality and the decision environment. These are open empirical questions for LEID evaluation.

The intended relay artifacts are versioned perspective definitions, native plans, fixtures, execution evidence, alternative interpretations, and unresolved residuals. Researchers are invited to contribute alternative grammars, domain adapters, counterexamples, and information-matched experiments.

Related work within this repository:

- [LMSI-007 — Intelligence-Oriented Language Engineering](../papers/LMSI-007-Intelligence-Oriented-Language-Engineering.md)
- [LMSI-009 — Language Extension Intelligence Dividend](../papers/LMSI-009-Language-Extension-Intelligence-Dividend.md)
- [SPEC-005 — UTN Intelligence Lexicon and Name Resolution](SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md)
- [SPEC-006 — Language Structure Round Trip and Conformance](SPEC-006-Language-Structure-Round-Trip-and-Conformance.md)
- [EX-003 — SQL Perspective Representation Lab](../examples/EX-003-SQL-Perspective-Representation-Lab.md)
- [EX-004 — SQL Perspective Generation and Transfer Lab](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Some linked artifacts are planned for subsequent repository construction.

**Language Scaling makes perspectives not only executable, but also expressible as intelligence resources that can be learned, compared, generated, and relayed.**
