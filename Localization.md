# Localization

Miyapad's UI can be translated into any language. Adding a new language requires exactly **two things**: a JSON file and a code in a registry — no code changes, no rebuilds.

---

## How It Works

- All UI strings are stored in flat `key → text` JSON files under the source tree (`src/i18n/`).
- The reference file is `en.json` — it contains every translatable string in the app (~510 keys).
- When you switch languages in **Preferences → General** → **Language**, the app loads the corresponding `{code}.json` file. If a key is missing in your translation, the raw key (e.g. `preferences.fontSizeMultiplier`) is shown instead — so you always know what needs translating.
- Your language preference is saved in `localStorage` and remembered next time you open the app. On first visit, Miyapad tries to match your browser language to an available locale; if that fails, it defaults to English.

---

## Adding a New Language

### 1. Pick your language code

Use a two-letter [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) code (e.g. `ja` for Japanese, `de` for German, `zh` for Chinese). The plan supports both regional variants (e.g. `pt-BR`) and plain codes, but two-letter codes are recommended for initial translations.

### 2. Copy the reference file

Copy `src/i18n/en.json` and name it `<your-code>.json` (e.g. `ja.json`, `de.json`).

### 3. Translate the values — not the keys

Each line is a `"key": "English text"` pair. Change only the English text inside the quotes:

```json
"preferences.language": "Language",
"preferences.title": "Preferences",
```

Becomes:

```json
"preferences.language": "言語",
"preferences.title": "設定",
```

**Keep the keys exactly as-is.** They are used by the code to look up translations.

### 4. Keep the file alphabetically sorted by key

This makes diffs readable and helps future translators find keys. If you're adding or reordering keys as you translate, use a JSON sorting tool or simply keep the order from `en.json`.

### 5. Register your language code

Open `src/i18n/locales.ts` and add your code to the `AVAILABLE_LOCALES` array:

```ts
export const AVAILABLE_LOCALES = ['en', 'ja'] as const;
```

That's it. The Preferences language dropdown picks up the new entry automatically, and `Intl.DisplayNames` renders each option in its own script (e.g. `en` → "English", `ja` → "日本語").

### 6. (Optional) Submit a PR

If you'd like to contribute your translation back, open a pull request with:

1. The new `src/i18n/<code>.json` file
2. The one-line change to `src/i18n/locales.ts`

No other files need to change.

---

## Tips for Translators

### Key structure

Keys are dot-namespaced by feature area:

| Prefix | Area |
|---|---|
| `common.` | Shared labels (OK, Cancel, Save, etc.) |
| `preferences.` | Preferences modal |
| `sidebar.` | Sidebar controls and labels |
| `editor.` | Editor area |
| `modals.` | Modal dialogs (sessions, world info, etc.) |
| `login.` | API key login prompt |
| `tts.` | Text-to-speech related text |

### Placeholder values

Some values are intentionally left empty:
- `"preferences.voice": ""` — Voice names come from the browser's Web Speech API and are inherently localized; there's nothing to translate.

### What not to translate

- **Key names** — never change the part before the `:`.
- **HTML tags, code syntax** — some strings contain template markup like `{fill}`, `{predict}`, or newline escapes (`\\n`). Leave these exactly as they appear in `en.json`.
- **Keyboard shortcuts** — keep `(Ctrl + E)`, `(Ctrl+Enter)` etc. as-is.

### Testing your translation

1. Drop your `{code}.json` file into the `src/i18n/` directory of a local copy of the repo.
2. Add your code to `AVAILABLE_LOCALES` in `src/i18n/locales.ts`.
3. Run `npm start` and open the app.
4. Go to **Preferences → General** → **Language** and select your language.
5. Browse around — if you see raw keys like `preferences.something`, that key is either missing from your file or has a typo.

---

## Technical Constraints

- **Flat structure** — all keys are at the top level (no nesting). This matches how `useT()` works.
- **Plain strings only** — no pluralization rules, no interpolation. If the English string says `"N episodes"` and your language needs different forms for 1 vs many, the calling component handles this with template strings (e.g. `` `${n} ${t('sidebar.episodes')}` ``).
- **RTL is out of scope** — layout direction is a CSS concern. This system handles string translation only.
- **Server-side is out of scope** — only the frontend UI is translatable. Backend messages are in English.

---

## Updating an Existing Translation

When new features add keys to `en.json`, existing translations will show raw keys for those new strings until they're translated. The safest update process:

1. Regenerate your translation file: copy the latest `en.json` over your `{code}.json`, then re-translate. This guarantees you haven't missed any keys.
2. Or, diff the new `en.json` against the old one and translate only the new keys, keeping your existing translations in place.

The second approach is faster but risks drift over time. The first is cleaner for a full refresh.

---

## Related Pages

- [[Preferences]] — General tab with the Language selector
