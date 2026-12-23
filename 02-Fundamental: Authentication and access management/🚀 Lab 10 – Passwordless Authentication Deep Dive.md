# 🚀 Lab 10 – Passwordless Authentication Deep Dive
## 🔑 Eliminating Passwords Through Modern, Phishing-Resistant Identity Security

> *"The strongest password is the one that does not exist. Passwordless authentication reduces phishing risk, improves user experience, and strengthens Zero Trust security."*

---

# 📋 Executive Summary

This lab focuses on Passwordless Authentication using Microsoft Entra ID and modern authentication technologies.

You will gain hands-on experience implementing:

✅ Windows Hello for Business

✅ Passkeys

✅ FIDO2 Security Keys

✅ Temporary Access Pass

✅ Authentication Strengths

✅ Passwordless Sign-In Experience

✅ Phishing-Resistant Authentication

✅ Enterprise Passwordless Architecture

By the end of this lab, you will understand how modern organizations eliminate traditional passwords while improving security and user experience.

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Zero Trust Architectures

✅ Identity Security Engineering

✅ Modern Authentication Deployments

✅ Passwordless Transformation Initiatives

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Deploy Windows Hello for Business

✅ Configure FIDO2 Security Keys

✅ Enable Passkeys

✅ Configure Temporary Access Pass

✅ Implement Authentication Strength Policies

✅ Design Passwordless Authentication Strategies

✅ Validate Phishing-Resistant Authentication

✅ Analyze Passwordless Sign-In Events

✅ Build Enterprise Passwordless Architectures

---

# 🎨 Passwordless Authentication Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Identity Platform |
| 🟣 Passwordless Purple | #5C2D91 | Passwordless Authentication |
| 🟢 Trust Green | #107C10 | Verified Identity |
| 🟠 Authentication Orange | #FFB900 | Authentication Methods |
| 🔴 Security Red | #D13438 | Identity Protection |
| 🌊 Modern Auth Cyan | #06B6D4 | Authentication Innovation |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Identity Workspace | #1E293B | Passwordless Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║          PASSWORDLESS AUTHENTICATION DEEP DIVE LAB              ║
║                                                                    ║
║      Verify → Authenticate → Trust → Access                     ║
║                                                                    ║
║         Building The Future Of Identity Security                ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Passwordless Authentication Matters

Traditional passwords introduce:

❌ Password Reuse

❌ Password Spray Attacks

❌ Credential Theft

❌ Phishing

❌ MFA Fatigue

❌ Password Reset Costs

Modern security requires:

```text
Passwordless

Phishing Resistant

Identity First
```

Benefits include:

✅ Stronger Security

✅ Improved User Experience

✅ Reduced Help Desk Calls

✅ Better Zero Trust Alignment

✅ Protection Against Credential Theft

---

# 🌍 Enterprise Business Scenario

A global enterprise with:

✅ 25,000 Employees

✅ Remote Workforce

✅ Mobile Devices

✅ Microsoft 365

✅ Azure Resources

Must reduce identity attacks caused by:

✅ Phishing

✅ Password Theft

✅ Credential Reuse

The organization adopts:

✅ Windows Hello for Business

✅ Passkeys

✅ FIDO2 Security Keys

✅ Authentication Strength Policies

To achieve passwordless authentication.

---

# 🏗 Passwordless Authentication Architecture

```mermaid
flowchart LR

A["👤 User"]

--> B["🪪 Windows Hello"]

A

--> C["🔑 FIDO2 Key"]

A

--> D["📱 Passkey"]

B

--> E["☁️ Microsoft Entra ID"]

C

--> E

D

--> E

E

--> F["✅ Passwordless Access"]
```

---

# 📖 Core Concepts

---

# 🪟 Windows Hello for Business

Windows Hello for Business uses:

✅ PIN

✅ Fingerprint

✅ Facial Recognition

✅ Trusted Platform Module (TPM)

Benefits:

✅ Passwordless Authentication

✅ Device Binding

✅ Strong Cryptography

---

# 📱 Passkeys

Passkeys provide:

✅ Passwordless Access

✅ Phishing Resistance

✅ Device-Based Authentication

✅ Public Key Cryptography

Supported on:

✅ Windows

✅ iOS

✅ Android

✅ macOS

---

# 🔑 FIDO2 Security Keys

FIDO2 enables:

✅ Hardware-Based Authentication

✅ Passwordless Login

✅ Phishing Resistance

Examples:

✅ USB Keys

✅ NFC Keys

✅ Bluetooth Keys

---

# 🎫 Temporary Access Pass

Temporary Access Pass (TAP):

✅ Time Limited

✅ One Time Use

✅ Bootstrap Authentication

Used to:

✅ Register Passwordless Methods

✅ Recover Accounts

✅ Onboard New Users

---

# 🛡 Authentication Strength Policies

Authentication Strengths enforce:

✅ MFA

✅ Passwordless MFA

✅ Phishing Resistant MFA

Examples:

```text
Passwordless MFA

Phishing Resistant MFA
```

---

# 🎯 Passwordless User Experience

Traditional Login:

```text
Username

↓

Password

↓

MFA

↓

Access
```

Passwordless Login:

```text
Biometric

↓

Verification

↓

Access
```

---

# 🔒 Phishing Resistant Authentication

Methods:

✅ FIDO2

✅ Passkeys

✅ Windows Hello For Business

Benefits:

✅ Credential Protection

✅ Replay Attack Protection

✅ MITM Protection

✅ Token Theft Reduction

---

# 🏗 Enterprise Passwordless Security Architecture

```mermaid
mindmap
  root((Passwordless))
    Windows Hello
    Passkeys
    FIDO2
    TAP
    Authentication Strengths
    Conditional Access
    Zero Trust
```

---

# 🎯 Lab Name

Passwordless Authentication Deep Dive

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

---

## Device Requirements

✅ Windows 11 Device

✅ Browser

✅ Smartphone

Optional:

✅ FIDO2 Security Key

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft Authenticator

✅ Passkeys

✅ Microsoft 365 Developer Program

✅ Windows Hello For Business

✅ Trial Licensing

Avoid:

❌ Purchasing Multiple Hardware Keys

❌ Production Tenant Testing

❌ Additional Azure Resources

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Authentication Methods Policies

Navigate:

```text
Microsoft Entra Admin Center

↓

Protection

↓

Authentication Methods
```

Expected Result:

Authentication Method Policies Visible.

---

# Step 2 – Enable Temporary Access Pass

Select:

```text
Temporary Access Pass
```

Configure:

```text
Enabled

All Users
```

Expected Result:

TAP Enabled.

---

# Step 3 – Generate Temporary Access Pass

Navigate:

```text
Users

↓

Authentication Methods

↓

Add Authentication Method

↓

Temporary Access Pass
```

Expected Result:

TAP Generated.

---

# Step 4 – Review FIDO2 Security Key Configuration

Navigate:

```text
Authentication Methods

↓

FIDO2 Security Key
```

Enable Policy.

Expected Result:

FIDO2 Available.

---

# Step 5 – Review Passkey Settings

Navigate:

```text
Authentication Methods

↓

Passkey (FIDO2)
```

Expected Result:

Passkey Configuration Available.

---

# Step 6 – Enable Windows Hello For Business

Navigate:

```text
Authentication Methods

↓

Windows Hello For Business
```

Enable:

```text
All Users
```

Expected Result:

WHfB Enabled.

---

# Step 7 – Configure Authentication Strength

Navigate:

```text
Protection

↓

Conditional Access

↓

Authentication Strengths
```

Select:

```text
Passwordless MFA
```

Expected Result:

Authentication Strength Available.

---

# Step 8 – Create Passwordless Test Group

Create:

```text
Passwordless-Lab-Users
```

Expected Result:

Pilot Group Available.

---

# Step 9 – Assign Authentication Strength

Apply:

```text
Passwordless-Lab-Users
```

Expected Result:

Passwordless Policy Assigned.

---

# Step 10 – Register Windows Hello

On Windows Device:

Navigate:

```text
Settings

↓

Accounts

↓

Sign-In Options
```

Configure:

✅ PIN

✅ Biometrics

Expected Result:

Windows Hello Operational.

---

# Step 11 – Validate Passwordless Sign-In

Authenticate With:

✅ PIN

or

✅ Biometric

Expected Result:

Passwordless Login Successful.

---

# Step 12 – Review Sign-In Logs

Navigate:

```text
Monitoring

↓

Sign-In Logs
```

Review:

✅ Authentication Method

✅ Passwordless Event

✅ Success Status

Expected Result:

Passwordless Event Visible.

---

# Step 13 – Review Authentication Methods Registration

Navigate:

```text
Reports

↓

Authentication Methods
```

Expected Result:

Registration Status Visible.

---

# Step 14 – Analyze Enterprise Passwordless Readiness

Review:

✅ Registration Coverage

✅ Authentication Strengths

✅ MFA Readiness

✅ User Adoption

Expected Result:

Implementation Strategy Defined.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Policy.Read.All,UserAuthenticationMethod.Read.All
```

---

## View Authentication Method Policies

```powershell
Get-MgPolicyAuthenticationMethodPolicy
```

---

## View Authentication Method Configurations

```powershell
Get-MgPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration
```

---

## Review Authentication Strengths

```powershell
Get-MgPolicyAuthenticationStrengthPolicy
```

---

## List Registered Authentication Methods

```powershell
Get-MgUserAuthenticationMethod `
-UserId user@contoso.com
```

---

## Review User Registration Details

```powershell
Get-MgReportAuthenticationMethodUserRegistrationDetail
```

---

## View Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## View Sign-In Logs

```powershell
Get-MgAuditLogSignIn `
-Top 50
```

---

## Export Passwordless Registration Report

```powershell
Get-MgReportAuthenticationMethodUserRegistrationDetail |
Export-Csv PasswordlessUsers.csv
```

---

## Export Sign-In Activity

```powershell
Get-MgAuditLogSignIn |
Export-Csv PasswordlessSignIns.csv
```

---

# 🎨 Passwordless Authentication Flow

```mermaid
sequenceDiagram

participant User
participant Device
participant EntraID

User->>Device: Face/Fingerprint/PIN

Device->>EntraID: Cryptographic Challenge

EntraID-->>Device: Verify Challenge

Device-->>User: Authentication Success
```

---

# 🎨 Windows Hello For Business Flow

```mermaid
sequenceDiagram

participant User
participant WindowsDevice
participant EntraID

User->>WindowsDevice: Biometric Verification

WindowsDevice->>EntraID: Key-Based Authentication

EntraID-->>WindowsDevice: Verified

WindowsDevice-->>User: Login Successful
```

---

# 🎨 Phishing Resistant Authentication Model

```mermaid
flowchart LR

A["Phishing Resistant Authentication"]

--> B["Windows Hello"]

A

--> C["Passkeys"]

A

--> D["FIDO2"]

B

--> E["Zero Trust Access"]

C

--> E

D

--> E
```

---

# 🧪 Hands-On Exercise

## Objective

Implement an enterprise passwordless authentication model.

---

### Deploy

✅ Temporary Access Pass

✅ Windows Hello For Business

✅ Authentication Strengths

✅ Passwordless Test Group

✅ Sign-In Validation

✅ Reporting

✅ Readiness Assessment

Expected Result:

Enterprise Passwordless Authentication Environment Operational.

---

# ✅ Validation

---

## Validation 1

Temporary Access Pass Created

Expected:

```text
PASS
```

---

## Validation 2

Windows Hello Enabled

Expected:

```text
PASS
```

---

## Validation 3

Authentication Strength Applied

Expected:

```text
PASS
```

---

## Validation 4

Passwordless Sign-In Successful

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
Lab10-01-AuthenticationMethods.png

Lab10-02-TemporaryAccessPass.png

Lab10-03-FIDO2Policy.png

Lab10-04-PasskeyConfiguration.png

Lab10-05-WindowsHelloForBusiness.png

Lab10-06-AuthenticationStrengths.png

Lab10-07-PasswordlessGroup.png

Lab10-08-WindowsHelloSetup.png

Lab10-09-PasswordlessSignIn.png

Lab10-10-SignInLogs.png

Lab10-11-RegistrationReport.png

Lab10-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-10-Passwordless-Authentication

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Windows Hello Registration Fails

Cause:

Unsupported Device

Resolution:

Verify TPM And Windows Version.

---

## Issue

Passkey Registration Not Available

Cause:

Policy Not Enabled

Resolution:

Review Authentication Methods Policy.

---

## Issue

Authentication Strength Not Applied

Cause:

Conditional Access Scope Issue

Resolution:

Review Target Group Assignment.

---

## Issue

User Still Prompted For Password

Cause:

Passwordless Not Enforced

Resolution:

Review Authentication Strength Policy.

---

## Issue

Sign-In Logs Missing Passwordless Events

Cause:

Replication Delay

Resolution:

Wait Several Minutes And Refresh Logs.

---

# 🏆 Lessons Learned

✅ Passwords remain a primary attack vector

✅ Windows Hello for Business enables strong authentication

✅ FIDO2 provides phishing-resistant authentication

✅ Passkeys improve usability and security

✅ Temporary Access Pass supports onboarding

✅ Authentication Strengths simplify policy management

✅ Passwordless authentication is a critical Zero Trust capability

✅ Passwordless deployment is a major SC-300 competency

---

# 📚 Further Learning Resources

## Microsoft Learn

### Windows Hello For Business

https://learn.microsoft.com/entra/identity/authentication/howto-authentication-passwordless-security-key-windows

### Passwordless Authentication

https://learn.microsoft.com/entra/identity/authentication/concept-authentication-passwordless

### Passkeys

https://learn.microsoft.com/entra/identity/authentication/how-to-enable-passkey

### FIDO2 Security Keys

https://learn.microsoft.com/entra/identity/authentication/how-to-enable-passkey-fido2

### Temporary Access Pass

https://learn.microsoft.com/entra/identity/authentication/howto-authentication-temporary-access-pass

### Authentication Strengths

https://learn.microsoft.com/entra/identity/authentication/concept-authentication-strengths

### Zero Trust Identity

https://learn.microsoft.com/security/zero-trust/identity

---

# ✅ Lab Completion Checklist

- [ ] Authentication Methods Reviewed
- [ ] Temporary Access Pass Enabled
- [ ] TAP Generated
- [ ] FIDO2 Reviewed
- [ ] Passkeys Reviewed
- [ ] Windows Hello Enabled
- [ ] Authentication Strength Configured
- [ ] Passwordless Group Created
- [ ] Passwordless Sign-In Tested
- [ ] Sign-In Logs Reviewed
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 11 – Self-Service Password Reset (SSPR) & Account Recovery

Topics:

✅ SSPR Configuration

✅ Password Writeback

✅ Registration Campaigns

✅ Recovery Methods

✅ User Self-Service

✅ Hybrid Password Management

✅ Account Recovery Workflows

✅ Identity Resilience Strategy
