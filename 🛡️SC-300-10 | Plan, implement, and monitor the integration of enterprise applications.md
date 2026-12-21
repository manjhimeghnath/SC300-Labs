# 🛡️ SC-300 | Enterprise Application Identity Integration and Governance

> **Microsoft Security Architect • Identity & Access Administrator • Security Evangelist Portfolio**  
> **Exam skill baseline:** SC-300 skills measured **October 28, 2026**  
> **Skill domain:** **Plan and implement workload identities (20–25%)**  
> **Focus:** Plan, implement, and monitor the integration of enterprise applications  
> **Delivery:** Seven enterprise-grade, executable hands-on labs + integrated incident capstone

![SC-300](https://img.shields.io/badge/SC--300-Identity%20%26%20Access-0078D4) ![SC-100](https://img.shields.io/badge/SC--100-Architect%20Perspective-512BD4) ![Microsoft Entra](https://img.shields.io/badge/Platform-Microsoft%20Entra-107C10) ![Portfolio](https://img.shields.io/badge/Status-Lab%20Manual-orange)

> [!IMPORTANT]
> This guide is a **practice manual, not a record of executed results**. Names, domains, systems, business incidents and people below are fictional. Portal labels and required entitlements can change; check the linked Microsoft Learn procedures before production changes. Perform all exercises in an **isolated nonproduction tenant** and use licensed test systems. The October 28, 2026 exam outline is the curriculum reference, not a guarantee that every product capability is in the exam.

## 📑 Table of Contents

1. [Mission and learning outcomes](#-mission-and-learning-outcomes)
2. [Enterprise business scenario](#-enterprise-business-scenario)
3. [Architecture, trust boundaries and operational process](#-architecture-trust-boundaries-and-operational-process)
4. [Prerequisites and deployment standards](#-prerequisites-and-deployment-standards)
5. [Lab 01: Enterprise application settings](#-lab-01--plan-and-implement-enterprise-application-settings)
6. [Lab 02: Delegated enterprise application administration](#-lab-02--assign-least-privilege-roles-to-application-administrators)
7. [Lab 03: Application Proxy for legacy private applications](#-lab-03--integrate-on-premises-applications-with-application-proxy)
8. [Lab 04: SaaS application integration](#-lab-04--design-and-implement-saas-federation)
9. [Lab 05: Application assignment and app roles](#-lab-05--assign-classify-and-govern-users-groups-and-app-roles)
10. [Lab 06: User and admin consent governance](#-lab-06--configure-user-and-admin-consent)
11. [Lab 07: My Apps collections](#-lab-07--create-and-manage-application-collections)
12. [Integrated architectural incident capstone](#-integrated-architectural-incident-capstone)
13. [Evidence matrix and acceptance criteria](#-evidence-matrix-and-acceptance-criteria)
14. [Architect and evangelist interview questions](#-architect-and-evangelist-interview-questions)
15. [Cleanup and operational handover](#-cleanup-and-operational-handover)
16. [Official Microsoft references](#-official-microsoft-references)

---

## 🎯 Mission and learning outcomes

**Mission:** Modernize a fragmented multinational application estate using Microsoft Entra ID as the common identity control plane. Replace ungoverned application access with explicit onboarding, least privilege, modern federation, approval workflows, monitoring and reversible change processes.

On completion, the learner should demonstrate how to:

- Distinguish **tenant-wide governance** from **per-service-principal settings**.
- Delegate application operations using **service principal ownership**, **Microsoft Entra built-in roles**, **custom-scoped roles** and, where licensed, **Privileged Identity Management (PIM)**.
- Publish an internal web application through **Microsoft Entra Application Proxy** without exposing inbound firewall ports.
- Onboard a gallery SaaS app, configure **SAML 2.0**, map claims and verify the actual service-provider response.
- Manage **app role assignments** separately from directory administration roles; reconcile user, group and SaaS-side authorization.
- Control OAuth delegated and application permissions using reviewable **admin consent** procedures.
- Provide an organized **My Apps** experience while proving that a collection is **not an access-control boundary**.
- Collect audit evidence, prove denial conditions, investigate a consent-related incident and articulate commercial/business outcomes.

### SC-300 exam objective mapping

| ID | Requested measured skill | Hands-on deliverable |
|---|---|---|
| EA-01 | Plan and implement tenant- and app-level settings | Managed service principal baseline and policy register |
| EA-02 | Assign appropriate administrative roles | App-scoped delegated owner/admin access |
| EA-03 | Integrate on-premises apps using Application Proxy | Securely published internal clinical portal |
| EA-04 | Integrate SaaS apps | Test SAML SaaS integration with sign-in observation |
| EA-05 | Manage user, group and app role assignments | Finance/clinical access model and tests |
| EA-06 | Configure user consent and admin consent | Governed consent queue and audit trail |
| EA-07 | Create and manage application collections | Persona-specific access launchpad |

---

## 🏢 Enterprise business scenario

### Fictional company: Northstar Meridian Health & Financial Services (NMHFS)

| Business dimension | Fictional details |
|---|---|
| Headquarters | Bengaluru, India |
| Regional hubs | Paris, France; London, United Kingdom |
| Employees | 8,400 across clinical, insurance, actuarial and IT operations |
| Identity platform | Microsoft Entra ID; hybrid Active Directory for selected employees |
| Device estate | Microsoft Intune-managed Windows devices and limited BYOD users |
| Applications | Clinical Records Portal (private IIS), MeridianClaims SaaS (fictional vendor), finance analytics app; Microsoft 365 |
| Security stack | Entra ID, Conditional Access, Intune, Microsoft Defender for Cloud Apps (if licensed), Azure Monitor/Log Analytics; Microsoft Sentinel (optional) |
| Management concerns | Shared app admin accounts, broad group grants, legacy VPN, weak app consent governance, app-sprawl, no owner accountability |

**Fictional stakeholders:**

| Person | Role | Responsibility |
|---|---|---|
| **Asha Rao** | Group CISO | Approves identity risk appetite and exception policy |
| **Meghna Iyer** | Identity Architect | Designs authorization boundaries and technical acceptance |
| **Julien Moreau** | France Application Owner | Owns clinical application functional sign-off |
| **Oliver Hughes** | SaaS Integration Engineer | Integrates claims SaaS and SAML metadata |
| **Priya Nair** | SOC Lead | Reviews consent anomalies and sign-in evidence |
| **Diego Fernandes** | Service Desk Lead | Performs delegated support actions |
| **Sara Bennett** | Clinical Business User | Positive-access test principal |
| **Ethan Clarke** | Insurance Analyst | Intentionally unauthorized test principal |

### Business problems, risks, target treatments

| Problem | Security/business risk | Architecture response | Acceptance measure |
|---|---|---|---|
| SaaS onboarded without owners | Privilege sprawl and no support accountability | Named application owner and support metadata | Every test app has a responsible owner |
| Everyone receives an application tile | Accidental disclosure and broad access expectations | Require assignment; group-based access | Unassigned tester cannot get application access |
| Legacy portal exposed through VPN | Large remote-network trust boundary | Entra preauthentication and Application Proxy | No new inbound firewall ports |
| Multiple application-local passwords | Weak offboarding and inconsistent MFA | SAML SSO and Conditional Access | Federated sign-in and clear SAML claims |
| Help desk has tenant-wide rights | Privilege escalation blast radius | Scoped app role + documented tasks | Cannot administer unrelated test app |
| Consent granted informally | Excessive OAuth data access | Restricted user consent and admin workflow | Approval and rejection traceable |
| Users cannot find approved apps | Support calls and shadow IT | Curated My Apps collections | Tile visible only as assigned/entitled |

> [!NOTE]
> Business counts, job titles and app names are **scenario assumptions**. Replace `contoso.onmicrosoft.com`, object IDs, URLs and tenant fields with values from your own isolated test environment. Do **not** use the fictional NMHFS domains as verified DNS domains.

---

## 🏗️ Architecture, trust boundaries and operational process

### Architecture diagram

```mermaid
flowchart LR
    U[Employees and approved guests] --> MA[My Apps portal]
    U --> CA[Microsoft Entra sign-in and Conditional Access]
    MA --> CA
    CA --> SP1[Claims SaaS service principal]
    CA --> SP2[Clinical portal enterprise app]
    SP1 --> SAML[SAML 2.0 federation]
    SAML --> V[Vendor-managed SaaS tenant]
    SP2 --> PX[Microsoft Entra Application Proxy cloud service]
    PX --> C[Outbound private network connectors]
    C --> IIS[Private clinical IIS portal]
    EG[Groups and app role assignments] --> SP1
    EG --> SP2
    GOV[Application owners + consent governance] --> SP1
    GOV --> SP2
    CA --> LOG[Entra sign-in and audit logs]
    LOG --> SOC[SOC / Sentinel optional]
```

### Enterprise application onboarding and incident-response process

```mermaid
flowchart TD
    A[Business sponsor request] --> B[Security/data classification]
    B --> C{App integration type?}
    C -->|Private web| D[Proxy connector and preauthentication]
    C -->|SaaS| E[SAML/OIDC federation design]
    D --> F[Service principal, owner, and assignment]
    E --> F
    F --> G[Consent and Conditional Access review]
    G --> H[Positive + negative tests]
    H --> I{Ready for approval?}
    I -->|No| J[Remediate and retest]
    J --> H
    I -->|Yes| K[Publish My Apps collection]
    K --> L[Monitor access, audit and consent]
    L --> M{New security finding?}
    M -->|Yes| N[Revoke access/consent and investigate]
    N --> G
    M -->|No| L
```

### Critical design rules

1. **Enterprise application = service principal** representing an app in the tenant; **app registration** is the application definition. Operations on one do not automatically change the other.
2. **Directory administrator roles** authorize management operations; **app roles** are authorization values the target application can consume. Do not conflate them.
3. **Group assignment grants a direct group membership path only**; nested group membership does not cascade for enterprise app assignment.
4. **My Apps visibility does not grant authorization.** Entitlement must be enforced by the enterprise app and ideally the target application.
5. **Preauthentication is not same as legacy application's backend authorization.** Validate identity translation, headers, Kerberos constrained delegation or SAML at the backend only where configured.
6. **Consent is distinct from assignment.** An app may require both an authorized principal and permission grants for an OAuth-dependent workflow.
7. Conditional Access and monitoring should be piloted on a small scope with emergency access thoughtfully excluded per enterprise policy.

---

## 🧰 Prerequisites and deployment standards

### Lab components and licenses

| Component | Purpose | Requirement |
|---|---|---|
| Microsoft Entra tenant | Isolated identity control plane | Test tenant with verified access |
| Microsoft Entra ID P1/P2 | Group-based enterprise assignment and Application Proxy | Suitable licensing assigned |
| Two identity-admin test accounts | Admin/role separation | Test identities, never production emergency admin |
| Four other test identities | Clinical, claims, help-desk and denied user | Isolated demonstration users |
| Windows Server IIS web host | Internal HTTP(S) portal | Accessible privately to connector host |
| Two supported connector hosts (recommended) | Proxy HA demonstration | Outbound access to required Microsoft endpoints |
| Test SaaS application | SAML metadata and actual app-side trust | Microsoft Entra SAML Toolkit plus compatible SP/test vendor |
| Test groups | Access segmentation | `LAB-Clinical-Portal-Users`, `LAB-Claims-Analysts`, `LAB-App-Operators` |
| Log access | Sign-in/audit review | Entra sign-in and audit logs; optional Log Analytics/Sentinel |
| Browser + PowerShell | Diagnostics | Supported browser, PowerShell 7, Microsoft Graph module (optional) |

### Environment creation, one-time preparation

1. Open **https://entra.microsoft.com** and sign in to the **lab tenant**.
2. Use the directory switcher to verify **Directory (tenant) ID**, **Primary domain**, and **tenant name**. Save the tenant ID to a private lab record.
3. Under **Entra ID > Users > All users > New user > Create new user**, create fictional test accounts corresponding to Sara, Ethan, Diego and a dedicated operational administrator. Use identities under your tenant's *actual* verified domain.
4. Populate the display names and job titles; use unique strong credentials and lab-approved MFA.
5. Navigate **Entra ID > Groups > All groups > New group**; select **Security** and create the three `LAB-` groups from the table above.
6. Add Sara to `LAB-Clinical-Portal-Users`, Ethan to `LAB-Claims-Analysts`, and Diego to `LAB-App-Operators`. Confirm each membership within the group's **Members** pane.
7. Keep a **second test account outside each entitlement group** for negative testing.
8. Define a naming scheme: `LAB-APP-*`, `LAB-COL-*`, `LAB-CA-*`. Preserve the change ticket ID in each app's notes where available.
9. Save **before-change** screenshots of **Enterprise applications**, **Consent and permissions**, **Roles and administrators**, and **Groups**.
10. Confirm role requirements and licensing in Microsoft Learn sources [R02], [R04], [R06], [R09], [R12] before proceeding.

### Optional Microsoft Graph read-only verification

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser  # Run once if approved
Import-Module Microsoft.Graph.Applications
Import-Module Microsoft.Graph.Groups
Connect-MgGraph -Scopes 'Application.Read.All','Directory.Read.All','Group.Read.All'
Get-MgContext | Select-Object TenantId,Scopes
Get-MgServicePrincipal -All | Select-Object DisplayName,Id,AppId | Sort-Object DisplayName
```

**Expected result:** Correct lab tenant, relevant scopes and visible applications. Save a redacted output; do not publish user secrets or access tokens.

---

## 🔬 Lab 01 | Plan and implement enterprise application settings

**Objective:** Establish an application-level configuration baseline and separate it from tenant-wide defaults.

**Scenario:** Finance administrators manually published a claims app without an assigned owner, inadvertently leaving independent users able to attempt access. Asha requires an application onboarding standard and restricted assignment.

**Prerequisites:** Completed base tenant setup; Cloud Application Administrator, Application Administrator or service-principal owner for property edits; an existing `LAB-APP-Claims-Training` enterprise app (create in steps below).

**Architectural decision:** Default assignment required for sensitive business apps; record explicit exceptions. Do not assume `Visible to users = No` blocks direct authentication. [R02][R03]

### Phase A: Register a safe demonstration enterprise application

1. Select **Entra ID > Enterprise apps > All applications**.
2. Select **New application**.
3. Choose **Create your own application**.
4. Enter `LAB-APP-Claims-Training`.
5. Choose **Integrate any other application you don't find in the gallery (Non-gallery)**, if offered by your tenant/UI; select **Create**.
6. Confirm the **Overview** page contains an **Object ID** for the service principal; store its value in the lab register.
7. Open **Properties** and capture the initial values for sign-in enabled, assignment required and visibility.

### Phase B: Set application properties

8. In **Properties**, keep **Enabled for users to sign-in? = Yes** during testing.
9. Change **Assignment required? = Yes**.
10. Set **Visible to users? = Yes** so entitled testers can find the application.
11. Add a support URL and owner contact if this property is available, using **existing authorized test URLs only**.
12. Select **Save**, refresh the pane, and confirm the values persisted.
13. Open **Owners > Add owners**, choose fictional app owner Julien's *lab identity*, and select **Select**.
14. In **Users and groups**, verify no accidental `All Users` assignment exists; remove unauthorized lab principals if present.
15. In **Sign-in logs**, filter by application; record whether initial activity exists.

### Phase C: Record tenant-level controls

16. Navigate **Entra ID > Enterprise apps > Consent and permissions > User consent settings**.
17. Record whether the tenant restricts user consent, and the policy selected. **Do not change this shared setting yet**; Lab 06 owns this change.
18. Navigate **Entra ID > Enterprise apps > Consent and permissions > Admin consent settings**; record the workflow state.
19. Open **Entra ID > Enterprise apps > All applications**, filter by app status/creation where available and compare the configured app baseline against another demo app.
20. Record a governance decision: tenant-wide consent is managed centrally, while assignment and owners are set per app.

### Phase D: Validation

- **Positive:** App owner is listed; property values persist after refresh.
- **Negative:** Unassigned user **must not obtain access** when the app has a valid SSO implementation, proper assignment enforcement and a successful login route. **A My Apps tile alone is not proof of authorization.** Since this lab's empty non-gallery app is not yet a real service provider, document backend access as **not tested**, not a fabricated success.
- **Evidence:** `E01-app-properties.png`, `E02-app-owner.png`, `E03-tenant-consent-baseline.png`.

**Troubleshoot:** If app creation is unavailable, check role and app-creation tenant policy. If assignment choice is absent, check enterprise app type and selected service principal.

**Rollback:** Restore captured initial settings, remove test owner if no longer needed and delete only identifiable lab-owned resources after all dependent labs finish.

**Evangelist message:** “Governance is chosen centrally; business access is implemented at each application boundary.”

---

## 🔬 Lab 02 | Assign least-privilege roles to application administrators

**Objective:** Delegate just the tasks needed to operate enterprise applications, avoiding permanent tenant-wide administrative access.

**Scenario:** Diego needs to add and remove claims analysts but must not modify other applications, tenant consent settings or Conditional Access policies.

**Prerequisites:** `LAB-APP-Claims-Training`, privileged test admin for role creation, suitable licensing for custom roles, Diego lab account and a second uninvolved lab app.

### Phase A: Map tasks to roles

1. Create an access matrix: **app assignment operator**, **app SSO engineer**, **consent approver**, **tenant policy owner**.
2. For a **single application**, evaluate a **service principal owner** first; note it may grant more app-management capability than assignment-only tasks.
3. Compare **Cloud Application Administrator**, **Application Administrator**, and a **custom role** before granting any privileges. See [R04]–[R06].
4. Choose custom permission `microsoft.directory/servicePrincipals/appRoleAssignedTo/update` for Diego's assignment-management task, scoped to one enterprise app where supported.
5. Keep high-privilege role activation gated through **PIM** when entitlement and licensing support it.

### Phase B: Create a custom role for assignment management

6. Sign in as a lab identity with **Privileged Role Administrator**.
7. Open **Entra ID > Roles & admins > Roles & admins**.
8. Select **New custom role**.
9. Role name: `LAB-Role-Claims-AppAssignmentOperator`.
10. Description: `Manage user/group app assignments for the approved claims service principal only`.
11. Select **Next > Permissions**.
12. Search for `microsoft.directory/servicePrincipals/appRoleAssignedTo/update` and select the permission.
13. Review the permission carefully; do **not** add broad app-write or tenant-wide permission sets.
14. Select **Review + create > Create**.

### Phase C: Scope the role to the application

15. Open **Entra ID > Enterprise apps > All applications > LAB-APP-Claims-Training**.
16. Select **Roles and administrators** (if the service principal role-assignment experience is available).
17. Find `LAB-Role-Claims-AppAssignmentOperator` and select **Add assignments**.
18. Select Diego's lab account and complete the app-scoped assignment.
19. If the portal exposes only tenant scope for this operation, **stop rather than assigning it tenant-wide**; follow Microsoft [R05] to create an application-scoped role assignment using a supported admin/API path and approved change control.
20. Verify the assignment's **scope** displays the intended service principal, not `/` (tenant).
21. Record `roleDefinitionId`, scope, principal and business justification.

### Phase D: Prove privilege boundaries

22. Sign out and open a private browser with Diego's account.
23. Navigate to **LAB-APP-Claims-Training > Users and groups** and attempt to add Sara, then remove the *temporary lab assignment*.
24. Navigate to the unrelated lab application and attempt the same modification. Expect **access denied** or the control to be unavailable.
25. Attempt to open tenant-wide **User consent settings**. Expect that Diego cannot change the setting based solely on this custom role.
26. Review **Entra ID > Audit logs** for role assignments and user/group assignment adjustments.

**Success:** Two permitted app assignment tasks succeed; unrelated app management and consent policy modification do not.

**Evidence:** `E04-custom-role.png`, `E05-scoped-role.png`, `E06-positive-negative-role-test.png`.

**Troubleshoot:** If assignment fails, compare tenant scope with app scope, effective role activation, licensing and whether the current account holds the custom role. Read custom-role permissions in [R05].

**Rollback:** Remove Diego's scoped assignment, delete the custom role after locating all assignments and ensure no operational account retains broader test roles.

**Architect interpretation:** Ownership is convenient but not always least privilege; **scope and permission type** are independent decisions.

---

## 🔬 Lab 03 | Integrate on-premises applications with Application Proxy

**Objective:** Publish a private IIS healthcare portal with Entra preauthentication and controlled identity access, without opening inbound internet ports to the private app.

**Scenario:** Sara needs approved remote access to a clinical portal hosted inside Bengaluru. The VPN provided broad network reachability and lacked per-app sign-in telemetry.

**Prerequisites:** Entra ID P1/P2, supported Windows Server connector host with network connectivity to backend IIS, outbound connector access, an accessible HTTP(S) private URL, admin rights for installation, approved test users. Follow Microsoft connector specifications [R08][R09].

> [!WARNING]
> Do not publish real patient data. Use a static demo portal and test identities. For production, deploy multiple private network connectors in a dedicated connector group, confirm TLS and DNS dependencies, and validate backend authentication separately. Application Proxy preauthentication does not itself rebuild a legacy app's authorization layer.

### Phase A: Prepare the internal web application

1. On an isolated Windows Server lab host, use Server Manager to **Add roles and features**.
2. Choose **Web Server (IIS)** and install the selected role and management tools.
3. Browse to `C:\inetpub\wwwroot` and back up the default test content if necessary.
4. Create a simple `index.html` saying `NMHFS Clinical Portal - Lab Only` with **no real records**.
5. From the IIS server, test `http://localhost/`; capture the result.
6. From the connector server, open the chosen internal web URL, for example `http://clinical-portal.internal/`, *only if your private lab DNS resolves it*.
7. Confirm DNS lookup, HTTP response and Windows Firewall policies allow the connector-to-app path; do **not** expose the server publicly.

### Phase B: Install Microsoft Entra private network connector

8. Sign in to **https://entra.microsoft.com** with an application administrator or the documented connector management role.
9. Navigate to **Global Secure Access > Connect > Connectors** or the current **Application Proxy > Connectors** path documented in [R08].
10. Select **Download connector service** and download the connector installer onto the dedicated Windows Server.
11. Inspect the publisher and install using approved local administrative privileges.
12. During setup, sign in with the authorized tenant admin to register the connector to the correct tenant.
13. Return to **Connectors** and verify the host becomes **Active**.
14. Create/select a connector group for `LAB-Clinical-Proxy` if required by the portal, and add the registered connector.
15. Repeat with a second server to demonstrate connector resilience if test infrastructure is available.
16. Validate outbound connectivity and connector health against [R08] before publishing.

### Phase C: Publish the private portal

17. Select **Entra ID > Enterprise apps > New application**.
18. Choose **Add an on-premises application** (Application Proxy publishing).
19. Name: `LAB-APP-Clinical-PrivatePortal`.
20. **Internal URL:** use the tested private IIS URL from Step 6.
21. **External URL:** accept the service-generated lab endpoint unless a custom verified DNS name and certificate are deliberately configured.
22. **Pre Authentication:** select **Microsoft Entra ID**.
23. Select the `LAB-Clinical-Proxy` connector group.
24. Keep default translation/cookie features unless the application requires verified additional behavior.
25. Select **Add** and allow the application object to be created.
26. Open the resulting **Enterprise application > Properties**, set **Assignment required? = Yes**, and save.
27. In **Users and groups > Add user/group**, select `LAB-Clinical-Portal-Users`, then **Assign**.

### Phase D: Explicit delegated permission consent

28. Open the published app's **Permissions** page and examine the delegated `User.Read` permission grant.
29. For **new Application Proxy enterprise apps created after June 30, 2026**, explicitly grant admin consent for `User.Read` according to Microsoft's current application proxy guide [R08].
30. Use the tenant's authorized consenting administrator; review the permission before granting and record the audit evidence.
31. Confirm the permission status shows successfully consented, then return to application **Overview**.

### Phase E: Conditional Access and acceptance tests

32. In **Entra ID > Protection > Conditional Access > Policies**, create a narrowly scoped `LAB-CA-Clinical-Portal-MFA` policy if licensing and test MFA readiness are in place.
33. Target only `LAB-APP-Clinical-PrivatePortal` and the approved pilot user group; exclude lab emergency access per policy.
34. Set **Grant > Require multifactor authentication**, then start **Report-only**.
35. Sign in as Sara, visit the **external application URL**, and run the identity and app sign-in tests.
36. Review sign-in logs and report-only results, then enable policy only after expected evaluation and approved change review.
37. Sign in as Ethan (not assigned to Clinical Portal) and attempt the same external URL; expect preauthentication/assignment denial, not access to the IIS page.
38. Disconnect the on-prem web endpoint temporarily in a lab-only maintenance test; observe connector/backend failure events without opening inbound ports. Restore service.
39. Compare internal and external URL performance; capture connector logs and Entra sign-in correlation IDs.

**Evidence:** `E07-internal-web.png`, `E08-connector-active.png`, `E09-proxy-configuration.png`, `E10-explicit-consent.png`, `E11-approved-denied-tests.png`.

**Troubleshooting matrix:**

| Symptom | Verify | Corrective action |
|---|---|---|
| Connector unhealthy | Service state, outbound DNS/ports/TLS | Follow connector connectivity guidance; restore outbound route |
| Backend 502/timeout | Connector-to-IIS networking | Correct private DNS, local firewall or web app service |
| App not in My Apps | Assignment/visible flag | Set proper properties and direct group membership |
| Preauth succeeds, app redirects incorrectly | App host headers and redirect URLs | Evaluate internal/external URL translation and app dependencies |
| Unexpected consent error | New Application Proxy permission grant | Verify explicit `User.Read` admin consent |
| App works but users can view each other's records | Internal app authorization | Repair backend RBAC; do not treat proxy as record-level authorization |

**Rollback:** Disable the enterprise application's sign-in route, remove users/CA pilot assignments, then unpublish **lab** application and decommission connector only after confirming it serves no other app.

**Evangelist explanation:** “The architecture changes the trust unit from an entire VPN-connected network to a specific identity-governed application.”

---

## 🔬 Lab 04 | Design and implement SaaS federation

**Objective:** Plan and configure an enterprise SaaS using Microsoft Entra gallery integration and SAML single sign-on, with an accurate trust validation boundary.

**Scenario:** MeridianClaims SaaS required separate passwords, lacked centralized access reports and carried sensitive insurance data. NMHFS selects SAML federation and managed access.

**Lab implementation choice:** Use **Microsoft Entra SAML Toolkit** gallery sample to practice Entra-side configuration, and connect it to a **compatible actual SP test environment** to complete bidirectional federation. Without a real SP, steps that depend on vendor metadata or an ACS URL remain *not executable* and must be recorded as such, rather than fabricated.

### Phase A: SaaS discovery and contract controls

1. Create a SaaS onboarding sheet listing vendor name, data sensitivity, supported SAML/OIDC protocols, tenant region, owner, offboarding procedure and DPA review.
2. Ask the SaaS test vendor for **Entity ID**, **Assertion Consumer Service (ACS) URL**, optional Sign-on URL, accepted NameID format and signing certificate requirements.
3. Confirm whether the app supports **SCIM provisioning**, app-local roles, signed requests, encrypted assertions and certificate rollover.
4. Record who owns sign-in failures (identity team versus SaaS provider).
5. Do not substitute generic internet-domain examples for a real vendor ACS endpoint.

### Phase B: Add gallery application

6. Sign in to the Entra admin center as **Cloud Application Administrator** to add/configure enterprise apps.
7. Navigate to **Entra ID > Enterprise apps > New application**.
8. Search for **Microsoft Entra SAML Toolkit** as the training gallery application and select it.
9. Enter name `LAB-APP-Claims-SAML-Toolkit` and choose **Create**.
10. Go to **Properties** and select **Assignment required? = Yes**, **Visible to users? = Yes**, then **Save**.
11. Add the lab SaaS owner under **Owners**.
12. Navigate to **Single sign-on > SAML**.

### Phase C: Establish federated trust

13. In **Basic SAML Configuration > Edit**, enter the **real test SP's Entity ID** into **Identifier (Entity ID)**.
14. Enter the **real test SP's ACS endpoint** in **Reply URL**; supply Sign-on URL only if vendor instructs.
15. Save changes and address any validation warnings using the SaaS test provider's documentation.
16. Under **Attributes & Claims > Edit**, inspect the NameID claim.
17. Match NameID source (for example, `user.userprincipalname` or another documented value) to the **test SP's account-matching rule**; avoid assumptions that every vendor accepts email or UPN.
18. Set only additional attributes/claims required by the vendor; avoid injecting sensitive HR/clinical attributes unnecessarily.
19. Under **SAML Signing Certificate**, download **Federation Metadata XML** or the certificate as the vendor requires.
20. Locate the **Login URL** and **Microsoft Entra Identifier** from the Entra SAML configuration pane.
21. In the *actual vendor test admin UI*, upload/import Entra IdP metadata, configure SSO and map NameID to the test user.
22. Save the SaaS-side configuration and record the metadata/certificate validity and rotation runbook.
23. If there is no compatible SP test UI, **stop here for live federation**, mark steps 21–28 as *blocked*, and preserve the Entra configuration evidence only.

### Phase D: Assign identities and conduct federation test

24. In the enterprise app > **Users and groups > Add user/group**, assign Sara (or the actual vendor test-account identity) directly while troubleshooting.
25. Open **Single sign-on > Test this application** or sign in from **My Apps**.
26. Authenticate with the assigned lab principal and observe the actual SP redirect, certificate validation and application session.
27. Check **Entra ID > Monitoring & health > Sign-in logs**, filter by this application's name, inspect result and request/correlation IDs.
28. Sign in as Ethan when Ethan is unassigned; verify expected denial. Then attempt a known mismatched NameID using a *test principal* to confirm the SaaS does not silently map to another account.
29. Capture IdP and SP trace evidence with sensitive token values redacted. Never upload live SAML assertions to public services.

**Acceptance:** Valid federated test session at the actual SP, correct mapped user, denied unauthorized principal and a vendor-approved certificate lifecycle plan.

**Evidence:** `E12-saas-acquisition.png`, `E13-saml-config.png`, `E14-claims-redacted.png`, `E15-federation-pass-fail.png`.

**Troubleshoot:** Incorrect Reply URL/Entity ID, clock skew, NameID mismatch, untrusted certificate, wrong tenant or an unassigned user. For a working Entra sign-in but rejected SP session, inspect vendor-side SAML parsing and account mapping.

**Rollback:** Revert the SaaS test tenant to its prior authentication setting using the vendor change plan; disable or delete only the training enterprise app once dependencies are removed.

**Architect interpretation:** Federated login means *two systems must accept the same trust contract*. A configured SAML pane is not proof of production-grade SSO.

---

## 🔬 Lab 05 | Assign, classify and govern users, groups and app roles

**Objective:** Implement role-aligned application authorization and prove that enterprise app roles, group assignment and native SaaS permissions are separate layers.

**Scenario:** Clinical users should not access claims assessment functions; insurance analysts should never receive clinical access solely because they belong to the same business unit.

### Phase A: Authorize by business function

1. Create an access matrix with rows for Sara (Clinician), Ethan (Analyst), Diego (App Support), and an unassigned identity.
2. Columns: Clinical Portal, Claims SaaS, Claims Role, CAN grant access?, Benefit owner, Approver and expiry date.
3. Classify each app: `Restricted-Health`, `Confidential-Finance`, or `Internal`; these are **NMHFS policy labels**, not native Entra sensitivity labels.
4. Confirm group membership directly in `LAB-Clinical-Portal-Users` and `LAB-Claims-Analysts`.
5. Create `LAB-APP-Role-Reviewers` only if a test app exposes and implements a **Reviewer** / **Reader** application role.

### Phase B: Assign principals and app roles

6. Navigate to **Entra ID > Enterprise apps > All applications > LAB-APP-Claims-SAML-Toolkit**.
7. Open **Users and groups > Add user/group**.
8. Select `LAB-Claims-Analysts`; select the documented default role (if only **Default Access** is offered, record that state).
9. Select **Assign**; ensure the test group is in the **Users and groups** list.
10. Repeat for `LAB-APP-Clinical-PrivatePortal`, assigning only `LAB-Clinical-Portal-Users`.
11. Verify `Assignment required? = Yes` for both sensitive apps.
12. When app roles are **actually declared by the underlying application definition**, select the intended **role** in the assignment dialog before assigning users/groups.
13. Explain in the access matrix which roles are Entra app roles and which are **separately configured in the SaaS application's own RBAC**.
14. Perform test sign-in and verify the target application **consumes the role claim** and enforces the corresponding authorization. If it does not, record that limitation.

### Phase C: Advanced role-declaration exercise (controlled development tenant)

15. For a **lab-owned custom app registration**, open **Entra ID > App registrations > Owned applications / All applications > your test app**.
16. Select **App roles > Create app role** where this UI is offered.
17. Set display name `Claims Reader`, value `Claims.Reader`, allowed member types **Users/Groups**, description `Read claims metadata in lab`, enabled **Yes**.
18. Create another role `Claims Reviewer` with value `Claims.Reviewer`, restricted to test reviewers.
19. Save; in the app's corresponding **Enterprise application > Users and groups**, assign the lab test group to the appropriate role.
20. Inspect the app's **sign-in/token flow** using a trusted local debugging environment. Capture only redacted claims and verify the application checks the `roles` claim.
21. If the custom app has no working token-processing code, **record role definition/assignment as complete but enforcement as NOT tested**. Never claim Entra assignment alone enforces SaaS-specific workflows.

### Phase D: Negative security tests

22. Add a test `LAB-Nested-Group` as a member of another group that is assigned to the app, but do not directly assign the nested group itself.
23. Attempt to use the app as a principal whose membership exists **only via that nested group**; do **not** expect nested assignments to cascade.
24. Attempt clinical portal sign-in as Ethan and claims access as an otherwise unassigned user; record expected denials.
25. Remove one authorized test member and repeat sign-in after normal session refresh/revalidation; verify both Entra and SaaS provisioning/authorization state as applicable.
26. Inspect **Audit logs** for app-role assignment changes and save the principal/application/role tuple.

**Expected:** Directly entitled members receive only intended app access; unauthorized/nested-only members fail; implemented app roles are reflected in app-side authorization.

**Evidence:** `E16-matrix.md`, `E17-group-app-assignment.png`, `E18-role-definition.png`, `E19-negative-access.png`.

**Troubleshoot:** If group assignment is missing, verify P1/P2, group type and administrative role. If a role appears but access is wrong, validate the app registration's role definition and backend claim-handling logic.

**Rollback:** Remove all training principal assignments and test roles, preserving only the required resources for the next collection lab.

**Evangelist message:** “The user’s job determines entitlement, and the application enforces the permitted operation.”

---

## 🔬 Lab 06 | Configure user and admin consent

**Objective:** Reduce OAuth consent phishing risk while providing a reviewable business-driven approval mechanism.

**Scenario:** A new note-taking plugin requests access to user mail and files. Asha needs centralized assessment and a user-friendly path for legitimate vendor integrations.

**Prerequisites:** A designated lab Global Administrator for configuring the portal-wide settings; approved test app(s) with properly declared *delegated* permissions; reviewer identity with correct permission to approve the selected request.

> [!CAUTION]
> Do not approve unverified publishers or broad enterprise-wide Graph permissions merely to make a lab test pass. **Reviewer designation does not by itself grant admin-consent authorization.** Some application-permission approvals require a Global Administrator. See [R12]–[R15].

### Phase A: Establish the consent policy

1. As the dedicated lab **Global Administrator**, open **Entra ID > Enterprise apps > Consent and permissions > User consent settings**.
2. Save a screenshot of the original tenant setting.
3. Choose a restrictive user-consent posture for the lab, such as **allow user consent for apps from verified publishers for selected permissions** if supported and appropriate, or **do not allow user consent** for a stronger demonstration.
4. Select **Save**.
5. Record permitted low-risk delegated scopes and approved publisher criteria in the change log.
6. Explain to the business that **admin consent authorizes requested API permissions**, not an unlimited right of each user to reach all enterprise applications.

### Phase B: Enable admin consent request workflow

7. Navigate to **Entra ID > Enterprise apps > Consent and permissions > Admin consent settings**.
8. Select **Users can request admin consent to apps they are unable to consent to = Yes**.
9. Under reviewers, add appropriate lab reviewer identity or security review group.
10. Configure notifications and review reminders using the controls shown in your portal.
11. Save settings; record reviewers and request expiration options.
12. Ensure the identity that will approve a request also has the required **consent-granting privilege**, not simply reviewer designation.

### Phase C: Simulate legitimate and suspicious requests

13. Select an approved lab OAuth test app with clearly documented delegated permissions and a registered redirect URI. If no demonstrator exists, set up a controlled lab-owned app registration and a *working* test OAuth sign-in client; do not use an untrusted internet plugin.
14. Sign in as an ordinary non-admin test user, initiate the app's OAuth sign-in and observe the permission request.
15. Because the permissions are outside the user-consent policy, select **Request approval** when presented.
16. Include a business justification, such as `Claims research sandbox, case NMHFS-LAB-006`.
17. As the reviewer, open **Enterprise apps > Activity > Admin consent requests** (or the portal's current consent-request navigation).
18. Review the app **publisher**, verified publisher state, app ID, requested scopes, redirect origins, business owner, and service principal ownership.
19. For a **legitimate low-risk test request**, have an administrator with correct consent rights perform the actual approval; record which scopes were granted.
20. For a second **fictional suspicious request** involving excessive scopes or unverified publisher, **Deny** or **Block** the request. Do not create a hostile app or exfiltrate data to demonstrate the risk.
21. Notify the fictional owner and preserve the reviewer decision, rationale and time in the audit register.

### Phase D: Audit, revoke and prove controls

22. Open **Enterprise apps > All applications > approved OAuth test app > Permissions**.
23. Inspect **User consent** and **Admin consent** grants as the UI exposes them.
24. Compare approved effective delegated permissions against application requirement documentation.
25. Revoke an **unneeded lab consent grant** from this app using authorized portal actions; record prerequisite approval and impact.
26. Sign in again using a test user; verify that a denied/revoked required permission cannot silently regain access without consent policy checks.
27. Review **Entra ID > Audit logs** for consent policy changes and permission grants/revocations.
28. If licensed, review **Microsoft Defender for Cloud Apps > OAuth apps / App governance** for suspicious application permission patterns; treat this as optional, not a base prerequisite.

**Evidence:** `E20-user-consent-baseline.png`, `E21-admin-consent-workflow.png`, `E22-reviewed-request.png`, `E23-consent-grant-revocation.png`.

**Troubleshoot:** No request prompt may mean the app has already been consented, requested scopes do not trigger approval, a consent policy allows them, or the app uses a different client/flow. Approval failures commonly indicate the acting admin lacks permission for the requested Graph scope or application permission.

**Rollback:** Restore the original tenant user-consent setting if authorized, disable the test workflow where appropriate, and revoke only consent grants created in this isolated exercise.

**Architecture checkpoint:** The most dangerous misconfiguration is trusting a friendly display name rather than the **publisher, permissions, redirect URIs and data classification**.

---

## 🔬 Lab 07 | Create and manage application collections

**Objective:** Create persona-specific My Apps collections as a discoverability layer while preserving application authorization and ownership.

**Scenario:** Sara opens numerous Microsoft 365 and clinical apps while Ethan primarily needs finance tools. Users request role-specific launchpads but information security needs coherent access rules.

**Prerequisites:** Entra ID P1/P2 as required for My Apps collection features, an account holding the documented role for collection management, test apps and users already assigned in previous labs.

### Phase A: Define collection taxonomy

1. Create a collection inventory with **business function**, **owner**, **allowed users**, **review date**, and **app dependencies**.
2. Approve names `LAB-COL-Clinical-Workplace` and `LAB-COL-Claims-Workbench`.
3. Verify previous labs have assigned Sara to clinical apps and Ethan to claims apps; collections will not correct missing entitlements.
4. Document the distinction between **collection owners** and **application owners**.

### Phase B: Create the clinical collection

5. Sign in to the Entra admin center with an administrator entitled to manage application collections.
6. Navigate **Entra ID > Enterprise apps > Application collections**, or **Enterprise apps > Collections** based on portal naming.
7. Select **New collection**.
8. Enter name `LAB-COL-Clinical-Workplace` and description `Clinical applications for approved NMHFS pilot employees`.
9. Select **Next** and choose the already created `LAB-APP-Clinical-PrivatePortal` and any other authorized lab app.
10. Adjust the collection's app ordering if offered.
11. Assign Sara or an authorized test group as collection audience/assignees using the available **Users and groups** experience.
12. Designate Julien as collection owner if the role and portal expose ownership.
13. Review and select **Create**.

### Phase C: Create claims collection and validate users

14. Create another collection named `LAB-COL-Claims-Workbench`.
15. Add `LAB-APP-Claims-SAML-Toolkit` only if it has a meaningful destination and the intended testers are assigned.
16. Add Ethan or `LAB-Claims-Analysts` as the collection audience.
17. Sign in as Sara to `https://myapps.microsoft.com` and inspect the **Clinical Workplace** collection.
18. Sign in as Ethan to inspect **Claims Workbench**.
19. Check an unassigned user's My Apps view and document whether any app/collection tiles appear.
20. Click an authorized application tile and test **actual app authentication and permission enforcement**.
21. Remove Ethan's **enterprise app assignment** without removing claims collection membership; show that a collection tile, if still visible, **does not grant application access**.
22. Re-add Ethan's authorized lab application assignment if needed to complete the final capstone.

### Phase D: Operational changes

23. Remove one app from a test collection; verify that application authorization stays consistent with its enterprise app assignments.
24. Update description and ownership, then review the collection from each actor's account.
25. Document a quarterly app/collection ownership review procedure and offboarding sequence.

**Evidence:** `E24-clinical-collection.png`, `E25-claims-collection.png`, `E26-persona-launchpad.png`, `E27-no-implied-access.png`.

**Troubleshoot:** Verify collection management licensing, user visibility and enterprise app assignments. If an app tile is absent, check **Visible to users**, but distinguish discovery from direct URL sign-in.

**Rollback:** Delete only `LAB-COL-*` collections, leaving production and non-lab apps untouched; remove obsolete test owners and audiences.

**Evangelist message:** “Better discoverability minimizes shadow IT, but the collection is only the shop window; the lock remains on the application.”

---

## 🚨 Integrated architectural incident capstone

### Incident NMHFS-IR-2026-042: Unapproved OAuth app and claims access anomaly

**Scenario (simulated):** Priya notices a spike in permission requests tied to a new SaaS analytics plugin. Oliver confirms one previously approved test plugin requests broader delegated permissions than justified. Simultaneously, a clinical user sees an incorrect Claims tile, and a connector begins intermittently failing.

**Response objectives:** Preserve app availability for correctly entitled staff, remove improper delegated grants, prove least privilege and restore connector resilience.

### Blue-team runbook

1. **Declare scope:** identify app IDs, service principal object IDs, affected accounts, collection name, consent request ID and connector group.
2. **Preserve evidence:** export relevant Entra sign-in events and audit records with timestamps/IDs; do not copy secrets or raw tokens into the repository.
3. **Triage OAuth access:** inspect the app's publisher, consent grants, permission types and business justification. Verify whether an actual grant exists rather than equating a request with a compromise.
4. **Contain lab OAuth permissions:** deny pending suspicious requests; revoke only verified unnecessary grants under authorized change control.
5. **Contain user access:** check claims app `Assignment required`, groups, app roles, owner modifications and effective entitlement; remove mistaken lab assignments.
6. **Confirm no transitive promise:** verify that removing Claims from a collection does not revoke its own app access, and that correcting an app assignment does.
7. **Validate SaaS provider:** compare user-to-NameID mapping, app role interpretation, simultaneously active SaaS sessions and the vendor's own scoping controls.
8. **Investigate connector:** inspect connector health, private DNS and IIS availability; restore or fail over to the second supported connector when present.
9. **Re-test:** Sara accesses clinical portal; Ethan accesses intended claims app; both fail intentionally unauthorized app routes.
10. **Monitor:** compare post-remediation sign-in records, consent changes and app ownership modifications. Optionally stream logs into Sentinel based on deployment and licensing.
11. **Close:** write root-cause summary, security exception decisions, rollback status, accountable owner and next review date.

### Mermaid incident workflow

```mermaid
sequenceDiagram
    participant SOC as Priya - SOC
    participant Entra as Microsoft Entra
    participant App as SaaS / Internal App
    participant Owner as App Owner
    SOC->>Entra: Inspect sign-in, audit and consent events
    Entra-->>SOC: App ID, actor, permission/scope evidence
    SOC->>Owner: Validate business need and publisher
    Owner-->>SOC: Approve limited scope or reject
    SOC->>Entra: Revoke unneeded grants / bad assignments
    SOC->>App: Inspect app-side role and session state
    App-->>SOC: Confirmation / observed mismatch
    SOC->>Entra: Retest authorized and denied principals
    Entra-->>SOC: Updated sign-in / audit evidence
    SOC->>Owner: Return to governance and control review
```

### Capstone scorecard

| Control | Pass criteria | Evidence |
|---|---|---|
| Application ownership | Named owner for each lab app | Owner pane and register |
| Administrative delegation | App-specific operator cannot change unrelated apps | Scoped negative test |
| Private app access | Approved user succeeds; unassigned user denied | Proxy logs and sign-in records |
| SaaS SSO | Actual service provider session created for correct user | IdP/SP redacted records, or explicitly blocked |
| App authorization | Group/app roles respected by real app | Claims and backend access tests |
| Consent governance | Reviewer decisions logged; excessive request denied | Request queue and permissions |
| Discovery | Role-based collection without implied entitlements | My Apps tests |
| Incident continuity | Confirmed health, recovery and rollback | Incident note and screenshots |

---

## 📸 Evidence matrix and acceptance criteria

> [!TIP]
> Place screenshots under `evidence/`, capture tenant ID in a redacted lab workbook, conceal UPNs and sensitive IDs when publishing, and include **before**, **after** and **negative** perspectives. Evidence placeholders below are not actual screenshots.

| Lab | Evidence IDs | Action to document | Pass/fail status |
|---|---|---|---|
| 01 | E01–E03 | Properties, owner and tenant policy | ☐ Not run |
| 02 | E04–E06 | Custom role, app scope, denial | ☐ Not run |
| 03 | E07–E11 | IIS, connector, proxy, User.Read, sign-in | ☐ Not run |
| 04 | E12–E15 | SaaS trust, claims, real SP session | ☐ Not run |
| 05 | E16–E19 | Group assignment, app roles, denial | ☐ Not run |
| 06 | E20–E23 | Consent policy, reviewer queue, action | ☐ Not run |
| 07 | E24–E27 | My Apps collections, no implicit access | ☐ Not run |
| Capstone | C01–C05 | Incident timeline, decision, containment, retest | ☐ Not run |

### Suggested evidence record

```yaml
lab_id: EA-03
change_ticket: NMHFS-LAB-003
control_owner: Meghna Iyer (fictional)
tenant: <redacted-lab-tenant-id>
resources: [LAB-APP-Clinical-PrivatePortal, LAB-Clinical-Proxy]
pre_change_state: <evidence-path>
implementation_evidence: <evidence-path>
authorized_test: <result-and-correlation-id>
unauthorized_test: <result-and-correlation-id>
rollback_test: <result>
reviewer: <name>
status: NOT_EXECUTED
```

---

## 🎙️ Architect and evangelist interview questions

**Q1. What is the difference between an app registration and an enterprise application?**  
**Model answer:** An app registration is the application definition, generally in its home tenant. The enterprise application is the tenant-local service principal through which assignments, policies and consent can be governed.

**Q2. Why is hiding an app from My Apps not a security control?**  
**Model answer:** Visibility is a UX preference. Protected applications still require proper sign-in settings, enforced assignment, authorization and Conditional Access.

**Q3. When should a help-desk administrator receive Cloud Application Administrator instead of app ownership?**  
**Model answer:** Only when approved responsibilities truly span many applications and narrower ownership/custom role permissions cannot satisfy them. The risk is unnecessary tenant-wide application-management capability.

**Q4. What is the safest way to delegate assignment changes for a single service principal?**  
**Model answer:** Consider a custom enterprise app role that grants assignment-update capability at the **single-service-principal scope**, then validate actual effective permissions and deny tests.

**Q5. Does Application Proxy make a legacy web app fully Zero Trust?**  
**Model answer:** No. It protects a remote access path with Entra preauthentication and controls. Backend identity assertion, application authorization, sensitive records and service defenses still require assessment.

**Q6. Does Application Proxy require a new inbound firewall rule?**  
**Model answer:** No inbound exposure to the internal application is required by the connector architecture. The connector requires supported outbound connectivity and access to the backend.

**Q7. What changed for new Application Proxy apps in 2026?**  
**Model answer:** Microsoft states that from **June 30, 2026**, new Application Proxy enterprise applications no longer automatically receive admin consent for delegated `User.Read`; admins grant it explicitly. [R08]

**Q8. Explain SAML Metadata versus the ACS URL.**  
**Model answer:** IdP metadata describes the issuer, endpoints and signing keys. The ACS URL is the SP endpoint that receives authentication assertions. Both parties must align on identifiers and certificates.

**Q9. Why can an Entra successful sign-in coexist with a SaaS access error?**  
**Model answer:** The SaaS could reject NameID/claims, map to an inactive user, lack a subscription entitlement, or deny a vendor-local role. Investigate both Entra and SP logs.

**Q10. How do app assignment and app roles differ?**  
**Model answer:** Assignment permits or scopes who may access an application; app roles describe roles the application can consume to determine what an authenticated principal can do.

**Q11. Does group assignment include nested security groups?**  
**Model answer:** No, enterprise app group assignment does not cascade to nested group memberships. Direct membership/assignments need explicit design. [R07]

**Q12. Can a consent-workflow reviewer always approve a request?**  
**Model answer:** No. Reviewer status permits participation in the workflow; the approver must independently hold permission to grant the requested consent. [R13]

**Q13. What matters most when reviewing an OAuth app?**  
**Model answer:** Verified publisher, authentic business purpose, requested delegated or application scopes, redirect URIs, owner, data sensitivity and incident history.

**Q14. Does removing an app from an application collection revoke users' access?**  
**Model answer:** No. Collection membership changes discovery. Access must be removed via application assignments and, where necessary, SaaS authorization/provisioning and live sessions.

**Q15. How should SaaS SSO be validated during a design review?**  
**Model answer:** Show both successful and denied journeys through the real SP, sign-in correlation, matched identifier and app-side role enforcement. An Entra SAML settings page is not enough.

**Q16. What are the most important capabilities to monitor after onboarding?**  
**Model answer:** Sign-in failures, consent-grant events, owner changes, app assignments, risky changes, connector health and anomalous app permissions.

**Q17. How would you respond to suspected consent phishing?**  
**Model answer:** Confirm that the grant exists, identify app and scope, preserve logs, remove unauthorized consent/assignments, reassess impacted accounts and monitor for persistence and recurrence.

**Q18. What executive business value does this architecture deliver?**  
**Model answer:** Reduced administrator blast radius, faster controlled onboarding, less dependence on whole-network VPN access, clearer data-permission review and auditable entitlement lifecycle.

**Q19. What is the critical difference between application roles and directory admin roles?**  
**Model answer:** An application role expresses an app-specific authorization claim; a Microsoft Entra administrator role grants administrative actions over identity resources.

**Q20. What are the most likely implementation mistakes in a hybrid app integration?**  
**Model answer:** Exposing the wrong URL, connector-to-backend DNS failures, missing preauthentication or consent, incorrect SAML certificates/claims, overbroad assignments and assuming sign-in success means authorization success.

---

## 🧹 Cleanup and operational handover

1. Export the evidence register and approved decision log.
2. Remove temporary consent grants and lab OAuth client registrations after verifying no dependencies.
3. Remove test CA policies, custom role assignments, surplus app owners and demo enterprise app grants.
4. Delete `LAB-COL-*` collections and `LAB-APP-*` instances **only** after validating they are genuinely lab-owned.
5. Retire the private connector group and connector servers if no other App Proxy/Private Access apps depend on them.
6. Remove temporary lab groups and test users; keep only anonymized public evidence.
7. Confirm no lab principal has persistent Application Administrator, Cloud Application Administrator, Privileged Role Administrator or Global Administrator assignments created for training.
8. Obtain stakeholder sign-off from fictional business sponsor, owner, identity architect and SOC analyst.
9. Convert the lab decisions into reusable onboarding controls: owner, classification, supported protocol, app roles, least privilege, consent, CA, logging, certificate renewal and decommissioning.

### Suggested GitHub repository layout

```text
SC300-Enterprise-Application-Integration/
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
│   ├── onboarding-questionnaire.md
│   ├── access-matrix.csv
│   └── change-and-rollback.md
└── lessons-learned.md
```

---

## 🔗 Official Microsoft references

References are official Microsoft Learn resources. `[Rxx]` labels can be referenced in lab review sheets. Verify the specific steps against the documentation in your environment.

1. **[R01]** [SC-300 study guide: Skills measured as of October 28, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)
2. **[R02]** [Configure enterprise application properties](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal-configure)
3. **[R03]** [Properties of an enterprise application](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/application-properties)
4. **[R04]** [Microsoft Entra built-in roles](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference)
5. **[R05]** [Create custom roles to manage enterprise apps](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/custom-enterprise-apps)
6. **[R06]** [Delegate enterprise application administration](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/delegate-app-roles)
7. **[R07]** [Assign users and groups to enterprise applications](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal)
8. **[R08]** [Add an on-premises application through Application Proxy](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application)
9. **[R09]** [Plan an Application Proxy deployment](https://learn.microsoft.com/en-us/entra/identity/app-proxy/conceptual-deployment-plan)
10. **[R10]** [Application Proxy architecture and use cases](https://learn.microsoft.com/en-us/entra/identity/app-proxy/overview-what-is-app-proxy)
11. **[R11]** [Add a gallery enterprise application](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal)
12. **[R12]** [Configure user consent settings](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-user-consent)
13. **[R13]** [Configure the admin consent workflow](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-admin-consent-workflow)
14. **[R14]** [Overview of user and admin consent](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/user-admin-consent-overview)
15. **[R15]** [Manage application consent requests](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/manage-consent-requests)
16. **[R16]** [Create My Apps collections](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/access-panel-collections)
17. **[R17]** [Make enterprise applications visible in My Apps](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/homepage-documentation)
18. **[R18]** [Configure SAML single sign-on for an enterprise application](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal-setup-sso)
19. **[R19]** [SAML-based single sign-on documentation](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/what-is-single-sign-on)
20. **[R20]** [Application roles and how to add them](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
21. **[R21]** [App roles and role claims](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps#assign-users-and-groups-to-roles)
22. **[R22]** [Tutorial: Microsoft Entra SAML Toolkit](https://learn.microsoft.com/en-us/entra/identity/saas-apps/saml-toolkit-tutorial)
23. **[R23]** [Entra Conditional Access planning](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access)
24. **[R24]** [Application provisioning](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/user-provisioning)
25. **[R25]** [Review application sign-in activity](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)
26. **[R26]** [Entra audit activity reports](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs)
27. **[R27]** [Microsoft Entra private network connectors](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-connectors)
28. **[R28]** [Quickstart: Create and assign a user to an enterprise application](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal-assign-users)

---

## ✅ Portfolio completion statement

**Coverage:** All **seven** requested hands-on areas under **Plan and implement workload identities (20–25%)** in the SC-300 study outline dated **October 28, 2026**.  
**Design level:** Microsoft Security Architect / SC-100 perspective and Security Evangelist explanation layered onto SC-300 implementation objectives.  
**Completion status:** **Manual prepared; hands-on execution, validation screenshots and real SaaS SP integration are pending actual lab work.**  

> *A well-architected identity integration is not finished when the user signs in. It is finished when the right user receives exactly the right privileges, excessive permission requests are refused, controls remain observable, and access can be safely withdrawn.*
