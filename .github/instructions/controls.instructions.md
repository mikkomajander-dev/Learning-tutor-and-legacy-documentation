---
applyTo: "controls/**"
---

# Tier 3: IAM Control Requirements (`controls/**`)

These rules stack on top of `.github/copilot-instructions.md` for all Tier 3 documents.

## Tone & Altitude

- Write measurable, auditable, pass/fail control requirements that verify compliance with Tier 2 policies.
- Keep requirements testable by internal audit, risk, or external assessors without referencing click-by-click UI instructions.

## Required Control Template (`IAM-CTL-XX`)

Structure every control requirement with these sections:

1. **ID & Title** — Unique `IAM-CTL-XX` identifier and control name.
2. **Traces to** — Mandatory parent link(s) to Tier 2 policies (e.g., `Traces to: IAM-POL-01`).
3. **Control Objective** — Clear, binary outcome statement (what passing looks like).
4. **Control Requirement** — Testable RFC 2119 statement with concrete thresholds (use `[TBD: threshold]` when unconfirmed).
5. **Expected Audit Evidence** — Specific artifacts, logs, configuration exports, or attestations proving effectiveness.
6. **Verification Method & Frequency** — How the control is tested (e.g., automated check, sampling, inspection) and cadence (`[TBD: frequency]` if unconfirmed).
7. **Regulatory Mapping** — Markdown table covering `ISO/IEC 27001`, `NIS2`, `DORA`, and `GDPR`. Insert `[TBD: verify clause/article]` instead of guessing exact numbers.

| Framework | Reference | Alignment Notes |
| --- | --- | --- |
| ISO/IEC 27001 | `[TBD: verify clause/article]` | Brief relevance note |
| NIS2 | `[TBD: verify clause/article]` | Brief relevance note |
| DORA | `[TBD: verify clause/article]` | Brief relevance note |
| GDPR | `[TBD: verify clause/article]` | Brief relevance note |

## PR Review Gate

Reject or flag any change under `controls/**` that contains:

- Missing or broken `Traces to: IAM-POL-XX` link.
- Untestable control wording or missing expected audit evidence.
- Missing verification method/frequency.
- Unverified or guessed regulatory clause/article numbers.
