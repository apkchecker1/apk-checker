# AndroGoat benchmark

| Property | Value |
|---|---|
| Application | [AndroGoat](https://github.com/satishpatnayak/AndroGoat), an intentionally vulnerable training app |
| Package | `owasp.sat.agoat` |
| Version | 1.0 |
| SHA-256 | `3e6f6b538b82874dd94c0d8cdadd69ba54d49b59d2c7eb055073892e8a4fc0e0` |
| Assessment level | Advanced |
| Run date | 2026-11-22 (UTC) |
| Findings reported | 58 |
| Native code | None, so native analysis was not exercised |

Results come from one assessment run on 2026-11-22 (UTC) of the then-current platform version and were reviewed by one reviewer. They have not been independently replicated.

Future rule changes can alter these numbers, so each published result is tied to its run date.

- [Comparison](comparison.md)
- [Ground truth](ground-truth.json)
- [Reviewed findings](actual-findings.json)

## Reproducing the result

1. Obtain the APK and verify the SHA-256 above. If it differs, the results are not comparable.
2. Run an Advanced assessment on an account you control.
3. Compare the findings with `ground-truth.json` using the [methodology](../methodology.md).

Results can differ between platform versions and runs because runtime exploration is not fully deterministic.
