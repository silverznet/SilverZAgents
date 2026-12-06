# Models & hardware

[Documentation](README.md) / AI configuration

SilverZAgents supports user-configured Online AI and separately installed Offline models. Prepared content is another content source; it does not turn a text model into a vision model.

## Online

Configure your own keys and select the starting provider/model. The configured fallback order is **Gemini → DeepSeek → Grok → OpenAI**; only configured providers participate. Gemini supports multiple user-supplied keys.

Provider availability, model capabilities, quotas and charges apply. Fallback does not bypass limits. Do not post keys in screenshots, issues or shared diagnostic files.

The necessary post/comment/image context is sent to the selected service. If optional inbox handling is enabled, necessary customer-message context may also be sent. [Privacy](PRIVACY.md)

## Hybrid

Local generation runs first. If an eligible local failure occurs and sufficient time remains, a configured Online provider may handle the same content request. This is a bounded fallback, not two models continually debating or training each other. Interaction generation shares a 60-second budget and at most two attempts per item; fallback cannot reset that budget. Online requests may consume tokens.

## Offline

| Family | Available role |
| --- | --- |
| Qwen3 4B | Default local text model for fresh setup |
| DeepSeek R1 Distill Qwen 1.5B | Alternative local text model |
| Gemma 3 4B + projector | Available local image/text option |

Weights and runtimes are separate multi-GB downloads where applicable. Install from Setup or the Offline model panel and wait for readiness. Text-only models cannot independently read images; the workflow must use supported visual input or reliable text/discussion context.

The local product identity **SilverZAgents** does not mean model weights were trained or owned by SilverZ.Net. Each underlying model/component has its own license.

## Readiness & lifecycle

Opening the app wakes the selected brain. STOP, session completion, rest and minimize retain it. Full exit shuts down the application's verified owned local runtime.

Online readiness is the last successful connection check, not continuous availability. Startup/configuration checks may use tokens; healthy UI polling does not repeatedly call AI. After a failure, correct settings and explicitly reconnect.

Work requires readiness, including prepared-content workflows. Installation, settings and diagnostics remain accessible when the brain is unavailable.

## Performance

Start with automatic hardware selection, then measure on the actual PC. CPU-only can help diagnose GPU/runtime problems. Compatible GPU acceleration may improve local inference; benefit depends on model, backend, drivers, memory and workload.

More browser jobs do not automatically increase inference throughput. Several workers share admission to the local service. Increase concurrency gradually and compare model time separately from browser action time.

For lower token use, prefer prepared content where appropriate and concise, relevant approved business context. Exact approved FAQ matches can avoid generation in management. No fixed token-saving or speed-up percentage is guaranteed.

[Installation](INSTALL.md) · [Operational experience](OPERATIONS.md) · [Troubleshooting](TROUBLESHOOTING.md)
