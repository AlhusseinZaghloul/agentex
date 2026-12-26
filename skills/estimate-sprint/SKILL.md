---
name: estimate-sprint
description: "Estimate QA effort for every User Story in the current sprint on the configured tracker (Azure DevOps or Jira) and create their `[Testing]` tasks from the project's `config/estimation.json` (proposed from your team's last closed sprints on the first run), behind ONE consolidated approval."
disable-model-invocation: true
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

Use the **task-estimation** skill to estimate and create QA testing tasks for the whole current
sprint on the configured tracker (Azure DevOps or Jira).

Run notes: (the argument text the user typed after the command's name)

- The arguments carry run notes only: which open sprint (Jira, when several are open), the
  team (Azure DevOps), or how many past sprints the first-run proposal reads. If they name
  story IDs or issue keys instead, say that `/estimate-story <ids>` estimates named stories,
  and stop without reading anything.
- The stories are the current sprint's (`stories --current-sprint`), read through the skill's
  bundled script (`skills/task-estimation/scripts/create-tasks.js`) — never `az` or `acli`,
  never hand-composed REST.
- Same flow, same file, same gate as `/estimate-story`: the script's `estimation` read first
  (`config/estimation.json`, or a first-run proposal from the team's last closed sprints),
  then the skill's three phases — at most ONE bundled question round, ONE consolidated screen,
  and the user's approval before `--execute`. Never edit the file; never write without the
  approval.
- Report the result from the script's ledger; a partial result is a failure, and remediation
  is the user's call.
