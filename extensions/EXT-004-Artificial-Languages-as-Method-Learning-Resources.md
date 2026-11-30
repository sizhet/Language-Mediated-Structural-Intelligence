# EXT-004 — Artificial Languages as Method Learning Resources

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research date:** 2026-11-29  
**License:** Apache-2.0  
**Status:** Research proposal; deterministic demonstration; LLM experiments pending

> Do not only scale the learner. Scale the language it learns — including the language of methods.

## Abstract

Artificial intelligence languages can represent not only objects, relations and operations, but also the methods by which intelligence structures are discovered, generated, selected, verified and revised. This extension proposes treating such languages as method learning resources for large language models (LLMs). It distinguishes method representation, contextual method acquisition, operational calling, cross-domain transfer and persistent learning. A finite contribution-analysis laboratory demonstrates why examples alone cannot specify a method's applicability and why explicit constraints and counterexamples matter. The proposed architecture combines Language Intelligence Units (LIUs), Universal Type and Name (UTN), Perspective Generation and Method Language (PGML), native computation, independent conformance and Collective Relay. The central hypothesis is that engineering the learned language can improve effective method intelligence without requiring a new base model at every iteration. This remains an empirical hypothesis, not a demonstrated scaling law.

**Keywords:** Language Scaling, method learning, artificial intelligence languages, PGML, UTN, Calling Path, transfer, residual localization, LEID.

## 1. Reader cognitive transition: from answers to methods

An analyst discovers that a region's revenue fell because one product's decline outweighed another product's growth. A report communicates the finding. SQL communicates how to calculate the selected view. A method language can communicate something further: when to decompose an aggregate, which partition is admissible, how to compare contributions, when to reject the decomposition and what alternative to investigate.

The third resource is not merely another answer. It can help a learner generate answers to previously unseen questions. A mechanical engineer might use the same contribution-analysis structure to investigate additive vibration-band energy changes, provided the measurement conditions are comparable.

This is the transition from learning intelligence instances to learning intelligence-generating methods. It motivates Language Scaling as an engineering variable alongside model, data and compute scaling.

## 2. Research hypotheses

- **H-ML1 — Representation:** at matched information and resource budgets, explicit method language improves recovery of applicability conditions and calling paths relative to detailed natural language on selected tasks.
- **H-ML2 — Transfer:** method resources with explicit invariants, counterexamples and binding rules improve held-out cross-domain transfer relative to worked examples alone.
- **H-ML3 — Evolution:** verified method deltas returned as language resources improve subsequent method selection and reduce repeated failures without unacceptable regression or maintenance cost.

Each hypothesis can fail independently. A language may be expressive but difficult to learn; a method may be executable but not transferable; a correction may improve a local benchmark while damaging other tasks. None of these hypotheses implies that LLM parameters change during ordinary contextual use.

## 3. Three kinds of learning resource

| Resource | What it preserves | Example |
|---|---|---|
| Instance language | A particular result and context | North revenue declined by 20 USD |
| Intelligence Representation Language (IRL) | A reusable structure or perspective | Compare regional revenue across two periods |
| Intelligence Generation Language (IGL) | A method for generating, selecting or revising structures | Decompose an additive delta by a valid partition |

These are complementary, not mutually exclusive. A useful corpus includes concrete instances, structural definitions, method contracts and failed applications. Instances ground semantics; definitions preserve invariants; methods support generation. Counterexamples expose where apparently similar problems require different intelligence.

## 4. Method intelligence is more than a sequence

A Calling Path is valuable because it records how a problem was addressed. However, a successful path alone does not explain why its steps were appropriate, which alternatives were rejected, or what conditions would invalidate it. A reusable method resource should preserve:

- the subject, objective and problem class;
- inputs, types, assumptions and applicability;
- transformations, branches and stopping conditions;
- expected outputs and operational invariants;
- evidence, uncertainty and independent verification;
- failed paths, unresolved residuals and revision history.

A path reconstructed from a successful answer is a candidate explanation, not necessarily the actual internal computation of an LLM. The research object is the externally inspectable method and its behavior, not an inferred private reasoning trace.

## 5. A method LIU and its UTN address

The following illustrative YAML specializes the seven-group LIU envelope of SPEC-001 and the PGML interface of SPEC-004. It is not a finalized parser grammar or a registered universal identifier.

```yaml
identity:
  name: Method.Perspective.AdditiveContributionDelta
  type: PerspectiveGenerationMethod
  version: 0.1.0
semantics:
  purpose: Localize contributors to an aggregate change
  applicability: Comparable additive measurements over a complete partition
structure:
  inputs: [Baseline, Current, Partition, Metric, SubjectObjective]
  operators: [ValidatePartition, SignedDifference, Sum, Rank]
  outputs: [ContributionPerspective, Evidence, Residuals]
method:
  callingPath: [Bind, Check, Decompose, Reconcile, Assess]
  generationMethods: [GranularityChange, EvidenceExpansion]
  transferMethods: [BindDomainMetric, CheckAdditivity, CheckCoverage]
execution:
  nativeInterfaces: [SQL, NumericReference]
  constraints: [SameUnit, ComparablePeriods, DisjointPartition]
validation:
  conformance: SumOfContributionsEqualsAggregateDelta
  evidence: IndependentAggregateAndPartitionObservations
  residuals: [MissingCoverage, Nonadditivity, UnknownComparability]
evolution:
  provenance: EX-004 and EXT-004 synthetic laboratory
  deltaHistory: []
  relayInterfaces: [MethodContract, Counterexamples, RegressionSuite]
```

UTN makes the method addressable, not automatically correct. Resolution must pin the version, bind the intended type and preserve ambiguity. A method name must not bypass its applicability checks or authorize execution.

## 6. The method generation and calling loop

A proposed control loop begins with a question or residual rather than a predetermined answer:

```text
Question / Residual
  -> retrieve or generate candidate method LIUs
  -> bind subject, objective and available evidence
  -> check applicability and resource constraints
  -> select or branch among admissible methods
  -> execute through a native interface
  -> independently verify and assess decision value
  -> retain counterexamples and unresolved residuals
  -> propose, test and relay method deltas
```

An LLM may propose candidate methods, bindings and revisions. Native engines provide operational semantics. Independent checks establish limited conformance. A controller manages budgets, permissions, branching and stopping. No single component is presumed sufficient for all tasks.

A rejected candidate is useful evidence about the search space. An unknown condition should trigger evidence acquisition, an alternative method or explicit abstention rather than fabricated certainty.

## 7. Bottom-Up example: contribution analysis and transfer

The source case inherits the North product contribution example in EX-004. Product A changes from 60 to 30 USD; product B changes from 40 to 50 USD. The aggregate delta is -20 USD, composed of -30 and +10 USD.

A target domain contains two disjoint frequency bands with additive energy measurements in a common unit. The low band changes from 80 to 50; the high band changes from 20 to 70. The aggregate delta is +20, composed of -30 and +50.

| Domain | Contribution 1 | Contribution 2 | Aggregate delta |
|---|---:|---:|---:|
| Retail revenue (USD) | -30 | +10 | -20 |
| Synthetic band energy (common energy unit) | -30 | +50 | +20 |

The shared method is not a shared physical meaning. Revenue and energy retain different units, objectives and interpretation. A contribution is not a causal explanation. The transfer is admissible only because the synthetic measurements satisfy the same algebraic and coverage conditions.

## 8. Counterexamples are method learning resources

A learner given only successful decompositions might incorrectly apply the method to average prices, overlapping customer segments, incomparable time windows or incomplete measurements. The following counterexamples should travel with the method:

| Condition | Required behavior |
|---|---|
| Nonadditive metric (e.g., unweighted average) | Reject; propose a suitable weighted method |
| Overlapping groups | Reject or construct a disjoint partition |
| Missing observation | Return unknown; request coverage evidence |
| Different units or observation windows | Reject or explicitly normalize and revalidate |
| Aggregate disagrees with partition | Localize reconciliation residual; do not publish contributions as complete |

These conditions are part of the method's intelligence. A corpus that includes only successful outputs can hide them. A method language should make failure semantics as learnable as success semantics.

## 9. Executable finite laboratory

The following Python 3 program uses only the standard library. It demonstrates a manually specified method contract, not autonomous method discovery. The independent aggregate oracle computes the difference of sums rather than summing individual differences. Exhaustive inputs are synthetic integers; real measurement uncertainty requires additional policies.

```python
from itertools import product


def contribution(b, c, total_b, total_c, *, additive=True,
                 disjoint=True, comparable=True, same_unit=True):
    if not all((additive, disjoint, comparable, same_unit)):
        return ('REJECT', None)
    if len(b) != len(c) or not b:
        return ('REJECT', None)
    if any(x is None for x in (*b, *c, total_b, total_c)):
        return ('UNKNOWN', None)
    if sum(b) != total_b or sum(c) != total_c:
        return ('RESIDUAL', None)
    return ('OK', tuple(y-x for x, y in zip(b, c)))


assert contribution([60,40], [30,50], 100,80) == ('OK', (-30,10))
assert contribution([80,20], [50,70], 100,120) == ('OK', (-30,50))
for flag in ('additive', 'disjoint', 'comparable', 'same_unit'):
    assert contribution([1,2], [2,3], 3,5, **{flag:False}) == ('REJECT', None)
assert contribution([1,None], [2,3], 3,5) == ('UNKNOWN', None)
assert contribution([1,2], [2,3], 4,5) == ('RESIDUAL', None)
assert contribution([], [], 0,0) == ('REJECT', None)
assert contribution([1], [2,3], 1,5) == ('REJECT', None)

count = 0
for a,b,c,d in product(range(4), repeat=4):
    status, parts = contribution([a,b], [c,d], a+b,c+d)
    assert status == 'OK'
    assert sum(parts) == (c+d)-(a+b)
    assert parts == (c-a,d-b)
    count += 1
print('Source/transfer: 2/2; boundary checks: 8/8')
print(f'Finite reconciliation: {count}/{count}')
```

The program tests reconciliation and declared gate behavior. It does not independently establish that real-world partitions are disjoint or that a physical metric is additive; those are evidence obligations of the caller. Boolean flags stand in for such evidence in this minimal laboratory.

## 10. From a method to a method-learning resource

The laboratory can be packaged in four forms: worked examples, detailed natural-language method instructions, structured method LIUs, and versioned LIUs with counterexamples and executable tests. These forms allow a controlled investigation of representation effects rather than assuming that syntax alone produces intelligence.

A training or retrieval corpus should preserve the correspondence between these forms. Each resource needs provenance, domain bindings, version, applicable evidence, failure cases and license. Hold-out tasks should vary the domain, partition and metric family, not simply replace numeric values in memorized examples.

A model can access these resources through in-context examples, retrieval, tool interfaces, supervised fine-tuning or continued pretraining. These are distinct interventions with different costs and retention properties. Successful contextual calling is evidence of resource use, not proof of persistent learning.

## 11. Recursive method learning and controlled evolution

Suppose the contribution method fails on average transaction value. A naive revision might remove the additivity gate. A competing revision preserves the original method and proposes a weighted-average decomposition with explicit denominator and interaction terms. Neither proposal should be accepted merely because an LLM generates a persuasive explanation.

The controller should localize the failure, preserve the original version, generate candidate revisions, test counterexamples and regressions, and publish only the validated scope. The unresolved decomposition convention remains an Explicit Leftover until a suitable method and verification contract exist.

The revision process itself can become a method LIU: how to discover violated assumptions, generate alternatives, select discriminating tests and decide whether to revise or branch. This is recursive method learning, bounded by evidence, cost and termination controls. It connects Language Scaling to DGML-IFL, CDE and the broader SI method-learning program without requiring unlimited recursion.

## 12. Experimental design: six comparison arms

Use a frozen base model, common held-out tasks, common execution permissions and comparable inference budgets. Report all extra context and external resource costs.

| Arm | Resource intervention |
|---|---|
| A | Worked examples only |
| B | Detailed natural-language method contract |
| C | Information-matched structured method LIU |
| D | C plus counterexamples and failure contracts |
| E | D plus UTN resolution and native verification |
| F | E plus validated method-delta history |

B versus C isolates representation as far as practical. A versus B tests the addition of method information, not format alone. D versus E tests an augmented system, not intrinsic model improvement. E versus F tests the incremental value of verified evolution. For D and F, add information-matched natural-language controls when resources permit. Randomize task order, use repeated runs, blind evaluators to arm identity, and prevent held-out solutions from entering the resource corpus.

## 13. Evaluation and falsification

Report method selection accuracy, critical applicability violations, structural recovery, executable conformance, valid held-out transfer, useful residual discovery, abstention coverage, and end-to-end cost. Count unique valid methods rather than repeated paraphrases. Report failures separately from correct abstentions and numerical successes.

A task-conditioned Language Extension Intelligence Dividend (LEID) may be reported as the paired difference in validated utility at a fixed resource budget, with uncertainty intervals. Alternatively report a Pareto frontier of utility and total cost. Include authoring, retrieval, resolution, execution, verification and maintenance costs; see EXT-003.

H-ML1 is weakened if C does not improve recovery relative to B across the prespecified tasks. H-ML2 is weakened if explicit counterexamples do not improve held-out applicability and transfer under matched information controls. H-ML3 is weakened if verified deltas fail to reduce recurring errors, introduce unacceptable regressions or cost more than their benefit. A positive result on synthetic tasks is not evidence of universal method intelligence.

## 14. Relation to LLM NX and structural completeness

The LMSI framework distinguishes learning representations, learning generation methods and learning methods of evaluation and evolution. These are conceptual capability layers, not literal 2x or 3x performance claims. A method language can make missing interfaces visible and may help complete a calling path whose individual components already exist implicitly in a model.

This provides a bridge to EXT-002: a small language extension might supply a critical applicability check or selection operator, producing a disproportionate functional improvement. Conversely, a dense method name without its definition can reduce effective intelligence. Language Scaling must be evaluated through recoverability, operability and verification, not vocabulary size.

## 15. Open residuals and research opportunities

Important unresolved questions include automatic method extraction from heterogeneous text, equivalence across different calling paths, learning from negative evidence, version compatibility, compositional generalization, and optimal granularity of method units. The trade-off between explicit grammar and natural-language flexibility remains open. Multi-plane organization may help retrieve methods by objective, structure, evidence or cost without imposing a single rigid hierarchy.

Related research areas include program synthesis, domain-specific languages, tool learning, skill libraries, procedural knowledge, neuro-symbolic systems and curriculum learning. This extension proposes an integration and research agenda; it does not establish priority or novelty relative to those literatures. A systematic comparison belongs in the related-work program.

## 16. MVP and Collective Relay

Start with a small SQL perspective method corpus and a second domain with explicitly matched invariants. Implement a local versioned registry, deterministic contract checks and independent oracles. Compare information-matched prompts before considering parameter training. Archive raw outputs, rejected candidates, costs and evaluation scripts. Expand only when held-out results justify the next investment.

A relay package should include the original question, method definition, source examples, target bindings, rejected alternatives, counterexamples, tests, verified deltas and unresolved questions. Include the cognitive transition that led from a result to its generation method. This enables another researcher or AI system to reconstruct the research path rather than merely copy its conclusion.

## 17. Conclusion and repository connections

Artificial languages may become an important source of method intelligence when they preserve not only what a method does but also why it is applicable, how it is called, how it fails and how it evolves. SI artifacts can therefore serve three complementary roles: native digital computation, language-mediated learning resources and UTN-addressable Collective Relay units.

The strategic proposition is to improve both the learner and what the learner learns. The empirical task is to establish when explicit method languages deliver a reproducible advantage over existing representations, at what cost and within what boundaries.

**Repository connections:** [LMSI-008](../papers/LMSI-008-Intelligence-Representation-and-Generation-Languages.md), [SPEC-004](../specs/SPEC-004-Perspective-Generation-and-Method-Language.md), [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md), [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md), [EX-004](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md), [EX-008](../examples/EX-008-Language-Intelligence-Co-Evolution-Lab.md), [EXT-003](EXT-003-Structural-Intelligence-Density-and-Language-Scaling.md).

![Perspective representation and generation languages](../figures/Fig-006-SQL-Perspective-and-Generation-Languages.png)

*Figure reference follows the planned LMSI repository layout.*

> Scale the language of methods. Verify the methods it generates. Relay the intelligence that survives verification.
