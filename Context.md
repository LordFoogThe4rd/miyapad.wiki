Miyapad's **Persistent Context** features let you inject content into every generation without manually typing it. These tools live in the sidebar under **Persistent Context** — Memory, Author's Note, World Info, and the Context viewer.

---

## Memory

Memory is a text area that gets prepended to every prompt you send. Think of it as a permanent scratchpad — notes about the current scene, character details, plot points, anything you want the model to always have in context.

In the sidebar, the Memory textarea has the placeholder: *"Anything written here will be injected at the head of the prompt. Tokens here DO count towards the Context Limit."* A token counter appears when you've typed something.

Click the gear icon to open the Memory modal, which adds **Prefix** and **Suffix** fields (default placeholders `[INST]` and `[/INST]`). The prefix is prepended to your memory text, the suffix is appended. This lets you wrap the memory in instruct-template delimiters for proper formatting.

The modal description says: *"This text will be added at the very top of your context. Prefix and suffix will be attached at the beginning or end of your memory respectively. \\n for newlines in pre/suffix."*

To enable Memory, simply type into the textarea. To disable it, clear the text.

---

## Author's Note

Author's Note is a short block of text injected at a specific position near the end of the context, rather than at the top. It's used to direct the model's behavior mid-generation — for example, reminding it of a specific tone or instruction without putting it at the very start where it might get truncated.

The sidebar textarea placeholder reads: *"Anything written here will be injected N newlines from bottom into context."* (where N is the current depth setting). A token counter appears when you've typed something.

Click the gear icon to open the Author's Note modal, where you can set:

- **Prefix** — text prepended to the note (default placeholder `[INST]`)
- **Suffix** — text appended to the note (default placeholder `[/INST]`)
- **AN Injection Depth (0-N)** — how many newlines from the bottom of the context the note should be inserted. A depth of 0 places it at the very end; higher values push it further up.

The modal description says: *"This text will be injected N newlines from the bottom of your prompt."*

---

## World Info (Lorebook)

World Info is a collection of entries that are conditionally inserted when specific trigger words appear in the prompt. Each entry has **keys** (trigger words) and **content** (the text inserted when a key is found).

Open the World Info modal by clicking **Show World Info** in the sidebar.

### Adding Entries

Click **New Entry** to create a blank entry. Each entry has:

| Field | Description |
|---|---|
| **Entry Name** | A display label for the entry (not sent to the model). |
| **Comma Separated RegEx Keys** | One or more case-insensitive regular expressions. If any key matches text in the prompt range, the entry activates. Separate multiple keys with commas. |
| **Search Range (0 = disabled)** | How many tokens back into the context to scan for activation keys. Default placeholder is 2048. Set to 0 to disable the entry entirely. |
| **Text** | The content inserted into the context when this entry is active. |

### Key Matching and Activation

Keys are treated as **case-insensitive regular expressions**. When you generate, Miyapad scans the context (up to each entry's search range) for matches. If any key matches, the entry's text is included in the assembled context.

Invalid regex keys are caught and logged — they won't break the app.

### Entry Ordering and Priority

Entries are inserted in the order they appear in the list, at the top of the assembled context (before Memory text). Use the arrow buttons to reorder entries, and the **✕** button to delete an entry (with a confirmation prompt).

### Global Prefix/Suffix

The **Prefix/Suffix** section in the World Info modal lets you set text that wraps around all *active* World Info entries as a group (not individual entries). Default placeholders are `\n` for both.

### Import and Export

World Info supports JSON import and export, compatible with **SillyTavern**'s world info format:

- **Export** — Downloads a JSON file named `MiyaPad-WorldInfo-YYYY-MM-DD.json`. Each entry is exported with its keys, content, name, scan depth, and SillyTavern-compatible metadata fields.
- **Import** — Opens a file picker for a JSON file. If you already have existing entries, a dialog asks whether to **Delete and import** or **Append to existing**. The import handles mapping from SillyTavern's fields to Miyapad's entry format.

---

## Context View

Click **Show Context** in the sidebar to open the Context modal. This gives you a read of the fully assembled prompt that will be sent to the model, with all persistent context elements injected.

A table at the top shows the token breakdown:

| Component | Description |
|---|---|
| Memory | Token count of the Memory text (with prefix/suffix). |
| World Info | Token count of all active World Info entries (with prefix/suffix). |
| Author's Note | Token count of the Author's Note text (with prefix/suffix). |
| Prompt | Token count of the raw prompt text (editor content, computed as Total minus the three components above). |
| Total | Sum of all components. |

Below the table is an **editable textarea** showing the full assembled prompt. You can edit the text here and see live token counts update as you type (updated automatically after a short delay). Click **Reset Context** to restore the original assembled prompt.

---

## Advanced Context Ordering

Inside the Context modal, expand **Advanced Context Ordering** to control the order in which persistent context elements appear in the final prompt.

The template uses these placeholders:

| Placeholder | Replaced with |
|---|---|
| `{memPrefix}` | Memory prefix |
| `{memText}` | Memory text |
| `{memSuffix}` | Memory suffix |
| `{wiPrefix}` | World Info prefix |
| `{wiText}` | Active World Info entries (joined by newlines) |
| `{wiSuffix}` | World Info suffix |
| `{prompt}` | The prompt (with Author's Note injected) |

The default template is:

```
{memPrefix}{wiPrefix}{wiText}{wiSuffix}{memText}{memSuffix}{prompt}
```

Any text that is not a placeholder is inserted verbatim. You can rearrange the placeholders to control where Memory, World Info, and the prompt appear relative to each other. The template is per-session.

Empty lines are stripped automatically when the context is assembled.

---

## Related Pages

- [[Editor]] — The prompt editor, token highlighting, probability display
- [[Chat-Mode]] — Conversation structure and chat templates
- [[Generation]] — Sampling parameters and generation settings
- [[Instruct-Templates]] — Template delimiters and how they wrap prompt text
