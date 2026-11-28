# Benchmark: OWASP MAS apps and MASTG demos

An automated benchmark of the platform against the OWASP Mobile Application Security (MAS) test apps and the MASTG demo apps, run on the production platform.

> **Which number to quote.** The fair estimate of accuracy is the **2026-11-26 baseline on the holdout set: 48.0% strict, 65.9% counting partial matches.** The 2026-11-27 "round 2" figures are higher because detection rules were then improved using the misses from this same dataset. Round 2 is a regression result, not an accuracy claim.

## Corpus

| Group | What it is |
|---|---|
| MASTG demos | Small apps from OWASP MASTG, each with one documented weakness (built from the MASTG sources) |
| MASTG demos, `pass` kind | Secure implementations, used to measure false positives |
| UnCrackable L1–L4 | OWASP crackmes (native code, obfuscation, anti-tampering) |
| Reference apps | AndroGoat, OVAA, BugBazaar, InsecureBankv2, InsecureShop, DIVA, DVHMA, Sieve, VulnForum, MASTG Hacking Playground, MASTestApp-Android-NETWORK, Finstergram, Flutter and Xamarin pinning samples, RootBeer sample |
| Baseline | MASTestApp-Base, run on all three levels. Findings already present in it are not credited to a demo |

121 assessment runs in total: Basic 68, Deep 13, Advanced 40. Each app was assigned the lowest assessment level able to detect its documented weaknesses; some apps were also run on other levels as controls.

## Method

- **Ground truth** is each target's own published list (MASTG test/MASWE pages or the project README). Items that need a human (business logic, manual exploitation) are marked `manual` and excluded.
- **Matchers were frozen before any result was seen** and were not changed afterwards. Both runs below are scored by the same matchers.
- **full** = a finding reports the weakness itself. **partial** = a generic signal or the same mechanism without identifying the weakness. **missed** = nothing relevant.
- **Holdout set** = apps that had not been used to design detection rules before 2026-11-26. **Regression set** = AndroGoat, BugBazaar, InsecureBankv2, MASTG Hacking Playground Java and OVAA, which had been used earlier.
- No rule changes were made during a run.

## Results

427 scored items (29 manual items excluded).

| Group | Items | Baseline full | Baseline full+partial | Round 2 full | Round 2 full+partial |
|---|---:|---:|---:|---:|---:|
| **All** | 427 | 54.6% | 72.6% | 71.0% | 87.4% |
| Basic level | 145 | 35.2% | 51.0% | 66.9% | 80.7% |
| Deep level | 85 | 58.8% | 81.2% | 62.4% | 84.7% |
| Advanced level | 197 | 67.0% | 84.8% | 77.7% | 93.4% |
| **Holdout set** | 246 | **48.0%** | **65.9%** | 72.8%\* | 87.4%\* |
| Regression set | 181 | 63.5% | 81.8% | 68.5% | 87.3% |

\* No longer a holdout in round 2: the round-2 rules were designed from the baseline misses.

**False positives on secure implementations** (`pass` demos, 9 scored): 5 in the baseline, 1 in round 2. The baseline ones were protections (root, emulator and debugger checks) reported as risks; these are now reported as informational. The one remaining is a runtime plaintext-crypto observation plus a generic "hardcoded sensitive information" pattern on MASTG-DEMO-0060.

### By target (round 2, automatable items only)

| Target | Level | Found |
|---|---|---:|
| UnCrackable L1–L4 | Basic / Deep | 12/12 |
| OVAA | Advanced | 17/17 |
| BugBazaar | Advanced | 39/42 |
| AndroGoat | Advanced | 26/29 |
| InsecureBankv2 | Advanced | 16/19 |
| DIVA | Deep | 10/13 |
| InsecureShop | Basic | 12/18 |
| MASTG Hacking Playground Java | Basic | 6/12 |
| DVHMA (Cordova) | Basic | 0/3 |
| MASTG demos (71 runs) | all | 75/84 |

This table is a separate review, not the matcher score above. It counts only each target's assigned level, drops items that cannot be detected automatically or are absent from the tested APK, and counts an item as found when the frozen matcher gives `full` **or** a reviewer reading the report finds a finding that names the right file or component and the right weakness. Generic signals are not counted. On the same basis the baseline found 167/269 (62.1%) and round 2 found 232/269 (86.2%).

Per-run matcher figures for both runs are in [`results-by-run.csv`](results-by-run.csv).

### By MASVS category (MASTG demos)

| Category | Baseline full | Round 2 full |
|---|---:|---:|
| MASVS-AUTH | 0.0% | 100.0% |
| MASVS-CODE | 10.0% | 40.0% |
| MASVS-CRYPTO | 54.5% | 100.0% |
| MASVS-NETWORK | 40.0% | 100.0% |
| MASVS-PLATFORM | 58.3% | 87.5% |
| MASVS-PRIVACY | 66.7% | 100.0% |
| MASVS-RESILIENCE | 23.1% | 100.0% |
| MASVS-STORAGE | 38.5% | 92.3% |

Each category has 3–24 demo items, so one item moves a percentage a lot. These are round-2 figures on demos that informed the rules.

## What changed between the runs

Changes were driven by the baseline misses and checked against the secure demos and MASTestApp-Base for new false positives:

- Basic now runs a core set of Android code rules (storage, logging, WebView, intents, providers, hard-coded keys, deserialization, path traversal). Before, these ran only on Deep and Advanced.
- New rules for biometric authentication, TLS validation, weak key sizes and seeds, WebView settings, backup and external-storage exposure, and in-code UI protections.
- Code that the decompiler cannot fully restructure is now analysed instead of skipped.
- Flutter and Xamarin pinning are recognised, and cross-platform apps get a coverage note.
- Runtime data from instrumentation (plaintext seen at the cipher, personal data sent to analytics, secrets in logs) is turned into findings.
- Protections (root, emulator, debugger, Frida detection) are reported as informational, not as risks.
- MASVS mappings were corrected to follow each MASWE entry.

Three round-2 runs were repeated after a defect that silently dropped one analyser's findings was fixed. Their pre-fix results were discarded.

## Still missed

Examples of automatable items that are still missed or only partly found: WebView JavaScript bridge injection in Cordova apps (DVHMA), XSS from QR-code input (AndroGoat), clipboard exposure (InsecureBankv2, BugBazaar), arbitrary code execution via package context and a known-vulnerable component without a CVE (InsecureShop), and several MASTG Playground storage, WebView and code-injection cases on the Basic level.

## Limits

- One run per app per round, on one platform version per round.
- Scoring was automatic with frozen matchers, but the matchers and ground-truth extraction were written by the product team. Not independently replicated.
- Training apps contain deliberate, textbook weaknesses. These figures do not predict performance on production apps. See also the [independent holdout](../holdout-2026-11-24/README.md), which used apps outside this corpus.
- Because round 2 was tuned on this corpus, a new unseen set is needed to measure accuracy again.
