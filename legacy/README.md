# Legacy IAM Documentation Quarantine (Read-Only Baseline)

This folder holds exported Markdown or text versions of **existing (as-is)** IAM policies, instructions, controls, and processes for reconciliation against the target 4-tier IAM Governance Model.

## Rules

- **As-is historical baseline ONLY — NOT target standards.** Never drop legacy documents directly into `governance/`, `policies/`, `controls/`, or `processes/`.
- **Do not imitate legacy wording.** Copilot agents MUST NOT copy outdated phrasing, weak qualifiers, or mixed-tier structure from `legacy/` into target artifacts.
- **Strictly read-only for AI agents.** Never edit files in `legacy/`.

## How to Reconcile

Run **`/reconcile-legacy`** in VS Code Copilot Chat (or `/reconcile-legacy keepers-only` first) to:
1. Harvest durable org-specific facts (committees, roles, scope, commitments) for Tier 1.
2. Classify every legacy rule into the **4R Disposition Model**:
   - **Retain & Re-tier** — Good org-specific rule; move to the right tier with `Traces to:` ID.
   - **Refactor / Upgrade** — Right intent; rewrite into the target tier template.
   - **Retire / Deprecate** — Outdated, redundant, or conflicts with Tier 1 principles.
   - **Net-New Gap** — Required by Tier 1 principles but missing from `legacy/`.
