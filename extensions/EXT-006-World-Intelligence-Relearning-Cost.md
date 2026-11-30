# EXT-006 — World Intelligence Relearning Cost

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Status:** Research extension; proposed hypotheses and executable synthetic demonstration  
**License:** Apache-2.0

> Inherit what language already knows. Pay for the evidence the world still requires.

## 1. Motivation: the cost of starting again

A novice learning to operate a machine can inherit a teacher's explanation of motion, constraints, measurement, calibration and troubleshooting. The novice still needs observations of the particular machine. But the novice need not rediscover every candidate relationship or experimental method through undirected interaction.

This distinction motivates a strategic question for AI: when developing world intelligence, how much of the necessary knowledge and method intelligence can be inherited from existing language models, and how much must be acquired through new interaction, observation and computation?

The question is not whether language can substitute for the physical world. It is whether language-mediated inheritance can reduce avoidable search and relearning while preserving the evidence required for reliable world modeling. A world model developed independently may have important advantages in continuous dynamics, spatial representation or embodied control. Its comparative value must be measured rather than inferred from its architectural novelty.

## 2. Cognitive transition and research context

LMSI separates the computational carrier from the target intelligence space. Natural language already contains descriptions of world entities, relationships, operations, experimental methods and failures. LLMs may recover parts of this intelligence stock, although their outputs are not automatically grounded facts.

The next transition is from asking whether an LLM contains a world model to asking how its inherited intelligence can assist the construction of useful world models. This makes language an engineering resource for model selection and learning, not merely an interface for reporting results.

This extension develops [LMSI-012](../papers/LMSI-012-Repositioning-World-Models-in-the-LLM-Era.md) and [LMSI-013](../papers/LMSI-013-Selective-World-Modeling-and-World-Model-Ecology.md), with [SPEC-007](../specs/SPEC-007-World-Intelligence-Language-and-Native-Interfaces.md) and [EX-007](../examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md) as engineering anchors. It complements EXT-003 on intelligence density and EXT-004 on method-learning resources.

![Alternative world intelligence development pathways](../figures/Fig-010-LLM-Extension-and-World-Model-Pathways.png)

## 3. World Intelligence Relearning Cost (WIRC)

WIRC is a proposed task-conditioned accounting framework for the resources required to recover, acquire, ground, validate and maintain world intelligence that could potentially be inherited from existing resources.

Three quantities must remain distinct:

- **Acquisition cost:** the total cost of reaching a specified capability from a declared starting state.
- **Avoidable relearning cost:** the positive difference between comparable acquisition routes when inheritance genuinely replaces redundant discovery without weakening acceptance conditions.
- **Necessary grounding cost:** the cost of acquiring current observations and testing assumptions that cannot be justified by inherited descriptions alone.

Avoidable relearning is a counterfactual estimate, not a directly observable property of a single system. It depends on the available prior resources, task, environment, evaluation horizon and alternative learner. An inherited prior may be wrong; in that case its correction cost can exceed the cost of independent discovery.

## 4. What can be inherited, and what must be grounded?

| Intelligence family | Candidate inheritance | Required local evidence |
|---|---|---|
| Entity and relation | Object types, spatial concepts, dependency patterns | Actual identities, pose and relationships |
| Dynamics | Candidate transition families, invariants | Parameters, disturbances and validity range |
| Constraints | Known categories of limits and failure modes | Applicable limits, permissions and current conditions |
| Perspective | Relevant metrics and subject objectives | Actual objective, context and decision consequences |
| Method | Calibration, search, experimental design, falsification | Suitability and effectiveness in this environment |
| Evolution | Refinement and model-selection strategies | Independent evidence that the revision improves capability |

The division is not permanent. A verified local result may become an inherited resource for another task, provided its provenance and applicability are preserved. Conversely, a previously verified model may become stale after environmental change.

The most valuable inheritance may be method intelligence rather than a particular prediction: knowing which measurement to request, which hypothesis to reject, and which model to refine can reduce exploration even when every local parameter must be estimated anew.

## 5. A resource-conditioned cost model

For a route r and task distribution T, record a cost vector:

`C(r,T) = (N_observations, N_interactions, compute, tokens, human_time, verification, maintenance, risk_exposure)`.

Report units separately. A scalar cost is optional and requires declared conversion weights, for example `J = sum(w_i * C_i)` with nonnegative weights and consistent units. Never equate a token with a physical interaction without an explicit valuation. Report latency, unsuccessful attempts and rejected hypotheses as well as successful work.

Define a common acceptance gate G: task performance, prediction tolerance, mandatory constraints, held-out validation and resource limits. Compare routes only if they satisfy G. A failed route is recorded as censored or infeasible under its budget, not assigned a deceptively low successful acquisition cost.

For two accepted routes, the signed inheritance dividend is `D = J(independent) - J(inherited)`. Positive D indicates a saving under the declared accounting; negative D indicates that inheritance was more expensive. Avoidable relearning cost is `max(0,D)` for that comparison only. Also report the signed value and sensitivity to weights.

## 6. Amortization and the boundary of the system

Let F be the incremental cost of preparing a reusable language resource, registry or adapter, and let I and R be the expected per-task acquisition costs of independent and inheritance-assisted routes respectively. Under constant costs and comparable accepted tasks, cumulative saving after n tasks is `n*(I-R)-F`.

If I exceeds R, strict break-even occurs at the smallest integer n greater than F/(I-R). Otherwise no positive break-even exists in this simplified model. Real costs may vary with task similarity, drift, maintenance and failed transfer.

Existing foundation-model training is a sunk cost for a marginal deployment comparison, but not for a full social or lifecycle cost comparison. Report both boundaries when relevant. Likewise, an independent world model may inherit pretrained visual representations, expert priors and simulators; it must not be artificially charged for rediscovering intelligence it already possesses.

## 7. Selective world modeling and model ecology

The subject determines which world intelligence is required. A nominal command feasibility question may require only a bounded translation model; prediction of realized displacement requires calibrated dynamics; a diagnosis of unexpected motion may require competing causal models and additional observations.

A model ecology maintains these distinct contracts instead of forcing every request through the most elaborate model. The selection method considers task sufficiency, evidence, uncertainty, computational cost and decision consequences. Mandatory constraints remain active even when a refined model predicts a smaller displacement.

This architecture separates model-selection intelligence from model-execution intelligence. A language model may propose a selection; a native engine executes a pinned model; independent feedback tests the commitment. The selected model must be adequate for the objective, not merely inexpensive.

![Selective world modeling and model ecology](../figures/Fig-011-Selective-World-Modeling-and-Model-Ecology.png)

## 8. World Intelligence Language as an inheritance interface

WIL exposes inherited intelligence as explicit, testable contracts. The following is an illustrative record, not a complete SPEC-007 serialization:

```yaml
name: demo.method.CalibrateTranslationGain
version: 0.1.0
purpose: predict realized displacement on a bounded track
inherited_hypothesis: realized_delta = gain * command
required_observations: [initial_position, command, observed_position]
applicability: nonzero admitted command; constant local gain
native_operation: estimate_gain
verification: independent held_out_predictions
residuals: [nonlinear_response, drift, observation_error]
fallback: retain_unknown_or_expand_candidate_family
```

The hypothesis is not a fact merely because it has a name. UTN resolution pins identity and version; conformance checks units, bindings and constraints; native computation estimates the parameter; independent observations determine whether the model remains admissible. A failed hypothesis remains a learning resource with its failure conditions attached.

## 9. Bottom-up fixture: bounded translation

Inherit the nominal track contract of EX-007: position in [0,10] cm, absolute command at most 3 cm, nominal destination within the track. This extension introduces a separate synthetic model-selection experiment at initial position 4 cm. All commands in the experiment satisfy the nominal gate.

Candidate response families are `linear: delta = k*d` and `curved: delta = k*d*abs(d)`. Gains are 1/2, 3/4 and 1. These are invented simulator families, not physical claims. At command 1, the two families with the same gain are observationally indistinguishable. Command 2 distinguishes them.

Compare an independent candidate search with a prior-assisted route that initially assumes the linear family. Both use exact rational arithmetic and the same final held-out command -1 and -2. The prior route estimates gain using command 1, tests command 2 as a mandatory family-discrimination check, and falls back to the curved family if the prediction fails. The independent route enumerates candidates using the same observations. Thus both routes require the same two acquisition observations in this deliberately simple fixture. This is a useful null result: a prior does not necessarily reduce grounding cost.

## 10. Executable reference experiment

Run with Python 3, standard library only. The reference environment is separate from the candidate prediction implementation. No LLM, physical device or external service is invoked.

```python
from fractions import Fraction as F
from itertools import product

families = ('linear', 'curved')
gains = (F(1, 2), F(3, 4), F(1))
models = list(product(families, gains))

def environment(family, gain, d):
    assert abs(d) <= 3 and 0 <= 4 + d <= 10
    if family == 'linear':
        return gain * d
    magnitude = gain * d**2
    return magnitude if d >= 0 else -magnitude

def predict(model, d):
    family, k = model
    return k * d * (1 if family == 'linear' else abs(d))

def independent(obs):
    return [m for m in models
            if all(predict(m, d) == y for d, y in obs)]

def inherited(obs):
    k = obs[0][1] / obs[0][0]
    if k not in gains:
        return []
    return [m for m in [('linear', k), ('curved', k)]
            if all(predict(m, d) == y for d, y in obs)]

held_out_checks = 0
for truth in models:
    obs = [(d, environment(*truth, d)) for d in (1, 2)]
    assert len(independent(obs[:1])) == 2
    assert independent(obs) == inherited(obs) == [truth]
    for route in (independent, inherited):
        for d in (-1, -2):
            assert predict(route(obs)[0], d) == environment(*truth, d)
            held_out_checks += 1
assert held_out_checks == 24
# An out-of-family observation must not silently become a model.
assert independent([(1, F(2)), (2, F(4))]) == []
assert inherited([(1, F(2)), (2, F(4))]) == []

# Separate synthetic cost-accounting sensitivity fixture.
checks = 0
for setup, independent_cost, inherited_cost, n in product(
        (0, 10, 30), (8, 12), (5, 8, 15), range(1, 11)):
    direct = sum(independent_cost for _ in range(n))
    reuse = setup + sum(inherited_cost for _ in range(n))
    assert direct - reuse == n*(independent_cost-inherited_cost)-setup
    checks += 1
assert checks == 180
print('Model cases:', len(models))
print('Held-out prediction checks:', held_out_checks)
print('Cost accounting checks:', checks)
```

## 11. Interpretation and counterexamples

Expected output is six model cases, 24 held-out prediction checks and 180 cost-accounting checks. Both routes recover all six models under the same two acquisition observations and two held-out observations per world. The inherited route narrows candidate evaluation using an algebraic relationship, but that relationship is also available to a competent independent learner. No empirical compute saving is asserted.

An out-of-family observation returns an empty candidate set. This is an explicit leftover, not permission to force a match. The fixture does not test noisy measurements, changing gains, continuous control or extrapolation. In particular, the nominal gate is not a proof of physical safety, and the curved response may leave the nominal track for some other admitted commands. A real deployment would need a separate realized-state constraint and safe interaction protocol.

For a separate illustrative cost scenario, set F=30, I=12 and R=8 in common synthetic cost units. Seven tasks yield a loss of 2; eight yield a saving of 2; ten yield a saving of 10. If R rises to 15, inheritance never breaks even under these assumptions. These values illustrate accounting only, not measured learning costs.

## 12. Six-arm comparative research design

| Arm | Starting resources and intervention |
|---|---|
| A | Competent native learner with standard domain priors and observation access |
| B | Same learner plus LLM-proposed hypotheses and experiment plans |
| C | B plus information-matched WIL representation |
| D | C plus explicit method-generation language |
| E | D plus UTN retrieval, versioning and verified method reuse |
| F | Independently developed or pretrained world-model baseline with comparable resource access |

A/B tests assistance; B/C tests representation while controlling information content; C/D tests method-language additions with a separate prose-method control; D/E tests organization and reuse. F tests a strategic alternative, not an isolated causal variable. Record model versions, seeds, prompts, training resources, observation budgets and native tool access. Freeze acceptance criteria before experiments. Use held-out environment families, not merely held-out rows from the same simulator.

## 13. Testable hypotheses and falsification

**H-WIRC1 — Inheritance dividend.** Relevant inherited hypotheses and methods reduce acquisition cost at matched acceptance. Reject or narrow the claim if competent independent baselines consistently match or outperform assisted routes across declared tasks and budgets.

**H-WIRC2 — Method-language dividend.** Explicit experiment-generation and model-selection methods improve transfer to held-out environments relative to information-matched prose. Reject if improvements disappear after controlling information, compute, tool access and prior exposure.

**H-WIRC3 — Selective ecology dividend.** Objective-conditioned model selection reduces lifecycle cost without degrading required reliability relative to a richer default model. Reject if selection overhead, missed interactions or model-switching failures erase the savings or violate mandatory constraints.

Report negative results, confidence intervals, task strata and sensitivity to cost weights. A successful synthetic fixture establishes only that its specified mechanics work, not that these hypotheses hold for LLMs.

## 14. Residual localization and governance

Distinguish inherited-knowledge errors, missing observations, model-family mismatch, parameter error, interface error, stale evidence and objective mismatch. Each requires a different corrective action. A model-family residual should trigger competing hypotheses rather than endless parameter fitting. A missing observation should remain unknown rather than be filled by linguistic plausibility.

Use Conformance Before Runtime, independent verification and Explicit Leftover. Preserve rejected models, observation provenance, validity domains and revision history. Never treat a predicted safe action as authorization for physical execution. For embodied experiments, define a separate safety envelope, supervision and stopping conditions before collecting data.

## 15. Language Scaling and recursive method learning

A verified world model can be exported as a language intelligence unit containing its contract, evidence, applicability, native interface and residuals. A verified calibration method can likewise become a reusable language resource. A failed calibration can contribute a counterexample and a better experiment-selection method.

The resulting loop is `inherit → select → observe → verify → localize → refine → encode → relay`. This is a two-way relationship: language helps construct world intelligence, and world intelligence enriches the language that future learners can use. The resource may be supplied through retrieval or context without changing model parameters; persistent parameter learning is a separate intervention requiring its own evaluation.

## 16. MVP roadmap and collective relay

Start with deterministic simulators and exact oracles. Next introduce noise, drift, unseen model families and observation costs. Compare the six arms with fixed task contracts and independently generated test environments. Measure successful acquisition cost, sample efficiency, abstention quality, constraint violations, transfer and maintenance. Only then consider controlled embodied experiments with appropriate safeguards.

Relay packages should contain the environment generator, task contract, cost ledger, candidate model families, prompts, native interfaces, held-out tests, failed branches, evidence and versioned changes. Follow SPEC-008 for evolution and relay. Invite independent researchers to challenge the accounting boundary, propose stronger baselines and identify cases where independent world-model development is preferable.

## 17. Conclusion and open research boundary

World intelligence inheritance is a strategic hypothesis, not a universal architectural preference. Existing language intelligence may reduce unnecessary rediscovery, particularly by providing candidate structures and learning methods. Yet observation, grounding and independent validation remain indispensable. Some domains may benefit more from new native representations or direct sensory learning.

The proposed WIRC framework makes the trade-off explicit: compare accepted capabilities, account for the entire declared resource boundary, and preserve negative dividends. The executable fixture demonstrates a case where inherited structure does not reduce the number of required observations. It deliberately leaves the empirical advantage of LLM assistance unresolved.

The long-term opportunity is a world model ecology that inherits useful intelligence, learns what is missing, and returns verified discoveries to growing intelligence languages. This is the incremental research strategy of riding the existing LLM toward next-generation intelligence, without assuming that the existing carrier must remain the final architecture.

> Do not only scale the learner. Scale the language it learns — and verify what the world teaches back.
