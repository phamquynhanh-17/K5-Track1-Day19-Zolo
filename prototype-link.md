# Prototype Links — Lab ngày 19 (Nhóm Zolo)

Ba nguyên mẫu A, B, C dùng chung **70% Invariants** (cùng đối tượng thành viên dự họp project, cùng bối cảnh chuẩn bị Demo Thứ Sáu, cùng 4 trích đoạn ghi chú cuộc họp của **Team Mây**, cùng nhiệm vụ hướng đích và cùng đầu ra biên bản), chỉ phân kỳ ở **30% Variables** (điểm kích hoạt Trigger, phạm vi xử lý của AI và cơ chế phân quyền Người – AI).

> **Lưu ý vận hành:** Toàn bộ các file HTML bên dưới đều tự chứa (zero external dependency), sử dụng dữ liệu phản hồi dựng sẵn (canned AI output), không gọi API ngoài và không tự động gửi tin nhắn hay giao việc thật.

---

## 1. Đường dẫn trực tiếp tới 3 Micro-Prototype (A / B / C)

### Link chạy trực tuyến qua GitHub Pages (sau khi bật GitHub Pages trên repo `K5-Track1-Day19-Zolo`)
- **Trang điều phối chung (Hub chọn phiên Nam / Linh / Đức):** `https://phamquynhanh-17.github.io/K5-Track1-Day19-Zolo/prototype/prototype-hub.html`
- **Option A — In-line Copilot (Mức tự trị thấp / User-Led):** `https://phamquynhanh-17.github.io/K5-Track1-Day19-Zolo/prototype/option-a-copilot.html`
- **Option B — Co-creation Split Workspace (Mức tự trị trung bình):** `https://phamquynhanh-17.github.io/K5-Track1-Day19-Zolo/prototype/option-b-workspace.html`
- **Option C — Proactive Post-Meeting Agent (Mức tự trị cao + Escalation):** `https://phamquynhanh-17.github.io/K5-Track1-Day19-Zolo/prototype/option-c-agent.html`
- **Bản tích hợp chuyển tab nhanh trên 1 trang:** `https://phamquynhanh-17.github.io/K5-Track1-Day19-Zolo/prototype/index.html`

### Link tệp trực tiếp trong Repository / Local Workspace
- **Trang Hub điều phối kiểm thử:** [prototype/prototype-hub.html](prototype/prototype-hub.html)
- **Micro-prototype Option A (User-Led Copilot):** [prototype/option-a-copilot.html](prototype/option-a-copilot.html)
- **Micro-prototype Option B (Co-creation Workspace):** [prototype/option-b-workspace.html](prototype/option-b-workspace.html)
- **Micro-prototype Option C (Proactive Agent):** [prototype/option-c-agent.html](prototype/option-c-agent.html)
- **Bản chạy tích hợp 3 tab (Mây Studio):** [prototype/index.html](prototype/index.html)

---

## 2. Tóm tắt nhanh cơ chế trên từng link để đối chiếu khi chấm

1. **Option A (`option-a-copilot.html`):** Người dùng tự chọn đoạn nguồn và tự soạn từng mục biên bản; AI chỉ phân tích cục bộ đúng câu được bấm `✨ Hỏi Copilot về câu này`, có nút `⏹ Dừng phân tích`, `✎ Đưa sang form để sửa trước`, `Bỏ qua gợi ý` và `↶ Hoàn tác`.
2. **Option B (`option-b-workspace.html`):** Người dùng bấm `✨ Tạo bản nháp từ toàn bộ ghi chú` (hoặc chọn làm thủ công không qua AI); AI sinh lần lượt 4 thẻ nháp kèm nút `⏹ Dừng sinh nháp (Stop)`, liên kết tô sáng câu gốc 2 chiều (`🔍 Đối chiếu nguồn`), cảnh báo viền vàng ở mục thiếu người nhận (`#01`) và câu điều kiện mơ hồ (`#04`).
3. **Option C (`option-c-agent.html`):** Mô phỏng ngay khi phòng họp đóng lúc `16:45`, Agent đã phân tách sẵn **Nhóm 1: Đề xuất đủ căn cứ** (`#02`, `#03`) và **Nhóm 2: Cần con người phân xử — Agent tạm dừng không tự suy diễn** (`#01` thiếu owner, `#04` câu giả định), cho phép Duyệt / Sửa / Bỏ qua / Hoàn tác trước khi lưu.
