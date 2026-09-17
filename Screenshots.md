# Screenshots

Miyapad can capture your prompt text as a styled quote image — a polished, book-like screenshot you can share or save. The screenshot includes the text, formatted with color-coded AI and user contributions, plus optional metadata like the session name, date, and model name.

---

## How to Capture

1. **Select text** in the editor (optional). If you select specific text, only that portion is captured. If nothing is selected, the entire editor content is used.
2. **Click the camera icon** (📷) on the left edge of the editor toolbar.
3. A preview window opens with the rendered image.

The screenshot is generated as a high-resolution PNG (2x pixel ratio) at 800px wide.

---

## The Preview Window

The preview shows the finished image with three controls under it:

| Control | What it does |
|---|---|
| **File name** | Starts as the session name and today's date. Edit it before you download; `.png` is added if you leave it off. |
| **Copy** | Puts the image on the clipboard, ready to paste into a chat or a document. |
| **Download** | Saves the PNG under the name in the box. |

Close the preview with **Escape** or the close button. There is no way to reopen it afterwards, so copy or download the image before you close it, or click the camera again to re-capture.

---

## What the Screenshot Looks Like

The captured image has three sections:

### Header (top)

- **"AN EXCERPT FROM"** subtitle followed by the current session name (if "Include Session Name" is enabled).
- **Date line** showing today's date (if "Include Date" is enabled).

### Body (middle)

The selected text appears with two colors:

- **User-written text** — rendered in the General Text Color.
- **AI-generated text** — rendered in the AI Text Color, to distinguish what the model wrote from what you typed.

### Footer (bottom)

- A **legend** with colored boxes labeled "AI" and "User", matching the colors used in the body.
- **"Written alongside"** text, followed by an avatar image (if configured) and the model name.

---

## Customization

All screenshot options are in **Preferences → Screenshot** tab. Open Preferences from the gear icon (⚙) in the editor toolbar or from the sidebar.

### Content Toggles

| Setting | What it does |
|---|---|
| **Include Session Name** | Shows "AN EXCERPT FROM" and the session name at the top. Uses the currently selected session title. |
| **Include Date** | Shows the current date below the session name. |

### Background

| Setting | What it does |
|---|---|
| **Background Image URL** | URL of an image to use as the background. The image fills the entire container (cover sizing). If set, it takes priority over the background color. |
| **Background Color** | Solid color used when no background image is set, or as the base behind any background image. Default: `#121212`. |

### Fonts

| Setting | What it does |
|---|---|
| **Story Text Font** | Font family for the main body text (the selected prompt text). Default: `Open Sans`. |
| **General Text Font** | Font family for the header, footer, and UI text outside the main body. Default: `Open Sans`. |
| **Font Weight** | Numeric font weight for the body text (e.g., `400` for normal, `700` for bold). |
| **Font Size (px)** | Font size of the body text in pixels. Default: `18`. |
| **Line Height (px)** | Line height of the body text in pixels. Default: `28`. |

### Colors

| Setting | What it does |
|---|---|
| **General Text Color** | Color of user-written text and the legend's "User" box. Default: `#c0c0c0`. |
| **AI Text Color** | Color of model-generated text, the "AN EXCERPT FROM" label, the session title, the model name, and the legend's "AI" box. Default: `#eac055` (gold). |

### Avatar

| Setting | What it does |
|---|---|
| **Model Avatar URL** | URL of an image to display in the footer next to the model name. Square images work best. If empty, a blank placeholder circle is shown instead. |

---

## Tips

- Background images that are too bright may make text hard to read. Stick with dark backgrounds for light text and vice versa.
- The Model Avatar URL can point to any image hosted on the web. If you're using a backend that has a proxy endpoint, the image is fetched through the proxy to avoid mixed-content warnings.
- To re-capture with different settings, just change the options in Preferences and click the camera icon again.

---

## Related Pages

- [[Editor]] — Accessing the screenshot button and managing prompt text
- [[Themes]] — Changing the overall look of the Miyapad interface
- [[Preferences]] — The Screenshot tab in Preferences where all screenshot options live
- [[Keyboard-Shortcuts]] — Full list of keyboard shortcuts
