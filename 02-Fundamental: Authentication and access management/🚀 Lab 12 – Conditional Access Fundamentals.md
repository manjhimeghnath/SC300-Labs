# 🚀 Lab 12 – Conditional Access Fundamentals
## 🛡 Building Zero Trust Access Controls Using Intelligent Policy Enforcement

> *"Conditional Access is the policy engine of Microsoft Entra ID. It transforms identity into a security control by evaluating every sign-in based on risk, context, user, device, application, and location."*

---

# 📋 Executive Summary

This lab focuses on Microsoft Entra Conditional Access, the cornerstone of Zero Trust security architecture.

You will gain hands-on experience implementing:

✅ Conditional Access Policies

✅ Named Locations

✅ User Assignments

✅ Application Assignments

✅ Device Conditions

✅ Grant Controls

✅ Session Controls

✅ Zero Trust Access Foundations

By the end of this lab, you will understand how Microsoft Entra continuously evaluates access requests and dynamically applies security controls based on contextual risk signals.

This lab prepares you for:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Zero Trust Architect

✅ Identity Security Engineer

✅ IAM Consultant

✅ Microsoft Security Evangelist

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Create Conditional Access Policies

✅ Configure Named Locations

✅ Assign Policies To Users

✅ Protect Applications

✅ Configure Device-Based Conditions

✅ Implement Grant Controls

✅ Configure Session Controls

✅ Design Zero Trust Access Models

✅ Monitor Policy Effectiveness

---

# 🎨 Conditional Access Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Zero Trust Purple | #5C2D91 | Conditional Access Controls |
| 🟢 Trusted Access Green | #107C10 | Approved Access |
| 🟠 Conditional Orange | #FFB900 | Policy Evaluation |
| 🔴 Security Red | #D13438 | Access Restrictions |
| 🌊 Trust Cyan | #06B6D4 | Identity Signals |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Access Workspace | #1E293B | Access Control Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║            CONDITIONAL ACCESS FUNDAMENTALS LAB                  ║
║                                                                    ║
║     Evaluate → Verify → Enforce → Protect → Monitor             ║
║                                                                    ║
║         Building The Foundation Of Zero Trust Access            ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Conditional Access Matters

Traditional security relied upon:

✅ Network Boundaries

✅ VPN Access

✅ Trusted Internal Networks

Modern organizations operate:

✅ Cloud Applications

✅ Remote Workers

✅ Mobile Devices

✅ Hybrid Workforces

Security decisions must now consider:

```text
Who?

What?

Where?

When?

How?
```

Conditional Access answers these questions dynamically.

---

# 🌍 Enterprise Business Scenario

A global organization requires:

✅ Microsoft 365 Access

✅ Remote Access

✅ SaaS Application Security

✅ Device Security Enforcement

✅ MFA Enforcement

✅ Risk-Based Access

Security leadership mandates:

```text
Never Trust

Always Verify
```

Conditional Access becomes the policy engine enforcing Zero Trust.

---

# 🏗 Zero Trust Conditional Access Architecture

```mermaid
flowchart LR

A["👤 User"]

--> B["☁️ Microsoft Entra ID"]

B

--> C["📊 Signal Collection"]

C

--> D["🛡 Conditional Access"]

D

--> E["✅ Allow"]

D

--> F["📱 Require MFA"]

D

--> G["❌ Block Access"]
```

---

# 📖 Core Concepts

---

# 🛡 Conditional Access Policies

Conditional Access evaluates:

✅ User Identity

✅ Device State

✅ Location

✅ Application

✅ Risk Signals

Policies decide whether access should be:

✅ Allowed

✅ Blocked

✅ Challenged

---

# 🌍 Named Locations

Named Locations define:

✅ Trusted Locations

✅ Corporate Offices

✅ Public Networks

✅ Geographic Regions

Examples:

```text
India Headquarters

Corporate VPN

Trusted IP Range
```

---

# 👤 User Assignments

Conditional Access can target:

✅ All Users

✅ Specific Users

✅ Groups

✅ Administrative Accounts

Purpose:

Scope policy enforcement.

---

# 📦 Application Assignments

Policies can protect:

✅ Microsoft 365

✅ Azure Portal

✅ Salesforce

✅ ServiceNow

✅ Custom Applications

Purpose:

Application-level protection.

---

# 💻 Device Conditions

Conditions may include:

✅ Hybrid Joined Device

✅ Compliant Device

✅ Managed Device

✅ Risky Device

Purpose:

Restrict access to trusted devices.

---

# ✅ Grant Controls

Grant Controls determine:

✅ Require MFA

✅ Require Compliant Device

✅ Require Hybrid Joined Device

✅ Require Authentication Strength

Purpose:

Define security requirements.

---

# 🔄 Session Controls

Session Controls manage:

✅ Sign-In Frequency

✅ Persistent Browser Sessions

✅ Continuous Access Evaluation

✅ Application Restrictions

Purpose:

Control session behavior.

---

# 🏛 Zero Trust Access Foundation

Zero Trust Principles:

✅ Verify Explicitly

✅ Use Least Privilege

✅ Assume Breach

Conditional Access is:

```text
The Enforcement Engine
Of Zero Trust
```

---

# 🏗 Conditional Access Decision Engine

```mermaid
mindmap
  root((Conditional Access))
    Users
    Groups
    Applications
    Locations
    Devices
    Risk Signals
    Authentication
    Sessions
```

---

# 🎯 Lab Name

Conditional Access Fundamentals

---

# 🔧 Prerequisites

## Cloud Requirements

✅ Microsoft Entra ID Tenant

✅ Microsoft 365 Developer Subscription

✅ Test User Accounts

✅ Global Administrator

---

## Licensing Requirements

Recommended:

✅ Microsoft Entra ID P1

or

✅ Microsoft 365 E5 Trial

---

## Previous Labs

✅ Lab 01 – Active Directory Foundation

✅ Lab 02 – Microsoft Entra ID Fundamentals

✅ Lab 03 – User Lifecycle Management

✅ Lab 04 – Group Management Deep Dive

✅ Lab 05 – Entra Connect & Hybrid Identity

✅ Lab 06 – Hybrid Authentication Architecture

✅ Lab 07 – Identity Troubleshooting

✅ Lab 08 – Modern Authentication Deep Dive

✅ Lab 09 – MFA & Authentication Methods

✅ Lab 10 – Passwordless Authentication

✅ Lab 11 – SSPR & Account Recovery

---

## Recommended Test Accounts

```text
John.Admin

Sarah.HR

Mike.IT

TestUser01
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft 365 Developer Tenant

✅ Test Security Groups

✅ Test Applications

✅ Report-Only Mode Initially

✅ Pilot User Population

Avoid:

❌ Production Tenant Testing

❌ Applying Policies To Global Administrators

❌ Blocking Policies Without Validation

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Conditional Access

Navigate:

```text
Microsoft Entra Admin Center

↓

Protection

↓

Conditional Access
```

Expected Result:

Conditional Access Dashboard Visible.

---

# Step 2 – Review Existing Policies

Review:

✅ Existing Policies

✅ Policy Status

✅ Assigned Users

Expected Result:

Policy Inventory Available.

---

# Step 3 – Create Named Location

Navigate:

```text
Named Locations

↓

IP Ranges Location
```

Create:

```text
Corporate Office
```

Expected Result:

Named Location Created.

---

# Step 4 – Create Test User Group

Create:

```text
CA-Test-Users
```

Add:

```text
TestUser01
```

Expected Result:

User Group Created.

---

# Step 5 – Create Conditional Access Policy

Navigate:

```text
Conditional Access

↓

Create New Policy
```

Name:

```text
Require MFA For Microsoft 365
```

Expected Result:

Policy Configuration Begins.

---

# Step 6 – Configure User Assignment

Include:

```text
CA-Test-Users
```

Exclude:

```text
Global Administrators
```

Expected Result:

User Scope Defined.

---

# Step 7 – Configure Application Assignment

Select:

```text
Microsoft 365
```

Expected Result:

Application Protected.

---

# Step 8 – Configure Location Condition

Include:

```text
Any Location
```

Exclude:

```text
Corporate Office
```

Expected Result:

Location Rules Applied.

---

# Step 9 – Configure Device Condition

Review:

✅ Device Compliance

✅ Hybrid Join State

✅ Managed Device Status

Expected Result:

Device Logic Understood.

---

# Step 10 – Configure Grant Controls

Select:

```text
Require MFA
```

Expected Result:

Authentication Challenge Configured.

---

# Step 11 – Configure Session Control

Configure:

```text
Sign-In Frequency
```

Example:

```text
Every 12 Hours
```

Expected Result:

Session Control Enabled.

---

# Step 12 – Enable Report-Only Mode

Select:

```text
Report Only
```

Expected Result:

Policy Simulated Safely.

---

# Step 13 – Review Sign-In Logs

Navigate:

```text
Monitoring

↓

Sign-In Logs
```

Review:

✅ Conditional Access

✅ Policy Evaluation

✅ User Impact

Expected Result:

Policy Evaluation Visible.

---

# Step 14 – Validate Impact

Sign In With:

```text
TestUser01
```

Expected Result:

Conditional Access Evaluation Occurs.

---

# Step 15 – Enable Policy

Change:

```text
Report Only

↓

On
```

Expected Result:

Policy Enforced.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Policy.Read.All,Policy.ReadWrite.ConditionalAccess
```

---

## View Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## View Named Locations

```powershell
Get-MgIdentityConditionalAccessNamedLocation
```

---

## Export Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy |
Export-Csv CAPolicies.csv
```

---

## View Sign-In Logs

```powershell
Get-MgAuditLogSignIn `
-Top 50
```

---

## Export Sign-In Activity

```powershell
Get-MgAuditLogSignIn `
-Top 100 |
Export-Csv SignInActivity.csv
```

---

## View Authentication Method Registration

```powershell
Get-MgReportAuthenticationMethodUserRegistrationDetail
```

---

## View User Details

```powershell
Get-MgUser
```

---

## Export User Inventory

```powershell
Get-MgUser |
Export-Csv Users.csv
```

---

## Review Group Membership

```powershell
Get-MgGroup
```

---

# 🎨 Conditional Access Evaluation Flow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant PolicyEngine
participant Application

User->>Application: Sign-In Request

Application->>EntraID: Authentication Request

EntraID->>PolicyEngine: Evaluate Signals

PolicyEngine-->>EntraID: Require MFA

EntraID-->>User: MFA Challenge

User-->>EntraID: Success

EntraID-->>Application: Access Granted
```

---

# 🎨 Zero Trust Decision Model

```mermaid
flowchart TD

A["User Sign-In"]

--> B["Identity Evaluation"]

--> C["Device Evaluation"]

--> D["Location Evaluation"]

--> E["Risk Evaluation"]

--> F["Conditional Access"]

--> G["Allow"]

F

--> H["Challenge"]

F

--> I["Block"]
```

---

# 🎨 Conditional Access Architecture

```mermaid
flowchart LR

A["Users"]

--> B["Conditional Access Engine"]

C["Applications"]

--> B

D["Devices"]

--> B

E["Locations"]

--> B

F["Risk Signals"]

--> B

B

--> G["Grant Controls"]

B

--> H["Session Controls"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement a production-style Conditional Access policy.

---

### Deploy

✅ Named Location

✅ User Group

✅ Application Assignment

✅ MFA Requirement

✅ Session Controls

✅ Sign-In Validation

✅ Policy Monitoring

Expected Result:

Zero Trust Access Policy Operational.

---

# ✅ Validation

---

## Validation 1

Named Location Created

Expected:

```text
PASS
```

---

## Validation 2

Conditional Access Policy Created

Expected:

```text
PASS
```

---

## Validation 3

Application Assignment Configured

Expected:

```text
PASS
```

---

## Validation 4

MFA Enforcement Working

Expected:

```text
PASS
```

---

## Validation 5

Sign-In Logs Reviewed

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab12-01-ConditionalAccessDashboard.png

Lab12-02-NamedLocation.png

Lab12-03-TestGroup.png

Lab12-04-PolicyCreation.png

Lab12-05-UserAssignment.png

Lab12-06-ApplicationAssignment.png

Lab12-07-GrantControls.png

Lab12-08-SessionControls.png

Lab12-09-ReportOnlyMode.png

Lab12-10-SignInLogs.png

Lab12-11-PolicyEvaluation.png

Lab12-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-12-Conditional-Access-Fundamentals

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

User Cannot Sign In

Cause:

Policy Too Restrictive

Resolution:

Use Report-Only Mode First.

---

## Issue

MFA Not Triggered

Cause:

Scope Misconfiguration

Resolution:

Verify User And Group Assignments.

---

## Issue

Named Location Not Applied

Cause:

Incorrect IP Configuration

Resolution:

Review Trusted IP Ranges.

---

## Issue

Policy Has No Effect

Cause:

Policy Disabled

Resolution:

Verify Policy State.

---

## Issue

Administrator Locked Out

Cause:

Policy Applied To Global Admin

Resolution:

Always Exclude Emergency Accounts.

---

# 🏆 Lessons Learned

✅ Conditional Access is the enforcement engine of Zero Trust

✅ Policies evaluate contextual signals

✅ Named Locations reduce unnecessary prompts

✅ Device conditions improve trust decisions

✅ Grant Controls define security requirements

✅ Session Controls improve ongoing security

✅ Report-Only Mode minimizes implementation risk

✅ Conditional Access is one of the most important capabilities in Microsoft Entra ID and SC-300

---

# 📚 Further Learning Resources

## Microsoft Learn

### Conditional Access Overview

https://learn.microsoft.com/entra/identity/conditional-access/overview

### Named Locations

https://learn.microsoft.com/entra/identity/conditional-access/location-condition

### Grant Controls

https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-grant

### Session Controls

https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-session

### Zero Trust Identity

https://learn.microsoft.com/security/zero-trust/identity

### Conditional Access Templates

https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-policy-common

---

# ✅ Lab Completion Checklist

- [ ] Conditional Access Dashboard Reviewed
- [ ] Named Location Created
- [ ] Test Group Created
- [ ] Policy Created
- [ ] User Assignment Configured
- [ ] Application Assignment Configured
- [ ] Grant Controls Configured
- [ ] Session Controls Configured
- [ ] Report-Only Mode Tested
- [ ] Policy Enabled
- [ ] Sign-In Logs Reviewed
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 13 – Advanced Conditional Access & Risk-Based Access Control

Topics:

✅ Sign-In Risk Policies

✅ User Risk Policies

✅ Authentication Strength Policies

✅ Device Filters

✅ Continuous Access Evaluation

✅ Adaptive Access Control

✅ Risk-Based MFA

✅ Zero Trust Enforcement Architecture
