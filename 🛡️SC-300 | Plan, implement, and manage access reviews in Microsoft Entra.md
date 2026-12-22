# 🛡️ SC-300 | Advanced Microsoft Entra Access Reviews and Governance

> **Microsoft Security Architect • Identity & Access Administrator • Security Evangelist Portfolio**  
> **Exam baseline:** Skills measured as of **October 28, 2026**  
> **Main topic:** Plan and automate identity governance (20–25%)  
> **Focus:** Plan, implement, and manage access reviews in Microsoft Entra  
> **Delivery:** Four architect-grade hands-on labs, enterprise incident capstone, Mermaid diagrams, evidence register, interview bank and official Microsoft references.

![SC-300](https://img.shields.io/badge/SC--300-Identity-0078D4) ![SC-100](https://img.shields.io/badge/SC--100-Architect-512BD4) ![Entra](https://img.shields.io/badge/Microsoft-Entra_Governance-107C10) ![Status](https://img.shields.io/badge/Status-Lab_Manual-orange)

> [!IMPORTANT]
> This is a **GitHub-ready lab manual**, not proof of completed execution. All company details, users, applications, incidents and decisions are fictional. Use a licensed, isolated test tenant and synthetic data. Portal paths and license conditions may change. Verify the linked official Microsoft Learn instructions before production changes. Do not publish unredacted user data, access tokens or sensitive review exports.

## 📑 Table of Contents

1. [Mission and learning outcomes](#-mission-and-learning-outcomes)
2. [Fictional enterprise scenario](#-fictional-enterprise-scenario)
3. [Architecture and decision workflow](#-architecture-and-decision-workflow)
4. [Prerequisites and one-time preparation](#-prerequisites-and-one-time-preparation)
5. [Lab 01: Plan for access reviews](#-lab-01--plan-for-access-reviews)
6. [Lab 02: Create and configure access reviews](#-lab-02--create-and-configure-access-reviews)
7. [Lab 03: Monitor access review activity](#-lab-03--monitor-access-review-activity)
8. [Lab 04: Manually respond to access review activity](#-lab-04--manually-respond-to-access-review-activity)
9. [Integrated incident-response capstone](#-integrated-incident-response-capstone)
10. [Evidence matrix and acceptance criteria](#-evidence-matrix-and-acceptance-criteria)
11. [Architect and evangelist questions](#-architect-and-evangelist-questions)
12. [Cleanup and operational handover](#-cleanup-and-operational-handover)
13. [Official Microsoft references](#-official-microsoft-references)

---

## 🎯 Mission and learning outcomes

**Mission:** Replace unverified, permanent access to clinical research and claims systems with recurring, accountable access recertification. Demonstrate the full lifecycle: **scope → reviewers → decisions → monitoring → application of results → validation → audit evidence**.

| Requested SC-300 action | Hands-on deliverable | Architect-level control |
|---|---|---|
| Plan for access reviews | Risk-based access review strategy and ownership matrix | Scope, review frequency, SoD and evidence |
| Create/configure access reviews | Recurring group review plus application/guest review | Reviewer selection, recommendations, default decisions |
| Monitor access review activity | Review status, completion rate and history report | Auditability, exceptions and escalation |
| Manually respond to access review activity | Approve/deny/Don't know, stop/apply, verify removal | Human oversight, correct enforcement and rollback |

### Important design distinctions

1. **Access review ≠ access request:** An access request asks for a new grant; a review determines whether an existing grant should continue.
2. **Reviewer decision ≠ immediate removal:** A denial is generally enforced after the review closes and results are applied, depending on the review's settings.
3. **Group review ≠ app role review:** A group review examines group membership; an enterprise application review examines access assignments to that app. Select the resource matching the risk.
4. **Nested group caveat:** A review may show flattened nested members, but automatic removal from a nested group is not guaranteed. Validate the actual access path.
5. **Auto-apply is optional:** Use manual application during an initial pilot, then automate after testing business impact and rollback.
6. **Guest account deletion is not the same as group removal:** Check other resource assignments and external identity lifecycle settings.
7. **Privileged role reviews** use **Microsoft Entra Privileged Identity Management (PIM)**, not the ordinary group/application review wizard.

---

## 🏢 Fictional enterprise scenario

### Northstar Meridian Health & Financial Services (NMHFS)

NMHFS is a fictional multinational organization headquartered in **Bengaluru**, with regional operations in **Paris** and **London**. It uses Microsoft Entra ID, Microsoft 365, Teams, SharePoint, Intune, Microsoft Entra ID Governance, Conditional Access, Microsoft Defender XDR and optional Microsoft Sentinel.

**Fictional partner:** Helios Clinical Research Consortium (HCRC), a separate organization whose researchers receive time-limited access to NMHFS clinical collaboration resources.

| Person | Role | Access review responsibility |
|---|---|---|
| Asha Rao | Group CISO | Risk acceptance and governance policy |
| Meghna Iyer | Security Architect | Review scope, control design and validation |
| Julien Moreau | Clinical Data Owner | Reviews clinical access and justifications |
| Oliver Hughes | Identity Operations Engineer | Configures and monitors reviews |
| Priya Nair | SOC Lead | Investigates stale/abnormal access |
| Sara Bennett | Internal Researcher | Authorized member to retain access |
| Ethan Clarke | Claims Analyst | Former project member to remove |
| Léa Martin | HCRC External Researcher | External guest to recertify or remove |
| Diego Fernandes | Help Desk Lead | Validates user experience and offboarding |

### Business problems and target controls

| Problem | Business/security impact | Proposed solution | Acceptance evidence |
|---|---|---|---|
| Project membership never recertified | Former users retain research data access | Recurring group access review | Decisions and actual membership changes |
| External guests remain after project | Partner access persists unnecessarily | Guest-focused review and lifecycle verification | Guest denial and resource removal |
| App access bypasses group governance | Stale direct app assignments | Application access review | Enterprise app assignment validation |
| Reviewers ignore emails | Reviews close with undecided users | Reminder and escalation process | Progress dashboard and response history |
| Automation removes valid users | Business interruption | Manual pilot, controlled apply and rollback | Approved user remains entitled |
| Reviewer cannot explain decision | Audit/control weakness | Required justification and evidence register | Downloaded review decisions |

---

## 🏗️ Architecture and decision workflow

```mermaid
flowchart LR
  U[Internal employees and B2B guests] --> G[Clinical research security group]
  U --> APP[Claims enterprise application]
  G --> R[Microsoft Entra access reviews]
  APP --> R
  OWNER[Business owner / delegated reviewers] --> R
  R --> D[Approve, Deny, Don't know]
  D --> APPLY[Manual or automatic application of results]
  APPLY --> GR[Group / application assignments]
  APPLY --> AUD[Audit and review history]
  GR --> DATA[Authorized synthetic resources]
  AUD --> SOC[Governance team / SOC]
```

```mermaid
sequenceDiagram
  participant Admin as Oliver - Review admin
  participant Entra as Entra ID Governance
  participant Owner as Julien - Reviewer
  participant Resource as Group / Application
  participant SOC as Priya - SOC
  Admin->>Entra: Configure scope, reviewer and duration
  Entra->>Owner: Notify review assignment
  Owner->>Entra: Approve, Deny or Don't know
  Admin->>Entra: Monitor decisions and exceptions
  Entra-->>Admin: Review results and status
  Admin->>Entra: Close/apply results after validation
  Entra->>Resource: Update supported direct assignments
  Resource-->>Admin: Current membership / app access
  Admin->>SOC: Export evidence and reconcile exceptions
```

```mermaid
flowchart TD
  A[Discover access and owner] --> B[Risk classification]
  B --> C[Select group, app, package or PIM review]
  C --> D[Define reviewer, recurrence and defaults]
  D --> E[Launch pilot review]
  E --> F[Collect decisions]
  F --> G{Unresolved or high-risk decisions?}
  G -->|Yes| H[Escalate and manually investigate]
  H --> F
  G -->|No| I[Close review and apply approved changes]
  I --> J[Verify actual access and guest lifecycle]
  J --> K[Archive evidence and tune next cycle]
```

---

## 🧰 Prerequisites and one-time preparation

### Licensing, permissions and lab resources

- Microsoft Entra **ID Governance or eligible Entra Suite** licenses for the review features used. Confirm licensing and specific review types in current documentation.
- **Identity Governance Administrator** or supported least-privileged review management role. **Privileged Role Administrator** is needed for relevant role-assignable group/PIM scenarios.
- Three internal test identities: Sara, Ethan, Julien, plus a dedicated review administrator.
- One external **B2B guest test identity you control**, representing Léa, if guest review is tested.
- A security group `LAB-Clinical-Research-Review` with direct members Sara and Ethan, and optionally the guest.
- A test enterprise application `LAB-Claims-App-Review` with explicit direct user assignments if the application review extension is performed.
- A test-only SharePoint site containing **fictional** documents; a controlled evidence repository.
- Portals: **https://entra.microsoft.com** and **https://myaccess.microsoft.com**.

### Prepare the test environment

1. Sign in to **Microsoft Entra admin center** and confirm the correct **nonproduction tenant**.
2. Open **Entra ID > Users > New user** and create Sara, Ethan and Julien test accounts using the tenant's actual verified domain.
3. Open **Entra ID > Groups > New group** and create an **Assigned** security group named `LAB-Clinical-Research-Review`.
4. Add Sara and Ethan as **direct group members**. Add the authorized guest only if a real test guest identity is available.
5. Create a test SharePoint site and grant the research group limited access to fictional content; confirm that both direct members can open it.
6. If testing an application review, create or reuse a lab-owned enterprise app with **direct assignments** for Sara and Ethan, and record baseline access.
7. Ensure Julien is **not** being asked to review his own access in the initial scenario; record separation-of-duties policy.
8. Confirm the review administrator can open **ID Governance > Access reviews**.
9. Record baseline group members, enterprise app assignments, guest state, access review settings and current Conditional Access requirements.
10. Create evidence folders `evidence/lab-01` through `evidence/lab-04`, plus `evidence/capstone`.
11. Define a naming convention `LAB-AR-*` and a change register with owner, intended scope, decision defaults, start/end dates and rollback.

> [!CAUTION]
> Start with a **manual-apply, one-time review** on a small group. Never enable automatic denial/removal for a production group before testing the consequences. A review is a snapshot at the start of an instance; membership changes made during the review may be reflected only in later cycles.

---

## 🔬 Lab 01 | Plan for access reviews

**Scenario:** NMHFS has quarterly compliance attestations but cannot show which research users were reviewed, whether the reviewer knew them, or whether denials actually removed access.

**Objective:** Produce an enterprise-grade review strategy covering scope, risk, reviewer independence, scheduling, evidence and remediation.

### Phase A: Inventory access paths

1. Open **Entra ID > Groups > LAB-Clinical-Research-Review > Members** and export or record current **direct** membership.
2. Open the test enterprise application **Users and groups** and record direct app assignments.
3. Open **Entra ID > Users** and identify the B2B guest if one exists.
4. Document the business owner for each resource and whether access is group-delivered, directly assigned or through an access package.
5. Flag nested group membership and independently assigned SharePoint permissions as **separate access paths**.
6. Identify privileged role assignments and record that these require a **PIM access review**, not the ordinary group/app review wizard.

### Phase B: Design risk-based review schedule

7. Classify the fictional clinical group as **high sensitivity**.
8. Choose a **one-time pilot review** for immediate validation, then propose a **quarterly recurring review** for steady-state governance.
9. Assign Julien as primary reviewer; designate a separate trained backup reviewer for absences.
10. Decide whether guests should be reviewed separately using **Guest users only** scope.
11. Set decision choices and justifications: **Approve**, **Deny**, **Don't know**; require reasons where supported.
12. For a pilot, choose **manual application of results** and avoid default denial of users who do not respond.
13. Document a decision for nonresponders: escalate to owner and investigate before removing access.
14. Define a review completion target, reminder schedule and escalation owner as **NMHFS scenario policy**, not a Microsoft default.
15. Specify which events require ad-hoc reviews: project closure, owner change, suspected compromise or major team reorganization.

### Phase C: Define control evidence and acceptance

16. Build a review matrix: resource, scope, reviewer, schedule, duration, default decision, auto-apply state, business owner, audit retention and rollback.
17. Define positive test: Julien approves Sara, and Sara retains access after results are applied.
18. Define negative test: Julien denies Ethan, and Ethan's direct group membership is removed after application.
19. Define guest test: a guest is denied, but the **actual guest account state** is checked separately.
20. Define nested-group test as **review visibility versus actual removal**; do not assume removal from nested membership.
21. Define an evidence set: configuration, reviewer actions, progress, results export, post-review membership and access attempts.
22. Record fictional CISO approval and the decision to move to recurring automation only after the pilot passes.

**Acceptance:** Every reviewed access path has an owner, correct review type, intended frequency, decision process and tested enforcement plan.

**Evidence:** `E01-inventory.md`, `E02-review-matrix.md`, `E03-risk-and-exception-register.md`.

**Troubleshoot:** If a resource has no owner or access path cannot be mapped, defer automation until the ownership and entitlement model are understood.

**Rollback:** Design-only exercise; revise the strategy and baseline.

**Evangelist message:** “Reviewing access is not asking a manager to click Approve. It is proving that an accountable owner understands and periodically revalidates the access.”

---

## 🔬 Lab 02 | Create and configure access reviews

**Scenario:** Oliver must configure a pilot group review, a guest-focused review and an enterprise application review while preserving business continuity.

**Objective:** Create a working one-time group review, configure a recurring variant and understand application/guest review differences.

### Phase A: Create one-time group review

1. Sign in as an authorized **Identity Governance Administrator**.
2. Open **ID Governance > Access reviews**.
3. Select **New access review**.
4. Under **Select what to review**, choose **Teams + Groups** or **Groups** as offered by the portal.
5. Select the security group `LAB-Clinical-Research-Review`.
6. Choose **All users** for the initial pilot to include Sara and Ethan.
7. Continue to **Reviews**.
8. Under **Select reviewers**, choose **Selected user(s) or group(s)** and select Julien's test account.
9. Choose **One time** review recurrence and set the current test start date.
10. Set a short **review duration** supported by the portal, such as **3 days**; record the actual configured end date.
11. Continue to **Settings**.
12. Configure **Require justification** if available.
13. Enable reviewer **email notifications/reminders** as supported.
14. Set **Auto apply results to resource = No** for the pilot.
15. Choose a conservative **If reviewers don't respond** option, such as **No change**, if offered.
16. Review and create with name `LAB-AR-Clinical-Group-OneTime` and a clear description.
17. Open the review **Overview** and confirm scope, reviewer, schedule and state.

### Phase B: Configure a recurring review design

18. Select **New access review** again for the same lab group **only if** the pilot will not conflict with an active review instance.
19. Choose **Recurring** and set a **quarterly** frequency if the portal supports it.
20. Select the intended reviewer and scope.
21. Document reminder, decision defaults, duration and whether **Auto apply** should eventually be enabled.
22. Save the recurring review **disabled or scheduled for a later start** if supported, so it does not interfere with the one-time pilot.
23. Record that each review instance captures a snapshot at its start; later membership changes are handled by later instances.

### Phase C: Configure guest-only and application review variants

24. For guest review, create a new review targeting the same **lab group**, but choose **Guest users only** where offered.
25. Assign Julien or an approved guest sponsor as reviewer; avoid auto-apply in the first guest pilot.
26. Save and verify only eligible guest accounts are in scope. If no real guest exists, record **no guest test data** rather than fabricate a review result.
27. For application review, select **New access review > Applications**.
28. Choose `LAB-Claims-App-Review` and the desired scope (**All users** or **Guest users only**).
29. Select a responsible application owner as reviewer, configure a one-time pilot and **Auto apply = No**.
30. Save and verify the application review references the correct enterprise application, not an unrelated registration.
31. Record the difference between direct app assignments and access granted through groups; review the actual resource path before assuming an app review can remove every indirect grant.

**Evidence:** `E04-group-review.png`, `E05-review-settings.png`, `E06-recurring-design.png`, `E07-guest-app-review.png`.

**Troubleshoot:** Missing resource: check licensing, group type, role, app integration and permission. Empty review: check selected scope and membership snapshot.

**Rollback:** Stop or delete only lab-created review instances/series as supported; do not delete the underlying test group or application until later labs finish.

**Architect interpretation:** “A review definition is a policy instrument. Its safety depends on selecting the right population, reviewer, default and enforcement behavior.”

---

## 🔬 Lab 03 | Monitor access review activity

**Scenario:** Priya needs to prove the clinical owner completed decisions and that no review silently expired with an unacceptable number of unresolved users.

**Objective:** Monitor live review status, reviewer participation, decisions, audit activity and downloadable history.

### Phase A: Monitor active instance

1. Sign in to **Entra admin center > ID Governance > Access reviews**.
2. Select `LAB-AR-Clinical-Group-OneTime`.
3. Open **Overview > Current instance**.
4. Record the review's **start date**, **end date**, **reviewer**, **number of identities** and **progress** shown by the portal.
5. Open **Results** or **Decisions** for the active instance.
6. Inspect each user's decision status and whether a justification has been submitted.
7. Identify undecided users and record a reminder/escalation action for Julien.
8. Use the supported **remind reviewers** control if available; otherwise send a separate internal reminder without sharing sensitive membership lists unnecessarily.
9. Check the review's **Series** view if a recurring definition exists; distinguish a series from a specific instance.

### Phase B: Audit and evidence

10. Open **Entra ID > Monitoring & health > Audit logs**.
11. Filter by access-review-related activities and the approved lab period.
12. Correlate review creation, reviewer decisions and result application with actors and timestamps.
13. Record audit record IDs and review IDs in a private evidence register.
14. Open **ID Governance > Access reviews > Review History**.
15. Select **New report**.
16. Choose the relevant start/end range and review types/results.
17. Create the history report and download the CSV when available.
18. Verify the export contains expected review/resource/decision metadata; redact UPNs and identifiers before publishing.
19. Record the portal's history availability and retention constraints in the operational runbook.

### Phase C: Diagnose anomalies

20. Compare active review progress with the business completion target.
21. Check for a reviewer who is absent, not entitled to respond or assigned the wrong resource.
22. Check whether a new group member added **after** the review started appears; document snapshot behavior.
23. Compare direct versus nested memberships and flag any removal paths that need separate action.
24. Escalate high-risk **Don't know** decisions for human assessment; do not treat them as automatic denials.
25. Produce a redacted monitoring summary with open decisions, reviewer coverage and planned remediation.

**Evidence:** `E08-current-instance.png`, `E09-progress.png`, `E10-audit-events.png`, `E11-review-history.csv`.

**Troubleshoot:** Missing history may mean the report hasn't been generated, the review isn't in the selected date range, or the operator lacks view rights. Missing reviewer actions: verify the correct tenant and My Access identity.

**Rollback:** Monitoring is read-only except reminder actions; no resource access should change in this lab.

**Evangelist message:** “A review without progress and outcome evidence is a compliance ritual, not a security control.”

---

## 🔬 Lab 04 | Manually respond to access review activity

**Scenario:** Julien confirms Sara still needs access but Ethan's project ended. The team must manually decide, close, apply and prove actual removal without affecting Sara.

**Objective:** Execute reviewer decisions and administrator result application, then validate access and rollback.

### Phase A: Reviewer makes decisions in My Access

1. Sign in as Julien to **https://myaccess.microsoft.com**.
2. Select **Access reviews**.
3. Open `LAB-AR-Clinical-Group-OneTime`.
4. Locate Sara and select **Approve**.
5. Enter justification `Active clinical research role; sponsor confirms ongoing need` and submit.
6. Locate Ethan and select **Deny**.
7. Enter justification `Claims project complete; clinical research access no longer required` and submit.
8. If a third **lab-only** identity exists and business need is uncertain, select **Don't know** and enter an explanation. Record that this decision typically retains access rather than removing it.
9. Review the decision list for accuracy before the review closes.
10. If an error was made, select the user and change the decision **before review completion**, then record the corrected rationale.

### Phase B: Administrator reviews and applies decisions

11. Sign in as the authorized review administrator.
12. Open **ID Governance > Access reviews > LAB-AR-Clinical-Group-OneTime > Current instance > Results**.
13. Confirm Sara = **Approve**, Ethan = **Deny**, and any third identity has the expected decision.
14. Export a redacted results snapshot before applying.
15. If the review is still active and all decisions are complete, select **Stop** to close the current instance early **only after approval**; note that a stopped instance cannot be restarted.
16. Select **Apply** or the current portal's **Apply results** action when available, since this pilot has **Auto apply = No**.
17. Confirm the operation and inspect status/error information.
18. Record which decisions were applied and any users whose removal failed.

### Phase C: Verify effective access

19. Open **Entra ID > Groups > LAB-Clinical-Research-Review > Members**.
20. Confirm Sara remains a direct member.
21. Confirm Ethan's **direct** group membership was removed after result application.
22. Sign in as Sara and verify access to the fictional research resource remains available.
23. Sign in as Ethan and verify the package/group-delivered research access is denied after a fresh session.
24. Inspect any independent SharePoint site grants, app assignments or nested group memberships that could still grant Ethan access.
25. If a guest was denied, inspect the guest's actual group/app assignment and account state separately; do not assume a denied review automatically deleted the guest.
26. Correlate the result application with **Audit logs** and the downloaded review results.

### Phase D: Manual remediation and rollback

27. If an expected removal failed, identify the specific direct assignment or nested-group path and remove it manually **only under an approved change ticket**.
28. If Sara was removed in error, restore her authorized **lab-only** membership and record the exception and reason.
29. Do not change a production entitlement solely to satisfy the exercise.
30. Write a post-review report: scope, decisions, actual membership changes, residual access paths, exceptions, approver and next review date.
31. Recommend enabling recurring review and auto-apply only after this pilot demonstrates safe, predictable enforcement.

**Evidence:** `E12-reviewer-decisions.png`, `E13-results-before-apply.png`, `E14-applied-results.png`, `E15-effective-access-tests.png`, `E16-rollback-record.md`.

**Troubleshoot:** If Apply is unavailable, check review instance state, auto-apply configuration and operator role. If denied membership persists, inspect nested membership, resource type, provisioning delays and failed result status.

**Rollback:** Restore only the lab membership that had a valid prior approval; leave unjustified access removed and document any exception.

**Architect interpretation:** “The critical proof is not a Deny button. It is the measured removal of the intended entitlement with no collateral impact.”

---

## 🚨 Integrated incident-response capstone

### Incident NMHFS-IR-2026-084: Stale research access after recertification

**Simulated incident:** A former claims analyst is denied in the review, yet still opens a SharePoint document. The SOC must distinguish direct membership, nested group membership, independent site permission and delayed application of review results.

### Blue-team runbook

1. Declare scope: review instance ID, group/app ID, affected user, resource and time of last access.
2. Preserve the original reviewer decision, justification and timestamp.
3. Check whether the review is **active**, **closed**, **stopped**, **applied**, or configured for automatic result application.
4. Compare current group direct membership with the snapshot taken at review start.
5. Inspect nested groups and any other independent group membership path.
6. Inspect direct SharePoint site access and application assignments outside the reviewed group.
7. Review sign-in logs, resource audit events and the user's session state.
8. If review results were not applied, follow the authorized manual apply process.
9. If an independent grant remains, obtain the resource owner's approval and remove only the unjustified test access.
10. Test with a fresh session: Ethan must be denied, Sara must remain authorized.
11. If a guest is involved, validate account status and other resources before considering account deletion.
12. Produce an incident timeline, root cause, remediation, rollback plan and governance design change.

### Incident acceptance criteria

| Control | Pass criterion | Evidence |
|---|---|---|
| Reviewer accountability | Named reviewer and rationale recorded | Review decisions |
| Result application | Denied decision applied successfully | Review results and audit |
| Group membership | Direct member removed | Group member list |
| Other access paths | Nested and independent grants checked | Access-path register |
| Business continuity | Approved user retains access | Positive test |
| Security outcome | Denied user loses intended access | Negative test |
| Governance improvement | Corrective action assigned | Incident report |

---

## 📸 Evidence matrix and acceptance criteria

| Lab | Evidence IDs | Required outcome | Status |
|---|---|---|---|
| 01 | E01–E03 | Access review plan and risk matrix | ☐ Not run |
| 02 | E04–E07 | Group, recurring, guest and app review setup | ☐ Not run |
| 03 | E08–E11 | Progress, audit events and history | ☐ Not run |
| 04 | E12–E16 | Manual decisions, applied results and access tests | ☐ Not run |
| Capstone | C01–C06 | Investigation and verified remediation | ☐ Not run |

```yaml
lab_id: AR-04
change_ticket: NMHFS-LAB-AR-004
review: LAB-AR-Clinical-Group-OneTime
resource: LAB-Clinical-Research-Review
reviewer: Julien Moreau (fictional)
tenant_id: REDACTED
review_state: NOT_EXECUTED
approved_test: NOT_EXECUTED
denied_test: NOT_EXECUTED
apply_results: NOT_EXECUTED
post_apply_access: NOT_EXECUTED
rollback: NOT_EXECUTED
```

> [!TIP]
> Capture **before**, **decision**, **after**, **audit** and **rollback** evidence. A review result is not sufficient evidence of deprovisioning unless actual resource access was verified.

---

## 🎙️ Architect and evangelist questions

**Q1. What is the purpose of Microsoft Entra access reviews?**  
**Model answer:** Periodically recertify access to groups, apps, packages and roles to reduce stale entitlements and create audit evidence.

**Q2. How do access reviews differ from entitlement management?**  
**Model answer:** Entitlement management governs requests and assignments; access reviews recertify whether existing assignments should continue.

**Q3. Which review type is appropriate for an Entra privileged role?**  
**Model answer:** A Privileged Identity Management access review for the relevant Entra or Azure resource role.

**Q4. Why start with manual apply?**  
**Model answer:** It allows administrators to validate decisions and downstream impact before automating removal.

**Q5. What does a Deny decision do immediately?**  
**Model answer:** It records the reviewer's judgment. Resource access changes normally occur when the review closes and results are applied.

**Q6. What does Don't know mean?**  
**Model answer:** The reviewer cannot attest confidently; the decision is recorded and generally does not automatically revoke access.

**Q7. Why do reviewers need justification?**  
**Model answer:** It supports accountability, audit defensibility and later investigation of disputed access.

**Q8. Can a group owner review their own group?**  
**Model answer:** Supported owner review scenarios exist, subject to configuration and role/licensing requirements; independence should still be evaluated for high-risk access.

**Q9. What is a review instance versus a series?**  
**Model answer:** A series defines recurring reviews; each instance is one review cycle with its own snapshot and decisions.

**Q10. Does a review include new members added after its start?**  
**Model answer:** Reviews capture a snapshot when an instance begins; changes during the cycle are reflected in later instances.

**Q11. Can an access review remove a nested group member automatically?**  
**Model answer:** Do not assume so. Nested membership is flattened for review visibility, but removal from nested groups requires separate validation.

**Q12. How do you monitor reviewer progress?**  
**Model answer:** Use current instance status, decisions, reminders, audit events and review history reports.

**Q13. What should be done with nonresponders?**  
**Model answer:** Follow a documented default decision and escalation process aligned to business risk, avoiding untested automatic removals.

**Q14. What does Stop do?**  
**Model answer:** It closes the current review instance early; the stopped instance cannot be restarted.

**Q15. Does denial of a guest's group access delete the guest?**  
**Model answer:** Not necessarily. Resource access and guest identity lifecycle must be checked separately.

**Q16. How do you prove review enforcement?**  
**Model answer:** Compare pre/post assignments and run authorized and denied user access tests after applying results.

**Q17. Why review application access separately?**  
**Model answer:** Some users may have direct app assignments not governed by the reviewed group.

**Q18. What is a common false sense of security in access reviews?**  
**Model answer:** Assuming a completed review automatically removed all possible access paths.

**Q19. What is the incident response when a denied user still accesses data?**  
**Model answer:** Verify review application state, direct/nested groups, independent permissions, token/session state and resource audit logs.

**Q20. What is the executive value of access reviews?**  
**Model answer:** Less standing access, accountable ownership, stronger compliance evidence and safer automated deprovisioning.

---

## 🧹 Cleanup and operational handover

1. Export and redact review history, decisions and relevant audit records.
2. Stop or disable only lab-created review instances/series as appropriate; confirm no production review is affected.
3. Remove test application assignments and restore only approved baseline membership.
4. Remove guest test access only after checking independent resources and the guest lifecycle.
5. Delete `LAB-Clinical-Research-Review` and the test application only after other portfolio labs no longer depend on them.
6. Delete synthetic SharePoint content and test users when safe.
7. Confirm no lab administrator retained unnecessary privileged roles.
8. Document an operational schedule: owner, review type, recurrence, reminders, nonresponse handling, auto-apply criteria, exceptions and evidence retention.
9. Publish only anonymized screenshots and reports to the GitHub portfolio.

### Suggested GitHub repository structure

```text
SC300-Entra-Access-Reviews/
├── README.md
├── evidence/
│   ├── lab-01/
│   ├── lab-02/
│   ├── lab-03/
│   ├── lab-04/
│   └── capstone/
├── diagrams/
├── templates/
│   ├── access-review-strategy.md
│   ├── reviewer-decision-register.md
│   ├── review-monitoring-report.md
│   └── remediation-and-rollback.md
└── lessons-learned.md
```

---

## 🔗 Official Microsoft references

1. **[R01]** [SC-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)
2. **[R02]** [What are access reviews?](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview)
3. **[R03]** [Plan access reviews deployment](https://learn.microsoft.com/en-us/entra/id-governance/deploy-access-reviews)
4. **[R04]** [Create group and application access reviews](https://learn.microsoft.com/en-us/entra/id-governance/create-access-review)
5. **[R05]** [Manage user and guest access reviews](https://learn.microsoft.com/en-us/entra/id-governance/manage-access-review)
6. **[R06]** [Complete group/application access reviews](https://learn.microsoft.com/en-us/entra/id-governance/complete-access-review)
7. **[R07]** [Perform an access review](https://learn.microsoft.com/en-us/entra/id-governance/perform-access-review)
8. **[R08]** [Review your own access](https://learn.microsoft.com/en-us/entra/id-governance/review-your-access)
9. **[R09]** [Review access to an access package](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-reviews-review-access)
10. **[R10]** [Create access reviews in PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-create-roles-and-resource-roles-review)
11. **[R11]** [Download review history](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-downloadable-review-history)
12. **[R12]** [Govern and monitor enterprise apps](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/tutorial-govern-monitor)
13. **[R13]** [Entra audit logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs)
14. **[R14]** [Entra sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)
15. **[R15]** [Identity Governance overview](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-overview)
16. **[R16]** [Entitlement management overview](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview)
17. **[R17]** [Create access package policies](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-request-policy)
18. **[R18]** [External users in entitlement management](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-external-users)
19. **[R19]** [Application governance deployment](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-applications-deploy)
20. **[R20]** [Microsoft Graph access reviews API](https://learn.microsoft.com/en-us/graph/api/resources/accessreviewsv2-overview)
21. **[R21]** [Microsoft Graph access review schedule definitions](https://learn.microsoft.com/en-us/graph/api/resources/accessreviewscheduledefinition)
22. **[R22]** [Microsoft Graph access review instances](https://learn.microsoft.com/en-us/graph/api/resources/accessreviewinstance)
23. **[R23]** [Microsoft Graph access review decisions](https://learn.microsoft.com/en-us/graph/api/resources/accessreviewinstancedecisionitem)
24. **[R24]** [Microsoft Entra PIM overview](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
25. **[R25]** [Entra ID Governance licensing fundamentals](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals)

---

## ✅ Portfolio completion statement

**Coverage:** All **four** requested technical areas under **Plan and automate identity governance (20–25%)**, aligned with the **October 28, 2026** SC-300 skills reference.  
**Level:** SC-300 implementation, SC-100 architect reasoning and Security Evangelist communication.  
**Status:** **Lab manual prepared; actual review creation, decisions, screenshots, monitoring reports and access verification remain to be performed.**

> *A successful access review is not a completed checklist. It is an accountable decision, an accurately applied entitlement change, and evidence that the intended access state is real.*
