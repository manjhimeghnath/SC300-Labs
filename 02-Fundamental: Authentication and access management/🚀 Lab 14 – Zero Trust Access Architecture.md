# 🚀 Lab 14 – Zero Trust Access Architecture
## 🛡 Designing Identity-First Security Based on “Never Trust, Always Verify”

> *"Zero Trust is not a product. It is a security strategy that assumes compromise, continuously validates trust, and enforces least-privileged access using identity as the primary security control plane."*

---

# 📋 Executive Summary

This lab focuses on designing and implementing a Microsoft Zero Trust Identity Architecture using Microsoft Entra ID, Conditional Access, Device Trust, Identity Protection, Privileged Access Controls, and Risk-Based Access Enforcement.

You will gain hands-on experience implementing:

✅ Verify Explicitly

✅ Least Privilege Access

✅ Assume Breach

✅ Identity-Centric Security

✅ Device Trust

✅ Conditional Access Design Patterns

✅ Privileged Access Controls

✅ Enterprise Zero Trust Architecture

This lab transitions from individual Conditional Access policies to designing a complete enterprise-grade Zero Trust identity strategy.

By the end of this lab, you will understand how modern organizations:

✅ Protect identities

✅ Secure devices

✅ Protect applications

✅ Minimize attack surfaces

✅ Control privileged access

✅ Implement continuous validation

This lab supports:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Enterprise Identity Architect

✅ IAM Consultant

✅ Zero Trust Architect

✅ Microsoft Security Evangelist

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Zero Trust Principles

✅ Design Identity-Centric Security Architectures

✅ Implement Device Trust Controls

✅ Configure Least Privilege Access

✅ Implement Privileged Access Protection

✅ Build Conditional Access Design Patterns

✅ Apply Assume Breach Methodology

✅ Design Enterprise Zero Trust Architectures

✅ Validate Security Controls

---

# 🎨 Zero Trust Architecture Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Security Platform |
| 🟣 Zero Trust Purple | #5C2D91 | Identity Security Architecture |
| 🟢 Trusted Access Green | #107C10 | Verified Access |
| 🟠 Conditional Orange | #FFB900 | Trust Evaluation |
| 🔴 Risk Red | #D13438 | Threat & Compromise Protection |
| 🌊 Trust Cyan | #06B6D4 | Identity Signals |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Zero Trust Workspace | #1E293B | Architecture Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║              ZERO TRUST ACCESS ARCHITECTURE LAB                 ║
║                                                                    ║
║     Verify → Evaluate → Enforce → Protect → Monitor             ║
║                                                                    ║
║        Building Modern Identity-Centric Security                ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Zero Trust Matters

Traditional security relied on:

✅ Corporate Networks

✅ VPNs

✅ Trusted Internal Users

✅ Perimeter Security

Modern attacks bypass these assumptions through:

✅ Phishing

✅ Credential Theft

✅ Token Theft

✅ Insider Threats

✅ Session Hijacking

✅ Cloud Misconfigurations

Zero Trust assumes:

```text
Breach Is Possible

Trust Must Be Earned

Verification Is Continuous
```

---

# 🌍 Enterprise Business Scenario

A multinational financial organization supports:

✅ 50,000 Employees

✅ Hybrid Workforce

✅ Cloud Applications

✅ Third-Party Contractors

✅ Mobile Devices

Security leadership mandates:

✅ MFA Everywhere

✅ Device Trust

✅ Least Privilege

✅ Continuous Validation

✅ Identity Risk Controls

The organization adopts Microsoft Zero Trust.

---

# 🏗 Enterprise Zero Trust Architecture

```mermaid
flowchart LR

A["👤 Identity"]

--> B["🛡 Microsoft Entra ID"]

C["💻 Device"]

--> B

D["📦 Application"]

--> B

E["🌍 Risk Signals"]

--> B

F["📊 Identity Protection"]

--> B

B

--> G["✅ Allow"]

B

--> H["📱 Require MFA"]

B

--> I["❌ Block Access"]
```

---

# 📖 Core Concepts

---

# ✅ Verify Explicitly

Verify all requests based on:

✅ Identity

✅ Device

✅ Location

✅ Risk

✅ Application

✅ Authentication Strength

Purpose:

Every access request must be validated.

---

# 🔐 Least Privilege Access

Provide:

✅ Minimum Necessary Permissions

✅ Time-Limited Privileges

✅ Just-In-Time Access

✅ Role Segregation

Purpose:

Reduce attack impact.

---

# 🚨 Assume Breach

Assume:

✅ Credentials Are Stolen

✅ Devices Are Compromised

✅ Sessions Can Be Hijacked

Purpose:

Build resilient security controls.

---

# 👤 Identity-Centric Security

Identity becomes the primary:

✅ Security Boundary

✅ Trust Signal

✅ Access Decision Factor

Purpose:

Move security away from network trust.

---

# 💻 Device Trust

Device evaluation includes:

✅ Compliance

✅ Health

✅ Management Status

✅ Risk Level

Purpose:

Ensure trusted devices access resources.

---

# 🛡 Conditional Access Design Patterns

Common patterns include:

✅ Require MFA

✅ Block Legacy Authentication

✅ Require Compliant Device

✅ Require Authentication Strength

✅ Require Passwordless MFA

Purpose:

Standardize policy implementation.

---

# 👑 Privileged Access Controls

Protect privileged accounts using:

✅ PIM

✅ MFA

✅ Authentication Strengths

✅ Dedicated Admin Workstations

✅ Conditional Access

Purpose:

Protect administrative identities.

---

# 🏛 Enterprise Zero Trust Architecture

Combines:

✅ Identity

✅ Device

✅ Application

✅ Data

✅ Infrastructure

✅ Analytics

Into a unified security strategy.

---

# 🏗 Microsoft Zero Trust Pillars

```mermaid
mindmap
  root((Zero Trust))
    Identity
    Devices
    Applications
    Data
    Infrastructure
    Network
    Analytics
```

---

# 🎯 Lab Name

Zero Trust Access Architecture

---

# 🔧 Prerequisites

## Subscription Requirements

✅ Microsoft Entra ID P1/P2

✅ Microsoft 365 E5 Trial

✅ Microsoft Defender Trial (Optional)

---

## Cloud Requirements

✅ Microsoft Entra ID Tenant

✅ Test Users

✅ Device Objects

✅ Conditional Access Enabled

✅ Identity Protection Enabled

---

## Previous Labs

✅ Lab 01 – Active Directory Foundation

✅ Lab 02 – Entra ID Fundamentals

✅ Lab 03 – User Lifecycle Management

✅ Lab 04 – Group Management Deep Dive

✅ Lab 05 – Hybrid Identity

✅ Lab 06 – Hybrid Authentication

✅ Lab 07 – Identity Troubleshooting

✅ Lab 08 – Modern Authentication

✅ Lab 09 – MFA

✅ Lab 10 – Passwordless Authentication

✅ Lab 11 – SSPR

✅ Lab 12 – Conditional Access Fundamentals

✅ Lab 13 – Advanced Conditional Access

---

## Permissions

Required:

```text
Global Administrator

Conditional Access Administrator

Security Administrator
```

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft 365 Developer Tenant

✅ Test Groups

✅ Report-Only Conditional Access

✅ Evaluation Licensing

✅ Existing Lab Infrastructure

Avoid:

❌ Production-Wide Deployments

❌ Additional Azure Resources

❌ Uncontrolled Policy Rollout

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Microsoft Zero Trust Principles

Study:

```text
Verify Explicitly

Least Privilege

Assume Breach
```

Expected Result:

Zero Trust Framework Understood.

---

# Step 2 – Create Zero Trust Test Group

Create:

```text
ZeroTrust-Pilot-Users
```

Expected Result:

Pilot Population Created.

---

# Step 3 – Review Identity Protection

Navigate:

```text
Protection

↓

Identity Protection
```

Review:

✅ Risky Users

✅ Risk Policies

✅ Sign-In Risk

Expected Result:

Identity Risk Visibility Enabled.

---

# Step 4 – Create MFA Policy

Configure:

```text
All Cloud Apps

↓

Require MFA
```

Expected Result:

Baseline Authentication Security Applied.

---

# Step 5 – Create Device Compliance Policy

Configure:

```text
Require Compliant Device
```

Expected Result:

Device Trust Enforced.

---

# Step 6 – Implement Authentication Strength

Require:

```text
Passwordless MFA
```

Expected Result:

Strong Authentication Required.

---

# Step 7 – Configure Privileged User Protection

Create Group:

```text
Privileged-Admins
```

Apply:

✅ Phishing Resistant MFA

✅ Risk-Based Access

✅ Device Requirements

Expected Result:

Privileged Access Protected.

---

# Step 8 – Block Legacy Authentication

Create Policy:

```text
Block Legacy Authentication
```

Expected Result:

Legacy Authentication Disabled.

---

# Step 9 – Configure Named Locations

Create:

```text
Corporate Offices

Trusted Networks
```

Expected Result:

Location Awareness Established.

---

# Step 10 – Configure Session Controls

Review:

✅ Sign-In Frequency

✅ Persistent Sessions

✅ Continuous Evaluation

Expected Result:

Session Security Enforced.

---

# Step 11 – Review Device Trust

Navigate:

```text
Devices

↓

All Devices
```

Review:

✅ Compliance

✅ Join Type

✅ Ownership

Expected Result:

Device Trust Visibility Available.

---

# Step 12 – Review Conditional Access Policies

Evaluate:

✅ MFA

✅ Device Controls

✅ Risk Controls

Expected Result:

Zero Trust Policies Operational.

---

# Step 13 – Review Sign-In Logs

Analyze:

✅ Authentication Method

✅ Device State

✅ Location

✅ Risk

Expected Result:

Access Decisions Visible.

---

# Step 14 – Simulate Zero Trust Evaluation

Test:

✅ Trusted Device

✅ Untrusted Device

✅ External Location

Expected Result:

Policy Decisions Applied.

---

# Step 15 – Build Enterprise Zero Trust Blueprint

Document:

✅ User Controls

✅ Device Controls

✅ Session Controls

✅ Administrative Controls

Expected Result:

Zero Trust Architecture Defined.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Policy.Read.All,Device.Read.All
```

---

## View Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## View Named Locations

```powershell
Get-MgIdentityConditionalAccessNamedLocation
```

---

## View Authentication Strength Policies

```powershell
Get-MgPolicyAuthenticationStrengthPolicy
```

---

## View Risky Users

```powershell
Get-MgRiskyUser
```

---

## View Risk Detections

```powershell
Get-MgRiskDetection
```

---

## View Devices

```powershell
Get-MgDevice
```

---

## View Device Compliance Details

```powershell
Get-MgDevice |
Select DisplayName,TrustType
```

---

## View Sign-In Logs

```powershell
Get-MgAuditLogSignIn `
-Top 100
```

---

## Export Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy |
Export-Csv ZeroTrustPolicies.csv
```

---

## Export Devices

```powershell
Get-MgDevice |
Export-Csv Devices.csv
```

---

# 🎨 Zero Trust Decision Flow

```mermaid
sequenceDiagram

participant User
participant Device
participant EntraID
participant PolicyEngine

User->>EntraID: Sign-In Request

Device->>EntraID: Device Claims

EntraID->>PolicyEngine: Evaluate Signals

PolicyEngine-->>EntraID: Decision

EntraID-->>User: Allow / Challenge / Block
```

---

# 🎨 Verify Explicitly Model

```mermaid
flowchart TD

A["User Request"]

--> B["Identity Validation"]

--> C["Device Validation"]

--> D["Risk Validation"]

--> E["Authentication Validation"]

--> F["Access Decision"]
```

---

# 🎨 Enterprise Zero Trust Architecture

```mermaid
flowchart LR

A["Identity"]

--> G["Zero Trust Engine"]

B["Device"]

--> G

C["Applications"]

--> G

D["Data"]

--> G

E["Infrastructure"]

--> G

F["Analytics"]

--> G

G

--> H["Access Decision"]
```

---

# 🧪 Hands-On Exercise

## Objective

Implement a Zero Trust identity architecture.

---

### Deploy

✅ MFA Policies

✅ Device Trust Controls

✅ Risk Evaluation

✅ Authentication Strengths

✅ Privileged User Protection

✅ Session Controls

✅ Conditional Access Enforcement

Expected Result:

Enterprise Zero Trust Environment Operational.

---

# ✅ Validation

---

## Validation 1

MFA Policy Operational

Expected:

```text
PASS
```

---

## Validation 2

Device Trust Controls Enabled

Expected:

```text
PASS
```

---

## Validation 3

Authentication Strength Applied

Expected:

```text
PASS
```

---

## Validation 4

Privileged Access Protected

Expected:

```text
PASS
```

---

## Validation 5

Zero Trust Policy Architecture Validated

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab14-01-ZeroTrustPrinciples.png

Lab14-02-ZeroTrustPilotGroup.png

Lab14-03-IdentityProtection.png

Lab14-04-MFAPolicy.png

Lab14-05-DeviceTrustPolicy.png

Lab14-06-AuthenticationStrength.png

Lab14-07-PrivilegedUserPolicy.png

Lab14-08-LegacyAuthBlock.png

Lab14-09-NamedLocations.png

Lab14-10-SessionControls.png

Lab14-11-SignInLogs.png

Lab14-12-ZeroTrustArchitecture.png
```

Store Under:

```text
SC300-Labs

└── Lab-14-Zero-Trust-Access-Architecture

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

MFA Not Triggering

Cause:

Conditional Access Assignment Error

Resolution:

Verify User Scope And Application Assignment.

---

## Issue

Device Compliance Not Detected

Cause:

Device Not Properly Registered

Resolution:

Review Device Join And Compliance State.

---

## Issue

Authentication Strength Not Applied

Cause:

Policy Evaluation Conflict

Resolution:

Review CA Policy Sequence.

---

## Issue

Privileged User Access Blocked

Cause:

Policy Overlap

Resolution:

Validate Exclusions And Emergency Accounts.

---

## Issue

Sign-In Logs Missing Policy Data

Cause:

Policy Not Triggered

Resolution:

Validate Test Scenario Conditions.

---

# 🏆 Lessons Learned

✅ Zero Trust assumes compromise

✅ Identity becomes the primary security perimeter

✅ Verify Explicitly strengthens access decisions

✅ Least Privilege reduces attack impact

✅ Device Trust improves access confidence

✅ Conditional Access enforces Zero Trust controls

✅ Privileged users require additional protections

✅ Zero Trust architecture is a foundational SC-300 and SC-100 capability

---

# 📚 Further Learning Resources

## Microsoft Learn

### Zero Trust Overview

https://learn.microsoft.com/security/zero-trust/

### Identity And Access Management

https://learn.microsoft.com/security/zero-trust/identity

### Conditional Access

https://learn.microsoft.com/entra/identity/conditional-access/overview

### Identity Protection

https://learn.microsoft.com/entra/id-protection/

### Authentication Strengths

https://learn.microsoft.com/entra/identity/authentication/concept-authentication-strengths

### Device Trust

https://learn.microsoft.com/entra/identity/devices/

### Privileged Access Strategy

https://learn.microsoft.com/security/privileged-access-workstations/

---

# ✅ Lab Completion Checklist

- [ ] Zero Trust Principles Reviewed
- [ ] Pilot Group Created
- [ ] Identity Protection Reviewed
- [ ] MFA Policy Implemented
- [ ] Device Trust Configured
- [ ] Authentication Strength Applied
- [ ] Privileged User Protection Enabled
- [ ] Legacy Authentication Blocked
- [ ] Named Locations Configured
- [ ] Session Controls Reviewed
- [ ] Sign-In Logs Analyzed
- [ ] Automation Commands Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 15 – Continuous Access Evaluation (CAE) & Session Security

Topics:

✅ Continuous Access Evaluation

✅ Token Revocation

✅ Session Risk Evaluation

✅ Real-Time Access Enforcement

✅ Conditional Access Session Controls

✅ Token Lifetime Management

✅ Secure Session Architecture

✅ Adaptive Session Security
