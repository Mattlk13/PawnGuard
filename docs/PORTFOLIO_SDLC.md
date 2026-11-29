# Secure SDLC — PawnGuard
Adopts the common ForgeAI lifecycle policy (https://github.com/Mattlk13/ForgeAI/blob/c35241fabf69aa116e059d2d73366447e86f05e1/docs/SDLC_POLICY.md). This repository retains independent ownership, security and release controls. Agile iterations and DevSecOps apply throughout.

| Phase | Required exit evidence |
|---|---|
| Planning | Tracked objective, scope, feasibility, budget, risks, dependencies and owner |
| Requirements | Traceable functional/nonfunctional requirements and measurable acceptance criteria |
| Design | Architecture decision, data flows, threat model, privacy, accessibility, licenses and rollback design |
| Implementation | Scoped branch, reviewed changes, tests, documentation and no secrets |
| Verification | Exact revision, CI, dependency and secret scans, SBOM, integration, abuse, performance and accessibility checks as applicable |
| Release | Staging health, independent identity checks where applicable, UAT, migration and rollback rehearsal, authorized release decision |
| Operations | Monitoring, incident response, patching, retention, recovery and feedback |
| Retirement | Export/deletion, credential revocation, dependency removal and archival |

Product-specific acceptance focus: Inventory integrity, access controls, auditability and applicable legal review.

For each requirement record ID, issue, acceptance criterion, implementation revision, test/evidence URL, owner, date, status and residual risk. Statuses: proposed, designed, implemented-in-source, tested, staging-verified, released, operationally-verified, blocked, not-applicable (with rationale). Changed revisions invalidate affected evidence. A commit or CI pass alone is not production acceptance. Do not bypass existing controls. Align with NIST SSDF and applicable OWASP verification practices; this policy is not certification. Existing stronger controls take precedence.

Initial adoption status: proposed policy; current product compliance and live acceptance not assessed by this change. Automated enforcement and requirements traceability audit are separate follow-up work.
