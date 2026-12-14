<p align="center"><img src="assets/silverz-brand.png" width="88" alt="SilverZ"></p>
<h1 align="center">SilverZAgents</h1>
<p align="center"><strong>Your daily Facebook workflows. One supervised workspace.</strong></p>
<p align="center">Windows x64 · Online / Offline / Hybrid · English / Vietnamese</p>
<p align="center"><a href="https://github.com/silverznet/SilverZAgents/releases/tag/v6.12.0-preview.1"><strong>Download for Windows</strong></a> · <a href="docs/GETTING-STARTED.md">Quick start</a> · <a href="docs/README.vi.md">Tiếng Việt</a></p>

**Current release: 6.12.0 Preview 1.** Single-profile **Interaction only** is free, and the application opens without activation. Group publishing, Page/Profile management, group-management tools, multi-profile/browser orchestration and other paid modules require a valid license.

SilverZAgents assists with configured Facebook work in browser profiles you already use. It does not import accounts, passwords, cookies or browser profiles. You choose the work, limits and AI provider, then start the session yourself.

<table><tr><th>Light workspace</th><th>Dark workspace</th></tr><tr>
<td><img src="assets/screenshots/workspace-light.png" width="270" alt="Light workspace"></td>
<td><img src="assets/screenshots/workspace-dark.png" width="270" alt="Dark workspace"></td>
</tr></table>
<sub>Application screenshots with simulated jobs; illustrations may differ from the current build.</sub>

## Choose your workflow

| Workflow | What it does |
| --- | --- |
| Interaction only · free, single profile | Reactions, contextual or prepared comments, optional replies and Follow; Home, Groups or Combined Home / Groups scope |
| Group publishing · licensed | Publish configured text/images/URLs to your selected group list, with limits and scheduling |
| Page/Profile management · licensed | Assigned notifications, comment reactions/replies and optional inbox handling |
| Multi-function / multi-profile · licensed | Owned workflow tabs and connected browser profiles with individual progress and limits |
| Session controls | Play, Pause, Resume, Stop, item/time limits, loops and breaks |
| Monitoring | Activity, model timings, resource readings, submitted/failure counters and restriction history |

Browser layouts can change. Review sessions and use accounts/content you are authorized to manage.

## Start in four steps

1. Download **Setup EXE** and **SHA256SUMS.txt** from the [current release](https://github.com/silverznet/SilverZAgents/releases/tag/v6.12.0-preview.1). Verify the hash, then install or choose **Upgrade** for an existing installation.
2. Enable extension **3.3.4** from the installed extension folder in each intended browser profile. Reload it after upgrading.
3. Choose **Offline**, **Online** or **Hybrid**. Fresh setup downloads Qwen separately and verifies the CPU runtime/model; Online needs your own API keys.
4. Select **Interaction only**, set a small session limit and start when the connection and brain are ready. Activate in Settings only when using paid features.

[Install / Upgrade](docs/INSTALL.md) · [First session](docs/GETTING-STARTED.md) · [Workflows](docs/WORKFLOWS.md)

## AI and local knowledge

- **Offline:** generate locally using an installed supported model.
- **Online:** use your configured API providers and available fallback.
- **Hybrid:** Local handles text; a configured capable Online provider handles images, with technical fallback where available.
- **Prepared content:** use your supplied content without AI generation.

AI-written interaction comments/replies are saved locally as soon as composed. Up to two related snippets can assist the next request; they are writing references, not verified facts or response approval. Sharing AI-written text requires a separate, default-off choice and a configured root service. No hosted service or automatic model training is included.

[Models & hardware](docs/MODELS.md) · [Local knowledge](docs/OPERATIONS.md) · [Privacy](docs/PRIVACY.md)

## 6.12.0 Preview 1 highlights

<table><tr><th>Combined scope · Light</th><th>Combined scope · Dark</th></tr><tr>
<td><img src="assets/screenshots/mixed-scope-light.png" width="270" alt="Home and Groups allocation in Light theme"></td>
<td><img src="assets/screenshots/mixed-scope-dark.png" width="270" alt="Home and Groups allocation in Dark theme"></td>
</tr></table>
<sub>Actual protected-client renderer, isolated settings; no live social session.</sub>

- **Combined Home / Groups:** split one cycle using a 0–100% Home slider; default 50/50.
- **One total budget:** 20 posts at 30% means 6 Home posts, then 14 Group-feed posts in the same owned tab.
- **Quick balance:** reset to 50/50, with automatic saving and a live quota preview.
- **Independent job details:** Home/Groups breakdown alongside each profile's original cycle progress.
- Prepared-content order, AI choices, reactions, optional Reply and Pause/Stop remain available.

A submitted count means an acknowledged Enter action, not proof of Facebook publication or group approval. Model quality, speed and live layout compatibility vary. See [changelog](CHANGELOG.md) and [troubleshooting](docs/TROUBLESHOOTING.md).

## Distribution

This public repository contains documentation and protected Windows downloads. The proprietary source master, client settings, keys, browser data and knowledge databases are not published. GitHub's automatic **Source code** archives contain this repository's documents, not an installable application.

Core modules are compiled and selected resources encrypted. Internal payload signatures are not Windows Authenticode; Windows publisher/reputation warnings may remain. Updates are manual; there is no automatic client updater or hosted training service.

[Documentation](docs/README.md) · [Support](SUPPORT.md) · [Security](SECURITY.md) · [License](LICENSE.txt)

© 2026 **SilverZ.Net** · Developed by **Phạm Hồng Quang**  
[Website](https://silverz.net) · [hello@silverz.net](mailto:hello@silverz.net)

