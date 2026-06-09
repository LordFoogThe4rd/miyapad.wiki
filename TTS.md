# Text-to-Speech

Miyapad can read generated text aloud using your browser's built-in speech synthesis (Web Speech API). It speaks model output as it streams in, and can optionally read your own prompts back to you. All TTS settings are in **Preferences** (click the gear icon or open it from the sidebar) under the **Editor** tab.

TTS requires browser support for the Web Speech API. Most modern browsers support it (Chrome, Edge, Firefox, Safari). If your browser doesn't support it, the TTS checkbox will be grayed out.

---

## Enabling TTS

1. Open **Preferences** from the sidebar or the gear icon in the editor.
2. Make sure the **Editor** tab is selected.
3. Check **Enable Text-to-Speech**.

When enabled, TTS will start speaking model output automatically during generation. A stop button also appears next to the voice selector.

---

## Voice Selection

Once TTS is enabled, a **Voice** dropdown appears. This lists every voice available in your operating system and browser. The list varies by platform:

- **Windows** — includes Microsoft desktop voices (e.g., Microsoft David, Microsoft Zira) and any additional voices you've installed.
- **macOS** — includes system voices (e.g., Samantha, Alex, even custom voices from Accessibility settings).
- **Linux** — typically includes minimal voices (e.g., Google UK English Female on Chrome). You may need to install speech-dispatcher or other speech packages.
- **Android/iOS** — includes device-specific voices (e.g., Google Text-to-Speech engine voices).

Select any voice from the list. The selection is saved and persists across sessions.

---

## Pitch, Rate, and Volume

Three sliders let you adjust how speech sounds:

| Slider | Range | Default | What it does |
|---|---|---|---|
| **TTS Pitch** | 0 to 2 | 1 | How high or low the voice sounds. 1 is normal. Lower values sound deeper, higher values sound more squeaky. |
| **TTS Rate** | 0.1 to 10 | 1 | How fast the voice speaks. 1 is normal. Lower values sound slower/more deliberate, higher values sound rushed. |
| **TTS Volume** | 0 to 2 | 1 | How loud the voice is. 1 is normal. 0 is silent. Values above 1 amplify the volume (may distort on some systems). |

All three are independent — you can combine a deep voice with fast speech, for example.

---

## Speaking User Inputs

When enabled, TTS will also read your own typed prompts aloud. This is useful for proofreading or for accessibility.

- **Speak User Inputs** checkbox — turn this on to have the user's prompt text read aloud.
- **Max User Input Length** — controls how many words of your prompt get spoken (range 1 to 400, default 50). Only the last N words are read. If your prompt is longer, only the tail end is spoken, which keeps TTS from reading a huge block of text each time you generate.

Both settings are only available when TTS is enabled.

---

## Intelligent Chunking

TTS doesn't wait for the full generation to finish before speaking. It listens for natural break points in the text and queues speech sentence by sentence. This means you hear the output as it's being generated, with minimal delay.

### How it works

- The model's output is monitored as it streams in.
- As soon as a complete sentence is detected (ending with `.`, `!`, `?`, `\n`, or `...` ), that sentence is queued for speech.
- The TTS system reads from the queue one utterance at a time, so there's no overlap or stutter.
- The queue is cleared when you stop TTS, so nothing left behind will play later.

### Edge cases handled

- Abbreviations like "Mr." and "Mrs." are not treated as sentence breaks — the system knows they're mid-sentence.
- Ellipsis characters (`...` and `...`) are treated as natural pause points.
- Unterminated sentences (text ending without punctuation) are held back until a sentence boundary appears.

---

## Filtering Special Tokens

Before speaking, TTS strips out text that isn't meant to be heard:

- **Angle brackets** — anything between `<` and `>` is removed (e.g., `<s>`, `</s>`, `<|im_start|>`).
- **Square brackets** — anything between `[` and `]` is removed (e.g., `[INST]`, `[/INST]`).
- **Asterisks** — all `*` characters are removed.

This cleanup happens automatically whenever text is queued for speech. You don't need to configure anything.

---

## Stop Shortcut (Ctrl+E)

Press **Ctrl+E** (or **Shift+E**) at any time to stop all speech immediately. This:

1. Clears the speech queue (any sentences waiting to be spoken are discarded).
2. Cancels the currently playing utterance.
3. Pauses further speech until the next generation starts.

This is the same as clicking the stop button (square icon) next to the voice selector in Preferences.

---

## Related Pages

- [[Backends]] — Connect to an LLM server to generate text
- [[Editor]] — The prompt editor where generated text appears
- [[Preferences]] — All settings, including TTS controls
- [[Keyboard-Shortcuts]] — Complete list of keyboard shortcuts
