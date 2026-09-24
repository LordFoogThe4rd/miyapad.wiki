# Editor

The editor is the large text area in the center of the screen. It's where you write prompts, see the model's output, and interact with individual tokens. This page covers everything you can do with it.

---

## The Text Area

The editor is built on the **ProseMirror** engine, so it handles long documents, selection, and editing smoothly. You can:

- Type or paste prompt text
- Select, copy, cut, and paste normally
- Undo/redo your own edits and generations with **Ctrl+Z** / **Ctrl+Y**
- Resize the editor by dragging its left or right edge — the cursor changes to a resize icon when you're over the edge. The width is remembered across sessions

By default, the editor comes pre-filled with a sample prompt so you can start generating right away.

When you open a session, the cursor goes to the end of the prompt and the editor scrolls down to it, so a long prompt opens where you left off writing instead of at the top.

---

## Spell Check

Miyapad uses your browser's built-in spell checker. You'll see red underlines on misspelled words as you type.

To toggle it on or off:

1. Click the **gear icon** (⚙) at the top-left of the editor, or open **Preferences** from the sidebar.
2. Go to the **Editor** tab.
3. Toggle **Enable spell checking**.

---

## Font & Size

You can adjust how text looks in the editor:

- **Font size** — In **Preferences → Editor**, use the **Font size multiplier** slider (range 0.5–5). This scales all editor text proportionally.
- **Custom fonts** — See [[Themes]] for how to change the editor font family via custom CSS.

---

## Search & Replace

Click the **Search & Replace button** (magnifying glass icon) on the left edge of the editor, or press **Ctrl+F**.

The search & replace widget opens as a popup with these modes:

### Plaintext Mode

Search for exact text. Example:

- **Search:** `Miku`
- **Replace:** `Rin`
- Every occurrence of "Miku" becomes "Rin".

You can type `\n` in the replace field to insert a newline.

### RegEx Mode

Search using regular expressions. For example:

- **Search:** `(\w+) Miku`
- **Replace:** `$1 Rin`
- Replace all words followed by "Miku" with the same word followed by "Rin".

### Controls

- **Find Previous** / **Find Next** — cycle through matches (the current match is highlighted in the editor).
- **Replace All** — replaces every match at once. _Disabled during generation_.
- A match counter shows how many hits were found and your current position.

---

## Token Highlighting

When connected to a backend, the model's response is split into tokens. Tokens after generation are highlighted in the overlay above the text area to distinguish model output from user-written text.

### Highlight Modes

Configure this in **Preferences → Editor → Token highlight**:

| Mode | Behavior |
|---|---|
| **Show on editor hover** (default) | Highlight tokens appear when your mouse is inside the editor area |
| **Show on token hover** | Only the token under your cursor is highlighted |
| **Hide** | Token highlighting is turned off entirely |

### Color Modes

When highlighting is active, you can color tokens by their probability:

| Color Mode | What it shows |
|---|---|
| **Default** | Machine-generated tokens get a neutral background; user text is uncolored |
| **Color by probability** | Tokens are shaded from red (low probability — surprising to the model) through yellow to green (high probability — expected). A more confident model produces more green tokens |
| **Color by perplexity** | Same gradient, but normalized per-token so you can compare relative confidence within a single generation |

Tokens with a probability of 1 (utterly predictable) have no background color.

> **Note:** If you edit a token (type over or delete it), it becomes regular user text and loses its association with alternative tokens. The candidate token popup will no longer appear for that token.

## Token Probability Display

Hover over any generated token to see a popup showing alternative tokens the model considered, ranked by probability:

![Token Probability Display](https://raw.githubusercontent.com/LordFoogThe4rd/miyapad/master/docs/assets/probs.png)

### Display Modes

Configure in **Preferences → Editor → Token probability display**:

| Mode | How to trigger it |
|---|---|
| **Show on hover** | Hover over a token — the popup appears after a short delay |
| **Show on hover while holding CTRL** | Hold **Ctrl** and hover over a token |
| **Hide** | Disabled |

The popup automatically repositions itself if it would go off-screen.

> **Note:** The probabilities shown are computed clientside from the top tokens returned by the API. Most APIs only return a limited number (e.g. 20 tokens) *before* sampling, so the displayed distribution may not reflect the model's true probabilities — it's a snapshot of the top candidates before samplers like Temperature, Top P, and Min P are applied.

---

## Candidate Token Switching

Inside the probability popup, click any alternative token to replace the selected token and immediately regenerate the rest of the prompt from that point. The new completion uses the clicked token as its starting point.

> **Limitation:** This only works when there's no real user-typed text after the token you're editing. If you've typed additional instructions below the generated text, the switch is blocked.

Clicking a candidate token also scrolls the overlay to show the current token.

---

## Markdown Mode

Toggle **Markdown Mode** by clicking the split-window icon on the left edge of the editor. This switches the editor between two modes:

- **Source** (default): plain text, no styling.
- **Wysiwyg**: the same markdown, styled in place while you type. Headings, **bold**, *italics*, ~~strikethrough~~, blockquotes, lists, tables, horizontal rules, `inline code`, and links all get their formatting.

Useful for writing a formatted prompt and seeing it take shape without leaving the editor.

### Hidden Markers

Wysiwyg mode also hides the markup itself, the way a live preview does. It comes back when the caret reaches it, so you can still edit it:

| Markup | Comes back when |
|---|---|
| Line markers: `#`, `> `, `- `, the `---` of a rule | The caret is anywhere on that line |
| Inline markers: `**`, `*`, `~~`, backticks, a link's `[` and `](url)` | The caret is inside the text they wrap |

The innermost construct wins. Put the caret in the bold part of `# Heading **bold** tail` and the asterisks come back while the `#` stays hidden and the line stays heading-sized; move it to `tail` and that reverses.

The characters are only hidden, never removed. The document is still the markdown you typed, so offsets, undo, token highlighting, and the clipboard behave the same in both modes: copy a styled paragraph and you get markdown back.

Constructs outside the list above (code fences, images) lex normally but are left unstyled. Setext headings (a title with `=====` under it) keep their underline visible, because a line hidden in full can't be clicked or arrowed into to bring it back.

---

## Context Menu

Right-click (or **Ctrl+click** on desktop, two-finger tap on mobile) anywhere in the editor to open the context menu.

### Instruct Here

Surrounds the selected text with the current instruct template's prefix and suffix, then opens the **Instruct** modal. You can enter a custom instruction that will be applied to the selected text before generating.

For example, selecting text and choosing **Instruct Here...** lets you say "Translate to Japanese" — the model will only respond to that instruction within the selected region.

### Predict Here

Inserts a `{predict}` placeholder at the cursor position and starts generation right away. The model will generate text starting from that point, leaving any text after the cursor as a suffix. This is equivalent to typing `{predict}` manually and pressing **Ctrl+Enter**.

### Fill-In-The-Middle Here

Inserts a `{fill}` placeholder at the cursor position and starts generation. The model sees the text before the cursor as prefix and the text after the cursor as suffix, then fills the middle.

> **Requires a FIM template** to be configured in the active instruct template. If no FIM template is set, this option is grayed out.

### Insert...

A submenu with two options:

- **System Template** — inserts the current template's system prefix/suffix around the cursor or selection.
- **Instruct Template** — inserts the current template's instruction prefix/suffix. If the cursor isn't at the end of the text, a `{predict}` placeholder is appended after the suffix.

---

## Toolbar

Along the left edge of the editor, you'll find four icon buttons:

| Icon | Action |
|---|---|
| ⚙ | Open **Preferences** (same as the sidebar's settings button) |
| 🔍 | Open **Search & Replace** (Ctrl+F) |
| ⊞ | Toggle **Markdown Mode** (wysiwyg) |
| 📷 | Take a **styled screenshot** of the current selection (see [[Screenshots]]) |

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| **Ctrl+Enter** / **Shift+Enter** | Predict (generate) |
| **Escape** | Cancel generation |
| **Ctrl+Z** / **Shift+Z** | Undo — reverts your own edits or the last generation |
| **Ctrl+Y** / **Shift+Y** | Redo |
| **Ctrl+R** / **Shift+R** | Undo and predict (regenerate) |
| **Ctrl+F** / **Shift+F** | Open search & replace |
| **Ctrl+P** / **⌘+P** | Quick switcher |

For the full list, see [[Keyboard-Shortcuts]].
