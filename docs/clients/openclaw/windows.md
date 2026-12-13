# OpenClaw on Windows

Tested with OpenClaw 2026.5.18 on Windows 10. This page assumes OpenClaw is already installed and a
server is up (dashboard shows **ready**).

## Which terminal

Use **Command Prompt (CMD)**. In PowerShell, `openclaw` fails with *"openclaw.ps1 cannot be loaded … is not
digitally signed"*, because Windows blocks unsigned npm scripts by default. If you prefer PowerShell, either:

- type `openclaw.cmd` instead of `openclaw` (nothing to change), or
- allow local scripts once for your user: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

The commands below are for CMD.

If a command seems stuck on the spinner, the console may be paused. Clicking inside a CMD window starts
text selection (*QuickEdit*), and Windows stops printing output until you press `Esc` or resize the window.

## Steps

**1. Check the server and your token.** You need the base URL, token, model name and context length
([where to find them](../README.md#what-every-client-needs)):

```bat
curl.exe -H "Authorization: Bearer <token>" https://<pod-id>-8080.proxy.runpod.net/api/tags
```

You should get JSON that lists the model. If you get `401`, fix the token first
([token mismatches](../README.md#token-mismatches-401)). OpenClaw will fail the same way.

**2. Back up the config.**

```bat
copy "%USERPROFILE%\.openclaw\openclaw.json" "%USERPROFILE%\.openclaw\openclaw.json.before-llmhost"
```

**3. Add the provider.** Run `notepad "%USERPROFILE%\.openclaw\openclaw.json"`. Inside `"models"` → `"providers"`,
add the [`llmhost` provider block](README.md#the-provider-block) after the existing providers. Separate it from
the previous one with a comma. Fill in:

- `baseUrl`: the server URL, **without** `/v1`
- `apiKey`: your token
- `contextWindow`: the server's `context_length`

**4. Check that OpenClaw sees it.**

```bat
openclaw models list --provider llmhost
```

Expected: one row, `llmhost/orcarouter/Qwen3.8-27B-Uncensored:q4_K_M`, with *Auth* = `yes`.

**5. Send one request.**

```bat
openclaw infer model run --model "llmhost/orcarouter/Qwen3.8-27B-Uncensored:q4_K_M" --prompt "Reply with exactly: ok" --json
```

Expected: `"ok": true` and `"outputs": [{ "text": "ok", … }]`.

**6. Make it the default and restart the gateway.**

```bat
openclaw models set "llmhost/orcarouter/Qwen3.8-27B-Uncensored:q4_K_M"
openclaw gateway restart
```

Then use OpenClaw as usual (TUI or dashboard).

**7. Switch back** to your previous model when the server is down, for example:

```bat
openclaw models set "ollama/<your-usual-model>"
```

## After each redeploy

Without the Cloudflare Tunnel, every `up` gets a new pod URL. Update `baseUrl` in `openclaw.json`, then
run `openclaw gateway restart`. With the tunnel, nothing changes.

More fixes: [OpenClaw troubleshooting](README.md#troubleshooting).
