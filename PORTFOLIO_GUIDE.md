# Portfolio Guide

Use this guide to find the strongest evidence for the role you’re reviewing. The [evidence model](evidence/README.md) explains what each artifact can and cannot support.

## Identity and access

- [Role-Permission Simulation Lab](labs/role-permission-simulation/README.md): start with one allow and one deny, then look at the audit outcome. This is the runnable, synthetic example.
- [Microsoft SSO and Secure App Handoff](case-studies/microsoft-sso-secure-handoff.md): follow the distinction between the identity provider, app eligibility, and permissions. The earlier handoff is retired.
- [Application Provisioning and Persona-Based Access](case-studies/application-provisioning-persona-access.md): see how app eligibility can change independently of permissions inside the app.
- [RBAC governance case study](case-studies/fence-wizard-rbac-governance.md): read for the decisions around grants, exceptions, and backend enforcement, not as a public implementation.

## Application systems

- [Secure API Authorization](case-studies/secure-api-authorization.md) and the [Authorization Validation Matrix](evidence/authorization-validation-matrix.md): compare route-level, record-level, and field-level controls.
- [Secure External Vendor Portal](case-studies/secure-external-vendor-portal.md): see how the case study separates document access from actions that change workflow state.
- [Compass Audit and Privacy Architecture](case-studies/compass-audit-privacy-architecture.md) and the [Privacy Field-Release Matrix](evidence/privacy-field-release-matrix.md): compare which fields can be shown to different viewers.
- [Human-Governed AI Engineering Triage](case-studies/human-governed-ai-engineering-triage.md): review the human decision points. Additional public evidence remains pending.

## Technical GRC

- [Evidence index](evidence/evidence-index.md): pair each claim with an artifact and its limitation.
- [NIST SP 800-53 mapping](control-mappings/nist-800-53-access-control-mapping.md) and [CMMC Level 2 alignment notes](control-mappings/cmmc-level-2-alignment.md): conceptual planning crosswalks, not claims of compliance or operating effectiveness.
- [Control-status snapshot](docs/current-control-status.md): use the validation dates shown there; a documentation refresh is not a new control test.
- [Audit-event schema](docs/audit/audit-event-schema.md) and [synthetic audit events](evidence/sanitized-audit-events.json): examples of what to record to make an access decision reviewable.

## Additional and historical material

- [Adversarial review case study](case-studies/adversarial-security-review.md) and [sanitized review summary](evidence/adversarial-review-summary.md)
- [Password reset hardening](case-studies/password-reset-hardening.md), with further public evidence pending
- [Audit logging and telemetry design](case-studies/audit-logging-telemetry-design.md) and [break-glass design](case-studies/break-glass-admin-access.md)
- [RBAC architecture and routing](docs/fence-wizard-rbac-routing.md), [authorization reference matrix](docs/rbac/authorization-matrix.md), and [hardening evidence hub](fence-wizard-rbac-security-hardening/README.md)
- [Historical migration architecture](historical/rbac-migration-architecture.md) and [legacy route inventory](historical/route-enforcement-inventory.md)
- [Glossary](docs/glossary.md) and [contribution and AI-assistance statement](CONTRIBUTION_AND_AI_ASSISTANCE.md)
