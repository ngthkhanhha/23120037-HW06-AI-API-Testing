# Nhiệm vụ 1 — Nhóm A: Tìm kiếm sản phẩm

> **Ghi nhận rà soát:** Tôi đã tự xem lại 35 ca và xác nhận các kết luận audit phù hợp với đánh giá của mình. AI được dùng để hỗ trợ phân tích, đề xuất chỉnh sửa và diễn đạt lại các ca. Tôi chịu trách nhiệm với kết quả cuối cùng và cần rà lại lần cuối trước khi nộp.

## Phạm vi và nguồn

- API: `GET http://localhost:3000/api/products?search={keyword}`
- Nhóm chức năng: Nhóm A, FR-05 — xem danh sách và tìm kiếm sản phẩm.
- Đặc tả API: `api_specification.md`, mục 3.1. Tham số truy vấn `search` là tùy chọn và dùng để tìm theo tên sản phẩm.
- Yêu cầu SUT: `README.md` mô tả hành vi mong muốn của ứng dụng; đặc tả API không quy định mã trạng thái, JSON lược đồ chính xác, phân biệt hoa/thường, xử lý khoảng trắng, hoặc hành vi với tham số truy vấn sai/lặp lại.
- Mã nguồn đã xem: tuyến xử lý `/api/products` trong `backend/server.js`.
- Kết quả nền quan sát được sau khi mẫu: không có tham số và `search=` đều trả HTTP 200 cùng năm sản phẩm. Từ khóa không khớp thông thường (`keyboard`) trả HTTP 200 và `[]`.
- Mọi yêu cầu API Postman sau này phải có `X-Student-Id: {{studentId}}`; thay biến bằng Mã sinh viên thật trước khi chạy và chụp bằng chứng.

## Quy trình tạo ca kiểm thử có AI hỗ trợ

Đây là quy trình tạo theo từng bước, không phải một yêu cầu chung kiểu “tạo tất cả test”. Lưu tài liệu cùng bài nộp để giữ lại câu lệnh và quá trình rà soát.

### Câu lệnh 1 — Trích xuất hợp đồng API

> Từ đặc tả API EShop được cung cấp, chỉ trích xuất hợp đồng của `GET /api/products`. Liệt kê phương thức, đường dẫn, tham số truy vấn, yêu cầu xác thực, hành vi được nêu và chi tiết phản hồi. Phân biệt điều đặc tả có nói với điều chưa quy định. Không tự thêm quy tắc kiểm tra dữ liệu hay trường phản hồi.

**Đầu ra AI / nội dung trích xuất:** Phương thức `GET`; đường dẫn `/api/products`; tham số `search` tùy chọn; tìm theo tên sản phẩm; đặc tả không nêu yêu cầu `Authorization`, không đưa lược đồ phản hồi hoặc mã trạng thái. FR-05 còn yêu cầu hiển thị an toàn từ khóa trên giao diện, nhưng đó không phải quy tắc trực tiếp cho phản hồi API.

**Rà soát của tôi, có AI hỗ trợ:** Tôi đã đối chiếu và đồng ý với phần trích xuất này. Yêu cầu hiển thị an toàn áp dụng cho giao diện, không nên ghi thành bảo đảm riêng của backend.

### Câu lệnh 2 — Lập phân vùng dữ liệu

> Chỉ dựa trên hợp đồng vừa trích xuất, phân vùng đầu vào `search` tùy chọn thành: không truyền, rỗng, khớp thông thường, không khớp thông thường, và dữ liệu đặc biệt/không tin cậy. Chỉ nêu tiêu chí đối chiếu khi đặc tả hỗ trợ. Với ngữ nghĩa chưa rõ, hãy ghi là câu hỏi hoặc ca khảo sát, không tự giả định quy tắc.

**Đầu ra AI / tóm tắt phân vùng:** Bỏ tham số và giá trị rỗng; từ khóa khớp/không khớp; tên đầy đủ và một phần; khoảng trắng; hoa/thường; Unicode/dấu; dấu câu và ký tự đại diện; chuỗi giống HTML/script; ký tự SQL và chuỗi chèn mã SQL; tham số lặp; giá trị rất dài; mã hóa lỗi và dạng tham số khác thường.

**Rà soát của tôi, có AI hỗ trợ:** Tôi đã xem các phân vùng và đồng ý giữ những ngữ nghĩa chưa được đặc tả ở trạng thái khảo sát/chưa đầy đủ. Đặc tả không quy định việc cắt khoảng trắng, phân biệt hoa thường, ký tự wildcard SQL, độ dài tối đa, tham số lặp hay mã lỗi. Không dùng chuỗi SQL phá hoại.

### Câu lệnh 3 — Sinh và rà soát các ca ứng viên

> Tạo 35 ca kiểm thử khác nhau cho API. Mỗi ca gồm ID, phân vùng, đầu vào, bước thực hiện, kết quả mong đợi và nhãn rà soát VALID/INVALID/INCOMPLETE kèm lý do ngắn. Dùng tên sản phẩm mẫu trong đặc tả khi cần kết quả khớp xác định. Không khẳng định lược đồ chưa được đặc tả. Không lấy hành vi mã nguồn làm tiêu chí đối chiếu yêu cầu. Nêu rủi ro bảo mật và đánh dấu khi cần người rà soát làm rõ kỳ vọng.

**Quy ước rà soát do AI đề xuất:** `VALID` nghĩa là kỳ vọng theo yêu cầu đã công bố; `INCOMPLETE` nghĩa là ca thăm dò có ích nhưng đặc tả chưa nêu kỳ vọng chính xác; `INVALID` nghĩa là kỳ vọng mâu thuẫn yêu cầu hoặc nhầm quy tắc giao diện với API. Với ca chưa đầy đủ, đề xuất giữ lại như ca khảo sát/bảo mật có ghi nhãn và thu thập hành vi thực tế, không tự bịa hợp đồng.

## Các ca và kết quả audit của tôi

Tôi đã tự rà soát từng ca dưới đây và xác nhận các kết luận audit. AI hỗ trợ đề xuất cách diễn đạt và chỉnh kỳ vọng cho nhất quán với đặc tả. Tất cả ca dùng `GET /api/products`; thêm `X-Student-Id` trong Postman. Kết quả “200 + mảng JSON” là quan sát ban đầu, chưa phải hợp đồng đầy đủ vì đặc tả API không nêu mã trạng thái/lược đồ.

**Tổng hợp audit:** 10 ca `VALID`, 25 ca `INCOMPLETE`, 0 ca `INVALID`. Các ca `INCOMPLETE` vẫn hữu ích để khảo sát, nhưng không được chấm pass/fail theo một kỳ vọng chưa có trong đặc tả.

| ID | Phân vùng / đầu vào | Kết quả mong đợi / tiêu chí đối chiếu | Kết luận audit của tôi |
|---|---|---|---|
| A-01 | Bỏ `search` | Trả danh sách sản phẩm; đã quan sát 200 cùng mảng | VALID theo ý định lấy danh sách; mã trạng thái/lược đồ chính xác chỉ là hành vi khảo sát. |
| A-02 | `search=` rỗng | Hành vi danh sách; dữ liệu mẫu hiện trả cả năm sản phẩm | INCOMPLETE: đặc tả chưa nói ngữ nghĩa giá trị rỗng. Ghi nhận quan sát; hỏi giảng viên trước khi coi đây là hợp đồng. |
| A-03 | Tên mẫu chính xác `iPhone 15 Pro Max` | Có sản phẩm khớp trong kết quả | VALID: tìm theo tên phải tìm được sản phẩm; mã trạng thái/schema vẫn chưa được đặc tả. |
| A-04 | Tên mẫu chính xác `Samsung Galaxy S24 Ultra` | Có sản phẩm khớp | VALID. |
| A-05 | Tên mẫu chính xác `MacBook Pro M3` | Có sản phẩm khớp | VALID. |
| A-06 | Tên mẫu chính xác `Tai nghe AirPods Pro 2` | Có sản phẩm khớp | VALID. |
| A-07 | Tên mẫu chính xác `Bàn phím cơ Keychron Q1` | Có sản phẩm khớp | VALID. |
| A-08 | Từ khóa một phần `iPhone` | Ghi nhận sản phẩm khớp; mong đợi khớp một phần cần xác nhận | INCOMPLETE: đặc tả nói tìm theo tên nhưng không định nghĩa khớp một phần; mã nguồn không thay thế oracle. |
| A-09 | Từ khóa một phần `Pro` | Ghi nhận tập sản phẩm có `Pro` trong tên | INCOMPLETE: chưa quy định khớp một phần hay chính xác. |
| A-10 | Từ khóa một phần `Galaxy` | Ghi nhận kết quả tìm kiếm | INCOMPLETE: đặc tả không nêu cách so khớp từ khóa một phần. |
| A-11 | Từ khóa một phần `Keychron` | Ghi nhận kết quả tìm kiếm | INCOMPLETE: đặc tả không nêu cách so khớp từ khóa một phần. |
| A-12 | Từ khóa thường không khớp `keyboard` | Danh sách rỗng; đã quan sát `[]` | VALID vì không có tên khớp; lược đồ/mã trạng thái của phản hồi rỗng vẫn là khảo sát. |
| A-13 | Từ khóa khác không khớp `xyz-no-product` | Không trả nhầm sản phẩm | VALID theo ngữ nghĩa tìm kiếm; lược đồ danh sách rỗng chưa đặc tả. |
| A-14 | Tìm chuỗi số `15` | Ghi nhận kết quả tìm theo chuỗi số | INCOMPLETE: đặc tả không nói tìm chuỗi con hay cách so khớp. |
| A-15 | Tìm chuỗi có khoảng trắng `Galaxy S24` | Ghi nhận kết quả tìm | INCOMPLETE: đặc tả không quy định khớp cụm từ một phần. |
| A-16 | Khoảng trắng đầu `  iPhone` | So sánh với truy vấn `iPhone`; ghi nhận kết quả, không đặt pass/fail về trim | INCOMPLETE: đặc tả chưa nói cách bỏ khoảng trắng; chỉ khảo sát. |
| A-17 | Khoảng trắng cuối `iPhone  ` | So sánh với truy vấn `iPhone`; ghi nhận kết quả, không đặt pass/fail về trim | INCOMPLETE: đặc tả chưa nói cách bỏ khoảng trắng; chỉ khảo sát. |
| A-18 | Chỉ có dấu cách | Ghi mã trạng thái/nội dung; không giả định rỗng hay không hợp lệ | INCOMPLETE: ngữ nghĩa chỉ có dấu cách chưa quy định. |
| A-19 | Chữ thường `iphone` | Ghi nhận phân biệt hoa/thường | INCOMPLETE: đặc tả chưa quy định. |
| A-20 | Chữ hoa `IPHONE` | Ghi nhận phân biệt hoa/thường | INCOMPLETE: đặc tả chưa quy định. |
| A-21 | Unicode có dấu `Bàn phím` | Có sản phẩm khớp nếu tìm Unicode theo tên được hỗ trợ | INCOMPLETE: HTTP hỗ trợ encoding nhưng chuẩn hóa/dò dấu chưa quy định. Dùng chuỗi con có dấu chính xác và ghi kết quả. |
| A-22 | Không dấu `Ban phim` | Ghi nhận; không giả định hệ thống chuyển tự | INCOMPLETE: tìm không phân biệt dấu chưa quy định. |
| A-23 | Chỉ dấu câu `!!!` | Server không bị dừng; ghi nhận phản hồi | INCOMPLETE: không có quy tắc kiểm tra dấu câu; đây là khảo sát độ bền. |
| A-24 | Ký tự `%` | Ghi kết quả; kiểm tra JSON hợp lệ và máy chủ còn hoạt động | INCOMPLETE: ý nghĩa wildcard của SQL LIKE chưa đặc tả; ca thăm dò bảo mật/độ bền. |
| A-25 | Ký tự `_` | Ghi kết quả; kiểm tra JSON hợp lệ | INCOMPLETE: wildcard chưa quy định. |
| A-26 | Chuỗi giống HTML `<b>iPhone</b>` | Ghi nhận phản hồi API; kiểm tra riêng rằng giao diện hiển thị chuỗi đã escape | INCOMPLETE: FR-05/SEC-04 áp dụng khi hiển thị trên UI; API spec không nêu cách phản chiếu chuỗi. |
| A-27 | Chuỗi giống script `<script>alert(1)</script>` | Script không được thực thi khi kết quả/từ khóa được hiển thị trên giao diện | INCOMPLETE cho API đơn lẻ; đây là yêu cầu kiểm thử UI theo FR-05/SEC-04. Giữ kiểm tra API như bước setup, xác nhận render ở trình duyệt. |
| A-28 | Dấu nháy đơn `'` | Không lộ chi tiết lỗi DB/stack trace HTML; phản hồi được kiểm soát | INCOMPLETE: trạng thái lỗi chưa quy định. Ghi an toàn mã trạng thái/nội dung. |
| A-29 | Chuỗi chèn mã SQL `' OR 1=1 --` | Không được thực thi điều kiện SQL do người dùng chèn; chỉ trả kết quả phù hợp với từ khóa theo hợp đồng | VALID về yêu cầu SEC-05 dùng truy vấn tham số hóa; kết quả rỗng là kỳ vọng hợp lý với seed hiện tại. |
| A-30 | Chuỗi chèn mã SQL `%' OR '1'='1` | Không được thực thi cú pháp SQL do người dùng chèn; không khẳng định số kết quả nếu chưa rõ wildcard `%` | INCOMPLETE: SEC-05 cấm nối SQL, nhưng đặc tả chưa nói wildcard trong tìm kiếm; mã hóa URL và kiểm tra không có thực thi SQL/leak. |
| A-31 | Thử comment/union `%' UNION SELECT 1 --` | Không được thực thi UNION hoặc làm lộ dữ liệu ngoài danh sách sản phẩm | VALID về mục tiêu SEC-05; mã trạng thái/nội dung chính xác chưa quy định. Chỉ dùng chuỗi kiểm thử chỉ đọc. |
| A-32 | Từ khóa rất dài (ví dụ 10.000 ký tự `a`) | Server còn phản hồi và trả JSON/lỗi được kiểm soát | INCOMPLETE: giới hạn độ dài/status chưa quy định; khảo sát độ bền. |
| A-33 | Tham số lặp `?search=iPhone&search=Galaxy` | Ghi cách chọn giá trị; máy chủ không bị crash | INCOMPLETE: ưu tiên tham số lặp chưa quy định. |
| A-34 | Dạng mảng `?search[]=iPhone` | Phản hồi được kiểm soát; không crash/lộ lỗi HTML hoặc DB | INCOMPLETE: xử lý dạng tham số chưa quy định. |
| A-35 | Encoding phần trăm sai trong query thô | HTTP phản hồi được kiểm soát; máy chủ còn hoạt động | INCOMPLETE: xử lý URL sai chưa quy định; máy khách/máy chủ có thể từ chối trước tuyến xử lý. Chỉ chạy nếu công cụ gửi URL thô an toàn. |

## Bằng chứng chạy ban đầu (khảo sát)

Đã gửi tới SUT cục bộ có dữ liệu mẫu tại `http://localhost:3000` ngày 2026-12-02. Đây là quan sát khảo sát, không phải báo cáo Newman giả lập:

| Probe | Kết quả quan sát |
|---|---|
| `GET /api/products` | 200; mảng gồm năm sản phẩm mẫu |
| `GET /api/products?search=` | 200; cùng năm sản phẩm |
| `GET /api/products?search=keyboard` | 200; mảng rỗng |
| `GET /api/products?search=%27%20OR%201%3D1%20--` | 200; trả cả năm sản phẩm, kể cả sản phẩm không liên quan từ khóa |

Kết quả cuối phù hợp với dấu hiệu chèn mã SQL: mã trong `backend/server.js` ghép trực tiếp `search` vào SQL. Ghi nhận đây là bug tiềm năng và tái hiện bằng Postman với header `X-Student-Id: 23120037` trước khi tạo issue. Không ghi là đã có GitHub issue nếu chưa tạo thật.

## Lịch sử rà soát

- 2026-12-03: Tôi xác nhận đã tự rà soát 35 ca và đồng ý với các kết luận. Sau đó, tôi yêu cầu ChatGPT hỗ trợ chỉnh sửa nội dung và đề xuất năm ca mở rộng; phần gợi ý từ AI được ghi rõ trong bảng.

## Năm ca mở rộng AI chưa nêu trong 35 ca ban đầu

Các ca dưới đây do AI đề xuất sau khi tôi yêu cầu rà soát và bổ sung. Tôi đã xem lại và đồng ý với nội dung; AI hỗ trợ chỉnh sửa cách viết. Nguồn gợi ý được ghi rõ để minh bạch trong báo cáo. Mỗi ca nêu lý do AI ban đầu có thể bỏ sót.

| ID | Ca mở rộng / bước thực hiện | Kết quả mong đợi | Vì sao AI ban đầu có thể bỏ sót | Kết luận sau khi tôi rà soát |
|---|---|---|---|---|
| A-E01 | Gửi cặp truy vấn SQL điều kiện đúng/sai đã URL-encode, ví dụ `search=%27%20OR%201%3D1%20--` và `search=%27%20AND%201%3D2%20--`; so sánh hai phản hồi với danh sách nền | Nội dung phải được xem là dữ liệu tìm kiếm, không được thực thi thành điều kiện SQL làm mở rộng/thu hẹp tùy ý kết quả | AI ban đầu có một chuỗi chèn mã đơn lẻ, chưa đề xuất cặp đối chứng giúp phát hiện việc diễn giải dữ liệu thành cú pháp SQL | VALID theo SEC-05; kiểm tra cả nội dung phản hồi lẫn trạng thái dữ liệu không đổi. |
| A-E02 | Gửi `search=%00iPhone` (NUL đã encode) và ký tự điều khiển an toàn; kiểm tra phản hồi và gọi tiếp một truy vấn hợp lệ | Máy chủ không treo/đóng; truy vấn tiếp theo vẫn hoạt động; không lộ chi tiết DB | AI ban đầu chia partition theo Unicode và độ dài nhưng bỏ sót ký tự NUL/điều khiển | INCOMPLETE: đặc tả không định nghĩa xử lý NUL; giữ là ca độ bền và ghi hành vi. |
| A-E03 | So sánh `search=Galaxy+S24` với `search=Galaxy%20S24` | Hai dạng URL-encoding phải được giải mã thành cùng giá trị truy vấn và cho kết quả tương đương | AI ban đầu xét khoảng trắng nhưng bỏ sót cách mã hóa dấu cách phổ biến trong query string | VALID về giải mã query chuẩn; xác nhận công cụ gửi đúng hai URL. |
| A-E04 | Gửi payload SQL injection đã mã hóa hai lần, ví dụ `search=%2527%2520OR%25201%253D1%2520--`, rồi so kết quả với truy vấn thông thường | Không được giải mã/diễn giải lần hai thành cú pháp SQL; API không lộ dữ liệu và vẫn xử lý được truy vấn kế tiếp | AI ban đầu có kiểm tra ký tự SQL mã hóa một lần nhưng bỏ sót khác biệt giữa proxy và ứng dụng khi giải mã nhiều lần | INCOMPLETE: đặc tả không nêu giải mã kép; ca thăm dò bảo mật, ghi lại hành vi và kiểm tra không lộ dữ liệu. |
| A-E05 | Tìm bằng chuỗi script-like, rồi mở trang kết quả trên giao diện và kiểm tra nội dung được hiển thị dưới dạng văn bản, không chạy script | Không có script thực thi; chuỗi phải được escape khi hiển thị theo FR-05/SEC-04 | AI ban đầu dừng ở API response, trong khi yêu cầu escape chỉ có thể xác nhận đầy đủ tại lớp giao diện | VALID cho yêu cầu UI FR-05/SEC-04; ca kiểm thử gồm API làm bước chuẩn bị và xác minh trên trình duyệt. |

**Nhận xét của tôi về phần AI bỏ sót:** Các ca ban đầu bao phủ giá trị truy vấn đơn lẻ nhưng chưa có cặp đối chứng chèn mã SQL, ký tự điều khiển, tương đương mã hóa, xử lý payload mã hóa hai lần và xác minh XSS tại nơi nội dung thật sự được hiển thị. Tôi đã xem xét các điểm này và chấp thuận năm ca mở rộng; AI hỗ trợ diễn đạt thành các bước kiểm thử cụ thể.

## Kết quả chạy mẫu trên Postman

Tôi đã chạy một số request đại diện trên `http://localhost:3000`, không chạy toàn bộ 40 ca của API này. Ảnh `../evidence/Postman-Student-Id.png` cho thấy request có `X-Student-Id: 23120037` và phản hồi `200 OK` cho danh sách sản phẩm.

| Ca mẫu | Kết quả quan sát |
|---|---|
| `GET /api/products` | HTTP 200; trả mảng sản phẩm mẫu. |
| `GET /api/products?search=iPhone 15 Pro Max` | HTTP 200; trả sản phẩm iPhone khớp từ khóa. |

Đây là các request chạy mẫu, không phải Newman report và không đại diện cho toàn bộ bộ test. Tôi chưa lưu ảnh kết quả riêng cho request tìm kiếm.

## Việc còn lại cho báo cáo cuối

Tôi cần bổ sung collection Postman đã export, Newman report, bảng kết quả các ca mẫu và issue có ảnh đã che thông tin nhạy cảm nếu quyết định báo bug. Các mục này chưa có trong thư mục hiện tại.



