# Workflows & run control

[Documentation](README.md) / Workflows

Use explicit scope, content and limits for each session. The Agent operates through the browser extension on existing signed-in tabs; it does not need a Facebook API token or exported cookies.

## Interaction

Choose Home or Groups as independent interaction scopes. Configure reactions/comments and optionally Follow or Reply to other people's comments.

Prepared text is used literally. Contextual AI reads available authored text and supported media/discussion evidence, matches the source language and validates the draft before input. Missing or ambiguous evidence can stop preparation; the Agent does not manufacture context to satisfy a count.

Optional Reply has its own configured quantity. Own comments and changed/ambiguous targets are excluded by ownership/target checks. Visible comments are not assumed to be chronologically newest unless ordering is confirmed.

## Group publishing

Supply the group list, content source, image folder where applicable and posts-per-group count. Supported modes include status, images, multiple images, combined text/images, URLs and supported Share flows.

Review destinations and prepared content before starting. Submission is not proof of publication or group-admin approval. Private groups, changed dialogs and unsupported Share layouts may need manual handling.

Joined-group inventory supports local filtering and selecting publishing targets. Leaving groups is a distinct reviewed action: inspect the selected list and consent before a batch. Keyword discovery and automatic group joining are not part of this release.

## Page / Profile management

Select management-only or an available combined routine, assign the exact asset to each connection and choose inspect/draft/auto handling. Inbox is a separate default-off choice.

[Management guide](MANAGEMENT.md) explains identity, knowledge, delivery and Done behavior.

## Multiple profiles

Use explicitly connected profiles across the intended browsers. Each job retains its own connection, state, progress and limits. A profile can inherit global stop conditions or override supported parts.

Settings are frozen when the job begins. Changes in the panel apply to future work rather than silently changing an active job. Use Activity's selected profile to inspect job details instead of relying only on a combined total.

## Limits, loops & rest

Choose one run or repeated cycles, then define time or item limits and any scheduled breaks. Global session limits remain active across composed phases. Error/guard handling takes priority; time limits take priority over a simultaneous item cap.

An incomplete or blocked action is not converted into a successful interaction. Management totals can include inspected events and saved drafts as well as submissions; review their separate Activity outcomes.

Refresh/navigation happens only within the configured owned workflow. Provider outages, account restrictions, uncertain sends and user drafts must not be treated as reasons to blindly Home/F5 and replay input.

## What “done” means

| State | Interpretation |
| --- | --- |
| Prepared / draft | Text is available; it has not been sent |
| Submitted Comment/Reply | Enter was acknowledged; no publication polling |
| Uncertain | Delivery is unknown; inspect manually before considering another send |
| Management Done | The supported UI workflow verified completion of visible work |
| STOP / blocked | No authority to continue content actions |

The cursor decoration lives in the working tab. The extension releases its working debug/overlay state on rest/end while retaining connection readiness for a new explicit session. Background tests cover Chrome/Edge synthetic pages, not every minimized-browser or gaming-load condition.

[Quick start](GETTING-STARTED.md) · [Troubleshooting](TROUBLESHOOTING.md)
