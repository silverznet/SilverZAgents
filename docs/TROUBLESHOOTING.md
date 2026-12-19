# Troubleshooting

## Setup did not complete

Read the exit message and `runtime/setup.log`. Missing prerequisites, incompatible Python, network failures, insufficient space or a failed model probe must be resolved before setup succeeds.

Use a short installation path. Do not delete an existing Python, copy system DLLs from another PC, or modify browser profiles. Rerun the same installer/destination to repair or resume valid downloads.

## Offline brain unavailable

Check that the selected model is installed. Review `data/setup-model-health.json`, `data/setup-model.log` and `data/local-server.log` if present. CPU mode helps diagnose unsupported GPU acceleration; it does not repair missing or incompatible runtime files.

Native startup failures can occur before any server log output. Export the application's diagnostic report and retain the setup log. Report the exact code rather than assuming every connection failure is a model download issue.

## Browser disconnected

Reload extension **3.3.4** in the intended browser profile, open its Facebook tab, and check the connected profile in the app. Do not supply cookies/passwords or create a replacement browser profile.

Avoid closing or navigating the owned task tab during work. Background operation is intended; real browser/Facebook behavior still needs observation.

## Comment/Reply skipped or failed

Check the selected profile and Activity around the failure. Controls may move or be covered, editors may be unavailable, a group may restrict commenting, or an AI/transport request may fail.

For recoverable Local Brain, popup/control and read errors, the worker keeps recorded submissions, reloads the owned task tab and continues. Temporary reload timeouts retry recovery. Persistent model failures still need model/runtime diagnostics; reloading a browser cannot repair an incompatible or corrupt model. It preserves acknowledged submissions and does not replay the failed input. Stop, authentication checks, unknown pages and user drafts can still require your attention. The worker must not click arbitrary alternatives or replay uncertain sends. Counts reflect submitted actions, not proven Facebook publication. Model text can be inaccurate even when the request succeeds.

## Knowledge looks empty or unchanged

Ensure **local knowledge** is enabled and AI actually composed a Comment/Reply. Prepared content is excluded. The store saves at composition, even if sending later fails; identical entries can share one stored record.

Retrieval may return no relevant snippet. Logs distinguish AI-written references from curated guides. This memory does not train model weights or guarantee lower token use on every call.

Root sync needs its URL, verified public key and token. AI-text sharing is a separate default-off choice. No root server is bundled. Failed/unsupported sync must leave local work usable.

## Clear restricted groups

Stop the session, open Activity → Restricted groups → **Clear list**, then confirm. This clears recorded group URLs while retaining error counters/logs. New observed restrictions may appear again.

## Licensing

The app and free single-profile interaction do not require activation. Paid modules and multi-profile/browser orchestration require a valid key/lease. Check license details in Settings; contact support for expired, revoked or PC-binding issues.

## Report a problem

Use **Export error report** and send it privately to [hello@silverz.net](mailto:hello@silverz.net). Include version, browser/profile type, workflow, approximate time, steps and expected behavior. Review files for sensitive task text before sending. Never post API keys, cookies, complete license keys or private conversations publicly.

[Support](../SUPPORT.md) · [Security](../SECURITY.md)

