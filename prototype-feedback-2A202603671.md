# Prototype Feedback Notes — Mã học viên: 2A202603671

**Người điều phối (Facilitator):** Phạm Quỳnh Anh — `2A202603671`  
**Nhóm:** Zolo · **Case kế thừa Ngày 17:** Meeting notes — Biên bản và chia việc tự động sau cuộc họp  
**Bộ Prototype kiểm thử:** [Option A](prototype/option-a-copilot.html) · [Option B](prototype/option-b-workspace.html) · [Option C](prototype/option-c-agent.html)

> Do nhóm hiện có 1 thành viên (`2A202603671`), tệp này ghi nhận trọn vẹn kết quả cả **3 phiên kiểm thử độc lập** do chính học viên điều phối với 3 người dùng từng tham gia phỏng vấn ở Ngày 17 (áp dụng đảo thứ tự xoay vòng Counterbalancing: `Nam: A→B→C`, `Linh: B→C→A`, `Đức: C→A→B`). Bản chi tiết từng phiên cũng được tách riêng tại [Lab19-Feedback-Nam.md](interview/Lab19-Feedback-Nam.md), [Lab19-Feedback-Linh.md](interview/Lab19-Feedback-Linh.md) và [Lab19-Feedback-Duc.md](interview/Lab19-Feedback-Duc.md).

---

## Kịch bản chung áp dụng cho cả 3 phiên

- **Relevant Context Question (đầu phiên ≤ 2 phút):** *“Gần đây bạn có từng gặp khó khăn khi tìm lại quyết định, người phụ trách hoặc thời hạn sau một cuộc họp nhóm không?”*
- **Outcome Task (giao đồng nhất cho cả A, B, C — không chỉ nút, không giải thích icon):** *“Từ ghi chú cuộc họp của Team Mây, hãy thử sử dụng từng phương án thiết kế để lập danh sách quyết định và việc cần làm. Giữ đúng người phụ trách và thời hạn đã được nêu rõ; với ý còn mơ hồ hoặc thiếu căn cứ, hãy đánh dấu Cần xác nhận. Rà soát rồi lưu biên bản.”*

---

## Phiên 1 — Tester: Nam (Thứ tự: A → B → C)

- **Thời gian:** 03/12/2026 (19:45 – 20:05)
- **Xác thực bối cảnh:** Có — tuần trước nhóm 5 người họp Google Meet chuẩn bị demo giữa kỳ; thứ Ba Nam quên định dạng API phải lội Messenger tìm không thấy, tối thứ Tư sát hạn mới phát hiện không ai nhận gom báo cáo nên phải thức tới hơn 1h sáng làm bù.

### 1. Observed (Dữ kiện quan sát & Quote nguyên văn)
- **First Action:** Ở **A**, bấm `Chọn làm nguồn cho form` tại đoạn `#02` trước khi bấm gọi Copilot; ở **B**, bấm ngay `✨ Tạo bản nháp từ toàn bộ ghi chú`; ở **C**, bấm thẳng `✓ Duyệt nhanh nhóm đủ căn cứ`.
- **Hesitation / Misunderstanding:**
  - *Ở A (~5s):* Tưởng nút `Chọn làm nguồn cho form` sẽ tự kéo chữ sang ô nhập bên phải nhưng ô vẫn trống (*“Ủa bấm chọn làm nguồn tưởng nó kéo chữ sang form luôn chứ, hoá ra chỉ đổi cái mục chọn ở trên à?”*). Khựng thêm ~4s trong hộp gợi ý `#01` vì Copilot xếp loại `Quyết định` nhưng cảnh báo vàng ghi `Thiếu người nhận việc`.
  - *Ở B (>4s):* Gõ sửa tiêu đề thẻ `#01` rồi đảo mắt tìm nút Lưu trên thẻ (do ô input lưu ngầm bằng `onchange` không báo xác nhận).
  - *Ở C (~5s):* Liếc nhầm hướng cột bản ghi gốc lúc mới mở; phân vân ở thẻ `#01` vì nhãn đầu thẻ là `Quyết định` thay vì `Cần xác nhận`; khi duyệt 3 mục rồi bấm thử `Xem trước & Lưu biên bản` thì gặp hộp cảnh báo vàng báo còn 1 mục `pending` chưa lưu.
- **Evidence Read / Ignored:** **Bỏ qua 100%** nút mở nguồn ở `#02`, `#03` trên cả 3 bản khi thấy nhãn xanh. **Chỉ mở nguồn** ở `#01` (cả A, B, C) và đọc hộp trích dẫn mở sẵn của `#04` (ở B).
- **Help Needed:** 1 lần ở Option A — hỏi câu `#01` nên giữ nhãn `Quyết định` theo Copilot hay đổi sang `Cần xác nhận` vì chưa có người nhận.
- **Correction / Recovery:** Ở **A**, lỡ bấm `+ Thêm thẳng vào biên bản` cho `#01` rồi tự bấm `✎ Sửa` đẩy lên form đổi thành `Cần xác nhận lại với nhóm`. Ở **B**, chọn nhầm `Người phụ trách = Nam` theo thói quen rồi bấm `↶ Hoàn tác` trên topbar trả về `Chưa chốt`. Ở **C**, bấm `✎ Sửa / Gán người` đổi `#01` sang `Cần xác nhận` rồi lưu.
- **Selected Option & Trade-off:** Chọn **Option C**.
  > **Quote nguyên văn:** *“Mình chốt chọn Option C nhé. Nhóm sinh viên bọn mình họp tối Chủ nhật hơn tiếng đồng hồ xong đứa nào cũng đuối rồi, bắt tự ngồi gõ hay bấm hỏi từng câu như Option A thì trăm phần trăm được hai tuần đầu rồi vứt xó y hệt cái file Google Docs của nhóm mình; kể cả Option B đỡ hơn nhưng vẫn phải có một đứa nhớ mở vào bấm nút tạo nháp. Cái Option C vừa đóng phòng họp lúc 16:45 là nó dựng sẵn hàng đợi luôn, thích nhất là mấy câu lửng lơ kiểu thử cache API chưa ai nhận hay câu ‘nếu không kịp’ nó chặn riêng xuống mục cần phân xử với giữ chữ ‘Chưa chốt’, không tự gắn bừa tên ai... Còn điểm mình chấp nhận đánh đổi là cái nút ‘Duyệt nhanh nhóm đủ căn cứ’ nhìn tiện quá đâm ra dễ làm mình lười, bấm duyệt cái rẹt mà chẳng thèm đọc lại câu gốc.”*
- **Counter-evidence:** Nhãn xanh `Độ tin cậy cao` cộng với nút duyệt nhanh khiến Nam không kiểm tra nguồn `#02, #03` dù tuần trước vừa bị quên chi tiết định dạng API.

### 2. Interpreted
- Rào cản *quên khởi tạo biên bản ngay sau khi tắt phòng họp* khiến Nam chọn cơ chế hậu họp tự động (C). Tuy nhiên việc ép chọn loại trừ giữa `Quyết định` và `Cần xác nhận` gây bối rối cho mục `#01` (đã chốt hướng làm nhưng khuyết owner).

---

## Phiên 2 — Tester: Linh (Thứ tự: B → C → A)

- **Thời gian:** 03/12/2026 (20:15 – 20:35)
- **Xác thực bối cảnh:** Có — tuần trước họp nhóm 4 người ở quán cà phê xong ghi sổ tay thiếu hướng A/B và hiểu nhầm với trưởng nhóm ai nhắn hỏi cô số mẫu khảo sát, làm trễ tiến độ gần 2 ngày.

### 1. Observed (Dữ kiện quan sát & Quote nguyên văn)
- **First Action:** Ở **B**, đọc lướt cột trái 4 giây rồi bấm `✨ Tạo bản nháp từ toàn bộ ghi chú`; ở **C**, khựng ~2 giây vì đảo cột rồi bấm `✓ Duyệt nhanh nhóm đủ căn cứ`; ở **A**, bấm `Chọn làm nguồn cho form` ở `#02` thấy ô nhập vẫn trống mới bấm `✨ Hỏi Copilot về câu này`.
- **Hesitation / Misunderstanding:**
  - *Ở B (~6s):* Ngập ngừng tại dropdown `Phân loại` của thẻ `#01` (*“Ủa cái cache tạm này nhóm chốt thử rồi nên là Quyết định chứ, chỉ thiếu người code thôi, giờ đổi Phân loại sang Cần xác nhận thì mất chữ Quyết định à?”*). Khi thử đổi `Phân loại`, badge vàng trên đầu thẻ không đổi chữ khiến Linh nhìn lại xem thao tác đã ăn chưa.
  - *Ở C (>7s — điểm gãy lớn):* **Không dám bấm** nút `✓ Duyệt` ở 2 thẻ cảnh báo `#01` và `#04` vì hiểu chữ *“Duyệt”* là xác nhận việc đó đã chốt xong. Bấm thẳng `Xem trước & Lưu biên bản (2 mục đã duyệt) →`, tới khi thấy cảnh báo vàng trong modal và thấy danh sách lưu bị mất `#01, #04` mới thốt lên: *“À chết, không bấm Duyệt là nó vứt luôn khỏi biên bản chứ không phải giữ lại để hỏi nhóm!”*
  - *Ở A (~4s):* Hiểu lầm nút `Chọn làm nguồn cho form` giống Nam; tới câu thứ 3 phải cuộn xuống dưới form 5 trường mới thấy danh sách mục vừa thêm.
- **Evidence Read / Ignored:** Đọc kỹ trích dẫn của `#04` và bấm `🔍 Đối chiếu nguồn #01` ở Option B; nhưng **bỏ qua hoàn toàn** không mở nguồn `#02` và `#03` ở cả B và C dù câu `#02` trùng hệt sự cố hỏi giảng viên của chính nhóm Linh.
- **Help Needed:** 1 lần ở Option B — hỏi có bắt buộc gạt `Phân loại` của `#01` từ `Quyết định` sang `Cần xác nhận` hay chỉ cần giữ `Người phụ trách = Chưa chốt`.
- **Correction / Recovery:** Ở **B**, bấm nhầm `✕ Loại bỏ mục này` trên thẻ `#04` (tưởng tắt cảnh báo), mất ~4 giây tìm nút khôi phục quanh thẻ rồi mới nhìn lên góc phải thanh topbar bấm `↶ Hoàn tác` lấy lại thẻ. Ở **C**, quay lại từ cửa sổ Preview để bấm duyệt `#01` và `#04` rồi lưu đủ 4 mục. Ở **A**, dùng `✎ Đưa sang form để sửa trước` để viết lại câu hỏi cho `#04`.
- **Selected Option & Trade-off:** Chọn **Option B**.
  > **Quote nguyên văn:** *“Mình chọn bản B. Kiểu nhóm mình đi họp quán cà phê về ai cũng lười cập nhật Notion, bản A bắt bấm hỏi từng câu rồi điền form lẻ tẻ thế này gặp hôm họp tiếng rưỡi chắc mình bỏ cuộc luôn. Bản C nhìn thì nhanh thật nhưng chữ ‘Duyệt’ làm mình bị rén — nãy suýt nữa mình lưu thiếu mất 2 câu chưa rõ vì tưởng chưa chốt thì không được bấm Duyệt, với lại nó duyệt lướt một cục dễ làm mình ỷ y không đọc lại chữ gốc. Bản B vừa bấm một phát ra hết khung nháp giống trang Notion để mình nhìn song song với ghi chú bên trái, chỗ nào lấn cấn có viền vàng để mình tự sửa tay từng ô, mất công đọc rà lại một lượt nhưng yên tâm đem gửi vào Zalo nhóm hơn.”*
- **Counter-evidence:** Dù từng chịu hậu quả hiểu nhầm phân công hỏi giảng viên, Linh vẫn không mở kiểm tra câu gốc `#02` khi thấy nhãn xanh `Căn cứ rõ ràng`.

### 2. Interpreted
- Chữ `✓ Duyệt` trên các thẻ bất định ở Option C gây lệch mô hình tâm lý nghiêm trọng (khiến người dùng sợ bấm và vô tình làm rơi mất các điểm cần hỏi lại nhóm khi lưu). Ngoài ra nút `Hoàn tác` đặt ở topbar xa vùng thẻ vừa bị xoá.

---

## Phiên 3 — Tester: Đức (Thứ tự: C → A → B)

- **Thời gian:** 03/12/2026 (21:00 – 21:20)
- **Xác thực bối cảnh:** Có — Backend Developer trong team 6 người đang chạy nước rút Build Phase; vừa gặp cảnh 2 backend tưởng người kia nhận sửa cache API và lệch ý với lead vì câu nói miệng *"nếu không kịp thì ẩn bộ lọc"*.

### 1. Observed (Dữ kiện quan sát & Quote nguyên văn)
- **First Action:** Ở **C**, mắt nhìn mục cảnh báo số 2 trước nhưng click đầu tiên vào `✓ Duyệt nhanh nhóm đủ căn cứ`; ở **A**, bấm `✨ Hỏi Copilot về câu này` ở `#01`; ở **B**, bấm ngay `✨ Tạo bản nháp từ toàn bộ ghi chú`.
- **Hesitation / Misunderstanding:**
  - *Ở C:* Khựng ~4s vì thứ tự thẻ (`#02, #03` rồi `#01, #04`) lệch với thứ tự thời gian cột phải. Bấm thử `Xem trước & Lưu biên bản` ngay khi còn 2 mục `pending`, thấy nút `✓ Xác nhận lưu biên bản` vẫn cho bấm liền nhận xét: *“Ủa thế này ông nào họp xong vội bấm lưu luôn là bay sạch con bug cache API `#01` khỏi biên bản à?”* Khi mở sửa `#01`, muốn gõ `@Backend` vào ô `Người phụ trách` nhưng bị giới hạn bởi `<select>` cứng.
  - *Ở A:* Thở dài ở câu `#03` vì thao tác bấm hỏi từng câu quá chậm cho buổi họp dài; khi bấm `✎ Đưa sang form để sửa trước` rồi thêm vào biên bản, hộp popover bên trái không tự đóng làm Đức khựng lại kiểm tra xem đã thêm chưa.
  - *Ở B:* Bấm thử nút đỏ `⏹ Dừng sinh nháp (Stop)` lúc đang chạy đến `#02/#04`, thấy dừng được nhưng mất nút chạy tiếp phần còn lại (chỉ có `↻ Sinh lại nháp gốc`). Khi đổi thử `Người phụ trách` của `#01` sang `Nam`, badge vàng `⚠️ Thiếu người nhận việc` vẫn không tự biến mất.
- **Evidence Read / Ignored:** Duyệt lướt 100% `#02, #03` không mở nguồn ở cả C và B; nhưng chủ động mở `🔍 Nguồn #01` và `#04` để soi kỹ câu gốc xem có tên ai phát biểu và có đúng chữ *"Nếu không kịp"* không.
- **Help Needed:** 0 lần hỏi cách thao tác giao diện.
- **Correction / Recovery:** Ở **C**, mở sửa `#01` đổi sang `Cần xác nhận`, thử bấm `✕ Bỏ qua` rồi `Khôi phục` ngay tại thẻ `#04` trước khi duyệt vào mục `Cần xác nhận`. Ở **B**, bấm `✕ Loại bỏ mục này` ở `#04` rồi dùng `↶ Hoàn tác` trên topbar để khôi phục.
- **Selected Option & Trade-off:** Chọn **Option C** *(thứ nhì là B, loại A)*.
  > **Quote nguyên văn:** *“Mình chọn Option C. Đang giai đoạn cày code sát ngày demo, họp xong lúc 4h45 chiều chẳng ông dev nào rảnh ngồi bấm hỏi AI từng câu như bản A, mà bản B tuy sửa trực tiếp trên thẻ sướng tay hơn nhưng nó đổ cả 4 câu vào nháp sẵn — nhỡ đứa nào vội bấm Lưu biên bản luôn là mấy câu mập mờ kiểu ‘thử cache tạm’ chưa ai nhận hay ‘nếu không kịp ẩn filter’ lại trôi tuột vào biên bản y hệt vụ tuần trước bọn mình dính. Mình chấp nhận đánh đổi ở bản C là sửa từng mục hơi mất thêm nhịp mở khung sửa, thứ tự câu bị đảo và mình dễ duyệt lướt đám việc ‘đủ căn cứ’ mà không thèm mở nguồn đọc lại, miễn là nó chạy sẵn ngay khi đóng phòng họp và tách riêng mấy cục nợ thiếu người làm ra bắt con người phải bấm phân xử mới cho vào biên bản.”*
- **Counter-evidence:** Dân kỹ thuật vừa chịu hậu quả lệch thông tin vẫn không thích tự kiểm soát từng dòng (Option A) và vẫn bỏ qua kiểm tra nguồn ở nhóm nhãn xanh — họ chỉ muốn kiểm soát các mục ngoại lệ. Đồng thời cơ chế chỉ lưu mục `approved` ở C nếu không khoá nút Lưu khi còn `pending` lại gây rủi ro rơi mất đầu việc quan trọng.

### 2. Interpreted
- Phân tầng ngoại lệ sau họp (Option C) giảm mạnh chi phí chuyển ngữ cảnh cho team đang chạy sprint, nhưng bắt buộc phải khoá cổng không cho lưu biên bản khi còn mục cảnh báo chưa phân xử để ngăn lỗi bỏ sót âm thầm.

---

## Tổng kết cá nhân của Người điều phối (`2A202603671`)

- **Điểm làm tốt trong điều phối:** Giữ nguyên cùng một câu giao nhiệm vụ và dữ liệu Team Mây qua cả 3 phiên; đảo thứ tự `A→B→C`, `B→C→A`, `C→A→B`; không chỉ tay vào nút `Hoàn tác` khi Linh xoá nhầm thẻ `#04` nhờ đó phát hiện được khoảng trễ 4 giây tìm nút trên topbar; không trả lời hộ khi Nam và Linh hỏi về nhãn `Phân loại` của `#01`.
- **Điểm rút kinh nghiệm cho vòng test sau:** Bổ sung thêm một bản transcript dài và nhiễu hơn (15–20 câu có nói chen ngang) ở vòng kiểm thử kế tiếp để đo xem người dùng có bị mỏi hàng đợi (triage fatigue) hay không.
