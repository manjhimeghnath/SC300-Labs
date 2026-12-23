# 🚀 Lab 05 – Entra Connect & Hybrid Identity
## 🔄 Bridging On-Premises Active Directory with Microsoft Entra ID

> *"Hybrid Identity enables organizations to provide a seamless user experience across on-premises and cloud environments while maintaining security, governance, and operational continuity."*

---

# 📋 Executive Summary

This lab focuses on implementing Hybrid Identity using Microsoft Entra Connect (formerly Azure AD Connect) and integrating an on-premises Active Directory environment with Microsoft Entra ID.

You will deploy Microsoft Entra Connect, configure Password Hash Synchronization (PHS), Pass-Through Authentication (PTA), explore Federation concepts, understand synchronization rules, and build a complete hybrid identity architecture.

This lab introduces real-world hybrid identity scenarios used by:

✅ Identity Administrators

✅ Hybrid Identity Engineers

✅ IAM Consultants

✅ Enterprise Architects

✅ Microsoft Security Architects

✅ SC-300 Practitioners

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Deploy Microsoft Entra Connect

✅ Synchronize Active Directory Users

✅ Configure Password Hash Synchronization

✅ Understand Pass-Through Authentication

✅ Understand Federation Architecture

✅ Configure Synchronization Rules

✅ Validate Identity Integration

✅ Design Hybrid Identity Architectures

✅ Troubleshoot Synchronization Issues

---

# 🎨 Hybrid Identity Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Identity Platform |
| 🟣 Hybrid Purple | #5C2D91 | Hybrid Identity |
| 🟢 Synchronization Green | #107C10 | Directory Sync Success |
| 🟠 Federation Orange | #FFB900 | Identity Federation |
| 🔴 Security Red | #D13438 | Authentication Security |
| 🌊 Integration Cyan | #06B6D4 | Identity Integration |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Hybrid Workspace | #1E293B | Identity Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║            ENTRA CONNECT & HYBRID IDENTITY LAB                  ║
║                                                                    ║
║     Active Directory → Synchronization → Entra ID → Access      ║
║                                                                    ║
║       Building Modern Enterprise Hybrid Identity                ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Hybrid Identity Matters

Most enterprises still operate:

✅ On-Premises Active Directory

✅ Legacy Applications

✅ Domain Controllers

✅ Windows Authentication

While simultaneously adopting:

✅ Microsoft 365

✅ Azure

✅ SaaS Applications

✅ Zero Trust

✅ Cloud Security Services

Hybrid Identity provides:

```text
One Identity

Multiple Platforms

Unified Access Experience
```

---

# 🌍 Enterprise Business Scenario

A multinational enterprise operates:

✅ Active Directory Domain Services

✅ Microsoft 365

✅ Azure Resources

✅ Thousands of Users

The organization requires:

✅ Single Identity

✅ Single Password

✅ Unified Authentication

✅ Seamless Cloud Access

✅ Reduced Administrative Overhead

Microsoft Entra Connect enables this integration.

---

# 🏗 Hybrid Identity Architecture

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
```

---

# 📖 Core Concepts

---

# 🔄 Microsoft Entra Connect

Microsoft Entra Connect is the synchronization engine that connects:

✅ Active Directory

✅ Microsoft Entra ID

Purpose:

```text
Identity Synchronization
```

---

# 🔐 Password Hash Synchronization (PHS)

Password Hash Sync:

✅ Synchronizes Password Hashes

✅ Simplifies Authentication

✅ Reduces Infrastructure Dependency

Benefits:

✅ High Availability

✅ Simplified Management

✅ Cloud Authentication

---

# 🔑 Pass-Through Authentication (PTA)

PTA validates passwords:

✅ Against On-Premises Active Directory

✅ Without Storing Password Hashes in the Cloud

Benefits:

✅ Password Validation Remains On-Premises

✅ Simpler Than Federation

---

# 🌐 Federation

Federation uses:

✅ AD FS

✅ Third-Party Identity Providers

Benefits:

✅ Advanced Authentication Controls

✅ Existing Federation Investments

Considerations:

✅ More Complex Administration

✅ Higher Infrastructure Requirements

---

# ⚙ Synchronization Rules

Control:

✅ Which Objects Synchronize

✅ Attribute Flows

✅ Filtering

✅ Custom Identity Logic

Purpose:

Optimize synchronization behavior.

---

# 🔗 Identity Integration

Provides:

✅ Single Sign-On

✅ Unified Identity

✅ Centralized Administration

✅ Consistent User Experience

---

# 🏛 Hybrid Identity Architecture

Combines:

✅ Active Directory

✅ Microsoft Entra ID

✅ Microsoft 365

✅ Azure Services

Into a single identity ecosystem.

---

# 🏗 Lab Topology

```mermaid
flowchart TD

A["🖥 DC01<br>Active Directory"]

--> B["🖥 ENTRA-CONNECT"]

--> C["☁️ Microsoft Entra ID"]

C

--> D["📧 Microsoft 365"]

C

--> E["🔐 Authentication"]

C

--> F["📦 Applications"]
```

---

# 🎯 Lab Name

Entra Connect & Hybrid Identity

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft 365 Developer Tenant

✅ Entra ID Tenant

✅ Azure Trial Subscription

---

## Previous Labs

✅ Lab 01 – Active Directory Foundation

✅ Lab 02 – Microsoft Entra ID Fundamentals

✅ Lab 03 – User Lifecycle Management

✅ Lab 04 – Group Management Deep Dive

---

## Infrastructure Requirements

### VM 1

```text
Windows Server 2022

Role:
Domain Controller
```

---

### VM 2

```text
Windows Server 2022

Role:
Entra Connect Server
```

---

## Domain Requirements

```text
contoso.com
```

---

## Permissions

Required:

```text
Global Administrator

Enterprise Administrator

Domain Administrator
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ VirtualBox

✅ Windows Evaluation ISOs

✅ Microsoft 365 Developer Program

✅ Single Domain Controller

✅ One Entra Connect Server

Avoid:

❌ AD FS Deployment (For Initial Labs)

❌ Multiple Domain Controllers

❌ Premium Azure Resources

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Prepare Active Directory Environment

Verify:

✅ Domain Controller Operational

✅ DNS Functional

✅ User Accounts Present

Expected Result:

AD Environment Ready.

---

# Step 2 – Create Test Users

Example:

```text
John.Admin

Sarah.HR

Mike.IT
```

Expected Result:

Test Identities Available.

---

# Step 3 – Download Entra Connect

Download:

```text
Microsoft Entra Connect
```

Expected Result:

Installer Available.

---

# Step 4 – Install Entra Connect

Launch:

```text
AzureADConnect.msi
```

Select:

```text
Customized Installation
```

Expected Result:

Setup Wizard Starts.

---

# Step 5 – Connect To Microsoft Entra ID

Provide:

```text
Global Administrator Credentials
```

Expected Result:

Tenant Connected.

---

# Step 6 – Connect To Active Directory

Provide:

```text
Enterprise Admin Credentials
```

Expected Result:

Directory Connected.

---

# Step 7 – Configure Password Hash Synchronization

Select:

```text
Password Hash Synchronization
```

Expected Result:

PHS Enabled.

---

# Step 8 – Configure OU Filtering

Select:

✅ HR

✅ IT

✅ Finance

Expected Result:

Scoped Synchronization Enabled.

---

# Step 9 – Complete Synchronization Setup

Finish Wizard.

Expected Result:

Synchronization Scheduled.

---

# Step 10 – Verify Synchronization

Navigate:

```text
Microsoft Entra Admin Center

↓

Users
```

Expected Result:

On-Prem Users Visible.

---

# Step 11 – Validate PHS Authentication

Sign In Using:

```text
AD Credentials
```

Expected Result:

Cloud Sign-In Successful.

---

# Step 12 – Explore Pass-Through Authentication

Review:

✅ PTA Architecture

✅ Authentication Flow

✅ Agent Requirements

Expected Result:

PTA Understanding Achieved.

---

# Step 13 – Review Synchronization Rules

Open:

```text
Synchronization Rules Editor
```

Review:

✅ Inbound Rules

✅ Outbound Rules

✅ Attribute Mappings

Expected Result:

Synchronization Logic Understood.

---

# Step 14 – Force Synchronization

Run:

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

Expected Result:

Synchronization Completed.

---

# Step 15 – Validate Identity Integration

Review:

✅ Cloud User

✅ Group Membership

✅ Attributes

✅ Authentication

Expected Result:

Hybrid Identity Operational.

---

# 🤖 Automation Section

## Install ADSync Module Validation

```powershell
Get-Module ADSync -ListAvailable
```

---

## Check Sync Scheduler

```powershell
Get-ADSyncScheduler
```

---

## Run Delta Synchronization

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

---

## Run Initial Synchronization

```powershell
Start-ADSyncSyncCycle -PolicyType Initial
```

---

## View Synchronization Status

```powershell
Get-ADSyncScheduler
```

---

## Verify Active Directory Users

```powershell
Get-ADUser -Filter *
```

---

## Verify Azure Synced Users

```powershell
Get-MgUser
```

---

## Connect To Microsoft Graph

```powershell
Connect-MgGraph -Scopes User.Read.All
```

---

## Check Hybrid Identities

```powershell
Get-MgUser -All |
Select DisplayName,UserPrincipalName
```

---

## Verify Group Synchronization

```powershell
Get-ADGroup -Filter *
```

---

# 🎨 Password Hash Synchronization Flow

```mermaid
sequenceDiagram

participant User
participant AD
participant EntraConnect
participant EntraID

AD->>EntraConnect: Password Hash

EntraConnect->>EntraID: Synchronize Hash

User->>EntraID: Authentication

EntraID-->>User: Access Granted
```

---

# 🎨 Pass-Through Authentication Flow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant PTAAgent
participant ActiveDirectory

User->>EntraID: Sign-In Request

EntraID->>PTAAgent: Validate Credentials

PTAAgent->>ActiveDirectory: Authentication Request

ActiveDirectory-->>PTAAgent: Successful

PTAAgent-->>EntraID: Validated

EntraID-->>User: Access Granted
```

---

# 🧪 Hands-On Exercise

## Objective

Implement a complete hybrid identity deployment.

---

### Deploy

✅ Active Directory

✅ Entra Connect

✅ Password Hash Sync

✅ OU Filtering

✅ User Synchronization

✅ Manual Sync

✅ Authentication Validation

Expected Result:

Functional Hybrid Identity Environment.

---

# ✅ Validation

---

## Validation 1

Entra Connect Installed

Expected:

```text
PASS
```

---

## Validation 2

Tenant Connected

Expected:

```text
PASS
```

---

## Validation 3

AD Connected

Expected:

```text
PASS
```

---

## Validation 4

Users Synchronized

Expected:

```text
PASS
```

---

## Validation 5

Cloud Authentication Working

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab05-01-ADEnvironment.png

Lab05-02-EntraConnectSetup.png

Lab05-03-TenantConnection.png

Lab05-04-ADConnection.png

Lab05-05-PHSConfiguration.png

Lab05-06-OUFiltering.png

Lab05-07-SyncComplete.png

Lab05-08-SyncedUsers.png

Lab05-09-SyncRules.png

Lab05-10-AuthenticationValidation.png

Lab05-11-HybridIdentityArchitecture.png

Lab05-12-ADSyncStatus.png
```

Store Under:

```text
SC300-Labs

└── Lab-05-Entra-Connect-Hybrid-Identity

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Users Not Synchronizing

Cause:

OU Filtering Misconfigured

Resolution:

Verify Selected OUs

---

## Issue

Authentication Fails

Cause:

UPN Mismatch

Resolution:

Verify UPN Alignment

---

## Issue

Synchronization Errors

Cause:

Duplicate Objects

Resolution:

Review Synchronization Service Manager

---

## Issue

Password Changes Not Synchronizing

Cause:

Sync Cycle Delay

Resolution:

Force Delta Synchronization

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

---

# 🏆 Lessons Learned

✅ Hybrid Identity bridges on-premises and cloud identities

✅ Entra Connect is the foundation of synchronization

✅ Password Hash Sync is the most common deployment model

✅ Pass-Through Authentication enables on-prem validation

✅ Synchronization Rules control identity behavior

✅ Identity integration simplifies administration

✅ Hybrid architectures remain common in enterprises

✅ Hybrid Identity is a foundational SC-300 skill

---

# 📚 Further Learning Resources

## Microsoft Learn

### Microsoft Entra Connect

https://learn.microsoft.com/entra/identity/hybrid/connect/

### Password Hash Synchronization

https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-password-hash-synchronization

### Pass-Through Authentication

https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-pta

### Federation

https://learn.microsoft.com/entra/identity/hybrid/connect/concept-federation

### Synchronization

https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-sync-whatis

### Hybrid Identity

https://learn.microsoft.com/entra/identity/hybrid/

---

# ✅ Lab Completion Checklist

- [ ] Active Directory Prepared
- [ ] Entra Connect Installed
- [ ] Tenant Connected
- [ ] Active Directory Connected
- [ ] Password Hash Sync Enabled
- [ ] OU Filtering Configured
- [ ] Synchronization Validated
- [ ] Identity Integration Verified
- [ ] Automation Commands Executed
- [ ] Validation Completed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 06 – Hybrid Authentication Architecture

Topics:

✅ Password Hash Synchronization Deep Dive

✅ Pass-Through Authentication Architecture

✅ Federation Architecture

✅ Seamless Single Sign-On

✅ Authentication Decision Tree

✅ Identity Security Design

✅ Authentication Troubleshooting

✅ Enterprise Hybrid Authentication Strategy
