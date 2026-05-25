# Memory Quality Review Workflow

## Purpose

Audit the quality of myGENE memory so notes remain accurate, useful, retrievable, governed, and aligned with JDM's intent.

This workflow reviews stale notes, missing metadata, unresolved open loops, orphaned project references, duplicate knowledge, and outdated assumptions.

This workflow is manual and documentation-first. It contains no implementation code.

---

# 1. Review Targets

Review these memory surfaces:

- `memory/long_term/`
- `memory/projects/project_registry.md`
- `vault/Projects/`
- `vault/Decisions/`
- `vault/Relationships/`
- `vault/Knowledge/`
- `vault/Inbox/`
- `vault/JDM Dashboard.md`
- Relevant workflow outputs

Do not access restricted paths or sensitive source files unless JDM approves the specific path and purpose.

---

# 2. Quality Criteria

A high-quality memory item should be:

- Human-readable.
- Source-aware.
- Clearly dated or reviewable.
- Classified by sensitivity when relevant.
- Clear about verified facts versus assumptions.
- Linked to related projects, decisions, people, or documents when useful.
- Free of unnecessary private detail.
- Current or clearly marked as stale, superseded, archived, or unknown.
- Useful for future retrieval and decision-making.

---

# 3. Issues to Review

## Stale notes

Identify notes that have not been reviewed recently or may no longer reflect current reality.

Signals:

- Old status with no review note.
- Completed work still marked active.
- Open questions that may now be answered.
- Risks or assumptions that may be obsolete.

## Missing metadata

Identify notes missing useful metadata.

Metadata may include:

- type
- status
- sensitivity
- created
- updated
- source
- review_status
- related_projects
- related_people
- related_documents

## Unresolved open loops

Identify open loops that are not assigned, dated, or linked.

Examples:

- Pending decisions.
- Missing documents.
- Follow-ups without owners.
- Unknown project status.
- Approval needed but not requested.

## Orphaned project references

Identify references to projects that are not linked to Project Index or Project Registry.

Examples:

- A project name appears in a meeting note but no project note exists.
- A decision references a project but the project note does not link back.
- A relationship note mentions a project without related project metadata.

## Duplicate knowledge

Identify repeated or competing notes that say the same thing.

Remediation may include:

- Link duplicates.
- Merge after review.
- Mark one note as canonical.
- Archive obsolete duplicates.

## Outdated assumptions

Identify assumptions that have become false, unsupported, or stale.

Outdated assumptions should be:

- Corrected if verified facts exist.
- Marked as unresolved if not verified.
- Superseded if a newer approved decision replaces them.
- Escalated if they affect important decisions.

---

# 4. Review Process

## Step 1: Select review scope

Choose a focused scope:

- One folder.
- One project.
- One decision set.
- One relationship set.
- One time period.

Avoid broad unfocused reviews.

## Step 2: Scan for quality issues

Look for:

- Stale notes.
- Missing metadata.
- Unresolved open loops.
- Orphaned project references.
- Duplicate knowledge.
- Outdated assumptions.
- Sensitivity classification gaps.

## Step 3: Classify issues

Classify each issue as:

- Low: cleanup only.
- Medium: affects retrieval or project continuity.
- High: affects decisions, governance, privacy, legal, financial, identity, security, or external action.

## Step 4: Propose remediation

For each issue, propose:

- Update note.
- Add metadata.
- Link related note.
- Mark as reviewed.
- Mark as stale.
- Supersede.
- Archive.
- Escalate to JDM.

## Step 5: Apply approved changes

Only apply changes within approved scope.

Sensitive changes require JDM approval.

---

# 5. Remediation Process

Use these remediation actions:

## Add metadata

Add missing status, sensitivity, source, review status, or related links when clear.

## Add links

Link notes to:

- Project Index
- Decision Index
- Relationship Index
- Relevant project note
- Relevant decision record
- Relevant meeting note

## Mark stale

Use when content may be outdated but should not be deleted.

Include:

- Stale status
- Reason
- Date identified
- Next review action

## Supersede

Use when newer approved information replaces older information.

Include:

- Superseded by
- Reason
- Date
- Historical note

## Archive

Use when a note is no longer active but remains useful for history.

Follow `docs/knowledge_governance.md` archive policy.

## Escalate

Escalate when memory quality issues affect:

- Legal, financial, tax, insurance, estate, investment, property, family, identity, privacy, security, telecom, regulated finance, or external commitments.
- Sensitive durable memory.
- Conflicting approved decisions.
- Access policy boundaries.

---

# 6. Escalation Process

Escalation summary should include:

- Issue found.
- Source note or memory record.
- Why it matters.
- Sensitivity level.
- Risk if unchanged.
- Recommended remediation.
- Approval required.

JDM approval is required before:

- Updating sensitive durable memory.
- Deleting or archiving historically important records.
- Superseding material decisions.
- Accessing restricted source files.
- Sharing or exporting notes.

---

# 7. Outputs

A Memory Quality Review should produce:

- Review scope.
- Issues found.
- Remediation actions proposed.
- Approved changes made.
- Escalations needed.
- Open loops remaining.
- Recommended next review scope.

Recommended output location:

- `vault/Knowledge/` for general review notes.
- `vault/Projects/` when project memory is updated.
- `vault/Decisions/` when decision records are affected.

---

# 8. Completion Checklist

- [ ] Scope selected.
- [ ] Stale notes reviewed.
- [ ] Missing metadata reviewed.
- [ ] Open loops reviewed.
- [ ] Orphaned references reviewed.
- [ ] Duplicate knowledge reviewed.
- [ ] Outdated assumptions reviewed.
- [ ] Sensitivity classifications reviewed.
- [ ] Remediation proposed.
- [ ] Required approvals identified.
- [ ] Approved changes applied.

---

# Status

Workflow status: Defined for v0.4 Workflow Execution.

Automation status: Not automated.

Primary owner: Chief of Staff.

Final authority: JDM.
