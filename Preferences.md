# Preferences

The Preferences modal is where you tweak Miyapad's behavior and appearance — language, editor display, screenshots, session version history, and server-side tokenization. Open it by clicking the gear icon (top-left of the editor or from the sidebar).

Preferences has five tabs: **General**, **Editor**, **Screenshot**, **Version History**, and **Server** (Server only appears when connected to a Miyapad backend).

Some global settings (backends, sampling, themes, sessions) are managed from the sidebar instead. See the related pages at the bottom of this page for links.

---

## General Tab

### Language

| Setting | Type | Default | What it does |
|---|---|---|---|
| **Language** | Dropdown | (browser language or English) | Switches the UI language. Each language is shown in its own script (e.g. "English", "日本語"). The dropdown contains every registered locale — see [[Localization]] for how to add a new language, or to help translate. Your choice is remembered on next launch. |

---

## Editor Tab

### Display & Behavior

| Setting | Type | Default | What it does |
|---|---|---|---|
| **Font size multiplier** | Slider (0.5 to 5, step 0.01) | 1.0 | Scales all editor text proportionally. Multiplies the base font size set by the current theme. |
| **Enable spell checking** | Checkbox | Off | Toggles your browser's built-in spell checker in the editor. |
| **Attach sidebar** | Checkbox | Off | When on, the sidebar is centered alongside the editor instead of floating at the far right. Only noticeable on wide screens. |
| **Preserve cursor position after prediction (disabled in Chat Mode)** | Checkbox | On | Keeps the editor scrolled to where your cursor was after generation finishes. Turn it off if you want the view to jump back to the start of the output. |

### Token Highlight & Probability

| Setting | Type | Default | What it does |
|---|---|---|---|
| **Token highlight** | Dropdown | Show on editor hover | Controls when generated token boundaries are visible in the overlay above the editor. Options: **Show on editor hover** (highlights appear when your mouse is in the editor), **Show on token hover** (only the token under the cursor), **Hide** (turns off token highlighting entirely). |
| **Token highlight color** | Dropdown | Default | How highlighted tokens are colored. Only shown when token highlight is not set to Hide. Options: **Default** (neutral background for machine tokens), **Color by probability** (red-to-green gradient), **Color by perplexity** (same gradient, normalized per token). |
| **Token probability display** | Dropdown | Show on hover | When the candidate-token popup appears. Only shown when token highlight is not set to Hide. Options: **Show on hover** (popup after a short delay), **Show on hover while holding CTRL**, **Hide**. |

For more on token highlighting and probability display, see [[Editor]].

### Text-to-Speech

| Setting | Type | Default | What it does |
|---|---|---|---|
| **Enable Text-to-Speech** | Checkbox | Off | Turns on speech synthesis. Grayed out if your browser doesn't support the Web Speech API. |
| **Voice** | Dropdown | (first in list) | Selects which system voice to use for speech output. |
| **Speak User Inputs** | Checkbox | On | When on, your typed prompt text is also spoken aloud. |
| **Max User Input Length** | Slider (1 to 400) | 50 | How many words of your prompt to speak. Only the last N words are read, so long prompts don't cause unhelpful TTS. |
| **TTS Pitch** | Slider (0 to 2, step 0.1) | 1 | How high or low the voice sounds. |
| **TTS Rate** | Slider (0.1 to 10, step 0.1) | 1 | How fast the voice speaks. |
| **TTS Volume** | Slider (0 to 2, step 0.1) | 1 | How loud the voice is. |

For full details on TTS behavior (chunking, special token filtering, stop shortcut), see [[TTS]].

### Utility Buttons

These buttons appear at the bottom of the Editor tab:

| Button | What it does |
|---|---|
| **Export Full DB** | Downloads your entire local database (sessions, templates, themes) as a JSON file. Only available when not connected to a Miyapad backend. |
| **Import Full DB** | Opens a file picker to restore a previously exported database. Replaces your current data. Only available when not connected to a Miyapad backend. |
| **Export prompt to plaintext** | Downloads the current editor content as a plain `.txt` file. |

---

## Screenshot Tab

All options for styling quote-image captures of your prompt text.

### Content Toggles

| Setting | Type | Default | What it does |
|---|---|---|---|
| **Include Session Name** | Checkbox | On | Shows "AN EXCERPT FROM" followed by the current session name at the top of the screenshot. |
| **Include Date** | Checkbox | On | Shows today's date below the session name. |

### Background

| Setting | Type | Default | What it does |
|---|---|---|---|
| **Background Image URL** | Text input | (empty) | URL of an image to use as the screenshot background. If set, it covers the full container and takes priority over the background color. |
| **Background Color** | Color picker | `#121212` | Solid background color used when no background image is set, or as the base layer behind a transparent image. |

### Fonts

| Setting | Type | Default | What it does |
|---|---|---|---|
| **Story Text Font** | Text input | `Open Sans` | Font family for the main body text (the prompt/response text). |
| **General Text Font** | Text input | `Open Sans` | Font family for header, footer, and UI text outside the body. |
| **Font Weight** | Number input | `400` | Numeric font weight for body text (e.g., `400` for normal, `700` for bold). |
| **Font Size (px)** | Number input | 18 | Font size of the body text in pixels. |
| **Line Height (px)** | Number input | 28 | Line height of the body text in pixels. |

### Colors

| Setting | Type | Default | What it does |
|---|---|---|---|
| **General Text Color** | Color picker | `#c0c0c0` | Color of user-written text and the legend's "User" box. |
| **AI Text Color** | Color picker | `#eac055` | Color of model-generated text, the "AN EXCERPT FROM" label, the session title, the model name, and the legend's "AI" box. |

### Avatar

| Setting | Type | Default | What it does |
|---|---|---|---|
| **Model Avatar URL (square preferred)** | Text input | (empty) | URL of an image to display in the footer next to the model name. If empty, a blank placeholder circle is shown instead. |

For the full workflow and tips on capturing screenshots, see [[Screenshots]].

---

## Version History Tab

How often Miyapad saves versions of a session, and how many it keeps. See [[Sessions]] for browsing and restoring them.

| Setting | Type | Default | What it does |
|---|---|---|---|
| **Versions kept per session** | Number input (min 1) | 30 | How many versions each session holds on to. The oldest ones go as new ones come in. Lower this and the extras go the next time that session is versioned. |
| **Version before deleting (characters)** | Number input (min 1) | 100 | Delete or replace at least this many characters of the prompt at once and Miyapad saves the text first. |
| **Save a version before each generation** | Checkbox | Off | Saves a version every time you generate, on top of the ones Miyapad already saves on its own. |

---

## Server Tab

This tab only appears when connected to a Miyapad backend (the backend must be running and the connection established).

### Server-Side Tokenization

Server-side tokenization performs token counting on the backend instead of in the browser. This is useful when the backend doesn't provide a tokenize endpoint.

| Setting | Type | Default | What it does |
|---|---|---|---|
| **Use server-side tokenization** | Checkbox | Off | When on, all token counts (context, memory, etc.) are calculated by the server instead of the browser. |
| **Tokenizer model** | Dropdown | (none) | Selects which tokenizer to use from the available models on the server. |

When server-side tokenization is enabled and a tokenizer model is selected, the server handles tokenization requests using the corresponding `tokenizer.json` file. A **Refresh** button next to the dropdown reloads the list of available tokenizers from the server.

**To add a tokenizer to the server:** place a `tokenizer.json` file in `server/tokenizers/<model-name>/` on the Miyapad server.

For more on server features, see [[Server-Features]].

---

## Related Pages

- [[Localization]] — Adding or contributing a UI language
- [[Editor]] — Using the editor, token highlighting, probability display
- [[Themes]] — Changing fonts, colors, and CSS themes
- [[Screenshots]] — How to capture and use styled screenshots
- [[TTS]] — Text-to-speech detailed behavior
- [[Server-Features]] — Backend-only features including server-side tokenization
- [[Keyboard-Shortcuts]] — Full list of keyboard shortcuts
