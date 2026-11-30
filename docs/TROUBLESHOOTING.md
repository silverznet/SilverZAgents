# Troubleshooting

[Documentation](README.md) / Troubleshooting

First note the application/extension versions, workflow, browser and exact time. Keep existing data and downloads while diagnosing.

## Find the symptom

| Symptom | First checks |
| --- | --- |
| No Facebook tab/connection | Intended browser/profile, open task tab, installed extension folder and Reload 3.2.2 |
| Offline brain unavailable | Selected model, setup health result, free memory and native runtime logs |
| Python exists but another is selected | Native build requires compatible 3.14 x64 ABI; 3.15 alone is not compatible |
| Online error | Provider/model, configured keys, quota and network; do not expose keys |
| Stops while preparing text | Read the quality/context/duplicate reason and configured retry/order limits |
| Stops after sending | Separate primary submission, optional Reply, cleanup, provider and manual STOP messages |
| Uncertain send | Inspect the exact Facebook target manually; do not repeatedly submit |
| Expected work at Home runs in Groups | Recheck the selected scope/routine and frozen job settings |
| App appears after pressing X | X minimizes; Settings → Exit application closes fully |
| Windows publisher warning | Confirm official source and checksum; internal integrity is not Authenticode |

## Model startup

Inspect `data/setup-model-health.json` and `data/setup-model.log` for installation checks. Runtime diagnostics may include `data/local-server.log` and `data/runtime-health.json`.

An empty local-server log does not prove the model started: a native process can exit before writing output. Preserve the health result/exit code. Do not obtain replacement system DLLs from unofficial sites.

Try CPU-only as a diagnostic choice if GPU setup is suspected. Do not kill unrelated services or repeatedly restart browser work to compensate for a model outage.

## A session stops before Like/comment

The Agent validates content before interacting. Insufficient source context, an unknown language, duplicate text, an unowned/changed target or a user draft can block input.

6.10 corrects false duplicate detection from shared conversational openings, but genuine repeated drafts still fail. Strict-order mode can stop after bounded attempts instead of silently skipping the item. Check the reported reason before changing configuration.

## Background work & STOP

Reload the same installed extension folder in every participating profile after upgrading. Confirm 3.2.2 and start a small new session.

Manual debugger cancellation, changed target tabs and account verification can require user action. Background/minimized checks used synthetic Chrome/Edge pages; this is not a guarantee under every browser, game or system load.

STOP revokes the active lease. The brain can remain ready afterwards; readiness alone is not continued browser work. If actual content actions appear after STOP, report their exact timestamps and version.

## Collect useful evidence

Keep a short redacted excerpt around the event, the workflow/limits and expected versus actual behavior. Do not replay a send just to obtain a screenshot.

[Support and report template](../SUPPORT.md) · [Installation](INSTALL.md) · [Privacy](PRIVACY.md)
