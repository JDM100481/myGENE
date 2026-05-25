# Decision Logging Workflow

## Purpose

Create durable institutional memory for important decisions.

Decision logging ensures JDM and myGENE agents can understand what was decided, why it was decided, what alternatives were considered, what risks were accepted, and when a decision has been superseded.

This workflow is design-only. It contains no implementation code.

---

# 1. When to Log a Decision

Log decisions when they are material, durable, or likely to affect future work.

Examples:

- Project approval, rejection, incubation, or deferral
- Governance changes
- Strategy changes
- Vendor or platform selection
- Legal, financial, property, family office, identity, privacy, or security decisions
- Architecture decisions
- Ecosystem decisions
- Decisions that affect external parties
- Decisions that supersede prior assumptions

Do not log every minor reversible task unless it affects continuity.

---

# 2. Required Fields

Every durable decision record must include:

- title
- date
- decision maker
- context
- options considered
- rationale
- risks
- outcome
- status
- related projects

Recommended expanded fields:

- related people
- related documents
- source notes
- approval status
- follow-up actions
- supersedes
- superseded by

---

# 3. Decision Capture Process

## Step 1: Identify decision candidate

A decision candidate may come from:

- Daily briefing
- Weekly review
- Meeting note
- Project intake
- Agent recommendation
- Legal or Family Office review
- Digicom architecture review
- JDM direct instruction

Owner:

- Chief of Staff by default
- Specialist agent if domain-specific

## Step 2: Define the decision

Clarify:

- What must be decided?
- Why now?
- What happens if no decision is made?
- Is the decision reversible?
- Does it require professional review?

## Step 3: Gather context

Use:

- Project Registry
- Founder Operating Manual
- Shared Memory
- Relevant Obsidian notes
- Agent reports
- Documents or source references

## Step 4: Capture options considered

Record:

- Option name
- Description
- Benefits
- Risks
- Dependencies
- Cost or effort if known
- Reversibility

## Step 5: Capture recommendation if any

Agents may recommend an option, but must distinguish recommendation from final decision.

Recommendations should include:

- Rationale
- Tradeoffs
- Risks
- Approval requirements
- Escalation needs

---

# 4. Decision Review Process

## Review questions

Before approval, review:

1. Are facts separated from assumptions?
2. Are options clear?
3. Are risks documented?
4. Is the decision reversible?
5. Are legal, financial, identity, privacy, security, or external implications present?
6. Is professional review required?
7. Does this conflict with prior decisions?
8. Does this update project registry, memory, or Obsidian notes?

## Participating agents

- Chief of Staff: coordinates review and prepares summary.
- Developer: reviews technical, infrastructure, repository, automation, security, and MCP decisions.
- Family Office: reviews asset, liability, cashflow, property, vendor, governance, and stewardship decisions.
- Digicom Architect: reviews ecosystem, identity, embedded finance, MVNO, interoperability, IAM.ME, myCHAT, and Digizen ID decisions.
- BatasKo / Legal: reviews legal, compliance, contract, regulatory, referral, and DMCV escalation decisions.

---

# 5. Approval Process

## Decision maker

Default decision maker:

- JDM

Specialist agents may recommend but do not make consequential decisions.

## Approval statuses

Allowed statuses:

- proposed
- approved
- rejected
- deferred
- superseded
- archived

## Approval requirements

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

## Approval record

A decision record should state:

- Who approved it
- When it was approved
- Whether approval was explicit, deferred, or conditional
- What scope was approved
- What remains unapproved

---

# 6. Supersession Process

A decision is superseded when a newer decision replaces or materially changes it.

## Supersession steps

1. Identify the prior decision.
2. Identify the new decision.
3. Explain why supersession is needed.
4. Mark old decision as superseded.
5. Link old decision to new decision.
6. Link new decision to old decision.
7. Update project memory and project registry if affected.
8. Preserve rationale for historical continuity.

## Supersession rule

Do not delete superseded decisions if they explain historical rationale.

---

# 7. Archival Process

Archive decision records when they are no longer active but still useful for history.

Archive when:

- Project is completed
- Decision is obsolete
- Decision has been superseded and no longer needs active visibility
- Decision belongs to a closed matter

Do not archive when:

- Decision still controls current behavior
- Decision is under review
- Decision has unresolved obligations
- Decision is referenced by active projects

Archived decisions should retain:

- Status
- Outcome
- Related projects
- Supersession links
- Rationale
- Follow-up obligations

---

# 8. Memory Updates

## Project memory

Update when decision affects:

- Project status
- Priority
- Scope
- Milestones
- Dependencies
- Risks
- Next actions

## Decision memory

Create or update decision memory for every material decision.

## Relationship memory

Update when decision affects:

- Advisors
- Vendors
- Counterparties
- Partners
- Institutions
- Communication or follow-up obligations

## Document memory

Update when decision relates to:

- Contracts
- Legal documents
- Financial documents
- Property documents
- Identity documents
- Governance documents
- Source references

## Long-term memory

Update only when decision establishes durable founder preference, operating principle, or non-negotiable.

Sensitive updates require JDM approval.

---

# 9. Obsidian Integration

## Obsidian location

Decision notes belong in:

```text
vault/Decisions/
```

Decision indexes belong in:

```text
vault/Decisions/Decision Index.md
```

## Note naming

Recommended naming pattern:

```text
YYYY-MM-DD - Decision - <Title>.md
```

## Metadata

Decision notes should include frontmatter:

```yaml
---
type: decision
status: proposed | approved | rejected | deferred | superseded | archived
sensitivity: internal | private | sensitive | restricted
created: YYYY-MM-DD
updated: YYYY-MM-DD
source: manual | agent-draft | meeting | document | unknown
review_status: unreviewed | needs_review | reviewed | approved | rejected
related_projects: []
related_people: []
related_documents: []
---
```

## Decision note structure

```text
# Decision: <Title>

Date:
Decision Maker:
Status:
Related Projects:

## Context

## Options Considered

## Rationale

## Risks

## Outcome

## Follow-up Actions

## Source Notes

## Supersession
```

---

# 10. Retrieval Rules

Retrieve decision records when:

- A current task may conflict with a prior decision
- Planning depends on historical rationale
- A project is being resumed
- A decision is being reconsidered
- An agent is asked why something was done
- Legal, financial, technical, identity, or governance decisions are involved

Retrieval priority:

1. Approved current decision records
2. Superseding decisions
3. Current project memory
4. Reviewed Obsidian decision notes
5. Superseded decisions for historical context
6. Raw notes only if explicitly needed and reviewed

Agents should cite decision records when practical.

---

# 11. Conflict Handling

When decision records conflict, use this priority order:

1. JDM correction
2. Approved decision record
3. Current project memory
4. Reviewed Obsidian note
5. Raw inbox capture
6. Agent-generated draft

If conflict remains unresolved, escalate to JDM before acting.

---

# 12. Status

Workflow status: Defined for Phase 2 design.

Automation status: Not automated.

Primary owner: Chief of Staff.

Final authority: JDM.
