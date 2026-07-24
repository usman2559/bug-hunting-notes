# Cross-Site Scripting (XSS)

**Category:** Injection
**OWASP Top 10:** A03:2021 — Injection

## What it is
XSS occurs when an application includes untrusted, attacker-controlled data
in a web page without proper validation or escaping, allowing an attacker
to execute arbitrary JavaScript in another user's browser session.

## Types
- **Reflected XSS** — payload is part of the request (e.g. URL parameter) and
  immediately reflected back in the response, not stored.
- **Stored XSS** — payload is saved server-side (e.g. in a comment or profile
  field) and served to other users later — generally more dangerous.
- **DOM-based XSS** — the vulnerability exists entirely in client-side
  JavaScript that unsafely handles data from the DOM (URL, referrer, etc.)
  without ever touching the server.

## How to identify it (lab environments only)
1. Find input points that reflect back into the page: search boxes, comment
   fields, URL parameters, headers.
2. Test with a harmless marker payload, e.g. `<script>alert(1)</script>` or
   `"><svg onload=alert(1)>` to see if it executes unescaped.
3. Check where the input lands — HTML body, an HTML attribute, inside a
   `<script>` block, or a JS string — each context needs a different payload
   style.
4. If basic payloads are filtered, look for filter bypass techniques
   (case variation, encoding, event handlers instead of `<script>` tags).

## Impact
Session hijacking (cookie theft), credential phishing via fake login forms,
defacement, keylogging, or performing actions as the victim (CSRF-style
attacks chained through XSS).

## Remediation
- Context-aware output encoding (HTML-encode for HTML body, JS-encode for
  script contexts, attribute-encode for attributes).
- Use a strict Content-Security-Policy (CSP) header to restrict script
  execution sources.
- Use frameworks that auto-escape by default (React, Vue) and avoid
  `dangerouslySetInnerHTML` / `v-html` unless the content is sanitized.
- Set the `HttpOnly` flag on session cookies so JS can't read them even if
  XSS occurs.

## Practice resources
- PortSwigger Web Security Academy — XSS labs
- OWASP Testing Guide — Testing for XSS
