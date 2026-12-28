# KonichiwaLearn — Quy tắc nghiệp vụ

[Tổng quan](../../README.md) · [Master Plan](../planning/MASTER_PLAN.md) · [Công nghệ](../architecture/TECH_STACK.md)

Tài liệu này mô tả **ai được làm gì, khi nào hệ thống chấp nhận hoặc từ chối và người dùng thấy kết quả gì**. Đây là đặc tả để nhóm phát triển và kiểm thử. Mốc triển khai theo mục 10 của Master Plan. Các tình huống dưới đây là ví dụ nghiệm thu, chưa phải kết quả chạy thử.

**Ví dụ xuyên suốt** — Cô Mai giao một Quiz về trợ từ cho lớp N5. An làm bài trên điện thoại, chuyển ứng dụng trong 12 giây rồi nộp đúng hạn. Cô Mai có thể xem lại lần trang bị ẩn. Điểm của An vẫn tính theo câu trả lời và bản đề đã giao. Sau khi trả bài, cô xem những câu cả lớp thường sai để chọn bài ôn.

## 1. Tài khoản và quyền truy cập

| Người dùng | Được phép | Phải từ chối |
|---|---|---|
| Học viên `STUDENT` | Tự đăng ký, chọn cấp độ, tự học, vào lớp bằng mã, nộp bài và xem kết quả của mình đã được trả. | Tự cấp quyền, sửa điểm, xem bài của bạn, đọc đề riêng chưa được giao hoặc ghi chú riêng của giáo viên. |
| Giáo viên `TEACHER` | Quản lý lớp mình phụ trách, duyệt học liệu và đề, giao bài, chấm, trả bài và xem báo cáo trong lớp. | Cấp tài khoản giáo viên, xem dữ liệu của lớp khác hoặc dùng mã lớp để nhận quyền quản trị. |
| Quản trị viên `ADMIN` | Khi tính năng quản trị được triển khai, cấp, khóa và mở khóa tài khoản giáo viên của trung tâm, kể cả giáo viên đầu tiên. | Dùng riêng quyền quản trị tài khoản để đọc bài làm, điểm hay Checkpoint của học viên. |

**Sprint 1.1** chỉ có hai vai trò học viên và giáo viên. Tài khoản giáo viên mẫu chỉ dùng trong môi trường phát triển và kiểm thử. Đăng ký công khai chỉ tạo học viên. Vai trò quản trị **chưa xếp Sprint**. Trước khi cấp tài khoản giáo viên thật, trung tâm cần chốt cách thiết lập quản trị viên đầu tiên.

Mỗi lần mở một liên kết, hệ thống kiểm tra người dùng có quyền với đúng lớp, tài liệu hoặc bài làm đó hay không. Người có đường dẫn trực tiếp vẫn phải qua bước kiểm tra này.

## 2. Vào lớp, chọn cấp độ và xem tài liệu

| Tình huống | Kết quả mong đợi | Sprint |
|---|---|---|
| Đăng nhập lần đầu chưa có cấp độ | Chọn N5, N4 hoặc N3 một lần. Lần sau vào thẳng lộ trình đã lưu. | 1.1 |
| Đổi cấp độ tự học rồi quay lại trang trước | Chỉ thấy nội dung đúng cấp vừa chọn. Nếu chưa có bài, hiện trạng thái trống. Lớp đang tham gia vẫn giữ cấp của lớp. | 1.1 |
| Nhập mã lớp | Mã hợp lệ thêm học viên một lần. Nhập lại không tạo bản ghi thứ hai. Mã sai không mở lớp. Giữ tiến độ và lịch ôn cá nhân. | 1.2 |
| Xem buổi học | Giáo viên tạo lịch và nhập liên kết Zoom. Thành viên mở được lịch, ghi chú và liên kết được chia sẻ. Người ngoài lớp không xem được mật mã hay bản ghi riêng. | 1.2 |
| Tải tài liệu lên | Giáo viên chọn PDF/DOCX hoặc nhập ghi chú. Từ chối tệp sai loại hoặc vượt giới hạn. Chỉ người có quyền mới tải xuống được. | 1.3 |
| Xuất bản bài | Học viên được xem và hỏi đáp dưới phiên bản đã công bố. Tài liệu lớp muốn đưa vào kho tự học công khai cần xác nhận riêng quyền chia sẻ. | 1.3 |

## 3. Soạn, duyệt và giao bài

**Bản nháp → Giáo viên duyệt → Công bố bài học hoặc giao đề.** Duyệt một phiên bản chưa tự động làm cho học viên nhìn thấy nội dung đó.

1. **Soạn bài (1.3).** Giáo viên bám theo giáo trình trung tâm chọn, ghi nguồn từ vựng, ví dụ và phát âm, tách nội dung mở rộng. Xem trước chữ Nhật và Furigana. Chỉ hiện nhãn đã duyệt khi có người duyệt, thời điểm và phiên bản cụ thể.
2. **Soạn đề thủ công (2.1).** Từ bài đã duyệt, giáo viên tạo Quiz, chọn kỹ năng chính, đáp án, lời giải và điểm cho từng câu. Chặn giao nếu đề chưa duyệt, còn câu thiếu đáp án hay kỹ năng chính hoặc tổng điểm các câu không khớp thang điểm. Bài viết tự luận dùng yêu cầu viết và thang điểm riêng.
3. **Giao bài (2.1).** Chọn lớp, người nhận, hạn nộp, thời lượng nếu có, chế độ luyện tập hoặc kiểm tra và thời điểm trả kết quả. Chốt danh sách người nhận và phiên bản đề tại lúc giao. Chỉ người được giao mới được bắt đầu.
4. **Sửa sau khi duyệt.** Tạo nháp mới và yêu cầu duyệt lại. Học viên tiếp tục thấy bản công bố trước đó. Những lượt làm dựa trên đề đã giao giữ nguyên câu hỏi, đáp án và thang điểm, kể cả khi giáo viên đang sửa bản kế tiếp.
5. **Thêm AI (2.5).** Giáo viên có thể yêu cầu AI tạo nháp bài từ tài liệu, sửa và duyệt rồi tạo nháp Quiz từ bài đã duyệt. Đề cần duyệt riêng. Tắt AI hoặc tệp không trích xuất được văn bản vẫn cho phép soạn, giao, chấm và trả bài thủ công.

## 4. Làm bài, nộp và trả kết quả

Phân biệt **loại bài** (Quiz hoặc bài viết) với **chế độ làm bài** (luyện tập hoặc kiểm tra). Loại bài quyết định cách chấm. Chế độ quyết định việc ghi Checkpoint và quyền dùng gợi ý.

### Lưu và nộp bài · Sprint 2.2

Học viên thấy trạng thái **Đang lưu**, **Đã lưu** hoặc **Chờ kết nối**. Tải lại khi chưa nộp sẽ tiếp tục cùng lượt làm. Bản lưu cũ gửi đến muộn không được ghi đè câu trả lời mới hơn.

| Tình huống | Quyết định của hệ thống |
|---|---|
| Máy chủ nhận bài trước hoặc đúng hạn | Ghi nhận đúng hạn. Với hạn 20:00:00, bài nhận lúc 20:00:00 vẫn đúng hạn. |
| Máy chủ nhận bài lúc 20:00:01 với cùng hạn trên, lượt vẫn mở | Nhận bài và đánh dấu nộp muộn. Không dùng giờ trên điện thoại để thay đổi kết quả. |
| Hết thời lượng làm bài | Máy chủ chốt câu trả lời đã lưu. Phân biệt hết thời lượng với việc đã qua hạn nộp. |
| Bấm nộp hai lần hoặc gửi lại vì mất phản hồi | Trả cùng biên nhận của lượt đã nộp. Không tạo thêm bài nộp, lần chấm hay phần thưởng. |
| Học viên rời trang hoặc mất kết nối với Checkpoint | Giữ nguyên thời gian làm bài. Không tự nộp, tự hủy, khóa bài hay cản lưu và nộp do sự kiện đó. |

### Chấm và trả bài · Sprint 2.2–2.3

- **Quiz** được chấm theo đáp án của đúng phiên bản đã giao. Chưa tới thời điểm cho phép thì học viên không thấy đáp án, dấu đúng sai hoặc lời giải, kể cả qua trợ giảng.
- **Bài viết** giữ nguyên bản học viên đã nộp. Giáo viên chọn đoạn, ghi nhận xét, sửa câu, chấm điểm và đóng dấu Hanko. Chú thích phải trỏ đúng đoạn sau khi tải lại, kể cả chữ Nhật có ký tự ghép.
- **Bàn chấm** tách tình trạng nộp (chưa nộp, đúng hạn, muộn) khỏi tình trạng chấm và trả bài. Một bài đã chấm có thể chưa được trả. Chỉnh điểm thủ công cần lý do và lịch sử riêng. Khi công bố, mỗi học viên chỉ thấy kết quả và phản hồi dành cho mình.

## 5. Checkpoint trong kiểm tra · Sprint 2.4

Trên **máy tính và điện thoại**, thông báo trước về tín hiệu được ghi, thời hạn lưu và việc tự làm bài. Chỉ ghi từ lúc bắt đầu lượt `TEST` đến khi nộp hoặc hết giờ. Không bắt buộc toàn màn hình. Khi tự luyện, đọc tài liệu hoặc xem kết quả thì không ghi.

| Tín hiệu thực nhận | Giáo viên thấy gì? |
|---|---|
| Trang ẩn rồi hiện lại sau 12 giây, kèm mất và lấy lại tiêu điểm | Một lần ẩn, khoảng 12 giây. Các mốc tiêu điểm vẫn hiện riêng trong lịch sử. |
| Chỉ mất tiêu điểm, trang vẫn hiện | Ghi chú mất tiêu điểm, không cộng lần ẩn. Không quy kết học viên mở ứng dụng khác. |
| Thoát toàn màn hình sau khi đã bật | Một mốc thoát. Nếu trình duyệt không hỗ trợ thì ghi “Không hỗ trợ”. |
| Hai tín hiệu ẩn liên tiếp trước khi hiện lại | Gộp trong cùng khoảng ẩn. Sự kiện gửi lại vì mất mạng chỉ tính một lần. |
| Có mốc ẩn nhưng thiếu mốc trở về | Hiện “Chưa rõ thời lượng”. Tổng thời gian chỉ cộng các khoảng đủ mốc. Đồng bộ muộn không mở lại bài đã nộp. |

Chỉ giáo viên phụ trách xem chi tiết, thêm ghi chú riêng, đánh dấu đã xem và quyết định có cần trao đổi với học viên. **Không tự kết luận gian lận.** Checkpoint không tham gia chấm điểm, tính EXP, đánh giá năng lực hay cung cấp ngữ cảnh cho AI.

Không thu ảnh màn hình, camera, phím gõ, clipboard, tên ứng dụng hoặc địa chỉ tab khác. Trung tâm chốt thời hạn lưu trước thí điểm. Xóa lịch sử Checkpoint đến hạn độc lập với bài nộp.

## 6. Tự học và báo cáo

- **Từ vựng (3.1).** Từ bài đã duyệt, tạo bộ thẻ theo thứ tự Kana → Kanji → Hán–Việt → Nghĩa Việt. Từ chỉ có Kana để trống hai phần không áp dụng.
- **Ôn cách quãng (SRS, 3.2).** Ôn ngay sau bài và ôn theo hàng đợi ngày dùng chung lịch SM-2 cho từng cặp học viên và thẻ. An vừa ôn thẻ trong Bài 1 thì hàng đợi ngày phản ánh lịch mới. Lịch của bạn khác vẫn giữ nguyên.
- **Kanji (3.3).** Hiển thị âm Hán–Việt, chữ và cách đọc On/Kun, thứ tự nét, từ ghép. Bài luyện gồm chữ dễ nhầm, ba nhóm động từ và nhận diện trợ từ.
- **Báo cáo (3.4).** Giáo viên xem số liệu gốc theo lớp, học viên hoặc kỹ năng và giao ôn thủ công ngay cả khi tắt AI. Tách kết quả bài ôn khỏi bài gốc.

**Ví dụ tính báo cáo.** Cô Mai giao bài cho 10 học viên. Có 7 người nộp đúng hạn, 1 người nộp muộn và 2 người chưa nộp. Mỗi bài có 3 câu trợ từ. Cả 8 bài nộp đều đã chấm.

| Chỉ số | Cách tính | Kết quả |
|---|---|---|
| Tỷ lệ nộp đúng hạn | Số người đúng hạn chia cho tổng số người được giao | 7/10 = 70% |
| Tỷ lệ đúng phần trợ từ nếu có 18 câu đúng | Số câu đúng chia cho số câu đã chấm của kỹ năng chính, gồm câu bỏ trống trong bài đã nộp | 18/24 = 75% |
| Tỷ lệ đúng phần Kanji nếu đề không có câu Kanji | Mẫu số bằng 0 | Chưa có dữ liệu |

Hai người chưa nộp vẫn có mặt trong danh sách được giao. Không tính bài chưa nộp hoặc chưa chấm thành câu sai. Câu bỏ trống trong bài đã nộp tính sai.

## 7. Quyền sử dụng AI

| Chức năng | Được làm | Giới hạn | Sprint |
|---|---|---|---|
| AI Lesson Generator | Tạo nháp bài theo nguồn giáo viên chọn | Đánh dấu chỗ thiếu căn cứ, chờ giáo viên sửa và duyệt. | 2.5 |
| AI Quiz Generator | Tạo nháp câu hỏi, đáp án và lời giải từ bài đã duyệt | Không tự duyệt hoặc giao đề. | 2.5 |
| AI Learning Analytics | Diễn giải số liệu đã chấm và chỉ ra câu liên quan | Nêu rõ khi thiếu mẫu. Không tự sửa điểm hoặc đọc dữ liệu lớp khác. | 4.1 |
| AI Practice Generator | Đề xuất bài ôn theo kỹ năng còn yếu | Giáo viên chọn người nhận và duyệt trước khi giao. | 4.2 |
| AI Copilot | Giải thích khi học, gợi ý theo tiến độ cá nhân | Khi kiểm tra chỉ dùng gợi ý được duyệt theo chính sách bên dưới. | 4.3 |

Trong lúc kiểm tra, gợi ý mặc định tắt. Chỉ hiện nút khi giáo viên cho phép và đã duyệt gợi ý. Áp dụng giới hạn theo lượt làm, kể cả khi học viên mở chatbot bằng lối khác. Không đưa đáp án hoặc lời giải vào ngữ cảnh. Ghi số lần mở gợi ý riêng cho giáo viên, tách khỏi Checkpoint. Trước Sprint 4.3, ẩn chức năng này.

## 8. Điểm rèn luyện và mở rộng

**Sprint 4.4.** Mỗi ải Dungeon 2D gắn một bài học, có 5–10 câu, 3 tim. Mỗi câu sai mất một tim. Hết tim thì ôn lại. Học viên chủ động chuyển câu. EXP phản ánh hoạt động luyện tập và hiển thị riêng với điểm Quiz.

| Hoạt động | Thưởng | Giới hạn cho mỗi học viên |
|---|---|---|
| Nộp bài đúng hạn | +50 EXP | Một lần cho mỗi bài được giao |
| Hoàn thành phiên ôn ngày | +20 EXP | Một lần mỗi ngày theo múi giờ đã cấu hình |
| Vượt ải lần đầu | +30 EXP | Một lần mỗi ải |

Hoàn thành cả ba hoạt động lần đầu được 100 EXP. Gửi lại cùng kết quả, kể cả đồng thời từ hai thiết bị, không làm tăng tổng. Nếu cập nhật thất bại, điểm và tiến độ không được lệch nhau.

**Phase 5.** Web và Desktop dùng chung tiến độ và chính sách Checkpoint (5.1). Giữ lịch sử từng cấp khi mở N4–N3, chỉ ôn cấp thấp hơn khi người học chủ động chọn và tách Đề luyện JLPT thành mục riêng (5.2). Nhóm xác nhận với trung tâm trước khi triển khai thu phí (5.3).

## 9. Quyết định còn mở

| Trước mốc | Câu hỏi cần chốt |
|---|---|
| Giao bài thật | Có cho làm lại không? Nếu có nhiều lượt, dùng lượt nào để tính báo cáo và điểm cuối? |
| Thí điểm tại trung tâm | Ai thiết lập quản trị viên đầu tiên? Khi khóa giáo viên, ai tiếp quản các lớp đang hoạt động? Trung tâm lưu Checkpoint bao lâu? |
| Dùng AI có tính phí | Hạn mức mỗi lớp hoặc người tự học là bao nhiêu? Ai được thay đổi hạn mức? |

Các câu hỏi trên chưa có đáp án trong Master Plan. Khi nhóm quyết định, cập nhật quy tắc và ví dụ nghiệm thu tương ứng.
