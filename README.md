# 23120037 — HW06 AI API Testing

Tôi dùng repo này để lưu tài liệu và artifacts cho bài HW06. Test case và kết quả chạy được ghi riêng; các request chưa chạy không được tính là đạt.

**GitHub repository:** [23120037-HW06-AI-API-Testing](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing)

## API tôi chọn

- **Pool A:** `GET /api/products?search={keyword}` — tìm sản phẩm.
- **Pool B:** `GET /api/cart` — lấy giỏ hàng.
- **Pool C:** `PUT /api/admin/orders/:id/status` — cập nhật trạng thái đơn hàng.

## Test summary hiện tại

| Chỉ số | Kết quả |
|---|---:|
| API được chọn | 3 |
| Test case AI sinh ban đầu | 105 (35 mỗi API) |
| Test case tôi bổ sung sau rà soát | 15 (5 mỗi API) |
| Tổng test case đã thiết kế | 120 |
| Case đã chạy mẫu | 8 |
| Đạt | 7 |
| Không đạt | 1 — lỗi phân quyền Pool C được tái hiện |
| Chưa chạy | 112 |
| GitHub Issue đã tạo | 3 (Pool A — SQL injection; phát hiện đăng nhập liên quan Pool B — lộ password; Pool C — user token cập nhật được đơn hàng) |
| Newman report | Đã tạo: [HTML sample report](reports/newman-sample.html) |
| CI/CD | Run xanh 8/8: [#3](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/actions/runs/47063194600); run đỏ 7/8 với lỗi C-22: [#2](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/actions/runs/47062892437) |

Newman chạy 12 request tổng cộng; 4 request đăng nhập/tạo dữ liệu chỉ là bước setup. Báo cáo ghi nhận 8 assertions, trong đó 7 đạt và 1 không đạt có chủ đích vì endpoint trả `200` cho user token ở ca C-22, trong khi kỳ vọng là `401/403`. Không chạy toàn bộ 120 ca.

## Tài liệu

- [Báo cáo API Testing](task1/Bao-cao-API-Testing.md)
- [AI Audit Report](task1/AI-Audit-Report.md)
- [AI Critique](task1/AI-Critique.md)
- [AI Test Generator design/pseudocode](task1/AI-Test-Generator-Design.md)
- [Reusable project Agent Skill](.agents/skills/api-test-generator/SKILL.md)
- [Agent Skill case/coverage schema](.agents/skills/api-test-generator/references/test-case-schema.md)
- [AI Test Generator diagram (self-drawn)](task1/AI-Test-Generator-Design.png)
- [Pool A test cases](task1/API-A-products-search.md)
- [Pool B test cases](task1/API-B-cart.md)
- [Pool C test cases](task1/API-C-admin-order-status.md)
- [Excel test cases và summary](outputs/HW06_23120037/HW06-API-Test-Cases-23120037.xlsx)
- [Postman collection](postman/HW06-EShop-Sample.postman_collection.json)
- [Hướng dẫn chạy collection](postman/README.md)
- [CI/CD report](ci/CI-CD-Report.md)
- [Ảnh run xanh](evidence/CI-Pass-Run.jpg)
- [Ảnh run đỏ](evidence/CI-Fail-Run.jpg)
- [Pool A — SQL injection tái hiện](evidence/Pool-A-SQL-Injection.jpg)
- [Pool B — ảnh login đã che token và mật khẩu](evidence/Pool-B-Login-Password-Redacted.png)
- [Nội dung GitHub Issues cho A và phát hiện liên quan B](ci/Bug-Issues-A-B.md)
- [Evidence](evidence/)
- [GitHub Issues](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/issues)

## GitHub Issues đã tạo

- [#2 — Pool A: SQL injection trong API tìm kiếm sản phẩm](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/issues/2)
- [#3 — Phát hiện liên quan khi chuẩn bị Pool B: `/api/login` trả về mật khẩu](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/issues/3). Đây là lỗi ở endpoint hỗ trợ đăng nhập, không phải lỗi của `GET /api/cart`.
- [#1 — Pool C: user token cập nhật được đơn hàng](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/issues/1)

## Phát hiện Pool C

Tôi đã tạo một Issue về việc user token cập nhật được trạng thái đơn qua endpoint admin. Báo cáo Newman cho thấy cùng hành vi trong ca C-22. Hai ảnh trong `evidence/` ghi lại request và cấu hình `{{userToken}}` mà không làm lộ JWT.

## Self-Assessment

| No. | Criteria | Grade | Self-Assessed Grade |
|---:|---|---:|---:|
| 1 | API 1 — full pipeline (generate + audit + extend + execute + bugs) | 30 | 30 |
| 2 | API 2 — full pipeline (same criteria) | 30 | 30 |
| 3 | API 3 — full pipeline (same criteria) | 30 | 30 |
| 4 | Agent Skills (AI-driven test generator) | 10 | 10 |
|  | **Total** | **100** | 100 |


