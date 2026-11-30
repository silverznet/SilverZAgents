<p align="center"><img src="assets/silverz-brand.png" width="88" alt="SilverZ"></p>
<h1 align="center">SilverZAgents</h1>
<p align="center"><strong>Your daily Facebook workflows. One supervised workspace.</strong></p>
<p align="center">Windows x64 · Online & on-device AI · English / Vietnamese</p>
<p align="center"><a href="https://github.com/silverznet/SilverZAgents/releases/download/v6.10.0-preview.1/SilverZAgents-6.10.0-preview.1-Setup.exe"><strong>Download for Windows</strong></a> · <a href="docs/GETTING-STARTED.md">Quick start</a> · <a href="docs/README.md">Documentation</a> · <a href="docs/README.vi.md">Tiếng Việt</a></p>

---

SilverZAgents is a Windows desktop assistant for repeatable Facebook work: reactions, contextual comments, optional replies, group publishing and assigned Page/Profile management. Configure the work, connect browsers you already use, and follow each session from one panel.

**Current release: [6.10.0 Preview 1 · Big Update](https://github.com/silverznet/SilverZAgents/releases/tag/v6.10.0-preview.1)**  
Includes extension **3.2.2**. Updates are installed manually using the English **Upgrade** installer.

<table>
<tr><th>Light workspace</th><th>Dark workspace</th></tr>
<tr>
<td><img src="assets/screenshots/workspace-light.png" width="270" alt="SilverZAgents light workspace with session progress and run controls"></td>
<td><img src="assets/screenshots/workspace-dark.png" width="270" alt="SilverZAgents dark workspace with the same session controls"></td>
</tr>
</table>
<sub>Actual application interface with simulated jobs. Example counts do not represent live customer activity.</sub>

## Built around the work you repeat

| Workflow | What you can configure |
| --- | --- |
| Reactions & comments | Like, alternating Like/Love or selected random reactions; prepared text or contextual AI |
| Optional Reply & Follow | Reply to other people's comments with configured limits; optional comment reactions and Follow |
| Home or Groups | Independent interaction scope and bounded refresh cycles |
| Group publishing | Text, images, multiple images, text + images, URLs and supported Facebook Share flows |
| Page / Profile management | Explicit asset assignments, relevant notifications, comment handling and optional inbox |
| Multiple profiles | Concurrent connected profiles with individual job details and stop conditions |
| Run control | One run or loops, minutes/items, scheduled breaks, global and per-profile limits |
| Visibility | Session activity, model/timing information, submitted counters, cursor labels and completion notifications |

The browser keeps your existing sign-in. SilverZAgents does not import browser profiles, cookies, passwords or Facebook accounts. See [data and privacy](docs/PRIVACY.md).

## Start in four steps

1. **Install.** Download the [Setup EXE](https://github.com/silverznet/SilverZAgents/releases/download/v6.10.0-preview.1/SilverZAgents-6.10.0-preview.1-Setup.exe) and verify it against SHA256SUMS.txt from the [release](https://github.com/silverznet/SilverZAgents/releases/tag/v6.10.0-preview.1).
2. **Connect.** Load the installed `extension` folder in each intended browser profile, then open the Facebook tab you want to use.
3. **Choose the brain.** Configure your own Online API keys, or install/select an Offline model. Fresh setup defaults to a separate Qwen download.
4. **Run a small session.** Choose a workflow and limit, wait for readiness, then start it yourself. Review Activity as it runs.

[Full setup](docs/INSTALL.md) · [First session](docs/GETTING-STARTED.md) · [Workflow guide](docs/WORKFLOWS.md)

## Choose how AI runs

| Option | Use |
| --- | --- |
| **Online** | User-configured Gemini, DeepSeek, Grok or OpenAI; fallback uses configured providers |
| **Offline** | On-device Qwen, DeepSeek Distill or the available vision option after separate installation |
| **Prepared content** | Use your supplied text/images without AI content generation |

The selected brain wakes when the application opens. Readiness does not start Facebook work automatically. Local speed depends on the model, hardware and concurrent jobs; Online services have their own fees and limits. [Models & hardware](docs/MODELS.md)

## What's new in 6.10

- Enter-acknowledged Comment/Reply completion without waiting for publication visibility.
- Better source-language and Reply target/ownership handling.
- Background focus lifecycle and bounded read-only reconnection in extension 3.2.2.
- Stronger STOP, management budgets, autosave and provider-failure handling.
- Corrected false duplicate detection from shared conversational openings.
- Refined overview, group pagination and per-profile/session Activity.

[Changelog](CHANGELOG.md) · [Release notes and downloads](https://github.com/silverznet/SilverZAgents/releases/tag/v6.10.0-preview.1)

## Documentation & help

| I want to… | Read |
| --- | --- |
| Install, repair or upgrade | [Installation](docs/INSTALL.md) |
| Configure my first session | [Quick start](docs/GETTING-STARTED.md) |
| Understand workflows and limits | [Workflows](docs/WORKFLOWS.md) |
| Choose Online / Offline AI | [Models](docs/MODELS.md) |
| Manage an assigned Page/Profile | [Management](docs/MANAGEMENT.md) |
| Understand local experience | [Operational experience](docs/OPERATIONS.md) |
| Diagnose a stopped or unavailable session | [Troubleshooting](docs/TROUBLESHOOTING.md) |
| Report a problem privately or publicly | [Support](SUPPORT.md) · [Security](SECURITY.md) |

## Distribution & preview status

This is the official **distribution and documentation** repository. The application is proprietary; its source master is not published here. GitHub's automatic **Source code** archives contain repository documentation, not the Windows application.

6.10.0 Preview 1 passed automated regression, compiled/installed UI, isolated Qwen CPU installation and Upgrade checks. Browser tests used simulated Facebook pages. Real layouts and customer hardware still need supervised observation; inbox delivery is not verified on every Messenger/Business Suite layout. A submitted count does not prove publication or group approval.

Compiled modules and encrypted resources provide code protection, not an absolute defense against reverse engineering. Internal integrity signatures are not Windows Authenticode; Windows reputation/publisher warnings may remain. No automatic client updater, hosted brain or model-weight training service is included.

Use accounts and content you are authorized to manage, respect group/platform rules, and review AI output.

---

© 2026 **SilverZ.Net** · Developed by **Phạm Hồng Quang**  
[Website](https://silverz.net) · [hello@silverz.net](mailto:hello@silverz.net) · [License](LICENSE.txt)
