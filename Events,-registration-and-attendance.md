# Events, Registration and Attendance

The **Event** is the core unit of participation in the platform. It represents a session attended by a Candidate, with payments, forms, Arena, attendance, and progression connected to it.

## Event Creation

An Event is created by the host based on the session or activity being conducted. The host provides the event details, including the event name and other required information. The event name is not restricted to a fixed list. It can be defined by the host according to the purpose of the event. The Event then becomes the central point for related activities such as registration, attendance, forms, payments, Arena, and progression.

## Event Entry

Before a Candidate can enter an event, the platform checks:

1. Whether the event is currently available.
2. Whether the Candidate is eligible for admission.

Cancelled and merged events are not available for new entry.

Registration and check-in have separate time windows. Check-in can remain available for a configurable grace period after the session ends.

## Event Entry

Before a Candidate can enter an event, the platform checks:

1. Whether the event is currently available.
2. Whether the Candidate is eligible for admission.

Cancelled and merged events are not available for new entry.

Registration and check-in have separate time windows. Check-in can remain available for a configurable grace period after the session ends.

## Registration Methods

Candidates can enter an event through different methods:

| Method | Description |
|---|---|
| **QR Scan** | Candidate enters by scanning the event QR code. |
| **Direct Join** | Candidate joins the event directly. |
| **Staff Assisted** | A staff member registers the Candidate. |
| **Sponsored Seat** | Candidate enters through a sponsored seat. |

QR tokens are securely stored using a hash instead of storing the original token.

## Registration Status

A registration records the Candidate's current event status:

- **Registered**
- **Waitlisted**
- **Cancelled**

The registration also records how the Candidate entered the event.

## Selected-Only Events

For selected-only events, admission is based on selection records.

Selection matching can use:

- Mobile number
- Unique identifier

A Candidate can therefore be selected even before registering on the platform.

When admission is refused, the attempt is also recorded so operators can see who was denied and the reason.

## Attendance and Check-In

Attendance is recorded when the Candidate checks in.

Self check-in can also register the Candidate automatically if they are not already registered.

The check-in window has a configurable grace period, allowing late arrivals to still be recorded.

> **Important:** Registration can close before the check-in window completely closes.

## Under-18 Participation

For Candidates under 18, event participation requires an active event-level authorisation in addition to the Partner's permission.

These authorisations are retained as historical records so the platform can identify what authorisation existed when the Candidate was admitted.

## Event Merging

Events can be merged when two cohorts at the same tier need to become one shared event.

When an event is merged:

- Registrations from the secondary event move to the primary event.
- Selections from the secondary event move to the primary event.
- Original event information is preserved.
- Payments remain connected to the event where they originally occurred.

A **merged event is not the same as a cancelled event**. The merged event remains part of the participation history.

## Event Readiness

Event readiness is calculated from the event's current state rather than maintained manually.

This keeps the readiness information aligned with the actual event data and prevents outdated status information.

## Important Edge Cases

- Self check-in can also register a Candidate.
- Registration closes before the longer check-in grace period.
- Merged events must not be treated as cancelled.
- Selection matching does not depend on an existing person record.
- A selected Candidate may not have registered on the platform yet.