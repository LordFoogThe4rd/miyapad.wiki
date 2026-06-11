# Connection Manager

The Connection Manager (modal title: **Connections**) lets you save named connection presets — endpoint URL, API type, API key, model, and per-API settings — and switch between them per-session. Each session remembers which connection preset it's using, so you can set it and forget it.

Open it by clicking **Manage Connections** in the sidebar's Parameters section (next to the connection preset dropdown).

---

## Managing Presets

The modal is split into two panels:

- **Left panel** — list of all saved presets with API type label beneath each name and an opacity dim for disabled entries
- **Right panel** — detail view for the selected preset with active/inactive status and controls

### Creating a Preset

1. Click **+ New** at the top of the left panel (new presets are named "New Connection #1", "#2", etc.).
2. A new preset appears with default values. Give it a name and configure the settings in the right panel.
3. Changes are saved automatically as you edit.

### Clone

Click the **Clone** button (copy icon) on any preset to create a deep copy. The clone gets a `(Copy)` suffix. This is useful for creating variations of an existing preset (e.g., same endpoint, different model).

### Enable / Disable

Click the **Enabled/Disabled** status button on the right panel to toggle a preset. Disabled presets are hidden from the sidebar quick-select dropdown but remain saved in the database. The currently active connection cannot be disabled.

### Delete

Click the trash icon to permanently delete a preset. A confirmation dialog appears before deletion, and the active connection cannot be deleted.

---

## Preset Settings

Each preset stores:

| Setting | What it does |
|---|---|
| **Name** | A label for the preset (shown in the sidebar dropdown) |
| **API Type** | Which backend to use (llama.cpp, KoboldCpp, OpenAI Compatible, DeepSeek, AI Horde) |
| **Endpoint** | The server URL. Read-only for DeepSeek and AI Horde (fixed to their service endpoints); for AI Horde the field is not shown at all |
| **API Key** | Authentication key (shown as password by default, toggle with the eye icon). Hidden for llama.cpp and KoboldCpp (these backends don't require a key) |
| **Model** | Model slug or name. A **Refresh List** button fetches available models — works for OpenAI Compatible (`/v1/models`), DeepSeek (`/models`), and AI Horde |

### API-Specific Options

Depending on the selected API type, additional settings appear:

**llama.cpp:**
- **Post Sampling Probs** — return token probabilities after full sampling chain

**OpenAI Compatible / DeepSeek:**
- **Strict API Mode** — strip non-standard fields from requests (useful for providers that reject unknown parameters)
- **Chat Completions API** — use `/v1/chat/completions` instead of `/v1/completions`

**KoboldCpp:**
- No additional options — the modal only shows the base fields (minus API key). The endpoint and model fields work the same as the generic defaults.

**AI Horde:**
- **Multi-Model Selection** — select one or more models via the built-in model browser with ETA, queue length, and worker count (includes a search/filter box)
- **Refresh List** — fetch the latest model list from the horde

---

## Using Presets in the Sidebar

Once you've created presets, they appear in the **Connection Preset** dropdown in the sidebar's Parameters section:

- **Custom (Inline Edit)** — the default option; uses whatever is currently entered in the Server/API/Key/Model fields
- Any enabled preset — selecting it immediately applies its endpoint, API type, key, model, and API-specific toggles

The sidebar also shows the name of the currently active preset (or "Custom" if none is selected).

When you switch sessions, Miyapad re-applies the connection preset that was selected for that session — you don't need to reconfigure anything.

> **Note:** When a preset is active (not "Custom"), the inline Server/API/Key/Model fields are hidden from the sidebar — all connection settings are managed through the preset instead.

---

## Persistence

Connection presets are stored in the same storage backend as your sessions:

| Mode | Storage |
|---|---|
| Standalone (no server) | IndexedDB (`Connections` store, database v4) |
| Backend server | SQLite (`connections` table, schema v4) |

---

## Related Pages

- [[Backends]] — All supported API types and their settings
- [[Sessions]] — Per-session connection binding
- [[Server-Features]] — Backend database schema for connections
