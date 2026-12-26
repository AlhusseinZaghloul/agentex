---
name: design-test
description: "Design test cases for User Stories on the configured tracker — Azure DevOps or Jira — analyze ACs into test conditions, create titled test artifacts with structured steps (ADO Test Cases linked Tested By; on Jira the issue type the user chooses, linked back to the story), all behind ONE consolidated approval. Pass one or more story IDs."
disable-model-invocation: true
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

Use the **test-design** skill to design and create test cases on the configured tracker
(Azure DevOps or Jira).

Story IDs / scope: (the argument text the user typed after the command's name)

- All board reads and writes go through the skill's bundled scripts
  (`skills/test-design/scripts/create-cases.js`; `testplan.js` for plan/suite/run work —
  ADO only, it refuses Jira configs upfront) — never `az` or `acli`, never hand-composed
  REST. Org/site/project/credentials resolve from the project's config and `.env` by the
  scripts themselves, for whichever tracker is configured.
- Read the project conventions from `./.agentex/test-template.md`; if it doesn't exist,
  scaffold it from the skill's template and ask the user to fill it in before designing.
- Fetch each story with `create-cases.js story --id <id>`, map its ACs to test conditions
  per the skill, and bundle anything genuinely unresolvable (feature not in the map,
  missing persona/assignee — and on Jira the what-to-create artifact choice, since Jira has
  no native Test Case type) into at most ONE question round.
- Validate with the dry run, then show ONE consolidated screen — the conditions table, the
  titled cases with step summaries, the duplicate-check results, and the exact write plan
  (Tested By inline on ADO; create + link intents on Jira) — and wait for the user's
  approval before running `--execute`. Never write without it.
- Finish with the coverage table built from the ledger plus a fresh story read showing the
  links landed; offer to add cases for anything uncovered (a new spec → a new gate).
