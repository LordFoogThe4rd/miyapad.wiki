# Server Features

These features are only available when running the Node.js backend server. If you're using the standalone HTML file (opened directly in your browser), none of this applies — your data is stored in IndexedDB instead.

When you run the backend server, you get persistent SQLite storage, transparent Zstandard compression, automatic backups, and server-side tokenization. These features work automatically in the background or through the **Preferences > Server** tab and the **Database Tools** section in the sidebar.

---

## SQLite Storage

The server stores all your sessions, templates, and themes in a single SQLite database file (`web-session-storage.db` by default).

| Data | Stored in |
|---|---|
| Sessions | `sessions` table |
| Templates | `templates` table |
| Themes | `themes` table |
| Connection presets | `connections` table |
| Sampler presets | `samplerpresets` table |
| Session version history | `sessionhistory` table |
| Session names and metadata | `names` table |

The database schema is version 4. The `connections`, `samplerpresets`, and `sessionhistory` tables use the same zstd compression pattern as the other data tables, with column names `connection_data`, `sampler_preset_data`, and `history_data`. `sessionhistory` is created at every start instead of in a schema migration, so existing databases get it without a version bump.

The database file path can be changed with `--storagePath` or the `MIYAPAD_STORAGE_PATH` environment variable.

---

## Standalone Distribution

When using the standalone distribution (unzip-and-run), the server resolves all paths relative to the Node.js binary:
- **Frontend assets** (`dist/`) — resolved from the binary location
- **Tokenizers** (`tokenizers/`) — looked up next to the binary first (see tokenizer section)
- **sqlite-zstd extension** (`libsqlite_zstd.*`) — bundled in the distribution and resolved relative to the binary

See [[Getting-Started]] for download and setup instructions.

---

## Zstd Compression

The server uses the `sqlite-zstd` extension to apply transparent Zstandard compression to the `session_data`, `template_data`, `theme_data`, `connection_data`, `sampler_preset_data`, and `history_data` columns. Compression is enabled automatically when you start the server for the first time — you don't need to configure anything.

A new database is set up at compression level 9. Saving doesn't wait on the compression: new rows are written uncompressed and compressed later by [zstd maintenance](#zstd-maintenance), which by default runs when the server shuts down. Level 9 stores sessions about 10% smaller than level 3, which databases created before v2.9.0 use. Those keep their level; nothing converts them.

You can adjust compression settings from the **Database Tools** section in the sidebar (visible only when connected to the Miyapad backend server):

| Setting | What it does |
|---|---|
| **Compression Level** | Speed vs. compression ratio (1–22). Higher levels store less but make maintenance take longer. Level 22 gives maximum compression but is very slow. The box shows the level your tables currently use. |
| **Samples Ratio** | Percentage of records sampled to train the compression dictionary (1–100). Higher values can improve compression but may cause errors on small databases. |
| **Enable** | Activates transparent compression with your chosen settings (only shown if compression isn't already active). |
| **Update** | Applies the level and samples ratio in the boxes to every compressed table. It only changes how rows are compressed from then on; rows already compressed keep their level. |

To view the current compression configuration for each table, including the level it uses, click **Show Configs**.

---

## Database Maintenance

The server provides several tools to maintain your database, all accessible from the **Database Tools** section in the sidebar (visible only when connected to the Miyapad backend server).

### VACUUM

Click the **VACUUM** button to reclaim unused space. This rebuilds the database file from scratch, discarding deleted records and compacting the storage. A confirmation dialog appears before running.

### Zstd Maintenance

Zstandard compression uses per-table dictionaries that benefit from periodic retraining. The server calls `zstd_incremental_maintenance()` which retrains dictionaries on recently modified data. You can trigger it manually with the **Run Full** or **Run Single** buttons, or set up the **Maintenance Scheduler** to run automatically.

#### Manual Maintenance

| Button | What it does |
|---|---|
| **Run Full** | Trains compression dictionaries on all table data with full database load. Calls `zstd_incremental_maintenance(NULL, 1)`. |
| **Run Single** | Trains on a single 30-second cycle with reduced load. Calls `zstd_incremental_maintenance(30, 0.1)`. |

#### Maintenance Scheduler

The scheduler lets you automate maintenance with configurable duration, CPU load, and trigger timing.

| Setting | Type | Default | What it does |
|---|---|---|---|
| **Duration (sec)** | Number input | `5` | How long each maintenance cycle should run (`null` = unlimited / until idle). |
| **DB Load** | Slider (0.0–1.0, step 0.1) | `0.5` | CPU load target forwarded to `zstd_incremental_maintenance`. Lower values reduce interference with other processes. |
| **Maintenance Mode** | Dropdown | `shutdown` | When maintenance runs: **interval** — runs every N seconds on a loop; **startup** — runs once when the server starts; **shutdown** — runs once when the server stops. |
| **Interval (sec)** | Number input | `60` | Only shown when mode is **interval**. How often to repeat maintenance. |
| **WAL Enabled** | Checkbox | Off | Toggles the database to WAL (Write-Ahead Logging) mode. WAL allows concurrent reads during writes, which can improve performance. Requires a reconnect to take effect. |

Changes to Duration, DB Load, and Mode/Interval/WAL are saved to the server automatically as you interact (with a short debounce). No save button needed.

---

## Auto-Backup

The server can automatically create periodic backups of the SQLite database. Backups are created using SQLite's `VACUUM INTO` command, which produces a clean, compacted copy without taking the server offline.

**How backups work:**

- Backups run at a configurable interval (every 30 minutes by default).
- If the database hasn't changed since the last backup, the backup is skipped.
- The database is checked for integrity first. If the check fails, the backup is skipped so the last good copy isn't rotated out by a broken one.
- Each backup is a **7-Zip archive** named `web-session-storage.db.<YYYYMMDDHHmmss>.backup.7z`, holding the vacuumed database as a single LZMA2-compressed entry. It is roughly a quarter the size of the gzip files earlier versions wrote.
- Old backups beyond the configured keep count are automatically removed. Rotation covers the older `.gz` backups too, so they age out on their own after an upgrade.

The 7-Zip binary ships with the server, so there is nothing to install on the host. To use a different one, point `MIYAPAD_7Z_PATH` at it.

To read a backup, unpack it with any 7-Zip-capable tool (`7z x <file>.backup.7z`, or p7zip on Linux). The single entry inside is the database itself, named `web-session-storage.db.<YYYYMMDDHHmmss>.backup`, and SQLite opens it as it is.

**Controlling backups (CLI flags):**

| Flag/Env Variable | Default | What it does |
|---|---|---|
| `--noBackup` / `MIYAPAD_NO_BACKUP` | off | Disable automatic backups entirely |
| `--backupInterval` / `MIYAPAD_BACKUP_INTERVAL` | 30 | Minutes between backups |
| `--backupKeep` / `MIYAPAD_BACKUP_KEEP` | 10 | Number of backups to keep |
| `--backupDir` / `MIYAPAD_BACKUP_DIR` | `./backups` | Directory to store backup files |
| `MIYAPAD_7Z_PATH` (env only) | bundled binary | Path to the 7-Zip executable used for compression |

Example — keep 20 backups, check every hour:
```bash
tsx server.ts --backupInterval 60 --backupKeep 20
```

---

## Server-Side Tokenization

By default, Miyapad estimates token counts in the browser using a rough character-based heuristic if the backend doesn't provide a tokenize endpoint. When the server is running, you can enable **server-side tokenization** to get accurate token counts using a real HuggingFace tokenizer loaded on the server.

### How to enable it

1. Open **Preferences** (gear icon top right of editor).
2. Switch to the **Server** tab.
3. Check **Use server-side tokenization**.
4. Select a tokenizer model from the dropdown (the server scans `server/tokenizers/` for available tokenizers).
5. Click the refresh button to rescan the tokenizers directory.

The status line below the dropdown shows which tokenizer is loaded, or an error message if loading failed. The selected tokenizer is saved and restored automatically when the server restarts.

### What it affects

When enabled, all of the following use the server tokenizer instead of the browser estimator:

- Token count shown in the sidebar
- Token counters in the **Context** modal (Memory, Author's Note, World Info)
- Tokenization and color highlighting in the editor
- Token ID lookups in the **Logit Bias** modal

### Adding your own tokenizers

To add a new tokenizer:

1. Create a subdirectory under the tokenizers directory:
   - Source install: `server/tokenizers/<name>/`
   - Standalone distribution: `tokenizers/<name>/` (next to the Node binary)
2. Place a `tokenizer.json` file (HuggingFace format) inside it.
3. Click the refresh button in the Preferences > Server tab — the new tokenizer appears in the dropdown.

No server restart is needed if the directory was created before the first scan.

### Tokenizer directory resolution

The server looks for tokenizers in the following order:
1. Alongside the Node.js binary (`tokenizers/` next to `node`/`node.exe`) — used in standalone distribution mode
2. The current working directory (`./tokenizers/`)
3. The source layout directory (`server/tokenizers/`)

This means the standalone distribution loads tokenizers from its own `tokenizers/` folder, while source-based installs use `server/tokenizers/` as before.

Server-side tokenization requires the `@huggingface/tokenizers` npm package (installed with `npm install` in the `server/` directory; pre-packaged in the standalone distribution).

---

## Proxy

The server automatically proxies all API calls to your LLM backend. When Miyapad detects it's running on the server endpoint, it sends requests through the server rather than directly from the browser. This avoids CORS issues and keeps your API keys secure.

There is also a **`/proxy-image`** endpoint for fetching external images (used for screenshot backgrounds and model avatars). Both proxies block requests to private network addresses as a security measure.

No extra configuration is needed — the proxy is automatic.

---

## Related Pages

- [[Getting-Started]] — Installing and running the backend server
- [[Backends]] — Supported AI backends and proxy behavior
- [[Connection-Manager]] — Connection presets stored in the database
- [[Preferences]] — The Server tab in Preferences
- [[Keyboard-Shortcuts]] — Keyboard shortcuts reference
