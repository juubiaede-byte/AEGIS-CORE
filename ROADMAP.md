# AEGIS — Official Roadmap

## Mission
Build an independent AI-assisted cybersecurity research and responsible Bug Bounty platform. AEGIS should study known and emerging vulnerabilities, form and test hypotheses, reproduce findings in isolated labs, assess evidence, and recommend fixes.

## Non-negotiable project principles
- Independent from CRYPTO INTELLIGENCE / Conan. Never modify or reuse that project's code, services, keys, databases, or repository.
- Zero budget: no paid services, subscriptions, payment cards, forced upgrades, or automatic billing.
- Verify free-tier quotas, limits, terms, and data handling before adopting a provider. Never describe a limited free tier as unlimited or 24/7.
- Keep research and experimentation broad inside isolated labs and systems designed for testing.
- On real systems, perform active testing only with explicit authorization and within the exact published scope and rules. A VDP listing alone does not authorize every active test.
- Never perform unauthorized intrusion, destructive testing, data theft, or extraction.
- Never commit secrets, tokens, credentials, private evidence, or personal data to this public repository.
- Preserve existing files and code. No deletion or replacement without explicit user approval.
- Record sources, dates, evidence, uncertainty, limitations, and confidence. Never invent findings or guarantee results.

## Status labels
- À faire
- En cours
- Réalisé mais non vérifié
- Testé et validé
- Bloqué

## Phase I — Foundations
1. **Cahier des charges** — mission, users, goals, functional requirements, exclusions, success criteria.
2. **Architecture générale** — components, roles, data flows, trust boundaries, failure modes.
3. **Environment and technology** — Android compatibility, free options, quotas, privacy, operational limits, billing risks.
4. **Repository structure and workflow** — directories, branches, versions, backups, review and contribution rules.

## Phase II — AI coordination
5. **Central brain** — task planning, prioritization, delegation, arbitration, traceable decisions.
6. **Multi-model manager** — provider adapters, quota tracking, model selection, caching, fallback and outage handling.
7. **Specialist roles** — initial roles: WEB, API, NETWORK, REVERSE, THREAT, DEFENSE, RESEARCH, AUDIT. Add roles only when justified.
8. **Memory and knowledge base** — hypotheses, experiments, outcomes, errors, provenance, deduplication, history and retrieval.

## Phase III — Cybersecurity knowledge
9. **Technical fundamentals** — operating systems, networking, Linux, programming, protocols and software architecture.
10. **Web and API security** — identity, authentication, authorization, sessions, validation, business logic and configuration.
11. **Offensive and defensive methods** — understand techniques, detect weaknesses, prevent abuse and reproduce safely in labs.
12. **Vulnerability intelligence** — CVE, CWE, CISA KEV, ATT&CK, advisories, vendor bulletins and research publications.

## Phase IV — Research and experiments
13. **Research/search engine** — collection, source provenance, freshness, deduplication, ranking and contradictions.
14. **Known vulnerability analysis** — affected versions, prerequisites, configurations, exposure and safe verification.
15. **Novel vulnerability research** — hypotheses, component interactions, design flaws, reproducibility and comparison with public prior art.
16. **Isolated laboratory** — deliberately vulnerable targets, test environments, instrumentation, reproduction and remediation validation.

## Phase V — Autonomy and reliability
17. **Measured learning** — outcome tracking, error analysis, test datasets, precision, false positives and regression tests.
18. **Controlled automation** — queues, schedules, quotas, target scopes, rate limits, approvals and stop conditions.
19. **Reports and notifications** — evidence-based reports, impact, confidence, limitations, remediation and optional Telegram notifications.
20. **Global audit and validation** — security review, code review, tests, cost/quotas, performance, documentation and final acceptance.

## Completion rule
A chapter is not complete merely because code exists. Every task must have acceptance criteria, a test or inspection, recorded evidence, and a commit. Mark it **Testé et validé** only after verification.

## Execution order
Complete chapters 01 through 20 in order, respecting dependencies. Do not begin application implementation before the foundations and architecture are validated. Reserve the global audit for Chapter 20; fix critical blockers when discovered, documenting why.

## Current state
All chapters: À faire. No chapter is validated yet.
