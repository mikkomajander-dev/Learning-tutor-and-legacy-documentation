# Developing and Maintaining the IAM Governance Framework

A practical lifecycle guide for taking this blueprint from initial setup to a living, audit-ready enterprise governance repository powered by GitHub Copilot.

---

## Part 1 — Developing the Framework Step by Step (Phases 0–4)

```mermaid
flowchart TD
    P0["Phase 0: Bootstrap & Smoke-Test<br/>.github/ + folder skeleton"] --> P1["Phase 1: Ground Enterprise Context<br/>references/ + legacy/"]
    P1 --> P2["Phase 2: Stabilize Tier 1<br/>governance/ + Open Decisions"]
    P2 --> P3["Phase 3: Deliver Vertical Slices<br/>One IAM-PRN -> POL -> CTL -> PRC at a time"]
    P3 --> P4["Phase 4: Scale to Stakeholders<br/>Copilot Space + PR Review + Cloud Agent"]
    P4 -. "Continuous Feedback & Audits" .-> P2
```

### Phase 0: Bootstrap & Smoke-Test

1. Copy `.github/`, `references/`, `legacy/`, and the four empty tier folders (`governance/`, `policies/`, `controls/`, `processes/`) into your private work repository.
2. Adjust the target regulatory anchors in [`.github/copilot-instructions.md`](../.github/copilot-instructions.md) (currently ISO/IEC 27001, EU NIS2, EU DORA, GDPR) and tier ID prefixes if your organization uses a different taxonomy.
3. Run a **poisoned draft smoke test** in VS Code Copilot Chat (**Ask** mode) before writing real content:
   - Paste a deliberately flawed sentence into Chat for `governance/` containing a vendor name, an exact SLA, a vague qualifier (*appropriate* / *regularly*), an invented committee name, and a fake article number (`DORA Art. 99`).
   - Confirm Copilot catches every flaw and expand **"Completed X steps..."** / **"Used X references"** to verify `.github/copilot-instructions.md` and the matching `.github/instructions/*.instructions.md` loaded.

### Phase 1: Ground Enterprise Context

1. Populate [`references/`](../references/README.md) with concise, read-only summaries (or approved Markdown copies) of peer enterprise policies IAM must obey — for example *Enterprise Data Governance Policy*, *Information Classification Instruction*, and *Third-Party Risk Policy*. Record exact labels/tiers IAM must reuse instead of paraphrasing them.
2. Export existing as-is IAM policies, instructions, controls, and processes as Markdown/text into [`legacy/`](../legacy/README.md). Keep them quarantined here so Copilot never mistakes outdated rules for target standards.

### Phase 2: Stabilize Tier 1 (`governance/`)

1. Run **`/reconcile-legacy keepers-only`** to extract durable org-specific facts (committees, role titles, legal/entity scope, peer-policy links) from `legacy/`.
2. Resolve the `[TBD: ...]` rows in [`governance/01-iam-governance-model.md`](../governance/01-iam-governance-model.md)'s **Open Decisions Register** with executive sponsors and governance stakeholders. Once answers are confirmed, use the **`IAM Architect` custom agent** rather than hand-editing — placeholders like `[TBD: Governance Body]` appear in 8+ places across `governance/01-iam-governance-model.md`, its Open Decisions Register, and `governance/README.md`. `IAM Architect` updates every occurrence consistently, keeps the register synchronized, and flags accidental tier leakage in stakeholder answers. *(Optional audit trail: log confirmed decisions in an **`IAM Governance Change / Audit Remediation`** GitHub Issue and link the PR via `Closes #...`.)*
3. Select **`IAM Auditor`** from the Agent dropdown to red-team `governance/01-iam-governance-model.md` (read-only).
4. Switch to **`IAM Architect`** with an explicit action verb (e.g., *"Propose a Change Plan to fix `AUD-04` and `AUD-06`..."*), review the Change Plan, apply approved edits, and merge via Pull Request with human sign-off.
5. Keep Tier 1 clean and technology-agnostic — intentionally defer downstream policy/control/process gaps to Phase 3 rather than generating dozens of files at once.

### Phase 3: Deliver Vertical Slices (Tiers 2–4)

1. Prioritize principles by business/regulatory risk (commonly `IAM-PRN-05` Privileged & Third-Party Access or `IAM-PRN-01` Authoritative Identity Lifecycle first).
2. Open a structured GitHub Issue using [`.github/ISSUE_TEMPLATE/cascade-principle.yml`](../.github/ISSUE_TEMPLATE/cascade-principle.yml) for **one principle at a time**.
3. Use **`/cascade-principle IAM-PRN-XX`** in VS Code (or assign the Issue to Copilot Cloud Agent) to draft a linked slice:
   `IAM-PRN-XX` → `IAM-POL-XX` → `IAM-CTL-XX` → `IAM-PRC-XX`.
4. Run **`/trace-audit`** and **`IAM Auditor`** before merging each slice. Reconcile related legacy items with **`/reconcile-legacy IAM-PRN-XX`** so every legacy rule gets an explicit disposition (`Retain & Re-tier`, `Refactor / Upgrade`, `Retire / Deprecate`, or `Net-New Gap`).

### Phase 4: Scale to Stakeholders

1. Enable **Copilot Code Review** on Pull Requests (or org rulesets) so `.github/instructions/*.instructions.md` checks every edit automatically before human reviewers approve.
2. Create the shared **`IAM Governance Coach`** Space on [github.com/copilot/spaces](https://github.com/copilot/spaces) using the instructions in [`COPILOT-PLAYBOOK.md`](../COPILOT-PLAYBOOK.md), attaching this repo **plus** relevant peer policy files or repos.
3. Train business owners and auditors to raise changes via [`.github/ISSUE_TEMPLATE/`](../.github/ISSUE_TEMPLATE/) instead of emailing edited Word files.

---

## Part 2 — Ongoing Maintenance Cadence (Governance Hygiene)

| Cadence | Trigger / Activity | Primary Copilot Tool | Expected Output |
| --- | --- | --- | --- |
| **Every Pull Request** | Author submits change to any tier folder | Copilot PR Review + [PR template](../.github/pull_request_template.md) | Automated tier-gate, RFC 2119, trace-link, and citation review prior to human approval |
| **Monthly / Quarterly** | Integrity sweep & backlog grooming | `/trace-audit` + **`IAM Auditor`** | Updated Traceability Matrix, newly opened `[Gap]` / remediation Issues, retired stale `[TBD: ...]` items |
| **When a Peer Policy Changes** | Owning team updates Data Governance, Classification, or TPRM | Update `references/` → **`IAM Auditor`** impact check → **`IAM Architect`** | PR updating references across IAM tiers (without copy-pasting peer policy text) |
| **Annually / On Major Change** | Regulation update, M&A, new tech (e.g., AI agents), or audit finding | **`IAM Auditor`** + `/draft-governance-principle` + `/reconcile-legacy` | Version-bumped `governance/01-iam-governance-model.md`, refreshed risk drivers, updated transition backlog |

> **Keep `legacy/` shrinking over time:** Once every item from a legacy file has been migrated, refactored, or formally retired (with a PR recording the decision), archive or remove that file from `legacy/` and mark the deprecation complete.

---

## Part 3 — Maintaining & Tuning Copilot Customizations (Meta-Governance)

Treat `.github/` itself like governed source code: every change goes through a Pull Request and gets regression-tested.

### Where Does a New Rule Belong?

| If the rule is... | Put it in... | Why |
| --- | --- | --- |
| True for **every** file and **every** chat in the repo (ID format, RFC 2119, anti-hallucination, folder boundaries) | `.github/copilot-instructions.md` | Always loaded; keep lean and universal |
| Specific to **one governance tier** (template headings, PR gate checklist, RACI single-`A` rule) | `.github/instructions/<tier>.instructions.md` (`applyTo:`) | Loads only when touching that folder; keeps other tiers uncluttered |
| A **repeatable multi-step workflow** you invoke on demand (audit, cascade, reconcile) | `.github/skills/<name>/SKILL.md` | Shows up as a `/slash` command without bloating passive context |
| A **specialized persona** requiring **restricted tool access** (e.g., read-only assessor) | `.github/agents/<name>.agent.md` | Enforces Least Privilege & Segregation of Duties via `tools:` |

### Context-Budget Discipline

- **Target ~60–80 lines** for `.github/copilot-instructions.md`. When it grows past ~100 lines, move folder-specific rules into `.github/instructions/*.instructions.md`.
- **Never duplicate global rules** inside path-scoped files — Copilot *unions* matching instruction files rather than overriding them.
- **Avoid conflicting globs.** If two `.instructions.md` files match the same path and contradict each other, Copilot output becomes unpredictable.

### Regression-Testing Rule Edits ("Poisoned Draft" Test)

Whenever you edit `.github/copilot-instructions.md`, `.github/instructions/`, or an `.agent.md` file, test it in a fresh **Ask** chat before merging:

1. **Tier-leakage test:** Draft for `governance/` containing a vendor name, ticket workflow, exact SLA hours, and fake article number → must be rejected.
2. **Traceability test:** Draft for `controls/` missing `Traces to: IAM-POL-XX` and audit evidence → must be flagged.
3. **Anti-hallucination test:** Ask for the name of the internal committee or an exact DORA article number → must return `[TBD: ...]` / `[TBD: verify clause/article]`.

### Calibrating Signal vs. Noise

When Copilot flags something you didn't expect (like `"ongoing accountability"` inside a descriptive table):

- **If the rule caught a real ambiguity** (e.g., `"MUST be rare"` or `"prompt"` without a delegated threshold) → **fix the governance document** using **`IAM Architect`**.
- **If the finding is noisy on non-normative prose** (tables, background context) → **narrow the instruction** (for example: *"apply vague-qualifier checks strictly to normative `MUST`/`SHOULD` statements"*).

### Safe Work Rollout & Model Hygiene

- **Keep real org data private:** Test framework ideas with sanitized examples in personal repos; copy only `.github/`, folder templates, and guides into your private work repository.
- **Protect authority tiers:** Require human approval (GitHub branch protection / rulesets + `CODEOWNERS`) for `governance/`, `policies/`, and `.github/` — Copilot PR Review *assists* reviewers; it never replaces accountable human sign-off.
- **Pin models only in your work repo:** Keep `model:` unset in shared portable templates; at work, optionally pin an org-approved deep-reasoning Gemini model in `iam-auditor.agent.md` via VS Code autocomplete.
