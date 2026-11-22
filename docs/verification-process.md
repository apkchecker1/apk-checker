# Verification process

| Evidence level | Meaning | Example |
|---|---|---|
| Potential | Pattern suggests a weakness | Unsafe API present |
| Statically supported | Code or configuration shows the condition | `android:debuggable=true` |
| Dynamically observed | Behavior was seen at runtime | Cleartext request captured |
| Verified PoC | A controlled test reproduced the effect | Exported component triggered with the expected result |

Rules applied to public claims:

- Static native indicators do not prove exploitability.
- A runtime observation does not always prove attacker impact.
- AI output is treated as explanation, not verification.
- Not every finding has a proof of concept. PoC support is limited to eligible Advanced assessments.

The AndroGoat review still found false positives and uncorroborated signals. See [limitations](limitations.md).
