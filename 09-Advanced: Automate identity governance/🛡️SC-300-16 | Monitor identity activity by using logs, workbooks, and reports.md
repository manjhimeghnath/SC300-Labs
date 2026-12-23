# 🛡️ SC-300 | Enterprise Identity Monitoring, Investigation & Security Posture

**Microsoft Security Architect & Security Evangelist | Advanced Hands-on Lab Portfolio**

![SC-300](https://img.shields.io/badge/SC--300-Identity%20Governance-0078D4) ![Level](https://img.shields.io/badge/Level-Architect%20%2B%20Evangelist-7030A0) ![Format](https://img.shields.io/badge/Format-Hands--on%20Labs-00875A)

> **Exam domain:** Plan and automate identity governance (20–25%)  
> **Skills reference requested:** October 28, 2026  
> **Focus:** Monitor identity activity using logs, workbooks, reports, and Identity Secure Score  
> **Lab status:** Designed procedures; screenshots and findings must be collected during execution.

## 📑 Table of Contents
1. [Executive mission](#-executive-mission)
2. [Fictional enterprise and threat model](#-fictional-enterprise-and-threat-model)
3. [Architecture](#-architecture)
4. [Prerequisites and deployment preparation](#-prerequisites-and-deployment-preparation)
5. [Lab 01: Investigate Entra activity logs](#-lab-01-investigate-entra-activity-logs)
6. [Lab 02: Export identity logs to three destinations](#-lab-02-export-identity-logs-to-three-destinations)
7. [Lab 03: Hunt identity threats using KQL](#-lab-03-hunt-identity-threats-using-kql)
8. [Lab 04: Build identity workbooks and reports](#-lab-04-build-identity-workbooks-and-reports)
9. [Lab 05: Improve Identity Secure Score](#-lab-05-improve-identity-secure-score)
10. [Enterprise incident capstone](#-enterprise-incident-capstone)
11. [Evidence register and acceptance criteria](#-evidence-register-and-acceptance-criteria)
12. [Architect and Evangelist interview bank](#-architect-and-evangelist-interview-bank)
13. [Cleanup and cost control](#-cleanup-and-cost-control)
14. [Official Microsoft references](#-official-microsoft-references)

## 🎯 Executive Mission

Design a defensible, auditable identity-monitoring operating model for a regulated multinational organization. Build a repeatable path from **Entra events → diagnostic export → Log Analytics investigation → executive reporting → posture improvement**. Demonstrate both successful control operation and failure handling. Do not confuse a missing event with proof that no event occurred.

### Learning outcomes
- Interpret interactive/noninteractive sign-in, directory audit, and provisioning activity.
- Route appropriate diagnostic categories to analytics, archive, and streaming destinations.
- Author KQL hunts that correlate suspicious access and directory changes.
- Publish operational dashboards with drill-down and controlled sharing.
- Baseline and improve Identity Secure Score through measured remediation.

## 🏢 Fictional Enterprise and Threat Model

**Northstar Meridian Health & Financial Services (NMHFS)** operates in Bengaluru, Paris, and London. Its environment includes hybrid AD DS, Microsoft Entra ID, Microsoft 365, Azure workloads, HR-driven provisioning, partner B2B accounts, Microsoft Defender XDR, Microsoft Sentinel, and a 24×7 SOC.

| Fictional stakeholder | Responsibility | Monitoring concern |
|---|---|---|
| Asha Rao, Global Identity Architect | Design and governance | Fragmented visibility across regions |
| Claire Dubois, Paris IAM Lead | Joiner/mover/leaver controls | Provisioning failures |
| Oliver Reed, London SOC Lead | Detection and response | Risky sign-ins and privilege changes |
| Priya Nair, Cloud Platform Engineer | Azure logging pipeline | Missing logs and unexpected costs |
| Daniel Brooks, Compliance Officer | Evidence and retention | Incomplete audit trail |
| Sofia Laurent, SaaS Owner | Enterprise app operations | Unexpected app consent and assignments |

### Case narrative
A contractor's account shows unusual sign-in failures, a subsequent successful login, and an unexpected group membership change. At the same time, a SaaS provisioning job fails for several departing users. The executive team requests proof of detection coverage, a durable evidence path, and a measurable identity-security improvement plan.

**Threats:** credential abuse, excessive permissions, malicious administrative changes, stale external access, provisioning drift, telemetry blind spots, and over-retention of sensitive logs.

**Design principles:** least privilege, separation of duties, regional privacy review, immutable or restricted archive where required, explicit log retention, data minimization, documented response ownership, and tested restoration.

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Workforce and guest sign-ins] --> E[Microsoft Entra ID]
    B[Directory and application changes] --> E
    C[Provisioning jobs] --> E
    E --> D[Diagnostic settings]
    D --> L[Log Analytics workspace]
    D --> S[Azure Storage archive]
    D --> H[Azure Event Hubs]
    L --> K[KQL investigations]
    L --> W[Azure Monitor workbooks]
    L --> M[Microsoft Sentinel optional]
    K --> SOC[SOC response]
    W --> GOV[Identity governance board]
    E --> Q[Identity Secure Score]
    Q --> GOV
```

```mermaid
sequenceDiagram
    participant U as Test identity
    participant E as Microsoft Entra
    participant LA as Log Analytics
    participant SOC as SOC analyst
    participant G as Governance owner
    U->>E: Controlled sign-in and group change
    E->>LA: Diagnostic event export
    SOC->>LA: KQL correlation and verification
    LA-->>SOC: Matching records with timestamps
    SOC->>G: Evidence-backed incident recommendation
    G->>E: Approve least-privilege remediation
    E-->>LA: Subsequent audit event
    SOC->>LA: Verify remediation event
```

## 🧰 Prerequisites and Deployment Preparation

### Environment and permissions
1. Use an **isolated, authorized test tenant/subscription**. Never generate suspicious authentication traffic against real employees.
2. Confirm Microsoft Entra ID licensing for desired logs, workbooks, Identity Secure Score recommendations, and optional Sentinel/Defender features. Features and retention vary by license.
3. Obtain an Entra role authorized to read sign-in/audit/provisioning data; roles such as **Reports Reader** or **Security Reader** may be appropriate for investigation, while configuring diagnostic settings requires additional permissions. Validate role requirements against current Microsoft documentation.
4. Obtain Azure RBAC rights to create/manage resource groups, Log Analytics, Storage, Event Hubs and diagnostic settings. Use separate deployment and investigation identities where feasible.
5. Prepare two test users (`nmhfs.lab.user1`, `nmhfs.lab.user2`), one lab security group (`NMHFS-LAB-IdentityMonitor`), and a test enterprise app with provisioning enabled **only if available**.
6. Record tenant ID, subscription ID, region, license, owner, cost center, and deletion date in your private lab journal. Never commit tenant IDs, secrets, access tokens, or personal information to public GitHub.
7. Select a permitted Azure region after reviewing data residency, privacy, cross-region export and Event Hubs consumer requirements.
8. Set a small Azure budget alert; Log Analytics ingestion, retention, Storage, Event Hubs and Sentinel can incur charges.

### Deployment variables (examples; replace with your own unique values)
```powershell
$ResourceGroup = 'rg-nmhfs-identity-monitor-lab'
$Location = 'centralindia'
$Workspace = 'law-nmhfs-identity-lab'
$Storage = 'stnmhfsidentitylab001' # Must be globally unique; rename if taken
$EventNamespace = 'evhns-nmhfs-identity-lab'
$EventHub = 'entra-identity-events'
```

### Common baseline checklist
- [ ] Screenshot current Identity Secure Score and recommendations.
- [ ] Capture current diagnostic settings and retention.
- [ ] Record expected event categories and test identities.
- [ ] Obtain approval for log collection and access to sensitive records.
- [ ] Create an evidence folder outside the public repository.

---

## 🔬 Lab 01: Investigate Entra Activity Logs

**Skill:** Review and analyze sign-in, audit, and provisioning logs in the Microsoft Entra admin center.

**Business problem:** The SOC receives a vague report of a suspicious sign-in and unexplained access change but lacks a common investigation sequence.

**Objective:** Reconstruct a controlled timeline using three independent log views.

### Phase A: Generate controlled evidence
1. Open `https://entra.microsoft.com` with a test-tenant administrator.
2. Navigate to **Identity > Users > All users**; create or locate the two lab users. Record their object IDs in a private evidence journal.
3. Navigate to **Identity > Groups > All groups**; create the security group `NMHFS-LAB-IdentityMonitor` if absent.
4. Sign out of the portal. In a private browser window, sign in successfully as `nmhfs.lab.user1` to a permitted test application. Record the UTC timestamp.
5. For a **safe negative test**, use a deliberately incorrect password **once** for your own lab account, then sign in correctly. Do not repeat failures or trigger account lockouts intentionally.
6. Return as administrator; add `nmhfs.lab.user1` to the lab group using **Groups > [group] > Members > Add members**. Record the change time and actor.
7. If a lab enterprise app has provisioning configured, open **Identity > Applications > Enterprise applications > [app] > Provisioning** and run a supported test/on-demand provisioning action for a disposable account. If no app is configured, document provisioning as **not tested**; do not fabricate records.

### Phase B: Investigate sign-in logs
1. In Entra admin center open **Entra ID > Monitoring & health > Sign-in logs** (navigation labels may vary).
2. Choose the **Interactive user sign-ins** view. Set a narrow UTC time window covering the test.
3. Filter by test username; inspect **Status**, **Application**, **Client app**, **IP address**, **Device info**, **Authentication details**, and **Conditional Access** tabs as available.
4. Open the failed sign-in and record error code, correlation ID and failure reason; compare with the successful event.
5. Check noninteractive, service principal, and managed identity sign-in views separately if relevant and licensed; do not assume every event is in the interactive view.
6. Export permitted evidence with timestamps and redact user identifiers before public sharing.

### Phase C: Investigate audit logs
1. Navigate to **Entra ID > Monitoring & health > Audit logs**.
2. Filter **Activity** for group membership addition, narrow by UTC time and target group.
3. Open the result; record **Initiated by**, **Target(s)**, **Activity**, **Result**, and modified properties where present.
4. Confirm the recorded actor matches the authorized lab administrator.
5. If no record appears, expand the time range and remove overly restrictive filters; verify correct tenant and permissions.

### Phase D: Investigate provisioning logs
1. Navigate to **Entra ID > Monitoring & health > Provisioning logs** or the target app's **Provisioning logs** page.
2. Filter by application, identity, status and time range.
3. Inspect source and target objects, provisioning action, job identifier, error and troubleshooting information.
4. Distinguish **skipped**, **successful**, and **failed** operations. Document whether the target account actually changed.
5. If provisioning is not configured, attach a screenshot showing the absence of a configured job and mark this validation **blocked by prerequisite**.

### Validation and acceptance
- [ ] Successful and failed controlled sign-ins are distinguishable.
- [ ] Audit event identifies the group-change actor and target.
- [ ] Provisioning result is verified against a target system or explicitly marked unavailable.
- [ ] Timeline uses UTC and includes correlation IDs when present.

**Troubleshooting:** Confirm role visibility, log retention window, tenant selection, event ingestion latency, correct log subtype, and filter criteria. An empty view is not proof of benign activity.

**Rollback:** Remove the test group membership and record its removal audit event. Keep lab accounts for subsequent exercises.

**Evidence:** `E01-signin-success.png`, `E02-signin-failure.png`, `E03-group-audit.png`, `E04-provisioning-status.png`.

---

## 🔬 Lab 02: Export Identity Logs to Three Destinations

**Skill:** Configure diagnostic settings to Log Analytics, Azure Storage and Event Hubs.

**Business problem:** Portal-only investigation cannot meet the organization's centralized analysis, streaming and archive requirements.

**Objective:** Establish and test all three export paths, with explicit retention and permissions.

### Phase A: Create Azure destinations
1. Open `https://portal.azure.com` and select the authorized subscription.
2. Open **Resource groups > Create**; enter `rg-nmhfs-identity-monitor-lab`, select approved region, **Review + create > Create**.
3. Search **Log Analytics workspaces > Create**; select resource group, enter `law-nmhfs-identity-lab`, choose region, **Review + create > Create**.
4. Open the workspace; record its **Resource ID**, region, and configured retention. Confirm the investigator has workspace query permissions.
5. Search **Storage accounts > Create**; choose resource group, globally unique storage name, approved region, appropriate redundancy and secure defaults. Disable public blob access unless explicitly needed. Create it.
6. Open the storage account and review **Networking**, **Access control (IAM)**, **Data protection**, lifecycle management and encryption settings. Configure approved retention/lifecycle rules; do not use unrestricted public access.
7. Search **Event Hubs > Create** (namespace); enter unique namespace, resource group, region, and a supported tier. Create the namespace.
8. Inside the namespace, open **Event Hubs > + Event Hub**; name it `entra-identity-events` and create it.
9. Review the authorization model for diagnostic delivery. If the portal requires an Event Hubs authorization rule, create a narrowly scoped rule with **Send** permission as documented, and avoid storing its keys in GitHub.

### Phase B: Configure Microsoft Entra diagnostics
1. In `https://entra.microsoft.com`, navigate to **Entra ID > Monitoring & health > Diagnostic settings**.
2. Select **Add diagnostic setting** and name it `diag-nmhfs-entra-law`.
3. Select relevant available categories, including **AuditLogs**, **SignInLogs**, **NonInteractiveUserSignInLogs**, **ServicePrincipalSignInLogs**, **ManagedIdentitySignInLogs**, and **ProvisioningLogs**. Categories may differ by tenant/license; record actual selection.
4. Select **Send to Log Analytics workspace**; choose subscription and `law-nmhfs-identity-lab`; save.
5. Create another diagnostic setting named `diag-nmhfs-entra-archive`; choose approved categories, select **Archive to a storage account**, choose the lab storage account, and save.
6. Create a third setting named `diag-nmhfs-entra-stream`; choose categories, select **Stream to an event hub**, choose namespace, hub and authorized policy if prompted, and save.
7. If the interface permits multiple destinations per setting, separate settings are still useful here to document ownership and rollback independently. Verify any per-resource limits in the portal.
8. Capture each diagnostic setting's name, selected categories, destination resource ID, owner and creation time.

### Phase C: Validate end-to-end delivery
1. Generate another authorized test sign-in and a lab-group membership change; record timestamps.
2. Open **Log Analytics workspace > Logs**; query `SigninLogs | take 10` and `AuditLogs | take 10` after data has arrived.
3. In the Storage account, use **Storage browser > Blob containers** to inspect the service-generated diagnostic containers and sample blobs. Avoid exposing full identity data in screenshots.
4. For Event Hubs, use an approved consumer/monitoring integration to verify receipt of a sample message; **namespace creation alone does not prove delivery**.
5. If one destination has no data, inspect Entra diagnostic category selection, resource permissions, networking, Event Hubs authorization, region restrictions, ingestion delays, and Azure Monitor metrics.
6. Document each destination as **Passed / Failed / Not tested** independently.

### Architecture decision record
| Destination | Intended use | Key design concern |
|---|---|---|
| Log Analytics | Interactive KQL hunting and workbooks | Ingestion cost, query RBAC, retention |
| Azure Storage | Durable archive and evidence retention | Lifecycle, access, encryption, privacy |
| Azure Event Hubs | Near-real-time downstream integration | Consumer availability, throughput, access keys |

**Rollback:** Remove only the three lab diagnostic settings, then remove lab destinations after exporting approved evidence and confirming no other services depend on them.

**Evidence:** `E05-workspace.png`, `E06-storage.png`, `E07-eventhub.png`, `E08-diagnostics.png`, `E09-delivery-validation.png`.

---

## 🔬 Lab 03: Hunt Identity Threats Using KQL

**Skill:** Monitor Microsoft Entra ID using KQL queries in Log Analytics.

**Business problem:** Analysts need repeatable correlation rather than manual inspection of thousands of isolated events.

**Objective:** Build and validate investigations against actual ingested data.

### Phase A: Establish table coverage
1. In Azure portal, open **Log Analytics workspaces > law-nmhfs-identity-lab > Logs**.
2. Set **Time range** to cover lab events. Run each query separately; copy results only after verifying that the relevant table exists.
3. Start with ingestion counts:

```kusto
SigninLogs
| where TimeGenerated > ago(7d)
| summarize Events=count(), FirstSeen=min(TimeGenerated), LastSeen=max(TimeGenerated)
```

4. Check audit coverage:

```kusto
AuditLogs
| where TimeGenerated > ago(7d)
| summarize Events=count() by Category, Result
| order by Events desc
```

5. Check provisioning table availability using the **Tables** explorer. If `AADProvisioningLogs` exists, run:

```kusto
AADProvisioningLogs
| where TimeGenerated > ago(7d)
| summarize Events=count() by ResultType, Action
| order by Events desc
```

> **Important:** Table and column availability depend on enabled diagnostic categories and ingestion. If a query reports an unknown table or column, inspect the workspace schema before adapting it. Never invent missing telemetry.

### Phase B: Identify repeated failed sign-ins
1. Run this query, replacing the time range as needed:

```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != '0'
| summarize Failures=count(), FirstSeen=min(TimeGenerated), LastSeen=max(TimeGenerated)
    by UserPrincipalName, IPAddress, AppDisplayName
| where Failures >= 2
| order by Failures desc
```

2. Interpret **two failures** as a lab demonstration threshold, **not** a production detection standard. Tune thresholds using business baselines and false-positive analysis.
3. Compare failures with the controlled test account. Record any legitimate explanations, such as mistyped credentials.

### Phase C: Find sensitive directory changes
1. Query membership-related audit events:

```kusto
AuditLogs
| where TimeGenerated > ago(7d)
| where ActivityDisplayName has 'member' or ActivityDisplayName has 'role'
| project TimeGenerated, ActivityDisplayName, Result, InitiatedBy, TargetResources, CorrelationId
| order by TimeGenerated desc
```

2. Open a matching record and inspect nested `InitiatedBy` and `TargetResources` values rather than assuming they are plain strings.
3. Correlate the actor's sign-ins by time and identity using separate queries before drawing conclusions.

### Phase D: Analyze sign-in geography and app exposure
```kusto
SigninLogs
| where TimeGenerated > ago(7d)
| summarize SignIns=count(), DistinctIPs=dcount(IPAddress)
    by UserPrincipalName, AppDisplayName, Location
| order by SignIns desc
```

1. Investigate unusual locations using known travel, VPN egress and conditional-access context; geographic variation alone does not establish compromise.
2. Check sign-in **ResultType**, authentication requirement, and Conditional Access outcomes before escalating.

### Phase E: Analyze provisioning failures
```kusto
AADProvisioningLogs
| where TimeGenerated > ago(7d)
| where ResultType !in ('Success', 'Skipped')
| project TimeGenerated, Action, ResultType, ResultDescription, SourceIdentity, TargetIdentity
| order by TimeGenerated desc
```

1. Run only after confirming columns in your workspace; adjust the failure predicate to the actual schema and values.
2. Cross-check failed records in the Entra provisioning portal and the downstream application.
3. Record whether the failure left access active for a leaver; escalate if confirmed.

### Phase F: Operationalize responsibly
1. Save validated queries in the workspace or an approved version-controlled repository with no sensitive output.
2. Add owner, purpose, data source, time window, known limitations, escalation criteria and tuning history to each query.
3. If Microsoft Sentinel is enabled, review analytics-rule prerequisites and create a **disabled or test-scoped** rule before any production activation.
4. Run a positive test against controlled events and a negative test against a time range with no known lab changes.

**Validation:** Query outputs match known controlled timestamps and portal events; schema failures are documented; alerts are not enabled globally without review.

**Troubleshooting:** Empty tables, delayed export, insufficient workspace RBAC, inconsistent UTC windows, missing columns, ingestion transformations, and unconfigured diagnostic categories.

**Rollback:** Remove test alerts/queries only; preserve approved incident evidence.

**Evidence:** `E10-kql-counts.png`, `E11-failed-signins.png`, `E12-directory-changes.png`, `E13-provisioning-kql.png`.

---

## 🔬 Lab 04: Build Identity Workbooks and Reports

**Skill:** Analyze Microsoft Entra ID using workbooks and reporting.

**Business problem:** The identity team reports operational metrics, but executives cannot distinguish logging coverage, actual risk and remediation progress.

**Objective:** Deliver a governed dashboard with defensible data lineage.

### Phase A: Explore Microsoft-provided reporting
1. Open `https://entra.microsoft.com` and navigate to **Entra ID > Monitoring & health > Workbooks**.
2. Review available workbook templates (availability varies by licensing and tenant setup). Select a sign-in or Conditional Access-oriented workbook relevant to the lab.
3. If prompted, select the Log Analytics workspace and appropriate subscription.
4. Apply the test time range and filters; verify whether the workbook is reading the workspace configured in Lab 02.
5. Compare at least one chart total with an equivalent KQL query. Record any difference in filters, time zones, or source tables.

### Phase B: Build a custom Azure Monitor workbook
1. In Azure portal, open **Monitor > Workbooks** or **Log Analytics workspace > Workbooks**.
2. Select **New** (or **+ New**) and switch to **Edit** mode.
3. Add a **Text** item with title `NMHFS Identity Monitoring | Lab` and a warning that data is test-only.
4. Add a **Query** item; select **Logs** and the lab Log Analytics workspace.
5. Paste the following query and run it:

```kusto
SigninLogs
| where TimeGenerated > ago(7d)
| summarize Total=count(), Failed=countif(ResultType != '0') by bin(TimeGenerated, 1d)
| order by TimeGenerated asc
```

6. Choose a supported visualization such as time chart, and label it `Sign-in activity and failures`.
7. Add a second query item for directory changes:

```kusto
AuditLogs
| where TimeGenerated > ago(7d)
| summarize Changes=count() by ActivityDisplayName
| top 10 by Changes desc
```

8. Add a third query for provisioning **only if** `AADProvisioningLogs` is populated. If not, include a text item stating `Provisioning telemetry not validated`.
9. Add a **time-range parameter** if supported and bind the query items to it; verify that changing the parameter updates each chart.
10. Select **Done Editing > Save**; save to the approved subscription/resource group with a descriptive name and appropriate RBAC.

### Phase C: Governance and reporting
1. Test workbook access using a separate read-only analyst identity. If access fails, review workbook resource RBAC **and** underlying workspace data access.
2. Capture a weekly operations snapshot: ingestion coverage, failed sign-ins, directory changes, provisioning failures and unresolved investigations.
3. Record data sources, refresh limitations, owners, access-review cadence and escalation contacts in a workbook description.
4. Export only redacted screenshots for GitHub; store detailed identity evidence in restricted storage.
5. Present a concise executive interpretation: **what happened, confidence level, business impact, decision needed, and remaining blind spots**.

**Validation:** At least two workbook visualizations reconcile to independent KQL results; a read-only analyst can view permitted data; no sensitive identifiers are publicly exposed.

**Troubleshooting:** Wrong workspace, mismatched time ranges, missing workbook permissions, incompatible visualizations, empty data, and delayed ingestion.

**Rollback:** Delete the custom lab workbook after capturing approved evidence; leave any organization-provided templates unchanged.

**Evidence:** `E14-template.png`, `E15-custom-workbook.png`, `E16-rbac-test.png`, `E17-executive-report.png`.

---

## 🔬 Lab 05: Improve Identity Secure Score

**Skill:** Monitor and improve security posture using Identity Secure Score.

**Business problem:** Executives see a score but lack a prioritized, accountable improvement plan and proof that changes were safely implemented.

**Objective:** Capture baseline, select a low-risk improvement, implement with governance, and measure its subsequent status.

### Phase A: Establish baseline
1. Open `https://entra.microsoft.com` with an identity-security reporting role.
2. Navigate to **Identity > Overview > Identity Secure Score** or use the portal search for **Identity Secure Score**.
3. Record the displayed score, assessment date, available recommendations, completed actions and improvement opportunities.
4. Open a recommendation and read its scope, security rationale, prerequisites and affected users before taking action.
5. Create a prioritized backlog with fields: recommendation, current state, impact, effort, licensing, owner, change approval, rollback and evidence.

### Phase B: Choose a safe, scoped improvement
1. Select a recommendation that is **available in your tenant** and can be addressed without risking administrator lockout. Prefer a lab-scoped configuration or documented operational improvement.
2. For a recommendation involving MFA, first verify emergency access exclusions and the tenant's existing authentication policies. **Do not** impose tenant-wide policy changes just to raise the score.
3. Open the relevant Entra settings page linked from the recommendation.
4. Capture current configuration and affected population; obtain approval from fictional governance owner Asha Rao.
5. Apply the selected change to a test group or pilot where supported. If the recommendation is inherently tenant-wide, use a nonproduction tenant and a formal change window.
6. Sign in as a pilot test user and verify the desired secure behavior; test an unaffected user to detect accidental scope expansion.
7. Capture resulting audit events and record the exact policy/configuration changed.

### Phase C: Verify and report
1. Return to **Identity Secure Score** and review the recommendation's implementation status.
2. Allow for score recalculation; Microsoft notes score updates may not be immediate. Record the actual observed score and timestamp rather than predicting improvement.
3. If the score does not change, check whether the recommendation is already satisfied, not applicable, pending refresh or requires additional prerequisites.
4. Present the result as **baseline → control change → test evidence → observed recommendation status → residual risk**.
5. Assign owners and review dates to remaining recommendations. Explain why a high score is **not equivalent** to complete security or compliance.

**Validation:** Approved configuration change is visible, positive and negative tests pass, audit evidence exists, and score/status is reported accurately even if unchanged.

**Troubleshooting:** Missing license, insufficient role, recommendation applicability, update latency, or configuration applied to the wrong scope.

**Rollback:** Restore original pilot configuration if testing fails, verify access restoration, and record the rollback audit trail.

**Evidence:** `E18-score-baseline.png`, `E19-recommendation.png`, `E20-control-change.png`, `E21-score-followup.png`.

---

## 🚨 Enterprise Incident Capstone

**Scenario:** Oliver Reed receives a report that a departing contractor may still access a SaaS app, while Asha Rao notices an unexpected directory group change. Priya Nair reports that Event Hubs shows no downstream consumption.

### Response exercise
1. **Triage:** Record reported identity, UTC time, app, group, and impact; classify all claims as unverified initially.
2. **Identity evidence:** Use Lab 01 to inspect sign-in, audit and provisioning logs. Record correlation IDs and source-system status.
3. **Telemetry health:** Use Lab 02 to check diagnostic categories, Log Analytics ingestion, Storage archive objects and Event Hubs delivery versus consumer activity.
4. **Hunt:** Run Lab 03 queries for failed/successful sign-ins, sensitive group changes and provisioning failures. Correlate only on confirmed identifiers and time windows.
5. **Communicate:** Publish a restricted Lab 04 workbook showing known facts, uncertainties, affected services and control owners.
6. **Contain:** In the authorized test environment, remove inappropriate group membership, disable the test account if justified, and revoke sessions where applicable. Require approval for production actions.
7. **Validate:** Verify access removal at the target SaaS application, not merely the Entra group membership state.
8. **Improve:** Link the root cause to a relevant Identity Secure Score recommendation or a separately tracked governance action; do not force a score linkage if none exists.
9. **Post-incident:** Document event sequence, evidence integrity, detection gap, corrective action, owner and review date.

```mermaid
flowchart TD
    A[Reported anomalous access] --> B{Entra logs available?}
    B -- Yes --> C[Correlate sign-in, audit, provisioning]
    B -- No --> D[Investigate diagnostic pipeline and retention]
    D --> C
    C --> E{Unauthorized access confirmed?}
    E -- Yes --> F[Approved containment and SaaS verification]
    E -- No --> G[Document benign explanation or uncertainty]
    F --> H[Workbook report and corrective action]
    G --> H
    H --> I[Posture backlog and evidence review]
```

### Capstone acceptance criteria
- [ ] Every claim has a named data source and UTC timestamp.
- [ ] Telemetry gaps are explicitly identified, not concealed.
- [ ] Remediation is verified at the actual application or resource.
- [ ] Executive briefing separates observed facts from hypotheses.
- [ ] All lab-created resources have an accountable owner and cleanup plan.

## 📸 Evidence Register and Acceptance Criteria

| Evidence | Expected proof | Status |
|---|---|---|
| E01–E04 | Sign-in, audit and provisioning investigation | ☐ Pending |
| E05–E09 | Workspace, archive, streaming and delivery | ☐ Pending |
| E10–E13 | KQL queries with real records and schema verification | ☐ Pending |
| E14–E17 | Workbook, access control and executive reporting | ☐ Pending |
| E18–E21 | Secure Score baseline, approved change and follow-up | ☐ Pending |
| CAP-01 | Incident timeline, containment and lessons learned | ☐ Pending |

**Evidence handling:** Use filenames above, redact user/IP details where appropriate, preserve original evidence in access-controlled storage, and never present a simulated screenshot as a real deployment result.

## 🎤 Architect and Evangelist Interview Bank

1. **Why export Entra logs?** To enable centralized querying, long-term governance and downstream processing beyond portal-only inspection.
2. **Are sign-in and audit logs interchangeable?** No. Authentication activity and directory changes answer different investigation questions.
3. **What does a provisioning failure mean?** A provisioning operation did not complete as expected; verify the target application's actual state.
4. **How do you prove an export pipeline works?** Generate authorized test events and verify each destination independently.
5. **Why three diagnostic destinations?** Analytics, archive and streaming serve distinct operating requirements.
6. **How do you choose retention?** Balance investigation needs, legal obligations, privacy and cost with approved policy.
7. **What is the first KQL troubleshooting step?** Confirm workspace, time range, table availability and ingestion.
8. **Why not treat two failures as an attack?** A low threshold is a demonstration; production detection requires contextual tuning.
9. **How do you investigate a group change?** Inspect audit actor, target, modified properties and correlated authentication context.
10. **How do you investigate sign-in geography?** Account for VPN egress, travel, device state and sign-in risk signals.
11. **What makes an executive workbook credible?** Traceable sources, reconciled counts, timestamps, uncertainty and ownership.
12. **How is workbook access controlled?** Govern both workbook resource permissions and underlying data-source access.
13. **What is a telemetry blind spot?** An expected activity category or destination without verified event coverage.
14. **Does an Event Hubs namespace prove streaming?** No. Validate diagnostic delivery and consumer receipt separately.
15. **How do you protect sensitive log data?** Least privilege, retention, encryption, redaction and access review.
16. **What does Identity Secure Score measure?** Microsoft's assessment of identity-security recommendations and posture, not a compliance certification.
17. **Why might the score remain unchanged?** Applicability, incomplete prerequisites or refresh timing may affect displayed results.
18. **How do you prioritize recommendations?** Risk reduction, feasibility, dependencies, business impact and owner accountability.
19. **How do you prevent remediation lockout?** Pilot scope, emergency access validation, approval and tested rollback.
20. **What is the Evangelist message?** Visibility becomes security value only when events drive verified decisions and sustainable control improvement.

## 🧹 Cleanup and Cost Control

1. Export approved screenshots and final redacted findings.
2. Remove temporary group memberships, pilot settings and disposable users after checking dependencies.
3. Delete custom workbook and optional test analytics rules.
4. Remove diagnostic settings before deleting destinations to avoid unintentional production disruption.
5. Confirm Event Hubs consumers, storage archive retention obligations and Log Analytics dependencies.
6. Delete the lab resource group **only if every resource is disposable**; verify removal in Azure portal.
7. Review Azure Cost Management and confirm no remaining chargeable lab resources.

### Suggested GitHub repository layout
```text
SC-300-Identity-Monitoring/
├── README.md
├── evidence/
│   └── README.md        # Redacted evidence index only
├── queries/
│   ├── sign-in-failures.kql
│   ├── audit-changes.kql
│   └── provisioning-failures.kql
└── governance/
    ├── architecture-decisions.md
    └── incident-report-template.md
```

## 📚 Official Microsoft References

1. [Microsoft Entra monitoring and health overview](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/overview-monitoring-health)
2. [Microsoft Entra activity logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-activity-logs-azure-monitor)
3. [Sign-in logs in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)
4. [Audit logs in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs)
5. [Provisioning logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-provisioning-logs)
6. [Analyze sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-analyze-sign-in-logs)
7. [Diagnostic settings for Entra monitoring](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-configure-diagnostic-settings)
8. [Integrate Entra logs with Azure Monitor](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-integrate-activity-logs-with-azure-monitor-logs)
9. [Stream Entra logs to Event Hubs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-stream-logs-to-event-hubs)
10. [Log Analytics workspaces](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-workspace-overview)
11. [Create a Log Analytics workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/quick-create-workspace)
12. [Get started with KQL in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/get-started-queries)
13. [Kusto Query Language overview](https://learn.microsoft.com/en-us/kusto/query/)
14. [Azure Monitor Logs reference: SigninLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/signinlogs)
15. [Azure Monitor Logs reference: AuditLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/auditlogs)
16. [Azure Monitor Logs reference: AADProvisioningLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadprovisioninglogs)
17. [Azure Monitor workbooks overview](https://learn.microsoft.com/en-us/azure/azure-monitor/visualize/workbooks-overview)
18. [Create Azure Monitor workbooks](https://learn.microsoft.com/en-us/azure/azure-monitor/visualize/workbooks-create-workbook)
19. [Microsoft Entra workbooks](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-use-workbooks)
20. [Identity Secure Score overview](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-identity-secure-score)
21. [Microsoft Entra recommendations](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/overview-recommendations)
22. [Manage Microsoft Entra recommendations](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-use-recommendations)
23. [Azure Monitor diagnostic settings](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings)
24. [Azure Storage lifecycle management](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)
25. [Azure Event Hubs overview](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about)
26. [Azure Monitor Logs cost calculations](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs)

> **Version and scope note:** This is an advanced practice guide aligned to the **user-specified October 28, 2026 SC-300 skills list**. Portal labels, features, licenses and service documentation can change. Validate each procedure in the current official Microsoft documentation before production deployment.

---

**Authoring purpose:** Microsoft Security Architect • SC-300 • SC-100 • Security Evangelist portfolio  
**Company:** Northstar Meridian Health & Financial Services (entirely fictional)  
**Execution status:** Lab manual only; no tenant changes or test results are claimed.
