# 🛡️ SC-300 | Implement Authentication and Access Management
## Microsoft Identity & Access Administrator | Security Architect & Evangelist Advanced Hands-on Portfolio

![Microsoft Entra](https://img.shields.io/badge/Microsoft-Entra%20ID-0078D4?style=for-the-badge) ![SC-300](https://img.shields.io/badge/SC--300-Architect%20Labs-purple) ![Status](https://img.shields.io/badge/Status-Manual%20Not%20Executed-orange)

> **Exam objective:** Implement authentication and access management (20–25%)  
> **Scope:** Plan, implement and manage Microsoft Entra user authentication  
> **Requested skills baseline:** October 28, 2026  
> **Fictional enterprise:** Northstar Meridian Health & Financial Services (NMHFS)  
> **Status:** Hands-on manual. Evidence is a placeholder until real execution.

> [!IMPORTANT]
> All exercises use an isolated, authorized test tenant and lab AD forest, never production identities. The date is the requested objective baseline, not a claim about a Microsoft release. Microsoft Learn is a living resource: confirm present-day licensing, prerequisites and portal labels before lab execution.

---

## 📑 Table of Contents
1. [Mission and objective mapping](#1--mission-and-objective-mapping)
2. [Fictional enterprise scenario](#2--fictional-enterprise-scenario)
3. [Architecture](#3--architecture)
4. [Lab prerequisites](#4--lab-prerequisites)
5. [Eight complete lab manuals](#5--eight-hands-on-lab-manuals)
6. [Enterprise incident capstone](#6--enterprise-incident-capstone)
7. [Evidence register and scoring](#7--evidence-register-and-scoring)
8. [Architect and evangelist interview bank](#8--architect-and-evangelist-interview-bank)
9. [Rollback and repository structure](#9--rollback-and-repository-structure)
10. [Official references](#10--official-microsoft-references)

---

# 1. 🎯 Mission and Objective Mapping

**Mission:** Migrate NMHFS to securely issued, phishing-resistant credentials with consistent MFA, trustworthy account recovery, protected Windows device sign-in, prompt session containment and hybrid AD resource access.

| SC-300 action | Lab | Product focus | Architect deliverable |
|---|---|---|---|
| Plan authentication | 01 | Authentication methods, CA | Risk-based method selection |
| CBA, TAP, Authenticator, FIDO2 | 02 | Entra authentication methods | PKI + credential bootstrap |
| Tenant-wide MFA | 03 | Conditional Access | Phased and safely enforced MFA |
| Self-service password reset | 04 | SSPR + Connect writeback | Recovery and on-prem parity |
| Windows Hello for Business | 05 | Intune + WHfB | Passwordless managed Windows |
| Disable account / revoke sessions | 06 | Entra + Graph + AD DS | Incident containment |
| Password Protection | 07 | Entra / proxy / DC agent | Banned password enforcement |
| Entra Kerberos hybrid authentication | 08 | Entra Kerberos + AD DS | Passwordless on-prem access |

## Acceptance criteria

Each lab must produce an administrator configuration screenshot, user-side behavior screenshot or redacted log, positive and negative test, fault investigation, rollback plan, business-risk decision, and reviewer sign-off. **No outcome is presumed passed.**

---

# 2. 🏢 Fictional Enterprise Scenario

Northstar Meridian Health & Financial Services (NMHFS) is an invented financial and clinical-services group headquartered in **Bengaluru**, with operations in **Paris** and **London**. Every person, company event and application named here is fictional.

| Fictional person | Role | Key authentication challenge |
|---|---|---|
| Asha Menon | CISO | Privileged credential phishing |
| Rohan Kulkarni | Identity Architect | Mixed cloud and hybrid methods |
| Charlotte Evans | Entra Administrator | MFA and method policy sprawl |
| Priya Nair | AD Administrator | Weak AD passwords and Kerberos integration |
| Étienne Laurent | EU Privacy Officer | Certificate lifecycle and identity proofing |
| Omar Rahman | SOC Lead | Unsafe MFA prompts and stolen sessions |
| Meera Shah | Clinical Operations | Rapid onboarding and safe recovery |
| Vivek Rao | Change Manager | Evidence, exception approvals and rollback |

**Existing fictional technology:** Microsoft 365, Microsoft Entra ID, Microsoft Intune, Microsoft Defender XDR, Microsoft Defender for Identity, Microsoft Sentinel (where licensed), Windows Server AD DS, Entra Connect Sync, Windows 11, lab AD CS PKI and laboratory SMB file server `FS-LAB`.

**Problem:** A clinician loses their phone; a privileged account receives suspicious prompts; terminated staff retain application sessions; outdated recovery policies lead to help-desk bypass; predictable passwords spread; WHfB-enabled devices cannot access legacy SMB files. NMHFS must secure credential issuance and recovery while retaining hybrid operations.

---

# 3. 🏗️ Architecture

```mermaid
flowchart TB
 U[Workforce and Privileged Users] --> ID[Microsoft Entra ID]
 ID --> AM[Authentication Methods Policy]
 AM --> A[Authenticator / TAP]
 AM --> P[Passkeys FIDO2 / CBA]
 ID --> CA[Conditional Access + Authentication Strength]
 CA --> APP[Microsoft 365 and Lab Apps]
 ID --> SSPR[SSPR and Password Writeback]
 SSPR --> AD[(Active Directory)]
 ID --> WH[Windows Hello for Business]
 WH --> K[Entra Kerberos Server Object]
 K --> AD
 AD --> FS[Lab SMB Share]
 ID -. Signals .-> SOC[Defender XDR / Sentinel]
 AD -. Signals .-> SOC
```

```mermaid
flowchart TD
 A[User initiates authentication] --> B{Credential registered?}
 B -->|No| C[Verified help desk issues limited TAP]
 C --> D[Enroll strong credential]
 B -->|Yes| E[Conditional Access evaluation]
 D --> E
 E --> F{Required strength satisfied?}
 F -->|No| G[Stronger credential or denied]
 F -->|Yes| H[Application session]
 H --> I{Compromise reported?}
 I -->|Yes| J[Block sign-in + revoke sessions + SOC]
 I -->|No| K[Continue authorized access]
```

**Critical distinctions:** Available authentication methods are not automatically required; use Conditional Access to require the appropriate authentication strength [R01,R05]. Blocking sign-in and revoking refresh sessions may not immediately invalidate every already-issued application token [R09]. For WHfB hybrid access, an Entra Kerberos **server object** is used; the distinct cross-realm **Trusted Domain Object** is not required for that scenario [R12,R13].

---

# 4. ⚙️ Lab Prerequisites

- [ ] Authorized isolated workforce Entra test tenant and Entra P1 for Conditional Access and relevant SSPR scenarios; P2 if testing risk-based ID Protection.
- [ ] Cloud-only emergency access identities, independently verified and excluded from the new test Conditional Access rules.
- [ ] Authorized administrative roles: Authentication Policy Administrator, Conditional Access Administrator, Authentication Administrator, Hybrid Identity Administrator, necessary Intune/AD/PKI roles. Use least privilege.
- [ ] AD forest `corp.nmhfs-lab.example` and hybrid test users synchronized using Microsoft Entra Connect with valid **verified** cloud UPN suffix. `.example` cannot be verified as a public custom domain.
- [ ] Test Windows 11 device with TPM, enrolled with Intune and joined to Microsoft Entra; a connected test domain controller; a test SMB file server and share.
- [ ] Optional but required for the CBA exercise: functioning lab PKI, trusted client certificate and publicly reachable revocation list.
- [ ] Test-only phone with Microsoft Authenticator, FIDO2 security key or supported authenticator and backup method.
- [ ] Change ticket, recovery plan, redaction policy and a second administrator able to recover from policy mistakes.

### Prepare pilot groups

In `https://entra.microsoft.com` select **Entra ID → Groups → All groups → New group**. Choose **Security**, **Assigned** membership, enter group name, add only test users and **Create**. Repeat:

| Group | Test account | Use |
|---|---|---|
| `SG-NMHFS-AUTH-PILOT` | Aditi Pilot | MFA, TAP, Authenticator |
| `SG-NMHFS-FIDO` | Rohan Test | Passkeys and strong auth |
| `SG-NMHFS-CBA` | Étienne Test | Certificate sign-in |
| `SG-NMHFS-SSPR` | Meera Test | Password recovery |
| `SG-NMHFS-WHFB` | Aditi Pilot | Managed Windows cloud trust |

Validate each group's **Members** pane. Do not include live employees, emergency or service identities.

---

# 5. 🧪 Eight Hands-on Lab Manuals

## 🧪 LAB 01 | Plan for Authentication
**Change:** `CHG-NMHFS-AUTH-001` | **Owner:** Rohan | **References:** R01, R02, R05

### Real-world architect problem
Mixed SMS, passwords, smartcards and app-specific MFA make phishing resistance inconsistent. Choose method controls based on risk, user capability, recovery and app assurance, not a single universal enrollment toggle.

### Step-by-step execution
1. Sign in to **Entra admin center → Entra ID → Authentication methods → Policies**. Record current method enablement, targeted groups and exceptions.
2. Open **Entra ID → Users → All users**, select each test user and open **Authentication methods**. Record missing registrations without copying credential secrets.
3. Navigate to **Entra ID → Monitoring & health → Sign-in logs**. Filter by test users and record authentication methods and Conditional Access results.
4. Open **Entra ID → Protection → Conditional Access → Policies**. Inventory current tenant policies, report-only status and emergency exclusions.
5. Examine **Authentication methods → Policies** migration state. If legacy MFA/SSPR migration exists, follow Microsoft's migration wizard [R02] only in the sandbox after recording original policy state.
6. Create `governance/authentication-matrix.md` with rows for privileged, medical staff, hybrid users, external guests and emergency accounts.
7. Specify primary method per cohort: **FIDO2/appropriate CBA for privilege**, Authenticator plus FIDO2 option for clinicians, WHfB for managed Windows, verified TAP for limited registration/recovery.
8. Document **method permitted** separately from **method required**. Choose Conditional Access authentication strength for protected applications.
9. List preregistration, lost phone, lost key, revoked certificate, inaccessible device and inaccessible DC scenarios. Define alternate identity-verified recovery.
10. Define phased rollout: pilot → evaluate sign-in logs → enforce for test app → validate negative cases → CAB approval for broader scope.
11. Document exclusions with owner, justification, expiry and monitoring; avoid unconditional bypass.
12. Present the matrix to fictional CISO and Change Manager and record accepted risks.

**Positive test:** All pilot accounts have an assigned method, recovery and protected-app behavior. **Negative test:** A user without a targeted method must not be assumed compliant. **Troubleshoot:** wrong tenant, migration status, license or role. **Rollback:** restore any policy changed during discovery.

**Evidence:** `LAB-01-method-policy.png`, `LAB-01-authentication-matrix.md`, `LAB-01-CAB-ADR.md`.

> **Architect message:** Plan issuance and recovery first. **Evangelist message:** “The first sign-in is a security process, not merely an IT convenience.”

---

## 🧪 LAB 02 | Implement and Manage Authentication Methods
**Scope:** Certificate-based authentication, Temporary Access Pass, Microsoft Authenticator, and passkeys (FIDO2)  
**Change:** `CHG-NMHFS-AUTH-002` | **References:** R01, R03, R04, R10, R11

### 02A. Certificate-based authentication (CBA)

**Scenario:** Étienne's fictional business unit uses corporate X.509 badges. CBA requires PKI trust, mapping and revocation to work, not just a policy toggle.

1. Verify a test **Windows Server AD CS** CA is operational; prepare a client-authentication certificate template with appropriate EKU and subject/subject alternative name identity data.
2. Publish an HTTP **CRL** reachable to Microsoft cloud endpoints. Validate revocation publication and complete intermediate/root CA chain [R04].
3. Issue a **test-only client certificate** to the Étienne pilot identity, install the private key securely on test device and inspect its chain/validity with `certmgr.msc`.
4. As authorized PKI/Entra admin, navigate to **Entra ID → Identity Secure Score → Certificate authorities** (or current documented PKI trust blade). Upload public root and intermediate CA certificates.
5. Populate valid **base CRL URL** and any supported delta CRL URL for each CA and save. Never upload CA private keys.
6. Navigate to **Entra ID → Authentication methods → Policies → Certificate-based authentication**. Enable only `SG-NMHFS-CBA`.
7. Open **Configure → Authentication binding**. Select the official supported certificate issuer/policy OID assurance; do not treat a single-factor certificate as MFA without basis.
8. Configure **Username binding** to the appropriate certificate identity attribute and Entra user attribute. Review matching precedence; save.
9. From the certificate-equipped device, open a Microsoft 365 lab app, select **Sign-in options → Certificate**, choose the test certificate, complete sign-in.
10. Inspect **Entra ID → Sign-in logs → Authentication details** for CBA and the correct matched test user.
11. **Negative:** Use an intentionally revoked/unknown **lab** certificate with published CRL; confirm refusal. Never use another person's credential.
12. Record certificate expiry, issuance, revocation, CRL availability, rollover and audit owner.

**Troubleshoot:** untrusted CA, missing intermediate, wrong issuer/UPN binding, missing private key/client-auth EKU, inaccessible CRL, invalid certificate strength. **Rollback:** remove pilot targeting; remove trusted test CA only if nothing else relies on it. **Blocked condition:** Without real PKI and reachable CRL, mark the execution BLOCKED rather than fabricating success.

### 02B. Temporary Access Pass (TAP)

**Scenario:** Aditi is a verified new hire without registered strong authentication.

1. **Entra ID → Authentication methods → Policies → Temporary Access Pass**; choose **Enable**, target `SG-NMHFS-AUTH-PILOT`, save [R03].
2. Under **Configure**, select an allowed, short expiration and single-use behavior for the pilot. Record these policy settings, never TAP plaintext.
3. Have an authorized Authentication Administrator verify Aditi's fictional identity through the help-desk procedure.
4. **Entra ID → Users → Aditi Pilot → Authentication methods → + Add authentication method → Temporary Access Pass**.
5. Choose start time and allowed duration, create the TAP and deliver securely to the verified test recipient. Never paste code into GitHub.
6. As Aditi in a private browser open `https://mysignins.microsoft.com/security-info`, choose TAP sign-in and complete verification.
7. Register FIDO2/Authenticator while signed in, then confirm the registered method is listed.
8. Remove unused TAP entry or allow the short single-use pass to expire.
9. **Negative:** Try a consumed or expired test TAP, confirm rejected sign-in and audit result.
10. Update onboarding/recovery runbook with issuer and identity verification trail.

**Troubleshoot:** targeting, consumed TAP, duration, start time, Conditional Access and account type. **Rollback:** remove active pilot TAP; restore the original method policy if no other accounts depend on it.

### 02C. Microsoft Authenticator

1. **Entra ID → Authentication methods → Policies → Microsoft Authenticator**; enable and target the pilot group [R10].
2. Select allowed modes (push or passwordless as desired) and enable available context such as application name and approximate location.
3. Note that **number matching** is standard for approval prompts; don't seek to downgrade the setting [R10].
4. Install Microsoft Authenticator on a controlled test phone using its official app store.
5. In Aditi's `https://mysignins.microsoft.com/security-info`, select **Add sign-in method → Authenticator app**.
6. Use the phone app to add a **work/school account**, scan the registration QR and complete required number-match approval. Never screenshot the QR secret.
7. Check method registration and sign-in log authentication details.
8. If testing passwordless phone sign-in, enable the app's passwordless mode when supported and validate it as a **separate** login path.
9. **Negative:** Deny and report a controlled unexpected MFA prompt; confirm corresponding SOC/audit information.
10. Document lost-phone recovery, method removal and identity-verified TAP enrollment.

**Troubleshoot:** wrong user/account, missing notification, outdated app, connectivity, incorrect policy scope. **Rollback:** remove only disposable test phone method after confirming another valid method exists.

### 02D. Passkeys (FIDO2)

1. Obtain a supported lab FIDO2 security key and WebAuthn browser.
2. Open **Entra ID → Authentication methods → Policies → Passkey (FIDO2)**; enable users in `SG-NMHFS-FIDO` [R11].
3. Configure device-bound key restrictions/attestation as supported by the policy interface. If the newer **passkey profiles** option is available, use a targeted pilot profile; do not assume it was present in every version of the October baseline.
4. Verify selected key matches allowed AAGUID/enforcement rules if configured.
5. As Rohan's test identity, go to **Security info → Add sign-in method → Passkey / Security key**, choose hardware USB/NFC key.
6. Insert/tap key, configure local key PIN if prompted, complete user presence/verification and label the registered key.
7. In a fresh browser session choose **Sign-in options → Passkey/security key**, complete login.
8. Inspect Entra **Sign-in logs → Authentication details** for FIDO2 method.
9. Add a **report-only** Conditional Access policy requiring **Phishing-resistant MFA** for a confidential pilot app. Compare FIDO2 and plain push-MFA results.
10. **Negative:** A test user without an eligible passkey should not satisfy that strength once the pilot CA policy is enforced. Document the result without broad tenant rollout.
11. Register/plan a backup approved method and write a lost-key response procedure.

**Troubleshoot:** passkey policy targeting, browser, PIN, attestation, AAGUID, client support, CA strength. **Rollback:** turn pilot CA off before withdrawing credentials.

**Evidence:** `LAB-02-CBA-trust.png`, `LAB-02-TAP-redacted.png`, `LAB-02-Authenticator.png`, `LAB-02-FIDO2-signin.md`, `LAB-02-negative-tests.md`.

> **Architect message:** Secure the credential bootstrap as rigorously as the credential itself. **Evangelist message:** “Passwordless success depends on trustworthy registration and recovery.”

---

## 🧪 LAB 03 | Implement and Manage Tenant-wide MFA Settings
**Change:** `CHG-NMHFS-AUTH-003` | **References:** R01, R05, R06, R17

**Scenario:** NMHFS requires enterprise MFA, but not at the cost of locking out clinicians or emergency administrators. Build a tenant-wide target posture using gradual scoped enforcement.

1. Confirm Entra P1 and Conditional Access Administrator authorization; test emergency account access.
2. In **Entra ID → Authentication methods → Policies**, ensure both pilot users and backup MFA methods are registered.
3. Open **Entra ID → Authentication methods → Settings → Report suspicious activity**. Set **Enabled**, target appropriate users, save [R06].
4. Review available service settings/OATH tokens/phone options, but do not reenable weak legacy options just to complete a test.
5. Open **Entra ID → Protection → Conditional Access → Policies → New policy**. Create `CA-NMHFS-Pilot-MFA`.
6. Under **Users**, include `SG-NMHFS-AUTH-PILOT`; explicitly exclude cloud-only emergency access identities.
7. Under **Target resources**, select the fictional confidential application or **All cloud apps limited to the pilot users**.
8. Under **Grant → Grant access**, select **Require multifactor authentication**. Choose **Report-only**, create.
9. Inspect **Sign-in logs → Conditional Access** and use **What If** evaluation when available. Confirm no unintended user selection.
10. Only for the lab, switch the scoped policy to **On**. Test successful sign-in with Authenticator/FIDO2 and challenge/denial without it.
11. Create separate `CA-NMHFS-Privileged-Strength` targeted to the privileged test group and confidential app; select **Require authentication strength → Phishing-resistant MFA** and **Report-only**.
12. Sign in with passkey and Authenticator-only user. Compare whether the method achieves the required strength. Store evaluation.
13. Build a **pilot report-only** policy for user action **Register security information**, with a strong verified registration path [R17].
14. Draft staged expansion beyond pilot, with help-desk communication, accessibility needs, backup methods, emergency exclusions and CAB checkpoints. Do not enforce All users on a real tenant.
15. Return enforced test policy to **Report-only** after evidence collection.

**Positive:** MFA requirement applied to pilot sign-in. **Negative:** Push MFA does not satisfy phishing-resistant strength for protected app. **Troubleshoot:** license, CA scope, no eligible method, conflicting rules. **Rollback:** set new policies to Off/Report-only and retest emergency user.

**Evidence:** `LAB-03-policy.png`, `LAB-03-report-only-evaluation.png`, `LAB-03-strong-method-negative.md`.

> **Architect message:** Tenant-wide coverage is a controlled rollout goal, not a reason to skip registration readiness. **Evangelist message:** “Protect everyone without locking everyone out.”

---

## 🧪 LAB 04 | Configure and Deploy Self-service Password Reset (SSPR)
**Change:** `CHG-NMHFS-AUTH-004` | **References:** R07, R08

**Scenario:** Hybrid user Meera forgets her password while traveling. Her reset must work in Entra **and** authoritative on-prem AD DS without unsafe help-desk bypass.

1. Confirm Meera exists in the synchronized `SG-NMHFS-SSPR` pilot and active AD domain; check Entra P1 entitlement.
2. As authorized admin: **Entra ID → Password reset → Properties → Selected**; target `SG-NMHFS-SSPR`; save [R07].
3. At **Entra ID → Authentication methods → Policies**, enable eligible SSPR verification methods for that group. FIDO2/WHfB are not generic SSPR proof methods.
4. In **Password reset → Authentication methods**, review verification-count controls permitted by the current policy. In **Registration**, set applicable registration requirements; in **Notifications**, enable appropriate pilot notifications.
5. On SYNC-A, run **Microsoft Entra Connect → Configure → Customize synchronization options**; choose **Password writeback** under optional features [R08].
6. Verify the Sync AD connector account has permitted AD password writeback/reset permissions using Microsoft's documented permission list. Grant only required permissions.
7. In **Entra ID → Password reset → On-premises integration**, enable writeback to on-premises directory where available; save.
8. As Meera visit `https://mysignins.microsoft.com/security-info`; register the required independent verification methods and verify completeness.
9. Open `https://aka.ms/sspr` privately, supply Meera's test UPN and complete required verification challenges.
10. Set a compliant new test password **without recording it**. Attempt cloud sign-in with new password.
11. Test a lab AD-dependent sign-in/credential validation to confirm password writeback to AD DS; record timestamp, not password.
12. In Entra audit/sign-in events and Connect logs inspect corresponding action.
13. **Negative:** Test a blocked weak password via authorized sandbox reset. Test an unassigned pilot user to confirm SSPR eligibility scope.
14. Restore the initial safe authentication/recovery configuration after recording all evidence if required by CAB.

**Troubleshoot:** writeback permissions, no method registered, wrong SSPR scope, DC reachability, AD password policy, hybrid identity source. **Rollback:** first ensure alternate admin-mediated recovery works, then withdraw test scope/writeback.

**Evidence:** `LAB-04-SSPR-scope.png`, `LAB-04-writeback.png`, `LAB-04-AD-validation.md`, `LAB-04-negative.md`.

> **Architect message:** Recovery must honor both cloud verification and on-prem password authority. **Evangelist message:** “It is better to build secure self-recovery than to create help-desk workarounds.”

---

## 🧪 LAB 05 | Implement and Manage Windows Hello for Business (WHfB)
**Change:** `CHG-NMHFS-AUTH-005` | **References:** R12, R14, R15

**Scenario:** Aditi uses a managed Windows laptop and wants PIN/biometric sign-in with corporate cloud apps and a protected on-premises file share.

1. Verify Windows 11 lab device is **Entra joined or hybrid joined**, has supported TPM, and uses a synchronized hybrid identity.
2. On device run from signed-in user context:

```powershell
dsregcmd /status
```

3. Record join status and PRT with machine/tenant identifiers redacted.
4. **For on-prem sign-on, execute Lab 08 first:** create and verify the approved Entra Kerberos server object [R12].
5. In `https://intune.microsoft.com`, navigate to **Devices → Configuration → Create → New policy → Windows 10 and later → Settings catalog**.
6. Name profile `WHFB-CloudTrust-NMHFS-Pilot`, add Windows Hello for Business settings **Use Windows Hello for Business = Enabled**, and **Use cloud trust for on-premises authentication = Enabled**.
7. Set **Require security device** if TPM-capable, and choose supported PIN/biometric requirements. Scope to test `SG-NMHFS-WHFB` only.
8. **Review + Create**, verify Intune configuration **device/user status** shows the test device succeeded.
9. At test Windows device, **Settings → Accounts → Access work or school → Info → Sync** when available.
10. Sign in as Aditi; **Settings → Accounts → Sign-in options → PIN (Windows Hello) → Set up**; complete the MFA setup challenge and PIN/biometric enrollment.
11. Lock and unlock Windows using WHfB. Open Microsoft 365 and validate cloud application SSO.
12. Review `dsregcmd /status` again, WHfB event logs and applicable sign-in logs.
13. Access `\\FS-LAB\ClinicalTest`, a **real lab-only SMB share**, with DC reachability and authorized test NTFS rights.
14. **Negative:** A user without share access should still be denied even if WHfB sign-in succeeds.
15. Exercise supported test-device **PIN reset** only. Never clear a corporate TPM.

**Troubleshoot:** enrollment policy assignment, TPM, device join, PRT, registration Conditional Access, Kerberos server object, DC connectivity, file share permissions. **Rollback:** remove pilot Intune policy targeting and restore alternate login before deleting device credential.

**Evidence:** `LAB-05-intune-policy.png`, `LAB-05-dsregcmd-redacted.txt`, `LAB-05-share-test.md`.

> **Architect message:** Secure local sign-in, cloud tokens and on-prem authorization are separate checkpoints. **Evangelist message:** “The user's PIN never has to become the corporate network password.”

---

## 🧪 LAB 06 | Disable Accounts and Revoke User Sessions
**Change:** `INC-NMHFS-AUTH-006` | **References:** R09

**Scenario:** Omar's SOC detects suspicious sign-ins for the **disposable Aditi test identity**. Contain cloud and hybrid sessions while preserving evidence.

1. Open fictional incident `INC-NMHFS-AUTH-006` and record affected test account, device and apps.
2. **Entra ID → Monitoring & health → Sign-in logs**: filter Aditi, review IP, app, device and method; preserve sanitized logs.
3. **Entra ID → Users → Aditi → Properties / Profile → Block sign-in = Yes**; save [R09].
4. If hybrid synced, in **Active Directory Users and Computers → Aditi → Properties → Account**, disable authoritative AD account. Run appropriate documented synchronization operation.
5. On Entra user **Authentication methods / Profile**, choose **Revoke sessions** (and re-register MFA only if warranted). Revoke refresh sessions rather than mislabeling an MFA method reset as full revocation.
6. Optional authorized Graph PowerShell on a designated throwaway account:

```powershell
Connect-MgGraph -Scopes 'User.ReadWrite.All','User.RevokeSessions.All'
$u = Get-MgUser -UserId 'aditi@<your-verified-domain>'
Update-MgUser -UserId $u.Id -AccountEnabled:$false
Revoke-MgUserSignInSession -UserId $u.Id
Get-MgUser -UserId $u.Id -Property 'AccountEnabled,DisplayName' |
  Select-Object DisplayName,AccountEnabled
```

7. Review registered devices and investigate suspicious device/session; do not reset/wipe a real device for evidence.
8. Attempt one fresh private-browser sign-in with disabled user; expect rejection.
9. Inspect an existing **lab application** session: document that revoking refresh tokens may not instantly invalidate already-issued access tokens and resource cookies.
10. Examine Defender XDR / Sentinel user alerts if enabled, and record any additional resource-side containment owner.
11. After fictional clearance, restore **authoritative AD** account (if hybrid), synchronize and verify Entra state, re-register safe method after identity proofing.
12. Capture incident timestamps and remaining exposure into a SOC report.

**Troubleshoot:** wrong account, insufficient role for privileged user, AD sync re-enabling cloud account, app session lifetime. **Rollback:** restore disposable account only after incident is closed; never reset real incidents blindly.

**Evidence:** `LAB-06-block-signin.png`, `LAB-06-revoke-sessions.png`, `LAB-06-residual-token.md`.

> **Architect message:** Disabling identities and invalidating refresh tokens does not automatically erase every application cookie. **Evangelist message:** “Contain the identity and its sessions as a connected incident.”

---

## 🧪 LAB 07 | Implement and Manage Microsoft Entra Password Protection
**Change:** `CHG-NMHFS-AUTH-007` | **References:** R18, R19, R20

**Scenario:** Predictable fictional company terms appear in employee passwords. Protect cloud resets and on-prem AD password changes, using audit-first deployment.

1. Sign in as Authentication Policy Administrator; open **Entra ID → Authentication methods → Password protection** (check current menu).
2. Review the automatically enforced **global banned-password list**, which admins can't edit [R18].
3. Enable **custom banned-password list** with requisite Entra P1 entitlements, using only invented terms `NorthstarMeridian`, `ClaimsHub`, `BangaloreClinic`; save [R20].
4. As isolated SSPR pilot user, try a weak variation containing a banned term. Confirm rejection without recording the proposed password.
5. Change to an independently compliant password; confirm success.
6. Build member server `PP-PROXY-LAB`, connected to lab AD and approved internet endpoints.
7. Download official **Microsoft Entra Password Protection proxy/DC agent installers** from Microsoft; verify signature [R19].
8. Install proxy agent on member server. Following the precise Microsoft guide, use installed `AzureADPasswordProtection` module to invoke supported **Register-AzureADPasswordProtectionProxy** and **Register-AzureADPasswordProtectionForest** registration commands with appropriate administrator credentials.
9. Install **DC agent** on lab domain controllers, following supported installation/reboot requirements.
10. In Entra Password Protection on-premises configuration set **Audit** mode initially; save.
11. Change a disposable test user's AD password to a weak lab value and inspect **Event Viewer → Applications and Services Logs → Microsoft → AzureADPasswordProtection** agent logs (exact channel per installed version).
12. Confirm **audit event** occurs without the password change being blocked by this filter. Another filter may still reject independently.
13. Inspect proxy and DC agent registration and policy receipt status.
14. With CAB approval, change on-prem protection to **Enforced**, allow policy refresh and repeat lab weak-password change; expect rejected password.
15. Test a compliant strong password; verify accepted and logged.
16. Document complete-domain rollout dependency: deploy DC agent to **all** target domain controllers for consistent enforcement, and provide redundant proxies for resilience.

**Troubleshoot:** proxy registration, forest registration, unprotected DC, policy refresh, competing AD password filters, audit/enforce mode. **Rollback:** revert lab policy to **Audit** before changes to installs; do not uninstall agents indiscriminately.

**Evidence:** `LAB-07-custom-list.png`, `LAB-07-proxy-registration.md`, `LAB-07-audit-enforce.md`.

> **Architect message:** Protection applies on password set/change, not retroactively to every stored password. **Evangelist message:** “Prevent easy-to-guess passwords while removing password dependence over time.”

---

## 🧪 LAB 08 | Enable Microsoft Entra Kerberos Authentication for Hybrid Identities
**Change:** `CHG-NMHFS-AUTH-008` | **References:** R12, R13, R14

**Scenario:** WHfB and FIDO2 hybrid users must reach the laboratory AD file share. Enable the **Entra Kerberos server object** safely, not a separate cross-realm TDO [R12,R13].

1. Verify user `aditi@<verified-domain>` synchronizes from authorized AD DS and the device meets supported Entra join and Windows requirements.
2. Verify lab Windows Server DC patches, AD replication, healthy DNS and direct network connection for on-premises share access.
3. Open elevated **Windows PowerShell** on domain-connected admin workstation; install the officially documented **Azure AD Hybrid Authentication Management** module [R12].
4. Log in with only the required cloud and AD administrative roles. Keep credentials in secure interactive prompts, not scripts.
5. Check the installed module and documented cmdlet syntax:

```powershell
Import-Module AzureADHybridAuthenticationManagement
Get-Command Set-AzureADKerberosServer -Syntax
Get-Command Get-AzureADKerberosServer -Syntax
```

6. Following **[R12]**, invoke the official **Set-AzureADKerberosServer** configuration with approved domain and cloud credentials for the lab AD domain. For ordinary WHfB/FIDO2 access **do not use `-SetupCloudTrust`** (that option relates to the separate TDO scenario) [R13].
7. Use **Get-AzureADKerberosServer** according to installed version's documented syntax to confirm correct server-object registration and targeted domain.
8. Inspect the `AzureADKerberos` AD object using ADUC with authorized privileges, including its RODC-like restrictions; never modify stored secret/password or ACL manually.
9. Scope an Intune **WHfB cloud Kerberos trust** config to Aditi as in Lab 05; sync the Windows device and enroll WHfB credential, or use a previously registered FIDO2 key.
10. Sign in to supported Entra joined/hybrid joined Windows as the hybrid user using WHfB/FIDO2.
11. Run:

```powershell
dsregcmd /status
klist
klist cloud_debug
```

12. Check device's valid PRT and appropriate cloud/partial TGT indicators per Microsoft published diagnostics; redact identifiers before storing screenshots.
13. With DC network reachability, access lab test `\\FS-LAB\ClinicalTest` as the permitted hybrid user; confirm no password prompt and expected AD file authorization.
14. **Negative:** Attempt the same share as a correctly authenticated user **without share permission**; access must remain denied.
15. **Negative architecture check:** remove test client DC connectivity only in a fully isolated lab and confirm the design cannot be assumed to exchange tickets for on-prem SMB without required connectivity.
16. Troubleshoot user privilege/RODC restrictions, correct forest targeting, device join/PRT, policy application, AD group membership, NTFS ACL, `klist` and DC reachability.
17. Document supported **Kerberos service key rotation** using precise Microsoft maintenance instructions, reserve execution for an approved test and retain dependency records.
18. If considering Azure Files/Azure SQL cross-realm cloud Kerberos, separately assess [R13]'s **TDO** workflow; don't deploy it merely for WHfB on-prem access.
19. **Rollback:** remove Intune pilot assignment first, ensure alternate device sign-in, and only use documented Microsoft removal procedure for lab Kerberos server object after no dependencies remain.

**Evidence:** `LAB-08-kerberos-object.md`, `LAB-08-dsregcmd-klist-redacted.txt`, `LAB-08-SMB-allow-deny.md`, `LAB-08-TDO-difference.md`.

> **Architect message:** Passwordless cloud identity can access legacy AD resources while AD remains the resource authorization authority. **Evangelist message:** “Modern credentials and legacy investments can co-exist without distributing passwords again.”

---

# 6. 🚨 Enterprise Incident Capstone

### Scenario: “The Lost Phone, Persisting Session and Legacy Share”

Fictional Meera reports a lost phone, a contractor has an existing browser session, the SOC sees repeated unexpected MFA prompts, and a WHfB laptop cannot access a clinical SMB file share.

**Stage 1, detect:** Correlate Entra sign-in logs with Defender/Sentinel observations; preserve the original evidence and identify **lab-only** affected identities.

**Stage 2, contain:** Block test account in Entra and source AD (Lab 06), revoke refresh sessions, assess resource-specific tokens and device state. Do not overstate immediate invalidation.

**Stage 3, recover:** Verify human identity; revoke lost Authenticator method, issue narrowly scoped single-use TAP, enroll replacement passkey (Lab 02), and validate reporting/Conditional Access (Lab 03).

**Stage 4, restore credentials:** Validate SSPR and hybrid AD writeback (Lab 04), and banned-password behavior (Lab 07).

**Stage 5, restore hybrid access:** Check WHfB enrollment, Entra Kerberos object, ticket diagnostics, and explicit SMB ACLs. Resolve authorized user's failure without providing access to an unauthorized user (Labs 05/08).

**Stage 6, CAB go/no-go:** Complete all gates:

| Check | Required evidence | Status |
|---|---|---|
| Genuine recovery | Verified recipient and closed TAP | ☐ |
| Auth method | Phishing-resistant passkey usable | ☐ |
| CA fidelity | Protected app policy enforced correctly | ☐ |
| Account containment | Future sign-in blocked; token caveats logged | ☐ |
| Password governance | SSPR writeback + banned terms validated | ☐ |
| Hybrid SSO | Kerberos + correct AD permissions | ☐ |
| Recovery and monitoring | SOC and CAB signed report | ☐ |

**Evangelist executive summary:** Trustworthy registration, controlled strong sign-in, safe recovery and prompt account containment must operate as one system. Protecting a clinician shouldn't mean either leaving their account exposed or denying legitimate care-team access.

---

# 7. 📂 Evidence Register and Scoring

| Evidence | Assessment | Expected validation |
|---|---|---|
| E01 | Authentication plan | Method/strength by cohort |
| E02 | CBA, TAP, Authenticator, FIDO2 | Four distinct setup flows |
| E03 | MFA policies | Report-only evaluation and narrow enforcement |
| E04 | SSPR | Confirmation from cloud and AD |
| E05 | WHfB | Device sign-in and controlled SMB access |
| E06 | Session containment | New login rejected and token caveat |
| E07 | Password Protection | Audit and enforced distinction |
| E08 | Entra Kerberos | Server object + ticket + authorization |

```markdown
# Lab XX Execution Record
- Change ID:
- Operator / tenant alias:
- Prerequisites: PASS / FAIL
- Steps executed:
- Positive test: PASS / FAIL / NOT EXECUTED
- Negative test: PASS / FAIL / NOT EXECUTED
- Evidence links and timestamps:
- Troubleshooting performed:
- Rollback performed:
- Residual risk:
- CAB approval:
```

**Illustrative portfolio rubric, not Microsoft exam scoring:** 30% implementation, 20% security design, 20% positive/negative tests, 15% rollback/monitoring, 15% executive communication.

---

# 8. 🎤 Architect and Evangelist Interview Bank

**Q1. Does enabling FIDO2 make every sign-in phishing-resistant?**  
No. The method policy controls eligibility; Conditional Access authentication strength must enforce that method for sensitive resources [R01,R05].

**Q2. Why is TAP valuable but sensitive?**  
It bootstraps passwordless authentication/recovery with a short-lived code. Secure identity proof and protected delivery are an essential part of its support [R03].

**Q3. Which controls make certificate login trustworthy?**  
Correct full CA chain, reachable CRLs, appropriate certificates/private-key protection and precise certificate-to-user binding [R04].

**Q4. What is the purpose of Authenticator number match?**  
It adds confirmation of an on-screen number rather than an inattentive approval, helping mitigate unsolicited MFA prompts [R10].

**Q5. Is ordinary Authenticator push equivalent to phishing-resistant FIDO2?**  
No. Enforce a suitable phishing-resistant authentication strength for privileged cloud apps [R05,R11].

**Q6. What makes SSPR truly hybrid?**  
Verified self-service cloud reset plus supported password writeback and confirmation that authoritative AD DS also accepts the new password [R07,R08].

**Q7. Can account session revocation instantly break every active browser session?**  
Not universally. Existing access tokens and resource-local cookies require app-specific consideration [R09].

**Q8. What is a Windows Hello PIN actually doing?**  
It unlocks device-bound cryptographic authentication, rather than being sent as a reusable cloud password [R14].

**Q9. Why use audit mode for on-prem Entra Password Protection?**  
It reveals potential weak-password enforcement impacts before blocking legitimate password changes [R19].

**Q10. Is a Kerberos TDO necessary for WHfB hybrid AD access?**  
No. The relevant cloud Kerberos trust configuration uses an Entra Kerberos **server object**. An additional TDO is for separate trust scenarios [R12,R13].

**Q11. What's the single most important rollout safeguard?**  
Prove backup methods and emergency access before enforcing new Conditional Access controls.

**Q12. How would you explain the whole design to the board?**  
“We control how digital identities are verified, how credentials are issued, how stronger sign-ins are enforced, and how access is stopped and safely recovered when a device is lost.”

---

# 9. 🧹 Rollback and Repository Structure

1. Turn pilot enforced Conditional Access policies to **Report-only/Off** first; test emergency account access.
2. Restore approved authentication methods without removing users' only remaining sign-in option.
3. Delete expired test TAPs and withdraw disposable device registrations/keys with approved process.
4. Revoke lab test certificates/refresh CRL if PKI was used; retain CA trust while any lab user still relies on it.
5. Restore SSPR scoped group and writeback state only after validating recovery alternatives.
6. Revert Password Protection on-premises policy to **Audit** before any additional changes.
7. Withdraw WHfB Intune pilot assignment; never wipe shared devices or clear TPM in routine cleanup.
8. Remove Kerberos object only via official supported procedure after assessing all dependent clients.
9. Re-enable test incident identity **only after** documented fictional recovery and authoritative AD sync.
10. Store screenshots only after actual completion; label incomplete tasks `NOT EXECUTED` or `BLOCKED` explicitly.

```text
SC300-Entra-Authentication-Architect-Evangelist/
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
│   └── capstone-results.md
├── governance/
│   ├── authentication-method-matrix.md
│   ├── credential-recovery-runbook.md
│   ├── change-approval-register.md
│   └── rollback-plan.md
└── speaker-notes/
    └── evangelist-session.md
```

---

# 10. 📚 Official Microsoft References

Links below are authoritative Microsoft Learn pages. Docs are updated independently of the requested October 28, 2026 baseline.

| Ref | Microsoft primary documentation | Topic |
|---|---|---|
| R01 | [Authentication methods policy](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods-manage) | Method governance |
| R02 | [Migration of MFA/SSPR methods](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-methods-manage) | Planning |
| R03 | [Temporary Access Pass](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-temporary-access-pass) | Bootstrap |
| R04 | [Certificate-based authentication setup](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-certificate-based-authentication) | CBA |
| R05 | [Conditional Access MFA tutorial](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-azure-mfa) | MFA |
| R06 | [MFA service settings](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-mfasettings) | Tenant-wide MFA |
| R07 | [SSPR deployment tutorial](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr) | Recovery |
| R08 | [Password writeback](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr-writeback) | Hybrid recovery |
| R09 | [Revoke user access in emergency](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access) | Incident response |
| R10 | [Microsoft Authenticator number matching](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-number-match) | Authenticator |
| R11 | [FIDO2 passkey setup](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2) | Phishing resistance |
| R12 | [Passwordless security keys and on-premises SSO](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-passwordless-security-key-on-premises) | Kerberos server object |
| R13 | [Microsoft Entra Kerberos trust](https://learn.microsoft.com/en-us/entra/identity/authentication/configure-microsoft-entra-kerberos-trust) | Optional TDO |
| R14 | [WHfB cloud Kerberos trust deployment](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/deploy/hybrid-cloud-kerberos-trust) | Windows Hello |
| R15 | [WHfB policy settings](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/policy-settings) | Endpoint policy |
| R16 | [User authentication methods administration](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-userdevicesettings) | Account methods |
| R17 | [Secure registration with CA](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-security-info-registration) | Registration assurance |
| R18 | [Entra Password Protection](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-password-ban-bad) | Password quality |
| R19 | [On-premises Password Protection deployment](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-password-ban-bad-on-premises-deploy) | Proxy and DC agent |
| R20 | [Custom banned-password list](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-configure-custom-password-protection) | Cloud policy |

---

## ✅ Final Portfolio Completion Checklist

- [ ] All **eight** requested technical actions mapped to lab manuals.
- [ ] CBA/TAP/Authenticator/FIDO2 separately configured and tested.
- [ ] Report-only and pilot-enforced MFA evidence captured.
- [ ] SSPR reset verified both cloud and AD DS.
- [ ] WHfB device sign-in and matched Kerberos SSO validated.
- [ ] Disabled account tested, outstanding session limitations documented.
- [ ] Password Protection audit/enforce lifecycle captured.
- [ ] Entra Kerberos server object distinguished clearly from optional TDO.
- [ ] Capstone, negative tests, CISO presentation and rollback records complete.
- [ ] No credentials, certificates with private keys or sensitive tenant identifiers committed.

**Portfolio owner:** Megh Nath Manjhi  
**Target professional role:** Microsoft Security Architect | SC-300 | SC-100 progression | Security Evangelist  
**Disclaimer:** All incidents and organization details are fictional. Results require actual lab execution and reviewer evidence.
