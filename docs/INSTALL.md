# Install, repair or upgrade

Current distribution: **6.11.0 Preview 2**, Windows x64, extension **3.3.3**.

## Downloads

Use the [current GitHub release](https://github.com/silverznet/SilverZAgents/releases/tag/v6.11.0-preview.2):

- **SilverZAgents-6.11.0-preview.2-Setup.exe** — recommended installer.
- **SilverZAgents-6.11.0-preview.2-Windows.zip** — alternative distribution containing Setup and protected payload.
- **SHA256SUMS.txt** — hashes for both downloads.

GitHub's Source code archives are documents, not the application. ZIP does not bundle all dependencies or models for a first-time offline installation.

## Before installing

Stop jobs and exit SilverZAgents fully. Keep an Internet connection for missing prerequisites, pinned libraries and model files. Choose an application folder with enough free space for dependencies and the selected model; avoid unusually long paths. You do not need to remove your existing Python.

Compare the downloaded file's SHA-256 with SHA256SUMS.txt, for example in PowerShell:

```powershell
Get-FileHash .\SilverZAgents-6.11.0-preview.2-Setup.exe -Algorithm SHA256
```

## Guided setup

The English wizard detects an installed copy and offers **Upgrade**. Select the existing application folder to keep its settings and data. On a new installation, choose the destination and model option.

Setup checks these stages before reporting completion:

1. Windows x64, destination and signed payload.
2. Microsoft Visual C++ x64 prerequisites.
3. Microsoft Edge WebView2 runtime.
4. Compatible Python, pip and Tk. Compatible Python is reused; incompatible installations remain unchanged and the app uses a compatible runtime.
5. Pinned application libraries, including windows-use.
6. Protected application files and runtime.
7. Selected Offline model and CPU startup/inference health.
8. Verified completion and optional shortcut.

The protected client requires the compatible Python 3.14 x64 ABI, patch 3.14.10 or later, with pip/Tk, without a debug/free-threaded build. A different Python series does not satisfy that ABI requirement.

Fresh setup defaults to **Qwen**, downloaded separately. Model options include Qwen, DeepSeek, supported vision, or no Offline model. An upgrade preserves the existing model choice when using the automatic option. If model verification fails, setup must not report a completed installation; inspect its logs and retry after resolving the reported requirement.

These checks cannot certify every PC, security product or GPU driver.

## Command-line installation

```cmd
SilverZAgents-6.11.0-preview.2-Setup.exe --quiet --dir "D:\Apps\SilverZAgents" --model qwen
```

Use the same destination for an upgrade. Other model choices: `deepseek`, `vision`, `none`; `auto` is the default. The no-model option is appropriate if you intend to configure Online API access. Quiet setup may stop if a prerequisite needs elevation or a restart. Read the setup result/log rather than assuming that closing the window means success.

## Browser connection

Load the installed **extension** folder using the browser's extension-management page and Developer mode. Enable it only in profiles you intend to use. Reload extension **3.3.3** in every participating profile after an upgrade.

Open Facebook in the existing signed-in browser profile. SilverZAgents does not create a replacement profile or request cookies/passwords. The extension connection/readiness does not start a task.

## Free and licensed use

The app opens without a key. Single-profile **Interaction only** is free. Activate a license in Settings for paid modules and multi-profile/browser operation.

Paid licenses are bound to one PC: Monthly, Yearly, Lifetime or six-month Giveaway. Initial activation requires Internet; verified licensed use has up to three days of offline grace within the license term. Contact [hello@silverz.net](mailto:hello@silverz.net) for licensing help.

## Repair and support

Rerun Setup against the same destination after a failed installation; keep downloaded files so they can be reused where valid. Do not manually replace system DLLs or delete browser profiles.

Useful diagnostics: `runtime/setup.log`, `data/setup-model-health.json`, `data/setup-model.log`, and the application's exported error report. Review reports for sensitive text before sharing them privately with support.

Internal integrity signatures are not Windows Authenticode. Publisher/SmartScreen warnings may remain; this release does not claim to eliminate them.

[First session](GETTING-STARTED.md) · [Troubleshooting](TROUBLESHOOTING.md)

