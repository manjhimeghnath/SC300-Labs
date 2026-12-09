# 🚀 Lab 15 – Continuous Access Evaluation (CAE) & Session Security
## ⚡ Enforcing Real-Time Access Decisions Through Adaptive Session Security

> *"Modern security cannot wait for access tokens to expire. Continuous Access Evaluation enables organizations to respond immediately when risk changes, identities are compromised, or access conditions are no longer trusted."*

---

# 📋 Executive Summary

This lab focuses on Continuous Access Evaluation (CAE), Session Security, Token Governance, and Real-Time Access Enforcement using Microsoft Entra ID and Conditional Access.

You will gain hands-on experience implementing:

✅ Continuous Access Evaluation

✅ Token Revocation

✅ Session Risk Evaluation

✅ Real-Time Access Enforcement

✅ Conditional Access Session Controls

✅ Token Lifetime Management

✅ Secure Session Architecture

✅ Adaptive Session Security

This lab introduces how modern organizations move beyond static authentication and adopt dynamic session security based on identity risk, user behavior, device trust, and Zero Trust principles.

By the end of this lab, you will understand how Microsoft Entra ID continuously evaluates trust and responds dynamically when security conditions change.

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Zero Trust Architect

✅ IAM Consultant

✅ Security Engineer

✅ Identity Security Specialist

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Continuous Access Evaluation

✅ Configure Session Controls

✅ Analyze Token-Based Authentication

✅ Trigger Token Revocation

✅ Understand Session Risk Events

✅ Configure Sign-In Frequency Policies

✅ Design Secure Session Architectures

✅ Implement Adaptive Session Controls

✅ Monitor Session Security Events

---

# 🎨 Continuous Access Evaluation Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Identity Platform |
| 🟣 Session Security Purple | #5C2D91 | Adaptive Security |
| 🟢 Trusted Session Green | #107C10 | Verified Access |
| 🟠 Evaluation Orange | #FFB900 | Trust Reassessment |
| 🔴 Session Risk Red | #D13438 | Compromised Session Detection |
| 🌊 Trust Cyan | #06B6D4 | Continuous Validation |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Session Workspace | #1E293B | Access Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║      CONTINUOUS ACCESS EVALUATION & SESSION SECURITY LAB        ║
║                                                                    ║
║     Authenticate → Evaluate → Monitor → Reassess → Enforce      ║
║                                                                    ║
║     Building Real-Time Identity-Centric Session Protection      ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Session Security Matters

Traditional authentication models work as follows:

```text
User Authenticates

↓

Access Token Issued

↓

Access Granted

↓

Wait Until Token Expires
```

Security Challenge:

What happens when:

❌ User Account Is Disabled

❌ Password Is Changed

❌ Device Becomes Untrusted

❌ Token Is Stolen

❌ Risk Score Increases

Traditional authentication continues trusting the session.

Continuous Access Evaluation addresses this limitation.

---

# 🌍 Enterprise Business Scenario

A global financial institution detects:

✅ Stolen Access Token

✅ Suspicious Sign-In

✅ Impossible Travel

✅ Administrative Account Abuse

✅ Device Compliance Failure

The organization requires:

✅ Immediate Session Revocation

✅ Real-Time Enforcement

✅ Dynamic Trust Evaluation

✅ Adaptive Security Controls

Microsoft Entra ID CAE provides this capability.

---

# 🏗 Session Security Architecture

```mermaid
flowchart LR

A["👤 User"]

--> B["🔐 Authentication"]

B

--> C["🎟 Access Token"]

C

--> D["☁️ Application"]

D

--> E["⚡ Continuous Access Evaluation"]

E

--> F["✅ Continue Session"]

E

--> G["📱 Reauthenticate"]

E

--> H["❌ Session Revoked"]
```

---

# 📖 Core Concepts

---

# ⚡ Continuous Access Evaluation (CAE)

CAE allows applications and Microsoft Entra ID to:

✅ Reassess Trust

✅ Revoke Sessions

✅ Request Reauthentication

Without waiting for token expiration.

Purpose:

Real-Time Security Enforcement.

---

# 🚫 Token Revocation

Token Revocation occurs when:

✅ User Disabled

✅ Password Reset

✅ Administrative Action

✅ Account Compromise

Purpose:

Immediately terminate access.

---

# 🛡 Session Risk Evaluation

Risk signals include:

✅ User Risk

✅ Sign-In Risk

✅ Device Risk

✅ Token Abuse Indicators

Purpose:

Determine whether sessions should remain trusted.

---

# 🎯 Real-Time Access Enforcement

Events triggering enforcement:

✅ Password Changes

✅ Account Deletion

✅ Device State Changes

✅ Conditional Access Changes

Purpose:

Protect resources immediately.

---

# 🔐 Conditional Access Session Controls

Controls include:

✅ Sign-In Frequency

✅ Browser Persistence

✅ Continuous Evaluation

✅ Session Limits

Purpose:

Strengthen session governance.

---

# 🎟 Token Lifetime Management

Tokens have:

✅ Access Token Lifetime

✅ Refresh Token Lifetime

✅ Revocation Controls

Purpose:

Balance usability and security.

---

# 🏗 Secure Session Architecture

Secure sessions must include:

✅ MFA

✅ Device Trust

✅ Risk Monitoring

✅ Continuous Validation

Purpose:

Protect access after authentication.

---

# 🎯 Adaptive Session Security

Adaptive Security changes behavior based on:

✅ Identity Risk

✅ Device Condition

✅ User Behavior

✅ Application Sensitivity

Purpose:

Dynamic access control.

---

# 🏗 CAE Architecture Overview

```mermaid
mindmap
  root((CAE))
    Continuous Evaluation
    Token Revocation
    Session Controls
    Device Trust
    Identity Risk
    Conditional Access
    Adaptive Security
```

---

# 🎯 Lab Name

Continuous Access Evaluation (CAE) & Session Security

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P1/P2

✅ Microsoft 365 E5 Trial

---

## Cloud Requirements

✅ Microsoft Entra ID Tenant

✅ Conditional Access Enabled

✅ Test Users

✅ Entra Sign-In Logs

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

---

## Required Permissions

```text
Global Administrator

Conditional Access Administrator

Security Administrator
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft 365 Developer Subscription

✅ Test User Accounts

✅ Existing Conditional Access Policies

✅ Built-In CAE Features

✅ Existing Lab Environment

Avoid:

❌ Additional Azure Resources

❌ Third-Party Session Security Tools

❌ Production-Wide Testing

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Continuous Access Evaluation Concepts

Review:

```text
CAE Architecture

Token Revocation

Session Security
```

Expected Result:

CAE Principles Understood.

---

# Step 2 – Review Supported Applications

Navigate:

```text
Microsoft Documentation

↓

CAE Supported Services
```

Expected Result:

Supported Applications Identified.

---

# Step 3 – Review Existing Conditional Access Policies

Navigate:

```text
Protection

↓

Conditional Access
```

Expected Result:

Policies Visible.

---

# Step 4 – Create Session Security Test Group

Create:

```text
CAE-Test-Users
```

Expected Result:

Pilot Group Available.

---

# Step 5 – Create Session Control Policy

Configure:

```text
All Cloud Apps
```

Session Controls:

```text
Sign-In Frequency
```

Expected Result:

Session Policy Created.

---

# Step 6 – Configure Sign-In Frequency

Set:

```text
12 Hours
```

Expected Result:

Session Renewal Requirement Configured.

---

# Step 7 – Configure Persistent Browser Session Settings

Select:

```text
Never Persistent
```

Expected Result:

Browser Session Restricted.

---

# Step 8 – Review Authentication Context

Review:

✅ User Identity

✅ Device Trust

✅ Authentication Method

Expected Result:

Session Attributes Understood.

---

# Step 9 – Sign In As Test User

Authenticate:

```text
Microsoft 365
```

Expected Result:

Session Established.

---

# Step 10 – Review Active Session

Validate:

✅ Authentication Method

✅ Device State

✅ Session Information

Expected Result:

Access Active.

---

# Step 11 – Simulate Token Revocation

Navigate:

```text
Users

↓

Revoke Sessions
```

Expected Result:

User Sessions Invalidated.

---

# Step 12 – Validate Reauthentication

Attempt Resource Access.

Expected Result:

New Authentication Required.

---

# Step 13 – Review Sign-In Logs

Navigate:

```text
Monitoring

↓

Sign-In Logs
```

Expected Result:

Session Events Recorded.

---

# Step 14 – Analyze Session Security Posture

Review:

✅ Session Lifetime

✅ Session Revocation

✅ Authentication Strength

✅ Trust Signals

Expected Result:

Session Security Evaluated.

---

# Step 15 – Document Secure Session Design

Include:

✅ Session Controls

✅ Revocation Events

✅ Authentication Events

✅ Security Recommendations

Expected Result:

Session Security Architecture Completed.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes AuditLog.Read.All,User.Read.All
```

---

## View Users

```powershell
Get-MgUser
```

---

## Review Sign-In Logs

```powershell
Get-MgAuditLogSignIn `
-Top 100
```

---

## Review Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## Review Risky Sign-Ins

```powershell
Get-MgAuditLogSignIn `
-Filter "riskLevelAggregated ne 'none'"
```

---

## Revoke User Sessions

```powershell
Revoke-MgUserSignInSession `
-UserId user@contoso.com
```

---

## Verify User Information

```powershell
Get-MgUser `
-UserId user@contoso.com
```

---

## Export Sign-In Events

```powershell
Get-MgAuditLogSignIn |
Export-Csv SignInLogs.csv
```

---

## Export Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy |
Export-Csv CAPolicies.csv
```

---

## Export User Inventory

```powershell
Get-MgUser |
Export-Csv Users.csv
```

---

## Review Device Information

```powershell
Get-MgDevice
```

---

# 🎨 Continuous Access Evaluation Flow

```mermaid
sequenceDiagram

participant User
participant Application
participant EntraID
participant CAE

User->>Application: Access Resource

Application->>EntraID: Validate Session

CAE->>EntraID: Evaluate Risk

EntraID-->>Application: Continue Session

Note over CAE: Risk Change Detected

CAE->>EntraID: Token Revocation

EntraID-->>User: Reauthentication Required
```

---

# 🎨 Token Revocation Workflow

```mermaid
flowchart TD

A["User Session"]

--> B["Risk Event"]

--> C["Token Revocation"]

--> D["Session Invalidated"]

--> E["User Reauthentication"]

--> F["New Access Decision"]
```

---

# 🎨 Adaptive Session Security Architecture

```mermaid
flowchart LR

A["Identity"]

--> D["Trust Evaluation"]

B["Device"]

--> D

C["Risk Signals"]

--> D

D

--> E["CAE"]

E

--> F["Allow"]

E

--> G["Challenge"]

E

--> H["Revoke"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement secure adaptive session security controls.

---

### Deploy

✅ Session Control Policy

✅ Sign-In Frequency

✅ Browser Session Restrictions

✅ Session Revocation

✅ Sign-In Monitoring

✅ Session Security Review

✅ CAE Validation

Expected Result:

Adaptive Session Security Environment Operational.

---

# ✅ Validation

---

## Validation 1

Session Control Policy Created

Expected:

```text
PASS
```

---

## Validation 2

Sign-In Frequency Configured

Expected:

```text
PASS
```

---

## Validation 3

Session Revocation Successful

Expected:

```text
PASS
```

---

## Validation 4

Reauthentication Triggered

Expected:

```text
PASS
```

---

## Validation 5

CAE Concepts Understood

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab15-01-ConditionalAccessPolicies.png

Lab15-02-SessionControlPolicy.png

Lab15-03-SignInFrequency.png

Lab15-04-BrowserSessionControl.png

Lab15-05-TestUserLogin.png

Lab15-06-ActiveSession.png

Lab15-07-RevokeSessions.png

Lab15-08-ReauthenticationPrompt.png

Lab15-09-SignInLogs.png

Lab15-10-RiskEvaluation.png

Lab15-11-CAEArchitecture.png

Lab15-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-15-CAE-Session-Security

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Session Not Revoked Immediately

Cause:

Application Does Not Support CAE

Resolution:

Verify CAE-Compatible Application Usage.

---

## Issue

Sign-In Frequency Not Triggering

Cause:

Policy Scope Incorrect

Resolution:

Review User And Application Assignments.

---

## Issue

Conditional Access Session Controls Missing

Cause:

Licensing Requirements

Resolution:

Verify Entra ID P1/P2 Licensing.

---

## Issue

User Continues Accessing Application

Cause:

Cached Session Token

Resolution:

Perform Manual Session Revocation.

```powershell
Revoke-MgUserSignInSession `
-UserId user@contoso.com
```

---

## Issue

CAE Events Not Visible

Cause:

Limited Testing Scope

Resolution:

Generate Additional Authentication Events.

---

# 🏆 Lessons Learned

✅ Authentication does not end at sign-in

✅ Continuous Access Evaluation improves security posture

✅ Token revocation protects against session abuse

✅ Session controls strengthen Zero Trust

✅ Real-time enforcement reduces attacker dwell time

✅ Adaptive session security reduces risk exposure

✅ Identity trust must be continuously evaluated

✅ CAE is a critical building block of Microsoft Zero Trust architecture

---

# 📚 Further Learning Resources

## Microsoft Learn

### Continuous Access Evaluation

https://learn.microsoft.com/entra/identity/conditional-access/concept-continuous-access-evaluation

### Conditional Access Session Controls

https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-session

### Authentication Session Management

https://learn.microsoft.com/entra/identity/authentication/

### Token Fundamentals

https://learn.microsoft.com/entra/identity-platform/access-tokens

### Microsoft Zero Trust

https://learn.microsoft.com/security/zero-trust/

### Identity Protection

https://learn.microsoft.com/entra/id-protection/

### Conditional Access

https://learn.microsoft.com/entra/identity/conditional-access/

---

# ✅ Lab Completion Checklist

- [ ] CAE Concepts Reviewed
- [ ] Session Control Policy Created
- [ ] Sign-In Frequency Configured
- [ ] Browser Session Restrictions Applied
- [ ] Test User Authenticated
- [ ] Session Revocation Tested
- [ ] Reauthentication Validated
- [ ] Sign-In Logs Reviewed
- [ ] Automation Commands Executed
- [ ] Session Security Evaluated
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 16 – Microsoft Entra ID Protection & Risk Management

Topics:

✅ Risky Users

✅ Risky Sign-Ins

✅ Identity Protection

✅ User Risk Policies

✅ Sign-In Risk Policies

✅ Risk Detection Analytics

✅ Identity Threat Response

✅ Identity Risk Governance
