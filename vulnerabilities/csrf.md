# Cross-Site Request Forgery (CSRF)

**Category:** Broken Authentication
**OWASP Top 10:** Related to A01:2021 — Broken Access Control

## What it is
CSRF tricks a logged-in user's browser into submitting an unwanted request
to an application they're authenticated to, without their knowledge —
exploiting the fact that browsers automatically attach cookies to requests
regardless of which site initiated them.

## How to identify it (lab environments only)
1. Find a state-changing action (change email, change password, transfer
   funds, delete account) that relies only on cookie-based session auth.
2. Check whether the request includes any anti-CSRF token, and whether
   that token is actually validated server-side (not just present).
3. Build a simple auto-submitting HTML form pointing at the vulnerable
   endpoint, host it on a test domain, and (in an authorized lab account)
   verify whether visiting that page while logged in triggers the action.
4. Also check `SameSite` cookie attributes — `SameSite=Lax` or `Strict`
   significantly mitigates many CSRF scenarios by default.

## Impact
Unauthorized state changes performed on behalf of the victim — anything
from changing account settings to, in severe cases, financial transactions
— without the victim's knowledge or consent.

## Remediation
- Use anti-CSRF tokens (synchronizer token pattern) tied to the user's
  session, validated on every state-changing request.
- Set the `SameSite=Lax` or `SameSite=Strict` attribute on session cookies.
- Require re-authentication or additional confirmation for highly
  sensitive actions (password change, fund transfers).
- Avoid relying on `GET` requests for state-changing actions.

## Practice resources
- PortSwigger Web Security Academy — CSRF labs
- OWASP Testing Guide — Testing for CSRF
