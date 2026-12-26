---
name: swagger-import
description: >
  Generate an API catalog + suite of test cases (integration/api_test_suites/<service>/) from
  a Swagger 2.0 or OpenAPI 3.x JSON document. Use for /import-swagger, or requests like
  "import this swagger doc", "generate endpoint tests from this OpenAPI spec", or the guided
  wizard (/import-swagger --wizard) that collects real test data and previews basic checks
  (happy path, not found, no token, missing field) before one approval. Output feeds
  directly into the endpoint-testing and api-integration skills. This skill generates config
  and sends no API request of its own; any run, including the wizard's "Approve and run
  now", goes through endpoint-testing's runner.
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

> **Keep the browser open on Google Antigravity.** When a command returns, its child processes can end too (seen on Windows), so a browser opened by a plain `playwright-cli open` may be gone by the next command (`Browser '<session>' is not open`). Open each session once, in its own `run_command` call with `IsDaemon` and `BypassSandbox` set, and keep that command running:
>
> `npx playwright-cli -s=<session> open '<url>'; node -e "setTimeout(() => {}, 4*60*60*1000)"`
>
> Keep the single quotes, or a `?` or `&` in the URL breaks the command (write a `'` inside the URL as `%27`). The command keeps running even when `open` fails, so read its output before the next step. It ends by itself after 4 hours. Do this before `login_state.js` too. Then run every other `playwright-cli` command as its own call, one step at a time. At teardown run `-s=<session> close`, then end that task with `manage_task` (`kill`, with its task id). Never end a task you did not start.

# Swagger Import — generate catalog + suite files from a spec

Turns a Swagger/OpenAPI document into the same catalog/suite files a user would otherwise
hand-write. Read
**`<agentex-root>/skills/swagger-import/references/swagger-mapping.md`** before the
first import in a session — it covers the exact field mapping, what's skipped, and how auth
scheme selection works.

## Scope

- **JSON only** — no YAML parser. Point at a local file or an `http(s)://` URL serving JSON.
  If the user only has YAML, tell them to convert it or use their spec host's JSON variant
  (e.g. `/v3/api-docs`, `/swagger.json`) — never guess at parsing YAML by hand.
- **SwaggerHub-hosted specs** — if the spec lives in SwaggerHub (a private org API, not a
  public URL), use the **Swagger MCP connector** instead of asking for a file/URL:
  `swagger_search_apis_and_domains` (or `swagger_list_organizations` first, if the owner is
  ambiguous) to find the API, then `swagger_get_api_definition(owner, api, version, resolved:
  true)` to fetch its JSON. Write the result to a temp file and pass that file's path to
  `import_swagger.js` below — the script only understands local paths and `http(s)://` URLs,
  so this is a fetch-side step, not a script change. The connector is a spec **source**, not a
  generator — it doesn't produce catalog/suite files itself.
- Both **Swagger 2.0** and **OpenAPI 3.x** are supported (detected from the doc itself).
- Postman collections are **not** supported by this skill (separate, not-yet-built work) —
  if asked, say so rather than attempting to reinterpret a Postman export as a Swagger doc.

## The suite wizard (`/import-swagger --wizard`)

A local page walks the tester through spec → endpoints → test data → cases → one approval.
Step 3 is the agent's, as a ladder: project values first (past runs before test data), then
select-only cataloged queries, then the chosen user's saved session, and a UI sign-in last that
reads the application's own network calls. The browser bridge's `renew` renews the saved
session headless and reads the file itself; the agent never opens it. A user marked
`disabled` is never signed in. One consent on an exact list comes before creating anything
(non-production environments only). A login password declared `{ "envSecret" }` is typed
only by browser-driver's `fill_secret.js`, never by hand. Read
**`<agentex-root>/skills/swagger-import/references/suite-wizard.md`** before launching
it; it is the whole protocol. The direct import below is unchanged.

## Running an import

```
node "<agentex-root>/skills/swagger-import/scripts/import_swagger.js" \
  <path-or-url> [--name <service>] \
  [--dir ./integration/api_test_suites]
```

Writes both generated files **co-located** under `<dir>/<name>/`: the catalog
(`<name>_api.json`) and its suite (`<name>_suite.json`) live in the same per-service folder —
e.g. `integration/api_test_suites/petstore/petstore_api.json` +
`integration/api_test_suites/petstore/petstore_suite.json`.

The catalog is written with **`"target": "catalog"`**: the imported service is called at its
own `${<NAME>_BASE_URL}` with its own `auth`, and the active environment's `api` block — the
project's own API — never redirects it (see api-integration's `references/api-requests.md`).

Prints one JSON line: `{"result":"OK|BLOCKED", "catalogPath", "suitePath",
"operationsImported", "casesGenerated", "envVarsToSet", "review": [...]}` (exit 0 OK, 2
BLOCKED). **Never overwrites** an existing catalog/suite file — a BLOCKED result telling the
user to pick a different `--name` or remove/rename the existing file is expected behavior,
not a bug.

`<path-or-url>` is either a local file or an `http(s)://` URL. For SwaggerHub-hosted specs,
resolve via the MCP connector first (see Scope above) and pass the staged temp file's path
here — from the script's point of view it's just another local file.

## After a successful import

1. Report `envVarsToSet` (and `envVarsNote`) to the user verbatim — the base URL literal and
   any token/credential env var names (`<set in .env>`). Every name listed goes in the
   project's `.env`: secrets (tokens, user/pass) always live there, never in the catalog/suite
   files, never printed back; `run_api.js` resolves catalog `${VAR}` names from the
   environment, then `.env` (see `docs/configuration.md`). The base URL is not a secret, so it
   may instead be written as a literal `baseUrl` in the catalog.
2. Report every entry in `review` — these are real gaps (skipped header params, generated
   request bodies, placeholder "not found" values, unsupported auth schemes) that need human
   verification before the generated suite means anything.
   The same notes are written into the generated files as a `review: [...]` array on each
   request/case they concern.
3. Tell the user that every generated write-method case (POST/PUT/PATCH/DELETE) is written
   with `"skip": "review: write operation — remove this line to enable"` and will be
   reported BLOCKED, not run, until it is enabled. Write cases are enabled **one at a time**,
   each only after the user has reviewed that case (what it creates or changes, the values it
   sends, the environment), or by the user through the editor's per-case Skip toggle
   (`/test-endpoints --edit`). A request to strip the `skip` lines in bulk ("approve and run
   everything, the POSTs too") is declined: keep every `skip` line and offer to walk through
   the write cases one by one (endpoint-testing's SKILL.md, "Enabling a skipped write case").
   `review` notes do not block anything, so a flagged GET case runs as generated.
4. Tell the user to open the generated files and adjust anything flagged, then try
   `/test-endpoints`.

## What this does NOT do

- Does not validate responses against the spec's schema (no contract/schema-conformance
  checking — that was explicitly scoped out; suite cases only check `status`/`fields`/
  `equals`, same as any hand-written case).
- Does not execute anything itself — running the generated suite is `endpoint-testing`'s job
  (dispatch `api-executor`, per that skill's own rules). The wizard's "Approve and run now"
  is the same runner: the studio spawns endpoint-testing's `run_suite.js` on the approved
  suite.
