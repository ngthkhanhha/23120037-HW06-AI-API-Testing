# Nội dung GitHub Issues cho Pool A và B

Các nội dung dưới đây đã được rà soát và dùng để tạo issue. Phát hiện Pool B được ghi rõ là ở endpoint hỗ trợ đăng nhập, không quy thành lỗi của `GET /api/cart`.

---

## Pool A — SQL injection trong API tìm kiếm sản phẩm

**Tiêu đề:** `Pool A: SQL injection trong API tìm kiếm sản phẩm trả về toàn bộ sản phẩm`

### Mô tả

Tôi gửi một chuỗi SQL injection vào tham số tìm kiếm. API trả về toàn bộ danh mục sản phẩm thay vì coi chuỗi đó là dữ liệu tìm kiếm.

### Endpoint

`GET /api/products?search=%27%20OR%201%3D1%20--`

Giá trị `search` sau khi giải mã: `' OR 1=1 --`

### Các bước tái hiện

1. Khởi động EShop đã khởi tạo dữ liệu mẫu trên máy local.
2. Gửi request GET ở trên bằng Postman.
3. Kiểm tra status và response body.

### Kết quả mong đợi

Giá trị tìm kiếm được xử lý như dữ liệu, không được thực thi như một phần của câu SQL. Payload không được bỏ qua điều kiện tìm kiếm để trả toàn bộ sản phẩm.

### Kết quả thực tế

API trả `200 OK` và cả năm sản phẩm seed. Tôi đã tái hiện trên SUT local. Mã nguồn tạo câu SQL bằng cách nối trực tiếp `searchQuery` vào biểu thức `LIKE` trong `backend/server.js`.

### Mức độ đề xuất

Cao — dữ liệu đầu vào không xác thực có thể làm thay đổi ý nghĩa truy vấn cơ sở dữ liệu. Tôi chỉ dùng payload đọc dữ liệu trên instance local có dữ liệu mẫu.

### Bằng chứng

![Bằng chứng SQL injection Pool A](https://raw.githubusercontent.com/ngthkhanhha/23120037-HW06-AI-API-Testing/main/evidence/Pool-A-SQL-Injection.jpg)

---

## Pool B — endpoint đăng nhập trả về mật khẩu

**Tiêu đề:** `Phát hiện liên quan khi chuẩn bị Pool B: POST /api/login trả về mật khẩu người dùng`

### Phạm vi

Tôi phát hiện vấn đề này khi lấy bearer token để kiểm thử `GET /api/cart`. Đây là lỗi ở endpoint hỗ trợ đăng nhập `POST /api/login`, không phải lỗi đã xác nhận trong chính endpoint giỏ hàng.

### Các bước tái hiện

1. Gửi thông tin tài khoản user seed hợp lệ tới `POST /api/login` trên SUT local.
2. Kiểm tra object `user` trong JSON response.

### Kết quả mong đợi

Response có thể trả token và các trường user an toàn, nhưng không được trả trường `password` hoặc bí mật xác thực khác.

### Kết quả thực tế

Response trả `user.password`; giá trị seed đọc được dạng rõ. Tôi đã chụp response và che token cùng mật khẩu trong ảnh bằng chứng.

### Mức độ đề xuất

Cao — response đăng nhập tiết lộ mật khẩu tài khoản cho client và có thể bị lưu lại trong log hoặc bản export của công cụ kiểm thử.

### Bằng chứng

![Response đăng nhập đã che token và mật khẩu](https://raw.githubusercontent.com/ngthkhanhha/23120037-HW06-AI-API-Testing/main/evidence/Pool-B-Login-Password-Redacted.png)
