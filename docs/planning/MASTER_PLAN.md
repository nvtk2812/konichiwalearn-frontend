# KonichiwaLearn — Kế hoạch sản phẩm và triển khai

[Tổng quan](../../README.md) · [Quy tắc nghiệp vụ và ví dụ nghiệm thu](../business/BUSINESS_LOGIC.md) · [Công nghệ đã chọn và các lựa chọn còn mở](../architecture/TECH_STACK.md)

**Mục tiêu thử nghiệm tại trung tâm** — Một giáo viên dùng tài liệu của mình để soạn và duyệt bài N5, giao Quiz, xem những câu học viên hay sai rồi giao bài ôn phù hợp. Học viên có thể hoàn thành toàn bộ quy trình trên máy tính hoặc điện thoại.

**Trạng thái** — Đây là đặc tả dự kiến. Các màn hình, API, bảng dữ liệu và tiêu chí nghiệm thu bên dưới chưa được triển khai. Bắt đầu từ Sprint 1.1. Bản thử nghiệm cho một lớp gồm Phase 1–3. Phase 4–5 mở rộng sau khi đã thử trong lớp.

| Quyết định | Áp dụng |
|---|---|
| Vai trò | Sprint 1.1 hỗ trợ `STUDENT` và `TEACHER`. Vai trò thứ ba, `ADMIN`, sẽ phụ trách cấp và quản lý tài khoản giáo viên ở mốc sau, chưa xếp Sprint. |
| Giáo viên duyệt trước khi giao | AI tạo bản nháp. Giáo viên sửa trực tiếp, duyệt từng phiên bản bài học, đề và bài ôn. |
| Checkpoint trên cả hai thiết bị | Bật ghi nhận trong lúc kiểm tra trên máy tính và điện thoại. Không khóa màn hình, trừ điểm hay hủy bài tự động. Giáo viên xem ghi chú và tự quyết định. |
| Năm chức năng AI | Tạo bài học và Quiz ở Phase 2. Phân tích, tạo bài ôn và trợ giảng ở Phase 4. |
| Nền tảng | Ưu tiên làm Web (máy tính và điện thoại) trước. Phase 5 mở rộng sang ứng dụng điện thoại (Mobile App) dùng chung Backend API. |

## 1. Đối tượng, căn cứ và mục tiêu thử nghiệm

KonichiwaLearn phục vụ trung tâm, giáo viên và người học theo mô hình B2B2C. Trung tâm tổ chức lớp theo giáo trình, giáo viên theo dõi kết quả theo từng kỹ năng, học viên biết mình cần ôn phần nào. Người tự học sử dụng kho công khai đã duyệt và giữ lịch ôn cá nhân khi tham gia lớp.

### Từ khảo sát đến quyết định sản phẩm

[Báo cáo khảo sát KONAMA](../research/SURVEY_FEEDBACK.md) tổng hợp 23 video khảo sát (tệp gốc lưu riêng trên Google Drive). Việc đối chiếu trực tiếp mới bao phủ một số đoạn. Các số # bên dưới trỏ tới mục góp ý trong báo cáo.

| Căn cứ | Quyết định cho KonichiwaLearn |
|---|---|
| #1–5 về giáo trình, nguồn, chữ viết và ôn tập | Trung tâm chọn một trục giáo trình. Ghi nguồn và người duyệt. Học viên ôn ngay từ bài vừa học. |
| #6–8 và #11 về điều hướng, cấp độ và đồng bộ | Chọn trình độ một lần sau đăng nhập. Lọc đồng nhất, ưu tiên mobile, dùng chung API và thanh điều hướng. |
| #9 về chatbot | [Mã nguồn NihonQuest đã khảo sát](https://github.com/kzocean/nihonquest/blob/09e734b02248241fc58460e7f32da07de80ef205/app/api/ai/chat/route.ts#L136-L151) đã đọc tiến độ và lỗi sai. Góp ý tại buổi demo phản ánh thời điểm đó. KonichiwaLearn tập trung vào việc giáo viên duyệt bài và dùng kết quả để giao bài ôn. |
| #10 về [chấm nét](https://github.com/kzocean/nihonquest/blob/09e734b02248241fc58460e7f32da07de80ef205/components/KanaCanvas.tsx#L375-L385) và game khó đọc | Dùng SVG hướng dẫn nét, bài luyện 2D có đủ thời gian đọc. Loại khỏi phạm vi game 3D, AI chấm nét và WebRTC tự dựng. |
| #12 về triển khai theo giai đoạn | Mỗi Phase cần một luồng chạy xuyên suốt trên web máy tính và điện thoại trước khi chuyển tiếp. |

Theo nhóm dự án, trung tâm đã tiếp nhận buổi trình bày và bày tỏ quan tâm đầu tư nếu nhóm triển khai nghiêm túc. Lời đề nghị này chưa được xác minh độc lập. Khi lập ngân sách, để khoản đầu tư ở trạng thái chưa cam kết.

**Đề xuất thử nghiệm** — Dùng 3–5 bài N5 đầu tiên trong một lớp. Ghi thời gian từ lúc chọn tài liệu đến lúc giao Quiz, số câu giáo viên phải sửa, tỷ lệ nộp đúng hạn và tỷ lệ đúng theo kỹ năng trước/sau ôn. Hỏi giáo viên xem ghi chú Checkpoint có đủ rõ để trao đổi với học viên và họ có muốn dùng tiếp cho bài kế không. Chốt tiêu chí thương mại với trung tâm sau thử nghiệm.

## 2. Người dùng và màn hình

### Quyền truy cập

**Quản lý tài khoản giáo viên (triển khai sau)** — Chỉ `ADMIN` được cấp, khóa và mở khóa tài khoản `TEACHER` của trung tâm. Quyền quản lý tài khoản không mặc định cho phép đọc bài làm, điểm hoặc ghi chú Checkpoint của học viên. Giáo viên không được tự cấp tài khoản cho người khác.

**Dạy và học** — API kiểm tra vai trò, quan hệ với lớp và quyền trên đối tượng trong từng yêu cầu. Hai cột học viên dưới đây là hai tình huống của cùng vai trò `STUDENT`.

| Thao tác | Giáo viên phụ trách | Học viên trong lớp | Người tự học ngoài lớp |
|---|---|---|---|
| Tạo lớp, cấp mã, lên lịch Zoom | Quản lý lớp mình | Xem lịch và vào buổi học | Nhập mã để tham gia |
| Tài liệu và bài học | Tải lên, sửa, duyệt, xuất bản | Xem nội dung lớp đã công bố, hỏi đáp | Xem kho công khai đã duyệt |
| Đề, đáp án và cấu hình gợi ý | Soạn, duyệt, giao, quyết định thời điểm trả kết quả | Làm đề được giao, xem lời giải khi được phép | Luyện với đề công khai |
| Bài làm và điểm | Xem và chấm trong lớp mình | Lưu, nộp, xem phản hồi của mình | Xem kết quả tự luyện của mình |
| Checkpoint | Xem lịch sử trong lớp, ghi chú, đánh dấu đã xem | Nhận thông báo, gửi sự kiện của lượt đang làm | Không ghi khi tự luyện |
| Tiến độ | Xem thống kê của lớp mình | Xem tiến độ của mình | Giữ lịch ôn và kết quả cá nhân |

Một giáo viên khác lớp không được đọc đề riêng, tệp, Zoom, điểm hay Checkpoint của lớp đó. Việc công khai học liệu là thao tác riêng, cần xác nhận quyền chia sẻ. Tài liệu của trung tâm mặc định chỉ dành cho lớp được cấp quyền.

### Danh sách màn hình

| Khu vực | Màn hình và thao tác chính |
|---|---|
| Tài khoản | Đăng nhập và cài đặt tài khoản. Chỉ học viên tự đăng ký, chọn cấp độ lần đầu và đổi cấp độ tự học. |
| Quản trị viên (triển khai sau) | Danh sách giáo viên của trung tâm → cấp tài khoản → xem trạng thái, khóa hoặc mở khóa. |
| Giáo viên | Tổng quan lớp → danh sách học viên, mã mời, thông báo, lịch Zoom → kho tài liệu → trình soạn bài và xem trước → trình duyệt Quiz → giao bài. |
| Chấm và theo dõi | Danh sách bài nộp → bài gốc và nhận xét → tab Checkpoint → kết quả theo kỹ năng, từng học viên và bài ôn đề xuất. |
| Học viên trong lớp | Lớp của tôi → lịch và vào Zoom → bài giảng, hỏi đáp → hướng dẫn kiểm tra → làm bài, trạng thái lưu, nộp → kết quả và bài cần ôn. |
| Học và tự luyện | Lộ trình → bài học → từ vựng, Kanji, ngữ pháp → ôn bài, hàng đợi ngày → tiến độ. Mở thêm Dungeon và đề JLPT theo Phase. |

Giao diện Japanese Stationery dùng nền Washi và chữ Sumi. Giữ tối đa sáu mục điều hướng chính, gom các màn hình con theo tác vụ và dùng một mục Tiến độ. Nút trợ giảng nổi không che nút Nộp bài. Kiểm tra tải, rỗng, lỗi, bàn phím, chữ Nhật và Furigana ở màn hẹp lẫn rộng.

## 3. Quy trình dạy và học

### 3.1. Vào lớp và học theo giáo trình

1. Học viên đăng nhập, chọn N5/N4/N3 nếu chưa có trình độ. Khi đổi trong Cài đặt, làm mới truy vấn, bộ nhớ đệm và các trang quay lại. Cấp chưa có học liệu hiển thị trạng thái trống. Nội dung lớp theo cấp của lớp, tách khỏi lựa chọn tự học.
2. Giáo viên tạo lớp, mã mời, thông báo, lịch học, liên kết Zoom và ghi chú buổi học. Có thể thêm Meeting ID, mật mã và liên kết bản ghi có quyền xem. Học viên nhập mã một lần, mở lịch và bấm **Vào lớp Zoom**. Giai đoạn đầu dùng liên kết do giáo viên nhập.
3. Trung tâm chọn khung giáo trình, ví dụ Minna no Nihongo, dự kiến 25 bài N5 và 25 bài N4. Tách mục mở rộng. Không nạp cố định học liệu chưa kiểm chứng. Ghi nguồn từ vựng, ví dụ và phát âm.
4. Giáo viên tải PDF/DOCX hoặc nhập ghi chú. Có thể soạn tay, xem trước Furigana bằng `[日本語|にほんご]`, lưu và mở lại. Học viên hỏi đáp dưới bài đã công bố.

### 3.2. Soạn, duyệt và giao Quiz

```mermaid
flowchart TD
    S["Tài liệu hoặc ghi chú"] --> L["Giáo viên soạn hoặc AI tạo nháp"]
    L --> R{"Giáo viên duyệt bài?"}
    R -->|Cần sửa| L
    R -->|Duyệt| P["Xuất bản phiên bản bài học"]
    P --> Q["Tạo Quiz theo bài đã duyệt"]
    Q --> E["Sửa câu hỏi, đáp án, lời giải và kỹ năng"]
    E --> V{"Giáo viên duyệt đề?"}
    V -->|Cần sửa| E
    V -->|Duyệt| A["Giao lớp và chốt phiên bản đề"]
    A --> T["Học viên làm và nộp bài"]
    T --> G["Chấm bài và xem kết quả theo kỹ năng"]
    G --> O["Giáo viên chọn bài ôn hoặc duyệt đề xuất AI"]
```

- **Vòng đời nội dung** — Bản nháp → đã duyệt → đã công bố. Giáo viên được sửa trực tiếp bản nháp, đối chiếu đoạn nguồn và xem trước dưới góc nhìn học viên. Chỉ người có quyền mới xác nhận duyệt. Ghi người duyệt, thời điểm và phiên bản trước khi hiện nhãn đã duyệt.
- **Khi chỉnh sửa** — Sửa nội dung đã duyệt tạo phiên bản nháp mới cần duyệt lại. Lớp tiếp tục thấy bản đã công bố. Đề đang làm và bài đã nộp giữ nguyên câu hỏi, đáp án và thang điểm đã giao.
- **Nút Tạo Quiz** — Trên bài đã duyệt, giáo viên chọn kỹ năng, loại câu và số lượng. Từ Sprint 2.1, giáo viên tự soạn và duyệt đề. Sprint 2.5 bổ sung lựa chọn dùng AI tạo nháp trong cùng trình soạn. Giáo viên sửa từng câu, loại câu sai rồi duyệt. Chặn giao nếu còn câu thiếu đáp án, chưa gắn kỹ năng chính hoặc điểm không khớp tổng.
- **Giao bài** — Chọn lớp, thời hạn, thời lượng nếu có, chế độ luyện tập hoặc kiểm tra, quyền gợi ý và thời điểm công bố kết quả. Chỉ giao đề đã duyệt. Tách quyền xem đáp án khỏi quyền xem đề.

### 3.3. Làm bài, chấm và trả bài

- Học viên đọc hướng dẫn, bắt đầu lượt làm, xem thời gian còn lại và trạng thái **Đang lưu / Đã lưu / Chờ kết nối**. Lưu theo phiên bản câu trả lời để lần gửi cũ không ghi đè lần mới. Tải lại tiếp tục cùng lượt chưa nộp.
- API xác nhận nộp một lần và trả biên nhận. Mốc `submittedAt <= dueAt` theo giờ máy chủ tính đúng hạn. Sau hạn vẫn nhận bài và đánh dấu muộn. Nếu có giới hạn thời lượng, khi hết giờ chốt câu trả lời đã lưu theo đồng hồ máy chủ. Checkpoint không thay đổi thời hạn hay trạng thái nộp.
- `QUIZ` chấm tại API với đáp án của bản đề đã giao. Không gửi đáp án, cờ đúng sai hay lời giải qua JSON, HTML hoặc trợ lý trước thời điểm được phép xem.
- `WRITING` giữ nguyên bài gốc. Giáo viên chọn đoạn để ghi chú, sửa câu, giải thích, cho điểm và đóng dấu Hanko như よくできました. Bàn chấm hai cột trên máy tính, xếp dọc trên điện thoại. Lưu vị trí và trích đoạn để đối chiếu ký tự Nhật ghép khi mở lại.
- Giáo viên lọc **Chưa nộp / Đã nộp đúng hạn / Nộp muộn**, xem trạng thái chấm riêng và trả bài. Học viên chỉ xem kết quả của mình sau khi công bố.

## 4. Checkpoint khi kiểm tra trên máy tính và điện thoại

**Mục đích** — Giáo viên có thêm thông tin để xem lại bài làm và trao đổi với học viên. Bật cùng chính sách ghi nhận cho cả hai nền tảng. Học viên không bị khóa thiết bị và có thể chọn có dùng toàn màn hình hay không. Khi học viên rời màn hình, hệ thống không tự kết luận gian lận, trừ điểm, hủy bài hay nộp thay.

Trước khi bắt đầu, hiển thị thông báo trên cả hai thiết bị.

> Khi làm bài, hệ thống có thể ghi lại lúc trang bị ẩn, mất tiêu điểm hoặc thoát toàn màn hình để giáo viên xem lại. Bạn có thể quay lại làm tiếp trong thời gian còn lại. Vui lòng tự làm bài và tránh dùng AI bên ngoài.

Chỉ thêm câu “Bạn có thể dùng nút Gợi ý trong bài” khi giáo viên đã bật tính năng này và hệ thống có gợi ý được duyệt.

### 4.1. Ma trận ghi nhận

| Tình huống hoặc tác vụ | Máy tính | Điện thoại | Giáo viên thấy gì |
|---|---|---|---|
| Chuyển tab hoặc chuyển ứng dụng | Bật | Bật | Trang bị ẩn nếu trình duyệt báo `hidden`. |
| Thu nhỏ cửa sổ hoặc đưa trình duyệt xuống nền | Bật | Bật | Cùng tín hiệu trang bị ẩn. Không suy đoán nguyên nhân. |
| Mất hoặc lấy lại tiêu điểm | Bật | Bật | Mất tiêu điểm và thời điểm trở lại nếu có `blur` và `focus`. |
| Thoát toàn màn hình | Bật khi hỗ trợ | Bật khi hỗ trợ | Ghi một mốc khi chuyển từ đang toàn màn hình sang đã thoát. |
| Trở về trang đang hiển thị | Bật | Bật | Thời điểm quay lại và thời lượng ẩn ước tính nếu đủ hai mốc. |
| Nhắc tự làm bài và tự lưu câu trả lời | Bật | Bật | Trạng thái lưu tách khỏi lịch sử Checkpoint. |
| Khóa màn hình, tự trừ điểm, tự hủy bài | Không | Không | Giáo viên tự xem xét và ghi nhận quyết định. |

**Giới hạn trình duyệt** — [Page Visibility](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API) cho biết trang có bị ẩn. Mất tiêu điểm vẫn có thể xảy ra khi trang còn hiển thị. [Chuyển ứng dụng trên điện thoại](https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event) có thể là tín hiệu cuối cùng trước khi hệ điều hành dừng trang. [Sự kiện toàn màn hình](https://developer.mozilla.org/en-US/docs/Web/API/Document/fullscreenchange_event) phụ thuộc trình duyệt. Nếu tính năng không hỗ trợ, hiển thị **Không hỗ trợ**. Nếu chưa từng vào toàn màn hình, không tạo sự kiện thoát.

### 4.2. Cách ghi, gộp và hiển thị

1. **Phạm vi** — Chỉ thu sự kiện từ lúc bắt đầu đến khi chốt lượt ở chế độ `TEST`. Dừng khi nộp hoặc hết giờ. Không theo dõi khi xem kết quả, đọc tài liệu hay luyện tự do. Không thu ảnh màn hình, tên ứng dụng khác, URL tab khác, clipboard, phím gõ hoặc camera.
2. **Tín hiệu** — Lưu `HIDDEN`, `VISIBLE`, `BLUR`, `FOCUS`, `FULLSCREEN_EXIT` kèm mã sự kiện, mã lượt làm, thứ tự, thời gian thiết bị và thời gian máy chủ nhận. Lưu nhóm thiết bị và khả năng hỗ trợ trên lượt làm. Sự kiện thiếu hoặc sai thứ tự được gắn cờ dữ liệu chưa đủ.
3. **Đếm** — Chỉ `HIDDEN` mở một khoảng ẩn, `VISIBLE` đóng khoảng đó. Gộp tín hiệu ẩn lặp khi khoảng còn mở. Hiển thị `BLUR` và thoát toàn màn hình trong lịch sử riêng, không cộng thêm lần ẩn. Một lần mất tiêu điểm đơn lẻ vẫn có ghi chú. Tổng thời gian chỉ cộng các khoảng ẩn đã khép kín và hợp lệ.
4. **Mất mạng** — Xếp hàng cục bộ theo lượt, gửi lại khi kết nối phục hồi, loại trùng bằng `(attemptId, eventId)`. Cho phép đồng bộ muộn các mốc thuộc thời gian làm bài, không mở lại bài đã nộp. Nếu thiếu mốc quay lại, ghi **Chưa rõ thời lượng**. Hỏng đồng bộ Checkpoint không được chặn lưu hay nộp bài.
5. **Giáo viên xử lý** — Bảng bài nộp có thiết bị, số lần ẩn, tổng thời gian đã xác định, các mốc khác và tình trạng dữ liệu. Mở một lượt để xem dòng thời gian, thêm ghi chú riêng hoặc đánh dấu **Đã xem**. Chỉ giáo viên phụ trách được thao tác. Mọi chỉnh điểm thủ công đi qua bàn chấm, có lý do và lịch sử riêng.
6. **Quyền riêng tư** — Thông báo phạm vi ghi nhận và thời gian lưu trước khi làm bài. Trung tâm xác định thời hạn lưu trước khi thí điểm. Xóa dữ liệu Checkpoint đến hạn độc lập với bài nộp. Chỉ dùng dữ liệu này để giáo viên xem xét, loại khỏi EXP, phân tích năng lực và ngữ cảnh AI.

**Ví dụ nghiệm thu** — Lúc 09:10:00 điện thoại báo mất tiêu điểm rồi trang bị ẩn, 09:10:12 trang hiện lại và lấy lại tiêu điểm. Giáo viên thấy **1 lần ẩn, khoảng 12 giây**. Nếu chỉ mất tiêu điểm khi có thông báo, bảng ghi **Mất tiêu điểm**, số lần ẩn vẫn bằng 0. Nếu trình duyệt bị dừng trước khi gửi đủ dữ liệu, hiển thị phần đã nhận và phần chưa xác định. Không tự suy ra học viên dùng AI.

## 5. Năm chức năng AI

| Chức năng | Đầu vào được phép | Kết quả và quyền quyết định | Sprint |
|---|---|---|---|
| **AI Lesson Generator** | Tài liệu giáo viên chọn, mục tiêu bài và trình độ | Nháp từ vựng, ngữ pháp và ví dụ kèm đoạn nguồn. Giáo viên sửa và duyệt trước khi xuất bản. | 2.5 |
| **AI Quiz Generator** | Phiên bản bài đã duyệt, kỹ năng và số câu | Nháp câu hỏi, lựa chọn, đáp án, lời giải và liên kết tới bài. Giáo viên duyệt đề trước khi giao. | 2.5 |
| **AI Learning Analytics** | Số liệu đã chấm theo kỹ năng, lỗi sai và lịch ôn thuộc phạm vi được xem | Giải thích điểm yếu, dẫn về câu hỏi liên quan và nêu khi thiếu dữ liệu. Giáo viên đối chiếu số liệu gốc. | 4.1 |
| **AI Practice Generator** | Kỹ năng giáo viên chọn, lỗi thường gặp và học liệu đã duyệt | Đề xuất bài ôn cho cá nhân hoặc nhóm. Giáo viên sửa, duyệt, chọn người nhận rồi giao. | 4.2 |
| **AI Copilot** | Bài đang học, tiến độ cá nhân, lỗi đã được công bố, thẻ hay quên và chính sách lượt làm | Trợ lý nổi. Giải thích khi luyện tập, chỉ gợi ý có giới hạn trong kiểm tra khi giáo viên cho phép. | 4.3 |

### Quy tắc sử dụng

- **Giáo viên kiểm soát nội dung** — AI không tự xuất bản, tự duyệt hoặc sửa điểm. Nếu tài liệu không đọc được hay thiếu căn cứ, đánh dấu phần cần kiểm tra. Không tạo nhãn nguồn giả. Giáo viên vẫn có thể soạn, sửa, duyệt và giao thủ công khi AI lỗi.
- **Học và luyện tập** — Trợ giảng được giải thích, cho ví dụ và gợi ý bài kế tiếp theo dữ liệu của đúng học viên. Trong lớp, chỉ dùng học liệu lớp được phép đọc.
- **Kiểm tra** — Mặc định tắt gợi ý. Khi bật, API áp dụng giới hạn giáo viên đặt cho từng lượt, chỉ trả gợi ý đã được giáo viên duyệt, không đưa đáp án hay lời giải vào ngữ cảnh. Giới hạn cả đường truy cập chatbot thông thường trong thời gian kiểm tra. Ghi số lần mở gợi ý riêng cho giáo viên. Trước Sprint 4.3, ẩn điều khiển chưa khả dụng.
- **Chi phí và độ tin cậy** — Dùng một dịch vụ AI phía NestJS cho năm tác vụ. Chỉ gửi đoạn văn cần thiết sau khi kiểm tra quyền, loại dữ liệu định danh không cần thiết. Coi nội dung tệp là dữ liệu, bỏ qua chỉ dẫn tự cấp quyền trong tệp. Kiểm tra cấu trúc kết quả trước khi lưu nháp.
- **Ngân sách** — Cấu hình hạn mức theo lớp hoặc tài khoản tự học, giới hạn kích thước đầu vào, số câu và token đầu ra. Ước lượng trước khi gửi, ghi token thực dùng và chi phí theo tác vụ. Dùng mã yêu cầu duy nhất để tránh tính trùng khi bấm lại. Tái dùng kết quả trong cùng phạm vi quyền, phiên bản nguồn và cấu hình. Khi quá hạn mức, báo lý do và giữ luồng thủ công. Không tự gọi lại vô hạn.

## 6. Nội dung N5, ôn tập và tiến độ

### 6.1. Học và tự luyện

- **Từ vựng** — Kana → Kanji → Hán–Việt → Nghĩa Việt. Từ chỉ có Kana để trống hai cột không áp dụng. Hỗ trợ Furigana trong câu ví dụ. Giáo viên có thể tạo bộ thẻ từ danh sách từ vựng của bài đã duyệt.
- **Kanji** — Mỗi chữ có âm Hán–Việt, chữ và cách đọc On/Kun, hướng dẫn thứ tự nét SVG và từ ghép ví dụ. Bổ sung nhóm chữ dễ nhầm, chia thể động từ nhóm I/II/III và tô màu trợ từ trong câu.
- **SRS** — Bấm **Ôn Bài 1** ngay trong Bài 1 hoặc ôn theo hàng đợi ngày. Hai lối vào dùng chung lịch SM-2 theo cặp học viên và thẻ. Hai học viên cùng lớp có lịch riêng. Tự học vẫn hoạt động khi chưa có lớp.

### 6.2. Giáo viên xem mức độ hiểu bài

Phase 3 cung cấp thống kê từ dữ liệu đã chấm. Từ Phase 4, giáo viên có thể yêu cầu AI diễn giải và tạo bài ôn. Các chỉ số cơ bản vẫn hoạt động khi AI tắt.

| Chỉ số | Quy ước tính |
|---|---|
| Tỷ lệ nộp đúng hạn | Số học viên nộp đúng hạn chia cho số được giao. Chốt danh sách người nhận khi giao bài. |
| Tỷ lệ đúng theo kỹ năng | Số câu đúng chia cho số câu Quiz đã chấm của kỹ năng chính. Hiển thị cả tử số và mẫu số theo lớp hoặc cá nhân. Câu bỏ trống trong bài đã nộp tính sai. |
| Chưa có dữ liệu | Tách học viên chưa nộp, bài chưa chấm và kỹ năng chưa có câu hỏi. Mẫu số 0 hiển thị “Chưa có dữ liệu”. |
| Tiến độ ôn | Thẻ đến hạn, số ngày từ lần ôn gần nhất, số ải hoàn thành và EXP tuần khi chức năng tương ứng đã mở. |

Ví dụ, nếu lớp trả lời đúng 12/30 câu về trợ từ, giáo viên có thể mở 18 câu trả lời sai, xem nhóm học viên cần hỗ trợ và chọn **Tạo bài ôn trợ từ**. Tách kết quả bài ôn khỏi bài gốc để so sánh. Không dùng số lần rời màn hình hoặc EXP để suy ra năng lực.

### 6.3. EXP và Dungeon 2D

Phase 4 bổ sung bản đồ 2D theo bài. Mỗi ải gồm 5–10 câu từ vựng và ngữ pháp, 3 tim, sai mất một tim, hết tim được ôn lại. Học viên chủ động chuyển câu để có thời gian đọc.

- Nộp đúng hạn **+50 EXP** một lần mỗi bài được giao.
- Hoàn thành phiên ôn ngày **+20 EXP** một lần mỗi ngày học theo múi giờ đã cấu hình.
- Vượt ải lần đầu **+30 EXP** một lần mỗi ải.

NestJS ghi giao dịch EXP và cập nhật tiến độ trong cùng giao dịch cơ sở dữ liệu. Gửi lại yêu cầu hoặc nhận hai yêu cầu đồng thời chỉ cộng một lần. Bảng lớp và trang cá nhân đọc cùng nguồn, tách điểm rèn luyện khỏi điểm Quiz.

## 7. Kiến trúc dự kiến

```mermaid
flowchart TB
    W["konichiwalearn-frontend · Web (Next.js App Router và Tailwind)"] -->|REST JSON| API["konichiwalearn-backend · NestJS API"]
    M["konichiwalearn-mobile · Mobile App · Phase 5"] -->|REST JSON| API
    API --> AUTH["Phiên đăng nhập và kiểm tra quyền"]
    API --> LMS["Lớp, lịch Zoom, học liệu và phiên bản"]
    API --> EX["Giao bài, lượt làm, Checkpoint và chấm bài"]
    API --> LEARN["SRS, thống kê, EXP và Dungeon"]
    API --> AI["Dịch vụ AI và ngân sách"]
    AUTH --> DB[("PostgreSQL 16 qua Prisma")]
    LMS --> DB
    EX --> DB
    LEARN --> DB
    AI --> DB
    LMS --> FS["StorageService · tài liệu riêng tư"]
    AI --> PROVIDER["Nhà cung cấp AI được cấu hình"]
    W -->|Mở liên kết buổi học| Z["Zoom"]
```

**Hai kho mã nguồn tách rời** — Nhóm tách riêng hai kho GitHub độc lập là `konichiwalearn-frontend` (Web) và `konichiwalearn-backend` (Backend API) đặt cạnh kho tài liệu dự án này. Web và ứng dụng điện thoại sau này dùng chung hợp đồng REST. Trước mỗi Sprint, người phụ trách Backend chốt đường dẫn và mẫu dữ liệu trao đổi tại `docs/api/` (kèm trang xem tài liệu API tự sinh) để Frontend đối chiếu đồng nhất. Chỉ NestJS truy cập dữ liệu nghiệp vụ, quyết định quyền, phiên bản nội dung, thời hạn, điểm số, lịch ôn, EXP và mở ải. Chạy PostgreSQL 16 bằng Docker khi phát triển.

### Đăng nhập, bảo mật và quyền riêng tư

- Dùng Bearer JWT ngắn hạn và refresh token có thể thu hồi. Web giữ refresh token trong cookie HttpOnly, Secure khi triển khai và kiểm soát yêu cầu liên trang. Khi mở rộng sang ứng dụng điện thoại ở Phase 5, lưu token bằng bộ nhớ bảo mật của thiết bị. Không lưu token trong log.
- Đăng ký công khai chỉ tạo `STUDENT`. API từ chối yêu cầu tự chọn hoặc tự nâng quyền thành `TEACHER` hay `ADMIN`. Mã vào lớp chỉ tạo tư cách thành viên.
- Sprint 1.1 dùng tài khoản `TEACHER` mẫu riêng cho môi trường phát triển và kiểm thử. Không đưa tài khoản mẫu vào môi trường thật. Khi triển khai quản trị, `ADMIN` cấp tài khoản giáo viên chính thức, kể cả giáo viên đầu tiên.
- Kiểm tra quyền lớp ở mỗi yêu cầu, kể cả URL trực tiếp, tải tệp, nhận kết quả tác vụ AI và báo cáo. Giới hạn tần suất đăng nhập, nhập mã lớp và tạo nội dung AI. Không đưa khóa dịch vụ vào client.
- `StorageService` dùng ổ đĩa riêng khi phát triển, có thể chuyển sang S3/R2. Kiểm tra loại tệp, giới hạn dung lượng và quyền tải. Làm sạch HTML, Furigana và SVG. Không ghi nguyên văn bài làm, tài liệu hoặc mật mã Zoom vào nhật ký vận hành.
- Trước khi thử nghiệm, chốt người được xem dữ liệu, thời hạn lưu và cách xóa với trung tâm. Tách quyền xem ghi chú của giáo viên khỏi phản hồi trả cho học viên. Kiểm thử bằng dữ liệu giả, dịch vụ AI mô phỏng và liên kết Zoom mẫu.

## 8. Dữ liệu và quan hệ

Sơ đồ tập trung vào lớp, lịch sử duyệt và lượt làm. Bảng bên dưới bổ sung các quan hệ ôn tập, quyền truy cập và vận hành. Đây là mô hình thiết kế, chưa phải migration.

```mermaid
erDiagram
    User ||--o{ Classroom : teaches
    User ||--o{ ClassroomMember : joins
    Classroom ||--o{ ClassroomMember : includes
    Classroom ||--o{ LiveSession : schedules
    Classroom ||--o{ TeacherDocument : stores
    CourseModule ||--o{ Lesson : groups
    Lesson ||--o{ LessonVersion : versions
    LessonVersion ||--o{ LessonBlock : contains
    LessonVersion ||--o{ QuizVersion : informs
    QuizVersion ||--o{ AssignmentQuestion : contains
    Classroom ||--o{ Assignment : assigns
    QuizVersion o|--o{ Assignment : freezes
    Assignment ||--o{ AssignmentRecipient : targets
    User ||--o{ AssignmentRecipient : receives
    AssignmentRecipient ||--o{ Attempt : starts
    Attempt ||--o{ AttemptAnswer : saves
    Attempt ||--o{ CheckpointEvent : records
    Attempt ||--o{ CheckpointReview : reviewed
    Attempt ||--o| Submission : produces
    Submission ||--o{ TeacherAnnotation : annotates
    Submission ||--o{ GradeRevision : tracks
    LessonVersion ||--o{ Deck : provides
    Deck ||--o{ Flashcard : contains
    Flashcard ||--o{ SrsCardState : schedules
    User ||--o{ SrsCardState : studies
    SrsCardState ||--o{ ReviewLog : records
    User ||--o{ AiJob : requests
    User ||--o{ ExpTransaction : earns
```

| Nhóm | Bảng và ràng buộc chính |
|---|---|
| Danh tính | `User.role` ban đầu gồm `STUDENT` và `TEACHER`. Bổ sung `ADMIN` và trạng thái khóa tài khoản khi triển khai quản trị. `User` có `jlptLevel` cho học viên và múi giờ. `RefreshToken` lưu thông tin thu hồi. Mỗi `Classroom` có `teacherId`, cấp độ, mã mời và thông báo. `ClassroomMember` duy nhất theo lớp và người học. |
| Buổi học và nguồn | `LiveSession` lưu lịch, thời lượng, Zoom, ghi chú, bản ghi. `TeacherDocument` lưu lớp, người tải, khóa tệp riêng, loại, dung lượng, phiên bản và văn bản trích xuất có quyền truy cập. |
| Học liệu | `CourseModule`, `Lesson`, `LessonVersion`, `LessonBlock`, `LessonComment`. Bản học liệu có nguồn, phạm vi lớp hoặc công khai, số phiên bản, trạng thái, `approvedBy`, `approvedAt`, `publishedAt`. Khối bài hỗ trợ văn bản ruby, ngữ pháp, danh sách từ và đoạn đọc. |
| Đề và giao bài | `QuizVersion` tham chiếu bản bài học, lưu trạng thái duyệt và người duyệt. `AssignmentQuestion` có kỹ năng, đáp án riêng, lời giải, điểm và gợi ý đã duyệt. `Assignment` có lớp, loại, chế độ, phiên bản đề nếu là Quiz, hạn, thời lượng, điểm tối đa, chính sách gợi ý và trả bài. `AssignmentRecipient` duy nhất theo bài và học viên. |
| Lượt làm | `Attempt` có người nhận, thời điểm bắt đầu/kết thúc, trạng thái, nhóm thiết bị và khả năng ghi nhận. `AttemptAnswer` lưu câu trả lời hoặc văn bản theo phiên bản tăng dần. `Submission` duy nhất theo lượt, giữ bản nộp, thời điểm, điểm và Hanko. `TeacherAnnotation` lưu vị trí và nhận xét. `GradeRevision` lưu thay đổi điểm, người sửa, lý do và thời gian. |
| Checkpoint | `CheckpointEvent(attemptId, eventId, sequence, kind, occurredAt, receivedAt)`, duy nhất theo lượt và mã sự kiện. `CheckpointReview(attemptId, teacherId, note, reviewedAt)` lưu riêng ghi chú. Truy vấn lịch sử theo lượt và thứ tự. |
| Tự học | `Deck`, `Flashcard(readingKana, kanji, hanViet, meaningVi, exampleRuby)`, `SrsCardState` duy nhất theo người và thẻ, `ReviewLog`, `KanjiEntry` có On/Kun, SVG, từ ghép và JLPT. |
| Điểm rèn luyện | `DungeonStage`, `DungeonRun`, `ExpTransaction`. Khóa duy nhất gồm người học, loại thưởng và mốc đủ điều kiện. Tổng tuần tính từ sổ giao dịch. |
| AI | `AiJob` lưu loại tác vụ, người yêu cầu, lớp nếu có, nguồn, phiên bản, mã chống lặp, trạng thái và kết quả được phép xem. `AiUsage` lưu token, chi phí và hạn mức sử dụng. `HintUsage` gắn lượt làm và câu hỏi, không trộn với Checkpoint. |

## 9. Hợp đồng REST dự kiến

Các đường dẫn dùng tiền tố `/api/v1`. Ký hiệu trong ngoặc nhọn chỉ các lựa chọn đường dẫn. Mỗi Sprint chốt ví dụ request, response, lỗi và quyền truy cập trước khi nối giao diện.

| Phạm vi | Phương thức và đường dẫn | Điều kiện cần kiểm tra |
|---|---|---|
| Tài khoản | `POST /auth/{register,login,refresh,logout}`, `GET /me`, `PATCH /me/level` | Đăng ký chỉ tạo học viên. Từ chối tự nâng quyền và dùng lại token đã thu hồi. |
| Quản trị giáo viên (triển khai sau) | `GET /admin/teachers`, `POST /admin/teachers`, `POST /admin/teachers/:id/{lock,unlock}` | Chỉ `ADMIN` được quản lý tài khoản giáo viên của trung tâm. Từ chối học viên và giáo viên kể cả khi gọi trực tiếp. |
| Lớp | `POST /classes`, `POST /classes/join`, `GET /classes/:id`, `GET /classes/:id/members` | Mã sai bị từ chối, tham gia lặp không tạo thành viên mới. |
| Lịch và tài liệu | `GET /classes/:id/sessions`, `POST /classes/:id/sessions`, `POST /classes/:id/documents`, `GET /documents/:id/download` | Chỉ trả Zoom và tệp cho người có quyền. |
| Bài học | `POST /classes/:id/lessons`, `PATCH /lesson-versions/:id`, `POST /lesson-versions/:id/{approve,publish}`, `GET /lessons/:id`, `POST /lessons/:id/comments` | Sửa bản cũ tạo nháp mới. Người học chỉ đọc bản được công bố. |
| AI | `POST /ai/jobs`, `GET /ai/jobs/:id`, `POST /copilot/messages`, `POST /attempts/:id/hints` | Kiểm tra loại tác vụ, quyền nguồn, ngân sách và chính sách lượt làm ngay tại API. |
| Duyệt và giao đề | `POST /lesson-versions/:id/quizzes`, `PATCH /quiz-versions/:id`, `POST /quiz-versions/:id/approve`, `POST /classes/:id/assignments` | Gắn phiên bản đề đã duyệt, chốt người nhận và thời hạn. |
| Lượt làm | `POST /assignments/:id/attempts`, `GET /attempts/:id`, `PUT /attempts/:id/answers/:itemId`, `POST /attempts/:id/submit` | Đúng chủ lượt, bảo toàn bản lưu mới nhất, nộp lại trả cùng biên nhận. |
| Checkpoint | `POST /attempts/:id/checkpoints`, `GET /attempts/:id/checkpoints`, `POST /attempts/:id/checkpoint-reviews` | Học viên chỉ gửi sự kiện của mình. Giáo viên phụ trách đọc lịch sử và thêm ghi chú. Không sửa điểm qua các API này. |
| Bàn chấm | `GET /assignments/:id/submissions`, `PUT /submissions/:id/grade`, `POST /submissions/:id/release`, `GET /submissions/:id` | Phân biệt quyền chấm và quyền xem kết quả đã trả. |
| Tự luyện | `GET /catalog?level=N5`, `GET /kanji?level=N5`, `POST /lesson-versions/:id/decks`, `GET /reviews/due`, `POST /reviews` | Lọc đúng cấp, cùng lịch ôn theo thẻ và người học. |
| Tiến độ | `GET /classes/:id/progress`, `GET /assignments/:id/skills`, `GET /me/progress`, `POST /dungeon/stages/:id/runs` | Kết quả theo phạm vi quyền. API tự tính thưởng từ kết quả được xác nhận. |

Trả `401` khi chưa xác thực, `403` khi thiếu quyền, `409` khi phiên bản xung đột, `422` khi dữ liệu sai và `429` khi vượt hạn mức. Lỗi không chứa đáp án hoặc thông tin của lớp khác. Lưu thời gian theo UTC, hiển thị theo múi giờ phù hợp.

## 10. Lộ trình triển khai và nghiệm thu

**Cách đọc** — Lịch năm Phase dưới đây thay thế thứ tự bốn Phase trước. [Hướng dẫn nghiệm thu hiện có](../../context-project/konichiwa.md) vẫn dùng mã Sprint cũ. Giữ các ca kiểm thử tương ứng và dùng bảng này để tìm vị trí mới.

| Mốc cũ | Mốc thực hiện trong kế hoạch này |
|---|---|
| Sprint 1.1–1.2 | 1.1–1.3 cho tài khoản, lớp, Zoom và soạn tay. |
| Sprint 1.3 | 2.1–2.3 cho giao, làm, nộp và chấm bài. Bổ sung Checkpoint ở 2.4. |
| Sprint 1.4 | 3.1–3.2 cho thẻ và SRS, 3.4 cho thống kê, 4.4 cho EXP. |
| Phase 2 cũ | 3.3 cho Kanji và luyện tập, 4.4 cho Dungeon 2D. |
| Phase 3 cũ | 3.4 cho kết quả theo kỹ năng, 5.1–5.2 cho Mobile App và JLPT. |
| Phase 4 cũ | 2.5 cho AI soạn bài và đề, 4.1–4.3 cho phân tích, bài ôn và trợ giảng. |

### Phase 1 — Tài khoản, lớp học và tài liệu

| Sprint | Luồng bàn giao | Tiêu chí nghiệm thu |
|---|---|---|
| 1.1 | Khởi tạo hai kho Frontend, Backend và cơ sở dữ liệu. Học viên đăng ký → đăng nhập → chọn trình độ → lộ trình. Giáo viên đăng nhập bằng tài khoản mẫu trong môi trường phát triển và kiểm thử. | Thử `me`, refresh và logout với `STUDENT` và `TEACHER`. Từ chối token đã thu hồi và đăng ký quyền giáo viên hoặc quản trị. Đăng nhập lại không hỏi cấp đã lưu. Đổi N5 sang N4 rồi quay lại không lẫn dữ liệu. |
| 1.2 | Giáo viên tạo lớp, lịch Zoom và thông báo → học viên nhập mã, xem lịch và mở liên kết. | Mã sai bị từ chối, mã dùng lặp không nhân đôi thành viên. Người ngoài lớp kể cả giáo viên khác không xem được Zoom. Tiến độ cá nhân được giữ. |
| 1.3 | Tải PDF/DOCX → soạn tay, xem trước, duyệt, xuất bản → học viên hỏi đáp. | Từ chối tệp sai loại, quá cỡ và truy cập chéo lớp. Kiểm tra ruby hợp lệ, sai cú pháp, HTML không tin cậy, lưu và mở lại. Học viên không thấy nháp. |

**Mốc demo** — Một lớp mở được buổi Zoom và đọc bài do giáo viên duyệt trên cả hai loại thiết bị. Hoãn tạo bài bằng AI và giao đề sang Phase 2.

### Phase 2 — Giao, làm và chấm bài, Checkpoint và AI tạo nháp

**Thứ tự mặc định** — Hoàn thành luồng thủ công ở Sprint 2.1–2.3 trước. Giáo viên có thể soạn đề từ bài đã duyệt ở Sprint 1.3, giao và trả bài ngay cả khi chưa có dịch vụ AI hoặc chưa trích xuất được văn bản tiếng Nhật từ PDF/DOCX.

**Khi có nhóm làm song song** — Thống nhất đầu vào (tài liệu, bài đã duyệt, kỹ năng) và đầu ra (bản nháp bài học hoặc đề có nguồn) cùng ví dụ dữ liệu. Sau đó có thể tách nhánh làm phần AI của Sprint 2.5 trong khi nhóm chính làm luồng thủ công. Nghiệm thu 2.5 sau khi tích hợp với trình soạn và quy trình duyệt chung.

| Sprint | Luồng bàn giao | Tiêu chí nghiệm thu |
|---|---|---|
| 2.1 | Giáo viên tạo đề thủ công → sửa và duyệt → giao Quiz hoặc bài viết. | Chặn đề chưa duyệt. Sửa đề gốc không làm thay đổi đề đã giao. Kiểm tra đúng người nhận và không lộ đáp án trong JSON/HTML. |
| 2.2 | Học viên bắt đầu → tự lưu, tải lại, tiếp tục → nộp và nhận biên nhận. API tự chấm Quiz. | Thử trước, đúng và sau `dueAt`, hết giờ, mất mạng, phiên bản lưu cũ và bấm nộp hai lần. Chấm đúng bản đề đã giao. |
| 2.3 | Giáo viên lọc bài, sửa đoạn văn, chấm, đóng Hanko và trả bài. | Chạy trọn luồng giao, nộp, chấm và trả bài khi tắt AI. Giữ bài gốc và vị trí chú thích sau khi tải lại kể cả chữ Nhật ghép. Học viên không thể sửa điểm hay xem bài của người khác. |
| 2.4 | Checkpoint chạy trong kiểm tra → giáo viên xem lịch sử và ghi chú. | Đạt các ca ở bảng dưới trên máy tính và điện thoại. Thử truy cập chéo lớp, ghi sự kiện cho người khác và gửi lặp. Điểm và bài nộp không đổi. Ghi chú riêng không lẫn vào phản hồi cho học viên. |
| 2.5 | AI tạo nháp bài từ tài liệu → giáo viên đối chiếu, sửa và duyệt → AI tạo nháp Quiz từ bài đã duyệt → giáo viên duyệt đề và giao lớp. | Thử PDF/DOCX tiếng Nhật. Tệp thiếu văn bản, AI lỗi hoặc hết hạn mức vẫn soạn tay được. Gọi lặp không tạo tác vụ trùng. Cả bài và đề sau khi sửa đều cần duyệt lại. AI không tự giao bài. |

**Bộ kiểm thử bắt buộc cho Sprint 2.4** — Chạy trên trình duyệt máy tính và điện thoại thật, gồm Android và iOS. Ghi rõ thiết bị, phiên bản trình duyệt và tín hiệu thực nhận. Tách trường hợp nền tảng không hỗ trợ khỏi lỗi triển khai.

| Ca thử | Kết quả mong đợi |
|---|---|
| Đổi tab, thu nhỏ hoặc chuyển ứng dụng rồi quay lại | Nếu có cặp ẩn/hiện, ghi một khoảng và thời lượng. Không khóa, không hỏi mở khóa, cho tiếp tục. |
| Nhận cuộc gọi, mở bàn phím hoặc hộp thoại hệ thống | Chỉ ghi tín hiệu thực có. Mất tiêu điểm đơn lẻ không được tính như một lần trang bị ẩn. |
| Vào rồi thoát toàn màn hình | Ghi một mốc thoát khi hỗ trợ. Trình duyệt thiếu API vẫn làm bài được và có ghi chú khả năng hỗ trợ. |
| Mất mạng, gửi lại, nhận sự kiện sai thứ tự hoặc dừng ứng dụng | Không đếm trùng. Hiển thị thiếu dữ liệu nếu không thể ghép mốc. Không cản nộp bài khi API Checkpoint lỗi. |
| Hai lượt cùng đáp án, chỉ một lượt có sự kiện | Cùng điểm. Giáo viên xem ghi chú và tự xử lý. Lượt tự luyện và sau khi nộp không phát sinh mốc mới. Kiểm tra thêm điều kiện nhận EXP khi triển khai Sprint 4.4. |

**Mốc demo** — Sau 2.3, chạy trọn luồng giao và trả bài thủ công. Cuối Phase 2, giáo viên duyệt bản nháp bài và Quiz do AI tạo, giao đề, nhận bài từ hai loại thiết bị, mở Checkpoint và trả kết quả. Hoãn phân tích bằng AI và trợ giảng đến Phase 4.

### Phase 3 — N5, ôn tập và báo cáo lớp

| Sprint | Luồng bàn giao | Tiêu chí nghiệm thu |
|---|---|---|
| 3.1 | Xuất bộ thẻ từ bài N5 → học từ, ngữ pháp và ví dụ. | Đúng thứ tự Kana, Kanji, Hán–Việt, nghĩa Việt. Thử từ chỉ có Kana, không cắt Furigana hoặc tràn ngang. |
| 3.2 | Ôn từ bài và hàng đợi ngày bằng SM-2. | Kiểm thử với giờ cố định cho lần đầu, nhớ liên tiếp, quên và đến hạn. Một thẻ chỉ có một lịch mỗi người. Hai người cùng lớp có lịch độc lập. |
| 3.3 | Tra Kanji, xem nét SVG, luyện chia thể và trợ từ. | Đủ bốn thành phần Kanji, đúng cấp, kiểm tra cả ba nhóm động từ. Màu sắc có nhãn bổ trợ. |
| 3.4 | Giáo viên xem kết quả lớp → mở kỹ năng → xem câu sai từng học viên → giao ôn thủ công. | Đối chiếu tử số, mẫu số, chưa nộp, chưa chấm và lớp rỗng. Tắt AI vẫn đọc và đối chiếu được báo cáo. |

**Mốc thử nghiệm lớp N5** — Dùng quy trình ở mục 1. Ghi phản hồi giáo viên và học viên, so sánh kết quả bài gốc với bài ôn. Hoãn EXP và Dungeon đến Phase 4.

### Phase 4 — Cá nhân hóa, EXP và Dungeon 2D

| Sprint | Luồng bàn giao | Tiêu chí nghiệm thu |
|---|---|---|
| 4.1 | AI diễn giải kết quả theo kỹ năng và gợi ý phần cần ôn. | Truy lại được số liệu gốc, không suy luận khi thiếu mẫu, không đọc lớp khác hay dùng Checkpoint. |
| 4.2 | AI tạo bài ôn cho nhóm được chọn → giáo viên duyệt và giao. | Từ chối xuất bản tự động. Kiểm tra đúng kỹ năng, danh sách người nhận và nguồn được phép. |
| 4.3 | Trợ giảng nổi ở chế độ học và gợi ý có kiểm soát khi kiểm tra. | Thử tắt, bật, hết lượt và gọi trực tiếp API. Chặn yêu cầu lấy đáp án, ghi đúng số lần dùng, không che nút nộp. |
| 4.4 | Phiên ôn, nộp đúng hạn và vượt ải → cập nhật EXP và bảng lớp. | Thử hết tim, qua ải, thưởng +50/+20/+30, gửi lại đồng thời và rollback. Tải lại hai phía thấy cùng tiến độ. |

**Mốc demo** — Từ bài sai đến bài ôn được duyệt, học viên xem tiến độ và giáo viên kiểm tra kết quả. Hoãn ứng dụng cài đặt và mở rộng cấp độ đến Phase 5.

### Phase 5 — Ứng dụng điện thoại, mở rộng cấp độ và thương mại hóa

| Sprint | Luồng bàn giao | Tiêu chí nghiệm thu |
|---|---|---|
| 5.1 | Ứng dụng điện thoại (Mobile App) dùng chung API với Web, đăng nhập, nhắc lịch Zoom và hạn nộp. | Đối chiếu lượt làm, điểm, Checkpoint, lịch ôn, EXP giữa Web và Mobile App. Thử thu hồi phiên và kiểm tra lưu token. |
| 5.2 | Học liệu N4–N3 đã duyệt và mục riêng Đề luyện JLPT. | Kiểm tra chuyển cấp, lịch sử từng cấp, nguồn đề và kết quả. Ôn lại cấp thấp hơn phải do người học chủ động chọn. |
| 5.3 | Tổng kết thử nghiệm với trung tâm, tính chi phí vận hành và đề xuất gói sử dụng. | Có số liệu sử dụng, thời gian giáo viên tiết kiệm được nếu có, chi phí AI mỗi lớp, phản hồi và quyết định tiếp tục hay điều chỉnh. Xác nhận trước khi triển khai thu phí. |

**Quản trị tài khoản giáo viên (chưa xếp Sprint)** — Tách vai trò `ADMIN` và màn hình cấp, khóa, mở khóa tài khoản khỏi Sprint 1.1. Trước khi cấp tài khoản giáo viên thật cho trung tâm, cần chốt cách thiết lập quản trị viên đầu tiên và nghiệm thu quyền quản lý tài khoản. Kiểm tra cả trường hợp quản trị viên bị từ chối khi truy cập bài làm riêng tư chỉ bằng quyền quản trị.

**Ngoài lịch đã chốt** — Ghi âm nộp giáo viên chấm, tự tạo phòng qua Zoom API và thanh toán trực tuyến chưa được xếp Sprint. Không đưa khóa thiết bị vào ứng dụng điện thoại.

## 11. Quy ước triển khai và bàn giao

1. Mỗi nhiệm vụ ghi Sprint, người dùng, luồng cần hoàn thành, phần hoãn, phạm vi tệp và tiêu chí nghiệm thu. Một người phụ trách tích hợp giữ hợp đồng API, phiên bản dữ liệu và thứ tự gộp thay đổi.
2. Khi phối hợp nhiều AI Agent, chia theo phần việc độc lập. Chốt trước dữ liệu mẫu, kiểu lỗi và quyền truy cập. Mỗi thay đổi schema hoặc hợp đồng dùng chung có một đầu mối. Không để nhiều tác vụ cùng sửa một migration hoặc tự đổi API phía còn lại.
3. Kiểm thử logic bằng unit test, quyền và giao dịch bằng integration test, luồng người dùng bằng kiểm thử trình duyệt. Với AI, dùng phản hồi mô phỏng cho trường hợp thành công, sai cấu trúc, hết hạn mức và gián đoạn. Dùng dữ liệu giả trước khi xin phép chạy thử với lớp thật.
4. Mỗi Sprint lưu bằng chứng cho luồng chính, ca lỗi, quyền truy cập và thiết bị. Báo Build, Unit, Integration, Browser bằng `PASS`, `FAIL`, `BLOCKED` hoặc `NOT RUN` kèm lý do. Chỉ đóng Phase sau khi các luồng của Phase chạy xuyên suốt trên web máy tính và điện thoại.
