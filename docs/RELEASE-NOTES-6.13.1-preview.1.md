# SilverZAgents 6.13.1 Preview 1

Released 2026-12-19. Windows x64 maintenance preview.

## Fixed
- Improved interaction continuity after temporary Local Brain, popup and control failures.
- Preserved completed submissions when optional Reply or cleanup fails.
- Removed cumulative recovered-error stops from the interaction workflow.
- Improved recovery from missing post links and temporary F5 timeouts.

## Changed
- Unified interaction recovery across Offline, Online and Hybrid.
- Kept acknowledged Enter as completion, with no delivery-confirmation wait or replay of uncertain inputs.
- Retained Pause/Stop, configured session limits and protection of the owned task tab.

## Install or upgrade
Stop jobs and fully exit SilverZAgents. Download Setup.exe, run it and select the existing installation folder to Upgrade. Reload extension 3.3.4 in each intended browser profile. Fresh setup downloads the default Qwen model separately and checks Offline readiness. Online requires your own API keys.

## Notes
Submitted actions do not establish Facebook publication. Model availability, hardware and live page layouts vary. Connection, account verification or user-draft issues may still require attention. Hybrid retains its existing single-response routing; this update improves the shared interaction workflow. Updates are manual. Single-profile Interaction only remains free; paid modules require activation. Windows publisher/reputation warnings may remain.
