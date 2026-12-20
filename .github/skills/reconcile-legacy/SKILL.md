---
name: reconcile-legacy
description: Reconcile quarantined as-is IAM documents in legacy/ against the target Tier 1 IAM Governance Model and peer enterprise policies in references/ to harvest org-specific keepers and produce a 4R Legacy Reconciliation Matrix.
argument-hint: "[optional legacy file, IAM-PRN-XX, or 'keepers-only']"
disable-model-invocation: true
---

# Reconcile Legacy IAM Documentation (Target-First, Legacy-Reconciled)

Use this workflow to bridge existing as-is IAM documentation in `legacy/` to the clean target-state 4-tier IAM Governance Model without importing legacy flaws or losing durable org-specific facts.

## Constraints

- **Strictly read-only.** Do NOT create, edit, or delete any file during reconciliation.
- **Treat `legacy/` as an as-is baseline ONLY** — never imitate legacy phrasing, treat legacy as authoritative over `governance/`, or copy tool/workflow clutter upward into Tier 1.
- **Treat `references/` as authoritative peer enterprise constraints** — flag where legacy or target artifacts must reference/inherit them instead of duplicating rules.
- Never fabricate internal committee names, SLA targets, vendor products, or exact ISO/IEC 27001, NIS2, DORA, or GDPR clause/article numbers.

## Procedure

1. **Read authoritative context**:
   - [Repository instructions](../../copilot-instructions.md)
   - [IAM Governance Model](../../../governance/01-iam-governance-model.md)
   - All content files under [`legacy/`](../../../legacy/) (ignore `legacy/README.md`).
   - Any content files under [`references/`](../../../references/) (ignore `references/README.md`).
2. **Handle empty baseline cleanly**:
   - If no content files exist under `legacy/` yet, stop immediately and explain how to place a sanitized Markdown or text export of an existing IAM policy/instruction in `legacy/` before re-running `/reconcile-legacy`.
3. **Apply optional scope filter**:
   - If a specific file or `IAM-PRN-XX` was supplied, focus on that slice.
   - If `keepers-only` was supplied, output **Section 1 only**.
4. **Produce structured output**:
   1. **Org-Specific Keepers to Harvest** — Markdown table (`Legacy Source` | `Durable Org-Specific Fact / Keeper` | `Resolves [TBD: ...] or Target Tier` | `Recommended Action`). Isolate real committees, roles, legal/entity scope, peer-policy links, and non-negotiable commitments while stripping outdated tool steps and weak phrasing.
   2. **4R Legacy Reconciliation Matrix** — Markdown table (`Legacy Source & Rule` | `Target Principle (IAM-PRN)` | `Disposition` | `Target Tier` | `Peer Policy Check (references/)` | `Rationale & Next Step`). Classify every item as:
      - `Retain & Re-tier`
      - `Refactor / Upgrade`
      - `Retire / Deprecate`
      - `Net-New Gap`
      - Explicitly check **all** Tier 1 principles (`IAM-PRN-01`–`IAM-PRN-06`, or any added in `governance/`) so missing areas appear as `Net-New Gap`.
   3. **Prioritized Transition Backlog** — List recommended GitHub Issues (`IAM Governance Change` or `Cascade IAM Principle`) ordered by audit/regulatory risk (e.g., DORA/NIS2 third-party and privileged access, non-human identities, GDPR minimization/retention).
