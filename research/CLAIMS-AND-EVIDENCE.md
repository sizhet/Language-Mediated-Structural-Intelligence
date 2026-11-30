# LMSI — Claims and Evidence

**Language-Mediated Structural Intelligence**  
**Version:** 0.1.0 | **Research date:** 2026-11-29  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research proposal and executable synthetic fixtures; empirical LLM validation pending.

> Do not only scale the learner. Scale the language it learns.

## 1. Purpose and reader transition

A reader may begin with the familiar explanation of LLMs in terms of tokenization, embeddings, attention, prediction and scaling. LMSI asks an additional question: why can a computational carrier recover so many heterogeneous kinds of intelligence? Human language already carries descriptions of relations, operations, perspectives, methods and accumulated experience. Recognizing this stock motivates an engineering intervention: improve the language that the learner learns, not only the learner itself.

This document preserves that cognitive transition without treating its explanatory appeal as proof. It records what is claimed, what has been demonstrated, what remains conjectural, and what evidence could overturn the claims. Language Scaling denotes a proposed engineering dimension, not an established quantitative scaling law.

## 2. Evidence governance

| Level | Meaning | Promotion requirement |
|---|---|---|
| E0 | Proposal or hypothesis | Explicit claim, scope and falsifier |
| E1 | Observation or illustrative case | Traceable observation and provenance |
| E2 | Structural analysis or constructive demonstration | Inspectable argument, contract or executable fixture with stated assumptions |
| E3 | Controlled empirical experiment | Prespecified comparisons, held-out data, resource accounting and uncertainty |
| E4 | Independent replication | Independent team or implementation reproduces the empirical result |
| E5 | Cross-domain validation | Replicated results across materially different domains and conditions |

Evidence levels attach to a particular proposition and scope, not to a whole paper. A synthetic algorithm may have exact finite-domain correctness evidence at E2 while its proposed effect on LLM learning remains E0. Running the same authored fixture again is reproducibility checking, not E4 replication. Cross-domain examples designed by the same authors are not E5. Evidence against a claim is retained at its actual level rather than discarded.

## 3. Structural claims and evidence map

The identifiers below are stable proposed registry keys for v0.1.0. The companion registry should preserve these identifiers when adding more detailed acceptance contracts.

| ID | Claim and scope | Present support | Missing evidence / potential falsifier |
|---|---|---|---|
| C-001 | Computational carrier and target intelligence space are distinct analytical objects. | E2: LMSI-002; EXT-001 graph fixture. | Operational definitions across architectures; a carrier-only account that explains the same distinctions without loss would weaken the usefulness of this separation. |
| C-002 | Natural language serves as a broad cross-domain intelligence intermediate representation (IR), not a lossless universal encoding. | E2: LMSI-003/005; EX-005 demonstrates a lossy summary. | Measure coverage and fidelity by domain; systematic failure to recover relevant structure limits the claim. |
| C-003 | LLM capability may involve recovery, reconstruction and integration of accumulated language-mediated intelligence. | E0/E2: LMSI-001/004 explanatory framework; EX-002 illustrates recovery as an engineering operation, not an internal model mechanism. | Controlled provenance and recovery experiments; competing explanations must be tested. |
| C-004 | Recovery and spillover are analytically distinct, although they can interact. | E2: LMSI-004 conceptual distinction. | Operational attribution tests; indistinguishable predictions under competing definitions require revision. |
| C-005 | Language can express operators, methods and evolution contracts in addition to facts. | E2: LMSI-005/008; SPEC-004; EX-004. | Actual learner recovery and generalization; inability to use these contracts limits the learning claim. |
| C-006 | Describability, representability, recoverability, operability, verifiability and evolvability are distinct capability boundaries. | E2: LMSI-006; EX-002/005 counterexamples. | Validate the diagnostic value of separating boundaries; merge categories if they provide no additional explanatory or engineering value. |
| C-007 | Deliberately engineered intelligence languages may improve effective intelligence. | E0: LMSI-007/009; EX-003 establishes an executable representation fixture only. | Information-matched LLM comparisons; no improvement or net negative benefit under matched budgets weakens the hypothesis. |
| C-008 | Generation and method languages may improve method learning and transfer beyond instance representation. | E0: LMSI-008; EX-004 and EXT-004 show authored method reuse at E2. | Held-out method generation and transfer tests; failure to exceed detailed natural-language or code baselines weakens the claim. |
| C-009 | Language Scaling may provide a growth dimension distinct from parameter, data and compute scaling. | E0: LMSI-011; EXT-003 offers an E2 accounting model. | Factorial experiments separating representation, information, training and inference resources; no independent effect weakens the claim. |
| C-010 | Intelligence units can act as calling addresses for typed, versioned structures and methods. | E2: SPEC-001/005; EX-006 deterministic resolver. | Test ambiguous and adversarial requests; unreliable resolution or excessive integration cost limits usefulness. |
| C-011 | UTN and intelligence languages may co-evolve through type discovery, organization and reuse. | E0: LMSI-010; EXT-005 provides E2 registry mechanics. | Longitudinal evidence of useful type growth and lower total cost; fragmentation or maintenance burden may negate benefits. |
| C-012 | Some incremental intelligence extensions can be delivered without updating base-model parameters. | E2: external registry and native execution are constructive system-level mechanisms; LLM effectiveness remains E0. | Fixed-model experiments separating tool effects from model recovery; no reliable system gain limits applicability. |
| C-013 | Inheriting language-mediated world intelligence may reduce avoidable relearning cost. | E0: LMSI-012; EX-007 and EXT-006 illustrate selective refinement and necessary grounding at E2. | Matched world-learning experiments including misleading priors; equal or higher total cost weakens the hypothesis. |
| C-014 | Subject-driven selective world modeling may improve resource-conditioned task performance. | E0: LMSI-013; EX-007 demonstrates a restricted synthetic model refinement. | Compare selective and comprehensive models at equal acceptance criteria; missed critical state or poorer transfer counts against selection. |
| C-015 | A world model ecology may be preferable to a single monolithic model for heterogeneous objectives. | E0: LMSI-013; architectural proposal. | Compare modular and unified baselines including coordination cost; superior unified performance narrows or overturns the claim. |
| C-016 | Verified intelligence can become language resources for subsequent intelligence evolution, potentially yielding cumulative gains. | E0: LMSI-014; EX-008 demonstrates authored versioned corrections at E2. | Multi-round controlled trials with regression, cost and independent verification; drift, stagnation or negative net benefit weakens the claim. |

C-003, C-007, C-008, C-011 and C-013 are strategic priorities. None is promoted to E3 by the current synthetic demonstrations.

## 4. Executable evidence ledger: examples

All eight Python blocks in the examples were re-executed during preparation of this ledger. Each exited successfully. Counts below describe the fixtures, not samples of LLM behavior.

| Evidence ID | Source | Observed result | Scope restriction |
|---|---|---|---|
| EV-EX001 | [EX-001](../examples/EX-001-Bilingual-SI-Research-as-Language-Extension.md) | Reference assertions passed. | Reconstructed bilingual teaching example; no controlled bilingual advantage measurement. |
| EV-EX002 | [EX-002](../examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md) | Defective candidate: 8/8 scores, 7/8 decisions; repaired: 8/8 decisions; partial-domain oracle: 27/27. | Deliberately authored operator error, not observed LLM failure. |
| EV-EX003 | [EX-003](../examples/EX-003-SQL-Perspective-Representation-Lab.md) | 4 reference and 7 extended rows verified. | Fixed SQL and synthetic data; no PRL learning comparison. |
| EV-EX004 | [EX-004](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md) | Four executed branches; four deferred and one rejected; transfer delta reconciled to +20. | Authored operators and bindings, not autonomous method generation. |
| EV-EX005 | [EX-005](../examples/EX-005-Graph-and-Trajectory-Perspective-Residual-Lab.md) | Three trajectories and 243 exhaustive drawdown checks passed. | Discrete synthetic trajectories; no general graph or visual understanding claim. |
| EV-EX006 | [EX-006](../examples/EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md) | 8 resolution, 8 dispatch/transfer, 50 invariant checks passed. | Local deterministic registry, not a learned resolver. |
| EV-EX007 | [EX-007](../examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md) | 6 nominal fixtures, 117 oracle comparisons; held-out passes 2/4 to 4/4, MAE 1/8 to 0. | Synthetic world and authored refinement; no physical grounding or LLM experiment. |
| EV-EX008 | [EX-008](../examples/EX-008-Language-Intelligence-Co-Evolution-Lab.md) | Business 1/4 to 4/4; machine 3/4 to 4/4; regression 4/4; 1,200 finite-domain checks passed. | Authored two-round corrections; UNKNOWN is not numeric prediction success. |

## 5. Executable evidence ledger: extensions

The eight extension Python blocks were also re-executed successfully during preparation. These are E2 constructive demonstrations within their stated contracts.

| Evidence ID | Source | Observed result | Scope restriction |
|---|---|---|---|
| EV-EXT001 | [EXT-001](../extensions/EXT-001-Single-Carrier-Intelligence-Capacity-Hypothesis.md) | 1,536 source-level graph comparisons passed. | No measured LLM capacity ceiling. |
| EV-EXT002 | [EXT-002](../extensions/EXT-002-Structural-Completeness-Threshold-and-Emergence.md) | 64 configurations, 128 alternative paths, 16 records passed. | Threshold imposed by task contract, not discovered in a trained model. |
| EV-EXT003 | [EXT-003](../extensions/EXT-003-Structural-Intelligence-Density-and-Language-Scaling.md) | 256 recovery masks, 100 reuse cases; first strict saving at reuse 4. | Synthetic weights and costs, not tokenizer or learning measurements. |
| EV-EXT004 | [EXT-004](../extensions/EXT-004-Artificial-Languages-as-Method-Learning-Resources.md) | 2 transfer, 8 boundary and 256 reconciliation checks passed. | Authored method transfer. |
| EV-EXT005 | [EXT-005](../extensions/EXT-005-UTN-Language-Co-Evolution-and-Multi-Plane-Organization.md) | 64 finite-domain checks plus retrieval and revision assertions passed. | Local registry; no distributed performance comparison. |
| EV-EXT006 | [EXT-006](../extensions/EXT-006-World-Intelligence-Relearning-Cost.md) | 6 model cases, 24 held-out predictions, 180 cost checks passed. | Both routes can require the same observations; costs are assumed. |
| EV-EXT007 | [EXT-007](../extensions/EXT-007-Riding-the-LLM-Toward-Next-Generation-Intelligence.md) | 200 route comparisons and 5 crossover/gate checks passed. | Synthetic economics; replacement can outperform inheritance. |
| EV-EXT008 | [EXT-008](../extensions/EXT-008-Open-Intelligence-Language-Ecology-and-Research-Opportunities.md) | 36 differential and 100 cost checks; first positive dividend at 5 consumers. | No measured community-scale benefit. |

Do not aggregate these heterogeneous checks into a single accuracy rate or use their count as a statistical sample size.

## 6. Reproduction procedure

From the repository root, run the following with Python 3. It extracts and executes the authored Python blocks in the examples and extensions. Review code before executing it; this is a local trusted-repository reproduction procedure, not a sandbox for untrusted contributions.

```python
from pathlib import Path
import re
import subprocess
import sys

count = 0
for folder in ('examples', 'extensions'):
    for path in sorted(Path(folder).glob('*.md')):
        blocks = re.findall(r'```python\s*\n(.*?)\n```',
                            path.read_text(encoding='utf-8'), re.S)
        for index, code in enumerate(blocks):
            result = subprocess.run([sys.executable, '-c', code],
                                    capture_output=True, text=True, timeout=30)
            print(path.name, index, result.returncode, result.stdout)
            if result.returncode:
                raise RuntimeError(result.stderr)
            count += 1
print('Successful blocks:', count)
```

Expected for the current snapshot: 16 successful blocks. Record repository commit, Python version, platform, stdout and failures. Exit success is not a substitute for reviewing the assertions or independently implementing the oracle.

## 7. Empirical hypothesis bridge

The following proposed identifiers connect the claims to the planned TESTABLE-HYPOTHESES document. They are not results.

| Hypothesis | Primary claim | Primary measurement |
|---|---|---|
| H-001 | C-002, C-006, C-007 | Structural recovery fidelity under information-matched representations |
| H-002 | C-008 | Held-out method transfer and generation success |
| H-003 | C-010, C-011 | Resolution accuracy and lifecycle cost of UTN reuse |
| H-004 | C-007, C-012 | Fixed-model Language Extension Intelligence Dividend (LEID) |
| H-005 | C-009 | Verified structural intelligence per measured token or resource unit |
| H-006 | C-006, C-009 | Component/interface interventions and functional completeness thresholds |
| H-007 | C-013 | Cost to reach the same verified world-learning criterion |
| H-008 | C-014, C-015 | Task-conditioned model selection benefit after coordination cost |
| H-009 | C-006, C-012 | Native computation conformance and end-to-end verification |
| H-010 | C-016 | Multi-round verified gain, regression and cumulative cost |

## 8. Controlled comparison design

Use a frozen base model, documented decoding settings, identical task splits and comparable information access. A minimal ladder is A: ordinary natural language and SQL; B: detailed natural language with the same semantic information as C; C: structured perspective language; D: C plus generation methods; E: D plus UTN, native validation and residual feedback. Add a conventional DSL/code/tool baseline F where appropriate. D and E introduce additional capabilities, so their gains must not be attributed solely to representation format. Use separate ablations for generation methods, registry, tools and feedback. Report both fixed-budget and matched-quality cost comparisons.

For world modeling, compare observation-only learning, inherited language priors, structured world language, and native model/verification support. Include strong pretrained non-language baselines when feasible. Do not assume independent learning means training from scratch. Record necessary grounding costs separately from avoidable rediscovery costs.

## 9. Acceptance and measurement

Record structural fidelity, decision correctness, valid perspective coverage, transfer, abstention calibration, critical violations, token counts, latency, native execution, verification and maintenance costs. Use held-out tasks, paired comparisons, multiple seeds where applicable, and uncertainty intervals. Prespecify primary outcomes and practically meaningful margins before inspecting test results. Report missing data and failed runs. A critical conformance failure cannot be compensated by a high aggregate SID or LEID score. Distinguish a correct UNKNOWN from a correct numerical answer and measure coverage alongside selective accuracy.

## 10. Alternative explanations and negative evidence

Potential gains may arise from additional information, prompt familiarity, formatting, retrieval, external computation, longer inference, leakage, evaluator bias or human engineering effort rather than Language Scaling itself. The endpoint collision in EX-005, the GE/GT error in EX-002, equal grounding needs in EXT-006 and route crossover in EXT-007 are deliberately preserved counterexamples to stronger interpretations. Record unsuccessful language designs, incorrect type resolutions, negative transfer, stale definitions and failed evolution attempts. Do not promote a claim merely because a demonstration is compelling.

## 11. Evidence record contract

Each future record should contain the following fields (illustrative YAML, not a validated schema):

```yaml
EvidenceID: EV-PENDING-001
ClaimIDs: [C-007]
HypothesisIDs: [H-004]
Level: E0
Status: planned
Scope: fixed-model information-matched SQL perspective recovery
ProtocolVersion: null
Commit: null
ModelAndSettings: null
DatasetAndSplit: null
Baselines: []
AcceptanceGates: []
ResourceAccounting: null
Results: null
Uncertainty: null
Counterevidence: []
Residuals: []
Provenance: null
IndependentReplication: null
```

Unknown fields remain null rather than being filled with invented values. Preserve raw results and append revisions with explicit provenance. Link negative evidence to the same claim as positive evidence. A revised claim should retain its predecessor and explain the change in scope.

## 12. Collective Relay and next steps

Start with EX-003 and EX-004 because they make the representation-to-generation transition tangible without requiring model retraining. Invite independent implementations, information-matched baselines and adversarial cases. Preserve the cognitive path from ordinary SQL to perspective intelligence and then method intelligence, so a reader can reproduce the conceptual transition as well as the computation. Next, test UTN reuse and selective world modeling, then multi-round evolution. The companion registry, hypotheses, related-work review, open residuals and MVP roadmap should use the same claim and evidence identifiers.

The present ledger does not establish novelty relative to the literature, a quantitative scaling law, an empirical LLM learning advantage, or superiority over world-model research. Those are open research obligations. The release should preserve them as Explicit Leftover rather than silently resolving them.

**Research principle:** Scale the language, measure the recovered intelligence, verify the capability, and relay both the evidence and the residual.
