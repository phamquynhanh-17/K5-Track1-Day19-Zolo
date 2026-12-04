# Lab 19 — Feedback Note: Đức

**Facilitator:** Phạm Quỳnh Anh — 2A202603671 · **Tester:** Đức · **Phiên:** 03/12/2026 (21:00 – 21:20)  
**Relevant context:** Đã xác nhận có trải qua sát sườn — đang là Backend Developer trong team sản phẩm 6 người chạy nước rút giai đoạn Build Phase trước buổi demo; sprint vừa rồi gặp đúng cảnh 2 backend tưởng người kia đã nhận sửa lỗi API chậm và phải sửa lại giao diện phút chót vì câu nói miệng *"nếu không kịp thì ẩn bộ lọc nâng cao"*.  
**Thứ tự trải nghiệm (Counterbalanced):** Option C → Option A → Option B

---

## 1. Observed — Dữ kiện hành vi & Lời nói nguyên văn (Facts trước, không suy diễn)

- **First Action (Hành động đầu tiên):**
  - **Option C:** Mắt quét qua banner đầu trang rồi dừng ngay ở dòng tiêu đề cam `2 · Cần con người phân xử · Agent không tự suy diễn (2)`, nhưng cú bấm chuột đầu tiên là nút `✓ Duyệt nhanh nhóm đủ căn cứ` ở mục 1 để giải quyết gọn 2 việc rõ ràng của Lan và An trước.
  - **Option A:** Nhìn sang cột phải thấy `0 mục đã ghi` và form 5 trường trống, không gõ tay vào form mà quay sang cột trái ở đoạn `#01` bấm nút `✨ Hỏi Copilot về câu này`.
  - **Option B:** Nhìn khung bên phải đang ở trạng thái `Chưa có bản nháp`, bấm ngay nút tím `✨ Tạo bản nháp từ toàn bộ ghi chú`.
- **Hesitation / Misunderstanding (Điểm ngập ngừng >3s & Hiểu sai mô hình tâm lý):**
  - **Option C:**
    1. Khựng ~4 giây khi đối chiếu hai cột vì cột phải xếp `#01 → #02 → #03 → #04`, còn hàng đợi cột trái đẩy `#02, #03` lên trên và dồn `#01, #04` xuống dưới.
    2. Ngay sau khi bấm `✓ Duyệt nhanh nhóm đủ căn cứ` (`2 đã duyệt`, `2 chờ bạn xử lý`), bấm thử luôn `Xem trước & Lưu biên bản (2 mục đã duyệt) →`. Thấy cửa sổ Preview hiện cảnh báo vàng nhưng nút `✓ Xác nhận lưu biên bản` vẫn cho phép bấm, Đức nhíu mày nói: *“Ủa thế này ông nào họp xong vội bấm lưu luôn là bay sạch con bug cache API `#01` khỏi biên bản à?”* rồi bấm `Quay lại hàng đợi`.
    3. Mở `✎ Sửa / Gán người` ở thẻ `#01` định gõ ghi chú `@Backend xác nhận`, nhưng ô `Người phụ trách` là thẻ `<select>` đóng cứng 5 lựa chọn cố định không cho nhập tự do.
  - **Option A:** Tới câu `#03` bắt đầu thở dài vì phải lặp lại chuỗi bấm hỏi Copilot → chờ đọc → bấm thêm cho từng câu: *“Họp thật 45 phút có 50 câu ghi chú mà ngồi bấm từng nhát thế này thì thà tự gõ nhanh hơn.”* Ngoài ra ở `#01`, khi bấm `✎ Đưa sang form để sửa trước` rồi bấm `+ Thêm vào biên bản`, hộp `.copilot-popover` bên cột trái vẫn mở nguyên làm Đức khựng lại nhìn bộ đếm xem đã lưu chưa hay sắp bấm trùng.
  - **Option B:** Khi thanh tiến trình đang chạy `⏳ AI đang phân tích đoạn #02 / #04...`, Đức bấm thử nút đỏ `⏹ Dừng sinh nháp (Stop)`. Hệ thống giữ lại 2 thẻ đầu nhưng không có nút *Chạy tiếp phần còn lại* mà chỉ có nút `↻ Sinh lại nháp gốc` (chạy lại từ đầu). Khi thử đổi `Người phụ trách` của `#01` sang `Nam`, nhãn vàng `⚠️ Thiếu người nhận việc trong bản ghi` trên đầu thẻ vẫn giữ nguyên không tự mất đi.
- **Evidence Read / Ignored (Đọc hay bỏ qua căn cứ & cảnh báo):**
  - **Bỏ qua ở `#02` và `#03`:** Ở cả Option C và Option B, Đức không mở `🔍 Nguồn #02` hay `#03` mà lướt thẳng qua khi thấy nhãn xanh và tên người làm + giờ cụ thể.
  - **Đọc kỹ ở `#01` và `#04`:** Chủ động bấm `🔍 Nguồn #01` (Option C) và `🔍 Đối chiếu nguồn #01` (Option B) để dò câu gốc xem có tên dev nào phát biểu không; bấm `🔍 Nguồn #04` ở Option C để xác thực chữ *"Nếu không kịp"* và đọc hộp trích dẫn mở sẵn ở Option B. Ở Option A có bấm thử 1 lần link `🔍 Đối chiếu nguồn #04` dưới thẻ đã lưu.
- **Help Needed (Tìm kiếm trợ giúp từ bên ngoài):**
  - **0 lần hỏi cách dùng giao diện.** Chỉ xác nhận ngắn 1 câu về vai đóng giả định ở Option C trước khi giữ nguyên `Chưa chốt (cần hỏi nhóm)` cho `#01`.
- **Correction / Recovery (Thao tác sửa lỗi & Phục hồi):**
  - **Option C:** Ở `#01`, bấm `✎ Sửa / Gán người`, đổi `Phân loại` từ `Quyết định` sang `Cần xác nhận` (vì mới nói *"thử cache"* và chưa ai nhận), giữ `Chưa chốt (cần hỏi nhóm)` rồi bấm `✓ Lưu & Duyệt mục này`. Ở `#04`, thử bấm `✕ Bỏ qua` rồi bấm `Khôi phục` ngay trên thẻ, sau đó chọn nút cam `✓ Duyệt ở mục 'Cần xác nhận'` rồi lưu đủ 4 mục.
  - **Option A:** Dùng `✎ Đưa sang form để sửa trước` cho `#01` để đổi sang `Cần xác nhận lại với nhóm`; dùng `+ Thêm thẳng vào biên bản` cho 3 câu còn lại; thử bấm `↶ Hoàn tác` 1 lần trên thanh đầu trang.
  - **Option B:** Sau khi thử nút `Stop`, bấm `↻ Sinh lại nháp gốc` để lấy đủ 4 thẻ; thử bấm `✕ Loại bỏ mục này` ở `#04`, thấy thẻ biến mất hoàn toàn nên nhìn lên thanh đầu trang bấm `↶ Hoàn tác` để khôi phục, đổi `#01` sang `Cần xác nhận` rồi lưu.
- **Selected Option & Trade-offs (Phương án chọn & Trích dẫn nguyên văn):**
  - **Phương án chọn:** **Option C (Proactive Post-Meeting Agent)** *(xếp thứ nhì là Option B, loại Option A)*
  - **Nguyên văn lời Đức:** *“Mình chọn Option C. Đang giai đoạn cày code sát ngày demo, họp xong lúc 4h45 chiều chẳng ông dev nào rảnh ngồi bấm hỏi AI từng câu như bản A, mà bản B tuy sửa trực tiếp trên thẻ sướng tay hơn nhưng nó đổ cả 4 câu vào nháp sẵn — nhỡ đứa nào vội bấm Lưu biên bản luôn là mấy câu mập mờ kiểu ‘thử cache tạm’ chưa ai nhận hay ‘nếu không kịp ẩn filter’ lại trôi tuột vào biên bản y hệt vụ tuần trước bọn mình dính. Mình chấp nhận đánh đổi ở bản C là sửa từng mục hơi mất thêm nhịp mở khung sửa, thứ tự câu bị đảo và mình dễ duyệt lướt đám việc ‘đủ căn cứ’ mà không thèm mở nguồn đọc lại, miễn là nó chạy sẵn ngay khi đóng phòng họp và tách riêng mấy cục nợ thiếu người làm ra bắt con người phải bấm phân xử mới cho vào biên bản.”*
- **Counter-evidence (Bằng chứng ngược giả định ban đầu):**
  - Ngược kỳ vọng rằng lập trình viên vừa gặp sự cố lệch thông tin sẽ thích tự kiểm soát từng câu như Option A hoặc mở kiểm tra nguồn từng dòng: Đức loại Option A ngay và duyệt gộp `#02, #03` không mở nguồn — anh chỉ muốn dồn sự chú ý vào xử lý **các điểm ngoại lệ (exceptions)**.
  - Ngược kỳ vọng rằng quy tắc *"chỉ lưu mục đã bấm Duyệt"* của Option C luôn an toàn: Đức phát hiện nếu người dùng bấm duyệt nhanh nhóm đủ căn cứ rồi bấm Lưu luôn (bỏ qua dòng cảnh báo vàng), 2 điểm rủi ro nhất cuộc họp (`#01`, `#04`) sẽ bị rơi mất âm thầm khỏi biên bản.

---

## 2. Interpreted — Diễn giải sản phẩm (Tách khỏi Facts)

- Trong môi trường chạy sprint/build phase tốc độ cao, chi phí chuyển ngữ cảnh sau cuộc họp rất lớn; cơ chế tự động gom việc sau họp và phân tầng ngoại lệ (Option C) khớp với tư duy review code/triage bug của dân kỹ thuật.
- Lỗ hổng thiết kế lớn nhất nằm ở ranh giới giữa trạng thái `pending` và hành động `Lưu biên bản`: chặn tự động lưu mục mơ hồ là đúng về mặt an toàn AI, nhưng nếu vẫn cho bấm Lưu khi chưa phân xử xong hàng đợi thì lại biến thành lỗi **bỏ sót âm thầm (silent omission)**.
- Trạng thái nhãn cảnh báo trên thẻ nháp (Option B) cần phản hồi động (reactive) khi người dùng đã cập nhật người phụ trách, tránh giữ cảnh báo cũ gây hiểu nhầm hệ thống bị đơ.

---

## 3. Decided — Đề xuất Next Change từ phiên Đức

- Vô hiệu hoá nút `Xác nhận lưu biên bản` ở Option C khi vẫn còn đề xuất ở khu vực `Cần con người phân xử` chưa được chọn hướng xử lý (bắt buộc chọn rõ *“Giữ vào mục Cần xác nhận”* hoặc *“Loại bỏ”*), đồng thời cho phép nhập linh hoạt nhóm/vai trò cần hỏi ở ô `Người phụ trách`.

---

## 4. Still Unproven — Ẩn số chưa chứng minh được

- Nếu cuộc họp kỹ thuật kéo dài 45 phút sinh ra 15–20 câu thảo luận nửa vời bị đẩy hết vào khu vực `Cần con người phân xử`, người dùng có bị quá tải hàng đợi (triage fatigue) hay không.
- Độ chính xác thực tế của nhóm *"Đủ căn cứ"*: vì người dùng có xu hướng duyệt gộp không mở nguồn ở nhóm này, hậu quả sẽ ra sao nếu AI trích xuất nhầm tên người nói hoặc nhầm giờ hạn trên dữ liệu âm thanh thật.
