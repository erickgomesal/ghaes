# Skill: Surgical Change

## Purpose

Ensure that AI agents make the smallest safe change required to solve the task.

## When to Use

Use this skill for:

- bug fixes;
- UI adjustments;
- workflow corrections;
- small feature additions;
- documentation updates.

## Rules

1. Identify the exact problem.
2. Locate the smallest affected area.
3. Avoid unrelated formatting.
4. Avoid renaming existing functions unless necessary.
5. Avoid moving files.
6. Avoid changing public behavior outside the requested scope.
7. Preserve existing architecture.
8. Validate the specific change.
9. Report all modified files.

## Anti-patterns

Do not:

- rewrite an entire file to fix one bug;
- change CSS globally for a local issue;
- create abstractions for future use;
- introduce new dependencies without approval;
- modify database and front-end in the same task without authorization.
