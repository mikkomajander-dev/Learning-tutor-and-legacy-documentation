---
name: triage-audit-remark
description: Triage an internal/external audit remark, onsite inspection observation, or risk finding strictly read-only to assess validity, identify the lowest appropriate tier, list defensible evidence needed, and propose either a Management Rebuttal or remediation scope.
argument-hint: "[paste audit remark or risk finding]"
disable-model-invocation: true
---

# Audit Remark & Risk Triage (Read-Only)

Use this workflow to assess **validity, root-cause tier, and evidence requirements** before making any edit to the 4-tier IAM Governance Model.

## Constraints

- **Strictly read-only.** Do NOT create, edit, or delete any file.
- Apply **Fix at the Lowest Appropriate Tier (Prevent Upward Bloat):** never recommend editing Tier 1 (`governance/`) for an operational, tooling, or evidence failure.
- Base every citation strictly on repository files actually read; never invent internal policies, owners, SLAs, or ISO/IEC 27001 / NIS2 / DORA / GDPR clause numbers.

## Procedure

1. **Read authoritative context**:
   - [Repository instructions](../../copilot-instructions.md)
   - Matching instruction files under [`.github/instructions/`](../../instructions/)
   - [Audit Remark & Risk Workflow](../../../learning/03-audit-remark-and-risk-workflow.md)
   - Relevant files in `governance/`, `policies/`, `controls/`, `processes/`, `references/`, and `legacy/`.
2. **Choose diagnostic direction**:
   - Concrete operational defect → start at **Tier 4 (`processes/`)** and walk **upward**.
   - Strategic or mandate gap → start at **Tier 1 (`governance/`)** and walk **downward**.
3. **Output exactly five structured sections**:
   1. **Triage Verdict** — Exactly one of:
      - `Not Valid — Already Covered`
      - `Not Valid — Out of Scope / Misinterpreted`
      - `Valid — Operating / Evidence Gap`
      - `Partially Valid — Ambiguity / Clarity Gap`
      - `Valid — Design Gap`
   2. **Evidence & Repository Citations** — Exact file paths, line numbers, and IDs (`IAM-PRN` / `IAM-POL` / `IAM-CTL` / `IAM-PRC`, plus `references/` or `legacy/` if relevant) that satisfy, partially cover, or miss the remark.
   3. **Lowest Appropriate Tier Analysis** — Name the lowest tier(s) (or peer policy owner) that must change, explain why higher tiers should stay untouched, and note any **systemic check** needed across sibling systems or human/non-human/third-party identities.
   4. **Defensible Evidence Checklist (Audit & Onsite Inspection)** — Concrete artifacts needed to prove closure or support a rebuttal (covering relevance, full population/period, tamper-resistance/timestamp, and traceability). Flag any `[TBD: verify clause/article]` items requiring Legal/Compliance confirmation.
   5. **Recommended Next Action** — Either:
      - A concise, evidence-backed **Management Response / Rebuttal** draft (if Not Valid), **or**
      - A minimal **Remediation Scope** ready for an `IAM Governance Change / Audit Remediation` GitHub Issue and `IAM Architect` Change Plan (if Valid / Partially Valid).
