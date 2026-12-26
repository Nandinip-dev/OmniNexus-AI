# OmniRoute Setup and Configuration

This document records the current OmniRoute setup used by the **OmniNexus-AI** project. It separates verified configuration and test results from items that still need verification.

## 1. Overview

OmniRoute is being used as a local AI gateway between Claude Code and multiple model providers. Instead of connecting Claude Code directly to one model provider, requests are sent through the local OmniRoute endpoint. OmniRoute can then select a configured model or combo and apply its routing strategy.

**Local project directory:** `D:\OmniNexus-AI`  
**OmniRoute dashboard:** `http://localhost:20128`  
**Claude Code client:** Claude Code CLI  
**GitHub repository:** `https://github.com/Nandinip-dev/OmniNexus-AI`

> The dashboard address is local to the machine running OmniRoute. It is not a public deployment URL.

## 2. Installation and initial configuration

OmniRoute was installed and its command-line executable was verified on the Windows development machine. The `omniroute` command was available in PowerShell after installation.

The local dashboard is available at:

```text
http://localhost:20128
```

### Initial setup checklist

1. Install OmniRoute using its official installation instructions for the current release.
2. Verify that the `omniroute` command is available in PowerShell.
3. Start OmniRoute using the command documented for the installed release.
4. Open the local dashboard at `http://localhost:20128`.
5. Add provider credentials through the dashboard's provider configuration.
6. Check provider connectivity before adding models to a combo.
7. Configure Claude Code to use the local OmniRoute endpoint, following the integration instructions for the installed OmniRoute and Claude Code versions.

**Version note:** Verified OmniRoute CLI **v3.8.56** (global npm package, Node.js `v24.19.0`). Start the local server with `omniroute serve --no-open`.

## 3. Connected providers

The provider catalogue and connection checks showed the following providers:

| Provider | Current status | Notes |
|---|---|---|
| OpenRouter | **Active** (`test_status: active`) | API key connection; verified `200 OK` on several `:free` models |
| NVIDIA | **Active** (`test_status: active`) | API key connection; several Nemotron/Laguna models returned `200 OK` |
| Antigravity | **Banned / Inactive** (`403 account_deactivated`) | OAuth connection disabled on `2026-12-26T10:45:53Z` (`403` Terms of Service) |
| Kiro | **Banned / Inactive** (`403 forbidden`) | OAuth connection suspended on `2026-12-25T19:23:49Z` |

A successful connection test only confirms that the provider could be reached at the time of the test. It does not guarantee unlimited quota, permanent availability, or zero cost.

## 4. Model testing results

The following results were reported while testing the model catalogue. These are point-in-time results and may change as provider quotas and availability change.

### OpenRouter

| Model | Live `/api/v1/models` pricing | OmniRoute log result |
|---|---|---|
| `openrouter/nvidia/nemotron-3.5-lightning:free` | `$0` (`prompt=0, completion=0`) | **OK** (`200`, avg ~5.1s) |
| `openrouter/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | `$0` (`prompt=0, completion=0`) | **OK** (`200`, avg ~1.2s) |
| `openrouter/nvidia/nemotron-3.5-super-vl:free` | `$0` (`prompt=0, completion=0`) | **OK** (`200`, ~2.1s) |
| `openrouter/liquid/lfm-3-1.7b:free` | `$0` (`prompt=0, completion=0`) | **OK** (`200`, ~0.8s) |
| `openrouter/recursive/flint-v1.1:free` | `$0` (`prompt=0, completion=0`) | **OK** (`200`, ~1.9s) |
| `openrouter/google/gemma-4-26b-a4b-it:free` | `$0` (`prompt=0, completion=0`) | **Rate limited** (`429`, Google AI Studio upstream) |
| `openrouter/z-ai/glm-5.3:free` | `$0` | **Rate limited** (`429`) |
| `openrouter/google/gemma-4-31b-it:free` | `$0` | **Rate limited** (`429`) |
| `openrouter/particle-ai/particle-1:free` | `$0` | **Rate limited** (`429`) |

### Antigravity

| Model | Test result |
|---|---|
| `antigravity/gemini-4-hydrogen-low` | Previously verified OK through a successful `free-stack` request |
| `antigravity/gemini-4-hydrogen-medium` | OK |
| `antigravity/gemini-4-hydrogen-high` | OK |
| `antigravity/gemini-helium-low` | Timed out |
| `antigravity/gemini-helium-medium` | OK |
| `antigravity/gemini-helium-high` | OK |

The Antigravity catalogue's pricing field was not marked `Free` in the inspected view. Do not describe these models as free unless the provider's applicable plan and quota confirm that.

### Interpreting test statuses

- **OK:** The test request received a successful response.
- **Slow:** The request took longer than expected but may still complete successfully.
- **Rate limited:** The provider rejected the request because a rate or usage limit was reached.
- **Timed out:** No response arrived within the test's allowed time.
- **Degraded provider health:** A provider-level health indicator; it can coexist with an individual model test returning OK.

A model test is not proof of unlimited free usage. Check the provider's quota, rate limits, and billing page before relying on a model for sustained use.

## 5. `free-stack` combo

The existing combo is named:

```text
free-stack
```

### Previous configuration

The original combo had four steps, all using:

```text
antigravity/gemini-4-hydrogen-low
```

The steps included one pinned account and three dynamic-account entries. It used **Round Robin**, which distributes requests across configured targets. Because the entries used the same model, this was primarily account-level rotation rather than model diversity.

### Current saved configuration (`priority`)

The combo is saved with **`priority`** strategy (`maxRetries: 3`, `retryDelayMs: 500`, `fallbackDelayMs: 0`) and the following verified free-tier OpenRouter sequence:

1. `openrouter/nvidia/nemotron-3.5-lightning:free` (Primary — 1M context)
2. `openrouter/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` (Backup 1 — 256k context)
3. `openrouter/nvidia/nemotron-3.5-super-vl:free` (Backup 2 — 1M context)

Antigravity targets were removed because the OAuth account was deactivated (`403`) and its pricing was not confirmed as free. `openrouter/google/gemma-4-26b-a4b-it:free` was excluded pending a retest because it recently returned `429 rate_limited`.

## 6. Routing and fallback architecture

The intended request path is:

```text
Developer
   |
   v
Claude Code
   |
   | API request to local gateway
   v
OmniRoute (localhost:20128)
   |
   v
Selected combo: free-stack
   |
   v
Priority routing
   |
   +--> Primary model
   |
   +--> Backup model 1 (if failover conditions are met)
   |
   +--> Backup model 2
   |
   v
Response returned to Claude Code
```

### Routing concepts

- **Provider:** The service that supplies access to models, such as Antigravity or OpenRouter.
- **Model:** The specific AI model selected from a provider.
- **Combo:** A named group of model/account targets and routing settings.
- **Priority:** Attempts targets in sequence.
- **Fallback:** Attempts another configured target when the current target fails under the gateway's failover rules.

A saved Priority strategy does not by itself prove that fallback works. Test it with a controlled, non-production request and confirm the selected target and result in OmniRoute usage logs. Avoid deliberately exhausting provider quotas or disrupting a working account just to test fallback.

## 7. Claude Code connection

Claude Code is persistently configured to route through the local OmniRoute gateway via `C:\Users\HP\.claude\settings.json`:

- `model`: `free-stack`
- `env.ANTHROPIC_BASE_URL`: `http://localhost:20128`
- `env.ANTHROPIC_MODEL`: `free-stack`
- `env.CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY`: `1`

`omniroute doctor` confirms `OK CLI: Claude Code: Claude Code configured`.

### Verify a new request

1. Confirm OmniRoute is running (`omniroute doctor`).
2. Start Claude Code (`claude`).
3. Send a small, harmless test prompt.
4. Open the OmniRoute usage page:
   `http://localhost:20128/dashboard/usage`
5. Check the client, combo, upstream model, status, latency, and token fields.

Do not publish API keys, access tokens, account identifiers, or unredacted provider credentials in screenshots or logs.

## 8. Current progress and next actions

### Verified

- [x] OmniRoute CLI **v3.8.56** installed and running locally on `http://localhost:20128`.
- [x] Provider connections audited (`openrouter` and `nvidia` active; `antigravity` and `kiro` banned/inactive).
- [x] OpenRouter `:free` candidate pricing (`$0`) verified against live `/api/v1/models` catalog.
- [x] `free-stack` combo updated with `priority` strategy and verified 3-model OpenRouter sequence.
- [x] Dry-run routing simulation (`omniroute simulate --combo free-stack --explain`) and isolated 2-step failover test (`200 OK` fallback) verified.
- [x] Live `free-stack` smoke test returned `200 OK` (`nvidia/nemotron-3.5-lightning:free`).
- [x] Claude Code persistently configured in `C:\Users\HP\.claude\settings.json` and verified via `omniroute doctor`.

### Still to verify

- [ ] Confirm free-tier daily/RPM quotas directly in OpenRouter and NVIDIA account dashboards.
- [ ] Retest `openrouter/google/gemma-4-26b-a4b-it:free` later if desired as a 4th backup.
- [ ] Implement FastAPI backend integration in `D:\OmniNexus-AI\backend\app\main.py`.

## 9. Security and repository hygiene

- Keep provider API keys and account tokens in local environment/configuration files that are excluded from Git.
- Do not commit `.env` files, credentials, unredacted logs, or private account data.
- Use a least-privilege provider account where possible.
- Review `git status` and inspect staged files before every push.
- Redact emails, account identifiers, tokens, and conversation IDs from screenshots and exported usage logs.

---

**Project:** OmniNexus-AI  
**Purpose:** Explore multi-provider model access, routing strategies, and fallback through a local AI gateway.  
**Documentation status:** Initial setup notes; update the pending verification items as the configuration evolves.
