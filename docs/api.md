# API reference

Base URL: `https://apk-checker.com`

API access requires a plan that includes it. Send your project key in the `X-API-Key` header and store it as a secret.

## Submit an assessment

`POST /api/scans` (`multipart/form-data`)

| Field | Required | Description |
|---|---|---|
| `file` | Yes | App file |
| `scan_type` | No | `quick` (Basic, default), `deep` or `advanced` |
| `accept_tos` | Yes | Must be `true` |
| `authorized` | Yes | Must be `true`; confirms you are authorized to test this app |

```bash
curl -sS https://apk-checker.com/api/scans \
  -H "X-API-Key: $APK_CHECKER_API_KEY" \
  -F "file=@app-release.apk" \
  --form-string "scan_type=quick" \
  --form-string "accept_tos=true" \
  --form-string "authorized=true"
```

The response includes `id`, `status`, `scan_type`, `package`, `abis`, `quota_kind` and `quota_remaining`.

## Get status and findings

`GET /api/scans/{id}`

`status` is one of `queued`, `static_running`, `dynamic_running`, `ai_running`, `reporting`, `done` or `failed`. The amount of finding detail depends on your plan.

## Download a report

- `GET /api/reports/{id}.json` requires the full-report entitlement.
- `GET /api/reports/{id}.pdf?variant=full` requires the PDF entitlement. Other variants are `executive`, `remediation` and `attestation`.

## CI/CD gate

`GET /api/ci/scans/{id}/gate?fail_on=high` (plan with CI/CD)

`fail_on` is `critical`, `high`, `medium` or `low`.

```json
{
  "scan_id": 123,
  "status": "done",
  "done": true,
  "fail_on": "high",
  "pass": false,
  "blocking_findings": 2,
  "counts": {"info": 1, "low": 0, "medium": 3, "high": 2, "critical": 0},
  "risk_score": 62
}
```

The values above are illustrative. While the assessment is running, `done` is `false` and `pass` is absent.

## Common errors

| Code | Meaning |
|---|---|
| 400 | Invalid input or required confirmation missing |
| 401 | Invalid or revoked API key |
| 403 | Not permitted by key scope or plan |
| 404 | Assessment not found or not accessible |
| 413 | File exceeds the plan's upload limit |
| 429 | Plan's concurrent assessment limit reached |
