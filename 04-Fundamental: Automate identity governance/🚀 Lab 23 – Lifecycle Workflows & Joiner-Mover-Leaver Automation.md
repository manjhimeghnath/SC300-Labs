# 🚀 Lab 23 – Lifecycle Workflows & Joiner-Mover-Leaver Automation
## 🔄 Automating Identity Lifecycle Management from Employee Onboarding to Offboarding

> *"Identity governance is most effective when access changes automatically as people join, move, and leave the organization. Lifecycle Workflows transform manual identity operations into secure, automated business processes."*

---

# 📋 Executive Summary

This lab focuses on Microsoft Entra Lifecycle Workflows and Joiner-Mover-Leaver (JML) Automation, enabling organizations to automate identity governance, user provisioning, access changes, and deprovisioning based on workforce lifecycle events.

You will gain hands-on experience implementing:

✅ Lifecycle Workflows

✅ Joiner Workflows

✅ Mover Workflows

✅ Leaver Workflows

✅ HR-Driven Provisioning

✅ Automated Tasks

✅ Identity Lifecycle Automation

✅ Governance Automation

This lab introduces operational identity automation used by modern enterprises to ensure users receive the right access at the right time while maintaining governance, security, and compliance.

By the end of this lab, you will understand how organizations:

✅ Automate onboarding

✅ Streamline role changes

✅ Secure offboarding

✅ Reduce administrative effort

✅ Improve compliance

✅ Enhance identity governance maturity

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Identity Governance Administrator

✅ IAM Consultant

✅ HR Identity Integration Teams

✅ Security Architects

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Lifecycle Workflows

✅ Configure Joiner Automation

✅ Configure Mover Automation

✅ Configure Leaver Automation

✅ Implement HR-Driven Processes

✅ Configure Automated User Tasks

✅ Design Identity Lifecycle Processes

✅ Implement Governance Automation

✅ Build Enterprise JML Frameworks

---

# 🎨 Lifecycle Automation Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Workflow Purple | #5C2D91 | Lifecycle Automation |
| 🟢 Onboarding Green | #107C10 | User Provisioning |
| 🟠 Transition Orange | #FFB900 | Role Changes |
| 🔴 Offboarding Red | #D13438 | Access Removal |
| 🌊 Automation Cyan | #06B6D4 | Workflow Automation |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Governance Workspace | #1E293B | Lifecycle Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║      LIFECYCLE WORKFLOWS & JOINER-MOVER-LEAVER AUTOMATION LAB   ║
║                                                                    ║
║    Onboard → Provision → Govern → Transition → Deprovision      ║
║                                                                    ║
║      Building Automated Identity Lifecycle Governance          ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Lifecycle Automation Matters

Traditional identity administration often relies upon:

✅ Manual Provisioning

✅ Email Requests

✅ Service Desk Tickets

✅ Manual Group Assignments

✅ Manual Offboarding

Resulting challenges:

❌ Delayed Access

❌ Human Errors

❌ Excessive Permissions

❌ Orphaned Accounts

❌ Compliance Risks

Lifecycle Workflows provide:

```text
Automated

Consistent

Governed

Repeatable Identity Operations
```

---

# 🌍 Enterprise Business Scenario

A multinational enterprise manages:

✅ 80,000 Employees

✅ 12,000 Contractors

✅ Multiple Business Units

✅ Global HR Systems

✅ Hundreds Of Applications

The organization requires:

✅ Automated User Onboarding

✅ Automated Job Change Processing

✅ Automated Offboarding

✅ Governance Controls

✅ Compliance Tracking

Microsoft Entra Lifecycle Workflows become the automation engine.

---

# 🏗 Identity Lifecycle Architecture

```mermaid
flowchart LR

A["🏢 HR System"]

--> B["👤 Joiner"]

B

--> C["🔄 Lifecycle Workflows"]

D["🔀 Mover"]

--> C

E["🚪 Leaver"]

--> C

C

--> F["👥 Groups"]

C

--> G["📦 Applications"]

C

--> H["📧 Notifications"]

C

--> I["✅ Governance Outcomes"]
```

---

# 📖 Core Concepts

---

# 🔄 Lifecycle Workflows

Lifecycle Workflows automate:

✅ User Lifecycle Events

✅ Access Changes

✅ Identity Governance Tasks

Purpose:

Reduce manual administration.

---

# 👤 Joiner Workflows

Joiner Workflows automate:

✅ New User Provisioning

✅ Group Assignment

✅ Welcome Notifications

✅ Manager Notifications

Purpose:

Accelerate onboarding.

---

# 🔀 Mover Workflows

Mover Workflows automate:

✅ Department Transfers

✅ Role Changes

✅ Access Adjustments

✅ Group Changes

Purpose:

Maintain least privilege.

---

# 🚪 Leaver Workflows

Leaver Workflows automate:

✅ Account Disablement

✅ Access Removal

✅ Group Cleanup

✅ Manager Notifications

Purpose:

Reduce orphaned access.

---

# 🏢 HR-Driven Provisioning

HR Systems become:

```text
Authoritative Source
Of Identity Data
```

Examples:

✅ Workday

✅ SAP SuccessFactors

✅ Oracle HCM

Purpose:

Drive lifecycle automation.

---

# ⚡ Automated Tasks

Tasks include:

✅ Group Membership Management

✅ Email Notifications

✅ Access Assignments

✅ Access Removal

✅ Governance Actions

Purpose:

Standardize identity administration.

---

# 🔐 Identity Lifecycle Automation

Automation ensures:

✅ Consistent Governance

✅ Reduced Errors

✅ Faster Processing

✅ Better Auditability

Purpose:

Improve identity operations.

---

# 🏛 Governance Automation

Governance includes:

✅ Notifications

✅ Reviews

✅ Assignment Adjustments

✅ Lifecycle Events

Purpose:

Maintain control throughout identity lifecycle.

---

# 🏗 Joiner-Mover-Leaver Lifecycle Model

```mermaid
mindmap
  root((JML Lifecycle))
    Joiner
    Mover
    Leaver
    Provisioning
    HR Integration
    Automation
    Governance
    Compliance
```

---

# 🎯 Lab Name

Lifecycle Workflows & Joiner-Mover-Leaver Automation

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P2

or

✅ Microsoft 365 E5 Trial

---

## Cloud Requirements

✅ Microsoft Entra Identity Governance

✅ Test Users

✅ Security Groups

✅ Microsoft 365 Groups

✅ Enterprise Applications

---

## Previous Labs

✅ Lab 01 through Lab 22 Completed

---

## Permissions

Required:

```text
Global Administrator

Identity Governance Administrator

User Administrator
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Existing Developer Tenant

✅ Test User Accounts

✅ Test Groups

✅ Trial Licensing

✅ Simulated HR Events

Avoid:

❌ Production HR Integrations

❌ Large User Populations

❌ Live Offboarding Tests

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Lifecycle Workflows

Navigate:

```text
Microsoft Entra Admin Center

↓

Identity Governance

↓

Lifecycle Workflows
```

Expected Result:

Lifecycle Workflow Dashboard Visible.

---

# Step 2 – Review Built-In Templates

Review:

✅ Joiner Workflow

✅ Mover Workflow

✅ Leaver Workflow

Expected Result:

Workflow Templates Available.

---

# Step 3 – Create Joiner Workflow

Select:

```text
Create Workflow

↓

Joiner Template
```

Name:

```text
New Employee Onboarding
```

Expected Result:

Workflow Created.

---

# Step 4 – Configure Joiner Scope

Target:

```text
Department = Finance
```

Expected Result:

Scope Defined.

---

# Step 5 – Configure Joiner Tasks

Add:

✅ Add User To Group

✅ Send Welcome Email

✅ Notify Manager

Expected Result:

Tasks Configured.

---

# Step 6 – Create Mover Workflow

Name:

```text
Department Transfer Workflow
```

Expected Result:

Mover Workflow Created.

---

# Step 7 – Configure Mover Tasks

Add:

✅ Remove Old Group Membership

✅ Add New Department Group

✅ Notify New Manager

Expected Result:

Role Transition Tasks Configured.

---

# Step 8 – Create Leaver Workflow

Name:

```text
Employee Offboarding Workflow
```

Expected Result:

Workflow Created.

---

# Step 9 – Configure Leaver Tasks

Add:

✅ Remove Group Memberships

✅ Disable Account

✅ Notify Manager

✅ Generate Audit Record

Expected Result:

Offboarding Tasks Configured.

---

# Step 10 – Create Test User

Create:

```text
Lifecycle-Test-User
```

Expected Result:

Test Identity Available.

---

# Step 11 – Execute Joiner Workflow

Trigger:

```text
New User Event
```

Expected Result:

Workflow Executes Successfully.

---

# Step 12 – Validate Provisioning Tasks

Verify:

✅ Group Membership

✅ Notifications

✅ Workflow Status

Expected Result:

Onboarding Completed.

---

# Step 13 – Simulate Department Change

Modify:

```text
User Department
```

Expected Result:

Mover Workflow Triggered.

---

# Step 14 – Simulate Offboarding

Configure:

```text
Account Exit Date
```

Expected Result:

Leaver Workflow Triggered.

---

# Step 15 – Review Workflow History

Review:

✅ Completed Tasks

✅ Failures

✅ Audit Trail

Expected Result:

Lifecycle Automation Validated.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes LifecycleWorkflows.Read.All,LifecycleWorkflows.ReadWrite.All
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

## View Administrative Units

```powershell
Get-MgDirectoryAdministrativeUnit
```

---

## View Lifecycle Workflow Definitions

```powershell
Get-MgIdentityGovernanceLifecycleWorkflowWorkflow
```

---

## View Workflow Tasks

```powershell
Get-MgIdentityGovernanceLifecycleWorkflowTaskDefinition
```

---

## Review Workflow Executions

```powershell
Get-MgIdentityGovernanceLifecycleWorkflowWorkflowVersion
```

---

## Export User Inventory

```powershell
Get-MgUser |
Export-Csv Users.csv
```

---

## Export Group Memberships

```powershell
Get-MgGroup |
Export-Csv Groups.csv
```

---

## Review Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit `
-Top 100
```

---

## Export Audit Activity

```powershell
Get-MgAuditLogDirectoryAudit |
Export-Csv LifecycleWorkflowAudit.csv
```

---

# 🎨 Joiner Workflow Process

```mermaid
sequenceDiagram

participant HR
participant Workflow
participant EntraID
participant Manager

HR->>Workflow: New Employee

Workflow->>EntraID: Provision User

EntraID->>Workflow: User Created

Workflow->>Manager: Notification

Workflow-->>HR: Completed
```

---

# 🎨 Mover Workflow Process

```mermaid
flowchart TD

A["Department Change"]

--> B["Mover Workflow"]

--> C["Remove Old Access"]

--> D["Assign New Access"]

--> E["Notify Stakeholders"]

--> F["Update Governance"]
```

---

# 🎨 Leaver Workflow Process

```mermaid
flowchart LR

A["Termination Event"]

--> B["Leaver Workflow"]

--> C["Remove Access"]

--> D["Disable Account"]

--> E["Notify Manager"]

--> F["Audit Record"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement end-to-end Joiner-Mover-Leaver automation.

---

### Deploy

✅ Joiner Workflow

✅ Mover Workflow

✅ Leaver Workflow

✅ Automated Tasks

✅ Lifecycle Monitoring

✅ Governance Controls

✅ Audit Tracking

Expected Result:

Enterprise Lifecycle Automation Framework Operational.

---

# ✅ Validation

---

## Validation 1

Joiner Workflow Created

Expected:

```text
PASS
```

---

## Validation 2

Mover Workflow Created

Expected:

```text
PASS
```

---

## Validation 3

Leaver Workflow Created

Expected:

```text
PASS
```

---

## Validation 4

Automation Tasks Executed

Expected:

```text
PASS
```

---

## Validation 5

Workflow History Reviewed

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab23-01-LifecycleWorkflowsDashboard.png

Lab23-02-WorkflowTemplates.png

Lab23-03-JoinerWorkflow.png

Lab23-04-JoinerTasks.png

Lab23-05-MoverWorkflow.png

Lab23-06-MoverTasks.png

Lab23-07-LeaverWorkflow.png

Lab23-08-LeaverTasks.png

Lab23-09-TestUserProvisioning.png

Lab23-10-WorkflowExecution.png

Lab23-11-WorkflowHistory.png

Lab23-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-23-Lifecycle-Workflows-JML

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Lifecycle Workflows Not Available

Cause:

Entra ID P2 License Missing

Resolution:

Verify Licensing And Identity Governance Availability.

---

## Issue

Workflow Does Not Trigger

Cause:

Scope Conditions Not Met

Resolution:

Review Workflow Trigger Configuration.

---

## Issue

Group Assignment Fails

Cause:

Target Group Missing

Resolution:

Verify Resource Availability.

---

## Issue

Workflow Task Failure

Cause:

Permission Issue

Resolution:

Verify Workflow Execution Permissions.

---

## Issue

Notifications Not Sent

Cause:

Task Configuration Error

Resolution:

Review Notification Task Settings.

---

# 🏆 Lessons Learned

✅ Lifecycle Workflows automate identity management

✅ Joiner Workflows accelerate onboarding

✅ Mover Workflows maintain least privilege

✅ Leaver Workflows secure offboarding

✅ HR-driven provisioning improves consistency

✅ Governance automation reduces manual effort

✅ Identity lifecycle automation improves compliance

✅ Lifecycle Workflows are a key Microsoft Entra Identity Governance capability

---

# 📚 Further Learning Resources

## Microsoft Learn

### Lifecycle Workflows Overview

https://learn.microsoft.com/entra/id-governance/lifecycle-workflows-overview

### Create Lifecycle Workflows

https://learn.microsoft.com/entra/id-governance/create-lifecycle-workflow

### Joiner Workflows

https://learn.microsoft.com/entra/id-governance/tutorial-onboard-custom-workflow

### Mover Workflows

https://learn.microsoft.com/entra/id-governance/lifecycle-workflow-tasks

### Leaver Workflows

https://learn.microsoft.com/entra/id-governance/offboard-user-workflow

### Identity Governance

https://learn.microsoft.com/entra/id-governance/

### Zero Trust Identity

https://learn.microsoft.com/security/zero-trust/identity

---

# ✅ Lab Completion Checklist

- [ ] Lifecycle Workflows Reviewed
- [ ] Joiner Workflow Created
- [ ] Joiner Tasks Configured
- [ ] Mover Workflow Created
- [ ] Mover Tasks Configured
- [ ] Leaver Workflow Created
- [ ] Leaver Tasks Configured
- [ ] Test Workflow Executed
- [ ] Automation Validated
- [ ] Workflow History Reviewed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 24 – B2B Collaboration & External Identity Governance

Topics:

✅ B2B Collaboration

✅ Guest User Management

✅ Cross-Tenant Access Settings

✅ External Collaboration Policies

✅ Guest Lifecycle Governance

✅ Partner Access Control

✅ External Identity Security

✅ Business-to-Business Trust Management
