# LLM Provider and Model Selection

## Overview

This repository contains two provider-selection approaches:

- **Legacy `llm-inference`**: receives a model, maps it to a provider, checks health, and can fall back to another provider.
- **Current `llm-gateway`**: receives both provider and model from the caller, validates them, retrieves tenant credentials, and calls that exact selection. It does not automatically switch providers.

Both services remain in the repository, so the active path depends on the caller's configured URL and the deployed environment.

## Short flows

### Legacy `llm-inference`

```text
Caller sends model
  -> ModelMapper reads provider_config.yaml
  -> ProviderSelector chooses the provider
  -> HealthManager checks/caches provider health
  -> healthy primary or fallback provider is selected
  -> Provider Factory creates/reuses GroqClient or OpenAIClient
  -> credentials come from Vault or environment variables
  -> selected client calls the LLM provider
```

### Current `llm-gateway`

```text
Caller sends provider + model
  -> POST /v1/chat validates X-Tenant-Id and the body
  -> provider is validated with getProviders()
  -> model is validated with getModel(provider, model)
  -> tenant credentials are read from OpenBao/Vault
  -> pi-ai executes the selected provider/model
  -> response, usage, and metrics are returned
```

## 1. Legacy `llm-inference`

### Provider configuration

The mapping is defined in:

```text
llm-inference/backend/src/config/provider_config.yaml
```

It associates models with providers and controls fallback behavior. Conceptually:

```yaml
providers:
  openai:
    models:
      - gpt-4o
  groq:
    models:
      - llama-3.1-70b-versatile
fallback_enabled: true
```

The checked-in YAML file is authoritative for the exact model list.

### ModelMapper

Implementation:

```text
llm-inference/backend/src/orchestrator/model_mapper.py
```

`ModelMapper` loads the YAML configuration and resolves a model to a configured provider. For example:

```text
gpt-4o -> openai
```

If the model is not configured, the request cannot be routed.

### ProviderSelector

Implementation:

```text
llm-inference/backend/src/orchestrator/provider_selector.py
```

The selector:

1. Gets the primary provider from `ModelMapper`.
2. Checks whether that provider is configured and available.
3. Uses `HealthManager` to check its health.
4. Uses the primary provider when healthy.
5. Searches for another provider supporting the same model when the primary is unhealthy.
6. Fails if no healthy provider supports the model.

This is the automatic fallback behavior described in the original path.

### HealthManager

Implementation:

```text
llm-inference/backend/src/orchestrator/health_manager.py
```

`HealthManager` performs provider health checks and caches the results. The cache lets `ProviderSelector` make a routing decision without probing every provider on every request.

### Provider Factory and credentials

Implementation:

```text
llm-inference/backend/src/provider/factory.py
```

The factory creates the provider-specific client, such as `GroqClient` or `OpenAIClient`. It retrieves tenant credentials from Vault when available and can use environment variables as a fallback. The client then makes the actual provider API call and returns a normalized response.

## 2. Current `llm-gateway`

The gateway exposes an internal endpoint such as:

```text
POST /v1/chat
```

Example request:

```json
{
  "provider": "openai",
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "user", "content": "Hello"}
  ]
}
```

The caller also supplies the tenant through the `X-Tenant-Id` header.

### Request and provider validation

Implementation:

```text
llm-gateway/src/routes/chat.ts
```

The route validates the tenant header, request body, provider, model, and messages. The provider is checked against `getProviders()`. An unknown provider returns `400 UNKNOWN_PROVIDER`.

The model is then checked with:

```text
getModel(provider, model)
```

An invalid provider/model combination returns `400 UNKNOWN_MODEL`. The gateway does not infer a provider from the model.

### Credential lookup

Implementation:

```text
llm-gateway/src/vault/client.ts
```

Credentials are resolved for the specific tenant and provider from a path shaped like:

```text
secret/data/tenants/{tenant_id}/providers/{provider}/keys/{alias}
```

For example:

```text
secret/data/tenants/acme/providers/openai/keys/key-0
```

If the tenant has no key for the requested provider, the gateway returns `402 PROVIDER_KEY_MISSING`. If OpenBao/Vault is unavailable, it returns a service-unavailable error.

### Provider execution

The gateway uses `@mariozechner/pi-ai` and calls `streamSimple()` for streaming requests or `completeSimple()` for non-streaming requests. It also records provider/model metrics and persists session context through Redis and PostgreSQL when a session ID is supplied.

### No automatic fallback

If the caller requests `openai/gpt-4o-mini`, the gateway attempts that exact selection. If OpenAI is unavailable, rate-limited, or missing a key, the gateway reports the failure. It does not silently switch to Groq or another provider.

## 3. Which service is active?

The repository indicates that `llm-gateway` is the current production-oriented path for newer callers:

- `campaign` calls `llm-gateway` through `LLM_GATEWAY_URL`.
- `scheduler` has an `llm-gateway` client.
- `deploy-agent` calls the gateway agent endpoint.
- The gateway documentation defines `/v1/chat`, `/v1/models`, tenant credentials, and explicit provider/model validation.

The legacy service still exists with its own source and deployment configuration. Therefore:

> `llm-gateway` is the current gateway architecture, but `llm-inference` may still be used by callers whose URL has not been migrated.

The repository cannot prove the URL active in a particular cluster. Confirm that from deployed Helm values, Deployment environment variables, or service logs.

## 4. Comparison

| Concern | `llm-inference` | `llm-gateway` |
|---|---|---|
| Caller supplies provider | Usually no | Yes |
| Caller supplies model | Yes | Yes |
| Model-to-provider mapping | `ModelMapper` | No automatic mapping |
| Provider validation | Inference configuration | `getProviders()` |
| Model validation | Configured mapping | `getModel(provider, model)` |
| Health checks | `HealthManager` | No provider-selection health layer |
| Automatic fallback | Yes, when enabled | No |
| Credentials | Vault or environment fallback | Tenant provider keys from OpenBao/Vault |
| Client implementation | Factory-created provider clients | `pi-ai` provider/model implementation |
| Main request shape | Legacy inference API | `/v1/chat` with provider + model |

## Recommended tracing rule

```text
Model only + automatic provider selection  -> llm-inference
Provider + model + POST /v1/chat           -> llm-gateway
```

The essential distinction is:

> `llm-inference` decides which provider can serve a model and may fall back when that provider is unhealthy. `llm-gateway` executes the provider/model combination selected by the caller, validates it, retrieves the tenant credential, and reports failures without automatic provider switching.

## Repository references

- `llm-inference/backend/src/config/provider_config.yaml`
- `llm-inference/backend/src/orchestrator/model_mapper.py`
- `llm-inference/backend/src/orchestrator/provider_selector.py`
- `llm-inference/backend/src/orchestrator/health_manager.py`
- `llm-inference/backend/src/provider/factory.py`
- `llm-gateway/src/routes/chat.ts`
- `llm-gateway/src/vault/client.ts`
- `docs/llm-gateway/specs.md`
