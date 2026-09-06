# Getting Started with Miyapad

Welcome! This guide will help you get Miyapad up and running and make your first text generation.

---

## Installation

You have two options. Pick the one that suits you.

### Option 1: Standalone HTML (Simplest)

If you just want to open the app in your browser with zero setup:

- **Online:** Open [lordfoogthe4rd.github.io/miyapad](https://lordfoogthe4rd.github.io/miyapad/) — always the latest release.
- **Offline:** Download `miyapad.html` from the [Releases page](https://github.com/LordFoogThe4rd/miyapad/releases/latest) and open it in your browser.

That's it. The app runs entirely in the browser with no server needed. Your sessions, templates, and themes are saved to your browser's IndexedDB storage.

> **Note:** Because your browser enforces strict security rules on `file://` pages, a few **browser-based features** (like text-to-speech) may not work in standalone mode. If you run into issues, use the backend server instead.

### Option 2: Backend Server (Recommended)

The Node.js backend adds **SQLite storage**, **server-side tokenization**, **database backups**, and **Zstd compression**. All features work, and your data persists across browsers and devices.

**Prerequisites:** [Node.js](https://nodejs.org/) (version 18 or later).

1. **Install frontend dependencies** (from the project root):
   ```bash
   npm install
   ```

2. **Build the frontend** (creates a self-contained HTML file in `dist/`):
   ```bash
   npm run build
   ```

3. **Start the server** (from the `server/` directory):
   ```bash
   cd server
   npm install
   npm start
   ```

4. **Open your browser** to `http://localhost:3000`. The server also hosts the frontend for you, and your default browser should open automatically.

**On Windows?** Double-click `server/start.bat` instead — it checks for Node.js, installs dependencies, and starts the server.

### Option 3: Standalone Distribution (Unzip and Run)

The standalone distribution bundles the server, frontend assets, Node.js binary, and production dependencies into a single archive. No Node.js installation or `npm install` needed.

1. **Download** `miyapad-<platform>-x64.{tar.gz,zip}` from the [Releases page](https://github.com/LordFoogThe4rd/miyapad/releases/latest) for your platform.
2. **Extract** the archive anywhere.
3. **Run** `./miyapad.sh` (Linux/macOS) or `miyapad.bat` (Windows).

The folder can be placed anywhere — all paths resolve relative to the Node.js binary.

### Option 4: Docker

Run Miyapad in a container with persistent storage. See [[Docker]] for full instructions.

**CLI options** — you can pass flags to the launch script or set environment variables:

| Flag | Env Variable | Default | What it does |
|---|---|---|---|
| `--port` | `MIYAPAD_PORT` | 3000 | Port number |
| `--host` | `MIYAPAD_HOST` | 127.0.0.1 | Additional host address to listen on |
| `--login` | `MIYAPAD_LOGIN` | anon | HTTP Basic Auth login (only checked if `--password` is set) |
| `--password` | `MIYAPAD_PASSWORD` | (none) | Enable password protection |
| `--storagePath` | `MIYAPAD_STORAGE_PATH` | ./web-session-storage.db | Path to the SQLite database file |
| `--noBackup` | `MIYAPAD_NO_BACKUP` | off | Disable automatic database backups |
| `--backupInterval` | `MIYAPAD_BACKUP_INTERVAL` | 30 | Minutes between backups |
| `--backupDir` | `MIYAPAD_BACKUP_DIR` | ./backups | Directory for backups |
| `--backupKeep` | `MIYAPAD_BACKUP_KEEP` | 10 | Number of backups to keep |

Example with a custom port and password:
```bash
./miyapad.sh --port 8080 --password mysecret   # standalone distribution
tsx server.ts --port 8080 --password mysecret   # source-based install
```

> **Note:** The server always listens on `127.0.0.1`, regardless of `--host`. Setting `--host` to anything other than `127.0.0.1`, `localhost`, or `0.0.0.0` adds a *second* listener on that address (e.g. a LAN IP), so it's accessible from other devices without dropping local access. Use `--host 0.0.0.0` to listen on all interfaces instead of adding a second one. If you expose Miyapad beyond localhost, set `--password` too.

---

## Connecting to a Backend

Miyapad is a frontend — it needs an AI backend to generate text. It supports five types:

### llama.cpp

Run [llama.cpp](https://github.com/ggerganov/llama.cpp) with its HTTP server enabled:

```bash
./server -m model.gguf --host 0.0.0.0 --port 8080
```

In Miyapad, set **Server** to `http://127.0.0.1:8080` and select **API: llama.cpp**.

### KoboldCpp

Run [KoboldCpp](https://github.com/LostRuins/koboldcpp) normally — it starts an API server by default.

In Miyapad, set **Server** to `http://127.0.0.1:5001` and select **API: KoboldCpp**.

### OpenAI-Compatible

For services like [TextGen](https://github.com/oobabooga/textgen) (ooba), [TabbyAPI](https://github.com/theroyallab/tabbyAPI), [Aphrodite Engine](https://github.com/dphnAI/aphrodite-engine), or any OpenAI API-compatible endpoint:

In Miyapad, set **Server** to the server's URL (e.g., `http://127.0.0.1:5000`), select **API: OpenAI Compatible**, and optionally enter an **API Key**.

For OpenAI's own API or Together AI, just enter their endpoint URL and your API key.

### DeepSeek

Select **API: DeepSeek**. The server URL is fixed to `https://api.deepseek.com` (read-only). You must enter a valid DeepSeek API key. Chat completions (`/v1/chat/completions`) is enabled by default, with FIM completions available via `/v1/beta/completions`.

### AI Horde

Select **API: AI Horde**. You can use it anonymously (no key needed) or enter your [AI Horde API key](https://aihorde.net) for priority access. See [[AI-Horde]] for details.

### General steps

1. Expand the **Parameters** section in the sidebar.
2. Set the **Server** field to your backend's URL and select the **API** type.
3. If your backend needs an API key, enter it in the **API Key** field (check the box to reveal it).
4. Select a model from the dropdown or type a model slug manually.

---

## Your First Generation

Let's walk through generating your first text.

1. **Open Miyapad** — you'll see the editor area with a default prompt already filled in. It contains example text with an `[INST]` / `[/INST]` template designed for instruction-tuned models like Mistral or Llama.

2. **Connect to a backend** (follow the steps above).

3. **Pick a model** — Select from the dropdown or check your provider's documentation for model slug.

4. **Adjust the prompt** — replace the default text with your own. For example:
   ```
   [INST] Write a haiku about a cat. [/INST]
   ```

5. **Click the Generate button** (the play icon in the toolbar, or press **Ctrl+Enter**). Text will stream into the editor token by token.

6. **Stop** — click the Stop button (or press **Ctrl+E**) to stop generation at any time.

7. **Undo** — if you don't like the result, press **Ctrl+Z** to remove the generated text and try again.

8. **Experiment** — tweak the **Temperature** slider (lower = more predictable, higher = more creative) and try different prompts.

---

## What's Next?

- [[Backends]] — Detailed setup for each supported AI backend
- [[Editor]] — All editor features: token highlighting, search & replace, prompts
- [[Generation]] — Every sampling parameter explained
- [[Chat-Mode]] — Using Miyapad as a chat interface
- [[Instruct-Templates]] — Managing prompt templates
- [[Sessions]] — Saving and organizing your work
- [[Themes]] — Customizing the look and feel
- [[Preferences]] — Settings reference
