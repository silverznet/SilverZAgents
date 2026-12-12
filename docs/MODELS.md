# Models and hardware

## Choose a mode

| Mode | Behavior |
| --- | --- |
| Offline | A supported installed model generates on this PC. No forced cloud fallback. |
| Online | Your configured API provider generates content; configured providers may supply technical fallback. |
| Hybrid | Local handles text. A configured capable Online provider handles images; technical fallback depends on available configuration. |
| Prepared content | Supplied content is used verbatim without AI content generation. |

Online integrations include Gemini, DeepSeek, Grok and OpenAI where supported by the configured model. Gemini supports multiple configured keys. Provider availability, quotas, pricing and vision capability vary; a ChatGPT subscription is not an API key.

## Offline setup

Fresh setup downloads Qwen separately and verifies the CPU runtime and selected model. Optional choices include DeepSeek Distill and supported vision. Model files are not included in the small Setup EXE.

Use the application's model installation/repair controls if you selected no model or need another supported option. Verify the connection before starting work.

A text-only Local model cannot read image pixels. Enable/use a supported vision option, use readable text/context, or configure a capable Online provider. No model is guaranteed to understand every image or video frame.

## Hardware

Local latency depends on CPU/GPU support, RAM, model size, context and concurrent jobs. Hardware acceleration uses supported backends; it does not overclock your PC. CPU mode is available when GPU acceleration is unsupported.

CPU/GPU/RAM indicators report observed readings; unknown measurements may appear as a dash. Starting many profiles can increase queueing and memory use.

## Generation and memory

Post interaction requests one plain-text response from current context. A separate AI reviewer or approval pass is not part of this path. Exact target, self-reply, editor ownership, Stop and no-replay boundaries remain.

Local generated-text memory retrieves at most two short writing references. It does not change model weights or guarantee fewer total tokens on every request; references consume prompt space. No additional model call is needed for the local lookup.

[Local knowledge](OPERATIONS.md) · [Installation](INSTALL.md) · [Troubleshooting](TROUBLESHOOTING.md)

