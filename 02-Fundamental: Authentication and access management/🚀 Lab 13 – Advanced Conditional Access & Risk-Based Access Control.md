# 🚀 Lab 13 – Advanced Conditional Access & Risk-Based Access Control
## 🎯 Enforcing Adaptive Zero Trust Security Through Intelligent Risk-Based Access Decisions

> *"Modern security is not based on where users are located. It is based on continuously evaluating identity risk, device trust, session context, and behavioral signals before granting access."*

---

# 📋 Executive Summary

This lab focuses on Advanced Conditional Access and Risk-Based Access Control using Microsoft Entra ID Protection and Conditional Access.

You will gain hands-on experience implementing:

✅ Sign-In Risk Policies

✅ User Risk Policies

✅ Authentication Strength Policies

✅ Device Filters

✅ Continuous Access Evaluation (CAE)

✅ Adaptive Access Control

✅ Risk-Based MFA

✅ Zero Trust Enforcement Architecture

This lab takes Conditional Access beyond simple MFA enforcement and introduces intelligent, adaptive security controls based on real-time identity risk.

By the end of this lab, you will understand how world-class organizations use identity signals to:

✅ Continuously evaluate risk

✅ Adapt security controls dynamically

✅ Reduce account compromise

✅ Improve Zero Trust maturity

✅ Protect privileged identities

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Zero Trust Architect

✅ Security Engineer

✅ IAM Consultant

✅ Identity Protection Specialist

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Configure Sign-In Risk Policies

✅ Configure User Risk Policies

✅ Implement Authentication Strength Policies

✅ Configure Device Filters

✅ Understand Continuous Access Evaluation

✅ Build Adaptive Access Controls

✅ Implement Risk-Based MFA

✅ Design Zero Trust Enforcement Models

✅ Monitor Identity Risk Events

---

# 🎨 Advanced Conditional Access Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Risk Protection Purple | #5C2D91 | Identity Protection |
| 🟢 Trusted Access Green | #107C10 | Verified Access |
| 🟠 Risk Evaluation Orange | #FFB900 | Identity Analytics |
| 🔴 High Risk Red | #D13438 | Compromised Identity Risk |
| 🌊 Adaptive Cyan | #06B6D4 | Adaptive Decisions |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Risk Workspace | #1E293B | Identity Protection Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║      ADVANCED CONDITIONAL ACCESS & RISK-BASED ACCESS LAB        ║
║                                                                    ║
║      Evaluate → Adapt → Protect → Monitor → Respond             ║
║                                                                    ║
║         Building Intelligent Zero Trust Enforcement            ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Risk-Based Access Matters

Traditional Conditional Access evaluates:

✅ Users

✅ Devices

✅ Applications

✅ Locations

Modern attacks require additional controls.

Attackers often use:

✅ Stolen Credentials

✅ Session Hijacking

✅ MFA Fatigue

✅ Adversary-In-The-Middle Attacks

✅ Token Theft

Organizations must evaluate:

```text
Identity Risk

User Risk

Device Risk

Behavior Risk

Session Risk
```

In real time.

---

# 🌍 Enterprise Business Scenario

A multinational enterprise experiences:

✅ Password Spray Attacks

✅ Impossible Travel Events

✅ Risky Sign-Ins

✅ Credential Theft

✅ Phishing Campaigns

Security leadership requires:

✅ Dynamic Access Control

✅ Real-Time Risk Evaluation

✅ Risk-Based MFA

✅ Identity Risk Remediation

Microsoft Entra Identity Protection and Conditional Access provide these capabilities.

---

# 🏗 Risk-Based Access Architecture

```mermaid
flowchart LR

A["👤 User"]

--> B["☁️ Microsoft Entra ID"]

B

--> C["📊 Risk Signals"]

C

--> D["🛡 Conditional Access"]

D

--> E["✅ Allow"]

D

--> F["📱 Require MFA"]

D

--> G["🔄 Password Reset"]

D

--> H["❌ Block Access"]
```

---

# 📖 Core Concepts

---

# 🚨 Sign-In Risk Policies

Sign-In Risk evaluates:

✅ Anonymous IP Usage

✅ Malware Linked IPs

✅ Suspicious Sign-In Behavior

✅ Impossible Travel

Purpose:

Evaluate individual authentication events.

---

# 👤 User Risk Policies

User Risk evaluates:

✅ Leaked Credentials

✅ Persistence Of Risk

✅ Long-Term Identity Compromise Indicators

Purpose:

Assess overall user compromise likelihood.

---

# 🔐 Authentication Strength Policies

Authentication Strengths enforce:

✅ MFA

✅ Passwordless MFA

✅ Phishing Resistant MFA

Examples:

```text
Multi-Factor Authentication

Passwordless MFA

Phishing Resistant MFA
```

---

# 💻 Device Filters

Device Filters allow:

✅ OS-Based Policies

✅ Device Attribute Filtering

✅ Device Exclusions

✅ Conditional Device Enforcement

Examples:

```text
Windows 11

Corporate Devices

Managed Endpoints
```

---

# ⚡ Continuous Access Evaluation (CAE)

CAE allows:

✅ Real-Time Session Revocation

✅ Immediate Policy Changes

✅ Immediate Identity Response

Examples:

✅ User Disabled

✅ Password Changed

✅ Risk Increases

Result:

Access revoked immediately.

---

# 🎯 Adaptive Access Control

Adaptive Controls Change Dynamically Based Upon:

✅ Risk Level

✅ Location

✅ Authentication Strength

✅ Device Condition

✅ Session Context

Purpose:

Apply security controls only when necessary.

---

# 📱 Risk-Based MFA

Enforces MFA when:

✅ Sign-In Risk Exists

✅ User Risk Exists

✅ Location Risk Exists

Purpose:

Reduce user friction while improving security.

---

# 🛡 Zero Trust Enforcement Architecture

Based on:

✅ Verify Explicitly

✅ Least Privilege

✅ Assume Breach

Conditional Access becomes the enforcement layer.

---

# 🏗 Identity Protection Architecture

```mermaid
mindmap
  root((Identity Protection))
    User Risk
    Sign-In Risk
    Risk Policies
    MFA
    Password Reset
    Device Controls
    Authentication Strengths
    Continuous Access Evaluation
```

---

# 🎯 Lab Name

Advanced Conditional Access & Risk-Based Access Control

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P2

or

✅ Microsoft 365 E5 Trial

---

## Cloud Requirements

✅ Microsoft Entra Admin Center

✅ Test Users

✅ Security Groups

✅ Conditional Access Enabled

---

## Previous Labs

✅ Lab 01 – Active Directory Foundation

✅ Lab 02 – Microsoft Entra ID Fundamentals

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

---

## Permissions

Required:

```text
Global Administrator

Conditional Access Administrator

Security Administrator
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft 365 Developer Tenant

✅ Entra ID P2 Trial

✅ Test Security Groups

✅ Report-Only Policies

✅ Pilot User Population

Avoid:

❌ Production-Wide Policies

❌ Global Administrator Assignments

❌ High-Risk Changes Without Validation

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

# Step 2 – Review User Risk

Navigate:

```text
Identity Protection

↓

Risky Users
```

Expected Result:

User Risk Signals Visible.

---

# Step 3 – Review Sign-In Risk

Navigate:

```text
Identity Protection

↓

Risky Sign-Ins
```

Expected Result:

Sign-In Risk Dashboard Available.

---

# Step 4 – Create Test User Group

Create:

```text
Risk-Based-Access-Users
```

Expected Result:

Pilot Group Created.

---

# Step 5 – Configure Sign-In Risk Policy

Navigate:

```text
Identity Protection

↓

Sign-In Risk Policy
```

Configure:

```text
Medium And High Risk
```

Action:

```text
Require MFA
```

Expected Result:

Policy Enabled.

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
Require Secure Password Change
```

Expected Result:

User Risk Policy Enabled.

---

# Step 7 – Review Authentication Strengths

Navigate:

```text
Conditional Access

↓

Authentication Strengths
```

Expected Result:

Available Strengths Visible.

---

# Step 8 – Create Authentication Strength Policy

Require:

```text
Phishing Resistant MFA
```

Expected Result:

Authentication Strength Available.

---

# Step 9 – Configure Device Filter

Navigate:

```text
Conditional Access

↓

Conditions

↓

Device Filters
```

Configure:

```text
Windows 11 Only
```

Expected Result:

Device Filter Configured.

---

# Step 10 – Create Risk-Based Conditional Access Policy

Configure:

✅ User Group

✅ Sign-In Risk

✅ Phishing Resistant MFA

Expected Result:

Adaptive Policy Created.

---

# Step 11 – Review Continuous Access Evaluation

Navigate:

```text
Entra Documentation
```

Review:

✅ CAE Architecture

✅ Session Controls

✅ Real-Time Revocation

Expected Result:

CAE Understanding Achieved.

---

# Step 12 – Simulate Policy Evaluation

Enable:

```text
Report Only Mode
```

Expected Result:

Policy Simulation Available.

---

# Step 13 – Review Sign-In Logs

Review:

✅ Risk Detection

✅ Policy Evaluation

✅ Enforcement Results

Expected Result:

Risk-Based Control Visibility Available.

---

# Step 14 – Analyze Identity Risk Events

Review:

✅ User Risk

✅ Sign-In Risk

✅ Risk Detections

Expected Result:

Identity Risk Signals Evaluated.

---

# Step 15 – Document Zero Trust Enforcement Model

Include:

✅ Policies

✅ Risk Levels

✅ Authentication Requirements

✅ Device Controls

Expected Result:

Architecture Blueprint Created.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes IdentityRiskyUser.Read.All,Policy.Read.All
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

## View Risky Sign-Ins

```powershell
Get-MgAuditLogSignIn `
-Filter "riskLevelAggregated ne 'none'"
```

---

## View Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## View Authentication Strength Policies

```powershell
Get-MgPolicyAuthenticationStrengthPolicy
```

---

## View Authentication Registration Data

```powershell
Get-MgReportAuthenticationMethodUserRegistrationDetail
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

## View Sign-In Logs

```powershell
Get-MgAuditLogSignIn `
-Top 100
```

---

## Export Sign-In Risk Events

```powershell
Get-MgAuditLogSignIn |
Export-Csv RiskBasedSignIns.csv
```

---

# 🎨 Risk-Based Access Flow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant IdentityProtection
participant CAPolicy

User->>EntraID: Sign-In

EntraID->>IdentityProtection: Evaluate Risk

IdentityProtection-->>EntraID: Risk Level

EntraID->>CAPolicy: Apply Controls

CAPolicy-->>User: MFA/Block/Password Reset
```

---

# 🎨 Zero Trust Enforcement Model

```mermaid
flowchart TD

A["User Sign-In"]

--> B["Identity Evaluation"]

--> C["User Risk"]

--> D["Sign-In Risk"]

--> E["Device Evaluation"]

--> F["Conditional Access"]

--> G["Allow"]

F

--> H["Require MFA"]

F

--> I["Block"]
```

---

# 🎨 Continuous Access Evaluation Architecture

```mermaid
flowchart LR

A["Authenticated Session"]

--> B["Risk Event"]

--> C["CAE Engine"]

--> D["Token Revocation"]

--> E["Reauthentication Required"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement adaptive access policies based upon identity risk.

---

### Deploy

✅ User Risk Policy

✅ Sign-In Risk Policy

✅ Authentication Strength

✅ Device Filter

✅ Risk-Based MFA

✅ Sign-In Analysis

✅ Zero Trust Enforcement

Expected Result:

Adaptive Access Control Environment Operational.

---

# ✅ Validation

---

## Validation 1

Risk Dashboard Reviewed

Expected:

```text
PASS
```

---

## Validation 2

Sign-In Risk Policy Enabled

Expected:

```text
PASS
```

---

## Validation 3

User Risk Policy Enabled

Expected:

```text
PASS
```

---

## Validation 4

Authentication Strength Applied

Expected:

```text
PASS
```

---

## Validation 5

Risk-Based Access Controls Operational

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab13-01-IdentityProtectionDashboard.png

Lab13-02-RiskyUsers.png

Lab13-03-RiskySignIns.png

Lab13-04-SignInRiskPolicy.png

Lab13-05-UserRiskPolicy.png

Lab13-06-AuthenticationStrength.png

Lab13-07-DeviceFilters.png

Lab13-08-RiskBasedCAPolicy.png

Lab13-09-CAEReview.png

Lab13-10-SignInLogs.png

Lab13-11-RiskAnalysis.png

Lab13-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-13-Advanced-Conditional-Access

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Risky Users Not Visible

Cause:

No Simulated Risk Events

Resolution:

Review Identity Protection Licensing And Signals.

---

## Issue

Authentication Strength Not Available

Cause:

P2 Licensing Missing

Resolution:

Verify Entra ID P2 Eligibility.

---

## Issue

Policy Applies Incorrectly

Cause:

Assignment Scope Error

Resolution:

Review User And Group Assignments.

---

## Issue

Device Filter Has No Effect

Cause:

Incorrect Device Attributes

Resolution:

Review Device Properties And Filter Logic.

---

## Issue

CAE Not Triggering

Cause:

Application Does Not Support CAE

Resolution:

Validate Application Compatibility.

---

# 🏆 Lessons Learned

✅ Sign-In Risk evaluates authentication events

✅ User Risk evaluates identity compromise likelihood

✅ Authentication Strengths improve security posture

✅ Risk-Based MFA balances security and usability

✅ Device Filters improve policy precision

✅ Continuous Access Evaluation strengthens session security

✅ Conditional Access enforces Zero Trust dynamically

✅ Risk-Based Access Control is a key SC-300 and SC-100 skill

---

# 📚 Further Learning Resources

## Microsoft Learn

### Identity Protection

https://learn.microsoft.com/entra/id-protection/

### Sign-In Risk Policies

https://learn.microsoft.com/entra/id-protection/howto-identity-protection-configure-risk-policies

### User Risk Policies

https://learn.microsoft.com/entra/id-protection/concept-identity-protection-risks

### Authentication Strengths

https://learn.microsoft.com/entra/identity/authentication/concept-authentication-strengths

### Device Filters

https://learn.microsoft.com/entra/identity/conditional-access/concept-condition-filters-for-devices

### Continuous Access Evaluation

https://learn.microsoft.com/entra/identity/conditional-access/concept-continuous-access-evaluation

### Zero Trust Identity

https://learn.microsoft.com/security/zero-trust/identity

---

# ✅ Lab Completion Checklist

- [ ] Identity Protection Dashboard Reviewed
- [ ] Risky Users Reviewed
- [ ] Risky Sign-Ins Reviewed
- [ ] Sign-In Risk Policy Enabled
- [ ] User Risk Policy Enabled
- [ ] Authentication Strength Created
- [ ] Device Filter Configured
- [ ] Risk-Based CA Policy Created
- [ ] CAE Reviewed
- [ ] Sign-In Logs Analyzed
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 14 – Zero Trust Access Architecture

Topics:

✅ Verify Explicitly

✅ Least Privilege Access

✅ Assume Breach

✅ Identity-Centric Security

✅ Device Trust

✅ Conditional Access Design Patterns

✅ Privileged Access Controls

✅ Enterprise Zero Trust Architecture
