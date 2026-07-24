# SQL Injection (SQLi)

**Category:** Injection
**OWASP Top 10:** A03:2021 — Injection

## What it is
SQL Injection occurs when user-controlled input is concatenated directly
into a SQL query instead of being passed as a parameter, allowing an
attacker to alter the query's logic — reading, modifying, or deleting data
they shouldn't have access to.

## Types
- **In-band (classic)** — results returned directly in the application's
  response (error-based or union-based).
- **Blind (boolean-based)** — no data returned directly; attacker infers
  data by observing true/false differences in application behavior.
- **Blind (time-based)** — attacker infers data using deliberate response
  delays (e.g. `SLEEP()`), useful when there's no visible output difference.
- **Out-of-band** — data exfiltrated via a separate channel (e.g. DNS
  requests), used when in-band/blind techniques aren't feasible.

## How to identify it (lab environments only)
1. Find input points that likely reach a database query: login forms,
   search fields, filters, sort parameters, URL IDs.
2. Test with a single quote (`'`) to see if it breaks the query (causes an
   error or unexpected behavior) — a classic first signal.
3. If no visible error, try boolean-based payloads (`' OR '1'='1`) or
   time-based payloads (`'; SELECT SLEEP(5)--`) to detect blind injection.
4. Confirm findings carefully and stop at proof-of-concept — never dump
   full databases in testing, even in authorized environments.

## Impact
Full database read/write access, authentication bypass, data exfiltration
(PII, credentials), and in severe cases remote code execution depending on
database configuration.

## Remediation
- Use parameterized queries / prepared statements — never concatenate user
  input into SQL strings.
- Use an ORM with safe query-building by default.
- Apply least-privilege database accounts (the app's DB user shouldn't have
  permissions it doesn't need, e.g. `DROP TABLE`).
- Validate and type-check input server-side as defense in depth.

## Practice resources
- PortSwigger Web Security Academy — SQL Injection labs
- OWASP Testing Guide — Testing for SQL Injection
