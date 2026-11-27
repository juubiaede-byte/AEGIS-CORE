# AEGIS — Project Status

## Project rules
- Independent project; do not modify CRYPTO INTELLIGENCE / Conan or reuse its resources.
- Budget: 0 DA. No paid services, subscriptions, payment cards, or automatic billing.
- Keep the repository public, but never commit API keys, tokens, passwords, private evidence, or personal data.
- Research and experiments may be technically broad inside isolated labs.
- Active tests against real systems require explicit authorization and must follow the exact Bug Bounty / VDP scope and rules.
- Do not delete or replace existing code or documents without explicit approval.
- AEGIS is exclusively personal: one human user, the owner. No other accounts, invitations, public users or team features. ChatGPT assists with development but is not an application account.

## Status legend
- À faire
- En cours
- Réalisé mais non vérifié
- Testé et validé
- Bloqué

## Initial repository state
- Existing file preserved: README.md
- Project-control documents created and verified on main.
- Application code: not started.
- No task is considered validated without recorded evidence and a successful check.

## Roadmap progress
- Chapter 01 — Cahier des charges: En cours.
- Chapters C02–C20: À faire.

## Accepted Chapter 01 requirements so far
- One private human user: the owner (DEC-009).
- Four core missions: discover, investigate, experiment safely in isolated labs, learn from documented results.
- Every confirmed finding must have a detailed plain-language report, a technical annex for the site's/platform's security team, and a professional copy-ready disclosure message that does not misrepresent the user's expertise (DEC-010).
- AEGIS should have a dedicated isolated Linux environment with a terminal it can operate, discover/install/configure existing tools, and design, code, build, test, debug, document and version original tools when needed (DEC-014). Tool creation never bypasses isolation or real-target authorization.
- AEGIS should be able to consult compatible external AI assistants when it reaches a research limit. It uses official permitted access, truthful AI-agent identity, minimal necessary context, and independent validation of responses; it does not bypass authentication or another provider's safeguards (DEC-013). The zero-budget constraint applies.
- Lab-to-real transition: lab findings are labelled as lab evidence/hypotheses. After a lab finding, the "Test réel" action is displayed; selecting it opens a simple authorization-evidence step accepting a screenshot of the conversation with the security team (DEC-012). AEGIS reviews the target, permitted activity, exclusions and validity; a screenshot is not automatically authenticated. Unclear permission or scope blocks intrusive testing pending clarification or reliable confirmation. The owner approves each specific run; scope, expiry, limits and stop conditions are enforced. AEGIS never repairs the target.

## Exact resume point
- C01-T01 — Finalize and validate the mission, personal-user definition and primary use cases.
- Owner-only use (DEC-009), reporting requirements (DEC-010), and the lab-to-real workflow with screenshot-based authorization evidence (DEC-011 and DEC-012) are accepted.
- Do not begin C01-T02 until C01-T01 is complete and its acceptance is recorded.

## Anti-loop procedure
At the start of each work session:
1. Read PROJECT_STATUS.md, TASKS.md, ROADMAP.md, DECISIONS.md, and the latest CHANGELOG.md entries.
2. Inspect the repository and recent commits before editing.
3. Resume from the first unfinished task ID; do not repeat validated work without a documented reason.
4. After two failed attempts, stop repeating the same approach and diagnose the cause.
5. For each task, record files changed, tests, evidence, commit, and status.
6. At the end, update this file with the exact next task.

## Current blocker
None recorded. GitHub write access is currently working; verify each commit and repository state before reporting a change as complete.
