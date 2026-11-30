# EX-006 — UTN Intelligence Lexicon and Method Calling Lab

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Version:** v0.1.0  
**Status:** Executable local synthetic fixture; controlled LLM study pending  
**License:** Apache-2.0

> UTN should make intelligence addressable without making intelligence uniform.

## 1. From a word to an intelligence address

An analyst asks for temporal divergence. A maintenance engineer asks for the same thing. Both may intend a comparison with a historical baseline, yet the objects, units, evidence and decisions differ. A shared expression is useful for discovery but insufficient for execution.

Imagine a learner that can recover the relevant method from that expression, inspect its applicability, bind a native interface, execute it, and report what remains unknown. The expression then becomes an address into a growing intelligence resource rather than merely a phrase. This is the engineering opportunity of Universal Type and Name (UTN) within Language Scaling.

![UTN-based growing intelligence lexicon](../figures/Fig-008-UTN-Based-Growing-Intelligence-Lexicon.png)

## 2. Objectives and prerequisites

Read [SPEC-001](../specs/SPEC-001-Language-Intelligence-Unit.md), [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md), [SPEC-006](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md) and [LMSI-010](../papers/LMSI-010-UTN-Based-Growing-Intelligence-Languages.md). Use Python 3 with its standard library. No network, model training or external registry is required.

The deterministic lab tests local resolution, pinned identity, ambiguity, operational gating, typed arguments, transfer and residual preservation. It does not establish that an LLM has learned a method or that UTN outperforms other registry designs.

## 3. Freeze the lexicon fixture

Follow the temporal-divergence fixture in SPEC-005. Extend it with an explicitly executable method in a separate namespace. The two perspective records remain structural resources, not executable methods.

| Namespace | Name | Version | Type | Unit | Capability |
|---|---|---|---|---|---|
| lmsi.retail | Perspective.Temporal.Divergence | 0.1.0 | Perspective | purchases_per_day | structural |
| lmsi.maintenance | Perspective.Temporal.Divergence | 0.1.0 | Perspective | mm/s | structural |
| lmsi.core | Method.SignedDifference | 0.1.0 | Method | bound at call | operational |

Both perspectives share the aliases `temporal divergence` and `时间差异`. The method has aliases `signed difference` and `有符号差分`. Alias membership is a retrieval relation, not proof of equivalence. Canonical revision identity is the tuple `(namespace, name, version)`; type is checked separately.

The method computes recent minus baseline for two comparable, nonnegative observations of the same metric and unit. This restriction is local to this fixture, not a universal definition of subtraction. Missing observations must not become zero. No causal conclusion follows from a signed difference.

## 4. An illustrative LIU record

```yaml
namespace: lmsi.core
unit:
  identity:
    name: Method.SignedDifference
    type: Method
    version: 0.1.0
  semantics:
    definition: Subtract a comparable baseline observation from a recent observation.
    purpose: Quantify directional change for investigation.
    applicability: Same metric and unit; comparable observation conditions.
  structure:
    inputs: [recent, baseline, metric, unit, comparability]
    operators: [subtract]
    outputs: [delta, unit]
  method:
    callingPath: [resolve, pin, check_contract, subtract, verify]
  execution:
    nativeInterfaces:
      - {engine: Python, operation: signed_difference, status: local_fixture}
    constraints: [known_values, nonnegative_observations, matching_metric, matching_unit, comparable]
  validation:
    conformance: local_fixture_only
    residuals: [causal_interpretation, external_observation_quality]
  evolution:
    provenance: EX-006 synthetic fixture
index:
  aliases: [signed difference, 有符号差分]
  planes:
    semantic: [TemporalComparison]
    operational: [SignedDifference]
    method: [BaselineComparison]
```

This is illustrative YAML, not a parser input or a ratified exchange format. The executable registry below implements a deliberately smaller projection of this record. A production implementation must also validate provenance, permissions, dependencies and resource contracts.

## 5. Information-matched language resources

**Natural-language resource:** To investigate temporal divergence in retail, compare recent and baseline purchase rates in purchases per day. In maintenance, compare recent and baseline vibration readings in mm/s. Use the same metric, units and comparable observation conditions. Compute recent minus baseline with known nonnegative observations; preserve missing observations and do not infer causes. If the domain is unclear, retain both perspectives. Use only the exact available revision of the approved method.

**Structured resource:** Provide the same facts through the three registry entries, their aliases, typed contracts, pinned references and the calling path above. For a controlled study, supply equivalent identity, version, applicability and evidence information to the natural-language group as well. The prose here is a teaching illustration, not a finalized token-matched prompt.

## 6. Resolution and dispatch are distinct

The resolver first retrieves candidates by normalized alias or exact pinned key. It then filters by domain, type, capability and unit. Zero retrieved candidates are unresolved; an absent exact key is unavailable; retrieved but incompatible candidates are incompatible; multiple surviving candidates are ambiguous. Only a unique surviving candidate is resolved.

Resolution does not grant execution authority. A separate adapter checks the pinned key, approved capability and actual arguments. A structural perspective can be resolved without being executable. An LLM may propose candidates but cannot authorize its own proposed interface.

## 7. Expected resolution cases

| Request | Expected status |
|---|---|
| Temporal divergence, retail, purchases/day | resolved |
| 时间差异, maintenance, mm/s | resolved |
| Temporal divergence without context | ambiguous |
| Temporal divergence with unit kg | incompatible |
| Unknown expression | unresolved |
| Missing pinned revision | unavailable |
| Temporal divergence requested as operational | incompatible |
| Signed difference requested as operational Method | resolved |

Ambiguity is a legitimate result. A forced answer would erase the very residual that can guide a better question or a new language unit.

## 8. Native method calling and transfer

The two perspectives can reuse the same method without being equivalent perspectives. Retail recent 0.1 and baseline 0.2 purchases/day yield -0.1 purchases/day. Maintenance recent 4 and baseline 3 mm/s yield +1 mm/s. These are synthetic observations, not diagnoses or churn predictions.

The shared structural method is subtraction under comparability constraints. The domain binding supplies metric identity, unit and meaning. A cross-domain mapping is exact only for the declared arithmetic scope; it does not transfer thresholds, causal explanations or decision policies. This follows the transfer boundary explored in [EX-004](EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md).

## 9. Executable reference fixture

Copy the following block into `ex006.py` and run `python3 ex006.py`. Exact rational arithmetic avoids floating-point tolerance ambiguity. The local allowlist is a fixture, not a general-purpose security boundary.

```python
from fractions import Fraction as F
from itertools import product

R = ('lmsi.retail', 'Perspective.Temporal.Divergence', '0.1.0')
M = ('lmsi.maintenance', 'Perspective.Temporal.Divergence', '0.1.0')
D = ('lmsi.core', 'Method.SignedDifference', '0.1.0')
registry = {
    R: ('retail', 'Perspective', 'structural', 'purchases_per_day',
        ('temporal divergence', '时间差异')),
    M: ('maintenance', 'Perspective', 'structural', 'mm/s',
        ('temporal divergence', '时间差异')),
    D: ('core', 'Method', 'operational', None,
        ('signed difference', '有符号差分')),
}

def resolve(expression='', *, key=None, domain=None, kind=None,
            capability=None, unit=None):
    if key is not None:
        if key not in registry:
            return 'unavailable', ()
        found = [key]
    else:
        term = expression.strip().casefold()
        found = [k for k, v in registry.items() if term in v[4]]
        if not found:
            return 'unresolved', ()
    eligible = []
    for k in found:
        d, t, c, u, _ = registry[k]
        if domain is not None and d != domain:
            continue
        if kind is not None and t != kind:
            continue
        if capability is not None and c != capability:
            continue
        if unit is not None and u not in (None, unit):
            continue
        eligible.append(k)
    if not eligible:
        return 'incompatible', tuple(found)
    return ('resolved' if len(eligible) == 1 else 'ambiguous',
            tuple(eligible))

# Independent local binding catalog; no arbitrary code dispatch.
bindings = {'purchase_rate': 'purchases_per_day', 'vibration': 'mm/s'}

def call(key, recent, baseline, metric, baseline_metric,
         unit, baseline_unit, comparable):
    if key != D or key not in registry:
        return 'blocked', None
    if (metric != baseline_metric or unit != baseline_unit
            or bindings.get(metric) != unit or unit is None
            or comparable is not True):
        return 'incompatible', None
    if recent is None or baseline is None:
        return 'leftover', None
    if type(recent) not in (int, F) or type(baseline) not in (int, F):
        return 'incompatible', None
    if recent < 0 or baseline < 0:
        return 'incompatible', None
    return 'ok', (F(recent) - F(baseline), unit)

checks = [
    (resolve('temporal divergence', domain='retail', unit='purchases_per_day'), ('resolved', (R,))),
    (resolve('时间差异', domain='maintenance', unit='mm/s'), ('resolved', (M,))),
    (resolve('temporal divergence'), ('ambiguous', (R, M))),
    (resolve('temporal divergence', unit='kg')[0], 'incompatible'),
    (resolve('unknown')[0], 'unresolved'),
    (resolve(key=(*R[:2], '9.9.9'))[0], 'unavailable'),
    (resolve('temporal divergence', capability='operational')[0], 'incompatible'),
    (resolve('signed difference', kind='Method', capability='operational'), ('resolved', (D,))),
]
for actual, expected in checks:
    assert actual == expected, (actual, expected)
print('Resolution: 8/8')

p = ('purchase_rate', 'purchase_rate', 'purchases_per_day', 'purchases_per_day', True)
v = ('vibration', 'vibration', 'mm/s', 'mm/s', True)
assert call(D, F(1,10), F(2,10), *p) == ('ok', (F(-1,10), p[2]))
assert call(D, 4, 3, *v) == ('ok', (F(1), v[2]))
assert call(R, 1, 2, *p)[0] == 'blocked'
assert call(D, None, 2, *p)[0] == 'leftover'
assert call(D, -1, 2, *p)[0] == 'incompatible'
assert call(D, 1, 2, *p[:-1], False)[0] == 'incompatible'
assert call(D, 1, 2, p[0], v[0], p[2], v[2], True)[0] == 'incompatible'
assert call(D, 1, 2, p[0], p[1], 'kg', 'kg', True)[0] == 'incompatible'
print('Dispatch and transfer: 8/8')

# Independent arithmetic invariant: baseline + delta = recent.
count = 0
for args, a, b in product((p, v), range(5), range(5)):
    status, result = call(D, a, b, *args)
    assert status == 'ok' and result[1] == args[2]
    assert b + result[0] == a
    count += 1
print(f'Arithmetic invariant: {count}/50')
```

## 10. Verification interpretation

Expected output:

```text
Resolution: 8/8
Dispatch and transfer: 8/8
Arithmetic invariant: 50/50
```

The invariant is checked independently of the subtraction expression. It establishes arithmetic consistency over the finite tested domain, not general correctness of registry resolution or external observations. The comparability flag is a supplied fixture assertion; real comparability requires independent evidence. No benchmark of retrieval latency or LLM accuracy is implied.

## 11. Residual localization and growing types

Suppose a new expression, `seasonally adjusted divergence`, is not in the registry. Do not alias it silently to temporal divergence. Record a candidate with required seasonal baseline, time-window compatibility, adjustment method and missing evidence. OTHERS is a holding category, not a wildcard type.

| Residual | Proposed Delta | Acceptance condition |
|---|---|---|
| Ambiguous alias | Add domain-qualified retrieval or ask a question | Preserve both unqualified candidates |
| Missing revision | Recover pinned artifact | Verify identity and provenance |
| Unit mismatch | Propose typed conversion | Verify dimensions and conversion scope |
| Seasonal adjustment absent | Candidate method and type | Independent seasonal fixtures |
| Causal interpretation absent | Separate causal perspective | Appropriate causal evidence |

A new revision must not overwrite an old key. A new alias index may be versioned separately from semantic content. The local lab does not implement publication, migration or distributed conflict resolution.

## 12. Name resolution as a learnable method

Represent the resolver's calling path as a candidate method LIU: normalize, retrieve, filter, preserve alternatives, ask for missing context, pin, check and return. Compare it with a retrieval-first LLM proposal or a semantic-search implementation. Record where each method fails, including false resolution, excessive abstention and retrieval cost.

A method for improving resolution is itself a possible language resource. This is a small example of recursive Method Learning: learn not only which address to call, but how to discover a suitable address. Any new resolver must remain outside its own approval boundary and satisfy regression tests.

## 13. Controlled LLM experiment

Use the same model snapshot, task distribution, native tool access and comparable token budgets. Reset context between trials; randomize task order; hold out aliases, domains and ambiguous cases. Freeze the registry and oracle before evaluation.

| Arm | Resource |
|---|---|
| A | Ordinary task description |
| B | Detailed natural language with all registry facts and method rules |
| C | Same facts in structured LIU records, without automated resolution |
| D | C plus pinned UTN resolver |
| E | D plus explicit method calling path and residual feedback |
| F | B plus equivalent resolver, method rules and feedback |

B versus C isolates representation approximately; C versus D measures added resolver access; E versus F compares expression under matched tooling and method information. A is a practical baseline, not an information-matched causal control. Record actual token use and tool calls rather than assuming equal cost. No LLM trials have been run.

## 14. LEID measurements

Measure exact-key resolution accuracy, false-resolution rate on ambiguous tasks, correct abstention, contract violation rate, valid method execution, held-out transfer success, residual recall, token use and end-to-end cost. Report conditional accuracy and coverage together; abstaining on every task is not a useful success. Include lexicon construction, maintenance and migration cost in lifecycle LEID.

For a fixed task mix, a simple cost dividend is baseline total cost minus extended-language total cost at a declared minimum quality level. Report quality separately rather than hiding mandatory conformance failures inside an aggregate score. See [LMSI-009](../papers/LMSI-009-Language-Extension-Intelligence-Dividend.md).

## 15. Testable hypotheses and falsification

- H1: Structured LIUs improve exact identity recovery relative to equally informative prose. Reject or narrow if matched trials show no improvement.
- H2: Typed resolution reduces false dispatch without unacceptable loss of coverage. Test against matched retrieval baselines.
- H3: Explicit method contracts improve held-out cross-domain transfer. Reject if transfer fails despite valid bindings or gains disappear with matched information.
- H4: Residual-preserving resolution improves subsequent clarification efficiency. Measure total turns and errors, not just first-turn answers.
- H5: Repeated reuse amortizes lexicon construction cost. Reject for task mixes where maintenance and lookup costs exceed measured benefits.

Predeclare effect sizes, sampling and acceptance thresholds before running the LLM study. Report negative results and uncertainty.

## 16. Collective Relay package

Archive the registry snapshot, exact method key, alias index, binding catalog, fixture code, expected and actual output, failed requests, candidate type proposals and experiment prompts. Preserve the cognitive path: shared word → ambiguity → typed address → pinned method → native execution → residual → new language resource.

A recipient should reproduce the deterministic fixture first, then add a third domain or a competing method with a different contract. Do not erase ambiguity to make the demonstration look successful. Follow [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md) for governed evolution.

## 17. Conclusion and next relay

UTN can organize the intelligence accumulated in a language and provide new addresses through which learners discover methods. Conversely, every unresolved expression, failed binding and verified transfer may supply a new resource for UTN growth. This is the proposed UTN–Language Co-Evolution mechanism, not yet a measured scaling law.

The lab demonstrates a local deterministic subset of that mechanism. The next step is [EX-007](EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md), where typed language resources and method calling can support selective world modeling and native feedback.

> Do not only scale the learner. Scale the language it learns — and make its intelligence addressable, callable and verifiable.
