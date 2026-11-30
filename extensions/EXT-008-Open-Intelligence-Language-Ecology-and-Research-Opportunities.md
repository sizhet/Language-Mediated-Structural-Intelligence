# EXT-008 — Open Intelligence Language Ecology and Research Opportunities

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Status:** Strategic research extension; proposed ecology and executable synthetic demonstration  
**License:** Apache-2.0

> Do not only scale the learner. Scale the language it learns — and open the growth of that language to collective intelligence.

## 1. Motivation: a new entry point into AI research

Most discussions of AI scaling emphasize the resources required to train a more capable learner. Yet the intelligence available to a learner also depends on the structures, methods, and distinctions encoded in its learning resources. A domain expert who can articulate a previously implicit method may contribute a useful intelligence resource without training a foundation model.

Language Scaling proposes that the learned language itself become an engineering variable. An extension might be a single precise operator, a perspective vocabulary, a method-generation grammar, or an interface to a native simulator. The contribution need not be a complete new language. Its value lies in the intelligence that another learner can recover, execute, verify, and extend.

This extension explores an open ecology of such contributions. It does not predict that every artificial language will be useful, nor that participation guarantees employment or research recognition. It proposes a comparatively accessible experimental entry point whose value must be demonstrated through reproducible results.

## 2. Cognitive transition: from users of language to designers of intelligence resources

Consider an analyst who repeatedly writes SQL queries to investigate regional revenue. The analyst knows how to change baselines, decompose totals, reverse a comparison, and investigate missing coverage. Much of this intelligence is absent from the final query. An LLM trained on queries may recover some of it implicitly, but the analyst can also explicitly encode the method that generates the queries.

A second contributor can provide a counterexample: a decomposition fails when categories overlap. A third can supply a native checker. A fourth can test the same method in mechanical diagnostics. Together they produce a learning resource that is more than a collection of successful examples.

The transition is from asking how to use an existing learner to asking what intelligence should be made available for learning. The bilingual SI research example in [EX-001](../examples/EX-001-Bilingual-SI-Research-as-Language-Extension.md) illustrates an early, informal form of this transition. Its apparent collaboration benefits remain observational rather than controlled evidence of model learning.

## 3. Open Intelligence Language Ecology (OILE)

OILE is a proposed federation of independently growing intelligence languages, lexicons, methods, native execution interfaces, test suites, and relay packages. Its organizing unit is a contribution with explicit semantics and evidence, not a centrally mandated grammar.

An ecology may contain natural-language explanations, controlled natural language, SQL perspective languages, world-state languages, and domain-specific symbolic representations. These resources may coexist at different levels of maturity. Their relationships may include equivalence, refinement, partial overlap, incompatibility, and unresolved mapping.

Universal Type and Name (UTN) provides a candidate addressing and organization layer; it does not require all contributors to adopt identical definitions. The design follows [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md) and [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md).

![Language–intelligence co-evolution](../figures/Fig-012-Language-Intelligence-Co-Evolution.png)

## 4. The open ecology hypothesis

Under matched task requirements and declared lifecycle budgets, a federated collection of independently validated language and method contributions may yield greater reusable intelligence than isolated development of task-specific prompts or monolithic language design.

The hypothesis is conditional. Coordination, incompatibility, duplicated work, verification, and maintenance may outweigh reuse benefits. A centralized approach may be preferable for tightly coupled or safety-critical systems. Openness is an organizational intervention, not evidence of correctness.

The unit of evaluation is verified capability available to a new contributor, including the cost of recovering its semantics and satisfying its prerequisites. Counts of repositories, contributors, vocabulary entries, or generated tokens are not substitutes for this outcome.

## 5. Contribution families and entry points

| Contribution | Example | Minimal acceptance evidence |
|---|---|---|
| Structural vocabulary | A distinction between missing and zero observations | Definitions and discriminating cases |
| Representation language | SQL perspective definition | Round-trip recovery test |
| Generation method | Change baseline or granularity | Valid and rejected generated candidates |
| Native interface | Typed aggregation operator | Independent execution oracle |
| UTN mapping | Cross-domain signed difference | Units, applicability and mapping tests |
| World intelligence | Local state-transition model | Held-out observations and residuals |
| Verification resource | Boundary counterexample | Reproducible failure and expected result |
| Cognitive relay | Explanation of a method discovery | Recoverable rationale and open questions |

A contributor can begin with one family. A language designer need not also be a simulator developer, and a domain expert need not implement a distributed registry. A negative result can be a valuable contribution when it prevents repeated mistakes.

## 6. Participation and division of research labor

An individual working with an LLM can document a domain distinction, construct a small fixture, and compare ordinary prose with a structured representation. A domain expert can specify operational semantics and challenge implausible outputs. A small engineering team can implement a parser, resolver, or benchmark. Larger organizations can investigate tokenization, continued pretraining, fine-tuning, and the interaction of language design with model architecture.

Independent reviewers and maintainers are equally important. Their work includes reproducing experiments, identifying hidden assumptions, testing mappings, and rejecting unsafe or incompatible changes. LLMs can assist in all these roles, but generated proposals are not independent evidence merely because they come from a different prompt or model.

This division of labor makes entry possible at modest scale while leaving substantial research depth. A credible portfolio may demonstrate useful skills to prospective employers, but career outcomes depend on many factors outside the ecology.

## 7. Three intelligence value channels

A validated SI method may contribute through three distinct channels:

1. **Native Computation:** an executable operator or method with declared input and output contracts.
2. **Language-Mediated Learning:** a representation of its semantics, applicability, generation procedure, and failure modes that a learner can recover.
3. **UTN-Based Relay:** a versioned identity through which the method can be discovered, composed, transferred, and evolved.

The channels should be evaluated separately. A correct implementation may have an inadequate explanation; a clear explanation may not have a reliable implementation; a registered name may point to an obsolete or unverified method. Their integration is an engineering objective rather than an automatic consequence of publication.

## 8. Contribution envelope and cognitive relay

The following illustrative manifest is a compact index into a full LIU and Collective Relay Package. It is not a replacement for the normative fields in SPEC-001 and SPEC-008.

```yaml
identity: Method.Perspective.ChangeBaseline@1.0.0
status: candidate
purpose: compare an object against an alternative reference
requires:
  - comparable_metric
  - compatible_units
  - baseline_coverage
artifacts:
  semantics: definition.md
  implementation: baseline.py
  verification: independent_tests.py
  cognitive_path: discovery.md
  residuals: open-residuals.md
provenance: contributor-declared
license: Apache-2.0
```

The cognitive path should explain the initial problem, the residual that motivated the extension, rejected alternatives, the decisive example, and the remaining uncertainty. This follows the Reader Cognitive Relay Path of LMSI: continuity before novelty, residual before solution, example before abstraction, cognitive transition before terminology, and invitation before closure.

## 9. Federation, competition and governance

A minimal federation can be implemented using repositories, immutable version references, a manifest index, and independent test runners. Contributors may retain competing definitions under separate namespaces. A mapping must state its scope and direction; shared terminology alone does not establish equivalence.

Promotion follows the LIER sequence: Inherit, Localize, Propose, Organize, Execute, Verify, Evolve, Relay. Candidates remain distinguishable from validated releases. A change to an operator's semantics requires a new version and regression tests. Conflicting definitions must not be silently overwritten. Unresolved mappings remain Explicit Leftover.

Native execution must be separately authorized and sandboxed where appropriate. Untrusted language resources may contain malicious instructions, unsafe code, poisoned examples, or sensitive data. Provenance, licensing, access control, dependency review, and independent evidence are part of the cost of an open ecology. Publication must not expose private data or imply that a synthetic test establishes real-world safety.

## 10. Bottom-Up lab: federated reuse with a conflicting contribution

A synthetic registry contains a signed-difference method and a coverage-check method. Two domain packages, retail and maintenance, depend on the same signed-difference identity. A competing contributor proposes an incompatible absolute-difference implementation under the same version. The registry rejects the collision; a separately named absolute-difference method remains eligible for its own task.

The example tests identity preservation, cross-domain reuse, unknown-value handling, and independent arithmetic conformance. It also illustrates why adding contributions is not necessarily equivalent to adding verified intelligence.

```python
from itertools import product
from fractions import Fraction

registry = {}

def register(key, semantic_id, fn):
    if key in registry:
        return False  # immutable version: no overwrite
    registry[key] = (semantic_id, fn)
    return True

def signed(base, current):
    if base is None or current is None:
        return None
    return current - base

def absolute(base, current):
    result = signed(base, current)
    return None if result is None else abs(result)

key = 'Method.SignedDifference@1.0.0'
assert register(key, 'current-minus-baseline', signed)
assert not register(key, 'absolute-difference', absolute)
assert register('Method.AbsoluteDifference@1.0.0',
                'absolute-difference', absolute)
assert registry[key][0] == 'current-minus-baseline'

# Domain bindings are intentionally explicit and unit-preserving.
for domain, base, current, unit, expected in [
    ('retail', 100, 80, 'USD', -20),
    ('maintenance', 3, 4, 'mm/s', 1),
]:
    assert registry[key][1](base, current) == expected
    assert unit in {'USD', 'mm/s'}

# Independent oracle uses additive inversion, not the candidate function.
values = [None, -2, -1, 0, 1, 2]
checks = 0
for base, current in product(values, repeat=2):
    actual = registry[key][1](base, current)
    if base is None or current is None:
        assert actual is None
    else:
        candidates = [d for d in range(-4, 5)
                      if Fraction(base) + d == Fraction(current)]
        assert len(candidates) == 1 and actual == candidates[0]
    checks += 1
print('Differential cases:', checks)

# Synthetic lifecycle cost: isolated vs shared development.
# Shared setup includes registry, documentation and independent tests.
# Integration is charged separately for each consumer.
def isolated(n):
    return 12 * n

def shared(n):
    return 30 + 5 * n

for n in range(1, 101):
    assert (isolated(n) > shared(n)) == (n >= 5)
print('Cost cases: 100; first positive dividend: 5 consumers')
```

## 11. Interpretation and limits of the demonstration

The reference oracle enumerates possible signed differences over a finite integer domain. Missing inputs remain unknown rather than being converted to zero. The two domain bindings illustrate reuse of an arithmetic contract; they do not establish equivalence between revenue and vibration intelligence. Unit validation here is only a fixture check, not a general dimensional-analysis engine.

The synthetic cost model charges 12 units per isolated implementation, 30 units of shared setup, and 5 units per consumer. The dividend is positive from the fifth consumer onward. At four consumers, isolated cost is 48 and shared cost is 50; at five, the costs are 60 and 55. If integration costs rise to 12 or more, no positive dividend occurs under these assumptions.

This is a deliberately small demonstration of the evaluation logic. It is not evidence of actual LLM learning, distributed registry performance, or the economics of open-source development. The registry does not authenticate contributors, resolve dependencies, or execute arbitrary uploaded code.

## 12. Research opportunities

A first research program can focus on **language design**: compare equivalent prose and structured representations, discover recurring intelligence patterns, and measure recoverability under fixed model budgets. A second can focus on **method languages**: encode generation operators, applicability, counterexamples, and verification methods, then test transfer to held-out tasks.

A third program can investigate **organization intelligence**: UTN resolution, competing types, cross-plane search, and granularity relay. A fourth can investigate **native integration**: SQL, graph algorithms, simulation, and world-model feedback. A fifth can study **collective evolution**: contributor incentives, version conflicts, evidence quality, and whether relay packages actually reduce the cost of independent reproduction.

These programs can begin independently and converge through shared tests rather than a compulsory global language. Related areas include DSLs, controlled natural languages, semantic web and ontologies, program synthesis, tool learning, open-source software, and scientific reproducibility. A systematic literature comparison is still required before claiming novelty relative to these fields.

## 13. Controlled experiments and attribution

Use a frozen base model, held-out tasks, documented context and tool budgets, and independent evaluation. Compare six arms:

| Arm | Resource configuration |
|---|---|
| A | Ordinary natural language and task examples |
| B | Information-matched detailed prose |
| C | Explicit intelligence representation language |
| D | C plus method-generation language |
| E | D plus UTN resolution and native verification |
| F | E plus independently reviewed contributions and versioned relay packages |

The B–C comparison isolates representation effects more closely than A–C. D–C tests the added method resource, not merely syntax. F–E tests the combined collective relay intervention; further ablations must separate additional information, reviewer labor, and organization effects. Record all resource construction costs and report failures, abstentions, and critical conformance separately from aggregate scores.

Evaluate structural recovery, operational fidelity, held-out method transfer, reproduction time, maintenance cost, and the number of independently validated novel capabilities. Prevent leakage by freezing test sets before contribution review and separating generators from evaluators. Report uncertainty across tasks and models rather than selecting only successful demonstrations.

## 14. Falsifiable hypotheses

**H-OILE-1 — Reusable intelligence dividend.** Shared validated language resources reduce lifecycle cost at matched capability after sufficient reuse. Reject or narrow the hypothesis if integration and maintenance costs consistently exceed savings.

**H-OILE-2 — Collective residual discovery.** Independent contributors identify more consequential residuals than a matched-budget isolated team. Reject if the additional reports are mostly duplicates, false positives, or lower-value findings.

**H-OILE-3 — Cognitive relay and transfer.** A package containing the discovery path, method contract, counterexamples, and tests improves independent recovery or transfer compared with an information-matched final-result package. Reject if no reproducible improvement appears or the extra recovery cost outweighs the benefit.

All three are proposals, not established empirical findings. A successful finite arithmetic test cannot establish any of them.

## 15. MVP roadmap

Phase 1: publish a small language unit, native implementation, and independent tests using the existing LMSI examples. Phase 2: invite a second contributor to reproduce the result without relying on the original conversation. Phase 3: accept a competing extension or counterexample under a separate versioned identity and run regression tests. Phase 4: transfer the method to a held-out domain and document all unresolved applicability conditions. Phase 5: compare isolated and shared workflows at matched capability and cost, then publish the complete relay package, including negative results.

Each phase should produce a usable artifact even if later phases fail. Avoid building a large registry before demonstrating that a small shared resource creates measurable value. The first milestone is independent reproduction, not autonomous language evolution.

## 16. Open residuals and collective relay invitation

How should competing language definitions be ranked without suppressing minority but useful perspectives? Which organizational planes improve discovery enough to justify their maintenance? How can contributors distinguish genuine method transfer from superficial analogy? What evidence is sufficient for promotion in domains where experiments are expensive or unsafe? How should licenses and provenance be propagated through derived language resources? How can an ecology preserve the cognitive path without disclosing private information?

These questions are deliberate research openings. Contributors are invited to start with a problem they understand well, identify one intelligence residual, express a candidate extension, and provide a test that could prove it wrong. A small, independently reproducible contribution is preferable to a broad unverified claim.

See [RELAY-INVITATION](../RELAY-INVITATION.md), [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md), and [EX-008](../examples/EX-008-Language-Intelligence-Co-Evolution-Lab.md). The planned repository figure and invitation links are retained for integration with the complete release.

## 17. Conclusion

Language Scaling opens a complementary direction to scaling the learner. It makes the intelligence encoded in learning resources an object of deliberate design, independent verification, and collective evolution. UTN can organize the growing resources; method languages can make their generation procedures learnable; native computation can test their operational meaning; and world-model feedback can expose their grounding residuals.

The open ecology is not a promise that more language necessarily yields more intelligence. Its ambition is to make each verified intelligence increment available for the next increment, while preserving the evidence and residuals that determine its limits.

**Scale the language. Open the contribution. Verify the intelligence. Relay the method.**
