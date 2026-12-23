# 🚀 Lab 17 – Identity Attack Detection & Adversary Simulation
## 🎯 Detecting Modern Identity Attacks Through Safe Adversary Simulation and Identity Defense Operations

> *"Modern attackers target identities before devices. The ability to detect, investigate, and respond to identity-based attacks is one of the most critical skills for security professionals."*

---

# 📋 Executive Summary

This lab focuses on Microsoft Entra ID-based Identity Attack Detection and Identity Incident Response.

You will gain hands-on experience understanding, detecting, investigating, and responding to:

✅ Password Spray Attacks

✅ Credential Stuffing

✅ MFA Fatigue Attacks

✅ Adversary-In-The-Middle (AiTM)

✅ Impossible Travel

✅ Leaked Credentials

✅ Attack Investigation

✅ Identity Incident Response

This lab emphasizes defensive detection, monitoring, investigation, and response using Microsoft Entra ID Protection, Conditional Access, Sign-In Logs, and security monitoring capabilities.

By the end of this lab, you will understand how identity attacks are detected, investigated, and remediated in enterprise environments.

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Identity Protection Engineer

✅ SOC Analyst

✅ IAM Consultant

✅ Zero Trust Architect

✅ Microsoft Security Evangelist

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Modern Identity Attack Techniques

✅ Investigate Risky Users

✅ Analyze Risky Sign-Ins

✅ Review Credential Exposure Events

✅ Detect MFA Abuse Indicators

✅ Investigate Sign-In Anomalies

✅ Respond To Identity Threats

✅ Build Identity Incident Response Processes

✅ Design Identity Threat Detection Strategies

---

# 🎨 Identity Attack Detection Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Security Platform |
| 🟣 Identity Purple | #5C2D91 | Identity Security |
| 🟢 Trust Green | #107C10 | Verified Identity |
| 🟠 Investigation Orange | #FFB900 | Threat Analysis |
| 🔴 Threat Red | #D13438 | Identity Attack Detection |
| 🌊 Analytics Cyan | #06B6D4 | Risk Intelligence |
| ⚫ Dark Background | #0F172A | SOC Theme |
| 🌌 Investigation Workspace | #1E293B | Threat Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║       IDENTITY ATTACK DETECTION & ADVERSARY SIMULATION LAB      ║
║                                                                    ║
║     Detect → Investigate → Contain → Remediate → Recover        ║
║                                                                    ║
║        Building Modern Identity Threat Defense Skills           ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Identity Attack Detection Matters

Most modern breaches begin with:

✅ Stolen Credentials

✅ Weak Authentication

✅ Session Abuse

✅ Social Engineering

✅ Authentication Fatigue

✅ Credential Exposure

Modern attackers frequently target:

```text
Identities

Before

Endpoints

Applications

Or Infrastructure
```

Organizations must be able to:

✅ Detect Threats

✅ Investigate Events

✅ Respond Quickly

✅ Prevent Lateral Movement

---

# 🌍 Enterprise Business Scenario

A multinational enterprise experiences:

✅ Large Authentication Failures

✅ Suspicious Logins

✅ Credential Exposure Alerts

✅ MFA Abuse Reports

✅ High-Risk User Detections

The security team must:

✅ Investigate

✅ Verify Risk

✅ Contain Access

✅ Perform Remediation

✅ Restore Trust

---

# 🏗 Identity Threat Defense Architecture

```mermaid
flowchart LR

A["👤 User"]

--> B["☁️ Microsoft Entra ID"]

B

--> C["🛡 Identity Protection"]

C

--> D["📊 Risk Analytics"]

D

--> E["🚨 Threat Detection"]

E

--> F["🔍 Investigation"]

F

--> G["✅ Response"]
```

---

# 📖 Core Concepts

---

# 🚨 Password Spray Attacks

Password Spray attacks attempt:

```text
One Common Password

Against

Many Accounts
```

Indicators:

✅ Multiple Failed Logins

✅ Large User Impact

✅ Authentication Anomalies

Detection Goal:

Identify abnormal authentication patterns.

---

# 🔓 Credential Stuffing

Credential Stuffing uses:

✅ Previously Exposed Credentials

✅ Automated Login Attempts

Indicators:

✅ Successful Sign-Ins

✅ Risky Authentication Events

✅ Credential Exposure Signals

Detection Goal:

Identify compromised accounts.

---

# 📱 MFA Fatigue Attacks

Attackers repeatedly trigger:

✅ MFA Requests

✅ Authentication Prompts

Indicators:

✅ Repeated MFA Challenges

✅ User Complaints

✅ Sign-In Abnormalities

Detection Goal:

Identify authentication abuse attempts.

---

# 🎭 Adversary-In-The-Middle (AiTM)

AiTM attacks attempt to:

✅ Intercept Authentication

✅ Steal Session Tokens

✅ Bypass Authentication Controls

Indicators:

✅ Session Risk

✅ Suspicious Tokens

✅ Identity Protection Alerts

Detection Goal:

Protect authentication sessions.

---

# 🌍 Impossible Travel

Occurs when:

✅ User Appears In Multiple Geographies

✅ Travel Timing Is Unrealistic

Example:

```text
India

↓

United States

↓

Minutes Later
```

Detection Goal:

Identify abnormal location activity.

---

# 🔐 Leaked Credentials

Leaked Credentials indicate:

✅ Username Exposure

✅ Password Exposure

✅ Potential Account Compromise

Detection Goal:

Force remediation immediately.

---

# 🕵️ Attack Investigation

Investigation Includes:

✅ Risk Review

✅ Sign-In Analysis

✅ Timeline Creation

✅ User Verification

✅ Access Review

---

# 🚑 Identity Incident Response

Response Activities:

✅ Session Revocation

✅ Password Reset

✅ MFA Enforcement

✅ Account Blocking

✅ Risk Remediation

---

# 🏗 Identity Attack Lifecycle

```mermaid
mindmap
  root((Identity Attack))
    Password Spray
    Credential Stuffing
    MFA Fatigue
    AiTM
    Impossible Travel
    Leaked Credentials
    Investigation
    Remediation
```

---

# 🎯 Lab Name

Identity Attack Detection & Adversary Simulation

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P2

✅ Microsoft 365 E5 Trial

---

## Cloud Requirements

✅ Identity Protection Enabled

✅ Conditional Access Enabled

✅ Sign-In Logs Available

✅ Audit Logs Available

✅ Test Users

---

## Previous Labs

✅ Lab 01–16 Completed

---

## Required Permissions

```text
Global Administrator

Security Administrator

Conditional Access Administrator

Security Reader
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft 365 Developer Tenant

✅ Existing Entra ID Lab

✅ Test Users

✅ Built-In Identity Protection Capabilities

✅ Existing Conditional Access Policies

Avoid:

❌ Additional Azure Resources

❌ Production Testing

❌ Third-Party Attack Simulation Platforms

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Identity Protection Dashboard

Navigate:

```text
Protection

↓

Identity Protection
```

Expected Result:

Identity Protection Dashboard Visible.

---

# Step 2 – Review Risk Detections

Navigate:

```text
Risk Detections
```

Review:

✅ Credential Exposure

✅ Impossible Travel

✅ Anonymous IP

✅ Malware Linked IP

Expected Result:

Threat Catalog Visible.

---

# Step 3 – Review Risky Users

Navigate:

```text
Risky Users
```

Expected Result:

Risk Visibility Available.

---

# Step 4 – Review Risky Sign-Ins

Navigate:

```text
Risky Sign-Ins
```

Expected Result:

Authentication Threat Events Visible.

---

# Step 5 – Review Impossible Travel Detections

Analyze:

✅ Geo Locations

✅ Login Timeline

✅ Risk Severity

Expected Result:

Location-Based Risk Understanding Achieved.

---

# Step 6 – Review Leaked Credential Detections

Review:

✅ Credential Exposure Events

✅ Impacted Users

✅ Recommended Actions

Expected Result:

Credential Risk Visibility Available.

---

# Step 7 – Review MFA Activity

Navigate:

```text
Sign-In Logs
```

Review:

✅ MFA Prompts

✅ Authentication Failures

✅ Repeated MFA Requests

Expected Result:

MFA Risk Activities Identified.

---

# Step 8 – Create Incident Investigation Worksheet

Capture:

✅ User

✅ Source IP

✅ Device

✅ Risk Type

✅ Authentication Method

Expected Result:

Investigation Template Created.

---

# Step 9 – Investigate Test User Activity

Review:

✅ Sign-In Logs

✅ Risk Events

✅ Audit Events

✅ Device Information

Expected Result:

Identity Timeline Built.

---

# Step 10 – Review Conditional Access Impact

Verify:

✅ Risk Policies

✅ MFA Controls

✅ Authentication Strengths

Expected Result:

Protection Layers Understood.

---

# Step 11 – Perform Session Revocation

Select:

```text
User

↓

Revoke Sessions
```

Expected Result:

Sessions Invalidated.

---

# Step 12 – Force Password Reset

Implement:

```text
Secure Password Change
```

Expected Result:

Identity Secured.

---

# Step 13 – Validate Remediation

Verify:

✅ User Risk Reduced

✅ Authentication Control Restored

✅ Access Protected

Expected Result:

Incident Contained.

---

# Step 14 – Conduct Post-Incident Review

Document:

✅ Root Cause

✅ Detection Source

✅ Response Actions

✅ Lessons Learned

Expected Result:

Incident Report Created.

---

# Step 15 – Review Identity Security Posture

Review:

✅ Risk Policies

✅ User Protection

✅ Detection Coverage

✅ Response Readiness

Expected Result:

Identity Defense Maturity Assessed.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes IdentityRiskyUser.Read.All,RiskDetection.Read.All,AuditLog.Read.All
```

---

## View Risky Users

```powershell
Get-MgRiskyUser
```

---

## View Risk Detections

```powershell
Get-MgRiskDetection
```

---

## Review Risky Sign-Ins

```powershell
Get-MgAuditLogSignIn `
-Filter "riskLevelAggregated ne 'none'"
```

---

## View Sign-In Logs

```powershell
Get-MgAuditLogSignIn `
-Top 100
```

---

## Review User Details

```powershell
Get-MgUser
```

---

## Revoke User Sessions

```powershell
Revoke-MgUserSignInSession `
-UserId user@contoso.com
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

## Export Sign-In Activity

```powershell
Get-MgAuditLogSignIn |
Export-Csv SignInActivity.csv
```

---

## Review Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

# 🎨 Identity Threat Detection Workflow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant IdentityProtection
participant Analyst

User->>EntraID: Authentication

EntraID->>IdentityProtection: Risk Evaluation

IdentityProtection-->>Analyst: Detection Generated

Analyst->>EntraID: Investigation

EntraID-->>Analyst: User Timeline

Analyst->>EntraID: Remediation
```

---

# 🎨 Identity Incident Response Process

```mermaid
flowchart TD

A["Threat Detection"]

--> B["Risk Analysis"]

--> C["Investigation"]

--> D["Containment"]

--> E["Remediation"]

--> F["Recovery"]

--> G["Lessons Learned"]
```

---

# 🎨 Identity Attack Defense Architecture

```mermaid
flowchart LR

A["Identity Protection"]

--> B["Risk Analytics"]

--> C["Risk Policies"]

--> D["Conditional Access"]

--> E["MFA"]

--> F["Session Protection"]

--> G["Incident Response"]
```

---

# 🧪 Hands-On Exercise

## Objective

Detect and respond to identity-based threats.

---

### Complete

✅ Risk Detection Review

✅ Risky User Analysis

✅ Risky Sign-In Analysis

✅ Impossible Travel Investigation

✅ Credential Exposure Review

✅ Session Revocation

✅ Password Reset

✅ Incident Report Creation

Expected Result:

Identity Threat Response Process Operational.

---

# ✅ Validation

---

## Validation 1

Identity Protection Dashboard Reviewed

Expected:

```text
PASS
```

---

## Validation 2

Risk Detections Investigated

Expected:

```text
PASS
```

---

## Validation 3

Identity Timeline Created

Expected:

```text
PASS
```

---

## Validation 4

Threat Remediation Executed

Expected:

```text
PASS
```

---

## Validation 5

Incident Report Completed

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab17-01-IdentityProtectionDashboard.png

Lab17-02-RiskDetections.png

Lab17-03-RiskyUsers.png

Lab17-04-RiskySignIns.png

Lab17-05-ImpossibleTravel.png

Lab17-06-LeakedCredentials.png

Lab17-07-MFAActivityReview.png

Lab17-08-InvestigationTimeline.png

Lab17-09-ConditionalAccessReview.png

Lab17-10-SessionRevocation.png

Lab17-11-IncidentResponse.png

Lab17-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-17-Identity-Attack-Detection

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

No Risky Users Visible

Cause:

No Available Risk Events

Resolution:

Review Licensing And Existing Identity Protection Signals.

---

## Issue

Risk Detections Not Present

Cause:

Limited Tenant Activity

Resolution:

Review Available Test Users And Authentication Events.

---

## Issue

Session Revocation Not Immediately Reflected

Cause:

Application Session Persistence

Resolution:

Verify Application Supports Continuous Access Evaluation.

---

## Issue

Impossible Travel Not Available

Cause:

No Location-Based Risk Events

Resolution:

Review Identity Protection Detection Coverage.

---

## Issue

Graph Risk Commands Fail

Cause:

Missing Permissions

Resolution:

```powershell
Connect-MgGraph `
-Scopes IdentityRiskyUser.Read.All,RiskDetection.Read.All
```

---

# 🏆 Lessons Learned

✅ Identity attacks are among the most common attack vectors

✅ Password Spray and Credential Stuffing remain prevalent threats

✅ MFA Fatigue attacks target user behavior

✅ AiTM attacks attempt to capture authentication sessions

✅ Identity Protection provides automated risk detection

✅ Conditional Access continuously reduces risk exposure

✅ Incident response must include containment and remediation

✅ Identity attack investigation is a critical SC-300 capability

---

# 📚 Further Learning Resources

## Microsoft Learn

### Microsoft Entra ID Protection

https://learn.microsoft.com/entra/id-protection/

### Risk Detections

https://learn.microsoft.com/entra/id-protection/concept-identity-protection-risks

### Identity Protection Investigation

https://learn.microsoft.com/entra/id-protection/howto-identity-protection-investigate-risk

### Conditional Access

https://learn.microsoft.com/entra/identity/conditional-access/

### Authentication Security

https://learn.microsoft.com/entra/identity/authentication/

### Zero Trust Identity

https://learn.microsoft.com/security/zero-trust/identity

### Identity Threat Protection

https://learn.microsoft.com/security/zero-trust/develop/identity

---

# ✅ Lab Completion Checklist

- [ ] Identity Protection Dashboard Reviewed
- [ ] Risk Detections Reviewed
- [ ] Risky Users Investigated
- [ ] Risky Sign-Ins Investigated
- [ ] Impossible Travel Reviewed
- [ ] Leaked Credentials Reviewed
- [ ] Investigation Worksheet Completed
- [ ] Session Revocation Tested
- [ ] Password Reset Tested
- [ ] Incident Response Reviewed
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 18 – Identity Threat Hunting & Security Monitoring

Topics:

✅ Entra Sign-In Logs

✅ Audit Logs

✅ Identity Protection Logs

✅ Log Analytics

✅ KQL Queries

✅ Threat Hunting

✅ Sentinel Integration

✅ Identity Security Monitoring
