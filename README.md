# Cameron Wilkerson | Cybersecurity Portfolio

I build internal business applications with a focus on **identity and access management (IAM), server-side authorization, and auditable workflows**. My work starts with three questions: **Who signed in? Can they enter the app? What can they do once they’re inside?**

## Start here

| If you want to see… | Start with | What you can verify |
| --- | --- | --- |
| **An access decision you can run** | [Role-Permission Simulation Lab](labs/role-permission-simulation/README.md) | A synthetic TypeScript lab with tests for allowed and denied actions, application eligibility, and ownership. |
| **How I separate sign-in from access** | [Microsoft SSO and Secure App Handoff](case-studies/microsoft-sso-secure-handoff.md) · [Application Provisioning and Persona-Based Access](case-studies/application-provisioning-persona-access.md) | Sanitized case studies of identity and application-access decisions. The older handoff is documented as retired. |
| **How I document and validate controls** | [Authorization Validation Matrix](evidence/authorization-validation-matrix.md) · [NIST SP 800-53 Conceptual Mapping](control-mappings/nist-800-53-access-control-mapping.md) | Sample control intent and expected behavior. The mapping is not an audit, assessment, or attestation. |

## What the lab demonstrates

A user can have permission to enter an application and still be denied a specific action. The lab separates application eligibility, role permissions, and access to a specific record. Start with an allowed decision and a denied decision, then compare the synthetic audit outcomes. The demo does not use live accounts, a Microsoft Entra tenant, or employer code.

## Explore by role

- **IAM / ICAM:** [Identity, provisioning, and authorization](PORTFOLIO_GUIDE.md#identity-and-access)
- **Application systems:** [Server-side controls and workflow safeguards](PORTFOLIO_GUIDE.md#application-systems)
- **Technical GRC:** [Control intent, evidence, and limitations](PORTFOLIO_GUIDE.md#technical-grc)

[Full portfolio guide](PORTFOLIO_GUIDE.md) · [Evidence index](evidence/evidence-index.md) · [Contribution and AI assistance](CONTRIBUTION_AND_AI_ASSISTANCE.md) · [Portfolio use notice](PORTFOLIO_USE_NOTICE.md)

**Evidence boundary:** Runnable demos are synthetic. Work case studies are sanitized narratives, not public source or proof of current production coverage. Historical notes and design-only work are labeled; dated evidence should be read as a snapshot. Private email and notification architecture remains out of scope.
