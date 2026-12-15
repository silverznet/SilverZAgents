# SilverZAgents 6.13.0 Preview 1

Released 2026-12-15. Windows x64 feature preview.

## Added
- Keyword-based group discovery with member thresholds, review options and configurable search/join limits.
- Optional membership-question handling based on supplied answer information.
- Plain-text export of the filtered joined-group inventory.

## Improved
- Clearer group-discovery settings, result statuses and paginated lists.
- Interaction recovery for supported popup/control failures on the owned task tab.
- Comment/Reply flow completes on acknowledged Enter without waiting for Facebook delivery confirmation.

## Fixed
- Prevented popup cleanup failures from discarding recorded interaction progress.
- Kept uncertain or failed inputs from being automatically replayed during recovery.
- Preserved Stop, session limits and user-draft protections across recovery.

## Install or upgrade
Download the Setup EXE and optional SHA256SUMS.txt. Stop jobs, fully exit SilverZAgents, run Setup and select the existing folder to Upgrade. Reload extension 3.3.4 in each intended browser profile. Fresh setup downloads the default Qwen model separately and verifies Offline readiness; Online requires your API keys.

## Notes
Submitted actions do not establish Facebook publication or membership approval. Model quality, hardware and live page layouts vary. Updates are manual. Single-profile Interaction only remains free; other modules require a valid license. Core modules are protected; Windows publisher/reputation warnings may remain.
