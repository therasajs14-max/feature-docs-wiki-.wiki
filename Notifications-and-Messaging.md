Notifications and messaging keep Candidates informed about important activities and updates across the platform. The platform supports in-app notifications, web push, WhatsApp, SMS, and email, depending on the type of message and delivery requirement.

## Notification Channels

The platform uses four main communication channels:

| **Channel** | **Purpose** |
|---|---|
| **In-App Notifications** | Messages available directly inside the platform |
| **Web Push** | Notifications delivered through the browser |
| **WhatsApp** | OTPs, payment confirmations, and applicable updates |
| **SMS / Email** | OTPs, staff invitations, and applicable notifications |

The stored notification is the **source of truth**. External delivery is treated as best-effort, so a Candidate can still see an important notification inside the platform even if an external channel fails.

## Candidate Notifications

Candidates can receive notifications for important platform activities such as:

- Event-related messages
- Organization announcements
- Payment confirmations
- Published assessment results
- Next available steps in their journey

Candidates can view their notifications, check the unread count, and mark notifications as read.

## Event Messages

Hosts can send event-specific updates to Candidates. These messages can include meeting links, room or schedule changes, available resources, and other event-related information.The message is stored before external delivery is attempted. This allows the Candidate to see the message inside the platform even when WhatsApp, SMS, email, or another external delivery channel is unavailable.

## Web Push Notifications

Web Push allows the platform to send notifications to a Candidate's browser. A browser subscription is stored for each supported endpoint. When a new endpoint is registered, the existing subscription can be replaced. Failed or expired subscriptions are removed so the platform does not continue attempting delivery to invalid endpoints.

## WhatsApp, SMS and Email

Different communication channels are used depending on the purpose of the message. WhatsApp is mainly used for OTPs and payment confirmations. SMS can be used for OTPs, staff invitations, and applicable notifications. Email can also be used for OTPs, staff invitations, and applicable notifications.External services are treated as delivery channels and are not the primary record of whether a notification exists.

## Payment Notifications

Payment confirmations follow the successful payment flow. A notification is triggered only after the payment has been successfully settled.

```text
Successful Payment
       ↓
Outbox Event
       ↓
Notification Created
       ↓
Delivery Channels
       ↓
WhatsApp / In-App / Other Applicable Channel