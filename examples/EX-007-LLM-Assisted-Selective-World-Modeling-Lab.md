# EX-007 — LLM-Assisted Selective World Modeling Lab

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**License:** Apache-2.0  
**Status:** Executable synthetic fixture; comparative LLM experiments proposed

> Inherit what language already knows. Model what the subject needs. Learn what the world has not yet confirmed.

## 1. Reader cognitive transition

A teacher can explain to a novice how to move an object toward a target, why boundaries matter, and why an unexpected displacement deserves investigation. The novice does not have to rediscover all these concepts by random interaction. Yet the explanation cannot establish the actual position of an object or guarantee its response to an action.

This distinction motivates a different question from whether an LLM is itself a world model: can inherited language intelligence reduce the work required to construct, select, validate and evolve useful world models?

The experiment begins with a deliberately small world. It uses language to organize the problem and native computation to test the resulting commitments. It then introduces a discrepancy that makes a more detailed model potentially valuable. This is a miniature example of riding the mature LLM intelligence stock toward new intelligence rather than assuming that all world intelligence must be relearned independently.

## 2. Research objective and boundaries

The lab operationalizes [SPEC-007](../specs/SPEC-007-World-Intelligence-Language-and-Native-Interfaces.md), [LMSI-012](../papers/LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md) and [LMSI-013](../papers/LMSI-013-Selective-World-Modeling-and-World-Model-Ecology.md).

Three questions are separated:

- Can a subject select a sufficient local model without modeling every property of the world?
- Can a prediction residual justify a targeted refinement and produce a reusable learning resource?
- Does LLM assistance, structured language or method-language inheritance improve this process relative to competent alternatives?

The first two are illustrated by deterministic fixtures. The third requires controlled experiments not performed here. No physical device is controlled. The simulated world is not a model of actual cup manipulation.

![Selective world modeling and model ecology](../figures/Fig-011-Selective-World-Modeling-and-Model-Ecology.png)

## 3. Reference world and subject objectives

Inherit the SPEC-007 one-dimensional track: position x in centimeters, displacement command d in centimeters, closed position interval [0,10], and maximum absolute command 3. An invalid command leaves the simulated state unchanged. Each request permits at most one action. The reference nominal transition is x' = x + d.

Two subject objectives illustrate different required perspectives:

| Request | Objective | Acceptance condition | Required model capability |
|---|---|---|---|
| Q1 | Check nominal command feasibility | All nominal bounds satisfied | Bounded translation |
| Q2 | Predict realized displacement | Absolute prediction error <= 0.1 cm on held-out observations | Calibrated transition with evidence |

Q1 is explicitly nominal, not a claim about actual safety. Q2 requires a model of observed response. A richer model is not intrinsically superior for Q1, and a nominal feasibility model is not sufficient evidence for Q2.

## 4. Model ecology and selective organization

| Model or service | Contract | Residual boundary |
|---|---|---|
| demo.world.CupTranslation@0.1.0 | Nominal bounded translation | Does not predict nonideal response |
| demo.world.GainTranslation@0.1.0 | Realized position x + k*d for admitted commands | Constant gain assumption; local validity only |
| demo.world.FeedbackComparison@0.1.0 | Compare prediction and observation | Does not identify physical cause |
| demo.method.SelectWorldModel@0.1.0 | Select by objective, evidence and cost | Unknown objectives remain unresolved |

These units form a small ecology rather than a monolithic model. The nominal command gate remains mandatory even when a refined response model is selected. A prediction of a smaller displacement must not authorize a command that violates the nominal gate.

UTN references here are local illustrative identifiers, not globally registered names. A production implementation must resolve and pin versions under [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md).

## 5. Information-matched language representations

An ordinary-language request can state: the subject is a simulated robot; check a one-step translation on a track measured from its origin in centimeters; the current position is 4 and the proposed command is 3; admit only finite values, a starting position within the closed interval from zero to ten, an absolute command no greater than three, and a nominal destination within that same interval. Use simulation only, with a one-action budget. If feedback is available, compare it to the prediction using an inclusive absolute tolerance of 0.1 cm. Preserve unknown feedback and do not infer a unique cause from disagreement.

The corresponding WIL representation exposes the same commitments. The comparison must not give the structured arm additional task information while withholding it from the prose arm.

```yaml
identity:
  name: demo.world.CupTranslation
  type: WorldModel
  version: 0.1.0
semantics:
  subject: SimulatedRobot
  objective: CheckNominalCommandFeasibility
  perspective: SafeTranslation
  decisionHorizon: OneStep
  validityRegion: IdealizedDiscreteSimulation
structure:
  inputs: [position_cm, displacement_cm]
  operators: [Add, CheckClosedInterval]
  outputs: [next_position_cm, feasible]
  units: {position_cm: cm, displacement_cm: cm}
  referenceFrames: [TrackOrigin]
method:
  callingPath: [ResolveState, Predict, CheckBounds, CompareFeedback]
execution:
  nativeInterfaces: [demo.sim.Translation@0.1.0]
  mode: simulation
  constraints:
    positionInterval_cm: [0, 10]
    maxAbsDisplacement_cm: 3
  resourceBudget: {maxActions: 1}
validation:
  evidence: []
  confidence: unknown
  conformance: pending
  feedbackTolerance_cm: 0.1
  residuals: [PhysicalGroundingUnavailable]
evolution:
  provenance: LMSI-EX-007 synthetic fixture
  deltaHistory: []
  relayInterfaces: [ModelResidual, MethodRevision]
```

This is a human-authored illustrative record, not the output of a tested LLM or a complete validated LIU serialization. Full envelope validation remains an implementation task.

## 6. LLM-assisted calling path

The proposed LLM role is to recover objectives, suggest model candidates, identify missing evidence, and render verified results into learning resources. Its proposals do not directly dispatch actions.

1. Recover the subject, objective, horizon and hard constraints.
2. Resolve the state, model and native adapter references.
3. Select the least costly candidate that satisfies mandatory requirements.
4. Validate mode, units, frame, state freshness, budget and bounds.
5. Execute bounded simulation and record the prediction.
6. Compare independent feedback; preserve unknown or conflicting evidence.
7. Localize residuals and propose competing refinements.
8. Verify the refinement before promotion and relay its applicability boundary.

This path is itself a candidate Method LIU. It can be learned, transferred and revised independently of the physical transition model. In the executable fixture below, these decisions are represented by fixed human-authored rules rather than autonomous LLM generation.

## 7. Nominal native computation and conformance

The six SPEC-007 fixtures are retained unchanged.

| Initial x | Command d | Accepted | Final nominal x |
|---:|---:|---|---:|
| 4 | 3 | Yes | 7 |
| 7 | 3 | Yes | 10 |
| 8 | 3 | No | 8 |
| 4 | 4 | No | 4 |
| 1 | -2 | No | 1 |
| 0 | 0 | Yes | 0 |

A strict upper-bound implementation would incorrectly reject the second fixture. An action-only gate would miss position violations. Such failures must block promotion regardless of aggregate accuracy. The experiment uses an independent enumerative oracle over integer states and commands to check the gate beyond the six examples.

## 8. Feedback residual and competing explanations

For the admitted command x=4, d=3, the nominal prediction is 7.0 cm. Inherit the SPEC-007 synthetic feedback of 6.8 cm. The absolute discrepancy is 0.2 cm, exceeding the 0.1 cm tolerance.

The residual is localized to prediction-versus-feedback agreement, not automatically to friction. Candidate explanations include a gain mismatch, measurement bias, stale state, command delivery error, and an inadequate transition model. A single observation cannot identify the cause.

For a controlled extension only, define a hidden synthetic response law with gain k=14/15. The observation 6.8 is consistent with this law. The experiment supplies separate calibration and held-out observations; it does not claim that a real-world gain can be identified from one sample.

## 9. Local refinement and model selection

The candidate gain model changes only the transition prediction from x+d to x+k*d. The nominal gate, units, frame and simulation permission remain unchanged. Estimate k from the calibration observations (4,3,6.8) and (5,-3,2.2) using least squares through the origin on displacement.

The held-out observations are fixed synthetic values, not reused calibration samples:

| x | d | Observed x' | Nominal prediction | Refined prediction |
|---:|---:|---:|---:|---:|
| 2 | 3 | 4.8 | 5 | 4.8 |
| 8 | -3 | 5.2 | 5 | 5.2 |
| 4 | 1.5 | 5.4 | 5.5 | 5.4 |
| 6 | 0 | 6 | 6 | 6 |

The nominal model passes two of four tolerance checks; the gain model passes four. The zero-command observation is a regression case, not evidence identifying gain. The synthetic data deliberately favor the gain hypothesis; alternative response laws, noise and distribution shift are essential future tests.

For Q1 the nominal model is selected. For Q2 without validated gain evidence the selector returns unresolved. For Q2 with passing held-out evidence the gain model is selected within the synthetic fixture's scope. No claim of general cost advantage follows from these selections.

## 10. Executable reference fixture

Save the following block as `ex007.py` and run `python3 ex007.py`. It uses only the standard library. Exact rational arithmetic avoids floating-point ambiguity at the inclusive tolerance boundary.

```python
from fractions import Fraction as F
from math import isfinite

TOL = F(1, 10)

def gate(x, d, mode='simulation', budget=1):
    if mode != 'simulation' or budget < 1:
        return False, x
    if not (isfinite(x) and isfinite(d)):
        return False, x
    if not (0 <= x <= 10 and abs(d) <= 3 and 0 <= x+d <= 10):
        return False, x
    return True, x+d

fixtures = [(4,3,True,7),(7,3,True,10),(8,3,False,8),
            (4,4,False,4),(1,-2,False,1),(0,0,True,0)]
for x,d,ok,y in fixtures:
    assert gate(x,d) == (ok,y)

# Independent integer oracle: enumerate allowed destination pairs.
allowed = {(x,y) for x in range(11) for y in range(11)
           if max(x,y)-min(x,y) <= 3}
count = 0
for x in range(-1,12):
    for d in range(-4,5):
        ok = (x,x+d) in allowed
        assert gate(x,d) == (ok,x+d if ok else x)
        count += 1
assert gate(4,3,mode='physical') == (False,4)
assert gate(4,3,budget=0) == (False,4)
assert not gate(4,float('nan'))[0]

def compare(pred, obs):
    if obs is None:
        return 'UNVERIFIED'
    return 'PASS' if abs(pred-obs) <= TOL else 'RESIDUAL'

assert compare(F(7), F('6.8')) == 'RESIDUAL'
assert compare(F(7), None) == 'UNVERIFIED'
assert compare(F('5.5'), F('5.4')) == 'PASS'
cal = [(F(4),F(3),F('6.8')), (F(5),F(-3),F('2.2'))]
k = sum(d*(y-x) for x,d,y in cal)/sum(d*d for x,d,y in cal)
assert k == F(14,15)
held = [(F(2),F(3),F('4.8')), (F(8),F(-3),F('5.2')),
        (F(4),F('1.5'),F('5.4')), (F(6),F(0),F(6))]

def evaluate(gain):
    errors = []
    for x,d,y in held:
        assert gate(x,d)[0]
        errors.append(abs(x+gain*d-y))
    return sum(e <= TOL for e in errors), sum(errors)/len(errors)

nominal = evaluate(F(1))
refined = evaluate(k)
assert nominal == (2,F(1,8))
assert refined == (4,F(0))

def select(objective, validated=False):
    if objective == 'nominal_feasibility':
        return 'CupTranslation@0.1.0'
    if objective == 'realized_prediction' and validated:
        return 'GainTranslation@0.1.0'
    return 'UNRESOLVED'

assert select('nominal_feasibility') == 'CupTranslation@0.1.0'
assert select('realized_prediction') == 'UNRESOLVED'
assert select('realized_prediction', refined[0]==len(held)) == 'GainTranslation@0.1.0'
assert select('unknown', True) == 'UNRESOLVED'
print('Nominal fixtures:', len(fixtures))
print('Integer oracle comparisons:', count)
print('Gain:', k)
print('Held-out nominal passes / MAE:', nominal)
print('Held-out refined passes / MAE:', refined)
print('All assertions passed')
```

## 11. Results and evidence interpretation

The reference fixture checks six nominal cases and 117 integer gate comparisons. The nominal held-out mean absolute error is 0.125 cm; the refined error is zero on the four constructed observations. Mode escalation, exhausted budget, nonfinite command, missing feedback and the inclusive tolerance boundary are explicitly checked.

These are deterministic synthetic results, not statistical estimates of LLM performance. The oracle covers only the enumerated integer domain. The gain model's perfect fit reflects the chosen synthetic response law. A held-out split within one constructed law is not independent replication or evidence of physical validity.

## 12. Residual-driven Delta and language evolution

Record a proposed Delta with base model `CupTranslation@0.1.0`, changed operator `AddScaledDisplacement`, calibration references, held-out results, unchanged nominal gate, and validity restricted to the synthetic experiment. Keep the original model callable for nominal objectives. Do not overwrite its semantics.

A new language resource can encode the method: when prediction residual exceeds tolerance, check observation provenance and synchronization, generate competing transition hypotheses, calibrate with separate evidence, test on held-out observations, and promote only within the supported validity region. This method is more transferable than the numerical gain itself.

The residual registry must retain unmodeled friction, geometry, noise, latency, causal ambiguity and physical grounding. A new model is not permission to erase these leftovers. See [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md).

## 13. Comparative LLM experiment design

| Arm | Resources |
|---|---|
| A | Competent non-LLM adaptive learner, same simulator and observations |
| B | Fixed LLM, ordinary language, same tools |
| C | B plus information-matched WIL |
| D | C plus structured model-selection and refinement methods |
| E | D plus UTN resolution and governed residual feedback |
| F | B plus the same method content as D in ordinary prose |

Freeze environment seeds, model versions, task distributions, observation budgets and acceptance criteria. Compare C with B to isolate representation effects; D with F to investigate structured method encoding, with equivalent WIL information also supplied in prose; E with D to estimate the incremental effect of resolution and feedback governance. A versus B is a system-level comparison, not a pure representation ablation.

Use hidden response laws including constant gain, additive bias, saturation, piecewise response and noise. Randomize presentation order, keep evaluation data inaccessible during calibration, and report failed runs. Include a competent unified-model baseline under matched total resource budgets. Log tool calls, tokens, observations, construction time, execution cost and verification cost separately. No arm has been run in this document.

## 14. Testable hypotheses and metrics

- H-EX007-01: inherited language intelligence reduces interactions needed to reach a declared prediction target relative to a competent non-LLM learner.
- H-EX007-02: information-matched WIL improves recovery of mandatory constraints relative to prose alone.
- H-EX007-03: method-language inheritance improves held-out response-law adaptation relative to representation alone.
- H-EX007-04: selective modeling reduces total cost at matched decision quality relative to a capable unified model.
- H-EX007-05: governed residual feedback improves transfer without increasing unsupported grounding claims.

Measure constraint violation rate, prediction MAE, decision success, interactions to target, unresolved-case calibration, residual localization accuracy, transfer success and total cost. Report uncertainty across independent seeds. A mandatory gate violation is a separate failure, not a quantity that can be averaged away. Reject or narrow hypotheses when gains disappear under information matching, when costs exceed benefits, or when inherited priors systematically mislead the learner.

## 15. Language Scaling and world intelligence relearning cost

Language Scaling here means increasing the useful intelligence carried by language: not merely names of world objects, but model contracts, selection methods, experiment designs, calibration procedures, counterexamples and validity boundaries. The Language Extension Intelligence Dividend (LEID) is a proposed measurable gain under controlled learner and resource conditions, not a result established by the fixture.

World intelligence relearning cost includes acquiring observations, searching hypotheses, designing experiments, implementing models and verifying them. Inherited language may reduce some of these costs while adding representation, resolution and maintenance costs. The relevant comparison is net cost at matched quality and safety, not token savings alone.

The independent world-model route remains important, particularly for continuous dynamics and nonlinguistic skills. This lab tests an incremental alternative and possible complement, not a claim that language can replace perception or native simulation.

## 16. Transfer and Collective Relay

The reusable unit is the selection-and-refinement method, not the cup or its gain. A warehouse inventory model might refine an expected replenishment transition after discrepancies; a thermal simulator might refine a local response coefficient. Each transfer requires new units, observations, validity constraints and independent tests. Similar algebra is not sufficient to establish semantic or causal equivalence.

A relay package should preserve the original request, model contracts, calibration/held-out split, native fixture, results, rejected hypotheses, unresolved residuals, and cognitive calling path. Invite independent contributors to add a response law that defeats the gain model, a case where the unified model wins, or a case where language inheritance creates a misleading prior. These are productive research contributions rather than failures to be hidden.

## 17. Open residuals and next steps

The executable fixture does not implement a WIL parser, full UTN resolver, sensor synchronization, autonomous model generation, physical interaction, or full SPEC-007 conformance suite. Its model selector is a fixed policy with a simplified validation flag. Production promotion would require explicit evidence records and versioned dependency checks rather than a Boolean alone.

Next steps: implement schema and provenance gates; introduce competing response laws and noisy observations; execute the six comparative arms; add a model-cost accounting layer; test local refinement against a unified model; and archive verified methods through [EX-008](EX-008-Language-Intelligence-Co-Evolution-Lab.md). Related foundations include [EX-006](EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md), [EXT-006](../extensions/EXT-006-World-Intelligence-Relearning-Cost.md) and [EXT-007](../extensions/EXT-007-Riding-the-LLM-Toward-Next-Generation-Intelligence.md).

**Research proposition:** The next generation of world intelligence may grow not only by learning the world anew, but by inheriting linguistic intelligence, selectively modeling the world, and returning verified new intelligence to the language that future learners learn.
