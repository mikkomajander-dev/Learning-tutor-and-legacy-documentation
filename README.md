# IAM Governance Model — Docs-as-Code & GitHub Copilot Lab

A hands-on workspace for building an enterprise Identity and Access Management (IAM) Governance Model while mastering advanced GitHub Copilot workflows across VS Code and GitHub.com.

## 4-Tier Governance Cascade

```mermaid
flowchart TD
    T1["Tier 1: Governance Model<br/>governance/ (IAM-PRN-XX)"] --> T2["Tier 2: Policies<br/>policies/ (IAM-POL-XX)"]
    T2 --> T3["Tier 3: Control Requirements<br/>controls/ (IAM-CTL-XX)"]
    T3 --> T4["Tier 4: Operational Processes<br/>processes/ (IAM-PRC-XX)"]
```

Each lower tier explicitly traces upward to its parent IDs (`Traces to: IAM-PRN-01`, etc.), keeping strategic principles clean and technology-agnostic while allowing controls and processes to evolve.

## Directory Structure

- [`governance/`](./governance/README.md) — Tier 1: Mandate, governance bodies, and strategic principles (`IAM-PRN-XX`)
- [`policies/`](./policies/README.md) — Tier 2: Binding policy statements (`IAM-POL-XX`)
- [`controls/`](./controls/README.md) — Tier 3: Measurable, auditable control requirements (`IAM-CTL-XX`)
- [`processes/`](./processes/README.md) — Tier 4: Operational workflows and RACI (`IAM-PRC-XX`)
- [`references/`](./references/README.md) — Read-only peer enterprise policies (Data Governance, Information Classification, etc.)
- [`legacy/`](./legacy/README.md) — Quarantined read-only as-is baseline of existing IAM documents
- [`.github/copilot-instructions.md`](./.github/copilot-instructions.md) — Always-on repository instructions for GitHub Copilot
- [`.github/instructions/`](./.github/instructions/) — Tier-specific path-scoped instructions (`applyTo:` globs) for VS Code and Copilot PR Review
- [`.github/skills/`](./.github/skills/) — Reusable `/slash` workflow skills (`SKILL.md`) for drafting, cascading, tracing, reconciling legacy docs, and triaging audit remarks
- [`.github/agents/`](./.github/agents/) — Specialized custom agents (`IAM Auditor` read-only vs. `IAM Architect` authoring)
- [`.github/ISSUE_TEMPLATE/`](./.github/ISSUE_TEMPLATE/) & [`.github/pull_request_template.md`](./.github/pull_request_template.md) — Structured GitHub.com Issue Forms and PR quality gate checklist
- [`COPILOT-PLAYBOOK.md`](./COPILOT-PLAYBOOK.md) — Day-to-day operating playbook, Copilot Space setup, and Gemini model pairing guide
- [`learning/`](./learning/README.md) — Framework development guide, regulator-ready audit remark & risk workflow, 10 copy-pasteable use cases, and the [offline interactive HTML presentation](./learning/presentation.html)
- [`tests/poisoned-drafts.md`](./tests/poisoned-drafts.md) — Manual regression test suite (`PD-01`–`PD-06`) for validating `.github/` Copilot rules and model upgrades

## Copilot Mastery Roadmap

| Status | Module | Copilot Capability | IAM Governance Deliverable |
| :---: | --- | --- | --- |
| [x] | **1. Foundation & Global Context** | `.github/copilot-instructions.md` + structured repo layout | 4-tier hierarchy, ID prefixes, RFC 2119 & anti-hallucination guardrails |
| [x] | **2. Tier-Specific Guardrails** | `.github/instructions/*.instructions.md` with `applyTo:` globs + PR review rules | Distinct authoring & review rules per tier without bloating global context |
| [x] | **3. Drafting & Traceability Workflows** | `.github/skills/*/SKILL.md` (Agent Skills `/slash` commands) + Chat modes + context anchoring | Reusable `/slash` skills for drafting, cascading, and tracing IDs + Tier 1 Governance Model draft |
| [x] | **4. Specialized Personas & Quality Gates** | `.github/agents/*.agent.md` | Custom agents: read-only IAM Auditor vs. IAM Architect |
| [x] | **5. Team Scale on GitHub.com** | Copilot Spaces, PR Review automation, Issue-to-PR Cloud Agent | Issue/PR templates, Space blueprint, and day-to-day operating playbook |
| [x] | **Bonus: Peer Policies & Legacy Reconciliation** | Read-only context quarantine + `/reconcile-legacy` skill | `references/`, `legacy/`, and 4R Legacy Reconciliation Matrix workflow |
