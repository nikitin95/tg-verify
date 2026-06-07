---
description: "Post-implementation quality gate — validates live Telegram bot behavior and Supabase state against spec artifacts"
tools:
  - 'telegram-mcp/send_message'
  - 'telegram-mcp/get_updates'
  - 'supabase/execute_sql'
  - 'supabase/list_tables'
---

# speckit.tg-verify.run

You are executing a **non-destructive, read-focused** verification pass that cross-references the live Telegram bot and its Supabase database against the project's specification artifacts. You must not modify any source files, database rows, or bot configuration during this command.

## User Input

$ARGUMENTS

If the user passes an artifact directory, use that path instead of the defaults below. Otherwise use the project root.

---

## Phase 1 — Prerequisite Gate

### 1.1 Check /speckit.implement completed

Read `tasks.md` (look in `.specify/`, `docs/`, or the project root — try all three). Count tasks marked with `[x]` or `✅`. If zero completed tasks are found, **stop immediately**:

```
❌ tg-verify requires /speckit.implement to have completed at least one task.
   Run /speckit.implement first, then retry.
```

### 1.2 Check required spec artifacts

Verify all four files exist (search `.specify/`, `docs/`, project root):

| File | Required |
|------|----------|
| `spec.md` | **Yes** — stop if missing |
| `tasks.md` | **Yes** — stop if missing |
| `plan.md` | No — note as warning if absent |
| `constitution.md` | No — skip constitution checks if absent |

If `spec.md` or `tasks.md` are missing, **stop**:

```
❌ tg-verify requires spec.md and tasks.md. Run /speckit.specify and /speckit.tasks first.
```

### 1.3 Verify bot server is running

Before testing anything, check that the bot's webhook endpoint is reachable. Read the project for a base URL hint (check `.env`, `config.yml`, or any file containing `WEBHOOK_URL`, `BASE_URL`, or `ngrok`). If a URL is found, make a lightweight HTTP check (e.g., GET `/health` or `/`). If the server is not reachable, stop immediately:

```
❌ tg-verify: Bot server is not reachable at {url}.
   Start your bot first, then retry. Example:
     Terminal 1 → ngrok http 8000
     Terminal 2 → uvicorn main:app --host 0.0.0.0 --port 8000
```

If no URL hint is found, skip this check and continue — the bot may use polling instead of webhooks.

### 1.5 Verify MCP servers are reachable

- **telegram-mcp**: Call `get_updates` with `limit=1`. If it fails with a connection error, stop with a clear message asking the user to start the telegram-mcp server.
- **supabase**: Call `list_tables`. If it fails, stop with a message asking the user to connect the Supabase MCP server.

### 1.6 Load configuration

Read `.specify/extensions/tg-verify/tg-verify-config.yml`. Extract:
- `telegram.bot_username` — required; stop if empty
- `telegram.test_chat_id` — required; stop if empty
- `verification.timeout_seconds` — default `30`
- `verification.retry_attempts` — default `3`
- `report.max_findings` — default `50`

---

## Phase 2 — Artifact Extraction

Parse each artifact into a structured in-memory model. Be precise and literal — do not infer beyond what is written.

### 2.1 Parse `spec.md`

Extract and record:
- **Bot commands** — lines like `/command`, `command:`, or explicit mention of Telegram commands. For each, record: command name, trigger, expected response pattern, success criteria.
- **User flows** — numbered steps or scenario blocks describing multi-turn interactions.
- **Acceptance criteria** — lines under headings containing "acceptance", "criteria", "must", "should".
- **Integration points** — any mention of database tables, external services, or data that must be persisted.

### 2.2 Parse `tasks.md`

Build a task inventory:
```
task_inventory = [
  { id, description, status: completed|pending, file_references: [] }
]
```
Status is `completed` if the line has `[x]`, `✅`, or `DONE`. Capture any file paths mentioned inline.

### 2.3 Parse `plan.md` (if present)

Extract:
- Architecture decisions relevant to bot behavior
- Database schema intent (table names, column purposes)
- Expected data flows between bot and Supabase

### 2.4 Parse `constitution.md` (if present)

Build a principles catalog:
```
principles = [
  { id: "P1", text, severity: MUST|SHOULD|MAY }
]
```
`MUST` = lines containing "must", "never", "always", "required". `SHOULD` = "should", "prefer". `MAY` = everything else.

---

## Phase 3 — Supabase Schema Discovery

### 3.1 List all tables

Call `list_tables` via the Supabase MCP server. Record the full list of table names and their columns.

### 3.2 Map spec intent to schema

For each table mentioned in `spec.md` or `plan.md`, confirm it exists in Supabase. Record mismatches (tables the spec expects but that are absent).

### 3.3 Baseline row counts

For each table expected to be written to by the bot, execute:

```sql
SELECT COUNT(*) as row_count FROM {table_name};
```

Record these as pre-verification baselines. You will compare against them after live interaction in Phase 4.

---

## Phase 4 — Live Bot Interaction

For each **bot command or user flow** extracted in Phase 2.1, execute the following sub-steps. Respect `timeout_seconds` and `retry_attempts` from config. Record every result — pass, fail, or partial.

**Important constraints:**
- Use only `test_chat_id` from config; never interact with production chats.
- Keep test messages clearly identifiable (prefix with `[tg-verify test]` when free-form text is needed).
- Do not send the same test message more than `retry_attempts` times.
- If the bot does not respond within `timeout_seconds`, record as **TIMEOUT**.

### 4.1 Per-command test loop

For each extracted bot command `CMD`:

1. **Send trigger**: Use `send_message` to send `CMD` (e.g., `/start`) to `test_chat_id`.
2. **Wait and fetch response**: Call `get_updates` with a small offset after the sent message timestamp. Retry up to `retry_attempts` times with a 3-second gap.
3. **Compare to spec**: Check whether the actual bot reply matches the expected response pattern from Phase 2.1. Record:
   - `PASS` — response matches spec pattern
   - `PARTIAL` — response exists but deviates (record deviation text)
   - `FAIL` — no response, wrong command ignored, or error returned
   - `TIMEOUT` — no response within `timeout_seconds`
4. **Record interaction evidence**: Store `{ command, sent_at, response_text, status, deviation }`.

### 4.2 Multi-turn flow testing

For each user flow from Phase 2.1 that involves multiple steps:

Execute each step sequentially, validating the intermediate state after each turn. Record the full transcript and final outcome.

### 4.3 Error scenario coverage

If `spec.md` defines error handling (invalid input, unauthorized access, missing data), test at least one negative scenario per error type. Record results.

---

## Phase 5 — Database State Validation

After live interaction in Phase 4, validate Supabase state.

### 5.1 Row count delta

For each table with a pre-verification baseline from Phase 3.3, re-run the `COUNT(*)` query. Compare new count to baseline.

- If the spec says interaction X should create a record in table Y, verify the row count increased by the expected amount.
- If the spec says no data should be stored for scenario Z, verify count is unchanged.

### 5.2 Data integrity spot-checks

For each table that received new rows (count delta > 0), run a targeted query to validate the most recent row:

```sql
SELECT * FROM {table_name} ORDER BY created_at DESC LIMIT 5;
```

(Use `id DESC` if no `created_at` column exists.)

Check that:
- Required columns are non-null
- Values conform to types and formats described in `spec.md` or `plan.md`
- No obviously invalid or sentinel values (empty strings for required fields, etc.)

### 5.3 Constitution data rules

For each `MUST`-level principle from Phase 2.4 that references data storage (e.g., "must not store plaintext passwords", "must record user id"), execute a targeted SQL query to verify or falsify the principle.

---

## Phase 6 — Cross-Reference Analysis

Compute six coverage dimensions. Use only evidence gathered in Phases 3–5; do not infer.

### Dimension A — Task Completion

```
completed = count of tasks with status=completed in task_inventory
total     = len(task_inventory)
ratio     = completed / total
```

Severity: **CRITICAL** if ratio < 0.5, **HIGH** if 0.5 ≤ ratio < 0.8, **MEDIUM** if 0.8 ≤ ratio < 1.0, **LOW** if 1.0.

### Dimension B — Bot Command Coverage

```
tested    = count of commands with PASS or PARTIAL in Phase 4 results
specified = count of commands extracted in Phase 2.1
coverage  = tested / specified
```

Severity: **CRITICAL** if coverage < 0.5, **HIGH** if < 0.8, **MEDIUM** if < 1.0, **LOW** if 1.0.

### Dimension C — Acceptance Criteria Alignment

For each acceptance criterion from Phase 2.1, determine whether Phase 4 interaction evidence satisfies it. Mark `VERIFIED`, `UNVERIFIED` (not tested), or `VIOLATED`.

Severity: **CRITICAL** for any `VIOLATED`. **HIGH** if > 30% `UNVERIFIED`. **MEDIUM** if ≤ 30% `UNVERIFIED`.

### Dimension D — Database Integrity

Aggregate all Phase 5 checks. Any failed `MUST` principle check = **CRITICAL**. Any missing expected row = **HIGH**. Unexpected nulls or format violations = **MEDIUM**.

### Dimension E — User Flow Coverage

```
flows_passed = count of multi-turn flows with all steps PASS
flows_total  = count of flows extracted in Phase 2.1
```

Severity: **CRITICAL** if flows_total > 0 and flows_passed = 0, **HIGH** if < 0.7, **MEDIUM** if < 1.0.

### Dimension F — Constitution Alignment

For each `MUST` principle: **CRITICAL** if violated. For each `SHOULD` principle: **HIGH** if violated.

---

## Phase 7 — Report

Output the full verification report in this exact structure. Respect `max_findings` — if the findings table would exceed that limit, aggregate lower-severity findings into a summary line at the bottom.

---

```
## 🤖 tg-verify Report

**Bot**: @{bot_username}  
**Test chat**: {test_chat_id}  
**Artifacts**: spec.md ✅  plan.md {✅|⚠️ missing}  tasks.md ✅  constitution.md {✅|⚠️ missing}  
**Run**: {ISO timestamp}

---

### Coverage Summary

| Dimension | Score | Severity |
|-----------|-------|----------|
| A. Task Completion | {completed}/{total} ({ratio}%) | {severity} |
| B. Bot Command Coverage | {tested}/{specified} ({coverage}%) | {severity} |
| C. Acceptance Criteria | {verified}/{total} verified, {violated} violated | {severity} |
| D. Database Integrity | {passed}/{total} checks passed | {severity} |
| E. User Flow Coverage | {flows_passed}/{flows_total} flows | {severity} |
| F. Constitution Alignment | {ok}/{total} principles met | {severity} |

---

### Findings

| ID | Severity | Dimension | Finding | Evidence |
|----|----------|-----------|---------|----------|
| A1 | CRITICAL/HIGH/MEDIUM/LOW | Task Completion | ... | ... |
| B1 | ... | Bot Command | ... | ... |
...

*(findings truncated at max_findings={max_findings}; {overflow} lower-severity items omitted)*

---

### Bot Interaction Log

| Command/Flow | Status | Expected | Actual | Notes |
|---|---|---|---|---|
| /start | PASS | "Welcome..." | "Welcome..." | |
| /help | PARTIAL | "..." | "..." | Missing X |
...

---

### Database Validation Log

| Table | Pre-count | Post-count | Delta | Status | Notes |
|---|---|---|---|---|---|
| users | 5 | 6 | +1 | ✅ | Row created as expected |
...

---

### Constitution Checks

| Principle | Level | Status | Evidence |
|---|---|---|---|
| P1: must store user_id | MUST | ✅ PASS | user_id non-null in latest row |
...

---

### Recommendations

List findings by severity (CRITICAL → HIGH → MEDIUM → LOW). For each, one actionable fix sentence.

---

*Generated by speckit.tg-verify.run v1.0.0*
```

---

## Execution Constraints

- **Read-only**: Do not write to files, modify database rows, or change bot configuration.
- **Token-efficient**: Aggregate repeated patterns; do not dump raw API responses unless they contain a violation.
- **Deterministic IDs**: Use stable prefixes (A1, A2… B1, B2… F1…) so findings can be referenced across runs.
- **Never auto-decide**: If a finding is ambiguous (e.g., bot responds but format is unclear), record as `PARTIAL` and note the ambiguity — do not guess PASS.
- **Respect test_chat_id**: All telegram-mcp interactions go to `test_chat_id` only.
- **Constitution is non-negotiable**: Any `MUST` violation is always CRITICAL regardless of other scores.
