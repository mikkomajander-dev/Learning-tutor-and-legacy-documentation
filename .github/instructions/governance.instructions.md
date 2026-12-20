---
applyTo: "governance/**"
---

# Tier 1: Governance Model & Principles (`governance/**`)

These rules stack on top of `.github/copilot-instructions.md` for all Tier 1 documents.

## Tone & Altitude

- Write for board and executive leadership: strategic, enduring, and technology-agnostic.
- Frame risk, resilience, and accountability outcomes rather than implementation mechanics.

## Required Principle Template (`IAM-PRN-XX`)

Structure every strategic principle with these sections:

1. **ID & Title** — Unique `IAM-PRN-XX` identifier and concise principle name.
2. **Statement** — One or two concise RFC 2119 statements defining the enduring stance.
3. **Rationale** — Business risk, operational resilience, and strategic regulatory drivers (ISO/IEC 27001, NIS2, DORA, GDPR at driver level only).
4. **Implications** — Governance and architectural consequences that downstream tiers MUST satisfy.
5. **Scope** — Explicitly address both **human identities** (employees, contractors, third parties) and **non-human identities** (service accounts, APIs, workloads, AI agents).

## Core Governance Model Sections

When drafting or restructuring the overarching IAM Governance Model, include:

- Mandate & Scope
- Identity Landscape (Human & Non-Human)
- Governance Bodies & Decision Rights (use `[TBD: Governance Body]` where unconfirmed)
- Strategic Principles (`IAM-PRN-XX` index)
- Exception & Escalation Philosophy
- Review Cadence

## PR Review Gate

Reject or flag any change under `governance/**` that introduces:

- Vendor, product, or platform names.
- Ticket workflows, step-by-step procedures, or exact SLA hours.
- Specific regulatory clause or article mappings (belong in `controls/`).
- Missing human vs. non-human identity scope on a principle.
