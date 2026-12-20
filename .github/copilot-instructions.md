# IAM Governance Model — Repository Instructions

This repository houses an enterprise Identity and Access Management (IAM) Governance Model and its downstream documentation hierarchy.

## 1. Repository Purpose

Maintain a single, version-controlled source of truth for IAM governance using Docs-as-Code practices. Every document MUST stay strictly within its assigned tier so that foundational governance remains stable while policies, controls, and operational processes evolve independently.

## 2. Four-Tier Governance Hierarchy

| Tier | Directory | ID Prefix | Scope | Audience & Stability |
| --- | --- | --- | --- | --- |
| Tier 1 | `governance/` | `IAM-PRN-XX` | Governance model, mandate, governance bodies, and strategic principles | Board / executive leadership; technology-agnostic and stable |
| Tier 2 | `policies/` | `IAM-POL-XX` | Binding policy statements translating principles into mandatory organizational rules | Management & business owners; mandatory, vendor-neutral |
| Tier 3 | `controls/` | `IAM-CTL-XX` | Measurable, auditable control requirements, expected outcomes, evidence, and compliance mappings | Security, risk, audit, and system owners; testable |
| Tier 4 | `processes/` | `IAM-PRC-XX` | Operational workflows, triggers, inputs/outputs, and RACI responsibilities | Operational IAM & IT teams; step-by-step and adaptable |

### Separation of Concerns

- **Never leak lower-tier detail upward.** Do NOT place vendor names, product configurations, ticket workflows, or exact SLA hours inside `governance/`.
- Keep `policies/` focused on *what* is mandatory, `controls/` on *how compliance is verified*, and `processes/` on *who executes each step and when*.
- When an idea spans multiple tiers, split it into the appropriate tier artifacts and link them via IDs rather than combining them in one document.

### Reference & Legacy Boundaries

- **`references/` (Read-Only Peer Enterprise Policies):** Authoritative internal policies owned by other functions (e.g., Data Governance, Information Classification). Reference and inherit them by name/section; NEVER modify `references/` or duplicate their full rules verbatim.
- **`legacy/` (Read-Only Quarantined As-Is Baseline):** Historical IAM policies, instructions, controls, and processes. NEVER treat `legacy/` as authoritative target standards, NEVER imitate its wording, and NEVER modify files in `legacy/`. Use `/reconcile-legacy` to harvest durable org-specific facts and map reconciliation gaps.

## 3. Traceability Convention

- Assign every normative item a unique, zero-padded ID matching its tier prefix (`IAM-PRN-01`, `IAM-POL-01`, `IAM-CTL-01`, `IAM-PRC-01`).
- Every artifact in Tiers 2–4 MUST explicitly trace upward to at least one parent ID:
  - Policies trace to principles (e.g., `Traces to: IAM-PRN-01`).
  - Controls trace to policies (e.g., `Traces to: IAM-POL-01`).
  - Processes trace to controls and/or policies (e.g., `Traces to: IAM-CTL-01`).
- Flag orphaned items (missing upward trace) or broken ID references whenever reviewing or drafting documents.

## 4. Normative Language

Use RFC 2119 keywords in uppercase for binding requirements:

- `MUST` / `MUST NOT`: Absolute requirement or prohibition.
- `SHOULD` / `SHOULD NOT`: Strong recommendation; exceptions require documented justification.
- `MAY`: Truly optional behavior.

**Flag vague qualifiers.** Words such as *appropriate*, *regularly*, *timely*, *adequate*, *periodic*, or *reasonable* MUST be challenged unless they are explicitly defined in the same document or delegated to a lower tier (e.g., "at intervals defined in `policies/`").

## 5. Regulatory & Standards Alignment

Align the IAM Governance Model and downstream documentation with:

- **ISO/IEC 27001** (information security management and access control)
- **EU NIS2 Directive** (network and information security risk management)
- **EU DORA** (Digital Operational Resilience Act)
- **GDPR** (data protection, data minimization, least privilege, and accountability)

Rules for regulatory references:

- Reference these frameworks only as strategic governance drivers in Tier 1 (`governance/`); place specific clause or article mappings in Tier 3 (`controls/`).
- **Do not guess citations.** Never fabricate exact clause or article numbers (e.g., DORA Art. X, ISO 27001 Annex A.X.X). When verification is required, insert `[TBD: verify clause/article]`.

## 6. Authoring & AI Behavior Rules

- Write concisely, unambiguously, and in active voice. Prefer one testable statement per requirement.
- Use Markdown tables for matrices, mappings, and RACI definitions, and Mermaid diagrams for hierarchy, decision flows, or governance interactions.
- **Do not hallucinate organizational facts.** Never invent internal committee names, job titles, regulatory applicability, compliance deadlines, or IAM vendor/tooling names.
- When organization-specific context is missing, insert a clear placeholder — `[TBD: describe decision needed]` — and summarize open decisions at the end of your response.
- Do not modify files outside the tier requested unless explicitly asked to update cross-tier traceability links.
