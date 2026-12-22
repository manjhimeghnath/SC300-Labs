# 🛡️ Microsoft Identity Management | 60+ Complex Enterprise Issues and L1–L3 Resolution Playbook

**Roles:** Analyst → Engineer → Architect → Security Evangelist  
**Scope:** AD DS, Microsoft Entra ID, hybrid identity, enterprise applications, Defender, Sentinel, Azure, Intune and Purview  
**Scenario:** Northstar Meridian Health & Financial Services (NMHFS), a fictional healthcare/financial-services group with offices in Bengaluru, Paris and London.

> **Usage:** Fictional training and incident-response reference, not a claim that incidents occurred. All actions require appropriate authorization, licensing and change control. L1 performs safe triage, L2 performs scoped remediation, L3 owns root cause and architecture. Security incidents require SOC escalation regardless of technical tier.

## 📑 Contents
- [Operating model](#-operating-model)
- [Enterprise architecture](#-enterprise-architecture)
- [Complex issue and remediation matrix](#-complex-issue-and-remediation-matrix)
- [Automation and runbook execution framework](#-automation-and-runbook-execution-framework)
- [Incident response and escalation template](#-incident-response-and-escalation-template)
- [Architect and Evangelist outcomes](#-architect-and-evangelist-outcomes)
- [Microsoft Learn reference library](#-microsoft-learn-reference-library)

## 🏢 Operating model

| Level | Persona | Responsibilities | Decision boundary |
|---|---|---|---|
| **L1** | Analyst / Service Desk | Intake, validate identity, impact assessment, collect non-invasive evidence, correlate alerts, escalate | No broad security policy or production architecture changes |
| **L2** | Identity / Security Engineer | Technical diagnosis, approved targeted changes, recovery, functional validation | Changes only within approved runbook and role scope |
| **L3** | Identity Architect / Incident Lead | Root-cause analysis, cross-product remediation, resilience design, governance and control improvements | Own high-risk design and major change approvals |
| **Evangelist** | Security Advocate / Educator | Translate technical lessons into business risk, measurable outcomes and repeatable guidance | Never replace technical or incident authority |

**Fictional team:** Asha Rao (Identity Architect), Claire Dubois (IAM Engineer), Oliver Reed (SOC Lead), Priya Nair (Azure Engineer), Daniel Brooks (Compliance Officer), Sofia Laurent (SaaS Owner).

**Common ticket evidence:** UTC timestamp; user/object ID; tenant/domain; application; device; IP/network; correlation/request ID; exact error; affected population; last known good; recent changes; business criticality; incident number; approval; rollback and validation result.

## 🏗️ Enterprise architecture

```mermaid
flowchart LR
    HR[HR lifecycle] --> AD[AD DS and PKI]
    AD --> SYNC[Entra Connect or Cloud Sync]
    SYNC --> ENTRA[Microsoft Entra ID]
    ENTRA --> APP[SaaS and on-prem applications]
    ENTRA --> AZ[Azure workload identities]
    ENTRA --> CA[Conditional Access and PIM]
    AD --> DFI[Defender for Identity]
    APP --> MDCA[Defender for Cloud Apps]
    ENTRA --> LOG[Entra audit and sign-in logs]
    LOG --> SENT[Microsoft Sentinel]
    DFI --> XDR[Defender XDR]
    MDCA --> XDR
    XDR --> SOC[SOC and incident response]
    SENT --> SOC
```

## 🔎 Complex issue and remediation matrix

**Reading guide:** Each row is an independent realistic *hypothetical* problem. The remediation columns are progressive, not automatic execution instructions. For suspected compromise, preserve evidence before changes and follow the incident commander’s containment decision.

### AD DS foundations and hybrid synchronization
---

| ID | Complex real-world issue / problem scenario | Microsoft technology | L1: Analyst triage and escalation | L2: Engineer remediation and validation | L3: Architect root-cause and prevention  Automation opportunity / executable runbook design | Execution mode |
|---|---|---|---|---|---|---|---|
| **IM-001** | Domain controller DNS misconfiguration causes intermittent authentication | AD DS/DNS | Inspect affected sites, DNS server settings, dcdiag and event timestamps; log evidence and impact. | Correct DNS records, site/subnet mapping and replication dependencies under change control; test with affected identity and record rollback. | Redesign resilient DNS/DC topology, monitor resolution and test site failover; document risk, owner and control effectiveness.  **Scheduled DNS/DC health probe** using Azure Automation Hybrid Worker + PowerShell. **Trigger/check:** Collect DNS, dcdiag and site status; open ticket on failed baseline. **Runbook action:** Propose DNS correction only after network-owner approval. | **Read-only** |
| **IM-002** | Kerberos clock skew disrupts domain sign-in | AD DS/Kerberos | Capture time offsets and Kerberos error codes; log evidence and impact. | Restore approved time source hierarchy and verify domain time sync; test with affected identity and record rollback. | Harden authoritative time architecture and alert on drift; document risk, owner and control effectiveness.  **Kerberos time-drift monitor** using Hybrid Worker + Windows event collection. **Trigger/check:** Compare DC/member time offset and log Kerberos failures. **Runbook action:** Request approved time-source correction. | **Read-only** |
| **IM-003** | Replication lag creates inconsistent group authorization | AD DS | Compare group membership across DCs and capture repadmin status; log evidence and impact. | Resolve replication/DNS connectivity and validate convergence; test with affected identity and record rollback. | Redesign site links and monitoring thresholds; document recovery objectives; document risk, owner and control effectiveness.  **AD replication drift detector** using Hybrid Worker + repadmin. **Trigger/check:** Collect replication failures and inconsistent group snapshots. **Runbook action:** Queue replication repair change and rerun health checks. | **Read-only** |
| **IM-004** | AD account lockouts recur across multiple applications | AD DS/Defender for Identity | Identify lockout source and affected devices without mass resets; log evidence and impact. | Trace stale credentials, services and scheduled tasks; update authorized credentials; test with affected identity and record rollback. | Replace password-based dependencies, deploy managed service accounts and lockout analytics; document risk, owner and control effectiveness.  **Account lockout source correlator** using Sentinel + Logic Apps + AD events. **Trigger/check:** Correlate lockout events with workstation and service identities. **Runbook action:** Notify credential owner; rotate only approved affected credential. | **Approval** |
| **IM-005** | Privileged group membership added without approval | AD DS/Defender XDR | Verify change event, actor and ticket; log evidence and impact. | Contain unauthorized membership after approval; investigate affected logons; test with affected identity and record rollback. | Implement tiered administration, privileged access controls and change alerting; document risk, owner and control effectiveness.  **Privileged group change guard** using Defender for Identity + Sentinel. **Trigger/check:** Detect privileged membership change and enrich with change ticket. **Runbook action:** Queue authorized membership reversal after SOC approval. | **Approval** |
| **IM-006** | Legacy service account password expiration breaks a critical app | AD DS | Confirm account status, service dependency and outage scope; log evidence and impact. | Rotate credentials through approved maintenance; restart and validate service; test with affected identity and record rollback. | Migrate suitable services to gMSA, vault remaining secrets and define ownership; document risk, owner and control effectiveness.  **Service credential expiry calendar** using Hybrid Worker + PowerShell. **Trigger/check:** Inventory expiry and dependency owners. **Runbook action:** Create rotation task and validate service after owner-approved change. | **Approval** |
| **IM-007** | Unconstrained delegation exposes privileged credentials | AD DS/Defender for Identity | Inventory affected systems and assess exposure; log evidence and impact. | Replace unsafe delegation where app-compatible; verify functionality; test with affected identity and record rollback. | Define delegation standards and identity attack-path reviews; document risk, owner and control effectiveness.  **Delegation exposure inventory** using Hybrid Worker + AD PowerShell. **Trigger/check:** List delegation settings and service dependencies. **Runbook action:** Open hardening change for app-owner sign-off. | **Read-only** |
| **IM-008** | AD CS certificate template permits unintended enrollment | AD CS/Defender for Identity | Review template permissions and suspicious issuance events; log evidence and impact. | Restrict enrollment and investigate issued certificates with PKI owner; test with affected identity and record rollback. | Redesign certificate governance, audit templates and monitor risky changes; document risk, owner and control effectiveness.  **Certificate template drift review** using AD CS event collection + Sentinel. **Trigger/check:** Compare template ACLs and issuance against approved baseline. **Runbook action:** Escalate suspected issuance and require PKI-owner containment. | **Approval** |
| **IM-009** | Stale computer accounts increase attack surface | AD DS/Defender for Identity | Identify inactive devices and verify ownership; log evidence and impact. | Quarantine then disable confirmed obsolete objects; test with affected identity and record rollback. | Automate lifecycle reviews and device retirement controls; document risk, owner and control effectiveness.  **Inactive device account review** using Hybrid Worker + AD PowerShell. **Trigger/check:** Flag inactive computer objects and resolve owners. **Runbook action:** Disable only approved quarantine list after grace period. | **Approval** |
| **IM-010** | Entra Connect Sync stops exporting user changes | Entra Connect Sync | Check sync health, connector status and latest errors; log evidence and impact. | Repair supported connector/configuration issue; validate test export; test with affected identity and record rollback. | Introduce health alerts, staging-server recovery and runbooks; document risk, owner and control effectiveness.  **Connect Sync health watchdog** using Azure Monitor + Hybrid Worker. **Trigger/check:** Collect scheduler, connector and export error states. **Runbook action:** Trigger supported diagnostic; restart only with operator approval. | **Approval** |
| **IM-011** | Duplicate proxyAddresses blocks hybrid user provisioning | AD DS/Entra Connect | Identify duplicate attribute values and affected objects; log evidence and impact. | Resolve authoritative source values and rerun supported sync; test with affected identity and record rollback. | Enforce attribute uniqueness at HR onboarding; document risk, owner and control effectiveness.  **Duplicate attribute preflight** using Hybrid Worker + PowerShell. **Trigger/check:** Check proxyAddresses and UPN uniqueness before HR import. **Runbook action:** Create remediation task for authoritative attribute owner. | **Read-only** |
| **IM-012** | Incorrect OU filtering silently excludes new employees | Entra Connect Sync | Compare source OU and synchronization scope; log evidence and impact. | Correct approved OU filter and validate object lifecycle; test with affected identity and record rollback. | Govern scope changes with impact tests and drift detection; document risk, owner and control effectiveness.  **OU scope change detector** using Hybrid Worker + configuration diff. **Trigger/check:** Compare OU filtering with approved scope manifest. **Runbook action:** Require change ticket before correcting filtering. | **Read-only** |
| **IM-013** | Password hash synchronization fails for one business unit | Entra Connect Sync | Confirm affected scope, last sync and error evidence; log evidence and impact. | Use supported PHS diagnostics and repair connector permissions or configuration; test with affected identity and record rollback. | Implement PHS monitoring and tested authentication continuity; document risk, owner and control effectiveness.  **Password sync failure classifier** using Connect Health + Hybrid Worker. **Trigger/check:** Separate single-user versus broad PHS failures. **Runbook action:** Run supported diagnostics and propose connector repair. | **Approval** |
| **IM-014** | Cloud Sync agent failure interrupts regional provisioning | Entra Cloud Sync | Review agent health, provisioning logs and connectivity; log evidence and impact. | Restore agent service/network and validate scoped users; test with affected identity and record rollback. | Deploy resilient agents and monitor regional coverage; document risk, owner and control effectiveness.  **Cloud Sync agent availability check** using Azure Monitor + Logic Apps. **Trigger/check:** Poll agent and provisioning health; notify regional team. **Runbook action:** Schedule authorized agent recovery and postcheck. | **Approval** |
| **IM-015** | Password writeback fails after SSPR completion | Entra ID/AD DS | Verify user-facing result and writeback error; log evidence and impact. | Validate agent permissions, connectivity and policy compatibility; test with affected identity and record rollback. | Design password recovery observability and end-to-end tests; document risk, owner and control effectiveness.  **SSPR writeback verification** using Entra audit logs + Logic Apps. **Trigger/check:** Correlate SSPR completion with writeback result. **Runbook action:** Open scoped connector permission repair task. | **Read-only** |
| **IM-016** | Federated sign-in outage during AD FS migration | AD FS/Entra ID | Identify affected domains and authentication route; log evidence and impact. | Execute approved rollback or staged managed-authentication recovery; test with affected identity and record rollback. | Adopt phased federation migration with break-glass and tested cutover; document risk, owner and control effectiveness.  **Federation cutover readiness gate** using Azure Automation + sign-in logs. **Trigger/check:** Test pilot authentication paths and rollback prerequisites. **Runbook action:** Permit cutover or rollback only after CAB authorization. | **Approval** |

### Entra authentication, devices and privileged access

| ID | Complex real-world issue / problem scenario | Microsoft technology | L1: Analyst triage and escalation | L2: Engineer remediation and validation | L3: Architect root-cause and prevention  Automation opportunity / executable runbook design | Execution mode |
|---|---|---|---|---|---|---|---|
| **IM-017** | Conditional Access policy locks out administrators | Entra Conditional Access | Identify affected policy in sign-in logs; invoke authorized emergency process; log evidence and impact. | Disable or correct offending policy using emergency access and retest; test with affected identity and record rollback. | Implement report-only pilots, exclusions, peer review and policy-as-code; document risk, owner and control effectiveness.  **Conditional Access lockout safety gate** using Sentinel + Entra sign-in logs. **Trigger/check:** Detect admin sign-in failures after policy changes. **Runbook action:** Page emergency operator; require manual recovery. | **Manual-only** |
| **IM-018** | MFA fatigue prompts lead to account compromise concern | Entra ID Protection/Defender XDR | Preserve sign-in evidence and verify user report; log evidence and impact. | Revoke sessions, reset credentials or block account when compromise confirmed; test with affected identity and record rollback. | Roll out phishing-resistant methods and risk-based access controls; document risk, owner and control effectiveness.  **MFA abuse response triage** using Defender XDR + Sentinel playbook. **Trigger/check:** Enrich repeated MFA prompts with device and sign-in risk. **Runbook action:** Offer session revocation and account disable behind SOC approval. | **Approval** |
| **IM-019** | FIDO2 passkey registration fails for managed devices | Entra authentication | Capture method policy, browser/device and registration error; log evidence and impact. | Correct method targeting and supported device prerequisites; test with affected identity and record rollback. | Standardize passkey onboarding, recovery and hardware lifecycle; document risk, owner and control effectiveness.  **Passkey registration support triage** using Graph PowerShell + ticket workflow. **Trigger/check:** Compare method policy, device state and error codes. **Runbook action:** Notify engineer with supported enrollment fix. | **Read-only** |
| **IM-020** | Temporary Access Pass used outside approved onboarding | Entra authentication | Review TAP issuance and user audit history; log evidence and impact. | Revoke inappropriate TAP and investigate administrator action; test with affected identity and record rollback. | Restrict issuance roles and introduce monitored approvals; document risk, owner and control effectiveness.  **TAP issuance monitor** using Entra audit logs + Sentinel. **Trigger/check:** Alert on issuance outside approved onboarding tickets. **Runbook action:** Revoke suspicious TAP after identity-team approval. | **Approval** |
| **IM-021** | Certificate-based authentication fails after CA rollover | Entra CBA/PKI | Validate certificate chain, issuer and sign-in error; log evidence and impact. | Repair trusted CA configuration and user binding under PKI controls; test with affected identity and record rollback. | Automate rollover rehearsals and certificate expiry monitoring; document risk, owner and control effectiveness.  **CBA trust expiry watch** using Azure Monitor + certificate inventory. **Trigger/check:** Track issuer trust and expiry against approved PKI baseline. **Runbook action:** Create rollover change with dual-control approval. | **Approval** |
| **IM-022** | High user risk remains unresolved after password reset | Entra ID Protection | Inspect risk detections and remediation status; log evidence and impact. | Validate remediation and use supported risk dismissal only with evidence; test with affected identity and record rollback. | Implement risk workflow with SOC ownership and audit trail; document risk, owner and control effectiveness.  **User-risk remediation queue** using Entra ID Protection + Logic Apps. **Trigger/check:** Enrich risky user with sign-ins and open incidents. **Runbook action:** Request risk review and approved session revocation. | **Approval** |
| **IM-023** | Impossible-travel alert caused by corporate VPN | Entra ID Protection | Correlate VPN egress and device activity; log evidence and impact. | Classify benign event only after evidence review; test with affected identity and record rollback. | Tune named locations and enrich detections without broad bypasses; document risk, owner and control effectiveness.  **VPN location false-positive analyzer** using Sentinel KQL + VPN logs. **Trigger/check:** Correlate sign-in IP with corporate egress inventory. **Runbook action:** Recommend named-location adjustment after risk review. | **Read-only** |
| **IM-024** | Compliant device unexpectedly denied access | Entra CA/Intune | Check CA result, compliance status and device identity; log evidence and impact. | Repair device enrollment/compliance reporting or policy scope; test with affected identity and record rollback. | Design tested device trust and exception governance; document risk, owner and control effectiveness.  **Device compliance mismatch reconciler** using Intune + Graph PowerShell. **Trigger/check:** Compare compliance, device registration and CA outcome. **Runbook action:** Create scoped device repair task; never bypass CA automatically. | **Approval** |
| **IM-025** | Hybrid joined devices remain pending registration | Entra device identity | Inspect device registration status and dsregcmd diagnostics; log evidence and impact. | Repair SCP, connectivity and registration prerequisites; test with affected identity and record rollback. | Standardize hybrid join architecture and automated validation; document risk, owner and control effectiveness.  **Hybrid join diagnostic collector** using Hybrid Worker + dsregcmd. **Trigger/check:** Collect registration state and device event errors. **Runbook action:** Generate technician repair checklist. | **Read-only** |
| **IM-026** | Windows Hello for Business cloud trust sign-in fails | Windows Hello/Entra Kerberos | Record device state and sign-in error; log evidence and impact. | Verify cloud trust prerequisites and approved policies; test with affected identity and record rollback. | Design phased WHfB rollout with fallback and recovery; document risk, owner and control effectiveness.  **WHfB cloud-trust prerequisite check** using Intune reporting + Hybrid Worker. **Trigger/check:** Inspect WHfB policy and Kerberos prerequisite health. **Runbook action:** Route approved client or trust correction. | **Read-only** |
| **IM-027** | Privileged role stays permanently assigned after project end | Entra PIM | Inventory assignment and owner approval; log evidence and impact. | Remove unjustified standing privilege with change approval; test with affected identity and record rollback. | Move eligible roles to PIM and periodic access reviews; document risk, owner and control effectiveness.  **Standing privilege review bot** using Graph PowerShell + PIM reports. **Trigger/check:** Compare active assignments against project expiry and owners. **Runbook action:** Request removal through privileged approval. | **Approval** |
| **IM-028** | PIM activation approval routed to departed manager | Entra PIM | Check request status, approver configuration and ownership; log evidence and impact. | Update approved approver list and reprocess request; test with affected identity and record rollback. | Automate owner lifecycle and delegated approval resilience; document risk, owner and control effectiveness.  **PIM approver lifecycle reconciler** using Graph PowerShell + HR roster. **Trigger/check:** Identify inactive approvers and stalled requests. **Runbook action:** Propose replacement approver for governance approval. | **Approval** |
| **IM-029** | Emergency access accounts fail during tenant incident | Entra ID | Validate monitored emergency sign-in readiness without disrupting production; log evidence and impact. | Correct credential, authentication or exclusion defects in controlled test; test with affected identity and record rollback. | Maintain independent emergency accounts, monitoring and rehearsals; document risk, owner and control effectiveness.  **Emergency access readiness audit** using Sentinel + Graph reporting. **Trigger/check:** Check monitoring, ownership and last controlled rehearsal. **Runbook action:** Escalate defects to emergency-access custodians. | **Manual-only** |
| **IM-030** | Cross-tenant access trust accepts unexpected MFA claims | Entra External ID | Inspect inbound trust settings and sign-in claims; log evidence and impact. | Restrict partner trust and validate authentication assurance; test with affected identity and record rollback. | Adopt partner assurance tiers and scheduled trust reviews; document risk, owner and control effectiveness.  **Partner MFA trust attestation** using Graph PowerShell + cross-tenant settings. **Trigger/check:** Diff trust settings against approved partner contract. **Runbook action:** Propose tightened trust with joint partner validation. | **Approval** |
| **IM-031** | Guest retains sensitive access after contract expiration | Entra B2B/ID Governance | Confirm sponsor, assignment and last activity; log evidence and impact. | Remove unauthorized access and terminate entitlement after approval; test with affected identity and record rollback. | Implement access-package expiry, reviews and sponsor attestation; document risk, owner and control effectiveness.  **Guest expiration reconciler** using Entitlement Management + Logic Apps. **Trigger/check:** Detect expired contracts and active guest entitlements. **Runbook action:** Queue sponsor approval then revoke confirmed stale access. | **Approval** |
| **IM-032** | External identity synchronization creates wrong tenant scope | Cross-tenant sync | Review sync configuration, target filters and user mappings; log evidence and impact. | Correct scope and remediate unintended test objects; test with affected identity and record rollback. | Implement tenant boundary design, change testing and monitoring; document risk, owner and control effectiveness.  **Cross-tenant sync scope guard** using Graph reporting + provisioning logs. **Trigger/check:** Compare synced users against partner allowlist. **Runbook action:** Pause or repair sync only after tenant-owner approval. | **Approval** |

### Enterprise apps, workload identities and SaaS

| ID | Complex real-world issue / problem scenario | Microsoft technology | L1: Analyst triage and escalation | L2: Engineer remediation and validation | L3: Architect root-cause and prevention  Automation opportunity / executable runbook design | Execution mode |
|---|---|---|---|---|---|---|---|
| **IM-033** | SAML SSO fails after signing certificate expiry | Entra enterprise apps | Capture SAML error and certificate dates; log evidence and impact. | Coordinate certificate rollover with SaaS owner and retest; test with affected identity and record rollback. | Automate certificate lifecycle inventory and expiry alerts; document risk, owner and control effectiveness.  **SAML certificate rollover monitor** using Entra app inventory + Logic Apps. **Trigger/check:** Notify app owner before signing certificate expiration. **Runbook action:** Create dual-party rollover task and test SSO. | **Approval** |
| **IM-034** | SAML NameID mismatch creates duplicate SaaS identities | Entra enterprise apps | Compare expected identifier and SAML claims; log evidence and impact. | Correct claims mapping with vendor and reconcile accounts; test with affected identity and record rollback. | Standardize immutable identifiers and onboarding contracts; document risk, owner and control effectiveness.  **SAML NameID contract validator** using App SSO test + approved claims checks. **Trigger/check:** Compare expected and emitted identifier format. **Runbook action:** Submit claims mapping fix to app owner. | **Approval** |
| **IM-035** | OAuth consent grants excessive Graph permissions | Entra app governance/Defender for Cloud Apps | Review consent grants, publisher and app activity; log evidence and impact. | Revoke unauthorized grants and investigate affected data access; test with affected identity and record rollback. | Enforce consent workflow, permission review and app governance; document risk, owner and control effectiveness.  **OAuth grant risk triage** using Defender for Cloud Apps + Sentinel. **Trigger/check:** Score new grants by scope, publisher and owner. **Runbook action:** Queue consent revocation for security approval. | **Approval** |
| **IM-036** | Service principal secret expires and breaks automation | Entra workload identities | Identify failing app and credential expiration; log evidence and impact. | Rotate credential safely and validate automation; test with affected identity and record rollback. | Prefer managed identity or federated credentials and expiry governance; document risk, owner and control effectiveness.  **App credential expiration tracker** using Graph PowerShell + Azure Automation. **Trigger/check:** Inventory credential expiry and accountable app owner. **Runbook action:** Request approved rotation or workload identity migration. | **Approval** |
| **IM-037** | Managed identity lacks access to Azure Key Vault | Azure RBAC/Key Vault | Confirm identity principal and authorization error; log evidence and impact. | Grant narrowly scoped approved role or policy and retest; test with affected identity and record rollback. | Implement workload access matrix and IaC controls; document risk, owner and control effectiveness.  **Managed identity access validator** using Azure RBAC + Key Vault diagnostics. **Trigger/check:** Correlate denied access with principal and scope. **Runbook action:** Suggest minimum role assignment for owner approval. | **Approval** |
| **IM-038** | Workload identity assigned subscription Owner unexpectedly | Azure RBAC/PIM | Inspect assignment scope and audit history; log evidence and impact. | Remove unauthorized grant after incident approval; test with affected identity and record rollback. | Adopt least-privilege role design, PIM and policy checks; document risk, owner and control effectiveness.  **Workload Owner-role drift alert** using Azure Activity Log + Sentinel. **Trigger/check:** Detect unexpected privileged RBAC grants. **Runbook action:** Escalate removal through incident commander. | **Approval** |
| **IM-039** | SCIM provisioning leaves terminated users active in SaaS | Entra provisioning | Review provisioning logs, scoping and target account; log evidence and impact. | Repair connector credentials/mappings and verify actual deactivation; test with affected identity and record rollback. | Implement leaver reconciliation and failure alerting; document risk, owner and control effectiveness.  **SCIM leaver reconciliation** using Entra provisioning logs + SaaS API. **Trigger/check:** Compare terminated identities with target account state. **Runbook action:** Queue deactivation after authoritative HR verification. | **Approval** |
| **IM-040** | SaaS provisioning skips users despite group assignment | Entra provisioning | Inspect scope filters, mappings and skip reason; log evidence and impact. | Correct supported mapping/scope and test on-demand provisioning; test with affected identity and record rollback. | Govern app onboarding templates and drift monitoring; document risk, owner and control effectiveness.  **Provisioning skip reason report** using Entra provisioning logs + Logic Apps. **Trigger/check:** Classify skipped users by scope and mapping. **Runbook action:** Create owner-approved mapping correction task. | **Approval** |
| **IM-041** | Application Proxy connector outage blocks internal portal | Entra Application Proxy | Check connector group health and app availability; log evidence and impact. | Restore connector/network path and verify authentication; test with affected identity and record rollback. | Deploy connector redundancy and documented service continuity; document risk, owner and control effectiveness.  **Application Proxy connector watchdog** using Azure Monitor + connector telemetry. **Trigger/check:** Alert on connector availability and backend reachability. **Runbook action:** Fail over via supported connector design; repair with approval. | **Approval** |
| **IM-042** | App roles missing from tokens despite group membership | Entra app registrations | Inspect app-role assignments and token claims; log evidence and impact. | Correct role definitions, assignment and token audience; test with affected identity and record rollback. | Standardize authorization contracts and automated token tests; document risk, owner and control effectiveness.  **App-role token contract test** using Graph PowerShell + application test. **Trigger/check:** Check role assignment and expected claims for test user. **Runbook action:** Propose corrected assignment or app-role definition. | **Approval** |
| **IM-043** | Admin consent request stuck without approver | Entra consent workflow | Check request, approvers and business justification; log evidence and impact. | Route to authorized reviewer and approve/deny least privilege; test with affected identity and record rollback. | Set approval SLA and risky-permission governance; document risk, owner and control effectiveness.  **Consent approval SLA tracker** using Graph PowerShell + Logic Apps. **Trigger/check:** Track pending consent requests and approver age. **Runbook action:** Remind authorized reviewers; never auto-consent. | **Read-only** |
| **IM-044** | Defender for Cloud Apps discovers unapproved file-sharing SaaS | Defender for Cloud Apps | Review discovery risk and actual usage; log evidence and impact. | Notify owner and apply sanctioned/unsanctioned decision per policy; test with affected identity and record rollback. | Implement SaaS governance, DLP and managed alternatives; document risk, owner and control effectiveness.  **Shadow IT risk triage** using Defender for Cloud Apps + Logic Apps. **Trigger/check:** Enrich discovered apps with risk and business owner. **Runbook action:** Queue sanction decision and policy update. | **Approval** |
| **IM-045** | Unmanaged device downloads sensitive SharePoint data | Conditional Access/Defender for Cloud Apps | Review sign-in, device state and download activity; log evidence and impact. | Apply approved app-enforced or session restrictions; test with affected identity and record rollback. | Design adaptive access with DLP and data classification; document risk, owner and control effectiveness.  **Unmanaged download policy validation** using Defender for Cloud Apps + CA logs. **Trigger/check:** Detect download activity from unmanaged devices. **Runbook action:** Submit session restriction policy for pilot approval. | **Approval** |
| **IM-046** | OAuth app continues data access after employee leaves | Entra app governance | Inspect app consent and token activity; log evidence and impact. | Revoke app grants and disable suspicious service principal if warranted; test with affected identity and record rollback. | Implement periodic app access review and workload identity lifecycle; document risk, owner and control effectiveness.  **Orphaned OAuth grant sweep** using Graph PowerShell + app governance. **Trigger/check:** Match active grants to departed users and ownership. **Runbook action:** Queue targeted revocation after data-impact assessment. | **Approval** |

### Detection, incident response, governance and resilience

| ID | Complex real-world issue / problem scenario | Microsoft technology | L1: Analyst triage and escalation | L2: Engineer remediation and validation | L3: Architect root-cause and prevention  Automation opportunity / executable runbook design | Execution mode |
|---|---|---|---|---|---|---|---|
| **IM-047** | Defender for Identity reports suspected credential theft | Defender for Identity/XDR | Triage alert evidence, users and endpoints; log evidence and impact. | Contain confirmed compromised identity/device and preserve evidence; test with affected identity and record rollback. | Reduce exposed credentials, deploy identity tiering and hunt recurring patterns; document risk, owner and control effectiveness.  **Identity alert enrichment playbook** using Defender XDR + Sentinel. **Trigger/check:** Attach affected identity, device and related incidents. **Runbook action:** Propose containment; analyst approves before execution. | **Approval** |
| **IM-048** | Sentinel analytics rule produces excessive false positives | Microsoft Sentinel | Sample alerts and document benign patterns; log evidence and impact. | Tune rule logic, entities and thresholds with detection owner; test with affected identity and record rollback. | Implement detection engineering QA and measured precision reviews; document risk, owner and control effectiveness.  **Detection false-positive review** using Sentinel KQL + automation rules. **Trigger/check:** Sample alert labels and false-positive patterns. **Runbook action:** Generate candidate rule change for detection engineer. | **Approval** |
| **IM-049** | Entra logs missing from Log Analytics during investigation | Entra/Azure Monitor | Check diagnostic settings, workspace and ingestion window; log evidence and impact. | Restore approved log categories and pipeline permissions; test with affected identity and record rollback. | Monitor ingestion health, retention and failover evidence path; document risk, owner and control effectiveness.  **Entra ingestion gap detector** using Azure Monitor + Sentinel. **Trigger/check:** Compare expected event volume with ingestion freshness. **Runbook action:** Open pipeline incident; repair diagnostic setting by approval. | **Approval** |
| **IM-050** | Event Hubs consumer stops processing identity telemetry | Azure Event Hubs/Sentinel | Compare event ingress and consumer checkpoints; log evidence and impact. | Repair consumer authorization/capacity and replay where supported; test with affected identity and record rollback. | Engineer buffering, dead-letter handling and pipeline SLAs; document risk, owner and control effectiveness.  **Event Hub backlog watchdog** using Azure Monitor + Event Hubs metrics. **Trigger/check:** Alert on ingress/consumer lag and failures. **Runbook action:** Request consumer restart or scale under change control. | **Approval** |
| **IM-051** | SOC playbook disables legitimate user by mistake | Sentinel/Logic Apps | Identify automation run and business impact; log evidence and impact. | Restore access with approval; suspend faulty automation; test with affected identity and record rollback. | Add human approval, idempotence and safe test gates; document risk, owner and control effectiveness.  **SOAR safety interlock** using Logic Apps + ticket approval. **Trigger/check:** Record proposed account disable and affected criticality. **Runbook action:** Require two-person approval; test postcondition and rollback. | **Manual-only** |
| **IM-052** | Access review removes critical service owner unexpectedly | Entra ID Governance | Inspect review decision, scope and resource dependency; log evidence and impact. | Restore approved access and correct reviewer decision workflow; test with affected identity and record rollback. | Design critical-role exceptions with compensating controls; document risk, owner and control effectiveness.  **Access review safety validator** using Entra governance + Graph PowerShell. **Trigger/check:** Flag decisions affecting critical app owners. **Runbook action:** Hold destructive actions for resource-owner review. | **Approval** |
| **IM-053** | Identity Secure Score rises while privileged exposure remains | Entra Secure Score/Defender for Identity | Compare recommendations with actual privileged attack paths; log evidence and impact. | Prioritize confirmed high-risk misconfigurations; test with affected identity and record rollback. | Use risk-based posture governance beyond score optimization; document risk, owner and control effectiveness.  **Posture score reality check** using Secure Score + Defender posture data. **Trigger/check:** Correlate score movement with unresolved privilege exposures. **Runbook action:** Create prioritized remediation backlog, not auto-change. | **Read-only** |
| **IM-054** | Ransomware incident involves AD DS and cloud identities | AD DS/Defender XDR/Sentinel | Activate incident command, preserve logs and isolate scope; log evidence and impact. | Coordinate approved identity containment and recovery validation; test with affected identity and record rollback. | Design hybrid identity recovery, immutable backups and tabletop exercises; document risk, owner and control effectiveness.  **Hybrid ransomware response orchestrator** using Sentinel + Defender XDR + Hybrid Worker. **Trigger/check:** Gather affected identities and recovery dependencies. **Runbook action:** Execute only incident-commander approved containment steps. | **Manual-only** |
| **IM-055** | Insider exports sensitive records after role elevation | Entra PIM/Purview/Sentinel | Correlate elevation, sign-in and data access evidence; log evidence and impact. | Suspend unauthorized access and engage legal/privacy teams; test with affected identity and record rollback. | Implement separation of duties, DLP and privileged session governance; document risk, owner and control effectiveness.  **Privileged data export correlation** using Purview + PIM + Sentinel. **Trigger/check:** Join role elevation, data access and sign-in timelines. **Runbook action:** Route containment to SOC and privacy/legal approvers. | **Approval** |
| **IM-056** | Multi-region tenant acquisition causes identity collisions | AD DS/Entra ID | Inventory UPN, proxy addresses, trusts and duplicate identities; log evidence and impact. | Resolve mapping conflicts in controlled migration waves; test with affected identity and record rollback. | Define M&A identity separation architecture and rollback plan; document risk, owner and control effectiveness.  **M&A identity collision preflight** using Hybrid Worker + Graph PowerShell. **Trigger/check:** Report duplicate UPN, proxyAddress and mapping risks. **Runbook action:** Generate staged migration tasks, no automatic merges. | **Read-only** |
| **IM-057** | Service account used interactively from unfamiliar endpoint | AD DS/Defender for Identity | Confirm service identity usage and endpoint evidence; log evidence and impact. | Disable unauthorized interactive use after impact assessment; test with affected identity and record rollback. | Use gMSA/workload identities and service logon restrictions; document risk, owner and control effectiveness.  **Service account interactive logon alert** using Defender for Identity + Sentinel. **Trigger/check:** Detect anomalous interactive service identity usage. **Runbook action:** Request scoped block after service-owner impact check. | **Approval** |
| **IM-058** | SOC cannot correlate cloud sign-in with on-prem AD event | Defender XDR/Sentinel/AD DS | Normalize timestamps and immutable identity IDs; log evidence and impact. | Repair connector, parsing or entity mapping; test with affected identity and record rollback. | Design unified identity entity resolution and schema governance; document risk, owner and control effectiveness.  **Hybrid entity mapping health test** using Sentinel + Defender XDR. **Trigger/check:** Compare on-prem SID, Entra object ID and timestamps. **Runbook action:** Open connector/parser fix with evidence. | **Read-only** |
| **IM-059** | Audit retention too short for regulatory investigation | Entra/Azure Monitor/Storage | Record retention gap and affected time window; log evidence and impact. | Preserve currently available evidence and adjust approved export retention; test with affected identity and record rollback. | Create retention policy mapped to legal and privacy requirements; document risk, owner and control effectiveness.  **Audit retention compliance watch** using Azure Monitor + Storage policy. **Trigger/check:** Compare retention settings with approved schedule. **Runbook action:** Queue storage/diagnostic policy change for compliance sign-off. | **Approval** |
| **IM-060** | Break-glass account excluded from alerts | Entra/Sentinel | Review emergency account monitoring and sign-in history; log evidence and impact. | Restore alerting without compromising recovery availability; test with affected identity and record rollback. | Test emergency account controls and out-of-band escalation; document risk, owner and control effectiveness.  **Emergency account alert coverage test** using Sentinel + controlled test sign-in. **Trigger/check:** Verify test alert reaches on-call and escalation path. **Runbook action:** Escalate missing coverage; never auto-disable emergency account. | **Manual-only** |

## 🤖 Automation and Runbook Execution Framework

The automation ideas in all **60 scenario rows** are **proposed implementation designs**, not deployed runbooks or guarantees that a product has a ready-made connector for each step. Confirm API, license, permission, network and product support before implementation.

### Automation levels and approval gates

| Mode | Allowed behavior | Human decision |
|---|---|---|
| **Read-only** | Scheduled collection, enrichment, diagnostics, correlation, reporting and ticket creation | Review results before changes |
| **Approval** | Prepare a scoped remediation action, check prerequisites and request approval | Named owner approves execution; audit decision |
| **Manual-only** | Generate evidence, dependency map, response checklist and recovery plan | Incident commander or emergency-access custodian performs the sensitive action |

**Recommended platform mapping:** Microsoft Sentinel automation rules and Logic Apps playbooks for incidents; Microsoft Graph PowerShell for Entra objects; Azure Automation runbooks for scheduled operations; **extension-based Hybrid Runbook Worker** for on-premises AD DS and network-restricted resources; Defender XDR Action center for supported remediation approvals. Each requires appropriate licensing and permissions.

### Step-by-step: Build and execute a safe, reusable runbook

1. **Select a case:** Choose a row such as `IM-010` (Connect Sync health) and record the trigger, expected result, affected systems, severity and owner.
2. **Define scope:** Specify permitted tenants, forests, resource groups, target objects, service dependencies, maintenance windows and exclusions. Reject wildcard or tenant-wide remediation by default.
3. **Create a deployment identity:** For Azure resources, use a supported managed identity and assign only required RBAC. For Microsoft Graph, grant only necessary application permissions and admin consent. For AD DS, use an approved restricted execution identity and **extension-based** Hybrid Worker when on-premises access is required.
4. **Create the runbook:** In Azure portal, open **Automation Accounts > Create**, choose subscription/resource group/region and create an account. Under **Identity**, enable the required managed identity. Under **Modules**, confirm supported PowerShell/Graph modules are installed.
5. **Prepare the worker:** For cloud-only queries, use the Automation account's supported execution environment. For AD DS or private services, configure a supported extension-based Hybrid Runbook Worker with network connectivity, least privilege and audit logging.
6. **Author a read-only first version:** Under **Automation Account > Runbooks > Create a runbook**, select a supported PowerShell runtime. Build input validation, event collection, error handling and structured output. Avoid any account-disable, permission-change or policy-write command in the first version.
7. **Test safely:** Use **Test pane** against a dedicated lab object. Check empty results, malformed IDs, denied permissions, API throttling, timeout, missing connectivity and duplicate triggers. Record the job ID and sanitized output.
8. **Publish:** Save and publish the tested runbook. Configure a schedule or approved trigger only after reviewing its scope, frequency and costs. Use a named owner and version-controlled change record.
9. **Connect SOC orchestration if relevant:** In Microsoft Sentinel/Defender portal, create a playbook workflow using a supported incident trigger or manual execution. Enrich incident context, add a task and call the approved automation only after its approval gate. Grant the playbook identity required connector permissions.
10. **Introduce gated remediation:** Add a preflight check, explicit approval, target-object allowlist, idempotency check, limited batch size, post-change verification and documented rollback. Require a second approver for privileged or disruptive actions.
11. **Execute:** For manual runs, open the runbook, select **Start**, provide validated parameters and monitor the job. For event-driven runs, inspect the triggering incident, approval result and workflow run history. Do not interpret an accepted job as successful remediation.
12. **Validate:** Recheck the actual AD DS, Entra, SaaS or Azure target state; capture timestamps, affected objects, errors, approver, job ID and business-owner sign-off. If validation fails, stop further batches and invoke rollback/escalation.
13. **Operate:** Review failed jobs, alert on drift, rotate credentials/certificates, reassess permissions, test recovery and revalidate after API or product changes.

### Read-only PowerShell runbook skeleton (lab template)

```powershell
param(
    [Parameter(Mandatory = $true)]
    [ValidatePattern('^IM-[0-9]{3}$')]
    [string]$ScenarioId,
    [Parameter(Mandatory = $true)]
    [string]$TargetObjectId
)

$ErrorActionPreference = 'Stop'
$jobEvidence = [ordered]@{
    Scenario = $ScenarioId
    Target = $TargetObjectId
    TimestampUtc = (Get-Date).ToUniversalTime().ToString('o')
    Mode = 'ReadOnly'
    Result = 'NotExecuted'
}

try {
    if ([string]::IsNullOrWhiteSpace($TargetObjectId)) {
        throw 'TargetObjectId must be supplied.'
    }
    # Add only a verified, least-privileged READ operation for this scenario.
    # Authenticate with the Automation account's approved managed identity.
    # Do not add account changes or secret values to job output.
    $jobEvidence.Result = 'ValidatedInputOnly'
} catch {
    $jobEvidence.Result = 'Failed'
    $jobEvidence.ErrorType = $_.Exception.GetType().Name
    throw
} finally {
    [pscustomobject]$jobEvidence | ConvertTo-Json -Depth 3
}
```

> **Important:** This skeleton validates inputs and emits a record; it does **not** connect to a tenant or perform any diagnosis until you implement a documented, authorized read operation. No changes are executed by this README.

### Runbook acceptance checklist (apply to every IM-001 through IM-060)

- [ ] Documented owner, service account/managed identity and minimum RBAC
- [ ] Defined trigger, target scope, idempotency and duplicate-event behavior
- [ ] Input validation, exception handling, retry/backoff and API throttling strategy
- [ ] Sensitive-data redaction and access-controlled execution logs
- [ ] Dry-run/read-only testing and expected-result assertions
- [ ] Human approval for impactful changes; emergency escalation where applicable
- [ ] Change ticket, postcondition verification and rollback
- [ ] Monitoring of job failures, drift, cost and security alerts
- [ ] Reviewed dependencies and business continuity impacts

### Suggested automation repository layout

```text
identity-automation/
├── README.md
├── runbooks/
│   ├── read-only/
│   └── approval-gated/
├── sentinel-playbooks/
├── kql-detections/
├── tests/
├── governance/
│   ├── approvals.md
│   └── rollback-matrix.md
└── evidence/README.md
```

### Official Microsoft automation references

- [Run Microsoft Sentinel playbooks](https://learn.microsoft.com/en-us/azure/sentinel/automation/run-playbooks)
- [Authenticate Sentinel playbooks](https://learn.microsoft.com/en-us/azure/sentinel/automation/authenticate-playbooks-to-sentinel)
- [Create incident tasks using Sentinel playbooks](https://learn.microsoft.com/en-us/azure/sentinel/automation/create-tasks-playbook)
- [Create Azure Automation PowerShell runbook with managed identity](https://learn.microsoft.com/en-us/azure/automation/learn/powershell-runbook-managed-identity)
- [Run runbooks on a Hybrid Runbook Worker](https://learn.microsoft.com/en-us/azure/automation/automation-hrw-run-runbooks)
- [Microsoft Graph PowerShell documentation](https://learn.microsoft.com/en-us/powershell/microsoftgraph/)
- [Automate Entra governance using Azure Automation](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-automation)
- [Defender XDR Action center](https://learn.microsoft.com/en-us/defender-xdr/m365d-autoir-actions)

---

## 🚨 Incident response and escalation template

| Field | Required entry |
|---|---|
| Incident ID / priority | `[Ticket ID] / P1–P4` |
| Identity scope | User, guest, service principal, gMSA, device, group or tenant |
| Evidence | UTC timeline, sign-in/audit/provisioning events, Defender alerts, Sentinel incident links |
| L1 result | Reproduced / confirmed / unknown; affected population and business impact |
| L2 action | Change approval, targeted remediation, test evidence, rollback reference |
| L3 decision | Root cause, architecture correction, prevention and residual risk |
| Exit criteria | Identity access tested; downstream app state verified; SOC and owner sign-off |

```mermaid
flowchart TD
 A[Ticket or security alert] --> B[L1 identify scope and preserve evidence]
 B --> C{Suspected compromise or widespread outage?}
 C -- Yes --> D[SOC incident commander and L3 immediately]
 C -- No --> E[L2 targeted diagnosis and approved change]
 E --> F{Verified recovery?}
 F -- No --> D
 F -- Yes --> G[Record validation and close]
 D --> H[Contain, eradicate and recover with approval]
 H --> I[L3 root cause and prevention]
 I --> G
```

### Severity and escalation examples

- **P1 / critical:** privileged compromise, mass authentication outage, ransomware-linked identity incident, emergency-access failure. Notify SOC/incident commander and L3 immediately.
- **P2 / high:** key application SSO outage, failed leaver deprovisioning, suspicious OAuth grant, major sync failure.
- **P3 / medium:** scoped user/group provisioning issue, individual device join or MFA registration problem.
- **P4 / low:** advisory, documentation, nonurgent posture remediation.

> Severity examples are a proposed NMHFS operating model, not Microsoft-defined universal SLAs.

## 🎤 Architect and Evangelist outcomes

1. **Analyst:** Can you identify the evidence that proves the issue is identity, network, device, application or policy related?
2. **Engineer:** Can you remediate one affected identity safely and prove both success and non-impact?
3. **Architect:** Can you eliminate the class of failure through lifecycle, resilience, least privilege and observability?
4. **Evangelist:** Can you explain the control in plain language, its business impact, residual risk and measurable adoption?

### Practical portfolio exercise

Choose **10 cases** from different categories. For each: build a nonproduction reproduction; collect redacted evidence; write L1 triage, L2 fix and L3 architecture decision; create a Mermaid before/after diagram; add incident response notes and customer-facing executive summary. Never simulate evidence as real.

## 📚 Microsoft Learn reference library

The scenarios are synthesized training examples. The following Microsoft documentation supports the major diagnostic and control families; verify current UI and licensing before production work.

1. [Troubleshoot Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/troubleshoot-conditional-access)
2. [Sign-in log details](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-in-log-activity-details)
3. [Entra sign-in diagnostics](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-use-sign-in-diagnostics)
4. [Entra activity logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-access-activity-logs)
5. [Troubleshoot Entra Connect password hash sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/tshoot-connect-password-hash-synchronization)
6. [Troubleshoot SAML SSO](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/troubleshoot-saml-based-sso)
7. [Debug SAML-based SSO](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/debug-saml-sso-issues)
8. [Troubleshoot app provisioning](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/troubleshoot)
9. [Troubleshoot consent issues](https://learn.microsoft.com/en-us/troubleshoot/entra/entra-id/app-integration/troubleshoot-consent-issues)
10. [Defender for Identity overview](https://learn.microsoft.com/en-us/defender-for-identity/what-is)
11. [Investigate Defender for Identity alerts](https://learn.microsoft.com/en-us/defender-for-identity/investigate-security-alerts)
12. [Defender for Identity alerts](https://learn.microsoft.com/en-us/defender-for-identity/alerts-overview)
13. [Microsoft Sentinel overview](https://learn.microsoft.com/en-us/azure/sentinel/overview)
14. [Microsoft Entra PIM overview](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
15. [Microsoft Entra access reviews](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview)
16. [Microsoft Entra ID Protection](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
17. [Managed identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
18. [Microsoft Defender for Cloud Apps overview](https://learn.microsoft.com/en-us/defender-cloud-apps/what-is-defender-for-cloud-apps)
19. [Microsoft Entra Application Proxy](https://learn.microsoft.com/en-us/entra/identity/app-proxy/overview-what-is-app-proxy)
20. [Azure Monitor diagnostic settings](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings)
21. [Microsoft Entra identity Secure Score](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-identity-secure-score)
22. [Microsoft Defender XDR overview](https://learn.microsoft.com/en-us/defender-xdr/microsoft-365-defender)

---

**Status:** GitHub-ready issue catalog, L1/L2/L3 remediation matrix and 60 automation/runbook designs. All people, company details and incidents are fictional.
