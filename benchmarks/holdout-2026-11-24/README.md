# Benchmark: independent holdout, 2026-11-24

A one-shot test on apps that had never been used to design or tune detection rules.

## Setup

- **Vulnerable apps:** Allsafe, InjuredAndroid, Damn Vulnerable Bank, Vuldroid, PIVAA.
- **Control apps** (real, well-maintained apps): FairEmail, Element, VLC.
- The answer key (71 documented vulnerabilities) was frozen and hashed before any scan, and checked unchanged after grading.
- One Advanced assessment per app. No tuning before the result was recorded.
- Graded by hand from finding titles, components and code snippets, by a member of the product team. A second reviewer has not yet checked it.

**full** = right issue at the right component. **partial** = right issue class, or only the exposure of the right component. **missed** = nothing relevant.

## Result

| App | Items | Full | Partial | Missed | Full % | Full+partial % |
|---|---:|---:|---:|---:|---:|---:|
| Allsafe | 13 | 7 | 4 | 2 | 54 | 85 |
| InjuredAndroid | 18 | 2 | 7 | 9 | 11 | 50 |
| Damn Vulnerable Bank | 5 | 1 | 4 | 0 | 20 | 100 |
| Vuldroid | 8 | 3 | 3 | 2 | 38 | 75 |
| PIVAA | 27 | 17 | 3 | 7 | 63 | 74 |
| **Total** | **71** | **30** | **21** | **20** | **42** | **72** |

PIVAA item 25 is documented but its code is not in the tested APK. It stays in the frozen key as missed, so the total is slightly conservative.

## Control apps

All three control apps received the same risk score as a deliberately vulnerable app. Of 31 distinct high or critical findings on them, at least 13 (42%) were clear false positives:

- 9 "possible hardcoded secret" findings on parameter names such as `token_type`;
- 3 URL host-check findings on ordinary `contains()` calls;
- 1 stored-endpoint finding on a ringtone URI.

`AES/GCM/NoPadding` was also wrongly labelled a weak cipher.

## After this test

Fixes for these false positives, a cap so that a report with no confirmed issue cannot reach the high-risk band, and new rules for several misses (deserialization, WebView injection, dynamic code loading, secrets in literals) were deployed afterwards. Because they were designed from this set, the set is now used: **42% / 72% remains the figure for this test**, and a new unseen set is needed to measure the improvement.
