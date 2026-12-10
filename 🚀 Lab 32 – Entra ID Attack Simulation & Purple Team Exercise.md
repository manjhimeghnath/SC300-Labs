# 🚀 Lab 32 – Entra ID Attack Simulation & Purple Team Exercise
## 🛡 Validating Identity Security Controls Through Controlled Adversary Simulation and Defensive Collaboration

> *"The goal of security is not to deploy controls. The goal is to verify that controls actually detect, prevent, and respond to real-world attacks. Purple Teaming bridges the gap between attackers and defenders."*

---

# 📋 Executive Summary

This advanced architect-level lab focuses on Identity Attack Simulation, Purple Team Methodology, Detection Engineering, Security Validation, and Identity-Centric Adversary Emulation using Microsoft Entra ID, Microsoft Sentinel, Identity Protection, and Conditional Access.

You will gain hands-on experience implementing:

✅ Identity Attack Simulation

✅ Password Spray Analysis

✅ MFA Fatigue Detection

✅ AITM (Adversary-in-the-Middle) Awareness

✅ Identity Threat Validation

✅ Purple Team Methodology

✅ Detection Engineering

✅ Security Control Effectiveness Validation

This lab introduces controlled defensive exercises designed to validate the effectiveness of existing identity security controls without creating production risk.

By the end of this lab, you will understand how world-class organizations continuously validate:

✅ Identity Security Controls

✅ Detection Rules

✅ Monitoring Systems

✅ Response Procedures

✅ Analyst Readiness

✅ Zero Trust Resilience

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-200 Security Operations Analyst

✅ SC-100 Cybersecurity Architect

✅ Threat Hunter

✅ Security Operations Manager

✅ Microsoft Security Evangelist

✅ Public Speaker & Conference Presenter

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Purple Team Methodology

✅ Analyze Identity Attack Patterns

✅ Detect Password Spray Behaviors

✅ Identify MFA Fatigue Indicators

✅ Understand AITM Attack Concepts

✅ Validate Identity Detection Rules

✅ Measure Security Control Effectiveness

✅ Build Identity Threat Simulations

✅ Improve Threat-Informed Defense

✅ Present Security Validation Results

---

# 🎨 Purple Team Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Purple Team Purple | #5C2D91 | Attack & Defense Collaboration |
| 🟢 Defense Green | #107C10 | Successful Protection |
| 🟠 Detection Orange | #FFB900 | Monitoring & Validation |
| 🔴 Adversary Red | #D13438 | Threat Simulation |
| 🌊 Analytics Cyan | #06B6D4 | Visibility & Metrics |
| ⚫ Dark Background | #0F172A | Security Operations Theme |
| 🌌 Validation Workspace | #1E293B | Purple Team Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║      ENTRA ID ATTACK SIMULATION & PURPLE TEAM EXERCISE LAB     ║
║                                                                    ║
║      Simulate → Detect → Validate → Improve → Secure           ║
║                                                                    ║
║      Building Identity-Centric Security Validation Programs    ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Purple Teaming Matters

Traditional approaches often separate:

✅ Red Teams

✅ Blue Teams

✅ Security Operations

✅ Architecture Teams

As a result:

❌ Controls May Exist But Not Work

❌ Alerts May Never Fire

❌ Analysts May Miss Attacks

❌ Blind Spots Remain Unknown

Purple Teaming combines:

```text
Attack Knowledge

+

Defensive Validation

=

Improved Security Resilience
```

---

# 🌍 Enterprise Business Scenario

A multinational financial institution wants to validate:

✅ Identity Protection

✅ Conditional Access

✅ MFA Enforcement

✅ Privileged Access Controls

✅ Sentinel Detection Rules

✅ Incident Response Processes

Leadership requires evidence that security investments actually reduce risk.

A Purple Team exercise is initiated to validate the effectiveness of the entire Identity Security Program.

---

# 🏗 Purple Team Architecture

```mermaid
flowchart LR

A["🔴 Threat Simulation"]

--> B["☁️ Microsoft Entra ID"]

B

--> C["📊 Identity Protection"]

C

--> D["🚨 Sentinel Detection"]

D

--> E["🔵 Security Analysts"]

E

--> F["✅ Validation Results"]
```

---

# 📖 Core Concepts

---

# 🛡 Identity Attack Simulation

Purpose:

Safely model identity-focused attack behaviors.

Examples:

✅ Credential Exposure Scenarios

✅ Suspicious Logon Patterns

✅ Administrative Abuse Scenarios

✅ Risk-Based Access Events

---

# 🎯 Password Spray Analysis

Characteristics:

✅ One Password

✅ Multiple Accounts

✅ Broad Authentication Attempts

Purpose:

Understand common credential attacks.

---

# 📱 MFA Fatigue Detection

Indicators:

✅ Multiple Authentication Requests

✅ User Prompt Bombardment

✅ Repeated Approval Attempts

Purpose:

Detect authentication abuse.

---

# 🎭 AITM Awareness

Adversary-In-The-Middle attacks attempt:

✅ Session Theft

✅ Token Abuse

✅ Authentication Interception

Purpose:

Understand modern identity threats.

---

# ✅ Identity Threat Validation

Validate:

✅ Alerts

✅ Detection Logic

✅ Policies

✅ Monitoring

Purpose:

Measure control effectiveness.

---

# 🟣 Purple Team Methodology

Combines:

✅ Attacker Tactics

✅ Defender Capabilities

✅ Shared Learning

Purpose:

Improve organizational resilience.

---

# ⚙ Detection Engineering

Create:

✅ Sentinel Analytics Rules

✅ Hunting Queries

✅ Detection Logic

✅ Correlation Rules

Purpose:

Improve visibility.

---

# 📊 Security Control Effectiveness Validation

Measure:

✅ Detection Rate

✅ Alert Accuracy

✅ Response Time

✅ Coverage

Purpose:

Improve security maturity.

---

# 🏗 Purple Team Validation Framework

```mermaid
mindmap
  root((Purple Team))
    Attack Simulation
    Detection Validation
    Sentinel Analytics
    Conditional Access
    Identity Protection
    Threat Hunting
    Incident Response
    Metrics
```

---

# 🎯 Lab Name

Entra ID Attack Simulation & Purple Team Exercise

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P2

✅ Microsoft Sentinel

✅ Microsoft 365 E5 Trial

✅ Identity Protection

---

## Cloud Requirements

✅ Test Users

✅ Conditional Access

✅ PIM

✅ Sentinel

✅ Log Analytics Workspace

✅ Identity Protection

---

## Previous Labs

✅ Lab 01 through Lab 31 Completed

---

## Permissions

Required:

```text
Global Administrator

Security Administrator

Security Operator

Security Reader

Sentinel Contributor
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Test Accounts

✅ Developer Tenant

✅ Sentinel Trial

✅ Existing Entra Lab Environment

✅ Lab-Based Simulations

Avoid:

❌ Production User Testing

❌ Real Attack Campaigns

❌ External Penetration Platforms

Expected Cost:

```text
₹0 – Minimal
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Phase 1 – Purple Team Planning

---

# Step 1 – Define Exercise Objectives

Validate:

✅ Identity Detection

✅ Conditional Access

✅ MFA Controls

✅ Incident Response

Expected Result:

Purple Team Charter Created.

---

# Step 2 – Identify Security Controls

Document:

✅ Identity Protection

✅ Conditional Access

✅ PIM

✅ Sentinel Analytics

Expected Result:

Control Inventory Created.

---

# Step 3 – Define Detection Requirements

Review:

✅ Existing Alerts

✅ Existing Rules

✅ Existing Dashboards

Expected Result:

Detection Baseline Established.

---

# Phase 2 – Password Spray Validation

---

# Step 4 – Review Password Spray Scenarios

Study:

✅ Authentication Failures

✅ Large Account Impacts

Expected Result:

Threat Pattern Understood.

---

# Step 5 – Create Detection Query

Monitor:

✅ Repeated Failed Sign-Ins

✅ Authentication Trends

Expected Result:

Detection Query Created.

---

# Step 6 – Validate Sentinel Visibility

Review:

✅ Failed Logins

✅ User Impact

✅ IP Activity

Expected Result:

Monitoring Verified.

---

# Phase 3 – MFA Fatigue Validation

---

# Step 7 – Review MFA Abuse Indicators

Review:

✅ Excessive MFA Challenges

✅ Authentication Prompt Trends

Expected Result:

Risk Profile Created.

---

# Step 8 – Create MFA Monitoring Workbook

Display:

✅ MFA Requests

✅ User Activity

✅ Alert Trends

Expected Result:

MFA Dashboard Created.

---

# Step 9 – Validate Incident Workflow

Review:

✅ Analyst Notifications

✅ Escalation Process

Expected Result:

Response Process Verified.

---

# Phase 4 – AITM Awareness Exercise

---

# Step 10 – Review AITM Kill Chain

Study:

✅ Credential Capture

✅ Session Abuse

✅ Token Theft Concepts

Expected Result:

Attack Understanding Improved.

---

# Step 11 – Map Defensive Controls

Review:

✅ Phishing Resistant MFA

✅ Conditional Access

✅ Device Trust

Expected Result:

Control Mapping Created.

---

# Step 12 – Analyze Detection Coverage

Review:

✅ Log Sources

✅ Alerts

✅ Threat Visibility

Expected Result:

Coverage Assessment Completed.

---

# Phase 5 – Detection Engineering

---

# Step 13 – Create Identity Detection Pack

Build:

✅ Password Spray Rule

✅ Risky User Rule

✅ Privileged Access Rule

Expected Result:

Identity Detections Operational.

---

# Step 14 – Create Purple Team Report

Document:

✅ Findings

✅ Gaps

✅ Improvements

✅ Recommendations

Expected Result:

Validation Report Created.

---

# Step 15 – Conduct Executive Briefing

Present:

✅ Security Effectiveness

✅ Detection Coverage

✅ Risk Reduction

✅ Next Steps

Expected Result:

Leadership Review Completed.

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

## Review Failed Authentication Activity

```powershell
Get-MgAuditLogSignIn |
Where-Object {$_.Status.ErrorCode -ne 0}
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

## Review Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## Review PIM Eligible Roles

```powershell
Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance
```

---

## Export Risk Detections

```powershell
Get-MgRiskDetection |
Export-Csv PurpleTeamRiskDetections.csv
```

---

## Export Authentication Events

```powershell
Get-MgAuditLogSignIn |
Export-Csv PurpleTeamSignInActivity.csv
```

---

## Export Risky Users

```powershell
Get-MgRiskyUser |
Export-Csv PurpleTeamRiskyUsers.csv
```

---

# 🎨 Purple Team Validation Workflow

```mermaid
flowchart LR

A["Threat Scenario"]

--> B["Control Validation"]

--> C["Detection Analysis"]

--> D["Response Testing"]

--> E["Findings"]

--> F["Security Improvement"]
```

---

# 🎨 Identity Threat Validation Model

```mermaid
flowchart TD

A["Identity Event"]

--> B["Monitoring"]

--> C["Detection"]

--> D["Alert"]

--> E["Investigation"]

--> F["Response"]
```

---

# 🎨 Security Effectiveness Dashboard

```mermaid
flowchart LR

A["Detection Coverage"]

--> E["Validation Dashboard"]

B["Risk Visibility"]

--> E

C["Response Metrics"]

--> E

D["Control Health"]

--> E

E

--> F["Security Leadership"]
```

---

# 🧪 Hands-On Exercise

## Objective

Validate identity security controls through structured Purple Team exercises.

---

### Deliverables

✅ Purple Team Charter

✅ Detection Queries

✅ MFA Monitoring Dashboard

✅ Validation Results

✅ Control Coverage Assessment

✅ Purple Team Report

✅ Executive Briefing

Expected Result:

Identity Security Validation Program Operational.

---

# ✅ Validation

---

## Validation 1

Purple Team Charter Created

Expected:

```text
PASS
```

---

## Validation 2

Password Spray Detection Validated

Expected:

```text
PASS
```

---

## Validation 3

MFA Fatigue Monitoring Created

Expected:

```text
PASS
```

---

## Validation 4

Detection Coverage Assessed

Expected:

```text
PASS
```

---

## Validation 5

Executive Briefing Completed

Expected:

```text
PASS
```

---

## Validation 6

Security Improvement Plan Created

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab32-01-PurpleTeamCharter.png

Lab32-02-ControlInventory.png

Lab32-03-PasswordSprayAnalysis.png

Lab32-04-FailedSignInMonitoring.png

Lab32-05-MFAFatigueDashboard.png

Lab32-06-IncidentWorkflow.png

Lab32-07-AITMAwarenessModel.png

Lab32-08-ControlMapping.png

Lab32-09-DetectionEngineering.png

Lab32-10-ValidationReport.png

Lab32-11-ExecutiveBriefing.png

Lab32-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-32-EntraID-Purple-Team

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Detection Rules Not Triggering

Cause:

Insufficient Log Coverage

Resolution:

Verify Connector Configuration And Data Collection.

---

## Issue

Purple Team Results Inconclusive

Cause:

Undefined Success Criteria

Resolution:

Define Measurable Detection And Response Outcomes.

---

## Issue

Sentinel Dashboard Empty

Cause:

No Simulated Activity

Resolution:

Generate Test Identity Events.

---

## Issue

MFA Metrics Missing

Cause:

Incomplete Authentication Logs

Resolution:

Review Sign-In Log Collection.

---

## Issue

Leadership Does Not Understand Findings

Cause:

Overly Technical Language

Resolution:

Translate Technical Results Into Business Risk.

---

# 🏆 Lessons Learned

✅ Purple Teaming validates security effectiveness

✅ Identity attacks should be continuously monitored

✅ Detection engineering improves visibility

✅ Conditional Access must be continuously validated

✅ Identity Protection provides critical detection signals

✅ Executive reporting is essential for security improvement

✅ Security controls require ongoing testing

✅ Identity-centric Purple Team exercises strengthen Zero Trust programs

✅ Effective architects validate controls rather than assume they work

---

# 📚 Further Learning Resources

## Microsoft Learn

### Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

### Identity Protection

https://learn.microsoft.com/entra/id-protection/

### Conditional Access

https://learn.microsoft.com/entra/identity/conditional-access/

### Zero Trust Identity

https://learn.microsoft.com/security/zero-trust/identity

### Microsoft Security Operations

https://learn.microsoft.com/security/operations/

### Threat Hunting

https://learn.microsoft.com/azure/sentinel/hunting

### Identity Monitoring & Health

https://learn.microsoft.com/entra/identity/monitoring-health/

---

# ✅ Lab Completion Checklist

- [ ] Purple Team Charter Created
- [ ] Control Inventory Completed
- [ ] Password Spray Analysis Performed
- [ ] MFA Fatigue Monitoring Built
- [ ] AITM Awareness Exercise Completed
- [ ] Detection Engineering Completed
- [ ] Validation Report Created
- [ ] Executive Briefing Delivered
- [ ] Improvement Plan Documented
- [ ] Screenshots Captured
- [ ] Documentation Completed

---

# 🚀 Next Advanced Architect Add-On Lab

## Lab 33 – Zero Trust Center of Excellence (ZTCoE) for Identity

Topics:

✅ Zero Trust Operating Model

✅ Identity Security Governance Board

✅ Executive Steering Committee

✅ Zero Trust Maturity Assessment

✅ Identity Security KPIs

✅ Enterprise Adoption Framework

✅ Security Transformation Roadmap

✅ Microsoft Zero Trust Evangelism Program
