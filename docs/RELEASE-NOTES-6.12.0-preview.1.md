# SilverZAgents 6.12.0 Preview 1

Released 2026-12-14. Feature preview; not designated a Big Update.

## Added
- Combined Home / Groups interaction with a 0–100% Home slider, default 50/50 and quick balance reset.
- Per-destination quota preview and progress within one unchanged cycle budget.
- Browser/profile ratio inheritance with frozen settings for each started job.

## Changed
- Home and Groups run sequentially in the same owned task tab. A 20-post cycle at 30% is 6 Home + 14 Groups.
- Time cycles retain one final deadline; prepared-content position and recovery budget continue across phases.
- Refined allocation controls, true-value track fill, endpoints and English/Vietnamese labels.

## Fixed
- Prevented extra phase launch after Stop, rest, fatal errors or global time/post cutoffs.
- Kept early feed exhaustion below target rather than presenting false completion.
- Preserved explicit accessible slider labels and isolated per-profile allocation details.

## Install or upgrade
Download the Setup EXE and SHA256SUMS.txt from this release. Stop jobs and fully exit the app.
Choose the existing installation folder and Upgrade. Fresh setup downloads the default Qwen model
separately and checks the CPU runtime/model. Extension remains 3.3.4; reload it in each intended profile.
Updates are manual. Single-profile Interaction only is free; paid modules retain license enforcement.

## Verification
146 source Core/renderer checks, 66 installer/runtime/health checks and 74 protected-client UI checks passed; 127 native modules/resources verified. JavaScript syntax, 320 Python files and the protected runtime catalog passed.

Fresh default-Qwen installation and real CPU inference passed. Upgrade from 6.11.1 Preview 1 preserved fixture settings byte-for-byte and synthetic data; master settings were unchanged. Verified caches and an existing compatible Python were reused, not a clean-PC/full-network or every-hardware certification.

## Known limitations
Combined scope has isolated production-workflow and renderer coverage; live Facebook acceptance of
the combined route has not been performed. Hardware, model accuracy and live layouts vary.
Submitted means acknowledged Enter, not confirmation of publication or approval. Internal payload
protection is not Windows Authenticode; publisher/reputation warnings may remain.
No proprietary source, keys, account data, settings or customer logs are published. Automatic Source
code archives contain public documentation only. No automatic updater or hosted root service is included.

Support: [hello@silverz.net](mailto:hello@silverz.net) · [SilverZ.Net](https://silverz.net)
