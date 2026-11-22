# Supported vulnerability categories

**Observed** means at least one true positive in the AndroGoat benchmark. **Not benchmarked** means the capability exists but is not measured by the public benchmark yet.

| Category | Assessment | Public evidence |
|---|---|---|
| Manifest and configuration | Basic | Observed |
| Exported components | Basic, Advanced | Observed |
| Hardcoded secrets | Basic | Observed, with misses |
| Weak cryptography | Basic, Advanced | Observed |
| Cleartext traffic | Basic, Advanced | Observed |
| Insecure local storage | Basic, Advanced | Observed, with misses |
| Sensitive logging | Basic, Advanced | Observed |
| Clipboard exposure | Basic, Advanced | Observed |
| WebView configuration | Basic | Observed |
| SQL injection patterns | Basic | Observed statically; not executed |
| Root and emulator detection | Basic, Advanced | Observed |
| Certificate pinning presence | Basic, Advanced | Observed |
| Third-party component risk | Basic | Not benchmarked |
| Native memory-safety patterns | Deep, Advanced | Not benchmarked (AndroGoat has no native code) |
| Data-flow leaks | Deep, Advanced | Not benchmarked |
| Authenticated backend API checks | Advanced | Not benchmarked |

## Known gaps from AndroGoat

Cross-site scripting, QR-code XSS, one SharedPreferences exercise and one hardcoded-secret exercise were missed. See the [comparison](../benchmarks/androgoat/comparison.md).
