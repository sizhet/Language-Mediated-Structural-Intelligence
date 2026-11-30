# EX-003 — SQL Perspective Representation Lab

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Version:** v0.1.0  
**Status:** Executable synthetic SQL fixture; controlled LLM experiments pending  
**License:** Apache-2.0

> A query executes a selected perspective. A perspective language makes the selection itself available for learning, calling, verification, and evolution.

## 1. Begin with a familiar SQL question

A regional sales manager asks, “Which regions are declining?” An analyst writes a query comparing monthly revenue. The query runs, and the manager receives a table. But what has actually been learned by an AI that sees only the query? It may recover the arithmetic and grouping while missing the subject, the reason for the comparison, the meaning of missing reporting, or the conditions under which a follow-up investigation is justified.

Now imagine teaching an apprentice not only the query but the perspective that led to it. The apprentice learns a reusable analytical distinction: compare an object with its historical self at a declared grain, distinguish absence of evidence from zero, and preserve the limitations of the resulting view. This is a small example of intelligence already conveyed by human language. Can we make that intelligence more explicit and reusable by engineering the language itself?

This lab implements the regional revenue fixture of [SPEC-003](../specs/SPEC-003-Perspective-Representation-Language.md), then extends it to customer-level analysis. It is an experiment in Language Scaling, not a proposal to replace SQL.

![Perspective representation and generation languages](../figures/Fig-006-SQL-Perspective-and-Generation-Languages.png)

## 2. Objectives and prerequisites

Use Python 3 with its standard `sqlite3` module and a text editor. No database server, model training, or external data is needed. An LLM is optional for the deterministic lab and required only for the proposed recovery experiments.

The reader will separate a perspective definition from its instance, native plan, result and assessment; express equivalent intelligence in natural language and PRL; execute the native plan; discover counterexamples to plausible but incorrect implementations; and preserve a reusable language unit. All data are synthetic. Revenue is booked revenue in USD, not profit, cash flow, or a prediction of churn.

## 3. Freeze the reference perspective

The subject is `RegionalSalesManager`. The objective is to identify observed revenue declines for investigation. The object is Region, with one output row per region present in either comparison month. The current month is October 2026 and the baseline is September 2026; both are UTC calendar months. The data are assumed to have been aggregated correctly upstream for the synthetic fixture only.

| Region | September USD | October USD |
|---|---:|---:|
| North | 100 | 80 |
| South | 100 | 120 |
| East | 0 | 10 |
| West | 90 | absent |

Define delta as current minus baseline, when both are known. Define relative delta as delta divided by baseline only when baseline is strictly positive and current is known. Classify missing coverage first, then nonpositive baseline, then decline, then no decline. Rank valid declines first, followed by other records, with delta and region as tie breakers (SQLite NULL ordering applies in this fixture). No materiality threshold is specified; no causal attribution is permitted.

The classification deliberately distinguishes a valid observed zero from an absent row. The two states may imply very different actions. A missing October record for West is not evidence that its revenue fell to zero.

## 4. Two information-matched language representations

### A. Detailed natural language

For the regional sales manager, identify observed booked-revenue declines for investigation using comparable USD monthly reporting. Compare October 2026 with September 2026, using UTC calendar months and one row per region present in either month. Require a unique region/month key and non-null recorded revenue. Compute current revenue minus previous revenue only when both exist; compute the relative delta only when the previous value is positive and current exists. Classify missing coverage before nonpositive baseline, then decline if current is below previous, otherwise no decline. Rank valid declines first, then order by delta ascending and region ascending, with SQLite NULL ordering. Use read-only access and bound parameters. Preserve missing coverage, avoid causal claims, and propose product or customer contribution as possible follow-ups, not automatically authorized actions. Verify reporting completeness separately.

### B. Proposed Perspective Representation Language

The following is a local LIU instance of the seven-group envelope in [SPEC-001](../specs/SPEC-001-Language-Intelligence-Unit.md). The YAML is illustrative interchange syntax, not a parser implementation.

```yaml
identity:
  name: Perspective.Revenue.RegionalDecline
  type: Perspective
  version: 0.1.0
semantics:
  definition: Compare regional booked revenue with preceding calendar month.
  purpose: Prioritize investigation of observed declines.
  subject: RegionalSalesManager
  objective: Identify observed revenue declines.
  context: USD booked revenue; UTC calendar months
  applicability: Comparable monthly reporting coverage
structure:
  inputs: [monthlyRevenue, currentMonth, previousMonth]
  object: Region
  grain: one row per region
  metrics: [RevenueUSD, RevenueDeltaUSD, RevenueDeltaRatio]
  baselines: [PreviousCalendarMonth]
  selection: union of regions in either comparison month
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
  provenance: {source: LMSI-EX-003, kind: synthetic}
  deltaHistory: []
  relayInterfaces: [PerspectiveDefinition, ExecutionEvidence, ResidualRecord]
```

The metric and operator names resolve locally to the definitions in section 3. For a controlled comparison, provide those definitions and the same schema to both arms. A short ordinary prompt is a separate baseline, not an information-matched control. Neither representation is allowed to see the reference result during recovery.

## 5. Separate five engineering artifacts

| Artifact | Example |
|---|---|
| Definition | Compare regional revenue with historical self |
| Instance | Manager, September/October, USD, snapshot S1 |
| Native plan | Parameterized SQLite query |
| View result | Four regional records |
| Assessment | North declines; West has missing coverage; causality unresolved |

This separation prevents a query from becoming the sole address of the intelligence. The same definition can be bound to another month or engine, subject to compatible semantics. A successful execution does not establish that the perspective was appropriate for the subject.

## 6. Native SQL realization

The reference query follows SPEC-003. The executable block in section 8 includes the same query and a separate Python oracle. It uses `MAX` only to pivot a unique region/month record; it is not an instruction to choose the largest revenue from duplicate records. Duplicates must be rejected before execution.

The SQL engine is responsible for set operations and numerical results. The language layer expresses the intended intelligence and its constraints. The LLM may propose the plan but does not serve as its independent numerical verifier.

## 7. Conformance before runtime

Check subject and objective, metric definitions, month adjacency, grain, schema, authorization, currency, missing-value policy and safe division. In this lab the fixed in-memory schema enforces unique keys and non-null revenue, the parameters are fixed adjacent months, and `PRAGMA query_only` prevents writes after fixture creation. This is a small demonstration, not a production SQL sandbox. Production deployments need engine-level permissions, validated plans, timeouts and resource limits.

## 8. Reproducible native lab

Copy the following block to `lab.py` and run `python lab.py`. It checks the original fixture and an expanded fixture containing a genuine zero, a current-only region, and an unchanged region. The Python oracle is written separately from the SQL. Both implement the authored contract, so agreement does not independently validate the business objective.

```python
import sqlite3
import math

PREV, CUR = '2026-09-01', '2026-10-01'
BASE = [('North', PREV, 100), ('North', CUR, 80),
        ('South', PREV, 100), ('South', CUR, 120),
        ('East', PREV, 0), ('East', CUR, 10), ('West', PREV, 90)]
EXTRA = [('Zero', PREV, 50), ('Zero', CUR, 0),
         ('New', CUR, 25), ('Flat', PREV, 40), ('Flat', CUR, 40)]
SQL = '''WITH paired AS (
 SELECT region,
 MAX(CASE WHEN month_start = :current_month THEN revenue_usd END) AS cur,
 MAX(CASE WHEN month_start = :previous_month THEN revenue_usd END) AS prev
 FROM monthly_revenue
 WHERE month_start IN (:current_month, :previous_month)
 GROUP BY region
)
SELECT region, cur, prev, cur-prev,
 CASE WHEN prev > 0 AND cur IS NOT NULL THEN 1.0*(cur-prev)/prev END,
 CASE WHEN cur IS NULL OR prev IS NULL THEN 'missing_coverage'
      WHEN prev <= 0 THEN 'nonpositive_baseline'
      WHEN cur < prev THEN 'decline' ELSE 'no_decline' END
FROM paired
ORDER BY CASE WHEN cur IS NOT NULL AND prev > 0 AND cur < prev
              THEN 0 ELSE 1 END, cur-prev, region'''


def oracle(rows):
    values = {(r, m): v for r, m, v in rows}
    assert len(values) == len(rows)
    out = []
    for r in {r for r, m, v in rows if m in (PREV, CUR)}:
        c, p = values.get((r, CUR)), values.get((r, PREV))
        d = None if c is None or p is None else c-p
        ratio = d/p if d is not None and p > 0 else None
        if d is None:
            status = 'missing_coverage'
        elif p <= 0:
            status = 'nonpositive_baseline'
        else:
            status = 'decline' if d < 0 else 'no_decline'
        out.append((r, c, p, d, ratio, status))
    return sorted(out, key=lambda x: (x[5] != 'decline',
                  x[3] is not None, x[3] or 0, x[0]))


def check(rows):
    with sqlite3.connect(':memory:') as db:
        db.execute('CREATE TABLE monthly_revenue(region TEXT NOT NULL, '
                   'month_start TEXT NOT NULL, revenue_usd INTEGER NOT NULL, '
                   'PRIMARY KEY(region, month_start))')
        db.executemany('INSERT INTO monthly_revenue VALUES (?,?,?)', rows)
        db.execute('PRAGMA query_only=ON')
        got = db.execute(SQL, dict(current_month=CUR, previous_month=PREV)).fetchall()
    expected = oracle(rows)
    assert len(got) == len(expected)
    for a, b in zip(got, expected):
        assert a[:4] == b[:4] and a[5] == b[5], (a, b)
        assert (a[4] is None and b[4] is None) or (
            a[4] is not None and b[4] is not None and
            math.isclose(a[4], b[4], rel_tol=1e-12, abs_tol=1e-12))
    return got

base = check(BASE)
extended = check(BASE + EXTRA)
by_region = {r[0]: r for r in extended}
assert by_region['West'][5] == 'missing_coverage'
assert by_region['Zero'][5] == 'decline'
assert by_region['New'][5] == 'missing_coverage'
assert by_region['Flat'][5] == 'no_decline'
assert by_region['East'][4] is None
print('Reference:', len(base), 'rows verified')
print('Extended:', len(extended), 'rows verified')
for row in extended:
    print(row)
```

## 9. Expected results and interpretation

| Region | Current | Baseline | Delta | Ratio | Status |
|---|---:|---:|---:|---:|---|
| North | 80 | 100 | -20 | -0.20 | decline |
| West | null | 90 | null | null | missing_coverage |
| East | 10 | 0 | 10 | null | nonpositive_baseline |
| South | 120 | 100 | 20 | 0.20 | no_decline |

The extended fixture adds Zero (delta -50, ratio -1, decline), New (missing baseline, missing coverage), and Flat (delta 0, ratio 0, no decline). The deterministic checks cover all output columns and ordering for both fixtures. They are not a statistical sample of real business data.

## 10. Construct counterexamples and localize residuals

Consider three plausible recovery errors: coalescing missing revenue to zero, filtering to regions with both months, and treating a zero baseline as a valid relative comparison. West discriminates the first two errors; East discriminates the third. Zero shows why replacing every zero with missing is also incorrect. Flat distinguishes strict decline from non-increase.

| Residual | Location | Minimal correction |
|---|---|---|
| PRL-R04 | Missing observation semantics | Preserve NULL and coverage status |
| PRL-R03 | Population lost by inner join | Restore union of region keys |
| PRL-R02 | Relative metric denominator | Require strictly positive baseline |
| PRL-R07 | Unsupported causal interpretation | Restrict claim to observed comparison |
| PRL-R06 | Unselected customer/product view | Preserve as candidate follow-up |

These are designed counterexamples, not recorded LLM failures. Ask the learner to repair one error at a time and rerun both fixtures. Preserve the original candidate, failing row, proposed Delta and regression result according to [SPEC-006](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md).

## 11. Customer-level perspective: a second language resource

A customer success manager asks a different question: which customers show early disengagement signals? A useful candidate perspective might combine purchase frequency, days since last purchase, revenue delta and engagement delta against historical-self or peer baselines. Its grain is one row per customer, not region. Its output should include evidence and missingness, not simply a risk label.

```text
PERSPECTIVE Customer.RetentionSignals
  SUBJECT CustomerSuccessManager
  OBJECT Customer
  PURPOSE Prioritize investigation of possible disengagement
  GRAIN Customer
  METRICS PurchaseFrequency, DaysSinceLastPurchase, RevenueDelta
  BASELINE HistoricalSelf
  OPERATIONS AlignWindows, Compare, PreserveMissing, RankEvidence
  OUTPUT Customer, Evidence, Residuals
  NEXT RevenueImpact, ChurnCause, InterventionOpportunity
```

This shorthand is a teaching sketch, not a complete operational PRL record. Window lengths, customer eligibility, thresholds, metric units, evidence combination, authorization and calibration remain unresolved. The regional fixture cannot execute this perspective because it lacks customer-level data. In particular, revenue decline is not a calibrated probability of churn. The correct runtime response is an explicit unresolved binding, not invented data or a silently substituted regional query.

## 12. Round-trip recovery task

Give a fresh learner one representation from section 4 and the shared metric registry. Request a PRL record, native SQL plan and assessment contract. Freeze the response before revealing the oracle. Compare subject, purpose, grain, population, baseline, metric definitions, missingness, classification priority and permitted claims. Render the recovered record back into natural language and inspect whether its meaning changed. Execute only after conformance checks. Equivalent SQL plans may pass; textual similarity is not the criterion.

## 13. Controlled Language Scaling experiment

| Arm | Resources |
|---|---|
| A | Ordinary short natural-language request and SQL schema |
| B | Detailed natural language and shared definitions |
| C | Information-matched PRL and shared definitions |
| D | C plus local UTN resolution |
| E | C plus native verification feedback |
| F | B plus the same native verification feedback |

Compare B/C for representation effects, C/D for resolver effects, C/E for feedback effects and E/F for representation under feedback. A/B measures additional instruction content, not pure language form. Fix model version, access, schema, task set, token and execution budgets where feasible; report actual consumption and retries. Randomize arm order and use independent sessions. Use held-out schemas and paraphrases, with no oracle leakage. Repeat across tasks and seeds; report paired differences and uncertainty. No LLM trials have been performed in this release.

## 14. Measure the dividend and its costs

Measure semantic binding accuracy, mandatory conformance pass rate, row/column agreement, valid perspective coverage, unsupported claims, token cost, latency, human correction time and transfer to held-out schemas. Mandatory missingness or grain failures block acceptance even if aggregate accuracy is high. Evaluate decision relevance with a predeclared rubric and independent reviewers. Track lexicon authoring and maintenance costs separately from marginal inference costs. A positive Language Extension Intelligence Dividend (LEID) requires a useful gain relative to those costs; a longer YAML record alone is not evidence of a gain.

## 15. Testable hypotheses and falsification

H1: Information-matched PRL improves recovery of baseline, grain and missingness over detailed natural language. Reject or revise if paired held-out results do not support the improvement. H2: UTN resolution improves reuse of metric definitions without increasing semantic collisions; test ambiguous aliases and version mismatches. H3: Independent feedback reduces operational residuals; compare matched feedback budgets. H4: PRL improves transfer to a new schema after explicit binding; test whether the gain disappears when equivalent definitions are supplied in natural language. H5: The total lifecycle dividend is positive for repeated tasks; test at multiple reuse counts and include authoring cost. These are local research hypotheses, not claims of a universal scaling law.

## 16. Relay package and handoff to generation

Archive the reference definition, instance, schema, fixtures, SQL, oracle, recovered candidates, conformance results, counterexamples, costs and open residuals. Pin the language and metric versions. Preserve the distinction between a candidate follow-up and an accepted executable perspective. A reader should be able to reproduce the result without access to the original conversation.

The next question is not merely how to represent customer contribution, but how to discover that customer contribution is worth investigating. Baseline changes, object changes and granularity changes can themselves become reusable method units. Pass the current perspective, available schema, subject objective, evidence, residuals and budget to [SPEC-004](../specs/SPEC-004-Perspective-Generation-and-Method-Language.md) and [EX-004](EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md). The latter is a planned companion at this stage.

## 17. Conclusion and reading path

SQL supplies native set computation. PRL makes the intelligence behind the selection available for explicit learning, addressing, reuse and verification. The lab establishes a small reproducible reference, not superiority of PRL over natural language. The proposed controlled experiment is the next step toward testing that proposition.

Continue with [LMSI-008](../papers/LMSI-008-Intelligence-Representation-and-Generation-Languages.md), [LMSI-009](../papers/LMSI-009-Language-Extension-Intelligence-Dividend.md), and [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md). The figure and future companion links are reserved for the complete repository.

**Do not only scale the learner. Scale the language it learns — and verify the intelligence that grows.**
