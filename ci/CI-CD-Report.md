# Báo cáo CI/CD

## Mục tiêu và phạm vi

Tôi tích hợp Newman vào GitHub Actions để chạy collection mẫu khi có push, pull request hoặc chạy thủ công. Pipeline chạy 8 ca đại diện trong collection; 4 request đăng nhập/tạo đơn chỉ chuẩn bị dữ liệu. Tôi không chạy toàn bộ 120 ca.

## Cấu hình

- Workflow: [`.github/workflows/newman.yml`](../.github/workflows/newman.yml)
- Tôi dùng runner Ubuntu latest, Node.js 22 và Newman 6.2.3.
- Tôi cấu hình pipeline checkout repo bài tập, clone EShop SUT tại commit `85af3ba875c88283615e22cb108f13e2fccaf0e9`, cài dependencies, khởi chạy backend ở `127.0.0.1:3000`, chờ API sẵn sàng rồi chạy collection.
- Tôi truyền tài khoản demo qua bốn GitHub Actions Secrets: `ESHOP_USER_EMAIL`, `ESHOP_USER_PASSWORD`, `ESHOP_ADMIN_EMAIL`, `ESHOP_ADMIN_PASSWORD`. Tôi không lưu giá trị trong repo hoặc ghi chúng vào Newman log.
- Tôi dùng Newman CLI reporter và không xuất report JSON/HTML trực tiếp từ CI để tránh lưu response đăng nhập có token. Tôi lưu HTML report đã khử thông tin nhạy cảm của lần chạy cục bộ tại [`../reports/newman-sample.html`](../reports/newman-sample.html).
- Tôi cấu hình assertion thất bại làm job thất bại và không dùng `continue-on-error`.

## Hai commit/run mẫu

| Run | Commit/branch | Kết quả Newman | Liên kết và ảnh |
|---|---|---|---|
| Xanh — baseline tái hiện lỗi đã biết | `b8024ba` trên `ci-demo-pass` | 8/8 assertions đạt. C-22 kỳ vọng `200` để xác nhận có thể tái hiện lỗi phân quyền trên SUT hiện tại. Đây là baseline quan sát lỗi, không phải xác nhận hệ thống an toàn. | [GitHub Actions run #3](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/actions/runs/47063194600); [ảnh run xanh](../evidence/CI-Pass-Run.jpg) |
| Đỏ — kiểm tra kỳ vọng bảo mật | `247ca40` trên `main` | 7/8 assertions đạt; chỉ C-22 thất bại. Test kỳ vọng `401/403`, nhưng API trả `200` cho user token. | [GitHub Actions run #2](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/actions/runs/47062892437); [ảnh run đỏ](../evidence/CI-Fail-Run.jpg) |

Tôi giữ assertion nghiêm ngặt `401/403` trên nhánh `main`. Tôi tách nhánh demo xanh để tạo mẫu run xanh/đỏ theo yêu cầu và đặt assertion phù hợp với hành vi lỗi đã quan sát; assertion nới lỏng không được gộp vào `main`.

Run #1 (`2a2eb38`) dừng ở bước kiểm tra cấu hình vì tôi chưa thêm bốn Secrets tại thời điểm đó; Newman chưa chạy. Tôi không tính run cấu hình này vào hai kết quả mẫu ở trên.

## Giới hạn

Tôi dùng CI để kiểm thử collection mẫu gồm 8 ca đại diện, không chạy 120 ca thiết kế. GitHub Actions hiển thị một cảnh báo runtime của các action `checkout`/`setup-node`, nhưng cả hai run tôi báo cáo đều hoàn tất đúng kết quả nêu trên.
