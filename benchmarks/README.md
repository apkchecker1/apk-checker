# Benchmarks

| Benchmark | Date | Apps | Status | Strict | Counting partial |
|---|---|---|---|---:|---:|
| [Independent holdout](holdout-2026-11-24/README.md) | 2026-11-24 | 5 vulnerable + 3 control | One run, hand-graded, answer key frozen | **42%** (30/71) | 72% |
| [OWASP MAS apps and MASTG demos](owasp-mas/README.md), baseline, holdout set | 2026-11-26 | 121 runs | Frozen matchers | **48.0%** (of 246) | 65.9% |
| OWASP MAS, baseline, all items | 2026-11-26 | 121 runs | Frozen matchers | 54.6% (of 427) | 72.6% |
| OWASP MAS, round 2, all items | 2026-11-27 | 121 runs | Frozen matchers, **rules tuned on this corpus** | 71.0% (of 427) | 87.4% |
| [AndroGoat](androgoat/README.md) | 2026-11-22 | 1 | One run, reviewed | 80.0% recall, 95.7% precision | 86.7% recall |

Strict = the finding identifies the weakness itself. The first two rows are the fairest estimates of accuracy because the apps were not used to design rules before the run. Round 2 and AndroGoat measured apps that informed the rules, so treat them as regression results.

Read the [methodology](methodology.md) before comparing these numbers with any other tool.
