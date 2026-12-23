# 🚀 Lab 25 – Cross-Tenant Synchronization & Multi-Tenant Identity Architecture
## 🌐 Building Secure Multi-Tenant Identity Trust and Automated Cross-Tenant User Provisioning

> *"Modern enterprises rarely operate within a single tenant. Mergers, acquisitions, subsidiaries, partners, and global business units require identity architectures that securely span multiple Microsoft Entra tenants while maintaining governance, least privilege, and Zero Trust principles."*

---

# 📋 Executive Summary

This lab focuses on Microsoft Entra Cross-Tenant Synchronization and Multi-Tenant Identity Architecture, enabling organizations to automate identity provisioning and secure collaboration across multiple Entra tenants.

You will gain hands-on experience implementing:

✅ Cross-Tenant Synchronization

✅ Multi-Tenant Identity Design

✅ Cross-Tenant Provisioning

✅ Organizational Relationships

✅ Trust Configuration

✅ User Synchronization

✅ Multi-Tenant Governance

✅ Enterprise Identity Federation

This lab introduces enterprise-grade identity architectures commonly used by:

✅ Global Enterprises

✅ Mergers & Acquisitions

✅ Holding Companies

✅ Subsidiary Organizations

✅ Shared Service Organizations

✅ Strategic Partner Ecosystems

By the end of this lab, you will understand how Microsoft Entra enables secure identity sharing and lifecycle management across multiple tenants while maintaining governance and security controls.

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Identity Architect

✅ IAM Consultant

✅ Enterprise Security Architect

✅ Microsoft Security Evangelist

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Cross-Tenant Synchronization

✅ Configure Organizational Relationships

✅ Implement Cross-Tenant Provisioning

✅ Configure Trust Relationships

✅ Synchronize Users Between Tenants

✅ Design Multi-Tenant Architectures

✅ Govern Multi-Tenant Environments

✅ Implement Enterprise Federation Models

✅ Build Cross-Tenant Security Controls

---

# 🎨 Cross-Tenant Identity Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Entra Platform |
| 🟣 Federation Purple | #5C2D91 | Identity Federation |
| 🟢 Trust Green | #107C10 | Tenant Trust Relationships |
| 🟠 Synchronization Orange | #FFB900 | Identity Provisioning |
| 🔴 Security Red | #D13438 | Governance & Security Controls |
| 🌊 Connectivity Cyan | #06B6D4 | Cross-Tenant Integration |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Multi-Tenant Workspace | #1E293B | Identity Federation Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║     CROSS-TENANT SYNCHRONIZATION & MULTI-TENANT IDENTITY LAB    ║
║                                                                    ║
║      Trust → Synchronize → Govern → Secure → Collaborate       ║
║                                                                    ║
║     Building Enterprise Multi-Tenant Identity Architecture      ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Multi-Tenant Identity Matters

Modern organizations operate across:

✅ Subsidiaries

✅ Acquired Companies

✅ Partner Organizations

✅ Shared Service Entities

✅ Independent Business Units

Identity challenges include:

❌ Duplicate Accounts

❌ Manual Provisioning

❌ Access Inconsistencies

❌ Administrative Overhead

❌ Governance Gaps

Cross-Tenant Synchronization enables:

```text
One Trusted Identity

Multiple Tenants

Automated Governance
```

---

# 🌍 Enterprise Business Scenario

A multinational organization acquires three regional companies and now operates:

✅ Corporate Tenant

✅ Europe Tenant

✅ Asia-Pacific Tenant

✅ Shared Services Tenant

Corporate leadership requires:

✅ Centralized Identity Governance

✅ Automated User Provisioning

✅ Tenant-To-Tenant Trust

✅ Consistent Security Controls

✅ Unified Collaboration

Microsoft Entra Cross-Tenant Synchronization provides the solution.

---

# 🏗 Multi-Tenant Identity Architecture

```mermaid
flowchart LR

A["🏢 Corporate Tenant"]

--> B["🔄 Cross-Tenant Sync"]

B

--> C["🏢 Europe Tenant"]

B

--> D["🏢 APAC Tenant"]

B

--> E["🏢 Shared Services Tenant"]

C

--> F["👤 Synchronized Users"]

D

--> F

E

--> F
```

---

# 📖 Core Concepts

---

# 🔄 Cross-Tenant Synchronization

Cross-Tenant Synchronization enables:

✅ Automated User Provisioning

✅ Lifecycle Synchronization

✅ Identity Consistency

✅ Governance Automation

Purpose:

Synchronize identities across tenants.

---

# 🏢 Multi-Tenant Identity Design

Supports:

✅ Business Units

✅ Subsidiaries

✅ Acquisitions

✅ Regional Operations

Purpose:

Architect scalable identity platforms.

---

# 🔁 Cross-Tenant Provisioning

Provisioning includes:

✅ User Creation

✅ User Updates

✅ User Deprovisioning

✅ Lifecycle Changes

Purpose:

Maintain identity consistency.

---

# 🤝 Organizational Relationships

Relationships define:

✅ Source Tenant

✅ Target Tenant

✅ Synchronization Scope

✅ Governance Boundaries

Purpose:

Establish trusted identity connections.

---

# 🔐 Trust Configuration

Trust controls:

✅ MFA Trust

✅ Device Trust

✅ Identity Trust

✅ Conditional Access Trust

Purpose:

Reduce authentication friction securely.

---

# 👤 User Synchronization

Synchronization supports:

✅ User Profiles

✅ Group Memberships

✅ Identity Attributes

✅ Lifecycle Changes

Purpose:

Maintain aligned identities.

---

# 🏛 Multi-Tenant Governance

Governance includes:

✅ Access Reviews

✅ Lifecycle Management

✅ Identity Compliance

✅ Security Monitoring

Purpose:

Maintain security posture.

---

# 🌐 Enterprise Identity Federation

Federation enables:

✅ Seamless Authentication

✅ Trust-Based Access

✅ Reduced Identity Duplication

✅ Improved User Experience

Purpose:

Connect trusted identity domains.

---

# 🏗 Cross-Tenant Governance Model

```mermaid
mindmap
  root((Cross-Tenant Identity))
    Synchronization
    Federation
    Trust
    Provisioning
    Governance
    Collaboration
    Lifecycle
    Security
```

---

# 🎯 Lab Name

Cross-Tenant Synchronization & Multi-Tenant Identity Architecture

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P1

Recommended:

✅ Microsoft Entra ID P2

✅ Microsoft 365 E5 Trial

---

## Cloud Requirements

✅ Source Tenant

✅ Target Tenant

✅ Global Administrator Access

✅ Test User Accounts

✅ External Identities Enabled

✅ Cross-Tenant Features Enabled

---

## Previous Labs

✅ Lab 01 through Lab 24 Completed

---

## Permissions

Required:

```text
Global Administrator

Identity Governance Administrator

External Identity Administrator

User Administrator
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Two Microsoft Developer Tenants

✅ Test User Accounts

✅ Trial Licensing

✅ Small Synchronization Scope

✅ Lab-Only Administrative Accounts

Avoid:

❌ Production Tenant Synchronization

❌ Large User Populations

❌ Real Business Partner Tenants

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Prepare Source Tenant

Navigate:

```text
Microsoft Entra Admin Center

↓

Users
```

Create:

```text
SourceUser01
```

Expected Result:

Source User Available.

---

# Step 2 – Review Cross-Tenant Access Settings

Navigate:

```text
External Identities

↓

Cross-Tenant Access Settings
```

Expected Result:

Cross-Tenant Dashboard Visible.

---

# Step 3 – Add Organizational Relationship

Select:

```text
Organizational Settings

↓

Add Organization
```

Enter:

```text
Target Tenant ID
```

Expected Result:

Organization Added.

---

# Step 4 – Configure Inbound Access

Enable:

✅ B2B Collaboration

✅ MFA Trust

✅ Device Trust

Expected Result:

Inbound Trust Established.

---

# Step 5 – Configure Outbound Access

Enable:

✅ User Synchronization

✅ Resource Sharing

✅ Trust Policies

Expected Result:

Outbound Trust Established.

---

# Step 6 – Review Cross-Tenant Synchronization

Navigate:

```text
Cross-Tenant Synchronization
```

Expected Result:

Synchronization Dashboard Visible.

---

# Step 7 – Create Synchronization Configuration

Select:

```text
New Configuration
```

Expected Result:

Synchronization Configuration Created.

---

# Step 8 – Define Synchronization Scope

Include:

```text
SourceUser01
```

Expected Result:

Scope Configured.

---

# Step 9 – Configure Attribute Mapping

Review:

✅ UserPrincipalName

✅ Display Name

✅ Mail

✅ Department

Expected Result:

Attribute Mapping Completed.

---

# Step 10 – Validate Provisioning Settings

Review:

✅ Create Users

✅ Update Users

✅ Deprovision Users

Expected Result:

Provisioning Rules Defined.

---

# Step 11 – Start Initial Synchronization

Execute:

```text
Provision On Demand
```

Expected Result:

Synchronization Triggered.

---

# Step 12 – Validate User Creation

Login To Target Tenant.

Verify:

```text
SourceUser01
```

Expected Result:

User Successfully Provisioned.

---

# Step 13 – Modify User Attributes

Update:

```text
Department

Job Title
```

Expected Result:

Attribute Change Recorded.

---

# Step 14 – Run Synchronization Again

Execute:

```text
Provision On Demand
```

Expected Result:

Updated Attributes Synchronized.

---

# Step 15 – Review Governance Controls

Verify:

✅ Synchronization Logs

✅ User Lifecycle Control

✅ Tenant Trust

✅ Security Settings

Expected Result:

Multi-Tenant Governance Operational.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Policy.Read.All,Directory.Read.All
```

---

## View Users

```powershell
Get-MgUser
```

---

## View Organizational Relationships

```powershell
Get-MgPolicyCrossTenantAccessPolicyPartner
```

---

## View Cross-Tenant Access Policies

```powershell
Get-MgPolicyCrossTenantAccessPolicy
```

---

## View Groups

```powershell
Get-MgGroup
```

---

## View Guest Users

```powershell
Get-MgUser `
-Filter "userType eq 'Guest'"
```

---

## Export User Inventory

```powershell
Get-MgUser |
Export-Csv Users.csv
```

---

## Export Organizational Relationships

```powershell
Get-MgPolicyCrossTenantAccessPolicyPartner |
Export-Csv CrossTenantPartners.csv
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

## Export Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit |
Export-Csv CrossTenantAuditLogs.csv
```

---

# 🎨 Cross-Tenant Synchronization Workflow

```mermaid
sequenceDiagram

participant SourceTenant
participant SyncEngine
participant TargetTenant
participant User

SourceTenant->>SyncEngine: User Created

SyncEngine->>TargetTenant: Provision User

TargetTenant-->>SyncEngine: Success

SyncEngine-->>User: Identity Available
```

---

# 🎨 Multi-Tenant Federation Architecture

```mermaid
flowchart LR

A["Tenant A"]

--> D["Federation Layer"]

B["Tenant B"]

--> D

C["Tenant C"]

--> D

D

--> E["Cross-Tenant Trust"]

--> F["Shared Collaboration"]
```

---

# 🎨 Identity Governance Across Tenants

```mermaid
flowchart TD

A["Source Tenant"]

--> B["Synchronization"]

--> C["Target Tenant"]

--> D["Provisioning"]

--> E["Access Governance"]

--> F["Compliance"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement secure identity synchronization across multiple Entra tenants.

---

### Deploy

✅ Organizational Relationship

✅ Trust Configuration

✅ Cross-Tenant Synchronization

✅ User Provisioning

✅ Attribute Synchronization

✅ Governance Controls

✅ Identity Federation Model

Expected Result:

Enterprise Multi-Tenant Identity Architecture Operational.

---

# ✅ Validation

---

## Validation 1

Organizational Relationship Created

Expected:

```text
PASS
```

---

## Validation 2

Trust Configuration Enabled

Expected:

```text
PASS
```

---

## Validation 3

Synchronization Scope Defined

Expected:

```text
PASS
```

---

## Validation 4

User Successfully Provisioned

Expected:

```text
PASS
```

---

## Validation 5

Cross-Tenant Governance Validated

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab25-01-SourceTenantUsers.png

Lab25-02-CrossTenantAccessSettings.png

Lab25-03-OrganizationalRelationship.png

Lab25-04-InboundTrust.png

Lab25-05-OutboundTrust.png

Lab25-06-SynchronizationConfiguration.png

Lab25-07-AttributeMapping.png

Lab25-08-ProvisionOnDemand.png

Lab25-09-TargetTenantUser.png

Lab25-10-SynchronizationLogs.png

Lab25-11-GovernanceControls.png

Lab25-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-25-Cross-Tenant-Synchronization

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Organizational Relationship Cannot Be Created

Cause:

Incorrect Tenant ID

Resolution:

Verify Target Tenant Information.

---

## Issue

Synchronization Fails

Cause:

Permission Configuration Error

Resolution:

Review Synchronization Configuration.

---

## Issue

User Not Appearing In Target Tenant

Cause:

Provisioning Scope Issue

Resolution:

Validate Synchronization Scope.

---

## Issue

Attribute Updates Not Synchronizing

Cause:

Attribute Mapping Misconfiguration

Resolution:

Review Mapping Rules.

---

## Issue

Trust Relationship Not Working

Cause:

Inbound/Outbound Trust Configuration Missing

Resolution:

Review Cross-Tenant Trust Settings.

---

# 🏆 Lessons Learned

✅ Cross-Tenant Synchronization simplifies multi-tenant identity management

✅ Organizational Relationships establish tenant trust

✅ Cross-Tenant Provisioning automates user lifecycle management

✅ Identity Federation reduces administrative overhead

✅ Governance remains critical across multiple tenants

✅ Synchronization ensures identity consistency

✅ Multi-Tenant Architectures require strong trust models

✅ Cross-Tenant Identity is a strategic Microsoft Entra capability

---

# 📚 Further Learning Resources

## Microsoft Learn

### Cross-Tenant Synchronization

https://learn.microsoft.com/entra/identity/multi-tenant-organizations/cross-tenant-synchronization-overview

### Cross-Tenant Access Settings

https://learn.microsoft.com/entra/external-id/cross-tenant-access-overview

### Organizational Relationships

https://learn.microsoft.com/entra/identity/multi-tenant-organizations/

### External Identities

https://learn.microsoft.com/entra/external-id/

### Multi-Tenant Organizations

https://learn.microsoft.com/entra/identity/multi-tenant-organizations/overview

### Identity Governance

https://learn.microsoft.com/entra/id-governance/

### Zero Trust Identity

https://learn.microsoft.com/security/zero-trust/identity

---

# ✅ Lab Completion Checklist

- [ ] Source Tenant Prepared
- [ ] Organizational Relationship Created
- [ ] Inbound Trust Configured
- [ ] Outbound Trust Configured
- [ ] Synchronization Configuration Created
- [ ] Attribute Mapping Reviewed
- [ ] User Provisioned
- [ ] User Updates Synchronized
- [ ] Governance Controls Reviewed
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 26 – Microsoft Entra ID Governance Capstone Project

Topics:

✅ Identity Governance Architecture

✅ Lifecycle Workflows

✅ Entitlement Management

✅ Access Reviews

✅ PIM Governance

✅ Guest Governance

✅ Multi-Tenant Governance

✅ Enterprise Identity Governance Strategy
