# EX-002 — Language-to-Scoring-Tree Round Trip

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Version:** v0.1.0  
**Status:** Reproducible synthetic fixture; controlled LLM experiments pending  
**License:** Apache-2.0

> Do not only scale the learner. Scale the language it learns — and verify the intelligence that grows.

## 1. Start with a small but consequential difference

A technician explains an inspection-prioritization method to an apprentice. The apprentice correctly remembers the evidence weights but interprets “three points or above” as “more than three points.” Almost the entire method has been recovered, yet one decision changes.

An LLM can exhibit the same kind of discrepancy. A fluent reconstruction may preserve the vocabulary, arithmetic and apparent reasoning while losing a boundary condition. How can we distinguish the recovery of an intelligence structure from the recovery of its appearance?

This lab turns that question into a finite, reproducible experiment. It extends the fixture in [SPEC-006](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md), rather than introducing a competing reference rule. The maintenance scenario is synthetic and must not be used as a real equipment safety procedure.

![Language intelligence capability boundaries](../figures/Fig-004-Language-Intelligence-Capability-Boundaries.png)

## 2. Learning objectives and prerequisites

The reader will encode a reference scoring tree in two language forms, recover a candidate, distinguish score agreement from decision agreement, localize a counterexample, propose a minimal Delta, and verify a new version. A second fixture introduces unknown evidence without silently treating it as zero. Finally, the reader will design a controlled comparison of language representations.

Python 3 and a text editor are sufficient for the deterministic exercise. An LLM is optional until the controlled recovery experiment. Read [EX-001](EX-001-Bilingual-SI-Research-as-Language-Extension.md) for the motivation and [SPEC-002](../specs/SPEC-002-Language-to-Structure-Pattern-Interface.md) for the pattern interface.

## 3. Freeze the reference intelligence

The subject is a maintenance technician; the objective is to prioritize inspection in a synthetic triage task. Three binary evidence variables are used:

| Variable | Meaning | Contribution when true |
|---|---|---:|
| V | Abnormal vibration | +2 |
| T | Rising temperature | +2 |
| L | Recent lubrication | -1 |

```text
Evidence V -- weight +2 --+
Evidence T -- weight +2 --+--> SUM --> score --> GE(3) --> inspect
Evidence L -- weight -1 --+
```

The reference score is `2*V + 2*T - L`. The decision is `score >= 3`. The original domain contains exactly eight binary combinations. The additive model assumes no interaction term; the weights are authored constants, not calibrated probabilities. No independence or causal claim is made about the evidence. The negative lubrication weight is merely part of the fixture.

The comparison contract requires exact score agreement and exact decision agreement for every binary input. Both are mandatory. Node identifiers and ordering of commutative additions may differ; threshold inclusivity, signed weights, input bindings and decision semantics may not. Real-world diagnostic effectiveness is outside scope.

## 4. Encode the same intelligence in two languages

### A. Information-complete natural language

Assign two points each for abnormal vibration and rising temperature, and subtract one point if lubrication was recent. Each indicator is either zero (false) or one (true). Sum the three signed contributions. Prioritize inspection at three points or above. Reject missing or nonbinary values. Return both the score and the inspection decision.

### B. Structured scoring language

```yaml
name: lab.MaintenanceTriage
version: 1.0.0
subject: maintenance-technician
purpose: prioritize-inspection
inputs:
  V: {meaning: abnormal-vibration, domain: [0, 1]}
  T: {meaning: rising-temperature, domain: [0, 1]}
  L: {meaning: recent-lubrication, domain: [0, 1]}
score:
  operator: SUM
  terms: {V: 2, T: 2, L: -1}
decision:
  operator: GE
  operand: score
  threshold: 3
  true_meaning: prioritize-inspection
invalid_input: REJECT
outputs: [score, inspect]
```

For an information-matched trial, supply the subject, purpose, and identity metadata in both arms. `GE` means greater than or equal to; provide this definition to both arms if needed. The YAML is a proposed lab representation, not a finalized grammar. It makes the operator and its binding explicit without adding new decision knowledge.

## 5. Recover a candidate without the oracle

Give a fresh learner only one representation and the following common instruction:

```text
Recover a typed scoring structure. Return input domains, signed weights,
aggregation, threshold operator, threshold value, invalid-input policy,
outputs, assumptions and unresolved commitments. Do not execute code.
Do not invent missing rules. Return a machine-readable record.
```

Keep the reference implementation and expected outputs hidden. Preserve the raw response, model identifier, settings, prompt and resolution manifest. A human participant can perform the same recovery exercise. Use a predeclared candidate selection rule, such as the first schema-valid candidate within a fixed attempt budget; do not choose by hidden test performance.

For the deterministic demonstration, deliberately inject the following candidate defect. It is not an observed LLM output:

```yaml
decision: {operator: GT, operand: score, threshold: 3}
```

All other fields remain unchanged. `GT` means strictly greater than.

## 6. Conformance before runtime

Following SPEC-006, G1 checks schema and pinned versions; G2 checks input bindings, domains and operator semantics; G3 checks the native interface, authorization and resource limits. The candidate's GT operator is well typed, but its intended semantics disagree with the reference. If this disagreement is already known during G2, production dispatch must be blocked.

For this lab only, a separate, explicitly authorized, side-effect-free diagnostic sandbox may evaluate the injected defect to characterize its consequences. This is not approval of the candidate for operational use. No model-generated code is executed: the interpreter accepts only a fixed set of operators and validated inputs. G4 records execution behavior, G5 compares against the independent oracle, and G6 records residuals and relay eligibility. Unknown mandatory checks are never treated as PASS.

## 7. Exhaustive binary fixture

| V | T | L | Score | Reference GE | Defective GT |
|---|---|---|---:|---|---|
| 0 | 0 | 0 | 0 | no | no |
| 0 | 0 | 1 | -1 | no | no |
| 0 | 1 | 0 | 2 | no | no |
| 0 | 1 | 1 | 1 | no | no |
| 1 | 0 | 0 | 2 | no | no |
| 1 | 0 | 1 | 1 | no | no |
| 1 | 1 | 0 | 4 | yes | yes |
| 1 | 1 | 1 | 3 | yes | no |

Score agreement is 8/8. Decision agreement is 7/8 (87.5%). Positive decision recall is 1/2 (50%); there is one false negative and no false positive. The mandatory operational contract fails. A high aggregate score must not conceal the failed decision invariant.

## 8. Native reference oracle and restricted interpreter

Save the following code as `round_trip_lab.py` and run `python3 round_trip_lab.py`. The authored truth table is independent of the candidate interpreter. The oracle covers the declared finite domain only.

```python
from itertools import product

ORACLE = {
    (0,0,0): (0,False), (0,0,1): (-1,False),
    (0,1,0): (2,False), (0,1,1): (1,False),
    (1,0,0): (2,False), (1,0,1): (1,False),
    (1,1,0): (4,True), (1,1,1): (3,True),
}

def evaluate(x, operator):
    if len(x) != 3 or any(type(v) is not int or v not in (0,1) for v in x):
        raise ValueError('binary evidence required')
    if operator not in ('GE', 'GT'):
        raise ValueError('unsupported operator')
    score = sum(w*v for w,v in zip((2,2,-1), x))
    return score, score >= 3 if operator == 'GE' else score > 3

def report(operator):
    pairs = [(x, expected, evaluate(x, operator))
             for x, expected in ORACLE.items()]
    scores = sum(a[0] == b[0] for _,a,b in pairs)
    decisions = sum(a[1] == b[1] for _,a,b in pairs)
    misses = [x for x,a,b in pairs if a != b]
    return scores, decisions, misses

assert report('GT') == (8,7,[(1,1,1)])
assert report('GE') == (8,8,[])
print('defective:', report('GT'))
print('repaired:', report('GE'))

# Separately declared extension: unknown evidence is None.
def completions(x):
    if len(x) != 3 or any(v is not None and
            (type(v) is not int or v not in (0,1)) for v in x):
        raise ValueError('invalid evidence')
    return product(*[(0,1) if v is None else (v,) for v in x])

def partial_oracle(x):
    outcomes = [ORACLE[y] for y in completions(x)]
    scores = [s for s,_ in outcomes]
    decisions = {d for _,d in outcomes}
    return min(scores), max(scores), (
        'INSPECT' if decisions == {True} else
        'NO_INSPECT' if decisions == {False} else 'UNRESOLVED')

def interval_candidate(x):
    if len(x) != 3 or any(v is not None and
            (type(v) is not int or v not in (0,1)) for v in x):
        raise ValueError('invalid evidence')
    bounds = [(min(0,w),max(0,w)) if v is None else (w*v,w*v)
              for w,v in zip((2,2,-1),x)]
    lo, hi = sum(a for a,b in bounds), sum(b for a,b in bounds)
    return lo, hi, ('INSPECT' if lo >= 3 else
                    'NO_INSPECT' if hi < 3 else 'UNRESOLVED')

cases = list(product((0,1,None), repeat=3))
assert all(partial_oracle(x) == interval_candidate(x) for x in cases)
assert interval_candidate((1,1,None)) == (3,4,'INSPECT')
assert interval_candidate((1,None,1)) == (1,3,'UNRESOLVED')
assert interval_candidate((0,None,0)) == (0,2,'NO_INSPECT')
for bad in [(1,2,0), (True,1,0), (1,0), (1,1,None)]:
    try:
        evaluate(bad,'GE')
    except ValueError:
        pass
    else:
        raise AssertionError('invalid binary input accepted')
print('partial-domain agreement:', len(cases), '/', len(cases))
```

## 9. Localize the Residual and propose a minimal Delta

```yaml
residual_id: rt-scoring-001:r1
family: [structural-recovery, operational, conformance]
location: decision.predicate
expected: GE
observed: GT
counterexample: {V: 1, T: 1, L: 1}
impact: missed-positive-decision
status: open
proposed_delta: replace-GT-with-GE
regression_obligation: all-eight-binary-fixtures
```

Do not rewrite the entire tree. Preserve the weights, aggregation and input bindings. Save the defective candidate as a distinct artifact and create a repaired version with the single operator change. The full regression run, not merely the counterexample, must pass before promoting the repair. This demonstrates Residual Localization and Constrained Delta Evolution at a small scale.

The defect is localized in the constructed candidate. In an actual LLM trial, its cause could be encoding ambiguity, retrieval, recovery, or serialization; the observed difference alone does not establish which mechanism caused it.

## 10. Unknown evidence and Explicit Leftover

The original fixture rejects missing values. A separate version may explicitly permit `None` as unknown. This is a semantic extension, not a correction to the original contract.

For each unknown indicator, consider both binary completions. Report the minimum and maximum attainable scores. Return INSPECT if every completion meets the threshold, NO_INSPECT if none does, and UNRESOLVED otherwise. This is a set-based policy, not a probability estimate. It assumes all binary completions are admissible; dependencies would require a constrained completion model.

| Evidence (V,T,L) | Score interval | Decision |
|---|---|---|
| 1,1,unknown | [3,4] | INSPECT |
| 1,unknown,1 | [1,3] | UNRESOLVED |
| 0,unknown,0 | [0,2] | NO_INSPECT |

The reference oracle enumerates completions; the candidate computes signed interval bounds. The two implementations are checked over all 27 partial assignments. The unknown variable remains an Explicit Leftover even if the decision is invariant. An unresolved decision is not permission to act, nor a negative decision. A next-question method may request the evidence most likely to resolve the decision under a separately specified cost and information model.

## 11. Reverse language rendering

The structure-origin protocol is S0 → L0 → S1. The complementary language-origin protocol is L0 → S1 → L1. Ask a separate learner to render the candidate structure in prose without seeing L0. A GT candidate should render “more than three,” while GE should render “three or above.” Compare commitments, not surface wording.

A reviewer checks weights, signs, threshold inclusivity, input domain, missing policy, objective and outputs. Mark each commitment preserved, contradicted or unassessed. If the source says merely “around three,” retain competing interpretations or ask for clarification; do not invent a unique reference. Repeated round-trip stability does not prove correctness.

## 12. A minimal UTN-addressable language resource

The following illustrative LIU uses the seven information groups of [SPEC-001](../specs/SPEC-001-Language-Intelligence-Unit.md). Its address is local to the lab, not a globally registered UTN name.

```yaml
identity: {name: lab.Operator.GE, type: Operator, version: 1.0.0}
semantics:
  definition: true exactly when left is greater than or equal to right
  applicability: ordered numeric operands
structure:
  inputs: [left, right]
  outputs: [boolean]
method: {calling_path: [validate-operands, compare, return]}
execution: {native_interface: restricted-numeric-comparator}
validation:
  evidence: [less-than-case, equality-case, greater-than-case]
  residuals: [unsupported-operand-types]
evolution: {provenance: EX-002, delta_history: []}
```

A language extension can expose this operator as a reusable intelligence address. Its value depends on successful resolution and correct use, not the existence of a name. See [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md).

## 13. Controlled Language Scaling experiment

The deterministic demonstration does not establish that structured language improves LLM recovery. To test that claim, use fresh sessions and the following arms:

| Arm | Resources |
|---|---|
| A | Ordinary short prose |
| B | Information-complete natural language |
| C | Information-matched structured language |
| D | B plus explicit recovery and boundary-check method in prose |
| E | C plus the same method in structured form |
| F | E plus UTN resolution and independent verification feedback |

B versus C isolates representation as far as practical; D versus E compares method representation with matched content. B versus D and C versus E test method-resource additions. E versus F measures a combined system intervention, not a pure language effect. Add separate UTN-only and verification-only ablations if attribution is required.

Freeze the model, settings, output contract, candidate selection, task budget and test split. Randomize task order and use fresh contexts to avoid leakage. Record actual token counts and costs; information matching does not imply equal token length. Run a separate budget-matched comparison if feasible. Report pre-feedback and post-feedback results separately. Use held-out scoring trees with varied signed weights, inclusive and strict predicates, conditional branches and unknown policies; do not reuse the public truth table as a hidden test.

## 14. Measurement and falsification

Report exact score agreement, decision agreement, positive recall, false positives, mandatory gate pass rate, commitment recovery, residual localization accuracy, clarification count, token usage, latency and verification cost. Report unknown and blocked outcomes separately. Undefined denominators remain undefined.

Estimate LEID as paired changes in verified task outcomes and lifecycle costs, following [LMSI-009](../papers/LMSI-009-Language-Extension-Intelligence-Dividend.md). Include lexicon construction, maintenance and resolution overhead. Do not collapse mandatory failures into a favorable aggregate.

Predeclare the primary endpoint (for example, all mandatory commitments and decisions preserved per task). Use paired task-level comparisons, repeated runs and uncertainty intervals; the eight rows of one tree are not eight independent LLM trials. Hypotheses are weakened if C does not outperform B under matched information, if method gains disappear on held-out trees, or if maintenance costs exceed the verified dividend. Negative results are valuable Relay contributions.

## 15. Transfer and method learning challenge

Ask the learner to transfer the recovery method, not the specific weights, to a synthetic inventory-review tree. Change the subject, metric meanings, threshold and missing policy. Supply the new domain rules independently; do not let analogy invent them. Evaluate whether the learner identifies signed contributions, tests equality boundaries, preserves unknowns and proposes minimal repairs.

The reusable Calling Path is: freeze commitments → recover typed structure → check conformance → execute authorized fixtures → compare independently → localize differences → propose Delta → regress → relay. This path can itself become a Method LIU. Transfer success must be measured on new tasks rather than inferred from a fluent explanation.

## 16. Collective Relay package and evidence status

Archive the exact source language, reference artifact, comparison contract, candidate versions, raw recovery outputs, model settings, fixture results, counterexamples, Delta, regression evidence and unresolved commitments. Include the cognitive path: a seemingly correct score leads to a missed boundary decision, which motivates explicit operators and independent verification. See [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md).

The deterministic Python fixture was executed during preparation: the defective binary candidate agreed on 8/8 scores and 7/8 decisions; the repaired candidate agreed on 8/8 decisions; the partial-domain interpreter agreed with the completion oracle on 27/27 assignments. Invalid binary input checks passed. These results verify only the authored synthetic fixture and its implementation. No LLM recovery trials, cross-domain transfer trials, real maintenance studies or statistical comparisons have been performed. The YAML formats remain proposals.

## 17. Next step

A small language extension can make an important operational distinction explicit. Its intelligence dividend, however, must be demonstrated through recovery and independent execution rather than assumed from syntax.

Continue with [EX-003 — SQL Perspective Representation Lab](EX-003-SQL-Perspective-Representation-Lab.md) to move from recovering a known scoring structure to expressing a subject-driven perspective. Then proceed to [EX-004](EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md) to investigate the language of methods that generate new perspectives.

**Language Scaling is not merely the expansion of what can be said. It is the expansion of what can be reliably recovered, operated, verified, and evolved.**
