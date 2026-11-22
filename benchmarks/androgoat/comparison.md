# AndroGoat comparison

Results come from one assessment run on 2026-11-22 (UTC) of the then-current platform version and were reviewed by one reviewer. They have not been independently replicated.

## Summary

| Vulnerability result | Count |
|---|---:|
| True positive | 24 (12 with runtime evidence, 12 static) |
| Partial | 2 |
| False negative | 4 |
| Unverified | 1 |
| Out of scope | 2 |
| **Total** | **33** |

| Finding review | Count |
|---|---:|
| True positive | 44 |
| False positive | 2 |
| Inconclusive | 2 |
| Informational | 9 |
| Duplicate | 1 |
| **Total** | **58** |

- Strict recall: 24/30 = **80.0%**
- Recall counting partial matches: 26/30 = 86.7%
- Precision: 44/46 = **95.7%**
- Worst-case precision: 44/48 = 91.7%

## Detection table

| Vulnerability | Expected | Detected | Verification | Result |
|---|---|---|---|---|
| AG-01 Root detection | Yes | Yes | Dynamic | TP |
| AG-02 Emulator detection | Yes | Yes | Static | Partial |
| AG-03 Insecure storage: SharedPreferences 1 | Yes | Yes | Dynamic | TP |
| AG-04 Insecure storage: SharedPreferences 2 | Yes | No | None | FN |
| AG-05 Insecure storage: SQLite | Yes | Yes | Static | TP |
| AG-06 Insecure storage: temp files | Yes | Yes | Static | TP |
| AG-07 Insecure storage: external storage | Yes | Yes | Dynamic | TP |
| AG-08 Keyboard cache | Yes | Yes | Static | TP |
| AG-09 Insecure logging | Yes | Yes | Dynamic | TP |
| AG-10 Input validation: XSS | Yes | No | None | FN |
| AG-11 Input validation: SQL injection | Yes | Yes | Static | TP |
| AG-12 Input validation: WebView URL | Yes | Yes | Static | TP |
| AG-13 Input validation: QR code XSS | Yes | No | None | FN |
| AG-14 Unprotected activity | Yes | Yes | Dynamic | TP |
| AG-15 Unprotected service | Yes | Yes | Dynamic | TP |
| AG-16 Unprotected broadcast receiver | Yes | Yes | Dynamic | TP |
| AG-17 Unprotected content provider | Yes | Yes | Static | TP |
| AG-18 Insecure clipboard use | Yes | Yes | Dynamic | TP |
| AG-19 Hardcoded secret: shopping cart | Yes | No | None | FN |
| AG-20 Hardcoded secret: AI | Yes | Yes | Static | TP |
| AG-21 Hardcoded secret: cloud service | Yes | Yes | Static | TP |
| AG-22 Network: cleartext HTTP | Yes | Yes | Dynamic | TP |
| AG-23 Network: HTTPS interception | Yes | Yes | Dynamic | Partial |
| AG-24 Certificate pinning: OkHttp3 | Yes | Yes | Dynamic | TP |
| AG-25 Certificate pinning: Network Security Config | Yes | Yes | Dynamic | TP |
| AG-26 Network Security Config misconfiguration | Yes | Yes | Static | TP |
| AG-27 Debuggable build | Yes | Yes | Static | TP |
| AG-28 allowBackup enabled | Yes | Yes | Static | TP |
| AG-29 Custom URL scheme | Yes | Yes | Static | TP |
| AG-30 Broken cryptography | Yes | Yes | Dynamic | TP |
| AG-31 Firebase misconfiguration | Unconfirmed | No | None | Unverified |
| AG-32 Binary patching | Yes | No | None | Out of Scope |
| AG-33 Biometric authentication | Yes | No | None | Out of Scope |

## False negatives

| ID | Vulnerability | Note |
|---|---|---|
| AG-04 | Insecure storage: SharedPreferences 2 | No storage finding references this exercise. |
| AG-10 | Input validation: XSS | No matching finding. |
| AG-13 | Input validation: QR code XSS | No matching finding. |
| AG-19 | Hardcoded secret: shopping cart | No hardcoded-secret finding references this file. |

## False positives

| ID | Finding | Severity | Reason |
|---|---|---|---|
| AG-F12 | Broadcast Receiver (androidx.profileinstaller.ProfileInstallReceiver)  | info | Library receiver protected by a platform permission; not an app weakness. |
| AG-F58 | App crashes when device hardware (camera) is unavailable: java.lang.Ru | low | Caused by the emulator having no camera. The platform marked it as a suspected lab artifact. |

## Inconclusive findings

| ID | Finding | Severity | Reason |
|---|---|---|---|
| AG-F26 | Packer detected: DexGuard | medium | Packer signature was not corroborated; the string 'DexGuard' does not appear in the DEX files. |
| AG-F30 | Password / PIN input is not masked and keeps keyboard suggestions | medium | The layout sets no input type, but masking applied in code was not ruled out. |

## Change from the previous run

| Metric | 2026-11-19 | 2026-11-22, before label fixes | 2026-11-22, after label fixes | 2026-11-22, current |
|---|---:|---:|---:|---:|
| Strict recall | 66.7% (20/30) | 80.0% (24/30) | 80.0% (24/30) | 80.0% (24/30) |
| Recall counting partial matches | 83.3% (25/30) | 86.7% (26/30) | 86.7% (26/30) | 86.7% (26/30) |
| Precision | 85.7% (30/35) | 86.0% (43/50) | 91.7% (44/48) | 95.7% (44/46) |
| Worst-case precision | 76.9% (30/39) | 81.1% (43/53) | 88.0% (44/50) | 91.7% (44/48) |

The current precision rose because repeated reports of one lab crash and duplicate network findings were merged. Detection did not change. Experimental rules tuned on this benchmark were disabled and are not part of these results.

The scored set of 30 vulnerabilities and the labelling rules did not change between runs.

## Label quality

The review did not change any reported CWE in this run. Reported and reviewed values are both kept in [actual-findings.json](actual-findings.json).
