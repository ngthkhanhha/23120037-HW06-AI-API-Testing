# 23120037 — HW06 AI API Testing

Tôi dùng repo này để lưu tài liệu và artifacts cho bài HW06. Test case và kết quả chạy được ghi riêng; các request chưa chạy không được tính là đạt.

## API tôi chọn

- **Pool A:** `GET /api/products?search={keyword}` — tìm sản phẩm.
- **Pool B:** `GET /api/cart` — lấy giỏ hàng.
- **Pool C:** `PUT /api/admin/orders/:id/status` — cập nhật trạng thái đơn hàng.

## Test summary hiện tại

| Chỉ số | Kết quả |
|---|---:|
| API được chọn | 3 |
| Test case được thiết kế | 120 (40 mỗi API: 35 ban đầu và 5 mở rộng) |
| Case đã chạy mẫu | 8 |
| Đạt | 7 |
| Không đạt | 1 |
| Chưa chạy | 112 |
| Phát hiện cần theo dõi | 3 |
| GitHub Issue đã tạo | 1 (Pool C — kiểm tra quyền user) |
| Newman report / CI runs | Chưa có |

Các số liệu về chạy test chỉ tính test case trong ba bộ Pool A/B/C; request đăng nhập và tạo đơn để chuẩn bị dữ liệu không được tính thành test case riêng.

## Tài liệu

- [Báo cáo API Testing](task1/Bao-cao-API-Testing.md)
- [AI Audit Report](task1/AI-Audit-Report.md)
- [AI Critique](task1/AI-Critique.md)
- [Pool A test cases](task1/API-A-products-search.md)
- [Pool B test cases](task1/API-B-cart.md)
- [Pool C test cases](task1/API-C-admin-order-status.md)
- [Excel test cases và test summary](outputs/HW06_23120037/HW06-API-Test-Cases-23120037.xlsx)
- [Evidence](evidence/)
- [GitHub Issues](https://github.com/ngthkhanhha/23120037-HW06-AI-API-Testing/issues)

## Issue đã tạo

Tôi đã tạo một Issue về việc user token cập nhật được trạng thái đơn qua endpoint admin. Hai ảnh Pool C trong `evidence/` ghi lại kết quả và cấu hình `{{userToken}}`. Các phát hiện Pool A và Pool B vẫn cần bằng chứng an toàn và Issue riêng trước khi được xem là đã báo cáo.

## Tự đánh giá

| Tiêu chí | Điểm tự đánh giá |
|---|---|
| Pool A — pipeline kiểm thử | Chưa tự chấm |
| Pool B — pipeline kiểm thử | Chưa tự chấm |
| Pool C — pipeline kiểm thử | Chưa tự chấm |
| AI Audit Report và AI Critique | Chưa tự chấm |
| AI Test Generator và CI/CD | Chưa tự chấm |
| Tổng điểm | Chưa tự chấm |

Tôi sẽ tự chấm và cập nhật bảng sau khi hoàn tất các deliverables còn lại.
