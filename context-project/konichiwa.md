# KonichiwaLearn • Hướng dẫn triển khai và nghiệm thu

Số # tham chiếu bảng khảo sát KONAMA. Với mỗi thay đổi, chọn kiểm thử liên quan, ghi kết quả thực tế và phần chưa chạy. Chỉ chuyển Phase sau khi luồng hiện tại chạy xuyên suốt trên web desktop và mobile (#12).

## Sprint 1.1 — Nền tảng và giao diện (#6–8, #11)

- apps/web dùng Next.js App Router và Tailwind. apps/api dùng NestJS, Prisma, PostgreSQL 16 qua Docker. Web gọi REST JSON, không truy cập DB trực tiếp. NestJS quyết định phân quyền, điểm, lịch ôn, EXP và mở ải.
- Chỉ TEACHER và STUDENT. Kiểm tra register, login, me, refresh, logout với Bearer JWT. Token cũ sau khi thu hồi không được dùng để refresh. Không cho client tự nâng quyền.
- STUDENT mới đăng nhập chọn N5/N4/N3 một lần nếu chưa có cấp độ. Lưu lựa chọn, vào thẳng lộ trình. Đổi trong cài đặt phải cập nhật cả truy vấn và dữ liệu đã lưu tạm. Kiểm tra đăng nhập lại, đổi N5 sang N4 và quay lại trang trước, không lẫn nội dung khác cấp.
- Tự học và học trung tâm là hai trạng thái của STUDENT. Chưa vào lớp vẫn tự luyện được. Sau khi vào lớp, mở thêm khu vực lớp và giữ tiến độ cá nhân.
- Washi/Sumi, chữ Nhật dễ đọc, ưu tiên mobile. Dùng chung thanh điều hướng tối đa 6 mục, gộp các mục thống kê trùng nghĩa. Kiểm tra Dashboard và Ôn tập ở màn hình hẹp và rộng, menu không nhảy dòng, không tràn ngang trang, Furigana không bị cắt. Kiểm tra trạng thái tải, rỗng, lỗi và thao tác bàn phím.

## Sprint 1.2 — Lớp và học liệu (#1, #2)

- Giáo viên tạo lớp, mã mời, lịch và link Zoom. Học viên nhập mã, xem lịch và mở link. Kiểm tra mã sai, tham gia lặp, người ngoài lớp truy cập trực tiếp tài liệu, thông tin Zoom hoặc bình luận. API phải kiểm tra quyền theo từng lớp, kể cả giáo viên lớp khác.
- Dùng một trục giáo trình do trung tâm chọn, khung 25 bài N5 và 25 bài N4. Minna là ví dụ. Tách nội dung mở rộng. Không seed cứng học liệu hoặc lấy nội dung và phát âm chưa kiểm chứng. Lưu nguồn và chỉ hiện nhãn giáo viên duyệt khi có xác nhận thật.
- PDF/DOCX đi qua StorageService, kiểm tra loại, kích thước và quyền tải về. Soạn bài, xem trước, lưu và tải lại [日本語|にほんご] phải hiển thị ruby nhất quán. Kiểm tra chuỗi sai cú pháp và HTML không tin cậy. Hỗ trợ hỏi đáp dưới bài.

## Sprint 1.3 — Giao, nộp và chấm bài

- QUIZ tự chấm tại API. Kiểm tra cả JSON trước khi nộp để tránh lộ đáp án. WRITING giữ bài gốc, chú thích theo đoạn, điểm và dấu Hanko. Thử chọn chữ Nhật có ký tự ghép rồi tải lại, chú thích vẫn đúng vị trí.
- Bàn chấm hai cột trên desktop, bố trí lại trên mobile. Kiểm thử chưa nộp, trước hạn, đúng mốc dueAt và sau hạn theo giờ máy chủ. Ghi rõ quy ước tại mốc hạn. Thử đọc bài người khác, sửa điểm bằng tài khoản học viên và chấm chéo lớp.

## Sprint 1.4 — Từ vựng, SRS và EXP (#3, #5, #11)

- Bảng từ và thẻ theo thứ tự Kana → Kanji → Hán–Việt → Nghĩa Việt. Thử cả từ chỉ có Kana. Tạo bộ thẻ từ bài, mở Ôn tập Bài 1 ngay tại Bài 1. Dùng chung trạng thái từng học viên và thẻ với hàng đợi ngày, không tạo hai lịch ôn.
- Unit test SM-2 với thời gian cố định cho lần đầu, nhớ liên tiếp, quên và đến hạn. Kiểm tra hai học viên dùng cùng bộ thẻ vẫn có lịch độc lập.
- API ghi sự kiện EXP và cập nhật tiến độ trong cùng transaction. Chống cộng trùng khi gửi lại cùng sự kiện, kể cả hai yêu cầu đồng thời. Theo Master Plan, nộp đúng hạn +50, hoàn thành phiên ôn ngày +20, vượt ải +30 từ Phase 2. Kiểm tra rollback, tải lại và đối chiếu bảng giáo viên với tiến độ học viên.

## Ngoài MVP

- Phase 2 (#4, #10) — Tham khảo skill/core/skills/game-quality/SKILL.md. Dungeon 2D theo bài, 5–10 câu, 3 tim, đủ thời gian đọc. Kiểm tra hết tim, qua ải và đồng bộ bảng lớp. Kanji riêng gồm Hán–Việt, chữ và On/Kun, nét SVG, từ ghép. Thêm chia thể, mạng lưới Kanji và tô trợ từ. Tránh 3D và AI chấm nét. Ghi âm để giáo viên chấm là đề xuất khảo sát chưa được xếp Sprint.
- Phase 3 — Tham khảo skill/core/skills/desktop-quality/SKILL.md. Electron dùng lại API, safeStorage cho token. Đối chiếu tiến độ web và desktop. Tách Đề luyện JLPT và thống kê điểm yếu lớp.
- Phase 4 (#9) — Tham khảo skill/core/skills/ai-data-quality/SKILL.md. Quiz từ tài liệu chỉ là bản nháp chờ giáo viên duyệt. Trợ lý nổi dùng tiến độ, lỗi sai và thẻ hay quên đúng người có quyền, không chiếm mục menu.
