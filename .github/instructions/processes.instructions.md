---
applyTo: "processes/**"
---

# Tier 4: IAM Operational Processes (`processes/**`)

These rules stack on top of `.github/copilot-instructions.md` for all Tier 4 documents.

## Tone & Altitude

- Write clear, repeatable operational workflows showing *who* executes *what*, *when*, and with *which handoffs*.
- Reference Tier 3 controls for assurance targets; do not redefine policy authority or governance mandate here.

## Required Process Template (`IAM-PRC-XX`)

Structure every operational process with these sections:

1. **ID & Title** — Unique `IAM-PRC-XX` identifier and process name.
2. **Traces to** — Mandatory parent link(s) to Tier 3 controls and/or Tier 2 policies (e.g., `Traces to: IAM-CTL-01`).
3. **Trigger, Inputs, and Outputs** — Explicit start event, required inputs, and resulting outputs/records.
4. **Workflow Steps** — Numbered sequential steps accompanied by a compact Mermaid `flowchart LR` or `sequenceDiagram`.
5. **RACI Matrix** — Markdown table assigning `R`, `A`, `C`, `I` per activity row. Each row MUST have **exactly one** `A` (Accountable). Use `[TBD: Role]` if org roles are unconfirmed.
6. **SLAs & Escalation Path** — Operational target times and escalation trigger/target (use `[TBD: SLA]` unless supplied).

| Activity | `[TBD: Role 1]` | `[TBD: Role 2]` | `[TBD: Role 3]` |
| --- | :---: | :---: | :---: |
| Step description | R | A | I |

## PR Review Gate

Reject or flag any change under `processes/**` that contains:

- Missing or broken `Traces to: IAM-CTL-XX` (or `IAM-POL-XX`) link.
- Missing trigger, inputs, or outputs.
- Missing RACI matrix, or any RACI row with zero or multiple `A`s.
- Missing SLA or escalation path placeholders.
