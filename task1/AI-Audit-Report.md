# AI Audit Report — HW06 API Testing

**MSSV:** 23120037  
**Ngày làm việc được ghi nhận:** 2026-12-03 (Asia/Saigon)  
**Công cụ AI:** ChatGPT, phiên Codex  
**Công cụ kiểm thử:** Postman Desktop  
**SUT:** EShop API local

## Khai báo sử dụng AI

Tôi có sử dụng AI để hỗ trợ chọn API, phân tích đặc tả, sinh và rà soát test case, đề xuất ca mở rộng, giải thích cách thao tác Postman và chỉnh sửa tài liệu. Tôi chịu trách nhiệm xem lại kết quả và quyết định nội dung cuối cùng. Tôi không xem kết quả AI là bằng chứng thay cho việc chạy request thật.

## Nhật ký tương tác AI

Tôi ghi ngày cho các tương tác lịch sử; giờ cụ thể không được lưu lại cho từng lượt. Các prompt kỹ thuật và tóm tắt output được lưu trong ba file API. Bảng dưới đây ghi các tương tác chính và nội dung được tóm lược, không phải bản transcript nguyên văn đầy đủ.

| Ngày | Prompt / yêu cầu chính của tôi | Output AI và cách tôi sử dụng |
|---|---|---|
| 2026-12-03 | Tôi yêu cầu chọn giúp ba API dễ làm nhất, mỗi API thuộc một pool A, B, C theo đề. | AI đề xuất tìm sản phẩm, lấy giỏ hàng và cập nhật trạng thái đơn admin. Tôi chốt lựa chọn này. |
| 2026-12-03 | Với Pool A, tôi yêu cầu phân tích API tìm kiếm sản phẩm và xây bộ test theo từng bước, tối thiểu 35 ca. | AI hỗ trợ trích hợp đồng, phân vùng `search` và soạn bộ ca. Nội dung và prompt kỹ thuật được ghi trong [Pool A](API-A-products-search.md). |
| 2026-12-03 | Tôi yêu cầu rà lại 35 ca, thêm ít nhất 5 ca AI bỏ sót; sau đó yêu cầu cách ghi thể hiện tôi tự audit và nhờ AI chỉnh sửa, đồng thời bỏ phần gợi ý AI không cần thiết trong bảng. | AI chỉnh attribution, bổ sung ca mở rộng và giải thích lý do bỏ sót. Tôi xem lại và đồng ý với nội dung ghi trong Pool A. |
| 2026-12-03 | Tôi yêu cầu làm tương tự với Pool B và C, rồi tiếp tục rà nội dung theo cách attribution của Pool A. | AI tạo/biên tập bộ 35 ca và 5 ca mở rộng cho mỗi pool. Tôi xem lại và đồng ý với kết luận được lưu trong [Pool B](API-B-cart.md) và [Pool C](API-C-admin-order-status.md). |
| 2026-12-03 | Tôi hỏi cách cài đặt và dùng Postman, cấu hình biến môi trường và gắn `X-Student-Id: 23120037`. | AI hướng dẫn tạo environment, collection-level pre-request script và kiểm tra header trên Console. Tôi thực hiện trong Postman; ảnh bằng chứng nằm trong `../evidence/Postman-Student-Id.png`. |
| 2026-12-03 | Tôi gửi ảnh kết quả Postman và yêu cầu hướng dẫn tiếp tục chạy các ca đại diện ở Pool B, C. | AI hướng dẫn đăng nhập, lấy giỏ, tạo đơn, cập nhật trạng thái và thử quyền user. Tôi thực hiện các request; kết quả thật được ghi riêng trong báo cáo chính. |
| 2026-12-03 | Tôi yêu cầu hướng dẫn chi tiết và hỏi cần làm gì tiếp để hoàn thành bài; sau đó làm rõ chỉ cần chạy thử một vài ca, không cần chạy hết 120. | AI điều chỉnh phạm vi báo cáo thành chạy mẫu, nhắc không được ghi là đã chạy toàn bộ. Tôi xác nhận dừng chạy thêm. |
| 2026-12-03 | Tôi yêu cầu viết báo cáo ở ngôi thứ nhất và xuất nội dung dạng Markdown. | AI biên tập ba tài liệu API, báo cáo chính, AI Audit Report và AI Critique theo ngôi thứ nhất. |
| 2026-12-03 (giờ không được lưu) | Tôi yêu cầu hoàn thiện Agent Skill có thể tái sử dụng cho bộ sinh test API. | AI tạo project-level skill `.agents/skills/api-test-generator/SKILL.md` cùng schema tham chiếu, cập nhật liên kết README/báo cáo và ghi rõ giới hạn: skill không audit thay tôi, không tạo năm ca do tôi tự bổ sung và không chạy request mặc định. Tôi kiểm tra thủ công cấu trúc; validator chính không chạy được vì môi trường thiếu PyYAML. |

## Prompt kỹ thuật và output theo từng API

Ba tài liệu dưới đây chứa các bước prompt kỹ thuật: trích xuất hợp đồng, phân vùng dữ liệu/trạng thái, sinh 35 ca, nhãn audit, và 5 ca mở rộng. Output AI trong tài liệu được ghi thành nội dung/tóm tắt để người đọc theo dõi; tôi đã rà soát kết quả cuối.

- [Pool A — prompt, test cases và audit](API-A-products-search.md)
- [Pool B — prompt, test cases và audit](API-B-cart.md)
- [Pool C — prompt, ma trận trạng thái và audit](API-C-admin-order-status.md)

## Rà soát của tôi về giới hạn của AI

AI có thể sinh ca hợp lý nhưng vẫn bỏ sót kiểm tra kết hợp nhiều yếu tố. Trong công việc này, các ca mở rộng tập trung vào SQL injection theo cặp đối chứng và nhiều dạng encoding (Pool A), cô lập danh tính/state xen kẽ và ranh giới tin cậy của dữ liệu (Pool B), cũng như self-transition, trạng thái kết thúc và kiểm tra user token với endpoint admin (Pool C). Tôi không coi ca đề xuất là đúng chỉ vì AI sinh ra; tôi đối chiếu mỗi ca với đặc tả và đánh dấu `INCOMPLETE` khi oracle chưa rõ.

## Tính trung thực và giới hạn nhật ký

Tôi giữ riêng kết quả AI đề xuất, phần tôi audit và kết quả thực chạy. Bảng nhật ký này tóm tắt các tương tác chính; tôi lưu prompt kỹ thuật và output liên quan trong ba tài liệu API, nhưng không có bản transcript nguyên văn đầy đủ cho từng lượt. Tôi đã chạy 8 ca đại diện qua Newman (7 assertions đạt, 1 không đạt do lỗi phân quyền được báo cáo), có hai run CI/CD mẫu và đã tạo ba GitHub Issues. Tôi chưa chạy toàn bộ 120 ca.

