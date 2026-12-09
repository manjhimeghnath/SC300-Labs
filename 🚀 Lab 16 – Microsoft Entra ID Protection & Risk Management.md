# 🚀 Lab 16 – Microsoft Entra ID Protection & Risk Management
## 🛡 Detecting, Assessing, and Responding to Identity-Based Threats Using Intelligent Risk Analytics

> *"Modern attacks target identities first. Microsoft Entra ID Protection continuously analyzes signals, detects compromised accounts, and enables organizations to respond before attackers gain access to critical resources."*

---

# 📋 Executive Summary

This lab focuses on Microsoft Entra ID Protection and Identity Risk Management, enabling organizations to identify, investigate, and remediate identity threats through automated risk analytics and risk-based policies.

You will gain hands-on experience implementing:

✅ Risky Users

✅ Risky Sign-Ins

✅ Identity Protection

✅ User Risk Policies

✅ Sign-In Risk Policies

✅ Risk Detection Analytics

✅ Identity Threat Response

✅ Identity Risk Governance

By the end of this lab, you will understand how Microsoft Entra ID Protection leverages Microsoft's threat intelligence, machine learning, and behavioral analytics to identify compromised identities and automate remediation actions.

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Identity Protection Engineer

✅ Zero Trust Architect

✅ Security Operations Analyst

✅ Microsoft Security Evangelist

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Entra ID Protection

✅ Investigate Risky Users

✅ Investigate Risky Sign-Ins

✅ Configure User Risk Policies

✅ Configure Sign-In Risk Policies

✅ Analyze Risk Detections

✅ Perform Identity Risk Response

✅ Build Identity Governance Processes

✅ Design Risk-Based Identity Protection Architectures

---

# 🎨 Identity Protection Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Identity Protection Purple | #5C2D91 | Identity Protection |
| 🟢 Trusted Identity Green | #107C10 | Verified Identity |
| 🟠 Investigation Orange | #FFB900 | Threat Analysis |
| 🔴 Risk Detection Red | #D13438 | Identity Compromise |
| 🌊 Analytics Cyan | #06B6D4 | Risk Analytics |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Identity Risk Workspace | #1E293B | Risk Management Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║      MICROSOFT ENTRA ID PROTECTION & RISK MANAGEMENT LAB        ║
║                                                                    ║
║      Detect → Analyze → Respond → Remediate → Govern            ║
║                                                                    ║
║         Building Identity-Centric Threat Protection             ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Identity Risk Management Matters

Attackers commonly target identities through:

✅ Password Spray Attacks

✅ Credential Stuffing

✅ Phishing

✅ Session Token Theft

✅ Browser Session Hijacking

✅ Adversary-In-The-Middle Attacks

Organizations need to identify:

```text
Compromised Accounts

Suspicious Authentication

Unusual User Behavior

Identity-Based Threats
```

Before attackers gain persistence.

Microsoft Entra ID Protection helps organizations detect these risks automatically.

---

# 🌍 Enterprise Business Scenario

A multinational financial services organization experiences:

✅ Suspicious Logins

✅ Leaked Credentials

✅ High-Risk Sign-Ins

✅ Global Threat Activity

✅ Identity-Based Attacks

Security leadership requires:

✅ Automated Risk Detection

✅ Risk-Based Access Enforcement

✅ Automated Remediation

✅ Identity Governance Controls

Microsoft Entra ID Protection becomes the foundation of identity threat detection.

---

# 🏗 Identity Risk Protection Architecture

```mermaid
flowchart LR

A["👤 User"]

--> B["☁️ Microsoft Entra ID"]

B

--> C["🛡 Identity Protection"]

C

--> D["📊 Risk Analytics"]

D

--> E["⚠ Risk Detection"]

E

--> F["📱 Require MFA"]

E

--> G["🔄 Password Reset"]

E

--> H["❌ Block Access"]
```

---

# 📖 Core Concepts

---

# ⚠ Risky Users

Risky Users represent accounts identified as:

✅ Potentially Compromised

✅ Exposed To Threats

✅ High Probability Of Attack

Common causes:

✅ Credential Exposure

✅ Threat Intelligence Matches

✅ Unusual Behavior

Purpose:

Protect Accounts Before Abuse Occurs.

---

# 🚨 Risky Sign-Ins

Risky Sign-Ins represent:

✅ Suspicious Login Events

✅ Potential Identity Abuse

✅ Elevated Authentication Risk

Examples:

✅ Anonymous IP Usage

✅ Malware Linked IPs

✅ Impossible Travel

✅ Atypical Travel

---

# 🛡 Identity Protection

Identity Protection provides:

✅ Risk Detection

✅ Risk Policies

✅ Risk Analytics

✅ Remediation Controls

Purpose:

Reduce Identity Compromise Risk.

---

# 👤 User Risk Policies

User Risk Policies evaluate:

✅ Long-Term Identity Risk

✅ User Compromise Probability

Actions include:

✅ Require Password Change

✅ Block User Access

Purpose:

Remediate Compromised Accounts.

---

# 🔐 Sign-In Risk Policies

Evaluate:

✅ Authentication Events

✅ Risk Conditions

Possible actions:

✅ Require MFA

✅ Block Access

Purpose:

Protect Authentication Sessions.

---

# 📊 Risk Detection Analytics

Risk detections leverage:

✅ Microsoft Threat Intelligence

✅ Machine Learning

✅ Behavioral Analytics

✅ Global Telemetry

Purpose:

Identify Identity-Based Threats.

---

# 🚑 Identity Threat Response

Response includes:

✅ Risk Investigation

✅ User Verification

✅ Password Reset

✅ Session Revocation

✅ Incident Response

Purpose:

Contain Potential Compromise.

---

# 🏛 Identity Risk Governance

Governance includes:

✅ Risk Monitoring

✅ Risk Reviews

✅ User Risk Lifecycle

✅ Risk-Based Decisions

Purpose:

Support Continuous Protection.

---

# 🏗 Identity Risk Management Model

```mermaid
mindmap
  root((Identity Protection))
    Risky Users
    Risky Sign-Ins
    Risk Policies
    Risk Analytics
    Automated Response
    Threat Intelligence
    Governance
```

---

# 🎯 Lab Name

Microsoft Entra ID Protection & Risk Management

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P2

or

✅ Microsoft 365 E5 Trial

---

## Cloud Requirements

✅ Microsoft Entra Admin Center

✅ Test User Accounts

✅ Conditional Access Enabled

✅ Identity Protection Enabled

---

## Previous Labs

✅ Lab 01 – Active Directory Foundation

✅ Lab 02 – Entra ID Fundamentals

✅ Lab 03 – User Lifecycle Management

✅ Lab 04 – Group Management Deep Dive

✅ Lab 05 – Hybrid Identity

✅ Lab 06 – Hybrid Authentication

✅ Lab 07 – Identity Troubleshooting

✅ Lab 08 – Modern Authentication

✅ Lab 09 – MFA

✅ Lab 10 – Passwordless Authentication

✅ Lab 11 – SSPR

✅ Lab 12 – Conditional Access Fundamentals

✅ Lab 13 – Advanced Conditional Access

✅ Lab 14 – Zero Trust Access Architecture

✅ Lab 15 – CAE & Session Security

---

## Required Permissions

```text
Global Administrator

Security Administrator

Conditional Access Administrator
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft Entra ID P2 Trial

✅ Microsoft 365 E5 Trial

✅ Test User Population

✅ Existing Developer Tenant

✅ Report-Only Policies During Testing

Avoid:

❌ Production-Wide Risk Policies Initially

❌ Additional Azure Resources

❌ Large-Scale User Deployments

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
Microsoft Entra Admin Center

↓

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
Identity Protection

↓

Risk Detections
```

Expected Result:

Risk Detection Dashboard Available.

---

# Step 3 – Review Risky Users

Navigate:

```text
Identity Protection

↓

Risky Users
```

Expected Result:

Risky User Inventory Visible.

---

# Step 4 – Review Risky Sign-Ins

Navigate:

```text
Identity Protection

↓

Risky Sign-Ins
```

Expected Result:

Authentication Risk Information Visible.

---

# Step 5 – Analyze Risk Detection Types

Review:

✅ Leak Credentials

✅ Anonymous IP

✅ Impossible Travel

✅ Malware Linked IP

✅ Atypical Travel

Expected Result:

Risk Detection Categories Understood.

---

# Step 6 – Configure User Risk Policy

Navigate:

```text
Identity Protection

↓

User Risk Policy
```

Configure:

```text
High User Risk
```

Action:

```text
Require Password Change
```

Expected Result:

Policy Enabled.

---

# Step 7 – Configure Sign-In Risk Policy

Navigate:

```text
Identity Protection

↓

Sign-In Risk Policy
```

Configure:

```text
Medium + High Risk
```

Action:

```text
Require MFA
```

Expected Result:

Sign-In Protection Enabled.

---

# Step 8 – Review Authentication Strengths

Navigate:

```text
Conditional Access

↓

Authentication Strengths
```

Review:

✅ MFA

✅ Passwordless MFA

✅ Phishing Resistant MFA

Expected Result:

Authentication Protection Options Visible.

---

# Step 9 – Review Risk Investigations

Analyze:

✅ User Risk History

✅ Investigation Timeline

✅ Detection Details

Expected Result:

Risk Investigation Capability Understood.

---

# Step 10 – Simulate Risk Response Process

Document:

✅ Detection

✅ Investigation

✅ Containment

✅ Remediation

Expected Result:

Threat Response Workflow Created.

---

# Step 11 – Review Sign-In Logs

Navigate:

```text
Monitoring

↓

Sign-In Logs
```

Expected Result:

Authentication Events Visible.

---

# Step 12 – Review Audit Logs

Navigate:

```text
Monitoring

↓

Audit Logs
```

Expected Result:

Identity Governance Events Visible.

---

# Step 13 – Review Conditional Access Integrations

Validate:

✅ User Risk Policies

✅ Sign-In Risk Policies

✅ Authentication Strength Policies

Expected Result:

Protection Integration Verified.

---

# Step 14 – Build Risk Management Matrix

Document:

✅ Risk Type

✅ Detection Source

✅ Response Action

✅ Escalation Process

Expected Result:

Identity Governance Matrix Created.

---

# Step 15 – Review Identity Security Posture

Review:

✅ Risk Exposure

✅ Governance Readiness

✅ User Protection

✅ Policy Coverage

Expected Result:

Identity Protection Posture Assessed.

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

## View Risky Sign-In Events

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

## View Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## Export Risky Users

```powershell
Get-MgRiskyUser |
Export-Csv RiskyUsers.csv
```

---

## Export Risk Detections

```powershell
Get-MgRiskDetection |
Export-Csv RiskDetections.csv
```

---

## Export Sign-In Activity

```powershell
Get-MgAuditLogSignIn |
Export-Csv SignIns.csv
```

---

## Review User Details

```powershell
Get-MgUser
```

---

## Review Authentication Registration Status

```powershell
Get-MgReportAuthenticationMethodUserRegistrationDetail
```

---

# 🎨 Identity Protection Workflow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant IdentityProtection
participant CAPolicy

User->>EntraID: Sign-In

EntraID->>IdentityProtection: Evaluate Risk

IdentityProtection-->>EntraID: Risk Detected

EntraID->>CAPolicy: Apply Controls

CAPolicy-->>User: MFA / Password Reset / Block
```

---

# 🎨 Risk Detection Lifecycle

```mermaid
flowchart TD

A["Authentication Event"]

--> B["Risk Analysis"]

--> C["Risk Detection"]

--> D["Risk Policy"]

--> E["Remediation Action"]

--> F["User Risk Cleared"]
```

---

# 🎨 Identity Risk Governance Architecture

```mermaid
flowchart LR

A["Threat Intelligence"]

--> B["Identity Protection"]

B

--> C["Risk Analytics"]

C

--> D["Governance Process"]

D

--> E["Risk Remediation"]

E

--> F["Secure Identity"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement identity risk detection and response controls.

---

### Deploy

✅ User Risk Policy

✅ Sign-In Risk Policy

✅ Authentication Strength Review

✅ Risk Analytics Review

✅ Risk Governance Matrix

✅ Threat Response Workflow

✅ Identity Protection Assessment

Expected Result:

Enterprise Identity Protection Model Operational.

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

Risky Users Reviewed

Expected:

```text
PASS
```

---

## Validation 3

Sign-In Risk Policy Enabled

Expected:

```text
PASS
```

---

## Validation 4

User Risk Policy Enabled

Expected:

```text
PASS
```

---

## Validation 5

Risk Governance Matrix Completed

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab16-01-IdentityProtectionDashboard.png

Lab16-02-RiskDetections.png

Lab16-03-RiskyUsers.png

Lab16-04-RiskySignIns.png

Lab16-05-UserRiskPolicy.png

Lab16-06-SignInRiskPolicy.png

Lab16-07-AuthenticationStrengths.png

Lab16-08-RiskInvestigation.png

Lab16-09-SignInLogs.png

Lab16-10-AuditLogs.png

Lab16-11-RiskGovernanceMatrix.png

Lab16-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-16-Entra-ID-Protection-Risk-Management

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

No Risky Users Found

Cause:

No Active Risk Detections

Resolution:

Review Licensing And Existing Test Environment.

---

## Issue

Sign-In Risk Policy Not Applying

Cause:

Assignment Scope Incorrect

Resolution:

Review Included Users And Groups.

---

## Issue

Risky Sign-Ins Not Visible

Cause:

No Triggered Risk Conditions

Resolution:

Review Risk Detection Availability.

---

## Issue

User Risk Not Clearing

Cause:

Remediation Not Performed

Resolution:

Complete Password Reset Or Risk Dismissal Process.

---

## Issue

Graph Risk Commands Fail

Cause:

Missing Permissions

Resolution:

Reconnect With Required Scopes.

```powershell
Connect-MgGraph `
-Scopes IdentityRiskyUser.Read.All,RiskDetection.Read.All
```

---

# 🏆 Lessons Learned

✅ Modern attacks target identities first

✅ Risky Users identify potential compromise

✅ Risky Sign-Ins reveal suspicious authentication activity

✅ User Risk and Sign-In Risk Policies automate remediation

✅ Identity Protection strengthens Zero Trust architectures

✅ Risk analytics leverage global Microsoft threat intelligence

✅ Identity governance improves risk management maturity

✅ Identity Protection is a critical SC-300 and SC-100 capability

---

# 📚 Further Learning Resources

## Microsoft Learn

### Microsoft Entra ID Protection

https://learn.microsoft.com/entra/id-protection/

### Risk Detections

https://learn.microsoft.com/entra/id-protection/concept-identity-protection-risks

### User Risk Policy

https://learn.microsoft.com/entra/id-protection/howto-identity-protection-configure-risk-policies

### Sign-In Risk Policy

https://learn.microsoft.com/entra/id-protection/howto-identity-protection-configure-risk-policies

### Identity Protection Dashboard

https://learn.microsoft.com/entra/id-protection/overview-identity-protection

### Authentication Strengths

https://learn.microsoft.com/entra/identity/authentication/concept-authentication-strengths

### Zero Trust Identity

https://learn.microsoft.com/security/zero-trust/identity

---

# ✅ Lab Completion Checklist

- [ ] Identity Protection Dashboard Reviewed
- [ ] Risk Detections Reviewed
- [ ] Risky Users Reviewed
- [ ] Risky Sign-Ins Reviewed
- [ ] User Risk Policy Enabled
- [ ] Sign-In Risk Policy Enabled
- [ ] Authentication Strengths Reviewed
- [ ] Threat Response Process Documented
- [ ] Risk Governance Matrix Created
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 17 – Identity Attack Detection & Adversary Simulation

Topics:

✅ Password Spray Attacks

✅ Credential Stuffing

✅ MFA Fatigue Attacks

✅ Adversary-In-The-Middle (AiTM)

✅ Impossible Travel

✅ Leaked Credentials

✅ Attack Investigation

✅ Identity Incident Response
