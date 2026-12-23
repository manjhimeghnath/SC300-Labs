# 🚀 Lab 20 – Privileged Identity Management (PIM) & Just-In-Time Administration
## 👑 Securing Privileged Access Through Just-In-Time Elevation and Administrative Governance

> *"Standing administrative access is one of the biggest risks in any organization. Microsoft Entra Privileged Identity Management helps organizations eliminate excessive privilege through controlled, auditable, and time-bound administrative access."*

---

# 📋 Executive Summary

This lab focuses on Microsoft Entra Privileged Identity Management (PIM), Just-In-Time (JIT) Administration, Role Activation, Approval Workflows, and Privileged Access Governance.

You will gain hands-on experience implementing:

✅ Microsoft Entra PIM

✅ Eligible Roles

✅ Active Assignments

✅ Just-In-Time Access

✅ Approval Workflows

✅ Role Activation

✅ Access Reviews

✅ Privileged Access Governance

This lab introduces one of the most important capabilities in Zero Trust administration:

```text
Eliminate Standing Privilege

Grant Access Only When Needed
```

By the end of this lab, you will understand how enterprise organizations:

✅ Protect privileged accounts

✅ Implement Just-In-Time administration

✅ Reduce attack surfaces

✅ Control administrative elevation

✅ Review privileged access continuously

✅ Strengthen administrative governance

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Privileged Access Administrator

✅ IAM Consultant

✅ Zero Trust Architect

✅ Microsoft Security Evangelist

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Entra PIM

✅ Configure Eligible Role Assignments

✅ Configure Active Role Assignments

✅ Implement Just-In-Time Administration

✅ Configure Approval Workflows

✅ Perform Role Activation

✅ Configure Access Reviews

✅ Design Privileged Access Governance Models

✅ Build Enterprise PIM Architectures

---

# 🎨 PIM & Privileged Governance Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Privileged Purple | #5C2D91 | Privileged Access Governance |
| 🟢 Authorized Green | #107C10 | Approved Elevation |
| 🟠 Activation Orange | #FFB900 | Just-In-Time Access |
| 🔴 Risk Red | #D13438 | Excessive Privileges |
| 🌊 Governance Cyan | #06B6D4 | Administrative Governance |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 PIM Workspace | #1E293B | Privileged Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║     PRIVILEGED IDENTITY MANAGEMENT & JIT ADMINISTRATION LAB     ║
║                                                                    ║
║      Request → Approve → Activate → Audit → Revoke             ║
║                                                                    ║
║      Building Enterprise Privileged Access Governance          ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why PIM Matters

Traditional administration often relies on:

✅ Permanent Privileges

✅ Long-Term Administrative Access

✅ Shared Administrative Accounts

✅ Excessive Permissions

These create security risks:

❌ Administrative Account Compromise

❌ Privilege Escalation

❌ Insider Threats

❌ Lateral Movement

❌ Audit Challenges

PIM enables:

```text
Right Access

Right Time

Right Duration

Right Approval
```

---

# 🌍 Enterprise Business Scenario

A multinational enterprise manages:

✅ Global Administrators

✅ Conditional Access Administrators

✅ Security Administrators

✅ Helpdesk Teams

✅ Cloud Operations Teams

Security leadership mandates:

✅ No Standing Administrative Access

✅ Time-Limited Elevation

✅ Approval Requirements

✅ Full Auditing

✅ Periodic Reviews

Microsoft Entra PIM becomes the control plane for privileged administration.

---

# 🏗 Privileged Access Architecture

```mermaid
flowchart LR

A["👤 Administrator"]

--> B["🛡 PIM"]

B

--> C["📄 Role Request"]

C

--> D["✅ Approval"]

D

--> E["⚡ Role Activation"]

E

--> F["🔐 Administrative Access"]

F

--> G["⏰ Automatic Expiration"]
```

---

# 📖 Core Concepts

---

# 🛡 Microsoft Entra PIM

PIM provides:

✅ Just-In-Time Access

✅ Role Activation

✅ Approval Workflows

✅ Access Reviews

✅ Privileged Governance

Purpose:

Reduce privileged identity risk.

---

# 👤 Eligible Roles

Eligible Roles provide:

✅ Potential Administrative Access

✅ No Standing Permissions

✅ Activation On Demand

Purpose:

Minimize exposure.

Example:

```text
Eligible Global Administrator
```

---

# ✅ Active Assignments

Active Assignments provide:

✅ Immediate Administrative Access

✅ Continuous Role Privileges

Purpose:

Used only when necessary.

---

# ⚡ Just-In-Time Access

JIT enables:

✅ Temporary Elevation

✅ Approval-Based Activation

✅ Time-Bound Permissions

Purpose:

Reduce privilege exposure.

---

# 📄 Approval Workflows

Approval Workflows require:

✅ Business Justification

✅ Approval Verification

✅ Auditable Requests

Purpose:

Control privileged access.

---

# 🔐 Role Activation

Activation includes:

✅ MFA

✅ Justification

✅ Approval

✅ Time Limits

Purpose:

Secure privilege elevation.

---

# 🔍 Access Reviews

Access Reviews provide:

✅ Permission Validation

✅ Privilege Auditing

✅ Governance Controls

Purpose:

Remove excessive access.

---

# 🏛 Privileged Access Governance

Governance includes:

✅ Privileged Monitoring

✅ Access Reviews

✅ Assignment Reviews

✅ Approval Processes

Purpose:

Maintain least privilege.

---

# 🏗 PIM Governance Model

```mermaid
mindmap
  root((PIM))
    Eligible Roles
    Active Roles
    JIT Access
    Approval Workflows
    Role Activation
    Access Reviews
    Governance
    Auditing
```

---

# 🎯 Lab Name

Privileged Identity Management (PIM) & Just-In-Time Administration

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P2

or

✅ Microsoft 365 E5 Trial

---

## Cloud Requirements

✅ Microsoft Entra Tenant

✅ Test Administrative Users

✅ PIM Enabled

✅ MFA Enabled

✅ Conditional Access Enabled

---

## Previous Labs

✅ Lab 01 through Lab 19 Completed

---

## Required Permissions

```text
Global Administrator

Privileged Role Administrator
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft 365 E5 Trial

✅ Test Administrative Accounts

✅ Built-In Roles

✅ Existing Developer Tenant

✅ Report-Only Governance Review

Avoid:

❌ Production Administrative Accounts

❌ Excessive Active Assignments

❌ Long-Term Privileged Access

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Microsoft Entra PIM

Navigate:

```text
Microsoft Entra Admin Center

↓

Identity Governance

↓

Privileged Identity Management
```

Expected Result:

PIM Dashboard Visible.

---

# Step 2 – Review Azure AD Roles

Navigate:

```text
Microsoft Entra Roles
```

Expected Result:

Privileged Role Inventory Visible.

---

# Step 3 – Review Existing Role Assignments

Review:

✅ Active Assignments

✅ Eligible Assignments

✅ Permanent Assignments

Expected Result:

Current Privileged Access Identified.

---

# Step 4 – Create Test Administrative User

Create:

```text
PIM-Admin01
```

Expected Result:

Administrative User Available.

---

# Step 5 – Configure Eligible Assignment

Select:

```text
User Administrator
```

Assignment Type:

```text
Eligible
```

Assign:

```text
PIM-Admin01
```

Expected Result:

Eligible Assignment Created.

---

# Step 6 – Configure Activation Settings

Require:

✅ MFA

✅ Justification

✅ Time Limit

Expected Result:

Activation Controls Configured.

---

# Step 7 – Configure Approval Workflow

Select:

```text
Require Approval
```

Assign Approver:

```text
Global Administrator
```

Expected Result:

Approval Workflow Configured.

---

# Step 8 – Activate Eligible Role

Login As:

```text
PIM-Admin01
```

Request:

```text
User Administrator
```

Provide:

✅ Business Justification

✅ Activation Duration

Expected Result:

Activation Request Submitted.

---

# Step 9 – Approve Activation Request

Login As Approver.

Review:

✅ Request

✅ Justification

✅ Duration

Expected Result:

Request Approved.

---

# Step 10 – Validate Active Role

Review:

```text
My Roles

↓

Active Assignments
```

Expected Result:

Role Activated.

---

# Step 11 – Perform Administrative Task

Execute:

```text
Reset User Password
```

Expected Result:

Administrative Capability Verified.

---

# Step 12 – Review Audit History

Navigate:

```text
PIM

↓

Audit History
```

Expected Result:

Activation Events Logged.

---

# Step 13 – Configure Access Review

Navigate:

```text
Identity Governance

↓

Access Reviews
```

Create Review:

```text
User Administrator Role
```

Expected Result:

Access Review Created.

---

# Step 14 – Complete Governance Review

Review:

✅ Active Assignments

✅ Eligible Assignments

✅ Excessive Privileges

Expected Result:

Governance Assessment Completed.

---

# Step 15 – Build Privileged Access Strategy

Document:

✅ Eligible Roles

✅ Activation Requirements

✅ Approval Workflows

✅ Review Schedule

Expected Result:

Enterprise PIM Framework Created.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes RoleManagement.Read.Directory,RoleManagement.ReadWrite.Directory
```

---

## View Role Definitions

```powershell
Get-MgRoleManagementDirectoryRoleDefinition
```

---

## View Role Assignments

```powershell
Get-MgRoleManagementDirectoryRoleAssignment
```

---

## View Role Assignment Schedule Instances

```powershell
Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance
```

---

## View Eligibility Schedule Instances

```powershell
Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance
```

---

## View Administrative Users

```powershell
Get-MgUser
```

---

## View Administrative Units

```powershell
Get-MgDirectoryAdministrativeUnit
```

---

## Export Role Assignments

```powershell
Get-MgRoleManagementDirectoryRoleAssignment |
Export-Csv PIMRoleAssignments.csv
```

---

## Export Eligible Assignments

```powershell
Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance |
Export-Csv EligibleRoles.csv
```

---

## Review Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit `
-Top 100
```

---

## Export Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit |
Export-Csv PIMAuditLogs.csv
```

---

# 🎨 Privileged Role Activation Workflow

```mermaid
sequenceDiagram

participant User
participant PIM
participant Approver
participant EntraID

User->>PIM: Role Activation Request

PIM->>Approver: Approval Request

Approver-->>PIM: Approved

PIM->>EntraID: Activate Role

EntraID-->>User: Administrative Access Granted
```

---

# 🎨 Just-In-Time Access Flow

```mermaid
flowchart TD

A["Eligible Role"]

--> B["Activation Request"]

--> C["MFA Verification"]

--> D["Approval"]

--> E["Temporary Activation"]

--> F["Access Expiration"]
```

---

# 🎨 Privileged Access Governance Model

```mermaid
flowchart LR

A["Eligible Roles"]

--> B["PIM"]

C["Approval Workflows"]

--> B

D["Access Reviews"]

--> B

B

--> E["Governance"]

E

--> F["Auditability"]

F

--> G["Compliance"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement Just-In-Time Administration using PIM.

---

### Deploy

✅ Eligible Assignment

✅ Approval Workflow

✅ Role Activation

✅ Administrative Validation

✅ Access Review

✅ Governance Review

✅ Privileged Access Strategy

Expected Result:

Enterprise PIM Environment Operational.

---

# ✅ Validation

---

## Validation 1

PIM Dashboard Reviewed

Expected:

```text
PASS
```

---

## Validation 2

Eligible Assignment Created

Expected:

```text
PASS
```

---

## Validation 3

Role Activation Successful

Expected:

```text
PASS
```

---

## Validation 4

Approval Workflow Operational

Expected:

```text
PASS
```

---

## Validation 5

Access Review Configured

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab20-01-PIMDashboard.png

Lab20-02-RoleInventory.png

Lab20-03-EligibleAssignment.png

Lab20-04-ActivationSettings.png

Lab20-05-ApprovalWorkflow.png

Lab20-06-ActivationRequest.png

Lab20-07-ApprovalDecision.png

Lab20-08-ActiveRole.png

Lab20-09-AdministrativeTask.png

Lab20-10-AuditHistory.png

Lab20-11-AccessReview.png

Lab20-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-20-PIM-JIT-Administration

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

PIM Menu Not Visible

Cause:

Missing Entra ID P2 License

Resolution:

Verify Licensing Assignment.

---

## Issue

Role Activation Fails

Cause:

MFA Not Configured

Resolution:

Complete MFA Registration.

---

## Issue

Approval Request Not Delivered

Cause:

No Approver Configured

Resolution:

Verify Approval Workflow Settings.

---

## Issue

Administrative Action Denied

Cause:

Role Not Activated

Resolution:

Confirm Successful Activation Before Testing.

---

## Issue

Access Review Not Available

Cause:

Licensing Requirements Not Met

Resolution:

Verify Identity Governance Licensing.

---

# 🏆 Lessons Learned

✅ Permanent administrative access creates security risks

✅ Eligible roles reduce standing privilege

✅ PIM enables Just-In-Time administration

✅ Approval workflows improve governance

✅ Access reviews identify unnecessary privileges

✅ MFA strengthens privileged access security

✅ PIM supports Zero Trust administration

✅ Privileged Access Governance is a critical SC-300 and SC-100 competency

---

# 📚 Further Learning Resources

## Microsoft Learn

### Microsoft Entra PIM

https://learn.microsoft.com/entra/id-governance/privileged-identity-management/

### Eligible And Active Assignments

https://learn.microsoft.com/entra/id-governance/pim/concept-deployment-plans

### PIM Role Activation

https://learn.microsoft.com/entra/id-governance/pim/how-to-activate-role

### Access Reviews

https://learn.microsoft.com/entra/id-governance/access-reviews-overview

### Identity Governance

https://learn.microsoft.com/entra/id-governance/

### Zero Trust Administration

https://learn.microsoft.com/security/zero-trust/identity

### Privileged Access Strategy

https://learn.microsoft.com/security/privileged-access-workstations/

---

# ✅ Lab Completion Checklist

- [ ] PIM Dashboard Reviewed
- [ ] Eligible Assignment Created
- [ ] Activation Settings Configured
- [ ] Approval Workflow Configured
- [ ] Role Activation Tested
- [ ] Administrative Task Performed
- [ ] Audit Logs Reviewed
- [ ] Access Review Created
- [ ] Governance Assessment Completed
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 21 – Access Reviews & Identity Governance

Topics:

✅ Access Reviews

✅ Group Membership Reviews

✅ Application Access Reviews

✅ Guest User Reviews

✅ Recurring Reviews

✅ Reviewer Delegation

✅ Identity Governance Lifecycle

✅ Compliance & Audit Readiness
