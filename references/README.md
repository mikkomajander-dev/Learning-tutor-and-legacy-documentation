# Peer Enterprise Policy References (Read-Only)

This folder stores concise summaries or approved Markdown copies of **peer enterprise policies** owned by other functions that IAM must adhere to and inherit (for example: *Enterprise Data Governance Policy*, *Information Classification Instruction*, *Third-Party Risk Policy*).

## Rules

- **Reference and inherit — never copy-paste.** Link to these policies by name/section from IAM tiers instead of duplicating full retention schedules, classification definitions, or external rules verbatim.
- **Strictly read-only for AI agents.** `IAM Architect` and other authoring workflows MUST NOT edit files in `references/`; update them only when the owning function publishes a new approved version.

## Summary Template for Adding a Peer Policy

- **Policy Name & Owner:** `[Name]` — owned by `[TBD: Owning Function]`
- **Effective Version / Date:** `[Version / Date]`
- **Exact Labels / Terminology IAM Must Reuse:** e.g., classification tiers or retention categories
- **Binding Constraints Relevant to IAM:** concise bullet list of IAM obligations (e.g., logging retention, access review triggers, third-party onboarding prerequisites)
