# AEGIS — Decision Register

Decisions are append-only in spirit: do not silently rewrite history. If a decision changes, add a new entry that supersedes the earlier one and explain why.

## DEC-001 — Independent project
**Status:** Accepted  
AEGIS is a separate project. It must not modify or reuse CRYPTO INTELLIGENCE / Conan code, services, keys, databases or repository.

## DEC-002 — Public repository
**Status:** Accepted  
The repository juubiaede-byte/AEGIS-CORE remains public at the user's request. Never commit secrets, credentials, private evidence or personal data.

## DEC-003 — Zero-budget constraint
**Status:** Accepted  
Project design must target 0 DA, with no paid services, subscriptions, payment cards, forced upgrades or automatic billing. Free-tier quotas and terms must be checked and respected.

## DEC-004 — Research freedom in isolated labs; authorization on real systems
**Status:** Accepted  
AEGIS may study offensive and defensive techniques broadly and experiment in isolated labs. Active tests on real systems require explicit authorization and compliance with exact scope and program rules. No unauthorized intrusion, destructive testing, or data theft/extraction.

## DEC-005 — Traceable task tracking and anti-loop process
**Status:** Accepted  
Use permanent task IDs, explicit statuses, dependencies, acceptance criteria, evidence and commit references. Read project state before each session. Do not repeat validated work without reason. After two failed attempts using the same approach, stop and diagnose.

## DEC-006 — No destructive changes without approval
**Status:** Accepted  
Do not delete, replace or rewrite existing code or documents without explicit user approval. Preserve README.md.

## DEC-007 — Specialist roles before multiple model instances
**Status:** Proposed baseline  
Start with specialist roles coordinated by a central brain. Do not multiply separate model calls unless justified by quality and free quota availability.

## DEC-008 — Implementation starts after foundations
**Status:** Accepted  
Complete and validate foundational requirements and architecture before application implementation. Follow the 20-chapter roadmap in order.

## DEC-009 — AEGIS is exclusively personal
**Status:** Accepted  
AEGIS is for the user's personal use only. The initial and planned product has one human user: the owner. No public access, registration, invitations, additional researcher accounts or multi-user/team functionality are planned. ChatGPT is an external development and assistance partner, not an application account or autonomous user. Any future change requires the user's explicit decision.

## DEC-010 — Detailed, understandable and ready-to-send vulnerability reports
**Status:** Accepted  
Every confirmed finding must produce a detailed report understandable to a reader with no coding or cybersecurity background, alongside a technical annex for the site's/platform's security team. The report must distinguish confirmed facts from hypotheses, state scope and authorization context, show safe reproducible evidence, explain realistic impact in plain language, give remediation guidance, and state confidence and limitations. AEGIS must also prepare a professional, copy-ready disclosure message that the user can send to the owner or authorized security contact. The message must be honest: it must not pretend the user has technical expertise or claim tests/evidence that were not obtained. Do not include secrets, personal data, or unnecessary sensitive information.

## DEC-011 — Controlled transition from lab to real-world validation
**Status:** Accepted  
A lab result is a hypothesis or lab-confirmed behavior, not proof that the same issue exists on a real target. After lab analysis, AEGIS may notify the owner that a real-world validation could be useful and explain what remains unverified. It must then display a disabled "Test réel" action until the owner records and confirms valid authorization for the exact target and activity. Authorization must identify the asset/domain or program, permitted test types, exclusions, time window/expiry and any rate or impact limits. AEGIS must check the proposed test against that scope before enabling the action. The owner must approve the specific test run immediately before execution. Real-world testing must remain within the documented scope, with safe stop conditions; no destructive testing, persistence, data extraction, or access to other users' private data. If authorization is missing, unclear, expired or outside scope, the test remains blocked. A VDP listing or a general statement that a system is interested in security reports is not, by itself, blanket permission for every test.


## DEC-012 — Screenshot of security-team messages as authorization evidence
**Status:** Accepted  
The user may submit a screenshot of their conversation with the target organization's security team as the practical, preferred way to provide authorization evidence. AEGIS must accept the screenshot for review without requiring the user to forward an email or prepare a formal document. When a lab finding is ready for real-world validation, the "Test réel" action is displayed; selecting it opens the authorization-evidence step, where the user can provide the screenshot. AEGIS extracts the organization, target, permitted activity, exclusions and validity details, then presents its interpretation to the user. The screenshot is evidence to assess, not automatic proof of authenticity: if the sender, context, scope or permission is unclear, AEGIS must request clarification or reliable confirmation and must not launch an intrusive test. Each real test remains limited to the clearly authorized target and activity, with explicit confirmation by the owner immediately before execution. AEGIS does not modify or repair the target.


## DEC-013 — Interoperability with external AI assistants
**Status:** Accepted as a design requirement  
AEGIS should be able to request assistance from compatible external AI systems (for example, ChatGPT or other providers) when its own analysis reaches a limit. The design must support provider adapters, a common message/task format, context packaging, response provenance, result comparison and validation before using external suggestions. AEGIS must identify itself truthfully as an AI agent where a service supports agent identity; it must not impersonate a human, forge credentials, bypass another service's authentication, safety controls, access restrictions or usage policies, or claim that an identity code guarantees trust or unrestricted answers. Each external service remains subject to its own official access method, terms, safety rules, quotas and availability. The project remains zero-budget: use only genuinely free and permitted access, and skip providers that require payment or a paid API key. Never send secrets, private evidence or unnecessary personal data to external models. External responses are suggestions, not verified facts; AEGIS must independently assess them before relying on them.


## DEC-014 — Autonomous Linux environment and original tool development
**Status:** Accepted as a design requirement  
AEGIS should have access to a dedicated, isolated Linux execution environment with a terminal it can operate for cybersecurity research and laboratory work. It should be able to inspect available tools, read their documentation, install and configure suitable tools, manage dependencies, and verify tool integrity where practical. When existing tools are inadequate, AEGIS should be able to design, program, build, test, debug, document and version its own original tools and scripts. New tools must be tested in the isolated environment before being trusted, with reproducible tests, logs, provenance and rollback/version history. Tool creation does not grant permission to use a tool against real systems: real-target activity remains subject to DEC-004, DEC-011 and DEC-012, exact authorization scope and per-run approval. The Linux environment must be isolated from personal data and production systems, resource-limited, auditable and compatible with the zero-budget constraint.