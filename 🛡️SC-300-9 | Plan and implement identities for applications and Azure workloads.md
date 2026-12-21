# 🛡️ SC-300 | Plan and Implement Workload Identities for Applications and Azure

> **Microsoft Security Architect • Identity & Access Administrator • Security Evangelist**  
> **Advanced hands-on lab manual | Fictional multinational enterprise | Zero Trust | Secretless authentication**

![SC-300](https://img.shields.io/badge/Exam-SC--300-0078D4) ![SC-100](https://img.shields.io/badge/Architect-SC--100-512BD4) ![Portfolio](https://img.shields.io/badge/Portfolio-Security%20Evangelist-00875A) ![Lab](https://img.shields.io/badge/Evidence-Pending-orange)

| Document Control | Description |
|---|---|
| Main Topic | **Plan and implement workload identities (20–25%)** |
| Technical module | **Plan and implement identities for applications and Azure workloads** |
| Examination | **SC-300: Microsoft Identity and Access Administrator** |
| Exam reference | Skills measured **October 28, 2026** |
| Engineering level | **Security Architect + Evangelist** with administrator-level execution |
| Fictional customer | **Northstar Meridian Health & Financial Services (NMHFS)** |
| Labs | **Four detailed lab manuals**, one for each requested action |
| Technology | Microsoft Entra ID, Azure Managed Identities, Azure RBAC, Azure VM, Azure Storage, Key Vault, AD DS/gMSA |
| Artifact | `README.md`, GitHub-ready Markdown with Mermaid and evidence placeholders |
| Execution status | Designed but **not executed**; use real test subscription and record observed evidence |

> **Exam accuracy:** This guide follows the four objectives under the October 28, 2026 SC-300 skills heading **Plan and implement workload identities (20–25%)**. The document is an architect-depth portfolio exercise, not a claim that SC-100 material is itself part of the SC-300 exam. [R01]

---

## 📑 Table of Contents

1. [Mission, Objectives, and Outcomes](#1--mission-objectives-and-outcomes)
2. [Fictional Enterprise Scenario](#2--fictional-enterprise-scenario)
3. [Reference Architecture and Security Decisions](#3--reference-architecture-and-security-decisions)
4. [Prerequisites and Common Environment](#4--prerequisites-and-common-environment)
5. [Lab 01: Select Appropriate Identity Types](#lab-01--select-appropriate-identities-for-applications-and-azure-workloads)
6. [Lab 02: Create Managed Identities](#lab-02--create-managed-identities)
7. [Lab 03: Assign a Managed Identity to an Azure Resource](#lab-03--assign-a-managed-identity-to-an-azure-resource)
8. [Lab 04: Access Another Azure Resource by Managed Identity](#lab-04--use-a-managed-identity-to-access-other-azure-resources)
9. [Enterprise Incident Capstone](#5--advanced-enterprise-identity-security-capstone)
10. [Evidence Register and Tests](#6--evidence-register-and-validation-matrix)
11. [Architect and Evangelist Interview Bank](#7--architect-and-security-evangelist-interview-bank)
12. [Cleanup and Rollback](#8--cleanup-change-control-and-rollback)
13. [Repository Structure](#9--suggested-github-repository-structure)
14. [Official References](#10--official-microsoft-references)

---

## 1. 🎯 Mission, Objectives and Outcomes

**Mission:** Remove avoidable code-embedded credentials and interactive service-user accounts from NMHFS workloads, select the right identity by hosting and lifecycle, apply target-resource authorization correctly, and prove a **secretless Azure-to-Azure journey** using Microsoft Entra and Azure role-based access control (RBAC). [R02][R03][R04]

| SC-300 Action | Lab | Core architectural deliverable | Practical proof |
|---|---|---|---|
| Select managed identities, service principals, user accounts and managed service accounts | **01** | Identity decision record keyed to workload host, credential custody and lifecycle | Service principal inspection, user-account comparison, optional gMSA discovery |
| Create managed identities | **02** | System-assigned vs user-assigned lifecycle model | Create user-assigned identity; inspect identity in Entra and Azure |
| Assign a managed identity to an Azure resource | **03** | Attach identity to a workload host with approved scope | Assign user-assigned and system-assigned identity to isolated Azure VM |
| Use assigned managed identity to access other Azure resources | **04** | Azure RBAC data-plane authorization without stored credentials | VM identity lists a specified Blob container and reads a lab Key Vault secret |

### Overall acceptance criteria

- [ ] All four labs completed, including positive and negative security tests.
- [ ] The choice between user, app, gMSA, system-assigned and user-assigned identity is justified.
- [ ] No hard-coded application password, client secret, storage key or interactive user credentials in scripts.
- [ ] Azure resource identity attached to exact intended VM, with principal ID and client ID recorded securely.
- [ ] Target resource has **data-plane permission** only at the necessary scope and the correct principal.
- [ ] A managed-identity token path is exercised **on Azure VM**, not by pretending local laptop has a VM identity.
- [ ] Service authorization success **and** expected denial tested.
- [ ] Cross-resource permissions and cleanup validated and reflected in case notes.

**Safety:** Use a dedicated Azure subscription or approved isolated resource group, synthetic data, least-privileged roles, cost limits and documented rollback. Do **not** store returned access tokens or Key Vault secret values in screenshots, terminal logs or public repositories.

---

## 2. 🏢 Fictional Enterprise Scenario

### 2.1 Northstar Meridian Health & Financial Services (NMHFS)

NMHFS is a **wholly fictional** healthcare and financial-services group with identity architecture in **Bengaluru**, application engineering in **London**, and managed clinical analytics in **Paris**.

| Fictional employee | Role | Business workflow | Current concern |
|---|---|---|---|
| **Asha Raman** | CISO, Bengaluru | Risk acceptance and governance | Embedded credentials and broad access |
| **Marc Dubois** | Principal IAM Architect, Paris | Identity design and RBAC boundary | Wrong choice of identity type for each runtime |
| **Oliver Price** | Azure Platform Lead, London | VM, storage, application deployment | Credentials live beyond workload retirement |
| **Nisha Kapoor** | SOC Manager, Bengaluru | App sign-ins, risk analysis, alert correlation | No clear workload owner or audit trail |
| **Sophie Laurent** | Clinical Business Owner, Paris | Clinical research dataset retrieval | Confidential data access needs strict boundary |
| **Arun Mehta** | Financial Operations Owner, Bengaluru | Batch finance report processing | Shared service-user passwords |
| **Maya Iyer** | AD DS/IAM Operations Lead | Windows Server scheduled services | Password rotation for multi-host Windows services |

### 2.2 Fictional technology inventory

| Object | Example name | Purpose |
|---|---|---|
| Tenant | `nmhfs-lab.onmicrosoft.com` | **Placeholder**; replace with dedicated real lab tenant |
| Resource group | `rg-nmhfs-sc300-workload` | Isolation and cleanup boundary |
| Region | `centralindia` | Example Azure region; verify region, quota and service availability |
| Azure VM | `vm-nmhfs-ingest01` | Linux workload simulation with Azure identity endpoint |
| User-managed identity | `uami-nmhfs-ingest-reader` | Reusable identity for preauthorized ingestion workloads |
| System-managed identity | **VM system-assigned identity** | Unique identity tied to VM lifecycle |
| Storage account | `st<unique-nmhfs-lab-suffix>` | Globally unique, synthetic research data |
| Blob container | `sample-data` | Contains harmless `manifest.txt` |
| Key Vault | `kv-<unique-suffix>` | Data-plane secret access test with a harmless value |
| Key Vault secret | `ResearchDemoSetting` | Nonproduction demonstration string; never a credential |
| Service principal | `NMHFS-Partner-Integration-Lab` | App registration for non-Azure-hosted candidate |
| AD DS gMSA | `gmsaBatchSvc$` | Optional domain-joined Windows batch host case |
| Business user | Sophie-equivalent Entra user | Human delegated access, not headless identity |

**Scenario:** A legacy Python export script currently carries a storage-account key in configuration. Another integration is run daily with a privileged human account; a Windows scheduler uses a static domain user password. The proposed design replaces supported Azure credential use with managed identities, evaluates a service principal for the non-Azure connector and a **group managed service account (gMSA)** for an on-premises Windows domain service, retaining human identity only for interactive business activity. [R02][R06][R13]

### 2.3 Root-cause and target-control map

| Problem | Consequence | Azure/Microsoft design response |
|---|---|---|
| Password/key in code/config | Leakage and operational rotation effort | Managed identity token acquisition for Azure resources |
| Human account used by nightly job | MFA prompts, poor attribution and misuse | Remove user-service coupling; choose managed identity or service principal |
| Identity tied to disposable VM | Frequent object churn and role propagation | User-assigned MI if lifecycle independence needed |
| Too much target permission | Data exfiltration if runtime compromised | Scoped Blob Data Reader, Key Vault Secrets User |
| Incorrect assumption “token = authorization” | 403 despite successful token retrieval | Separate authentication from service data-plane RBAC |
| Domain Windows service static password | Service outage during manual rotation | gMSA where compatible and domain requirements satisfied |

---

## 3. 🏗️ Reference Architecture and Security Decisions

### 3.1 Workload identity architecture

```mermaid
flowchart TB
  B[Human user: Sophie] --> INT[Interactive Entra sign-in]
  EXT[Non-Azure integration] --> SP[Entra service principal]
  AD[Windows AD DS scheduled service] --> GMSA[gMSA managed by AD DS]
  VM[Azure ingestion VM] --> SA[System-assigned managed identity]
  VM --> UA[User-assigned managed identity]
  UA --> ID[Microsoft Entra workload token]
  SA --> ID
  ID --> RBAC[Target resource Azure RBAC]
  RBAC --> STO[Blob container: sample-data]
  RBAC --> KV[Key Vault: demo setting]
  SP --> EXTRES[Approved tenant API / service]
  GMSA --> ADRES[AD DS-aware service endpoint]
  INT --> APP[Business app delegated user access]
  ID -.-> LOG[Azure activity and service diagnostic logs]
  RBAC -.-> LOG
  LOG -.-> SOC[Optional Microsoft Sentinel / Defender]
```

### 3.2 Authentication and authorization flow

```mermaid
sequenceDiagram
  participant Code as Azure VM workload
  participant Host as Azure managed identity endpoint
  participant Entra as Microsoft Entra token service
  participant Data as Azure Blob or Key Vault
  participant RBAC as Azure authorization
  Code->>Host: Request token for target resource
  Host->>Entra: Obtain Azure-managed token
  Entra-->>Host: Scoped access token
  Host-->>Code: Access token (not printed)
  Code->>Data: Request using bearer token
  Data->>RBAC: Evaluate principal, scope and data actions
  RBAC-->>Data: Allow or deny
  Data-->>Code: Synthetic data or 403
```

### 3.3 Design decision matrix

| Candidate identity | Use when | Lifecycle / credential management | Avoid when |
|---|---|---|---|
| **System-assigned MI** | One Azure resource needs individually isolated permissions | One-to-one resource lifecycle; Azure manages credential | Permission needs to outlive/reuse across redeployments |
| **User-assigned MI** | Several supported Azure runtime resources share an intentionally common permission boundary | Standalone Azure resource with independent lifecycle | Sharing would collapse sensitive access separation |
| **Service principal** | App/integration cannot use supported MI, especially non-Azure or multitenant apps | App object plus local SP; prefer certificate/federated credential over long-lived secret | Azure runtime already supports managed identity for target |
| **Human user** | Interactive, attributable human actions and consent | Human MFA, CA and lifecycle | Unattended daemon, automation, headless job |
| **sMSA / gMSA** | Compatible domain-joined Windows service, especially gMSA for multi-server host | AD DS managed passwords, Kerberos/SPN support | General Azure-hosted service needing Entra resource token |

Microsoft recommends managed identities for Azure-hosted supported workloads; where MI cannot be used, use a service principal instead of a human service account. Managed identities are not generic external application credentials. [R02][R03][R06][R13]

### 3.4 Architect-level service boundaries

- **Control plane:** Creating Azure VM, Key Vault, storage, identity objects and Azure role assignments uses Azure Resource Manager and administrative RBAC.
- **Data plane:** Reading Key Vault secret value or Azure Blob data requires a separate target-service data-plane permission, such as **Key Vault Secrets User** or **Storage Blob Data Reader**. IAM management (Contributor, Key Vault Contributor) does not automatically confer secret-value access. [R10][R15]
- **Application versus service principal:** The **Application (client) ID** identifies an app; its service-principal **Object ID** is distinct and tenant-specific. Managed identities also have principal/object IDs and sometimes a client ID when user-assigned. [R05][R07]
- **System MI versus user MI:** A system MI vanishes when the parent resource is deleted; a user MI can survive, retain RBAC assignments and be reattached, which demands ownership and access review. [R02][R04]
- **Permissions:** Minimize each identity's scope and avoid assignment at subscription or broad resource-group level for secret/blob read operations.

---

## 4. ⚙️ Prerequisites and Common Environment

### 4.1 License, infrastructure and cost gates

1. Use an authorized **Azure subscription** connected to a Microsoft Entra tenant, with permission to create select Azure resources.
2. For a user-assigned identity, ensure **Managed Identity Contributor** or an equivalently scoped role; identity assignment needs permission to attach that identity. For role assignment, use **Role Based Access Control Administrator**, **User Access Administrator** or an approved equivalent on the target. [R03][R08]
3. A Linux Azure VM runs the secretless data-plane tests. Its identity APIs depend on actual Azure hosting; do not try to emulate this from a laptop.
4. Prepare a small eligible VM SKU and a disposable resource group. Azure compute, disk, storage, vault, network and diagnostic services can incur charges. Configure budget monitoring; do not assume trial credits are available.
5. Storage uses an **RBAC-capable Blob container**; Key Vault uses **Azure RBAC** authorization mode rather than legacy access policies. [R10][R15]
6. Optional gMSA execution requires a separate, isolated domain with domain-joined Windows Server and functional AD DS. Without this dedicated test AD, use the decision record and clearly label hands-on gMSA branch **BLOCKED / optional** rather than pretending a cloud-only tenant provides gMSAs.

### 4.2 Prepare isolated resource group using portal

1. Open `https://portal.azure.com` and verify the active tenant and subscription.
2. Search **Resource groups** > **Create**.
3. Choose the approved lab subscription.
4. Name the resource group `rg-nmhfs-sc300-workload`; choose an available region (example Central India).
5. Select **Review + create > Create**.
6. Open the created resource group and start an empty inventory record.
7. Search **Cost Management + Billing**, set an appropriate spending alert/budget at approved scope; record expected and actual cost visibility.
8. Create `Evidence/` directories on your own workstation for sanitized screenshots, *not* secret values.
9. Record baseline existing role assignments and remove the risk of inadvertently operating on production objects.

### 4.3 Known-safe Azure CLI preparation

Commands in this file run in **Azure Cloud Shell** or on a configured Azure CLI workstation, unless explicitly labeled **run INSIDE VM**. Replace bracketed inputs with actual lab resource names and never paste production secrets into terminal history.

```bash
# Run from Azure Cloud Shell. Read-only context validation.
az account show --query '{subscription:id,tenant:tenantId,name:name}' -o json
az group show --name rg-nmhfs-sc300-workload --output table
```

**Warning:** Running `az login --identity` locally on your personal laptop is not an equivalent test; it must run in the identity-enabled Azure resource context. [R02][R12]

### 4.4 Evidence conventions

```text
Evidence/
  Lab-01-Identity-Selection/
  Lab-02-Identity-Creation/
  Lab-03-Identity-Attachment/
  Lab-04-Cross-Resource-Access/
  Capstone/
```

- Every lab has **setup**, **configuration**, **positive test**, **negative test**, **RBAC analysis**, **troubleshooting**, **rollback** and **evidence**.
- Treat all names, incidents, roles, log values and screenshots as fictional/planned unless the lab is actually executed.

---

# 🔬 ADVANCED HANDS-ON LAB MANUALS

## Lab 01 — Select Appropriate Identities for Applications and Azure Workloads

**Mapped action:** Select appropriate identities, including managed identities, service principals, user accounts and managed service accounts.

**Scenario:** Oliver's Azure ingestion process uses a storage key, Arun's nightly finance automation uses a real person's login, and Maya maintains a Windows batch processor with a service password. Marc must classify the workload, choose identity candidates and prove where each principal lives. [R02][R06][R13]

### Phase A — Inventory workloads and trust boundaries

1. From the change ticket, list all fictional services: Azure ingestion VM, partner-hosted connector, analyst's interactive research app and Windows domain batch job.
2. Record **hosting environment**: Azure VM, external host, interactive browser or on-premises AD DS Windows Server.
3. Record whether the target supports **Microsoft Entra authentication**. If the target only supports passwords, a managed identity cannot magically grant it token support.
4. Record **identity lifecycle**: unique to source VM, shared by several VMs, independent of application instances, or tied to a human.
5. Record principal owner, approval authority, expected data-plane actions, runtime isolation and rotation/recovery requirements.
6. Create `E01-Identity-Decision-Record.md` and capture selections from the matrix in §3.3.
7. Obtain review by IAM architect, application owner and SOC before any identity creation.

### Phase B — Inspect user and application identities in Entra

1. Open `https://entra.microsoft.com` as an authorized reader/administrator.
2. Navigate to **Entra ID > Users > All users** and select the approved **test human user**.
3. Review sign-in capability, manager, group memberships and present Entra roles (do not use the person for background jobs).
4. Open **Entra ID > App registrations > New registration** with acceptable app-admin permissions.
5. Name `NMHFS-Partner-Integration-Lab`; select **Accounts in this organizational directory only**.
6. Select **Register** and record the **Application (client) ID** and the **App registration Object ID** in a private worksheet.
7. Navigate to **Entra ID > Enterprise applications > All applications**, find the corresponding test application.
8. Record the enterprise application's **service-principal Object ID** and compare it to the app registration object's ID. They represent different directory objects. [R05]
9. In **Certificates & secrets**, note allowed types but **do not generate any client secret** just to demonstrate an alternative.
10. Explain in the decision record that a certificate or workload federation can replace static client secrets **when a service principal is actually needed**, with its own implementation review. [R06]

### Phase C — Optional gMSA verification on separate AD DS lab

> **Only execute** with a dedicated, already working Active Directory test domain, authorized Domain Admin and domain-joined Windows Server. This optional branch demonstrates identity selection for Windows, not Entra managed identity creation.

1. Log into the **lab domain controller** with approved administrative credentials.
2. Open **Windows PowerShell (Admin)** with RSAT Active Directory module installed.
3. Run the following **read-only** discovery on the test forest:

```powershell
Import-Module ActiveDirectory
Get-ADDomain | Select-Object DNSRoot, DomainMode
Get-ADServiceAccount -Filter * | Select-Object Name, ObjectClass
Get-KdsRootKey | Select-Object KeyId, EffectiveTime
```

4. Check if the domain already has a **KDS root key**. If none exists, do not create one in a nonisolated enterprise forest; follow the official procedure within the dedicated lab and account for AD replication readiness. [R14]
5. Identify which **test-domain hosts** are permitted to retrieve the gMSA managed password. Build an approved host security group and record its computer-account members.
6. With readiness confirmed, the domain administrator can create a gMSA using the supported Windows Server AD DS guide and only approved host group membership. This is a separate on-premises change, not an Azure MI dependency.
7. On an authorized **domain-joined batch host**, validate gMSA availability using `Test-ADServiceAccount -Identity gmsaBatchSvc` **only after the account has actually been installed/configured**.
8. Record what was verifiable and state explicitly **NOT EXECUTED** if no separate AD DS lab exists.

### Phase D — Produce board-reviewed decision outcomes

| Workload | Identity chosen | Reason |
|---|---|---|
| Azure VM unique ingestion module | System-assigned MI | Per-VM isolation, lifecycle coupled |
| Multiple future Azure ingestion workers | User-assigned MI | Preauthorize and attach to supported Azure resources |
| Non-Azure hosted partner connector | Service principal using cert/federation when feasible | MI not applicable to ordinary external host |
| Clinical business portal end-user | Human Entra user | Interactive sign-in and individual accountability |
| Windows AD DS multi-host service | gMSA | AD-managed service identity and rotated password |

### Validation and negative checks

- ✅ IDs for app registration and local service principal are **different** and documented.
- ✅ A system MI choice does not accidentally grant access to every future VM.
- ✅ A human account is not selected for unattended automation.
- ❌ No returned client secret stored in GitHub.
- ❌ No gMSA capability claimed in a cloud-only tenant.

**Troubleshooting:** If app registration is blocked, check administrative role/user setting and enterprise policy; do not elevate all participants to Global Administrator. If service principal cannot be found, verify tenant and application ID.  
**Rollback:** Delete **only** the lab-only partner app registration and related test service principal after confirming it has no permissions or dependencies. Preserve signed decision record.  
**Evidence:** `E01-decision-matrix.md`, `E01-app-vs-sp-redacted.png`, `E01-service-account-review.md`, optional `E01-gmsa-readonly.txt`.  
**Architect message:** Identity selection is a runtime-and-lifecycle architecture decision, not a naming preference.  
**Evangelist message:** “Humans need human accounts; applications need purpose-built identities.”

---

## Lab 02 — Create Managed Identities

**Mapped action:** Create managed identities.  
**Scenario:** NMHFS wants to pre-approve narrowly scoped storage readers independently of short-lived compute instances while retaining system-assigned isolation for individual VMs. [R02][R03][R04]

### Phase A — Create a user-assigned managed identity from Azure portal

1. Sign in to `https://portal.azure.com` in the correct lab subscription.
2. In portal search, type **Managed Identities** and open the service.
3. Select **Create**.
4. Choose the subscription and `rg-nmhfs-sc300-workload` resource group.
5. Choose the approved region, example **Central India**.
6. Enter name `uami-nmhfs-ingest-reader`.
7. Review all fields and select **Review + create**.
8. After validation, select **Create** and then **Go to resource**.
9. Inspect **Overview** for **Resource ID**, **Client ID**, and **Object (principal) ID**. Save IDs to restricted evidence; do not confuse client ID with principal ID. [R03]
10. From **Azure role assignments**, verify **no broad data-plane permissions** were silently granted; creation alone doesn't authorize Blob or Key Vault reads.
11. Navigate to **Entra ID > Enterprise applications** and, where surfaced, find the corresponding managed-identity service principal and its object ID.
12. Record owner, expiration/review plan, intended resources and cost center in `E02-uami-inventory.md`.

### Phase B — Validate via Azure CLI (read-only after portal creation)

From Cloud Shell, with correct tenant and subscription context:

```bash
RG='rg-nmhfs-sc300-workload'
UAMI='uami-nmhfs-ingest-reader'
az identity show --resource-group "$RG" --name "$UAMI" \
  --query '{name:name,clientId:clientId,principalId:principalId,id:id}' -o json
```

1. Compare returned **principalId** and **clientId** with Azure portal values.
2. Verify the Azure identity resource exists in the intended resource group.
3. Do not copy identity or access tokens to public evidence.
4. Record `E02-uami-cli-redacted.txt` with identifiers masked **after** verifying equality.

### Phase C — Design approval: system-assigned identity creation boundary

1. Note that unlike user-assigned MI, a **system-assigned MI has no independent Create resource wizard**.
2. A system-assigned MI is created when you **enable Identity > System assigned** on a supporting Azure resource.
3. Schedule actual creation as part of **Lab 03**, after the app/VM exists; this proves lifecycle behavior.
4. Record the two distinct principal lifecycles in a workbook.
5. Do not attempt to pre-authorize the nonexistent system-assigned principal on a future VM using guessed object IDs.

### Phase D — Duplicate and orphan identity controls

1. Search Managed Identities for near-duplicate names and region/resource-group mismatches.
2. Confirm the new identity has no more than intended Azure role assignments.
3. Define a policy: user-assigned identities require a named workload owner and review on VM replacement/deletion.
4. Record that deletion of the UAMI is a separate action; deleting its host VM later **will not** delete the UAMI. [R02]
5. Plan the safe cleanup sequence: detach from resources → delete unnecessary role assignments → delete the UAMI only after owner approval.

### Verification / troubleshooting / rollback

| Test | Expected |
|---|---|
| UAMI exists in correct RG | Azure object shows Client ID and Principal ID |
| Entra service principal associated | Treat as machine identity, not an interactive test user |
| No target RBAC yet | Identity cannot automatically read secrets or Blob data |
| System MI before VM resource | Not independently creatable |
| Remove lab UAMI after detach | Independent resource deleted, without touching production |

- **Creation fails:** Check role `Microsoft.ManagedIdentity/userAssignedIdentities/write`, provider registration, naming and allowed region. [R03]
- **Principal cannot immediately be found:** Validate tenant/subscription and identity resource status; use actual returned IDs, not display name alone.
- **Rollback:** Only after Labs 03/04 cleanup, delete lab UAMI from **Managed Identities > Delete**, confirming no attached runtime and no RBAC dependencies.

**Evidence:** `E02-uami-create.png`, `E02-uami-overview.png`, `E02-uami-cli-redacted.txt`, `E02-lifecycle-record.md`.  
**Architect message:** A precreated identity permits identity governance before compute arrives; it still needs separate target permissions.  
**Evangelist message:** “A machine identity is not a password you invent. It is a principal you govern.”

---

## Lab 03 — Assign a Managed Identity to an Azure Resource

**Mapped action:** Assign a managed identity to an Azure resource.  
**Scenario:** Oliver deploys a temporary ingestion VM used by multiple approved research jobs. The team requires both demonstration of VM-specific credential isolation and a reusable UAMI attached to the host. [R07][R08]

### Phase A — Deploy tightly scoped Azure Linux VM

1. Navigate **Azure portal > Virtual machines > Create > Azure virtual machine**.
2. Select the lab subscription and resource group `rg-nmhfs-sc300-workload`.
3. Enter **Virtual machine name** `vm-nmhfs-ingest01`.
4. Choose the approved **Region** matching supported VM availability.
5. Select a supported **Ubuntu LTS** image and an affordable valid VM size/architecture; check quotas and pricing in the portal before creating.
6. Configure **Authentication type** to **SSH public key** and create/download the private key to a secured local location only. Never add an SSH private key to GitHub.
7. Select a test-only **Virtual network/subnet**; for external management, prefer Azure **Run command** or an approved secure administration mechanism over opening internet SSH.
8. Ensure **Public inbound ports = None** unless your isolated lab requires an explicitly approved administration path.
9. Review **Disks**, **Networking**, **Management** and diagnostics. Disable unnecessary add-ons that would incur costs.
10. Select **Review + create**, validate checks, then **Create**.
11. Verify VM deployment succeeds and the VM has a working **Azure VM Agent**, needed for Run command.
12. Record NIC, resource group, power status and VM object ID in private notes.

### Phase B — Enable system-assigned identity on VM

1. Open `vm-nmhfs-ingest01` in Azure portal.
2. Under **Security / Settings**, open **Identity** (navigation label can differ by portal view).
3. Select **System assigned** tab.
4. Change **Status = On**, then select **Save**.
5. Confirm creation when prompted.
6. Record the **Object (principal) ID** displayed once provisioning succeeds.
7. Verify the **system-assigned MI** appears under this VM and is bound to this particular host.
8. Document that a system-assigned identity will be removed if the VM is deleted; its target RBAC assignments must be managed accordingly. [R02][R07]

### Phase C — Attach the user-assigned identity to VM

1. In the same VM's **Identity** blade, choose **User assigned** tab.
2. Select **Add**.
3. Locate `uami-nmhfs-ingest-reader` in correct subscription/resource group.
4. Choose the identity and select **Add**.
5. Verify the identity appears in the attached list.
6. Record **UAMI Client ID** (used to select it explicitly) and **UAMI Principal ID** (used for RBAC).
7. Confirm both system and user-assigned identities now appear and have distinct principal IDs.
8. In **Entra ID > Enterprise applications**, inspect the identities only as permitted; do not change their managed credentials.
9. Record the assignment scope and owner approval.

### Phase D — Inspect VM identity configuration using CLI

From **Azure Cloud Shell** as an authorized ARM reader:

```bash
RG='rg-nmhfs-sc300-workload'
VM='vm-nmhfs-ingest01'
az vm identity show -g "$RG" -n "$VM" -o json
```

1. Compare `principalId` for system-assigned identity against portal.
2. Check `userAssignedIdentities` includes the exact Azure **resource ID** from Lab 02.
3. Compare the user-assigned Client ID found in Lab 02. Do not use the system-assigned principal ID to identify the user-assigned identity.
4. Save sanitized CLI output as evidence.

### Phase E — Negative authorization and lifecycle controls

1. Before granting target roles in Lab 04, record the **expected denial** when trying to access a secured Blob/Key Vault target. The identity assignment by itself does not authorize remote resources.
2. Document `Assigned identity ≠ Authorized target data-plane access` in the security test sheet.
3. Do not test lifecycle deletion by destroying a VM that runs anything meaningful; use a *separate expendable duplicate* if studying delete behavior.
4. Show that UAMI remains a separate resource even if an Azure VM is eventually removed.
5. Confirm administrators attaching identities are appropriately scoped by **Managed Identity Operator** or relevant `assign/action` permissions, rather than being handed Owner by default. [R08]

### Troubleshooting and rollback

- **Identity tab unavailable or Save fails:** Confirm VM resource operation permissions, Azure region/provider support and Microsoft Entra tenant consistency.
- **UAMI cannot be selected:** Check UAMI's subscription, region/resource ID and permissions to assign it.
- **Two identities create ambiguity:** Use explicit **UAMI client ID** in `az login --identity --client-id` and validate which principal has data-plane permissions.
- **Rollback:** On VM > **Identity > User assigned**, remove the lab UAMI attachment; then if approved set **System assigned = Off**. Do not delete shared UAMI as part of detaching. Retest expected target denial.

**Evidence:** `E03-vm-baseline.png`, `E03-system-mi-on.png`, `E03-uami-attached.png`, `E03-vm-identity-cli-redacted.txt`, `E03-auth-vs-rbac.md`.  
**Architect message:** Attaching a principal grants a workload an identity, **not** unconditional resource access.  
**Evangelist message:** “Identity is the starting point. Permission is a separate, accountable decision.”

---

## Lab 04 — Use a Managed Identity to Access Other Azure Resources

**Mapped action:** Use a managed identity assigned to an Azure resource to access other Azure resources.  
**Scenario:** The ingestion VM must read `sample-data/manifest.txt` from Azure Blob Storage and retrieve a harmless configuration value from Azure Key Vault without a storage account key, client secret, service-user login or code-embedded password. [R09][R10][R11]

> **Execution model:** This lab uses **Azure CLI inside the actual managed-identity-enabled Azure Linux VM**, invoked through **Azure VM Run command** or an approved SSH connection from a trusted management host. Portal Cloud Shell is an administrator context, *not* the VM's managed identity. [R02][R12]

### Phase A — Create the target Azure Storage resource

1. Open **Azure portal > Storage accounts > Create**.
2. Select approved subscription and `rg-nmhfs-sc300-workload`.
3. Choose a **globally unique** storage account name, such as `stnmhfs<labunique>` using permitted characters.
4. Select region matching your lab capabilities and an appropriate, low-cost supported redundancy tier (record the actual price/availability).
5. Under **Security / Advanced**, select secure settings appropriate for the lab, including secure transfer/HTTPS, and avoid anonymous blob public access.
6. Under **Networking**, choose a configuration that allows the **VM to reach the storage endpoint**. If using private endpoints, implement and validate VNet/DNS first; a restrictive, unreachable target cannot demonstrate identity correctness.
7. Select **Review + create > Create**.
8. Open the storage account > **Data storage > Containers > + Container**.
9. Enter `sample-data` and select **Private** access level; create the container.
10. Create a tiny local **synthetic** UTF-8 file `manifest.txt` containing `NMHFS fictional research manifest - no personal or financial data`.
11. Inside the container, choose **Upload**, select `manifest.txt`, and complete upload using an authorized administrator identity with the necessary Blob Data role.
12. Verify blob appears in the portal. Do not enable shared-key access merely to make the managed-identity test pass.

### Phase B — Assign only Storage Blob Data Reader to UAMI

1. Open the newly created **Storage account > Containers > sample-data**.
2. Navigate to **Access control (IAM)** for the container (portal context may require selecting the container resource scope).
3. Select **Add > Add role assignment**.
4. Search and select **Storage Blob Data Reader**. Do **not** grant **Storage Account Contributor**, **Storage Blob Data Owner**, or **Storage account key** privileges.
5. In **Members**, select **Managed identity**, find `uami-nmhfs-ingest-reader`, and confirm its **Principal ID** matches Lab 02.
6. Continue to **Review + assign** and finalize the assignment.
7. Return to container **Access control (IAM) > Role assignments**; filter by identity and verify scope is **exact container** where supported.
8. Capture the assigned role/scope; allow the directory/role assignment to propagate before evaluation if a new grant isn't immediately honored.
9. Ensure the **VM's system-assigned MI** was **not** granted this Blob role. This gives a clean negative test.

### Phase C — Create Key Vault and harmless test secret

1. Search **Key vaults > Create** in the Azure portal.
2. Use the lab subscription and resource group, with a permitted **globally unique** vault name `kv-<unique-lab-suffix>`.
3. Select region and appropriate tier. Under **Access configuration**, select **Azure role-based access control (RBAC)** rather than legacy access policy. [R10]
4. On **Networking**, configure the allowed access path **from your lab VM**. If choosing private endpoint or firewall restrictions, establish DNS and reachability before continuing.
5. Select **Review + create > Create**, then **Go to resource**.
6. In **Objects > Secrets**, choose **Generate/Import**.
7. Enter **Name** `ResearchDemoSetting`; for **Value**, use a harmless test string such as `LAB-ONLY-CONFIG-V1` (not an API key, token or real password).
8. Select **Create** and verify it appears. Do not publish/reveal the secret value in your portfolio even though synthetic.
9. Record **Vault URI** (`https://<actual-vault-name>.vault.azure.net/`) in a private config sheet.
10. Go to the vault's **Access control (IAM) > Add role assignment**.
11. Choose **Key Vault Secrets User**, then **Managed identity** and select exact `uami-nmhfs-ingest-reader`.
12. Select **Review + assign**, verify the role at **vault scope** (or narrower supported secret resource scope).
13. Confirm neither the VM system identity nor human test user (except approved vault operator) has unnecessary data-plane permissions.

### Phase D — Check managed identity from inside VM

1. Navigate **Azure portal > Virtual machines > vm-nmhfs-ingest01 > Run command**.
2. Select **RunShellScript** (Linux). This is performed **within the VM** under VM agent's execution context; avoid commands that read local privileged files.
3. First run the read-only check below using actual Azure VM Run command interface:

```bash
# Inside Azure VM only: verify CLI is installed and identity-enabled execution context.
command -v az || echo 'Azure CLI not installed on VM; install via official Azure CLI guide.'
az --version | head -n 2
```

4. If CLI isn't installed, install it using the **current official Microsoft Azure CLI for Linux instruction** suited to the VM's OS; do not curl arbitrary remote shell scripts or use unverified package sources.
5. In the **same VM context**, authenticate using the UAMI's real **Client ID** from Lab 02:

```bash
# Inside Azure VM only. Substitute real UAMI Client ID.
UAMI_CLIENT_ID='<your-user-assigned-client-id>'
az login --identity --client-id "$UAMI_CLIENT_ID" --output none
az account show --query '{tenant:tenantId,subscription:id}' -o json
```

6. **Never print** `az account get-access-token` output, put tokens into shell history or store them in GitHub.
7. Record success/failure of the selected UAMI login, actual tenant, resource identity and timestamp. If it fails, inspect VM attachment, VM agent and identity endpoint availability.

### Phase E — Read Blob and Key Vault as selected managed identity

1. In VM Run command, enter actual Storage account name and vault name. **Never put a real secret value into command output saved in screenshots.**
2. List the **private** Blob container with Azure AD authentication and specified UAMI:

```bash
# Inside Azure VM, already logged in with the UAMI.
STORAGE='<your-unique-storage-account-name>'
az storage blob list \
  --account-name "$STORAGE" \
  --container-name sample-data \
  --auth-mode login \
  --query '[].name' -o tsv
```

3. Verify `manifest.txt` appears and document a screenshot with only its filename.
4. Confirm there are no `AZURE_STORAGE_KEY`, connection strings or SAS tokens in the command.
5. For **Key Vault**, use `az keyvault secret show` with a **metadata-only query**; do **not** print secret value:

```bash
# Inside Azure VM, UAMI login active.
VAULT='<your-unique-key-vault-name>'
az keyvault secret show \
  --vault-name "$VAULT" \
  --name ResearchDemoSetting \
  --query '{name:name,enabled:attributes.enabled}' -o json
```

6. Confirm `name` and `enabled` metadata are returned without revealing the secret `value` field.
7. Capture `E04-uami-blob-list-redacted.png` and `E04-uami-keyvault-metadata.png`.
8. For a true application-data demonstration, replace the CLI calls with an application using **Azure Identity SDK** (`ManagedIdentityCredential` with UAMI Client ID) and Azure Blob/Key Vault SDK, but the same RBAC checks apply. See official developer docs [R03][R11] rather than adding app secrets.

### Phase F — Negative controls that prove least privilege

1. **System MI denied:** Sign in on the *same VM* with system-assigned identity using `az login --identity --output none` (without UAMI client selector). Never mix sessions in concurrent jobs.
2. Attempt only the **read-only Blob list** from Phase E with the same resource and `--auth-mode login`.
3. Because only UAMI received Blob Data Reader, record the expected **authorization denied** result for system MI. If it succeeds, investigate inherited higher-level RBAC grants; **do not** claim a valid negative test.
4. Repeat Key Vault metadata-only read with system MI; expected **Forbidden** if it has no vault data-plane access.
5. Reauthenticate specifically as user-assigned identity `az login --identity --client-id "$UAMI_CLIENT_ID" --output none` to restore the intended principal.
6. With UAMI, attempt a **non-destructive write-authorization check** only if the test approach is safe; the Blob Data Reader role should not authorize writes. Avoid creating/editing actual content for the negative test.
7. Demonstrate that a correct token does not override Key Vault or Blob firewall restrictions. If 403 persists for UAMI, investigate network vs Azure RBAC separately.
8. Review conditional application-identity controls and supported audit logs. Do not infer success from `az login` alone.

### Phase G — Validate logging and owner governance

1. Open Azure **Storage account > Monitoring / Diagnostic settings** and **Key Vault > Monitoring / Diagnostic settings**.
2. If required and approved, send data-plane diagnostic events to a lab **Log Analytics workspace**. Configure category and retention by current portal supported options; it incurs charges and is optional.
3. If integrated with Microsoft Sentinel, connect the workspace through approved connector content; use redacted target resource events to correlate friendly name, principal and denial.
4. View **Azure Activity log** for create/role-assignment **control-plane** operations. Activity log alone does **not** prove a specific blob data-plane read.
5. Create an evidence-backed identity access review: identity owner, target permissions, resource lifecycle, and last known successful/denied test.

### Validation matrix

| Test | Expected result | What it proves |
|---|---|---|
| UAMI `az login --identity --client-id` on VM | Login works | Azure host provides workload identity |
| UAMI Blob list with `--auth-mode login` | `manifest.txt` present | Authorized storage data-plane read |
| UAMI Key Vault metadata query | Returns name/status only | Secret metadata accessible without printed value |
| System MI Blob list without role | Denied unless inherited permission exists | Identity specificity / scope separation |
| System MI Key Vault read without role | Forbidden unless inherited permission exists | Different principal, no accidental vault right |
| UAMI tries unapproved write | Not authorized for write | Reader ≠ Contributor |
| Local machine impersonates Azure VM MI | Not a valid managed identity test | Runtime binding matters |

### Troubleshooting and rollback

- **`az login --identity` fails:** Verify execution **inside actual VM**, identity attachment and Azure VM agent/endpoint. Do not switch to interactive service-user credentials.
- **`403 AuthorizationPermissionMismatch`:** Check selected principal, Storage Blob Data Reader *data* role, correct container scope and RBAC propagation.
- **`403 Forbidden` from vault:** Check **Key Vault Secrets User**, authorization model, private endpoint/firewall and desired vault/secret name.
- **`AuthorizationFailed` when assigning role:** The operator lacks `Microsoft.Authorization/roleAssignments/write`; request a scoped RBAC administrator, not blanket elevation.
- **Multiple identities:** Reauthenticate with the intended UAMI client ID for the positive test; make system identity explicit for negative test.
- **Logging missing:** Verify diagnostic setting and supported categories, correct workspace/time, retention and network constraints.
- **Rollback:** Remove only the lab role assignments on `sample-data` and vault, detach UAMI from VM as appropriate, then delete disposable resources in §8. Avoid dumping secret content during cleanup.

**Evidence:** `E04-blob-container.png`, `E04-uami-blobrole.png`, `E04-uami-vaultrole.png`, `E04-uami-login.png`, `E04-read-test-redacted.txt`, `E04-negative-test.md`, `E04-audit-note.md`.  
**Architect message:** Secretless authentication and least-privilege authorization are two separate controls, and both must be tested.  
**Evangelist message:** “The most effective leaked secret is one that never existed in your app.”

---

## 5. 🚨 Advanced Enterprise Identity Security Capstone

### Capstone: *NMHFS research ingestion credential modernization*

**Fictional incident:** A leaked legacy storage key appears in an old CI configuration reference. The fictional engineering team must implement a **replacement architecture** and demonstrate secure data access without continuing to depend on a static key. The scenario is a tabletop narrative; the leaked credential is not real.

### 5.1 Architectural response flow

```mermaid
flowchart TD
  A[Legacy embedding of storage credentials] --> B[Security incident / owner review]
  B --> C[Inventory app hosts and target data]
  C --> D{Runtime supports Azure managed identity?}
  D -->|Yes| E[Choose System or User assigned MI]
  D -->|No| F[Evaluate service principal and stronger credentials]
  E --> G[Attach identity to Azure VM]
  G --> H[Assign minimal Blob/Key Vault data roles]
  H --> I[Read-only SDK/CLI access test]
  I --> J{Authorization works?}
  J -->|Yes| K[Validate denied nonprivileged identity]
  J -->|No| L[Check RBAC + network + identity selection]
  L --> I
  K --> M[Remove legacy key dependency and review logs]
  F --> N[Certificate/federated credential design + owner approval]
  M --> O[Audit and close incident]
  N --> O
```

### 5.2 Capstone exercise runbook

1. **Discovery:** Enumerate all illustrative human accounts, app registrations, service principals, Windows services and Azure managed identities; identify risky credential ownership.
2. **Decision:** Classify each workload based on host, supported target token authentication, whether direct application permissions are required and desired lifecycle.
3. **Containment planning:** Create an incident record *without reproducing or leaking any actual storage key*; plan rotation separately with service owners.
4. **Build:** Onboard lab resource group, reusable UAMI and VM-bound system MI.
5. **Attach:** Map both identities to the VM and distinguish each client/principal ID.
6. **Least privilege:** Give container Blob Data Reader and vault Key Vault Secrets User only to designated UAMI.
7. **Positive proof:** UAMI obtains token silently, lists synthetic Blob file, reads vault metadata without showing the secret.
8. **Negative proof:** System MI without target assignment receives authorization denial.
9. **Audit:** Correlate resource creation/permission changes with resource data-plane logs where configured.
10. **Design review:** For the non-Azure app use service principal with strong credential management; for on-prem Windows service analyze gMSA prerequisites; keep user accounts for interactive actions only.
11. **Risk closure:** Propose removal of legacy secrets, owner reviews, data-access logging and periodic principal inventory.
12. **Executive briefing:** Present before/after risk, access boundary, observed lab outcomes, not-proven features, operational cost and cleanup.

### 5.3 Executive validation scorecard

| Criterion | Pass condition | Actual result |
|---|---|---|
| Appropriate identity | Runtime, lifecycle and target support justified | `PENDING` |
| Credential minimization | No client secret/connection string used in tests | `PENDING` |
| Create identity | UAMI resource exists with stable IDs | `PENDING` |
| Attach identity | UAMI and system MI visible on host | `PENDING` |
| Role scoping | Reader rights only at required data-plane scope | `PENDING` |
| Positive access | Synthetic Blob and vault metadata read | `PENDING` |
| Negative access | System MI denied with no inherited grants | `PENDING` |
| Governance | Owner, role assignment and lifecycle documented | `PENDING` |

---

## 6. 📸 Evidence Register and Validation Matrix

| Evidence ID | Deliverable | Required observation | Placeholder |
|---|---|---|---|
| `E00` | Subscription / RG / permission baseline | Correct tenant and lab-only objects | `PENDING` |
| `E01` | Identity selection decision record | Distinct human/app/MI/M SA cases | `PENDING` |
| `E02` | User-assigned identity | Creation, Client ID, Principal ID, no default data rights | `PENDING` |
| `E03` | VM identity assignment | Two principal types attached, no raw credentials | `PENDING` |
| `E04-A` | Storage data-plane access | Authorized UAMI Blob list | `PENDING` |
| `E04-B` | Key Vault data-plane access | Metadata-only query, not exposed value | `PENDING` |
| `E04-C` | Denial tests | Unprivileged system MI receives 403 | `PENDING` |
| `ECAP` | Incident capstone | Decision log, control outcomes, management review | `PENDING` |

### Standard screenshot names

```text
E01-01-IdentityDecisionMatrix.md
E01-02-AppRegistration-vs-ServicePrincipal-Redacted.png
E02-01-UserAssignedCreated.png
E02-02-ManagedIdentityObjectIds-Redacted.png
E03-01-AzureVM-SystemAssigned-On.png
E03-02-AzureVM-UserAssigned-Attached.png
E04-01-BlobContainer-Private.png
E04-02-BlobDataReader-Role.png
E04-03-KeyVaultSecretsUser-Role.png
E04-04-UAMI-ReadOnly-Output.png
E04-05-SystemMI-Denied.png
ECAP-01-ExecutiveDecision.md
```

**Never publish:** real tenant/subscription IDs, access tokens, client certificates/private keys, secrets, storage keys, raw service-principal IDs tied to live workloads, personal UPNs or unrestricted audit data.

---

## 7. 🎙️ Architect and Security Evangelist Interview Bank

### Q1. What is a workload identity?
**Model answer:** An identity representing an application, automation or service rather than a person. In Entra, this includes service principals and managed identities. [R02][R05]

### Q2. When do you choose managed identity vs service principal?
**Model answer:** Prefer MI for supported Azure-hosted workloads and Entra-aware targets. For external/non-supported hosts, use a service principal with strong credentials or federation where supported. [R06]

### Q3. What distinguishes system-assigned from user-assigned managed identities?
**Model answer:** System MI belongs to one host lifecycle; UAMI is a separate resource and can be shared or preauthorized. Sharing is a conscious trust-boundary decision, not universally desirable. [R02][R04]

### Q4. Why not use a user account for a business automation service?
**Model answer:** It ties nonhuman lifecycle to a human, complicates MFA and attribution, and makes privileges harder to govern. [R06]

### Q5. Is a gMSA an Entra managed identity?
**Model answer:** No. A gMSA is a domain service account managed through on-premises Active Directory that automates password management for compatible Windows services. [R13]

### Q6. Why does an identity have both Client ID and Principal ID?
**Model answer:** Client ID helps identify the workload/app when obtaining credentials; principal/object ID identifies the security principal used for access assignments. [R03][R05]

### Q7. Does creating a managed identity grant it Azure Storage access?
**Model answer:** No. Creation and attachment do not grant target data-plane permissions; the identity needs appropriate Azure Blob Data Reader/Contributor according to required data actions. [R02][R09]

### Q8. Why not assign Reader on the entire subscription?
**Model answer:** It increases permission scope and ordinary ARM Reader is not a substitute for Blob data-plane role. Apply the data role on the required container if supported. [R09][R10]

### Q9. Why does `az login --identity` work on Azure VM but not regular laptop?
**Model answer:** The enabled Azure resource exposes the managed identity token mechanism to the workload; a personal laptop does not automatically possess that Azure service identity. [R12]

### Q10. What if both system-assigned and user-assigned identities exist on a VM?
**Model answer:** Specify the UAMI client ID in the application or CLI when it is the intended principal, and validate identities' distinct RBAC assignments. [R03][R07]

### Q11. Why could a successfully authenticated VM still receive HTTP 403?
**Model answer:** Missing or wrong target data-plane RBAC, inherited conditions, storage/vault network restrictions, wrong identity, or permission propagation. Authentication is not authorization. [R10][R15]

### Q12. What is the best practice for a Key Vault secret-reading workload?
**Model answer:** Use managed identity, set vault to RBAC, give scoped `Key Vault Secrets User` on required vault, and protect network access; monitor data-plane access. [R10][R11]

### Q13. Does Azure Contributor let a user read Key Vault secret values?
**Model answer:** Not merely by that control-plane role. Key Vault data-plane access depends on its configured authorization model and data-plane permissions. [R10][R15]

### Q14. How do user-assigned identities help ephemeral compute?
**Model answer:** They can persist independently, preconfigured permissions can be reused, and identity creation is decoupled from rapid VM deployment. [R04]

### Q15. Is shared UAMI always more secure?
**Model answer:** No. It simplifies administration but can expand the blast radius if unrelated workloads inherit the same role boundary. Use separate UAMIs for high-value separation.

### Q16. How do you secure a service principal if a workload cannot use MI?
**Model answer:** Register only approved application scope, prefer certificate/federation where supported, restrict and review permissions, own its lifecycle and remove old credentials. [R06][R07]

### Q17. What does a gMSA solve for on-premises services?
**Model answer:** It offloads domain service password management and helps compatible Windows services use a managed principal, including multi-host cases. [R13]

### Q18. How would you demonstrate least privilege in a customer POC?
**Model answer:** Give one UAMI only required read roles, prove allowed read on specific object, then show a differently identified workload lacking role is denied; preserve both log contexts.

### Q19. What should be logged for managed identity investigations?
**Model answer:** Identity principal, control-plane role assignments, target data-plane access logs, resource operations and owner-approved incident timeline, with confidentiality protections.

### Q20. What are the most common implementation mistakes?
**Model answer:** Wrong principal ID, RBAC at wrong plane, storage key use instead of Entra login, CLI executed in wrong context, incorrect account/vault name, policy/network 403 and orphaned UAMI relationships.

### Q21. What if the VM is deleted?
**Model answer:** Its system-assigned managed identity is deleted with the VM, but a user-assigned identity and its independent lifecycle remain and must be reviewed. [R02]

### Q22. What should the security evangelist say on stage?
**Model answer:** “Secure applications should prove who they are without carrying passwords, and their permissions must go no further than their purpose.”

---

## 8. 🧹 Cleanup, Change Control and Rollback

1. Export sanitized identity and RBAC evidence, plus measured negative tests.
2. Review actual resource dependencies before removing rights, especially if any assets were shared with another lab.
3. On Blob container **IAM**, delete only the lab-granted `Storage Blob Data Reader` assignment for `uami-nmhfs-ingest-reader`.
4. On Key Vault **IAM**, delete only the lab-granted **Key Vault Secrets User** assignment.
5. Verify target accesses from UAMI now fail, if you intentionally conduct an approved read-only clean-state check.
6. On VM **Identity > User assigned**, detach user-assigned identity; verify it remains as a separate resource.
7. On VM **Identity > System assigned**, set to Off if returning host to a known baseline; recognize the principal is removed.
8. Delete only lab-owned VM and its dependent disks/NIC/network objects after checking resource list and retention needs.
9. Review Key Vault deletion: **soft-delete/purge protection** can retain vault names and affect recreation. Do not purge protected resources simply to free a name.
10. Remove trial Blob files, storage account, Key Vault and resource group only after ownership and cost checks.
11. Delete user-assigned identity separately, after ensuring no Azure hosts or RBAC use it.
12. Delete `NMHFS-Partner-Integration-Lab` app registration and service principal if no other labs rely on them.
13. Do not modify or delete the optional AD DS gMSA outside its separate approved domain change.
14. Review billing and resources to ensure no VM/disks/storage left accruing unnecessary charges.
15. Preserve read-only redacted evidence, architecture records, test limitations and signed cleanup decision.

**Rollback principle:** Revoke lab-created decisions without restoring a genuinely compromised credential, adding excessive role assignments, or breaking shared identities.

---

## 9. 🗂️ Suggested GitHub Repository Structure

```text
SC-300-Plan-and-Implement-Workload-Identities/
├── README.md
├── Architecture/
│   ├── identity-selection-decision-model.md
│   ├── azure-managed-identity-security-architecture.md
│   └── secretless-token-and-rbac-flow.md
├── Labs/
│   ├── Lab-01-Identity-Selection.md
│   ├── Lab-02-Create-Managed-Identities.md
│   ├── Lab-03-Attach-Identities-to-Azure.md
│   └── Lab-04-Cross-Resource-Access.md
├── Capstone/
│   ├── identity-credential-modernization.md
│   └── executive-evangelist-session.md
├── Evidence/
│   ├── Lab-01-Identity-Selection/
│   ├── Lab-02-Identity-Creation/
│   ├── Lab-03-Identity-Attachment/
│   ├── Lab-04-Cross-Resource-Access/
│   └── Capstone/
└── References/
    └── microsoft-learn-links.md
```

---

## 10. 📚 Official Microsoft References

The following references use Microsoft Learn. The certification scope is fixed to October 28, 2026 as requested. Live documentation may be revised after that date; check the currently applicable UI and subscription prerequisites at execution time.

| Ref | Official documentation | Purpose |
|---|---|---|
| **R01** | [SC-300 study guide: skills measured as of October 28, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300) | Exam objective mapping |
| **R02** | [What are managed identities for Azure resources?](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) | Concept, system and user MI |
| **R03** | [Developer use of managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview-for-developers) | UAMI setup, permissions and client ID |
| **R04** | [Best practices for managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identity-best-practice-recommendations) | Lifecycle and least privilege |
| **R05** | [Application and service principal objects](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals) | Unique app/SP IDs and objects |
| **R06** | [Secure Microsoft Entra service accounts](https://learn.microsoft.com/en-us/entra/architecture/secure-service-accounts) | Select MI, SP, user identities |
| **R07** | [Managed Identity in Azure Virtual Machines](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-managed-identities-work-vm) | Identity binding and lifecycle |
| **R08** | [Managed identities in App Service](https://learn.microsoft.com/en-us/azure/app-service/overview-managed-identity) | Resource assignment and roles |
| **R09** | [Azure App Service to Blob Storage with MI](https://learn.microsoft.com/en-us/azure/app-service/scenario-secure-app-access-storage) | Data-plane access example |
| **R10** | [Key Vault RBAC permission guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide) | Key Vault data grants |
| **R11** | [Use MI to connect Key Vault and a web app](https://learn.microsoft.com/en-us/azure/key-vault/general/tutorial-net-create-vault-azure-web-app) | Secretless Key Vault client |
| **R12** | [Managed Identity for Azure resources documentation](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/) | Acquire token and use VM identity |
| **R13** | [Windows Server group managed service accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/group-managed-service-accounts-overview) | gMSA identity case |
| **R14** | [Create KDS root key for gMSA](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/create-the-key-distribution-services-kds-root-key) | Domain prerequisite |
| **R15** | [Secure managed identities in Microsoft Entra](https://learn.microsoft.com/en-us/entra/architecture/service-accounts-managed-identities) | Token auth vs target authorization |
| **R16** | [Entra app registration and service principal](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal) | Service principal lab |
| **R17** | [Azure App Service Key Vault references](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references) | Alternate secret-reference integration |
| **R18** | [Azure Key Vault authentication](https://learn.microsoft.com/en-us/azure/key-vault/general/authentication) | Identity and network checks |
| **R19** | [gMSA management in Windows Server](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/manage-group-managed-service-accounts) | Windows domain lifecycle |
| **R20** | [Identity selection and service principals security](https://learn.microsoft.com/en-us/entra/architecture/service-accounts-principal) | Ownership and app security |

### 🎓 Core learning outcomes

> **SC-300 administrator:** Identify and configure suitable workload identities, attach them to supported Azure resources, and grant authorized access.  
> **Security architect:** Design principal lifecycles, isolate blast radii, separate control/data-plane authority and replace secrets.  
> **Security evangelist:** Explain why secretless authentication, least privilege and auditability matter to business leaders.

---

### ✅ Laboratory completion declaration

- **Documented labs:** Four objectives and corresponding hands-on instructions.
- **Actual tenant execution:** Not performed by author of this file.
- **Illustrative data:** All company, users, incidents and resource names are fictional.
- **Evidence results:** `PENDING` until authorized lab owner executes steps and records observations.
- **GitHub portfolio status:** Ready for Markdown upload, source link maintenance and evidence population.
