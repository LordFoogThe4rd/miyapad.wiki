Miyapad can connect to several different backends for text generation. You pick your backend from the **API** dropdown in the sidebar. Each backend has its own URL format, optional API key, and feature set.

---

## Backend Types

### llama.cpp

The built-in HTTP server that ships with [llama.cpp](https://github.com/ggerganov/llama.cpp). Works with any GGUF model file.

- **Default URL:** `http://127.0.0.1:8080`
- **API Key:** Optional (sent as `Bearer` token if provided)
- **Model selection:** None — the server decides which loaded model to use
- **Max Tokens:** `-1` means unlimited (predict until a stop condition)
- **Extra option:** "Post Sampling Probs" — returns probabilities after the full sampling chain runs. Disabling this speeds up generation.

Start llama.cpp's server:

```
llama-server -m path/to/model.gguf --host 0.0.0.0 --port 8080
```

Then enter `http://192.168.x.x:8080` (or wherever it's running) into the **Server** field in Miyapad.

### KoboldCpp

[KoboldCpp](https://github.com/LostRuins/koboldcpp) is a single-file GGUF inference engine with its own API.

- **Default URL:** `http://127.0.0.1:5001`
- **API Key:** Optional
- **Model selection:** None
- **Max Tokens:** `-1` defaults to 1024 (512 when pointed at AI Horde)

KoboldCpp also supports aborting an active generation mid-stream.

### OpenAI Compatible

Any API that speaks the OpenAI Text Completions or Chat Completions protocol. This includes:

- [OpenAI](https://platform.openai.com/) (`https://api.openai.com`)
- [Together AI](https://www.together.ai/) (`https://api.together.xyz`)
- [OpenRouter](https://openrouter.ai/) (`https://openrouter.ai/api`)
- [xAI](https://x.ai/) (`https://api.x.ai`)
- [oobabooga/textgen](https://github.com/oobabooga/textgen) (with `--api`)
- [TabbyAPI](https://github.com/theroyallab/tabbyAPI)
- [Aphrodite Engine](https://github.com/dphnAI/aphrodite-engine)
- Any local or self-hosted server that provides `/v1/completions` or `/v1/chat/completions`

- **URL:** Enter the base URL of your API (e.g. `https://api.openai.com` or `http://localhost:5000`)
- **API Key:** Required for most services (sent as `Bearer` token). If the key is rejected, the field turns red and shows a warning.
- **Model selection:** Type or pick a model from the dropdown. Miyapad automatically fetches the available model list from `/v1/models`.
- **Max Tokens:** `-1` defaults to 1024

**Extra options:**

- **Strict API Mode** — When enabled, non-standard fields (XTC, DRY, Min P, TFS, etc.) are stripped from requests. Use this if your API provider rejects unknown parameters.
- **Chat Completions API** — Switches from the `/v1/completions` endpoint to `/v1/chat/completions`. Use this for chat-optimized models. The prompt is split into messages based on your selected instruct template.

### DeepSeek

[DeepSeek](https://deepseek.com/) is a hosted API provider offering a range of powerful models via OpenAI-compatible endpoints.

- **URL:** Fixed to `https://api.deepseek.com` (read-only, managed automatically)
- **API Key:** Required (sent as `Bearer` token). If rejected, the field turns red and shows a warning. 429 errors indicate insufficient quota.
- **Model selection:** Type or pick from the auto-fetched model list via `/v1/models`. Defaults to `deepseek-v4-flash` if no model is entered.
- **Chat Completions API:** Toggle between `/chat/completions` and `/beta/completions` (FIM).
- **Max Tokens:** `-1` defaults to 1024
- **Grammar:** Uses EBNF format (see [Extended Backus–Naur form](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form)).
- **Token counting:** Not supported — token counts are skipped for author's note, memory, and world info.
- **Extra option:** **Strict API** — when enabled, non-standard fields are stripped from requests.

> **Note:** DeepSeek endpoints can return logprobs for token probability display. Sampling parameters are limited to those supported by the DeepSeek API (temperature, top_p, stop, seed, presence/frequency penalty).

### AI Horde

[AI Horde](https://aihorde.net/) is a free, crowdsourced GPU cluster. Anyone can donate or request compute.

- **URL:** Fixed to `https://aihorde.net/api` (read-only, managed automatically)
- **API Key:** Optional — leave blank for anonymous usage, or enter your key for priority and access to more models
- **Model selection:** Click **Configure AI Horde** to open the model browser. You can:
  - Search models by name
  - See real-time ETA, queue length, and worker count per model
  - Select multiple models (comma-separated) — the horde picks the fastest available
- **Max Tokens:** `-1` defaults to 512 (minimum 16)

Generation on AI Horde is asynchronous — your request enters a queue. Miyapad shows your queue position and processing status while you wait.

See [[AI-Horde]] for detailed usage.

---

## Connection Presets

You can save your backend configuration as a reusable **connection preset** via the Connection Manager. Each preset stores the endpoint URL, API type, API key, model, and API-specific settings (strict mode, chat API toggle, post-sampling probs, etc.).

Once saved, presets appear in the **Connection Preset** dropdown in the sidebar. Selecting a preset immediately applies all its settings. Each session remembers which preset is selected, so switching sessions also switches to the right connection.

See [[Connection-Manager]] for full details.

---

## Setting the Backend URL

1. Select the **Server** field in the sidebar.
2. Enter the full URL of your backend (e.g. `http://192.168.1.50:8080`).
3. Select the matching **API** from the dropdown.

When you switch API types, the URL is reset to the default for that backend — port number and pathname are cleared (8080 for llama.cpp, 5001 for KoboldCpp). You can change it back if your server uses a custom port or path. For DeepSeek and AI Horde, the URL is fixed to the service endpoint and the field is read-only.

> **AI Horde** and **DeepSeek** users don't need to set a URL — they're hardcoded to their respective service endpoints and the field is read-only.

---

## API Keys

For backends that require authentication (OpenAI-compatible APIs, DeepSeek, AI Horde with a registered account):

1. Enter the key in the **API Key** field (shown as a password by default).
2. Click the eye icon to toggle visibility.

If the key is rejected, the field turns red. Double-check:

- The key is correct (no extra spaces)
- The backend is reachable
- Your account has available quota

> **Security note:** API keys are stored in your browser's IndexedDB (or the Miyapad server's SQLite database if you're using the Node.js backend). They are never sent to any server other than the backend you configured.

---

## Model Selection

Model selection works differently depending on the backend:

| Backend | How models work |
|---|---|
| **llama.cpp** | The server picks the model. No selection needed. |
| **KoboldCpp** | The server picks the model. No selection needed. |
| **OpenAI Compatible** | Type or pick from the auto-fetched model list. |
| **DeepSeek** | Type or pick from the auto-fetched model list. |
| **AI Horde** | Browse and select models in the dedicated modal. |

---

## Proxy

If you're running Miyapad through its own Node.js backend server (the "Miyapad server"), all API calls to the LLM backend are automatically proxied through it. This is useful when:

- You want to avoid CORS issues
- You need to route traffic through a trusted server
- You're using server-side tokenization

No extra configuration is needed — the proxy is automatic when Miyapad detects it's running on a server endpoint.

---

## Mixed Content Warning

If you open Miyapad over HTTPS (e.g. `https://example.com/miyapad.html`) but connect to an LLM backend over plain HTTP (`http://localhost:8080`), your browser may block the request due to **mixed content** security policies.

When this is detected:

- The **Server** input field gets a yellow warning border
- Hovering over it shows a tooltip explaining the issue

**How to fix it:**

1. Use HTTPS for your backend (if supported, e.g. via a reverse proxy with TLS).
2. Use the Miyapad Node.js backend server, which proxies requests server-side (no mixed content).
3. Download `miyapad.html` and open it locally from your filesystem (`file://` protocol), which bypasses mixed content restrictions entirely.

See [[Getting-Started]] for download and setup instructions.

---

## Related Pages

- [[Getting-Started]] — First-time setup and connecting to a backend
- [[Connection-Manager]] — Saving and switching between connection presets
- [[AI-Horde]] — Detailed AI Horde usage
- [[Generation]] — Sampling parameters
- [[Preferences]] — Editor, screenshot, and server settings
