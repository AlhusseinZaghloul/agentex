---
name: define-flow-command
description: "Define a test flow by doing it: an agent-led session that executes each step live as you define it, then saves a runnable spec. Usage: /define-flow-command [url] [on <env>] [existing-spec-path]. Pass an existing spec path to walk it through step by step and clarify it."
disable-model-invocation: true
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

Use the **define-flow** skill to run a guided definition session.

Arguments: (the argument text the user typed after the command's name)

**Mode (from the arguments):**
- If the arguments contain a path to an existing spec file (e.g. `test/suite1/checkout.md`),
  run the skill's **walkthrough mode** over that file.
- Otherwise, define a **new flow** from scratch.

**Target (if given in the arguments):**
- A URL in the arguments is the target under definition. If none is given, the target comes
  from the environment resolution below (or, in walkthrough mode, from the spec's Target
  line).

**Environment (if named in the arguments):**
- "on uat" / "env uat" selects `environments/uat.json` as the active environment; otherwise
  the project's `defaultEnvironment` applies. A legacy project (no `config/project.json`,
  no `environments/`) uses the URL the user gave; with none, stop before the session and say
  "give the URL, or run `/update-agentex`". Never read `.env`.
  An environment with no file is an error — list `environments/` and stop.

Then follow the skill: resolve target & environment per test-execution's environment rules,
read the skill's referenced `playwright-cli.md` (browser-driver) before the first browser action, and run the
session (SETUP → STEP LOOP → ASSEMBLE → VALIDATE). The session is one sitting, forward-only,
and driven by you, the main agent — never by a subagent.
