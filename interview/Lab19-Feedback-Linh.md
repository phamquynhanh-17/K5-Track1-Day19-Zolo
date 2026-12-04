# Lab 19 — Feedback Note: Linh

**Facilitator:** Phạm Quỳnh Anh — 2A202603671 · **Tester:** Linh · **Phiên:** 03/12/2026 (20:15 – 20:35)  
**Relevant context:** Đã xác nhận có trải qua gần đây — tuần trước nhóm 4 người họp trực tiếp ở quán cà phê xong bị thiếu chi tiết hướng A/B trong sổ tay phải gọi hỏi lại, đồng thời Linh và nhóm trưởng hiểu nhầm ai là người nhắn hỏi giảng viên về số mẫu khảo sát làm cả nhóm trễ gần 2 ngày.  
**Thứ tự trải nghiệm (Counterbalanced):** Option B → Option C → Option A

---

## 1. Observed — Dữ kiện hành vi & Lời nói nguyên văn (Facts trước, không suy diễn)

- **First Action (Hành động đầu tiên):**
  - **Option B:** Đọc lướt 4 đoạn ở cột trái (*Bản ghi cuộc họp gốc · Team Mây*) khoảng 4 giây, sau đó bấm ngay nút tím `✨ Tạo bản nháp từ toàn bộ ghi chú` ở giữa khung phải (không bấm nút `✎ Tự lập thủ công`).
  - **Option C:** Khựng lại khoảng 2 giây khi thấy bố cục đảo cột (Hàng đợi nằm bên trái, Bản ghi gốc bên phải), rồi bấm ngay nút `✓ Duyệt nhanh nhóm đủ căn cứ` ở đầu mục 1.
  - **Option A:** Ở đoạn `#02` bên trái, bấm nút `Chọn làm nguồn cho form` trước, nhìn sang ô `Nội dung quyết định / đầu việc` bên phải thấy vẫn trống nên mới quay lại bấm `✨ Hỏi Copilot về câu này`.
- **Hesitation / Misunderstanding (Điểm ngập ngừng >3s & Hiểu sai mô hình tâm lý):**
  - **Option B (dừng ~6 giây ở thẻ `#01`):** Ngập ngừng ở ô chọn `Phân loại` của thẻ `#01` (*"Thử cache tạm cho API đăng nhập..."*) vì dropdown chỉ cho chọn 1 trong 3 nhãn (`Quyết định` / `Việc cần làm` / `Cần xác nhận`). Linh nói thành tiếng: *“Ủa cái cache tạm này nhóm chốt thử rồi nên là Quyết định chứ, chỉ thiếu người code thôi, giờ đổi Phân loại sang Cần xác nhận thì mất chữ Quyết định à?”* Khi thử đổi dropdown sang `Cần xác nhận`, badge cảnh báo phía trên thẻ vẫn giữ nguyên câu cũ `⚠️ Thiếu người nhận việc trong bản ghi` khiến Linh nhìn lại 2 lần xem thao tác đã nhận chưa.
  - **Option C (ngập ngừng >7 giây ở mục `2 · Cần con người phân xử`):** Không dám bấm nút `✓ Duyệt (Giữ 'Chưa chốt người làm')` ở `#01` và `✓ Duyệt ở mục 'Cần xác nhận'` ở `#04` vì hiểu chữ *"Duyệt"* nghĩa là xác nhận việc đó đã chốt xong hoàn toàn. Linh bấm thẳng `Xem trước & Lưu biên bản (2 mục đã duyệt) →`; đến khi cửa sổ Preview hiện cảnh báo vàng rằng còn 2 đề xuất chờ xử lý không được đưa vào biên bản thì mới thốt lên: *“À chết, không bấm Duyệt là nó vứt luôn khỏi biên bản chứ không phải giữ lại để hỏi nhóm!”*
  - **Option A (ngập ngừng ~4 giây):** Tưởng nút `Chọn làm nguồn cho form` sẽ tự động chép nháp câu ghi chú sang ô nhập liệu, nhưng thực tế chỉ đổi mỗi ô chọn mã đoạn nguồn (`#02`). Tới câu thứ 3 phải cuộn chuột xuống dưới form 5 ô nhập mới kiểm tra được danh sách mục vừa thêm.
- **Evidence Read / Ignored (Đọc hay bỏ qua căn cứ & cảnh báo):**
  - **Có đọc ở thẻ viền vàng:** Ở Option B, đọc kỹ hộp trích dẫn mở sẵn của `#04` và chủ động bấm `🔍 Đối chiếu nguồn #01`, nhìn sang câu gốc tô sáng bên trái để dò xem có tên thành viên nào bị sót không.
  - **Bỏ qua hoàn toàn ở thẻ nhãn xanh:** Dù câu `#02` (*Lan hỏi cô số mẫu khảo sát*) giống hệt sự cố trễ việc của nhóm Linh tuần trước, cả ở Option B lẫn Option C Linh đều **không bấm** `🔍 Đối chiếu nguồn #02` hay `#03` lần nào mà tin thẳng vào nhãn xanh `✓ Căn cứ rõ ràng` / `Độ tin cậy cao`.
- **Help Needed (Tìm kiếm trợ giúp từ bên ngoài):**
  - **1 lần (ở Option B):** Quay sang hỏi người điều phối: *“Câu API đăng nhập này có quyết định thử cache rồi nhưng chưa có người nhận, mình để nguyên Phân loại là ‘Quyết định’ kèm ‘Chưa chốt (cần hỏi nhóm)’ hay bắt buộc phải gạt sang ‘Cần xác nhận’ vậy?”* (Người điều phối hỏi dội ngược lại theo quy tắc để Linh tự quyết).
- **Correction / Recovery (Thao tác sửa lỗi & Phục hồi):**
  - **Option B:** Bấm nhầm `✕ Loại bỏ mục này` trên thẻ `#04` (tưởng là nút đóng dòng cảnh báo). Mắt tìm nút khôi phục quanh vùng thẻ vừa xoá mất khoảng 4 giây, sau đó mới nhìn lên thanh điều hướng trên cùng góc phải và bấm `↶ Hoàn tác (3)` để lấy lại thẻ `#04`. Gõ sửa thêm ô `Thời hạn` của `#01` thành `"Trước 10:00 Thứ Sáu (Demo)"` rồi lưu biên bản.
  - **Option C:** Từ cửa sổ Preview bấm `Quay lại hàng đợi`, mở thử `✎ Sửa / Gán người` ở `#01` rồi bấm `Huỷ` vì không có căn cứ gán bừa tên, sau đó bấm duyệt cả `#01` (giữ `Chưa chốt`) và `#04` (ở mục `Cần xác nhận`) rồi mới lưu lại đủ 4 mục.
  - **Option A:** Với `#01` và `#02` bấm `+ Thêm thẳng vào biên bản`; riêng `#04` bấm `✎ Đưa sang form để sửa trước`, viết lại nội dung thành câu hỏi cụ thể cho nhóm rồi bấm `+ Thêm vào biên bản`.
- **Selected Option & Trade-offs (Phương án chọn & Trích dẫn nguyên văn):**
  - **Phương án chọn:** **Option B (Co-creation Workspace)**
  - **Nguyên văn lời Linh:** *“Mình chọn bản B. Kiểu nhóm mình đi họp quán cà phê về ai cũng lười cập nhật Notion, bản A bắt bấm hỏi từng câu rồi điền form lẻ tẻ thế này gặp hôm họp tiếng rưỡi chắc mình bỏ cuộc luôn. Bản C nhìn thì nhanh thật nhưng chữ ‘Duyệt’ làm mình bị rén — nãy suýt nữa mình lưu thiếu mất 2 câu chưa rõ vì tưởng chưa chốt thì không được bấm Duyệt, với lại nó duyệt lướt một cục dễ làm mình ỷ y không đọc lại chữ gốc. Bản B vừa bấm một phát ra hết khung nháp giống trang Notion để mình nhìn song song với ghi chú bên trái, chỗ nào lấn cấn có viền vàng để mình tự sửa tay từng ô, mất công đọc rà lại một lượt nhưng yên tâm đem gửi vào Zalo nhóm hơn.”*
- **Counter-evidence (Bằng chứng ngược giả định ban đầu):**
  - Ngược với kỳ vọng rằng người từng bị trễ việc vì hiểu nhầm phân công sẽ mở căn cứ kiểm tra kỹ các đầu việc quan trọng, Linh không hề bấm mở nguồn `#02` và `#03` khi thấy nhãn xanh `Căn cứ rõ ràng`, thậm chí ở Option C bấm duyệt gộp cả 2 mục trong chưa tới 2 giây.

---

## 2. Interpreted — Diễn giải sản phẩm (Tách khỏi Facts)

- Không gian đồng biên tập hai cột (Option B) khớp với mô hình làm việc *"ghi nhanh ở quán cà phê → về rà lại thành trang chung"* của nhóm sinh viên: giảm rào cản lười gõ lại từ đầu của Option A nhưng vẫn giữ người dùng đọc qua từng thẻ hơn là cơ chế bấm duyệt hàng đợi của Option C.
- Nhãn nút `✓ Duyệt` ở khu vực cảnh báo của Option C gây xung đột mô hình tâm lý: người dùng hiểu *"Duyệt = đã chốt xong"*, nên có xu hướng bỏ qua không bấm ở các mục còn mơ hồ, dẫn tới rủi ro vô tình làm rơi mất chính những điểm cần hỏi lại nhóm khi xuất biên bản.
- Việc gộp chung `Cần xác nhận` làm một giá trị loại trừ với `Quyết định` và `Việc cần làm` trong cùng một dropdown `Phân loại` gây lúng túng cho những mục vừa đã chốt hướng làm vừa thiếu người phụ trách (như `#01`).
- Đặt nút `↶ Hoàn tác` trên thanh `topbar` toàn cục khiến người dùng mất 3–4 giây tìm kiếm khi vừa xoá nhầm một thẻ ở giữa vùng làm việc.

---

## 3. Decided — Đề xuất Next Change từ phiên Linh

- Tách cờ trạng thái **“Cần nhóm xác nhận”** ra khỏi trường loại mục (`Quyết định` / `Việc cần làm`), đồng thời đổi nhãn nút ở các mục bất định từ *“Duyệt”* sang *“Đưa vào biên bản (Gắn cờ Cần xác nhận)”* và đặt thêm nút `Hoàn tác` cục bộ ngay trên thông báo sau khi xoá thẻ. *(Chờ đối chiếu cùng phiên Nam và Đức trước khi khoá 1 Next Change duy nhất của nhóm).*

---

## 4. Still Unproven — Ẩn số chưa chứng minh được

- Với một buổi họp thực tế kéo dài 60–90 phút sinh ra 15–25 dòng ghi chú viết tắt lộn xộn thay vì 4 câu ngắn gọn, người dùng có còn đủ kiên nhẫn rà từng thẻ trong Option B hay sẽ mỏi mắt và bỏ sót cảnh báo?
- Sau khi lưu biên bản có gắn nhãn `Chưa chốt (cần hỏi nhóm)`, các thành viên khác trong nhóm Zalo/Notion có thực sự phản hồi nhận việc nhanh hơn so với cách nhắn hỏi miệng hiện tại hay không.
