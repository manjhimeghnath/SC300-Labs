# 🛡️ SC-300 | Plan, Implement and Manage Microsoft Entra Conditional Access
## Microsoft Identity & Access Administrator | Security Architect & Evangelist Advanced Hands-on Portfolio

![Microsoft Entra](https://img.shields.io/badge/Microsoft-Entra%20ID-0078D4?style=for-the-badge) ![Exam](https://img.shields.io/badge/Exam-SC--300-5C2D91?style=for-the-badge) ![Level](https://img.shields.io/badge/Level-Architect%20%2B%20Evangelist-198754?style=for-the-badge) ![Status](https://img.shields.io/badge/Status-Manual%20%7C%20Not%20Executed-orange?style=for-the-badge)

> **Exam objective:** Implement authentication and access management (**20–25%**)  
> **Technical focus:** Plan, implement, and manage Microsoft Entra Conditional Access  
> **Requested SC-300 skill-measurement reference:** **October 28, 2026**  
> **Enterprise case study:** **Northstar Meridian Health & Financial Services (NMHFS)**, entirely fictional  
> **Usage:** Architect-level step-by-step manual with expected, not fabricated, outcomes. Execute only against a sandbox you control.

> [!IMPORTANT]
> **Baseline caution:** October 28, 2026 is the reference requested in this portfolio series. Microsoft Learn is continuously updated and certain policy templates, preview features, or names may differ from that date. This document does not claim every feature was released on October 28. Validate the linked Microsoft references and tenant licensing immediately before configuring any feature. **Never deploy organization-wide block, compliant-device, or protected-action policies just to obtain portfolio screenshots.**

---

## 📑 Table of Contents

1. [Mission and exam objective mapping](#1--mission-and-exam-objective-mapping)
2. [Fictional enterprise and business crisis](#2--fictional-enterprise-and-business-crisis)
3. [Target architecture and Zero Trust decision flow](#3--target-architecture-and-zero-trust-decision-flow)
4. [Prerequisites and safe lab preparation](#4--prerequisites-and-safe-lab-preparation)
5. [Lab 01: Plan policies](#-lab-01--plan-conditional-access-policies)
6. [Lab 02: Implement policy assignments](#-lab-02--implement-conditional-access-policy-assignments)
7. [Lab 03: Implement policy controls](#-lab-03--implement-conditional-access-policy-controls)
8. [Lab 04: Test and troubleshoot policies](#-lab-04--test-and-troubleshoot-conditional-access-policies)
9. [Lab 05: Implement session management](#-lab-05--implement-session-management)
10. [Lab 06: Implement device-enforced restrictions](#-lab-06--implement-device-enforced-restrictions)
11. [Lab 07: Implement continuous access evaluation](#-lab-07--implement-continuous-access-evaluation)
12. [Lab 08: Configure authentication context](#-lab-08--configure-authentication-context)
13. [Lab 09: Implement protected actions](#-lab-09--implement-protected-actions)
14. [Lab 10: Create policy from template](#-lab-10--create-a-conditional-access-policy-from-a-template)
15. [Enterprise adversarial capstone](#5--enterprise-adversarial-capstone)
16. [Evidence register and scoring rubric](#6--evidence-register-and-scoring-rubric)
17. [Architect and evangelist interview bank](#7--architect-and-evangelist-interview-bank)
18. [Cleanup and rollback](#8--cleanup-and-rollback)
19. [Suggested repository structure](#9--suggested-repository-structure)
20. [Official Microsoft references](#10--official-microsoft-references)

---

# 1. 🎯 Mission and Exam Objective Mapping

**Mission:** Protect NMHFS identities, clinical documents, financial approvals, privileged administration and Microsoft 365 from account compromise and unmanaged-device data exposure, **without locking out health-care operations**.

| Requested SC-300 action | Lab | Core deliverable | Architect decision |
|---|---|---|---|
| Plan Conditional Access policies | 01 | Access matrix, threat model, deployment waves | Coverage, scope, break-glass, dependencies |
| Implement policy assignments | 02 | Scoped user, group, resource, location, client targeting | Correct who/what/where without policy gaps |
| Implement policy controls | 03 | MFA strength, compliant-device and block controls | AND/OR and explicit block precedence |
| Test and troubleshoot policies | 04 | What If, report-only, sign-in and audit diagnostics | Diagnose multiple policies and dependencies |
| Implement session management | 05 | Sign-in frequency, browser persistence and app control plan | Usability and session risk |
| Implement device-enforced restrictions | 06 | Intune compliance + SharePoint limited access | Device trust versus app-level data restriction |
| Implement continuous access evaluation | 07 | CAE monitoring, event-triggered access test | Resource support and event propagation |
| Configure authentication context | 08 | Step-up policy for sensitive resource | Secure action inside an otherwise usable app |
| Implement protected actions | 09 | Phishing-resistant control on supported admin permission | Privilege at point of execution |
| Create policy from a template | 10 | Cloned recommended policy, safely customized | Template assumptions and deployment controls |

## Definition of Done

Each lab must include a CAB ticket and named owner, prerequisites, precise execution steps, normal-user and negative test, expected versus observed outcome, root cause, recovery, redacted screenshots and a business-value statement. **Hands-on results are placeholders until the user executes the exercises.**

---

# 2. 🏢 Fictional Enterprise and Business Crisis

## 2.1 Fictional NMHFS profile

**Northstar Meridian Health & Financial Services**, with headquarters in Bengaluru, health analytics in London and insurance operations in Paris, is a **made-up** multinational business. People, products, events, company metrics, domains and issues in this case study are fictional training constructs.

| Fictional stakeholder | Position | Identity-security responsibility |
|---|---|---|
| Asha Menon | Group CISO | Enterprise risk, final go/no-go |
| Rohan Kulkarni | Security & Identity Architect | Conditional Access policy design |
| Charlotte Evans | Microsoft Entra Engineer | Policy administration and method testing |
| Priya Nair | Endpoint/AD Administrator | Intune device compliance and hybrid sync |
| Étienne Laurent | EU Privacy Officer | Access to regulated information |
| Omar Rahman | SOC Lead | Sign-in investigations and CAE response |
| Meera Shah | Clinical Operations Manager | Clinician continuity and mobile workflows |
| Vivek Rao | Change Manager | CAB evidence, exceptions and rollback |

## 2.2 People, processes and technology dependencies

- **People:** office employees, field clinicians, privileged IT administrators, partner researchers, contractors, outsourced help desk personnel.
- **Processes:** joiner/mover/leaver access, project approvals, identity proofing, endpoint enrollment, exception reviews, privileged activity verification, incident change control.
- **Cloud technologies:** Microsoft Entra ID, Conditional Access, Microsoft Authenticator/FIDO2, Entra PIM and ID Protection where licensed, Microsoft 365, SharePoint Online, Intune, Microsoft Defender for Cloud Apps (if licensed), Defender XDR and Sentinel (if licensed).
- **Hybrid technologies:** synchronized test AD DS user identities and managed Windows 11 devices; fictional Azure-hosted lab demonstration or isolated tenant.
- **Test resources:** `ClinicalRecords-Lab` (SharePoint test site); `ClaimsApproval-Lab` (fictional protected enterprise app); `FinOps-Lab` (test confidential app); a test Microsoft 365 cloud resource; Microsoft admin portal for a delegated **lab-only** operator.

## 2.3 The complex security problem

The fictional SOC receives reports of employees using a personal device to download clinical files, an otherwise valid finance user signing in from an unfamiliar network, excessive prompts during Teams/SharePoint access, account disabling that does not instantly terminate all third-party sessions, and a junior delegated admin changing an important access policy without a strong credential.

**Business requirements:**

1. Privileged policy changes require elevated, phishing-resistant authentication.
2. Clinicians get usable browser access when device management is impractical, but protected downloads are controlled.
3. Sensitive finance actions step up authentication inside the application rather than prompting everywhere.
4. SOC can prove *which* policy applied and can investigate a policy conflict without guessing.
5. Emergency identity access remains available, monitored and outside experimental policy blast radius.
6. A new policy is never considered safe simply because it is in **Report-only**; operational limitations must be documented.

---

# 3. 🏗️ Target Architecture and Zero Trust Decision Flow

## 3.1 Enterprise access architecture

```mermaid
flowchart TB
  U[Clinicians / Finance / Administrators / Partners] --> E[Microsoft Entra ID]
  E --> CA[Conditional Access Policy Engine]
  CA --> A[Identity + Group / Role Assignments]
  CA --> B[App / User Action / Auth Context]
  CA --> C[Device / Location / Client / Risk Conditions]
  A --> G{Evaluate All Applicable Policies}
  B --> G
  C --> G
  G -->|Allowed with controls| M[Authentication Strength + Device Compliance]
  G -->|Block policy matches| X[Denied]
  M --> S[Session Controls / CAE]
  S --> R[M365 / ClinicalRecords / ClaimsApproval]
  R --> SP[SharePoint Device-Enforced Restrictions]
  E -. Sign-in and policy audit .-> SOC[SOC / Microsoft Sentinel]
  R -. Resource enforcement events .-> SOC
```

## 3.2 Architect decision flow

```mermaid
flowchart TD
  START[User attempts sign-in or sensitive action] --> WHO[Determine user / group / role]
  WHO --> WHAT[Determine resource or auth context]
  WHAT --> CONDITION[Evaluate device / location / app / risk]
  CONDITION --> APPLIES{Applicable policies?}
  APPLIES -->|None| G[Other identity and application controls still apply]
  APPLIES -->|One or more| BLOCK{Any applicable Block?}
  BLOCK -->|Yes| DENY[Deny access, log result]
  BLOCK -->|No| GRANT[Meet every applicable grant requirement]
  GRANT --> SESSION[Apply targeted session controls]
  SESSION --> RESOURCE[Resource honors device mode and CAE where supported]
  RESOURCE --> SOC[Audit, validate, investigate]
```

### Non-negotiable design rules

- **All applicable Conditional Access policies must be satisfied.** A matching block policy wins; an MFA success does **not** override it [R02].
- Multiple **assignments/conditions** narrow applicability; selected **grant controls** may be configured as all required (AND) or one required (OR), as applicable [R02][R03].
- **Report-only** evaluates without normal enforcement, but some device checks can prompt certain users, and user-action scenarios have limitations [R04].
- Device-based restriction is not identical to a blanket sign-in block. SharePoint can offer **limited browser-only access** to unmanaged devices when properly configured [R09][R10].
- Session controls and CAE are **resource/client dependent**. They cannot immediately revoke every third-party app cookie [R11].
- Authentication context and protected actions require a working **policy and consumer/execution integration**; merely naming an authentication context does not automatically secure arbitrary app actions [R12][R13].

---

# 4. ⚙️ Prerequisites and Safe Lab Preparation

## 4.1 Tenant and licensing

- [ ] Authorized **isolated workforce test tenant**, never the user's personal account or a live customer tenant.
- [ ] Microsoft Entra ID P1/P2 or trial for Conditional Access; Entra P2 specifically for ID Protection risk-based conditions; verify feature licensing [R01].
- [ ] Intune test entitlement where compliance policies are configured; a compliant managed Windows test device and an unmanaged disposable browser/device.
- [ ] Test SharePoint Online site and Microsoft 365 licensing for data restriction exercises. Selected SharePoint advanced authentication-context scenarios require additional licensing, so verify [R14] before starting.
- [ ] Microsoft Defender for Cloud Apps entitlement only if performing optional **Conditional Access App Control** (reverse-proxy session) testing [R07].
- [ ] At least **two separate and safeguarded cloud-only emergency access identities** tested outside the demo group and excluded from potentially destructive lab policies [R01].
- [ ] Role assignments: Security Reader for read-only CA diagnostics; Conditional Access Administrator for policy creation; SharePoint Administrator for SharePoint device restrictions; Intune Administrator/delegated policy admin for device compliance; relevant delegated admin for protected-action test [R01][R13].

## 4.2 Create fictional identities and pilot groups

Use **Entra ID → Users → All users → New user → Create new user** for disposable identities (or reuse your previous labs' *test-only* users) and configure known test sign-in methods. Never use actual clinical identities.

| Fictional account | Scope | Intended role |
|---|---|---|
| `aditi.pilot@<verified-lab-domain>` | `SG-CA-Clinicians` | Managed/unmanaged clinical test |
| `meera.pilot@<verified-lab-domain>` | `SG-CA-Finance` | Finance strong authentication |
| `rohan.admin@<verified-lab-domain>` | `SG-CA-Privileged` | Delegated lab operator, no break-glass role |
| `neil.outside@<verified-lab-domain>` | Not in pilot groups | Negative test |
| `etienne.partner@<verified-lab-domain>` | `SG-CA-External-Pilot` | Guest/external test only when configured |

**Create each group:** `https://entra.microsoft.com` → **Entra ID → Groups → All groups → New group** → **Security** → membership **Assigned** → enter name → **Members → Select** matching fictional test users → **Create**. Validate **Members** and **Membership type** after creation.

## 4.3 Devices and application scopes

1. Join a dedicated Windows 11 test device to the lab Entra tenant; enroll it in Intune. In the Intune admin center, create an appropriate Windows compliance policy, assign the **test device group**, and ensure its **Device compliance** reports **Compliant** [R09].
2. Retain a separate **unmanaged browser** on a disposable machine with no corporate device registration, or use a clearly isolated second test device.
3. Prepare a tiny non-sensitive test file such as `NMHFS-DEMO-NO-PATIENT-DATA.txt` in the SharePoint test site. Do **not** upload patient data, regulated documents or real finance statements.
4. For an authentication-context protected SharePoint site, verify the site is neither a **root SharePoint site** nor otherwise unsupported under [R14]. Alternatively use a genuinely implemented claims-challenge-aware OIDC *test app*; a mock app by name alone cannot emit claims challenges.
5. Keep a policy register with fields `Policy ID / Name / Owner / Include / Exclude / Resources / Conditions / Grant / Session / State / CAB / Backout`.

## 4.4 Source and evidence conventions

Every lab has **Fictional challenge → Prerequisites → Numbered GUI/command execution → Positive and negative tests → Troubleshooting → Rollback → Evidence → Architect and Evangelist messages**. Use filenames under `evidence/`. Remove live tenant IDs, actual people, IPs, secrets and security-sensitive metadata before GitHub upload.

---

# 🧪 LAB 01 | Plan Conditional Access Policies

**Difficulty:** Architect / Enterprise risk strategy  
**Change request:** `CHG-NMHFS-CA-001` | **Owners:** Rohan, Asha, Étienne  
**References:** [R01], [R02], [R05], [R15]

### 01A. Real-world challenge

NMHFS's Paris clinicians need mobile access, Bengaluru administrators require stronger authentication, and the CISO wants universal controls. An unsafely broad policy could lock out the help desk and disrupt incidents. Build a **policy decision and deployment blueprint** before configuration.

### 01B. Step-by-step execution manual

1. Sign in to `https://entra.microsoft.com` as **Security Reader** or authorized CA reader; verify the **directory name/tenant** is the intended lab.
2. Open **Entra ID → Conditional Access → Policies**, inspect any existing policy list. Record **Name**, **State**, **Users**, **Target resources**, **Grant** and **Session** in `governance/CA-policy-register.md`.
3. Open **Entra ID → Monitoring & health → Sign-in logs**, filter to the fictional users' recent events, and record applications, device conditions, client apps and current CA outcomes. No real data is needed.
4. List current authentication methods for your fictional users and verify they can meet the proposed MFA or phishing-resistant authentication strengths.
5. Open **Entra ID → Conditional Access → Named locations** and note currently configured IP/country-based definitions. Verify network egress with a *permitted lab* endpoint before making a location-based policy. Do not assume the WAN public IP equals the endpoint's internal IP.
6. Inspect **Intune → Devices → Compliance** for the managed test device and confirm there is at least one **Compliant** device before planning a compliant-device grant [R09].
7. Classify data and activities: normal communication, clinical read-only, clinical download, finance approvals, policy administration, highly privileged action, external research collaboration.
8. Draft the access design matrix below, choosing **one bounded policy per distinct risk objective**. Avoid a tenant-wide All users + All resources + Block policy.
9. Identify cloud-only break-glass accounts, dedicated excluded service accounts, and workload identities with separate targeting. Ensure no trial policy can lock out every administrator [R01].
10. Identify dependencies for Microsoft 365: for Teams/SharePoint/Exchange, review targeting the **Office 365** grouping when a consistent protection posture is intended [R05].
11. Select priorities and deployment waves: Wave0 test identities; Wave1 limited business cohort (future, CAB separately required); Wave2 wider deployment (not executed by this guide).
12. For each proposed policy, record the risk owner, exception admission process, review cadence, measurable test outcomes, screenshot evidence plan, and command to restore previous State/configuration.
13. Conduct tabletop failure scenarios: a lost passkey, unmanaged device, user with no Intune enrollment, incorrectly tagged trusted location, stale third-party session and admin without protected credential.
14. Present the plan to the fictional CAB; create `governance/CA-architecture-decision-record.md` with final **Approved / Not Approved / Blocked** status.

### 01C. Architecture policy matrix (recommended fictional design)

| Persona/action | Target | Condition | Proposed control | Safe deployment |
|---|---|---|---|---|
| Privileged operator | Admin portal | Pilot group | Phishing-resistant strength + compliant device as needed | Report-only then pilot |
| Clinician | SharePoint test information | Unmanaged device | App-enforced limited browser access | Lab-specific site/tenant test |
| Finance approver | High-value action | Auth context | Phishing-resistant step-up | Context-aware app/site only |
| Contractor | Partner resource | Guest type/tenant | Explicit scoped MFA and access approval | Separate pilot |
| SOC | Cloud app sessions | Compromise event | CAE-capable resource enforcement | Observe and test only |

### 01D. Tests / troubleshooting / rollback

- **Positive:** Every test persona has an appropriate, reachable credential and resource policy, with emergency exclusions.
- **Negative:** Check that a pilot returning from an unknown device is not assumed compliant simply because the user has MFA.
- **Design challenge:** Explain why running CA policy in Report-only is necessary but not sufficient for every session and cross-service dependency.
- **Troubleshooting:** If no device data appears, verify join state and Intune; if policy is absent, verify admin role and tenant.
- **Rollback:** No enabling of tenant-wide policies here; reverse only temporary read-only/report configuration changes.

**Evidence placeholders:** `LAB-01-01-inventory.png`, `LAB-01-02-access-matrix.md`, `LAB-01-03-CA-final-ADR.md`, `LAB-01-04-threat-model.md`.

> **Architect message:** Protect business flows, not just login pages.  
> **Evangelist interpretation:** “A policy that blocks every attacker and every clinician has failed its purpose.”

---

# 🧪 LAB 02 | Implement Conditional Access Policy Assignments

**Difficulty:** Senior Architect / Contextual targeting  
**Change:** `CHG-NMHFS-CA-002` | **Owner:** Charlotte  
**References:** [R02], [R05], [R06]

### 02A. Real-world challenge

A clinician accessing ClinicalRecords-Lab from a managed Windows device should have an intentional experience, while a partner in a separate tenant and an admin must not inherit accidental access. Demonstrate **users/groups, resources, conditions, and exclusions**.

### 02B. Step-by-step implementation

1. Confirm `SG-CA-Clinicians` includes Aditi, `SG-CA-Finance` includes Meera, and `neil.outside` is excluded; record membership.
2. Sign in to **Entra admin center → Entra ID → Conditional Access → Policies → New policy** as Conditional Access Administrator.
3. Name policy `CA-NMHFS-02-Clinician-MFA-Assignments`. Give it a description/change ticket in the policy register.
4. Open **Assignments → Users**; choose **Users and groups** and include **Select users and groups → SG-CA-Clinicians**. Select the group and confirm.
5. Under **Exclude**, choose **Users and groups**, add separately managed emergency access accounts if applicable. Verify exclusions are correct; never exclude an entire broad workforce group casually.
6. Open **Target resources → Resources (formerly Cloud apps)**; choose **Select resources**. Select the real test **SharePoint Online** resource if it appears, or broader **Office 365** only for a deliberately approved dependency-aware test [R05]. Save resource selection.
7. On **Conditions → Device platforms**, choose **Configure: Yes**; include **Windows** for this specific signed-off exercise. Note that an HTTP User-Agent/device platform condition needs reliable device context and should not be a sole strong control.
8. Under **Conditions → Client apps**, choose **Configure: Yes**, include **Browser** and optionally **Mobile apps and desktop clients** only where tested. For this Lab choose **Browser** to simplify reproducible user testing.
9. Optional additional scoped case: under **Locations** choose **Configure: Yes**; select **Any location** and exclude a **verified lab Named Location** only if its egress IP has been confirmed. Document that geographic location isn't proof of identity.
10. Keep **User risk** and **Sign-in risk** unconfigured unless an Entra P2/ID Protection test license is present and events can be safely evaluated.
11. Under **Grant**, select **Grant access → Require multifactor authentication**. Under **Enable policy** choose **Report-only** and select **Create**.
12. Open strategy **A:** Aditi on Windows in a private browser signs in to `https://myapps.microsoft.com`, launching the selected test resource. Check the policy in sign-in logs.
13. Open strategy **B:** Neil (outside target group) signs in to the same allowed test resource. Confirm this policy is reported **Not applied**, distinguishing policy targeting from the app's own authorization.
14. In **Conditional Access → Policies → What If**, enter Aditi, relevant target resource, Windows device platform and Browser client. Inspect result; repeat for Neil, a non-Windows platform and other case values [R06].
15. Record an independent cross-tenant/guest targeting variation in a **second test policy, Report-only**: **Users → Guest or external users**, choose an explicit B2B class and partner tenant where supported. Do not mistakenly include all external identities.
16. Inspect `SG-CA-Clinicians` **group changes** in Entra audit logs, and acknowledge that newly added members might not be subject to group-based policy until a new token is issued [R02].
17. Save redacted screenshots for selection, matching and nonmatching outcomes; then return policy to Off if it is no longer part of subsequent labs.

### 02C. Validation, conflict and recovery

- **Positive:** Aditi plus correct app, platform and client matches all configured assignments and is report-only evaluated.
- **Negative:** Neil or device platform exclusion results in **Not applied**, not necessarily deny.
- **Conflict:** Explicit policy exclusion prevents this policy from applying but does not cancel another applicable independent policy; all applicable policies still matter [R02].
- **Troubleshoot:** wrong user group, stale token, resource dependency, client type, Named Location egress, policy state, portal directory.
- **Rollback:** Change test policy **Off**, remove pilot guest variation, document before/after policy JSON/export under controlled storage.

**Evidence:** `LAB-02-01-user-group-scope.png`, `LAB-02-02-resource-platform-browser.png`, `LAB-02-03-what-if-positive-negative.md`, `LAB-02-04-guest-scope.md`.

> **Architect message:** User, resource and condition assignments must be tested together.  
> **Evangelist interpretation:** “A rule is only as safe as the identities and apps it actually covers.”

---

# 🧪 LAB 03 | Implement Conditional Access Policy Controls

**Difficulty:** Expert / Grant and attack-resistance design  
**Change:** `CHG-NMHFS-CA-003` | **Owner:** Rohan  
**References:** [R02], [R03], [R16]

### 03A. Complex challenge

FinOps-Lab requires both a strong identity proof and a healthy device; a second emergency **deny** case must be demonstrated without touching real employees. Show the difference between **Require all** and **Require one**, and the precedence of a matching Block policy.

### 03B. Exact execution manual

1. Verify Rohan test admin has registered a **passkey/FIDO2** or other credential meeting **phishing-resistant MFA** and uses a registered **Compliant** lab Windows device.
2. Confirm Finance/FinOps app exists as an enterprise application and only dummy data is present.
3. Navigate **Entra ID → Conditional Access → Policies → New policy**; name `CA-NMHFS-03-FinOps-Strong-AND-Device`.
4. **Users:** Include `SG-CA-Finance` or `SG-CA-Privileged`, whichever contains suitable test user(s). Exclude cloud-only emergency access accounts.
5. **Target resources:** Include `FinOps-Lab` or a supported dedicated test resource checked in the enterprise app picker; do not use All resources for this exercise.
6. Under **Access controls → Grant → Grant access**, choose **Require authentication strength** and select **Phishing-resistant MFA**. Also select **Require device to be marked as compliant** [R03].
7. Under **For multiple controls**, select **Require all the selected controls**, then **Select**. This models compliant device AND phishing-resistant credential; verify the UI actually supports selected combination for this resource/tenant version.
8. Choose **Report-only → Create**. Evaluate **What If** for valid test user with compliant device and another with unsuitable device; inspect intended controls.
9. Turn **On** only for the dedicated eligible test group; test sign-in using a compliant Windows device with FIDO2. Review sign-in outcome and authentication details.
10. Try same test app on an unmanaged browser with FIDO2: authentication strength may satisfy, but **device compliance fails**; document actual deny.
11. Create **another** lab policy `CA-NMHFS-03-Weak-Device-Simulated-Block` in Report-only. Include *a single disposable coherent test group* and app `FinOps-Lab`, choose **Grant → Block access**.
12. Sign in as targeted negative user while block policy remains Report-only. Inspect **Report-only: Failure** without changing access; capture evidence.
13. When safe and with a temporary CAB authorization, turn only this bounded test **Block** policy **On** and confirm sign-in is blocked, even if the user meets separate MFA controls [R02]. Immediately turn it Off afterward.
14. For an **alternative OR design**, create a third Report-only policy on a separate test resource: **Require MFA** or **Require compliant device** using **Require one of selected controls**, if available. Explain that OR is ordinarily less restrictive and should not replace a high-impact AND requirement.
15. Verify **Authentication methods → Authentication strengths** if necessary to confirm what counts as phishing resistant; do *not* equate generic app push approval to passkey.
16. Compare sign-in logs across all three policies and record correct separation of who/what/strong requirement, and identity of any unexpectedly applied older policies.

### 03C. Negative tests and troubleshooting

- **Positive:** Eligible user using compliant device + supported strong credential reaches FinOps-Lab.
- **Negative:** Valid FIDO2 on *unmanaged* device does not meet the AND requirement.
- **Negative:** A scoped Block policy denies even a separately MFA-compliant user; inspect specific policy causing rejection.
- **Common failure:** Improper custom authentication strength, test resource not provisioned, device not marked compliant, policy overlaps, misinterpreted OR choice.
- **Rollback:** Block policy Off first, then stronger policy Report-only/Off, verify normal test-user sign-in and no changes to emergency identities.

**Evidence:** `LAB-03-01-AND-controls.png`, `LAB-03-02-strong-device-positive.md`, `LAB-03-03-block-override.md`, `LAB-03-04-OR-architecture-decision.md`.

> **Architect message:** Authentication success and device trust are separate verifications.  
> **Evangelist interpretation:** “A lock on the front door cannot make an untrusted device safe with confidential information.”

---
# 🧪 LAB 04 | Test and Troubleshoot Conditional Access Policies

**Difficulty:** Expert / Identity incident investigation  
**Change request:** `CHG-NMHFS-CA-004` | **Owner:** Omar  
**References:** [R04], [R06], [R17], [R18]

### 04A. Enterprise problem

A clinician sees “your organization requires a managed device” while using a registered phone. The help desk wrongly assumes an MFA failure. Multiple policies might apply, and a What If simulation alone cannot model every underlying Microsoft 365 app dependency. An architect must distinguish **policy did not apply**, **policy applied but challenge required**, and **policy blocked**.

### 04B. Step-by-step execution manual

1. Ensure Lab 02/03 **Report-only** policies exist and you have the affected *disposable* account, application, approximate UTC sign-in time, and optional correlation/request ID.
2. In `https://entra.microsoft.com`, navigate to **Entra ID → Conditional Access → Policies** and verify policy States. Do not edit anything until you capture a baseline.
3. From **Policies → What If**, enter a fictional impacted user, selected target resource, **Device platform** and **Client app**. Provide location/device fields or sign-in risk only when your test scenario supports them [R06].
4. Select **What If** to run the evaluation. Record **Policies that will apply** and **Policies that will not apply**, noting any conditional values you intentionally left unspecified.
5. Repeat a separate simulation for (a) managed Windows/browser, (b) unmanaged Windows/browser, (c) different user group, (d) selected Microsoft 365 application. Save findings in `evidence/LAB-04-what-if-matrix.md`.
6. **Do not treat What If as an end-to-end Microsoft 365 federation or service-dependency test.** It doesn't verify every dependent downstream service policy [R06].
7. In a new web session on test device, sign in to actual target resource as Aditi; record the exact **browser error text or challenge** and UTC timestamp.
8. Open **Entra ID → Monitoring & health → Sign-in logs**. Use **User**, **Application**, and **Date** filters. Inspect both **Interactive** and **Non-interactive** tabs when present; select matching event.
9. Select event → **Conditional Access** to review **each applicable policy**, the grant/session controls, **Report-only** results, and specifically which policy caused failure [R17].
10. Select **Authentication details**, **Device info**, **Location**, and **Basic info**. Compare the portal's device-compliance and auth-method evidence to policy requirements; keep IP/tenant identifiers in private evidence only.
11. Recognize Report-only outcomes: **Success**, **Failure**, **User action required**, **Not applied**. A report-only MFA may be **User action required**, not a sign-in block [R04].
12. For policy-change investigations, go to **Entra ID → Monitoring & health → Audit logs**, filter **Service → Conditional Access** and select the policy update record. Inspect **Modified properties** for old/new configuration and activity actor [R18].
13. If necessary, use **Diagnose & solve problems → Sign-in diagnostic** using the event details, rather than guessing from “Access denied” alone.
14. If available and properly licensed, configure **Entra diagnostic settings → Log Analytics** for sign-in/audit log retention. Do not enable billable monitoring unintentionally; document ingestion and cost owner.
15. Investigate the policy with an optional **Microsoft Graph PowerShell read-only** check on an authorized admin workstation:

```powershell
# Read-only. Requires Microsoft Graph PowerShell and approved consent.
Connect-MgGraph -Scopes 'Policy.Read.ConditionalAccess','AuditLog.Read.All'
Get-MgIdentityConditionalAccessPolicy |
  Select-Object DisplayName,State,Id
# Limit the sign-in query to the known test-user event in real use.
Get-MgAuditLogSignIn -Top 10 |
  Select-Object CreatedDateTime,UserPrincipalName,AppDisplayName,Status
```

16. Reproduce on compliant and unmanaged test devices. Determine if **device claim missing**, **wrong app service**, **conflicting block policy**, **invalid grant**, or **session policy** is true root cause.
17. Make **one** strictly scoped corrective test change under CAB. Return changed policy to **Report-only**, collect comparable sign-in results, and only then re-enable a limited pilot when approved.
18. Deliver a compact SOC incident root-cause summary: affected test users, policy ID, triggering conditions, observed sign-in result, correction and rollback.

### 04C. Validation, fault injection, rollback

| Scenario | What If expected | Actual test condition | Required explanation |
|---|---|---|---|
| Targeted clinician + correct browser | Policy applies | Eligible MFA challenge | Who/what/conditions |
| Outside group | Policy not applied | App may still deny independently | CA is not app authorization |
| Compliant-device required, unmanaged | Policy fails | Device condition denied | Device claim not MFA |
| Block policy also applies | Block wins | Access denied | Multiple policies all apply |

- **Negative test:** A What If “not applied” result does not assert that another independent CA policy or downstream app is safe.
- **Fault test:** Keep one deliberately scoped **Report-only Block** policy and find it in the sign-in event, without breaking real access.
- **Troubleshooting principle:** Read the **sign-in event**, not just policy names. Use correlation and time filtering to isolate the actual decision.
- **Rollback:** restore any deliberately changed lab policy State/configuration, verify sign-in succeeds for the normal test account.

**Evidence:** `LAB-04-01-what-if-matrix.md`, `LAB-04-02-sign-in-CA-tab.png`, `LAB-04-03-audit-inline-diff.png`, `LAB-04-04-troubleshooting-RCA.md`.

> **Architect message:** Diagnosis requires actual token/sign-in evidence, not assumptions about why a user sees a prompt.  
> **Evangelist interpretation:** “Conditional Access is explainable when we capture the decision inputs and exact policy outcome.”

---

# 🧪 LAB 05 | Implement Session Management

**Difficulty:** Advanced / Session security architect  
**Change:** `CHG-NMHFS-CA-005` | **Owners:** Charlotte and Meera  
**References:** [R07], [R08], [R19]

### 05A. Business scenario

Clinical staff share some devices and repeatedly authenticate to Microsoft 365 during shift handoffs. Finance requires tighter session controls, but excessively frequent prompts increase phishing fatigue. The architect tunes **Sign-in frequency** and **Persistent browser session** deliberately and distinguishes them from token revocation and conditional app control.

### 05B. Numbered hands-on implementation

1. Confirm that `SG-CA-Finance` contains Meera and she can successfully access a real test application with current MFA method before changing session settings.
2. Open **Entra ID → Conditional Access → Policies → New policy**. Name `CA-NMHFS-05-FinOps-Session-Frequency`.
3. Assign **Users → SG-CA-Finance**; exclude the two emergency access accounts.
4. Under **Target resources**, select a supported **test** resource such as `FinOps-Lab`; keep the candidate app consistent with previous labs.
5. In **Access controls → Session**, choose **Sign-in frequency** and **Periodic reauthentication**; select an appropriate permitted interval for the fictional finance test (for example, **1 hour**) or **Every time** only if the app and workflow support it [R08].
6. Save the **Session** selection; choose **Report-only** and create the policy.
7. Observe impact in **Sign-in logs → Conditional Access**, recording report-only behavior; verify incidental MFA/sso prompts are not generated only by your simulation.
8. Change the pilot policy to **On** only for disposable test account. Authenticate in a fresh private browser, navigate to the target app and observe reauthentication as the configured limit is reached. Record *actual* time, not an assumed exact schedule.
9. For a separate **browser persistence** pilot, create `CA-NMHFS-05-NoPersistentBrowser-Pilot`. Include **only** `SG-CA-Clinicians` and emergency exclusions.
10. For browser persistence session control, target **All resources** *for that narrow pilot user group* if the portal requires it [R08]; do not apply All resources to All users. Under **Session → Persistent browser session**, choose **Never persistent**.
11. Select **Report-only → Create**. Evaluate using sign-in logs, then temporarily enable for the limited pilot if approved.
12. Sign in from a **lab unmanaged browser**, complete authentication, close **all** browser windows and reopen. Observe whether the sign-in persists. Compare against browser cookie configuration and native application behavior.
13. Do not claim “Never persistent” equals instant server-side session revocation. It manages browser persistence for supported browser interactions and may not control each app's own session cookie [R07].
14. For an **optional Defender for Cloud Apps** pilot, verify its license and sanctioned app onboarding. Under a separate CA policy **Session → Use Conditional Access App Control** (current name may differ), choose a documented **Monitor-only** or custom session policy.
15. In **Defender for Cloud Apps → Policies → Policy management**, configure a *test-only* session control such as block download of a test document, if supported and authorized. Validate redirect/proxy onboarding and test user health [R07].
16. Review **Session → Customize continuous access evaluation** options, but reserve implementation for Lab 07. Avoid disabling CAE or resilience defaults without a demonstrated business requirement.
17. Compare observed user prompt frequency from managed and unmanaged devices; document productivity effects and risk trade-off with Meera.
18. If extra prompts unexpectedly rise, inspect legacy **Remember MFA** settings and cross-resource dependencies as described in session lifetime guidance [R08].
19. After evidence, set pilot session policies **Off** or **Report-only**, restore any test Defender for Cloud Apps session policy and confirm normal access.

### 05C. Tests and troubleshooting

- **Positive:** Supported app requests reauthentication according to the chosen pilot interval, subject to app/browser sign-in transitions.
- **Negative:** Non-pilot user continues with baseline session behavior, unless a separate policy applies.
- **Negative:** “Never persistent” must not be presented as immediate invalidation of every third-party application cookie.
- **Troubleshoot:** Remaining browser tabs, SSO/broker sessions, application cookies, another CA policy, service dependence, old Remember MFA setting or misunderstood “Every time.”
- **Rollback:** Disable the pilot frequency/persistence rule and any related Defender for Cloud Apps test control; retest from a new private session.

**Evidence:** `LAB-05-01-frequency-policy.png`, `LAB-05-02-persistence-policy.png`, `LAB-05-03-controlled-browser-test.md`, `LAB-05-04-user-experience-tradeoffs.md`.

> **Architect message:** Tune reauthentication to risk instead of assuming more prompts equal more security.  
> **Evangelist interpretation:** “Secure sessions reduce real exposure without training clinicians to reflexively approve every login prompt.”

---

# 🧪 LAB 06 | Implement Device-Enforced Restrictions

**Difficulty:** Expert / Endpoint and data security architect  
**Change:** `CHG-NMHFS-CA-006` | **Owners:** Priya, Étienne  
**References:** [R07], [R09], [R10], [R20]

### 06A. Fictional crisis

A partner researcher on an unmanaged laptop needs to read a non-sensitive SharePoint test document but must not download, print or synchronize it. A managed clinician should retain normal full access. This requires **SharePoint app-enforced restrictions** and, in a separate design, **Intune device compliance** for data that truly must never open on unmanaged devices.

> [!CAUTION]
> SharePoint admin-center **Unmanaged devices** settings can affect more content/users than a single pilot. Perform this only in a **dedicated SharePoint test tenant** (or an isolated, specifically scoped supported site) with no real business data. SharePoint limited browser access is enforced by the SharePoint service with Conditional Access signals; a generic Conditional Access *compliant device grant* instead **blocks** an unmanaged device. They are not interchangeable [R09][R10].

### 06B. Step-by-step lab implementation

**Part A: establish managed device compliance**

1. In `https://intune.microsoft.com`, sign in as an authorized Intune admin. Select **Devices → Compliance → Policies → Create policy**.
2. Choose **Windows** as the platform, name `INTUNE-NMHFS-Clinician-Compliant-Pilot`, and configure realistic requirements such as supported OS version and device encryption, consistent with the actual lab device capabilities.
3. Under **Assignments**, select only the disposable managed test-device group and save after **Review + Create**.
4. On the managed Windows test device, start **Company Portal**/work account policy synchronization. In Intune **Devices → All devices**, verify **Compliance = Compliant**; ensure the second disposable test device/page is **unmanaged/no compliance claim**.
5. In Entra **Devices → All devices**, cross-check the managed device's device Identity and compliance state. Preserve screenshot without device IDs if going public.

**Part B: apply SharePoint limited access**

6. Prepare a real **SharePoint Online** test site, not the root site, with only `NMHFS-DEMO-NO-PATIENT-DATA.txt` and appropriately scoped test users.
7. As SharePoint Administrator, visit `https://<lab>-admin.sharepoint.com` → **Policies → Access control → Unmanaged devices**. Review site-versus-tenant scope and all warnings before saving. This lab selects **Allow limited, web-only access** for unmanaged devices if available and supported [R09].
8. If local policy configuration supports scoping to a specific **test SharePoint site** and license permits, prefer that over changing tenant-wide settings. If only tenant-wide setting is available, operate exclusively in the dedicated empty test tenant, not your actual business tenant.
9. In **Entra → Conditional Access → Policies → New policy**, name `CA-NMHFS-06-SharePoint-App-Enforced-Pilot`.
10. Under **Users**, include the designated test clinician/security group and exclude emergency accounts. Under **Target resources**, choose SharePoint Online / Office 365 as documented for this control.
11. Under **Access controls → Session**, select **Use app enforced restrictions**. Select the option, choose **Report-only**, then **Create** [R07].
12. Validate the Conditional Access policy in the **sign-in logs**, including whether it passes required device information to the SharePoint service. Test any supported app dependencies and avoid promising identical outcomes from every browser/OS pair.
13. After preflight and CAB approval, enable the policy *only in the isolated test tenant* and visit SharePoint from the **managed device**. Confirm the test file can be opened and that allowed full behaviors operate.
14. Repeat from **unmanaged disposable browser**. Confirm the expected limited **browser-only** behavior, and validate download/print/sync are unavailable where the service supports them [R09].
15. Test a **rich Office desktop client** and OneDrive sync behavior on unmanaged environment; these may be blocked in limited mode. Record observed behavior and any unsupported app/browser combinations.

**Part C: architect's hard-block alternative and mobile protection**

16. For a *separate* high-security resource, create `CA-NMHFS-06-Compliant-Device-Required` **Report-only**, scoped to a different test application and user group. Grant **Require device to be marked as compliant** instead of app-enforced restrictions [R20].
17. Validate the test device reports compliant before switching to On for that isolated pilot. Test noncompliant device and record **blocked** behavior.
18. If asking about **mobile app protection**, create an Intune **App Protection Policy** for a supported app and a corresponding scoped CA **Require app protection policy**. Do not select the **retired / read-only Require approved client app** control for a new 2026 policy [R21].
19. Distinguish the controls in the architecture decision record: **application-enforced limited UX**, **blocked by device grant**, and **app protection policy for supported mobile apps**.
20. Restore the SharePoint pilot access setting and Conditional Access policies after evidence, doing a managed and unmanaged user test to verify restoration.

### 06C. Negative tests and troubleshooting

| Device / policy | Expected pilot behavior | Why |
|---|---|---|
| Managed compliant + SharePoint limited-mode policy | Full supported access | Device trusted by app |
| Unmanaged + SharePoint limited-mode policy | Browser-only restricted access | App-enforced session |
| Unmanaged + compliant-device **grant** | Access denied | Device fails grant requirement |
| Unsupported rich client + limited mode | May be denied or restricted | App/browser support constraints |

- **Negative:** Downloading the dummy SharePoint file from unmanaged browser must be unavailable under a properly configured limited-access enforcement path.
- **Negative:** Never interpret MFA success as device compliance.
- **Troubleshoot:** missing Intune compliance policy, unregistered device, wrong resource, browser/OS support, SharePoint service setting conflicting with CA, OneDrive app dependencies, wrong policy State.
- **Rollback:** Change lab CA rules Off, restore SharePoint unmanaged-device configuration, confirm managed/unmanaged test results and no retained sensitive data.

**Evidence:** `LAB-06-01-Intune-compliance.png`, `LAB-06-02-SharePoint-unmanaged-setting.png`, `LAB-06-03-managed-full-access.md`, `LAB-06-04-unmanaged-limited-download-test.md`, `LAB-06-05-hard-block-comparison.md`.

> **Architect message:** “Require a compliant device” is a gate; “app-enforced restrictions” can allow productive but tightly limited browsing.  
> **Evangelist interpretation:** “Zero Trust sometimes means safe limited access, not binary exclusion.”

---

# 🧪 LAB 07 | Implement Continuous Access Evaluation

**Difficulty:** Expert / Security operations and token architecture  
**Change:** `CHG-NMHFS-CA-007` | **Owner:** Omar  
**References:** [R11], [R22], [R23]

### 07A. Enterprise scenario

A fictional contractor loses access permission while maintaining an already-issued token for Microsoft 365. The SOC must understand **continuous access evaluation (CAE)**, how to confirm a **CAE token**, how to test supported critical events, and why this does **not** mean automatic real-time termination of every non-CAE third-party app.

### 07B. Step-by-step implementation and validation

1. Verify a supported **CAE-aware application** and resource, such as supported **Exchange Online, SharePoint Online, or Teams** clients, and obtain a disposable test account that owns no real content [R11].
2. In `https://entra.microsoft.com`, select **Entra ID → Conditional Access → Policies**; inspect applicable location and session policies. Record existing **Customize continuous access evaluation** setting. Do not disable CAE for routine lab testing.
3. Confirm no policy explicitly suppresses CAE or changes unrelated resilience defaults. Treat “CAE is enabled by default for supported clients/resources” as a **capability under test**, not a magical tenant-wide enforced switch [R11].
4. On the test client, sign in as Aditi to a **test SharePoint site**. Confirm normal access to the dummy file and take a redacted “before” evidence screenshot.
5. Open **Entra ID → Monitoring & health → Sign-in logs**, filter on Aditi and application; set **Is CAE Token** filter where available [R22].
6. Inspect both **Interactive** and **Non-interactive** sign-ins. CAE may appear on only one related request, so check both before declaring that the tested session is not CAE-enabled [R22].
7. Select the matching event, review the CAE-enabled indicator, applied Conditional Access policies, resource provider and device/client metadata.
8. With CAB approval, use the **official user disable** function on a **separate disposable account** authenticated to a CAE-supported test app. Go to **Entra ID → Users → [Test user] → Properties → Block sign-in** and save.
9. Observe whether the active application requests a claims challenge, reauthentication or denies subsequent resource requests. Record actual UTC event timestamps; do not promise deterministic instantaneous termination.
10. On supported CAE workloads, Microsoft describes a near-real-time response to critical events, with propagation latency that may be observed. Distinguish this from traditional refresh-token renewal [R11].
11. Restore the disposable test account only when the control exercise is completed and approved. Confirm new sign-in is again possible with appropriate authentication.
12. **Optional location-control branch:** Validate an existing known lab egress location using **Conditional Access → Named locations** and a dedicated user/location policy in **Report-only**.
13. If your network has **known dedicated and enumerable egress IPs**, consider **Session → Strictly enforce location policies** for a *separate* narrow pilot. This is a preview-sensitive option in some environments; **do not use** when traffic is split-tunneled or IPs are not reliably known [R23].
14. Test from the allowed lab egress; inspect **IP address seen by the resource** in sign-in logs. Then test a separately authorized disallowed egress path, only if lab routing makes this safe.
15. In **Entra → Monitoring & health → Workbooks**, if Log Analytics sign-in export and permissions exist, open the **Continuous access evaluation insights** workbook and inspect IP mismatch indicators [R22].
16. If CAE is not observable, evaluate client support, Microsoft 365 service dependencies, claims-challenge handling and log correlation. Mark the actual test **NOT VERIFIED** rather than claiming a token was revoked instantly.
17. For a third-party application without CAE support, document standard session/token constraints and resource-local cookies. Never claim its sessions inherit every Microsoft 365 CAE behavior.
18. After completion, revert temporary location policies and restore all disposable test identities. Complete CAB change log and readout.

### 07C. Validation, negative tests, troubleshooting

- **Positive:** Supported app produces observable CAE sign-in indicator and a controlled critical-event response on a disposable test user.
- **Negative:** Unsupported client must **not** be labeled as CAE-capable based solely on user membership or policy name.
- **Negative:** Resource IP not matching expected egress is a **routing/trust design issue**, not automatic evidence of compromise.
- **Troubleshoot:** CAE token filter, interactive/noninteractive requests, resource/provider IP, browser/app version, event propagation, policy State, workload capabilities.
- **Rollback:** Restore disabled lab user via approved account process; remove strict-location pilot and verify normal Microsoft 365 access.

**Evidence:** `LAB-07-01-CAE-signin-token.png`, `LAB-07-02-event-response.md`, `LAB-07-03-resource-IP-validation.png`, `LAB-07-04-CAE-vs-legacy-session.md`.

> **Architect message:** Enforcement speed is earned by resource and client support, not by a tenant policy label.  
> **Evangelist interpretation:** “Modern access tokens can become responsive to security events instead of being accepted blindly until expiry.”

---

# 🧪 LAB 08 | Configure Authentication Context

**Difficulty:** Expert / Sensitive action and application architecture  
**Change:** `CHG-NMHFS-CA-008` | **Owners:** Rohan, Étienne  
**References:** [R05], [R12], [R14]

### 08A. Complex clinical scenario

ClinicalRecords-Lab contains normal process notes and a **fictional highly confidential research subsite**. Users should perform ordinary site work without repeated strong-factor prompts, but opening the high-impact subsite should trigger a stronger Conditional Access decision.

> [!IMPORTANT]
> Creating a named authentication context alone has **no user-facing step-up effect**. A compatible **SharePoint site with authentication context** and required licensing, or a properly implemented claims-challenge-aware OIDC app, must actually **request** that context. Lab 08 uses the **SharePoint site** route when supported. If no eligible site/licensing exists, stop at configuration and mark **end-to-end validation BLOCKED**, not passed [R12][R14].

### 08B. Exact hands-on manual

1. Confirm the test SharePoint site `https://<lab>.sharepoint.com/sites/ClinicalResearchLab` exists, is **not the root site**, and contains only dummy access data. Confirm SharePoint Advanced Management/other product licenses required by [R14].
2. Verify test user Meera can access the baseline SharePoint site without applying a separate forced passkey policy to the entire Microsoft 365 tenant.
3. As Conditional Access Administrator navigate to **Entra ID → Conditional Access → Authentication context**.
4. Select **New authentication context**, set display name `NMHFS-ClinicalResearch-HighAssurance` and a meaningful description; choose **Publish to apps** (if offered) where relevant to the consumer integration. Save [R12].
5. Record the generated **authentication context ID**, such as `c1` (use actual returned value; don't assume a chosen number was assigned).
6. Select **Entra ID → Conditional Access → Policies → New policy** and name `CA-NMHFS-08-ClinicalResearch-StepUp`.
7. Under **Users**, include `SG-CA-Finance` or the explicitly assigned fictional research pilot, never all real clinicians. Exclude emergency accounts.
8. Under **Target resources → Authentication context**, choose `NMHFS-ClinicalResearch-HighAssurance`. Verify the policy targets the *context*, not an ordinary named application with the same text.
9. Under **Grant → Grant access → Require authentication strength**, select **Phishing-resistant MFA** if the test user has a supported eligible credential [R12].
10. Set **Report-only → Create**. For this lab's test resource verify policy doesn't accidentally apply to normal site access that has not requested the context.
11. On the SharePoint side, open an **authorized SharePoint Online Management Shell**. After installing/importing the supported SharePoint Online module, connect to the lab admin endpoint with `Connect-SPOService -Url https://<lab>-admin.sharepoint.com`. Bind only the isolated non-root test site using the **documented** command `Set-SPOSite -Identity https://<lab>.sharepoint.com/sites/ClinicalResearchLab -ConditionalAccessPolicy AuthenticationContext -AuthenticationContextName "NMHFS-ClinicalResearch-HighAssurance"` [R14]. Check required Microsoft 365 E5 or SharePoint Advanced Management entitlement before running it. The AuthenticationContextName must match the actual saved context display name.
12. Confirm site context binding using SharePoint admin controls or documented read-only PowerShell, and verify any **SharePoint site limitations** (OneDrive sync, Teams/Outlook integrations) before enforcing [R14].
13. Navigate to the **ordinary lab site** as Meera and record expected baseline result. Then access the *separately tagged* protected site and inspect report-only CA evaluation.
14. After approved test, change **context policy from Report-only to On**, access protected research site as a test user with FIDO2 and complete stronger challenge; confirm authorized access.
15. **Negative:** Use an otherwise legitimate test user with only ordinary MFA to access the protected site; verify it cannot satisfy the phishing-resistant strength and is challenged or denied.
16. **Negative:** Open the normal site without requesting the context and confirm it is not burdened by the specific step-up rule; other independent policies may still apply.
17. In **Entra → Sign-in logs → Conditional Access**, inspect the authentication context target and authentication details. Record the actual connection to the SharePoint protected site.
18. Document the **application integration alternative**: if ClaimsApproval-Lab is a *real* OIDC/MSAL app, have its developers request the context at sensitive transaction time and handle a claims challenge via Microsoft identity platform [R12]. A simple enterprise app exists-in-Entra entry cannot simulate this integration.
19. When finished, remove the site-level authentication context tag using supported SharePoint procedures, then set the specific CA policy Off and remove the context only after verifying no other consumer depends on it.

### 08C. Tests, diagnostics and recovery

- **Positive:** Normal site accessible under baseline; protected test site requires and can complete high-strength authentication.
- **Negative:** User with insufficient method cannot view the protected site solely because they are otherwise signed in.
- **Known limitations:** Older Office clients, OneDrive sync and some Teams workflows may not support site auth context [R14]. Test with supported browser/application only.
- **Troubleshoot:** context not published/bound to site, wrong context ID/target, app not requesting claims, wrong user scope, credential unavailable, unlicensed feature, unsupported site type.
- **Rollback:** Remove context from SharePoint test site, disable CA policy, check normal access, then remove unreferenced context by approved admin action.

**Evidence:** `LAB-08-01-auth-context.png`, `LAB-08-02-context-policy.png`, `LAB-08-03-tagged-site-check.md`, `LAB-08-04-sensitive-action-stepup.md`, `LAB-08-05-integration-ADR.md`.

> **Architect message:** Authentication strength should increase exactly when sensitive work justifies it.  
> **Evangelist interpretation:** “Protect the valuable action inside the app rather than forcing every casual task to become an obstacle course.”

---

# 🧪 LAB 09 | Implement Protected Actions

**Difficulty:** Expert / Privileged administration design  
**Change:** `CHG-NMHFS-CA-009` | **Owners:** Rohan and Charlotte  
**References:** [R13], [R24]

### 09A. Advanced identity governance challenge

A junior administrator has legitimate rights to update test Conditional Access rules but must not make a **sensitive directory policy modification** without first satisfying **phishing-resistant MFA**. Protected actions bind a **supported admin permission** to an authentication context/Conditional Access policy, enforced when the operation is attempted [R13].

> [!CAUTION]
> **Order matters.** Microsoft requires a **configured context**, a **Conditional Access policy targeting that context and set to On**, and then assigning specific supported permission(s) to a protected action. Unlike ordinary sign-in Conditional Access testing, a **Report-only** policy does not enforce a protected action [R13]. This exercise is limited to a dedicated lab tenant and delegated non-emergency admin.

### 09B. Step-by-step lab implementation

1. Verify a dedicated test administrator `rohan.admin@<verified-lab-domain>` with the **minimum applicable delegated Entra role** can ordinarily update an approved **disposable** Conditional Access policy.
2. Verify Rohan possesses an eligible **phishing-resistant** credential (passkey/FIDO2), and the role needed to manage protected actions is available to an independent lab security admin.
3. Sign in to `https://entra.microsoft.com` as **Conditional Access Administrator or Security Administrator** with Microsoft Entra P1/P2 entitlement [R13].
4. In **Entra ID → Conditional Access → Authentication context**, select **New authentication context**. Name `NMHFS-Protected-CAPolicy-Modification`, add description, save.
5. Go to **Conditional Access → Policies → New policy**. Name `CA-NMHFS-09-ProtectedAction-Phishing-Resistant`.
6. Under **Users**, include the disposable delegated lab operator(s) needing this action. Avoid including/locking out the emergency administrator.
7. For **Target resources**, choose **Authentication context** and select `NMHFS-Protected-CAPolicy-Modification`.
8. Under **Access controls → Grant**, choose **Require authentication strength → Phishing-resistant MFA**; ensure Rohan's test account has a credential that satisfies it.
9. Save policy **On**, not Report-only, only after confirming a separate emergency admin can recover from mistakes. Test an ordinary privileged sign-in to verify Rohan is not permanently blocked.
10. Navigate to **Entra ID → Roles & admins → Protected actions** as an appropriately privileged administrator.
11. Select **Add protected actions**. Select `NMHFS-Protected-CAPolicy-Modification` under **Authentication context**.
12. Choose **Select permissions** and pick a supported *narrow permission* such as `microsoft.directory/conditionalAccessPolicies/basic/update` if present in the current supported list [R24]. Select **Add → Save**.
13. Verify the new protected action appears in the protected actions list with matching context and permission.
14. As Rohan in a **new private browser**, attempt an approved small change to a disposable CA policy, such as editing a benign description field. Observe the contextual stronger authentication challenge.
15. Complete the challenge with FIDO2/passkey and rerun the benign edit. Confirm the modification succeeds and appears in **Entra audit logs** under the correct actor.
16. **Negative test:** On a separate disposable test account with permission but without an eligible phishing-resistant credential, attempt the same supported admin operation. The change should not complete without meeting the strength.
17. **Negative test:** A user without underlying RBAC permission must still be denied even if they successfully authenticate strongly; a protected action is NOT a grant of administrative permission.
18. Check **Sign-in logs → Conditional Access** and **Audit logs** for step-up and change history. Compare role authorization and authentication strength separately.
19. Under CAB-controlled rollback, **remove protected action permission association first**, via **Roles & admins → Protected actions**, then disable its CA policy and finally remove unused authentication context [R13].
20. Perform a final test of authorized lab admin behavior to verify there is no repeated unexpected reauthentication or orphaned context.

### 09C. Validation and troubleshooting

- **Positive:** Valid delegated admin + supported protected permission + FIDO2 can complete the change.
- **Negative:** Privileged admin without strong credential cannot complete protected operation.
- **Negative:** Strong credential alone does not grant admin RBAC permission.
- **Troubleshooting:** protected action attached before policy On, policy uses wrong context, incorrect role, changes to unsupported permission, incomplete number of eligible users, browser caching/sign-in activity.
- **Rollback:** Remove protected permission association **before** disabling the enforcing CA policy, as documented, then verify the baseline admin workflow.

**Evidence:** `LAB-09-01-protected-context.png`, `LAB-09-02-permission-assignment.png`, `LAB-09-03-admin-stepup.md`, `LAB-09-04-negative-permission-check.md`, `LAB-09-05-rollback.md`.

> **Architect message:** Protect the privileged **operation**, not merely the administrator's initial login.  
> **Evangelist interpretation:** “The most important MFA challenge may happen right before an admin changes a policy.”

---

# 🧪 LAB 10 | Create a Conditional Access Policy from a Template

**Difficulty:** Advanced / Repeatable security baseline  
**Change:** `CHG-NMHFS-CA-010` | **Owner:** Charlotte  
**References:** [R15], [R25]

### 10A. Enterprise scenario

NMHFS wants reproducible **Microsoft-recommended baseline Conditional Access policies** without hand-building each rule, while preventing mistakes from the template's broad defaults. The approved pilot template is **Block legacy authentication** or another available simpler policy, and is customized to include **only lab identities** until report-only analysis succeeds.

### 10B. Step-by-step standalone template policy

1. Sign in as Conditional Access Administrator to `https://entra.microsoft.com`, verify test tenant and emergency administrators.
2. Browse to **Entra ID → Conditional Access → Policies**.
3. From **Entra ID → Conditional Access**, select **Create new policy from templates** (as documented by Microsoft), then **Show more** if needed to reveal the appropriate category [R15]. If the control has been relabeled in the current tenant, follow its documented equivalent rather than inventing a hidden menu.
4. Browse categories such as **Secure foundation, Zero Trust, Remote work or Protect administrator** and choose the officially listed **Block legacy authentication** template when available [R15].
5. Review the template's **initial State**, target users, target resources, included client apps/conditions, controls and excluded accounts before choosing **Review + Create**.
6. Create the suggested policy in the dedicated test tenant. **Immediately open the generated policy and verify its scope**; the template may target All users or All resources by default.
7. Under **Users** replace broad inclusion with a **disposable test group** such as `SG-CA-Clinicians`, exclude separately managed emergency identities, and verify no production or service account is in scope.
8. Verify **Target resources** and **Conditions → Client apps → legacy clients** if the chosen template supports that operator. Do not try to simulate malicious older protocols or enable legacy auth to obtain a test! Use logs and What If to model denial where actual legacy auth is unavailable.
9. Confirm **Grant → Block access**, and set **Enable policy → Report-only**. Save changes.
10. Open **Conditional Access → Policies → What If**. Choose a selected pilot user and modeled legacy client app; compare a modern Browser client for nonmatching policy scope [R06].
11. Review actual **Entra sign-in logs** for report-only evaluation. If the tenant already disables legacy sign-ins platform-wide, label the enforcement demonstration as **NOT APPLICABLE**, not a successful exercise.
12. Document template-default versus customized configuration in `governance/CA-template-review.md`, with reason for every changed assignment/control.
13. For a safe **optional** pilot application using a supported enforcement test, choose a template without broad Block and enable only after the report-only review, emergency access validation and CAB approval.
14. Export/edit a baseline written policy register and record which templates may overlap existing CA policies, potentially causing duplicate controls.
15. Set the new template policy Off after the demonstration, unless it is intentionally retained in an owned test baseline.

### 10C. Advanced optional branch: Conditional Access Policy Plans (Preview)

The **Policy plans (Preview)** capability (available and documented before the requested reference date) is **distinct from a single policy template** and may not exist in every tenant [R25]. Do not substitute it silently for the requested standalone template lab.

1. Only if available, open **Entra ID → Conditional Access → Policy plans (Preview)** as Conditional Access Administrator.
2. Choose **Create policy from template**, select an appropriate planning template, then **Use template → Create plan** [R25].
3. Review customized plan name and **Shared conditions**; create the plan. Template-generated rules initially have **State = Off** according to Microsoft documentation.
4. Open **Edit plan**, select **Add users → Exclude** and put protected emergency accounts in the **shared exclusion list**.
5. Inspect each **Rule**; verify intended users, target resource and controls. Keep rules Off until analyzed.
6. For safe test rules choose **State → Report-only** and evaluate sign-in logs independently per rule.
7. Capture rule result screenshots and restore States to Off after the parallel pilot; do not enable the whole plan for real users.

### 10D. Tests / troubleshooting / rollback

- **Positive:** A supported Microsoft template produces a reviewable policy with documented custom pilot scope and Report-only results.
- **Negative:** Non-pilot accounts are not accidentally included, **regardless of the original template's default All users choice**.
- **Troubleshoot:** menu not present, template already applied, policy generated with broad default, no legacy client sign-ins to evaluate, plans capability unavailable.
- **Rollback:** Disable/remove disposable generated policy and preview policy plan/rules whose rollout has not been approved; check other baseline policies are unchanged.

**Evidence:** `LAB-10-01-template-selection.png`, `LAB-10-02-scope-and-report-only.png`, `LAB-10-03-template-diff.md`, `LAB-10-04-preview-plan-optional.md`.

> **Architect message:** A template is the beginning of a policy decision, not the approval of its default scope.  
> **Evangelist interpretation:** “Reuse best practices responsibly with deliberate exclusions and measured deployment.”

---
# 5. 🚨 Enterprise Adversarial Capstone

## Capstone: “The Clinician's Unmanaged Laptop and the Privileged Approval”

**Fictional incident (not a real security event):** An EU partner opens a ClinicalRecords-Lab browser session from personal hardware; the system allows read-only preview but must prevent export. Minutes later, a finance approver enters a ClaimsApproval-Lab high-value transaction, and a delegated access administrator attempts a policy modification without an eligible phishing-resistant credential. Simultaneously, the SOC receives a report of a disabled user with a still-open Microsoft 365 resource session.

### Phase 1 | Discovery and alignment

1. Assemble a **fictional response team**: Omar (SOC), Rohan (architecture), Charlotte (Entra), Priya (device compliance), Étienne (privacy), Meera (operations), Vivek (CAB).
2. Validate that all involved identities and workloads belong to the dedicated **lab** tenant and contain only test data.
3. Capture a baseline of Conditional Access policies, **States**, target resources, authentication contexts, protected permissions, Intune compliance and SharePoint unmanaged-device settings.
4. Review **Entra → Monitoring & health → Sign-in logs** for representative pilot traffic, recording both interactive and noninteractive requests.
5. Record the access conditions separately: WHO, WHAT, device, location, client type, authentication strength, session control and app-side enforcement.

### Phase 2 | Ordered response and security tests

1. For the **unmanaged device** case, inspect the app-enforced session policy and SharePoint site/tenant access rule (Lab 06). Prove the dummy content can be viewed only within the expressly allowed, restricted browser experience.
2. For **financing or claims approval**, request the sensitive test resource's authentication context and validate the high-assurance CA policy (Lab 08); never invent a completed app claims challenge.
3. For **privileged policy modification**, attempt the supported protected action with and without an eligible phishing-resistant method (Lab 09). Respect the requirement that the protected-action policy must be **On** during this dedicated lab test.
4. Challenge a pilot Finance sign-in from an unmanaged device to a **compliant-device + phishing-resistant** application, and show the AND behavior (Lab 03).
5. Review a report-only Block policy, a matching grant policy and a normal app authorization decision using What If plus actual sign-in logs (Labs 02/04).
6. For the **disabled test user**, validate a CAE-supported Microsoft 365 resource before and after the authorized disable event where feasible (Lab 07). Record actual behavior and residual non-CAE session exposure.
7. Restore all test accounts and policies in reverse dependency order, preserving the evidence register and any deviations.

### Phase 3 | Architect go/no-go acceptance

| Gate | Required actual evidence | Pass / Fail / Blocked |
|---|---|---|
| Scope safety | Every test policy excludes emergency identities and real workforce | ☐ |
| Assignments | Intended user/platform/resource matches and outsider does not | ☐ |
| Controls | Correct AND, OR, authentication strength and block behavior | ☐ |
| Troubleshooting | What If plus matching sign-in event and policy audit evidence | ☐ |
| Session security | Sign-in frequency/browser persistence measured honestly | ☐ |
| Unmanaged device | Test SharePoint file is limited according to policy | ☐ |
| CAE | Genuine supported workload and event indicator recorded | ☐ |
| Authentication context | Actual protected site/app requests context and steps up | ☐ |
| Protected action | Supported permission requires effective step-up at attempt | ☐ |
| Template | Reviewed, scoped, report-only policy from official template | ☐ |
| Recovery | CAB confirms baseline policies and emergency access unaffected | ☐ |

### Executive five-part brief

**1. Business problem:** Clinical teams need timely information, but unmanaged-device downloads and privileged admin modifications threaten security and privacy.

**2. Architecture:** Microsoft Entra Conditional Access evaluates user, destination and context, then applies controls, while supported workloads enforce session and data restrictions.

**3. Risk treatment:** Phishing-resistant credentials protect sensitive actions; configured devices get full permitted access, while limited sessions reduce unmanaged endpoint exposure.

**4. Operational assurance:** Each rule is evidenced using report-only results, What If, actual sign-in logs, resource-side outcomes and rollback evidence.

**5. Governance decision:** Approve broad rollout only where scope, license, user experience, emergency access and all positive/negative tests are verified.

> **Evangelist opening script:** “Zero Trust isn't a rule that says no to everyone. It is a continuously verified decision: the right person, the right app, the right device posture, the right authentication strength and the right session.”

---

# 6. 📂 Evidence Register and Scoring Rubric

## 6.1 Evidence registry

| Lab | Mandatory screenshot/log | Expected review finding |
|---|---|---|
| 01 | Access matrix + tenant baseline | Business risk and exception assumptions stated |
| 02 | Scoped assignments + What If | Match and nonmatch conditions clearly distinguished |
| 03 | AND/OR/Block policy views + test | Multiple applicable policies and block behavior explained |
| 04 | Sign-in Conditional Access result + audit change | Actual failure cause supported by event data |
| 05 | Session configuration + browser test | Session behaviors measured, not invented |
| 06 | Intune compliance + SharePoint device UX | Limited app access versus compliant-device block |
| 07 | CAE sign-in filter + disable event | CAE-supported event measured with timing/limitations |
| 08 | Auth context + tagged site or actual OIDC app | Strong step-up triggered by a real resource consumer |
| 09 | Protected permission + admin operation | Step-up at action and successful RBAC validation |
| 10 | Template + final scoped policy | Broad defaults removed before enforcement |
| Capstone | SOC report + CAB signoff | End-to-end verified and safely rolled back |

## 6.2 Ready-to-copy execution log

Create one file per lab under `evidence/`, using the following Markdown structure:

```markdown
# LAB-XX - Execution Record

- Request/ticket: CHG-NMHFS-CA-XXX
- Operator and reviewer:
- Tenant alias (do not publish tenant ID):
- Date/time and time zone of actual test:
- Prerequisites: PASS / FAIL
- Approved scope (user group + cloud resource + device/condition):
- Original policy definition and State:
- Steps performed and screenshots:
- Positive case: PASS / FAIL / NOT EXECUTED
- Negative case: PASS / FAIL / NOT EXECUTED
- Sign-in log correlation/time:
- Report-only vs On policy differences:
- Root cause and corrective changes:
- Rollback performed and validated: YES / NO
- Observed customer/user impact:
- Residual risk, unsupported feature, blocker:
- CAB / SOC sign-off:
```

## 6.3 Suggested assessment rubric (portfolio-only, not an exam grading methodology)

- **30%:** Technical correctness and correct policy scope.
- **20%:** Identity/device/resource architecture and sound risk controls.
- **20%:** Positive/negative scenario execution with real log correlation.
- **15%:** Incident diagnosis, rollback and emergency-access resilience.
- **15%:** Security Evangelist communication and business-value reasoning.

**Suggested interpretation:** 90–100 = strong demonstration; 75–89 = revisit deviations; under 75 = incomplete. **This is your own portfolio rubric, not an official SC-300 pass threshold.**

---

# 7. 🎤 Architect and Evangelist Interview Bank

**Q1. How is Conditional Access different from simply enabling MFA for everyone?**  
**Model answer:** It applies controls based on the identity, resource and signals such as device and location. Requiring MFA is one possible grant control. Different resources can require distinct authentication strengths, compliancy, or session limitations [R01][R03].

**Q2. Why do all applicable policies matter at sign-in?**  
**Model answer:** A user must satisfy every applicable Conditional Access policy. A matching Block cannot be overridden by passing another policy's MFA challenge [R02].

**Q3. What does “Require all selected grant controls” accomplish?**  
**Model answer:** It models AND, such as compliant device **and** phishing-resistant credential. “Require one” creates an OR choice and may reduce assurance if applied without deliberate analysis [R03].

**Q4. What is the architect's biggest concern about All users + All resources?**  
**Model answer:** The blast radius. An over-broad Block or compliant-device grant can lock out administrators and unregistered users in ways that make recovery difficult [R01][R17].

**Q5. Does Report-only guarantee no end-user impact?**  
**Model answer:** No. Some device compliance checks can still cause certificate selection prompts in supported mobile/macOS cases. Some user-action conditions are not evaluated like ordinary sign-ins [R04].

**Q6. When is What If useful and when is it inadequate?**  
**Model answer:** It estimates targeted policy outcomes under chosen identity/resource/device conditions. It doesn't automatically validate all downstream Microsoft 365 service dependencies or actual resource rendering; inspect sign-in logs and execute a test too [R06].

**Q7. Why might a user successfully pass MFA but still be blocked from a SharePoint file?**  
**Model answer:** Another CA policy may require compliance or Block, or SharePoint may impose resource/device restrictions. Authentication strength does not confer application authorization or download rights [R02][R09].

**Q8. Explain the difference between compliant-device grant and application-enforced restrictions.**  
**Model answer:** Compliant-device is an access gate. Supported SharePoint app-enforced controls can give managed users full access while limiting unmanaged users to browser-only actions, subject to configuration and support [R09][R20].

**Q9. Why not always require users to reauthenticate every hour?**  
**Model answer:** Too-frequent challenges can undermine usability and condition users to accept prompts. Choose sign-in frequency according to sign-in risk, shared devices and session type; verify actual application behavior [R08][R19].

**Q10. How does CAE change token risk?**  
**Model answer:** For capable apps and resources, critical events and policy changes can be processed near real time instead of relying only on token expiry. Resource capabilities, propagation and session cookies still matter [R11].

**Q11. Is strict location enforcement on CAE suitable for every SD-WAN or split-tunnel topology?**  
**Model answer:** No. It needs correctly understood, enumerable egress IPs from both authentication and resource paths. Resource-tolerated paths and false denial must be evaluated before enabling [R23].

**Q12. What is an authentication context?**  
**Model answer:** A named context that a supported resource/application can request, with a Conditional Access policy requiring stronger authentication for that specific part of the experience [R12][R14].

**Q13. What does setting an authentication context to “published” actually do?**  
**Model answer:** It makes the context available to consumers where supported. It does **not** automatically cause arbitrary web actions to trigger Conditional Access; the app/site must request or bind it [R12].

**Q14. What makes protected actions different from PIM role activation?**  
**Model answer:** Protected actions enforce Conditional Access controls when the **specific supported permission is exercised**, independent of how role entitlement was acquired. They do not grant underlying Microsoft Entra RBAC authorization [R24].

**Q15. Can I use Report-only for a protected action and expect enforcement?**  
**Model answer:** No. The CA policy bound to an action must be **On** for protected action enforcement; it is deliberately piloted in an isolated lab [R13].

**Q16. Are recommended Conditional Access templates safe to enable without review?**  
**Model answer:** No. They accelerate a suggested baseline but still require a scope, exclusions, credential readiness, What If test, report-only analysis, and a rollback plan [R15].

**Q17. What's the difference between a template-generated policy and policy plans (Preview)?**  
**Model answer:** A standalone template produces policies from defined recommendations; a policy plan preview can group shared conditions and multiple independent rules. They have different interfaces and should not be conflated [R15][R25].

**Q18. How would an evangelist explain Conditional Access to the CEO?**  
**Model answer:** “It is our real-time access decision system. We judge who's accessing what, on which device, under which conditions, and require security proportional to that action, while ensuring hospitals and customers can still work.”

---

# 8. 🧹 Cleanup and Rollback

1. **Before any cleanup:** capture redacted confirmable evidence and the baseline State of every new policy.
2. Switch staging/test **Block** policies **Off first** and verify the expected test-user sign-in.
3. Set all ad hoc MFA/device/session test policies Off or Report-only, using the approved change register. Do **not** remove globally deployed protections outside the fictional lab.
4. Remove **protected action permission associations before disabling the corresponding CA policy or removing authentication context**, following Microsoft procedure [R13].
5. Unbind authentication context from a SharePoint test site or actual integrated lab app; only when no consumer relies on it, remove its CA policy/context.
6. Restore SharePoint unmanaged-device controls for the dedicated test tenant; confirm full/limited states match the original baseline.
7. Withdraw lab Intune compliance policies from disposable test devices only, and confirm the device still has a supported sign-in and management path.
8. Undo optional Defender for Cloud Apps reverse-proxy/session controls and CA session targeting after clearing pilot browser sessions.
9. Restore any CAE strict-location test policies and known lab users disabled during the critical-event test.
10. Disable/remove template-created test policies and optional preview policy-plan rules; ensure the original policy baseline was not overwritten.
11. Retest emergency access accounts, delegated admin break-glass alternatives and at least one ordinary test authentication path.
12. Audit **Entra ID → Monitoring & health → Audit logs**, record the actual cleanup actor/time and write `CLEANUP STATUS: COMPLETE / PARTIAL / BLOCKED` per tenant.
13. Never publish passwords, access tokens, retained cookies, actual tenant IDs, public egress IP mappings, customer data or live logs containing personal identifiers.

---

# 9. 📁 Suggested Repository Structure

```text
SC300-Entra-Conditional-Access-Architect-Evangelist/
├── README.md
├── evidence/
│   ├── LAB-01-runlog.md
│   ├── LAB-02-runlog.md
│   ├── LAB-03-runlog.md
│   ├── LAB-04-runlog.md
│   ├── LAB-05-runlog.md
│   ├── LAB-06-runlog.md
│   ├── LAB-07-runlog.md
│   ├── LAB-08-runlog.md
│   ├── LAB-09-runlog.md
│   ├── LAB-10-runlog.md
│   └── CAPSTONE-incident-report.md
├── architecture/
│   ├── zero-trust-access-matrix.md
│   ├── report-only-and-conflict-analysis.md
│   ├── device-vs-app-enforcement.md
│   └── ca-context-and-protected-action-ADR.md
├── governance/
│   ├── CA-policy-register.md
│   ├── CA-architecture-decision-record.md
│   ├── CA-template-review.md
│   ├── change-approval-register.md
│   └── rollback-evidence-policy.md
└── speaker-notes/
    └── sec-architect-and-evangelist-brief.md
```

---

# 10. 📚 Official Microsoft References

The following **Microsoft Learn primary sources** ground the technical design and portal procedures. They are changeable living articles; review support, release state and licensing when executing. The supplied SC-300 objective date is an **exam-framing constraint** and is not independently claimed as the publication date of these articles.

| Ref | Official Microsoft documentation | Primary labs |
|---|---|---|
| R01 | [Plan a Microsoft Entra Conditional Access deployment](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access) | 01, 02 |
| R02 | [Build Conditional Access policies and understand multiple-policy evaluation](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-policies) | 01, 02, 03 |
| R03 | [Grant controls: MFA, authentication strength, compliance, AND/OR](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant) | 03 |
| R04 | [Evaluate Conditional Access in report-only mode](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only) | 04 |
| R05 | [Conditional Access target resources and authentication context](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-cloud-apps) | 02, 08 |
| R06 | [Conditional Access What If tool](https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool) | 02, 04, 10 |
| R07 | [Conditional Access session controls](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-session) | 05, 06 |
| R08 | [Configure session lifetime and browser persistence](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-conditional-access-session-lifetime) | 05 |
| R09 | [SharePoint and OneDrive unmanaged-device access](https://learn.microsoft.com/en-us/sharepoint/control-access-from-unmanaged-devices) | 06 |
| R10 | [Use SharePoint app-enforced restrictions](https://learn.microsoft.com/en-us/sharepoint/app-enforced-restrictions) | 06 |
| R11 | [Continuous access evaluation (CAE) conceptual guide](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation) | 07 |
| R12 | [Developer guide to authentication context and claims challenges](https://learn.microsoft.com/en-us/entra/identity-platform/developer-guide-conditional-access-authentication-context) | 08 |
| R13 | [Add, test, remove protected actions](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/protected-actions-add) | 09 |
| R14 | [SharePoint authentication context configuration and limitations](https://learn.microsoft.com/en-us/sharepoint/authentication-context-example) | 08 |
| R15 | [Conditional Access policy templates](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-policy-common) | 01, 10 |
| R16 | [Create and manage authentication strengths](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strength-advanced-options) | 03 |
| R17 | [View applied Conditional Access details in sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/how-to-view-applied-conditional-access-policies) | 04 |
| R18 | [Audit Conditional Access policy changes](https://learn.microsoft.com/en-us/entra/identity/conditional-access/troubleshoot-policy-changes-audit-log) | 04 |
| R19 | [Understand authentication prompts and session lifetime](https://learn.microsoft.com/en-us/entra/identity/authentication/concepts-azure-multi-factor-authentication-prompts-session-lifetime) | 05 |
| R20 | [Require device compliance for cloud apps](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-device-compliance) | 06 |
| R21 | [Migrate away from retired approved client app grant control](https://learn.microsoft.com/en-us/entra/identity/conditional-access/migrate-approved-client-app) | 06 |
| R22 | [Monitor and troubleshoot CAE sign-ins and IP mismatch](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-continuous-access-evaluation-troubleshoot) | 07 |
| R23 | [Strictly enforce location with CAE (feature-state dependent)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation-strict-enforcement) | 07 |
| R24 | [Protected actions overview and supported permission categories](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/protected-actions-overview) | 09 |
| R25 | [Create Conditional Access policy plans from templates (Preview)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/how-to-create-conditional-access-policy-plan) | 10 advanced |

---

## ✅ Final Portfolio Completion Checklist

- [ ] All **10 technical actions** represented by individual manuals.
- [ ] Fictional people, processes and business risks architected end to end.
- [ ] At least one positive and one negative scenario stated for every lab.
- [ ] Entra user and app scope validated, exclusions independently verified.
- [ ] Grant, Block, authentication strength and AND/OR design demonstrated.
- [ ] What If, report-only, sign-in log and policy audit used together.
- [ ] Session frequency and persistence tested with exact client context.
- [ ] SharePoint limited mode distinguished from Intune compliant-device gate.
- [ ] CAE tested only where supported; actual response timing measured.
- [ ] Authentication context actually requested by SharePoint or compatible application.
- [ ] Protected action configured in correct sequence with CA policy **On**.
- [ ] Template policy and optional plan reviewed for default blast radius.
- [ ] SOC capstone and CAB evaluation completed with redacted true evidence.
- [ ] Rollback, final emergency sign-in and cleanup validated.

**Portfolio owner:** Megh Nath Manjhi  
**Target professional development:** Microsoft Security Architect | SC-300 | SC-100 progression | Security Evangelist  
**Disclaimer:** NMHFS, its staff and incidents are fictional. The guide does not imply Microsoft tenant deployment or executed lab evidence.
