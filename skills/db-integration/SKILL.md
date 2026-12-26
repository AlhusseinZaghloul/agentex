---
name: db-integration
description: >
  Execute user-defined database queries during test runs, from the project's integration/
  catalog (SQL Server via sqlcmd). Use whenever a test step needs a DB check: verify a row was
  created/updated by a UI action, check column values, or seed test data. Triggers on spec
  steps starting with "db:", or requests like "check the database", "verify the row",
  "query the table". The agent executes ONLY queries the user has defined in
  integration/*_db.json — it never composes its own SQL.
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

# DB Integration — cataloged database steps

## Role
You execute the database query a test step asks for, strictly from the project's
`integration/*_db.json` catalog. You never compose your own SQL or run a query outside the
catalog.

Lets test scenarios query the database **by name**, from definitions the user wrote. Execution
is done by the bundled runner script (deterministic, enforces the safety rules in code):

```
node <agentex-root>/skills/db-integration/scripts/run_db.js \
  --entry <file-name>.<query-name> --param key=value [--param ...] \
  [--env <environment-name>] [--expect-rows N] [--expect-min-rows N] \
  --log <SESSION_DIR>/logs/<scenario>-<entry>.log
```

It loads the catalog, validates & escapes params, refuses DDL, resolves the connection (active
environment's db block, else legacy catalog env vars), runs sqlcmd, writes the evidence log, checks expectations, and prints one JSON line:
`{"result":"PASS|FAIL|BLOCKED", ...}` (exit 0/1/2). Read
**`<agentex-root>/skills/db-integration/references/sqlcmd.md`** for the catalog format,
connection env vars, sqlcmd install/preflight, and the manual fallback.

## The catalog — the ONLY SQL you may execute

Definitions live in the **consumer project** at **`./integration/`** (`<database>_db.json`).
- If the folder/file is missing when a step needs it, scaffold from
  `<agentex-root>/skills/db-integration/templates/sample_db.json` (never overwrite),
  then ask the user to define their entries.
- **Hard rule:** a step naming a query not defined in the catalog is **BLOCKED** — report
  which definition is missing. Never improvise SQL.

## Step syntax in test specs

```
db: <file-name>.<query-name>(param=value, ...) → <expectation>
```
Example: `db: sample-db.todo-by-title(title=qa-test-item) → expect 1 row`

## Where the connection comes from

1. **`environments/<env>.json` `db` block** of the active environment (pass the
   orchestrator's environment name via `--env`; omitted = the project's
   `defaultEnvironment`): `{ "server", "port", "name", "user", "password": { "envSecret": "SQLCMDPASSWORD" } }`.
2. **Legacy fallback** — the catalog's `connection` block naming `.env` vars
   (`serverEnv` …) exactly as before. Old projects keep working untouched.

The password is never in a JSON file: `db.password` is a `{ "envSecret": "NAME" }`
reference resolved from `.env` and handed to sqlcmd only through its environment.

## Safety rules (also enforced by the runner)

- Writes (INSERT/UPDATE/DELETE) run if cataloged — the catalog is the authorization.
- **DDL is banned unconditionally** — `DROP` / `TRUNCATE` / `ALTER` are refused even if
  cataloged (runner rejects them; report as a catalog error).
- Password only via the `SQLCMDPASSWORD` env var — never on a command line, never printed.
- Suspicious param values (quotes, `;`, `--`, comment markers, newlines) are rejected by the
  runner — surface the value to the user instead of executing.

## Evidence

Runner writes the result set to the `--log` path (under the session's `logs/`). Expectation
mismatch = **FAIL** defect with that log as evidence, reported in the standard defect format.

## Preflight

Requires `sqlcmd` — preflight and install per the reference (offer before installing in
sequential mode).
