# 02. Prompt Engineering cơ bản

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 21 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#21** (`Junior`) — Trong một request chat, system prompt đảm nhận vai trò gì so với các message user và assistant?
- **#22** (`Junior`) — Few-shot prompting nghĩa là gì khi bạn viết prompt cho một model ngôn ngữ?
- **#23** (`Junior`) — Cách viết lại nào của prompt 'Tóm tắt báo cáo này' giúp chỉ dẫn rõ ràng hơn với model?
- **#24** (`Junior`) — Một đồng đội đề xuất làm colleague test trước khi đưa prompt vào sử dụng. Bài test đó kiểm tra điều gì?
- **#25** (`Junior`) — Prompt của bạn ghi NEVER USE ELLIPSES mà model vẫn thỉnh thoảng vi phạm. Thay đổi nào có khả năng giúp nó khái quát hóa nhất?
- **#26** (`Junior`) — Bạn muốn văn xuôi thuần, không có markdown. Chỉ dẫn nào là cách hiệu quả hơn để định hướng định dạng?
- **#27** (`Junior`) — Một bot hỗ trợ có persona, chính sách và thông tin nền về sản phẩm cố định, cùng câu hỏi của từng khách hàng. Bạn nên phân chia chúng thế nào?
- **#28** (`Junior`) — Thêm một câu như 'Bạn là trợ lý hỗ trợ cho một sản phẩm tính lương' vào system prompt mang lại điều gì?
- **#29** (`Junior`) — Bạn đang chọn ví dụ few-shot cho một bộ phân loại ticket. Tập ví dụ nào là lựa chọn tốt nhất?
- **#30** (`Junior`) — Với một ví dụ duy nhất trong prompt, model lặp lại đúng độ dài và cách diễn đạt của nó cho mọi input. Cách khắc phục tốt nhất là gì?
- **#31** (`Junior`) — Vì sao nên bọc các phần của một prompt dài trong tag XML như instructions, context và input?
- **#32** (`Junior`) — Bạn gửi một hợp đồng dài và đặt câu hỏi về nó. Hợp đồng và câu hỏi nên đặt ở đâu trong prompt?
- **#33** (`Junior`) — Bạn cần mỗi câu trả lời được phân loại là Positive, Negative hoặc Mixed, không thêm gì khác. Prompt nên làm gì?
- **#34** (`Junior`) — Khi nào chỉ dẫn trong prompt nên được viết thành danh sách các bước đánh số thay vì một đoạn văn?
- **#35** (`Junior`) — Khi nào một prompt zero-shot, chỉ có chỉ dẫn và không có ví dụ, thường là đủ?
- **#36** (`Junior`) — Vì sao các team giữ phần cố định của prompt trong một template và chèn dữ liệu của từng request vào dưới dạng biến?
- **#37** (`Junior`) — Prefill phần đầu câu trả lời của assistant từng được dùng để cố định định dạng. Trên các model Claude hiện nay, điều gì thay thế nó?
- **#38** (`Junior`) — Một prompt ghi 'Tạo một dashboard phân tích' và kết quả rất sơ sài. Nguyên nhân khả dĩ nhất là gì?
- **#39** (`Junior`) — Một prompt từng hoạt động tốt nay cho câu trả lời kém với các input mới. Bạn nên làm gì trước khi viết lại nó từ đầu?
- **#40** (`Junior`) — Bạn muốn cải thiện một prompt. Cách lặp nào cho bạn biết một thay đổi có thực sự giúp ích hay không?
- **#41** (`Junior`) — Assistant của bạn chạy các tool rồi trả lời bằng một dòng cụt lủn, trong khi người dùng muốn biết đã làm những gì. Bạn nên thêm gì?

---

## Câu hỏi & Câu trả lời nhanh

### #21. Trong một request chat, system prompt đảm nhận vai trò gì so với các message user và assistant?
**Mức độ:** `Junior`

System prompt do nhà vận hành viết, nằm ngoài cuộc hội thoại, và định khung cho mọi lượt. Message user mang yêu cầu và dữ liệu; message assistant mang các câu trả lời trước đó của model, và bạn thậm chí có thể tự viết chúng. Không có gì được ghi nhớ giữa các request: ứng dụng gửi lại toàn bộ lịch sử mỗi lần.

### #22. Few-shot prompting nghĩa là gì khi bạn viết prompt cho một model ngôn ngữ?
**Mức độ:** `Junior`

Few-shot (hay multishot) prompting đặt các cặp input và output mẫu ngay trong prompt. Model không thay đổi gì: các ví dụ chỉ định hướng request hiện tại, đó là lý do chúng là một trong những cách đáng tin cậy nhất để điều chỉnh định dạng và giọng văn. Ngược lại, fine-tuning tiếp tục huấn luyện và thay đổi trọng số.

### #23. Cách viết lại nào của prompt 'Tóm tắt báo cáo này' giúp chỉ dẫn rõ ràng hơn với model?
**Mức độ:** `Junior`

Một chỉ dẫn rõ ràng nêu tác vụ, người đọc, các ràng buộc và kết quả mong đợi, để model không phải đoán. Các từ nhấn mạnh không thêm thông tin, một persona chuyên gia chung chung tạo giọng văn nhưng không nêu người đọc, độ dài hay trọng tâm, và việc bảo model tự suy ra người đọc để ngỏ các lựa chọn then chốt.

### #24. Một đồng đội đề xuất làm colleague test trước khi đưa prompt vào sử dụng. Bài test đó kiểm tra điều gì?
**Mức độ:** `Junior`

Lời khuyên là đưa prompt cho một đồng nghiệp có ít ngữ cảnh và nhờ họ làm theo: nếu họ bối rối thì model cũng sẽ bối rối. Bài test kiểm tra chính prompt, trước khi có bất kỳ output nào, nên rất rẻ. Review một mẫu câu trả lời là đánh giá (evaluation), một bước riêng và diễn ra sau.

### #25. Prompt của bạn ghi NEVER USE ELLIPSES mà model vẫn thỉnh thoảng vi phạm. Thay đổi nào có khả năng giúp nó khái quát hóa nhất?
**Mức độ:** `Junior`

Nêu động cơ cho model biết quy tắc phục vụ mục tiêu nào, nhờ đó nó cũng tránh được những thứ khác mà engine text-to-speech sẽ gặp khó. Một quy tắc trơ trụi viết in hoa chỉ thêm sự nhấn mạnh chứ không cho biết mục tiêu, nên model không thể mở rộng nó sang những trường hợp mà quy tắc không nêu ra.

### #26. Bạn muốn văn xuôi thuần, không có markdown. Chỉ dẫn nào là cách hiệu quả hơn để định hướng định dạng?
**Mức độ:** `Junior`

Mô tả hình thức mong muốn cho model một thứ để tạo ra, trong khi chỉ dẫn phủ định chỉ nêu điều cần tránh và để ngỏ phương án thay thế. Ví dụ trong tài liệu thay lệnh cấm markdown bằng yêu cầu viết các đoạn văn xuôi trôi chảy. Cho văn phong của chính prompt khớp với output mong muốn cũng có ích: một prompt đầy markdown sẽ kéo theo markdown.

### #27. Một bot hỗ trợ có persona, chính sách và thông tin nền về sản phẩm cố định, cùng câu hỏi của từng khách hàng. Bạn nên phân chia chúng thế nào?
**Mức độ:** `Junior`

System prompt mang những gì nhà vận hành muốn áp dụng ở mọi lượt: vai trò, quy tắc và thông tin nền không đổi. Message user mang yêu cầu tại thời điểm đó và dữ liệu của nó. System prompt không chỉ được đọc một lần: ứng dụng gửi lại nó cùng toàn bộ lịch sử trong mỗi request, nhờ vậy các quy tắc đó luôn có hiệu lực.

### #28. Thêm một câu như 'Bạn là trợ lý hỗ trợ cho một sản phẩm tính lương' vào system prompt mang lại điều gì?
**Mức độ:** `Junior`

Đặt vai trò trong system prompt là một đòn bẩy rẻ: một câu đã thay đổi từ vựng, giọng văn và những gì model coi là liên quan. Nó không thêm kiến thức nào, vì kiến thức đến từ huấn luyện hoặc từ ngữ cảnh, và nó không cưỡng chế gì: API không từ chối request nào vì một persona, nên việc giới hạn phạm vi cần quy tắc và kiểm tra rõ ràng.

### #29. Bạn đang chọn ví dụ few-shot cho một bộ phân loại ticket. Tập ví dụ nào là lựa chọn tốt nhất?
**Mức độ:** `Junior`

Ví dụ tốt phản ánh input thực tế, bao quát các nhãn và edge case mà bộ phân loại sẽ gặp, và nằm trong tag riêng để model không nhầm chúng với chỉ dẫn. Một tập lấy từ một nhãn hay một dòng sản phẩm duy nhất sẽ dạy một độ lệch (bias) mà người viết không hề muốn dạy.

### #30. Với một ví dụ duy nhất trong prompt, model lặp lại đúng độ dài và cách diễn đạt của nó cho mọi input. Cách khắc phục tốt nhất là gì?
**Mức độ:** `Junior`

Từ một ví dụ, model không thể biết đặc điểm nào quan trọng, nên nó sao chép tất cả, kể cả những chi tiết ngẫu nhiên như độ dài và cách diễn đạt. Nhiều ví dụ đa dạng cho thấy điều gì giữ nguyên (định dạng) và điều gì có thể thay đổi (nội dung). Bảo model bỏ qua ví dụ là vứt bỏ chính sự định hướng mà bạn thêm ví dụ vào để có được.

### #31. Vì sao nên bọc các phần của một prompt dài trong tag XML như instructions, context và input?
**Mức độ:** `Junior`

Tag chỉ là văn bản thường, không có ý nghĩa đặc biệt nào với API; chúng có ích vì đánh dấu nơi mỗi loại nội dung bắt đầu và kết thúc. Hãy dùng tên nhất quán, có tính mô tả, và lồng chúng vào nhau khi nội dung có thứ bậc, chẳng hạn mỗi document nằm trong một tag documents. Chúng cấu trúc hóa input; chúng không ràng buộc output.

### #32. Bạn gửi một hợp đồng dài và đặt câu hỏi về nó. Hợp đồng và câu hỏi nên đặt ở đâu trong prompt?
**Mức độ:** `Junior`

Với input dài, lời khuyên là đặt tài liệu gần đầu và đặt truy vấn, chỉ dẫn và ví dụ sau đó; thử nghiệm cho thấy câu trả lời tốt hơn khi truy vấn nằm ở cuối, đặc biệt khi có nhiều tài liệu. Thay tài liệu bằng bản tóm tắt của riêng bạn sẽ làm mất những chi tiết mà câu hỏi có thể cần đến.

### #33. Bạn cần mỗi câu trả lời được phân loại là Positive, Negative hoặc Mixed, không thêm gì khác. Prompt nên làm gì?
**Mức độ:** `Junior`

Cụ thể về output nghĩa là liệt kê các giá trị được phép, nói rõ cần bỏ gì và đưa một mẫu đã định dạng, như một prompt định tuyến ticket làm với các intent cố định của nó. Nếu code sử dụng kết quả, code vẫn phải kiểm tra hợp lệ, vì một chỉ dẫn bằng ngôn ngữ tự nhiên chỉ định hướng định dạng chứ không cưỡng chế được.

### #34. Khi nào chỉ dẫn trong prompt nên được viết thành danh sách các bước đánh số thay vì một đoạn văn?
**Mức độ:** `Junior`

Lời khuyên là trình bày các bước tuần tự dưới dạng danh sách đánh số hoặc gạch đầu dòng khi thứ tự hoặc tính đầy đủ là quan trọng: mỗi bước trở thành một mục hiển thị rõ mà model có thể làm theo và người review có thể kiểm tra. Model đọc văn xuôi tốt, nên một yêu cầu ngắn không có thứ tự cố định thì không cần danh sách.

### #35. Khi nào một prompt zero-shot, chỉ có chỉ dẫn và không có ví dụ, thường là đủ?
**Mức độ:** `Junior`

Không có ví dụ, model chỉ dựa vào chỉ dẫn, điều này hiệu quả khi chỉ dẫn xác định rõ tác vụ. Ví dụ đáng được thêm vào khi model có vẻ đoán mò định dạng hoặc nhãn, vì vài cặp input và output thể hiện được những gì lời mô tả khó diễn đạt. Chúng được gửi kèm mỗi request, nên là một chi phí input lặp lại.

### #36. Vì sao các team giữ phần cố định của prompt trong một template và chèn dữ liệu của từng request vào dưới dạng biến?
**Mức độ:** `Junior`

Template tách phần cố định (vai trò, quy tắc, định dạng, ví dụ) khỏi phần thay đổi theo từng lần gọi, chẳng hạn một ticket được chèn vào trong một tag request. Toàn bộ prompt sau khi điền vẫn được gửi mỗi lần và vẫn tính vào context window; lợi ích là tính nhất quán, dễ test trên nhiều input hơn và một vị trí rõ ràng cho dữ liệu input.

### #37. Prefill phần đầu câu trả lời của assistant từng được dùng để cố định định dạng. Trên các model Claude hiện nay, điều gì thay thế nó?
**Mức độ:** `Junior`

Các model hiện nay từ chối một message assistant cuối cùng dùng làm prefill bằng lỗi 400. Request nên kết thúc bằng một message user; JSON phải tuân theo schema thì đi qua structured outputs, còn các định dạng khác được mô tả trong system prompt. Một chỉ dẫn không đảm bảo câu trả lời bắt đầu ra sao, nên code vẫn phải kiểm tra văn bản.

### #38. Một prompt ghi 'Tạo một dashboard phân tích' và kết quả rất sơ sài. Nguyên nhân khả dĩ nhất là gì?
**Mức độ:** `Junior`

Lời khuyên nói rằng nếu bạn muốn nhiều hơn mức tác vụ đòi hỏi tối thiểu, bạn phải yêu cầu điều đó thay vì hy vọng model tự suy ra; cách sửa là thêm yêu cầu đưa vào nhiều tính năng liên quan và vượt ra ngoài những thứ cơ bản. Giới hạn token sẽ cắt câu trả lời giữa chừng, với stop_reason là max_tokens, chứ không tạo ra một phiên bản tối giản gọn gàng.

### #39. Một prompt từng hoạt động tốt nay cho câu trả lời kém với các input mới. Bạn nên làm gì trước khi viết lại nó từ đầu?
**Mức độ:** `Junior`

Mỗi nguyên nhân có cách sửa riêng: một chỉ dẫn có thể hiểu theo hai cách cần được diễn đạt lại, thiếu thông tin nền thì cần bổ sung ngữ cảnh, và một ví dụ bị model sao chép thì cần được đa dạng hóa. Đọc các lỗi trước cho bạn biết trường hợp nào đang xảy ra; viết lại toàn bộ có thể xóa mất những gì đang hoạt động và che giấu nguyên nhân thực sự, còn một lời nhắc chung chung về sự cẩn thận không thêm thông tin gì.

### #40. Bạn muốn cải thiện một prompt. Cách lặp nào cho bạn biết một thay đổi có thực sự giúp ích hay không?
**Mức độ:** `Junior`

Làm việc với prompt là một chu trình: xác định tiêu chí thành công, xây dựng test case, đo lường, điều chỉnh. Giữ cố định input giúp hai phiên bản so sánh được với nhau, và thay đổi từng yếu tố một cho bạn biết chỉnh sửa nào gây ra khác biệt. Input mới hoặc các chỉnh sửa gộp chung trộn lẫn nhiều tác động, nên không thể truy ra nguồn gốc của một cải thiện hay một sự thụt lùi (regression).

### #41. Assistant của bạn chạy các tool rồi trả lời bằng một dòng cụt lủn, trong khi người dùng muốn biết đã làm những gì. Bạn nên thêm gì?
**Mức độ:** `Junior`

Các model hiện nay ít dài dòng hơn và có thể bỏ qua phần tóm tắt sau các tool call, chuyển thẳng sang hành động tiếp theo. Độ dài được định hướng bằng cách yêu cầu: hãy đề nghị một bản tóm tắt ngắn về công việc đã làm, hoặc yêu cầu câu trả lời súc tích khi câu trả lời quá dài. Một danh sách từ bị cấm chỉ nói điều cần tránh mà không mô tả bản báo cáo bạn muốn.
