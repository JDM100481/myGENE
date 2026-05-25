# Obsidian Integration Strategy

## Purpose

Define how Obsidian serves as the primary human-readable knowledge repository for myGENE.

Assumptions:

- myGENE is the Digital Twin.
- Hermes is the runtime.
- Obsidian is the knowledge repository.
- Human remains in control.

This document is design-only. It contains no implementation code.

---

# 1. Objectives

The Obsidian integration should make myGENE knowledge inspectable, editable, durable, and useful to JDM.

Objectives:

1. Provide a human-readable knowledge repository for myGENE.
2. Preserve continuity across projects, decisions, meetings, relationships, documents, and daily operations.
3. Keep JDM in control of durable knowledge.
4. Separate raw capture from reviewed memory.
5. Make assumptions, decisions, and source references explicit.
6. Support daily briefing, weekly review, decision logging, and meeting notes workflows.
7. Enable future retrieval by Hermes and myGENE agents without hiding knowledge in opaque systems.
8. Maintain privacy-by-default and documentation-before-automation principles.

---

# 2. Architectural Principles

## Human-readable first

Obsidian should store knowledge in plain, inspectable notes that JDM can read, edit, correct, archive, or delete.

## Human remains in control

Agents may draft, summarize, suggest links, and recommend updates. JDM controls consequential decisions and sensitive durable memory.

## Documentation before automation

Workflows should be documented and used manually before being automated.

## Separation of capture and memory

Not everything captured becomes durable memory.

Raw inputs should flow through review before becoming long-term, project, relationship, decision, or document memory.

## Source-aware knowledge

Important notes should identify sources, dates, documents, meetings, or agent outputs that informed them.

## Facts separate from assumptions

Notes should distinguish verified facts, assumptions, unknowns, and decisions.

## Privacy by default

Sensitive notes should be clearly labeled and access should be intentional. Private data should not be copied, synced, or shared unnecessarily.

## MVP before scale

Start with a simple vault structure and manual review. Add automation only after workflows prove useful.

---

# 3. Relationship Between Hermes and Obsidian

## Hermes

Hermes is the runtime and orchestration layer.

Hermes should:

- Run agents.
- Coordinate workflows.
- Read relevant context when authorized.
- Draft notes, summaries, briefs, decisions, and follow-ups.
- Help retrieve and synthesize information.
- Recommend updates to memory and Obsidian.

Hermes should not silently create consequential durable memory or take external action without approval.

## myGENE memory

myGENE memory is the structured continuity layer of the Digital Twin.

It should contain:

- Durable founder context
- Project memory
- Relationship memory
- Decision memory
- Document memory
- Agent operating context
- Governance rules
- Current project registry
- Human-approved facts and assumptions

myGENE memory should be curated, scoped, and used by agents to support continuity.

## Obsidian

Obsidian is the primary human-readable knowledge repository.

It should contain:

- Daily notes
- Meeting notes
- Project notes
- Decision records
- Relationship notes
- Asset and family office notes
- Legal notes and document summaries
- Digicom architecture and ecosystem notes
- Knowledge capture
- Inbox items awaiting review

Obsidian should be the place where JDM can inspect and edit the knowledge base directly.

## What belongs in myGENE memory

myGENE memory should hold structured, durable, agent-relevant context such as:

- Founder profile
- Founder operating manual
- Project registry
- Agent definitions
- Governance rules
- Durable decisions
- Stable preferences
- Current project status
- Known risks and blockers
- Document summaries and references
- Relationship context needed for workflows

## What belongs in Obsidian

Obsidian should hold the broader human-readable knowledge system:

- Notes and source material
- Daily and meeting logs
- Drafts and reviewed summaries
- Research notes
- Project pages
- Decision records
- Relationship pages
- Legal and family office notes
- Architecture maps
- Inbox captures
- Links between related knowledge

## Information flow

Recommended information flow:

```text
Capture → Inbox → Human / Agent Review → Obsidian Note → myGENE Memory Update if durable
```

For retrieval:

```text
Task → Hermes / Agent → Relevant myGENE Memory → Relevant Obsidian Notes → Draft / Recommendation → Human Review
```

For decisions:

```text
Issue → Brief → Options → JDM Decision → Decision Note in Obsidian → Decision Memory Update
```

For meetings:

```text
Meeting Context → Meeting Note → Decisions / Follow-ups / Risks → Project or Relationship Notes → Memory Updates if durable
```

---

# 4. Vault Structure

Recommended Obsidian vault structure:

```text
vault/
├── Daily Notes/
├── Meetings/
├── Projects/
├── Decisions/
├── Relationships/
├── Assets/
├── Legal/
├── Digicom/
├── Family Office/
├── Knowledge/
└── Inbox/
```

## Daily Notes/

Purpose:

- Daily operating record.
- Priorities.
- Briefings.
- Follow-ups.
- Open loops.
- Work log summaries.
- Links to meetings, decisions, and projects.

Use for:

- Daily briefing workflow.
- End-of-day review.
- Capturing what changed today.

## Meetings/

Purpose:

- Meeting preparation, notes, decisions, follow-ups, and references.

Use for:

- Agendas.
- Attendee context.
- Discussion notes.
- Action items.
- Decisions made.
- Documents referenced.
- Relationship updates.

## Projects/

Purpose:

- Project pages and project continuity.

Use for:

- Project overview.
- Status.
- Objectives.
- Milestones.
- Risks.
- Blockers.
- Decisions.
- Related documents.
- Related people and organizations.

## Decisions/

Purpose:

- Durable decision records.

Use for:

- Decision title.
- Date.
- Status.
- Context.
- Options considered.
- Final decision.
- Rationale.
- Risks.
- Follow-ups.
- Related projects, documents, and relationships.

## Relationships/

Purpose:

- People, organizations, advisors, vendors, collaborators, counterparties, and institutions.

Use for:

- Relationship context.
- Roles.
- Communication preferences.
- Interaction history.
- Open loops.
- Related projects.
- Related documents.

## Assets/

Purpose:

- Asset-related records, summaries, and references.

Use for:

- Asset inventory notes.
- Property summaries.
- Liability references.
- Insurance references.
- Ownership documents.
- Financial stewardship notes.

Sensitive financial or ownership details require clear privacy labeling.

## Legal/

Purpose:

- Legal notes, issue spotting, document summaries, compliance checklists, referral packets, and escalation summaries.

Use for:

- BatasKo outputs.
- AskAbogado referral packets.
- DMCV escalation summaries.
- Contract triage notes.
- Legal document references.
- Deadlines and obligations.

Legal notes must distinguish legal information from legal advice.

## Digicom/

Purpose:

- Digicom ecosystem architecture and related digital infrastructure notes.

Use for:

- Digicom ecosystem maps.
- IAM.ME notes.
- myCHAT notes.
- Digizen ID notes.
- Embedded finance architecture.
- MVNO architecture.
- Interoperability plans.
- Privacy and identity architecture.

## Family Office/

Purpose:

- Stewardship, continuity, governance, asset/liability/cashflow/property review, and advisor-ready preparation.

Use for:

- Net worth review summaries.
- Asset and liability summaries.
- Cashflow notes.
- Property portfolio notes.
- Governance notes.
- Advisor questions.
- Risk registers.

## Knowledge/

Purpose:

- General knowledge base and reference material.

Use for:

- Research notes.
- Frameworks.
- Concepts.
- Operating principles.
- Reusable knowledge that does not belong to a single project.

## Inbox/

Purpose:

- Temporary capture area for unprocessed notes.

Use for:

- Quick captures.
- Unsorted ideas.
- Imported snippets.
- Draft summaries.
- Items awaiting review.

Inbox items should not be treated as verified durable memory until reviewed.

---

# 5. Memory Mapping

## Long-Term Memory

myGENE location:

- `memory/long_term/`

Obsidian location:

- `Knowledge/Founder Profile - JDM.md`
- `Knowledge/Founder Operating Manual.md`
- `Knowledge/myGENE Constitution.md`

Purpose:

- Stable founder context, values, preferences, principles, non-negotiables, and operating model.

Update rule:

- Update only when JDM confirms durable facts, preferences, or corrections.

## Project Memory

myGENE location:

- `memory/projects/`

Obsidian location:

- `Projects/`
- `Digicom/` for Digicom-specific projects
- `Family Office/` for family office and stewardship projects

Purpose:

- Project status, objectives, risks, blockers, milestones, owners, dependencies, and next steps.

Update rule:

- Update after meaningful project changes, decisions, milestone changes, or risk changes.

## Relationship Memory

myGENE location:

- `memory/relationships/`

Obsidian location:

- `Relationships/`

Purpose:

- Durable context about people, organizations, vendors, advisors, counterparties, collaborators, and institutions.

Update rule:

- Update only for confirmed relationship facts, communication preferences, roles, obligations, or important interaction history.

## Decision Memory

myGENE location:

- `memory/decisions/`

Obsidian location:

- `Decisions/`

Purpose:

- Durable decisions, rationale, alternatives, approval status, consequences, and links to projects or documents.

Update rule:

- Update whenever JDM makes a material decision or supersedes a prior decision.

## Document Memory

myGENE location:

- `memory/documents/`

Obsidian location:

- `Legal/`
- `Assets/`
- `Family Office/`
- `Projects/`
- `Knowledge/`

Purpose:

- Metadata, summaries, source references, obligations, risks, deadlines, and related projects or people.

Update rule:

- Update when an important document is added, reviewed, summarized, signed, superseded, archived, or linked to a decision.

---

# 6. Daily Note Workflow

## Purpose

Create a daily operating record that supports prioritization, continuity, and review.

## Inputs

- Current priorities
- Project registry
- Open loops
- Meetings
- Decisions needed
- Risks and blockers
- Follow-ups
- Inbox items

## Recommended daily note sections

```text
# Daily Note: YYYY-MM-DD

## Top Priorities

## Next Best Actions

## Meetings

## Follow-ups

## Decisions Needed

## Risks / Blockers

## Notes Captured

## Memory Updates Proposed

## End-of-Day Summary
```

## Review rule

Daily notes may contain raw observations. Only durable facts should be promoted to myGENE memory after review.

---

# 7. Meeting Note Workflow

## Purpose

Convert meetings into structured context, decisions, follow-ups, and memory updates.

## Inputs

- Meeting purpose
- Attendees
- Related project or relationship notes
- Documents or agenda items
- Prior decisions
- Open questions

## Recommended meeting note sections

```text
# Meeting: <Title>

Date:
Attendees:
Related Projects:
Related Relationships:

## Purpose

## Agenda

## Notes

## Decisions

## Follow-ups

## Risks / Blockers

## Documents Referenced

## Memory Updates Proposed
```

## Review rule

Meeting notes should be reviewed before extracting durable decisions, relationship updates, project updates, or document memory.

---

# 8. Decision Logging Workflow

## Purpose

Preserve durable decisions, rationale, and approval status.

## Inputs

- Decision issue
- Context
- Options considered
- Risks and tradeoffs
- Recommendation
- JDM approval or rejection
- Related documents and projects

## Recommended decision note sections

```text
# Decision: <Title>

Date:
Status: Proposed | Approved | Rejected | Deferred | Superseded
Owner:
Related Projects:
Related Documents:

## Context

## Options Considered

## Decision

## Rationale

## Risks / Tradeoffs

## Follow-up Actions

## Source Notes
```

## Review rule

Only JDM-approved or explicitly recorded decisions should be treated as durable decision memory.

---

# 9. Relationship Tracking Workflow

## Purpose

Maintain useful, respectful, and accurate relationship context.

## Inputs

- Confirmed relationship facts
- Roles
- Communication preferences
- Meeting notes
- Agreements or obligations
- Follow-ups
- Related documents

## Recommended relationship note sections

```text
# Relationship: <Person or Organization>

Type:
Role:
Related Projects:
Sensitivity:

## Verified Facts

## Communication Preferences

## Interaction History

## Open Loops

## Related Documents

## Notes / Assumptions
```

## Review rule

Do not store gossip, unverified sensitive claims, temporary emotional impressions, or private information without a clear purpose and approval.

---

# 10. Project Tracking Workflow

## Purpose

Maintain project continuity across planning, execution, decisions, documents, risks, and agents.

## Inputs

- Project registry
- Project objectives
- Related decisions
- Related documents
- Related people and organizations
- Risks and blockers
- Milestones
- Agent updates

## Recommended project note sections

```text
# Project: <Name>

Status:
Owner:
Strategic Category:
Priority:
Related Projects:

## Purpose

## Current State

## Next Milestone

## Risks / Blockers

## Decisions

## Documents

## Relationships

## Agent Notes

## Open Questions
```

## Review rule

Project notes should be updated after meaningful project changes, not every minor interaction.

---

# 11. Knowledge Capture Workflow

## Purpose

Capture useful knowledge without immediately treating it as verified memory.

## Inputs

- Ideas
- Research snippets
- Articles
- Drafts
- Agent outputs
- Meeting fragments
- Imported notes
- Voice or quick captures

## Flow

```text
Capture → Inbox → Review → Link → Promote or Archive
```

## Review outcomes

An inbox item may become:

- A project note
- A decision note
- A relationship note
- A document summary
- A legal note
- A family office note
- A Digicom architecture note
- General knowledge
- Archived / discarded

## Review rule

Inbox content is not verified memory until reviewed.

---

# 12. Retrieval Workflow

## Purpose

Retrieve only relevant knowledge for the current task.

## Inputs

- Current task
- Relevant project
- Relevant person or organization
- Relevant document
- Relevant decision
- Timeframe
- Sensitivity level

## Retrieval sequence

1. Identify task scope.
2. Check relevant myGENE memory category.
3. Retrieve relevant Obsidian notes.
4. Prefer summaries and metadata before full source documents.
5. Identify facts, assumptions, decisions, and unknowns.
6. Cite note titles or document references where practical.
7. Use retrieved context to draft output.
8. Ask for approval before external action or sensitive updates.

## Retrieval rule

Do not load unrelated sensitive context simply because it exists.

---

# 13. Human Review Workflow

## Purpose

Keep JDM in control of durable knowledge and consequential action.

## Review triggers

Human review is required before:

- Promoting sensitive notes to long-term memory.
- Creating durable relationship-sensitive notes.
- Logging major decisions.
- Sharing private information externally.
- Sending communications.
- Contacting lawyers, advisors, vendors, banks, agencies, or counterparties.
- Adding automation.
- Connecting external integrations.
- Importing large document sets.

## Review states

Recommended states:

- Draft
- Needs Review
- Approved
- Rejected
- Deferred
- Superseded

## Review rule

Agents may propose changes. JDM approves consequential updates.

---

# 14. Governance Rules

1. JDM remains the final authority.
2. Obsidian is the human-readable knowledge repository.
3. myGENE memory stores curated, durable, agent-relevant context.
4. Hermes runs agents and workflows but does not silently authorize external action.
5. Sensitive notes require explicit purpose and approval.
6. Facts, assumptions, unknowns, and decisions must be separated.
7. External actions require JDM approval.
8. Legal information must not be treated as final legal advice.
9. Financial and family office notes must not be treated as execution instructions.
10. Identity, privacy, security, and regulated workflows require escalation.
11. Automation should follow documented workflows, not precede them.
12. Notes should link to related projects, decisions, relationships, and documents where useful.

---

# 15. Privacy Rules

## Default privacy posture

Privacy by default.

## Sensitive categories

Treat the following as sensitive:

- Identity information
- Legal documents
- Financial records
- Tax, insurance, estate, and investment records
- Family office records
- Property documents
- Relationship-sensitive notes
- Health or medical information
- Credentials and secrets
- Private communications
- Vendor, advisor, or counterparty records
- User data from digital platforms

## Privacy requirements

- Do not store secrets in notes.
- Do not duplicate sensitive source documents unnecessarily.
- Prefer references and summaries over full sensitive document copies.
- Label sensitive notes clearly.
- Do not sync sensitive notes to unapproved systems.
- Do not share notes externally without JDM approval.
- Do not use private data in AI workflows unless necessary and approved.
- Keep document references traceable.
- Review sensitive memory before promoting it to durable myGENE memory.

---

# 16. Recommended Future Integrations

Future integrations should be added only after workflows are documented and JDM approval requirements are clear.

## GitHub

Purpose:

- Connect software development, repository decisions, issues, pull requests, release notes, and technical documentation to myGENE project memory.

Potential flow:

- Repository activity → Project note updates → Decision logs for major technical choices → Developer agent review.

Governance requirements:

- No destructive repository actions without approval.
- No credential storage in notes.
- Security and privacy review before automation.

## Gmail

Purpose:

- Support communication review, follow-up tracking, relationship context, and document intake.

Potential flow:

- Email capture → Inbox → Human review → Meeting, relationship, project, legal, or family office note.

Governance requirements:

- No sending emails without JDM approval.
- No broad ingestion of private email without clear scope.
- Sensitive messages require careful handling.

## Google Calendar

Purpose:

- Support daily briefing, meeting preparation, follow-up tracking, and weekly review.

Potential flow:

- Calendar events → Daily note → Meeting note templates → Follow-up items → Project or relationship updates.

Governance requirements:

- Calendar data should be used only for relevant briefings and meeting preparation.
- Private event details should not be unnecessarily exposed.

## Local Document Ingestion

Purpose:

- Support document memory, legal review, family office organization, project documentation, and knowledge capture.

Potential flow:

- Local document → Document summary → Metadata and source reference → Legal / Assets / Family Office / Projects note → Memory update if durable.

Governance requirements:

- Do not silently ingest sensitive documents.
- Preserve source references.
- Label sensitivity.
- Prefer summaries and metadata before full text extraction.
- Human review required before sharing or promoting sensitive document contents.

---

# Phase Recommendation

Obsidian integration is appropriate for Phase 2 design.

Recommended first step:

- Create the Obsidian vault structure and note templates before connecting external integrations or automation.

Do not proceed to automated sync, ingestion, or external tool integration until governance, privacy labels, and human review checkpoints are defined.
