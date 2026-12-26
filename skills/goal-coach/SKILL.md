---
name: goal-coach
description: >
  Runs one goal as an agentic loop: a brief (goal, done-when, checkpoint, evidence) saved as a task
  file in tasks/, then step, verify with evidence, record, continue or stop, until done-when is met.
  Tracks progress in every reply, survives compaction and new sessions through the task files, and
  warns the user when a request repeats a known agentic mistake (no done criteria, several goals,
  fan-out without a checkpoint, a verdict without fresh evidence, a new goal in an old session, the
  same goal in another session). Use on /goal-coach, or when the user says "set the goal", "help me
  phrase the request", "warn me", "continue the goal", "I'm lost", "we're not reaching the goal",
  "حدد الهدف", "ساعدني أصيغ الطلب", "نبهني", "كمل الهدف".
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

# Goal coach

**Why:** a user loses the goal when replies are long, slow and detailed, and an agent drifts when no
one wrote down what "done" means. This skill fixes the request before work starts, then drives it as
a loop whose state lives in `tasks/` (one file per task), not in the conversation, so it survives
compaction and a new session.

**Language:** write the brief, the task file's values and every reply in the user's language. The
keys of the task file (`Goal`, `Done when`, `Status`, …) stay in English, because the reminder hook
reads them.

## The loop

```
brief → [ step → verify → record → decide ] → … → done
                                     ├─ continue (verified, before the checkpoint)
                                     └─ stop and ask (checkpoint / failed / needs a decision)
```

## 1. Brief → task file

Rewrite the request into 3 lines and ask one yes/no:

```
Goal: <one goal, one sentence>
Done when: <the concrete thing the user gets: a list, a file, a run result>
Checkpoint: <the first unit of work to show> · Evidence: <what proof counts, e.g. a run on the test environment today>
```

**Ask, never assume, for the brief.** If `Done when` or `Evidence` cannot be read from the user's
words, ask for it and do not start. Show your best guess as an option, so the user can answer in one
word. Minor details (a file name, the order of steps) may be assumed; say the assumption in one line.

**Several goals in the request:** do not pick one yourself. List them numbered and ask which comes
first (a one-word answer). Start nothing until the user picks. Every goal gets its own `backlog`
task file.

Each task is one file `tasks/NN-<slug>.md` (NN = the next number, counted across `tasks/` and
`tasks/archive/`). Write it with `Status: backlog` as soon as a goal is named (the other goals of a
multi-goal message too, so nothing is lost). Switch it to `active` only on the user's "yes" to the
brief. Only one task may be `active`: activating another sets the current one to `paused`.

```markdown
# Goal
- Goal: …
- Done when: …
- Checkpoint: …
- Evidence: …
- Status: backlog     (backlog | active | paused | done)
- Started: YYYY-MM-DD HH:MM

## Progress
| # | Step | Evidence | Result |
|---|---|---|---|

## Next
<the one next step>
```

If a file in `tasks/` has `Status: active` at the start of a session, resume from its `Next` instead
of asking the user to explain again.

## 2. Each iteration

1. **Step:** do exactly the step in `Next`. One unit: one file, one capability, one test, one query.
2. **Verify:** check the result against `Done when` with the agreed `Evidence`. Name the proof (a
   file path, a run id, a screenshot, a query result). No proof means the result is a *candidate*:
   not done, not a bug.
3. **Record:** append one row to Progress (`✅ verified` / `⚠️ candidate` / `❌ failed`) and rewrite
   `Next`.
4. **Decide:**
   - Continue on your own only when the step verified, the checkpoint is not reached, and nothing
     needs the user. Hard cap: 3 steps or about 15 minutes without the user, whichever comes first,
     then stop.
   - Stop and ask when the checkpoint is reached, a verification failed, the next step writes to a
     shared system (a tracker, a test environment, a git push), or a decision is the user's.

## 3. Every reply while a goal is active

- First line: `Goal: … — reached: <verified rows> / <what done-when needs>`. Count only ✅ rows.
- At most 8 lines, and one question at the end that can be answered in one word.
- Fan-out (several subagents or parts) counts as one step per part. Never launch every part before
  the checkpoint.

## 4. Warn the user (one line at the start, then continue)

Check the user's message. If one pattern applies, open with one line `⚠️ <pattern>: <fix>`. At most
one warning per reply, no lecture.

**Blocking** patterns (🛑) mean: ask and wait. Do no work on that request until the user answers.
This holds at any point, not only at the start of a goal. For the other patterns, warn and continue.

| Pattern in the user's message | Warning line (adapt the wording) |
|---|---|
| 🛑 A goal or a step with no "done means", or no evidence named | ⚠️ No "done when": do you mean <my guess>? (yes / something else) |
| 🛑 Several goals in one message | ⚠️ <n> goals: 1) … 2) …. Which one first? |
| "Continue on all / everything / each part with a subagent" with no checkpoint | ⚠️ Big job with no checkpoint: I'll do one part and show you. |
| A verdict or a bug asked for with no fresh evidence named | ⚠️ This result needs a run today: it stays a candidate until we try it. |
| 🛑 A new, unrelated goal while a task in `tasks/` is active, or in a long session | ⚠️ A goal is running: <goal>. Pause it and start the new one, or open a new session? |
| The same goal driven from another live session | ⚠️ This goal is running in another session: keep it in one. |

## 5. Close

When every part of `Done when` has a ✅ row, say so in one line and ask to close. On yes, set
`Status: done`, add the end time, and move the file (with any diagrams it links) to `tasks/archive/`
as history; update any `tasks/NN-` path that points to it. Offer the next `backlog` task; do not
start it silently.

## Optional: a reminder on every message

The rules above only work if they are read on every turn. `scripts/goal-coach-reminder.sh` prints
a short reminder and the active task's brief and `Next`. Wire it in the project's
`.claude/settings.json` (or `settings.local.json`) as a `UserPromptSubmit` hook, only when the user
asks for it:

```json
{ "hooks": { "UserPromptSubmit": [ { "hooks": [ { "type": "command",
  "command": "bash \"<agentex-root>/skills/goal-coach/scripts/goal-coach-reminder.sh\"" } ] } ] } }
```

If `CLAUDE_PLUGIN_ROOT` is not set in project settings on your host, copy the script into the
project's `.claude/hooks/` and point the command there. The plugin does not register the hook
itself: it would fire in every project.

## Hard rules

- One active task at a time.
- No verdict, bug or "done" without the named evidence.
- Never write to a shared system (tracker, test environment, git push) without the user's yes for
  that write.
