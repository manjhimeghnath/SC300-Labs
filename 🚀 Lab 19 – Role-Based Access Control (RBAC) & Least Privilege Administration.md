# 🚀 Lab 19 – Role-Based Access Control (RBAC) & Least Privilege Administration
## 👑 Securing Administrative Access Through Granular Roles and Governance Controls

> *"The most secure administrator is the one who has only the permissions required to perform their job and nothing more."*

---

# 📋 Executive Summary

This lab focuses on Microsoft Entra Role-Based Access Control (RBAC), Least Privilege Administration, Administrative Delegation, and Enterprise Governance.

You will gain hands-on experience implementing:

✅ Entra Built-In Roles

✅ Administrative Units

✅ Role Assignments

✅ Custom Roles

✅ Least Privilege Model

✅ Separation Of Duties

✅ Administrative Governance

✅ Enterprise RBAC Architecture

This lab introduces one of the most important security principles within Identity Security:

```text
Least Privilege Access
```

You will learn how organizations reduce attack surfaces by limiting administrative permissions, delegating responsibilities securely, and implementing administrative governance across Microsoft Entra environments.

By the end of this lab, you will understand how enterprise organizations:

✅ Protect privileged identities

✅ Implement RBAC models

✅ Limit administrator exposure

✅ Reduce privilege misuse

✅ Enforce administrative governance

✅ Support Zero Trust Administration

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ IAM Consultant

✅ Identity Architect

✅ Security Administrator

✅ Microsoft Security Evangelist

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Entra RBAC

✅ Review Built-In Roles

✅ Create Administrative Units

✅ Assign Administrative Roles

✅ Implement Custom Roles

✅ Apply Least Privilege Principles

✅ Design Separation Of Duties Controls

✅ Build Administrative Governance Models

✅ Design Enterprise RBAC Architectures

---

# 🎨 RBAC & Governance Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Governance Purple | #5C2D91 | Administrative Security |
| 🟢 Authorized Green | #107C10 | Approved Administrative Access |
| 🟠 Delegation Orange | #FFB900 | Role Assignments |
| 🔴 Privilege Red | #D13438 | High-Risk Administrative Access |
| 🌊 Identity Cyan | #06B6D4 | Identity Governance |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Administration Workspace | #1E293B | RBAC Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║      ROLE-BASED ACCESS CONTROL & LEAST PRIVILEGE LAB            ║
║                                                                    ║
║     Assign → Delegate → Control → Govern → Protect             ║
║                                                                    ║
║          Building Enterprise Administrative Security           ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why RBAC Matters

Many security incidents occur because:

❌ Too Many Global Administrators

❌ Over-Provisioned Access

❌ Lack Of Governance

❌ Excessive Permissions

❌ Privilege Misuse

Organizations should instead implement:

```text
Right Person

Right Role

Right Time

Right Scope
```

RBAC helps organizations:

✅ Minimize Privileges

✅ Reduce Risk

✅ Improve Governance

✅ Support Compliance

✅ Enable Secure Delegation

---

# 🌍 Enterprise Business Scenario

A multinational enterprise manages:

✅ 50,000 Employees

✅ Multiple Regions

✅ Hundreds Of Applications

✅ Thousands Of User Accounts

The organization requires:

✅ Regional Administration

✅ Role Delegation

✅ Administrative Separation

✅ Governance Controls

Microsoft Entra RBAC provides the administrative framework.

---

# 🏗 Enterprise RBAC Architecture

```mermaid
flowchart LR

A["👤 User"]

--> B["🔐 Entra Role"]

B

--> C["📋 Administrative Scope"]

C

--> D["🏢 Administrative Unit"]

D

--> E["✅ Authorized Actions"]
```

---

# 📖 Core Concepts

---

# 🔐 Entra Built-In Roles

Microsoft Entra includes predefined roles such as:

✅ Global Administrator

✅ User Administrator

✅ Security Administrator

✅ Authentication Administrator

✅ Conditional Access Administrator

✅ Privileged Role Administrator

Purpose:

Provide delegated administrative capabilities.

---

# 🏢 Administrative Units

Administrative Units (AUs) allow:

✅ Regional Delegation

✅ Department Delegation

✅ Scoped Administration

Examples:

```text
India Operations

Europe Operations

Finance Department

HR Department
```

Purpose:

Restrict administrative control.

---

# 👤 Role Assignments

Role Assignments connect:

✅ User

✅ Role

✅ Administrative Scope

Purpose:

Control administrative permissions.

---

# ⚙ Custom Roles

Custom Roles provide:

✅ Specific Permissions

✅ Reduced Privilege Exposure

✅ Tailored Administration

Purpose:

Implement Least Privilege.

---

# ✅ Least Privilege Model

Principle:

```text
Only Grant Access

Required For Job Function
```

Benefits:

✅ Reduce Attack Surface

✅ Minimize Risk

✅ Improve Governance

---

# ⚖ Separation Of Duties

Separation Of Duties (SoD) prevents:

✅ Privilege Abuse

✅ Conflicting Responsibilities

✅ Fraud

Examples:

✅ User Management ≠ Security Review

✅ Role Assignment ≠ Audit Approval

---

# 🏛 Administrative Governance

Governance includes:

✅ Role Reviews

✅ Privileged Access Reviews

✅ Administrative Auditing

✅ Governance Controls

Purpose:

Maintain Administrative Security.

---

# 🏢 Enterprise RBAC Architecture

Combines:

✅ Administrative Roles

✅ Scoped Administration

✅ Identity Governance

✅ Privileged Access Management

Into a secure operational model.

---

# 🏗 RBAC Governance Model

```mermaid
mindmap
  root((Entra RBAC))
    Built-In Roles
    Custom Roles
    Administrative Units
    Role Assignments
    Least Privilege
    Separation Of Duties
    Governance
    Auditing
```

---

# 🎯 Lab Name

Role-Based Access Control (RBAC) & Least Privilege Administration

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P1

Recommended:

✅ Microsoft Entra ID P2

✅ Microsoft 365 E5 Trial

---

## Cloud Requirements

✅ Microsoft Entra Admin Center

✅ Multiple Test Users

✅ Multiple Test Groups

✅ Administrative Accounts

---

## Previous Labs

✅ Lab 01 through Lab 18 Completed

---

## Permissions

Required:

```text
Global Administrator

Privileged Role Administrator
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Existing Developer Tenant

✅ Test Administrative Accounts

✅ Administrative Units

✅ Built-In Roles

✅ Trial Licensing

Avoid:

❌ Production Administrative Accounts

❌ Excessive Global Admin Assignments

❌ Large-Scale Role Testing

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Entra Roles

Navigate:

```text
Microsoft Entra Admin Center

↓

Roles & Administrators
```

Expected Result:

Role Catalog Visible.

---

# Step 2 – Review Built-In Roles

Review:

✅ Global Administrator

✅ User Administrator

✅ Security Administrator

✅ Authentication Administrator

✅ Conditional Access Administrator

Expected Result:

Role Capabilities Understood.

---

# Step 3 – Create Test Administrative Users

Create:

```text
Admin-User1

Admin-User2

Admin-User3
```

Expected Result:

Administrative Users Created.

---

# Step 4 – Assign User Administrator Role

Navigate:

```text
Role

↓

Assignments

↓

Add Assignment
```

Assign:

```text
Admin-User1
```

Expected Result:

Role Assignment Successful.

---

# Step 5 – Validate Administrative Access

Login As:

```text
Admin-User1
```

Expected Result:

Scoped Administrative Permissions Visible.

---

# Step 6 – Create Administrative Unit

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

# Step 7 – Add Users To Administrative Unit

Add:

```text
HR Users

IT Users
```

Expected Result:

Administrative Scope Defined.

---

# Step 8 – Assign Scoped Administrator

Assign:

```text
User Administrator
```

Scope:

```text
India Operations
```

Expected Result:

Scoped Administration Enabled.

---

# Step 9 – Review Custom Role Capabilities

Navigate:

```text
Roles

↓

Custom Roles
```

Review:

✅ Available Permissions

✅ Supported Actions

Expected Result:

Custom RBAC Capability Understood.

---

# Step 10 – Create Custom Role

Example:

```text
Helpdesk Password Reset Operator
```

Permissions:

✅ Password Reset

✅ User Read

Expected Result:

Custom Role Created.

---

# Step 11 – Assign Custom Role

Assign:

```text
Admin-User2
```

Expected Result:

Role Operational.

---

# Step 12 – Build Least Privilege Matrix

Document:

✅ User

✅ Role

✅ Permissions

✅ Justification

Expected Result:

Least Privilege Framework Created.

---

# Step 13 – Review Administrative Activity

Navigate:

```text
Audit Logs
```

Review:

✅ Role Assignments

✅ Administrative Changes

Expected Result:

Governance Visibility Enabled.

---

# Step 14 – Conduct Role Review

Review:

✅ Excessive Permissions

✅ Duplicate Assignments

✅ Global Administrators

Expected Result:

Governance Assessment Completed.

---

# Step 15 – Build Enterprise RBAC Architecture

Document:

✅ Built-In Roles

✅ Custom Roles

✅ Administrative Units

✅ Governance Controls

Expected Result:

Enterprise RBAC Model Complete.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes RoleManagement.Read.Directory,RoleManagement.ReadWrite.Directory
```

---

## View Directory Roles

```powershell
Get-MgDirectoryRole
```

---

## View Role Templates

```powershell
Get-MgDirectoryRoleTemplate
```

---

## View Administrative Units

```powershell
Get-MgDirectoryAdministrativeUnit
```

---

## View Users

```powershell
Get-MgUser
```

---

## View Groups

```powershell
Get-MgGroup
```

---

## View Role Assignments

```powershell
Get-MgRoleManagementDirectoryRoleAssignment
```

---

## View Role Definitions

```powershell
Get-MgRoleManagementDirectoryRoleDefinition
```

---

## Export Role Assignments

```powershell
Get-MgRoleManagementDirectoryRoleAssignment |
Export-Csv RoleAssignments.csv
```

---

## Export Administrative Units

```powershell
Get-MgDirectoryAdministrativeUnit |
Export-Csv AdministrativeUnits.csv
```

---

## Export Administrative Users

```powershell
Get-MgUser |
Export-Csv Users.csv
```

---

## Review Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit `
-Top 100
```

---

# 🎨 RBAC Authorization Flow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant RBACEngine

User->>EntraID: Administrative Request

EntraID->>RBACEngine: Evaluate Permissions

RBACEngine-->>EntraID: Allow Or Deny

EntraID-->>User: Action Result
```

---

# 🎨 Least Privilege Model

```mermaid
flowchart TD

A["User"]

--> B["Job Function"]

--> C["Required Permissions"]

--> D["Assigned Role"]

--> E["Authorized Actions"]
```

---

# 🎨 Enterprise Administrative Governance

```mermaid
flowchart LR

A["Built-In Roles"]

--> D["RBAC Framework"]

B["Custom Roles"]

--> D

C["Administrative Units"]

--> D

D

--> E["Governance"]

E

--> F["Auditing"]

F

--> G["Compliance"]
```

---

# 🧪 Hands-On Exercise

## Objective

Design and implement a secure RBAC model.

---

### Deploy

✅ Built-In Role Assignment

✅ Administrative Unit

✅ Scoped Administration

✅ Custom Role

✅ Administrative Review

✅ Governance Assessment

✅ Least Privilege Matrix

Expected Result:

Enterprise RBAC Framework Operational.

---

# ✅ Validation

---

## Validation 1

Built-In Role Assigned

Expected:

```text
PASS
```

---

## Validation 2

Administrative Unit Created

Expected:

```text
PASS
```

---

## Validation 3

Scoped Administrator Configured

Expected:

```text
PASS
```

---

## Validation 4

Custom Role Created

Expected:

```text
PASS
```

---

## Validation 5

RBAC Architecture Documented

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab19-01-RolesAndAdministrators.png

Lab19-02-BuiltInRoles.png

Lab19-03-AdministrativeUsers.png

Lab19-04-RoleAssignment.png

Lab19-05-AdministrativeUnit.png

Lab19-06-ScopedAdministrator.png

Lab19-07-CustomRole.png

Lab19-08-CustomRoleAssignment.png

Lab19-09-LeastPrivilegeMatrix.png

Lab19-10-AuditLogs.png

Lab19-11-RBACArchitecture.png

Lab19-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-19-RBAC-Least-Privilege

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Cannot Assign Role

Cause:

Insufficient Permissions

Resolution:

Verify Global Administrator Or Privileged Role Administrator Access.

---

## Issue

Administrative Unit Not Available

Cause:

Licensing Or Scope Issue

Resolution:

Validate Administrative Unit Availability.

---

## Issue

Custom Role Creation Fails

Cause:

Required Permissions Missing

Resolution:

Verify Role Management Permissions.

---

## Issue

Administrative Scope Not Applied

Cause:

Incorrect Assignment Scope

Resolution:

Review Administrative Unit Assignment.

---

## Issue

Audit Logs Missing Changes

Cause:

Replication Delay

Resolution:

Wait Several Minutes And Refresh Logs.

---

# 🏆 Lessons Learned

✅ RBAC is the foundation of administrative security

✅ Built-In Roles simplify delegation

✅ Administrative Units enable scoped administration

✅ Custom Roles support least privilege

✅ Separation of Duties reduces risk

✅ Governance is critical for administrative control

✅ Excessive privileges increase attack surface

✅ RBAC is a core competency for SC-300 and Entra Administrators

---

# 📚 Further Learning Resources

## Microsoft Learn

### Entra RBAC Overview

https://learn.microsoft.com/entra/identity/role-based-access-control/

### Built-In Roles

https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference

### Administrative Units

https://learn.microsoft.com/entra/identity/role-based-access-control/administrative-units

### Custom Roles

https://learn.microsoft.com/entra/identity/role-based-access-control/custom-create

### Least Privilege

https://learn.microsoft.com/security/zero-trust/deploy/identity

### Microsoft Zero Trust

https://learn.microsoft.com/security/zero-trust/

### Privileged Access Strategy

https://learn.microsoft.com/security/privileged-access-workstations/

---

# ✅ Lab Completion Checklist

- [ ] Built-In Roles Reviewed
- [ ] Administrative Users Created
- [ ] Role Assignment Completed
- [ ] Administrative Unit Created
- [ ] Scoped Administration Configured
- [ ] Custom Role Created
- [ ] Least Privilege Matrix Documented
- [ ] Administrative Review Performed
- [ ] Governance Assessment Completed
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 20 – Privileged Identity Management (PIM) & Just-In-Time Administration

Topics:

✅ Microsoft Entra PIM

✅ Eligible Roles

✅ Active Assignments

✅ Just-In-Time Access

✅ Approval Workflows

✅ Role Activation

✅ Access Reviews

✅ Privileged Access Governance
