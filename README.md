# Lab ngày 19 — Báo cáo nhóm Zolo: Three Prototypes, One Next Change

**Case kế thừa từ Ngày 17:** Meeting notes — Biên bản và chia việc tự động sau cuộc họp  
**Danh sách thành viên:** Xem chi tiết tại [TEAM.md](TEAM.md) (`Phạm Quỳnh Anh — 2A202603671`)

---

## 1. Case của nhóm

Nhóm **Zolo** tiếp tục thực hiện đúng bài toán **Meeting notes: Biên bản và chia việc tự động** đã khảo sát ở Ngày 17 — tập trung hỗ trợ các thành viên nhóm học tập/dự án sản phẩm ghi nhận, đối chiếu và theo dõi các quyết định, đầu việc, người phụ trách và thời hạn ngay sau khi cuộc họp kết thúc.

- Danh sách thành viên nhóm: [TEAM.md](TEAM.md)
- Tài liệu kế thừa từ Ngày 17: [Báo cáo & Insight Summary Ngày 17](Lab17_BaoCao_Nhom_Zolo_Meeting.md) · [Ghi chép phỏng vấn](interview/2A202603671-notes.md)

---

## 2. Hypothesis Problem

> **Khi** cuộc họp nhóm học tập hoặc dự án sản phẩm kết thúc và các thành viên cần bắt tay thực hiện đầu việc trước một mốc gần như buổi demo, **thành viên trực tiếp tham gia cuộc họp** gặp khó khi **xác định lại chính xác quyết định đã chốt, người phụ trách và thời hạn từ các ghi chú hoặc tin nhắn rời rạc**, **bởi vì** nhiều quyết định hoặc thay đổi nhỏ chỉ được nói miệng lúc cuối buổi, người nhận việc/hạn chưa được xác nhận rõ hoặc nơi ghi chép chung không cập nhật kịp, **dẫn đến** mất thời gian lục tìm và hỏi lại, hiểu lệch phạm vi, làm trùng việc, bỏ sót hoặc trễ tiến độ dây chuyền.

- **Bằng chứng kế thừa từ Ngày 17:** Từ 3 cuộc phỏng vấn đầu vào (Nam, Linh, Đức), cả 3 đều gặp trở ngại truy xuất thỏa thuận nói miệng và phân công khuyết chủ thể: Nam phải lội group Messenger tìm định dạng API rồi hỏi riêng và sát hạn mới phát hiện chưa ai nhận gom báo cáo; Linh ghi sổ tay thiếu chi tiết hướng A/B và hiểu nhầm với trưởng nhóm về người hỏi giảng viên gây trễ 2 ngày; Đức gặp cảnh 2 backend tưởng người kia đã nhận sửa lỗi API chậm và phải sửa lại giao diện vì câu nói miệng *"nếu không kịp thì ẩn bộ lọc"*.
- **Ẩn số then chốt đưa vào kiểm thử Ngày 19:** Người dùng muốn AI tự chuẩn bị đến mức độ tự trị nào? Khi bản ghi có đầu việc khuyết người phụ trách (`#01`) hoặc câu giả định mơ hồ (`#04`), thiết kế giao diện nào giúp họ kiểm chứng căn cứ và phân xử chính xác thay vì tin lướt hoặc bỏ sót?

---

## 3. Three Solution Options

Cả ba phương án đều giữ cố định **70% Invariants** (cùng đối tượng thành viên dự họp project, cùng bối cảnh họp tuần **Team Mây** chuẩn bị Demo Thứ Sáu, cùng 4 trích đoạn ghi chú mẫu, cùng nhiệm vụ hướng đích và cùng hệ thống chữ/giao diện), chỉ phân kỳ rõ rệt trên trục tự trị Người – AI (**30% Variables**):

1. **Option A — In-line Copilot (Mức tự trị thấp / User-Led):** Người dùng tự cầm lái soạn từng mục vào biên bản; AI không tự quét cả buổi họp mà chỉ phân tích cục bộ đúng câu người dùng bấm `✨ Hỏi Copilot về câu này`, cho phép đẩy sang form sửa trước hoặc nhập thủ công hoàn toàn.
   - 🔗 Trải nghiệm Option A: [prototype/option-a-copilot.html](prototype/option-a-copilot.html) *(GitHub Pages: `https://phamquynhanh-17.github.io/K5-Track1-Day19-Zolo/prototype/option-a-copilot.html`)*
2. **Option B — Co-creation Split Workspace (Mức tự trị trung bình / Đồng biên tập):** Khi người dùng bấm `✨ Tạo bản nháp từ toàn bộ ghi chú`, AI sinh lần lượt 4 thẻ nháp bên phải liên kết đối chiếu 2 chiều với bản ghi gốc bên trái, kèm nút `⏹ Dừng sinh nháp`, cảnh báo viền vàng ở mục thiếu người nhận (`#01`) / câu điều kiện (`#04`) để người dùng sửa trực tiếp từng ô trước khi lưu.
   - 🔗 Trải nghiệm Option B: [prototype/option-b-workspace.html](prototype/option-b-workspace.html) *(GitHub Pages: `https://phamquynhanh-17.github.io/K5-Track1-Day19-Zolo/prototype/option-b-workspace.html`)*
3. **Option C — Proactive Post-Meeting Agent (Mức tự trị cao / Chủ động + Tạm dừng ngoại lệ):** Ngay khi cuộc họp vừa kết thúc (`16:45`), Agent tự động quét bản ghi và chia thành 2 hàng đợi tách biệt: *1 · Đề xuất đủ căn cứ* (`#02`, `#03`) để duyệt nhanh, và *2 · Cần con người phân xử — Agent không tự suy diễn* (`#01` thiếu owner, `#04` câu giả định) bắt buộc người dùng quyết định trước khi đưa vào biên bản.
   - 🔗 Trải nghiệm Option C: [prototype/option-c-agent.html](prototype/option-c-agent.html) *(GitHub Pages: `https://phamquynhanh-17.github.io/K5-Track1-Day19-Zolo/prototype/option-c-agent.html`)*

- 📄 Tài liệu thiết kế chi tiết (Comparison Contract, Distance Check & 4 trụ cột Human–AI): [three-option-design-sheet.md](three-option-design-sheet.md)
- 🔗 Trang tổng hợp link & Hub điều phối 3 phiên test: [prototype-link.md](prototype-link.md) · [prototype/prototype-hub.html](prototype/prototype-hub.html)

---

## 4. Đóng góp của từng thành viên

**Phạm Quỳnh Anh — `2A202603671`** *(Nhóm 1 thành viên)*:
- **Phụ trách thiết kế cả 3 Option (A, B, C) & Comparison Contract:** Khóa Hypothesis Problem từ Insight Summary Ngày 17; thiết kế bộ dữ liệu mẫu 4 câu của Team Mây (bao gồm đủ cả việc rõ người/hạn `#02, #03`, quyết định khuyết người nhận `#01` và câu điều kiện mơ hồ `#04`); xây dựng và chuẩn hoá giao diện 3 micro-prototype HTML độc lập.
- **Đóng góp vào Human–AI Decision Table:** Xác lập rõ cả 4 trụ cột (*Expectation, Role & Agency, Evidence & Uncertainty, Control & Recovery*) trên cả tài liệu [three-option-design-sheet.md](three-option-design-sheet.md) lẫn giao diện thực tế — thiết kế ranh giới `Don't Act` ngăn AI tự gán bừa tên thành viên cho `#01` hoặc biến `#04` thành việc đã chốt, đồng thời bổ sung cơ chế `Stop`, `Undo`, `Dismiss` và đường thoát về nhập thủ công.
- **Kiểm thử & Tổng hợp:** Tổ chức rà soát kiểm thử cả 3 phiên độc lập theo thứ tự đảo vòng (`Nam: A→B→C`, `Linh: B→C→A`, `Đức: C→A→B`), ghi chép tách biệt `Observed` và `Interpreted` tại [prototype-feedback-2A202603671.md](prototype-feedback-2A202603671.md), tổng hợp quy luật hành vi và chốt `Next Change` tại [group-feedback-synthesis.md](group-feedback-synthesis.md).

---

## 5. Dữ liệu kiểm thử & Bài học

- **Phiếu ghi chi tiết của người điều phối:** [prototype-feedback-2A202603671.md](prototype-feedback-2A202603671.md) *(bản lẻ từng phiên: [Nam](interview/Lab19-Feedback-Nam.md) · [Linh](interview/Lab19-Feedback-Linh.md) · [Đức](interview/Lab19-Feedback-Duc.md))*
- **Bản tổng hợp đối chiếu nhóm:** [group-feedback-synthesis.md](group-feedback-synthesis.md)

### Tóm tắt 3 phiên kiểm thử độc lập

| Tiêu điểm | Phiên 1: Nam (`A → B → C`) | Phiên 2: Linh (`B → C → A`) | Phiên 3: Đức (`C → A → B`) | Quy luật rút ra |
|---|---|---|---|---|
| **Hành động đầu tiên** | Bấm nhầm `Chọn làm nguồn` ở A; bấm tạo nháp ngay ở B; bấm `✓ Duyệt nhanh nhóm đủ căn cứ` ngay ở C. | Bấm tạo nháp ngay ở B; bấm `✓ Duyệt nhanh nhóm đủ căn cứ` ở C; bấm `Chọn làm nguồn` trước ở A. | Bấm `✓ Duyệt nhanh nhóm đủ căn cứ` đầu tiên ở C; bấm hỏi Copilot `#01` ở A; bấm tạo nháp ở B. | B và C tự giải thích điểm bắt đầu rất nhanh (<4s); ở A nút `Chọn làm nguồn` dễ gây tưởng nhầm là tự kéo chữ sang form. |
| **Điểm ngập ngừng / hiểu sai chính** | Khựng ~4–5s ở `#01` trên cả A/C vì nhãn `Quyết định` mâu thuẫn với việc thiếu người nhận; tìm nút Lưu sau khi gõ inline ở B. | Dừng ~6s ở `#01` (B) vì sợ đổi sang `Cần xác nhận` làm mất nhãn `Quyết định`; dừng >7s ở C không dám bấm `✓ Duyệt` cho `#01, #04` khiến lúc bấm Lưu bị rơi mất cả 2 mục. | Bấm thử Lưu sớm ở C khi còn 2 mục `pending` và phát hiện nút `Xác nhận lưu` vẫn mở làm mất sạch `#01, #04`; bấm `Stop` ở B xong thiếu nút chạy tiếp; mỏi tay ở câu `#03` của A. | **(1)** Chữ *“Duyệt”* + nút Lưu không khoá khi còn `pending` ở C gây lỗi bỏ sót âm thầm mục mơ hồ; **(2)** Gộp chung `Loại mục` và `Cần xác nhận` vào 1 dropdown gây xung đột ở `#01`. |
| **Đọc / bỏ qua căn cứ nguồn** | **Bỏ qua 100%** nguồn `#02, #03`; **chỉ mở nguồn** `#01` và đọc `#04`. | **Bỏ qua 100%** nguồn `#02, #03` (dù `#02` giống hệt sự cố thật tuần trước); **chỉ mở nguồn** `#01, #04`. | **Bỏ qua 100%** nguồn `#02, #03`; **soi kỹ nguồn** `#01, #04`. | Nhãn xanh + nút duyệt gộp tạo *tin lướt cục bộ*; người dùng chỉ kiểm tra nguồn khi có cảnh báo vàng. |
| **Phương án chọn & Đánh đổi** | **Chọn C** — Chấp nhận nguy cơ duyệt lướt nhóm xanh để đổi lấy việc Agent chạy sẵn ngay sau buổi họp tối muộn và tách riêng câu thiếu người làm. | **Chọn B** — Chấp nhận mất công đọc rà toàn bộ thẻ nháp song song bản ghi gốc để yên tâm, tránh sợ bấm sót như chữ “Duyệt” ở C. | **Chọn C** *(thứ nhì B, loại A)* — Chấp nhận mở khung sửa mất thêm 1 nhịp để đổi lấy không phải tự khởi tạo lúc bận code và chỉ tập trung xử lý ngoại lệ. | Cả 3 loại A cho cuộc họp dài; người họp online/sprint gấp chọn **C** (2/3), người quen ghi sổ tay về rà lại trang chung chọn **B** (1/3). |

### Kết luận khoa học & Quyết định MỘT `Next Change` duy nhất

Với **Hypothesis Problem** này, nhóm đã thử nghiệm ba hướng giải quyết đối lập. Người dùng đã thao tác **duyệt gộp rất nhanh các đề xuất gắn nhãn đủ căn cứ mà không mở nguồn, nhưng chần chừ 4–7 giây ở các mục khuyết người phụ trách (`#01`) và câu điều kiện mơ hồ (`#04`)**, đồng thời gặp trở ngại lớn ở **chữ “Duyệt” gây hiểu lầm là thông tin đã chốt xong khiến họ bỏ qua không bấm và vô tình lưu biên bản thiếu mất chính các điểm cần hỏi lại nhóm, cộng với ô Phân loại bắt chọn loại trừ giữa “Quyết định” và “Cần xác nhận”**.

Do đó, ở vòng phát triển tiếp theo nhóm quyết định thực hiện **đúng một Next Change**:
> **Khoá cổng Phân xử Bất định trước khi Lưu & Tách độc lập cờ “Cần xác nhận”:**
> 1. Tách trường `Loại mục` (`Quyết định` / `Việc cần làm`) độc lập với cờ trạng thái `⚠️ Cần nhóm xác nhận` (tự động bật khi khuyết người phụ trách hoặc câu giả định, và tự tắt ngay khi người dùng gán đủ thông tin).
> 2. Vô hiệu hoá nút `Xác nhận lưu biên bản` khi vẫn còn mục cảnh báo chưa xử lý (`pending > 0`), đồng thời đổi nhãn nút từ `✓ Duyệt` sang hai lựa chọn tường minh đầu ra: **`📌 Giữ vào biên bản (Mục Cần hỏi lại nhóm)`** hoặc **`✕ Loại bỏ khỏi biên bản`**.

### Ẩn số chưa được chứng minh (Still Unproven)
1. **Độ chịu nhiễu trên cuộc họp dài thực tế:** Chưa kiểm chứng được khi bản ghi cuộc họp thực tế dài 45–90 phút (có nói leo, đùa cợt, 15–20 câu bỏ lửng) thì hàng đợi phân xử có gây quá tải (*triage fatigue*) hay không.
2. **Hậu quả khi AI gắn nhầm nhãn xanh (False-positive confidence):** Vì cả 3 người đều bỏ qua kiểm tra nguồn ở nhóm nhãn xanh `#02, #03`, chưa chứng minh được người dùng có phát hiện kịp nếu AI nhận diện nhầm tên người làm hoặc thời hạn trên âm thanh thật hay không.
3. **Hiệu quả thực thi sau nút Lưu:** Chưa chứng minh được các mục gắn nhãn `Cần hỏi lại nhóm` sau khi xuất sang Zalo/Slack/Notion có thực sự giúp các thành viên nhận việc sớm hơn ngoài đời thực hay vẫn bị trôi tin nhắn.

---

## 6. AI Support Log

Trong quá trình thực hiện Lab 19, thành viên **Phạm Quỳnh Anh (`2A202603671`)** đã sử dụng **Google Antigravity** và **ChatGPT / Codex**:
- **Khâu AI hỗ trợ hiệu quả:** Chuẩn hoá cấu trúc Comparison Contract và bảng 4 trụ cột Human–AI; dựng mã nguồn HTML/CSS/JS tự chứa cho 3 micro-prototype (`option-a-copilot.html`, `option-b-workspace.html`, `option-c-agent.html`); chạy subagent rà soát chi tiết luồng DOM/JS theo 3 persona xoay vòng để phát hiện điểm gãy tương tác.
- **Điểm sai sót của AI đã tự rà soát và chỉnh sửa:** (1) Phát hiện và sửa lỗi ở bản script đầu tiên nơi Option A báo sai đoạn `#03` không rõ người gửi (trong khi câu gốc ghi rõ *"An gửi"*) và đẩy nguyên câu ghi chú thô thay vì nội dung gợi ý vào danh sách; (2) Sửa lỗi trộn lẫn font có chân `Georgia` với font không chân và hơn 12 cỡ chữ lẻ tẻ bằng cách chuẩn hoá về một họ font `Segoe UI / Inter` cùng thang 5 cỡ chữ cố định (`12px · 13px · 14px · 18px · 26px`); (3) Chặn mọi khuynh hướng AI tự điền bừa tên người phụ trách ở `#01`/`#04` và giữ kết luận ở chuẩn mực khiêm tốn khoa học (không tuyên bố *validated*).

📄 Xem nhật ký chi tiết tại: [ai-support-log.md](ai-support-log.md)
