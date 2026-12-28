# Quy ước API — Sprint 1.1 (Tài khoản, đăng nhập và chọn trình độ)

> Tài liệu đối chiếu chung giữa **Backend (`konichiwalearn-backend`)** và **Frontend (`konichiwalearn-frontend`)** theo mục 9 của `MASTER_PLAN.md`. Chưa triển khai mã nguồn.

## Đường dẫn gốc (Base URL)
- Môi trường cục bộ: `http://localhost:4000/api/v1`

## Danh sách đường dẫn Sprint 1.1

| Chức năng | Phương thức & Đường dẫn | Quy tắc nghiệp vụ bắt buộc |
| :--- | :--- | :--- |
| Đăng ký học viên | `POST /auth/register` | Chỉ tạo vai trò `STUDENT`. Từ chối mọi yêu cầu tự gửi vai trò `TEACHER` hoặc `ADMIN`. |
| Đăng nhập | `POST /auth/login` | Kiểm tra email/mật khẩu, trả về thông tin người dùng + Access Token (và đặt Refresh Token an toàn). |
| Làm mới phiên | `POST /auth/refresh` | Cấp lại Access Token mới; từ chối token đã thu hồi hoặc hết hạn. |
| Đăng xuất | `POST /auth/logout` | Thu hồi Refresh Token hiện tại, không cho dùng lại để làm mới phiên. |
| Lấy hồ sơ hiện tại | `GET /me` | Yêu cầu đã đăng nhập (`401` nếu thiếu/hết hạn token). Trả vai trò, trình độ tự học (`jlptLevel`), thông tin cơ bản. |
| Chọn / đổi trình độ | `PATCH /me/level` | Chỉ áp dụng cho `STUDENT` (`N5`, `N4`, `N3`). Lưu vào máy chủ để lần đăng nhập sau không hỏi lại. |

## Mã lỗi thống nhất
- `401`: Chưa đăng nhập hoặc phiên hết hạn
- `403`: Không đủ quyền
- `409`: Email đã tồn tại hoặc xung đột dữ liệu
- `422`: Dữ liệu đầu vào không hợp lệ
