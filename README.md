# ApexPlanet Internship — Task 3: Web Application Security

**Intern:** Prem Prasad
**Program:** Cybersecurity & Ethical Hacking Internship, ApexPlanet Software Pvt. Ltd.
**Timeline:** Days 25–36

## Objective
Identify and exploit OWASP Top 10 vulnerabilities in a controlled lab environment
(DVWA on Kali Linux) and demonstrate proper mitigations for each.

## Contents of this repo
- `notes/sql-injection.md` — SQLi payloads, data extracted, prepared-statement fix
- `notes/xss.md` — Stored & Reflected XSS payloads, CSP mitigation
- `notes/csrf.md` — CSRF attack on password change, token-based protection
- `notes/file-inclusion.md` — LFI/RFI payloads and mitigation
- `notes/burp-suite.md` — Intercepting proxy, Intruder fuzzing notes
- `notes/security-headers.md` — securityheaders.com findings and Apache header config
- `screenshots/` — Exploit and fix screenshots (add your own)

## Deliverables
- [x] Security Testing Report (SQLi, XSS, CSRF with screenshots) — see PDF on the ApexPlanet portal
- [x] GitHub repo with attack scenarios + mitigation notes (this repo)
- [x] 8-min video demo of an exploitation & its fix, uploaded to LinkedIn (Featured)

## Disclaimer
All exploitation shown here was performed only against DVWA (Damn Vulnerable Web
Application) in an isolated local lab, for educational purposes as part of the
ApexPlanet Cybersecurity & Ethical Hacking Internship. Never test these techniques
against systems you do not own or have explicit permission to test.
