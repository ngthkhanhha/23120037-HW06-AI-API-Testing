---
name: api-test-generator
description: Generate auditable API test cases from a supplied API specification, selected endpoint, and stated requirements. Use for stepwise coverage design, oracle checking, deduplication, gap filling, and export preparation; do not use to claim tests were executed.
---

# API Test Generator

Generate test-case proposals that can be traced to an API contract. Do not fill gaps in the specification with invented behavior. Keep generation, human audit, execution, and reporting as separate stages.

## Inputs

Ask for or locate:

- the API specification and any separately stated functional/security requirements;
- the selected method and endpoint;
- the target number of AI-generated cases (use 35 when following HW06);
- any output format requested by the user.

If the selected endpoint cannot be identified or a required contract detail is missing, state what is missing and ask for clarification. Do not guess the method, path, authentication, request fields, response status, or schema.

## Workflow

1. **Extract the contract.** Record method, path, authentication, API-specific headers, path/query parameters, request schema, documented response statuses and schemas, and the source section for each fact. Distinguish specification facts from implementation observations.
2. **Build a coverage ledger.** Create coverage items for every applicable path, query, API-specific header, and request-schema field partition. Add documented state transitions, relevant security requirements (for example SEC-01–SEC-07), and response-schema assertions. Mark a category not applicable only with a short reason. If a response schema or rule is unspecified, do not invent one.
3. **Generate in focused rounds.** Ask the model for cases for one coverage item or a small coherent group at a time. Require each proposal to cite its contract/requirement source and include a concrete request and an expected result supported by that source. Avoid destructive payloads and duplicate test intent.
4. **Audit each proposal.** Normalize its request and check method/path/fields against the contract, check that the expected result has an oracle, then check for duplicate intent:
   - `INVALID`: the request conflicts with the contract or tests behavior outside the selected endpoint. Explain the conflict and propose a correction or removal.
   - `INCOMPLETE`: the case is useful to explore, but its expected result is not specified well enough to pass/fail. State the missing oracle and leave it for human clarification.
   - `VALID_PENDING_HUMAN_REVIEW`: the request and expected result are supported by cited requirements and the intent is distinct. This is a candidate, not proof that the student has audited it.
5. **Update coverage correctly.** Add valid candidates to the ledger. If a proposal duplicates an existing case, find that case; mark the current coverage item covered by the existing case only when it actually tests that item. Otherwise leave the item uncovered for gap filling. Never count an invalid or incomplete case as valid coverage.
6. **Fill gaps.** When the unique valid-candidate count is below the target or required coverage remains uncovered, generate for the uncovered items and recheck traceability and duplicates. If two consecutive rounds make no progress, stop and ask the human to clarify or revise the target/contract; do not loop indefinitely.
7. **Hand off for human audit.** Present the cases, source citations, audit labels/reasons, and uncovered items. Ask the student to review and make corrections. Do not say “human audited”, “approved”, or “self-added” until the user confirms or provides that work.
8. **Prepare exports.** After human edits, recheck request/schema consistency and the coverage ledger. Export only the formats requested, such as Markdown, spreadsheet rows, or an executable Postman draft. Keep prompts, AI output, and human edits distinguishable in the audit log.

## HW06 rules when applicable

- Generate at least 35 AI proposals per selected API first. The student must independently add at least five missed cases; do not generate those five on the student's behalf or label AI output as student-authored. You may review or format cases the student supplies.
- Cover input partitions, applicable state transitions, security, and schema validation. Only test requirements that apply to the selected operation; cite the exact source and mark unspecified expected behavior `INCOMPLETE`.
- Add `X-Student-Id: {StudentID}` to Postman request templates when preparing HW06 artifacts. Keep secrets out of committed environments, reports, and screenshots.
- Do not execute requests by default. Execution can alter server state; do it only when the user asks, the target is identified, and the request is within the authorized test environment. Record observed results separately from expected results. Do not claim a full suite ran when only representative cases were executed.
- The required AI Test Generator diagram must be drawn by the student. This skill may help explain or review the design, but must not generate a replacement diagram or claim AI-generated artwork is self-drawn.
- An installable skill or demo video is separate from test generation. Never claim implementation or video completion unless the artifact exists.

For a consistent case table, labels, and coverage ledger, use [references/test-case-schema.md](references/test-case-schema.md).
