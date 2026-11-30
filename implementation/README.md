# LMSI — Implementation

**Language-Mediated Structural Intelligence (LMSI)**  
**Version:** 0.1.0 | **Research date:** 2026-11-29  
**Authors:** Sizhe Tan & GPT-Obot | **License:** Apache-2.0

> Do not only scale the learner. Scale the language it learns.

## 1. Purpose and implementation status

This directory is the engineering entry point for Language Scaling: the deliberate improvement of the structural, operational and generative intelligence expressed in resources available to an AI learner. The immediate objective is not to train a new foundation model or construct a universal runtime. It is to determine whether a fixed LLM can recover, execute through native interfaces, and transfer intelligence more effectively when provided with better-designed languages and method descriptions.

This README is a proposed implementation guide. The repository contains specifications and deterministic reference examples, not an integrated production runtime or completed empirical LLM benchmark. Start with the [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md) and [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md).

## 2. Engineering principles

- **Bottom-Up:** start with a small structure, known behavior and a discriminating experiment.
- **Spec-First:** freeze semantics, input contracts, evaluation rules and failure conditions before running the learner.
- **Conformance Before Runtime:** reject invalid bindings, unsupported operations and incompatible constraints before execution.
- **Independent verification:** compare results against an oracle that does not depend on the candidate implementation.
- **Explicit Leftover:** preserve unknowns, unresolved names, failed transfers and competing interpretations rather than silently filling gaps.
- **Collective Learning:** retain reproducible artifacts, negative results, cognitive paths and versioned deltas.

## 3. Proposed minimal architecture

```text
Natural language / artificial intelligence language
                  |
        LLM recovery and generation
                  |
       Candidate LIU / PRL / PGML
                  |
         UTN resolution and binding
                  |
             Conformance gate ----> Rejection / residual
                  |
             Native execution
                  |
        Independent verification
                  |
       Evidence / residual / delta
                  |
       Reviewed language evolution
                  |
         Versioned registry + relay
```

A Language Intelligence Unit (LIU) carries identity, semantics, structure, method, execution, validation and evolution information at the granularity required by its use. Universal Type and Name (UTN) supplies stable addressing and contextual resolution, not a mandatory universal grammar. The LLM proposes candidate artifacts; it does not certify its own correctness. Native engines execute admitted operations; an independent verifier assesses behavior and evidence. A failed gate is a research result, not permission to bypass the contract.

## 4. Specification entry points

| Contract | Engineering responsibility |
|---|---|
| [SPEC-001](../specs/SPEC-001-Language-Intelligence-Unit.md) | LIU identity, semantics and capability profiles |
| [SPEC-002](../specs/SPEC-002-Language-to-Structure-Pattern-Interface.md) | Pattern discovery, recovery and variable binding |
| [SPEC-003](../specs/SPEC-003-Perspective-Representation-Language.md) | Perspective definitions, instances and native plans |
| [SPEC-004](../specs/SPEC-004-Perspective-Generation-and-Method-Language.md) | Perspective transformations and method applicability |
| [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md) | Registry, aliases, versions and resolution |
| [SPEC-006](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md) | Round-trip equivalence and critical gates |
| [SPEC-007](../specs/SPEC-007-World-Intelligence-Language-and-Native-Interfaces.md) | World state, action, feedback and grounding |
| [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md) | Verified evolution and relay packages |

## 5. Incremental implementation phases

| Phase | Minimum deliverable | Decision gate |
|---|---|---|
| 0 | Deterministic fixtures, oracle, runner | Reference cases reproduce; injected defects detected |
| 1 | Fixed-model language extension | Estimate recovery benefit against information-matched prose |
| 2 | SQL perspective and method generation | Validate held-out perspectives, applicability and transfer |
| 3 | UTN and verified evolution | Stable identity, version resolution and regression checks |
| 4 | Selective world modeling | Compare task accuracy, grounding and interaction cost |

Phase completion does not require a positive hypothesis result. A credible negative result can justify stopping or redirecting development. Carrier capacity and structural completeness threshold experiments can proceed in parallel without blocking the first MVP.

## 6. First executable research loop

Use [EX-002](../examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md) as the smallest reference. Encode a scoring tree in natural language and a structured representation with equivalent information. Freeze an independent oracle and held-out cases. Ask the same model to reconstruct each representation, validate the candidate and compare scores and decisions. Include an inclusive-versus-strict threshold mutation and unknown evidence. Record critical failures separately from average agreement.

Then use [EX-003](../examples/EX-003-SQL-Perspective-Representation-Lab.md) and [EX-004](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md). Begin with regional revenue comparisons and additive contribution decomposition. Distinguish missing observations from zero, check grouping and join multiplicity, and reject non-additive or incompatible-unit decompositions. Hold out schemas and transfer the method to a different domain.

Compare ordinary natural language plus SQL (A), detailed information-matched prose (B), PRL (C), PRL plus PGML (D), UTN and verified feedback (E), and a strong conventional DSL/code/tool baseline (F). Add a prose-method control matched to D; ablate the components of E separately. Keep model, tool access and task conditions comparable. Report information-matched and resource-matched comparisons separately. A gain caused by additional method information is not evidence that syntax alone improves intelligence.

## 7. Suggested implementation layout

The following is a future directory proposal, not a claim that these files exist:

```text
implementation/
  README.md
  contracts/       # machine-readable LIU and native interface schemas
  fixtures/        # frozen synthetic and held-out tasks
  adapters/        # model, SQLite and simulation adapters
  registry/        # UTN types, names, aliases and versions
  conformance/     # structural and semantic gates
  oracles/         # independent reference computations
  experiments/     # manifests and comparison runners
  tests/           # boundary, mutation and regression tests
  results/         # immutable run records and reviewed summaries
```

Python, SQLite and JSON/YAML are sufficient candidate tools for the initial experiments. No particular provider, model or framework is required. Pin dependencies and record exact commands when a runnable implementation is introduced. Do not commit credentials, private datasets or model-provider secrets.

## 8. Evidence and experiment records

Each run should record task and fixture version, model identifier, prompt and resource hashes, decoding settings, tool access, token and execution cost, candidate artifact, conformance outcomes, oracle results, residuals and review status. Preserve failed outputs and abstentions. Keep evaluation data separate from prompts, retrieval and evolution resources.

Measure task-level critical conformance, structural recovery, operational agreement, valid perspective coverage, method applicability, held-out transfer, token cost and verification effort. For LEID (Language Extension Intelligence Dividend), report the local benefit and lifecycle cost relative to a named baseline. For SID (Structural Intelligence Density), state the validated intelligence units, weights and expression-cost denominator. Neither metric establishes a universal scaling law.

## 9. Growth, native interfaces and relay

Extend the registry using [EX-006](../examples/EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md). Resolve aliases and contextual types explicitly; pin versions and reject ambiguous or incompatible calls. Use [EX-008](../examples/EX-008-Language-Intelligence-Co-Evolution-Lab.md) to design reviewed delta updates. A candidate update must pass independent tests and preserve prior critical behavior before promotion. Maintain rollback and provenance.

For world intelligence, begin with [EX-007](../examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md). Reuse language-mediated world knowledge to propose a task-conditioned model, execute it natively and compare predictions with observations. Localize omitted variables and retain grounding requirements. Do not treat language descriptions as substitutes for sensor evidence or safe physical control.

Publish successful and unsuccessful experiments through the [Relay Invitation](../RELAY-INVITATION.md) and [Relay directory](../relay/README.md). Preserve the problem, artifacts, change history, verification, cognitive path, open residuals and reproduction instructions. See [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) and [Open Residuals](../research/OPEN-RESIDUALS-AND-RELAY.md) for evidence governance.

## 10. Initial acceptance checklist

- [ ] Freeze a small task family and independent oracle.
- [ ] Reproduce reference cases and detect injected defects.
- [ ] Register information-matched and resource-matched baselines.
- [ ] Record model configuration and all candidate outputs.
- [ ] Enforce conformance before native execution.
- [ ] Evaluate held-out behavior and report costs and failures.
- [ ] Review evidence before promoting any language or method delta.
- [ ] Publish a reproducible relay package, including negative results.

These are future implementation acceptance items, not completed milestones. Deterministic examples do not demonstrate empirical LLM improvement. The first objective is a trustworthy, small experimental loop that can grow in response to evidence.

**Start small. Scale the language. Verify every delta. Grow the intelligence.**
