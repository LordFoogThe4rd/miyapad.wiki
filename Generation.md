All the weird knobs in the **Sampling** section of the sidebar control *how* the model picks the next word. This page explains what each one does, what happens when you turn it up or down, and typical starting values.

---

## Toggling Samplers On/Off

Every sampler has a checkbox in the **Sampling** group's header menu. Unchecking a sampler completely removes it from the request — it's as if that parameter doesn't exist. This is useful for isolation: if you want to test only Top P without Temperature, uncheck Temperature.

Some samplers only appear for certain backends (see [[Backends]] for API types).

---

## Sampler Presets

Instead of dialing in every parameter by hand, you can save the entire current sampling configuration as a named **sampler preset** and re-apply it with one click.

### Saving and Applying

In the sidebar's **Sampling** section, the first row is a preset dropdown:

- **Custom** — no preset applied; your current parameter values are used as-is.
- **Save** — captures the current values (parameters plus which samplers are enabled) into a new preset and selects it.
- **Manage** (gear icon) — opens the **Sampler Presets** manager modal.

Selecting a preset immediately overwrites every sampling parameter — temperature, DynaTemp, top-k, top-p, min-p, typical-p, tfs-z, repetition/presence/frequency penalties, mirostat, XTC, DRY, banned strings, seed, max predict tokens, ignore EOS, and grammar — as well as the sampler on/off toggles.

### The Manager Modal

From the manager you can:

- **Add New** — create a preset from the current settings, then rename, clone, enable/disable, or delete presets. The currently active preset can't be deleted or disabled.
- **Export** a single preset or **Export All** as JSON files, or **Copy to Clipboard** to share.
- **Import** presets from a JSON file or the clipboard. Formats are auto-detected: NovelAI presets (with `presetVersion`), SillyTavern presets (`samplers` / `sampler_priority`), or native Miyapad presets. Batch imports are isolated per entry, so one malformed preset doesn't discard the rest.

> Presets are stored in your browser's IndexedDB. The feature is experimental — export regularly as a backup and report any issues.

### Missing Presets

If the selected preset is deleted or disabled, the dropdown falls back to **Custom** instead of silently applying stale settings.

---

## Understanding the Sampling Chain

When the model generates a token, it first assigns a probability to every possible next token in its vocabulary. The sampling chain then applies your chosen samplers one after another to reshape those probabilities before picking one. Each filter narrows or reweights the candidate pool. The order matters, but Miyapad handles that internally — you just toggle which ones you want active.

---

## Temperature

**What it does:** Controls how "creative" the model gets. Temperature flattens or sharpens the probability curve.

- **Low (0.1–0.5):** The model picks very likely words. Output is predictable, repetitive, and safe.
- **High (1.5–2.0):** The model picks less likely words. Output is more creative, chaotic, and prone to nonsense.
- **1.0:** No change — original probabilities are used as-is.
- **0:** The model always picks the single most likely token (greedy decoding). Often leads to boring loops.

**Typical values:** 0.6–1.2 for fiction/storytelling, 0.1–0.4 for factual or code output.

**Range:** 0 to 5, step 0.01.

**Supported by:** All backends.

---

## Dynamic Temperature (DynaTemp)

**What it does:** Adjusts temperature on the fly based on how uncertain the model is at each step. When the model is unsure (many tokens have similar probability), DynaTemp kicks in to add more randomness. When the model is confident (one token is clearly best), it backs off.

This can help break repetitive loops without making the whole generation chaotic.

- **Range:** Controls how far the temperature can swing from your base Temperature value. 0 = no dynamic adjustment.
- **Exponent:** Controls the curve shape. Lower values = more aggressive adjustment.

**Typical values:** Range 0.5–0.8, Exponent 1.0.

**Supported by:** llama.cpp, OpenAI-compatible (via oobabooga/Tabby extension fields). Not supported by KoboldCpp or AI Horde (the Exponent field is hidden for those).

---

## Top K

**What it does:** Limits the model to only the **K** most likely next tokens. All others get zero probability.

- **Low (10–20):** Very restrictive — the model can only pick from a small pool of likely tokens. Safe but boring.
- **High (200+):** Almost no restriction. Most tokens remain eligible.
- **0:** Disabled (all tokens are considered).

**Typical value:** 40.

**Range:** 0–200, step 1.

**Supported by:** llama.cpp, KoboldCpp, AI Horde. Not sent in Strict API Mode (OpenAI-compatible).

---

## Top P (Nucleus Sampling)

**What it does:** Instead of a hard count like Top K, Top P looks at cumulative probability. It picks the smallest set of tokens whose combined probability exceeds **P**. If Top K says "keep 40 tokens," Top P says "keep however many tokens add up to 95% probability."

- **Low (0.5):** Only very confident tokens survive. Predictable, low-diversity output.
- **High (0.99):** Almost all tokens survive. High diversity, more randomness.

**Typical value:** 0.9–0.95.

**Range:** 0 to 1, step 0.01.

**Supported by:** All backends.

---

## Min P

**What it does:** Keeps any token whose probability is at least **P × (probability of the top token)**. A minimum *proportion* of the best token's score.

This is a newer, often-recommended alternative to Top P and Top K. It dynamically adapts: when the model is confident, it keeps few tokens; when uncertain, it keeps more.

- **0:** Disabled (no minimum cutoff).
- **0.05–0.2:** Typical range. Start at 0.1.
- **Higher:** More aggressive pruning — only tokens nearly as good as the best survive.

**Typical value:** 0.05–0.2.

**Range:** 0 to 1, step 0.01.

**Supported by:** llama.cpp, KoboldCpp, AI Horde. Not sent in Strict API Mode.

---

## Typical P

**What it does:** Filters out tokens whose probability is "too surprising" compared to the expected probability distribution. It keeps tokens that have a typical amount of information content.

- **1.0:** Disabled (no filtering).
- **0.9–0.95:** Mild filtering — slightly reweights toward more expected tokens.
- **Lower:** Aggressive filtering — only the most expected, "unsurprising" tokens survive. Can make output very bland.

**Typical value:** 1.0 (disabled) or 0.9–0.95 for light use.

**Range:** 0 to 1, step 0.01.

**Supported by:** llama.cpp, KoboldCpp, AI Horde. Not sent in Strict API Mode.

---

## TFS Z (Tail Free Sampling)

**What it does:** Looks at the probability curve and cuts off the "tail" of low-probability tokens. It finds where the probabilities drop sharply and removes everything beyond that point.

- **1.0:** Disabled (no tail cutting).
- **0.9–0.95:** Mild cutoff — removes a few unlikely tokens.
- **Lower:** Aggressive cutoff — removes many tokens. Can make output stiff.

**Typical value:** 1.0 (disabled).

**Range:** 0 to 1, step 0.01.

**Supported by:** llama.cpp, KoboldCpp, AI Horde. Not sent in Strict API Mode.

---

## Repetition Penalty

**What it does:** Discourages the model from repeating tokens it has already used recently. Each time a token appears, its probability gets lowered for future steps.

- **1.0:** No penalty (disabled).
- **1.05–1.2:** Mild penalty — reduces repetition slightly.
- **1.2–1.5:** Strong penalty — aggressively discourages repeats. Can cause the model to change topics too often.

**Typical value:** 1.0–1.15.

**Range:** 1.0 to 3.0, step 0.01.

### Rep Pen Range

Controls *how far back* the penalty looks. Tokens older than this range are forgotten.

- **0:** Disables the repetition penalty entirely (no tokens are penalized based on history).
- **64–512:** Penalizes tokens from roughly that many recent tokens. Lower values use less memory but catch fewer repeats.
- **Higher values** look further back but use more memory.

**Typical value:** 64–256. The default in llama.cpp is 64.

### Penalize Newline

When checked, the newline character (`\n`) is also penalized. This can prevent the model from always ending paragraphs early, but may make it less likely to use paragraph breaks at all.

**Supported by:** llama.cpp, KoboldCpp, AI Horde. Not sent in Strict API Mode (though Repetition Penalty maps to `repetition_penalty` for OpenAI-compatible backends that support it).

---

## Presence Penalty

**What it does:** Penalizes tokens based on whether they've appeared *at all* in the text so far (presence = 1 if seen, 0 if not). Unseen tokens get a boost.

- **0:** Disabled.
- **Positive (0.1–1.0):** Encourages talking about new topics. Higher = stronger push for novelty.
- **Negative (-0.1 to -1.0):** Encourages staying on the same topic. Higher magnitude = more repetitive.

**Typical value:** 0.0–0.6 for encouraging topic shifts.

**Range:** -2.0 to 2.0, step 0.01.

**Supported by:** All backends (common OpenAI parameter).

---

## Frequency Penalty

**What it does:** Penalizes tokens proportionally to *how often* they've appeared. A token seen 5 times gets penalized more than one seen twice.

- **0:** Disabled.
- **Positive (0.1–1.0):** Reduces word/phrase repetition. Higher = less verbatim repetition.
- **Negative:** Encourages reuse of common words.

**Typical value:** 0.0–0.5.

**Range:** -2.0 to 2.0, step 0.01.

**Supported by:** All backends (common OpenAI parameter).

---

## Mirostat

**What it does:** An adaptive sampler that automatically adjusts itself to maintain a target "surprise" level (perplexity). It watches the actual perplexity of generated text and tweaks the sampling on the fly to keep it near your target **(τ, tau)**.

Think of it as cruise control for text creativity: you set the desired level of surprise, and Mirostat handles the rest.

**Modes:**
- **Off (0):** Mirostat disabled.
- **Mirostat 1 (1):** Original algorithm.
- **Mirostat 2 (2):** Improved version. Generally recommended.

### Mirostat Tau (τ)

The target perplexity. Higher = more surprising/random text. Lower = more predictable/safe.

- **3.0–7.0:** Typical range. 5.0 is a common starting point.

### Mirostat Eta (η)

How quickly Mirostat reacts to changes. Higher = faster, more aggressive adjustments.

- **0.1–0.3:** Typical range. 0.1 is a good start.

**Note:** Mirostat is mutually exclusive with Top K, Top P, Min P, Typical P, TFS Z, XTC, and DRY — when Mirostat is enabled (mode 1 or 2), those other samplers are not used.

Also, Mirostat requires **Temperature > 0**. If temperature is 0, Mirostat controls are hidden.

**Supported by:** llama.cpp, KoboldCpp, AI Horde. Not sent in Strict API Mode.

---

## XTC (Exclude Top Choices)

**What it does:** Occasionally removes the very top candidate tokens from consideration, forcing the model to pick something slightly less obvious. This can add delightful surprises to text — like unexpected word choices or creative directions.

Two knobs:

- **Threshold:** Tokens with probability above this are eligible for removal. Lower = fewer tokens excluded (0.1 means only tokens with >10% probability can be removed). Typical: 0.1.
- **Probability:** How often XTC kicks in. 0 = never. 0.5 = half the time. 1 = always active.

**Warning:** High probability + high threshold can cause gibberish. Start with threshold 0.1 and probability 0.3–0.5.

**Supported by:** llama.cpp. Not supported by OpenAI-compatible, KoboldCpp, or AI Horde. Not sent in Strict API Mode.

---

## DRY (Don't Repeat Yourself)

**What it does:** A repetition penalty that specifically targets *sequences* of tokens (n-grams) that have appeared before. Unlike the general Repetition Penalty, DRY looks for exact substring matches — if "the old house" appeared earlier, DRY can penalize the entire phrase "the old house" as a unit.

- **Multiplier:** How strongly to penalize repeated sequences. 0 = disabled. 1–3 is typical. Higher = more aggressive.
- **Base:** Exponential base for the penalty. Higher values penalize longer repeats more heavily. Range 1–4, typical 1.75.
- **Allowed Length:** How many tokens of repeated content are allowed before DRY kicks in. 2 = any 2-token repeat gets penalized. Higher = more lenient.
- **Penalty Range:** How far back to look for repeats. Default is -1 (scan the entire context). Positive values limit the lookback to that many tokens.

### Sequence Breakers

A JSON array of characters that "break" a repeated sequence. If DRY sees a repeated phrase that contains one of these characters, it may stop penalizing. Default: `["\n", ":", "\"", "*"]`

**Supported by:** llama.cpp. Not sent in Strict API Mode.

---

## Banned Strings

**What it does:** Lets you specify strings that the model should never generate. If a token would lead to one of these strings, that token is blocked.

Enter as a JSON array of strings. Example: `["I'm sorry", "As an AI", "***"]`

**Supported by:** llama.cpp. Not sent in Strict API Mode.

---

## Seed

**What it does:** Controls the random number generator for sampling. A fixed seed produces the same output given the same prompt, temperature, and samplers. Useful for reproducibility.

- **-1:** Random seed (different output each time).
- **Any positive integer:** Fixed seed. Same number = same output.

**Supported by:** All backends.

---

## Max Predict Tokens

**What it does:** The maximum number of tokens the model is allowed to generate in a single prediction.

- **llama.cpp:** -1 means unlimited (predict until a stop condition is met).
- **OpenAI-compatible / KoboldCpp / DeepSeek:** -1 defaults to 1024.
- **AI Horde:** -1 defaults to 512 (minimum 16).

**Typical value:** 200–500 for chat, 500–2000 for story generation.

---

## Max Context Length

**What it does:** Sets the context window size — how many tokens of past conversation the model can "see." If your prompt + generated text exceeds this, the oldest tokens are removed from the beginning.

**Note:** This sets the `n_ctx` parameter sent to the backend. The displayed token count is an estimate, not exact.

**Default:** 8192.

---

## Grammar

**What it does:** Forces the model's output to follow a formal grammar (set of rules) you define. This is how you constrain the output to valid JSON, chess moves, structured data, or any pattern you can describe.

- **llama.cpp:** Uses GBNF grammar format (see [llama.cpp grammars README](https://github.com/ggerganov/llama.cpp/blob/master/grammars/README.md)).
- **OpenAI-compatible / DeepSeek:** Uses EBNF format (see [Extended Backus–Naur form](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form)).

Open the **Grammar** modal from the Sampling section to edit. The modal shows an example for each format.

**Supported by:** llama.cpp, OpenAI-compatible, DeepSeek (when not in Strict API Mode).

---

## Logit Bias

**What it does:** Directly manipulates the raw probabilities of specific tokens before any other sampling. You can make certain tokens more likely (positive bias) or less likely (negative bias). Bias of -100 effectively bans the token.

Open the **Logit Bias** modal to manage entries:

1. Enter a bias value (recommended: -100 to 100, but arbitrary numbers work).
2. Enter the token text (a string like `"hello"`) or token IDs in `/` slashes (like `/382,1449,1802/`).
3. Click **+** to add it. The bias is applied to every individual token ID, not as a phrase filter.

The modal shows token IDs and (for llama.cpp) the detokenized strings so you can verify you're biasing the right tokens.

**Important:** Different models may tokenize the same text differently. Re-tokenize biases by clicking **+** again when switching models.

**Supported by:** All backends (but the format sent to each differs — Miyapad handles this automatically via the `logitBiasParam` conversion). Check the [[Backends]] page for API-specific behavior.

---

## Ignore EOS (`<eos>`)

**What it does:** Prevents the model from generating the end-of-sequence (EOS) token. With this off (default), the model can naturally stop generating when it decides the text is complete. With it on, the model is forced to keep generating until it hits the Max Predict Tokens limit or a stopping string.

Useful for:
- Making the model continue past a natural stopping point.
- Preventing premature end-of-text in models that generate EOS too eagerly.

**Supported by:** llama.cpp, KoboldCpp, AI Horde. Not sent in Strict API Mode.

---

## Stopping Strings

**What it does:** Tells the model to stop generating when it produces one of these exact strings. The string is included in the output (unlike Banned Strings which blocks them).

Two modes, toggled by the **B/A** button:

### Basic Mode
Three presets:
- **Max Tokens:** No stopping strings — generation stops only when Max Predict Tokens is reached or the model emits EOS.
- **New Line:** Stops at the first `\n` character. Generates one line at a time. Great for testing or single-line responses.
- **Fill:** Used with Fill-in-the-Middle (FIM) templates. Automatically stops at the FIM suffix delimiter.

### Advanced Mode
Enter a JSON array of custom stopping strings:
`["\n\n", "The end.", "---"]`

The generation stops as soon as any string in the array appears.

---

## Strict API Mode

**What it does:** When enabled, only standard API parameters are included in requests. Non-standard fields (XTC, DRY, Min P, TFS Z, Top K, Typical P, Mirostat, DynaTemp, Repetition Penalty details, Grammar, Banned Strings, Ignore EOS) are stripped.

Use this if your provider:
- Returns errors about unknown parameters
- Rejects requests with unexpected fields
- Is a strict API implementation

When enabled, the non-standard sampler controls are hidden from the sidebar.

**Supported by:** OpenAI-compatible and DeepSeek backends.

---

## Post Sampling Probs (llama.cpp only)

**What it does:** Returns token probabilities *after* all sampling has been applied. This is what powers the probability display and token highlighting in the editor.

Disabling this speeds up generation because the server doesn't need to compute and return probability data for every token.

**Note:** This setting is only shown for the llama.cpp backend.

---

## Token Streaming

**What it does:** When enabled (default), tokens appear in the editor one by one as the model generates them. When disabled, the full response appears all at once when generation completes.

Streaming gives you a real-time preview and lets you cancel early if the output goes off the rails.

---

## Disable Logprobs

**What it does:** Completely disables probability data for all backends. This can significantly improve generation speed on some servers.

Checking this is equivalent to setting the number of logprobs to 0 in the API request.

---

## Typical Starting Configuration

For storytelling with a creative but coherent model, try:

| Parameter | Value |
|---|---|
| Temperature | 0.8–1.0 |
| Top P | 0.95 |
| Min P | 0.1 |
| Repetition Penalty | 1.1 |
| Presence Penalty | 0.1–0.3 |
| Mirostat | 2 (Tau: 5, Eta: 0.1) |

For factual/code output:

| Parameter | Value |
|---|---|
| Temperature | 0.2–0.4 |
| Top P | 0.9 |
| Repetition Penalty | 1.05 |

For maximum creativity:

| Parameter | Value |
|---|---|
| Temperature | 1.2–1.5 |
| Top P | 0.98 |
| Min P | 0.05 |
| XTC | Threshold: 0.1, Probability: 0.4 |

---

## Related Pages

- [[Backends]] — Which parameters work with which backend
- [[Editor]] — Viewing probabilities and token highlighting
- [[Getting-Started]] — First-generation walkthrough
