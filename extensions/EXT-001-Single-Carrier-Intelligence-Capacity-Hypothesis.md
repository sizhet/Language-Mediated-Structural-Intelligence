# EXT-001 — Single-Carrier Intelligence Capacity Hypothesis

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research date:** 2026-11-29  
**License:** Apache-2.0  
**Status:** Open research hypothesis; no empirical saturation or impossibility claim

> Do not only scale the learner. Scale the language it learns — and discover where a different computational organization becomes necessary.

## Abstract

The extraordinary breadth of large language models raises two complementary questions: how much heterogeneous intelligence can a common computational carrier recover, and where does that carrier become an inefficient or unreliable means of realizing particular intelligence operations? This extension proposes the Single-Carrier Intelligence Capacity Hypothesis (SCICH), a resource-conditioned research program rather than a universal upper-bound theorem. It distinguishes representational possibility, learned recovery, operational conformance, and effective system capacity. It further distinguishes the capacity of a fixed model from the capacity of a system that extends its language, retrieves methods, or invokes native computation. Language Scaling may move an observed capability frontier without changing model weights; specialized computation may move another frontier by changing the operational organization. The extension proposes falsifiable comparisons, finite counterexamples, measurement protocols, and an incremental architecture for locating these frontiers. No claim is made that Transformers have reached their ultimate capacity or that their numerical representations restrict them to Euclidean intelligence.

**Keywords:** single carrier, capacity frontier, Language Scaling, structural intelligence, computational carrier, native computation, LEID, conformance, residual, LLM NX.

## 1. Reader cognitive transition: the apparent paradox

Start with the familiar explanation of an LLM: tokens are represented numerically, contextual transformations are learned, and a sequence is generated. Now consider the same model discussing a graph, explaining a mathematical proof, designing a database query, or recommending a diagnostic procedure. Why can one carrier support such different target structures?

A master mechanic can describe a fault investigation without reproducing the physical machine. The description may communicate a sequence of tests, conditional branches, comparative measurements, and rules for escalating uncertainty. The apprentice can recover these structures from language. Yet reading the description is not equivalent to performing the tests, and performing the tests is not equivalent to verifying the causal diagnosis.

The same distinction helps explain both the breadth and the limits of LLMs. Human language already carries accumulated intelligence across many domains. A general learner can recover a considerable portion of that intelligence without implementing every domain's native operations in a dedicated module.

The research question is therefore not whether a numerical carrier can encode a graph or a rule. It is whether a particular learned carrier can recover, operate, verify, and evolve such structures with adequate fidelity and affordable resources.

## 2. What counts as a single carrier?

We use *carrier* as an architectural and experimental designation, not as a claim about the geometry of cognition. The three roles defined in [LMSI-002](../papers/LMSI-002-Computational-Carrier-and-Target-Intelligence-Spaces.md) are computational carrier, language representation, and target intelligence structure.

For a controlled experiment, a single-carrier condition consists of one specified model checkpoint, tokenizer, inference configuration, and bounded context and generation budget. Its outputs may describe algorithms or programs, but external execution is excluded from the pure-carrier condition. Multiple internal attention heads, layers, or experts do not automatically constitute multiple carriers under this operational definition.

A model with retrieval, a database, a solver, or a simulator is a different system condition. Retrieval changes the information interface; a solver changes the available operational organization. Neither should be silently counted as an increase in the intrinsic capability of the unchanged checkpoint.

![Computational carrier and intelligence spaces](../figures/Fig-001-Computational-Carrier-and-Intelligence-Spaces.png)

*The containing relations in the figure are conceptual.*
*Planned figure reference: carrier and target intelligence spaces are distinct analytical roles.*

## 3. Hypothesis and its scope

**SCICH:** For a specified carrier, language resource, task distribution, resource budget, and conformance requirement, there may exist task families for which reliable intelligence realization encounters a persistent practical frontier. Changing the language representation, method resources, or operational organization may shift that frontier by different amounts and at different costs.

The hypothesis has three independently testable components:

- **H-SC1 — Resource-conditioned frontier:** increasing task complexity under fixed budgets may expose persistent failures in structural recovery or operational conformance.
- **H-SC2 — Language-mediated frontier shift:** information-matched structured language or method language may improve the frontier of an unchanged carrier relative to a prose baseline.
- **H-SC3 — Organizational frontier shift:** for some operations, native execution or a specialized representation may achieve a better cost–conformance trade-off than additional carrier-only inference.

None entails the others. A carrier can benefit from a new language without exhibiting a measured plateau. A native engine can improve exact execution without improving semantic recovery. A plateau can disappear when training, decoding, or task formulation changes.

The stronger proposition that a whole architecture family is approaching its ultimate capacity remains an open question. This extension supplies no evidence for that proposition.

## 4. Four meanings of capacity

| Capacity | Question | Appropriate evidence |
|---|---|---|
| Representational | Can a structure be encoded at all? | Explicit encoding and decoding construction |
| Learned recovery | Can the model recover the intended structure from its input? | Held-out structural reconstruction tests |
| Operational | Can the model realize the required operations correctly? | Independent execution and conformance tests |
| Effective system | Can the configured system solve tasks reliably within budget? | End-to-end outcomes and lifecycle costs |

A finite graph can be serialized into tokens. That does not establish reliable graph reasoning by a given checkpoint. A model may produce a correct SQL query without being able to evaluate it mentally on a large database. A system may execute the query correctly while having selected the wrong perspective.

These are distinct residuals, not interchangeable measurements of intelligence. In particular, a tool-assisted improvement should be attributed to the configured system unless a separate carrier-only evaluation establishes a model-level improvement.

## 5. A measurable capacity frontier

Let M denote a fixed checkpoint, L its available language resources, O its permitted operational interfaces, B a vector of resource limits, and D(n) a task distribution indexed by complexity n. Complexity must be defined for each family: graph size, path depth, rule count, dependency width, or state-transition horizon are possible axes.

Define Q(M,L,O,B,D(n)) as a vector of measured outcomes: semantic recovery, structural fidelity, operational correctness, verification, abstention quality, and cost. Let A be a preregistered acceptance region including mandatory conformance gates.

For a finite tested grid G, define the observed prefix frontier as the largest n in G for which every tested complexity level up to n satisfies A. Report the full performance curve as well; the prefix convention must not hide later recoveries or nonmonotonic behavior. If no tested level passes, report no observed passing frontier. If all pass, report a right-censored frontier, not a demonstrated upper bound.

Use uncertainty intervals and independent task samples. A frontier estimate is conditional on the chosen distribution and budget. It is not a scalar measure of general intelligence, and it cannot be extrapolated to untested sizes without additional assumptions.

## 6. Why the Euclidean explanation is insufficient

Embeddings and activations commonly occupy finite-dimensional numerical coordinate spaces. However, Transformer computation includes contextual transformations, attention, nonlinear layers, and decoding. It is not simply a nearest-neighbor lookup in a fixed Euclidean metric.

Moreover, a numerical encoding can represent non-geometric structures. A Boolean expression, adjacency matrix, or state-transition table can be encoded numerically without making its native operations equivalent to geometric distance.

The relevant distinction is between the carrier's computational implementation and the target's correctness criteria. The hypothesis concerns practical realization of those criteria. It does not infer an architectural impossibility from the carrier's coordinate representation.

Likewise, formal expressivity or computational universality results under idealized assumptions do not establish learnability, finite-budget reliability, or the behavior of a deployed checkpoint. A theorem about a model class and an empirical test of a trained model answer different questions.

## 7. Language Scaling as a frontier-shifting intervention

Natural language can express methods, but it often leaves scope, granularity, defaults, and stopping conditions implicit. An artificial intelligence language can expose these distinctions directly. Consider the difference between an instruction to compare recent performance with a baseline and a typed expression specifying the subject, metric, exposure, baseline, missing-value policy, and comparison operator.

If both descriptions convey the same information, the structured expression may still reduce the work needed to recover the intended structure. If the structured version adds a method or constraint absent from prose, the benefit must instead be attributed partly to additional intelligence content.

Language Scaling thus has at least two experimentally separable interventions: representation improvement and intelligence-resource enrichment. The latter includes generation methods, validation procedures, counterexamples, and evolution rules.

The Language Extension Intelligence Dividend (LEID) should be reported as a vector of outcome and cost differences at fixed model configuration, not as an unqualified multiplier. See [LMSI-009](../papers/LMSI-009-Language-Extension-Intelligence-Dividend.md) and [LMSI-011](../papers/LMSI-011-LLM-NX-and-Intelligence-Oriented-Language-Scaling.md).

## 8. Finite counterexample: recovery is not execution

Consider a directed graph whose edges are A→B, B→C, and C→A. A fourth node D has no edges. A correct linguistic description can encode the entire graph, yet a reachability answer requires respecting direction, cycles, and termination. Under reflexive reachability, A reaches itself; A does not reach D. Under positive-length reachability, A still reaches itself through the cycle, while D does not reach itself.

A single omitted convention changes the expected result without changing the graph. The first residual is semantic. A second residual may arise when an algorithm fails to terminate on a cycle. The latter is operational.

The following standalone fixture verifies a native breadth-first reachability method against an independent Boolean transitive-closure oracle for every directed graph on three labeled nodes, including self-loops. Both implement reflexive reachability. This finite test establishes agreement on the enumerated domain only; it does not test an LLM or prove a carrier limit.

```python
from itertools import product
from collections import deque

N = 3

def native(edges, source):
    seen = {source}
    queue = deque([source])
    while queue:
        u = queue.popleft()
        for a, b in edges:
            if a == u and b not in seen:
                seen.add(b)
                queue.append(b)
    return seen

def oracle(edges):
    r = [[i == j or (i, j) in edges for j in range(N)]
         for i in range(N)]
    for k in range(N):
        for i in range(N):
            for j in range(N):
                r[i][j] = r[i][j] or (r[i][k] and r[k][j])
    return r

checks = 0
for bits in product((0, 1), repeat=N*N):
    edges = {(i, j) for i in range(N) for j in range(N)
             if bits[i*N+j]}
    r = oracle(edges)
    for s in range(N):
        assert native(edges, s) == {j for j in range(N) if r[s][j]}
        checks += 1
assert checks == 1536
print(f'{checks} source-level comparisons passed')
```

The experiment provides a small conformance reference for future carrier-only and tool-assisted comparisons. It is intentionally not a benchmark of general graph intelligence.

## 9. Controlled experimental arms

| Arm | Intervention | Attribution target |
|---|---|---|
| A | Ordinary prose, fixed checkpoint | Reference behavior |
| B | Detailed prose with all required conventions | Additional information |
| C | Information-matched typed structural language | Representation effect, C versus B |
| D | C plus explicit method-generation resources | Method-resource effect, D versus C |
| E | D plus UTN resolution and native execution | System organization effect, E versus D |
| F | Larger or differently trained carrier, B-equivalent information | Carrier change, F versus B |

Use identical held-out task instances, randomize presentation order, and isolate sessions. Where possible match context and inference budgets; where matching is impossible, report actual token, latency, tool, and compute costs. For C versus B, independently audit semantic equivalence rather than assuming that equal token counts imply equal information.

Include a tool-only baseline with an already resolved structure to measure the execution ceiling separately from language recovery. Include a shuffled-label or unfamiliar-syntax control to investigate whether apparent benefits depend on pretrained familiarity with the chosen notation.

## 10. Task families and stress dimensions

Begin with small reproducible tasks rather than a broad intelligence leaderboard.

| Family | Complexity axis | Critical conformance gate |
|---|---|---|
| Scoring tree | Depth and branching | Boundary operators and unknown policy |
| SQL perspective | Join count and grouping complexity | Correct grain, coverage, and baseline |
| Directed graph | Nodes, density, and cycles | Exact reachability and termination |
| Rule system | Rule depth and conflicting evidence | No unsupported conclusion |
| Dynamic world | Horizon and hidden-state uncertainty | Constraint preservation and calibrated uncertainty |
| Method generation | Novel schema and transfer distance | Applicability and independently verified output |

Use the fixtures in EX-002 through EX-008 as starting points, not as evidence of comparative LLM performance. Extend each with held-out structures, adversarial near-misses, and cases where the correct result is UNKNOWN or a request for missing evidence.

## 11. Measurement and falsification

Preregister acceptance thresholds, sample sizes, task generators, budget limits, and analysis before running comparisons. For each family report exact-match conformance, structural error classes, unsupported assertions, appropriate abstentions, cost per accepted result, and performance versus complexity. Do not allow a high average score to compensate for a mandatory gate violation.

H-SC1 loses support in the tested regime if apparent saturation disappears under a better prompt, more suitable decoding, or increased budget within the declared regime. H-SC2 loses support if information-matched prose performs as well as or better than structured language after costs and uncertainty are accounted for. H-SC3 loses support if the native interface adds cost without improving the relevant reliability frontier, or if carrier-only computation matches it at comparable cost.

A failed intervention is a useful residual. It may indicate that the language is difficult to learn, the resolver is brittle, the task is poorly specified, or the original carrier already performs sufficiently well. Report such outcomes rather than selecting only successful tasks.

## 12. Residual localization and competing explanations

A measured failure can originate in insufficient input information, ambiguous semantics, tokenization, retrieval, learned recovery, algorithm selection, execution, verification, or resource exhaustion. These explanations can coexist.

Use a staged diagnostic path: supply an unambiguous reference structure; then supply the correct method; then supply a native execution interface; then independently verify the result. The earliest intervention that repairs a failure identifies a candidate localization, not necessarily a unique causal explanation. Ablate interventions and test interactions to refine attribution.

Keep unresolved cases in an Explicit Leftover registry. Record the task, checkpoint, representation, budget, observed output, oracle, candidate explanations, and next discriminating experiment. This converts a capacity failure into a resource for Method Learning rather than merely a negative benchmark score.

## 13. Multi-plane organization and LLM NX

The appropriate response to a localized frontier need not be replacement of the general carrier. A system may retain the LLM for language-mediated recovery, hypothesis generation, and method proposal while invoking specialized structures for graph traversal, SQL, exact arithmetic, or simulation.

UTN can organize the interfaces as addressable intelligence units. A method unit should declare its type, version, inputs, applicability, native interface, verification contract, and residual policy. A name alone does not supply the capability. See [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md).

LLM NX denotes conceptual capability extensions, not measured X-fold improvements. A richer language can be used through context, retrieval, or training; a new operational plane can be added through a validated interface. These are distinct changes and should be evaluated separately.

The strategic principle is incremental: preserve the useful intelligence already accessible through the carrier, add the smallest justified extension, verify it, and return the verified structure and method to the language resource.

## 14. World intelligence and the cost of replacement

A language model can inherit descriptions of physical constraints, experimental methods, and world entities. That inheritance does not guarantee accurate dynamics or grounding. A simulator or sensor-driven model may be essential for particular tasks.

The Single-Carrier hypothesis therefore does not establish that an independent world-model route is inferior. It motivates comparing inheritance plus selective native modeling against alternative learning routes at matched objectives, evidence, and lifecycle budgets. Count data collection, training, integration, validation, and maintenance, not merely inference tokens.

For tasks requiring continuous control, high-frequency feedback, or precise physical predictions, specialized carriers may offer substantial advantages. For tasks involving explanation, planning, or cross-domain method selection, language-mediated intelligence may offer a different advantage. A world model ecology can exploit both, subject to explicit verification. See [LMSI-013](../papers/LMSI-013-Selective-World-Modeling-and-World-Model-Ecology.md).

## 15. MVP roadmap and relay package

Phase 1: reproduce the finite native fixture and establish independent reference outputs for scoring trees, SQL, and graphs. Phase 2: run arms A–C on one frozen checkpoint and localize failures. Phase 3: add method resources and UTN/native interfaces with separate ablations. Phase 4: compare alternative carriers and budgets on the same held-out families. Phase 5: relay validated language units, methods, and unresolved cases into the next experiment.

The relay package should contain a versioned task generator, exact model and inference configuration, language variants, semantic-equivalence audit, raw outputs, oracle implementation, evaluation script, cost ledger, failure taxonomy, and preregistration. Preserve negative results and the cognitive path that motivated each intervention. Do not include private data or credentials.

A successful first MVP need not demonstrate saturation. A reproducible finding that one structural representation changes one conformance frontier at known cost is already a useful result.

## 16. Open research questions

- How much apparent carrier limitation is actually a language-representation residual?
- Which intelligence structures benefit from a second organizational plane, and which are adequately realized within the original carrier?
- Can method-generation language shift a frontier more effectively than additional examples of completed solutions?
- How should confidence, critical conformance, and resource constraints be combined without hiding failures?
- Can a learned system discover its own operational residuals and select appropriate native interfaces reliably?
- When does the cost of maintaining a language extension exceed its LEID?
- How can frontier observations transfer across checkpoints without assuming architectural equivalence?

These questions are deliberately open. They invite comparative research rather than a commitment to one architecture as the final form of intelligence.

## 17. Conclusion

The Single-Carrier Intelligence Capacity Hypothesis reframes a possible limitation as a research opportunity. It separates what a carrier can encode, what a trained learner can recover, what an operation can realize, and what a configured system can verify within a budget.

Language Scaling provides a way to test whether better intelligence resources can extend an unchanged learner's effective capability. Native structural computation provides another way to test whether a different operational organization is warranted. Neither direction requires prematurely declaring the existing carrier exhausted.

**Do not confuse a carrier's observed frontier with the ultimate boundary of intelligence. Improve the language, localize the residual, and change the organization when evidence justifies it.**

### Repository connections

- [LMSI-002 — Computational Carrier and Target Intelligence Spaces](../papers/LMSI-002-Computational-Carrier-and-Target-Intelligence-Spaces.md)
- [LMSI-006 — Language Intelligence Boundaries and Residuals](../papers/LMSI-006-Language-Intelligence-Boundaries-and-Residuals.md)
- [SPEC-006 — Language Structure Round Trip and Conformance](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md)
- [EX-005 — Graph and Trajectory Perspective Residual Lab](../examples/EX-005-Graph-and-Trajectory-Perspective-Residual-Lab.md)
- [EXT-002 — Structural Completeness Threshold and Emergence](EXT-002-Structural-Completeness-Threshold-and-Emergence.md) (planned companion)

**Evidence boundary:** The finite fixture is a deterministic algorithm-conformance test. All comparative carrier, Language Scaling, and saturation claims remain hypotheses pending controlled experiments.
