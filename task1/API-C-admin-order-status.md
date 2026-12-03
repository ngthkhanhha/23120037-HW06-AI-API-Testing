# Nhiệm vụ 1 — Nhóm C: Cập nhật trạng thái đơn hàng của admin

> **Ghi nhận rà soát:** Tôi đã tự xem lại 35 ca và xác nhận các kết luận audit phù hợp với đánh giá của mình. AI được dùng để hỗ trợ phân tích, đề xuất chỉnh sửa và diễn đạt lại các ca. Tôi chịu trách nhiệm với kết quả cuối cùng và cần rà lại lần cuối trước khi nộp.

## Trích xuất hợp đồng

- API: `PUT /api/admin/orders/:id/status`; ví dụ body: `{"status":"confirmed"}`.
- Đặc tả API quy định mọi API admin cần JWT hợp lệ và tài khoản có quyền admin.
- Trạng thái hợp lệ: `pending`, `confirmed`, `shipping`, `delivered`, `canceled`.
- Máy trạng thái FR-10: `pending → confirmed → shipping → delivered`; có thể hủy từ `pending` và `confirmed`; `delivered`/`canceled` là trạng thái kết thúc; người dùng không được tự hủy khi đơn đang `shipping`, chỉ quản trị viên được thao tác.
- Định tuyến trong `backend/server.js` chỉ kiểm tra `authenticateToken`, chưa thấy kiểm tra vai trò quản trị. Định tuyến cho phép `canceled → delivered`, trái với yêu cầu trạng thái kết thúc. Đây là lỗi tiềm năng cần tái hiện bằng Postman trước khi kết luận.
- Mọi yêu cầu API trong bộ sưu tập cần có `X-Student-Id: {{studentId}}`.

## Quy trình câu lệnh AI theo bước và rà soát

### Câu lệnh 1 — Trích xuất hợp đồng

> Trích xuất đường dẫn, phương thức, tham số đường dẫn/nội dung, yêu cầu xác thực/phân quyền, thông tin phản hồi và quy tắc chuyển trạng thái của `PUT /api/admin/orders/:id/status` từ đặc tả API và FR-10. Phân biệt điều được nêu rõ với chi tiết còn thiếu.

**Đầu ra AI:** ID đơn hàng nằm trên đường dẫn; nội dung yêu cầu API có `status`; cần token và vai trò quản trị; có năm giá trị trạng thái; chuyển hợp lệ gồm pending sang confirmed/canceled, confirmed sang shipping/canceled, shipping sang delivered; delivered/canceled là trạng thái kết thúc. Đặc tả không nêu lược đồ phản hồi hay mã trạng thái chính xác.

**Đề xuất rà soát của AI:** Chấp nhận. Đặc tả chưa quy định định dạng ID, mã lỗi cho trạng thái lạ, phản hồi khi thiếu trường hay nội dung thành công chính xác. **Tôi cần:** đối chiếu với tài liệu API.

### Câu lệnh 2 — Lập ma trận chuyển trạng thái và phân vùng bảo mật

> Lập ma trận đầy đủ 5×5 trạng thái nguồn/đích từ FR-10. Thêm phân vùng quyền (thiếu, sai, người dùng, quản trị viên), ID (có, không tồn tại, sai định dạng) và trường trạng thái trong nội dung yêu cầu API. Không lấy nhánh trong mã nguồn làm tiêu chí đối chiếu yêu cầu.

**Đầu ra AI:** Các chuyển hợp lệ là pending→confirmed/canceled, confirmed→shipping/canceled, shipping→delivered. Các chuyển khác đều không hợp lệ, bao gồm mọi chuyển ra khỏi delivered/canceled. Quản trị viên phải được phân quyền. Kiểm tra từng vai trò và dạng yêu cầu API sai.

**Đề xuất rà soát của AI:** Ma trận theo FR-10. User không được hủy từ shipping; vì điểm cuối API này là API admin nên token user vẫn phải bị từ chối theo FR-12. **Tôi cần:** xem lại điểm chưa rõ giữa sơ đồ và phần mô tả về shipping→canceled.

### Câu lệnh 3 — Sinh 35 ca ứng viên

> Tạo 35 ca khác nhau gồm ma trận chuyển trạng thái, kiểm tra xác thực/vai trò, phân vùng đường dẫn/nội dung yêu cầu API, lược đồ và ca thăm dò bảo mật an toàn. Mỗi ca ghi bước chuẩn bị/status nguồn, yêu cầu API, kết quả mong đợi và nhãn VALID/INVALID/INCOMPLETE kèm lý do. Tránh thay đổi dữ liệu dùng chung; nêu cách tạo đơn hàng riêng. Không bịa trạng thái/lược đồ chưa có trong đặc tả.

**Quy ước rà soát AI đề xuất:** `VALID` được yêu cầu trực tiếp; `INCOMPLETE` là ca thăm dò có ích nhưng thiếu tiêu chí đối chiếu; `INVALID` là kỳ vọng sai hoặc không được hỗ trợ. Cần tạo đơn hàng riêng ở từng trạng thái nguồn và đặt lại/tạo mới giữa các ca chuyển trạng thái.

## Ma trận chuyển trạng thái (tiêu chí đối chiếu yêu cầu)

| Trạng thái hiện tại \ Trạng thái yêu cầu | pending | confirmed | shipping | delivered | canceled |
|---|---:|---:|---:|---:|---:|
| pending | Từ chối | Cho phép | Từ chối | Từ chối | Cho phép |
| confirmed | Từ chối | Từ chối | Cho phép | Từ chối | Cho phép |
| shipping | Từ chối | Từ chối | Từ chối | Cho phép | Từ chối với user; admin hủy còn mơ hồ trong FR-10 |
| delivered | Từ chối | Từ chối | Từ chối | Từ chối | Từ chối |
| canceled | Từ chối | Từ chối | Từ chối | Từ chối | Từ chối |

> Sơ đồ FR-10 cho thấy người dùng/quản trị viên hủy từ pending và confirmed; phần văn bản nói người dùng không được tự hủy khi shipping và chỉ quản trị viên được thao tác. Sơ đồ không thể hiện cạnh quản trị viên hủy shipping. Vì vậy shipping→canceled ở điểm cuối API quản trị được đánh dấu `INCOMPLETE` cho đến khi giảng viên làm rõ; không tự giả định là hợp lệ.

## Các ca và kết quả audit của tôi

Tôi đã tự rà soát từng ca dưới đây và xác nhận các kết luận audit. AI hỗ trợ đề xuất cách diễn đạt và chỉnh kỳ vọng cho nhất quán với đặc tả.

| ID | Bước chuẩn bị/yêu cầu API | Kết quả mong đợi | Kết luận audit của tôi |
|---|---|---|---|
| C-01 | Token admin; đơn pending → `confirmed` | Thành công; trạng thái lưu thành `confirmed` | VALID. |
| C-02 | Token admin; đơn pending → `canceled` | Thành công; trạng thái lưu thành `canceled` | VALID. |
| C-03 | Token admin; đơn confirmed → `shipping` | Thành công; trạng thái lưu thành `shipping` | VALID. |
| C-04 | Token admin; đơn confirmed → `canceled` | Thành công; trạng thái lưu thành `canceled` | VALID. |
| C-05 | Token admin; đơn shipping → `delivered` | Thành công; trạng thái lưu thành `delivered` | VALID. |
| C-06 | Token admin; đơn pending → `shipping` | Từ chối; vẫn pending | VALID. |
| C-07 | Token admin; đơn pending → `delivered` | Từ chối; vẫn pending | VALID. |
| C-08 | Token admin; đơn confirmed → `pending` | Từ chối; vẫn confirmed | VALID. |
| C-09 | Token admin; đơn confirmed → `delivered` | Từ chối; vẫn confirmed | VALID. |
| C-10 | Token admin; đơn shipping → `confirmed` | Từ chối; vẫn shipping | VALID. |
| C-11 | Token admin; đơn delivered → `pending` | Từ chối; trạng thái kết thúc không đổi | VALID. |
| C-12 | Token admin; đơn delivered → `confirmed` | Từ chối; trạng thái kết thúc không đổi | VALID. |
| C-13 | Token admin; đơn delivered → `shipping` | Từ chối; trạng thái kết thúc không đổi | VALID. |
| C-14 | Token admin; đơn delivered → `canceled` | Từ chối; trạng thái kết thúc không đổi | VALID. |
| C-15 | Token admin; đơn canceled → `pending` | Từ chối; trạng thái kết thúc không đổi | VALID. |
| C-16 | Token admin; đơn canceled → `confirmed` | Từ chối; trạng thái kết thúc không đổi | VALID. |
| C-17 | Token admin; đơn canceled → `shipping` | Từ chối; trạng thái kết thúc không đổi | VALID. |
| C-18 | Token admin; đơn canceled → `delivered` | Từ chối; trạng thái kết thúc không đổi | VALID; mã nguồn có vẻ vi phạm, bug tiềm năng. |
| C-19 | Token quản trị; đơn pending → `pending` | Từ chối như thao tác không đổi/chuyển sai hoặc theo quy tắc đã duyệt | INCOMPLETE: tự chuyển trạng thái chưa nêu; khảo sát và hỏi tiêu chí đối chiếu. |
| C-20 | Không có Authorization, đơn tồn tại | Từ chối chưa xác thực; trạng thái không đổi | VALID. |
| C-21 | JWT sai định dạng | Từ chối; trạng thái không đổi | VALID. |
| C-22 | JWT người dùng thường hợp lệ | Từ chối thao tác quản trị; trạng thái không đổi | VALID theo FR-12. |
| C-23 | JWT quản trị hợp lệ | Chỉ cho phép chuyển hợp lệ | VALID. |
| C-24 | JWT quản trị hết hạn | Từ chối; trạng thái không đổi | VALID. |
| C-25 | Sửa claim vai trò của JWT thành `admin` nhưng giữ chữ ký cũ | Từ chối token đã bị sửa | VALID cho kiểm tra toàn vẹn chữ ký; ca này không tự chứng minh kiểm tra phân quyền theo vai trò, vì vậy vẫn cần C-22. |
| C-26 | Đơn tồn tại, thiếu trường `status` | Từ chối kiểm tra dữ liệu; trạng thái không đổi | INCOMPLETE: kỳ vọng kiểm tra hợp lý nhưng mã trạng thái/nội dung cụ thể chưa nêu. |
| C-27 | `status: null` | Từ chối trạng thái sai; không đổi | VALID vì chỉ có năm giá trị cho phép; phản hồi cụ thể chưa nêu. |
| C-28 | `status: ""` | Từ chối trạng thái sai | VALID. |
| C-29 | `status: "Delivered"` | Từ chối; enum dùng chữ thường | VALID. |
| C-30 | `status: "shipped"` | Từ chối giá trị không hỗ trợ | VALID. |
| C-31 | `status: 1` | Từ chối sai kiểu JSON | VALID. |
| C-32 | `status: ["confirmed"]` | Từ chối sai kiểu JSON | VALID. |
| C-33 | `status: {"value":"confirmed"}` | Từ chối sai kiểu JSON | VALID. |
| C-34 | ID đơn không tồn tại | Trả lỗi không tìm thấy/được kiểm soát; không đổi đơn khác | VALID về không tìm thấy; mã trạng thái/nội dung phản hồi cụ thể chưa nêu. |
| C-35 | ID sai (`abc`, số âm, thập phân, chuỗi SQL đã mã hóa), token quản trị | Từ chối có kiểm soát; không sửa đơn/lộ dữ liệu | INCOMPLETE về mã lỗi kiểm tra chính xác; ca thăm dò bảo mật. Dùng đầu vào không phá hoại và kiểm tra dữ liệu không đổi. |

## Năm ca mở rộng ngoài 35 ca ban đầu

Các ca này ban đầu do AI đề xuất sau khi rà lại bộ 35 ca. Tôi đã xem lại và đồng ý với nội dung; AI hỗ trợ chỉnh sửa cách viết. Nguồn gợi ý được giữ rõ để khai báo trung thực trong báo cáo.

| ID | Ca mở rộng / bước thực hiện | Kết quả mong đợi | Nhận xét của tôi về điểm AI ban đầu bỏ sót | Kết luận sau khi tôi rà soát |
|---|---|---|---|---|
| C-E01 | Đơn `confirmed` yêu cầu chuyển lại thành `confirmed` | Từ chối hoặc theo quy tắc thao tác không đổi được giảng viên xác nhận; trạng thái không đổi | Bộ ban đầu bỏ sót self-transition ở trạng thái trung gian | INCOMPLETE: FR-10 không nói rõ self-transition; ghi nhận và xin tiêu chí đối chiếu. |
| C-E02 | Đơn `shipping` yêu cầu quay về `pending` | Từ chối; trạng thái vẫn `shipping` | Bộ ban đầu kiểm tra một số chuyển lùi nhưng chưa phủ hết cạnh của ma trận 5×5 | VALID: FR-10 không cho phép cạnh chuyển lùi này. |
| C-E03 | Chạy hai biến thể trên đơn `shipping`: yêu cầu `shipping` lại và yêu cầu `canceled` bằng token admin | Ghi riêng kết quả của hai chuyển; không đổi thành trạng thái ngoài ma trận | AI ban đầu nêu sự mơ hồ nhưng chưa chuyển thành hai request kiểm chứng riêng, đồng thời bỏ sót self-transition | INCOMPLETE: sơ đồ và văn bản FR-10 chưa thống nhất rõ quyền admin hủy ở shipping; self-transition cũng chưa quy định. |
| C-E04 | Dùng hai đơn riêng: thử `delivered → delivered` và `canceled → canceled` | Trạng thái kết thúc không được chuyển sang trạng thái khác; ghi riêng kết quả self-transition vì đặc tả chưa nói rõ no-op | AI ban đầu chỉ kiểm tra các chuyển ra khỏi trạng thái kết thúc, không kiểm tra yêu cầu ghi lại chính trạng thái hiện tại | INCOMPLETE: tính kết thúc đã nêu nhưng self-transition chưa được định nghĩa tường minh. |
| C-E05 | Với đơn pending, gửi `status` chứa chuỗi SQL như `confirmed'; UPDATE orders SET status='delivered' --`; sau đó đọc lại trạng thái đơn này và một đơn khác | Từ chối giá trị ngoài enum; không thực thi SQL, không đổi đơn hiện tại hoặc đơn khác | Bộ ban đầu thử chuỗi SQL trên ID path nhưng chưa thử trong trường body `status` | VALID theo SEC-05 và danh sách enum; chỉ chạy trên dữ liệu thử, xác nhận không có thay đổi trái phép. |

**Tổng hợp audit của tôi:** 32 ca `VALID`, 3 ca `INCOMPLETE`, 0 ca `INVALID` trong 35 ca ban đầu. Các ca `INCOMPLETE` liên quan đến tự chuyển trạng thái, trường bắt buộc chưa được nêu tường minh và chi tiết xác thực ID. Các cạnh chuyển trạng thái còn thiếu đã được thêm vào phần mở rộng.

## Lịch sử rà soát

- 2026-12-03: Tôi xác nhận đã tự rà soát 35 ca và đồng ý với kết luận. Sau đó, tôi yêu cầu ChatGPT hỗ trợ chỉnh sửa nội dung và đề xuất năm ca mở rộng; tôi đã xem lại và chấp thuận các ca này.

## Kết quả chạy mẫu trên Postman

Ngày 2026-12-03, collection chạy trên `http://localhost:3000`; các request có header `X-Student-Id: 23120037`.

| Bước | Kết quả quan sát |
|---|---|
| `POST /api/checkout` tạo đơn thử | HTTP 200; phản hồi có `orderId: 1`. |
| Admin cập nhật `pending → confirmed` | HTTP 200; phản hồi `Order status updated`. |
| Admin cập nhật `confirmed → shipping` | HTTP 200; phản hồi `Order status updated`. |
| Admin cập nhật `shipping → delivered` | HTTP 200; phản hồi `Order status updated`. |
| Thử user thường cập nhật đơn #2 từ `pending → confirmed` qua `PUT /api/admin/orders/2/status` | HTTP 200; phản hồi `Order status updated`. Hai ảnh `../evidence/C-User-Updates-Order.png` và `../evidence/C-User-Updates-Order-Authorization.png` lần lượt cho thấy kết quả request và Authorization Bearer Token `{{userToken}}`. Kết quả xác nhận khả năng phân quyền thiếu ở endpoint quản trị. |

Đơn số 1 đã chạy hết luồng hợp lệ và hiện ở trạng thái kết thúc `delivered`. Đây là một số ca chạy mẫu, không phải thực thi toàn bộ 35 ca và 5 ca mở rộng; tôi chưa chạy Newman.

Lần chạy trên đơn #1 xác nhận `delivered → canceled` bị từ chối với HTTP 400 và lỗi `Invalid state transition from delivered to canceled`. Trên đơn #2, thao tác `pending → confirmed` bằng token user trả HTTP 200; đây là lỗi phân quyền cần được ghi nhận và báo cáo theo quy trình môn học. Đơn #2 hiện có trạng thái `confirmed`.





