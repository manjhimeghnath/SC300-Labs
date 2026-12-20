# SC-300 | Implement and Manage User Identities
## Enterprise Identity Lifecycle Engineering: Architect and Security Evangelist Lab Portfolio

> **Exam alignment:** Microsoft SC-300, *Skills measured as of October 28, 2026* | Domain: **Implement and manage user identities (20–25%)** | Subdomain: **Create, configure, and manage Microsoft Entra identities**  
> **Scope:** Six in-depth, connected hands-on labs covering **every action stated in the brief**. The preceding module on tenant configuration and other SC-300 subdomains are outside this module.  
> **Audience:** Identity administrators, aspiring security architects, SC-100 candidates, technical consultants, and security evangelists.  
> **Execution style:** Microsoft Entra admin center first, with verified Microsoft Graph PowerShell exercises, negative tests, audit evidence, operating procedures, and rollback.  
> **Version note:** Interfaces, licensing and service defaults can change. Confirm current Microsoft documentation and your available subscriptions before implementation.

[![Microsoft Entra](https://img.shields.io/badge/Microsoft-Entra%20ID-0078D4)](https://learn.microsoft.com/en-us/entra/) [![SC--300](https://img.shields.io/badge/Exam-SC--300-5B3C88)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300) ![Scenario](https://img.shields.io/badge/Scenario-Fictional-2E8B57)

---

## Table of Contents

1. [Mission and exam objective mapping](#1-mission-and-exam-objective-mapping)
2. [Fictional enterprise scenario](#2-fictional-enterprise-scenario)
3. [Architecture, threats, and design decisions](#3-architecture-threats-and-design-decisions)
4. [Environment prerequisites and operating rules](#4-environment-prerequisites-and-operating-rules)
5. [Lab 01: User identity lifecycle engineering](#5-lab-01-user-identity-lifecycle-engineering)
6. [Lab 02: Group architecture and automated membership](#6-lab-02-group-architecture-and-automated-membership)
7. [Lab 03: Custom security attribute governance](#7-lab-03-custom-security-attribute-governance)
8. [Lab 04: Bulk onboarding with portal and PowerShell](#8-lab-04-bulk-onboarding-with-portal-and-powershell)
9. [Lab 05: Device join and registration](#9-lab-05-device-join-and-registration)
10. [Lab 06: Licensing assignment, modification, and reporting](#10-lab-06-licensing-assignment-modification-and-reporting)
11. [Capstone: Acquisition-day identity failure](#11-capstone-acquisition-day-identity-failure)
12. [Evidence register and acceptance criteria](#12-evidence-register-and-acceptance-criteria)
13. [Architect and evangelist talking points](#13-architect-and-evangelist-talking-points)
14. [Cleanup and operational handover](#14-cleanup-and-operational-handover)
15. [Official Microsoft references](#15-official-microsoft-references)

---

## 1. Mission and exam objective mapping

**Mission:** Repair fragmented onboarding and access operations in a multinational enterprise by implementing reliable Microsoft Entra identity lifecycle controls, governable attributes, validated automation, managed device identity and cost-aware licensing. The October 28, 2026 SC-300 skills guide explicitly names these actions [R1].

| Measured action | Applied lab | Verifiable outcome |
|---|---|---|
| Create, configure, and manage users | 01 | Joiner, mover, leaver, restoration and profile-audit tests |
| Create, configure, and manage groups | 02 | Assigned, dynamic and collaboration-group governance |
| Manage custom security attributes | 03 | Protected set, definition, scoped permissions and assignments |
| Automate bulk operations using Entra admin center and PowerShell | 04 | CSV import, status/error review and guarded Microsoft Graph script |
| Manage device join and device registration in Microsoft Entra ID | 05 | Distinct joined and registered test devices, negative test and inventory |
| Assign, modify, and report on licenses | 06 | Direct and group licenses, modification, inheritance/error and usage reports |

**Architect-level lens:** Business process and source of authority, least privilege, licensing, permissions, idempotent operations, failure domains, exceptions, audit and backout.  
**Evangelist-level lens:** Explain security risk in accessible language, demonstrate *before/after* evidence and make the value and limits of each control clear.

> **Boundary:** This module is about the six listed actions, not a complete SC-300 curriculum. All outcomes are **expected** until demonstrated in a tenant. No configuration in this README has been executed against your tenant.

## 2. Fictional enterprise scenario

### 2.1 Organization: Northstar Meridian Health & Financial Services (NMHFS)

*All organization details, persons, incidents, numbers and processes are invented for training.*

NMHFS, based in Bengaluru with operations in Paris and London, acquires a specialist analytics business. Microsoft 365 is the primary productivity platform; Microsoft Entra ID is its workforce identity directory. The acquisition exposes inconsistent onboarding, excess group memberships, personal-device confusion and wasteful subscription allocations.

| Organizational entity | Fictional details |
|---|---|
| Headquarters | Bengaluru, India |
| Regional operations | Paris, France; London, UK |
| Departments | Claims Analytics, Clinical Operations, Finance, Corporate IT |
| Source processes | HR joiner/mover/leaver tickets, manager approval, security review, device staging, service desk |
| Identity platform | Microsoft Entra ID and Microsoft 365 |
| Other technologies | Windows 11 Pro, Microsoft Intune (optional), Exchange Online, Teams, SharePoint, Microsoft Graph PowerShell |
| Initial domain | `YOURTENANT.onmicrosoft.com` (**replace with actual tenant suffix**) |
| User licensing | An existing eligible **test** subscription SKU, selected from real tenant inventory |
| Governance model | Identity security approves attributes, IAM operates users, IT manages devices, Finance validates licensing |

### 2.2 Fictional people and responsibilities

| Persona | Lab account label | Legitimate responsibility |
|---|---|---|
| Asha Rao | `asha` | Identity Security Architect; design and exception approval |
|---|---|---|
| Priya Nair | `priya` | User Administrator; employee joiner/mover/leaver execution |
|---|---|---|
| Luc Moreau | `luc` | France support lead; group ownership and regional verification |
|---|---|---|
| Dev Mehta | `dev` | Automation engineer; approved Microsoft Graph scripts |
|---|---|---|
| Eleanor Walsh | `eleanor` | Attribute Definition Administrator for the pilot attribute set |
|---|---|---|
| Marta Silva | `marta` | Attribute Assignment Administrator for authorized attribute values |
|---|---|---|
| Hugo Laurent | `hugo` | France Claims Analyst, mover case |
|---|---|---|
| Ananya Iyer | `ananya` | India Clinical Operations Analyst, joiner case |
|---|---|---|
| Oliver Reed | `oliver` | UK Claims Analyst, leaver/recovery case |
|---|---|---|
| Finance license owner | `license-owner` | License Administrator; purchase/consumption reconciliation |

Use **only disposable identities** under your real test tenant domain. These sample labels are not credentials.

### 2.3 Incident narrative

The acquisition onboarding wave exposes six problems:

1. **Identity drift:** HR changed Hugo's department, but directory department and access were never updated.
2. **Group escalation:** A user could alter a profile attribute used to qualify for an access-bearing dynamic group.
3. **Attribute confidentiality:** Sensitive organizational classification was put into visible free-text profile fields instead of protected, role-governed custom security attributes.
4. **Import fragility:** A mass onboarding CSV contains errors and an automation script could re-create duplicates on rerun.
5. **Device ambiguity:** A personally registered computer is described as “corporate joined and compliant” even though those are different concepts.
6. **Financial leakage:** The same employee gets direct and group-based license paths, while some employees lack usage locations or available seats.

**Success:** Correct lifecycle state, justified least-privilege group membership, protected custom attributes, no duplicate user creation, accurate device join state and traceable license source.

## 3. Architecture, threats, and design decisions

### 3.1 Target logical architecture

```mermaid
flowchart TB
    HR[HR Change Ticket and Manager Approval] --> IAM[Identity Operations Approval Gate]
    IAM --> USR[Microsoft Entra User Lifecycle]
    USR --> GROUPS[Assigned and Dynamic Groups]
    USR --> CSA[Custom Security Attributes]
    IAM --> BULK[Approved CSV and Graph Automation]
    BULK --> USR
    GROUPS --> LIC[Microsoft 365 Group-based Licensing]
    USR --> DIRLIC[Direct License Exception]
    LIC --> REPORT[License Assignment and Error Report]
    DIRLIC --> REPORT
    DEV[Managed or Personally Owned Windows Device] --> JOIN[Entra Joined or Entra Registered]
    JOIN --> INVENTORY[Entra Device Inventory]
    USR --> AUDIT[Entra Audit Logs and Evidence]
    GROUPS --> AUDIT
    CSA --> AUDIT
    BULK --> AUDIT
    INVENTORY --> AUDIT
    REPORT --> AUDIT
```

### 3.2 Control ownership and decision record

| Decision | Chosen design | Reason and boundary |
|---|---|---|
| Identity source | HR-approved request translated into Entra user state | Avoid manually inferring employment eligibility |
| Mover workflow | Update authoritative department and reevaluate group access | No access by unverified self-service attribute claim [R5] |
| Group patterns | Assigned group for audited access; dynamic group for trustworthy profile fields | Automatic membership is only as secure as underlying attribute write controls [R5] |
| Privileged roles | User, Groups, Attribute Definition, Attribute Assignment and License administrators by task | Global Administrator is not a day-to-day operator [R2, R6] |
| Security attributes | Dedicated attribute set with separately delegated definition/assignment | Ordinary Global Administrator role alone does not confer automatic attribute access [R6, R7] |
| Bulk engineering | Portal CSV for controlled imports, script with preview and duplicate protection | Reduce costly large-scale mistakes [R8, R9] |
| Device boundary | Joined for corporate-managed device, registered for BYOD | Device registration alone does not mean Intune compliant [R10, R11] |
| Licensing | Group-based entitlement for standard workforce; direct only for justifiable exception | Detect source of inheritance, seat shortfall and conflicting services [R12, R13] |

### 3.3 Threat-to-control mapping

| Attack or operational failure | Control | Negative/exception test |
|---|---|---|
| Duplicate identities from retried import | Preflight uniqueness and idempotent PowerShell | Second run produces no create actions |
| Unauthorized role assignment by help desk | Least-privileged User Administrator, separate privileged role process | Standard user cannot grant an admin role |
| Elevated group membership via mutable department | Attribute write-permission review, manager approval, rule testing | Changing department only through approved administrator process |
| Unauthorized reading of classification metadata | Custom security attribute-specific roles | Ordinary admin without attribute role cannot read/write test attribute |
| Unmanaged BYOD mistaken for corporate trusted device | Distinguish registered, joined and managed/compliant state | Registered-only device cannot pass a *hypothetical* compliant-device control without actual compliance |
| Overallocated licenses | SKU inventory, group assignment review, inherited vs direct report | Detect direct plus inherited license sources |

---

## 4. Environment prerequisites and operating rules

### 4.1 Minimum lab resources

- A private nonproduction **Microsoft Entra workforce tenant** under `YOURTENANT.onmicrosoft.com`.
- **Test accounts:** `priya`, `luc`, `dev`, `eleanor`, `marta`, `hugo`, `ananya`, `oliver`; use unique secure passwords, MFA and a securely managed privileged recovery strategy.
- Entra roles appropriate to each task: **User Administrator**, **Groups Administrator**, **Attribute Definition Administrator**, **Attribute Assignment Administrator**, **License Administrator**; elevated role assignments require a separately authorized privileged operator [R2, R6].
- **Microsoft Entra ID P1** and compliant licensing where dynamic membership is implemented; custom security attributes have their own feature/role requirements. Optional governance features may require additional subscriptions [R5–R7].
- **One real assignable test SKU** with available seats (Microsoft 365, Entra or other supported product; choose from actual inventory rather than assume a product exists).
- A safe Windows 11 Pro or Enterprise **disposable corporate test VM**, and a **separate** disposable personal/BYOD Windows test VM or authorized personal test device.
- Microsoft Graph PowerShell on a management workstation to run examples; first inspect installed modules before running `Install-Module Microsoft.Graph -Scope CurrentUser`.
- A redacted evidence folder and a change record. Never publish raw passwords/CSV upload files, token data, private user records or device hardware identifiers.

### 4.2 Prepare the lab and continuity plan

1. Sign in to **https://entra.microsoft.com** as a duly authorized setup administrator.
2. Confirm **Entra ID > Overview** points to the *intended test tenant*, not an employer or customer production tenant.
3. Open **Entra ID > Users > All users**, note any existing personas, and create only the missing test-only accounts.
4. Capture baseline user names, group assignments, license counts, and device settings in redacted local evidence.
5. Open **https://admin.microsoft.com > Billing > Licenses** and confirm the exact subscriptions and remaining seats; if none are available, mark Lab 06's assignment steps **blocked**, complete its read-only reporting and design analysis.
6. Create a change record `CHG-NMHFS-IDENTITY-002`, named approver and rollback owner. Separate user/group/device changes from SKU/billing approvals.
7. Preserve at least one emergency access path and a local admin/recovery method for test devices.
8. Agree an evidence naming rule: `L0X-step-description.png`, plus expected result, actual result, delegated principal and timestamp in `evidence/`.

**Safety checkpoint:** All mutations are restricted to synthetic test identities, disposable groups/devices and approved test licenses. No production HR or clinical data is used.

---

## 5. Lab 01: User identity lifecycle engineering

**Skill:** Create, configure, and manage Microsoft Entra users.  
**Problem:** Hugo's department changed, but his directory information is stale. Oliver's account is due for disablement. Ananya needs a new identity based on an approved HR joiner ticket.  
**Goal:** Demonstrate joiner, mover, leaver and accidental-deletion recovery with secure validation [R2–R4].

### 5.1 Design and preflight

1. Record fictional HR tickets: `JML-101` (Ananya joins Clinical Operations), `JML-102` (Hugo moves to Claims Analytics), `JML-103` (Oliver leaves).
2. Verify HR/manager approval and an agreed effective date for each **fictional** record.
3. Confirm Priya carries the **User Administrator** role; role assignment itself remains under the authorized privileged administrator.
4. Check whether each target is **cloud-only** or synchronized from on-premises AD. Exercise mutations only on cloud-only test accounts; for synced users, update the correct authoritative on-prem system [R3].
5. Record original user properties and group assignments for Hugo and Oliver before changes.

### 5.2 Create and configure Ananya (joiner)

1. As Priya open **Entra ID > Users > All users**.
2. Select **New user > Create new user**.
3. Enter principal name `ananya@YOURTENANT.onmicrosoft.com` (substitute real suffix) and display name `Ananya Iyer`.
4. Follow password-generation fields shown by the portal. Record initial credentials securely and activate password-change requirements as applicable; never copy them into GitHub.
5. Set user type to **Member** and prevent privileged role assignment.
6. Populate **Properties**/**Job information** as the portal permits: Department `Clinical Operations`, Job title `Clinical Operations Analyst`, Country/region `India`, Company name `NMHFS`.
7. Set **Usage location = India (IN)** for a future license assignment. Do not substitute country-of-office for actual authorized usage location.
8. Review details and select **Create**.
9. Search for Ananya under **All users**, open **Properties**, and verify name, department, country and usage location.
10. Check **Assigned roles** and ensure no user-admin or privileged tenant role was unintentionally granted.
11. Sign in using Ananya in a **separate browser** and validate the new account's sign-in under required authentication policies. Capture only sanitized screenshots.

### 5.3 Process Hugo's move

1. Open **Entra ID > Users > All users > Hugo Laurent**.
2. Select **Edit properties** or open **Properties** and the relevant pencil action.
3. In **Job information**, change Department from the recorded old value to `Claims Analytics`; set Job title `Claims Analyst` and Country/region `France`.
4. Select **Save** and reopen Properties to check persistence.
5. Review Hugo's existing **Groups** and **Applications** access. Flag any former-department memberships requiring manual removal.
6. If Hugo belongs to a **dynamic group** dependent on Department, note that membership recalculation is not necessarily instantaneous [R5]. Lab 02 demonstrates this end to end.
7. Update HR ticket state to `Directory updated; access remediation pending` until group/access testing is complete.

### 5.4 Process Oliver's leaver event and recovery drill

1. Open **Entra ID > Users > Oliver Reed**.
2. Capture original group membership and assigned license state; identify any business-owned data or dependent app that needs its own offboarding workflow.
3. In the user profile choose **Block sign-in** or the **Account enabled** setting as presented, and save the disabled state.
4. Use **Revoke sessions** when incident/offboarding policy authorizes it, noting that session and token behavior can vary by application and policy.
5. Verify in the portal that the account is disabled. Use a controlled sign-in test to confirm a new authentication attempt is blocked.
6. Only after separate approval and data-retention review, select **Delete user** for this **disposable test identity**.
7. Navigate to **Entra ID > Users > Deleted users**, find Oliver, and select **Restore user** to demonstrate recoverability.
8. Confirm the restored object and review its account-enabled state, memberships, licensing and other properties before enabling access. **Do not assume recovery is an authorization to reactivate a leaver.**
9. Document that recently deleted users are normally recoverable during Microsoft's documented recovery window; permanent deletion is irreversible [R4].
10. Return Oliver to the intended safe test state (disabled) after restoration.

### 5.5 Verification and troubleshooting

- **Positive:** Ananya exists with correct location, Hugo's profile reflects approved move, Oliver can be disabled and a deleted disposable identity recovered.
- **Negative:** A nonprivileged identity cannot administer another user's object merely because it has access to the Entra portal.
- **Common exception:** A synchronized attribute may not be editable in the cloud. Correct the authoritative source; do not try to force-write an on-premises-owned property.
- **Rollback:** Restore original Hugo properties and only delete/restore disposable test accounts through a documented approval path. Preserve leaver safety state.

**Evidence:** `L01-JML-matrix.md`, `L01-new-user.png`, `L01-mover-properties.png`, `L01-leaver-recovery.md`.

---

## 6. Lab 02: Group architecture and automated membership

**Skill:** Create, configure, and manage Microsoft Entra groups.  
**Problem:** Claims app and license access are granted ad hoc. Group ownership is unclear and employees moving departments retain stale group grants.  
**Goal:** Demonstrate assigned security and Microsoft 365 collaboration groups, dynamic membership rules, safe rule changes, and access revocation proof [R5, R14].

### 6.1 Choose group types deliberately

| Requirement | Group type | Security consequence |
|---|---|---|
| Sensitive application membership with approval | Assigned **Security** group | Manually reviewed adds/removals |
| All Claims workforce, maintained via trusted Department | **Dynamic User Security** group | Rule evaluation and source-attribute integrity critical |
| Collaboration via Teams/SharePoint | **Microsoft 365** group | Distinct workload ownership and data exposure |
| Entra admin role assignment | Dedicated **role-assignable** group (separate specialized feature) | Do not use ordinary self-service groups for privilege grants |

### 6.2 Create an assigned access group

1. As **Groups Administrator**, open **Entra ID > Groups > All groups > New group**.
2. Select **Security**, enter Name `GRP-NMHFS-Claims-Approved` and Description `Manager-approved Claims Pilot access`.
3. Set **Membership type = Assigned**.
4. Select **Owners**, choose Luc and an authorized backup owner; ensure they understand their approval duties.
5. Under **Members**, add Hugo and one other *authorized lab user*. Do not add Ananya merely to make membership look larger.
6. Select **Create**, reopen the group and inspect **Owners**, **Members** and **Properties**.
7. Remove and re-add the approved test member, recording authorization and audit observations.
8. Attempt membership modification from an unapproved standard-user account; expect no permission solely from standard user status.

### 6.3 Create a dynamic Claims workforce group

1. Verify Entra ID P1/P2 entitlement for intended dynamic group users.
2. In **Entra ID > Groups > All groups > New group**, select **Security** and Name `GRP-NMHFS-Claims-Dynamic`.
3. Set **Membership type = Dynamic User**, then **Add dynamic query**.
4. Use **Edit rule syntax** and enter the sample rule below, ensuring the stored user properties match exactly:

   ```text
   (user.department -eq "Claims Analytics") and (user.userType -eq "Member")
   ```

5. Select **OK/Save** to validate the rule; return to the group creation screen and select **Create** [R5].
6. Open the new group, check **Dynamic membership rules**, **Membership processing status**, and **Members**.
7. Confirm Hugo is included after his Department becomes `Claims Analytics`; confirm Ananya is excluded unless her *approved* department satisfies the rule.
8. Change **only a disposable test user's** Department to `Claims Analytics` as an authorized User Administrator; inspect eventual membership addition.
9. Restore the old Department and verify eventual removal. Record timestamps and processing status, not a hardcoded SLA guarantee [R5].
10. Test the proposed rule against sample users **before any subsequent change**, especially if a group controls authorization or licensing.

### 6.4 Create an approved Microsoft 365 collaboration group

1. Open **Entra ID > Groups > All groups > New group**, select **Microsoft 365**.
2. Enter Name `M365-NMHFS-Claims-Collab` and an available mail nickname/alias as prompted.
3. Choose the most restrictive collaboration/privacy option appropriate for the test.
4. Select Luc as owner; add Hugo as member.
5. Select **Create**, reopen and validate group type, ownership and membership.
6. If an associated Teams/SharePoint workload is provisioned, inspect access there **separately**; group creation alone is not proof of every downstream app's effective authorization.
7. Document owner responsibilities for guests, access review, expiration and lifecycle cleanup.

### 6.5 Abuse-case analysis: dynamic attribute tampering

1. Inspect who can edit `department` in Entra or the source directory.
2. Record a threat scenario in which a self-service or on-prem ACL permits an untrusted actor to change Department.
3. Demonstrate with a *controlled administrator action* against a disposable user how the membership rule would add them if the property matched.
4. Revert the property; propose authoritative HR synchronization, restricted write ACLs and additional independent approval for genuinely sensitive application access.
5. **Never assume a dynamic group is a security approval process.** It evaluates attributes; it does not validate their business truth [R5].

**Evidence:** `L02-group-design.md`, `L02-assigned-members.png`, `L02-dynamic-rule.png`, `L02-processing-test.md`, `L02-M365-governance.md`.

---

## 7. Lab 03: Custom security attribute governance

**Skill:** Manage custom security attributes.  
**Problem:** Acquisition integration requires project eligibility labels and regulated segment categories that ordinary profile users or help desk administrators must not casually edit.  
**Goal:** Separate *attribute definition* from *value assignment*, enforce scoped access, test read/write boundaries and preserve audit traceability [R6–R8].

### 7.1 Model the attribute set and avoid misuse

**Pilot model:** A custom security attribute set `NMHFSAccess`, with string attribute `DataBoundary` and allowed predefined values `Health`, `Finance`, `General`. Do **not** use real medical, financial or personal data as values. These are training classification labels.

**Do not conflate** custom security attributes with ordinary extension attributes, dynamic group membership conditions or SAML/ID token claims. They have different supported uses [R7].

### 7.2 Delegate definition and assignment

1. A **Privileged Role Administrator** opens **Entra ID > Roles & admins**, examines **Attribute Definition Administrator** and **Attribute Assignment Administrator**.
2. Assign Eleanor the appropriate **Attribute Definition Administrator**; assign Marta the **Attribute Assignment Administrator**, preferably scoped to the `NMHFSAccess` set when the set exists and the portal supports that assignment.
3. Because the set does not yet exist, a privileged administrator may need to bootstrap Eleanor at the applicable scope and then reduce the role to attribute-set scope after creating the set, following [R8].
4. Open **Entra ID > Users > Eleanor/Marta > Assigned roles** and verify the expected grants. Avoid assigning these roles to every Global Administrator.
5. Record owner, scope, business reason and role expiration review date.

### 7.3 Define a custom security attribute set

1. Sign in as authorized **Attribute Definition Administrator**.
2. Navigate to **Entra ID > Custom security attributes**.
3. Select **Add attribute set**.
4. Enter Name `NMHFSAccess` (no spaces), Description `Fictional NMHFS classification and access pilot`.
5. Choose a suitable **Maximum number of attributes** (e.g., 3 for growth margin), and select **Add**.
6. Open the created `NMHFSAccess` set and select **Add attribute**.
7. Enter Name `DataBoundary`, Description `Approved fictional data-access boundary`.
8. Choose **String** data type, **single-valued** configuration and **predefined values** if offered; create allowed values `Health`, `Finance`, `General`.
9. Verify whether the attribute should be searchable/indexed if the portal offers that option; do not enable it without a defined need.
10. Review the attributes and select **Add/Create**. Capture the final definition.
11. Document that attribute set/attribute identifier naming has immutability constraints, so design them before deployment [R6].

### 7.4 Assign and update classifications

1. As **Attribute Assignment Administrator**, open **Entra ID > Users > All users > Hugo Laurent**.
2. In the user's management menu, open **Custom security attributes**.
3. Select **Add assignment**.
4. Select Attribute set `NMHFSAccess`, Attribute name `DataBoundary`, Assigned value `Finance` (fictional label for pilot only).
5. Select **Save**, reopen and verify the stored value.
6. Repeat for **Ananya**, assigning `Health`.
7. For a mover test, obtain an approved change record then change **Hugo** from `Finance` to `General`; save and verify.
8. Inspect any supported user filter for custom security attributes and test that the expected pilot users appear [R7].
9. After recording evidence, remove Hugo's test attribute assignment using the relevant **Remove assignment** action; verify the attribute is absent.

### 7.5 Least-privilege negative tests and lifecycle

1. Sign in as an ordinary User Administrator lacking custom-attribute rights.
2. Inspect the same test user's **Custom security attributes**. Document actual access denied or hidden content; do not assume ordinary User Administrator can read/write it.
3. Confirm Eleanor can manage definitions but is **not necessarily** authorized to assign user values without the assignment role.
4. Confirm Marta can assign existing values but must not be able to redefine the controlled vocabulary unless she also holds a definition role.
5. Review the relevant **Entra audit logs** for definition and assignment changes, using supported audit views [R8].
6. If the attribute experiment is retired, remove test assignments and **deactivate** the attribute definition where supported. Do not assume sets/definitions can be renamed or deleted casually [R6].

**Architect insight:** The attribute is **metadata**, not an automatically enforced authorization rule. For attribute-based access control to affect resources, design and test the separate target service's supported policy.

**Evidence:** `L03-definition.png`, `L03-value-assignments.png`, `L03-role-boundaries.md`, `L03-audit-review.md`.

---

## 8. Lab 04: Bulk onboarding with portal and PowerShell

**Skill:** Automate bulk operations by using the Microsoft Entra admin center and PowerShell.  
**Problem:** An acquisition created a burst of joiners; the operator must correct partial CSV failures without duplicate creation, preserve credentials, and prove every attempted mutation.  
**Goal:** Implement portal-driven bulk operations and a guarded Microsoft Graph workflow with preview, uniqueness checks, validation, and redacted reporting [R9, R15, R16].

### 8.1 Portal: user bulk-create operation

1. As **User Administrator**, navigate to **Entra ID > Users > Bulk create**.
2. Select **Download CSV template** for the **current portal**. Do not hand-author outdated headers.
3. Open the template in a secure editor or Excel, preserve **every exact required header** and any version row that the downloaded template includes. The documented required fields include **Name**, **User name**, and **Initial password** [R9].
4. Remove only the example row **if the current template's instructions say to**, then construct two fictitious new users, for example `bulk01@YOURTENANT.onmicrosoft.com` and `bulk02@YOURTENANT.onmicrosoft.com`.
5. Generate strong, unique initial passwords in a secure password manager and place them into this temporary local CSV. **Do not commit or share the CSV.**
6. Validate permissions, names, UPN uniqueness, password policy and text encoding before upload.
7. In **Bulk create**, choose the CSV file and follow **Upload/Submit** prompts.
8. If front-end validation reports a malformed file, correct the file locally and repeat upload without submitting an invalid batch.
9. Submit once. Open the **bulk job notification/status**, inspect the success/error report and verify each user's actual directory state.
10. Delete the temporary password-bearing CSV securely according to your lab device handling policy after individual credentials are handed off via a safe channel.
11. Note that the portal bulk-create flow produces member users and **does not automatically send user invitations** [R9].

### 8.2 Portal: bulk add members to an existing group

1. Open **Entra ID > Groups > All groups > GRP-NMHFS-Claims-Approved > Members**.
2. Select **Bulk operations > Import members**, then **Download** the *current group-member* CSV template.
3. Preserve the full header (current documented wording is `Member object ID or user principal name [memberObjectIdOrUpn] Required`).
4. Add **only approved test UPNs**, one per row, and remove example rows as instructed [R15].
5. Upload the file and select **Submit** after validation succeeds.
6. Open the job status. If the job partly fails, download the per-row results, determine whether reasons include duplicates or invalid IDs, and reconcile the valid rows.
7. Reopen **Members** and independently confirm the intended final membership. Do not rerun the whole batch blindly.
8. Export a redacted membership report for evidence. Remove any temporary memberships when tests are complete.

### 8.3 Microsoft Graph PowerShell: safe, idempotent bulk user update

**Design:** The following script **updates the Department of existing test users only**, and never creates accounts. It is **preview-only by default** and requires an explicit `-Apply` flag for changes. It rejects duplicate/blank UPNs and refuses targets that do not match the enforced `bulk` test prefix. The least-privileged role and consent scopes still apply.

1. On a trusted management workstation, open **PowerShell** and inspect the installed module with `Get-Module Microsoft.Graph* -ListAvailable`.
2. If absent, install the Microsoft Graph PowerShell SDK following the official installation instructions, for example `Install-Module Microsoft.Graph -Scope CurrentUser` (after your organization's execution-policy review).
3. Create a local UTF-8 file **`approved-movers.csv`** containing only the following **illustrative synthetic** rows, replacing the tenant suffix with your own test domain:

   ```csv
   UserPrincipalName,Department
   bulk01@YOURTENANT.onmicrosoft.com,Claims Analytics
   bulk02@YOURTENANT.onmicrosoft.com,Clinical Operations
   ```

4. Save the script below as **`Set-NMHFSUsersDepartment.ps1`** in a controlled local folder. Do not publish the CSV if it contains any real identities.

   ```powershell
   [CmdletBinding()]
   param(
       [Parameter(Mandatory=$true)][string]$CsvPath,
       [switch]$Apply
   )
   $ErrorActionPreference = 'Stop'
   Import-Module Microsoft.Graph.Users
   Connect-MgGraph -Scopes 'User.ReadWrite.All'
   $rows = @(Import-Csv -LiteralPath $CsvPath)
   if ($rows.Count -eq 0) { throw 'No records supplied.' }
   $seen = @{}
   $results = @()

   foreach ($r in $rows) {
       $upn = [string]$r.UserPrincipalName
       $dept = [string]$r.Department
       if ([string]::IsNullOrWhiteSpace($upn) -or
           [string]::IsNullOrWhiteSpace($dept)) {
           throw 'Each row needs UserPrincipalName and Department.'
       }
       $upn = $upn.Trim(); $dept = $dept.Trim()
       if ($seen.ContainsKey($upn.ToLowerInvariant())) {
           throw "Duplicate UPN in CSV: $upn"
       }
       $seen[$upn.ToLowerInvariant()] = $true
       if ($upn -notmatch '^bulk[0-9]{2}@') {
           throw "Outside approved bulk-test naming pattern: $upn"
       }
   }

   foreach ($r in $rows) {
       $upn = ([string]$r.UserPrincipalName).Trim()
       $dept = ([string]$r.Department).Trim()
       try {
           $u = Get-MgUser -UserId $upn -Property Id,Department,UserPrincipalName
           $operation = if ($u.Department -eq $dept) { 'AlreadyCompliant' }
                        elseif ($Apply) { 'Updated' } else { 'Preview' }
           if ($operation -eq 'Updated') {
               Update-MgUser -UserId $u.Id -Department $dept
           }
           $results += [pscustomobject]@{
               UPN=$upn; OldDepartment=$u.Department;
               NewDepartment=$dept; Result=$operation
           }
       } catch {
           $results += [pscustomobject]@{
               UPN=$upn; OldDepartment=''; NewDepartment=$dept;
               Result=('Error: ' + $_.Exception.Message)
           }
       }
   }
   $results | Format-Table -AutoSize
   if ($results.Result -match '^Error:') {
       throw 'One or more rows failed; reconcile before any restart.'
   }
   ```

5. Open the file and recheck the tenant suffix, users and Department values before execution.
6. Run preview mode:

   ```powershell
   ./Set-NMHFSUsersDepartment.ps1 -CsvPath './approved-movers.csv'
   ```

7. Record the planned changes. Confirm **no property** changed in the Entra portal while preview was run.
8. With approval, run the actual update:

   ```powershell
   ./Set-NMHFSUsersDepartment.ps1 -CsvPath './approved-movers.csv' -Apply
   ```

9. Reload both test user profiles and confirm Department values match the approved CSV.
10. Run the same command again if authorized; expect **`AlreadyCompliant`**, demonstrating an idempotent *desired-state update*.
11. Correlate with **Entra audit logs**, recording operation identity, timestamp, target and reviewer.
12. Roll back by using a second separately reviewed CSV containing the **captured original Department values**, then rerunning preview and (if approved) `-Apply`.

> **PowerShell safety:** This example intentionally does not create users, alter role assignments, or assign licenses. It processes a controlled set of already-created test objects. For production, also add an explicit tenant-ID allowlist, immutable object-ID mapping, signed change manifest, securely archived before-state and formal execution logs.

### 8.4 Bulk operation error runbook

| Failure | Investigation | Safe correction |
|---|---|---|
| User CSV rejected | Compare headers/version row with freshly downloaded template | Rebuild using current portal template |
| Password policy rejection | Check required initial-password settings | Regenerate each rejected test password safely |
| Duplicate UPN | Search exact user, inspect creation state | Reconcile existing object, do not recreate |
| Group import partly failed | Download per-row result and inspect Member ID/UPN | Retry **failed rows only** after correction |
| Graph access denied | Check delegated scopes, admin consent and signed-in RBAC | Grant only narrowly approved rights; do not switch silently to GA |
| Large portal job times out | Review limitations, filtered batches, approved Graph option | Break into smaller change sets with reconciliation [R16] |

**Evidence:** `L04-bulk-preflight.md`, `L04-portal-status.png`, `L04-members-import.png`, `L04-graph-preview.txt`, `L04-after-state.md`, `L04-failure-reconciliation.md`.

---

## 9. Lab 05: Device join and registration

**Skill:** Manage device join and device registration in Microsoft Entra ID.  
**Problem:** Operations have classified a personally registered Windows endpoint as equivalent to a corporate joined and compliant device.  
**Goal:** Configure and demonstrate **two distinct** device identity states, inventory and decommissioning, while distinguishing Microsoft Entra identity from MDM compliance [R10, R11, R17].

### 9.1 Architect decision comparison

| Attribute | Microsoft Entra joined | Microsoft Entra registered |
|---|---|---|
| Primary scenario | Corporate/work-owned Windows device | BYOD/personal device |
| Windows sign-in | Organizational account | Personal/local Windows sign-in retained |
| How enrolled | Work/school setup or explicit join | Add work account or app registration |
| Device management | May be managed by Intune separately | May be enrolled in MDM separately |
| Trust conclusion | Directory-joined identity | Registered device identity only |

### 9.2 Prepare and secure test boundaries

1. Provision **two distinct disposable Windows VMs**; use Windows 11 Pro/Enterprise for the **joined** VM. Do **not** join a production laptop.
2. In **Entra ID > Devices > Overview > Device settings** (or **All devices > Device settings**), inspect join and registration permissions.
3. For a dedicated tenant, restrict **Users may join devices to Microsoft Entra ID** to an approved test user/group if supported, and document original settings.
4. Check **Users may register their devices with Microsoft Entra ID** and the impact of MDM enrollment if Intune is configured.
5. Record any Intune auto-enrollment and enrollment-restriction policies that could affect the test. A join event and Intune enrollment are **not** automatically interchangeable [R10].
6. Ensure each VM has separate access and a working local restore/rebuild path.

### 9.3 Join an organization-owned Windows VM

1. Start the corporate test VM at Windows 11 **out-of-box experience (OOBE)**.
2. Connect to the Internet and follow the setup prompts.
3. When prompted **How would you like to set up this device?**, select **Set up for work or school** [R17].
4. Sign in using the approved Entra workforce **test account**.
5. Complete organizational enrollment/prompts, including any legitimate MDM terms shown by the tenant.
6. At the Windows desktop open **Settings > Accounts > Access work or school**.
7. Verify the account indicates connection to the organization's **Microsoft Entra ID**.
8. Open a Command Prompt and run:

   ```powershell
   dsregcmd /status
   ```

9. Inspect `AzureAdJoined` and `WorkplaceJoined` fields in the output and capture relevant **redacted** sections. For a normal Entra-joined corporate VM, `AzureAdJoined : YES` is the key marker [R18].
10. Browse to **Entra ID > Devices > All devices**, search for the test device by name or device ID, and verify its join type.
11. Inspect if **MDM** and **Compliant** state is actually populated. **Do not claim compliance** if Intune has not evaluated it.

### 9.4 Register a personal/BYOD Windows VM

1. Start the **second** disposable Windows VM and sign into Windows using its own local/personal account.
2. Open **Settings > Accounts > Access work or school > Connect**.
3. Enter an authorized NMHFS test work account and follow the prompts to **add/register a work account**. Avoid the explicit **Join this device to Microsoft Entra ID** option; that is the *other* lab path.
4. Read organization device-management prompts carefully and do not accept MDM enrollment unless the lab deliberately includes that process.
5. Finish the connection and reopen **Access work or school**; confirm the work account is added.
6. Run `dsregcmd /status` and inspect join/registration properties. With typical registered-only state, `AzureAdJoined` is not `YES`; review the `WorkplaceJoined` indication and confirm the portal's **Registered** join type [R10, R18].
7. In **Entra ID > Devices > All devices**, find the second VM and verify **Microsoft Entra registered** rather than Microsoft Entra joined.
8. Record whether the device is Intune-managed or merely directory-registered; these states require independent evidence.

### 9.5 Negative test, asset disposition and troubleshooting

1. Compare the two Entra device records and their local `dsregcmd` outputs side by side.
2. Describe a **hypothetical precise Conditional Access scenario** that requires compliant devices. Do **not** actually create a potentially locking Conditional Access policy in this lab.
3. Explain why a registered-only device with no Intune-compliance evidence must not be treated as compliant merely because its object exists.
4. Use a separate non-allowed test user to attempt join to a **third disposable instance** if you set selective join permissions; preserve the expected policy rejection.
5. For each test device, document owner, join state, enrollment state, last observed activity and decommission decision.
6. When finished, use **Access work or school > Disconnect** or the supported reset/decommission process as applicable. If you need to remove a device object from Entra, first verify dependencies and avoid invalidating active corporate endpoints [R11].
7. If join fails, compare edition support, connectivity, supported sign-in method, tenant join policy and user/device quota before resetting anything.
8. For a hybrid-joined endpoint, **do not** reuse this cloud-join procedure; hybrid join has separate AD DS synchronization and network requirements.

**Evidence:** `L05-device-state-matrix.md`, `L05-joined-dsregcmd.txt`, `L05-registered-dsregcmd.txt`, `L05-device-inventory.png`, `L05-negative-test.md`.

---

## 10. Lab 06: Licensing assignment, modification, and reporting

**Skill:** Assign, modify, and report on licenses.  
**Problem:** Finance sees assigned seats but cannot distinguish individual versus group entitlement; known users have missing usage location; license-service conflicts are not understood.  
**Goal:** Validate individual and group license assignment, service-plan modification, effective source, errors, inventory and governance [R12, R13, R19].

### 10.1 Preflight licensing and subscription reality

1. Sign in to **https://admin.microsoft.com** as **License Administrator** or an appropriately authorized administrator.
2. Open **Billing > Licenses** and record actual **subscription name**, exact number of purchased/available seats, and the services in the selected SKU.
3. If your test tenant lacks assignable licenses, **do not buy anything automatically**. Complete the read-only analysis and mark mutation testing blocked.
4. Open **Entra ID > Users > Ananya/Hugo > Properties** and verify explicit **Usage location** is set correctly for each test user (e.g., `IN` and `FR`). Usage location is relevant to service availability; group-assigned users without a location can follow tenant location fallback, which may be inappropriate for multinational organizations [R13].
5. Inspect existing direct/group licenses and avoid using a group that contains unrelated tenant users.
6. Choose one product SKU actually present and entitled in *your* tenant. Record its name and SKU ID; avoid treating `ENTERPRISEPACK` or any other example SKU as available without inventory verification.

### 10.2 Assign a license directly to a test user

1. In **Microsoft 365 admin center > Users > Active users**, open **Ananya Iyer**.
2. Select **Licenses and apps**, choose the authorized usage location and a product with a free seat [R12].
3. Review available service toggles, leaving only approved service plans enabled. Do not disable Exchange or Teams components for a real user without a dependency review.
4. Select **Save changes**.
5. Return to the user's license view and validate the product assignment.
6. Separately open **Billing > Licenses > [selected product]**, inspect the assigned-user list and ensure Ananya is present.
7. Capture a baseline report of individual/direct license status.

### 10.3 Assign a group-based license

1. As authorized **Groups Administrator**, create an **assigned Security group** `GRP-NMHFS-License-Pilot` via **Entra ID > Groups > All groups > New group**.
2. Select **Assigned** membership and add **Hugo** (and another explicitly approved disposable test user if seats permit). Add an owner and save.
3. As License Administrator open **Microsoft 365 admin center > Billing > Licenses**.
4. Select **Assign licenses** from the Licenses page or the specific product flow (the admin center offers both patterns); choose `GRP-NMHFS-License-Pilot` [R13].
5. Select the **actual licensed subscription** with sufficient seats and review **Turn apps and services on or off**.
6. Select **Assign licenses** and record the resulting status.
7. Inspect **Hugo > Licenses** and verify the product has been inherited from the group, not silently assigned by an unrelated existing direct grant.
8. Confirm an additional approved new member inherits the group license after processing, provided a seat is available.
9. Remove that disposable member and verify the group-based entitlement is eventually removed **unless another assignment source remains**.

### 10.4 Modify license assignments and service plans

1. In **Billing > Licenses**, open the intended product and select the relevant user or group assignment.
2. Inspect permitted **services/apps** of the SKU and the downstream impact before changing any toggle.
3. On a **test-only, nonproduction SKU**, vary one *nonessential supported service plan* using the applicable **Turn apps and services on or off** control and save.
4. Reopen the user/group license view and confirm whether the selected service reflects the change. If another assignment grants the same service, document the overlap rather than claiming the service was removed.
5. Restore the original enabled service selection after validation.
6. Add a **temporary direct assignment for Hugo** only if the controlled SKU and lab request permit, then review how inherited and direct sources are represented. Do not use this to create extra paid purchases.
7. Remove that direct assignment after capturing evidence. Verify the group-based license still exists if group membership remains.
8. For real user offboarding, do not remove mail/product licenses without assessing data retention, mailbox migration and service dependencies.

### 10.5 Report license inventory and source with Microsoft Graph PowerShell

1. On a secure management workstation, connect with **read scopes** appropriate to the reporting function:

   ```powershell
   Connect-MgGraph -Scopes 'Organization.Read.All','User.Read.All','Group.Read.All'
   Get-MgContext | Select-Object TenantId,Account,Scopes
   ```

2. List actual subscribed SKUs and counts:

   ```powershell
   Get-MgSubscribedSku |
       Select-Object SkuPartNumber,SkuId,ConsumedUnits,
           @{Name='EnabledUnits';Expression={$_.PrepaidUnits.Enabled}},
           @{Name='WarningUnits';Expression={$_.PrepaidUnits.Warning}}
   ```

3. Inspect an approved test user using their real UPN:

   ```powershell
   $upn='hugo@YOURTENANT.onmicrosoft.com'
   Get-MgUser -UserId $upn -Property UserPrincipalName,UsageLocation,AssignedLicenses,LicenseAssignmentStates |
       Format-List UserPrincipalName,UsageLocation,AssignedLicenses,LicenseAssignmentStates
   Get-MgUserLicenseDetail -UserId $upn |
       Select-Object SkuPartNumber,SkuId,ServicePlans
   ```

4. Review **`LicenseAssignmentStates`**. Interpret any group identifier as an inheritance source, and inspect assignment errors/state carefully. A direct license may be represented differently from an inherited assignment [R19].
5. Inspect the pilot group's actual license assignments:

   ```powershell
   $group=Get-MgGroup -Filter "displayName eq 'GRP-NMHFS-License-Pilot'" -Property Id,DisplayName,AssignedLicenses
   $group | Select-Object Id,DisplayName,AssignedLicenses
   ```

6. Export only a redacted test-user report if required; do not upload tenant-wide raw licensing exports into a public repository.
7. Compare consumed seats, licensed users, source of grant, missing usage locations and any group-license errors.
8. Record discrepancies in the **license reconciliation** table. Use current official Graph license tutorials for more exhaustive reporting or changes [R19].

### 10.6 Licensing reconciliation table

| User | Usage location | SKU | Direct? | Group source? | Error? | Remediation |
|---|---|---|---|---|---|---|
| Ananya | IN | Actual tenant SKU | Expected Yes | Expected No | Inspect | Verify direct assignment |
| Hugo | FR | Actual tenant SKU | Optional temporary | Pilot group intended | Inspect | Retain justified group source |
| Oliver | UK (if explicitly assigned) | No active test SKU expected during final offboarding | No | No | Inspect | Ensure retention process before entitlement removal |
| Bulk user | Set before licensing | As approved | No by default | Optional | Inspect | Correct location/seat availability |

**These are design expectations, not fabricated results. Fill observed data directly from your tenant.**

### 10.7 Licensing exceptions and cleanup

- **No available seats:** Adjust change approval, purchase through authorized billing process or use an alternative already entitled SKU. Do not fabricate a license.
- **Missing/incorrect usage location:** Correct the user's approved location first, then reprocess or review assignment failures [R13].
- **Conflicting service plans:** Inspect supported combinations and all assignment sources; don't blindly disable entire products.
- **Group-based licensing:** Nested group members are not automatically licensed as second-level members [R13].
- **Rollback:** Remove pilot group license, remove temporary direct assignments, restore selected service-plan state, and confirm no remaining licensed production user was touched.

**Evidence:** `L06-subscription-inventory.md`, `L06-direct-assignment.png`, `L06-group-license.png`, `L06-inheritance.md`, `L06-license-report-redacted.csv`, `L06-reconciliation.md`.

---

## 11. Capstone: Acquisition-day identity failure

### 11.1 Scenario injection

*Entire incident is fictional.* During the NMHFS acquisition onboarding exercise, a CSV partially succeeds, a rerun threatens duplicate accounts, Hugo retains an old Claims license after transfer, a custom attribute is edited by the wrong administrator, and an employee's home PC appears in the Entra directory even though it is not corporate joined or Intune compliant.

### 11.2 Architect execution runbook

1. **Stabilize:** Stop unapproved bulk and license mutations; preserve current directory state.
2. **Classify:** Identify affected identities, groups, attribute set, devices and actual SKU entitlements.
3. **Trace lifecycle:** Reconcile HR approvals to user properties, account state and source of authority.
4. **Trace group access:** Compare assigned-group approvals with dynamic group rule and underlying Department write ownership.
5. **Protect attributes:** Check Attribute Definition versus Attribute Assignment role scope and audit history; correct unauthorized grants.
6. **Reconcile bulk:** Download per-row portal results, resolve duplicates and errors, run the PowerShell change in **preview** before any approved execution.
7. **Validate devices:** Distinguish Entra registered, Entra joined and Intune compliance using portal identity plus local `dsregcmd` evidence.
8. **Reconcile licensing:** Validate usage locations, license seats, direct versus group grants, service plans and failures; preserve service dependencies.
9. **Retest boundaries:** Use positive and negative tests and compare before/after snapshots.
10. **Report:** Write a root-cause matrix, corrective action ownership, residual-risk acceptance and governance backlog for management.

### 11.3 Mermaid process flow

```mermaid
flowchart TD
    A[Acquisition onboarding exception] --> B[Freeze unsafe bulk mutations]
    B --> C[Reconcile HR and directory identities]
    C --> D[Validate group membership and custom attributes]
    D --> E[Compare device state and MDM compliance evidence]
    E --> F[Reconcile SKU inventory and license sources]
    F --> G{Data and access consistent?}
    G -- No --> H[Approved targeted remediation]
    H --> I[Positive and negative retests]
    I --> G
    G -- Yes --> J[Evidence and executive report]
```

### 11.4 Capstone deliverables

- Executive incident synopsis, user-level impact, owner and remediation summary
- Joiner/mover/leaver reconciliation ledger
- Assigned/dynamic group exposure analysis
- Custom security attribute access and audit review
- Bulk job error-to-row reconciliation and script preview/actual comparison
- Registered-versus-joined device identity matrix
- Seat utilization, direct/group distribution and license exception summary
- 30/60/90-day proposed operating-model improvements

---

## 12. Evidence register and acceptance criteria

| Evidence ID | Lab artifact | Acceptance check |
|---|---|---|
| E-01 | User joiner record | New user has correct approved identity, location and no unrequested privilege |
| E-02 | Mover record | Department reflects HR change; related access reevaluated |
| E-03 | Leaver recovery | Account disabled, test-only deletion/restore observed, safe final state retained |
| E-04 | Assigned group | Ownership and approved membership validated |
| E-05 | Dynamic group | Rule tested with authorized profile mutation and eventual membership changes |
| E-06 | Microsoft 365 group | Ownership, membership and purpose validated |
| E-07 | Attribute definition | Set, vocabulary, roles and immutable naming documented |
| E-08 | Protected attribute value | Scoped assignment and negative test recorded |
| E-09 | Portal bulk operation | CSV validity, job outcome, per-row exceptions reconciled |
| E-10 | PowerShell automation | Preview, apply, rerun and rollback tested with synthetic accounts |
| E-11 | Joined device | Windows and Entra portal agree on joined state |
| E-12 | Registered device | BYOD state differs from joined and compliance assumptions are avoided |
| E-13 | License direct and group | Effective assignment source recorded |
| E-14 | License reporting | Real SKU, usage location, error state and seat counts reconciled |
| E-15 | Capstone case study | Root cause, controls, evidence and executive narrative aligned |

### Evidence template

```markdown
## Evidence E-__
- Lab / task:
- Change record:
- Tenant alias (do not publish tenant ID):
- Acting identity / assigned role:
- Target user/group/device/SKU:
- Precondition:
- Portal path or command:
- Expected result:
- Observed result: [TO BE COMPLETED BY LAB OPERATOR]
- Sanitized screenshot / log filename:
- Negative test and observed boundary:
- Error / troubleshooting notes:
- Business impact / security consequence:
- Rollback result:
- Reviewer and approval date:
```

### Exit criteria

- [ ] All six technical action areas executed, or individually marked **blocked** for licensing, role, device or tenant reasons.
- [ ] Joiner, mover, leaver approvals mapped to observed current-state identities.
- [ ] Assigned and dynamic groups demonstrate ownership and membership outcomes.
- [ ] Attribute definition and assignment duties are separately tested.
- [ ] Bulk CSV exceptions reconciled; PowerShell script preview, apply and idempotent rerun proven.
- [ ] Joined and registered device states independently verified; no fabricated compliance claims.
- [ ] License assignment source, capacity, usage location and errors reviewed.
- [ ] Tests use fabricated identities and redacted evidence only.
- [ ] Changes cleaned up or approved as the final target state.

## 13. Architect and evangelist talking points

### 13.1 Executive explanation (60–90 seconds)

> “The acquisition exposed an identity **operating model** risk. Employee records, group memberships, classification metadata, endpoint identities and licenses had drifted apart. We linked HR-approved lifecycle actions to Microsoft Entra user objects, separated manual from attribute-based group membership, protected sensitive metadata through special attribute roles, and made bulk updates previewable and repeatable. We then proved how registered devices differ from joined and managed ones, and reconciled individual versus group-sourced software licenses. The value is not only less manual administration: it is traceable access, fewer identity mistakes, better service continuity and evidence a security auditor can reproduce.”

### 13.2 Interview discussion prompts and model answers

**Q1. What changes when Entra users are synchronized from on-premises AD?**  
**Model:** Attribute source of authority affects where updates must occur. Cloud edits to on-premises-owned attributes may not persist. Begin with object-origin analysis.

**Q2. Why don't dynamic groups eliminate access governance?**  
**Model:** They apply a configured rule to attributes. If an attacker or wrong operator can edit those attributes, inappropriate membership can result. Sensitive access needs independent approval and trustworthy attribute writes.

**Q3. Why can't a Global Administrator always manage custom security attributes?**  
**Model:** Microsoft Entra custom security attributes have dedicated definitions and assignment roles. Access must be separately delegated and audited [R6, R8].

**Q4. What is wrong with importing the same user CSV again after a partial failure?**  
**Model:** Already-created UPNs may collide and the outcomes become difficult to reconcile. Review per-row status, compare with existing objects and retry only confirmed missing/failed work.

**Q5. Is a registered Windows device managed and compliant?**  
**Model:** No. Registration establishes a device identity. Intune enrollment and compliance evaluations are separate states. Joined is also a distinct directory join model.

**Q6. How do you prove whether a user's Microsoft 365 license is direct or inherited?**  
**Model:** Compare license assignment details/source through the relevant admin center and Microsoft Graph user license assignment states, while handling overlapping assignment paths.

**Q7. What are the most important failure modes when licensing a multinational group?**  
**Model:** Missing or incorrect usage locations, insufficient seats, incompatible service plans, group-processing delay, and unexpected direct license assignments. Measure each independently.

### 13.3 Reusable portfolio narrative

> **Project (fictional hands-on simulation):** Architected a multi-region Microsoft Entra identity lifecycle solution covering joiner/mover/leaver operations, assigned and dynamic groups, protected custom security attributes, audited portal CSV jobs, privilege-aware Microsoft Graph automation, corporate versus BYOD device registration, and direct/group Microsoft 365 licensing reconciliation. Designed controls for negative testing, audit evidence and change rollback, then translated operational outcomes into business and security messages.

**Portfolio ethics:** This case study describes designed exercises and expected results until you perform and document them. It does not represent an actual delivered customer deployment.

---

## 14. Cleanup and operational handover

1. Export a final redacted inventory of test users, groups, devices, attribute definitions and licenses.
2. Remove temporary bulk-test group memberships and reverse approved test Department changes.
3. Remove test custom security attribute assignments; deactivate unused controlled definitions as supported. Preserve audit evidence.
4. Unassign pilot direct and group product licenses, checking all active sources so unrelated entitlements are not removed.
5. Remove/disconnect registered BYOD and joined disposable VMs through their correct deployment and recovery workflows.
6. Restore first-party test profile state and keep intentional leaver test accounts disabled.
7. Delete disposable groups after checking that no app, license or other service still depends on them.
8. Remove test administrative role assignments (including attribute roles) only when no longer needed and through the authorized privileged change process.
9. Securely dispose of initial-password CSV and unredacted job exports.
10. Record remaining exceptions, responsible owners, present license consumption and next review date.
11. Publish only the sanitized README, diagrams, decisions and evidence summary in your GitHub portfolio.

### Recommended repo structure

```text
sc300-entra-identities-architect-labs/
├── README.md
├── evidence/
│   ├── README.md
│   └── .gitkeep
├── decisions/
│   ├── user-group-governance.md
│   ├── custom-attributes-rbac.md
│   ├── device-identity-options.md
│   └── licensing-approval.md
├── runbooks/
│   ├── bulk-change-checklist.md
│   └── rollback-checklist.md
└── .gitignore
```

Example `.gitignore` additions: `*password*`, `*secret*`, `*token*`, `approved-movers.csv`, `*raw-export*.csv`. **Do not assume `.gitignore` makes a previously committed secret disappear from Git history.**

---

## 15. Official Microsoft references

| ID | Official reference | Purpose |
|---|---|---|
| R1 | [SC-300 study guide, October 28, 2026 skills](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300) | Exact exam objective alignment |
| R2 | [Create, invite and delete users](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users) | Workforce user operations |
| R3 | [Manage user profile information](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-user-profile-info) | Profile and job information edits |
| R4 | [Restore deleted users](https://learn.microsoft.com/en-us/entra/fundamentals/users-restore) | Recovery and retention window |
| R5 | [Dynamic membership rule management](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership) | Dynamic rule security and limitations |
| R6 | [Custom security attribute definitions](https://learn.microsoft.com/en-us/entra/fundamentals/custom-security-attributes-add) | Attribute sets and definitions |
| R7 | [Assign custom security attributes to users](https://learn.microsoft.com/en-us/entra/identity/users/users-custom-security-attributes) | Assign, update and remove values |
| R8 | [Manage custom security attribute access](https://learn.microsoft.com/en-us/entra/fundamentals/custom-security-attributes-manage) | Specialized roles, scopes and audits |
| R9 | [Bulk create Entra users](https://learn.microsoft.com/en-us/entra/identity/users/users-bulk-add) | CSV portal user onboarding |
| R10 | [Entra registered devices](https://learn.microsoft.com/en-us/entra/identity/devices/concept-device-registration) | BYOD, registered vs managed |
| R11 | [Manage device identities in the admin center](https://learn.microsoft.com/en-us/entra/identity/devices/manage-device-identities) | Device inventory and lifecycle |
| R12 | [Assign or unassign Microsoft 365 user licenses](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/assign-licenses-to-users?view=o365-worldwide) | Direct product license changes |
| R13 | [Assign licenses to groups in Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-group-licenses?view=o365-worldwide) | Group licensing and limits |
| R14 | [Create or update a dynamic membership group](https://learn.microsoft.com/en-us/entra/identity/users/groups-create-rule) | Portal rule editing |
| R15 | [Bulk import group members](https://learn.microsoft.com/en-us/entra/identity/users/groups-bulk-import-members) | Group upload template and status |
| R16 | [Bulk operation service limitations](https://learn.microsoft.com/en-us/entra/fundamentals/bulk-operations-service-limitations) | Troubleshooting and scale limits |
| R17 | [Join Windows 11 to Entra during OOBE](https://learn.microsoft.com/en-us/entra/identity/devices/device-join-out-of-box) | Corporate join walkthrough |
| R18 | [Device identity FAQ](https://learn.microsoft.com/en-us/entra/identity/devices/faq) | `dsregcmd /status` checks |
| R19 | [Microsoft Graph group-based licensing examples](https://learn.microsoft.com/en-us/entra/identity/users/licensing-powershell-graph-examples) | License assignment reporting and source |
| R20 | [PowerShell assignment of individual users' licenses](https://learn.microsoft.com/en-us/microsoft-365/enterprise/assign-licenses-to-user-accounts-with-microsoft-365-powershell?view=o365-worldwide) | Set license with Graph after usage location |
| R21 | [Microsoft Graph licensing overview](https://learn.microsoft.com/en-us/entra/fundamentals/licensing) | Available commercial feature tiers |
| R22 | [Microsoft Entra groups overview](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups) | Group creation, membership and owners |

**Operator note:** Record access date and any portal changes for each reference. Preview bulk-operation UI is not a required dependency for the core labs. Screenshots and observed outcomes must be captured from your environment.

---

**End of module | SC-300, Domain 1, Create/configure/manage Entra identities | NMHFS fictional enterprise**

*This material is a hands-on learning simulation, not an official Microsoft course, published exam question set, or legal/compliance certification.*
