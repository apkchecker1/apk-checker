# Sample assessment: AndroGoat

Real, sanitized results from an intentionally vulnerable training app.

| Property | Value |
|---|---|
| Package | `owasp.sat.agoat` 1.0 |
| SHA-256 | `3e6f6b538b82874dd94c0d8cdadd69ba54d49b59d2c7eb055073892e8a4fc0e0` |
| Assessment | Advanced |
| Date | 2026-11-22 (UTC) |
| Findings | 58 before benchmark review |

## Reviewed high-severity findings

| ID | Finding | Confidence | Evidence | CWE |
|---|---|---|---|---|
| AG-F06 | Debug Enabled For App [android:debuggable=true] | confirmed | static | CWE-489 |
| AG-F32 | Network security config permits cleartext HTTP for every domain | confirmed | static | CWE-319 |
| AG-F33 | App trusts user-installed CA certificates | confirmed | static | CWE-295 |
| AG-F35 | Hardcoded credential in the app: AWS access key ID | likely | static | CWE-798 |
| AG-F36 | Possible hardcoded secret | likely | static | CWE-798 |
| AG-F48 | Cleartext HTTP traffic observed at runtime | confirmed | runtime | CWE-319 |
| AG-F55 | Plaintext secret stored on the device: a password-like value | confirmed | runtime | CWE-312 |

## Example remediation

- Disable `android:debuggable` in release builds.
- Remove credentials from the app and issue short-lived tokens from a server.
- Use HTTPS for all traffic and do not permit cleartext.
- Store secrets with Android Keystore-backed encryption.
- Replace MD5 for PIN or password handling with a dedicated password-hashing function on the server.
- Set `android:exported="false"` unless external access is required, and enforce permissions where it is.

The complete reviewed list is in the [benchmark](../benchmarks/androgoat/comparison.md).
