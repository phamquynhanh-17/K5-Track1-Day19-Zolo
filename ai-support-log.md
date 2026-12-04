# AI Support Log — Lab ngày 19 (Nhóm Zolo)

## 1. Thành viên & Công cụ AI đã sử dụng

| Thành viên | Mã học viên | Công cụ AI sử dụng | Mục đích sử dụng chính |
|---|---|---|---|
| Phạm Quỳnh Anh | `2A202603671` | **Google Antigravity** & **ChatGPT / Codex** | Cấu trúc tài liệu thiết kế (Comparison Contract, Human–AI Decision Table), dựng mã nguồn HTML/CSS/JS cho 3 micro-prototype A/B/C, dùng subagent rà soát & chạy kiểm thử mô phỏng hành vi (cognitive walkthrough) theo 3 chân dung người dùng Ngày 17, và chuẩn hoá hệ thống chữ. |

---

## 2. Những khâu AI đã hỗ trợ hiệu quả

1. **Hệ thống hoá Comparison Contract & 4 trụ cột Human–AI:** Giúp đối chiếu nhanh để giữ cố định 70% Invariants (cùng bối cảnh họp **Team Mây**, cùng 4 đoạn ghi chú mẫu, cùng nhiệm vụ hướng đích) và tách rõ 30% Variables trên trục tự trị Người – AI giữa Option A (*In-line Copilot*), Option B (*Co-creation Split Workspace*) và Option C (*Proactive Post-Meeting Agent*).
2. **Tạo nhanh 3 bản Micro-Prototype HTML độc lập chạy không cần API:** Sinh trọn bộ giao diện tương tác tự chứa (`option-a-copilot.html`, `option-b-workspace.html`, `option-c-agent.html` và `prototype-hub.html`) có đầy đủ trạng thái trích dẫn câu gốc, cảnh báo viền vàng, nút Dừng (`Stop`), Sửa tại chỗ (`Edit`), Bỏ qua (`Dismiss/Reject`) và Hoàn tác (`Undo`).
3. **Phân tích luồng tương tác đa góc nhìn (Subagent Walkthrough):** Hỗ trợ rà soát trực tiếp trên mã DOM/JS của cả 3 prototype dưới góc nhìn 3 persona Ngày 17 theo thứ tự xoay vòng (`A→B→C`, `B→C→A`, `C→A→B`), giúp phát hiện sắc nét các điểm gãy thực tế của giao diện (như lỗ hổng rơi mất mục `pending` khi bấm Lưu sớm ở Option C, hay xung đột giữa nhãn `Quyết định` và `Cần xác nhận` ở `#01`).

---

## 3. Những sai sót / hạn chế của AI đã được phát hiện và chỉnh sửa

1. **Lỗi nhận diện sai chủ thể và chép nguyên câu thô ở bản prototype nháp đầu tiên (`runner.js`):**
   - *Lỗi của AI:* Ở bản code ban đầu, gợi ý của Option A cho đoạn `#03` (*“An gửi bản nháp slide cho Bình trước 12:00 thứ Năm”*) báo nhầm là *“chưa nói rõ ai là người gửi”*, đồng thời khi người dùng bấm *Thêm gợi ý* thì hàm JS lại đẩy nguyên văn câu ghi chú thô thay vì nội dung đầu việc đã chuẩn hoá.
   - *Cách chỉnh sửa:* Trong 3 bản micro-prototype chính thức (`option-a-copilot.html`, `option-b-workspace.html`, `option-c-agent.html`), đã sửa lại dữ liệu gợi ý để nhận diện đúng `Người phụ trách: An`, `Hạn: Trước 12:00 Thứ Năm`, chỉ giữ cảnh báo thiếu người nhận ở `#01` và câu giả định mơ hồ ở `#04`, đồng thời tách rõ hai thao tác `+ Thêm thẳng vào biên bản` và `✎ Đưa sang form để sửa trước`.
2. **Lỗi thiếu đồng nhất về Font chữ và Cỡ chữ giữa các màn hình:**
   - *Lỗi của AI:* Mã CSS do AI sinh ra lúc đầu trộn lẫn font có chân (`Georgia`) ở tiêu đề với font không chân (`Segoe UI`) ở nội dung làm dấu tiếng Việt bị lệch nét, kèm theo hơn 12 cỡ chữ lẻ tẻ (`10px`, `11px`, `11.5px`, `12.5px`, `13.8px`, `67px`).
   - *Cách chỉnh sửa:* Đã yêu cầu chuẩn hoá toàn bộ các file về duy nhất một họ font không chân (`Segoe UI / Inter`) và khoá chặt vào thang 5 cỡ chữ cố định (`12px · 13px · 14px · 18px · 26px`).
3. **Kiểm soát khuynh hướng kết luận quá đà (Over-claiming):**
   - *Hạn chế của AI:* AI thường có xu hướng viết kết luận mang tính khẳng định giải pháp đã thành công.
   - *Cách chỉnh sửa:* Giữ nguyên tắc khiêm tốn khoa học trong `group-feedback-synthesis.md` và `README.md` — không tuyên bố sản phẩm đã *validated*, ghi rõ các điểm ngược kỳ vọng (*Counter-evidence*), chỉ chốt **đúng 1 Next Change** để sửa lỗi bỏ sót mục mơ hồ và liệt kê minh bạch phần `Still Unproven` (lưu ý rõ khi đối chiếu với kiểm thử thực địa trên người thật).
