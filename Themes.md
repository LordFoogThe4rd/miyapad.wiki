# Themes

Themes control the look and feel of Miyapad — colors, fonts, spacing, and more. You can switch between built-in themes, create your own, or edit the CSS of any theme directly.

---

## Selecting a Theme

At the top of the sidebar, there's a **Theme** dropdown. Click it to see the list of available themes and pick one. The UI updates immediately.

### Built-in Themes

Miyapad comes with four built-in themes:

| Theme | Description |
|---|---|
| **Serif Dark** | Dark theme with serif fonts. Warm cream-colored text on a dark background. |
| **Monospace Dark** | Dark theme with monospace font (15px). Purple-gray color palette. Narrower sidebar (265px). |
| **NockoffAI** | Dark theme inspired by the NovelAI look. Sans-serif font (15.5px). Blue-tinted dark backgrounds. |
| **E-Reader** | Light theme with white text on black background. Monospace font (16px). Wider sidebar (280px). Blue accent color. |

There is also a **Serif Light** entry, which is not a real theme — it means "no theme applied." Selecting it clears all theme CSS and uses the default browser styling (serif font, light background, dark text).

> Switching themes triggers a **view transition animation** — a smooth circle-reveal effect (the new theme expands from the center of the screen). This only works in browsers that support the View Transitions API; otherwise the theme changes instantly.

---

## Theme Manager

Click the gear icon next to the Theme dropdown to open the **Theme Editor** modal.

### Selecting a Theme to Edit

Use the **Theme to Edit** dropdown inside the modal to pick which theme you want to work with. The fields below update to show that theme's current settings.

### Renaming a Theme

Type a new name in the **Theme Name** field. When you click away or press **Enter**, the theme is renamed. If the name is already taken, you'll see a warning and the change won't go through.

### Changing the CSS Class Name

The **CSS Class Name** field controls the HTML class that gets applied to `<html>` when the theme is active. When you edit it, the class name is sanitized (lowercased, spaces replaced with hyphens) and all references to the old class name inside the theme's CSS are automatically updated to match.

### Editing the CSS

The large **CSS** text area lets you edit the theme's raw CSS. Any valid CSS works here. The theme's class name is `html.<classname>`, so all rules should use that as a selector prefix:

```css
html.mytheme {
  --color-base-0: oklch(0.95 0.04 30);
  font-family: serif;
}
```

Changes take effect as soon as you type or paste — no save button needed.

### Creating a New Theme

Click **New** to create a blank theme. It starts with a minimal template:

```css
html.new-theme {
  /* Your CSS here */
}
```

New themes are named "New Theme", "New Theme 2", and so on until you rename them.

### Duplicating a Theme

Click **Duplicate** to make a copy of the currently selected theme. The copy is named "Theme Name (Copy)" and becomes selected in the editor. You cannot duplicate the Serif Light entry.

### Deleting a Theme

Click **Delete** to remove the selected theme. You'll be asked to confirm. If you delete the currently active theme, Miyapad switches to the first remaining theme (or Serif Light if none remain). You cannot delete the Serif Light entry.

---

## Importing and Exporting Themes

At the top of the Theme Editor, there are three buttons:

### Export Theme

Downloads the currently selected theme as a JSON file. The filename is `miyapad_theme_<name>.json`.

The JSON format looks like this:

```json
{
  "Monospace Dark": {
    "className": "monospace-dark",
    "css": "html.monospace-dark { ... }"
  }
}
```

You cannot export the Serif Light entry.

### Import Theme

Opens a file picker to select a JSON file. The imported themes are merged into your existing theme list. If an imported theme has the same name as one you already have, it overwrites it. Only `.json` files are accepted.

### Re-Add Defaults

Restores all four built-in themes (Serif Dark, Monospace Dark, NockoffAI, E-Reader) into your theme list. If you've modified a built-in theme, it gets overwritten by the original. This only affects themes that share names with the defaults — your custom themes are left alone.

---

## Font Size

The **Font size multiplier** in **Preferences → Editor** (a slider from 0.5 to 5, default 1.0) scales all text in the editor proportionally. It multiplies the base font size set by the current theme.

For example, if the theme sets `font-size: 16px` and you set the multiplier to 1.5, editor text renders at 24px. This affects the prompt editor, the token overlay, and the markdown preview pane.

---

## Sidebar Attachment

The sidebar normally floats to the right of the editor. If you prefer it to be attached (centered along with the editor), toggle **Attach sidebar** in **Preferences → Editor**.

When attached, both the editor and sidebar are centered together as a block, instead of the sidebar sitting at the far right of the window. This only has a visible effect on wider screens.

---

## Markdown Preview

To see a rendered HTML preview of your prompt text, click the split-view icon on the left edge of the editor.

When the markdown preview is open:
- A second pane appears to the right of the editor showing rendered HTML.
- The preview updates in real-time as you type.
- Both panes scroll in sync.
- The editor stretches to fill the available width.

On mobile, the preview pane is limited to 50% viewport height and appears below the editor.

Toggle the preview off by clicking the split-view icon again.

---

## Related Pages

- [[Editor]] — Using the markdown preview, font/size settings, spell check
- [[Preferences]] — Font size, sidebar attachment, and other theme-related settings in the Preferences modal
