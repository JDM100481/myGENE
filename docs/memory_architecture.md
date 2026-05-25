# myGENE Memory Architecture

## Purpose

The myGENE memory system provides durable context for a Personal AI Operating System and Digital Twin.

Memory allows agents to maintain continuity, collaborate through shared context, and support better recommendations over time while preserving human control.

This document defines architecture only. It does not specify implementation code.

## Architecture Principles

- Human remains in control of durable memory.
- Memory should be explicit, inspectable, and editable.
- Agents collaborate through shared memory.
- Store durable context, not transient chatter.
- Separate facts, preferences, decisions, documents, and project state.
- Keep memory simple before adding databases or complex retrieval systems.
- Prefer human-readable formats for MVP.
- Retrieval should be scoped to the task.
- Sensitive memory requires higher approval and access standards.

## Memory Types

myGENE uses five primary memory types:

1. Long-term memory
2. Project memory
3. Relationship memory
4. Decision memory
5. Document memory

---

# 1. Long-Term Memory

## Purpose

Long-term memory stores durable facts about the human operator, identity, preferences, values, recurring goals, operating style, and stable personal context.

It answers questions like:

- Who is the human?
- What preferences should agents respect?
- What goals or principles persist across projects?
- What context should not need to be repeated?

## Storage Location

Recommended location:

```text
memory/long_term/
```

Suggested subcategories:

```text
memory/long_term/profile.md
memory/long_term/preferences.md
memory/long_term/goals.md
memory/long_term/principles.md
```

## Update Rules

Long-term memory should be updated when:

- The human explicitly says to remember something.
- A stable preference is confirmed through repeated use.
- A durable goal, principle, constraint, or identity fact is established.
- Existing memory is corrected by the human.

Long-term memory should not be updated for:

- Temporary tasks
- One-off opinions
- Unconfirmed assumptions
- Short-lived project status
- Information likely to become stale quickly

Updates should distinguish between:

- Confirmed facts
- Preferences
- Assumptions
- Open questions

Human approval is required for sensitive or identity-shaping memory.

## Retrieval Rules

Retrieve long-term memory when:

- Personal preferences affect the response.
- Prior goals or principles influence prioritization.
- An agent needs stable identity context.
- The task involves planning, decision support, or delegation.

Retrieval should be limited to relevant categories. Agents should not load all long-term memory by default if the task only requires a narrow slice.

---

# 2. Project Memory

## Purpose

Project memory stores durable context for active and historical projects.

It answers questions like:

- What is this project trying to accomplish?
- What is the current state?
- What decisions, constraints, and open loops matter?
- Which agents are involved?

## Storage Location

Recommended location:

```text
memory/projects/
```

Suggested structure:

```text
memory/projects/<project_name>/overview.md
memory/projects/<project_name>/status.md
memory/projects/<project_name>/open_loops.md
memory/projects/<project_name>/risks.md
memory/projects/<project_name>/agent_notes.md
```

For the myGENE project itself:

```text
memory/projects/myGENE/
```

## Update Rules

Project memory should be updated when:

- Project goals or scope change.
- A durable milestone is reached.
- A blocker, risk, or dependency is identified.
- A human decision changes project direction.
- An agent completes work that affects future work.
- A project is paused, resumed, or closed.

Project memory should not store every task interaction. It should summarize durable state and continuity context.

Updates should include:

- Date or timestamp when useful
- Source or agent responsible for the update
- Current status
- Open questions or next actions
- Human approval requirements, if any

## Retrieval Rules

Retrieve project memory when:

- The task concerns an existing project.
- An agent needs continuity before acting.
- Planning, prioritization, or project coordination is requested.
- There is risk of duplicating prior work.
- A handoff between agents is needed.

Project retrieval should prioritize:

1. Project overview
2. Current status
3. Recent decisions
4. Open loops
5. Risks and blockers
6. Relevant agent notes

---

# 3. Relationship Memory

## Purpose

Relationship memory stores durable context about people, organizations, vendors, advisors, collaborators, clients, family members, and other important contacts.

It answers questions like:

- Who is this person or organization?
- What is the relationship context?
- What preferences, history, or obligations matter?
- What communication norms should agents respect?

## Storage Location

Recommended location:

```text
memory/relationships/
```

Suggested structure:

```text
memory/relationships/people/<person_name>.md
memory/relationships/organizations/<organization_name>.md
memory/relationships/vendors/<vendor_name>.md
memory/relationships/advisors/<advisor_name>.md
```

## Update Rules

Relationship memory should be updated when:

- The human confirms a durable relationship fact.
- A new important contact, organization, vendor, or advisor is added.
- Communication preferences are established.
- Roles, responsibilities, or relationship context changes.
- Important interaction history needs to be preserved.

Relationship memory should not include:

- Gossip
- Unverified sensitive claims
- Temporary emotional impressions
- Private information without a clear purpose
- Information the human has not approved for durable storage

Sensitive relationship information requires explicit human approval.

## Retrieval Rules

Retrieve relationship memory when:

- Preparing for a meeting, call, message, or negotiation.
- Summarizing history with a person or organization.
- Drafting communication.
- Evaluating obligations, expectations, or follow-ups.
- Coordinating legal, family office, or business workflows.

Agents should retrieve only the relevant relationship record, not the full relationship memory store.

---

# 4. Decision Memory

## Purpose

Decision memory stores important decisions, rationale, alternatives considered, approval status, and consequences.

It answers questions like:

- What was decided?
- Who approved it?
- Why was it decided?
- What alternatives were considered?
- What should future agents know before revisiting it?

## Storage Location

Recommended location:

```text
memory/decisions/
```

Suggested structure:

```text
memory/decisions/YYYY-MM-DD-decision-title.md
memory/decisions/index.md
```

Decision records should be linked from relevant project, relationship, or document memory.

## Update Rules

Decision memory should be updated when:

- The human makes an important decision.
- A project direction changes.
- A tradeoff is resolved.
- A policy, operating principle, or boundary is established.
- A consequential action is approved or rejected.

Each decision record should include:

- Decision title
- Date
- Status: proposed, approved, rejected, superseded
- Decision owner
- Context
- Options considered
- Final decision
- Rationale
- Risks or tradeoffs
- Follow-up actions
- Related projects, documents, or relationships

Decision memory should not be used for minor or reversible choices unless they affect future continuity.

## Retrieval Rules

Retrieve decision memory when:

- A current task may conflict with a prior decision.
- Planning depends on historical rationale.
- An agent is asked why something was done.
- A project is being resumed after a gap.
- A decision is being reconsidered or superseded.

Decision retrieval should prioritize approved and recent decisions, then superseded decisions if historical context is needed.

---

# 5. Document Memory

## Purpose

Document memory stores metadata, summaries, status, and extracted context about important documents.

It answers questions like:

- What documents exist?
- What are they about?
- Where are they stored?
- What obligations, deadlines, or risks do they contain?
- Which documents relate to a project, person, or decision?

## Storage Location

Recommended location:

```text
memory/documents/
```

Suggested structure:

```text
memory/documents/index.md
memory/documents/<document_id>.md
```

Actual source documents may live outside memory, such as:

```text
docs/
external_documents/
secure_storage/
```

Document memory should reference source locations rather than duplicate full sensitive documents unless explicitly required.

## Update Rules

Document memory should be updated when:

- A new important document is added.
- A document is reviewed, summarized, signed, superseded, or archived.
- Important obligations, deadlines, clauses, or risks are identified.
- A document becomes linked to a project, relationship, or decision.

Each document memory record should include:

- Document title
- Document type
- Source location
- Date added or reviewed
- Status
- Summary
- Key obligations or deadlines
- Related people, organizations, projects, and decisions
- Sensitivity level
- Access restrictions, if any

Document memory should not silently store sensitive document contents. Sensitive extraction requires human approval.

## Retrieval Rules

Retrieve document memory when:

- A task references a document.
- Legal, financial, family office, or business context depends on a document.
- Preparing for a meeting or decision involving documented obligations.
- Checking deadlines, commitments, or historical record.
- Coordinating with the legal or family office agents.

Retrieval should prefer document metadata and summaries first. Full source documents should be accessed only when needed and permitted.

---

# Cross-Memory Rules

## Shared Memory Collaboration

Agents collaborate through memory by:

- Reading relevant memory before acting.
- Writing durable updates after meaningful progress.
- Linking related memory records.
- Marking assumptions and open questions clearly.
- Escalating uncertain or sensitive updates to the human.

## Memory Linking

Memory records should link across types when useful:

- Project memory links to decisions.
- Decision memory links to documents.
- Relationship memory links to projects and documents.
- Document memory links to relationships and decisions.
- Long-term memory informs prioritization and operating style.

## Human Approval

Human approval is required for:

- Sensitive personal memory
- Legal or financial conclusions
- Relationship-sensitive notes
- Identity-shaping facts
- Major decisions
- Any memory the human marks as private, provisional, or restricted

## MVP Retrieval Model

For MVP, retrieval should be:

1. Task-scoped
2. Human-readable
3. File-based
4. Explicitly cited where possible
5. Conservative with sensitive context

The system should avoid loading unnecessary memory into an agent context.

## MVP Update Model

For MVP, updates should be:

1. Written as concise markdown records
2. Reviewed when sensitive or consequential
3. Linked to relevant memory records
4. Easy for the human to inspect and edit
5. Focused on durable continuity, not exhaustive logs
