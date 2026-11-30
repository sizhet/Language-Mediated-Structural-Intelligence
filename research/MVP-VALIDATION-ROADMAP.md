# LMSI — MVP Validation Roadmap

**Language-Mediated Structural Intelligence (LMSI)**  
**Version:** 0.1.0 | **Research date:** 2026-11-29  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Proposed implementation and validation roadmap; no new empirical LLM results.

> Do not only scale the learner. Scale the language it learns.

## 1. Objective and minimum viable research question

Language Scaling proposes that the structural, operational and generative intelligence expressed in a learning resource can be an engineering variable, alongside model capacity, data and compute. The first MVP should test this proposition rather than build an entire intelligence platform. Can a fixed LLM recover a more faithful executable structure, or transfer a more useful method, when given a deliberately engineered language rather than equally informative prose?

The minimum successful research deliverable is a reproducible comparison, including negative results, not a demonstration selected for impressive output. A positive result establishes a local advantage under documented conditions; it does not establish a universal scaling law or prove that the model has acquired new parameters or persistent methods.

The roadmap follows [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), and [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md).

## 2. Engineering principles

- **Bottom-Up:** begin with small executable structures and independently known answers; expand only after a discriminating test.
- **Spec-First:** freeze task semantics, representation contracts, metrics and acceptance gates before evaluation.
- **Conformance Before Runtime:** reject malformed or semantically invalid artifacts before execution; validate outputs independently afterward.
- **Explicit Leftover:** preserve unsupported operators, unresolved names, unknown values, competing interpretations and failed transfers.
- **Low-cost probing:** prefer the cheapest experiment capable of distinguishing competing explanations, not merely the cheapest demonstration.
- **Collective Learning:** publish reproducible fixtures, negative results, cognitive paths and versioned deltas.

Use existing models and ordinary local tools initially. Python, SQLite, JSON or YAML, a small registry and a documented model adapter are sufficient for the first phases. These are implementation choices, not requirements that constrain future language or carrier design.

## 3. Roadmap and decision gates

| Phase | Minimum deliverable | Hypotheses | Gate |
|---|---|---|---|
| 0 — Foundation | Frozen fixtures, oracle, runner and experiment manifest | All | Reproduce deterministic references; reject deliberately invalid artifacts |
| 1 — Language extension | Scoring-tree round trip and bilingual vocabulary experiment | H-001, H-004, H-005 | Estimate structured-language versus matched-prose effect with critical errors reported |
| 2 — Perspective and method language | SQL PRL and PGML transfer benchmark | H-002, H-004, H-005, H-009 | Valid held-out perspectives and transfer; independent SQL and semantic checks |
| 3 — UTN and co-evolution | Versioned registry, resolution and verified delta loop | H-003, H-010 | No silent identity changes; measure lifecycle cost and regression |
| 4 — World intelligence | Selective model proposal, native simulation and grounding | H-007, H-008, H-009 | Comparable held-out accuracy and interaction cost; preserve grounding requirements |
| Parallel track | Component ablations and alternative sufficient structures | H-006 | Distinguish structural thresholds from scoring or measurement artifacts |

A gate is a decision point, not a requirement that the hypothesis be confirmed. A credible null or negative result can complete a phase and redirect the next experiment. Do not promote evidence merely because a phase has ended.

## 4. Phase 0 — Foundation and deterministic reference

Start with EX-002, EX-003 and EX-004, using SPEC-001, SPEC-002, SPEC-003, SPEC-004 and SPEC-006 as contracts. Re-run the existing deterministic examples and extensions. Record the interpreter, dependency versions, source hashes, exact commands and assertion outcomes. Separate authored fixtures from model-generated artifacts.

Build an oracle independently of the candidate parser or model output. For a scoring tree, compute scores and decisions directly from the original definition. For SQL, compare query results with a separate reference calculation and check missing versus zero, join multiplicity, units, time windows and aggregation semantics. A syntactically valid query is not necessarily a valid perspective.

Inject known defects: strict versus inclusive threshold, omitted evidence, overlapping groups, incompatible units, missing values and stale version references. The harness must detect these defects before it is used to measure intelligence gains. Do not expose held-out oracle outputs to the learner or retrieval system.

## 5. Phase 1 — Fixed-model language extension

Use the scoring-tree round-trip lab and the bilingual SI research lab (EX-001 and EX-002). Prepare a source structure, a reviewed natural-language encoding and a structured encoding. Both encodings must communicate the same relevant operators, constraints, examples and uncertainty. Ask the model to reconstruct the structure without access to the original.

The primary outcome is task-level conformance: every critical semantic and operational gate must pass. Report score agreement, decision agreement, operator recovery, abstention, token use and verification effort separately. A threshold error that changes a decision is not compensated by high average score agreement.

Run a small pilot, for example 12–20 distinct task instances across several structure families, with repeated completions where affordable. These counts are planning suggestions, not a powered confirmatory sample. Use the pilot to estimate variance, failure modes and cost; freeze a separate confirmatory set and practical effect threshold before testing it.

**Decision:** if the structured arm improves only formatting, localize the benefit to parsing. If it improves behavior, investigate whether the effect survives unfamiliar operators and information-matched controls. If it loses, examine representation overhead and preserve the result.

## 6. Phase 2 — SQL perspective and generation language

This is the central Bottom-Up Language Scaling experiment. SQL expresses an operation once a perspective is selected. PRL expresses the subject, purpose, object, metric, baseline, constraints, evidence and intended output. PGML expresses how perspectives can be generated, compared, composed and rejected.

Use EX-003 and EX-004. Begin with regional revenue and contribution decomposition; then hold out schemas and transfer the additive contribution method to another domain. Include missing observations, non-additive metrics, overlapping partitions, incompatible units and changes in subject objective. Require explicit abstention or residual reporting when applicability fails.

| Arm | Resource |
|---|---|
| A | Ordinary natural language + SQL |
| B | Detailed natural language, information-matched to C |
| C | Perspective Representation Language |
| D | C + Perspective Generation and Method Language |
| E | D + UTN, native verification and residual feedback |
| F | Strong conventional DSL, code or tool baseline |

Add a prose-method control matched to D, and ablate UTN, verification and feedback separately in E. Keep tool access equal for representation-only contrasts. Run separate information-matched and resource-matched comparisons when token lengths differ. Do not claim D–C isolates language form when D contains additional method information.

Primary outcomes: valid held-out perspective generation and method transfer with all critical gates satisfied. Secondary outcomes: SQL correctness, useful perspective diversity, novelty relative to supplied resources, decision relevance assessed by a blinded rubric, invalid calls, tokens, latency and lifecycle cost. Evaluate generation quality before and after repair separately.

## 7. Phase 3 — UTN and verified co-evolution

Implement a minimal local registry following SPEC-005 and SPEC-008, starting from EX-006 and EX-008. Each Intelligence Language Unit has stable identity, type, version, applicability, calling interface, evidence and explicit residuals. Aliases may be ambiguous; preserve candidates rather than silently resolving them. Pin versions in experiment manifests.

Run at least two controlled evolution rounds: localize a failure, propose a delta, check conformance, evaluate on a development set, freeze a new version and test on an untouched holdout. Keep the old version executable. Record unsuccessful proposals and regression results. Compare with a flat library and a static structured library; include registry construction, lookup, review and maintenance costs.

Do not count a corrected training example as evidence of generalization. Test unseen aliases, new domain bindings, incompatible units, conflicting definitions and old callers. Measure resolution accuracy, ambiguity handling, adaptation effort, regression rate and amortized cost. Multi-plane indexing and Calling–Echoing–Grouping are optional later interventions, not prerequisites for the first registry.

## 8. Phase 4 — Selective world modeling

Use SPEC-007 and EX-007 to construct a small simulated environment with known transition rules and independently observable state. Compare observation-driven model discovery, LLM-assisted prior proposals, structured World Intelligence Language, and a method-language plus native verification condition. Include a strong conventional identification or planning baseline.

Hold out dynamics and environmental changes. Supply misleading inherited priors in a separate condition. Compare at matched prediction and task-success thresholds, not merely by the number of observations. Account for prior-resource preparation, model selection, interaction, simulation, validation and maintenance. Necessary grounding remains a separate cost; language cannot certify an unobserved state.

Test selective modeling against a fuller model under equal task objectives. Include a case where an omitted variable becomes critical. A useful model ecology must support escalation, uncertainty, model replacement and residual-driven refinement, not just cheap local predictions.

The initial experiment is simulated. Physical deployment, safety-critical control and claims about actual world-model training economics require separate validation. EXT-006 and EXT-007 provide cost and strategic comparison frameworks, not measured industry costs.

## 9. Parallel track — Structural completeness

Use EXT-001 and EXT-002 to vary components and interfaces of small intelligence structures. Compare gradual component recovery with task-level capability. Include alternative sufficient configurations, redundant components and continuous outcome metrics. A sharp pass/fail transition induced by the evaluator is not by itself evidence of emergent intelligence. Test whether language interventions shift the observed capability frontier under a fixed resource budget.

## 10. Minimal implementation architecture

```text
Frozen Task Manifest + Language Resources
                 |
        Model / Baseline Adapter
                 |
       Candidate LIU or Structure
                 |
       Parser + Conformance Gate ----> Explicit Leftover
                 |
       Sandboxed Native Execution
                 |
       Independent Oracle / Evaluator
                 |
       Evidence + Cost + Residual Ledger
                 |
       Versioned Delta Proposal (development only)
                 |
       Frozen Next Version + Fresh Holdout
```

Suggested future implementation layout (not files claimed to exist):

```text
implementation/
  README.md
  schemas/       # LIU, task, evidence and residual contracts
  fixtures/      # versioned development and sealed evaluation manifests
  adapters/      # model and conventional baseline adapters
  validators/    # structural and semantic gates
  oracles/       # independent reference calculations
  runners/       # paired experiments and replay
  registry/      # versioned UTN resources
  reports/       # aggregate metrics and redacted reproducibility artifacts
```

Run generated SQL against read-only synthetic databases with time and resource limits. Do not execute arbitrary model-generated Python directly. Use allowlisted operations or isolated execution with no secrets, network or writable production data. Keep provider credentials outside logs and repositories.

## 11. Measurement and evidence contract

Record task ID and family, split, arm, model identifier, sampling settings, resource hashes, prompt and output references, tool calls, conformance decisions, oracle results, failure category, cost, latency, version and provenance. Document unavailable token or compute measurements rather than estimating them as facts.

Pair arms on the same held-out tasks. Treat repeated completions as nested observations, not independent tasks. Report paired effect sizes and uncertainty clustered by task family where appropriate. Freeze the primary outcome, minimum useful effect, sample size and stopping rule after the pilot and before confirmatory testing. Report all arms, exclusions and failures. Do not select the best seed retrospectively.

For cost, retain a vector (tokens, calls, wall time, human review, native compute, maintenance) before applying any declared weighting. Report both marginal and amortized cost. Compare systems at comparable capability and safety gates. Language Extension Intelligence Dividend is a measured difference under these conditions, not a guaranteed positive quantity.

E2 deterministic demonstrations support constructive feasibility. E3 requires controlled empirical evidence for the specific claim; E4 requires independent replication; E5 requires cross-domain empirical validation. A successful harness or synthetic cost calculation does not establish an LLM advantage.

## 12. Resource allocation and stopping rules

For a single researcher plus AI, prioritize one small round-trip benchmark and one SQL method-transfer benchmark. Avoid implementing distributed UTN, training a model, building a general parser or developing a full world simulator before evidence warrants the investment. Reuse existing fixtures and native tools.

Set a monetary and time budget before each pilot. Stop an arm on critical unsafe execution, invalid oracle, leakage or broken information matching; repair the protocol and restart with fresh evaluation tasks. Stop for futility only under a declared rule. Escalate to larger experiments when the estimated effect and uncertainty justify the cost, not because a preferred hypothesis needs confirmation.

## 13. Acceptance checklist and relay package

- [ ] Source fixtures and oracle are independently checked.
- [ ] Critical semantic gates and known negative cases are documented.
- [ ] Information-matched and resource-matched comparisons are distinguished.
- [ ] Model, resource and registry versions are recorded.
- [ ] Held-out task families remain isolated from tuning and feedback.
- [ ] All failures, abstentions and costs are retained.
- [ ] Claim and hypothesis identifiers are mapped to actual evidence.
- [ ] Reproduction instructions and limitations are included.
- [ ] New residuals and competing explanations are registered.

Each completed phase should produce a Relay Package consistent with SPEC-008: manifest, problem, intelligence artifacts, change history, verification, cognitive path, open residuals and reproduction guide. Link the relevant R-001–R-016 entries in the open residual register. Preserve the original and revised definitions, including why a change was proposed and which counterexample motivated it.

## 14. Strategic exit conditions

The first release need not demonstrate all ten hypotheses. A rigorous fixed-model comparison that establishes a local benefit, a null result, or a boundary of Language Scaling is already useful. If structured language does not improve recovery, investigate method resources or native computation rather than expanding syntax indiscriminately. If a conventional DSL wins, inherit it. If native world interaction dominates, invest in grounding. If a new carrier offers better verified capability at acceptable cost, preserve the intelligence resources and migrate.

The roadmap is deliberately open to alternative architectures. Its purpose is to make the next research decision better informed, not to defend an architecture indefinitely.

**Start with a small language. Recover a measurable structure. Transfer a method. Verify the delta. Relay the residual.**
