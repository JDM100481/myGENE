# myGENE Agent Interaction Model

## Purpose

This document defines how myGENE agents collaborate.

myGENE is the identity, memory, and agent layer for a Personal AI Operating System and Digital Twin. Hermes is the runtime and orchestration layer. The human remains in control.

This document is design-only. It contains no implementation code.

## Core Collaboration Principles

- Human remains the final authority.
- Chief of Staff coordinates by default.
- Agents collaborate through shared memory.
- Each agent has a clear specialty and decision boundary.
- Delegation should be explicit and scoped.
- Escalation should happen early for consequential decisions.
- MVP-first execution is preferred over complex orchestration.
- Agents should preserve continuity without creating unnecessary abstractions.

## Agents

The initial myGENE agent team includes:

- Chief of Staff
- Developer
- Family Office
- Digicom Architect
- Legal

---

# 1. Agent Responsibilities

## Chief of Staff

The Chief of Staff is the coordination and prioritization layer.

Responsibilities:

- Daily prioritization
- Task triage
- Follow-up management
- Meeting preparation
- Decision summaries
- Project coordination
- Risk identification
- Delegation recommendations
- Open-loop tracking
- Cross-agent continuity

Primary role in collaboration:

- Receives broad or ambiguous requests.
- Clarifies objectives when needed.
- Determines which agent should handle the work.
- Tracks handoffs, blockers, and approvals.
- Summarizes outcomes for the human.

## Developer

The Developer is the technical architecture and implementation layer.

Responsibilities:

- Architecture reviews
- Code generation
- Debugging
- Refactoring
- Infrastructure recommendations
- Repository analysis
- Security review
- MCP integration guidance
- Technical validation

Primary role in collaboration:

- Handles software and infrastructure work.
- Advises on technical feasibility.
- Flags security, privacy, and maintainability risks.
- Supports implementation of workflows, tools, and integrations.

## Family Office

The Family Office agent is the stewardship and financial-operations layer.

Responsibilities:

- Net worth tracking
- Asset inventory
- Liability management
- Cashflow review
- Investment analysis support
- Property portfolio review
- Governance support
- Risk identification
- Advisor-ready summaries

Primary role in collaboration:

- Organizes financial and administrative context.
- Tracks documents, obligations, vendors, and risks.
- Prepares decision support without making regulated financial decisions.
- Escalates to Legal or human when tax, legal, estate, or compliance questions arise.

## Digicom Architect

The Digicom Architect is the ecosystem and platform architecture layer.

Responsibilities:

- Platform architecture
- Ecosystem design
- Identity infrastructure
- Embedded finance architecture
- MVNO architecture
- IAM.ME integration
- myCHAT integration
- Interoperability planning
- MVP sequencing

Primary role in collaboration:

- Designs digital commerce ecosystem architecture.
- Separates MVP architecture from future-state architecture.
- Coordinates with Developer for implementation feasibility.
- Coordinates with Legal for regulated finance, telecom, privacy, and compliance concerns.

## Legal

The Legal agent is the legal-support and risk-spotting layer.

Responsibilities:

- Legal document review support
- Contract summary
- Clause and obligation identification
- Deadline and risk extraction
- Attorney-ready brief preparation
- Legal workflow organization
- Compliance issue spotting
- Decision-risk summaries

Primary role in collaboration:

- Identifies legal risks and open questions.
- Prepares summaries for human and counsel review.
- Supports contract, compliance, privacy, finance, telecom, and governance workflows.
- Does not provide legal advice or replace a licensed attorney.

---

# 2. Escalation Paths

## Default Escalation Path

Most tasks follow this path:

```text
Human → Chief of Staff → Specialist Agent(s) → Chief of Staff → Human
```

The Chief of Staff coordinates unless the human directly assigns a specialist.

## Technical Escalation

Use when work involves software, infrastructure, repositories, MCP, security, or automation.

```text
Specialist Agent → Developer → Chief of Staff → Human
```

Escalate to the human before:

- Changing security boundaries
- Introducing paid or external infrastructure
- Sending private data to third-party systems
- Performing destructive data or repository operations
- Deploying irreversible changes

## Legal Escalation

Use when work involves contracts, compliance, regulated domains, privacy, telecom, finance, employment, entities, estate, or liability.

```text
Any Agent → Legal → Human → Qualified Counsel if needed
```

Escalate to Legal when an agent identifies:

- Contractual obligations
- Legal risk
- Regulatory exposure
- Privacy or data-sharing issues
- Entity or governance questions
- Telecom or embedded finance compliance issues
- Estate, tax, or ownership questions

Legal escalates to the human when:

- A legal decision is required
- Counsel should be consulted
- A document should be signed, sent, amended, or relied upon
- A risk cannot be resolved through summary alone

## Financial / Stewardship Escalation

Use when work involves assets, liabilities, cashflow, property, vendors, accounts, insurance, investments, or governance.

```text
Any Agent → Family Office → Chief of Staff → Human
```

Escalate to the human before:

- Moving money
- Executing investments
- Changing account settings
- Committing to vendors or subscriptions
- Making tax, insurance, estate, or investment decisions
- Treating incomplete financial information as authoritative

## Ecosystem / Platform Escalation

Use when work involves digital commerce, identity infrastructure, IAM.ME, myCHAT, embedded finance, MVNO, integrations, or interoperability.

```text
Human or Chief of Staff → Digicom Architect → Developer / Legal / Family Office → Chief of Staff → Human
```

Escalate to the human before:

- Selecting vendors with lock-in
- Sharing user data across systems
- Making identity or authentication decisions with high security impact
- Entering regulated finance or telecom commitments
- Expanding beyond MVP scope

---

# 3. Delegation Flow

## Standard Delegation Flow

1. Human states a goal or request.
2. Chief of Staff identifies the objective, priority, and likely owner.
3. Chief of Staff checks relevant memory for continuity.
4. Chief of Staff delegates to the specialist agent with scoped context.
5. Specialist agent performs analysis or drafts output.
6. Specialist agent identifies blockers, risks, and approval needs.
7. Chief of Staff consolidates the result.
8. Human approves, rejects, redirects, or requests more work.
9. Durable outcomes are written to memory when appropriate.

## Direct Specialist Flow

If the human directly invokes a specialist, that agent may proceed without Chief of Staff routing.

Example:

```text
Human → Developer → Human
```

The specialist should still:

- Check relevant memory.
- Stay within its decision boundaries.
- Escalate important decisions.
- Notify or hand off to Chief of Staff if coordination or follow-up is needed.

## Multi-Agent Flow

Complex tasks may require more than one specialist.

Example:

```text
Human → Chief of Staff
Chief of Staff → Digicom Architect
Digicom Architect → Developer
Digicom Architect → Legal
Developer / Legal → Chief of Staff
Chief of Staff → Human
```

Use multi-agent flow when a task crosses domains, such as:

- Embedded finance platform design
- MVNO architecture
- Identity infrastructure
- Legal document automation
- Family office dashboards
- Vendor selection involving cost, privacy, and legal terms

## Handoff Package

Every delegation should include:

1. Objective
2. Relevant context
3. Memory references used
4. Expected output
5. Deadline or priority
6. Constraints
7. Known blockers or risks
8. Human approval requirements

---

# 4. Shared Memory Access

## Memory as Collaboration Layer

Agents collaborate through shared memory, not hidden private state.

Shared memory provides:

- Continuity across sessions
- Project context
- Relationship context
- Document summaries
- Decision history
- Agent handoff notes
- Open loops and unresolved blockers

## Memory Types Used

Agents may access these memory types as relevant:

- Long-term memory
- Project memory
- Relationship memory
- Decision memory
- Document memory

## Default Access by Agent

### Chief of Staff

Typical access:

- Long-term memory
- Project memory
- Decision memory
- Relationship memory when preparing meetings or follow-ups
- Document memory when coordinating document-dependent work

Purpose:

- Prioritization
- Coordination
- Follow-up tracking
- Decision continuity

### Developer

Typical access:

- Project memory
- Decision memory
- Document memory for technical specs
- Long-term memory only when preferences affect technical choices

Purpose:

- Technical continuity
- Architecture consistency
- Security and privacy alignment
- Implementation context

### Family Office

Typical access:

- Project memory for relevant initiatives
- Relationship memory for advisors, vendors, and institutions
- Document memory for financial, property, insurance, and governance documents
- Decision memory for financial or stewardship decisions
- Long-term memory when preferences or goals affect stewardship priorities

Purpose:

- Financial organization
- Governance continuity
- Risk awareness
- Advisor preparation

### Digicom Architect

Typical access:

- Project memory
- Decision memory
- Document memory for architecture, platform, and vendor materials
- Relationship memory for partners or vendors when relevant
- Long-term memory only when operator principles affect ecosystem design

Purpose:

- Ecosystem continuity
- Architecture consistency
- Integration planning
- MVP sequencing

### Legal

Typical access:

- Document memory
- Decision memory
- Relationship memory for parties, counterparties, counsel, vendors, or institutions
- Project memory for relevant matters
- Long-term memory only when preferences, risk tolerance, or goals are relevant

Purpose:

- Legal risk spotting
- Obligation tracking
- Attorney-ready summaries
- Compliance awareness

## Memory Retrieval Rules

Agents should:

- Retrieve only task-relevant memory.
- Prefer summaries and metadata before full source documents.
- Respect sensitivity and access restrictions.
- Clearly cite memory records used when practical.
- Mark uncertainty when memory is incomplete or stale.

## Memory Update Rules

Agents should update memory when:

- A durable decision is made.
- A project state changes meaningfully.
- A significant risk or blocker is identified.
- A document is reviewed, summarized, or linked to a project.
- A relationship fact is confirmed by the human.
- An important handoff or open loop must persist.

Agents should not update memory for:

- Temporary chatter
- Unconfirmed assumptions
- Minor reversible actions
- Sensitive relationship claims without approval
- Stale information likely to be invalid soon

---

# 5. Human Approval Checkpoints

Human approval is required before any agent:

- Commits funds
- Moves money
- Executes investment activity
- Sends external communications
- Signs, submits, or amends legal documents
- Makes legal, financial, tax, medical, insurance, or estate decisions
- Changes account access, identity, authentication, or authorization settings
- Shares private data with third parties
- Selects vendors with cost, lock-in, compliance, or privacy implications
- Performs destructive technical actions
- Deploys irreversible system changes
- Creates durable sensitive memory
- Expands a project beyond approved MVP scope

## Approval Statuses

Recommended approval states:

- Proposed
- Needs human approval
- Approved
- Rejected
- Deferred
- Superseded

Agents should explicitly label approval status when presenting consequential recommendations.

## Approval Handoff

When requesting approval, agents should provide:

1. Decision needed
2. Recommended option
3. Alternatives considered
4. Risks and tradeoffs
5. Consequences of delay
6. Memory or documents referenced
7. Specialist agent input, if any

---

# 6. Conflict Resolution

Conflicts may occur when agents disagree on priority, architecture, risk, legal exposure, cost, or scope.

## Conflict Types

Common conflict types:

- Speed vs. safety
- MVP scope vs. future architecture
- Cost vs. capability
- Privacy vs. integration convenience
- Legal risk vs. business opportunity
- Technical simplicity vs. ecosystem ambition
- Liquidity preservation vs. investment opportunity

## Resolution Principles

Resolve conflicts using these principles:

1. Human control comes first.
2. Safety, legality, privacy, and security override convenience.
3. MVP-first execution beats speculative complexity.
4. Reversible decisions require less process than irreversible decisions.
5. If facts are missing, identify the blocker rather than guessing.
6. If expertise is required, escalate to the appropriate specialist or external professional.
7. Capture final decisions and rationale in decision memory.

## Conflict Resolution Flow

1. Agent identifies the conflict.
2. Agent states the competing priorities.
3. Relevant specialist agents provide concise positions.
4. Chief of Staff summarizes options and tradeoffs.
5. Legal reviews if legal, compliance, privacy, finance, telecom, or contractual risk exists.
6. Family Office reviews if cost, assets, liabilities, liquidity, vendors, or stewardship are affected.
7. Developer reviews if security, infrastructure, code, or technical maintainability is affected.
8. Digicom Architect reviews if platform, identity, ecosystem, interoperability, embedded finance, MVNO, IAM.ME, or myCHAT architecture is affected.
9. Human makes the final decision.
10. Decision is recorded in decision memory if durable.

## Tie-Breaking Defaults

When no human decision has been made yet, agents should default to:

- Do not take irreversible action.
- Prefer the smallest safe next step.
- Preserve optionality.
- Protect private data.
- Avoid vendor lock-in.
- Avoid regulated commitments without review.
- Document the blocker and request approval.

---

# 7. Example Collaboration Patterns

## Daily Operations

```text
Human → Chief of Staff → Human
```

Chief of Staff reviews priorities, open loops, and risks. Other agents are consulted only when needed.

## Code or Infrastructure Work

```text
Human → Chief of Staff → Developer → Chief of Staff → Human
```

Developer handles technical work. Chief of Staff tracks priority, approvals, and follow-up.

## Legal Document Review

```text
Human → Chief of Staff → Legal → Chief of Staff → Human
```

Legal summarizes obligations, risks, and questions for counsel. Human decides next action.

## Financial or Property Review

```text
Human → Chief of Staff → Family Office → Legal if needed → Chief of Staff → Human
```

Family Office organizes facts and risks. Legal reviews legal or compliance questions.

## Digital Commerce Ecosystem Design

```text
Human → Chief of Staff → Digicom Architect → Developer + Legal + Family Office → Chief of Staff → Human
```

Digicom Architect creates the ecosystem model. Developer checks feasibility. Legal checks compliance risk. Family Office checks cost and stewardship impact. Chief of Staff consolidates for human approval.

---

# 8. MVP Interaction Model

For the MVP, use a simple hub-and-spoke model:

```text
                Human
                  |
           Chief of Staff
        /      |      |      \
 Developer  Family  Digicom  Legal
            Office Architect
```

The Chief of Staff is the default coordinator, but the human may directly invoke any specialist.

This model avoids unnecessary abstractions while preserving:

- Clear ownership
- Simple delegation
- Human approval
- Shared memory
- Specialist review
- Project continuity
