# 🛡️ SC-300 | Microsoft Defender for Cloud Apps: Enterprise App Access Governance

> **Microsoft Security Architect • Identity & Access Administrator • Security Evangelist Portfolio**  
> **Exam baseline:** Skills measured as of **October 28, 2026**  
> **Main topic:** Plan and implement workload identities (20–25%)  
> **Focus:** Manage and monitor app access using Microsoft Defender for Cloud Apps  
> **Deliverable:** Seven advanced hands-on lab manuals, architecture, incident capstone, evidence register, interview bank and official Microsoft references.

![SC-300](https://img.shields.io/badge/SC--300-Identity-0078D4) ![SC-100](https://img.shields.io/badge/SC--100-Architect-512BD4) ![Defender](https://img.shields.io/badge/Defender-Cloud%20Apps-107C10) ![Status](https://img.shields.io/badge/Status-Lab%20Manual-orange)

> [!IMPORTANT]
> **Fictional scenario, not executed evidence.** All company information, people, incidents, apps and test outcomes are fictional. Follow the current Microsoft Learn instructions linked below before changing tenant settings. Use a licensed, isolated lab tenant and test data only. This manual is aligned to the requested exam outline, not a guarantee that every product feature is examinable. Actual screenshots, alerts and execution results must be added after performing the labs.

## 📑 Table of Contents

1. [Mission and learning outcomes](#-mission-and-learning-outcomes)
2. [Enterprise scenario and stakeholders](#-enterprise-scenario-and-stakeholders)
3. [Architecture and operational workflow](#-architecture-and-operational-workflow)
4. [Prerequisites and one-time preparation](#-prerequisites-and-one-time-preparation)
5. [Lab 01: Cloud Discovery](#-lab-01--configure-and-analyze-cloud-discovery)
6. [Lab 02: Connected apps](#-lab-02--configure-connected-apps)
7. [Lab 03: Application-enforced restrictions](#-lab-03--implement-application-enforced-restrictions)
8. [Lab 04: Conditional Access App Control](#-lab-04--configure-conditional-access-app-control)
9. [Lab 05: Access and session policies](#-lab-05--create-access-and-session-policies)
10. [Lab 06: OAuth app governance](#-lab-06--implement-oauth-app-policies)
11. [Lab 07: Cloud app catalog](#-lab-07--manage-the-cloud-app-catalog)
12. [Incident-response capstone](#-incident-response-capstone)
13. [Evidence and acceptance matrix](#-evidence-and-acceptance-matrix)
14. [Architect and evangelist questions](#-architect-and-evangelist-questions)
15. [Cleanup and handover](#-cleanup-and-handover)
16. [Official Microsoft references](#-official-microsoft-references)

---

## 🎯 Mission and learning outcomes

**Mission:** Give NMHFS an auditable, Zero Trust-aligned SaaS governance capability that can discover unsanctioned services, inspect sanctioned application activity, protect sensitive data during sessions, and identify dangerous OAuth grants without indiscriminately blocking employee productivity.

| SC-300 measured skill | Hands-on outcome | Architect decision |
|---|---|---|
| Configure/analyze Cloud Discovery | Discover apps and analyze risk/usage | Evidence quality, user privacy, log source |
| Configure connected apps | Connect Microsoft 365 or other supported SaaS | API scope, connector privileges, ownership |
| Application-enforced restrictions | Restrict unmanaged-device Microsoft 365 sessions | Native app restriction vs reverse proxy |
| Conditional Access App Control | Route pilot web sessions to Defender controls | Browser support, app compatibility, rollback |
| Access and session policies | Deny risky access or block file download | Scope, user/device filters, safe pilot |
| OAuth app policies | Detect and govern suspicious delegated consent | Permission severity and approved publisher |
| Cloud app catalog | Evaluate, tag and govern cloud apps | Risk scoring, sanctions and blocking integration |

### Architect's non-negotiable distinctions

1. **Cloud Discovery** derives usage from supported traffic telemetry; it is not proof that an app has OAuth consent.
2. **App connectors** use provider APIs to observe supported SaaS activities; they are different from Cloud Discovery log collection.
3. **Application-enforced restrictions** rely on a supported target app to implement a limited session. They are not the same as **Defender Conditional Access App Control**.
4. **Conditional Access App Control** controls supported browser sessions using integrated in-browser protection or reverse-proxy paths; native client behavior requires separate review.
5. **Access policies** can block or allow a session; **session policies** can inspect and restrict selected activities within a session.
6. **OAuth app policies** assess app permission grants and behavior; approving or banning an app can have tenant-wide consequences. Use explicit authorization and a test app.
7. **Unsanctioning** in the catalog is a governance decision; effective endpoint/network blocking requires supported enforcement integration and validation.

---

## 🏢 Enterprise scenario and stakeholders

### Northstar Meridian Health & Financial Services (NMHFS)

**Fictional organization:** Bengaluru headquarters, Paris clinical research, London insurance operations. Technology estate includes Microsoft Entra ID, Microsoft 365, Intune, Defender for Endpoint, Defender for Cloud Apps, Microsoft Purview, Azure, and optionally Microsoft Sentinel.

| Fictional person | Role | Responsibility |
|---|---|---|
| Asha Rao | Group CISO | Security policy and risk approval |
| Meghna Iyer | Security Architect | SaaS and session-control design |
| Priya Nair | SOC Lead | Detection, triage and investigation |
| Julien Moreau | Clinical App Owner | Sensitive data access approval |
| Oliver Hughes | SaaS Engineer | Microsoft 365 and partner SaaS connectors |
| Sara Bennett | Clinical reviewer | Managed-device positive test |
| Ethan Clarke | Claims analyst | Unmanaged-device restricted test |
| Diego Fernandes | Help Desk | User impact and recovery validation |

### Fictional security problems

- Employees use personal file-sharing and AI tools without business review.
- The security team cannot reliably distinguish high-use SaaS from high-risk SaaS.
- Sensitive clinical documents may be downloaded from unmanaged browsers.
- OAuth applications receive excessive delegated permissions after informal consent.
- Multiple cloud-app instances have no named owners or review schedule.
- The organization has policies in Entra but no tested end-to-end session enforcement.

**Business success measures:** visible app inventory, classified risk, approved connector coverage, positive/negative device tests, reviewed OAuth grants, incident evidence and reversible policy rollout.

---

## 🏗️ Architecture and operational workflow

```mermaid
flowchart LR
  D[Managed endpoints and network logs] --> DISC[Cloud Discovery]
  DISC --> CAT[Cloud app catalog and risk scores]
  CAT --> GOV[Sanction / unsanction decisions]
  GOV --> EDR[Defender for Endpoint or supported network enforcement]
  M365[Microsoft 365 and supported SaaS] --> CON[API app connectors]
  CON --> MDCA[Defender for Cloud Apps]
  U[Users and browsers] --> ENTRA[Microsoft Entra Conditional Access]
  ENTRA -->|Application-enforced restrictions| APP[Supported Microsoft 365 app]
  ENTRA -->|Conditional Access App Control| MDCA
  MDCA --> APP
  MDCA --> POL[Access, session and OAuth policies]
  POL --> SOC[Defender XDR / SOC]
  SOC --> SIEM[Microsoft Sentinel optional]
```

```mermaid
flowchart TD
  A[Discover SaaS use] --> B[Classify data and app risk]
  B --> C{Business approved?}
  C -->|Yes| D[Sanction, connect and assign owner]
  C -->|No| E[Unsanction and assess enforcement]
  D --> F[Define CA, app restrictions and session policy]
  E --> G[Endpoint/network control test]
  F --> H[Report-only or narrow pilot]
  H --> I[Positive and negative tests]
  G --> I
  I --> J{Pass?}
  J -->|No| K[Troubleshoot and roll back]
  K --> F
  J -->|Yes| L[Monitor incidents, OAuth grants and drift]
  L --> B
```

### Threat and control mapping

| Threat | Detection | Prevention/response | Validation |
|---|---|---|---|
| Shadow IT uploads | Cloud Discovery usage/traffic | Catalog governance and endpoint block | Test known app with supported enforcement |
| SaaS account misuse | Connected app activity | Defender policies and identity remediation | Confirm alert and legitimate/denied session |
| Unmanaged-device download | CA and session monitoring | App-enforced restriction or session policy | Download allowed/blocked matrix |
| OAuth over-consent | OAuth apps and app governance | Review, revoke or ban authorized test app | Verify grant state after action |
| Excessive broad policy | CA sign-in logs, support reports | Scoped pilot, exclusions and rollback | Business app still accessible for approved users |

---

## 🧰 Prerequisites and one-time preparation

### Licensing and services

- Microsoft Defender for Cloud Apps licensing for protected test users and supported features.
- Microsoft Entra ID P1 or higher for Conditional Access app-control scenarios.
- Microsoft 365 test workload (SharePoint Online and OneDrive) with **fictional documents only**.
- Optional Defender for Endpoint integration for continuous Cloud Discovery and unsanctioned app enforcement; otherwise supported firewall/proxy logs or log collector.
- Authorized Security Administrator / Conditional Access Administrator roles as required by each operation.
- Microsoft Defender portal: **https://security.microsoft.com**; Entra portal: **https://entra.microsoft.com**.
- A compliant managed Windows test device and a separate deliberately unmanaged **lab-only** browser device.
- Two pilot identities and a small group `LAB-MDCA-Pilot`; a separate emergency access account excluded from restrictive pilot Conditional Access.
- For OAuth testing, an **approved low-risk test app** with an actual delegated permission grant; do not install unknown third-party apps to generate alerts.

### One-time tenant preparation

1. Confirm the **correct lab tenant** in Entra and Defender portals.
2. In **Entra ID > Users**, create Sara and Ethan lab identities using the tenant's actual verified domain.
3. In **Entra ID > Groups > New group**, create `LAB-MDCA-Pilot` and add only the two pilot identities.
4. In Intune, verify Sara's test device is compliant; confirm Ethan's isolated test device is **not** marked compliant. Do not intentionally weaken a real corporate device.
5. Create a SharePoint test site and upload `NMHFS-LAB-Claims-Sample.docx` with fictional text only. Give both testers appropriate site access for the chosen test.
6. Confirm both can access the site **before** restrictions. Record the baseline sign-in and download outcome.
7. In Defender portal, open **Settings > Cloud Apps** and verify the feature is provisioned, the tenant is licensed, and the admin can view configuration pages.
8. Record the original state of Cloud Discovery integrations, connected apps, CA policies, Defender policies and catalog tags.
9. Define change naming: `LAB-MDCA-*`, `LAB-CA-*`, `LAB-OAUTH-*`. Record ticket, owner, scope, expected outcome and rollback.
10. Use a browser private session for each test principal; preserve correlation IDs, not raw tokens or sensitive user information.

> [!CAUTION]
> Policy navigation and availability differ by tenant, licensing and Defender portal experience. Do not broaden a pilot to **All users** to compensate for missing test data. For CA policies, start in **Report-only** when supported and enable only after a review of the expected impact.

---

## 🔬 Lab 01 | Configure and analyze Cloud Discovery

**Scenario:** Priya suspects unreviewed file-sharing and AI apps are used in three regions, but has only anecdotal reports. NMHFS needs a defensible usage inventory.

**Objective:** Establish a real Cloud Discovery source, inspect discovered applications and generate a scoped risky-app alert.

### Phase A: Select a valid telemetry source

1. In the Defender portal, open **Settings > Cloud Apps > Cloud Discovery** or the current **Cloud Discovery** configuration path.
2. Choose one supported collection path: **Defender for Endpoint integration** for enrolled devices, or **snapshot log upload** for a supported firewall/proxy format.
3. For the Endpoint route, verify Defender for Endpoint is deployed on the lab managed device and the integration is enabled according to [R02]–[R04].
4. For the snapshot route, obtain a **genuine, consented, supported-format** log export from a test firewall/proxy. Do not invent traffic or upload personal browsing records.
5. Open **Cloud Discovery > Snapshot reports** (or corresponding report page), select **Create snapshot report** and upload the actual supported log file.
6. Select the correct **log format/data source** and finish the upload. Check the processing status and parser errors.
7. If using continuous discovery, wait for actual device/network telemetry to populate the dashboard; do not report synthetic counts as findings.

### Phase B: Investigate discovered app activity

8. Open **Cloud Apps > Cloud Discovery > Discovered apps**.
9. Set the available report and date filters to your pilot source and approved observation window.
10. Sort apps by **traffic**, **users** and **risk score**; record each field with its real displayed value.
11. Select one discovered app and inspect **risk score**, compliance factors, categories, users, IPs and traffic information as available.
12. Compare a known business-approved app with a previously unreviewed app. Do not infer maliciousness from popularity alone.
13. Export a redacted report if the portal supports export; preserve the source, time range and filtering criteria.

### Phase C: Create a discovery policy

14. Navigate **Cloud Apps > Policies > Policy management > Shadow IT**.
15. Select **Create policy > App discovery policy**.
16. Name `LAB-MDCA-New-Risky-App` and describe the fictional risk and pilot data source.
17. Choose a **New risky app** template where available, then adjust filters for a low-risk lab pilot.
18. Set **Severity**, **risk-score condition** and, for continuous reports, a realistic daily activity threshold.
19. Set alert recipients to the lab SOC mailbox or test administrator, not a production distribution list.
20. Choose **Alert only** initially; do not automatically unsanction apps without business review.
21. Select **Create** and verify policy status.
22. Review **Alerts** after qualifying **real continuous** telemetry is observed. Snapshot-only reports are not a reliable trigger for continuous app-discovery policy alerts.

**Validation:** Discovery source accepted; actual discovered apps and their scores visible; policy saved; alert outcome recorded as **triggered**, **not triggered**, or **not enough qualifying telemetry**.

**Evidence:** `E01-discovery-source.png`, `E02-discovered-apps.png`, `E03-risk-details.png`, `E04-policy.png`.

**Troubleshoot:** Empty report: check source integration, device onboarding, parser support, time filters and telemetry. No alert: check continuous report, policy filters and thresholds.

**Rollback:** Disable/delete only `LAB-MDCA-New-Risky-App`; disconnect lab-only telemetry source if it is not shared with other controls.

**Evangelist interpretation:** “Cloud Discovery turns unknown app usage into a measurable governance decision, not an automatic accusation.”

---

## 🔬 Lab 02 | Configure connected apps

**Scenario:** Oliver needs activity and permission visibility into NMHFS Microsoft 365, while Paris and London SaaS tenants may require separate supported connectors.

**Objective:** Connect an approved SaaS instance and verify provider API data ingestion.

### Phase A: Plan connector privileges

1. Inventory the SaaS tenant to connect, its data classification, API requirements, business owner and supported connector type.
2. Select **Microsoft 365** as the primary lab app. If already connected, inspect the existing connector instead of creating duplicates.
3. Review the provider API permissions and service-impact implications using [R05].
4. Obtain authorized admin approval for connector access. Do not use personal production credentials.
5. Record the connector name, provider tenant ID (redacted in public evidence), administrator, scope and planned removal process.

### Phase B: Connect the application

6. Open **Microsoft Defender > Settings > Cloud Apps > App connectors**.
7. Select **Connect an app** and choose **Microsoft 365**, if not already connected.
8. Follow the displayed provider authorization and consent process with an appropriately privileged test admin.
9. Review requested permissions before granting; cancel if the app or tenant is not the intended lab environment.
10. Complete the connection and return to the **App connectors** list.
11. Inspect the connector's **status**, instance name and any connection errors.
12. If the SaaS platform supports multiple instances, document the distinction between connected instances and confirm that the correct one is selected.

### Phase C: Verify activities and governance

13. Open **Cloud Apps > Activity log** or the current Defender activity investigation experience.
14. Filter by the connected app and test identity.
15. Have Sara create or modify a **fictional** document in the approved test workload.
16. Recheck the activity log and record whether that event becomes visible. Provider API ingestion may not be immediate.
17. Review supported app-specific activity and file policy capabilities; do not assume all vendors expose identical telemetry.
18. Capture connection status and one redacted activity record with timestamps.

**Validation:** Connector is healthy and at least one supported test activity is observed, or an explicit API/permission limitation is documented.

**Evidence:** `E05-connector-status.png`, `E06-provider-consent.png`, `E07-activity-log.png`.

**Troubleshoot:** Verify licensing, connector permissions, supported provider API, throttling and activity ingestion window. Check that the correct SaaS instance was authorized.

**Rollback:** Disconnect only a connector created exclusively for this lab after confirming no shared Defender policies depend on it.

**Architect interpretation:** “API connection grants deep visibility, so connector permission approval deserves the same rigor as privileged identity approval.”

---

## 🔬 Lab 03 | Implement application-enforced restrictions

**Scenario:** Ethan uses a personally owned device to read claims documents in SharePoint. NMHFS permits browser viewing but seeks to limit downloads on unmanaged devices.

**Objective:** Apply Entra Conditional Access **Use app enforced restrictions** and configure the supported Microsoft 365 application-side restriction.

> [!NOTE]
> This lab deliberately uses **application-enforced restrictions**, not the Defender reverse-proxy session control used in Labs 04–05. The actual limited experience depends on the target app's supported controls. See [R06] and [R07].

### Phase A: Configure SharePoint's unmanaged-device behavior

1. In **SharePoint admin center**, open **Policies > Access control > Unmanaged devices**.
2. Record the existing setting before making a lab change.
3. Select **Allow limited, web-only access** if the test tenant and licensing support this configuration.
4. Review any options for limiting downloads, printing and syncing; save the approved lab setting.
5. Ensure the test site contains only fictional content and that both test users retain SharePoint site permissions.

### Phase B: Create Conditional Access policy

6. In **Entra admin center > Entra ID > Conditional Access > Policies**, select **New policy**.
7. Name `LAB-CA-M365-AppEnforced-Unmanaged`.
8. Under **Users**, include `LAB-MDCA-Pilot`; exclude the emergency access account and any documented test break-glass identity.
9. Under **Target resources**, select the supported **Office 365** resource grouping or the relevant Microsoft 365 app(s) following Microsoft's dependency guidance.
10. Under **Conditions > Device platforms** or device filters, avoid unnecessary complexity; let the supported application interpret managed/compliant device signals.
11. Under **Access controls > Session**, choose **Use app enforced restrictions**.
12. Select **Report-only**, review all assignments and create the policy.
13. Use **What If** and sign-in logs to assess expected impact; remember What If cannot prove every downstream app experience.
14. After controlled review, change the policy state to **On** for the pilot only.

### Phase C: Test managed versus unmanaged sessions

15. Sign in to the test SharePoint site as Sara from the **compliant managed device**.
16. Attempt to open and download the fictional document; record the observed behavior.
17. Sign in as Ethan from the **unmanaged lab browser** and open the same document.
18. Attempt download, print and sync actions that the selected SharePoint restriction is designed to limit.
19. Inspect the user's sign-in record and Conditional Access evaluation details.
20. Compare actual behavior with the application-side SharePoint restriction and record unsupported paths separately.

**Expected:** Managed device receives the configured full experience; unmanaged device receives the supported limited web experience. Do not claim universal blocking of all clients or all data channels.

**Evidence:** `E08-sharepoint-unmanaged-setting.png`, `E09-ca-policy.png`, `E10-managed-unmanaged-results.png`.

**Troubleshoot:** Check SharePoint policy, resource targeting, device compliance state, browser/session refresh, and overlapping Conditional Access policies.

**Rollback:** Return CA policy to **Off** and restore the previous SharePoint unmanaged-device setting using the baseline screenshot.

**Evangelist message:** “The identity system communicates device trust; the Microsoft 365 application implements the limited experience.”

---

## 🔬 Lab 04 | Configure Conditional Access App Control

**Scenario:** NMHFS wants session-level visibility and protection for a supported SaaS app without blocking all browser access from noncorporate devices.

**Objective:** Route a narrow pilot app session through Defender for Cloud Apps and validate supported browser behavior.

### Phase A: Confirm compatibility

1. Choose a **supported Entra-integrated SaaS application**, such as the licensed lab SharePoint/OneDrive workload, that has a working sign-in flow.
2. Verify Defender for Cloud Apps and Entra P1 licensing and supported browser behavior using [R08]–[R10].
3. Check the app's certificate chain, authentication method, URL redirects and any known unsupported features.
4. Record baseline access from managed and unmanaged test devices.
5. Confirm that any required app onboarding is complete; Entra-integrated apps may be automatically onboarded in the current experience.

### Phase B: Create Entra Conditional Access session routing

6. Open **Entra admin center > Entra ID > Conditional Access > Policies > New policy**.
7. Name `LAB-CA-Route-To-MDCA`.
8. Include `LAB-MDCA-Pilot` only; exclude emergency access accounts.
9. Under **Target resources**, select the specific supported lab app, taking dependent Microsoft 365 resources into account.
10. Under **Access controls > Session**, select **Use Conditional Access App Control**.
11. Choose **Monitor only** if offered for the initial pilot.
12. Set the policy to **Report-only** for assessment, save and review the What If result.
13. Once approved, set policy **On** for the pilot to route sessions; **report-only does not itself establish live session routing**.

### Phase C: Verify the session path

14. From Ethan's isolated browser, open the target app and sign in.
15. Check whether the browser uses Defender's supported **in-browser protection** or a reverse-proxy URL ending in `mcas.ms`, depending on browser/app support.
16. In **Defender portal > Cloud Apps > Conditional Access App Control** (or corresponding activity/session view), inspect the app and session records.
17. Verify the app remains functional for supported workflows and document redirects or embedded resources that fail.
18. Compare a browser session with any relevant native-client scenario; do not assume that a browser session policy automatically protects all native clients.
19. Record the app's onboarding state and the session routing result.

**Validation:** Correct pilot identity and app are routed to Defender session control; a session/activity record is visible, or a documented compatibility gap is found.

**Evidence:** `E11-ca-routing.png`, `E12-session-route.png`, `E13-app-compatibility.png`.

**Troubleshoot:** Check CA policy On status, supported app, app onboarding, browser, certificate chain, URL redirection and network requirements. If app breaks, disable the lab routing policy and investigate before expanding scope.

**Rollback:** Disable `LAB-CA-Route-To-MDCA`; revert lab-only manual onboarding settings if created.

**Architect interpretation:** “Routing is the prerequisite for real-time inspection. A saved Defender session policy is not sufficient if traffic never reaches the enforcement path.”

---

## 🔬 Lab 05 | Create access and session policies

**Scenario:** An unmanaged device should not access an especially sensitive SaaS workflow, but employees may still view low-risk SharePoint content without downloading protected files.

**Objective:** Build **one access policy** and **one session policy** with distinct decisions and test them.

### Phase A: Create a narrowly scoped access policy

1. Confirm Lab 04 routing works for the selected app and pilot group.
2. Open **Microsoft Defender > Cloud Apps > Policies > Policy management**.
3. Select **Create policy > Access policy**.
4. Name `LAB-MDCA-Block-HighRisk-App-Access` and document its scope.
5. Select the **supported test application** and the appropriate pilot user/device filters. Avoid all-users targeting.
6. Configure a test condition such as **unmanaged device** for a restricted app, following the device signal options available in your tenant.
7. Choose the **Block** access action only for the isolated pilot; configure user notification if supported.
8. Save and verify the policy appears as active.
9. Attempt access from the intentionally unmanaged test browser; record denial.
10. Test the managed device or an excluded approved account to confirm the intended access remains possible.

### Phase B: Create a session policy for file downloads

11. Return to **Policy management > Create policy > Session policy**.
12. Name `LAB-MDCA-Block-Downloads-Unmanaged`.
13. Set **Session control type = Control file download (with inspection)** where available.
14. Filter for the approved pilot app and the unmanaged-device condition; avoid a broader scope than needed.
15. Configure **Block** download of fictional sensitive documents, using supported file/classification filters where licensed.
16. Select alert severity, notification and any user-facing explanation.
17. Save the policy and verify it is enabled.
18. Sign in as Ethan from the unmanaged lab browser and open the fictional SharePoint document.
19. Attempt download; record whether Defender blocks it and whether a policy alert/activity record appears.
20. Repeat from Sara's compliant device and verify the intended full-access path, subject to other policies.
21. Test a document not meeting the sensitive-content filter, if one was configured, to prove policy precision.

### Phase C: Validate interaction and gaps

22. Review the relevant **Defender activity log**, policy matches and alerts.
23. Check **Entra sign-in logs** to distinguish a CA denial from a Defender access/session action.
24. Review whether the chosen app is a **host app** or a **resource app**. If the workflow uses SharePoint as a resource behind Teams, confirm the relevant resource-app policy separately.
25. Record native-client and browser limitations, any user experience changes and the rollback plan.

**Expected:** Access policy blocks its defined high-risk session; session policy allows sign-in but prevents the configured sensitive download. Actual behavior must be demonstrated, not assumed.

**Evidence:** `E14-access-policy.png`, `E15-session-policy.png`, `E16-blocked-download.png`, `E17-managed-allowed.png`.

**Troubleshoot:** If a session policy does not match, confirm CA routing, device signals, app/resource targeting, browser compatibility and file inspection requirements.

**Rollback:** Disable both `LAB-MDCA-*` policies; preserve redacted evidence and confirm normal test app access returns.

**Evangelist message:** “A blocked session and a blocked download solve different business problems. Choose the least disruptive control that still protects the data.”

---

## 🔬 Lab 06 | Implement OAuth app policies

**Scenario:** Priya finds a newly consented test analytics integration requesting access beyond its approved business purpose. The SOC needs to review permission grants before taking disruptive action.

**Objective:** Inventory OAuth delegated grants, create a risk policy and perform controlled approval/ban/remediation of a test app.

### Phase A: Inspect OAuth apps

1. Verify a supported platform such as Microsoft 365 is connected in Lab 02.
2. In **Defender portal > Cloud Apps > OAuth apps**, open the delegated-permission inventory if this is the enabled experience.
3. If **App governance** is enabled, navigate instead to **App governance > Overview / Policies / Apps** as applicable.
4. Filter by the known approved test OAuth app and inspect its **publisher**, permission levels, consenting users and app state.
5. Export a redacted inventory where supported.
6. Distinguish **delegated permissions** shown by the classic OAuth app inventory from **application permissions** that may be assessed through app governance/Entra separately.
7. Record any grant that does not match the fictional business requirement, but do not infer compromise solely from permission count.

### Phase B: Create a policy

8. For classic experience, open **Cloud Apps > Policies > Policy management > Threat detection**.
9. Select **Create policy > OAuth app policy**.
10. Name `LAB-OAUTH-HighPermission-Review`.
11. Set filters for **high-severity permissions** and other supported signals such as low community use or unusually broad user consent.
12. Configure **Alert only** as the initial governance action.
13. Save and verify the policy is listed.
14. If App governance is the available experience, go to **App governance > Policies > Microsoft 365 > Create new policy**, select a suitable **Permissions/Risk management** template or custom policy and configure the equivalent lab detection.
15. Avoid using the **Last used** condition if the portal marks it temporarily unavailable; choose an available supported condition.

### Phase C: Controlled remediation

16. Review any qualifying alert generated by a **real authorized test grant**. If none qualifies, record **no qualifying event** rather than fabricate an alert.
17. Compare the app's actual granted permissions with its approved request, publisher verification and owner.
18. For an approved low-risk test app, document the rationale and mark it **Approved** if the available workflow supports that action.
19. For a separate lab-only app confirmed inappropriate, obtain the fictional security approval and use the supported **Ban** or revoke-consent action.
20. Before banning, verify that this can **disable the associated enterprise application** and affect other users; do not test against shared or production apps.
21. Inspect **Entra > Enterprise apps > Permissions** and the app's enabled status after the action.
22. Test the lab app's access after remediation and record the actual result.
23. Review audit and alert records, assign a case owner and document the business notification.

**Evidence:** `E18-oauth-inventory.png`, `E19-oauth-policy.png`, `E20-review-decision.png`, `E21-consent-remediation.png`.

**Troubleshoot:** Empty OAuth inventory may indicate missing supported app connector, no delegated grants, incorrect app-governance view or insufficient permissions. Policies require qualifying authorized apps and may not produce immediate alerts.

**Rollback:** Restore only explicitly approved lab app permissions and enablement; disable/delete the test policy after collecting evidence.

**Architect interpretation:** “OAuth governance must evaluate what the app can do with the permission, not just whether someone clicked Accept.”

---

## 🔬 Lab 07 | Manage the Cloud app catalog

**Scenario:** A new collaboration tool appears in Cloud Discovery. Its risk score is low, but its usage is significant. The company needs a documented sanctioning decision and a tested enforcement path.

**Objective:** Assess catalog entries, classify sanctioned/unsanctioned apps, create a custom app record where appropriate and validate enforcement integration.

### Phase A: Analyze catalog risk

1. Open **Microsoft Defender > Cloud Apps > Cloud app catalog**.
2. Search for a known approved business app; inspect category, score and the risk factors displayed.
3. Search for the fictional candidate service only if it has a **real corresponding catalog entry**; otherwise use a real lab-selected candidate without claiming it represents the fictional brand.
4. Compare security, compliance, legal and general-risk factors from the catalog details.
5. Record the actual catalog score and which factors drove the business decision.
6. Review the app's discovered usage (if available) separately from its intrinsic catalog risk score.

### Phase B: Tag and govern

7. Open the selected catalog/discovered app record.
8. Assign a **Sanctioned** tag to the approved lab app where the portal allows it.
9. Assign an **Unsanctioned** tag to a separately selected **lab-only** app after a documented risk decision.
10. Use a **Monitored** or custom tag for an app requiring more evidence, if the feature is available.
11. Confirm tags are visible in Cloud Discovery and related policy filters.
12. Where a legitimate internal SaaS is missing from the catalog, use the documented **custom app** creation workflow; supply actual approved app domains and category. Do not invent an internet domain.

### Phase C: Validate enforcement integration

13. Check whether the tenant uses **Defender for Endpoint** or a supported firewall/SWG integration for unsanctioned app blocking.
14. Verify the relevant enforcement integration is enabled and that the lab device is in the correct scope.
15. From the lab device, attempt to visit the unsanctioned test app and record the actual block/allow behavior.
16. If traffic is not blocked, document **tagged but not enforced**; do not claim catalog tagging itself blocked the app.
17. Verify the sanctioned app remains accessible and the user is not unnecessarily interrupted.
18. Review relevant endpoint alerts, network enforcement logs and Cloud Discovery reports for consistency.

### Phase D: Governance review

19. Document app owner, sanctioning rationale, score, usage, approved data types and reassessment date.
20. Review whether a sanctioned app has connected API visibility or only discovery telemetry; label the coverage accurately.
21. Define an exception process for critical business use, including time-limited approval and periodic reassessment.

**Evidence:** `E22-catalog-risk.png`, `E23-tags.png`, `E24-enforcement-test.png`, `E25-exception-register.md`.

**Troubleshoot:** Missing catalog entry: check custom app support. Tag not blocking: inspect Defender for Endpoint/network enforcement and device policy propagation. App score not visible: check data source and permissions.

**Rollback:** Remove lab tags and custom app records where safe; revert only test enforcement changes, and verify business-approved apps remain reachable.

**Evangelist message:** “A risk score guides governance; it does not replace the business owner's decision or a technically verified enforcement control.”

---

## 🚨 Incident-response capstone

### Incident NMHFS-IR-2026-062: Shadow SaaS, unmanaged download and OAuth over-consent

**Simulated incident:** A high-use unsanctioned app is discovered, Ethan attempts a sensitive download from an unmanaged browser, and Priya finds a suspicious delegated OAuth grant. The goal is to correlate evidence without treating three separate signals as proof of a single attack.

### SOC and architect runbook

1. Open the incident ticket; record detection source, identities, app names/IDs, device IDs, timestamps and responsible owner.
2. Review **Cloud Discovery** source integrity, app risk score, user counts and observed traffic. Record whether the report is snapshot or continuous.
3. Check **Cloud app catalog** sanctioning state and whether enforcement actually exists.
4. Inspect **Entra Conditional Access** sign-in details for the relevant user, app and device.
5. Inspect **Defender session/activity logs** for a matched access/session policy; confirm if a download was blocked or merely observed.
6. Inspect **OAuth apps/App governance** for app publisher, consented users, delegated scopes and available detections.
7. Determine whether events are related or coincidental; avoid attributing compromise without evidence.
8. Obtain authorized approval to revoke a demonstrably unnecessary **lab** OAuth grant and/or block the unsafe lab app.
9. Preserve forensic evidence with tokens and personal information redacted.
10. Re-test: managed user permitted, unmanaged sensitive download denied, sanctioned app accessible, unsanctioned app blocked only if enforcement integration is configured.
11. Verify no overlapping policy causes unintended denial to clinical operations.
12. Publish root cause, remediation, exceptions, control owner, residual risk and review date.

```mermaid
sequenceDiagram
  participant SOC as Priya SOC
  participant Discovery as Cloud Discovery
  participant Defender as Defender for Cloud Apps
  participant Entra as Microsoft Entra
  participant Owner as App Owner
  SOC->>Discovery: Inspect real usage and risk
  Discovery-->>SOC: App, users, traffic, source
  SOC->>Defender: Inspect sessions and OAuth grants
  Defender-->>SOC: Policy match and permission evidence
  SOC->>Entra: Correlate sign-in and CA evaluation
  Entra-->>SOC: Device, app and correlation IDs
  SOC->>Owner: Request business classification
  Owner-->>SOC: Sanction or remediation approval
  SOC->>Defender: Apply authorized lab-only action
  SOC->>Entra: Retest positive and negative journeys
  SOC->>Owner: Close with evidence and residual risk
```

### Capstone acceptance criteria

- [ ] Discovery source and report time window documented.
- [ ] Cloud app score and sanctioning decision recorded separately.
- [ ] Connected app activity verified or limitation explained.
- [ ] CA app-enforced restriction tested on both device types.
- [ ] Defender session routing proven before claiming session-policy enforcement.
- [ ] OAuth delegated permissions reviewed; unauthorized lab grant removed only after approval.
- [ ] Positive and negative tests repeated after remediation.
- [ ] Business owner and SOC sign-off recorded.

---

## 📸 Evidence and acceptance matrix

| Lab | Evidence IDs | Required outcome | Status |
|---|---|---|---|
| 01 | E01–E04 | Discovery report and policy | ☐ Not run |
| 02 | E05–E07 | Healthy connector and activity | ☐ Not run |
| 03 | E08–E10 | Managed/unmanaged app restrictions | ☐ Not run |
| 04 | E11–E13 | CA App Control routing and compatibility | ☐ Not run |
| 05 | E14–E17 | Access denial and session download control | ☐ Not run |
| 06 | E18–E21 | OAuth policy and approved remediation | ☐ Not run |
| 07 | E22–E25 | Catalog risk, tags and enforcement test | ☐ Not run |
| Capstone | C01–C06 | Investigation, containment and retest | ☐ Not run |

```yaml
lab_id: MDCA-05
change_ticket: NMHFS-LAB-MDCA-005
business_owner: Julien Moreau (fictional)
security_architect: Meghna Iyer (fictional)
tenant_id: REDACTED
source_telemetry: NOT_VERIFIED
policy_status: NOT_EXECUTED
managed_device_result: NOT_EXECUTED
unmanaged_device_result: NOT_EXECUTED
alert_correlation: PENDING
rollback_result: NOT_EXECUTED
```

> [!TIP]
> Screenshot placeholders are not results. Capture before/after policy states, sign-in IDs, device compliance state, policy match and actual user-visible behavior. Redact tenant identifiers and personal information before publishing to GitHub.

---

## 🎙️ Architect and evangelist questions

**Q1. What is the difference between Cloud Discovery and connected apps?**  
**Model answer:** Discovery analyzes network/endpoint cloud-service usage; app connectors use provider APIs for supported activity and governance visibility.

**Q2. Is every discovered app malicious?**  
**Model answer:** No. Risk, actual usage, data classification, vendor posture and business need determine the decision.

**Q3. Does a Cloud Discovery snapshot automatically generate continuous policy alerts?**  
**Model answer:** No. Discovery policy alert behavior depends on qualifying continuous telemetry; snapshot reports have different use and limitations.

**Q4. What is application-enforced restriction?**  
**Model answer:** Entra sends session/device context to supported apps, which implement their own limited experience, such as restricted SharePoint access.

**Q5. How does Conditional Access App Control differ?**  
**Model answer:** It routes supported sessions to Defender for Cloud Apps for real-time monitoring and policy enforcement.

**Q6. Can a session policy work without a routing policy?**  
**Model answer:** Not for a browser session that never traverses the applicable Defender enforcement path. Verify CA routing first.

**Q7. Access policy versus session policy?**  
**Model answer:** Access policies can block entry; session policies can restrict actions after access, such as sensitive file downloads.

**Q8. Why might a Teams policy fail to block a SharePoint download?**  
**Model answer:** Teams can be the host app while SharePoint is the resource app; policy coverage and app dependencies must be evaluated separately.

**Q9. Does a catalog Unsanctioned tag block traffic by itself?**  
**Model answer:** No. Supported endpoint or network enforcement integration is needed, and actual blocking must be tested.

**Q10. What makes OAuth consent risky?**  
**Model answer:** Users may authorize a third-party app to access organizational data beyond the justified business requirement.

**Q11. What is the difference between delegated and application permissions?**  
**Model answer:** Delegated permissions act with a signed-in user context; application permissions enable app-only access. Inventory coverage varies by feature.

**Q12. Why avoid banning a production OAuth app as a test?**  
**Model answer:** Banning can disable the associated enterprise application and disrupt legitimate users.

**Q13. What does a Cloud app catalog score represent?**  
**Model answer:** A risk evaluation across vendor/security/compliance characteristics, not a definitive verdict of compromise.

**Q14. What are the most important connector health checks?**  
**Model answer:** Correct instance, authorization, API permissions, provider support, connection state and evidence of actual ingested activities.

**Q15. How should the SOC investigate an unmanaged download?**  
**Model answer:** Correlate user/device, Entra sign-in and CA result, Defender session policy match, resource app and user-visible outcome.

**Q16. Why start with a narrow pilot?**  
**Model answer:** Reverse-proxy or app-enforced controls can affect browser and application behavior; a pilot limits unintended disruption.

**Q17. What does Report-only prove?**  
**Model answer:** It helps evaluate Conditional Access impact, but it does not prove live Defender session enforcement.

**Q18. What is the role of Microsoft Purview?**  
**Model answer:** Information protection labels and content classification can help identify sensitive documents where supported by the chosen session policy.

**Q19. What should be documented in a sanctioning decision?**  
**Model answer:** App owner, risk score, actual use, data types, approval, enforcement path, exception expiry and reassessment date.

**Q20. What is the executive value of Defender for Cloud Apps?**  
**Model answer:** Visibility into unsanctioned SaaS, risk-informed access decisions, stronger protection of sensitive sessions and auditable OAuth governance.

---

## 🧹 Cleanup and handover

1. Export redacted evidence, policy names and approval records.
2. Disable `LAB-CA-*` policies created for this exercise; verify expected baseline access returns.
3. Disable/delete `LAB-MDCA-*` discovery, access and session policies after collecting results.
4. Disable/delete `LAB-OAUTH-*` policies and restore only approved lab grants.
5. Remove test catalog tags/custom app records if they are not needed by other exercises.
6. Disconnect a connector **only if** it was created for the lab and no other policies depend on it.
7. Restore SharePoint unmanaged-device controls to their captured baseline.
8. Remove test documents, groups and users after checking dependent labs.
9. Review Defender for Endpoint/network enforcement changes so no lab block rule affects real business apps.
10. Deliver an operational runbook: owners, risk criteria, policy review cadence, alert triage, exception handling and rollback.

### Suggested GitHub repository structure

```text
SC300-Defender-Cloud-Apps/
├── README.md
├── evidence/
│   ├── lab-01/
│   ├── lab-02/
│   ├── lab-03/
│   ├── lab-04/
│   ├── lab-05/
│   ├── lab-06/
│   ├── lab-07/
│   └── capstone/
├── diagrams/
├── templates/
│   ├── app-risk-register.md
│   ├── oauth-review-checklist.md
│   └── session-policy-test-matrix.md
└── lessons-learned.md
```

---

## 🔗 Official Microsoft references

1. **[R01]** [SC-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)
2. **[R02]** [Cloud app discovery overview](https://learn.microsoft.com/en-us/defender-cloud-apps/set-up-cloud-discovery)
3. **[R03]** [Discover and manage Shadow IT](https://learn.microsoft.com/en-us/defender-cloud-apps/tutorial-shadow-it)
4. **[R04]** [Create Cloud Discovery policies](https://learn.microsoft.com/en-us/defender-cloud-apps/cloud-discovery-policies)
5. **[R05]** [Connect apps using API connectors](https://learn.microsoft.com/en-us/defender-cloud-apps/enable-instant-visibility-protection-and-governance-actions-for-your-apps)
6. **[R06]** [Application-enforced restrictions](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-app-enforced-restrictions)
7. **[R07]** [SharePoint access from unmanaged devices](https://learn.microsoft.com/en-us/sharepoint/control-access-from-unmanaged-devices)
8. **[R08]** [Conditional Access App Control overview](https://learn.microsoft.com/en-us/defender-cloud-apps/conditional-access-app-control-how-to-overview)
9. **[R09]** [Conditional Access App Control architecture](https://learn.microsoft.com/en-us/defender-cloud-apps/proxy-intro-aad)
10. **[R10]** [Manual app onboarding with Entra ID](https://learn.microsoft.com/en-us/defender-cloud-apps/apps-manual-onboarding-with-microsoft-entra-id)
11. **[R11]** [Create Defender session policies](https://learn.microsoft.com/en-us/defender-cloud-apps/session-policy-aad)
12. **[R12]** [Block sensitive downloads](https://learn.microsoft.com/en-us/defender-cloud-apps/use-case-proxy-block-session-aad)
13. **[R13]** [Device management signals in App Control](https://learn.microsoft.com/en-us/defender-cloud-apps/conditional-access-app-control-identity)
14. **[R14]** [OAuth app permission policies](https://learn.microsoft.com/en-us/defender-cloud-apps/app-permission-policy)
15. **[R15]** [Manage OAuth apps](https://learn.microsoft.com/en-us/defender-cloud-apps/manage-app-permissions)
16. **[R16]** [Create app governance policies](https://learn.microsoft.com/en-us/defender-cloud-apps/app-governance-app-policies-create)
17. **[R17]** [Turn on app governance](https://learn.microsoft.com/en-us/defender-cloud-apps/app-governance-get-started)
18. **[R18]** [App governance policy overview](https://learn.microsoft.com/en-us/defender-cloud-apps/app-governance-app-policies-overview)
19. **[R19]** [Defender for Cloud Apps documentation](https://learn.microsoft.com/en-us/defender-cloud-apps/)
20. **[R20]** [Get started with Defender for Cloud Apps](https://learn.microsoft.com/en-us/defender-cloud-apps/get-started)
21. **[R21]** [Cloud app discovery policies and risk](https://learn.microsoft.com/en-us/defender-cloud-apps/policies-cloud-discovery)
22. **[R22]** [Cloud app visibility and control](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/cloud-app-security)
23. **[R23]** [Entra Conditional Access session controls](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-session)
24. **[R24]** [Conditional Access target resources](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-cloud-apps)
25. **[R25]** [Conditional Access policy logic](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-policies)
26. **[R26]** [App Proxy integration with Defender for Cloud Apps](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-integrate-with-microsoft-cloud-application-security)

---

## ✅ Portfolio completion statement

**Coverage:** All **seven** requested areas under **Plan and implement workload identities (20–25%)**, using the **October 28, 2026** SC-300 skills baseline.  
**Level:** SC-300 hands-on implementation + SC-100 architect reasoning + Security Evangelist storytelling.  
**Status:** **Manual prepared; actual tenant changes, telemetry, policy tests, screenshots and SOC findings are not executed.**

> *A mature SaaS security architecture does not merely identify risky apps. It connects identity, data, device trust and application behavior to enforce the right action while preserving legitimate work.*
