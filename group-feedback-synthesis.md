# Group Feedback Synthesis — Lab ngày 19 (Nhóm Zolo)

**Case kế thừa Ngày 17:** Meeting notes — Biên bản và chia việc tự động sau cuộc họp  
**Người điều phối:** Phạm Quỳnh Anh — `2A202603671`  
**Phiếu ghi gốc:** [prototype-feedback-2A202603671.md](prototype-feedback-2A202603671.md) ([Nam](interview/Lab19-Feedback-Nam.md) · [Linh](interview/Lab19-Feedback-Linh.md) · [Đức](interview/Lab19-Feedback-Duc.md))

---

## 1. Bảng Đối Chiếu 3 Phiên Kiểm Thử Độc Lập

| Tiêu điểm quan sát | Phiên 1: Nam (`A → B → C`) | Phiên 2: Linh (`B → C → A`) | Phiên 3: Đức (`C → A → B`) | Quy luật lặp lại / Điểm đối lập |
|---|---|---|---|---|
| **Bối cảnh thực tế xác nhận** | Nhóm ĐH 5 người họp Meet; trôi tin nhắn API trên Messenger & sát hạn không ai gom báo cáo. | Nhóm 4 người họp quán cà phê; sổ tay thiếu hướng A/B & hiểu lầm ai hỏi giảng viên (trễ 2 ngày). | Backend Dev team 6 người đang Build Phase; 2 dev tưởng người kia sửa cache API & lệch câu ẩn filter. | Cả 3/3 đều từng chịu hậu quả từ quyết định nói miệng và đầu việc khuyết người phụ trách rõ ràng. |
| **First Action (Hành động đầu tiên)** | **A:** Bấm `Chọn làm nguồn cho form` ở `#02`. **B:** Bấm `✨ Tạo bản nháp...`. **C:** Bấm `✓ Duyệt nhanh nhóm đủ căn cứ`. | **B:** Bấm `✨ Tạo bản nháp...`. **C:** Khựng 2s vì đảo cột rồi bấm `✓ Duyệt nhanh nhóm đủ căn cứ`. **A:** Bấm `Chọn làm nguồn cho form` trước. | **C:** Mắt nhìn nhóm cảnh báo trước nhưng bấm `✓ Duyệt nhanh nhóm đủ căn cứ` đầu tiên. **A:** Bấm `✨ Hỏi Copilot` ở `#01`. **B:** Bấm `✨ Tạo bản nháp...`. | **Quy luật (3/3):** Ở B và C người dùng nhận diện ngay điểm bắt đầu (<4s); ở C cả 3 đều bấm duyệt gộp nhóm đủ căn cứ trước; ở A 2/3 bấm nhầm nút `Chọn làm nguồn` trước khi gọi Copilot. |
| **Hesitation / Misunderstanding (Điểm do dự & hiểu sai)** | **A:** Tưởng `Chọn làm nguồn` tự kéo chữ sang form (~5s). **B:** Tìm nút Lưu sau khi gõ inline (>4s). **C:** Lúng túng nhãn `Quyết định` ở `#01` & gặp cảnh báo sót mục `pending` khi bấm Lưu sớm. | **B:** Dừng ~6s ở `#01` vì đổi `Phân loại` sang `Cần xác nhận` thì mất nhãn `Quyết định`. **C:** Ngập ngừng >7s không dám bấm `✓ Duyệt` ở `#01, #04` dẫn tới suýt lưu thiếu cả 2 mục. | **C:** Bấm thử Lưu khi còn 2 mục `pending`, chỉ ra lỗ hổng nút Lưu vẫn mở làm bay mất `#01, #04`; `<select>` owner cứng không gõ được `@Backend`. **A:** Thở dài ở câu `#03` vì lặp thao tác. **B:** Bấm `Stop` xong không có nút chạy tiếp; badge vàng không tự tắt khi gán tên. | **Điểm gãy chung lớn nhất (3/3):** (1) Nút Lưu ở C vẫn cho phép lưu khi còn mục cảnh báo `pending`, cộng với chữ *“Duyệt”* gây hiểu lầm là *“đã chốt xong”* làm rơi mất `#01, #04`; (2) Dropdown `Phân loại` ép chọn loại trừ giữa `Quyết định` và `Cần xác nhận` ở câu `#01`. |
| **Evidence Read / Ignored (Đọc hay bỏ qua nguồn)** | **Bỏ qua 100%** nguồn `#02, #03` ở cả A/B/C; **chỉ mở nguồn** `#01` và đọc trích dẫn `#04`. | **Bỏ qua 100%** nguồn `#02, #03` (dù `#02` giống hệt tai nạn thật của Linh); **chỉ mở nguồn** `#01` và đọc `#04`. | **Bỏ qua 100%** nguồn `#02, #03` ở C và B; **chỉ soi kỹ nguồn** `#01` và `#04`. | **Quy luật mạnh (3/3):** Nhãn xanh + nút duyệt gộp triệt tiêu hoàn toàn hành vi mở nguồn ở `#02, #03`; người dùng chỉ kiểm chứng nguồn khi thấy viền/nhãn cảnh báo vàng (`#01, #04`). |
| **Help Needed (Hỏi người điều phối)** | 1 lần ở A (hỏi cách phân loại `#01` giữa `Quyết định` và `Cần xác nhận`). | 1 lần ở B (cùng câu hỏi về nhãn `Phân loại` của `#01`). | 0 lần hỏi thao tác UI (chỉ xác nhận 1 câu về vai giả định). | Giao diện tự dẫn dắt tốt về luồng bấm, nhưng quy tắc phân loại mục `#01` gây phân vân cho 2/3 người. |
| **Correction / Recovery (Sửa lỗi & Phục hồi)** | Dùng được `✎ Sửa` trên thẻ lưu ở A, `↶ Hoàn tác` khi gán nhầm tên mình ở B, và `✎ Sửa / Gán người` ở C. | Xoá nhầm `#04` ở B, mất ~4s mới tìm thấy nút `↶ Hoàn tác` trên thanh topbar góc phải; quay lại từ modal Preview ở C để duyệt bù `#01, #04`. | Dùng thành thạo `✕ Bỏ qua` → `Khôi phục` ngay trên thẻ ở C, test nút `⏹ Stop` và `↶ Hoàn tác` ở B. | Cả 3 đều phục hồi được khi thao tác nhầm, nhưng nút `↶ Hoàn tác` đặt trên `topbar` hơi xa vùng thẻ vừa xoá ở Option B (mất ~4s tìm). |
| **Selected Option & Key Trade-off** | **Chọn C:** Chấp nhận rủi ro dễ duyệt lướt nhóm xanh để đổi lấy việc Agent chạy sẵn ngay khi tắt Meet tối muộn và chặn riêng câu thiếu người làm. | **Chọn B:** Chấp nhận tốn công đọc rà toàn bộ thẻ nháp để nhìn song song với ghi chú gốc như trang Notion, tránh tâm lý sợ bấm sót ở nút “Duyệt” của C. | **Chọn C (thứ nhì B, loại A):** Chấp nhận mở khung sửa mất thêm 1 nhịp để đổi lấy việc không phải tự khởi tạo lúc đang vội code và buộc phân xử ngoại lệ. | **Đối lập có lý do:** Nhóm họp online mệt/vội chạy sprint (Nam, Đức) nghiêng về **C**; nhóm quen ghi sổ tay về rà lại trang chung (Linh) nghiêng về **B**; cả 3/3 loại **A** cho họp dài. |
| **Counter-evidence (Trái giả định thiết kế)** | Tin lướt hoàn toàn nhóm nhãn xanh dù tuần trước vừa bị quên chi tiết định dạng API. | Không mở kiểm tra câu gốc `#02` hỏi giảng viên dù vừa vấp đúng lỗi đó tuần trước. | Dev kỹ thuật không hề muốn kiểm soát từng dòng (loại A); đồng thời chỉ ra việc không lưu mục `pending` ở C gây rủi ro mất dấu bug. | Nhãn “Độ tin cậy cao” không thúc đẩy kiểm chứng mà kích hoạt *tin lướt cục bộ*; cơ chế giữ `pending` nếu cho phép bấm Lưu sớm lại gây *bỏ sót âm thầm*. |

---

## 2. Quy Luật Hành Vi Lặp Lại (Behavioral Patterns)

1. **Quy luật 1 — “Tín nhiệm mù ở nhãn xanh, cảnh giác cao ở nhãn vàng” (3/3 người):** Cả Nam, Linh và Đức đều không mở nguồn trích dẫn ở `#02` và `#03` khi thấy badge xanh (`✓ Căn cứ rõ ràng` / `Độ tin cậy cao`) — đặc biệt ở Option C cả 3 đều bấm `✓ Duyệt nhanh nhóm đủ căn cứ` trong ~2 giây. Ngược lại, 3/3 người đều dừng lại đọc kỹ trích dẫn và kiểm tra câu gốc ở `#01` và `#04` nhờ viền cảnh báo vàng.
2. **Quy luật 2 — Xung đột nhãn “Duyệt” và lỗ hổng rơi mất mục chưa chốt khi Lưu (3/3 người):** Ở khu vực cảnh báo (`#01` khuyết người làm, `#04` câu giả định), từ ngữ `✓ Duyệt` làm người dùng e ngại vì hiểu *“Duyệt = xác nhận thông tin đã chốt xong”* (Linh không dám bấm dẫn tới lưu thiếu mất 2 mục; Nam và Đức bấm thử nút Lưu sớm và phát hiện nút `✓ Xác nhận lưu biên bản` vẫn mở cho phép lưu biên bản thiếu mất 2 vấn đề quan trọng nhất).
3. **Quy luật 3 — Xung đột nhận thức khi gộp “Loại mục” và “Trạng thái Cần xác nhận” vào chung 1 ô chọn (3/3 người):** Với câu `#01` (*“thử cache tạm trước demo thứ Sáu”*), cả 3 người đều nhận định đây là một quyết định/hướng làm kỹ thuật nhưng đang khuyết người nhận việc; việc ép chọn 1 trong 3 giá trị loại trừ nhau (`Quyết định` / `Việc cần làm` / `Cần xác nhận`) gây ngập ngừng 4–6 giây và phát sinh 2/3 câu hỏi cho người điều phối.

---

## 3. Quyết Định MỘT Thay Đổi Tiếp Theo Duy Nhất (One Next Change)

### Phát biểu chuẩn mực kết luận khoa học
Với **Hypothesis Problem** về việc thành viên khó xác định lại quyết định, người phụ trách và hạn sau cuộc họp do thông tin nói miệng hoặc chưa chốt rõ, nhóm đã thử nghiệm ba hướng giải quyết đối lập (A — In-line Copilot, B — Co-creation Workspace, C — Proactive Agent). Người dùng thực tế đã thao tác **bấm duyệt gộp rất nhanh các đề xuất có nhãn đủ căn cứ mà không mở nguồn, nhưng chần chừ 4–7 giây ở các mục thiếu người nhận (`#01`) và câu điều kiện mơ hồ (`#04`)** và gặp trở ngại lớn nhất ở **việc chữ “Duyệt” gây hiểu lầm là đã chốt xong khiến họ bỏ qua không bấm và suýt lưu biên bản làm rơi mất các điểm cần hỏi lại nhóm, đồng thời ô Phân loại ép chọn loại trừ giữa “Quyết định” và “Cần xác nhận”**.

👉 **Do đó, ở vòng phát triển tiếp theo nhóm quyết định thực hiện ĐÚNG MỘT Next Change trọng tâm:**
> **Thiết kế lại cơ chế “Khoá cổng Phân xử Bất định (Mandatory Ambiguity Resolution)” trên luồng hậu họp:**
> 1. **Tách độc lập hai chiều thông tin trên mỗi thẻ:** Giữ trường `Loại mục` chỉ gồm `Quyết định` hoặc `Việc cần làm`, và tách riêng cờ trạng thái `⚠️ Cần nhóm xác nhận (Thiếu người làm / Điều kiện chưa chốt)` (tự động cập nhật tắt/bật khi người dùng gán hoặc bỏ trống người phụ trách).
> 2. **Khoá nút `Xác nhận lưu biên bản` cho tới khi không còn mục cảnh báo nào bị bỏ lửng (`pending > 0`):** Thay nút `✓ Duyệt` dễ hiểu lầm ở khu vực cảnh báo bằng 2 nút hành động tường minh kết quả đầu ra: **`📌 Giữ vào biên bản (Đưa vào mục Cần hỏi lại nhóm)`** và **`✕ Loại bỏ khỏi biên bản`**.

- **Bằng chứng dẫn tới quyết định:**
  - *Phiên Linh (`Option C` & `B`):* Dừng >7 giây không dám bấm `✓ Duyệt` ở `#01, #04`, bấm Lưu làm rơi mất cả 2 mục khỏi Preview (*“À chết, không bấm Duyệt là nó vứt luôn khỏi biên bản chứ không phải giữ lại để hỏi nhóm!”*); dừng ~6 giây hỏi người điều phối vì đổi `#01` sang `Cần xác nhận` làm mất nhãn `Quyết định`.
  - *Phiên Đức (`Option C`):* Bấm thử Lưu ngay sau khi duyệt nhóm đủ căn cứ và chỉ thẳng lỗi bỏ sót âm thầm (*“Ủa thế này ông nào họp xong vội bấm lưu luôn là bay sạch con bug cache API `#01` khỏi biên bản à?”*).
  - *Phiên Nam (`Option A, B, C`):* Cũng khựng 4–5 giây ở `#01` trên cả 3 bản và hỏi người điều phối về mâu thuẫn giữa nhãn `Quyết định` và trạng thái thiếu người nhận việc.

---

## 4. Những Ẩn Số Chưa Được Chứng Minh (Still Unproven)

1. **Khả năng chịu nhiễu trên bản ghi âm/transcript dài thực tế:** Cả 3 phiên mới thử trên 4 câu ghi chú ngắn gọn; chưa chứng minh được khi cuộc họp kéo dài 45–90 phút có nói chen ngang, đùa cợt hoặc 15–20 câu nói lửng lơ thì người dùng có bị quá tải hàng đợi phân xử (*triage fatigue*) hay không.
2. **Rủi ro sai sót ngầm ở nhóm “Đủ căn cứ” (False-positive confidence):** Vì 3/3 người dùng đều duyệt gộp `#02, #03` mà không bấm mở câu gốc, nhóm chưa kiểm chứng được người dùng có phát hiện được lỗi nếu AI trích xuất nhầm tên người nhận hoặc nhầm giờ hạn nhưng vẫn gắn nhầm nhãn xanh hay không.
3. **Hiệu quả khép vòng hành động sau khi lưu biên bản:** Prototype dừng ở bước lưu biên bản mô phỏng; chưa chứng minh được các mục gắn cờ `Cần hỏi lại nhóm` sau khi xuất ra Zalo/Slack/Notion có thực sự giúp nhóm chốt được người nhận việc sớm hơn ngoài đời thực hay vẫn bị trôi tin nhắn như cũ.
