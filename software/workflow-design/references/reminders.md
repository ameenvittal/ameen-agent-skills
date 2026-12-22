# Worked decision · WhatsApp appointment reminders

Assume a booking product already has appointment details, an automation editor, activity history and admin integrations. The goal is to send one reminder before an eligible appointment and let staff resolve problems. Free-form customer support would change the design.

## Compare the paths

| Model | Owner setup | Daily work | Tradeoff |
| --- | --- | --- | --- |
| Channel first | Open WhatsApp workspace → connect → create schedule | Search conversations for a booking | Strong for an inbound support team. Duplicates booking context for reminders. |
| Booking first | Automations → Appointment reminder → choose WhatsApp → connect if needed → preview → enable | Appointment → Reminder status → resolve | Reuses booking context. Needs a discoverable setup path from the editor. |
| Fixed reminder | Booking defaults → enable WhatsApp reminders | Appointment → Reminder status | Cheapest if timing and audience are fixed and no rule editor exists. |

Choose booking first under these assumptions. Use an optional provider adapter inside the existing integration system. A plugin makes sense if installation, permissions, capabilities and removal already have a contract. Defer a new extension platform until independent providers or developers need it.

**Zero new top-level destinations.** Reuse the four existing views. Add a connection step and a preview state. If rule history needs independent search and sharing, add a run detail route. If staff own inbound conversations, evaluate an inbox with assignment and unread state separately.

## Sketch the editor

    Automations / Appointment reminder                   Draft
    When           [24 hours before appointment ▾]
    Audience       Confirmed bookings with permission
    Channel        [WhatsApp ▾]     [Connect WhatsApp]
    Message        [Appointment reminder ▾]
    Preview        Hi Jo, your visit is tomorrow at 10 AM.
    Skipped        Canceled bookings and opted-out recipients

    [Save draft]                         [Review and enable]

Place connection beside the channel while disconnected. For staff without access show who can connect and an authorized request path. Save the draft before leaving. On return restore it and focus the next unfinished field. Preview uses synthetic data. Review shows sender, local timing, exclusions and sample volume before activation. On phones stack in reading order with actions after the summary.

On appointment details place “Reminder scheduled for Tue 9 AM” beside the appointment time. Offer “Skip reminder” if permitted. If the account disconnects show “Reminder paused” with “Reconnect” for owners. Keep raw credentials out of the view. Show delivery events in activity. Do not add an unconditional resend button.

## Proof and recovery

- Given an active rule, when a booking moves, invalidate the old occurrence and recompute the due time. Decide explicitly how to handle bookings already inside the window. Default to skipping late sends until agreed.
- If permission is withdrawn after scheduling, the worker skips the send and records a safe reason. Disconnecting stops pending work. Do not silently replay stale messages after reconnection.
- Reserve a logical occurrence atomically. On an ambiguous timeout show “Delivery unconfirmed”. Reconcile with provider evidence before another attempt. Duplicate events must not create more sends or regress a confirmed status.
- Test with a fake provider, two workspaces and a controlled clock. Verify current account, template, eligibility and delivery rules against provider documentation before implementation. The example assumes no particular API behavior.
