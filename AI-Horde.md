AI Horde is a free, crowdsourced GPU network where anyone can donate computing power or use it to run text generation. Unlike a local server, you send your prompt to the horde and wait for a volunteer's GPU to pick it up. Miyapad handles all the polling and status tracking for you.

## Connecting

1. Select **AI Horde** from the **API** dropdown in the sidebar.
2. The **Server** field is locked to `https://aihorde.net/api` — you don't need to change it.
3. Leave the **API Key** field empty for anonymous usage, or enter your key for priority queue placement and access to more models.
4. Click **Predict** to send your prompt to the horde.

Generation is asynchronous — your request enters a queue and you wait for a worker to pick it up. Miyapad displays your queue position and processing status in the sidebar while you wait. You can cancel a pending or in-progress generation at any time.

### API Key

| | Anonymous | Registered |
|---|---|---|
| **API Key** | Leave blank | Enter your key from [aihorde.net/register](https://aihorde.net/register) |
| **Queue priority** | Lower | Higher |
| **Model access** | Limited | Full |

To set or change your key, open the **AI Horde Settings** modal (click **Configure AI Horde** in the sidebar) and enter it in the **Your AI Horde API Key** field. Use the eye button to toggle visibility.

## Model Browser

Click **Configure AI Horde** in the sidebar to open the model selection modal.

### Browsing Models

- All text-capable models on the horde are listed automatically.
- Use the **Search Models** field to filter by name.
- Click **Refresh** to reload the list (the horde's available models change as workers come and go).

### Understanding the Stats

Each model entry shows three real-time statistics:

| Stat | What it means |
|---|---|
| **ETA (s)** | Estimated wait time in seconds before a worker picks up your request |
| **Queue** | Number of requests waiting for this model |
| **Workers** | Number of active GPU workers serving this model |

Entries are sorted by worker count (most workers first), then by ETA (shortest first).

### Selecting Models

- Click a model row to toggle it on or off.
- You can select multiple models. When multiple are selected, the horde picks the fastest available worker among them.
- Click **OK** to save your selection, or **Cancel** to discard changes.
- If no model is selected, Miyapad sends `Any` — the horde assigns your request to any available text model.

Your model selection appears in the sidebar as **Selected Model(s)** after you confirm.

## Sampling Parameters

AI Horde supports most of the same samplers as KoboldCpp:

- Temperature, Top P, Top K, Min P, Typical P, TFS Z
- Repetition Penalty (with range and penalize newline)
- Presence Penalty, Frequency Penalty
- Mirostat 1 and 2 (requires Temperature > 0)
- Seed, Ignore EOS
- Banned Strings

DynaTemp is the only sidebar parameter hidden for AI Horde. Other controls like XTC, DRY, and Grammar remain available where supported.

When AI Horde is selected, the following sidebar controls are also removed (they have no effect on the horde API): Token Streaming, Disable Logprobs, and Prediction Preview. The API Key field moves into the **AI Horde Settings** modal instead.

See [[Generation]] for detailed explanations of each parameter.

### Max Predict Tokens

The default value of `-1` is treated as 512 tokens. The minimum is 16.

## Queue and Progress

After you click **Predict**:

1. Your prompt is submitted to `https://aihorde.net/api/v2/generate/text/async`.
2. A **Queue Position** field appears in the sidebar showing where you are in line.
3. Miyapad polls the horde every second for status updates.
4. The **Queue Position** field updates as your position changes. When a worker picks up your request, the Predict button reflects the active state.
5. Once complete, the generated text appears in the editor just like a local generation.

You can cancel at any point — Miyapad sends a `DELETE` to the horde status endpoint to abandon the request.

## Related Pages

- [[Backends]] — Backend comparison and URL setup
- [[Generation]] — Sampling parameters explained
- [[Preferences]] — Editor, screenshot, and server settings
- [[Keyboard-Shortcuts]] — All keyboard shortcuts
