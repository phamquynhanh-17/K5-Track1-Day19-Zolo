# Lab ngày 17 — Báo cáo nhóm Zolo

**Tên nhóm:** Zolo  
**Thành viên:** Phạm Quỳnh Anh — 2A202603671  
**Repo:** [K5-Track1-Day17-Zolo](https://github.com/phamquynhanh-17/K5-Track1-Day17-Zolo)  
**Case:** AI ghi chú cuộc họp và theo dõi việc cần làm (case 6).

> **Trạng thái:** Đây là bản chuẩn bị và thiết kế phỏng vấn. Giả thuyết chưa được xác nhận. Chỉ điền Interview Record, Insight Summary và Reflection sau khi có cuộc phỏng vấn thật; không tự tạo quote hay dữ liệu người dùng.

## Vì sao chọn case này

Các cuộc họp nhóm học tập/làm việc là tình huống gần gũi, có thể tuyển người đã trải qua gần đây. Người được phỏng vấn có thể kể lại họ ghi nhớ quyết định và phân công sau cuộc họp như thế nào, họ đã làm gì khi không rõ ai phụ trách hoặc hạn nào, và có việc gì thực sự bị quên hay phải hỏi lại. Case cũng có thể bị bác bỏ: có thể nhóm đã có cách theo dõi tốt, hoặc vấn đề chính là quyết định chưa rõ chứ không phải ghi chú.

# Chặng 1 — Đặt giả thuyết (60 phút)

## 1. Solution directive

**Tóm tắt directive:** Khi cuộc họp online kết thúc, AI dùng bản ghi âm và transcript để viết biên bản tóm tắt các ý chính/quyết định, nhận ra ai nhận việc gì và hạn khi nào, gửi biên bản cùng danh sách việc vào nhóm chat, rồi nhắc từng người trước hạn. Thành viên có thể sửa biên bản và danh sách việc.

**Capability trung tính:** Giúp nhóm lưu lại nội dung đã thống nhất và theo dõi các cam kết sau cuộc họp.

## 2. Change chain

`Cuộc họp kết thúc → người tham gia nhớ/tra lại quyết định và phân công → mỗi người biết việc và hạn của mình → nhóm theo dõi tiến độ và hoàn thành các việc đã thống nhất.`

Các thay đổi nhóm đang giả định, cần kiểm tra:

1. Sau họp, người tham gia có thể không nhớ chính xác quyết định, người phụ trách hoặc thời hạn.
2. Nhóm có thể đang dùng ghi chú, tin nhắn hoặc hỏi lại nhau để khôi phục thông tin và theo dõi công việc.
3. Thiếu thông tin hoặc không theo dõi có thể dẫn đến hỏi lại, chậm việc, trùng việc hoặc bỏ sót; cũng có thể không gây hậu quả đáng kể.

## 3. Actor

| Actor | Vai trò trong tình huống | Điều cần tìm hiểu |
|---|---|---|
| Thành viên nhận việc | Thực hiện một đầu việc sau cuộc họp | Có biết rõ mình nhận gì, hạn nào và đã theo dõi ra sao? |
| Người ghi/chia sẻ biên bản | Ghi quyết định, phân công và gửi lại | Việc ghi/chia sẻ có tốn công hoặc thường bị trì hoãn không? |
| Trưởng nhóm/người điều phối | Chốt việc, người phụ trách, hạn và nhắc tiến độ | Có phải hỏi lại hoặc nhắc nhiều lần không? |

**Actor ưu tiên:** Người tham gia một cuộc họp nhóm học tập hoặc làm việc gần đây, trong đó có ít nhất một quyết định hoặc đầu việc cần theo dõi sau cuộc họp. Ưu tiên người trực tiếp nhận việc hoặc ghi/chia sẻ nội dung.

**Lý do:** Họ có thể kể lại hành vi của chính mình và các sự kiện cụ thể. Người ngoài nhóm dự án của chúng ta vẫn có thể là bạn cùng lớp, nếu họ đáp ứng tiêu chí trên.

## 4. Situation & Job

**Situation giả định:** Sau một cuộc họp nhóm có quyết định hoặc phân công, mỗi thành viên cần nhớ phần việc của mình và phối hợp để hoàn thành đúng hạn.

**Situation & Job statement:** Khi cuộc họp nhóm kết thúc và có việc cần làm tiếp, thành viên cần biết nhóm đã thống nhất điều gì, ai phụ trách từng việc và hạn nào, bằng cách xem lại ghi chú/tin nhắn hoặc hỏi nhau.

**JTBD hypothesis:** Khi cuộc họp kết thúc, tôi muốn nắm lại chính xác các quyết định và cam kết liên quan đến mình, để có thể bắt đầu và hoàn thành phần việc mà không phải đoán hoặc liên tục hỏi lại nhóm.

## 5. Pain hypotheses cạnh tranh

**A — Thông tin sau họp khó truy lại:** Sau cuộc họp, thành viên khó nhớ hoặc tìm lại quyết định, người phụ trách hay thời hạn vì ghi chú/tin nhắn phân tán hoặc không rõ; việc đó khiến họ phải hỏi lại, chậm bắt đầu hoặc bỏ sót đầu việc.

**B — Vấn đề là thống nhất trách nhiệm, không phải ghi chú:** Nhóm đã có thể xem lại nội dung, nhưng ngay trong cuộc họp chưa chốt rõ việc, người phụ trách hoặc hạn. Biên bản tốt hơn không tự giải quyết được sự mơ hồ này.

**Giả thuyết ưu tiên điều tra:** A; chủ động hỏi để phân biệt với B và khả năng không có pain đáng kể.

**Điều có thể làm giả thuyết A sai:** Người tham gia nhớ và tra cứu được việc sau họp; công cụ hiện tại hoạt động tốt; không phải hỏi lại, nhắc lại hoặc chịu hậu quả; hoặc vấn đề xảy ra ở khâu ra quyết định/phân công chứ không phải lưu và theo dõi thông tin.

## 6. Evidence Map

| Cần tìm | Evidence khiến nhóm tin hơn | Evidence khiến nhóm nghi ngờ/sửa giả thuyết |
|---|---|---|
| Sự kiện cuộc họp gần đây | Nêu được cuộc họp, mục đích, việc được thống nhất | Không có cuộc họp/đầu việc gần đây, không trực tiếp tham gia |
| Hành vi sau họp | Mở ghi chú/tin nhắn, tự ghi việc, hỏi lại, nhắc người khác | Không cần tra cứu hoặc có nguồn ghi nhận rõ và dễ dùng |
| Barrier cụ thể | Không rõ nội dung, người nhận việc, hạn; khó tìm thông tin | Phân công rõ từ đầu, truy lại nhanh, không gặp trở ngại |
| Workaround/effort | Ghi lại nhiều nơi, chụp màn hình, nhắn xác nhận, hỏi nhóm | Cách hiện tại đơn giản, không tốn công đáng kể |
| Hậu quả đã xảy ra | Trễ, quên, trùng việc, hiểu lệch, mất thời gian hỏi lại | Không có hậu quả hoặc sự cố không liên quan đến ghi nhớ/theo dõi |
| Cách giải thích cạnh tranh | Nhóm chưa chốt rõ quyết định hoặc trách nhiệm | Thông tin đã rõ; nguyên nhân ở nguồn lực/ưu tiên khác |

**Problem Hypothesis mang sang Chặng 2:** Sau một cuộc họp nhóm có đầu việc tiếp theo, một số thành viên có thể khó truy lại quyết định, người phụ trách hoặc thời hạn; họ phải dựa vào ghi nhớ, tìm nhiều nơi hoặc hỏi lại, có thể dẫn đến chậm trễ/bỏ sót. Cần kiểm tra mức độ thường gặp và xem nguyên nhân thực sự là ghi chú/theo dõi hay việc phân công chưa rõ.

**Điều cần đúng để giả thuyết đứng vững:** Người tham gia kể được sự kiện cụ thể; có hành vi/workaround sau họp; có barrier và effort/hậu quả quan sát được; vấn đề đủ đáng kể để họ chủ động xử lý.

**Điều có thể khiến nhóm sửa/bác bỏ:** Không ai phải tra cứu/hỏi lại; công cụ hiện tại đáp ứng tốt; không có hậu quả; hoặc nguyên nhân là nhóm chưa thống nhất trách nhiệm trong cuộc họp.

### Solution Parking Lot — chưa pitch trong problem interview

| Hướng giải quyết có thể nghiên cứu sau | AI / không AI |
|---|---|
| Mẫu biên bản ngắn với quyết định, việc, người phụ trách, hạn | Không AI |
| Cuối họp, người điều phối đọc lại và xác nhận phân công | Không AI |
| Danh sách việc chung có người phụ trách và hạn | Không AI |
| Tóm tắt transcript và trích đoạn liên quan để tra cứu | AI |
| Nhận diện đầu việc/người/hạn từ nội dung họp rồi cho người dùng xác nhận | AI |

**CHECKPOINT 1 — Problem Hypothesis:** Có chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence, hai giải thích cạnh tranh, và điều kiện có thể làm giả thuyết sai. Hoàn tất checkpoint này với giả thuyết, không tuyên bố đó là fact về người dùng.

# Chặng 2 — Chuẩn bị phỏng vấn (30 phút)

## Big 3

| Điều cần học | Evidence cần tìm | Điều khiến nhóm xem lại giả thuyết |
|---|---|---|
| 1. Sau cuộc họp gần nhất có việc tiếp theo, người tham gia đã làm gì để nhớ và theo dõi phần việc? | Kể theo trình tự: ghi ở đâu, xem lại khi nào, bắt đầu làm ra sao | Không có đầu việc tiếp theo hoặc không cần lưu/theo dõi |
| 2. Có lúc nào họ không rõ quyết định, người phụ trách hoặc hạn không? *(câu hỏi đáng sợ)* | Một tình huống cụ thể, hành vi hỏi lại/tìm kiếm và lý do | Mọi thứ rõ ngay từ đầu; không cần hỏi/tìm lại |
| 3. Điều gì xảy ra vì cách theo dõi hiện tại? | Hậu quả thực tế, effort, trễ/quên/trùng việc hoặc xác nhận không có hậu quả | Không có ảnh hưởng đáng kể; hoặc nguyên nhân là phân công chưa rõ/thiếu nguồn lực |

## Conversation Guide

**Tiêu chí tuyển:** Đã tham gia cuộc họp nhóm học tập hoặc làm việc trong **7 ngày gần đây**, sau cuộc họp có ít nhất một quyết định hoặc đầu việc cần theo dõi.

**Recruitment check (không tính là evidence chính):** “Trong 7 ngày qua bạn có tham gia buổi họp nhóm nào mà sau đó có việc cần làm tiếp không?” Nếu không, tìm người khác phù hợp.

**Lời mở đầu:** “Mình đang tìm hiểu cách các nhóm phối hợp sau cuộc họp. Mình muốn nghe về một buổi họp cụ thể gần đây, không có câu trả lời đúng sai. Mình xin phép ghi âm để ghi chép chính xác, chỉ dùng cho bài lab và không chia sẻ công khai. Bạn có đồng ý không? Mình chỉ bắt đầu ghi sau khi bạn đồng ý.”

**Story opener:** “Kể mình nghe về buổi họp nhóm gần nhất mà sau đó nhóm có việc cần làm tiếp nhé. Buổi họp đó diễn ra thế nào?”

**Big 3 questions:**

1. “Sau buổi họp đó, bạn đã làm gì để nhớ phần việc của mình và những gì nhóm thống nhất?”
2. “Có đoạn nào sau buổi họp bạn phải tìm lại thông tin hoặc hỏi ai đó cho rõ không? Kể mình nghe lần cụ thể gần nhất.”
3. “Rồi chuyện gì xảy ra với các đầu việc đó? Có việc nào bị chậm, quên, trùng hoặc phải nhắc lại không? Bạn đã xử lý thế nào?”

**Probe bank — dùng khi cần đào sâu:**

- “Lúc đó chuyện gì xảy ra tiếp theo?”
- “Bạn đã làm gì cụ thể?”
- “Bạn ghi/xem thông tin ở đâu?”
- “Bạn nhớ việc đó mất khoảng bao lâu không?”
- “Ai là người bạn hỏi? Bạn hỏi điều gì?”
- “Vì sao bạn chọn cách đó?”
- “Kết quả cuối cùng thế nào?”
- “Lần gần nhất trước đó là khi nào?”

**Phản xạ khi câu chuyện lệch:**

| User đưa ra | Phản xạ | Câu quay lại evidence |
|---|---|---|
| Khen ý tưởng hoặc nói “cái này hay” | Deflect | “Cảm ơn bạn. Trong buổi họp vừa kể, sau đó bạn đã làm gì?” |
| Nói chung chung hoặc dự đoán tương lai | Anchor | “Lần gần nhất việc đó xảy ra là khi nào?” |
| Đề xuất tính năng | Dig | “Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý tình huống đó ra sao?” |

**Tự rà soát guide:** Không nhắc AI, tự động ghi âm, bot, tóm tắt hay nhắc việc; không hỏi ý kiến về solution; opener neo vào một cuộc họp thật; câu hỏi có thể phát hiện cả không-pain và cách giải thích B.

**CHECKPOINT 2 — Interview-ready:** Guide tuyển đúng người, bắt đầu bằng sự kiện gần nhất, Big 3 nối với điều cần học, probe đi vào hành vi/workaround/hậu quả, không pitch solution. Xin consent trước khi ghi âm.

# Chặng 3 — Phỏng vấn (45 phút)

> Mỗi thành viên phỏng vấn một người ngoài nhóm. Người đó có thể là bạn cùng lớp nhưng không phải thành viên nhóm. Chỉ ghi âm sau khi họ đồng ý; không cho xem solution directive.

## Interview Record — tạo một bản cho mỗi interviewer

**Interviewer:** [họ tên — mã học viên]  
**Mã người tham gia:** [mã/biệt danh]  
**Ngày:** [điền]  
**Đạt tiêu chí tuyển:** Có / Không  
**Đồng ý ghi âm:** Có / Không  
**Tên và cách liên hệ để mời thử prototype ngày 19:** [ghi riêng, chỉ sau khi xin phép]

| Điều cần giữ lại | Ghi facts/lời kể trước; diễn giải riêng |
|---|---|
| Câu chuyện gần nhất: cuộc họp nào, nhóm đang cố làm gì? | [điền từ interview] |
| Người tham gia thực sự đã làm gì sau họp? | [điền theo trình tự] |
| Khó khăn và workaround | [điền, hoặc “không nêu”] |
| Hậu quả/chi phí thực tế | [điền, hoặc “không nêu”] |
| Điều bất ngờ/trái giả thuyết | [điền] |
| Exact quote | “[ghi nguyên văn, không làm đẹp lời]” |
| Diễn giải của interviewer | [điền riêng sau khi ghi facts] |

**Practice Note**

- Câu hỏi giúp người tham gia kể cụ thể: [điền]
- Tín hiệu hành vi/workaround/hậu quả đã follow: [điền]
- Chỗ mình có thể đã dẫn dắt, nói nhiều hoặc bỏ lỡ: [điền]
- Lần sau mình sẽ đổi: [điền]

**CHECKPOINT 3 — Practice completed:** Mỗi thành viên có một Interview Record của lượt mình, người tham gia đúng tiêu chí, đã consent ghi âm, có recording và transcript đi kèm. Không coi lời khen hoặc “mình sẽ dùng” là bằng chứng pain.

# Chặng 4 — Tổng hợp insight và nộp bài (15 phút)

> Hoàn thiện sau khi cả nhóm có dữ liệu phỏng vấn. Mỗi dòng evidence phải truy được về notes/transcript. Không dùng dự đoán trong Chặng 1 làm kết quả.

## Evidence table

| Thành viên | Người dùng nói/làm gì? (quote/fact) | Nhóm hiểu điều đó nghĩa là gì? | Ủng hộ / bác bỏ / chưa rõ |
|---|---|---|---|
| 1 | [quote hoặc hành vi thật] | [diễn giải] | [chọn + lý do] |
| 2 | [quote hoặc hành vi thật] | [diễn giải] | [chọn + lý do] |
| 3 | [quote hoặc hành vi thật] | [diễn giải] | [chọn + lý do] |

## Insight Summary

- **Insight 1:** [một câu, kèm evidence nguyên văn/fact]
- **Insight 2:** [nếu có, kèm evidence]
- **Insight 3:** [nếu có, kèm evidence]
- **Giả thuyết:** Được ủng hộ / Bị bác bỏ / Chưa đủ bằng chứng — [lý do gắn với evidence]
- **Ẩn số còn lại:** [điều cần hỏi hoặc thử tiếp]

**Đối chiếu bốn câu:**

- Hành vi/workaround nào lặp lại ở ít nhất hai người? [điền]
- Cách giải thích A hay B được evidence ủng hộ? Có gì bị bác bỏ/chưa ai nhắc? [điền]
- Điều gì bất ngờ ngoài giả thuyết ban đầu? [điền]
- Điều gì cần hỏi thêm hoặc thử ở ngày 19? [điền]

## Reflection — mỗi thành viên tự viết

**[Họ tên — mã học viên]**

1. Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng/giả thuyết? [tự viết]
2. Câu hỏi nào giúp người dùng kể tình huống cụ thể? Mình dẫn dắt hoặc bỏ lỡ tín hiệu ở đâu? [tự viết]
3. Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì? [tự viết]

**CHECKPOINT 4 — Synthesis & Reflection:** Insight có quote/fact thật; facts và diễn giải tách riêng; trạng thái giả thuyết ghi rõ ủng hộ/bác bỏ/chưa đủ bằng chứng; có ẩn số; từng thành viên tự viết reflection. Ba cuộc phỏng vấn chưa đủ để tuyên bố validated.

# Nội dung README và cấu trúc nộp

README cần đủ sáu phần: (1) case; (2) Problem Hypothesis Brief; (3) Conversation Guide; (4) Insight Summary; (5) Reflection từng thành viên; (6) AI Support Log.

```text
K5-Track1-Day17-Zolo/
├── TEAM.md
├── README.md
└── interview/
    ├── 2A202603671-notes.md
    ├── 2A202603671-recording.m4a (hoặc recording-link.md)
    └── 2A202603671-transcript.md
```

> Đề bài ghi nhóm ba người; bổ sung thêm hai thành viên và ba bộ interview files trước khi nộp. Mỗi thành viên cần có notes, recording/link và transcript riêng.

**AI Support Log — bản nháp cần rà soát:** Nhóm dùng AI để chuyển đề bài thành cấu trúc báo cáo, gợi ý giả thuyết cạnh tranh và rà soát cách hỏi trung tính. AI không phỏng vấn, không tạo dữ liệu/quote và không viết reflection thay thành viên. Nhóm cần ghi lại chính xác AI đã hỗ trợ gì và mọi nội dung đã tự sửa.

## Checklist trước khi nộp

- [ ] Repo tên `K5-Track1-Day17-Zolo`; TEAM.md có đủ ba thành viên và mã học viên.
- [ ] README có đủ sáu phần, cập nhật theo case mới.
- [ ] Mỗi thành viên có notes của lượt mình làm interviewer.
- [ ] Mỗi interview có recording hoặc link và transcript.
- [ ] Đã xin consent trước khi ghi âm; link mở được với giảng viên/TA và không để công khai.
- [ ] Người tham gia đạt tiêu chí tuyển; đã xin phép lưu cách liên lạc để mời thử prototype ngày 19.
- [ ] Evidence nguyên văn/facts tách khỏi diễn giải; không bịa dữ liệu.
- [ ] Nêu rõ giả thuyết ủng hộ/bác bỏ/chưa đủ bằng chứng; không tuyên bố validated.
- [ ] AI Support Log phản ánh đúng cách nhóm dùng AI.

**Lưu ý hạn nộp:** Đề bài trong tài liệu ghi hạn 23:59 ngày 1/12. Nếu nhóm đang nộp sau ngày này, kiểm tra lại với giảng viên/TA về hạn hiện hành.
