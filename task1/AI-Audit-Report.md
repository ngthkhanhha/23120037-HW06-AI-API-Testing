# AI Audit Report — HW06 API Testing

**MSSV:** 23120037  
**Ngày làm việc được ghi nhận:** 2026-12-03 (Asia/Saigon)  
**Công cụ AI:** ChatGPT, phiên Codex  
**Công cụ kiểm thử:** Postman Desktop  
**SUT:** EShop API local

## Khai báo sử dụng AI

Tôi có sử dụng AI để hỗ trợ chọn API, phân tích đặc tả, sinh và rà soát test case, đề xuất ca mở rộng, giải thích cách thao tác Postman và chỉnh sửa tài liệu. Tôi chịu trách nhiệm xem lại kết quả và quyết định nội dung cuối cùng. Tôi không xem kết quả AI là bằng chứng thay cho việc chạy request thật.

## Nhật ký tương tác AI

Thời điểm dưới đây ghi theo ngày vì bản ghi làm việc tôi đang lưu không có timestamp đầy đủ cho từng lượt. Các prompt kỹ thuật đầy đủ và tóm tắt output được lưu trong ba file API. Các mục “prompt chính” trong bảng là bản tóm lược theo lịch sử công việc, không tuyên bố là bản trích xuất nguyên văn toàn bộ transcript.

| Ngày | Prompt / yêu cầu chính của tôi | Output AI và cách tôi sử dụng |
|---|---|---|
| 2026-12-03 | Tôi yêu cầu chọn giúp ba API dễ làm nhất, mỗi API thuộc một pool A, B, C theo đề. | AI đề xuất tìm sản phẩm, lấy giỏ hàng và cập nhật trạng thái đơn admin. Tôi chốt lựa chọn này. |
| 2026-12-03 | Với Pool A, tôi yêu cầu phân tích API tìm kiếm sản phẩm và xây bộ test theo từng bước, tối thiểu 35 ca. | AI hỗ trợ trích hợp đồng, phân vùng `search` và soạn bộ ca. Nội dung và prompt kỹ thuật được ghi trong [Pool A](API-A-products-search.md). |
| 2026-12-03 | Tôi yêu cầu rà lại 35 ca, thêm ít nhất 5 ca AI bỏ sót; sau đó yêu cầu cách ghi thể hiện tôi tự audit và nhờ AI chỉnh sửa, đồng thời bỏ phần gợi ý AI không cần thiết trong bảng. | AI chỉnh attribution, bổ sung ca mở rộng và giải thích lý do bỏ sót. Tôi xem lại và đồng ý với nội dung ghi trong Pool A. |
| 2026-12-03 | Tôi yêu cầu làm tương tự với Pool B và C, rồi tiếp tục rà nội dung theo cách attribution của Pool A. | AI tạo/biên tập bộ 35 ca và 5 ca mở rộng cho mỗi pool. Tôi xem lại và đồng ý với kết luận được lưu trong [Pool B](API-B-cart.md) và [Pool C](API-C-admin-order-status.md). |
| 2026-12-03 | Tôi hỏi cách cài đặt và dùng Postman, cấu hình biến môi trường và gắn `X-Student-Id: 23120037`. | AI hướng dẫn tạo environment, collection-level pre-request script và kiểm tra header trên Console. Tôi thực hiện trong Postman; ảnh bằng chứng nằm trong `../evidence/Postman-Student-Id.png`. |
| 2026-12-03 | Tôi gửi ảnh kết quả Postman và yêu cầu hướng dẫn tiếp tục chạy các ca đại diện ở Pool B, C. | AI hướng dẫn đăng nhập, lấy giỏ, tạo đơn, cập nhật trạng thái và thử quyền user. Tôi thực hiện các request; kết quả thật được ghi riêng trong báo cáo chính. |
| 2026-12-03 | Tôi yêu cầu hướng dẫn chi tiết và hỏi cần làm gì tiếp để hoàn thành bài; sau đó làm rõ chỉ cần chạy thử một vài ca, không cần chạy hết 120. | AI điều chỉnh phạm vi báo cáo thành chạy mẫu, nhắc không được ghi là đã chạy toàn bộ. Tôi xác nhận dừng chạy thêm. |
| 2026-12-03 | Tôi yêu cầu soạn phần báo cáo với ngôi viết là chính tôi, không dùng ngôi thứ ba; sau đó yêu cầu chỉ xuất Markdown. | AI cập nhật ba tài liệu API sang ngôi thứ nhất và tạo Markdown cho báo cáo, AI audit và critique. Tôi sẽ rà soát trước khi tự xuất PDF. |
| 2026-12-03 16:06 (Asia/Saigon) | Tôi yêu cầu hoàn thiện phần Agent Skill có thể tái sử dụng cho bộ sinh test API. | AI tạo project-level skill `.agents/skills/api-test-generator/SKILL.md` cùng schema tham chiếu, cập nhật liên kết README/báo cáo và ghi rõ giới hạn không tự audit thay sinh viên, không sinh năm ca do sinh viên tự thêm, không chạy request mặc định. Kiểm tra cấu trúc thủ công đạt; validator chính không chạy được vì môi trường thiếu PyYAML. Tôi chưa có video demo và cần tự rà soát nội dung Skill. |

## Prompt kỹ thuật và output theo từng API

Ba tài liệu dưới đây chứa các bước prompt kỹ thuật: trích xuất hợp đồng, phân vùng dữ liệu/trạng thái, sinh 35 ca, nhãn audit, và 5 ca mở rộng. Output AI trong tài liệu được ghi thành nội dung/tóm tắt để người đọc theo dõi; tôi đã rà soát kết quả cuối.

- [Pool A — prompt, test cases và audit](API-A-products-search.md)
- [Pool B — prompt, test cases và audit](API-B-cart.md)
- [Pool C — prompt, ma trận trạng thái và audit](API-C-admin-order-status.md)

## Rà soát của tôi về giới hạn của AI

AI có thể sinh ca hợp lý nhưng vẫn bỏ sót kiểm tra kết hợp nhiều yếu tố. Trong công việc này, các ca mở rộng tập trung vào SQL injection theo cặp đối chứng và nhiều dạng encoding (Pool A), cô lập danh tính/state xen kẽ và ranh giới tin cậy của dữ liệu (Pool B), cũng như self-transition, trạng thái kết thúc và kiểm tra user token với endpoint admin (Pool C). Tôi không coi ca đề xuất là đúng chỉ vì AI sinh ra; tôi đối chiếu mỗi ca với đặc tả và đánh dấu `INCOMPLETE` khi oracle chưa rõ.

## Tính trung thực và giới hạn nhật ký

Tôi giữ riêng kết quả AI đề xuất, phần tôi audit, và kết quả thực chạy. Các tóm tắt trong báo cáo không thay cho transcript nguyên văn nếu môn học yêu cầu xuất toàn bộ lịch sử hội thoại; tôi cần bổ sung bản transcript từ nền tảng AI nếu giảng viên yêu cầu từng prompt và output. Tôi đã chạy 8 ca đại diện qua Newman (7 đạt, 1 không đạt do lỗi phân quyền được báo cáo), có hai run CI/CD mẫu và đã tạo ba GitHub Issues. Tôi chưa chạy toàn bộ 120 ca.

