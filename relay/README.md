# LMSI — Research Relay

**Language Scaling: an open and growing research frontier**  
Language-Mediated Structural Intelligence (LMSI) · v0.1.0  
Sizhe Tan & GPT-Obot · Apache-2.0

> Do not only scale the learner. Scale the language it learns.

## 1. Purpose

This directory is the entry point for incremental research beyond the initial LMSI baseline. A Relay Piece (RP) is a bounded, independently understandable contribution that inherits existing intelligence, identifies a residual, proposes or tests a delta, and leaves a reproducible starting point for subsequent work.

The initial release establishes a research framework rather than a completed intelligence platform. Its central opportunity is to treat the language learned by AI as an engineering variable: improve the representation of intelligence, express the methods that generate it, organize reusable units through Universal Type and Name (UTN), and verify their effects through native computation and independent evidence.

A relay need not support the original hypothesis. A counterexample, a cheaper competing method, a failed transfer, or an identified equivalence with prior work is equally welcome. The purpose is collective learning, not collective agreement.

New readers should begin with [START-HERE](../START-HERE.md). Contributors should consult the [Relay Invitation](../RELAY-INVITATION.md), [Future Directions](../FUTURE-DIRECTIONS.md), and [Open Residuals](../research/OPEN-RESIDUALS-AND-RELAY.md).

## 2. Relay organization paradigm

Each substantial contribution should occupy its own directory. The following is a recommended pattern, not a requirement to produce every file for every experiment.

```text
relay/
├── README.md
└── RP-001-Descriptive-Research-Title/       # illustrative only
    ├── README.md
    ├── RP-001-Descriptive-Research-Title.md
    ├── specs/
    │   └── SPEC-001-Local-Interface.md
    ├── examples/
    │   └── EX-001-Minimal-Reproduction.md
    ├── extensions/
    │   └── EXT-001-Open-Research-Direction.md
    ├── research/
    │   ├── CLAIMS-AND-EVIDENCE.md
    │   ├── TESTABLE-HYPOTHESES.md
    │   ├── OPEN-RESIDUALS-AND-RELAY.md
    │   └── MVP-VALIDATION-ROADMAP.md
    ├── figures/
    └── implementation/
        └── README.md
```

The RP README is a local navigation and cognitive relay document. The main RP paper explains the problem, inherited baseline, proposed delta, alternatives, evidence and remaining residuals. Local specifications and examples are added only when they clarify interfaces or support reproduction. Figures should be legible and distinguish conceptual architecture from measured results; aim for less than 300 KB per PNG when practical.

Use stable RP identifiers once assigned. Local SPEC, EX and EXT numbers are scoped by their RP directory, not global LMSI identifiers. Reference existing claims, hypotheses and residuals by their original identifiers and repository-relative paths. A new relay must not silently redefine a baseline term or overwrite a previous result.

## 3. Open relay registry

No RP number is assigned by this initial README. The following are candidate entry points, not completed contributions or reserved identifiers. The first actual relay should be registered here with its title, path, status, baseline version and evidence level.

| Candidate direction | Smallest useful contribution | Starting resource |
|---|---|---|
| Language recovery | Compare original and reconstructed scoring trees | [EX-002](../examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md) |
| Perspective representation | Express a business view with explicit purpose, baseline and missingness | [EX-003](../examples/EX-003-SQL-Perspective-Representation-Lab.md) |
| Method generation and transfer | Transfer a perspective generation operator to a held-out schema | [EX-004](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md) |
| Intelligence density | Measure validated recovered structure per expression and lifecycle cost | [EXT-003](../extensions/EXT-003-Structural-Intelligence-Density-and-Language-Scaling.md) |
| UTN growth | Test alias resolution, contextual typing and versioned method calls | [EX-006](../examples/EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md) |
| World intelligence inheritance | Compare prior-assisted and observation-only learning under matched resources | [EX-007](../examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md) |
| Verified co-evolution | Repair a language or method residual and run held-out regression tests | [EX-008](../examples/EX-008-Language-Intelligence-Co-Evolution-Lab.md) |
| Cognitive Path Relay | Compare conclusion-only and guided-transition learning | [LMSI-014](../papers/LMSI-014-Language-Intelligence-Co-Evolution-and-Collective-Relay.md) |

A contributor may select a different domain or propose a competing research direction. Prefer a small, falsifiable question to an ambitious but untestable architecture.

## 4. Minimum viable relay

A useful first relay can consist of a single Markdown document and a small reproducible example. Include the following information, following [SPEC-008](../specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md):

```yaml
manifest:
  relay_id: unassigned
  title: "A bounded research contribution"
  baseline_version: "0.1.0"
  contributors: []
  status: proposed
problem:
  subject_objective: null
  inherited_claims: []
  target_residuals: []
  scope: null
intelligence_artifacts:
  language_definitions: []
  methods: []
  native_interfaces: []
change_history:
  proposed_delta: null
  alternatives: []
verification:
  evidence_level: E0
  baselines: []
  tests: []
  results: []
  counterevidence: []
cognitive_path:
  starting_understanding: null
  explanatory_residual: null
  transition: null
open_residuals: []
reproduction_guide:
  inputs: []
  steps: []
  environment: null
```

This is a human-readable contribution scaffold, not a validated serialization schema. Replace placeholders with actual information; unknowns should remain explicit rather than being fabricated. Include data provenance, model identifiers, prompts, random seeds where supported, resource budgets and execution instructions when relevant. Do not publish private data, credentials or materials without appropriate rights.

## 5. Research and verification loop

The relay lifecycle follows the eight-stage language-intelligence evolution process:

```mermaid
flowchart TD
    A[Inherit baseline] --> B[Localize residual]
    B --> C[Propose delta]
    C --> D[Organize language and method]
    D --> E[Execute after conformance]
    E --> F[Verify independently]
    F --> G[Evolve or retain competing candidate]
    G --> H[Relay evidence and leftovers]
    H --> A
    F -->|Failure or ambiguity| B
```

Conformance Before Runtime means checking required identity, types, bindings, applicability and execution constraints before invoking a native operation. It does not replace independent verification of the result. See [SPEC-006](../specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md).

For language-scaling experiments, distinguish gains caused by additional information from gains caused by the representation itself. Compare information-matched natural-language and structured-language conditions, retain conventional DSL or tool baselines where applicable, and record both accuracy and lifecycle costs. Use held-out tasks for method transfer. Treat deterministic synthetic examples as reference checks, not evidence of actual LLM learning gains.

The [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md) provides the staged research plan. Consult [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md) before assigning a new experimental question.

## 6. Evidence and maturity governance

Use the repository's evidence vocabulary: E0 proposal, E1 observation, E2 structural analysis, E3 controlled experiment, E4 independent replication, E5 cross-domain validation. Evidence must be attached to the specific claim and scope it supports. A successful toy experiment does not automatically raise the maturity of a broad hypothesis.

Suggested relay statuses are Proposed, Exploring, Tested, Replicated, Integrated and Archived. These are workflow labels, not evidence levels. Integration requires an explicit review of compatibility, evidence, regressions and remaining residuals. A failed or superseded relay may remain archived with its negative evidence intact.

Keep the [Claims Registry](../research/STRUCTURAL-CLAIMS-REGISTRY.md) and [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) synchronized when a contribution changes the baseline. Record accepted changes in the [CHANGELOG](../CHANGELOG.md). Do not erase earlier versions or promote a hypothesis solely because a new release is issued.

## 7. Relay the cognitive path

A mature relay transfers more than its final answer. Explain what the contributor originally understood, which observation made that understanding insufficient, which distinction or example enabled the transition, and which alternatives were rejected or remain viable.

For LMSI, the foundational transition is from scaling the learner alone to considering the intelligence embedded in the language it learns. A new reader may reach that transition through a mechanical diagnosis example, a SQL perspective, a bilingual technical vocabulary, or a failed reconstruction. Preserve the useful route, not merely the new terminology.

The cognitive path is a reproducible explanatory artifact, not a claim to expose a model's private internal reasoning. It can contain public questions, examples, decisions, tests and evidence. Human and AI collaborators should be able to use it without depending on access to a particular original conversation.

## 8. Three channels of collective contribution

A mature SI contribution may produce three independently valuable resources:

- **Native computation:** executable algorithms, reference implementations and conformance tests.
- **Language-mediated learning:** explicit intelligence representation and generation languages that a learner can recover, apply or transfer.
- **UTN-based relay:** typed, named, versioned intelligence units that can be addressed, composed, resolved and evolved across domains.

Not every contribution must serve all three channels. A small verified method may first become a native algorithm, later an intelligence language unit, and eventually a shared lexicon resource. Conversely, a proposed language unit may expose a missing native operation. Keep these directions open and allow independent evidence to govern integration.

## 9. Cross-repository relay

LMSI is connected conceptually to Structural Intelligence Framework, method learning, Calling Path Intelligence, Growing Rule and Method Intelligence, and multi-plane organizational intelligence. A cross-repository relay should identify the source repository, version or commit, original contribution, proposed mapping, compatibility assumptions and verification evidence. Preserve attribution and licensing requirements. Similar names alone do not establish structural or operational equivalence.

The [Glossary](../GLOSSARY.md) provides the current shared vocabulary; [SPEC-005](../specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md) provides the proposed name-resolution and lexicon interface. New definitions should retain competing interpretations and unresolved mappings where necessary.

## 10. Start a relay

Choose one small intelligence structure. Express it in a better language. Test whether a learner can recover, call, generate or transfer it more effectively. Verify the result, including failures. Share the method, evidence and residual.

The initial LMSI release does not claim an established quantitative language scaling law, completed runtime, or demonstrated superiority over independent world-model architectures. These are open research questions. The relay directory is intended to make their investigation incremental, reproducible and accessible.

**Scale the language. Grow the method. Verify the intelligence. Relay the residual.**

[Return to LMSI](../README.md)
