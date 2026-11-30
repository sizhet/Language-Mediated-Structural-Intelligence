# LMSI — Structural Claims Registry

**Language-Mediated Structural Intelligence (LMSI)**  
**Version:** 0.1.0 | **Research date:** 2026-11-29  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Initial research registry; empirical claims remain open.

> Do not only scale the learner. Scale the language it learns.

## 1. Purpose

This registry gives stable identities to the sixteen foundational claims of LMSI. It complements [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), which records evidence and its limitations. A claim is not a theorem, an implementation specification, or a validated empirical result merely because it has a registry identifier. The registry makes each proposition independently addressable, criticizable, testable, revisable and relayable.

The intended reader transition begins with familiar explanations of LLMs through embeddings, attention, prediction and scaling. The explanatory residual is the diversity of intelligence recovered through language. Separating the computational carrier from the intelligence it carries opens a new engineering question: can the language itself be deliberately improved as an intelligence-learning resource? This transition motivates the registry but does not establish its empirical propositions.

## 2. Registry semantics

Each record has an immutable claim ID, a revision, a proposition, a scope, a claim kind, dependencies, evidence references, an acceptance obligation, and a weakening or revision condition. Dependencies indicate conceptual prerequisites, not logical proof. An empirical claim may depend on a useful distinction without that distinction proving the empirical claim.

Kinds: **D** = analytical distinction; **K** = constructive or representational claim; **H** = empirical hypothesis; **S** = strategic architectural hypothesis. Evidence levels E0–E5 follow the companion ledger. Where a constructive demonstration supports only a narrower mechanism, the broader hypothesis remains E0. No current claim is assigned E3–E5. All records below begin at revision 1; all are active for research, not certified for deployment.

## 3. Claim index

| ID | Short name | Kind | Current support | Priority |
|---|---|---|---|---|
| C-001 | Carrier–target separation | D | E2 | Foundation |
| C-002 | Language as intelligence IR | K | E2 | Foundation |
| C-003 | Recovery, reconstruction and integration | H | E0; E2 illustration | Strategic |
| C-004 | Recovery versus spillover | D | E2 | Foundation |
| C-005 | Language expresses operations and methods | K | E2 | Foundation |
| C-006 | Distinct capability boundaries | D | E2 | Foundation |
| C-007 | Intelligence-oriented language engineering | H | E0 | Strategic |
| C-008 | Generation language and method transfer | H | E0 | Strategic |
| C-009 | Language Scaling dimension | H | E0 | Strategic support |
| C-010 | Intelligence calling addresses | K | E2 | Infrastructure |
| C-011 | UTN–language co-evolution | H | E0 | Strategic |
| C-012 | Fixed-model incremental extension | K/H | E2 mechanism; E0 LLM gain | Infrastructure |
| C-013 | World intelligence inheritance | H | E0 | Strategic |
| C-014 | Selective world modeling | H | E0 | World modeling |
| C-015 | World model ecology | S | E0 | World modeling |
| C-016 | Cumulative verified co-evolution | H | E0 | Integration |

The five strategic priorities inherited from the evidence ledger are C-003, C-007, C-008, C-011 and C-013. Priority is an allocation decision, not a confidence score.

## 4. Carrier, language and intelligence recovery

### C-001 — Computational carrier and target intelligence spaces

**Proposition:** The computational carrier and target intelligence space are distinct analytical objects. A vector/tensor computation can represent relations, graphs, logical constraints or methods without making the target structure identical to the carrier geometry.

**Scope:** Analytical separation, not a denial that intelligence depends on its physical or computational implementation. No claim that Transformers are exclusively Euclidean or that their capacity ceiling is known.

**Dependencies:** None. **Sources:** LMSI-002; EV-EXT001. **Acceptance:** Demonstrate explicit carrier-to-target mappings and target-level invariants across at least two structural families. **Revision condition:** If the distinction fails to yield identifiable invariants or diagnostic value beyond a carrier-only account, narrow its scope. EXT-001's capacity hypothesis is separate from this distinction.

### C-002 — Natural language as broad intelligence IR

**Proposition:** Natural language serves as a broad cross-domain intermediate representation of accumulated intelligence, including descriptions of structure and method.

**Scope:** Broad does not mean lossless, mathematically universal, or sufficient for native execution. A description may omit unselected perspectives.

**Dependencies:** C-001. **Sources:** LMSI-003/005; EV-EX005. **Acceptance:** Measure recovery coverage and fidelity on independently specified structures across domains (H-001). **Revision condition:** Systematic failure in a domain restricts the claimed coverage; endpoint collisions already refute a lossless interpretation.

### C-003 — Intelligence recovery, reconstruction and integration

**Proposition:** Part of observed LLM capability may arise from recovering, reconstructing and integrating structural intelligence accumulated in language.

**Scope:** Explanatory hypothesis, not a demonstrated internal neural mechanism or a claim that all model outputs reproduce existing knowledge.

**Dependencies:** C-001, C-002. **Sources:** LMSI-001/004; EV-EX002 (engineering analogy only). **Acceptance:** Use controlled exposure, provenance and novel compositions to distinguish recovery from memorization, inference and new generation. **Revision condition:** If competing explanations account for the observations equally well, retain uncertainty or revise the attribution. Black-box success alone cannot establish the mechanism.

### C-004 — Recovery and spillover

**Proposition:** Recovery of existing intelligence and generation of intelligence beyond the supplied stock are analytically distinguishable, though they can interact.

**Scope:** Novelty is relative to an explicitly documented reference stock; absence from a searched corpus is not proof of global novelty.

**Dependencies:** C-002, C-003. **Sources:** LMSI-004. **Acceptance:** Define provenance-sensitive attribution categories, including an indeterminate category, and test agreement between independent evaluators. **Revision condition:** Merge or refine categories if their predictions and attribution criteria cannot be distinguished.

## 5. Language capability and boundaries

### C-005 — Language expresses operators, methods and evolution contracts

**Proposition:** Language can encode more than facts: it can express operations, conditions, generation methods, verification rules and evolution contracts.

**Scope:** Expressibility does not imply correct learner recovery or execution.

**Dependencies:** C-002. **Sources:** LMSI-005/008; SPEC-004; EV-EX004. **Acceptance:** Provide inspectable method contracts with input, output, applicability and native reference behavior. **Revision condition:** Restrict particular representations when their semantics cannot be recovered unambiguously or their contracts cannot be implemented.

### C-006 — Distinct intelligence capability boundaries

**Proposition:** Describability, representability, recoverability, operability, verifiability and evolvability are distinct diagnostic dimensions.

**Scope:** These are not necessarily a strict linear hierarchy; a system may execute a method without a faithful verbal explanation.

**Dependencies:** C-001, C-002, C-005. **Sources:** LMSI-006; EV-EX002/005; EV-EXT002. **Acceptance:** Demonstrate boundary-specific failures and interventions (H-001, H-006, H-009). **Revision condition:** Combine dimensions if separating them provides no reproducible diagnostic or engineering advantage. A correct score with an incorrect decision is a retained counterexample to aggregate-only evaluation.

## 6. Language Scaling and method learning

### C-007 — Intelligence-oriented language engineering

**Proposition:** Deliberately designed intelligence languages may improve effective intelligence under specified model and resource constraints.

**Scope:** Domain- and task-conditioned improvement, not universal superiority over natural language, code or existing DSLs.

**Dependencies:** C-002, C-005, C-006. **Sources:** LMSI-007/009; EV-EX003 (constructive fixture). **Acceptance:** Information-matched, fixed-model comparisons with detailed natural language and strong conventional baselines (H-001, H-004). Measure quality and total cost. **Weakening condition:** No practically meaningful improvement, or negative net benefit after integration and learning costs.

### C-008 — Generation language and method transfer

**Proposition:** Explicit generation and method languages may improve learning and transfer of methods beyond instance-level representation.

**Scope:** Transfer requires compatible structural invariants, units, constraints and objectives; superficial analogy is insufficient.

**Dependencies:** C-005, C-007. **Sources:** LMSI-008; EV-EX004; EV-EXT004. **Acceptance:** Held-out schemas and domains, comparing instance examples, detailed method prose, executable code and structured method language (H-002). **Weakening condition:** No improvement in valid novel method generation or transfer, or increased critical violations. Authored method reuse is not autonomous learning.

### C-009 — Language Scaling as a growth dimension

**Proposition:** Engineering the structural and generative content of language may provide an intelligence-growth dimension distinguishable from parameter, data and compute scaling.

**Scope:** Proposed engineering variable, not a quantitative scaling law or statistically independent factor by definition. Training on new language may also change data and compute.

**Dependencies:** C-007, C-008. **Sources:** LMSI-011; EV-EXT003. **Acceptance:** Factorial or matched interventions separating representation, information, model and resource changes (H-005, H-006). Report verified intelligence per measured resource unit and critical gates. **Weakening condition:** Effects disappear after controlling information, tools, familiarity and costs. Compression alone is not intelligence gain.

## 7. UTN and incremental intelligence extension

### C-010 — Intelligence units as calling addresses

**Proposition:** Typed, versioned intelligence units can provide stable calling addresses for structures and methods.

**Scope:** Addressability is not intelligence by itself; resolution and execution require explicit semantics and conformance.

**Dependencies:** C-005, C-006. **Sources:** SPEC-001/005; EV-EX006. **Acceptance:** Resolve canonical identities, preserve ambiguity, reject incompatible inputs and verify native outputs (H-003). **Revision condition:** Unreliable resolution or excessive lifecycle cost limits the mechanism's useful scope.

### C-011 — UTN–language co-evolution

**Proposition:** UTN and intelligence languages may co-evolve through type discovery, organization, reuse and verified language extension.

**Scope:** Universal does not mean uniform. Multiple contextual types and organizational planes may coexist; proposed types are not automatically accepted.

**Dependencies:** C-007, C-010. **Sources:** LMSI-010; EV-EXT005. **Acceptance:** Longitudinal registry experiments measuring resolution, useful type growth, reuse, fragmentation and maintenance (H-003). **Weakening condition:** Growth increases ambiguity, duplication or lifecycle cost without compensating verified benefit.

### C-012 — Incremental extension without base-model updates

**Proposition:** Some system-level intelligence extensions can be delivered through context, external lexicons, method libraries and native interfaces without changing base-model parameters.

**Scope:** System capability is distinct from persistent parameter learning. External computation must be separately attributed.

**Dependencies:** C-007, C-010. **Sources:** LMSI-011; EV-EX006/008. **Acceptance:** Freeze the model, compare context-only, registry-only and native-tool interventions, and test end-to-end conformance (H-004, H-009). **Weakening condition:** No reliable gain at comparable total cost. Constructive availability of a tool does not establish LLM competence in selecting it.

## 8. World intelligence and architecture

### C-013 — World intelligence inheritance

**Proposition:** Inheriting language-mediated world knowledge and methods may reduce avoidable relearning cost.

**Scope:** Necessary grounding, observation and physical verification cannot be assumed away. Independent world-model routes may themselves inherit pretrained intelligence.

**Dependencies:** C-002, C-003, C-012. **Sources:** LMSI-012; EV-EX007; EV-EXT006. **Acceptance:** Compare cost to identical verified world-learning criteria, including misleading priors and strong pretrained non-language baselines (H-007). **Weakening condition:** Equal or higher total cost or worse reliability. Equal observation requirements in EXT-006 are explicitly retained.

### C-014 — Subject-driven selective world modeling

**Proposition:** Selecting local models and granularity according to subject objectives may improve resource-conditioned task performance.

**Scope:** Selectivity must retain critical constraints and support escalation when omitted state matters.

**Dependencies:** C-006, C-013. **Sources:** LMSI-013; EV-EX007. **Acceptance:** Compare selective and comprehensive models at equal task acceptance and safety criteria, including distribution shift (H-008). **Weakening condition:** Omitted state causes critical failure, poorer transfer or higher total cost.

### C-015 — World model ecology

**Proposition:** A coordinated ecology of heterogeneous world models may be preferable to a single monolithic model for heterogeneous objectives.

**Scope:** Strategic hypothesis, not a requirement that every task use multiple models. Coordination and consistency costs count.

**Dependencies:** C-010, C-014. **Sources:** LMSI-013; EXT-007. **Acceptance:** Compare modular, unified and hybrid systems with matched resources and task coverage (H-008). **Weakening condition:** Unified systems outperform the ecology after coordination, synchronization and verification costs. Architectural replacement remains an admissible outcome.

## 9. Cumulative evolution

### C-016 — Language–intelligence co-evolution

**Proposition:** Verified intelligence can be encoded as language resources for subsequent intelligence evolution, potentially yielding cumulative gains.

**Scope:** Accumulation is conditional on provenance, regression testing, independent evidence and controlled cost. More entries do not necessarily mean more intelligence.

**Dependencies:** C-008, C-011, C-012; C-015 is an optional world-model application, not a prerequisite. **Sources:** LMSI-014; SPEC-008; EV-EX008; EV-EXT008. **Acceptance:** Multi-round controlled trials with frozen evaluation sets, new held-out tasks, cost accounting and independent verification (H-010). **Weakening condition:** Drift, stagnation, regression, self-reinforcing errors or negative cumulative benefit.

## 10. Dependency and validation governance

The foundational distinctions C-001–006 support the engineering hypotheses C-007–009. C-010–012 supply addressability and incremental system mechanisms. C-013–015 extend the investigation to world intelligence. C-016 integrates verified resources across rounds. This is a research dependency graph, not a proof chain. A failed downstream hypothesis does not automatically invalidate its upstream analytical distinctions.

Use the H-001–H-010 identifiers exactly as defined in the companion ledger. C-003 and C-004 additionally require dedicated provenance and attribution protocols; do not silently treat H-001 as proof of an internal neural mechanism. For each experiment, preregister a primary outcome, a meaningful effect margin, critical conformance gates, resource budget and uncertainty procedure. Null or inconclusive results remain visible. An empirical claim may be supported in one domain and weakened in another.

## 11. Claim lifecycle and record contract

A claim may be proposed, under test, supported within scope, challenged, revised, superseded or retired. These lifecycle labels are separate from evidence levels. A challenge may coexist with support. Preserve the original proposition and append a revision with the reason, changed scope, evidence and affected dependencies. A materially different proposition receives a new ID linked to its predecessor; never silently recycle an ID. Evidence promotion requires the criteria in the ledger, not a vote or an LLM confidence score.

Illustrative machine-readable record (not a validated schema):

```yaml
ClaimID: C-007
Revision: 1
RegistryVersion: 0.1.0
Kind: H
Lifecycle: proposed
Proposition: Deliberately designed intelligence languages may improve effective intelligence.
Scope: Domain-conditioned, information-matched, resource-accounted comparisons.
Dependencies: [C-002, C-005, C-006]
HypothesisIDs: [H-001, H-004]
EvidenceLevel: E0
ConstructiveEvidence: [EV-EX003]
EmpiricalEvidence: []
Counterevidence: []
AcceptanceProtocol: null
CriticalGates: [semantic_fidelity, native_conformance]
Residuals: [comparative_learning_advantage_unmeasured]
Supersedes: null
RevisionHistory: []
```

The empty empirical evidence list is intentional. Do not infer empirical support from a linked constructive fixture. A future implementation should validate unique IDs, dependency existence, acyclicity of prerequisite edges, evidence references and revision lineage. Co-evolution feedback belongs in a separate process graph, where cycles are intentional.

## 12. Collective Relay and release obligations

Contributors may challenge a single claim without adopting the entire LMSI framework. A relay package should include the claim ID and revision, a faithful restatement, protocol, raw evidence, competing explanation, residual, proposed delta and regression obligations. Preserve the reader's cognitive path from ordinary language and SQL to perspective representation and method generation. This helps others reproduce the intellectual transition without requiring agreement with the strategic conclusion.

Prioritize information-matched SQL experiments, held-out method transfer, UTN lifecycle comparisons and world-learning cost studies. Preserve the distinction between low-cost MVP demonstrations and empirical validation. The registry makes no assertion of literature novelty, a measured LLM capacity ceiling, a universal Language Scaling law or superiority over independent world-model research.

Companion documents: [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), `TESTABLE-HYPOTHESES.md`, `BASELINES-AND-RELATED-WORK.md`, `OPEN-RESIDUALS-AND-RELAY.md`, and `MVP-VALIDATION-ROADMAP.md` (planned at this revision).

**Research principle:** Make every claim addressable, every boundary explicit, every empirical advantage falsifiable, and every verified delta relayable.
