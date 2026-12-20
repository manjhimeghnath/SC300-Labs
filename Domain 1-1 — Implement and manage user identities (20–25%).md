# SC-300 Architect & Evangelist Lab Book
## Domain 1 — Implement and manage user identities (20–25%)
### Skill cluster: *Configure and manage a Microsoft Entra tenant*
**Case study: Aurelian Marine & Logistics (AML) — a fictional company**

> **Exam alignment.** This lab book maps 1:1 to the action list you supplied (SC-300 skills measured as of **October 28, 2026**). Microsoft revises study guides and portal layouts often, so confirm the live outline on Microsoft Learn before your exam. Portal menu names move; if a blade is not where this guide says, use the portal search bar.
>
> **Safety.** Everything here is meant for a **dedicated lab tenant**. Never run the scripts against production. All names, people, domains and numbers are invented.

---

## Table of contents
1. [How to use this lab book](#1-how-to-use-this-lab-book)
2. [The company: Aurelian Marine & Logistics](#2-the-company-aurelian-marine--logistics)
3. [People and operating model](#3-people-and-operating-model)
4. [Current-state technology landscape](#4-current-state-technology-landscape)
5. [Audit findings: the problems to solve](#5-audit-findings-the-problems-to-solve)
6. [Target-state architecture and design decisions](#6-target-state-architecture-and-design-decisions)
7. [Lab 0 — Build the lab tenant and seed AML](#7-lab-0--build-the-lab-tenant-and-seed-aml)
8. [Lab 1 — Built-in and custom Microsoft Entra roles](#8-lab-1--built-in-and-custom-microsoft-entra-roles)
9. [Lab 2 — Recommend when to use administrative units](#9-lab-2--recommend-when-to-use-administrative-units)
10. [Lab 3 — Configure and manage administrative units](#10-lab-3--configure-and-manage-administrative-units)
11. [Lab 4 — Evaluate effective permissions](#11-lab-4--evaluate-effective-permissions)
12. [Lab 5 — Domains in Microsoft Entra ID and Microsoft 365](#12-lab-5--domains-in-microsoft-entra-id-and-microsoft-365)
13. [Lab 6 — Company branding](#13-lab-6--company-branding)
14. [Lab 7 — Tenant properties, user, group and device settings](#14-lab-7--tenant-properties-user-group-and-device-settings)
15. [Lab 8 — Capstone: attack-and-prove validation](#15-lab-8--capstone-attack-and-prove-validation)
16. [Evangelist toolkit](#16-evangelist-toolkit)
17. [Exam-style scenario questions](#17-exam-style-scenario-questions)
18. [Cleanup](#18-cleanup)
19. [References](#19-references)

---

## 1. How to use this lab book

| Level | What you practise |
|---|---|
| **Foundation** | Click-path execution in the Microsoft Entra admin center and Microsoft 365 admin center |
| **Architect** | Justify design choices, spot limits and trade-offs, script repeatably with Microsoft Graph PowerShell |
| **Evangelist** | Explain the *why* to a CISO, an auditor, a works council and a service desk lead, and prove outcomes with evidence |

Every lab uses the same structure: **Scenario → Objectives → Prerequisites → Steps → Validation → Troubleshooting → Rollback → Architect and exam notes**.

### Licensing needed in the lab tenant
| Capability | Minimum |
|---|---|
| Custom roles, role-assignable groups, dynamic-membership AUs, group naming policy, group expiration, company branding | Microsoft Entra ID P1 |
| Privileged Identity Management (PIM), PIM for Groups, access reviews | Microsoft Entra ID P2 (or ID Governance) |
| Audit logs to Log Analytics / KQL | Azure subscription + Log Analytics workspace |
| Microsoft 365 domain services (mail, MX) | Any Microsoft 365 trial that includes Exchange Online |

A Microsoft 365 E5 trial plus a pay-as-you-go Azure subscription covers all labs. Assign licenses to the **admins and users in scope** (dynamic AUs and role features need P1/P2 on the administrators and on the managed users where the docs say so).

### Tooling
```powershell
# Windows PowerShell 7+ recommended
Install-Module Microsoft.Graph -Scope CurrentUser -Force
Install-Module Microsoft.Graph.Beta -Scope CurrentUser -Force   # only for the few beta calls
az --version                                                    # Azure CLI (optional, used for Azure DNS in Lab 5)
```

### Conventions
* `<angle-brackets>` are values you replace.
* **Portal:** = click path. **Graph PowerShell:** = scripted equivalent. Do the portal path once to learn it, then use the script to repeat it.
* "Lab admin" = the Global Administrator account you use to build the lab.

---

## 2. The company: Aurelian Marine & Logistics

**Aurelian Marine & Logistics (AML)** is a fictional, privately held freight-forwarding and port-services group.

| Attribute | Detail |
|---|---|
| Headquarters | Bengaluru, India |
| Regional hubs | Marseille (France), Southampton (United Kingdom), Singapore |
| Workforce | ~9,800 employees, ~2,300 contractors (port agents, customs brokers, drivers) |
| Acquisition | **Kestrel Freight** (Rotterdam, Netherlands, ~1,100 staff), closed Q3 2026 |
| Regulation | GDPR (EU works councils), UK GDPR, India DPDP Act, Singapore PDPA, customer ISO 27001 clauses |
| Brand domains | `aurelian-logistics.com` (primary), `aurelian.fr` (France), `kestrelfreight.com` (acquired), `aml-old.com` (retired brand) |
| Lab tenant stand-in | `aurelianlab.onmicrosoft.com` (yours will differ) |

**Business drivers:** (1) close the audit findings after the September 2026 service-desk social-engineering incident; (2) integrate Kestrel without a second identity island; (3) give regional IT teams local control without tenant-wide power; (4) prove control effectiveness to auditors in minutes, not weeks.

---

## 3. People and operating model

| Person | Role | Why they matter in the labs |
|---|---|---|
| **Priya Raman** | CISO | Executive sponsor, approver for Tier-0 role activations |
| **Rohan Iyer** | Head of Identity & Access (**you**, the Architect) | Owns the design and the lab |
| **Arjun Mehta** | Global Service Desk Lead, Bengaluru | Leads 38 Tier-1 agents who currently hold tenant-wide Helpdesk Administrator |
| **Luc Bernard** | IT Manager, Marseille | Needs local control of French users; works-council constraint |
| **Oliver Hughes** | IT Manager, Southampton | UK equivalent |
| **Mei Ling Tan** | IT Manager, Singapore | APAC equivalent |
| **Hana de Vries** | IT Lead, Kestrel Freight, Rotterdam | Owns Kestrel domain and users |
| **Karan Shah** | ERP Platform Owner | Owns the SAP procurement app registration; rotates client secrets |
| **Sofia Marchetti** | Internal Audit | Asks "who can reset the CFO's password?" and expects a precise answer |
| **Dev Patel** | Brand Manager | Owns logos and the sign-in experience |
| **Claire Dubois** | HR Director EMEA | Data owner for French employee records |
| **Tobias Lindqvist / Anita Rao / Marguerite Vasseur** | CEO / CFO / Board Chair | The "VIP" population that attackers impersonate |

**Processes today:** access requests through ServiceNow; admin rights granted "temporarily" by email and never removed; no recurring review of role holders; app secrets rotated by whoever is Global Administrator that week.

---

## 4. Current-state technology landscape

* **Microsoft 365 E5** with **Microsoft Entra ID P2** and ID Governance add-on; Defender XDR; Microsoft Sentinel; Intune.
* **Hybrid identity:** on-premises Active Directory in Bengaluru synchronised with Microsoft Entra Connect Sync; France and UK cloud-only.
* **Kestrel:** separate legacy directory with AD FS federation; `kestrelfreight.com` is currently verified in an **unmanaged (viral) tenant** created by Kestrel staff who signed up for a self-service trial.
* **Apps:** SAP S/4HANA (Azure), ServiceNow, 140 app registrations, mix of owned and orphaned.
* **Devices:** Windows 11 (Entra joined and hybrid joined), macOS (registered), shared port-terminal kiosks.

---

## 5. Audit findings: the problems to solve

| # | Finding (Internal Audit, Nov 2026) | Risk | Fixed in |
|---|---|---|---|
| P1 | **14 permanent Global Administrators**, including 5 service-desk staff and 2 without MFA registered | Standing privilege, lateral movement | Lab 1 |
| P2 | **38 agents hold tenant-wide Helpdesk Administrator.** In September an attacker impersonated the CFO by phone; an agent reset her password and authentication methods | Executive account takeover | Labs 2, 3 |
| P3 | Regional IT cannot manage their own users; HQ is a bottleneck. Quick fix was tenant-wide User Administrator, which the French works council rejected | Over-delegation, GDPR friction | Labs 2, 3 |
| P4 | Anyone who rotates an SAP secret has to be Global Administrator; 31 orphaned app registrations with expiring secrets | Over-privilege, outages | Lab 1 |
| P5 | Auditor asked "who can reset the CFO's password?" It took 3 days and the answer was wrong | No effective-permission evidence | Lab 4 |
| P6 | Kestrel's domain is trapped in an unmanaged tenant; `aml-old.com` still referenced by 212 users, 9 groups, 3 apps | Mail disruption, orphaned identities | Lab 5 |
| P7 | Generic Microsoft sign-in page; French staff see English; shared kiosks offer "Stay signed in" | Phishing resilience, usability, shared-device risk | Lab 6 |
| P8 | Technical contact is a leaver; no privacy statement; Azure elevated-access toggle left on | Missed notices, compliance gap | Lab 7A |
| P9 | All users can register apps and create tenants; every user can open the admin center | Shadow IT, consent attacks | Lab 7B |
| P10 | 4,200 Microsoft 365 groups, no naming standard, no expiry, "Finance-Confidential" is **public** | Sprawl, data exposure | Lab 7C |
| P11 | Users may join up to 50 devices; no LAPS; users can read their own BitLocker keys | Device trust erosion | Lab 7D |

---

## 6. Target-state architecture and design decisions

```mermaid
flowchart TD
  T[AML Entra tenant] --> PIM[PIM: eligible, time-bound, approval for Tier-0]
  T --> GA[Global Admin: 2 break-glass + 3 eligible]
  T --> AUs[Administrative units]
  AUs --> AUFR[AU-FR-Users dynamic]
  AUs --> AUUK[AU-UK-Users dynamic]
  AUs --> AUSG[AU-SG-Users dynamic]
  AUs --> AUIN[AU-IN-Users dynamic]
  AUs --> AUNL[AU-NL-Kestrel-Users dynamic]
  AUs --> AUDV[AU-FR-Devices dynamic]
  AUs --> RAU[RAU-VIP restricted management]
  RAU --> VIP[CEO, CFO, Board Chair]
  T --> CR[Custom role: AML App Credential Operator]
  CR --> APP[Scoped to one app registration]
  T --> DOM[Verified domains + Exchange records]
  T --> BR[Company branding + fr-FR localisation]
  T --> SET[Hardened user, group, device settings]
  T --> LOG[AuditLogs to Log Analytics / Sentinel]
```

### Design decisions (ADR summary)
| ADR | Decision | Rationale |
|---|---|---|
| ADR-1 | Global Administrator ≤ 5: 2 permanent break-glass (phishing-resistant, monitored) + 3 **eligible** via PIM with approval | Minimise standing privilege; keep an escape hatch |
| ADR-2 | Regional delegation uses **dynamic administrative units** (country attribute) | Scales with HR-driven attributes, no manual membership |
| ADR-3 | Executives live in a **restricted management AU** (`RAU-VIP`) and are excluded from regional AU rules | Tenant-wide and regional admins can no longer touch them; resets need a dedicated, approved identity desk |
| ADR-4 | Service-desk roles are held by **role-assignable groups** with **PIM for Groups** (eligible membership) | Auditable, time-bound, works for AU-scoped roles |
| ADR-5 | App secret rotation uses a **custom role scoped to a single app registration** | Least privilege on the *action* (credentials only) and the *object* (one app) |
| ADR-6 | Kestrel joins through a **verified domain** and managed authentication, then retires AD FS | One tenant, one policy plane |
| ADR-7 | Branding is localised and brand-owned by Dev through **Organizational Branding Administrator** | Delegation without Global Administrator |
| ADR-8 | Device join MFA is enforced with **Conditional Access (Register or join devices)**, not the legacy device-settings toggle | Single policy plane, auth strengths, report-only mode |

### Role-design rules of thumb
| You need to limit… | Use |
|---|---|
| **Which objects** an admin can manage (users/groups/devices) | Administrative unit (scoped role assignment) |
| **Which actions** an admin can perform | Custom role |
| **One specific app registration or service principal** | Role assignment scoped to that object |
| **When** privilege is available | PIM (eligible, time-bound, approval) |
| **Protect specific objects** from tenant-wide admins | Restricted management AU |
| **Where/how** a user may sign in | Conditional Access (not a role feature) |

---

## 7. Lab 0 — Build the lab tenant and seed AML

**Time:** 40 min · **Goal:** a repeatable tenant populated with AML personas, groups and an app registration.

### Prerequisites
* A lab tenant (Microsoft 365 E5 trial) with P1/P2 features, and a Global Administrator account.
* Azure subscription with a Log Analytics workspace (used in Lab 8).

### Steps

**0.1 Prepare the lab tenant (Portal)**
1. Sign in to <https://entra.microsoft.com> as the lab admin.
2. **Entra ID → Overview → Properties → Manage security defaults → Disabled** (reason: *lab only*, so test admins are not blocked by MFA registration prompts). In production, replace security defaults with Conditional Access.
3. **Entra ID → Overview** and copy the **Tenant ID**.

**0.2 Connect to Microsoft Graph**
```powershell
$tenantId = "<your-tenant-id>"
$scopes = @(
  "User.ReadWrite.All","Group.ReadWrite.All","Directory.ReadWrite.All",
  "AdministrativeUnit.ReadWrite.All","RoleManagement.ReadWrite.Directory",
  "RoleEligibilitySchedule.ReadWrite.Directory","Application.ReadWrite.All",
  "Domain.ReadWrite.All","Organization.ReadWrite.All","OrganizationalBranding.ReadWrite.All",
  "Policy.ReadWrite.Authorization","Policy.Read.All","Device.Read.All","GroupMember.ReadWrite.All"
)
Connect-MgGraph -TenantId $tenantId -Scopes $scopes -NoWelcome
(Get-MgContext).Account
```

**0.3 Seed users (Graph PowerShell)**
```powershell
$initial = (Get-MgDomain | Where-Object IsInitial).Id        # e.g. aurelianlab.onmicrosoft.com
$pw = Read-Host "Lab password for all seeded users" -AsSecureString
$plain = [Runtime.InteropServices.Marshal]::PtrToStringBSTR([Runtime.InteropServices.Marshal]::SecureStringToBSTR($pw))

$people = @(
 # Executives (VIP)
 @{n="Tobias Lindqvist";  u="tobias.lindqvist";  t="Chief Executive Officer"; d="Executive"; c="India";          l="IN"},
 @{n="Anita Rao";         u="anita.rao";         t="Chief Financial Officer"; d="Executive"; c="India";          l="IN"},
 @{n="Marguerite Vasseur";u="marguerite.vasseur";t="Board Chair";             d="Executive"; c="France";         l="FR"},
 # Security / identity / audit / brand / app owner
 @{n="Priya Raman";       u="priya.raman";       t="CISO";                    d="Security";  c="India";          l="IN"},
 @{n="Rohan Iyer";        u="rohan.iyer";        t="Head of IAM";             d="Security";  c="India";          l="IN"},
 @{n="Sofia Marchetti";   u="sofia.marchetti";   t="Internal Auditor";        d="Audit";     c="France";         l="FR"},
 @{n="Dev Patel";         u="dev.patel";         t="Brand Manager";           d="Marketing"; c="India";          l="IN"},
 @{n="Karan Shah";        u="karan.shah";        t="ERP Platform Owner";      d="IT";        c="India";          l="IN"},
 # Service desk
 @{n="Arjun Mehta";       u="arjun.mehta";       t="Service Desk Lead";       d="IT";        c="India";          l="IN"},
 @{n="Agent 01";          u="sd.agent01";        t="Service Desk Agent";      d="IT";        c="India";          l="IN"},
 @{n="Agent 02";          u="sd.agent02";        t="Service Desk Agent";      d="IT";        c="India";          l="IN"},
 # Regional IT managers
 @{n="Luc Bernard";       u="luc.bernard";       t="IT Manager";              d="IT";        c="France";         l="FR"},
 @{n="Oliver Hughes";     u="oliver.hughes";     t="IT Manager";              d="IT";        c="United Kingdom"; l="GB"},
 @{n="Mei Ling Tan";      u="meiling.tan";       t="IT Manager";              d="IT";        c="Singapore";      l="SG"},
 # Kestrel
 @{n="Hana de Vries";     u="hana.devries";      t="IT Lead";                 d="IT";        c="Netherlands";    l="NL"; co="Kestrel Freight"}
)
# Regular staff: 3 per country
foreach ($r in @(@("fr","France","FR"),@("uk","United Kingdom","GB"),@("sg","Singapore","SG"),@("in","India","IN"))) {
  1..3 | ForEach-Object {
    $people += @{n="$($r[0].ToUpper()) User 0$_"; u="$($r[0]).user0$_"; t="Operations Specialist"; d="Operations"; c=$r[1]; l=$r[2]}
  }
}
1..2 | ForEach-Object { $people += @{n="NL User 0$_"; u="nl.user0$_"; t="Freight Coordinator"; d="Operations"; c="Netherlands"; l="NL"; co="Kestrel Freight"} }

foreach ($x in $people) {
  $company = if ($x.co) { $x.co } else { "Aurelian Marine & Logistics" }
  New-MgUser -DisplayName $x.n -UserPrincipalName "$($x.u)@$initial" -MailNickname $x.u `
    -AccountEnabled:$true -JobTitle $x.t -Department $x.d -Country $x.c -UsageLocation $x.l `
    -CompanyName $company -PasswordProfile @{ Password=$plain; ForceChangePasswordNextSignIn=$false } | Out-Null
}
"{0} users created" -f $people.Count
```

**0.4 Seed the SAP procurement app registration**
```powershell
$app = New-MgApplication -DisplayName "AML-SAP-Procurement" -SignInAudience "AzureADMyOrg"
$null = New-MgServicePrincipal -AppId $app.AppId
$app2 = New-MgApplication -DisplayName "AML-ServiceNow-Connector" -SignInAudience "AzureADMyOrg"   # the "other app" used in negative tests
"{0}  object id: {1}" -f $app.DisplayName, $app.Id
```

**0.5 Assign licenses (Portal)**
1. **Entra ID → Users → All users**, select the users, **Licenses → Assignments** and give them the E5 (or Entra ID P1/P2) license. Do this at minimum for the lab admins, regional managers, service-desk agents and VIPs.

### Validation
```powershell
Get-MgUser -All -Property DisplayName,Country,Department,CompanyName |
  Group-Object Country | Select-Object Name,Count
```
You should see counts for India, France, United Kingdom, Singapore and Netherlands.

### Rollback
See [Cleanup](#18-cleanup).


---

## 8. Lab 1 — Built-in and custom Microsoft Entra roles

**Skill:** *Configure and manage built-in and custom Microsoft Entra roles* · **Time:** 120 min · **Level:** Architect

### Scenario
Finding **P1** and **P4**. Priya wants Global Administrator reduced to five identities and privilege made time-bound. Karan needs to rotate SAP secrets **without** being a Global Administrator.

### Objectives
* Inventory and right-size Global Administrator; create monitored break-glass accounts.
* Convert standing privilege to PIM-eligible assignments with approval for Tier-0.
* Build a **custom role** (credentials only) and assign it at **one app registration**.
* Alert on any break-glass sign-in.

### Prerequisites
Lab 0 complete; Entra ID P2 licensed for the lab admin and the eligible admins.

### Part A — Inventory and right-size Global Administrator

**A1. Inventory (Graph PowerShell)**
```powershell
$ga = Get-MgRoleManagementDirectoryRoleDefinition -Filter "displayName eq 'Global Administrator'"
Get-MgRoleManagementDirectoryRoleAssignment -Filter "roleDefinitionId eq '$($ga.Id)'" -ExpandProperty principal -All |
  Select-Object @{n="Principal";e={$_.Principal.AdditionalProperties.displayName}},
                @{n="Type";e={$_.Principal.AdditionalProperties.'@odata.type'}},
                DirectoryScopeId
```
In a real tenant also export **eligible** assignments:
```powershell
Get-MgRoleManagementDirectoryRoleEligibilitySchedule -All -ExpandProperty principal |
  Where-Object RoleDefinitionId -eq $ga.Id |
  Select-Object @{n="Principal";e={$_.Principal.AdditionalProperties.displayName}}, ScheduleInfo
```

**A2. Create two break-glass accounts (Portal)**
1. **Entra ID → Users → New user → Create new user.**
2. UPN `bg-emergency-01@<tenant>.onmicrosoft.com`, display name `BG Emergency 01`, **cloud-only**, auto-generated password. Repeat for `bg-emergency-02`.
3. Store each password in two separate sealed, physically secured locations (for example a safe in Bengaluru and one in Marseille). Do not put them in an everyday password manager.
4. **Entra ID → Roles & administrators → Global Administrator → Add assignments** → select both accounts → assignment type **Active**, **Permanent**.
5. Sign in as each account at <https://aka.ms/mysecurityinfo> and register **two different passkeys (FIDO2 security keys)**.
6. Follow Microsoft's emergency-access guidance for Conditional Access: require a **phishing-resistant authentication strength** for these accounts and make any exclusion a **deliberate, documented, monitored** decision.

**A3. Make three humans eligible for Global Administrator (Portal)**
1. **Entra ID → Identity Governance → Privileged Identity Management → Microsoft Entra roles → Roles → Global Administrator → Add assignments.**
2. Select **Rohan Iyer**, **Priya Raman**, and one more lab admin account. Assignment type **Eligible**, expiry **6 months** (re-justify through an access review).
3. Before you remove anything: open a private browser window, sign in as Rohan, go to **PIM → My roles → Eligible assignments → Activate** Global Administrator, and confirm it works. **Never remove your own permanent access until you have proven an eligible activation.**

**A4. Configure PIM settings for Global Administrator (Portal)**
1. **PIM → Microsoft Entra roles → Settings → Global Administrator → Edit.**
2. **Activation:** maximum duration **2 hours**; require **Microsoft Entra Multifactor Authentication** (or an authentication context mapped to a Conditional Access policy requiring phishing-resistant strength); require **justification** and **ticket information**; **require approval**, approver **Priya Raman** (and a second approver).
3. **Assignment:** do **not** allow permanent eligible; **Assignment** blade: require justification for active assignment.
4. **Notification:** send to the security distribution list.

**A5. Remove the standing Global Administrators (Graph PowerShell)**
```powershell
$keep = @("bg-emergency-01@","bg-emergency-02@","<lab-admin-upn-prefix>@")   # keep break-glass + your own lab admin until Part A3 is proven
$assigns = Get-MgRoleManagementDirectoryRoleAssignment -Filter "roleDefinitionId eq '$($ga.Id)'" -ExpandProperty principal -All
foreach ($a in $assigns) {
  $upn = $a.Principal.AdditionalProperties.userPrincipalName
  if ($upn -and -not ($keep | Where-Object { $upn -like "$_*" })) {
    Write-Host "Removing $upn"
    Remove-MgRoleManagementDirectoryRoleAssignment -UnifiedRoleAssignmentId $a.Id
  }
}
```
> In AML's production tenant, run this first with `-WhatIf`-style output (print only), get CAB approval, then execute in waves, and notify the 5 service-desk staff **before** removal.

### Part B — Custom role for app credential rotation

**B1. Create the custom role (Portal)**
1. **Entra ID → Roles & administrators → New custom role.**
2. **Basics:** name `AML App Credential Operator`, description `Manage credentials of assigned app registrations only`.
3. **Permissions:** search and select
   * `microsoft.directory/applications/standard/read`
   * `microsoft.directory/applications/credentials/update`
   * `microsoft.directory/servicePrincipals/standard/read`
4. **Review + create.**

**B1 (alternative). Graph PowerShell**
```powershell
$perm = @(@{ AllowedResourceActions = @(
  "microsoft.directory/applications/standard/read",
  "microsoft.directory/applications/credentials/update",
  "microsoft.directory/servicePrincipals/standard/read"
)})
$custom = New-MgRoleManagementDirectoryRoleDefinition -DisplayName "AML App Credential Operator" `
  -Description "Manage credentials of assigned app registrations only" -RolePermissions $perm -IsEnabled:$true
$custom.Id
```

**B2. Assign the role at one app registration only**
Portal: **Entra ID → App registrations → AML-SAP-Procurement → Roles and administrators → AML App Credential Operator → Add assignments → Karan Shah.**

Graph PowerShell:
```powershell
$karan = Get-MgUser -UserId "karan.shah@$initial"
$app   = Get-MgApplication -Filter "displayName eq 'AML-SAP-Procurement'"
New-MgRoleManagementDirectoryRoleAssignment -PrincipalId $karan.Id -RoleDefinitionId $custom.Id -DirectoryScopeId "/$($app.Id)"
```

**B3. Test as Karan (private browser window)**
1. Sign in to <https://entra.microsoft.com> as Karan.
2. **App registrations → AML-SAP-Procurement → Certificates & secrets → New client secret** → **succeeds**.
3. Open **Authentication** and try to change a redirect URI → **blocked** (no `basic/update`).
4. Open **AML-ServiceNow-Connector → Certificates & secrets → New client secret** → **blocked** (not in scope).

### Part C — Alert on break-glass use
```kusto
// Requires Entra sign-in logs in Log Analytics (see Lab 8). Create as an alert rule, frequency 5 min.
SigninLogs
| where UserPrincipalName startswith "bg-emergency-"
| project TimeGenerated, UserPrincipalName, IPAddress, ResultType, AppDisplayName, ConditionalAccessStatus
```
Wire the alert to an action group that pages the CISO and on-call SOC lead.

### Validation
| Check | Expected |
|---|---|
| Global Administrator inventory | 2 permanent (break-glass) + your lab admin until finished; others **eligible** |
| Rohan activates GA | Requires MFA, justification, approval; expires in ≤ 2 h |
| Karan adds a secret on SAP app | Success |
| Karan adds a secret on the other app | Denied |
| Break-glass sign-in | Triggers alert |

### Troubleshooting
| Symptom | Cause / fix |
|---|---|
| Custom role option greyed out | Missing Entra ID P1 license in the tenant |
| Permission not searchable | The permission is not supported for custom roles or not at that scope; check the "Custom role permissions" table in Microsoft Learn |
| Approver never receives request | Approver lacks a mailbox or notifications are disabled in the role settings |
| Eligible user cannot activate | License missing, or activation requires MFA that the user has not registered |

### Rollback
Delete the custom role assignment and role (**Roles & administrators → AML App Credential Operator → Delete**); reinstate permanent assignments only under change control.

### Architect and exam notes
* **Built-in vs custom:** use built-in whenever one fits; custom roles need P1 and add maintenance cost (permission lists change).
* **Scope matters:** the same role can be assigned at tenant (`/`), AU (`/administrativeUnits/{id}`) or object (`/{objectId}`) scope.
* **Role-assignable groups** (created with *Microsoft Entra roles can be assigned to the group = Yes*) cannot be modified by group owners or Groups Administrators; only Privileged Role Administrator and Global Administrator manage them.
* **Microsoft recommends fewer than five Global Administrators** and phishing-resistant MFA for all admins.
* Know the roles by purpose: **Privileged Role Administrator** (role assignments), **Privileged Authentication Administrator** (reset auth methods of anyone, including admins), **Authentication Administrator** (non-admins and some limited roles), **Helpdesk Administrator** (passwords of non-admins and limited roles), **Security Administrator / Reader**, **Global Reader**, **Organizational Branding Administrator**, **Cloud Device Administrator**.

---

## 9. Lab 2 — Recommend when to use administrative units

**Skill:** *Recommend when to use administrative units* · **Time:** 45 min · **Level:** Architect → Evangelist

### Scenario
Finding **P2** and **P3**. Three stakeholders each propose a different mechanism. You must recommend, justify and document.

| Stakeholder request | Tempting wrong answer | Your recommendation |
|---|---|---|
| Luc: "I need to reset passwords and manage users for **France only**." | Tenant-wide User Administrator | **Dynamic AU** (country) + User/Helpdesk/Authentication Administrator **scoped to the AU** |
| Arjun: "Tier-1 agents must **never** touch executives." | A group named "Do-not-touch" | **Restricted management AU** (`RAU-VIP`) with a dedicated, approved identity desk |
| Karan: "I only need to rotate **one app's** secret." | Application Administrator tenant-wide | **Custom role at app-registration scope** (Lab 1) |
| Claire: "French HR data must not be visible to other regions." | An AU | **Not an AU problem.** AUs scope *administration*, not *read access*. Use access controls on the data (sensitivity labels, SharePoint/Exchange permissions, Conditional Access) |
| Hana: "Kestrel IT should manage Kestrel users and devices." | One AU for both | **Two AUs** (users, devices): an AU cannot mix users and devices when dynamic |

### Part A — When to use AUs (decision checklist)
**Use an administrative unit when:**
* a role must be held over **a subset of users, groups or devices** (geography, subsidiary, department);
* you want **many delegated admins** without tenant-wide roles;
* sensitive objects must be protected from tenant-wide admins (**restricted management AU**);
* membership can follow an attribute (**dynamic AU**) so joiners/movers/leavers need no manual work.

**Do not use an AU when:**
* you need to limit **what actions** an admin can perform → custom role;
* the target is **one application object** → role assignment scoped to that object;
* you need to restrict **who can read** objects or data → not an AU capability (all members can read most directory objects by default);
* you need Exchange, SharePoint or Intune **workload-level** scoping → use that workload's own RBAC (for example Exchange management scopes, Intune scope tags);
* you hope AUs nest or inherit → **they do not nest**, and adding a *group* to an AU scopes the group object, **not its members**.

**Key facts to remember**
* Roles that can be scoped to an AU are limited (for example Authentication Administrator, Cloud Device Administrator, Groups Administrator, Helpdesk Administrator, License Administrator, Password Administrator, User Administrator). The documentation lists the supported roles; check it for the current list.
* An AU-scoped Helpdesk or Authentication Administrator **cannot** manage privileged administrators; the role's own limits still apply.
* AU membership types: **Assigned** or **Dynamic** (users **or** devices, not both).
* **Restricted management** is chosen **at creation** and cannot be toggled later. Always read the current limitations page before relying on it for a specific object type.

### Part B — Size the AUs with data (Graph PowerShell)
```powershell
Get-MgUser -All -Property DisplayName,Country,Department,CompanyName,UserType |
  Group-Object Country | Sort-Object Count -Descending | Select-Object Name,Count

# Who would fall out of a regional rule because they are executives?
Get-MgUser -All -Property DisplayName,Country,Department |
  Where-Object Department -eq "Executive" | Select-Object DisplayName,Country
```
Observation to document: **Marguerite Vasseur (Board Chair) has `Country = France`**, so a naive French dynamic AU would capture her and give Luc power over the Board Chair. The rule must exclude `Department = Executive`.

### Part C — Write the ADR (deliverable)
Create `docs/adr-admin-units.md` in your repo using this template:

```markdown
# ADR-2/3: Administrative unit strategy
Status: Accepted · Date: <today> · Owner: Rohan Iyer
## Context
Regional delegation (P3) and VIP protection (P2). Works council forbids tenant-wide User Administrator.
## Decision
1. Dynamic user AUs by country/company: AU-FR, AU-UK, AU-SG, AU-IN, AU-NL-Kestrel (exclude Department=Executive).
2. Dynamic device AU: AU-FR-Devices.
3. Restricted management AU: RAU-VIP (assigned membership).
4. Scoped roles held by role-assignable groups; membership via PIM for Groups.
## Consequences
+ Local autonomy, audit-friendly scope; − dependency on clean HR attributes; − restricted AU is immutable at creation.
## Rejected alternatives
Tenant-wide User Administrator; one AU per manager; security-group-only delegation (not a role scope).
```

### Validation
Your ADR answers: *why an AU*, *why dynamic*, *why restricted for VIPs*, *what data quality is required*, *what you rejected*.

### Architect and exam notes
* Dynamic rules depend on **attribute quality**; add a monthly attribute-quality report (blank `country`, stale `companyName`).
* Put **protected identities** (VIPs, tier-0 service accounts) in a restricted AU **and** exclude them from broader AUs as defence in depth.
* Be able to explain why an AU is **not** a data-visibility boundary.

---

## 10. Lab 3 — Configure and manage administrative units

**Skill:** *Configure and manage administrative units* · **Time:** 90 min · **Level:** Architect

### Scenario
Implement ADR-2/3/4: regional AUs, a restricted VIP AU, and scoped roles held by groups with just-in-time membership.

### Objectives
* Create dynamic user and device AUs and a **restricted management AU**.
* Assign **AU-scoped** roles to **role-assignable groups**, use **PIM for Groups**.
* Remove tenant-wide Helpdesk Administrator.
* Test in-scope, out-of-scope and VIP behaviour; manage AUs through their lifecycle.

### Prerequisites
Lab 0 and Lab 1. Users with `Country`, `Department`, `CompanyName` populated.

### Part A — Create the regional dynamic AUs

**A1. Portal (one example)**
1. **Entra ID → Roles & administrators → Administrative units → Add.**
2. Name `AU-FR-Users`, description `French employees (dynamic, excludes executives)`.
3. **Membership type: Dynamic User** → **Add dynamic query rule**:
   `(user.country -eq "France") -and (user.userType -eq "Member") -and (user.department -ne "Executive")`
4. **Create.** Membership evaluation can take several minutes.

**A2. Graph PowerShell for all five user AUs and the device AU**
```powershell
$rules = @{
 "AU-FR-Users"        = '(user.country -eq "France") -and (user.userType -eq "Member") -and (user.department -ne "Executive")'
 "AU-UK-Users"        = '(user.country -eq "United Kingdom") -and (user.userType -eq "Member") -and (user.department -ne "Executive")'
 "AU-SG-Users"        = '(user.country -eq "Singapore") -and (user.userType -eq "Member") -and (user.department -ne "Executive")'
 "AU-IN-Users"        = '(user.country -eq "India") -and (user.userType -eq "Member") -and (user.department -ne "Executive")'
 "AU-NL-Kestrel-Users"= '(user.companyName -eq "Kestrel Freight")'
}
foreach ($k in $rules.Keys) {
  New-MgDirectoryAdministrativeUnit -BodyParameter @{
    displayName = $k; description = "AML regional delegation ($k)"
    membershipType = "Dynamic"; membershipRule = $rules[$k]; membershipRuleProcessingState = "On"
  } | Out-Null
}
# Device AU (dynamic device rule): France devices follow the naming standard AML-FR-*
New-MgDirectoryAdministrativeUnit -BodyParameter @{
  displayName="AU-FR-Devices"; description="French devices"
  membershipType="Dynamic"; membershipRule='(device.displayName -startsWith "AML-FR-")'; membershipRuleProcessingState="On"
} | Out-Null
```
Wait 5–10 minutes, then verify:
```powershell
$auFR = Get-MgDirectoryAdministrativeUnit -Filter "displayName eq 'AU-FR-Users'"
Get-MgDirectoryAdministrativeUnitMember -AdministrativeUnitId $auFR.Id -All |
  ForEach-Object { $_.AdditionalProperties.displayName }
```
Expected: the three `FR User` accounts, Luc Bernard, Sofia Marchetti — **not** Marguerite Vasseur.

### Part B — Create the restricted management AU for VIPs
> **Restricted management can only be enabled when the AU is created.** Decide carefully.

**B1. Portal**
1. **Administrative units → Add** → name `RAU-VIP` → **Restricted management administrative unit: Yes** → **Create**.
2. Open `RAU-VIP` → **Users → Add member** → Tobias, Anita, Marguerite.

**B1 (alternative). Graph PowerShell**
```powershell
$rau = New-MgDirectoryAdministrativeUnit -BodyParameter @{
  displayName="RAU-VIP"; description="Executives: restricted management"; isMemberManagementRestricted=$true
}
foreach ($u in "tobias.lindqvist","anita.rao","marguerite.vasseur") {
  $id = (Get-MgUser -UserId "$u@$initial").Id
  New-MgDirectoryAdministrativeUnitMemberByRef -AdministrativeUnitId $rau.Id -OdataId "https://graph.microsoft.com/v1.0/directoryObjects/$id"
}
```

### Part C — Role-assignable groups, scoped roles and PIM for Groups

**C1. Create groups (Graph PowerShell)**
```powershell
function New-RoleGroup($name,$desc) {
  New-MgGroup -DisplayName $name -Description $desc -MailEnabled:$false -MailNickname ($name -replace '[^A-Za-z0-9]','') `
    -SecurityEnabled:$true -IsAssignableToRole:$true
}
$gFR  = New-RoleGroup "RAG-SD-FR"        "Service desk France: Helpdesk + Authentication Admin scoped to AU-FR-Users"
$gUK  = New-RoleGroup "RAG-SD-UK"        "Service desk UK"
$gMgr = New-RoleGroup "RAG-RegionalIT-FR" "User Administrator scoped to AU-FR-Users"
$gVip = New-RoleGroup "RAG-ExecIdentityDesk" "Password + Authentication Admin scoped to RAU-VIP"
```
Add the lab users to the groups as needed for testing (for example `New-MgGroupMember -GroupId $gMgr.Id -DirectoryObjectId <luc-object-id>`). Remember that role-assignable groups can only be modified by Global Administrator or Privileged Role Administrator.

**C2. Assign AU-scoped roles to the groups**
```powershell
function Get-Role($n){ Get-MgRoleManagementDirectoryRoleDefinition -Filter "displayName eq '$n'" }
function Grant($group,$roleName,$scopeId){
  New-MgRoleManagementDirectoryRoleAssignment -PrincipalId $group.Id `
    -RoleDefinitionId (Get-Role $roleName).Id -DirectoryScopeId "/administrativeUnits/$scopeId" | Out-Null
}
Grant $gFR  "Helpdesk Administrator"       $auFR.Id
Grant $gFR  "Authentication Administrator" $auFR.Id
Grant $gMgr "User Administrator"           $auFR.Id
Grant $gVip "Password Administrator"       $rau.Id
Grant $gVip "Authentication Administrator" $rau.Id
```
Portal equivalent: **Administrative units → AU-FR-Users → Roles and administrators → Helpdesk Administrator → Add assignments → RAG-SD-FR.**

**C3. Put people in the groups through PIM for Groups**
1. **Identity Governance → Privileged Identity Management → Groups → Discover groups → RAG-SD-FR → Manage groups.**
2. **Settings → Member → Edit:** activation **4 hours**, require MFA and justification.
3. **Assignments → Add assignments:** role **Member**, select the French agent(s) and **Luc Bernard**, type **Eligible**.
4. Repeat for `RAG-ExecIdentityDesk` but **require approval** (Priya) and a **1-hour** maximum activation, and make **Rohan** and a second SOC identity analyst eligible.
5. Members activate in **PIM → My roles → Groups**.

> Seed one admin as a direct *active* member of `RAG-RegionalIT-FR` for the test (Luc), or make him eligible and activate before testing.

### Part D — Remove the over-privileged tenant-wide Helpdesk Administrator
```powershell
$hd = Get-Role "Helpdesk Administrator"
Get-MgRoleManagementDirectoryRoleAssignment -Filter "roleDefinitionId eq '$($hd.Id)' and directoryScopeId eq '/'" -All |
  ForEach-Object {
    # Review output first, then remove
    "{0}" -f $_.PrincipalId
    # Remove-MgRoleManagementDirectoryRoleAssignment -UnifiedRoleAssignmentId $_.Id
  }
```
Seed the pre-state first for realism: assign tenant-wide **Helpdesk Administrator** to `sd.agent01`, run the attack test (below) to show it **succeeds**, then remove it and re-test.

### Part E — Test matrix
Use InPrivate windows. In the lab tenant make sure the admin has activated PIM membership first.

| # | Actor | Action | Expected |
|---|---|---|---|
| 1 | `sd.agent01` with **tenant-wide** Helpdesk (before fix) | Reset **Anita Rao** (CFO) password | **Succeeds** (the audit finding) |
| 2 | Same agent **after** fix (no tenant-wide role, not in RAU) | Reset Anita Rao | **Denied** |
| 3 | Luc (AU-FR User Administrator) | Reset `fr.user01` | **Succeeds** |
| 4 | Luc | Reset `uk.user01` | **Denied** (user not visible/in scope) |
| 5 | Luc | Reset **Marguerite Vasseur** (Board Chair, France) | **Denied** (restricted AU and excluded from AU-FR) |
| 6 | Rohan (activated `RAG-ExecIdentityDesk`, approved) | Reset Anita Rao | **Succeeds** |
| 7 | Even a lab **Global Administrator** not holding an RAU-scoped role | Modify Anita Rao | **Denied** (can only manage the AU itself or assign scoped roles) |

Run a test from PowerShell as a delegated admin (example for test 3):
```powershell
Connect-MgGraph -Scopes "User-PasswordProfile.ReadWrite.All" -NoWelcome    # sign in as Luc
$newpw = Read-Host "New temporary password" -AsSecureString
Update-MgUser -UserId "fr.user01@$initial" -PasswordProfile @{
  Password = [Runtime.InteropServices.Marshal]::PtrToStringBSTR([Runtime.InteropServices.Marshal]::SecureStringToBSTR($newpw))
  ForceChangePasswordNextSignIn = $true }
```
Denied calls return `Authorization_RequestDenied` / "Insufficient privileges".

### Part F — Manage AUs (lifecycle)
| Task | How |
|---|---|
| Add/remove members (assigned AU) | **AU → Users/Groups/Devices → Add/Remove**; Graph: `New-MgDirectoryAdministrativeUnitMemberByRef` / `Remove-MgDirectoryAdministrativeUnitMemberByRef` |
| Change a dynamic rule | **AU → Properties → Dynamic membership rules** (re-evaluation delay applies) |
| Convert assigned ↔ dynamic | Possible for regular AUs by changing membership type; plan for membership churn |
| Hide membership | Optional **HiddenMembership** visibility so only members and AU role holders see membership |
| Review who holds what | **AU → Roles and administrators**; Graph: `Get-MgRoleManagementDirectoryRoleAssignment -Filter "directoryScopeId eq '/administrativeUnits/<id>'"` |
| Delete an AU | Remove scoped role assignments first; deleting a **restricted** AU requires Global Administrator or Privileged Role Administrator and is a high-severity audit event |

### Validation
* `AU-FR-Users` membership = expected; `RAU-VIP` has exactly three members.
* Test matrix 1 → "succeeds" and 2–7 → as expected.
* PIM shows eligible (not active) membership for service-desk groups.

### Troubleshooting
| Symptom | Cause / fix |
|---|---|
| Dynamic AU stays empty | Rule syntax error, attribute blank, or processing state *Paused*; check **Dynamic membership rules → Validate rules** |
| Scoped admin sees no users | Role holder not activated in PIM yet, or user is not an AU member |
| Cannot assign role to AU | Role not supported at AU scope |
| Cannot add a group-owner as AU admin and have them manage a role-assignable group | Role-assignable groups are protected; only Privileged Role Administrator / Global Administrator manage them |
| Can't turn on restricted management for an existing AU | It's a creation-time setting; create a new restricted AU and move objects |

### Rollback
Remove scoped role assignments → delete AUs → delete groups. Restoring tenant-wide Helpdesk Administrator is a **regression**; do not do it.

### Architect and exam notes
* **Restricted management AU ≠ hiding objects.** It restricts who can **modify** them. Global/Privileged Role Administrators can still administer the AU itself, so **alert** on those operations.
* AU-scoped **Authentication Administrator** can manage auth methods of non-admin members in scope; to reset privileged admins you need **Privileged Authentication Administrator** (tenant-wide).
* Scoped role + **PIM** is supported (needs P2) and is the recommended pattern.
* Group in an AU = manage the **group object**, not its members.

---

## 11. Lab 4 — Evaluate effective permissions

**Skill:** *Evaluate effective permissions for Microsoft Entra roles* · **Time:** 60 min · **Level:** Architect → Evangelist

### Scenario
Finding **P5**. Sofia asks: **"Who can reset Anita Rao's password today? Who could if they activated?"** You must answer with evidence in minutes, repeatably.

### Objectives
* Read role permissions and assignments (tenant, AU, object scope; active vs eligible; direct vs via group).
* Build an **effective-access report** that respects AU scope and restricted management.
* Export evidence for Internal Audit.

### Prerequisites
Labs 0–3 complete.

### Part A — Portal investigation (Foundation)
1. **Entra ID → Users → Anita Rao → Assigned roles** (direct assignments; shows active and eligible).
2. **Entra ID → Roles & administrators → Helpdesk Administrator → Description** (permission list) and **Assignments** (who holds it and at which scope).
3. **AU → RAU-VIP → Roles and administrators** (scoped holders).
4. **PIM → Groups / Microsoft Entra roles → Assignments** to separate **Active** from **Eligible**.
5. Check **group** assignments: any role held by a **role-assignable group** requires reading that group's members (**Group → Members**).

> The portal answers piece by piece. The script below answers the whole question.

### Part B — The effective-access script (Graph PowerShell)
Save as `Get-EffectiveAccess.ps1`.

```powershell
<#
.SYNOPSIS  Who can perform <Action> on <TargetUpn>? Considers tenant, AU and restricted AU scope,
           active and eligible assignments, and expands group principals.
#>
param(
  [Parameter(Mandatory)] [string]$TargetUpn,
  [string]$Action = "microsoft.directory/users/password/update"
)
Connect-MgGraph -Scopes "RoleManagement.Read.Directory","AdministrativeUnit.Read.All","User.Read.All",
  "GroupMember.Read.All","RoleEligibilitySchedule.Read.Directory","RoleAssignmentSchedule.Read.Directory" -NoWelcome

$target = Get-MgUser -UserId $TargetUpn

# 1) AUs that contain the target; detect restricted management
$auObjs = Get-MgUserMemberOf -UserId $target.Id -All |
  Where-Object { $_.AdditionalProperties.'@odata.type' -eq '#microsoft.graph.administrativeUnit' }
$auDetail = foreach ($a in $auObjs) { Get-MgDirectoryAdministrativeUnit -AdministrativeUnitId $a.Id }
$restricted = @($auDetail | Where-Object { $_.IsMemberManagementRestricted })

# 2) Scopes that can lawfully act on this target
if ($restricted.Count -gt 0) {
  $validScopes = $restricted | ForEach-Object { "/administrativeUnits/$($_.Id)" }   # tenant/regional scopes do NOT apply
} else {
  $validScopes = @("/") + ($auDetail | ForEach-Object { "/administrativeUnits/$($_.Id)" })
}

# 3) Role definitions that grant the action (support wildcard entries such as microsoft.directory/*)
$defs = Get-MgRoleManagementDirectoryRoleDefinition -All | Where-Object {
  $_.RolePermissions.AllowedResourceActions | Where-Object { $Action -like $_ }
}
$defIds = $defs.Id

# 4) Active and eligible assignments in valid scopes
$active   = Get-MgRoleManagementDirectoryRoleAssignment -All -ExpandProperty principal |
            Where-Object { $_.RoleDefinitionId -in $defIds -and $_.DirectoryScopeId -in $validScopes } |
            Select-Object *, @{n="State";e={"Active"}}
$eligible = Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance -All -ExpandProperty principal |
            Where-Object { $_.RoleDefinitionId -in $defIds -and $_.DirectoryScopeId -in $validScopes } |
            Select-Object *, @{n="State";e={"Eligible"}}

# 5) Expand groups to people
$rows = foreach ($x in @($active) + @($eligible)) {
  $type = $x.Principal.AdditionalProperties.'@odata.type'
  $role = ($defs | Where-Object Id -eq $x.RoleDefinitionId).DisplayName
  if ($type -eq '#microsoft.graph.group') {
    Get-MgGroupTransitiveMember -GroupId $x.PrincipalId -All | ForEach-Object {
      [pscustomobject]@{ Who=$_.AdditionalProperties.userPrincipalName; Via="Group: " + $x.Principal.AdditionalProperties.displayName
                         Role=$role; Scope=$x.DirectoryScopeId; State=$x.State }
    }
  } else {
    [pscustomobject]@{ Who=($x.Principal.AdditionalProperties.userPrincipalName ?? $x.Principal.AdditionalProperties.displayName)
                       Via="Direct"; Role=$role; Scope=$x.DirectoryScopeId; State=$x.State }
  }
}
Write-Host "Target: $($target.DisplayName) | Restricted AU: $($restricted.Count -gt 0) | Action: $Action" -ForegroundColor Cyan
$rows | Sort-Object Role,Who | Format-Table -AutoSize
$rows | Export-Csv ".\effective-access_$($target.UserPrincipalName.Split('@')[0])_$(Get-Date -f yyyyMMdd).csv" -NoTypeInformation
```

Run it:
```powershell
.\Get-EffectiveAccess.ps1 -TargetUpn "anita.rao@$initial"
.\Get-EffectiveAccess.ps1 -TargetUpn "fr.user01@$initial"
.\Get-EffectiveAccess.ps1 -TargetUpn "anita.rao@$initial" -Action "microsoft.directory/users/authenticationMethods/basic/update"
```

**Expected reading**
* For **Anita Rao** (restricted AU): Global Administrators are *not* listed by this tool because tenant scope `/` is excluded. Explain this to Sofia: they cannot **modify** her object but could still **change the AU or assign themselves a scoped role**, so the report is paired with an audit alert (Lab 8). Only the **Executive Identity Desk** group appears, **Eligible**.
* For **fr.user01**: tenant-scope assignments, `AU-FR-Users` scoped assignments, each with Active/Eligible state.

> **Limits of this report.** The password-reset *action* is not the same as the *policy* in the product: Helpdesk Administrator cannot reset passwords of some privileged admins even though the action string matches. Treat the report as a **superset**, then apply the role's documented limits. Microsoft Graph also exposes transitive role assignments (`roleManagement/directory/transitiveRoleAssignments`); check the current API version and availability in your cloud before depending on it.

### Part C — Role-holder review (Evangelist)
Create a quarterly **access review** of privileged roles:
1. **Identity Governance → Access reviews → New access review** → **Review scope: Microsoft Entra roles** → select Global Administrator, Privileged Role Administrator, Helpdesk Administrator, Privileged Authentication Administrator.
2. Reviewers: **Priya Raman**; fallback reviewer: the CIO. Auto-apply results, **remove access** if not reviewed.

### Validation
* The script lists the Executive Identity Desk as the only eligible path for Anita Rao.
* `effective-access_*.csv` is stored in the audit evidence library with the date.
* You can say: "**Nobody** can modify the CFO except the identity desk after an approved PIM activation; here is the proof, and here is the alert if someone changes that."

### Troubleshooting
| Symptom | Fix |
|---|---|
| `Forbidden` on eligibility calls | Consent the `RoleEligibilitySchedule.Read.Directory` and `RoleAssignmentSchedule.Read.Directory` scopes |
| Empty results | Role definition filter too narrow; print `$defs.DisplayName` |
| Null `userPrincipalName` | Principal is a service principal; the script falls back to display name |

### Architect and exam notes
* **Effective permission = role definition × scope × assignment state × group expansion × object protections (restricted AU) × product-specific limits.**
* The **Description** tab on a role lists its `microsoft.directory/...` permissions; use it with the permission reference to reason about least privilege.
* **Eligible is not active**: report both, but only active is exercisable right now.


---

## 12. Lab 5 — Domains in Microsoft Entra ID and Microsoft 365

**Skill:** *Configure and manage domains in Microsoft Entra ID and Microsoft 365* · **Time:** 75 min · **Level:** Architect

### Scenario
Finding **P6**. Hana's team must bring `kestrelfreight.com` into the AML tenant (currently verified in an **unmanaged tenant**), and Rohan must retire `aml-old.com` safely. Mail must not break.

### Objectives
* Add and verify a custom domain (DNS TXT), then publish Exchange Online DNS records (MX, SPF, Autodiscover, DKIM, DMARC).
* Set the primary domain and align UPN suffixes.
* Understand managed vs federated authentication and the unmanaged-tenant takeover flow.
* Discover every reference to a domain **before** removing it.

### Prerequisites
* A DNS zone you control. Use a real domain you own for the lab, for example `aml-lab.<your-domain>` for the primary and a **second, unrelated domain** for the acquired brand (see the note on child domains).
* DNS admin access (Azure DNS, Cloudflare, GoDaddy or similar).

> **Child domains.** A subdomain of a domain that is already verified in the same tenant is verified automatically. To practise TXT verification, use a separate domain name, not a subdomain of one you already verified.
> **One tenant at a time.** A domain name can be verified in only one tenant. This is why the Kestrel problem exists.

### Part A — Add and verify a domain

**A1. Portal (Entra)**
1. **Entra ID → Custom domain names → Add custom domain.**
2. Enter `<acquired-domain>` → **Add domain**.
3. Copy the **TXT** verification record (`MS=msXXXXXXXX`), create it in DNS at the root (`@`), wait for propagation (often under 10 minutes; up to hours).
4. Back in the portal select **Verify**.

**A1 (alternative). Graph PowerShell + Azure DNS**
```powershell
$dom = "<acquired-domain>"
New-MgDomain -BodyParameter @{ id = $dom } | Out-Null
$rec = Get-MgDomainVerificationDnsRecord -DomainId $dom | Where-Object RecordType -eq "Txt"
$rec | Format-List Label,RecordType,Text,Ttl

# If the zone is hosted in Azure DNS:
#   az network dns record-set txt add-record -g <rg> -z <zone> -n "@" -v "<value from $rec.Text>"
Start-Sleep 120
Confirm-MgDomain -DomainId $dom
Get-MgDomain -DomainId $dom | Select-Object Id,IsVerified,IsDefault,AuthenticationType,SupportedServices
```

### Part B — Publish Microsoft 365 service records (Exchange Online)

**B1. Portal (Microsoft 365 admin center)**
1. <https://admin.microsoft.com> → **Settings → Domains → `<domain>` → Continue setup** (or **Manage DNS**).
2. Select **Exchange and Exchange Online Protection** and copy the records.
3. Create them at your DNS provider and select **Verify** in the admin center.

**B2. Records to expect (values come from your tenant)**
| Type | Host | Purpose |
|---|---|---|
| MX | `@` | Mail routing to Exchange Online Protection |
| CNAME | `autodiscover` | Outlook client autodiscover |
| TXT | `@` | SPF, normally `v=spf1 include:spf.protection.outlook.com -all` |
| CNAME | `selector1._domainkey`, `selector2._domainkey` | DKIM signing keys |
| TXT | `_dmarc` | `v=DMARC1; p=quarantine; rua=mailto:<reporting-mailbox>` (start at `p=none` and tighten) |

```powershell
Get-MgDomainServiceConfigurationRecord -DomainId $dom | Select-Object RecordType,Label,SupportedService,Text,MailExchange,CanonicalName
```
Then in the **Microsoft Defender portal → Email & collaboration → Policies & rules → Threat policies → Email authentication settings → DKIM**, enable DKIM signing for the domain.

> **Production rule:** moving the MX record is the cut-over moment. Lower TTLs 48 hours ahead, keep the old routing until mailbox migration is complete, and test with a pilot mailbox.

### Part C — Set the primary domain and align UPNs

1. **Entra ID → Custom domain names → `aurelian-logistics.com` → Make primary.**
   Graph: `Update-MgDomain -DomainId "<domain>" -IsDefault:$true`.
2. **Cloud-only** users: change the UPN suffix (Graph PowerShell):
```powershell
Get-MgUser -All -Filter "companyName eq 'Kestrel Freight'" -ConsistencyLevel eventual -CountVariable n |
  ForEach-Object {
    $prefix = $_.UserPrincipalName.Split('@')[0]
    Update-MgUser -UserId $_.Id -UserPrincipalName "$prefix@<acquired-or-primary-domain>"
  }
```
3. **Synchronised** users: do **not** change them in the cloud. Add the UPN suffix in on-premises Active Directory (Domains and Trusts), update the user's UPN on-premises, and let Microsoft Entra Connect sync.
4. Keep the old address as a **proxy address alias** so mail still arrives; tell users to sign in with the new UPN and expect Teams, Outlook and OneDrive to re-authenticate.

### Part D — Authentication type and the Kestrel AD FS decision
```powershell
Get-MgDomain | Select-Object Id,IsVerified,IsDefault,IsInitial,AuthenticationType
```
| Authentication type | Meaning | AML decision |
|---|---|---|
| **Managed** | Cloud authentication (password hash sync, pass-through or cloud-only) | **Target** for all domains |
| **Federated** | Authentication redirected to AD FS or a third party | Kestrel's current state; migrate to managed using **staged rollout** by group, then convert the domain |

Federation is a security and availability liability (extra attack surface, on-premises dependency). Design the exit before you add the domain.

### Part E — Unmanaged-tenant takeover (design walkthrough)
When you add a domain that is already verified in an **unmanaged (viral/self-service) tenant**, the service detects it and offers a takeover path:
1. Add the domain in Microsoft 365 admin center or Entra.
2. Prove ownership with a **DNS TXT** record (same mechanism).
3. Choose the takeover option the wizard offers; accounts that belonged to the unmanaged tenant are brought under your control, and you decide how to handle them.
4. Inventory affected accounts, licenses (self-service trial licenses), and data **before** you start; communicate to users.

Checklist for Hana and Rohan: list Kestrel employees that already hold self-service accounts; freeze new self-service sign-ups (tenant-level self-service sign-up and purchase controls); schedule the takeover outside payroll week; have the DNS owner on a bridge call.

### Part F — Safely retire `aml-old.com`
```powershell
$old = "aml-old.com"
# 1) References in users
Get-MgUser -All -Property Id,UserPrincipalName,ProxyAddresses,Mail |
  Where-Object { $_.UserPrincipalName -like "*@$old" -or $_.Mail -like "*@$old" -or ($_.ProxyAddresses -join ',') -like "*@$old*" } |
  Select-Object UserPrincipalName,Mail
# 2) References in groups
Get-MgGroup -All -Property Id,DisplayName,Mail,ProxyAddresses |
  Where-Object { $_.Mail -like "*@$old" -or ($_.ProxyAddresses -join ',') -like "*@$old*" } | Select-Object DisplayName,Mail
# 3) References in applications
Get-MgApplication -All | Where-Object { ($_.IdentifierUris -join ',') -like "*$old*" } | Select-Object DisplayName,IdentifierUris
```
Remediate: rename user UPNs and primary addresses, update group addresses and application identifier URIs. Then remove:
* **Portal:** **Custom domain names → `aml-old.com` → Delete.**
* **Graph:** `Remove-MgDomain -DomainId $old`. Microsoft Graph also offers a `forceDelete` action that renames remaining references to the initial `.onmicrosoft.com` domain (subject to documented object limits), useful as a last resort but **not** a substitute for the discovery step.

### Validation
| Check | Expected |
|---|---|
| `Get-MgDomain -DomainId <acquired>` | `IsVerified = True`, `AuthenticationType = Managed` |
| `nslookup -type=MX <domain>` | Points to `*.mail.protection.outlook.com` |
| Send a message from an external mailbox | Delivered; headers show SPF/DKIM/DMARC pass |
| Domain list | Initial `.onmicrosoft.com`, primary AML domain, Kestrel domain, no `aml-old.com` |

### Troubleshooting
| Symptom | Fix |
|---|---|
| "Domain already verified in another tenant" | The domain lives in another tenant; use the takeover path or contact its owner |
| Verification keeps failing | Wrong host (`@` vs `www`), registrar adds a trailing dot or quotes, stale cached DNS; check with `nslookup -type=TXT` |
| Cannot delete domain | Still referenced by users, groups, apps, or it is the primary domain |
| Cannot change a synced user's UPN in the cloud | Change it on-premises |

### Rollback
Delete the test domain (**Custom domain names → Delete**), remove DNS records, restore the previous MX if changed.

### Architect and exam notes
* A tenant has one **initial** (`.onmicrosoft.com`) domain, which cannot be removed; do not use it as the primary for people.
* A **verified** domain can be used for UPN, email and app identifiers; verification proves **DNS ownership**, nothing more.
* Root domain verified ⇒ child domains verify automatically in the same tenant.
* Know the DNS records for Microsoft 365: **MX, SPF TXT, DKIM CNAMEs, Autodiscover CNAME, DMARC**.

---

## 13. Lab 6 — Company branding

**Skill:** *Configure company branding settings* · **Time:** 45 min · **Level:** Foundation → Architect

### Scenario
Finding **P7**. The generic sign-in page makes phishing look identical to the real thing, French staff see English, and port kiosks offer "Stay signed in". Dev Patel (Brand Manager) will own the look; the security team controls the kiosk behaviour.

### Objectives
* Delegate branding to **Organizational Branding Administrator**.
* Configure the **default** sign-in experience and a **French (fr-FR)** localisation.
* Remove the "Stay signed in" prompt; add privacy and terms links.
* Verify what users actually see.

### Prerequisites
Microsoft Entra ID P1, a global admin, and image assets (below).

### Part A — Prepare the assets
| Asset | Typical limit | Notes |
|---|---|---|
| Background image | 1920×1080, under 300 KB, PNG/JPG | Keep important content away from the centre where the form sits |
| Banner logo | up to 245×36, under 50 KB, transparent PNG | Used in header/sign-in form |
| Square logo (light and dark) | 240×240, under 50 KB | Used on narrow layouts |
| Favicon | 32×32, under 5 KB, PNG/ICO | Browser tab |
| Sign-in page text | up to 1,024 characters | Plain text; markdown-like formatting limited |
| Username hint | up to 64 characters | Example: `name@aurelian-logistics.com` |

Always verify the current limits in the documentation. Generate placeholder assets for the lab:
```python
# pip install pillow
from PIL import Image, ImageDraw
bg = Image.new("RGB",(1920,1080),"#0B3C5D"); bg.save("bg.jpg", quality=70)
Image.new("RGBA",(245,36),(0,0,0,0)).save("banner.png")
sq = Image.new("RGBA",(240,240),"#0B3C5D"); ImageDraw.Draw(sq).ellipse((60,60,180,180),fill="#F2B134"); sq.save("square.png")
Image.new("RGBA",(32,32),"#F2B134").save("favicon.png")
```

### Part B — Delegate branding
```powershell
$dev  = Get-MgUser -UserId "dev.patel@$initial"
$role = Get-MgRoleManagementDirectoryRoleDefinition -Filter "displayName eq 'Organizational Branding Administrator'"
New-MgRoleManagementDirectoryRoleAssignment -PrincipalId $dev.Id -RoleDefinitionId $role.Id -DirectoryScopeId "/"
```
Better in production: make Dev **eligible** through PIM; branding changes are low risk but visible.

### Part C — Configure the default experience (Portal)
1. **Entra ID → Company branding → Default sign-in experience → Edit** (or **Add** if none exists).
2. **Basics:** upload **Favicon** and **Background image**; **Page background color** `#0B3C5D` (fallback if the image fails or on slow networks).
3. **Layout:** choose the full-screen template; enable header and footer.
4. **Header:** upload the **Banner logo**.
5. **Footer:** set **Privacy & Cookies URL** and **Terms of Use URL** to your public pages.
6. **Sign-in form:** upload **Banner logo** and **Square logo (light/dark)**; **Sign-in page text:**
   `Authorised Aurelian Marine & Logistics users only. Activity is monitored. Need help? Call the service desk on the number on your badge. We never ask for your password by phone.`
   **Username hint:** `name@aurelian-logistics.com`. Set **Show option to remain signed in** to **No**. Keep the self-service password reset link visible.
7. **Review + create.**

### Part D — Add the French localisation (Portal)
1. **Company branding → Add browser language → French (France).**
2. Provide French sign-in text:
   `Réservé aux utilisateurs autorisés d'Aurelian Marine & Logistics. Les activités sont surveillées. Nous ne demandons jamais votre mot de passe par téléphone.`
3. Localised assets (logos, images) are optional; unset values fall back to the default.

### Part E — Scripted equivalent (Graph PowerShell)
```powershell
$orgId = (Get-MgOrganization).Id
Update-MgOrganizationBranding -OrganizationId $orgId -BodyParameter @{
  backgroundColor   = "#0B3C5D"
  signInPageText    = "Authorised Aurelian Marine & Logistics users only. Activity is monitored."
  usernameHintText  = "name@aurelian-logistics.com"
  loginPageLayoutConfiguration = @{ layoutTemplateType = "default"; isHeaderShown = $true; isFooterShown = $true }
}
New-MgOrganizationBrandingLocalization -OrganizationId $orgId -BodyParameter @{
  id = "fr-FR"; signInPageText = "Réservé aux utilisateurs autorisés d'Aurelian Marine & Logistics."
}
# Images are uploaded as binary streams
Invoke-MgGraphRequest -Method PUT -Uri "https://graph.microsoft.com/v1.0/organization/$orgId/branding/backgroundImage" `
  -InputFilePath .\bg.jpg -ContentType "image/jpeg"
Invoke-MgGraphRequest -Method PUT -Uri "https://graph.microsoft.com/v1.0/organization/$orgId/branding/bannerLogo" `
  -InputFilePath .\banner.png -ContentType "image/png"
```

### Part F — Microsoft 365 theme (separate setting)
**Microsoft 365 admin center → Settings → Org settings → Organization profile → Custom themes.** This brands Microsoft 365 apps and the app launcher; it is **independent** of Entra sign-in branding.

### Validation
1. Open an **InPrivate** window at `https://login.microsoftonline.com/<tenant-id>` (tenant-specific, so branding shows before a username is entered), or enter an AML UPN at <https://myapps.microsoft.com>.
2. Switch the browser language to **French** and confirm the fr-FR text.
3. Confirm the kiosk prompt "Stay signed in?" no longer appears.
4. Allow up to about 15 minutes for propagation.

### Troubleshooting
| Symptom | Fix |
|---|---|
| Image rejected | File type or size over the limit; compress and recheck dimensions |
| Branding not shown | Not a tenant-specific sign-in URL, cached page, or still propagating |
| Language not localised | Browser language differs from the configured locale; add it explicitly |
| Dev cannot edit | Role not active (PIM) or missing P1 license |

### Rollback
Delete the localisation or the default branding (**Company branding → Delete**); the tenant reverts to the Microsoft default.

### Architect and exam notes
* Branding is **per-tenant** and also shapes the B2B guest experience on tenant-specific URLs.
* Branding is **not a security control**, but consistent, recognisable sign-in pages help staff spot fakes; combine with **phishing-resistant authentication** so a copy of the page is useless.
* Remember: **Organizational Branding Administrator** manages branding without Global Administrator.
* The old per-tenant "Stay signed in" control is part of the sign-in form branding settings.


---

## 14. Lab 7 — Tenant properties, user, group and device settings

**Skill:** *Configure tenant properties, user settings, group settings, and device settings* · **Time:** 120 min · **Level:** Architect

Four sub-labs, one per settings area. Baseline first, change second, prove third.

### Lab 7A — Tenant properties (Finding P8)

**Scenario.** The technical contact is a leaver, there is no privacy statement, and an Azure elevated-access toggle was left on.

**Steps (Portal)**
1. **Entra ID → Overview → Properties.**
2. Set **Technical contact** to a monitored list (`identity-ops@aurelian-logistics.com`), **Global privacy contact** to `privacy@aurelian-logistics.com`, **Privacy statement URL** to the public notice.
3. Note read-only values: **Tenant ID**, **Country or region** (set at creation, cannot be changed).
4. **Access management for Azure resources:** set to **No** unless an approved break-glass elevation is in progress. Only a Global Administrator can set it.
5. **Manage security defaults:** keep **disabled** once Conditional Access policies replace them (keep security defaults on if you have no Conditional Access).

**Graph PowerShell**
```powershell
$orgId = (Get-MgOrganization).Id
Update-MgOrganization -OrganizationId $orgId -BodyParameter @{
  technicalNotificationMails = @("identity-ops@aurelian-logistics.com")
  securityComplianceNotificationMails = @("soc@aurelian-logistics.com")
  privacyProfile = @{ contactEmail = "privacy@aurelian-logistics.com"; statementUrl = "https://aurelian-logistics.com/privacy" }
}
Get-MgOrganization | Select-Object DisplayName,TechnicalNotificationMails,PrivacyProfile,PreferredLanguage
```

**Detect elevated access** (Log Analytics, Azure activity logs):
```kusto
AzureActivity
| where OperationNameValue =~ "MICROSOFT.AUTHORIZATION/ELEVATEACCESS/ACTION"
| project TimeGenerated, Caller, CallerIpAddress, ActivityStatusValue
```

### Lab 7B — User settings (Finding P9)

**Scenario.** Any user can register apps (consent-phishing risk), create tenants, and open the admin center.

**Steps (Portal)**
1. **Entra ID → Users → User settings.**
2. **App registrations → Users can register applications: No.** (App owners use the custom role from Lab 1.)
3. **Restrict non-admin users from creating tenants: Yes.**
4. **LinkedIn account connections: No.**
5. **Restrict access to Microsoft Entra admin center: Yes.** This hides the UI only. It is **not** a security boundary because users can still call APIs; rely on permissions and Conditional Access.
6. **Entra ID → External Identities → External collaboration settings:** set **Guest user access** to *restricted*, and **Guest invite settings** to *Only users assigned to specific admin roles can invite guest users* (add the Guest Inviter role to the contractor-onboarding team).

**Graph PowerShell (authorization policy)**
```powershell
Invoke-MgGraphRequest -Method PATCH -Uri "https://graph.microsoft.com/v1.0/policies/authorizationPolicy" -Body (@{
  defaultUserRolePermissions = @{
    allowedToCreateApps = $false
    allowedToCreateTenants = $false
    allowedToCreateSecurityGroups = $false
    allowedToReadBitlockerKeysForOwnedDevice = $false
  }
  allowInvitesFrom = "adminsAndGuestInviters"
  guestUserRoleId  = "2af84b1e-32c8-42b7-82bc-daa82404023b"   # restricted guest access; verify the GUID in docs
  blockMsolPowerShell = $true
} | ConvertTo-Json -Depth 5) -ContentType "application/json"
```
**Validation:** sign in as `fr.user01` → **App registrations → New registration** is blocked; opening `entra.microsoft.com` shows an access-restricted message.

### Lab 7C — Group settings (Finding P10)

**Scenario.** 4,200 Microsoft 365 groups, no names standard, no expiry, public confidential groups.

**Steps (Portal)**
1. **Entra ID → Groups → General:**
   * **Owners can manage group membership requests in My Groups: No.**
   * **Restrict user ability to access groups features in My Groups: Yes.**
   * **Users can create security groups in Azure portals, API or PowerShell: No.**
   * **Users can create Microsoft 365 groups in Azure portals, API or PowerShell: No** (allow only a creators group, below).
2. **Groups → Naming policy:** blocked words (`CEO, Payroll, Board, HR`), group name prefix: attribute `[CountryCode]` plus string `AML-`, e.g. `AML-FR-Finance`.
3. **Groups → Expiration:** group lifetime **365 days**, emails to the owners and a fallback address, scope **Selected** for a pilot, then **All**.
4. Review **Sensitivity labels** (Microsoft Purview) to control privacy and external sharing per group.

**Graph PowerShell: creation restriction + naming policy**
```powershell
$tpl  = Get-MgDirectorySettingTemplate | Where-Object DisplayName -eq "Group.Unified"
$creators = New-MgGroup -DisplayName "SG-M365GroupCreators" -MailEnabled:$false -MailNickname "SGM365GroupCreators" -SecurityEnabled:$true
$existing = Get-MgDirectorySetting | Where-Object DisplayName -eq "Group.Unified"

$changes = @{
  EnableGroupCreation           = "false"
  GroupCreationAllowedGroupId   = $creators.Id
  PrefixSuffixNamingRequirement = "AML-[CountryCode]-[GroupName]"
  CustomBlockedWordsList        = "CEO,Payroll,Board,HR"
  EnableMSStandardBlockedWords  = "true"
  AllowGuestsToBeGroupOwner     = "false"
}
$merged = @{}
$tpl.Values      | ForEach-Object { $merged[$_.Name] = $_.DefaultValue }
if ($existing) { $existing.Values | ForEach-Object { $merged[$_.Name] = $_.Value } }
$changes.GetEnumerator() | ForEach-Object { $merged[$_.Key] = $_.Value }
$values = $merged.GetEnumerator() | ForEach-Object { @{ name = $_.Key; value = [string]$_.Value } }

if ($existing) { Update-MgDirectorySetting -DirectorySettingId $existing.Id -Values $values }
else           { New-MgDirectorySetting -TemplateId $tpl.Id -Values $values | Out-Null }
```
**Group expiration policy (pilot)**
```powershell
$pol = New-MgGroupLifecyclePolicy -GroupLifetimeInDays 365 -ManagedGroupTypes "Selected" -AlternateNotificationEmails "identity-ops@aurelian-logistics.com"
# Add a pilot group to the policy
$pilot = Get-MgGroup -Filter "displayName eq 'AML-FR-Pilot'"
Add-MgGroupToLifecyclePolicy -GroupLifecyclePolicyId $pol.Id -GroupId $pilot.Id
```
**Fix the public confidential groups**
```powershell
Get-MgGroup -All -Property Id,DisplayName,Visibility,GroupTypes |
  Where-Object { $_.GroupTypes -contains "Unified" -and $_.Visibility -eq "Public" -and $_.DisplayName -match "Confidential|Finance|HR" } |
  ForEach-Object { Update-MgGroup -GroupId $_.Id -Visibility "Private"; "Set private: $($_.DisplayName)" }
```
**Validation**
* A user **not** in `SG-M365GroupCreators` cannot create a Microsoft 365 group in Teams or Outlook (UI option removed/denied).
* A group created by a creator without the prefix is rejected or renamed; Global Administrator, User Administrator and similar admin roles are **exempt** from the naming policy.
* Owners of pilot groups receive renewal notices as expiry approaches; groups with recent activity renew automatically.

### Lab 7D — Device settings (Finding P11)

**Scenario.** Users can attach 50 devices, there is no LAPS, and users can recover BitLocker keys.

**Steps (Portal)**
1. **Entra ID → Devices → Device settings.**
2. **Users may join devices to Microsoft Entra:** *Selected* → group `SG-Device-Joiners` (IT-approved onboarding group).
3. **Users may register their devices:** *All* (personal devices are registered, not joined).
4. **Require multifactor authentication to register or join devices: No.** Enforce it with Conditional Access (step 8) so you get authentication strengths and report-only mode.
5. **Maximum number of devices per user:** set a sane limit (for example **10**).
6. **Local administrator settings:** remove automatic local-administrator rights for the registering user and for the Global Administrator role if your support model allows it; manage additional local admins explicitly through the **Microsoft Entra Joined Device Local Administrator** role.
7. **Enable Microsoft Entra Local Administrator Password Solution (LAPS): Yes.**
8. **Restrict users from recovering the BitLocker key(s) for their owned devices: Yes.**
9. **Conditional Access:** **Protection → Conditional Access → New policy** → **Users:** All users (exclude break-glass per your policy) → **Target resources → User actions → Register or join devices** → **Grant: Require authentication strength: Multifactor authentication** (or a stronger passwordless strength) → **Report-only** first, then **On**.
10. **Intune** (**Endpoint security → Account protection → Create policy → Windows LAPS**): backup directory **Microsoft Entra ID**, password length 20, age 30 days, a defined managed local administrator account.

**Retrieve a LAPS password (audited)**
**Entra ID → Devices → All devices → `<device>` → Local administrator password recovery → Show.** Roles allowed include Cloud Device Administrator, Intune Administrator and Global Administrator; a custom role with the `microsoft.directory/deviceLocalCredentials/password/read` permission is the least-privilege option. Each retrieval is logged in the audit log.

**Export a baseline of the registration policy (beta)**
```powershell
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/beta/policies/deviceRegistrationPolicy" |
  ConvertTo-Json -Depth 6 | Out-File .\device-registration-policy_$(Get-Date -f yyyyMMdd).json
```
**Validation**
* A user outside `SG-Device-Joiners` cannot Entra-join Windows (OOBE shows "not allowed"), but can still register a personal device.
* A device join prompts MFA through Conditional Access; the sign-in log shows the **Register or join devices** user action.
* LAPS password appears on the device object after policy sync; each view creates an audit entry.

### Lab 7 — Troubleshooting
| Symptom | Fix |
|---|---|
| Setting reverts or is greyed out | Controlled by another admin experience (for example Intune enrollment restrictions) or insufficient role |
| Group creation restriction ignored | User is in the allowed group, or an exempt admin role; changes take time to propagate |
| Naming policy not applied | The creator holds an exempt admin role; policy applies to groups created or renamed afterwards |
| Join still fails after allowing | Device quota hit, Intune enrollment restriction blocking, or MFA policy requiring a method not registered |

### Lab 7 — Rollback
Revert each setting to the exported baseline values (take screenshots or JSON exports **before** changing). Delete the `Group.Unified` setting object to remove naming and creation restrictions; remove the lifecycle policy with `Remove-MgGroupLifecyclePolicy`.

### Architect and exam notes
* **Settings are tenant-wide levers; Conditional Access is the precision tool.** Prefer CA for conditions and MFA; use settings for baseline rules.
* Group creation limits use the **Group.Unified** directory setting plus a **security group** of allowed creators.
* Naming policy and expiration require **P1**.
* Entra **device settings** govern join/register behaviour; **Intune enrollment restrictions** govern MDM enrollment. Both can block a device, so troubleshoot both.
* "Restrict access to the admin center" ≠ security control.

---

## 15. Lab 8 — Capstone: attack-and-prove validation

**Time:** 60 min · **Level:** Evangelist

### Scenario
Sofia (Internal Audit) will retest all findings. You will replay the September attack, prove every control with evidence, and set up detections so regressions are caught.

### Part A — Send Entra logs to Log Analytics (Portal)
1. **Entra ID → Monitoring & health → Diagnostic settings → Add diagnostic setting.**
2. Select **AuditLogs**, **SignInLogs**, **NonInteractiveUserSignInLogs**, **ProvisioningLogs**.
3. Destination: **Send to Log Analytics workspace** (the lab workspace).

### Part B — Replay the attack
Repeat the test matrix in [Lab 3 Part E](#part-e--test-matrix). Record the result and timestamps for each row.

### Part C — Detections (KQL)
**All privileged or structural changes in the last 7 days**
```kusto
AuditLogs
| where TimeGenerated > ago(7d)
| where OperationName has_any ("role", "administrative unit", "domain", "branding", "policy", "group setting", "device registration")
| extend Actor = coalesce(tostring(InitiatedBy.user.userPrincipalName), tostring(InitiatedBy.app.displayName))
| extend Target = tostring(TargetResources[0].displayName)
| project TimeGenerated, OperationName, Result, Actor, Target
| order by TimeGenerated desc
```
**Any change touching the restricted VIP AU (alert on every hit)**
```kusto
AuditLogs
| where TimeGenerated > ago(1d)
| where OperationName has "administrative unit" or OperationName has "role"
| where tostring(TargetResources) has "RAU-VIP"
| project TimeGenerated, OperationName, Actor = tostring(InitiatedBy.user.userPrincipalName), Result
```
**Failed attempts to modify a VIP (the service-desk replay)**
```kusto
AuditLogs
| where TimeGenerated > ago(1d)
| where OperationName in ("Reset password (by admin)", "Update user", "Reset user password")
| where Result == "failure"
| where tostring(TargetResources) has_any ("anita.rao", "tobias.lindqvist", "marguerite.vasseur")
| project TimeGenerated, OperationName, Actor = tostring(InitiatedBy.user.userPrincipalName), Target = tostring(TargetResources[0].userPrincipalName)
```
**Break-glass sign-in** (from Lab 1) and **Azure elevated access** (from Lab 7A) complete the set.

> Operation names vary slightly by service version; run `AuditLogs | distinct OperationName` and adjust.

### Part D — Evidence pack (deliverable for Sofia)
| Finding | Control | Evidence |
|---|---|---|
| P1 | 2 break-glass + 3 eligible GAs, approval for activation | GA inventory export, PIM settings screenshot, activation audit entry |
| P2 | RAU-VIP restricted AU, identity desk group | Test matrix rows 1, 2, 5, 6, 7; failed-reset KQL result |
| P3 | Dynamic regional AUs, scoped roles | Rows 3, 4; AU membership export |
| P4 | Custom role scoped to one app | Karan success/denied tests |
| P5 | `Get-EffectiveAccess.ps1`, quarterly access review | CSV outputs, access review definition |
| P6 | Verified domains, `aml-old.com` removed | `Get-MgDomain` output, reference discovery output |
| P7 | Branded, localised sign-in, no KMSI | Screenshots (EN/FR) |
| P8–P11 | Hardened settings | Before/after exports, authorization policy JSON, Group.Unified setting, device registration policy JSON |

### Part E — Residual risk (say this out loud)
* Global/Privileged Role Administrators can still administer AUs and assign scoped roles. **Mitigation:** 5-person cap, PIM approval, alerts on RAU operations, quarterly access review.
* Dynamic AU quality depends on HR attributes. **Mitigation:** attribute-quality report, rule validation in change management.
* Break-glass accounts are a deliberate exception. **Mitigation:** phishing-resistant credentials, sealed storage, alerting, semi-annual test.

---

## 16. Evangelist toolkit

### One message, four audiences
| Audience | Message |
|---|---|
| **CISO (Priya)** | "We moved from 14 standing super-admins to 2 monitored break-glass and 3 eligible, approval-gated. The September attack path is closed and **provably** so." |
| **Auditor (Sofia)** | "Ask the question; run the script; here is the CSV and the alert if it changes." |
| **Works council (Claire, Luc)** | "French staff are administered by French staff, scoped by an AU, with no tenant-wide User Administrator." |
| **Service desk (Arjun)** | "You keep your speed. You get just-in-time access for your region; executives route to a specialised desk." |

### Anti-patterns to call out
1. "Temporary" Global Administrator that is never removed.
2. A security group named *Do-Not-Touch* as a protection mechanism (it protects nothing).
3. AU per manager (unmaintainable); AUs used as data-visibility boundaries.
4. Custom roles copied from Global Administrator minus a few permissions.
5. Branding treated as security; the admin-center restriction treated as security.
6. Domain removal without reference discovery; UPN changes for synced users in the cloud.
7. Settings changed without baseline export.

### 30-60-90 plan
| Days | Deliver |
|---|---|
| **0–30** | Break-glass, PIM for Global Administrator and Privileged Role Administrator, remove standing GAs, baseline exports, Log Analytics |
| **31–60** | Regional AUs, RAU-VIP, service-desk and regional groups with PIM for Groups, custom app role, access reviews |
| **61–90** | Kestrel domain takeover and migration off AD FS, branding and localisation, group/user/device settings, evidence pack |

### KPIs
Number of permanent Global Administrators (target ≤ 2); % privileged assignments that are eligible (target > 95%); median PIM activation time; # AUs with a named owner; stale scoped role assignments found per review; # orphaned app registrations; mean time to answer "who can do X to Y?" (target < 15 minutes).

---

## 17. Exam-style scenario questions

Try each before opening the answer.

**Q1.** Service-desk agents must be able to reset passwords for employees in Germany only. Which design is **least privileged**?
<details><summary>Answer</summary>
Create an administrative unit for German users (dynamic if the country attribute is reliable) and assign **Helpdesk Administrator** (or Password Administrator) scoped to that AU, preferably to a role-assignable group with PIM for Groups. Tenant-wide Helpdesk Administrator is over-privileged.
</details>

**Q2.** The CFO's account must not be modifiable by tenant-wide User Administrators or Helpdesk Administrators. What do you configure?
<details><summary>Answer</summary>
Add the account to a **restricted management administrative unit** (set at creation). Only administrators with a role **scoped to that AU** can modify it.
</details>

**Q3.** An administrator wants to add a group to an AU so that AU-scoped admins can reset passwords of the group's members. Does it work?
<details><summary>Answer</summary>
No. Adding a group to an AU scopes the **group object**, not its members. Add the **users** to the AU.
</details>

**Q4.** A developer should only rotate secrets on one app registration. What do you create?
<details><summary>Answer</summary>
A **custom role** with `microsoft.directory/applications/credentials/update` (plus read as needed), assigned at the **scope of that application registration**. Requires Entra ID P1.
</details>

**Q5.** Who can manage the membership of a role-assignable group?
<details><summary>Answer</summary>
Only **Global Administrator** and **Privileged Role Administrator** (and the group owner **cannot**, unless they also hold one of those roles).
</details>

**Q6.** You add `contoso-eu.com` and the portal reports it is already verified in another tenant. What does that mean and what can you do?
<details><summary>Answer</summary>
A domain can be verified in only one tenant. If it belongs to an **unmanaged** tenant, use the **takeover** flow with a DNS TXT proof; if it belongs to a managed tenant, the owner must remove it or you use another domain/subdomain.
</details>

**Q7.** `eu.contoso.com` is added after `contoso.com` is verified in the same tenant. What happens?
<details><summary>Answer</summary>
The child domain is verified automatically; no TXT record is required.
</details>

**Q8.** You must prevent users from creating Microsoft 365 groups, except members of one team. How?
<details><summary>Answer</summary>
Set `EnableGroupCreation = false` and `GroupCreationAllowedGroupId` to the team's **security group** in the **Group.Unified** directory setting. Also set the Groups **General** setting for creating security groups as needed.
</details>

**Q9.** Where do you enforce MFA when users join devices, and what must you set in Device settings?
<details><summary>Answer</summary>
Use **Conditional Access → User actions → Register or join devices** with an authentication strength, and set the device-settings toggle "Require multifactor authentication to register or join devices" to **No** to avoid duplicate prompts.
</details>

**Q10.** A synchronised user's UPN suffix must change from `aml-old.com` to `aurelian-logistics.com`. Where do you change it?
<details><summary>Answer</summary>
In **on-premises Active Directory** (UPN suffix), then sync with Microsoft Entra Connect. Cloud-only users are changed in Entra.
</details>

**Q11.** A scoped Authentication Administrator needs to reset the MFA methods of a Global Administrator. Will the AU-scoped role work?
<details><summary>Answer</summary>
No. Resetting authentication methods for privileged administrators requires **Privileged Authentication Administrator** (tenant-wide); AU-scoped Authentication Administrator is limited to non-admin users in scope.
</details>

**Q12.** Dev needs to change the sign-in page logo only. Which role?
<details><summary>Answer</summary>
**Organizational Branding Administrator.**
</details>

---

## 18. Cleanup

```powershell
# Scoped role assignments, AUs, groups
Get-MgDirectoryAdministrativeUnit -All | Where-Object DisplayName -match '^(AU|RAU)-' | ForEach-Object {
  Get-MgRoleManagementDirectoryRoleAssignment -Filter "directoryScopeId eq '/administrativeUnits/$($_.Id)'" -All |
    ForEach-Object { Remove-MgRoleManagementDirectoryRoleAssignment -UnifiedRoleAssignmentId $_.Id }
  Remove-MgDirectoryAdministrativeUnit -AdministrativeUnitId $_.Id
}
Get-MgGroup -All | Where-Object DisplayName -match '^(RAG-|SG-M365GroupCreators|SG-Device-Joiners|AML-FR-Pilot)' |
  ForEach-Object { Remove-MgGroup -GroupId $_.Id }

# Custom role, apps, users
$cr = Get-MgRoleManagementDirectoryRoleDefinition -Filter "displayName eq 'AML App Credential Operator'"
Get-MgRoleManagementDirectoryRoleAssignment -Filter "roleDefinitionId eq '$($cr.Id)'" -All |
  ForEach-Object { Remove-MgRoleManagementDirectoryRoleAssignment -UnifiedRoleAssignmentId $_.Id }
Remove-MgRoleManagementDirectoryRoleDefinition -UnifiedRoleDefinitionId $cr.Id
Get-MgApplication -Filter "startswith(displayName,'AML-')" | ForEach-Object { Remove-MgApplication -ApplicationId $_.Id }
Get-MgUser -All -Filter "companyName eq 'Aurelian Marine & Logistics' or companyName eq 'Kestrel Freight'" |
  Where-Object UserPrincipalName -notlike "<your-lab-admin>*" | ForEach-Object { Remove-MgUser -UserId $_.Id }
```
Then manually: delete the custom domain(s) and DNS records, remove company branding and localisations, revert tenant, user, group and device settings from your baseline exports, delete `bg-emergency-*` accounts, remove the Log Analytics workspace and diagnostic setting, and re-enable security defaults if you disabled them.

---

## 19. References

Microsoft Learn (verify the latest versions, limits and portal paths):
* Administrative units: <https://learn.microsoft.com/entra/identity/role-based-access-control/administrative-units>
* Restricted management administrative units: <https://learn.microsoft.com/entra/identity/role-based-access-control/admin-units-restricted-management>
* Custom roles: <https://learn.microsoft.com/entra/identity/role-based-access-control/custom-create>
* Microsoft Entra built-in roles reference: <https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference>
* Privileged Identity Management: <https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-configure>
* Emergency access accounts: <https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access>
* Add a custom domain: <https://learn.microsoft.com/entra/fundamentals/add-custom-domain>
* Customize branding: <https://learn.microsoft.com/entra/fundamentals/how-to-customize-branding>
* Group settings and naming policy: <https://learn.microsoft.com/entra/identity/users/groups-settings-cmdlets>
* Device settings and Windows LAPS: <https://learn.microsoft.com/entra/identity/devices/manage-device-identities>
* SC-300 study guide: <https://learn.microsoft.com/credentials/certifications/resources/study-guides/sc-300>

> **Disclaimer.** Aurelian Marine & Logistics and all people in this document are fictional. Scripts are provided for learning; review, test and adapt them to your change-management process before any production use.
