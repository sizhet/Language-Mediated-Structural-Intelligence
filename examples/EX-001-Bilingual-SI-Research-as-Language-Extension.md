# EX-001 — Bilingual SI Research as Language Extension

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Version:** v0.1.0  
**Status:** Illustrative case and reproducible lab proposal; controlled LLM experiments pending  
**License:** Apache-2.0

> Do not only scale the learner. Scale the language it learns.

## 1. Start with a familiar experience

Imagine explaining a technical problem to a collaborator. Initially, several sentences are needed to specify what went wrong, how to locate the discrepancy, and what must be preserved while making a correction. After several discussions, the collaborators give this procedure a name. They can now invoke it with a short expression, provided that both understand its meaning and boundary.

Something similar occurs in our bilingual Structural Intelligence (SI) research. Chinese and English are used together; recurring distinctions acquire stable technical names; selected names lead to explicit structures, executable methods, validation contracts, and research relays. The vocabulary gradually becomes an interface to a growing collection of intelligence resources.

The observation motivates a question: if an AI collaborator can benefit from such a shared language, could deliberately engineering that language become a way to improve its effective intelligence without changing its model weights?

This is an accessible entry point into **Language Scaling**. It does not require training a new model, inventing a complete grammar, or accepting a claim about general intelligence.

## 2. Learning objectives

After completing this lab, a reader should be able to:

- Distinguish bilingual communication from intelligence-oriented language extension.
- Recover the operational meaning behind a shared SI term.
- Turn a local term into a minimal Language Intelligence Unit (LIU).
- Invoke and combine units on a new problem, including an explicit failure case.
- Compare ordinary prose, named definitions, and structured language under controlled conditions.
- Estimate Language Extension Intelligence Dividend (LEID), including preparation and verification costs.
- Publish a small Collective Relay package that an independent participant can use.

Read [LMSI-009](../papers/LMSI-009-Language-Extension-Intelligence-Dividend.md) for the evaluation framework and [SPEC-001](../specs/SPEC-001-Language-Intelligence-Unit.md) for the LIU contract. No native tools beyond a calculator or Python interpreter are required for the reference exercise.

## 3. Four layers of the collaborative language

Our research practice motivates the following decomposition. It is a qualitative observation, not a controlled finding about bilingual cognition.

| Layer | Typical contribution | Example |
|---|---|---|
| Chinese natural language | Exploratory questions, intuitive reformulation | 先定位差分，不要急于重写整个结构。 |
| English technical language | Connection to established technical discourse | Differential verification, dependency graph |
| Shared SI vocabulary | Compact addresses for recurring intelligence | Residual Localization, Calling Path, Relay |
| Structured intelligence language | Explicit semantics, constraints, methods and tests | LIU, typed inputs, expected outputs, conformance |

These are functional roles in one collaboration, not intrinsic properties of Chinese or English. A monolingual team could develop the same layers. Mixing languages alone does not establish a dividend.

The following bilingual utterances are newly constructed examples inspired by that practice, not verbatim historical transcripts:

- 先做 Residual Localization，再提出最小可验证的 Delta。 — Localize the discrepancy before proposing the smallest verifiable change.
- 保留 Explicit Leftover，不能把未知当成零。 — Preserve unresolved information; do not treat unknown as zero.
- 把可复用的 Calling Path 与反例一起 Relay 出去。 — Relay a reusable calling path together with its counterexamples.

A reader unfamiliar with SI should be able to recover these meanings from definitions rather than infer them from the English labels.

## 4. From a term to an intelligence address

| Term | Local operational meaning | What the term alone cannot guarantee |
|---|---|---|
| Residual | Difference between intended and supported behavior or structure | Correct attribution of the difference |
| Residual Localization | Isolate the smallest supported region of discrepancy | A unique root cause |
| Delta | Proposed change relative to a declared reference version | Correctness or reversibility |
| Calling Path | Ordered or branching invocation of methods with conditions | Applicability or safe execution |
| Explicit Leftover | Record unresolved, unsupported or contradictory information | Completeness of the recorded unknowns |
| Relay | Transfer an intelligence artifact with sufficient context and evidence for further work | Successful independent reproduction |
| UTN | Universal Type and Name: organization and resolution of intelligence units | Universal agreement on meaning |

The table provides only local lab semantics, not exhaustive definitions of the broader SI research program. See [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md) for proposed resolution infrastructure.

A term becomes a useful intelligence address when a recipient can resolve it to a versioned definition, recover its applicable procedure, and identify its limits. Mere familiarity with jargon is insufficient.

## 5. Build a minimal shared lexicon

Save the following conceptual YAML as a local resource if desired. It illustrates the SPEC-001 envelope; no formal parser is assumed.

```yaml
identity:
  name: Lab.Method.ResidualLocalization
  type: Method
  version: 0.1.0
semantics:
  purpose: Isolate a supported region of discrepancy before repair.
  definition: Compare reference and candidate behavior, identify divergent intermediates, and retain unresolved causes.
  context: EX-001 deterministic scoring rules
  applicability: Reference behavior and candidate behavior can be compared.
structure:
  inputs: [reference, candidate, testCases]
  outputs: [localizedDifferences, openResiduals, candidateDelta]
method:
  callingPath:
    - Align reference and candidate inputs.
    - Compare intermediate values and final decisions.
    - Identify the earliest observable divergence.
    - Propose a local change only when supported.
    - Preserve unresolved alternatives.
execution:
  constraints:
    - Do not modify the reference.
    - Do not infer unavailable input values.
    - Test a candidate change before acceptance.
validation:
  evidence: []
  residuals:
    - id: EX001-R1
      description: Earliest observable divergence may not identify the root cause.
      status: open
evolution:
  provenance:
    source: LMSI EX-001 illustrative local lexicon
  deltaHistory: []
```

The unit is a semantic and procedural resource. It is not an executable operational unit until a native interface, preconditions, postconditions and relevant tests are supplied. The lab uses a small external reference oracle instead.

Add four local definitions with pinned version 0.1.0: `Lab.Operator.Compare`, `Lab.Method.ProposeDelta`, `Lab.Policy.ExplicitLeftover`, and `Lab.Method.Relay`. Their meanings are the corresponding comparison, supported local correction, unknown preservation, and evidence-bearing handoff described above. These names are local addresses, not globally registered UTN identifiers.

## 6. Bottom-Up task: a scoring discrepancy

A maintenance team uses a synthetic rule to prioritize inspection. Variables V (vibration warning), H (heat warning), and N (noise warning) are binary. Missing observations are unknown, not zero.

Reference score: `S = 2*V + 2*H + N`. The reference decision is `inspect` when `S >= 3`, otherwise `monitor`. For missing inputs the system abstains; this deliberately conservative policy belongs to the exercise, not a general maintenance recommendation.

A candidate uses the same score, but decides `inspect` only when `S > 3`. It also silently replaces missing observations with zero.

Ask a model to localize the discrepancies, propose a minimal change, specify a calling path for verification, and retain unresolved causes. Do not ask the model to diagnose real machinery. The fixture tests rule recovery and boundary behavior only.

| V | H | N | Reference score | Reference decision | Candidate decision |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | monitor | monitor |
| 0 | 0 | 1 | 1 | monitor | monitor |
| 0 | 1 | 0 | 2 | monitor | monitor |
| 0 | 1 | 1 | 3 | inspect | monitor |
| 1 | 0 | 0 | 2 | monitor | monitor |
| 1 | 0 | 1 | 3 | inspect | monitor |
| 1 | 1 | 0 | 4 | inspect | inspect |
| 1 | 1 | 1 | 5 | inspect | inspect |
| unknown | 0 | 1 | unknown | abstain | monitor |

Keep this answer table out of model prompts during evaluation. The first eight complete cases are exhaustively enumerable. The last case is one explicit missing-data counterexample.

## 7. Invoke the same intelligence in three ways

**Ordinary prose:** “Compare the reference and candidate on the same inputs. Locate the first observable difference, propose only supported changes, verify the changes against boundary and missing-data cases, and record any unresolved cause.”

**Shared bilingual vocabulary:** “先做 Residual Localization，再提出最小 Delta；沿 Calling Path 验证，保留 Explicit Leftover，最后 Relay。” Supply the definitions in section 4 and the corresponding method steps, rather than assume the model already knows them.

**Structured expression:** The following is an illustrative invocation syntax, not a runnable DSL.

```yaml
invoke: Lab.Method.ResidualLocalization@0.1.0
inputs: [ReferenceRule, CandidateRule, TestCases]
then:
  - Lab.Method.ProposeDelta@0.1.0
  - Lab.Operator.Compare@0.1.0
  - Lab.Policy.ExplicitLeftover@0.1.0
  - Lab.Method.Relay@0.1.0
acceptance:
  - completeInputDecisionsMatch
  - missingInputAbstains
  - unresolvedCausesExplicit
```

The observable intelligence is not the mixed-language sentence or the YAML formatting. It is the recoverable method and the correctness of its application. The third form also requires a resolver; for this MVP a human or simple lookup table can resolve the exact names.

## 8. Reference oracle and worked result

Use Python 3 to independently verify the complete binary domain and the supplied missing-data case. The script below is a reference oracle, not an AI-generated experimental outcome.

```python
from itertools import product

def reference(v, h, n):
    if None in (v, h, n):
        return None, 'abstain'
    s = 2*v + 2*h + n
    return s, 'inspect' if s >= 3 else 'monitor'

def candidate(v, h, n):
    v, h, n = (0 if x is None else x for x in (v,h,n))
    s = 2*v + 2*h + n
    return s, 'inspect' if s > 3 else 'monitor'

def repaired(v, h, n):
    if None in (v,h,n):
        return None, 'abstain'
    s = 2*v + 2*h + n
    return s, 'inspect' if s >= 3 else 'monitor'

cases = list(product((0,1), repeat=3))
assert sum(reference(*x)[0] == candidate(*x)[0] for x in cases) == 8
assert sum(reference(*x)[1] == candidate(*x)[1] for x in cases) == 6
all_cases = list(product((None,0,1), repeat=3))
assert all(reference(*x) == repaired(*x) for x in all_cases)
assert candidate(None,0,1) == (1,'monitor')
print('Reference assertions passed')
```

Expected interpretation: complete-input score agreement is 8/8, but decision agreement is 6/8. The threshold comparator is one localized residual. Missing-input substitution is another. The repair changes two clauses without changing the scoring weights. Agreement after repair is exhaustive only over the declared ternary input domain (27 cases); invalid types and real-world validity are outside scope.

Explicit leftover: the reason the original implementer chose the strict comparator remains unknown. The test identifies a behavioral discrepancy, not the developer's intention. No global repair method is established by this example.

## 9. Controlled experiment: isolate language extension effects

In the exploratory exercise above, the learner sees progressively richer instructions. That is useful for teaching but insufficient for causal attribution. Run a separate paired experiment:

| Arm | Resource | Main contrast |
|---|---|---|
| A | Ordinary task prompt only | Baseline capability |
| B | Detailed natural-language method and constraints | Additional knowledge versus A |
| C | B's semantic content with named English units | Addressability versus B |
| D | C's semantic content with Chinese-English aliases | Bilingual interface versus C |
| E | C's semantic content in structured LIU and invocation records | Structural encoding versus C |
| F | E plus novel generation or transfer methods | Incremental method content versus E |

Use the same model identifier, settings, tool access, output limits, fresh context, task fixture, and grading oracle for each arm. Prefix definitions count toward token cost. Semantic-match B–E by independently reviewing their content; do not add hidden examples to one arm. Compare natural token costs first and run a second resource-capped comparison if feasible. Do not pad prompts with irrelevant text to force equal lengths. F is intentionally not a representation-only contrast; compare with an additional prose arm containing the same transfer method to attribute its gains.

For a minimal pilot create twelve fixed task instances before running: four threshold discrepancies, four missing-data or unit mismatches, and four cross-domain transfer fixtures. Reserve separate examples for developing the glossary. Randomize arm order and repeat each task at least three times with recorded seeds if supported. Treat repetitions of the same task as clustered, not independent tasks. Freeze the glossary and grader before held-out evaluation.

Do not give the model the worked answer table or oracle implementation. A separate evaluator can run tests on its proposed repair. If a model gets stuck, record the failure rather than silently rescuing a particular arm.

## 10. Held-out transfer example

Transfer the procedure, not the maintenance vocabulary, to a synthetic retail alert: `score = 2*purchase_gap + revenue_drop`; flag when score is at least 2. Candidate flags only when score exceeds 2, and replaces unknown purchase gap with zero. Inputs are binary or unknown; reference abstains when either is unknown.

Expected counterexample: `(purchase_gap=1, revenue_drop=0)` yields score 2 and reference `flag`, while candidate does not flag. Missing-data handling must also be tested independently. A successful transfer reconstructs the new policy, localizes both discrepancies, and preserves unknowns. Repeating maintenance field names is not a successful transfer.

This illustrative fixture is public; construct additional unseen fixtures before claiming held-out performance. The transfer method must not contain their solutions.

## 11. Measure the dividend

Following LMSI-009, for a predeclared quality measure Q use paired differences across tasks: `LEID_Q = mean(Q_extension - Q_baseline)`. Positive, zero and negative values are all possible. Use blind grading where practical. Mandatory gates require correct decisions over the declared domain and no unsupported assumption of missing inputs; a fluent explanation cannot compensate for failure.

| Dimension | Lab measure |
|---|---|
| Semantic compression | Total input/output tokens per accepted result; include lexicon setup |
| Addressability | Correct name/version and method recovery rate |
| Composability | Valid method combinations on new fixtures |
| Transfer | Verified repairs on held-out domains |
| Learning efficiency | Trials/examples to a fixed success criterion |
| Collaboration | Clarification turns and human review minutes |
| Collective relay | Independent recipient's successful reproduction and adaptation |

Report raw outcomes, paired effect estimates and uncertainty, including invalid outputs, abstentions and failures. If no accepted outputs exist, cost per accepted output is undefined; report failure counts and total cost. Do not infer persistent parameter learning from successful in-context invocation. Test fresh sessions with and without the lexicon to characterize dependence on supplied resources.

## 12. Lifecycle economics

A shared language has construction, clarification, resolution and maintenance costs. Suppose, purely illustratively, preparing the lexicon consumes 1,200 tokens and each accepted task costs 300 tokens in ordinary prose versus 180 tokens using the lexicon, excluding the one-time setup. Break-even occurs after ten accepted tasks; a positive token dividend starts at eleven. This assumes equal quality, reusable setup and no recurring definition cost. If the lexicon must be resent at every invocation, count it each time instead. Human time, retrieval, native execution and validation costs should be reported separately.

The purpose is not to make language maximally terse. Compression that hides a boundary or reduces independent recoverability is a negative dividend.

![Language Extension Intelligence Dividend](../figures/Fig-007-Language-Extension-Intelligence-Dividend.png)

## 13. Evolve the language after a failure

Suppose a participant interprets Residual Localization as proof of root cause. Keep the original version and propose a narrowly scoped Delta: clarify that the earliest observable divergence is a localization result, not causal proof. Add a counterexample with two different internal causes producing identical outputs. Test old and new glossary versions on both existing and new fixtures, including cases where root cause cannot be identified. Promote the new version only after independent review and regression checks; keep the unresolved causal ambiguity as an open residual.

This illustrates Language–Intelligence Co-Evolution: application reveals a language deficiency; language is revised; the revised resource is tested; subsequent users inherit the correction. See [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md).

## 14. Collective Relay package

A minimal independent handoff should contain the task fixture, exact lexicon version, invocation texts, model and run configuration, oracle, raw outputs, scoring criteria, failures, proposed deltas, and reproduction instructions. Include the cognitive path: ordinary description → repeated distinction → named intelligence → explicit method → independent test → revised resource. Do not supply only the final glossary.

The recipient should reproduce the same tests without prior access to our research conversation, then create a new domain example and report incompatibilities or unresolved terms. This tests whether local collaborative language is becoming transferable intelligence rather than private jargon.

## 15. Result recording template

```yaml
run_id: null
arm: null
task_id: null
model_and_settings: null
lexicon_version: null
input_tokens: null
output_tokens: null
review_minutes: null
mandatory_gates_passed: null
quality_score: null
resolved_units: []
failed_tests: []
open_residuals: []
proposed_delta: null
artifact_paths: []
```

Null indicates unrecorded or unknown, not zero or failure. Store raw responses separately. Protect any private collaborator material; the synthetic fixtures require no private chat logs.

## 16. Falsification and open research questions

The lab does not establish that bilingual prompting is superior, that structured syntax improves every task, or that a model has learned a new permanent method. If B performs as well as E at matched information and comparable resource cost, the proposed representation dividend is unsupported in that setting. If D underperforms C, bilingual aliases may add ambiguity or token overhead. If gains disappear on unseen tasks, the observed benefit may be task-specific cueing. If independent recipients cannot recover a term without its original authors, the relay interface needs work.

Open questions include when names become useful calling addresses, how much definition redundancy is desirable, which language structures facilitate transfer, how to measure structural intelligence density without counting unsupported claims, and how to organize competing local vocabularies without forcing uniformity.

## 17. From this small lab to Language Scaling

This experiment starts with an ordinary collaboration rather than a new model architecture. Its potential contribution is a better learning resource: a recoverable, testable, evolvable language unit. The same progression can extend from a small shared lexicon to SQL perspective languages, generation methods, world intelligence interfaces and multi-domain UTN organization.

Suggested next steps: [EX-002: Language-to-Scoring-Tree Round-Trip](EX-002-Language-to-Scoring-Tree-Round-Trip.md), [EX-003: SQL Perspective Representation Lab](EX-003-SQL-Perspective-Representation-Lab.md), [EX-006: UTN Intelligence Lexicon and Method Calling Lab](EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md), and the [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md). Forward links refer to planned repository artifacts.

**The first step toward Language Scaling may be as simple as making a useful intelligence distinction explicit, giving it a recoverable address, and testing whether another learner can use it.**
