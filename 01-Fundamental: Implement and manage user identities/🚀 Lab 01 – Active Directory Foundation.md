# 🚀 Lab 01 – Active Directory Foundation
## 🏛 Understanding the Identity Backbone of Enterprise Security

> *"Before mastering Microsoft Entra ID, Zero Trust, Identity Protection, and SC-300, you must first understand the foundation of enterprise identity: Active Directory."*

---

# 📋 Executive Summary

This foundational lab introduces the core building blocks of Microsoft Active Directory Domain Services (AD DS).

You will build an enterprise-style Active Directory environment from scratch and learn how identities, authentication, authorization, Group Policy, and trust relationships work within modern organizations.

This lab establishes the fundamental knowledge required for:

✅ SC-300 Identity and Access Administrator

✅ Microsoft Entra ID

✅ Hybrid Identity

✅ Azure AD Connect

✅ Identity Protection

✅ Conditional Access

✅ Privileged Identity Management

✅ Zero Trust Architecture

✅ Microsoft Cybersecurity Architect (SC-100)

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Deploy an Active Directory Domain Services Environment

✅ Understand Forest Architecture

✅ Understand Domain Architecture

✅ Create Organizational Units (OUs)

✅ Create Users and Groups

✅ Understand Trust Relationships

✅ Configure Group Policy Objects (GPOs)

✅ Understand LDAP

✅ Understand Kerberos Authentication

✅ Understand NTLM Authentication

✅ Perform Basic Active Directory Administration

---

# 🎨 Active Directory Foundation Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Technologies |
| 🟣 AD Purple | #5C2D91 | Identity Infrastructure |
| 🟢 Authentication Green | #107C10 | Successful Authentication |
| 🟠 Directory Orange | #FFB900 | Directory Services |
| 🔴 Security Red | #D13438 | Security Controls |
| 🌊 Identity Cyan | #06B6D4 | Identity Management |
| ⚫ Dark Background | #0F172A | Enterprise Security Theme |
| 🌌 Identity Workspace | #1E293B | Lab Environment |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║             ACTIVE DIRECTORY FOUNDATION LAB                      ║
║                                                                    ║
║      Identity → Authentication → Authorization → Access          ║
║                                                                    ║
║          The Foundation of Microsoft Identity Security           ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Active Directory Matters

More than 90% of enterprise environments still rely on Active Directory in some capacity.

Active Directory controls:

✅ User Authentication

✅ Authorization

✅ Group Policy

✅ Computer Management

✅ Application Authentication

✅ Hybrid Identity

✅ On-Premise Security

Even organizations using:

✅ Microsoft Entra ID

✅ Microsoft 365

✅ Azure

✅ Defender XDR

often still maintain Active Directory.

---

# 🌍 Enterprise Business Scenario

A global financial services company requires:

✅ User Accounts

✅ Laptop Authentication

✅ Password Policies

✅ Department-Based Access

✅ Secure Authentication

✅ Centralized Administration

The organization implements:

```text
Active Directory Forest
        ↓
Domain
        ↓
Users
        ↓
Groups
        ↓
Policies
        ↓
Resources
```

---

# 🏗 Active Directory Architecture

```mermaid
flowchart TD

A["🌍 Forest: Contoso.com"]

--> B["🏢 Domain: Contoso.com"]

B

--> C["👨‍💼 Users"]

B

--> D["🖥 Computers"]

B

--> E["👥 Groups"]

B

--> F["📂 Organizational Units"]

F

--> G["Finance OU"]

F

--> H["HR OU"]

F

--> I["IT OU"]
```

---

# 📖 Core Concepts

---

# 🌲 Forest

A Forest is:

```text
Highest Security Boundary
Within Active Directory
```

Contains:

✅ One or More Domains

✅ Global Catalog

✅ Schema

✅ Trust Relationships

Example:

```text
contoso.com
```

---

# 🏢 Domain

A Domain is:

```text
Administrative Boundary
```

Contains:

✅ Users

✅ Computers

✅ Groups

✅ Policies

Example:

```text
contoso.com
```

---

# 📂 Organizational Unit (OU)

OUs allow:

✅ Delegation

✅ Administration

✅ Group Policy

✅ Organizational Structure

Example:

```text
Finance

HR

IT

Sales
```

---

# 🤝 Trusts

Trusts enable:

✅ Cross-Domain Authentication

✅ Resource Sharing

✅ User Access

Purpose:

Allow communication between domains.

---

# 📜 Group Policy

Group Policy controls:

✅ Password Policies

✅ Security Settings

✅ Desktop Settings

✅ Application Controls

✅ Device Restrictions

Purpose:

Centralized Management.

---

# 🌐 LDAP

Lightweight Directory Access Protocol.

Responsibilities:

✅ Query AD

✅ Search Objects

✅ Authentication Integration

✅ Application Integration

Common Port:

```text
389
```

Secure LDAP:

```text
636
```

---

# 🔐 Kerberos

Primary Authentication Protocol.

Benefits:

✅ Ticket-Based Authentication

✅ Mutual Authentication

✅ Secure Login

Port:

```text
TCP/UDP 88
```

---

# 🔐 NTLM

Legacy Authentication Protocol.

Used When:

✅ Kerberos Fails

✅ Legacy Systems Exist

Considerations:

⚠ Less Secure Than Kerberos

---

# 🏗 Lab Topology

```mermaid
flowchart LR

A["🖥 Windows Server 2022"]

--> B["AD Domain Controller"]

B

--> C["DNS"]

B

--> D["Active Directory"]

E["💻 Windows Client"]

--> B
```

---

# 🎯 Lab Name

Active Directory Foundation

---

# 🔧 Prerequisites

## Hardware

Minimum:

| Component | Requirement |
|------------|-------------|
| CPU | 4 vCPU |
| RAM | 8 GB Minimum |
| Storage | 80 GB Free |
| Network | NAT/Internal |

Recommended:

| Component | Requirement |
|------------|-------------|
| CPU | 8 vCPU |
| RAM | 16 GB |
| Storage | 120 GB SSD |

---

## Software

### Option 1 (Recommended)

✅ VirtualBox

or

✅ VMware Workstation

---

### Virtual Machines

#### Server

```text
Windows Server 2022 Evaluation
```

#### Client

```text
Windows 11 Evaluation
```

---

## Microsoft Downloads

Windows Server:

https://www.microsoft.com/evalcenter

Windows 11:

https://www.microsoft.com/software-download/windows11

---

# 💰 Cost Optimization Recommendations

For Home Lab:

✅ Use VirtualBox

✅ Use Evaluation ISOs

✅ Keep VMs Powered Off When Not In Use

✅ Use Single Domain Controller

✅ Avoid Azure Consumption Initially

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Deploy Windows Server

Install:

```text
Windows Server 2022
```

Assign:

```text
Hostname:
DC01

IP:
192.168.56.10
```

Expected Result:

Server Installed Successfully.

---

# Step 2 – Configure Static IP

Navigate:

```text
Control Panel

↓

Network Settings

↓

IPv4
```

Configure:

```text
IP:
192.168.56.10

Mask:
255.255.255.0

DNS:
192.168.56.10
```

Expected Result:

Static IP Assigned.

---

# Step 3 – Install AD DS Role

Open:

```text
Server Manager

↓

Add Roles And Features
```

Install:

```text
Active Directory Domain Services
```

Expected Result:

Role Installed Successfully.

---

# Step 4 – Promote Server To Domain Controller

Select:

```text
Promote This Server To Domain Controller
```

Create Forest:

```text
contoso.com
```

Expected Result:

Domain Controller Created.

---

# Step 5 – Verify Active Directory

Open:

```text
Active Directory Users and Computers
```

Verify:

```text
contoso.com
```

Expected Result:

Domain Visible.

---

# Step 6 – Create Organizational Units

Create:

```text
Finance

HR

IT

Sales
```

Expected Result:

OU Structure Created.

---

# Step 7 – Create Users

Example:

```text
John.Admin

Sarah.HR

Mike.IT
```

Expected Result:

Users Created.

---

# Step 8 – Create Security Groups

Create:

```text
Finance-Team

HR-Team

IT-Team
```

Expected Result:

Groups Created.

---

# Step 9 – Configure Group Policy

Create:

```text
Corporate Password Policy
```

Configure:

✅ Password Length

✅ Password Complexity

Expected Result:

Policy Applied.

---

# Step 10 – Join Windows Client

Join:

```text
Windows 11
```

To:

```text
contoso.com
```

Expected Result:

Domain Join Successful.

---

# Step 11 – Validate Authentication

Login Using:

```text
contoso\John.Admin
```

Expected Result:

Kerberos Authentication Successful.

---

# Step 12 – Explore Trust Relationships

Navigate:

```text
Domains And Trusts
```

Review:

✅ Trust Types

✅ Forest Trusts

✅ External Trusts

Expected Result:

Trust Architecture Understood.

---

# 🎨 Active Directory Authentication Flow

```mermaid
sequenceDiagram

participant User
participant Client
participant DC as Domain Controller
participant KDC as Kerberos

User->>Client: Login

Client->>KDC: Request TGT

KDC-->>Client: Kerberos Ticket

Client->>DC: Authentication

DC-->>Client: Access Granted
```

---

# 🧪 Hands-On Exercise

## Objective

Build a complete Active Directory structure.

---

### Tasks

Create:

✅ Forest

✅ Domain

✅ Finance OU

✅ HR OU

✅ IT OU

✅ Three Users

✅ Three Groups

✅ One Password Policy

✅ One Windows Client

Expected Result:

Functional Enterprise AD Environment.

---

# ✅ Validation

---

## Validation 1

Domain Created

Expected:

```text
PASS
```

---

## Validation 2

Users Created

Expected:

```text
PASS
```

---

## Validation 3

Groups Created

Expected:

```text
PASS
```

---

## Validation 4

Client Joined Domain

Expected:

```text
PASS
```

---

## Validation 5

Kerberos Login Successful

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab01-01-ServerInstallation.png

Lab01-02-ADDSInstalled.png

Lab01-03-DomainController.png

Lab01-04-OUStructure.png

Lab01-05-UsersAndGroups.png

Lab01-06-PasswordPolicy.png

Lab01-07-ClientJoin.png

Lab01-08-DomainLogon.png
```

Store Under:

```text
SC300-Labs

└── Lab-01-AD-Foundation

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Cannot Join Domain

Cause:

DNS Misconfiguration

Resolution:

Verify DNS Points To Domain Controller

---

## Issue

Authentication Failed

Cause:

Time Synchronization

Resolution:

Verify Time Settings

---

## Issue

AD DS Installation Failed

Cause:

Missing Reboot

Resolution:

Restart Server

---

## Issue

Cannot Locate Domain

Cause:

DNS Not Working

Resolution:

Run:

```powershell
nslookup contoso.com
```

---

# 🏆 Lessons Learned

✅ Active Directory is the foundation of enterprise identity

✅ Forests define security boundaries

✅ Domains organize identities

✅ OUs enable administration

✅ Group Policy provides centralized control

✅ Kerberos is the preferred authentication protocol

✅ LDAP enables directory access

✅ Active Directory knowledge is essential before Entra ID

---

# 📚 Further Learning Resources

## Microsoft Learn

### Active Directory

https://learn.microsoft.com/windows-server/identity/ad-ds/

### Kerberos

https://learn.microsoft.com/windows-server/security/kerberos/

### Group Policy

https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-policy/

### LDAP

https://learn.microsoft.com/windows/win32/adsi/lightweight-directory-access-protocol

### Windows Server

https://learn.microsoft.com/windows-server/

---

# ✅ Lab Completion Checklist

- [ ] Windows Server Installed
- [ ] Static IP Configured
- [ ] AD DS Installed
- [ ] Domain Controller Created
- [ ] Forest Created
- [ ] OUs Created
- [ ] Users Created
- [ ] Groups Created
- [ ] Group Policy Configured
- [ ] Client Joined Domain
- [ ] Authentication Validated
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 02 – Microsoft Entra ID Fundamentals

Topics:

✅ Entra Tenant

✅ Administrative Units

✅ Users

✅ Groups

✅ Licensing

✅ Roles

✅ Identity Architecture

✅ Microsoft Entra Administration
