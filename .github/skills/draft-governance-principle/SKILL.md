---
name: draft-governance-principle
description: Draft or refine a Tier 1 IAM Governance Principle (IAM-PRN-XX) following repository governance rules, RFC 2119 language, and human + non-human identity scope.
argument-hint: "[principle topic or IAM-PRN-XX]"
disable-model-invocation: true
---

# Draft or Refine a Tier 1 IAM Principle

Use this workflow to draft a new `IAM-PRN-XX` principle or refine an existing one inside the Tier 1 IAM Governance Model.

## Procedure

1. **Read authoritative context** before drafting:
   - [Repository instructions](../../copilot-instructions.md)
   - [Tier 1 governance instructions](../../instructions/governance.instructions.md)
   - [IAM Governance Model](../../../governance/01-iam-governance-model.md)
2. **Determine the target ID**:
   - If the user passed an existing ID (e.g., `IAM-PRN-05`), refine that principle in place.
   - If the user passed a topic, inspect all existing `IAM-PRN-XX` IDs in `governance/01-iam-governance-model.md` and assign the next sequential zero-padded ID.
3. **Draft all five required sections**:
   - **ID & Title**
   - **Statement** (1–2 concise uppercase RFC 2119 statements)
   - **Rationale** (business risk, operational resilience, and strategic regulatory drivers only — ISO/IEC 27001, NIS2, DORA, GDPR)
   - **Implications** (governance and architectural consequences for downstream tiers)
   - **Scope** (explicitly address both **human identities** and **non-human identities**)
4. **Run the pre-output quality gate**:
   - Zero vendor, product, or platform names.
   - Zero operational workflows, ticketing steps, or exact SLA hours.
   - Zero clause- or article-level regulatory numbers.
   - Zero unchallenged vague qualifiers (*appropriate*, *regularly*, *timely*, *adequate*, *periodic*, *reasonable*); delegate thresholds and intervals explicitly to `policies/` or `controls/`.
   - Insert `[TBD: describe decision needed]` for any unconfirmed organizational fact.
5. **Confirm before editing**:
   - Present the complete draft and list any open `[TBD: ...]` decisions.
   - Do **not** modify `governance/01-iam-governance-model.md` until the user confirms, unless the user explicitly asked to apply the edit immediately.
