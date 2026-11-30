# EXT-005 — UTN–Language Co-Evolution and Multi-Plane Organization

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Status:** Research extension; proposed hypotheses and executable synthetic demonstration  
**License:** Apache-2.0

> Do not only scale the learner. Scale the language it learns — and the organization through which its intelligence grows.

## 1. Motivation: from naming intelligence to growing intelligence languages

Consider a researcher who asks an AI to investigate temporal divergence. The phrase may refer to a change in sales, a shift in vibration, or a disagreement between predicted and observed trajectories. A conventional dictionary can explain the words. A domain-specific language can encode a particular operation. Neither alone necessarily tells the learner which method to call, which assumptions must hold, or how to revise the method when the observations contradict it.

Universal Type and Name (UTN) offers a proposed bridge. A language expression becomes an entry point into a structured, versioned intelligence resource. Conversely, a verified method or newly discovered structural distinction can become a new expression in the language. The bridge is therefore bidirectional rather than a static naming service.

The research question is whether this reciprocal process can improve the recoverability, composability and transferability of intelligence without requiring a new foundation model for every extension. This is a hypothesis about effective system intelligence, not a claim that adding names changes model parameters.

## 2. Cognitive transition and relationship to LMSI

The starting point is familiar: a model learns language and uses it to solve tasks. LMSI separates the computational carrier from the target intelligence structures represented through language. Intelligence-Oriented Language Engineering then makes the learned language an engineering variable.

A new residual appears as artificial languages grow: independently developed expressions may refer to overlapping methods, conflicting assumptions or incompatible units. A flat vocabulary becomes difficult to govern. A single classification tree may also obscure relationships that matter only from a particular operational or evidential perspective.

UTN addresses this organizational residual. It does not replace natural language, domain grammars, native computation or verification. It supplies a proposed shared resolution layer among them. This extension develops the research direction in [LMSI-010](../papers/LMSI-010-UTN-Based-Growing-Intelligence-Languages.md), using [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md) as its interface anchor.

## 3. UTN–Language Co-Evolution Hypothesis

The hypothesis is that a growing intelligence lexicon and a growing artificial intelligence language can reinforce one another under evidence-governed evolution.

The forward direction is language-to-UTN: recover candidate structures from language, distinguish their contracts, identify recurring patterns, propose types and names, and register verified units. The reverse direction is UTN-to-language: expose those units as learnable expressions, examples, generation operators and calling interfaces. Subsequent use produces evidence and residuals that can trigger another revision.

Neither direction guarantees improvement. Redundant types, ambiguous aliases, invalid mappings and excessive maintenance costs may produce a negative Language Extension Intelligence Dividend (LEID). Co-evolution is successful only when improvements survive independent validation and their lifecycle costs are justified.

## 4. Identity, type and organizational membership

A canonical revision key follows SPEC-005: `(namespace, name, version)`. Type is a separately checked semantic contract. An alias is a retrieval hint, not an identity assertion. A plane membership is an organizational relationship, not a new canonical object.

For example, a signed-difference method may belong to temporal comparison, arithmetic operations, diagnostic methods and verified evidence indexes simultaneously. Its identity need not change when a new index is added. A change to its operational contract, however, requires a new immutable revision and explicit compatibility assessment.

Universal does not mean uniform. Domain owners may maintain different vocabularies, types and governance policies. Interoperability is established through scoped mappings and verified contracts rather than imposed through spelling or a single universal taxonomy.

## 5. Multi-plane organizational intelligence

![UTN-based growing intelligence lexicon](../figures/Fig-008-UTN-Based-Growing-Intelligence-Lexicon.png)

A plane is an organizational view with its own retrieval and relationship semantics. It need not correspond to a separate database or physical computational architecture.

| Plane | Organizing question | Example |
|---|---|---|
| Semantic | What does this unit mean? | Temporal comparison |
| Operational | What can it execute? | Signed difference |
| Method | How can it be discovered or generated? | Baseline selection |
| Perspective | Whose objective does it serve? | Retention-risk investigation |
| Evidence | What supports its use? | Independent regression tests |
| Evolution | How has it changed? | Candidate or superseded revision |

The native computational plane remains responsible for actual operations and effects. Organizational planes provide candidate discovery, constraints and evidence references. Their coupling occurs through resolution, contract checking, execution dispatch and response aggregation. Index membership alone must never authorize execution.

## 6. Calling, echoing and grouping across planes

The Mountain-Echo Search research direction suggests a useful organizational analogy. Instead of traversing one taxonomy exhaustively, a request may call several relevant planes. Each plane echoes candidate revision keys with local evidence. The resolver groups responses by canonical identity, retaining their distinct provenance.

A semantic echo can identify a relevant concept while an operational echo identifies executable methods. An evidence echo can distinguish tested from provisional candidates. Their intersection can narrow a search, but an absent echo is not necessarily negative evidence: an index may be incomplete or stale.

A practical resolver should distinguish confirmed membership, confirmed incompatibility and unknown membership. It may use weighted evidence to prioritize candidates, but hard applicability constraints cannot be averaged away. Search policies should compare the cost of calling individual planes, combined calls and native probing. No universal efficiency advantage is assumed.

## 7. From a language expression to an intelligence unit

A proposed workflow begins with the expression `temporal divergence` or `时间差异`. The resolver retrieves aliases, checks domain and intended operation, and returns a candidate set. A candidate is pinned only after its identity and contract are established. Native execution follows conformance checking.

An illustrative lexicon projection is:

```yaml
identity:
  namespace: lmsi.lab
  name: Method.SignedDifference
  version: 1.0.0
  type: NumericComparisonMethod
aliases: [temporal divergence, 时间差异]
planes:
  semantic: [temporal-comparison]
  operational: [signed-difference]
  method: [baseline-comparison]
  evidence: [synthetic-tested]
contract:
  inputs: [baseline, recent]
  constraints: [same-unit, finite-values, comparable-observations]
  output: recent-minus-baseline
```

This is an abbreviated illustrative projection, not a complete SPEC-001 LIU or a new normative grammar. A full record must also expose applicability, provenance, native interfaces, validation and residuals.

## 8. Cross-domain mappings and granularity relay

A retail revenue difference and a vibration difference may share the signed-difference operation while differing in units, aggregation, sampling and decision meaning. Their relationship is exact only for the scoped arithmetic operation under the stated preconditions. It is not an equivalence of business risk and mechanical risk.

A coarse method type can be refined into several more specific types when residuals justify the distinction. Conversely, multiple narrow methods may reveal a reusable parent contract. Both operations require explicit evidence. LLM-assisted type proposals can accelerate discovery, but a plausible hierarchy is not proof of substitutability.

Approximate mappings should remain directional, scoped and non-transitive by default. Granularity changes should preserve a link to the source evidence and identify information lost or introduced by the transformation.

## 9. Evidence-governed co-evolution loop

1. Inherit a pinned language and lexicon snapshot.
2. Localize a failed recovery, ambiguous name or incompatible method call.
3. Propose competing alias, type, mapping, method or interface deltas.
4. Organize candidates on relevant planes without overwriting accepted revisions.
5. Execute only candidates satisfying native conformance gates.
6. Verify using independent oracles, counterexamples and regression tests.
7. Publish accepted revisions and retain rejected or unresolved alternatives.
8. Relay definitions, examples, calling paths, evidence and explicit leftovers.

This is aligned with [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md). A metadata-only index update may leave the canonical revision unchanged; a semantic contract change must not. A failed candidate remains a potential method-learning resource rather than disappearing from history.

## 10. Bottom-up executable demonstration

The following standard-library Python program demonstrates multi-plane retrieval, canonical deduplication, ambiguity, hard conformance gates, scoped arithmetic reuse and immutable revision publication. It is a deliberately small deterministic registry, not a full UTN implementation or an LLM experiment.

```python
from dataclasses import dataclass
from itertools import product
from fractions import Fraction

@dataclass(frozen=True)
class Unit:
    key: tuple
    aliases: frozenset
    planes: frozenset
    operation: str

registry = {}

def publish(unit):
    if unit.key in registry and registry[unit.key] != unit:
        raise ValueError('revision conflict')
    registry[unit.key] = unit

k1 = ('lab', 'Method.SignedDifference', '1.0.0')
k2 = ('lab', 'Method.RelativeChange', '1.0.0')
publish(Unit(k1, frozenset(['divergence', '时间差异']),
             frozenset(['semantic', 'operational', 'evidence']), 'delta'))
publish(Unit(k2, frozenset(['divergence']),
             frozenset(['semantic', 'operational']), 'ratio'))

def echoes(alias, planes):
    return {p: {k for k, u in registry.items()
                if alias in u.aliases and p in u.planes} for p in planes}

def candidates(alias, planes, operation=None):
    e = echoes(alias, planes)
    keys = set().union(*e.values()) if e else set()
    return {k for k in keys if operation is None or
            registry[k].operation == operation}

assert candidates('divergence', ['semantic', 'operational']) == {k1, k2}
assert candidates('divergence', ['semantic', 'operational'], 'delta') == {k1}
assert candidates('时间差异', ['semantic', 'evidence']) == {k1}
assert candidates('unknown', ['semantic']) == set()

def call(key, baseline, recent, unit_a, unit_b, comparable):
    if key not in registry:
        return ('UNAVAILABLE', None)
    if not comparable or unit_a != unit_b or baseline is None or recent is None:
        return ('UNKNOWN', None)
    a, b = Fraction(baseline), Fraction(recent)
    if registry[key].operation == 'delta':
        return ('OK', b-a)
    if a <= 0:
        return ('UNKNOWN', None)
    return ('OK', (b-a)/a)

assert call(k1, 100, 80, 'USD', 'USD', True) == ('OK', -20)
assert call(k1, 3, 4, 'mm/s', 'mm/s', True) == ('OK', 1)
assert call(k1, 3, 4, 'USD', 'mm/s', True)[0] == 'UNKNOWN'
assert call(k2, 0, 4, 'USD', 'USD', True)[0] == 'UNKNOWN'

# Independent finite-domain oracle for signed difference.
checks = 0
for a, b, same, comparable in product([None, -1, 0, 1],
                                      [None, -1, 0, 1], [False, True], [False, True]):
    expected = ('UNKNOWN', None)
    if same and comparable and a is not None and b is not None:
        expected = ('OK', sum([b, -a]))
    assert call(k1, a, b, 'u', 'u' if same else 'v', comparable) == expected
    checks += 1

# Publish a distinct revision with an additional alias and plane membership.
# This illustrative publication does not establish a semantic improvement.
k3 = ('lab', 'Method.SignedDifference', '1.1.0')
old = registry[k1]
publish(Unit(k3, old.aliases | {'signed delta'}, old.planes | {'method'}, 'delta'))
assert registry[k1] == old
assert candidates('signed delta', ['method']) == {k3}
assert candidates('divergence', ['semantic'], 'delta') == {k1, k3}
try:
    publish(Unit(k1, old.aliases, old.planes, 'ratio'))
except ValueError:
    pass
else:
    raise AssertionError('conflicting revision accepted')
assert call(k1, 100, 80, 'USD', 'USD', True) == call(k3, 100, 80, 'USD', 'USD', True)
print(f'{checks} finite-domain checks passed; retrieval and revision assertions passed')
```

The example intentionally returns both revisions for unpinned discovery. It does not silently select the newest revision. The additional alias could instead be governed as separately versioned index metadata under SPEC-005; publishing a new unit revision here illustrates immutable snapshot behavior, not a requirement to revise semantic identity for every index change.

## 11. Experimental interpretation

The finite domain contains 64 combinations of baseline, recent value, unit compatibility and comparability. The independent oracle checks the signed-difference result or explicit UNKNOWN status. The other assertions check retrieval, ambiguity, scoped reuse and conflict rejection.

This demonstrates implementability of a small organizational contract. It does not demonstrate that multi-plane retrieval outperforms a flat index, that an LLM can discover the types autonomously, or that the proposed language improves model learning. Those claims require separate experiments. The example also omits distributed synchronization, content digests, trust policies, nonfinite numeric inputs and full dependency checking.

## 12. Measuring the language extension intelligence dividend

Evaluate retrieval recall, ambiguity rate, correct pinned resolution, unsafe-call rate, operational conformance, held-out transfer success and residual discovery. Report each metric separately; a high retrieval score must not hide an invalid execution.

Track lifecycle cost: definition, indexing, model context, retrieval, disambiguation, execution, verification and maintenance. Compare the cumulative cost of repeated full descriptions against reusable references with all setup costs included. The relevant denominator may be tokens, elapsed time, monetary cost or a resource vector. Do not combine unlike units without a declared conversion policy.

Multi-plane organization is beneficial only when its additional indexing and reconciliation costs are outweighed by verified task benefits. This connects the extension to [EXT-003](EXT-003-Structural-Intelligence-Density-and-Language-Scaling.md).

## 13. Controlled comparison design

Use the same base model, task distribution, native tools and evaluation budget where feasible. Record model version, prompts, registry snapshots and actual resource use. Hold out domain schemas, alias variants and method combinations.

| Arm | Intervention |
|---|---|
| A | Ordinary natural-language descriptions |
| B | Information-matched detailed natural language |
| C | Structured LIUs without a shared resolver |
| D | LIUs with a flat UTN index |
| E | LIUs with multi-plane UTN retrieval |
| F | E plus evidence-governed language and method evolution |

Compare B with C for representation effects, C with D for addressability, D with E for organization, and E with F for cumulative evolution. Use identical information and native capabilities for the relevant pair where possible. If F receives new evidence, provide that evidence to a matched non-evolving baseline as well. Measure learning-resource effects separately from runtime tool assistance. Repeat across seeds and report uncertainty, failures and negative dividends.

## 14. Testable hypotheses and falsification

**H-UTL1 — Addressability dividend.** Reusable UTN references improve correct method resolution or reduce lifecycle cost relative to information-matched descriptions. Reject or narrow the hypothesis if gains disappear after setup and maintenance costs are included.

**H-UTL2 — Multi-plane dividend.** Task-conditioned multi-plane retrieval improves candidate recall or disambiguation at comparable cost relative to a flat index. Reject or narrow it if gains are attributable solely to additional information or if stale indexes increase unsafe calls.

**H-UTL3 — Co-evolution dividend.** Evidence-governed revisions improve held-out recovery and transfer over successive rounds without unacceptable regression. Reject or narrow it if improvements are confined to training counterexamples, if old capabilities regress, or if lifecycle costs exceed the benefits.

Pre-register task-specific success thresholds and critical gates before collecting results. These hypotheses are proposed, not established empirical findings.

## 15. Open residuals and research relay

Important open questions include how to discover types without excessive fragmentation; how to represent competing classifications; how to choose which planes to call under a budget; how to reconcile stale or contradictory evidence; and how to distinguish genuine semantic evolution from mere alias proliferation.

Related research includes ontologies, knowledge graphs, faceted classification, symbol tables, semantic registries, package versioning and tool discovery. A systematic comparison is needed before asserting novelty. The proposed contribution is the integration of these organizational concerns with language-mediated intelligence recovery, native conformance and recursive method learning.

Relay packages should include the original problem, pinned definitions, plane memberships, candidate mappings, rejected alternatives, independent tests, cost records and unresolved residuals. Preserve the cognitive path that led from the original expression to the revised intelligence unit.

## 16. MVP roadmap and integration

Start with the local registry in [EX-006](../examples/EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md). Add a flat-index baseline, then multi-plane retrieval over the perspective methods of [EX-004](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md). Introduce held-out domains and independent conformance tests before attempting LLM-assisted type discovery. Finally connect accepted revisions to the co-evolution loop of [EX-008](../examples/EX-008-Language-Intelligence-Co-Evolution-Lab.md).

The MVP should remain local and reproducible. Distributed registries, autonomous proposal agents and model training are later research directions, not prerequisites. Retain an OTHERS channel for concepts that cannot yet be classified. Avoid making the registry a gate that prevents novel intelligence from being expressed in natural language.

## 17. Conclusion

UTN can potentially do more than organize existing intelligence: by organizing the language through which intelligence is learned, discovered and called, it may participate in intelligence growth itself. Artificial intelligence languages in turn provide UTN with new types, mappings, methods and organizational resources.

The three complementary values of a validated SI method are native computation, language-mediated learning and UTN-based relay. Multi-plane organization connects these values without requiring all domains to share a single grammar or taxonomy. Its value must be established through conformance, independent evidence and lifecycle cost comparison.

> Grow the language. Organize the intelligence. Verify the calling. Relay the residual.
