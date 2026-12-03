# Plan: Route All LLM Calls Through llm-gateway

## Goal

Make `llm-gateway` the only service that communicates with external LLM
providers. Browser applications, backend services, scheduled jobs, and agents
will send requests to the gateway. Application services will not hold provider
API keys, instantiate provider SDKs, or fall back to calling a provider
directly.

The gateway should own provider credential resolution, provider/model routing,
usage attribution, and provider-level error handling. This document describes
the migration; it does not make the implementation changes.

## Current State and Findings

| Area | Current state | Work needed |
|---|---|---|
| Gateway | The gateway has chat, agent, analytics-agent, scheduler-agent, model-list, and usage functionality. See [`src/routes/chat.ts`](../../llm-gateway/src/routes/chat.ts) and the [gateway API specs](./specs.md). | Make it the only provider egress point and resolve the API contract and authentication gaps before cutover. |
| Campaign | [`campaign/app/campaigns/ai.py`](../../campaign/app/campaigns/ai.py) calls the gateway, but uses `/v1/chat/completions`, sends a `system` message and `response_format`, omits required `provider` and `model`, and expects an OpenAI-shaped response. These do not match the current gateway chat contract. | Update the caller or add an explicit compatibility route in the gateway. |
| Bank statement | COA mapping calls `/v1/chat` in [`llm_mapping_service.py`](../../bank_statement_service/backend/src/utils/llm_mapping_service.py), but its fallback URL points to `llm-inference`. [`llm_provider.py`](../../bank_statement_service/backend/src/llm/llm_provider.py) still contains inference, Groq, and OpenAI call paths. | Point mapping at the gateway by default. Confirm whether the legacy provider class is used; migrate it or retire it. |
| Legacy inference | The Angular inference feature is mounted at `/llm-inference` and calls `/api/llm` for health, API info, and OpenAI-compatible chat completions. The old FastAPI app mounts chat and health under `/api/llm` and its agent router under `/api/llm/v1/ai`. See [`main.py`](../../llm-inference/backend/src/main.py) and [`llm-inference.service.ts`](../../../hai-ui/src/app/features/LLM_Inference/services/llm-inference.service.ts). | Keep the user-facing functionality only if it is still needed, but retarget it to the gateway or retire it. Remove the old inference service and deployment entirely after cutover. |
| AI shell | [`ai-shell.http-adapter.ts`](../../../hai-ui/src/app/core/ai-shell/ai-shell.http-adapter.ts) calls `/llm-api/v1/ai/chat/stream` with a legacy payload. The old backend router defines `/chat/stream` under `/api/llm/v1/ai`; confirm the proxy/ingress mapping because the paths differ. | If active, adapt its payload and SSE parser to the gateway or add a deliberate gateway compatibility endpoint. Do not keep it pointed at the old inference app. |
| Board naming | [`board-naming.service.ts`](../../../hai-ui/src/app/features/conversational_analytics/services/board-naming.service.ts) calls Anthropic's `/v1/messages` endpoint directly. | Replace the direct provider request with a gateway chat request. |
| Analytics, scheduler, deploy agent | These already have gateway-based flows, including [`analytics-agent.service.ts`](../../../hai-ui/src/app/features/conversational_analytics/services/analytics-agent.service.ts), [`scheduler/llm.ex`](../../scheduler/lib/scheduler/llm.ex), and [`deploy-agent/src/gateway-client.ts`](../../deploy-agent/src/gateway-client.ts). | Keep these patterns, but verify endpoint paths, tenant identity, authentication, and error handling against the final contract. |

## Detailed Inventory of llm-inference Usage

The migration needs to cover both API consumers and the inference service's
provider egress. Replacing only the container in Compose would leave old routes
or browser clients behind.

### A. Angular LLM inference feature

The feature is exposed as `/llm-inference` from the Angular route and sidebar.
Its [`LlmInferenceService`](../../../hai-ui/src/app/features/LLM_Inference/services/llm-inference.service.ts)
uses `/api/llm` and currently:

- checks `/api/llm/health`;
- reads API information from `/api/llm`;
- sends non-streaming and streaming requests to
  `/api/llm/v1/chat/completions`;
- expects OpenAI-style response/chunk payloads.

**Change:** either repurpose this page as a gateway playground or remove the
page if it is not a supported product feature. If retained, call the public
Kong gateway route, attach the user's access token, send the configured
provider/model, and adapt both normal responses and streaming events to the
gateway contract. Replace the old health/API-info calls with gateway health,
readiness, and model-list behavior as appropriate; do not retain an `/api/llm`
dependency just to keep the page working.

### B. AI shell chat

[`AIShellHttpAdapter`](../../../hai-ui/src/app/core/ai-shell/ai-shell.http-adapter.ts)
posts to `/llm-api/v1/ai/chat/stream`. Its payload includes a separate `context`,
`session_id`, and message metadata. The old inference app mounts an agent router
at `/api/llm/v1/ai`, and its router defines `/chat/stream`; this is not the same
path as the UI URL, so confirm the proxy/ingress rewrite and whether this call
is active.

**Change:** if the AI shell remains in use, translate its prompt/context/session
to `/v1/chat` or `/v1/agent`, and translate the gateway SSE stream into the
existing UI event model. If the behavior is no longer needed, remove the
adapter and its consumers. Either choice must remove the route's dependency on
`llm-inference`.

### C. Bank statement service

There are two distinct pieces of code to account for:

- The active COA mapping path is called from
  [`bank_statement_service/backend/app.py`](../../bank_statement_service/backend/app.py)
  and implemented in
  [`llm_mapping_service.py`](../../bank_statement_service/backend/src/utils/llm_mapping_service.py).
  It already posts to `/v1/chat`, includes provider/model in the request, and
  reads `LLM_GATEWAY_PROVIDER` and `LLM_GATEWAY_MODEL`. Its fallback URL still
  points to `llm-inference`, so change that default to the gateway service.
  The bank-statement Helm values already inject the gateway URL and these
  provider/model variables; use that as the Compose configuration pattern.
- [`LLMProvider`](../../bank_statement_service/backend/src/llm/llm_provider.py)
  is a legacy adapter with inference, Groq, OpenAI, and automatic fallback
  paths. A source search found no caller of this class in the bank-statement
  service. Confirm there is no dynamic import or external use; if unused,
  delete it and its direct-provider dependencies/configuration rather than
  porting it.

### D. Provider calls inside llm-inference

The old inference backend is not merely an HTTP proxy:

- [`api/routes_chat.py`](../../llm-inference/backend/src/api/routes_chat.py)
  exposes an OpenAI-compatible chat-completions API.
- [`ai_gateway/router.py`](../../llm-inference/backend/src/ai_gateway/router.py)
  exposes a separate streaming chat path.
- Provider factories and orchestration code instantiate provider clients and
  read keys such as `OPENAI_API_KEY` and `GROQ_API_KEY`; for example,
  [`provider/factory.py`](../../llm-inference/backend/src/provider/factory.py)
  and [`ai_gateway/orchestrator.py`](../../llm-inference/backend/src/ai_gateway/orchestrator.py).

**Change:** migrate every caller of those APIs first. Then remove the
`hai-llm-inference` Compose service, old API ingress/service, backend code,
provider-key environment variables, and its deployment/build pipeline. Remove
related OpenBao role/policy and test/deployment documentation only after
checking for other workloads that still reference them. The target state is
that `llm-inference` is retired, not left deployed as a fallback.

### E. Other callers that must join the gateway

Replacing `llm-inference` also means moving every remaining direct provider
call to the gateway:

- Campaign's segment and template suggestions already intend to call the
  gateway, but their endpoint/payload/response currently do not match the
  gateway API. Fix this contract and supply provider/model from environment.
- Conversational analytics already calls
  `/api/llm-gateway/v1/analytics/agent`. This is the preferred example for
  browser-to-gateway flow: the UI sends the user's bearer token and request
  messages; the gateway resolves the tenant provider key, uses its configured
  provider/model, runs the server-owned agent/tool workflow, and streams
  events back.
- Board naming currently calls Anthropic directly from the browser; route it
  through the gateway as well.
- Scheduler and deploy-agent already call gateway endpoints; keep them on the
  gateway and include them in the final usage/tenant-isolation verification.

## Provider and Model Configuration for Docker Compose

For the initial implementation, select the provider and model with environment
variables when starting Compose. Keep the provider/model selection out of
hard-coded application code. The `.env` file supplies Compose interpolation;
each service must still explicitly receive the values in its `environment:`
block (or through `env_file:`).

Use the same initial setting for generic gateway callers:

```dotenv
LLM_GATEWAY_PROVIDER=google
LLM_GATEWAY_MODEL=gemini-2.5-flash
```

Each backend caller that invokes `/v1/chat` should receive:

```yaml
LLM_GATEWAY_URL: http://llm-gateway:3000
LLM_GATEWAY_PROVIDER: ${LLM_GATEWAY_PROVIDER:-google}
LLM_GATEWAY_MODEL: ${LLM_GATEWAY_MODEL:-gemini-2.5-flash}
```

The caller reads those variables and includes `provider` and `model` in the
gateway request body. This is how the COA mapping service is already structured.
The gateway does not infer a provider/model for `/v1/chat` if the caller omits
them.

For gateway-owned endpoints such as conversational analytics, the gateway
currently reads `ANALYTICS_PROVIDER` and `ANALYTICS_MODEL` itself. Compose
should map the shared initial values into those names on the gateway container:

```yaml
ANALYTICS_PROVIDER: ${LLM_GATEWAY_PROVIDER:-google}
ANALYTICS_MODEL: ${LLM_GATEWAY_MODEL:-gemini-2.5-flash}
```

The same applies to other gateway-owned features using their endpoint-specific
settings (currently scheduler uses `SCHEDULER_PROVIDER` and `SCHEDULER_MODEL`).
If features later require different models, they can be given distinct
environment variables without changing the decision to route all calls through
the gateway.

Important distinction:

- **Provider/model variables** select the route/model for a request.
- **Provider API keys** are credentials and must not be passed to bank,
  campaign, UI, or other caller containers. The gateway resolves tenant
  credentials through its configured secret store. For local Compose, provide
  the gateway with an appropriate development secret-store configuration; do
  not restore provider-key fallback logic in callers.

`docker-compose.yml` currently starts `hai-llm-inference` and passes provider
keys into it and the bank-statement backend. The target Compose configuration
should instead start/connect the gateway, pass `LLM_GATEWAY_URL`,
`LLM_GATEWAY_PROVIDER`, and `LLM_GATEWAY_MODEL` to callers, configure
gateway-owned endpoint variables on the gateway, and remove the old inference
service and caller-side provider keys. `docker compose up` will continue to be
the startup flow; changing provider/model should require editing `.env` or
setting shell variables, not editing code.

The gateway also requires its own dependencies/configuration (including
Redis, Postgres, and secret resolution). The current Compose file does not
define all of these. The Compose implementation must either provide local
development versions/configuration or intentionally target a shared
development gateway; it must not appear healthy while its gateway dependencies
are unavailable.

### Gateway API contract constraint

The current gateway is not a transparent OpenAI or Anthropic API proxy. The
general chat endpoint is `POST /v1/chat`, with a gateway-specific request and
response format. It requires `provider` and `model`; system instructions are
passed using `systemPrompt`; and its general chat validator does not accept a
`system`-role message or OpenAI-style `response_format`. Non-streaming and SSE
responses also differ from OpenAI's response format.

Before migrating callers, choose one of these approaches:

1. Standardize clients on the gateway's existing API and add small typed
   adapters for callers that need convenience or response-shape conversion.
2. Add explicit OpenAI-compatible and/or Anthropic-compatible routes to the
   gateway, with contract tests and a clear compatibility policy.

Do not silently drop unsupported fields or add provider-direct fallbacks.

## Target Architecture

```text
Browser ── user authentication + tenant context ──┐
Backend services ── service identity + tenant ────┼──> llm-gateway
Agents/jobs ── service identity + tenant ─────────┘       │
                                                         ├── OpenBao: provider credentials
                                                         ├── LLM providers
                                                         └── usage, metrics, and session storage
```

Applications should call the gateway over the internal service address where
possible. Browser traffic should go through the public Kong route. Only the
gateway should need network egress to model providers.

## Migration Plan

### 1. Settle the API and authentication contracts

Document a supported endpoint and request shape for each use case:

- **General completion:** `/v1/chat`; require explicit provider/model or
  centrally resolve them, use `systemPrompt`, and handle the gateway's
  `message.content` response and custom SSE events.
- **Tool-using agents:** `/v1/agent`, or a purpose-built endpoint where the
  gateway owns prompts, tools, and model selection.
- **Feature-owned prompts/models:** retain purpose-built endpoints such as
  analytics and scheduler agent endpoints where central configuration is
  appropriate.
- **Model listing:** use the gateway model-list contract rather than assuming
  an OpenAI `/v1/models` response.

Resolve the authentication/trust-boundary mismatch before depending on
internal service calls. Gateway documentation describes JWT/Kong-injected
tenant headers, while the current gateway ingress configuration uses
`api-key-auth`; in-cluster callers send `X-Tenant-Id` directly. Decide how
browser and service-to-service callers are authenticated, and enforce it
consistently. In particular, do not allow an untrusted caller to select another
tenant by setting that header.

### 2. Add reusable gateway clients

Create or standardize thin clients rather than duplicating request details in
each feature:

- **Python:** an async client with a configured base URL, tenant identity,
  request timeout, and normalized gateway errors.
- **TypeScript/browser:** a client that attaches the user token, handles
  authentication refresh/errors, and parses the gateway's SSE events.
- **Elixir:** retain the existing `Scheduler.LLM` approach and align its auth
  and error contract where needed.

Clients should surface gateway errors and apply bounded retries only where
safe. They must never retry by calling a provider directly.

### 3. Migrate remaining callers

1. **Campaign**
   - Change the endpoint, payload, and response parser to match `/v1/chat`, or
     add a tested compatibility route in the gateway.
   - Preserve JSON-output behavior explicitly; the current request relies on
     `response_format`.
   - Add caller tests for successful structured output and gateway errors.

2. **Bank statement**
   - Make `LLM_GATEWAY_URL` the default in the COA mapping service.
   - Confirm whether `llm_provider.py` is used. If it is, replace its
     inference/Groq/OpenAI fallback chain with the shared gateway client. If
     unused, retire it as part of the inference-service cleanup.
   - Continue sending only the data approved for the COA mapping use case.

3. **Board naming**
   - Replace the browser's direct Anthropic Messages API request with a
     gateway request using the Anthropic provider/model.
   - Keep title-generation behavior while moving provider credentials and
     provider access to the gateway.

4. **AI shell and inference UI**
   - Determine which UI paths are actively used.
   - Migrate active features to gateway APIs, including payload and streaming
     event-shape conversion.
   - Explicitly retire unused screens/endpoints rather than leaving them as
     undocumented exceptions.

5. **Existing gateway callers**
   - Verify analytics, scheduler, and deploy-agent calls use supported paths,
     trusted tenant identity, and consistent error handling.
   - Ensure these services do not instantiate provider SDKs or require
     provider API keys.

### 4. Centralize configuration and credentials

- Keep provider keys in OpenBao under the gateway's tenant/provider key scheme.
  The gateway should be the only workload resolving provider credentials.
- Remove provider-key environment variables and provider SDK dependencies from
  application services after confirming no live call path needs them.
- Decide where provider/model selection is controlled. The gateway has
  server-side settings for analytics and scheduler, while general chat accepts
  provider/model from the request. Apply a centrally controlled allowlist or
  feature policy if callers must not choose arbitrary models.
- Standardize `LLM_GATEWAY_URL` across services and environments. For example,
  the bank COA mapper's default currently points at `llm-inference`, although
  the bank-statement Helm values already inject gateway URL/provider/model.
- Standardize timeouts, streaming cancellation, retry policy, and upstream
  error mapping across clients.

### 5. Update local development and deployments

- Update [`docker-compose.yml`](../../docker-compose.yml) so the bank service uses
  gateway configuration instead of provider-key variables. The current Compose
  setup does not define the gateway's Redis, Postgres, or OpenBao dependencies;
  either add/connect those dependencies or configure Compose to use a shared
  development gateway. Adding only a gateway container is not sufficient.
- Update service environment and secrets in the relevant `hai-infra` Helm
  values/templates. Remove direct provider secrets from callers after their
  migration.
- Keep the gateway's health probes, usage storage, and model/provider setup.
  Before scaling down or removing `llm-inference`, verify that no old routes or
  consumers still depend on it.
- Use a canary cutover: deploy gateway and caller changes, route a small
  percentage of traffic through the new path, verify behavior and usage, then
  remove old provider paths and secrets.
- Roll back by restoring the prior application version if necessary; do not
  reintroduce a provider-direct fallback.

## Verification and Acceptance Criteria

### Automated tests

- Gateway contract tests cover non-streaming, SSE, tool calls, structured/JSON
  output, and provider errors.
- Caller tests verify gateway URL, tenant identity, request format, response
  parsing, and surfaced failures.
- Authentication tests cover browser and service-to-service access, including
  tenant isolation and rejection of forged tenant context.
- Test that failures do not trigger direct-provider fallback.

### Deployment checks

- Smoke-test browser and internal service requests through the deployed gateway.
- Verify usage records and metrics contain the expected tenant, endpoint/feature,
  provider, model, and token counts.
- Search application source and deployment manifests for provider SDK
  instantiations, direct provider URLs, and provider API-key environment
  variables. Every remaining match must be gateway code or explicitly isolated
  test code.
- Restrict application network egress so application services cannot reach
  model-provider endpoints directly.

### Done means

- Every production LLM request is sent to `llm-gateway`.
- Only the gateway holds/resolves external provider credentials.
- No application fallback can call a provider directly.
- Gateway auth, tenant scoping, errors, streaming, and usage attribution are
  verified for all active callers.
- Legacy inference paths and secrets are removed or explicitly documented as
  retired.

## Recommended Execution Order

1. Decide the gateway contract, model-selection policy, and authentication
   boundary.
2. Add/standardize gateway clients and contract tests.
3. Migrate campaign, bank mapping, and board naming.
4. Migrate or retire AI-shell and inference UI paths.
5. Update Compose, Helm, secrets, and egress policy.
6. Canary and verify request behavior, tenant scoping, and usage attribution.
7. Remove legacy inference and direct provider credentials after confirming
   there are no remaining consumers.
