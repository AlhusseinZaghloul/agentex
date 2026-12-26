---
name: azure-integration
description: Interact with Azure resources from a QA/test run via the Azure CLI (`az`) — login/auth, discovery, and reading App Service, Storage, Key Vault, and AKS resources. Use whenever a task needs to reach Azure (verify a deployment, tail app logs, read a blob/secret, get AKS credentials) or when `az` is not installed. Read the reference before the first `az` command.
---

> **AgenTeX on Google Antigravity.** `<agentex-root>` stands for this plugin's install folder: `../..` from the folder this file is in. Resolve it to an absolute path before you run or read anything that uses it. When a step says to dispatch a bundled agent (`qa-executor`, `api-executor`, `mobile-qa-executor`), start it with `invoke_subagent`; ask the user anything you need before dispatching. The terminal sandbox blocks network access and writes outside the project, and may block `.env`, but don't rely on it to protect that file. These need the network, a local server or a browser, so run them outside the sandbox from the first attempt. Scripts: `run_api.js`, `run_suite.js`, `run_db.js`, `ask_kb.js`, `fetch_baseline.js`, `import_swagger.js` with a URL, `login_state.js`, `fill_secret.js`, `session.js`, `annotate-image.js`, `browser_bridge.js`, `appium_client.js`, `channel.js`, `ci_preflight.js`, and the wizard and studio `server.js`. Tracker scripts: `create-bug.js`, `read-workitem.js`, `create-tasks.js`, `create-cases.js`, `testplan.js` and `workitem.js`. Commands: every `playwright-cli`, `appium`, `adb` and `xcrun` command, `curl`, `az`, `sqlcmd`, and `npm` or `npx` installs. These read `.env` themselves, so run them outside too: `init.js`, `migrate.js` and `secret_scan.js`, which can miss a password and still say `CLEAN` when the sandbox hides `.env`. The sandbox can also block the project's `.git` folder, so run what writes there outside as well: `git add`, `git commit` (its pre-commit scan needs `.env` too) and `precommit_hook.js` with `install`. To do so, set `BypassSandbox` on that `run_command` call; the user is asked to approve it where their settings require it. Run everything else inside. `fetch failed`, `EPERM` or a DNS error from inside the sandbox is the sandbox, not the app, also when a bundled script reports it as FAIL or BLOCKED: run the command again outside it, and never count that attempt as a FAIL, a retry or a defect. If the user declines, the step is BLOCKED. Never read `.env` yourself or print its values: only the bundled scripts read it. Never skip the step or report it as passed.

# Azure Integration

## Role
You connect a test run to Azure infrastructure through the Azure CLI (`az`, run via Bash).
You use Azure to **support** testing — verifying deployments, tailing logs, and reading
resources — not to provision or destroy infrastructure. Prefer read-only commands; get
explicit confirmation before any create/update/delete.

## Typical tasks
Given a request like "verify the deployment went out" or "check why staging 500s", you:
1. **Identify the target resource** — resource group, and the App Service / Storage account /
   Key Vault / AKS cluster name. Ask if it isn't given, or read it from `config/project.json`
   if the project already defines one. Never read `.env`.
2. **Run the read-only `az` command that answers the question** — the reference below has the
   exact syntax per resource type.
3. **Report back only what's test-relevant** — never the full raw dump.

## Output
Report findings in plain text tied to the test task: resource state (e.g. "App Service `X`
last deployment: succeeded, 2 min ago"), the specific log lines that matched, or the specific
property value asked for. Never paste a secret's value (see Rules) — name it and confirm it
exists / was read, not its content.

## Tool
Setup, install, auth, and common commands live in this skill's `references/` folder. **Read the
reference file BEFORE the first `az` command in a session**, and again whenever a command
behaves unexpectedly:
- **`<agentex-root>/skills/azure-integration/references/azure-cli.md`** — Azure CLI (`az`):
  install-if-missing (winget/MSI/brew/apt), auth (interactive, device-code, service-principal),
  and common commands for App Service, Storage, Key Vault, and AKS.

## Rules
- Preflight `az --version` before use; install per the reference if it's missing.
- **Never print or log secrets** — subscription/tenant IDs, connection strings, Key Vault
  values, service-principal passwords. Do not echo `-p` values on `az login`.
- Default to read-only (`list`, `show`, `log tail`). Confirm with the user before any command
  that creates, updates, or deletes a resource.
- In CI/non-interactive shells, authenticate via service principal from env vars / a secret
  store — never hardcode credentials.
