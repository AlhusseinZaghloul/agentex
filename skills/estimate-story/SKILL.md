---
name: estimate-story
description: "Estimate QA effort for named User Stories (Azure DevOps IDs or Jira keys) and create the `[Testing]` tasks your project's `config/estimation.json` defines, proposed from your team's last closed sprints on the first run, behind ONE consolidated approval. No IDs → the current sprint (same as `/estimate-sprint`)."
disable-model-invocation: true
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

Use the **task-estimation** skill to estimate and create QA testing tasks on the configured
tracker (Azure DevOps or Jira).

Scope / notes: (the argument text the user typed after the command's name)

- All board reads and writes go through the skill's bundled script
  (`skills/task-estimation/scripts/create-tasks.js`) — never `az` or `acli`, never
  hand-composed REST. Org/site/project/credentials resolve from the project's config and
  `.env` by the script itself, for whichever tracker is configured.
- If the arguments name specific story IDs (or Jira issue keys), limit the run to those
  (`stories --ids …`); otherwise use the current sprint's User Stories
  (`stories --current-sprint`), exactly like `/estimate-sprint`.
- Run the script's `estimation` read first. With `config/estimation.json` present, its enabled
  tasks and factors drive the run; an invalid file stops the run naming every problem. With
  no file yet, the run proposes one from the team's last closed sprints (or labelled starter
  defaults) on the same screen. Never edit, repair or replace the file — it is the user's.
- Follow the skill's three phases: read + rate every story first, bundle any genuinely open
  questions (missing team/assignee, skip-vs-add on stories with existing `[Testing]` tasks, a
  multi-open-sprint, board or sub-task-type choice on Jira) into at most ONE question round,
  then show ONE consolidated screen — the file or the proposal (abnormal values with their
  three choices), per-story ratings and hours, and the exact write plan — and wait for the
  user's approval ("yes" / "تمام" / "approved") before running `--execute`. Never write without
  it.
- Report the result from the script's ledger: the file line on a first run and every task done
  (ID + URL) or not-done (reason); a partial result is a failure, and remediation is the
  user's call.
