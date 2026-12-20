# Enterprise IAM Governance Model

## Document Control

| Field | Value |
| --- | --- |
| Document ID | `IAM-GOV-01` |
| Tier | Tier 1 — Governance Model & Strategic Principles |
| Version | `0.1 — Working Draft` |
| Accountable Owner | `[TBD: IAM Governance Owner]` |
| Approval Authority | `[TBD: Governance Body]` |
| Review Cadence | `[TBD: Annual / Trigger-Based Cadence]` |

---

## 1. Mandate & Scope

This Governance Model establishes the enduring strategic foundation, decision-making structure, and core principles for Identity and Access Management (IAM) across the organization. Detailed mandatory rules, auditable control requirements, and operational workflows are intentionally separated into downstream tiers so this model remains stable and technology-agnostic.

```mermaid
flowchart TD
    T1["Tier 1: IAM Governance Model<br/>governance/ (IAM-PRN-XX)"] --> T2["Tier 2: Binding Policies<br/>policies/ (IAM-POL-XX)"]
    T2 --> T3["Tier 3: Control Requirements<br/>controls/ (IAM-CTL-XX)"]
    T3 --> T4["Tier 4: Operational Processes<br/>processes/ (IAM-PRC-XX)"]
```

### Scope Boundary

- This model governs identity lifecycle management, authentication, authorization, privileged access oversight, third-party access governance, and access assurance across organizational boundaries (`[TBD: legal entities, subsidiaries, and customer/CIAM applicability]`).
- Specific technologies, vendor platforms, workflow steps, SLA targets, and clause-level compliance mappings MUST NOT be embedded in this document; they MUST be governed in `policies/`, `controls/`, or `processes/`.

### Strategic Regulatory & Standards Drivers

At a strategic governance level, this model supports alignment with the following external frameworks and obligations. Detailed clause- and article-level mappings belong exclusively in Tier 3 (`controls/`).

- **ISO/IEC 27001** — Risk-based information security management and structured access governance.
- **EU NIS2 Directive** — Cyber risk management, supply-chain accountability, and resilient access protection.
- **EU DORA** — Digital operational resilience, ICT access oversight, and third-party risk accountability.
- **GDPR** — Data protection by design, data minimization, least privilege, and demonstrable accountability for personal data access.

---

## 2. Identity Landscape (Human & Non-Human)

Every identity acting within organizational systems MUST be uniquely identifiable, classified, and assigned an accountable owner.

| Category | Identity Type | Governance Focus |
| --- | --- | --- |
| **Human** | Employees | Authoritative lifecycle, role-aligned access, ongoing accountability |
| **Human** | Contractors & Consultants | Sponsored, time-bounded access with defined end dates |
| **Human** | Third-Party & ICT Vendor Personnel | Contract-backed scope, least privilege, elevated oversight |
| **Human** | Privileged Administrators | Strict accountability, heightened authentication, continuous oversight |
| **Non-Human** | Service Accounts | Named human owner, scoped purpose, elimination of unmanaged credentials |
| **Non-Human** | APIs, Integrations & Tokens | Scoped authorization, lifecycle governance, credential rotation delegated to `policies/`/`controls/` |
| **Non-Human** | Automated Workloads & Machines | Verifiable workload identity and bounded permissions |
| **Non-Human** | AI Agents & Autonomous Systems | Explicit human sponsorship, bounded delegated authority, auditable action attribution |

---

## 3. Governance Bodies & Decision Rights

Oversight follows a Three Lines of Defense model to separate operational execution, risk oversight, and independent assurance. Internal committee and role names MUST be confirmed before approval.

| Line / Role | Placeholder Role | Primary Decision Rights & Accountability |
| --- | --- | --- |
| **Executive Oversight** | `[TBD: Governance Body]` | Approves this Governance Model, sets IAM risk appetite, and oversees material exceptions and strategic direction |
| **1st Line — Governance Lead** | `[TBD: IAM Governance Owner]` | Maintains Tier 1–2 coherence, stewards principles and policies, and monitors governance maturity |
| **1st Line — Business & System Owners** | `[TBD: Business / System Owner Role]` | Own access decisions, approve business need, and maintain accountability for non-human identity sponsors |
| **2nd Line — Risk & Compliance** | `[TBD: Risk / Compliance Function]` | Independently challenges IAM risk posture, regulatory alignment, and policy exception requests |
| **3rd Line — Assurance** | `[TBD: Internal Audit Function]` | Performs independent assurance over Tier 3 controls and reports effectiveness to `[TBD: Governance Body]` |

---

## 4. Strategic IAM Principles

### `IAM-PRN-01` — Authoritative Identity Lifecycle

- **Statement:** Every identity MUST originate from an authoritative source, remain uniquely attributable throughout its lifecycle, and have its access withdrawn upon change of relationship or purpose within timeframes defined in `policies/` and verified in `controls/`.
- **Rationale:** Orphaned, duplicated, or unattributed identities expand the attack surface, undermine operational resilience, and compromise accountability across **ISO/IEC 27001**, **NIS2**, **DORA**, and **GDPR** obligations.
- **Implications:** Downstream tiers MUST define authoritative sources, lifecycle state transitions (joiner, mover, leaver, and ownership transfer), non-human decommissioning rules, and measurable revocation targets.
- **Scope:** Applies to all **human identities** (employees, contractors, third-party/ICT vendor personnel) and **non-human identities** (service accounts, APIs/tokens, automated workloads, AI agents).

### `IAM-PRN-02` — Least Privilege & Need-to-Know

- **Statement:** Every identity MUST hold only the minimum access strictly required to perform its authorized business or technical function. Standing excess privileges MUST NOT be retained.
- **Rationale:** Minimizing access limits blast radius during compromise or error, enforces **GDPR** data minimization, and supports **ISO/IEC 27001**, **NIS2**, and **DORA** resilience drivers.
- **Implications:** Policies MUST establish default-deny authorization and access justification standards; controls MUST verify privilege minimization and detect drift or unused entitlements.
- **Scope:** Applies to all **human identities** (standard and privileged workforce, contractors, third parties) and **non-human identities** (service accounts, APIs, workloads, AI agents).

### `IAM-PRN-03` — Segregation of Duties & Dual Accountability

- **Statement:** Conflicting duties and incompatible access combinations MUST be segregated so that no single identity can initiate, approve, and execute high-risk actions unchecked. Access to grant, modify, or revoke permissions MUST remain accountable separately from business approval.
- **Rationale:** Separating conflicting responsibilities reduces fraud, insider risk, and undetected error while demonstrating strong internal governance aligned with **ISO/IEC 27001**, **NIS2**, and **DORA** expectations.
- **Implications:** Downstream tiers MUST define toxic-combination boundaries, compensating oversight where full segregation is infeasible due to organizational size, and exception approval authority.
- **Scope:** Applies to all **human identities** (including administrators and approvers) and **non-human identities** (preventing autonomous accounts or AI agents from self-approving or bypassing dual-control boundaries).

### `IAM-PRN-04` — Strong, Risk-Proportionate Authentication

- **Statement:** Every identity MUST authenticate using mechanisms proportionate to the sensitivity and criticality of the accessed asset and transaction risk, as defined in `policies/`. Shared or anonymous credentials MUST NOT be used where individual accountability is required.
- **Rationale:** Compromised or weak credentials remain a primary threat vector. Risk-proportionate assurance protects critical assets and personal data under **NIS2**, **DORA**, **ISO/IEC 27001**, and **GDPR** drivers.
- **Implications:** Policies MUST specify authentication assurance tiers and prohibited credential patterns; controls MUST define verifiable strength and coverage thresholds without tying Tier 1 to specific technologies.
- **Scope:** Applies to all **human identities** (workforce, privileged, external/third-party) and **non-human identities** (machine-to-machine authentication, workloads, APIs, AI agents).

### `IAM-PRN-05` — Elevated Oversight for Privileged & Third-Party Access

- **Statement:** Privileged access and third-party/ICT vendor access MUST be subject to heightened authorization, time-bounded justification, restricted blast radius, and enhanced monitoring beyond standard workforce access.
- **Rationale:** Elevated privileges and external supply-chain connections carry disproportionate systemic risk, directly reflecting strategic priorities across **DORA**, **NIS2**, **ISO/IEC 27001**, and **GDPR**.
- **Implications:** Downstream tiers MUST define privileged and third-party classifications, time-bound elevation expectations, contractual access governance prerequisites, and independent oversight checks.
- **Scope:** Applies to all **human identities** (privileged administrators, contractors, external/ICT vendor personnel) and **non-human identities** (privileged service accounts, automation pipelines, high-privilege APIs, and delegated AI agents).

### `IAM-PRN-06` — Continuous Assurance, Auditability & Prompt Revocation

- **Statement:** All identity lifecycle events, access grants, privileged actions, and policy exceptions MUST produce tamper-resistant audit records retained for durations specified in `policies/` and `controls/`. Access MUST be re-validated at risk-based intervals defined in `policies/` and revoked without undue delay once justification ends or material risk emerges.
- **Rationale:** Verifiable visibility and repeatable assurance enable rapid incident response, support **GDPR** accountability, and demonstrate sustained compliance across **ISO/IEC 27001**, **NIS2**, and **DORA**.
- **Implications:** Controls MUST establish concrete recertification frequencies, logging completeness criteria, retention rules, and revocation verification tests; processes MUST define operational response and evidence handling.
- **Scope:** Applies to all **human identities** (employees, contractors, third parties, administrators) and **non-human identities** (service accounts, APIs/tokens, automated workloads, AI agents).

---

## 5. Exception & Escalation Philosophy

- Exceptions to this Governance Model or downstream IAM policies MUST be rare, risk-assessed, documented, time-bound, and accompanied by compensating risk reduction measures.
- An exception MUST NOT be approved by the requesting business unit alone; approval authority is assigned to `[TBD: Exception Approval Authority]` with visibility to `[TBD: Risk / Compliance Function]` and `[TBD: Governance Body]` for material risk.
- Unresolved governance disputes, expired exceptions, or systemic control failures MUST escalate to `[TBD: Governance Body]`. Operational request and tracking steps are defined in `processes/`.

---

## 6. Review Cadence & Open Decisions Register

This model SHOULD be reviewed on `[TBD: Annual / Trigger-Based Cadence]` and MUST be re-evaluated following material organizational, regulatory, architectural, or threat-landscape changes.

### Open Decisions (`[TBD: ...]`)

| Placeholder | Location | Decision Needed | Owner |
| --- | --- | --- | --- |
| `[TBD: IAM Governance Owner]` | Document Control, Section 3 | Confirm accountable executive/owner role for IAM governance | `[TBD: Executive Sponsor]` |
| `[TBD: Governance Body]` | Document Control, Sections 3 & 5 | Name the formal approval and escalation committee/board | `[TBD: Executive Sponsor]` |
| `[TBD: Annual / Trigger-Based Cadence]` | Document Control, Section 6 | Confirm scheduled review frequency and trigger events | `[TBD: IAM Governance Owner]` |
| `[TBD: legal entities, subsidiaries, and customer/CIAM applicability]` | Section 1 | Confirm organizational perimeter (workforce-only vs. customer/CIAM, subsidiaries, M&A) | `[TBD: Governance Body]` |
| `[TBD: Business / System Owner Role]` | Section 3 | Map to organization's asset/data ownership taxonomy | `[TBD: IAM Governance Owner]` |
| `[TBD: Risk / Compliance Function]` | Sections 3 & 5 | Confirm 2nd Line oversight team/role | `[TBD: Governance Body]` |
| `[TBD: Internal Audit Function]` | Section 3 | Confirm 3rd Line independent assurance role | `[TBD: Governance Body]` |
| `[TBD: Exception Approval Authority]` | Section 5 | Define delegated authority tiers for risk-accepted exceptions | `[TBD: Governance Body]` |
| `[TBD: Executive Sponsor]` | Open Decisions Register | Identify sponsor resolving the remaining placeholders | `[TBD: Leadership]` |
