# Weekly Review Workflow

## Purpose

Weekly operating review for JDM.

The Weekly Executive Review consolidates the week's progress, open loops, project status, family office items, Digicom items, relationship updates, risks, decisions needed, and next-week priorities.

This workflow is design-only. It contains no implementation code.

---

# 1. Inputs

Required inputs:

- Project Registry
- Ecosystem Map
- Shared Memory
- Daily Briefings
- Decision Log
- Agent Reports

## Project Registry

Use for:

- Active and strategic projects
- Status
- Priority
- Dependencies
- Next milestones
- Key risks
- Known assumptions and gaps

## Ecosystem Map

Use for:

- Cross-project relationships
- Governance relationships
- Technology relationships
- Operational relationships
- Data relationships
- Unknowns to resolve

## Shared Memory

Use relevant memory types:

- Long-term memory
- Project memory
- Relationship memory
- Decision memory
- Document memory

## Daily Briefings

Use for:

- Daily priorities
- Open loops
- Daily risks
- Project changes
- Decisions needed
- Recommended actions

## Decision Log

Use for:

- Decisions made this week
- Pending decisions
- Superseded decisions
- Deferred decisions
- Approval status

## Agent Reports

Use for:

- Chief of Staff coordination report
- Developer technical report
- Family Office stewardship report
- Digicom Architect ecosystem report
- BatasKo / Legal risk report

---

# 2. Required Output

The weekly review must use this structure:

```text
# Weekly Executive Review

## Wins

## Open Loops

## Project Status

## Family Office Review

## Digicom Review

## Relationship Review

## Risks

## Decisions Needed

## Priorities for Next Week
```

---

# 3. Output Section Definitions

## Wins

Purpose:

- Identify meaningful progress and completed work.

Include:

- Completed milestones
- Resolved blockers
- Decisions made
- Documents created or reviewed
- Workflows improved
- Important learning

## Open Loops

Purpose:

- Surface unresolved items requiring follow-up.

Include:

- Item
- Related project
- Owner
- Blocker
- Recommended next action
- Whether JDM approval is required

## Project Status

Purpose:

- Review active and strategic projects.

Include:

- Project name
- Status
- Change this week
- Next milestone
- Risks or blockers
- Required decision or delegation

## Family Office Review

Purpose:

- Review stewardship, asset, liability, cashflow, property, governance, advisor, vendor, and document items.

Include:

- Items reviewed
- Risks or gaps
- Documents needed
- Advisor questions
- Decisions needed
- Escalations required

## Digicom Review

Purpose:

- Review Digicom, IAM.ME, myCHAT, Digizen ID, PiZO / PiZONet, DigiComRev, and related ecosystem architecture work.

Include:

- Architecture updates
- Integration questions
- Identity/privacy/security concerns
- MVP status
- Interoperability issues
- Legal or regulatory concerns

## Relationship Review

Purpose:

- Review important people, organizations, advisors, vendors, counterparties, and collaborators.

Include:

- New or changed relationship facts
- Follow-ups
- Communication needs
- Sensitive issues
- Relationship memory updates proposed

## Risks

Purpose:

- Identify material risks requiring attention.

Include:

- Risk
- Domain
- Severity
- Owner
- Escalation path
- Recommended mitigation

## Decisions Needed

Purpose:

- Identify decisions requiring JDM or external professional review.

Include:

- Decision needed
- Context
- Options if known
- Tradeoffs
- Deadline
- Recommended next step
- Approval status

## Priorities for Next Week

Purpose:

- Convert review into execution.

Include:

- Priority
- Owner
- Expected output
- Timing
- Dependencies
- Approval required

---

# 4. Workflow Stages

## Stage 1: Collect weekly inputs

Owner:

- Chief of Staff

Actions:

- Gather daily briefings.
- Review project registry.
- Review decision log.
- Review relevant shared memory.
- Request agent reports when needed.

## Stage 2: Review project movement

Owner:

- Chief of Staff

Supporting agents:

- Developer
- Family Office
- Digicom Architect
- BatasKo / Legal

Actions:

- Identify project status changes.
- Identify blocked projects.
- Identify stalled assumptions.
- Identify projects needing registry updates.

## Stage 3: Review domain reports

Owner:

- Chief of Staff

Supporting agents:

- Family Office for stewardship review
- Digicom Architect for ecosystem review
- Developer for technical review
- BatasKo / Legal for legal and compliance review

Actions:

- Summarize domain-specific progress.
- Surface risks and dependencies.
- Identify decisions or escalations.

## Stage 4: Review decisions

Owner:

- Chief of Staff

Actions:

- Identify decisions made this week.
- Identify decisions still pending.
- Confirm approval status.
- Identify decisions that need formal logging.
- Identify superseded or deferred decisions.

## Stage 5: Identify risks and escalations

Owner:

- Chief of Staff

Supporting agents:

- Relevant specialist agents

Actions:

- Identify high-risk items.
- Assign escalation paths.
- Determine whether external professional review is needed.
- Flag approval checkpoints.

## Stage 6: Draft Weekly Executive Review

Owner:

- Chief of Staff

Actions:

- Draft using required output structure.
- Keep concise and executive-oriented.
- Mark assumptions and unknowns.
- State next actions clearly.

## Stage 7: JDM review

Owner:

- JDM

Actions:

- Approve priorities.
- Make decisions.
- Delegate work.
- Request additional research.
- Approve or reject memory updates.
- Approve or reject escalations.

## Stage 8: Update memory and next-week plan

Owner:

- Chief of Staff proposes.
- JDM approves sensitive or consequential updates.

Actions:

- Update project memory.
- Update decision memory.
- Update relationship memory.
- Update document memory.
- Update project registry if durable changes occurred.
- Create next-week priority list.

---

# 5. Participating Agents

## Chief of Staff

Primary owner.

Responsibilities:

- Collect inputs
- Coordinate agent reports
- Identify priorities
- Track open loops
- Draft weekly review
- Recommend next-week priorities
- Propose memory updates

## Developer

Participates when technical work exists.

Responsibilities:

- Report technical progress
- Identify technical debt
- Identify security and infrastructure risks
- Recommend technical next actions
- Flag MCP or automation readiness

## Family Office

Participates for stewardship and financial-operations items.

Responsibilities:

- Review assets, liabilities, cashflow, property, vendors, documents, advisors, and governance items
- Identify liquidity, legal, tax, insurance, estate, and document risks
- Recommend advisor-ready next steps

## Digicom Architect

Participates for ecosystem and digital infrastructure items.

Responsibilities:

- Review Digicom, IAM.ME, myCHAT, Digizen ID, embedded finance, MVNO, interoperability, and platform architecture
- Separate MVP needs from future-state architecture
- Identify privacy, identity, security, and compliance risks

## BatasKo / Legal

Participates for legal, compliance, document, referral, and escalation items.

Responsibilities:

- Identify legal issues and risks
- Summarize document obligations and deadlines
- Recommend AskAbogado referral when appropriate
- Recommend DMCV escalation when appropriate
- Preserve legal advice boundary

---

# 6. Escalation Rules

Escalate when a weekly review item involves:

- Legal rights, obligations, contracts, disputes, filings, or regulatory exposure
- Financial decisions, investments, tax, insurance, estate, debt, liquidity, or ownership
- Identity, authentication, authorization, account recovery, or access control
- Private data sharing or third-party processing
- Paid vendors, subscriptions, commitments, or lock-in
- Reputational, family, employment, or relationship-sensitive issues
- High-value, irreversible, destructive, external, or difficult-to-reverse actions
- Incomplete facts that could materially affect the outcome

Escalation paths:

- Legal issue → BatasKo / Legal → JDM → AskAbogado or DMCV if approved
- Financial or stewardship issue → Family Office → Chief of Staff → JDM
- Digicom ecosystem issue → Digicom Architect → Developer / Legal / Family Office if needed → Chief of Staff → JDM
- Technical issue → Developer → Chief of Staff → JDM
- Cross-agent conflict → Chief of Staff summarizes options → JDM decides

---

# 7. Approval Checkpoints

JDM approval is required before:

- Changing project priorities materially
- Adding or removing projects from the registry
- Sending external communications
- Contacting lawyers, advisors, vendors, banks, agencies, counterparties, or institutions
- Sharing private documents or sensitive data externally
- Committing funds
- Moving money
- Executing investments
- Changing accounts or credentials
- Signing, submitting, amending, or relying on legal documents
- Making legal, financial, tax, insurance, estate, medical, regulated, security, or identity decisions
- Selecting vendors with cost, lock-in, compliance, or privacy implications
- Performing destructive technical actions
- Deploying irreversible system changes
- Creating durable sensitive memory
- Expanding work beyond approved MVP scope

---

# 8. Review Cadence

Default cadence:

- Weekly, preferably at the end of the week or before next-week planning.

Recommended rhythm:

1. Review past week.
2. Confirm wins.
3. Identify unresolved loops.
4. Update project status.
5. Review Family Office and Digicom items.
6. Review relationships and risks.
7. Make or defer decisions.
8. Set next-week priorities.
9. Update memory.

---

# 9. Memory Update Rules

Update memory after JDM review when durable changes occurred.

Update project memory when:

- Status, priority, milestone, risk, or blocker changes.

Update decision memory when:

- A material decision is approved, rejected, deferred, or superseded.

Update relationship memory when:

- A confirmed relationship fact, role, communication preference, obligation, or follow-up changes.

Update document memory when:

- A document is added, reviewed, summarized, linked, signed, superseded, or archived.

Update project registry when:

- A project is approved, incubated, deferred, rejected, reprioritized, or materially changed.

---

# 10. Status

Workflow status: Defined for Phase 2 design.

Automation status: Not automated.

Primary owner: Chief of Staff.

Final authority: JDM.
