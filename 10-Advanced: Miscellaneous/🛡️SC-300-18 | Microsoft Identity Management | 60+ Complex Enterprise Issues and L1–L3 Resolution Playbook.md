# 🛡️ Microsoft Identity Management | 60+ Complex Enterprise Issues and L1–L3 Resolution Playbook

**Roles:** Analyst → Engineer → Architect → Security Evangelist  
**Scope:** AD DS, Microsoft Entra ID, hybrid identity, enterprise applications, Defender, Sentinel, Azure, Intune and Purview  
**Scenario:** Northstar Meridian Health & Financial Services (NMHFS), a fictional healthcare/financial-services group with offices in Bengaluru, Paris and London.

> **Usage:** Fictional training and incident-response reference, not a claim that incidents occurred. All actions require appropriate authorization, licensing and change control. L1 performs safe triage, L2 performs scoped remediation, L3 owns root cause and architecture. Security incidents require SOC escalation regardless of technical tier.

## 📑 Contents
- [Operating model](#-operating-model)
- [Enterprise architecture](#-enterprise-architecture)
- [Complex issue and remediation matrix](#-complex-issue-and-remediation-matrix)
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

| ID | Complex real-world issue / problem scenario | Microsoft technology | L1: Analyst triage and escalation | L2: Engineer remediation and validation | L3: Architect root-cause and prevention |
|---|---|---|---|---|---|
| **IM-001** | Domain controller DNS misconfiguration causes intermittent authentication | AD DS/DNS | Inspect affected sites, DNS server settings, dcdiag and event timestamps; log evidence and impact. | Correct DNS records, site/subnet mapping and replication dependencies under change control; test with affected identity and record rollback. | Redesign resilient DNS/DC topology, monitor resolution and test site failover; document risk, owner and control effectiveness. |
| **IM-002** | Kerberos clock skew disrupts domain sign-in | AD DS/Kerberos | Capture time offsets and Kerberos error codes; log evidence and impact. | Restore approved time source hierarchy and verify domain time sync; test with affected identity and record rollback. | Harden authoritative time architecture and alert on drift; document risk, owner and control effectiveness. |
| **IM-003** | Replication lag creates inconsistent group authorization | AD DS | Compare group membership across DCs and capture repadmin status; log evidence and impact. | Resolve replication/DNS connectivity and validate convergence; test with affected identity and record rollback. | Redesign site links and monitoring thresholds; document recovery objectives; document risk, owner and control effectiveness. |
| **IM-004** | AD account lockouts recur across multiple applications | AD DS/Defender for Identity | Identify lockout source and affected devices without mass resets; log evidence and impact. | Trace stale credentials, services and scheduled tasks; update authorized credentials; test with affected identity and record rollback. | Replace password-based dependencies, deploy managed service accounts and lockout analytics; document risk, owner and control effectiveness. |
| **IM-005** | Privileged group membership added without approval | AD DS/Defender XDR | Verify change event, actor and ticket; log evidence and impact. | Contain unauthorized membership after approval; investigate affected logons; test with affected identity and record rollback. | Implement tiered administration, privileged access controls and change alerting; document risk, owner and control effectiveness. |
| **IM-006** | Legacy service account password expiration breaks a critical app | AD DS | Confirm account status, service dependency and outage scope; log evidence and impact. | Rotate credentials through approved maintenance; restart and validate service; test with affected identity and record rollback. | Migrate suitable services to gMSA, vault remaining secrets and define ownership; document risk, owner and control effectiveness. |
| **IM-007** | Unconstrained delegation exposes privileged credentials | AD DS/Defender for Identity | Inventory affected systems and assess exposure; log evidence and impact. | Replace unsafe delegation where app-compatible; verify functionality; test with affected identity and record rollback. | Define delegation standards and identity attack-path reviews; document risk, owner and control effectiveness. |
| **IM-008** | AD CS certificate template permits unintended enrollment | AD CS/Defender for Identity | Review template permissions and suspicious issuance events; log evidence and impact. | Restrict enrollment and investigate issued certificates with PKI owner; test with affected identity and record rollback. | Redesign certificate governance, audit templates and monitor risky changes; document risk, owner and control effectiveness. |
| **IM-009** | Stale computer accounts increase attack surface | AD DS/Defender for Identity | Identify inactive devices and verify ownership; log evidence and impact. | Quarantine then disable confirmed obsolete objects; test with affected identity and record rollback. | Automate lifecycle reviews and device retirement controls; document risk, owner and control effectiveness. |
| **IM-010** | Entra Connect Sync stops exporting user changes | Entra Connect Sync | Check sync health, connector status and latest errors; log evidence and impact. | Repair supported connector/configuration issue; validate test export; test with affected identity and record rollback. | Introduce health alerts, staging-server recovery and runbooks; document risk, owner and control effectiveness. |
| **IM-011** | Duplicate proxyAddresses blocks hybrid user provisioning | AD DS/Entra Connect | Identify duplicate attribute values and affected objects; log evidence and impact. | Resolve authoritative source values and rerun supported sync; test with affected identity and record rollback. | Enforce attribute uniqueness at HR onboarding; document risk, owner and control effectiveness. |
| **IM-012** | Incorrect OU filtering silently excludes new employees | Entra Connect Sync | Compare source OU and synchronization scope; log evidence and impact. | Correct approved OU filter and validate object lifecycle; test with affected identity and record rollback. | Govern scope changes with impact tests and drift detection; document risk, owner and control effectiveness. |
| **IM-013** | Password hash synchronization fails for one business unit | Entra Connect Sync | Confirm affected scope, last sync and error evidence; log evidence and impact. | Use supported PHS diagnostics and repair connector permissions or configuration; test with affected identity and record rollback. | Implement PHS monitoring and tested authentication continuity; document risk, owner and control effectiveness. |
| **IM-014** | Cloud Sync agent failure interrupts regional provisioning | Entra Cloud Sync | Review agent health, provisioning logs and connectivity; log evidence and impact. | Restore agent service/network and validate scoped users; test with affected identity and record rollback. | Deploy resilient agents and monitor regional coverage; document risk, owner and control effectiveness. |
| **IM-015** | Password writeback fails after SSPR completion | Entra ID/AD DS | Verify user-facing result and writeback error; log evidence and impact. | Validate agent permissions, connectivity and policy compatibility; test with affected identity and record rollback. | Design password recovery observability and end-to-end tests; document risk, owner and control effectiveness. |
| **IM-016** | Federated sign-in outage during AD FS migration | AD FS/Entra ID | Identify affected domains and authentication route; log evidence and impact. | Execute approved rollback or staged managed-authentication recovery; test with affected identity and record rollback. | Adopt phased federation migration with break-glass and tested cutover; document risk, owner and control effectiveness. |

### Entra authentication, devices and privileged access

| ID | Complex real-world issue / problem scenario | Microsoft technology | L1: Analyst triage and escalation | L2: Engineer remediation and validation | L3: Architect root-cause and prevention |
|---|---|---|---|---|---|
| **IM-017** | Conditional Access policy locks out administrators | Entra Conditional Access | Identify affected policy in sign-in logs; invoke authorized emergency process; log evidence and impact. | Disable or correct offending policy using emergency access and retest; test with affected identity and record rollback. | Implement report-only pilots, exclusions, peer review and policy-as-code; document risk, owner and control effectiveness. |
| **IM-018** | MFA fatigue prompts lead to account compromise concern | Entra ID Protection/Defender XDR | Preserve sign-in evidence and verify user report; log evidence and impact. | Revoke sessions, reset credentials or block account when compromise confirmed; test with affected identity and record rollback. | Roll out phishing-resistant methods and risk-based access controls; document risk, owner and control effectiveness. |
| **IM-019** | FIDO2 passkey registration fails for managed devices | Entra authentication | Capture method policy, browser/device and registration error; log evidence and impact. | Correct method targeting and supported device prerequisites; test with affected identity and record rollback. | Standardize passkey onboarding, recovery and hardware lifecycle; document risk, owner and control effectiveness. |
| **IM-020** | Temporary Access Pass used outside approved onboarding | Entra authentication | Review TAP issuance and user audit history; log evidence and impact. | Revoke inappropriate TAP and investigate administrator action; test with affected identity and record rollback. | Restrict issuance roles and introduce monitored approvals; document risk, owner and control effectiveness. |
| **IM-021** | Certificate-based authentication fails after CA rollover | Entra CBA/PKI | Validate certificate chain, issuer and sign-in error; log evidence and impact. | Repair trusted CA configuration and user binding under PKI controls; test with affected identity and record rollback. | Automate rollover rehearsals and certificate expiry monitoring; document risk, owner and control effectiveness. |
| **IM-022** | High user risk remains unresolved after password reset | Entra ID Protection | Inspect risk detections and remediation status; log evidence and impact. | Validate remediation and use supported risk dismissal only with evidence; test with affected identity and record rollback. | Implement risk workflow with SOC ownership and audit trail; document risk, owner and control effectiveness. |
| **IM-023** | Impossible-travel alert caused by corporate VPN | Entra ID Protection | Correlate VPN egress and device activity; log evidence and impact. | Classify benign event only after evidence review; test with affected identity and record rollback. | Tune named locations and enrich detections without broad bypasses; document risk, owner and control effectiveness. |
| **IM-024** | Compliant device unexpectedly denied access | Entra CA/Intune | Check CA result, compliance status and device identity; log evidence and impact. | Repair device enrollment/compliance reporting or policy scope; test with affected identity and record rollback. | Design tested device trust and exception governance; document risk, owner and control effectiveness. |
| **IM-025** | Hybrid joined devices remain pending registration | Entra device identity | Inspect device registration status and dsregcmd diagnostics; log evidence and impact. | Repair SCP, connectivity and registration prerequisites; test with affected identity and record rollback. | Standardize hybrid join architecture and automated validation; document risk, owner and control effectiveness. |
| **IM-026** | Windows Hello for Business cloud trust sign-in fails | Windows Hello/Entra Kerberos | Record device state and sign-in error; log evidence and impact. | Verify cloud trust prerequisites and approved policies; test with affected identity and record rollback. | Design phased WHfB rollout with fallback and recovery; document risk, owner and control effectiveness. |
| **IM-027** | Privileged role stays permanently assigned after project end | Entra PIM | Inventory assignment and owner approval; log evidence and impact. | Remove unjustified standing privilege with change approval; test with affected identity and record rollback. | Move eligible roles to PIM and periodic access reviews; document risk, owner and control effectiveness. |
| **IM-028** | PIM activation approval routed to departed manager | Entra PIM | Check request status, approver configuration and ownership; log evidence and impact. | Update approved approver list and reprocess request; test with affected identity and record rollback. | Automate owner lifecycle and delegated approval resilience; document risk, owner and control effectiveness. |
| **IM-029** | Emergency access accounts fail during tenant incident | Entra ID | Validate monitored emergency sign-in readiness without disrupting production; log evidence and impact. | Correct credential, authentication or exclusion defects in controlled test; test with affected identity and record rollback. | Maintain independent emergency accounts, monitoring and rehearsals; document risk, owner and control effectiveness. |
| **IM-030** | Cross-tenant access trust accepts unexpected MFA claims | Entra External ID | Inspect inbound trust settings and sign-in claims; log evidence and impact. | Restrict partner trust and validate authentication assurance; test with affected identity and record rollback. | Adopt partner assurance tiers and scheduled trust reviews; document risk, owner and control effectiveness. |
| **IM-031** | Guest retains sensitive access after contract expiration | Entra B2B/ID Governance | Confirm sponsor, assignment and last activity; log evidence and impact. | Remove unauthorized access and terminate entitlement after approval; test with affected identity and record rollback. | Implement access-package expiry, reviews and sponsor attestation; document risk, owner and control effectiveness. |
| **IM-032** | External identity synchronization creates wrong tenant scope | Cross-tenant sync | Review sync configuration, target filters and user mappings; log evidence and impact. | Correct scope and remediate unintended test objects; test with affected identity and record rollback. | Implement tenant boundary design, change testing and monitoring; document risk, owner and control effectiveness. |

### Enterprise apps, workload identities and SaaS

| ID | Complex real-world issue / problem scenario | Microsoft technology | L1: Analyst triage and escalation | L2: Engineer remediation and validation | L3: Architect root-cause and prevention |
|---|---|---|---|---|---|
| **IM-033** | SAML SSO fails after signing certificate expiry | Entra enterprise apps | Capture SAML error and certificate dates; log evidence and impact. | Coordinate certificate rollover with SaaS owner and retest; test with affected identity and record rollback. | Automate certificate lifecycle inventory and expiry alerts; document risk, owner and control effectiveness. |
| **IM-034** | SAML NameID mismatch creates duplicate SaaS identities | Entra enterprise apps | Compare expected identifier and SAML claims; log evidence and impact. | Correct claims mapping with vendor and reconcile accounts; test with affected identity and record rollback. | Standardize immutable identifiers and onboarding contracts; document risk, owner and control effectiveness. |
| **IM-035** | OAuth consent grants excessive Graph permissions | Entra app governance/Defender for Cloud Apps | Review consent grants, publisher and app activity; log evidence and impact. | Revoke unauthorized grants and investigate affected data access; test with affected identity and record rollback. | Enforce consent workflow, permission review and app governance; document risk, owner and control effectiveness. |
| **IM-036** | Service principal secret expires and breaks automation | Entra workload identities | Identify failing app and credential expiration; log evidence and impact. | Rotate credential safely and validate automation; test with affected identity and record rollback. | Prefer managed identity or federated credentials and expiry governance; document risk, owner and control effectiveness. |
| **IM-037** | Managed identity lacks access to Azure Key Vault | Azure RBAC/Key Vault | Confirm identity principal and authorization error; log evidence and impact. | Grant narrowly scoped approved role or policy and retest; test with affected identity and record rollback. | Implement workload access matrix and IaC controls; document risk, owner and control effectiveness. |
| **IM-038** | Workload identity assigned subscription Owner unexpectedly | Azure RBAC/PIM | Inspect assignment scope and audit history; log evidence and impact. | Remove unauthorized grant after incident approval; test with affected identity and record rollback. | Adopt least-privilege role design, PIM and policy checks; document risk, owner and control effectiveness. |
| **IM-039** | SCIM provisioning leaves terminated users active in SaaS | Entra provisioning | Review provisioning logs, scoping and target account; log evidence and impact. | Repair connector credentials/mappings and verify actual deactivation; test with affected identity and record rollback. | Implement leaver reconciliation and failure alerting; document risk, owner and control effectiveness. |
| **IM-040** | SaaS provisioning skips users despite group assignment | Entra provisioning | Inspect scope filters, mappings and skip reason; log evidence and impact. | Correct supported mapping/scope and test on-demand provisioning; test with affected identity and record rollback. | Govern app onboarding templates and drift monitoring; document risk, owner and control effectiveness. |
| **IM-041** | Application Proxy connector outage blocks internal portal | Entra Application Proxy | Check connector group health and app availability; log evidence and impact. | Restore connector/network path and verify authentication; test with affected identity and record rollback. | Deploy connector redundancy and documented service continuity; document risk, owner and control effectiveness. |
| **IM-042** | App roles missing from tokens despite group membership | Entra app registrations | Inspect app-role assignments and token claims; log evidence and impact. | Correct role definitions, assignment and token audience; test with affected identity and record rollback. | Standardize authorization contracts and automated token tests; document risk, owner and control effectiveness. |
| **IM-043** | Admin consent request stuck without approver | Entra consent workflow | Check request, approvers and business justification; log evidence and impact. | Route to authorized reviewer and approve/deny least privilege; test with affected identity and record rollback. | Set approval SLA and risky-permission governance; document risk, owner and control effectiveness. |
| **IM-044** | Defender for Cloud Apps discovers unapproved file-sharing SaaS | Defender for Cloud Apps | Review discovery risk and actual usage; log evidence and impact. | Notify owner and apply sanctioned/unsanctioned decision per policy; test with affected identity and record rollback. | Implement SaaS governance, DLP and managed alternatives; document risk, owner and control effectiveness. |
| **IM-045** | Unmanaged device downloads sensitive SharePoint data | Conditional Access/Defender for Cloud Apps | Review sign-in, device state and download activity; log evidence and impact. | Apply approved app-enforced or session restrictions; test with affected identity and record rollback. | Design adaptive access with DLP and data classification; document risk, owner and control effectiveness. |
| **IM-046** | OAuth app continues data access after employee leaves | Entra app governance | Inspect app consent and token activity; log evidence and impact. | Revoke app grants and disable suspicious service principal if warranted; test with affected identity and record rollback. | Implement periodic app access review and workload identity lifecycle; document risk, owner and control effectiveness. |

### Detection, incident response, governance and resilience

| ID | Complex real-world issue / problem scenario | Microsoft technology | L1: Analyst triage and escalation | L2: Engineer remediation and validation | L3: Architect root-cause and prevention |
|---|---|---|---|---|---|
| **IM-047** | Defender for Identity reports suspected credential theft | Defender for Identity/XDR | Triage alert evidence, users and endpoints; log evidence and impact. | Contain confirmed compromised identity/device and preserve evidence; test with affected identity and record rollback. | Reduce exposed credentials, deploy identity tiering and hunt recurring patterns; document risk, owner and control effectiveness. |
| **IM-048** | Sentinel analytics rule produces excessive false positives | Microsoft Sentinel | Sample alerts and document benign patterns; log evidence and impact. | Tune rule logic, entities and thresholds with detection owner; test with affected identity and record rollback. | Implement detection engineering QA and measured precision reviews; document risk, owner and control effectiveness. |
| **IM-049** | Entra logs missing from Log Analytics during investigation | Entra/Azure Monitor | Check diagnostic settings, workspace and ingestion window; log evidence and impact. | Restore approved log categories and pipeline permissions; test with affected identity and record rollback. | Monitor ingestion health, retention and failover evidence path; document risk, owner and control effectiveness. |
| **IM-050** | Event Hubs consumer stops processing identity telemetry | Azure Event Hubs/Sentinel | Compare event ingress and consumer checkpoints; log evidence and impact. | Repair consumer authorization/capacity and replay where supported; test with affected identity and record rollback. | Engineer buffering, dead-letter handling and pipeline SLAs; document risk, owner and control effectiveness. |
| **IM-051** | SOC playbook disables legitimate user by mistake | Sentinel/Logic Apps | Identify automation run and business impact; log evidence and impact. | Restore access with approval; suspend faulty automation; test with affected identity and record rollback. | Add human approval, idempotence and safe test gates; document risk, owner and control effectiveness. |
| **IM-052** | Access review removes critical service owner unexpectedly | Entra ID Governance | Inspect review decision, scope and resource dependency; log evidence and impact. | Restore approved access and correct reviewer decision workflow; test with affected identity and record rollback. | Design critical-role exceptions with compensating controls; document risk, owner and control effectiveness. |
| **IM-053** | Identity Secure Score rises while privileged exposure remains | Entra Secure Score/Defender for Identity | Compare recommendations with actual privileged attack paths; log evidence and impact. | Prioritize confirmed high-risk misconfigurations; test with affected identity and record rollback. | Use risk-based posture governance beyond score optimization; document risk, owner and control effectiveness. |
| **IM-054** | Ransomware incident involves AD DS and cloud identities | AD DS/Defender XDR/Sentinel | Activate incident command, preserve logs and isolate scope; log evidence and impact. | Coordinate approved identity containment and recovery validation; test with affected identity and record rollback. | Design hybrid identity recovery, immutable backups and tabletop exercises; document risk, owner and control effectiveness. |
| **IM-055** | Insider exports sensitive records after role elevation | Entra PIM/Purview/Sentinel | Correlate elevation, sign-in and data access evidence; log evidence and impact. | Suspend unauthorized access and engage legal/privacy teams; test with affected identity and record rollback. | Implement separation of duties, DLP and privileged session governance; document risk, owner and control effectiveness. |
| **IM-056** | Multi-region tenant acquisition causes identity collisions | AD DS/Entra ID | Inventory UPN, proxy addresses, trusts and duplicate identities; log evidence and impact. | Resolve mapping conflicts in controlled migration waves; test with affected identity and record rollback. | Define M&A identity separation architecture and rollback plan; document risk, owner and control effectiveness. |
| **IM-057** | Service account used interactively from unfamiliar endpoint | AD DS/Defender for Identity | Confirm service identity usage and endpoint evidence; log evidence and impact. | Disable unauthorized interactive use after impact assessment; test with affected identity and record rollback. | Use gMSA/workload identities and service logon restrictions; document risk, owner and control effectiveness. |
| **IM-058** | SOC cannot correlate cloud sign-in with on-prem AD event | Defender XDR/Sentinel/AD DS | Normalize timestamps and immutable identity IDs; log evidence and impact. | Repair connector, parsing or entity mapping; test with affected identity and record rollback. | Design unified identity entity resolution and schema governance; document risk, owner and control effectiveness. |
| **IM-059** | Audit retention too short for regulatory investigation | Entra/Azure Monitor/Storage | Record retention gap and affected time window; log evidence and impact. | Preserve currently available evidence and adjust approved export retention; test with affected identity and record rollback. | Create retention policy mapped to legal and privacy requirements; document risk, owner and control effectiveness. |
| **IM-060** | Break-glass account excluded from alerts | Entra/Sentinel | Review emergency account monitoring and sign-in history; log evidence and impact. | Restore alerting without compromising recovery availability; test with affected identity and record rollback. | Test emergency account controls and out-of-band escalation; document risk, owner and control effectiveness. |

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

**Status:** GitHub-ready issue catalog and L1/L2/L3 remediation playbook. All people, company details and incidents are fictional.
