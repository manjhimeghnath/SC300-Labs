# 🛡️ SC-300 | Privileged Access Architecture, PIM and Emergency Recovery

> **Microsoft Security Architect • Identity & Access Administrator • Security Evangelist Portfolio**  
> **Exam baseline:** Skills measured as of **October 28, 2026**  
> **Main topic:** Plan and automate identity governance (20–25%)  
> **Focus:** Plan and implement privileged access  
> **Deliverable:** Six advanced hands-on lab manuals, enterprise capstone, Mermaid diagrams, evidence matrix, interview questions and official Microsoft references.

![SC-300](https://img.shields.io/badge/SC--300-Identity-0078D4) ![SC-100](https://img.shields.io/badge/SC--100-Architect-512BD4) ![Entra](https://img.shields.io/badge/Microsoft-Entra_PIM-107C10) ![Status](https://img.shields.io/badge/Status-Lab_Manual-orange)

> [!IMPORTANT]
> This guide documents **planned, not executed** lab activities. Northstar Meridian Health & Financial Services, its personnel and incidents are fictional. Perform every operation in a **separate, licensed test tenant and subscription**. Never remove the only working privileged administrator or deliberately lock out an organization. Screenshots and test results are placeholders. Check the official references before applying any setting in production.

## 📑 Table of Contents

1. [Mission and learning outcomes](#-mission-and-learning-outcomes)
2. [Fictional enterprise scenario](#-fictional-enterprise-scenario)
3. [Architecture and operational workflow](#-architecture-and-operational-workflow)
4. [Prerequisites and preparation](#-prerequisites-and-preparation)
5. [Lab 01: Microsoft Entra roles in PIM](#-lab-01--plan-and-manage-microsoft-entra-roles-in-pim)
6. [Lab 02: Azure resources in PIM](#-lab-02--plan-and-manage-azure-resources-in-pim)
7. [Lab 03: PIM for Groups](#-lab-03--plan-and-configure-pim-for-groups)
8. [Lab 04: Requests and approvals](#-lab-04--manage-pim-requests-and-approvals)
9. [Lab 05: Audit and reporting](#-lab-05--analyze-pim-audit-history-and-reports)
10. [Lab 06: Emergency access accounts](#-lab-06--create-and-manage-emergency-access-accounts)
11. [Integrated incident-response capstone](#-integrated-incident-response-capstone)
12. [Evidence matrix and acceptance criteria](#-evidence-matrix-and-acceptance-criteria)
13. [Architect and evangelist questions](#-architect-and-evangelist-questions)
14. [Cleanup and operational handover](#-cleanup-and-operational-handover)
15. [Official Microsoft references](#-official-microsoft-references)

---

## 🎯 Mission and learning outcomes

**Mission:** Replace standing administrative privilege with **just-in-time, least-privilege, approval-controlled elevation**, while retaining a separate, monitored recovery path for tenant emergencies.

| SC-300 action | Hands-on deliverable | Architect control |
|---|---|---|
| Entra roles PIM | Eligible role, role settings and activation | Directory RBAC, scope, authentication strength |
| Azure resources PIM | Resource-scoped eligible RBAC assignment | Subscription vs resource-group blast radius |
| PIM for Groups | Eligible membership and ownership policies | Group-mediated privileges and independent owners |
| PIM requests/approvals | Approve, deny, cancel and deactivate | Separation of duties and request accountability |
| PIM audit and reports | Activation timeline and exception report | Traceability, retention and SIEM integration |
| Emergency access accounts | Isolated break-glass design and controlled drill | Recovery independence, monitoring and custody |

### Architect's critical distinctions

- **Eligible** assignment is not the same as **active** privilege. Activation is a separate event with policy requirements.
- **Microsoft Entra roles** administer directory and cloud identity functions; **Azure RBAC roles** administer Azure resource scopes. They are not interchangeable.
- **PIM for Groups** grants time-bound group membership or ownership. Downstream application permissions depend on how that group is assigned and how target systems evaluate membership.
- **Role settings are scoped:** Entra role settings are per role; Azure resource PIM settings are per role **and resource**, not automatically inherited by lower scopes.
- **Approval does not replace authentication**; both may be required. Approval decisions and actual activation must be checked independently.
- **PIM is not a complete emergency-access strategy.** Recovery accounts must remain usable when ordinary approval or federation dependencies fail.
- **Revocation is not always immediate at the target app:** cached sessions and resource tokens may outlive the visible active assignment; verify real authorization.

---

## 🏢 Fictional enterprise scenario

### Northstar Meridian Health & Financial Services (NMHFS)

NMHFS operates in **Bengaluru, Paris and London**, with clinical research, insurance and financial analytics businesses. Its fictional stack includes Microsoft Entra ID, hybrid Active Directory, Microsoft 365, Intune, Azure subscriptions, Key Vault, Microsoft Defender XDR and optional Microsoft Sentinel.

| Person | Fictional role | Privileged-access responsibility |
|---|---|---|
| Asha Rao | Group CISO | Privilege risk appetite and exception approval |
| Meghna Iyer | Security Architect | PIM policy and Zero Trust design |
| Oliver Hughes | Identity Operations Engineer | Eligible Entra role operator |
| Priya Nair | SOC Lead | Approval oversight, audit and alert triage |
| Julien Moreau | Clinical App Owner | Azure resource access sponsor |
| Diego Fernandes | Help Desk Lead | Group-mediated support access |
| Sara Bennett | Research Analyst | No standing administrative privilege |
| Ethan Clarke | Claims Analyst | Negative authorization test identity |

### Enterprise security problems

| Existing issue | Business risk | Modern response | Validation |
|---|---|---|---|
| Permanent directory admin rights | Large identity compromise blast radius | Eligible Entra role with activation controls | Privilege absent before activation |
| Subscription-wide Contributor grants | Excessive Azure control | Resource-group scoped PIM | Cannot change unrelated resource group |
| Shared support admin group | Weak accountability | PIM for Groups with individual eligibility | Membership only during activation |
| Informal approval in chat | No audit chain | Named approvers and justification | Request and decision history |
| Short audit visibility | Weak forensic evidence | Entra diagnostics and controlled export | Searchable correlated records |
| All privileged identities depend on same login path | Recovery failure | Independent emergency accounts | Tested controlled recovery path |

---

## 🏗️ Architecture and operational workflow

```mermaid
flowchart LR
  U[Named administrators] --> EL[Eligible PIM assignments]
  EL --> ER[Microsoft Entra role PIM]
  EL --> AZ[Azure resource PIM]
  EL --> GR[PIM for Groups]
  ER --> AP[Authentication, justification, approval]
  AZ --> AP
  GR --> AP
  AP --> ACT[Temporary active privileges]
  ACT --> DIR[Directory admin operations]
  ACT --> RG[Azure resource-group operations]
  ACT --> GA[Group-mediated application access]
  AP --> AUD[Audit events and notifications]
  ACT --> AUD
  AUD --> SOC[SOC and Sentinel optional]
  BG[Independent emergency access accounts] --> REC[Controlled tenant recovery]
  REC --> AUD
```

```mermaid
sequenceDiagram
  participant User as Oliver - Eligible admin
  participant PIM as Microsoft Entra PIM
  participant Approver as Priya - Approver
  participant Resource as Protected resource
  participant SOC as SOC monitoring
  User->>PIM: Request activation with justification
  PIM->>User: Authentication requirement
  PIM->>Approver: Request approval
  Approver-->>PIM: Approve or deny
  alt Approved
    PIM->>Resource: Activate time-bound role
    Resource-->>User: Authorized action if permissions propagate
    PIM->>Resource: Deactivate at expiry or on request
  else Denied
    PIM-->>User: No elevated assignment
  end
  PIM->>SOC: Audit and notification events
```

```mermaid
flowchart TD
  A[Discover standing privilege] --> B[Classify roles and scopes]
  B --> C[Define eligibility, activation and approvers]
  C --> D[Create eligible assignment]
  D --> E[Request and approve activation]
  E --> F{Authorized?}
  F -->|No| G[Deny and audit]
  F -->|Yes| H[Activate temporary privilege]
  H --> I[Perform approved change]
  I --> J[Deactivate or expire]
  J --> K[Verify access removed]
  K --> L[Audit and review eligibility]
```

---

## 🧰 Prerequisites and preparation

### Licenses and administrative roles

- Microsoft Entra **ID P2 or ID Governance** licenses for PIM users and applicable approvers; verify current licensing requirements.
- Dedicated lab **Privileged Role Administrator** to manage Entra PIM roles and settings.
- **Owner** or **User Access Administrator** on a **test Azure subscription/resource group** for Azure RBAC PIM administration.
- Appropriate group owner or supported Entra administrative role for **PIM for Groups**; role-assignable groups require more restrictive permissions.
- At least three non-emergency lab identities: requester, approver and negative tester.
- A separate test Azure resource group `rg-nmhfs-pim-lab`, with harmless resources and cost controls.
- Two distinct **emergency-access account identities** reserved for the isolated lab; production implementation must follow organizational identity custody and monitoring policy.
- Entra portal **https://entra.microsoft.com** and Azure portal **https://portal.azure.com**.

### One-time preparation

1. Verify the current **lab tenant** and Azure subscription before any assignment.
2. Create or confirm Oliver, Priya, Diego and Ethan lab identities; register supported strong authentication for ordinary administrators.
3. Assign the minimum setup privileges to the **dedicated lab setup administrator**; do not grant Global Administrator broadly.
4. In Azure portal, create `rg-nmhfs-pim-lab` under the test subscription and set a budget/alert for cost control.
5. Create a test resource only if needed to demonstrate a scoped Azure action; avoid production workloads.
6. Record all preexisting Entra roles, Azure RBAC assignments, PIM role settings, group memberships and emergency access identities.
7. Create a change register with identifiers `NMHFS-LAB-PIM-001` through `NMHFS-LAB-PIM-006`.
8. Confirm the requestor and approver can sign in independently; never approve a request using the requestor's session.
9. Create `evidence/lab-01` through `evidence/lab-06` folders and a separate `evidence/capstone` folder.
10. Define a **safe recovery plan** before changing any privileged role setting. Never disable the last available active tenant administrator.

> [!CAUTION]
> Treat any privilege elevation as a sensitive administrative action. Use only the lab tenant and resource group. Some PIM assignments cannot be removed immediately after creation; Microsoft documents a minimum assignment interval. Preserve existing recovery access and check dependencies before deleting roles, groups or accounts.

---

## 🔬 Lab 01 | Plan and manage Microsoft Entra roles in PIM

**Scenario:** Oliver has standing Application Administrator access across NMHFS even though he only performs occasional approved application maintenance. Meghna must move him to an eligible role with limited activation.

**Objective:** Configure a role policy, create eligible assignment, activate for a controlled task and prove deactivation.

### Phase A: Design the role boundary

1. List Oliver's approved tasks: inspect enterprise applications, update a lab app's properties and troubleshoot SSO.
2. Compare **Application Administrator**, **Cloud Application Administrator** and app-scoped ownership/custom role options; select the least privilege that covers the actual task.
3. Choose **Cloud Application Administrator** for this isolated demonstration only if its broad permissions are explicitly understood.
4. Document eligible duration, maximum activation duration, justification, MFA/authentication strength, approvers and notifications.
5. Confirm Oliver is **not** currently a permanent active holder of the target role in the lab; record any existing assignment before proceeding.

### Phase B: Configure Entra PIM role settings

6. Sign in as a **Privileged Role Administrator**.
7. Open **ID Governance > Privileged Identity Management > Microsoft Entra roles > Roles**.
8. Select **Cloud Application Administrator**.
9. Open **Role settings > Edit**.
10. Set a **short activation maximum duration** appropriate to the lab, such as **1 hour**.
11. Enable the documented authentication requirement; if using a Conditional Access authentication context, first ensure its policy and authentication strength are configured and tested.
12. Enable **Require justification** and **Require approval** where available.
13. Add Priya as a named approver and a second independent backup approver if supported.
14. Configure notification recipients for activation and assignment changes.
15. Review **Assignment** and **Notification** tabs and select **Update**.
16. Reopen settings and capture the persisted values.

### Phase C: Create eligible assignment

17. Return to **Microsoft Entra roles > Assignments / Add assignments**.
18. Select **Cloud Application Administrator** as the role and Oliver as the member.
19. Under assignment type choose **Eligible**, not Active.
20. Configure a bounded eligibility period appropriate to the fictional project.
21. Review and select **Assign**.
22. Confirm Oliver appears under **Eligible assignments** and does not have an unneeded permanent active assignment.

### Phase D: Activate and verify

23. Sign in as Oliver in a separate private browser.
24. Open **ID Governance > Privileged Identity Management > My roles > Microsoft Entra roles**.
25. Locate the eligible role and select **Activate**.
26. Supply business justification `NMHFS-LAB-PIM-001: approved test app maintenance` and ticket reference if requested.
27. Complete the configured authentication requirement and submit the activation request.
28. If approval is required, use Lab 04's independent approver workflow to approve it.
29. After activation, verify the role is **Active** and perform a harmless authorized action on a **lab-owned** enterprise app.
30. Deactivate the role manually when the task ends, or validate expiration within the configured activation window.
31. Refresh the session and verify the privileged operation is no longer permitted after deactivation and normal propagation.

**Positive test:** Eligible user activates and completes the approved lab operation.  
**Negative test:** Ethan, who has no eligibility, cannot activate the role; Oliver cannot perform the privileged operation before/after active entitlement.

**Evidence:** `E01-role-baseline.png`, `E02-role-settings.png`, `E03-eligible-assignment.png`, `E04-activation-deactivation.png`.

**Troubleshoot:** Missing Activate: check eligible assignment, role state and licensing. Activation denied: inspect authentication requirement, approval and request status. Portal still allows an action after expiry: reauthenticate and verify effective permissions and token/session propagation.

**Rollback:** Remove Oliver's lab eligible assignment after dependent tests; restore role settings from the captured baseline only with authorized change approval.

**Evangelist message:** “Eligibility creates the possibility of privilege. PIM activation makes it temporary, accountable and observable.”

---

## 🔬 Lab 02 | Plan and manage Azure resources in PIM

**Scenario:** Julien's team previously received Contributor on the entire Azure subscription to update a single research resource group. NMHFS needs resource-scoped, just-in-time RBAC.

**Objective:** Discover the resource scope, configure Azure PIM role settings, assign eligibility and validate a restricted operation.

### Phase A: Scope and onboarding

1. In Azure portal, confirm the correct test subscription and resource group `rg-nmhfs-pim-lab`.
2. Open **Access control (IAM) > Role assignments** for the resource group and record existing assignments.
3. Sign in with **Owner** or **User Access Administrator** privileges on the relevant test scope.
4. Open **Entra > ID Governance > Privileged Identity Management > Azure resources**.
5. Select the test subscription/resource group from the resource picker; if not yet managed, follow the portal's **Discover resources / Manage resource** onboarding process.
6. Verify the selected resource is the **test resource group**, not the subscription root.

### Phase B: Configure Azure role policy

7. Select the managed resource group and open **Settings**.
8. Choose the **Contributor** role policy (or a narrower supported custom role if already defined and approved).
9. Select **Edit**.
10. Configure short maximum activation duration, authentication, justification and approval.
11. Set Priya as an approver with an independent backup where supported.
12. Configure notifications and review assignment maximum duration.
13. Select **Update**, reopen and confirm settings.
14. Record that settings for a role at subscription scope **do not automatically inherit** to the same role at resource-group scope.

### Phase C: Eligible assignment and activation

15. Open the resource group's **Roles > Add assignments**.
16. Select **Contributor**, choose Oliver or a dedicated Azure test operator, and select **Eligible**.
17. Set bounded eligibility dates and complete the assignment.
18. Sign in as the eligible user and open **PIM > My roles > Azure resources**.
19. Select the resource-group Contributor role and choose **Activate**.
20. Enter the change ticket and justification; complete authentication and approval if required.
21. After activation, perform a harmless operation on a lab resource within `rg-nmhfs-pim-lab`, such as editing a test tag.
22. Attempt the same action on an **unrelated test resource group** without permissions; expect denial.
23. Deactivate or allow the role to expire; retest the original operation after refreshing credentials/session.

**Evidence:** `E05-resource-scope.png`, `E06-azure-role-settings.png`, `E07-azure-eligibility.png`, `E08-scope-tests.png`.

**Troubleshoot:** Resource not visible: check subscription RBAC management rights and PIM onboarding. Action denied while active: verify scope, role, Azure propagation and resource-specific authorization. Cached access can delay visible effects.

**Rollback:** Remove the lab eligible assignment, restore the test tag and revert only role-policy changes created for this exercise.

**Architect interpretation:** “PIM controls when a role is active; Azure RBAC scope controls how far that role can reach.”

---

## 🔬 Lab 03 | Plan and configure PIM for Groups

**Scenario:** Diego's support team requires occasional membership in a group that grants access to a fictional troubleshooting portal. Permanent membership creates unnecessary standing access.

**Objective:** Configure just-in-time group membership and compare it with ownership activation.

### Phase A: Create a safe test group

1. Open **Entra ID > Groups > New group**.
2. Create an **Assigned security group** named `LAB-PIM-Support-Operators`.
3. Assign two **active group owners** for operational resilience where possible.
4. Keep the group **non-role-assignable** for the first lab. Do not grant it Global Administrator or other high-impact directory roles.
5. Optionally assign the group to a **test-only enterprise application** with harmless content.
6. Verify Diego is not currently an active member and cannot access the group-gated test application.

### Phase B: Onboard group to PIM

7. Open **ID Governance > Privileged Identity Management > Groups**.
8. Select **Discover groups / Manage groups** and locate `LAB-PIM-Support-Operators`.
9. Add/onboard the group to PIM if it is not already managed.
10. Open the group and select **Settings**.
11. Configure **Member** activation: short duration, authentication requirement, justification and approval by Priya.
12. Review the separate **Owner** activation policy and configure it independently; ownership is not the same as membership.
13. Save and verify both policies.

### Phase C: Assign eligibility and activate

14. Open **Assignments > Add assignments** for the group.
15. Select **Member** and choose Diego.
16. Set assignment type **Eligible** and bounded eligibility dates.
17. Save; confirm Diego is eligible but not an active member.
18. Sign in as Diego and open **PIM > My roles > Groups** (or supported My Access roles view).
19. Select `LAB-PIM-Support-Operators > Activate`.
20. Provide ticket/justification and complete authentication and approval.
21. Confirm Diego appears as an active member and can access the test application if its assignment and session behavior support this.
22. Deactivate and verify group membership is removed; retest downstream app access after session refresh.

### Phase D: Ownership and nested group safety

23. Review the group's **Owner** policy and identify which users, if any, should be eligible owners.
24. Do not remove the last active group owner during the lab; Microsoft Entra prevents this and may cause failed PIM ownership deactivation.
25. Document the distinction between PIM for Groups and a role-assignable group used to grant Entra roles.
26. Record that direct group management outside PIM may bypass PIM workflow; review group owner and administrator rights.
27. If the app uses nested groups or SCIM provisioning, document expected downstream delay and validate separately.

**Evidence:** `E09-group-baseline.png`, `E10-member-owner-settings.png`, `E11-eligible-member.png`, `E12-activation-removal.png`.

**Troubleshoot:** Eligibility missing: check licensing and PIM onboarding. Membership active but app denied: inspect app assignment and propagation. Ownership deactivation failed: confirm another active owner remains.

**Rollback:** Remove Diego's eligible membership, preserve at least one legitimate owner and delete only the lab group after dependencies are removed.

**Evangelist message:** “Group-based privilege can be temporary too, but the group must not become an unmonitored back door around role governance.”

---

## 🔬 Lab 04 | Manage PIM requests and approvals

**Scenario:** Oliver requests a privileged change; Priya must validate the ticket, approve a justified request and deny an unrelated request. The requestor must never approve their own elevation.

**Objective:** Complete end-to-end request, approval, denial, cancellation and expiration handling.

### Phase A: Prepare approval separation

1. Verify Labs 01–03 configured an eligible role/group with **Require approval** enabled.
2. Confirm Priya is an approver and Oliver/Diego are requestors, not approvers of their own requests.
3. Define a fictional ticket `NMHFS-CHG-042` for approved lab maintenance.
4. Define a second fictional request with no valid business justification for denial testing.

### Phase B: Submit and approve a request

5. Sign in as Oliver and navigate **PIM > My roles > Microsoft Entra roles**.
6. Choose the eligible role and select **Activate**.
7. Enter `NMHFS-CHG-042` and a concise justification; choose a permitted activation duration.
8. Complete required authentication and submit.
9. Sign out; sign in as Priya.
10. Navigate **ID Governance > Privileged Identity Management > Approve requests > Microsoft Entra roles** (or the corresponding role category).
11. Select the pending request; verify requestor, role, scope, duration, ticket and justification.
12. Select **Approve**, enter an independent approval rationale and confirm.
13. Return to Oliver's session; inspect **My requests** and the active role state.
14. Perform only the harmless approved lab task, then deactivate.

### Phase C: Deny and cancel

15. Create a second eligible **lab-only** request with inadequate justification.
16. As Priya, inspect the request and choose **Deny**, recording a reason.
17. Verify no active privilege was granted for the denied request.
18. Create a third request, leave it pending, and as the requestor use **Cancel** where supported.
19. Confirm the canceled request cannot be used to elevate privileges.
20. For PIM for Groups, repeat the approval workflow via **Approve requests > Groups** if the lab group policy requires approval.
21. Record the request status, approval actor, timestamps and audit identifiers.

### Phase D: Validate edge conditions

22. Verify the requestor cannot approve their own activation.
23. Review the configured request expiration window and whether an unapproved request must be resubmitted after it expires.
24. Test a new request after a prior activation has expired; confirm the earlier approval is not a permanent entitlement.
25. Confirm that any emergency account is **not** dependent on this routine approval workflow.

**Evidence:** `E13-request.png`, `E14-approval.png`, `E15-denial.png`, `E16-cancellation-expiry.png`.

**Troubleshoot:** Request not shown: check correct PIM role category, approver assignment and request state. Approval completed but privilege not effective: inspect role scope and propagation; refresh sign-in as needed.

**Rollback:** Cancel pending lab requests, deactivate active test roles and remove temporary eligibility when no longer needed.

**Architect interpretation:** “Approval must be an independent, documented decision, not a ceremonial second click.”

---

## 🔬 Lab 05 | Analyze PIM audit history and reports

**Scenario:** Priya must reconstruct a privileged operation across role eligibility, activation request, approval, resource change and deactivation. The SOC also needs to detect abnormal privileged activity.

**Objective:** Collect and correlate PIM audit events for Entra roles, Azure resources and groups; design retention and alerting.

### Phase A: Entra role audit

1. Sign in with a supported audit-reader or privileged role.
2. Open **ID Governance > Privileged Identity Management > Microsoft Entra roles > Resource audit**.
3. Filter to the approved lab time range.
4. Locate role setting changes, eligible assignment, activation, approval and deactivation events.
5. Open each relevant event and record actor, target, action, status and time.
6. Sign in as Oliver and inspect **My audit** for the corresponding personal activity.
7. Compare request and activation event identifiers; do not assume every asynchronous stage shares one correlation ID.

### Phase B: Azure and group audit

8. Open **PIM > Azure resources**, select `rg-nmhfs-pim-lab`, then **Resource audit / Activity**.
9. Inspect Azure role activation and resource activity associated with the lab operator.
10. Export available role assignments with child scopes if the portal supports it; distinguish eligible from active assignments.
11. Open **PIM > Groups > LAB-PIM-Support-Operators > Resource audit**.
12. Review eligible membership, activation, approval and removal events.
13. Compare group PIM events with **Entra group audit logs** and the application's observed access.

### Phase C: Reporting and retention

14. Open **Entra ID > Monitoring & health > Audit logs** and locate PIM-related directory events.
15. Open **Sign-in logs** for the privileged user and correlate authentication events with activation.
16. Record PIM **Resource audit** retention limits and plan export/diagnostic settings for longer retention where supported.
17. In an approved test environment, configure Entra diagnostic settings to a designated Log Analytics workspace or Azure Storage only if available and authorized.
18. Verify a newly generated test audit event appears in the chosen destination before claiming retention is working.
19. Create an SOC watchlist of privileged role changes, unusual activation frequency, emergency account sign-ins and unexpected permanent active assignments.
20. Prepare a redacted incident timeline with actor, scope, ticket, decision, activation and deactivation.

### Phase D: Evidence quality review

21. Identify any missing events or differing correlation IDs and document why they cannot be linked conclusively.
22. Compare PIM state with actual Azure RBAC/group assignments and application logs.
23. Produce a final privileged-access audit report with exceptions and owner actions.

**Evidence:** `E17-entra-audit.png`, `E18-azure-audit.png`, `E19-group-audit.png`, `E20-timeline-report.md`.

**Troubleshoot:** Missing events: verify date range, permissions, correct resource, asynchronous processing and retention. A role may appear active in PIM before a downstream application refreshes its authorization state.

**Rollback:** Read-only except optional diagnostic configuration; remove only lab-created diagnostic exports after preserving authorized evidence.

**Evangelist message:** “A privileged operation must be explainable from request to deactivation, with a defensible chain of evidence.”

---

## 🔬 Lab 06 | Create and manage emergency access accounts

**Scenario:** A Conditional Access error and a disrupted approval workflow prevent ordinary administrators from elevating. NMHFS needs a recovery identity that is independent, secure, monitored and periodically tested.

**Objective:** Design and implement controlled emergency-access accounts **without deliberately locking out the tenant**.

### Phase A: Emergency-access architecture

1. Document a fictional disaster scenario: ordinary admin activation and approval are unavailable.
2. Define **two separate cloud-only emergency identities** in the isolated tenant, using distinct custodians and secure credential storage.
3. Do not federate these accounts to an external identity provider whose outage might block recovery.
4. Define strong, independent authentication methods consistent with current Microsoft emergency-access guidance and organizational policy.
5. Define the minimum emergency role required to recover tenant access. Microsoft guidance commonly uses permanent active **Global Administrator** for emergency access; treat this as a highly privileged exception.
6. Define Conditional Access exclusions narrowly for emergency recovery, with separate controls, alerts and a regular review of exclusions.
7. Define a dual-control custody process, access logging, post-use rotation and incident review.

### Phase B: Create emergency identities in the isolated tenant

8. Sign in as an authorized tenant administrator with a verified alternate recovery path.
9. Open **Entra ID > Users > New user > Create new user**.
10. Create `LAB-BreakGlass-01` and `LAB-BreakGlass-02` using the tenant's actual cloud domain.
11. Use nonpersonal, uniquely identifiable account names and descriptions marking them as emergency identities.
12. Configure approved strong authentication and store recovery materials in the designated secure vault/offline custody system.
13. Assign **Global Administrator** as a **permanent active** role to the emergency accounts only after risk approval and review of current Microsoft guidance.
14. Confirm the accounts do **not** rely on PIM eligibility or routine activation approval.
15. Check that the accounts are excluded only from policies that could block emergency recovery; do not broadly weaken all protections without an approved design.
16. Record account object IDs, assigned role, authentication method category, custody owner and alerting configuration in a **private** recovery register. Never publish credentials.

### Phase C: Monitoring and safe test

17. Configure monitoring for **any sign-in** or administrative use of emergency accounts through supported Entra sign-in logs, alerting and optional Sentinel analytics.
18. Verify the monitoring destination and test alert routing before running the drill.
19. Schedule a controlled recovery drill with a second administrator present and no intentional tenant lockout.
20. Sign in as `LAB-BreakGlass-01` using the approved emergency method.
21. Confirm access to a harmless tenant administrative page; do not change production-critical settings.
22. Verify the sign-in is recorded and the SOC receives the expected alert or monitoring record.
23. Sign out and verify that emergency access is not being used for routine administrative tasks.
24. Repeat a safe sign-in validation for the second account, subject to custody policy.

### Phase D: Post-use controls

25. Record drill participants, reason, sign-in time, observed access and monitoring evidence.
26. Rotate or reseal credentials/recovery factors according to the approved post-use policy if the test involved exposing them.
27. Review the emergency accounts' active role assignments and Conditional Access exclusions.
28. Verify the normal PIM approval workflow still operates independently.
29. Document a response procedure for unexpected emergency account sign-in: verify actor, preserve logs, contain suspicious use and rotate credentials under a separate recovery plan.

**Evidence:** `E21-emergency-design.md`, `E22-account-role-redacted.png`, `E23-alert-evidence.png`, `E24-drill-record.md`.

**Troubleshoot:** Recovery login fails: inspect account state, authentication availability, policy exclusions and tenant selection. Never remove the last working recovery path while troubleshooting.

**Rollback:** In the isolated lab only, remove test emergency accounts **after** verifying other active administrators and recovery options remain. In production, emergency accounts are permanent operational controls, not disposable lab artifacts.

**Architect interpretation:** “A break-glass account is not an everyday super-admin. It is a deliberately isolated recovery mechanism with exceptional monitoring and custody.”

---

## 🚨 Integrated incident-response capstone

### Incident NMHFS-IR-2026-096: Unexpected privilege activation and recovery alert

**Simulated incident:** The SOC observes an unplanned Cloud Application Administrator activation, an Azure Contributor request for the wrong scope, and an emergency account sign-in outside an approved drill. The team must determine whether these are connected, preserve evidence and contain only confirmed unauthorized access.

### Blue-team runbook

1. Open an incident ticket; capture tenant, resource scopes, affected identities and event times.
2. Review PIM eligible and active assignments for the affected Entra role, Azure resource and group.
3. Inspect activation justification, approver, ticket, duration and policy settings.
4. Correlate PIM Resource audit, Entra audit, sign-in logs and Azure resource activity; account for asynchronous event IDs.
5. Validate whether the emergency sign-in matches a scheduled drill and approved custodian.
6. If unauthorized activity is confirmed, revoke the active **lab-only** assignment or disable the affected test path under incident authority.
7. Investigate whether the user has other permanent active roles or group-mediated permissions.
8. Confirm Azure RBAC scope is limited to `rg-nmhfs-pim-lab`; remove any unintended test assignment at a broader scope.
9. Verify emergency accounts remain available for genuine recovery while investigating suspicious use; follow the secure recovery plan rather than deleting both accounts.
10. Retest legitimate role activation with independent approval and ensure the denied request grants no privilege.
11. Confirm deactivation and downstream access removal after refresh.
12. Publish root cause, containment actions, evidence gaps, owner sign-off and policy changes.

### Capstone acceptance criteria

| Control | Pass criterion | Evidence |
|---|---|---|
| Entra role JIT | Eligible user only gains role after required activation | Role state and audit |
| Azure scope | Lab Contributor cannot modify unrelated resource group | Negative test |
| Group membership | Membership ends after deactivation | Group and app check |
| Approval | Independent approval or denial recorded | Request history |
| Audit | Timeline covers request, approval, activation and deactivation | Correlated logs |
| Emergency recovery | Safe drill works and triggers monitoring | Sign-in and alert |
| Continuity | Routine access unaffected by containment | Positive test |

---

## 📸 Evidence matrix and acceptance criteria

| Lab | Evidence IDs | Required proof | Status |
|---|---|---|---|
| 01 | E01–E04 | Entra role policy, eligibility, activation | ☐ Not run |
| 02 | E05–E08 | Azure RBAC scope and JIT | ☐ Not run |
| 03 | E09–E12 | Group member/owner policies and activation | ☐ Not run |
| 04 | E13–E16 | Approval, denial and cancellation | ☐ Not run |
| 05 | E17–E20 | Audit reports and timeline | ☐ Not run |
| 06 | E21–E24 | Emergency access design and monitored drill | ☐ Not run |
| Capstone | C01–C06 | Investigation, containment and recovery | ☐ Not run |

```yaml
lab_id: PIM-04
change_ticket: NMHFS-LAB-PIM-004
business_owner: Asha Rao (fictional)
security_architect: Meghna Iyer (fictional)
tenant_id: REDACTED
role_and_scope: NOT_EXECUTED
eligible_assignment: NOT_EXECUTED
activation_request: NOT_EXECUTED
approver_decision: NOT_EXECUTED
negative_test: NOT_EXECUTED
deactivation_test: NOT_EXECUTED
audit_evidence: PENDING
rollback: NOT_EXECUTED
```

> [!TIP]
> Capture baseline, policy, assignment, request, approval, effective permissions, deactivation, audit and rollback. **Never include emergency account secrets or recovery material** in screenshots or public repositories.

---

## 🎙️ Architect and evangelist questions

**Q1. What is PIM?**  
**Model answer:** Microsoft Entra PIM governs time-bound, approval-controlled privileged assignments for supported directory roles, Azure resources and groups.

**Q2. Eligible versus Active?**  
**Model answer:** Eligible means the user may request activation; Active means the privileges are currently assigned and usable, subject to propagation and authorization.

**Q3. Entra role versus Azure role?**  
**Model answer:** Entra roles administer directory/identity functions; Azure RBAC roles administer Azure resource scopes.

**Q4. Why avoid permanent Global Administrator?**  
**Model answer:** It increases standing privilege and the potential blast radius of account compromise; reserve permanent emergency assignments for explicitly controlled recovery identities.

**Q5. What does activation duration control?**  
**Model answer:** How long an eligible role activation remains active before expiration, not the entire lifetime of the eligibility assignment.

**Q6. Why use an authentication context for PIM?**  
**Model answer:** It can require a specified authentication strength at activation rather than relying solely on a prior sign-in.

**Q7. Can a requestor approve their own PIM request?**  
**Model answer:** Approval should be independent; PIM group approval guidance explicitly disallows self-approval.

**Q8. What is the difference between PIM for Groups membership and ownership?**  
**Model answer:** Membership controls participation in the group's downstream access; ownership controls management of the group. Separate policies apply.

**Q9. What is a role-assignable group?**  
**Model answer:** A specially configured group permitted to hold Microsoft Entra role assignments, with additional restrictions on its management.

**Q10. Why scope Azure PIM to a resource group?**  
**Model answer:** It reduces the reach of temporary privilege compared with subscription-wide RBAC.

**Q11. Are Azure PIM settings inherited by child scopes?**  
**Model answer:** No. Role settings are per role and resource; a higher-scope policy doesn't automatically become the lower-scope policy.

**Q12. Can downstream app access persist after PIM deactivation?**  
**Model answer:** Yes, temporarily, depending on token/session caching and application behavior. Validate effective authorization.

**Q13. What does a PIM audit report show?**  
**Model answer:** Role settings and assignments, activation activity, approvals and related changes, within the available log scope and retention.

**Q14. Why can correlation IDs differ within one activation?**  
**Model answer:** Approval, scheduled activation and deactivation may be processed asynchronously and generate separate correlation identifiers.

**Q15. What is a break-glass account?**  
**Model answer:** A tightly controlled emergency identity that can restore administrative access when ordinary authentication or PIM processes fail.

**Q16. Why should emergency access not depend on PIM approval?**  
**Model answer:** An approval-system outage could prevent recovery exactly when privileged access is needed most.

**Q17. How do you monitor emergency access?**  
**Model answer:** Alert on sign-ins and privileged actions, correlate with approved drills, and investigate every unexplained use.

**Q18. Why use two emergency accounts?**  
**Model answer:** To avoid a single recovery identity becoming a single point of failure, with independent custody and authentication where feasible.

**Q19. What is the safest way to roll out PIM?**  
**Model answer:** Inventory standing access, establish recovery, pilot eligible assignments, validate activation and expiry, then remove unnecessary permanent roles.

**Q20. What is the executive value of PIM?**  
**Model answer:** Reduced standing privilege, controlled elevation, clearer accountability, audit-ready evidence and more resilient emergency recovery.

---

## 🧹 Cleanup and operational handover

1. Export and redact PIM request history, audit logs, settings and test results.
2. Deactivate all temporary lab activations.
3. Cancel pending test requests and remove lab-only eligible assignments.
4. Restore role settings from the recorded baseline only with authorized approval.
5. Remove test Azure RBAC assignments and delete `rg-nmhfs-pim-lab` after checking resource dependencies and charges.
6. Remove PIM for Groups eligibility and delete the lab group only after confirming no downstream access dependencies.
7. Preserve emergency recovery capability at all times. In the isolated lab, remove test emergency identities only after verifying alternate active administrators.
8. Remove test diagnostic exports only if they were created solely for this lab and retention requirements permit deletion.
9. Confirm no user retains unexpected permanent Entra or Azure privileged assignments.
10. Deliver an operational runbook: role owners, activation limits, approvers, notification routing, access reviews, audit retention, emergency custody and periodic recovery drills.

### Suggested GitHub repository structure

```text
SC300-Entra-PIM-Privileged-Access/
├── README.md
├── evidence/
│   ├── lab-01/
│   ├── lab-02/
│   ├── lab-03/
│   ├── lab-04/
│   ├── lab-05/
│   ├── lab-06/
│   └── capstone/
├── diagrams/
├── templates/
│   ├── privileged-role-matrix.md
│   ├── pim-approval-register.md
│   ├── privileged-audit-timeline.md
│   └── emergency-access-drill.md
└── lessons-learned.md
```

---

## 🔗 Official Microsoft references

1. **[R01]** [SC-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)
2. **[R02]** [What is Microsoft Entra PIM?](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
3. **[R03]** [PIM deployment plan](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-deployment-plan)
4. **[R04]** [Get started with PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-getting-started)
5. **[R05]** [Configure Entra role settings](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
6. **[R06]** [Assign Entra roles in PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-add-role-to-user)
7. **[R07]** [Activate Entra roles](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-activate-role)
8. **[R08]** [Assign Azure resource roles](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-assign-roles)
9. **[R09]** [Configure Azure role settings](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-configure-role-settings)
10. **[R10]** [Activate Azure roles](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-activate-your-roles)
11. **[R11]** [PIM for Groups overview](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/concept-pim-for-groups)
12. **[R12]** [Configure PIM for Groups settings](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/groups-role-settings)
13. **[R13]** [Assign PIM for Groups eligibility](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/groups-assign-member-owner)
14. **[R14]** [Activate PIM group membership/ownership](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/groups-activate-roles)
15. **[R15]** [Approve PIM for Groups requests](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/groups-approval-workflow)
16. **[R16]** [Audit Entra role PIM history](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-use-audit-log)
17. **[R17]** [Audit Azure resource PIM history](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/azure-pim-resource-rbac)
18. **[R18]** [Audit PIM for Groups](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/groups-audit)
19. **[R19]** [Manage emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
20. **[R20]** [Security operations for PIM](https://learn.microsoft.com/en-us/entra/architecture/security-operations-privileged-identity-management)
21. **[R21]** [Entra diagnostic settings and Azure Monitor](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-configure-diagnostic-settings)
22. **[R22]** [Entra audit logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs)
23. **[R23]** [Entra sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)
24. **[R24]** [Entra ID Governance licensing](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals)
25. **[R25]** [PIM for Azure roles access reviews](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-create-roles-and-resource-roles-review)
26. **[R26]** [PIM-only mode for Azure (preview)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-enable-pim-only-mode)

---

## ✅ Portfolio completion statement

**Coverage:** All **six** requested technical areas under **Plan and automate identity governance (20–25%)**, using the **October 28, 2026** SC-300 reference baseline.  
**Level:** SC-300 implementation + SC-100 architect reasoning + Security Evangelist explanation.  
**Status:** **Lab manual prepared.** Actual PIM settings, assignments, approvals, audits, emergency account drills and screenshots remain to be executed and documented.

> *The goal of privileged access architecture is not to make administrators powerless. It is to make privilege deliberate, temporary, scoped, attributable and recoverable.*
