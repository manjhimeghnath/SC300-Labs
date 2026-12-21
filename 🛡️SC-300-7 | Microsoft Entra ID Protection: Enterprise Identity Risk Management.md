# 🛡️ SC-300 | Microsoft Entra ID Protection: Enterprise Identity Risk Management

> **Microsoft Security Architect • Identity & Access Administrator • Security Evangelist**  
> **Advanced hands-on lab manual | Fictional enterprise | Zero Trust | Operational security**

![SC-300](https://img.shields.io/badge/Exam-SC--300-0078D4) ![SC-100](https://img.shields.io/badge/Architect-SC--100-512BD4) ![Portfolio](https://img.shields.io/badge/Portfolio-Security%20Evangelist-00875A) ![Status](https://img.shields.io/badge/Execution-Evidence%20Pending-orange)

| Document control | Detail |
|---|---|
| Main topic | **Implement authentication and access management (20–25%)** |
| Subtopic | **Manage risk by using Microsoft Entra ID Protection** |
| Exam reference | SC-300 skills measured **October 28, 2026** |
| Audience | Security architects, identity administrators, SOC analysts, Zero Trust consultants, evangelists |
| Environment | Isolated, fictional Northstar Meridian Health & Financial Services (NMHFS) lab |
| Coverage | **Five complete labs**, one per requested action; enterprise capstone; assessment; evidence register |
| Execution status | Instructions and expected outcomes only; **no actions or detections are claimed as executed** |
| Standards | Least privilege, emergency-access exclusions, change approval, zero-trust verification, documented rollback |

> **Exam accuracy note:** Microsoft's October 28, 2026 SC-300 study guide contains the five objectives below. The subtopic heading states 20–25%; the same study guide's summary table states 25–30% for the broader domain. This document retains the requested heading, rather than treating the two figures as interchangeable. [R01]

---

## 📑 Table of Contents

1. [Mission, Objectives, Success Criteria](#1--mission-objectives-and-success-criteria)
2. [Fictional Enterprise Scenario and Threat Model](#2--fictional-enterprise-scenario-and-threat-model)
3. [Reference Architecture and Decision Framework](#3--reference-architecture-and-decision-framework)
4. [Prerequisites and Lab Preparation](#4--prerequisites-and-lab-preparation)
5. [Lab 01: User Risk](#lab-01--implement-and-manage-user-risk)
6. [Lab 02: Sign-in Risk](#lab-02--implement-and-manage-sign-in-risk)
7. [Lab 03: MFA Registration and Campaigns](#lab-03--implement-and-manage-mfa-registration-and-campaigns)
8. [Lab 04: Risky Users and Risky Sign-ins](#lab-04--monitor-investigate-and-remediate-risky-users-and-sign-ins)
9. [Lab 05: Risky Workload Identities](#lab-05--monitor-investigate-and-remediate-risky-workload-identities)
10. [Enterprise Security Capstone](#5--advanced-enterprise-incident-capstone)
11. [Evidence Register and Validation Matrix](#6--evidence-register-and-validation-matrix)
12. [Architect and Evangelist Q&A](#7--architect-and-security-evangelist-interview-bank)
13. [Cleanup and Rollback](#8--cleanup-change-control-and-rollback)
14. [GitHub Repository Structure](#9--suggested-github-repository-structure)
15. [Official References](#10--official-microsoft-references)

---

## 1. 🎯 Mission, Objectives and Success Criteria

**Mission:** Architect and exercise an end-to-end identity threat defense program: **detect → assess → decide → challenge or block → investigate → contain → remediate → verify → learn**.

| Action from SC-300 scope | Lab | Business outcome | Acceptance evidence |
|---|---|---|---|
| Implement and manage user risk via ID Protection / Conditional Access | 01 | Adaptive identity recovery with reduced unauthorized access | Separate user-risk policy; report-only impact; approved enforcement test |
| Implement and manage sign-in risk via ID Protection / Conditional Access | 02 | Step-up authentication based on risky sessions | Separate sign-in-risk policy; CA evaluation; MFA challenge evidence |
| Manage MFA registration with authentication methods and registration campaigns | 03 | Establish secure, usable second-factor or passkey enrollment | Scoped method, campaign, registration report and user journey |
| Monitor, investigate and remediate risky users and sign-ins | 04 | Repeatable, auditable incident response | Case chronology, correlated sign-in evidence, justified disposition |
| Monitor, investigate and remediate risky workload identities | 05 | Protect nonhuman identities and automation | Service-principal risk workflow, scoped risk block, credential response |

### Definition of done

- [ ] All five labs have configuration screenshots and exported policy settings.
- [ ] Emergency-access accounts remain usable and independently audited.
- [ ] Risk controls are separated by **user risk**, **sign-in risk**, and **service-principal risk**.
- [ ] Test results distinguish **observed**, **not triggered**, and **not available**.
- [ ] Each incident ends with investigation notes, owner, remediation and rollback evidence.
- [ ] All credentials, IDs, logs and screenshots are sanitized before publication.

**Boundary:** Real Microsoft risk detections are service-calculated. Never manufacture an attack, intentionally leak credentials, bypass controls, or represent a report-only evaluation as an enforced result. Follow the supported risk simulation guidance only in an isolated authorized test tenant. [R02][R12]

---

## 2. 🏢 Fictional Enterprise Scenario and Threat Model

### 2.1 Northstar Meridian Health & Financial Services (NMHFS)

NMHFS is an **entirely fictional** organization with a central IT and security function in Bengaluru, operations in Paris and London, regulated clinical research collaborations, digital payments processing, and a Microsoft 365/Azure estate.

| Fictional person | Role / location | Access requirement | Security concern |
|---|---|---|---|
| **Asha Raman** | Chief Information Security Officer, Bengaluru | Governance, security risk decisions | Disconnected user and application-identity controls |
| **Marc Dubois** | IAM Architect, Paris | Authentication and Conditional Access design | Overly intrusive MFA and emergency-access lockout |
| **Nisha Kapoor** | SOC Incident Commander, Bengaluru | Risk alerts, Microsoft Sentinel investigations | No consistent triage or evidence handling |
| **Oliver Price** | Platform Engineering Lead, London | Data-import automation | Long-lived application credentials and excessive permissions |
| **Sophie Laurent** | Clinical researcher, Paris | Microsoft 365 and research application | Mobile sign-in anomaly, legitimate travel false positives |
| **Arun Mehta** | Payments operations analyst, Bengaluru | High-value financial application | Password compromise and incomplete MFA enrollment |
| **Maya Iyer** | Identity Helpdesk Lead, Bengaluru | Approved account recovery | Risk dismissals without documented verification |

### 2.2 Fictional technology inventory

| Component | Lab identifier | Description |
|---|---|---|
| Tenant | `nmhfs-lab.onmicrosoft.com` | Placeholder only; replace with genuine lab tenant |
| Pilot access group | `GRP-IDP-Pilot-Users` | Sophie, Arun and additional isolated accounts |
| Registration group | `GRP-IDP-Registration-Pilot` | Users eligible for method registration campaign |
| Emergency accounts | `breakglass01`, `breakglass02` | Separate verified emergency accounts; protected and monitored |
| Microsoft 365 | Exchange Online, SharePoint, Teams | Protected user resources |
| Application | `NMHFS-Research-Portal` | Fictional sensitive enterprise app |
| Workload app | `NMHFS-Research-ETL-Lab` | Single-tenant app and service principal for service-principal lab |
| SOC | Microsoft Sentinel + Defender XDR | Optional incident correlation, cross-product investigation |
| Governance | Microsoft Entra audit logs, change log | Evidence of control approval and incident decisions |

**Never use these strings as real verified domains, object IDs, tenants or users.** Create identifiers within your own authorized lab and record substitutions privately.

### 2.3 Business problems / security design responses

1. **High-risk user:** A suspected compromise persists across sessions. **Response:** CA user-risk control, secure remediation, containment and human investigation.
2. **Risky sign-in:** An anomalous authentication attempt may be attacker-driven. **Response:** MFA authentication strength, per-sign-in risk policy and monitored exception process.
3. **Enrollment gap:** A user cannot satisfy elevated-risk MFA. **Response:** pre-register methods; carefully scoped registration campaign and secure onboarding.
4. **SOC data fragmentation:** Alert, user, device, application and incident chronology diverge. **Response:** ID Protection reports, sign-in/audit log correlation and case ownership.
5. **Nonhuman identity compromise:** ETL service principal authenticates with a leaked secret. **Response:** workload-specific CA risk block, credential replacement, privilege reduction and redesign toward managed identity or federation where appropriate.

---

## 3. 🏗️ Reference Architecture and Decision Framework

### 3.1 Identity threat protection architecture

```mermaid
flowchart TB
  U[Workforce identities] --> EN[Microsoft Entra ID]
  ETL[Service principal: research ETL] --> EN
  EN --> RP[Microsoft Entra ID Protection\nRisk detections + reports]
  RP --> UR[User risk]
  RP --> SR[Sign-in risk]
  RP --> WR[Workload identity risk]
  UR --> CAU[Conditional Access\nUser risk policy]
  SR --> CAS[Conditional Access\nSign-in risk policy]
  WR --> CAW[Conditional Access for workload IDs\nService principal risk policy]
  CAU --> REC[Remediation / verified recovery]
  CAS --> MFA[MFA / authentication strength]
  CAW --> BLOCK[Block high-risk service principal]
  RP --> SOC[Microsoft Sentinel / Defender XDR\nOptional incident correlation]
  SOC --> IR[Human incident triage + response]
  REC --> AUD[Audit + evidence]
  MFA --> AUD
  BLOCK --> AUD
  IR --> AUD
```

### 3.2 Architect decision record

| Decision | Recommended approach | Why / limitation |
|---|---|---|
| User-risk trigger | Pilot **high**; adjust with data and risk appetite | Remediate only after sufficient confidence; CA user-risk condition distinct from sign-in risk. [R03] |
| User-risk grant | Prefer **Require risk remediation**, with method strength chosen for cohort | Covers password and passwordless flows; tenant support and account readiness must be checked. [R04] |
| Sign-in-risk trigger | Pilot **medium and high** | Step-up protects elevated-risk sign-ins; prerequisites include pre-registered MFA. [R05] |
| MFA method strategy | Authenticator / approved passkey; backup method and accessible recovery | Enrollment campaign is not a guarantee of actual completion. [R06] |
| Service principal control | Directly target eligible single-tenant service principal; **Block** on selected risk | User CA / MFA cannot protect a client-credentials identity; workload premium license required. [R08][R09] |
| False positive disposition | Investigate evidence then dismiss if genuinely safe | Never dismiss merely to suppress a dashboard alert. [R10][R11] |
| Impact review | Report-only, sign-in logs, staged rollout; change ticket | Report-only predicts policy effect but does not enforce or clear risk. [R03][R05] |

### 3.3 Risk workflow

```mermaid
flowchart TD
  A[Signal appears in ID Protection] --> B{Identity type?}
  B -->|User| C{User risk or sign-in risk?}
  B -->|Service principal| W[Workload identity investigation]
  C -->|User risk| D[Separate user-risk Conditional Access]
  C -->|Sign-in risk| E[Separate sign-in-risk Conditional Access]
  D --> F[Require secure remediation or block]
  E --> G[Require appropriate MFA or block]
  W --> H[Service principal risk-based block]
  F --> I[SOC investigation + evidence]
  G --> I
  H --> I
  I --> J{Compromised confirmed?}
  J -->|Yes| K[Contain, rotate/reset, revoke as supported, reduce privileges]
  J -->|No, evidence supports safe| L[Document and dismiss risk]
  K --> M[Validate state and audit]
  L --> M
```

---

## 4. ⚙️ Prerequisites and Lab Preparation

### 4.1 Licensing and role gates

- **Microsoft Entra ID P2** or an eligible suite is needed for full user identity-risk capabilities and risk-based Conditional Access. [R02][R03]
- **Microsoft Entra Workload Identities Premium** is required for workload-identity risk-based Conditional Access and full workload risk details. A user P2 entitlement alone is **not** a substitute. [R08][R09]
- **Conditional Access Administrator** creates or edits CA policies; **Authentication Policy Administrator** manages authentication methods; **Security Reader** can inspect risk reports; remediation requires an appropriately privileged administrator. [R03][R06][R10]
- Optional Sentinel/Defender XDR integration needs separate provisioning, workspaces, permissions, retention and licensing checks; they are **not prerequisites** for the core five labs. [R10]

### 4.2 Create pilot identities and groups

1. Open **https://entra.microsoft.com** and sign in to the dedicated lab tenant with an authorized administrative account.
2. Verify the **Directory + subscription** context shows the intended tenant.
3. Open **Entra ID > Groups > All groups > New group**.
4. Set **Group type = Security**, enter `GRP-IDP-Pilot-Users`, create it.
5. Repeat for `GRP-IDP-Registration-Pilot`.
6. Under **Entra ID > Users > All users**, create or identify authorized **test-only** equivalents of Sophie and Arun. Do **not** create a user in a real organization without approval.
7. Open each pilot group > **Members > Add members**, choose the intended test users, and save.
8. Provision a second test user **without** an existing Authenticator registration to test campaign eligibility; keep a separate recovery path available.
9. Check target user licensing, SSPR readiness, authentication methods and existing policies. Record existing policy IDs/names.
10. Confirm two high-assurance emergency access accounts are functional and excluded from the new user-based lab policies. Log the test without publishing secrets. [R03][R05]

**Evidence:** `E00-tenant-context.png`, `E00-pilot-groups.png`, `E00-policy-baseline.csv`, `E00-emergency-access-check.md`.

### 4.3 Readiness before each lab

- [ ] Administrative change approved; operations and helpdesk notified.
- [ ] No conflicting CA policy unintentionally blocks registration or login.
- [ ] Authentication methods for involved users are registered **before** enforcing risky sign-in prompts.
- [ ] Emergency exclusions reviewed as **user objects**, not guessed by display name.
- [ ] Clock and time zone in evidence recorded; UTC preferred for log correlation.
- [ ] Test accounts are disposable; any live-risk experiment has explicit approval.
- [ ] No attempt to force risk detection using attacker methods, leaked passwords, suspicious IP providers or uncontrolled traffic.

### 4.4 Recommended evidence folder and incident template

```text
Evidence/
  Lab-01-User-Risk/
  Lab-02-SignIn-Risk/
  Lab-03-Registration/
  Lab-04-SOC-Investigation/
  Lab-05-Workload-Risk/
  Capstone/
```

Each lab's `CASE-NOTES.md` should capture **ticket**, **owner**, **scope**, **before-state**, **changes**, **test observation**, **risk decision**, **rollback**, **UTC timestamps**, and **screenshots**. Only fictional/redacted data goes into GitHub.

---

# 🔬 ADVANCED HANDS-ON LAB MANUALS

## Lab 01 — Implement and Manage User Risk

**Action:** Implement and manage user risk by using Microsoft Entra ID Protection or Conditional Access policies.  
**Scenario:** Arun's account has a high-risk finding; risk decisions presently depend on a manually operated helpdesk queue. NMHFS wants self-remediation without preventing securely enrolled users from returning to work. [R03][R04]

**Design:** Start with a pilot, test policy evaluation, then move to a sanctioned production-ready design that scopes **high user risk**, excludes emergency accounts, and requires risk remediation.

### Phase A — Baseline the current risk posture

1. Sign in to **Microsoft Entra admin center** as **Security Reader** (or an authorized elevated role).
2. Navigate **ID Protection > Dashboard**; note the numerical totals and timestamp **actually shown**.
3. Open **ID Protection > Risky users**; filter by risk level and status. Open a real existing authorized test entry **only if one exists**.
4. Record `User risk`, `Risk state`, affected user, number of detections, and latest update without capturing sensitive personal data in the public portfolio.
5. Open **Entra ID > Conditional Access > Policies**; check legacy risk-related policies, conflicting password-change policy, temporary exemptions and existing report-only controls.
6. Check **Entra ID > Password reset** and method registration readiness for the pilot. Establish approved support recovery for passwordless and password-based users.
7. Attach policy baseline and a screenshot showing the chosen target / scope.

### Phase B — Create dedicated user-risk policy

1. Sign in with **Conditional Access Administrator** permissions.
2. Go to **Entra ID > Conditional Access > Policies > New policy**.
3. Name policy `CA-IDP-01-UserRisk-High-Remediate`.
4. Under **Users or workload identities**, select **Users**, then **Include > Select users and groups > GRP-IDP-Pilot-Users**. For this lab, scope the pilot; design an all-users rollout as a **separate approved change**.
5. Under **Exclude**, select **Users and groups**, then add verified emergency/break-glass accounts. Save the assignment.
6. Under **Target resources**, set **Include > All resources**.
7. Under **Conditions > User risk**, set **Configure = Yes**; select **High**; click **Done**.
8. Under **Access controls > Grant**, choose **Grant access > Require risk remediation**. Review the automatically selected **Require authentication strength** and select a strength supported by your pilot user's enrolled methods. Click **Select**.
9. Confirm the **Session > Sign-in frequency = Every time** behavior applied to this control. Do not attempt to remove its mandatory setting. [R04]
10. In **Enable policy**, select **Report-only** and click **Create**.
11. Reopen the policy and take screenshots of **Users**, **Target resources**, **Conditions**, **Grant**, **Session**, and **State**.

### Phase C — Controlled validation and promotion

1. Navigate to **Entra ID > Conditional Access > What If** (where available). Choose a pilot user and the relevant resource, then evaluate the target context. This is a **policy-scoping check**, not a simulated identity-risk detection.
2. Open **Entra ID > Monitoring & health > Sign-in logs**. Choose a pilot sign-in, then **Conditional Access** and **Report-only** tabs.
3. Where a genuine authorized high-user-risk event is present, confirm that the policy is listed and examine the **reported** outcome. If no event exists, mark **NOT TRIGGERED** and do not fabricate evidence.
4. Verify user recovery path with a safe, non-risky registered pilot user. Note that simply signing in does **not** prove the risky-user remediation branch executed.
5. With change approval and functional emergency access, change policy from **Report-only** to **On**, **once the real evaluation and recovery tests meet acceptance criteria**. Otherwise leave report-only.
6. Where an approved genuine risk event exists and the affected user meets the remediation requirements, document observed successful secure recovery and confirm risk status changes in **Risky users**.
7. Validate the user can access only expected resources; record sign-in log correlation and ticket closure.

### Expected outcomes / positive and negative tests

- ✅ A high-risk supported pilot user is evaluated by the designed policy; eligible secure remediation is enforced **only if a matching risk event occurred with policy On**.
- ✅ Emergency accounts are excluded and their access recovery works.
- ✅ A normal-risk control user is not needlessly interrupted by this specific *risk-triggered* rule.
- ❌ A user lacking the required methods may need helpdesk intervention instead of autonomous recovery.
- ❌ **Report-only evidence is not evidence of a completed password change or cleared risk.**

### Troubleshooting

| Symptom | Investigate | Corrective action |
|---|---|---|
| Policy not evaluated | Scope, user identity, resource, risk level, sign-in log CA tab | Fix membership / conditions after reviewing other policies |
| User stuck in remediation | Registered methods, recovery configuration, password vs passwordless flow | Execute approved identity verification and recovery process |
| Unexpected deny | Other CA blocks, emergency exclusion, sign-in details | Correct specific blocking policy, not the whole CA estate |
| Risk remains | Multiple active detections / ongoing incident | Reopen incident and investigate; do not dismiss as shortcut |

**Rollback:** Open CA policy > **Edit > Enable policy = Off**; preserve evidence and escalation rationale, then review user-risk recovery and existing policy dependencies.  
**Evidence:** `E01-user-risk-policy.png`, `E01-risk-evaluation.png`, `E01-recovery-case.md`, `E01-rollback.png`.  
**Architect message:** Risk conditions do not replace incident investigation. They reduce exposure until the identity is verified and recovered.  
**Evangelist message:** “Verify identity when risk increases; do not punish every login equally.”

---

## Lab 02 — Implement and Manage Sign-in Risk

**Action:** Implement and manage sign-in risk by using Microsoft Entra ID Protection or Conditional Access policies.  
**Scenario:** Sophie travels from Paris to London; an atypical sign-in may be legitimate, while other anomalies warrant an immediate MFA challenge. NMHFS must not conflate one risky *session* with a compromised *identity*. [R05]

### Phase A — Prepare a reliable MFA path

1. Confirm Sophie-equivalent test user belongs to `GRP-IDP-Pilot-Users`.
2. In **Entra ID > Authentication methods > Policies**, verify a supported MFA method is enabled for the pilot user.
3. Have the pilot user open **https://mysignins.microsoft.com/security-info** and register a suitable method using approved onboarding procedures.
4. Confirm registration in **Entra ID > Authentication methods > Activity > Registration details** (or the equivalent current report).
5. Document what an unregistered user would experience: **a risky elevated sign-in can be blocked rather than allowing MFA enrollment**. [R05]
6. Compare existing policies to ensure the pilot will not be blocked by an unrelated rule.

### Phase B — Create separate sign-in-risk Conditional Access policy

1. As **Conditional Access Administrator**, go to **Entra ID > Conditional Access > Policies > New policy**.
2. Name `CA-IDP-02-SignInRisk-MediumHigh-MFA`.
3. **Users or workload identities > Users > Include > Select users and groups**: choose `GRP-IDP-Pilot-Users`.
4. **Exclude > Users and groups**: select approved emergency access accounts.
5. **Target resources > All resources**.
6. **Conditions > Sign-in risk > Configure = Yes**; choose **Medium** and **High** and select **Done**.
7. **Grant > Grant access > Require authentication strength**; select the built-in **Multifactor authentication** strength. Confirm the selection.
8. **Session > Sign-in frequency**: select **Every time**, then save session control. [R05]
9. Set **Enable policy = Report-only** and **Create**.
10. Record the policy's assignments, levels, grant and mode. Check that user-risk and sign-in-risk are **two different policies**, not combined in one. [R02]

### Phase C — Validate, troubleshoot and enforce

1. Read **ID Protection > Risky sign-ins** to see whether there are genuine authorized test events. Identify event ID, risk level, app and policy result.
2. Open matching **Entra ID > Monitoring & health > Sign-in logs** entry; inspect **Risk**, **Authentication details**, **Conditional Access**, and report-only results.
3. Examine the **What If** assignment outcome for pilot and control users, but do **not** claim it can manufacture a risk condition.
4. If there is no elevated-risk event, mark the trigger test **NOT OBSERVABLE** and keep a documented test limitation.
5. With explicit approval and completed pilot readiness, edit policy to **On**. Do not expand to all users as part of the lab.
6. On a naturally occurring qualifying sign-in, verify actual prompt / block disposition and time correlation. Validate that an eligible completed MFA satisfies the policy; record the observed value only.
7. Check a normal-risk sign-in, and separately confirm emergency exclusion.
8. Review helpdesk feedback, signs of repeated failures and changes in registration coverage.

### Security tests

| Test | Expected interpretation |
|---|---|
| Normal-risk enrolled pilot | No challenge **from this risk-specific policy alone** |
| Medium/high-risk enrolled pilot | MFA authentication strength required when policy is On |
| Elevated-risk **unenrolled** pilot | May be blocked; **AADSTS53004** is documented for risky sign-ins during unregistered MFA flow [R05] |
| Emergency account | Not included in newly created pilot policy |
| Report-only scenario | Logs evaluation but no MFA demand from this policy |

### Troubleshooting / rollback

- **Missing risk:** Detections are provider-calculated and may not exist in an ordinary lab. Do not create malicious sign-in behavior to force the dashboard.
- **MFA prompt absent:** Check authentication details (existing satisfied claims), other policies, risk level and actual policy state.
- **Unexpected block:** Check sign-in error, registration, grant/strength, and additional CA policies; investigate before widening exclusions.
- **Rollback:** Edit `CA-IDP-02...` > **Enable policy = Off**; log change and re-test a normal sign-in.

**Evidence:** `E02-signin-policy.png`, `E02-auth-method-prereq.png`, `E02-signin-log-details.png`, `E02-test-matrix.md`.  
**Architect message:** User risk scores identity compromise; sign-in risk assesses the individual authentication event.  
**Evangelist message:** “Step up authentication precisely where the sign-in risk demands it.”

---

## Lab 03 — Implement and Manage MFA Registration and Campaigns

**Action:** Implement and manage MFA registration by using authentication methods and registration campaigns.  
**Scenario:** The health and finance workforce includes staff using only weak/unregistered methods. A risk-based challenge is ineffective unless users are enrolled securely ahead of time. [R06][R07]

**Design nuance:** The current registration campaign supports **Microsoft Authenticator** and **passkey (FIDO2)** targeting, **one targeted method at a time**. Setup uses the Authentication methods policy; campaign prompts require eligible interactive logins. [R06]

### Phase A — Enable Microsoft Authenticator for the right users

1. As **Authentication Policy Administrator**, sign in to **Microsoft Entra admin center**.
2. Open **Entra ID > Authentication methods > Policies**.
3. Choose **Microsoft Authenticator**.
4. Select **Enable = Yes** (or equivalent enabled-state control).
5. Under target users/groups, choose **Select groups** and `GRP-IDP-Registration-Pilot` rather than unreviewed **All users**.
6. In authentication mode, select **Any** or **Push** for this Authenticator campaign. **Passwordless-only** is not eligible for the Authenticator nudge according to the registration campaign prerequisites. [R06]
7. Review location/application context options if present and save.
8. Confirm the participating user can use an existing permitted MFA method for the campaign verification step; have fallback helpdesk onboarding available.
9. Capture the before/after policy configuration.

### Phase B — Configure and pilot an Authenticator registration campaign

1. Navigate to **Entra ID > Authentication methods > Registration campaign** (portal labels can vary by release).
2. Review existing state before editing (`Disabled`, `Enabled`, or `Microsoft managed`).
3. For a deliberately scoped admin-managed exercise, set **State = Enabled**.
4. Choose **Authentication method = Microsoft Authenticator**.
5. Choose **Users / Include = GRP-IDP-Registration-Pilot** and explicitly exclude emergency accounts if they are otherwise in scope.
6. Set **Days allowed to snooze = 1** and **Limited number of snoozes = Enabled** as the *fictional pilot decision*. Document approved user-support rules; settings are configurable in Enabled state. [R06]
7. Review targeting, then **Save**.
8. Ask a pilot user who lacks Authenticator push registration to sign in interactively and satisfy an already supported MFA method.
9. If correctly eligible, observe the **Set up Microsoft Authenticator** nudge; choose **Next**.
10. Follow the Authenticator app's on-screen registration, QR/match confirmation and final completion prompts. Never save a QR or secret to GitHub.
11. Open **https://mysignins.microsoft.com/security-info** to confirm the method is registered.
12. In **Entra ID > Authentication methods > Activity > Registration details**, find the pilot user and confirm method coverage.
13. Repeat with an already enrolled control user and document the **absence** of a redundant nudge.

### Phase C — Advanced passkey registration campaign (controlled alternative)

> **Alternative configuration:** Perform this phase only after recording or ending the Authenticator campaign; a single registration campaign targets **one** method at a time. [R06]

1. Open **Entra ID > Authentication methods > Policies > Passkey (FIDO2)**.
2. Enable the method for `GRP-IDP-Registration-Pilot` using the applicable passkey profile(s).
3. In the passkey policy, enable **Allow self-service setup** and save. Check organizational allowed key, attestation and profile requirements with the current product guidance.
4. Return to **Authentication methods > Registration campaign**.
5. Set **State = Enabled**, **Authentication method = Passkey (FIDO2)**, and retain the approved pilot includes/excludes.
6. Save; have an eligible pilot user complete an interactive sign-in with MFA.
7. When the passkey prompt appears, select **Next**, choose supported provider or security key, complete device verification, name the passkey and finish.
8. Validate the new method in **Security info** and the **Authentication methods activity report**. Check that the registered passkey satisfies the **passkey profile**; a user can continue to be nudged if other assigned profiles remain unsatisfied. [R06]
9. Verify the newly registered passkey with an approved standard login, without disabling the user’s backup recovery method.
10. At the end, restore the approved campaign method/state; avoid leaving a temporary alternate nudge deployed across the tenant.

### Phase D — Register security information securely

1. Navigate to **Entra ID > Conditional Access > Policies > New policy**.
2. Name `CA-IDP-03-SecurityInfo-Registration-Pilot`.
3. Include only `GRP-IDP-Registration-Pilot` and exclude emergency accounts.
4. Under **Target resources / Cloud apps or actions**, select **User actions > Register security information** and save.
5. Under **Grant**, select **Require multifactor authentication**; if some genuine new users cannot satisfy MFA, architect a supported **Temporary Access Pass** onboarding path first. [R13]
6. Keep the policy **Report-only** initially; validate with a test user at **https://mysignins.microsoft.com/security-info**.
7. Confirm no conflicting Conditional Access policy prevents first-time registration.
8. Promote only with approved user onboarding and recovery testing, otherwise leave it report-only or disabled.

### Validation matrix

| User case | Expected result |
|---|---|
| Eligible user without Authenticator push | Prompted to enroll after supported MFA during eligible sign-in |
| User already enrolled in target method | Should not receive same registration nudge |
| User unscoped to method policy | Not correctly eligible for that method campaign |
| Passkey registered but assigned profile unmet | Prompt may continue until applicable profile requirements satisfied |
| Campaign toggled to Disabled | Campaign-specific prompts stop; other security-info requirements may remain |

### Troubleshooting / rollback

- **No prompt:** Confirm group membership, enabled method, current registration, interactive MFA, campaign state and overlapping CA registration policy.
- **Too many prompts:** Examine snooze settings and multiple passkey profiles.
- **Registration fails:** Check device/browser/provider compatibility, permitted keys and user recovery before troubleshooting production sign-ins.
- **Rollback:** Restore original method and campaign states; document effect on legitimate users and preserve successful registrations unless formally approved for removal.

**Evidence:** `E03-auth-method-policy.png`, `E03-campaign-config.png`, `E03-user-journey-redacted.png`, `E03-registration-report.csv`, `E03-passkey-alternative.md`.  
**Architect message:** Enrollment readiness is a prerequisite for reliable risk-based authentication.  
**Evangelist message:** “Strong authentication starts before the emergency.”

---

## Lab 04 — Monitor, Investigate and Remediate Risky Users and Sign-ins

**Action:** Monitor, investigate and remediate risky users and risky sign-ins.  
**Scenario:** The SOC receives a high-risk Arun case plus a questionable Sophie sign-in. NMHFS needs substantiated dispositions: **confirmed compromised**, **dismissed after evidence**, or **remediated**, rather than mass dismissal. [R10][R11]

### Phase A — Set up an auditable case

1. Open an internal test incident `NMHFS-INC-IR-001` with owner **Nisha Kapoor** and incident classification **Identity-risk investigation**.
2. Record showing user IDs, UPNs, workload, UTC time ranges, detection reason and app name in an **internal restricted worksheet**, never in public screenshots.
3. As **Security Reader**, go to **ID Protection > Dashboard** and identify relevant risk totals.
4. Browse to **ID Protection > Risky users**; use filters for *high/medium risk*, *risk state*, and target test identity if present.
5. Select the user; review **Risk details**, linked risk detections and available risk history.
6. Open **ID Protection > Risky sign-ins**; filter by target user, app and time window; review **Risk level**, **Risk detail**, **Conditional Access**, source information and sign-in outcome.
7. Open **ID Protection > Risk detections** for correlated reasons; note whether detections are timely, retrospective or already remediated.
8. Export authorized data via the report download tool if available, redact it, and attach an internal case version. [R10]

### Phase B — Correlate authentication and audit evidence

1. Open **Entra ID > Monitoring & health > Sign-in logs**.
2. Locate the matching sign-in using user ID and timestamp.
3. Review **Status**, **Location**, **IP**, **Application**, **Client app**, **Device**, **Authentication details** and **Conditional Access** evaluation.
4. Compare the risking sign-in with the same user's known-good baseline; avoid treating travel or an unfamiliar IP as definitive compromise by itself.
5. Open **Entra ID > Monitoring & health > Audit logs** and examine recent sensitive changes: method additions, privileged role assignments, application consent, account disablement or configuration edits.
6. If integrated, open your approved **Microsoft Sentinel** or **Defender XDR** investigation view and correlate with available incidents and sign-in telemetry; verify connector availability and permissions first. [R10]
7. Create a concise timeline: initial signal, protected resource, policy response, suspicious changes, analyst decision, containment and recovery.
8. Record alternative explanations and missing facts instead of forcing a compromise conclusion.

### Phase C — Decide and respond, branch by evidence

**Branch 1: Evidence establishes compromise (authorized incident response).**

1. Escalate to the Incident Commander and approve containment per NMHFS change/incident procedure.
2. Open affected user in **Entra ID > Users**, use **Block sign-in** if immediate containment is justified; coordinate with running business processes.
3. Use the user action to **Revoke sessions** when appropriate; record that existing token/session behavior depends on supported resource and client semantics.
4. Perform a verified account recovery: administrator reset or supported secure self-remediation, re-establish strong authentication methods and inspect any suspect method registrations.
5. In **ID Protection > Risky users**, choose **Confirm user compromised** only when evidence supports it; record action authorization and timestamp. [R11]
6. Validate permissions, downstream sessions, recovery methods and user sign-ins; unblock only after security approval.
7. Confirm whether risk state was remediated. Do **not** automatically dismiss a confirmed compromise because an account was reset.

**Branch 2: Evidence establishes probable false positive.**

8. Document reason, corroborating approved user information, device and travel context, and SOC reviewer.
9. Where authorized, choose **Dismiss user risk** or the corresponding dismiss/confirm action in the risk report.
10. Record the disposition and ensure no separately suspicious sign-in/detection was ignored. [R11]

**Branch 3: Evidence inconclusive.**

11. Leave incident open for further review, restrict sensitive actions as needed under approved policy and request additional verification.
12. Escalate unusual repeated detections or compromised resources instead of prematurely clearing the risk.

### Phase D — Read-only PowerShell investigation (optional)

Use Microsoft Graph PowerShell with the minimum delegated scopes permitted. Commands below **retrieve**, not change, risk status. [R14]

```powershell
# Run only in a TEST tenant with approved role and consent.
Install-Module Microsoft.Graph -Scope CurrentUser
Connect-MgGraph -Scopes "IdentityRiskEvent.Read.All","IdentityRiskyUser.Read.All"
Get-MgContext | Select-Object TenantId, Account, Scopes

# Inspect only; do not export secrets or personal data to public repos.
Get-MgRiskyUser -Top 20 |
  Select-Object Id, UserDisplayName, RiskLevel, RiskState, RiskLastUpdatedDateTime

Get-MgRiskDetection -Top 20 |
  Select-Object Id, UserDisplayName, RiskType, RiskLevel, DetectedDateTime

Disconnect-MgGraph
```

> **Important:** If a command is unavailable in your installed SDK version, inspect the corresponding Microsoft Graph command documentation and module exposure. Do not switch to broad write scopes just to obtain read-only evidence.

### Positive / negative case tests

- ✅ Case notes trace the report → sign-in → audit record → supported containment/recovery → final disposition.
- ✅ A safe, verified false positive is dismissed **only after** documenting why.
- ✅ Status of an active genuine risk is reported without claiming resolution until the report reflects it.
- ❌ A dismissed risk is **not** evidence that attacker actions were never performed.
- ❌ A missing risk record is **not** permission to fabricate a demonstration detection.

### Troubleshooting / rollback

- **Report empty:** Verify license, role, tenant, time window, filters and data availability. Record **NO FINDING** when appropriate.
- **Missing buttons:** Check whether current role supports dismiss, reset or policy edit. Security Reader is not a remediation administrator. [R11]
- **Risk returns:** Investigate other detections, incomplete recovery, malicious methods or ongoing suspicious activity.
- **Rollback:** An incident confirmed as compromised should **not** be undone just to restore lab baseline. Reverse only temporary account containment after documented clearance; read-only exports require no rollback.

**Evidence:** `E04-risky-user-details-redacted.png`, `E04-risky-signin-redacted.png`, `E04-audit-correlation.md`, `E04-case-disposition.md`, `E04-graph-redacted.txt`.  
**Architect message:** A risk score drives triage, but a defensible remediation decision requires context.  
**Evangelist message:** “Trust the signal enough to investigate; trust the person only after verification.”

---

## Lab 05 — Monitor, Investigate and Remediate Risky Workload Identities

**Action:** Monitor, investigate and remediate risky workload identities.  
**Scenario:** Oliver discovers that `NMHFS-Research-ETL-Lab` authenticates using an expiring application secret and can read additional resources. The SOC must be ready for workload identity risk even though service principals have **no interactive MFA**. [R08][R09]

> **Scope constraints:** Risk-based workload CA currently applies to **directly selected eligible single-tenant service principals**; it does not cover managed identities, Microsoft/third-party multitenant SaaS apps, or group-indirect service principals. Do not attempt to apply a user-risk CA policy to protect a service principal. [R08][R09]

### Phase A — Create isolated single-tenant workload sample

1. Sign in to **Microsoft Entra admin center** as an authorized application administrator in the **lab tenant**.
2. Go to **Entra ID > App registrations > New registration**.
3. Enter `NMHFS-Research-ETL-Lab`; select **Accounts in this organizational directory only (Single tenant)**.
4. Select **Register** and record **Application (client) ID**, **Directory (tenant) ID**, and registration object ID in internal lab notes.
5. Browse **Entra ID > Enterprise applications > All applications** and open the related enterprise application.
6. On its **Overview**, record the **Object ID of the service principal**. This is **not** the app registration object ID and is the identity used for workload policy assignment. [R09]
7. In a real rollout, prefer managed identity or workload identity federation where they meet application requirements. For this single-tenant **service-principal risk** lab, retain the service principal to exercise the supported policy target. [R08]
8. Avoid creating a credential until a legitimate authorized test needs one. If needed, use an approved short-lived certificate credential and a narrow, harmless test resource with least privilege; protect the private key and never publish it.
9. Record baseline application API permissions, granted resources, owners and current credential expiry dates. Obtain a separate application-owner approval before changing existing access.

### Phase B — Examine risk visibility and licensing

1. Check that **Workload Identities Premium** is active for the tenant; record subscription eligibility, not pricing assumptions.
2. As **Security Reader**, open **ID Protection > Risky workload identities**.
3. Examine any authorized lab record and its risk level, state and detections. If none exists, deliberately record **NO RISK DETECTION PRESENT**.
4. Open **ID Protection > Risk detections > Workload identity detections**, where surfaced in the current UI.
5. Record principal name, sign-in anomalies, latest detection, risk state and possible owner; review associated credential or permission changes.
6. Open **Entra ID > Monitoring & health > Sign-in logs > Service principal sign-ins** and inspect any valid authorized test traffic.
7. Document that workload detections include suspicious sign-ins, leaked application credentials, threat intelligence and abnormal application/Graph behavior when signals exist. [R08]

### Phase C — Create service-principal risk CA policy

1. Sign in with **Conditional Access Administrator** plus required workload licensing.
2. Go to **Entra ID > Conditional Access > Policies > New policy**.
3. Name `CA-IDP-05-WorkloadRisk-High-Block`.
4. Under **Users or workload identities**, set **What does this policy apply to? = Workload identities**.
5. Under **Include**, choose **Select service principals** and directly pick `NMHFS-Research-ETL-Lab`'s **enterprise application service principal**.
6. Under **Target resources > Include**, choose **All resources**.
7. Under **Conditions > Service principal risk**, set **Configure = Yes** and select **High**. Click **Done**.
8. Under **Grant**, select **Block access**. Workload risk-based CA offers **Block** rather than user MFA grants; service principals cannot complete MFA. [R09]
9. Set policy state to **Report-only**, review every scope, then **Create**.
10. Reopen policy and capture target service principal, risk level, target resources, block grant and report-only state.
11. In **Service principal sign-ins**, check **Conditional Access** and **Report-only** tabs of relevant records. If no service principal risk is observable, record exactly that.
12. Promote the policy to **On** **only after** owner approval, service-operation dependency analysis and recovery readiness; never intentionally compromise a principal merely to test blocking.

### Phase D — Workload alert triage and credential remediation drill

1. Open a new case `NMHFS-INC-WI-002` and assign Oliver and Nisha as application and SOC counterparts.
2. In **Risky workload identities**, select a real relevant detection **only if available**.
3. Check authorizing application owner, business purpose, last observed successful/failed sign-ins, authentication method, IP/network, resource ID, recent permissions grants, audit trail and credential updates.
4. Compare observed API activity with the documented ETL workflow. Unknown scopes or directory-wide access require review.
5. If compromise is corroborated, use the report's **Confirm compromised** action with proper approval; consider **Disable service principal** for containment if business recovery arrangements exist. [R08]
6. Inventory application **AND service principal** credentials, including certificates and secrets; identify where they are consumed.
7. Provision a *new* certificate credential through approved application-credential workflow, update the consuming test automation securely, and prove the replacement works before deleting the former credential when feasible.
8. Remove the compromised or obsolete credential(s); if compromised, consider removing **all existing** credentials after the replacement/restore plan is ready. [R08]
9. Rotate related **Azure Key Vault secrets** and review roles, consent grants and resource permissions that principal had access to; remove unjustified scope.
10. Verify expected workload function and check sign-in records after change. Record actual risk state and workload CA evaluation.
11. Where a detection is conclusively harmless, choose **Dismiss** with case evidence rather than unnecessary disruption.
12. Close case only after containment, updated owner/credential inventory, evidence preservation and post-incident lessons.

### Positive / negative tests

| Test | Expected |
|---|---|
| Pilot policy targets eligible single-tenant service principal directly | Scope saved; logged against applicable principal token requests |
| Managed identity used as a target | **Not supported** by workload CA policy in this scope [R09] |
| Service principal placed only in user/group policy | **Not protected** as intended [R09] |
| Matching high-risk principal under enforced policy | Access blocked for supported service principal request |
| No risk present | No forced detection, no invented block; policy state and readiness remain verifiable |
| Credential replacement | Harmless workload test continues with new credential; old credential removed safely |

### Troubleshooting / rollback

- **Cannot create workload policy:** Check Workload Identities Premium eligibility and administrator role; don't substitute user licensing.
- **Wrong app chosen:** Cross-check **Enterprise applications > Object ID**, not **App registrations > Object ID**.
- **Policy not evaluated:** Verify supported single-tenant principal, direct policy assignment, risk level, tenant and actual sign-in time.
- **Service outage after credential removal:** Restore *approved* credential configuration through the owner recovery procedure, not the compromised key; contact application owner.
- **Policy rollback:** Change workload policy **Enable policy = Off** and validate authorized test service-principal sign-ins. Do not re-add compromised secrets simply to make the lab green.

**Evidence:** `E05-app-and-sp-objectids-redacted.png`, `E05-wi-risk-report.png`, `E05-workload-ca.png`, `E05-serviceprincipal-signin.png`, `E05-credential-rotation-checklist.md`.  
**Architect message:** Nonhuman access needs risk-based containment and credential hygiene, not human MFA.  
**Evangelist message:** “A machine identity is still an identity, and its privileges must be earned, reviewed and revocable.”

---

## 5. 🚨 Advanced Enterprise Incident Capstone

### Incident: *Research-to-Payments identity risk escalation*

**Fictional narrative:** External risk intelligence suggests Arun's credentials may be exposed; Sophie has an unusual sign-in during legitimate travel; `NMHFS-Research-ETL-Lab` is reported for anomalous service-principal behavior. Investigators must avoid interpreting correlation as proof of a coordinated breach.

### Capstone attack-surface map (non-operational)

```mermaid
sequenceDiagram
  participant User as Workforce user
  participant Entra as Entra ID + ID Protection
  participant CA as Conditional Access
  participant SOC as SOC analyst
  participant App as Workload service principal
  User->>Entra: Authorized sign-in
  Entra->>CA: User and sign-in risk signals
  CA-->>User: Allow, step-up MFA, remediation, or block
  Entra-->>SOC: Risk records and sign-in evidence
  App->>Entra: Authorized workload token request
  Entra->>CA: Service principal risk signal
  CA-->>App: Allow or block based on workload policy
  SOC->>SOC: Correlate context and validate detection
  SOC-->>Entra: Approved containment / remediation decision
  Entra-->>SOC: Auditable updated risk and access state
```

### Exercise runbook

1. **Prepare:** Verify labs 01–05 policy inventory, emergency access tests, application owner, incident commander and evidence directory.
2. **Observe:** Read live available test-tenant risk records; **do not generate harmful identity events**. Use prepared *fictional case cards* for tabletop-only portions where no true risk exists.
3. **Classify:** Separately assign categories **user risk**, **sign-in risk**, and **workload identity risk**.
4. **Correlate:** Find Entra ID risky users, risky sign-ins, detections, service principal sign-ins and audit changes for any real authorized events.
5. **Decide:** For each subject, log competing hypotheses and evidence supporting genuine compromise or false positive.
6. **Contain:** Use targeted CA, user sign-in blocking/session revocation, or service-principal disablement where an authorized incident actually warrants it.
7. **Remediate:** Recover user accounts, re-register strong authentication methods, rotate vulnerable application credentials and remove excess permissions.
8. **Validate:** Re-check reported risk states, sign-in outcomes, CA enforcement evidence, authorized application operation and absence of unexpected access.
9. **Govern:** Capture business owner sign-off, post-incident control gaps, corrected documentation and rollback status.
10. **Present:** Deliver a short executive brief explaining what the architecture prevented, what was **not observable** in the isolated lab and what still requires operational monitoring.

### Tabletop case cards (fictional, NOT actual detections)

| Case | Fictional observation | Correct architect choice | Verification |
|---|---|---|---|
| `IR-001` | Arun user risk = high and authenticated session present | Apply user-risk recovery + verify related security changes | Recorded user-risk state and control enforcement, if observable |
| `IR-002` | Sophie medium sign-in risk from travel | Step-up MFA and investigate baseline before declaring compromise | User narrative, authentication detail and sign-in policy |
| `WI-003` | Research ETL service principal high risk | Block eligible principal, investigate credentials and permission changes | Workload CA state, owner-run recovery, credential inventory |
| `IR-004` | Admin claims 'all fine' because alerts dismissed | Reject unsupported closure; request supporting evidence and independent review | Audit of risk disposition and case chronology |

### Capstone scorecard

| Control objective | Pass criteria | Actual result |
|---|---|---|
| Risk types distinguished | Three different investigation and CA routes | `PENDING` |
| User recovery | Approved and documented recovery, or tabletop correctly identified as not testable | `PENDING` |
| Sign-in risk | No forced-risk simulation; realistic CA policy tested using available evidence | `PENDING` |
| Auth method coverage | Registration report and sign-in readiness checked | `PENDING` |
| Workload protection | Eligible principal targeted directly; risk-block control documented | `PENDING` |
| SOC forensic discipline | Evidence-backed disposition with UTC timeline | `PENDING` |
| Business continuity | Emergency access and app-owner rollback ready | `PENDING` |

---

## 6. 📸 Evidence Register and Validation Matrix

| Evidence ID | Requirement | Suggested artifact | Measured outcome |
|---|---|---|---|
| `E00` | Tenant / pilot readiness | Group, license, existing policy and exclusion proof | Configured / missing |
| `E01` | User-risk CA | Policy conditions, user pilot, report-only and enforcement only if safe | Observed / not triggered |
| `E02` | Sign-in risk | Policy, MFA readiness, sign-in CA details | Observed / not triggered |
| `E03` | Registration | Target method + campaign + anonymized completion report | Registered / not registered |
| `E04` | User/sign-in investigation | Risk detail, case record, evidence-linked decision | Remediated / dismissed / inconclusive |
| `E05` | Workload risk | Direct SP assignment, risk report, rotation evidence | Observed / no risk present |
| `ECAP` | Capstone | Incident chronology, findings, owner sign-off | Passed / partially demonstrated |

### Screenshot conventions

```text
E01-01-UserRiskPolicy-ReportOnly.png
E01-02-UserRisk-Conditions.png
E02-01-SignInRisk-MFA-Strength.png
E03-01-RegistrationCampaign-Scoped.png
E03-02-AuthenticationMethodsActivity-Redacted.png
E04-01-RiskyUser-Case-Redacted.png
E05-01-WorkloadRisk-CA-Policy.png
ECAP-01-IncidentTimeline-Redacted.md
```

**Privacy guardrails:** redact user principal names, IP addresses tied to real persons, tenant IDs, object GUIDs, tokens, account recovery codes, sensitive application names and secrets before public upload. Store unredacted incident evidence only in an approved restricted internal system.

---

## 7. 🎙️ Architect and Security Evangelist Interview Bank

### Q1. What distinguishes user risk from sign-in risk?
**Model answer:** User risk describes likelihood the identity is compromised; sign-in risk describes likelihood a particular authentication request was not made by its legitimate owner. Keep separate CA conditions, controls, evidence and response paths. [R02]

### Q2. Why not combine user-risk and sign-in-risk conditions in one policy?
**Model answer:** Microsoft recommends separate policies. Combining conditions can create unintended conjunction behavior and make both response and troubleshooting less transparent. [R02]

### Q3. Why should risk policies start in report-only mode?
**Model answer:** It helps reveal expected matches and exceptions before enforcement. Report-only **does not** prove recovery or MFA challenge execution. Approve rollout only after identity readiness, break-glass assurance and real validation. [R03]

### Q4. What is the advantage of Require risk remediation?
**Model answer:** It provides a secure user-risk remediation option across password-based and passwordless cohorts, with an appropriate authentication strength. It requires readiness and separate monitoring of actual outcome. [R04]

### Q5. Why can an elevated-risk user see AADSTS53004?
**Model answer:** A user insufficiently registered for MFA cannot perform enrollment during a risky sign-in under applicable safeguards, so access can be blocked. Solve the enrollment problem before an incident. [R05]

### Q6. Are MFA registration campaigns the same as effective MFA enforcement?
**Model answer:** No. A campaign nudges eligible users to register a targeted method after an interactive MFA sign-in; CA policies and authentication strengths enforce access requirements. [R06]

### Q7. Can one registration campaign target Authenticator and passkeys concurrently?
**Model answer:** No, the campaign targets a single method at a time. Decide the cohort goal, enable the method policy, monitor enrollment and use an approved transition. [R06]

### Q8. What is a defensible false-positive determination?
**Model answer:** Corroborated user, device, app, travel and audit information with a documented case owner; never a bare assumption that the alert is inconvenient. [R10][R11]

### Q9. How does the SOC correlate identity evidence?
**Model answer:** Start from risk detections and risky users/sign-ins; pivot to sign-in and audit events, then adjacent Microsoft Defender/Sentinel evidence when connected. Preserve the link between a signal, the control and the final disposition. [R10]

### Q10. How do you secure a compromised service principal?
**Model answer:** Investigate detection and audit records, block or disable the appropriate single-tenant principal when justified, inventory credentials, replace and remove compromised material, rotate related Key Vault secrets and review app privileges. [R08][R09]

### Q11. Why not require MFA for workload identities?
**Model answer:** Service principals don't use interactive MFA. Workload CA supports blocking based on risk or other supported conditions and needs the correct licensing and direct targeting. [R09]

### Q12. Does workload CA protect a managed identity?
**Model answer:** Not in the documented Conditional Access for workload identities scope. Use appropriate workload identity design and other Azure resource controls instead. [R09]

### Q13. Is an empty Risky users dashboard proof of safety?
**Model answer:** No. A lab may have no relevant detections. Confirm license, filter, timeframe and telemetry; supplement with preventive configuration checks and monitoring rather than manufacturing a risk event.

### Q14. How do you prevent an emergency administrative lockout?
**Model answer:** Maintain distinct, monitored emergency-access identities, test their access and exclude them from any applicable pilot policy after verifying the exact object assignments. [R03][R05]

### Q15. Why choose high user risk vs medium/high sign-in risk?
**Model answer:** They answer different questions and have different friction patterns. High user risk can trigger secure recovery, while medium/high sign-in risk can justify step-up MFA for a particular session. Validate thresholds against organizational tolerance. [R02][R03][R05]

### Q16. How does an architect explain the business value?
**Model answer:** Fewer routine sign-in interruptions, targeted containment when warranted, automated supported recovery, faster SOC prioritization and auditable evidence for regulated services.

### Q17. What mistakes make a lab architecturally incomplete?
**Model answer:** No recovery design, unverified licensing, an unregistered pilot user, mixing individual and workload identities, no emergency exclusions, confusing anticipated with actual risk detections, and no rollback evidence.

### Q18. What would you say on stage as a security evangelist?
**Model answer:** “Identity risk is not just a red number on a dashboard. It is a decision loop: protect critical access, help genuine users recover, and hold both human and machine identities accountable with verifiable evidence.”

---

## 8. 🧹 Cleanup, Change Control and Rollback

### 8.1 Policy restoration checklist

1. Reopen `CA-IDP-01-UserRisk-High-Remediate` and record final state.
2. Reopen `CA-IDP-02-SignInRisk-MediumHigh-MFA`; revert **only** if lab-only and approved.
3. Reopen `CA-IDP-03-SecurityInfo-Registration-Pilot`; return it to previous intended state.
4. Reopen `CA-IDP-05-WorkloadRisk-High-Block`; restore lab baseline without reviving unsafe credentials.
5. Restore registration campaign method, state, include/exclude groups and settings to originally recorded baseline.
6. Check **Authentication methods > Policies** for methods enabled solely for the lab; disable only after confirming no approved users depend on them.
7. Delete isolated test-only app registration / service principal after verifying no dependencies and owner authorization.
8. Review any generated credentials; revoke/retrieve them via approved secret management. Do not put secrets into evidence.
9. Remove test users and groups **only if created for this lab** and retention approval permits.
10. Verify emergency accounts, standard test-user sign-in and a legitimate workload workflow still function.
11. Record change tickets, final policy exports and cleanup timestamp in `Evidence/Capstone/cleanup.md`.

### 8.2 Security incident integrity

**Never use cleanup as a reason to clear a genuine risk, reinstate a compromised credential, prematurely enable a suspect user, or delete evidence under legal/regulatory hold.** A real case follows the incident commander and security team process, not the tutorial reset steps.

---

## 9. 🗂️ Suggested GitHub Repository Structure

```text
SC-300-Identity-Protection-Risk-Management/
├── README.md
├── Architecture/
│   ├── identity-risk-reference-architecture.md
│   └── risk-investigation-state-machine.md
├── Labs/
│   ├── Lab-01-User-Risk.md
│   ├── Lab-02-SignIn-Risk.md
│   ├── Lab-03-Registration-Campaign.md
│   ├── Lab-04-Risky-Users-and-SignIns.md
│   └── Lab-05-Risky-Workload-Identities.md
├── Capstone/
│   ├── enterprise-incident-runbook.md
│   └── executive-brief-template.md
├── Evidence/
│   ├── Lab-01-User-Risk/
│   ├── Lab-02-SignIn-Risk/
│   ├── Lab-03-Registration/
│   ├── Lab-04-SOC-Investigation/
│   ├── Lab-05-Workload-Risk/
│   └── Capstone/
└── References/
    └── microsoft-learn-links.md
```

**Portfolio quality bar:** Recruiters should see the architecture, identity threat narrative, implementation procedure, actual sanitized evidence after execution, control validation and business interpretation. Avoid uploading private incident records or credentials.

---

## 10. 📚 Official Microsoft References

The following are Microsoft Learn primary references. **Exam scope** is fixed to October 28, 2026 as requested. Some live Microsoft documentation pages were revised after that date; check the revision status of any setting before implementing in a modern tenant.

| Ref | Microsoft documentation | Primary purpose |
|---|---|---|
| **R01** | [SC-300 study guide: skills measured October 28, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300) | Examination requirements and scope |
| **R02** | [Configure and enable risk policies](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies) | User and sign-in risk policy design |
| **R03** | [Require remediation for risky users](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-risk-based-user) | High user-risk and risk remediation grant |
| **R04** | [Risk-based access policies](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-policies) | Distinguish user and sign-in risk, remediation options |
| **R05** | [Require MFA for elevated sign-in risk](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-risk-based-sign-in) | Medium/high risk, MFA strength, sign-in session |
| **R06** | [Run a registration campaign](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-registration-campaign) | Authenticator or passkey user nudges |
| **R07** | [Authentication methods policy](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods-manage) | Method onboarding / targeting |
| **R08** | [Securing workload identities](https://learn.microsoft.com/en-us/entra/id-protection/concept-workload-identity-risk) | Workload risk detection and remediation |
| **R09** | [Conditional Access for workload identities](https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity) | Supported service principals and blocking |
| **R10** | [Investigate risk](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-investigate-risk) | SOC investigation and correlation |
| **R11** | [Remediate risks and unblock users](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-remediate-unblock) | Risk outcomes and administrator cases |
| **R12** | [Simulate risk detections](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-simulate-risk) | Supported authorized lab risk simulations only |
| **R13** | [Combined security information registration](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-registration-mfa-sspr-combined) | Registration user action and secure enrollment |
| **R14** | [Graph PowerShell SDK and ID Protection](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-graph-api) | Read-only reporting and controlled APIs |
| **R15** | [Risk reports](https://learn.microsoft.com/en-us/entra/id-protection/concept-risk-reports) | Risky users, sign-ins, and detections |
| **R16** | [Zero Trust risk PoC](https://learn.microsoft.com/en-us/entra/architecture/id-protection-guide-detect) | Architectural deployment / traffic impact |
| **R17** | [Identity risk telemetry in investigations](https://learn.microsoft.com/en-us/entra/architecture/id-protection-guide-investigate) | Cross-product investigation workflows |
| **R18** | [Risk analysis with Log Analytics](https://learn.microsoft.com/en-us/entra/architecture/id-protection-guide-analyze) | Optional analytics and dashboards |
| **R19** | [ID Protection overview](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection) | Signals and product approach |
| **R20** | [Microsoft Entra Workload ID documentation](https://learn.microsoft.com/en-us/entra/workload-id/) | Modern application-identity design |

### Core learning outcomes

> **An SC-300 administrator** can configure authentication and risk policies and operate investigation workflows.  
> **An architect** can justify the risk thresholds, service boundaries, identity recovery, licensing, detection gaps and incident governance.  
> **An evangelist** can turn these controls into an understandable, evidence-backed Zero Trust adoption story.

---

### ✅ Laboratory completion declaration

- **Documentation:** Complete for the five specified technical objectives.
- **Lab deployment:** Not executed by this README author.
- **Runtime verification:** Pending actual tenant tests; portal options and license availability must be checked during execution.
- **Fictional enterprise:** NMHFS, its people, accounts, incidents and case cards are illustrative, not real customer data.
- **Portfolio label:** `SC-300 / Implement authentication and access management / Microsoft Entra ID Protection / Architect & Evangelist`.
