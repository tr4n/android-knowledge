# 05. Structured Outputs

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 21 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#82** (`Junior`) — Khi cần phản hồi mà máy đọc được từ model, đâu là khác biệt cốt lõi giữa JSON mode và structured outputs?
- **#83** (`Junior`) — Bạn chỉ ghi 'trả lời bằng JSON' trong prompt, không có ràng buộc schema nào. Điều gì vẫn có thể sai, và việc thêm ràng buộc schema khắc phục được gì?
- **#84** (`Junior`) — Một phản hồi bị ràng buộc bởi JSON schema của bạn. Nhận định nào mô tả đúng phạm vi của sự đảm bảo đó?
- **#85** (`Junior`) — Khi bật structured outputs, nhà cung cấp ép JSON schema lên đầu ra của model bằng cách nào?
- **#86** (`Junior`) — Trong JSON Schema cho một tác vụ trích xuất, làm sao để quy định 'status' phải là một trong ba chuỗi cố định và luôn phải có mặt?
- **#87** (`Junior`) — Khi nào nên dùng response format có ràng buộc thay vì strict mode trên input schema của tool?
- **#88** (`Junior`) — Request structured output của bạn đôi khi trả về JSON không parse được. Nên kiểm tra gì trước khi parse?
- **#89** (`Junior`) — Một request structured output trả về HTTP 200 nhưng nội dung không khớp với schema của bạn. Nguyên nhân khả dĩ nhất là gì?
- **#90** (`Junior`) — Tác vụ trích xuất có ràng buộc schema của bạn trả về start_date và end_date. Vì sao code vẫn nên validate object đã parse?
- **#91** (`Junior`) — Tính năng JSON Schema nào thường không được constrained decoding hỗ trợ và sẽ trả về lỗi nếu bạn đưa vào?
- **#92** (`Junior`) — Bạn phân loại ticket hỗ trợ vào năm nhóm. Vì sao nên dùng trường enum trong schema thay vì parse một nhãn dạng văn bản tự do?
- **#93** (`Junior`) — Một số hóa đơn bạn trích xuất không có ngày đến hạn. Schema nên xử lý trường hợp đó thế nào?
- **#94** (`Junior`) — Vì sao tên trường và description rõ ràng trong schema cải thiện chất lượng structured output, dù ràng buộc vốn đã được áp dụng?
- **#95** (`Junior`) — Lợi ích của việc định nghĩa schema đầu ra bằng Zod hoặc Pydantic rồi truyền vào parse helper của SDK là gì?
- **#96** (`Junior`) — Request đầu tiên với một schema đầu ra mới chậm hơn rõ rệt so với các request sau. Vì sao?
- **#97** (`Junior`) — Bạn cần một map từ mã sản phẩm sang số lượng, nhưng các mã không biết trước và object phải được đóng. Bạn mô hình hóa nó thế nào?
- **#98** (`Junior`) — Vì sao thứ tự các trường trong structured output có thể khác với thứ tự bạn viết trong schema?
- **#99** (`Junior`) — Vì sao ép model gọi một tool cụ thể không phải là cách đáng tin cậy để có đầu ra JSON?
- **#100** (`Junior`) — Vì sao nên đọc văn bản JSON của model bằng một JSON parser thực thụ thay vì dùng regex trên chuỗi thô?
- **#101** (`Junior`) — Bạn stream một structured output để hiển thị tiến độ. Vì sao không thể chạy JSON parser trên từng chunk ngay khi nó đến?
- **#102** (`Junior`) — Vì sao một schema lớn với nhiều trường optional và union có thể bị từ chối hoặc chạy chậm trong request structured output?

---

## Câu hỏi & Câu trả lời nhanh

### #82. Khi cần phản hồi mà máy đọc được từ model, đâu là khác biệt cốt lõi giữa JSON mode và structured outputs?
**Mức độ:** `Junior`

JSON mode đảm bảo JSON parse được, nhưng key và kiểu dữ liệu nào cũng có thể xuất hiện. Structured outputs ràng buộc phản hồi theo schema bạn gửi, nên các trường bắt buộc và kiểu dữ liệu cũng được đảm bảo. Các nhà cung cấp có cả hai đều khuyến nghị dùng structured outputs mỗi khi schema được hỗ trợ, vì JSON mode để việc kiểm tra schema lại cho bạn.

### #83. Bạn chỉ ghi 'trả lời bằng JSON' trong prompt, không có ràng buộc schema nào. Điều gì vẫn có thể sai, và việc thêm ràng buộc schema khắc phục được gì?
**Mức độ:** `Junior`

Một chỉ dẫn trong prompt thường được tuân theo, nhưng không có gì bắt buộc điều đó: bạn có thể nhận cú pháp không hợp lệ, thiếu một trường bắt buộc, hoặc một số bị gửi dưới dạng chuỗi. Ràng buộc schema loại bỏ những lỗi cấu trúc đó. Nó không loại bỏ việc từ chối, vốn vẫn có thể phá vỡ cấu trúc mong đợi.

### #84. Một phản hồi bị ràng buộc bởi JSON schema của bạn. Nhận định nào mô tả đúng phạm vi của sự đảm bảo đó?
**Mức độ:** `Junior`

Ràng buộc này nói về hình thức: JSON hợp lệ, có các trường bắt buộc, đúng kiểu đã khai báo. Không có gì kiểm tra rằng giá hay ngày được trích xuất đúng là giá trị có trong tài liệu. Coi việc tuân thủ schema là tính đúng đắn là sai lầm phổ biến; các nhà cung cấp nói rõ rằng phản hồi có cấu trúc vẫn có thể chứa lỗi.

### #85. Khi bật structured outputs, nhà cung cấp ép JSON schema lên đầu ra của model bằng cách nào?
**Mức độ:** `Junior`

Schema được biên dịch thành một grammar, và ở mỗi bước, bộ sampler loại bỏ mọi token có thể phá vỡ nó. Đó là lý do kết quả hợp lệ ngay từ cách tạo ra, chứ không phải được validate sau đó. Grammar áp dụng cho đầu ra trực tiếp của model, không áp dụng cho phần thinking, vốn vẫn tự do trước câu trả lời có cấu trúc.

### #86. Trong JSON Schema cho một tác vụ trích xuất, làm sao để quy định 'status' phải là một trong ba chuỗi cố định và luôn phải có mặt?
**Mức độ:** `Junior`

JSON Schema biểu diễn các giá trị được phép bằng enum và sự có mặt bằng mảng required của object cha. Description là hướng dẫn để model đọc, không phải ràng buộc. Object và mảng lồng nhau tuân theo cùng quy tắc một cách đệ quy: mỗi object liệt kê properties và các trường required của riêng nó.

### #87. Khi nào nên dùng response format có ràng buộc thay vì strict mode trên input schema của tool?
**Mức độ:** `Junior`

Response format có ràng buộc kiểm soát những gì model nói trong câu trả lời cuối, ví dụ một kết quả trích xuất. Strict mode trên một tool kiểm soát cách model gọi các hàm của bạn: tên tool hợp lệ và tham số khớp với input schema. Hai cơ chế có thể kết hợp trong một request, rất phù hợp với các agent gọi tool rồi trả về kết quả có cấu trúc.

### #88. Request structured output của bạn đôi khi trả về JSON không parse được. Nên kiểm tra gì trước khi parse?
**Mức độ:** `Junior`

Grammar giữ cho mọi token đều hợp lệ, nhưng nếu quá trình sinh chạm max_tokens thì JSON đơn giản dừng lại trước các dấu ngoặc nhọn đóng. Lời gọi vẫn thành công với status 200, nên đọc stop_reason trước là tín hiệu đáng tin cậy duy nhất. Tăng max_tokens thường sẽ cho ra object đầy đủ.

### #89. Một request structured output trả về HTTP 200 nhưng nội dung không khớp với schema của bạn. Nguyên nhân khả dĩ nhất là gì?
**Mức độ:** `Junior`

Từ chối là một phản hồi thành công, không phải lỗi HTTP: stop_reason là refusal và nội dung có thể là văn bản thường bỏ qua schema, và token vẫn bị tính phí. Một keyword không được hỗ trợ trong schema không bị bỏ qua âm thầm: API trả về lỗi 400 kèm chi tiết. Code chỉ kiểm tra status code sẽ cố parse lời từ chối.

### #90. Tác vụ trích xuất có ràng buộc schema của bạn trả về start_date và end_date. Vì sao code vẫn nên validate object đã parse?
**Mức độ:** `Junior`

Ràng buộc schema chỉ kiểm tra kiểu và sự có mặt. Các quy tắc liên trường, như ngày này phải sau ngày kia, và các khoảng giá trị nghiệp vụ nằm ngoài những gì nó đảm bảo. Code ứng dụng phải giữ một bước validation sau khi parse, và từ chối hoặc thử lại request khi một quy tắc nghiệp vụ không được thỏa mãn.

### #91. Tính năng JSON Schema nào thường không được constrained decoding hỗ trợ và sẽ trả về lỗi nếu bạn đưa vào?
**Mức độ:** `Junior`

Giới hạn số, độ dài chuỗi và schema đệ quy nằm ngoài tập con được hỗ trợ, và mọi object phải được đóng bằng additionalProperties đặt là false. Enum, object lồng nhau, mảng và required đều được hỗ trợ. Cách xử lý thường gặp là ghi giới hạn vào description của trường và kiểm tra nó trong code.

### #92. Bạn phân loại ticket hỗ trợ vào năm nhóm. Vì sao nên dùng trường enum trong schema thay vì parse một nhãn dạng văn bản tự do?
**Mức độ:** `Junior`

Với enum, nhãn đến từ một tập cố định, nên một câu lệnh switch trên giá trị đã chuẩn hóa thay thế được việc parse văn bản tự do dễ vỡ. Nó không làm cho lựa chọn trở nên đúng. Cách viết hoa của giá trị enum không được đảm bảo, nên hãy so sánh không phân biệt hoa thường và tránh các nhãn chỉ khác nhau ở chữ hoa chữ thường.

### #93. Một số hóa đơn bạn trích xuất không có ngày đến hạn. Schema nên xử lý trường hợp đó thế nào?
**Mức độ:** `Junior`

Một schema strict buộc model phải tạo ra thứ gì đó cho mọi trường bắt buộc, và khi đầu vào thiếu thông tin, áp lực đó có thể sinh ra một giá trị nghe hợp lý nhưng bịa đặt. Một union với null, hoặc một nhãn unknown trong enum, cho model một lối thoát trung thực mà code của bạn có thể phát hiện và xử lý.

### #94. Vì sao tên trường và description rõ ràng trong schema cải thiện chất lượng structured output, dù ràng buộc vốn đã được áp dụng?
**Mức độ:** `Junior`

Grammar áp đặt hình dạng, không áp đặt ý nghĩa: với bộ giải mã, amount và total đều là số. Schema cũng được đặt vào phần model đọc, nên một description như số tiền tính bằng euro, đã gồm thuế sẽ quyết định giá trị nào được trích xuất. Hướng dẫn của các nhà cung cấp khuyến nghị đặt title và description rõ ràng cho các key quan trọng.

### #95. Lợi ích của việc định nghĩa schema đầu ra bằng Zod hoặc Pydantic rồi truyền vào parse helper của SDK là gì?
**Mức độ:** `Junior`

Helper chuyển model dữ liệu thành một JSON schema, điều chỉnh các ràng buộc không được hỗ trợ bằng cách chuyển chúng vào description, gửi đi, rồi validate phản hồi và trả về một object có kiểu. Cách này tránh việc schema viết tay bị lệch khỏi kiểu mà code của bạn dùng. Việc validate theo các ràng buộc gốc vẫn chạy ở phía client.

### #96. Request đầu tiên với một schema đầu ra mới chậm hơn rõ rệt so với các request sau. Vì sao?
**Mức độ:** `Junior`

Việc biên dịch schema thành grammar tốn thời gian một lần; sau đó nhà cung cấp cache grammar đã biên dịch và dùng lại khi cấu trúc schema không đổi. Thay đổi cấu trúc sẽ kích hoạt một lần biên dịch mới, còn chỉ sửa tên hoặc description thì không. Bản thân model không hề thay đổi gì.

### #97. Bạn cần một map từ mã sản phẩm sang số lượng, nhưng các mã không biết trước và object phải được đóng. Bạn mô hình hóa nó thế nào?
**Mức độ:** `Junior`

Vì additionalProperties phải là false, model chỉ có thể sinh ra các key bạn đã liệt kê; một object không có thuộc tính nào chỉ có thể trả về rỗng. Một mảng các cặp key và value giữ các key động nằm trong schema. Liệt kê mọi mã có thể có dưới dạng optional cũng sẽ chạm giới hạn về số tham số optional.

### #98. Vì sao thứ tự các trường trong structured output có thể khác với thứ tự bạn viết trong schema?
**Mức độ:** `Junior`

Đầu ra giữ thứ tự của schema trong từng nhóm nhưng đặt mọi trường required trước các trường optional. Code đọc trường theo tên sẽ không nhận ra điều này; code dựa vào vị trí thì có. Nếu thứ tự thực sự quan trọng, đánh dấu mọi thuộc tính là required sẽ giữ được thứ tự bạn đã viết.

### #99. Vì sao ép model gọi một tool cụ thể không phải là cách đáng tin cậy để có đầu ra JSON?
**Mức độ:** `Junior`

Ép dùng một tool sẽ trả về lỗi 400 trên nhiều model hiện tại và với một số thiết lập thinking, trong khi lựa chọn auto mặc định vẫn hoạt động. Các phương án thay thế được ghi trong tài liệu là response format có ràng buộc cho một cấu trúc JSON cố định, hoặc strict mode trên tool khi bạn cần tham số hợp lệ.

### #100. Vì sao nên đọc văn bản JSON của model bằng một JSON parser thực thụ thay vì dùng regex trên chuỗi thô?
**Mức độ:** `Junior`

Regex hỏng khi gặp dấu ngoặc kép đã escape, object lồng nhau hoặc một key bị đổi thứ tự, và có thể âm thầm lấy sai giá trị. Parser hoặc trả về toàn bộ cấu trúc, hoặc ném ra một lỗi mà bạn có thể xử lý. Nó chỉ kiểm tra cú pháp, nên validation và việc kiểm tra stop_reason vẫn là các bước riêng.

### #101. Bạn stream một structured output để hiển thị tiến độ. Vì sao không thể chạy JSON parser trên từng chunk ngay khi nó đến?
**Mức độ:** `Junior`

Grammar vẫn áp dụng khi streaming, nhưng các delta là những mảnh của một tài liệu duy nhất: một chunk có thể kết thúc giữa một chuỗi hoặc trước một dấu ngoặc nhọn đóng. Bạn cộng dồn văn bản và parse ở cuối, hoặc dùng một helper của SDK để cộng dồn giúp bạn. Muốn hiển thị từng phần thì cần một parser được xây dựng cho JSON chưa hoàn chỉnh.

### #102. Vì sao một schema lớn với nhiều trường optional và union có thể bị từ chối hoặc chạy chậm trong request structured output?
**Mức độ:** `Junior`

Schema được biên dịch thành grammar, và các tham số optional cùng union nhân không gian trạng thái của nó lên; API áp đặt giới hạn độ phức tạp và trả về lỗi schema quá phức tạp. Các cách khắc phục được ghi trong tài liệu: đặt trường là required ở những chỗ có giá trị mặc định hợp lý, làm phẳng cấu trúc lồng nhau, chỉ đánh dấu strict cho các tool quan trọng, hoặc chia nhỏ công việc.
