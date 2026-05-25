# Monthly Governance Review Workflow

## Purpose

Conduct a monthly governance review of the entire myGENE system to keep policies, workflows, memory, project visibility, decisions, and access rules aligned with actual use.

This workflow is manual and documentation-first. It contains no implementation code.

---

# 1. Review Scope

Review these areas each month:

- Policies
- Workflows
- Memory quality
- Project registry
- Decision registry
- Access policy
- Knowledge governance
- Agent boundaries
- Sensitivity classifications
- Archive and supersession practices
- Open escalations

---

# 2. Participants

## Required

- JDM: final authority and approval owner.
- Chief of Staff: coordinates review, prepares agenda, tracks open loops, and drafts outputs.

## As needed

- Developer: reviews technical, security, infrastructure, automation, repository, and MCP implications.
- Family Office: reviews stewardship, financial, property, advisor, governance, and risk implications.
- Digicom Architect: reviews Digicom, identity, interoperability, platform, embedded finance, and MVNO implications.
- BatasKo: reviews legal information, compliance, document organization, referral, and escalation implications.

Agents provide summaries and recommendations only. JDM approves consequential changes.

---

# 3. Cadence

Default cadence:

- Monthly.

Recommended timing:

- Last week of each month, after weekly review and before the next monthly planning cycle.

Event-triggered governance review should also occur when:

- A material decision is made or superseded.
- A policy conflict appears.
- A sensitive data issue appears.
- A future integration is proposed.
- A workflow proves too heavy, unsafe, or unclear.

---

# 4. Required Inputs

- `docs/mygene_constitution.md`
- `docs/knowledge_governance.md`
- `docs/memory_architecture.md`
- `docs/agent_interaction_model.md`
- `docs/agent_memory_handoff.md`
- `configs/access_policy.md`
- `memory/projects/project_registry.md`
- `vault/JDM Dashboard.md`
- `vault/Projects/Project Index.md`
- `vault/Decisions/Decision Index.md`
- Recent daily notes, weekly reviews, decision logs, and project notes

Do not access restricted paths or sensitive source documents unless JDM has approved a specific path and purpose.

---

# 5. Review Process

## Step 1: Prepare agenda

Identify:

- Governance items needing review.
- Policies that may need updates.
- Workflow issues discovered during use.
- Memory quality concerns.
- Project registry inconsistencies.
- Decision registry gaps.
- Access policy concerns.
- Unresolved escalations.

## Step 2: Review policies

Check:

- Are the constitution and governance docs still accurate?
- Are human approval rules clear?
- Are sensitivity classifications working?
- Are access policy boundaries still appropriate?

## Step 3: Review workflows

Check:

- Which workflows were run?
- Which workflows were skipped?
- Which workflows were too heavy?
- Which workflows produced useful outputs?
- Which need simplification?

## Step 4: Review memory quality

Check:

- Stale notes.
- Missing metadata.
- Unresolved open loops.
- Outdated assumptions.
- Duplicate or conflicting notes.
- Project notes needing updates.

## Step 5: Review registries

Check:

- Project Registry accuracy.
- Project Index usefulness.
- Decision Index completeness.
- Relationship Index gaps.
- Archive state.

## Step 6: Review future integration pressure

Check:

- Are any integrations being requested?
- Is governance ready for them?
- What data would be accessed?
- What approvals would be required?

No integration proceeds from this review without explicit JDM approval.

---

# 6. Approval Requirements

JDM approval is required before:

- Changing governance principles.
- Changing access policy.
- Superseding material decisions.
- Archiving historically important records.
- Promoting sensitive memory.
- Approving integrations or automation.
- Changing agent authority or boundaries.
- Sharing notes externally.
- Accessing restricted files or paths.

Approval should state:

- What is approved.
- Why it is approved.
- Scope and limits.
- Whether sensitive data is involved.
- Whether external action is authorized.

---

# 7. Outputs

Monthly Governance Review should produce:

- Governance Review Summary
- Policy update proposals
- Workflow improvement proposals
- Memory quality issues list
- Project registry update proposals
- Decision registry update proposals
- Access policy concerns
- Open escalations
- Approved changes
- Deferred items
- Recommended next actions

Recommended output location:

- `vault/Knowledge/` for general governance notes, or
- `vault/Decisions/` if a material decision is made, or
- `docs/` if a governance document is updated.

---

# 8. Completion Checklist

- [ ] Policies reviewed.
- [ ] Workflows reviewed.
- [ ] Memory quality reviewed.
- [ ] Project registry reviewed.
- [ ] Decision registry reviewed.
- [ ] Access policy reviewed.
- [ ] Knowledge governance reviewed.
- [ ] Open escalations identified.
- [ ] Required approvals recorded.
- [ ] Outputs created or updated.

---

# Status

Workflow status: Defined for v0.4 Workflow Execution.

Automation status: Not automated.

Primary owner: Chief of Staff.

Final authority: JDM.
