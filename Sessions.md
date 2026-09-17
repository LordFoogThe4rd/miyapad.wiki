# Sessions

A session is a container for everything in Miyapad — your prompt text, generated output, sampling settings, chat history, context entries (Memory, Author's Note, World Info), and more. Think of it as a saved workspace that you can switch between, organize, and carry around.

Open the **Sessions** modal by clicking **Manage Sessions** in the sidebar.

---

## Creating a Session

1. Open the Sessions modal and click **Create**.
2. An inline input appears at the top of the list. Type a name and press **Enter** (or click the checkmark button).
3. Miyapad switches to the new session immediately. It starts blank — default prompt, default settings.

Sessions are automatically saved as you work. There is no "save" button.

---

## Renaming a Session

Click the rename icon (pencil) on any session row. The name turns into an inline text input. Type the new name and press **Enter** or click the checkmark. Press **Escape** to cancel.

---

## Deleting a Session

Click the trash icon on a session row. A confirmation dialog appears:

> Are you sure you want to delete this session? This action can't be undone.

You cannot delete your last remaining session. If there is only one session, the trash icon's action is a no-op.

---

## Switching Between Sessions

### Sessions Modal

Open the modal, then click any row. The selected session is highlighted. The current session is marked with a background highlight.

### Quick Switcher (Ctrl+P)

Press **Ctrl+P** (or **Cmd+P** on macOS) to open the Quick Switcher overlay. Start typing a session name — results filter in real-time. Use the **Up/Down** arrow keys to navigate and **Enter** to switch. Press **Escape** to close.

Pinned sessions appear first in the Quick Switcher results, marked with a star icon.

### From the Title Bar

The current session name is shown in the browser tab title: `miyapad - <session name>`. The sidebar also shows the active session context.

---

## Pinning Sessions

Click the star icon (outline) on any session row to pin it. Pinned sessions float to the top of the list regardless of how you sort. Click the filled star to unpin.

Pinned sessions also appear first in the Quick Switcher.

---

## Tags

Tags are freeform labels you attach to a session to organize it by topic, status, or any category. Examples: `wip`, `archived`, `rp`, `writing`, `character: miku`.

### Adding Tags

Below the session name, click the muted tag text (or `+ add tags` if none exist). An inline input appears. Enter tags as a comma-separated list:

```
wip, rp, fantasy
```

Press **Enter** or click away (blur) to save. Press **Escape** to cancel.

Tags are normalized automatically:
- Trimmed of whitespace
- Lowercased
- Internal whitespace collapsed (multiple spaces become one)
- Duplicates removed

> **Note:** Avoid using `AND`, `OR`, or `NOT` as tag names — these are reserved for the filter query syntax and will produce unexpected results.

### Filtering by Tags

The **Tags** filter input sits in the Sessions modal toolbar between the name search and the sort dropdown. It uses a compact query language:

| Input | Meaning |
|---|---|
| `wip` | Has a tag exactly matching "wip" |
| `wip writing` | Has "wip" **AND** "writing" (AND is implicit) |
| `wip AND writing` | Same as above (explicit AND, same result) |
| `wip OR archived` | Has "wip" **OR** "archived" |
| `NOT archived` | Does **NOT** have "archived" |
| `wip*` | Has a tag starting with "wip" (wildcard) |
| `*ing` | Has a tag ending with "ing" |
| `wip* OR NOT *archived` | Starts with "wip" **OR** no tag ends with "archived" |
| `writing NOT wip` | Has "writing" **AND** does not have "wip" |

The name search and tag filter work together: a session must match **both** to appear in the list.

---

## Sorting

Choose from three sort modes in the **Sort By** dropdown:

- **Last Modified** (default) — most recently used sessions first
- **Created** — newest sessions first
- **Name** — alphabetical

Click the sort direction button (up/down arrow) next to the dropdown to toggle between ascending and descending order. The arrow rotates to show the current direction.

Pinned sessions always appear at the top of the list regardless of sort mode.

---

## Importing Sessions

Click **Import** in the Sessions modal toolbar. A file picker opens — select one or more `.json` session files. Sessions are imported in order of file modification time. Miyapad switches to the last imported session when the import finishes.

For the file format, see Export below.

---

## Exporting Sessions

### Export Current Session

Click **Export** in the toolbar. A `.json` file named after the current session (e.g. `My Story.json`) downloads to your computer. This file contains all session data — prompt, settings, context, everything.

### Export All Sessions

Click **Export All**. A confirmation dialog appears:

> **Note:** Exported sessions no longer include `endpoint` or `endpointAPIKey` fields — these credentials are stripped automatically to prevent accidental credential leaks.

> Warning: This can take a lot of time and space. Be patient if you proceed.

Each session is exported as a separate `.json` file, one download at a time.

### Export Prompt

From **Preferences** (gear icon in the editor toolbar, then the Editor tab), click the **Export Prompt** button. This saves only the current prompt text as a `.txt` file — no session metadata, just the raw text.

---

## Cloning a Session

Click **Clone** to create a duplicate of the current session. The clone is named `Cloned <original name>` (e.g. "Cloned My Story"). Miyapad switches to the clone immediately.

Cloning is useful for experimenting: try different settings or prompt edits on the clone without touching the original.

---

## Version History

Miyapad saves versions of a session as you work, so you can go back to an earlier draft hours or days later, long after undo has run out. It covers the edit you regret and the generation that ate half your prompt.

### What a Version Contains

A version holds the session's **prompt**, **Memory**, **Author's Note**, and **World Info**. It leaves out your settings, sampler values, connection details, API keys, the session name and its tags, so restoring one never changes any of those. The probability data behind generated tokens isn't saved either, which keeps versions small.

### When a Version Is Saved

You don't have to do anything. Miyapad saves one:

| Trigger | Listed as | When |
|---|---|---|
| Opening a session | **Opened** | Every time you switch to a session. If you closed the tab in the middle of writing, this catches that work before anything new goes over it |
| A pause after editing | **Edited** | A minute after you stop changing the prompt, memory, author's note, or world info. Switch away sooner and it's saved right then |
| A big deletion | **Before deletion** | You delete or replace at least 100 characters of the prompt at once (you can change the size) |
| Starting a generation | **Before generation** | Only if you turn it on. Off by default |
| Replacing with a version | **Before restore** | What's in the session now is saved before the older version goes over it |

If nothing has changed since the last version, no new one is saved. Each session keeps its 30 most recent versions and drops the older ones as new ones come in.

You can change all three of those numbers in **Preferences → Version History**.

### Browsing and Restoring

Open the Sessions modal and click **History**. Versions are listed newest first, with when it was saved, what prompted it, how many words it had, and the tail end of the text so you can tell one from another.

| Button | What it does |
|---|---|
| **Restore as new** | Makes a new session from that version, named `<session name> (<version timestamp>)`, and opens it. Your current session is left alone. |
| **Replace current** | Puts that version's prompt, memory, author's note, and world info into this session. What's there now is saved as a version first, so you can walk it back from the same list. |

Both buttons are greyed out while a generation is running.

Versions are stored with your sessions, in the browser or on the backend server if you use one, and they're compressed the same way. Deleting a session deletes its versions with it.

---

## Statistics

Open the Sessions modal and click **Statistics** to see what a session has added up to: how much the model wrote, how much you wrote, and how long generating took. The counters run for the life of the session, not for this sitting.

The modal has two halves. **This session** covers the one you have open, with its name, creation date, and last-modified date under the counters. **All sessions** adds the same counters across every session you have, with the session count.

| Counter | What it counts |
|---|---|
| **Generations** | Generations that produced at least one token. A run you cancel still counts if any tokens arrived |
| **Tokens generated** | Tokens streamed from the model |
| **Tokens per generation** | The average of the two above |
| **Average speed** | Tokens per second while streaming, so a slow queue or a long prompt shows up here |
| **Time spent generating** | Time the model spent streaming, not time you spent with the session open |
| **Characters you wrote** | Characters you typed or pasted into the prompt |
| **Characters generated** | Characters streamed from the model |
| **Written by the model** | Generated characters as a share of everything written |
| **Characters deleted** | Characters removed from the prompt, yours or the model's |

The session half also shows the current word and character count of the prompt, which are live numbers rather than counters.

Text that Miyapad inserts on your behalf is left out of **Characters you wrote**: template prefixes and suffixes, the `{predict}` and `{fill}` placeholders, search and replace, and the reformatting an instruct run does. What you type in the Instruct modal does count, both the instruction and any edits you make to its result before sending it back to the prompt.

### Resetting

Each half has its own button. **Reset** zeroes the open session's counters, **Reset all** zeroes every session's. Both ask first, and neither can be undone. The prompt itself, its versions, and everything else in the session are untouched.

---

## Server-Side Sessions

If you are using the Node.js backend, sessions are stored in SQLite (via IndexedDB on the client, synced to the server). All session operations work the same way — creating, renaming, deleting, tagging, pinning, and switching are identical whether you are using the standalone HTML file or the backend.

For more about the backend, see [[Server-Features]].

---

## Related Pages

- [[Editor]] — What goes into a session's prompt area
- [[Context]] — Memory, Author's Note, World Info stored per session
- [[Generation]] — Sampling parameters stored per session
- [[Server-Features]] — Backend database storage for sessions
- [[Keyboard-Shortcuts]] — Quick Switcher shortcut reference
