# 🚀 Lab 21 – Access Reviews & Identity Governance
## 🔍 Ensuring the Right People Have the Right Access Through Continuous Governance

> *"Access granted once should never be trusted forever. Identity Governance ensures access remains appropriate, justified, compliant, and auditable throughout its lifecycle."*

---

# 📋 Executive Summary

This lab focuses on Microsoft Entra Identity Governance and Access Reviews, helping organizations continuously validate user access to groups, applications, privileged roles, and external resources.

You will gain hands-on experience implementing:

✅ Access Reviews

✅ Group Membership Reviews

✅ Application Access Reviews

✅ Guest User Reviews

✅ Recurring Reviews

✅ Reviewer Delegation

✅ Identity Governance Lifecycle

✅ Compliance & Audit Readiness

This lab introduces operational governance processes used by enterprises to ensure users retain only the access necessary for their business functions.

By the end of this lab, you will understand how organizations:

✅ Prevent access creep

✅ Remove stale permissions

✅ Govern guest access

✅ Meet regulatory requirements

✅ Improve audit readiness

✅ Enforce Zero Trust governance principles

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Identity Governance Administrator

✅ IAM Consultant

✅ Compliance Officer

✅ Security Architect

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Configure Access Reviews

✅ Review Group Memberships

✅ Review Application Assignments

✅ Manage Guest User Governance

✅ Configure Recurring Reviews

✅ Delegate Review Responsibilities

✅ Implement Governance Lifecycles

✅ Prepare For Audits

✅ Design Enterprise Governance Strategies

---

# 🎨 Identity Governance Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Governance Purple | #5C2D91 | Identity Governance |
| 🟢 Compliance Green | #107C10 | Approved Access |
| 🟠 Review Orange | #FFB900 | Access Review Activities |
| 🔴 Risk Red | #D13438 | Excessive Access Risk |
| 🌊 Audit Cyan | #06B6D4 | Governance Visibility |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Governance Workspace | #1E293B | Access Governance Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║          ACCESS REVIEWS & IDENTITY GOVERNANCE LAB               ║
║                                                                    ║
║      Review → Validate → Govern → Certify → Audit              ║
║                                                                    ║
║         Building Continuous Access Governance                  ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Identity Governance Matters

Over time organizations accumulate:

✅ Excessive Permissions

✅ Stale Access

✅ Dormant Accounts

✅ Former Employee Access

✅ Guest User Sprawl

✅ Forgotten Privileges

This creates:

❌ Security Risk

❌ Audit Findings

❌ Compliance Violations

❌ Insider Threat Exposure

Identity Governance ensures:

```text
Access Is

Validated

Justified

Certified

Continuously
```

---

# 🌍 Enterprise Business Scenario

A global financial enterprise manages:

✅ 50,000 Employees

✅ 12,000 Contractors

✅ 3,500 Guest Users

✅ 1,500 Security Groups

✅ Hundreds Of Applications

Auditors require:

✅ Quarterly Access Reviews

✅ Guest User Validation

✅ Privileged Access Certification

✅ Evidence Of Approval

Microsoft Entra Identity Governance provides the required capabilities.

---

# 🏗 Identity Governance Architecture

```mermaid
flowchart LR

A["👤 Users"]

--> B["🔍 Access Reviews"]

B

--> C["👥 Groups"]

B

--> D["📦 Applications"]

B

--> E["👑 Privileged Roles"]

B

--> F["🌐 Guest Users"]

F

--> G["✅ Governance Outcomes"]
```

---

# 📖 Core Concepts

---

# 🔍 Access Reviews

Access Reviews allow organizations to:

✅ Validate Existing Access

✅ Remove Unnecessary Access

✅ Certify User Permissions

Purpose:

Reduce access risk.

---

# 👥 Group Membership Reviews

Review:

✅ Security Groups

✅ Microsoft 365 Groups

✅ Administrative Groups

Purpose:

Confirm ongoing membership requirements.

---

# 📦 Application Access Reviews

Review:

✅ Enterprise Applications

✅ SaaS Applications

✅ Internal Applications

Purpose:

Validate application assignments.

---

# 🌐 Guest User Reviews

Review:

✅ B2B Guests

✅ Vendors

✅ Contractors

✅ Partners

Purpose:

Prevent guest account sprawl.

---

# 🔄 Recurring Reviews

Automate reviews:

✅ Monthly

✅ Quarterly

✅ Semi-Annually

✅ Annually

Purpose:

Support continuous governance.

---

# 👤 Reviewer Delegation

Assign reviews to:

✅ Managers

✅ Resource Owners

✅ Application Owners

✅ Security Teams

Purpose:

Distribute governance responsibilities.

---

# 🏛 Identity Governance Lifecycle

Stages:

✅ Provision

✅ Access Assignment

✅ Access Review

✅ Recertification

✅ Deprovisioning

Purpose:

Manage complete access lifecycle.

---

# 📋 Compliance & Audit Readiness

Governance supports:

✅ ISO 27001

✅ SOX

✅ HIPAA

✅ PCI-DSS

✅ Internal Policies

Purpose:

Demonstrate controlled access governance.

---

# 🏗 Identity Governance Lifecycle Model

```mermaid
mindmap
  root((Identity Governance))
    Access Reviews
    Group Reviews
    Application Reviews
    Guest Reviews
    Recurring Reviews
    Reviewer Delegation
    Compliance
    Auditing
```

---

# 🎯 Lab Name

Access Reviews & Identity Governance

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P2

or

✅ Microsoft 365 E5 Trial

---

## Cloud Requirements

✅ Microsoft Entra Tenant

✅ Multiple Test Users

✅ Security Groups

✅ Enterprise Applications

✅ Guest Accounts

✅ PIM Configured (Optional)

---

## Previous Labs

✅ Lab 01 through Lab 20 Completed

---

## Permissions

Required:

```text
Global Administrator

Identity Governance Administrator

User Administrator

Security Administrator
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Existing Microsoft 365 Developer Tenant

✅ Test Guest Accounts

✅ Test Security Groups

✅ Trial Licensing

✅ Existing PIM Environment

Avoid:

❌ Production Users

❌ Large Guest Populations

❌ Excessive Application Integrations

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

Identity Governance Dashboard Visible.

---

# Step 2 – Review Access Reviews

Navigate:

```text
Identity Governance

↓

Access Reviews
```

Expected Result:

Access Review Dashboard Visible.

---

# Step 3 – Create Test Security Group

Create:

```text
Finance-Review-Group
```

Expected Result:

Review Scope Available.

---

# Step 4 – Add Test Users

Add:

```text
User01

User02

User03
```

Expected Result:

Group Membership Established.

---

# Step 5 – Create Group Membership Review

Select:

```text
Teams + Groups
```

Review Type:

```text
Group Membership
```

Expected Result:

Review Wizard Opened.

---

# Step 6 – Configure Reviewers

Assign:

```text
Group Owner
```

Or:

```text
Specific Reviewer
```

Expected Result:

Reviewer Assigned.

---

# Step 7 – Configure Review Settings

Enable:

✅ Auto Apply Results

✅ Notify Reviewers

✅ Justification Required

Expected Result:

Governance Controls Configured.

---

# Step 8 – Configure Recurrence

Select:

```text
Quarterly
```

Expected Result:

Recurring Governance Enabled.

---

# Step 9 – Launch Review

Start Review.

Expected Result:

Review Available For Processing.

---

# Step 10 – Complete Review Decision

Approve:

✅ Required Users

Deny:

✅ Unnecessary Users

Expected Result:

Review Completed.

---

# Step 11 – Create Application Access Review

Select:

```text
Application Review
```

Choose:

```text
Enterprise Application
```

Expected Result:

Application Governance Configured.

---

# Step 12 – Create Guest User Review

Select:

```text
Guest Users
```

Configure:

```text
Quarterly Review
```

Expected Result:

Guest Governance Enabled.

---

# Step 13 – Review Completed Actions

Review:

✅ Removed Users

✅ Approved Users

✅ Guest Decisions

Expected Result:

Governance Changes Applied.

---

# Step 14 – Review Audit Evidence

Navigate:

```text
Audit Logs
```

Expected Result:

Review Evidence Visible.

---

# Step 15 – Build Governance Framework

Document:

✅ Review Frequency

✅ Reviewers

✅ Escalation Process

✅ Compliance Requirements

Expected Result:

Identity Governance Model Established.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes AccessReview.Read.All,AccessReview.ReadWrite.All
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

## View Group Members

```powershell
Get-MgGroupMember `
-GroupId "<GroupID>"
```

---

## View Enterprise Applications

```powershell
Get-MgServicePrincipal
```

---

## View Administrative Units

```powershell
Get-MgDirectoryAdministrativeUnit
```

---

## Review Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit `
-Top 100
```

---

## Export Group Memberships

```powershell
Get-MgGroup |
Export-Csv Groups.csv
```

---

## Export Users

```powershell
Get-MgUser |
Export-Csv Users.csv
```

---

## Export Audit Activity

```powershell
Get-MgAuditLogDirectoryAudit |
Export-Csv AccessReviewAudit.csv
```

---

## Review Guest Users

```powershell
Get-MgUser `
-Filter "userType eq 'Guest'"
```

---

# 🎨 Access Review Workflow

```mermaid
sequenceDiagram

participant User
participant Reviewer
participant Governance
participant EntraID

Governance->>Reviewer: Review Request

Reviewer->>Governance: Approve / Deny

Governance->>EntraID: Apply Decision

EntraID-->>Governance: Membership Updated
```

---

# 🎨 Identity Governance Lifecycle

```mermaid
flowchart TD

A["Provision User"]

--> B["Assign Access"]

--> C["Access Review"]

--> D["Recertification"]

--> E["Remove Access"]

--> F["Audit Evidence"]
```

---

# 🎨 Governance Certification Model

```mermaid
flowchart LR

A["Users"]

--> B["Groups"]

--> C["Applications"]

--> D["Access Reviews"]

--> E["Compliance"]

--> F["Audit Readiness"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement a complete access certification process.

---

### Deploy

✅ Group Membership Review

✅ Application Review

✅ Guest User Review

✅ Recurring Review

✅ Reviewer Delegation

✅ Audit Review

✅ Governance Framework

Expected Result:

Identity Governance Program Operational.

---

# ✅ Validation

---

## Validation 1

Access Review Created

Expected:

```text
PASS
```

---

## Validation 2

Group Membership Review Completed

Expected:

```text
PASS
```

---

## Validation 3

Application Access Review Created

Expected:

```text
PASS
```

---

## Validation 4

Guest User Review Completed

Expected:

```text
PASS
```

---

## Validation 5

Governance Framework Documented

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab21-01-IdentityGovernanceDashboard.png

Lab21-02-AccessReviews.png

Lab21-03-FinanceReviewGroup.png

Lab21-04-ReviewConfiguration.png

Lab21-05-ReviewerAssignment.png

Lab21-06-RecurringReview.png

Lab21-07-ReviewDecision.png

Lab21-08-ApplicationReview.png

Lab21-09-GuestUserReview.png

Lab21-10-GovernanceResults.png

Lab21-11-AuditEvidence.png

Lab21-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-21-Access-Reviews-Identity-Governance

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Access Reviews Not Available

Cause:

Missing Entra ID P2 License

Resolution:

Verify Licensing Assignment.

---

## Issue

Reviewer Cannot Review

Cause:

Reviewer Assignment Incorrect

Resolution:

Verify Reviewer Configuration.

---

## Issue

Review Results Not Applied

Cause:

Auto Apply Disabled

Resolution:

Enable Automatic Result Application.

---

## Issue

Guest Users Not Visible

Cause:

No Guest Accounts Present

Resolution:

Create Test Guest Accounts.

---

## Issue

Audit Logs Missing Review Activity

Cause:

Replication Delay

Resolution:

Wait Several Minutes And Refresh Logs.

---

# 🏆 Lessons Learned

✅ Access Reviews reduce access creep

✅ Group Membership Reviews improve security governance

✅ Application Reviews validate business access

✅ Guest Reviews reduce external user risk

✅ Recurring Reviews enable continuous governance

✅ Reviewer Delegation scales governance operations

✅ Identity Governance supports compliance readiness

✅ Access Reviews are a critical Microsoft Entra Identity Governance capability

---

# 📚 Further Learning Resources

## Microsoft Learn

### Access Reviews Overview

https://learn.microsoft.com/entra/id-governance/access-reviews-overview

### Create Access Reviews

https://learn.microsoft.com/entra/id-governance/create-access-review

### Guest User Access Reviews

https://learn.microsoft.com/entra/id-governance/manage-guest-access-with-access-reviews

### Identity Governance Overview

https://learn.microsoft.com/entra/id-governance/

### Lifecycle Workflows

https://learn.microsoft.com/entra/id-governance/lifecycle-workflows-overview

### PIM Access Reviews

https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-how-to-start-security-review

### Zero Trust Governance

https://learn.microsoft.com/security/zero-trust/identity

---

# ✅ Lab Completion Checklist

- [ ] Identity Governance Dashboard Reviewed
- [ ] Access Review Created
- [ ] Group Membership Review Configured
- [ ] Reviewer Assigned
- [ ] Recurring Review Configured
- [ ] Application Access Review Created
- [ ] Guest User Review Created
- [ ] Review Decisions Applied
- [ ] Audit Evidence Reviewed
- [ ] Governance Framework Documented
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 22 – Entitlement Management & Access Packages

Topics:

✅ Catalogs

✅ Access Packages

✅ Approval Workflows

✅ Self-Service Access Requests

✅ Access Expiration

✅ External Collaboration

✅ Lifecycle Governance

✅ Enterprise Access Management
