# Workflows and limits

## Free interaction · one profile

Select **Interaction only** and the intended Home, Groups or Combined Home / Groups scope. The worker reads current post text, available media context and relevant comments; AI generates one response. Prepared content can be used instead.

Configure reactions, Comment, optional Reply/Follow, content preferences and cycle limits. Reply targets other people's comments, not the signed-in account's own comment. Random Reply samples posts according to configuration; it does not require a reply on every post.

An acknowledged Enter means Done for Comment/Reply; the worker does not wait to prove publication. Temporary Local Brain, popup/control and read failures reload the owned task tab and skip the failed item. Temporary reload timeouts wait briefly and retry recovery. Recovered-error totals alone do not end an interaction session. Recorded submissions are retained. Exact tab/post/editor targeting, protection of user drafts, Stop and no-replay of uncertain input remain.

Unreadable context, unavailable controls, restrictions and technical failures may skip an item. Failed items are counted separately, not as submitted posts. Layouts and inference are not guaranteed on every live page.


### Combined Home / Groups

Under **Task → Work & scope**, choose **Combined Home / Groups**. Drag the Home percentage
slider; Groups receives the remainder. **50/50** restores balance. Settings save automatically.

For a 20-post cycle, 30% Home means **6 Home + 14 Groups**. Main-post counts determine the
quota; Replies have separate counters. Odd totals round Home half up, leaving the exact remainder
for Groups. A 0% or 100% setting skips the zero-quota destination. A time-based cycle shares its
original total duration between both phases.

The worker runs Home first, then Groups in the same task tab. It retains prepared-content order,
session limits and its recovery budget across the transition. Stop, rest, global cutoffs and fatal
errors prevent the next phase. Feed exhaustion can end below the requested quota; missing posts
are not counted or automatically added to the other destination. Active settings are frozen at
start, so edits affect subsequent runs. Existing Home-only and Groups-only choices remain.

## Group publishing · licensed

Provide the explicit target group list, content source and limits. Text can come from supplied .txt files; images from the selected folder. Supported choices include text, images/multiple images, text + images, URLs and configured Facebook Share flows.

Choose posts per group, order/repetition and scheduling. The task should use your configured material and targets; it does not authorize publishing to arbitrary groups.

Group-management tools can list joined groups, search by keyword/member criteria and handle configured join/leave selections. Review selected targets before consequential membership actions. Listing restricted groups is a separate local diagnostic feature, not a live membership tool.

## Group discovery and inventory · licensed

Open **Group management → Find & join groups** to search Facebook for new groups. Enter one keyword phrase per line, a minimum member count and search/request/time limits. Choose **List only** to review candidates without joining, or **Find and auto-join** for configured eligible groups. Groups below the threshold can be retained for review.

Optional membership-question handling uses the answer information you supply. Requests needing missing facts remain for review. Enable agreement to group rules only if you want that choice applied. A sent request may be pending; pending or uncertain results are never represented as approved membership or automatically resubmitted.

The joined-group inventory is separate. **Search saved groups** filters the local inventory; it does not discover new groups. **Export .txt** saves every group URL matching the current filter across all pages, one URL per line. Review selected groups before leaving.

## Page/Profile management · licensed

Assign the correct Page/Profile and relevant Business Suite destination to the connected account. Configure whether to inspect notifications, handle post comments and check messages.

Comment handling can react and reply to other people's comments. Optional messaging uses configured business context/FAQ and the current conversation. Keep that data accurate; ambiguous or unavailable conversations can require manual handling.

Management context/private caches are separate from generated public-comment sharing. Messenger and Business Suite layouts can differ; live inbox behavior is not certified for every layout.

## Multi-function and multiple profiles · licensed

Selected functions may use separate owned tabs within a connected profile. Connected profiles/browsers can operate concurrently. Do not treat one shared active tab as several independent jobs.

Each profile can inherit Global cycle/stop settings or override supported values. The effective limits are frozen when its job begins; subsequent settings edits apply to later work. Global and individual progress are distinct. Hardware and one Local model's queue can limit throughput.

## Session controls

- **Play:** start a configured session when connection and brain are ready.
- **Pause:** request a pause at a safe boundary; in-flight work may finish.
- **Resume:** continue after a confirmed pause.
- **Stop:** cancel further work; it cannot undo a submitted input.

Minutes/items, one run/loops, refresh cycles and scheduled breaks bound the job. Paused wall time still counts toward time limits. A ready brain does not start social work on its own.

## Monitoring

Activity reports submitted posts/replies and failures, per-profile progress, selected model and timings. Unknown totals/readings must remain unknown rather than fabricated completion.

Restricted group history uses recorded UI notices and retained task URLs. **Clear list**, while idle, removes recorded group URLs only. It preserves failure counters/receipts/logs and does not leave or unblock a group.

[Quick start](GETTING-STARTED.md) · [Management details](MANAGEMENT.md) · [Troubleshooting](TROUBLESHOOTING.md)

