# Three Option Design Sheet — Meeting Notes (Nhóm Zolo)

## 1. Hypothesis Problem (Khoá từ Insight Summary Ngày 17)

**Khi** cuộc họp nhóm học tập hoặc dự án sản phẩm kết thúc và các thành viên cần bắt tay thực hiện đầu việc trước một mốc gần như buổi demo, **thành viên trực tiếp tham gia cuộc họp** gặp khó khi **xác định lại chính xác quyết định đã chốt, người phụ trách và thời hạn từ các ghi chú hoặc tin nhắn rời rạc**, **bởi vì** nhiều quyết định hoặc thay đổi nhỏ chỉ nói miệng cuối buổi, người nhận việc/hạn chưa được xác nhận rõ hoặc nơi ghi chép chung không được cập nhật kịp, **dẫn đến** mất thời gian lục tìm và hỏi lại, hiểu lệch phạm vi, làm trùng việc, bỏ sót hoặc trễ tiến độ dây chuyền.

- **Bằng chứng thực tế từ Ngày 17:** Nam phải lội group Messenger tìm định dạng API rồi nhắn hỏi riêng và sát hạn mới phát hiện chưa ai nhận gom báo cáo; Linh ghi sổ tay nhưng thiếu chi tiết hướng A/B và hiểu nhầm với nhóm trưởng xem ai nhắn hỏi giảng viên khiến trễ 2 ngày; Đức gặp tình huống 2 backend tưởng người kia đã nhận xử lý lỗi chậm API và sửa lại giao diện do câu chốt miệng *"nếu không kịp thì ẩn"*.
- **Ẩn số cần kiểm chứng qua 3 Prototype:** Người dùng muốn giữ quyền chủ động tới đâu khi chuyển ghi chú họp thành đầu việc? Khi bản ghi có câu thiếu người nhận (`#01`) hoặc câu điều kiện mơ hồ (`#04`), cơ chế giao diện nào giúp họ phát hiện và phân xử chính xác thay vì tin mù quáng vào AI?

---

## 2. Comparison Contract — 70% Thành tố Bắt buộc Giữ nguyên (Invariants)

| Thành phần giữ nguyên | Quyết định thống nhất chung cho cả 3 Option (A / B / C) |
|---|---|
| **Target User** | Thành viên nhóm dự án (sinh viên làm project / thành viên team sản phẩm) vừa trực tiếp tham gia cuộc họp nhóm và cần chốt lại đầu việc. |
| **Situation** | Buổi họp *Weekly Sync* của **Team Mây** (gồm Nam, Lan, An, Bình) vừa kết thúc lúc 16:45 chiều Thứ Hai để chuẩn bị cho buổi Demo lúc 10:00 sáng Thứ Sáu. |
| **Task** | Từ cùng 4 trích đoạn ghi chú cuộc họp, lập danh sách Quyết định và Việc cần làm; giữ đúng người phụ trách và thời hạn đã nêu rõ; đánh dấu **Cần xác nhận** cho các điểm còn mơ hồ hoặc thiếu căn cứ; rà soát rồi lưu biên bản. |
| **Desired Outcome** | Một biên bản ngắn gọn, có gắn căn cứ nguồn, giữ đúng người làm/hạn (`Lan`, `An`), không tự đoán bừa người phụ trách ở `#01` và không biến câu giả định `#04` thành việc đã chốt. |
| **Content / Data Fixture** | Dùng chung đúng 4 đoạn ghi chú của Team Mây:<br>1. `#01 (16:12 · Ghi chú 01):` *“API đăng nhập phản hồi chậm; thử cache tạm trước demo thứ Sáu.”*<br>2. `#02 (16:20 · Lan):` *“Lan: Mình sẽ hỏi cô số mẫu khảo sát tối thiểu và báo nhóm trước 17:00 thứ Năm.”*<br>3. `#03 (16:28 · An):` *“An gửi bản nháp slide cho Bình trước 12:00 thứ Năm.”*<br>4. `#04 (16:39 · Ghi chú 04):` *“Nếu không kịp thì ẩn bộ lọc nâng cao.”* |
| **Visual & Typography** | Cùng hệ thống thiết kế Zolo MeetNotes, cùng bộ font `Segoe UI / Inter` và thang 5 cỡ chữ chuẩn (`12px · 13px · 14px · 18px · 26px`). |

---

## 3. Các Biến Đối Lập — 30% Thành tố Phân kỳ (Variables across A / B / C)

| Tiêu chí phân kỳ | Option A — In-line Copilot (Mức tự trị thấp) | Option B — Co-creation Workspace (Mức tự trị trung bình) | Option C — Proactive Post-Meeting Agent (Mức tự trị cao) |
|---|---|---|---|
| **Solution Mechanism** | Người dùng chủ động chọn từng câu ghi chú và tự lập mục biên bản; AI chỉ gợi ý cục bộ tại câu được gọi. | Người dùng bấm yêu cầu AI phác thảo bản nháp toàn bộ cuộc họp trên không gian tách đôi để cùng biên tập lại. | Ngay khi phòng họp đóng, Agent tự động quét bản ghi, chia sẵn hàng đợi *Đủ căn cứ* và *Cần con người phân xử*. |
| **User Action** | Chọn đoạn nguồn, tự nhập form hoặc bấm gọi Copilot trên từng câu, quyết định đưa vào form sửa hay thêm vào biên bản, lưu cuối cùng. | Bấm khởi tạo bản nháp, đối chiếu câu gốc hai chiều, sửa trực tiếp từng ô (Loại, Nội dung, Người làm, Hạn) hoặc loại bỏ thẻ, rồi lưu. | Đóng vai người giám sát: duyệt nhanh nhóm đủ căn cứ, trực tiếp phân xử/gán người ở 2 mục bị Agent tạm chặn, xem trước và lưu. |
| **AI Action** | Không tự quét toàn bộ cuộc họp; chỉ đọc đúng 1 đoạn khi được gọi và hiển thị hộp gợi ý kèm cảnh báo nếu thiếu căn cứ. | Đọc cả 4 đoạn, trích xuất thành 4 thẻ nháp có trích dẫn nguồn và tô viền cảnh báo các mục thiếu người nhận/mơ hồ. | Tự khởi chạy sau sự kiện kết thúc họp, phân tầng độ tin cậy và chủ động chặn (escalation) không tự gán owner/quyết định ở `#01`, `#04`. |
| **Trigger (Điểm kích hoạt)** | Người dùng bấm nút `✨ Hỏi Copilot về câu này` trên từng đoạn riêng lẻ. | Người dùng bấm nút `✨ Tạo bản nháp từ toàn bộ ghi chú`. | Hệ thống tự kích hoạt ngay khi nhận sự kiện cuộc họp kết thúc (`16:45`). |
| **Primary Trade-off** | Kiểm soát tối đa và hiểu rõ từng chữ, đánh đổi lấy nhiều thao tác lặp lại khi cuộc họp dài. | Cân bằng giữa tốc độ tổng hợp và quyền biên tập sâu, đánh đổi lấy công sức phải đọc rà lại toàn bộ bản nháp. | Tiết kiệm thời gian nhất ngay sau họp, đánh đổi lấy nguy cơ người dùng duyệt lướt các mục xanh mà không mở căn cứ kiểm tra. |

### Distance Check (Kiểm tra khoảng cách cơ chế — không dựa trên giao diện)
- **Option A khác Option B ở chỗ:** Option A không bao giờ tự tổng hợp toàn bộ ghi chú mà chỉ xử lý cục bộ từng câu do người dùng chỉ định, trong khi Option B trích xuất toàn bộ cuộc họp thành một bản nháp hoàn chỉnh trong một lần gọi.
- **Option B khác Option C ở chỗ:** Option B hoàn toàn thụ động chờ lệnh khởi tạo của người dùng và đặt mọi thẻ ngang hàng để đồng biên tập, trong khi Option C tự động kích hoạt ngay sau khi họp kết thúc và phân tầng quyền lực thành hàng đợi *Sẵn sàng duyệt* tách biệt với hàng đợi *Tạm dừng chờ người phân xử*.
- **Option A khác Option C ở chỗ:** Ở Option A con người là người khởi tạo từng mục từ đầu còn AI chỉ phụ việc theo lệnh nhỏ, trong khi ở Option C AI chủ động chuẩn bị trước toàn bộ đề xuất và con người chuyển sang vai trò giám sát, phê duyệt và xử lý ngoại lệ.

---

## 4. Human–AI Decision Table (4 Trụ cột Thiết kế)

| Trụ cột thiết kế | Option A — In-line Copilot | Option B — Co-creation Workspace | Option C — Proactive Agent |
|---|---|---|---|
| **1. Expectation (Kỳ vọng & Giới hạn)** | Thanh trạng thái nêu rõ: *AI không tự quét cả buổi họp và không tự thêm việc; chỉ phân tích riêng câu bạn chọn và không tự suy diễn owner/hạn.* | Hộp khởi tạo nêu rõ: *AI phác thảo nháp từ văn bản bên trái; các ý giả định hoặc thiếu người nhận sẽ được cảnh báo để bạn tự quyết.* | Banner đầu trang nêu rõ: *Agent đã quét lúc 16:45 nhưng chưa lưu hay gửi tin nhắn nào; các mục mơ hồ đều bị tạm chặn chờ bạn duyệt.* |
| **2. Role & Agency (Act / Ask / Don't Act)** | **Ask:** Gợi ý xong luôn chờ người dùng chọn `+ Thêm thẳng` hoặc `✎ Đưa sang form sửa`. **Don't Act:** Không tự điền tên thành viên vào `#01`, `#04`. | **Act:** Sinh bản nháp tạm thời khi người dùng bấm gọi. **Ask:** Người dùng phải tự bấm xem trước & xác nhận lưu. **Don't Act:** Giữ `Chưa chốt` cho `#01`, đặt `Cần xác nhận` cho `#04`. | **Act:** Tự động phân loại hàng đợi sau họp. **Ask:** Mọi đề xuất đều ở trạng thái `pending` chờ bấm `✓ Duyệt`. **Don't Act:** Chặn không đưa câu giả định `#04` thành Việc cần làm và không tự gán owner `#01`. |
| **3. Evidence & Uncertainty (Minh chứng & Bất định)** | Hộp gợi ý ghi rõ mã đoạn nguồn (`#01..#04`) và gắn nhãn vàng `Độ chắc chắn thấp · Câu điều kiện mơ hồ` cho `#04`; danh sách lưu có nút `🔍 Đối chiếu nguồn`. | Liên kết 2 chiều: bấm `🔍 Đối chiếu nguồn` vừa mở câu trích nguyên văn vừa tô sáng đoạn gốc cột trái; thẻ `#01`, `#04` có viền vàng và nhãn cảnh báo. | Mỗi thẻ có nút `🔍 Nguồn #0X` tô sáng câu gốc và dòng `💡 Lý do phân loại của Agent`; tách hẳn mục `#01`, `#04` xuống khu vực cảnh báo số 2. |
| **4. Control & Recovery (Kiểm soát & Phục hồi)** | Nút `⏹ Dừng phân tích`, `Bỏ qua gợi ý`, `✎ Sửa`, `Xoá`, `↶ Hoàn tác` theo lịch sử thao tác, và form nhập tay 100% không cần gọi AI. | Nút `⏹ Dừng sinh nháp (Stop)` khi đang chạy, sửa trực tiếp từng ô input/select, `✕ Loại bỏ mục này`, `↶ Hoàn tác`, và nút `✎ Tự lập thủ công (Không dùng AI)`. | Nút `✓ Duyệt` / `✎ Sửa / Gán người` / `✕ Bỏ qua` + `Khôi phục`, `↶ Hoàn tác`, cảnh báo nếu bấm Lưu khi còn mục chờ xử lý, và nút `Bỏ qua toàn bộ Agent & Tự thêm thủ công`. |

---

## 5. Đường dẫn Trải nghiệm 3 Micro-Prototype

- **Option A (User-Led Copilot):** [prototype/option-a-copilot.html](prototype/option-a-copilot.html)
- **Option B (Co-creation Workspace):** [prototype/option-b-workspace.html](prototype/option-b-workspace.html)
- **Option C (Proactive Agent):** [prototype/option-c-agent.html](prototype/option-c-agent.html)
- **Trang Hub điều phối & Bản tích hợp:** [prototype/prototype-hub.html](prototype/prototype-hub.html) · [prototype/index.html](prototype/index.html)
