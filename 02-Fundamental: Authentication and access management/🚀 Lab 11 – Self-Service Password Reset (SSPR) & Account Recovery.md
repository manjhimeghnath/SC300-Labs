# 🚀 Lab 11 – Self-Service Password Reset (SSPR) & Account Recovery
## 🔄 Building Identity Resilience Through Secure Self-Service Password Recovery

> *"Modern identity security is not just about preventing account compromise. It is equally about ensuring users can securely recover access when problems occur."*

---

# 📋 Executive Summary

This lab focuses on Self-Service Password Reset (SSPR), Password Writeback, Recovery Methods, Registration Campaigns, and Hybrid Account Recovery using Microsoft Entra ID.

You will gain hands-on experience implementing:

✅ Self-Service Password Reset

✅ Password Writeback

✅ Registration Campaigns

✅ Recovery Methods

✅ User Self-Service

✅ Hybrid Password Management

✅ Account Recovery Workflows

✅ Identity Resilience Strategies

By the end of this lab, you will understand how organizations reduce helpdesk dependency, improve user productivity, and strengthen identity resilience through modern password recovery solutions.

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Identity Security Engineering

✅ Hybrid Identity Administration

✅ Zero Trust Architecture

✅ Enterprise IAM Operations

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Configure Self-Service Password Reset

✅ Enable Password Writeback

✅ Deploy Registration Campaigns

✅ Configure Recovery Methods

✅ Test User Self-Service Recovery

✅ Manage Hybrid Password Operations

✅ Design Account Recovery Processes

✅ Build Identity Resilience Frameworks

✅ Monitor Recovery Activities

---

# 🎨 SSPR & Account Recovery Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Recovery Purple | #5C2D91 | Account Recovery |
| 🟢 Success Green | #107C10 | Password Reset Success |
| 🟠 Identity Orange | #FFB900 | Identity Recovery |
| 🔴 Security Red | #D13438 | Identity Protection |
| 🌊 Resilience Cyan | #06B6D4 | Business Continuity |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Recovery Workspace | #1E293B | Identity Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║      SELF-SERVICE PASSWORD RESET & ACCOUNT RECOVERY LAB         ║
║                                                                    ║
║      Register → Verify → Recover → Reset → Access              ║
║                                                                    ║
║       Building Enterprise Identity Resilience                  ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why SSPR Matters

Password-related issues are responsible for:

✅ Help Desk Tickets

✅ User Downtime

✅ Productivity Loss

✅ IT Operational Costs

Common scenarios include:

❌ Forgotten Passwords

❌ Locked Accounts

❌ Password Expiration

❌ Remote Worker Support Issues

SSPR enables:

```text
User Recovery

Without Help Desk Dependency
```

Benefits:

✅ Improved Security

✅ Reduced Costs

✅ Better User Experience

✅ Faster Recovery

✅ Identity Resilience

---

# 🌍 Enterprise Business Scenario

A global organization with:

✅ 20,000 Employees

✅ Hybrid Identity

✅ Remote Workforce

✅ Microsoft 365

Experiences:

✅ Frequent Password Resets

✅ Remote User Recovery Requests

✅ High Helpdesk Costs

The organization implements:

✅ SSPR

✅ Password Writeback

✅ Registration Campaigns

✅ Strong Recovery Verification

To improve identity resilience.

---

# 🏗 Identity Recovery Architecture

```mermaid
flowchart LR

A["👤 User"]

--> B["🔐 Forgot Password"]

--> C["✅ Identity Verification"]

--> D["🔄 Password Reset"]

--> E["☁️ Entra ID"]

E

--> F["🏢 Active Directory"]

--> G["✅ Access Restored"]
```

---

# 📖 Core Concepts

---

# 🔄 Self-Service Password Reset (SSPR)

SSPR enables users to:

✅ Reset Forgotten Passwords

✅ Unlock Accounts

✅ Recover Access

Without:

✅ Help Desk Intervention

Purpose:

Improve user productivity.

---

# 🔁 Password Writeback

Password Writeback enables:

✅ Cloud Password Reset

✅ Synchronization Back To Active Directory

Benefits:

✅ Hybrid Identity Support

✅ Unified Password Management

✅ Consistent User Experience

---

# 📢 Registration Campaigns

Registration Campaigns encourage users to:

✅ Register Authentication Methods

✅ Configure MFA

✅ Prepare Recovery Options

Purpose:

Improve recovery readiness.

---

# 📱 Recovery Methods

Supported methods include:

✅ Microsoft Authenticator

✅ Mobile Number

✅ Alternate Email

✅ Security Questions

✅ Temporary Access Pass

Purpose:

Verify user identity.

---

# 👤 User Self-Service

Users can:

✅ Reset Passwords

✅ Manage Methods

✅ Update Recovery Information

Purpose:

Reduce support dependency.

---

# 🏢 Hybrid Password Management

Supports:

✅ Active Directory

✅ Microsoft Entra ID

✅ Microsoft 365

Purpose:

Single Identity Experience.

---

# 🛠 Account Recovery Workflow

Includes:

✅ Verification

✅ Authentication

✅ Recovery

✅ Validation

Purpose:

Restore user access securely.

---

# 🛡 Identity Resilience Strategy

Focuses on:

✅ User Preparedness

✅ Recovery Readiness

✅ Business Continuity

✅ Identity Security

Purpose:

Reduce disruption.

---

# 🏗 SSPR Architecture

```mermaid
mindmap
  root((SSPR))
    Self-Service
    Password Writeback
    MFA Registration
    Recovery Methods
    User Self-Service
    Hybrid Identity
    Identity Resilience
```

---

# 🎯 Lab Name

Self-Service Password Reset (SSPR) & Account Recovery

---

# 🔧 Prerequisites

## Cloud Requirements

✅ Microsoft Entra ID Tenant

✅ Microsoft 365 Developer Subscription

✅ Global Administrator

✅ Test Users

---

## Hybrid Requirements

✅ Active Directory Domain

✅ Microsoft Entra Connect

✅ Password Hash Synchronization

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

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft 365 Developer Program

✅ Existing Hybrid Lab

✅ Test Users

✅ Trial Licenses

✅ Single Domain Controller

Avoid:

❌ Additional Azure Resources

❌ Multiple Recovery Platforms

❌ Production User Testing

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Password Reset Configuration

Navigate:

```text
Microsoft Entra Admin Center

↓

Protection

↓

Password Reset
```

Expected Result:

SSPR Settings Visible.

---

# Step 2 – Enable SSPR

Configure:

```text
Selected Users
```

Select:

```text
SSPR-Test-Users
```

Expected Result:

SSPR Enabled.

---

# Step 3 – Configure Authentication Methods

Select:

```text
Two Methods Required
```

Enable:

✅ Mobile Phone

✅ Microsoft Authenticator

✅ Email

Expected Result:

Recovery Methods Configured.

---

# Step 4 – Configure Registration Requirement

Enable:

```text
Require Users To Register
```

Expected Result:

Registration Enforcement Enabled.

---

# Step 5 – Configure Notification Settings

Enable:

✅ Notify Users

✅ Notify Administrators

Expected Result:

Notifications Operational.

---

# Step 6 – Configure Password Writeback

Navigate:

```text
Entra Connect

↓

Optional Features
```

Enable:

```text
Password Writeback
```

Expected Result:

Writeback Configured.

---

# Step 7 – Perform Initial Synchronization

Execute Delta Sync.

Expected Result:

Configuration Synchronized.

---

# Step 8 – Register Authentication Methods

Login As Test User:

Navigate:

```text
https://aka.ms/mfasetup
```

Configure:

✅ Mobile Phone

✅ Authenticator App

Expected Result:

Methods Registered.

---

# Step 9 – Configure Registration Campaign

Navigate:

```text
Protection

↓

Authentication Methods

↓

Registration Campaign
```

Enable:

```text
Microsoft Authenticator Registration
```

Expected Result:

Campaign Configured.

---

# Step 10 – Simulate Forgotten Password

Navigate:

```text
https://passwordreset.microsoftonline.com
```

Select:

```text
Forgot My Password
```

Expected Result:

Recovery Workflow Starts.

---

# Step 11 – Verify Identity

Complete:

✅ Mobile Verification

✅ Microsoft Authenticator Challenge

Expected Result:

Identity Verified.

---

# Step 12 – Reset Password

Enter:

```text
New Password
```

Expected Result:

Password Reset Successful.

---

# Step 13 – Validate Active Directory Writeback

Verify:

✅ Password Updated In AD

✅ Cloud Sign-In Functional

Expected Result:

Writeback Successful.

---

# Step 14 – Review Audit Logs

Navigate:

```text
Monitoring

↓

Audit Logs
```

Review:

✅ Reset Activity

✅ User Details

✅ Recovery Events

Expected Result:

Recovery Events Recorded.

---

# Step 15 – Review Identity Resilience Readiness

Assess:

✅ Registration Coverage

✅ Recovery Readiness

✅ Password Reset Success

Expected Result:

Identity Recovery Posture Evaluated.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Policy.Read.All,AuditLog.Read.All
```

---

## Review Authentication Registration Status

```powershell
Get-MgReportAuthenticationMethodUserRegistrationDetail
```

---

## Export Registration Status

```powershell
Get-MgReportAuthenticationMethodUserRegistrationDetail |
Export-Csv RegistrationStatus.csv
```

---

## Review User Authentication Methods

```powershell
Get-MgUserAuthenticationMethod `
-UserId user@contoso.com
```

---

## Review Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit `
-Top 100
```

---

## Review Sign-In Logs

```powershell
Get-MgAuditLogSignIn `
-Top 50
```

---

## Check ADSync Scheduler

```powershell
Get-ADSyncScheduler
```

---

## Perform Delta Synchronization

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

---

## Perform Initial Synchronization

```powershell
Start-ADSyncSyncCycle -PolicyType Initial
```

---

## Verify Writeback Services

```powershell
Get-Service ADSync
```

---

## Export Audit Activity

```powershell
Get-MgAuditLogDirectoryAudit |
Export-Csv SSPR-Audit.csv
```

---

# 🎨 SSPR Workflow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant RecoveryMethod
participant ActiveDirectory

User->>EntraID: Forgot Password

EntraID->>RecoveryMethod: Verify Identity

RecoveryMethod-->>EntraID: Verification Success

EntraID->>ActiveDirectory: Password Writeback

ActiveDirectory-->>EntraID: Password Updated

EntraID-->>User: Access Restored
```

---

# 🎨 Password Writeback Flow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant EntraConnect
participant AD

User->>EntraID: Password Reset

EntraID->>EntraConnect: Password Change

EntraConnect->>AD: Writeback Password

AD-->>EntraConnect: Success

EntraConnect-->>EntraID: Completed
```

---

# 🎨 Identity Resilience Framework

```mermaid
flowchart LR

A["Registration"]

--> B["Recovery Methods"]

--> C["Verification"]

--> D["Password Reset"]

--> E["Access Restoration"]

--> F["Business Continuity"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement end-to-end password recovery and writeback.

---

### Deploy

✅ SSPR

✅ Authentication Methods

✅ Password Writeback

✅ Registration Campaign

✅ Recovery Workflow

✅ Audit Monitoring

✅ Identity Resilience Assessment

Expected Result:

Enterprise Account Recovery Solution Operational.

---

# ✅ Validation

---

## Validation 1

SSPR Enabled

Expected:

```text
PASS
```

---

## Validation 2

Recovery Methods Registered

Expected:

```text
PASS
```

---

## Validation 3

Password Writeback Configured

Expected:

```text
PASS
```

---

## Validation 4

Password Reset Successful

Expected:

```text
PASS
```

---

## Validation 5

Audit Events Captured

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab11-01-SSPRConfiguration.png

Lab11-02-AuthenticationMethods.png

Lab11-03-RegistrationPolicy.png

Lab11-04-RegistrationCampaign.png

Lab11-05-PasswordWriteback.png

Lab11-06-UserRegistration.png

Lab11-07-ForgotPasswordPortal.png

Lab11-08-RecoveryVerification.png

Lab11-09-PasswordResetSuccess.png

Lab11-10-WritebackValidation.png

Lab11-11-AuditLogs.png

Lab11-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-11-SSPR-Account-Recovery

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Password Reset Option Unavailable

Cause:

SSPR Not Enabled

Resolution:

Verify SSPR User Scope.

---

## Issue

Recovery Methods Missing

Cause:

Registration Not Completed

Resolution:

Complete Authentication Method Registration.

---

## Issue

Password Writeback Fails

Cause:

Writeback Not Enabled

Resolution:

Enable Password Writeback In Entra Connect.

---

## Issue

Password Updated In Cloud Only

Cause:

Synchronization Issue

Resolution:

Run Delta Synchronization.

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

---

## Issue

User Cannot Reset Password

Cause:

Insufficient Recovery Methods

Resolution:

Require Multiple Authentication Methods.

---

# 🏆 Lessons Learned

✅ SSPR improves identity resilience

✅ Password Writeback supports hybrid environments

✅ Registration Campaigns improve readiness

✅ Recovery Methods enhance security

✅ Self-Service reduces helpdesk dependency

✅ Hybrid Identity requires password synchronization planning

✅ Recovery workflows support business continuity

✅ SSPR is a core Microsoft identity capability and SC-300 skill

---

# 📚 Further Learning Resources

## Microsoft Learn

### Self-Service Password Reset

https://learn.microsoft.com/entra/identity/authentication/concept-sspr-howitworks

### Password Writeback

https://learn.microsoft.com/entra/identity/authentication/concept-sspr-writeback

### Registration Campaigns

https://learn.microsoft.com/entra/identity/authentication/how-to-mfa-registration-campaign

### Authentication Methods

https://learn.microsoft.com/entra/identity/authentication/concept-authentication-methods

### Hybrid Identity

https://learn.microsoft.com/entra/identity/hybrid/

### Microsoft Entra Authentication

https://learn.microsoft.com/entra/identity/authentication/

---

# ✅ Lab Completion Checklist

- [ ] SSPR Enabled
- [ ] Recovery Methods Configured
- [ ] Registration Requirement Enabled
- [ ] Registration Campaign Configured
- [ ] Password Writeback Enabled
- [ ] Authentication Methods Registered
- [ ] Password Reset Tested
- [ ] Writeback Validated
- [ ] Audit Logs Reviewed
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 12 – Conditional Access Fundamentals

Topics:

✅ Conditional Access Policies

✅ Named Locations

✅ User Assignments

✅ Application Assignments

✅ Device Conditions

✅ Grant Controls

✅ Session Controls

✅ Zero Trust Access Foundation
