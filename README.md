# spec-kit-tg-verify

Post-implementation quality gate for Telegram bots. Validates live bot behavior and Supabase database state against your project's specification artifacts (`spec.md`, `plan.md`, `tasks.md`, `constitution.md`).

**Must run after `/speckit.implement` has completed.**

## What it does

`/speckit.tg-verify.run` executes a seven-phase verification pass:

1. **Prerequisite gate** — confirms `/speckit.implement` ran, all spec artifacts exist, and both MCP servers are reachable
2. **Artifact extraction** — parses spec.md, tasks.md, plan.md, constitution.md into structured models
3. **Supabase schema discovery** — maps expected tables from spec to actual Supabase schema; records baseline row counts
4. **Live bot interaction** — sends each bot command and multi-turn flow to a dedicated test chat via telegram-mcp; compares responses to spec expectations
5. **Database state validation** — re-queries Supabase after interaction; verifies row deltas, data integrity, and constitution data rules
6. **Cross-reference analysis** — scores six dimensions (task completion, command coverage, acceptance criteria, DB integrity, flow coverage, constitution alignment)
7. **Report** — structured markdown findings table with severity ratings, interaction log, DB validation log, and constitution checks

## Prerequisites

Same as spec-kit-verify, plus:

- `speckit.implement` completed (tasks.md has at least one `[x]` task)
- `spec.md` and `tasks.md` present in `.specify/`, `docs/`, or project root
- **telegram-mcp** server running and connected
- **Supabase** MCP server connected
- `tg-verify-config.yml` filled in with bot username and test chat ID

## Installation

```bash
specify extension add tg-verify

# Or install from local directory
specify extension add --dev /path/to/spec-kit-tg-verify
```

## Configuration

1. Create the config file from the template:

   ```bash
   cp .specify/extensions/tg-verify/config-template.yml \
      .specify/extensions/tg-verify/tg-verify-config.yml
   ```

2. Edit the config and set required values:

   ```yaml
   telegram:
     bot_username: "my_awesome_bot"   # without @
     test_chat_id: "123456789"        # numeric chat ID

   supabase:
     project_ref: ""  # leave empty to auto-detect from .mcp.json
   ```

3. Ensure your `.mcp.json` includes both `telegram-mcp` and `supabase` servers.

## Usage

### Manual invocation

```
/speckit.tg-verify.run
```

### Automatic hook (after implement)

The extension registers an `after_implement` hook. When `/speckit.implement` finishes, you will be prompted:

```
Run tg-verify to validate the Telegram bot implementation against its specification?
```

Answer yes to run verification automatically.

### Workflow position

```
/speckit.specify
/speckit.plan
/speckit.tasks
/speckit.implement
/speckit.tg-verify.run   ← this extension
```

## Configuration Reference

| Setting | Type | Required | Default | Description |
|---------|------|----------|---------|-------------|
| `telegram.bot_username` | string | Yes | — | Bot username without `@` |
| `telegram.test_chat_id` | string | Yes | — | Numeric chat ID for test interactions |
| `supabase.project_ref` | string | No | auto | Supabase project ref (overrides .mcp.json) |
| `verification.timeout_seconds` | integer | No | 30 | Seconds to wait for bot response |
| `verification.retry_attempts` | integer | No | 3 | Fetch retries per command |
| `report.max_findings` | integer | No | 50 | Max rows in findings table |

## Environment Variables

```bash
export SPECKIT_TG_VERIFY_TELEGRAM_BOT_USERNAME="my_bot"
export SPECKIT_TG_VERIFY_TELEGRAM_TEST_CHAT_ID="123456789"
export SPECKIT_TG_VERIFY_VERIFICATION_TIMEOUT_SECONDS="60"
export SPECKIT_TG_VERIFY_REPORT_MAX_FINDINGS="100"
```

## Report Output

The command produces a structured markdown report with:

- **Coverage summary table** — six dimensions scored with severity (CRITICAL/HIGH/MEDIUM/LOW)
- **Findings table** — individual issues with stable IDs (A1, B1, C1…) for tracking across runs
- **Bot interaction log** — every command tested with expected vs actual response
- **Database validation log** — row count deltas and integrity checks per table
- **Constitution checks** — pass/fail for each MUST/SHOULD principle
- **Recommendations** — one actionable fix sentence per finding

## Severity Scale

| Severity | Examples |
|----------|----------|
| CRITICAL | Constitution MUST violation; zero bot commands responding; spec-required tables missing |
| HIGH | Acceptance criteria violated; >30% commands failing; unexpected null in required column |
| MEDIUM | Response format deviates from spec; partial flow failure; SHOULD principle violated |
| LOW | Minor naming inconsistency; cosmetic response deviation |

## Troubleshooting

### "telegram-mcp not reachable"

Start the telegram-mcp server and ensure it is listed in `enabledMcpjsonServers` in `.claude/settings.local.json`.

### "Supabase MCP not reachable"

Ensure the Supabase MCP server is listed in `.mcp.json` with a valid project ref and you are authenticated.

### "bot_username is required"

Edit `.specify/extensions/tg-verify/tg-verify-config.yml` and set `telegram.bot_username`.

### Bot does not respond (TIMEOUT)

- Verify the bot is running and deployed
- Confirm `test_chat_id` is a chat the bot has access to
- Check the bot's webhook or polling is active
- Increase `verification.timeout_seconds` in config

## License

MIT

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

---

*spec-kit-tg-verify v1.0.0 — Spec Kit >=0.1.0*
