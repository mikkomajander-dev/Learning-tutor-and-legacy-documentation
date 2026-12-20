# GitHub Copilot Operating Playbook — IAM Governance Model

A concise day-to-day reference for running this 4-tier IAM Governance Model efficiently across **VS Code** and **GitHub.com**.

## 1. The Customization Stack at a Glance

| Layer | Repository Location | Purpose | Where It Activates |
| --- | --- | --- | --- |
| **Global Instructions** | `.github/copilot-instructions.md` | Always-on rules: 4-tier hierarchy, ID prefixes, RFC 2119, regulatory anchors, `references/` & `legacy/` boundaries, `[TBD: ...]` | VS Code Chat/Agent, Copilot PR Review, Cloud Agent |
| **Path-Scoped Instructions** | `.github/instructions/*.instructions.md` | Tier-specific templates & PR gates via `applyTo:` globs (stacks with global rules) | VS Code Chat/Agent, Copilot PR Review, Cloud Agent |
| **Agent Skills (`/slash`)** | `.github/skills/*/SKILL.md` | Repeatable workflows (`/draft-governance-principle`, `/cascade-principle`, `/trace-audit`, `/reconcile-legacy`, `/triage-audit-remark`) | VS Code Chat (Copilot harness), Copilot CLI, Cloud Agent |
| **Custom Agents** | `.github/agents/*.agent.md` | Role-scoped personas with least-privilege `tools:` (`IAM Auditor` read-only vs. `IAM Architect`) | VS Code Agent dropdown, Copilot Cloud Agent |
| **Collaboration Templates** | `.github/ISSUE_TEMPLATE/`, `.github/pull_request_template.md` | Structured work intake for teammates / Cloud Agent + PR quality gate checklist | GitHub.com Issues & Pull Requests |
| **Copilot Space** | Configured on `github.com/copilot/spaces` | Shared, grounded Q&A hub for stakeholders without needing VS Code | GitHub.com Web (and IDE Spaces integration) |

> **Why `.github/skills/` instead of `.github/prompts/`?** VS Code deprecated Local-harness `*.prompt.md` files (removal Feb 2027) in favor of Agent Skills (`SKILL.md`), which work natively in the Copilot harness and across Copilot CLI and Cloud Agent.

---

## 2. The Day-to-Day IAM Governance Loop (VS Code)

```mermaid
flowchart LR
    D["1. Draft<br/>/skills or IAM Architect"] --> A["2. Red-Team<br/>IAM Auditor (read-only)"]
    A --> R["3. Remediate<br/>IAM Architect + action verb"]
    R --> T["4. Verify<br/>/trace-audit"]
    T --> P["5. Pull Request<br/>Copilot + Human Review"]
```

### Practical Habits That Save Hours

- **Pick the right chat mode:** Use **Ask** for exploration/critiques, **Plan** before large multi-file cascades, and **Agent** only when you want edits written.
- **Prevent persona bleed when switching agents:** If you switch from `IAM Auditor` to `IAM Architect` in the *same* chat thread, always include an explicit action verb (e.g., *"Propose a Change Plan to fix `AUD-04` and `AUD-06` in `governance/01-iam-governance-model.md`"*). For maximum isolation, start a **fresh chat** and paste only the approved finding rows.
- **Verify loaded rules:** Expand the **"Completed X steps..."** / **"Used X references"** accordion in Copilot Chat to confirm the right `.instructions.md` fired.
- **Defer cross-tier gaps intentionally:** When stabilizing Tier 1, don't generate 18 downstream files at once—open structured GitHub Issues using [`.github/ISSUE_TEMPLATE/cascade-principle.yml`](./.github/ISSUE_TEMPLATE/cascade-principle.yml) and tackle one vertical slice at a time.

---

## 3. Creating Your "IAM Governance Coach" Copilot Space (GitHub.com)

1. Go to [github.com/copilot/spaces](https://github.com/copilot/spaces) and click **Create space**.
2. Name it **`IAM Governance Coach`** (owned by you for practice, or by your GitHub Organization at work).
3. Attach this repository (or specifically `governance/`, `policies/`, `controls/`, `processes/`, and `README.md`).
4. Paste the block below into the Space's **Instructions** field:

```text
You are the IAM Governance Coach for this organization's 4-tier IAM Governance Model.
Answer questions strictly using the attached repository documents.

Rules:
1. Always cite exact document paths and IDs (IAM-PRN-XX, IAM-POL-XX, IAM-CTL-XX, IAM-PRC-XX) when answering.
2. Clearly distinguish between approved/drafted requirements and items that are still [TBD: ...] or [Gap].
3. Never invent internal committee names, SLA targets, IAM vendor platforms, or exact ISO/IEC 27001, NIS2, DORA, or GDPR clause/article numbers.
4. Keep answers concise and stakeholder-friendly. If a question asks about operational steps that do not yet exist in processes/, say so plainly and recommend opening a Governance Change or Cascade Principle issue.
5. Respect tier separation: summarize Tier 1 principles for executives, and point auditors/teams to Tiers 2-4 when present.
```

5. Share the Space with governance stakeholders, business owners, and auditors so they can self-serve grounded answers that stay current as PRs merge.

---

## 4. Automated PR Review & Issue-to-PR Cloud Agent (GitHub.com)

- **Delegate backlog items to Copilot Cloud Agent:**
  1. Open **Issues → New issue** and choose **Cascade IAM Principle (Tiers 2–4)** or **IAM Governance Change / Audit Remediation**.
  2. Fill in confirmed org facts (or explicitly state *"leave as `[TBD: ...]`"*).
  3. On Copilot plans with Cloud Agent enabled, assign the Issue to **Copilot** (optionally selecting **`IAM Architect`**) to generate a draft Pull Request following all repository rules automatically.
- **Enforce automated PR review:**
  - On every Pull Request touching `governance/`, `policies/`, `controls/`, or `processes/`, request **Copilot** as a reviewer (or enable automatic Copilot Code Review in repository/org rulesets).
  - Copilot automatically evaluates the diff against `.github/copilot-instructions.md` **and** the matching path-scoped `.github/instructions/*.instructions.md` rules before human sign-off.
  - Pair automated review with the [PR checklist](./.github/pull_request_template.md) and required human approval for `governance/` and `policies/`.

---

## 5. Pairing Gemini Models Inside GitHub Copilot

When using company-enabled **Gemini** models through GitHub Copilot (no API keys needed on Copilot Business/Enterprise; optional BYOK in VS Code for personal experimentation):

| Task Type | Recommended Gemini Model Tier | Why |
| --- | --- | --- |
| Quick edits, Markdown tables, Mermaid diagrams, PR summaries | Fast / Flash-class Gemini model | Low latency and cost for structured formatting |
| `/draft-governance-principle`, `/cascade-principle` | Balanced or Reasoning Gemini model | Strong adherence to multi-file templates and ID lineage |
| `IAM Auditor` red-teaming, `/trace-audit`, regulatory blind-spot review | Deep-reasoning Gemini model | Better cross-tier synthesis and catching subtle semantic ambiguity |

*(Tip: We intentionally left `model:` unset in `.github/agents/*.agent.md` for portability. At work, you can optionally pin specific org-approved Gemini model IDs via VS Code's autocomplete inside `.agent.md` frontmatter.)*

---

## Deeper Learning

- [Developing and Maintaining the Framework](./learning/01-developing-and-maintaining-the-framework.md) — Phases 0–4 rollout, ongoing maintenance cadence, and tuning Copilot customizations safely
- [Day-to-Day Use Case Examples](./learning/02-use-case-examples.md) — 10 copy-pasteable recipes across VS Code and GitHub.com
- [Audit Remark & Risk Triage Workflow](./learning/03-audit-remark-and-risk-workflow.md) — Regulator-ready process for validity assessment, lowest-tier remediation, evidence gathering, and onsite inspections
