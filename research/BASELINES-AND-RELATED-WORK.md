# LMSI — Baselines and Related Work

**Language-Mediated Structural Intelligence (LMSI)**  
**Version:** 0.1.0 | **Research date:** 2026-11-29  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Selective foundational literature map and proposed comparison protocols; not a systematic review or a report of benchmark superiority.

> Do not only scale the learner. Scale the language it learns.

## 1. The reader's starting point

Start with a familiar engineering task: a database analyst uses natural language to request a SQL query. A successful query is evidence that a particular question can be translated into an executable representation. But who selected the question? What alternative baselines, time windows, aggregation levels and business objectives should be considered? Which methods generate useful new perspectives when the schema changes?

This transition from executing a selected question to generating and validating questions illustrates the LMSI research opportunity. It does not imply that earlier SQL, business intelligence or automated discovery research ignored these problems. Rather, it gives us a concrete starting point for comparing existing approaches with a proposed intelligence-language intervention.

Language Scaling denotes deliberate engineering of the structural, operational, methodological and evolutionary content of learning resources. It is not an established mathematical scaling law. LMSI asks whether such engineering improves recoverable or executable intelligence under specified resource constraints, including when the underlying learner is held fixed.

## 2. Relationship to established language engineering

Controlled natural languages (CNLs) and domain-specific languages (DSLs) are important precedents, not weak straw-man competitors. Kuhn [R1] surveys engineered languages along a spectrum between natural and formal expression. Mernik, Heering and Sloane [R2] discuss the decision and development problems involved in constructing DSLs.

LMSI inherits the importance of explicit semantics, domain analysis, constrained syntax, parsability and usability. Its proposed research emphasis is the co-design of languages for AI learning, method discovery, transfer, native computation and verified evolution. A conventional DSL that already supports these properties may be an excellent implementation substrate. A new syntax is not required merely to demonstrate conceptual independence.

The key competitive questions are whether a structured representation improves recovery compared with a semantically matched natural-language description, whether a method representation improves transfer, and whether the resulting benefits exceed construction and maintenance costs. These questions are covered by H-001, H-002, H-004 and H-005.

## 3. Literature map and proposed research distinctions

The following map identifies overlap, relevant baselines and questions for further literature retrieval. The references at the end are illustrative foundational anchors; entries without a verified bibliographic anchor are research-search categories rather than claims about particular publications.

| Research family | Shared ground | LMSI comparison question |
|---|---|---|
| CNL and DSL [R1–R2] | Engineered domain semantics and constrained expression | Does method-bearing language improve learner recovery and transfer beyond ordinary DSL design? |
| Ontologies, semantic web, knowledge graphs | Typed relations, identifiers, inference, interoperability | Does UTN add measurable value over established identifiers, schemas and ontology mappings? |
| Formal methods and intermediate representations | Explicit semantics, compilation and conformance | Can language-mediated recovery preserve executable semantics and expose residuals? |
| Neuro-symbolic AI | Learned and symbolic components working together | Does the proposed language interface improve integration or merely rename an existing interface? |
| Program synthesis, inductive programming, library learning | Search for executable procedures and reusable abstractions | Can method language improve discovery of applicable procedures on unseen tasks? |
| Prompt engineering, retrieval, context learning | External knowledge and instructions without retraining | Does the structure of supplied intelligence matter after information access is matched? |
| Synthetic curricula and training-data engineering | Deliberate choice of what a learner studies | Can language design be separated experimentally from data quality, quantity and curriculum? |
| Tool learning [R3] | Learning when and how to invoke external operations | Does explicit method and residual governance improve selection and verified reuse? |
| Text-to-SQL [R4], OLAP and visual analytics | Query generation, execution, exploratory views | Does perspective generation improve discovery and decision relevance beyond query accuracy? |
| World models, model-based RL and embodied AI | Predictive dynamics, interaction and planning | When does inherited linguistic intelligence reduce exploration costs without reducing grounding quality? |
| Open-source knowledge and software ecosystems | Shared artifacts, versions, review and reuse | Does a verified cognitive-path and residual relay provide additional cumulative benefit? |

These distinctions are proposed research questions, not claims that existing approaches lack the listed capabilities. The appropriate comparison may be a hybrid of multiple established approaches rather than a single paper.

## 4. Language Scaling versus conventional scaling

Parameter scaling, data scaling and compute scaling concern different but interacting resource variables. Language Scaling is proposed as an intervention on the organization of information and methods. It is not necessarily orthogonal to the other variables: a new representation changes tokenization, sequence length, training distributions and perhaps model requirements.

A fixed-checkpoint experiment can isolate some representation effects, but cannot establish a pretraining scaling law. Conversely, a training study must distinguish language grammar, semantic content, curriculum, token budget and compute. Run both information-matched and resource-matched comparisons; do not treat shorter syntax as evidence of equivalent information. Report inference and lifecycle costs separately.

Relevant retrieval targets include neural scaling laws, compute-optimal training, data quality, synthetic textbooks, curriculum learning and tokenizer design. The initial release does not claim an exhaustive review of those literatures.

## 5. Competitive baseline contract

Use the common arms in [Testable Hypotheses](TESTABLE-HYPOTHESES.md). All task splits, available data, evaluation rules and model versions must be recorded.

| Arm | Configuration | Purpose |
|---|---|---|
| A | Ordinary natural language + SQL | Practical starting point |
| B | Information-matched detailed natural language | Control for additional semantic content |
| C | Perspective Representation Language (PRL) | Representation intervention |
| D | PRL + Perspective Generation and Method Language (PGML) | Method-resource intervention |
| E | D + UTN + native verification + residual feedback | Full proposed system |
| F | Strong conventional DSL, code or tool system | Competitive alternative |

Add D-NL, a detailed natural-language version of the same methods and counterexamples supplied to D. Add E-minus-UTN, E-minus-verification and E-minus-feedback ablations. Arm F must be tuned fairly and allowed the same relevant external resources. If F has different operational affordances, document the difference and report both matched and practical configurations.

Compare C–B for representation, D–D-NL for method representation and E–D for net system intervention. D–C alone confounds additional method knowledge with its representation. Do not infer a pure language gain from E–A.

## 6. Minimum benchmark portfolio

### 6.1 Structural recovery and conformance

Use [EX-002](../examples/EX-002-Language-to-Scoring-Tree-Round-Trip.md) as a deterministic fixture. Construct unseen scoring trees and rule graphs with thresholds, ties, uncertainty and missing values. Compare plain descriptions, detailed natural language, structured JSON, conventional executable rules and LMSI language units. Check structural equivalence and independent execution on boundary cases, rather than merely evaluating plausible explanations. A critical semantic mismatch fails acceptance even if average scores agree.

### 6.2 SQL perspectives and method generation

Use [EX-003](../examples/EX-003-SQL-Perspective-Representation-Lab.md) and [EX-004](../examples/EX-004-SQL-Perspective-Generation-and-Transfer-Lab.md) as starting fixtures. Compare fixed-view SQL generation, conventional OLAP operations, explicit business rules, an exploratory analysis agent and the PRL/PGML arms. Spider 2.0 [R4] is an external reference for enterprise SQL workflows; it is not itself a benchmark for discovering valuable perspectives absent a specified query.

Create a separate discovery task with multiple defensible views, hidden anomalies and misleading aggregations. Independent assessors evaluate validity, distinctness, decision relevance and supporting evidence under a declared subject objective. Report execution correctness independently. Hold out complete schemas and domains for transfer.

### 6.3 UTN and method reuse

Use [EX-006](../examples/EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md). Compare a flat dictionary, qualified namespaces, an ontology-based registry, retrieval over documentation and a UTN implementation. Give each baseline alias handling, version pinning and equivalent metadata wherever practical. Measure correct resolution, ambiguity preservation, unsafe binding rate, cross-domain transfer and lifecycle cost. A larger vocabulary is not evidence of more intelligence.

### 6.4 World intelligence

Use [EX-007](../examples/EX-007-LLM-Assisted-Selective-World-Modeling-Lab.md). Compare a known physics simulator, an observation-driven learner, a model-based planning baseline, an LLM-proposed model with independent feedback, and a WIL/native-model hybrid. Distinguish pre-existing knowledge from privileged information. Compare observations, interactions, compute and return or prediction error at matched acceptance criteria. Include environments where language priors are wrong or irrelevant. Prior knowledge may help or harm; independent learning may be cheaper for some tasks.

### 6.5 Evolution and open relay

Use [EX-008](../examples/EX-008-Language-Intelligence-Co-Evolution-Lab.md). Compare isolated development, ordinary versioned code and documentation, shared method libraries, and a structured collective relay package. Evaluate changes on new tasks and historical regressions. Include invalid contributions, conflicting versions and negative transfer. Count review, maintenance and dependency costs. A useful relay must preserve the evidence and the remaining ignorance, not just a successful artifact.

## 7. Evaluation and attribution rules

Report paired differences by task family with uncertainty intervals. Pre-register primary endpoints, acceptance thresholds and minimum practically meaningful effect after a pilot. Track failed calls and abstentions, not only successful outputs. For API models, document version uncertainty and unavailable compute measurements. Avoid benchmark contamination by holding out task families and auditing retrieval sources.

Measure at least the following dimensions: structural recovery, operational correctness, method transfer, validated perspective coverage, critical conformance failures, residual localization, resource usage and lifecycle cost. Do not average away critical failures. Token counts, money, latency and human effort should be separately visible before any weighted cost aggregation.

A null result is useful: it can localize which language construction, learning regime or task condition does not deliver the proposed dividend. A negative result should not be hidden by redefining the task after inspection.

## 8. Claim-to-baseline map

| Hypothesis | Principal competitive control |
|---|---|
| H-001 | Information-matched natural language and ordinary structured schema |
| H-002 | Matched natural-language methods and reusable code library |
| H-003 | Namespace/ontology/registry with equivalent metadata |
| H-004 | Frozen learner with matched information and resources |
| H-005 | Conventional DSL compression and lifecycle accounting |
| H-006 | Additive and smooth component-effect models |
| H-007 | Observation-driven and prior-assisted world learning |
| H-008 | Fixed, unified and conventional adaptive model selection |
| H-009 | Existing formal validation and tool-assisted execution |
| H-010 | Versioned shared artifacts without the additional LMSI relay protocol |

See [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md) for definitions and [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) for evidence maturity. These controls are planned; no new comparative results are reported here.

## 9. Novelty and counterevidence governance

The proposed contribution is a research synthesis and testable engineering program, not priority over all artificial languages, knowledge representation, method learning or hybrid AI. Similar mechanisms may already exist under other names. Record partial equivalence, rediscovery and prior implementation as useful intelligence inheritance.

A related-work record should include citation, mechanism, task scope, evaluation regime, overlapping claim IDs, differences, limitations, and an actionable baseline. Record whether the full paper, abstract or project description was inspected. When a prior system implements an LMSI mechanism, compare against it and revise novelty language rather than inventing an artificial distinction.

Priority questions for Relay include existing method-bearing DSLs, library-learning systems, semantic-layer query discovery, language-conditioned world models, ontology federation, and verified continual learning. Search across venues and disciplines, follow citation chains and retain disconfirming work. A later systematic review should publish search strings, search dates, screening criteria and exclusion reasons.

## 10. Selected foundational references

- **R1.** Tobias Kuhn (2014). A Survey and Classification of Controlled Natural Languages. *Computational Linguistics*, 40(1), 121–170. https://doi.org/10.1162/COLI_a_00168 ; https://aclanthology.org/J14-1005/ . Bibliographic record and survey summary consulted.
- **R2.** Marjan Mernik, Jan Heering and Anthony M. Sloane (2005). When and How to Develop Domain-Specific Languages. *ACM Computing Surveys*, 37(4), 316–344. https://doi.org/10.1145/1118890.1118892 . Bibliographic record and abstract consulted.
- **R3.** Timo Schick et al. (2023). Toolformer: Language Models Can Teach Themselves to Use Tools. https://arxiv.org/abs/2302.04761 . Abstract consulted; relevant to learned API selection and invocation, not evidence for LMSI superiority.
- **R4.** Fangyu Lei et al. (2024 preprint; ICLR 2025). Spider 2.0: Evaluating Language Models on Real-World Enterprise Text-to-SQL Workflows. https://arxiv.org/abs/2411.07763 ; https://spider2-sql.github.io/ . Project description and citation consulted; no leaderboard comparison is asserted.

These selected sources are starting anchors, not comprehensive coverage. No claim of having read every cited paper in full is made. The remaining research families in Section 3 require targeted bibliographic expansion before any strong priority assertion.

## 11. Internal research continuity

LMSI connects language-mediated learning with earlier SI work on structural intelligence frameworks, LLM boundaries, intelligence spillover, method learning, world entities, constrained delta evolution and UTN organization. These connections motivate hypotheses but are not independent external evidence. The executable fixtures in this repository test specified deterministic mechanisms; they do not establish the comparative performance of learned systems.

## 12. Collective Relay invitation

Contributions that identify stronger baselines, equivalent prior work, counterexamples, or cheaper implementations are especially valuable. Preserve the problem, competing mechanism, executable evidence, cost accounting and open residual so another researcher can continue without repeating the entire discovery process.

**Research principle:** inherit established intelligence, compete against its strongest available implementation, verify the proposed delta, and relay the evidence regardless of outcome.
