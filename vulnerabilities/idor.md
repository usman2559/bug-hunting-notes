# Insecure Direct Object Reference (IDOR)

**Category:** Broken Access Control
**OWASP Top 10:** A01:2021 — Broken Access Control

## What it is
IDOR occurs when an application exposes a direct reference to an internal
object (like a database ID, filename, or account number) and fails to
verify that the requesting user is actually authorized to access that
specific object.

## How to identify it (lab environments only)
1. Look for identifiers in URLs, API requests, or hidden form fields —
   e.g. `/api/orders/1042`, `?user_id=55`, `/invoices/download?id=88`.
2. As one authenticated user, note your own object's ID.
3. Try substituting a different, plausible ID belonging to another user
   (only within an authorized test account setup — never against real
   user data in production).
4. If the response returns another user's data without an authorization
   check, that's an IDOR.
5. Also check for IDOR in less obvious contexts: API responses, exported
   PDFs/CSVs, WebSocket messages, and mobile app API calls.

## Impact
Unauthorized access to other users' private data (profile info, orders,
messages, invoices), or unauthorized modification/deletion of resources
belonging to other users — severity depends on what the object contains.

## Remediation
- Enforce server-side authorization checks on every object access — verify
  the requesting user actually owns or has rights to the specific object,
  not just that they're logged in.
- Avoid exposing predictable sequential IDs where possible; use UUIDs to
  make guessing harder (note: this is obscurity, not a substitute for
  proper access control checks).
- Apply the same authorization checks consistently across all endpoints
  (web UI, API, exports) — a common failure is fixing it in one place but
  missing it in an API used by a mobile app.

## Practice resources
- PortSwigger Web Security Academy — Access Control labs
- OWASP Testing Guide — Testing for Insecure Direct Object References
