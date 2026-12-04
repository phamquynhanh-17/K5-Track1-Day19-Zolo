# Bộ prototype kiểm thử Lab 19

Mở **[index.html](index.html)** để chạy một prototype tích hợp. Người thử chuyển bằng các tab A/B/C trên cùng trang và dùng cùng dữ liệu mẫu, không cần mở ba trang riêng.

- A: người dùng tự chọn/tạo đầu việc; AI chỉ gợi ý khi được gọi.
- B: người dùng gọi AI tạo bản nháp toàn bộ rồi rà soát.
- C: AI chủ động chuẩn bị đề xuất sau họp; người dùng chọn trước khi rà soát/lưu.

Mỗi option giữ tiến trình riêng để tester lần lượt so sánh. Dùng “Reset option” để làm lại một bản, hoặc “Reset tất cả” để mở phiên mới. Mọi nội dung AI là canned output; không có API, task hay tin nhắn thật.
