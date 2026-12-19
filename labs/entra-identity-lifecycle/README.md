# Microsoft Entra identity lifecycle lab

**Status: planned. All live checks are NOT RUN.** This is an independent lab runbook; no tenant, app integration, or test result is claimed. The [role-permission simulation](../role-permission-simulation/README.md) runs locally and is not connected to Entra.

## What this lab proves when run

Keep three decisions separate: **can the user sign in, can they enter this app, and can they perform this action on the server?** Track each decision as the same synthetic employee joins, changes responsibilities, and leaves. Test an already-open session separately: blocking a new sign-in is not proof that an app session ended.

## Set up the sandbox

1. Use only a dedicated, authorized nonproduction Entra tenant. Do not register the app or users in any employer, school, or business directory. Use an independent test admin and a synthetic control user; never disable or revoke the admin account. Use separate browser profiles for admin, lifecycle user, and control user.
2. Use a disposable, single-tenant web app with an established OpenID Connect library and its registered callback. Keep configuration and any secrets outside this repository. Enable **Assignment required?** on its Enterprise Application. Define three app roles: Reader (view only), Reviewer (view only for this lab), and Approver (view and approve). Assign the Reader control directly. Leave the lifecycle user unassigned. No group assignment, Conditional Access, or premium workflow is needed for this first pass.
3. Verify the app checks the role on the server for every approval; hiding a button is not a test. A missing or unexpected role must not authorize approval. Use a fictional record in a known initial state. For each deny, confirm there was no state change; for the allow, confirm one recorded change. Reset the fixture or use equivalent fresh records between runs.
4. If you have only a tenant and no connected app, test directory administration and the logs that are available. Do not report app entry, action enforcement, or existing-session results as proven. The local simulation can illustrate action checks, but it is not cloud evidence.

## Acceptance checks

| ID | Action | Expected result | Actual |
|---|---|---|---|
| B1 | Fresh sign-in with the unassigned lifecycle user | App entry blocked; not an app action denial | NOT RUN |
| B2 | Fresh sign-in as the directly assigned Reader | View works; approval is denied server-side | NOT RUN |
| J1 | Assign Reviewer directly; start a fresh session | App entry and view work; approval denied and record unchanged | NOT RUN |
| M1 | Replace Reviewer with Approver; start a fresh session | Approval succeeds and the record changes once | NOT RUN |
| M2 | Replace Approver with Reviewer; start a fresh session | Entry and view still work; same approval denied, no record change | NOT RUN |
| M3 | Before refreshing an already-open Approver session, try the same action after downgrade | Record whether the app still allows it, how long, and what ends that access; do not infer from M2 | NOT RUN |
| L1 | Remove app assignment, disable the lifecycle user, then revoke Entra sign-in sessions. Record timestamps separately | Fresh sign-in or app entry fails; identify where it fails rather than assuming which action caused it | NOT RUN |
| L2 | Retry in a session opened before offboarding | Record app-session behavior separately; if app-side invalidation is available, exercise it and record time to denial | NOT RUN |
| C1 | Retest the untouched Reader control after offboarding | Control still enters and views; approval remains denied | NOT RUN |

Use only the test user's sessions and only the lab app. For fresh checks, open a clean browser profile or private window with no previous session. For M3 and L2, keep the original browser session open before the change and use another profile for the fresh test. Don't paste a raw token into a decoder website or collect live credentials in the evidence log.

## Evidence and cleanup

For each check, record: **check ID, UTC time for the change and attempt, synthetic user alias, expected result, observed outcome, enforcement layer, fixture state, and evidence reference**. Capture Entra audit entries for administrative changes, sign-in logs where the directory makes the decision, and a separate app decision record for view/approval. An existing app session may not generate a new Entra sign-in event. Preserve supporting evidence promptly; Entra Free has a seven-day default retention period for audit and sign-in logs. Keep raw evidence private; publish only redacted or reconstructed excerpts with no direct identifiers, tokens, secrets, or real records.

Use `PASS` only for an observed match, `FAIL` for an observed mismatch, and `NOT RUN` otherwise. Report a window for revocation only if measured; document any stale access without hiding it. Remove the disposable app, assignments, accounts and test credentials after capturing evidence. Leave unrelated resources unchanged. A public case study should include one allowed action, one denied action, what changed after offboarding, and anything still untested.

## Microsoft references

- [Assign users to an enterprise application](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal)
- [Add app roles and receive them in tokens](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [Revoke user access and understand app-session limits](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)
- [Audit and sign-in log retention](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention)
