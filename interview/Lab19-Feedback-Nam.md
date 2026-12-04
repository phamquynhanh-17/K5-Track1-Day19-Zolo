# Lab 19 — Feedback Note: Nam

**Facilitator:** Phạm Quỳnh Anh — 2A202603671 · **Tester:** Nam · **Phiên:** 03/12/2026 (19:45 – 20:05)  
**Relevant context:** Đã xác nhận có trải qua gần đây — tuần vừa rồi nhóm 5 người họp Google Meet hơn 1 tiếng chuẩn bị demo giữa kỳ; tới thứ Ba ngồi code API đăng nhập Nam quên định dạng dữ liệu trả về phải lội Messenger tìm không ra, và tối thứ Tư sát hạn cả nhóm mới phát hiện câu nói miệng *"ai xong trước thì gom báo cáo"* khiến không ai nhận gom bài, phải thức tới hơn 1 giờ sáng làm bù.  
**Thứ tự trải nghiệm (Counterbalanced):** Option A → Option B → Option C

---

## 1. Observed — Dữ kiện hành vi & Lời nói nguyên văn (Facts trước, không suy diễn)

- **First Action (Hành động đầu tiên):**
  - **Option A:** Đọc lướt cột trái (*Bản ghi cuộc họp · Team Mây*), thấy đoạn `#01` đang có nhãn `✓ Đang chọn làm nguồn` nên bấm ngay nút `Chọn làm nguồn cho form` ở đoạn `#02 · Lan` (chưa bấm nút gọi Copilot ngay).
  - **Option B:** Nhìn khung `Workspace Biên bản nháp` bên phải đang trống, dừng mắt khoảng 2 giây giữa hai nút khởi tạo rồi bấm `✨ Tạo bản nháp từ toàn bộ ghi chú`.
  - **Option C:** Vừa mở màn hình thấy `Hàng đợi Duyệt đề xuất sau họp` (`0 đã duyệt`, `4 chờ bạn xử lý`), bấm thẳng nút `✓ Duyệt nhanh nhóm đủ căn cứ` ở mục 1.
- **Hesitation / Misunderstanding (Điểm ngập ngừng >3s & Hiểu sai mô hình tâm lý):**
  - **Option A (ngập ngừng ~5 giây):** Sau khi bấm `Chọn làm nguồn cho form` ở `#02`, Nam nhìn sang ô `Nội dung quyết định / đầu việc` bên phải chờ chữ tự nhảy sang, thấy vẫn trống nên nói: *“Ủa bấm chọn làm nguồn tưởng nó kéo chữ sang form luôn chứ, hoá ra chỉ đổi cái mục chọn ở trên à?”* rồi mới quay lại bấm `✨ Hỏi Copilot về câu này`. Khi mở hộp gợi ý của `#01`, Nam khựng thêm ~4 giây giữa 2 nút `+ Thêm thẳng vào biên bản` và `✎ Đưa sang form để sửa trước`, đồng thời lúng túng vì Copilot đề xuất loại mục là `Quyết định` nhưng nhãn cảnh báo cạnh đó lại ghi `Rõ hướng xử lý · Thiếu người nhận việc`.
  - **Option B (ngập ngừng >4 giây khi sửa inline):** Click vào ô tiêu đề thẻ `#01` gõ thêm cụm `(hỏi nhóm ai code)` rồi đảo mắt quanh thẻ tìm nút *Lưu* hoặc dấu tick xác nhận (do cơ chế tự lưu `onchange` không có nút lưu riêng trên từng thẻ). Phải bấm chuột ra ngoài vùng trắng mới thấy nút `↶ Hoàn tác (2)` trên thanh đầu trang tăng số đếm.
  - **Option C (khựng ~4–5 giây ở khu vực cảnh báo):** Lúc mới chuyển từ B sang C, mắt liếc nhầm sang trái tìm bản ghi gốc (do C đặt Hàng đợi bên trái, Bản ghi bên phải). Xuống mục `2 · Cần con người phân xử`, dừng lại ~5 giây ở thẻ `#01` vì nhãn đầu thẻ vẫn để `Quyết định` kèm nút `✓ Duyệt (Giữ 'Chưa chốt người làm')`, trong khi mới duyệt xong 3 mục khác và bấm thử `Xem trước & Lưu biên bản (3 mục đã duyệt) →` thì gặp cảnh báo vàng rằng còn 1 mục chờ xử lý sẽ không được lưu tự động.
- **Evidence Read / Ignored (Đọc hay bỏ qua căn cứ & cảnh báo):**
  - **Bỏ qua hoàn toàn ở `#02` và `#03` trên cả 3 Option:** Thấy nhãn xanh `Căn cứ rõ ràng` / `Độ tin cậy cao`, Nam **không bấm** mở trích dẫn nguồn `#02` hay `#03` lần nào.
  - **Có kiểm tra nguồn ở `#01` và `#04`:** Ở Option A bấm dòng link `🔍 Đối chiếu nguồn #01` dưới danh sách đã lưu (làm đoạn `#01` bên trái nháy vàng); ở Option B chủ động bấm `🔍 Đối chiếu nguồn #01` để kiểm tra câu gốc và đọc hộp trích dẫn mở sẵn của `#04`; ở Option C bấm `🔍 Nguồn #01` trước khi bấm sửa thẻ.
- **Help Needed (Tìm kiếm trợ giúp từ bên ngoài):**
  - **1 lần (ở Option A):** Khi xem hộp gợi ý Copilot câu `#01`, quay sang hỏi: *“Câu #01 này có chốt hướng thử cache tạm trước thứ Sáu rồi nhưng chưa biết ai làm, vậy mình nghe theo Copilot để ‘Quyết định’ hay phải đổi thành ‘Cần xác nhận’ theo đề bài?”* Sang Option B và C tự hoàn thành không hỏi thêm.
- **Correction / Recovery (Thao tác sửa lỗi & Phục hồi):**
  - **Option A:** Lỡ bấm `+ Thêm thẳng vào biên bản` ở `#01` (mang nhãn `Quyết định`), sau đó tự bấm `✎ Sửa` trên thẻ vừa lưu để đẩy ngược lên form, đổi `Phân loại mục` sang `Cần xác nhận lại với nhóm` rồi bấm `✓ Cập nhật mục này`.
  - **Option B:** Theo thói quen hay làm phần đăng nhập của nhóm, Nam mở dropdown `Người phụ trách` của `#01` chọn nhầm thành `Nam`; 3 giây sau sực nhớ quy tắc không tự gán khi ghi chú chưa nêu, liền bấm `↶ Hoàn tác (3)` trên thanh đầu trang để trả về `Chưa chốt (cần hỏi nhóm)`.
  - **Option C:** Bấm `✎ Sửa / Gán người` ở thẻ `#01`, đổi loại mục sang `Cần xác nhận`, giữ nguyên `Chưa chốt (cần hỏi nhóm)` rồi bấm `✓ Lưu & Duyệt mục này`.
- **Selected Option & Trade-offs (Phương án chọn & Trích dẫn nguyên văn):**
  - **Phương án chọn:** **Option C (Proactive Post-Meeting Agent)**
  - **Nguyên văn lời Nam:** *“Mình chốt chọn Option C nhé. Nhóm sinh viên bọn mình họp tối Chủ nhật hơn tiếng đồng hồ xong đứa nào cũng đuối rồi, bắt tự ngồi gõ hay bấm hỏi từng câu như Option A thì trăm phần trăm được hai tuần đầu rồi vứt xó y hệt cái file Google Docs của nhóm mình; kể cả Option B đỡ hơn nhưng vẫn phải có một đứa nhớ mở vào bấm nút tạo nháp. Cái Option C vừa đóng phòng họp lúc 16:45 là nó dựng sẵn hàng đợi luôn, thích nhất là mấy câu lửng lơ kiểu thử cache API chưa ai nhận hay câu ‘nếu không kịp’ nó chặn riêng xuống mục cần phân xử với giữ chữ ‘Chưa chốt’, không tự gắn bừa tên ai — có cái này thì tối thứ Tư bọn mình đã không bị cảnh 11 giờ đêm mới nháo nhác tag nhau hỏi ai gom báo cáo. Còn điểm mình chấp nhận đánh đổi là cái nút ‘Duyệt nhanh nhóm đủ căn cứ’ nhìn tiện quá đâm ra dễ làm mình lười, bấm duyệt cái rẹt mà chẳng thèm đọc lại câu gốc; nhỡ hôm nào bàn kỹ mấy thứ nhỏ nhỏ như định dạng trả về của API mà AI tóm tắt sót ý thì mình phải tự rèn thói quen bấm mở nguồn ra xem lại chứ không ỷ lại hết được.”*
- **Counter-evidence (Bằng chứng ngược giả định ban đầu):**
  - Nhóm thiết kế kỳ vọng người dùng sẽ mở `🔍 Nguồn` kiểm chứng độ chính xác trước khi bấm duyệt. Thực tế, sự kết hợp giữa nhãn xanh `Độ tin cậy cao` và nút gộp `✓ Duyệt nhanh nhóm đủ căn cứ` khiến Nam duyệt thẳng `#02` và `#03` trong ~2 giây mà không liếc sang cột bản ghi gốc lần nào.

---

## 2. Interpreted — Diễn giải sản phẩm (Tách khỏi Facts)

- Với nhóm dự án sinh viên không có người thư ký cố định, điểm gãy lớn nhất là *quên/lười khởi tạo biên bản ngay sau khi rời phòng họp online*, khiến Nam ưu tiên cơ chế chạy tự động sau họp của Option C hơn B dù thao tác sửa của B trực quan.
- Cùng giống hiện tượng ở phiên Linh, câu `#01` (*đã chốt giải pháp kỹ thuật nhưng khuyết người nhận việc*) làm bộc lộ hạn chế của việc gộp chung loại mục (`Quyết định` / `Việc cần làm`) và trạng thái bất định (`Cần xác nhận`) vào cùng một ô chọn loại trừ nhau.
- Nút duyệt hàng loạt (`Batch Approve`) đi kèm nhãn độ tin cậy màu xanh làm giảm mạnh hành vi đối chiếu câu gốc, tạo rủi ro bỏ lọt sai sót chi tiết kỹ thuật nếu câu trích dẫn gốc bị ẩn mặc định trong nút bấm.
- Ô nhập sửa trực tiếp (`onchange`) trong Option B thiếu tín hiệu xác nhận tức thời (*"Đã lưu thay đổi vào nháp"*) làm người dùng phân vân thao tác đã ăn hay chưa.

---

## 3. Decided — Đề xuất Next Change từ phiên Nam

- Tách riêng **Loại mục** (`Quyết định` / `Việc cần làm`) khỏi **Trạng thái xác nhận** (`Đã đủ căn cứ` vs `⚠️ Cần chốt người làm / điều kiện`), đồng thời hiển thị sẵn 1 dòng trích dẫn câu gốc thu gọn ngay dưới các thẻ trước khi cho phép bấm duyệt nhanh. *(Chờ đối chiếu nốt phiên Đức).*

---

## 4. Still Unproven — Ẩn số chưa chứng minh được

- Khi bản ghi âm/transcript cuộc họp thực tế dài 60 phút có nhiều câu nói đùa, ngắt lời hoặc đổi ý liên tục, liệu hàng đợi tự động của Option C có sinh quá nhiều thẻ nhiễu khiến nhóm Nam bỏ không duyệt nữa hay không.
- Các mục lưu ở trạng thái `Chưa chốt (cần hỏi nhóm)` sau khi lưu biên bản có thực sự thúc đẩy thành viên nhận việc sớm hơn ngoài đời thực hay vẫn bị trôi đến sát hạn.
