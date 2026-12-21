# 🛡️ SC-300 | Global Secure Access: Zero Trust Security Service Edge

> **Microsoft Security Architect • Identity & Access Administrator • Security Evangelist**  
> **Advanced end-to-end hands-on lab manual | Fictional multinational enterprise | Microsoft Entra security**

![SC-300](https://img.shields.io/badge/Exam-SC--300-0078D4) ![SC-100](https://img.shields.io/badge/Architect-SC--100-512BD4) ![Evangelist](https://img.shields.io/badge/Portfolio-Security%20Evangelist-00875A) ![Status](https://img.shields.io/badge/Lab%20Status-Evidence%20Pending-orange)

| Document Control | Description |
|---|---|
| Main topic | **Implement authentication and access management (20–25%)** |
| Technical module | **Implement Global Secure Access** |
| Examination | **SC-300: Microsoft Identity and Access Administrator** |
| Reference baseline | **Skills measured as of October 28, 2026** |
| Focus | Microsoft Entra Global Secure Access, Private Access, Internet Access, Microsoft 365 traffic |
| Audience | Security architects, SSE/ZTNA engineers, identity administrators, SOC investigators, security evangelists |
| Organization | **Northstar Meridian Health & Financial Services (NMHFS)**, entirely fictional |
| Hands-on coverage | **4 comprehensive labs**, one for each requested action |
| Evidence | Screenshot and operational proof placeholders; no lab execution claimed |
| Methodology | Design → build → configure → test → troubleshoot → govern → rollback |

> **Scope note:** The specified SC-300 October 28, 2026 outline lists these four Global Secure Access objectives under **Implement authentication and access management (20–25%)**. The guide also includes a differing 25–30% summary descriptor elsewhere, so this file preserves the requested objective heading rather than silently changing it. [R01] Features and UI may have been updated since the exam baseline; check live Microsoft documentation before production changes.

---

## 📑 Table of Contents

1. [Mission, Objectives, and Outcomes](#1--mission-objectives-and-outcomes)
2. [Fictional Enterprise Scenario](#2--fictional-enterprise-scenario)
3. [Enterprise Architecture and Threat Model](#3--enterprise-architecture-and-threat-model)
4. [Prerequisites and Common Environment Build](#4--prerequisites-and-common-environment-build)
5. [Lab 01: Deploy Global Secure Access Clients](#lab-01--deploy-global-secure-access-clients)
6. [Lab 02: Deploy and Manage Microsoft Entra Private Access](#lab-02--deploy-and-manage-microsoft-entra-private-access)
7. [Lab 03: Deploy and Manage Microsoft Entra Internet Access](#lab-03--deploy-and-manage-microsoft-entra-internet-access)
8. [Lab 04: Microsoft 365 Traffic Profile](#lab-04--deploy-and-manage-the-microsoft-365-traffic-profile)
9. [Enterprise Architecture and Incident Capstone](#5--advanced-enterprise-architecture-and-incident-capstone)
10. [Evidence Register and Test Matrix](#6--evidence-register-and-test-matrix)
11. [Architect and Evangelist Interview Bank](#7--architect-and-security-evangelist-interview-bank)
12. [Cleanup and Rollback](#8--cleanup-change-control-and-rollback)
13. [GitHub Repository Structure](#9--recommended-github-repository-structure)
14. [Official Microsoft References](#10--official-microsoft-references)

---

## 1. 🎯 Mission, Objectives and Outcomes

**Mission:** Migrate NMHFS from inconsistent VPN and siloed secure web gateway access to an integrated **identity-aware Security Service Edge (SSE)** operating model, while proving application segmentation, web access governance, Microsoft 365 routing, and end-to-end visibility. [R02][R03]

| Requested action | Enterprise problem | Architect outcome | Lab |
|---|---|---|---|
| Deploy Global Secure Access clients | Remote endpoints lack consistent traffic acquisition and health evidence | Managed, tested, reversible rollout of supported clients | 01 |
| Deploy/manage Microsoft Entra Private Access | Broad VPN routes expose unnecessary internal resources | App-specific ZTNA for sensitive research apps, least privilege and CA | 02 |
| Deploy/manage Microsoft Entra Internet Access | Unmanaged internet policies, poor shadow IT auditability | Scoped SWG forwarding, web filters, security profiles and monitoring | 03 |
| Deploy/manage Microsoft 365 traffic profile | Inconsistent Microsoft 365 forwarding and weak network-context validation | Optimized Microsoft traffic acquisition, user scope and evidence-backed CA design | 04 |

### Overall acceptance requirements

- [ ] Pilot device is supported, correctly joined, client installed and **health check** passes.
- [ ] Pilot workforce identity and device are assigned to the intended forwarding profile.
- [ ] Private web app is reachable by approved group and unavailable to a nonassigned control group.
- [ ] Internet block rule has an **observed**, justified policy result with permitted sites still functional.
- [ ] Microsoft 365 Microsoft traffic is captured by its **own profile**, not by Internet Access.
- [ ] Client diagnostics, Entra sign-in logs and GSA traffic logs support each conclusion.
- [ ] Emergency admin access, fallback connectivity and rollback are verified.
- [ ] Screenshots, test results, policy exports and case notes are sanitized before GitHub publication.

**Operational safety:** Never migrate a production VPN, disable network agents, manipulate enterprise TLS inspection, or block business-critical Microsoft endpoints without formal change, network-owner approval and rollback. All addresses, people, identities and resources below are **fictional lab constructs**.

---

## 2. 🏢 Fictional Enterprise Scenario

### 2.1 Northstar Meridian Health & Financial Services (NMHFS)

NMHFS (fictional) runs customer banking support, clinical trials, analytics and regulated health-data workflows across **Bengaluru, Paris and London**.

| Fictional person | Role / organization | Business process | Principal concern |
|---|---|---|---|
| **Asha Raman** | CISO, Bengaluru | Risk, compliance, cross-border data governance | Identity and network decisions not correlated |
| **Marc Dubois** | Principal IAM Architect, Paris | CA, RBAC, hybrid identities | Access rules vary with device and network |
| **Nisha Kapoor** | SOC Manager, Bengaluru | Incident triage, Microsoft Sentinel | Missing source/network evidence |
| **Oliver Price** | Network and Platform Lead, London | VPN, branch egress, application delivery | Overlapping routes, DNS and client conflicts |
| **Sophie Laurent** | Clinical researcher, Paris | Protected research portal | Needs browser access without full VPN |
| **Arun Mehta** | Finance operations analyst, Bengaluru | SharePoint and payments systems | Unauthorized access to unrelated private workloads |
| **Maya Iyer** | EUC and Helpdesk Lead | Intune rollout, support and recovery | Failed client rollouts create user lockout risk |

### 2.2 Technology estate: planned LAB ONLY

| Layer | Fictional implementation | Problem / design response |
|---|---|---|
| Lab tenant | `nmhfs-lab.onmicrosoft.com` (placeholder, not an owned domain) | Dedicated, licensed test tenant |
| Endpoint | `NMHFS-W11-PILOT` Windows 11, Entra joined, Intune enrolled if available | GSA client + diagnostics |
| Pilot group | `GRP-GSA-Pilot-Users` | Scopes assigned profiles and CA controls |
| Research app group | `GRP-GSA-Research-Users` | Only Sophie-equivalent test user |
| Control group | `GRP-GSA-Unauthorized` | Arun-equivalent nonmember |
| Private connector | `NMHFS-CONN-01` Windows Server 2022 VM in lab private network | Outbound connector to backend |
| Backend | `NMHFS-RESEARCH-WEB`, `research.nmhfs.internal`, TCP 443 | Isolated read-only test web app |
| Optional migration app | `NMHFS-QuickAccess-Pilot` | Temporary broad discovery, then segmented app |
| Microsoft 365 | Teams, Exchange Online, SharePoint, OneDrive | Microsoft traffic forwarding profile |
| Web validation target | A **test FQDN controlled by lab owner** | Do not block a real critical website just for a demonstration |
| Decision layer | Entra Conditional Access, group membership, optional Intune compliance | Identity context + endpoint posture |
| Detection | Global Secure Access monitoring/logs, Entra sign-in logs, optional Sentinel | Connected access investigation |

### 2.3 Fictional enterprise incidents

**INC-GSA-001:** A researcher can access an entire subnet through the legacy VPN, including finance resources she does not need.  
**INC-GSA-002:** A new researcher on a remote Windows laptop reports that GSA appears installed but network steering is inactive.  
**INC-GSA-003:** Internet filtering is inconsistent because alternate browser DNS and overlapping SWG policies interfere.  
**INC-GSA-004:** Security team assumes all Microsoft 365 traffic is covered by Internet Access, but Microsoft destinations are handled by a distinct profile and route priority. [R03][R15]

---

## 3. 🏗️ Enterprise Architecture and Threat Model

### 3.1 Target SSE topology

```mermaid
flowchart TB
  U[Remote workforce: India / France / UK] --> D[Managed Entra-joined Windows device]
  D --> G[Global Secure Access Client]
  G --> P{Traffic forwarding classification}
  P -->|Microsoft apps| M[Microsoft 365 traffic profile]
  P -->|Private FQDN/IP/port| PA[Private Access profile]
  P -->|Other internet| IA[Internet Access profile]
  M --> SSE[Microsoft Global Secure Access SSE]
  PA --> SSE
  IA --> SSE
  SSE -->|Eligible app access| C[Private network connector group]
  C --> WEB[Isolated clinical research web app]
  SSE -->|M365 services| MO[Exchange / SharePoint / Teams]
  SSE -->|SWG filtered traffic| WEB2[Approved public web destination]
  EN[Entra ID: users, groups, Conditional Access] -.-> SSE
  INT[Intune: device compliance optional] -.-> EN
  SSE --> LOG[GSA traffic / audit logs]
  LOG --> SOC[SOC / Optional Microsoft Sentinel]
```

### 3.2 Policy precedence and engineering implications

Traffic matching is evaluated in order **Microsoft traffic → Private Access → Internet Access**. Microsoft traffic marked **Bypass** does **not** automatically fall through to Internet Access. A **Quick Access** overlap with a more specific Private Access enterprise application is governed by the app's precedence, so assignment must be checked before segmentation. [R03][R06][R15]

```mermaid
flowchart TD
 A[Endpoint sends traffic] --> B{Matches Microsoft forwarding rule?}
 B -->|Yes Forward| C[Microsoft SSE profile]
 B -->|Yes Bypass| X[Direct/bypass network path]
 B -->|No| D{Matches per-app private segment?}
 D -->|Yes and authorized| E[Private Access via connector]
 D -->|Yes and unauthorized| F[Deny / policy fails]
 D -->|No| G{Matches Internet Access profile?}
 G -->|Yes| H[Internet SWG filtering and policy]
 G -->|No| I[Nonacquired direct traffic]
 C --> J[Logs and identity-aware investigation]
 E --> J
 F --> J
 H --> J
```

### 3.3 Enterprise security controls

| Risk | Control | Owner | Evidence |
|---|---|---|---|
| Endpoint client not connected | Client Health check, version and forwarding diagnostics | Maya | Health-check result and operational log |
| Connector unhealthy | Connector group monitoring, two-connector HA plan | Oliver | Connector status / app test |
| Accidental lateral access | Precise FQDN + TCP port app segments, direct group assignment | Marc | Authorized/unauthorized app tests |
| Poor onboarding | Report-only CA, targeted waves, helpdesk fallback | Maya | CA evaluation and change ticket |
| Unsafe web destination | Internet Access FQDN/category block + security profile | Nisha | Allowed/blocked log records |
| M365 traffic missed/misrouted | Microsoft traffic profile, rule inspection, client policy test | Oliver | Forwarded destination and workload function |
| Data leakage | Optional Microsoft Purview DLP/content policies with separately validated licensing and TLS prerequisites | Asha | DLP test only if capability provisioned |
| Invisible rule drift | GSA Audit and Traffic logs; optional Sentinel | Nisha | Change chronology and correlation |

---

## 4. ⚙️ Prerequisites and Common Environment Build

### 4.1 Role, license and platform gates

1. Secure an authorized lab **Microsoft Entra tenant**, onboarded to Global Secure Access. This requires product licensing/trial eligibility; separately verify the entitlements for **Microsoft traffic**, **Private Access** and **Internet Access**. [R02][R03]
2. Use **Global Secure Access Administrator** for forwarding/profile/client management, **Application Administrator** for connector/enterprise application tasks and profile assignment where required, and **Conditional Access Administrator** for CA policies. Prefer PIM activation where licensed. [R04][R05][R08]
3. Prepare a **64-bit Windows 11** lab client (or supported Windows 10) with **Entra join or hybrid join**, Entra user login and local admin rights for installation. Windows Arm needs its separate installer; registered-only devices have restricted coverage, so use joined/hybrid for this complete lab. [R04]
4. Prepare Windows Server **2016 or later** with network reachability to the **private app** and outbound access to Microsoft services for the connector; Windows Server 2022 is the fictional selection. [R05]
5. Ensure lab can resolve `research.nmhfs.internal` **from the connector network** to the actual private app. Choose a valid private DNS zone controlled by your lab, not a public domain in production.
6. Plan **no overlapping VPN/SWG tunnels** until coexistence impact is understood; identify browser DoH, QUIC, IPv6 limitations and endpoint bypass requirements with the official docs. [R08][R12]
7. Set up a **read-only test HTTPS app** on a dedicated VM; its success page should contain only `NMHFS Research Test Portal - Authorized Lab`, without health or payment data. Record the lab's **actual** IP/FQDN and service port.

### 4.2 Tenant activation and pilot groups

1. Sign in to `https://entra.microsoft.com` with an approved Global Administrator (or the role shown by your tenant's activation workflow).
2. Open **Global Secure Access > Get started**. If the tenant isn't activated, choose **Activate Global Secure Access in your tenant > Activate**. Do not attempt to reactivate an already-onboarded tenant. [R02]
3. Open **Entra ID > Groups > All groups > New group** and create these **Security** groups: `GRP-GSA-Pilot-Users`, `GRP-GSA-Research-Users`, `GRP-GSA-Unauthorized`.
4. Add Sophie-equivalent test user to **Pilot** and **Research**. Add Arun-equivalent user to **Pilot** and **Unauthorized**, **not Research**.
5. Confirm two high-assurance emergency admin accounts exist and can recover configuration access independently of the pilot, then explicitly omit them from new restrictive pilot CA policies.
6. Open **Global Secure Access > Connect > Traffic forwarding**; take a screenshot of all current profile states and assignments before modification.
7. Open **Entra ID > Conditional Access > Policies**; export or capture baseline before making changes.
8. Record the pilot device name, registered device ID, operating system and Windows user UPN. **Do not commit real UPNs/IDs to GitHub**.
9. Create a change record with pilot group, success criteria, helpdesk owner, emergency fallback and sign-off to enable profile routing.

### 4.3 Read-only diagnostics used across labs

Run this on the **lab Windows endpoint** in a normal command prompt and save only sanitized output:

```powershell
# Windows client checks; no universal policy mutation.
dsregcmd /status
Get-ComputerInfo | Select-Object OsName, OsVersion, OsArchitecture
Get-DnsClientServerAddress -AddressFamily IPv4 |
    Select-Object InterfaceAlias, ServerAddresses
```

**Check:** Entra join/PRT state, client compatibility, correct tenant device and user identities. Computer commands can expose private tenant/device identifiers: redact before publication. [R04][R13]

### 4.4 Evidence layout

```text
Evidence/
  Lab-01-Clients/
  Lab-02-Private-Access/
  Lab-03-Internet-Access/
  Lab-04-Microsoft365-Traffic/
  Capstone/
```

The documents reflect a **design and proposed procedure**, not deployed outcomes. Replace `PENDING` with actual screenshots and logs after authorization and execution.

---

# 🔬 ADVANCED HANDS-ON LAB MANUALS

## Lab 01 — Deploy Global Secure Access Clients

**Action mapped:** Deploy Global Secure Access clients.  
**Enterprise challenge:** Windows endpoints in Paris and London route inconsistently when traveling; the service desk cannot establish whether the issue is identity, client health, forward-profile scope, or DNS. [R04][R13]

**Prerequisites:** Common preparation complete, valid product licensing, lab joined/hybrid Windows endpoint, administrative change ticket.

### Phase A — Obtain the official client

1. Sign in with **Global Secure Access Administrator** permissions.
2. Open **Global Secure Access > Connect > Client download**.
3. Select **Download Client** from the Microsoft Entra portal, not a third-party site. [R04]
4. Confirm endpoint architecture: use appropriate installer for Windows x64 vs Windows Arm64.
5. Verify the downloaded installer is suitable for the device. Keep installer in an approved IT software location, not a public repository.
6. If an existing version is installed, document client version and remediation/upgrade plan before touching it.
7. Select one **Entra joined Windows 11** device belonging to `GRP-GSA-Pilot-Users`. Do not pilot on an unmanaged personal device.

### Phase B — Install and sign in

1. Sign into the pilot device using the assigned Microsoft Entra/hybrid Windows account.
2. With local admin rights, execute the downloaded installer following the Windows installation prompts; approve the installation only on your device.
3. Complete setup, restart if required, and open the **Global Secure Access** tray icon.
4. Supply the appropriate organizational Entra identity if the client requests sign-in; never use a different tenant's account.
5. Confirm the icon reports connected rather than persistently disconnected.
6. Open **Advanced Diagnostics** from the tray icon. Grant elevation if prompted.
7. In **Overview**, check client version, client user, tenant ID, device ID and last fetched forwarding profile. [R13]
8. Open **Health check** and select **Refresh** if necessary. Investigate the **first failed check** before interpreting downstream failures. [R14]
9. Review **Forwarding profile** and **Traffic** tabs to confirm the applied rules when later labs enable profiles.
10. Capture the actual version and time; do not pre-fill success screenshots.

### Phase C — Prepare user-scoped pilot for enterprise deployment

1. Open **Microsoft Intune admin center** if Intune is licensed and enrolled devices exist.
2. Follow your tenant's current **Windows app deployment** wizard to create a Windows package from the downloaded supported client installer. Confirm supported unattended install parameters from Microsoft's client article rather than guessing an MSI command line.
3. Name the application `NMHFS Global Secure Access Client - Pilot`.
4. Scope the intended assignment to a **test-only, device-appropriate** group; exclude production devices until deployment engineering validates detection and uninstall instructions.
5. Choose the correct installer detection logic (file, registry or product identifier) for the actual installer format; check client version in reporting.
6. Distribute to one spare pilot device. Check installation status in Intune and client tray status on that endpoint.
7. Compare portal deployment outcomes with endpoint health. A successful Intune install does **not** prove traffic was acquired.
8. Record a separate manual-install fallback for an endpoint that fails MDM delivery.

### Phase D — Client health, connectivity and negative tests

1. Open **Global Secure Access Client > Advanced Diagnostics > Health check**.
2. Confirm device is joined and Windows user has valid Entra context, including PRT evidence in `dsregcmd /status` where applicable.
3. Check Microsoft service connectivity and verify the active forwarding profile is present.
4. After forwarding profiles are enabled in Labs 02–04, use **Forwarding profile > Policy tester** to inspect which profile acquires `research.nmhfs.internal`, pilot website, and supported Microsoft 365 destinations.
5. Open Windows **Event Viewer > Applications and Services Logs > Microsoft > Windows > Global Secure Access Client**, then inspect **Operational** or **Kernel** entries where available. [R14]
6. Use a second, intentionally nonassigned test user/device and verify it does **not** receive the same scoped profile; do not forcibly break the OS network for a negative test.
7. Confirm nonmatching traffic uses its expected path, documenting any other active VPN/SWG agent.
8. Open **Global Secure Access > Monitor > Traffic logs** after real profile routing occurs; filter by pilot user/time (if logging is provisioned) to confirm observed traffic. [R17]

### Test and evidence record

| Test | Expected outcome | Record |
|---|---|---|
| Client installer matches architecture | Install succeeds | `E01-install.png` |
| Correct organizational identity | Tenant/user mapped | `E01-overview-redacted.png` |
| Health check | Critical checks pass | `E01-health.png` |
| Assigned profile later enabled | Forwarding rules appear | `E01-rules.png` |
| Unassigned control | Not described as forwarded by pilot assignment | `E01-negtest.md` |
| Client problem | Event + first failed check available | `E01-troubleshoot.md` |

### Troubleshooting matrix

- **Disconnected client:** Confirm Entra Windows login, device join, PRT, internet prerequisites and service reachability.
- **No rules:** Check traffic profile **Enabled**, user/device assignments, tenant consistency, last policy fetch and profile priority.
- **Windows Arm error:** Use Arm-specific installer.
- **Joined vs registered confusion:** Use joined/hybrid joined Windows for full testing; note restrictions for registered-only clients. [R04]
- **DoH/QUIC/IPv6 caveats:** Refer to official client and Internet Access guidance. Never disable enterprise-wide protections ad hoc to make a lab pass.

**Rollback:** Remove pilot assignment or uninstall the client through supported endpoint management process after obtaining user/network-owner approval. Document residual network agent status and verify ordinary internet/M365 connectivity.  
**Architect insight:** Client deployment is an *identity/device-routing* project, not merely software packaging.  
**Evangelist takeaway:** “If you cannot prove client health and rule acquisition, you cannot prove Zero Trust enforcement.”

---

## Lab 02 — Deploy and Manage Microsoft Entra Private Access

**Action mapped:** Deploy and manage Microsoft Entra Private Access.  
**Enterprise challenge:** Legacy VPN allows Sophie to reach a broad server subnet when only one research web service is authorized. NMHFS must replace implicit network trust with **application-specific** ZTNA and Conditional Access controls. [R05][R06][R07]

### Phase A — Build and verify private backend

1. Use a dedicated isolated network with two Windows Server/Linux VMs: one for **private network connector**, one for the test web application.
2. Publish a benign HTTPS test page on the backend server, with only an approved internal DNS name (example: `research.nmhfs.internal`) and TCP 443.
3. Ensure the app works **from inside the private lab only**. Confirm inbound TCP 443 is allowed from the connector server, not the whole Internet.
4. Verify `research.nmhfs.internal` resolves from the connector VM through the private DNS service. Record actual FQDN, IP and TCP port in a lab change note.
5. Confirm client endpoint does **not** have unrestricted direct route to the backend; otherwise a positive test would not prove Private Access.
6. Record screenshots of inside-only access and sanitized network ACLs.

### Phase B — Install private network connector

1. Sign in to **Microsoft Entra admin center** as **Application Administrator**.
2. Navigate to the **Private network connectors** management area (commonly **Entra ID > Enterprise applications > Application proxy > Connectors**; current portal navigation can surface this through Global Secure Access).
3. Download the **Microsoft Entra private network connector** installer using the official portal.
4. Sign in as authorized Windows Server administrator on `NMHFS-CONN-01` (Windows Server 2016+ supported; fictional lab uses 2022).
5. Run the installer, authorize service setup, and complete the connector registration with an eligible Entra administrator when prompted.
6. Verify outbound connectivity to the Microsoft service and reachability to the test backend. Do **not** create inbound internet firewall openings for the connector.
7. In the connector management view, confirm connector state shows healthy/active.
8. Create private connector group `NMHFS-GSA-Research-Connectors` and add `NMHFS-CONN-01`.
9. For a production architecture, plan a **second connector**, health monitoring and capacity testing. One connector is enough to demonstrate the lab, not enterprise HA. [R05]
10. Save `E02-connector-health.png` and `E02-connector-group.png`.

### Phase C — Create Quick Access as a temporary migration baseline

1. Open **Global Secure Access > Applications > Quick access**.
2. Enter `NMHFS-QuickAccess-Pilot` and choose `NMHFS-GSA-Research-Connectors`.
3. **Save** the Quick Access application.
4. Create the narrowest **test-only network segment** needed for the research app rather than a broad corporate subnet. Specify the lab FQDN or IP and TCP 443 in the segments/rules editor.
5. For FQDN resolution, include the lab-controlled private DNS suffix (`nmhfs.internal`) only where the Quick Access configuration requests one and it is applicable.
6. Open the enterprise app assignment view for the Quick Access application; select **Users and groups** and assign only `GRP-GSA-Research-Users`.
7. Enable **Global Secure Access > Connect > Traffic forwarding > Private access profile**.
8. Open the traffic profile **Assignments** and scope to `GRP-GSA-Pilot-Users`; save.
9. In the Windows client, refresh and verify the private traffic rule appears and the site can be reached by Sophie-equivalent user.
10. Use **Global Secure Access > Monitor > Application discovery** after sufficient legitimate Quick Access traffic exists, and record observed resource/port use rather than speculating. [R06][R07]

> **Architecture warning:** Quick Access is useful for VPN state migration and discovery, but deliberate **per-app access** is the target. Broad IP ranges or wildcard domains should not remain indefinitely for regulated research systems. [R06][R07]

### Phase D — Convert to precise, identity-bound per-app access

1. Under **Global Secure Access > Applications > Enterprise applications** (or the equivalent **Private Access** app authoring view), choose **New application / Create application**.
2. Name `NMHFS-Research-Portal-ZTNA` and link it to `NMHFS-GSA-Research-Connectors`.
3. In **Application segments**, add the single actual backend **FQDN**, **TCP**, **port 443**; do not add all internal private ranges.
4. Save and verify the app's segments exactly match the test backend and required ports.
5. In the new enterprise application's **Users and groups**, assign `GRP-GSA-Research-Users` only.
6. Ensure the per-app segment takes priority if it overlaps Quick Access; validate assignments before making the overlap effective. [R07]
7. Sign in with a **Conditional Access Administrator** and navigate **Entra ID > Conditional Access > Policies > New policy**.
8. Name `CA-GSA-ResearchPortal-Pilot-RequireMFA`.
9. **Users > Include** `GRP-GSA-Research-Users`; exclude verified emergency access accounts if scoped.
10. Under **Target resources**, select the **`NMHFS-Research-Portal-ZTNA` enterprise app**, not all unrelated M365 resources.
11. Under **Grant**, require a supported **Multifactor authentication** authentication strength. Add device compliance as a *separately readiness-tested, licensed pilot choice* if devices can satisfy it.
12. Set **Enable policy = Report-only**, save, and inspect sign-in log evaluation using the research test account.
13. After method enrollment and CA impact approval, transition to **On** if operationally safe.
14. Retest the research app from a remote pilot device using the GSA client; check sign-in and GSA traffic records.
15. Remove the overlapping segment from Quick Access once the per-app workflow passes; ultimately retire lab Quick Access if no permitted destinations remain.

### Phase E — Positive/negative segmentation tests

| Test case | Intended outcome | Proof |
|---|---|---|
| Sophie in Research group + healthy client | App accessible via ZTNA | Approved test page + GSA route |
| Arun in Pilot but **not Research** | Research app not authorized | Denial/failed access + assignment evidence |
| Destination not in defined app segments | Not routed by research app | Policy tester or nonmatching rule |
| Quick Access overlap handoff | Specific enterprise app takes precedence | Traffic + app assignment confirmation |
| Connector stopped/fails in isolated test | Access fails or HA connector takes over if provisioned | Connector health and corresponding app result |
| MFA guard enabled, unsigned method | User must satisfy enforced CA policy | Sign-in Conditional Access result |

### Troubleshooting and rollback

1. **DNS failure:** Test resolving backend from *connector*, check suffix and exact segment definition.
2. **Connector unhealthy:** Confirm server outbound requirements and backend reachability before changing tenant routing.
3. **Works over direct LAN, not GSA:** Ensure browser didn't reach private app directly in the test; use client rule tester.
4. **Wrong app wins:** Review Quick Access overlap; specific per-app app takes precedence, so assignments must be correct.
5. **Unexpected CA block:** Use Entra sign-in logs and Report-only testing; do not turn off all tenant CA controls.
6. **Rollback:** Temporarily disable `CA-GSA-ResearchPortal-Pilot-RequireMFA` **only if lab-only and approved**, revert per-app segment/assignment change, then restore recorded Quick Access backup path if this was an authorized migration exercise.

**Evidence:** `E02-backend-private.png`, `E02-connector-health.png`, `E02-quickaccess.png`, `E02-perapp-segment.png`, `E02-ca.png`, `E02-authorized-vs-denied.md`.  
**Architect insight:** A per-app application segment plus user assignment and CA is stronger than granting network-level credentials to a whole subnet.  
**Evangelist takeaway:** “Authorize the application, not the entire network.”

---

## Lab 03 — Deploy and Manage Microsoft Entra Internet Access

**Action mapped:** Deploy and manage Microsoft Entra Internet Access.  
**Enterprise challenge:** A mixed fleet uses inconsistent web proxies and policies. NMHFS needs testable, user-aware filtering for approved web destinations without accidentally disrupting healthcare/financial partner sites. [R08][R09][R12]

### Phase A — Enable and assign Internet Access traffic profile

1. With **Global Secure Access Administrator**, open **Global Secure Access > Connect > Traffic forwarding**.
2. If the tenant shows **Traffic Forwarding Profiles v2** migration banner, first document current profile behavior. Adopt v2 only after approval and read its migration notice. [R08]
3. Select **Internet access traffic forwarding profile**.
4. Set **Status = Enable**, then **Save**.
5. Open **Assignments** > **User and device assignments > View**.
6. Choose **Selected users and devices**, not all users, and assign `GRP-GSA-Pilot-Users` (command names/UI may reflect v2 version). Save. [R08]
7. Verify the pilot Windows Global Secure Access client is installed, connected, and receives an Internet Access rule.
8. Inspect **Internet Access policies** for **Default Bypass**, **Microsoft Traffic Bypass**, **Custom Acquire** and **Custom Bypass**. Do not modify built-in policies. [R09]
9. Document coexistence with another SWG/VPN before expanding the profile; avoid competing acquisition for the same traffic.
10. Verify site connectivity at a benign permitted domain and save the corresponding client Traffic/Policy tester observation.

### Phase B — Design and create web content filtering from a lab-owned destination

1. Choose a **harmless, lab-owned test FQDN** on which you can observe HTTP/S access; do not use a real business-critical website or an uncontrolled third-party organization as the block target.
2. Open **Global Secure Access > Secure > Web content filtering policies**.
3. Choose **Create policy**.
4. Name the policy `WCF-NMHFS-Lab-Deny-Test-Destination`.
5. Select **Action: Block**.
6. Under **Policy rules > Add rule**, enter `Lab Controlled Destination` and define an **FQDN filtering** match for your approved test domain.
7. Assign a documented policy priority consistent with other lab filtering controls; record relative priority so a conflicting allow has a predictable result.
8. **Save** the rule and policy. [R10]
9. Capture the policy and rule precisely, with the domain masked if it is not meant for publication.

### Phase C — Attach web filtering policy to a security profile

1. In **Global Secure Access > Secure > Security profiles**, select **Create profile**.
2. Name it `SP-NMHFS-GSA-Internet-Lab` and describe the limited pilot scope.
3. Link the `WCF-NMHFS-Lab-Deny-Test-Destination` filtering policy to the new security profile. Save.
4. Verify the policy is visible in the profile's rules list.
5. Open **Entra ID > Conditional Access > Policies > New policy** using **Conditional Access Administrator** permission.
6. Name `CA-GSA-Internet-Lab-Pilot-SecurityProfile`.
7. Under **Users**, include `GRP-GSA-Pilot-Users`; exclude emergency accounts if applicable by object identity.
8. Under **Target resources**, select the **Internet Access / All internet resources** target and **Session** security profile control using the *currently available GSA CA configuration*; link `SP-NMHFS-GSA-Internet-Lab`. Confirm target and session semantics in [R10] before saving, since portal options can vary.
9. Start with **Report-only** where supported; understand that security-profile enforcement must be tested with a separately approved *On* pilot to prove actual blocking.
10. Validate the CA policy and security-profile assignment via GSA/Entra logs; then formally approve an isolated enforcement test.

> **Alternative baseline design:** Link a filtering policy to the **Baseline profile** to apply to acquired Internet Access traffic without per-user CA targeting. This has a wider blast radius and is **not recommended for this limited first-time lab**. [R11]

### Phase D — Test and inspect traffic logs

1. Sign in on `NMHFS-W11-PILOT` with a member of `GRP-GSA-Pilot-Users`.
2. Confirm client connected and **Internet Access forwarding** rule active.
3. With approved pilot CA/security profile **On**, browse to the controlled test destination using a supported browser.
4. Record the displayed blocked outcome or relevant browser error.
5. Open another permitted benign destination; verify normal access continues.
6. Open **Global Secure Access > Monitor > Traffic logs**.
7. Filter logs by the pilot user, target FQDN and relevant timestamp. Review whether the request was **Acquired** and the **Allow/Block** action from the actual policy; keep the result with timestamps. [R17]
8. Test an unassigned control user; validate the test policy has not unexpectedly affected that cohort (other tenant-wide policies may still apply).
9. Recheck client **Advanced Diagnostics > Forwarding profile** and **Traffic** for conflicting/different entries.
10. Record the policy change in **Global Secure Access audit logs** where available.

### Phase E — Advanced architect verification

- **FQDN vs full URL:** Domain/FQDN matching can be demonstrated without decrypting HTTPS paths; full path URL filtering requires separate **TLS inspection** prerequisites and organizational privacy approval. [R22]
- **DNS-over-HTTPS / QUIC:** These can affect acquisition and HTTP inspection; review official limitations and managed configuration rather than making arbitrary registry/browser changes. [R10]
- **IPv6:** Check whether client acquisition supports the desired IPv6 flow; do not assume all IPv6 web requests are inspected. [R10]
- **Policy precedence:** Where multiple security profiles apply, check their priorities; the **Baseline** policy still applies as a catch-all after higher-priority matching profiles. [R11]
- **Microsoft 365 traffic:** Do not expect an Internet Access profile to acquire traffic expressly classified to the Microsoft profile. [R03][R15]

### Validation matrix

| Scenario | Success criteria |
|---|---|
| Lab-owned blocked FQDN | Browser fails as intended **and** traffic log identifies block |
| Approved internet domain | Browsing continues and traffic path is observable |
| Pilot-only assignment | Nonpilot isn't affected by this pilot security profile |
| Wrong/no security profile | Troubleshoot CA session target, policy state, client acquisition |
| Unsupported HTTPS path inspection | Do not claim full URL filtering without TLS inspection |
| VPN/SWG coexistence | No double-capture or unintended route changes |

### Troubleshooting and rollback

1. **Website still opens:** Check client traffic acquisition, policy rule match, security-profile link, CA state, DNS/browser path and policy priority.
2. **All sites unexpectedly blocked:** Disable the lab-only filter/CA session control through approved change, then isolate the causative rule.
3. **Missing log:** Check licensed logs, filters, endpoint date/time, client active acquisition and feature availability. Avoid equating empty log to policy success.
4. **DoH/TLS issue:** Escalate with browser/network owner; don't weaken unrelated enterprise controls.
5. **Rollback:** Set the test Conditional Access profile assignment to Off, unlink only the lab security profile, disable the test filter and restore original user assignments if needed. Check safe baseline websites again.

**Evidence:** `E03-internet-profile.png`, `E03-filter-rule.png`, `E03-security-profile.png`, `E03-ca-link.png`, `E03-test-block-redacted.png`, `E03-trafficlog.csv`.  
**Architect insight:** SWG effectiveness depends on acquisition, policy scope, precedence and observable enforcement, not a saved filter rule alone.  
**Evangelist takeaway:** “Secure internet access is a policy decision linked to a verified identity and traffic path.”

---

## Lab 04 — Deploy and Manage the Microsoft 365 Traffic Profile

**Action mapped:** Deploy and manage the Microsoft traffic profile for Microsoft 365.  
**Enterprise challenge:** NMHFS staff work both on-site and remotely and need consistent Microsoft cloud policy context; the network team mistakenly expects all Microsoft 365 domains to be acquired by the generic Internet Access pipeline. [R03][R15][R16]

### Phase A — Enable the Microsoft 365 traffic profile

1. Sign in to **https://entra.microsoft.com** as a **Global Secure Access Administrator** (Application Administrator required for scoped assignments in the cited tutorial). [R15]
2. Navigate **Global Secure Access > Connect > Traffic forwarding**.
3. If a **Traffic Forwarding Profiles v2** banner appears, record both current and target behavior. Switch only with change approval.
4. Select **Microsoft 365 traffic forwarding profile** (sometimes labeled **Microsoft traffic profile**).
5. Set **Status = Enable** and **Save**.
6. Open **Assignments > User and device assignments > View**.
7. Choose **Selected users and devices**; assign `GRP-GSA-Pilot-Users`. Save. [R15]
8. In **Microsoft traffic policies**, select **View**. Inspect individual workload policy groups and actual action (Forward / Bypass).
9. Record the state of **Exchange Online**, **SharePoint Online / OneDrive**, **Microsoft Teams**, and **Microsoft 365 Common / Office Online** groups. [R16]
10. Capture original routing actions; don't change Microsoft endpoint bypasses without application impact evaluation.

### Phase B — Validate client acquisition and Microsoft 365 workflows

1. Sign in to `NMHFS-W11-PILOT` with Sophie- or Arun-equivalent test identity.
2. Launch the GSA client and open **Advanced Diagnostics > Overview**; confirm correct tenant, device and policy refresh time.
3. Open **Forwarding profile > Policy tester**. Test supported Microsoft 365 destination names from the **configured** Microsoft policy list; record the actual matching rule and forwarding action.
4. Open **Microsoft Outlook / Exchange Online** through a licensed test account and perform a harmless inbox read.
5. Open a test **SharePoint Online** site and view a non-sensitive lab document.
6. Open **Teams** using an approved test account and verify an authorized low-impact action.
7. Confirm **Office/M365 Common** endpoints work as expected; failed application auth may be unrelated to network acquisition.
8. Open **Global Secure Access > Monitor > Traffic logs**, filter by pilot identity/time and Microsoft traffic type, and correlate observed destinations/actions.
9. Inspect **Entra ID > Monitoring & health > Sign-in logs** for Conditional Access and client/network outcome, if applied.
10. Check that the same Microsoft destination is **not** interpreted as acquired by the Internet Access tunnel, even if both profiles are enabled. [R03][R15]

### Phase C — Advanced Microsoft 365 security integration (approved optional pilot)

1. In architectural design review, decide whether to enable **universal tenant restrictions**, **compliant network check**, **source IP restoration**, or enriched Microsoft 365 logs; these are separate controls with their own prerequisites and documented limitations. [R18]
2. For a compliant-network pilot, create an Entra **Conditional Access** policy targeted to selected Microsoft 365 resources and **only** pilot users; follow Microsoft's service-specific *compliant network* deployment procedure before choosing any grant/session control.
3. Begin **Report-only** wherever supported and validate both **GSA client traffic** and **remote network exception** conditions. A CA policy incorrectly requiring a GSA path could lock out remote/support access.
4. Confirm the correct client is connected before enabling restrictive enforcement. For alternate branch-network access, a separately configured **remote network** can carry Microsoft traffic without the endpoint client. [R19]
5. If enabling universal tenant restrictions, test **approved corporate vs unapproved tenant** behaviors with explicit business permission; do not use real personal tenant credentials in the portfolio.
6. If enabling enriched Microsoft 365 logs, use **Entra diagnostic settings** to export required GSA traffic logs and Office activity to the appropriate Log Analytics/Sentinel workspace following the official permissions and tables guidance. [R20]
7. Review a benign test access and correlate UPN/device/time/network attributes where available. Keep log-retention, privacy and cost assumptions documented.
8. Present findings to IAM, Network and SOC; keep any unprovisioned feature as **NOT EXECUTED**, not completed.

### Phase D — Forward/bypass governance test

1. Identify a **nonessential, isolated** destination rule in the Microsoft traffic policy list that your test cohort is approved to inspect; by default do not modify rules for Exchange, Teams or SharePoint.
2. Record showing group, destination, current **Forward/Bypass** action and expected impact in a change request.
3. If the tenant and change board allow a fully isolated harmless rule test, adjust only that rule action and test with affected pilot users; record actual change or explicitly mark **design review only**.
4. Verify the **Bypass** action results in nonacquisition by GSA and *does not* cause the traffic to enter Internet Access. [R16]
5. Restore original action from the recorded baseline and retest service connectivity.
6. Review audit history so drift/change ownership is traceable.

### Positive / negative tests

| Scenario | Expected result |
|---|---|
| Profile enabled + assigned + healthy Windows client | Supported M365 traffic forwarded under Microsoft profile |
| Profile not assigned to control user | Control user's Microsoft traffic not acquired due to pilot assignment |
| Role/group lacks intended M365 access | Forwarding does not grant application authorization |
| Specific Microsoft rule set to Bypass | Traffic bypasses GSA; **not** Internet Access fallback |
| CA requires compliant network but client unconnected | Potential access block; test in isolated cohort first |
| Enriched logging not provisioned | Note **NOT AVAILABLE**, do not invent enhanced records |

### Troubleshooting / rollback

1. **M365 page slow or inaccessible:** Test client health, Microsoft profile rule, user identity, CA policy, DNS and existing networking constraints separately.
2. **Traffic missing:** Check Microsoft profile **Enabled**, pilot assignments and Forward/Bypass action, not only Internet Access settings.
3. **One M365 workload fails:** Inspect workload group rules, M365 service health, app-specific auth and endpoint reachability, not merely GSA.
4. **CA lockout risk:** Turn off only the **new pilot-specific** CA policy through an emergency admin account; preserve existing enterprise defenses.
5. **Rollback:** Restore baseline workload rule actions, remove test assignment/drop new profile state where safe, disable optional pilot CA restrictions and verify Teams/Exchange/SharePoint normal access.

**Evidence:** `E04-profile-enabled.png`, `E04-m365-workload-rules.png`, `E04-client-policytester.png`, `E04-m365-traffic-redacted.png`, `E04-ca-pilot.md`, `E04-rollback-check.md`.  
**Architect insight:** Microsoft 365 is a distinct forwarding class with dedicated rule, user and CA governance requirements.  
**Evangelist takeaway:** “Microsoft 365 traffic is intentional and governed, not simply another website in a generic web proxy.”

---

## 5. 🚨 Advanced Enterprise Architecture and Incident Capstone

### Capstone: NMHFS Zero Trust Remote Access Modernization

**Scenario:** A new external clinical trial requires Paris researchers to access the private research portal from managed laptops, while the organization must avoid opening unrelated finance workloads, restrict selected risky internet destinations and maintain stable Teams and SharePoint connectivity.

### 5.1 Cross-functional response and change workflow

```mermaid
sequenceDiagram
 participant User as Sophie / Remote researcher
 participant Client as GSA Windows Client
 participant Entra as Entra ID / Conditional Access
 participant Edge as Microsoft SSE
 participant Conn as Private Connector
 participant Portal as Research App
 participant SOC as SOC / Sentinel optional
 User->>Client: Authenticate on approved managed device
 Client->>Entra: Device and identity policy context
 User->>Client: Ask for research.nmhfs.internal
 Client->>Edge: Acquire matching Private Access segment
 Edge->>Entra: Evaluate app assignment and CA
 Entra-->>Edge: Authorized lab pilot decision
 Edge->>Conn: Route permitted app connection
 Conn->>Portal: Connect to internal HTTPS service
 Portal-->>User: Research lab test response
 Edge-->>SOC: Traffic result and metadata
 User->>Client: Access Microsoft 365 workload
 Client->>Edge: Microsoft profile route (not generic Internet)
 Edge-->>SOC: Microsoft traffic visibility
```

### 5.2 Capstone execution runbook

1. **Baseline:** Record all profile states, client build/version, connector group health, CA policies, permitted resources, existing network routes and application owner approvals.
2. **Client pilot:** Onboard Sophie-equivalent Windows 11 endpoint and verify connected/healthy status using Lab 01.
3. **Private Access:** Ensure only research-group users are authorized for `NMHFS-Research-Portal-ZTNA` via app segment TCP 443 and CA authentication strength.
4. **Unauthorized access control:** Verify Arun-equivalent user cannot use the research per-app route. Do not confuse a VPN bypass with policy denial.
5. **Internet security:** Enforce narrow web-filter policy for lab-owned FQDN through approved pilot security profile and audit its actual block.
6. **Microsoft traffic:** Enable dedicated Microsoft 365 forwarding and confirm supported Teams, Exchange and SharePoint actions, plus respective traffic logs.
7. **Fault isolation:** If client is unhealthy, use Health check first; if app unavailable, check client → profile → app assignment → CA → connector → backend DNS/port.
8. **Evidence review:** Correlate timestamps between GSA traffic records, Entra sign-in logs and any Sentinel events when integrated.
9. **Executive decision:** Document whether VPN replacement is ready, partial or blocked based on test results, not only diagram completeness.
10. **Close:** Record exception owners, production blockers, application migration waves, rollback and change-board approval.

### 5.3 Fictional test cases (not executed telemetry)

| Case | Fictional problem | Target control | Expected outcome |
|---|---|---|---|
| `INC-GSA-001` | Researcher can reach unrelated subnet | Private Access per-app segmentation | Only approved FQDN TCP 443 permitted |
| `INC-GSA-002` | Client installed but no acquired traffic | Client join/PRT/health rule inspection | Root cause identified in diagnostics |
| `INC-GSA-003` | Blocked FQDN still accessible | Internet Access acquisition + security profile | Trace policy/forward decision and fix scope |
| `INC-GSA-004` | Teams issues after Microsoft traffic change | Microsoft profile-specific workgroup rules | Restore unsupported bypass/forward variation |
| `INC-GSA-005` | Remote user unexpectedly CA-blocked | Pilot CA impact / emergency access | Restore access without disabling all CA |

### 5.4 Architect acceptance scorecard

| Security objective | Measurement | Result |
|---|---|---|
| Identity-aware routing | Correct pilot user+device assignment | `PENDING` |
| Endpoint reliability | Health check and logs | `PENDING` |
| Private microsegmentation | Authorized vs nonauthorized test | `PENDING` |
| Internet filtering | Actual deny + normal allow | `PENDING` |
| Microsoft 365 isolation | Microsoft-forwarded traffic, not Internet Access | `PENDING` |
| Incident traceability | GSA + identity + optional Sentinel linkage | `PENDING` |
| Resilience | Connector HA and client rollback design review | `PENDING` |

---

## 6. 📸 Evidence Register and Test Matrix

| ID | Required artifact | Status marker | Qualifying evidence |
|---|---|---|---|
| `E00` | Tenant activation, roles, licenses, groups | `PENDING` | Screenshots/avatar-redacted license and group proof |
| `E01` | Client installer, connected status, diagnostics | `PENDING` | Client health and rule acquisition |
| `E02` | Private connector, app segments, group assignments, CA | `PENDING` | Connector health, positive and negative app access |
| `E03` | Internet profile, filter, security profile, log | `PENDING` | Actual block and allow with policy name |
| `E04` | Microsoft profile rule groups and traffic | `PENDING` | Microsoft service flow and policy context |
| `ECAP` | Capstone case notes, exception log, go/no-go | `PENDING` | Multi-owner evidence-based decision |

### Evidence file naming standard

```text
E01-01-ClientInstaller-Version.png
E01-02-AdvancedDiagnostics-Redacted.png
E02-01-ConnectorGroup-Healthy.png
E02-02-ResearchAppSegment-443.png
E02-03-PrivateApp-Authorized-vs-Unauthorized.md
E03-01-WebContentFilteringRule.png
E03-02-InternetSecurityProfile.png
E03-03-BlockedTraffic-Redacted.png
E04-01-Microsoft365ProfileAssignment.png
E04-02-WorkloadRoutingRules.png
E04-03-MicrosoftTrafficLog-Redacted.png
ECAP-01-ExecutiveGoNoGo.md
```

**Privacy/hygiene:** Do not commit authentication codes, tenant IDs, public IPs linked to people, real employee identities, network topology secrets, confidential FQDNs, client certificates or raw SOC records to a public repository. Store actual raw evidence securely and publish redacted screen captures only.

---

## 7. 🎙️ Architect and Security Evangelist Interview Bank

### Q1. What are the three GSA traffic forwarding profiles?
**Model answer:** Microsoft 365 traffic, Private Access for private applications, Internet Access for broader public internet/SWG traffic. Each needs its own scope, policies and observable acquisition. [R03]

### Q2. What is traffic decision priority?
**Model answer:** Microsoft traffic first, Private Access second, Internet Access last. A Microsoft destination bypassed there does not fall through to Internet Access. [R03][R16]

### Q3. Why a client rather than a blanket VPN gateway?
**Model answer:** A client provides device/user-aware acquisition from supported endpoints, enabling separately assigned SSE routes instead of implicitly publishing entire private networks. [R04][R07]

### Q4. What is the first diagnostic when GSA appears connected but applications fail?
**Model answer:** Check the client's Health check and Forwarding profile policy tester, then isolate user/device assignment, CA, connector and destination DNS/port. [R13][R14]

### Q5. Why create a Private Network Connector group?
**Model answer:** The private connector gives outgoing connectivity to apps in internal networks, and connector groups map sets of applications to appropriate reachable connectors. [R05]

### Q6. What is Quick Access, and when should it be retired?
**Model answer:** Quick Access accelerates VPN-like connectivity and discovery. Migrate to per-app enterprise applications with narrower destinations and user assignments; retire broad routes when no longer needed. [R06][R07]

### Q7. Why can adding a per-app segment unexpectedly block a user?
**Model answer:** An enterprise app segment can take precedence over overlapping Quick Access, and users must be assigned to the more specific enterprise application. [R07]

### Q8. How do you secure a financial private app?
**Model answer:** Define exact FQDN/IP plus ports, assign limited users and groups, enforce tested CA MFA/device controls, observe access, and include connector resilience and an incident rollback workflow.

### Q9. How is Internet Access filtering actually enforced?
**Model answer:** Acquire eligible internet traffic, apply web-content policy through a security profile, scope through a supported CA policy or baseline, and verify block in traffic logs. [R10][R11]

### Q10. What is the difference between FQDN and full URL filtering?
**Model answer:** Domain-based FQDN filtering uses the hostname; identifying encrypted URL paths requires TLS inspection and applicable prerequisites/privacy approvals. [R22]

### Q11. Does Internet Access automatically inspect all traffic?
**Model answer:** No. Acquisition rules, bypasses, source/client conditions, DNS mechanisms, protocols and platform constraints matter. [R09][R10]

### Q12. What is the Baseline profile?
**Model answer:** A catch-all profile for acquired Internet Access traffic; it can work without CA policy linking, while higher-priority custom profiles can influence results. [R11]

### Q13. Does Microsoft traffic traverse Internet Access if Microsoft profile bypasses it?
**Model answer:** No, bypassed Microsoft traffic is not re-acquired by Internet Access. [R16]

### Q14. How do you troubleshoot missing Microsoft 365 traffic logs?
**Model answer:** Verify profile enabled, pilot group assigned, client healthy, relevant workload action set to Forward, and logging availability. [R15][R17]

### Q15. Is a network forwarding profile equivalent to Microsoft 365 permission?
**Model answer:** No. Forwarding controls the network path; Entra permissions, app auth and CA still determine authorization.

### Q16. How does the SOC correlate SSE events with identity?
**Model answer:** Use GSA traffic/audit logs, Entra sign-in/audit logs, and optionally Microsoft Sentinel ingestion with approved diagnostic data routing. [R17][R20]

### Q17. Which mistakes commonly break a migration?
**Model answer:** Overbroad Quick Access, missing connector DNS, incorrect tenant/client identity, overlapping SWG acquisition, premature CA enforcement, ignoring Microsoft traffic priority, and no rollback.

### Q18. What business value matters to executives?
**Model answer:** Less implicit network access, controlled web exposure, reduced support ambiguity, consistent M365 access pathways and auditable security decisions for distributed staff.

### Q19. How would you stage enterprise rollout?
**Model answer:** Validate one owned backend and pilot user/device, prove positive and negative paths, add a second connector, refine security and CA, run incremental deployment waves and only then reduce dependence on VPN. [R07]

### Q20. What is the evangelist's one-sentence message?
**Model answer:** “Secure access follows identity, device, application and observed traffic, rather than treating everyone inside a corporate network as trusted.”

---

## 8. 🧹 Cleanup, Change Control and Rollback

1. Record final results for all four labs with screenshots and UTC timestamps.
2. Identify **all lab-only objects** created: groups, Private Access enterprise app, Quick Access config, connector group, Conditional Access policies, web filtering rule/security profile and traffic profile assignments.
3. Record original profile state and compare against change tickets.
4. Disable **lab-specific** CA policies first if necessary to recover from an approved pilot change; do not disable pre-existing production CA policies.
5. Return Microsoft traffic workload rule actions and scope to original values; verify Exchange/Teams/SharePoint.
6. Remove lab-owned Internet Access filter/security profile and restore Internet traffic assignments where authorized.
7. Remove lab-owned Private Access segments and users, then disable transient Quick Access if unused.
8. Uninstall private connector **only** if lab backends have no dependency and the owner has approved cleanup. Revoke obsolete connector permissions as appropriate.
9. Revoke test GSA client assignments and manage client uninstall through supported endpoint management as needed, after verifying user fallback internet/private access.
10. Remove trial identities and groups only if no longer used by other labs (preserve any shared NMHFS assets).
11. Check emergency admin sign-in, benign internet access, private app expected status and licensed M365 operations.
12. Capture closures, rollback exceptions and unresolved product constraints in `Evidence/Capstone/rollback.md`.

> Do not remove an actual corporate connector, disable production traffic profiles, or re-enable a compromised access route merely to clean up a demonstration. Production incident response and formal change control take precedence.

---

## 9. 🗂️ Recommended GitHub Repository Structure

```text
SC-300-Global-Secure-Access/
├── README.md
├── Architecture/
│   ├── gsa-sse-reference-architecture.md
│   └── traffic-forwarding-decision-flow.md
├── Labs/
│   ├── Lab-01-Client-Deployment.md
│   ├── Lab-02-Entra-Private-Access.md
│   ├── Lab-03-Entra-Internet-Access.md
│   └── Lab-04-Microsoft365-Traffic-Profile.md
├── Capstone/
│   ├── architecture-decision-record.md
│   └── executive-demo-script.md
├── Evidence/
│   ├── Lab-01-Clients/
│   ├── Lab-02-Private-Access/
│   ├── Lab-03-Internet-Access/
│   ├── Lab-04-Microsoft365-Traffic/
│   └── Capstone/
└── References/
    └── official-microsoft-learn.md
```

---

## 10. 📚 Official Microsoft References

The following references are authoritative Microsoft Learn resources. The exam blueprint is fixed to **October 28, 2026** as requested; live documentation may include later product changes.

| Ref | Official documentation | Usage |
|---|---|---|
| **R01** | [SC-300 Study Guide, October 28 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300) | Skills and course alignment |
| **R02** | [Global Secure Access deployment overview](https://learn.microsoft.com/en-us/entra/architecture/gsa-deployment-guide-intro) | Portfolio planning and tenant initialization |
| **R03** | [Traffic forwarding profiles](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-traffic-forwarding) | Three-profile match priorities |
| **R04** | [Install the Windows client](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-install-windows-client) | Installation and platform requirements |
| **R05** | [Configure private network connectors](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-connectors) | Connector registration and groups |
| **R06** | [Configure Quick Access](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-quick-access) | Temporary broad private connectivity |
| **R07** | [Configure per-app access](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-per-app-access) | Private segmentation / application authorization |
| **R08** | [Tutorial: enable Internet Access forwarding](https://learn.microsoft.com/en-us/entra/global-secure-access/tutorial-internet-access-enable-traffic-forwarding) | Internet profile activation and assignment |
| **R09** | [Manage Internet Access forwarding](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-manage-internet-access-profile) | Custom acquire / bypass policies |
| **R10** | [Configure web content filtering](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-web-content-filtering) | Filter, security profile and CA |
| **R11** | [Baseline web content filtering tutorial](https://learn.microsoft.com/en-us/entra/global-secure-access/tutorial-internet-access-web-content-filtering) | Priority and baseline policy behavior |
| **R12** | [Internet Access deployment guide](https://learn.microsoft.com/en-us/entra/architecture/gsa-deployment-guide-internet-access) | Security policy and endpoint constraints |
| **R13** | [GSA client advanced diagnostics](https://learn.microsoft.com/en-us/entra/global-secure-access/troubleshoot-global-secure-access-client-advanced-diagnostics) | Traffic/policy tester |
| **R14** | [Client Health check troubleshooting](https://learn.microsoft.com/en-us/entra/global-secure-access/troubleshoot-global-secure-access-client-diagnostics-health-check) | Failed checks / Event Viewer |
| **R15** | [Enable Microsoft 365 traffic tutorial](https://learn.microsoft.com/en-us/entra/global-secure-access/tutorial-microsoft-traffic-enable-profile) | Microsoft profile scope and verification |
| **R16** | [Manage the Microsoft traffic profile](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-manage-microsoft-profile) | M365 rule groups and bypass |
| **R17** | [Review GSA traffic logs](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-view-traffic-logs) | Enforcement and forensics |
| **R18** | [Microsoft traffic deployment guidance](https://learn.microsoft.com/en-us/entra/architecture/gsa-deployment-guide-microsoft-traffic) | Identity security and enterprise controls |
| **R19** | [Remote network quickstart](https://learn.microsoft.com/en-us/entra/global-secure-access/quickstart-remote-network) | Branch network, CA and diagnostics |
| **R20** | [Global Secure Access + Microsoft Sentinel](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-sentinel-integration) | Cross-product security correlation |
| **R21** | [Microsoft Entra Private Access deployment guide](https://learn.microsoft.com/en-us/entra/architecture/gsa-deployment-guide-private-access) | Phased network replacement |
| **R22** | [URL filtering and TLS inspection prerequisites](https://learn.microsoft.com/en-us/entra/global-secure-access/tutorial-internet-access-url-filtering) | Fine-grained web controls |
| **R23** | [Private Access app segmentation tutorial](https://learn.microsoft.com/en-us/entra/global-secure-access/tutorial-private-access-app-segmentation) | Application Discovery and per-app controls |
| **R24** | [GSA dashboard overview](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-traffic-dashboard) | Service monitoring |
| **R25** | [Enriched Microsoft 365 logs](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-view-enriched-logs) | Advanced audit and network evidence |

### 🎓 Core learning outcomes

> **SC-300 administrator:** Configure user-scoped traffic, application access and controls confidently.  
> **Security architect:** Design policy precedence, service resilience, microsegmentation and measurable rollback.  
> **Security evangelist:** Explain why network security must be identity-aware, granular and independently verifiable.

---

### ✅ Laboratory completion declaration

- **Documentation coverage:** All four requested Global Secure Access technical objectives.
- **Practice lab operations:** Not carried out for any real tenant or device.
- **Runtime verification:** `PENDING`, must be performed with an authorized test tenant and valid licensing.
- **Fictional context:** All NMHFS users, hosts, services, app scenarios and incidents are illustrative.
- **Ready for:** GitHub README upload, customer-style architecture review, SC-300 preparation, and security evangelist demonstration planning.
