# Universal Project Standards

**Status:** Proposed repository baseline. Project-specific policies, law, contracts and security controls take precedence where stricter. This document does not itself certify compliance or production readiness.

## 1. Purpose and authority
All work must be understandable, accountable, evidence-backed and maintainable. The project owner retains strategic, financial, legal, security and release authority. Automation may act only within explicitly granted permissions. Silence is not approval. Unknown or unauthorized consequential actions default to deny.

## 2. Product and market discipline
Define the user, problem, value proposition, scope, success measures, assumptions, constraints and acceptance criteria before implementation. Separate verified facts, estimates, hypotheses and opinions. Validate demand and willingness to pay before material commercial investment. Do not invent customers, demand, savings, revenue, testimonials or capabilities. Record kill, pause and expansion criteria.

## 3. Human-directed product quality
Deliver work that reflects deliberate product, design and engineering decisions. Use a coherent product-specific identity, accessible interaction patterns, realistic content and complete loading, empty, error and success states. Avoid generic templates, filler, fake controls, decorative functionality and unreviewed generated output. AI may assist, but a responsible human owner must review material code, design, documentation and claims. Never fabricate human activity, contributors, authorship or testing.

## 4. Requirements and planning
Maintain proportionate product requirements, technical specifications, roadmap, milestones, ownership, budget, risks, dependencies and decision records. Every feature needs a user or operational justification, acceptance criteria and an accountable owner. Mark planned, experimental, partial, blocked and completed work accurately. No folder, mockup, endpoint or passing demo alone proves a production capability.

## 5. Engineering practices
Prefer clear, modular, maintainable designs and established conventions. Avoid needless dependencies, duplicated logic, premature microservices and optimization without measurement. Use types, input validation, structured errors, safe configuration and reproducible environments where appropriate. Document setup, execution, migration, operation and recovery. Keep temporary code, TODOs and placeholders visible and controlled; never present them as finished functionality.

## 6. Architecture and change impact
Map trust boundaries, data flows, dependencies, integrations and critical failure modes. Record significant architectural decisions and alternatives. Assess upstream/downstream effects before changes. Define service contracts, compatibility expectations, deprecation and migration plans. Preserve reversibility for high-risk changes where practical.

## 7. Security and privacy
Apply least privilege, deny-by-default authorization, secure authentication/session handling, secrets management, encryption appropriate to data sensitivity, dependency and vulnerability management, rate/abuse controls and relevant secure coding protections. Enforce tenant and object-level authorization on the server. Minimize collection, define purpose, retention, deletion and access controls, and avoid exposing sensitive data in logs, fixtures, issues or public repositories. Threat-model material changes. Security claims require evidence and scope.

## 8. Data integrity
Identify authoritative sources of truth. Use appropriate constraints, transactions, idempotency, validation, provenance and auditable state transitions. Avoid silent destructive overwrites; use corrections, reversals or versioning where required. Distinguish cached, estimated, imported and verified data. Test backup restoration, not just backup creation. Define recovery objectives for critical systems.

## 9. AI and automation
Treat model output as untrusted until validated. Record relevant model, version, configuration and evaluation context. Test against representative datasets and monitor accuracy, drift, bias, prompt injection and failure modes as applicable. Disclose material limitations. Do not claim accuracy, autonomy or reliability without statistically and operationally meaningful evidence. Require explicit authorization for consequential financial, legal, security, customer-impacting or irreversible actions. Provide human escalation and safe fallbacks.

## 10. Design and accessibility
Design around real workflows, clear information hierarchy, responsive layouts and accessibility. Provide keyboard and assistive-technology support appropriate to the product. Avoid dark patterns, deceptive consent, misleading status indicators and visual polish that conceals incomplete behavior. Test supported devices, browsers and languages.

## 11. Testing and quality assurance
Use proportionate unit, integration, API/contract, end-to-end, regression, security, performance, accessibility and recovery tests. Test authorization boundaries and failure paths, not only happy paths. Tests must be repeatable and meaningful. Report results as **PASSED, FAILED, BLOCKED or UNTESTED**. A blocked or skipped test is not a pass. Never fabricate test evidence.

## 12. CI/CD and release control
Use automated checks for relevant builds, tests, linting, formatting, dependency/security scanning and policy validation. Protect important branches where available. Require review for consequential changes. Separate development, staging and production. Use controlled deployments, health checks, rollback plans and post-deployment verification. No production-ready or deployed claim without independent release verification and operational evidence.

## 13. Repository hygiene
Maintain a useful README, license decision, contribution guidance, security reporting instructions, code ownership where appropriate, issue/PR templates, changelog or release notes, and architecture/operations documentation proportionate to maturity. Never commit credentials, private keys, customer records or generated noise. Use meaningful commits; never fabricate contribution history. Keep public and private IP, data and implementation boundaries explicit.

## 14. Dependencies, vendors and procurement
Review necessity, maintenance, security, licensing, data access, pricing, service levels, portability and exit costs before adoption. Track critical external dependencies and software components. Limit third-party permissions. Maintain alternatives or recovery plans for critical providers. Reassess material vendor and dependency risks periodically.

## 15. Financial and commercial discipline
Maintain approved budgets, spending limits and project-level cost visibility. Calculate delivery, support, infrastructure, compliance and lifecycle costs. Separate revenue, cash flow, profit, forecasts and pipeline. Establish pricing and unit economics using evidence. Do not represent opportunities or projections as realized income. Pause or stop investment when key assumptions fail.

## 16. Customer and service responsibilities
Set clear scope, pricing, service expectations, limitations, support and complaint handling. Protect customer confidentiality and provide appropriate export, cancellation and closure processes. Do not promise unsupported features or delivery dates. Treat complaints and incidents as evidence for corrective action.

## 17. Legal, IP and regulatory review
Assess jurisdiction, privacy, consumer, employment, tax, accessibility, export, sector-specific and licensing obligations relevant to the actual activity. Verify trademarks and domains before commercial commitment. Maintain IP ownership and contributor agreements. Respect third-party licenses and data/media rights. Do not claim certifications, approvals or legal clearance without evidence and qualified review.

## 18. Resilience and operations
Document monitoring, alerting, incident response, escalation, backup, restore, continuity, disaster recovery and rollback appropriate to criticality. Identify single points of failure and key-person dependencies. Test recovery periodically. Record incidents, causes, impact and corrective actions without concealing failures.

## 19. International readiness
For supported markets, assess localization, language, currency, time zones, tax, payment rails, connectivity, data residency and local regulation. Do not assume one jurisdiction's rules or customer workflows apply globally. Validate each market before launch.

## 20. Research and innovation
Maintain a research backlog and technology radar. Isolate experiments from production. Define hypotheses, evaluation methods, budgets and stop criteria before experiments. Record negative results. Adopt technologies only after assessing maturity, security, interoperability, cost, licensing and operational burden. Innovation does not waive release controls.

## 21. People and institutional knowledge
Assign accountable owners and decision rights. Maintain onboarding and operational knowledge for critical systems. Encourage evidence-based disagreement, mentoring and knowledge transfer. Avoid undocumented key-person dependencies and bureaucracy without operational value.

## 22. Portfolio governance
Classify each project as concept, research, designed, prototype, validated, pilot, production or scaled. These labels must match evidence. Separate active work, maintenance, experiments and hibernated projects. Allocate resources explicitly; review portfolio value and risk periodically. Reactivation requires a fresh review. Create separate legal entities only where investment, liability, licensing or governance justifies them.

## 23. Decisions and transparency
Maintain a decision log for material choices, including context, options, rationale, owner, date and review trigger. Maintain a risk register and distinguish known facts, unknowns, assumptions and untested claims. State what would change a decision. Preserve traceability from requirements to code, tests, releases and customer outcomes.

## 24. Mandatory engineering workflow
Apply **Audit → Remediate → Release Verification**:
1. Read-only baseline audit before modification; identify branch, status, existing policies, architecture, workflows, tests and risks.
2. Record findings with file/path, severity, evidence and impact.
3. Agree scope and make controlled, minimal changes on a dedicated branch.
4. Run relevant tests, security checks, regression checks and documentation review.
5. Independently verify the resulting diff and release state.
6. Report passed, failed, blocked and untested items. Do not claim deployment or production readiness without evidence.

## 25. Exceptions
Exceptions must identify the requirement, reason, scope, owner, compensating controls, expiry/review date and approving authority. Legal obligations, security-critical controls and customer safety cannot be waived by convenience. Project-specific policies may be stricter and remain in force.

## 26. Completion standard
Work is complete only when acceptance criteria are met, implementation is reviewed, relevant tests pass, security/privacy impact is assessed, documentation is updated, operational implications are addressed and the authorized owner accepts the result. A commit, merge or deployment by itself is not proof of successful delivery.
