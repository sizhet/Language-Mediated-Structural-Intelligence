# EX-004 — SQL Perspective Generation and Transfer Lab

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Version:** v0.1.0  
**Status:** Executable synthetic method fixture; controlled LLM experiments pending  
**License:** Apache-2.0

> Do not teach only the perspectives that have been discovered. Teach the methods by which new perspectives can be discovered.

## 1. From a query to a way of discovering queries

In [EX-003](EX-003-SQL-Perspective-Representation-Lab.md), a regional sales manager learns that North has declining revenue and West has missing reporting. An experienced analyst does not simply repeat the query. The analyst asks whether a different baseline changes the conclusion, whether product contributions explain the arithmetic decline, whether missing coverage invalidates a comparison, and whether the opposite direction reveals an opportunity.

These questions are not arbitrary SQL variations. They express reusable transformations of a perspective. A learner who acquires these transformations may discover useful views in a database it has never seen. The research question is whether making the transformations explicit in a language improves that capability relative to equally informative natural language.

This is a small step from Intelligence Representation Language (IRL) toward Intelligence Generation Language (IGL), and from teaching an answer toward teaching a method of generating answers.

![Perspective representation and generation languages](../figures/Fig-006-SQL-Perspective-and-Generation-Languages.png)

## 2. Objectives and prerequisites

Use Python 3 and its standard SQLite module. No external database or model training is required. The deterministic experiment demonstrates generation, constraint checking, native execution, transfer and residual preservation. An optional LLM study tests whether the method language actually helps a learner. The deterministic implementation is not evidence of LLM learning.

Read [SPEC-003](../specs/SPEC-003-Perspective-Representation-Language.md), [SPEC-004](../specs/SPEC-004-Perspective-Generation-and-Method-Language.md) and [LMSI-008](../papers/LMSI-008-Intelligence-Representation-and-Generation-Languages.md). All fixtures are synthetic.

## 3. Freeze the seed and extend the evidence catalog

Retain the EX-003 regional fixture: September/October booked USD revenue, one record per region/month, North 100/80, South 100/120, East 0/10, West 90/absent. A positive baseline and both observations are required for a valid directional comparison. Missing coverage is not zero.

Add August North revenue of 70 and North product records A: 60/30 and B: 40/50 for September/October. Product coverage is declared complete only for North and those two months in this synthetic fixture. August is an alternative historical baseline, not a seasonal baseline. No margin, customer, weekly or seasonal data are available.

The subject remains RegionalSalesManager. The objective is investigation of observed revenue divergence, not causal identification. A secondary objective of finding growth opportunities must be explicitly authorized for direction reversal; the lab enables it as a declared exploratory objective.

## 4. Generation operators and applicability

| Operator | Candidate | Required condition |
|---|---|---|
| Evidence expansion | Reporting coverage | Region/month catalog |
| Granularity change | North product contributions | Complete product coverage and reconciliation |
| Baseline change | North October versus August | Comparable historical observation |
| Direction reversal | Positive regional divergence | Authorized exploratory objective |
| Counter-perspective | Test missing reporting as alternative explanation | Independent reporting evidence |
| Metric substitution | Margin divergence | Margin data |
| Temporal change | Weekly divergence | Weekly observations |
| Object change | Customer cohort | Customer relationship and data |
| Composition | Divergence plus coverage | Compatible region/month grain |

The first four candidates are implemented. Counter-perspective is deferred: missing rows can be identified but their cause cannot be inferred without independent evidence. Composition is already represented in the seed and is rejected as redundant under the local equivalence contract. Other missing bindings remain deferred, not disproved.

## 5. Two information-matched method representations

### Natural language

Given the regional divergence perspective and its assessment, inspect coverage first. For a valid decline, refine to product contributions only where product reporting is complete and sums reconcile to the regional totals in both periods. Try an alternative comparable historical baseline when available. Reverse direction only when growth exploration is authorized; require a positive baseline and known current value. Preserve missing evidence, do not infer causes, and defer margin, weekly and customer views when their bindings are absent. Do not repeat a view already represented in the seed. Generate at most nine candidates at depth one; execute at most four eligible read-only plans. Record the attempted operator, binding, outcome and reason. Do not automatically accept a method revision.

### Proposed PGML representation

```yaml
identity:
  name: Method.Perspective.GenerateRegionalDivergence
  type: Method
  version: 0.1.0
semantics:
  definition: Generate bounded follow-up perspectives for regional divergence.
  purpose: Investigate observed divergence and authorized growth opportunities.
  context: Monthly USD booked revenue
  applicability: Assessed regional comparison
structure:
  inputs: [seedPerspective, seedAssessment, subject, objective, catalog, budget]
  relations: [RegionHasMonthlyRevenue, RegionHasProductRevenue]
  operators: [ExpandCoverage, RefineGrain, ChangeBaseline, ReverseDirection,
              CounterPerspective, SubstituteMetric, ChangeTime, ChangeObject, Compose]
  outputs: [candidates, callingPath, residuals, proposedMethodDeltas]
  candidateType: Perspective
method:
  callingPath: [Bind, Propose, Resolve, Check, Rank, Select, Assess, Stop]
  generationMethods: []
  transferMethods: [Method.Transfer.BaselineAndContribution]
  transformations:
    - {operator: ExpandCoverage, requires: RegionMonthCatalog}
    - {operator: RefineGrain, requires: CompleteReconciledProductCoverage}
    - {operator: ChangeBaseline, requires: ComparableHistoricalObservation}
    - {operator: ReverseDirection, requires: AuthorizedGrowthObjective}
    - {operator: CounterPerspective, requires: IndependentReportingEvidence}
    - {operator: SubstituteMetric, requires: MarginData}
    - {operator: ChangeTime, requires: WeeklyData}
    - {operator: ChangeObject, requires: CustomerData}
    - {operator: Compose, requires: NonredundantCompatibleGrain}
  searchPolicy: DeclaredOrderWithHardGates
  stoppingPolicy: {maxCandidates: 9, maxDepth: 1, maxExecutions: 4}
execution:
  nativeInterfaces: [LocalSQL.PerspectiveLab.v1]
  constraints: [ReadOnly, NoCausalAttribution, ExplicitMissingCoverage]
  preconditions: [AuthorizedDataset, ResolvedBindings]
  postconditions: [RecordedCallingPath, ExplicitResiduals]
  budget: {maxExecutions: 4}
validation:
  evidence: []
  confidence: {status: unassessed}
  conformance: proposed
  residuals: []
  evaluation: [Applicability, Reconciliation, Novelty, DecisionRelevance, Cost]
  acceptancePolicy: IndependentVerificationBeforeAcceptance
evolution:
  provenance: {source: LMSI-EX-004, kind: synthetic}
  deltaHistory: []
  relayInterfaces: [MethodDefinition, CallingPath, ExecutionEvidence, ResidualRecord]
  revisionPolicy: IndependentRegressionBeforePromotion
```

The illustrative YAML is a local exchange proposal, not an executable grammar. The implementation below uses explicit Python dispatch, not YAML interpretation.

## 6. Generation as constrained search

Each candidate has a parent seed, operator, binding, proposed objective and status. In a larger implementation the candidate is a PRL definition or instance, not just a query string. A CDE-inspired delta changes a declared field while preserving other semantics. For example, replacing September with August changes the baseline, not the currency or region grain.

The local policy uses a fixed operator order rather than learned utility scores. Hard constraints precede ranking. A production extension could rank by relevance, expected information gain, evidence availability, cost and redundancy, with declared scales and calibrated uncertainty. Do not interpret a heuristic score as evidence.

## 7. Native execution and independent oracle

Copy the following Python block to `lab.py` and run `python lab.py`. It executes four fixed, read-only SQL plans and checks each against an independently expressed Python oracle. It also tests the transfer fixture. The fixed plans deliberately avoid arbitrary model-generated SQL.

```python
import sqlite3
from fractions import Fraction

A, P, C = '2026-08-01', '2026-09-01', '2026-10-01'
rows = [('North', P, 100), ('North', C, 80), ('South', P, 100),
        ('South', C, 120), ('East', P, 0), ('East', C, 10),
        ('West', P, 90), ('North', A, 70)]
products = [('A', P, 60), ('A', C, 30), ('B', P, 40), ('B', C, 50)]
db = sqlite3.connect(':memory:')
db.executescript('''CREATE TABLE revenue(region TEXT, month TEXT, value INTEGER NOT NULL,
 PRIMARY KEY(region,month)); CREATE TABLE product(name TEXT, month TEXT,
 value INTEGER NOT NULL, PRIMARY KEY(name,month));''')
db.executemany('INSERT INTO revenue VALUES (?,?,?)', rows)
db.executemany('INSERT INTO product VALUES (?,?,?)', products)
db.execute('PRAGMA query_only=ON')
r = {(n,m):v for n,m,v in rows}
p = {(n,m):v for n,m,v in products}
regions = sorted({n for n,m,v in rows if m in (P,C)})
coverage = db.execute('''SELECT region FROM revenue WHERE month IN (?,?)
 GROUP BY region HAVING COUNT(*)=1 ORDER BY region''',(P,C)).fetchall()
assert coverage == [(n,) for n in regions if (n,P) not in r or (n,C) not in r]
assert coverage == [('West',)]
# Refine only after complete coverage and reconciliation.
assert all((n,m) in p for n in ('A','B') for m in (P,C))
assert all(sum(p[n,m] for n in ('A','B')) == r['North',m] for m in (P,C))
contrib = db.execute('''SELECT a.name,b.value-a.value FROM product a
 JOIN product b ON a.name=b.name WHERE a.month=? AND b.month=?
 ORDER BY a.name''',(P,C)).fetchall()
assert contrib == [(n,p[n,C]-p[n,P]) for n in ('A','B')]
assert sum(d for _,d in contrib) == r['North',C]-r['North',P]
alt = db.execute('''SELECT b.value-a.value FROM revenue a JOIN revenue b
 ON a.region=b.region WHERE a.region=? AND a.month=? AND b.month=?
 AND a.value>0''',('North',A,C)).fetchone()[0]
assert alt == r['North',C]-r['North',A] == 10
growth = db.execute('''SELECT a.region,b.value-a.value FROM revenue a
 JOIN revenue b ON a.region=b.region WHERE a.month=? AND b.month=?
 AND a.value>0 AND b.value>a.value ORDER BY a.region''',(P,C)).fetchall()
assert growth == [(n,r[n,C]-r[n,P]) for n in regions
                  if (n,P) in r and (n,C) in r and r[n,P]>0 and r[n,C]>r[n,P]]
assert growth == [('South',20)]
path = [('ExpandCoverage','executed'), ('RefineGrain','executed'),
        ('ChangeBaseline','executed'), ('ReverseDirection','executed'),
        ('CounterPerspective','deferred: independent evidence absent'),
        ('SubstituteMetric','deferred: margin absent'),
        ('ChangeTime','deferred: weekly data absent'),
        ('ChangeObject','deferred: customer data absent'),
        ('Compose','rejected: redundant with seed')]
assert len(path)==9 and sum(s=='executed' for _,s in path)==4
# Transfer: additive vibration energy in two disjoint frequency bands.
prev, cur = {'low':60,'high':40}, {'low':30,'high':90}
changes = {k:cur[k]-prev[k] for k in prev}
assert changes == {'low':-30,'high':50}
assert sum(changes.values()) == sum(cur.values())-sum(prev.values()) == 20
assert Fraction(20,100) == Fraction(1,5)
print('Coverage:', coverage, 'Contributions:', contrib)
print('Alternative baseline delta:', alt, 'Growth:', growth)
print('Calling path:', path)
print('Transfer:', changes, 'total delta:', sum(changes.values()))
print('All deterministic assertions passed.')
```

## 8. Expected results and their meaning

| Generated view | Verified result | Interpretation boundary |
|---|---|---|
| Coverage | West missing October | Not proof of reporting failure |
| Product contribution | A −30; B +10; total −20 USD | Arithmetic attribution, not causation |
| Alternative baseline | North +10 USD versus August | Direction depends on baseline |
| Growth | South +20 USD | Not a forecast or recommendation |

East is excluded from directional classification because its baseline is zero. North declines against September but grows against August. Both statements are valid under their respective contracts. This is a concrete demonstration of perspective-dependent intelligence.

## 9. Counter-perspectives and explicit leftovers

A useful method does not manufacture a result for every candidate. The West observation motivates a counter-perspective: did reporting coverage change? Independent ingestion logs would be required to investigate that hypothesis. Likewise product contributions cannot distinguish price changes, demand changes or reporting artifacts. Preserve these as unresolved residuals, not as explanations.

The method must also reject a tempting transformation that sums regional ratios across products. Ratios are not additive; recompute from compatible numerator and denominator totals. An implementation that merely generates syntactically valid SQL can still violate this constraint.

## 10. Cross-domain method transfer

Consider a maintenance engineer investigating increased vibration energy. Bind Region to Machine, Product to disjoint FrequencyBand, booked revenue to integrated vibration energy in consistent units, and calendar month to comparable observation window. The transferable operator is decomposition of an additive metric under a reconciled partition. The synthetic example has total energy 100 then 120; low-band energy decreases by 30 and high-band energy increases by 50. The high band contributes the larger positive change.

This transfer does not establish a mechanical fault. Comparable sensor calibration, operating load, window duration and frequency partition are required. Do not transfer revenue-specific positive-baseline rules or decision direction blindly. Peak amplitude and overlapping spectral bands are counterexamples to additive decomposition. A new native signal-processing interface would be needed for real measurements.

## 11. UTN organization and method calling

Register the local method under `Method.Perspective.GenerateRegionalDivergence@0.1.0` and the transferable abstraction under `Method.Transfer.BaselineAndContribution@0.1.0`. These are proposed local names, not globally registered identities. A resolver must distinguish exact identity, compatible type, approximate mapping and unresolved candidates. Domain-specific bindings and validation contracts remain attached to each invocation. See [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md).

## 12. Round-trip and conformance

Recover a PGML method from its language representation, serialize it again, and compare operator semantics, applicability, objective, stopping policy and residual behavior. Run both original and recovered methods on the same fixture. Compare candidate sets, execution results and reasons for deferral, not just textual similarity. A recovered method that executes a fifth plan or invents margin data fails mandatory conformance even if other outputs match. Follow [SPEC-006](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md).

## 13. Controlled LLM experiment

Use the same model version, schema, tasks, tool permissions and inference budget. Randomize task order, isolate sessions and freeze scoring before collection. Hold out schemas and the maintenance transfer case. Compare six arms:

| Arm | Learning resource |
|---|---|
| A | Ordinary natural-language request and SQL |
| B | Detailed natural-language perspective definitions |
| C | Information-matched PRL definitions |
| D | PRL plus detailed natural-language generation methods |
| E | PRL plus information-matched PGML methods |
| F | E plus UTN resolution and independent feedback |

B/C and D/E isolate representation as far as possible; C/D tests added method content; E/F measures a bundled infrastructure effect requiring further ablation. Give matched arms the same operator definitions, examples and constraints. Record actual token and tool costs rather than assuming equal cost. Do not expose held-out answers or reference SQL. Report repeated trials and uncertainty intervals; count blocked and failed attempts.

## 14. Measure the dividend

Measure valid nonredundant perspectives per task, coverage of independently adjudicated useful views, invalid-plan rate, transfer success, native correctness, residual recall, and total token/time/tool cost. Novelty is relative to the supplied seed and catalog, not novelty to humanity. Assess decision relevance independently of the model that proposed the candidate. Include language authoring and maintenance costs in LEID. A gain from extra method information is not by itself a gain from structured syntax.

## 15. Testable hypotheses and falsification

- H1: Method resources improve valid perspective discovery on held-out schemas relative to perspective definitions alone.
- H2: PGML improves method recovery or cost relative to information-matched natural-language methods.
- H3: Explicit applicability constraints reduce invalid transfers without unacceptable loss of useful candidates.
- H4: Independent feedback improves subsequent performance on fresh fixtures, not merely the corrected fixture.
- H5: Reusable method resources amortize authoring and maintenance cost across repeated tasks.

Null or negative results remain valid contributions. If E does not outperform D, the evidence may favor method content rather than language form. If transfer succeeds only on near-identical schemas, the cross-domain claim must be narrowed. No parameter-level learning is inferred from in-context use.

## 16. Evolution and Collective Relay

A proposed method delta could add a mandatory reconciliation gate before contribution analysis. In this fixture the gate is already present; a future ablation can remove it and introduce incomplete product coverage to test its value. Archive the parent version, counterexample, candidate delta, independent regression tests and unresolved scope. Do not automatically promote a successful local patch into a universal method.

Relay the fixture, method representations, native oracle, calling path, failed candidates, experiment protocol and cognitive path: query execution → perspective selection → generation operator → transferable method → method evolution. See [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md).

## 17. Conclusion and next relay

The lab demonstrates a bounded, executable example of perspective generation and a synthetic transfer of additive decomposition. It does not establish that an LLM learns better from PGML. That is the next empirical task. The broader Language Scaling opportunity is to turn methods of discovering intelligence into explicit, reusable and verifiable learning resources.

Continue with [EX-005 — Graph and Trajectory Perspective Residual Lab](EX-005-Graph-and-Trajectory-Perspective-Residual-Lab.md), where a different representation carrier exposes perspectives that a selected textual description may omit.

**Do not only scale the learner. Scale the language it learns — including the language of methods.**
