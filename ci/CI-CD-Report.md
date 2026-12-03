# Báo cáo CI/CD

## Mục tiêu và phạm vi

Tôi tích hợp Newman vào GitHub Actions để tự chạy collection mẫu khi có push, pull request hoặc chạy thủ công. Pipeline hiện chạy 8 ca đại diện trong collection (4 request setup không được tính là test case); không chạy toàn bộ 120 ca đã thiết kế.

## Cấu hình

- Workflow: [`.github/workflows/newman.yml`](../.github/workflows/newman.yml)
- Runner: Ubuntu latest; Node.js 22; Newman 6.2.3.
- Tài khoản seed được nạp từ bốn GitHub Actions Secrets: `ESHOP_USER_EMAIL`, `ESHOP_USER_PASSWORD`, `ESHOP_ADMIN_EMAIL`, `ESHOP_ADMIN_PASSWORD`. Workflow chỉ truyền chúng vào Newman lúc chạy; không lưu trong collection hay log.
- Pipeline checkout repo bài tập và clone EShop SUT ở commit `85af3ba875c88283615e22cb108f13e2fccaf0e9` để kết quả có thể tái lập.
- Cài dependencies bằng `npm ci`, khởi chạy API trên `127.0.0.1:3000`, chờ endpoint sản phẩm sẵn sàng, rồi chạy collection bằng Newman CLI.
- Newman CLI không xuất JSON/HTML trong CI để tránh lưu response đăng nhập có token và password. HTML report đã khử dữ liệu nhạy cảm được lưu riêng tại `reports/newman-sample.html`.
- Lỗi assertion làm job thất bại; không dùng `continue-on-error`.

## Hai lần chạy được yêu cầu

Tôi đã thêm bốn repository secrets nêu trên trong Settings → Secrets and variables → Actions. Tôi sẽ ghi URL, commit, kết quả và ảnh trang GitHub Actions sau khi các commit mẫu chạy xong:

| Mẫu | Mục đích | Commit / run |
|---|---|---|
| Xanh | Tám assertion đều đạt trên SUT đã pin; ca C-22 xác nhận hành vi hiện tại để ghi nhận lỗi bảo mật đã biết. Đây là baseline tái hiện, không phải khẳng định endpoint đã an toàn. | Sẽ ghi sau khi Actions hoàn tất |
| Đỏ | Dùng cùng SUT và bộ request; assertion C-22 kỳ vọng `401/403`, nên đúng một ca thất bại khi SUT trả `200`. | Sẽ ghi sau khi Actions hoàn tất |

Ảnh evidence sẽ được thêm sau khi mở từng run thực tế. Tôi không tạo ảnh giả hoặc ghi kết quả trước khi Actions hoàn tất.

## Lưu ý

Tài khoản dùng trong pipeline là tài khoản demo được seed trong SUT và chỉ được gọi tới backend chạy cục bộ trên runner. Không dùng token production hay lưu environment chứa token vào repo.


