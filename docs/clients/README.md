# Connecting clients

How to point agents and tools at a running server. One page per client, with one page per operating
system where the commands or paths differ.

| Client | Windows | macOS | Linux |
|---|---|---|---|
| [OpenClaw](openclaw/README.md) | [windows.md](openclaw/windows.md) | planned | — |
| Claude Code | [README → Using it](../../README.md#using-it) | same | same |
| OpenAI / Anthropic / Ollama SDKs | [README → Using it](../../README.md#using-it) | same | same |

## What every client needs

Collect these four values from the **LLM host** run summary or the server's dashboard first:

| Value | Where to find it | Example |
|---|---|---|
| Base URL | run summary, or `PUBLIC_HOSTNAME` if you set up the Cloudflare Tunnel | `https://<pod-id>-8080.proxy.runpod.net` |
| Token | your password manager. It's the `LLMHOST_API_TOKEN` secret, which GitHub never shows again | 64 hex characters |
| Model name | dashboard → *Models* | `orcarouter/Qwen3.8-27B-Uncensored:q4_K_M` |
| Context length | dashboard → `context_length`, or `/status.json` | `32768` (small), `65536` (medium), `131072` (large) |

Without the Cloudflare Tunnel, the base URL changes on **every** `up` because the pod ID changes.
Update your clients after each deploy, or set up the tunnel ([SETUP.md §3](../SETUP.md#3-friendly-hostname-cloudflare-tunnel-optional)).

## Check the server and token before configuring anything

The same command works on every OS. On Windows, type `curl.exe`, not `curl`: in PowerShell, `curl` is an alias for something else.

```bash
curl -H "Authorization: Bearer <token>" <base-url>/api/tags
```

| Result | Meaning |
|---|---|
| JSON listing your model | server and token are good; configure the client |
| `401 … missing or invalid token` | this token is not the one the server was deployed with (see below) |
| `502` / `503` or connection error | pod is still booting or already gone; check the dashboard |

## Token mismatches (401)

The server checks the token it was **deployed with**. A 401 with a correctly formatted token means one of two things:

- **You pasted a different value than the `LLMHOST_API_TOKEN` secret.** GitHub never shows a secret again, so
  copy the token from the place you stored it when you created it.
- **The secret changed after the deploy.** A running server keeps its old token. Run `up` with `recreate: true`.

Lost the token? Generate a new one (`openssl rand -hex 32`), update the `LLMHOST_API_TOKEN` secret, and
redeploy with `recreate: true`.
