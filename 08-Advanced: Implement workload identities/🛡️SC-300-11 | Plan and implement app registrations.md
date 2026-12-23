# 🛡️ SC-300 | Advanced Application Registration Architecture and Security

> **Microsoft Security Architect • Identity & Access Administrator • Security Evangelist Portfolio**  
> **Exam skills baseline:** October 28, 2026  
> **Main topic:** Plan and implement workload identities (20–25%)  
> **Objective:** Plan and implement app registrations  
> **Deliverables:** Five advanced hands-on labs, enterprise capstone, Mermaid diagrams, evidence register, interview bank and Microsoft Learn references.

![SC-300](https://img.shields.io/badge/SC--300-Identity-0078D4) ![SC-100](https://img.shields.io/badge/SC--100-Architect-512BD4) ![Entra](https://img.shields.io/badge/Microsoft-Entra_ID-107C10) ![Portfolio](https://img.shields.io/badge/Status-Lab_Manual-orange)

> [!IMPORTANT]
> This is a **GitHub-ready lab manual**, not evidence that the labs were performed. The company, staff, incident and applications are fictional. Perform tenant-wide and consent-related changes **only in an isolated test tenant**. Product options and licensing may change; verify the official sources before execution. Do not place secrets, certificates' private keys or unredacted tokens in GitHub.

## 📑 Table of Contents

1. [Mission and learning outcomes](#-mission-and-learning-outcomes)
2. [Fictional enterprise scenario](#-fictional-enterprise-scenario)
3. [Architecture and trust flow](#-architecture-and-trust-flow)
4. [Prerequisites and preparation](#-prerequisites-and-preparation)
5. [Lab 01: Plan for app registrations](#-lab-01--plan-for-app-registrations)
6. [Lab 02: Create app registrations](#-lab-02--create-app-registrations)
7. [Lab 03: Configure app authentication](#-lab-03--configure-app-authentication)
8. [Lab 04: Configure API permissions](#-lab-04--configure-api-permissions)
9. [Lab 05: Create app roles](#-lab-05--create-app-roles)
10. [Enterprise incident capstone](#-enterprise-incident-capstone)
11. [Evidence and acceptance matrix](#-evidence-and-acceptance-matrix)
12. [Architect and evangelist questions](#-architect-and-evangelist-questions)
13. [Cleanup and handover](#-cleanup-and-handover)
14. [Official Microsoft references](#-official-microsoft-references)

---

## 🎯 Mission and learning outcomes

Design and implement an identity-first registration framework that supports confidential web apps, public clients, protected APIs and service-to-service workloads. Establish registration governance, correct OAuth/OIDC flows, least-privilege Graph permissions, application roles, certificate/federated credential lifecycle and reliable audit evidence.

| SC-300 action | Hands-on outcome | Architect-level control |
|---|---|---|
| Plan for app registrations | Document identity topology and risk decisions | Single vs multi-tenant, ownership, trust boundaries |
| Create app registrations | Register controlled web and API identities | Ownership, service principals, lifecycle |
| Configure app authentication | Configure and test OIDC redirect and client type | Secure redirect, confidential/public client, credentials |
| Configure API permissions | Select and approve least-privilege scopes | Delegated vs application permissions and consent |
| Create app roles | Define and assign application-specific authorization | Roles claim and application-side enforcement |

---

## 🏢 Fictional enterprise scenario

### Northstar Meridian Health & Financial Services (NMHFS)

NMHFS operates from **Bengaluru, Paris and London**, with fictional clinical, insurance and financial analytics businesses. It has Microsoft Entra ID, hybrid Active Directory, Microsoft 365, Intune-managed devices and Azure-hosted line-of-business applications.

**Fictional personnel:**

| Name | Function | Accountabilities |
|---|---|---|
| Asha Rao | Group CISO | Accepts risk and sets app-registration standards |
| Meghna Iyer | Identity Architect | Registration design and security review |
| Oliver Hughes | Application Developer | Builds Claims Portal and Claims API |
| Julien Moreau | Regional App Owner | Business access approval |
| Priya Nair | SOC Lead | Detects credential and consent anomalies |
| Sara Bennett | Clinical Reviewer | Authorized role-test user |
| Ethan Clarke | Claims Analyst | Read-only role-test user |
| Diego Fernandes | Help Desk | No app registration management entitlement |

**Business problem:** A legacy claims integration uses a shared user account and long-lived secret; developers register multitenant applications without business justification; redirect URIs are inconsistent; Graph permissions exceed business requirements; backend APIs trust only successful sign-in and fail to enforce roles.

**Target design:** `LAB-Claims-Web` (confidential web client), `LAB-Claims-API` (protected API), and optionally `LAB-Claims-Automation` (service-to-service identity). All are **single-tenant** unless an explicit cross-tenant business requirement is approved. Use **managed identity** instead of a separate credentialed app when the Azure host and target resource support it.

### Risk and response register

| Risk | Business impact | Security decision | Test |
|---|---|---|---|
| Accidental multitenant app | Unapproved external sign-in surface | Single-tenant registration | Inspect supported account types |
| Redirect URI mismatch | Login failures or unsafe redirect configuration | Exact registered HTTPS callback | Positive/negative redirect test |
| Client secret leaked | Workload impersonation | Certificate/federated credential or managed identity | Verify no plaintext secret in repo |
| Broad Graph permission | Unnecessary data exposure | Minimal delegated permissions | Inspect consent and Graph call |
| App role not enforced | Privilege escalation inside app | API checks `roles` or `scp` appropriately | Deny unauthorized operation |
| Unknown application owner | Orphaned access | Two accountable owners and review cycle | Owner report |

---

## 🏗️ Architecture and trust flow

```mermaid
flowchart LR
    U[Employees and test users] --> B[Browser]
    B --> W[Claims Web OIDC client]
    W --> E[Microsoft Entra ID token endpoint]
    E --> W
    W --> API[Claims protected API]
    E --> API
    API --> D[Claims test data]
    G[Security groups and app role assignments] --> E
    GOV[Identity governance and consent approval] --> E
    E --> LOG[Sign-in and audit logs]
    LOG --> SOC[SOC / Sentinel optional]
    AUTO[Automation workload] --> E
    E --> AUTO
    AUTO --> API
```

```mermaid
sequenceDiagram
    participant User as Authorized employee
    participant Web as Claims Web client
    participant Entra as Microsoft Entra
    participant API as Claims API
    User->>Web: Request sign-in
    Web->>Entra: OIDC authorization code + PKCE where applicable
    Entra->>User: Authenticate and enforce policy
    Entra-->>Web: Authorization code
    Web->>Entra: Redeem code with required client authentication
    Entra-->>Web: Tokens for appropriate audiences
    Web->>API: Access token for Claims API
    API->>API: Validate issuer, audience, signature, expiry and authorization
    API-->>Web: Authorized result or 403
```

> [!CAUTION]
> An **ID token** authenticates a user to the client. An **access token** is issued for a resource/API and must be validated by that resource. Never send a Microsoft Graph access token to a custom API and treat it as a Claims API token. A defined app role does not implement backend authorization automatically.

---

## 🧰 Prerequisites and preparation

### Required lab resources

- A **nonproduction Microsoft Entra workforce tenant** and a dedicated application administrator or authorized Application Developer.
- Two fictional test users, Sara and Ethan, with valid MFA enrollment.
- Two security groups: `LAB-Claims-Readers` and `LAB-Claims-Reviewers`.
- .NET 8+ SDK or current supported .NET SDK, VS Code, PowerShell 7, Microsoft Graph PowerShell (optional).
- A local HTTPS development endpoint, such as `https://localhost:5001`, with a development certificate. Use a real supported sample app to validate OIDC.
- Optional Azure App Service / Azure Functions test environment for managed identity and workload federation comparison.
- A change register, evidence folder and a separate privileged test account for admin consent.

### Prepare identities and development workstation

1. Open **https://entra.microsoft.com** and verify the active tenant using the directory switcher.
2. Navigate **Entra ID > Users > New user > Create new user** and create Sara and Ethan using the tenant's actual verified domain.
3. Navigate **Entra ID > Groups > New group**. Create `LAB-Claims-Readers` and `LAB-Claims-Reviewers` as **Security** groups.
4. Add Ethan to Readers and Sara to Reviewers. Confirm **Members** on each group.
5. On the workstation, install the supported .NET SDK and VS Code from official sources.
6. Run `dotnet --info` and `dotnet dev-certs https --check`; if no local dev certificate is available, use `dotnet dev-certs https --trust` according to your OS policy.
7. Create a private working directory `NMHFS-Claims-Lab` and an `evidence` directory. Do not commit `.env`, `appsettings.Development.json` containing credentials, or certificate private keys.
8. Record tenant ID, verified tenant domain and assigned admin role in a **private** inventory. Do not use invented IDs in live API calls.

```powershell
# Optional read-only Microsoft Graph inspection
Install-Module Microsoft.Graph -Scope CurrentUser
Connect-MgGraph -Scopes 'Application.Read.All','Directory.Read.All'
Get-MgContext | Select-Object TenantId,Scopes
Get-MgApplication -All | Where-Object DisplayName -like 'LAB-*' |
    Select-Object DisplayName,AppId,Id
```

---

## 🔬 Lab 01 | Plan for app registrations

**Scenario:** Oliver proposes a multitenant client with Graph `Directory.ReadWrite.All` and a shared service-account password for a single-company claims application. Meghna must reject the excess privilege and publish an approved design.

**Goal:** Produce an auditable registration decision and threat model **before creating identities**.

### Phase A: Discover business and trust requirements

1. Interview fictional sponsor Julien: confirm Claims Portal is for **NMHFS workforce and approved guests only**.
2. Document user journeys: employee browser sign-in, Claims API call, scheduled reconciliation job.
3. List data: fictitious claims identifiers, workflow status and test-only case metadata; exclude real patient or payment data.
4. Identify token recipients: Claims Web client, Claims API and Microsoft Graph, each with its own audience.
5. Document hosting: browser to confidential ASP.NET Core web app; API runs as separate protected resource; optional automation runs in Azure.
6. Choose **single-tenant** for the workforce app. Record a separate design review requirement if external customers are added later.
7. Choose **OIDC authorization code flow** for the web client; avoid implicit grant and password-based user automation.
8. For service-to-service Azure workloads, evaluate managed identity first; otherwise use a certificate or workload identity federation where supported.

### Phase B: Permission and ownership design

9. Define `LAB-Claims-Web` as client and `LAB-Claims-API` as resource.
10. Define two **delegated API scopes** for demonstration: `Claims.Read` and `Claims.Review`.
11. Define two **app roles**: `Claims.Reader` and `Claims.Reviewer`; distinguish role assignments from OAuth delegated scopes.
12. Restrict Microsoft Graph use to `User.Read` **only if the sample requires it**; otherwise avoid Graph entirely.
13. Record whether admin consent is needed for each proposed permission and which authorized admin can grant it.
14. Assign Oliver as developer owner and Meghna as security reviewer; designate a separate operational owner.
15. Set a credential inventory and review date; never put secret values in the register.
16. Define logging: sign-in records, app registration audit events, API 401/403 results and correlation IDs.
17. Create a change plan with rollback: disable affected service principal, revoke unnecessary grants, rotate exposed credentials and restore a previous app version.

### Phase C: Threat model and architecture gate

18. Review redirect URI injection, token replay, incorrect audience, leaked credentials, privilege overgrant and abandoned app ownership.
19. Identify control owners for each threat: app developer, identity administrator, API owner and SOC.
20. Define explicit acceptance: valid sign-in, wrong redirect denied, incorrect audience denied, Reader cannot Review, unauthorized app cannot access Graph.
21. Obtain fictional sponsor/security approval in the lab decision log.

**Evidence:** `E01-business-requirements.md`, `E02-trust-model.png`, `E03-permission-matrix.md`.

**Troubleshooting:** If the business cannot name a resource or permission owner, stop registration until ownership is documented.

**Rollback:** Not applicable to tenant state; revise the design decision log.

**Evangelist message:** “App registration is not a developer checkbox. It is the birth of a trust relationship and a future authorization surface.”

---

## 🔬 Lab 02 | Create app registrations

**Scenario:** NMHFS needs distinct identities for the browser-facing application and the backend API, with traceable owners and no tenant-wide default developer privilege.

**Goal:** Create two app registrations and their tenant-local service principals, then document IDs and ownership.

### Phase A: Create protected API registration

1. Sign in to **Microsoft Entra admin center** with an authorized app registration role.
2. Open **Entra ID > App registrations > New registration**.
3. Name the application `LAB-Claims-API`.
4. Choose **Accounts in this organizational directory only**.
5. Leave **Redirect URI** blank for the API registration at this stage.
6. Select **Register**.
7. On **Overview**, record **Application (client) ID**, **Directory (tenant) ID**, and **Object ID** separately.
8. Open **Owners > Add owners** and add Oliver and the authorized second owner.
9. Open **Manifest** and inspect the app's `signInAudience`; record it without making unrelated changes.

### Phase B: Create confidential web client registration

10. Return to **App registrations > New registration**.
11. Enter `LAB-Claims-Web`.
12. Select **Accounts in this organizational directory only**.
13. Under **Redirect URI**, choose **Web** and enter `https://localhost:5001/signin-oidc` for the ASP.NET Core sample.
14. Select **Register**.
15. Record client ID, tenant ID and object ID.
16. Add two owners in **Owners > Add owners**.
17. Open **Authentication** and verify the Web redirect URI is listed exactly.
18. Open **Certificates & secrets** and record that no credential is created until the authentication lab.

### Phase C: Inspect enterprise applications

19. Open **Entra ID > Enterprise apps > All applications**.
20. Search for `LAB-Claims-Web` and `LAB-Claims-API`; locate tenant-local service principals if present. Some service-principal creation/visibility depends on the registration and tenant flow.
21. Compare **app registration object ID** with **service principal object ID**; record that they are distinct objects.
22. Open **Audit logs** and filter for application creation and owner changes.
23. Verify Diego does not gain application administration privileges simply by being a help-desk employee.

### Phase D: Validate and record

24. Refresh both app registrations and confirm names, supported account types and owners.
25. Attempt a duplicate registration name in the lab only if necessary to demonstrate that **display name is not a unique security identifier**; delete the duplicate immediately.
26. Save a redacted object inventory mapping app ID to registration and service principal object IDs.

**Expected:** Two single-tenant app registrations, named owners and accurate identity inventory.

**Evidence:** `E04-api-registration.png`, `E05-web-registration.png`, `E06-owner-inventory.png`.

**Troubleshoot:** If **New registration** is unavailable, check role and tenant app-registration policy. If the service principal is not found, review whether it has been provisioned in the tenant rather than assuming an error.

**Rollback:** Delete only `LAB-Claims-*` registrations after dependent labs, and separately check service principals, role assignments and consent grants for cleanup.

---

## 🔬 Lab 03 | Configure app authentication

**Scenario:** A previous app accepted broad redirect patterns and stored a permanent secret in a shared wiki. NMHFS requires exact OIDC callbacks, correct client type and controlled credentials.

**Goal:** Configure a working confidential web sign-in and verify secure redirect behavior.

### Phase A: Configure redirect and platform

1. Open **Entra ID > App registrations > LAB-Claims-Web > Authentication**.
2. Confirm **Web** platform and `https://localhost:5001/signin-oidc` redirect URI.
3. Configure a front-channel logout URI **only if the chosen sample implements it**, for example `https://localhost:5001/signout-oidc` when the sample's route matches.
4. Keep **Implicit grant and hybrid flows** access-token and ID-token boxes **unchecked** for authorization-code based sample.
5. Do not add wildcard redirect URIs or an unverified public host.
6. Save and refresh the page.
7. Inspect **Supported account types** and verify it remains single-tenant.

### Phase B: Configure confidential client authentication

8. Open **Certificates & secrets**.
9. For a **production architecture**, select a trusted certificate or supported federated credential rather than a long-lived client secret; for the Microsoft sample's local development, follow its documented dev certificate/credential path.
10. If using a local **development-only client secret** to run the quickstart, select **New client secret**, use a short approved expiry and capture the value **once** into a secure local secret store, never a README or GitHub repository.
11. Record only secret **ID**, expiry and owner, not the secret value.
12. If using a certificate, upload the **public certificate** in the app registration; retain the private key only in the approved local/managed key store.
13. Verify that the app has the correct credential entry and expiration metadata.
14. Set a reminder/operational rotation procedure, including overlap and rollback.

### Phase C: Run a genuine sample web sign-in

15. Open Microsoft's official **ASP.NET Core web app authentication** sample/tutorial [R04] and follow the current sample project instructions.
16. Configure the sample's `TenantId`, `ClientId`, `Instance` and callback path using **actual** Lab 02 registration values.
17. Configure client credential through the sample's supported secure development mechanism; never commit it.
18. In the project directory, run `dotnet restore` and then `dotnet run` using the project's documented launch profile.
19. Confirm the local app is listening at the registered HTTPS origin. If not, align its local launch profile and the registered redirect URI exactly.
20. Open the application in a private browser and choose **Sign in**.
21. Sign in as Sara, complete MFA if required, and verify the app displays the correct identity.
22. In **Entra ID > Monitoring & health > Sign-in logs**, filter for `LAB-Claims-Web`, Sara and the test period.
23. Record sign-in status and correlation ID; avoid publishing raw tokens.

### Phase D: Negative tests and credential hygiene

24. Change the local sample callback temporarily to an **unregistered** URI and initiate sign-in. Expect redirect URI mismatch; restore the correct callback immediately.
25. Attempt sign-in as an identity outside the intended tenant only if an authorized separate test tenant is available; record expected single-tenant rejection.
26. Search the local project for accidentally committed secrets and remove any; rotate a secret if exposure occurred.
27. Verify a test sign-out clears the application's local session; distinguish local sign-out from revoking all Entra sessions.

**Evidence:** `E07-authentication-platform.png`, `E08-credential-metadata.png`, `E09-sign-in-success.png`, `E10-redirect-denial.png`.

**Troubleshoot:** Check exact callback, HTTPS certificate, client ID/tenant ID, confidential client credential and application log; use the Entra correlation ID for diagnosis.

**Rollback:** Restore the correct redirect, remove development-only credentials and stop the sample app. Do not remove the registration before Labs 04–05.

**Architect interpretation:** A redirect URI is a token-delivery trust boundary; a client secret is not a safe default for long-lived production identity.

---

## 🔬 Lab 04 | Configure API permissions

**Scenario:** Developers requested broad Graph access to retrieve a signed-in user's display name. The Claims API also needs a narrow user-delegated read scope, not blanket directory write access.

**Goal:** Expose a minimal custom API scope, request it from the web client and distinguish delegated versus application permission grants.

### Phase A: Expose a protected API scope

1. Open **Entra ID > App registrations > LAB-Claims-API**.
2. Select **Expose an API**.
3. If prompted for **Application ID URI**, choose the default `api://<actual-Claims-API-client-ID>` and save.
4. Select **Add a scope**.
5. Scope name: `Claims.Read`.
6. **Who can consent?** Choose **Admins only** for the restricted claims data demonstration.
7. Admin consent display name: `Read NMHFS test claims`.
8. Admin consent description: `Allow the application to read fictional claims records on behalf of a signed-in user`.
9. Set **State = Enabled** and select **Add scope**.
10. Create a second scope `Claims.Review` with appropriate admin consent text and enable it for the reviewer workflow.
11. Record the complete scope strings: `api://<API-client-ID>/Claims.Read` and `api://<API-client-ID>/Claims.Review`.

### Phase B: Request minimal delegated permissions

12. Open **App registrations > LAB-Claims-Web > API permissions**.
13. Select **Add a permission > My APIs**.
14. Select `LAB-Claims-API`.
15. Choose **Delegated permissions**, select `Claims.Read` and click **Add permissions**.
16. Do not request `Claims.Review` until the app's reviewer operation and approval are implemented.
17. Review any default Microsoft Graph permission. Keep `User.Read` only if the chosen sample needs it; remove unused permissions after assessing sample functionality.
18. Confirm there are no unjustified broad application permissions such as `Directory.ReadWrite.All`.
19. Have an appropriately privileged administrator review and, where necessary, grant **admin consent** for the lab tenant.
20. Record permission name, type, consent state, approver and change ticket.

### Phase C: Validate resource access with an actual API

21. Use a working Microsoft identity platform protected web API sample or implement a small ASP.NET Core API using Microsoft's documented JWT bearer authentication middleware [R07].
22. Configure the API with the **actual tenant issuer** and **Claims API audience**, not the Web client's app ID.
23. Implement a `GET /claims` test endpoint returning **fictional static records** only after validating the delegated `Claims.Read` scope.
24. Configure the web client to request an access token for `api://<API-client-ID>/Claims.Read` using its supported MSAL/Microsoft.Identity.Web flow.
25. Sign in as an authorized test user and call the endpoint with the **API-specific access token**.
26. Confirm a `200` response with fictional data and inspect redacted `aud`, `iss`, `scp` and expiration metadata.
27. Send a token whose audience is **Microsoft Graph** to the Claims API and confirm it is rejected, normally with `401`.
28. Send a valid Claims API token without the required scope and verify `403` from the API's authorization logic.
29. Inspect Entra sign-in logs and application logs. Record correlation ID, HTTP status and exact requested scope.

### Phase D: Compare app-only access

30. In a design note, contrast **delegated permissions** (acting for a user) with **application permissions** (app-only).
31. If a legitimate background reconciliation workflow is required, define a separate app-only permission/role on the Claims API and require explicit admin approval.
32. Prefer managed identity for an Azure-hosted workload where supported; do not add an app-only permission to the user-facing web app merely for convenience.
33. Do not claim a successful client-credentials token call until a real authorized workload and API authorization handler are configured and tested.

**Evidence:** `E11-api-scopes.png`, `E12-web-permissions.png`, `E13-admin-consent.png`, `E14-api-200-401-403.png`.

**Troubleshoot:** `401` often indicates token validity, issuer, audience or signature problems; `403` indicates a successfully authenticated caller lacking required scope/role. Confirm the token is intended for the target API.

**Rollback:** Remove unnecessary grants and scopes only after verifying no dependent test client needs them. Restore original permissions from the change log.

**Evangelist message:** “A valid token is not a blank cheque. Its audience and delegated scope must match the precise business operation.”

---

## 🔬 Lab 05 | Create app roles

**Scenario:** The Claims API allows any authenticated user to approve cases. NMHFS requires Readers to view test records and Reviewers to approve them, with backend enforcement.

**Goal:** Define roles, assign principals, inspect tokens and prove positive/negative authorization.

### Phase A: Create application roles

1. Open **Entra ID > App registrations > LAB-Claims-API**.
2. Select **App roles > Create app role**.
3. Display name: `Claims Reader`.
4. Allowed member types: **Users/Groups**.
5. Value: `Claims.Reader`.
6. Description: `Can read fictional claims in the lab`.
7. Enable the role and select **Apply/Create**.
8. Create a second role with display name `Claims Reviewer`, value `Claims.Reviewer`, allowed member types **Users/Groups**, description `Can review fictional claims in the lab`.
9. Confirm both roles appear in **App roles** and are enabled.
10. For a future daemon scenario, define a **separate role with Applications as allowed member type** only when the app-only authorization design is approved.

### Phase B: Assign roles to users or groups

11. Navigate **Entra ID > Enterprise apps > All applications** and open the service principal for `LAB-Claims-API`.
12. Open **Users and groups > Add user/group**.
13. Select `LAB-Claims-Readers`, then **Select a role > Claims Reader > Assign**.
14. Repeat for `LAB-Claims-Reviewers`, selecting **Claims Reviewer**.
15. Verify Sara is a direct member of Reviewers and Ethan is a direct member of Readers.
16. Record assignment principal, app role and service principal ID.
17. Avoid relying on nested group membership to deliver enterprise application role assignments.

### Phase C: Implement and test backend role enforcement

18. In the Claims API code, validate JWT signature, issuer, audience, expiry and authorized client context using the supported authentication middleware.
19. For delegated requests, verify the required `scp` scope and the user's assigned `roles` claim according to the chosen token flow and authorization design.
20. Configure `GET /claims` to allow Readers and Reviewers, subject to `Claims.Read` delegated scope.
21. Configure `POST /claims/{id}/approve` to require `Claims.Reviewer` **and** the appropriate review scope or other approved policy. Return a static fictional success response only.
22. Ensure the client requests a token **for the Claims API**, and verify the expected role claim is present in that access token. If the claim is absent, inspect role assignment and token issuance before concluding the API is misconfigured.
23. Sign in as Ethan and call `GET /claims`; expect `200` if all scopes/roles are configured.
24. Sign in as Ethan and call the approval endpoint; expect `403`.
25. Sign in as Sara and call the approval endpoint with a valid review-authorized token; expect `200` only after the review scope has been approved and requested.
26. Remove Sara's Reviewer assignment in the test tenant; obtain a **fresh** token and repeat the approval operation. Expect `403`.
27. Restore the approved test assignment if required for capstone verification.
28. Inspect API logs, Entra audit events and role assignments; capture redacted claims, HTTP status and correlation IDs.

### Phase D: Lifecycle and separation-of-duties review

29. Review whether the same principal can both submit and approve a claim; document a separation-of-duties rule if business requires it.
30. Define an access review process and role owner; remove stale test assignments.
31. Compare application roles with **Microsoft Entra administrator roles**: the former govern app operations, while the latter govern directory administration.
32. Document a change procedure for renaming/deprecating app role values: role values are consumed by code and should not be changed casually.

**Evidence:** `E15-app-roles.png`, `E16-role-assignments.png`, `E17-redacted-token-claims.png`, `E18-reader-reviewer-negative-tests.png`.

**Troubleshoot:** Missing `roles` claim may result from assigning the wrong service principal, using a token for another audience, or using a flow not configured for the intended claim. A token containing `Claims.Reviewer` does not replace server-side authorization code.

**Rollback:** Remove lab role assignments, retire the test roles only after client dependencies are removed, and delete test app registrations during final cleanup.

**Architect interpretation:** “Authentication establishes who called. Authorization establishes which operation that caller may perform.”

---

## 🚨 Enterprise incident capstone

### Incident NMHFS-IR-2026-051: Claims API privilege and credential exposure

**Simulated discovery:** Priya observes an unusual permission change, an expired application credential and a Reviewer operation performed from an account that should be read-only. The team must distinguish a bad app role assignment, API enforcement bug and leaked client credential.

### Incident-response runbook

1. Record incident ticket, app IDs, service principal IDs, affected principals, timeline and test API endpoints.
2. Preserve Entra **Audit logs**, **Sign-in logs**, application logs and code deployment versions. Do not collect raw bearer tokens into public evidence.
3. Check **App registrations > Certificates & secrets** for newly added or expired credentials.
4. Inspect **API permissions** and **Enterprise applications > Permissions** for unexpected grants.
5. Inspect `LAB-Claims-API` **App roles** and enterprise application **Users and groups** assignments.
6. Reproduce the incident in a lab using a Reader account and a harmless static claims record.
7. If unauthorized API behavior is confirmed, disable the affected test integration or access path and correct API authorization before re-enabling.
8. Revoke unauthorized test permission grants and role assignments; rotate any credential confirmed exposed.
9. Verify the Claims API rejects Graph-audience tokens and tokens missing the required `scp`/`roles` values.
10. Verify Reader `GET` succeeds, Reader approval fails, Reviewer approval succeeds with valid permissions and fresh tokens.
11. Review root cause: bad registration setting, improper consent, incorrect role assignment, API bug or credential handling.
12. Record business impact, owner sign-off, remaining risks and preventive control changes.

```mermaid
flowchart TD
    A[SOC detects suspicious app event] --> B[Collect IDs, logs, grants and credential metadata]
    B --> C{Confirmed unauthorized access?}
    C -->|Yes| D[Contain test app and revoke bad grants]
    C -->|No| E[Investigate false positive and app behavior]
    D --> F[Repair API authorization and rotate exposed credential]
    E --> F
    F --> G[Retest scopes, audiences, roles and sign-in]
    G --> H{Positive and negative tests pass?}
    H -->|No| F
    H -->|Yes| I[Close incident with owners and evidence]
```

**Business narrative for evangelism:** NMHFS replaces opaque shared credentials and overbroad OAuth permissions with measurable, independently reviewable controls for every application identity.

---

## 📸 Evidence and acceptance matrix

| Lab | Evidence IDs | Required proof | Status |
|---|---|---|---|
| 01 | E01–E03 | Approved app identity plan, scope and threat model | ☐ Not run |
| 02 | E04–E06 | Two registrations, owners, object mapping | ☐ Not run |
| 03 | E07–E10 | OIDC sign-in, redirect denial, credential hygiene | ☐ Not run |
| 04 | E11–E14 | Scopes, consent, API 200/401/403 | ☐ Not run |
| 05 | E15–E18 | App roles, assignments, authorization denial | ☐ Not run |
| Capstone | C01–C05 | Investigation, containment, recovery and sign-off | ☐ Not run |

### Evidence template

```yaml
lab: LAB-05
change_id: NMHFS-LAB-005
business_owner: Julien Moreau (fictional)
identity_architect: Meghna Iyer (fictional)
tenant_id: REDACTED
application_ids: REDACTED
positive_test: NOT_EXECUTED
negative_test: NOT_EXECUTED
audit_reference: PENDING
screenshots: PENDING
rollback_status: NOT_EXECUTED
```

### Definition of done

- [ ] Architecture and owner decision documented.
- [ ] Registration configuration matches approved audience and platform.
- [ ] Sensitive permissions have an explicit owner and consent decision.
- [ ] Actual sample app and protected API are running, not just configured in portal.
- [ ] Valid token for correct audience accepted; wrong-audience token rejected.
- [ ] Reader denied approval; Reviewer allowed only with correct authorization.
- [ ] Audit evidence and negative tests captured with secrets redacted.
- [ ] Cleanup or operational handover documented.

---

## 🎙️ Architect and evangelist questions

**Q1. When is a single-tenant app preferable?**  
**Model answer:** When only workforce identities from the organization's tenant need the app. Multitenant is an explicit product and trust decision, not a convenience default.

**Q2. App registration versus service principal?**  
**Model answer:** The registration defines the application; the service principal is the application identity instance in a tenant used for local assignments and permissions.

**Q3. Why should a client and protected API have separate registrations?**  
**Model answer:** They have different token audiences, permission surfaces, owners and lifecycle responsibilities.

**Q4. What is the best identity for an Azure-hosted daemon?**  
**Model answer:** Prefer a managed identity where supported, otherwise evaluate workload identity federation or certificate-based client authentication.

**Q5. Why avoid implicit grant?**  
**Model answer:** Modern authorization-code flows with appropriate client protections are preferred for supported applications; implicit grant is a legacy pattern.

**Q6. What is a redirect URI mismatch?**  
**Model answer:** The callback used in the authorization request does not match a URI registered for the client, so the identity platform rejects it.

**Q7. Can an ID token authorize access to a custom API?**  
**Model answer:** No. The API must receive and validate an access token issued for that API and enforce its permissions.

**Q8. Delegated versus application permission?**  
**Model answer:** Delegated permission is used by an app acting for a signed-in user; application permission authorizes app-only access without that user context.

**Q9. Why is `Directory.ReadWrite.All` inappropriate for a display-name lookup?**  
**Model answer:** It grants a much broader directory modification capability than the stated need; use the minimal scope required by the actual application.

**Q10. What is an Application ID URI?**  
**Model answer:** The identifier of a protected API resource, used to form scope identifiers and distinguish the resource audience.

**Q11. Are app roles the same as Entra directory roles?**  
**Model answer:** No. App roles represent permissions or business functions inside an application; directory roles govern administrative operations in Entra.

**Q12. Does adding a role automatically protect the endpoint?**  
**Model answer:** No. The API must validate the token and enforce role and/or scope checks for each protected operation.

**Q13. Why might a role claim be missing?**  
**Model answer:** Wrong token audience, incorrect service principal assignment, wrong flow, or token refresh timing. Check the actual access token and registration relationship.

**Q14. What does a 401 versus 403 mean in the API lab?**  
**Model answer:** 401 indicates the request was not authenticated successfully; 403 indicates an authenticated caller is not authorized for the operation.

**Q15. How do you handle certificate expiry?**  
**Model answer:** Maintain owner, expiry monitoring, overlap/rotation process, validation and rollback. Avoid embedding credentials in code.

**Q16. What does admin consent actually approve?**  
**Model answer:** The application permissions requested against protected resources; it is not proof that every API operation is properly authorized in application code.

**Q17. What is the risk of a shared service user?**  
**Model answer:** Poor attribution, unnecessary user permissions and credential exposure. Prefer workload identities for unattended access.

**Q18. Why inspect both audit and sign-in logs?**  
**Model answer:** Audit logs show configuration changes; sign-in records help investigate authentication activity and failures.

**Q19. What should be included in a production app registration review?**  
**Model answer:** Audience, owners, redirects, platform, credentials, permissions, consent, app roles, token validation, monitoring, renewal and deletion controls.

**Q20. What is the executive value of app-registration governance?**  
**Model answer:** Lower credential and permission risk, accountable application ownership, reduced incident blast radius and auditable authorization decisions.

---

## 🧹 Cleanup and handover

1. Export redacted evidence and approved change records.
2. Remove temporary API consent grants after verifying no shared application depends on them.
3. Delete development-only credentials and stop local sample processes.
4. Remove test app role assignments and test group memberships.
5. Delete `LAB-Claims-Web`, `LAB-Claims-API` and any optional `LAB-Claims-Automation` registration only after confirming no other lab depends on them.
6. Check for remaining service principals and permission grants; remove only lab-owned artifacts.
7. Delete lab groups and users, preserving anonymized evidence.
8. Confirm no sensitive values were committed to GitHub or stored in screenshot metadata.
9. Deliver a production-readiness checklist covering owners, certificates, permissions, role tests, monitoring and change management.

### Suggested GitHub repository structure

```text
SC300-App-Registrations/
├── README.md
├── evidence/
│   ├── lab-01/
│   ├── lab-02/
│   ├── lab-03/
│   ├── lab-04/
│   ├── lab-05/
│   └── capstone/
├── diagrams/
├── templates/
│   ├── registration-decision-record.md
│   ├── permissions-matrix.md
│   └── credential-rotation-plan.md
└── lessons-learned.md
```

---

## 🔗 Official Microsoft references

1. **[R01]** [SC-300 study guide, October 28, 2026 skills](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)
2. **[R02]** [Register an application in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app)
3. **[R03]** [Application and service principal objects](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals)
4. **[R04]** [ASP.NET Core web app authentication tutorial](https://learn.microsoft.com/en-us/entra/identity-platform/tutorial-web-app-dotnet-prepare-app)
5. **[R05]** [Sign in users with a sample web app](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-web-app-sign-in)
6. **[R06]** [Configure redirect URIs](https://learn.microsoft.com/en-us/entra/identity-platform/reply-url)
7. **[R07]** [Protect a web API](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-protected-web-api-overview)
8. **[R08]** [Expose a web API](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-configure-app-expose-web-apis)
9. **[R09]** [Configure an app to access a web API](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-configure-app-access-web-apis)
10. **[R10]** [App roles and role claims](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
11. **[R11]** [Permissions and consent overview](https://learn.microsoft.com/en-us/entra/identity-platform/permissions-consent-overview)
12. **[R12]** [Microsoft Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference)
13. **[R13]** [Admin consent workflow](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-admin-consent-workflow)
14. **[R14]** [Configure user consent](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-user-consent)
15. **[R15]** [Client credentials flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow)
16. **[R16]** [Authorization code flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow)
17. **[R17]** [Certificates and secrets for app credentials](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials)
18. **[R18]** [Workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
19. **[R19]** [Managed identities overview](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
20. **[R20]** [Microsoft Entra sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)
21. **[R21]** [Microsoft Entra audit logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs)
22. **[R22]** [Application management documentation](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/)
23. **[R23]** [Microsoft identity platform security best practices](https://learn.microsoft.com/en-us/entra/identity-platform/secure-least-privileged-access)
24. **[R24]** [Application registration permissions](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/custom-available-permissions)
25. **[R25]** [Establish applications in the Entra ecosystem](https://learn.microsoft.com/en-us/entra/architecture/establish-applications)

---

## ✅ Portfolio completion statement

**Coverage:** All **five** requested action areas under **Plan and implement workload identities (20–25%)** for the SC-300 skills baseline **October 28, 2026**.  
**Level:** SC-300 implementation, SC-100 architect reasoning and Security Evangelist communication.  
**Status:** **Lab manual prepared.** Live tenant execution, sample application coding, API validation and screenshot evidence remain to be completed by the learner.

> *The identity architecture is not complete when an application receives a client ID. It is complete when the right tokens reach the right resources, the API enforces the right permissions, credentials are governable and every exception is observable.*
