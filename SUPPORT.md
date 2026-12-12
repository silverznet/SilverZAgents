# Support

For product questions, commercial enquiries and private support arrangements:  
**[hello@silverz.net](mailto:hello@silverz.net)** · [silverz.net](https://silverz.net)

## Before reporting

1. Check [Troubleshooting](docs/TROUBLESHOOTING.md) and the current [release](https://github.com/silverznet/SilverZAgents/releases/tag/v6.11.0-preview.2).
2. Note the exact application and extension versions; current extension is **3.3.3**.
3. Record the time, browser/profile mode, workflow and configured limits.
4. Describe expected behavior and the last action you actually observed.

Do not repeatedly send, react or reply solely to reproduce a report.

## Choose a channel

| Report | Where |
| --- | --- |
| Reproducible issue with no private information | [GitHub bug report](https://github.com/silverznet/SilverZAgents/issues/new?template=bug_report.md) |
| Account-specific or private diagnostic discussion | Email to arrange an appropriate private exchange |
| Suspected vulnerability or exposed secret | [Security reporting](SECURITY.md), not a public issue |

No guaranteed response time or long-term support schedule is stated for this preview.

## What to include

- App / extension / Windows / browser versions.
- Single-profile or multi-profile mode and number of concurrent jobs.
- Interaction, publishing or management workflow.
- Prepared / Online / Offline / Hybrid mode and model name, without keys.
- Time/item limits, loop/rest settings and any per-profile overrides.
- Minimal steps, expected result, actual result and timestamp.
- A short sanitized error excerpt or redacted screenshot.

## Handle diagnostics carefully

Use an in-app diagnostic export if available, review it locally and remove private material before sharing. Installation evidence can include a short excerpt from `runtime/setup.log` or `data/setup-model-health.json`. Runtime issues may be recorded in `data/client-errors.jsonl` or the application report.

Do **not** upload full logs, databases, browser profiles, cookies, passwords, API keys, private group URLs, customer messages or unredacted post content to public issues. Never assume an exported file is safe without review.

[Documentation](docs/README.md) · [Installation](docs/INSTALL.md) · [Data and privacy](docs/PRIVACY.md)

