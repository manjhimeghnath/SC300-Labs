# 🚀 Lab 06 – Hybrid Authentication Architecture
## 🔐 Designing Secure, Scalable, and Resilient Hybrid Authentication for the Enterprise

> *"Authentication is the front door of cybersecurity. A well-designed hybrid authentication strategy balances security, usability, scalability, resilience, and operational simplicity."*

---

# 📋 Executive Summary

This lab focuses on Microsoft Hybrid Authentication Architectures and explores the most common enterprise authentication methods used with Active Directory and Microsoft Entra ID.

You will gain hands-on experience with:

✅ Password Hash Synchronization (PHS)

✅ Pass-Through Authentication (PTA)

✅ Federation

✅ Seamless Single Sign-On (SSO)

✅ Authentication Decision Frameworks

✅ Identity Security Design

✅ Authentication Troubleshooting

✅ Enterprise Hybrid Authentication Strategies

This lab provides architect-level understanding required for:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Enterprise IAM Consultant

✅ Hybrid Identity Engineer

✅ Identity Security Architect

✅ Microsoft Security Evangelist

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Authentication Architecture Models

✅ Configure Password Hash Synchronization

✅ Configure Pass-Through Authentication

✅ Understand Federation Architecture

✅ Configure Seamless SSO

✅ Analyze Authentication Flows

✅ Design Hybrid Authentication Strategies

✅ Troubleshoot Authentication Issues

✅ Recommend Authentication Models for Customers

---

# 🎨 Hybrid Authentication Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Identity Platform |
| 🟣 Authentication Purple | #5C2D91 | Authentication Architecture |
| 🟢 Trust Green | #107C10 | Successful Authentication |
| 🟠 Federation Orange | #FFB900 | Trust Relationships |
| 🔴 Security Red | #D13438 | Identity Protection |
| 🌊 Identity Cyan | #06B6D4 | Authentication Flow |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Identity Workspace | #1E293B | Authentication Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║          HYBRID AUTHENTICATION ARCHITECTURE LAB                 ║
║                                                                    ║
║      Verify → Authenticate → Authorize → Access                 ║
║                                                                    ║
║       Designing Secure Enterprise Authentication                ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Hybrid Authentication Matters

Modern enterprises operate:

✅ Active Directory

✅ Microsoft Entra ID

✅ Microsoft 365

✅ Azure Resources

✅ SaaS Applications

✅ Third-Party Applications

The critical challenge:

```text
How Should Users Authenticate?
```

Authentication architecture directly impacts:

✅ Security

✅ Availability

✅ User Experience

✅ Compliance

✅ Operational Complexity

---

# 🌍 Enterprise Business Scenario

A multinational enterprise has:

```text
15,000 Employees

Global Workforce

Multiple Locations

Cloud Applications

Legacy Applications
```

The Identity Team must determine:

✅ Should passwords be synchronized?

✅ Should authentication remain on-premises?

✅ Should federation be used?

✅ How should SSO be enabled?

The decision impacts the entire security posture.

---

# 🏗 Hybrid Authentication Architecture

```mermaid
flowchart LR

A["🏢 Active Directory"]

--> B["🔄 Entra Connect"]

--> C["☁️ Microsoft Entra ID"]

C

--> D["📧 Microsoft 365"]

C

--> E["☁️ Azure"]

C

--> F["📦 SaaS Applications"]

G["👤 Users"]

--> C
```

---

# 📖 Core Concepts

---

# 🔐 Password Hash Synchronization (PHS)

PHS synchronizes:

✅ Password Hashes

✅ User Authentication Data

From:

```text
Active Directory
```

To:

```text
Microsoft Entra ID
```

Benefits:

✅ Simplest Deployment

✅ Highest Availability

✅ Lowest Operational Cost

✅ Recommended By Microsoft

---

# 🔑 Pass-Through Authentication (PTA)

PTA validates passwords:

✅ Against Active Directory

✅ In Real Time

Authentication remains:

```text
On-Premises
```

Benefits:

✅ No Password Hash Authentication In Cloud

✅ Faster Deployment Than Federation

✅ Supports Hybrid Environments

---

# 🌐 Federation

Federation uses:

✅ Active Directory Federation Services (AD FS)

✅ External Identity Providers

Authentication occurs:

```text
On Federation Servers
```

Benefits:

✅ Advanced Authentication Controls

✅ Legacy Enterprise Compatibility

Considerations:

✅ Highest Complexity

✅ Additional Infrastructure

✅ Increased Maintenance

---

# ⚡ Seamless Single Sign-On

Allows:

✅ Automatic Authentication

✅ Domain-Joined Devices

✅ Reduced Password Prompts

Benefits:

✅ Better User Experience

✅ Reduced Help Desk Calls

---

# 🎯 Authentication Decision Tree

```mermaid
flowchart TD

A["Authentication Requirement"]

--> B{"Need Advanced Federation?"}

B -- Yes --> C["Federation"]

B -- No --> D{"Verify Passwords On-Prem?"}

D -- Yes --> E["Pass-Through Authentication"]

D -- No --> F["Password Hash Synchronization"]

E --> G["Seamless SSO"]

F --> G
```

---

# 🛡 Identity Security Design Principles

Modern Architect Recommendations:

✅ Password Hash Sync First

✅ Seamless SSO Enabled

✅ Conditional Access

✅ MFA

✅ Identity Protection

✅ Least Privilege

✅ Zero Trust

---

# 🏗 Enterprise Authentication Models

```mermaid
flowchart LR

A["Password Hash Sync"]

--> D["Most Recommended"]

B["Pass-Through Authentication"]

--> D

C["Federation"]

--> D
```

---

# 🎯 Lab Name

Hybrid Authentication Architecture

---

# 🔧 Prerequisites

## Infrastructure Requirements

### VM 1

```text
DC01

Windows Server 2022

Active Directory
```

---

### VM 2

```text
ENTRA-CONNECT

Windows Server 2022

Entra Connect Installed
```

---

## Cloud Requirements

✅ Microsoft Entra ID Tenant

✅ Microsoft 365 Developer Tenant

✅ Global Administrator

---

## Previous Labs

✅ Lab 01 – Active Directory Foundation

✅ Lab 02 – Microsoft Entra ID Fundamentals

✅ Lab 03 – User Lifecycle Management

✅ Lab 04 – Group Management Deep Dive

✅ Lab 05 – Entra Connect & Hybrid Identity

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft 365 Developer Tenant

✅ Password Hash Sync

✅ VirtualBox

✅ Windows Evaluation ISOs

Avoid:

❌ AD FS Multi-Server Deployments

❌ Premium Infrastructure

❌ Azure VM Costs

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Existing Hybrid Identity

Verify:

✅ Active Directory

✅ Entra Connect

✅ Synced Users

Expected Result:

Hybrid Identity Operational.

---

# Step 2 – Review Authentication Methods

Navigate:

```text
Entra Admin Center

↓

Identity

↓

Hybrid Identity
```

Expected Result:

Authentication Configuration Available.

---

# Step 3 – Verify Password Hash Synchronization

Review:

```text
Entra Connect

↓

Authentication Methods
```

Expected Result:

PHS Enabled.

---

# Step 4 – Test Password Synchronization

Reset User Password:

```text
John.Admin
```

Perform Sync.

Expected Result:

Cloud Authentication Updated.

---

# Step 5 – Review PTA Architecture

Open:

```text
Entra Connect
```

Review:

✅ PTA Agents

✅ Authentication Flow

✅ Agent Health

Expected Result:

PTA Architecture Understood.

---

# Step 6 – Enable Pass-Through Authentication

Navigate:

```text
Entra Connect

↓

Change User Sign-In
```

Select:

```text
Pass-Through Authentication
```

Expected Result:

PTA Enabled.

---

# Step 7 – Verify PTA Agent

Review:

✅ Agent Status

✅ Connectivity

✅ Authentication Requests

Expected Result:

PTA Operational.

---

# Step 8 – Enable Seamless SSO

Select:

```text
Enable Seamless SSO
```

Expected Result:

Kerberos-Based SSO Enabled.

---

# Step 9 – Validate Single Sign-On

Login Using:

```text
Domain Joined Device
```

Expected Result:

Silent Authentication Successful.

---

# Step 10 – Review Federation Architecture

Study:

✅ AD FS

✅ Trust Relationships

✅ Federation Flow

Expected Result:

Federation Concepts Understood.

---

# Step 11 – Compare Authentication Models

Evaluate:

✅ PHS

✅ PTA

✅ Federation

Expected Result:

Decision Matrix Created.

---

# Step 12 – Perform Authentication Validation

Validate:

✅ Sign-In Success

✅ Cloud Authentication

✅ Group Access

✅ User Experience

Expected Result:

Authentication Functions Properly.

---

# Step 13 – Review Sign-In Logs

Navigate:

```text
Entra ID

↓

Monitoring

↓

Sign-In Logs
```

Expected Result:

Authentication Events Visible.

---

# Step 14 – Identify Authentication Model

Document:

```text
Recommended Authentication Strategy
```

Expected Result:

Architecture Recommendation Completed.

---

# 🤖 Automation Section

## Verify ADSync Scheduler

```powershell
Get-ADSyncScheduler
```

---

## Force Delta Synchronization

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

---

## Force Full Synchronization

```powershell
Start-ADSyncSyncCycle -PolicyType Initial
```

---

## Verify Entra Connect Version

```powershell
Get-ItemProperty `
"HKLM:\SOFTWARE\Microsoft\Azure AD Connect"
```

---

## Verify PTA Services

```powershell
Get-Service |
Where-Object {$_.DisplayName -like "*Azure AD*"}
```

---

## Check Domain Connectivity

```powershell
Test-ComputerSecureChannel
```

---

## Verify AD Users

```powershell
Get-ADUser -Filter *
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph
```

---

## View Synced Users

```powershell
Get-MgUser -All
```

---

## Verify Hybrid Identity Accounts

```powershell
Get-MgUser |
Select DisplayName,UserPrincipalName
```

---

## Review Authentication Events

```powershell
Get-WinEvent `
-LogName Application `
-MaxEvents 50
```

---

# 🎨 Password Hash Sync Authentication Flow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant ADConnect

ADConnect->>EntraID: Synchronize Password Hash

User->>EntraID: Authentication Request

EntraID-->>User: Authentication Successful
```

---

# 🎨 Pass-Through Authentication Flow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant PTAAgent
participant ActiveDirectory

User->>EntraID: Login

EntraID->>PTAAgent: Validate Credentials

PTAAgent->>ActiveDirectory: Verify Password

ActiveDirectory-->>PTAAgent: Valid

PTAAgent-->>EntraID: Success

EntraID-->>User: Access Granted
```

---

# 🎨 Federation Authentication Flow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant ADFS
participant ActiveDirectory

User->>EntraID: Sign-In

EntraID->>ADFS: Redirect

ADFS->>ActiveDirectory: Authenticate

ActiveDirectory-->>ADFS: Valid User

ADFS-->>EntraID: Security Token

EntraID-->>User: Access Granted
```

---

# 🧪 Hands-On Exercise

## Objective

Compare all major hybrid authentication methods.

---

### Deploy

✅ Password Hash Synchronization

✅ Pass-Through Authentication

✅ Seamless SSO

✅ Authentication Validation

✅ Sign-In Monitoring

✅ Architecture Recommendation

Expected Result:

Enterprise Authentication Strategy Developed.

---

# ✅ Validation

---

## Validation 1

PHS Operational

Expected:

```text
PASS
```

---

## Validation 2

PTA Enabled

Expected:

```text
PASS
```

---

## Validation 3

Seamless SSO Operational

Expected:

```text
PASS
```

---

## Validation 4

Cloud Authentication Successful

Expected:

```text
PASS
```

---

## Validation 5

Architecture Reviewed

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab06-01-HybridIdentityOverview.png

Lab06-02-PHSConfiguration.png

Lab06-03-PasswordSyncValidation.png

Lab06-04-PTAConfiguration.png

Lab06-05-PTAAgentStatus.png

Lab06-06-SeamlessSSO.png

Lab06-07-AuthenticationMethods.png

Lab06-08-SignInLogs.png

Lab06-09-AuthenticationFlow.png

Lab06-10-HybridAuthenticationArchitecture.png

Lab06-11-DecisionMatrix.png

Lab06-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-06-Hybrid-Authentication-Architecture

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Password Updates Not Synchronizing

Cause:

Synchronization Delay

Resolution:

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

---

## Issue

PTA Authentication Failure

Cause:

PTA Agent Offline

Resolution:

```powershell
Get-Service |
Where-Object {$_.DisplayName -like "*Azure AD*"}
```

Verify Service Status.

---

## Issue

SSO Not Working

Cause:

Browser Configuration

Resolution:

Verify Domain Join And Browser Settings.

---

## Issue

Users Cannot Sign In

Cause:

UPN Mismatch

Resolution:

Verify User Principal Names Match Verified Domains.

---

# 🏆 Lessons Learned

✅ Password Hash Sync is Microsoft's recommended deployment model

✅ PTA allows on-premises credential validation

✅ Federation supports complex enterprise scenarios

✅ Seamless SSO improves user experience

✅ Authentication architecture impacts both security and usability

✅ Hybrid Identity remains common in enterprise environments

✅ Authentication design is a critical architect-level responsibility

✅ Hybrid authentication is a core SC-300 competency

---

# 📚 Further Learning Resources

## Microsoft Learn

### Hybrid Identity

https://learn.microsoft.com/entra/identity/hybrid/

### Password Hash Synchronization

https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-password-hash-synchronization

### Pass-Through Authentication

https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-pta

### Seamless Single Sign-On

https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-sso

### Federation

https://learn.microsoft.com/entra/identity/hybrid/connect/concept-federation

### Authentication Concepts

https://learn.microsoft.com/entra/identity/authentication/

---

# ✅ Lab Completion Checklist

- [ ] PHS Reviewed
- [ ] Password Synchronization Tested
- [ ] PTA Configured
- [ ] PTA Validation Completed
- [ ] Seamless SSO Enabled
- [ ] Authentication Flows Studied
- [ ] Federation Reviewed
- [ ] Sign-In Logs Analyzed
- [ ] Automation Commands Executed
- [ ] Authentication Strategy Documented
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 07 – Identity Troubleshooting & Synchronization Diagnostics

Topics:

✅ Sync Errors

✅ Duplicate Objects

✅ Soft Match

✅ Hard Match

✅ Authentication Failures

✅ ADSync Diagnostics

✅ Connect Health

✅ Enterprise Identity Troubleshooting
