# Memory

This directory defines shared memory conventions for myGENE.

## Purpose

Memory is the durable context layer that allows agents to collaborate and maintain continuity.

## Principles

- Store durable facts, preferences, decisions, and stable context.
- Avoid temporary task state unless explicitly needed for a workflow.
- Keep memory human-readable.
- Prefer simple files before databases.
- Separate facts from assumptions.
- Preserve human control over what becomes durable memory.

## Suggested Categories

- Identity and preferences
- Projects and goals
- People and organizations
- Decisions and rationale
- Agent notes
- Open loops
