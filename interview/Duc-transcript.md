# Transcript phỏng vấn — Đức

**Video:** Chưa được tải lên theo thông tin người học.  
**Người tham gia:** Đức  
**Consent ghi âm:** Script ghi người tham gia đồng ý.  
**Interviewer/ngày/mã người tham gia:** [bổ sung nếu cần]

> Các câu hỏi dưới đây là nguyên văn danh sách câu hỏi interviewer cung cấp. Phần trả lời được đưa từ script phỏng vấn đã gửi, chưa thể đối chiếu recording vì video Đức chưa có. Hãy nghe lại video khi tải lên và chỉnh transcript theo đúng lời cả hai bên.

**Interviewer:** Kể mình nghe về buổi họp nhóm gần nhất mà sau đó nhóm có việc cần làm tiếp nhé. Buổi họp đó diễn ra thế nào?  
**Đức:** Tối thứ Ba tuần này team mình có buổi họp đồng bộ tiến độ giữa giai đoạn build phase trên Discord, kéo dài tầm 40 phút. Do đang vào đợt build gấp để cuối tuần ghép hết các phần lại chạy demo nên buổi họp khá nhanh: từng người báo phần đã build xong, mấy chỗ đang bị kẹt, rồi lead chốt cắt bớt một vài tính năng phụ để ưu tiên chạy mượt luồng chính trước.

**Interviewer:** Sau buổi họp, bạn đã làm gì để nhớ phần việc của mình và những gì nhóm thống nhất?  
**Đức:** Mấy đầu việc lớn thì lead có tạo card sẵn trên bảng GitHub Projects/Trello rồi, nên mình chỉ cần nhìn bảng đó. Còn mấy thứ phát sinh nho nhỏ khi thảo luận kỹ thuật kiểu “tạm bỏ bước xác thực email ở bản build này” hay “đổi tên trường trả về của API” thì mình gõ tạm vào một file text nháp mở sẵn trên VS Code.

**Interviewer:** Bạn đã xem lại thông tin ở đâu? Bạn có phải tìm trong tin nhắn, ghi chú hoặc hỏi ai không?  
**Đức:** Mình hay mở bảng quản lý task xem trước, nếu không thấy ghi chi tiết thì lên kênh Discord/Slack của team search theo từ khóa. Khổ cái là nhiều thứ chỉ nói miệng lúc họp chứ không nhắn ra chat, nên không search ra được — lúc đó mình phải nhắn thẳng hỏi ông backend hoặc hỏi lại lead.

**Interviewer:** Có lúc nào bạn chưa rõ việc gì cần làm, ai phụ trách hoặc hạn khi nào không? Kể mình nghe lần cụ thể gần nhất.  
**Đức:** Mới hôm thứ Tư luôn, ngay sau buổi họp build phase đó. Trong buổi họp mọi người có phát hiện một lỗi ở khâu gọi API bị chậm và bàn cách thêm bộ đệm (cache) tạm thời. Lúc họp hai ông backend bàn qua bàn lại khá nhanh, không chốt rõ ai sẽ xử lý phần đó và bao giờ đẩy code lên để frontend ghép. Sáng thứ Tư mình vào ghép thử mới thấy vẫn chưa sửa, hỏi ra mới biết ông này tưởng ông kia ôm rồi.

**Interviewer:** Bạn đã xử lý tình huống đó thế nào?  
**Đức:** Mình nhắn lên kênh chung hỏi luôn ai đang giữ phần sửa lỗi đó, xong phải gọi nhanh 10 phút với lead và bạn backend để chốt một người nhảy vào làm ưu tiên trước, còn mình tạm dùng dữ liệu giả để dựng giao diện trước cho khỏi ngồi chờ.

**Interviewer:** Rồi chuyện gì xảy ra với đầu việc đó?  
**Đức:** Bạn backend phải dừng task khác lại để xử lý gấp trong chiều thứ Tư, tối mới đẩy code lên được. Thành ra phần ghép nối của mình bị trễ một nửa ngày, tối đó cả hai đứa phải ngồi test lại cùng nhau tới hơn 10 giờ đêm.

**Interviewer:** Có việc nào bị chậm, quên, làm trùng hoặc phải nhắc lại không? Kể lại lần gần nhất.  
**Đức:** Trong build phase thì việc lớn ít khi quên, nhưng rất hay bị lỡ mấy thay đổi nhỏ chốt miệng trong cuộc họp. Lần gần nhất là hôm thứ Năm lúc ghép bản chạy thử, lead hỏi sao vẫn còn nút lọc nâng cao trên màn hình, trong khi hôm họp đã thống nhất ẩn đi để đỡ lỗi. Mình nhớ hôm đó chỉ mới bàn là “nếu không kịp thì ẩn”, không nghĩ là chốt ẩn luôn. Thế là mình phải sửa code gỡ ra rồi build lại mất gần tiếng.

**Interviewer:** Việc đó ảnh hưởng thế nào đến bạn hoặc nhóm?  
**Đức:** Đang trong build phase mà bị lệch mấy cái nhỏ như vậy khá tốn thời gian và mất nhịp tập trung. Đang code mạch này lại phải dừng lại hỏi han, sửa đi sửa lại chỗ đã làm rồi, mà sát mốc demo nên cả team đều bị áp lực với hơi sốt ruột.

**Interviewer:** Nhóm hiện dùng cách nào để ghi lại quyết định và theo dõi việc cần làm?  
**Đức:** Team mình dùng bảng task (GitHub Projects/Trello) để theo dõi tính năng và lỗi chính, còn Discord/Slack để trao đổi hằng ngày. Sau mỗi buổi họp lead sẽ cố gắng gõ lại mấy gạch đầu dòng tóm tắt thả vào kênh chung.

**Interviewer:** Cách đó có điểm nào khiến bạn phải tốn công hoặc thấy chưa ổn không? Lần gần nhất là khi nào?  
**Đức:** Điểm bất ổn nhất là lúc đang chạy build phase thì nhịp họp với thay đổi diễn ra rất nhanh, họp xong ai cũng lao vào code ngay nên gần như không ai để thời gian ngồi ghi lại chi tiết từng quyết định vào từng card task. Như hôm thứ Ba họp xong 40 phút, lead bận xử lý lỗi hệ thống luôn nên tới tận sáng hôm sau mới nhắn bản tóm tắt — mà lúc đó bản tóm tắt cũng bị thiếu một hai quyết định nhỏ, dẫn đến chiều hôm sau ghép code bị vênh nhau.
