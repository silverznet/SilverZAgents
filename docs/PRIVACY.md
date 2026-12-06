# Data & privacy

[Documentation](README.md) / Privacy

This page describes the current public preview. It does not promise that Windows, browsers or external AI providers send no telemetry.

## Browser-owned identity

SilverZAgents receives connection metadata needed to address a user-started job in the intended browser/tab. It does not import/export browser profiles, cookies, passwords or Facebook accounts, or scan browser history/account databases.

Sign-in and actor selection remain in the user's browser. The application does not switch Facebook identities.

## Activation data

License activation/validation sends the license key, a hashed SMBIOS-derived device identifier, a public device key and signed challenge proof to the SilverZ license service hosted on Google Apps Script. Raw BIOS serial values and browser accounts are not part of that request. The non-exportable device private key remains in Windows CNG; signed lease state is protected locally with Windows DPAPI and stored in the application licensing Registry key.

Activation requires Internet; successful validation grants up to three days of offline use within the license term. This licensing service is distinct from optional knowledge sharing. It is not a zero-network or zero-device-data mode.

## Data used for work

| Category | Handling |
| --- | --- |
| Configuration and prepared content | Supplied by the user and stored/used locally for configured tasks |
| Selected post/comment/image context | Read as needed for the active workflow; may be sent to the selected Online AI provider |
| Task reservations, history and logs | Local workflow/diagnostic state; may contain task context |
| API keys and sensitive management records | Windows user-bound protection where implemented |
| Approved business knowledge | Explicitly supplied reusable facts/FAQ |
| Operational counters | Fixed anonymous categories/counts, separate from customer conversations |

Not all settings, history or logs are encrypted. Protect local files, the Windows account and backups. User-bound encryption does not protect against someone controlling that same Windows account.

## Online, Offline & Hybrid

Online inference sends necessary context to the AI service configured by the user. Its policies, retention, fees and limits apply. Optional inbox/comment management may include necessary customer context in these requests.

Hybrid may send necessary context to configured Online providers when local generation falls back. Offline inference uses the installed local model. Facebook/browser traffic and dependency/model downloads still require network access. Choosing Offline is not a claim of zero network use by the whole PC.

## Optional management access

Inbox is off by default and requires an explicit asset/connection/URL assignment. Access is limited to the active pinned job and revoked on pause, stop or end.

Unsupported actor/thread/direction layouts block sends. Sensitive management drafts, uncertain-send text and cache use Windows DPAPI locally where implemented; event identifiers are hashed. Necessary drafts remain available for review separately from the activity log.

## Knowledge sharing & learning

Shared knowledge is optional and disabled by default. Deliberately configured synchronization exchanges allowed guidance/aggregate workflow data; no hosted endpoint is included in this preview.

Customer conversations are not pooled into that system. Anonymous operational counters remain excluded from upload batches. These mechanisms are not model-weight training or automatic Internet knowledge collection.

## Reset, cache & reporting

User-invoked reset/cache operations affect application-owned files. They do not remove browser sign-ins, content folders, models or task history/memory. Reset removes task/connection settings and UI preferences; cache cleanup preserves settings.

Review diagnostics before sharing. Never post credentials, browser exports, raw task databases, full logs or unredacted private content in GitHub issues.

[Private support arrangements](../SUPPORT.md) · [Security reports](../SECURITY.md) · [Management](MANAGEMENT.md)
