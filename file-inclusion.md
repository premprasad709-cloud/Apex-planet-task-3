# File Inclusion Attacks

## Local File Inclusion (LFI)
```
?page=../../../../etc/passwd
```
Used to read sensitive local files outside the intended directory.

## Remote File Inclusion (RFI)
Pointed the same parameter to an externally hosted script, demonstrating
remote code execution risk when `allow_url_include` is enabled.

## Mitigation
- Whitelist allowed file names/paths instead of accepting arbitrary input.
- Disable `allow_url_include` in PHP configuration.
- Sanitize and validate all path-related input.
