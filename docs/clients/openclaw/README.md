# OpenClaw

OpenClaw talks to the server through its built-in **Ollama** provider over Ollama's native API.
The config below is the same on every OS; only the shell commands and file paths differ:

- [Windows step-by-step](windows.md)
- macOS step-by-step: planned

## The provider block

The config lives in `~/.openclaw/openclaw.json` (Windows: `%USERPROFILE%\.openclaw\openclaw.json`).
Add a provider next to any you already have, under `models` → `providers`:

```json
"llmhost": {
  "api": "ollama",
  "baseUrl": "https://<pod-id>-8080.proxy.runpod.net",
  "apiKey": "<token>",
  "timeoutSeconds": 600,
  "models": [
    {
      "id": "orcarouter/Qwen3.8-27B-Uncensored:q4_K_M",
      "name": "Qwen3.8 27B Uncensored (llmhost)",
      "contextWindow": 32768,
      "maxTokens": 8192,
      "reasoning": true,
      "input": ["text"]
    }
  ]
}
```

| Field | Value |
|---|---|
| `api` | `"ollama"`, which uses the native `/api/chat` endpoint |
| `baseUrl` | the server URL with **no `/v1`**. OpenClaw's OpenAI-compatible mode breaks tool calling |
| `apiKey` | your `LLMHOST_API_TOKEN`. OpenClaw sends it as `Authorization: Bearer <token>` |
| `timeoutSeconds` | 600 leaves room for the first request, which can be slow while the model loads into GPU memory |
| `models[].id` | the model name exactly as the dashboard shows it. OpenClaw doesn't discover models on remote hosts, so list each one |
| `models[].contextWindow` | the server's `context_length` (dashboard or `/status.json`). Too high and long sessions get truncated on the server |
| `models[].maxTokens` | maximum reply length; 8192 suits agent work |

To serve several models, deploy with `models: a,b` and add one entry per model to `models`.

In OpenClaw, models are referenced as `<provider>/<model id>`, for example
`llmhost/orcarouter/Qwen3.8-27B-Uncensored:q4_K_M`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `401 … missing or invalid token` | The token in `apiKey` is not the one the server was deployed with. Check it with `curl` first ([clients/README](../README.md#check-the-server-and-token-before-configuring-anything)). |
| Model replies with raw JSON instead of using tools | `baseUrl` ends in `/v1`. Remove it. |
| Timeout on the first request | The model is still loading. Wait until the dashboard shows **ready** / **loaded**. |
| Worked yesterday, fails today | The pod was recreated, so the URL changed, or it was auto-shut down. Update `baseUrl`, or set up the Cloudflare Tunnel for a fixed hostname. |
| Answers lose earlier context | `contextWindow` is higher than the server's `context_length`. |

The token is stored in plain text in `openclaw.json`. Don't commit or share that file.

References: [OpenClaw Ollama provider](https://docs.openclaw.ai/providers/ollama.md) ·
[configuration](https://docs.openclaw.ai/providers/ollama/configuration.md) ·
[custom providers](https://docs.openclaw.ai/concepts/model-providers/custom-providers.md) ·
[troubleshooting](https://docs.openclaw.ai/providers/ollama/troubleshooting.md)
