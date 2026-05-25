# Agent Memory Handoff Standard

## Purpose

Standardize information exchange between all myGENE agents so context, decisions, risks, open loops, approvals, and memory updates remain clear, human-readable, and governed.

This standard applies to:

- Chief of Staff
- Developer
- Family Office
- Digicom Architect
- BatasKo

The handoff standard supports the myGENE principle that agents collaborate through shared memory while JDM remains in control.

This document is design-only. It contains no implementation code.

---

# 1. Core Principles

- Human remains in control.
- Hermes is the runtime and orchestration layer.
- myGENE is the identity, memory, and agent layer.
- Agents may summarize, recommend, and prepare handoffs.
- Agents do not make consequential decisions without JDM approval.
- Handoffs must separate verified facts from assumptions.
- Sensitive memory updates require approval.
- Handoffs should be concise, source-aware, and actionable.
- Raw notes are not durable memory until reviewed.

---

# 2. Required Handoff Structure

Every formal agent handoff should use this structure.

## 1. Context

Purpose:

- Explain the task, matter, project, or decision being handed off.
- State why the receiving agent is involved.
- Identify scope boundaries.

Include:

- Project or matter name
- Requesting agent
- Receiving agent
- Date
- Scope
- Known facts
- Assumptions / unknowns
- Sensitivity level

Required distinction:

- Verified facts
- Assumptions
- Unknowns

## 2. Decision History

Purpose:

- Preserve relevant prior decisions and rationale.
- Prevent agents from contradicting approved direction.

Include:

- Related decision records
- Approval status
- Superseded decisions
- Pending decisions
- Rationale already documented
- Constraints from prior decisions

If no decision record exists, state:

- No approved decision record found.

## 3. Current Status

Purpose:

- Give the receiving agent a concise state of play.

Include:

- Current status
- Latest known milestone
- Active blockers
- Recent changes
- Current owner
- Relevant project status from the Project Registry or vault note

Use placeholders where unknown.

## 4. Risks

Purpose:

- Make risks visible before the receiving agent recommends action.

Include:

- Privacy risks
- Legal risks
- Financial risks
- Security risks
- Identity risks
- Technical risks
- Operational risks
- Reputation risks
- Scope or complexity risks
- Unknowns that could change the recommendation

Risk statements should be practical and not speculative beyond available information.

## 5. Open Loops

Purpose:

- Identify unresolved items that require follow-up.

Include:

- Unanswered questions
- Missing documents
- Pending decisions
- Unassigned tasks
- Waiting-on items
- Required reviews
- Conflicts between sources

Open loops should include an owner when known.

## 6. Recommended Actions

Purpose:

- Provide practical next steps while preserving JDM approval boundaries.

Include:

- Recommended next action
- Responsible agent or human
- Expected outcome
- Dependencies
- Whether action is reversible
- Whether action requires approval

Agents must distinguish:

- Recommendation
- Approved action
- Pending approval

## 7. Required Approvals

Purpose:

- Identify what cannot proceed without JDM approval.

Include approvals needed for:

- External commitments
- Spending money
- Legal, tax, insurance, estate, investment, or financial actions
- Identity, authentication, authorization, privacy, or security changes
- Sharing private or sensitive data
- Contacting lawyers, advisors, vendors, institutions, counterparties, or external parties
- Uploading, syncing, or externally processing notes or documents
- Sensitive durable memory updates
- Irreversible technical or operational changes

Approval should specify:

- Decision or action being approved
- Scope of approval
- Conditions or exclusions
- Whether external sharing is authorized
- Whether professional review is required

## 8. References

Purpose:

- Make the handoff source-aware and retrievable.

Include links or paths to:

- Project notes
- Decision records
- Meeting notes
- Relationship notes
- Legal notes
- Family Office notes
- Digicom notes
- Source documents, only if access is approved
- Relevant workspace docs

Recommended references:

- `memory/projects/project_registry.md`
- `docs/memory_architecture.md`
- `docs/agent_interaction_model.md`
- `docs/obsidian_integration_strategy_v2.md`
- `configs/access_policy.md`
- Relevant notes in `vault/`

Do not open or reference restricted external source files unless JDM has approved the path and purpose.

## 9. Memory Updates

Purpose:

- Identify what should be updated after the task or handoff.

Include proposed updates to:

- Long-term memory
- Project memory
- Relationship memory
- Decision memory
- Document memory
- Vault notes
- Project Registry
- Decision Index
- Relationship Index

Each proposed update should state:

- Proposed memory target
- Fact or update to add
- Source basis
- Sensitivity level
- Review status
- Whether JDM approval is required

Sensitive updates remain proposed until approved.

---

# 3. Ownership

## Chief of Staff

Primary owner of cross-agent handoff coordination.

Responsibilities:

- Prepare general handoff packets.
- Identify receiving agent.
- Track open loops and approval needs.
- Ensure decision history and references are included.
- Coordinate updates after review.
- Escalate ambiguity to JDM.

## Developer

Owner of technical, repository, infrastructure, security, automation, and MCP-related handoff context.

Responsibilities:

- Document technical status and risks.
- Identify implementation dependencies.
- Flag security, credential, privacy, or destructive-action risks.
- Avoid adding automation when the phase is documentation-only.

## Family Office

Owner of stewardship, asset, liability, cashflow, property, advisor-preparation, governance, and financial-operations handoff context.

Responsibilities:

- Identify financial, property, governance, and advisor-related risks.
- Keep sensitive financial and family context protected.
- Prepare advisor-ready summaries without taking external action.
- Escalate legal, tax, investment, insurance, estate, or external institution matters.

## Digicom Architect

Owner of Digicom, IAM.ME, myCHAT, Digizen ID, embedded finance, MVNO, identity, interoperability, privacy, and ecosystem architecture handoff context.

Responsibilities:

- Separate MVP architecture from future-state architecture.
- Identify identity, privacy, telecom, regulated finance, and platform risks.
- Escalate regulated or external commitments.
- Coordinate with Developer, BatasKo, and Family Office when needed.

## BatasKo

Owner of legal research, legal information, issue spotting, document organization, compliance checklist, referral preparation, AskAbogado packet, and DMCV escalation handoff context.

Responsibilities:

- Distinguish legal information from final legal advice.
- Preserve jurisdiction, source, date, party, clause, and document references when available.
- Identify when professional legal review is required.
- Prepare referral or escalation summaries only with approved scope.
- Avoid implying attorney-client relationship unless confirmed by counsel.

---

# 4. Update Responsibilities

Agents are responsible for proposing updates, not silently promoting unreviewed information into durable memory.

## During handoff

The sending agent should:

- Summarize the task and context.
- State current facts, assumptions, and unknowns.
- Link relevant notes and documents.
- Identify decisions and approvals needed.
- Propose memory updates.

The receiving agent should:

- Confirm scope.
- Identify missing context.
- Review risks and approval boundaries.
- Add domain-specific analysis.
- Return recommendations and proposed updates.

## After handoff

The coordinating agent should:

- Reconcile recommendations.
- Update relevant vault notes if approved.
- Propose memory updates for JDM review.
- Log material decisions in the decision system.
- Keep open loops visible.

---

# 5. Handoff Rules

A handoff is required when:

- A task crosses agent domains.
- A recommendation depends on legal, financial, technical, identity, privacy, security, or family office context.
- A project decision requires multiple perspectives.
- A current task may conflict with prior decisions.
- An agent lacks sufficient domain context.
- Sensitive data or external action may be involved.

Handoff rules:

1. Use the required nine-part structure.
2. Include only task-relevant information.
3. Separate verified facts from assumptions.
4. Identify sensitivity level.
5. Include approval requirements before recommendations.
6. Do not expose unnecessary private information.
7. Do not access restricted files unless approved.
8. Do not take external action through a handoff.
9. Return recommendations in a human-readable format.
10. Keep JDM as final authority.

---

# 6. Escalation Rules

Escalate to JDM when:

- The handoff requires external action.
- Approval scope is unclear.
- Sources conflict and the conflict affects a decision.
- Sensitive durable memory is proposed.
- Legal, tax, insurance, estate, investment, telecom, regulated finance, privacy, identity, or security issues are involved.
- The task may require professional review.
- A file path is outside `/home/jdm/Projects/mygene`.
- A source document appears sensitive.
- The action could delete, move, rename, overwrite, upload, sync, or externally share files.
- The recommendation may create obligations, commitments, costs, or reliance by external parties.

Escalation summary should include:

- What needs approval
- Why approval is needed
- Recommended scope
- Sensitivity concern
- Risks if approved
- Risks if not approved
- Next safe action

---

# 7. Approval Checkpoints

Approval checkpoints must appear before:

- Decision finalization
- External communication
- Legal or financial conclusions
- Sharing private notes or documents
- Updating sensitive memory
- Moving from draft to approved decision
- Superseding a prior decision
- Archiving material decisions
- Changing access, privacy, security, or identity boundaries
- Any automation, integration, ingestion, sync, or deployment not already approved

Approval status values:

- Not required
- Required before action
- Requested
- Approved
- Rejected
- Deferred
- Conditional

---

# 8. Memory Synchronization Expectations

Memory synchronization is manual and governed in this phase.

## What synchronization means

Synchronization means ensuring that related knowledge surfaces remain consistent after review:

- Vault notes
- Project Registry
- Decision records
- Relationship records
- Memory architecture documents
- Agent handoff summaries
- Release reports

## What synchronization does not mean

Synchronization does not mean:

- Automatic ingestion
- Cloud sync
- Gmail sync
- Calendar sync
- GitHub automation
- Document scanning
- VPS mirroring
- Autonomous memory promotion
- External AI processing

## Synchronization expectations

After a material handoff:

1. Identify whether memory updates are needed.
2. Propose updates with source basis.
3. Mark sensitivity level.
4. Get JDM approval where required.
5. Update the relevant vault note or memory file.
6. Link the update to any decision record.
7. Preserve previous rationale if superseded.
8. Keep raw captures separate from reviewed memory.

---

# 9. Standard Handoff Template

Use this structure for future handoff notes.

```text
# Agent Memory Handoff: <Topic>

Date:
Sending Agent:
Receiving Agent:
Sensitivity:
Review Status:

## 1. Context

## 2. Decision History

## 3. Current Status

## 4. Risks

## 5. Open Loops

## 6. Recommended Actions

## 7. Required Approvals

## 8. References

## 9. Memory Updates
```

This template is a documentation pattern, not implementation code.

---

# 10. Status

Standard status: Active for myGENE v0.3 Knowledge Operating System.

Automation status: Not automated.

Primary coordination owner: Chief of Staff.

Final authority: JDM.
