# SC-300 | Implement and Manage User Identities
## Enterprise External Identity and Cross-Tenant Trust Engineering: Architect and Security Evangelist Lab Portfolio

> **Exam alignment:** Microsoft SC-300, *Skills measured as of October 28, 2026* | Domain: **Implement and manage user identities (20–25%)** | Subdomain: **Implement and manage identities for external users and tenants**  
> **Scope:** Six in-depth, connected hands-on labs covering **every action stated in the brief**. Earlier modules on tenant foundations and internal identities, and later SC-300 subdomains, are outside this module.  
> **Audience:** Identity administrators, aspiring Microsoft Security Architects, SC-100 candidates, technical consultants, and security evangelists.  
> **Execution style:** Microsoft Entra admin center first, with selected Microsoft Graph/PowerShell, controlled positive and negative tests, audit evidence, design decisions, and rollback.  
> **Version note:** Interfaces, feature licensing and supported partner configurations change. Verify against current official Microsoft Learn before any production use.

[![Microsoft Entra](https://img.shields.io/badge/Microsoft-Entra%20ID-0078D4)](https://learn.microsoft.com/en-us/entra/) [![SC--300](https://img.shields.io/badge/Exam-SC--300-5B3C88)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300) ![Scenario](https://img.shields.io/badge/Scenario-Fictional-2E8B57)

---

## Table of Contents

1. [Mission and exam objective mapping](#1-mission-and-exam-objective-mapping)
2. [Fictional enterprise scenario](#2-fictional-enterprise-scenario)
3. [Architecture, threats, and design decisions](#3-architecture-threats-and-design-decisions)
4. [Environment prerequisites and operating rules](#4-environment-prerequisites-and-operating-rules)
5. [Lab 01: External collaboration policy hardening](#5-lab-01-external-collaboration-policy-hardening)
6. [Lab 02: Individual and bulk B2B invitations](#6-lab-02-individual-and-bulk-b2b-invitations)
7. [Lab 03: External user account lifecycle](#7-lab-03-external-user-account-lifecycle)
8. [Lab 04: Cross-tenant access and trust policy](#8-lab-04-cross-tenant-access-and-trust-policy)
9. [Lab 05: Cross-tenant synchronization lifecycle](#9-lab-05-cross-tenant-synchronization-lifecycle)
10. [Lab 06: SAML and WS-Fed external identity provider federation](#10-lab-06-saml-and-ws-fed-external-identity-provider-federation)
11. [Capstone: Partner compromise and provisioning drift](#11-capstone-partner-compromise-and-provisioning-drift)
12. [Evidence register and acceptance criteria](#12-evidence-register-and-acceptance-criteria)
13. [Architect and evangelist talking points](#13-architect-and-evangelist-talking-points)
14. [Cleanup and operational handover](#14-cleanup-and-operational-handover)
15. [Official Microsoft references](#15-official-microsoft-references)

---

## 1. Mission and exam objective mapping

**Mission:** Build a controlled external-collaboration operating model across a regulated parent company, its subsidiary tenant, and a third-party partner with an independent federation service. The SC-300 October 28, 2026 skills guide includes the six actions below [R1].

| Measured action | Applied lab | Verifiable outcome |
|---|---|---|
| Manage external collaboration settings | 01 | Guest visibility, inviter governance and domain policy tested |
| Invite external users individually or in bulk | 02 | One-off invitation plus CSV batch with per-row outcomes |
| Manage external user accounts in Microsoft Entra ID | 03 | Guest status, redemption reset, lifecycle and account removal |
| Implement cross-tenant access settings | 04 | Partner-specific inbound/outbound B2B settings and trust decision |
| Implement and manage cross-tenant synchronization | 05 | Scoped source-to-target provisioning, monitoring, update and deprovision test |
| Configure external identity providers, including SAML and WS-Fed | 06 | Partner-owned IdP, claims/metadata/certificate testing and federation validation |

**Architect-level lens:** Business partner segmentation, tenant directionality, trust boundaries, guest lifecycle, identity-provider protocol correctness, entitlement scope, audit and rescue paths.  
**Evangelist-level lens:** Translate identity relationship and sign-in flows into trust and risk explanations that executives and customers can understand, without confusing successful authentication with resource authorization.

> **Boundary:** This module concerns *workforce-tenant B2B collaboration*. Microsoft Entra External ID **external tenants for consumer/customer apps** have distinct setup paths. Never apply the wrong tenant type's instructions [R2].

## 2. Fictional enterprise scenario

### 2.1 Organization: Northstar Meridian Health & Financial Services (NMHFS)

*Every organization, domain, user, process, incident, count, and business requirement in this scenario is fictional.*

NMHFS is headquartered in Bengaluru with Paris and London operations. It holds health-claims and insurance analytics records. It has acquired a separate EU analytics company and works with an independent specialist partner whose users authenticate through either Entra ID or a legacy Active Directory Federation Services (AD FS) deployment.

| Entity | Fictional details |
|---|---|
| Parent organization | Northstar Meridian Health & Financial Services (NMHFS) |
| Parent workforce tenant | `NMHFS-CORE` (real ID must be entered by lab operator) |
| Subsidiary | Meridian Analytics Europe (MAE) |
| Subsidiary workforce tenant | `MAE-EU` (separate physical test tenant required) |
| External federated partner | Alpine Clinical Research Services (ACRS) |
| Partner technology | Windows Server AD FS or another *supported*, fully controlled SAML 2.0/WS-Fed identity provider |
| Shared pilot resources | Fictional Claims Partner Portal and isolated SharePoint test site |
| Initial tenant suffixes | Actual `*.onmicrosoft.com` suffixes, **never invented verified domains** |
| Example partner domain | `alpine-research.example` (**illustrative only**; cannot verify in DNS) |
| Change governance | Partner request > Business approval > Identity review > Technical controls > Revalidation > Scheduled removal |

### 2.2 Fictional people and responsibilities

| Persona | Lab alias | Role and legitimate need |
|---|---|---|
| Asha Rao | `asha` | NMHFS identity security architect and exception approver |
|---|---|---|
| Priya Nair | `priya` | NMHFS B2B operations administrator/Guest Inviter |
|---|---|---|
| Luc Moreau | `luc` | MAE source-tenant identity administrator |
|---|---|---|
| Eleanor Walsh | `eleanor` | NMHFS resource owner, external access reviewer |
|---|---|---|
| Dev Mehta | `dev` | Tenant synchronization operator and provisioning-log reviewer |
|---|---|---|
| Hugo Laurent | `hugo` | MAE employee whose identity will synchronize into NMHFS |
|---|---|---|
| Ananya Iyer | `ananya` | NMHFS internal employee validating cross-tenant outbound access |
|---|---|---|
| Sofia Bernard | `sofia` | ACRS B2B guest using an approved partner-controlled identity |
|---|---|---|
| Marc Weber | `marc` | ACRS federation infrastructure owner |
|---|---|---|
| Oliver Reed | `oliver` | Temporary external auditor, planned offboarding |

**Do not email any invented addresses.** To execute invitations, use real, consenting, *test-only* mailboxes in another tenant or on an owned partner test domain. A separate tenant cannot be simulated merely by creating another domain in the same tenant.

### 2.3 Incident narrative

NMHFS's auditor finds six connected defects:

1. **Invitation sprawl:** Everyone, including guests, may be able to invite new guests under overly permissive settings.
2. **Onboarding errors:** Partner onboarding has duplicate or nonredeemed invitations and a CSV batch with mixed outcomes.
3. **Orphaned guests:** External access remains after partner project closure; the resource owner cannot explain who still needs access.
4. **Misplaced trust:** A resource tenant blindly accepts MFA/device claims from a partner without assurance that the partner's controls meet the required standard.
5. **Provisioning drift:** The subsidiary's employee changes roles or leaves, but target-tenant B2B accounts and resource grants are not reconciled.
6. **Federation fragility:** The third-party IdP has an expired or mismatched signing certificate, incorrect issuer, or malformed identity claims.

**Objective:** Allow legitimate collaboration while independently proving *who is trusted, for which tenant, by which IdP, for which applications, for how long*.

## 3. Architecture, threats, and design decisions

### 3.1 Target logical architecture

```mermaid
flowchart TB
    GOV[Joint External Identity Governance Board] --> CORE[NMHFS-CORE Resource Tenant]
    GOV --> MAE[MAE-EU Source Tenant]
    GOV --> ACRS[ACRS Partner IdP]
    MAE -->|Cross-tenant sync, scoped users| CORE
    MAE <-->|Cross-tenant B2B policy| CORE
    ACRS -->|SAML or WS-Fed B2B federation| CORE
    CORE --> COLLAB[Guest Invitation and Redemption]
    CORE --> XTA[Inbound / Outbound Access and Trust]
    CORE --> APP[Claims-Pilot App and SharePoint Pilot]
    COLLAB --> APP
    XTA --> APP
    CORE --> AUDIT[Sign-in and Audit / Provisioning Evidence]
    MAE --> AUDIT
    ACRS --> AUDIT
```

### 3.2 Architect decision record

| Question | Selected design | Critical boundary |
|---|---|---|
| Should ordinary staff invite guests? | Dedicated Guest Inviter or carefully approved administrator group | Prevent guest-to-guest invitation without approved need [R3] |
| Can invitation-domain restrictions replace cross-tenant access policy? | No; use both for their separate purposes | Domain list controls invitations; cross-tenant policy controls Entra organization access [R3, R4] |
| Should NMHFS trust partner MFA? | Only following independent assurance and formal approval | Trust is configurable; it is **not** automatically safe [R5] |
| Which direction is synchronization? | MAE-EU **source** to NMHFS-CORE **target** | Cross-tenant sync is configured from source and accepted by target [R6] |
| Is cross-tenant sync appropriate for an unrelated supplier? | Usually prefer controlled B2B invitation/entitlement paths | Cross-organization sync introduces compliance and lifecycle responsibilities [R7] |
| What does external federation accomplish? | IdP authenticates home users; Entra evaluates access | SAML/WS-Fed claims and certificate correctness are necessary but not resource authorization [R8] |

### 3.3 Threat-to-control mapping

| Failure scenario | Technical control | Negative verification |
|---|---|---|
| A guest invites another unapproved organization | Restricted inviter role and external collaboration settings | Invite operation unavailable to unauthorized guest |
| Unknown partner domain attempts onboarding | Domain allow list where approved | Invitation to unapproved real test domain rejected |
| Foreign tenant blocked by policy | Organization-specific inbound policy | Unauthorized tenant sign-in prohibited |
| Bad partner MFA posture mistaken for NMHFS MFA | Deliberate claim trust setting and Conditional Access assessment | Untrusted claim not silently accepted |
| Source employee leaves | Scoped provisioning plus downstream resource offboard process | Target account no longer active/available consistent with configuration |
| SAML issuer, audience or signature invalid | Metadata/claims inspection and secure IdP certificate rollover | Bad sign-in fails; investigate log, do not bypass validation |

---

## 4. Environment prerequisites and operating rules

### 4.1 Minimum lab resources

- **Two separate, authorized nonproduction workforce tenants**: `NMHFS-CORE` (target/resource) and `MAE-EU` (source). Record their *real* Tenant IDs and initial domains privately.
- The right administrator roles, potentially including **Security Administrator** for cross-tenant access, **Hybrid Identity Administrator** for cross-tenant sync, **Cloud/Application Administrator** for provisioning scoping, **Privileged Role Administrator** for required consent, and **User Administrator/Guest Inviter** for invitations. Required roles vary by operation [R6, R9].
- Suitable **Entra ID P1/P2 licenses in both tenants** for the cross-tenant synchronization scenario; confirm requirements from [R6, R7].
- Two approved **external test mailboxes**, accessible by the test operator and consenting participants; no real customers or employees invited without authorization.
- A safe test app or site supporting B2B authorization, and optionally Microsoft 365 workloads if appropriately licensed.
- For **Lab 06 actual federation execution**: a working partner-controlled SAML or WS-Fed IdP, reachable HTTPS passive sign-in endpoint, its metadata and valid signing certificate, its *real controlled domain* and DNS administration, and a test account. Without these, execute the documented design/preflight/negative-analysis portion and mark live federation blocked, not completed.
- At least one independent recovery administrator per tenant. No tenant-wide default-deny change until existing integrations have been assessed.

### 4.2 Prepare the lab change and evidence model

1. Open **https://entra.microsoft.com** and verify the active directory in the directory switcher before every cross-tenant mutation.
2. Record both real **Tenant IDs**, initial domains, cloud locations and current entitlement/licensing in a **private** inventory.
3. In the target tenant, inventory existing guests, domains, external-collaboration configuration and cross-tenant access defaults.
4. In the source tenant, inventory any existing synchronization configurations and targeted test users.
5. Create change record `CHG-NMHFS-EXTERNAL-003`; identify parent, subsidiary and ACRS approvers and contacts.
6. Define one **approved pilot resource**, minimum test identities, intended access end date and offboarding owner.
7. Confirm audit/sign-in/provisioning log access and establish redacted screenshot naming (`evidence/L0X-*`).
8. Store real Tenant IDs, emails, partner domains, IdP endpoints/certificates and secrets in **private** operator notes, not in the public repository.
9. Export **before** configuration snapshots so every change can be reversed by a named owner.

**Safety checkpoint:** Changes to cross-tenant *defaults*, automatic redemption and federation impact organizational trust. All exercises use organization-specific pilot entries and explicit approval; isolate real production partner policies.

---

## 5. Lab 01: External collaboration policy hardening

**Skill:** Manage External collaboration settings in Microsoft Entra ID.  
**Problem:** NMHFS's policy permits uncontrolled guest invitations and unnecessary guest visibility.  
**Goal:** Apply a controlled guest invitation model, minimal guest directory visibility and an approved domain policy [R3, R4].

### 5.1 Capture baseline and choose behavior

1. In **NMHFS-CORE**, sign in as an administrator entitled to change external collaboration settings.
2. Navigate to **Entra ID > External Identities > External collaboration settings**.
3. Document the current **Guest user access restrictions**, **Guest invite settings**, **Collaboration restrictions** and, if shown, **Guest self-service sign up** options.
4. List approved pilot partner domains. Use **only real domains you own or are authorized to work with**; `*.example` is a design placeholder and will not accept real invitations.
5. Review partner requirements against **Cross-tenant access settings**, which are separate from these controls [R3, R5].
6. Create a rollback sheet for *each* setting's original value before changing anything.

### 5.2 Restrict guest directory visibility

1. On the **External collaboration settings** page, review the guest user access options.
2. Select the approved **most restrictive** guest visibility supported by the chosen collaboration scenario (for example guests see their own profile only) and record the exact portal label.
3. Select **Save**.
4. In a separate browser profile signed in as your **existing disposable guest**, attempt to browse other directory users/groups.
5. Record what the guest can and cannot see. A failed read is proof of that read restriction, **not** proof of every app's actual resource authorization.
6. If business collaboration unexpectedly fails, compare the selected guest capability required by the workload; revert only after approved risk review.

### 5.3 Restrict who may invite guests

1. On **External collaboration settings**, locate **Guest invite settings**.
2. Select the supported setting that limits invitations to authorized administrators and **Guest Inviter** users, rather than every member or guest.
3. Select **Save**.
4. Ask an authorized privileged identity administrator to assign **Guest Inviter** to Priya using **Entra ID > Roles & admins > Guest Inviter > Add assignments**.
5. Verify **Priya > Assigned roles**, recording scope and assignment path.
6. Sign in as Priya in a separate browser profile, and check availability of **Users > New user > Invite external user**.
7. Sign in as an **unprivileged disposable guest** and verify that it cannot submit an unauthorized guest invitation.
8. Record the access conditions separately from any issue of email delivery or domain eligibility.

### 5.4 Configure collaboration restrictions

1. On the same page, locate **Collaboration restrictions**.
2. Select **Allow invitations only to the specified domains** *only* in a dedicated tenant where every required partner domain has been inventoried and business-approved. Otherwise preserve the existing policy and demonstrate the change in isolated lab tenant.
3. Enter **only the owned/approved real test partner domain(s)** and save.
4. Attempt one approved test invitation to a mailbox under an allowed domain.
5. Attempt another, using a separate **controlled** test domain not on the allow list; verify the policy enforces the restriction.
6. Record that **allow list** and **block list** are mutually exclusive models and domain rules have their own limitations [R4].
7. Record that SharePoint/OneDrive sharing restrictions and already-redeemed guests require separate checks; an invitation allow list does **not** retroactively remove existing access [R4].

### 5.5 Verification and rollback

- **Pass:** Only intended inviters can invite; the controlled domain policy produces allowed/denied results; guest visibility matches the approved profile.
- **Do not claim:** Domain allow listing alone blocks data sharing to existing guests, or all tenant-to-tenant collaboration.
- **Rollback:** Restore original external collaboration setting values from the change record and remove temporary Guest Inviter assignment if no longer needed.

**Evidence:** `L01-external-collab-baseline.md`, `L01-guest-restrictions.png`, `L01-inviter-positive-negative.md`, `L01-domain-policy.md`.

---

## 6. Lab 02: Individual and bulk B2B invitations

**Skill:** Invite external users individually or in bulk.  
**Problem:** ACRS clinical reviewers need temporary access, but the service desk's invitation spreadsheets contain errors and unclear redemption outcomes.  
**Goal:** Individually invite and bulk invite **real consenting test accounts**, verify directory objects, job outcomes, redemption and authorization [R10–R13].

### 6.1 Individual invitation through Entra

1. Following Lab 01, sign in to **NMHFS-CORE** as **Priya**, authorized to invite guests.
2. Browse to **Entra ID > Users > All users**.
3. Select **New user > Invite external user**.
4. Under **Basics**, enter the **actual consenting external test email address** representing Sofia (do **not** enter `sofia@alpine-research.example`).
5. Enter Display name `Sofia Bernard - External Pilot`.
6. Select **Send invite message** and add a brief approved description and support contact, avoiding sensitive data.
7. Optionally enter a *controlled* reviewer's CC address according to your policy.
8. Select **Review + invite**, review the full destination mailbox, and select **Invite**.
9. Open **Entra ID > Users > All users**, filter **User type = Guest**, and locate the new invited object.
10. Record the **external user state** (such as pending acceptance) and resource access status. Invitation alone does **not** assign access to all apps.
11. From the external test mailbox, open the delivered invitation, verify the legitimate destination and complete the prescribed **redemption and consent** steps using the identity's legitimate authentication method [R12].
12. Reopen the guest profile to confirm expected acceptance. Separately add the guest to an **approved, disposable resource group** or role for the Claims-Pilot test app if access is required.
13. Verify that only the approved test resource is accessible, not other NMHFS apps.

### 6.2 Bulk invitation with portal CSV

1. In **NMHFS-CORE**, prepare **two or more real, consenting partner test mailboxes** in allowed domains.
2. Open **Entra ID > Users > Bulk operations > Bulk invite**.
3. Select **Download** to obtain the portal's **current invitation CSV template** [R11].
4. Preserve the template's exact headers and any version/example-row instructions.
5. For each test user enter the **actual email address**, and an approved **Redirection URL**, for example `https://myapplications.microsoft.com`, together with any supported invite options.
6. If customizing the invitation text in CSV, avoid comma-delimited text errors; verify quoting and encoding per the template instructions [R11].
7. Ensure **no duplicate email**, unwanted external domain, personal contact, or unapproved privileged access request is present.
8. Upload the completed file and inspect its immediate validation response. Fix any parsing errors **before** submission.
9. Select **Submit** once, then follow **Bulk operation results** or the job-status notification.
10. Download per-row result details, distinguishing **success**, **failure** and possible partial completion.
11. Search guest objects for every successfully invited mailbox and compare with the source manifest.
12. Redeem at least one test invitation and verify both directory status and actual pilot resource access.
13. Retain a **redacted** success/failure report and securely remove raw invitation files containing external email addresses.

### 6.3 Optional Graph PowerShell invitation demonstration

Use only after the portal lab succeeds, with a **new** external tester (avoid duplicate invitations). Connect to the correct target tenant and use the documented invitation API [R13].

```powershell
# Replace both placeholders with actual authorized test values.
Connect-MgGraph -TenantId '<NMHFS_CORE_TENANT_ID>' -Scopes 'User.Invite.All','User.Read.All'
Get-MgContext | Select-Object TenantId,Account,Scopes

New-MgInvitation `
  -InvitedUserDisplayName 'Approved External Pilot' `
  -InvitedUserEmailAddress 'CONSENTING_TEST_USER@REAL_PARTNER_DOMAIN' `
  -InviteRedirectUrl 'https://myapplications.microsoft.com' `
  -SendInvitationMessage:$true
```

1. Confirm the connected **Tenant ID** and approved destination **before** executing the mutation.
2. Execute the cmdlet only for the consented test account.
3. Inspect returned status/ID; do not publish any redemption URL if returned.
4. Verify guest account object and redemption behavior in Entra portal and test mailbox.
5. Record any need for invitation status reset (covered in Lab 03).

### 6.4 Failure diagnostics and rollback

| Symptom | Investigate | Correct action |
|---|---|---|
| Invite action rejected | Inviter role, external collaboration/domain rules, inbound cross-tenant policy | Correct the smallest approved permission/policy issue |
| Email not received | Valid address, spam filtering, tenant email sending restrictions, link delivery | Confirm delivery path without exposing secret links |
| Guest still pending | Redemption not completed or wrong identity chosen | Walk through legitimate consent experience |
| Bulk job mixed status | Per-row CSV result and duplicate/invalid destinations | Retry only confirmed failed records |
| Guest signs in but app denied | App/group role assignment; cross-tenant/Conditional Access policies | Investigate **resource authorization** separately |

**Rollback:** Remove pilot resource assignments first, then delete disposable guest accounts when owner-approved; do not delete live partner identities simply to tidy the lab.

**Evidence:** `L02-individual-invitation.png`, `L02-redemption.md`, `L02-bulk-template-check.md`, `L02-job-results-redacted.csv`, `L02-authorization-test.md`.

---

## 7. Lab 03: External user account lifecycle

**Skill:** Manage external user accounts in Microsoft Entra ID.  
**Problem:** Guests switch employers, a supplier identity gets recreated, and terminated project participants remain in the resource tenant.  
**Goal:** Investigate account type and invitation status, reset redemption safely without unnecessarily destroying assignments, and offboard access systematically [R14, R15].

### 7.1 Inventory and classify users

1. In **NMHFS-CORE > Entra ID > Users > All users**, filter **User type = Guest**.
2. Open **Sofia**, record object ID privately, display name, user type, and redemption/external-user state.
3. Review **Groups**, **Applications / Assigned roles**, and any eligible access package assignments where deployed.
4. Inspect **sign-in logs** and **audit logs** (given your access and retention) to record last observed activity, identity issuer and provisioning origin.
5. Determine whether the guest is **manually invited** or **cross-tenant synchronized**; these require different lifecycle authorities.
6. For each invited test guest, record resource owner, business purpose, home organization and approval/end date in a local review register.

### 7.2 Reset redemption status for a controlled test guest

1. Choose a **disposable already-redeemed** guest account whose external sign-in method is deliberately being replaced.
2. Obtain explicit authorization from resource owner and home identity administrator.
3. As **User Administrator** or supported least-privileged **Helpdesk Administrator**, open **Entra ID > Users > [guest]** [R14].
4. If the guest is to use a **different legitimate test mailbox**, edit **Properties > Contact information / Email / Other emails** as prescribed by Microsoft [R14].
5. On the guest **Overview**, locate **Reset redemption status** in the B2B collaboration area.
6. Select **Reset** and record the confirmation.
7. Have the consenting guest redeem the permitted invitation again with the intended identity provider.
8. Reopen the guest profile. Verify the object ID, user type, group memberships and app assignments were retained, while sign-in information follows the new redemption relationship [R14].
9. Conduct an explicit resource access test. **Retention of resource grants** can itself be a risk if the user or controlling identity changed; reapprove them.
10. Document that resetting redemption is **not** the same as resetting a home-tenant password or revoking access.

### 7.3 Access review, suspension and removal

1. Ask Eleanor (fictional resource owner) to attest each guest's business need and approver record.
2. For a test guest with no current need, first remove their membership from the pilot resource group and revoke specific app/resource assignments.
3. Verify the guest can no longer reach the pilot resource, even if the B2B directory object still exists.
4. Where appropriate, disable the **test** guest account using the supported **Account enabled / Block sign-in** control, and recheck sign-in denial.
5. Preserve any legal/audit retention requirements. Deleting the identity may not remove all external content already shared or copied.
6. Only when necessary and authorized, delete the **disposable test guest object** from the target tenant; confirm it is absent from active user listings.
7. Check **Deleted users** and understand the permitted recovery window and consequences before permanent deletion.
8. For **cross-tenant synchronized** guests, prefer correcting the **source assignment/provisioning scope** and allowing the provisioning lifecycle to manage target state; do not manually reinvite or “fix” the same account without checking ownership [R6, R7].
9. Record residual resources, teams, SharePoint artefacts, app tokens/sessions and any remaining licenses governed separately.

### 7.4 Positive and negative outcomes

- **Positive:** Valid guest can redeem and use only assigned pilot resources; a reset works for the approved new identity relationship without changing the local object identity.
- **Negative:** Offboarded guest cannot access the pilot resource; an unrelated visitor cannot enumerate other profiles under restricted guest settings.
- **Rollback:** Restore only legitimately required test-resource access on approved reactivation and document why. Do not silently reenable a leaver.

**Evidence:** `L03-guest-inventory.md`, `L03-redemption-before-after.md`, `L03-resource-review.md`, `L03-offboarding-tests.md`.

---

## 8. Lab 04: Cross-tenant access and trust policy

**Skill:** Implement cross-tenant access settings.  
**Problem:** Subsidiary collaboration requires B2B access, but NMHFS cannot trust every third-party device or MFA assertion.  
**Goal:** Use **organization-specific** inbound/outbound access settings and carefully scoped trust, while distinguishing B2B collaboration from B2B direct connect [R5, R9, R16].

### 8.1 Model direction and trust explicitly

| Perspective | Meaning in this lab | Example |
|---|---|---|
| Inbound at NMHFS-CORE | MAE users accessing NMHFS resources | Hugo opens Claims-Pilot at NMHFS |
| Outbound at MAE-EU | MAE users accessing external NMHFS tenant | Hugo's source/home tenant policy |
| Inbound at MAE-EU | NMHFS users accessing MAE resources | Ananya opens MAE pilot app |
| Outbound at NMHFS-CORE | NMHFS users accessing MAE resources | Ananya's home-tenant policy |
| Inbound MFA/device trust | Resource tenant chooses whether to trust partner claims | NMHFS may trust MAE MFA *if assurance approved* |

### 8.2 Preflight: identify the right partner, groups and apps

1. In both tenants, record **exact Tenant IDs** and organization names from the real portal; do not use email domains alone as proof of partner identity.
2. Inventory existing **cross-tenant inbound/outbound activity** and identify partner objects and apps involved [R5].
3. Create narrow, assigned **pilot groups** for Hugo in MAE and Ananya in NMHFS, each with clearly documented owner.
4. Prepare a single **pilot resource application** per tenant, keeping business-critical Microsoft 365 workloads out of initial enforcement.
5. Decide up front whether **B2B collaboration**, **B2B direct connect**, or **cross-tenant synchronization** is required. These are distinct features with separate consequences [R5, R16].

### 8.3 Configure organization-specific B2B rules in NMHFS-CORE

1. As **Security Administrator** (or appropriately authorized role), open **Entra ID > External Identities > Cross-tenant access settings**.
2. Open **Default settings**, document **B2B collaboration** and **B2B direct connect** behavior but **do not change defaults**.
3. Open **Organizational settings > Add organization**.
4. Search using the **real MAE-EU Tenant ID** or supported domain lookup, verify matching organization, and add it.
5. Select MAE-EU, open **Inbound access > B2B collaboration > Customize settings**.
6. On **Users and groups**, choose the approved allowed population (pilot MAE group or specific test user where supported) and restrict others as described by the current portal policy design.
7. On **Applications**, permit only the *pilot app* (or the minimum UI-supported application selection) instead of enabling unrestricted access across all resources.
8. Select **Save/Apply**. Capture the actual inbound settings and effective partner direction [R9].
9. Open **Trust settings**. Review switches for **trust MFA**, **trust compliant device** and **trust Microsoft Entra hybrid joined device claims**.
10. **Default for lab:** Keep device trusts **off**. Only switch on **MFA trust** if the home tenant's MFA methods, policies and claim assurances are verified and jointly approved.
11. Save and verify the resulting policy.

### 8.4 Configure complementary outbound access in MAE-EU

1. Switch to **MAE-EU** and confirm the active tenant.
2. Open **Cross-tenant access settings > Organizational settings > Add organization** and add NMHFS-CORE using its exact Tenant ID.
3. Open **Outbound access > B2B collaboration > Customize settings**.
4. Scope the **Users and groups** and **Applications** to the MAE pilot identity and the resource tenant's test app, according to current portal options.
5. Save. Record how this complements **NMHFS inbound** policy: either side may restrict access.
6. For reverse direction (Ananya to MAE), create the corresponding **NMHFS outbound + MAE inbound** policy as a **separate approved test**, not by assuming symmetry.

### 8.5 B2B direct connect and claim trust boundaries

1. Inspect **B2B direct connect** default settings in each tenant. They are distinct from standard B2B collaboration and normally blocked by default [R5, R16].
2. Do **not** enable direct connect merely to fix a guest invite. Its supported collaboration scenario is Microsoft Teams shared channels and requires **mutual administrative enabling** [R16].
3. If a pilot Teams shared-channel use case is genuinely available and authorized, add mutual organization-specific **inbound and outbound B2B direct connect permissions** in both tenants, limiting them to approved groups.
4. Confirm pilot shared-channel prerequisites in Teams separately and make a simple access test. If Teams is unavailable, document direct-connect design and leave it disabled.
5. Explain the MFA trust decision using outcome-based assurance: *a claim from a partner can be accepted only when the trust policy says to*. Do not assume trust from B2B membership alone.

### 8.6 Validate and troubleshoot

1. With approved invitation/redeemed guest credentials, have Hugo attempt the **allowed NMHFS pilot resource**.
2. Attempt a **different unapproved app** and record the actual outcome. **Do not assume the inbound policy alone denies every other possible resource if another grant/policy exists.**
3. Attempt the same target resource with a **different controlled MAE account** excluded from the allowed group.
4. Review **Entra sign-in logs** and filtering by tenant/guest context to separate inbound vs outbound, policy, Conditional Access and app authorization failures.
5. If access fails unexpectedly, diagnose **both** tenants' policies, invitation/redemption state, app assignment, MFA trust and Conditional Access before loosening settings.
6. **Rollback:** Revert only the pilot organization-specific policies from saved baseline; preserve global default settings and unrelated partners.

**Evidence:** `L04-direction-matrix.md`, `L04-inbound-outbound.png`, `L04-trust-decision.md`, `L04-allowed-denied-tests.md`, `L04-signin-errors.md`.

---

## 9. Lab 05: Cross-tenant synchronization lifecycle

**Skill:** Implement and manage cross-tenant synchronization.  
**Problem:** NMHFS needs Hugo's MAE employee identity surfaced in the parent tenant for a controlled shared app and removed when he leaves MAE.  
**Goal:** Implement **MAE source → NMHFS target** provisioning with automatic redemption, a narrow pilot scope, provision-on-demand and deprovision verification [R6, R7].

### 9.1 Preflight and immutable choices

1. Confirm MAE-EU and NMHFS-CORE are truly **different tenants** and that required **P1/P2** licenses, administrator roles and cloud support exist [R6].
2. Obtain approvals for exchanging the permitted identity data and consider privacy, geographic processing and whether cross-organization synchronization is appropriate [R7].
3. Ensure organization-specific **B2B collaboration inbound access** in NMHFS allows the pilot MAE user from Lab 04.
4. Decide which **source users** to provision. Use a small, **assigned** group with Hugo plus one disposable tester to avoid synchronizing unintended employees.
5. Confirm the **target** does not contain conflicting guest identities for the selected pilot users, or plan object matching/ownership using supported provisioning guidance.
6. Define attribute mapping owners, required properties, source-of-authority, target **Guest/Member** userType and offboarding strategy.
7. Record current state of target automatic redemption and source outbound automatic redemption **without yet toggling them**.

### 9.2 Target tenant: permit cross-tenant synchronization

1. In **NMHFS-CORE**, open **Entra ID > External Identities > Cross-tenant access settings > Organizational settings**.
2. Select the existing MAE-EU organizational entry (or add it by real Tenant ID).
3. Open **Cross-tenant sync / Cross-tenant synchronization** settings for MAE and allow **inbound user synchronization**. Where supported, determine whether group synchronization is needed; **this core lab synchronizes users only**.
4. Save and verify target policy. This is a trust/authorization decision; do **not** enable broad inbound synchronization for unrelated tenants.
5. In the same target partner configuration, open **Inbound access > Trust settings / Automatic redemption** and enable **automatic invitation redemption** for MAE users only after reviewing its implications [R6].
6. Capture resulting policy and target approver.

### 9.3 Source tenant: automatic redemption and sync configuration

1. Switch to **MAE-EU** and open **Entra ID > External Identities > Cross-tenant access settings > Organizational settings**.
2. Select NMHFS-CORE by exact Tenant ID.
3. Under the supported **Outbound access / automatic redemption** setting, permit automatic redemption for the NMHFS target pilot if required by the current supported experience [R6].
4. Verify source **outbound B2B collaboration** access permits the scoped users to access target test resources.
5. Navigate to **Entra ID > External Identities > Cross-tenant synchronization** (use portal search if naming differs).
6. Select **Configurations > New configuration** or the equivalent **Create configuration** action.
7. Enter Name `MAE-to-NMHFS-Claims-Pilot`; provide description and save/create.
8. Open the new configuration and enter **Target tenant ID** `NMHFS-CORE` real GUID in the current **Provisioning** or configuration connection UI.
9. Complete the **Test connection** action. If it fails, inspect cross-tenant inbound sync permission, role consent, tenant ID and partner allowance; do not substitute Global Administrator credentials thoughtlessly.

### 9.4 Scope provisioning and review attribute mapping

1. In the source synchronization configuration, open **Users and groups** / **Provisioning scope**.
2. Set scope to **Sync only assigned users and groups** or its current equivalent.
3. Add the assigned pilot group containing **Hugo** and the additional disposable MAE test user. Confirm that no production-wide group is included.
4. Open **Provisioning > Mappings** (or corresponding configuration view).
5. Review the default/user mappings, target userType and required attributes; avoid adding sensitive data without approval.
6. Document source attribute to target attribute mappings with expected values (name, mail/UPN, department, identifiers) as exposed by current portal [R6].
7. If a scoping filter is needed, build an additional **approved, testable** filter and inspect its impact before applying it broadly. Scoping filters are an **optional alternative/extra** to assignment scoping.
8. Open advanced provisioning settings and choose reasonable notification recipients / accidental deletion controls where offered.
9. Save config, recheck **source** vs **target** and intended users.

### 9.5 Provision on demand and start scheduled synchronization

1. In the source provisioning configuration, select **Provision on demand**.
2. Search for the **Hugo** pilot identity and run the single-user test.
3. Inspect individual action details and timestamps for **created/matched/updated/skipped/error** outcomes.
4. Switch to **NMHFS-CORE > Users**, locate the provisioned B2B object, and inspect its user type, external identity linkage and profile values.
5. If it is missing, inspect provisioning **logs**, matching rules, scoping and cross-tenant trust settings before any second run.
6. Back in MAE-EU, select **Start provisioning** / set status **On** only when the controlled test passes.
7. Monitor the **Provisioning logs / Monitoring** and record the job state, synchronization cycle and counts *as observed*, not assumed [R6].
8. Audit actual target guest access by **assigning the target test app independently**. Syncing an identity does not automatically grant an app/resource role.

### 9.6 Change and offboarding scenario

1. In the **MAE source only**, update a non-sensitive mapped Hugo test attribute such as Job title as an authorized source administrator.
2. Confirm the target user reflects the mapped value after the provisioning process, documenting observed delay and trace ID.
3. For a separate disposable synchronized test user, remove the user from the **synchronization assignment group/scope** or disable according to the intended documented leave strategy.
4. Monitor **provisioning logs** and target object state. Confirm whether the target account is disabled or deleted as configured; do not assume all leave operations have the same behavior [R6].
5. Separately remove any **target-only app entitlement** or group membership not automatically governed by the sync connection.
6. If desired, reintroduce the disposable test user to pilot scope and verify supported reprovisioning behavior without duplicating identities.
7. **Rollback:** Stop the provisioning job, restore source assignment scope, and then remove the configuration via its supported delete workflow only after evaluating effect on existing target users. Do not assume deleting the configuration cleans every previously provisioned object.

### 9.7 Troubleshooting matrix

| Symptom | Likely investigation | Verification |
|---|---|---|
| Test connection fails | Wrong tenant ID, target inbound sync setting, admin privilege/consent | Recheck both tenant contexts and target setting |
| Provision on demand skipped | Assignment scope or scoping filter excludes user | Confirm pilot group and rule evaluation |
| Target object is duplicate | Existing guest matching/immutable ID issue | Inspect logs and supported matching rules before destructive edits |
| User appears but cannot open app | Resource access not assigned or inbound/CA policy | Treat provisioning and authorization separately |
| Removed user remains active | Leave settings, cycle, assignment path and downstream permissions | Review logs and account state; revoke independent grants |
| Changes delayed | Provisioning cycle / service processing | Record actual job state, not hardcoded completion deadlines |

**Evidence:** `L05-source-target-assurance.md`, `L05-sync-config.png`, `L05-mapping-review.md`, `L05-on-demand-results.md`, `L05-provisioning-logs.md`, `L05-offboarding-test.md`.

---

## 10. Lab 06: SAML and WS-Fed external identity provider federation

**Skill:** Configure external identity providers, including protocols such as SAML and WS-Fed.  
**Problem:** ACRS partner identities authenticate from an existing IdP, but federation can fail due to claims, URLs, DNS evidence or signing certificate issues.  
**Goal:** Build an architect-level B2B federation procedure covering **both protocol variants**, execute one chosen path on a *fully controlled live test IdP*, and document the alternative [R8, R17].

> **Not the same thing:** This lab configures **external partner IdP federation for B2B collaboration**, not a SAML enterprise application's outbound SSO, and not converting the NMHFS workforce domain into a federated authentication domain. Do not change NMHFS employee sign-in federation.

### 10.1 Readiness gate: real IdP and domain

1. Ask Marc (fictional ACRS IdP owner) whether the test IdP supports **SAML 2.0** or **WS-Federation passive sign-in** as described in [R8, R17].
2. Obtain a controlled **real partner domain** and the IdP’s **metadata URL/configuration**. `.example` cannot be verified; replace all design placeholders with actual trusted values in private operator records.
3. Confirm IdP endpoint reachable over trusted HTTPS, valid TLS trust, certificate expiration, issuer identity and signing requirements.
4. Validate partner control of DNS, especially when the passive IdP URL is under a **different domain** than the invited email suffix; follow Microsoft’s **DirectFedAuthUrl** TXT ownership check if required [R8].
5. Define two nonprivileged partner test identities and a single approved NMHFS Claims-Pilot resource. Agree that all federation tests use these accounts only.
6. Record incident contacts, certificate rollover plan and testing/revert procedure before changing a federation object.
7. If any essential item is absent, **stop the live mutation and mark the execution BLOCKED**. Complete the claims, metadata, design and diagnosis exercises without pretending external federation succeeded.

### 10.2 Choose protocol and capture trust contract

| Decision | SAML 2.0 external IdP | WS-Fed external IdP |
|---|---|---|
| Primary assertion/token | SAML assertion | WS-Fed security token |
| Metadata | Signed metadata / matching configured issuer, endpoints and cert | Federation metadata and passive endpoint |
| Response destination | Microsoft Entra B2B prescribed ACS | Microsoft Entra prescribed reply endpoint |
| Identity claims | Persistent NameID and email claim example [R17] | Email and required federation identity claims from reference [R17] |
| Security checks | Audience, signature, issuer, time validity, correlation | Token signature, realm/reply, issuer, time validity |
| Preferred AD FS choice | Works if configured | Microsoft’s AD FS example recommends WS-Fed [R17] |

**Architect rule:** Do not invent issuer URLs, relying-party identifiers, signing-cert thumbprints, claim syntax, metadata or partner DNS TXT values. Use exact values supplied by the partner IdP and Microsoft's current protocol-specific configuration pages.

### 10.3 Prepare SAML 2.0 IdP (alternative A)

1. In ACRS's controlled IdP console, locate its **SAML federation** management page (for AD FS, open **AD FS Management** on an authorized AD FS administrator workstation).
2. Add/identify the **Microsoft Entra External ID B2B** relying-party/profile per [R17], providing the **officially documented** recipient/Audience values; the reference includes `https://login.microsoftonline.com/login.srf` as assertion consumer service and `urn:federation:MicrosoftOnline` as Audience.
3. Set an IdP **issuer URI** that satisfies Microsoft's URI validation requirements and uniquely represents the partner.
4. Configure required email-address claim and a **persistent NameID** of the documented SAML NameID format; map it to the correct test user identifier [R17].
5. Choose a **supported secure signing algorithm** and configure current valid signature certificate per the official page; record signing certificate thumbprint offline.
6. Publish/validate the appropriate IdP metadata feed, including endpoints and signing certificate.
7. Run vendor/AD FS-side relying party validation and record its outcome. Do not reuse certificates or keys from production if a lab-only trust is available.

### 10.4 Prepare WS-Fed IdP (alternative B)

1. In the controlled IdP, create or identify the appropriate **WS-Federation relying party trust** according to [R17].
2. Configure the **realm/identifier**, passive sign-in endpoint and **reply URI** exactly as specified for Microsoft Entra B2B in the current direct-federation documentation.
3. Configure required account identifier and email claims via the partner's supported claim transformation/rule UI.
4. Publish accessible WS-Fed/AD FS federation metadata and verify valid signing certificate chain and lifecycle.
5. Verify the partner's authenticating domain and any DNS TXT record required when the IdP URL is hosted outside the user email domain [R8].
6. Inspect the IdP's test token issuance/log view for the approved test user, redacting token content and credentials.
7. Use the **chosen** SAML or WS-Fed trust in the NMHFS portal step below; do not configure both as overlapping production routes for the same test domain without an explicit supported change plan.

### 10.5 Configure external identity provider in NMHFS-CORE

1. With **External Identity Provider Administrator** or another specifically authorized role, open **NMHFS-CORE > Entra ID > External Identities > All identity providers** (portal labels may vary).
2. Choose **Add / New SAML/WS-Fed identity provider**, depending on current UI and supported method [R8].
3. Enter the partner's **actual verified domain** as the matching external domain, checking first whether it is already registered in this same tenant (do not use the resource tenant's own verified domain).
4. Choose the **SAML** or **WS-Fed** protocol you prepared, and provide the partner federation **metadata URL** or the manually required **issuer, passive sign-in URL and certificate** values as prompted.
5. Confirm all values against the change record and partner metadata, not a diagram placeholder.
6. Save the IdP configuration; capture the resulting federation listing and verification/status properties.
7. Confirm the *External collaboration settings* and *Cross-tenant access settings* do not independently block the authorized partner test identity.
8. Invite Sofia's **real test account** via the Lab 02 process, or reset redemption **only for the approved existing test guest** if method selection needs to change [R14].
9. Have the partner test user redeem using the supported sign-in flow; confirm the redirect goes to the partner's known IdP endpoint.
10. After the IdP authenticates the user, inspect the user’s guest object and resulting **External federation** issuer/sign-in outcome where exposed.
11. Assign the user independently to the **Claims-Pilot app** and verify permitted access. A valid token must not confer unintended unrelated access.

### 10.6 Negative protocol tests and certificate rollover

1. **Claims test:** Using a controlled IdP test environment, deliberately configure a *nonmatching test email claim* or unsupported NameID in a separate test profile, not production, and verify expected federation rejection. Restore correct mapping immediately.
2. **Issuer/audience test:** Compare metadata and assertion issuer/audience with official values. For safety, perform altered-value experiments only in a fully isolated test IdP, not in tenant-wide production use.
3. **Certificate failure analysis:** Inspect federation failure symptoms for an expired or replaced signing certificate with mismatched Entra configuration. Do not deliberately compromise live signing credentials.
4. **Certificate rollover:** Have the partner generate a valid replacement signing certificate in the test IdP, update metadata, then use **Update** identity provider settings as supported in [R8]. Validate the new certificate/metadata before retiring the old test certificate.
5. **Audit:** Review both partner IdP sign-in diagnostics and NMHFS sign-in logs. Detect whether failure was at IdP authentication, Entra token validation, invitation redemption, cross-tenant policy or app authorization.
6. **Rollback:** Remove only the test federation entry after ensuring no real guest accounts depend on that authentication route; revert the partner's test relying-party configuration and DNS records under source-owner control.

### 10.7 Troubleshooting matrix

| Symptom | Likely cause | Architect response |
|---|---|---|
| Federation entry rejected | Invalid/duplicate domain, issuer not URI, metadata problem | Validate exact domain and issuer rules [R8] |
| Partner redirected to wrong IdP | Domain matching or redemption method | Review domain ownership and redemption state |
| SAML sign-in rejected | Missing NameID/email, wrong audience/ACS, signature validation | Compare assertion with Microsoft spec and partner configuration |
| WS-Fed sign-in rejected | Passive endpoint, realm/reply, claim/signature issue | Compare actual token flow with WS-Fed reference |
| Authentication succeeds, resource denied | No app/group role or Conditional Access denial | Separate identity verification from authorization |
| Sign-ins fail after renewal | Old signing key or stale metadata | Refresh using supported certificate rollover procedure |

**Evidence:** `L06-fed-trust-contract.md`, `L06-partner-metadata-review.md`, `L06-portal-federation.png`, `L06-protocol-tests.md`, `L06-certificate-rollover.md`, `L06-authorization-after-auth.md`.

---

## 11. Capstone: Partner compromise and provisioning drift

### 11.1 Scenario injection

*Fictional crisis:* NMHFS receives a partner incident alert that ACRS may have suffered an IdP compromise. At the same time MAE's Hugo leaves his subsidiary role, but the Claims-Pilot application still lists an NMHFS guest object; a user unrelated to MAE is denied a legitimate request because the team wrote the wrong cross-tenant policy direction.

### 11.2 Incident response and design challenge

1. **Contain with precision:** Identify real active tenant contexts, trust partners, affected groups and resources; do not change everyone’s cross-tenant defaults in a panic.
2. **Preserve evidence:** Capture current guest objects, sign-in logs, cross-tenant settings, provisioning results and approved IdP metadata.
3. **Classify ACRS exposure:** Identify federated guest accounts and apps relying on the questionable IdP.
4. **Mitigate trust:** Under incident approval, restrict the *ACRS* IdP/access path or affected app/group access, and revoke sessions as required. Do not silently remove legitimate access for unrelated third parties.
5. **Review claim trust:** Verify whether MFA/device claims from partner tenants were accepted without documentary assurance; disable unsupported trust paths only as approved.
6. **Repair cross-tenant direction:** Compare MAE outbound and NMHFS inbound behavior; separately evaluate reverse policy for Ananya accessing MAE resources.
7. **Repair lifecycle:** Trace Hugo from MAE source assignment and deprovisioning logs into target object state and independent app/group entitlements.
8. **Preserve partner identity ownership:** If a guest was manually invited, review/revoke its grants in target; if synchronized, fix source scope and provisioning rather than competing with the sync engine.
9. **Restore federation safely:** Check approved IdP claims, signing cert, metadata and supported protocol. Require partner assurance before reopening the route.
10. **Retest:** Positive authorized and negative unauthorized paths, plus sign-in and provisioning logs, after each scoped remediation.
11. **Report:** Write executive residual-risk summary, named owners, partner assurance requests, remediation decisions and next review date.

### 11.3 Mermaid process flow

```mermaid
flowchart TD
    A[Partner IdP concern or orphaned B2B account] --> B[Confirm tenant, partner, resource and evidence]
    B --> C{Federated guest or cross-tenant synced user?}
    C -- Federated --> D[Assess IdP trust, claims, signing cert and resource grants]
    C -- Synced --> E[Assess source scope, leave action and provisioning logs]
    D --> F[Approve scoped containment and partner repair]
    E --> F
    F --> G[Reconcile inbound / outbound policy and target app access]
    G --> H[Positive and negative verification]
    H --> I{Correct end state?}
    I -- No --> B
    I -- Yes --> J[Executive evidence and operating model update]
```

### 11.4 Capstone deliverables

- Executive incident synopsis with identity and data exposure boundaries
- Partner-specific trust and route inventory
- Guest lifecycle/redeemed-status reconciliation
- Inbound/outbound trust decision matrix
- Provisioned user source-target history and offboarding proof
- Federation certificate/issuer/claim failure analysis
- Controlled restoration, rollback and residual-risk register
- 30/60/90-day proposed external access governance program

---

## 12. Evidence register and acceptance criteria

| Evidence ID | Lab artifact | Acceptance check |
|---|---|---|
| E-01 | External collaboration baseline | Before/after inviter and guest visibility policy recorded |
| E-02 | Domain policy tests | Approved/unapproved controlled domain outcomes distinguished |
| E-03 | Individual guest invitation | Guest object and redemption state verified |
| E-04 | Bulk invitation | Current CSV template, job status and per-row results reconciled |
| E-05 | External user inventory | Origin, issuer, status, owner and resource access documented |
| E-06 | Redemption reset | Local object preserved and authentication method reassessed |
| E-07 | Guest offboarding | Pilot authorization removed and account disposition approved |
| E-08 | Inbound/outbound cross-tenant configuration | Exact **direction** and partner Tenant ID verified |
| E-09 | MFA/device trust decision | Formal acceptance/denial and enforcement boundary recorded |
| E-10 | Sync target acceptance | Narrow inbound sync policy and automatic redemption documented |
| E-11 | Sync source configuration | User scope, mapping, test connection and on-demand run verified |
| E-12 | Provision/deprovision evidence | Source change and corresponding target action tied to log lines |
| E-13 | IdP federation metadata and claims | Protocol-correct issuer, ACS/reply, cert and identity claims documented |
| E-14 | Federation sign-in test | Partner login and resource authorization independently validated |
| E-15 | Capstone case study | Root cause, controls, evidence and executive narrative aligned |

### Evidence template

```markdown
## Evidence E-__
- Lab / task:
- Change record:
- Active tenant alias (do not publish Tenant ID):
- External partner alias / test account:
- Acting identity and assigned role:
- Inbound, outbound or provisioning direction:
- Target resource / app / IdP:
- Preconditions and legal/partner approval:
- Exact portal path or command:
- Expected result:
- Observed result: [TO BE COMPLETED BY LAB OPERATOR]
- Sanitized screenshot / log filename:
- Positive and negative test:
- Troubleshooting and root cause:
- Security consequence:
- Rollback result:
- Reviewer and approval date:
```

### Exit criteria

- [ ] All six technical action areas executed or marked **blocked** due to tenant/IdP/licensing/prerequisite availability.
- [ ] Both tenants identified and administration performed in correct directory.
- [ ] Guest inviter, directory visibility and domain policies tested positively and negatively.
- [ ] Individual and bulk invitations reconciled to actual external test identities.
- [ ] Guest acceptance, redemption reset and controlled offboarding validated.
- [ ] Inbound and outbound settings documented **from the relevant tenant’s perspective**.
- [ ] Test provisioning users deliberately scoped and on-demand/on-schedule logs captured.
- [ ] Synced departures and independent target app grants reconciled.
- [ ] SAML and WS-Fed alternatives assessed, one supported live IdP path validated where prerequisites exist.
- [ ] No sensitive invitiation links, identity assertions, certificates/private keys, or real user details committed to GitHub.
- [ ] Authorized rollback or target operational state documented.

## 13. Architect and evangelist talking points

### 13.1 Executive explanation (60–90 seconds)

> “NMHFS needed to share information across corporate boundaries without letting a guest invitation become an unmanaged security exception. We separated three decisions: **who may onboard a guest**, **which home organization can reach our tenant**, and **what the guest is actually allowed to do**. We then built a scoped synchronization path for the subsidiary, with source-driven lifecycle and independent resource authorization. For partners using SAML or WS-Fed we retained their own identity provider while validating the cryptographic trust contract and claims. The proof is a chain of observed controls: allowed and denied access, invitation and redemption records, provisioning logs, and a safe response path if any partner’s trust breaks.”

### 13.2 Interview discussion prompts and model answers

**Q1. What is the difference between external collaboration settings and cross-tenant access settings?**  
**Model:** External collaboration covers guest visibility, who may invite, and domain restrictions. Cross-tenant access controls specialized inbound/outbound collaboration and trust with other Microsoft Entra organizations. Apply both intentionally [R3, R5].

**Q2. Why isn't a guest automatically authorized after invitation redemption?**  
**Model:** Redemption establishes an external identity in the resource directory. Apps, SharePoint sites, groups and Conditional Access still enforce separate resource policies.

**Q3. Why can't a single tenant's inbound allow policy guarantee successful B2B access?**  
**Model:** The home tenant's outbound rules, resource tenant inbound rules, app assignment, identity status and Conditional Access all matter.

**Q4. What is the key risk of trusting an external tenant's MFA or device claims?**  
**Model:** The resource organization accepts security assertions generated under another organization's controls. Assurance and accountability must be validated before enabling trust.

**Q5. Is B2B direct connect the same as collaboration?**  
**Model:** No. B2B direct connect is a mutual-trust capability commonly used for Teams shared channels. Standard B2B collaboration creates or uses external guest objects in the resource tenant [R16].

**Q6. Where is cross-tenant synchronization configured and what does it control?**  
**Model:** A source-tenant provisioning configuration sends approved objects to a target tenant that separately permits synchronization; scopes and mappings determine objects and properties. Target app permissions are a separate authorization concern.

**Q7. What are the security requirements for SAML or WS-Fed federation?**  
**Model:** Appropriate issuer and audience/realm, reachable passive endpoint, correct identifier claims, secure signed token and trusted signing certificate. A valid authentication token alone does not confer application access.

**Q8. How do you respond to a partner IdP compromise?**  
**Model:** Inventory affected federated identities, trust configuration and protected resources. Contain partner-specific access, validate partner remediation and certificates, then use scoped positive/negative tests before restoring trust.

### 13.3 Reusable portfolio narrative

> **Project (fictional hands-on simulation):** Designed and validated Microsoft Entra B2B external identity controls for a regulated multinational organization and its subsidiary. The scenario covers guest visibility and invitation governance, single and bulk invitations, redemption and lifecycle, bidirectional partner access restrictions, MFA/device claim trust, attribute-scoped cross-tenant synchronization, and SAML/WS-Fed external IdP federation. Produced decision records, negative tests, provisioning and sign-in evidence, incident response controls and an executive-ready security narrative.

**Portfolio ethics:** This is a fictional design and lab specification, not a delivered customer project. Replace expected outcomes with independently gathered evidence before claiming practical execution.

---

## 14. Cleanup and operational handover

1. Export redacted snapshots of active guest objects, role assignments, partner organizations, provisioning config and external federation details.
2. Remove temporary guest-group memberships and pilot app assignments, then verify resource access is revoked.
3. Remove test guest accounts only after classifying invitations versus synchronized target objects and obtaining owner approval.
4. For source-synchronized users, stop the source job if necessary, reconcile target deprovision behavior and address manually assigned target resources.
5. Restore lab-specific **organization-level** inbound/outbound policies and automatic redemption values using the originally recorded state.
6. Restore external collaboration settings, domain allow list and guest invitation permissions as approved.
7. Remove only lab Guest Inviter and cross-tenant provisioning admin assignments once no longer required.
8. Remove the isolated **test** federated IdP entry after no guest depends on that sign-in route; coordinate partner-side relying-party/certificate/DNS cleanup.
9. Securely dispose of redemption URLs, raw federation metadata exports, tokens, invitation CSVs and nonredacted sign-in records according to retention policy.
10. Preserve useful decision records, rollback authority contacts, owner attestation and next access-review date.
11. Publish only sanitized Markdown, Mermaid diagrams, architectural records and evidence summaries to GitHub.

### Recommended repo structure

```text
sc300-entra-external-identities-architect-labs/
├── README.md
├── evidence/
│   ├── README.md
│   └── .gitkeep
├── decisions/
│   ├── guest-collaboration-policy.md
│   ├── cross-tenant-trust-matrix.md
│   ├── sync-lifecycle-policy.md
│   └── saml-wsfed-fed-trust.md
├── runbooks/
│   ├── partner-idp-incident.md
│   └── rollback-checklist.md
└── .gitignore
```

Example `.gitignore` additions: `*token*`, `*secret*`, `*password*`, `*redemption*`, `*raw-signin*`, `*private-key*`, `*invitation*.csv`. **Do not assume `.gitignore` retroactively removes secret material from Git history.**

---

## 15. Official Microsoft references

| ID | Official reference | Use in labs |
|---|---|---|
| R1 | [SC-300 study guide, skills as of October 28, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300) | Measured objective baseline |
| R2 | [Introduction to Entra External ID](https://learn.microsoft.com/en-us/entra/external-id/external-identities-overview) | Workforce guest versus consumer external tenant distinction |
| R3 | [Configure external collaboration settings](https://learn.microsoft.com/en-us/entra/external-id/external-collaboration-settings-configure) | Inviter permissions, guest visibility |
| R4 | [Allow or block B2B invitations to domains](https://learn.microsoft.com/en-us/entra/external-id/allow-deny-list) | Domain policy behavior and limits |
| R5 | [Cross-tenant access overview](https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview) | Inbound, outbound, external claim trust |
| R6 | [Configure cross-tenant synchronization](https://learn.microsoft.com/en-us/entra/identity/multi-tenant-organizations/cross-tenant-synchronization-configure) | Portal-based source and target implementation |
| R7 | [Cross-tenant synchronization overview](https://learn.microsoft.com/en-us/entra/identity/multi-tenant-organizations/cross-tenant-synchronization-overview) | Supported lifecycle and governance boundaries |
| R8 | [Add SAML/WS-Fed identity provider federation](https://learn.microsoft.com/en-us/entra/external-id/direct-federation) | Partner IdP domains, metadata and claims |
| R9 | [Manage B2B cross-tenant access settings](https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-settings-b2b-collaboration) | Partner inbound/outbound policy steps |
| R10 | [Add and manage B2B collaboration guests](https://learn.microsoft.com/en-us/entra/external-id/add-users-administrator) | Individual portal invitation |
| R11 | [Bulk invite B2B collaboration users](https://learn.microsoft.com/en-us/entra/external-id/tutorial-bulk-invite) | CSV headers, uploads and job results |
| R12 | [B2B invitation redemption](https://learn.microsoft.com/en-us/entra/external-id/redemption-experience) | Consent and status |
| R13 | [Invite guest with Microsoft Graph PowerShell](https://learn.microsoft.com/en-us/entra/external-id/b2b-quickstart-invite-powershell) | New-MgInvitation syntax |
| R14 | [Reset guest redemption status](https://learn.microsoft.com/en-us/entra/external-id/reset-redemption-status) | Change guest external identity relationship |
| R15 | [Entra guest user account concepts](https://learn.microsoft.com/en-us/entra/external-id/user-properties) | Guest object origin, user type and status |
| R16 | [B2B direct connect overview](https://learn.microsoft.com/en-us/entra/external-id/b2b-direct-connect-overview) | Teams shared channel mutual-trust use case |
| R17 | [AD FS examples for B2B SAML and WS-Fed](https://learn.microsoft.com/en-us/entra/external-id/direct-federation-adfs) | Claims and protocol-specific federation setup |
| R18 | [Cross-tenant sync with Microsoft Graph](https://learn.microsoft.com/en-us/entra/identity/multi-tenant-organizations/cross-tenant-synchronization-configure-graph) | API prerequisites and alternative automation |
| R19 | [Cross-tenant sync governance](https://learn.microsoft.com/en-us/entra/identity/multi-tenant-organizations/cross-tenant-synchronization-governance) | Lifecycle and resource review |
| R20 | [Securing Microsoft Entra B2B collaboration](https://learn.microsoft.com/en-us/entra/external-id/b2b-fundamentals) | Architectural best practices |
| R21 | [Secure external access to Teams, SharePoint, OneDrive](https://learn.microsoft.com/en-us/entra/architecture/9-secure-access-teams-sharepoint) | Microsoft 365-specific guest authorization |
| R22 | [Identity providers for workforce tenants](https://learn.microsoft.com/en-us/entra/external-id/identity-providers) | Other external identity provider choices |

**Operator note:** Record access date and any difference between Microsoft documentation navigation and your tenant UI. All example names are synthetic; every test outcome and screenshot must be captured from your actual authorized lab environment.

---

**End of module | SC-300, Domain 1, External users and tenant identities | NMHFS fictional enterprise**

*This material is a hands-on learning simulation, not an official Microsoft course, a published exam question set, or legal/compliance certification.*
