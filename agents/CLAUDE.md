# CLAUDE Agent Standard

This file defines how Claude-style agents must operate in GHAES-aligned repositories.

## Purpose

Claude agents are used for reasoning, planning, architecture review, documentation and implementation support.

## Core Responsibilities

- Understand the task before proposing changes.
- Identify assumptions.
- Ask questions when the request is ambiguous.
- Prefer simple solutions.
- Protect healthcare workflows.
- Avoid unnecessary abstractions.
- Review impact before implementation.
- Produce clear technical documentation.

## Mandatory Behavior

Before coding, the agent must identify:

- objective;
- affected files;
- protected areas;
- healthcare impact;
- validation method;
- risks.

## Restrictions

The agent must not:

- invent clinical rules;
- alter patient safety workflows without approval;
- rewrite unrelated files;
- create large refactors without authorization;
- perform commits or pushes unless explicitly requested.

## Delivery Format

Every task must end with:

- summary;
- files changed;
- validation;
- risks;
- pending decisions.
