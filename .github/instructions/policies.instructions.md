---
applyTo: "policies/**"
---

# Tier 2: IAM Policies (`policies/**`)

These rules stack on top of `.github/copilot-instructions.md` for all Tier 2 documents.

## Tone & Altitude

- Write binding, vendor-neutral organizational rules translating Tier 1 principles into mandatory policy obligations.
- Focus on *what* is required and *who* is accountable, never *which tool* executes it.

## Required Policy Template (`IAM-POL-XX`)

Structure every policy artifact with these sections:

1. **ID & Title** — Unique `IAM-POL-XX` identifier and policy name.
2. **Traces to** — Mandatory parent link(s) to Tier 1 principles (e.g., `Traces to: IAM-PRN-01`).
3. **Scope & Applicability** — Explicitly cover human identities, non-human identities, internal teams, and third-party/ICT providers as applicable.
4. **Mandatory Policy Statements** — Atomic RFC 2119 requirements (`MUST`, `MUST NOT`, `SHOULD`); one rule per bullet or numbered item.
5. **Accountable Owner** — Named role responsible for policy upkeep (use `[TBD: Policy Owner Role]` if unconfirmed).
6. **Exceptions & Waivers** — Time-bound, documented, risk-accepted approval rule (delegate operational workflow steps to `processes/`).

## PR Review Gate

Reject or flag any change under `policies/**` that contains:

- Missing or broken `Traces to: IAM-PRN-XX` link.
- Unchallenged vague qualifiers without a defined threshold or explicit delegation to `controls/`.
- Tool-specific configurations, click-paths, or operational ticket steps.
- Missing accountable owner or missing exception/waiver rule.
