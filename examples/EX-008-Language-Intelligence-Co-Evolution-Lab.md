# EX-008 — Language–Intelligence Co-Evolution Lab

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**License:** Apache-2.0  
**Status:** Executable synthetic fixture; comparative LLM experiments proposed

> Do not only scale the learner. Scale the language it learns — and preserve the verified intelligence of every useful evolution.

## 1. Reader cognitive transition

Imagine a business analyst who has learned to compare activity counts between two periods. The method works when the observation periods are comparable. One day the analyst encounters a shorter observation period and incorrectly reports a decline. A colleague discovers that the activity rate is unchanged. The correction is simple, but what should be learned from it?

One option is to correct the report. Another is to record a new rule: compare rates when exposure differs. A third is to learn a method for discovering when a comparison requires normalization. A fourth is to preserve the original mistake, its counterexample, the corrected method, its applicability conditions and a reproducible test so another analyst can inherit the improvement.

These alternatives illustrate different levels of intelligence growth. The fourth makes the correction a durable language resource, rather than a transient conversational success. It also makes the next correction easier to localize. This is the central engineering idea of Language–Intelligence Co-Evolution.

## 2. Objective and evidence boundary

This lab operationalizes [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md) and [LMSI-014](../papers/LMSI-014-Language-Intelligence-Co-Evolution-and-Collective-Relay.md). It connects the preceding examples into a small governed evolution cycle. The research question is whether verified corrections can become reusable language and method resources, and whether their accumulation can improve subsequent problem solving at acceptable lifecycle cost.

The deterministic fixture demonstrates a semantic correction, scoped promotion, version retention, transfer checks and a second evolution cycle. It does not demonstrate autonomous LLM learning, parameter updates, distributed consensus or a quantitative scaling law. All observations are synthetic. The candidate methods and reference expectations are authored in advance; no model inference is required to reproduce them.

![Language–intelligence co-evolution](../figures/Fig-012-Language-Intelligence-Co-Evolution.png)

## 3. Inherit: the initial intelligence stock

Use the activity-count fixture of SPEC-008. The subject is an operations analyst; the objective is to determine the direction of activity intensity between two observation periods. The inherited count comparison remains valid for a different objective: direction of total observed count. It must not be silently redefined.

| Fixture | Previous count / days | Current count / days | Count direction | Intensity direction |
|---|---|---|---|---|
| A | 100 / 10 | 80 / 8 | Decline | Equal |
| B | 100 / 10 | 72 / 8 | Decline | Decline |
| C | 100 / 10 | 96 / 8 | Decline | Increase |
| D | 100 / 10 | 80 / unknown | Decline | UNKNOWN |

The initial language resource says: compare current and previous counts and classify their direction. The recovered native method is a signed comparison. The missing distinction is between an extensive quantity (total count) and an exposure-normalized quantity (count per day). The language can express both, but the inherited method does not select between them.

The initial registry contains a pinned `Method.CountDirection@1.0.0`. Its verified scope is count direction, not intensity. Applying it to intensity is a misuse of a valid method rather than proof that the method itself is invalid.

## 4. Localize: distinguish semantic and operational residuals

The native arithmetic is correct in all four original cases. The objective binding is not. A and C are decisive counterexamples to the claim that count direction determines intensity direction. D exposes a missing precondition: exposure is unknown. B is a coincidental agreement and cannot validate the general rule.

Record `R-001` as objective-to-metric mismatch and `R-002` as missing exposure. Retain `R-003` for comparability of event definitions, observation coverage and operating conditions. The first two can be addressed locally; the third cannot be resolved merely by dividing by time.

A useful residual record includes the affected pinned method, subject, objective, input, expected behavior, observed behavior, evidence source and unresolved assumptions. The generator may propose a localization, but the comparison contract and evidence must be reviewable independently.

## 5. Propose: competing language and method Deltas

Consider three candidates: retain the count method for intensity; normalize counts but replace unknown exposure with one day; normalize only under explicit positive known exposure and comparability. The first fails the semantic counterexamples. The second fabricates evidence and fails D. The third is eligible for scoped verification.

An illustrative LIU fragment (not a new normative schema):

```yaml
Identity:
  Name: Method.ExposureNormalizedDirection
  Type: ComparisonMethod
  Version: 1.0.0
Semantics:
  Purpose: Compare event intensity across observation periods
  Applicability: Comparable event definitions and positive known exposure
Structure:
  Inputs: [PreviousCount, PreviousExposure, CurrentCount, CurrentExposure]
  Operators: [Normalize, Compare]
  Outputs: [Direction, Residual]
Method:
  CallingPath: [CheckObjective, CheckComparability, CheckExposure, CompareRates]
Execution:
  NativeInterfaces: [ExactRationalComparison]
Validation:
  Evidence: [FixtureA, FixtureB, FixtureC, FixtureD]
  Residuals: [Seasonality, Coverage, CausalAttribution]
Evolution:
  Provenance: R-001 and R-002
  DeltaHistory: [D-001]
```

The language extension introduces a distinction, a method, its constraints and a calling address. It does not require a tokenizer change or model retraining. The unit can initially be supplied as context or retrieved from an external registry.

## 6. Organize: UTN, dependencies and scope

Preserve both `Method.CountDirection@1.0.0` and `Method.ExposureNormalizedDirection@1.0.0`. A new semantic purpose warrants a distinct identity, not an invisible replacement. A caller must select the method according to the objective and resolve a pinned version before execution. Alias matching alone is insufficient.

The normalization method depends on compatible event semantics, known exposure units, nonnegative counts and positive exposure. Unknown exposure is distinct from zero exposure; both block rate computation. Unknown comparability is distinct from a confirmed mismatch; both prevent a conclusive intensity comparison. The example uses days in the business domain and hours in a machine domain; each comparison must use internally consistent units. Cross-domain reuse is a method mapping, not equality of domain objects.

## 7. Execute and verify: first evolution cycle

Use exact rational arithmetic to avoid floating-point threshold artifacts. Compare the candidate with fixed expected labels and an independently expressed cross-product oracle. For positive denominators, comparing current count times previous exposure with previous count times current exposure is equivalent to comparing the two rates.

The four fixtures must produce Equal, Decline, Increase and UNKNOWN. UNKNOWN is a correct abstention, not a successful numerical prediction. Report decision coverage separately from conformance. An unknown exposure must never be filled with an invented value. A confirmed zero count with positive exposure is valid.

The original count method agrees with the intensity contract on only one of four fixtures. The corrected method conforms on all four, with three determinate decisions. This is a local synthetic result, not an estimate of general model accuracy.

## 8. Evolve: promotion, preservation and rollback

Promote the normalized method only for the declared comparison contract and verified fixture scope. Retain the original method for total-count objectives. Retain the failed candidate and its counterexamples as labeled learning artifacts. The correction must not overwrite historical evidence or change old pinned references.

A production promotion requires a reviewer, dependency manifest, regression report and rollback policy. In this lab the promotion decision is illustrative and made by the authored test contract, not by an independent human review board. A failed mandatory gate blocks promotion regardless of aggregate performance. A stale proposal must be rebased and retested or preserved as a competing branch.

## 9. Relay: from corrected result to generation method

A corrected rule answers the present question. A generation method can help answer future questions. Propose `Method.SelectComparisonBasis@1.0.0` with the following calling path:

1. Identify the subject and objective: total, intensity, risk, or another measure.
2. Inspect the candidate metric and its exposure or denominator requirements.
3. Generate admissible comparison bases, including a no-change alternative.
4. Check semantic compatibility, coverage, units and required evidence.
5. Select an eligible method or preserve an explicit unresolved branch.
6. Execute through the pinned native interface and verify against the contract.
7. Record failed alternatives and propose a new residual if the contract is not satisfied.

This method is a candidate PGML resource, not a complete autonomous planner. It generalizes the discovery process without claiming that every metric should be normalized. For example, total revenue and revenue per customer answer different questions; one cannot automatically replace the other.

## 10. Second cycle: transfer exposes another residual

A machine-maintenance analyst inherits the normalization method and compares event intensity per operating hour. Three synthetic held-out cases illustrate successful transfer and its limit.

| Case | Previous events / hours | Current events / hours | Comparable operating conditions? | Expected |
|---|---|---|---|---|
| M1 | 12 / 6 | 8 / 4 | Yes | Equal |
| M2 | 12 / 6 | 12 / 4 | Yes | Increase |
| M3 | 12 / 6 | 8 / 4 | Unknown | UNKNOWN |
| M4 | 12 / 6 | 0 / 4 | Yes | Decline |

A rate-only implementation would label M3 Equal. The arithmetic is valid but the inference is unsupported. This is `R-004`, a transfer applicability residual. The new domain makes a previously declared semantic condition operationally important. A second Delta binds the comparability condition to an explicit three-valued input and blocks execution when it is not confirmed. This is a refinement of the interface, not discovery of a new physical law.

Publish the refined interface as `Method.ExposureNormalizedDirection@2.0.0` because callers must now supply an explicit comparability value. Preserve the first version and provide migration guidance: supply true only when the comparison contract is supported by evidence; otherwise supply false or unknown. No default true is permitted in the new interface.

The lab treats the comparability flag as an externally supplied fixture. Determining actual comparability from sensor data remains an open research problem. The second cycle illustrates how transfer can generate a new language resource rather than merely consume an existing one.

## 11. Executable reference lab

Save the following block as `lab.py` and run with Python 3. No external dependencies are required. The exhaustive domain is deliberately finite. The reference oracle is separately expressed but authored in the same document; independent external reproduction remains necessary.

```python
from fractions import Fraction
from itertools import product

UNKNOWN = 'UNKNOWN'

def direction(a, b):
    return 'Increase' if a > b else 'Decline' if a < b else 'Equal'

def count_method(p, pd, c, cd):
    return direction(c, p)

def rate_v1(p, pd, c, cd):
    if pd is None or cd is None or pd <= 0 or cd <= 0 or min(p, c) < 0:
        return UNKNOWN
    return direction(Fraction(c, cd), Fraction(p, pd))

def rate_v2(p, pd, c, cd, comparable):
    if comparable is not True:
        return UNKNOWN
    return rate_v1(p, pd, c, cd)

def oracle(p, pd, c, cd, comparable):
    if comparable is not True or pd not in (1, 2, 4, 6, 8, 10) or cd not in (1, 2, 4, 6, 8, 10) or p < 0 or c < 0:
        return UNKNOWN
    delta = c * pd - p * cd
    return {1: 'Increase', 0: 'Equal', -1: 'Decline'}[(delta > 0) - (delta < 0)]

business = [
    (100, 10, 80, 8, 'Equal'),
    (100, 10, 72, 8, 'Decline'),
    (100, 10, 96, 8, 'Increase'),
    (100, 10, 80, None, UNKNOWN),
]
assert sum(count_method(*x[:4]) == x[4] for x in business) == 1
assert all(rate_v1(*x[:4]) == x[4] for x in business)
assert all(rate_v2(*x[:4], True) == x[4] for x in business)

machine = [
    (12, 6, 8, 4, True, 'Equal'),
    (12, 6, 12, 4, True, 'Increase'),
    (12, 6, 8, 4, None, UNKNOWN),
    (12, 6, 0, 4, True, 'Decline'),
]
assert sum(rate_v1(*x[:4]) == x[5] for x in machine) == 3
assert all(rate_v2(*x[:5]) == x[5] for x in machine)

n = 0
for p, pd, c, cd, comp in product(
    range(-1, 4), (None, 0, 1, 2), range(-1, 4),
    (None, 0, 1, 2), (True, False, None)
):
    assert rate_v2(p, pd, c, cd, comp) == oracle(p, pd, c, cd, comp)
    n += 1
assert n == 1200
print('Business: count 1/4; rate 4/4; regression 4/4')
print('Machine: rate v1 3/4; rate v2 4/4')
print(f'Finite-domain differential checks: {n}/{n}')
```

The oracle is restricted to the declared fixture exposure values, not a general-purpose reference for arbitrary exposure. The finite-domain test includes negative counts, zero exposure and unknown exposure. Production interfaces must additionally validate data types, units, provenance and resource limits before dispatch.

## 12. Results and interpretation

| Check | Before | After |
|---|---:|---:|
| Business intensity conformance | 1/4 | 4/4 |
| Machine transfer conformance | 3/4 | 4/4 |
| Business regression after second Delta | — | 4/4 |
| Finite-domain differential checks | — | 1200/1200 |

The first Delta changes the selected metric; the second makes an applicability condition executable. Neither requires discarding the earlier count method. In both corrected four-case sets, determinate coverage is 3/4. Correct abstention must not be confused with increased prediction coverage. The fixtures are selected to expose known defects and cannot support a statistical generalization.

## 13. Collective Relay package and cognitive path

The package below is a manifest design, not a claim that a distributed registry has been deployed.

| Package group | Lab contents |
|---|---|
| Manifest | EX-008, v0.1.0, dependencies on SPEC-001 through SPEC-008 |
| Problem | Count versus intensity; transfer comparability |
| Intelligence artifacts | Count method, normalized method, candidate basis-selection method |
| Change history | D-001 metric correction; D-002 explicit comparability interface |
| Verification | Fixed labels, exact arithmetic, cross-product oracle, regression checks |
| Cognitive path | Correct report → distinguish objective → normalize → test transfer → expose applicability |
| Open residuals | Coverage, seasonality, operating load, causal interpretation, automated method selection |
| Reproduction guide | Python block, expected output, fixture scope and limitations |

A recipient should be able to reconstruct why the new distinction matters before learning its terminology. Invite the recipient to challenge the assumption of proportional exposure, supply a counterexample, or propose a better denominator. Preserve failed alternatives as negative evidence. The cognitive path is an external explanatory artifact, not a representation of hidden model reasoning.

## 14. Language Scaling and LEID experiment

Use a fixed base model and held-out tasks, with repeated trials and comparable inference budgets. The following six arms follow SPEC-008:

| Arm | Resources |
|---|---|
| A | Ordinary natural language and task tools |
| B | Information-matched prose definitions and methods |
| C | Structured LIUs and PGML with the same information as B |
| D | C plus UTN resolution and native verification |
| E | D plus governed Delta history and counterexamples |
| F | E plus cognitive path and reproducible relay package |

B versus C isolates representation format as far as practical. D versus E tests accumulated corrections, not pure format. E versus F tests additional relay context. Add an information-matched prose relay control and ablate UTN, verification and cognitive path separately. Record model version, prompts, tool access, token counts, latency, human review time and maintenance cost. Freeze held-out fixtures before candidate evaluation and avoid leakage from Delta history.

Measure mandatory conformance, determinate coverage, error recurrence, transfer success, residual discovery precision, reproduction time and total lifecycle cost. Report negative Language Extension Intelligence Dividend (LEID) when additional resources increase cost without sufficient benefit. A fixed-model inference improvement is not evidence of persistent parameter learning.

## 15. Testable hypotheses and falsification

| Hypothesis | Evidence against it |
|---|---|
| H-EX008-01: Governed Delta history reduces recurrence of known errors | Matched static resources perform equally or better on held-out tasks |
| H-EX008-02: Method-language inheritance improves transfer | Transferred methods fail applicability checks more often or cost more without benefit |
| H-EX008-03: Explicit residuals improve safe abstention | Unknowns are still silently resolved, or unnecessary abstention dominates |
| H-EX008-04: Cognitive relay improves independent reproduction | Information-matched prose achieves equal or better reproduction cost and fidelity |
| H-EX008-05: Verified language evolution yields cumulative LEID | Regression, maintenance burden or correlated errors erase the measured gains |

Pre-register task-specific effect sizes and mandatory gates before running the comparative study. Report uncertainty and individual failure cases rather than treating a single average as proof. A useful counterexample is a research contribution even if it defeats the proposed method.

## 16. Integration, implementation and open residuals

EX-001 introduces shared bilingual semantic resources; EX-002 adds structural recovery and conformance; EX-003 makes perspectives explicit; EX-004 adds generation and transfer methods; EX-005 exposes unselected perspectives; EX-006 provides UTN addressing; EX-007 connects world feedback and local model refinement. EX-008 supplies the governance loop that can turn each verified result into a subsequent learning resource.

The initial MVP can use a local versioned registry, fixture runner and human review. Add immutable references, dependency checking, scoped promotion, rollback and relay export before attempting autonomous evolution. The next stage can use LLMs to propose candidate Deltas and methods, with independent verification and bounded recursion. A final stage can connect controlled world interaction, preserving provenance and grounding rather than treating language descriptions as sensor evidence.

Open residuals include semantic equivalence across domains, confidence calibration, competing types, resource-aware prioritization, automatic applicability discovery, distributed trust and benchmark contamination. A method that proposes changes to its own verification policy must not authorize those changes itself. Stop when a mandatory condition is unresolved, the resource budget is exhausted, or independent review is required.

## 17. Conclusion and relay invitation

Language Scaling is not simply the accumulation of more words or examples. It can be understood as the controlled growth of language-addressable intelligence: structures, operators, perspectives, methods, applicability conditions, counterexamples and verification interfaces. The learner can inherit these resources, propose new structures and return verified improvements to the language stock.

The lab demonstrates the mechanics of two small evolution cycles under synthetic conditions. Whether these mechanics deliver sustained intelligence gains for LLMs remains an empirical question. Begin the next relay with one residual, one candidate Delta, one independent test and one reproducible package. A failed candidate with a clear counterexample is as valuable to the research program as a successful local correction.

**Language Scaling becomes cumulative when verified intelligence becomes a language resource for the next intelligence evolution.**
