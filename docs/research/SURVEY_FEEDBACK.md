# Báo Cáo Phân Tích Video Khảo Sát Thực Tế (Trung Tâm KONAMA) & Kết Luận Cho Kế Hoạch Dự Án Mới

> **Nguồn phân tích:** 23 video và 4 ảnh hiện trường *(lưu trữ riêng trên Google Drive, không đưa vào kho mã nguồn)* — ghi lại buổi thuyết trình, demo thực tế `NihonQuest` và nhận góp ý trực tiếp từ **Giáo viên tiếng Nhật** và **Chuyên gia Kỹ thuật / Sản phẩm** tại **Trung tâm Giáo dục và Đổi mới Sáng tạo KONAMA**.

---

## 1. Bối cảnh buổi khảo sát
- **Người đánh giá gồm 2 góc nhìn rất giá trị:**
  1. **Thầy giáo tiếng Nhật (Chuyên môn sư phạm & ngôn ngữ):** Đánh giá từ góc độ người dạy tiếng Nhật thực tế cho doanh nghiệp/học viên — tập trung vào giáo trình, lộ trình, cách trình bày từ vựng/Kanji và tính thực tiễn khi học.
  2. **Anh Reviewer Kỹ thuật / Sản phẩm:** Đã trực tiếp test toàn bộ website `NihonQuest` trước đó — đánh giá sâu về UX/UI, tốc độ, đồng bộ dữ liệu, thiết kế điều hướng, bảo mật và bản chất của AI.
- **Tình huống thực tế xảy ra lúc demo:** Nhóm thuyết trình là sinh viên năm 1–2 chưa học tiếng Nhật, dữ liệu học liệu tổng hợp từ internet nên đã bộc lộ rõ nhiều điểm yếu ngay khi chuyên gia hỏi sâu và test trực tiếp trên máy.

---

## 2. Tổng Hợp Toàn Bộ Feedback Thực Tế (Phân theo 2 nhóm chuyên môn)

### A. Nhóm 1 — Góp ý Sư phạm & Nội dung Tiếng Nhật (Từ Thầy giáo)

| # | Vấn đề bị chỉ ra ở `NihonQuest` | Góp ý cụ thể của Thầy giáo | Bài học bắt buộc áp dụng vào Plan mới |
| :-: | :--- | :--- | :--- |
| **1** | **Học liệu chắp vá từ mạng, thiếu căn cứ học thuật** | Phải chọn **1 giáo trình chuẩn làm trục xương sống** (ví dụ khung **Minna no Nihongo**: 25 bài N5, 25 bài N4) để bài học có hệ thống rõ ràng; các nguồn mở rộng khác chỉ đưa vào mục phụ (*Mở rộng / Khác*). | Thiết kế cấu trúc khóa học chuẩn theo từng bài (`Bài 1 → Bài 25`) + có **vai trò Giáo viên (Sensei)** biên soạn & kiểm duyệt nội dung. |
| **2** | **Chuyên gia chất vấn tính chính xác của nội dung & phát âm** | Hỏi thẳng: *"Lấy dữ liệu ở đâu để biết phát âm và nội dung đó đúng chuẩn N5 hay N3? Tài liệu trên mạng đâu kiểm chứng chắc chắn được."* | Không cào dữ liệu thiếu kiểm chứng; gắn nhãn nguồn/giáo viên duyệt bài (`Verified by Sensei`) và dùng nguồn từ điển/giáo trình chuẩn. |
| **3** | **Trình bày Từ vựng bị NGƯỢC** | App để Kanji to ở cột đầu khiến người mới tưởng đang học chữ Hán. Thầy chỉ rõ: **Chữ chính của tiếng Nhật là Hiragana/Katakana ở cột đầu → Kanji (thay thế) ở cột giữa → Nghĩa tiếng Việt** (đúng chuẩn sách Minna). | Thiết kế bảng từ vựng & flashcard đặt **Kana lên trước (hoặc có chế độ N5 ưu tiên Kana)**, kèm Kanji, **Âm Hán–Việt** và Nghĩa Việt. |
| **4** | **Thiếu mục Kanji tách riêng bài bản** | Cần tách riêng 1 tab **Kanji** phân theo N5 / N4 / N3. Bấm vào mỗi chữ Kanji phải hiển thị đủ **4 yếu tố:** (1) **Âm Hán (Hán–Việt)**, (2) **Chữ Kanji & Cách đọc (On/Kun)**, (3) **Cách viết từng nét**, (4) **Ví dụ từ ghép**. | Đưa **Module Kanji 4 thành phần** vào lộ trình chính thức (tách riêng với Từ vựng). |
| **5** | **Ôn tập (SRS/Flashcard) bị tách rời khỏi từng bài học** | Học xong **Bài 1** phải có phần **Ôn tập Bài 1** liên kết trực tiếp ngay; còn ôn tổng hợp/mở rộng thì để ở mục riêng. | **Unified SRS gắn trực tiếp theo từng Bài học** (học bài nào ôn luôn thẻ bài đó + gom vào hàng đợi SRS hằng ngày). |
| **6** | **Luồng chọn trình độ (Onboarding) rườm rà** | Sau khi đăng nhập mới hỏi trình độ (N5/N4/N3) rồi dẫn thẳng vào đúng lộ trình tương ứng, tránh chọn ngoài rồi vào trong lại phải phân loại lại. | Thiết kế luồng Onboarding 1 bước mượt mà ngay sau đăng ký lần đầu. |

---

### B. Nhóm 2 — Góp ý UX/UI, Kỹ thuật & Tính năng (Từ Anh Product/Tech Reviewer + Test thực tế)

| # | Vấn đề phát hiện khi test thực tế | Nhận xét của Reviewer | Bài học bắt buộc áp dụng vào Plan mới |
| :-: | :--- | :--- | :--- |
| **7** | **Trộn lẫn cấp độ N5 / N4 / N3 trên cùng màn hình** | Người đang học N5 vào Ngữ pháp/Từ vựng chỉ nên thấy **N5** để không bị rối; khi đổi cấp độ trong cài đặt thì toàn trang mới chuyển sang N4/N3 (hoặc N3 có thể bao gồm ôn tập N4–N5 có chủ đích). | **Level-Scoped Filtering:** Lọc nhất quán toàn bộ giao diện theo cấp độ JLPT hiện tại của học viên. |
| **8** | **Giao diện quá nhiều chữ, menu chật & thiếu đồng bộ** | - Header navigation ở Dashboard bị **nhảy dòng**, sang trang Ôn tập lại không nhảy.<br>- Quá nhiều mục/chữ làm người lớn tuổi hoặc người ít rành công nghệ bị ngợp.<br>- Mục *"Đánh giá tiến độ"* và *"Thống kê học tập"* bị trùng ý nghĩa; *"Kiểm tra năng lực JLPT"* nên tách ra thành mục **Đề luyện JLPT** rõ ràng. | Thiết kế **tối giản (Japanese Stationery)**, thanh điều hướng tối đa **5–6 mục rõ ràng**, nhất quán 100% trên mọi trang, không trùng lặp khái niệm. |
| **9** | **AI Chatbot chỉ gọi API chat suông, tốn chỗ trên menu** | AI không nên chiếm 1 mục lớn trên thanh menu mà nên đặt thành **nút nổi ở góc màn hình**. Quan trọng hơn: AI **phải hiểu dữ liệu & lộ trình của người dùng** (biết user đang học tới đâu, yếu phần nào để gợi ý bài học tiếp theo) chứ không chỉ tán gẫu. | Thiết kế **Context-Aware AI Copilot** dạng trợ lý nổi ở góc màn hình, đọc dữ liệu tiến độ + lỗi sai thực tế từ DB để tư vấn. |
| **10** | **Thuật toán chấm nét viết & Mini-game 3D lỗi ngay lúc demo** | - **Kana Canvas:** Khi reviewer thử **tô đen kín cả màn hình**, hệ thống **vẫn chấm có điểm**; model AI nhận diện chữ thì quá nặng, server không kéo nổi.<br>- **Game Yokai Dash 3D:** Tốc độ quá nhanh *"chưa kịp đọc chữ"*, thiếu gợi ý không biết chọn gì.<br>- **Nhận diện giọng nói:** Người mới đọc Romaji sai phát âm là hỏng luôn. | **Cắt bỏ hoàn toàn 3D mini-game & AI chấm nét nặng.** Tập trung vào SVG hướng dẫn thứ tự nét chuẩn + **Ghi âm nộp Giáo viên (Sensei) chấm thật**. |
| **11** | **Lỗi đồng bộ dữ liệu (State Sync) & Mobile lệch layout** | Reviewer test hoàn thành xong màn Survival nhưng **huy hiệu thành tựu không mở khóa**. Giao diện trên điện thoại bị lệch căn chỉnh. | Thiết kế **Single Source of Truth** ở Backend (NestJS + PostgreSQL transaction) và **Mobile-first Responsive** ngay từ Sprint 1. |
| **12** | **Làm vừa sức theo từng giai đoạn (Scope Discipline)** | Thầy khuyên rất thực tế: *"Cái nào làm chắc được trước thì làm hoàn thiện, quá sức thì để giai đoạn sau — đòi làm hoàn hảo hết một lần rất khó."* | Chia Plan theo **từng Phase khép kín**, mỗi Phase hoàn chỉnh 100% luồng trước khi mở rộng. |

---

## 3. Kết Luận Cốt Lõi: Định Hướng Vàng Để Lập Plan Dự Án Mới

Qua toàn bộ 23 video khảo sát thực tế, có **5 kết luận chiến lược** giúp dự án mới của bạn (**KonichiwaLearn**) vượt trội hoàn toàn so với `NihonQuest` và tránh 100% các vết xe đổ đã xảy ra:

1. **Giải quyết đúng "tử huyệt" lớn nhất của `NihonQuest` — Tính xác thực & Sư phạm:**
   - Thay vì tự cào dữ liệu từ internet rồi không trả lời được câu hỏi *"lấy đâu ra để biết đúng chuẩn N5–N3?"*, dự án mới đặt **Giáo viên (Sensei) & Giáo trình chuẩn (khung 25 bài N5 / 25 bài N4)** làm trung tâm. Giáo viên có thể tạo lớp, soạn/duyệt bài, giao bài và chấm chữa trực tiếp.
2. **Đơn giản hóa triệt để UI/UX — Tinh gọn, đồng nhất, thân thiện mọi lứa tuổi:**
   - Bỏ toàn bộ mảng nặng và dễ lỗi khi demo (3D Room, 3D Map, Yokai Dash 3D, TFJS chấm nét, Bot Leaderboard, WebRTC).
   - Giữ thanh điều hướng gọn 5–6 mục đồng bộ trên mọi trang, hiển thị tốt trên cả **điện thoại lẫn laptop**, lọc chặt nội dung theo cấp độ đang học.
3. **Chuẩn hóa cách hiển thị Tiếng Nhật theo đúng lời khuyên chuyên gia:**
   - **Từ vựng:** Ưu tiên **Hiragana/Katakana → Kanji → Âm Hán–Việt → Nghĩa tiếng Việt** (không đảo ngược Kanji lên trước như chữ Hán).
   - **Kanji:** Tách riêng thành 1 khu vực chuẩn gồm đủ **4 phần (Âm Hán–Việt, Cách đọc On/Kun, Hướng dẫn nét viết, Từ ghép ví dụ)**.
   - **Ôn tập SRS:** Gắn chặt với **từng bài học** (học Bài 1 → ôn Bài 1) + gộp vào hàng đợi ôn tập thông minh hằng ngày.
4. **Nâng tầm AI từ "Chatbot tán gẫu" sang "Trợ giảng hiểu tiến độ":**
   - Đặt gọn dưới dạng **nút trợ lý ở góc màn hình**, kết nối trực tiếp với dữ liệu học tập trong DB (lộ trình đang học, điểm yếu, từ hay quên) để gợi ý đúng thứ học viên cần.
5. **Kỷ luật lập Plan theo giai đoạn (Phased Delivery):**
   - Không làm dàn trải chục tính năng dang dở; mỗi Phase làm dứt điểm, đồng bộ dữ liệu chặt chẽ, kiểm thử kỹ trên cả desktop và mobile.
