# 🛡️ Enterprise Identity Management: 60 Complex Issues, L1–L3 Remediation and Automation

**GitHub-ready README.md | Analyst • Engineer • Architect • Security Evangelist**

> All cases are fictional training scenarios for Northstar Meridian Health & Financial Services (Bengaluru, Paris, London). Automation is a proposed design, not deployed code. Require authorization, test scope, least privilege and change approval.

## 📑 Contents
- [Enterprise architecture](#enterprise-architecture)
- [Operating model](#operating-model)
- [60-scenario issue catalog](#60-scenario-issue-catalog)
- [Runbook execution manual](#runbook-execution-manual)
- [Validation and escalation](#validation-and-escalation)
- [Official Microsoft references](#official-microsoft-references)

## Enterprise architecture

```mermaid
flowchart LR
  AD[AD DS and PKI] --> SYNC[Entra Connect and Cloud Sync]
  SYNC --> ENTRA[Microsoft Entra ID]
  ENTRA --> APPS[Enterprise SaaS and Azure workloads]
  AD --> DFI[Defender for Identity]
  ENTRA --> LOG[Audit and sign-in logs]
  DFI --> XDR[Defender XDR]
  LOG --> SENT[Microsoft Sentinel]
  SENT --> SOC[SOC and automation]
  XDR --> SOC
```

## Operating model

| L1 Analyst | L2 Engineer | L3 Architect | Evangelist |
|---|---|---|---|
| Triage and collect evidence | Implement approved scoped fix | Root cause and resilient design | Translate lessons into business outcomes |

**Fictional stakeholders:** Asha Rao (Architect), Claire Dubois (IAM Engineer), Oliver Reed (SOC), Priya Nair (Cloud), Daniel Brooks (Compliance), Sofia Laurent (SaaS).

**Evidence per case:** incident ID, UTC time, affected object ID, app, exact error, source logs, approval, action, rollback, postcheck and owner.

## 60-scenario issue catalog

**Formatting:** Every scenario is cross-referenced by a stable ID in two **four-column** tables: one for issue/automation, one for L1/L2/L3 remediation. No table has more than four columns.

### AD DS and hybrid identity

**A. Problem and automation opportunities**

| ID | Complex enterprise problem | Technology | Automation and runbook possibility |
|---|---|---|---|
| **IM&nbsp;-001** | Domain controller DNS misconfiguration | AD DS | **DNS health probe**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-002** | Kerberos clock skew | AD DS | **Time drift monitor**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-003** | Replication lag changes authorization | AD DS | **Replication watchdog**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-004** | Repeated account lockouts | AD DS | **Lockout correlator**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-005** | Unauthorized privileged group addition | AD DS | **Privileged group change alert**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-006** | Service account password expires | AD DS | **Credential expiry tracker**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-007** | Unsafe Kerberos delegation | AD DS | **Delegation inventory**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-008** | Certificate template overpermission | AD CS | **Template ACL drift detection**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-009** | Inactive computer objects | AD DS | **Stale device review**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-010** | Sync export failures | Entra Connect | **Sync health watchdog**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-011** | Duplicate proxyAddresses | Entra Connect | **Attribute uniqueness scan**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-012** | Incorrect OU filtering | Entra Connect | **OU scope drift alert**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-013** | Password hash sync failures | Entra Connect | **PHS failure classifier**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-014** | Agent outage | Entra Cloud Sync | **Agent availability monitor**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-015** | Password writeback failure | Entra SSPR | **Writeback result correlator**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-016** | Federation migration outage | AD FS | **Cutover readiness gate**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |

**B. L1 / L2 / L3 remediation actions**

| ID | L1: Analyst | L2: Engineer | L3: Architect |
|---|---|---|---|
| **IM&nbsp;-001** | Check site DNS and DC event logs; log evidence and escalate. | Correct DNS and validate DC discovery; test and record rollback. | Redesign site-aware DNS and alerting; assign control owner and monitor. |
| **IM&nbsp;-002** | Compare time offset and Kerberos errors; log evidence and escalate. | Correct approved time hierarchy; test and record rollback. | Engineer resilient time source architecture; assign control owner and monitor. |
| **IM&nbsp;-003** | Inspect repadmin and group membership; log evidence and escalate. | Repair replication and verify convergence; test and record rollback. | Improve site links and recovery objectives; assign control owner and monitor. |
| **IM&nbsp;-004** | Identify affected user and source; log evidence and escalate. | Repair stale credential on service/device; test and record rollback. | Adopt gMSA and credential hygiene; assign control owner and monitor. |
| **IM&nbsp;-005** | Validate actor and audit event; log evidence and escalate. | Remove unauthorized membership with approval; test and record rollback. | Enforce tiered administration; assign control owner and monitor. |
| **IM&nbsp;-006** | Verify service dependency and expiry; log evidence and escalate. | Rotate approved credential and test service; test and record rollback. | Migrate eligible service to gMSA; assign control owner and monitor. |
| **IM&nbsp;-007** | Identify exposed systems; log evidence and escalate. | Constrain delegation with app owner; test and record rollback. | Design delegation standards; assign control owner and monitor. |
| **IM&nbsp;-008** | Inspect template ACL and issuance; log evidence and escalate. | Restrict enrollment after PKI review; test and record rollback. | Implement PKI change governance; assign control owner and monitor. |
| **IM&nbsp;-009** | Confirm device owner and last activity; log evidence and escalate. | Quarantine approved stale devices; test and record rollback. | Automate lifecycle controls; assign control owner and monitor. |
| **IM&nbsp;-010** | Review connector export errors; log evidence and escalate. | Run supported diagnostics and repair; test and record rollback. | Design staging and monitoring; assign control owner and monitor. |
| **IM&nbsp;-011** | Identify duplicate attributes; log evidence and escalate. | Fix authoritative source values; test and record rollback. | Validate attributes before HR import; assign control owner and monitor. |
| **IM&nbsp;-012** | Compare scope with baseline; log evidence and escalate. | Correct approved filter; test and record rollback. | Enforce change control on sync scope; assign control owner and monitor. |
| **IM&nbsp;-013** | Check affected scope and error; log evidence and escalate. | Use supported sync diagnostics; test and record rollback. | Add PHS resilience checks; assign control owner and monitor. |
| **IM&nbsp;-014** | Inspect agent and provisioning health; log evidence and escalate. | Restore authorized agent operation; test and record rollback. | Design redundant agents; assign control owner and monitor. |
| **IM&nbsp;-015** | Check SSPR and writeback logs; log evidence and escalate. | Correct connector permission issue; test and record rollback. | Implement end-to-end recovery tests; assign control owner and monitor. |
| **IM&nbsp;-016** | Check authentication route and impact; log evidence and escalate. | Execute approved rollback; test and record rollback. | Design staged managed-auth migration; assign control owner and monitor. |

### Entra authentication and governance

**A. Problem and automation opportunities**

| ID | Complex enterprise problem | Technology | Automation and runbook possibility |
|---|---|---|---|
| **IM&nbsp;-017** | Admin lockout after policy change | Conditional Access | **Admin lockout detection**; schedule/trigger evidence collection, create ticket and route any corrective action via **Manual approval** execution. |
| **IM&nbsp;-018** | MFA fatigue attack | Entra MFA | **MFA abuse enrichment**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-019** | Passkey enrollment failure | Entra FIDO2 | **Registration diagnostic report**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-020** | Unauthorized Temporary Access Pass | Entra TAP | **TAP issuance alert**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-021** | Certificate trust rollover failure | Entra CBA | **CBA expiry watch**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-022** | Unresolved risky user | Entra ID Protection | **Risk remediation queue**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-023** | VPN-related impossible travel | Entra ID Protection | **VPN enrichment**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-024** | Compliant device denied access | Intune/Entra | **Compliance mismatch report**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-025** | Hybrid join pending | Entra devices | **Hybrid join diagnostics**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-026** | Cloud trust sign-in failure | Windows Hello | **WHfB prerequisite check**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-027** | Standing privileged access | Entra PIM | **Privilege review bot**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-028** | Stale activation approver | Entra PIM | **Approver lifecycle audit**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-029** | Emergency access unavailable | Entra ID | **Break-glass readiness test**; schedule/trigger evidence collection, create ticket and route any corrective action via **Manual approval** execution. |
| **IM&nbsp;-030** | Excessive cross-tenant MFA trust | Entra B2B | **Partner trust drift report**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-031** | Expired guest retains access | Entra Governance | **Guest expiration reconciliation**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-032** | Incorrect synchronization scope | Cross-tenant Sync | **Cross-tenant scope guard**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |

**B. L1 / L2 / L3 remediation actions**

| ID | L1: Analyst | L2: Engineer | L3: Architect |
|---|---|---|---|
| **IM&nbsp;-017** | Identify applied policy and errors; log evidence and escalate. | Use approved emergency recovery; test and record rollback. | Require report-only pilot and break-glass; assign control owner and monitor. |
| **IM&nbsp;-018** | Correlate prompts and risk; log evidence and escalate. | Revoke sessions after SOC approval; test and record rollback. | Adopt phishing-resistant MFA; assign control owner and monitor. |
| **IM&nbsp;-019** | Capture device and policy mismatch; log evidence and escalate. | Repair method targeting; test and record rollback. | Standardize enrollment lifecycle; assign control owner and monitor. |
| **IM&nbsp;-020** | Review issuance audit and ticket; log evidence and escalate. | Revoke suspicious TAP after approval; test and record rollback. | Govern issuance roles; assign control owner and monitor. |
| **IM&nbsp;-021** | Inspect chain and sign-in error; log evidence and escalate. | Repair approved trust configuration; test and record rollback. | Automate PKI rollover rehearsals; assign control owner and monitor. |
| **IM&nbsp;-022** | Review risk detection and history; log evidence and escalate. | Apply approved remediation and verify; test and record rollback. | Define SOC risk ownership; assign control owner and monitor. |
| **IM&nbsp;-023** | Correlate VPN IP and sign-in; log evidence and escalate. | Classify event after evidence; test and record rollback. | Tune named locations carefully; assign control owner and monitor. |
| **IM&nbsp;-024** | Check CA and device identity; log evidence and escalate. | Repair compliance state; test and record rollback. | Design device trust governance; assign control owner and monitor. |
| **IM&nbsp;-025** | Collect dsregcmd and registration errors; log evidence and escalate. | Repair join prerequisites; test and record rollback. | Standardize join validation; assign control owner and monitor. |
| **IM&nbsp;-026** | Inspect policy and Kerberos health; log evidence and escalate. | Correct supported prerequisites; test and record rollback. | Stage deployment and fallback; assign control owner and monitor. |
| **IM&nbsp;-027** | Inventory role assignment and owner; log evidence and escalate. | Remove unjustified assignment; test and record rollback. | Use eligible PIM and access reviews; assign control owner and monitor. |
| **IM&nbsp;-028** | Inspect request and approver; log evidence and escalate. | Update approved approver list; test and record rollback. | Govern approver succession; assign control owner and monitor. |
| **IM&nbsp;-029** | Verify monitored account readiness; log evidence and escalate. | Correct controlled recovery defects; test and record rollback. | Rehearse independent emergency access; assign control owner and monitor. |
| **IM&nbsp;-030** | Inspect inbound trust settings; log evidence and escalate. | Restrict approved trust scope; test and record rollback. | Introduce partner assurance tiers; assign control owner and monitor. |
| **IM&nbsp;-031** | Confirm sponsor and assignment; log evidence and escalate. | Revoke approved stale access; test and record rollback. | Automate entitlement expiry; assign control owner and monitor. |
| **IM&nbsp;-032** | Inspect provisioning filters; log evidence and escalate. | Repair scoped synchronization; test and record rollback. | Design tenant boundary checks; assign control owner and monitor. |

### Applications and workload identities

**A. Problem and automation opportunities**

| ID | Complex enterprise problem | Technology | Automation and runbook possibility |
|---|---|---|---|
| **IM&nbsp;-033** | SAML signing certificate expired | Enterprise apps | **SAML expiry tracker**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-034** | SAML NameID mismatch | Enterprise apps | **SAML claims contract test**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-035** | Excessive app consent | Entra OAuth | **OAuth grant risk triage**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-036** | Service principal secret expires | Workload identities | **Credential expiration alert**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-037** | Managed identity denied access | Azure Key Vault | **Managed identity access checker**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-038** | Unexpected Owner role grant | Azure RBAC | **Privileged RBAC drift alert**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-039** | Terminated user remains active | SaaS SCIM | **Leaver target reconciliation**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-040** | Provisioning skips assigned users | SaaS SCIM | **Provisioning skip report**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-041** | Connector outage | Application Proxy | **Connector health monitor**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-042** | Missing role claim in token | App roles | **Role claim test**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-043** | Admin consent approval stalled | Entra consent | **Consent SLA monitor**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |
| **IM&nbsp;-044** | Unapproved file sharing SaaS | Defender for Cloud Apps | **Shadow IT risk alert**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-045** | Unmanaged device downloads data | Conditional Access | **Session control monitoring**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-046** | Departed employee OAuth access | OAuth governance | **Orphaned grant sweep**; schedule/trigger evidence collection, create ticket and route any corrective action via **Approval-gated** execution. |

**B. L1 / L2 / L3 remediation actions**

| ID | L1: Analyst | L2: Engineer | L3: Architect |
|---|---|---|---|
| **IM&nbsp;-033** | Check SAML error and cert expiry; log evidence and escalate. | Coordinate rollover and test; test and record rollback. | Automate app certificate lifecycle; assign control owner and monitor. |
| **IM&nbsp;-034** | Compare expected and actual claims; log evidence and escalate. | Correct approved claim mapping; test and record rollback. | Standardize immutable identifiers; assign control owner and monitor. |
| **IM&nbsp;-035** | Inspect permissions and publisher; log evidence and escalate. | Revoke unauthorized grant; test and record rollback. | Enforce admin consent governance; assign control owner and monitor. |
| **IM&nbsp;-036** | Identify app owner and secret expiry; log evidence and escalate. | Rotate approved secret; test and record rollback. | Use managed identities where possible; assign control owner and monitor. |
| **IM&nbsp;-037** | Inspect principal and denied operation; log evidence and escalate. | Grant least privilege after approval; test and record rollback. | Codify workload authorization; assign control owner and monitor. |
| **IM&nbsp;-038** | Review assignment and actor; log evidence and escalate. | Remove unauthorized grant; test and record rollback. | Enforce PIM and RBAC policy; assign control owner and monitor. |
| **IM&nbsp;-039** | Inspect provisioning and SaaS state; log evidence and escalate. | Repair connector and deactivate; test and record rollback. | Automate leaver verification; assign control owner and monitor. |
| **IM&nbsp;-040** | Review scoping and mappings; log evidence and escalate. | Correct supported mapping; test and record rollback. | Govern app onboarding templates; assign control owner and monitor. |
| **IM&nbsp;-041** | Check connector group and backend; log evidence and escalate. | Restore connector or connectivity; test and record rollback. | Design connector redundancy; assign control owner and monitor. |
| **IM&nbsp;-042** | Check role assignment and audience; log evidence and escalate. | Correct app role mapping; test and record rollback. | Test authorization contracts; assign control owner and monitor. |
| **IM&nbsp;-043** | Inspect request and approvers; log evidence and escalate. | Route to authorized approver; test and record rollback. | Define approval ownership; assign control owner and monitor. |
| **IM&nbsp;-044** | Review discovery and app risk; log evidence and escalate. | Apply approved sanction decision; test and record rollback. | Introduce SaaS governance; assign control owner and monitor. |
| **IM&nbsp;-045** | Inspect device and download logs; log evidence and escalate. | Pilot app-enforced restrictions; test and record rollback. | Implement adaptive access and DLP; assign control owner and monitor. |
| **IM&nbsp;-046** | Check active grants and owner; log evidence and escalate. | Revoke inappropriate consent; test and record rollback. | Review app access lifecycle; assign control owner and monitor. |

### Defender, Sentinel and resilience

**A. Problem and automation opportunities**

| ID | Complex enterprise problem | Technology | Automation and runbook possibility |
|---|---|---|---|
| **IM&nbsp;-047** | Suspected credential theft | Defender for Identity | **Identity alert enrichment**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-048** | Excessive false positive alerts | Sentinel | **Detection precision review**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-049** | Missing Entra logs | Azure Monitor | **Ingestion gap detector**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-050** | Identity telemetry consumer backlog | Event Hubs | **Consumer lag watchdog**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-051** | Playbook disables legitimate user | Sentinel Logic Apps | **SOAR safety gate**; schedule/trigger evidence collection, create ticket and route any corrective action via **Manual approval** execution. |
| **IM&nbsp;-052** | Review removes critical app owner | Entra Governance | **Review safety validator**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-053** | High score masks privilege exposure | Identity Secure Score | **Posture correlation report**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-054** | Hybrid identity ransomware incident | AD DS/Defender XDR | **Incident evidence orchestrator**; schedule/trigger evidence collection, create ticket and route any corrective action via **Manual approval** execution. |
| **IM&nbsp;-055** | Insider data export after elevation | Purview/PIM | **Privilege-data correlation**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-056** | M&A identity collisions | AD DS/Entra | **Identity collision preflight**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-057** | Service account interactive sign-in | Defender for Identity | **Service logon alert**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-058** | Cloud and AD events fail to correlate | Defender XDR/Sentinel | **Entity mapping validation**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-059** | Audit retention insufficient | Azure Storage | **Retention compliance monitor**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |
| **IM&nbsp;-060** | Break-glass alerts missing | Sentinel/Entra | **Emergency alert test**; schedule/trigger evidence collection, create ticket and route any corrective action via **Read-only first** execution. |

**B. L1 / L2 / L3 remediation actions**

| ID | L1: Analyst | L2: Engineer | L3: Architect |
|---|---|---|---|
| **IM&nbsp;-047** | Investigate identity and device evidence; log evidence and escalate. | Contain confirmed compromise; test and record rollback. | Reduce credential exposure; assign control owner and monitor. |
| **IM&nbsp;-048** | Sample alerts and benign causes; log evidence and escalate. | Tune rule after approval; test and record rollback. | Build detection QA framework; assign control owner and monitor. |
| **IM&nbsp;-049** | Check diagnostic settings and freshness; log evidence and escalate. | Restore authorized log export; test and record rollback. | Monitor telemetry pipeline; assign control owner and monitor. |
| **IM&nbsp;-050** | Compare ingress and processing; log evidence and escalate. | Repair approved consumer capacity; test and record rollback. | Design replay and resilience; assign control owner and monitor. |
| **IM&nbsp;-051** | Review run and business impact; log evidence and escalate. | Restore approved access; test and record rollback. | Enforce human approval and rollback; assign control owner and monitor. |
| **IM&nbsp;-052** | Inspect decision and app dependency; log evidence and escalate. | Restore approved access; test and record rollback. | Protect critical role ownership; assign control owner and monitor. |
| **IM&nbsp;-053** | Compare score and privileged risks; log evidence and escalate. | Prioritize critical misconfiguration; test and record rollback. | Use risk-based posture governance; assign control owner and monitor. |
| **IM&nbsp;-054** | Preserve logs and scope; log evidence and escalate. | Coordinate approved containment; test and record rollback. | Engineer hybrid recovery plans; assign control owner and monitor. |
| **IM&nbsp;-055** | Join PIM and data events; log evidence and escalate. | Escalate approved containment; test and record rollback. | Use DLP and separation of duties; assign control owner and monitor. |
| **IM&nbsp;-056** | Inventory UPN and proxy conflicts; log evidence and escalate. | Resolve staged migration mappings; test and record rollback. | Design tenant separation strategy; assign control owner and monitor. |
| **IM&nbsp;-057** | Confirm identity and endpoint; log evidence and escalate. | Restrict misuse after impact review; test and record rollback. | Move to gMSA and service controls; assign control owner and monitor. |
| **IM&nbsp;-058** | Compare SID object ID and UTC; log evidence and escalate. | Fix connector mapping; test and record rollback. | Design identity resolution standards; assign control owner and monitor. |
| **IM&nbsp;-059** | Record retention gap; log evidence and escalate. | Preserve available evidence and adjust policy; test and record rollback. | Align retention with legal obligations; assign control owner and monitor. |
| **IM&nbsp;-060** | Verify controlled test alert; log evidence and escalate. | Repair alert routing; test and record rollback. | Maintain out-of-band escalation; assign control owner and monitor. |

## Runbook execution manual

### Tool selection

| Runbook platform | Appropriate workload | Execution guardrail |
|---|---|---|
| Azure Automation + PowerShell | Scheduled Entra/Azure identity checks | Managed identity, minimum RBAC |
| Extension-based Hybrid Runbook Worker | AD DS, PKI and private networks | Restricted worker identity and network access |
| Microsoft Sentinel + Logic Apps | Alert enrichment and incident orchestration | Human approval before disruptive actions |
| Microsoft Graph PowerShell | Entra objects, access reviews and app reporting | Least-privileged API permissions |

### Step-by-step implementation workflow

1. Select a scenario ID, record expected event, owner, scope, risk and rollback.
2. Create an Azure Automation account in a dedicated lab resource group using **Azure portal > Automation Accounts > Create**.
3. Enable the account managed identity under **Identity**; assign only the permissions needed for the selected read operation.
4. For AD DS, deploy a supported **extension-based Hybrid Runbook Worker** to an authorized host with network connectivity; do not use retired agent-based workers.
5. Under **Runbooks > Create a runbook**, select a supported PowerShell runtime and author a read-only collector first.
6. Validate parameters and target allowlist; handle errors, throttling and duplicate triggers; redact output.
7. Use **Test pane** against a disposable test identity and review the job output.
8. Publish the tested runbook; schedule it or invoke it manually with approved inputs.
9. For SOC cases, create a Sentinel/Logic Apps playbook that enriches incidents, records findings and requests approval before remediation.
10. Introduce remediation only after two-person approval for privileged or disruptive changes, with preflight, idempotency and rollback.
11. Run against a test target, verify actual identity/application state, preserve job ID and audit trail, and stop if postchecks fail.
12. Review runbook drift, permissions, failed jobs, cost and security alerts regularly.

### Reusable non-destructive PowerShell runbook template

```powershell
param(
    [Parameter(Mandatory=$true)]
    [ValidatePattern("^IM-[0-9]{3}$")]
    [string]$ScenarioId,
    [Parameter(Mandatory=$true)]
    [string]$TargetId
)
$ErrorActionPreference = "Stop"
[pscustomobject]@{
    Scenario = $ScenarioId
    Target = $TargetId
    TimeUtc = (Get-Date).ToUniversalTime().ToString("o")
    Result = "Input validated; no tenant changes performed"
} | ConvertTo-Json
```

> The template does not perform a real investigation or change. Add only documented, authorized read operations for a specific case before using it.

### Runbook lifecycle

```mermaid
flowchart TD
  A[Detection or schedule] --> B[Validate inputs and scope]
  B --> C[Read-only evidence enrichment]
  C --> D{Remediation required?}
  D -- No --> E[Record findings and close]
  D -- Yes --> F[Approval and change record]
  F --> G[Scoped remediation]
  G --> H{Postcheck passes?}
  H -- Yes --> E
  H -- No --> I[Stop, rollback and escalate]
```

## Validation and escalation

- **L1:** evidence captured, false positives considered, impacted identities and severity recorded.
- **L2:** exact action and approval logged, test and negative test passed, rollback documented.
- **L3:** root cause, design control, blast radius, residual risk and accountable owner documented.
- **SOC:** suspected compromise and high-impact incidents escalate immediately regardless of tier.
- **Automation:** never auto-disable emergency accounts, mass-change Conditional Access, or run broad destructive remediation without incident authority.

## Official Microsoft references

1. [Sentinel playbooks and automation](https://learn.microsoft.com/en-us/azure/sentinel/automation/run-playbooks)
2. [Sentinel playbook authentication](https://learn.microsoft.com/en-us/azure/sentinel/automation/authenticate-playbooks-to-sentinel)
3. [Azure Automation managed identity runbooks](https://learn.microsoft.com/en-us/azure/automation/learn/powershell-runbook-managed-identity)
4. [Hybrid Runbook Worker](https://learn.microsoft.com/en-us/azure/automation/automation-hybrid-runbook-worker)
5. [Microsoft Graph PowerShell](https://learn.microsoft.com/en-us/powershell/microsoftgraph/)
6. [Automate Entra governance](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-automation)
7. [Defender XDR Action center](https://learn.microsoft.com/en-us/defender-xdr/m365d-autoir-actions)
8. [Troubleshoot Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/troubleshoot-conditional-access)
9. [Troubleshoot Entra Connect PHS](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/tshoot-connect-password-hash-synchronization)
10. [Troubleshoot SAML SSO](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/troubleshoot-saml-based-sso)
11. [Troubleshoot provisioning](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/troubleshoot)
12. [Defender for Identity](https://learn.microsoft.com/en-us/defender-for-identity/what-is)
13. [Entra activity logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-access-activity-logs)
14. [Entra sign-in diagnostics](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-use-sign-in-diagnostics)

**Status:** 60 scenarios, 60 automation opportunities, and 60 L1/L2/L3 response mappings. All tables are four columns or fewer.
