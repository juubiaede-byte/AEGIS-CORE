# AEGIS — Initial Architecture

This is an initial design document, not a claim that these components have been implemented.

## High-level components
1. **User interface** — mobile-first interface for projects, scopes, research jobs, evidence and reports.
2. **API layer** — validates requests, identity, permissions and data schemas.
3. **Central brain** — plans work, prioritizes hypotheses, delegates tasks and consolidates results.
4. **Model manager** — connects approved AI providers through adapters; tracks quotas, caching and failures.
5. **Specialist roles** — WEB, API, NETWORK, REVERSE, THREAT, DEFENSE, RESEARCH and AUDIT.
6. **Knowledge and memory** — stores sources, hypotheses, experiments, findings, confidence and history.
7. **Research collector** — gathers public advisories, documentation and authorized program information.
8. **Isolated lab** — runs experiments against deliberately vulnerable or user-controlled targets.
9. **Scope and authorization manager** — validates exact target scope, permitted methods, dates, exclusions and rate limits before active tests.
10. **Resource manager** — enforces free-tier quotas, queues, caching and stop-on-quota-exhaustion behavior.
11. **Reporting layer** — produces reproducible findings, limitations and remediation guidance.
12. **Optional notifications** — Telegram integration only after separate design and user approval.

## Trust boundaries
- Public internet and third-party sources are untrusted inputs.
- AI model outputs are suggestions, not proof; findings require evidence and validation.
- Public repository contents must be treated as public.
- Secrets belong only in protected runtime secret stores, never in source files or commits.
- Lab targets must be isolated from production systems.
- Real targets require explicit authorization and exact scope validation before active testing.
- A VDP disclosure policy does not by itself authorize active scanning or exploitation.

## Typical research flow
1. Collect public information and record its source and retrieval date.
2. Normalize and deduplicate the information.
3. Central brain creates a research task or hypothesis.
4. Relevant specialist roles analyze it independently.
5. Lab role reproduces the hypothesis in an isolated environment where possible.
6. Audit role checks evidence, contradictions, confidence and prior art.
7. Reporting layer explains impact, limits and recommended remediation.
8. Any real-target activity remains blocked until authorization and program rules are verified.

## Reliability and cost controls
- Every provider has an explicit quota budget and request timeout.
- Cache reusable research and avoid duplicate calls.
- Queue work when free quotas are exhausted; do not trigger paid upgrades.
- Record provider failures and fall back only to already-approved alternatives.
- No claim of continuous autonomous operation until hosting and quota limits prove it.

## Decisions still open
Technology stack, storage, deployment, provider list, model choices, and exact user interface remain unselected until Chapter 03 and Chapter 04 are completed.
