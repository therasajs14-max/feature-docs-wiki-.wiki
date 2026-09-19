# Identity, Access and Consent

This feature covers how a person signs in, what they are allowed to access, which organization they belong to, and what consent is required before using protected areas of the platform.

## Signing in

The platform uses passwordless OTP authentication for Candidates. The login identifier is converted into a blind-indexed value for lookup, and the OTP is delivered through the configured channels.

OTP verification allows a maximum of five incorrect attempts. After the limit is reached, the OTP is burned and a new OTP must be requested.

OTP delivery follows this order:

**WhatsApp → MSG91 SMS → SMTP email**

In local or sandbox environments, a fixed test OTP can be used when live delivery gateways are not configured.

## Sessions and Refresh

After successful authentication, the platform creates a session using an access JWT and refresh cookie. The `Session` row is the source of truth for the session lifetime. Refresh tokens are rotated when used, supporting multiple active browser tabs safely. Sessions end at the sooner of the configured idle window or absolute session lifetime.The refresh cookie uses the remaining lifetime of the corresponding session.

## Access Control

The platform checks a user's identity, role, organization, and ownership before allowing access to protected information or actions.

Users can only access the features and data allowed for their role and organization. Candidates can access only their own records, while organization-level access prevents users from accessing data belonging to another organization.

These checks are applied before protected operations are performed.