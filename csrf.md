# Cross-Site Request Forgery (CSRF)

Crafted a malicious HTML form that, when visited by a logged-in DVWA user,
silently submitted a password-change request on their behalf — without the
user explicitly submitting the real form.

## Mitigation: Token-based protection
Enabled DVWA's anti-CSRF token (unique, unpredictable value per form/session).
The forged request was rejected because it lacked a valid token.
