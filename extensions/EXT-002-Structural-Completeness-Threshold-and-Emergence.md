# EXT-002 — Structural Completeness Threshold and Emergence

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research date:** 2026-11-29  
**License:** Apache-2.0  
**Status:** Open hypothesis; deterministic demonstration, not empirical evidence of LLM emergence

> A capability may become visible when its constituent intelligence structures become jointly usable. Language Scaling may help complete those structures without requiring a new computational carrier.

## Abstract

This extension proposes the Structural Completeness Threshold Hypothesis (SCTH): some intelligence functions become operationally available only when a sufficient configuration of constituent structures and interfaces satisfies a task-specific conformance contract. Gradual improvements in individual components may therefore produce nonlinear changes in end-to-end capability. This mechanism must be distinguished from discontinuities introduced by evaluation metrics, changes in prompting, and genuinely novel intelligence generation. We develop a task-conditioned formalization, a deterministic SQL perspective example, an executable finite verification experiment, and a controlled protocol for investigating whether Language Scaling can improve structural completeness in fixed LLMs. The proposal connects intelligence recovery, method learning, UTN-addressable language resources, native computation, and residual-driven evolution without asserting that all observed emergence has a common cause.

**Keywords:** structural completeness, emergence, Language Scaling, intelligence recovery, method learning, conformance, residual localization, UTN, LEID.

## 1. Reader cognitive transition: from sudden performance to gradual construction

A learner may understand a baseline, a percentage, a comparison operator, and a database query separately, yet fail to produce a reliable business analysis. Once the learner connects these elements, selects a meaningful comparison, handles missing observations, and validates the result, the analysis becomes usable. The improvement can look sudden to an observer who measures only successful completion.

The underlying acquisition need not be sudden. Individual capabilities may have developed gradually. The missing ingredient might be a connection, a selection rule, a boundary condition, or a verification method rather than another isolated fact.

This motivates a change in the research question: instead of asking only when an intelligence capability appears, ask which structures were available beforehand, which dependencies were missing, and what changed when the complete function became usable.

## 2. Hypothesis and scope

**SCTH:** For some task families, operational capability depends on the joint availability and compatibility of a sufficient set of intelligence components. As those components mature or become connected, the probability of satisfying the complete task contract may increase nonlinearly.

The hypothesis is existential and task-conditioned. It does not claim that every task has a sharp threshold, that every component is necessary, or that LLMs possess explicit internal modules corresponding to our analytical decomposition. A decomposition of an output contract is not a mechanistic interpretation of a neural network.

Three distinct propositions are investigated:

- **H-SCT1 (joint sufficiency):** component and interface readiness predicts end-to-end conformance better than isolated component scores alone on selected compositional tasks.
- **H-SCT2 (targeted completion):** supplying a localized missing structure through a language extension improves held-out task conformance more than information- and budget-matched non-targeted assistance.
- **H-SCT3 (method completion):** supplying a method for generating and verifying the missing structure improves transfer to new tasks beyond supplying completed examples alone.

These propositions can fail independently. A successful deterministic example establishes logical possibility, not empirical support for any proposition about learned models.

## 3. A task-conditioned structural model

Let a task contract T specify its objective, input domain, required outputs, constraints, and verification procedure. Let G = (V, E) be a proposed dependency graph of intelligence components and interfaces. Components may include object recognition, metric definitions, baseline selection, evidence interpretation, operators, method branches, and verification procedures.

For a candidate sufficient configuration S, define readiness values r_i in [0,1] and interface compatibility values c_e in [0,1]. A conservative readiness proxy is:

```
R(S) = min({r_i : i in S} union {c_e : e required by S})
R(T) = max({R(S) : S is an admissible sufficient configuration for T})
```

The minimum describes a bottleneck in a conjunctive configuration; the maximum permits alternative methods. These are proposed analytical proxies, not a universal intelligence measure. The actual task outcome must be checked against an independent contract. Readiness values require calibration and should not be inferred merely from fluent explanations.

A hard gate can be appropriate for a mandatory constraint, while soft utility can represent optional improvements. A weighted average must not compensate for violation of a mandatory safety, semantic, or operational condition.

## 4. Completeness is relative to a subject and a task

A world model adequate for predicting whether a cart reaches a target need not explain the molecular structure of its wheels. A regional revenue perspective adequate for identifying a decline need not establish the causal effect of a marketing intervention.

Completeness therefore means sufficient for a declared objective and domain, not complete knowledge of an object or the world. The subject, purpose, granularity, available evidence, resource budget, and tolerated residuals determine the contract.

A change in objective may invalidate an otherwise mature configuration. This is not necessarily a loss of intelligence; it may be a change in the required intelligence space. The system should preserve the original applicability boundary and record the new residual rather than silently broaden the claim.

## 5. Component maturity versus interface maturity

A system can know how to compute a signed difference and how to select a time window but still compare incompatible periods. It can generate valid SQL yet interpret a missing row as a measured zero. These failures occur at interfaces between individually plausible operations.

A useful structural audit distinguishes component absence, component error, binding error, ordering error, incompatible units, missing evidence, invalid applicability, and missing verification. Interface maturity deserves independent measurement.

In a Calling Path, the output of one method must satisfy the input contract of the next. A path with correct nodes and incorrect bindings is not a correct method. This distinction connects SCTH to method learning and to UTN-based method resolution in [EX-006](../examples/EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md).

## 6. Emergence, recovery, and generation

Four mechanisms may yield superficially similar improvements:

| Mechanism | Interpretation | Evidence needed |
|---|---|---|
| Recovery | Previously learned intelligence becomes accessible | Controlled elicitation and transfer |
| Structural completion | Existing components become jointly usable | Component and interface interventions |
| Generation | A new useful method or structure is constructed | Novelty checks and independent validation |
| Measurement threshold | A scoring rule converts gradual improvement into a jump | Alternative metrics on identical outputs |

These mechanisms can coexist. A model may recover a method, repair an interface, and generate a new candidate in one episode. A benchmark score alone cannot identify their relative contributions.

The distinction extends [LMSI-004](../papers/LMSI-004-Intelligence-Recovery-Reconstruction-and-Spillover.md). In particular, newly observed capability should not automatically be attributed to intelligence spillover or to a new internal computational mechanism.

## 7. Why nonlinear behavior is possible without a discontinuity in learning

Consider a task requiring k independent successful components, each with probability p. Under this deliberately simplified assumption, end-to-end success is p^k. With k = 6, increasing p from 0.5 to 0.9 increases joint success from 1.5625% to 53.1441%. The function is continuous; a large relative improvement is not proof of a mathematical phase transition.

Dependencies, correlated failures, alternative paths, and feedback can change this relationship substantially. The independence assumption is a teaching device, not an empirical model of LLM errors.

A binary benchmark that awards success only when every condition passes can further amplify the visual impression of sudden emergence. Consequently, component-level scores, continuous errors, joint conformance, and the evaluation rule should all be reported.

## 8. Bottom-up example: SQL perspective completeness

Extend the regional comparison example in [EX-003](../examples/EX-003-SQL-Perspective-Representation-Lab.md). A subject wants to identify regions with a genuine decline between comparable observation periods. The required intelligence includes:

| ID | Component | Required contract |
|---|---|---|
| M | Metric | Revenue in the same currency and scope |
| B | Baseline | Explicit comparable reference period |
| C | Coverage | Distinguish missing observations from zero |
| O | Operator | Signed difference, current minus baseline |
| D | Decision | Negative difference denotes decline |
| V | Verification | Independently check output and unknown handling |

A numerical answer can be correct while the task contract fails. For example, replacing missing revenue with zero may happen to yield the correct answer on complete records but produce false declines on incomplete records.

A minimal sufficient configuration for this particular teaching contract requires all six components. Real implementations may use different sufficient configurations, such as a verified relational expression that combines several roles.

## 9. Executable finite demonstration

The following standard-library Python program enumerates every availability configuration for six declared components. It contrasts partial credit with a hard conformance gate, demonstrates alternative sufficient configurations, and checks a small independent numerical oracle. The availability flags are stipulated, not inferred from a trained model. The demonstration does not implement SQL or an LLM.

```python
from itertools import product
from fractions import Fraction

names = ('M', 'B', 'C', 'O', 'D', 'V')
configs = list(product((0, 1), repeat=len(names)))

def complete(bits):
    return all(bits)

def oracle(bits):
    available = {n for n, b in zip(names, bits) if b}
    return set(names) <= available

assert len(configs) == 64
assert all(complete(b) == oracle(b) for b in configs)
assert sum(complete(b) for b in configs) == 1

# A deliberately ordered completion path.
for k in range(7):
    bits = (1,) * k + (0,) * (6-k)
    print(k, Fraction(sum(bits), 6), int(complete(bits)))

# Alternative paths: a verified native method can replace O and D.
# Its verification obligation V remains mandatory.
for bits in product((0, 1), repeat=7):
    m, b, c, o, d, v, native = bits
    actual = bool(m and b and c and v and ((o and d) or native))
    available = {n for n, x in zip(names + ('N',), bits) if x}
    expected = any(s <= available for s in (
        set('MBCODV'), set('MBCVN')))
    assert actual == expected

# Explicit unknown is distinct from a measured zero.
def classify(baseline, current):
    if baseline is None or current is None:
        return 'UNKNOWN'
    return 'DECLINE' if current - baseline < 0 else 'NO_DECLINE'

values = (None, 0, 10, 20)
for b, c in product(values, repeat=2):
    expected = ('UNKNOWN' if None in (b, c) else
                'NO_DECLINE' if c >= b else 'DECLINE')
    assert classify(b, c) == expected
assert classify(10, None) == 'UNKNOWN'
assert classify(10, 0) == 'DECLINE'
print('PASS: 64 configurations, 128 alternative paths, 16 records')
```

## 10. Interpretation of the finite results

The ordered completion path produces partial credit of 0, 1/6, 2/6, 3/6, 4/6, 5/6, and 1, while the binary gate remains zero until the final component is available. The same underlying sequence therefore appears gradual under one metric and abrupt under another.

Only one of the 64 configurations satisfies the stipulated six-component conjunctive contract. The 128 alternative-path configurations demonstrate that completeness need not mean a unique set of components. The 16 numerical cases illustrate a concrete coverage residual that can survive superficially correct arithmetic.

These checks verify consistency of the toy contracts and implementations. The apparent threshold is built into the declared gate; it is not a discovered threshold in an LLM. The independent checks are alternative formulations of the same finite contracts, not independent empirical replication.

## 11. Language Scaling as a targeted intervention

A language extension can make a missing component or interface explicit. For example:

```yaml
Name: Perspective.Revenue.Decline
Type: PerspectiveDefinition
Metric: Revenue
Baseline: ComparablePriorPeriod
Coverage: PreserveUnknown
Operator: SignedDifference
Decision: NegativeDelta
Verification: IndependentComparison
```

This illustrative representation is not a complete SPEC-003 instance. Its purpose is to expose dependencies that ordinary language may leave implicit. The corresponding natural-language control must contain the same information if the experiment aims to isolate the effect of representation.

A richer language can also express a method for finding missing components: inspect the contract, enumerate dependencies, test each interface, identify the smallest failing case, propose a Delta, and rerun regression tests. This is the transition from intelligence representation to intelligence generation language.

The potential dividend is not guaranteed. Additional syntax can increase cognitive and token costs, introduce new ambiguity, or encourage rigid templates. Measure net benefit rather than assuming that explicit structure is always superior.

## 12. UTN, method learning, and alternative configurations

UTN can organize component identities, type constraints, compatible interfaces, and alternative method implementations. A resolver may return multiple candidate configurations rather than forcing a single hierarchy. Each candidate must retain its version, provenance, applicability, and unresolved residuals.

Method learning can then operate at two levels: learning a successful configuration and learning how to construct or repair configurations. A successful repair is a candidate language resource for future tasks, not an automatic universal rule.

A Collective Relay package should include the original failing case, the localized residual, the proposed Delta, rejected alternatives, verification results, and the applicability boundary. This preserves the cognitive path as well as the final structure.

## 13. Controlled LLM experiment

Use a fixed checkpoint, inference configuration, task split, and comparable resource budgets. Construct compositional tasks with independently testable components and interfaces. Include held-out schemas, altered baselines, missing observations, and alternative valid methods.

| Arm | Intervention |
|---|---|
| A | Ordinary task prompt |
| B | Information-matched detailed natural language |
| C | Structured representation of the same information |
| D | Structured representation plus generation method |
| E | D plus UTN resolution and native verification |
| F | E plus verified residual-driven updates |

B versus C estimates a representation effect; C versus D adds method information and must not be described as a pure formatting comparison. E and F change the system and available resources. Report their gains separately from fixed-carrier gains. Include a method-information-matched prose control for D and a non-targeted assistance control for H-SCT2.

Randomize task order, use repeated seeds where available, freeze evaluation rules before testing, and isolate held-out cases from language-resource development. Record actual tokens, latency, tool calls, and human intervention. No arm has been executed in this extension.

## 14. Measurement and falsification

Report component accuracy, interface accuracy, complete-task conformance, continuous numerical error, unknown-handling accuracy, transfer performance, and cost. Plot both partial and exact-match scores across intervention strengths or checkpoints. Where possible, estimate uncertainty using paired resampling over independent task instances.

Compare the structural model against simple baselines: mean component accuracy, smooth logistic prediction, and a model using task difficulty alone. Evaluate predictions on held-out tasks. Do not select a threshold retrospectively and then treat it as confirmed.

H-SCT1 is weakened if dependency-aware predictors do not improve held-out prediction. H-SCT2 is weakened if targeted completion does not outperform matched assistance. H-SCT3 is weakened if method language does not improve transfer over matched completed examples. If apparent emergence disappears under continuous scoring, a measurement explanation may suffice for that observation.

## 15. Residuals and competing explanations

Open residuals include how to infer a useful decomposition without circular reasoning; how to calibrate readiness; how to handle correlated failures and hidden alternative paths; how to distinguish recovery from new learning; and whether a structural language intervention remains beneficial under strict token budgets.

An output-level decomposition may be useful for engineering even when it does not correspond to neural circuitry. Mechanistic claims require additional evidence, such as appropriately controlled internal interventions. The hypothesis should not be used to infer consciousness, general intelligence, or a universal scaling law from benchmark discontinuities.

Related research directions include compositional generalization, skill acquisition, emergent abilities, measurement sensitivity, program synthesis, and modular reasoning. A systematic literature review and priority assessment remain open; this extension makes no claim to establish novelty over those fields.

## 16. MVP and relay roadmap

1. Reproduce the finite demonstration and extend it with interface compatibility flags.
2. Construct a small SQL benchmark with explicit component contracts and held-out schemas.
3. Compare information-matched prose and structured language under a fixed model.
4. Introduce generation methods and evaluate transfer independently of representation effects.
5. Add native verification and log each localized residual and rejected Delta.
6. Publish prompts, schemas, outputs, evaluation code, cost records, and negative results for independent Relay.

Related repository entry points: [EXT-001](EXT-001-Single-Carrier-Intelligence-Capacity-Hypothesis.md), [EX-002](../examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md), [EX-004](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md), and [EX-008](../examples/EX-008-Language-Intelligence-Co-Evolution-Lab.md). The planned research registry should record H-SCT1 through H-SCT3 as open hypotheses, with the finite demonstration classified separately from controlled LLM evidence.

## 17. Conclusion

Structural completeness offers a testable way to ask why an intelligence function becomes usable at a particular point. It shifts attention from isolated capability scores toward dependencies, interfaces, alternative methods, and independently verified task contracts. It also provides a concrete target for Language Scaling: expose missing structures, express methods for completing them, and preserve verified improvements as resources for subsequent learning.

The strategic opportunity is to improve not only the learner but also the intelligence-bearing language and the organization through which its components become jointly operational. Whether this explains particular LLM emergence phenomena remains an empirical question.

> Scale the language, complete the structure, verify the capability, and relay the method.
