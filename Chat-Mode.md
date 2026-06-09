Miyapad gives you two fundamentally different ways to talk to a language model: **completion mode** and **chat mode**. Which one you use depends on what kind of model you're running and how you want to interact with it.

---

## Completion Mode (Default)

In completion mode, Miyapad sends a single blob of text to the model and the model generates a continuation. The model doesn't know about "users" or "assistants" — it just sees raw text and tries to extend it.

You use completion mode for:
- Raw text continuation (write a sentence, model completes it)
- Fill-in-the-Middle (FIM) tasks
- Working with base models that haven't been fine-tuned for chat
- Simple prompt-and-response without conversation history

The endpoint used is `/v1/completions` (for OpenAI-compatible APIs). This is the default in Miyapad.

---

## Chat Mode

In chat mode, Miyapad structures the prompt into a **conversation** — a sequence of messages, each labelled as `user`, `assistant`, or `system`. The model sees this structure and behaves like a conversational partner.

Miyapad has **two separate switches** that both enable chat-like behavior:

### The "Toggle Chat Mode" Button

In the sidebar's **Instruct Template** section, there's a button that toggles Chat Mode on and off (icon changes from a speech bubble when on to a completion icon when off):

- When Chat Mode is **on**, Miyapad automatically appends the instruction suffix (e.g., `[/INST]` or `### Response:`) at the end of your prompt before sending it, so the model starts generating a reply instead of just continuing your text.
- The generated text is also appended to the editor as a model response, keeping the conversation structure intact.
- Chat Mode works with **any backend** and still uses the `/v1/completions` endpoint. It simply layers conversation logic on top of the raw completion API by relying on your chosen instruct template's delimiters.

### The "Chat Completions API" Checkbox

This checkbox appears when you select **OpenAI Compatible** or **DeepSeek** as your API type. When switching to DeepSeek, chat completions is turned on by default, but you can uncheck it to use the FIM endpoint at `/beta/completions` instead.

> Label: `Chat Completions API`
> Tooltip: *"If enabled, the chat API endpoint will be used, and the prompt will be split into chat messages based on the delimiters defined in the selected instruct template."*

When you check **Chat Completions API**, Miyapad:

1. Switches the endpoint from `/v1/completions` to **`/v1/chat/completions`** — the OpenAI-standard chat endpoint that accepts a structured `messages` array.
2. Splits your prompt text into an array of `{ role, content }` message objects using the delimiters from your currently selected [[Instruct-Templates|instruct template]].
3. Sends this message array directly to the model as a proper Chat Completions request.
4. The "Toggle Chat Mode" button is disabled while Chat Completions API is active (the chat endpoint already handles conversation logic natively).

Use this checkbox when:
- You're using a chat-optimized model (Llama 3, Mistral, GPT, Claude, DeepSeek, etc.)
- You want proper `system`, `user`, and `assistant` role distinction on the API level
- You're connecting to OpenAI, Together AI, OpenRouter, DeepSeek, or any provider that expects `/v1/chat/completions`

---

## Conversation Workflow

Whether you use Chat Mode, Chat Completions API, or both, the underlying workflow is the same:

### 1. Messages in the Editor

The prompt editor stores text as **chunks** — labelled pieces of content. Each chunk is either from `user` (your input) or `machine` (the model's output). These chunks determine what belongs to which message.

- Anything you type is a **user** chunk.
- Anything the model generates is appended as a **machine** chunk.
- The instruct template's delimiters (`instPre` and `instSuf`) are added automatically around user and machine chunks when building the final prompt.

### 2. Structuring the Conversation

The instruct template defines four fields that control how messages are wrapped:

| Field | Role |
|---|---|
| `sysPre` / `sysSuf` | Wraps the system prompt (instructions to the model) |
| `instPre` | Prefix that marks the start of a user message |
| `instSuf` | Suffix that marks the end of a user message (the model starts generating here) |

For example, with the **Mistral** template (`sysPre: "<<SYS>>\n"`, `sysSuf: "<</SYS>>\n\n"`, `instPre: "</s>[INST]"`, `instSuf: "[/INST]"`), a conversation looks like:

```
</s>[INST] What is the capital of France? [/INST]
The capital of France is Paris.</s>[INST] And what about Germany? [/INST]
```

Miyapad parses this structure to determine which parts belong to which role.

### 3. Sending to the Model

When you click **Predict**:

- **Without Chat Completions API:** Miyapad assembles the full prompt string (with all template delimiters in place) and sends it as a single text prompt to `/v1/completions`. The suffix delimiter tells the model it's time to generate a response.
- **With Chat Completions API:** Miyapad calls `convertChatToJSON()` — a function that parses the prompt string using the template's delimiters and converts it into a JSON messages array:
  ```json
  [
    { "role": "system", "content": "You are a helpful assistant." },
    { "role": "user", "content": "What is the capital of France?" },
    { "role": "assistant", "content": "The capital of France is Paris." }
  ]
  ```
  This array is sent to `/v1/chat/completions`.

### 4. Displaying the Response

When the model streams back tokens, each token is appended to the editor as a new `machine` chunk. The next time you type and generate, your input becomes a new `user` chunk, and the cycle continues.

---

## Apply Chat Template

The **Instruct Templates** modal (opened from the gear icon next to the template selector) has an **Apply** button in the editor toolbar.

This button converts whatever text is currently in the editor into the format of the currently selected instruct template. Here's what it does:

1. It tries every available template to parse your current text into messages, picking the one that produces the most messages.
2. It then re-writes the text using the **currently selected template's** delimiters.

Example: if your editor contains raw ChatML-style text:
```
<|im_start|>system
You are a bot.<|im_end|>
<|im_start|>user
Hello<|im_end|>
<|im_start|>assistant
Hi there!<|im_end|>
```

And you have the **Llama 3** template selected, clicking **Apply** will re-format it to:
```
<|start_header_id|>system<|end_header_id|>

You are a bot.<|eot_id|><|start_header_id|>user<|end_header_id|>

Hello<|eot_id|><|start_header_id|>assistant<|end_header_id|>

Hi there!<|eot_id|>
```

This is useful when:
- You pasted text formatted for one template and need to switch to another.
- You want to clean up manually typed conversation text.
- You're switching models that expect a different chat format.

> **Note:** "Hide Chat Templates" must be **off** for Apply to work, since it needs the raw template syntax visible to detect and rewrite it.

---

## When to Use Which Mode

| You want to... | Use this mode |
|---|---|
| Continue raw text, write prose, FIM | Completion mode (Chat Mode off, Chat Completions API off) |
| Talk to a chat model over a raw completion endpoint | **Toggle Chat Mode** button (works with any backend) |
| Talk to a chat model over the proper chat endpoint | **Chat Completions API** checkbox (OpenAI-compatible / DeepSeek) |
| Switch existing text from one chat format to another | **Apply Chat Template** in the Instruct Templates modal |

---

## Related Pages

- [[Instruct-Templates]] — How template delimiters work, built-in templates, creating custom ones
- [[Editor]] — The prompt editor, token highlighting, probability display
- [[Generation]] — Sampling parameters and generation settings
- [[Backends]] — Setting up your LLM backend, API types, and URLs
