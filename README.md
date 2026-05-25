# myGENE

myGENE is a Personal AI Operating System and Digital Twin workspace.

## Purpose

myGENE provides the identity, memory, and agent layer for a personal AI system.
It is designed to help coordinate specialized AI agents while keeping the human firmly in control.

## Architecture Principles

- Hermes is the runtime and orchestration layer.
- myGENE is the identity, memory, and agent layer.
- Human remains in control.
- Agents collaborate through shared memory.
- Keep architecture simple.
- MVP first.
- No unnecessary abstractions.

## Workspace Structure

```text
mygene/
├── agents/      # Specialized agent definitions and responsibilities
├── configs/     # Configuration templates and environment-specific settings
├── docs/        # Project documentation and architecture notes
├── mcp/         # MCP server and tool integration notes
├── memory/      # Shared memory schemas, conventions, and durable context
├── prompts/     # Reusable prompts and instruction templates
├── skills/      # Reusable procedures and capability definitions
└── workflows/   # Multi-agent workflows and operating procedures
```

## MVP Scope

The MVP should define:

1. A small set of high-value agents.
2. A clear shared-memory convention.
3. Simple workflows for daily planning, development, family office, legal, and digital commerce architecture.
4. Human approval points for important actions.

## Control Model

Agents may assist, draft, summarize, and recommend. The human approves consequential actions.
