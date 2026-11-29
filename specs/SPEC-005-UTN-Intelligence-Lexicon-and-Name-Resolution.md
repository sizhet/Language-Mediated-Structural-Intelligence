# SPEC-005 — UTN Intelligence Lexicon and Name Resolution

**Project:** Language-Mediated Structural Intelligence (LMSI)  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Research date:** 2026-11-29  
**Status:** Proposed research specification; not a ratified interoperability standard  
**License:** Apache-2.0

> Do not only scale the learner. Scale the language it learns.

## 1. Purpose and scope

A conventional dictionary explains what a word means. An intelligence lexicon must additionally help a learner discover what structure the word denotes, what methods can be called through it, when those methods apply, and what evidence supports their use.

Universal Type and Name (UTN) is proposed here as the organization and resolution infrastructure for growing Language Intelligence Units (LIUs). It connects natural-language terminology, artificial intelligence languages, native computational interfaces, and reusable method resources. The objective is not to impose one language on every domain, but to make heterogeneous intelligence resources discoverable and interoperable where their contracts permit it.

This specification extends [SPEC-001](SPEC-001-Language-Intelligence-Unit.md), particularly its identity and resolution requirements. It supports the pattern, perspective, and generation interfaces of SPEC-002 through SPEC-004. It does not define a global registry authority, universal ontology, formal grammar, or mandatory model-training architecture.

## 2. Design principles and normative terms

MUST, MUST NOT, SHOULD, and MAY indicate requirements, prohibitions, recommendations, and permissions within this proposed specification.

- **Universal does not mean uniform:** preserve local languages and independently governed namespaces.
- **Name is not intelligence:** naming a method does not establish its correctness or availability.
- **Type is contextual:** one unit may participate in several compatible or competing classifications.
- **Resolution before composition:** establish semantic identity and applicability before connecting units.
- **Conformance before runtime:** successful resolution is necessary but not sufficient for execution.
- **Explicit leftover:** preserve uncertainty, rejected alternatives, OTHERS, and unresolved mappings.
- **Evolution without historical erasure:** preserve pinned references and the evidence behind revisions.

## 3. Lexicon architecture

![UTN-based growing intelligence lexicon](../figures/Fig-008-UTN-Based-Growing-Intelligence-Lexicon.png)

*Figure 8. Proposed organization of language resources, UTN resolution, native interfaces, and evidence-driven evolution.*

| Component | Responsibility |
|---|---|
| LIU registry | Store immutable published revisions of intelligence units |
| Type registry | Define type contracts, memberships and relationships |
| Alias index | Retrieve names, translations and contextual expressions |
| Mapping registry | Record typed cross-domain correspondences and limitations |
| Resolver | Retrieve, filter, assess and return candidate sets |
| Dependency checker | Verify pinned dependencies and composition contracts |
| Evidence store | Retain tests, provenance, confidence and residuals |
| Evolution controller | Govern proposals, acceptance, deprecation and migration |

These are logical components. A local MVP MAY implement them in a single repository. A distributed implementation SHOULD identify registry ownership, trust policies, synchronization behavior and conflict handling explicitly.

## 4. Identity and reference contract

The identity envelope of SPEC-001 remains unchanged: name, type and version. Namespace is an additional resolution qualifier; it MAY be supplied by a registry context or an explicit reference. A canonical revision key is the tuple `(namespace, name, version)`. Type is a separately checked semantic contract, not a substitute for identity.

Names SHOULD be stable and human-readable. Hierarchical segments MAY aid retrieval, but MUST NOT imply inheritance merely through spelling. Versions MUST identify immutable published semantic revisions. A reference used for execution MUST resolve to an exact revision, including its namespace. Version ranges and unqualified names MAY be used during discovery, but MUST be pinned before operational use.

An implementation SHOULD retain a content digest for published records and dependency manifests. A conflicting record under the same canonical revision key MUST be quarantined rather than silently overwritten. Missing pinned revisions MUST be reported as unavailable; the resolver MUST NOT silently substitute the latest version.

## 5. Type contracts and multi-plane organization

A type record SHOULD specify its identity, definition, applicability, required capabilities, structural constraints, relationships, provenance and residuals. Type relationships MUST distinguish at least specialization, composition, contextual membership and approximate correspondence.

| Organizational plane | Example |
|---|---|
| Semantic | Temporal comparison |
| Operational | SQL aggregation or signed difference |
| Method | Baseline-selection method |
| Perspective | Customer-retention investigation |
| Evidence | Independently tested or provisional |
| Evolution | Candidate, reviewed, superseded |

The same LIU can be indexed on several planes without duplicating its canonical identity. A plane is an organizational view, not necessarily a separate physical store. Membership in one plane MUST NOT automatically imply membership in another.

Specialization MUST preserve the applicable parent contract before substitutability is asserted. Cycles in declared strict specialization MUST be rejected; other graph cycles MAY be valid if their interpretation is explicit. A type match alone MUST NOT authorize composition: units, constraints, effects and applicability also require checking.

## 6. Lexicon entries and mappings

Each LIU MUST satisfy SPEC-001's minimum information model. Lexicon metadata MAY be stored separately so that indexing changes do not alter the meaning of an immutable LIU revision. Aliases SHOULD carry language, domain, context and provenance. An alias can point to several units; it is not an assertion of equivalence.

Mappings SHOULD identify source and target revisions, direction, relation kind, scope, transformation requirements, evidence and residuals. The proposed relation kinds are exact-for-scope, narrower, broader, approximate, incompatible and unknown. Exact-for-scope requires an explicit scope and supporting checks; it does not establish universal equality. Approximate mappings MUST NOT be treated as transitive equivalence.

For example, purchase frequency and purchase interval may be related, but their reciprocal relationship depends on the observation definition and sampling conditions. A mapping that ignores censoring or irregular observation windows can produce incorrect decisions. Preserve these conditions as part of the mapping, rather than hiding them behind a shared label.

## 7. Illustrative exchange records

The following YAML extends the temporal-divergence example of SPEC-001. It is an illustrative interchange proposal, not a formal serialization standard. The registry qualifier is outside the LIU envelope.

```yaml
namespace: lmsi.retail
unit:
  identity:
    name: Perspective.Temporal.Divergence
    type: Perspective
    version: 0.1.0
  semantics:
    definition: Compare recent behavior against a declared historical baseline.
    purpose: Identify candidates for investigation.
    context: Retail customer analysis
    applicability: Comparable observation windows and sufficient records
  structure:
    inputs:
      - {name: recentRate, type: Decimal, unit: purchases_per_day}
      - {name: baselineRate, type: Decimal, unit: purchases_per_day}
    operators:
      - {ref: Operator.SignedDifference, version: 0.1.0}
    outputs:
      - {name: delta, type: Decimal, unit: purchases_per_day}
  execution:
    nativeInterfaces:
      - {engine: SQL, operation: signed_difference, status: proposed}
    constraints:
      - Rates must be nonnegative and use identical units.
      - Missing rates must not be silently replaced by zero.
  validation:
    conformance: untested
    residuals:
      - id: R-002
        description: Seasonality and causal interpretation remain unresolved.
        status: open
  evolution:
    provenance:
      source: LMSI illustrative example
index:
  aliases:
    - {text: temporal divergence, language: en, domain: retail}
    - {text: 时间差异, language: zh, domain: retail}
  planes:
    semantic: [TemporalComparison]
    perspective: [CustomerInvestigation]
```

The alias index is illustrative and does not establish that the Chinese phrase is an exact translation in every context. The local operator reference requires resolution in the declared namespace. The proposed SQL interface is not dispatchable until its full operational contract is validated.

## 8. Name-resolution request and response

A resolution request SHOULD declare the expression, namespace or search scope, requested type and capability, subject objective, context, input/output expectations, version constraints and resource budget where relevant.

```yaml
request:
  expression: temporal divergence
  namespaces: [lmsi.retail, lmsi.maintenance]
  requestedType: Perspective
  requestedCapability: structural
  context:
    domain: retail
    objective: investigate declining purchase frequency
  expectedInputUnit: purchases_per_day
  versionConstraint: 0.1.0
```

A response MUST distinguish `resolved`, `ambiguous`, `unresolved`, `incompatible` and `unavailable` outcomes. It SHOULD return candidates with canonical revision keys, match explanations, compatibility checks, evidence, confidence scope and residuals. A resolved outcome means a justified selection for the requested scope; it does not certify every capability of the unit.

## 9. Resolution algorithm

1. Normalize the expression without discarding its original form, language or context.
2. Identify requested capabilities, namespace policies and version constraints.
3. Retrieve exact names, aliases, type-index matches and optional semantic candidates.
4. Apply hard identity, version, type, permission and structural compatibility checks. Unknown mandatory compatibility is not a pass.
5. Evaluate remaining candidates using contextual relevance, semantic correspondence and supporting evidence.
6. Select a candidate only when the applicable acceptance policy is satisfied; otherwise return alternatives or an unresolved result.
7. Pin the selected revision and record the resolution trace, registry snapshot and unresolved differences.
8. For operational requests, perform the separate native execution and dependency checks of SPEC-001.

Candidate retrieval MAY use embeddings, LLM interpretation, graph traversal or deterministic indexes. None of these methods alone establishes semantic identity. A resolver SHOULD expose which retrieval and evaluation methods contributed to its result.

An implementation MAY use a weighted score over semantic fit, contextual fit, evidence and retrieval cost after hard filtering. Weights, missing-value policy, thresholds and tie policy MUST be declared if scores determine acceptance. Scores MUST NOT be presented as calibrated probabilities without calibration evidence. Incompatible candidates cannot become eligible merely by obtaining a high similarity score.

## 10. Worked resolution fixture

Assume the retail entry above and a maintenance entry with the same local name, but with vibration rates measured in millimeters per second. Both have version 0.1.0 and both are indexed under temporal divergence.

| Request | Expected resolution |
|---|---|
| Retail context and purchases/day | Retail candidate, if structural contract checks pass |
| Maintenance context and mm/s | Maintenance candidate, if its contract checks pass |
| No context or input unit | Ambiguous; preserve both candidates |
| Retail pinned key, revision missing | Unavailable; no silent substitution |
| Retail operational request | Block dispatch while native interface remains proposed |

For recentRate = 0.1 and baselineRate = 0.2 purchases/day, the expected signed difference is -0.1 purchases/day. This hand-derived fixture is consistent with SPEC-001. It is not a measured execution result and does not establish churn or causal explanation.

## 11. Growing types, OTHERS and competing definitions

An unresolved expression SHOULD produce a residual rather than a fabricated canonical name. The system MAY create a provisional LIU or type candidate when the expression has sufficient research value. Provisional identifiers MUST be distinguishable from accepted registry entries.

OTHERS is an explicit holding category for observations that current types cannot adequately organize. It MUST NOT act as a wildcard satisfying every type constraint. Candidate types can be refined through examples, counterexamples, differential comparison and controlled transfer. Competing definitions MAY coexist in separate namespaces or revisions with explicit scope.

LLMs MAY propose a type, estimate its relationship to existing types, and suggest a second organizational plane. Their proposals SHOULD retain the rationale and evidence gaps. Acceptance requires accountable review and appropriate tests. Type merging MUST preserve relevant distinctions, historical references and unresolved disagreements.

## 12. Composition and method calling

UTN references enable PRL perspectives and PGML generation methods to reuse operators, evaluation units and other methods. Composition MUST check input/output semantics, units, preconditions, postconditions, state effects, permissions and resource bounds. Recursive method calls MUST declare termination or bounded evaluation conditions.

A resolved generation method MAY propose a new perspective or another method. Its output remains a candidate until the declared evaluation and acceptance process succeeds. Name resolution itself MAY be represented as a method LIU, enabling alternative retrieval, disambiguation and evaluation methods to be learned and compared. Such recursion MUST NOT allow a resolver to grant itself execution authority or approve its own unverified changes.

The execution boundary remains separate from the lexicon. A native adapter MUST validate the actual arguments and authorized effects; a name or registry entry cannot bypass that boundary.

## 13. Governed evolution and collective relay

The lifecycle follows SPEC-001: draft, candidate, reviewed, validated-for-scope, deprecated or superseded, with rejection and quarantine where applicable. Each semantic revision SHOULD record its parent, changed fields, rationale, evidence, compatibility implications and residuals.

A relay package SHOULD contain the LIU revision, dependency manifest, type and mapping records, applicable tests, evidence, known failures, provenance and migration instructions. Recipients SHOULD revalidate relevant contracts under their own environment and trust policy. Registry synchronization MUST NOT silently resolve conflicting definitions by timestamp alone.

The proposed UTN–Language Co-Evolution loop is:

```text
Language intelligence stock
  -> structural discovery and residual localization
  -> candidate LIUs, types and mappings
  -> reviewed lexicon extension
  -> LLM interpretation, learning and method calling
  -> native validation and counterexamples
  -> governed delta and collective relay
  -> enriched language intelligence stock
```

The loop is a research architecture, not evidence that repeated iteration necessarily improves intelligence. Negative dividends and failed mappings are legitimate relay outputs.

## 14. Conformance test suite

| Test | Fixture or action | Expected outcome |
|---|---|---|
| T01 | Missing required LIU identity field | Reject record |
| T02 | Same canonical key, different published content | Quarantine conflict |
| T03 | Exact pinned revision unavailable | Return unavailable |
| T04 | Same alias in two domains, no context | Return ambiguity |
| T05 | Retail context and matching input unit | Select compatible candidate under policy |
| T06 | High similarity but incompatible units | Exclude from operational selection |
| T07 | Approximate mapping chained as exact equality | Reject unsupported inference |
| T08 | Multiple compatible plane memberships | Preserve memberships and identity |
| T09 | Cycle in strict specialization | Reject type relationship |
| T10 | OTHERS used as executable wildcard | Block dispatch |
| T11 | Proposed native interface requested for execution | Block dispatch |
| T12 | Missing dependency in composite method | Block operational composition |
| T13 | Recursive call without termination bound | Block dispatch |
| T14 | LLM proposes unreviewed semantic revision | Retain candidate status |
| T15 | Deprecated pinned revision remains available | Resolve with status and applicable policy |
| T16 | Relay package with mismatched digest | Quarantine and report discrepancy |

These are proposed acceptance tests. No resolver implementation or test execution is claimed in this release.

## 15. Bottom-up MVP and Language Scaling evaluation

Start with two local namespaces, a small set of metric, operator, perspective and method LIUs, a deterministic alias index and a typed resolver. Implement immutable revisions, ambiguity responses, dependency checking and a resolution trace before introducing LLM-assisted retrieval. Add a read-only SQL adapter only after the relevant contracts are validated.

Compare four conditions using the same base model, tasks, authorized tools and comparable budgets: detailed natural language with matched definitions; structured LIUs without a shared resolver; LIUs with deterministic UTN resolution; and LIUs with UTN plus LLM-assisted candidate discovery. Add a separate evolution treatment after the initial comparison. Record differences in available information and tool access rather than attributing all gains to language form.

Measure correct resolution, false acceptance, ambiguity handling, structural recovery, valid method composition, held-out transfer, token and latency costs, lexicon construction and maintenance costs, and residual discovery. Use independent reference judgments and held-out aliases, contexts and schemas. Report abstention and failure rates alongside successful calls.

A positive Language Extension Intelligence Dividend (LEID) requires useful improvements relative to the costs and risks of the extension. A larger lexicon or more elaborate type graph is not itself a positive result. If ordinary prose or a simpler local index performs equally well at lower lifecycle cost, the additional UTN machinery is not justified for that scope.

## 16. Open research questions

- Which type relationships can be transferred across domains without erasing operational differences?
- When does a second organizational plane improve discovery enough to justify maintenance cost?
- How should weak evidence, competing classifications and context-sensitive aliases influence resolution?
- Can method learning improve resolution policies on held-out tasks without increasing false acceptance?
- What registry federation and trust mechanisms preserve local autonomy while enabling collective relay?
- Which language extensions should remain external resources, and which merit model adaptation?

The global naming policy, formal schema, score calibration, federation protocol and security model remain open implementation work. This specification does not claim novelty over existing ontology, namespace, type-system or semantic-retrieval techniques without comparative research.

## 17. Related documents and relay invitation

- [LMSI-010 — UTN-Based Growing Intelligence Languages](../papers/LMSI-010-UTN-Based-Growing-Intelligence-Languages.md)
- [LMSI-009 — Language Extension Intelligence Dividend](../papers/LMSI-009-Language-Extension-Intelligence-Dividend.md)
- [SPEC-001 — Language Intelligence Unit](SPEC-001-Language-Intelligence-Unit.md)
- [SPEC-002 — Language-to-Structure Pattern Interface](SPEC-002-Language-to-Structure-Pattern-Interface.md)
- [SPEC-003 — Perspective Representation Language](SPEC-003-Perspective-Representation-Language.md)
- [SPEC-004 — Perspective Generation and Method Language](SPEC-004-Perspective-Generation-and-Method-Language.md)
- [SPEC-006 — Language Structure Round Trip and Conformance](SPEC-006-Language-Structure-Round-Trip-and-Conformance.md)
- [SPEC-008 — Language Intelligence Evolution and Relay](SPEC-008-Language-Intelligence-Evolution-and-Relay.md)
- [EX-006 — UTN Intelligence Lexicon and Method Calling Lab](../examples/EX-006-UTN-Intelligence-Lexicon-and-Method-Calling-Lab.md)
- [EXT-005 — UTN Language Co-Evolution and Multi-Plane Organization](../extensions/EXT-005-UTN-Language-Co-Evolution-and-Multi-Plane-Organization.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Researchers are invited to contribute small lexicons, competing type definitions, ambiguous expressions, failed mappings, resolution methods and reproducible tests. A useful relay need not solve global naming: it can demonstrate one measurable improvement or expose one consequential residual.

**UTN should make intelligence addressable without making intelligence uniform.** Through governed language growth, the organization of intelligence may itself become a resource for generating intelligence.
