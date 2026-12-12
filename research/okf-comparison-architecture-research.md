# LOKA Beyond a Knowledge Format — OKF Architecture Research

- **Status:** research
- **Date:** 2026-12-12
- **Scope:** LOKA as defined in this repository; compare its current architecture with Google's Open Knowledge Format (OKF).
- **Intent:** Determine whether LOKA can be characterized and developed as an operational knowledge architecture rather than only a knowledge-artifact format.
- **Evidence rule:** Distinguish implemented repository capabilities, normative specification claims, proposed extensions, and external OKF capabilities. Do not present proposals as implemented facts.

## 1. Research Question

Does LOKA extend beyond a knowledge format into an architecture for governed knowledge use and agent operations? Which architectural concepts in LOKA are complementary to OKF, and which could represent independent contributions that OKF does not attempt to standardize?

The central hypothesis is:

> LOKA can evolve from a governed knowledge vault into a portable operational knowledge architecture: a layer that governs how agents discover, interpret, evaluate, propose, approve, apply, and maintain knowledge while remaining independent of any specific agent runtime.

This is a hypothesis to validate, not a claim that LOKA already provides a complete agent runtime.

## 2. Current LOKA Baseline (Repository Evidence)

The current repository describes LOKA as a governed knowledge vault for AI coding agents. Its implemented design includes:

- Markdown Knowledge Artifacts with machine-parseable YAML frontmatter.
- Six canonical knowledge domains: profiles, behaviors, standards, workflows, tools, and meta.
- Progressive-disclosure retrieval through a generated index and a read contract.
- Deterministic Python tooling for formatting, indexing, lifecycle transitions, and transactional writes.
- A draft/test/active lifecycle, plus independent deprecation.
- A dual-master proposal/review workflow with read-only orchestrators and a privileged write worker.
- A human custodian approval gate, binding approval to a SHA-256 hash of the exact draft.
- Atomic writes, validation, index regeneration, and rollback on failure.
- Runtime-independent vault representation, with agent skills used for optional orchestration.

These capabilities already go beyond passive storage and syntax. They govern knowledge lifecycle and controlled mutation. However, the current architecture primarily governs the knowledge vault and its authoring process; it does not yet define a general-purpose runtime for task planning, multi-agent scheduling, tool execution, or system-wide policy enforcement.

## 3. Distinguish the Layers

Use the following conceptual separation when evaluating LOKA and OKF:

1. **Knowledge representation layer** — artifact structure, metadata, identifiers, relationships, provenance, schemas, and serialization.
2. **Knowledge governance layer** — validation, trust, lifecycle, ownership, review, approval, supersession, and auditability.
3. **Knowledge operations layer** — discovery, retrieval, interpretation, conflict handling, application, feedback, and controlled knowledge change.
4. **Agent coordination layer** — role contracts, delegation, task routing, handoffs, shared state, and coordination protocols.
5. **Execution/runtime layer** — actual tools, processes, permissions, isolation, scheduling, and execution monitoring.

Do not collapse these into one vague term. State which layer each capability belongs to and whether it is implemented, specified, partially supported, or only proposed.

## 4. Preliminary OKF Relationship

Treat OKF as a complementary standard and compare against its actual published specification and versioned capabilities. Verify all claims against primary sources and record exact specification versions and access dates.

The useful framing is not LOKA versus OKF:

- OKF may provide a standardized way to represent and exchange knowledge and associated evidence.
- LOKA may provide governance and operational conventions for how knowledge is curated, retrieved, assessed, approved, and applied.
- A future integration could allow LOKA artifacts to carry or map OKF-compatible provenance, trust, freshness, lifecycle, or attestation information without making LOKA dependent on OKF.
- LOKA could contribute patterns for governed knowledge operations, human approval, policy-aware retrieval, lifecycle control, and agent-facing contracts. These are potential contributions to discuss, not evidence that OKF adopts or needs them.

Do not state that OKF is only a file format without examining its latest scope. Also do not imply that OKF already specifies a complete agent runtime. Separate format, computation/attestation descriptions, governance, and runtime concerns precisely.

## 5. Comparison Matrix to Complete

For every row, record OKF support (native / partial / out of scope / unclear), LOKA support (implemented / specified / partial / proposed), exact evidence, interoperability, and a recommendation.

| Concern | Questions |
|---|---|
| Artifact identity and schema | How are stable identifiers, types, versions, and schema evolution handled? |
| Relationships and indexing | How are references, dependencies, catalogs, and progressive disclosure represented? |
| Provenance | Can claims and artifacts retain source lineage and transformation history? |
| Trust and verification | How are confidence, verification method, attestations, and evidence represented? |
| Freshness and validity | How are stale knowledge, review intervals, and expiry handled? |
| Lifecycle and supersession | How are drafts, validation, activation, deprecation, and replacement governed? |
| Custody and permissions | Who may propose, review, approve, and execute changes? |
| Human approval | Can approval be bound to an immutable draft or content hash? |
| Retrieval and application | How is relevant knowledge selected and applied to a task? |
| Conflict resolution | What happens when artifacts disagree or policy layers conflict? |
| Agent roles and delegation | Are roles, capabilities, responsibilities, and handoffs specified? |
| Tool governance | How are tool permissions, risk tiers, and action boundaries governed? |
| Computation and attestation | What computations can be described and verified, and what remains runtime-specific? |
| Audit and rollback | Can operations be traced, reproduced, and safely reversed? |
| Portability | Can the architecture work across different agent runtimes and host projects? |

## 6. Potential LOKA Contributions Beyond a Knowledge Format

Investigate these as candidate architectural contributions. Do not add them to the normative schema until justified.

### 6.1 Governed Knowledge Lifecycle
A complete and enforceable lifecycle for proposing, reviewing, approving, testing, activating, superseding, and deprecating knowledge.

### 6.2 Human-Bound Authorization
Approval explicitly bound to the exact reviewed content, with integrity verification at execution time. Evaluate whether this can be generalized beyond file writes to other knowledge-affecting operations.

### 6.3 Policy-Aware Retrieval
Retrieval that does not merely find relevant content but evaluates applicability, authority, freshness, conflicts, and scope before knowledge is used.

### 6.4 Knowledge Application Contract
An explicit contract describing how an agent must consume knowledge, identify applicable artifacts, disclose conflicts, avoid inventing missing policy, and escalate ambiguity.

### 6.5 Agent Role and Delegation Contracts
Portable descriptions of role responsibilities, read/write boundaries, review independence, and handoff requirements. Identify what belongs in LOKA versus a host runtime.

### 6.6 Controlled Knowledge Mutation
A deterministic transaction boundary for knowledge changes, including validation, integrity checks, atomicity, rollback, and audit evidence.

### 6.7 Operational Feedback
A governed route for observations from execution to become candidate knowledge, without allowing agents to silently rewrite authoritative policy.

## 7. Architectural Boundary — What LOKA Should Not Pretend to Be

Unless separately implemented, LOKA should not claim to be an agent runtime, scheduler, task queue, tool-execution sandbox, general authorization engine for every host application, vector database, semantic retrieval engine, or cryptographic attestation platform merely because it records a verification field or hash.

LOKA can define portable contracts and interfaces for such systems without implementing them.

## 8. Proposed Research Method

1. Read the current LOKA README, operating contract, consumption contract, schema, skills, CLI, and relevant tests. Build a capability inventory with implementation evidence.
2. Retrieve the current primary OKF specification and version history. Verify what OKF actually standardizes, especially provenance, trust, freshness, lifecycle, attested computation, and runtime boundaries.
3. Complete the comparison matrix. Distinguish direct overlap from analogous terminology.
4. Identify interoperability mappings and gaps. Avoid changing the existing LOKA schema merely to mirror OKF fields.
5. Propose a layered architecture and define the boundary between the LOKA knowledge vault, governance/operations contracts, and external agent runtimes.
6. Write recommendations as Architecture Decision Records (ADRs), with alternatives, consequences, migration cost, and compatibility impact.
7. Only then propose implementation issues or schema changes. Preserve backward compatibility unless an explicit versioned migration is justified.

## 9. Expected Deliverables

- `research/okf-comparison.md` — sourced, version-aware comparison and completed matrix.
- `architecture/loka-layered-architecture.md` — clear architecture model with implemented/specification/proposal status.
- `architecture/adr/` — decision records for any recommended changes.
- A short README positioning proposal only after the research is complete.

If the repository's existing structure uses different canonical locations or conventions, adapt paths to those conventions rather than creating duplicate structures.

## 10. Decision Criteria

LOKA should be described as more than a knowledge format only to the extent that repository evidence supports it. A defensible positioning is likely governed operational knowledge architecture if the research confirms that its lifecycle, custody, retrieval, review, and controlled mutation mechanisms form a coherent system beyond representation alone.

The research must answer both directions:
- What can LOKA gain from OKF's standardization and interoperability?
- What can LOKA contribute as a reusable operational/governance architecture that OKF does not currently define?

The final conclusion must include uncertainties, missing capabilities, and concrete next steps. No claims of influence, adoption, or endorsement by Google or OKF maintainers without direct evidence.

## 11. Primary Sources

- LOKA repository: https://github.com/Budtender3000/loka-master
- LOKA baseline files: `README.md`, `.agents/loka-brain/LOKA.md`, `.agents/loka-brain/schema.md`, `.agents/AGENTS.md`, `.agents/skills/loka/`, and CLI/tests under `.agents/skills/loka/scripts/`.
- OKF: locate and cite the official project/specification sources; record the exact version and date consulted. Do not rely on secondary summaries for normative claims.