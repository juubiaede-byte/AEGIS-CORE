## 2026-11-27 — Autonomous Linux and tool creation requirement recorded
- Added DEC-014: AEGIS should operate an isolated Linux terminal, discover and install existing tools, and create original tools when needed.
- Added Chapter 16 tasks for runtime isolation, tool lifecycle, autonomous tool development and authorization-boundary validation.
- Updated the initial architecture and project status; no application code was implemented.
- Real-target authorization gates and the zero-budget constraint remain unchanged.

# AEGIS — Changelog

All notable repository changes are recorded here, newest first.

## 2026-11-27 — External AI interoperability requirement recorded
- Added DEC-013: AEGIS may consult compatible external AI assistants when it reaches a research limit.
- Added tasks for a common agent message format and external provider adapters.
- Required truthful agent identity, official permitted access, minimal context sharing, response provenance and independent validation.
- Explicitly excluded impersonation, forged credentials and bypassing provider authentication, safeguards or usage policies.
- Preserved the zero-budget constraint; paid-only providers are not part of the baseline.
- No application code has been implemented.

## 2026-11-27 — Screenshot-based authorization evidence accepted
- Added DEC-012: the user can submit a screenshot of their conversation with the target organization's security team instead of forwarding an email or preparing a formal document.
- The "Test réel" action appears after a lab finding; selecting it opens the evidence-review step.
- A screenshot is assessed for target, permitted activity, exclusions and validity; it is not automatically treated as authenticated proof.
- Unclear permission or scope blocks intrusive testing pending clarification or reliable confirmation.
- Recorded that AEGIS verifies and documents findings but does not repair the target.
- Updated the task register and project status. C01-T01 remains in progress.
- No application code has been implemented.

## 2026-11-27 — Chapter 01 requirements refined
- Recorded the owner's decision that AEGIS is exclusively personal and single-user (DEC-009).
- Recorded the four accepted core missions: discover, investigate, experiment in isolated labs, and learn.
- Added the requirement for detailed plain-language vulnerability reports, a technical annex, and an honest copy-ready disclosure message (DEC-010).
- Updated the task register and project resume point; C01-T01 remains in progress pending final validation.
- No application code has been implemented.

## 2026-11-27 — Initial project-control documentation
- Added the 20-chapter roadmap.
- Added the stable task register with permanent task IDs.
- Added the initial architecture and trust-boundary document.
- Added the decision register.
- Added the project status and anti-loop procedure.
- Preserved the existing README.md.
- No application code has been implemented yet.
