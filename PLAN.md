# Miyapad Wiki — Page Plan

**Goal:** User-friendly documentation of all features, as opposed to `docs/` (which is for developers).

**Tone:** Plain English, tutorial-style, example-driven. No implementation details. "What this does" and "How to use it."

---

## Pages

| Page | Content |
|---|---|
| **Home** | Welcome, what is Miyapad, quick links to all pages, quick-start summary |
| **Getting-Started** | Installation (standalone HTML vs backend server), connecting to a backend, first generation |
| **Backends** | Supported backends (llama.cpp, KoboldCpp, OpenAI-compatible, AI Horde), URL config, API keys, model selection, proxy, mixed content warning |
| **Editor** | Prompt editor text area, token highlighting & probability display, candidate token switching, search & replace, prompt preview, font/size settings, spell check, context menu (Instruct Here / Predict Here / FIM Here) |
| **Generation** | All sampling parameters explained in plain language — Temperature, Top K, Top P, Min P, Typical P, TFS Z, Repetition/Presence/Frequency Penalty, Mirostat, XTC, DRY, Banned Strings, Seed, Max Tokens, Max Context, Grammar, Logit Bias, Ignore EOS, Strict API Mode |
| **Chat-Mode** | Chat vs completion mode, Chat Completions API, conversation workflow, Apply Chat Template |
| **Instruct-Templates** | What templates are, built-in list, creating/editing/renaming/deleting, FIM templates, import/export, re-add defaults |
| **Context** | Memory, Author's Note, World Info (Lorebook) — how persistent context works, adding entries, activation keys, search range, import/export (SillyTavern), context view modal, context ordering template, context playground |
| **Sessions** | Creating, renaming, deleting, quick switcher (Ctrl+P), pinning, tags (AND/OR/NOT/wildcards), sorting, import/export, clone, prompt export |
| **Themes** | Built-in themes, theme manager (rename/duplicate/create/delete), custom CSS, import/export, font selection, font size, view transition animation, sidebar attachment, markdown preview |
| **TTS** | Enable/disable, voice selection, pitch/rate/volume, speak inputs, intelligent chunking, filter special tokens, stop shortcut (Ctrl+E) |
| **Screenshots** | Styled quote screenshots, how to capture, all customization options (background image/color, fonts, avatar, etc.) |
| **AI-Horde** | Connecting to AI Horde, model browser with ETA/queue/worker stats, multi-model selection, anonymous usage, API key |
| **Preferences** | Settings modal — Editor tab, Screenshot tab, Server tab (server-side tokenization) |
| **Server-Features** | Only if using Node.js backend — SQLite storage, Zstd compression, database maintenance (vacuum/compression), auto-backup, server-side tokenization |
| **Keyboard-Shortcuts** | Full reference table of all keyboard shortcuts |

---

## Navigation Design

- **Home.md** acts as table of contents with a brief description and link to each page.
- Related pages link to each other (e.g., Backends → AI Horde, Editor → Chat Mode).
- Use GitHub wiki's native sidebar (`_Sidebar.md`) for persistent navigation.

---

## Implementation Order

1. Home.md (table of contents)
2. Getting-Started.md
3. Backends.md
4. Editor.md
5. Generation.md
6. Chat-Mode.md
7. Instruct-Templates.md
8. Context.md
9. Sessions.md
10. Themes.md
11. TTS.md
12. Screenshots.md
13. AI-Horde.md
14. Preferences.md
15. Server-Features.md
16. Keyboard-Shortcuts.md
