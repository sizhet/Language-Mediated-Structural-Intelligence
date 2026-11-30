# EXT-003 — Structural Intelligence Density and Language Scaling

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research date:** 2026-11-29  
**License:** Apache-2.0  
**Status:** Research proposal; synthetic accounting demonstration; LLM validation pending

> Do not only scale the learner. Scale the language it learns — and measure the intelligence that becomes reliably accessible.

## Abstract

Language Scaling treats the language learned by an intelligence system as an engineering variable. This extension introduces a task-conditioned operationalization of Structural Intelligence Density (SID): independently validated structural content recovered per unit of expression cost. We distinguish nominal content, recovered content, executable capability, and reusable method intelligence. We develop a cost ledger that includes definitions, retrieval, resolution, verification, and maintenance; a finite SQL perspective example; and an experimental protocol separating representation effects from additional information and external computation. SID is connected to the Language Extension Intelligence Dividend (LEID), Universal Type and Name (UTN), structural completeness, and method learning. The proposed measures are benchmark-dependent, not an established scaling law or a universal measure of intelligence.

**Keywords:** Language Scaling, SID, LEID, UTN, intelligence language, method learning, semantic compression, structural conformance.

## 1. Reader cognitive transition: from more words to more accessible intelligence

Consider a researcher repeatedly explaining how to compare an object's current metric against its historical baseline, preserve missing observations, and evaluate whether a decline exceeds a decision threshold. Eventually a shared name can refer to this entire procedure. A shorter message may then recover a richer structure than an earlier, longer message.

The gain is conditional: the receiver must know the definition, recover the correct version, bind its arguments, and respect its limitations. An unfamiliar abbreviation may reduce character count while increasing misunderstanding. Conversely, a longer explicit expression may improve operational fidelity enough to justify its cost.

This is the transition from compression of text to engineering of accessible intelligence. The bilingual SI research experience in [EX-001](../examples/EX-001-Bilingual-SI-Research-as-Language-Extension.md) motivates this question but does not establish a measured LLM advantage.

## 2. Hypotheses and scope

- **H-SID1 (representation):** information-matched structural language improves validated structural recovery per token on selected tasks relative to detailed natural language.
- **H-SID2 (reuse):** a versioned lexicon yields a positive amortized expression dividend when repeated calls recover equivalent structures with no loss of critical conformance.
- **H-SID3 (generation):** representing perspective-generation methods improves validated held-out perspective discovery per total resource cost relative to representing examples alone.

All three can fail independently. No claim is made that a language with higher density is intrinsically superior, that intelligence is conserved like physical mass, or that SID increases monotonically with language complexity.

## 3. Four levels of density

| Level | Numerator | Principal question |
|---|---|---|
| Nominal | Declared structural units | What does the expression claim to contain? |
| Recovered | Independently matched units | What did the receiver actually reconstruct? |
| Operational | Validated executable units | What can be correctly applied? |
| Generative | Validated reusable methods and held-out outputs | What new structures can be produced? |

Report these separately. A method declaration is not an executed method; a correct execution on one example is not a transferable method. A short name can have high nominal density and zero operational density if its definition is unavailable.

## 4. Operational definition

For a task t, predeclare a reference set U(t) of structural obligations, weights w_i > 0, and independent tests v_i in {0,1}. Define recovered content V(t) = sum_i w_i v_i. Let E(t) be the number of input and output tokens attributable to the representation, including allocated definition and retrieval tokens under a documented accounting convention.

```
SID_recovered(t) = V(t) / E(t),  E(t) > 0
Coverage(t) = V(t) / sum_i w_i
Gate(t) = all critical obligations pass
```

Operational density uses a separate executable test set and reports Gate explicitly. An operational result that fails a critical gate must not be accepted on the strength of its aggregate density. Unknown obligations are not counted as validated; report them separately from known failures. A correct abstention can satisfy an abstention obligation, but must not count as a successful numerical prediction.

For a workload, report sum(V)/sum(E) and the distribution of per-task coverage and density. Fix the obligation taxonomy before comparing arms; avoid double-counting nested units and aliases. Weights are task-specific evaluation choices, not intrinsic quantities of intelligence. Report unweighted and sensitivity analyses alongside weighted results.

## 5. Expression cost versus lifecycle cost

The expression denominator is useful but incomplete. Maintain a separate ledger:

| Cost category | Examples |
|---|---|
| Acquisition | Definitions, demonstrations, training or onboarding |
| Expression | Prompt and output tokens, retrieved context |
| Resolution | Registry lookup, disambiguation, version checks |
| Execution | Native SQL, simulation, tool calls |
| Verification | Independent oracle, regression, review |
| Evolution | Updating definitions, migration, maintenance |

Use actual tokenizer counts for the specified model; character and whitespace counts are not substitutes. Track latency, compute, money and human time in their own units. Combine them only using predeclared conversion weights and report sensitivity. Cached definitions still incur acquisition and storage costs; charge them once per actual reuse scope, not once per arbitrary benchmark sample. Avoid charging the same retrieved tokens twice.

## 6. A minimal SQL perspective contract

A regional revenue decline perspective requires eight obligations: subject, objective, object grain, metric, baseline, signed delta, missingness policy, and decision predicate. For this illustration assign each weight one and treat baseline, missingness and predicate as critical.

An information-matched natural-language representation is:

> For the business manager seeking regional revenue declines, aggregate revenue by region for the current and prior month. Subtract prior revenue from current revenue. If either observation is missing, return UNKNOWN rather than zero. Flag a decline exactly when the signed difference is negative.

A structured representation of the same contract is:

```yaml
subject: BusinessManager
objective: DiscoverRevenueDecline
object_grain: Region
metric: SumRevenue
baseline: PriorMonth
operation: CurrentMonth - PriorMonth
missingness: UNKNOWN_IF_EITHER_MISSING
predicate: delta < 0
```

This is an illustrative PRL projection, not a complete SPEC-003 record. The period, currency, aggregation and coverage contracts must be bound before native execution. Neither representation supplies observations or proves a cause of decline. A UTN name such as `Perspective.Revenue.RegionalDecline@1` could address the same definition, provided the resolver returns the pinned version and the caller supplies the required context.

## 7. Reuse and amortization

Let a fully expanded expression cost b units per call. A lexicon-based expression costs a units per call plus one-time setup s. With n calls, the costs are nb and s + na. If b > a, the lexicon saves expression cost only when n > s/(b-a). If b <= a, positive setup cannot be recovered through expression savings alone.

The comparison assumes equal recovered content and critical conformance. If these differ, compare coverage, accepted outputs and total costs jointly. Retrieval or maintenance may shift the crossover or eliminate it. A frequently changing definition may be cheaper to express directly than to maintain as a registry entry.

## 8. Executable accounting demonstration

The following Python 3 standard-library example uses **synthetic cost units**, not measured tokenizer counts. The masks are stipulated recovery outcomes, not outputs from an LLM. It demonstrates the accounting and acceptance rules, including a high-density but nonconforming candidate.

```python
from fractions import Fraction
from itertools import product

WEIGHTS = (1,) * 8
CRITICAL = (4, 6, 7)

def assess(mask, cost):
    if len(mask) != len(WEIGHTS) or cost <= 0:
        raise ValueError('invalid evaluation')
    if any(v not in (0, 1) for v in mask):
        raise ValueError('invalid obligation status')
    recovered = sum(w*v for w, v in zip(WEIGHTS, mask))
    gate = all(mask[i] for i in CRITICAL)
    return Fraction(recovered, cost), recovered, gate

full = (1,) * 8
bad = (1, 1, 1, 1, 1, 1, 0, 1)
assert assess(full, 80) == (Fraction(1, 10), 8, True)
assert assess(full, 50) == (Fraction(4, 25), 8, True)
assert assess(bad, 20) == (Fraction(7, 20), 7, False)

# Independent set-based oracle for every possible recovery mask.
checks = 0
for mask in product((0, 1), repeat=8):
    observed = {i for i, v in enumerate(mask) if v}
    density, count, gate = assess(mask, 40)
    assert count == len(observed)
    assert density == Fraction(len(observed), 40)
    assert gate == set(CRITICAL).issubset(observed)
    checks += 1

# Synthetic reuse ledger: expanded=80, call=20, setup=180.
for n in range(1, 101):
    direct = 80*n
    named = 180 + 20*n
    assert (named < direct) == (n > 3)
    assert (named == direct) == (n == 3)
print('Recovery masks:', checks)
print('Reuse cases:', 100)
print('First strictly cheaper reuse count:', 4)
```

| Representation | Assumed cost | Recovered obligations | SID | Critical gate |
|---|---:|---:|---:|---|
| Expanded | 80 | 8 | 0.10 | Pass |
| Structured | 50 | 8 | 0.16 | Pass |
| Incomplete compact | 20 | 7 | 0.35 | Fail |

The incomplete compact representation has the highest raw density but cannot be accepted. This is the central counterexample to maximizing SID alone. With the synthetic setup cost of 180, named reuse breaks even at three calls and becomes strictly cheaper at four. These are arithmetic consequences of chosen inputs, not empirical findings about natural language or UTN.

## 9. From structural density to method density

A perspective definition describes one selected view. A generation method can describe a family of views through changes in baseline, granularity, direction, metric, or evidence. Its value is not the number of syntactically possible combinations. Count distinct, applicable, independently validated outputs under a fixed generation budget and held-out task set.

For example, a revenue decline perspective can be transformed into product contribution analysis by changing grain. The same decomposition method may transfer to vibration frequency bands only if additivity, partition completeness and measurement comparability hold. See [EX-004](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md).

Report valid novelty, redundancy, transfer success, rejected branches and verification costs. A method that generates thousands of irrelevant candidates can have lower effective value than a method that generates three useful ones. Preserve the Calling Path and its selection criteria as a separate learning resource.

## 10. UTN and multi-plane organization

UTN provides a candidate infrastructure for organizing dense intelligence expressions. A canonical name resolves to a versioned LIU with semantics, structure, method, native interfaces, evidence and evolution history. The address is not the intelligence itself; the accessible definition and its validated use supply the content.

Keep domain-specific units and universal method types distinct. A signed difference can be shared across domains without making dollars and vibration interchangeable. Permit competing types, explicit OTHERS, and unresolved names. Measure resolution error, version drift, definition lookup cost and maintenance burden. See [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md).

A multi-plane system may separate linguistic organization from native execution and independent validation. Report any gain from the execution plane separately from the representation gain. Otherwise a language extension may receive credit for intelligence actually supplied by an external solver.

## 11. SID, completeness and LEID

SID measures validated content relative to expression cost. LEID measures changes in effective task intelligence under a specified intervention. A positive SID difference does not imply a positive LEID: dense expressions can increase resolution failures, obscure critical constraints, or reduce decision value.

The structural completeness hypothesis suggests that one missing interface can dominate end-to-end utility. Targeted language expansion may therefore decrease raw density while increasing task success. The preferred design is a Pareto improvement in conformance, task utility, expression cost and lifecycle cost, not maximization of one ratio.

See [LMSI-009](../papers/LMSI-009-Language-Extension-Intelligence-Dividend.md) and [EXT-002](EXT-002-Structural-Completeness-Threshold-and-Emergence.md).

## 12. Language Scaling as an engineering axis

Parameter scaling changes learner capacity; data scaling changes exposure; compute scaling changes available computation. Language Scaling changes the structure, operations, methods, generation and evolution semantics made available for learning. These axes interact and are not necessarily statistically independent.

A conceptual response surface is Q = F(model, data, compute, language, methods, validation). No power-law form or multiplicative gain is assumed. LLM NX denotes conceptual capability extensions, not measured multiples of intelligence. A fixed-model in-context experiment is the lowest-cost initial intervention; fine-tuning and continued pretraining are separate later interventions.

## 13. Controlled experiment design

| Arm | Intervention | Primary contrast |
|---|---|---|
| A | Ordinary natural language | Practical baseline |
| B | Detailed natural language | Additional information control |
| C | Information-matched PRL | Representation effect vs B |
| D | PRL plus generation methods | Method content effect vs C |
| E | Detailed natural language with the same methods | Method representation effect vs D |
| F | D plus UTN resolution and native validation | System extension effect vs D |

Use the same frozen model, decoding configuration, evidence, task distribution and tool access for B/C and D/E. F changes the system and must not be interpreted as a pure language effect. Run both equal-budget and equal-information comparisons; do not truncate critical definitions to force token equality. Record actual tokens and all tool calls. Randomize task order, use independent sessions, repeat stochastic runs, and blind evaluators to arm identity where possible. Hold out schemas, terminology variants and domain mappings; exclude benchmark answers from the lexicon.

## 14. Evaluation and falsification

Primary endpoints: critical conformance rate, recovered coverage, validated SID, accepted results per total cost, held-out method transfer and LEID vector. Secondary endpoints: resolution errors, latency, residual discovery, onboarding time and human review effort. Report paired differences and uncertainty intervals clustered by task; choose sample size from a pilot and preregister minimum meaningful effects.

H-SID1 is weakened if information-matched PRL offers no reliable improvement or loses critical conformance. H-SID2 is weakened if lifecycle costs exceed savings across the declared reuse horizon. H-SID3 is weakened if method-language gains disappear against an information-matched natural-language method baseline or fail on held-out domains. Negative findings are Relay resources, not cases to discard. Avoid tuning the obligation weights after observing results.

## 15. MVP validation roadmap

1. Freeze the eight-obligation contract and independent checker; verify missingness, sign, equality and grain boundaries.
2. Build matched natural-language and PRL corpora from EX-003; audit semantic equivalence before evaluation.
3. Measure token costs with the chosen tokenizer and run A/B/C with repeated held-out tasks.
4. Add generation methods from EX-004 and compare D/E on unseen schemas and domain mappings.
5. Add versioned UTN calls and native validation; measure amortized lifecycle costs separately.
6. Archive all failures, rejected candidates, definitions, model settings, scripts and results. Re-run earlier tests after every language Delta.

The first release needs no new model training or distributed registry. A small reproducible experiment is preferable to an unverified universal density score.

## 16. Open residuals and collective relay

Open questions include how to identify structural obligations without evaluator bias, measure genuinely novel intelligence when no complete reference exists, compare different granularities, allocate shared definition costs, and detect dense but misleading language. Another question is whether a learner can discover a better representation or a better density measure itself without overfitting to the evaluation contract.

Related research families include controlled natural languages, DSLs, ontology engineering, minimum description length, program synthesis and tool learning. Description length is an important comparison but is not equivalent to validated task intelligence. A systematic literature comparison and novelty assessment remain pending.

Relay packages should contain the task contract, representation pairs, lexicon versions, tokenizer and cost ledger, oracle, failed outputs, confidence and open residuals. Invite independent replication, including domains in which ordinary language outperforms structured language.

## 17. Conclusion and repository connections

Language Scaling is not simply making language shorter or more elaborate. Its objective is to improve the intelligence that a learner can recover, operate, verify, generate and evolve under explicit resource constraints. SID offers one measurable projection of that objective; LEID and critical conformance prevent the projection from becoming a misleading optimization target.

**Scale the language. Measure the recovered intelligence. Verify the capability. Relay the method.**

- [LMSI-011 — LLM NX and Intelligence-Oriented Language Scaling](../papers/LMSI-011-LLM-NX-and-Intelligence-Oriented-Language-Scaling.md)
- [SPEC-006 — Language Structure Round Trip and Conformance](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md)
- [EX-006 — UTN Intelligence Lexicon and Method Calling Lab](../examples/EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md)
- [EXT-001 — Single-Carrier Intelligence Capacity Hypothesis](EXT-001-Single-Carrier-Intelligence-Capacity-Hypothesis.md)
- Planned figure: `../figures/Fig-007-Language-Extension-Intelligence-Dividend.png`.
- Planned figure: `../figures/Fig-009-LLM-NX-and-Language-Scaling.png`.
