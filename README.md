# ARGUS EXPLOITLABS

Android APK security assessment platform: static, native and runtime analysis with evidence-labelled findings.

**Website:** <https://apk-checker.com>

> This repository holds public documentation and benchmark evidence. It does **not** contain the source code of the commercial platform.

## What it does

You upload a compiled Android app (`.apk` or `.aab`) that you are authorized to test. The platform returns a ranked list of findings with evidence, severity, CWE and OWASP MASVS references, and remediation guidance.

| Assessment | What runs | Executes the app? |
|---|---|---|
| **Basic** | Manifest, configuration, code patterns, secrets, cryptography, network settings, third-party components | No |
| **Deep** | Basic, plus native library pattern analysis and data-flow tracing | No |
| **Advanced** | Deep, plus instrumented execution on an isolated Android emulator, traffic inspection and crash capture | Yes |

## Workflow

```mermaid
flowchart LR
  A[APK submission] --> B[Assessment level]
  B --> C[Static and native analysis]
  C --> D{Advanced?}
  D -- Yes --> E[Isolated runtime testing]
  D -- No --> F[Finding correlation]
  E --> F
  F --> G[AI-written explanation]
  G --> H[Security report]
```

AI explains findings in the report. It does not decide whether a finding is confirmed.

## How findings are labelled

| Confidence | Meaning |
|---|---|
| `suspected` | A heuristic pattern matched |
| `likely` | Strong static signal |
| `confirmed` | Backed by concrete evidence, such as a manifest fact or runtime observation |

`confirmed` does not always mean exploited. See [Verification process](docs/verification-process.md).

## Benchmark: AndroGoat

Results come from one assessment run on 2026-11-22 (UTC) of the then-current platform version and were reviewed by one reviewer. They have not been independently replicated.

| Metric | Result | Counting unit |
|---|---:|---|
| Recall, strict | **80.0%** (24/30) | Published vulnerabilities |
| Recall, counting partial matches | 86.7% (26/30) | Published vulnerabilities |
| Precision | **95.7%** (44/46) | Reported findings |
| Precision, if all inconclusive findings are wrong | 91.7% (44/48) | Reported findings |

The run missed 4 scored vulnerabilities and produced 2 false positives. Full details: [AndroGoat comparison](benchmarks/androgoat/comparison.md).

## Documentation

- [Assessment methodology](docs/assessment-methodology.md)
- [Supported vulnerability categories](docs/supported-vulnerabilities.md)
- [Verification process](docs/verification-process.md)
- [Severity classification](docs/severity-classification.md)
- [Known limitations](docs/limitations.md)
- [Privacy and security](docs/privacy-and-security.md)
- [API reference](docs/api.md)
- [Sample report](sample-reports/androgoat-assessment.md)
- [GitHub Actions example](integrations/github-actions/README.md)

## Standards

Findings reference [OWASP MASVS](https://mas.owasp.org/MASVS/), [OWASP MASTG](https://mas.owasp.org/MASTG/) and [CWE](https://cwe.mitre.org/). These are references only: ARGUS EXPLOITLABS is not certified or endorsed by OWASP or MITRE.

## Responsible use

Only submit apps you own or are authorized to test. To report a vulnerability in the platform, see [SECURITY.md](SECURITY.md).

## License

Each part of this repository has its own license. See [LICENSE.md](LICENSE.md). The commercial platform is proprietary and is not published here.
