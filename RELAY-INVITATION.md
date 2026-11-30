# LMSI — Relay Invitation

## Become a contributor to Language Scaling

**Language-Mediated Structural Intelligence (LMSI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · **Research date:** 2026-11-29  
**License:** Apache-2.0 · **Status:** Open research invitation; empirical hypotheses remain open.

> **Do not only scale the learner. Scale the language it learns.**

[Start here](START-HERE.md) · [Contents](CONTENTS.md) · [Future directions](FUTURE-DIRECTIONS.md) · [Open residuals](research/OPEN-RESIDUALS-AND-RELAY.md)

## 1. An invitation to discover a new engineering variable

You do not need to build a foundation model to participate in the next stage of AI research. You may begin with a domain you already understand, an existing language model, a small collection of examples, and a question about what the model fails to recover or perform.

Consider how a mechanic teaches an apprentice. The instruction to compare a vibration reading with a historical baseline, inspect lubrication when multiple warning signs coincide, and change the diagnostic path when an intervention fails contains more than words. It contains comparisons, evidence integration, conditional operations and a method of revision. A language model may recover some of that intelligence without ever having touched the machine. It still needs sensors, native operations and independent evidence to establish what is true of a particular machine.

Now consider a database analyst. SQL expresses a selected query, but the analyst also knows how to select a useful perspective, change the baseline, refine a grouping, discover a hidden contribution and evaluate whether a new view is worth pursuing. Much of this intelligence is communicated in ordinary language rather than encoded in SQL itself.

Could we design a language that expresses those perspectives and the methods for generating them? Could an existing LLM recover and transfer those methods more reliably from that language than from an information-matched natural-language explanation?

This is the invitation of Language Scaling: investigate the intelligence carried by the learning resource, not only the capacity of the learner. It is an engineering hypothesis, not a claim that every artificial language improves AI or that a new quantitative scaling law has been established.

## 2. Choose your own entry point

| Your starting point | A possible contribution | First artifact |
|---|---|---|
| Individual researcher with an LLM | Compare ordinary and extended language on a small task | Paired prompts and independent scoring |
| Domain expert | Recover a tacit diagnostic, analytical or design method | Examples, preconditions and counterexamples |
| Database analyst | Express perspectives and methods for generating views | Small perspective language and SQL oracle |
| Software engineer | Build a parser, resolver or native execution adapter | Interface, tests and failure traces |
| AI researcher | Measure recovery, transfer and language density | Controlled benchmark and reproducible protocol |
| Robotics or simulation researcher | Test inherited world knowledge against interaction | State–Delta model and grounded observations |
| Educator or technical writer | Compare cognitive relay with ordinary documentation | Guided learning path and transfer assessment |
| Open-source maintainer | Organize compatible intelligence units and competing definitions | Versioned registry or interoperability tests |

These are suggested entry points, not prerequisites or exclusive roles. A contribution can be a single useful counterexample. Research opportunities do not imply guaranteed employment, funding or publication.

## 3. Seven small research relays

### Relay A — Recover a structure from language

Choose a scoring tree, rule graph or decision table. Encode it in ordinary prose and in a small structured language. Ask the same model to reconstruct both, with equivalent information and comparable budgets. Execute the recovered structures against a separately prepared oracle, including equality boundaries, missing values and contradictory evidence. Record where the structure was lost rather than merely counting plausible answers.

Start with [EX-002](examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md) and [SPEC-006](specs/SPEC-006-Language-Structure-Round-Trip-and-Conformance.md). Targets: H-001, H-004; R-002, R-005.

### Relay B — Design a perspective language

Choose a small database and an explicit subject objective. Express the object, metric, baseline, grouping, evidence and output of a perspective. Compare ordinary SQL assistance, information-matched prose and structured perspective language. Validate both the query and the meaning of its result. Distinguish missing data from zero; distinguish a syntactically valid query from a relevant view.

Start with [EX-003](examples/EX-003-SQL-Perspective-Representation-Lab.md) and [SPEC-003](specs/SPEC-003-Perspective-Representation-Language.md). Targets: H-001, H-004; R-004, R-005.

### Relay C — Express a method that generates perspectives

Extend Relay B with operators such as changing a baseline, splitting an object group, changing granularity or reversing a comparison. State applicability and rejection conditions. Hold out a different schema or domain. Measure whether the learner can generate a useful new view rather than reproduce an example. Include an invalid transfer, such as treating an average as an additive total.

Start with [EX-004](examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md) and [SPEC-004](specs/SPEC-004-Perspective-Generation-and-Method-Language.md). Targets: H-002, H-005; R-006, R-007.

### Relay D — Grow a UTN intelligence lexicon

Select five to ten intelligence units. Give each a stable identity, Universal Type and Name (UTN), aliases, applicability, version and calling interface. Organize them through semantic, operational and method perspectives without forcing a single taxonomy. Test ambiguous names, incompatible units and version changes. Compare against a simple dictionary or ordinary retrieval system, including registry maintenance cost.

Start with [SPEC-005](specs/SPEC-005-UTN-Intelligence-Lexicon-and-Name-Resolution.md) and [EXT-005](extensions/EXT-005-UTN-Language-Co-Evolution-and-Multi-Plane-Organization.md). Targets: H-003, H-010; R-009, R-010.

### Relay E — Measure inherited world intelligence

Use a small simulated environment with a hidden parameter or rule. Compare discovery from observations alone with discovery aided by language-derived hypotheses, structured world descriptions and method resources. Keep the acceptance criteria identical. Charge for retrieval, interaction, correction and verification. Preserve cases where inheritance misleads or cannot reduce necessary grounding.

Start with [EX-007](examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md) and [EXT-006](extensions/EXT-006-World-Intelligence-Relearning-Cost.md). Targets: H-007, H-008; R-011, R-012.

### Relay F — Verify a growing language

Freeze a small language version, run a task, localize a failure and propose a minimal correction. Independently validate the correction, rerun previous tests and evaluate fresh held-out tasks. Preserve failed proposals and competing definitions. A correction that improves one case while breaking an established capability is not an unconditional improvement.

Start with [EX-008](examples/EX-008-Language-Intelligence-Co-Evolution-Lab.md) and [SPEC-008](specs/SPEC-008-Language-Intelligence-Evolution-and-Relay.md). Targets: H-009, H-010; R-013, R-014.

### Relay G — Test cognitive path relay

Give comparable learners the same technical content in three forms: conventional documentation, a guided cognitive transition, and interactive AI-assisted guidance. Control information, time and access to tools as far as possible. Evaluate independent reconstruction, novel transfer and counterexample discovery, not agreement with the authors. Preserve alternative explanations and accessibility differences.

Start with [START-HERE](START-HERE.md) and [OPEN-RESIDUALS-AND-RELAY](research/OPEN-RESIDUALS-AND-RELAY.md). Target: R-016. This is an exploratory research question, not a validated educational intervention.

## 4. A first-session experiment

A modest first session can produce a useful research artifact without training a model:

1. Choose one task with a known, independently checkable answer.
2. Write a natural-language description and a structured description carrying the same essential information.
3. Freeze the task, descriptions, model configuration and scoring rule before testing.
4. Run both conditions in separate contexts, preserving all responses, including failures.
5. Compare recovered structures and native execution results; record token and time costs.
6. Identify one residual and propose a discriminating follow-up test.

For example, a rule that triggers at a score of at least 70 must preserve the inclusive boundary. Test 69, 70 and 71, plus missing or invalid inputs. A structured expression such as `threshold: 70; comparison: GE` may help, but the prose baseline must also explicitly say “greater than or equal to 70.” Otherwise the experiment confounds representation with information availability.

This is a pilot, not statistical proof. Expand the task set, randomize ordering, repeat model calls, include competitive conventional DSL or tool baselines, and preregister meaningful effect sizes before drawing broader conclusions. See [TESTABLE-HYPOTHESES](research/TESTABLE-HYPOTHESES.md) and [MVP-VALIDATION-ROADMAP](research/MVP-VALIDATION-ROADMAP.md).

## 5. Three value channels for every mature intelligence resource

A verified structural method may contribute through three distinct channels:

- **Native Computation:** an independently executable algorithm or operation.
- **Language-Mediated Learning:** an expression from which an LLM may recover or transfer intelligence.
- **UTN-Based Relay:** an addressable, composable and versioned unit that can be discovered, called and evolved.

Not every contribution must satisfy all three. Declare which channel is supported and which remains a residual. A readable method is not necessarily executable; an executable method is not necessarily learnable; a named method is not necessarily correct. This separation is essential to the open ecology described in [EXT-008](extensions/EXT-008-Open-Intelligence-Language-Ecology-and-Research-Opportunities.md).

## 6. What to relay: a minimum contribution package

Use the following human-readable template, aligned with the eight information groups of SPEC-008. It is a suggested submission format, not an implemented registry schema.

```yaml
manifest:
  relay_id: local-unique-id
  version: 0.1.0
  contributors: []
  license: declare-compatible-license
  claim_ids: []
  hypothesis_ids: []
  residual_ids: []
problem:
  subject_objective: describe
  scope_and_acceptance: describe
intelligence_artifacts:
  language_version: describe
  definitions_and_methods: []
  native_interfaces: []
change_history:
  parent_version: null
  proposed_delta: describe
verification:
  evidence_level: E0
  baseline_and_controls: describe
  oracle_and_results: describe
  counterexamples: []
cognitive_path:
  starting_understanding: describe
  explanatory_residual: describe
  decisive_examples: []
  alternative_paths: []
open_residuals:
  unresolved_questions: []
  next_discriminating_probe: describe
reproduction_guide:
  environment: describe
  commands_or_protocol: []
  data_provenance: describe
  known_limitations: []
```

Attach the smallest sufficient artifacts: prompts, schemas, data or lawful synthetic replacements, code, logs and expected outputs. Record model identifiers, dates, settings, tool access and nondeterminism. Never include credentials, private conversations or restricted datasets without appropriate permission. Declare AI assistance and human verification honestly.

## 7. Evidence before consensus

LMSI welcomes supporting, neutral and negative results. An independent reproduction, a stronger existing baseline, or a counterexample may be more valuable than another favorable demonstration.

Use the evidence levels in [CLAIMS-AND-EVIDENCE](research/CLAIMS-AND-EVIDENCE.md): E0 proposal, E1 observation, E2 structural demonstration, E3 controlled experiment, E4 independent replication and E5 cross-domain validation. A deterministic synthetic test supports only the scoped mechanism it checks; it does not establish empirical LLM superiority. Do not promote evidence merely because a model generated a convincing explanation.

Apply Conformance Before Runtime where executable artifacts are involved. Mandatory constraints must pass before an aggregate score can be used to compare candidates. Preserve raw failures, competing explanations and uncertainty. Consult [BASELINES-AND-RELATED-WORK](research/BASELINES-AND-RELATED-WORK.md) before claiming novelty; a rediscovered existing method is a useful inheritance opportunity.

## 8. Relay the cognitive path, not only the conclusion

A research result is often easier to inherit when the recipient understands the problem that made it necessary. Relay the original understanding, the explanatory residual, the decisive example, the competing alternatives, the abstraction and the test that could overturn it.

An AI-assisted guide may help a reader traverse that path, but should not require access to the original conversational agent. Provide portable definitions, examples, questions and evidence. Where a conversation is voluntarily shared, protect privacy and avoid treating access to an AI persona as a substitute for reproducible knowledge.

Our suggested order is continuity before novelty, residual before solution, example before abstraction, cognitive transition before terminology, and invitation before closure. The reader should be able to reach a different conclusion and explain why.

## 9. Open ecology and contribution governance

Contributions may be proposed through repository issues, pull requests or independent research repositories with explicit references to the relevant version and claim. These are suggested routes, subject to the repository's actual configuration and maintainer capacity; no automated intake or review service is promised.

Preserve provenance, compatible licensing and attribution. Keep stable identifiers separate from mutable definitions. Allow competing types and methods to coexist until evidence supports a scoped choice. Do not overwrite historical results or silently remove counterexamples. A proposed language delta becomes an accepted resource only after the declared verification and review process; acceptance is not universal validity.

The [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) and [Open Residuals](research/OPEN-RESIDUALS-AND-RELAY.md) provide addresses for research work. Contributors may propose new addresses when existing categories do not fit. Explicit Leftover is preferable to forced classification.

## 10. A direction, not a closed destination

Language Scaling can be investigated using current models and small resources. It may complement parameter, data and compute scaling, conventional DSLs, symbolic systems and independent world models. It may also reveal where language extension fails and a different computational carrier is necessary.

We invite researchers to inherit useful intelligence rather than architectural obligations, to compete against strong alternatives, and to relay verified results even when they contradict our expectations. The repository is a starting point for collective research, not a finished theory of general intelligence.

If you remember one expression from this project, let it be **Language Scaling**. If you take one action, choose a small intelligence structure, design a better way to express it, and test whether a learner can recover or transfer it more effectively.

> **Scale the language. Open the contribution. Verify the intelligence. Relay the method and the residual.**
