# Test case and coverage schema

Use this schema when preparing API test cases. Keep the student-facing table concise; retain source and audit details so every expectation can be reviewed.

## Test case fields

| Field | Meaning |
|---|---|
| ID | Stable case identifier, unique within the selected API. |
| Coverage item | Parameter partition, transition, security rule, or schema assertion exercised. |
| Source/oracle | Specification section or requirement that supports the expected result; write `unspecified` and mark `INCOMPLETE` when absent. |
| Preconditions | Required account role, token, resource state, or setup data. Do not include secret values in the report. |
| Request | Method, path, query, API-specific headers, and body. Use variables for host, student ID, tokens, and test data where appropriate. |
| Steps | Ordered setup and request actions needed to reproduce the case. |
| Expected result | Observable response/status/schema/state behavior supported by the cited source. Do not put observed results here. |
| Audit label | `VALID`, `INVALID`, or `INCOMPLETE`; while awaiting the student's audit, use `VALID_PENDING_HUMAN_REVIEW` internally. |
| Audit reason | Short explanation for the label, including the contract conflict or missing oracle. |
| Actual result | Leave blank until this case is executed; then record the observed result and evidence reference. |

## Coverage ledger fields

| Field | Meaning |
|---|---|
| Coverage item ID | Stable identifier for a single required partition, transition, security requirement, or schema assertion. |
| Category | `path`, `query`, `header`, `request-schema`, `state-transition`, `security`, or `response-schema`. |
| Source | Exact specification/requirement reference. |
| Applicability | Applicable, not applicable with reason, or unresolved. |
| Covering case IDs | Only valid cases that actually exercise the item. A duplicate may cover the item only if its existing case does. |
| Status | `uncovered`, `covered`, or `needs-human-clarification`. |

## Audit distinctions

- `VALID`: a requirement-backed candidate; human review may still refine it.
- `INVALID`: reject or correct it because it conflicts with the contract or targets the wrong operation.
- `INCOMPLETE`: keep only as an exploratory case until a human supplies or confirms the missing expected-result rule.
- `VALID_PENDING_HUMAN_REVIEW`: internal generation-stage state; do not report it as student-audited.
