# 🚀 Lab 08 – Modern Authentication Deep Dive
## 🔐 Understanding How Modern Identity Protocols Secure Enterprise Applications

> *"Modern authentication is the foundation of Zero Trust. Understanding OAuth, OpenID Connect, SAML, and JWT tokens is essential for every Identity Administrator, Security Engineer, and Cybersecurity Architect."*

---

# 📋 Executive Summary

This lab focuses on Modern Authentication Protocols and Enterprise Authentication Architecture used by Microsoft Entra ID, Microsoft 365, cloud applications, SaaS platforms, APIs, and enterprise identity systems.

You will gain hands-on experience with:

✅ OAuth 2.0

✅ OpenID Connect (OIDC)

✅ SAML 2.0

✅ WS-Federation

✅ JWT Tokens

✅ Claims-Based Authentication

✅ Authorization Flows

✅ Enterprise Authentication Design

By the end of this lab, you will understand how modern authentication secures:

✅ Microsoft 365

✅ Azure Applications

✅ Enterprise SaaS Platforms

✅ APIs

✅ Mobile Applications

✅ Hybrid Identity Environments

This knowledge forms the foundation of:

✅ SC-300 Identity and Access Administrator

✅ SC-100 Cybersecurity Architect

✅ Zero Trust Architecture

✅ Identity Security Consulting

✅ Hybrid Identity Design

✅ Application Security Architecture

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Understand OAuth 2.0 Architecture

✅ Configure OpenID Connect Applications

✅ Understand SAML-Based Authentication

✅ Understand WS-Federation

✅ Decode and Analyze JWT Tokens

✅ Understand Claims-Based Authentication

✅ Analyze Authorization Flows

✅ Design Enterprise Authentication Architectures

✅ Troubleshoot Authentication Issues

---

# 🎨 Modern Authentication Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Identity Platform |
| 🟣 Authentication Purple | #5C2D91 | Authentication Protocols |
| 🟢 Authorization Green | #107C10 | Successful Access |
| 🟠 Federation Orange | #FFB900 | Federation Protocols |
| 🔴 Security Red | #D13438 | Identity Security |
| 🌊 Token Cyan | #06B6D4 | Token-Based Authentication |
| ⚫ Dark Background | #0F172A | Security Theme |
| 🌌 Identity Workspace | #1E293B | Authentication Operations |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║             MODERN AUTHENTICATION DEEP DIVE LAB                 ║
║                                                                    ║
║      Authenticate → Authorize → Tokenize → Access               ║
║                                                                    ║
║         Understanding Modern Enterprise Identity                ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Why Modern Authentication Matters

Legacy authentication relied upon:

✅ NTLM

✅ Kerberos

✅ LDAP

✅ Basic Authentication

Modern applications require:

✅ Cloud Authentication

✅ APIs

✅ Mobile Applications

✅ SaaS Applications

✅ Zero Trust Security

Modern authentication provides:

✅ Token-Based Authentication

✅ Federation

✅ Least Privilege Access

✅ Conditional Access

✅ MFA Integration

✅ Secure Authorization

---

# 🌍 Enterprise Business Scenario

A global enterprise uses:

✅ Microsoft 365

✅ Salesforce

✅ Workday

✅ ServiceNow

✅ Azure

✅ Custom APIs

Users want:

```text
One Login

Multiple Applications

Secure Access

Seamless Experience
```

Modern Authentication makes this possible.

---

# 🏗 Enterprise Authentication Architecture

```mermaid
flowchart LR

A["👤 User"]

--> B["☁️ Microsoft Entra ID"]

B

--> C["🎟 Authentication Token"]

C

--> D["📦 SaaS Application"]

C

--> E["☁️ Azure Application"]

C

--> F["🔗 API Access"]
```

---

# 📖 Core Concepts

---

# 🔐 OAuth 2.0

OAuth is:

```text
Authorization Framework
```

Purpose:

Allow an application to access resources without exposing passwords.

Examples:

✅ Microsoft Graph

✅ Azure APIs

✅ Microsoft 365 APIs

OAuth Components:

✅ Resource Owner

✅ Client Application

✅ Authorization Server

✅ Resource Server

---

# 🪪 OpenID Connect (OIDC)

OIDC adds:

```text
Authentication
```

On top of OAuth 2.0.

Provides:

✅ Identity Verification

✅ User Authentication

✅ User Profile Information

Commonly used by:

✅ Microsoft 365

✅ Azure

✅ Web Applications

✅ Mobile Applications

---

# 🔗 SAML 2.0

Security Assertion Markup Language.

Purpose:

```text
Federated Authentication
```

Used by:

✅ ServiceNow

✅ Salesforce

✅ Workday

✅ Enterprise Applications

Provides:

✅ Single Sign-On

✅ Federated Authentication

---

# 🌐 WS-Federation

Legacy Microsoft Federation Protocol.

Commonly used by:

✅ Older Microsoft Applications

✅ Legacy Enterprise Systems

Provides:

✅ Claims-Based Authentication

✅ Federation Support

---

# 🎟 JWT Tokens

JSON Web Tokens contain:

✅ User Identity

✅ Claims

✅ Permissions

✅ Authentication Information

Structure:

```text
Header

Payload

Signature
```

---

# 🏷 Claims-Based Authentication

Claims include:

✅ Name

✅ Department

✅ Email

✅ Groups

✅ Roles

✅ Location

Purpose:

Applications make authorization decisions based on claims.

---

# 🔄 Authorization Flows

Common OAuth Flows:

✅ Authorization Code Flow

✅ Device Code Flow

✅ Client Credentials Flow

✅ On-Behalf-Of Flow

✅ Refresh Token Flow

Purpose:

Provide secure authorization.

---

# 🏛 Enterprise Authentication Architecture

Combines:

✅ Identity Providers

✅ Applications

✅ APIs

✅ Conditional Access

✅ MFA

✅ Token Services

Into a unified authentication platform.

---

# 🏗 Authentication Protocol Landscape

```mermaid
mindmap
  root((Authentication))
    OAuth2
    OpenID Connect
    SAML 2.0
    WS-Federation
    JWT Tokens
    Claims
    Authorization
```

---

# 🎯 Lab Name

Modern Authentication Deep Dive

---

# 🔧 Prerequisites

## Cloud Requirements

✅ Microsoft Entra ID Tenant

✅ Microsoft 365 Developer Tenant

✅ Global Administrator

✅ Test Users

---

## Previous Labs

✅ Lab 01 – Active Directory Foundation

✅ Lab 02 – Microsoft Entra ID Fundamentals

✅ Lab 03 – User Lifecycle Management

✅ Lab 04 – Group Management Deep Dive

✅ Lab 05 – Entra Connect & Hybrid Identity

✅ Lab 06 – Hybrid Authentication Architecture

✅ Lab 07 – Identity Troubleshooting & Synchronization Diagnostics

---

## Recommended Tools

✅ Browser Developer Tools

✅ JWT Decoder

✅ Microsoft Graph Explorer

✅ Entra Admin Center

---

# 💰 Cost Optimization Recommendations

Use:

✅ Microsoft 365 Developer Program

✅ Microsoft Graph Explorer

✅ Free JWT Decoders

✅ Evaluation Applications

✅ Microsoft Learning Sandboxes

Avoid:

❌ Premium Azure Resources

❌ Paid Third-Party Federation Platforms

Expected Cost:

```text
₹0
```

(Home Lab)

---

# 🚀 Lab Implementation Steps

---

# Step 1 – Review Entra Enterprise Applications

Navigate:

```text
Entra ID

↓

Enterprise Applications
```

Expected Result:

Application Inventory Visible.

---

# Step 2 – Create Test Application Registration

Navigate:

```text
App Registrations

↓

New Registration
```

Create:

```text
OAuth-Lab-App
```

Expected Result:

Application Created.

---

# Step 3 – Review Application Authentication Settings

Review:

✅ Redirect URI

✅ Authentication Platform

✅ Supported Account Types

Expected Result:

OIDC Configuration Visible.

---

# Step 4 – Review OAuth Permissions

Navigate:

```text
API Permissions
```

Review:

✅ Microsoft Graph

✅ User.Read

Expected Result:

OAuth Permissions Configured.

---

# Step 5 – Review OAuth Authorization Flow

Review:

```text
Authorization Code Flow
```

Expected Result:

Flow Understood.

---

# Step 6 – Generate Access Token

Use:

```text
Microsoft Graph Explorer
```

Expected Result:

OAuth Token Generated.

---

# Step 7 – Decode JWT Token

Copy Token To:

```text
jwt.ms
```

Review:

✅ Header

✅ Payload

✅ Signature

Expected Result:

Token Structure Understood.

---

# Step 8 – Review Claims

Observe:

✅ Name

✅ UPN

✅ Roles

✅ Object ID

✅ Tenant ID

Expected Result:

Claims Visible.

---

# Step 9 – Review Enterprise Applications

Navigate:

```text
Enterprise Applications
```

Review:

✅ SAML Apps

✅ OIDC Apps

✅ OAuth Applications

Expected Result:

Protocol Visibility Achieved.

---

# Step 10 – Configure SAML Application

Create:

```text
SAML Test Application
```

Review:

✅ Identifier

✅ Reply URL

✅ Claims

Expected Result:

SAML Configuration Visible.

---

# Step 11 – Review Single Sign-On Methods

Review:

✅ OIDC

✅ SAML

✅ Password-Based SSO

Expected Result:

Authentication Models Compared.

---

# Step 12 – Analyze Sign-In Logs

Navigate:

```text
Monitoring

↓

Sign-In Logs
```

Expected Result:

Authentication Events Visible.

---

# Step 13 – Review Conditional Access Impact

Review:

✅ MFA

✅ Authentication Strength

✅ Session Controls

Expected Result:

Modern Authentication Security Understood.

---

# Step 14 – Build Authentication Decision Matrix

Document:

✅ OAuth Use Cases

✅ OIDC Use Cases

✅ SAML Use Cases

✅ Federation Use Cases

Expected Result:

Architecture Guidance Created.

---

# 🤖 Automation Section

## Connect To Microsoft Graph

```powershell
Connect-MgGraph
```

---

## View App Registrations

```powershell
Get-MgApplication
```

---

## List Enterprise Applications

```powershell
Get-MgServicePrincipal
```

---

## View OAuth Permissions

```powershell
Get-MgApplication |
Select DisplayName,AppId
```

---

## View Service Principals

```powershell
Get-MgServicePrincipal |
Select DisplayName,AppId
```

---

## View Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## Retrieve User Details

```powershell
Get-MgUser `
-UserId john.admin@contoso.com
```

---

## View Authentication Methods

```powershell
Get-MgUserAuthenticationMethod `
-UserId john.admin@contoso.com
```

---

## Review Sign-In Logs

```powershell
Get-MgAuditLogSignIn `
-Top 20
```

---

## Export Enterprise Applications

```powershell
Get-MgServicePrincipal |
Export-Csv EnterpriseApps.csv
```

---

# 🎨 OAuth Authorization Code Flow

```mermaid
sequenceDiagram

participant User
participant Application
participant EntraID
participant API

User->>Application: Access Application

Application->>EntraID: Authorization Request

EntraID-->>User: Authentication

EntraID-->>Application: Authorization Code

Application->>EntraID: Token Request

EntraID-->>Application: Access Token

Application->>API: Access Resource

API-->>Application: Response
```

---

# 🎨 OpenID Connect Flow

```mermaid
sequenceDiagram

participant User
participant App
participant EntraID

User->>App: Sign-In

App->>EntraID: Authentication Request

EntraID-->>App: ID Token

App-->>User: Access Granted
```

---

# 🎨 SAML Authentication Flow

```mermaid
sequenceDiagram

participant User
participant Application
participant EntraID

User->>Application: Access Request

Application->>EntraID: Authentication Request

EntraID-->>Application: SAML Assertion

Application-->>User: Access Granted
```

---

# 🎨 JWT Token Structure

```mermaid
flowchart LR

A["Header"]

--> B["Payload"]

--> C["Signature"]
```

---

# 🧪 Hands-On Exercise

## Objective

Understand modern authentication end-to-end.

---

### Complete

✅ App Registration

✅ OAuth Permissions

✅ Token Generation

✅ JWT Analysis

✅ Claims Review

✅ OIDC Review

✅ SAML Review

✅ Authentication Architecture Mapping

Expected Result:

Enterprise Authentication Architecture Understood.

---

# ✅ Validation

---

## Validation 1

App Registration Created

Expected:

```text
PASS
```

---

## Validation 2

OAuth Permissions Reviewed

Expected:

```text
PASS
```

---

## Validation 3

JWT Token Generated

Expected:

```text
PASS
```

---

## Validation 4

Claims Analyzed

Expected:

```text
PASS
```

---

## Validation 5

Authentication Architecture Documented

Expected:

```text
PASS
```

---

# 📸 Screenshot Evidence

```text
Lab08-01-AppRegistration.png

Lab08-02-AppAuthentication.png

Lab08-03-APIPermissions.png

Lab08-04-OAuthFlow.png

Lab08-05-AccessToken.png

Lab08-06-JWTDecoder.png

Lab08-07-ClaimsReview.png

Lab08-08-SAMLConfiguration.png

Lab08-09-EnterpriseApplications.png

Lab08-10-SignInLogs.png

Lab08-11-AuthenticationDecisionMatrix.png

Lab08-12-FinalValidation.png
```

Store Under:

```text
SC300-Labs

└── Lab-08-Modern-Authentication-Deep-Dive

    └── Screenshots
```

---

# 🛠 Troubleshooting

---

## Issue

Token Generation Fails

Cause:

Missing Permissions

Resolution:

Verify API Permissions And Consent.

---

## Issue

Claims Missing

Cause:

Optional Claims Not Configured

Resolution:

Review Token Configuration.

---

## Issue

Application Authentication Failure

Cause:

Redirect URI Misconfiguration

Resolution:

Verify Redirect URI Settings.

---

## Issue

SAML Assertion Failure

Cause:

Incorrect Reply URL

Resolution:

Review SAML Configuration.

---

## Issue

Graph Commands Fail

Cause:

Insufficient Permissions

Resolution:

Reconnect With Required Scopes.

```powershell
Connect-MgGraph `
-Scopes AuditLog.Read.All
```

---

# 🏆 Lessons Learned

✅ OAuth provides authorization

✅ OpenID Connect provides authentication

✅ SAML provides federation

✅ JWT tokens carry claims

✅ Claims drive authorization decisions

✅ Enterprise applications rely on modern authentication

✅ Conditional Access strengthens authentication

✅ Modern Authentication is a foundational SC-300 skill

---

# 📚 Further Learning Resources

## Microsoft Learn

### OAuth 2.0

https://learn.microsoft.com/entra/identity-platform/v2-oauth2-auth-code-flow

### OpenID Connect

https://learn.microsoft.com/entra/identity-platform/v2-protocols-oidc

### Microsoft Identity Platform

https://learn.microsoft.com/entra/identity-platform/

### JWT Tokens

https://learn.microsoft.com/entra/identity-platform/id-token-claims-reference

### SAML Authentication

https://learn.microsoft.com/entra/identity/enterprise-apps/what-is-single-sign-on

### Claims-Based Authentication

https://learn.microsoft.com/entra/identity-platform/access-token-claims-reference

### Microsoft Graph

https://learn.microsoft.com/graph/

---

# ✅ Lab Completion Checklist

- [ ] Enterprise Applications Reviewed
- [ ] App Registration Created
- [ ] OAuth Permissions Configured
- [ ] Access Token Generated
- [ ] JWT Token Decoded
- [ ] Claims Reviewed
- [ ] OpenID Connect Studied
- [ ] SAML Authentication Reviewed
- [ ] Sign-In Logs Analyzed
- [ ] Automation Commands Executed
- [ ] Validation Completed
- [ ] Screenshots Captured
- [ ] Documentation Updated

---

# 🚀 Next Lab

## Lab 09 – Multi-Factor Authentication (MFA) & Authentication Methods

Topics:

✅ MFA Registration

✅ Authentication Methods Policies

✅ Microsoft Authenticator

✅ FIDO2 Security Keys

✅ Passkeys

✅ Authentication Strengths

✅ MFA Enforcement

✅ Secure Identity Verification
