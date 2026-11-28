# Known limitations

- **Coverage is incomplete.** On apps never used for tuning, 42% (independent holdout) and 48% (OWASP MAS holdout set) of documented vulnerabilities were identified precisely, and 72% and 66% counting partial matches. See [Benchmarks](../benchmarks/README.md).
- **False positives occur.** On AndroGoat, 2 of 46 adjudicated findings were false positives. On three real control apps, at least 13 of 31 high or critical findings were false positives before the 2026-11-24 fixes; those fixes have not yet been measured on a new unseen set. 1 of 9 MASTG secure-implementation demos still gets a finding.
- **Basic is the shallowest level.** It does not run native analysis, data-flow tracing, SQL-injection, command-execution or code-loading rules, or runtime testing. Use Deep or Advanced when those matter.
- **Cross-platform apps.** Flutter, React Native, Xamarin, Cordova and Unity app logic is only partly analysed. Reports carry a coverage note; Cordova WebView bridge issues were still missed in the benchmark.
- **Lab artifacts.** The isolated emulator has no general internet access or physical camera. Crashes caused by this may still appear as low-severity, suspected findings.
- **Label calibration.** In the benchmark run, the custom URL scheme finding was marked confirmed because its component started at runtime, although the scheme itself was not exercised.
- **Uncorroborated signals.** Some labels rest on one signal, such as a packer signature that the review could not confirm.
- **Native analysis** is pattern-based, analyzes one CPU architecture per assessment, and does not prove exploitability. Automated native fuzzing is not offered as a verified capability.
- **ARM runtime visibility.** ARM native code running through translation on an x86_64 emulator has limited instrumentation.
- **Authentication.** One-time codes, CAPTCHA and third-party sign-in cannot be used for automated test accounts.
- **Business logic** and server-side flaws generally need manual testing.
- **AI** explains results and is not an independent verifier.
- **Benchmark scope.** The benchmarks use deliberately vulnerable training apps, one run per app and reviewers from the product team. They do not predict performance on production apps and have not been independently replicated.
