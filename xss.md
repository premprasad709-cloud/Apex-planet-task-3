# Cross-Site Scripting (XSS)

## Stored XSS
Injected into a DVWA input field that is saved and rendered to other users:
```html
<script>alert('XSS')</script>
```

## Reflected XSS
Passed directly via a URL query parameter and observed immediate execution.

## Mitigation
- Input validation / output encoding on all user-supplied data.
- Content-Security-Policy (CSP) header to restrict which scripts the browser executes:
```
Content-Security-Policy: default-src 'self'
```
