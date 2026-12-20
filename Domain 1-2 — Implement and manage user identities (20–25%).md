# SC-300 Architect & Evangelist Lab Book — Part 2
## Domain 1 — Implement and manage user identities (20–25%)
### Skill cluster: *Create, configure, and manage Microsoft Entra identities*
**Case study: Aurelian Marine & Logistics (AML) — phase 2: identity lifecycle and device trust**

> **Exam alignment.** Maps 1:1 to the action list supplied (SC-300 skills measured as of **October 28, 2026**): users, groups, custom security attributes, bulk operations (admin center and PowerShell), device join and registration, and licenses. Confirm the live study guide before your exam; portal labels change often. Use the portal search bar if a blade has moved.
>
> **Safety.** Use a **dedicated lab tenant**. Every company, person and number here is fictional. Scripts are for learning: review and adapt them to your change process before any production use.
>
> **Continuity.** This is the sequel to *README.md* (Part 1: roles, administrative units, domains, branding, tenant settings). Labs are numbered **9–15** to continue that series. Part 1's **Lab 0** seeds the tenant used here; a compact reseed is included in [Lab 9](#8-lab-9--create-configure-and-manage-users) if you start fresh.

---

## Table of contents
1. [How to use this lab book](#1-how-to-use-this-lab-book)
2. [Where AML is now (the story so far)](#2-where-aml-is-now-the-story-so-far)
3. [People and processes](#3-people-and-processes)
4. [Technology landscape](#4-technology-landscape)
5. [Audit findings: the problems to solve](#5-audit-findings-the-problems-to-solve)
6. [Target-state architecture and design decisions](#6-target-state-architecture-and-design-decisions)
7. [Compact tenant reseed](#7-compact-tenant-reseed-only-if-part-1-lab-0-is-not-done)
8. [Lab 9 — Users](#8-lab-9--create-configure-and-manage-users)
9. [Lab 10 — Groups](#9-lab-10--create-configure-and-manage-groups)
10. [Lab 11 — Custom security attributes](#10-lab-11--manage-custom-security-attributes)
11. [Lab 12 — Bulk operations](#11-lab-12--automate-bulk-operations)
12. [Lab 13 — Device join and registration](#12-lab-13--manage-device-join-and-device-registration)
13. [Lab 14 — Licenses](#13-lab-14--assign-modify-and-report-on-licenses)
14. [Lab 15 — Capstone: joiner, mover, leaver](#14-lab-15--capstone-joiner-mover-leaver)
15. [Evangelist toolkit](#15-evangelist-toolkit)
16. [Exam-style scenario questions](#16-exam-style-scenario-questions)
17. [Cleanup](#17-cleanup)
18. [References](#18-references)

---

## 1. How to use this lab book

| Level | What you practise |
|---|---|
| **Foundation** | Click paths in the Microsoft Entra admin center, Intune admin center and Microsoft 365 admin center |
| **Architect** | Design choices, limits, trade-offs, repeatable Microsoft Graph PowerShell |
| **Evangelist** | Explaining *why* to the CISO, HR, Finance, the works council and the service desk, with evidence |

Each lab follows: **Scenario → Objectives → Prerequisites → Steps → Validation → Troubleshooting → Rollback → Architect and exam notes**.

### Licensing in the lab tenant
| Capability | Minimum |
|---|---|
| Group-based licensing, dynamic groups, bulk operations (core) | Microsoft Entra ID P1 |
| Custom security attributes | Included in Entra ID Free and above; special roles needed (not granted by default, even to Global Administrator) |
| Lifecycle Workflows, access packages | Microsoft Entra ID Governance |
| Temporary Access Pass, passkeys | Entra ID (authentication methods policy) |
| Intune, Autopilot | Microsoft Intune Plan 1 (included in Microsoft 365 E3/E5/F3 tiers) |
| Hybrid join lab | A Windows Server with AD DS and Microsoft Entra Connect Sync |
| Log queries | Log Analytics workspace |

A Microsoft 365 E5 trial plus an Azure subscription covers every lab except the optional hybrid-join exercise.

### Tooling
```powershell
Install-Module Microsoft.Graph -Scope CurrentUser -Force
Install-Module Microsoft.Graph.Beta -Scope CurrentUser -Force   # a few beta-only calls
```
```powershell
$tenantId = "<your-tenant-id>"
Connect-MgGraph -TenantId $tenantId -NoWelcome -Scopes @(
  "User.ReadWrite.All","Group.ReadWrite.All","Directory.ReadWrite.All","Device.ReadWrite.All",
  "Organization.Read.All","LicenseAssignment.ReadWrite.All","AuditLog.Read.All",
  "UserAuthenticationMethod.ReadWrite.All","RoleManagement.ReadWrite.Directory",
  "CustomSecAttributeDefinition.ReadWrite.All","CustomSecAttributeAssignment.ReadWrite.All",
  "Application.ReadWrite.All","LifecycleWorkflows.ReadWrite.All","GroupMember.ReadWrite.All"
)
$initial = (Get-MgDomain | Where-Object IsInitial).Id
```

---

## 2. Where AML is now (the story so far)

**Aurelian Marine & Logistics (AML)** is a fictional freight-forwarding and port-services group headquartered in Bengaluru, with hubs in Marseille, Southampton and Singapore, ~9,800 employees, ~2,300 contractors, and **Kestrel Freight** (Rotterdam, ~1,100 staff) acquired in Q3 2026.

After the November 2026 audit (Part 1), privileged access is under control: five Global Administrators, administrative units, a restricted VIP unit and hardened tenant settings. In **January 2027** Internal Audit opens a second review, **"Identity Lifecycle and Device Trust"**, because the *objects* those controls protect (users, groups, devices, licenses) are untidy:

* Joiners are created by hand from an HR spreadsheet; leavers linger.
* Groups drive access and licensing, but their rules depend on attributes nobody maintains.
* Export-control and port-security eligibility is stored in a directory field **every user can read**.
* Kestrel and a 600-driver contractor wave both need onboarding in days, not weeks.
* Devices are a mix of hybrid joined, Entra joined, registered and unknown.
* Microsoft 365 licensing is both **over-bought and under-assigned**.

---

## 3. People and processes

| Person | Role | In these labs |
|---|---|---|
| **Priya Raman** | CISO | Sponsor; owns the security-attribute programme |
| **Rohan Iyer** | Head of IAM (**you**) | Architect and implementer |
| **Neha Kapoor** | HR Operations Lead | HR system (SAP SuccessFactors) is the source of truth for joiners, movers, leavers |
| **Arjun Mehta** | Service Desk Lead | Today creates accounts by hand |
| **Vikram Shetty** | Finance Controller | Wants licence chargeback by country and a reclaim plan |
| **Hana de Vries** | IT Lead, Kestrel | Onboarding 1,100 users; legacy hybrid-joined devices |
| **Luc Bernard / Oliver Hughes / Mei Ling Tan** | Regional IT managers | Scoped administrators (Part 1) |
| **Karan Shah** | ERP Platform Owner | Owns SAP; consumer of group-based access |
| **Sofia Marchetti** | Internal Audit | Retests evidence |
| **Ibrahim Siddiqui** | Port Security Compliance Officer | Owns export-control and port-zone eligibility data |
| **Dev Patel** | Brand Manager | Not used in this part |

**Processes today:** requests via ServiceNow, accounts created manually, attributes optional, licences assigned directly "to be quick", device onboarding "ask IT".

---

## 4. Technology landscape

* **Microsoft 365 E5** (knowledge workers), **Microsoft 365 F3** (planned for port-floor staff), **Entra ID P2 + ID Governance**, Intune, Defender XDR, Sentinel.
* **HR:** SAP SuccessFactors (source of truth) → today a nightly CSV emailed to the service desk.
* **Identity:** Bengaluru on-premises AD synchronised with Microsoft Entra Connect Sync; France, UK and Singapore cloud-only; Kestrel legacy directory (hybrid joined PCs, AD FS being retired).
* **Devices:** Windows 11 laptops (Autopilot pilot), macOS (BYOD), port-terminal kiosks, Kestrel hybrid-joined desktops.
* **Apps:** SAP S/4HANA, ServiceNow, a customs-clearance app (`Customs-Clearance-Portal`) that processes export-controlled cargo manifests.

---

## 5. Audit findings: the problems to solve

| # | Finding (Internal Audit, Jan 2027) | Risk | Fixed in |
|---|---|---|---|
| Q1 | Users created manually; **38% lack `country` or `department`**; inconsistent UPNs; contractors created as **Members** | Broken rules, over-privilege | Lab 9 |
| Q2 | **312 enabled accounts** of leavers; 4 weeks average to disable; licences still assigned | Insider/compromise risk, cost | Labs 9, 14 |
| Q3 | Groups: 1,900 without an owner, dynamic rules reference blank attributes, nested groups break licensing | Access drift, licence errors | Lab 10 |
| Q4 | **Export-control clearance stored in `extensionAttribute1`**, readable by every user and app | Data exposure | Lab 11 |
| Q5 | Kestrel onboarding plan is 1,100 hand-keyed accounts; contractor wave of 600 drivers monthly | Delay, errors | Lab 12 |
| Q6 | **4,100 stale device objects**; hybrid join failing in France; BYOD registered with no compliance; kiosks signed in with personal accounts | Weak device trust | Lab 13 |
| Q7 | **~640 E5 licences on inactive accounts** while 700 new staff have none; frontline staff on E5 where F3 would do; licence errors unnoticed | Cost, productivity | Lab 14 |
| Q8 | Finance cannot see licence consumption by country or cost centre | No chargeback | Lab 14 |
| Q9 | No evidence that joiner, mover and leaver steps happen together | Audit failure | Lab 15 |

---

## 6. Target-state architecture and design decisions

```mermaid
flowchart LR
  HR[SuccessFactors HR] -->|inbound provisioning / CSV pilot| ENTRA[Microsoft Entra ID]
  ENTRA --> USERS[Users: Members, Guests, Contractors]
  ENTRA --> CSA[Custom security attributes<br/>AML_Compliance, AML_Apps]
  USERS --> DYN[Dynamic groups by HR attributes]
  DYN --> LIC[Group-based licensing<br/>E5, F3]
  DYN --> ACC[App and resource access]
  ENTRA --> LCW[Lifecycle Workflows<br/>joiner, mover, leaver]
  ENTRA --> DEV[Devices: Entra joined, hybrid, registered]
  AUTOPILOT[Intune Autopilot] --> DEV
  DEV --> CA[Conditional Access<br/>compliant device, device join MFA]
  CSA --> CA
  ENTRA --> LOG[AuditLogs and sign-in logs<br/>to Log Analytics / Sentinel]
```

### Design decisions
| ADR | Decision | Rationale |
|---|---|---|
| ADR-9 | HR is the source of truth; attributes (`department`, `country`, `companyName`, `employeeHireDate`, `employeeType`, `manager`) are **mandatory at creation** | Dynamic groups and licensing depend on them |
| ADR-10 | **Contractors and partners are Guests** (B2B) with a **sponsor**, not Members | Lifecycle, lower privilege, cleaner reporting |
| ADR-11 | Licences are assigned **only through groups** (direct assignment is an exception), driven by **dynamic groups** | Joiner/mover/leaver automatic; no orphan licences |
| ADR-12 | Sensitive eligibility data lives in **custom security attributes**, not `extensionAttributeN` | Attributes are hidden from normal users; managed by dedicated roles; usable in Conditional Access (apps) and Azure ABAC |
| ADR-13 | New devices are **Entra joined via Autopilot**; hybrid join only where legacy needs it; BYOD is **registered** with compliance policy | Cloud-first device trust |
| ADR-14 | Bulk work uses **CSV templates in the admin center for one-offs** and **Graph PowerShell with batching, dry-run and logging** for repeatable work | Safe, auditable at scale |
| ADR-15 | Leaver actions run from **Lifecycle Workflows** on `employeeLeaveDateTime` | Disable same day, remove licences and group membership |

### Choosing the right group type
| Need | Use |
|---|---|
| Assign licences or app access by attribute | **Dynamic security group** |
| Fixed membership, roles, exceptions | **Assigned security group** |
| Mail, Teams, SharePoint collaboration | **Microsoft 365 group** |
| Assign Entra roles | **Role-assignable security group** (assigned membership only) |
| Time-bound access for partners | **Access package** (Entitlement Management) |

---

## 7. Compact tenant reseed (only if Part 1 Lab 0 is not done)
```powershell
$pw = Read-Host "Lab password" -AsSecureString
$plain = [Runtime.InteropServices.Marshal]::PtrToStringBSTR([Runtime.InteropServices.Marshal]::SecureStringToBSTR($pw))
$seed = @(
 @("fr.user01","FR User 01","France","FR","Operations"), @("fr.user02","FR User 02","France","FR","Finance"),
 @("uk.user01","UK User 01","United Kingdom","GB","Operations"), @("sg.user01","SG User 01","Singapore","SG","IT"),
 @("in.user01","IN User 01","India","IN","Security"), @("in.user02","IN User 02","India","IN","Operations")
)
foreach ($s in $seed) {
  New-MgUser -DisplayName $s[1] -UserPrincipalName "$($s[0])@$initial" -MailNickname $s[0] -AccountEnabled:$true `
    -Country $s[2] -UsageLocation $s[3] -Department $s[4] -CompanyName "Aurelian Marine & Logistics" `
    -PasswordProfile @{ Password=$plain; ForceChangePasswordNextSignIn=$false } | Out-Null
}
```
Also assign **Microsoft 365 E5** (and **F3** if available) licences to the tenant (trial SKUs are fine).

---

## 8. Lab 9 — Create, configure, and manage users

**Skill:** *Create, configure, and manage users* · **Time:** 90 min · **Level:** Architect

### Scenario
Findings **Q1** and **Q2**. Neha's HR team emails a nightly CSV; Arjun's agents create accounts by hand, forget attributes, and create contractors as members. Leavers are disabled weeks late. You must make attributes mandatory, move contractors to guests with sponsors, onboard with a **Temporary Access Pass (TAP)** and passkeys, and automate leaving.

### Objectives
* Create a user with the **complete attribute set** (portal and Graph).
* Invite an external contractor as a **guest with a sponsor**.
* Manage users: reset, revoke sessions, block, set manager, delete and restore, change `userType`.
* Onboard with **TAP**.
* Build a **Lifecycle Workflow** for joiners and leavers (ID Governance).

### Prerequisites
Lab tenant, a licensed Global Administrator or User Administrator; Entra ID Governance licence for the workflow step.

### Part A — Create a user (Portal)
1. **Entra admin center → Entra ID → Users → New user → Create new user.**
2. **Basics:** UPN `aarav.nair@<domain>` (naming standard `firstname.lastname`), display name `Aarav Nair`, mail nickname, **auto-generate password**, **Account enabled**.
3. **Properties:** first/last name, **User type: Member**, **Job title**, **Company name** `Aurelian Marine & Logistics`, **Department** `Operations`, **Employee ID**, **Employee type** `Employee`, **Employee hire date** (date), **Manager**, **Usage location** `India` (required before licensing), **Country** `India`.
4. **Assignments:** leave empty; groups and licences come from dynamic groups (Lab 10 and Lab 14).
5. **Review + create.**

### Part B — Create a user (Graph PowerShell, with validation)
```powershell
function New-AmlUser {
  param([Parameter(Mandatory)][string]$First,[Parameter(Mandatory)][string]$Last,
        [Parameter(Mandatory)][string]$Department,[Parameter(Mandatory)][string]$Country,
        [Parameter(Mandatory)][string]$UsageLocation,[Parameter(Mandatory)][string]$EmployeeId,
        [Parameter(Mandatory)][datetime]$HireDate,[string]$ManagerUpn,
        [string]$Company="Aurelian Marine & Logistics",[string]$Domain=$initial)
  $nick = ("{0}.{1}" -f $First,$Last).ToLower() -replace "[^a-z0-9.]",""
  $upn  = "$nick@$Domain"
  if (Get-MgUser -Filter "userPrincipalName eq '$upn'" -ErrorAction SilentlyContinue) { throw "UPN exists: $upn" }
  $tmp = -join ((48..57)+(65..90)+(97..122) | Get-Random -Count 24 | ForEach-Object {[char]$_})
  $u = New-MgUser -DisplayName "$First $Last" -GivenName $First -Surname $Last -UserPrincipalName $upn `
     -MailNickname $nick -AccountEnabled:$true -Department $Department -Country $Country -UsageLocation $UsageLocation `
     -CompanyName $Company -EmployeeId $EmployeeId -EmployeeType "Employee" -EmployeeHireDate $HireDate.ToUniversalTime() `
     -PasswordProfile @{ Password=$tmp; ForceChangePasswordNextSignIn=$true }
  if ($ManagerUpn) {
    $m = Get-MgUser -UserId $ManagerUpn
    Set-MgUserManagerByRef -UserId $u.Id -BodyParameter @{ "@odata.id" = "https://graph.microsoft.com/v1.0/users/$($m.Id)" }
  }
  $u
}
New-AmlUser -First "Aarav" -Last "Nair" -Department "Operations" -Country "India" -UsageLocation "IN" `
            -EmployeeId "E100231" -HireDate "2027-02-01" -ManagerUpn "arjun.mehta@$initial"
```
The temporary password is never shown or stored; onboarding uses a TAP (Part D).

### Part C — Contractors as guests with a sponsor
**Portal:** **Users → New user → Invite external user** → email, display name, **Send invite message**; on **Properties** set company and department; assign a **Sponsor** (a named AML employee).

**Graph PowerShell**
```powershell
$sponsor = Get-MgUser -UserId "arjun.mehta@$initial"
$inv = New-MgInvitation -InvitedUserEmailAddress "driver.pieter@haulier-example.com" `
        -InvitedUserDisplayName "Pieter Haulier" -InviteRedirectUrl "https://myapplications.microsoft.com" -SendInvitationMessage:$true
Update-MgUser -UserId $inv.InvitedUser.Id -CompanyName "Haulier Example BV" -Department "Operations" -Country "Netherlands"
# Sponsor (verify availability in your tenant)
New-MgUserSponsorByRef -UserId $inv.InvitedUser.Id -BodyParameter @{ "@odata.id" = "https://graph.microsoft.com/v1.0/users/$($sponsor.Id)" }
```
> Guest sponsors give each external account an accountable internal owner; Lifecycle Workflows and access reviews can use them.

### Part D — Onboard with a Temporary Access Pass
1. **Entra ID → Authentication methods → Policies → Temporary Access Pass → Enable → Target: select group** `SG-Onboarding-Helpdesk-Target` or all users. Set **one-time use: Yes**, lifetime **60 minutes**, length 8–12.
2. Issue a TAP: **Users → Aarav Nair → Authentication methods → Add authentication method → Temporary Access Pass → Add.**
   Graph:
```powershell
$tap = New-MgUserAuthenticationTemporaryAccessPassMethod -UserId "aarav.nair@$initial" -BodyParameter @{ lifetimeInMinutes = 60; isUsableOnce = $true }
$tap.TemporaryAccessPass   # deliver out-of-band to the manager, never by email to the user
```
3. The new hire signs in once with the TAP at <https://aka.ms/mysecurityinfo> and registers a **passkey** (device-bound or synced) as the permanent method.
4. Require **phishing-resistant** strength afterwards through Conditional Access (Part 1, Lab 1).

### Part E — Manage the user lifecycle
| Task | Portal | Graph |
|---|---|---|
| Reset password | User → Reset password | `Update-MgUser -UserId <id> -PasswordProfile @{Password='…';ForceChangePasswordNextSignIn=$true}` |
| Revoke sessions | User → Revoke sessions | `Revoke-MgUserSignInSession -UserId <id>` |
| Block sign-in | User → Properties → Account enabled = No | `Update-MgUser -UserId <id> -AccountEnabled:$false` |
| Set manager | User → Properties → Manager | `Set-MgUserManagerByRef` |
| Change `userType` (guest ⇄ member) | User → Properties → User type | `Update-MgUser -UserId <id> -UserType "Member"` |
| Delete | User → Delete | `Remove-MgUser -UserId <id>` |
| Restore (30 days) | **Users → Deleted users → Restore** | `Restore-MgDirectoryDeletedItem -DirectoryObjectId <id>` |
| Permanently delete | Deleted users → Delete permanently | `Remove-MgDirectoryDeletedItem -DirectoryObjectId <id>` |

**Leaver emergency procedure** (compromised or terminated): block sign-in → revoke sessions → remove from privileged groups → reset password → remove MFA methods if the account will be reused → keep mailbox per policy.

### Part F — Lifecycle Workflows (Entra ID Governance)
1. **Entra ID → ID Governance → Lifecycle workflows → Create workflow → Onboard pre-hire employee** (template).
2. **Trigger:** **Time based on `employeeHireDate`**, offset **7 days before**. **Scope rule:** `department eq 'Operations'` (add others later).
3. **Tasks:** Generate TAP and send email to the manager; Add user to selected groups (`SG-Onboarding-Welcome`); Enable user account; Send welcome email. **Review + create → Enable.**
4. Create **Offboard an employee** (leaver): trigger **`employeeLeaveDateTime`**, offset 0 days. Tasks: **Disable user account**, **Remove user from all groups**, **Remove all licence assignments from user**, **Remove user from all Teams**; optionally **Delete user account** after 30 days in a second workflow.
5. HR (or you) sets the date on the user:
```powershell
Invoke-MgGraphRequest -Method PATCH -Uri "https://graph.microsoft.com/beta/users/<user-id>" `
  -Body (@{ employeeLeaveDateTime = (Get-Date).AddDays(1).ToUniversalTime().ToString("o") } | ConvertTo-Json) -ContentType "application/json"
```
6. Run **On demand** with a test user to validate before relying on the schedule. Review **Workflow history**.

> In production the source of truth is **SuccessFactors inbound provisioning** into Entra, which writes `employeeHireDate`, `employeeLeaveDateTime`, `department`, `manager` automatically. The manual path above is the pilot and break-glass route.

### Validation
| Check | Expected |
|---|---|
| New user properties | All mandatory attributes populated |
| Contractor | `userType = Guest`, company name, sponsor present |
| TAP | Works once, expires in 60 minutes |
| Offboarding test | Account disabled, licences and groups removed, history entry |
| Restore | Deleted user returns with same object ID within 30 days |

### Troubleshooting
| Symptom | Fix |
|---|---|
| `Request_BadRequest` on create | Invalid UPN suffix (domain not verified), password complexity, missing usage location for licensing later |
| TAP option missing | Policy not enabled or user not in the target group |
| Workflow does not trigger | Scope rule mismatch, `employeeHireDate` blank, or user outside the lead time |
| Guest cannot redeem | Invitation email blocked; resend or share the redemption link; check cross-tenant access settings |

### Rollback
Delete the test users and workflows; deleting a user is reversible for 30 days.

### Architect and exam notes
* **Required for licensing:** `usageLocation`. Without it, licence assignment fails.
* **UPN vs email vs ProxyAddresses:** UPN is the sign-in name; keep it equal to the primary SMTP where possible.
* **Synced users** are authoritative on-premises (sourceOfAuthority); edit them there, not in the cloud.
* Deleted users are **soft-deleted for 30 days**; deleted **Microsoft 365 groups** also restore (30 days), **security groups do not**.
* TAP is the standard **bootstrap** for passwordless onboarding and recovery.

---

## 9. Lab 10 — Create, configure, and manage groups

**Skill:** *Create, configure, and manage groups* · **Time:** 90 min · **Level:** Architect

### Scenario
Finding **Q3**. 1,900 groups have no owner, dynamic rules reference blank attributes, nested groups silently break licensing. You will design groups that **follow HR attributes**, own every group, and report on hygiene.

### Objectives
* Create assigned, dynamic and Microsoft 365 groups.
* Write and **validate** dynamic rules (users and devices).
* Manage owners and membership, and know what nesting breaks.
* Produce a group-hygiene report.

### Prerequisites
Users from Lab 0 or Lab 9 with `department`, `country`, `companyName`, `userType` populated.

### Part A — Assigned security group (Portal)
1. **Entra ID → Groups → All groups → New group.**
2. **Group type: Security.** Name `SG-SAP-Procurement-Approvers`, description, **Microsoft Entra roles can be assigned to the group: No**, **Membership type: Assigned**.
3. **Owners:** Karan Shah (and a second owner). **Members:** add as needed. **Create.**

### Part B — Dynamic groups for licensing and access
**B1. Create in the portal**
1. **New group → Security → Membership type: Dynamic User.**
2. Name `SG-DYN-Lic-M365E5-Knowledge`. **Add dynamic query** (rule syntax):
   `(user.accountEnabled -eq true) -and (user.userType -eq "Member") -and (user.department -in ["Finance","IT","Security","Audit","Marketing","Executive"])`
3. **Validate rules** with sample users (the portal checks if a chosen user would be a member), then **Create**.

**B2. Create several groups with Graph PowerShell**
```powershell
$dyn = @{
 "SG-DYN-Lic-M365E5-Knowledge" = '(user.accountEnabled -eq true) -and (user.userType -eq "Member") -and (user.department -in ["Finance","IT","Security","Audit","Marketing","Executive"])'
 "SG-DYN-Lic-M365F3-Frontline" = '(user.accountEnabled -eq true) -and (user.userType -eq "Member") -and (user.department -eq "Operations")'
 "SG-DYN-Country-FR"           = '(user.accountEnabled -eq true) -and (user.country -eq "France")'
 "SG-DYN-Contractors"          = '(user.userType -eq "Guest") -and (user.companyName -ne null)'
 "SG-DYN-Kestrel"              = '(user.companyName -eq "Kestrel Freight")'
}
foreach ($k in $dyn.Keys) {
  New-MgGroup -DisplayName $k -MailEnabled:$false -MailNickname ($k -replace '[^A-Za-z0-9]','') -SecurityEnabled:$true `
    -GroupTypes @("DynamicMembership") -MembershipRule $dyn[$k] -MembershipRuleProcessingState "On" | Out-Null
}
# Dynamic device group: corporate Entra-joined devices
New-MgGroup -DisplayName "SG-DYN-Devices-CorpEntraJoined" -MailEnabled:$false -MailNickname "SGDYNDevicesCorpEntraJoined" -SecurityEnabled:$true `
  -GroupTypes @("DynamicMembership") -MembershipRule '(device.deviceOwnership -eq "Company") -and (device.deviceTrustType -eq "AzureAD")' `
  -MembershipRuleProcessingState "On" | Out-Null
```
Wait several minutes, then inspect:
```powershell
Get-MgGroup -Filter "displayName eq 'SG-DYN-Lic-M365E5-Knowledge'" | ForEach-Object {
  Get-MgGroupMember -GroupId $_.Id -All | ForEach-Object { $_.AdditionalProperties.userPrincipalName } }
```
> **Rule-writing tips:** users and devices cannot be in the same dynamic group; operators include `-eq -ne -startsWith -contains -match -in -notIn`; quote values; **blank attributes produce empty groups**, so fix data first. Custom security attributes **cannot** be used in dynamic membership rules (use `extensionAttributes` or `employeeType` for rule inputs).

### Part C — Microsoft 365 group
1. **Groups → New group → Group type: Microsoft 365.** Name must satisfy the naming policy from Part 1 Lab 7C (for example `AML-FR-Customs-Desk`). **Owners** and **Members** are required; privacy **Private**.
2. Graph (the naming policy applies to non-exempt creators):
```powershell
New-MgGroup -DisplayName "AML-FR-Customs-Desk" -MailNickname "aml-fr-customs-desk" -MailEnabled:$true -SecurityEnabled:$false `
  -GroupTypes @("Unified") -Visibility "Private"
```
3. Add owners:
```powershell
$g = Get-MgGroup -Filter "displayName eq 'AML-FR-Customs-Desk'"
New-MgGroupOwnerByRef -GroupId $g.Id -BodyParameter @{ "@odata.id" = "https://graph.microsoft.com/v1.0/users/<owner-object-id>" }
```

### Part D — Manage groups
| Task | Portal | Graph |
|---|---|---|
| Add member | Group → Members → Add | `New-MgGroupMember -GroupId <g> -DirectoryObjectId <id>` |
| Remove member | Group → Members → Remove | `Remove-MgGroupMemberByRef -GroupId <g> -DirectoryObjectId <id>` |
| Add owner | Group → Owners | `New-MgGroupOwnerByRef` |
| Change membership type | Group → Properties → Membership type | `Update-MgGroup -GroupId <g> -GroupTypes @("DynamicMembership") -MembershipRule '…' -MembershipRuleProcessingState "On"` (**assigned members are dropped** when converting to dynamic) |
| Pause dynamic processing | Dynamic membership rules → Processing | `Update-MgGroup … -MembershipRuleProcessingState "Paused"` |
| Delete | Group → Delete | `Remove-MgGroup` (**M365 groups** restorable 30 days; security groups are not) |

**Nesting warning.** Add a group inside another group only for **access** scenarios that support it. **Group-based licensing does not apply to members of nested groups**, and several app-provisioning and entitlement scenarios do not evaluate nested membership. Prefer flat, attribute-driven groups.

### Part E — Group hygiene report (finding Q3)
```powershell
$groups = Get-MgGroup -All -Property Id,DisplayName,GroupTypes,MembershipRule,Visibility,CreatedDateTime -ExpandProperty owners
$report = foreach ($g in $groups) {
  $isDyn = $g.GroupTypes -contains "DynamicMembership"
  [pscustomobject]@{
    Name = $g.DisplayName; Type = if($g.GroupTypes -contains "Unified"){"M365"}else{"Security"}; Dynamic = $isDyn
    OwnerCount = @($g.Owners).Count; Visibility = $g.Visibility; Created = $g.CreatedDateTime
  }
}
$report | Where-Object { $_.OwnerCount -eq 0 } | Export-Csv .\groups-without-owner.csv -NoTypeInformation
$report | Group-Object Type,Dynamic | Select-Object Name,Count
```
Remediation: assign owners from the manager or department head; for groups with no owner and no activity, apply the **expiration policy** (Part 1, Lab 7C) or run an **access review** of group owners.

### Validation
| Check | Expected |
|---|---|
| `SG-DYN-Lic-M365E5-Knowledge` | Finance, IT, Security, Audit, Marketing, Executive members, enabled **members only** (no guests) |
| `SG-DYN-Contractors` | Guest accounts with a company name |
| Device dynamic group | Corporate Entra-joined devices only |
| Hygiene report | Zero ownerless groups after remediation |

### Troubleshooting
| Symptom | Fix |
|---|---|
| Dynamic group stays empty | Rule syntax or blank attributes; use **Validate rules**; check processing state (Paused) |
| Rule rejected | Mixing user and device attributes, or unsupported attribute |
| Membership lags | Processing can take minutes to hours in large tenants |
| Cannot make dynamic a role-assignable group | **Role-assignable groups must have assigned membership** |

### Rollback
Delete the lab groups; do not delete groups that hold licences until licences are re-homed (Lab 14).

### Architect and exam notes
* **Dynamic group + group-based licensing = automatic joiner/mover/leaver for licences**; data quality is the dependency.
* A user can be a member of many groups; **transitive membership** applies to some scenarios only (know which).
* **Owners** manage membership of the group; for role-assignable groups only Global Administrator and Privileged Role Administrator can manage them.
* For partners, prefer **access packages** with expiry over long-lived groups.



---

## 10. Lab 11 — Manage custom security attributes

**Skill:** *Manage custom security attributes* · **Time:** 75 min · **Level:** Architect → Evangelist

### Scenario
Finding **Q4**. Ibrahim's team stores *export-control clearance* and *port-zone eligibility* in `extensionAttribute1`. Every user and many apps can read it, and nobody can say who changed it. Priya wants those values **hidden from normal users, changed only by a small team, audited, and usable to gate access**.

### Objectives
* Understand what custom security attributes are, and what they are **not**.
* Create **attribute sets** and **definitions** (with predefined values), delegate with the right roles.
* Assign values to users and to an **application's service principal**.
* Query by attribute, and use attributes in **Conditional Access** (filter for applications) and **Azure ABAC**.

### Prerequisites
Lab tenant. **Important:** custom security attribute roles are **not** held by Global Administrator by default. You must grant yourself the roles first.

### What they are
| Characteristic | Detail |
|---|---|
| Purpose | Business-specific, **sensitive** key-value metadata on users and applications (service principals) |
| Visibility | **Not readable** by regular users; read/write require dedicated roles and Graph permissions |
| Data types | String, Integer, Boolean; **multi-valued** (collections) supported; **predefined values** can be enforced |
| Structure | **Attribute set** (container, the unit of delegation) → **attribute definition** → **assigned value** |
| Rename/delete | Sets cannot be renamed or deleted; definitions cannot be deleted or renamed, only **deactivated**. **Plan names carefully** |
| Not supported | **Dynamic group membership rules** cannot use them |
| Uses | Conditional Access **filter for apps** (service principals), Azure **ABAC** role-assignment conditions, targeted delegation and reporting |

### Part A — Grant the four roles
| Role | Use |
|---|---|
| **Attribute Definition Administrator** | Create/manage sets and definitions |
| **Attribute Definition Reader** | Read definitions |
| **Attribute Assignment Administrator** | Assign values (can be scoped per attribute set) |
| **Attribute Assignment Reader** | Read values |

**Portal:** **Entra ID → Roles & administrators →** each role **→ Add assignments** → select yourself (definition roles) and Ibrahim (assignment role).
**Better:** assign **Attribute Assignment Administrator** to Ibrahim **scoped to the `AML_Compliance` attribute set** (after creating it): **Entra ID → Custom security attributes → AML_Compliance → Roles and administrators → Add assignments.**

```powershell
foreach ($r in "Attribute Definition Administrator","Attribute Assignment Administrator") {
  $def = Get-MgRoleManagementDirectoryRoleDefinition -Filter "displayName eq '$r'"
  New-MgRoleManagementDirectoryRoleAssignment -PrincipalId (Get-MgUser -UserId "<lab-admin-upn>").Id `
    -RoleDefinitionId $def.Id -DirectoryScopeId "/"
}
```
Sign out and back in (or reconnect Graph) so the token reflects the roles.

### Part B — Design the schema (decision table)
| Set | Attribute | Type | Values | Applies to | Why |
|---|---|---|---|---|---|
| `AML_Compliance` | `ClearanceLevel` | String | Public, Internal, Restricted, ExportControlled | Users | Data-handling tier |
| `AML_Compliance` | `ExportControlCleared` | Boolean | true / false | Users | Gate for customs app |
| `AML_Compliance` | `PortSecurityZones` | String, multi-valued | ZoneA, ZoneB, ZoneC | Users | Physical/logical zone eligibility |
| `AML_Apps` | `AppTier` | String | Tier0, Tier1, Tier2 | Service principals | Conditional Access targeting |
| `AML_Apps` | `DataResidency` | String | EU, UK, IN, SG | Service principals | Residency tags |

Naming rules: letters, numbers and underscore only; no spaces. Keep sets by **delegation boundary** (who administers them).

### Part C — Create sets and definitions

**C1. Portal**
1. **Entra ID → Custom security attributes → Add attribute set** → `AML_Compliance`, description, **Maximum number of attributes** 25.
2. Open the set → **Add attribute** → name `ClearanceLevel`, **Data type: String**, **Allow multiple values: No**, **Only allow predefined values: Yes** → **Add predefined value** (four values) → **Save.**
3. Repeat for `ExportControlCleared` (Boolean) and `PortSecurityZones` (String, **multiple values: Yes**, predefined values).
4. Create `AML_Apps` with `AppTier` and `DataResidency`.

**C2. Graph PowerShell**
```powershell
function New-CsaSet($id,$desc){ New-MgDirectoryAttributeSet -BodyParameter @{ id=$id; description=$desc; maxAttributesPerSet=25 } | Out-Null }
function New-CsaDef($set,$name,$type,[bool]$collection,[string[]]$values){
  $body = @{ attributeSet=$set; name=$name; description="$set $name"; isCollection=$collection; isSearchable=$true
             status="Available"; type=$type; usePreDefinedValuesOnly=[bool]$values }
  $d = New-MgDirectoryCustomSecurityAttributeDefinition -BodyParameter $body
  foreach($v in $values){
    Invoke-MgGraphRequest -Method POST -Uri "https://graph.microsoft.com/v1.0/directory/customSecurityAttributeDefinitions/$($set)_$name/allowedValues" `
      -Body (@{ id=$v; isActive=$true } | ConvertTo-Json) -ContentType "application/json" | Out-Null
  }
}
New-CsaSet "AML_Compliance" "Compliance and eligibility attributes (users)"
New-CsaSet "AML_Apps"       "Application tagging attributes (service principals)"
New-CsaDef "AML_Compliance" "ClearanceLevel"       "String"  $false @("Public","Internal","Restricted","ExportControlled")
New-CsaDef "AML_Compliance" "ExportControlCleared" "Boolean" $false @()
New-CsaDef "AML_Compliance" "PortSecurityZones"    "String"  $true  @("ZoneA","ZoneB","ZoneC")
New-CsaDef "AML_Apps"       "AppTier"              "String"  $false @("Tier0","Tier1","Tier2")
New-CsaDef "AML_Apps"       "DataResidency"        "String"  $false @("EU","UK","IN","SG")
```

### Part D — Assign values (users)

**Portal:** **Entra ID → Users → `<user>` → Custom security attributes → Add assignment** → attribute set → attribute → value → **Save.**

**Graph (PATCH with type annotations)**
```powershell
function Set-Csa($userId,$set,$attrs){ # $attrs: hashtable of name -> value or array
  $payload = @{ customSecurityAttributes = @{ $set = @{ "@odata.type" = "#Microsoft.DirectoryServices.CustomSecurityAttributeValue" } } }
  foreach($k in $attrs.Keys){
    $v = $attrs[$k]
    if($v -is [bool]) { $payload.customSecurityAttributes[$set][$k] = $v }
    elseif($v -is [array]) { $payload.customSecurityAttributes[$set]["$k@odata.type"]="#Collection(String)"; $payload.customSecurityAttributes[$set][$k]=$v }
    elseif($v -is [int]) { $payload.customSecurityAttributes[$set]["$k@odata.type"]="#Int32"; $payload.customSecurityAttributes[$set][$k]=$v }
    else { $payload.customSecurityAttributes[$set]["$k@odata.type"]="#String"; $payload.customSecurityAttributes[$set][$k]=$v }
  }
  Invoke-MgGraphRequest -Method PATCH -Uri "https://graph.microsoft.com/v1.0/users/$userId" -Body ($payload | ConvertTo-Json -Depth 6) -ContentType "application/json"
}
$u = Get-MgUser -UserId "in.user01@$initial"
Set-Csa $u.Id "AML_Compliance" @{ ClearanceLevel="ExportControlled"; ExportControlCleared=$true; PortSecurityZones=@("ZoneA","ZoneB") }
```
> If the type-annotation syntax differs in your Graph/SDK version, use the portal first, read the stored value back (Part E) and mirror that JSON shape.

### Part E — Read, query, report
```powershell
# Read one user's attributes (requires CustomSecAttributeAssignment.Read.All and the Attribute Assignment Reader/Administrator role)
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/users/$($u.Id)?`$select=displayName,customSecurityAttributes"

# Find all export-controlled, cleared users (advanced query)
Invoke-MgGraphRequest -Method GET -Headers @{ ConsistencyLevel="eventual" } `
 -Uri "https://graph.microsoft.com/v1.0/users?`$count=true&`$select=id,displayName,customSecurityAttributes&`$filter=customSecurityAttributes/AML_Compliance/ExportControlCleared eq true"
```
**Normal users and the Global Administrator (without the roles) cannot read these values.** Prove it: sign in as `in.user02`, call the same GET against `in.user01`; expect no attribute data or an authorisation error.

### Part F — Tag the customs app and use it in Conditional Access
1. **Tag the service principal** (the enterprise app) with `AML_Apps/AppTier = Tier0` and `DataResidency = EU`: **Entra ID → Enterprise apps → `Customs-Clearance-Portal` → Custom security attributes → Add assignment.**
   *(If the app does not exist, create an app registration plus its enterprise application, as in Part 1 Lab 0.)*
2. **Protection → Conditional Access → New policy** `CA-Tier0-Apps-PhishingResistant`:
   * **Users:** All users (exclude break-glass per policy).
   * **Target resources → Cloud apps → Select what this policy applies to → Edit filter → Configure: Yes → Attribute: `AML_Apps` / `AppTier` → Operator: Equals → Value: `Tier0`.**
   * **Grant:** Require **authentication strength → Phishing-resistant MFA**.
   * **Report-only** first.
3. The policy now covers **every present and future Tier0-tagged app** without editing the policy. Onboarding an app to the control is a tag, not a ticket.

### Part G — Azure ABAC (concept and sample)
Use a user attribute to gate Azure Storage data without per-user role assignments. Example condition on a **Storage Blob Data Reader** assignment: allow reads only when the user's project attribute equals the blob's tag.
```
@Principal[Microsoft.Directory/CustomSecurityAttributes/Id:AML_Compliance_ClearanceLevel]
StringEquals
@Resource[Microsoft.Storage/storageAccounts/blobServices/containers/blobs/tags:Clearance<$key_case_sensitive$>]
```
Add the condition in **Access control (IAM) → Add role assignment → Conditions** (verify the attribute ID syntax in the current Azure ABAC docs).

### Part H — Audit
Every definition and assignment change appears in **Entra ID → Monitoring → Audit logs**; filter by service/category related to attribute management, and send logs to Log Analytics (Part 1, Lab 8). Alert on assignment changes in `AML_Compliance`:
```kusto
AuditLogs
| where OperationName has "attribute" or tostring(TargetResources) has "AML_Compliance"
| project TimeGenerated, OperationName, Actor = tostring(InitiatedBy.user.userPrincipalName), Target = tostring(TargetResources[0].displayName), Result
```

### Validation
| Check | Expected |
|---|---|
| Schema | Two sets, five definitions, predefined values enforced |
| Ibrahim | Can assign `AML_Compliance` values, **cannot** edit `AML_Apps` or definitions |
| Standard user | Cannot read attributes |
| Query | Returns only cleared users |
| CA report-only | Sign-in log shows the Tier0 policy evaluated for `Customs-Clearance-Portal` |

### Troubleshooting
| Symptom | Fix |
|---|---|
| "Insufficient privileges" as Global Administrator | The custom-attribute roles are separate; assign them |
| Value rejected | Not in the predefined list, or wrong type/annotation |
| Attribute missing from CA filter | Definition is not for the service principal object type, or the app has no assigned value |
| Attempt to delete a definition fails | Not allowed; **deactivate** it |

### Rollback
Remove assignments from users/apps; **deactivate** definitions (sets and definitions cannot be deleted). Remove the CA policy.

### Architect and exam notes
* Choose **attribute sets by delegation boundary**; roles can be scoped to a set.
* They are for **sensitive** metadata; for **non-sensitive** values used in dynamic rules use standard attributes or extension attributes.
* Remember the contrasts: **extension attributes** (readable, usable in dynamic groups) vs **custom security attributes** (protected, not in dynamic groups, usable for CA app filters and ABAC).

---

## 11. Lab 12 — Automate bulk operations

**Skill:** *Automate bulk operations by using the Microsoft Entra admin center and PowerShell* · **Time:** 90 min · **Level:** Architect

### Scenario
Finding **Q5**. Hana's team must onboard **1,100 Kestrel users** and Arjun's team receives **600 drivers every month**. Manual entry produced errors and delay.

### Objectives
* Use the admin center **bulk create, invite, delete, download** and **group-membership import** operations.
* Build a safe PowerShell pipeline: validation, dry run, logging, retry, **Graph batching**.
* Apply **idempotent, reviewable** bulk change patterns.

### Prerequisites
Users and groups from Labs 9–10. A working folder with `C:\lab\bulk`.

### Part A — Bulk create (Portal)
1. **Entra ID → Users → Bulk operations → Bulk create → Download** the CSV template.
2. **Keep the version header row and the column-header row exactly as downloaded**; fill one user per row. Required columns include display name, user principal name, initial password, and block-sign-in. Add optional columns (department, country or region, usage location, job title, company).
3. **Upload the file → Submit.**
4. Track progress in **Users → Bulk operation results** (per-row success or failure, downloadable).

> Prefer **auto-generated, unique passwords** and force a **Temporary Access Pass** onboarding instead of sharing initial passwords.

### Part B — Other portal bulk operations
| Operation | Path |
|---|---|
| Bulk invite guests | **Users → Bulk operations → Bulk invite** (template: email, redirect URL, optional message) |
| Bulk delete | **Users → Bulk operations → Bulk delete** (CSV of UPNs) |
| Bulk restore deleted users | **Users → Deleted users** (multi-select) |
| Download users | **Users → Download users** (pick attributes) |
| Group members: add/remove in bulk | **Groups → `<group>` → Members → Import members / Remove members** (CSV of member UPNs) |
| Devices: download / bulk delete | **Devices → All devices → Download devices / Delete** |

### Part C — PowerShell pipeline: validated bulk create
Create `joiners.csv`:
```csv
EmployeeId,FirstName,LastName,Department,Country,UsageLocation,Company,HireDate,ManagerUpn
K20001,Jan,Verbeek,Operations,Netherlands,NL,Kestrel Freight,2027-02-01,hana.devries@<tenant>.onmicrosoft.com
K20002,Sanne,Smit,Finance,Netherlands,NL,Kestrel Freight,2027-02-01,hana.devries@<tenant>.onmicrosoft.com
K20003,Pieter,Bos,Operations,Netherlands,NL,Kestrel Freight,2027-02-01,hana.devries@<tenant>.onmicrosoft.com
```
```powershell
param([string]$Path=".\joiners.csv",[switch]$DryRun,[string]$Domain=$initial,[string]$Log=".\joiners-result_$(Get-Date -f yyyyMMdd-HHmm).csv")
$required = "EmployeeId","FirstName","LastName","Department","Country","UsageLocation","Company","HireDate"
$rows = Import-Csv $Path
$missing = $required | Where-Object { $_ -notin $rows[0].PSObject.Properties.Name }
if ($missing) { throw "Missing columns: $($missing -join ', ')" }

function Invoke-WithRetry([scriptblock]$Action,[int]$Max=5){
  for($i=1;$i -le $Max;$i++){
    try { return & $Action }
    catch {
      $msg = $_.Exception.Message
      if ($msg -match "429|Too Many Requests|503|504" -and $i -lt $Max) { Start-Sleep -Seconds ([math]::Pow(2,$i)); continue }
      throw
    }
  }
}

$results = foreach ($r in $rows) {
  $row = [ordered]@{ EmployeeId=$r.EmployeeId; Upn=""; Status=""; Detail="" }
  try {
    foreach ($c in $required) { if ([string]::IsNullOrWhiteSpace($r.$c)) { throw "Blank $c" } }
    $nick = ("{0}.{1}" -f $r.FirstName,$r.LastName).ToLower() -replace "[^a-z0-9.]",""
    $upn  = "$nick@$Domain"; $row.Upn = $upn
    if (Get-MgUser -Filter "employeeId eq '$($r.EmployeeId)'" -ConsistencyLevel eventual -CountVariable c) { throw "EmployeeId exists (idempotent skip)" }
    if ($DryRun) { $row.Status="DRYRUN"; $row.Detail="Would create"; [pscustomobject]$row; continue }
    $tmp = -join ((48..57)+(65..90)+(97..122) | Get-Random -Count 24 | ForEach-Object {[char]$_})
    $u = Invoke-WithRetry { New-MgUser -DisplayName "$($r.FirstName) $($r.LastName)" -GivenName $r.FirstName -Surname $r.LastName `
          -UserPrincipalName $upn -MailNickname $nick -AccountEnabled:$true -Department $r.Department -Country $r.Country `
          -UsageLocation $r.UsageLocation -CompanyName $r.Company -EmployeeId $r.EmployeeId -EmployeeType "Employee" `
          -EmployeeHireDate ([datetime]$r.HireDate).ToUniversalTime() -PasswordProfile @{ Password=$tmp; ForceChangePasswordNextSignIn=$true } }
    if ($r.ManagerUpn) {
      $m = Get-MgUser -UserId $r.ManagerUpn
      Set-MgUserManagerByRef -UserId $u.Id -BodyParameter @{ "@odata.id"="https://graph.microsoft.com/v1.0/users/$($m.Id)" }
    }
    $row.Status="CREATED"
  } catch { $row.Status="FAILED"; $row.Detail=$_.Exception.Message }
  [pscustomobject]$row
}
$results | Export-Csv $Log -NoTypeInformation
$results | Group-Object Status | Select-Object Name,Count
```
**Run order (always):** (1) `-DryRun` and review; (2) pilot with 5 rows; (3) full run; (4) keep the result CSV as evidence. The `employeeId` lookup makes the script **idempotent** (re-running does not duplicate).

### Part D — Graph **batching** for mass updates (fix attributes at scale)
Use `$batch` (up to **20 requests per call**) to correct attributes from a mapping file.
```powershell
function Invoke-GraphBatch([object[]]$Requests){
  $failed = @()
  for($i=0; $i -lt $Requests.Count; $i+=20){
    $chunk = $Requests[$i..([math]::Min($i+19,$Requests.Count-1))]
    $resp = Invoke-MgGraphRequest -Method POST -Uri "https://graph.microsoft.com/v1.0/`$batch" `
              -Body (@{ requests = @($chunk) } | ConvertTo-Json -Depth 8) -ContentType "application/json"
    $retry = @()
    foreach($r in $resp.responses){
      if($r.status -eq 429){ $retry += ($chunk | Where-Object id -eq $r.id); $wait=[int]($r.headers.'Retry-After'); Start-Sleep -Seconds ([math]::Max($wait,2)) }
      elseif($r.status -ge 400){ $failed += [pscustomobject]@{ Id=$r.id; Status=$r.status; Error=($r.body.error.message) } }
    }
    if($retry){ $failed += Invoke-GraphBatch $retry }
  }
  $failed
}

# Example: set department and country for Kestrel users from a mapping CSV (EmployeeId,Department,Country)
$map = Import-Csv .\kestrel-attributes.csv
$requests = @(); $n = 0
foreach($m in $map){
  $u = Get-MgUser -Filter "employeeId eq '$($m.EmployeeId)'" -ConsistencyLevel eventual -CountVariable c -Property Id
  if(-not $u){ continue }
  $n++; $requests += @{ id="$n"; method="PATCH"; url="/users/$($u.Id)"; headers=@{ "Content-Type"="application/json" }
                        body=@{ department=$m.Department; country=$m.Country } }
}
$errs = Invoke-GraphBatch $requests
$errs | Export-Csv .\batch-errors.csv -NoTypeInformation
```
> The lookup loop is still sequential; for very large maps, export the directory once (`Get-MgUser -All -Property Id,EmployeeId`) into a hashtable and resolve locally.

### Part E — Bulk group membership (batch bind)
Up to **20 members** can be added to a group per PATCH:
```powershell
$g   = Get-MgGroup -Filter "displayName eq 'SG-SAP-Procurement-Approvers'"
$ids = (Import-Csv .\approvers.csv).Upn | ForEach-Object { (Get-MgUser -UserId $_).Id }
for($i=0;$i -lt $ids.Count;$i+=20){
  $bind = $ids[$i..([math]::Min($i+19,$ids.Count-1))] | ForEach-Object { "https://graph.microsoft.com/v1.0/directoryObjects/$_" }
  Invoke-MgGraphRequest -Method PATCH -Uri "https://graph.microsoft.com/v1.0/groups/$($g.Id)" `
    -Body (@{ "members@odata.bind" = $bind } | ConvertTo-Json) -ContentType "application/json"
}
```

### Part F — Safe bulk-change checklist (Evangelist)
1. **Export before you change** (`Get-MgUser … | Export-Csv`). This is your rollback.
2. **Dry run** → **pilot (≤ 1%)** → **full**.
3. **Idempotent** keys (`employeeId`, not display name).
4. **Throttle-aware** (backoff on 429/503; respect `Retry-After`).
5. **Log every row** with status; retain results with the change ticket.
6. **Least privilege:** run as a scoped identity (User Administrator in an AU or a custom role), not Global Administrator.
7. Run in a **maintenance window**; notify stakeholders.

### Validation
| Check | Expected |
|---|---|
| Portal bulk create | Operation result shows all rows succeeded or lists exact failures |
| Script dry run | `DRYRUN` for new rows, "exists" skips for duplicates |
| Batch update | `batch-errors.csv` empty; spot-check 10 users |
| Group import | Member count equals CSV rows |

### Troubleshooting
| Symptom | Fix |
|---|---|
| Template upload rejected | Edited the header rows or wrong encoding; re-download the template, save as **CSV UTF-8** |
| `429 Too Many Requests` | Back off and retry; reduce parallelism; use batching |
| `Insufficient privileges` mid-run | Role scope: the target is outside the admin's AU or is a protected/privileged user |
| Duplicates | Missing idempotent check |

### Rollback
Delete created users by `employeeId` list (30-day restore); restore attributes from the pre-change export through the same batch function.

### Architect and exam notes
* The admin center bulk templates are for **one-off** loads; **PowerShell/Graph** is for repeatable, reviewable change.
* **Throttling** is expected at scale; know `429` and `Retry-After`.
* **JSON batching** reduces round trips (20 per request); individual requests in a batch are independent.
* Production lifecycle should be **HR-driven provisioning**, not CSV.


---

## 12. Lab 13 — Manage device join and device registration

**Skill:** *Manage device join and device registration in Microsoft Entra ID* · **Time:** 120 min · **Level:** Architect

### Scenario
Finding **Q6**. AML has **4,100 stale device objects**, hybrid join is failing in France, BYOD macOS and phones are registered without compliance, and port kiosks are signed in with personal accounts. Rohan's target: **Entra join via Autopilot for corporate Windows, registration plus compliance for BYOD, hybrid join only for Kestrel legacy**.

### Objectives
* Distinguish and perform **Microsoft Entra registered**, **Entra joined** and **Entra hybrid joined**.
* Verify state with `dsregcmd /status` and the Entra admin center.
* Onboard devices at scale with **Windows Autopilot** (user-driven, Entra join).
* Clean up stale devices safely; manage BitLocker and LAPS visibility.
* Enforce **compliant-device** access.

### Prerequisites
* Part 1 Lab 7D device settings (users may join, LAPS on, MFA through Conditional Access).
* A Windows 11 VM or laptop you can reset (Hyper-V/VirtualBox VM is fine), Intune licence for the test user, optional AD DS + Entra Connect for Part C.

### Part A — Understand the three states
| State | Typical device | Who owns it | Sign-in | AML use |
|---|---|---|---|---|
| **Entra registered** | Personal Windows, macOS, iOS, Android | User (BYOD) | Local account + work account added | Contractors, BYOD with compliance |
| **Entra joined** | Corporate Windows 10/11 (cloud-first) | Organisation | Entra account at sign-in | **Default for new laptops** |
| **Entra hybrid joined** | Corporate Windows joined to on-premises AD and registered in Entra | Organisation | AD or Entra | Kestrel legacy desktops that still need AD |

Microsoft recommends **Entra join** for new deployments; hybrid join is for apps and policies that still need on-premises AD.

### Part B — Entra join and register (hands-on)

**B1. Entra join (Windows 11, post-OOBE)**
1. **Settings → Accounts → Access work or school → Connect → Join this device to Microsoft Entra ID.**
2. Sign in as `fr.user01@<domain>`; approve MFA if Conditional Access asks (the **Register or join devices** user action from Lab 7D).
3. Restart and sign in with the work account.
4. Verify:
```powershell
dsregcmd /status
```
Look for **AzureAdJoined : YES**, a **DeviceId**, **TenantName**, **MdmUrl** (if Intune auto-enrolment is on) and **NgcSet** (Windows Hello for Business). If the user was blocked, see Troubleshooting.

**B2. Entra register (BYOD, work account added to a personal Windows PC)**
1. **Settings → Accounts → Access work or school → Connect**, sign in with the work account.
2. When prompted, choose the option that **only registers** the device (do not join). In Microsoft 365 apps, choosing "No, sign in to this app only" avoids registration.
3. `dsregcmd /status` shows **WorkplaceJoined : YES**, **AzureAdJoined : NO**.

**B3. Verify in the portal and Graph**
**Entra ID → Devices → All devices**: *Join type* shows *Microsoft Entra joined* / *registered* / *hybrid joined*, owner, compliance, OS.
```powershell
Get-MgDevice -All | Select-Object DisplayName,OperatingSystem,TrustType,IsCompliant,IsManaged,ApproximateLastSignInDateTime |
  Group-Object TrustType | Select-Object Name,Count
```
`TrustType` values: `AzureAd` (joined), `ServerAd` (hybrid), `Workplace` (registered).

### Part C — Hybrid join for Kestrel (optional lab)
1. On the Entra Connect server run **Microsoft Entra Connect → Configure → Configure device options → Configure Hybrid Microsoft Entra join → Windows 10 or later domain-joined devices.**
2. Choose the AD forest and the **Service Connection Point (SCP)** (Entra Connect creates it).
3. **Sync only the OUs that contain device objects** you want hybrid joined (Entra Connect → Domain/OU filtering).
4. On a domain-joined Windows 11 PC, sign in with a domain account and wait for the automatic **Automatic-Device-Join** scheduled task (`Task Scheduler → Microsoft → Windows → Workplace Join`), or run `dsregcmd /join`.
5. Verify `dsregcmd /status`: **DomainJoined : YES** and **AzureAdJoined : YES**, then check the device in the portal (status *Pending* then *Registered*).
6. Common France failure: the device cannot reach the **device registration endpoints** through the proxy, or the SCP points at a wrong tenant. Fix proxy rules for the Microsoft device registration URLs and re-run.

### Part D — Autopilot user-driven Entra join (Intune)
1. **Intune admin center → Devices → Enrollment → Windows → Windows Autopilot devices → Import** (CSV hardware hash; vendors can register devices for you). Set a **Group tag** such as `AML-IN`.
2. **Create a dynamic device group** `SG-DYN-Autopilot-AML-IN` with the rule `(device.devicePhysicalIds -any (_ -startsWith "[OrderID]:AML-IN"))` (group tag appears as OrderID).
3. **Create a deployment profile:** **Windows Autopilot deployment profiles → Create profile → Windows PC.** **Deployment mode: User-driven**, **Join to Microsoft Entra ID as: Microsoft Entra joined**, **Hide privacy settings**, **User account type: Standard**, language and region by group. Assign to the group.
4. **Enrollment Status Page (ESP):** **Devices → Enrollment → Windows → Enrollment Status Page** → require essential apps (security baseline, Defender onboarding, LAPS policy).
5. **Windows LAPS policy:** **Endpoint security → Account protection → Create policy → Local admin password solution (Windows LAPS)** → backup to **Microsoft Entra ID**, length 20, age 30 days.
6. **Compliance policy and Conditional Access:** create a compliance policy (BitLocker, Secure Boot, Defender), then **CA → Grant → Require device to be marked as compliant** for Microsoft 365 apps (report-only first).
7. Reset the test VM (**Settings → System → Recovery → Reset this PC**), boot to OOBE, sign in with a licensed AML user; Autopilot applies the profile.
8. Verify with `dsregcmd /status` and in **Entra ID → Devices** (owner, join type, compliance), **Intune → Devices** (enrolled).

> **Modern alternative.** **Windows Autopilot device preparation** (the newer experience) removes hardware-hash registration for supported scenarios and assigns by user group. Evaluate it for new regions; Part D covers the classic flow you will still meet in the field and in many exam scenarios.

### Part E — Corporate kiosks (port terminals)
* Enrol kiosks with an **Autopilot self-deploying** profile (no user affinity) into a **kiosk** configuration (assigned access / shared device settings), **not** with a personal account.
* Put kiosks in their own dynamic device group and exclude them from user-targeted policies; use **device-based Conditional Access** scoping.

### Part F — Manage device objects and report
**Roles:** **Cloud Device Administrator** (manage device objects), **Intune Administrator** (MDM), **Helpdesk Administrator** (limited). Scope with a **device administrative unit** (Part 1).

| Task | Portal | Notes |
|---|---|---|
| Disable / enable | Device → Disable | Disabled devices cannot authenticate |
| Delete | Device → Delete | **Do not delete hybrid-joined devices only in Entra**; they will re-register or re-sync. Remove or exclude them on-premises |
| View BitLocker keys | Device → **BitLocker keys** (and **Devices → BitLocker keys**) | Access is audited; users blocked by setting from Lab 7D |
| LAPS password | Device → **Local administrator password recovery** | Audited |
| Ownership | Device → Properties → Owner | Registered owner = user who registered |

**Stale device cleanup (safe two-step)**
```powershell
$cut = (Get-Date).AddDays(-90)
$stale = Get-MgDevice -All -Property Id,DisplayName,TrustType,ApproximateLastSignInDateTime,AccountEnabled |
  Where-Object { $_.ApproximateLastSignInDateTime -and $_.ApproximateLastSignInDateTime -lt $cut -and $_.TrustType -ne "ServerAd" }
$stale | Select-Object DisplayName,TrustType,ApproximateLastSignInDateTime | Export-Csv .\stale-devices.csv -NoTypeInformation
# Step 1: disable (reversible); review for 30 days
# $stale | ForEach-Object { Update-MgDevice -DeviceId $_.Id -AccountEnabled:$false }
# Step 2 (after 30 days, no incident): delete
# $stale | Where-Object { -not $_.AccountEnabled } | ForEach-Object { Remove-MgDevice -DeviceId $_.Id }
```
`ApproximateLastSignInDateTime` is approximate (updated at intervals), so apply generous thresholds.

### Validation
| Check | Expected |
|---|---|
| Joined device | `AzureAdJoined : YES`, appears as *Microsoft Entra joined*, compliant after policy |
| Registered device | `WorkplaceJoined : YES`; compliance enforced for M365 |
| Hybrid device | `DomainJoined : YES` and `AzureAdJoined : YES` |
| Autopilot | Device lands on the corporate desktop after sign-in, with apps and LAPS applied |
| Cleanup | `stale-devices.csv` reviewed; disabled before deleted |
| Conditional Access | Non-compliant device is blocked or remediated; **sign-in log** shows device details |

### Troubleshooting
| Symptom | Fix |
|---|---|
| "Your organisation doesn't allow you to join" or `0x801c0003` | User not allowed to join (Device settings group), device quota reached, or restricted by Intune enrolment rules |
| Hybrid join stuck *Pending* | Sync scope missing the OU, SCP wrong, proxy blocking registration endpoints, or no line of sight to the DC |
| Autopilot profile not applied | Device not in the group yet (dynamic group delay), ESP timeout, profile assignment mismatch |
| MFA loop at join | Both device-setting MFA **and** Conditional Access enabled; keep only Conditional Access |
| Duplicate devices | Re-imaging without deleting the old object; use `Get-MgDevice` to find dups by serial or display name |

Useful logs: Event Viewer → **Applications and Services Logs → Microsoft → Windows → User Device Registration → Admin**; `dsregcmd /status` (**Diagnostic Data** section), `dsregcmd /debug`.

### Rollback
Remove the device from Entra: Settings → Accounts → Access work or school → **Disconnect**; delete the object in the portal (not for hybrid-joined). Remove Autopilot records and groups.

### Architect and exam notes
* **Join vs register:** join changes the device's primary identity; register adds a work account to a personal device.
* **Who can join:** Part 1 Lab 7D settings; **MFA at join** is a Conditional Access **user action**.
* **Hybrid join prerequisites:** Entra Connect device options, SCP, OU sync scope, line of sight to a domain controller, device registration endpoints reachable.
* Device **compliance** comes from Intune; **Conditional Access** consumes it (*Require device to be marked as compliant*).
* Device AU scope + **Cloud Device Administrator** = delegated device operations.

---

## 13. Lab 14 — Assign, modify, and report on licenses

**Skill:** *Assign, modify, and report on licenses* · **Time:** 90 min · **Level:** Architect

### Scenario
Findings **Q7** and **Q8**. AML bought about 9,100 Microsoft 365 E5 licences for 9,800 employees. Roughly **640 E5 licences sit on inactive accounts**, 700 new hires have none, port-floor staff do not need E5, licence errors go unseen, and Vikram wants a **chargeback by country**.

### Objectives
* Read SKUs and consumption; assign licences **through groups**.
* Disable specific service plans; **migrate direct assignments to group-based**.
* Find and fix **licence processing errors**.
* Report: consumption, per-country chargeback, **inactive-user reclaim**.

### Prerequisites
Labs 9–10 groups (`SG-DYN-Lic-M365E5-Knowledge`, `SG-DYN-Lic-M365F3-Frontline`), `usageLocation` populated, a licence role (**License Administrator** or higher).

### Part A — Inventory the SKUs
```powershell
Get-MgSubscribedSku | Select-Object SkuPartNumber,SkuId,ConsumedUnits,
  @{n="Purchased";e={$_.PrepaidUnits.Enabled}}, @{n="Available";e={$_.PrepaidUnits.Enabled - $_.ConsumedUnits}} | Format-Table -AutoSize
```
Portal: **Entra ID → Billing → Licenses → All products**, or **Microsoft 365 admin center → Billing → Licenses**. Note the **SKU part numbers** (for example the E5 and F3 SKUs) for the commands below.

### Part B — Group-based licensing (Portal)
1. **Entra ID → Billing → Licenses → All products → Microsoft 365 E5 → Licensed groups → Assign.** (Or **Groups → `<group>` → Licenses → Assignments**.)
2. Select `SG-DYN-Lic-M365E5-Knowledge`.
3. **Licence options:** switch **off** service plans you do not want (for example *Yammer*), leave security and compliance plans on.
4. **Save.** Repeat for F3 with `SG-DYN-Lic-M365F3-Frontline`.
5. **Check processing:** the group's **Licenses** blade shows status and **error** counts; users show **Licenses → Assignment paths** (*Inherited from group*).

**Graph PowerShell**
```powershell
$e5  = Get-MgSubscribedSku | Where-Object SkuPartNumber -eq "SPE_E5"   # confirm the part number in your tenant
$grp = Get-MgGroup -Filter "displayName eq 'SG-DYN-Lic-M365E5-Knowledge'"
Set-MgGroupLicense -GroupId $grp.Id -AddLicenses @(@{ SkuId = $e5.SkuId; DisabledPlans = @() }) -RemoveLicenses @()
```
To disable a plan, add its **service plan ID** (from `$e5.ServicePlans`) to `DisabledPlans`.

### Part C — Direct assignment (exception path) and modification
```powershell
# Direct assignment to one user (exception; document the reason)
Set-MgUserLicense -UserId "in.user01@$initial" -AddLicenses @(@{ SkuId = $e5.SkuId }) -RemoveLicenses @()
# Remove a licence from a user
Set-MgUserLicense -UserId "in.user01@$initial" -AddLicenses @() -RemoveLicenses @($e5.SkuId)
```
**Portal:** **Users → `<user>` → Licenses → Assignments** (shows direct vs inherited).

### Part D — Migrate direct assignments to group-based
1. Ensure the target group contains the same users and has the same SKU and options.
2. **Find direct assignments** (assignedByGroup is null):
```powershell
$users = Get-MgUser -All -Property Id,UserPrincipalName,LicenseAssignmentStates
$direct = foreach ($u in $users) {
  foreach ($s in $u.LicenseAssignmentStates) {
    if ($s.SkuId -eq $e5.SkuId -and -not $s.AssignedByGroup) { [pscustomobject]@{ Upn=$u.UserPrincipalName; Id=$u.Id } }
  }
}
$direct | Export-Csv .\e5-direct.csv -NoTypeInformation
```
3. **Remove the direct assignment only where the same SKU is also inherited** (no gap in service):
```powershell
foreach ($u in $users) {
  $states = $u.LicenseAssignmentStates | Where-Object SkuId -eq $e5.SkuId
  if (($states | Where-Object AssignedByGroup) -and ($states | Where-Object { -not $_.AssignedByGroup })) {
    Set-MgUserLicense -UserId $u.Id -AddLicenses @() -RemoveLicenses @($e5.SkuId)   # removes the direct assignment path
  }
}
```
> Test on five users first. Removing the SKU through `Set-MgUserLicense` removes the **direct** assignment; the inherited assignment stays. Always verify `LicenseAssignmentStates` afterwards.

### Part E — Fix licence errors
**Common errors**
| Error | Cause | Fix |
|---|---|---|
| **Not enough licences** | Pool exhausted | Reclaim (Part F) or buy more, then **Reprocess** |
| **Missing usage location** | `usageLocation` blank | Populate; reprocess |
| **Conflicting service plans** | Two SKUs include the same plan or are mutually exclusive | Remove one SKU or disable plans |
| **Duplicate proxy address** | Mail alias already used | Fix the object that owns the alias |

**Find them**
```powershell
$errs = foreach ($u in $users) {
  foreach ($s in $u.LicenseAssignmentStates | Where-Object { $_.Error -and $_.Error -ne "None" }) {
    [pscustomobject]@{ Upn=$u.UserPrincipalName; SkuId=$s.SkuId; State=$s.State; Error=$s.Error; ViaGroup=$s.AssignedByGroup }
  }
}
$errs | Export-Csv .\license-errors.csv -NoTypeInformation
```
**Reprocess a group after the fix**
Portal: **Group → Licenses → Reprocess.** Graph:
```powershell
Invoke-MgGraphRequest -Method POST -Uri "https://graph.microsoft.com/v1.0/groups/$($grp.Id)/reprocessLicenseAssignment"
```
Reprocess a single user: **User → Licenses → Reprocess**.

### Part F — Reports

**F1. Consumption by SKU** (Part A) and **by group** (**Group → Licenses** shows assigned counts).

**F2. Chargeback by country (Finance)**
```powershell
$sku = @{}; Get-MgSubscribedSku | ForEach-Object { $sku[$_.SkuId] = $_.SkuPartNumber }
$us = Get-MgUser -All -Property Id,UserPrincipalName,Country,Department,AssignedLicenses
$rows = foreach ($u in $us) { foreach ($l in $u.AssignedLicenses) {
  [pscustomobject]@{ Country=$u.Country; Department=$u.Department; Sku=$sku[$l.SkuId]; Upn=$u.UserPrincipalName } } }
$rows | Group-Object Country,Sku | Select-Object @{n="Country,Sku";e={$_.Name}},Count | Sort-Object "Country,Sku" |
  Export-Csv .\license-by-country.csv -NoTypeInformation
```
Finance multiplies counts by the contract price in its own model.

**F3. Reclaim candidates: inactive or disabled accounts holding licences**
```powershell
$cut = (Get-Date).AddDays(-90)
$cand = Get-MgUser -All -Property Id,UserPrincipalName,AccountEnabled,AssignedLicenses,SignInActivity |
  Where-Object { $_.AssignedLicenses.Count -gt 0 -and ( -not $_.AccountEnabled -or
      ($_.SignInActivity.LastSuccessfulSignInDateTime -and $_.SignInActivity.LastSuccessfulSignInDateTime -lt $cut) ) }
$cand | Select-Object UserPrincipalName,AccountEnabled,@{n="LastSignIn";e={$_.SignInActivity.LastSuccessfulSignInDateTime}} |
  Export-Csv .\reclaim-candidates.csv -NoTypeInformation
```
`signInActivity` requires `AuditLog.Read.All` and Entra ID P1. Review with managers; exclude shared mailboxes, parental or long-leave users, and break-glass. Reclaim through **group removal** (for example disable the user, which removes them from the dynamic group via `accountEnabled -eq true`).

**F4. Portal reports:** **Microsoft 365 admin center → Reports → Usage** (activity by product), **Billing → Licenses** (assigned vs available). Use these to justify **right-sizing** (E5 → F3 for frontline).

### Part G — Delegate licence management
Assign **License Administrator** scoped to an AU (Part 1) so regional teams manage licences for their users only. Group-based assignments remain governed by the **group's** owners and the licence-assignment permission on the group.

### Validation
| Check | Expected |
|---|---|
| E5 group | All members show *Inherited from group* with no errors |
| F3 group | Operations users licensed; no E5 duplicates |
| Direct assignments | Zero remaining for E5 (except documented exceptions) |
| `license-errors.csv` | Empty after reprocessing |
| `reclaim-candidates.csv` | Reviewed; reclaim plan signed by Finance |
| `license-by-country.csv` | Delivered to Finance |

### Troubleshooting
| Symptom | Fix |
|---|---|
| Group licence stuck | Check the group's **Licenses → errors**, then **Reprocess** |
| New hire has no licence | Not in the dynamic group yet (rule attributes), blank `usageLocation`, or pool empty |
| Licence removed on mover | Mover left the dynamic group; adjust the rule or use a second group |
| Nested groups ignored | Group-based licensing ignores nested membership; flatten |

### Rollback
Remove the group licence assignment (users lose the licence unless direct); re-assign direct licences from `e5-direct.csv` if you must.

### Architect and exam notes
* **Group-based licensing**: usage location mandatory; **no nesting**; errors are surfaced per user.
* Use **dynamic groups for lifecycle**, **assigned groups for exceptions**.
* Know the **three reporting surfaces**: Entra licences blade, Microsoft 365 billing and usage reports, Graph (`subscribedSkus`, `licenseAssignmentStates`, `signInActivity`).
* Removing a user from a licensing group removes the licence unless assigned directly; plan data-retention (mailbox, OneDrive) before reclaim.

---

## 14. Lab 15 — Capstone: joiner, mover, leaver

**Time:** 75 min · **Level:** Evangelist

### Scenario
Sofia asks Internal Audit's classic question: **"Show me one person's whole lifecycle, proving every control fires."**

### Part A — Joiner
1. Create **Aarav Nair** (Lab 9 Part B) with `department = Operations`, `employeeHireDate` in 7 days, a manager.
2. Confirm **Lifecycle Workflow** ran (TAP generated, manager email sent, welcome group added).
3. Confirm **dynamic groups** (`SG-DYN-Lic-M365F3-Frontline`, `SG-DYN-Country-IN`) include him and the **F3 licence** was inherited.
4. Add `AML_Compliance/PortSecurityZones = ZoneA` (Ibrahim, scoped role).
5. Ship a **corporate laptop** with Autopilot group tag `AML-IN`; first sign-in with the TAP, register a passkey, confirm `AzureAdJoined : YES` and **compliant**.

### Part B — Mover
Change `department` from **Operations** to **Finance** (HR update or `Update-MgUser`).
* He leaves the F3 group and joins the E5 group; licence switches automatically.
* Confirm no **direct** assignment exists and no licence error appears.

### Part C — Leaver
Set `employeeLeaveDateTime` (Lab 9 Part F) and run the **Offboard** workflow.
* Account disabled, sessions revoked, groups and licences removed, manager notified.
* The device is retired in Intune (wipe or retire) and the **device object is disabled** (then deleted after the retention period).

### Part D — Evidence (KQL)
```kusto
AuditLogs
| where TimeGenerated > ago(14d)
| where tostring(TargetResources) has "aarav.nair"
| extend Actor = coalesce(tostring(InitiatedBy.user.userPrincipalName), tostring(InitiatedBy.app.displayName))
| project TimeGenerated, OperationName, Result, Actor, Category
| order by TimeGenerated asc
```
Add the **Lifecycle Workflows run history**, **Intune enrolment event**, **sign-in log** (TAP, passkey registration) and the **device record**.

### Part E — Evidence pack
| Finding | Control | Evidence |
|---|---|---|
| Q1 | Mandatory attributes; guest + sponsor for contractors | `New-AmlUser` output, guest properties |
| Q2 | Leaver workflow | Workflow history, audit trail |
| Q3 | Dynamic groups, ownership | Group list, `groups-without-owner.csv` (empty) |
| Q4 | Custom security attributes | Schema screenshot, standard-user denial, CA report-only result |
| Q5 | Bulk pipeline | Dry-run and result CSVs, batch error file |
| Q6 | Autopilot, compliance, cleanup | `dsregcmd` output, `stale-devices.csv`, CA sign-in details |
| Q7, Q8 | Group-based licensing, reports | `license-errors.csv`, `license-by-country.csv`, `reclaim-candidates.csv` |
| Q9 | End-to-end lifecycle | This capstone's audit trail |

### Residual risk
* HR data errors propagate fast. **Mitigation:** attribute-quality report, HR sign-off, workflow **on-demand** test for rule changes.
* Dynamic rules can mass-remove licences. **Mitigation:** change control, rule validation, alert on group-size drops (KQL on audit logs).
* TAP issuance is powerful. **Mitigation:** restrict TAP issuers to a role/AU, require manager approval in the workflow, log and alert.

---

## 15. Evangelist toolkit

| Audience | Message |
|---|---|
| **CISO (Priya)** | "Identity now follows HR in hours, not weeks: attributes drive groups, licences and access, and the sensitive eligibility data is hidden and audited." |
| **HR (Neha)** | "The date you enter drives the account, the access, the laptop and the leaving process. Data quality is now a business control." |
| **Finance (Vikram)** | "Licences follow people. You get a per-country report and a reclaim list." |
| **Service desk (Arjun)** | "You stop typing accounts. You handle exceptions, TAPs and devices." |
| **Compliance (Ibrahim)** | "You own the attribute values. Only your team can change them; every change is logged." |

**Anti-patterns:** contractors as members; initial passwords in email; `extensionAttributeN` for sensitive data; direct licence assignment "just this once"; nested groups for licensing; deleting hybrid devices in Entra only; bulk changes without a pre-change export; dynamic rules over blank attributes.

**30-60-90:** *0–30* attribute-quality report, mandatory-attribute standard, groups ownership clean-up. *31–60* dynamic groups + group-based licensing, custom security attributes, bulk pipeline. *61–90* Lifecycle Workflows, Autopilot for new laptops, stale-device purge, chargeback report.

**KPIs:** % users with complete mandatory attributes (> 99%); joiner time-to-ready (< 1 day); leaver time-to-disable (same day); % licences assigned by group (> 98%); licence errors (0); ownerless groups (0); stale devices (< 2%); % corporate Windows devices Entra joined and compliant.

---

## 16. Exam-style scenario questions

**Q1.** New-hire licences must follow `department` with no manual work. Which design?
<details><summary>Answer</summary>
**Dynamic security groups** on `user.department` and **group-based licensing** (requires `usageLocation`).
</details>

**Q2.** A licence assigned through a group fails for a user. What is the **first** thing to check?
<details><summary>Answer</summary>
The user's **usage location** and the group's **licence error** details (also pool exhaustion or conflicting plans), then **Reprocess**.
</details>

**Q3.** You want licences to apply to members of a group nested inside the licensed group. Will it work?
<details><summary>Answer</summary>
No. **Group-based licensing does not support nested groups.** Add the users directly to the licensed group (or use a dynamic group).
</details>

**Q4.** Sensitive clearance values must be hidden from normal users and usable in Conditional Access for apps. What do you use?
<details><summary>Answer</summary>
**Custom security attributes** (on service principals for the app filter), with the **Attribute Definition/Assignment** roles.
</details>

**Q5.** Can you use a custom security attribute in a dynamic group rule?
<details><summary>Answer</summary>
No. Use standard or extension attributes for dynamic rules.
</details>

**Q6.** A Global Administrator cannot read custom security attribute values. Why?
<details><summary>Answer</summary>
Global Administrator does **not** receive the attribute roles by default. Assign **Attribute Assignment Reader/Administrator** (and Graph permissions).
</details>

**Q7.** You need to delete an obsolete custom security attribute definition.
<details><summary>Answer</summary>
You cannot delete it; **deactivate** it. Attribute sets also cannot be deleted.
</details>

**Q8.** A bulk script keeps failing with HTTP 429. What do you implement?
<details><summary>Answer</summary>
**Retry with exponential backoff honouring `Retry-After`**, reduce concurrency, and use **JSON batching** (up to 20 requests per call).
</details>

**Q9.** A corporate laptop is joined to on-premises AD only; you need it to authenticate to Entra resources with device claims. What do you configure?
<details><summary>Answer</summary>
**Microsoft Entra hybrid join** through Entra Connect device options (SCP, OU sync scope), then verify with `dsregcmd /status`.
</details>

**Q10.** A contractor uses a personal Windows PC. Which state, and how do you protect data?
<details><summary>Answer</summary>
**Microsoft Entra registered**; apply **compliance** and **Conditional Access** (or app protection) rather than joining the device.
</details>

**Q11.** Where do you require MFA to register or join devices?
<details><summary>Answer</summary>
**Conditional Access → User actions → Register or join devices**; set the legacy device-setting toggle to **No**.
</details>

**Q12.** A deleted user must be recovered. What is the window and the method?
<details><summary>Answer</summary>
**30 days** in **Deleted users** (restore in the portal or `Restore-MgDirectoryDeletedItem`).
</details>

**Q13.** How do you give each contractor account an accountable internal owner?
<details><summary>Answer</summary>
Set a **sponsor** on the guest user (and use access reviews / Lifecycle Workflows with the sponsor).
</details>

---

## 17. Cleanup

```powershell
# Users created in labs
"aarav.nair","jan.verbeek","sanne.smit","pieter.bos" | ForEach-Object {
  Get-MgUser -Filter "startswith(userPrincipalName,'$_@')" | ForEach-Object { Remove-MgUser -UserId $_.Id } }
Get-MgUser -Filter "userType eq 'Guest' and companyName eq 'Haulier Example BV'" | ForEach-Object { Remove-MgUser -UserId $_.Id }

# Groups
Get-MgGroup -All | Where-Object DisplayName -match '^(SG-DYN-|SG-SAP-Procurement-Approvers|AML-FR-Customs-Desk)' |
  ForEach-Object { Remove-MgGroup -GroupId $_.Id }   # remove group licences first if tenant-critical

# Custom security attributes: remove assignments, then deactivate definitions (cannot delete)
# Intune: remove Autopilot device records, profiles, compliance policy
# Entra: disconnect/delete test devices; delete Lifecycle workflows; disable CA-Tier0-Apps-PhishingResistant
```
Also delete the CSVs that contain UPNs, revoke any TAP you issued and remove the Log Analytics workspace if no longer needed.

---

## 18. References

Microsoft Learn (confirm current limits and portal paths):
* Create and manage users: <https://learn.microsoft.com/entra/fundamentals/how-to-create-delete-users>
* Dynamic group membership rules: <https://learn.microsoft.com/entra/identity/users/groups-dynamic-membership>
* Group-based licensing: <https://learn.microsoft.com/entra/identity/users/licensing-groups-assign>
* Licence problems and resolution: <https://learn.microsoft.com/entra/identity/users/licensing-groups-resolve-problems>
* Custom security attributes: <https://learn.microsoft.com/entra/fundamentals/custom-security-attributes-overview>
* Manage custom security attributes: <https://learn.microsoft.com/entra/fundamentals/custom-security-attributes-manage>
* Bulk operations: <https://learn.microsoft.com/entra/identity/users/users-bulk-add>
* Microsoft Graph JSON batching: <https://learn.microsoft.com/graph/json-batching>
* Microsoft Graph throttling: <https://learn.microsoft.com/graph/throttling>
* Device identity overview: <https://learn.microsoft.com/entra/identity/devices/overview>
* Hybrid join plan: <https://learn.microsoft.com/entra/identity/devices/hybrid-join-plan>
* Windows Autopilot: <https://learn.microsoft.com/autopilot/windows-autopilot>
* Lifecycle Workflows: <https://learn.microsoft.com/entra/id-governance/what-are-lifecycle-workflows>
* Temporary Access Pass: <https://learn.microsoft.com/entra/identity/authentication/howto-authentication-temporary-access-pass>
* SC-300 study guide: <https://learn.microsoft.com/credentials/certifications/resources/study-guides/sc-300>

> **Disclaimer.** Aurelian Marine & Logistics and all people here are fictional. Scripts are for learning; test in a lab and adapt to your change process before production use.
