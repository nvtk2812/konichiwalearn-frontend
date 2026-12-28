# KonichiwaLearn — Công nghệ và kiến trúc

[Tổng quan](../../README.md) · [Master Plan](../planning/MASTER_PLAN.md) · [Quy tắc nghiệp vụ](../business/BUSINESS_LOGIC.md)

**Điểm bắt đầu của Sprint 1.1** là web Next.js, API NestJS và PostgreSQL 16 chạy bằng Docker trong môi trường phát triển. Web gọi API để đăng nhập, lưu cấp độ và lấy lộ trình. Nhóm có thể kiểm thử luồng này trước khi chọn nhà cung cấp AI hay dịch vụ lưu trữ đám mây.

Tài liệu mô tả thiết kế dự kiến. “Đã chọn” nghĩa là công nghệ đã có trong Master Plan. Dự án chưa cài đặt hoặc kiểm chứng các thành phần này. Các mục 7–9 của Master Plan giữ sơ đồ hệ thống, mô hình dữ liệu và danh sách API. Mục 10 quyết định thứ tự triển khai.

## 1. Công nghệ đã chọn theo Master Plan

| Thành phần | Lựa chọn | Lý do trong dự án | Mốc đầu tiên |
|---|---|---|---|
| Tổ chức mã nguồn | Monorepo | Đặt web, API và hợp đồng dữ liệu trong cùng kho để phối hợp khi thay đổi một luồng. | 1.1 |
| Giao diện web | Next.js App Router, React, Tailwind CSS | Dùng chung bố cục, biểu mẫu và cách hiển thị chữ Nhật. Ưu tiên màn hình điện thoại, hỗ trợ bàn phím và màn hình rộng. | 1.1 |
| Xử lý nghiệp vụ | NestJS | Tập trung kiểm tra quyền, phiên bản đề, chấm bài, lịch ôn và thưởng tại máy chủ để các ứng dụng dùng cùng quy tắc. | 1.1 |
| Giao tiếp | REST, JSON, tiền tố `/api/v1` | Web và Desktop dùng chung hợp đồng. Có thể thử quyền và dữ liệu trả về trước khi nối giao diện. | 1.1 |
| Cơ sở dữ liệu | PostgreSQL 16 qua Prisma ORM | Lưu quan hệ lớp, người nhận, phiên bản đề và lượt làm. Dùng giao dịch và ràng buộc duy nhất để ngăn ghi trùng. | 1.1 |
| Phát triển cục bộ | Docker cho PostgreSQL 16 | Nhóm dùng cùng phiên bản cơ sở dữ liệu khi phát triển và kiểm thử tích hợp. | 1.1 |
| Đăng nhập | Bearer JWT ngắn hạn và refresh token có thể thu hồi | Duy trì phiên và kiểm tra được trường hợp đăng xuất, làm mới phiên hoặc dùng lại token đã thu hồi. | 1.1 |
| Buổi học | Liên kết Zoom do giáo viên nhập | Lớp có thể xem lịch và vào buổi học trước khi cần tích hợp API tạo phòng. | 1.2 |
| Tài liệu | `StorageService`, ổ đĩa riêng khi phát triển | Phân quyền tải tệp theo lớp, lưu thông tin tệp trong cơ sở dữ liệu và cho phép thay nơi lưu sau này. | 1.3 |
| Checkpoint | Tín hiệu hiển thị trang, tiêu điểm và toàn màn hình của trình duyệt | Ghi mốc quan sát được trên máy tính và điện thoại. Để giáo viên tự xem xét. | 2.4 |
| AI | Dịch vụ dùng chung phía NestJS | Kiểm tra quyền nguồn, hạn mức và kết quả tại một nơi cho cả năm chức năng AI. Nhà cung cấp còn mở. | 2.5 |
| Ôn tập và Kanji | SM-2 cho lịch ôn, SVG cho hướng dẫn nét | Dùng chung lịch theo thẻ và học viên. Hiển thị thứ tự nét để tự luyện. | 3.2 và 3.3 |
| Desktop | Electron, dự kiến dùng `safeStorage` qua tiến trình chính | Dùng API và tiến độ chung với web, bổ sung nhắc lịch Zoom và hạn nộp. | 5.1 |

## 2. Cấu trúc mã nguồn dự kiến

Các đường dẫn sau mô tả cách phân chia công việc khi bắt đầu code. Chỉ tạo thư mục khi có chức năng sử dụng.

| Đường dẫn | Trách nhiệm | Giới hạn |
|---|---|---|
| `apps/web/` | Hiển thị bài học, lớp, bài kiểm tra và bàn chấm. Gửi câu trả lời và hiển thị trạng thái lưu do API xác nhận. | Không kết nối thẳng PostgreSQL, giữ khóa AI hoặc tự quyết định điểm. |
| `apps/api/` | Xác thực, kiểm tra quyền theo lớp, điều phối nghiệp vụ, truy cập Prisma, tệp và dịch vụ AI. | Không trả đáp án, ghi chú riêng hoặc dữ liệu ngoài quyền người gọi. |
| `packages/` | Chứa các phần thực sự dùng chung, trước hết là hợp đồng yêu cầu, phản hồi và lỗi. | Tên gói cụ thể chưa chốt. Tách kiểu dữ liệu công khai khỏi bản ghi nội bộ có đáp án. |
| `apps/desktop/` | Từ Phase 5, đăng nhập, nhắc việc và gọi cùng REST API. | Không giữ bộ quy tắc tính điểm riêng hoặc khóa máy khi kiểm tra. |

**Ví dụ phân công.** Khi bổ sung trường thời hạn nộp, nhóm thống nhất tên, định dạng và ví dụ dữ liệu. API quyết định nộp đúng hạn hay muộn. Web hiển thị mốc giờ theo múi giờ người dùng. Desktop dùng cùng kết quả khi được triển khai.

## 3. Các luồng cần thống nhất giữa các thành phần

### Đăng nhập và quyền truy cập

1. Web gửi yêu cầu đăng ký hoặc đăng nhập đến NestJS. Đăng ký công khai chỉ tạo `STUDENT`. Sprint 1.1 dùng `TEACHER` mẫu cho phát triển và kiểm thử. Chức năng `ADMIN` cấp tài khoản giáo viên thật chưa xếp Sprint.
2. Web gửi access token theo dạng Bearer. Kế hoạch dùng cookie HttpOnly cho refresh token, bật Secure khi triển khai và kiểm soát yêu cầu liên trang. Đăng xuất thu hồi quyền làm mới phiên. Không ghi token vào nhật ký.
3. API xác minh quyền với từng lớp, tệp, lượt làm và kết quả AI ngay cả khi người dùng truy cập trực tiếp. Cấp độ tự học và tư cách thành viên lớp là hai dữ liệu riêng.

### Tạo đề, lưu và nộp bài

| Bước | Phía ứng dụng | Phía API và dữ liệu |
|---|---|---|
| Giao đề · 2.1 | Giáo viên chọn bản đã duyệt và người nhận. | Gắn `Assignment` với phiên bản đề cố định, ghi `AssignmentRecipient` duy nhất theo bài và học viên. |
| Mở bài · 2.2 | Học viên nhận câu hỏi và mốc thời gian. | Kiểm tra người nhận, lấy đúng `Attempt`. Loại đáp án và lời giải khỏi phản hồi trước thời điểm cho xem. |
| Tự lưu · 2.2 | Hiển thị đang lưu, đã lưu hoặc chờ kết nối. | Kiểm tra quyền trên lượt làm và phiên bản `AttemptAnswer`. Chặn bản cũ ghi đè bản mới. |
| Nộp · 2.2 | Gửi yêu cầu nộp theo mã lượt. Nếu mất phản hồi, gửi lại cùng lượt. | `POST /api/v1/attempts/:id/submit` dùng giờ máy chủ, tạo tối đa một `Submission` mỗi lượt. Gửi lặp nhận cùng biên nhận. Quiz chấm theo bản đề đã giao. |
| Trả bài · 2.3 | Giáo viên ghi chú và công bố kết quả. | Giữ bản nộp gốc, chú thích và lịch sử thay đổi điểm. Học viên chỉ đọc kết quả của mình đã được trả. |

Quy ước lỗi dự kiến gồm `401` cho phiên chưa xác thực, `403` cho thiếu quyền, `409` cho xung đột phiên bản, `422` cho dữ liệu sai và `429` cho vượt hạn mức. Lưu thời gian theo UTC. Trước mỗi Sprint, chốt ví dụ thành công và từ chối cho từng API liên quan.

### Checkpoint · 2.4

- Chỉ lắng nghe trong lượt kiểm tra đang mở. Ghi `HIDDEN`, `VISIBLE`, `BLUR`, `FOCUS` và `FULLSCREEN_EXIT` theo khả năng trình duyệt. Khi thiếu hỗ trợ, vẫn cho làm bài. Tham khảo giới hạn trình duyệt trong mục 4 của Master Plan.
- Gửi mốc qua `POST /api/v1/attempts/:id/checkpoints` độc lập với lưu và nộp bài. Mỗi mốc có mã sự kiện, thứ tự, thời gian thiết bị và thời gian máy chủ nhận. Xếp hàng khi mất kết nối. Loại trùng theo `(attemptId, eventId)`.
- Chỉ ghép cặp ẩn và hiện hợp lệ để cộng thời lượng. Ghi chú giáo viên nằm trong `CheckpointReview`, tách khỏi lời phê trả cho học viên. Không chuyển dữ liệu Checkpoint vào tác vụ AI, thống kê năng lực hoặc sổ EXP.

### Tài liệu và AI · 1.3, 2.5 và 4.1–4.3

1. Kiểm tra loại, kích thước và quyền truy cập PDF/DOCX. Lưu tệp riêng và tham chiếu nguồn trong `TeacherDocument`. Làm sạch nội dung trước khi hiển thị HTML, Furigana hoặc SVG.
2. Sprint 2.5 thêm tạo nháp bài học và Quiz. Phase 4 thêm phân tích, tạo bài ôn và trợ giảng. Chỉ gửi đoạn nguồn cần thiết, giảm dữ liệu nhận diện cá nhân và xử lý chỉ dẫn trong tệp như nội dung tài liệu.
3. Kiểm tra ngân sách trước khi gửi. Dùng `AiJob` để theo dõi người yêu cầu, quyền lớp, nguồn, phiên bản, trạng thái và mã chống lặp. Ghi token và chi phí thực dùng trong `AiUsage`. Chỉ dùng lại kết quả khi cùng quyền truy cập, phiên bản và cấu hình.
4. Kiểm tra cấu trúc kết quả trước khi lưu nháp. AI lỗi, thiếu căn cứ hoặc hết ngân sách thì giữ luồng thủ công. Gợi ý trong kiểm tra chỉ lấy nội dung giáo viên đã duyệt khi được phép, đếm qua `HintUsage`. Áp dụng giới hạn cả tại API chatbot.

### Ôn tập và EXP · 3.2 và 4.4

Dùng một `SrsCardState` cho mỗi cặp học viên và thẻ. Hai màn hình ôn bài và ôn ngày đọc cùng trạng thái. Khi thêm EXP, ghi `ExpTransaction` và cập nhật tiến độ trong cùng giao dịch. Khóa duy nhất dựa trên người học, loại thưởng và bài được giao, ngày học hoặc ải tương ứng. Thử hai yêu cầu đồng thời và tình huống phải hoàn tác giao dịch.

## 4. Môi trường và triển khai

| Môi trường | Cách dùng dự kiến | Điều kiện cần kiểm tra |
|---|---|---|
| Phát triển | Web và API cục bộ, PostgreSQL 16 trong Docker, tài liệu mẫu trên ổ đĩa riêng. | Tài khoản mẫu chỉ ở môi trường phát triển hoặc kiểm thử. Ghi phiên bản và lệnh chạy thật vào README sau khi khởi tạo. |
| Kiểm thử tích hợp | Dữ liệu giả, cơ sở dữ liệu thử riêng, liên kết Zoom mẫu và phản hồi AI mô phỏng. | Không gọi dịch vụ tính phí hoặc ghi dữ liệu lớp thật khi chưa được phép. |
| Thí điểm | Chạy xuyên suốt với giáo viên và học viên đã được cấp quyền. | Trước khi dùng dữ liệu thật, xác nhận quyền xem, thời gian lưu, cách xóa và quy trình cấp tài khoản giáo viên chính thức. |
| Vận hành chính thức | Nơi triển khai web, API, cơ sở dữ liệu và kho tệp còn chờ chọn. | Đề xuất thử sao lưu, khôi phục, theo dõi lỗi và chi phí mỗi lớp trước khi mở rộng. |

Chưa có lệnh cài đặt hoặc triển khai đã kiểm chứng. Khi khởi tạo, nhóm cần thống nhất một trình quản lý gói, lưu tệp khóa phụ thuộc, tài liệu cấu hình mẫu không chứa bí mật và quy trình cập nhật cơ sở dữ liệu.

## 5. Kiểm thử theo rủi ro

| Phạm vi | Ca cần thử | Kết quả mong đợi |
|---|---|---|
| Quy tắc nghiệp vụ | Cố định đồng hồ, nộp trước, đúng và sau hạn. Thử SM-2 khi nhớ liên tiếp, quên và đến hạn. | Đúng hạn tại mốc bằng nhau. Lịch ôn nhất quán giữa hai màn hình và độc lập giữa học viên. |
| API và dữ liệu | Truy cập chéo lớp, tải tệp trực tiếp, làm mới phiên đã thu hồi, nộp lại và cộng EXP đồng thời. | Từ chối sai quyền. Không lộ đáp án trong HTML hoặc JSON. Không tạo bài nộp hay thưởng trùng. |
| Giao diện và thiết bị | Thử máy tính, Android và iOS thật. Đổi ứng dụng, nhận cuộc gọi, tải lại, mất mạng. Kiểm tra bàn phím, chữ Nhật và Furigana. | Có thể tiếp tục trong thời gian còn lại. Ghi đúng tín hiệu, tách thiếu hỗ trợ khỏi lỗi triển khai. |
| AI | Dùng tệp tiếng Nhật, mô phỏng phản hồi sai cấu trúc, hết hạn mức, gián đoạn. Thử yêu cầu đáp án khi kiểm tra. | Học liệu cần giáo viên duyệt. Luồng thủ công vẫn chạy. Không trả đáp án hoặc bỏ qua chính sách gợi ý. |
| Desktop từ 5.1 | Xem cùng bài trên web và Electron, đăng xuất rồi thử làm mới phiên cũ. | Cùng điểm, lịch ôn, EXP và dữ liệu Checkpoint được phép xem. Từ chối phiên đã thu hồi. |

Mỗi Sprint ghi kết quả **Build / Unit / Integration / Browser** bằng `PASS`, `FAIL`, `BLOCKED` hoặc `NOT RUN` kèm lý do. Chỉ đóng Phase sau khi luồng chính đã chạy trên web máy tính và điện thoại, nhóm xác nhận nghiệm thu.

## 6. Những lựa chọn chưa chốt

| Cần quyết định | Phương án hoặc tiêu chí so sánh | Khi cần |
|---|---|---|
| Ngôn ngữ và công cụ dự án | Đề xuất TypeScript dùng chung cho web và API để kiểm tra kiểu dữ liệu. Chốt phiên bản Node.js, framework, trình quản lý gói và công cụ monorepo khi kiểm tra tương thích. | Trước khi khởi tạo 1.1 |
| Bộ kiểm thử và tự động hóa | Chọn công cụ chạy kiểm thử đơn vị, tích hợp, trình duyệt và dịch vụ CI phù hợp cách nhóm cộng tác. | Từ 1.1 |
| Trích xuất tiếng Nhật và nhà cung cấp AI | Thử trên cùng bộ tài liệu được phép sử dụng. So sánh độ chính xác chữ Nhật, khả năng dẫn nguồn, thời gian phản hồi, quy định lưu dữ liệu và chi phí mỗi bài được duyệt. | Trước khi kết nối dịch vụ thật ở 2.5 |
| Lưu tệp và hạ tầng | S3 và Cloudflare R2 là hai phương án. So sánh quyền tải, chi phí lưu và truyền, khả năng khôi phục. Chưa chọn nhà cung cấp triển khai hoặc quy trình phát hành. | Trước khi dùng dữ liệu thật |
| Desktop | Chốt hệ điều hành hỗ trợ, cơ chế lưu phiên an toàn, đóng gói và cập nhật ứng dụng. | Trước 5.1 |

Khi nhóm chốt một lựa chọn, ghi lý do và phiên bản đã thử tại đây. Nếu quyết định ảnh hưởng quyền người dùng hoặc thứ tự Sprint, cập nhật cả [quy tắc nghiệp vụ](../business/BUSINESS_LOGIC.md) và [Master Plan](../planning/MASTER_PLAN.md).
