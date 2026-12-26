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

**Version note:** Record the exact OmniRoute version and installation command here after confirming them from the local CLI. They are intentionally not guessed in this document.

## 3. Connected providers

The provider catalogue and connection checks showed the following providers:

| Provider | What has been verified | Notes |
|---|---|---|
| Antigravity | Connection checks and successful model requests | Used by the current `free-stack` combo |
| OpenRouter | Connection check succeeded; several model tests succeeded | Free-labelled models can still be rate-limited |
| NVIDIA | Connection check succeeded; NVIDIA model calls are present in usage history | Confirm the exact client and account when reviewing individual calls |
| Kiro | Provider/model activity is present in usage history | A recorded model name included `claude-sonnet-4.5`; it is not part of the non-Claude model shortlist |

A successful connection test only confirms that the provider could be reached at the time of the test. It does not guarantee unlimited quota, permanent availability, or zero cost.

## 4. Model testing results

The following results were reported while testing the model catalogue. These are point-in-time results and may change as provider quotas and availability change.

### OpenRouter

| Model | Catalogue pricing label | Test result |
|---|---|---|
| `openrouter/google/gemma-4-26b-a4b-it:free` | Free | OK |
| `openrouter/nvidia/nemotron-3.5-lightning:free` | Free | OK — 2.9 seconds |
| `openrouter/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | Free | OK — 1.3 seconds |
| `openrouter/z-ai/glm-5.3:free` | Free | Rate limited |
| `openrouter/google/gemma-4-31b-it:free` | Free | Rate limited |
| `openrouter/particle-ai/particle-1:free` | Free | Rate limited |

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

### Saved strategy

The combo was subsequently saved with **Priority** selected.

Priority is sequential fallback: OmniRoute tries targets in configured order and may proceed to the next target when the current target meets the configured failover conditions.

**Important:** The exact final step list after saving the combo has not yet been captured in the project notes. Do not assume that the proposed Gemma and Nemotron targets were added. Reopen the combo in the dashboard and record its saved model sequence before documenting it as a completed multi-model configuration.

### Recommended future target order

The following is a proposed configuration, not a claim about the currently saved combo:

1. `antigravity/gemini-4-hydrogen-low`
2. `openrouter/nvidia/nemotron-3.5-lightning:free`
3. `openrouter/google/gemma-4-26b-a4b-it:free`
4. `openrouter/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free`

Before applying this order, verify account selection, model compatibility, quotas, and the combo's actual failover behavior.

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

Claude Code is used as the coding interface, while OmniRoute acts as the local gateway.

The verified usage history included successful Claude Code client requests routed through the `free-stack` combo to:

```text
antigravity/gemini-4-hydrogen-low
```

The corresponding usage records showed HTTP `200` responses. This confirms that at least those requests passed through OmniRoute and received successful responses from the configured upstream model.

### Verify a new request

1. Start OmniRoute and confirm the dashboard is reachable.
2. Start Claude Code with the configured local gateway integration.
3. Send a small, harmless test prompt.
4. Open the OmniRoute usage page:
   `http://localhost:20128/dashboard/usage`
5. Check the client, combo, upstream model, status, latency, and token fields.

Do not publish API keys, access tokens, account identifiers, or unredacted provider credentials in screenshots or logs.

## 8. Current progress and next actions

### Verified

- [x] OmniRoute CLI was installed and available in PowerShell.
- [x] Local dashboard was accessible.
- [x] Provider connections were tested.
- [x] Several OpenRouter and Antigravity models returned successful test results.
- [x] `free-stack` combo exists.
- [x] Priority strategy was selected and the combo was saved.
- [x] Usage history showed successful Claude Code requests through `free-stack` to Gemini 4 Hydrogen Low.

### Still to verify

- [ ] Record the exact OmniRoute version and installation command.
- [ ] Capture the saved `free-stack` model sequence after the Priority change.
- [ ] Verify the exact Claude Code environment/configuration used for the local gateway.
- [ ] Run a controlled fallback test and confirm the backup target in usage logs.
- [ ] Confirm free-tier quotas and billing conditions directly with each provider.
- [ ] Retest models that previously returned rate-limited or timeout statuses.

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
