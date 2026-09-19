Progression defines the Candidate journey across four tiers: **PreCamp → Bootcamp → Camp200 → Camp600**. Each Event belongs to a tier, and progression rules determine which tier a Candidate can access and which journey cards should be shown on the Candidate dashboard.

## Progression and Admission

The progression decision is kept in one place through `decideProgression`. It works together with the admission rules, but both have different responsibilities.

| **Area** | **Responsibility** |
|---|---|
| **Admission** | Determines whether the Candidate can join a specific Event |
| **Progression** | Determines the allowed tier and funding state |

This separation allows Event admission and journey progression to be handled independently.

## Tier Gating

Tier access is controlled using two feature flags:

| **Feature Flag** | **Purpose** |
|---|---|
| `progression_shadow` | Logs what the progression decision would be without blocking access |
| `progression_enforce` | Applies the progression decision and prevents access when the Candidate does not meet the required rule |

Both flags are disabled by default.

## Candidate Journey

The Candidate dashboard shows follow-up Events that belong to the Candidate's own journey. It does not display Events from another Partner or from an unrelated Event series.The next-stage panel offers the **natural next tier** in the Candidate's journey rather than simply selecting the earliest upcoming Event. This keeps the journey aligned with progression instead of treating every upcoming Event as a possible next step.

## Automatic Provisioning

After a successful payment or sponsored settlement, automatic provisioning can unlock the next step when the feature is enabled.Provisioning can:

- Create a system selection for `SelectedOnly` Events.
- Send a `NextStepUnlocked` notification.
- Make the next journey step available to the Candidate.

Provisioning **does not automatically register the Candidate** for the next Event. It acts as an invitation or unlock mechanism, while Event registration remains a separate action.

> **Important:** Provisioning runs outside the payment transaction. A successful payment should not depend on the entire next-step provisioning process completing inside the same transaction.

## Journey Structure

The operator journey is represented as a **tree**, because one Event can lead to multiple follow-up Events. This allows different next steps to be connected to the same Event without forcing the journey into a single linear path.

For example:

```text
Current Event
      ↓
 ┌────┴────┐
 ↓         ↓
Next A    Next B