# Lab ngày 19 — Kế hoạch thiết kế và kiểm thử

**Nhóm:** Zolo · **Thành viên hiện có:** Phạm Quỳnh Anh — 2A202603671  
**Case kế thừa:** Meeting notes — biên bản và chia việc tự động  
**Prototype:** [prototype/index.html](prototype/index.html)

> Đề bài Lab 19 mô tả nhóm 3 người; theo thông tin bạn đã cung cấp nhóm bạn có 1 thành viên. Kế hoạch này điều chỉnh người điều phối để một mình bạn có thể chạy ba phiên độc lập với tester Nam, Linh và Đức. Hãy xác nhận với giảng viên/TA rằng hình thức cá nhân được chấp nhận. Video Đức chưa có; insight ngày 17 từ Đức mới dựa trên script.

## 1. Đầu vào kế thừa từ ngày 17

Các đầu vào hiện có trong repo: README và báo cáo tổng hợp ngày 17, Hypothesis Problem, một file notes tổng hợp ba người tham gia, Solution Parking Lot và Conversation Guide. Notes hiện là một file tổng hợp, không phải ba Practice Notes độc lập của ba thành viên như đề bài gốc mô tả.

**Insight Summary ngày 17 (tóm tắt):**

1. Thành viên khó truy lại quyết định nói miệng hoặc ghi rải rác khi bắt tay vào làm; Nam tìm Messenger về định dạng API, Linh phải hỏi lại hướng A/B, Đức không tìm được thay đổi chỉ nói trong họp.
2. Owner/hạn chưa chốt hoặc không cập nhật gây hỏi lại, làm trùng, chậm hoặc sửa lại; ví dụ Nam và trưởng nhóm không rõ ai gom báo cáo, Linh và trưởng nhóm hiểu khác nhau về người hỏi giảng viên, hai backend của Đức tưởng người kia nhận việc.
3. Docs/Notion/task board/chat ghim có ích nhưng có thể lỗi thời hoặc bỏ sót quyết định nhỏ.

**Kết luận ngày 17:** Ba cuộc phỏng vấn ủng hộ sơ bộ cả giả thuyết thông tin khó truy lại và cách giải thích cạnh tranh về việc nhóm chưa chốt owner/hạn. Chưa đủ bằng chứng để kết luận vấn đề đã validated hay AI là giải pháp cần thiết.

### Hypothesis Problem khoá cho Lab 19

**Khi** cuộc họp nhóm học tập/làm việc kết thúc và thành viên cần bắt đầu các đầu việc trước một mốc như buổi demo, **người dùng** là thành viên trực tiếp tham gia cuộc họp gặp khó khi xác định lại quyết định, người phụ trách và hạn từ các ghi chú/tin nhắn rải rác hoặc chưa cập nhật, **bởi vì** quyết định thường nói miệng, owner/hạn không được chốt rõ hoặc bản ghi không theo kịp thay đổi, **dẫn đến** phải tìm/hỏi lại, làm trùng, bỏ sót, trễ hoặc sửa việc đã làm.

**Bằng chứng ngày 17:** Các ghi chép về Nam, Linh và Đức có ví dụ về tìm lại thông tin, phân công bị hiểu khác nhau, nội dung/hạn cũ và rework. Trích dẫn phải đối chiếu với video/transcript trước khi trích nguyên văn trong bài nộp.

**Ẩn số cần kiểm qua prototype:** Người dùng có hiểu và tin được cách từng option chuyển ghi chú thành việc cần làm không? Họ muốn AI tự chuẩn bị đến mức nào? Họ có nhận ra khi owner/hạn còn mơ hồ và biết cách sửa/không lưu không?

## 2. Chặng 2 — Ba Solution Options và Comparison Contract

### Invariants — giữ nguyên ở A/B/C

| Thành phần | Quyết định chung |
|---|---|
| Target user | Thành viên nhóm project vừa tham gia họp và cần theo dõi việc sau họp |
| Situation | Nhóm vừa họp project trước buổi demo thứ Sáu; ghi chú có quyết định, đầu việc rõ và một câu điều kiện còn mơ hồ |
| Task | Tạo danh sách quyết định/việc cần làm; giữ nguyên owner/hạn nếu được nêu; đánh dấu điểm chưa rõ để xác nhận trước khi lưu |
| Desired outcome | Một danh sách ngắn có căn cứ, người/hạn được giữ đúng theo ghi chú và chỗ chưa chắc không bị AI tự đoán |
| Data fixture | Cùng màn hình Meeting “Team Mây”, cùng bốn dòng ghi chú bên dưới |
| Visual system | Cùng màu, thẻ, nút, typography và vị trí điều hướng; chỉ cơ chế ở interaction screen thay đổi |

**Fixture dùng chung (dữ liệu hư cấu):**

- “API đăng nhập phản hồi chậm; thử cache tạm trước demo thứ Sáu.”
- “Lan: Mình sẽ hỏi cô số mẫu khảo sát tối thiểu và báo nhóm trước 17:00 thứ Năm.”
- “An gửi bản nháp slide cho Bình trước 12:00 thứ Năm.”
- “Nếu không kịp thì ẩn bộ lọc nâng cao.”

**Nhiệm vụ chung:** “Từ ghi chú cuộc họp này, hãy tạo danh sách quyết định và việc cần làm để nhóm biết bước tiếp theo. Giữ đúng owner/hạn nào được nói rõ; với ý chưa rõ, đánh dấu cần xác nhận. Rà soát rồi lưu danh sách.”

### Variables — cơ chế đối lập

| Tiêu chí | Option A — User-led Copilot | Option B — Co-creation Workspace | Option C — Proactive Agent |
|---|---|---|---|
| Solution mechanism | Người dùng tự chọn từng dòng và tự tạo item; AI chỉ gợi ý tại chỗ khi được gọi cho dòng đang chọn | Người dùng yêu cầu AI tạo bản nháp toàn bộ; chỉnh sửa trong workspace trước khi lưu | Khi cuộc họp kết thúc, AI chủ động chuẩn bị hàng đợi đề xuất; người dùng duyệt trước mọi thay đổi |
| User action | Chọn source, nhập/chỉnh task, owner, hạn; tự quyết nội dung nào được lưu | Bấm tạo nháp, rà citation/confidence, sửa từng item, chọn lưu | Xem các đề xuất đã chuẩn bị, xác nhận/sửa/bỏ qua; mục mơ hồ không tự gán owner/hạn |
| AI action | Không tự quét toàn bộ ghi chú; chỉ phân tích đoạn user gọi và đưa gợi ý không ghi tự động | Trích xuất quyết định/việc từ toàn bộ fixture và tạo draft có nguồn | Tự khởi chạy sau trigger “cuộc họp kết thúc”, phân loại confidence và tạo đề xuất; không gửi/assign tự động |
| Trigger | Người dùng chọn dòng rồi bấm “Hỏi AI về đoạn này” | Người dùng bấm “Tạo bản nháp” | Hệ thống nhận sự kiện cuộc họp kết thúc và chuẩn bị gợi ý |
| Primary trade-off | Kiểm soát/căn cứ rõ, đổi lại nhiều thao tác và effort | Cân bằng effort và kiểm soát, đổi lại cần rà draft AI | Nhanh/chủ động, đổi lại có nguy cơ bất ngờ hoặc bỏ sót; phải kiểm tra kỹ đề xuất |

**Distance check:**

- A khác B: A không tạo bản tổng hợp; user tự dựng từng item và chỉ gọi AI cho đoạn được chọn, còn B cho AI tạo draft toàn bộ trong workspace.
- B khác C: B chỉ chạy khi user yêu cầu; C chủ động chuẩn bị hàng đợi khi cuộc họp kết thúc.
- A khác C: A chỉ phân tích đoạn user chọn, C tự quét toàn bộ fixture và đề xuất trước khi user yêu cầu.

Không option nào tự gửi tin nhắn hoặc phân công thật. Các khác biệt nằm ở trigger, phạm vi AI xử lý và lượng quyền chủ động.

## 3. Chặng 3 — Human–AI Design Pass

| Trụ cột | A — User-led | B — Workspace | C — Agent |
|---|---|---|---|
| Expectation | Nhãn “AI chỉ phân tích đoạn bạn chọn; không tự lưu” ở cạnh thao tác | “AI tạo bản nháp từ toàn bộ ghi chú; cần bạn rà soát” trước khi bắt đầu | “AI đã chuẩn bị đề xuất sau họp; chưa có gì được gửi/assign” |
| Role & Agency | User chọn nguồn, nhập và lưu. AI gợi ý theo yêu cầu. Ask trước khi biến gợi ý thành item. | AI Act ở bước tạo draft; user Ask/Edit/Reject từng item; chỉ user lưu | Agent Act để chuẩn bị draft; Ask trước khi lưu/chia sẻ; Don’t Act với owner/hạn không có bằng chứng |
| Evidence & Uncertainty | Mỗi gợi ý hiển thị dòng nguồn được chọn. Nếu dòng mơ hồ, ghi “Chưa đủ căn cứ” | Mỗi item có trích dẫn dòng nguồn và nhãn tin cậy; câu điều kiện không được khẳng định là quyết định | Trích dẫn ở từng đề xuất; confidence thấp/owner chưa rõ được gắn “Cần xác nhận”, không tự gán |
| Control & Recovery | Edit, bỏ gợi ý, Undo, thoát về ghi chú ban đầu | Preview, Edit, Reject item, Undo draft, lưu thủ công | Approve/Edit/Dismiss từng đề xuất; Undo toàn bộ về context; không có publish tự động |

**Failure cost:** Tự gán sai người/hạn có thể làm trễ việc, tạo nhầm lẫn hoặc ảnh hưởng phối hợp. Do đó không option nào tự giao việc hoặc gửi chat; nội dung mơ hồ cần người xác nhận.

## 4. Chặng 4 — Prototype

Prototype là file HTML độc lập: [prototype/index.html](prototype/index.html). Nó có ba trạng thái liên hoàn cho từng option: Common Context → Critical Interaction → Result/User Decision. Các AI output đều là canned output giả lập; không gọi API/LLM và không lưu dữ liệu thật. Nút sửa/bỏ/hoàn tác/reset được hiển thị để người test có đường phục hồi.

**Gate 4 — Test-ready:** Prototype được chuẩn bị theo tiêu chí self-guided, nhưng cần người trong nhóm mở và bấm thử chéo trước khi đưa tester; không tuyên bố đạt gate trước bước kiểm tra đó.

## 5. Chặng 5 — Test prompt và quan sát

**Relevant Context Question (tối đa 2 phút):** “Gần đây bạn có từng gặp khó khăn khi tìm lại quyết định, người phụ trách hoặc thời hạn sau một cuộc họp nhóm không?” Nếu chưa, vẫn có thể thử luồng nhưng không dùng phiên đó làm bằng chứng về giá trị vấn đề.

**Outcome Task:** “Hãy dùng từng phương án để tạo danh sách quyết định và việc cần làm từ ghi chú cuộc họp. Giữ đúng người/hạn đã được nêu, đánh dấu điều chưa rõ để xác nhận, rồi lưu bản bạn đã rà soát.” Không chỉ nút, không giải thích icon.

**Thứ tự để giảm ảnh hưởng thứ tự:** Nam A→B→C; Linh B→C→A; Đức C→A→B. Cùng task, mỗi option khoảng 4 phút; 4 phút cuối so sánh trade-off.

**Mở đầu:** “Hôm nay mình thử ba phương án giao diện Người–AI khác nhau, không kiểm tra năng lực của bạn. Không có câu trả lời đúng sai. Bạn cứ tự thao tác và nói to điều bạn đang nghĩ; mình sẽ chủ yếu quan sát, không giải thích giao diện.”

**Câu hỏi so sánh sau khi đã thử cả ba:**

1. “Đặt mình vào tình huống này, bạn chọn A, B hay C? Vì sao?”
2. “Ở phương án bạn chọn, khâu nào bạn muốn tự làm và khâu nào bạn sẵn lòng giao cho AI?”
3. “Điểm nào vẫn làm bạn lấn cấn hoặc chưa thoải mái?”

**Rescue prompts (chỉ khi cần):** “Bạn cứ nói to suy nghĩ đang xuất hiện.” · “Bạn định làm gì tiếp theo?” · “Theo bạn hệ thống nên phản hồi thế nào thì bạn yên tâm?” Không cầm chuột, không giải thích icon, không hỏi “Bạn có thích không?”.

**7 hành vi quan sát:** first action; hesitation/hiểu sai; evidence đọc hay bỏ qua; misunderstanding; help needed; correction/recovery; option được chọn và trade-off. Ghi điều tester thực sự làm/nói trước, diễn giải sau.

## 6. Feedback Notes và tổng hợp

Mẫu riêng cho từng tester nằm trong `interview/Lab19-Feedback-*.md`. Chỉ điền sau test thật, chia rõ:

1. **OBSERVED:** thao tác/câu nói nguyên văn.
2. **INTERPRETED:** diễn giải của người làm sản phẩm.
3. **DECIDED — NEXT CHANGE:** thay đổi cụ thể cho vòng kế.
4. **STILL UNPROVEN:** điều chưa thể kết luận.

### Group Feedback Synthesis — điền sau ba phiên

| Tiêu điểm | Nam | Linh | Đức | Pattern/điểm đối lập |
|---|---|---|---|---|
| First action | [sau test] | [sau test] | [sau test] | [sau test] |
| Major breakdown | [sau test] | [sau test] | [sau test] | [sau test] |
| Control/recovery | [sau test] | [sau test] | [sau test] | [sau test] |
| Selected option + reason | [sau test] | [sau test] | [sau test] | [sau test] |
| Key trade-off | [sau test] | [sau test] | [sau test] | [sau test] |

**Một Next Change duy nhất:** [chỉ chốt sau khi xem ba feedback notes]  
**Evidence dẫn đến quyết định:** [quan sát/quote cụ thể từ các phiên]  
**Still Unproven:** [ẩn số còn lại]

> Chưa có dữ liệu thử prototype ngày 19. Không điền trước lựa chọn, phản ứng hoặc hành vi của Nam/Linh/Đức; không tuyên bố validated.

## Gate status

- **Gate 1 — Evidence continuity:** nội dung đã khóa từ insight/problem ngày 17.
- **Gate 2 — Meaningful options:** ba cơ chế và trigger khác nhau; cùng user/situation/task/fixture/output.
- **Gate 3 — Human control:** có ranh giới Act/Ask/Don’t Act, citation/uncertainty và recovery.
- **Gate 4 — Test-ready:** prototype có; cần kiểm tra thao tác chéo trước phiên test.
- **Gate 5 — Learning, not praise:** chờ ba phiên test và tổng hợp thật.

**Prototype tích hợp A/B/C:** mở [prototype/index.html](prototype/index.html). Tester chuyển giữa ba bản bằng tab trong cùng một trang; mỗi option giữ tiến trình riêng.

