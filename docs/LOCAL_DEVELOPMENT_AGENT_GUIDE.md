# Agent handoff: implement and run HAI local development automation

## How to use this guide

Give an implementation-capable coding agent access to the HAI workspace and
this document. Paste the following prompt:

```
> Follow LOCAL_DEVELOPMENT_AGENT_GUIDE.md. Inspect the current workspace,
> implement the reusable local-development automation, and then use it to start
> and verify the stack. Do not stop at another plan or a set of manual commands.
> Preserve my existing containers, data, credentials, and unrelated changes.
> Ask me only for decisions or permissions you actually need, such as ownership
> conflicts, secure credential entry, or an authorized analytics login.
> Report exactly what passed and what is blocked. Do not claim provider or
> analytics success without testing the corresponding outcome.
```

This document is an implementation brief. The launcher commands below are
target interfaces, not proof that the scripts already exist.

## 1. Objective and boundaries

Deliver working, repeatable automation that:

1. Starts Redis, Postgres, OpenBao, and the LLM gateway in Docker.
2. Applies the complete local gateway database schema.
3. Provisions a Gemini API key into local OpenBao.
4. Starts the Angular UI using its existing `npm start` script.
5. Keeps basic Gemini chat local.
6. Keeps Conversational Analytics routed through the existing deployed Kong
   endpoint using the developer's normal authorized login.
7. Supports subsequent starts from a fresh PowerShell session.
8. Verifies both non-streaming and streaming chat when live testing is enabled.

Do not deploy the full analytics stack locally, modify shared infrastructure,
enable billing, obtain an API key on the user's behalf, or change application
behavior as part of this task. "Everything" means the components listed here,
not every service in `hai-api`.

## 2. Read before acting

Workspace used during the manual setup:

```text
C:\Users\Yeshwanth\Drive\hai
  hai-api\
  hai-ui\
  hai-infra\
  worktrees\
  LOCAL_DEVELOPMENT.md
  LOCAL_DEVELOPMENT_AUTOMATION_PLAN.md
```

Resolve the actual workspace at runtime rather than hardcoding this username.
Read:

- [Manual runbook](LOCAL_DEVELOPMENT.md).
- [Automation plan](LOCAL_DEVELOPMENT_AUTOMATION_PLAN.md).
- Applicable repository and worktree instructions.
- Gateway Dockerfile, package scripts, routes, database access, and bootstrap SQL.
- UI package scripts, Angular configuration, proxy, and runtime-config loading.

Inspect Git status and existing changes before editing. The workspace root
is not itself a Git repository. Follow repository rules about feature worktrees;
do not bypass them by editing a main clone.

If automation is already present, inspect and complete it instead of creating
a second implementation.

## 3. Establish ownership and inspect the machine

Before mutations:

- Check Docker Desktop availability, Compose, PowerShell, and supported Node/npm.
- Inspect relevant container names, Compose project labels, networks, volumes,
  and occupied ports without dumping secret environment variables.
- Identify any already running Angular server and whether it is agent-owned.
- Determine the approved version-controlled home for the automation.

Prefer one cohesive implementation in an approved repository/worktree. If no
home is established, ask once before creating implementation files; do not
initialize a new Git repository or scatter scripts between repositories.

Manual resource names that may already exist:

```text
hai-local-redis
hai-local-postgres
hai-local-bao
hai-local-llm-gateway
hai-local-net
```

Do not silently remove, stop, recreate, adopt, or migrate those resources.
If they conflict with the new stack, ask whether to preserve the running setup,
stop the specifically identified old services, or use explicit alternate ports.
Any data migration requires approval and a verified backup/restore procedure.

## 4. Implement the reusable entry point

Provide a PowerShell launcher with these operations, adjusting the path to the
approved implementation home:

```powershell
.\scripts\local-dev.ps1 setup
.\scripts\local-dev.ps1 start
.\scripts\local-dev.ps1 status
.\scripts\local-dev.ps1 verify
.\scripts\local-dev.ps1 verify -Live
.\scripts\local-dev.ps1 set-key
.\scripts\local-dev.ps1 stop
```

Required behavior:

- `setup`: prepare configuration, dependencies, and local credential state.
- `start`: bring up dependencies, bootstrap, provision secrets, start the
  gateway, verify readiness, then run Angular in the foreground.
- `status`: inspect without changing state or invoking a provider.
- `verify`: check infrastructure, schema, runtime settings, and proxy routing
  without model inference.
- `verify -Live`: explicitly send harmless model requests through the UI proxy.
- `set-key`: privately replace the Gemini key at the existing alias.
- `stop`: stop only verified resources owned by this automation; preserve data.

Use a dedicated Compose project, private network, and named Postgres volume.
Reuse the gateway's existing Dockerfile. Do not alter the unrelated root API
Compose stack to make it serve this purpose.

Resolve repository/build paths explicitly; allow sibling repositories and
feature worktrees without copying their application code.

### Startup order

```text
Preflight and ownership checks
  -> Load/create local credential state
  -> Redis + Postgres + OpenBao
  -> Wait for health
  -> Complete DB bootstrap
  -> Provision Gemini key
  -> Build/start gateway
  -> Gateway readiness and model discovery
  -> UI configuration and dependencies
  -> npm start on loopback
```

Use health conditions and bounded checks, not arbitrary sleep-only sequencing.
Do not report readiness if an earlier stage failed.

### PowerShell reliability

- Support Windows PowerShell 5.1 and PowerShell 7 unless otherwise agreed.
- Check native command exit codes; PowerShell error preferences alone are
  insufficient for Docker/npm failures.
- Use argument arrays or appropriate quoting for native tools.
- Quote the OpenBao `-dev-listen-address=0.0.0.0:8200` argument. An unquoted
  version was previously split by PowerShell and caused startup failure.
- Prevent simultaneous launchers from racing to regenerate credentials.
- Use existing dependency tooling; do not install globally or change system-wide
  Node defaults merely for this task.

## 5. Credentials and OpenBao

Never ask the user to paste a provider key into chat. Arrange private local
entry, for example a visible terminal running the launcher's secure prompt.
Do not attempt an interactive hidden-input prompt in a noninteractive tool
session and leave it hanging.

Generate the local Postgres password and OpenBao dev token once. Retain needed
credentials in Windows user-bound encrypted storage in an ignored directory
with appropriate access restrictions.

Ask before retaining an encrypted Gemini key. Otherwise prompt only when
needed. Decrypted keys must not appear in tracked files, generated UI assets,
process arguments, tool output, or normal logs.

Be explicit that Docker administrators can inspect container credentials.
Encrypted local state and loopback binding do not isolate this setup from
other local users with sufficient privileges.

For the gateway:

```text
VAULT_KEY_PATH_PREFIX=secret/data/tenants
Provider=google
Tenant=local-dev
Alias=key-0
```

Write the Gemini key to:

```text
POST /v1/secret/data/tenants/local-dev/providers/google/keys/key-0
```

Using:

```json
{
  "data": {
    "value": "<privately supplied Gemini API key>"
  }
}
```

OpenBao dev mode loses secrets after restart. Provision again before declaring
readiness. Do not unnecessarily create new secret versions at every startup.
Key replacement should update `key-0` without restarting OpenBao or the gateway.

If existing credential state is missing or cannot be decrypted, fail with
recovery guidance. Never regenerate a Postgres password for an existing volume
and assume that changes the database password.

## 6. Database and gateway settings

Use complete local bootstrap SQL based on the manual runbook and authoritative
deployment schema, not just whichever migration file happens to be first.

Required tables:

```text
llm_usage
llm_conversations
llm_tool_calls
user_context
```

Include user identity columns used by gateway writes and the agent-aware
`user_context` key. Apply bootstrap with SQL errors treated as fatal and verify
required columns, not just table names.

Bootstrap must work for both new and existing local volumes. Do not rely only
on Postgres first-start initialization scripts.

Use Docker service names for container connections, for example:

```text
REDIS_HOST=redis
REDIS_PORT=6379
DATABASE_URL=postgresql://<user>:<password>@postgres:5432/hai
VAULT_ADDR=http://openbao:8200
VAULT_TOKEN=<local token>
VAULT_KEY_PATH_PREFIX=secret/data/tenants
```

Choose consistent actual Compose service names. The Node gateway uses
`postgresql://`, not Python's `postgresql+asyncpg://`.

Publish only the necessary host ports on `127.0.0.1`; keep Redis and Postgres
private to the Docker network unless a separate debugging need is approved.

## 7. Preserve the working UI routing

Use a dedicated generated development proxy rather than overwriting the user's
tracked proxy. Pass it to Angular through its supported proxy-config option.

The more-specific deployed analytics route must precede the local gateway route:

```text
/api/llm-gateway/v1/analytics/agent
  -> https://echo.trialrun.net
  -> preserve full path
  -> TLS validation enabled
  -> no fixed local tenant/user context

Other /api/llm-gateway paths
  -> http://127.0.0.1:3000
  -> strip /api/llm-gateway
  -> x-tenant-id: local-dev
```

Keep `/api/llm-gateway` before the broader `/api/llm` route. Preserve unrelated
existing routes, including `/auth` and `/apis`.

Local runtime configuration must select:

```javascript
llmGateway: {
  provider: 'google',
  model: 'gemini-flash-lite-latest'
},
kong: {
  kongBaseUrl: ''
}
```

Preserve unrelated runtime configuration. Inspect how `/hai-ui/config.js` is
loaded and choose a supported development asset mechanism. Do not use fragile
regex edits on arbitrary JavaScript or silently replace a user's config.
If replacement is unavoidable, ask first and retain an exact recoverable copy.

Install UI dependencies using `npm ci` only on initial setup, a missing
dependency state, or dependency-lock changes. Honor the existing local tarball
dependencies and surface missing files.

Run the existing start script with a supported Node version, loopback binding,
and the dedicated proxy configuration. On this machine `fnm` previously
provided Node `22.23.5`, but detect current availability rather than assuming it.

## 8. Start and verify the implementation

After implementation, actually execute the launcher. If private credential
entry is needed, tell the user exactly which implemented command to run in
their own terminal, then resume verification after they complete it.

### Non-inference checks

Verify:

1. Redis answers `PING`.
2. Postgres accepts connections and the gateway schema is complete.
3. OpenBao is initialized and unsealed.
4. The tenant/provider key is provisioned without displaying it.
5. Gateway `/health` returns `ok`.
6. Gateway `/ready` returns `ready`.
7. Google model discovery includes the configured model.
8. Angular serves `/hai-ui/llm-inference` and the correct runtime config.
9. Gateway requests through port 4200 reach the local service.
10. Analytics routing does not inherit local tenant overrides.

### Live provider verification

Obtain explicit opt-in before real provider requests. They send prompts to
Google and consume quota; billing-enabled projects may incur charges.

Send a harmless prompt such as `Reply with hello.` through:

```text
http://localhost:4200/api/llm-gateway/v1/chat
```

Verify separately:

- Non-streaming: nonempty assistant text, not just HTTP 200.
- Streaming: assistant text, no error events, and a successful terminal reason.

A provider error may currently be returned as empty content or a failed SSE
terminal event with HTTP 200. Verification must detect those cases.
Use bounded timeouts and do not retry quota failures in a loop.

If the model alias stops working, inspect the actual provider error safely.
Confirm a replacement is both supported by the installed gateway catalog and
available to the user's project. Do not silently enable paid billing or update
unrelated packages.

### Analytics verification

Deployed analytics uses its own model settings, identity headers, tenant key,
data services, and MCP dependencies. It does not use the local Gemini key or
the UI model selection.

An unauthenticated 401 is only a reachability/authentication check. Ask the user
to log in normally for authenticated testing. Do not extract browser tokens,
invent `X-User-Context`, or add fabricated permissions to bypass Kong.

If authenticated analytics cannot be tested, explicitly mark that validation
as pending; do not claim the entire analytics system works.

### Repeatability checks

Using only automation-owned test resources:

- Run setup/start again without changing credentials or duplicating resources.
- Confirm operation from a fresh PowerShell session.
- Stop/restart services and verify Postgres data remains intact.
- Verify OpenBao restart causes safe key re-provisioning.
- Verify status does not invoke Gemini.
- Verify missing dependencies, occupied ports, and failed bootstrap stop startup
  with a useful diagnostic.
- Exercise the narrowest existing tests covering implementation changes.

Do not create a destructive reset operation for the initial version.

## 9. Process ownership and cleanup

Keep Angular foreground for developer use. If the agent needs a temporary
server for its checks, track its exact process identity and stop that helper
after verification unless the user asked to keep it running.

If leaving a service running, use the execution environment's supported
persistent process mechanism and verify it responds before handing off.
If persistent execution is unavailable, state that clearly and provide the
implemented foreground startup command; do not pretend a terminated task
process remains available.

`stop` must target only the dedicated Compose project and a positively verified
launcher-owned UI process, if applicable. Never kill processes by name or by
port alone, run `docker system prune`, or delete volumes automatically.

## 10. Known failures from manual setup

Use these as diagnostic evidence, not universal explanations:

- OpenBao failed because PowerShell split the unquoted listen address.
- UI configuration remained stale until a hard refresh.
- OpenAI returned no remaining credits; a ChatGPT subscription did not fund it.
- Google rejected `gemini-2.5-flash-lite` for a new user.
- `gemini-flash-lite-latest` subsequently passed real non-streaming and streaming
  tests through the UI proxy.
- Local Conversational Analytics returned HTTP 400 for missing
  `X-User-Context`; its server-side model and query/MCP dependencies were also
  separate from basic chat.
- The hybrid analytics proxy requires an Angular restart to take effect.

## 11. Completion criteria and handoff

Do not stop after creating files. Finish implementation and execute available
verification. If blocked by missing permission, credentials, or login, name
the precise blocker and the smallest user action needed.

Update [LOCAL_DEVELOPMENT.md](LOCAL_DEVELOPMENT.md) with the actual implemented
commands, paths, prerequisites, lifecycle behavior, and recovery instructions.
Retain manual diagnostics. Mark the automation plan accurately as implemented
or partially implemented rather than leaving misleading proposed commands.

Final response must include:

- Actual launcher location and exact first-time/daily startup commands.
- How private key entry and optional encrypted retention work.
- Which backend services and UI process are currently running.
- Test results: infrastructure, non-streaming, streaming, and analytics listed
  separately as passed, failed, or pending.
- Existing resources left untouched and any approved transition performed.
- Remaining limitations and exact stop command.

Do not commit, push, change shared infrastructure, or claim production readiness
unless separately requested.
