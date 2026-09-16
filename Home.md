# i45G Coaching Platform – Wiki

<p align="center">
  <img src="https://raw.githubusercontent.com/YOUR-ORGANIZATION/YOUR-REPOSITORY/main/docs/images/i45g-logo.png" alt="i45G Coaching Platform Logo" width="300">
</p>

Welcome to the **i45G Coaching Platform** documentation, **Version 2**.

Version 2 documents every candidate-facing and operator-facing feature against the source code: what it is, why it exists, how to reach it, the step-by-step workflow, every field with its validation, the API routes behind it, the database models it writes, the environment variables it needs, and what to do when it fails.

> **Source of truth:** All content is derived by reading the application source. No field, route, validation rule, or behaviour in these pages is invented. Where a section is an inventory rather than a line-by-line reading, it is identified accordingly.

> **Version 1** remains published and unchanged. It was used only as a reference for feature coverage.

---

## Pages

### Getting Oriented

| Page | Read it for |
|---|---|
| Platform Overview | Stack, tenancy, PII encryption, roles, and feature flags |
| Environment & Credentials | Every variable, what it gates, safe placeholders, and boot-time safety rules |

### Candidate Journey

| Page | Read it for |
|---|---|
| Candidate – Sign In & Registration | OTP sign-in, QR entry, and first-time registration |
| Candidate – Consent Gate | The three notices and why they block |
| Candidate – Home, Sessions & Events | Dashboard, check-in, materials, and notifications |
| Candidate – Profile | Role segments and identifier rules |
| Candidate – Forms & Assessments | Player, timing, proctoring, and entry gates |
| Candidate – Payments | Razorpay checkout, coupons, and sponsored seats |

### Operator Console

| Page | Read it for |
|---|---|
| Admin – Console Sign-In | Password-then-code authentication and first-password bootstrap |
| Admin – Partners | Partner records and departments |
| Admin – Events | Creating events and managing event detail tabs |
| Admin – Forms, Library, Canvas & Arena | Authoring surfaces and live quiz rooms |
| Admin – Coupons & Payments | Discounts, promotions, and payment linking |
| Admin – Staff & Invitations | Role grants and operator onboarding |
| Admin – System | Feature flags, status, backups, activity, and testing |

### Reference

| Page | Read it for |
|---|---|
| API Reference | All API routes grouped by area |
| Data Model Reference | All Prisma models |
| Errors & Troubleshooting | Error codes, causes, and fixes |

---

## Quick Answers

| I want to… | Go to |
|---|---|
| Understand how a candidate gets into the application | Candidate – Sign In & Registration |
| Set up a new environment | Environment & Credentials |
| Create an event and print its QR code | Admin – Events |
| Run a paid session | Admin – Coupons & Payments |
| Give a new operator console access | Admin – Staff & Invitations |
| Understand why an operator cannot sign in | Admin – Console Sign-In |
| Find out what an error code means | Errors & Troubleshooting |
| Turn a feature on or off | Admin – System |

---

## Security Rule for Every Page of This Wiki

**Never paste a real credential into these pages.**

Document the variable name, its purpose, whether it is required, and a safe placeholder.

```env
RAZORPAY_KEY_ID=<YOUR_RAZORPAY_KEY_ID>