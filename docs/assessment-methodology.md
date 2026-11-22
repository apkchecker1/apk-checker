# Assessment methodology

1. **Intake.** The file is hashed and queued. The submitter must accept the terms and confirm authorization.
2. **Static analysis.** Manifest, configuration, decompiled code, embedded secrets, cryptography, network settings and third-party components are reviewed.
3. **Native and data-flow analysis (Deep, Advanced).** Native libraries are checked for memory-safety patterns, and sensitive data flows are traced.
4. **Runtime testing (Advanced).** The app runs on an instrumented emulator in an isolated lab while storage, traffic, crashes and sensitive API use are observed.
5. **Correlation.** Duplicate findings are merged. Agreement between static and runtime evidence can raise confidence.
6. **Explanation.** A language model hosted on the platform's own infrastructure writes a plain-language explanation.
7. **Reporting.** Results are published as JSON and PDF, depending on plan.

If an analysis stage does not finish, the report's coverage section shows that. A missing result from that stage must not be read as a clean result.
