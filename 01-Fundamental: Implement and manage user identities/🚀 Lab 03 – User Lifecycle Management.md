# 🚀 Lab 03 – User Lifecycle Management
## 👤 Managing the Complete Identity Journey from Joiner to Leaver

> *"Identity Lifecycle Management ensures the right people have the right access to the right resources at the right time, and for the right reasons."*

---

# 📋 Executive Summary

This lab focuses on User Lifecycle Management within Microsoft Entra ID and introduces the processes used by enterprise Identity and Access Management (IAM) teams to manage users throughout their organizational journey.

You will learn how to provision users, perform bulk onboarding using CSV files, automate license assignments, leverage Dynamic Groups, perform identity updates, deprovision users, and build a Joiner-Mover-Leaver (JML) identity lifecycle process.

This lab introduces real-world IAM operational practices used by:

✅ Identity Administrators

✅ IAM Engineers

✅ Security Administrators

✅ Microsoft Consultants

✅ Zero Trust Architects

✅ SC-300 Practitioners

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Create Users Manually

✅ Perform Bulk User Creation

✅ Import Users via CSV

✅ Create Dynamic Groups

✅ Automate License Assignment

✅ Update User Attributes

✅ Disable and Delete Users

✅ Understand Joiner-Mover-Leaver Processes

✅ Implement Identity Lifecycle Governance

---

# 🎨 User Lifecycle Management Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Identity Purple | #5C2D91 | Identity Lifecycle |
| 🟢 Onboarding Green | #107C10 | User Provisioning |
| 🟠 Lifecycle Orange | #FFB900 | Identity Management |
| 🔴 Offboarding Red | #D13438 | User Deprovisioning |
| 🌊 Automation Cyan | #06B6D4 | Dynamic Membership |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Identity Workspace | #1E293B | Lifecycle Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║          USER LIFECYCLE MANAGEMENT LAB                          ║
║                                                                    ║
║      Join → Move → Access → Update → Leave                      ║
║                                                                    ║
║       Managing The Complete Identity Lifecycle                  ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Identity Lifecycle Management Matters

Every employee follows a lifecycle:

```text
Join Organization
        ↓
Receive Access
        ↓
Change Roles
        ↓
Change Departments
        ↓
Leave Organization
```

Without proper lifecycle management:

❌ Excessive Permissions

❌ Orphaned Accounts

❌ Security Risks

❌ Compliance Violations

❌ License Waste

Identity Lifecycle Management provides:

✅ Governance

✅ Security

✅ Compliance

✅ Operational Efficiency

---

# 🌍 Enterprise Business Scenario

A multinational company hires:

```text
500 Employees Every Month
```

The IAM team must:

✅ Create Accounts

✅ Assign Licenses

✅ Grant Access

✅ Update Department Information

✅ Remove Access When Employees Leave

Microsoft Entra ID automates these processes.

---

# 🏗 Identity Lifecycle Architecture

```mermaid
flowchart TD

A["👤 New Employee"]

--> B["✅ User Provisioning"]

--> C["👥 Group Assignment"]

--> D["📜 License Assignment"]

--> E["🔐 Resource Access"]

--> F["🔄 User Updates"]

--> G["🚪 User Offboarding"]

--> H["🗑 Account Removal"]
```

---

# 📖 Core Concepts

---

# 👤 User Provisioning

Provisioning creates:

✅ User Account

✅ Identity Profile

✅ Credentials

✅ Initial Access

Purpose:

Enable user productivity.

---

# 📄 Bulk User Creation

Bulk provisioning is used when:

✅ Large Recruitment Waves

✅ Mergers & Acquisitions

✅ Department Expansion

Purpose:

Scale onboarding operations.

---

# 📑 CSV Import

CSV Imports allow:

✅ Mass User Creation

✅ Standardized Provisioning

✅ Automation Support

Purpose:

Rapid Identity Deployment.

---

# 👥 Dynamic Groups

Dynamic Groups automatically manage membership.

Examples:

```text
Department = IT

Department = HR
```

Members are added automatically.

Purpose:

Reduce administrative effort.

---

# 📜 License Automation

Automates:

✅ Microsoft 365 License Assignment

✅ Application Access

✅ Entitlement Management

Purpose:

Reduce manual tasks.

---

# 🔄 User Updates

Updates occur when:

✅ User Changes Department

✅ User Changes Location

✅ User Receives Promotion

✅ User Changes Role

Purpose:

Maintain accurate identities.

---

# 🚪 User Deletion

Offboarding includes:

✅ Account Disablement

✅ License Recovery

✅ Group Removal

✅ Account Deletion

Purpose:

Reduce risk.

---

# 🔐 Identity Lifecycle Management

Joiner

Mover

Leaver

(JML)

Model:

```text
Provision
Manage
Deprovision
```

---

# 🏗 Lab Topology

```mermaid
flowchart LR

A["☁️ Microsoft Entra ID"]

--> B["👤 Users"]

A

--> C["👥 Dynamic Groups"]

A

--> D["📜 Licenses"]

A

--> E["🏢 Departments"]

A

--> F["🔐 Access Controls"]
```

---

# 🎯 Lab Name

User Lifecycle Management

---

# 🔧 Prerequisites

## Subscription Requirements

Any one of:

✅ Microsoft 365 Developer Tenant

✅ Microsoft Entra Trial

✅ Microsoft 365 E5 Trial

✅ Azure Free Subscription

---

## Previous Labs

✅ Lab 01 – Active Directory Foundation

✅ Lab 02 – Microsoft Entra ID Fundamentals

---

## Permissions

Required:

```text
Global Administrator
```

or

```text
User Administrator
```

---

## Recommended Environment

✅ Microsoft 365 Developer Tenant

✅ Microsoft Entra Admin Center

---

# 💰 Cost Optimization Recommendations

Use:

✅ Developer Tenant

✅ Trial Licenses

✅ Test Users Only

✅ Dynamic Groups Instead Of Premium Tools Initially

Keep:

✅ No More Than 20 Test Users

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Existing Users

Navigate:

```text
Entra Admin Center

↓

Users

↓

All Users
```

Expected Result:

Current Users Visible.

---

# Step 2 – Create New Employee

Create:

```text
John.Sales

Department:
Sales

Office:
Bangalore
```

Expected Result:

User Created.

---

# Step 3 – Create Multiple Users

Create:

```text
Sarah.HR

Mike.IT

David.Finance
```

Expected Result:

Multiple Identities Available.

---

# Step 4 – Prepare CSV File

Create:

```csv
UserPrincipalName,DisplayName,Department
test1@contoso.com,Test User1,HR
test2@contoso.com,Test User2,IT
test3@contoso.com,Test User3,Finance
```

Expected Result:

CSV Ready For Import.

---

# Step 5 – Perform Bulk User Creation

Navigate:

```text
Users

↓

Bulk Operations

↓

Bulk Create
```

Upload:

```text
CSV File
```

Expected Result:

Users Created Successfully.

---

# Step 6 – Verify Imported Users

Review:

✅ User Accounts

✅ Departments

✅ User Principal Names

Expected Result:

Imported Users Visible.

---

# Step 7 – Create Dynamic Group

Navigate:

```text
Groups

↓

New Group
```

Configure:

```text
Membership Type:
Dynamic User
```

Rule:

```text
Department Equals IT
```

Expected Result:

Dynamic Group Created.

---

# Step 8 – Validate Dynamic Membership

Review:

```text
IT Department Users
```

Expected Result:

Users Added Automatically.

---

# Step 9 – Assign Licenses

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

# Step 10 – Configure Group-Based Licensing

Assign:

```text
IT-Team Group
```

License:

```text
Microsoft 365 E5
```

Expected Result:

Automatic Licensing Enabled.

---

# Step 11 – Update User Information

Modify:

```text
Department

Office

Job Title
```

Expected Result:

User Profile Updated.

---

# Step 12 – Simulate User Role Change

Move User:

```text
Sales

↓

Finance
```

Expected Result:

Identity Updated.

---

# Step 13 – Disable User Account

Select:

```text
Block Sign-In
```

Expected Result:

User Disabled.

---

# Step 14 – Delete User

Navigate:

```text
Users

↓

Delete User
```

Expected Result:

User Removed.

---

# Step 15 – Review Deleted Users

Navigate:

```text
Deleted Users
```

Expected Result:

User Recoverable.

---

# 🎨 Identity Lifecycle Workflow

```mermaid
flowchart LR

A["👤 New Employee"]

--> B["✅ Provision"]

--> C["👥 Group Assignment"]

--> D["📜 License Assignment"]

--> E["🏢 Department Change"]

--> F["🔄 Update"]

--> G["🚪 Termination"]

--> H["🗑 Deprovision"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement a complete Joiner-Mover-Leaver process.

---

### Create

✅ Five Users

✅ Three Departments

✅ Two Dynamic Groups

✅ License Assignment

✅ Department Change

✅ User Disablement

✅ User Deletion

Expected Result:

Complete Identity Lifecycle Demonstrated.

---

# ✅ Validation

---

## Validation 1

User Created

Expected:

```text
PASS
```

---

## Validation 2

CSV Import Successful

Expected:

```text
PASS
```

---

## Validation 3

Dynamic Group Created

Expected:

```text
PASS
```

---

## Validation 4

License Assigned

Expected:

```text
PASS
```

---

## Validation 5

User Deprovisioned

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab03-01-UsersOverview.png

Lab03-02-UserCreation.png

Lab03-03-BulkImportCSV.png

Lab03-04-BulkUserCreation.png

Lab03-05-UsersImported.png

Lab03-06-DynamicGroup.png

Lab03-07-DynamicMembership.png

Lab03-08-LicenseAssignment.png

Lab03-09-UserUpdate.png

Lab03-10-DisabledUser.png

Lab03-11-DeletedUser.png

Lab03-12-JMLWorkflow.png
```

Store Under:

```text
SC300-Labs

└── Lab-03-User-Lifecycle-Management

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

CSV Import Fails

Cause:

Incorrect CSV Format

Resolution:

Download And Use Microsoft CSV Template

---

## Issue

Dynamic Group Empty

Cause:

Membership Rule Incorrect

Resolution:

Verify Department Values

---

## Issue

License Assignment Fails

Cause:

No Available Licenses

Resolution:

Review Subscription Inventory

---

## Issue

Deleted User Not Visible

Cause:

Replication Delay

Resolution:

Wait Several Minutes And Refresh

---

# 🏆 Lessons Learned

✅ Identity Lifecycle Management is critical for security

✅ Bulk Provisioning improves operational efficiency

✅ Dynamic Groups automate administration

✅ Group-Based Licensing reduces manual effort

✅ User Updates support organizational changes

✅ Proper Offboarding reduces security risks

✅ Joiner-Mover-Leaver processes are essential for IAM governance

---

# 📚 Further Learning Resources

## Microsoft Learn

### User Management

https://learn.microsoft.com/entra/identity/users/users-manage

### Bulk User Operations

https://learn.microsoft.com/entra/identity/users/users-bulk-add

### Dynamic Groups

https://learn.microsoft.com/entra/identity/users/groups-dynamic-membership

### Group-Based Licensing

https://learn.microsoft.com/entra/fundamentals/concept-group-based-licensing

### Identity Governance

https://learn.microsoft.com/entra/id-governance/

### Lifecycle Workflows

https://learn.microsoft.com/entra/id-governance/lifecycle-workflows-overview

---

# ✅ Lab Completion Checklist

- [ ] User Created
- [ ] Multiple Users Created
- [ ] CSV Import Completed
- [ ] Dynamic Group Created
- [ ] Dynamic Membership Validated
- [ ] License Assigned
- [ ] Group-Based Licensing Configured
- [ ] User Updated
- [ ] User Disabled
- [ ] User Deleted
- [ ] Validation Completed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 04 – Group Management Deep Dive

Topics:

✅ Security Groups

✅ Microsoft 365 Groups

✅ Dynamic Membership Rules

✅ Nested Groups

✅ Group Ownership

✅ Access Management

✅ Group-Based Licensing

✅ Enterprise Group Governance
