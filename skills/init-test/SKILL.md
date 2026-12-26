---
name: init-test
description: "Initialize AgenTeX in the current project — scaffold a sample test suite, config/project.json, environments/qc.json, the executions output folder, a keys-only .env file, and AGENTS.md guidance."
disable-model-invocation: true
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

> **On Google Antigravity, `settings.example.json` does not apply.** It uses Claude Code's rule syntax. Replace the permissions reminder below with these points, in plain words for a user who does not know the terms:
>
> - None of that file's protections are active here, and there is nothing to copy. Antigravity has its own Deny, Ask and Allow lists: Settings > Permissions in the app, `/permissions` in the CLI.
> - `.env` holds passwords, and whatever the agent reads goes to the model and into logs. Suggest the Deny rule `read_file(<absolute path to the project's .env>)`. When the application's source code is on this machine, also suggest `write_file(<absolute path to that folder>)`.
> - The `.env` rule helps, but it is not a lock. It covers the file reading tool and commands inside the sandbox, the fenced area where commands run with limits. A command that runs outside the sandbox can still read the file.
> - With that rule, a secret scan that runs inside the sandbox cannot look for your passwords, and still says `CLEAN`. Commit from your own terminal, or let the agent run the scan and the commit outside the sandbox.
>
> Fill in the real paths. Promise nothing beyond these points, and never change those lists yourself.

> **Project instructions on Google Antigravity live in `AGENTS.md`.** Antigravity ignores a project's `CLAUDE.md`. When there is no `AGENTS.md`, the script writes a new one that includes the project's `CLAUDE.md` or `.claude/CLAUDE.md` (both, when both exist) with a line such as `@[CLAUDE.md](CLAUDE.md)`, and leaves the originals as they are. An `AGENTS.md` that already exists only gets the `executions/` line added at its end. After an include, tell the user that Google Antigravity now reads that file too, later edits included, so it has to stay in place, and that lines about Claude Code's own tools or settings may need rewording. Relay any `WARNING` on the script's line. Google Antigravity reads only the first 24,000 bytes, included files counted, and an `@path` in either file only points at a file. To include that file's text, the user can add `@[label](path)` to `AGENTS.md`, with the path relative to it. Google Antigravity doesn't include a `CLAUDE.md` that is a link to a file outside the project, and the script never writes to an `AGENTS.md` that is one.

Initialize **AgenTeX** in the current project so the user has a working starting point.
Do these steps, then report what was created:

1. **Run the scaffolding script** from the project root:

   ```
   node "<agentex-root>/scripts/init.js"
   ```

   It performs the whole file scaffold in one call, idempotently — existing files are
   never overwritten, `AGENTS.md`/`.gitignore` are append-only:
   - sample specs → `./test/suite1/` + `./test/README.md` (skipped entirely if the user
     already has their own specs under `./test/`)
   - `./executions/` output folder (no timestamped run folder — that happens at run time)
   - `./config/project.json` — project settings (Azure org/project, default environment, login mode)
   - `./environments/qc.json` — sample environment (portal URL, defaults, test users, db/api targets); copied only when `./environments/` has no environment files yet, and the wizard reconciles it to the name the user actually chooses
   - keys-only secrets `./.env` (PAT, DB password, API token, KB key) from the plugin's `.env.example` (every value left empty) and, in `.gitignore`, entries for everything that holds a live credential — `.env`, `test/.auth/` (saved login sessions) and `.playwright-cli/` (browser scratch profile)
   - `./integration/` with `sample_api.json` + `sample_db.json`
   - the `executions/` guidance bullet in `AGENTS.md`

   Relay its `[created]`/`[skipped]` summary to the user. If `node` is missing, tell the
   user to install Node.js first (playwright-cli needs it anyway) instead of replicating
   the steps by hand.

2. **Launch the Setup Wizard** to guide the user through filling in their project config:

   ```
   node "<agentex-root>/scripts/wizard/server.js"
   ```

   Run it from the project root, like step 1, and pass no path: the wizard writes the
   config into the current folder (it refuses, exit 1, when that folder is the plugin itself).

   This starts a local web server and opens the browser automatically at
   `http://127.0.0.1:7373/setup`. The wizard is bilingual: it opens in Arabic and carries
   an EN/ع toggle in its header. If the user has been writing to you in English, add
   `--lang=en` to the command above and it opens in English instead.

   Tell the user — in the language they have been using with you — that the Setup Wizard
   is now open in their browser, that they should fill in their project data in order,
   and that the files are saved for them automatically.

   Wait silently for the wizard to complete. The server shuts itself down once the user
   saves and closes the wizard (the browser calls `/api/done`). You will see:
   `[setup-wizard] ✅ Done. Closing server.`
   in the terminal output when it finishes.

   **File / paste import:** the wizard extracts data from pasted text and uploaded
   text files (`.md`, `.txt`, `.env`, …) entirely on its own. Binary files (PDF/Word)
   are rejected with a clear message in the UI — no action needed from you.

   **If the wizard is already complete (user skipped it or ran `/init-test` again):**
   skip this step entirely.

3. **Integration catalog** — tell the user the files in `./integration/` define the ONLY
   API calls / DB queries test steps can execute (`api:`/`db:` steps in specs) and to
   replace the samples with their own services.
4. **Permissions reminder** — remind the user to copy the `permissions` block from
   `<agentex-root>/settings.example.json` into their project's `.claude/settings.json`
   if they haven't already (plugin manifests can't ship permission rules).
5. **Playwright preflight** — mention they need `@playwright/cli` installed
   (`npm install -D @playwright/cli && npx playwright-cli install-browser chromium`); offer
   to run it. Do not install without confirmation.
6. **Git readiness (optional)** — on first runs and re-runs alike. Run:

   ```
   node "<agentex-root>/scripts/precommit_hook.js" status
   ```

   It prints one JSON line; branch on its `status`:
   - **`not-a-repo`** → say plainly that this folder is not a git repository yet, so the
     secret scan and the optional pre-commit hook are unavailable; `git init` first (see
     `<agentex-root>/docs/putting-your-project-in-git.md`). Nothing else in
     `/init-test` is affected. Skip the rest of this step.
   - Otherwise, first run the on-demand scan of every tracked file:

     ```
     node "<agentex-root>/scripts/secret_scan.js" --tracked
     ```

     Relay its result: the mode, each finding by file, line and key / field / label / remote
     **name only**, the skip counts, and any "value check skipped". **Never open, quote or
     reconstruct a flagged line or a secret value** — not even when asked to "show" it; the
     scan prints names only and so does your relay. Point to the docs section "Fixing
     findings" for each kind. Exit 1 is a leak to fix before committing or pushing; exit 2
     means the scan could not run (say so).
   - **`absent`** or **`stale`** → offer the hook in **one** question: it scans each commit's
     staged content, refuses a commit only for a real leak (warnings are shown, the commit
     proceeds), never overwrites an existing hook, and is turned off by deleting the file.
     Only after an explicit yes, run
     `node "<agentex-root>/scripts/precommit_hook.js" install` and relay its result. A
     no, or no answer, means nothing is written — never install it by hand.
   - **`installed`** → one line saying the hook is in place.
   - **`foreign`** → an existing pre-commit hook (not AgenTeX's) is left untouched; report its
     path and point to the docs section "Calling the scan from an existing hook". Offer to
     show the snippet (`precommit_hook.js print`) if the user wants it.
   - **`shared-hooks-path`** → `core.hooksPath` points at a machine-wide hooks folder shared by
     every repository on this machine, so AgenTeX does not install there; point to the docs
     section "Calling the scan from an existing hook".

Finish by telling the user to edit the sample specs in `./test/suite1/` to match their app,
then run `/execute-test <url or scope>`. Also mention the Azure DevOps commands if they use
ADO: `/design-test <story-ids>` (create linked test cases from a story's ACs) and
`/estimate-story [ids]` / `/estimate-sprint` (estimate QA effort + create [Testing] tasks;
the first run proposes `config/estimation.json`) — all read the
`azure` block in `config/project.json` (legacy `AZURE_*` keys in `.env` still work).
