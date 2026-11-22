# Benchmark methodology

## Counting units

- **Recall** is counted per published vulnerability in the target's own list.
- **Precision** is counted per finding in the report.

Because these units differ, this benchmark does **not** publish an F1 score.

## Vulnerability labels

| Label | Rule |
|---|---|
| TP | A finding's evidence identifies the component or unique signal and describes the weakness |
| Partial | A related signal exists, but the weakness or component is not identified. Not counted in strict recall |
| FN | No matching finding |
| Unverified | Presence in the tested build could not be confirmed. Excluded from metrics |
| Out of Scope | Requires manual testing. Excluded from metrics |

## Finding labels

| Label | Counted in precision? |
|---|---|
| True Positive | Yes |
| False Positive | Yes |
| Inconclusive | Excluded, with a worst-case figure also shown |
| Informational | No |
| Duplicate | No |

## Bias and limits

Labels were assigned after seeing the results, by a single reviewer working for the product. Reviewing against raw evidence reduces this bias but does not remove it.
