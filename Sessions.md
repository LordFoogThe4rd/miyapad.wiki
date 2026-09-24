# Sessions

A session is a container for everything in Miyapad — your prompt text, generated output, sampling settings, chat history, context entries (Memory, Author's Note, World Info), and more. Think of it as a saved workspace that you can switch between, organize, and carry around.

Open the **Sessions** window by clicking **Manage Sessions** in the sidebar.

---

## The Sessions List

Each row shows, from left to right:

- A **star** to pin or unpin the session
- The session **name**, with its **tags** in smaller text underneath
- **Modified** and **Created**, written as "2 hours ago" or "yesterday". Hover a date to see the exact one
- Four buttons: **folder**, **rename**, **delete**, and **⋯** for more

The session you have open is shown in bold. If a name, folder name or tag is too long for its column, hover it to see all of it.

The toolbar above the list has **Create**, **Import**, **Export All**, **Statistics**, **Select all** and **Trash**. Between the toolbar and the list is a strip that shows the folder box, the selection bar or the drop zone when you need one of them, and a hint about ctrl-click and shift-click the rest of the time.

On narrow screens the Created column is hidden, and on phones the Modified column too.

### The ⋯ Menu

Click **⋯** on a row, or right-click the row, for:

| Item | What it does |
|---|---|
| **Select** / **Deselect** | Adds the session to the picked sessions or takes it out. Meant for touch screens, where there is no ctrl-click (see [Picking Several Sessions](#picking-several-sessions)) |
| **Export** | Saves that session as a `.json` file |
| **Clone** | Makes a copy of that session and opens it |
| **History** | Opens that session's [version history](#version-history) |
| **Statistics** | Opens that session's [statistics](#statistics) |

History and Statistics show the open session, so if you pick them from another row, miyapad opens that session first.

---

## Creating a Session

1. Open the Sessions window and click **Create**.
2. A text box appears at the top of the list, filled in with a numbered name such as `MiyaPad #12`. Type a name and press **Enter** (or click the checkmark button).
3. Miyapad switches to the new session immediately. It starts blank — default prompt, default settings.

If the list was filtered, creating a session clears the search and tag filters, so the new session isn't hidden.

Sessions are automatically saved as you work. There is no "save" button.

---

## Renaming a Session

Click the rename button (pencil) on any session row. The name turns into a text box. Type the new name and press **Enter** or click the checkmark. Press **Escape** to cancel.

---

## Deleting a Session and the Trash

Click the delete button (bin) on a session row. The session goes to the trash straight away, without asking, because you can get it back from there. Its content and version history are kept. If it was the open session, miyapad opens another one.

You cannot delete your last remaining session, so the delete button is greyed out when only one is left.

### Restoring or Deleting for Good

**Trash (N)** in the toolbar shows how many sessions are in the trash. Click it to see them, most recently deleted first, with their folder under the name and when they were deleted.

| Button | What it does |
|---|---|
| **Restore** (undo arrow) | Puts the session back in the list with its folder, tags and pin |
| **Delete for good** (bin) | Deletes the session and its version history |
| **Empty trash** | Deletes every session in the trash |
| **Back to sessions** | Returns to the list |

Deleting for good and emptying the trash ask first, and can't be undone. Nothing is deleted from the trash on its own: sessions stay there until you delete them.

Sessions in the trash don't appear in the Quick Switcher, aren't counted in **All sessions** statistics, and aren't included in **Export All**.

---

## Switching Between Sessions

### Sessions Window

Click a row to open that session. The Sessions window closes.

### Quick Switcher (Ctrl+P)

Press **Ctrl+P** (or **Cmd+P** on macOS) to open the Quick Switcher. Start typing a session name — results filter as you type. Use the **Up/Down** arrow keys to move and **Enter** to switch. Press **Escape** to close it; the cursor goes back to where it was, so you can carry on typing in the prompt.

Pinned sessions appear first in the Quick Switcher results, marked with a star icon.

### From the Title Bar

The current session name is shown in the browser tab title: `miyapad - <session name>`. The sidebar also shows the active session context.

---

## Using the List from the Keyboard

Opening the Sessions window puts the cursor in the search box. From there:

| Key | What it does |
|---|---|
| **Down** (in the search box) | Moves to the first session in the list |
| **Up** / **Down** | Moves to the previous or next session |
| **Home** / **End** | Moves to the first or last session |
| **Shift** + any of the above | Picks out every session from where you started to where you land, like shift-click |
| **Enter** or **Space** | Opens the session |
| Letters | Jumps to the next session whose name starts with what you typed. Type quickly to match more than one letter (`dr` for *Drafts*); type the same letter again to move on to the next name starting with it |
| **Tab** | Moves between sessions and the buttons on each row |

---

## Pinning Sessions

Click the star (outline) on any session row to pin it. Pinned sessions float to the top of the list regardless of how you sort. Click the filled star to unpin.

Pinned sessions also appear first in the Quick Switcher.

---

## Folders

Folders group sessions in the list. There is one level of folders: a folder can't hold another folder. A folder exists as long as at least one session is in it.

### Putting Sessions in Folders

| Do this | Result |
|---|---|
| Drag a session onto a session that isn't in a folder | Both go into a new folder called `New folder` (or `New folder 2`, and so on), and its name opens so you can type a better one |
| Drag a session onto a folder, or onto any session in a folder | The session joins that folder |
| Drag a session that is in a folder onto the box that appears above the list | The session leaves its folder |
| Click the folder button on a session row | A **Move to folder** box opens above the list, filled in with the session's current folder. Type a folder name and press **Enter**; leave it empty to take the session out of its folder |

The **Move to folder** box suggests the folders you already have. If what you type only differs from an existing folder in capitalisation, the session joins that folder instead of starting a second one, so `drafts` goes into *Drafts*.

Dragging doesn't work well on touch screens. Use the folder button there.

If you have picked several sessions, dragging one of them moves all of them, and the folder button on any of them moves them all too.

### Working with Folders

- **Collapse or expand** a folder by clicking its row. Miyapad remembers which folders you collapsed, in this browser.
- **Rename** a folder with its pencil button. Renaming it to another folder's name merges the two.
- **Remove** a folder with its × button. It asks first and tells you how many sessions are in it. The sessions are kept and taken out of the folder, including any that the search or tag filter is hiding.

A folder sits in the list where its first session would be. So a folder with a pinned session in it goes to the top with the pinned sessions, and when sorting by Modified, the folder you worked in last is on top. Inside a folder, sessions follow the same sort.

### Folders and Filters

The name search also matches folder names. While a search or tag filter is on, every folder with a match is shown open, its arrow is greyed out, and the number next to its name counts only the matching sessions.

---

## Picking Several Sessions

To do the same thing to several sessions at once, pick them out first:

- **Ctrl-click** (Cmd-click on macOS) a row to pick it or unpick it.
- **Shift-click** a row to pick every row from the last one you picked down (or up) to this one.
- **Select all** in the toolbar picks every session the list is showing.
- On a touch screen, use **Select** in a row's ⋯ menu.

Sessions inside a collapsed folder are left out of shift-click and Select all.

A bar above the list then says how many sessions you picked and gives you:

| Button | What it does |
|---|---|
| **Pin** / **Unpin** | Pins them all. It reads **Unpin** when every picked session is already pinned |
| **Export** | Saves each one as its own `.json` file |
| **Move to folder** | Opens the folder box for all of them |
| **Delete** | Moves them all to the trash |
| **Clear selection** | Unpicks them all |

If the search or tag filter hides some of the sessions you picked, the bar says so, for example "5 selected (3 hidden by filter)". The buttons act on those hidden ones too.

When a row is one of the picked sessions, its folder and delete buttons, and **Export** and **Clone** in its ⋯ menu, act on all the picked sessions. The menu shows how many, for example **Export (4)**. **History** is greyed out, because a version history belongs to one session.

---

## Tags

Tags are freeform labels you attach to a session to organize it by topic, status, or any category. Examples: `wip`, `archived`, `rp`, `writing`, `character: miku`.

### Adding Tags

Below the session name, click the muted tag text (or `+ add tags` if none exist). An inline input appears. Enter tags as a comma-separated list:

```
wip, rp, fantasy
```

Press **Enter** or click away to save. Press **Escape** to cancel.

While you type, the box suggests the tags your other sessions already use, most used first, so you don't end up with a misspelt second copy of one. Tags already in the box aren't suggested again.

Tags are normalized automatically:
- Trimmed of whitespace
- Lowercased
- Internal whitespace collapsed (multiple spaces become one)
- Duplicates removed

> **Note:** Avoid using `AND`, `OR`, or `NOT` as tag names — these are reserved for the filter query syntax and will produce unexpected results.

### Filtering by Tags

The **Tags** filter box sits in the Sessions toolbar next to the name search. It uses a compact query language:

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

The name search and tag filter work together: a session must match **both** to appear in the list. The name search also matches folder names. If nothing matches, the list says so.

---

## Sorting

Click the **Name**, **Modified** or **Created** column heading to sort the list by it. Click the same heading again to reverse the order. An arrow next to the heading shows which column the list is sorted by and in which direction.

A newly picked column starts with names from A to Z and dates from newest to oldest. The list opens sorted by Modified, newest first, and miyapad remembers your choice after that.

Names are sorted with numbers counted as numbers, so `MiyaPad #2` comes before `MiyaPad #10`.

Pinned sessions always appear at the top of the list, whatever the sort.

On narrow screens, where some columns are hidden, a **Sort By** box and a direction button appear in the toolbar instead.

---

## Importing Sessions

Click **Import** in the Sessions toolbar. A file picker opens, showing only `.json` files; select one or more session files. Sessions are imported in order of file modification time. Miyapad switches to the last imported session when the import finishes, and clears the search and tag filters so it isn't hidden.

If any file can't be read as a session, miyapad imports the rest and then lists the files it skipped.

For the file format, see Export below.

---

## Exporting Sessions

Exported sessions don't include the `endpoint` or `endpointAPIKey` fields. These credentials are stripped automatically so you don't share an API key by accident.

### Export One Session

Pick **Export** from a session's ⋯ menu (or right-click the row). A `.json` file named after the session (e.g. `My Story.json`) downloads to your computer. This file contains all session data — prompt, settings, context, everything.

To export several sessions, pick them out and click **Export** in the selection bar. Each one downloads as its own file.

### Export All Sessions

Click **Export All** in the toolbar. It asks first:

> Warning: This can take a lot of time and space. Be patient if you proceed.

Each session is exported as a separate `.json` file, one download at a time. Sessions in the trash are left out. This works whether or not you use the backend server.

### Export Prompt

From **Preferences** (gear icon in the editor toolbar, then the Editor tab), click the **Export Prompt** button. This saves only the current prompt text as a `.txt` file — no session metadata, just the raw text.

---

## Cloning a Session

Pick **Clone** from a session's ⋯ menu (or right-click the row) to create a duplicate of that session. The clone is named `Cloned <original name>` (e.g. "Cloned My Story"). Miyapad switches to the clone immediately.

If the row is one of several picked sessions, each of them is cloned, and miyapad opens the last clone.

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

In the Sessions window, pick **History** from a session's ⋯ menu (or right-click the row). If it isn't the open session, miyapad opens it first. Versions are listed newest first, with when it was saved, what prompted it, how many words it had, and the tail end of the text so you can tell one from another.

| Button | What it does |
|---|---|
| **Restore as new** | Makes a new session from that version, named `<session name> (<version timestamp>)`, and opens it. Your current session is left alone. |
| **Replace current** | Puts that version's prompt, memory, author's note, and world info into this session. What's there now is saved as a version first, so you can walk it back from the same list. |

Both buttons are greyed out while a generation is running.

Versions are stored with your sessions, in the browser or on the backend server if you use one, and they're compressed the same way. A session in the trash keeps its versions, and restoring it brings them back. Deleting it for good from the trash deletes its versions with it.

---

## Statistics

Click **Statistics** in the Sessions toolbar, or pick it from a session's ⋯ menu, to see what a session has added up to: how much the model wrote, how much you wrote, and how long generating took. The counters run for the life of the session, not for this sitting.

The modal has two halves. **This session** covers the one you have open, with its name, creation date, and last-modified date under the counters. **All sessions** adds the same counters across every session you have (except those in the trash), with the session count.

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

If you are using the Node.js backend, sessions are stored in SQLite (via IndexedDB on the client, synced to the server). All session operations work the same way — creating, renaming, deleting, tagging, pinning, folders, the trash and switching are identical whether you are using the standalone HTML file or the backend.

For more about the backend, see [[Server-Features]].

---

## Related Pages

- [[Editor]] — What goes into a session's prompt area
- [[Context]] — Memory, Author's Note, World Info stored per session
- [[Generation]] — Sampling parameters stored per session
- [[Server-Features]] — Backend database storage for sessions
- [[Keyboard-Shortcuts]] — Quick Switcher and session list keys
