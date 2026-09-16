# i45G Coaching Platform — Wiki

<!-- Replace the line below with the company banner once it is uploaded to the Wiki -->

<p align="center">
  <img src="YOUR_COMPANY_BANNER_URL" alt="i45G Coaching Platform" width="100%">
</p>

Welcome to the **i45G Coaching Platform** documentation, **Version 2**.

## Platform Overview

The i45G Coaching Platform is a candidate acquisition and progression system. Partner organisations — colleges, schools, and SMEs — run sessions, referred to throughout the application as Events.

Candidates join an event by scanning a QR code or opening an invitation link, provide the required consents, complete their profile, attend the session, complete forms and assessments, and, where a session is priced, pay for their seat.

Operators administer the entire funnel from a separate admin console.

The platform maintains the complete record of this process, including:

- Who was invited.
- Who provided consent.
- Who attended.
- Who completed assessments.
- Who made payments.
- What information each Partner organisation is permitted to access.

## Purpose of This Documentation

This Wiki documents the application against its source code.

Every feature page explains, where applicable:

- What the feature is.
- Why the feature exists.
- How to access it.
- The complete step-by-step workflow.
- Every field and its validation rules.
- Related API routes.
- Database models involved.
- Required environment variables.
- Expected errors and troubleshooting steps.

The source code is the primary source of truth used throughout this documentation. Where something could not be confirmed from the source code, it is marked explicitly rather than described generically.

### Documentation Status

| Status | Meaning |
|---|---|
| Implemented | Confirmed in source code and reachable in the application. |
| Partially implemented | Present but incomplete, or gated so that part of it cannot be used. |
| Planned | Referenced in source code as intended, but not yet built. |
| Not implemented | Absent from source code, including anything an older document may have described. |
| Requires clarification | Behaviour found in source code whose intent is not settled. Listed on Known Limitations. |

## Main User Types

| User Type | Where They Work | Documentation |
|---|---|---|
| Candidate | Candidate application at `/app`, usually accessed from a mobile device | Candidate Documentation |
| Operator (Staff) | Admin console at `/admin`, password-protected | Admin Documentation |
| Partner-Side User | Declared in the role enum but not implemented as a login today | Roles and Permissions |
| Developer or Intern | Application codebase | Technical Reference |

## Start Here

If you are new to the platform, read these pages in order:

1. **Platform Overview** — The technology stack, tenancy model, personal data encryption, twelve roles, and eight feature flags.
2. **Authentication Flow** — How candidates and operators obtain sessions, since most other application behaviour depends on authentication.
3. **Environment & Credentials** — Application variables, their purpose, missing-variable behaviour, and local environment setup.

For first-time development environment setup, follow:

- Environment & Credentials → Local Setup Workflow.
- Testing & QA → Seeded Accounts and Sandbox OTP Behaviour.

When investigating a live problem, start with **Errors & Troubleshooting**, which lists application error codes, causes, and fixes.

---

# Candidate Documentation

The candidate documentation follows the normal journey a candidate experiences in the application.

| Page | Contents |
|---|---|
| Candidate – Sign In & Registration | Passwordless OTP sign-in, QR and invitation entry, first-time registration, and changing a mobile number or email. |
| Candidate – Consent Gate | The three consent notices, version handling, and why the gate blocks the rest of the application. |
| Candidate – Home, Sessions & Events | Dashboard, session list, event details, check-in windows, materials, notifications, and offline behaviour. |
| Candidate – Profile | The three role segments, Partner selection, identifier rules, and why the identifier is optional. |
| Candidate – Forms & Assessments | Form player, timing, proctoring, attempt resumption, and entry gates. |
| Candidate – Payments | Razorpay checkout, coupons, sponsored seats, and payment states. |

---

# Admin and Operator Documentation

The admin and operator documentation covers administrative operations and staff-facing workflows.

| Page | Contents |
|---|---|
| Admin – Console Sign-In | Password-then-code sign-in, the half-authenticated state, and first-password bootstrap. |
| Admin – Partners | Partner records, departments, and archiving. |
| Admin – Events | Creating sessions, every field and rule, and all nine detail tabs. |
| Admin – Forms, Library, Canvas & Arena | Form authoring, resource library, Arena question sets, and live sessions. |
| Admin – Coupons & Payments | Coupons, fee setup, promotions, Need Linking reconciliation queue, and sponsorship. |
| Admin – Staff & Invitations | Listing operators, inviting them, removing them, and scoped grants. |
| Admin – System | Feature flags, system status, activity logs, backups, testing tools, and retention. |

---

# Technical Reference

The technical reference pages provide detailed implementation and operational information.

| Page | Contents |
|---|---|
| API Reference | All API routes grouped by area, with the conventions followed by each route. |
| Data Model Reference | All Prisma models, key fields, relationships, and enums. |
| Authentication Flow | Both sign-in paths end to end, session handling, and rate limiting. |
| Roles and Permissions | Permission catalogue and what each of the twelve roles may do. |
| Environment & Credentials | Configuration contract and boot-time validation. |
| Errors & Troubleshooting | Every error code, operational symptom, and recommended fix. |
| Testing & QA | Test suites, guard tests, seeded accounts, and test-mode behaviour. |
| Known Limitations | Constraints and open questions confirmed in source code. |
| Planned & Not Implemented | Features intended but absent, so they are not documented as working. |

---

# Quick Navigation

| Question | Page |
|---|---|
| How does a candidate get into the application? | Candidate – Sign In & Registration |
| How do I set up a new environment? | Environment & Credentials |
| How do I create a session and print its QR code? | Admin – Events |
| How do I run a paid session? | Admin – Coupons & Payments |
| How do I give a new operator console access? | Admin – Staff & Invitations |
| Why can an operator not sign in at all? | Admin – Console Sign-In → First Password |
| Which role is allowed to do this? | Roles and Permissions |
| What does this error code mean? | Errors & Troubleshooting |
| How do I turn a feature on or off? | Admin – System → Feature Flags |
| Is this feature actually built? | Planned & Not Implemented |

---

# Terminology

The following terminology is used consistently across the Wiki and application.

| Term | Meaning | Do Not Use |
|---|---|---|
| Partner | A college, school, or SME the organisation works with. | Institution |
| Candidate | A person in the coaching funnel. | Student, Participant, User |
| Department | A unit within a Partner. | OrganizationalUnit |
| Event | One session conducted by a Partner. | Camp, Batch |
| Organization | The i45G tenant itself and nothing else. | — |
| Operator | A member of staff using the admin console. | Admin User |

Some database columns retain earlier names, such as:

- `institution_id`
- `organizational_unit_id`
- `student_person_id`

These are live database column names and must not be renamed in documentation.

---

# Security Rule for Every Page

Never place a real credential in this Wiki.

Document only:

- The variable name.
- Its purpose.
- Whether it is required.
- A safe placeholder.

Example:

```env
RAZORPAY_KEY_ID=<YOUR_RAZORPAY_KEY_ID>