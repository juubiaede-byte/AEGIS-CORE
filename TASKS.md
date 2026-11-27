# AEGIS — Stable Task Register

This file is the canonical task register. Task IDs are permanent: C01-T01 means Chapter 01, Task 01. Do not renumber or silently remove tasks. Add new tasks with the next unused ID in that chapter.

## Required record for every task
- ID and objective
- Dependencies
- Files expected to change
- Acceptance criteria
- Test / verification method
- Evidence (commit, output, source, or reproducible steps)
- Status and blocker, if any

## Chapter 01 — Cahier des charges
- C01-T01 — Define mission, users and primary use cases. **Status: En cours.** Owner-only use is accepted (DEC-009). Four core missions are accepted: discover, investigate, experiment safely in isolated labs, and learn from documented results. Detailed non-technical reports, a technical annex and a truthful copy-ready disclosure message are required (DEC-010). Lab-to-real transition uses a screenshot of the security-team conversation as the preferred authorization-evidence submission method (DEC-012), followed by scope review and per-run approval. The screenshot is assessed rather than automatically trusted. AEGIS must also be designed to consult compatible external AI assistants when it reaches a research limit, using permitted provider access, honest agent identity, minimal context sharing and independent validation of replies (DEC-013). Final validation of the complete mission/use-case wording remains pending.
- C01-T02 — Define functional requirements and measurable success criteria. **Status: À faire.**
- C01-T03 — Define exclusions, safety boundaries and authorization policy. **Status: À faire.** Must include the real-test action after a lab finding, screenshot-based submission of security-team authorization evidence, target and action scope, expiry, exclusions, rate limits, uncertainty handling and explicit approval for each run. A screenshot alone is not automatic proof of authenticity.
- C01-T04 — Review and validate the requirements with the user. **Status: À faire.**

## Chapter 02 — Architecture générale
- C02-T01 — Identify system components and responsibilities.
- C02-T02 — Define data flows, trust boundaries and threat model.
- C02-T03 — Define failure handling, logging and recovery.
- C02-T04 — Review and validate architecture.

## Chapter 03 — Environment and technology
- C03-T01 — Inventory Android/mobile development constraints.
- C03-T02 — Compare genuinely free hosting, storage and runtime options.
- C03-T03 — Record quotas, terms, privacy and billing risks for each option.
- C03-T04 — Select a zero-cost-compatible baseline.

## Chapter 04 — Repository and workflow
- C04-T01 — Define repository directories and naming conventions.
- C04-T02 — Define branch, commit, version and backup rules.
- C04-T03 — Define secret handling and public-repository safeguards.
- C04-T04 — Validate the workflow without modifying unrelated repositories.

## Chapter 05 — Central brain
- C05-T01 — Define task and decision data models.
- C05-T02 — Design planning, prioritization and delegation.
- C05-T03 — Design specialist result arbitration and conflict handling.
- C05-T04 — Test orchestration with mock tasks.

## Chapter 06 — Multi-model manager
- C06-T01 — Define provider adapter interface.
- C06-T02 — Verify free-tier terms and quotas from primary sources.
- C06-T03 — Implement quota accounting, caching and request budgets.
- C06-T04 — Implement fallback and provider failure handling.
- C06-T05 — Test with mocked providers before using real keys.
- C06-T06 — Define an interoperable agent-to-agent message and task format.
- C06-T07 — Design external-assistant adapters, context minimization, provenance and independent response validation within provider rules and free-tier limits.

## Chapter 07 — Specialist roles
- C07-T01 — Define common role contract and output schema.
- C07-T02 — Specify WEB and API roles.
- C07-T03 — Specify NETWORK and REVERSE roles.
- C07-T04 — Specify THREAT and DEFENSE roles.
- C07-T05 — Specify RESEARCH and AUDIT roles.
- C07-T06 — Test role handoffs and evidence consistency.

## Chapter 08 — Memory and knowledge
- C08-T01 — Define knowledge, hypothesis and experiment records.
- C08-T02 — Store provenance, timestamps and confidence.
- C08-T03 — Add deduplication, retrieval and history.
- C08-T04 — Test persistence, export and recovery.

## Chapter 09 — Technical fundamentals
- C09-T01 — Build a structured knowledge map for operating systems and Linux.
- C09-T02 — Build a networking and protocol knowledge map.
- C09-T03 — Build programming and software architecture references.
- C09-T04 — Add source quality and knowledge freshness checks.

## Chapter 10 — Web and API security
- C10-T01 — Map authentication, authorization and session risks.
- C10-T02 — Map input handling, injection classes and validation failures.
- C10-T03 — Map business-logic and configuration weaknesses.
- C10-T04 — Create safe lab exercises and defensive checks.

## Chapter 11 — Offensive and defensive methods
- C11-T01 — Create a taxonomy of testing techniques and their defensive counterparts.
- C11-T02 — Define safe reproduction procedures for isolated labs.
- C11-T03 — Define evidence collection and impact assessment.
- C11-T04 — Verify that real-target workflows enforce authorization and scope.

## Chapter 12 — Vulnerability intelligence
- C12-T01 — Identify authoritative vulnerability and advisory sources.
- C12-T02 — Define ingestion, freshness and source attribution.
- C12-T03 — Normalize CVE/CWE/KEV and related identifiers.
- C12-T04 — Test deduplication and update handling.

## Chapter 13 — Research/search engine
- C13-T01 — Define search query and source schemas.
- C13-T02 — Implement source collection and provenance.
- C13-T03 — Add freshness, deduplication and ranking.
- C13-T04 — Surface contradictory or incomplete information.

## Chapter 14 — Known vulnerability analysis
- C14-T01 — Match advisories to versions and prerequisites.
- C14-T02 — Model exposure and configuration conditions.
- C14-T03 — Define safe verification paths for authorized targets and labs.
- C14-T04 — Validate findings against reproducible evidence.

## Chapter 15 — Novel vulnerability research
- C15-T01 — Define hypothesis generation and prioritization.
- C15-T02 — Analyze interactions and design-level failure modes.
- C15-T03 — Reproduce hypotheses in isolated environments.
- C15-T04 — Compare results with public prior art and record novelty limits.

## Chapter 16 — Isolated laboratory
- C16-T01 — Select safe, deliberately vulnerable lab targets.
- C16-T02 — Define isolation, reset and snapshot requirements.
- C16-T03 — Add instrumentation and reproducibility records.
- C16-T04 — Validate remediation and regression checks.
- C16-T05 — Design a dedicated Linux terminal/runtime with isolation, resource limits, audit logs and recovery.
- C16-T06 — Define tool discovery, documentation review, installation, dependency management and integrity checks.
- C16-T07 — Design autonomous creation of original tools: specification, coding, build, isolated tests, debugging, documentation, versioning and rollback.
- C16-T08 — Validate that tools cannot cross lab boundaries or run against real targets without the existing authorization and per-run approval gates.

## Chapter 17 — Measured learning
- C17-T01 — Define benchmark datasets and expected outcomes.
- C17-T02 — Measure precision, recall where measurable, and false positives.
- C17-T03 — Track failed hypotheses and lessons.
- C17-T04 — Add regression tests for previously solved cases.

## Chapter 18 — Controlled automation
- C18-T01 — Define queues, scheduling and resource budgets.
- C18-T02 — Implement explicit scope and authorization records.
- C18-T03 — Add rate limits, stop conditions and approval gates.
- C18-T04 — Test pause, cancellation and quota-exhaustion behavior.

## Chapter 19 — Reports and notifications
- C19-T01 — Define evidence-based report format.
- C19-T02 — Include impact, confidence, limitations and remediation.
- C19-T03 — Design optional Telegram notification flow.
- C19-T04 — Test redaction of secrets and sensitive data.

## Chapter 20 — Global audit
- C20-T01 — Audit architecture, trust boundaries and access controls.
- C20-T02 — Run unit, integration, regression and security tests.
- C20-T03 — Audit free-tier quotas, costs, privacy and dependencies.
- C20-T04 — Fix and retest documented defects.
- C20-T05 — Produce final acceptance report.

## Initial status
C01-T01 is En cours. All other tasks C01-T02 through C20-T05 remain À faire. No task is validated yet.

## Anti-loop rules
1. Read PROJECT_STATUS.md and this register before each session.
2. Inspect the repository and latest commits before changing files.
3. Resume at the first unfinished task whose dependencies are satisfied.
4. Never repeat a validated task unless a specific regression or new evidence justifies it.
5. After two failed attempts using the same approach, stop and diagnose instead of looping.
6. Never mark a task complete without tests/evidence and a commit reference.
7. At session end, record the exact next task in PROJECT_STATUS.md.
