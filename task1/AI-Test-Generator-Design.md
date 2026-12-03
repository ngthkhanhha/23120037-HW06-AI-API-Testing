# Thiết kế AI Test Generator — thiết kế và pseudocode

> Tôi dùng AI để hỗ trợ biên tập pseudocode, tự thiết kế và vẽ sơ đồ tại [AI-Test-Generator-Design.png](AI-Test-Generator-Design.png), rồi đóng gói quy trình thành [project-level Agent Skill](../.agents/skills/api-test-generator/SKILL.md). Pseudocode mô tả thiết kế của generator; Agent Skill là artifact tái sử dụng đi kèm.

## Mục tiêu

Đầu vào là API specification và một feature/API được chọn. Bộ sinh tạo test case có thể truy vết về đặc tả, phủ phân vùng đầu vào, state transition, bảo mật và schema. Bộ sinh không tự bịa expected result cho phần đặc tả còn mơ hồ; các trường hợp đó được gắn `INCOMPLETE` để người kiểm thử quyết định.

## Dữ liệu trung gian

- `Contract`: method, path, auth, headers (including API-specific header parameters), path/query parameters, request schema, response schemas/status codes, source references.
- `CoverageItem`: nhóm cần phủ, partition/state/security rule/schema assertion, giá trị thử, oracle source.
- `TestCase`: id, mục tiêu, phân loại, tiền điều kiện, request, expected result, source reference, nhãn audit và lý do.
- `CoverageLedger`: các parameter partitions, state transitions, SEC rules và schema assertions đã có test tương ứng.

## Pseudocode

~~~text
function GENERATE_API_TESTS(specification, selected_api, minimum_cases = 35):
    contract = PARSE_ENDPOINT(specification, selected_api)
    if contract is missing required endpoint details:
        return NEEDS_HUMAN_CLARIFICATION(contract.missing_fields)

    coverage_items = []
    coverage_items += PARTITION_EACH_PARAMETER(
        contract.path_parameters
        + contract.query_parameters
        + contract.header_parameters
    )
    coverage_items += PARTITION_EACH_FIELD(contract.request_schema)
    coverage_items += STATE_TRANSITIONS(contract.feature_state_machine)
    coverage_items += SECURITY_CASES(contract.auth, SEC_01_to_SEC_07)
    coverage_items += RESPONSE_SCHEMA_ASSERTIONS(contract.response_schemas)

    ledger = EMPTY_COVERAGE_LEDGER(coverage_items)
    candidates = []

    for item in coverage_items:
        prompt = BUILD_FOCUSED_PROMPT(
            endpoint=contract,
            one_coverage_item=item,
            require_source_citation=true,
            forbid_invented_oracles=true
        )
        proposed = ASK_AI_FOR_CASES(prompt)

        for case in proposed:
            case.source = TRACE_TO_SPEC_OR_REQUIREMENT(case, specification)
            case = NORMALIZE_REQUEST_AND_EXPECTATION(case)

            if not REQUEST_MATCHES_ENDPOINT(case, contract):
                case.audit_label = INVALID
                case.audit_reason = "Method/path/field không khớp contract"
            else if EXPECTATION_HAS_NO_SUPPORTED_ORACLE(case, contract):
                case.audit_label = INCOMPLETE
                case.audit_reason = "Thiếu căn cứ expected result trong đặc tả"
            else if DUPLICATES_EXISTING_INTENT(case, candidates):
                existing_case = FIND_EXISTING_CASE_WITH_SAME_INTENT(case, candidates)
                if CASE_COVERS_ITEM(existing_case, item):
                    ledger.mark_covered(item, existing_case.id)
                continue
            else:
                case.audit_label = VALID_PENDING_HUMAN_REVIEW
                candidates.append(case)
                ledger.mark_covered(item, case.id)

    while COUNT_UNIQUE(candidates) < minimum_cases
          or ledger.has_required_gaps():
        gaps = ledger.uncovered_items()
        prompt = BUILD_GAP_FILL_PROMPT(contract, gaps, existing_case_titles(candidates))
        new_cases = ASK_AI_FOR_CASES(prompt)
        candidates = VALIDATE_TRACE_AND_DEDUP(new_cases, candidates, contract)
        ledger = UPDATE_COVERAGE_LEDGER(candidates, coverage_items)
        if NO_PROGRESS_FOR_TWO_ROUNDS(candidates, ledger):
            return NEEDS_HUMAN_CLARIFICATION(candidates, ledger.uncovered_items())

    human_review = PRESENT_CASES_FOR_STUDENT_AUDIT(candidates)
    corrected = APPLY_STUDENT_CORRECTIONS(human_review)
    final_cases = RECHECK_SCHEMA_AND_COVERAGE(corrected, contract, ledger)

    return EXPORT(
        markdown=final_cases,
        spreadsheet=final_cases + ledger,
        postman_template=convert_executable_cases(final_cases),
        audit_log=prompts_outputs_and_student_edits
    )
~~~

## Quyết định thiết kế thể hiện trong sơ đồ tôi tự vẽ

Tôi tự vẽ các khối theo luồng: **API Specification + API được chọn → Trích xuất contract → Lập coverage ledger (partition/state/security/schema) → AI sinh từng nhóm test → Kiểm tra traceability, oracle, schema và trùng lặp → Bù coverage còn thiếu → Người học audit/sửa → Xuất Markdown, Excel, Postman và audit log**. Sơ đồ có vòng lặp khi còn coverage chưa xử lý hoặc còn thiếu; nhánh `INCOMPLETE` đi tới người học để làm rõ. Nhánh ca trùng kiểm tra xem ca hiện có đã bao phủ `CoverageItem` chưa trước khi đánh dấu ledger.

Tôi tự thao tác sơ đồ trong công cụ vẽ và export thành PNG. Tôi đóng gói hướng dẫn thành Agent Skill để có thể tái sử dụng quy trình cho API khác.

## Tiêu chí tôi dùng để rà soát thiết kế

1. Tôi gắn từng `CoverageItem` với yêu cầu/spec phù hợp của API đã chọn.
2. Tôi loại hoặc sửa ca `INVALID`, đồng thời ghi rõ oracle còn thiếu ở ca `INCOMPLETE`.
3. Tôi kiểm tra bộ test có ít nhất 35 ca/API trước khi tính 5 ca mở rộng do tôi tự thêm.
4. Tôi trình bày pseudocode như thiết kế dự kiến; tôi không mô tả generator độc lập như một công cụ đã chạy.
