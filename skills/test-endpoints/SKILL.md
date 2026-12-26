---
name: test-endpoints
description: "Run the standalone API test pass (\"api-tests\") over every cataloged case, independent of any browser test spec. --edit opens the local suite editor."
disable-model-invocation: true
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

Use the **endpoint-testing** skill to run the standalone API tests.

Arguments: (the argument text the user typed after the command's name)

**Editor form — `--edit [--lang=ar|en]`:** open the local suite editor instead of running.
Follow `<agentex-root>/skills/endpoint-testing/references/suite-editor.md`. The editor
needs no agent; its Run goes through `run_suite.js` directly. Every other form below is
unchanged.

**Parse the arguments:** optional environment — `--env <name>`, `env: <name>` or "on <name>"
selects `environments/<name>.json` (same as `/execute-test`) for the whole run; omitted = the
project's `defaultEnvironment`. Its `api` block targets the catalogs that follow the
environment — `"target": "environment"`, or no `target` and a `baseUrl` that is absent or
exactly `${API_BASE_URL}`; a catalog with `"target": "catalog"` (every `swagger-import`ed one)
or no `target` and any other `baseUrl` keeps its own base URL and auth either way.
Anything else is ignored.

**Before running:**
- If `./integration/` (the endpoint catalog) doesn't exist, stop and point the user at
  `/init-test` — there's nothing to run without cataloged entries.
- If `./integration/api_test_suites/` doesn't exist or has no `*_suite.json` files (searched
  recursively), scaffold `sample_suite.json` from
  `<agentex-root>/skills/endpoint-testing/templates/` (never overwrite an existing
  file), tell the user it's an editable example referencing the catalog's sample entries, and
  continue using it for this run.
- Create `./executions/execu_<YYYY-MM-DD_HH-MM-SS>/api-tests/` for this run's output (plain
  directory creation — this is a flat run, not a multi-session tree).

**Run:**
- Dispatch the bundled **`api-executor`** agent, injecting `CATALOG_DIR` (`./integration`),
  `SUITE_DIR` (`./integration/api_test_suites`), `RUN_DIR` (the folder just created), and
  `ENVIRONMENT` (the parsed environment; `""` when not given). Every case in every suite file
  runs — there's no scope to resolve — except cases carrying `skip` or no `expect`, which the
  runner reports BLOCKED without executing.
- The agent passes a non-empty `ENVIRONMENT` to `run_suite.js` as `--env`, which reaches every
  case's `run_api.js` call. An unknown name comes back BLOCKED per case, listing the
  environments that exist — report it, never retry with another environment.
- Present its returned summary and defect list to the user when it completes.
