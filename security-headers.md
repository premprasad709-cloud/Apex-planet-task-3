# Web Security Headers

Analyzed a test site with securityheaders.com and identified missing headers.
Added the following in the Apache configuration:

```
Header set Content-Security-Policy "default-src 'self'"
Header set X-Frame-Options "DENY"
Header set X-Content-Type-Options "nosniff"
Header set Strict-Transport-Security "max-age=63072000; includeSubDomains"
```
