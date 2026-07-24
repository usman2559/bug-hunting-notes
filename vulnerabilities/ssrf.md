# Server-Side Request Forgery (SSRF)

**Category:** Server-Side Vulnerability
**OWASP Top 10:** A10:2021 — Server-Side Request Forgery

## What it is
SSRF occurs when an application fetches a remote resource (e.g. an image
from a URL, a webhook callback) based on user-supplied input, without
properly validating or restricting the destination — allowing an attacker
to make the server send requests to unintended locations, including
internal-only services.

## How to identify it (lab environments only)
1. Look for features that take a URL as input: "import from URL", avatar
   fetch-by-URL, webhook configuration, PDF generators that fetch remote
   assets, URL preview features.
2. Test whether the server will fetch attacker-controlled or internal
   addresses, e.g. `http://127.0.0.1:PORT`, `http://169.254.169.254/`
   (cloud metadata endpoint), or an internal hostname — only in an
   authorized lab/CTF setup, never against real infrastructure without
   permission.
3. Observe response differences, timing, or out-of-band callbacks (e.g.
   using a request-catching service in an authorized test) to confirm the
   server actually made the request.

## Impact
Access to internal-only services not exposed to the internet, cloud
metadata endpoint exposure (which can leak cloud credentials in some
misconfigured environments), port scanning of internal networks via the
vulnerable server, and potential pivoting deeper into internal
infrastructure.

## Remediation
- Maintain an allowlist of permitted destination hosts/protocols rather
  than trying to blocklist dangerous ones.
- Block requests to private IP ranges (RFC 1918), loopback, and cloud
  metadata addresses at the network/application layer.
- Disable unnecessary URL schemas (`file://`, `gopher://`, etc.) if the
  feature only needs `http(s)://`.
- Apply network segmentation so even if SSRF occurs, the blast radius is
  limited.

## Practice resources
- PortSwigger Web Security Academy — SSRF labs
- OWASP Testing Guide — Testing for SSRF
