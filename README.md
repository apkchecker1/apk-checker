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

## Benchmarks

| Benchmark | Strict | Counting partial | Notes |
|---|---:|---:|---|
| [Independent holdout](benchmarks/holdout-2026-11-24/README.md) (5 apps, 71 vulns) | **42%** | 72% | Apps never used for tuning; also found false positives on 3 control apps |
| [OWASP MAS + MASTG demos](benchmarks/owasp-mas/README.md), holdout set, 2026-11-26 | **48.0%** | 65.9% | 121 runs, matchers frozen before results |
| OWASP MAS + MASTG demos, all items, after round 2 (2026-11-27) | 71.0% | 87.4% | Rules improved on this corpus: regression result, not accuracy |
| [AndroGoat](benchmarks/androgoat/comparison.md), 2026-11-22 | 80.0% recall | 86.7% recall | 95.7% precision; one app, one reviewer |

The numbers in bold are the fair estimates of accuracy. None of these results has been independently replicated. See [all benchmarks](benchmarks/README.md).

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
