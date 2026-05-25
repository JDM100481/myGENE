---
type: decision
status: active
sensitivity: internal
created: 2026-05-25
updated: 2026-05-25
source: manual
review_status: reviewed
related_projects: ["[[Projects/myGENE]]"]
related_people: []
related_documents: ["[[../../workflows/decision_logging|Decision Logging Workflow]]", "[[../../docs/obsidian_integration_strategy_v2|Obsidian Integration Strategy v2]]"]
---

# Decision Log Guide

Official decision management process for myGENE.

This guide aligns with [[../../workflows/decision_logging|Decision Logging Workflow]] and the Obsidian metadata standards in [[../../docs/obsidian_integration_strategy_v2|Obsidian Integration Strategy v2]].

myGENE preserves decision continuity so JDM and myGENE agents can understand what was decided, why it was decided, what risks were accepted, what alternatives were considered, and whether a decision has been superseded.

---

# 1. Purpose

The Decision Log Guide defines how material decisions are captured, reviewed, approved, retrieved, superseded, archived, and reflected in myGENE memory.

Decision logging exists to:

- Preserve institutional memory for JDM.
- Reduce repeated debates and context loss.
- Make reasoning, risks, and tradeoffs explicit.
- Keep agents aligned with approved direction.
- Prevent raw assumptions from becoming hidden operating rules.
- Support future project, legal, financial, technical, privacy, identity, and governance reviews.

Do not log every minor reversible task. Log decisions when they are material, durable, high-risk, consequential, or likely to affect future work.

---

# 2. Decision Lifecycle

A myGENE decision moves through this lifecycle:

1. Candidate
   - A possible decision is identified from a project, meeting, workflow, agent recommendation, or direct JDM instruction.

2. Proposed
   - The decision is defined, context is gathered, and options are documented.

3. Under Review
   - Relevant agents or human reviewers examine facts, assumptions, risks, dependencies, and approval requirements.

4. Approved / Rejected / Deferred
   - JDM makes or confirms the decision.
   - Approved decisions can guide action.
   - Rejected decisions are preserved when rationale matters.
   - Deferred decisions remain open but not actionable.

5. Active
   - The decision governs current project direction or operating behavior.

6. Superseded
   - A newer approved decision replaces or materially changes the prior decision.

7. Archived
   - The decision no longer requires active visibility but remains useful for history.

Allowed decision statuses:

- proposed
- approved
- rejected
- deferred
- superseded
- archived

---

# 3. Decision Capture Process

## Step 1: Identify the decision candidate

Decision candidates may come from:

- [[../../workflows/daily_briefing|Daily Briefing Workflow]]
- [[../../workflows/weekly_review|Weekly Review Workflow]]
- [[../../workflows/project_intake|Project Intake Workflow]]
- [[../../workflows/decision_logging|Decision Logging Workflow]]
- Meeting notes
- Project reviews
- Agent recommendations
- Legal or Family Office reviews
- Digicom architecture reviews
- JDM direct instruction

## Step 2: Define the decision

Capture:

- What must be decided?
- Why does it matter?
- Why now?
- What happens if no decision is made?
- Is the decision reversible?
- Does it require legal, financial, technical, privacy, identity, security, or external review?

## Step 3: Gather context

Use relevant sources:

- [[../../memory/projects/project_registry|Project Registry]]
- [[../../memory/long_term/founder_operating_manual|Founder Operating Manual]]
- [[../../docs/memory_architecture|Memory Architecture]]
- Related project notes
- Meeting notes
- Relationship notes
- Document references
- Prior decision notes
- Agent handoff reports

## Step 4: Capture options considered

For each option, record:

- Option name
- Description
- Benefits
- Risks
- Dependencies
- Cost or effort if known
- Reversibility
- Approval requirements

## Step 5: Capture recommendation if any

Agents may recommend but do not decide.

Recommendations must clearly distinguish:

- Verified facts
- Assumptions
- Agent recommendation
- JDM decision
- Open questions
- Required approvals

---

# 4. Decision Review Process

Before approval, review these questions:

1. Are verified facts separated from assumptions?
2. Are all meaningful options documented?
3. Are risks and tradeoffs visible?
4. Is the decision reversible?
5. Does it affect legal, financial, tax, insurance, estate, privacy, identity, security, telecom, regulated finance, external commitments, or sensitive memory?
6. Is professional review required?
7. Does it conflict with prior decisions?
8. Does it update project memory, decision memory, relationship memory, document memory, or long-term memory?
9. Does it require changes to Obsidian notes, project registry, workflows, or governance documents?
10. Does JDM need to approve scope before action?

## Participating agents

- Chief of Staff: coordinates review and prepares decision summaries.
- Developer: reviews technical, repository, automation, security, infrastructure, and MCP implications.
- Family Office: reviews asset, liability, cashflow, property, vendor, stewardship, and governance implications.
- Digicom Architect: reviews Digicom, IAM.ME, myCHAT, Digizen ID, embedded finance, MVNO, interoperability, identity, and privacy implications.
- BatasKo / Legal: reviews legal information, issue spotting, compliance, contract, regulatory, referral, and DMCV escalation needs.

---

# 5. Approval Process

## Default decision maker

JDM is the default final decision maker for consequential myGENE decisions.

Agents may:

- Draft decision notes.
- Summarize context.
- Identify risks.
- Compare options.
- Recommend next steps.

Agents may not independently make consequential decisions.

## Approval record

Every approved decision should record:

- Who approved it.
- When it was approved.
- Whether approval was explicit, deferred, or conditional.
- What scope was approved.
- What remains unapproved.
- Whether professional review is still required.

## Approval statuses

- proposed: prepared but not approved.
- approved: confirmed by JDM and actionable within approved scope.
- rejected: declined by JDM.
- deferred: postponed until more context is available.
- superseded: replaced by a newer decision.
- archived: retained for history but not active.

---

# 6. Supersession Process

A decision is superseded when a newer decision replaces or materially changes it.

Supersession steps:

1. Identify the prior decision.
2. Identify the new decision.
3. Explain why supersession is needed.
4. Mark the old decision as superseded.
5. Link the old decision to the new decision.
6. Link the new decision to the old decision.
7. Update related project notes.
8. Update decision memory and project memory if affected.
9. Preserve historical rationale.

Supersession rule:

Do not delete superseded decisions if they explain historical rationale.

Recommended supersession fields:

- Supersedes: [[Prior Decision]]
- Superseded by: [[Replacement Decision]]
- Superseded date: YYYY-MM-DD
- Reason for supersession: Placeholder

---

# 7. Archival Process

Archive decision records when they are no longer active but remain useful for history.

Archive when:

- The related project is completed.
- The decision is obsolete.
- The decision has been superseded and no longer needs active visibility.
- The decision belongs to a closed matter.
- The decision is retained only for historical rationale.

Do not archive when:

- The decision still governs current behavior.
- The decision is under review.
- The decision has unresolved obligations.
- The decision is referenced by active projects.

Archived decisions should retain:

- Status
- Outcome
- Related projects
- Supersession links
- Rationale
- Risks accepted
- Follow-up obligations

Archive location:

- Active decisions remain in [[Decision Index]].
- Archived or historical decisions may be linked from [[../Archive/README|Archive]] if moved later.

---

# 8. Retrieval Process

Retrieve decision records when:

- A current task may conflict with prior direction.
- Planning depends on historical rationale.
- A project is being resumed.
- A decision is being reconsidered.
- An agent is asked why something was done.
- A legal, financial, technical, identity, privacy, security, governance, or external commitment is involved.

Retrieval priority:

1. JDM correction.
2. Approved current decision record.
3. Superseding decision.
4. Current project memory.
5. Reviewed Obsidian decision note.
6. Superseded decision for historical context.
7. Raw notes only if explicitly needed and reviewed.
8. Agent-generated drafts only as non-authoritative context.

Agents should cite decision records when practical.

---

# 9. Memory Update Process

Decision notes can trigger memory updates after review.

## Decision memory

Create or update decision memory for every material approved decision.

## Project memory

Update when a decision affects:

- Project status
- Priority
- Scope
- Milestones
- Dependencies
- Risks
- Next actions
- Related projects

## Relationship memory

Update when a decision affects:

- Advisors
- Vendors
- Counterparties
- Partners
- Institutions
- Communication obligations
- Follow-up responsibilities

## Document memory

Update when a decision relates to:

- Contracts
- Legal documents
- Financial documents
- Property documents
- Identity documents
- Governance documents
- Source references

## Long-term memory

Update only when a decision establishes a durable founder preference, operating principle, or non-negotiable.

Sensitive memory updates require JDM approval.

---

# 10. Obsidian Integration

Decision notes belong in:

- [[Decision Index]]

Recommended naming pattern:

- YYYY-MM-DD - Decision - <Title>.md

Recommended template:

- [[../Templates/Decision Log|Decision Log Template]]

Decision notes should use metadata from [[../../docs/obsidian_integration_strategy_v2|Obsidian Integration Strategy v2]]:

```yaml
---
type: decision
status: proposed | approved | rejected | deferred | superseded | archived
sensitivity: public | internal | private | sensitive | restricted
created: YYYY-MM-DD
updated: YYYY-MM-DD
source: manual | agent-draft | meeting | document | unknown
review_status: unreviewed | needs_review | reviewed | approved | rejected
related_projects: []
related_people: []
related_documents: []
---
```

Decision notes should include:

- Context
- Options considered
- Recommendation, if any
- Decision / outcome
- Rationale
- Risks / tradeoffs
- Approval record
- Supersession links
- Follow-up actions
- Source notes
- Memory update references

---

# 11. Governance Requirements

Decision management must follow myGENE governance principles:

- Human remains in control.
- Hermes is runtime and orchestration.
- myGENE is identity, memory, and agent layer.
- Documentation before automation.
- MVP first.
- Keep architecture simple.
- Privacy by default.
- No unnecessary abstractions.
- Verified facts must be separated from assumptions.
- Sensitive durable memory requires approval.
- External sharing requires approval.
- Legal, financial, identity, privacy, security, telecom, regulated finance, and external commitments require heightened review.

Decision records must align with:

- [[../../docs/mygene_constitution|myGENE Constitution]]
- [[../../docs/memory_architecture|Memory Architecture]]
- [[../../docs/agent_interaction_model|Agent Interaction Model]]
- [[../../configs/access_policy|Access Policy]]
- [[../../workflows/decision_logging|Decision Logging Workflow]]

---

# 12. Human Approval Rules

JDM approval is required before decisions involving:

- External commitments
- Funds or financial actions
- Legal documents or legal strategy
- Tax, insurance, estate, or investment matters
- Identity, authentication, authorization, or security boundaries
- Private data sharing
- Vendor selection with cost or lock-in
- Regulated finance or telecom exposure
- Irreversible technical or operational actions
- Sensitive durable memory
- Uploading, syncing, or externally sharing vault contents
- Contacting lawyers, advisors, vendors, banks, agencies, counterparties, or collaborators

Human approval should specify:

1. Decision being approved.
2. Scope of approval.
3. Conditions or exclusions.
4. Whether external action is authorized.
5. Whether sensitive data may be used or shared.
6. Whether professional review remains required.

If approval scope is unclear, pause and ask JDM.

---

# 13. Examples

## Example: Architecture decision

Title: Keep myGENE local-first for v0.3  
Status: approved / proposed  
Related project: [[../Projects/myGENE|myGENE]]  
Rationale: Preserve privacy and reduce complexity before integrations.  
Risks accepted: Manual maintenance and slower retrieval.  
Memory update: Project memory and governance notes.

## Example: Project decision

Title: Define Digicom MVP scope before future-state architecture  
Status: proposed  
Related project: [[../Projects/Digicom|Digicom]]  
Rationale: Avoid over-architecting and keep MVP first.  
Risks accepted: Some future integrations remain undefined.  
Approval needed: JDM approval before committing to external platform choices.

## Example: Legal decision

Title: Require professional review before sharing property documents externally  
Status: proposed  
Related projects: [[../Projects/Family Office OS|Family Office OS]], [[../Projects/Dream Forest Properties|Dream Forest Properties]]  
Rationale: Legal and property records are sensitive.  
Approval needed: JDM approval and possible DMCV escalation.

## Example: Supersession

Prior decision: [[2026-05-25 - Decision - Use Manual Vault Review]]  
New decision: [[2026-06-15 - Decision - Approve Limited Inbox Review Workflow]]  
Reason: Manual workflow proved useful and limited automation was later approved.  
Old status: superseded  
New status: approved

---

# Status

Guide status: Active for myGENE v0.3 Knowledge Operating System.

Automation status: Not automated.

Final authority: JDM.
