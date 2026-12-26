---
name: ask-kb-command
description: "Ask the project's Knowledge Base a natural-language question via the KB Ask API and show the answer with its sources. Usage: /ask-kb-command <question>, or /ask-kb-command <project>: <question> to target a specific project."
disable-model-invocation: true
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

Answer the user's question from the project's Knowledge Base using the **ask-kb** skill's
runner. This is a read-only lookup — the answer is advisory context, never a PASS/FAIL verdict.

Question / arguments: (the argument text the user typed after the command's name)

Do this:

1. **Parse the arguments:**
   - If they begin with `<project>:` (e.g. `acme-store: how does the checkout flow work?`), use that as
     the project and the rest as the question.
   - Otherwise the whole string is the question; pass no `--project` and the runner resolves the
     default itself: `config/project.json` (`kb.project`) → `KB_PROJECT` (environment or `.env`,
     read by the runner) → `agentex.config.json` (`kb.project`). Never read `.env`.
   - If the argument text is empty, ask the user what they want to ask the KB, then stop.

2. **Run the bundled runner** (it reads `baseUrl` / `project` / `org` from `config/project.json`'s
   `kb` block first, falling back to `KB_ASK_BASE_URL` / `KB_PROJECT` / `KB_ORG` in `.env`; the
   API key always comes from `KB_ASK_API_KEY` in `.env`. Sends the `x-api-key` header when the
   key is set, and never composes any other request). Create `./executions/ask-kb/` first if
   missing:

   ```
   node <agentex-root>/skills/ask-kb/scripts/ask_kb.js \
     --question "<question>" [--project <id>] --log ./executions/ask-kb/last.log
   ```

3. **Read the one-line JSON result and present it:**
   - `OK` → render the `answer` as markdown, then list the `sources`. If `cached` is `true`,
     note the answer came from cache.
   - `NOT_COVERED` → tell the user it is not covered in the knowledge base. Do NOT invent an
     answer.
   - `BLOCKED` → report the `reason` verbatim and stop (do not retry). Common cases:
     `KB_ASK_BASE_URL` not set → tell them to set `kb.baseUrl` in `config/project.json` or `KB_ASK_BASE_URL` in `.env`;
     `404` unknown/empty project → the project has no KB on the server;
     `401` → set/fix `KB_ASK_API_KEY` in `.env`.

Never print or log the API key. For the full endpoint contract, see
`<agentex-root>/skills/ask-kb/references/kb-ask-api.md`.
