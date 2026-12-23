# 🛡️ SC-300 | Enterprise Entitlement Management and Identity Governance

> **Microsoft Security Architect • Identity & Access Administrator • Security Evangelist Portfolio**  
> **Exam reference:** Skills measured as of **October 28, 2026**  
> **Main topic:** Plan and automate identity governance (20–25%)  
> **Focus:** Plan and implement entitlement management in Microsoft Entra  
> **Delivery:** Seven architect-grade hands-on labs, enterprise capstone, Mermaid diagrams, evidence register, interview bank and official Microsoft Learn references.

![SC-300](https://img.shields.io/badge/SC--300-Identity-0078D4) ![SC-100](https://img.shields.io/badge/SC--100-Architect-512BD4) ![Entra](https://img.shields.io/badge/Microsoft-Entra_Governance-107C10) ![Status](https://img.shields.io/badge/Status-Lab_Manual-orange)

> [!IMPORTANT]
> This document is a **GitHub-ready practice manual**, not proof of lab execution. All company details, identities, projects, incidents and sample documents are fictional. Use an isolated licensed Microsoft Entra tenant, real test accounts you control and synthetic content only. Validate current portal paths and licensing against Microsoft Learn before any production implementation. Never publish passwords, redemption links, real personal data or unredacted identity records.

## 📑 Table of Contents

1. [Mission and learning outcomes](#-mission-and-learning-outcomes)
2. [Enterprise scenario and stakeholders](#-enterprise-scenario-and-stakeholders)
3. [Architecture and governance workflow](#-architecture-and-governance-workflow)
4. [Prerequisites and lab preparation](#-prerequisites-and-lab-preparation)
5. [Lab 01: Plan entitlements](#-lab-01--plan-entitlements)
6. [Lab 02: Catalogs](#-lab-02--create-and-configure-catalogs)
7. [Lab 03: Access packages](#-lab-03--create-and-configure-access-packages)
8. [Lab 04: Access requests](#-lab-04--manage-access-requests)
9. [Lab 05: Terms of use](#-lab-05--implement-and-manage-terms-of-use)
10. [Lab 06: External lifecycle](#-lab-06--manage-the-lifecycle-of-external-users)
11. [Lab 07: Connected organizations](#-lab-07--configure-and-manage-connected-organizations)
12. [Integrated incident-response capstone](#-integrated-incident-response-capstone)
13. [Evidence matrix and acceptance criteria](#-evidence-matrix-and-acceptance-criteria)
14. [Architect and evangelist questions](#-architect-and-evangelist-questions)
15. [Cleanup and operational handover](#-cleanup-and-operational-handover)
16. [Official Microsoft references](#-official-microsoft-references)

---

## 🎯 Mission and learning outcomes

**Mission:** Replace permanent, email-driven access provisioning with a policy-governed entitlement lifecycle across internal employees and external research partners. Demonstrate how Microsoft Entra ID Governance controls **who can request**, **who approves**, **what is provisioned**, **how long it lasts**, **what terms must be accepted**, and **when access and external accounts are removed**.

| SC-300 action | Hands-on outcome | Architect decision |
|---|---|---|
| Plan entitlements | Approved access and SoD matrix | Least privilege, owner, risk, expiry |
| Create/configure catalogs | Dedicated catalog and delegated owner | Governance boundary and resource ownership |
| Create/configure access packages | Internal and partner access packages | Resource roles, policy, approval, lifecycle |
| Manage access requests | Request, approve, deny, cancel and audit | Separation of requester and approver |
| Implement ToU | PDF policy and CA enforcement | Consent evidence and user experience |
| External user lifecycle | Onboard, expire and deprovision guest access | Guest removal and retained dependencies |
| Connected organizations | Partner-specific organization and policy | Domain trust and external eligibility |

### Core concepts

- **Catalog:** Container for access packages and their available resources, with delegated ownership.
- **Access package:** Bundle of resource roles and policies. The package alone does not automatically grant access to everybody.
- **Policy:** Controls eligible requestors, approval, duration, expiration and, where supported, reviews and external lifecycle behavior.
- **Assignment:** Actual access granted to a specific identity under a package policy.
- **Connected organization:** An entitlement management construct for identifying external organizations whose users may request packages. It is **not** itself a cross-tenant trust or automatic user provisioning mechanism.
- **Terms of use:** A PDF-backed acceptance requirement enforced with Microsoft Entra Conditional Access, separate from package request questions or business agreements.
- **Deprovisioning:** Removing a package assignment removes the resources delivered by that package; other independent assignments or access paths must be investigated separately.

---

## 🏢 Enterprise scenario and stakeholders

### Northstar Meridian Health & Financial Services (NMHFS)

**Fictional footprint:** Bengaluru headquarters, Paris clinical research office, London insurance operations. Technology estate: Microsoft Entra ID, Microsoft 365, Teams, SharePoint Online, Intune, Conditional Access, Microsoft Entra ID Governance, Microsoft Defender XDR and optional Microsoft Sentinel.

**Fictional partner:** **Helios Clinical Research Consortium (HCRC)**, an independent research collaborator with a separate Entra tenant and a domain controlled by the *actual lab partner* during testing. `hcrc.example` is a **documentation-only placeholder**, not a domain to enter into a live verified-domain or invitation workflow.

| Person | Fictional role | Accountability |
|---|---|---|
| Asha Rao | Group CISO | Risk acceptance and governance standard |
| Meghna Iyer | Identity Architect | Catalog and entitlement architecture |
| Julien Moreau | Clinical Data Owner | Resource approval and sponsor |
| Oliver Hughes | Identity Operations Engineer | Configures packages and lifecycle |
| Priya Nair | SOC Lead | Monitors abnormal access and audit trails |
| Sara Bennett | Internal researcher | Internal requestor and positive tester |
| Ethan Clarke | Claims analyst | Intentionally ineligible requestor |
| Léa Martin | HCRC external researcher | External requestor, real test account required |
| Diego Fernandes | Help Desk Lead | Validates denied requests and user support |

### Business problem register

| Problem | Consequence | Target control | Test evidence |
|---|---|---|---|
| Permanent guest access | Former partner retains data access | Expiring access package | Expiry and removal record |
| Shared approval mailbox | No accountable approval | Named sponsor and approver | Request history |
| Ad hoc Teams membership | Inconsistent access | Package-delivered resource roles | Group/Teams membership change |
| No external terms acceptance | Policy dispute and audit gap | Entra ToU + CA | Accepted/declined record |
| Partner users self-invite | Unauthorized partner entry | Connected organization + restricted request policy | Ineligible request denied |
| Conflicting clinical and claims duties | Separation-of-duties risk | Eligibility and approval checks | Negative test and exception register |
| Stale guest account after project | Identity sprawl | Lifecycle settings and cleanup verification | Guest account status |

**Design principle:** Package approval does not replace application-level authorization, Conditional Access, data classification, or periodic access review.

---

## 🏗️ Architecture and governance workflow

```mermaid
flowchart LR
  I[Internal researcher] --> MY[My Access portal]
  X[External HCRC researcher] --> MY
  CO[Connected organizations] --> P[External request policy]
  MY --> P
  MY --> PI[Internal request policy]
  P --> A[Approval workflow]
  PI --> A
  A --> PKG[Clinical research access package]
  CAT[Research catalog] --> PKG
  PKG --> GR[Security group role]
  PKG --> TM[Teams or SharePoint resource role]
  GR --> DATA[Approved synthetic research data]
  TM --> DATA
  CA[Conditional Access + Terms of Use] --> DATA
  PKG --> EXP[Expiration and access removal]
  EXP --> AUD[Audit / identity governance reporting]
  AUD --> SOC[SOC / Sentinel optional]
```

```mermaid
sequenceDiagram
  participant User as Partner researcher
  participant Portal as My Access
  participant Gov as Entitlement management
  participant Owner as Julien - Approver
  participant Entra as Entra directory
  User->>Portal: Request research package
  Portal->>Gov: Validate eligible organization and policy
  Gov->>Owner: Approval request
  Owner-->>Gov: Approve or deny
  alt Approved
    Gov->>Entra: Create/reuse B2B identity and assign resources
    Entra-->>User: Invitation/redemption or access notification
    User->>Entra: Sign in and meet CA/ToU requirements
    Gov->>Entra: Expire or remove assignment at lifecycle boundary
  else Denied
    Gov-->>User: Access not granted
  end
```

```mermaid
flowchart TD
  A[Business resource request] --> B[Classify sensitivity and owner]
  B --> C[Catalog and resource roles]
  C --> D[Eligibility, approval and expiration policy]
  D --> E[Internal / external request]
  E --> F{Approval?}
  F -->|Denied| G[No package assignment]
  F -->|Approved| H[Provision resources]
  H --> I[Conditional Access and ToU]
  I --> J[Periodic review / expiration]
  J --> K{Still needed?}
  K -->|Yes| L[Renew through approved process]
  K -->|No| M[Remove assignment and validate guest lifecycle]
```

---

## 🧰 Prerequisites and lab preparation

### Licensing, permissions and resources

- Microsoft Entra **ID Governance** or eligible **Entra ID P2 / EMS E5** licensing for entitlement management. Confirm external-user licensing and current billing terms before onboarding.
- Microsoft Entra **P1** and **Conditional Access Administrator** permissions for Terms of Use.
- A dedicated **Identity Governance Administrator** or delegated catalog owner/creator, plus a separate **Conditional Access Administrator** for ToU.
- Microsoft 365 Teams/SharePoint test resources, with licenses required for the selected services.
- At least two internal lab users, a dedicated approver, and an external **test account you control in a separate organization/tenant** for true external request validation.
- A test-only SharePoint site, security group, optional Teams team, and a PDF with fictional policy wording.
- Portals: **https://entra.microsoft.com** and **https://myaccess.microsoft.com**.

> [!CAUTION]
> External request validation requires a real eligible partner identity. A fictional company name or `.example` domain is only documentation and cannot complete B2B redemption. If a second tenant is unavailable, complete configuration steps and mark live external validation **BLOCKED**, not passed.

### One-time preparation

1. In Entra admin center, verify the **lab tenant** and note the tenant ID in a private record.
2. Under **Entra ID > Users > New user**, create internal lab accounts for Sara, Ethan and Julien using your tenant's actual verified domain.
3. Create a security group `LAB-Research-Data-Readers` with **Assigned** membership and initially no members.
4. Create a second group `LAB-Research-Restricted-Approvers` for named authorized reviewers, separate from the requestor group.
5. In SharePoint admin center, create a **test-only** site `LAB-Clinical-Research` and upload `Synthetic-Clinical-Research-Overview.docx` containing no patient information.
6. Verify the governance admin can open **ID Governance > Entitlement management > Catalogs / Access packages**.
7. Confirm the requester can open **My Access** and that the approver can access their approval view.
8. Record existing B2B collaboration settings, cross-tenant access restrictions, external invitation restrictions and Conditional Access policies.
9. Create a change log: `NMHFS-LAB-IG-001` through `NMHFS-LAB-IG-007`; document baseline and rollback for each.
10. Create screenshot folders under `evidence/lab-01` through `evidence/lab-07`; do not place real invitation URLs or unredacted UPNs in the repository.

---

## 🔬 Lab 01 | Plan entitlements

**Scenario:** HCRC researchers require temporary access to a clinical collaboration site; NMHFS employees require separate access with different approval and expiration rules. The legacy process adds users directly to Teams and never reliably removes them.

**Objective:** Build a risk-based entitlement design with ownership, eligibility, resource roles, approvals, terms and expiry.

### Phase A: Business and data discovery

1. Interview fictional owner Julien: document the approved research collaboration purpose and sponsor.
2. Classify the fictional data as `NMHFS-Confidential-Research`; state explicitly that this is a **scenario label**, not a native Purview sensitivity label unless implemented.
3. Identify resources: `LAB-Research-Data-Readers`, test SharePoint site and optionally a Teams team.
4. For each resource, identify the minimum **resource role** needed (for example, group member or SharePoint site visitor).
5. Separate internal staff eligibility from external HCRC eligibility.
6. Identify privileged or conflicting roles that must **not** be included in a broad package.
7. Set scenario policy durations: **internal 30 days** and **external 14 days**, subject to portal-supported settings and business approval.
8. Define a **single named business approver** for the basic lab and an optional second-stage security approval for higher-risk access.
9. Define requester justification and project code `NMHFS-RESEARCH-LAB` as required information where supported.
10. Specify that approval, ToU acceptance and CA requirements are **separate controls**.

### Phase B: Design the entitlement matrix

11. Create an entitlement matrix with columns: persona, eligibility, resource, role, approver, duration, ToU, reviewer, owner and deprovision action.
12. Add Sara as eligible internal researcher; Ethan as ineligible for the research package.
13. Add Léa as an eligible external HCRC researcher **only after** her real test organization is connected and allowed by policy.
14. Document who can create catalogs, who can own catalogs and who can approve requests.
15. Record an emergency-access exception process separate from self-service research access.
16. Define expected negative tests: ineligible requestor, denied approval, expired assignment, declined ToU and wrong partner organization.
17. Obtain fictional CISO and data-owner sign-off in the lab register.

### Phase C: Operational controls

18. Define an access-review cadence and a periodic resource membership reconciliation process.
19. Define which event closes a research engagement: project end, sponsor withdrawal, policy expiry or security incident.
20. Specify how to identify **other independent grants** before claiming a guest is fully deprovisioned.
21. Record a rollback procedure: disable package request policies, remove test assignments, restore previous group membership and delete only lab-owned artifacts.

**Acceptance:** Approved matrix covers all personas, resources, approvals, lifecycle decisions and negative tests.

**Evidence:** `E01-entitlement-matrix.md`, `E02-risk-register.md`, `E03-approval-model.md`.

**Troubleshoot:** If resource owner or business purpose is unknown, stop onboarding; technical entitlement automation cannot replace ownership.

**Rollback:** Revise the plan; no tenant state changed.

**Evangelist message:** “The first identity governance control is not automation. It is defining who should have access, why, and for how long.”

---

## 🔬 Lab 02 | Create and configure catalogs

**Scenario:** The clinical division wants to manage its research resources without gaining tenant-wide identity administrator privileges.

**Objective:** Create a dedicated catalog, delegate ownership and add approved resources.

### Phase A: Create catalog

1. Sign in as **Identity Governance Administrator** or an authorized catalog creator.
2. Navigate **ID Governance > Catalogs** (or **ID Governance > Entitlement management > Catalogs** in your portal).
3. Select **New catalog**.
4. Name `LAB-CAT-Clinical-Research`.
5. Description: `Temporary, policy-governed access to fictional NMHFS clinical research resources`.
6. Set **Enabled = Yes**.
7. For the initial internal-only configuration, set **Enabled for external users = No**; Lab 07 will change this after partner validation.
8. Select **Create**.
9. Open the catalog **Overview** and record catalog ID, status and owner.

### Phase B: Delegate catalog ownership

10. Open **Roles and administrators / Catalog roles** (as shown in the current portal).
11. Add Julien's lab identity as **Catalog owner**.
12. Add an approved backup owner if supported by the tenant's governance standard.
13. Sign in as Julien and verify he can manage **this catalog** but cannot change unrelated catalogs or tenant-wide Conditional Access settings.
14. Record the effective delegation and negative test.

### Phase C: Add resources

15. Within `LAB-CAT-Clinical-Research`, open **Resources > Add resources**.
16. Choose **Groups and Teams** and select `LAB-Research-Data-Readers`.
17. Select the resource and add it to the catalog.
18. Optionally add the approved SharePoint site using the **SharePoint sites** resource picker, after confirming the site is supported and available.
19. Inspect the resource list and record each resource type and available resource role.
20. Verify no unrelated production group or site was included.

### Phase D: Validation and boundary tests

21. Refresh the catalog and confirm it is enabled and has the intended resource(s).
22. As the delegated owner, attempt to add a **lab-only** resource and confirm the expected allowed action.
23. Attempt to manage a different catalog without assignment; document expected denial.
24. Review **Entra audit logs** and entitlement management audit events where available.

**Evidence:** `E04-catalog.png`, `E05-delegation.png`, `E06-resources.png`, `E07-negative-delegation.png`.

**Troubleshoot:** Missing resource picker entry may indicate insufficient ownership, unsupported resource type, missing service principal or lack of rights to the resource. Catalog creation requires the appropriate governance role.

**Rollback:** Remove added test resources and delegated owners; delete the lab catalog only after dependent packages are removed.

**Architect interpretation:** “A catalog is a governance delegation boundary, not a security group or an access grant.”

---

## 🔬 Lab 03 | Create and configure access packages

**Scenario:** Sara needs internal research access with manager approval, while external HCRC researchers need a separate, shorter-lived policy and sponsor approval.

**Objective:** Create an access package with a real resource role and an internal request policy; prepare an external policy for Lab 07.

### Phase A: Create access package

1. Open **ID Governance > Entitlement management > Access packages**.
2. Select **New access package**.
3. Name `LAB-PKG-Clinical-Research`.
4. Description: `Time-limited access to fictional research collaboration resources`.
5. Select catalog `LAB-CAT-Clinical-Research`.
6. Continue to **Resource roles**.
7. Select `LAB-Research-Data-Readers` from the catalog.
8. Choose the minimum role **Member**.
9. If the SharePoint test site is available, add the appropriate **Visitor** role only if the business requirement needs it.
10. Confirm the role selection and continue to **Requests**.

### Phase B: Configure internal request policy

11. Choose **For users in your directory**.
12. Restrict eligible requestors to the approved pilot group or specific internal test users. Include Sara; exclude Ethan from eligibility.
13. Enable **Require approval = Yes**.
14. Select a single-stage approver (Julien's lab identity) or the supported named-approver setting.
15. Configure approval justification and the available decision window.
16. Configure requester justification or requestor information if available.
17. Continue to **Lifecycle**.
18. Set assignment expiration to **30 days** for this fictional internal pilot.
19. Configure any available review/renewal options consistent with the approved matrix.
20. Review the package, resource roles, eligibility, approval and expiration; select **Create**.

### Phase C: Inspect and extend policies

21. Open `LAB-PKG-Clinical-Research > Policies`.
22. Confirm the internal policy exists and is enabled.
23. Inspect **Assignments**; expect none until a real request is approved or an administrator directly assigns access.
24. Record the package's My Access request link only in the **private** lab workbook.
25. Do not enable an unrestricted external policy at this stage; configure the partner-specific policy in Lab 07.

**Acceptance:** Package created, correct catalog and resource roles, internal policy with approval and 30-day expiration, no unintended assignments.

**Evidence:** `E08-package.png`, `E09-resource-roles.png`, `E10-internal-policy.png`.

**Troubleshoot:** Missing resource means it was not added to the catalog or the operator lacks required permissions. An access package must have a policy before users can receive assignments through it.

**Rollback:** Disable the package policy, remove assignments created during later labs, then delete the package only after all dependent tests.

**Evangelist message:** “The package defines what users get; the policy defines who can ask, who must approve, and when the grant ends.”

---

## 🔬 Lab 04 | Manage access requests

**Scenario:** Sara requests access for a project; Ethan attempts the same request despite not being eligible. Julien must approve one request and reject another eligible but unjustified test request.

**Objective:** Exercise request, approval, denial, assignment verification and removal.

### Phase A: Submit an eligible request

1. Sign in as Sara at **https://myaccess.microsoft.com**.
2. Open **Access packages** and locate `LAB-PKG-Clinical-Research`.
3. Select **Request**.
4. Enter justification `NMHFS-RESEARCH-LAB: review fictional clinical summaries`.
5. Complete required requestor questions if configured.
6. Submit and record request ID and pending status.
7. Sign out; sign in as Julien to **My Access > Approvals**.
8. Locate the pending request, inspect resource scope, requester and justification.
9. Select **Approve**, enter an approval reason and submit.
10. As the administrator, open **ID Governance > Entitlement management > Access packages > LAB-PKG-Clinical-Research > Assignments**.
11. Confirm Sara's assignment and its expiration date.
12. Check membership in `LAB-Research-Data-Readers` and test access to the approved synthetic SharePoint resource.

### Phase B: Deny and ineligibility tests

13. Sign in as Ethan and attempt to locate/request the package.
14. Confirm Ethan is not eligible under the policy; record the actual portal behavior, not an assumed error text.
15. Create a **second eligible test requestor** in the pilot scope, if needed for a denial demonstration.
16. Submit a deliberately unjustified request with a harmless test explanation.
17. As Julien, open the pending request and select **Deny** with a recorded reason.
18. Verify the denied requestor receives **no package assignment** and no new resource membership.
19. Inspect request history and audit records for both outcomes.

### Phase C: Revoke and verify

20. In the package **Assignments** view, select Sara's **lab-only** assignment.
21. Use the supported **Remove assignment** action and confirm the change.
22. Recheck the delivered security group membership and SharePoint authorization after provisioning catches up.
23. Verify any independently assigned resource access separately; removing the package does not prove all possible access is gone.
24. Restore a test assignment only if needed for the external lifecycle capstone, and record the new expiry.

**Evidence:** `E11-request.png`, `E12-approval.png`, `E13-assignment.png`, `E14-denied-request.png`, `E15-removal.png`.

**Troubleshoot:** Request missing: check package visibility, eligible requestors and policy state. Assignment not materialized: check provisioning state, resource ownership and audit/error details.

**Rollback:** Remove all lab assignments and restore only intentional baseline membership.

**Architect interpretation:** “An approval is a decision record. The actual control is the resource assignment and its verified removal.”

---

## 🔬 Lab 05 | Implement and manage Terms of Use

**Scenario:** External researchers must accept a clear NMHFS acceptable-use statement before accessing research collaboration data. The company needs acceptance evidence without relying on email acknowledgements.

**Objective:** Create a PDF-backed Entra ToU and enforce it with a narrowly scoped Conditional Access policy.

### Phase A: Create ToU document

1. Draft a fictional `NMHFS-Research-Acceptable-Use.pdf` containing permitted data use, confidentiality, incident reporting and contact details.
2. Include a version identifier `LAB-TOU-v1` and a fictional effective date in the PDF.
3. Keep content readable on mobile; Microsoft recommends larger text for mobile presentation.
4. Store the PDF in a private lab location and ensure it contains no actual contract or personal data.

### Phase B: Register ToU in Entra

5. Sign in as **Conditional Access Administrator**.
6. Open **Entra ID > Conditional Access > Terms of use**.
7. Select **New terms**.
8. Name `LAB-TOU-Research-Collaboration`.
9. Upload the PDF and select the correct document language.
10. Display name: `NMHFS Research Collaboration Acceptable Use`.
11. Enable **Require users to expand terms** for the demonstration if supported.
12. Choose per-device acceptance and reacceptance options based on the documented lab policy.
13. For enforcement, select **Custom policy** if the portal prompts for a Conditional Access policy; avoid an automatic all-user deployment.
14. Save and verify the ToU object exists.

### Phase C: Create and test Conditional Access enforcement

15. Open **Conditional Access > Policies > New policy**.
16. Name `LAB-CA-Research-ToU`.
17. Include only the intended **lab pilot users/guests**; exclude emergency access identities.
18. Target the supported **research application/resource** rather than all cloud apps.
19. Under **Grant**, select **Grant access** and **Require terms of use**, choosing `LAB-TOU-Research-Collaboration`.
20. Set policy to **Report-only** first, save and review expected impact.
21. After review, set the pilot policy **On**.
22. Sign in as Sara or the approved external test identity to the targeted resource.
23. Confirm ToU is presented and select **Accept**; record the successful sign-in and acceptance.
24. Repeat with a separate eligible test identity and select **Decline**; confirm the access outcome and capture evidence.
25. Return to **Terms of use**, open the policy's acceptance/decline report and compare with audit logs.

### Phase D: Lifecycle and versioning

26. Review how users are prompted when ToU terms change and whether reacceptance is configured.
27. Record the version, language, owner and retention decision in the ToU register.
28. Do not overwrite a legal document without approval; maintain a versioning and user communication plan.

**Evidence:** `E16-tou-pdf.png`, `E17-tou-settings.png`, `E18-ca-tou.png`, `E19-accept-decline.png`.

**Troubleshoot:** No prompt: check policy On state, resource targeting, identity scope, prior acceptance and existing sessions. Do not assume ToU can enforce restrictions on unsupported clients.

**Rollback:** Disable `LAB-CA-Research-ToU`, then delete the test ToU only after checking dependencies and preserving authorized audit evidence.

**Evangelist message:** “Terms of Use makes the acceptable-use obligation visible and auditable at the point of access; it does not replace legal review or technical authorization.”

---

## 🔬 Lab 06 | Manage the lifecycle of external users

**Scenario:** HCRC researcher Léa joins a short project. NMHFS must invite or provision access through an approved package, track redemption, expire the grant and determine whether the guest account should be removed.

**Objective:** Demonstrate external B2B onboarding, assignment expiry and removal verification.

> [!WARNING]
> The **actual external request** depends on Lab 07's connected organization and external access policy. Complete Lab 07 configuration first, then return here for the live external lifecycle test. Use a real external test identity you control; do not send invitations to arbitrary third parties.

### Phase A: Pre-onboarding checks

1. Confirm external collaboration and cross-tenant settings allow the **approved test partner**.
2. Confirm the catalog is enabled for external users and the access package has a partner-eligible policy from Lab 07.
3. Verify the resource owner approved the exact resources, group role and 14-day external assignment duration.
4. Confirm the real test partner account can receive invitation and access notifications.
5. Check that the external user does not already have independent access to the same resource.

### Phase B: External request and redemption

6. From the external test account, open the approved access package request link or the eligible My Access view.
7. Submit a request with justification `HCRC pilot research - fictional records only`.
8. As Julien, inspect the pending request and confirm it originates from the expected connected organization.
9. Approve the request with a recorded justification.
10. In Entra, inspect **Users** for the guest identity and the package **Assignments** page for the newly granted assignment.
11. Complete B2B invitation redemption/sign-in as the external tester using the real partner account.
12. Verify the guest meets applicable Conditional Access and ToU requirements.
13. Verify the guest receives only the intended package-delivered group/site access.
14. Attempt an unrelated test resource and document expected denial.

### Phase C: Expiration and removal

15. In the external package policy, confirm **14-day expiration** and inspect the policy's **external user lifecycle** settings.
16. Where supported, configure the action for an external identity **when its last access package assignment is removed/expired**, including the specified block/remove behavior and delay.
17. For an immediate controlled test, remove the lab guest's package assignment administratively rather than waiting for the full period.
18. Confirm package-delivered group membership and resource access are removed.
19. Inspect whether the guest is **blocked**, **still present**, or **deleted** according to the configured lifecycle behavior and timing.
20. If the guest remains because of another assignment or a configured delay, record that accurately; do not manually delete a shared guest without dependency review.
21. Review Entra audit logs and entitlement assignment history for the transition.

### Phase D: Rejoin and exception control

22. Attempt a new request after expiry with the same external test identity.
23. Confirm the current eligibility/approval process applies; previous project access is not silently reissued.
24. Document a sponsor-driven extension process with a new end date and reapproval.
25. Record the offboarding completion criteria: no active package assignment, no independent resource access, guest lifecycle state and owner sign-off.

**Evidence:** `E20-external-request.png`, `E21-guest-redemption.png`, `E22-external-assignment.png`, `E23-removal-state.png`.

**Troubleshoot:** Failed redemption: inspect cross-tenant/B2B settings, identity provider, invitation state, Conditional Access and resource authorization. Delayed removal: inspect lifecycle settings and other package assignments.

**Rollback:** Recreate only approved test access if required; do not restore expired access without a new authorization record.

**Architect interpretation:** “Removing a package grant is not identical to deleting a guest account. Both the resource entitlement and the identity lifecycle need independent verification.”

---

## 🔬 Lab 07 | Configure and manage connected organizations

**Scenario:** Only HCRC researchers should request the external clinical research package. Requests from other organizations must not become eligible simply because they know the package link.

**Objective:** Create a connected organization, enable catalog external requests and configure a partner-scoped access package policy.

### Phase A: Validate external partner

1. Obtain the **real test partner tenant/domain** from the authorized HCRC lab administrator.
2. Confirm that the domain belongs to the intended test organization and that B2B collaboration is permitted.
3. Document the external sponsor, business contract reference and approved research data boundary.
4. Review existing connected organizations to avoid duplicate or overly broad entries.

### Phase B: Create connected organization

5. Sign in to Entra admin center as an authorized entitlement management administrator.
6. Open **ID Governance > Entitlement management > Connected organizations**.
7. Select **Add connected organization** or **New connected organization**.
8. Enter display name `LAB-CO-HCRC-Research`.
9. Enter the **actual test partner domain/tenant** in the identity-source selection experience; do not enter `hcrc.example`.
10. Review the resolved organization identity and verify it matches the approved partner.
11. Select the appropriate state and sponsorship settings offered by the portal.
12. Save the connected organization and verify its identity source and state.

### Phase C: Enable external catalog requests

13. Open **ID Governance > Catalogs > LAB-CAT-Clinical-Research > Overview/Properties**.
14. Set **Enabled for external users = Yes** and save.
15. Confirm the catalog is still enabled and that its resources remain limited to the research scope.
16. Open **Access packages > LAB-PKG-Clinical-Research > Policies > Add policy**.
17. Name the policy `LAB-POL-HCRC-External-14D`.
18. Under **Users who can request access**, select **For users not in your directory**.
19. Choose **Specific connected organizations** and select `LAB-CO-HCRC-Research`.
20. Require approval from Julien as internal sponsor; optionally add a second security approval stage if supported and required.
21. Configure requester justification and any necessary requestor questions.
22. Under **Lifecycle**, set assignment duration to **14 days** and configure external-user lifecycle behavior per Lab 06.
23. Review the policy summary, save and verify it is enabled.

### Phase D: Positive and negative tests

24. Return to Lab 06 and submit the external request from the real HCRC test account.
25. Verify that the request is visible to the approver and can be approved.
26. Using a second external test identity from a **different authorized test organization**, attempt to request the same package.
27. Confirm the non-HCRC account is not eligible under this specific policy; capture the actual portal behavior.
28. Review the connected organization and policy settings for accidental `All connected organizations` or `All users` selections.
29. Disable the HCRC external policy temporarily and verify new requests are not accepted through that policy; restore it only if further lab tests need it.

**Evidence:** `E24-connected-organization.png`, `E25-external-catalog.png`, `E26-external-policy.png`, `E27-eligible-ineligible.png`.

**Troubleshoot:** Missing organization in picker: verify it was saved and enabled. External requests not visible: check catalog external setting, policy eligibility, actual partner domain, B2B and cross-tenant settings.

**Rollback:** Disable the external policy, remove external package assignments, then remove the connected organization only after verifying no other package depends on it.

**Evangelist message:** “Connected organizations narrow who can ask. Approval, Conditional Access and resource roles still determine whether access is granted and usable.”

---

## 🚨 Integrated incident-response capstone

### Incident NMHFS-IR-2026-073: Expired partner access and unauthorized research request

**Simulated discovery:** Priya observes an HCRC guest still present after the project ends, while a different external organization attempts to request the same research package. A clinical owner also discovers a package containing an overly privileged group role.

### Blue-team and architect runbook

1. Record the incident ticket, package/catalog IDs, external identity IDs, sponsor, assignment IDs and timestamps.
2. Preserve package policy configuration, approval decisions and Entra audit events.
3. Determine whether the external guest has an **active package assignment**, a **different independent assignment**, or only a remaining directory account.
4. Inspect connected organization eligibility and identify whether the request came from HCRC or another organization.
5. Review resource roles in the package and compare with the approved entitlement matrix.
6. Disable the overbroad lab external request policy if necessary; avoid affecting unrelated legitimate packages.
7. Remove an unjustified package assignment under authorized change control.
8. Inspect group/site membership and verify removal of package-delivered access.
9. Inspect guest lifecycle settings and determine whether account deletion is expected, delayed or blocked by another assignment.
10. Review ToU acceptance and Conditional Access results for the affected identity.
11. Correct the package resource role, then retest an approved HCRC request and an ineligible non-HCRC request.
12. Confirm Sara retains appropriate internal access while Ethan remains ineligible.
13. Publish a root-cause note covering misconfiguration, control gap, owner, remediation, residual risk and next review date.

### Capstone acceptance scorecard

| Control | Pass criteria | Evidence |
|---|---|---|
| Catalog boundary | Correct owner and resource scope | Catalog and resource screenshot |
| Internal policy | Sara eligible; Ethan ineligible | My Access tests |
| External eligibility | HCRC eligible; unrelated org ineligible | Connected org policy tests |
| Approval | Approved request provisioned; denied request not provisioned | Request history |
| Terms of Use | Accepted/declined outcome recorded | ToU and CA logs |
| Expiration | Assignment removed when instructed | Assignment history |
| Guest lifecycle | Actual guest state and other grants checked | Entra user and audit record |
| Incident response | No unintended loss of authorized access | Retest and owner sign-off |

---

## 📸 Evidence matrix and acceptance criteria

| Lab | Evidence IDs | Required proof | Status |
|---|---|---|---|
| 01 | E01–E03 | Entitlement design and approvals | ☐ Not run |
| 02 | E04–E07 | Catalog, owner delegation and resources | ☐ Not run |
| 03 | E08–E10 | Access package, roles and internal policy | ☐ Not run |
| 04 | E11–E15 | Approved/denied requests and removal | ☐ Not run |
| 05 | E16–E19 | ToU PDF, CA and acceptance | ☐ Not run |
| 06 | E20–E23 | Guest onboarding and lifecycle | ☐ Not run |
| 07 | E24–E27 | Connected organization and external policy | ☐ Not run |
| Capstone | C01–C06 | Incident triage, remediation and retest | ☐ Not run |

```yaml
lab_id: IG-07
change_ticket: NMHFS-LAB-IG-007
catalog: LAB-CAT-Clinical-Research
access_package: LAB-PKG-Clinical-Research
connected_organization: LAB-CO-HCRC-Research
business_owner: Julien Moreau (fictional)
tenant_id: REDACTED
request_test: NOT_EXECUTED
approval_test: NOT_EXECUTED
negative_test: NOT_EXECUTED
expiry_test: NOT_EXECUTED
guest_lifecycle_result: NOT_EXECUTED
rollback_result: NOT_EXECUTED
```

> [!TIP]
> For every test, capture **before state**, **action**, **after state**, **negative result**, **audit reference** and **rollback**. Remove real UPNs, request URLs, guest emails and tenant identifiers from public screenshots.

---

## 🎙️ Architect and evangelist questions

**Q1. What is the purpose of entitlement management?**  
**Model answer:** It governs access through policy-based packages, requests, approvals, assignments and expiration, reducing permanent ad hoc grants.

**Q2. Catalog versus access package?**  
**Model answer:** A catalog groups resources and delegates governance; an access package combines resource roles and request/assignment policies.

**Q3. Does catalog membership itself grant access?**  
**Model answer:** No. A resource must be delivered through a package assignment or another separately authorized path.

**Q4. Why separate internal and external policies?**  
**Model answer:** Eligibility, approval, expiration and guest lifecycle differ by identity population and business risk.

**Q5. What does a connected organization do?**  
**Model answer:** It identifies external organizations for entitlement request eligibility; it does not automatically establish cross-tenant trust or provision all users.

**Q6. Can a user from any organization request a partner package?**  
**Model answer:** Only if the package's external request policy and catalog settings permit it, and other identity access controls allow the journey.

**Q7. Why is an approver distinct from a requester?**  
**Model answer:** Independent approval provides accountable oversight and reduces self-authorization risk.

**Q8. What happens after an approval?**  
**Model answer:** Entitlement management processes the assignment and provisions the package's configured resource roles, subject to supported provisioning behavior.

**Q9. Does approval guarantee SharePoint access?**  
**Model answer:** No. Provisioning, underlying resource permissions, sign-in controls and ToU must also be satisfied.

**Q10. What is Terms of Use?**  
**Model answer:** A PDF-backed acceptance policy enforced through Conditional Access with acceptance and decline reporting.

**Q11. Is ToU acceptance equivalent to contractual consent?**  
**Model answer:** No. It documents an access-time acknowledgement; legal and contractual requirements need separate review.

**Q12. How do you prove an access package expired?**  
**Model answer:** Inspect assignment state, provisioning/removal history and the actual delivered resource memberships.

**Q13. Does removing the last package assignment always immediately delete a guest?**  
**Model answer:** No. External lifecycle configuration, timing and other assignments matter; inspect the actual account state.

**Q14. What is the greatest risk of adding a resource to an existing package?**  
**Model answer:** Existing assignees may receive the newly included resource role. Review downstream access impact before changing the package.

**Q15. Why avoid direct manual membership changes?**  
**Model answer:** They can bypass package lifecycle governance and create independent grants that persist after package removal.

**Q16. How do you enforce least privilege in a package?**  
**Model answer:** Include only necessary resource roles, narrow eligible requestors, require appropriate approval and set expiration.

**Q17. What is the role of access reviews?**  
**Model answer:** They help confirm continued business need and remove access that is no longer justified.

**Q18. What is the incident-response priority for stale external access?**  
**Model answer:** Identify all active grants, contain unauthorized access, preserve evidence, validate removal and avoid deleting accounts with unrelated legitimate dependencies.

**Q19. What is the difference between an external guest and a connected organization?**  
**Model answer:** The guest is an identity in the resource tenant; the connected organization defines an external eligibility grouping for package policies.

**Q20. What is the executive value of entitlement management?**  
**Model answer:** Faster governed onboarding, accountable approvals, less standing access, auditable policy acceptance and more reliable offboarding.

---

## 🧹 Cleanup and operational handover

1. Export the redacted entitlement matrix, package policy settings and request history.
2. Disable the external and internal lab request policies to prevent new assignments.
3. Remove test package assignments and confirm resource memberships are removed.
4. Review independent resource assignments before deleting any guest identity.
5. Disable the lab ToU Conditional Access policy and restore original test-tenant policy scope.
6. Delete the test ToU only after ensuring no other CA policy references it.
7. Delete `LAB-PKG-Clinical-Research` after its assignments and policies are resolved.
8. Remove catalog resources and delegated lab owners; delete `LAB-CAT-Clinical-Research` when empty.
9. Delete `LAB-CO-HCRC-Research` only after verifying no other package policy references it.
10. Remove lab groups, SharePoint site, synthetic files and internal test users.
11. Review audit logs for unexpected remaining access, privileged roles or guest identities.
12. Deliver an operational handover covering catalog ownership, approver backups, expiry, reviews, guest lifecycle, ToU versions and incident escalation.

### Suggested GitHub repository structure

```text
SC300-Entra-Entitlement-Management/
├── README.md
├── evidence/
│   ├── lab-01/
│   ├── lab-02/
│   ├── lab-03/
│   ├── lab-04/
│   ├── lab-05/
│   ├── lab-06/
│   ├── lab-07/
│   └── capstone/
├── diagrams/
├── templates/
│   ├── entitlement-matrix.md
│   ├── request-approval-register.md
│   ├── external-lifecycle-checklist.md
│   └── tou-version-register.md
└── lessons-learned.md
```

---

## 🔗 Official Microsoft references

1. **[R01]** [SC-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)
2. **[R02]** [Entitlement management overview](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview)
3. **[R03]** [External access entitlement architecture](https://learn.microsoft.com/en-us/entra/architecture/6-secure-access-entitlement-managment)
4. **[R04]** [Common entitlement management scenarios](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-scenarios)
5. **[R05]** [Create and manage catalogs](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-catalog-create)
6. **[R06]** [Add resources to catalogs](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-catalog-create#add-resources-to-a-catalog)
7. **[R07]** [Create access packages](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-create)
8. **[R08]** [Entitlement management introductory tutorial](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-first)
9. **[R09]** [External user onboarding tutorial](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-onboard-external-user)
10. **[R10]** [Configure access package request policies](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-request-policy)
11. **[R11]** [Manage access package requests](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-requests)
12. **[R12]** [Request access to an access package](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-request-access)
13. **[R13]** [Approve or deny requests](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-request-approve)
14. **[R14]** [Manage access package assignments](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-assignments)
15. **[R15]** [Connected organizations](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-organization)
16. **[R16]** [External user lifecycle](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-external-users)
17. **[R17]** [Terms of Use with Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/terms-of-use)
18. **[R18]** [Require ToU at sign-in](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-require-terms-of-use)
19. **[R19]** [Govern applications integrated with Entra](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-applications-deploy)
20. **[R20]** [External Conditional Access architecture](https://learn.microsoft.com/en-us/entra/architecture/7-secure-access-conditional-access)
21. **[R21]** [Entitlement management and Global Secure Access](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-global-secure-access-restrict-employee-access)
22. **[R22]** [Entra audit logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs)
23. **[R23]** [Microsoft Entra identity governance](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-overview)
24. **[R24]** [Access reviews overview](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview)
25. **[R25]** [Microsoft Graph entitlement management API](https://learn.microsoft.com/en-us/graph/api/resources/entitlementmanagement-overview)
26. **[R26]** [Microsoft Entra Conditional Access planning](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access)

---

## ✅ Portfolio completion statement

**Coverage:** All **seven** requested technical areas under **Plan and automate identity governance (20–25%)**, aligned to the **October 28, 2026** SC-300 reference outline.  
**Level:** SC-300 implementation, SC-100 architect decision-making and Security Evangelist interpretation.  
**Status:** **Lab manual prepared.** Live tenant actions, external partner redemption, policy outcomes, screenshots and audit evidence are pending actual execution.

> *The objective of identity governance is not simply to grant access quickly. It is to prove why access was justified, who approved it, what was granted, and when it was removed.*
