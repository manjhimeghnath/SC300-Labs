# 🛡️ SC-300 | Enterprise Identity & Access Architecture

[![Exam](https://img.shields.io/badge/Microsoft-SC--300-0078D4?logo=microsoft)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)
![Blueprint](https://img.shields.io/badge/Blueprint-28_Oct_2026-0A7956)
![Environment](https://img.shields.io/badge/Environment-Fictional_sandbox-8A2BE2)
![Safety](https://img.shields.io/badge/Changes-Approval_gated-red)
![Evidence](https://img.shields.io/badge/Evidence-Required-orange)

> **A practitioner portfolio and customer-ready reference architecture, not a claim of an earned credential or a deployed solution.** All identities, domains, constraints, and sample outcomes involving **SantéHorizon Groupe** are fictional. The labs are executable *in an appropriately licensed test tenant* after the documented preflight, but do not claim to have been run. Record actual results in the evidence templates.

**Baseline:** [Microsoft Learn SC-300 study guide, skills measured as of 28 October 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300). This README intentionally freezes its **scope** to that date; check the live documentation and portal before execution. **Source discrepancy:** the guide's *skills at a glance* calls authentication/access **25–30%**, while its detailed domain heading says **20–25%**. This repository quotes the at-a-glance weights and flags the discrepancy rather than manufacturing a correction.

## Executive / pre-sales view

**Proposition:** Turn identity from a high-friction shared dependency into an auditable control plane for a Paris-to-Bengaluru carve-out: reduce standing privilege; stage adaptive, phishing-resistant sign-ins; govern guest and application access with expiry; and make administrators able to demonstrate exactly **who had access, why, when, and to which resource**.

| Buyer concern | Architectural response | Evidence / acceptance measure | Commercial consideration |
|---|---|---|---|
| Carve-out without interruption | Two-tenant migration waves, dual-running access paths, app-by-app cutover gates | User journey tests, rollback execution record, app owner sign-off | Parallel tenancy and migration effort |
| Patient and financial data exposure | Least-privilege scopes, Conditional Access, privileged access, app consent governance | CA what-if + sign-in tests, role and consent snapshots | P1/P2/Governance and app-control eligibility |
| External partners retaining access | B2B cross-tenant settings, access packages, reviews, expiry | Guest sponsor and review decisions | Governance licensing and owner time |
| Service-credential sprawl | Managed identity or explicit OIDC federation in supported workloads | Credential inventory and token-exchange test | Integration/refactoring costs |
| Audit/data sovereignty | Restricted diagnostic export, regional workspace selection, retention schedule | Data flow inventory, legal approval, audit evidence | Log ingestion, retention and residency assessment |

**No guaranteed metrics:** Baseline and target values are to be signed off by the CISO and control owners. Track `% eligible privileged assignments`, `stale guests remediated`, `expired secrets`, `CA policy sign-in impact`, `app owner attestation coverage`, `access request lead time`, and `failed sign-in rate` before/after each wave.

## 1. Fictional customer: SantéHorizon Groupe

- **Business:** Franco-Indian healthcare and financial-services conglomerate; **headquarters Paris**, engineering and operations **Bengaluru**.
- **Change:** Regulated group separation into *RemainCo* and *NewCo*, preserving continuity for clinical scheduling, claims, and treasury workflows while modernizing cloud authentication.
- **Hypothetical namespaces:** `santehorizon.example`, `newco.santehorizon.example` (illustrations only, **not claimed verified**). Use tenant-owned verified domains in the lab, not these sample names.
- **Production assumptions requiring discovery:** AD forest trusts, application auth protocols, sync topology, identity source of authority, device estate, licensing, issuer/subject semantics, data flow and legal basis. **Never presume GDPR compliance from an Azure region alone.** Legal and privacy teams approve applicable residency, transfers, retention and access arrangements.

### Personas and decision rights

| Persona | Accountable decision | Lab expectation |
|---|---|---|
| **CISO, Paris** | Risk appetite, emergency access, cross-border data handling and go/no-go | Approves ring progression and audit acceptance |
| **Principal IAM Architect** | Tenant boundaries, identity authority, trust, ADRs and rollback | Models role scopes and validates permissions |
| **SOC Lead, Bengaluru** | Sign-in/consent/privilege monitoring and incident response | Correlates AuditLogs with SigninLogs and workload logs |
| **App Owner, Paris/Bengaluru** | SAML/OIDC dependencies, RTO/RPO, test users, app cutover | Signs off user journeys and entitlement roster |
| **Helpdesk L2, Bengaluru** | Enrollment support, TAP issuance per policy, recovery escalations | Tests support runbook without unnecessary admin rights |

### Identity, app and network boundaries

```mermaid
flowchart LR
  subgraph P[Paris / legacy estate]
    AD[AD DS / DNS / domain controllers]
    ADFS[Legacy AD FS / SAML federation]
    APP[Clinical and finance apps]
  end
  subgraph B[Bengaluru hub]
    USERS[Workstations and engineers]
    SCIM[HR / SaaS IGA source]
  end
  subgraph R[RemainCo tenant]
    SYNC[Entra Connect Sync or Cloud Sync<br/>chosen after compatibility testing]
    ID[Microsoft Entra ID]
    CA[Auth methods / Conditional Access / PIM]
    GOV[Access reviews / Entitlement mgmt]
    LOG[Diagnostic logs]
  end
  subgraph N[NewCo tenant potential target]
    NID[NewCo Entra ID]
    NAPP[NewCo SaaS / apps]
  end
  AD --> SYNC --> ID
  ADFS --> APP
  USERS -->|trusted network / public Internet| ID
  SCIM -->|approved authoritative attributes and SCIM flows| ID
  ID --> CA
  ID --> GOV
  ID --> LOG
  ID <-->|B2B / cross-tenant rules<br/>not automatic domain transfer| NID
  NID --> NAPP
  ID -->|SAML / OIDC / app proxy as appropriate| APP
```

**Trust model:** Private IP reachability is not identity trust. Document every federation certificate, application audience, redirect URI, claim mapping, SCIM connector, directory sync filtering rule and cross-tenant inbound/outbound policy. No silent move of SIDs, application object IDs, licenses or token sessions between tenants. Central IGA and Entra Governance may **coexist**, but specify precisely which system owns joiner/mover/leaver intent, approvals and downstream provisioning to avoid feedback loops.

```mermaid
sequenceDiagram
  actor Employee
  participant Device
  participant Entra as Entra ID
  participant CA as Conditional Access
  participant App as Enterprise application
  participant Logs as Sign-in / audit telemetry
  Employee->>Device: Request protected app
  Device->>Entra: Authenticate and request token
  Entra->>CA: Evaluate targeted policies and context
  alt All applicable controls satisfied
    CA-->>Entra: Allow
    Entra-->>Device: App-scoped token
    Device->>App: Token / assertion
    App-->>Employee: Authorized application session
  else Required controls not satisfied
    CA-->>Entra: Challenge or block
    Entra-->>Employee: Registration / remediation / denied
  end
  Entra-->>Logs: Sign-in record and CA outcome
```

### Legacy failure → modern solution and safety trade-offs

| Legacy failure / adversary opportunity | Diagnosis & Entra-facing control | Trade-off / dependency | Rollback / compensating control |
|---|---|---|---|
| **Token replay / session theft** | Phishing-resistant methods, CA session controls, supported continuous access evaluation; investigate anomalous sign-ins | Existing app tokens and session semantics vary; **MFA alone does not eliminate token theft** | Roll back *new targeted* policy and revoke sessions during incident response; retain detection |
| **Standing Global Administrator** | PIM eligible scoped roles, separate admin accounts, emergency access accounts, role access reviews | P2/Governance entitlement and approval availability | Restore documented pre-approved eligible/active assignment through emergency path; audit every action |
| **Shadow OAuth grants** | Restrict user consent; admin consent workflow; app permission reviews and Defender for Cloud Apps OAuth assessment | App interruption if permissions removed prematurely | Reinstate previously recorded verified grants only after app-owner approval |
| **Over-provisioned B2B guests** | External collaboration restrictions, cross-tenant access policies, access packages, sponsor reviews and expiry | External partner onboarding overhead; external-user billing/model must be checked | Restore documented guest entitlement *only as a temporary exception* |
| **Orphaned service principals / secrets** | Inventory owners, permissions and sign-in activity; rehome supported jobs to managed identity or federation; remove stale credentials | Some legacy tooling cannot federate; dependencies may be undocumented | Reenable documented app credential or revert workload deploy in approved incident plan; never store raw secret in Git |
| **AD FS outage and sync ambiguity** | Compare Connect Sync/Cloud Sync, staged authentication migration, health monitoring | Authentication cutover and source-of-authority complexity | Re-enable tested prior routing/configuration during agreed change window; check cached sessions |

## 2. Exam blueprint & coverage contract

The following **four domains** and percentages are taken from the Microsoft study guide's at-a-glance section. Each domain gets a full six-part lab below. The matrix names *every published sub-skill cluster* and identifies supplemental validation so one demonstration is not falsely equated to total practical mastery.

| SC-300 domain (28 Oct 2026) | Guide weight | Published sub-skill clusters | Principal lab / further evidence |
|---|---:|---|---|
| **Implement and manage user identities** | 20–25% | Tenant and roles/AUs/domains/branding/settings; users/groups/custom attributes/bulk/device/licensing; external users/cross-tenant sync/SAML-WS-Fed IdPs; hybrid Connect Sync/Cloud Sync/PHS/PTA/SSO/AD FS migration/Connect Health | **LAB-01** user + group + B2B baseline; complementary design checks below |
| **Implement authentication and access management** | 25–30%* | Authentication methods/TAP/Authenticator/FIDO2/CBA/SSPR/WHfB/password protection/Entra Kerberos/revoke sessions; CA assignments/grants/sessions/CAE/auth context/protected actions/templates; ID Protection risk and registration campaigns incl. workloads; Global Secure Access client/Private Access/Internet Access/Microsoft 365 profile | **LAB-02** report-only CA with phishing-resistant roadmap; additional validation checklist |
| **Plan and implement workload identities** | 20–25% | Managed identities and Azure resources; enterprise apps/SaaS/App Proxy/assignments/consent/app collections; app registrations/auth/API permissions/app roles; Defender for Cloud Apps discovery, connected apps, CA app control, OAuth and session policies/catalog | **LAB-03** federation; supplemental workload and app checks |
| **Plan and automate identity governance** | 20–25% | Entitlement catalogs/packages/requests/ToU/external lifecycle/connected orgs; access reviews; PIM for Entra/Azure/Groups, approvals/emergency access/audits; logs, diagnostics, KQL | **LAB-04** access package + review evidence; supplemental PIM/monitoring checklist |

\* **Published inconsistency:** the authentication domain's detailed heading gives **20–25%**. Do not normalize the four weights to 100% or infer an unofficial replacement. See [the guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300).

<details><summary><strong>Supplemental skill validation register (required before claiming broad mastery)</strong></summary>

**User identities:** [ ] Built-in/custom roles and effective roles; [ ] administrative units scope; [ ] verified domains and branding; [ ] tenant/group/device settings; [ ] custom security attributes and bulk lifecycle; [ ] joins/registration and group-based license checks; [ ] B2B invitation, external IdP, cross-tenant inbound/outbound restrictions and synchronization; [ ] Connect Sync vs Cloud Sync feature matrix and agent health; [ ] PHS/PTA/SSO; [ ] staged AD FS migration with rollback. Include actual UI screenshots, role permission snapshot and change ticket.

**Authentication/access:** [ ] Passkey/FIDO2 registration, TAP, Authenticator, CBA; [ ] SSPR and password protection; [ ] Windows Hello for Business and Entra Kerberos; [ ] MFA methods policies/registration campaign; [ ] account disable + session revocation; [ ] CA auth contexts, protected actions, session controls, device restrictions, CAE and templates; [ ] user/sign-in/workload risk response; [ ] GSA client, Private Access, Internet Access and M365 traffic profile pilot. Classify each *executed*, *design-only* or *license-blocked*.

**Workload:** [ ] Managed identity assignment and resource access; [ ] service principal vs managed service account selection; [ ] SAML/OIDC SaaS SSO and application provisioning; [ ] Entra Application Proxy lab; [ ] assignment, app roles, collections and admin consent workflow; [ ] app registration authentication/API permission least privilege; [ ] Defender for Cloud Apps discovery, connected apps, OAuth governance, access/session controls and cloud catalog. Record whether the underlying licensed product is provisioned.

**Governance:** [ ] ToU and connected organizations; [ ] time-bound guest package; [ ] review owner action, outcome and access removal; [ ] Entra/Azure PIM eligibility + approvals, PIM for Groups and emergency access; [ ] sign-in/audit/provisioning log collection, diagnostic destinations (workspace, storage, Event Hubs) and KQL hunting. No screenshots with patient data or secrets.

</details>

## 3. Reproducibility, governance & lab safety

**Execution boundary:** all changes inside a **dedicated lab tenant or isolated approved pilot group**, never in an unreviewed production tenant. Use change ticket, CAB-approved rollback owner, test account, emergency access accounts with monitored exception and actual Graph permission consent. Keep a sanitized pre/post snapshot (object IDs masked outside the secure evidence store). Protect recovery accounts with a separate procedure; **do not experiment on all administrators**.

**Preflight ledger (fill in before labs):**

| Check | Required evidence |
|---|---|
| Right tenant & verified UPN domain | `Get-MgContext`; `Get-MgOrganization`; tenant screenshot |
| Role & PIM activation | Role > eligible assignment > Activate; save time-boxed activation reference |
| Licenses / product footprint | Entra tenant license inventory + [official licensing fundamentals](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals); do not assume trial/provisioned feature |
| Microsoft Graph PowerShell | `Get-Module Microsoft.Graph* -ListAvailable`; `Get-Command Connect-MgGraph`; inspect loaded module version |
| Azure CLI | `az version`; `az login --tenant <TENANT_ID>` for Azure-resource/REST examples |
| Microsoft Graph API | Check `v1.0` API reference and Graph Explorer; **do not silently substitute `/beta`** |
| Logs | Diagnostic exports for `AuditLogs`, `SigninLogs` and service principal logs to an authorized workspace; verify samples exist before running KQL |
| Reversal | Snapshot user/group/policy/app/catalog identifiers, assigned permissions, and existing policy states; signed change window |

```powershell
# Shared read-only preflight. Do not paste access tokens or sensitive output in a public issue.
Install-Module Microsoft.Graph -Scope CurrentUser  # If not already installed (review package source)
Connect-MgGraph -Scopes 'Organization.Read.All','User.Read.All','Group.Read.All'
Get-MgContext | Select-Object TenantId,Account,Scopes
Get-MgOrganization | Select-Object Id,DisplayName,VerifiedDomains
Get-Command Get-MgUser,Invoke-MgGraphRequest | Select-Object Name,Source,Version
```

**Evidence standard:** `timestamp UTC | tenant alias | lab | ticket | acting role | object ID | before | after | command/API version | source log correlation ID | expected vs observed | rollback test | reviewer`.

---

## LAB-01 | User & external identity lifecycle (Domain 1)

### 1. Objective & Exam Mapping

Create one **cloud-only test user** and one **assigned security group**, grant group membership, invite a **consenting test partner** as a B2B guest, and verify objects and audit trails. Covers users, groups, bulk automation pattern and external identities; *does not* implement hybrid sync or real cross-tenant provisioning.

### 2. Threat / Business Problem Addressed

Carve-out joiners receive untracked accounts while partner guest access persists without a sponsor. An explicit account/group baseline establishes ownership before automation.

### 3. Prerequisites & Required Roles/Licenses

- A work/school **Entra test tenant**, verified test UPN domain and three approved test identity names; no genuine PHI/PII.
- **User Administrator** for internal user management; required permission for group administration depends on group role and configuration; **Guest Inviter** for invitation if allowed by tenant collaboration policy. Use PIM eligible activation when configured.
- No specific premium subscription claimed for simple local user/group creation; verify B2B restrictions, external identity billing and tenant policy separately. For Graph, consent delegated `User.ReadWrite.All`, `Group.ReadWrite.All`, `User.Invite.All` only for the corresponding tasks. Review [create users](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users) and [Graph user create](https://learn.microsoft.com/en-us/graph/api/user-post-users?view=graph-rest-1.0).

### 4. Step-by-Step Execution

**Portal:** `entra.microsoft.com` → **Entra ID > Users > New user > Create new user**. Set UPN to a valid lab domain, display name `SHG-LAB-Joiner`, force password change, **Review + create / Create** according to current UI. Next, use **Entra ID > Groups > New group**, choose **Security**, `SHG-LAB-Claims`, **Assigned** membership and **Create**; open group → **Members > Add members**, choose the joiner. For guest, **Entra ID > Users > New user > Invite external user**, enter an explicitly consenting partner test address, send invitation, and record redemption status. Capture pre/post counts. [Microsoft user tutorial](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal-assign-users).

**Microsoft Graph PowerShell equivalent (replace placeholders):**

```powershell
Connect-MgGraph -Scopes 'User.ReadWrite.All','Group.ReadWrite.All','User.Invite.All'
$upn = 'shg-lab-joiner@YOUR_VERIFIED_TENANT_DOMAIN'
# Prompt securely; never store plaintext in repository or shell history.
$secret = Read-Host 'Lab temporary password' -AsSecureString
$plain = [System.Net.NetworkCredential]::new('', $secret).Password
try {
  $user = New-MgUser -AccountEnabled:$true -DisplayName 'SHG-LAB-Joiner' `
    -MailNickname 'shglabjoiner' -UserPrincipalName $upn `
    -PasswordProfile @{ Password=$plain; ForceChangePasswordNextSignIn=$true }
} finally { Remove-Variable plain -ErrorAction SilentlyContinue }
$grp = New-MgGroup -DisplayName 'SHG-LAB-Claims' -MailEnabled:$false `
  -MailNickname 'shglabclaims' -SecurityEnabled:$true
New-MgGroupMemberByRef -GroupId $grp.Id -BodyParameter @{
  '@odata.id' = "https://graph.microsoft.com/v1.0/directoryObjects/$($user.Id)"
}
# B2B invitation: change recipient and receipt policy; this sends an invitation.
$guest = New-MgInvitation -InvitedUserEmailAddress 'consenting.partner@REAL_TEST_DOMAIN' `
  -InviteRedirectUrl 'https://myapps.microsoft.com' -SendInvitationMessage:$true
$user.Id,$grp.Id,$guest.InvitedUser.Id
```

**Azure CLI / REST alternative** (Microsoft Graph is source of truth; `az ad` subcommands don't cover all invitation scenarios):

```bash
az login --tenant TENANT_GUID
az rest --method GET --url 'https://graph.microsoft.com/v1.0/users?$top=5&$select=id,displayName,userPrincipalName'
# For POST /users, POST /groups, POST /invitations use the exact Graph v1.0
# request bodies from linked API references and a dedicated approved JSON file.
# Validate `az rest -h` and the Graph permission model before any POST.
```

### 5. Expected Output & Verification

```powershell
Get-MgUser -UserId $user.Id -Property Id,DisplayName,UserPrincipalName,UserType |
  Select-Object Id,DisplayName,UserPrincipalName,UserType
Get-MgGroupMember -GroupId $grp.Id | Where-Object Id -eq $user.Id
Get-MgUser -UserId $guest.InvitedUser.Id -Property Id,UserType,ExternalUserState |
  Select-Object Id,UserType,ExternalUserState
```

Expected: internal user exists, group includes its object ID, invited identity has Guest type where the tenant policy creates it; **redeemed status requires an actual partner redemption**. Query `AuditLogs` by time and actor for create/invite/member changes, not an assumed exact event string. Record timestamps and observed operation names. `SigninLogs` appears only after an actual test sign-in and proper export.

### 6. Failure Modes, Troubleshooting & Cleanup/Rollback

- **UPN failure:** domain must be verified; check federation-specific `onPremisesImmutableId` requirement. **403:** inspect PIM activation, Graph consent and role scope. **Guest invitation blocked:** check external collaboration/cross-tenant restrictions and consented email; don't bypass policy.
- First remove lab membership/invitation as policy allows, then delete **only** recorded lab group/user/guest after verifying no dependent assignment. Prefer portal review; PowerShell `Remove-MgGroup -GroupId $grp.Id`, `Remove-MgUser -UserId $user.Id` and relevant guest ID require explicit object-ID confirmation. Restore accidental user deletion only through approved recovery workflow.
- **Capture:** `evidence/LAB-01/01-create-user.png`, `02-group-membership.png`, `03-guest-state.png`, `audit.csv` (placeholders; not generated).

---

## LAB-02 | Report-only Conditional Access & strong authentication (Domain 2)

### 1. Objective & Exam Mapping

Design and test a **pilot-only** user Conditional Access policy requiring MFA for one test cloud app, observe report-only evaluations and gated enforcement. Map to CA planning, grants, enable/test/troubleshoot, authentication strengths roadmap, ID Protection / Global Secure Access adjacent requirements.

### 2. Threat / Business Problem Addressed

Phishing, legacy sign-ins and token/session abuse threaten patient and finance systems. A staged policy avoids company-wide lockouts while establishing reliable enforcement evidence.

### 3. Prerequisites & Required Roles/Licenses

- Entra ID **P1 (or eligible P2)** with Conditional Access; **Conditional Access Administrator** activated via PIM where applicable, and approved test app/resource and group.
- Two approved emergency-access accounts **excluded** from this pilot and monitored; pilot user has a functioning MFA method. Log Analytics is optional for testing portal sign-in details, required for KQL.
- If requiring **phishing-resistant authentication strength** instead of generic MFA, verify every test user's supported method/enrollment and any B2B home-tenant constraints. Check actual grant options before method migration. [Require MFA guide](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-mfa-strength).

### 4. Step-by-Step Execution

1. In **Entra ID > Conditional Access > Policies > New policy**, name `SHG-LAB-CA-Pilot-MFA`. Select **Users or workload identities > Include > Select users and groups**, the **one pilot group** only; exclude documented emergency accounts. **Target resources > Resources / Cloud apps > Select resources** and pick the controlled test app. Under **Access controls > Grant**, choose **Grant access > Require multifactor authentication**. Set **Enable policy = Report-only**, create. Do *not* set `All users` / `All cloud apps` for this experiment. [Portal guide](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-azure-mfa).
2. Open **Entra ID > Conditional Access > Policies > What If**, enter pilot user, target application, device platform and client app; run scenario for targeted and non-targeted users. [What If](https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool).
3. Perform real interactive pilot sign-ins; inspect **Entra ID > Monitoring & health > Sign-in logs > select record > Conditional Access / Report-only** results. **Report-only is not enforcement**. Capture failures and user actions. [Report-only semantics](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only).
4. Approve enforcement only after exit criteria: break-glass validated, expected policy targets, application dependencies and helpdesk readiness signed off. Change state to **On** for **the pilot group only**, retest. Restore to **Report-only** immediately if access regression exceeds the approved stop threshold.

**Graph PowerShell / Graph REST equivalent:** use the documented v1.0 policy endpoint and a minimal scoped body; replace IDs and **inspect JSON before POST**.

```powershell
Connect-MgGraph -Scopes 'Policy.Read.All','Policy.ReadWrite.ConditionalAccess'
$body = @{
  displayName = 'SHG-LAB-CA-Pilot-MFA'
  state = 'enabledForReportingButNotEnforced'
  conditions = @{
    users = @{ includeGroups = @('PILOT_GROUP_OBJECT_ID'); excludeUsers = @('EMERGENCY_ACCOUNT_OBJECT_ID') }
    applications = @{ includeApplications = @('LAB_APP_CLIENT_ID') }
  }
  grantControls = @{ operator = 'OR'; builtInControls = @('mfa') }
} | ConvertTo-Json -Depth 12
# Approval gate: print and inspect tenant/group/app IDs before uncommenting:
$body
# $policy = Invoke-MgGraphRequest -Method POST `
#   -Uri 'https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies' `
#   -Body $body -ContentType 'application/json'
Invoke-MgGraphRequest -Method GET -Uri 'https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies' |
  Select-Object -ExpandProperty value | Select-Object id,displayName,state
```

**Azure CLI equivalent (read-only):** `az rest --method GET --url https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies`; for write operations, use reviewed Graph v1.0 endpoint/body, not an assumed native `az` CA command.

### 5. Expected Output & Verification

- Policy `state = enabledForReportingButNotEnforced`, correct **group IDs, app ID, and exclusions**; What If scope matches the plan.
- Sign-in record shows a **report-only result**; after explicitly switching On, an eligible new sign-in meets MFA or is challenged/blocked as actually configured. **Do not interpret existing token reuse as a failed policy**.

```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where UserPrincipalName has 'shg-lab'
| project TimeGenerated, UserPrincipalName, AppDisplayName, ResultType,
          ConditionalAccessStatus, CorrelationId
| order by TimeGenerated desc
```

### 6. Failure Modes, Troubleshooting & Cleanup/Rollback

- **Unsupported target / no evaluation:** check app client ID, group membership, new token acquisition, sign-in log type, report-only status. **MFA failures:** registration and chosen authentication strength. **Device prompt in report-only:** documented platform caveat for compliant-device policies.
- **Rollback:** restore exact prior policy state, or disable/delete only recorded lab policy after security owner approval. Preserve log record and policy JSON in secure evidence. Never disable unrelated baseline policies. Confirm a fresh pilot sign-in works.
- **Capture:** `evidence/LAB-02/01-policy-report-only.png`, `02-what-if.png`, `03-sign-in-CA.png`, `policy-before-after.json` (placeholders).

---

## LAB-03 | Secretless workload authentication by federation (Domain 3)

### 1. Objective & Exam Mapping

Register a **non-privileged test app**, create a narrowly scoped **GitHub Actions OIDC federated credential** and validate token exchange; compare with managed identity and long-lived client secrets. Maps to app registrations, credentials, workload identity choice and monitoring. It does **not** implement production API authorization or Defender for Cloud Apps.

### 2. Threat / Business Problem Addressed

Orphaned service principals and long-lived secrets are high-value targets; deployment pipelines need auditable short-lived access without passwords in code.

### 3. Prerequisites & Required Roles/Licenses

- Approved **test GitHub organization/repository** and exact branch or environment; an Entra app registration; an app **owner** or appropriate **Application Administrator / Cloud Application Administrator** elevated per policy.
- Azure subscription only if testing access to an Azure resource; Azure RBAC assigned **separately** at the narrow resource scope. Do not assign arbitrary `Contributor` subscription rights. Verify workload-ID CA/risk licensing separately if adopting those features.
- GitHub Actions OIDC job permissions configured by repository owner; inspect exact branch, repo, environment, issuer, subject and audience from the official [federation trust guide](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust).

### 4. Step-by-Step Execution

1. `entra.microsoft.com` → **Entra ID > App registrations > New registration**. Name `SHG-LAB-Deploy-Federated`, select **single tenant**, register; record **Application (client) ID**, **Directory (tenant) ID**, app **Object ID**. Do not add API permissions or credentials unrelated to the lab.
2. Open **App registrations > SHG-LAB-Deploy-Federated > Certificates & secrets > Federated credentials > Add credential**. Choose **GitHub actions deploying Azure resources**, enter exact GitHub **organization**, **repository**, **Branch `main`** (or approved Environment), name `shg-lab-main`; inspect auto-populated issuer/subject/audience, select **Add**.
3. In the test repository, create a GitHub Actions workflow restricted to approved branch/environment; assign `permissions: { contents: read, id-token: write }`; use Azure login with tenant/client/subscription IDs stored as **nonsecret configuration**, not a client secret. For any access to an Azure resource, grant the identity only the exact minimal Azure RBAC required and separately test denied access outside scope. **Do not run an Azure deployment simply to validate identity**.
4. Trigger the pipeline via approved test run; observe token exchange authentication. Follow the supported [GitHub Actions federation documentation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust) for matching subject and audience. Record run ID and observed outcome, never tokens.

**Graph PowerShell structural equivalent (v1.0 REST, no invented cmdlet):**

```powershell
Connect-MgGraph -Scopes 'Application.ReadWrite.All'
$app = Get-MgApplication -Filter "displayName eq 'SHG-LAB-Deploy-Federated'"
$app | Select-Object Id,AppId,DisplayName
# Read consented app's documented OIDC trust bindings:
$uri = "https://graph.microsoft.com/v1.0/applications/$($app.Id)/federatedIdentityCredentials"
Invoke-MgGraphRequest -Method GET -Uri $uri
# For creation through Graph, use POST to this endpoint with name, issuer,
# subject, audiences exactly matching the IdP; review JSON against v1.0 API.
```

**Azure CLI equivalent (verified REST route):**

```bash
az login --tenant TENANT_GUID
az rest --method GET --url 'https://graph.microsoft.com/v1.0/applications/APP_OBJECT_ID/federatedIdentityCredentials'
# For CLI creation, validate `az ad app federated-credential -h` against
# installed CLI and Microsoft Learn before attempting a write.
```

### 5. Expected Output & Verification

- One recorded app object and one matching federated credential (`issuer` / `subject` / `audiences`). No new client secret. Successful action run obtains identity without static credential; **granting an Azure resource role is distinct from authentication**.
- Under **Entra ID > Monitoring & health > Sign-in logs > Service principal sign-ins** find application sign-in; correlate timestamp, app ID, credential type and GitHub run. Export corresponding table if KQL is required:

```kusto
AADServicePrincipalSignInLogs
| where TimeGenerated > ago(7d)
| where AppId == 'LAB_APP_CLIENT_ID'
| project TimeGenerated, ServicePrincipalName, AppId, ClientCredentialType,
          FederatedCredentialId, ResultType, IPAddress, CorrelationId
| order by TimeGenerated desc
```

### 6. Failure Modes, Troubleshooting & Cleanup/Rollback

- Token exchange fails: **issuer/subject/audience are exact-match values**. Compare branch vs environment subject, casing, audience and job's `id-token: write`. `403` on resource calls: token exchange may work but RBAC/API application permissions may be insufficient. No logs: check correct sign-in category/export.
- Disable test workflow, remove granted test RBAC permissions, delete recorded federated credential then **delete only lab app** after confirming no dependents. For production replace secrets via **dual-running/canary**; preserve a time-limited approved fallback until the new path is proven. No public storage of a secret or token.
- **Capture:** `evidence/LAB-03/01-app-overview.png`, `02-federation.png`, `03-signed-run.png`, `04-sp-signin.png` (placeholders).

---

## LAB-04 | Entitlement management & time-bound internal access (Domain 4)

### 1. Objective & Exam Mapping

Create a catalog-friendly **internal pilot** entitlement containing one test security group, user-requested assignment and expiry, then document review/privileged governance extensions. Maps to entitlement catalogs/policies/requests, access reviews, monitoring; PIM is a related separate permission model, not implied by package membership.

### 2. Threat / Business Problem Addressed

Manual group assignments survive carve-out transfers and contractor offboarding. Time-bound requests with owner accountability reduce stale access and produce an attestation trail.

### 3. Prerequisites & Required Roles/Licenses

- **Entra ID Governance or eligible Entra ID P2** entitlements according to tenant terms; **Identity Governance Administrator** or appropriately delegated **Catalog owner/access package manager** for configured resources. Activate via PIM if eligible.
- Existing **lab-only assigned security group** (LAB-01 or dedicated), one member requestor and one separate reviewer; **no production group**. Verify selected license and feature applicability from [entitlement tutorial](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-first) and [licensing](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals).

### 4. Step-by-Step Execution

1. In **ID Governance > Catalogs > New catalog**, name `SHG-LAB-Catalog`; disable external requests for this internal pilot, **Create**. Or use the **General** catalog in the first-run Microsoft tutorial if custom catalog permissions are unavailable. [Catalog steps](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-catalog-create).
2. Open **ID Governance > Entitlement management > Access packages > New access package**. Basics: `SHG-LAB-Claims-30D`, choose the lab catalog; **Resource roles**: add the test group as **Member**; guide may add resource to catalog first. **Requests**: only the designated lab requestor population; optionally approval by separate test owner, set expiration **30 days** in **Lifecycle**. Review + create. [Access package steps](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-create).
3. As the test requestor, open **My Access** and request the package; if approvals were configured, reviewer processes request. Confirm membership assignment and actual `endDateTime` in the resulting assignment/policy. Record both a positive and a disallowed request scenario.
4. **Extension for access reviews:** configure a review of the test resource or package using the tenant's documented review experience; assign a separate reviewer, record decision and apply/remediate decisions according to settings. This step is **conditional on license and review feature availability**; mark `Not executed` rather than inventing a review result. [Access reviews API tutorial](https://learn.microsoft.com/en-us/graph/tutorial-accessreviews-roleassignments).
5. **PIM extension:** an eligible *governance admin* can activate a role at **ID Governance > Privileged Identity Management > My roles** before editing governance policy; log request, approval and deactivation. Package assignment **does not grant PIM eligibility**. [PIM activation](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-activate-role).

**Microsoft Graph PowerShell (read-only equivalence plus creation reference):**

```powershell
Connect-MgGraph -Scopes 'EntitlementManagement.Read.All','Group.Read.All'
Get-MgEntitlementManagementAccessPackageCatalog -All |
  Where-Object DisplayName -eq 'SHG-LAB-Catalog' |
  Select-Object Id,DisplayName
Get-MgEntitlementManagementAccessPackage -All |
  Where-Object DisplayName -eq 'SHG-LAB-Claims-30D' |
  Select-Object Id,DisplayName,CatalogId
# Before mutation, refer to official Graph PowerShell tutorial's sequence:
# catalog -> resource integration -> package -> resource role -> policy -> request.
# No fabricated one-line cmdlet substitutes for these dependencies.
```

**Azure CLI / Graph REST equivalent (read-only):**

```bash
az login --tenant TENANT_GUID
az rest --method GET --url 'https://graph.microsoft.com/v1.0/identityGovernance/entitlementManagement/accessPackages'
# Check delegated permissions, v1.0 object schema, OData paging,
# and the official tutorial before using POST/PATCH.
```

For fully scripted creation, follow [Microsoft's maintained Graph PowerShell entitlement tutorial](https://learn.microsoft.com/en-us/powershell/microsoftgraph/tutorial-entitlement-management?view=graph-powershell-1.0) **step by step**. Its illustrated tutorial uses some **beta cmdlets**; do **not** lift beta-only examples into a production runbook without v1.0 equivalence review.

### 5. Expected Output & Verification

- Catalog contains correct resource; requestor obtains only the selected lab group membership after policy conditions/approvals, with configured expiry. A blocked out-of-scope request stays blocked. Access review status/decisions and access removal are **separate actual evidence**, not automatic claims.
- Capture **ID Governance > Entitlement management > Access packages > [package] > Assignments / Policies** and **Entra ID > Monitoring & health > Audit logs** for request, assignment and change evidence. Use the following schema-tolerant KQL starting point to discover actual event strings:

```kusto
AuditLogs
| where TimeGenerated > ago(7d)
| where LoggedByService has_any ('Entitlement','Governance','Privileged')
    or ActivityDisplayName has_any ('access package','access review','role assignment')
| project TimeGenerated, LoggedByService, ActivityDisplayName, Result,
          InitiatedBy, TargetResources, CorrelationId
| order by TimeGenerated desc
```

### 6. Failure Modes, Troubleshooting & Cleanup/Rollback

- **No catalog resource:** check resource registration, catalog owner permissions, group membership type. **Request not visible:** check catalog enabled, policy audience, created policy, and requestor license/eligibility. **Review not available:** assess prerequisites/feature SKU, do not fabricate portal path. **Expiry not applied:** check assignment end time, workflow provisioning latency and access review **apply results** choice.
- Revoke only lab package assignments first, verify downstream group access removal, then delete package and catalog if no other dependencies, then remove the lab group separately. Retain sanitized audit trail according to approved retention. For a false-positive access removal, add only the **specifically approved** access package assignment back with bounded expiry.
- **Capture:** `evidence/LAB-04/01-catalog.png`, `02-package-policy.png`, `03-assignment.png`, `04-access-review.png`, `audit.csv` (placeholders).

---

## 4. Architecture Decision Records (ADRs)

### ADR-001 | Phishing-resistant authentication over password + push MFA

- **Status:** Proposed, pending app/device usability and licensing proof.
- **Context:** Credential phishing and MFA fatigue in privileged and clinical workflows.
- **Decision:** Pilot built-in **phishing-resistant authentication strength** with FIDO2/passkeys or other supported strong methods for privileged login first; SSPR/TAP recovery guarded by scoped helpdesk process.
- **Alternatives:** broad Authenticator push; certificate-based methods for specific managed cohorts; legacy password auth as short-term exception.
- **Consequences:** enrollment effort, recovery and legacy app constraints. Do not claim immunity to token/session theft. **Rollback:** group-ring CA revert and reviewed recovery path, not removal of audit controls.

### ADR-002 | Conditional Access rings, report-only first

- **Status:** Adopt as default deployment method.
- **Decision:** Ring 0 lab identities → Ring 1 dedicated IT pilot → Ring 2 opt-in business cohort → Ring 3 broadly applicable policy **only after change approval**. Keep emergency access accounts controlled/excluded as per approved policy.
- **Trade-off:** slower rollout versus lower lockout risk. **Exit gates:** What If + real sign-ins, disabled legacy auth inventory, app-owner acceptance, service desk runbook, latency/failure baseline, rollback rehearsal.
- **Rollback:** restore prior policy state and scope from exported JSON; verify new sign-ins and continue monitoring.

### ADR-003 | Managed identity / OIDC federation before client secrets

- **Status:** Preferred, subject to workload compatibility.
- **Decision:** Use **managed identity** for participating Azure workloads; **OIDC federation** for supported non-Azure CI/CD workloads; secrets/certificates only with exception, vault, rotation and documented owner.
- **Trade-off:** provider trust configuration and pipeline constraints. **Rollback:** revert tested workload release, retain narrow temporary credential after security approval; monitor usage and remove after canary success.

### ADR-004 | Separate source of authority per identity lifecycle

- **Status:** Requires joint IGA/HR/Application Owner sign-off.
- **Decision:** Assign HR/IGA as joiner/mover/leaver decision owner where appropriate; Entra as identity enforcement and app entitlement layer; AD DS as authoritative for specifically synchronized legacy attributes until migrated. Explicitly model conflicts, SCIM retries, correlation keys, and reconciliation.
- **Rollback:** pause only malfunctioning provisioning connector, preserve authoritative record, replay reconciled changes after audit. Do not reverse HR records by editing cloud objects.

## 5. Monitoring, KQL & audit hunting field guide

**Prerequisite:** Configure Microsoft Entra **Entra ID > Monitoring & health > Diagnostic settings > Add diagnostic setting**, check appropriate categories, select a **legally approved Log Analytics workspace**, then verify ingestion. Access from **Entra ID > Monitoring & health > Log Analytics**. Verify actual columns with `getschema` and log category sampling; `SigninLogs` (interactive users), `AuditLogs` (directory changes), `AADServicePrincipalSignInLogs` (service principal activity) are **separate** data shapes. [Azure Monitor tutorial](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/tutorial-configure-log-analytics-workspace) · [AuditLogs schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/auditlogs) · [Service principal schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadserviceprincipalsigninlogs).

| Hunt | Query below | Interpretation / boundary |
|---|---|---|
| Human sign-in drift | Q1 | Failed and CA status; not proof of attack |
| Directory privilege/consent change | Q2 | Investigate operation + actor; activity labels observed locally |
| Service principal exceptions | Q3 | Credential type shifts indicate investigation point, not automatic compromise |
| Config / audit drift | Q4 | Cross-check change ticket and pre/post Graph snapshot |

**Q1: Sign-ins that failed or did not satisfy CA**

```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != '0' or ConditionalAccessStatus !~ 'success'
| summarize Events=count(), Users=dcount(UserPrincipalName)
    by AppDisplayName, ConditionalAccessStatus, ResultType
| order by Events desc
```

**Q2: Role assignment and OAuth-related audit trail (broad investigation)**

```kusto
AuditLogs
| where TimeGenerated > ago(7d)
| where ActivityDisplayName has_any ('role', 'consent', 'permission', 'application')
| project TimeGenerated, ActivityDisplayName, Result, LoggedByService,
          InitiatedBy, TargetResources, CorrelationId
| order by TimeGenerated desc
```

**Q3: App sign-in credential mode / unexpected app usage**

```kusto
AADServicePrincipalSignInLogs
| where TimeGenerated > ago(7d)
| summarize Events=count(), LastSeen=max(TimeGenerated), IPs=make_set(IPAddress,10)
    by AppId, ServicePrincipalName, ClientCredentialType
| order by Events desc
```

**Q4: Directory configuration change review**

```kusto
AuditLogs
| where TimeGenerated > ago(7d)
| where AADOperationType in ('Add','Update','Delete')
| project TimeGenerated, ActivityDisplayName, AADOperationType,
          Identity, Result, CorrelationId
| order by TimeGenerated desc
```

**Hunting constraints and response:**

1. Query existing schema: `SigninLogs | getschema`, `AuditLogs | getschema`, `AADServicePrincipalSignInLogs | getschema`; start with `| take 5` to verify categorical values.
2. Confirm diagnostic category and time range; *no data* is not equivalent to *no identity activity*. Some sign-ins may live in noninteractive/managed identity tables.
3. Enrich by **documented app IDs / role assignment Graph diffs**, ticket ownership, known networks and expected deployment windows. Build allowlists only with SOC approval.
4. Treat token replay and orphaned app claims as **hypotheses** requiring SIEM correlation, resource logs and incident review. Azure Monitor KQL cannot directly reconstruct every OAuth consent or infer orphan status from silence alone.
5. If risk is confirmed: contain per incident plan (disable impacted principal/revoke sessions where appropriate), preserve evidence, then restore carefully. Record false positives and tuning outcomes.

## 6. Implementation blueprint & acceptance gates

| Phase | Deliverable | Gate / owner |
|---|---|---|
| **0. Discover** | Identity inventory, SAML/OIDC/SCIM map, sync and federation flows, role/guest/app owner register | IAM Architect + App Owners sign source-of-truth map |
| **1. Model** | Trust boundaries, ADRs, license and GDPR/data flow assessment, rollback playbook | CISO + legal/privacy + commercial sign-off |
| **2. Pilot** | LAB-01 to LAB-04 in sandbox; actual test evidence + failed-case screenshots | SOC + Helpdesk L2 + IAM validation |
| **3. Pilot cutover** | Narrow CA/access package rings, noncritical app federation, monitoring dashboards | Availability SLO and rollback rehearsal passed |
| **4. Migrate** | App-by-app sign-off and identity separation scope; staged sync/domain strategy | Both tenant owners and business continuity sign-offs |
| **5. Operate** | Periodic role/guest reviews, license reconciliation, app credentials and incident response | CISO risk register and audit controls |

**Go / no-go:** Roll back upon unapproved privileged access, untested emergency recovery, missing data flow sign-off, or unacceptable app sign-in regression. A zero-downtime *objective* requires a measured and rehearsed technical runbook; it is **not a guarantee**.

### Evidence worksheet (copy per lab)

```yaml
lab_id: LAB-XX
scenario: SanteHorizon-Groupe # Fictional
execution_status: not-run # not-run | blocked | passed | failed | rolled-back
exam_mapping: ''
tenant_alias: ''
change_ticket: ''
operator_role_active_until_utc: ''
source_docs_checked_on_utc: ''
object_ids_recorded_in_secure_store: true
pre_change_snapshot: ''
portal_result: ''
graph_result: ''
kql_correlation_id: ''
negative_test: ''
rollback_test_and_result: ''
reviewer: ''
```

## 7. Repository structure (proposed artifact contract)

> **Only `README.md` is delivered as part of this response.** The following is a **planned** evidence/script layout, **not a declaration that those files or screenshots exist**. Mermaid diagrams above are embedded directly in `README.md`; extract them to separate `.mmd` files only if required and keep content synchronized.

```text
SC-300-Identity-Access-Architecture/
├── README.md                         # this document; 2 embedded Mermaid diagrams
├── docs/
│   ├── adr/
│   │   ├── ADR-001-phishing-resistant-auth.md
│   │   ├── ADR-002-ca-deployment-rings.md
│   │   ├── ADR-003-workload-federation.md
│   │   └── ADR-004-source-of-authority.md
│   ├── architecture/
│   │   ├── enterprise-topology.mmd    # planned extraction of diagram 1
│   │   └── conditional-access-flow.mmd # planned extraction of diagram 2
│   └── registers/
│       ├── licensing-and-prerequisites.md
│       ├── rollback-approvals.md
│       └── skill-validation.md
├── labs/
│   ├── LAB-01-user-external-identity.md
│   ├── LAB-02-conditional-access.md
│   ├── LAB-03-workload-federation.md
│   └── LAB-04-entitlement-management.md
├── scripts/
│   ├── LAB-01-graph-users-groups.ps1
│   ├── LAB-02-ca-report-only.ps1
│   ├── LAB-03-federated-credential-read.ps1
│   ├── LAB-04-entitlement-read.ps1
│   └── README-execution-safety.md
├── queries/
│   ├── Q1-signin-ca-drift.kql
│   ├── Q2-role-consent-audit.kql
│   ├── Q3-service-principal-auth.kql
│   └── Q4-directory-changes.kql
└── evidence/                       # private/redacted or .gitignored
    ├── LAB-01/
    │   ├── 01-create-user.png
    │   ├── 02-group-membership.png
    │   ├── 03-guest-state.png
    │   └── audit.csv
    ├── LAB-02/
    │   ├── 01-policy-report-only.png
    │   ├── 02-what-if.png
    │   ├── 03-sign-in-CA.png
    │   └── policy-before-after.json
    ├── LAB-03/
    │   ├── 01-app-overview.png
    │   ├── 02-federation.png
    │   ├── 03-signed-run.png
    │   └── 04-sp-signin.png
    └── LAB-04/
        ├── 01-catalog.png
        ├── 02-package-policy.png
        ├── 03-assignment.png
        ├── 04-access-review.png
        └── audit.csv
```

**`.gitignore` suggestion:** ignore `evidence/`, `*.secret`, `*.token`, `*.pfx`, `*.key`, local Graph context dumps and unredacted log exports. Store required audit artifacts securely outside the public repo; commit only explicitly sanitized reference screenshots. For every planned file, copy corresponding README code/diagram **verbatim at extraction time** and validate against live Microsoft Learn docs before execution.

## 8. Primary technical sources / verification index

| Decision or procedure | Official reference and what to validate |
|---|---|
| **Exam skills/date/weight discrepancy** | [SC-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300): use exact 28-Oct-2026 domain list |
| Users/groups | [Entra new user steps](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users); [Graph create user v1.0](https://learn.microsoft.com/en-us/graph/api/user-post-users?view=graph-rest-1.0) |
| Conditional Access | [CA report-only](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only); [What If tool](https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool); [Graph CA policy create](https://learn.microsoft.com/en-us/graph/api/conditionalaccessroot-post-policies?view=graph-rest-1.0) |
| Workload federation | [Entra workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation); [trust/create/list/delete](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust) |
| Entitlement and PIM | [Access package](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-create); [Graph PowerShell tutorial](https://learn.microsoft.com/en-us/powershell/microsoftgraph/tutorial-entitlement-management?view=graph-powershell-1.0); [PIM activation](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-activate-role) |
| Log schema and diagnostic setup | [Log Analytics tutorial](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/tutorial-configure-log-analytics-workspace); [AuditLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/auditlogs); [AADServicePrincipalSignInLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadserviceprincipalsigninlogs) |
| Feature licensing | [Microsoft Entra ID Governance licensing fundamentals](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals); confirm regional/contract-specific terms with licensing specialist |

**Verification discipline for uncertain UI/API:** open the linked official page → inspect **last updated** and applicable cloud → test `Get-Command <cmdlet>` / `Get-Help <cmdlet> -Online` or `az <subcommand> -h` → run v1.0 **GET** → inspect live schema and delegated scopes → test in sandbox → attach screenshot/log → have change approver authorize mutation. Where a portal label differs (`Enterprise apps` vs `Enterprise applications`, `Resources` vs `Cloud apps`), prefer the *live* UI and document the variation rather than guessing.

---

**Portfolio claim standard:** *Designed an SC-300-aligned, four-domain enterprise IAM architecture and hands-on validation framework for a fictional regulated carve-out scenario.* Only say *implemented*, *tested*, or *achieved* when accompanied by real, sanitized proof. The goal is an architecture review that another IAM engineer can repeat, challenge and audit.
