# Knowledge Governance

## Purpose

Define governance rules for the myGENE Knowledge Operating System.

This guide governs how myGENE organizes, reviews, classifies, archives, supersedes, resolves conflicts, shares, and protects human-readable knowledge.

myGENE is the identity, memory, and agent layer. Hermes is the runtime and orchestration layer. JDM remains in control.

This document is design-only. It contains no implementation code.

---

# 1. Ownership Model

## Final authority

JDM is the final authority for:

- Durable memory updates
- Consequential decisions
- Sensitive knowledge classification
- External sharing
- Legal, financial, family office, identity, privacy, security, and governance actions
- Superseding or archiving material decisions
- Approving future integrations or automation

## Knowledge system owner

The myGENE Knowledge Operating System is owned by JDM and maintained through human-readable documentation.

Agents may help by:

- Drafting notes
- Summarizing context
- Proposing links
- Identifying conflicts
- Flagging risks
- Proposing memory updates
- Preparing review packets

Agents may not silently promote raw notes, assumptions, or sensitive information into durable memory.

## Agent ownership roles

### Chief of Staff

Owns cross-agent coordination, daily and weekly review flow, open loops, decision preparation, and handoff completeness.

### Developer

Owns technical, repository, infrastructure, security, automation, MCP, and implementation-readiness knowledge.

### Family Office

Owns stewardship, asset, liability, cashflow, property, governance, advisor-preparation, and risk-review knowledge.

### Digicom Architect

Owns Digicom, IAM.ME, myCHAT, Digizen ID, identity, interoperability, embedded finance, MVNO, and ecosystem architecture knowledge.

### BatasKo

Owns legal research, legal information, issue spotting, compliance checklist, document organization, referral preparation, and DMCV escalation context.

BatasKo does not provide final legal advice and does not replace licensed counsel.

---

# 2. Review Cadence

## Daily inbox review

Purpose:

- Process raw captures before they become stale or misleading.

Review actions:

- Classify inbox notes.
- Mark sensitivity.
- Promote useful notes to the correct vault folder.
- Archive low-value or obsolete captures.
- Propose memory updates where durable value exists.
- Escalate sensitive items to JDM.

## Weekly project review

Purpose:

- Maintain project continuity.

Review actions:

- Review active project notes.
- Update milestones and open questions.
- Review blockers and risks.
- Link decisions and relationship notes.
- Update Project Index placeholders.
- Propose Project Registry updates only when documented or approved.

## Monthly relationship review

Purpose:

- Keep relationship memory accurate, respectful, and useful.

Review actions:

- Confirm important relationship facts.
- Remove or correct stale assumptions.
- Review open loops.
- Link relationships to projects and decisions.
- Confirm sensitivity levels.

## Quarterly governance review

Purpose:

- Keep myGENE governance aligned with real usage.

Review actions:

- Review constitution.
- Review memory architecture.
- Review access policy.
- Review Obsidian strategy.
- Review agent boundaries.
- Review knowledge governance.
- Review archive and supersession practices.
- Identify amendments needed.

## Event-triggered review

Perform a review when:

- A material decision is made.
- A decision is superseded.
- A legal, financial, identity, privacy, security, or external commitment issue appears.
- A project changes status.
- A sensitive note is created.
- A conflict is discovered.
- Future automation or integration is proposed.

---

# 3. Sensitivity Classification

Every important note should include a sensitivity classification when practical.

Allowed levels:

- Public
- Internal
- Private
- Sensitive
- Restricted

## Public

Definition:

- Information safe to share publicly.

Examples:

- Public project descriptions
- Published materials
- Non-sensitive architecture principles

Handling rules:

- May be referenced broadly.
- Still review context before external sharing.
- Do not assume public status for mixed-content notes.

## Internal

Definition:

- Non-public but low-risk internal working knowledge.

Examples:

- Draft workflows
- Internal project planning notes
- Non-sensitive operating principles

Handling rules:

- Keep inside the myGENE workspace unless sharing is approved.
- Review before promotion to durable memory.

## Private

Definition:

- Personal, relationship, operational, or business information that should not be public.

Examples:

- Relationship notes
- Internal meeting notes
- Non-public business ideas
- Private project context

Handling rules:

- Do not share externally without JDM approval.
- Retrieve only when task-relevant.
- Avoid unnecessary detail.

## Sensitive

Definition:

- Information that could cause personal, financial, legal, reputational, operational, privacy, or security harm if exposed.

Examples:

- Financial summaries
- Legal issue notes
- Family office records
- Property documents
- Identity-related notes
- Private communications

Handling rules:

- Explicit approval required before external sharing.
- Prefer summaries and references over duplicating source documents.
- Review before promoting to durable memory.
- Avoid cloud sync unless approved.

## Restricted

Definition:

- Highly sensitive information requiring strict handling.

Examples:

- Secrets
- API keys
- SSH keys
- Passwords
- Raw financial records
- Identity documents
- Medical records
- Family documents
- Legal strategy

Handling rules:

- Do not store secrets in notes.
- Do not ingest or duplicate without explicit approval.
- Do not sync externally.
- Do not upload to third-party systems.
- Use read-only review mode unless edits are specifically authorized.
- Ask JDM before accessing or processing.

---

# 4. Archive Policy

The archive preserves historical continuity without cluttering active memory.

Archive notes when:

- A project is completed or inactive.
- A decision is superseded and no longer needs active visibility.
- A capture has been processed.
- A draft is obsolete but historically relevant.
- An assumption has been replaced by a verified fact.
- A matter is closed but may need future reference.

Do not archive notes when:

- They still govern current behavior.
- They contain unresolved obligations.
- They are under active review.
- They are referenced by active projects.
- Archiving would hide a current risk.

Archived notes should retain:

- Final status
- Archive date
- Reason for archiving
- Links to replacement notes if any
- Related decisions
- Related projects
- Remaining obligations if any

Default archive location:

- `vault/Archive/`

Do not delete archived notes solely because they are old. Deletion of sensitive or historically important notes requires JDM approval.

---

# 5. Supersession Policy

Supersession occurs when a newer approved note, decision, or memory record replaces an older one.

Supersession applies to:

- Decision records
- Project direction
- Assumptions
- Governance rules
- Workflows
- Agent instructions
- Memory records
- Strategy documents

Supersession steps:

1. Identify the old record.
2. Identify the replacement record.
3. State why supersession is needed.
4. Mark the old record as superseded.
5. Link old record to new record.
6. Link new record to old record.
7. Preserve historical rationale.
8. Update indexes if needed.
9. Update memory only after review.

Superseded material should not be silently deleted if it explains past decisions or context.

Recommended supersession fields:

- Status: superseded
- Superseded date: YYYY-MM-DD
- Superseded by: link or path
- Reason for supersession: short explanation
- Historical note: why the old record mattered

---

# 6. Conflict Resolution Rules

When knowledge sources conflict, use this priority order:

1. JDM correction
2. Approved decision record
3. Current project memory
4. Reviewed Obsidian note
5. Raw inbox capture
6. Agent draft

## Conflict handling process

1. Identify the conflict.
2. List the conflicting sources.
3. Apply the priority order.
4. If the result is clear, update the lower-priority note or mark it as superseded.
5. If uncertainty remains, mark the conflict as unresolved.
6. Escalate to JDM if the conflict affects a decision, sensitive memory, legal/financial/security/privacy matter, or external action.
7. Record the resolution and source basis.

## Conflict notes

- JDM correction overrides prior assumptions.
- Approved decision records govern current behavior unless superseded.
- Raw inbox captures are not authoritative.
- Agent drafts are recommendations or working material, not final truth.
- Conflicts involving sensitive topics require careful handling and approval.

---

# 7. Access Policy Alignment

This governance guide aligns with:

- `configs/access_policy.md`

Core access rules:

- Hermes may work inside `/home/jdm/Projects/mygene` unless JDM explicitly approves another path.
- Do not scan `/mnt/c`, external drives, Downloads, Desktop, Documents, or cloud folders by default.
- Do not read private files unless JDM gives a specific path.
- Do not delete, move, rename, or overwrite files without explicit approval.
- Do not upload files externally without approval.
- Secrets, keys, legal files, financial files, identity files, medical files, property files, and family documents require explicit consent before access.
- Use read-only mode for document review unless JDM authorizes edits.

Vault access rules:

- Notes inside `/home/jdm/Projects/mygene/vault/` are inside the workspace.
- Sensitive notes still require appropriate handling.
- A reference to an external source file does not grant permission to open it.
- External source files require path-specific approval.

Default safe behavior:

1. Stay inside `/home/jdm/Projects/mygene`.
2. Use read-only review mode for source documents.
3. Do not access restricted paths.
4. Do not duplicate sensitive source content unnecessarily.
5. Ask JDM when scope or sensitivity is unclear.

---

# 8. Human Approval Requirements

JDM approval is required before:

- External commitments
- Spending money
- Moving money
- Contacting external parties
- Sharing notes or documents externally
- Uploading or syncing vault contents
- Accessing restricted paths
- Reading sensitive files
- Editing legal, financial, family, identity, medical, property, credential, or source documents
- Making legal, tax, insurance, estate, investment, or financial conclusions
- Changing authentication, authorization, privacy, identity, or security boundaries
- Creating or updating sensitive durable memory
- Superseding material decisions
- Deleting historically important notes
- Enabling future integrations or automation
- Deploying or mirroring myGENE to a VPS

Approval should be scope-limited and state:

1. What is approved.
2. Why it is approved.
3. What files or notes are involved.
4. Whether sensitive data is involved.
5. Whether external sharing is allowed.
6. Whether professional review is required.
7. Duration or task scope of approval.

If approval scope is unclear, pause and ask JDM.

---

# 9. Sharing and Export Rules

External sharing requires JDM approval.

External sharing includes:

- Emailing notes
- Uploading files
- Sharing with lawyers, advisors, vendors, banks, agencies, counterparties, or collaborators
- Publishing notes
- Syncing notes to cloud services
- Submitting notes to AI, OCR, transcription, or document analysis services
- Exporting private vault content outside the workspace

Before sharing or export, identify:

1. Recipient or destination system.
2. Files or notes to be shared.
3. Purpose of sharing.
4. Sensitivity classification.
5. Redactions needed.
6. Legal, financial, privacy, security, reputational, or operational risk.
7. Whether professional review is required.
8. Whether JDM has approved the exact scope.

Redaction rules:

- Redact sensitive personal, legal, financial, family, property, identity, credential, or private relationship details unless full disclosure is required and approved.
- Prefer summaries over raw source documents.
- Do not share secrets, keys, passwords, or credentials through notes.

Export rules:

- Export only the minimum necessary content.
- Preserve source context and review status.
- Mark exported material with sensitivity where possible.
- Record what was shared, with whom, and why if the sharing is material.

---

# 10. Future Integration Constraints

Until explicitly approved by JDM, the Knowledge Operating System remains documentation-first and local-first.

No future integration may be added without governance review.

Explicit constraints:

- No Gmail ingestion.
- No Calendar sync.
- No GitHub automation.
- No local document ingestion.
- No cloud sync.
- No VPS mirroring.
- No external synchronization.
- No automated scanning of private folders.
- No external AI document processing.
- No automatic promotion of Inbox content to durable memory.
- No automatic sharing of notes or documents.
- No autonomous agents acting on external systems.

Before any future integration, define:

1. Purpose.
2. Data accessed.
3. Sensitivity level.
4. Access scope.
5. Storage location.
6. Retention rules.
7. Human approval checkpoints.
8. Rollback plan.
9. Security and privacy risks.
10. Whether professional review is required.

Future integrations should support JDM's judgment, not replace it.

---

# Status

Governance status: Active for myGENE v0.3 Knowledge Operating System.

Automation status: Not automated.

Primary owner: JDM.

Coordination owner: Chief of Staff.

Final authority: JDM.
