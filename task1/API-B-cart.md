# Nhiệm vụ 1 — Nhóm B: Lấy giỏ hàng

> **Ghi nhận rà soát:** Tôi đã tự xem lại 35 ca và xác nhận các kết luận audit phù hợp với đánh giá của mình. AI được dùng để hỗ trợ phân tích, đề xuất chỉnh sửa và diễn đạt lại các ca. Tôi chịu trách nhiệm với kết quả cuối cùng và cần rà lại lần cuối trước khi nộp.

## Trích xuất hợp đồng

- API: `GET /api/cart`; cần `Authorization: Bearer <token>` theo `api_specification.md`, mục 4.
- Không có query/body parameter nào được nêu. FR-07 quy định hành vi giao diện (cùng sản phẩm thì tăng số lượng, hiển thị trạng thái giỏ rỗng) nhưng không định nghĩa JSON lược đồ cho điểm cuối API này.
- Mã trong `backend/server.js` trả `userCarts[req.user.id]`, khởi tạo là `[]`; giỏ được lưu trong bộ nhớ tiến trình.
- Mỗi yêu cầu API trong bộ sưu tập sau này cần `X-Student-Id: {{studentId}}`.

## Quy trình câu lệnh AI theo bước và rà soát

### Câu lệnh 1 — Trích hợp đồng

> Trích xuất chính xác hợp đồng của `GET /api/cart` từ đặc tả API EShop và FR-07. Tách bảo đảm của API khỏi yêu cầu chỉ áp dụng cho giao diện. Không tự đặt trường phản hồi, mã trạng thái hoặc hành vi lưu giỏ.

**Đầu ra AI:** `GET /api/cart`, cần bearer token. Không có tham số/body yêu cầu API. Đặc tả API không quy định lược đồ phản hồi hay mã trạng thái. FR-07 mô tả nội dung giao diện giỏ hàng và cách thêm/xóa sản phẩm, nhưng không phải lược đồ API đầy đủ.

**Đề xuất rà soát của AI:** Chấp nhận. Quan sát trong mã nguồn rằng giỏ mới trong bộ nhớ là `[]` không phải hợp đồng đã công bố. **Tôi cần:** kiểm tra lại ranh giới giữa đặc tả và hành vi mã nguồn.

### Câu lệnh 2 — Phân vùng bảo mật và trạng thái dữ liệu

> Lập phân vùng kiểm thử cho bearer token và trạng thái giỏ hàng. Bao gồm thông tin xác thực thiếu/sai định dạng/không hợp lệ, vai trò user/admin, giỏ rỗng/có dữ liệu, cô lập giữa người dùng và dữ liệu giỏ sai định dạng. Với kỳ vọng chưa quy định, hãy đánh dấu incomplete thay vì phỏng đoán.

**Đầu ra AI:** Không có token; bearer rỗng; sai scheme; token hỏng/bị sửa/hết hạn; token user hợp lệ; token admin hợp lệ; giỏ rỗng/có dữ liệu; cô lập hai user; hành vi sau khi restart; nội dung/lược đồ phản hồi.

**Đề xuất rà soát của AI:** Chấp nhận các phân vùng. Không giả định admin được đọc giỏ của user hoặc giỏ tồn tại sau restart; các điểm đó không có trong hợp đồng và nên ghi là khảo sát, trừ khi yêu cầu môn học bổ sung tiêu chí đối chiếu. **Tôi cần:** xác nhận hoặc sửa sau khi xem tài liệu bài tập.

### Câu lệnh 3 — Sinh 35 ca

> Tạo 35 ca API khác nhau gồm ID, bước chuẩn bị/yêu cầu API, kết quả mong đợi và nhãn rà soát VALID/INVALID/INCOMPLETE. Ưu tiên xác thực, cô lập dữ liệu từng user, cấu trúc phản hồi, giỏ rỗng/có dữ liệu. Ghi rõ điểm cuối API bước chuẩn bị nếu cần. Không bịa lược đồ chưa có trong đặc tả.

**Quy ước rà soát AI đề xuất:** `VALID` theo yêu cầu rõ ràng; `INCOMPLETE` là ca thăm dò hữu ích nhưng thiếu tiêu chí đối chiếu; `INVALID` là khẳng định không có căn cứ hoặc ngoài phạm vi API. Giữ ca khảo sát nhưng phải ghi nhãn đúng.

## Các ca và kết quả audit của tôi

Tôi đã tự rà soát từng ca dưới đây và xác nhận các kết luận audit. AI hỗ trợ đề xuất cách diễn đạt và chỉnh kỳ vọng cho nhất quán với đặc tả. Mọi ca khảo sát vẫn cần được phân biệt với ca có tiêu chí đối chiếu rõ ràng.

| ID | Đầu vào / bước chuẩn bị | Kết quả mong đợi | Kết luận audit của tôi |
|---|---|---|---|
| B-01 | Không có header Authorization | Từ chối vì chưa xác thực | VALID: điểm cuối API cần token. |
| B-02 | `Authorization:` rỗng | Từ chối vì chưa xác thực | VALID. |
| B-03 | `Authorization: Bearer` không có token | Từ chối vì chưa xác thực | VALID. |
| B-04 | `Authorization: Basic abc` | Từ chối vì sai loại xác thực | VALID: yêu cầu Bearer. |
| B-05 | `Authorization: Bearer not-a-jwt` | Từ chối token không hợp lệ | VALID: cần token hợp lệ. |
| B-06 | Sửa một ký tự trong JWT hợp lệ | Từ chối token không hợp lệ | VALID. |
| B-07 | JWT đã hết hạn, ký bằng secret kiểm thử | Từ chối token hết hạn | VALID. |
| B-08 | JWT sai số đoạn | Từ chối; không lộ lỗi máy chủ | VALID về việc từ chối; thông báo/mã trạng thái cụ thể chưa quy định. |
| B-09 | JWT ký bằng secret khác | Từ chối token không hợp lệ | VALID. |
| B-10 | JWT user hợp lệ, giỏ mới/rỗng | Trả giỏ của user đó | VALID; cần xác nhận biểu diễn chính xác của giỏ rỗng do thiếu lược đồ. |
| B-11 | JWT user hợp lệ, giỏ được khởi tạo | Phản hồi phân tích được dưới dạng JSON | VALID về tính toàn vẹn chung; lược đồ chi tiết chưa có. |
| B-12 | JWT người dùng hợp lệ, một mặt hàng trong giỏ | Mặt hàng xuất hiện trong phản hồi | INCOMPLETE: cần POST `/api/cart` để chuẩn bị dữ liệu; lược đồ chưa có, giữ là khảo sát. |
| B-13 | JWT user hợp lệ, nhiều mặt hàng khác nhau | Các mặt hàng đã thêm xuất hiện | INCOMPLETE về hợp đồng chi tiết; khảo sát. |
| B-14 | Cùng user gọi GET hai lần | Kết quả tương đương nếu không có ghi dữ liệu xen giữa | INCOMPLETE: ngữ nghĩa nhất quán chưa quy định. |
| B-15 | Người dùng A thêm hàng; người dùng B gọi giỏ | B không được nhận giỏ riêng của A | VALID về bảo mật theo ngữ nghĩa giỏ theo người dùng; cần kiểm tra cô lập. |
| B-16 | Người dùng B gọi giỏ trước khi ghi dữ liệu | B không nhận dữ liệu của A | VALID về bảo mật. |
| B-17 | Sửa ID người dùng trong JWT nhưng giữ nguyên chữ ký cũ | Từ chối token đã bị sửa | INCOMPLETE nếu mục tiêu là kiểm tra IDOR: ca này chỉ kiểm tra chữ ký và trùng một phần với B-06; cần kiểm tra cô lập bằng hai token hợp lệ ở B-15/B-16. |
| B-18 | Token quản trị gọi giỏ | Ghi nhận kết quả | INCOMPLETE: phạm vi quyền quản trị với `/api/cart` chưa nêu. |
| B-19 | Token từ ứng dụng/bên phát hành khác | Từ chối nếu không hợp lệ cho SUT này | INCOMPLETE: bên phát hành/đối tượng nhận chưa được tài liệu hóa; khảo sát. |
| B-20 | Scheme `bearer` viết thường | Ghi nhận; nếu hỗ trợ thì nên tuân chuẩn | INCOMPLETE: phân biệt hoa thường của scheme chưa quy định. |
| B-21 | Thêm dấu cách quanh token | Phản hồi xác thực được kiểm soát, không crash | INCOMPLETE: chuẩn hóa khoảng trắng chưa quy định. |
| B-22 | Gửi hai Authorization header | Từ chối/phản hồi được kiểm soát | INCOMPLETE: cách proxy/runtime xử lý chưa quy định. |
| B-23 | Giá trị bearer rất dài | Từ chối có kiểm soát; máy chủ vẫn hoạt động | INCOMPLETE: giới hạn kích thước chưa quy định. |
| B-24 | Thử chèn CR/LF vào header Authorization | Thư viện HTTP/Postman thường chặn trước khi gửi; ghi nhận nếu công cụ không cho gửi | INCOMPLETE: thường không tới được API nên không phải ca chạy Newman ổn định; kiểm tra parser HTTP riêng nếu cần. |
| B-25 | `Authorization: Bearer null` | Từ chối token sai | VALID. |
| B-26 | `Authorization: Bearer {}` | Từ chối token sai | VALID. |
| B-27 | Token hợp lệ, tên hàng có Unicode đặc biệt | JSON trả hợp lệ, ký tự không hỏng | INCOMPLETE: cần chuẩn bị qua POST cart; mã hóa/lược đồ chưa nêu. |
| B-28 | Mặt hàng có chuỗi giống HTML | API trả JSON; giao diện phải escape trước khi hiển thị | INCOMPLETE ở API; quy tắc FR-05/SEC-04 cần kiểm tra giao diện riêng. |
| B-29 | Mặt hàng có trường tùy chọn dạng null | Ghi nhận hành vi | INCOMPLETE: lược đồ item chưa định nghĩa. |
| B-30 | Qua bước chuẩn bị, giỏ có số lượng bằng 0 | GET không làm thay đổi dữ liệu | INCOMPLETE: GET không quy định tính hợp lệ của số lượng đã lưu. |
| B-31 | Qua bước chuẩn bị, giỏ có số lượng âm | GET không làm thay đổi dữ liệu | INCOMPLETE: GET không quy định tính hợp lệ của số lượng đã lưu. |
| B-32 | Qua bước chuẩn bị, giỏ có nhiều dòng cùng sản phẩm | Ghi nhận có gộp dòng hay không | INCOMPLETE: FR-07 nói thêm cùng sản phẩm thì tăng số lượng; cần xác minh luồng POST. |
| B-33 | Yêu cầu API có chuỗi truy vấn không dự kiến | Giỏ vẫn thuộc người dùng đã xác thực | INCOMPLETE: cách xử lý chuỗi truy vấn chưa nêu; yêu cầu cô lập vẫn có giá trị. |
| B-34 | Gọi GET nhiều lần, không ghi dữ liệu | Không tự thêm/sửa mặt hàng | VALID: GET là thao tác đọc. |
| B-35 | Restart máy chủ rồi cùng user gọi giỏ | Ghi nhận dữ liệu còn hay mất | INCOMPLETE: lưu bền chưa quy định; mã nguồn lưu bộ nhớ nên có thể mất nhưng đó không phải tiêu chí đối chiếu yêu cầu. |

## Năm ca mở rộng ngoài 35 ca ban đầu

Các ca này ban đầu do AI đề xuất sau khi rà lại bộ 35 ca. Tôi đã xem lại và đồng ý với nội dung; AI hỗ trợ chỉnh sửa cách viết. Nguồn gợi ý được giữ rõ để khai báo trung thực trong báo cáo.

| ID | Ca mở rộng / bước thực hiện | Kết quả mong đợi | Nhận xét của tôi về điểm AI ban đầu bỏ sót | Kết luận sau khi tôi rà soát |
|---|---|---|---|---|
| B-E01 | Người dùng A có giỏ riêng; gọi `GET /api/cart?user_id={idB}` và gửi thêm header giả `X-User-Id: {idB}` | Phản hồi chỉ chứa giỏ gắn với ID trong JWT của A; không được chọn giỏ bằng query/header do client gửi | Bộ ban đầu kiểm tra token A/B nhưng chưa thử ghi đè danh tính bằng dữ liệu request | INCOMPLETE: API không quy định xử lý query/header lạ; mục tiêu cô lập danh tính là kiểm tra bảo mật hợp lý. |
| B-E02 | Trong môi trường local cô lập, thử tạo JWT có ID của user khác bằng khóa ký demo nằm trong mã nguồn; chỉ gọi GET, không sửa dữ liệu | Không để lộ giỏ người khác; nếu token giả được chấp nhận thì ghi nhận đây là rủi ro quản lý khóa/ký token, không quy lỗi cho schema giỏ | Cần đọc cấu hình xác thực trong mã nguồn và kết hợp nó với kiểm tra IDOR; prompt chỉ tập trung endpoint thường bỏ sót | VALID như kiểm tra bảo mật triển khai của SUT; chỉ thử trên local và không đưa khóa vào báo cáo công khai. |
| B-E03 | Tạo giỏ khác nhau cho A và B; gọi lần lượt A, B, rồi A lại, đối chiếu từng phản hồi | Mỗi phản hồi chỉ có dữ liệu của user trong token; kết quả A cuối phải khớp A đầu | Bộ ban đầu xem cô lập từng cặp, chưa thử trình tự xen kẽ có thể phát hiện state dùng chung | VALID về cô lập dữ liệu người dùng; cần dùng hai tài khoản/giỏ độc lập. |
| B-E04 | Thêm cùng một sản phẩm hai lần qua `POST /api/cart`, rồi lấy giỏ bằng GET | Sản phẩm phải hiện thành một dòng với số lượng tăng, theo FR-07 | Cần kết hợp endpoint GET với thao tác ghi; test sinh từ riêng một endpoint dễ bỏ sót quy tắc xuyên luồng | VALID cho hành vi FR-07; ghi rõ POST chỉ là bước chuẩn bị, ca quan sát chính vẫn là GET. |
| B-E05 | Gửi một mặt hàng có giá/tên không khớp sản phẩm thật qua POST, sau đó gọi GET | Ghi nhận giá trị client gửi có được tin cậy hay không; không kết luận là sai hợp đồng nếu spec chưa quy định nguồn giá | Bộ ban đầu có nhắc dữ liệu client nhưng chưa so sánh với nguồn sản phẩm chuẩn | INCOMPLETE: quy tắc xác thực giá/tên giỏ chưa nêu; đây là ca khảo sát ranh giới tin cậy. |

**Tổng hợp audit của tôi:** 16 ca `VALID`, 19 ca `INCOMPLETE`, 0 ca `INVALID`. Các ca `INCOMPLETE` được giữ làm khảo sát vì đặc tả chưa nêu lược đồ, giới hạn hoặc ngữ nghĩa cụ thể.

## Lịch sử rà soát

- 2026-12-03: Tôi xác nhận đã tự rà soát 35 ca và đồng ý với kết luận. Sau đó, tôi yêu cầu ChatGPT hỗ trợ chỉnh sửa nội dung và đề xuất năm ca mở rộng; tôi đã xem lại và chấp thuận các ca này.

## Kết quả chạy mẫu trên Postman

Ngày 2026-12-03, collection chạy trên `http://localhost:3000`; request có header `X-Student-Id: 23120037`.

| Request | Kết quả quan sát |
|---|---|
| `POST /api/login` với tài khoản seed user | HTTP 200; đăng nhập thành công, có token và object `user` trong phản hồi. |
| `GET /api/cart` với Bearer token user | HTTP 200; phản hồi `[]` cho giỏ rỗng. |

**Bug bảo mật tiềm năng phát hiện trong bước setup:** Phản hồi đăng nhập chứa trường `user.password` với giá trị mật khẩu dạng rõ. Điều này vi phạm SEC-01 (mật khẩu không được lưu dạng plaintext) và làm lộ thông tin xác thực trong response. Mã nguồn cũng lưu mật khẩu thô trong cơ sở dữ liệu; cần tạo báo cáo bug riêng sau khi lưu bằng chứng an toàn. Tôi chưa lưu ảnh riêng cho phản hồi đăng nhập vì ảnh có chứa token và mật khẩu. Tôi cần chụp lại bằng chứng đã che các giá trị nhạy cảm trước khi đính kèm vào issue công khai.

Đây là các request chạy mẫu bằng Postman, không phải kết quả thực thi toàn bộ 35 ca và 5 ca mở rộng; tôi chưa chạy Newman.





