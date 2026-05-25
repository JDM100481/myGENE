# Daily Executive Briefing Workflow

## Purpose

Define the Daily Executive Briefing workflow for JDM.

The Daily Executive Briefing gives JDM a concise, structured view of priorities, open loops, deadlines, risks, decisions, project changes, Family Office items, Digicom items, and recommended next actions.

This workflow uses:

- Founder Profile
- Founder Operating Manual
- Project Registry
- Shared Memory
- Agent Interaction Model

This document is design-only. It contains no implementation code.

---

# 1. Workflow Objective

The Daily Executive Briefing should answer:

1. What matters most today?
2. What is blocked or unresolved?
3. What deadlines or commitments are approaching?
4. What decisions require JDM?
5. What risks require escalation?
6. What changed across projects?
7. What Family Office or Digicom items need attention?
8. What are the recommended next actions?

The briefing should be concise, action-oriented, and structured for executive review.

---

# 2. Required Inputs

## Founder Profile

Location:

- `memory/long_term/founder_profile.md`

Use for:

- JDM's preferred operating name
- Core values
- Leadership style
- Communication preferences
- Decision-making style
- Risk philosophy
- Delegation philosophy
- Non-negotiables

## Founder Operating Manual

Location:

- `memory/long_term/founder_operating_manual.md`

Use for:

- Decision framework
- Priority hierarchy
- Delegation model
- Risk philosophy
- Project evaluation criteria
- Human approval requirements
- Escalation rules

## Project Registry

Location:

- `memory/projects/project_registry.md`

Use for:

- Active and strategic projects
- Project statuses
- Owners
- Dependencies
- Related projects
- Priorities
- Next milestones
- Key risks
- Known assumptions and gaps

## Shared Memory

Relevant memory types:

- Long-term memory
- Project memory
- Relationship memory
- Decision memory
- Document memory

Use for:

- Durable context
- Open loops
- Prior decisions
- Relationship context
- Document references
- Project continuity
- Known risks and blockers

## Agent Interaction Model

Location:

- `docs/agent_interaction_model.md`

Use for:

- Agent responsibilities
- Delegation flow
- Escalation paths
- Shared memory access
- Human approval checkpoints
- Conflict resolution

## Optional Inputs

When available, the briefing may also use:

- Previous daily note
- Meeting notes
- Calendar items
- Inbox captures
- Recent project updates
- Recent decisions
- Legal or Family Office notes
- Digicom architecture notes
- Relationship updates

Optional inputs should not be treated as verified durable memory until reviewed.

---

# 3. Output Structure

The Daily Executive Briefing must use this structure:

```text
# Daily Executive Briefing: YYYY-MM-DD

## 1. Executive Summary

## 2. Top Priorities

## 3. Open Loops

## 4. Upcoming Deadlines

## 5. Risks and Escalations

## 6. Key Decisions Required

## 7. Project Status Changes

## 8. Family Office Items

## 9. Digicom Items

## 10. Recommended Next Actions
```

## Output style

- Concise
- Structured
- Action-oriented
- Explicit about blockers
- Explicit about approval requirements
- Clear about tradeoffs and uncertainty
- Distinguish verified facts from assumptions when needed

---

# 4. Output Section Definitions

## 1. Executive Summary

Purpose:

- Provide a short overview of the day.

Include:

- Most important focus
- Highest-risk item
- Most urgent decision
- Overall status

Keep to 3-5 bullets unless complexity requires more.

## 2. Top Priorities

Purpose:

- Identify the highest-value work for JDM today.

Include:

- Priority
- Reason it matters
- Recommended owner
- Next action
- Whether JDM approval is needed

Prioritization should follow the Founder Operating Manual priority hierarchy:

1. Human control and explicit approval
2. Safety, legality, privacy, and security
3. Stewardship, continuity, and institutional memory
4. Documentation and explainability
5. MVP validation and practical execution
6. Optionality and interoperability
7. Scale, automation, and optimization

## 3. Open Loops

Purpose:

- Surface unresolved items requiring attention.

Include:

- Item
- Related project or relationship
- Owner
- Current blocker
- Recommended next step

Open loops should be pulled from shared memory, prior notes, project registry gaps, meeting follow-ups, and agent handoffs.

## 4. Upcoming Deadlines

Purpose:

- Identify upcoming dates, commitments, filings, meetings, renewals, reviews, or decision deadlines.

Include:

- Deadline
- Date
- Related project
- Consequence of delay
- Owner
- Escalation needed, if any

If no deadlines are known, state that no verified deadlines are currently documented.

## 5. Risks and Escalations

Purpose:

- Highlight material risks and required escalations.

Include:

- Risk
- Domain: legal, financial, technical, privacy, identity, family office, Digicom, operational, reputational, or unknown
- Severity: high, medium, low
- Escalation path
- Recommended next step

Escalation should occur when matters involve legal, financial, tax, medical, insurance, estate, security, identity, privacy, regulated, irreversible, external, or reputational consequences.

## 6. Key Decisions Required

Purpose:

- Identify decisions only JDM can make or approve.

Include:

- Decision needed
- Options if known
- Recommended option if appropriate
- Tradeoffs
- Required information
- Approval status

Do not present assumptions as decisions. If facts are missing, identify the information needed.

## 7. Project Status Changes

Purpose:

- Summarize meaningful changes across active or strategic projects.

Include:

- Project
- Change
- Source
- Impact
- Next action

Only meaningful changes should appear here. Avoid logging every minor interaction.

## 8. Family Office Items

Purpose:

- Surface stewardship, financial, asset, liability, cashflow, property, governance, advisor, or document items.

Include:

- Item
- Related asset, project, relationship, or document
- Risk or implication
- Recommended next action
- Whether professional review is needed

Family Office items must not recommend executing transactions, moving money, changing accounts, or making tax/legal/insurance/estate conclusions without JDM approval and qualified review where needed.

## 9. Digicom Items

Purpose:

- Surface Digicom ecosystem, identity, myCHAT, IAM.ME, Digizen ID, embedded finance, MVNO, interoperability, or platform architecture items.

Include:

- Item
- Related project
- Architecture implication
- Privacy/security/compliance concern
- Recommended next action
- Required specialist review

Digicom items require escalation when they involve regulated finance, telecom, identity, authentication, authorization, vendor lock-in, private data sharing, or beyond-MVP scope expansion.

## 10. Recommended Next Actions

Purpose:

- Convert the briefing into execution.

Include:

- Action
- Owner
- Priority
- Due date or timing, if known
- Required approval
- Related project or memory reference

Recommended next actions should be the smallest safe steps that preserve optionality and move work forward.

---

# 5. Workflow Steps

## Step 1: Establish briefing date and scope

- Identify the briefing date.
- Determine whether this is a normal daily briefing or a special briefing.
- Identify optional context sources available for the day.

Owner:

- Chief of Staff

## Step 2: Retrieve foundation context

Retrieve and apply:

- Founder Profile
- Founder Operating Manual
- Project Registry
- Agent Interaction Model
- Relevant shared memory

Owner:

- Chief of Staff

## Step 3: Review project registry

Review:

- High-priority projects
- Current next milestones
- Known risks
- Unknowns and assumptions
- Projects with status changes

Owner:

- Chief of Staff

Specialist support:

- Digicom Architect for Digicom-related projects
- Family Office for stewardship/property/finance-related projects
- Developer for technical infrastructure projects
- BatasKo or Legal for legal/compliance matters

## Step 4: Identify open loops

Collect open loops from:

- Prior daily notes
- Meeting notes
- Project registry
- Shared memory
- Agent handoffs
- Inbox captures

Owner:

- Chief of Staff

## Step 5: Identify deadlines

Collect known deadlines from:

- Meeting notes
- Legal notes
- Family Office notes
- Project notes
- Decision logs
- Calendar, if available and authorized

Owner:

- Chief of Staff

Specialist support:

- BatasKo for legal deadlines
- Family Office for financial, property, insurance, estate, advisor, or vendor deadlines

## Step 6: Identify risks and escalations

Review risks by domain:

- Legal
- Financial
- Tax
- Insurance
- Estate
- Technical
- Security
- Identity
- Privacy
- Telecom
- Embedded finance
- Property
- Vendor
- Reputational
- Operational

Owner:

- Chief of Staff

Specialist support:

- BatasKo / Legal for legal and compliance risk
- Family Office for stewardship and financial risk
- Digicom Architect for ecosystem, identity, embedded finance, and telecom risk
- Developer for technical, security, infrastructure, and MCP risk

## Step 7: Identify decisions required

Classify decisions as:

- JDM approval required
- Specialist recommendation needed
- External professional review needed
- Deferred pending more facts

Owner:

- Chief of Staff

## Step 8: Draft briefing

Use the required output structure.

Owner:

- Chief of Staff

Quality checks:

- Is it concise?
- Are next actions clear?
- Are blockers explicit?
- Are assumptions marked?
- Are approval points clear?
- Are escalations correct?

## Step 9: Present to JDM

JDM reviews the briefing and chooses:

- Approve action
- Reject action
- Delegate action
- Request more information
- Defer decision
- Update memory

Owner:

- JDM

## Step 10: Capture durable updates

After JDM review, update appropriate memory or notes when needed:

- Project memory
- Decision memory
- Relationship memory
- Document memory
- Daily note

Owner:

- Chief of Staff proposes updates.
- JDM approves sensitive or consequential updates.

---

# 6. Agent Responsibilities

## Chief of Staff

Primary owner of the Daily Executive Briefing.

Responsibilities:

- Gather context.
- Review project registry.
- Identify priorities.
- Track open loops.
- Surface deadlines.
- Identify decisions required.
- Coordinate specialist input.
- Draft the briefing.
- Recommend next actions.
- Track follow-ups after JDM review.

## Developer

Provides input when the briefing includes:

- Software projects
- Repository work
- Technical debt
- Security risks
- Infrastructure choices
- MCP integration
- Automation readiness
- Technical blockers

Escalates:

- Security boundary changes
- Private data sent to third parties
- Destructive technical actions
- Irreversible deployments
- Credential or secret handling issues

## Family Office

Provides input when the briefing includes:

- Assets
- Liabilities
- Cashflow
- Property
- Governance
- Advisors
- Vendors
- Insurance
- Estate issues
- Stewardship risks

Escalates:

- Moving money
- Executing investments
- Changing accounts
- Tax/legal/insurance/estate conclusions
- Contacting external institutions
- Treating incomplete records as authoritative

## Digicom Architect

Provides input when the briefing includes:

- Digicom
- IAM.ME
- myCHAT
- Digizen ID
- Embedded finance
- MVNO architecture
- Interoperability
- Platform architecture
- Ecosystem design

Escalates:

- Regulated finance
- Telecom commitments
- Identity decisions
- Authentication or authorization decisions
- Vendor lock-in
- Private data sharing
- Beyond-MVP expansion

## BatasKo / Legal

Provides input when the briefing includes:

- Legal research
- Contract triage
- Compliance checklist
- Document organization
- Legal risk
- AskAbogado referral
- DMCV escalation

Escalates:

- Professional legal review needed
- Jurisdiction-specific advice needed
- Document signing, filing, amendment, or reliance
- Legal deadlines
- Litigation, regulatory, corporate, property, telecom, data privacy, finance, labor, or cross-border exposure

---

# 7. Escalation Rules

Escalate when a briefing item involves:

- Legal rights, obligations, contracts, disputes, filings, or regulatory exposure
- Financial decisions, investments, tax, insurance, estate, debt, liquidity, or ownership
- Identity, authentication, authorization, account recovery, or access control
- Private data sharing or third-party processing
- Paid vendors, subscriptions, commitments, or lock-in
- Reputational, family, employment, or relationship-sensitive issues
- High-value, irreversible, destructive, external, or difficult-to-reverse actions
- Incomplete facts that could materially affect the outcome

## Escalation paths

- Legal issue → BatasKo / Legal → JDM → AskAbogado or DMCV if approved
- Financial or stewardship issue → Family Office → Chief of Staff → JDM
- Digicom ecosystem issue → Digicom Architect → Developer / Legal / Family Office if needed → Chief of Staff → JDM
- Technical issue → Developer → Chief of Staff → JDM
- Cross-agent conflict → Chief of Staff summarizes options → JDM decides

---

# 8. Human Approval Points

JDM approval is required before:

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

Briefing items that require approval should be explicitly labeled:

```text
Human approval needed: Yes — <reason>
```

---

# 9. Briefing Quality Standard

A successful Daily Executive Briefing is:

- Short enough to review quickly
- Complete enough to support decisions
- Clear about what matters today
- Explicit about risks and blockers
- Clear about owners and next steps
- Conservative with assumptions
- Respectful of JDM's approval authority
- Useful for project continuity

---

# 10. Memory Update Rules

After the briefing, update memory only when there is durable value.

Update project memory when:

- Project status changes
- Milestones change
- A blocker or risk becomes durable
- A project is paused, resumed, or reprioritized

Update decision memory when:

- JDM makes or changes a material decision
- A decision is deferred, rejected, superseded, or approved

Update relationship memory when:

- A confirmed relationship fact, role, preference, obligation, or follow-up changes

Update document memory when:

- A document is added, reviewed, summarized, linked, superseded, signed, or archived

Do not update durable memory for:

- Temporary chatter
- Unconfirmed assumptions
- Minor reversible tasks
- Sensitive claims without approval
- Stale information likely to become invalid soon

---

# 11. Recommended Daily Brief Template

```text
# Daily Executive Briefing: YYYY-MM-DD

## 1. Executive Summary
- <3-5 bullets>

## 2. Top Priorities
1. <Priority> — <Reason> — Owner: <Owner> — Approval: <Yes/No>

## 3. Open Loops
- <Open loop> — Blocker: <Blocker> — Next step: <Next step>

## 4. Upcoming Deadlines
- <Deadline> — Date: <Date> — Consequence: <Consequence>

## 5. Risks and Escalations
- <Risk> — Severity: <High/Medium/Low> — Escalation: <Path>

## 6. Key Decisions Required
- <Decision> — Options: <Options> — Approval needed: <Yes/No>

## 7. Project Status Changes
- <Project> — <Change> — Impact: <Impact>

## 8. Family Office Items
- <Item> — Risk/implication: <Risk> — Next step: <Next step>

## 9. Digicom Items
- <Item> — Architecture/privacy/compliance note: <Note> — Next step: <Next step>

## 10. Recommended Next Actions
1. <Action> — Owner: <Owner> — Priority: <High/Medium/Low> — Approval: <Yes/No>
```

---

# 12. Status

Workflow status: Defined for Phase 2 design.

Automation status: Not automated.

Primary owner: Chief of Staff.

Final authority: JDM.

Human approval model: Required for consequential, external, sensitive, regulated, financial, legal, identity, security, or irreversible actions.
