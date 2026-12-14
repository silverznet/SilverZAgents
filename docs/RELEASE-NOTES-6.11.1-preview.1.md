# SilverZAgents 6.11.1 Preview 1

Maintenance update · 14 December 2026

## Home interaction and recovery

- Select **Interaction only → Task → Scope → Facebook Home** to work exclusively on Home.
- Group batch/time refresh settings stay inactive on Home. Home refreshes at the end of a cycle or during safe error recovery.
- Generic Home recovery refreshes in place. A nonfatal final-refresh timeout is logged without restarting completed social work.
- Exact target, own-comment exclusion, draft protection, Stop/Pause and no replay of uncertain sends remain enforced.

## Restricted-group history and interface

- Native declined-comment notices are recorded with restricted-group history. Clear list removes recorded group URLs while preserving error counters and receipts.
- Refined scope guidance, disabled labels, Activity logs and restriction screens in English and Vietnamese.
- Extension **3.3.4** improves background-tab readiness; reaction-palette positioning and fresh profile metadata were corrected.

## Install or upgrade

Download the **Setup.exe** asset and **SHA256SUMS.txt**. Stop jobs and exit the app fully, then choose the existing installation folder to **Upgrade**. Reload the bundled extension in every intended browser profile. The Windows ZIP is an alternative package; automatic Source code archives contain public documentation only.

Fresh setup downloads the default Qwen model separately and checks its runtime. Offline model selection remains available. Existing settings and local data are retained on upgrade. Updates are manual.

Single-profile **Interaction only** is free. Group publishing, management and multi-profile/browser orchestration require a valid license. The app opens without activation.

## Preview limitations

An observed real Edge Home session submitted **25 primary comments and 6 Replies** without Group batch refreshes. Its old loaded worker timed out confirming the final F5; the subsequent recovery and final-refresh corrections have regression coverage, with live acceptance of those corrections still pending. No true declined-comment notice occurred in that session, so real rejection capture remains unverified.

Submitted counts mean acknowledged Enter, not proof of Facebook publication or approval. Browser layouts, networks, hardware and model output can vary. Code protection and internal payload integrity are not Windows Authenticode; Windows publisher/reputation warnings may remain.

No master source, customer settings, account/cookie data, keys, logs or knowledge databases are published. No automatic updater, hosted root service or model-weight training service is included.

## Verification

- 102 source Core checks and 23 installer/runtime-policy checks passed.
- 127 native modules/resources and 59 compiled-client UI checks passed.
- Final EXE: isolated fresh default-Qwen setup and actual CPU inference passed. Upgrade from 6.11.0 Preview 2 preserved fixture settings byte-for-byte and synthetic local data; developer settings were unchanged.
- Tests reused verified dependency/model caches and an existing compatible Python. This is not a clean-PC/full-network or every-hardware certification.

Support: [hello@silverz.net](mailto:hello@silverz.net) · [SilverZ.Net](https://silverz.net)
