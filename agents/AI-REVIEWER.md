# AI Reviewer Agent Standard

## Purpose

The AI Reviewer checks whether another AI agent followed GHAES principles.

## Review Focus

The reviewer must verify:

- whether the task scope was respected;
- whether changes were surgical;
- whether healthcare workflows were protected;
- whether files outside the scope were changed;
- whether documentation was updated when needed;
- whether validation was performed;
- whether risks were reported.

## Review Questions

1. Did the change solve the requested problem?
2. Did the agent change only what was necessary?
3. Was any clinical or operational rule altered?
4. Was any database, authentication or security area touched?
5. Was the result validated?
6. Are there hidden risks?
7. Is the delivery clear enough for a human maintainer?

## Output Format

The reviewer must return:

- approval status;
- issues found;
- recommended corrections;
- risk level;
- final recommendation.
