# wrouter-provider

[![ClawHub](https://img.shields.io/badge/ClawHub-wrouter--provider-orange)](https://clawhub.ai/plugins/wrouter-provider)
[![Family](https://img.shields.io/badge/type-code--plugin-blue)](https://clawhub.ai/plugins/wrouter-provider)

A standalone [OpenClaw](https://github.com/openclaw/openclaw) **provider plugin**
that adds [WRouter](https://wrouter.ai) — an OpenAI-compatible AI gateway — as a
model provider. Published on ClawHub: **<https://clawhub.ai/plugins/wrouter-provider>**

```bash
clawhub package inspect wrouter-provider   # review, then install as an OpenClaw provider plugin
```

> Published as an independent ClawHub provider plugin per OpenClaw core policy
> (optional third-party providers live outside bundled core; the generic custom
> OpenAI-compatible provider path also works today). Handoff from closed core PR
> [openclaw/openclaw#116741](https://github.com/openclaw/openclaw/pull/116741).

## What it adds

- Provider `wrouter`, `api: openai-completions`, base URL `https://wrouter.ai/v1`.
- Auth: `WROUTER_API_KEY` (api-key). No third-party runtime dependencies — thin
  glue over the OpenClaw plugin SDK.
- 12 headline models (Claude / GPT / Gemini) with WRouter pricing; live model
  discovery from `/v1/models`.

## Package contents

| File | Role |
|---|---|
| `openclaw.plugin.json` | Manifest — provider id, endpoints, `modelCatalog` (baseUrl, api, models + pricing) |
| `index.ts` | Entrypoint — `defineSingleProviderPluginEntry` registers provider + onboarding + replay hooks |
| `provider-catalog.ts` / `provider-discovery.ts` | Build `ModelProviderConfig` (static + live discovery) |
| `models.ts` / `onboard.ts` / `api.ts` | Model definitions, config preset applier, public exports |
| `package.json` | `openclaw.install` (clawhub spec, host compat), `type: module` |

## Install

**Via ClawHub:** `clawhub:wrouter-provider`

```bash
clawhub package inspect wrouter-provider     # review before installing
```

OpenClaw resolves it as a provider plugin (`openclaw.install.clawhubSpec = clawhub:wrouter-provider`,
`defaultChoice: clawhub`). It is not enabled into core automatically — it installs as a plugin.

## Configure (secret)

```bash
export WROUTER_API_KEY="sk-..."   # a token from the WRouter dashboard → Tokens / 令牌
```

Then select a WRouter model, e.g. `claude-sonnet-5`, `gpt-5`, `gemini-2.5-pro`. The catalog is
seeded from the manifest and refreshed live from `/v1/models` for your token.

## Permissions

- **Network egress:** `wrouter.ai` only (HTTPS).
- **Secret read:** `WROUTER_API_KEY` from the environment.
- No filesystem writes, no other outbound hosts, no third-party runtime deps.

## Smoke test / proof

Verify the token + endpoint the plugin depends on before wiring it in:

```bash
# Expect HTTP 200 and a JSON list of models your token can use.
curl -fsS https://wrouter.ai/v1/models -H "Authorization: Bearer ${WROUTER_API_KEY}" | head -c 400
```

A `401 {"error":{"message":"Invalid token ...","type":"new_api_error"}}` means the token is
wrong/expired — fix the token; the base URL is correct.

## Alternative (no plugin)

OpenClaw core already supports OpenAI-compatible proxies via custom provider
configuration — set a custom base URL `https://wrouter.ai/v1` + your key.

## Compatibility

OpenClaw host `>= 2026.6.8`, plugin API `>= 2026.7.2`.
