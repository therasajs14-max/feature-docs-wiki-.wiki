System operations provide the controls needed to manage platform features, monitor activity, process background work, maintain backups, and enforce data-retention policies.

## Feature Flags

Feature flags control major platform features such as the journey dashboard, progression, signup, automatic provisioning, and Arena. These flags are disabled by default and can be enabled through the admin settings when a feature needs to be activated.

| **Feature** | **Flag** |
|---|---|
| Journey Dashboard | `journey_dashboard` |
| Progression Shadow | `progression_shadow` |
| Progression Enforcement | `progression_enforce` |
| Open Signup | `open_signup` |
| Automatic Provisioning | `auto_provisioning` |
| Arena Live | `arena_live` |

Feature flag values are resolved through the system settings so feature behavior can be changed without changing the application code.

## Rate Limits

Rate limits are managed centrally through the system settings and registry. Different operations can have their own limits, including OTP requests, verification attempts, event lookups, payment attempts, and coupon attempts.The counters are tracked through `RateLimitCounter`. Operators can reset counters when required, which is useful in situations where many legitimate users are accessing the platform through the same network.

> **Important:** Rate limits should remain in the central registry rather than being implemented separately inside individual features.

## Audit Records

`AuditEvent` records important administrative and operational actions performed across the platform.Audit records are **append-only**. Existing records are not modified or removed as part of normal operations, which keeps the activity history consistent for review and troubleshooting.

## Transactional Outbox

The platform uses a transactional outbox for asynchronous work. When an important operation such as a successful payment settlement occurs, the related `OutboxEvent` is created in the same database transaction.The dispatcher processes these events later and can handle activities such as:

- Notifications
- WhatsApp messages
- Web push delivery
- Automatic provisioning

Consumers are designed to be **idempotent**, so retries of the same outbox event do not create duplicate actions.

> **Important:** Outbox delivery happens outside the original payment transaction. The payment transaction records the financial result and the outbox event, while background processing handles the follow-up work.

## Background Operations

Several operations run in the background instead of being performed during normal Candidate requests.

| **Background Task** | **Purpose** |
|---|---|
| **Outbox Processing** | Processes asynchronous notifications, messaging, and provisioning |
| **Pending Payment Synchronization** | Checks and updates payments that are still pending |
| **Daily Backups** | Creates regular encrypted database backups |

Keeping these tasks outside normal request paths helps prevent long-running background work from slowing down Candidate-facing operations.

## Backups and System Status

The platform performs regular database backups, and backup data is encrypted for protection.Health and version information are also available for operators. Health information helps confirm whether the service is running, while version information identifies which build is currently deployed.

## Data Retention

Retention rules control how long different types of assessment and progression data remain available.

| **Data** | **Retention Behavior** |
|---|---|
| Raw assessment evidence | Scrubbed after **90 days** |
| Assessment outcomes | Anonymised after **180 days** |
| Progression outcomes | Follow the active Candidate relationship and inactivity policy |
| Data under legal hold | Retained while the applicable legal hold remains active |

Retention is handled as a background operation rather than directly from normal request paths.

> **Important:** A legal hold can prevent eligible data from being purged while the hold remains applicable.

## Configuration and Deployment

Application configuration is validated when the application starts. Production environments reject weak or placeholder secrets so that unsafe configuration is not accepted.

Environment-specific values are supplied at runtime rather than being permanently included in the application image. This keeps the same application image usable across different environments while allowing each environment to provide its own configuration.

Database migrations follow an **expand-only** approach for safer deployments. Changes are introduced in a way that allows the deployed application and database structure to remain compatible during the transition.

## Testing and Verification

The platform uses multiple layers of testing to verify application behavior and protect important project conventions.

Testing includes:

- Unit tests
- Database integration tests
- Schema-drift checks
- Main verification gate
- Guard tests

Guard tests protect conventions such as:

- Project terminology and vocabulary
- Encryption requirements
- Tenant scoping
- Environment configuration
- Documentation consistency

## Data Used

| **Record** | **Purpose** |
|---|---|
| `FeatureFlag` | Stores feature enablement settings |
| `SystemSetting` | Stores operational system configuration |
| `RateLimitCounter` | Tracks rate-limit usage |
| `AuditEvent` | Stores append-only administrative and operational activity |
| `OutboxEvent` | Stores asynchronous work to be processed |
| `ScheduledJob` | Tracks scheduled background operations |
| `IdempotencyKey` | Prevents duplicate processing |
| `LegalHold` | Protects applicable data from retention-based deletion |

## Important Rules

> **Centralize rate limits**  
> Keep rate-limit definitions in the central registry so they can be managed consistently.

> **Keep outbox delivery outside the payment transaction**  
> Payment settlement records the outbox event, while asynchronous processing handles the follow-up work.

> **Keep audit records append-only**  
> Existing audit history should not be modified during normal operations.

> **Do not run retention from normal request paths**  
> Retention and cleanup should run as background operations.

> **Use expand-only migrations**  
> Database changes should be introduced in a deployment-safe way that maintains compatibility during migration.