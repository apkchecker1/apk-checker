# GitHub Actions example

**Status: draft.** The YAML has been syntax-checked, but it has not been run against the live API.

Requirements: a plan with API and CI/CD access, plus a repository secret named `APK_CHECKER_API_KEY`.

Copy [apk-checker.example.yml](apk-checker.example.yml) to `.github/workflows/` and change the APK path. Only submit apps you are authorized to test: the workflow sends that confirmation with each upload.

This example is licensed under the [MIT License](LICENSE).
