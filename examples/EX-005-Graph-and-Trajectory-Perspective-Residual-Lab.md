# EX-005 — Graph and Trajectory Perspective Residual Lab

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research date:** 2026-11-29  
**Status:** Proposed laboratory protocol with deterministic reference fixture  
**License:** Apache-2.0

## 1. Reader entry point

Imagine two charts showing a quantity rising from 100 to 120 over five equally spaced observations. A report describes both as a 20% increase. The report is correct. Yet one chart may reveal a severe intermediate decline, while the other reveals uninterrupted growth. A reader interested in endpoint performance may accept the report; a reader responsible for risk may find it inadequate.

The problem is not necessarily false language. It is the selection of a perspective before language is produced. A graphical representation can make several perspectives available for later selection, whereas a short verbal report often commits to one. Neither medium guarantees that a learner will discover every useful perspective.

This lab asks whether an explicit language for perspective selection and generation can help a learner recover intelligence that an ordinary summary leaves behind. This is a concrete entry point into **Language Scaling**.

## 2. Research objectives and boundaries

- Separate factual correctness from perspective coverage.
- Demonstrate non-identifiability of trajectory structure from endpoint summaries.
- Recover selected trajectory perspectives using native computation.
- Express perspective discovery methods as reusable Language Intelligence Units (LIUs).
- Distinguish missing source information from missed inference on available information.
- Design controlled tests of Language Extension Intelligence Dividend (LEID).

The examples are synthetic, discrete, scalar trajectories. They are not market forecasts, physical motion models, or evidence of improved LLM performance. A chart is also selective: sampling, axis limits, aggregation, scale and rendering can hide information. Natural language can encode all samples if desired; the residual arises from the particular encoding and task, not an absolute impossibility of linguistic representation.

## 3. Reference trajectories

All observations use the same unit, equally spaced integer times and positive initial value.

| Time | A: steady | B: recovery | C: reversal |
|---:|---:|---:|---:|
| 0 | 100 | 100 | 100 |
| 1 | 105 | 70 | 140 |
| 2 | 110 | 90 | 130 |
| 3 | 115 | 110 | 125 |
| 4 | 120 | 120 | 120 |

```mermaid
xychart-beta
    title "Three trajectories with identical endpoint change"
    x-axis [0, 1, 2, 3, 4]
    y-axis "Value" 60 --> 150
    line [100, 105, 110, 115, 120]
    line [100, 70, 90, 110, 120]
    line [100, 140, 130, 125, 120]
```

Lines are ordered A, B, C. The table is authoritative if the renderer does not support the chart. Connecting samples is a visualization convention, not evidence of continuous behavior between observations.

## 4. The endpoint collision

Define the encoding E(x) = (first value, last value, sample count). All three trajectories have E(x) = (100, 120, 5). Their endpoint delta is +20 and their endpoint relative change is +20%.

No deterministic decoder given only E can correctly recover all three original trajectories: it receives identical input for different originals. A probabilistic decoder may propose plausible alternatives, but cannot identify the actual trajectory without additional evidence. This is a constructive counterexample to unrestricted recovery from this summary, not to language in general.

A faithful answer to a question about intermediate behavior from this encoding alone is UNKNOWN, possibly accompanied by a request for the source samples. Guessing a smooth trajectory would conceal the residual.

## 5. Perspective catalog

| Perspective | Definition | A | B | C |
|---|---|---:|---:|---:|
| Endpoint delta | last minus first | 20 | 20 | 20 |
| Minimum | smallest observed value | 100 | 70 | 100 |
| Maximum | largest observed value | 120 | 120 | 140 |
| Total variation | sum of absolute adjacent differences | 20 | 80 | 60 |
| Absolute drawdown | largest prior peak minus subsequent value | 0 | 30 | 20 |
| Below initial | count of samples strictly below first | 0 | 2 | 0 |
| Direction reversal | sign changes between nonzero increments | 0 | 1 | 1 |
| Last-step delta | last minus penultimate | 5 | 10 | -5 |

Drawdown is expressed in value units, not percentages. Direction reversal ignores zero increments. Below-initial count is not elapsed duration. Each definition must remain stable across representations and implementations.

## 6. Subject-driven perspective selection

A performance analyst may prioritize endpoint delta; a risk analyst may prioritize drawdown and threshold violations; a controller may prioritize recent direction and reversal; a diagnostic investigator may prioritize localization of abrupt changes.

For this fixture, define a risk flag as absolute drawdown >= 25, and a recent-decline flag as last-step delta < 0. Only B triggers the risk flag; only C triggers recent decline. A summary that says all three increased by 20% is correct but cannot support either decision.

The subject, purpose and decision contract must be declared before scoring perspective coverage. There is no universally best summary. An irrelevant additional metric can increase cost without increasing decision value.

## 7. Unselected Perspective Residual

Define a residual record relative to a source, a representation, a learner and a task contract. Distinguish:

- **Representation residual:** the endpoint summary omits intermediate samples.
- **Recovery residual:** samples are present, but the learner fails to recover a required operator or value.
- **Perspective discovery residual:** a relevant view is not proposed despite adequate evidence.
- **Operational residual:** the proposed view is computed incorrectly.
- **Grounding residual:** sampling or provenance does not justify a claim about the underlying process.
- **Decision residual:** a correct metric is mapped to an incorrect decision threshold.

The same missing answer may have different causes. The appropriate remedy may be source retrieval, a new language unit, a generation method, native computation, or an explicit unknown. Do not treat every residual as a request for more model parameters.

## 8. Information-matched language representations

Use the same samples, metric definitions, subject, thresholds and constraints in both arms of a representation experiment.

Natural language: For the risk analyst, inspect the five ordered samples 100, 70, 90, 110, 120 at times 0 through 4. Compute the largest decline from a prior observed peak to a subsequent sample, in value units, and flag risk if it is at least 25. Do not infer behavior between samples.

Proposed structured expression:

```yaml
perspective: Trajectory.AbsoluteDrawdown
subject: RiskAnalyst
purpose: DetectObservedPeakToTroughLoss
samples: [100, 70, 90, 110, 120]
times: [0, 1, 2, 3, 4]
operator: MaximumPriorPeakMinusSubsequentValue
unit: value_unit
flag: {operator: GE, threshold: 25}
constraint: NoBetweenSampleInference
```

Both expressions contain the same task information. The expected result is drawdown 30 and flag true. The YAML is a conceptual exchange representation, not a standardized executable grammar. A separate endpoint-only arm deliberately lacks information and must not be used to attribute a performance difference solely to syntax.

## 9. A reusable LIU

The following illustrative record follows the seven information groups of SPEC-001; field spellings are local to this lab, not a claim of parser compatibility.

```yaml
Identity:
  Name: Trajectory.Perspective.AbsoluteDrawdown
  Type: PerspectiveDefinition
  Version: 0.1.0
Semantics:
  Purpose: Detect observed peak-to-trough loss
  Applicability: Ordered finite scalar samples with comparable units
Structure:
  Inputs: [OrderedSamples]
  Operators: [PrefixMaximum, Subtract, Maximum]
  Outputs: [DrawdownValue, PeakIndex, TroughIndex]
Method:
  CallingPath: [ValidateSamples, ScanPrefixMaximum, LocateMaximumLoss]
Execution:
  NativeInterfaces: [PythonReference]
  Constraints: [NoMissingSamples, NoContinuousInference]
Validation:
  Evidence: [EX-005-SyntheticFixture]
  Residuals: [BetweenSampleBehaviorUnknown]
Evolution:
  Provenance: EX-005
  DeltaHistory: []
  RelayInterfaces: [Counterexample, RegressionFixture]
```

A name is an address, not proof of correctness. A resolver must check the definition, version, units and applicability. Percentage drawdown is a distinct operator with a different denominator contract.

## 10. Perspective generation method

A learner given only a catalog may select known views. A learner given a method language may also propose new views. The following PGML-inspired method is a candidate resource under SPEC-004.

```yaml
method: Trajectory.GenerateComplementaryPerspectives
inputs: [SourceSamples, ExistingPerspective, SubjectObjective, Budget]
transformations:
  - ChangeBaseline: [Initial, PriorPeak, PreviousSample]
  - ChangeWindow: [Full, Recent]
  - ChangeGranularity: [WholeTrajectory, AdjacentIntervals]
  - ReverseDirection: [Gain, Loss]
  - ExpandEvidence: [SamplingCoverage, Missingness]
  - CounterPerspective: [EndpointGainVersusIntermediateLoss]
selection:
  hard_constraints: [AvailableEvidence, ComparableUnits, ValidOperator]
  preferences: [DecisionRelevance, NonRedundancy, LowCost]
  max_candidates: 6
output: [CandidatePerspectives, RejectedBranches, Residuals]
```

A calling path validates source coverage, proposes transformations, checks applicability, executes valid candidates, compares results against the subject contract, and records rejected branches. The budget is a proposed lab parameter. A missing observation must not be silently interpolated. The method may itself be refined by counterexamples, such as irregular sampling or non-comparable units.

## 11. Native reference computation

Save the following code as `trajectory_lab.py` and run with Python 3. No third-party packages are required. It implements fixed reference operators, not an autonomous LLM or PGML parser.

```python
from fractions import Fraction
from itertools import product

TRAJECTORIES = {
    'A': [100, 105, 110, 115, 120],
    'B': [100, 70, 90, 110, 120],
    'C': [100, 140, 130, 125, 120],
}

def summarize(x):
    if len(x) < 2 or any(v is None for v in x):
        raise ValueError('Need at least two complete ordered samples')
    d = [b-a for a,b in zip(x,x[1:])]
    signs = [1 if v > 0 else -1 for v in d if v != 0]
    peak = x[0]
    peak_i = 0
    loss = 0
    pair = (0, 0)
    for j, v in enumerate(x):
        if peak-v > loss:
            loss, pair = peak-v, (peak_i, j)
        if v > peak:
            peak, peak_i = v, j
    return {
        'delta': x[-1]-x[0], 'min': min(x), 'max': max(x),
        'variation': sum(map(abs,d)), 'drawdown': loss,
        'below_initial': sum(v < x[0] for v in x),
        'reversals': sum(a != b for a,b in zip(signs,signs[1:])),
        'last_delta': d[-1], 'pair': pair,
        'risk': loss >= 25, 'recent_decline': d[-1] < 0,
    }

def independent_drawdown(x):
    return max(x[i]-x[j] for i in range(len(x))
               for j in range(i,len(x)))

expected = {
    'A': (20,100,120,20,0,0,0,5),
    'B': (20,70,120,80,30,2,1,10),
    'C': (20,100,140,60,20,0,1,-5),
}
keys = ('delta','min','max','variation','drawdown',
        'below_initial','reversals','last_delta')
for name,x in TRAJECTORIES.items():
    r = summarize(x)
    assert tuple(r[k] for k in keys) == expected[name]
    assert Fraction(x[-1]-x[0],x[0]) == Fraction(1,5)
    assert r['drawdown'] == independent_drawdown(x)
    assert r['risk'] == (name == 'B')
    assert r['recent_decline'] == (name == 'C')
    print(name,r)
assert summarize(TRAJECTORIES['B'])['pair'] == (0,1)
assert summarize(TRAJECTORIES['C'])['pair'] == (1,4)
assert summarize([100,75,100])['risk']  # inclusive boundary
assert summarize([100,76,100])['risk'] is False
assert summarize([100,100,100])['reversals'] == 0
assert summarize([100,110,110,100])['reversals'] == 1
for x in product(range(3),repeat=5):
    assert summarize(x)['drawdown'] == independent_drawdown(x)
try:
    summarize([100,None,120])
except ValueError:
    pass
else:
    raise AssertionError('Missing observation silently accepted')
print('PASS: 3 fixtures, boundary cases, 243 exhaustive drawdown checks')
```

The independent quadratic drawdown oracle is deliberately different from the linear prefix-maximum implementation. It validates the discrete drawdown definition on the tested domain only. It does not validate every possible metric or real-world interpretation.

## 12. Round-trip and conformance protocol

Following SPEC-006, freeze the source, perspective definition, task contract and expected outputs before asking a learner to recover a structure. Encode the source in the selected language, recover an operator graph in an independent session, validate its inputs and constraints, execute in a sandbox, and compare with the reference oracle. Re-encode the recovered structure and check whether the threshold, units, sampling restrictions and subject objective survive.

A deliberately defective candidate uses final value minus initial value as drawdown. It returns 20 for all three fixtures and misses B's risk flag. Another candidate uses GT instead of GE; it fails on [100,75,100]. These are constructed counterexamples, not observed LLM failures.

Record semantic, structural, operational, perspective, method and evolution conformance separately. Mandatory decision constraints cannot be averaged away by a high aggregate score. A passing finite test suite is not a proof of unrestricted equivalence.

## 13. Residual localization and minimal Delta

For the defective endpoint operator, localize the error to the baseline and aggregation definition. Replace endpoint subtraction with prefix-maximum minus current value followed by maximum aggregation. For the threshold defect, change GT to GE without altering the metric. Run the entire regression suite after either change.

For the endpoint-only input, neither patch restores missing samples. Request source data or return an explicit unknown. This is a different residual family and requires a different remedy.

A relay record should contain source version, candidate version, failing input, expected and actual output, localized component, proposed Delta, regression evidence, unresolved assumptions and next research question. Preserve rejected candidates for method learning rather than overwriting them.

## 14. Controlled Language Scaling experiment

Use a fixed model version, independent sessions, randomized task order, matched output contracts and recorded token/tool budgets. Pre-register a held-out set of trajectories including plateaus, multiple peaks, irregular time intervals, missing observations and unseen units. Do not expose reference answers during recovery.

| Arm | Learning resource | Purpose |
|---|---|---|
| A | Endpoint summary only | Information-loss control |
| B | Complete samples and definitions in prose | Information-matched baseline |
| C | Same content in PRL-like form | Representation effect, C vs B |
| D | C plus generation methods in prose | Method-content effect, D vs C |
| E | C plus equivalent PGML methods | Method-language effect, E vs D |
| F | E plus UTN resolver and native verification feedback | Integrated system effect, F vs E |

Use the same native evaluation oracle for all arms; distinguish evaluation from feedback supplied to the learner. For F, report extra tool calls and cost, and optionally add a tool-matched ablation to separate UTN from verification. A visual-input arm may be added with identical sample values and explicit axis labels; modality differences and image processing costs must be reported separately.

## 15. Metrics, hypotheses and falsification

Measure required perspective recall, valid candidate precision, exact metric accuracy, decision accuracy, unknown-handling accuracy, held-out method transfer, token cost, latency and verification cost. Count duplicate perspectives once using a predeclared equivalence rule. Report per-subject results and critical failures, not only averages.

LEID is the difference in verified utility between an extension arm and its appropriate baseline, with construction and recurring costs reported separately. Do not claim a dividend merely because structured output is longer or more fluent.

Local hypotheses:

- H1: C improves structural recovery over B at comparable information and cost; reject the advantage if no reproducible improvement occurs.
- H2: E improves valid held-out perspective generation over D; reject if equivalent prose performs as well or better.
- H3: Explicit residual handling reduces unsupported intermediate claims; reject if abstention errors or false claims do not improve.
- H4: Native feedback improves mandatory decision conformance; reject if errors persist or cost outweighs the predeclared benefit.
- H5: Generation methods transfer to another ordered scalar domain under declared applicability constraints; reject if transfer requires complete task-specific redesign.

These are local lab hypotheses, not identifiers in the repository-wide claims registry. The LLM experiments remain unexecuted.

## 16. Transfer and collective relay

The same peak-to-trough operator may be applied to a synthetic machine sensor trace, inventory level or simulated agent resource, provided the quantity, ordering and units are comparable. The decision meaning changes: a decrease in vibration may be desirable, while a decrease in available inventory may not be. Transfer the operator, not an unexamined subject objective.

Extend the lab to spatial trajectories only after defining coordinates, distance metric, sampling and reference frame. Endpoint displacement and path length can differ even when endpoints coincide. Graph topology offers a related research opening: identical node counts can conceal different connectivity, but graph-specific operators and validation are required.

Invite an independent researcher to contribute one new perspective, one counterexample, one executable oracle and one cognitive path explaining why the perspective was discovered. Preserve explicit leftovers and competing definitions. A failed extension with a reproducible counterexample is a valid relay contribution.

## 17. Integration and conclusion

- [LMSI-005 — Metric and Structural Computation](../papers/LMSI-005-Language-Mediated-Metric-and-Structural-Computation.md)
- [LMSI-006 — Boundaries and Residuals](../papers/LMSI-006-Language-Intelligence-Boundaries-and-Residuals.md)
- [LMSI-009 — Language Extension Intelligence Dividend](../papers/LMSI-009-Language-Extension-Intelligence-Dividend.md)
- [SPEC-003 — Perspective Representation Language](../specs/SPEC-003-Perspective-Representation-Language.md)
- [SPEC-004 — Perspective Generation and Method Language](../specs/SPEC-004-Perspective-Generation-and-Method-Language.md)
- [SPEC-006 — Round-Trip and Conformance](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md)
- [EX-004 — Perspective Generation and Transfer](EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md)
- [EX-006 — UTN Intelligence Lexicon and Method Calling](EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md)
- [Figure 004 — Language Intelligence Capability Boundaries](../figures/Fig-004-Language-Intelligence-Capability-Boundaries.png) (planned)

The deterministic fixture demonstrates that identical endpoint summaries can conceal decision-relevant structural differences. It does not establish that an artificial language improves an LLM. That is the next experimental question.

**Language Scaling should expand not only the perspectives a language can express, but also the methods by which a learner discovers perspectives that have not yet been selected.**
