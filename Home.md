# Welcome to Miyapad

Miyapad is a web-based AI text generation interface. Think of it as a feature-rich frontend for talking to large language models (LLMs) — you write prompts, tweak settings, and the model generates text for you. It runs entirely in your browser as a single HTML file (no install needed) and can optionally connect to a Node.js backend for extra features.

Miyapad supports **llama.cpp**, **KoboldCpp**, **OpenAI-compatible APIs**, **AI Horde**, and **DeepSeek**. It can be used as a standalone HTML page just by opening it in your browser, served over a local network, or hosted on a server.

## Quick Start

1. **Open it online** at [lordfoogthe4rd.github.io/miyapad](https://lordfoogthe4rd.github.io/miyapad/), **download** the latest `miyapad.html` from the [Releases page](https://github.com/LordFoogThe4rd/miyapad/releases/latest), or grab the **standalone distribution** (`miyapad-<platform>-x64.{tar.gz,zip}`) for an unzip-and-run server with no Node.js install needed.
2. **Connect to a backend** — enter your server URL (e.g., `http://127.0.0.1:3000`) in the sidebar and select your API type (llama.cpp, KoboldCpp, OpenAI, DeepSeek, or AI Horde).
3. **Type a prompt** in the editor and click **Predict** (or press **Ctrl+Enter**).
4. **Edit and retry** — undo/redo predictions, tweak sampling settings, switch between sessions, all without losing your work.

For step-by-step installation and configuration, see [[Getting-Started]].

## Wiki Pages

| Page | What You'll Find |
|---|---|
| [[Getting-Started]] | Installing Miyapad (standalone vs backend), connecting to an LLM server, doing your first generation |
| [[Backends]] | All supported backends — llama.cpp, KoboldCpp, OpenAI-compatible, AI Horde, DeepSeek. URL setup, API keys, model selection, proxy, mixed content warnings |
| [[Connection-Manager]] | Save named connection presets (endpoint, API type, key, model) and switch between them per-session. Create, clone, enable/disable presets with model browser and API-specific settings |
| [[Editor]] | The prompt editor: token highlighting, probability display, candidate token switching, search & replace, wysiwyg markdown mode, font/size settings, spell check, and the right-click context menu (Instruct Here / Predict Here / FIM Here) |
| [[Generation]] | Every sampling parameter explained in plain language — Temperature, Top K, Top P, Min P, Typical P, TFS Z, Repetition/Presence/Frequency Penalty, Mirostat, XTC, DRY, Banned Strings, Seed, Max Tokens, Max Context, Grammar, Logit Bias, Ignore EOS, Strict API Mode — plus named sampler presets with SillyTavern/NovelAI import |
| [[Chat-Mode]] | Chat vs completion mode, the Chat Completions API, conversation workflow, how to apply a chat template to existing text |
| [[Instruct-Templates]] | What instruct templates are, the built-in list (Alpaca, ChatML, Llama 3, Mistral, etc.), creating/editing/renaming/deleting templates, FIM (Fill-in-the-Middle) templates, import/export, restoring defaults |
| [[Context]] | Persistent context features — Memory, Author's Note, World Info (Lorebook). Adding entries, activation keys, search range, import/export (SillyTavern), context view modal, context ordering template, context playground |
| [[Sessions]] | Working with sessions: creating, renaming, the trash, the Quick Switcher (Ctrl+P), folders, acting on several sessions at once, using the list from the keyboard, pinning, tags (with AND/OR/NOT operators and wildcards), sorting by column, import/export, cloning, exporting prompts, saved versions you can restore, per-session statistics |
| [[Themes]] | Built-in themes (Serif Dark, Monospace Dark, NockoffAI, E-Reader), the theme manager (rename/duplicate/create/delete), custom CSS, import/export, font selection, font size, view transition animations, sidebar attachment |
| [[TTS]] | Text-to-speech: enabling/disabling, voice selection, pitch/rate/volume, speaking user inputs, intelligent chunking, filtering special tokens, stop shortcut (Ctrl+E) |
| [[Screenshots]] | Styled quote screenshots — how to capture, the preview window with copy and download, all customization options (background image/color, fonts, avatar, metadata toggles) |
| [[AI-Horde]] | Connecting to the AI Horde crowdsourced GPU network, model browser with ETA/queue/worker stats, multi-model selection, anonymous usage, API keys |
| [[Preferences]] | The Settings modal — General tab (language), Editor tab (font size, spell check, sidebar, token display), Screenshot tab (background, fonts, colors), Version History tab (how many versions to keep, when to save one), Server tab (server-side tokenization) |
| [[Server-Features]] | Features only available with the Node.js backend — SQLite storage, Zstd compression, database maintenance (vacuum/zstd maintenance), auto-backup to 7-Zip archives, server-side tokenization |
| [[Updater]] | Checking for updates, version info, and upgrade scripts for server distributions |
| [[Keyboard-Shortcuts]] | Complete reference table of all keyboard shortcuts |

## Related Pages

- [[Backends]] → [[AI-Horde]], [[Generation]]
- [[Editor]] → [[Chat-Mode]], [[Instruct-Templates]]
- [[Server-Features]] → [[Updater]] → [[Preferences]]
- [[Context]] → [[Sessions]]
