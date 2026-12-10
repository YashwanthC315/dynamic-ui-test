# HAI local development: UI, Docker, and OpenAI

This guide starts Angular locally and runs the LLM gateway, Redis, Postgres,
and OpenBao in Docker. It covers the **HAI-LLM / LLM Inference chat screen**,
not every backend service in `hai-api`.

Commands use Windows PowerShell. Paths assume this workspace is at
`C:\Users\Yeshwanth\Drive\hai`; adjust them for another machine.

## Architecture

```text
Browser: http://localhost:4200/hai-ui/llm-inference
  -> Angular development proxy: /api/llm-gateway
  -> Docker LLM gateway: 127.0.0.1:3000
      -> OpenBao: tenant-scoped OpenAI API key
      -> OpenAI API: gpt-4o-mini
      -> Redis: session cache
      -> Postgres: conversation and usage storage
```

The gateway is itself an API service in `hai-api`. A separate legacy
`llm-inference` container is **not required** for this chat screen.

## Prerequisites and safety

- Docker Desktop must be running with Linux containers.
- Use a supported Node version. This machine has Node `22.23.5` installed
  through `fnm`; the commands below explicitly use it.
- Have an OpenAI API key and API credits for its organization/project.
  A ChatGPT subscription does not include API credits.
- Docker builds and npm installation need internet access.
- Use test credentials and non-sensitive prompts. OpenAI receives chat content.
- This setup bypasses Kong authentication and fixes the tenant to `local-dev`.
  It is for isolated development, not shared or production deployments.
- Ports are published only on loopback, but users with Docker access can inspect
  container credentials. Loopback is not isolation from other local users.
- Do not commit provider keys, generated passwords, OpenBao tokens, or the
  local fixed-tenant proxy change.

Check tooling:

```powershell
docker info
docker compose version
fnm exec --using 22.23.5 node --version
```

If you do not use `fnm`, activate a supported Node version using your own version
manager and use `npm` directly in the UI commands.

## 1. Check for existing containers

```powershell
docker ps -a --format '{{.Names}} | {{.Status}} | {{.Ports}}'
docker network ls
```

The following are **first-time setup commands**. If the names below already
exist, inspect them and use the restart section rather than recreating them.
Do not delete someone else's containers or data.

Keep the same **setup PowerShell terminal** open through steps 2-5: generated
credentials live in that terminal's environment.

## 2. Start Redis, Postgres, and OpenBao

Generate local credentials. These are not provider API keys:

```powershell
$env:LOCAL_PG_PASSWORD = [guid]::NewGuid().ToString('N')
$env:LOCAL_BAO_TOKEN = [guid]::NewGuid().ToString('N')

docker network create hai-local-net
```

Start each container and check that each command succeeds:

```powershell
docker run -d --name hai-local-redis `
  --network hai-local-net `
  redis:7

docker run -d --name hai-local-postgres `
  --network hai-local-net `
  -e 'POSTGRES_USER=hai' `
  -e 'POSTGRES_DB=hai' `
  -e "POSTGRES_PASSWORD=$env:LOCAL_PG_PASSWORD" `
  postgres:16

docker run -d --name hai-local-bao `
  --network hai-local-net `
  -p '127.0.0.1:18200:8200' `
  -e "BAO_DEV_ROOT_TOKEN_ID=$env:LOCAL_BAO_TOKEN" `
  openbao/openbao:2.7 `
  server -dev '-dev-listen-address=0.0.0.0:8200'
```

**Keep the quotes around the OpenBao listen argument.** PowerShell can otherwise
split it into invalid arguments.

Wait a few seconds, then verify:

```powershell
docker exec hai-local-redis redis-cli ping
docker exec hai-local-postgres pg_isready -U hai -d hai
Invoke-RestMethod http://127.0.0.1:18200/v1/sys/health
```

Expected:

- Redis: `PONG`.
- Postgres: `accepting connections`.
- OpenBao: `initialized: True`, `sealed: False`.

No Kubernetes port-forwards are needed for this fully local setup. Redis and
Postgres are reachable only through the Docker network, not host ports.

**OpenBao dev mode loses all secrets whenever it restarts.** Postgres data is
kept in Docker-managed storage by the image, but this guide does not establish
a named-volume backup or a data recovery procedure.

## 3. Create the gateway database tables

In the setup terminal, run:

```powershell
$sql = @'
CREATE TABLE IF NOT EXISTS llm_usage (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id TEXT NOT NULL, session_id TEXT, request_id TEXT NOT NULL,
  provider TEXT NOT NULL, model TEXT NOT NULL, endpoint TEXT NOT NULL,
  turn INTEGER NOT NULL DEFAULT 1, input_tokens INTEGER NOT NULL,
  output_tokens INTEGER NOT NULL, cost_input NUMERIC(12,8),
  cost_output NUMERIC(12,8), cost_total NUMERIC(12,8),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  user_id TEXT, user_email TEXT
);
CREATE TABLE IF NOT EXISTS llm_conversations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id TEXT NOT NULL, session_id TEXT NOT NULL,
  sequence INTEGER NOT NULL, role TEXT NOT NULL, content JSONB NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  user_id TEXT, user_email TEXT,
  UNIQUE (tenant_id, session_id, sequence)
);
CREATE TABLE IF NOT EXISTS llm_tool_calls (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id TEXT NOT NULL, session_id TEXT, request_id TEXT NOT NULL,
  turn INTEGER NOT NULL, tool_name TEXT NOT NULL, args JSONB, result TEXT,
  is_error BOOLEAN NOT NULL DEFAULT false, duration_ms INTEGER,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  user_id TEXT, user_email TEXT
);
CREATE TABLE IF NOT EXISTS user_context (
  tenant_id TEXT NOT NULL, user_id TEXT NOT NULL,
  agent TEXT NOT NULL DEFAULT '*', markdown TEXT, data JSONB,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (tenant_id, user_id, agent)
);
'@

$sql | docker exec -i hai-local-postgres psql -U hai -d hai -v ON_ERROR_STOP=1
```

Expect four `CREATE TABLE` messages. Stop if SQL fails.

This is a minimal local schema, not a migration procedure for an existing
shared database. The deployment's complete bootstrap SQL and indexes are in
[the gateway migration job](hai-infra/apps/llm-gateway/bootstrap/helm/templates/migration-job.yaml).
The gateway's `/ready` endpoint checks connectivity, not table existence.

## 4. Store your OpenAI API key in OpenBao

Use the same setup terminal. The prompt hides the key:

```powershell
if (-not $env:LOCAL_BAO_TOKEN) {
  throw 'LOCAL_BAO_TOKEN is missing. Use the original setup terminal.'
}

$tenant = 'local-dev'
$secureKey = Read-Host 'Enter your OpenAI API key' -AsSecureString
$ptr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($secureKey)

try {
  $apiKey = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($ptr)
  $body = @{ data = @{ value = $apiKey } } | ConvertTo-Json -Compress

  Invoke-RestMethod -Method Post `
    -Uri "http://127.0.0.1:18200/v1/secret/data/tenants/$tenant/providers/openai/keys/key-0" `
    -Headers @{ 'X-Vault-Token' = $env:LOCAL_BAO_TOKEN } `
    -ContentType 'application/json' `
    -Body $body `
    -ErrorAction Stop | Out-Null

  Write-Host 'OpenAI key stored successfully.'
} finally {
  [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr)
  Remove-Variable apiKey, body, secureKey -ErrorAction SilentlyContinue
}
```

The tenant is `local-dev`, the provider is `openai`, and the secret field is
`value`. All three must match the gateway's expected layout.

## 5. Build and start the LLM gateway

In the setup terminal:

```powershell
if (-not $env:LOCAL_PG_PASSWORD -or -not $env:LOCAL_BAO_TOKEN) {
  throw 'Local credentials are missing. Use the original setup terminal.'
}

Set-Location 'C:\Users\Yeshwanth\Drive\hai\hai-api\llm-gateway'
docker build -t hai-local-llm-gateway .
```

Only after the build succeeds:

```powershell
$env:DATABASE_URL = "postgresql://hai:$($env:LOCAL_PG_PASSWORD)@hai-local-postgres:5432/hai"
$env:VAULT_TOKEN = $env:LOCAL_BAO_TOKEN

docker run -d --name hai-local-llm-gateway `
  --network hai-local-net `
  -p '127.0.0.1:3000:3000' `
  -e 'REDIS_HOST=hai-local-redis' `
  -e 'REDIS_PORT=6379' `
  -e DATABASE_URL `
  -e 'VAULT_ADDR=http://hai-local-bao:8200' `
  -e VAULT_TOKEN `
  -e 'VAULT_KEY_PATH_PREFIX=secret/data/tenants' `
  hai-local-llm-gateway
```

Container connections use Docker DNS names, not `localhost`.
`VAULT_TOKEN` bypasses Kubernetes service-account login for this local setup.
The Node gateway uses a normal `postgresql://` URL, not Python's
`postgresql+asyncpg://` dialect.

Verify:

```powershell
docker logs --tail 50 hai-local-llm-gateway
Invoke-RestMethod http://127.0.0.1:3000/health
Invoke-RestMethod http://127.0.0.1:3000/ready

$result = Invoke-RestMethod http://127.0.0.1:3000/v1/models `
  -Headers @{ 'X-Tenant-Id' = 'local-dev' }

$result.providers |
  Where-Object provider -eq 'openai' |
  Select-Object -ExpandProperty models
```

Expected: `ok`, `ready`, and a list of OpenAI models including `gpt-4o-mini`.
Model discovery confirms an OpenBao key alias exists; it does not prove that
the key is valid, funded, or authorized for every listed model.

### Test an actual completion

This makes a potentially billable OpenAI API request:

```powershell
$chatBody = @{
  provider = 'openai'
  model = 'gpt-4o-mini'
  messages = @(
    @{ role = 'user'; content = 'Reply with a short hello.' }
  )
  stream = $false
} | ConvertTo-Json -Depth 6

$response = Invoke-RestMethod -Method Post `
  -Uri 'http://127.0.0.1:3000/v1/chat' `
  -Headers @{ 'X-Tenant-Id' = 'local-dev' } `
  -ContentType 'application/json' `
  -Body $chatBody

$response.message.content
```

Confirm it contains assistant text. HTTP 200 alone is insufficient: the current
gateway can return an empty content array when the provider SDK reports an error.

## 6. Configure the UI

### Local gateway proxy

In [the UI proxy configuration](hai-ui/proxy.conf.json), replace only the
`/api/llm-gateway` entry with:

```json
"/api/llm-gateway": {
  "target": "http://127.0.0.1:3000",
  "pathRewrite": { "^/api/llm-gateway": "" },
  "changeOrigin": true,
  "headers": {
    "x-tenant-id": "local-dev"
  }
},
```

Keep it before `/api/llm`, preserve the other entries, and maintain valid JSON.
The comma above assumes another entry follows.

The fixed tenant header is an isolated local shortcut, not authentication.
Do not commit it or use it against shared environments.

### Runtime provider and model

Open a second PowerShell terminal:

```powershell
Set-Location 'C:\Users\Yeshwanth\Drive\hai\hai-ui'

if (-not (Test-Path '.\public\config.js')) {
  Copy-Item '.\public\config.dev.js' '.\public\config.js'
}

notepad '.\public\config.js'
```

Add or update the following properties inside the existing
`window.HAI_CONFIG = { ... }` object. Preserve other settings and separate
properties with commas:

```javascript
llmGateway: {
  provider: 'openai',
  model: 'gpt-4o-mini'
},
kong: {
  kongBaseUrl: ''
}
```

Do not add a second `kong` property. Do not put an API key in runtime config.
The gateway reads the key from OpenBao.

## 7. Start the UI with npm

In the second terminal:

```powershell
Set-Location 'C:\Users\Yeshwanth\Drive\hai\hai-ui'
fnm exec --using 22.23.5 npm ci
```

After installation succeeds:

```powershell
fnm exec --using 22.23.5 npm start -- --host 127.0.0.1
```

Leave this terminal running. If the UI is already running, use `Ctrl+C` in
its own terminal and restart it after editing the proxy.

## 8. Verify the browser-to-gateway connection

In another terminal:

```powershell
Invoke-RestMethod http://127.0.0.1:4200/api/llm-gateway/health
Invoke-RestMethod http://127.0.0.1:4200/api/llm-gateway/v1/models
```

The proxy adds the tenant header, so these requests do not need one explicitly.

Open <http://localhost:4200/hai-ui/llm-inference>:

1. Hard-refresh with `Ctrl+Shift+R` to load the runtime configuration.
2. Click **Check Access**.
3. Click **Refresh Info** and confirm `openai` appears.
4. Click **Clear History**.
5. Uncheck **Stream Response**, send `hi`, and confirm assistant text.
6. Enable **Stream Response** and confirm a streamed response.

In browser DevTools, the following Console expression should return the
OpenAI configuration:

```javascript
window.HAI_CONFIG?.llmGateway
```

Expected:

```javascript
{ provider: 'openai', model: 'gpt-4o-mini' }
```

Under Network, `/api/llm-gateway/v1/chat` should send `provider: "openai"`
and `model: "gpt-4o-mini"`.

## Troubleshooting

### OpenBao: unable to connect to port 18200

```powershell
docker ps -a --filter name=hai-local-bao
```

If startup failed with `address 0: missing port in address`, inspect the saved
arguments:

```powershell
docker inspect hai-local-bao --format '{{json .Config.Cmd}}'
```

PowerShell split the unquoted address. Only for the failed dev container from
this guide, and with `LOCAL_BAO_TOKEN` still set:

```powershell
if (-not $env:LOCAL_BAO_TOKEN) {
  throw 'LOCAL_BAO_TOKEN is missing. Use the original setup terminal.'
}

docker rm hai-local-bao

docker run -d --name hai-local-bao `
  --network hai-local-net `
  -p '127.0.0.1:18200:8200' `
  -e "BAO_DEV_ROOT_TOKEN_ID=$env:LOCAL_BAO_TOKEN" `
  openbao/openbao:2.7 `
  server -dev '-dev-listen-address=0.0.0.0:8200'
```

Repeat the OpenBao health check and step 4. Dev-server logs can print root
tokens and unseal keys; do not share raw OpenBao logs.

### `PROVIDER_KEY_MISSING` mentions Google

The chat request selected Google while your stored key is under OpenAI.
Check the runtime config in step 6, hard-refresh the browser, and clear chat
history. Do not add a Google key merely to work around incorrect selection.

### `PROVIDER_KEY_MISSING` mentions OpenAI

Check that step 4 succeeded and used tenant `local-dev` and provider `openai`.
If OpenBao restarted, its dev-mode secrets were erased; repeat step 4.

### `Gateway response did not contain assistant text`

### `Gateway stream ended: error`

These can hide an underlying provider failure. During this setup, a direct SDK
diagnostic returned:

> You have no credits remaining. Add credits to continue using the API.

For that confirmed cause:

1. Add API credits at
   <https://platform.openai.com/settings/organization/billing/>.
2. Confirm the key belongs to the funded organization/project.
3. Allow time for billing changes to take effect.
4. Clear UI history and retry without streaming first.

No container restart or key replacement is needed if the same key remains valid.
These generic UI messages are not proof that every future failure is billing:
other provider failures can produce the same symptoms.

### `/ready` fails

```powershell
docker exec hai-local-redis redis-cli ping
docker exec hai-local-postgres pg_isready -U hai -d hai
docker logs --tail 100 hai-local-llm-gateway
```

Check the failing dependency and gateway settings. Do not regenerate the
Postgres password for an existing database; changing an environment variable
does not change that database's password.

## Stop and restart

Stop Angular with `Ctrl+C` in its terminal.

Stop only this guide's containers:

```powershell
docker stop hai-local-llm-gateway hai-local-bao hai-local-redis hai-local-postgres
```

To restart existing containers without recreating them:

```powershell
docker start hai-local-redis hai-local-postgres hai-local-bao
```

Wait for dependency health checks to succeed, then **repeat step 4** because
OpenBao dev-mode secrets were erased. Use the original OpenBao token; do not
generate a replacement token for an existing gateway configuration.

```powershell
docker start hai-local-llm-gateway
```

Start Angular again using step 7; you do not need to rerun `npm ci` unless
dependencies changed or are missing.

Existing containers retain their configured credentials even after the setup
terminal closes, but PowerShell environment variables do not. Keep credentials
in an approved secure local store if you need them later. If they are unavailable,
do not blindly regenerate values or delete containers with data.

## Scope and limitations

The existing [root Compose stack](hai-api/docker-compose.yml) does not start
the LLM gateway and its dependencies. This guide deliberately starts named
containers instead.

Other UI endpoints remain separate:

| UI path | Configured backend | Included here? |
|---|---|---|
| `/api/llm-gateway` | Local gateway, port 3000 | Yes |
| `/api/bank-statement`, `/api/coa` | Local port 5000 | No |
| `/api/llm`, `/api/credits` | Local port 8000 | No |
| `/auth`, `/apis` | `https://echo.trialrun.net` | Remote |
| `/api/vault` | Needs key-management routing and service setup | No |

The UI Vault page is not connected to this local OpenBao by these steps.
Keys are written directly in step 4. Other screens, including conversational
analytics and the agent harness, can require additional services and identity
headers beyond this chat setup.
