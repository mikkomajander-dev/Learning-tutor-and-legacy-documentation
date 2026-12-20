---
name: trace-audit
description: Audit cross-tier traceability across governance/, policies/, controls/, and processes/ to generate a traceability matrix and detect orphaned items, broken IDs, vague qualifiers, and tier leakage.
argument-hint: "[optional folder or IAM-PRN-XX]"
disable-model-invocation: false
---

# Cross-Tier Traceability & Integrity Audit

Use this workflow to audit alignment across the four-tier IAM governance hierarchy.

## Constraints

- **Strictly read-only.** Do NOT create, edit, or delete any file during this audit.
- Report findings only from files actually present in the repository; do not invent missing artifacts.

## Procedure

1. **Read repository rules**:
   - [Repository instructions](../../copilot-instructions.md)
   - Instruction files under [`.github/instructions/`](../../instructions/)
2. **Scan target scope**:
   - If the user supplied a folder or `IAM-PRN-XX`, focus on that slice plus any upstream/downstream links.
   - Otherwise, scan all Markdown files under `governance/`, `policies/`, `controls/`, and `processes/` (excluding template-only descriptions in tier `README.md` files unless normative items exist there).
3. **Collect identifiers and trace links**:
   - Extract every defined `IAM-PRN-XX`, `IAM-POL-XX`, `IAM-CTL-XX`, and `IAM-PRC-XX` ID and its source file.
   - Extract every `Traces to:` reference and validate that the referenced parent ID exists in the expected upstream tier.
4. **Produce exactly three output sections**:
   1. **Cross-Tier Traceability Matrix** — Markdown table with columns `Tier 1 (IAM-PRN)` | `Tier 2 (IAM-POL)` | `Tier 3 (IAM-CTL)` | `Tier 4 (IAM-PRC)` | `Status`. Mark missing downstream artifacts as `[Gap]`.
   2. **Compliance & Integrity Findings** — Markdown table (`Severity` | `Location` | `Issue Type` | `Detail` | `Recommended Action`) flagging:
      - Orphaned items (missing `Traces to:` in Tiers 2–4)
      - Broken parent ID references
      - Duplicate IDs
      - Tier leakage (vendor names, SLAs, workflows, or clause numbers in higher tiers)
      - Unchallenged vague qualifiers (*appropriate*, *regularly*, *timely*, *adequate*, *periodic*, *reasonable*)
      - Potentially guessed/unverified regulatory clause or article numbers
   3. **Open `[TBD: ...]` Register** — Aggregated list of all `[TBD: ...]` placeholders with their file paths.
