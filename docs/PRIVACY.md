# Data and privacy

## Browser sign-in stays in the browser

SilverZAgents works with tabs in browser profiles you have already signed into. It does not import browser profile files, cookies, passwords or Facebook accounts.

The extension reports task-tab connection metadata and performs configured worker operations. Enable it only in intended profiles. Connection readiness does not authorize new tasks or start work automatically.

## Task processing

To operate, the worker reads current task context such as visible post text, selected comments and supported image/video frames. Online mode sends selected task context to the API provider you configure. Hybrid may use a configured capable Online provider for images or technical fallback.

Offline inference runs locally using installed model/runtime files. Initial installation, model downloads, configured API requests, license validation and optional root sync still require network access where applicable.

## Local records

The application stores its settings, workflow history and diagnostics locally. AI-written interaction comments/replies can be saved in a separate local knowledge store and retrieved as writing examples. That store does not add raw source posts, images or browser/account identifiers.

Generated text itself may contain personal details. Logs and private management/task stores may contain task content depending on the workflow; do not treat exported reports as anonymous without reviewing them.

Reset settings/clear application cache are maintenance operations, not a promise to erase task history, knowledge, models or browser data.

## Optional knowledge sharing

Generated-text sharing is separate from aggregate statistics and **off by default**. It requires an explicitly configured root endpoint, pinned public key and connection token. There is no hosted root service included.

When enabled, past saved and new generated outputs may sync while idle. Outbound copies mask common emails, telephone numbers, links and key patterns. Redaction cannot guarantee removal of all names or sensitive prose. Root imports use signed pages; delivery receipts avoid repeated uploads.

Turning sharing off stops subsequent uploads but does not delete data already received by a server. A future server operator needs its own retention/deletion policy. Private Messenger/CSKH stores are not silently exported through public-comment sharing.

## Credentials and licensing

Provider keys and the root connection token use the application's protected local credential storage. Do not include keys or complete licenses in public issues.

The app opens without activation. Free single-profile interaction does not require a license. Paid modules use machine-bound license activation/validation and signed cached leases; this is separate from Facebook sign-in. Monthly, Yearly, Lifetime and six-month Giveaway options are available. An offline lease can allow up to three days after successful validation, within the license term.

## Distribution

The public repository contains documents and protected application packages, not the source master or customer data. Compiled modules/resource encryption do not provide absolute resistance to reverse engineering. Internal integrity signatures do not replace Windows Authenticode.

[Security reporting](../SECURITY.md) · [Support](../SUPPORT.md)

