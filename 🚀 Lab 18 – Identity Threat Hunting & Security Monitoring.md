# 🚀 Lab 18 – Identity Threat Hunting & Security Monitoring
## 🔍 Proactively Hunting Identity Threats Across Microsoft Entra ID and Microsoft Sentinel

> *"Modern security teams don't wait for alerts. They continuously hunt through identity telemetry, correlate signals, and uncover hidden threats before attackers achieve their objectives."*

---

# 📋 Executive Summary

This lab focuses on Identity Threat Hunting and Security Monitoring using Microsoft Entra ID, Identity Protection, Log Analytics, KQL (Kusto Query Language), and Microsoft Sentinel.

You will gain hands-on experience implementing:

✅ Entra Sign-In Logs

✅ Audit Logs

✅ Identity Protection Logs

✅ Log Analytics

✅ KQL Queries

✅ Threat Hunting

✅ Sentinel Integration

✅ Identity Security Monitoring

This lab introduces real-world SOC and Identity Threat Hunting practices used by security operations teams to identify suspicious activity, investigate identity compromise, and improve Zero Trust visibility across cloud identities.

By the end of this lab, you will understand how identity telemetry becomes actionable threat intelligence.

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-200 Security Operations Analyst

✅ SC-100 Cybersecurity Architect

✅ SOC Analyst

✅ Identity Security Engineer

✅ Threat Hunter

✅ Microsoft Security Evangelist

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Investigate Entra Sign-In Logs

✅ Analyze Audit Logs

✅ Review Identity Protection Events

✅ Configure Log Analytics

✅ Create KQL Hunting Queries

✅ Build Identity Threat Hunting Workflows

✅ Integrate Entra Logs with Sentinel

✅ Investigate Identity Threats

✅ Design Identity Monitoring Strategies

---

# 🎨 Identity Threat Hunting Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Security Platform |
| 🟣 Threat Hunting Purple | #5C2D91 | Threat Investigation |
| 🟢 Detection Green | #107C10 | Successful Detection |
| 🟠 Investigation Orange | #FFB900 | Threat Analysis |
| 🔴 Threat Red | #D13438 | Adversary Activity |
| 🌊 Analytics Cyan | #06B6D4 | Log Analytics |
| ⚫ Dark Background | #0F172A | SOC Theme |
| 🌌 Hunting Workspace | #1E293B | Security Monitoring Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║       IDENTITY THREAT HUNTING & SECURITY MONITORING LAB         ║
║                                                                    ║
║     Collect → Analyze → Hunt → Investigate → Defend             ║
║                                                                    ║
║         Building Modern Cloud Identity Visibility               ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Identity Threat Hunting Matters

Traditional security relied upon:

✅ Reactive Alerts

✅ Incident Response

✅ Signature-Based Detection

Modern attacks require:

✅ Behavioral Analysis

✅ Identity Monitoring

✅ Threat Hunting

✅ Proactive Investigation

✅ Telemetry Correlation

Threat actors frequently exploit:

✅ Password Reuse

✅ Identity Misconfigurations

✅ Stolen Credentials

✅ Legacy Authentication

✅ Dormant Accounts

Organizations must continuously hunt for:

```text
Suspicious Sign-Ins

Risky Users

Credential Abuse

Privilege Escalation

Identity Anomalies
```

---

# 🌍 Enterprise Business Scenario

A multinational organization operates:

✅ Microsoft 365

✅ Microsoft Entra ID

✅ Microsoft Sentinel

✅ Remote Workforce

✅ Hybrid Identity

Security leadership requires:

✅ Continuous Identity Monitoring

✅ Threat Detection

✅ Sign-In Analysis

✅ Privileged Account Monitoring

✅ Identity Threat Hunting

The SOC team uses identity telemetry as a primary detection source.

---

# 🏗 Identity Security Monitoring Architecture

```mermaid
flowchart LR

A["👤 Users"]

--> B["☁️ Microsoft Entra ID"]

B

--> C["📋 Sign-In Logs"]

B

--> D["📋 Audit Logs"]

B

--> E["🛡 Identity Protection"]

C

--> F["📊 Log Analytics"]

D

--> F

E

--> F

F

--> G["🎯 Threat Hunting"]

G

--> H["🚨 Microsoft Sentinel"]
```

---

# 📖 Core Concepts

---

# 📋 Entra Sign-In Logs

Sign-In Logs contain:

✅ Authentication Events

✅ MFA Activity

✅ Device Information

✅ Location Data

✅ Risk Information

Purpose:

Analyze user authentication activity.

---

# 📜 Audit Logs

Audit Logs record:

✅ User Changes

✅ Group Changes

✅ Role Assignments

✅ Application Modifications

✅ Administrative Activity

Purpose:

Monitor identity-related modifications.

---

# 🛡 Identity Protection Logs

Provide:

✅ Risky Users

✅ Risk Detections

✅ Risky Sign-Ins

✅ Threat Intelligence Signals

Purpose:

Identify identity compromise indicators.

---

# 📊 Log Analytics

Log Analytics provides:

✅ Centralized Logging

✅ Query Capabilities

✅ Correlation

✅ Data Exploration

Purpose:

Enable Security Analytics.

---

# 🔍 KQL Queries

Kusto Query Language (KQL) enables:

✅ Searching

✅ Filtering

✅ Correlation

✅ Investigation

Purpose:

Threat Hunting and Security Analysis.

---

# 🎯 Threat Hunting

Threat Hunting involves:

✅ Hypothesis Creation

✅ Log Analysis

✅ Behavior Investigation

✅ Threat Discovery

Purpose:

Identify hidden attacks.

---

# 🚨 Sentinel Integration

Microsoft Sentinel enables:

✅ Centralized Monitoring

✅ Threat Correlation

✅ Analytics Rules

✅ Incident Creation

Purpose:

Enterprise Security Operations.

---

# 🛡 Identity Security Monitoring

Monitoring includes:

✅ Risk Signals

✅ Authentication Activity

✅ Role Activity

✅ Access Changes

✅ Threat Indicators

Purpose:

Continuous Visibility.

---

# 🏗 Identity Telemetry Sources

```mermaid
mindmap
  root((Identity Monitoring))
    Sign-In Logs
    Audit Logs
    Risk Detections
    Conditional Access
    User Risk
    Sentinel
    Log Analytics
    Threat Hunting
```

---

# 🎯 Lab Name

Identity Threat Hunting & Security Monitoring

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P2

✅ Microsoft Sentinel Trial

✅ Microsoft 365 E5 Trial

---

## Cloud Requirements

✅ Microsoft Entra ID

✅ Log Analytics Workspace

✅ Identity Protection

✅ Microsoft Sentinel

✅ Test Users

---

## Previous Labs

✅ Lab 01 through Lab 17 Completed

---

## Required Permissions

```text
Global Administrator

Security Administrator

Security Reader

Log Analytics Contributor

Sentinel Contributor
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft Sentinel Free Trial

✅ Small Log Analytics Workspace

✅ Existing Developer Tenant

✅ Short Data Retention

✅ Test Data Only

Avoid:

❌ Large Data Ingestion

❌ Production Data Sources

❌ Excessive Retention Periods

Expected Cost:

```text
₹0 - Minimal
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Entra Sign-In Logs

Navigate:

```text
Entra Admin Center

↓

Monitoring

↓

Sign-In Logs
```

Expected Result:

Authentication Activity Visible.

---

# Step 2 – Review User Authentication Activity

Analyze:

✅ User

✅ Location

✅ Application

✅ Device

✅ Authentication Method

Expected Result:

Authentication Patterns Understood.

---

# Step 3 – Review Audit Logs

Navigate:

```text
Monitoring

↓

Audit Logs
```

Expected Result:

Administrative Changes Visible.

---

# Step 4 – Review Identity Protection Logs

Navigate:

```text
Protection

↓

Identity Protection
```

Expected Result:

Risk Detections Visible.

---

# Step 5 – Review Risky Users

Analyze:

✅ User Risk

✅ Detection History

✅ Remediation Status

Expected Result:

Risk Visibility Achieved.

---

# Step 6 – Deploy Log Analytics Workspace

Navigate:

```text
Azure Portal

↓

Log Analytics Workspace
```

Create:

```text
IdentityThreatHunting-LAW
```

Expected Result:

Workspace Deployed.

---

# Step 7 – Configure Microsoft Sentinel

Navigate:

```text
Microsoft Sentinel

↓

Create
```

Bind:

```text
IdentityThreatHunting-LAW
```

Expected Result:

Sentinel Enabled.

---

# Step 8 – Configure Entra ID Connector

Navigate:

```text
Sentinel

↓

Data Connectors

↓

Microsoft Entra ID
```

Enable:

✅ Sign-In Logs

✅ Audit Logs

✅ Provisioning Logs

Expected Result:

Data Ingestion Configured.

---

# Step 9 – Validate Data Ingestion

Open:

```text
Logs
```

Expected Result:

Identity Events Available.

---

# Step 10 – Execute First KQL Query

Run:

```kusto
SigninLogs
| take 10
```

Expected Result:

Sign-In Events Returned.

---

# Step 11 – Hunt Failed Sign-Ins

Run:

```kusto
SigninLogs
| where ResultType != 0
```

Expected Result:

Failed Authentication Events Visible.

---

# Step 12 – Investigate Privileged Activity

Run:

```kusto
AuditLogs
| where OperationName contains "role"
```

Expected Result:

Role Assignments Visible.

---

# Step 13 – Investigate Risk Events

Run:

```kusto
SigninLogs
| where RiskLevelDuringSignIn != "none"
```

Expected Result:

Identity Risks Visible.

---

# Step 14 – Create Threat Hunting Workbook

Include:

✅ Sign-In Trends

✅ Risky Users

✅ Failed Logins

✅ Administrative Activity

Expected Result:

Monitoring Dashboard Available.

---

# Step 15 – Build Identity Threat Monitoring Playbook

Document:

✅ Data Sources

✅ Queries

✅ Escalation Process

✅ Investigation Workflow

Expected Result:

Threat Hunting Methodology Established.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes AuditLog.Read.All,Directory.Read.All
```

---

## Review Sign-In Logs

```powershell
Get-MgAuditLogSignIn `
-Top 100
```

---

## Review Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit `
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

## Review User Properties

```powershell
Get-MgUser
```

---

## Export Sign-In Activity

```powershell
Get-MgAuditLogSignIn |
Export-Csv SignInLogs.csv
```

---

## Export Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit |
Export-Csv AuditLogs.csv
```

---

## Export Risk Detections

```powershell
Get-MgRiskDetection |
Export-Csv RiskDetections.csv
```

---

## Export Risky Users

```powershell
Get-MgRiskyUser |
Export-Csv RiskyUsers.csv
```

---

## Review Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

# 🎨 Identity Threat Hunting Workflow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant Sentinel
participant ThreatHunter

User->>EntraID: Authentication

EntraID->>Sentinel: Telemetry

Sentinel->>ThreatHunter: Visibility

ThreatHunter->>Sentinel: KQL Search

Sentinel-->>ThreatHunter: Findings
```

---

# 🎨 Log Analytics Pipeline

```mermaid
flowchart LR

A["Sign-In Logs"]

--> D["Log Analytics"]

B["Audit Logs"]

--> D

C["Identity Protection Logs"]

--> D

D

--> E["KQL"]

--> F["Threat Hunting"]

--> G["Sentinel Incidents"]
```

---

# 🎨 Identity Investigation Lifecycle

```mermaid
flowchart TD

A["Collect Logs"]

--> B["Analyze Events"]

--> C["Investigate Risk"]

--> D["Correlate Evidence"]

--> E["Determine Impact"]

--> F["Respond"]
```

---

# 🧪 Hands-On Exercise

## Objective

Build a complete identity monitoring capability.

---

### Deploy

✅ Sign-In Monitoring

✅ Audit Monitoring

✅ Risk Monitoring

✅ Log Analytics

✅ Sentinel Integration

✅ KQL Queries

✅ Threat Hunting Dashboard

✅ Monitoring Runbook

Expected Result:

Identity Threat Hunting Program Operational.

---

# ✅ Validation

---

## Validation 1

Sign-In Logs Reviewed

Expected:

```text
PASS
```

---

## Validation 2

Audit Logs Reviewed

Expected:

```text
PASS
```

---

## Validation 3

Identity Protection Logs Reviewed

Expected:

```text
PASS
```

---

## Validation 4

Sentinel Integrated

Expected:

```text
PASS
```

---

## Validation 5

KQL Hunting Completed

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab18-01-SignInLogs.png

Lab18-02-AuthenticationAnalysis.png

Lab18-03-AuditLogs.png

Lab18-04-IdentityProtectionLogs.png

Lab18-05-RiskyUsers.png

Lab18-06-LogAnalyticsWorkspace.png

Lab18-07-SentinelDeployment.png

Lab18-08-DataConnector.png

Lab18-09-KQLQueryResults.png

Lab18-10-ThreatHuntingDashboard.png

Lab18-11-InvestigationWorkflow.png

Lab18-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-18-Identity-Threat-Hunting

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

No Sign-In Logs Available

Cause:

Insufficient Log Data

Resolution:

Generate User Authentication Activity.

---

## Issue

Sentinel Data Missing

Cause:

Connector Configuration Issue

Resolution:

Verify Data Connector Status.

---

## Issue

KQL Returns No Results

Cause:

Incorrect Table Name

Resolution:

Verify Available Log Tables.

---

## Issue

Risky Users Not Visible

Cause:

No Existing Risk Events

Resolution:

Review Identity Protection Licensing.

---

## Issue

Log Analytics Workspace Empty

Cause:

Data Ingestion Delay

Resolution:

Allow Synchronization Time.

---

# 🏆 Lessons Learned

✅ Identity telemetry is one of the most valuable security data sources

✅ Sign-In Logs reveal authentication behavior

✅ Audit Logs show administrative actions

✅ Identity Protection provides threat intelligence

✅ KQL enables advanced threat hunting

✅ Sentinel centralizes identity monitoring

✅ Threat hunting discovers risks missed by alerts

✅ Identity monitoring is a core Microsoft security capability

---

# 📚 Further Learning Resources

## Microsoft Learn

### Sign-In Logs

https://learn.microsoft.com/entra/identity/monitoring-health/concept-sign-ins

### Audit Logs

https://learn.microsoft.com/entra/identity/monitoring-health/concept-audit-logs

### Identity Protection

https://learn.microsoft.com/entra/id-protection/

### Log Analytics

https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-overview

### KQL Fundamentals

https://learn.microsoft.com/azure/data-explorer/kusto/query/

### Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

### Threat Hunting

https://learn.microsoft.com/azure/sentinel/hunting

---

# ✅ Lab Completion Checklist

- [ ] Sign-In Logs Reviewed
- [ ] Audit Logs Reviewed
- [ ] Identity Protection Logs Reviewed
- [ ] Log Analytics Workspace Created
- [ ] Sentinel Enabled
- [ ] Data Connectors Configured
- [ ] KQL Queries Executed
- [ ] Threat Hunting Completed
- [ ] Monitoring Dashboard Built
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 19 – Role-Based Access Control (RBAC) & Least Privilege Administration

Topics:

✅ Entra Built-In Roles

✅ Administrative Units

✅ Role Assignments

✅ Custom Roles

✅ Least Privilege Model

✅ Separation Of Duties

✅ Administrative Governance

✅ Enterprise RBAC Architecture
