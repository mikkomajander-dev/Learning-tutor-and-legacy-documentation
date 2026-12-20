---
name: cascade-principle
description: Cascade a Tier 1 IAM principle (IAM-PRN-XX) downward into linked Tier 2 policy, Tier 3 control requirement, and Tier 4 operational process drafts with full upward traceability.
argument-hint: "[IAM-PRN-XX]"
disable-model-invocation: true
---

# Cascade a Tier 1 Principle Across All Four Tiers

Use this workflow to turn a single strategic principle into a traceable vertical slice spanning `policies/`, `controls/`, and `processes/`.

## Procedure

1. **Locate the source principle**:
   - Read [IAM Governance Model](../../../governance/01-iam-governance-model.md) and locate the requested `IAM-PRN-XX`.
   - If the ID is missing or not found, stop and list the available `IAM-PRN-XX` IDs for the user to choose from.
2. **Read tier-specific rules and scan existing IDs**:
   - [Repository instructions](../../copilot-instructions.md)
   - [Tier 2 policies instructions](../../instructions/policies.instructions.md)
   - [Tier 3 controls instructions](../../instructions/controls.instructions.md)
   - [Tier 4 processes instructions](../../instructions/processes.instructions.md)
   - Scan `policies/`, `controls/`, and `processes/` for existing `IAM-POL-XX`, `IAM-CTL-XX`, and `IAM-PRC-XX` IDs and assign the next sequential zero-padded IDs in each tier.
3. **Output the Cascade Blueprint table first**:
   - Show the exact lineage (`IAM-PRN-XX` -> `IAM-POL-XX` -> `IAM-CTL-XX` -> `IAM-PRC-XX`), proposed target filenames, and key `[TBD: ...]` decisions.
4. **Draft each downstream artifact strictly against its tier template**:
   - **Tier 2 (`policies/`)**: Mandatory `Traces to: IAM-PRN-XX`, human + non-human/third-party scope, atomic RFC 2119 policy statements, accountable owner placeholder, exception/waiver rule.
   - **Tier 3 (`controls/`)**: Mandatory `Traces to: IAM-POL-XX`, binary control objective, testable requirement with thresholds (or `[TBD: threshold]`), expected audit evidence, verification method/frequency, and ISO/IEC 27001 / NIS2 / DORA / GDPR mapping table using `[TBD: verify clause/article]`.
   - **Tier 4 (`processes/`)**: Mandatory `Traces to: IAM-CTL-XX`, trigger/inputs/outputs, numbered workflow steps with a Mermaid `flowchart LR` or `sequenceDiagram`, RACI matrix with **exactly one `A` per row**, and SLA/escalation placeholders.
5. **Confirm before writing files**:
   - Present the blueprint, drafts, and aggregated open `[TBD: ...]` decisions.
   - Ask for user confirmation before creating or editing any files unless the user explicitly requested writing files directly.
