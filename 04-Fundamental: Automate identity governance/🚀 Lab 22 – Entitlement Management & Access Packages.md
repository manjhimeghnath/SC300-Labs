# 🚀 Lab 22 – Entitlement Management & Access Packages
## 🎁 Automating Access Governance Through Self-Service Access and Lifecycle Control

> *"Modern identity governance is not about administrators manually assigning access. It is about delivering the right access to the right user, at the right time, with the right approvals and automatic expiration."*

---

# 📋 Executive Summary

This lab focuses on Microsoft Entra Entitlement Management and Access Packages, enabling organizations to automate access requests, approvals, assignments, expiration, governance, and lifecycle management.

You will gain hands-on experience implementing:

✅ Catalogs

✅ Access Packages

✅ Approval Workflows

✅ Self-Service Access Requests

✅ Access Expiration

✅ External Collaboration

✅ Lifecycle Governance

✅ Enterprise Access Management

This lab introduces one of Microsoft's most powerful Identity Governance capabilities that transforms traditional manual access provisioning into automated, policy-driven access management.

By the end of this lab, you will understand how enterprise organizations:

✅ Automate access requests

✅ Govern group membership

✅ Manage external collaboration

✅ Control access lifecycle

✅ Implement approval workflows

✅ Reduce administrative overhead

✅ Improve security and compliance

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Identity Governance Administrator

✅ IAM Consultant

✅ Security Architect

✅ Zero Trust Architect

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Create Entitlement Management Catalogs

✅ Configure Access Packages

✅ Deploy Approval Workflows

✅ Enable Self-Service Access Requests

✅ Configure Access Expiration

✅ Govern External User Access

✅ Implement Lifecycle Governance

✅ Design Enterprise Access Management Models

✅ Automate Access Provisioning Processes

---

# 🎨 Entitlement Management Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Governance Purple | #5C2D91 | Identity Governance |
| 🟢 Access Green | #107C10 | Authorized Access |
| 🟠 Approval Orange | #FFB900 | Approval Workflows |
| 🔴 Security Red | #D13438 | Access Risk Control |
| 🌊 Automation Cyan | #06B6D4 | Lifecycle Automation |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Governance Workspace | #1E293B | Access Management Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║       ENTITLEMENT MANAGEMENT & ACCESS PACKAGES LAB              ║
║                                                                    ║
║    Request → Approve → Provision → Govern → Expire             ║
║                                                                    ║
║       Building Automated Enterprise Access Governance          ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Entitlement Management Matters

Traditional access provisioning often involves:

✅ Manual Requests

✅ Email Approvals

✅ Service Desk Tickets

✅ Manual Group Membership Updates

✅ Forgotten Access Removal

Resulting challenges:

❌ Access Sprawl

❌ Delayed Provisioning

❌ Excessive Permissions

❌ Compliance Gaps

❌ Administrative Overhead

Entitlement Management enables:

```text
Automated

Controlled

Auditable

Lifecycle-Driven Access
```

---

# 🌍 Enterprise Business Scenario

A multinational enterprise manages:

✅ 75,000 Employees

✅ 15,000 Contractors

✅ 5,000 Partners

✅ Hundreds Of Applications

✅ Thousands Of Security Groups

The Identity Governance team requires:

✅ Self-Service Access

✅ Approval-Based Provisioning

✅ Time-Bound Access

✅ External Collaboration Governance

✅ Automated Access Removal

Microsoft Entra Entitlement Management provides the framework.

---

# 🏗 Enterprise Access Governance Architecture

```mermaid
flowchart LR

A["👤 User"]

--> B["📝 Access Request"]

B

--> C["✅ Approval Workflow"]

C

--> D["🎁 Access Package"]

D

--> E["👥 Groups"]

D

--> F["📦 Applications"]

D

--> G["🌐 Guest Access"]

E

--> H["⏰ Expiration & Governance"]
```

---

# 📖 Core Concepts

---

# 📚 Catalogs

Catalogs act as containers that organize:

✅ Groups

✅ Applications

✅ SharePoint Resources

✅ Team Resources

Purpose:

Provide centralized access governance.

Example:

```text
Finance Catalog

Human Resources Catalog

Partner Access Catalog
```

---

# 🎁 Access Packages

Access Packages bundle:

✅ Security Groups

✅ Enterprise Applications

✅ Microsoft Teams

✅ SharePoint Sites

Purpose:

Deliver business-aligned access.

Example:

```text
New Employee Package

Finance Access Package

Vendor Access Package
```

---

# ✅ Approval Workflows

Approval Workflows provide:

✅ Access Validation

✅ Manager Approval

✅ Application Owner Approval

✅ Multi-Level Approval

Purpose:

Prevent unauthorized access.

---

# 👤 Self-Service Access Requests

Users can:

✅ Discover Available Packages

✅ Request Access

✅ Provide Business Justification

✅ Track Requests

Purpose:

Reduce administrative burden.

---

# ⏰ Access Expiration

Controls:

✅ Temporary Access

✅ Project-Based Access

✅ Contractor Access

✅ Guest Access

Purpose:

Automatically remove unnecessary access.

---

# 🌐 External Collaboration

Supports:

✅ Business Partners

✅ Vendors

✅ Suppliers

✅ Consultants

Purpose:

Govern B2B access securely.

---

# 🔄 Lifecycle Governance

Lifecycle Governance includes:

✅ Request

✅ Approval

✅ Provisioning

✅ Usage

✅ Review

✅ Expiration

Purpose:

Manage complete access lifecycle.

---

# 🏢 Enterprise Access Management

Combines:

✅ Entitlement Management

✅ Access Reviews

✅ PIM

✅ RBAC

✅ Lifecycle Governance

Into a comprehensive governance framework.

---

# 🏗 Entitlement Management Lifecycle

```mermaid
mindmap
  root((Entitlement Management))
    Catalogs
    Access Packages
    Approvals
    Self-Service
    Guest Access
    Expiration
    Reviews
    Governance
```

---

# 🎯 Lab Name

Entitlement Management & Access Packages

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P2

or

✅ Microsoft 365 E5 Trial

---

## Cloud Requirements

✅ Microsoft Entra Tenant

✅ Identity Governance Enabled

✅ Security Groups

✅ Enterprise Applications

✅ Test Internal Users

✅ Test Guest Users

---

## Previous Labs

✅ Lab 01 through Lab 21 Completed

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

✅ Small Test Groups

✅ Trial Licensing

✅ Existing Enterprise Applications

✅ Test Guest Accounts

Avoid:

❌ Large Guest Populations

❌ Production Access Packages

❌ Excessive Application Assignments

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Identity Governance Dashboard

Navigate:

```text
Microsoft Entra Admin Center

↓

Identity Governance
```

Expected Result:

Governance Services Visible.

---

# Step 2 – Open Entitlement Management

Navigate:

```text
Identity Governance

↓

Entitlement Management
```

Expected Result:

Entitlement Management Dashboard Visible.

---

# Step 3 – Create Catalog

Select:

```text
New Catalog
```

Name:

```text
Finance Access Catalog
```

Expected Result:

Catalog Created.

---

# Step 4 – Add Resources To Catalog

Add:

✅ Security Group

✅ Enterprise Application

✅ Microsoft 365 Group

Expected Result:

Resources Available Within Catalog.

---

# Step 5 – Create Access Package

Select:

```text
New Access Package
```

Name:

```text
Finance Employee Access Package
```

Expected Result:

Access Package Created.

---

# Step 6 – Add Resources To Package

Include:

✅ Finance Security Group

✅ Finance Application

✅ Finance Team

Expected Result:

Resources Bundled Successfully.

---

# Step 7 – Configure Access Request Policy

Configure:

```text
Users Can Request Access
```

Expected Result:

Self-Service Requests Enabled.

---

# Step 8 – Configure Approval Workflow

Approval Type:

```text
Manager Approval
```

Or

```text
Specific Approver
```

Expected Result:

Approval Process Enabled.

---

# Step 9 – Configure Requestor Scope

Allow:

```text
Internal Users
```

Expected Result:

Access Request Scope Defined.

---

# Step 10 – Configure Guest User Access

Allow:

```text
External Users
```

Expected Result:

External Collaboration Enabled.

---

# Step 11 – Configure Access Expiration

Set:

```text
90 Days
```

Expected Result:

Automatic Access Removal Configured.

---

# Step 12 – Submit Self-Service Request

Login As:

```text
Test User
```

Request:

```text
Finance Employee Access Package
```

Expected Result:

Request Submitted.

---

# Step 13 – Approve Request

Login As Approver.

Approve Request.

Expected Result:

Access Granted.

---

# Step 14 – Validate Access Assignment

Verify:

✅ Group Membership

✅ Application Access

✅ Package Assignment

Expected Result:

Package Provisioned Successfully.

---

# Step 15 – Review Assignment Lifecycle

Review:

✅ Assignment Status

✅ Expiration Date

✅ Access Duration

✅ Governance Controls

Expected Result:

Lifecycle Governance Validated.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes EntitlementManagement.Read.All,EntitlementManagement.ReadWrite.All
```

---

## View Access Packages

```powershell
Get-MgEntitlementManagementAccessPackage
```

---

## View Catalogs

```powershell
Get-MgEntitlementManagementCatalog
```

---

## View Access Package Assignments

```powershell
Get-MgEntitlementManagementAssignment
```

---

## View Groups

```powershell
Get-MgGroup
```

---

## Review Enterprise Applications

```powershell
Get-MgServicePrincipal
```

---

## Review Guest Users

```powershell
Get-MgUser `
-Filter "userType eq 'Guest'"
```

---

## Export Catalog Inventory

```powershell
Get-MgEntitlementManagementCatalog |
Export-Csv Catalogs.csv
```

---

## Export Access Packages

```powershell
Get-MgEntitlementManagementAccessPackage |
Export-Csv AccessPackages.csv
```

---

## Export Assignment Inventory

```powershell
Get-MgEntitlementManagementAssignment |
Export-Csv PackageAssignments.csv
```

---

## Review Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit `
-Top 100
```

---

# 🎨 Access Package Request Workflow

```mermaid
sequenceDiagram

participant User
participant EntitlementManagement
participant Approver
participant EntraID

User->>EntitlementManagement: Request Access

EntitlementManagement->>Approver: Approval Request

Approver-->>EntitlementManagement: Approved

EntitlementManagement->>EntraID: Provision Access

EntraID-->>User: Access Granted
```

---

# 🎨 Lifecycle Governance Workflow

```mermaid
flowchart TD

A["Access Request"]

--> B["Approval"]

--> C["Provisioning"]

--> D["Usage"]

--> E["Access Review"]

--> F["Expiration"]

--> G["Removal"]
```

---

# 🎨 Enterprise Access Management Architecture

```mermaid
flowchart LR

A["Catalog"]

--> B["Access Package"]

--> C["Access Request"]

--> D["Approval"]

--> E["Provisioning"]

--> F["Lifecycle Governance"]

--> G["Compliance"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement automated lifecycle-based access management.

---

### Deploy

✅ Catalog

✅ Access Package

✅ Approval Workflow

✅ Self-Service Access

✅ Guest User Access

✅ Assignment Expiration

✅ Governance Monitoring

Expected Result:

Enterprise Entitlement Management Framework Operational.

---

# ✅ Validation

---

## Validation 1

Catalog Created

Expected:

```text
PASS
```

---

## Validation 2

Access Package Created

Expected:

```text
PASS
```

---

## Validation 3

Approval Workflow Configured

Expected:

```text
PASS
```

---

## Validation 4

Access Request Approved

Expected:

```text
PASS
```

---

## Validation 5

Lifecycle Governance Validated

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab22-01-IdentityGovernanceDashboard.png

Lab22-02-EntitlementManagement.png

Lab22-03-CatalogCreation.png

Lab22-04-CatalogResources.png

Lab22-05-AccessPackageCreation.png

Lab22-06-ApprovalWorkflow.png

Lab22-07-SelfServiceRequest.png

Lab22-08-AccessRequestApproval.png

Lab22-09-AssignmentValidation.png

Lab22-10-GuestUserAccess.png

Lab22-11-LifecycleGovernance.png

Lab22-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-22-Entitlement-Management-Access-Packages

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Access Package Option Not Available

Cause:

Missing Entra ID P2 Licensing

Resolution:

Verify Licensing And Identity Governance Availability.

---

## Issue

Request Cannot Be Submitted

Cause:

Requestor Scope Misconfigured

Resolution:

Review Access Request Policy Configuration.

---

## Issue

Approval Workflow Not Triggering

Cause:

Approver Not Assigned

Resolution:

Verify Approval Workflow Settings.

---

## Issue

Guest User Cannot Request Access

Cause:

External Collaboration Not Enabled

Resolution:

Review Guest Access Configuration.

---

## Issue

Access Not Assigned After Approval

Cause:

Provisioning Delay

Resolution:

Review Access Package Assignment Status.

---

# 🏆 Lessons Learned

✅ Catalogs organize governed resources

✅ Access Packages simplify access delivery

✅ Approval Workflows improve security controls

✅ Self-Service reduces administrative overhead

✅ Guest User Governance protects external collaboration

✅ Access Expiration supports least privilege

✅ Lifecycle Governance improves compliance

✅ Entitlement Management is a foundational Identity Governance capability

---

# 📚 Further Learning Resources

## Microsoft Learn

### Entitlement Management Overview

https://learn.microsoft.com/entra/id-governance/entitlement-management-overview

### Access Packages

https://learn.microsoft.com/entra/id-governance/entitlement-management-access-package-create

### Catalogs

https://learn.microsoft.com/entra/id-governance/entitlement-management-catalog-create

### Access Package Requests

https://learn.microsoft.com/entra/id-governance/entitlement-management-request-access

### External User Access

https://learn.microsoft.com/entra/id-governance/entitlement-management-external-users

### Lifecycle Governance

https://learn.microsoft.com/entra/id-governance/

### Zero Trust Governance

https://learn.microsoft.com/security/zero-trust/identity

---

# ✅ Lab Completion Checklist

- [ ] Entitlement Management Dashboard Reviewed
- [ ] Catalog Created
- [ ] Resources Added To Catalog
- [ ] Access Package Created
- [ ] Approval Workflow Configured
- [ ] Self-Service Access Enabled
- [ ] Guest User Request Enabled
- [ ] Request Approved
- [ ] Access Provisioned
- [ ] Lifecycle Governance Verified
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 23 – Lifecycle Workflows & Joiner-Mover-Leaver Automation

Topics:

✅ Lifecycle Workflows

✅ Joiner Workflows

✅ Mover Workflows

✅ Leaver Workflows

✅ HR-Driven Provisioning

✅ Automated Tasks

✅ Identity Lifecycle Automation

✅ Governance Automation
