# Keyboard Shortcuts

This page lists every keyboard shortcut available in Miyapad.

## All Shortcuts

| Shortcut | Action | Context |
|---|---|---|
| **Ctrl+Enter** / **Shift+Enter** | Start generation (predict) | Global |
| **Escape** | Stop generation / Dismiss prompt preview | Global |
| **Tab** | Accept entire prompt preview | Global |
| **Ctrl+Right Arrow** | Accept prompt preview one word at a time | Global |
| **Ctrl+R** / **Shift+R** | Undo last generation and restart from that point | Global |
| **Ctrl+Z** / **Shift+Z** | Undo last undo point (generation boundary) | Global |
| **Ctrl+Y** / **Shift+Y** / **Ctrl+Shift+Z** | Redo last undone generation | Global |
| **Ctrl+E** / **Shift+E** | Stop text-to-speech playback | Global |
| **Ctrl+F** / **Shift+F** | Open Search & Replace widget | Global |
| **Ctrl+P** | Open session Quick Switcher | Global |
| **Cmd+P** | Open session Quick Switcher (macOS) | Global |
| | | |
| **Escape** | Close active modal or widget | Modal / Widget |
| | | |
| **Ctrl+Enter** / **Shift+Enter** | Run instruction in Instruct modal | Instruct Modal |
| **Escape** | Cancel generation in Instruct modal | Instruct Modal |
| | | |
| **Arrow Up** / **Arrow Down** | Navigate search results in Quick Switcher | Quick Switcher |
| **Enter** | Switch to selected session in Quick Switcher | Quick Switcher |
| **Escape** | Close Quick Switcher | Quick Switcher |
| | | |
| **Enter** | Confirm session create / rename / tag edit | Sessions Modal |
| **Escape** | Cancel session create / rename / tag edit | Sessions Modal |
| | | |
| **Right-click** / **Ctrl+click** | Open editor context menu (Instruct Here, Predict Here, FIM Here, Insert...) | Editor |
| | | |
| **Ctrl** (hold) | Show token probabilities on hover (when set to "Show on hover while holding CTRL") | Editor |

Rows are grouped by scope. Shortcuts in the **Global** section only fire when no modal or widget has focus. When a modal is open, its own shortcuts take priority.

## Platform Notes

- **Ctrl+P** opens the Quick Switcher on Windows and Linux. On macOS, use **Cmd+P** instead.
- All other shortcuts use **Ctrl** on all platforms.
- The **Shift**-based variants (e.g. **Shift+Z** for undo, **Shift+Enter** for predict) are equivalent alternatives that work when one hand is on the mouse.

## Related Pages

- [[Editor]] -- Prompt editor, token highlighting, candidate tokens, search & replace
- [[Sessions]] -- Session management, Quick Switcher
- [[Chat-Mode]] -- Chat conversation workflow
- [[TTS]] -- Text-to-speech configuration
- [[Preferences]] -- Editor, screenshot, and server settings
