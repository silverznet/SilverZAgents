# Page / Profile management

[Documentation](README.md) / Management

**Current preview:** 6.11.0 Preview 2 · **Bundled extension:** 3.3.3

Management requires a valid paid-module license and is a distinct, explicitly assigned workflow. It can inspect relevant notifications, handle comments on assigned posts and optionally process supported inbox threads. It does not switch Facebook identities or take ownership of browser profiles.

## Set up the assignment

1. Open the intended signed-in browser profile and manually select the correct Facebook actor if needed.
2. Choose management-only or an available combined routine in task settings.
3. Assign the exact Page/Profile public URL, known asset ID where applicable and current actor name to that connection.
4. Enable only the channels you want: comments, relevant notifications and/or inbox.
5. Begin with **draft** delivery and a small time/item cap.
6. Provide approved business information and optional post URLs to monitor.

Do not assign the same asset to simultaneous jobs. Management-only disables unrelated interaction work. Multi-function orchestration can use separate owned tabs and retains global stop/deadline checks.

## Delivery policies

| Policy | Behavior |
| --- | --- |
| Inspect | Read supported items and report findings |
| Draft | Prepare for review; do not send |
| Auto-reply | Send only when supported identity/context/quality checks pass |

Drafts are read-only/copy for manual review. Changing to auto does not send earlier stored drafts automatically. An uncertain outcome is kept separate and must not be automatically repeated.

In supported Business Suite comment handling, reaction/reply behavior follows delivery policy. Moving a thread to **Done** requires complete visible work and verified state. Drafts, incomplete scans and uncertain sends must not be marked Done.

## Optional inbox

Inbox is **off by default**. Enable it deliberately for the assigned connection and exact permitted inbox URL.

- Page: `https://business.facebook.com/latest/inbox?asset_id=YOUR_PAGE_ID`; the ID must match the assignment.
- Profile: `https://www.facebook.com/messages/`.

The adapter checks actor, thread and incoming/outgoing direction, and ignores a last outgoing message. Unsupported or ambiguous layouts report a limitation rather than guessing. Access is limited to the active assigned job.

Real Messenger/Business Suite layouts vary. Complete inbox reading/sending is not verified on every live layout; validate a small draft-only session before considering auto delivery.

## Business knowledge

Provide approved facts such as products, service scope, hours, delivery policy and escalation contacts. Do not supply invented stock, prices or commitments.

FAQ input uses `Question | Answer`. An exact normalized match uses the approved answer without AI generation. Other questions retrieve bounded relevant context for the configured model. Replies follow the customer's source language, independently of interface language.

Related assets can explicitly reuse approved local knowledge groups. Customer conversations are not pooled into a shared training set. No hosted knowledge endpoint is included.

## Counts & records

Management totals include processed inspections, saved drafts and acknowledged submissions. They do not all represent sent messages. Global limits include prior composed work; provider failure stops repeated inference over remaining conversations.

Sensitive drafts/cache records use Windows user-bound protection where implemented. Protect the Windows account and local backups. Review uncertain outcomes in the app and on Facebook before any manual resend.

[Privacy](PRIVACY.md) · [Workflows](WORKFLOWS.md) · [Troubleshooting](TROUBLESHOOTING.md)

