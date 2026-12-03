# Báo cáo kiểm thử API EShop — HW06

**MSSV:** 23120037  
**SUT:** EShop API chạy cục bộ tại `http://localhost:3000`  
**Công cụ đã dùng:** ChatGPT (Codex), Postman Desktop  
**Phạm vi thực thi:** Chạy một số ca mẫu; không chạy toàn bộ 120 ca.

## 1. API tôi chọn

| Nhóm | API | Mục đích |
|---|---|---|
| A | `GET /api/products?search={keyword}` | Tìm kiếm sản phẩm theo tên (FR-05). |
| B | `GET /api/cart` | Lấy giỏ hàng theo danh tính trong user token (FR-07). |
| C | `PUT /api/admin/orders/:id/status` | Cập nhật trạng thái đơn hàng và kiểm tra quyền (FR-10, FR-12, FR-18). |

Tôi đã chuẩn bị 35 ca ban đầu cho mỗi API và tự bổ sung 5 ca mở rộng cho mỗi API, tổng cộng 120 ca được thiết kế. Tôi tự audit bộ 35 ca, sau đó nhờ AI hỗ trợ rà câu chữ và đề xuất chỉnh sửa. Tôi đã xem lại và đồng ý với kết luận được ghi trong từng file. Việc chuẩn bị 120 ca không có nghĩa là tôi đã chạy hết 120 ca.

## 2. Cách tôi thực hiện

Tôi đọc `api_specification.md` và các yêu cầu liên quan trong README của SUT, tách những gì đặc tả nói rõ khỏi những điểm còn thiếu. Tôi dùng AI theo từng bước để trích xuất hợp đồng API, phân vùng đầu vào, lập test case, tự rà soát từng ca và thêm các ca AI bỏ sót. Các chi tiết chưa được đặc tả được giữ nhãn `INCOMPLETE` thay vì tự đặt ra oracle.

Mỗi request Postman được thiết lập header `X-Student-Id: 23120037` bằng script ở collection. Ảnh `../evidence/Postman-Student-Id.png` ghi lại header và request thành công. Tôi chỉ chạy một tập request đại diện để xác nhận server, dữ liệu seed, xác thực và một số luồng quan trọng.

## 3. Kết quả chạy mẫu

| Nhóm | Ca chạy mẫu | Kết quả quan sát | Bằng chứng |
|---|---|---|---|
| A | Lấy danh sách sản phẩm; tìm `iPhone 15 Pro Max` | Cả hai request trả `200 OK`; truy vấn tìm tên trả sản phẩm phù hợp. Tôi cũng tái hiện payload `' OR 1=1 --`, trả toàn bộ năm sản phẩm seed. | `../evidence/Postman-Student-Id.png`; `../evidence/Pool-A-SQL-Injection.jpg`. |
| B | Đăng nhập user seed; lấy giỏ bằng user token | Đăng nhập trả `200 OK`; `GET /api/cart` trả `200 OK` với `[]`. Trong response đăng nhập có trường `user.password` chứa mật khẩu dạng rõ. | Chưa lưu ảnh riêng đã khử thông tin nhạy cảm; không dùng ảnh có JWT/mật khẩu để nộp công khai. |
| C | Tạo đơn #1; admin chuyển `pending → confirmed → shipping → delivered` | Tạo đơn và ba lần cập nhật đều trả `200 OK`. | Request/response quan sát trong Postman; chưa lưu ảnh riêng cho luồng thành công. |
| C | Thử `delivered → canceled` trên đơn #1 | Trả `400 Bad Request`, thông báo `Invalid state transition from delivered to canceled`; hành vi đúng kỳ vọng. | `../evidence/C-Delivered-to-Canceled.png`. |
| C | Tạo đơn #2; gọi endpoint cập nhật trạng thái với user token, chuyển `pending → confirmed` | Trả `200 OK`, `Order status updated`. Đây là dấu hiệu user thường có thể gọi endpoint quản trị. | Hai ảnh kết hợp: `../evidence/C-User-Updates-Order.png` cho URL, body và phản hồi; `../evidence/C-User-Updates-Order-Authorization.png` cho thấy cấu hình Bearer Token là `{{userToken}}`, không lộ JWT. |

Tôi đã chạy lại 8 ca đại diện bằng Newman trong collection `../postman/HW06-EShop-Sample.postman_collection.json`. Newman gửi 12 request (8 ca kiểm thử và 4 request setup), ghi nhận 8 assertions: 7 đạt và 1 không đạt. Ca C-22 trả `200 OK` khi dùng user token trong khi kỳ vọng là `401/403`, xác nhận lại lỗi phân quyền đã quan sát bằng Postman. Báo cáo HTML là `../reports/newman-sample.html`; report không chứa request/response headers hoặc bodies. Tôi không chạy toàn bộ 120 ca.

## 4. Kết quả audit test case

| API | Số ca ban đầu | VALID | INCOMPLETE | INVALID | Ca mở rộng do tôi thêm sau khi AI bỏ sót |
|---|---:|---:|---:|---:|---:|
| Pool A — tìm kiếm sản phẩm | 35 | 10 | 25 | 0 | 5 |
| Pool B — xem giỏ hàng | 35 | 16 | 19 | 0 | 5 |
| Pool C — cập nhật trạng thái đơn | 35 | 32 | 3 | 0 | 5 |

Nhãn `INCOMPLETE` chủ yếu phản ánh tiêu chí chưa được đặc tả như schema phản hồi chính xác, xử lý giá trị biên, hoặc ngữ nghĩa chuyển trạng thái còn mơ hồ. Tôi ghi lý do ở từng case trong các tài liệu liên kết dưới đây.

- [Pool A — Tìm kiếm sản phẩm](API-A-products-search.md)
- [Pool B — Giỏ hàng](API-B-cart.md)
- [Pool C — Trạng thái đơn hàng](API-C-admin-order-status.md)

## 5. Bug và giới hạn bằng chứng

Tôi ghi nhận ba vấn đề cần báo cáo/xác minh:

1. **Pool A — SQL injection:** payload `' OR 1=1 --` trả `200 OK` và cả năm sản phẩm seed. Tôi đã lưu ảnh tái hiện tại `evidence/Pool-A-SQL-Injection.jpg` và tạo [Issue #2](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/issues/2).
2. **Pool B — lộ mật khẩu trong endpoint hỗ trợ:** khi lấy token cho `GET /api/cart`, response của `POST /api/login` trả trường `user.password`. Phát hiện này thuộc endpoint đăng nhập, không phải lỗi đã xác nhận của cart. Tôi đã lưu ảnh với token và mật khẩu được che tại `evidence/Pool-B-Login-Password-Redacted.png` và tạo [Issue #3](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/issues/3).
3. **Pool C — thiếu kiểm tra vai trò:** request dùng `{{userToken}}` tới endpoint admin nhận `200 OK`. Hai ảnh đã lưu cùng chứng minh cấu hình token và kết quả request; JWT không bị lộ. Tôi đã tạo GitHub Issue trong [repo bài tập](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/issues).

Tôi đã tạo Issue #2 cho Pool A, Issue #3 cho phát hiện hỗ trợ Pool B, và Issue cho Pool C. Nháp và nội dung đã đăng được lưu ở `ci/Draft-Bug-Issues-A-B.md` để đối chiếu.

## 6. Phần đã có và phần tôi còn phải hoàn thiện

Tôi đã có: ba tài liệu test case Markdown, workbook Excel gồm 120 ca, Postman collection cho 8 ca đại diện, Newman HTML report, ảnh header MSSV, bằng chứng Pool A/B/C và hai ảnh CI/CD. Tôi đã tạo GitHub Issues #1–#3 cho các phát hiện đã ghi trong báo cáo.

Sơ đồ AI Test Generator do tôi tự vẽ đã được lưu ở `task1/AI-Test-Generator-Design.png`; pseudocode đã được đồng bộ với nhánh header parameter và cách xử lý ca trùng. Tôi đã đóng gói quy trình thành project-level [Agent Skill](../.agents/skills/api-test-generator/SKILL.md); chưa tạo video demo. Tôi còn cần tự rà soát pseudocode, cập nhật điểm tự đánh giá trong README, rồi tập hợp main report, AI Audit Report, AI Critique và artifact bắt buộc vào ZIP đúng tên. Tôi đã xuất ba tài liệu sang PDF theo tiến độ đã báo; cần đưa các bản PDF vào gói nộp cùng bản Markdown tương ứng. Tôi không chạy toàn bộ 120 ca theo phạm vi đã thống nhất; README ghi rõ 8 ca chạy mẫu và 112 ca chưa chạy.

## 7. Tệp và bằng chứng

- [Workbook Excel — test cases và test summary](../outputs/HW06_23120037/HW06-API-Test-Cases-23120037.xlsx)
- [Postman collection](../postman/HW06-EShop-Sample.postman_collection.json)
- [Newman HTML report](../reports/newman-sample.html)
- [GitHub Issues](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/issues)
- [Thư mục evidence](../evidence/)
- [AI Audit Report](AI-Audit-Report.md)
- [AI Critique](AI-Critique.md)
- [AI Test Generator design/pseudocode](AI-Test-Generator-Design.md)
- [AI Test Generator diagram (self-drawn)](AI-Test-Generator-Design.png)


## Tính năng Postman/Newman tôi đã sử dụng

Trong phần chạy mẫu, tôi dùng workspace và collection để lưu request, environment/collection variables cho base URL, MSSV và token, pre-request script để gắn `X-Student-Id`, post-response scripts để kiểm tra status/body và chuyền token/order ID giữa các request, cùng raw JSON và Bearer token. Tôi chạy collection bằng Newman và xuất HTML report. Tôi chưa dùng data-driven Collection Runner, monitor hoặc mock server; các ca được thiết kế còn lại được giữ trong workbook, không tuyên bố đã chạy.

## CI/CD

Workflow tại `.github/workflows/newman.yml` có một lần xanh 8/8 trên nhánh demo và một lần đỏ 7/8 trên `main` do C-22. Chi tiết, liên kết và ảnh thật nằm trong [CI/CD report](../ci/CI-CD-Report.md).
