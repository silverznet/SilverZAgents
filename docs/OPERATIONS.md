# Local operational experience · 6.8

SilverZAgents 6.8 adds a small, bounded experience layer for its existing workflows. It does not train the model, browse the Internet for knowledge, write new automation code, or create a hosted brain.

## What changes during use

When a draft is rejected, the existing checks provide a correction. The application records one anonymous outcome after the corrected draft passes all applicable checks, including uniqueness acceptance. After at least two validated corrections and more passes than failures for a category, a fixed, reviewed instruction may be included from the first drafting request.

A validated draft is not a sent comment, confirmed Facebook delivery or group approval. Failed, skipped and unknown outcomes do not become successful-send examples.

Operational decisions classify failures before browser recovery. Identity/account restrictions, unsent drafts and exhausted providers are not repaired by blindly refreshing Facebook. Existing STOP, limits, strict ordering and no-replay rules remain authoritative.

## Data and controls

The new `operational_evidence_v1` table in `data/knowledge.sqlite3` contains only fixed situation/action categories and bounded pass/fail counters. It has no account/profile IDs, URLs, post/message text, raw exceptions or images. Other existing application history/logs are separate and may contain task context; review them before sharing.

This layer follows the existing local knowledge-assistance setting (`knowledge_enabled`). Turning that assistance off disables new operational lookup/recording. The new table is excluded from existing shared-knowledge upload batches, even if knowledge sharing is enabled. It remains on the user's PC.

Unavailable or damaged experience storage falls back to the normal workflow. Stored rows cannot supply executable commands, replacement selectors or arbitrary prompts. User browser profiles and sign-ins remain browser-owned.

## Expectations

Experience selects reviewed drafting advice; it cannot remove quality checks, increase retries, recover every Facebook layout, or guarantee lower latency. A text-only model does not gain image vision from these counters. Measure small supervised sessions on the actual PC.

Updates remain manual. Stop jobs and the local model, exit fully and run the official installer in the existing client directory, choosing Upgrade. Reload extension 3.2.0 in the intended browser profiles.
