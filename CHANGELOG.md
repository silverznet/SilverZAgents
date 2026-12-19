# Changelog

Notable changes are grouped by type. New entries use ISO 8601 dates and versioned comparison links. Historical entries retain their original descriptions.

## [6.13.1-preview.1] - 2026-12-19

### Fixed
- Improved interaction continuity after temporary Local Brain, popup and control failures.
- Preserved completed submissions when optional Reply or cleanup fails.
- Removed cumulative recovered-error stops from the interaction workflow.
- Improved recovery from missing post links and temporary F5 timeouts.

### Changed
- Unified interaction recovery across Offline, Online and Hybrid.
- Kept acknowledged Enter as completion, with no delivery-confirmation wait or replay of uncertain inputs.
- Retained Pause/Stop, configured session limits and protection of the owned task tab.

## [6.13.0-preview.1] - 2026-12-15

### Added
- Keyword-based group discovery with member thresholds, review options and configurable search/join limits.
- Optional membership-question handling based on supplied answer information.
- Plain-text export of the filtered joined-group inventory.

### Improved
- Clearer group-discovery settings, result statuses and paginated lists.
- Interaction recovery for supported popup/control failures on the owned task tab.
- Comment/Reply flow completes on acknowledged Enter without waiting for Facebook delivery confirmation.

### Fixed
- Prevented popup cleanup failures from discarding recorded interaction progress.
- Kept uncertain or failed inputs from being automatically replayed during recovery.
- Preserved Stop, session limits and user-draft protections across recovery.

## [6.12.0-preview.1] - 2026-12-14

### Added
- Combined Home / Groups interaction with a 0–100% Home slider, default 50/50 and quick balance reset.
- Per-destination quota preview and progress within one unchanged cycle budget.
- Browser/profile ratio inheritance with frozen settings for each started job.

### Changed
- Home and Groups run sequentially in the same owned task tab. A 20-post cycle at 30% is 6 Home + 14 Groups.
- Time cycles retain one final deadline; prepared-content position and recovery budget continue across phases.
- Refined allocation controls, true-value track fill, endpoints and English/Vietnamese labels.

### Fixed
- Prevented extra phase launch after Stop, rest, fatal errors or global time/post cutoffs.
- Kept early feed exhaustion below target rather than presenting false completion.
- Preserved explicit accessible slider labels and isolated per-profile allocation details.

### Verification
- 146 source Core/renderer checks, 66 installer/runtime/health checks and 74 protected-client UI checks passed; 127 native modules/resources verified.
- Fresh default-Qwen installation and real CPU inference passed. Upgrade from 6.11.1 Preview 1 preserved fixture settings byte-for-byte and synthetic data; master settings were unchanged. Verified caches and an existing compatible Python were reused, not a clean-PC/full-network or every-hardware certification.

### Known issues
- Combined scope has not yet had a live Facebook acceptance run. Enter receipts do not establish Facebook publication.
- Hardware/model/layout compatibility varies. Windows reputation warnings can remain.

## [6.11.1-preview.1] - 2026-12-14

### Added
- Local history of native Facebook declined-comment notices alongside restricted-group records. Clear list preserves receipts and error counters.

### Changed
- Home-only interaction refreshes at cycle completion or safe error recovery; Group batch/time settings are inactive on Home.
- Refined scope guidance, disabled-control labels, Activity logs and restriction screens in English and Vietnamese.
- Consolidated failure categories and availability checks while preserving exact-target, self-Reply, draft, Stop/Pause and no-replay protections.

### Fixed
- Reaction-palette scrolling that could dismiss the control before clicking.
- Stale profile metadata at the start of a new run.
- Background-tab readiness reporting in extension 3.3.4.
- Home recovery detours and repeated recovery after nonfatal final-refresh timeouts.
- A prepared-scope shortcut that could bypass Home publication exclusion.

### Verification
- 102 source Core checks, 23 installer/runtime-policy checks and 59 compiled-client UI checks passed; 127 native modules/resources verified.
- Final EXE fresh Qwen installation and real CPU inference passed. Upgrade from 6.11.0 Preview 2 preserved fixture settings byte-for-byte and synthetic data; developer settings were unchanged.
- Verified caches and existing compatible Python were reused. This is not clean-PC/full-network or every-hardware certification.

### Known issues
- A real Edge session submitted 25 primary comments and 6 Replies. Its old loaded worker timed out confirming final F5; subsequent corrections have regression coverage, with live acceptance still pending.
- No true declined-comment notice occurred in that session; real rejection capture remains unverified.
- Submitted counts mean acknowledged Enter, not Facebook publication or approval. Windows reputation warnings may remain; internal protection is not Windows Authenticode.

## 6.11.0 Preview 2 · 12 December 2026

- Free single-profile Interaction only; app launch no longer requires activation. Paid workflows and multi-profile/browser orchestration retain license enforcement.
- One plain-text contextual response without a separate AI reviewer/response-approval pipeline. Exact target/editor/self and no-replay boundaries remain.
- AI-written Comment/Reply saved locally at composition and retrieved as up to two short writing references; explicit default-off text-sharing consent and signed incremental root protocol prepared. No hosted root service or model training.
- Refined Light/Dark support, loading/motion and restricted-group history.
- Added Clear list for restricted group URLs while retaining error counters, receipts and logs.
- Corrected the protected client catalog to include the new restricted-group UI and generated-memory modules.
- Extension 3.3.3. English Install/Upgrade retains prerequisite/model checks and separate default Qwen download.

Earlier entries below describe their historical releases. Their startup-license and response-approval descriptions do not describe Preview 2.

Historical release notes follow. Use the [current download](https://github.com/silverznet/SilverZAgents/releases/tag/v6.12.0-preview.1) or the [documentation](docs/README.md). Historical entries do not mean older installers remain available for download.

## 6.11.0 Preview 1 — 2026-11-30 · Big Update · Workflow reliability

- Comment and Reply finish on acknowledged Enter; submitted progress is recorded before optional work, without waiting for Facebook publication visibility.
- Improved source-language handling, Reply ownership/target checks and optional newest-comment ordering with a bounded visible-discussion fallback.
- Extension **3.3.2** restores owned background focus and read-only reconnection without changing your foreground tab or replaying input.
- Exact unavailable-content reaction errors are distinguished from uncertain sends and account restrictions.
- STOP revokes active browser leases; management respects shared time/item budgets, provider failures and draft accounting. Autosave and polling races are corrected.
- Shared conversational openings alone no longer classify unrelated comments as duplicates; source, language and real duplicate checks remain.
- Updated compact session overview, group pagination and profile/session Activity presentation; existing English Upgrade and separate default Qwen download retained.


## 6.9.0 Preview 1 — 2026-11-29 · Big Update · Always Live and joined groups

- Application-owned Always Live brain: opening wakes the selected brain; STOP, rest and minimize keep it awake; full exit stops the owned local runtime. Tasks require readiness.
- Correct provider/Reply failure handling: preserve completed primary work and prevent repeated Home/F5 recovery. One bounded inference-only CPU recovery after a confirmed exited local service; no replay of Facebook writes.
- Read joined groups through the connected browser, filter the local inventory and select groups for the publishing list. Reviewed departures require explicit consent, frozen targets and uncertainty checks.
- Approved SilverZ Glass interface, Core-driven session-logo readiness indicator and clearer group inventory/batch actions, with Vietnamese/English, Light/Dark and reduced-motion support.
- English Upgrade installer, eight-stage prerequisite checks, separate default Qwen download and actual CPU inference verification retained. Extension remains **3.2.0**.

Joined-group inventory does not include keyword discovery or automatic joining. Departures are user-reviewed and are never automatically retried after an uncertain outcome. Missing rows do not prove departure. Online readiness is a last-check result and a startup/configuration test may use tokens. No automatic client updater or hosted service added.

## 6.8.1 Preview 1 — 2026-11-29 · Installer reliability and interface polish

- Eight-stage installation checks Windows/destination, Visual C++ x64, WebView2, compatible Python, pinned libraries, protected application, selected Offline model and final readiness.
- Reuse compatible installed prerequisites and verified downloads; preserve unrelated Python installations, browser profiles, settings and model selection.
- Install missing WebView2 and required Visual C++ from official Microsoft sources after runtime-license consent, with publisher-signature checks and explicit restart handling.
- Short temporary paths reduce dependency-install failures on long Windows user paths.
- Offline setup requires native CPU startup and a real local model response, rather than file presence alone. Silent crashes retain diagnostic exit codes.
- Updated SilverZ colors, restrained motion and About/contact presentation; extension remains **3.2.0**.

## 6.8.0 Preview 1 — 2026-11-29 · Big Update · Local operational experience

- Safety-first operational decisions distinguish draft, identity, provider and browser failures before recovery.
- Local anonymous outcome counters help select reviewed drafting guidance after repeated validated corrections. This is not model training, autonomous code changes or Internet collection.
- Multi-browser selections survive delayed/partial extension reconnection and autosave.
- STOP revokes browser commands before worker termination, wakes extension polling promptly, and ignores late activity from stopped jobs.
- Improved draft correction, image/text semantic checks and short English-language recognition; short optional Reply sources are filtered before AI calls.
- Reaction hover rechecks stable control coordinates. Prepared content, user speed settings and no-replay guards remain intact.
- Correct Online fallback reporting: a handled Gemini error is not presented as terminal when the next configured provider succeeds.
- English Upgrade installer, fresh Qwen default, retained settings/model selection and extension **3.2.0**.

Local operational counters are not uploaded by the shared-knowledge sync. Existing knowledge assistance controls whether this memory is used. No hosted brain, automatic updater or model-weight training is included. Submitted counts are not proof of public visibility. All live Facebook/browser layouts still need supervised observation.

## 6.7.4 Preview 1 — 2026-11-28 · Dashboard and stability

- Refreshed current-progress dashboard, clearer navigation and a prominent Run/Stop action.
- Separate submitted-Reply counters per profile/session, deduplicated by opaque receipts; primary-post counts remain independent.
- Safer Reply handling for nested dialogs, deeply wrapped editors and Facebook-generated author mentions.
- Self-comment exclusion before reactions/Reply and immediately before clicking; preserve existing reactions and user drafts.
- Contextual random comment reactions from configured choices, stronger reaction-label parsing and detailed local diagnostic codes.
- Consistent cycle/session deadlines for interaction, Reply, publishing and Share; quality rejection no longer triggers unnecessary browser refresh.
- English installer with Upgrade, fresh Qwen default and preservation of existing settings/model selection. Extension remains **3.2.0**.

Counters record Core-observed submissions, not confirmed public visibility. Real Facebook/browser layouts still require supervised observation; historical picker failures lacked sufficient detail for complete diagnosis.


## 6.7.3 Preview 1 — 2026-11-28 · Reply hotfix

- Fix selected-comment grounding: the selected comment is now supplied as a comment source rather than post body while preferring a comment anchor.
- Always finalize optional Reply surfaces, including rejected drafts or no eligible targets.
- Restore the configured feed from the known post only, using verified navigation; preserve unrelated-page, draft, authentication and account-restriction guards.
- Keep Like-before-Reply, no-replay receipts, per-comment limits and durable primary-post counts.
- Agent-side fix; extension remains 3.2.0. Includes the previous protected-interface startup hotfix.
- Live stop logs did not contain the actual changed URL; do not interpret synthetic regression coverage as full live-browser certification.


## 6.7.2 Preview 1 — 2026-11-27 · Startup hotfix

- Fix protected-client startup error `brandIcons is not defined`: include the omitted brand_icons.js in the encrypted resource vault.
- Include the existing third-party browser-logo attribution notice in the actual payload.
- Require compiled-interface browser rendering/navigation checks, including real settings and browser/reaction badges.
- Validate HTML/CSS/image dependencies and reject incomplete/obsolete input or module catalogs before packaging.
- Preserve the English Upgrade installer, existing client settings/data and selected-model repair behavior.
- Extension remains 3.2.0. No business workflow or interface redesign added.


## 6.7.1 Preview 1 — 2026-11-27

- English installer and runtime diagnostics, with an explicit Upgrade action for signed installations at the chosen destination.
- Fresh Qwen default; upgrade verifies/repairs the selected offline model while preserving existing configuration. Explicit model selection and skip remain available.
- Preflight replacement-file checks ask users to close an active client before program files are replaced.
- Reply discovery refreshed after the primary comment; broader accessible Reply/Like recognition and bounded discussion expansion.
- Random/count/all-loaded Reply selection (maximum 100), per-comment receipts, uncertain-send guards and independent main-post counting.
- Approved 6.7.1 interface refinements: reaction/browser badges, intrinsic control sizing, alignment and professional explanatory copy.
- Extension remains 3.2.0. Manual updates; no hosted service or commercial activation added.


## 6.7.0 Preview 1 — 2026-11-25 · Big Update

- Approved desktop presentation from 6.7.0-dev.4; existing business workflows retained.
- Compact workspace/session overview and live-job selection using actual job counters.
- Central Play/Stop action, truthful disabled/stopping states and reduced-motion-safe activity feedback.
- Revised navigation, semantic hardware icons/meters, clock, light/dark appearance and compact About.
- Source autosave, frozen profile settings, module execution and browser-owned sessions preserved.
- Qwen remains the default separate model download; optional DeepSeek/Vision/None and compatible-runtime detection retained.
- Extension 3.2.0. No automatic client updater, account/login management or new business workflow added.


## 6.4.0 Preview 1 — 2026-11-23 · Big Update

- Modular workflow execution with versioned registration, isolated options, normalized module counters and shared phase/deadline handling.
- Manage → Groups → Home routine; Business Suite comment handling; default-off Inbox.
- Shared Gemini rotation/admission and verified local-runtime ownership across worker stops.
- Autosave/chooser recovery, missing scope fingerprints, isolated form status and bounded/redacted worker output.
- Default Qwen model installation and optional DeepSeek/Vision/None choices; model setup output/error propagation fixed for unattended setup.
- Latest desktop UI: session overview ring, independent cursor/text colors and segmented hover/focus feedback with reduced-motion support.
- Extension 3.2.0. Existing browser profiles remain user-owned. No auto-updater or hosted brain is included.
- Protected Windows installation and artifact checks are described in the release notes; live Facebook/Messenger and clean-PC coverage remain limited.


## 6.0.0 Preview 1 — 2026-11-21 · Big Update

Includes Core management and the subsequent 6.0.0-dev.2 UI refinements; extension **3.1.0**.

### Page / Profile management
- Interaction-only, management-only and interaction → management modes.
- Explicit Page/Profile assignment for each connected browser profile, with frozen job settings and per-asset processing leases.
- Owned-post comment handling, attributable notification links, and optional inbox checks; inbox defaults off.
- Separate inspect, draft and auto-reply delivery choices for comments and messages.
- Durable event reservations and no automatic replay after an uncertain send; existing user drafts are preserved.
- Read-only encrypted draft and uncertain-send review.

### Content and efficiency
- Built-in contextual-comment rules: source language, AI minimum 50 characters, persistent duplicate protection and media/discussion grounding; literal prepared content is preserved.
- Shared, explicitly approved FAQ/knowledge groups. Exact FAQ reuse avoids AI calls; generated cache remains scoped to the assigned asset.
- Local hardware acceleration choices and one shared local model runtime across jobs.
- Independent Home/Groups interaction scope, optional Follow and random reply handling.

### Interface and privacy
- Grouped management settings, localized friendly choices, retained drafts through in-app selectors and correct processed-item units.
- Private inbox capability is bound to one active pinned connection and removed on idle/stop; no browser account/profile import or automatic identity switching.
- Fresh settings copies prevent assignment changes from mutating factory defaults.

### Known limits
This is a preview, not a guarantee of compatibility with all Facebook layouts. The inbox adapter requires explicit actor, thread and message-direction evidence; unsupported layouts require manual review. Check/draft/Enter counts do not confirm Facebook delivery. No automatic client updates, hosted knowledge service, commercial activation or Windows Authenticode certificate.

## 5.5.1 Preview — 2026-11-19

First public GitHub distribution preview; extension **3.0.3**.

### Reliability
- Wait for the worker output reader before finalizing counters and completion notification.
- Apply Groups/Home navigation consistently to Like-only workflows.
- Serialize legacy publication database migrations across concurrent workers.
- Isolate and serialize atomic JSON writes, with bounded retries for transient Windows file locks.
- Serialize recovery-log rotation and writes across workers.
- Include window, appearance and progress preferences in full settings reset; preserve them during cache cleanup.
- Clear the debugger cleanup error once detach succeeds, while preserving other/manual-stop states.

### Browser and desktop lifecycle
- Restore extension-owned debugger state after service-worker restarts; retry failed detach without attaching while idle.
- Recognize browser branding through user-agent/client hints; support depends on browser behavior/version.
- Minimize to taskbar on X; provide an explicit full-exit action.
- Save window placement separately from task configuration and fit restored bounds to available screens.

### Distribution
- Compiled first-party Python modules, encrypted selected UI/engine resources and signed payload integrity manifests.
- Windows installer with compatible-Python detection, pinned dependency setup and command-line options.
- Public documentation, installation instructions and download checksums.

### Known limits
Public preview: clean-PC installation and all real Facebook/browser combinations are not fully certified. No automatic client updates, hosted knowledge service or commercial license activation. No Windows Authenticode certificate. Prepared/AI submission counts do not guarantee publication or group approval.## 6.11.0 Preview 1 — 2026-12-06 · Big Update

- Compact refreshed Light/Dark workspace, hardware gauges, per-profile progress and Play / Pause / Resume / Stop. Pause retains counts; wall-time limits continue.
- Multiple functions can use distinct owned tabs within a connected profile; browser profiles remain user-owned.
- Hybrid local-first generation with configured Online fallback under one shared deadline.
- Interaction content uses at most two attempts and 60 seconds per item. Invalid content is logged as skipped, never counted as a send; repeated failures remain bounded.
- Reply reactions may recover only after reacquiring the same comment. Enter acknowledgement remains Done; uncertain input is never automatically replayed.
- Client startup now requires activation. One license per PC: Monthly, Yearly, Lifetime or six-month Giveaway; signed offline lease lasts up to three days after validation.
- Extension **3.3.2**, English Install / Upgrade and separate default Qwen download. Existing local settings and application data are preserved.

**Upgrade notice:** obtain a license key before installing. Hardware-specific TPM/UAC activation and every real Facebook layout are not universally certified. Payload integrity signatures are separate from Windows Authenticode. This release does not add automatic updates, model-weight training or a hosted shared-knowledge service.




[6.11.1-preview.1]: https://github.com/silverznet/SilverZAgents/compare/v6.11.0-preview.2...v6.11.1-preview.1

[6.12.0-preview.1]: https://github.com/silverznet/SilverZAgents/compare/v6.11.1-preview.1...v6.12.0-preview.1

[6.13.0-preview.1]: https://github.com/silverznet/SilverZAgents/compare/v6.12.0-preview.1...v6.13.0-preview.1

[6.13.1-preview.1]: https://github.com/silverznet/SilverZAgents/compare/v6.13.0-preview.1...v6.13.1-preview.1
