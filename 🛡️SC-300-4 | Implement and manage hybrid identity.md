# 🛡️ SC-300 | Implement and Manage Hybrid Identity
## Microsoft Identity & Access Administrator | Security Architect & Evangelist Advanced Hands-on Portfolio

![Microsoft Entra](https://img.shields.io/badge/Microsoft-Entra%20ID-0078D4?style=for-the-badge) ![SC-300](https://img.shields.io/badge/Exam-SC--300-5C2D91?style=for-the-badge) ![Level](https://img.shields.io/badge/Level-Architect%20%2B%20Evangelist-198754?style=for-the-badge) ![Status](https://img.shields.io/badge/Status-Lab%20manual%20%7C%20not%20executed-orange?style=for-the-badge)

> **Exam objective:** Implement and manage user identities (**20–25%**)  
> **Technical focus:** Implement and manage hybrid identity  
> **Reference baseline requested:** SC-300 skills measured as of **October 28, 2026**  
> **Portfolio fictional enterprise:** **Northstar Meridian Health & Financial Services (NMHFS)**  
> **Usage:** Isolated test environments only. This repository describes *intended* actions and *expected* evidence, not completed deployment results.

> [!IMPORTANT]
> This guide uses Microsoft Learn documentation available for the requested October 2026 baseline. Portal labels, licensing, permissions, supported versions, and product availability can change. Confirm each linked Microsoft article immediately before executing. The date here is the **user-requested exam mapping date**, not a claim that Microsoft issued a new exam update on that exact day.

---

## 📑 Table of Contents

1. [Mission and exam objective mapping](#1--mission-and-exam-objective-mapping)
2. [Fictional enterprise and business crisis](#2--fictional-enterprise-and-business-crisis)
3. [Target hybrid identity architecture](#3--target-hybrid-identity-architecture)
4. [Prerequisites, safety and lab preparation](#4--prerequisites-safety-and-lab-preparation)
5. [Lab 01: Microsoft Entra Connect Sync](#-lab-01--implement-and-manage-microsoft-entra-connect-sync)
6. [Lab 02: Microsoft Entra Cloud Sync](#-lab-02--implement-and-manage-microsoft-entra-cloud-sync)
7. [Lab 03: Password hash synchronization](#-lab-03--implement-and-manage-password-hash-synchronization)
8. [Lab 04: Pass-through authentication](#-lab-04--implement-and-manage-pass-through-authentication)
9. [Lab 05: Seamless single sign-on](#-lab-05--implement-and-manage-seamless-single-sign-on)
10. [Lab 06: AD FS modernization and migration](#-lab-06--migrate-from-ad-fs-to-modern-authentication-and-authorization)
11. [Lab 07: Microsoft Entra Connect Health](#-lab-07--implement-and-manage-microsoft-entra-connect-health)
12. [Enterprise adversarial capstone](#5--enterprise-adversarial-capstone)
13. [Evidence registry and assessment rubric](#6--evidence-registry-and-assessment-rubric)
14. [Architect and evangelist interview bank](#7--architect-and-evangelist-interview-bank)
15. [Cleanup and rollback strategy](#8--cleanup-and-rollback-strategy)
16. [Repository structure](#9--repository-structure)
17. [Official Microsoft references](#10--official-microsoft-references)

---

# 1. 🎯 Mission and Exam Objective Mapping

### Mission statement

Rebuild NMHFS hybrid identity so that **directory synchronization, cloud sign-in, on-premises dependencies, migration governance, and operational telemetry** work securely as one deliberately designed control plane. Demonstrate not only *how* to provision identities, but *why* an architect chooses each synchronization and authentication model, and *how* an evangelist explains impact to clinicians, regulators and executives.

| SC-300 action | Lab | Core deliverable | Architect decision |
|---|---|---|---|
| Implement/manage Entra Connect Sync | 01 | Scoped, validated AD-to-Entra synchronization | Multi-forest needs, source anchor and export protection |
| Implement/manage Entra Cloud Sync | 02 | Agent-based, cloud-managed scoped sync | No competing writers for the same objects |
| Implement/manage password hash synchronization | 03 | Resilient cloud-authentication baseline | Cloud availability versus on-premises dependencies |
| Implement/manage pass-through authentication | 04 | Hardened PTA agent topology | Live AD password validation and agent resilience |
| Implement/manage seamless SSO | 05 | Corporate-network silent sign-in | Kerberos account/key hygiene and modern alternative |
| Migrate from AD FS | 06 | Rehearsed pilot, domain cutover and app migration | Feature-parity gate, rollback and Conditional Access |
| Implement/manage Entra Connect Health | 07 | Sync plus AD DS/AD FS health monitoring | Detect failures before identity outages |

**Success requires:** implementation logs, correct source-of-authority mapping, positive and negative tests, risk decisions, documented change control, screenshots with secrets redacted, failure recovery and an executive-ready explanation.

---

# 2. 🏢 Fictional Enterprise and Business Crisis

## 2.1 NMHFS company profile

NMHFS is a **fictional** financial-services and healthcare organization with a Bengaluru headquarters, a Paris insurance subsidiary, a UK clinical analytics unit and a research partner ecosystem. All names, domains, incidents, numbers and systems in this section are **invented training data**, not claims about actual customers.

| Fictional person | Role | IAM responsibility |
|---|---|---|
| Asha Menon | Group CISO | Signs off on risk and go/no-go |
| Étienne Laurent | EU DPO | Reviews privacy and data residency |
| Rohan Kulkarni | Hybrid Identity Architect | Owns hybrid sync architecture and source anchors |
| Priya Nair | AD Forest Administrator | Manages AD DS, OUs and service-account permissions |
| Charlotte Evans | Cloud Identity Engineer | Administers Entra authentication and Conditional Access |
| Omar Rahman | SOC Lead | Reviews alerts and sign-in anomalies |
| Meera Shah | Clinical Operations Manager | Sponsors access-continuity acceptance tests |
| Vivek Rao | Change Manager | Chairs change advisory board (CAB) |

## 2.2 Fictional IT environment

- On-premises Windows Server AD DS forests with domain controllers, DNS and legacy group policy.
- Corporate business software: Microsoft 365, Microsoft Teams, FinanceHub and a health-research portal.
- Legacy sign-in: an **existing lab-only AD FS farm** for part of the group, with a Web Application Proxy (WAP) and relying-party applications.
- Microsoft Entra ID with Microsoft Entra ID P1/P2 test entitlements where features require them.
- Microsoft Defender for Identity for on-premises identity threat visibility, Microsoft Defender XDR and Microsoft Sentinel for the SOC workflow where licensed.
- Hybrid management: dedicated sync servers, isolated provisioning agent servers, least-privileged operational accounts.

## 2.3 The complex problem

After a fictional EU acquisition, the IT team inherited overlapping identity tools, inconsistent UPN suffixes, stale directory objects, undocumented AD FS claims, no tested PTA failover, and no reliable alerting for delayed identity provisioning. The CISO's requirements are:

1. No accidental deletion or duplicate creation of identities during coexistence.
2. No single dependency on AD FS for Microsoft 365 sign-ins after an approved cloud migration.
3. Auditability for changes to scope, authentication method, privileged accounts and provisioning agents.
4. Tested recovery from an agent outage, a blocked export and a failed pilot sign-in.
5. Separate proof-of-concept boundaries for **Connect Sync** and **Cloud Sync**.

### Business-impact translation

| Technical failure | Fictional business consequence | Modern control |
|---|---|---|
| Out-of-scope OU | Newly hired clinicians missing cloud access | Scope review + provisioning verification |
| PTA agent outage | Cloud sign-in disruption with PTA | Multiple hardened agents + monitored failover |
| AD FS outage | Reliance on complex federation infrastructure | Staged rollout + managed authentication migration |
| Duplicate/mismatched source anchor | Wrong cloud identity joined or duplicated | Immutable-ID/source-anchor design and preflight |
| Silent sync drift | Disabled leaver retained in cloud | Health monitoring + lifecycle reconciliation |

---

# 3. 🏗️ Target Hybrid Identity Architecture

## 3.1 Separated lab topologies (critical safety design)

```mermaid
flowchart LR
  subgraph A[LAB A - Entra Connect Sync]
    AD1[(AD DS Forest A)] --> CS[Connect Sync Server A]
    CS --> T1[Entra Tenant A]
    CS -. optional PHS .-> T1
    CS -. optional PTA agent .-> T1
  end
  subgraph B[LAB B - Cloud Sync]
    AD2[(AD DS Forest B)] --> PA[Provisioning Agent / gMSA]
    PA --> T2[Entra Tenant B]
  end
  subgraph C[LAB C - AD FS Migration Pilot]
    AD3[(AD DS Forest C)] --> FS[Existing AD FS + WAP]
    FS --> T3[Federated Entra Tenant C]
    AD3 --> SYNC3[Connect Sync + PHS]
    SYNC3 --> T3
  end
  T1 --> H[Connect Health / SOC review]
  T3 --> H
```

> **Non-negotiable:** A single real-world tenant *can* support documented coexistence topologies, but **this exercise does not overlap object synchronization ownership**. Never simply remove an OU from Connect Sync scope to hand it to Cloud Sync: Microsoft warns that scope removal can result in reference deletions. For an actual in-place migration, use the documented guided migration tool where eligible or the Microsoft pilot procedure, including source-anchor and rule validation [R04].

## 3.2 Authentication and detection flow

```mermaid
flowchart TD
 A[Hybrid user opens Microsoft 365] --> B{Tenant sign-in method}
 B -->|PHS| C[Entra verifies cloud-held derived hash]
 B -->|PTA| D[Entra forwards encrypted auth request]
 D --> E[PTA agent validates with AD DS]
 B -->|Federated| F[Existing AD FS and WAP]
 C --> G[Conditional Access and MFA]
 E --> G
 F --> G
 G --> H[Access token and application]
 E -. telemetry .-> SOC[SOC and health investigation]
 F -. telemetry .-> SOC
```

**Zero Trust alignment:** verify explicitly, use least privilege, assume breach, separate emergency access, use Microsoft Entra Conditional Access and phishing-resistant authentication where feasible. **PHS is not the same as sending plaintext passwords to the cloud**. PTA does not remove on-premises availability dependency [R05][R07][R09].

---

# 4. ⚙️ Prerequisites, Safety and Lab Preparation

## 4.1 Infrastructure checklist

- [ ] **Three isolated lab directories**: `Tenant-A-Connect`, `Tenant-B-Cloud`, `Tenant-C-Federated`, or three subscriptions/tenants you are explicitly authorized to operate; record each tenant ID.
- [ ] AD forest A domain: `corp-a.lab.example`; forest B: `corp-b.lab.example`; forest C: `corp-c.lab.example` (illustrative placeholders, not verifiable public domains).
- [ ] If using cloud authentication with custom UPNs, **register and verify an actual domain you control in its associated tenant**. Do not try to verify `.example` domains or assume the fictional examples resolve.
- [ ] Virtual machines: DC-A, SYNC-A, DC-B, AGENT-B, and for the federated pilot DC-C, SYNC-C, ADFS-C, WAP-C. Join member servers to appropriate lab domains.
- [ ] Supported Windows Server operating systems and sufficient compute per current Microsoft prerequisites; use **TLS 1.2** and approved outbound URLs/ports [R02][R03][R06][R13].
- [ ] Cloud-only emergency access identities protected and monitored, reserved for emergencies.
- [ ] Role-based operator identities: Hybrid Identity Administrator in Microsoft Entra, plus properly authorized AD DS installer/administrator credentials for approved setup tasks.
- [ ] Licensing: use Entra P1/P2 entitlements for Connect Health; verify license-count requirements from current official documentation before installing multiple agents [R13].
- [ ] Saved VM checkpoints, AD backup/recovery plan, exportable Connect configuration, approved test identities only.
- [ ] A domain-joined test workstation on a corporate-like lab network, plus a different unmanaged/off-network browser for negative tests.
- [ ] No hardcoded secrets, exported password hashes, private certificates or live tenant identifiers in GitHub.

## 4.2 Create fictional users and OUs

Run on the **lab forest A DC** as authorized domain admin, from Windows PowerShell with ActiveDirectory module. Replace `<REAL-VERIFIED-UPN-SUFFIX>` with a domain verified in Tenant A; if none exists, deliberately use the tenant's verified `*.onmicrosoft.com` UPN on matching test accounts, subject to your forest UPN-suffix configuration. Create B/C users in their respective forests with **different identifiers**.

```powershell
Import-Module ActiveDirectory
$base = (Get-ADDomain).DistinguishedName
New-ADOrganizationalUnit -Name 'NMHFS-Lab' -Path $base `
  -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name 'PilotUsers' `
  -Path "OU=NMHFS-Lab,$base" -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name 'OutOfScope' `
  -Path "OU=NMHFS-Lab,$base" -ProtectedFromAccidentalDeletion $true
$pw = Read-Host 'Enter temporary LAB starter password' -AsSecureString
New-ADUser -Name 'Aditi Pilot' -SamAccountName 'aditi.pilot' `
  -Path "OU=PilotUsers,OU=NMHFS-Lab,$base" `
  -AccountPassword $pw -Enabled $true -ChangePasswordAtLogon $true
New-ADUser -Name 'Neil Excluded' -SamAccountName 'neil.excluded' `
  -Path "OU=OutOfScope,OU=NMHFS-Lab,$base" `
  -AccountPassword $pw -Enabled $true -ChangePasswordAtLogon $true
Get-ADUser -Filter * -SearchBase "OU=NMHFS-Lab,$base" |
  Select-Object Name,SamAccountName,DistinguishedName
```

**Security checkpoint:** Do not sync or sign in with actual patient, banking, workforce or service-account identities. Record that each pilot account is invented and owned by the lab.

## 4.3 Common evidence/procedural conventions

Every lab contains **change ticket**, **preflight**, **implementation**, **validation**, **negative test**, **troubleshooting**, **rollback**, **evidence**, and an **architect/evangelist takeaway**. Screen names correspond to published documentation but can change. If an expected option is missing, **pause**, check roles, licensing, product version and Microsoft Learn rather than guessing.

**Evidence filenames:** `evidence/LAB-XX-01-*.png` and `.md` run logs. Redact usernames beyond fictional test identities, object IDs, credentials, tenant IDs and federation secrets.

---

# 🧪 LAB 01 | Implement and Manage Microsoft Entra Connect Sync

**Difficulty:** Advanced / Architect  
**Source:** [R01], [R02], [R15], [R16]  
**Fictional change:** `CHG-NMHFS-HYB-001` | Owner: Rohan | Approver: Asha

### 01A. Scenario, threat and design decision

The India AD team stores workforce accounts in two OUs, but contractors must never become managed cloud users. A GUI-based, scoped **Connect Sync** installation is required. Connect Sync is selected because the lab intentionally exercises classic sync-engine concepts and operational controls; assess Cloud Sync for new deployments [R01].

**Acceptance:** Aditi appears with `On-premises sync enabled = Yes`; Neil does not. No unintended deletions, errors or unexpected UPN changes.

### 01B. Exact execution manual

1. **Before installation:** sign in to DC-A; open **Server Manager → Tools → Active Directory Users and Computers**; ensure `PilotUsers` and `OutOfScope` each contain the intended user.
2. Open **Active Directory Domains and Trusts**; add a valid verified cloud UPN suffix if required and explicitly approved. Update Aditi's UPN using ADUC **Properties → Account**. Leave any production suffix unchanged.
3. On SYNC-A, verify it is domain joined: **Server Manager → Local Server**; verify DNS resolves DC-A and AD connectivity works.
4. Confirm appropriate AD installer account, cloud Hybrid Identity Administrator, network egress, TLS 1.2, server/time health, and product prerequisite checks [R02].
5. Open the Microsoft Entra admin center (`https://entra.microsoft.com`), select **Entra ID → Entra Connect → Connect sync**, review current sync status and verify Tenant A has **no active sync configuration** for these objects.
6. On SYNC-A, obtain the **current Microsoft Entra Connect Sync installer from Microsoft's official download link** linked in [R01]; verify publisher/digital signature before installation; sign in locally with the approved account.
7. Run installer; accept terms; on **Express settings** choose **Customize** (required here to limit OU scope) [R02].
8. In **Install required components**, keep defaults unless a documented prerequisite mandates an alternative; select **Install**.
9. On **User sign-in**, select **Password Hash Synchronization** for initial build. Leave unrelated optional features disabled until separately approved. Select **Next**.
10. On **Connect to Microsoft Entra ID**, authenticate with delegated Hybrid Identity Administrator; complete tenant authentication.
11. On **Connect your directories**, choose **Add Directory** and provide authorized AD DS credentials or the supported pre-created account workflow; use the wizard's account creation options where available.
12. On **Microsoft Entra sign-in configuration**, verify UPN and cloud-verified suffix. Resolve warnings by correcting lab data, **not** by changing a production domain.
13. On **Domain and OU filtering**, choose **Sync selected domains and OUs**; select only `OU=PilotUsers,OU=NMHFS-Lab` and parent nodes necessary to navigate the tree. Exclude `OutOfScope`.
14. Review **Uniquely identifying your users** / source-anchor settings if offered; keep Microsoft-supported defaults for a new forest unless a documented multi-forest design requires otherwise.
15. Review **Filter users and devices**, **Optional features**, and **Ready to configure**. Capture the final scope and authentication decisions, then check **Start the synchronization process when configuration completes** and select **Install/Configure**.
16. In the wizard, verify **Configuration complete** without errors; open **Synchronization Service** on SYNC-A and inspect connector operations for successful imports, sync and exports.
17. In an elevated PowerShell console on SYNC-A run:

```powershell
Import-Module ADSync
Get-ADSyncScheduler | Format-List *
Start-ADSyncSyncCycle -PolicyType Delta
Get-ADSyncScheduler | Select-Object SyncCycleEnabled,NextSyncCyclePolicyType,
  NextSyncCycleStartTimeInUTC
```

18. Wait for the operation to finish, refresh **Entra ID → Users → All users**, locate Aditi's synchronized user object, inspect **Properties → On-premises synchronization details**, and confirm there is no Neil object created by this test.
19. In **Entra ID → Entra Connect → Connect sync**, examine last synchronization; cross-check the on-premises connector's **Operations** tab and export errors.
20. Record a controlled surname edit on Aditi's AD object, manually run a *Delta* cycle, and check the resulting cloud attribute after successful sync. Revert surname and sync again.
21. Document the actual source anchor, attribute mapping, OU scope, sync administrator group membership and approved export deletion control, without changing hidden sync internals.

### 01C. Positive and negative tests

- **Positive:** Change a permitted non-sensitive AD attribute in `PilotUsers` and show cloud convergence.
- **Negative:** Edit Neil in `OutOfScope`; he must **not** be newly synchronized.
- **Negative:** Test a duplicate UPN only with isolated lab accounts and document the sync error; restore uniqueness immediately. Never force a hard match to an unidentified existing cloud user.
- **Safety check:** Inspect pending export deletions when modifying scope. **Never remove a production OU to simulate a deletion**.

### 01D. Troubleshooting decision tree

1. Missing user → validate OU scope, connector partitions, attribute filtering, UPN, permissions, last execution and sync error.
2. Duplicate or attribute conflict → examine affected object and connector error; resolve **in the authoritative source** and rerun; avoid blind cloud deletion.
3. Scheduler issue → run `Import-Module ADSync`, `Get-ADSyncScheduler`, check service/agent health; use only documented commands [R15].
4. Unexplained mass deletions → **stop change**, preserve logs, engage CAB; do not disable export deletion protection just to proceed.

### 01E. Rollback / evidence

Do not delete synced users to undo the exercise. Restore modified AD attributes and OU settings, run delta sync, verify object count. For full decommission, preserve configuration and follow official supported uninstall/disable procedures after verifying no other service depends on current synchronization.

- [ ] `LAB-01-01-ou-scope.png`
- [ ] `LAB-01-02-sync-operations.png`
- [ ] `LAB-01-03-entra-sync-properties.png`
- [ ] `LAB-01-04-positive-negative.md`

> **Architect message:** Source-of-authority and export controls matter more than merely making users appear. **Evangelist narrative:** “The safest sync is the sync whose blast radius you can demonstrate.”

---

# 🧪 LAB 02 | Implement and Manage Microsoft Entra Cloud Sync

**Difficulty:** Advanced / Architect  
**Sources:** [R03], [R04]  
**Fictional change:** `CHG-NMHFS-HYB-002` | Owner: Charlotte | Approver: Rohan

### 02A. Scenario

The new Paris subsidiary needs lightweight AD-to-Entra provisioning, separate from the main Connect Sync deployment. Cloud Sync is deployed to **Forest B + Tenant B only**, with a **gMSA** for the provisioning agent and narrowly scoped objects. As of the baseline, Microsoft documents cloud-managed configuration, a provisioning agent, scoping filters, mappings, on-demand test and enabling [R03].

**Acceptance:** Only the designated French pilot user appears in Tenant B, with no Connect Sync server provisioned in that forest.

### 02B. Execution manual

1. On DC-B, create a lab-only **PilotUsers** OU and a test account `claire.pilot`; create a separate `OutOfScope` OU and `remy.excluded` user, using the safe AD PowerShell pattern in §4.2.
2. Verify that Tenant B **does not already receive Claire from another sync engine**. Compare UPNs, mail attributes, source anchors and current cloud objects prior to enabling provisioning.
3. Join AGENT-B to `corp-b.lab.example`; verify supported Windows Server version, .NET/runtime and outbound proxy/firewall requirements [R03].
4. In Tenant B, sign in to `https://entra.microsoft.com` with Hybrid Identity Administrator. Select **Entra ID → Entra Connect → Cloud sync → Agents**.
5. Select **Download on-premises agent → Accept terms & download**. Copy the installer to AGENT-B through an approved administrative channel.
6. On AGENT-B, run the **Microsoft Entra provisioning agent** installer in an elevated session, accept terms, select **Install**, open its configuration wizard and select **Next**.
7. Select the **Microsoft Entra Cloud Sync / HR-driven provisioning** extension if prompted. Sign in to Tenant B with the intended cloud administrator.
8. At **Configure service account**, choose the supported **group Managed Service Account (gMSA)** path; provide authorized forest configuration credentials to create/use the gMSA as directed by the wizard. Do not manually store passwords in scripts.
9. At **Connect Active Directory**, choose the B directory; if absent, **Add directory** and provide authorized directory credentials. Complete connection tests and select **Confirm / Exit** once agent configuration is verified.
10. Back in the portal, refresh **Cloud sync → Agents**; verify the AGENT-B entry is healthy/active and associated with the expected forest.
11. Select **Cloud sync → New configuration → AD to Microsoft Entra ID sync**; choose Forest B; decide whether to enable PHS here based on the test objective. In this lab, set it as appropriate for the separate authentication exercise, and record the choice.
12. Select **Create**, then **Scoping filters / Add scoping filters**; choose the **PilotUsers OU**, not the whole directory. Avoid nested security groups for pilot filter scope [R03].
13. Select **Map attributes**; inspect default UPN, displayName and account attributes. Make only deliberate, documented mappings; do not mock or modify hidden Azure attributes.
14. Select **Test** and use **on-demand provisioning** on `claire.pilot` to validate matching/provisioning responses. Interpret preview result before enabling ongoing synchronization.
15. Review **default properties** and **accidental deletion protection** settings, including notification targets, then select **Enable your configuration**.
16. Navigate to **Entra ID → Users → All users**; confirm Claire appears in Tenant B while Remy remains absent. Validate the user properties and any mapping transformation.
17. Edit Claire's test-friendly AD attribute; observe provisioning logs/status and confirm cloud update. Restore original AD value and verify second update.
18. In **Cloud sync → Configuration**, capture configuration status, provisioning history and agent health. Then document the gMSA owner and change-control process.

### 02C. Validation, failure exercise and fix

- **Positive:** Claire provisioned; correct UPN, origin, scope and attribute values.
- **Negative:** Remy remains absent; if present, stop and inspect scoping/filter configuration before any cleanup.
- **Simulate agent fault only in LAB B:** stop the agent service briefly after documenting its exact Windows service name through `Get-Service`; note synchronization interruption and portal health, then restore the service. Do not intentionally break production agents.
- **Provisioning quarantined:** review event/agent logs, portal errors and network connectivity; correct underlying account or network problem, then retry through documented portal controls.

### 02D. Coexistence and migration decision

A **separate Cloud Sync forest/tenant** is safe for this training. If the enterprise later migrates *same-tenant objects* from Connect Sync:

1. Obtain migration readiness and feature parity.
2. Back up Connect Sync settings.
3. Validate `ms-DS-ConsistencyGuid` and required matching behavior.
4. Use Microsoft's guided migration when eligible, or follow its **explicit advanced pilot migration tutorial** [R04].
5. **Do not remove an OU or group from Connect Sync scope prematurely**, because reference deletions may occur.
6. Validate identity continuity and group memberships after failover before reducing any old synchronization deployment.

### 02E. Rollback / evidence

Prefer **disable the Cloud Sync configuration** and document the result before removing the agent. Do not delete synchronized objects casually: cloud object deletion can be a side effect of scoping/deprovisioning. Change back only via an approved test-specific cleanup plan.

- [ ] `LAB-02-01-agent-registration.png`
- [ ] `LAB-02-02-scope-and-mappings.png`
- [ ] `LAB-02-03-on-demand-provisioning.png`
- [ ] `LAB-02-04-negative-and-recovery.md`

> **Architect message:** Choosing the newer sync engine does not eliminate source-of-authority discipline. **Evangelist narrative:** “One cloud identity, one accountable provisioning flow.”

---

# 🧪 LAB 03 | Implement and Manage Password Hash Synchronization

**Difficulty:** Advanced / Authentication Architect  
**Sources:** [R02], [R05], [R06]  
**Fictional change:** `CHG-NMHFS-HYB-003` | Owner: Charlotte | Approver: Asha

### 03A. Scenario

Clinicians cannot depend on remote on-premises domain controller reachability for every cloud sign-in. NMHFS selects **PHS** as its preferred cloud authentication method on Tenant A. PHS transfers an additionally processed derivative of on-premises password hashes, **not cleartext passwords** [R05].

### 03B. Execution manual

1. Confirm that Tenant A already has **Connect Sync configured** in Lab 01 and Aditi is successfully synchronized.
2. On SYNC-A, open **Microsoft Entra Connect** desktop wizard → **Configure**.
3. Select **Change user sign-in**, then **Next**; authenticate to Tenant A with authorized credentials.
4. Select **Password Hash Synchronization**. Review whether **Enable single sign-on** is also available, but leave it for Lab 05 unless its prerequisite testing is ready.
5. Move through configuration screens, inspect changes, select **Configure**, and verify the wizard reports completion without errors.
6. In elevated PowerShell on SYNC-A, inspect the registered sync state:

```powershell
Import-Module ADSync
Get-ADSyncScheduler | Format-List SyncCycleEnabled,NextSyncCycleStartTimeInUTC
Start-ADSyncSyncCycle -PolicyType Delta
```

7. Open **Entra admin center → Entra ID → Entra Connect → Connect sync**; check synchronization health. If available to your account, inspect PHS activation/status through the appropriate Connect experience [R05].
8. Using only Aditi's throwaway lab password, arrange for a compliant **AD password reset** with the lab domain administrator. Do not paste the password into documentation or messages.
9. After PHS processing completes, open a **private browser** outside the trusted corporate-network SSO context; navigate to `https://myapps.microsoft.com` and authenticate as Aditi using her updated on-premises password.
10. Complete any enforced Microsoft Entra MFA/Conditional Access requirement. Capture successful **Entra ID → Monitoring & health → Sign-in logs** result without displaying secrets.
11. Compare the cloud sign-in result to the **on-premises password** and not to the password of a separate cloud-only shadow account. Verify account UPN matches the synchronized AD user.
12. Document the key limitation: PHS feature synchronizes passwords **for users in scope**; synchronization of passwords occurs more frequently than ordinary object synchronization. Do not confuse the two schedules [R05].

### 03C. Negative tests and architecture probe

1. **Wrong password:** use one carefully controlled incorrect attempt and verify rejection; avoid repeated attempts that could lock the account.
2. **Offline-domain-controller tabletop:** Do **not** bring down a DC if other labs depend on it. Analyze the PHS cloud authentication path and contrast with PTA dependency [R05][R07].
3. **Attribute-only changes:** verify an attribute delta does not by itself prove successful password hash synchronization.
4. **PHS missing:** use Microsoft troubleshooting guide to inspect source password sync enablement/event failures, supported versions and connector permissions, then retest.
5. **Security risk review:** decide whether the organization should use PHS additionally as a backup for PTA and record regulatory/security approval, rather than asserting that such a fallback automatically activates.

### 03D. Rollback / evidence

Password authentication changes alter the tenant sign-in design and can interrupt access. In Tenant A only, back out an unapproved authentication-method change using the supported Connect wizard after confirming a functioning alternate method and emergency access. Record the password-change time but **never the actual password**.

- [ ] `LAB-03-01-signin-method.png`
- [ ] `LAB-03-02-psh-successful-signin.png`
- [ ] `LAB-03-03-signin-logs.png`
- [ ] `LAB-03-04-auth-method-decision.md`

> **Architect message:** PHS is a resilience and dependency decision as much as an authentication feature. **Evangelist narrative:** “Move sign-in validation to the cloud while maintaining clear ownership of the user's password lifecycle.”

---

# 🧪 LAB 04 | Implement and Manage Pass-through Authentication

**Difficulty:** Advanced / Authentication Architect  
**Sources:** [R07], [R08]  
**Fictional change:** `CHG-NMHFS-HYB-004` | Owner: Priya | Approver: Rohan

### 04A. Scenario and isolation decision

A fictional regulated business unit requires password validation directly against AD DS. PTA requires Microsoft Entra to rely on an available on-premises authentication agent and domain controller [R07]. To avoid rewriting the sign-in behavior for Lab 03 mid-test, use a **dedicated throwaway Tenant A authentication-method exercise window**, after documenting PHS results and approved backout, or clone a **separate PTA tenant/forest**. **Never run competing authentication experiments on shared production users.**

### 04B. Execution manual

1. Authorize a maintenance window; capture the existing Tenant A sign-in method, Connect configuration and emergency sign-in test.
2. Build two additional **lab member servers for PTA** (`PTA-A1`, `PTA-A2`) in Forest A, not domain controllers; patch and harden both as Tier 0-equivalent assets [R08].
3. Verify outbound connectivity requirements for authentication agent, plus timely access to a healthy DC. Do not open inbound internet ports to the agents.
4. On SYNC-A run the Microsoft Entra Connect wizard → **Configure → Change user sign-in → Next** and authenticate with delegated cloud account.
5. Choose **Pass-through Authentication**; leave Seamless SSO as a separately approved Lab 05 option. Continue wizard; **Configure** and finish.
6. Open **Entra ID → Entra Connect → Connect sync → Pass-through Authentication** (or current documented PTA agent blade), and confirm the first available registered agent [R07].
7. For redundancy, download the standalone **Microsoft Entra Authentication Agent** from the official PTA blade [R07]. Obtain installer only from Microsoft.
8. Sign in as authorized local administrator on `PTA-A1`, run the standalone agent installer, approve terms, complete cloud-admin registration, and confirm agent service runs. Repeat on `PTA-A2`.
9. Refresh the portal PTA agents list. Record **at least two additional** independently hosted healthy agents and verify no unauthorized agent is registered. Never store administrator credentials in a script or log.
10. On a private test browser outside Seamless SSO context, sign in as the synchronized pilot user. Confirm successful AD password validation and any Conditional Access challenge.
11. Conduct a **lab-only HA test**: identify the exact installed agent service names on both servers using `Get-Service`; stop the service on `PTA-A1`, verify `PTA-A2` remains available, perform one authorized test sign-in, then restart `PTA-A1` service.
12. Repeat controlled failure with `PTA-A2` while ensuring another agent is online. Verify service restoration and current agent list.
13. Record sign-in logs, PTA agent reachability, AD DC availability and any exported operational logs appropriate for trusted administrators.
14. Review Microsoft Entra Smart Lockout and related protections via official documentation. Test only safe invalid-password cases and do not flood agents.

### 04C. Validation / troubleshooting

- **Positive:** Valid password works when `PTA-A1` is offline but `PTA-A2` is healthy.
- **Negative:** Invalid password rejected, and on-premises lockout behavior is accounted for.
- **Negative architecture case:** If all agents (or their AD connectivity) are unreachable, expect authentication dependency to fail; **do not** interpret PHS enabled for sync as an automatic sign-in failover.
- **Troubleshooting:** Agent not listed → inspect registration, proxy/TLS endpoints, agent service, clock, tenant targeting. Failed validation → inspect AD password/account state, DC reachability and authorized user UPN.

### 04D. Rollback / evidence

Restore agent services before leaving lab. To revert to PHS, perform a controlled approved **Change user sign-in** operation and test during the support window; only then remove surplus throwaway agents via documented procedures. Preserve evidence for root-cause review.

- [ ] `LAB-04-01-pta-selection.png`
- [ ] `LAB-04-02-agent-redundancy.png`
- [ ] `LAB-04-03-controlled-failover.md`
- [ ] `LAB-04-04-signin-logs.png`

> **Architect message:** PTA places password checks in AD DS and the agent tier is part of the trusted identity perimeter. **Evangelist narrative:** “Cloud presentation of sign-in does not mean cloud independence.”

---

# 🧪 LAB 05 | Implement and Manage Seamless Single Sign-on

**Difficulty:** Advanced / Kerberos and Endpoint Architect  
**Sources:** [R09], [R10]  
**Fictional change:** `CHG-NMHFS-HYB-005` | Owner: Rohan | Approver: Asha

### 05A. Scenario

Older domain-joined clinic workstations repeatedly prompt for credentials while on company networks. NMHFS pilots **Seamless SSO** with PHS or PTA. Modern Microsoft Entra joined / hybrid joined devices can instead benefit from Primary Refresh Token sign-in experiences; do not treat Seamless SSO as universal for all device types [R09].

### 05B. Execution manual

1. Verify Lab 03 PHS or Lab 04 PTA is functional and an authorized domain-joined lab test workstation can contact a lab DC.
2. On SYNC-A, open **Microsoft Entra Connect → Configure → Change user sign-in**; choose your approved PHS/PTA mode and **Enable single sign-on** per [R09].
3. Provide authorized **domain administrator** credentials for the configured forest when prompted for Seamless SSO account setup; complete wizard configuration.
4. Confirm the Directory creates/uses the **`AZUREADSSOACC`** Kerberos computer account as documented. **Do not change the password manually** or place this highly sensitive account in a general-purpose OU policy without review.
5. On the lab workstation, open Internet Options via Windows search → **Security → Local intranet → Sites → Advanced**. Add the trusted Microsoft authentication endpoint documented in [R09] to the intranet zone via approved GPO for a managed enterprise rollout; use the current documented URLs rather than guesses.
6. Confirm **Local intranet → Custom level → User Authentication → Automatic logon only in Intranet zone** consistent with the official quickstart [R09]. For production, deploy browser settings centrally via GPO/Intune and test browser-specific behavior.
7. Sign in to Windows as Aditi using the corporate lab account; on the domain-joined workstation, navigate to `https://myapps.microsoft.com` in a supported browser and observe whether an unnecessary password prompt is removed.
8. On an off-domain/unmanaged workstation, repeat with a private session; **do not** expect Seamless SSO behavior on all unmanaged devices.
9. In **Entra ID → Monitoring & health → Sign-in logs**, correlate Aditi's test login with user, device, application and outcome; consider existing Primary Refresh Token sessions/credentials when evaluating results.
10. On a domain-joined admin machine, check the Kerberos SSO account's age and operational owner using ADUC/PowerShell with approved access; do not read/export sensitive keys.
11. Review and schedule the **`AZUREADSSOACC` Kerberos key rollover** procedure from [R10] using the supported Microsoft Entra Connect SSO module and an approved change ticket. Do **not** improvise a direct `Set-ADAccountPassword` reset; follow Microsoft-supported procedure and capture successful rollover evidence.
12. Publish workstation/browser exclusions and service-health dependency in the CAB runbook.

### 05C. Tests / failures

- **Positive:** Domain workstation on corporate lab network gets supported silent sign-in without unnecessary password reentry.
- **Negative:** Off-network device may prompt for credentials: expected, not inherently a fault.
- **Failure triage:** Check intranet zone, DNS/DC availability, Kerberos tickets, accurate time, endpoint allowlists, UPN, browser session and whether PRT is dominating the sign-in experience.
- **Key compromise scenario:** Follow documented SSO key rollover and incident-response process; do not paste Kerberos keys into evidence.

### 05D. Rollback / evidence

Remove only *temporary test browser settings* and revert intentional lab changes using approved configuration. Disable Seamless SSO via supported wizard only after assessing other pilot users and ensuring alternate sign-in works.

- [ ] `LAB-05-01-sso-config.png`
- [ ] `LAB-05-02-domain-joined-result.png`
- [ ] `LAB-05-03-off-network-test.md`
- [ ] `LAB-05-04-key-rotation-runbook.md`

> **Architect message:** Silent sign-in is a device/network-context feature with Kerberos key-management obligations. **Evangelist narrative:** “Good experience and strong security are compatible when the trust boundary is explicit.”

---

# 🧪 LAB 06 | Migrate from AD FS to Modern Authentication and Authorization

**Difficulty:** Expert / Migration and Security Architect  
**Sources:** [R11], [R12], [R17], [R18]  
**Fictional change:** `CHG-NMHFS-HYB-006` | Owners: Rohan/Charlotte | CAB approver: Vivek

> [!CAUTION]
> This lab **cannot execute its cutover steps unless you already own an isolated, functioning AD FS federation configuration** in Tenant C and own the domain. Never attempt to federate or convert a real tenant merely to satisfy a portfolio exercise. This lab specifies the *full conditional procedure* and marks missing federation prerequisites as **BLOCKED**, not completed.

### 06A. Scenario

NMHFS inherited a federated Microsoft 365 login domain plus AD FS relying parties for FinanceHub. The architects must separate **domain authentication migration** from **application claims migration**. Migration should preserve user availability, replace AD FS controls with modern Entra Conditional Access/MFA and decommission federation only after parity [R11][R17].

### 06B. Preflight and discovery manual

1. Verify Tenant C has a **real cloud-verified domain** and is deliberately configured as federated with a functioning FQDN, certificates, AD FS relying party trust and WAP. If not, record `BLOCKED: no isolated federation tenant` and proceed only with the tabletop assessment.
2. Validate test users can authenticate **through AD FS** to a nonclinical test application and Microsoft 365; record pre-migration sign-in path and redirects.
3. Inventory relying parties from the **AD FS Management console → Trust Relationships → Relying Party Trusts** (label may vary by OS); record endpoint, protocol, claim rules, certificates, MFA and authorization rules for each.
4. Back up the AD FS farm using the supported **AD FS Rapid Restore Tool** and export the **Microsoft Office 365 Identity Platform** relying party settings to secure internal storage [R11]. Do not upload exports with sensitive claim/policy data.
5. Run read-only cmdlets on an authorized AD FS server:

```powershell
Import-Module ADFS
Get-AdfsRelyingPartyTrust |
 Select-Object Name,Identifier,Enabled |
 Export-Csv 'C:\Temp\NMHFS-ADFS-RelyingParties.csv' -NoTypeInformation
```

6. On an authorized admin workstation with Microsoft Graph PowerShell:

```powershell
Connect-MgGraph -Scopes 'Domain.Read.All'
# Replace only with a verified domain managed by Tenant C.
Get-MgDomainFederationConfiguration -DomainId '<verified-lab-domain>' |
  Select-Object DisplayName,IssuerUri,PassiveSignInUri
```

7. Inventory AD FS claim transformations that must map to **Entra application claims**, and MFA policies that must map to **Microsoft Entra Conditional Access**. Define test cases before making any cutover.

### 06C. Prepare managed authentication and staged rollout

1. Ensure SYNC-C (Connect Sync) is healthy and test users exist in Tenant C with consistent source-anchor/UPN identities.
2. On SYNC-C open **Microsoft Entra Connect** → **Configure → Change user sign-in**; enable and validate **PHS** as candidate managed authentication method using Lab 03. A PTA design, if approved, requires Lab 04 agent-readiness checks.
3. Identify an ordinary **cloud security group** containing only selected federated-lab pilot users, e.g., `SG-NMHFS-ADFS-Migration-Pilot`; explicitly exclude lone global admin, break-glass and untested production accounts.
4. In Entra admin center, navigate to **Entra ID → Entra Connect → Connect sync → Staged rollout** (use current documented navigation if relabeled) [R12].
5. Enable **Staged rollout for managed user sign-in** using the corresponding **PHS** (or approved PTA) mode. Select **Manage groups** and choose `SG-NMHFS-ADFS-Migration-Pilot`.
6. Ensure legacy AD FS remains functional for nonpilot users; staged rollout is a **temporary test mechanism**, not permanent target architecture [R12].
7. With an isolated private browser, sign in as a **pilot** to a Microsoft 365 app; record whether authentication is managed by Entra and whether MFA/Conditional Access applies.
8. Sign in as a distinct **nonpilot** federated account; verify AD FS still handles its sign-in as expected.
9. Review **Entra ID → Monitoring & health → Sign-in logs** and any monitoring available for AD FS. Document interactive, browser, non-browser and mobile experiences where applicable.
10. Validate user experience for password reset, sign-in risk, device-bound access, legacy protocols and privileged workflows. Treat feature gaps as a no-go, not as acceptable unreviewed regressions.

### 06D. Application relying-party migration

1. Choose **FinanceHub-Lab**, a fictional **nonproduction** SAML app; do not replace actual patient or finance endpoints.
2. Read the current AD FS relying-party claim issuance and identifier rules. Inventory **Entity ID, Reply URL/ACS, sign-out URL, NameID format, signing certificate and claims**.
3. In **Entra admin center → Entra ID → Enterprise applications → New application**, create a **non-gallery** enterprise application for the lab SAML service provider [R17].
4. Open the new app → **Single sign-on → SAML**; enter the app's verified lab **Identifier (Entity ID)** and **Reply URL** supplied by the service provider.
5. Configure **Attributes & Claims** by comparing required AD FS claim names/values; map only available authoritative attributes. Verify transformations with lab accounts.
6. Obtain the Entra SAML signing certificate/metadata via the portal and configure the **lab app's SAML SP** to trust Entra, per the app vendor's specific integration procedure. Do not claim a functional end-to-end SAML sign-in without a running SP.
7. Assign `SG-NMHFS-ADFS-Migration-Pilot` as allowed users; test *one assigned account* and *one unauthorized account* for deny behavior.
8. Apply a pilot Conditional Access policy **in report-only initially** where supported; evaluate result and then enable with exclusions for centrally protected emergency accounts and a documented rollback.
9. Compare SAML claims and role authorization parity against AD FS test log entries; fix the application or mapping before production-style cutover.

### 06E. Domain-wide cutover (conditional gated change)

**Do not do this as a speculative lab action on a shared tenant.** When and only when every condition below passes:

- [ ] Valid federated test domain and known rollback ownership.
- [ ] Healthy PHS/PTA for all scoped users and tested sign-ins.
- [ ] Approved CAB plan, communications and service-desk staffing.
- [ ] AD FS, WAP, certificate, relying-party and claim backups secured.
- [ ] Unsupported/exception-dependent federation features have documented alternatives.
- [ ] All critical relying parties migrated or explicitly retained with supported boundaries.

**Execution on Tenant C only:**

1. Record T0 configuration and saved federation settings; validate break-glass account sign-in.
2. In the supported **Microsoft Entra Connect wizard / domain migration process described by [R11]**, switch / convert the verified federated lab domain to **managed authentication** after prework; do not invent Microsoft Graph write commands or use undocumented federation-setting mutations.
3. Validate cloud identity sign-in for the pilot and nonpilot test users, plus MFA, Conditional Access and audit logs.
4. Test non-browser sign-in, authorized application access and *negative* access to an unassigned app; compare claims and token details.
5. Observe agreed monitoring interval and complete CAB acceptance. If failures arise, use Microsoft's documented federation recovery approach with preserved configuration, **not manual domain metadata edits**.
6. After successful cutover, disable staged rollout pilot configuration as no longer necessary; remove stale agent/federation dependencies **only after** documenting a separate decommission change.
7. For strong auth previously based on AD FS certificates, evaluate **Microsoft Entra certificate-based authentication** and its own pilot prerequisites rather than assuming password migration covers all staff [R18].

### 06F. Adversarial tests / rollback / evidence

- **Negative:** User outside staged rollout should continue federation during the trial.
- **Negative:** App user with correct password but no app assignment must be denied.
- **Negative:** Missing required SAML claim should produce an app authorization failure; resolve mapping rather than broadly enabling access.
- **Resilience:** AD FS availability is evaluated *only during the isolated migration window*. Never deliberately take down production AD FS.
- **Rollback:** stop the rollout, remove pilot assignment if necessary, verify original AD FS sign-in for affected testing users, then use supported documented restoration for any **completed** federated-to-managed cutover with CAB control.

- [ ] `LAB-06-01-federation-inventory.md`
- [ ] `LAB-06-02-staged-rollout.png`
- [ ] `LAB-06-03-pilot-nonpilot-signin.md`
- [ ] `LAB-06-04-saml-claim-parity.md`
- [ ] `LAB-06-05-cutover-gates-and-outcome.md`

> **Architect message:** Deploying PHS is not itself an AD FS migration. Domain authentication, claims authorization and applications are separate workstreams. **Evangelist narrative:** “Do not remove a bridge until every traveler has an alternate safe crossing.”

---

# 🧪 LAB 07 | Implement and Manage Microsoft Entra Connect Health

**Difficulty:** Advanced / Operations and Detection Architect  
**Sources:** [R13], [R14], [R19]  
**Fictional change:** `CHG-NMHFS-HYB-007` | Owners: Omar/Charlotte | Approver: Asha

### 07A. Scenario

NMHFS's SOC finds out about sync failures only when users open tickets. The goal is an observable **Connect Sync + AD DS** hybrid dependency chain and, if Lab 06's AD FS environment is actually deployed, **AD FS** monitoring. Connect Health requires the appropriate Entra P1/P2 licensing and agent registration [R13].

### 07B. Execution manual

1. Confirm license entitlement and required quantity against [R13] before registering each server. Ensure `SYNC-A`, `DC-A` and if present `ADFS-C`/`WAP-C` are supported OS versions, reachable from cloud endpoints and have TLS 1.2 configured.
2. In Entra admin center, navigate to **Entra ID → Entra Connect → Connect Health** (or current service health navigation); confirm operator permissions and available health panes.
3. On SYNC-A, determine whether the **Connect Health for Sync agent** was installed as part of Connect Sync setup; obtain its service and version using **Settings → Apps / Programs and Features**, and confirm its registration and heartbeat per [R13].
4. If missing, download the **official Microsoft Entra Connect Health Sync agent** from the precise Microsoft Learn/portal link [R13] and install on SYNC-A with authorized cloud-role registration credentials.
5. If manually registering is required, follow the supported PowerShell/agent registration instructions on [R13]; **do not invent registration cmdlets**. Confirm the newly registered Sync server appears within the Connect Health service.
6. Open **Connect Health → Sync services**; choose SYNC-A and inspect **server health, alerts, synchronization errors, object-level errors and data freshness** [R14].
7. On DC-A, download and install **Connect Health for AD DS agent** according to [R13]. Complete required registration using supported procedure; repeat only for lab DCs with license coverage.
8. In **Connect Health → AD DS services**, choose Forest A; inspect DC health, replication details and available charts for LDAP, NTLM and Kerberos [R19].
9. If Lab 06's AD FS farm exists, deploy corresponding **Connect Health for AD FS** agents on the **AD FS** and **WAP** server as documented in [R13]; otherwise clearly record AD FS monitoring as **NOT APPLICABLE**.
10. Open **Connect Health → Alerts / Notification settings**; configure a **fictional lab operations mailbox** as a notification recipient and save as documented. Avoid sending alerts to real stakeholders without consent.
11. Save a baseline evidence record: server names, registration, last data freshness, current alerts and synchronization success, with tenant identifiers redacted.
12. Produce one harmless, reversible **attribute sync change** on Aditi and watch Connect Health sync visibility alongside the Connector Operations tab. Do not assume every sync detail becomes visible instantly.
13. Use a *lab-only*, controlled maintenance window to stop the supported SYNC-A synchronization service or loss-of-connectivity test **only if the official diagnostic procedure and recovery path are known**. Prefer a tabletop simulation if not. Observe resulting alert/data delay; restore service/connectivity and verify healthy recovery.
14. For an AD DS replication exercise, do **not** corrupt DNS or isolate a production DC; instead inspect existing read-only `repadmin /replsummary` output and compare it with the portal's replication status.
15. In SOC runbook, define incident severity and owner for **agent stale**, **sync error**, **AD replication unhealthy**, and **AD FS proxy failure**; link to escalation and resolution verification.

### 07C. Read-only diagnostics

```powershell
# Run on an authorized domain-joined admin machine.
repadmin /replsummary
# Run on the Connect Sync server.
Import-Module ADSync
Get-ADSyncScheduler | Select-Object SyncCycleEnabled,NextSyncCycleStartTimeInUTC
# Discover actual installed health-related services without guessing names.
Get-Service | Where-Object DisplayName -Match 'Entra|Azure AD|Connect Health' |
 Select-Object DisplayName,Status,Name
```

### 07D. Verification and response playbook

| Alert category | Analyst validates | Remediation owner | Closure evidence |
|---|---|---|---|
| Sync processing issue | Last run, operations, object errors, scope | Hybrid identity engineer | Successful import, sync, export and object parity |
| Failed Connect Health upload | Agent registration, proxy/TLS, service status | Systems team | Restored data freshness |
| AD replication issue | `repadmin`, DNS, site reachability, DC logs | AD administrator | Healthy replication dashboard |
| AD FS anomaly (when present) | Farm, WAP, certs, usage and alerts | Federation team | Successful pilot auth and clean health report |

**Troubleshooting:** No server listed → agent registration/license/permissions; stale graph → proxy/firewall/telemetry service; no custom-sync errors uploaded → inspect Connect Health monitoring limitations and settings [R14].

### 07E. Rollback / evidence

Restore any stopped lab services after the simulation, clear test alerting contacts and return notification configuration to its approved state. Only unregister an agent if the lab genuinely decommissions the server and licenses/monitoring impact has been reviewed.

- [ ] `LAB-07-01-registered-services.png`
- [ ] `LAB-07-02-sync-alerts.png`
- [ ] `LAB-07-03-ad-ds-replication.png`
- [ ] `LAB-07-04-soc-runbook.md`

> **Architect message:** Monitoring must cover identity dependencies, not only sign-in successes. **Evangelist narrative:** “Availability is a security control when a patient or customer cannot wait for the service desk.”

---

# 5. 🚨 Enterprise Adversarial Capstone

## Capstone: “The Invisible Identity Drift”

**Fictional event:** During an acquisition, an engineer proposes moving an active OU from Connect Sync to Cloud Sync; simultaneously the AD FS farm has an expiring certificate and a PTA agent drops from service. The SOC sees inconsistent identity observations.

### Phase 1 | Discovery and containment

1. Open CAB bridge, record issue ownership and protect **cloud-only emergency accounts**.
2. Query active sync configurations in both tenants; identify whether any **same-tenant/same-object overlap** exists.
3. Stop the **proposed scope removal** until reference links and hard-match/source-anchor checks are approved [R04].
4. Review Connect Health alert/data freshness plus Entra sign-in logs without changing live configuration.
5. Classify each issue separately: **provisioning authority**, **authentication routing**, **AD FS certificate/trust**, **telemetry**.

### Phase 2 | Architect response

- **Provisioning path:** keep existing ownership, compare expected and actual objects, use documented guided/pilot migration path only after go/no-go.
- **Authentication path:** restore PTA agent redundancy on designated tenant; confirm whether its current sign-in is PTA or PHS rather than assuming automatic fallback.
- **Federation path:** preserve AD FS relying-party and domain settings; validate managed pilot and application claims individually before CAB cutover.
- **Monitoring path:** review Connect Health and domain controller diagnostics; assign clear incident owner per dependency.

### Phase 3 | Evidence and executive acceptance

| Gate | Required proof | Pass/fail |
|---|---|---|
| Identity continuity | User and group object parity; no unexpected deletes | ☐ |
| Authentication | Test users can sign in via intended method | ☐ |
| Authorization | Unassigned application user denied | ☐ |
| Federation migration | Both pilot and post-cutover routes verified where executed | ☐ |
| Agent resilience | PTA recovery and Cloud Sync agent health evidenced | ☐ |
| Observability | Alerts, diagnostics, corrective actions logged | ☐ |
| Change governance | CAB signature and approved backout plan | ☐ |

### Capstone presentation structure

1. **Opening (business):** patient-care access and regulatory assurance.
2. **Architecture (technology):** multiple identity planes and the authority boundary.
3. **Threat modeling (security):** stale objects, incorrect hard match, on-prem authentication outage, federation claim drift.
4. **Implementation (operations):** gated migration, failure recovery and monitoring.
5. **Results (governance):** produce test evidence, deviations and residual risk. **Never assert successful execution without screenshots/logs.**

---

# 6. 📂 Evidence Registry and Assessment Rubric

| Evidence ID | What the evaluator should see | Verification rule |
|---|---|---|
| E01 | Connect Sync OU scope / operations | Only approved lab users flow |
| E02 | Source anchor and identity continuity | No duplicate/cloud takeover |
| E03 | Cloud Sync agent/gMSA/filters | Tenant B only, excluded user absent |
| E04 | PHS change and cloud sign-in | Correct user + timestamp + auth path |
| E05 | PTA agents and failover | At least one remaining healthy agent |
| E06 | Seamless SSO in/out of trusted context | Different expected behavior explained |
| E07 | AD FS inventory, staged rollout and app claims | Pilot/nonpilot and authorization tests |
| E08 | Connect Health Sync/AD DS views | Data freshness and operational alerts |
| E09 | CAB risk register and backout | Approval, blast radius, decision log |

### Lab completion worksheet

For each Lab **01 to 07**, create `evidence/LAB-XX-runlog.md`:

```markdown
# Lab XX - Execution Record
- Change ticket:
- Operator / reviewer:
- Tenant alias (never publish tenant ID):
- Forest / OU scope:
- Prerequisite check: PASS / FAIL
- Actions performed (timestamp + step #):
- Positive test: PASS / FAIL / NOT RUN
- Negative test: PASS / FAIL / NOT RUN
- Rollback tested: YES / NO / NOT APPLICABLE
- Screenshots (redacted):
- Root cause of deviations:
- Security impact / residual risk:
- Reviewer sign-off:
```

**Self-evaluation (suggested, not an exam grading rule):**

- **30%** step execution and correct configuration
- **20%** security design, identity matching and least privilege
- **20%** validation, failure injection and recovery
- **15%** monitoring, evidence and change governance
- **15%** executive/evangelist narrative quality

**Result interpretation:** 90–100 = architect demonstration ready; 75–89 = revisit failed conditions; below 75 = incomplete. This is a **portfolio rubric**, not Microsoft exam scoring.

---

# 7. 🎤 Architect and Evangelist Interview Bank

**Q1. Why should synchronization technology and authentication technology be selected separately?**  
**Model answer:** Synchronization governs the cloud directory's identity and attribute lifecycle; authentication controls how a user's credentials are checked at sign-in. Cloud Sync/Connect Sync and PHS/PTA/federation address different concerns. Capture both as separate architectural decisions [R05][R07].

**Q2. Why not simply move an OU out of Connect Sync scope while Cloud Sync provisions the same users?**  
**Model answer:** Removing it can remove reference objects and lead to unintended group membership changes. Follow Microsoft migration guidance and validate object matching/source anchors before switching authority [R04].

**Q3. Which method reduces dependency on a live AD domain controller to authenticate every cloud sign-in?**  
**Model answer:** PHS enables cloud authentication by using a separately processed hash representation; PTA validates credentials against on-prem AD through agents [R05][R07].

**Q4. What is the actual resilience boundary for PTA?**  
**Model answer:** Agent count alone is not enough. Validate independent hosts, outbound connectivity, the AD authentication path, DC reachability, privileged host hardening and recovery [R07][R08].

**Q5. Is Seamless SSO a substitute for device registration or Microsoft Entra PRT?**  
**Model answer:** No. Treat corporate network Kerberos SSO and modern device/PRT-based SSO as separate experiences; validate browser, device state and network conditions [R09].

**Q6. How do you migrate AD FS without losing an application's authorization semantics?**  
**Model answer:** Inventory relying-party claims and group/app control; pilot cloud sign-in first; move and test each application's SAML/claims; stage the domain cutover; preserve rollback and decommission the farm only after proof [R11][R17].

**Q7. What are the most important Connect Health signals?**  
**Model answer:** Service registration and data freshness, synchronization errors and latency, DC replication state, and AD FS health when applicable. A stale alert pipeline can mask a real identity outage [R13][R14][R19].

**Q8. Explain this engagement to a CEO without protocol terminology.**  
**Model answer:** “Every employee should have one trustworthy digital identity, any change to access should be deliberate and auditable, and a failure in the office data center should not unintentionally lock out the whole organization. We demonstrate that with controlled pilots and failure tests.”

**Q9. What is the role of Microsoft Defender for Identity and Microsoft Sentinel in this design?**  
**Model answer:** Extend beyond provisioning-path reliability: detect suspicious on-prem identity activity and correlate relevant security signals in SOC workflows where licensed. Do not mistake identity threat detection for a replacement for sync health [R20].

**Q10. When is it appropriate to postpone an AD FS shutdown?**  
**Model answer:** If the application claims, authentication patterns, smart-card/certificate requirements, partner integrations or rollback path have not been validated, preserve the existing farm until they have [R11][R18].

---

# 8. 🧹 Cleanup and Rollback Strategy

1. Export and review all seven lab runlogs before clearing any changes.
2. Restore originally modified test AD attributes and verify synchronization converges.
3. Do not remove sync scope or switch sync engines while same-tenant object ownership is unclear [R04].
4. In Tenant B, disable the isolated Cloud Sync configuration **using the official portal**; inspect deprovisioning effect and do not blindly delete live objects.
5. In Tenant A, document and restore the approved PHS/PTA/Seamless SSO sign-in baseline; verify test sign-in and break-glass access.
6. In Tenant C, retain existing AD FS configuration if cutover was not explicitly approved, and retain backups until decommission sign-off.
7. Remove test Conditional Access policies, unused app assignments and notification addresses after recording evidence.
8. Remove aged experimental agents with supported uninstall steps only after health coverage and license implications are understood.
9. Never publish certificates, keys, passwords, full tenant IDs or real user details to the GitHub repository.
10. Record `CLEANUP-STATUS: COMPLETE / PARTIAL / BLOCKED` per tenant, with reviewer signature.

---

# 9. 📁 Suggested Repository Structure

```text
SC300-Hybrid-Identity-Architect-Evangelist/
├── README.md
├── assets/
│   ├── overview-architecture.png          # optional self-authored diagram
│   └── sanitized-network-map.png
├── evidence/
│   ├── LAB-01-runlog.md
│   ├── LAB-02-runlog.md
│   ├── LAB-03-runlog.md
│   ├── LAB-04-runlog.md
│   ├── LAB-05-runlog.md
│   ├── LAB-06-runlog.md
│   ├── LAB-07-runlog.md
│   └── capstone-results.md
├── governance/
│   ├── change-approvals.md
│   ├── source-anchor-inventory-REDACTED.md
│   ├── authentication-cutover-checklist.md
│   └── rollback-and-incident-response.md
└── presentations/
    └── speaker-notes.md
```

---

# 10. 📚 Official Microsoft References

All URLs below point to Microsoft Learn. They are implementation references and the authoritative location to review current revisions. The user-requested SC-300 mapping is **October 28, 2026**; later changes to Microsoft documentation may not precisely match that snapshot.

| Ref | Microsoft primary documentation | Main lab |
|---|---|---|
| R01 | [Entra Connect installation roadmap](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-roadmap) | 01 |
| R02 | [Custom install Microsoft Entra Connect](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-custom) | 01, 03 |
| R03 | [Configure Cloud Sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-to-configure) and [Install provisioning agent](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-to-install) | 02 |
| R04 | [Piloting Connect Sync to Cloud Sync migration](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/tutorial-pilot-aadc-aadccp) | 02, capstone |
| R05 | [Implement password hash synchronization](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-password-hash-synchronization) | 03 |
| R06 | [Single-forest PHS tutorial](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/tutorial-password-hash-sync) | 03 |
| R07 | [PTA quickstart](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-pta-quick-start) / [How PTA works](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-pta-how-it-works) | 04 |
| R08 | [PTA security deep dive](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-pta-security-deep-dive) | 04 |
| R09 | [Seamless SSO quickstart](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sso-quick-start) | 05 |
| R10 | [Seamless SSO Kerberos key rollover guidance](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sso-faq) | 05 |
| R11 | [Migrate from federation to cloud authentication](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/migrate-from-federation-to-cloud-authentication) | 06 |
| R12 | [Migration via staged rollout](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-staged-rollout) | 06 |
| R13 | [Install Connect Health agents](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-health-agent-install) | 07 |
| R14 | [Monitor Connect Sync with Connect Health](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-health-sync) | 07 |
| R15 | [Connect Sync scheduler](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sync-feature-scheduler) | 01, 03, 07 |
| R16 | [Changing default Connect Sync configuration](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sync-best-practices-changing-default-configuration) | 01 |
| R17 | [Application and authentication migration best practices](https://learn.microsoft.com/en-us/entra/architecture/migration-best-practices) | 06 |
| R18 | [Migrate federation to Microsoft Entra certificate-based authentication](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-certificate-based-authentication-migration) | 06 |
| R19 | [Connect Health for AD DS](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-health-adds) | 07 |
| R20 | [Microsoft Defender for Identity information](https://learn.microsoft.com/en-us/defender-for-identity/what-is) | Security enrichment |

---

## ✅ Final Portfolio Completion Checklist

- [ ] Exactly **seven** lab manuals, one per requested technical area
- [ ] Cloud Sync and Connect Sync isolated, with no accidental dual ownership
- [ ] PHS and PTA methods independently validated and documented
- [ ] Seamless SSO corporate-context positive/negative tests
- [ ] AD FS staged pilot, SAML claims parity and optional gated cutover
- [ ] Connect Health registration, data freshness and incident response
- [ ] Screenshots/logs attached only **after real execution**, with secrets removed
- [ ] Architect-level design review complete
- [ ] Evangelist talk and Q&A rehearsed
- [ ] Cleanup or open blockers recorded clearly

**Author / portfolio owner:** Megh Nath Manjhi  
**Career objective:** Microsoft Security Architect | SC-300 | SC-100 progression | Security Evangelist  
**Disclaimer:** Entire company and scenarios are fictional. The procedural guide does not imply any action was executed in a Microsoft tenant.
