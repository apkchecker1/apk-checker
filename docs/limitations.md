# Known limitations

- **Coverage is incomplete.** On AndroGoat, 4 of 30 scored vulnerabilities were missed and 2 were only partly identified.
- **False positives occur.** 2 of 46 adjudicated findings were false positives.
- **Lab artifacts.** The isolated emulator has no general internet access or physical camera. Crashes caused by this may still appear as low-severity, suspected findings.
- **Label calibration.** In the benchmark run, the custom URL scheme finding was marked confirmed because its component started at runtime, although the scheme itself was not exercised.
- **Uncorroborated signals.** Some labels rest on one signal, such as a packer signature that the review could not confirm.
- **Native analysis** is pattern-based, analyzes one CPU architecture per assessment, and does not prove exploitability. Automated native fuzzing is not offered as a verified capability.
- **ARM runtime visibility.** ARM native code running through translation on an x86_64 emulator has limited instrumentation.
- **Authentication.** One-time codes, CAPTCHA and third-party sign-in cannot be used for automated test accounts.
- **Business logic** and server-side flaws generally need manual testing.
- **AI** explains results and is not an independent verifier.
- **Benchmark scope.** One training app, one run and one reviewer do not predict performance on production apps.
