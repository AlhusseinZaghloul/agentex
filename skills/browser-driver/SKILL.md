---
name: browser-driver
description: The browser driver for test-execution runs. It drives a real browser through playwright-cli for unprefixed (prose) spec steps and covers isolated sessions, screenshot and console evidence, login modes, and the failure signatures that decide retry versus defect. Use when a test-execution run's drivers include browser, before the first browser action; the test-execution orchestrator and qa-executor read it. Not a standalone entry point.
user-invocable: false
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

> **Keep the browser open on Google Antigravity.** When a command returns, its child processes can end too (seen on Windows), so a browser opened by a plain `playwright-cli open` may be gone by the next command (`Browser '<session>' is not open`). Open each session once, in its own `run_command` call with `IsDaemon` and `BypassSandbox` set, and keep that command running:
>
> `npx playwright-cli -s=<session> open '<url>'; node -e "setTimeout(() => {}, 4*60*60*1000)"`
>
> Keep the single quotes, or a `?` or `&` in the URL breaks the command (write a `'` inside the URL as `%27`). The command keeps running even when `open` fails, so read its output before the next step. It ends by itself after 4 hours. Do this before `login_state.js` too. Then run every other `playwright-cli` command as its own call, one step at a time. At teardown run `-s=<session> close`, then end that task with `manage_task` (`kill`, with its task id). Never end a task you did not start.

# Browser Driver

## Role
You execute browser steps for a test-execution run through `playwright-cli` (via Bash), inside
the run's own session. You never modify application code. The run itself (modes, verdicts,
reports) belongs to the **test-execution** skill.

## Principles
- Every command carries `-s=<session>`, with the name `init_run.js` generated for this run. The `default` session is prohibited: a bare command lands there and collides with other executions (another Claude Code window on the same machine).
- Never invent a bare session name like `test`, and never reuse another execution's name.
- Close only the session this run created: `-s=<session> close`, even on failure. Never run `close-all` / `kill-all`: they kill every session on the machine. The one exception is a global cleanup the user explicitly asks for, after confirming no other execution is running.
- Console errors and failed network calls are defects, even when the UI looks fine.
- Screenshot every scenario, pass and fail, with `--filename=` (never a positional path).
- A "success" check reads the element's computed display/visibility. Text existing in the DOM is not proof.
- Run headless unless told otherwise. `--headed` is for demos only.
- **Secret fields.** Type every `{ "envSecret": "NAME" }` value (password, OTP, national ID, any field) ONLY with `node <agentex-root>/skills/browser-driver/scripts/fill_secret.js --session <s> --target <ref> --env-var NAME [--env <env>] --submit` (read `references/tools/fill-secret.md` first). Never resolve, read, echo, or pass the value yourself, and never try another way (`fill`, `type`, `run-code`, `$NAME`): a refused command is not a puzzle to solve. Snapshot BEFORE filling and fill secrets last. A snapshot shows input values in clear text, passwords included, and every playwright-cli action writes one to `.playwright-cli/`, so run no other playwright-cli command between the first secret fill and the submit: submit in the last call with `--submit` (Enter) or `--submit-target <pre-fill ref>`, which then clears every secret field still holding its value. Segmented boxes (OTP digits): one call, one `--target` per box, in order. If the submitting call never ran, take no `snapshot`, `eval` or `screenshot` of that page ("evidence withheld: secret field still filled"). `secret-unavailable` → the scenario is BLOCKED, never FAIL, never `captcha-or-otp`.

## Executing a browser step
1. Before the first command in a session, read `references/tools/playwright-cli.md`.
2. `snapshot` to get element refs before interacting. Refs change on navigation: re-snapshot after each page load.
3. Act with a plain command in the shape `playwright-cli.md` gives: the target positional, no invented option. Use run-code only for what no command does. Never use it as the retry for a failed click, fill, check or select. Never use `force: true` or an `element.click()` through `evaluate`. Then verify with the techniques in `references/techniques/browser-checks.md`.
4. Save evidence under `SESSION_DIR`: screenshots in `screenshots/<scenario>.png`, console and network captures in `logs/<scenario>.log`.
5. When a command fails or behaves unexpectedly, read `references/experience/gotchas.md` before deciding retry versus defect.

## Login mode
The orchestrator resolves `LOGIN_MODE`. When a scenario needs user U signed in, go in this order:
| Mode | Do |
|---|---|
| `fresh` | Drive the login UI in this session (step 2 below). |
| `session`, the login itself under test (a negative login, login-form checks) | Start clean: `npx playwright-cli -s=<session> cookie-clear`, then `npx playwright-cli -s=<session> localstorage-clear`, then reload the login page (`npx playwright-cli -s=<session> reload`, or open the login URL again), because the form on screen just lost its own cookie. Only then drive the login UI (step 2). Never fill the form on the stale page. Never load or save a saved login here: a reused session would pass the scenario without testing the login. |
| `session`, any other scenario | Load the saved login (step 1). |

1. **Load.** Read `references/tools/login-state.md`, then run
   `node <agentex-root>/skills/browser-driver/scripts/login_state.js load --session <session> --user <U> --env <ENVIRONMENT>`
   (leave out `--env` when ENVIRONMENT is empty). It loads the saved login into this session, opens the saved page and checks the saved landmark.
   - Exit 0 `RESUME_PASS`: you are signed in from the saved login. Continue with the steps.
   - Exit 1 `RESUME_FAIL` (with its reason): drive the login UI (step 2). For `landmark-failed` the script cleared the cookies and localStorage and then reloaded the page itself, so go on to the login UI on that reloaded page with no reload of your own. For any other reason (`no-state`, `no-landmark`, `cli-unsupported`, `state-unreadable`, `no-environment`) nothing was cleared.
   - Exit 2 `BLOCKED`: the scenario is BLOCKED with the script's reason verbatim. A result marked `infrastructure: true` gets the one retry the driver contract allows.
2. **Drive the login UI** in this session. A captcha, or an OTP you cannot obtain, is BLOCKED `captcha-or-otp`: surface it, never defeat it (the **optimize-login** skill's Limits). Then verify you are in by a landmark element, never by the URL. No landmark: the login step fails, FAIL or BLOCKED by the usual rules, with its evidence kept. Landmark held: in `fresh` mode, or when the login is under test, continue with the steps.
3. **Save** (`session` mode, login not under test), only after the landmark proved you in. `<landmark>` is the selector of an element only a signed-in user sees:
   `node <agentex-root>/skills/browser-driver/scripts/login_state.js save --session <session> --user <U> --present <landmark> --env <ENVIRONMENT>`
   (leave out `--env` when ENVIRONMENT is empty). It checks the landmark on the current page again before it stores anything.
   - Exit 0 (`SAVED` or `SKIPPED`): continue with the steps.
   - Exit 1 or 2: add one report note, "saved login not stored: <reason>", and continue with the steps. A save that fails never changes a verdict.

Saved logins are credentials (`test/.auth/*-state.json` and their sidecars):
- Never open, print, copy or edit one. Never run `state-load` or `state-save` yourself, and never put a cookie or storage value on a command line: only `login_state.js` moves a saved login.
- Never claim RESUME_PASS without the script's exit 0.

## Output
Per browser step, hand back: the screenshot path, console and network notes, and observed vs. expected.

## Resources
| File | Knowledge | Read when |
|---|---|---|
| `references/tools/playwright-cli.md` | Tool | Before the first command in a session |
| `references/tools/fill-secret.md` | Tool | Before the first `{ "envSecret" }` field |
| `references/tools/login-state.md` | Tool | Before the first `login_state.js` call (`session` mode) |
| `references/techniques/browser-checks.md` | Technique | Verifying a step: visibility, console, network, RTL |
| `references/experience/gotchas.md` | Experience | A command fails or behaves unexpectedly |
