# Newman sample run

Collection này chạy 8 ca đại diện (A-01, A-03, B-10, C-01, C-03, C-05, C-14, C-22). Bốn request setup đăng nhập và tạo đơn thử nghiệm; chúng không được tính thành test case. Mọi request đều có `X-Student-Id: 23120037`.

## Kết quả đã chạy

- Tổng cộng 12 request: 8 ca kiểm thử và 4 request setup.
- 8 assertions: 7 đạt, 1 không đạt.
- Ca C-22 kỳ vọng user thường bị từ chối với `401/403`; SUT trả `200`, nên assertion không đạt và tái hiện được lỗi phân quyền.
- Báo cáo HTML: [`reports/newman-sample.html`](../reports/newman-sample.html).
- Không chạy toàn bộ 120 ca.

## Chạy lại cục bộ

1. Khởi chạy EShop backend trong thư mục `backend` bằng `node server.js`.
2. Tạo Postman environment riêng với `baseUrl=http://localhost:3000`, `studentId=23120037`, cùng email/mật khẩu seed cho user và admin. Không export hoặc commit environment có thông tin đăng nhập.
3. Import `HW06-EShop-Sample.postman_collection.json` và chọn environment vừa tạo.
4. Tạo thư mục `reports`, rồi chạy từ thư mục gốc repo:

~~~powershell
newman run postman/HW06-EShop-Sample.postman_collection.json --environment postman/HW06-Local.postman_environment.json -r htmlextra --reporter-htmlextra-export reports/newman-sample.html --reporter-htmlextra-skipSensitiveData
~~~

Tùy chọn `skipSensitiveData` loại request/response headers và bodies khỏi HTML report để không đưa JWT hoặc dữ liệu đăng nhập vào báo cáo. File environment cục bộ không được commit.
