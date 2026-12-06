# Install & upgrade

[Documentation](README.md) / Installation

**Current package:** [SilverZAgents 6.11.0 Preview 1](https://github.com/silverznet/SilverZAgents/releases/tag/v6.11.0-preview.1)  
**Platform:** Windows x64 · **Installer:** English graphical EXE, with command-line mode  
**Included extension:** 3.3.2

## Download the correct files

Download **SilverZAgents-6.11.0-preview.1-Setup.exe** and **SHA256SUMS.txt** from the official release. The Windows ZIP is an alternative packaged distribution. GitHub's automatically generated Source code archives are documentation, not the application.

Verify the EXE in PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\SilverZAgents-6.11.0-preview.1-Setup.exe
```

Compare the complete value with SHA256SUMS.txt. Internal payload signatures are separate from Windows Authenticode; publisher/reputation warnings may remain. Check the source and checksum rather than disabling system protections.

## What Setup checks

| Stage | Check |
| --- | --- |
| 1 | Windows architecture and a suitable destination |
| 2 | Visual C++ x64 runtime |
| 3 | WebView2 Runtime, independently of the Edge browser |
| 4 | Compatible Python runtime |
| 5 | Pinned libraries in the application's private dependency environment |
| 6 | Protected application files and runtime verification |
| 7 | Selected Offline model, native CPU startup and a real local response |
| 8 | Final installation readiness |

Compatible components and verified downloads are reused. Missing components are installed when their required terms/permissions are accepted. Unrelated Python installations and personal browser profiles are preserved.

The compiled application requires **CPython 3.14.10 or a compatible newer 3.14 patch, x64, with pip and Tk**. Python 3.15/3.13, debug and free-threaded builds do not satisfy this native ABI. Setup may install a private compatible runtime while leaving your existing Python untouched.

## License required

Obtain a SilverZ license key before installing or upgrading. The protected client opens an activation screen before the main application. One license is bound to one PC, using a hashed SMBIOS identifier and a Windows non-exportable device key (TPM where supported, software provider fallback). Activation may require Windows administrator approval to initialize the machine-wide store.

Plans: Monthly, Yearly, Lifetime and Giveaway (six months). Initial activation requires Internet. A signed local lease allows up to three days offline after successful validation, within the license term. Expired/revoked or invalid-device licenses cannot open the main app. Registry storage alone does not create an entitlement. Contact [hello@silverz.net](mailto:hello@silverz.net) for activation support.

## New installation

1. Run the EXE and select a dedicated writable folder, for example `D:\Program Files\SilverZAgentsClient`.
2. Review prerequisite detection and any required runtime-license consent.
3. Select the Offline model. Fresh installation defaults to **Qwen3 4B**.
4. Allow time and disk space for separate dependency/model downloads.
5. Wait for successful completion. Model files existing on disk are not enough: Offline setup must also pass CPU startup and inference.
6. Launch and activate using your license key, then enable the extension in each intended browser profile, then follow [Quick start](GETTING-STARTED.md).

Setup is an online bootstrap installer, not an offline bundle of every dependency and model. Do not install into a browser profile directory or the developer source master.

## Upgrade an existing client

Stop jobs and **exit the app fully**. Select the existing installation folder. Setup checks its signed installation metadata and presents **Upgrade**.

The default **Keep current model · verify / repair files** choice retains the selected family, reuses verified files and repairs missing downloads. An explicit different model choice changes selection. Settings and application data are retained; back up important data locally first.

After completion, **Reload extension 3.3.2 in every participating browser profile**. Begin with a small supervised session. Updates are manual; this preview does not auto-update from GitHub.

## Offline model choices

| Setup choice | Separate downloads |
| --- | --- |
| Qwen — fresh default | Qwen3 4B text model and llama.cpp runtime |
| DeepSeek | DeepSeek R1 Distill Qwen 1.5B and runtime |
| Vision | Gemma 3 4B, image projector and runtime |
| Keep current | Verify/repair the existing selected model on Upgrade |
| Skip model installation | No model setup check; install/repair from the Offline panel later |

Keep Internet connected and allow several GB for model/dependency storage. Model speed depends on hardware and configuration. [Model guide](MODELS.md)

## Command-line installation

Inspect without installing:

```cmd
SilverZAgents-6.11.0-preview.1-Setup.exe --validate --dir "D:\Program Files\SilverZAgentsClient"
SilverZAgents-6.11.0-preview.1-Setup.exe --diagnose --dir "D:\Program Files\SilverZAgentsClient"
```

After reviewing the [Python license](https://docs.python.org/3/license.html) and [Microsoft runtime terms](https://visualstudio.microsoft.com/license-terms/), explicitly accept required-runtime terms if needed:

```cmd
start /wait "" SilverZAgents-6.11.0-preview.1-Setup.exe --quiet --dir "D:\Program Files\SilverZAgentsClient" --model auto --accept-python-license --accept-vc-license --no-shortcut --log "D:\SilverZAgents-setup.log"
echo Exit code: %ERRORLEVEL%
```

| Option | Meaning |
| --- | --- |
| `--model auto` | Fresh Qwen default; retain/repair current model on Upgrade |
| `--model qwen\|deepseek\|vision\|none` | Explicit model choice |
| `--python "PATH\python.exe"` | Nominate an existing compatible interpreter |
| `--no-shortcut` | Skip the desktop shortcut |
| `--log "PATH"` | Choose the setup log |

Use `start /wait` in CMD or `Start-Process -Wait -PassThru` in PowerShell when checking completion. A returned shell prompt alone does not prove setup finished.

Exit **0** means success, **3010** means restart required and rerun Setup, and **1** means setup failure. Administrator approval may be needed for Microsoft runtimes.

## Logs & repair

Default setup log: `runtime/setup.log`. Offline setup health: `data/setup-model-health.json` and `data/setup-model.log`.

If setup fails, retain verified downloads and the log; correct the reported requirement and rerun. Do not delete application data or copy replacement DLLs from random websites.

[Startup/model troubleshooting](TROUBLESHOOTING.md) · [Support](../SUPPORT.md)
