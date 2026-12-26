---
name: update-agentex
description: "Checks for a newer plugin version first (one confirmation before any pull; after a pull, stop and reload), then migrates the current project to the installed AgenTeX version's conventions — folder structure, config file schemas, the secrets-only .env split, catalog format, AGENTS.md and .gitignore entries. Refactor/merge, never re-scaffold: user values are carried, never reset. Requires a clean git tree; git is the rollback."
disable-model-invocation: true
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

> **Project instructions on Google Antigravity live in `AGENTS.md`.** Antigravity ignores a project's `CLAUDE.md`. When there is no `AGENTS.md`, the script writes a new one that includes the project's `CLAUDE.md` or `.claude/CLAUDE.md` (both, when both exist) with a line such as `@[CLAUDE.md](CLAUDE.md)`, and leaves the originals as they are. An `AGENTS.md` that already exists only gets the `executions/` line added at its end. After an include, tell the user that Google Antigravity now reads that file too, later edits included, so it has to stay in place, and that lines about Claude Code's own tools or settings may need rewording. Relay any `WARNING` on the script's line. Google Antigravity reads only the first 24,000 bytes, included files counted, and an `@path` in either file only points at a file. To include that file's text, the user can add `@[label](path)` to `AGENTS.md`, with the path relative to it. Google Antigravity doesn't include a `CLAUDE.md` that is a link to a file outside the project, and the script never writes to an `AGENTS.md` that is one.

> **When the script says `already up to date` and the project has no `AGENTS.md`**, it stopped before writing one: the project was set up at this version on another host. Tell the user that Google Antigravity doesn't see the project's instructions yet, and that running `/init-test` creates `AGENTS.md` and overwrites nothing.

Bring this project's AgenTeX setup up to the conventions of the installed plugin
version — after first checking whether the plugin itself is stale. Both halves are
fully deterministic — bundled scripts do every check and every file change; you run
them, branch on their one-line JSON, relay their reports, and explain what they
flagged.

0. **Plugin self-update check — before any migration.** Run:

   ```
   node "<agentex-root>/scripts/self_update.js" check
   ```

   It derives the plugin and marketplace identity from its own install path,
   refreshes the marketplace's local cache, and prints ONE JSON line. Branch on its
   `status` (never derive names or compose `claude plugin` CLI calls yourself):

   - **`up-to-date`** → say so in one line (include the `installed` version; if the
     JSON carries `note: "installed-ahead"`, say the installed version is ahead of
     the marketplace — never offer a downgrade) and proceed to step 1. No
     confirmation detour.
   - **`update-available`** → ask exactly **one** confirmation before any pull.
     That one message must show: the installed and latest version numbers from the
     JSON, the `<plugin>@<marketplace>` identity, and what a yes does — install the
     new version side-by-side while this session keeps the old one loaded until a
     reload/restart. One yes/no question; no second "are you sure", no extra
     sub-questions. Never pull without the user's yes, and never merely mention the
     newer version without offering the pull.
     - **Yes** → run:

       ```
       node "<agentex-root>/scripts/self_update.js" pull
       ```

       - On `pulled` → **STOP the command here.** Report the pulled `from` → `to`
         versions, instruct the user to run `/reload-plugins --force` (or restart
         the session) and then re-run `/update-agentex`, and state explicitly that
         the project migration did NOT run in this invocation. Do not invoke the
         migration engine — nothing comes after this message.
       - On `pull-failed` → report it loudly: relay the failing command and its
         captured error `detail` from the JSON, and that the plugin remains at the
         `installed` version. Then proceed to step 1 with a loud note that the
         migration is running on the OLD plugin version — no additional gate; the
         update part is over.
     - **No** → proceed to step 1 on the installed version, exactly as before (the
       stamp-newer abort in step 2 still applies if relevant).
   - **`check-unavailable` (exit 2) — or any unexpected error (exit 1)** → report
     it loudly, never silently: name the reason from the JSON
     (`not-marketplace-install` — e.g. a local dev clone, `cache-refresh-failed` —
     covers offline, `cache-missing`, `marketplace-entry-missing`), state
     explicitly that the freshness check did NOT run, and that the migration
     proceeds on installed version `installed`. Then proceed to step 1 — a failed
     check never blocks the migration.

1. **Run the migration engine** from the project root:

   ```
   node "<agentex-root>/scripts/migrate.js"
   ```

   It detects the project's setup state from its files (legacy projects carry no
   version stamp), applies every needed migration, and prints one
   `[migrated]`/`[ok]`/`[flag]`/`[manual]` line per action plus a summary. The
   version stamp (`.agentex/version.json`) is written only when no `[manual]` items
   remain — otherwise it is withheld so a later run re-enters the pipeline. Relay that report to the user faithfully —
   **never print secret values** (the script only ever prints key names; the same
   rule binds your relay).

2. **If it aborted (exit 2), explain the reason and stop.** Do NOT attempt the
   migration by hand — every abort has a user-side fix:
   - *dirty working tree* → ask the user to commit (or remove the colliding
     untracked files) first; git is the rollback mechanism, so a clean starting
     point is non-negotiable;
   - *not a git repository* → `git init` + an initial commit, then re-run;
   - *stamp newer than the installed plugin* → the project was set up by a newer
     AgenTeX; the user should update the plugin instead;
   - `already up to date` / `no migrations needed` are successes, not aborts —
     just tell the user.

3. **Explain every `[manual]` and `[flag]` line.**
   - `[manual]` (e.g. both `integrations/` and `integration/` exist): describe the
     exact hand-move the message asks for.
   - `[manual]` phantom sample environment (`phantom-sample-env`): the named
     `environments/<name>.json` is a pristine leftover of the old scaffold —
     structurally identical to the shipped sample, zero user values, and not the
     project's default environment. Relay that finding and **ask the user
     explicitly** whether to remove it. Only after the user confirms, re-run the
     engine with the consent flag — the engine deletes it, never you:

     ```
     node "<agentex-root>/scripts/migrate.js" --remove-phantom-sample
     ```

     Never delete the file by hand, and never pass the flag without the user's
     explicit confirmation. If the user wants to keep the file, tell them the
     alternative the message names: rename it or change any value in it
     (claiming it), then re-run this command to finish and stamp.
   - `[flag]` on a catalog `connection` block: the DB connection now lives in the
     environment file's `db` block, which takes precedence; the legacy block still
     works and can be deleted whenever convenient.
   - `[flag] spec drift`: the user's spec files were left byte-identical on
     purpose. Offer to help modernize the flagged specs **only if the user
     explicitly asks** — never edit them as part of this command's run.
   - `[hook] offer`: the optional pre-commit secret-scan hook is not installed (or an
     older AgenTeX hook is). Explain that it scans each commit's staged content,
     refuses a commit only for a real leak, never overwrites an existing hook, and
     is turned off by deleting the file, and **ask the user explicitly** whether to
     install it. Only after the user confirms, re-run the engine with the consent
     flag — the engine installs it, never you:

     ```
     node "<agentex-root>/scripts/migrate.js" --install-pre-commit-hook
     ```

     Never install the hook by hand, and never pass the flag without the user's
     explicit confirmation; a no, or no answer, means nothing is written. The offer
     never affects the migration or the stamp. If this run aborted on the
     clean-tree guard, the consented re-run installs the hook and then aborts on the
     same guard again — expected; relay both lines. The other `[hook]` lines are
     one-line relays: `installed` / `already installed` / `refreshed`, `existing
     hook left untouched` (point to the docs section "Calling the scan from an
     existing hook"), `shared hooks folder, not installed`.

4. **Suggest the follow-up:** verify with a normal `/execute-test` run, then commit
   the whole migration as one commit (the report lists every file touched; `.env`
   is gitignored but was rewritten loss-proof — every removed key's value now lives
   in a committed JSON file).

5. If a run was interrupted, recovery is: **commit the partial state** (or roll it
   back with `git restore`), then re-run this command — the engine detects state
   from files, not from a journal, so the re-run completes the remaining
   migrations. The clean-tree guard stays absolute: it rejects the interrupted
   run's own uncommitted changes too, by design.
