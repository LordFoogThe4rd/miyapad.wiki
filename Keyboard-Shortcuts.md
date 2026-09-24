# Keyboard Shortcuts

This page lists every keyboard shortcut available in Miyapad.

## All Shortcuts

| Shortcut | Action | Context |
|---|---|---|
| **Ctrl+Enter** / **Shift+Enter** | Start generation (predict) | Global |
| **Escape** | Stop generation | Global |
| **Ctrl+R** / **Shift+R** | Undo last generation and restart from that point | Global |
| **Ctrl+Z** / **Shift+Z** | Undo last undo point (a generation boundary or one of your own edits) | Global |
| **Ctrl+Y** / **Shift+Y** / **Ctrl+Shift+Z** | Redo last undone change | Global |
| **Ctrl+E** / **Shift+E** | Stop text-to-speech playback | Global |
| **Ctrl+F** / **Shift+F** | Open Search & Replace widget | Global |
| **Ctrl+P** | Open session Quick Switcher | Global |
| **Cmd+P** | Open session Quick Switcher (macOS) | Global |
| | | |
| **Escape** | Close the window or widget on top (only that one, if several are open) | Modal / Widget |
| **Tab** / **Shift+Tab** | Move between the controls of the open window. Tab stays inside it until it closes | Modal |
| | | |
| **Ctrl+Enter** / **Shift+Enter** | Run instruction in Instruct modal | Instruct Modal |
| **Escape** | Cancel generation in Instruct modal | Instruct Modal |
| | | |
| **Arrow Up** / **Arrow Down** | Navigate search results in Quick Switcher | Quick Switcher |
| **Enter** | Switch to selected session in Quick Switcher | Quick Switcher |
| **Escape** | Close Quick Switcher | Quick Switcher |
| | | |
| **Enter** | Confirm session create / rename / tag edit / folder name | Sessions Modal |
| **Escape** | Cancel session create / rename / tag edit / folder name | Sessions Modal |
| **Arrow Down** (in the search box) | Move to the first session in the list | Sessions Modal |
| **Arrow Up** / **Arrow Down** | Move to the previous / next session | Sessions Modal |
| **Home** / **End** | Move to the first / last session | Sessions Modal |
| **Shift** + Arrow / Home / End | Pick out every session between where you started and where you land | Sessions Modal |
| **Enter** / **Space** | Open the focused session | Sessions Modal |
| Letters | Jump to the next session whose name starts with what you typed | Sessions Modal |
| **Ctrl+click** / **Cmd+click** | Pick a session out, or unpick it | Sessions Modal |
| **Shift+click** | Pick every session from the last one picked to this one | Sessions Modal |
| **Right-click** | Open the session's menu (Export, Clone, History, Statistics) | Sessions Modal |
| | | |
| **Right-click** / **Ctrl+click** | Open editor context menu (Instruct Here, Predict Here, FIM Here, Insert...) | Editor |
| | | |
| **Ctrl** (hold) | Show token probabilities on hover (when set to "Show on hover while holding CTRL") | Editor |

Rows are grouped by scope. Shortcuts in the **Global** section only fire when no modal or widget has focus. When a modal is open, its own shortcuts take priority.

Opening a window such as Sessions, Preferences, Memory or the Quick Switcher puts the keyboard focus inside it, and closing it puts the focus back where it was, so you can carry on typing in the prompt.

## Platform Notes

- **Ctrl+P** opens the Quick Switcher on Windows and Linux. On macOS, use **Cmd+P** instead.
- All other shortcuts use **Ctrl** on all platforms.
- The **Shift**-based variants (e.g. **Shift+Z** for undo, **Shift+Enter** for predict) are equivalent alternatives that work when one hand is on the mouse.

## Related Pages

- [[Editor]] -- Prompt editor, token highlighting, candidate tokens, search & replace
- [[Sessions]] -- Session management, Quick Switcher, using the session list from the keyboard
- [[Chat-Mode]] -- Chat conversation workflow
- [[TTS]] -- Text-to-speech configuration
- [[Preferences]] -- Editor, screenshot, and server settings
