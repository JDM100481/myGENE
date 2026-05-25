# Obsidian Integration Strategy v2

## Purpose

Upgrade the Obsidian integration strategy using lessons learned from:

- Founder Profile
- Founder Operating Manual
- Project Registry
- Ecosystem Map
- Access Policy
- Foundation Baseline v0.1

This strategy retains the strengths of the original Obsidian integration strategy while adding operational hardening for Phase 2.

Assumptions:

- myGENE is the Digital Twin.
- Hermes is the runtime and orchestration layer.
- Obsidian is the primary human-readable knowledge repository.
- JDM remains in control.

This document is architecture-only. It contains no implementation code.

---

# 1. Objectives

The Obsidian integration should make myGENE knowledge inspectable, editable, durable, and useful to JDM.

Objectives:

1. Provide a human-readable knowledge repository for myGENE.
2. Preserve continuity across projects, decisions, meetings, relationships, documents, and daily operations.
3. Keep JDM in control of durable knowledge.
4. Separate raw capture from reviewed memory.
5. Make assumptions, decisions, source references, and sensitivity explicit.
6. Support daily briefing, weekly review, decision logging, meeting notes, and project tracking workflows.
7. Enable future retrieval by Hermes and myGENE agents without hiding knowledge in opaque systems.
8. Maintain privacy-by-default and documentation-before-automation principles.
9. Align vault access with the myGENE Access Policy.
10. Prevent premature integrations, cloud sync, or automation before governance is ready.

---

# 2. Architectural Principles

## Human-readable first

Obsidian stores knowledge in plain, inspectable notes that JDM can read, edit, correct, archive, or delete.

## Human remains in control

Agents may draft, summarize, suggest links, and recommend updates. JDM controls consequential decisions and sensitive durable memory.

## Documentation before automation

Workflows should be documented and used manually before being automated.

## Local-first by default

The vault starts local-first. No cloud sync, VPS mirroring, or external synchronization is assumed by default.

## Separation of capture and memory

Not everything captured becomes durable memory. Raw inputs flow through review before becoming long-term, project, relationship, decision, or document memory.

## Source-aware knowledge

Important notes should identify sources, dates, documents, meetings, agent outputs, or JDM decisions that informed them.

## Facts separate from assumptions

Notes should distinguish verified facts, assumptions, unknowns, drafts, and decisions.

## Privacy by default

Sensitive notes should be clearly labeled and access should be intentional. Private data should not be copied, synced, uploaded, or shared unnecessarily.

## MVP before scale

Start with a simple vault structure, templates, indexes, and manual review. Add automation only after workflows prove useful.

---

# 3. Relationship Between Hermes, myGENE, and Obsidian

## Hermes

Hermes is the runtime and orchestration layer.

Hermes should:

- Run agents.
- Coordinate workflows.
- Read relevant context when authorized.
- Draft notes, summaries, briefs, decisions, and follow-ups.
- Help retrieve and synthesize information.
- Recommend updates to myGENE memory and Obsidian.

Hermes should not silently create consequential durable memory, scan restricted paths, ingest private documents, sync vault contents, or take external action without approval.

## myGENE memory

myGENE memory is the curated continuity layer of the Digital Twin.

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

myGENE memory should be curated, scoped, durable, and used by agents to support continuity.

## Obsidian

Obsidian is the primary human-readable knowledge repository.

It should contain:

- Daily notes
- Meeting notes
- Project pages
- Decision records
- Relationship notes
- Asset and family office notes
- Legal notes and document summaries
- Digicom architecture and ecosystem notes
- Knowledge capture
- Inbox items awaiting review
- Templates and indexes
- Archive notes

Obsidian should be the place where JDM can inspect and edit the knowledge base directly.

## Information flow

Recommended capture flow:

```text
Capture → Inbox → Human / Agent Review → Obsidian Note → myGENE Memory Update if durable
```

Recommended retrieval flow:

```text
Task → Hermes / Agent → Relevant myGENE Memory → Relevant Obsidian Notes → Draft / Recommendation → Human Review
```

Recommended decision flow:

```text
Issue → Brief → Options → JDM Decision → Decision Note in Obsidian → Decision Memory Update
```

Recommended meeting flow:

```text
Meeting Context → Meeting Note → Decisions / Follow-ups / Risks → Project or Relationship Notes → Memory Updates if durable
```

---

# 4. Vault Operating Mode

## Local-first

The vault should begin as a local-first knowledge repository under the myGENE workspace unless JDM approves another location.

Default location for the current foundation:

```text
/home/jdm/Projects/mygene/vault/
```

Local-first means:

- Notes are readable on disk.
- JDM can inspect and edit them directly.
- No external system receives vault contents by default.
- Automation is not assumed.

## No cloud sync by default

Do not sync the vault to cloud folders by default.

Restricted or approval-required sync targets include:

- OneDrive
- Dropbox
- Google Drive
- iCloud Drive
- Obsidian Sync
- Syncthing
- Any other third-party or cloud sync provider

Cloud sync requires explicit approval and privacy review.

## No VPS mirroring by default

Do not mirror the vault to a VPS by default.

VPS mirroring requires:

- Documented purpose
- Approved security model
- Sensitive data review
- Access control plan
- Backup and retention rules
- JDM approval

## No external synchronization without approval

No external sync, upload, backup, publishing, or sharing should occur without explicit JDM approval.

This includes:

- GitHub
- Private Git remotes
- Cloud storage
- VPS servers
- Email attachments
- AI document ingestion services
- Search indexing services

## Git tracking considerations

Git can provide version history, but it can also preserve sensitive data forever.

Before Git-tracking vault contents, decide:

- Whether the vault contains sensitive notes
- Whether `.gitignore` rules are needed
- Whether only templates/indexes should be tracked
- Whether private notes should be excluded
- Whether history rewriting might ever be needed if sensitive data is committed
- Whether repository access is private and tightly controlled

Default recommendation:

- Track strategy documents and templates.
- Do not track sensitive personal, legal, financial, family, identity, or private relationship notes without explicit approval.
- Never commit secrets, credentials, private keys, or raw sensitive documents.

---

# 5. Vault Structure v2

Recommended vault structure:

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
├── Inbox/
├── Templates/
└── Archive/
```

## Daily Notes/

Purpose:

- Daily operating record.
- Priorities, briefings, follow-ups, open loops, work summaries, and memory update proposals.

Typical contents:

- Daily executive briefing
- Top priorities
- Meetings
- Follow-ups
- Decisions needed
- Risks and blockers
- End-of-day summary

Relationship to myGENE memory:

- Working record. Durable facts may later update project, decision, relationship, or document memory.

## Meetings/

Purpose:

- Meeting preparation, notes, decisions, follow-ups, and references.

Typical contents:

- Agenda
- Attendees
- Meeting notes
- Decisions
- Follow-ups
- Documents referenced
- Relationship updates

Relationship to myGENE memory:

- Source for project updates, relationship updates, decision records, and document memory.

## Projects/

Purpose:

- Project pages and continuity records.

Typical contents:

- Purpose
- Status
- Owner
- Milestones
- Risks and blockers
- Decisions
- Documents
- Related people and organizations
- Agent notes

Relationship to myGENE memory:

- Maps to project memory and the project registry.

## Decisions/

Purpose:

- Durable decision records.

Typical contents:

- Decision title
- Date
- Status
- Context
- Options considered
- Final decision
- Rationale
- Risks and tradeoffs
- Follow-up actions

Relationship to myGENE memory:

- Maps directly to decision memory.

## Relationships/

Purpose:

- Durable relationship context for people, organizations, vendors, advisors, collaborators, counterparties, and institutions.

Typical contents:

- Verified facts
- Role or organization type
- Communication preferences
- Interaction history
- Open loops
- Related projects and documents

Relationship to myGENE memory:

- Maps to relationship memory.

## Assets/

Purpose:

- Asset-related records, summaries, references, and stewardship context.

Typical contents:

- Asset summaries
- Property notes
- Liability references
- Insurance references
- Ownership document references
- Risk notes
- Advisor questions

Relationship to myGENE memory:

- Supports Family Office memory, document memory, decision memory, and project memory.

## Legal/

Purpose:

- Legal notes, issue spotting, document summaries, compliance checklists, referral packets, and escalation summaries.

Typical contents:

- BatasKo outputs
- AskAbogado referral packets
- DMCV escalation summaries
- Contract triage notes
- Legal document references
- Deadlines and obligations

Relationship to myGENE memory:

- Supports document memory, decision memory, relationship memory, legal workflows, and project memory.

## Digicom/

Purpose:

- Digicom ecosystem architecture and digital infrastructure notes.

Typical contents:

- Digicom ecosystem maps
- IAM.ME notes
- myCHAT notes
- Digizen ID notes
- Embedded finance architecture
- MVNO architecture
- Interoperability plans
- Privacy and identity notes

Relationship to myGENE memory:

- Supports project memory, decision memory, architecture memory, and ecosystem planning.

## Family Office/

Purpose:

- Stewardship, continuity, governance, financial organization, property review, and advisor-preparation notes.

Typical contents:

- Net worth summaries
- Asset inventories
- Liability summaries
- Cashflow reviews
- Property portfolio notes
- Governance notes
- Risk registers
- Advisor-ready briefs

Relationship to myGENE memory:

- Supports family office project memory, document memory, relationship memory, and decision memory.

## Knowledge/

Purpose:

- General knowledge base and reference material.

Typical contents:

- Research notes
- Frameworks
- Concepts
- Operating principles
- Reusable checklists
- Source summaries

Relationship to myGENE memory:

- May inform long-term memory, skills, workflows, and decision records after review.

## Inbox/

Purpose:

- Temporary capture area for unprocessed notes, snippets, imports, drafts, and ideas.

Typical contents:

- Quick captures
- Draft notes
- Imported snippets
- Unsorted ideas
- Agent outputs awaiting review
- Documents awaiting classification

Relationship to myGENE memory:

- Inbox items are not verified myGENE memory until reviewed.

## Templates/

Purpose:

- Reusable note templates.

Typical contents:

- Daily note template
- Meeting note template
- Project note template
- Decision note template
- Relationship note template
- Legal matter template
- Family Office review template
- Digicom architecture note template
- Document summary template
- Inbox capture template

Relationship to myGENE memory:

- Templates standardize note capture so future memory updates are more reliable.

## Archive/

Purpose:

- Store completed, superseded, obsolete, or no-longer-active notes without deleting them.

Typical contents:

- Completed project notes
- Superseded drafts
- Archived captures
- Old meeting notes no longer active
- Obsolete assumptions

Relationship to myGENE memory:

- Archive preserves history while keeping active memory cleaner.

---

# 6. Template Strategy

Templates should make notes consistent, reviewable, and safe for later retrieval.

## Daily Note Template

Purpose:

- Capture daily priorities, open loops, decisions, risks, and memory update proposals.

Core sections:

- Top Priorities
- Next Best Actions
- Meetings
- Follow-ups
- Decisions Needed
- Risks / Blockers
- Notes Captured
- Memory Updates Proposed
- End-of-Day Summary

## Meeting Note Template

Purpose:

- Convert meetings into structured context, decisions, follow-ups, and memory updates.

Core sections:

- Date
- Attendees
- Related Projects
- Related Relationships
- Purpose
- Agenda
- Notes
- Decisions
- Follow-ups
- Risks / Blockers
- Documents Referenced
- Memory Updates Proposed

## Project Note Template

Purpose:

- Maintain project continuity.

Core sections:

- Status
- Owner
- Strategic Category
- Priority
- Related Projects
- Purpose
- Current State
- Next Milestone
- Risks / Blockers
- Decisions
- Documents
- Relationships
- Agent Notes
- Open Questions

## Decision Note Template

Purpose:

- Preserve durable decisions, rationale, approval status, and consequences.

Core sections:

- Date
- Status
- Owner
- Related Projects
- Related Documents
- Context
- Options Considered
- Decision
- Rationale
- Risks / Tradeoffs
- Follow-up Actions
- Source Notes

## Relationship Note Template

Purpose:

- Maintain respectful, accurate, and useful relationship context.

Core sections:

- Type
- Role
- Related Projects
- Sensitivity
- Verified Facts
- Communication Preferences
- Interaction History
- Open Loops
- Related Documents
- Notes / Assumptions

## Legal Matter Template

Purpose:

- Support legal research, issue spotting, compliance checklists, referral preparation, and escalation summaries.

Core sections:

- Matter
- Jurisdiction
- Parties
- Known Facts
- Assumptions / Unknowns
- Legal Information
- Issues / Risks Spotted
- Documents Reviewed
- Deadlines / Urgency
- Questions for Counsel
- AskAbogado Referral Recommended
- DMCV Escalation Recommended
- Legal Advice Boundary

## Family Office Review Template

Purpose:

- Support stewardship, continuity, risk review, and advisor-ready preparation.

Core sections:

- Review Date
- Scope
- Assets Reviewed
- Liabilities Reviewed
- Cashflow Notes
- Property Notes
- Governance Notes
- Risks / Gaps
- Documents Needed
- Advisor Questions
- Decisions Needed
- Follow-ups

## Digicom Architecture Note Template

Purpose:

- Capture ecosystem, identity, platform, embedded finance, MVNO, interoperability, and integration architecture notes.

Core sections:

- Objective
- MVP Architecture
- Core Components
- Integration Points
- Identity / Privacy Notes
- Security / Compliance Notes
- Interoperability Risks
- Dependencies
- Decisions Needed
- Recommended Next Action

## Document Summary Template

Purpose:

- Summarize important documents without unnecessarily duplicating sensitive content.

Core sections:

- Document Title
- Document Type
- Source Location
- Date Added / Reviewed
- Status
- Sensitivity
- Summary
- Key Obligations / Deadlines
- Related People / Organizations
- Related Projects
- Related Decisions
- Questions / Risks

## Inbox Capture Template

Purpose:

- Capture raw notes safely before review.

Core sections:

- Capture Date
- Source
- Raw Note
- Possible Category
- Sensitivity Guess
- Review Needed
- Suggested Destination
- Action Needed

---

# 7. Metadata Standard

Each note should use consistent metadata when practical.

Recommended frontmatter fields:

```yaml
---
type: <daily | meeting | project | decision | relationship | asset | legal | digicom | family_office | knowledge | inbox | template | archive>
status: <draft | active | proposed | approved | rejected | deferred | superseded | archived>
sensitivity: <public | internal | private | sensitive | restricted>
created: YYYY-MM-DD
updated: YYYY-MM-DD
source: <manual | agent-draft | meeting | document | email | calendar | github | import | unknown>
review_status: <unreviewed | needs_review | reviewed | approved | rejected>
related_projects: []
related_people: []
related_documents: []
---
```

## Field meanings

- `type`: note category.
- `status`: lifecycle state.
- `sensitivity`: privacy and handling level.
- `created`: note creation date.
- `updated`: last meaningful update date.
- `source`: origin of note contents.
- `review_status`: human or agent review state.
- `related_projects`: linked projects.
- `related_people`: linked people or organizations.
- `related_documents`: linked source documents or summaries.

## Metadata rules

- Do not over-engineer metadata for simple notes.
- Use metadata for notes that may be retrieved, reviewed, archived, or linked later.
- Sensitive notes should always include `sensitivity` and `review_status`.
- Decision notes should always include `status` and `review_status`.

---

# 8. Sensitivity Classification

## Public

Definition:

- Information safe to share publicly.

Examples:

- Public project descriptions
- Published articles
- Non-sensitive architecture principles

Handling rules:

- May be referenced broadly.
- External sharing still requires context review.

## Internal

Definition:

- Non-public but low-risk internal working knowledge.

Examples:

- Draft workflows
- Internal project notes
- Non-sensitive planning notes

Handling rules:

- Keep inside the workspace unless sharing is approved.

## Private

Definition:

- Personal, relationship, operational, or business information that should not be public.

Examples:

- Private project context
- Relationship notes
- Internal meeting notes
- Non-public business ideas

Handling rules:

- Do not share externally without JDM approval.
- Retrieve only when task-relevant.

## Sensitive

Definition:

- Information that could cause personal, financial, legal, reputational, operational, or security harm if exposed.

Examples:

- Financial summaries
- Legal issue notes
- Family office records
- Property documents
- Identity information
- Private communications

Handling rules:

- Explicit approval required before external sharing.
- Use summaries and references instead of duplicating source documents where possible.
- Avoid cloud sync unless approved.
- Review before promoting to durable memory.

## Restricted

Definition:

- Highly sensitive information requiring strict handling.

Examples:

- Secrets
- API keys
- SSH keys
- Passwords
- Legal strategy
- Raw financial records
- Identity documents
- Medical records
- Family documents

Handling rules:

- Do not store secrets in notes.
- Do not ingest or duplicate without explicit approval.
- Do not sync externally.
- Do not upload to third-party services without explicit approval and documented purpose.
- Use read-only review mode unless edits are specifically authorized.

---

# 9. Review Cadence

## Daily inbox review

Purpose:

- Process Inbox captures and prevent raw notes from becoming unmanaged memory.

Review actions:

- Promote to appropriate folder.
- Mark as reviewed.
- Link to project, decision, relationship, or document notes.
- Archive or discard if not useful.
- Flag sensitive items for JDM approval.

## Weekly project review

Purpose:

- Maintain project continuity.

Review actions:

- Review project statuses.
- Update next milestones.
- Identify blockers and risks.
- Link decisions and documents.
- Identify specialist agent reviews needed.
- Update project registry when durable changes occur.

## Monthly relationship review

Purpose:

- Keep relationship memory accurate and respectful.

Review actions:

- Confirm important relationship facts.
- Remove or correct stale assumptions.
- Identify open loops.
- Link relationship notes to projects and documents.
- Escalate sensitive relationship notes for JDM review.

## Quarterly governance review

Purpose:

- Keep myGENE governance aligned with actual usage.

Review actions:

- Review constitution.
- Review founder profile and operating manual assumptions.
- Review access policy.
- Review agent boundaries.
- Review memory governance.
- Review archive and superseded decisions.
- Identify amendments needed.

---

# 10. Archive and Supersession Policy

## Completed projects

Completed projects should be moved or linked to:

```text
vault/Archive/Projects/
```

They should retain:

- Final status
- Completion date
- Key outcomes
- Decisions
- Documents
- Lessons learned
- Follow-up obligations

## Obsolete assumptions

Obsolete assumptions should not be silently deleted if they influenced prior decisions.

Recommended handling:

- Mark as obsolete.
- Link to corrected fact or decision.
- Move old assumption notes to Archive when no longer active.

## Superseded decisions

Superseded decisions should remain in `Decisions/` or be linked from `Archive/Decisions/` depending on usage.

They should include:

- Superseded status
- Superseded date
- Replacement decision
- Reason for supersession

Do not delete superseded decisions if they explain historical rationale.

## Archived captures

Inbox captures that have been processed should be:

- Promoted to a durable note, or
- Moved to `Archive/Inbox/`, or
- Deleted only with explicit approval if sensitive or no longer needed.

Raw captures should not remain indefinitely in Inbox.

---

# 11. Conflict Resolution Rules

When sources conflict, use this priority order:

1. JDM correction
2. Approved decision record
3. Current project memory
4. Reviewed Obsidian note
5. Raw inbox capture
6. Agent-generated draft

## Conflict handling process

1. Identify the conflict.
2. State the conflicting sources.
3. Apply the priority order.
4. If still uncertain, mark as unresolved.
5. Ask JDM for correction when the conflict affects decisions.
6. Update the relevant note or memory record after approval.

## Notes

- JDM correction overrides prior assumptions.
- Approved decision records govern project direction unless superseded.
- Raw inbox captures and agent drafts are not authoritative.
- Conflicts involving legal, financial, identity, privacy, or external commitments should be escalated.

---

# 12. Access Policy Alignment

This strategy must comply with:

```text
configs/access_policy.md
```

## Workspace boundary

Hermes may only work inside:

```text
/home/jdm/Projects/mygene
```

unless JDM explicitly approves another path.

## Document ingestion rules

Document ingestion must follow the Access Policy:

- Do not scan `/mnt/c`, external drives, Downloads, Desktop, Documents, or cloud folders by default.
- Do not read private files unless JDM gives a specific path.
- Do not delete, move, rename, or overwrite files without explicit approval.
- Do not upload files externally without approval.
- Secrets, keys, legal files, financial files, and family documents require explicit consent before access.
- Use read-only mode for document review unless JDM authorizes edits.

## Vault access rules

- Vault notes inside `/home/jdm/Projects/mygene/vault/` are within the myGENE workspace.
- Sensitive vault notes still require appropriate handling.
- Access inside the vault does not imply permission to access original source documents outside the workspace.
- Source document paths should be referenced carefully and accessed only with approval.

## External file rule

If a note references a file outside the workspace, Hermes must ask for explicit path-specific approval before opening it.

---

# 13. Index Strategy

Index notes provide navigation and reduce retrieval friction.

## Home

Purpose:

- Top-level vault landing page.

Should link to:

- JDM Dashboard
- Project Index
- Decision Index
- Relationship Index
- Legal Index
- Family Office Index
- Digicom Index
- Daily Notes
- Inbox

## JDM Dashboard

Purpose:

- Executive operating dashboard.

Should summarize or link to:

- Top priorities
- Current open loops
- Decisions needed
- Active projects
- Family Office items
- Digicom items
- Legal escalations
- Recent daily notes

## Project Index

Purpose:

- Central index of all project notes.

Should include:

- Project name
- Status
- Priority
- Owner
- Next milestone
- Related decisions

## Decision Index

Purpose:

- Central index of durable decisions.

Should include:

- Decision title
- Date
- Status
- Related project
- Supersession status

## Relationship Index

Purpose:

- Central index of relationship notes.

Should include:

- Person or organization
- Type
- Related projects
- Open loops
- Sensitivity

## Legal Index

Purpose:

- Central index of legal matters, document summaries, referral packets, and escalation summaries.

Should include:

- Matter name
- Status
- Jurisdiction
- Related parties
- Deadlines
- AskAbogado / DMCV status

## Family Office Index

Purpose:

- Central index of stewardship, asset, liability, property, governance, and advisor-related notes.

Should include:

- Topic
- Status
- Sensitivity
- Related assets
- Related advisors
- Open risks

## Digicom Index

Purpose:

- Central index of Digicom, IAM.ME, myCHAT, Digizen ID, embedded finance, MVNO, and interoperability notes.

Should include:

- Topic
- Status
- Related project
- Architecture area
- Decision needed
- Risk level

---

# 14. External Sharing Rules

External sharing requires JDM approval.

External sharing includes:

- Emailing notes
- Uploading notes
- Sharing files with lawyers, advisors, vendors, banks, agencies, counterparties, or collaborators
- Publishing notes
- Syncing notes to cloud services
- Submitting notes to AI, OCR, transcription, or document analysis services

Before sharing, identify:

1. Recipient or system
2. Files or notes to be shared
3. Purpose
4. Sensitivity level
5. Redactions needed
6. Legal, financial, privacy, or reputational risk
7. Whether professional review is required
8. Whether JDM has approved sharing

## Redaction rule

Sensitive notes should be redacted before sharing unless the full contents are required and approved.

## Legal and Family Office rule

Legal, financial, family office, property, identity, and family documents require explicit approval before external sharing.

---

# 15. Migration Plan

The migration from current myGENE documentation to Obsidian should be controlled and reviewable.

## Phase 1: Prepare vault structure

- Confirm vault location.
- Confirm folder structure v2.
- Add Templates and Archive folders.
- Keep existing README files concise and aligned.

## Phase 2: Add templates

- Create templates for daily notes, meetings, projects, decisions, relationships, legal matters, family office reviews, Digicom architecture notes, document summaries, and inbox captures.

## Phase 3: Add indexes

- Create Home.
- Create JDM Dashboard.
- Create Project Index.
- Create Decision Index.
- Create Relationship Index.
- Create Legal Index.
- Create Family Office Index.
- Create Digicom Index.

## Phase 4: Create project notes

- Create project notes from the Project Registry.
- Mark unknowns clearly.
- Link to ecosystem map and relevant memory records.

## Phase 5: Create initial decision records

- Create decision records for foundation baseline and approved Phase 2 choices.
- Link decisions to project notes.

## Phase 6: Test manual workflows

- Run daily briefing manually.
- Run weekly project review manually.
- Run decision logging manually.
- Run meeting notes manually.

## Phase 7: Review before integrations

- Review privacy rules.
- Review access policy compliance.
- Review sensitivity labels.
- Review whether any external sync is necessary.
- Approve or reject future integrations.

---

# 16. Phase 2 Rollout Sequence

Recommended order:

1. Strategy finalization
2. Templates
3. Indexes
4. Project notes
5. Decision logs
6. Daily briefing workflow
7. Weekly project review workflow
8. Meeting note workflow
9. Relationship tracking workflow
10. Human review of sensitivity and access rules
11. Review before integrations

## Phase 2 success criteria

Phase 2 is successful when:

- Vault structure v2 exists.
- Templates exist.
- Index notes exist.
- Project notes exist for registry projects.
- At least one decision log exists.
- Daily briefing workflow has been tested manually.
- Review cadence is established.
- Sensitive data handling rules are confirmed.
- No external integrations are added without approval.

---

# 17. Explicit Constraints

Until explicitly approved by JDM:

- No Gmail ingestion yet.
- No Calendar sync yet.
- No GitHub automation yet.
- No local document ingestion yet.
- No cloud sync yet.
- No VPS mirroring yet.
- No external synchronization yet.
- No automated scanning of private folders.
- No external AI document processing.
- No automatic promotion of Inbox content to durable memory.
- No automatic sharing of notes or documents.

---

# 18. Recommended Future Integrations

Future integrations should be added only after workflows are documented and JDM approval requirements are clear.

## GitHub

Purpose:

- Connect software development, repository decisions, issues, pull requests, release notes, and technical documentation to myGENE project memory.

Governance requirements:

- No destructive repository actions without approval.
- No credential storage in notes.
- Security and privacy review before automation.
- No GitHub automation until explicitly approved.

## Gmail

Purpose:

- Support communication review, follow-up tracking, relationship context, and document intake.

Governance requirements:

- No sending emails without JDM approval.
- No broad ingestion of private email without clear scope.
- Sensitive messages require careful handling.
- No Gmail ingestion until explicitly approved.

## Google Calendar

Purpose:

- Support daily briefing, meeting preparation, follow-up tracking, and weekly review.

Governance requirements:

- Calendar data should be used only for relevant briefings and meeting preparation.
- Private event details should not be unnecessarily exposed.
- No Calendar sync until explicitly approved.

## Local Document Ingestion

Purpose:

- Support document memory, legal review, family office organization, project documentation, and knowledge capture.

Governance requirements:

- Do not silently ingest sensitive documents.
- Preserve source references.
- Label sensitivity.
- Prefer summaries and metadata before full text extraction.
- Human review required before sharing or promoting sensitive document contents.
- No local document ingestion until explicitly approved.

---

# 19. Phase Recommendation

Obsidian integration v2 is appropriate for Phase 2 design.

Recommended first step:

- Finalize this strategy, then create Templates and Archive folders before connecting external integrations or automation.

Do not proceed to automated sync, ingestion, or external tool integration until governance, privacy labels, access policy alignment, and human review checkpoints are confirmed.
