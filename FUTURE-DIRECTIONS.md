# Future Directions

**Language-Mediated Structural Intelligence (LMSI)**  
**Version:** 0.1.0 | **Research date:** 2026-11-29  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Open research agenda; proposed directions, not established empirical advantages.

> Do not only scale the learner. Scale the language it learns.

## 1. From understanding LLMs to engineering intelligence growth

The starting point of LMSI is a change in perspective. A language model's computational carrier is not identical to the intelligence spaces represented through its learned language. Human language already carries accumulated knowledge, comparisons, constraints, methods, perspectives and descriptions of operations that extend beyond the geometry of the model's numerical representations. Recovering such intelligence is distinct from inventing it, although recovery, reconstruction, integration, transfer and spillover can interact.

The strategic question is therefore not only how to improve the learner, but how to improve what it learns. **Language Scaling** denotes the deliberate extension of the structural, operational, methodological, generative and evolutionary intelligence carried by languages available to AI. It is a proposed engineering dimension alongside parameter, data and compute scaling, not an established quantitative scaling law or an independent causal factor by definition.

This document identifies directions of growth rather than prescribing a single final architecture. Begin with [START-HERE](START-HERE.md) for the cognitive transition and [CONTENTS](CONTENTS.md) for the complete research map. Use the [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md) for executable milestones and the [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md) register for unresolved questions.

## 2. Direction A — Discover the structural intelligence already in language

Develop a growing Language-to-Structure Pattern Library. Begin with small expressions that encode comparisons, evidence aggregation, relations, conditional rules, state transitions, perspectives and methods. A mechanic's explanation of how to diagnose a fault, for example, can encode a baseline, a temporal delta, negative evidence and a conditional calling path without using formal mathematical notation.

The research task is to recover these structures without silently inventing missing constraints. Compare independently reconstructed structures against original definitions and executable references. Preserve alternative interpretations when the text is underdetermined. Distinguish describability, representability, recoverability, operability, verifiability and evolvability; success at one boundary does not guarantee success at the next.

**First deliverable:** a versioned corpus of language–structure pairs, adversarial variants and round-trip tests. Include graph and trajectory cases where a textual summary suppresses an unselected perspective. Record which residuals are inherent to the supplied expression and which arise from the learner or reconstruction method.

**Research gate:** demonstrate reliable recovery on held-out structures, or localize why recovery fails. Do not infer a general intelligence capacity from a single successful reconstruction.

See [SPEC-002](specs/SPEC-002-Language-to-Structure-Pattern-Interface.md) and [SPEC-006](specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md). Relevant claims: C-001–C-006; hypotheses H-001 and H-006.

## 3. Direction B — Engineer artificial intelligence languages

Natural language need not be the only language from which an LLM recovers intelligence. Design compact domain extensions that explicitly represent objects, metrics, baselines, operations, constraints, purposes, evidence and residuals. Preserve a natural-language interface and an open extension mechanism rather than forcing all intelligence into a closed grammar.

SQL is a useful starting point. A query can execute a selected perspective, but its syntax does not necessarily communicate why that perspective was chosen, which alternatives were considered, or what should be investigated next. A Perspective Representation Language can make these dimensions explicit and connect them to native SQL execution.

Investigate alternative syntaxes, controlled natural language, existing DSLs and ordinary structured data. Measure whether representation design itself improves recovery when the information content is matched. Grammar compliance alone is not evidence of intelligence.

**First deliverable:** a small PRL vocabulary with a parser, semantic checks, native execution adapter and independent oracle. Publish ordinary prose and conventional DSL baselines alongside it.

**Research gate:** quantify task quality, critical semantic errors, token use, latency and total verification cost under comparable conditions. A null result is a useful boundary on the proposed language dividend.

See [SPEC-003](specs/SPEC-003-Perspective-Representation-Language.md) and [EX-003](examples/EX-003-SQL-Perspective-Representation-Lab.md). Relevant claims: C-007, C-009; hypotheses H-001, H-004, H-005.

## 4. Direction C — Scale generation languages and method learning

The next step is to express not only a perspective but the methods that generate perspectives. A generation method may change a baseline, time window, granularity, comparison object, metric or direction; it may combine evidence or propose a counter-perspective. A reusable method must also carry applicability conditions, variable bindings, invariants, alternatives, failure cases and evaluation criteria.

Distinguish Intelligence Representation Language from Intelligence Generation Language. The latter is a resource for learning how to construct, select, modify and test intelligence structures. A successful calling path is a candidate learning unit, not automatically a general method. Use failed paths and counterexamples to identify the conditions under which transfer is valid.

Explore recursive method learning: methods that generate perspectives, methods that generate methods, and methods that evaluate or revise those generators. Keep recursion bounded by task objectives, resource limits and explicit acceptance gates. Retain competing candidates rather than treating the first plausible proposal as mature intelligence.

**First deliverable:** a PGML method library with held-out SQL schemas and a cross-domain transfer benchmark. Include non-additive quantities, overlapping groups, missing observations and incompatible units as rejection cases.

**Research gate:** compare examples-only learning, information-matched method prose and structured method units. Measure valid transfer, rejection of invalid transfer, novel useful perspectives and cost. Distinguish in-context method use from persistent parameter learning.

See [SPEC-004](specs/SPEC-004-Perspective-Generation-and-Method-Language.md), [EX-004](examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md) and [EXT-004](extensions/EXT-004-Artificial-Languages-as-Method-Learning-Resources.md). Relevant claim: C-008; hypotheses H-002, H-009.

## 5. Direction D — Grow UTN as language infrastructure

Universal Type and Name (UTN) can provide a stable addressing and organization layer for growing intelligence languages. A Language Intelligence Unit may include identity, semantics, structure, method, execution, validation and evolution information. Different domains can retain their own expressions while sharing resolvable identities and explicitly qualified mappings.

Universal does not mean uniform. A single intelligence unit may participate in semantic, operational, method, perspective, evidence and evolution planes. Contextual typing, competing classifications and approximate mappings should remain visible. A shared name is not proof of equivalent behavior.

Explore Calling–Echoing–Grouping across organizational planes: issue a query, collect candidate echoes, group by identity or qualified equivalence, and evaluate against the subject's purpose. Compare this approach with ordinary lexical retrieval, embedding retrieval, ontology traversal and hybrid search. Measure false merges, unresolved ambiguity and maintenance overhead as well as retrieval gains.

**First deliverable:** a local versioned intelligence lexicon with bilingual aliases, typed interfaces, dependency checks, immutable historical versions and explicit unresolved candidates.

**Research gate:** demonstrate reproducible resolution and valid calling across domains, then assess whether the reuse dividend exceeds definition, integration and governance costs.

See [SPEC-005](specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md), [EX-006](examples/EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md) and [EXT-005](extensions/EXT-005-UTN-Language-Co-Evolution-and-Multi-Plane-Organization.md). Relevant claims: C-010, C-011; hypothesis H-003.

## 6. Direction E — Measure Language Scaling and intelligence density

Language Extension Intelligence Dividend (LEID) is a proposed difference in effective capability attributable to language extension under documented controls. Structural Intelligence Density (SID) asks how much recoverable, operational or generative intelligence is carried per unit of expression cost. Neither is reducible to vocabulary size, token count or compression ratio.

Develop a measurement portfolio rather than a universal scalar prematurely. Record semantic fidelity, structural recovery, native execution, method transfer, decision relevance, critical errors and lifecycle cost. Separate nominally expressed intelligence from independently recovered and verified intelligence. Report both gains and losses: a compact expression may reduce tokens but increase ambiguity or learning cost.

Investigate the Single-Carrier Intelligence Capacity Hypothesis and Structural Completeness Threshold Hypothesis in parallel. Compare carrier constraints with language constraints; distinguish true component interaction from artificial scoring thresholds. Test alternative sufficient configurations rather than assuming one mandatory path to emergence.

**First deliverable:** reusable experimental manifests with fixed model identifiers, matched information, resource accounting, frozen holdouts and uncertainty reporting.

**Research gate:** estimate effect sizes with uncertainty and publish counterexamples. Do not claim a universal multiplier from LLM NX labels or synthetic demonstrations.

See [EXT-001](extensions/EXT-001-Single-Carrier-Intelligence-Capacity-Hypothesis.md), [EXT-002](extensions/EXT-002-Structural-Completeness-Threshold-and-Emergence.md) and [EXT-003](extensions/EXT-003-Structural-Intelligence-Density-and-Language-Scaling.md). Relevant hypotheses: H-004–H-006.

## 7. Direction F — Incrementally extend LLMs toward LLM NX

Treat LLM NX as an open capability framework: natural-language recovery, explicit structural language, generation and method language, verified evolution, and a growing multi-language ecology. These are conceptual capability layers, not measured multiples or required model generations.

Begin with reversible interventions: context, external lexicons, retrieval, structured output, method libraries and native tools. Consider fine-tuning, continued pretraining or tokenizer changes only when evidence identifies a bottleneck that cheaper interventions cannot address. Compare with stronger models and conventional implementations when resources permit.

The strategic principle of riding the LLM toward next-generation intelligence is to inherit useful intelligence without committing permanently to its carrier. Preserve portable specifications, fixtures, methods and evidence so that a better architecture can inherit the verified stock. A replacement-first approach may be superior in some domains or time horizons; retain that competitor.

**First deliverable:** a capability and migration manifest documenting what is supplied externally, what the model recovers, what native tools execute and what is independently verified.

See [LMSI-011](papers/LMSI-011-LLM-NX-and-Intelligence-Oriented-Language-Scaling.md) and [EXT-007](extensions/EXT-007-Riding-the-LLM-Toward-Next-Generation-Intelligence.md). Relevant claims: C-009, C-012.

## 8. Direction G — Extend beyond language through world model ecology

Distinguish inherited world knowledge, structural world representation, dynamic simulation and grounded interaction. Language can supply candidate models and methods for investigating the world, but it cannot replace observations that are necessary to identify unknown physical or causal conditions.

Develop World Intelligence Languages for entities, spatial structure, state–delta, action–feedback, causality, physical constraints, perspectives, learning methods and residuals. Connect these expressions to native simulators, sensors and controllers through explicit contracts. Use subject objectives to select models and granularity; maintain a mechanism for detecting omitted variables and escalating to a richer model.

Investigate World Intelligence Relearning Cost by comparing independent learning with inheritance-assisted learning under the same acceptance criteria. Include necessary grounding, incorrect-prior correction, model selection, integration and maintenance costs. Do not assume that inheritance reduces the number of required observations.

**First deliverable:** a small simulated environment with hidden dynamics, independent reference predictions and held-out interventions. Compare observation-only, inherited prior, structured language and selective native-model conditions.

**Research gate:** comparable verified accuracy, calibrated uncertainty and total interaction cost. Preserve cases where independent learning wins. Only then extend to real-world sensing and control with appropriate safety constraints.

See [SPEC-007](specs/SPEC-007-World-Intelligence-Language-and-Native-Interfaces.md), [EX-007](examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md) and [EXT-006](extensions/EXT-006-World-Intelligence-Relearning-Cost.md). Relevant claims: C-013–C-015; hypotheses H-007–H-009.

## 9. Direction H — Verified language–intelligence co-evolution

The long-term opportunity is a feedback loop in which intelligence discovers better languages and better languages support the recovery and generation of intelligence. Implement the LIER cycle: Inherit, Localize, Propose, Organize, Execute, Verify, Evolve and Relay. Every proposed delta must retain provenance, scope and counterevidence. Do not allow model-generated agreement to substitute for independent validation.

Freeze versions before testing, preserve old interfaces and regression fixtures, and evaluate each new round on fresh holdouts. Monitor error propagation, semantic drift, duplicated units and governance costs. An unsuccessful evolution should remain an explicit research resource, not disappear from the record.

**First deliverable:** a two-round language evolution experiment with versioned definitions, independently verified deltas, rejected changes and fresh transfer tasks.

See [SPEC-008](specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md) and [EX-008](examples/EX-008-Language-Intelligence-Co-Evolution-Lab.md). Relevant claim: C-016; hypothesis H-010.

## 10. Direction I — Open intelligence language ecology and cognitive relay

An individual with an LLM can design a small vocabulary, encode a method and build a deterministic test. Domain experts can contribute tacit methods and counterexamples. Engineering teams can provide native interfaces, registries and reproducibility infrastructure. Larger research groups can investigate training-level interventions and cross-domain generalization. These are complementary contributions, not prerequisites for participation.

A mature SI artifact may have three value channels: native computation, language-mediated learning and UTN-based relay. Preserve all three when useful. Publish not only conclusions but the cognitive path that led to them: starting assumptions, explanatory residuals, examples, alternatives, failed attempts and the decisive conceptual transition. Compare ordinary text, guided cognitive paths and AI-assisted relay in controlled reader studies.

The open ecology must support competing definitions, independent reproduction, attribution, licensing, privacy and correction. Shared resources are beneficial only when reuse and verification savings outweigh integration and maintenance costs. Avoid assuming that openness alone guarantees quality.

See [EXT-008](extensions/EXT-008-Open-Intelligence-Language-Ecology-and-Research-Opportunities.md) and [OPEN-RESIDUALS-AND-RELAY](research/OPEN-RESIDUALS-AND-RELAY.md), particularly R-016.

## 11. Resource allocation and strategic sequencing

| Horizon | Priority | Minimum research output | Decision |
|---|---|---|---|
| Immediate | P0 | Scoring-tree round trip; matched-prose versus structured-language pilot | Continue only with interpretable evidence or a localized residual |
| Near term | P1 | SQL perspective and method transfer; SID and conformance metrics | Identify which intervention contributes the delta |
| Intermediate | P2 | UTN registry and verified evolution; lifecycle cost | Expand only where reuse and reliability justify complexity |
| Later | P3 | Selective world modeling and inheritance comparisons | Choose model ecology or alternative carrier by evidence |
| Parallel | Open | Carrier limits, completeness thresholds, cognitive relay | Pursue discriminating low-cost probes as resources permit |

These horizons are dependency-oriented, not calendar commitments. A small team should avoid building a general platform before establishing a local advantage. Stop or redirect a branch when its cost exceeds its expected information value, its critical acceptance gate fails, or a stronger baseline already solves the problem. Preserve the residual and the reason for the decision.

## 12. Cross-direction growth and research governance

Language pattern discovery supplies candidate units for language engineering. Generation languages supply methods for discovering further units. UTN organizes these resources across planes. Native computation and world interaction supply evidence and new residuals. Verified evolution returns the resulting intelligence to language resources. This is a proposed reciprocal growth mechanism, not a guaranteed positive feedback loop.

Maintain the distinction between a conceptual claim, a constructive demonstration and an empirical advantage. Use the [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md), [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md) and [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md) to govern changes. Existing deterministic examples support bounded engineering demonstrations; actual comparative LLM experiments and independent replication remain future work.

Every relay contribution should identify its claim or residual, version, task scope, baseline, reproducible evidence, counterexamples, resource cost and next discriminating question. Negative findings are legitimate outputs. Preserve alternative architectures and established methods rather than treating LMSI vocabulary as a requirement for participation.

## 13. Closing invitation

The future of Language Scaling is not necessarily a single artificial language, a single model or a single research institution. It may be a growing ecology of languages, methods, intelligence units and native computational systems, whose usefulness is established through competition and verification.

Start with one small intelligence structure. Express it in a better language. Ask a learner to recover it. Test its operation independently. Discover the residual. Improve the language or the method, and relay what survives.

**Scale the language. Grow the method. Verify the intelligence. Relay the frontier.**
