# 🐛 Bug Hunting Notes

A structured, public knowledge base documenting common web vulnerability
classes — written while learning bug bounty methodology, referencing the
OWASP Top 10. Each file covers what the vulnerability is, how to identify
it (safely, in lab environments), a general testing approach, and how to
fix it.

## 📖 Vulnerability Classes

| Vulnerability | Category |
|---|---|
| [Cross-Site Scripting (XSS)](vulnerabilities/xss.md) | Injection |
| [SQL Injection (SQLi)](vulnerabilities/sql-injection.md) | Injection |
| [Insecure Direct Object Reference (IDOR)](vulnerabilities/idor.md) | Broken Access Control |
| [Server-Side Request Forgery (SSRF)](vulnerabilities/ssrf.md) | Server-Side Vulnerability |
| [Cross-Site Request Forgery (CSRF)](vulnerabilities/csrf.md) | Broken Authentication |

## ⚠️ Purpose & Ethics
These notes are for **educational purposes** — learning to recognize and
understand vulnerability classes referenced in the OWASP Top 10. Testing
methodology described here should only ever be applied against systems you
own, authorized lab environments (e.g. PortSwigger Web Security Academy,
TryHackMe, HackTheBox), or programs where you have explicit written
authorization (e.g. bug bounty programs with defined scope).

## Why I'm documenting this publicly
Writing things down in my own words is how I actually retain them — and a
public knowledge base doubles as proof of consistent, structured learning
for anyone reviewing my work (recruiters, mentors, or future me).

## License
MIT — feel free to use this for your own learning.
