# 🚀 Lab 02 – Microsoft Entra ID Fundamentals
## ☁️ Building the Foundation of Modern Cloud Identity and Access Management

> *"Microsoft Entra ID is the identity control plane of modern cybersecurity. It is where identity, authentication, authorization, Zero Trust, and cloud access management converge."*

---

# 📋 Executive Summary

This lab introduces Microsoft Entra ID (formerly Azure Active Directory), Microsoft's cloud-native Identity and Access Management (IAM) platform.

You will create and manage users, groups, administrative units, licenses, and roles while becoming familiar with the Microsoft Entra Admin Center.

This lab establishes the cloud identity foundation required for:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Microsoft 365 Administration

✅ Zero Trust Implementation

✅ Conditional Access

✅ Identity Governance

✅ Privileged Identity Management

✅ Hybrid Identity Architectures

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Entra ID Architecture

✅ Explore the Entra Administration Portal

✅ Manage Users

✅ Manage Groups

✅ Assign Licenses

✅ Configure Roles

✅ Create Administrative Units

✅ Understand Tenant Architecture

✅ Build Basic Identity Administration Skills

---

# 🎨 Microsoft Entra ID Foundation Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Identity Purple | #5C2D91 | Cloud Identity |
| 🟢 Authentication Green | #107C10 | Identity Verification |
| 🟠 Administration Orange | #FFB900 | Administration Tasks |
| 🔴 Security Red | #D13438 | Identity Security |
| 🌊 Cloud Cyan | #06B6D4 | Cloud Identity Services |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Identity Workspace | #1E293B | Cloud Administration |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║          MICROSOFT ENTRA ID FUNDAMENTALS LAB                    ║
║                                                                    ║
║      Identity → Authentication → Authorization → Access          ║
║                                                                    ║
║          The Foundation of Microsoft Cloud Identity              ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Microsoft Entra ID Matters

Traditional Active Directory manages:

✅ On-Premises Identities

✅ Domain Authentication

✅ Device Management

Modern organizations require:

✅ Cloud Authentication

✅ SaaS Application Access

✅ Remote Workforce Support

✅ Zero Trust Security

✅ Identity Governance

Microsoft Entra ID provides:

```text
Cloud-Native Identity Management
For Modern Organizations
```

---

# 🌍 Enterprise Business Scenario

A global enterprise requires:

✅ Microsoft 365 Access

✅ Secure User Authentication

✅ Identity Governance

✅ Cloud Applications

✅ Delegated Administration

✅ Centralized Identity Management

Microsoft Entra ID becomes the organization's:

```text
Identity Control Plane
```

For:

✅ Users

✅ Applications

✅ Devices

✅ Workloads

✅ External Identities

---

# 🏗 Microsoft Entra ID Architecture

```mermaid
flowchart TD

A["☁️ Microsoft Entra Tenant"]

--> B["👤 Users"]

A

--> C["👥 Groups"]

A

--> D["🏢 Administrative Units"]

A

--> E["🔐 Roles"]

A

--> F["📜 Licenses"]

A

--> G["📱 Devices"]

A

--> H["📦 Applications"]
```

---

# 📖 Core Concepts

---

# ☁️ Tenant

A Tenant is:

```text
A Dedicated Identity Boundary
Inside Microsoft Entra ID
```

Contains:

✅ Users

✅ Groups

✅ Applications

✅ Licenses

✅ Roles

✅ Authentication Policies

Example:

```text
contoso.onmicrosoft.com
```

---

# 👤 Users

Users represent:

✅ Employees

✅ Contractors

✅ Administrators

✅ Guests

Each user receives:

✅ Username

✅ Authentication Credentials

✅ Role Assignments

✅ License Assignments

---

# 👥 Groups

Groups simplify management.

Examples:

✅ HR Team

✅ Finance Team

✅ IT Operations

Benefits:

✅ License Assignment

✅ Application Access

✅ Policy Assignment

✅ Administration

---

# 📜 Licenses

Licenses provide access to Microsoft services.

Examples:

✅ Microsoft 365 E3

✅ Microsoft 365 E5

✅ Entra ID P1

✅ Entra ID P2

Purpose:

Enable platform features.

---

# 🔐 Roles

Roles control administrative permissions.

Examples:

✅ Global Administrator

✅ User Administrator

✅ Security Administrator

✅ Authentication Administrator

Purpose:

Implement least privilege.

---

# 🏢 Administrative Units

Administrative Units allow:

✅ Delegated Administration

✅ Department-Based Management

✅ Regional Management

Example:

```text
India

Europe

Americas
```

---

# 🌐 Entra Portal

Administrative Interface:

```text
https://entra.microsoft.com
```

Used for:

✅ User Management

✅ Group Management

✅ Identity Protection

✅ Conditional Access

✅ Governance

---

# 🏗 Lab Topology

```mermaid
flowchart LR

A["☁️ Microsoft Entra Tenant"]

--> B["👤 Users"]

A

--> C["👥 Groups"]

A

--> D["🔐 Roles"]

A

--> E["📜 Licenses"]

A

--> F["🏢 Administrative Units"]
```

---

# 🎯 Lab Name

Microsoft Entra ID Fundamentals

---

# 🔧 Prerequisites

## Subscription Requirements

Any one of:

✅ Microsoft 365 Developer Subscription

✅ Microsoft 365 Trial

✅ Microsoft Entra Trial

✅ Azure Free Account

---

## Recommended Subscription

```text
Microsoft 365 Developer Program
```

Benefits:

✅ Free Lab Environment

✅ Microsoft 365 Services

✅ Entra ID Features

✅ Testing Environment

---

## Required Permissions

```text
Global Administrator
```

or

```text
User Administrator
```

---

## Browser Requirements

✅ Microsoft Edge

or

✅ Google Chrome

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft 365 Developer Tenant

✅ Microsoft Evaluation Licenses

✅ Trial Licenses

✅ Single Tenant

✅ Minimal Test Accounts

Avoid:

❌ Production Tenant Testing

❌ Purchasing Premium Licenses Initially

Expected Cost:

```text
₹0
```

(Using Microsoft Developer Program)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Sign Into Microsoft Entra Portal

Navigate:

```text
https://entra.microsoft.com
```

Login Using:

```text
Global Administrator Account
```

Expected Result:

Entra Admin Center Opens.

---

# Step 2 – Review Tenant Information

Navigate:

```text
Identity

↓

Overview
```

Review:

✅ Tenant Name

✅ Tenant ID

✅ Primary Domain

Expected Result:

Tenant Details Visible.

---

# Step 3 – Create New User

Navigate:

```text
Users

↓

All Users

↓

New User
```

Example:

```text
Username:
john.admin

Display Name:
John Admin
```

Expected Result:

User Created Successfully.

---

# Step 4 – Create Additional Users

Create:

```text
Sarah.HR

Mike.IT

David.Finance
```

Expected Result:

Multiple Users Available.

---

# Step 5 – Create Security Group

Navigate:

```text
Groups

↓

New Group
```

Create:

```text
IT-Team
```

Expected Result:

Group Created.

---

# Step 6 – Add Members To Group

Add:

```text
Mike.IT
```

Expected Result:

Group Membership Assigned.

---

# Step 7 – Create Microsoft 365 Group

Create:

```text
Finance-Team
```

Expected Result:

M365 Group Created.

---

# Step 8 – Assign License

Navigate:

```text
Users

↓

Licenses
```

Assign:

```text
Microsoft 365 E5
```

Expected Result:

License Assigned.

---

# Step 9 – Review Built-In Roles

Navigate:

```text
Roles and Administrators
```

Review:

✅ Global Administrator

✅ Security Administrator

✅ User Administrator

✅ Authentication Administrator

Expected Result:

Role Catalog Visible.

---

# Step 10 – Assign Administrative Role

Assign:

```text
User Administrator
```

To:

```text
John.Admin
```

Expected Result:

Role Assignment Successful.

---

# Step 11 – Create Administrative Unit

Navigate:

```text
Administrative Units

↓

New Administrative Unit
```

Create:

```text
India Operations
```

Expected Result:

Administrative Unit Created.

---

# Step 12 – Add Users To Administrative Unit

Add:

```text
Sarah.HR

Mike.IT
```

Expected Result:

Administrative Unit Populated.

---

# Step 13 – Explore Entra Portal

Review:

✅ Users

✅ Groups

✅ Roles

✅ Devices

✅ Applications

✅ Identity Protection

Expected Result:

Portal Familiarity Achieved.

---

# 🎨 User Authentication Flow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant Application

User->>EntraID: Authentication Request

EntraID-->>User: Identity Verification

User->>Application: Access Request

Application->>EntraID: Authorization Check

EntraID-->>Application: Token Issued

Application-->>User: Access Granted
```

---

# 🧪 Hands-On Exercise

## Objective

Build a complete cloud identity structure.

---

### Tasks

Create:

✅ Tenant Review

✅ Four Users

✅ Two Groups

✅ One Microsoft 365 Group

✅ One License Assignment

✅ One Administrative Unit

✅ One Role Assignment

Expected Result:

Functional Microsoft Entra Environment.

---

# ✅ Validation

---

## Validation 1

Tenant Information Reviewed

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

Licenses Assigned

Expected:

```text
PASS
```

---

## Validation 5

Administrative Unit Created

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab02-01-EntraPortal.png

Lab02-02-TenantOverview.png

Lab02-03-UserCreation.png

Lab02-04-UsersList.png

Lab02-05-SecurityGroup.png

Lab02-06-M365Group.png

Lab02-07-LicenseAssignment.png

Lab02-08-RoleAssignment.png

Lab02-09-AdministrativeUnit.png

Lab02-10-EntraDashboard.png
```

Store Under:

```text
SC300-Labs

└── Lab-02-EntraID-Fundamentals

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Cannot Access Entra Portal

Cause:

Insufficient Permissions

Resolution:

Verify Global Administrator Access

---

## Issue

Cannot Create User

Cause:

License Restrictions

Resolution:

Review Subscription Status

---

## Issue

Role Assignment Fails

Cause:

Missing Privileges

Resolution:

Use Global Administrator Account

---

## Issue

License Assignment Unavailable

Cause:

No Available Licenses

Resolution:

Review Subscription Inventory

---

# 🏆 Lessons Learned

✅ Entra ID is Microsoft's cloud identity platform

✅ A Tenant is the security boundary

✅ Users represent identities

✅ Groups simplify administration

✅ Licenses enable cloud services

✅ Roles implement least privilege

✅ Administrative Units support delegated management

✅ Entra ID is the foundation of Zero Trust

---

# 📚 Further Learning Resources

## Microsoft Learn

### Microsoft Entra ID

https://learn.microsoft.com/entra/fundamentals/

### Microsoft Entra Admin Center

https://learn.microsoft.com/entra/

### Users and Groups

https://learn.microsoft.com/entra/identity/users/

### Administrative Units

https://learn.microsoft.com/entra/identity/role-based-access-control/administrative-units

### Microsoft Entra Roles

https://learn.microsoft.com/entra/identity/role-based-access-control/

### Licensing

https://learn.microsoft.com/microsoft-365/admin/manage/licenses

---

# ✅ Lab Completion Checklist

- [ ] Entra Portal Accessed
- [ ] Tenant Reviewed
- [ ] Users Created
- [ ] Security Group Created
- [ ] Microsoft 365 Group Created
- [ ] License Assigned
- [ ] Administrative Role Assigned
- [ ] Administrative Unit Created
- [ ] Portal Explored
- [ ] Validation Completed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 03 – User Lifecycle Management

Topics:

✅ User Provisioning

✅ Bulk User Creation

✅ CSV Import

✅ Dynamic Groups

✅ License Automation

✅ User Updates

✅ User Deletion

✅ Identity Lifecycle Management
