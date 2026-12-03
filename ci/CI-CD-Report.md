# Báo cáo CI/CD

## Mục tiêu và phạm vi

Tôi tích hợp Newman vào GitHub Actions để chạy collection mẫu khi có push, pull request hoặc chạy thủ công. Pipeline chạy 8 ca đại diện trong collection; 4 request đăng nhập/tạo đơn chỉ chuẩn bị dữ liệu. Tôi không chạy toàn bộ 120 ca.

## Cấu hình

- Workflow: [`.github/workflows/newman.yml`](../.github/workflows/newman.yml)
- Runner: Ubuntu latest; Node.js 22; Newman 6.2.3.
- Pipeline checkout repo bài tập, clone EShop SUT tại commit `85af3ba875c88283615e22cb108f13e2fccaf0e9`, cài dependencies, khởi chạy backend ở `127.0.0.1:3000`, chờ API sẵn sàng, rồi chạy collection.
- Tài khoản demo được truyền qua bốn GitHub Actions Secrets: `ESHOP_USER_EMAIL`, `ESHOP_USER_PASSWORD`, `ESHOP_ADMIN_EMAIL`, `ESHOP_ADMIN_PASSWORD`. Workflow không lưu giá trị trong repo hay ghi ra Newman log.
- Workflow dùng Newman CLI reporter; report JSON/HTML CI không được xuất để tránh lưu response đăng nhập có token. HTML report đã khử thông tin nhạy cảm của lần chạy cục bộ nằm tại [`../reports/newman-sample.html`](../reports/newman-sample.html).
- Assertion thất bại làm job thất bại; không dùng `continue-on-error`.

## Hai commit/run mẫu

| Run | Commit/branch | Kết quả Newman | Liên kết và ảnh |
|---|---|---|---|
| Xanh — baseline tái hiện lỗi đã biết | `b8024ba` trên `ci-demo-pass` | 8/8 assertions đạt. C-22 kỳ vọng `200` để xác nhận có thể tái hiện lỗi phân quyền trên SUT hiện tại. Đây là baseline quan sát lỗi, không phải xác nhận hệ thống an toàn. | [GitHub Actions run #3](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/actions/runs/47063194600); [ảnh run xanh](../evidence/CI-Pass-Run.jpg) |
| Đỏ — kiểm tra kỳ vọng bảo mật | `247ca40` trên `main` | 7/8 assertions đạt; chỉ C-22 thất bại. Test kỳ vọng `401/403`, nhưng API trả `200` cho user token. | [GitHub Actions run #2](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/actions/runs/47062892437); [ảnh run đỏ](../evidence/CI-Fail-Run.jpg) |

Nhánh `main` giữ assertion nghiêm ngặt `401/403`. Nhánh demo xanh tách riêng để đáp ứng mẫu run xanh/đỏ của đề và đặt assertion phù hợp với hành vi lỗi đã quan sát; không gộp assertion nới lỏng đó vào `main`.

Run #1 (`2a2eb38`) kết thúc ở bước kiểm tra cấu hình vì bốn Secrets chưa được thêm; Newman chưa chạy. Tôi không tính run cấu hình này vào hai kết quả mẫu ở trên.

## Giới hạn

CI kiểm thử collection mẫu gồm 8 ca đại diện; nó không chạy 120 ca thiết kế. GitHub Actions hiển thị một cảnh báo runtime của các action `checkout`/`setup-node`, nhưng cả hai run được báo cáo đều đã hoàn tất đúng kết quả nêu trên.
