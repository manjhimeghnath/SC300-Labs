# SC-300 | Implement and Manage User Identities
## Enterprise Tenant Engineering: Architect and Security Evangelist Lab Portfolio

> **Exam alignment:** Microsoft SC-300, *Skills measured as of October 28, 2026* | Domain: **Implement and manage user identities (20–25%)** | Subdomain: **Configure and manage a Microsoft Entra tenant**  
> **Scope:** Seven in-depth, connected hands-on labs covering **every action stated in the brief**. Other SC-300 subdomains (user lifecycle, external identity, hybrid identity) are outside this module.  
> **Audience:** Identity administrators, aspiring security architects, SC-100 candidates, technical consultants, and security evangelists.  
> **Execution style:** Microsoft Entra admin center first, with selective Microsoft Graph validation, negative testing, audit evidence, operating procedures, and rollback.  
> **Version note:** Interfaces and licensing may change; verify the current Microsoft Learn documentation before production deployment.

[![Microsoft Entra](https://img.shields.io/badge/Microsoft-Entra%20ID-0078D4)](https://learn.microsoft.com/en-us/entra/) [![SC--300](https://img.shields.io/badge/Exam-SC--300-5B3C88)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300) ![Scenario](https://img.shields.io/badge/Scenario-Fictional-2E8B57)

---

## Table of Contents

1. [Mission and exam objective mapping](#1-mission-and-exam-objective-mapping)
2. [Fictional enterprise scenario](#2-fictional-enterprise-scenario)
3. [Architecture, threats, and design decisions](#3-architecture-threats-and-design-decisions)
4. [Environment prerequisites and operating rules](#4-environment-prerequisites-and-operating-rules)
5. [Lab 01: Built-in roles and secure delegation](#5-lab-01-built-in-roles-and-secure-delegation)
6. [Lab 02: Custom role engineering](#6-lab-02-custom-role-engineering)
7. [Lab 03: Administrative-unit design and implementation](#7-lab-03-administrative-unit-design-and-implementation)
8. [Lab 04: Effective-permissions investigation](#8-lab-04-effective-permissions-investigation)
9. [Lab 05: Domains across Entra and Microsoft 365](#9-lab-05-domains-across-entra-and-microsoft-365)
10. [Lab 06: Company branding and sign-in integrity](#10-lab-06-company-branding-and-sign-in-integrity)
11. [Lab 07: Tenant, user, group, and device governance](#11-lab-07-tenant-user-group-and-device-governance)
12. [Capstone: Multi-region identity control failure](#12-capstone-multi-region-identity-control-failure)
13. [Evidence register and acceptance criteria](#13-evidence-register-and-acceptance-criteria)
14. [Architect and evangelist talking points](#14-architect-and-evangelist-talking-points)
15. [Cleanup and operational handover](#15-cleanup-and-operational-handover)
16. [Official Microsoft references](#16-official-microsoft-references)

---

## 1. Mission and exam objective mapping

The mission is to transform an overprivileged, inconsistently administered identity tenant into a governable, least-privilege foundation. Microsoft's October 28, 2026 SC-300 study guide explicitly lists the following tenant-configuration tasks [R1].

| Measured action | Applied lab | Verifiable outcome |
|---|---|---|
| Configure and manage built-in and custom Microsoft Entra roles | 01, 02 | Scoped built-in permissions and a minimal custom role |
| Recommend when to use administrative units | 03 | Decision matrix with selected AU strategy |
| Configure and manage administrative units | 03 | Regional AU membership and scoped admin |
| Evaluate effective permissions for Microsoft Entra roles | 04 | Direct, group, scoped and competing assignment assessment |
| Configure and manage domains in Microsoft Entra ID and Microsoft 365 | 05 | Verified domain and service DNS readiness, with safe cutover gate |
| Configure company branding settings | 06 | Approved branded sign-in experience |
| Configure tenant properties, user settings, group settings, and device settings | 07 | Hardened, documented tenant baseline |

**What “architect-level” means here:** Design decisions, security trade-offs, delegated operating model, evidence-based validation, failure containment, and recovery procedures. **What “evangelist-level” means:** Explaining the business risk reduced, showing a repeatable live demonstration, and distinguishing actual technical controls from awareness messaging.

> **Important:** A completed lab is not certification, production authorization, or proof that a feature can be implemented without the right license. Execute only in a tenant you own or are authorized to manage.

## 2. Fictional enterprise scenario

### 2.1 Organization: Northstar Meridian Health & Financial Services (NMHFS)

*Entire organization, people, addresses, processes, incidents, and quantities below are fictional lab design data.*

NMHFS operates healthcare claims and financial-services analytics across India, France, and the United Kingdom. It acquired a boutique analytics unit and retained an inherited Microsoft 365 estate. Its identity program is preparing for independent audit and acquisitions integration.

| Organizational entity | Fictional details |
|---|---|
| Headquarters | Bengaluru, India |
| Regional operations | Paris, France; London, UK |
| Business segments | Health Claims, Insurance Analytics, Corporate IT |
| Identity platform | Microsoft Entra ID workforce tenant and Microsoft 365 |
| Other technologies | Windows 11, Microsoft Intune, Teams, Exchange Online, SharePoint Online, Microsoft Graph; optional Entra PIM |
| Initial domain | `nmhfs-lab.onmicrosoft.com` (**placeholder**: use your actual initial domain) |
| Intended brand domain | `identity.nmhfs.example` (**documentation example only**, not verifiable on public DNS) |
| Admin operating mode | Centralized identity-security oversight, delegated regional help desks |

### 2.2 Fictional people and responsibilities

| Persona | Lab account label | Job and legitimate need |
|---|---|---|
| Asha Rao | `asha` | Identity security architect; approves RBAC and AU design |
| Luc Moreau | `luc` | France support lead; reset passwords for France users only |
|---|---|---|
| Priya Nair | `priya` | India support specialist; India-only help desk |
|---|---|---|
| Eleanor Walsh | `eleanor` | Brand custodian; maintain sign-in branding |
|---|---|---|
| Dev Mehta | `dev` | Application operations engineer; manage *only* one controlled enterprise app's assignments |
|---|---|---|
| Marta Silva | `marta` | Domain and DNS coordinator; controlled ownership verification |
|---|---|---|
| Hugo Laurent | `hugo` | France standard test user |
|---|---|---|
| Ananya Iyer | `ananya` | India standard test user |
|---|---|---|
| Lab administrator | `lab-admin` | Privileged test-tenant administrator; setup and cleanup only |

Use the actual `*.onmicrosoft.com` tenant suffix, e.g., `luc@YOURTENANT.onmicrosoft.com`, while creating identities. Do not create accounts under `*.example` for Entra sign-in unless you control and verify a real domain instead.

### 2.3 Incident narrative

A quarterly access review reveals four failures:

1. **Privilege inflation:** Regional help desk staff were given tenant-wide User Administrator privileges.
2. **Hidden privilege expansion:** A supposedly regional admin has a second, direct tenant-wide role assignment.
3. **Identity confusion:** Recently acquired employees enter a domain unfamiliar to users and see an unbranded sign-in page during phishing simulations.
4. **Uncontrolled self-service:** Users create security groups and enroll devices without a clear policy; exceptions are not documented.

**Business objectives:** Demonstrate regional containment, prove who can do what, validate domain ownership with low change risk, show a recognizable sign-in experience, and apply a baseline with accountable owners.

## 3. Architecture, threats, and design decisions

### 3.1 Target logical architecture

```mermaid
flowchart TB
    G[Central Identity Governance Board] --> T[Microsoft Entra Workforce Tenant]
    T --> RBAC[Built-in and Custom Entra RBAC]
    RBAC --> AUIN[AU-IND-Operations]
    RBAC --> AUFR[AU-FRA-Operations]
    RBAC --> AP[Enterprise App Object Scope]
    T --> DNS[Verified Custom Domain]
    T --> BRAND[Company Branding]
    T --> BASE[Tenant / Users / Groups / Devices Baseline]
    AUIN --> INUSR[India Test Users]
    AUFR --> FRUSR[France Test Users]
    AP --> APP[Claims-Pilot Enterprise App]
    BASE --> AUDIT[Entra Audit Evidence]
    RBAC --> AUDIT
    DNS --> AUDIT
    BRAND --> AUDIT
```

### 3.2 Control ownership and decision record

| Decision | Chosen design | Reason and boundary |
|---|---|---|
| Regional help desk | Helpdesk Administrator assigned at regional AU scope | Delegates a support function without tenant-wide reach; verify precise reset targets in tests [R2, R4] |
| Narrow application administration | Custom role, scoped to one enterprise application | Avoids broad Application Administrator role [R3] |
| Domain administration | Domain Name Administrator | Domain changes affect tenant-wide identity and services [R5, R6] |
| Branding | Organizational Branding Administrator | Enables designated owner to manage look and feel [R7] |
| Privileged access lifecycle | Optional PIM eligibility if appropriately licensed | Reduce standing privilege; PIM is not a substitute for scope analysis [R2] |
| Security boundaries | AU for administrative delegation, not as data separation or Conditional Access replacement | AUs constrain specific Entra management permissions; they are not separate tenants [R4] |
| End-user devices | Restrict join eligibility during a controlled pilot | Device join controls do not replace Intune compliance or Conditional Access [R8] |

### 3.3 Threat-to-control mapping

| Attack or failure condition | Control | Required negative test |
|---|---|---|
| France admin changes India identity | France AU-scoped role | India user should not be manageable via France-scoped role |
| App operator changes other apps | Single-app custom role assignment | Unrelated app changes rejected |
| Tenant-wide role silently overrides AU boundary | Enumerate *all* assignments and scopes | Detect and remove unintended global grant |
| Unverified or incorrectly configured custom domain | DNS ownership confirmation and service-change approval | Verification must fail with an absent/incorrect TXT record |
| Fake branded login page | User education plus sign-in hostname validation | Teach that branding alone is **not** proof of authenticity |
| Unmanaged local administration | Device join and local admin governance | Non-eligible user cannot join under restricted policy |

## 4. Environment prerequisites and operating rules

### 4.1 Minimum lab resources

- A **nonproduction** Entra workforce tenant with an actual `onmicrosoft.com` initial domain.
- Test-only users for the fictional personas; initialize unique passwords securely, protect with MFA, and do not put credentials in the repository.
- Microsoft Entra ID **P1/P2** for custom roles and AU administrators. **P2** is relevant for optional PIM workflows; check licensing before enabling [R2, R3, R4].
- Sufficient role privileges: primarily **Privileged Role Administrator** for Entra role setup and AU creation; **Domain Name Administrator** for domains; **Organizational Branding Administrator** for branding; **Groups Administrator/User Administrator** for groups/users as applicable [R3–R7, R9].
- If doing real DNS verification, a **separately owned real domain** and the registrar's DNS dashboard; `*.example` is intentionally unusable as a live verification target.
- If doing the device join test, a **disposable supported Windows test VM** with local recovery access; optionally Intune licenses if testing MDM settings.
- For Microsoft 365 service-domain proof, a Microsoft 365 subscription and a test mailbox, but **no unapproved change to live corporate MX records**.
- A safe access recovery plan, including emergency access administrative identities protected per your organization's policy. Never apply a tenant-wide lockout control first to your only admin.

### 4.2 Prepare the lab tenant and accounts

1. Open **https://entra.microsoft.com** and sign in as an authorized privileged administrator.
2. **Confirm tenant context:** Select the directory/tenant switcher if necessary. Record **Tenant ID**, display name and initial domain from **Entra ID > Overview**.
3. Open **Entra ID > Users > All users > New user > Create new user**.
4. For each persona above, supply a display name and a unique `@YOURTENANT.onmicrosoft.com` UPN. Record credentials in your secure password manager, not in this README. For a repeatable lab, create `asha`, `luc`, `priya`, `eleanor`, `dev`, `marta`, `hugo`, `ananya` and two additional independent test admin/service accounts if suitable.
5. Ensure **Hugo** and **Ananya** are standard users and have no privileged role by default. Do **not** grant Global Administrator to fictional personnel to “make tests work.”
6. Create a local evidence folder under your own GitHub project: `evidence/` (do not commit screenshots showing tokens, emails, tenant IDs, or personal data without redaction).
7. Record the original settings and role assignments before changing anything. This baseline is your rollback reference.
8. Create a change record named `CHG-NMHFS-IDENTITY-001`, with owner, implementation window, validation owner, and backout criteria.

**Baseline evidence:** Tenant overview, test-user inventory, signed change record, and screenshot of original role assignments.  
**Safety checkpoint:** Confirm at least one independently usable recovery admin before changing group/device authoring settings.

---

## 5. Lab 01: Built-in roles and secure delegation

**Skill:** Configure and manage built-in Microsoft Entra roles.  
**Real-world problem:** An India support specialist is a tenant-wide User Administrator and can manage identities in the France division; the audit team demands business-function-based access.  
**Architecture objective:** Separate duration, role permission, assignment scope, and business ownership. Assignment is the grant; the job title is not [R2, R10].

### 5.1 Design and preflight

1. In **Entra ID > Roles & admins > All roles**, search for **Helpdesk Administrator**, **User Administrator**, **Domain Name Administrator**, and **Organizational Branding Administrator**.
2. Open each role by selecting its name, then use **Description** to inspect the detailed permissions and sensitive limitations. Capture screenshots [R10].
3. Create a mapping: Luc and Priya should receive **regional-scoped Helpdesk Administrator** in Lab 03, not a tenant-wide role. Marta needs domain administration; Eleanor needs branding administration.
4. Document why **Domain Name Administrator** is tenant-wide for the domain workflow and why a geographically scoped role is unsuitable for changes that affect the entire tenant.
5. Ensure your session has sufficient permissions to assign roles, normally **Privileged Role Administrator**; record who approved each assignment [R2].

### 5.2 Execute two controlled tenant-scope assignments

1. Open **Entra ID > Roles & admins > All roles**.
2. Search **Domain Name Administrator**, select the role **name**, then **Add assignments**.
3. Select **Marta Silva** and select **Add**. If an Entra PIM experience opens, choose the approved eligible or active assignment workflow, with justification and the narrowest permitted duration.
4. Return to **All roles**, open **Organizational Branding Administrator**.
5. Select **Add assignments**, select **Eleanor Walsh**, then **Add** (or complete the PIM pathway if shown).
6. Open **Entra ID > Users > All users > Marta Silva > Assigned roles**; verify the domain assignment and scope.
7. Repeat for Eleanor to verify branding delegation.
8. Sign in using a **separate browser profile** as Eleanor. Navigate to **Entra ID > Domain names**. Verify that a branding administrator alone cannot perform domain-management operations; do not modify anything for this negative test.
9. Capture results. Note that viewing a blade is not proof of write authorization. Rely on displayed assignment/permission and on a controlled write test where safe.

### 5.3 Validate and troubleshoot

- **Pass:** Marta has Domain Name Administrator and Eleanor has Organizational Branding Administrator; neither receives Global Administrator; unrelated tasks lack write capability.
- **If Add assignments is unavailable:** Inspect actual signed-in identity, privileged role activation, and any tenant policy. Do *not* broaden access using Global Administrator as a troubleshooting shortcut.
- **If a role is indirect:** Check whether it is granted through a role-assignable group, rather than assuming an error [R11].
- **Rollback:** Privileged admin opens the affected role > **Assignments**, selects the test assignment, and removes it after Labs 05–06 are complete; with PIM, remove eligibility/active assignment through PIM as applicable.

**Evidence:** `L01-role-matrix.md`, `L01-marta-assignment.png`, `L01-eleanor-assignment.png`, `L01-negative-test.md`.

---

## 6. Lab 02: Custom role engineering

**Skill:** Configure and manage custom Microsoft Entra roles.  
**Real-world problem:** Dev Mehta must grant staff access to one claims application. Application Administrator would grant unnecessary app management capabilities.  
**Target:** An Entra custom role with **`microsoft.directory/servicePrincipals/appRoleAssignedTo/read`** and **`microsoft.directory/servicePrincipals/appRoleAssignedTo/update`**, assigned at **one enterprise application**, not organization-wide [R3].

### 6.1 Prepare a safe target enterprise application

1. Open **Entra ID > Enterprise applications > All applications**.
2. Choose an existing **nonproduction** enterprise app called `Claims-Pilot`. If none exists, create/use an approved nonproduction enterprise application via **New application** according to its supported gallery or custom integration path. **Do not** assign a test admin to a production enterprise app.
3. Open `Claims-Pilot > Users and groups` and note current assignments for rollback.
4. Open **Entra ID > Enterprise applications > All applications** and choose a **different** test app, if available, as your negative control. Record its name.

### 6.2 Create custom role

1. Sign in as a **Privileged Role Administrator**.
2. Go to **Entra ID > Roles & admins > New custom role**.
3. On **Basics**, set Name: `NMHFS Claims Assignment Operator`.
4. Set Description: `Manage user/group assignments to the scoped Claims-Pilot enterprise application only`.
5. Select **Next** to open **Permissions**.
6. Search for `microsoft.directory/servicePrincipals/appRoleAssignedTo/read`; select the permission if offered.
7. Search for `microsoft.directory/servicePrincipals/appRoleAssignedTo/update`; select it. This is the key management permission. If the portal exposes a different set, use Microsoft Learn [R3] to confirm availability instead of substituting broad permissions.
8. Select **Next > Review + create > Create**.
9. Reopen the role from **Roles & admins** and verify the definition includes only the intended supported actions.

### 6.3 Assign at *app* scope, not tenant scope

1. Navigate to **Entra ID > Enterprise applications > All applications > Claims-Pilot**.
2. Open its **Roles and administrators** blade if displayed; otherwise follow the supported **custom enterprise app role** assignment experience in [R3] for the current interface.
3. Select `NMHFS Claims Assignment Operator`.
4. Select **Add assignments**, choose **Dev Mehta**, and finish the grant.
5. Return to **Entra ID > Users > Dev Mehta > Assigned roles** and record the exact **resource scope**. If it shows the whole tenant, **stop and remove the assignment** before proceeding.
6. In a separate browser session, sign in as Dev; open **Claims-Pilot > Users and groups** and verify the **Add user/group** operation is available.
7. In an approved test, assign **Hugo** to `Claims-Pilot`, save, then verify the assignment. Remove Hugo afterward.
8. Open the unrelated test app's **Users and groups** view as Dev and verify that Dev cannot change assignments solely by virtue of this scoped role.

### 6.4 Security decision and cleanup

- **Pass:** Write permitted for assigned `Claims-Pilot` operations, not for another enterprise application; custom role does not include app credential management or tenant-wide privileges.
- **Architect warning:** Permission *definition* and assignment *scope* are separate. A narrowly named custom role becomes dangerous if granted at tenant scope.
- **Rollback:** Remove Dev's scoped assignment, revert test user assignment, and delete the custom role only after all relevant assignments are removed.

**Evidence:** `L02-custom-role-permissions.png`, `L02-app-scope.png`, `L02-positive-negative-tests.md`.

---

## 7. Lab 03: Administrative-unit design and implementation

**Skills:** Recommend when to use AUs; configure and manage AUs.  
**Real-world problem:** Support teams follow regional data-handling processes, but separate tenants would fragment collaboration and introduce operational complexity.  
**Answer:** Use **regular administrative units** to delegate supported identity-management actions to regional administrators [R4].

### 7.1 Decide where AUs fit

| Requirement | AU useful? | Architect interpretation |
|---|---|---|
| France help desk manages France users | **Yes** | Assign supported role with France AU resource scope |
| India help desk manages India users | **Yes** | Same role, different scope |
| Full legal separation and independent tenant policy | **No** | Evaluate separate tenants when independently required |
| Region-specific Conditional Access configuration | **Not by itself** | Conditional Access requires separate policy targeting |
| Isolating all data read access | **No** | AU-scoped Entra administration is not a substitute for application authorization |
| Protecting highly sensitive accounts from unscoped administration | **Consider restricted management AU** | Extra rules and limitations apply; do not turn it on casually [R12] |

### 7.2 Create two standard AUs

1. As **Privileged Role Administrator**, navigate to **Entra ID > Roles & admins > Admin units**.
2. Select **Add**.
3. Under **Name**, enter `AU-FRA-Operations` and Description: `France regional standard-user support boundary`.
4. Leave **Restricted management administrative unit = No** for this initial demonstration. Restricted AUs are a separate, more advanced decision.
5. Continue to **Review + create**, then select **Create**.
6. Repeat steps 2–5 for `AU-IND-Operations` with a matching description.
7. Verify both administrative units appear in the list [R4].

### 7.3 Add scope members

1. Open **AU-FRA-Operations**.
2. Open **Users** or the **Members** pane according to the portal presentation, select **Add member**, find **Hugo Laurent**, and confirm.
3. Open **AU-IND-Operations**, add **Ananya Iyer**, and confirm.
4. Capture both member lists.
5. Optional: add other **test-only** users by region to show scale. Do not move a user's actual tenant or change group membership unnecessarily.

### 7.4 Delegate regional help desk

1. In **AU-FRA-Operations**, choose **Roles and administrators**.
2. Select **Helpdesk Administrator** and **Add assignments**.
3. Choose **Luc Moreau** and confirm the AU-scoped assignment; record **scope = AU-FRA-Operations**.
4. In **AU-IND-Operations**, repeat the procedure for **Priya Nair**.
5. Open **Entra ID > Users > Luc Moreau > Assigned roles** and inspect his role and scope.
6. Repeat for Priya; confirm neither receives tenant-wide Helpdesk Administrator.

### 7.5 Demonstrate containment safely

1. In a separate browser profile signed in as **Luc**, open Hugo's profile. Confirm that permitted support capabilities appear for Hugo.
2. Open Ananya's profile. Confirm that Luc cannot perform the AU-scoped support operation on an India user.
3. Reverse the comparison with Priya: Ananya is in scope; Hugo is outside her scope.
4. **Do not actually reset another user's password simply to prove permissions.** Prefer role/scope inspection or an approved disposable test account for a real positive action.
5. Log the observed permission outcome, the exact signed-in identity, and any other assignments potentially influencing it.

### 7.6 Advanced challenge: restricted-management AU analysis

Draft a change proposal to move a separately created **test executive account** into a **restricted management AU**, but do not enable this in a shared tenant during the core lab. Analyze which tenant-wide admins will lose permitted management operations, how membership is controlled, and exception handling. AU membership-update custom permissions have distinct behavior from permission to modify protected member objects [R12].

**Evidence:** `L03-AU-architecture-decision.md`, `L03-AU-membership.png`, `L03-scoped-roles.png`, `L03-boundary-test.md`.

---

## 8. Lab 04: Effective-permissions investigation

**Skill:** Evaluate effective permissions for Microsoft Entra roles.  
**Real-world problem:** During the region test, Luc can unexpectedly manage an India account. A security architect must reconstruct privilege, not trust the first role displayed.  
**Key model:** Effective entitlement depends on **role definition + every active assignment + scope + how access is granted**, and on applicable licenses, workflow and service-specific behavior [R10, R13].

### 8.1 Inspect the baseline

1. Open **Entra ID > Users > Luc Moreau > Assigned roles**.
2. Record each **role**, **scope**, **assignment path** (direct or group), and **state** (if PIM is present).
3. Open **Entra ID > Roles & admins > Helpdesk Administrator > Description** and inspect supported operations.
4. Open **Entra ID > Roles & admins > Your role** to compare the currently signed-in administrator's access with Luc's, avoiding identity/session confusion.
5. Search for any direct **User Administrator** or **Helpdesk Administrator** grant for Luc that applies tenant-wide.
6. If a role is group-assigned, open **Entra ID > Groups > All groups > [role-assignable group] > Assigned roles** and inspect membership and grants [R11, R13].

### 8.2 Controlled competing-assignment exercise

> Bridging risk deliberately for testing means **use only disposable identities**, a named approver, and immediate rollback. Do not deliberately weaken a real organization's privileged access.

1. In a **test-only** tenant, authorize a short demonstration of a tenant-wide Helpdesk Administrator assignment to **Luc**, with an expiry/rollback plan. Skip this mutation entirely if no safe isolated tenant exists.
2. Privileged admin opens the **Helpdesk Administrator** role from **Roles & admins** and adds **Luc** at tenant scope; use a short PIM assignment if validly configured and supported, otherwise add the direct role temporarily.
3. Reopen Luc's **Assigned roles**. You should now observe the *regional* and the *tenant-wide* grants separately.
4. Repeat the controlled out-of-scope test against an **India disposable test user**. Record the difference between before and after in the evidence table below.
5. Remove the tenant-wide assignment immediately using the role's **Assignments** or PIM experience.
6. Reload Luc's **Assigned roles** and rerun the test. The unintended grant must be absent.
7. Record the remediation as a *cause-and-effect* finding: scoped assignment did not fail; an overlapping, broader assignment defeated the intended regional boundary.

### 8.3 Audit matrix

| Persona | Role | Assignment path | Scope | France in scope? | India in scope? | Finding |
|---|---|---|---|---|---|---|
| Luc | Helpdesk Administrator | Direct | AU-FRA | Yes | No | Intended |
| Luc | Helpdesk Administrator (temporary) | Direct | Tenant | Yes | Yes | **Excessive**; remove |
| Priya | Helpdesk Administrator | Direct | AU-IND | No | Yes | Intended |
| Dev | Custom app assignment operator | Direct | Claims-Pilot app | N/A | N/A | App-object scoped |
| Marta | Domain Name Administrator | Direct | Tenant | N/A | N/A | Necessary domain stewardship |

Fill the **actual observed outcome** as an additional column in your own evidence copy. The table shows the *expected design result*, not a claim that the lab has been executed.

### 8.4 Optional read-only Microsoft Graph audit

Use a workstation with Microsoft Graph PowerShell installed and an authorized read account. This script **reads** role assignments and definitions; it performs no mutation [R10, R13].

```powershell
# Run only after installing Microsoft.Graph and consenting to the required scopes.
Connect-MgGraph -Scopes "RoleManagement.Read.Directory","User.Read.All"
Get-MgContext | Select-Object TenantId, Account, Scopes

# Inspect role definitions and explicit assignments in the tenant.
Get-MgRoleManagementDirectoryRoleDefinition -All |
    Select-Object DisplayName, Id, IsBuiltIn

Get-MgRoleManagementDirectoryRoleAssignment -All |
    Select-Object PrincipalId, RoleDefinitionId, DirectoryScopeId, AppScopeId |
    Export-Csv -Path "./entra-role-assignments.csv" -NoTypeInformation
```

**Interpretation limitation:** A raw role-assignment export is **not** itself a computed “effective permissions” report. Resolve principal ID, role definition, direct/group path, active PIM state and scope separately. Review future service-specific access decisions by testing the task with appropriate authorization.

**Evidence:** `L04-permissions-analysis.md`, `L04-before-after.png`, redacted `entra-role-assignments.csv`, and a finding with owner, impact and remediation.

---

## 9. Lab 05: Domains across Entra and Microsoft 365

**Skill:** Configure and manage domains in Microsoft Entra ID and Microsoft 365.  
**Real-world problem:** The acquired unit needs a trusted sign-in suffix and reliable Microsoft 365 mail routing, without interrupting existing mail.  
**Hard prerequisite:** Own a **real** domain or use your *actual verified test domain*. `identity.nmhfs.example` is a fictional design placeholder and will not work for public ownership validation.

### 9.1 Planning and dependency review

1. Marta receives approved DNS access to your **actual test domain** (call it `LABDOMAIN.TLD` below).
2. Document existing nameserver delegation and all current DNS entries. Do **not** remove records to “clean up” DNS.
3. Obtain a complete list of existing mailboxes and the intended email routing plan.
4. Agree that verification is a **separate change** from moving mail service MX records. Microsoft 365 guidance recommends provisioning user mailboxes before mail cutover [R5].
5. Confirm that the domain is not verified in another Entra tenant; resolve ownership rather than working around it [R6].
6. Ensure **Marta** has **Domain Name Administrator** and retain a separate emergency admin [R5, R6].

### 9.2 Add and verify custom domain in Microsoft Entra ID

1. As Marta, sign in to **https://entra.microsoft.com**.
2. Open **Entra ID > Domain names > Add custom domain**.
3. Enter your real owned `LABDOMAIN.TLD` and select **Add domain**.
4. On the new domain's page, record the **exact TXT or MX verification record** Microsoft displays. **Do not invent the verification token.**
5. In the registrar's DNS management console, create precisely that requested verification **TXT record** (recommended for lab isolation) at the instructed DNS name, then save.
6. Return to **Entra ID > Domain names**, open `LABDOMAIN.TLD`, and select **Verify**.
7. If verification fails, inspect the exact host, TXT value, DNS propagation and existing ownership. Repeat only after correcting evidence, not by randomly replacing records [R6].
8. Capture **Verified** status. Decide whether **Make primary** is appropriate: a tenant primary-domain change affects defaults for **new users**, not the UPNs of existing users [R6].
9. **Optional, controlled test:** Make this verified domain primary only if the test tenant requires it, and create one disposable test user to confirm the initial suggested UPN suffix; restore the original desired primary after testing.

### 9.3 Configure the same domain for Microsoft 365 services

1. Sign in to **https://admin.microsoft.com** with an authorized domain administrator.
2. Open **Settings > Domains** and select the verified domain or choose **Add domain** if it is not displayed in that workflow.
3. Follow the wizard to verify ownership if prompted. If **Domain Connect** is supported by the registrar, review the proposed automatic DNS updates before accepting them [R5].
4. Select the services you intend to use (for example Exchange Online). Copy the **exact DNS records** the wizard provides rather than entering generic MX, SPF, CNAME or SRV values.
5. **Pre-cutover gate:** Ensure test mailboxes and aliases exist and that approved transfer steps, rollback contacts, DNS TTL and routing observations are recorded.
6. For a dedicated **throwaway domain with no live mail**, apply the shown DNS records at its registrar. For any domain carrying real mail, **stop at the change approval gate** unless formally authorized.
7. Allow DNS to become observable, then use **Microsoft 365 admin center > Settings > Domains > [domain] > DNS records** or the current wizard to validate required records.
8. With authorization and test mailboxes, send outbound and inbound **test messages**, inspect headers, then document SPF, DKIM and DMARC readiness as separate mail-security work items.
9. Do not assume domain verification alone guarantees mail delivery, Teams or SharePoint readiness.

### 9.4 Negative tests and rollback

- **Negative test:** Record that an absent/wrong verification TXT record does not satisfy domain ownership. Do not spoof tokens on third-party domains.
- **Common blocker:** “Domain in use by another tenant.” Escalate authorized domain-release procedure; do not claim or detach another organization's domain.
- **Rollback:** Revert approved test-only service DNS changes via documented original values; delete disposable UPNs/aliases as appropriate, then remove the domain **only after** all dependent objects are cleared. Never remove live MX during lab cleanup [R5, R6].

**Evidence:** `L05-DNS-change-plan.md`, redacted verification-record screenshot, `L05-domain-verified.png`, `L05-M365-service-readiness.md`, and approved mail test results if performed.

---

## 10. Lab 06: Company branding and sign-in integrity

**Skill:** Configure company branding settings.  
**Real-world problem:** Users cannot distinguish genuine organizational entry points; the acquired company's identity experience is inconsistent.  
**Architect warning:** Branding helps familiarity but **does not authenticate the website**. Educate users to verify the exact legitimate Microsoft sign-in hostname and use phishing-resistant authentication where deployed.

### 10.1 Prepare approved design assets

1. Eleanor obtains an approved **NMHFS logo** (PNG preferred), accessible color palette, approved sign-in text, and help desk instructions.
2. Confirm the tenant has a qualifying license and Eleanor has **Organizational Branding Administrator** [R7].
3. Check the image dimensions and upload limits **shown in the portal** before preparing assets, because requirements vary by branding element.
4. Avoid misleading sign-in text, fake security promises, or instructions to provide passwords outside the trusted sign-in flow.
5. Document what users should do if a sign-in page looks unfamiliar.

### 10.2 Configure default branding

1. As Eleanor, open **https://entra.microsoft.com**.
2. Navigate to **Entra ID > Custom branding** or find **Company branding** via the Entra admin center search (naming varies by portal experience).
3. Open the **Default sign-in experience** and choose the option to **Customize** or **Edit**.
4. Upload the approved **banner logo** and optional background image, respecting the displayed file rules.
5. Configure a company-approved page background color or supported style options if available.
6. Enter an approved sign-in description such as: `Authorized NMHFS workforce and approved partners only. Report suspicious sign-ins to the service desk.`
7. Enter a supported help desk or footer message where offered. Do not assume embedded web links will be clickable [R7].
8. Preview the page on supported desktop/mobile layouts, check contrast and readability, then **Save**.
9. If multilingual localization is needed, add a supported **French (`fr`)** localized experience with approved French copy and save; document any fallback behavior.
10. Open a **private browser session** and start a sign-in using an NMHFS test UPN, confirming the expected branding appears in the relevant sign-in flow.

### 10.3 Security and quality validation

- Screenshot the default and French login presentations where available; do not screen-capture passwords or live access tokens.
- Test accessibility and mobile browser layout. Record any untranslated or clipped text.
- In a live demonstration, show **both** a branded legitimate page and an explanation that attackers can copy branding. The decisive indicators include trusted URL/domain and strong authentication, not a logo.
- **Do not base a new workforce-tenant rollout on custom CSS**. Microsoft documents availability restrictions for recently created tenants and ongoing CSS deprecation [R14].
- **Rollback:** Reopen default branding, restore prior approved assets and strings, or remove the lab customizations according to the portal. Archive the design and change record.

**Evidence:** `L06-brand-assets-register.md`, `L06-default.png`, `L06-fr.png`, `L06-anti-phishing-demo.md`.

---

## 11. Lab 07: Tenant, user, group, and device governance

**Skill:** Configure tenant properties, user settings, group settings, and device settings.  
**Real-world problem:** The tenant has inconsistent defaults and uncontrolled delegation. NMHFS needs a baseline that applies principle of least privilege without obstructing approved collaboration.

### 11.1 Part A: Tenant properties

1. As an authorized tenant administrator, open **Entra ID > Overview** and capture tenant name, object ID/tenant ID and licensing details.
2. Navigate to **Entra ID > Properties** (use Entra search if menu naming differs).
3. Record the current **Name**, technical contact, privacy contact or privacy statement values where the portal exposes them.
4. Set an approved organization customer-support or technical contact value using **nonpersonal test details** for the lab, and save if editable.
5. Inspect **Security defaults** status as a *separate* security control, but make **no change** in this lab. Enabling or disabling it can affect authentication behavior and must be coordinated with Conditional Access and MFA rollout.
6. Document tenant awareness settings, ownership, responsible security contact and exception-approval process.
7. Capture before/after values; verify the updated contact or property in the same blade.

### 11.2 Part B: User settings

1. Open **Entra ID > Users > User settings**.
2. Record the present choices for end-user application registration and user access to administrator surfaces where displayed; do not guess defaults.
3. For the fictional regulated business, propose a documented policy: ordinary employees do **not** broadly register applications unless approved developer needs exist. Distinguish this organization-specific recommendation from Microsoft's product default.
4. In the dedicated lab tenant only, set the available **Users can register applications** control to the approved restrictive value, then save. Ensure permitted developer roles or approval workflows are available before deploying to production.
5. Locate the setting governing user access to the Entra administration portal (where exposed), choose the restrictive policy approved for the test tenant, and save.
6. In a standard-user browser session, inspect whether the admin experience is restricted as configured. **Do not treat portal hiding as an authorization boundary**: Entra RBAC permissions still govern API authorization.
7. Check whether the tenant security contact has an established process for exceptions and developer requests.
8. Restore any settings not part of the approved target baseline after the demonstration.

### 11.3 Part C: Group settings

1. Open **Entra ID > Groups > General** or locate the corresponding **Group settings** portal area [R9].
2. Record the current self-service choices for **security group creation** and **Microsoft 365 group creation**.
3. Propose a regulated-tenant baseline: only explicitly authorized populations should create business-critical collaborative groups; security groups used for privileged access receive dedicated governance.
4. For the **lab tenant**, use the available security-group self-service toggle to disallow unrestricted creation, if this aligns with your test requirement; **Save**.
5. Verify in a standard test-user session whether unauthorised security group creation is restricted through the chosen workflow.
6. Create a normal **security group** named `GRP-NMHFS-Claims-Test` as an approved Groups Administrator via **Entra ID > Groups > All groups > New group**.
7. Enter a descriptive name and purpose, choose **Assigned** membership, select an owner, add Hugo as a member, then **Create** [R9].
8. Open the group, verify owner and member lists, and test authorized owner maintenance on this **nonprivileged** group.
9. Explicitly record that **role-assignable groups** have special protection and requirements: they must be created with role assignment enabled at creation and cannot retroactively convert an existing group [R11].
10. Document Microsoft 365 group creation restrictions as a **separate** design decision; where portal controls are insufficient, use the officially documented Microsoft Graph group-settings approach [R15]. Do not run blanket tenant-wide group policy scripts without review.
11. Roll back the sample group after dependent labs are complete, and restore self-service settings if changed only for testing.

### 11.4 Part D: Device settings

1. Open **Entra ID > Devices > Overview > Device settings** or **Entra ID > Devices > All devices > Device settings**, depending on the current portal navigation [R8].
2. Record **Users may join devices to Microsoft Entra ID**, **maximum number of devices per user**, and **additional local administrators** where available.
3. Create an assigned security group `GRP-NMHFS-EntraJoin-Pilot` with the Groups Administrator and place **one disposable device-test user** into it.
4. Set **Users may join devices to Microsoft Entra ID** to the supported **Selected** option and select `GRP-NMHFS-EntraJoin-Pilot`, provided the portal supports that selection and the change is safe in your isolated tenant.
5. Set an approved pilot-tenant **maximum number of devices per user** after evaluating existing devices. Record original and new values. Do not choose arbitrarily low values for production users.
6. Keep broad **Additional local administrators** grants empty or limited to an approved support population; note that the relevant Entra role grants local administration broadly across joined devices, so it is **not** a granular per-device solution [R16].
7. On a disposable, supported **Windows 11 Pro or Enterprise** VM, sign in as an allowed test user and navigate to **Settings > Accounts > Access work or school > Connect > Join this device to Microsoft Entra ID**. Follow the join prompts using the test identity. **Never detach or rejoin a production laptop to test policy.**
8. On the enrolled VM, open Terminal/Command Prompt and execute:

   ```powershell
   dsregcmd /status
   ```

   Review `AzureAdJoined` in output as the local join-state indicator and record the corresponding Entra device entry [R17].
9. For a **separate, unjoined** disposable VM, try the join workflow with a **non-allowed** test user. Confirm that directory policy prevents unauthorized join under the applied configuration; save sanitized error details.
10. Back in **Entra ID > Devices > All devices**, inspect the test device's join information and any management/compliance details available. If **Intune enrollment** is relevant, validate through Intune separately; Entra join alone isn't proof of device compliance.
11. If cleanup is required, use the supported operating-system **Disconnect / workplace account** and device decommissioning flow; coordinate Entra device deletion only after the disposable VM no longer depends on the identity.
12. Restore original join policy and device quota if this was solely an experiment, or formally approve the pilot target settings.

### 11.5 Baseline acceptance table

| Category | Policy intent | Verification | Rollback owner |
|---|---|---|---|
| Tenant properties | Correct business and technical contacts | Stored properties reviewed | Tenant administrator |
| User settings | Controlled app-registration and admin-portal experience | Standard-user test + RBAC review | Tenant settings owner |
| Group settings | Govern creation/ownership without breaking collaboration | Unauthorized/authorized group tests | Groups Administrator |
| Device settings | Limited join population and managed local admin exposure | Allowed/denied join comparison | Device identity owner |

**Evidence:** `L07-tenant-baseline.md`, `L07-user-settings.png`, `L07-group-governance.png`, `L07-device-policy.png`, redacted `L07-dsregcmd.txt`, `L07-test-results.md`.

---

## 12. Capstone: Multi-region identity control failure

### 12.1 Scenario injection

**Fictional event:** During NMHFS's first post-acquisition audit, an India employee reports that Luc from the French help desk could change their profile. Meanwhile, a mail migration engineer requests an immediate MX change to “fix domain verification,” and a phishing drill reveals that employees trust any page with the NMHFS logo.

### 12.2 Incident response and design challenge

Execute in order:

1. **Stabilize:** Separate test from real operations; do not make speculative changes to production identities or DNS.
2. **Identify principal:** Confirm precisely which Luc account and session performed the suspected admin activity.
3. **Reconstruct:** Review Luc's assigned roles including direct/group paths, PIM state (if any), and scopes. Compare audit records with approved change access. [R10, R13]
4. **Prove:** Compare AU ownership and membership of Ananya and Hugo, then verify there is no broader inherited/independent role assignment.
5. **Explain root cause:** If a tenant-wide assignment exists, regional delegation did not *by itself* fail; the additional grant expanded access. Remove only the excess grant after ensuring no operational dependency.
6. **Protect service continuity:** Confirm domain ownership using the Microsoft-generated TXT record; reject the immediate MX move unless the mail-cutover gate is fully satisfied.
7. **Improve user defenses:** Publish an anti-phishing awareness demonstration: recognizable logos can be copied; verify trusted site location and approved sign-in methods.
8. **Govern recurrence:** Introduce periodic role-assignment review and exception expiry, AU membership checks, service change controls, and changes to tenant/group/device settings under a documented authorization workflow.
9. **Retest:** Repeat positive and negative tests from Labs 03–07, and compare audit snapshots before and after.
10. **Present:** Deliver a short executive brief emphasizing blast-radius reduction, service availability, and ownership.

### 12.3 Mermaid process flow

```mermaid
flowchart TD
    A[Unexplained cross-region admin ability] --> B[Confirm identity, account, and audit record]
    B --> C[Enumerate all role assignments and scopes]
    C --> D{Tenant-wide or other excessive grant?}
    D -- Yes --> E[Approve removal and backout]
    E --> F[Remove excess assignment]
    D -- No --> G[Investigate role definition, group path, membership, and service behavior]
    F --> H[Perform regional positive and negative tests]
    G --> H
    H --> I{Correct least privilege?}
    I -- No --> C
    I -- Yes --> J[Publish evidence and governance recommendation]
```

### 12.4 Capstone deliverables

- Executive incident synopsis (business impact, affected administrative boundary, evidence, remediation)
- Before-and-after assignment matrix with precise directory/app/AU scopes
- Domain-change impact assessment and refusal/approval criteria
- Sign-in trust awareness storyboard
- Residual risks and 30/60/90-day improvement recommendations (proposed, not historical results)

---

## 13. Evidence register and acceptance criteria

| Evidence ID | Lab artifact | Acceptance check |
|---|---|---|
| E-01 | Built-in-role description and assignments | Named persona granted only designated business role |
| E-02 | Custom role permission definition | Correct actions, no app credential/admin extras |
| E-03 | Enterprise application-scoped assignment | Single-app positive/negative authorization test |
| E-04 | AU inventory and membership | France and India AUs contain expected lab users |
| E-05 | Regional help desk scope analysis | Within-region support possible, outside-region denied absent another grant |
| E-06 | Role permissions root-cause log | Every relevant active assignment and path reconciled |
| E-07 | Domain ownership validation | Microsoft Entra shows verified real test domain |
| E-08 | Microsoft 365 DNS readiness | Proposed service records reviewed, physical cutover approved separately |
| E-09 | Sign-in branding screenshots | Default and optional localized presentations conform to approved copy |
| E-10 | Tenant/user/group/device baseline | Before/after settings, change owners and rollback recorded |
| E-11 | Device join test | Pilot allowed, nonpilot denied under applied lab policy |
| E-12 | Capstone case study | Root cause, controls, evidence and executive narrative aligned |

### Evidence template

```markdown
## Evidence E-__
- Lab / task:
- Change record:
- Tenant alias (do not publish tenant IDs):
- Acting identity and assigned role:
- Target resource and scope:
- Precondition:
- Exact portal path or command:
- Expected result:
- Observed result: [TO BE COMPLETED BY LAB OPERATOR]
- Screenshot filename (redacted):
- Failure / troubleshooting notes:
- Security consequence:
- Rollback result:
- Reviewer and approval date:
```

### Exit criteria

- [ ] All seven action areas executed or explicitly marked **blocked by license, permissions, owned-domain availability, or device environment**.
- [ ] Every requested permission recorded alongside its **scope**.
- [ ] Each role supports at least one **positive** and where safe **negative** authorization observation.
- [ ] DNS validation is distinguished from Exchange delivery cutover.
- [ ] Branding is explained as usability/recognition, not anti-phishing proof.
- [ ] Original tenant-wide settings and emergency access retained or properly approved for change.
- [ ] Screenshots and exports sanitized before GitHub publication.
- [ ] Lab changes reconciled, cleaned up, or transferred to approved managed baseline.

## 14. Architect and evangelist talking points

### 14.1 Executive explanation (60–90 seconds)

> “NMHFS had a delegation problem, not simply a login problem. Every time a regional help desk received tenant-wide administration, an ordinary support task acquired enterprise-wide risk. We translated responsibilities into least-privilege Microsoft Entra roles, limited regional administration with administrative-unit scopes, and independently tested the effective assignments. We then built trusted domain change procedures, a consistent sign-in experience, governed user and group creation, and a device-join policy. The critical proof is not a configuration screenshot: it is the paired allowed/denied test, plus evidence that no conflicting global grant can bypass the intended boundary.”

### 14.2 Interview discussion prompts and model answers

**Q1. Why not use three different Microsoft Entra tenants for India, France and the UK?**  
**Model:** Separate tenants may be required for genuine organizational independence, but regional support delegation alone is not enough justification. AUs allow supported role assignments to be limited to particular user sets within one tenant. Assess independent policy, legal separation, collaboration, licensing and operating cost before deciding.

**Q2. Why isn't Helpdesk Administrator within a France AU always “France only”?**  
**Model:** It is scoped as a particular assignment. Another direct tenant-wide role or group-derived grant can expand the person's total permissions. The architect evaluates all active assignments and scopes rather than assuming one assignment is exclusive.

**Q3. Why isn't custom role creation enough for least privilege?**  
**Model:** The role's action list and **where the role is assigned** are separate security controls. App assignment management over one app is a different risk from the same permission granted organization-wide.

**Q4. What is the difference between a verified Entra domain and a working Exchange Online mail domain?**  
**Model:** Entra verification establishes control of a DNS namespace; reliable mail requires the chosen Microsoft 365 service configuration, recipient preparation, validated DNS and a controlled routing change. A verification TXT record is not an MX migration plan.

**Q5. Can company branding stop phishing?**  
**Model:** No. Branding can improve consistency but can be imitated. Educate users about the trusted sign-in destination and implement approved authentication protections.

**Q6. Does restricting the Entra admin portal prevent API administration?**  
**Model:** No. Treat portal visibility controls as experience/availability settings, and use actual RBAC permissions to control authorized operations.

**Q7. Is an AU a Conditional Access scope or a replacement for data security boundaries?**  
**Model:** No. An AU is an administrative delegation mechanism for supported Entra roles. Authentication policies and workload-level authorization need their own control design.

### 14.3 Reusable portfolio narrative

> **Project (fictional simulation):** Designed and validated region-scoped Microsoft Entra tenant administration for a regulated multinational organization, including built-in/custom RBAC, application object-level scope, administrative units, entitlement investigation, domain verification and Microsoft 365 DNS safety gates, branded authentication, and tenant/user/group/device governance. Produced positive/negative authorization tests, security decision records, rollback plans, and an executive-ready architecture narrative.

**Portfolio ethics:** Describe this explicitly as a **fictional hands-on lab simulation** until you independently execute and document the tests. Nothing here asserts a delivered customer engagement.

---

## 15. Cleanup and operational handover

Run this checklist under the change record:

1. Export/record closing role assignments and AU membership.
2. Remove the **temporary broader role** used in Lab 04; confirm no other hidden grants remain.
3. Remove test enterprise app user assignments and Dev's test role grant; delete the custom role if no longer used.
4. Remove lab AU-scoped help desk assignments and delete disposable AUs only after dependent membership and assignments are cleared.
5. Restore user, group and device baseline controls that were changed solely for experimentation.
6. Unjoin and decommission disposable devices; remove directory device objects only using the proper cleanup process.
7. Revert branding for the lab if required; do not unnecessarily erase approved identity assets.
8. For a real custom domain, first remove references from users, groups, mailboxes, apps and service configurations before attempting domain removal. Restore original DNS only according to the approved plan.
9. Keep emergency access valid; document every remaining privileged assignment and accountable owner.
10. Commit **sanitized** README, evidence, design decisions, and change summary to GitHub; exclude passwords, recovery codes, unredacted tenant information, personal identifiers, verification tokens and sensitive DNS details.

### Recommended repo structure

```text
sc300-entra-tenant-architect-labs/
├── README.md
├── evidence/
│   ├── README.md                 # Evidence index, redacted screenshots only
│   └── .gitkeep
├── decisions/
│   ├── role-au-decision.md
│   └── domain-cutover-gate.md
├── runbooks/
│   └── rollback-checklist.md
└── .gitignore
```

Example `.gitignore` additions: `*.csv`, `*secret*`, `*token*`, and raw exports; review all material before publishing.

---

## 16. Official Microsoft references

References below are Microsoft Learn documentation used to align exam scope and portal procedures. Navigation can vary between tenants and product revisions.

| ID | Official reference | Use in labs |
|---|---|---|
| R1 | [SC-300 study guide: Skills measured as of October 28, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300) | Measured objective baseline |
| R2 | [Assign Microsoft Entra roles](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/manage-roles-portal) | Built-in and scoped assignment, PIM distinction |
| R3 | [Custom roles to manage enterprise apps](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/custom-enterprise-apps) | Exact app assignment permissions and role creation |
| R4 | [Create or delete administrative units](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/admin-units-manage) | AU requirements and portal steps |
| R5 | [Add custom domain to Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/domains/add-domain?view=o365-worldwide) | Microsoft 365 domain and DNS/service flow |
| R6 | [Manage custom domain names in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/domains-manage) | Domains, primary domain implications |
| R7 | [Configure your company branding](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-customize-branding) | Branding requirements and design |
| R8 | [Manage device identities in the Entra admin center](https://learn.microsoft.com/en-us/entra/identity/devices/manage-device-identities) | Devices and portal settings |
| R9 | [Manage Entra groups and membership](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups) | Group creation and ownership |
| R10 | [List role definitions](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/role-definitions-list) | Understand built-in/custom permissions |
| R11 | [Groups for Entra role assignments](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/groups-concept) | Indirect roles and role-assignable group protection |
| R12 | [Administrative unit custom-role permissions](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/custom-administrative-unit-permissions) | Restricted AUs and membership rights |
| R13 | [List role assignments](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/view-assignments) | User/group assignment scope auditing |
| R14 | [Company branding CSS reference and restrictions](https://learn.microsoft.com/en-us/entra/fundamentals/reference-company-branding-css-template) | Avoid unsupported CSS in new tenants |
| R15 | [Configure Microsoft 365 group settings using PowerShell](https://learn.microsoft.com/en-us/entra/identity/users/groups-settings-cmdlets) | Group policy secondary configuration |
| R16 | [Local administrators on Entra joined devices](https://learn.microsoft.com/en-us/entra/identity/devices/assign-local-admin) | Local admin delegation considerations |
| R17 | [Entra device management FAQ](https://learn.microsoft.com/en-us/entra/identity/devices/faq) | `dsregcmd /status` verification |
| R18 | [Create a custom role in Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/custom-create) | Custom role availability and prerequisites |
| R19 | [Plan Entra join deployment](https://learn.microsoft.com/en-us/entra/identity/devices/device-join-plan) | Device policy rollout planning |
| R20 | [Manage user profile fields](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-user-profile-info) | User properties and permissions |

**Worksheet for operators:** For each external reference, record the access date and any difference between its documented navigation and your actual tenant UI. The lab steps are implementation guidance, **not evidence of execution**.

---

**End of module | SC-300, Domain 1, Entra tenant configuration | NMHFS fictional enterprise**

*This material is a hands-on learning simulation, not an official Microsoft course, published exam question set, or legal/compliance certification.*
