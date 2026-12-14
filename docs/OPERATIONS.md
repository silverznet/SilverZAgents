# Local knowledge and operational experience

## What is saved

With local knowledge enabled, SilverZAgents saves AI-written **interaction Comment/Reply** immediately after composition, before any send acknowledgement.

The local generated-text store contains the output, language/task metadata, timestamps and occurrence counts. It does not add source posts, images, browser accounts, profiles or credentials. Prepared content is not imported as generated knowledge. Private Page/Profile inbox stores remain separate.

The generated-text database is `data/generated-knowledge.sqlite3` inside the application directory. Existing workflow history and aggregate statistics are separate.

## How it is used

A local full-text lookup selects up to two related references for the next task. Each prompt excerpt is limited to 350 characters. Reply retrieval uses the selected comment, with language/task filtering where known.

These are optional writing examples, not verified facts about the new post. They are not used to approve, reject, score or re-test the response. Stored duplicates are merged for storage only; this never blocks sending a new response.

Local lookup makes no extra AI request. It is retrieval memory, not automatic training. Token/latency savings are not guaranteed for each call.

## Sharing choices

- **Share workflow statistics:** the existing aggregate-count contribution.
- **Share AI-written content:** a separate, default-off consent for generated text.

Enabling text sharing permits past saved and future generated output to sync while idle every 15 minutes when a root URL, pinned public key and connection token are configured. Manual Sync is available. Downloading shared knowledge does not require contributing.

Turning sharing off stops uploads, including pending batches; it does not recall material already received by a server. Without a configured server, content stays local. No hosted root service is provided by this release.

Outbound copies mask common email addresses, phone numbers, links and key patterns. Local originals remain unchanged. Names and other sensitive prose may remain; consider the content before opting in.

## Reliability

Signed, expiring pages protect root imports. Frozen batches and matching receipts prevent duplicate delivery after a lost acknowledgement. Imported root entries do not echo-upload. Transfers are bounded to 20 items/96 KB per batch and 10,000 characters per item; larger outputs remain local.

These are transport/integrity checks, not answer-quality rules.

## Restricted group history

Activity lists groups with recorded commenting restrictions from the current session and local 30-day history. This is not a live permission check.

**Clear list** is available when a session is stopped. It clears recorded group URLs from the list while retaining failure counters, receipts and logs. A newly observed restriction may appear again. It does not leave/unblock a Facebook group.

[Privacy](PRIVACY.md) · [Troubleshooting](TROUBLESHOOTING.md)



## Home-only interaction (6.11.1)

Choose Interaction only, then Task > Scope > Facebook Home. Agent works on Home without switching to Groups. Group batch/time refresh settings are inactive; Home refreshes at cycle completion or safe error recovery. Unknown sends, user drafts, unexpected dialogs and changed targets still stop safely. A nonfatal final refresh timeout is reported without replaying completed tasks.

Restricted-group history includes native declined-comment notices observed while reading or cleaning up a task. It is a record of observed notices, not a live membership/restriction check. Enter is counted as submitted; no wait for approval or publication is added.
