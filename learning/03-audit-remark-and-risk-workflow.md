# Audit Remark & Risk Triage Workflow (Regulated Environments)

A reusable **governance and operational workflow** for assessing any internal audit remark, external audit finding, onsite inspection observation, or emerging risk — independent of tooling, and directly compatible with this repository and GitHub Copilot.

> **Core Rule — Fix at the Lowest Appropriate Tier (Prevent Upward Bloat):**  
> Never patch Tier 1 (`governance/`) to silence an operational failure or an audit wording dispute. Always diagnose which layer genuinely broke and remediate at the **lowest tier that solves the root cause**.

---

## End-to-End Workflow

```mermaid
flowchart TD
    I["1. Intake & Freeze<br/>Capture verbatim remark, source, scope & deadline"] --> V["2. Validity Assessment<br/>Check documentation + actual operating evidence"]
    V --> D{"3. Triage Verdict"}
    D -->|"Not Valid"| R["Evidence-Backed<br/>Management Rebuttal"]
    D -->|"Operating / Evidence Gap"| T4["Fix Execution / Evidence<br/>(Usually Tier 4 or Ops)"]
    D -->|"Ambiguity / Clarity Gap"| LT["Tighten Wording at<br/>Lowest Appropriate Tier"]
    D -->|"Design Gap"| LT
    T4 --> E["4. Assemble Defensible<br/>Evidence Package"]
    LT --> E
    R --> E
    E --> C{"5. Action Path"}
    C -->|"Remediate"| PR["Tracked Issue -> Branch -> PR<br/>(with Copilot + Human Review)"]
    C -->|"Cannot fix in time"| EX["Formal Time-Bound Exception<br/>& Risk Acceptance"]
    C -->|"Rebuttal"| SUB["Submit Signed Response<br/>with Cited IDs & Proof"]
    PR --> VER["6. Independent Verification<br/>& Closure Proof"]
    EX --> VER
    SUB --> VER
```

---

## Step 1: Intake & Freeze

Before analyzing solutions, record the remark verbatim so its meaning does not drift across emails or meetings:

| Intake Field | What to Record |
| --- | --- |
| **Reference ID & Source** | Internal Audit, External Auditor, Supervisory Authority / Onsite Inspection, or Internal Risk Register |
| **Verbatim Statement** | Exact wording — do not paraphrase or soften |
| **Stated Basis** | Regulation, standard, peer policy, or internal IAM requirement cited (mark unverified legal references as `[TBD: verify clause/article]`) |
| **In-Scope Perimeter** | Legal entities, systems, identity types (human vs. non-human / third-party), and **observation period** |
| **Severity & Deadline** | Classification (Critical / High / Medium / Low) and formal response / remediation due date |

---

## Step 2: Validity Assessment (Start From Facts, Not Assumptions)

Evaluate every remark using **two checks**:

1. **Design check (Top-Down):** Does the 4-tier framework (`governance/` → `policies/` → `controls/` → `processes/`) plus `references/` *already* define a compliant, clear, and testable requirement?
2. **Operating check (Bottom-Up):** Does real-world execution match the document, and can we *prove* it with reliable evidence covering the full observation period?

Assign exactly one **Triage Verdict**:

| Verdict | Definition | Typical Fix |
| :--- | :--- | :--- |
| **Not Valid — Already Covered** | Design exists **and** operating evidence proves compliance; auditor missed an artifact or sampled out of scope | Evidence-backed **Management Rebuttal** (zero framework edits) |
| **Not Valid — Out of Scope / Misinterpreted** | Cited rule does not apply to the perimeter, entity, or timeframe | Written scope clarification signed off by Compliance/Legal + Governance Owner |
| **Valid — Operating / Evidence Gap** | Tier 1–3 design is sound, but execution slipped, evidence was incomplete, or records were unretrievable | Operational fix, process hardening (`processes/`), or evidence capture — **do not edit Tier 1** |
| **Partially Valid — Ambiguity / Clarity Gap** | Intent is covered, but wording is too vague, mixes tiers, omits non-human/third-party IDs, or lacks a delegated threshold | Tighten normative RFC 2119 wording at the lowest tier carrying the ambiguity |
| **Valid — Design Gap** | A genuinely required principle, mandatory rule, control objective, or process step is missing | Author net-new artifact(s) at the lowest appropriate tier with full upward `Traces to:` links |

---

## Step 3: Where to Start Checking & Root-Cause Tier Matrix

**Inspection rule:** When a remark cites a **concrete operational defect** (e.g., *"contractor account remained active 14 days after contract end"*), **start at Tier 4 and walk upward** (`processes/` → `controls/` → `policies/` → `governance/`). Stop at the first tier where the requirement is missing, vague, or conflicting.

When a remark cites a **strategic or regulatory gap** (e.g., *"no board-approved governance mandate for non-human identities"*), **start at Tier 1 and walk downward**.

| If the root cause is... | Target Tier / Owner | Typical Remediation | Do NOT Put This In... |
| :--- | :--- | :--- | :--- |
| Missing workflow step, trigger, handoff, RACI role, or SLA | **Tier 4 (`processes/`)** | Update `IAM-PRC-XX`, Mermaid flow, RACI (exactly one `A`), SLA & escalation | `governance/` or `policies/` |
| Missing measurable threshold, test method, audit evidence, or clause mapping | **Tier 3 (`controls/`)** | Update `IAM-CTL-XX`, evidence list, verification cadence, regulatory table | `governance/` |
| Missing mandatory rule, identity scope, owner, or exception rule | **Tier 2 (`policies/`)** | Update `IAM-POL-XX`, atomic RFC 2119 statements, exception authority | `governance/` |
| Missing enduring principle, governance body, perimeter, or risk appetite | **Tier 1 (`governance/`)** *(rare)* | Update `governance/01-iam-governance-model.md` / `IAM-PRN-XX` | *(Keep free of tools/SLAs/clauses)* |
| Owned by another function (e.g., retention window, classification label) | **Peer Policy (`references/`)** | Escalate to owning function; update `references/` summary and IAM inheritance link | Copy-pasting peer policy text into IAM tiers |

> **Systemic check:** Before closing a Tier 3 or Tier 4 remark, ask *"Could this same gap affect sibling systems, contractors, or non-human/AI identities?"* Address systemic patterns in the appropriate tier rather than patching only the single sampled system.

---

## Step 4: Evidence Gathering & Onsite Inspection Readiness

In heavily regulated sectors, *"we do it in practice"* carries zero weight. An acceptable evidence artifact MUST satisfy four quality tests:

1. **Relevant:** Directly proves the exact control objective (`IAM-CTL-XX`) or policy statement (`IAM-POL-XX`) — not an adjacent activity.
2. **Complete (Population-Backed):** Shows the full in-scope population (or a defensible, documented sample) for the **entire observation period** — not a single convenient screenshot.
3. **Reliable & Tamper-Resistant:** System-generated logs, immutable exports, version-controlled Git commit/PR history, or signed attestations with visible timestamps, source system, and extractor identity.
4. **Traceable:** Clearly labeled with the finding ID, `IAM-XXX-XX` reference, date pulled, and period covered.

### Minimum Evidence Package by Verdict

| Verdict / Scenario | Evidence to Gather |
| :--- | :--- |
| **Management Rebuttal** | Exact repo file path + Git commit hash/tag, ID (`IAM-PRN`/`POL`/`CTL`/`PRC`), timestamped operating evidence proving execution, and (if scope-based) written scope boundary proof |
| **Operating / Evidence Gap** | Root-cause note, remediation ticket/log, re-executed control evidence over a clean post-fix sample, and updated `processes/` evidence-retention step |
| **Design / Clarity Gap** | Issue link, before/after Pull Request diff, `IAM Auditor` re-check summary, updated Traceability Matrix, formal approval record (PR approvers / committee minutes) |
| **Risk Acceptance / Exception** | Risk assessment, quantified exposure, compensating controls with their own evidence, **fixed expiry date**, and sign-off from independent authority (not the requesting unit alone) |

### Onsite Inspection Protocol (Regulators & External Assessors)

- **Freeze your baseline snapshot:** Export or tag the exact Git commit hash (`vX.Y-inspection-YYYY-MM-DD`) presented to inspectors so live edits during inspection week never create contradictions.
- **Single Point of Contact (SPOC):** Route all document/evidence requests through a central coordinator who logs *what* was handed over, *when*, and *which version*.
- **Fact-only responses:** Answer strictly what is asked using approved artifacts and IDs. Never speculate about future tool plans or share unapproved drafts (`[TBD: ...]` items must be labeled clearly as planned/draft — never presented as active controls).
- **Pre-verify legal citations:** Resolve every `[TBD: verify clause/article]` in in-scope `controls/` with Legal/Compliance **before** handing mappings to an inspector.

---

## Step 5: Choose the Action Path & Formalize Approval

1. **Remediate (Preferred):** Open an [`IAM Governance Change / Audit Remediation`](../.github/ISSUE_TEMPLATE/governance-change.yml) Issue recording the external finding ID, verdict, root-cause tier, and agreed target date. Make changes on a branch and merge via Pull Request (`Closes #<issue>`) with required human approval.
2. **Rebut:** Submit a concise, evidence-backed Management Response referencing exact IDs, file versions, and attached proof. Keep a copy in your official GRC/audit tracking system.
3. **Formal Exception / Risk Acceptance (When remediation cannot finish before deadline):** Follow the exception philosophy in Tier 1 (`governance/01-iam-governance-model.md`, Section 5) and Tier 2 policy rules: documented, risk-assessed, time-bound, compensating controls attached, and independently approved.

---

## Step 6: Verification, Closure & Recurrence Prevention

1. **Independent re-check:** Have 2nd Line (Risk/Compliance) or 3rd Line (Internal Audit) verify both **design adequacy** (updated text resolves the remark without tier leakage) and **operating effectiveness** (fresh post-fix evidence where applicable).
2. **Update traceability & registers:** Run `/trace-audit` so the Traceability Matrix reflects any new/updated IDs, and close resolved `[TBD: ...]` entries.
3. **Archive closure proof:** Link the Issue, Pull Request diff, approval record, and post-fix evidence package under the audit finding ID for future inspections (*"repeat finding"* checks).

---

## Step 7: Accelerating This Workflow With GitHub Copilot

| Workflow Step | Copilot Tool | Guardrail / Human Role |
| --- | --- | --- |
| **Step 1–3: Intake & Triage** | **`/triage-audit-remark`** skill or **`IAM Auditor`** (`read` + `search`) | Strictly read-only; paste **sanitized** remarks if using non-approved environments; human validates verdict |
| **Step 4: Evidence Checklist** | **`/triage-audit-remark`** or **`IAM Auditor`** | Identifies *what* evidence is required; human retrieves real system exports & confirms population completeness |
| **Step 5: Remediation** | **`IAM Architect`** (`read` + `search` + `edit`) + explicit action verb | Presents a Change Plan before editing; human approves the Pull Request (`CODEOWNERS`) |
| **Step 6: Verification** | **`/trace-audit`** + **`IAM Auditor`** re-check + **Copilot PR Review** | Verifies closure integrity & zero upward bloat; 2nd/3rd Line signs off formally |

> **Remember:** Copilot accelerates analysis, drafting, and consistency checks — **accountable human governance owners, Risk/Compliance, and Legal** always own final validity decisions, regulatory interpretations, and formal audit sign-off.
