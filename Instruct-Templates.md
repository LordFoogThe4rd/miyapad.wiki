An instruct template is a set of four text strings (prefix/suffix pairs) that wrap the different parts of your prompt so the model understands who is speaking. They are the backbone of chat-mode interaction in Miyapad.

Every template has four fields:

| Field | Purpose |
|---|---|
| `sysPre` | Text inserted before the system prompt |
| `sysSuf` | Text inserted after the system prompt |
| `instPre` | Text inserted before user instructions (your input) |
| `instSuf` | Text inserted after user instructions (the model starts generating here) |

When you write in the editor, Miyapad uses these four strings to build the final prompt. For example, with the **Mistral** template (`[INST]`/`[/INST]`), your text gets wrapped so the model sees the conversation structure.

## Built-in Templates

Miyapad comes with these templates by default:

| Template | Models |
|---|---|
| Alpaca | Alpaca, Vicuna v1.0 |
| Mistral | Mistral 7B, Mixtral |
| Codestral | Codestral, CodeGemma (FIM-capable) |
| Dots1 | dots.llm1 |
| ChatML | OpenHermes, Nous-Hermes, Zephyr |
| Llama 3 | Llama 3, 3.1, 3.2 |
| Phi 2 | Microsoft Phi-2 |
| Phi 3 | Microsoft Phi-3 |
| Command-R | Cohere Command-R, Command-R+ |
| Metharme | Pygmalion/Metharme fine-tunes |
| Vicuna | Vicuna v1.1 |
| Gemma | Google Gemma |
| R1 | DeepSeek R1 (includes ` <think>` tag in suffix) |

## Selecting a Template

In the sidebar, under the **Parameters** section, there is a dropdown labelled **Instruct Template**. Click it to see all available templates. The same dropdown also appears inside the template editor modal.

Next to the dropdown are four buttons:

- **Gear icon** (tooltip: "Edit Instruct Templates") — opens the template editor modal.
- **System prompt insert** (tooltip: "Insert System Prompt Template") — wraps selected text with the current template's `sysPre`/`sysSuf`.
- **Instruct insert** (tooltip: "Insert Instruct Template") — wraps selected text with `instPre`/`instSuf`. If the selection does not reach the end of the editor, a `{predict}` placeholder is inserted after the suffix so the model will only generate up to that point.
- **Toggle Chat Mode** — switches between completion mode and chat mode. See [[Chat-Mode]].

For generation parameters, see [[Generation]].

## Creating and Editing Templates

Open the template editor by clicking the gear icon next to the **Instruct Template** dropdown in the sidebar. The modal is titled **Instruct Templates**.

Inside the modal you will see:

- A **placeholders reference table** showing the four placeholders: `{sys}`, `{/sys}`, `{inst}`, `{/inst}`. These placeholders represent where the template strings get inserted when processing your prompt.
- A dropdown labelled **Instruct Template** to select which template to edit.
- A **Name** field (text input) to rename the current template.
- **Instruct Prefix {inst}** and **Instruct Suffix {/inst}** — the prefix and suffix that wrap user instructions.
- **System Prompt Prefix {sys}** and **System Prompt Suffix {/sys}** — the prefix and suffix that wrap the system prompt.

Use `\n` to insert newlines in any field.

The modal toolbar has these buttons:

| Button | Action |
|---|---|
| New | Creates a blank template with all fields empty. |
| Duplicate | Copies the currently selected template into a new one named "[name] (Duplicate)". |
| Delete | Removes the selected template (confirmation dialog). At least one template must remain. |
| Apply | Converts the current editor text to the selected template's format. See [[Chat-Mode#apply-chat-template]]. |

## FIM (Fill-in-the-Middle) Templates

FIM templates are a special kind of instruct template for **infilling** — tasks where the model should generate text to fill a gap between a prefix and a suffix. This is useful for code completion and similar tasks.

To make a template FIM-capable, select it in the editor modal and check **Supports Fill-In-The-Middle**. A new field appears: **Fill-In-The-Middle Template**, with a default placeholder of `[SUFFIX]{suffix}[PREFIX]{prefix}`.

The FIM template uses these placeholders:

- `{prefix}` — the text before the cursor/gap.
- `{suffix}` — the text after the cursor/gap.
- `{fill}` — the insertion point where the FIM template is applied and prediction starts from.

Unlike regular chat templates, FIM templates do not use the four standard prefix/suffix fields for chat structuring. Instead, they define how the model should receive both the preceding and following context so it can fill the middle.

Of the built-in templates, only **Codestral** includes a FIM template (`[SUFFIX]{suffix}[PREFIX]{prefix}`).

When a template does not have FIM support, you can still use the `{predict}` placeholder to start prediction from a specific point, but the model will not see text after the placeholder.

## Import and Export

Templates can be exported and imported as JSON files using the **Import** and **Export** buttons in the template editor modal.

- **Export** saves all templates to a file named `instruct_templates.json`. The file is a JSON object where each key is a template name and each value is an object with `sysPre`, `sysSuf`, `instPre`, `instSuf`, and optionally `fimTemplate`.
- **Import** opens a file picker to load a JSON file in the same format. Importing replaces all existing templates.

## Re-adding Defaults

If you delete or overwrite a built-in template and want it back, click **Re-Add Defaults** in the template editor modal. This restores all original built-in templates to their factory settings, overwriting any changes you made to the defaults. A confirmation dialog appears before proceeding, and the page reloads afterward.

## Apply Chat Template

The **Apply** button in the modal toolbar converts the current editor text to the format of the currently selected template. This is documented in detail in [[Chat-Mode#apply-chat-template]].
