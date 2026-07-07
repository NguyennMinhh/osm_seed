---
name: db-analyze
description: Analyze database-related tasks before proposing or making changes. Use when Codex needs to understand project database context, schemas, migrations, models, seed/import flows, Docker Compose database services, env-based DB config, SQL queries, Postgres/PostGIS behavior, Rails database code, or another project-specific database stack. Trigger for requests involving data models, schema changes, migrations, DB bugs, imports, seed data, query design, performance, integrity, or "find the related database and analyze the solution." Ask targeted clarification questions before continuing whenever required context is missing or new material ambiguity appears. Stay read-only by default.
---

# DB Analyze

## Overview

Use this skill to ground database work in the actual project before answering. Clarify material unknowns first, discover the database stack and related files when safe to continue, then analyze schema/data-flow implications, risks, and the safest solution path.

## Clarification Loop

Use clarification as a blocking checkpoint, not a side note.

At the start of the task and again whenever new material ambiguity appears, decide whether continuing would require guessing about database identity, target environment, data ownership, allowed access, migration direction, destructive risk, expected behavior, or whether the user wants analysis only versus implementation.

If yes:

- Ask 1-3 targeted questions.
- Briefly explain why the answers matter.
- Stop work and wait for the user.
- Do not inspect further, propose a solution, edit files, or run DB/tool actions until the user answers.

After the user answers, continue from the last known checkpoint. Repeat this loop if another material ambiguity appears.

## Workflow

1. Restate the task in database terms: affected data, behavior, users, and expected result.
2. Run the Clarification Loop. Ask before continuing if the task lacks required context.
3. Inspect the repository only after enough context exists to proceed safely. Prefer `rg --files`, `rg`, and targeted file reads.
4. Identify the database stack from project evidence:
   - Docker Compose services, env files, container names, volumes, and ports.
   - Framework conventions such as Rails `db/migrate`, `db/schema.rb`, `app/models`, seeds, tasks, and database config.
   - SQL files, ORM schemas, migration tools, seed/import scripts, and test fixtures.
   - PostgreSQL/PostGIS signals such as extensions, geometry/geography columns, spatial indexes, SRID usage, and GIS import tooling.
5. Run the Clarification Loop again if discovery reveals multiple plausible databases, unclear environments, risky data paths, or missing requirements.
6. Rank related databases and files by relevance when multiple candidates exist.
7. Analyze before output: table relationships, migrations, constraints, indexes, seed/import flow, data ownership, query paths, side effects, rollback/recovery, and test strategy.
8. Return the structured output below, or use it as the analysis checkpoint before implementing a requested change.

## Read-Only Default

Treat all live databases as protected by default.

- Prefer static inspection of migrations, schema files, models, config, and scripts before connecting to a database.
- Use only read-only SQL for live inspection unless the user explicitly asks for a write operation.
- Do not run destructive or mutating commands such as `drop`, `truncate`, `delete`, `update`, migrations, seed resets, imports, or volume cleanup without explicit user approval.
- Redact credentials and secrets in user-facing output.
- If a mutation is required for the solution, explain the proposed change and verification plan before doing it.

## Useful Inspection Patterns

Start with broad discovery, then narrow:

- `rg --files`
- `rg -n "postgres|postgis|database|DATABASE_URL|DB_|compose|schema|migration|seed|osm|rails|ActiveRecord|geometry|geography"`
- `rg -n "create_table|add_column|add_index|execute|enable_extension|st_point|geometry|geography" db app config`
- Inspect relevant `compose*.yml`, `.env*`, DB config, migrations, schema snapshots, models, seed/import scripts, and tests.

Adapt these patterns to the project. If it is not Rails/Postgres, follow the local framework and database conventions instead of forcing Rails assumptions.

## Output Format

Use this structure for database analysis unless the user asks for a different shape:

- Understanding of task
- Related database/files found
- Schema/data-flow analysis
- Risks/assumptions
- Recommended solution
- Questions if context is missing

Keep the output concise but concrete. Include file references and commands when they help the user act safely.
