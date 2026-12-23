# 🚀 Lab 31 – Entra ID + Sentinel Monitoring
## 🎯 Transforming Identity Telemetry into Real-Time Security Intelligence and Threat Detection

> *"Modern attacks target identities before infrastructure. Microsoft Entra ID and Microsoft Sentinel together create a powerful identity-centric detection and response platform capable of identifying threats before they become breaches."*

---

# 📋 Executive Summary

This advanced architect-level lab focuses on integrating Microsoft Entra ID with Microsoft Sentinel to build a comprehensive Identity Monitoring, Detection, Investigation, and Response platform.

You will gain hands-on experience implementing:

✅ Entra ID + Sentinel Integration

✅ Identity Monitoring

✅ Identity Threat Detection

✅ Sign-In Analytics

✅ Risk-Based Alerting

✅ Threat Hunting

✅ Security Incident Investigation

✅ Executive Security Dashboards

This lab demonstrates how organizations operationalize Zero Trust by combining identity telemetry with Security Information and Event Management (SIEM) and Security Orchestration, Automation, and Response (SOAR).

By the end of this lab, you will understand how to:

✅ Centralize identity monitoring

✅ Detect authentication threats

✅ Correlate identity events

✅ Build Sentinel workbooks

✅ Develop threat hunting use cases

✅ Create executive reporting

✅ Operate an Identity Security Operations capability

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-200 Security Operations Analyst

✅ SC-100 Cybersecurity Architect

✅ Enterprise Security Architect

✅ Microsoft Security Evangelist

✅ Public Speaker & Conference Presenter

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Integrate Entra ID With Sentinel

✅ Configure Identity Data Connectors

✅ Analyze Authentication Events

✅ Investigate Risky Users

✅ Build Sentinel Analytics Rules

✅ Perform Identity Threat Hunting

✅ Create Security Dashboards

✅ Build Incident Response Playbooks

✅ Design Identity Monitoring Architectures

✅ Present Identity Security Operations To Executives

---

# 🎨 Entra ID + Sentinel Monitoring Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Entra ID Platform |
| 🟣 Sentinel Purple | #5C2D91 | Security Operations |
| 🟢 Secure Green | #107C10 | Verified Identity |
| 🟠 Analytics Orange | #FFB900 | Threat Analysis |
| 🔴 Alert Red | #D13438 | Active Threat Detection |
| 🌊 Monitoring Cyan | #06B6D4 | Telemetry & Analytics |
| ⚫ Dark Background | #0F172A | SOC Theme |
| 🌌 Security Operations Workspace | #1E293B | Monitoring Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║              ENTRA ID + SENTINEL MONITORING LAB                ║
║                                                                    ║
║      Collect → Detect → Investigate → Respond → Improve        ║
║                                                                    ║
║      Building Enterprise Identity Monitoring Excellence        ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Identity Monitoring Matters

Most modern attacks involve:

✅ Credential Theft

✅ MFA Fatigue

✅ Password Spray

✅ Privilege Escalation

✅ Guest Account Abuse

✅ Suspicious Authentication

Traditional monitoring focuses on:

❌ Infrastructure

❌ Networks

❌ Servers

Modern security requires:

```text
Identity Monitoring

Real-Time Detection

Threat Hunting

Risk Visibility
```

Because identity is now the primary attack surface.

---

# 🌍 Enterprise Business Scenario

A multinational enterprise manages:

✅ 120,000 Employees

✅ 12,000 Contractors

✅ 6 Global Regions

✅ Multiple Entra Tenants

✅ Hybrid Infrastructure

Executive leadership requires:

✅ Identity Visibility

✅ Threat Detection

✅ Security Dashboards

✅ Executive Reporting

✅ Identity Risk Monitoring

✅ Incident Response

Microsoft Sentinel becomes the identity monitoring platform.

---

# 🏗 Entra ID + Sentinel Architecture

```mermaid
flowchart LR

A["☁️ Microsoft Entra ID"]

--> B["📋 Sign-In Logs"]

A

--> C["🛡 Identity Protection"]

A

--> D["📜 Audit Logs"]

B

--> E["🔍 Microsoft Sentinel"]

C

--> E

D

--> E

E

--> F["🚨 Incidents"]

E

--> G["🎯 Threat Hunting"]

E

--> H["📊 Workbooks"]
```

---

# 📖 Core Concepts

---

# ☁️ Entra ID Monitoring

Monitor:

✅ User Sign-Ins

✅ Authentication Activity

✅ Conditional Access

✅ Identity Protection

Purpose:

Identity Visibility.

---

# 🚨 Microsoft Sentinel

Provides:

✅ SIEM

✅ SOAR

✅ Analytics Rules

✅ Threat Hunting

✅ Incident Management

Purpose:

Security Monitoring.

---

# 📊 Sign-In Analytics

Analyze:

✅ Login Activity

✅ Authentication Methods

✅ Geographic Access

✅ Device Information

✅ Risk Events

Purpose:

Detect authentication threats.

---

# 🛡 Risk-Based Monitoring

Monitor:

✅ Risky Users

✅ Risky Sign-Ins

✅ Credential Exposure

✅ Threat Intelligence Signals

Purpose:

Prioritize investigations.

---

# 🔍 Threat Hunting

Search for:

✅ Password Spray

✅ MFA Abuse

✅ Impossible Travel

✅ Suspicious Guest Activity

Purpose:

Identify unknown threats.

---

# ⚡ Security Incident Response

Response includes:

✅ Investigation

✅ Containment

✅ Remediation

✅ Reporting

Purpose:

Reduce attacker impact.

---

# 👔 Executive Reporting

Provide:

✅ Threat Trends

✅ Risk Metrics

✅ Governance Status

✅ Identity Security Posture

Purpose:

Support strategic decisions.

---

# 🏗 Identity Monitoring Framework

```mermaid
mindmap
  root((Identity Monitoring))
    Sign-In Logs
    Audit Logs
    Identity Protection
    Sentinel
    Analytics
    Threat Hunting
    Incidents
    Dashboards
```

---

# 🎯 Lab Name

Entra ID + Sentinel Monitoring

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P2

✅ Microsoft Sentinel

✅ Microsoft 365 E5 Trial

✅ Log Analytics Workspace

---

## Cloud Requirements

✅ Microsoft Entra ID

✅ Microsoft Sentinel

✅ Identity Protection

✅ Conditional Access

✅ Test Users

---

## Previous Labs

✅ Lab 01 through Lab 30 Completed

---

## Permissions

Required:

```text
Global Administrator

Security Administrator

Security Reader

Sentinel Contributor
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Sentinel Trial

✅ Developer Tenant

✅ Short Data Retention

✅ Limited Log Sources

✅ Test Users Only

Avoid:

❌ Large Data Ingestion

❌ Long Retention Periods

❌ Production Data Sources

Expected Cost:

```text
₹0 – Minimal
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Phase 1 – Sentinel Deployment

---

# Step 1 – Create Log Analytics Workspace

Navigate:

```text
Azure Portal

↓

Log Analytics Workspace
```

Create:

```text
Entra-Monitoring-LAW
```

Expected Result:

Workspace Available.

---

# Step 2 – Enable Microsoft Sentinel

Navigate:

```text
Microsoft Sentinel

↓

Create
```

Expected Result:

Sentinel Activated.

---

# Step 3 – Review Data Connectors

Navigate:

```text
Sentinel

↓

Data Connectors
```

Expected Result:

Connector Catalog Visible.

---

# Phase 2 – Entra Integration

---

# Step 4 – Configure Entra ID Connector

Enable:

✅ Sign-In Logs

✅ Audit Logs

✅ Provisioning Logs

Expected Result:

Identity Data Connected.

---

# Step 5 – Configure Identity Protection Connector

Enable:

✅ Risk Detections

✅ Risky Users

Expected Result:

Risk Telemetry Available.

---

# Step 6 – Validate Data Collection

Open:

```text
Logs
```

Expected Result:

Events Visible.

---

# Phase 3 – Analytics & Detection

---

# Step 7 – Create Failed Login Detection

Monitor:

✅ Failed Authentication Activity

Expected Result:

Detection Rule Created.

---

# Step 8 – Create Risky User Detection

Monitor:

✅ High-Risk Users

Expected Result:

Analytics Rule Active.

---

# Step 9 – Create Privileged User Monitoring

Monitor:

✅ PIM Activations

✅ Admin Sign-Ins

Expected Result:

Privileged Monitoring Enabled.

---

# Phase 4 – Threat Hunting

---

# Step 10 – Execute Login Hunt

Search:

✅ Failed Logins

✅ Risk Events

✅ Geographical Anomalies

Expected Result:

Identity Hunt Performed.

---

# Step 11 – Investigate Risky Users

Review:

✅ User Timeline

✅ Sign-In History

✅ Risk Detections

Expected Result:

Threat Context Built.

---

# Step 12 – Review Conditional Access Activity

Analyze:

✅ MFA Challenges

✅ Policy Results

✅ Policy Failures

Expected Result:

Policy Visibility Available.

---

# Phase 5 – Visualization & Response

---

# Step 13 – Create Identity Workbook

Include:

✅ Sign-In Trends

✅ Risky Users

✅ Conditional Access Activity

✅ Incident Trends

Expected Result:

Dashboard Created.

---

# Step 14 – Create Response Playbook

Define:

✅ Investigation

✅ Escalation

✅ Containment

Expected Result:

Playbook Created.

---

# Step 15 – Build Executive Monitoring Dashboard

Include:

✅ Security KPIs

✅ Identity Risks

✅ Governance Metrics

✅ Threat Trends

Expected Result:

Executive Report Ready.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes AuditLog.Read.All,IdentityRiskyUser.Read.All
```

---

## Review Sign-In Logs

```powershell
Get-MgAuditLogSignIn `
-Top 100
```

---

## Review Risky Users

```powershell
Get-MgRiskyUser
```

---

## Review Risk Detections

```powershell
Get-MgRiskDetection
```

---

## Review Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit `
-Top 100
```

---

## Review Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## Review Role Assignments

```powershell
Get-MgRoleManagementDirectoryRoleAssignment
```

---

## Export Risky Users

```powershell
Get-MgRiskyUser |
Export-Csv Sentinel-RiskyUsers.csv
```

---

## Export Risk Detections

```powershell
Get-MgRiskDetection |
Export-Csv Sentinel-RiskDetections.csv
```

---

## Export Sign-Ins

```powershell
Get-MgAuditLogSignIn |
Export-Csv Sentinel-SignIns.csv
```

---

## Export Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit |
Export-Csv Sentinel-AuditLogs.csv
```

---

# 🎨 Entra To Sentinel Data Flow

```mermaid
flowchart LR

A["Microsoft Entra ID"]

--> B["Sign-In Logs"]

A

--> C["Audit Logs"]

A

--> D["Identity Protection"]

B

--> E["Microsoft Sentinel"]

C

--> E

D

--> E

E

--> F["Incidents"]

E

--> G["Threat Hunting"]

E

--> H["Dashboards"]
```

---

# 🎨 Identity Threat Investigation Workflow

```mermaid
flowchart TD

A["Alert"]

--> B["Investigation"]

--> C["User Timeline"]

--> D["Risk Analysis"]

--> E["Containment"]

--> F["Remediation"]
```

---

# 🎨 Executive Identity Monitoring Dashboard

```mermaid
flowchart LR

A["Authentication Health"]

--> E["Executive Dashboard"]

B["Risky Users"]

--> E

C["Incidents"]

--> E

D["Governance Status"]

--> E

E

--> F["Leadership Visibility"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement end-to-end Entra ID monitoring using Microsoft Sentinel.

---

### Deploy

✅ Sentinel

✅ Entra Connectors

✅ Analytics Rules

✅ Threat Hunting Queries

✅ Identity Workbooks

✅ Response Playbooks

✅ Executive Dashboard

Expected Result:

Identity Monitoring Platform Operational.

---

# ✅ Validation

---

## Validation 1

Sentinel Workspace Created

Expected:

```text
PASS
```

---

## Validation 2

Entra Data Connected

Expected:

```text
PASS
```

---

## Validation 3

Analytics Rules Created

Expected:

```text
PASS
```

---

## Validation 4

Threat Hunting Completed

Expected:

```text
PASS
```

---

## Validation 5

Executive Dashboard Created

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab31-01-LogAnalyticsWorkspace.png

Lab31-02-SentinelDeployment.png

Lab31-03-EntraConnector.png

Lab31-04-IdentityProtectionConnector.png

Lab31-05-SignInLogs.png

Lab31-06-RiskyUsers.png

Lab31-07-AnalyticsRules.png

Lab31-08-ThreatHunting.png

Lab31-09-IncidentInvestigation.png

Lab31-10-IdentityWorkbook.png

Lab31-11-ExecutiveDashboard.png

Lab31-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-31-EntraID-Sentinel-Monitoring

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

No Logs Visible In Sentinel

Cause:

Data Connector Not Configured

Resolution:

Verify Connector Status And Permissions.

---

## Issue

Identity Protection Data Missing

Cause:

Entra ID P2 Not Assigned

Resolution:

Verify Licensing.

---

## Issue

Workbook Shows No Data

Cause:

Insufficient Log Collection

Resolution:

Generate Authentication Activity.

---

## Issue

Analytics Rules Not Triggering

Cause:

Rule Conditions Too Restrictive

Resolution:

Adjust Detection Logic.

---

## Issue

High Log Costs

Cause:

Excessive Ingestion

Resolution:

Use Limited Data Sources And Retention Policies.

---

# 🏆 Lessons Learned

✅ Identity telemetry is one of the most valuable security data sources

✅ Sentinel centralizes identity visibility

✅ Risk-based monitoring improves prioritization

✅ Threat hunting discovers hidden attacks

✅ Analytics rules automate detections

✅ Executive dashboards improve governance visibility

✅ Zero Trust depends on identity visibility

✅ Entra ID and Sentinel together form the foundation of modern Identity Security Operations

✅ Identity monitoring expertise is a critical capability for architects, evangelists, and public speakers

---

# 📚 Further Learning Resources

## Microsoft Learn

### Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

### Entra Monitoring & Health

https://learn.microsoft.com/entra/identity/monitoring-health/

### Identity Protection

https://learn.microsoft.com/entra/id-protection/

### Sentinel Data Connectors

https://learn.microsoft.com/azure/sentinel/connect-data-sources

### Threat Hunting

https://learn.microsoft.com/azure/sentinel/hunting

### KQL Fundamentals

https://learn.microsoft.com/azure/data-explorer/kusto/query/

### Zero Trust Identity

https://learn.microsoft.com/security/zero-trust/identity

---

# ✅ Lab Completion Checklist

- [ ] Sentinel Workspace Created
- [ ] Entra Data Connectors Configured
- [ ] Identity Protection Connected
- [ ] Sign-In Monitoring Enabled
- [ ] Analytics Rules Created
- [ ] Threat Hunting Performed
- [ ] Workbook Built
- [ ] Response Playbook Created
- [ ] Executive Dashboard Built
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Completed

---

# 🚀 Next Advanced Architect Add-On Lab

## Lab 32 – Entra ID Attack Simulation & Purple Team Exercise

Topics:

✅ Identity Attack Simulation

✅ Password Spray Analysis

✅ MFA Fatigue Detection

✅ AITM (Adversary-in-the-Middle) Awareness

✅ Identity Threat Validation

✅ Purple Team Methodology

✅ Detection Engineering

✅ Security Control Effectiveness Validation
