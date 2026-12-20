# Day-to-Day Use Case Examples (Copy-Paste Recipes)

Practical recipes showing **which Copilot surface, agent, skill, and prompt** to use for the ten most common tasks (starting with the end-to-end Tier-1-First Sprint) in this IAM Governance repository.

## Quick Selector Table

| What I Want to Do | Surface & Mode | Skill / Agent | Suggested Gemini Tier |
| --- | --- | --- | --- |
| **0. Establish Tier 1 first (Start Here)** | VS Code + GitHub PR | `/reconcile-legacy` → `IAM Architect` → `IAM Auditor` | Deep Reasoning |
| 1. Draft a new Tier 1 principle | VS Code — Plan / Ask | `/draft-governance-principle` | Balanced / Reasoning |
| 2. Red-team before steering group | VS Code — Chat | `IAM Auditor` → `IAM Architect` | Deep Reasoning |
| 3. Build a Tier 2–4 vertical slice | VS Code — Plan / Ask | `/cascade-principle` | Balanced / Reasoning |
| 4. Propagate a peer policy change | VS Code — Chat | `IAM Auditor` → `IAM Architect` | Deep Reasoning |
| 5. Reconcile legacy IAM docs | VS Code — Chat | `/reconcile-legacy` | Deep Reasoning (long context) |
| 6. Prepare for external audit | VS Code — Chat | `/trace-audit` + `IAM Auditor` | Deep Reasoning |
| 7. Delegate backlog via GitHub | GitHub.com — Issues & PRs | Cloud Agent + PR Review | Managed / Org Default |
| 8. Stakeholder self-service Q&A | GitHub.com — Spaces | `IAM Governance Coach` Space | Fast (lookup) / Reasoning (synthesis) |
| 9. Triage an audit remark or risk | VS Code + GitHub Issue | `/triage-audit-remark` → `IAM Architect` | Deep Reasoning |

---

## Use Case 0 (Start Here): Establish Tier 1 First (Frameworks, Peer References & Legacy)

- **Goal:** Establish and gain executive sign-off on `governance/01-iam-governance-model.md` (`IAM-PRN-XX`) grounded in regulatory drivers (**ISO/IEC 27001, NIS2, DORA, GDPR**), peer enterprise policies (`references/`), and durable facts from existing docs (`legacy/`) *before* writing any Tier 2–4 documents.
- **Setup:** Private work repo in VS Code → GitHub Copilot Chat (Deep-reasoning Gemini model) combining `references/`, `legacy/`, `/reconcile-legacy`, `IAM Architect`, `/draft-governance-principle`, and `IAM Auditor`.
- **5-Step Sequence & Copy-Paste Prompts:**
  1. *Load read-only inputs:* Add short peer-policy summaries (policy name, owner, exact labels, IAM constraints) to `references/`, and Markdown/text exports of existing IAM policies/instructions to `legacy/`.
  2. *Harvest org-specific keepers only:*
     ```text
     /reconcile-legacy keepers-only
     ```
  3. *Tailor Tier 1 & resolve confirmed `[TBD: ...]` decisions (`IAM Architect`):*
     ```text
     Propose a Change Plan to update governance/01-iam-governance-model.md using the confirmed keepers above and peer policies in references/. Resolve known [TBD: ...] items, add a concise Related Enterprise Governance subsection referencing peer policies without copying their rules, and flag any missing strategic principle we should add via /draft-governance-principle.
     ```
     When stakeholders confirm specific `[TBD: ...]` answers, pass them to **`IAM Architect`** rather than hand-editing (a single placeholder like `[TBD: Governance Body]` can appear in 8+ places across `governance/`):
     ```text
     Propose a Change Plan to resolve the following stakeholder decisions in governance/01-iam-governance-model.md and governance/README.md:
     - [TBD: Governance Body] = <Confirmed Committee Name>
     - [TBD: IAM Governance Owner] = <Confirmed Role>
     - [TBD: Annual / Trigger-Based Cadence] = Annual, plus upon major regulatory or organizational change

     Update all inline occurrences and update the Open Decisions Register accordingly. Leave all other [TBD: ...] placeholders untouched.
     ```
  4. *Red-team specifically for Tier 1 sign-off (`IAM Auditor` — avoiding false Tier 2–4 blockers):*
     ```text
     Red-team governance/01-iam-governance-model.md for Tier 1 executive sign-off against references/, legacy/, and ISO/IEC 27001 / NIS2 / DORA / GDPR strategic drivers. Treat missing Tier 2-4 downstream artifacts as intentionally deferred (do not flag as blockers).
     ```
  5. *Remediate & prepare executive hand-off to Tier 2:* Switch to `IAM Architect` with an explicit action verb to resolve approved findings (e.g., *"Propose a Change Plan to resolve `AUD-02` and `AUD-05`..."*), run `/reconcile-legacy` (read-only) for a 1-page Transition Impact Summary, merge via PR for formal approval (optional tag `v1.0-tier1`), and *then* open your first **`Cascade IAM Principle`** GitHub Issues for Tier 2.
- **What Happens:** Produces a clean, technology-agnostic, org-grounded Tier 1 Governance Model plus a leadership transition summary proving no org-specific commitment was dropped—without polluting Tier 1 with legacy phrasing or premature Tier 2–4 work.
- **Coach Tip:** Explicitly instructing `IAM Auditor` to treat missing Tiers 2–4 as intentionally deferred prevents false blockers (like `AUD-01`). For a formal audit trail of *who* approved each `[TBD: ...]` decision and *when*, record confirmed answers in an **`IAM Governance Change / Audit Remediation`** GitHub Issue and link the PR via `Closes #...`.

---

## Use Case 1: Draft a New Tier 1 Principle

- **Goal:** Add an enduring governance principle (for example, AI Agent Identity & Delegated Authority) without leaking tools or operational steps into Tier 1.
- **Setup:** VS Code → GitHub Copilot Chat → **Ask** or **Plan** mode → run **`/draft-governance-principle`** (Balanced or Reasoning Gemini model).
- **Copy-Paste Prompt:**
  ```text
  /draft-governance-principle Delegated authority and lifecycle governance for AI agents acting on behalf of human or service identities. Leave unconfirmed org roles as [TBD: ...].
  ```
- **What Happens:** Copilot reads `governance/01-iam-governance-model.md`, assigns the next sequential `IAM-PRN-XX` ID, drafts all 5 required sections (ID & Title, Statement, Rationale, Implications, Human + Non-Human Scope), checks against vendor/SLA/clause leakage, and waits for your confirmation before editing.
- **Coach Tip:** Because this skill has `disable-model-invocation: true`, it never fires accidentally during casual chat — review the proposed wording first, then reply *"Apply this principle to `governance/01-iam-governance-model.md` and update the Open Decisions Register."*

---

## Use Case 2: Red-Team Before a Steering Group / Board Review

- **Goal:** Catch weak wording, blind spots, and tough executive/auditor questions *before* circulating a draft to leadership.
- **Setup:** VS Code → fresh Copilot Chat → select **`IAM Auditor`** from the Agent dropdown (Deep-reasoning Gemini model).
- **Copy-Paste Prompts:**
  1. *Audit pass (`IAM Auditor`, read-only):*
     ```text
     Red-team governance/01-iam-governance-model.md ahead of a Steering Group review. Focus on DORA, NIS2, ISO/IEC 27001, and GDPR expectations plus human and non-human identity blind spots.
     ```
  2. *Remediation pass (switch dropdown to `IAM Architect` — include an action verb!):*
     ```text
     Propose a Change Plan to fix AUD-02 and AUD-04 in governance/01-iam-governance-model.md. Keep numeric thresholds delegated to policies/ rather than adding them to Tier 1.
     ```
- **What Happens:** `IAM Auditor` (physically restricted to `read` + `search`) outputs an Executive Verdict, Prioritized Findings table, Challenge Questions, and a separate `[TBD: ...]` list. `IAM Architect` responds with a 4-column Change Plan table and pauses for approval before editing.
- **Coach Tip:** Never reply with bare IDs (`AUD-02, AUD-04`) when switching agents in the same thread — the action verb (`"Propose a Change Plan to fix..."`) prevents persona bleed from `IAM Auditor`. Better yet, start a fresh chat for `IAM Architect` and paste only the approved finding rows.

---

## Use Case 3: Cascade One Principle Into a Tier 2–4 Vertical Slice

- **Goal:** Turn one high-priority Tier 1 principle into linked, traceable policy (`policies/`), control (`controls/`), and process (`processes/`) drafts.
- **Setup:** VS Code → Copilot Chat → **Plan** or **Ask** mode → run **`/cascade-principle`** (Balanced or Reasoning Gemini model).
- **Copy-Paste Prompt:**
  ```text
  /cascade-principle IAM-PRN-05
  ```
- **What Happens:** Copilot verifies `IAM-PRN-05` exists, scans `policies/`, `controls/`, and `processes/` for next IDs, prints a **Cascade Blueprint** table (`IAM-PRN-05` → `IAM-POL-01` → `IAM-CTL-01` → `IAM-PRC-01`), drafts each artifact using its matching `.instructions.md` template (including Tier 3 audit evidence + `[TBD: verify clause/article]` table and Tier 4 Mermaid workflow + single-`A` RACI), and waits for confirmation before creating files.
- **Coach Tip:** Immediately run **`/trace-audit`** after approving the new files — watch row `IAM-PRN-05` flip from `[Gap]` to traced across all 4 tiers.

---

## Use Case 4: Propagate a Peer Enterprise Policy Change

- **Goal:** React cleanly when another function updates a peer policy (for example, Data Governance changes log retention or Information Classification renames a label) without duplicating their rules across IAM docs.
- **Setup:** First update the summary file inside `references/` (e.g., `references/data-governance-summary.md`). Then run **`IAM Auditor`** → **`IAM Architect`** in VS Code (Deep-reasoning Gemini model).
- **Copy-Paste Prompts:**
  1. *Impact check (`IAM Auditor`):*
     ```text
     Compare references/data-governance-summary.md against governance/, policies/, controls/, and processes/. Identify every place that references an outdated label, contradicts the updated rule, or duplicated peer-policy text verbatim instead of inheriting it.
     ```
  2. *Remediation (`IAM Architect`):*
     ```text
     Propose a Change Plan to resolve the peer-policy alignment findings above. Reference the updated policy by name and section; do NOT duplicate its retention numbers inside IAM documents and do NOT edit files in references/.
     ```
- **What Happens:** Every impacted IAM artifact is surfaced consistently, duplicated numbers are replaced with clean inheritance references, and `references/` stays untouched.
- **Coach Tip:** Attach the updated peer policy to your **`IAM Governance Coach`** Copilot Space as well so stakeholder Q&A reflects the change immediately.

---

## Use Case 5: Reconcile Messy Legacy Policies & Instructions

- **Goal:** Preserve durable org-specific facts from existing IAM docs without importing legacy flaws, mixed tiers, or outdated wording into your new foundation.
- **Setup:** Place sanitized/approved exports of existing docs into `legacy/` (never into `policies/` or `controls/`). In VS Code → run **`/reconcile-legacy`** (Deep-reasoning / long-context Gemini model).
- **Copy-Paste Prompts:**
  1. *Step A — Harvest keepers for Tier 1 first:*
     ```text
     /reconcile-legacy keepers-only
     ```
  2. *Step B — Full reconciliation matrix after Tier 1 is updated:*
     ```text
     /reconcile-legacy
     ```
- **What Happens:** Pass A extracts real committee names, role titles, entity scope, and peer-policy references to resolve `[TBD: ...]` items in `governance/`. Pass B outputs the **4R Legacy Reconciliation Matrix** (`Retain & Re-tier`, `Refactor / Upgrade`, `Retire / Deprecate`, `Net-New Gap`) across all `IAM-PRN-XX` principles plus a prioritized transition backlog.
- **Coach Tip:** For very large legacy bundles, pass a single filename or principle (e.g., `/reconcile-legacy IAM-PRN-01`) to keep answers razor sharp.

---

## Use Case 6: Prepare for an External Audit (ISO/IEC 27001, NIS2, DORA, GDPR)

- **Goal:** Generate an honest readiness snapshot before an internal or external assessment — highlighting missing links, missing evidence, and unverified citations.
- **Setup:** VS Code → run **`/trace-audit`** first, then switch to **`IAM Auditor`** (Deep-reasoning Gemini model).
- **Copy-Paste Prompts:**
  1. *Structural completeness:*
     ```text
     /trace-audit
     ```
  2. *Auditor readiness simulation (`IAM Auditor`):*
     ```text
     Simulate an external DORA and ISO/IEC 27001 readiness review across all files in governance/, policies/, controls/, and processes/. Highlight any untestable controls, missing audit evidence, unverified clause citations, and the top 5 questions an assessor will ask first.
     ```
- **What Happens:** You get a clean separation between genuine structural/evidence defects, intentional `[TBD: ...]` decisions, and `[TBD: verify clause/article]` legal checks — zero hallucinated article citations to embarrass you in front of an auditor.
- **Coach Tip:** Have your compliance/legal team confirm each `[TBD: verify clause/article]` entry in `controls/` before external audit distribution.

---

## Use Case 7: Delegate Downstream Work via GitHub Issues & Automated PR Review

- **Goal:** Stop being the bottleneck — turn roadmap items and audit gaps into repeatable, rule-checked Pull Requests on GitHub.com.
- **Setup:** GitHub.com repository → **Issues → New issue** → select **`Cascade IAM Principle (Tiers 2-4)`** or **`IAM Governance Change / Audit Remediation`**.
- **Sample Issue Input (`org-context` field):**
  ```text
  - Target scope: employees, contractors, third-party ICT staff, and non-human identities
  - Accountable owners: leave as [TBD: ...]
  - Numeric thresholds / frequencies: leave as [TBD: ...]
  - Peer constraint: align with references/info-classification.md (if present)
  ```
- **What Happens:**
  1. Assign the Issue to a colleague or (on enabled plans) to **Copilot Cloud Agent** (optionally selecting **`IAM Architect`**).
  2. The Cloud Agent opens a draft PR following `.github/copilot-instructions.md` and `.github/instructions/*.instructions.md`.
  3. Request **Copilot** as a PR reviewer (or rely on automatic Copilot Code Review rulesets) to catch rule violations automatically before human sign-off.
- **Coach Tip:** Keep human approval mandatory on `governance/` and `policies/` using GitHub branch protection and `CODEOWNERS`.

---

## Use Case 8: Self-Service Stakeholder Q&A via Copilot Space

- **Goal:** Let business owners, project managers, IT teams, and auditors answer routine IAM governance questions directly from the latest merged repository state.
- **Setup:** Open your **`IAM Governance Coach`** Space on [github.com/copilot/spaces](https://github.com/copilot/spaces) (created using [`COPILOT-PLAYBOOK.md`](../COPILOT-PLAYBOOK.md)).
- **Sample Stakeholder Questions to Try:**
  - *"Do we already have a binding policy or control for third-party privileged access?"*  
    → Cites `IAM-PRN-05` accurately and honestly reports whether Tiers 2–4 are still `[Gap]`.
  - *"Summarize our IAM principles in 5 bullets for a non-technical business owner."*  
    → Stays strictly at Tier 1 altitude with zero vendor clutter.
  - *"Which open `[TBD: ...]` decisions still need approval from our executive governance body?"*  
    → Pulls directly from Tier 1's Open Decisions Register.
- **Coach Tip:** Attach peer policy summaries/files (Data Governance, Information Classification) to the same Space so Copilot answers cross-domain questions in one place — and advise auditors/architects to pick a stronger reasoning model in the Space's dropdown for multi-document synthesis.

---

## Use Case 9: Triage & Remediate an Audit Remark or Risk Finding

- **Goal:** Assess whether an internal/external audit remark, onsite inspection observation, or risk finding is valid, fix it at the **lowest appropriate tier** (preventing upward bloat into Tier 1), and assemble defensible closure or rebuttal evidence.
- **Full process guide:** See [`03-audit-remark-and-risk-workflow.md`](./03-audit-remark-and-risk-workflow.md) for the complete regulator-ready lifecycle (including onsite inspection protocol).
- **Setup:** VS Code → GitHub Copilot Chat (Deep-reasoning Gemini model) → run **`/triage-audit-remark`** (strictly read-only), then switch to **`IAM Architect`** only if a design/wording change is warranted.
- **Copy-Paste Prompts:**
  1. *Triage & evidence checklist (`/triage-audit-remark`, read-only):*
     ```text
     /triage-audit-remark Source: External Audit (Observation Period: 2026-01 to 2026-12). Remark: "<paste verbatim remark>". Check upward/downward from the relevant tier and list exact evidence needed for closure or rebuttal.
     ```
  2. *Remediate only the approved lowest tier (`IAM Architect`):*
     ```text
     Propose a Change Plan to address this validated audit finding at the lowest appropriate tier only. Do NOT modify governance/ unless the triage explicitly showed a Tier 1 gap. Preserve all upward Traces to: links.
     ```
- **What Happens:** Copilot returns one of 5 verdicts (`Not Valid — Already Covered`, `Not Valid — Out of Scope / Misinterpreted`, `Valid — Operating / Evidence Gap`, `Partially Valid — Ambiguity / Clarity Gap`, or `Valid — Design Gap`), cites exact repo files/IDs, recommends either an evidence-backed Management Rebuttal or a minimal tier-scoped Change Plan, and lists the defensible evidence artifacts needed.
- **Coach Tip:** For heavily regulated onsite inspections, tag the exact Git commit shown to inspectors (`vX.Y-inspection-YYYY-MM-DD`) and pre-verify every `[TBD: verify clause/article]` in `controls/` with Legal/Compliance before submitting mappings.
