# 03. Messages API cơ bản

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#42** (`Junior`) — Một chatbot chỉ gửi tin nhắn mới nhất của người dùng trong mỗi lần gọi, và model bỏ qua mọi thứ đã nói trước đó. Điều gì giải thích hiện tượng này?
- **#43** (`Junior`) — Mỗi request Messages API bắt buộc phải có những trường nào, và mỗi trường kiểm soát điều gì?
- **#44** (`Junior`) — Tại sao code nên đọc stop_reason trước khi dùng content của một response Messages API?
- **#45** (`Junior`) — Trong một request Messages API, bạn đặt system prompt dùng để thiết lập vai trò và quy tắc cho assistant ở đâu?
- **#46** (`Junior`) — Mảng messages của một request Messages API nhiều lượt nên được sắp xếp như thế nào?
- **#47** (`Junior`) — Phần content của một response Messages API là một mảng. Cách an toàn để lấy text của câu trả lời là gì?
- **#48** (`Junior`) — max_tokens giới hạn điều gì trong một request Messages API, và một câu trả lời bị nó cắt trông như thế nào?
- **#49** (`Junior`) — Tại sao một ứng dụng production lại ghi log object usage trả về cùng mỗi response Messages API?
- **#50** (`Junior`) — Một lần gọi trả về HTTP 200 với stop_reason refusal, một lần khác trả về 529 overloaded_error. Chúng khác nhau thế nào?
- **#51** (`Junior`) — Cặp status lỗi của Claude API và ý nghĩa nào dưới đây là đúng?
- **#52** (`Junior`) — Một client nhận được HTTP 429 rate_limit_error kèm header retry-after. Điều này báo hiệu gì, và client nên làm gì?
- **#53** (`Junior`) — Một ứng dụng chỉ gửi vài request mỗi phút nhưng vẫn liên tục nhận lỗi 429. Nguyên nhân khả dĩ là gì?
- **#54** (`Junior`) — Khi nào việc bật streaming cho một lần gọi Messages API đáng giá nhất so với phần code xử lý event phải viết thêm?
- **#55** (`Junior`) — API key của một ứng dụng gọi Messages API từ front end web hoặc mobile nên được đặt ở đâu?
- **#56** (`Junior`) — SDK chính thức đảm nhận những gì mà một lời gọi HTTP thô tới Messages API để lại cho code của bạn?
- **#57** (`Junior`) — Bạn truyền stop_sequences để việc sinh dừng lại tại một chuỗi marker. Response cho biết marker nào đã được kích hoạt như thế nào?
- **#58** (`Junior`) — Header anthropic-version cố định điều gì trong một request, tách biệt với trường model?
- **#59** (`Junior`) — Khi nào content của một message bắt buộc phải là một mảng content block thay vì một chuỗi thường?
- **#60** (`Junior`) — Tại sao ứng dụng nên nối toàn bộ mảng content của response vào lịch sử, chứ không chỉ phần text đã trích ra?
- **#61** (`Junior`) — Với Responses API của OpenAI, một request có thể trỏ đến một response trước đó qua id của nó. Điều đó thay đổi gì?

---

## Câu hỏi & Câu trả lời nhanh

### #42. Một chatbot chỉ gửi tin nhắn mới nhất của người dùng trong mỗi lần gọi, và model bỏ qua mọi thứ đã nói trước đó. Điều gì giải thích hiện tượng này?
**Mức độ:** `Junior`

Model không giữ lại gì giữa hai request: mỗi lần gọi chỉ được trả lời dựa trên những gì request đó chứa. Ứng dụng là bên nắm giữ lịch sử và gửi lại nó trong messages mỗi lần. Đây cũng là lý do một cuộc chat dài càng tốn kém hơn cho mỗi lượt, vì mọi lượt trước đó đều bị tính phí lại dưới dạng input token.

### #43. Mỗi request Messages API bắt buộc phải có những trường nào, và mỗi trường kiểm soát điều gì?
**Mức độ:** `Junior`

model, messages và max_tokens là các trường bắt buộc duy nhất. System prompt là tùy chọn, và streaming bị tắt trừ khi bạn yêu cầu. Gửi các thiết lập sampling không phải là một lựa chọn mặc định an toàn: phiên bản API hiện tại từ chối chúng với lỗi 400 trên mọi model, nên một request tối thiểu sẽ bỏ hẳn chúng ra.

### #44. Tại sao code nên đọc stop_reason trước khi dùng content của một response Messages API?
**Mức độ:** `Junior`

end_turn nghĩa là câu trả lời hoàn chỉnh, max_tokens nghĩa là câu trả lời bị cắt cụt, stop_sequence nghĩa là một trong các marker của bạn đã được kích hoạt, tool_use nghĩa là ứng dụng phải chạy một tool rồi phản hồi, và refusal nghĩa là model đã từ chối. Cùng một mảng content mang ý nghĩa khác nhau trong mỗi trường hợp, nên stop_reason quyết định cách xử lý nó. Các request thất bại không bao giờ đi đến bước này: chúng trả về dưới dạng lỗi HTTP.

### #45. Trong một request Messages API, bạn đặt system prompt dùng để thiết lập vai trò và quy tắc cho assistant ở đâu?
**Mức độ:** `Junior`

Messages API giữ chỉ dẫn của operator trong một trường system riêng, khác với các định dạng chat dùng một system message làm phần tử đầu tiên. Một số model chấp nhận message có role system ở phần sau của hội thoại cho những chỉ dẫn chỉ có hiệu lực từ thời điểm đó trở đi, nhưng nó không thể là phần tử đầu tiên. Các chỉ dẫn áp dụng ngay từ lượt đầu tiên thì đặt ở trường cấp cao nhất.

### #46. Mảng messages của một request Messages API nhiều lượt nên được sắp xếp như thế nào?
**Mức độ:** `Junior`

Các model được huấn luyện trên các lượt user và assistant xen kẽ, và các lượt liên tiếp có cùng role sẽ được gộp thành một. Kết thúc bằng một tin nhắn assistant là prefill, điều mà các model hiện tại từ chối với lỗi 400, nên request phải kết thúc bằng lượt của user. Các lượt assistant trước đó thậm chí có thể do ứng dụng viết ra thay vì do model tạo.

### #47. Phần content của một response Messages API là một mảng. Cách an toàn để lấy text của câu trả lời là gì?
**Mức độ:** `Junior`

Response là một danh sách các block có kiểu vì một lượt có thể kết hợp suy luận, lời gọi tool và văn bản. Khi bật thinking, một block thinking có thể đứng đầu, nên code đọc block đầu tiên sẽ bị lỗi. Cách làm được tài liệu hướng dẫn là tìm block text theo type của nó, rồi kiểm tra xem block đó có tồn tại không, vì một câu trả lời bị cắt cụt có thể không chứa block nào như vậy.

### #48. max_tokens giới hạn điều gì trong một request Messages API, và một câu trả lời bị nó cắt trông như thế nào?
**Mức độ:** `Junior`

max_tokens chỉ giới hạn phần được sinh ra, và model có thể dừng sớm hơn nhiều. Một câu trả lời bị cắt vẫn là response thành công, chỉ là chưa hoàn chỉnh. Vì thinking token được tính vào cùng giới hạn này, một giá trị quá chặt có thể bị dùng hết cho suy luận và không trả về block text nào, đó là lý do tài liệu khuyên tăng max_tokens và thử lại trong trường hợp đó.

### #49. Tại sao một ứng dụng production lại ghi log object usage trả về cùng mỗi response Messages API?
**Mức độ:** `Junior`

usage báo cáo input_tokens và output_tokens cho riêng request đó, nên ứng dụng phải tự cộng dồn chúng theo từng người dùng hoặc tính năng. Ghi log các số liệu này cho thấy chi phí đi về đâu và lưu lượng đang gần giới hạn token đến mức nào. Output có thể lớn hơn so với những gì phần text hiển thị gợi ý, vì thinking token được tính phí như output token.

### #50. Một lần gọi trả về HTTP 200 với stop_reason refusal, một lần khác trả về 529 overloaded_error. Chúng khác nhau thế nào?
**Mức độ:** `Junior`

Stop reason nằm trong body của một response thành công và giải thích vì sao việc sinh dừng lại. Lỗi là một status HTTP 4xx hoặc 5xx với một error object thay vì message. Code cần xử lý cả hai nhánh: một try/catch cho các request thất bại, và một bước kiểm tra stop_reason cho các response thành công nhưng chưa hoàn chỉnh hoặc bị từ chối.

### #51. Cặp status lỗi của Claude API và ý nghĩa nào dưới đây là đúng?
**Mức độ:** `Junior`

Lỗi 529 liên quan đến tải của dịch vụ, không phải request của bạn. Lỗi 401 nghĩa là chính credential bị sai, ví dụ sai định dạng, bị thu hồi hoặc đã hết hạn; thiếu quyền trên một tài nguyên là lỗi 403. Lỗi 400 chỉ ra vấn đề ở định dạng hoặc nội dung request của bạn, 500 là lỗi nội bộ bất ngờ, còn vượt quá số token mỗi phút sẽ trả về 429.

### #52. Một client nhận được HTTP 429 rate_limit_error kèm header retry-after. Điều này báo hiệu gì, và client nên làm gì?
**Mức độ:** `Junior`

Lỗi 429 cho biết bản thân request không có vấn đề, nhưng đến vào lúc tổ chức đã dùng hết hạn mức request hoặc token. Header retry-after cho biết số giây cần chờ. Một lỗi 429 không có header đó có thể nghĩa là đã chạm spend cap hàng tháng, và khi đó retry sẽ tiếp tục thất bại cho đến khi quyền truy cập được khôi phục.

### #53. Một ứng dụng chỉ gửi vài request mỗi phút nhưng vẫn liên tục nhận lỗi 429. Nguyên nhân khả dĩ là gì?
**Mức độ:** `Junior`

Các giới hạn được theo dõi riêng theo số request, input token và output token mỗi phút, và vượt bất kỳ giới hạn nào cũng gây ra lỗi 429. Hạn mức được nạp lại liên tục theo kiểu token bucket thay vì reset mỗi phút. Giới hạn output tính số token thực sự được sinh ra, nên bản thân max_tokens không tốn gì; token đọc từ prompt cache không bị tính vào giới hạn input.

### #54. Khi nào việc bật streaming cho một lần gọi Messages API đáng giá nhất so với phần code xử lý event phải viết thêm?
**Mức độ:** `Junior`

Streaming gửi câu trả lời từng phần dưới dạng server-sent events, điều này hữu ích khi có người đang chờ trên màn hình. Nó không thay đổi giá hay tính hợp lệ của output. Nó cũng bảo vệ các lượt sinh dài: một max_tokens lớn mà không dùng streaming có nguy cơ bị ngắt kết nối khi idle, và SDK có thể tiêu thụ stream mà vẫn trả về một message hoàn chỉnh.

### #55. API key của một ứng dụng gọi Messages API từ front end web hoặc mobile nên được đặt ở đâu?
**Mức độ:** `Junior`

Bất kỳ ai tải một trang web hoặc giải nén một ứng dụng đều có thể đọc được credential đóng gói bên trong, và CORS chỉ giới hạn trình duyệt, không giới hạn kẻ tấn công dùng HTTP client của riêng họ. Cách làm được tài liệu hướng dẫn là một back end giữ key và gọi API. SDK đọc ANTHROPIC_API_KEY từ biến môi trường, giúp key không nằm trong source code.

### #56. SDK chính thức đảm nhận những gì mà một lời gọi HTTP thô tới Messages API để lại cho code của bạn?
**Mức độ:** `Junior`

SDK đặt các header bắt buộc, ánh xạ mỗi status HTTP sang một class exception, retry các lỗi kết nối, response 429 và 5xx với backoff trong khi vẫn tuân theo retry-after, và quản lý timeout. Nó không thay đổi cách hoạt động của API: bạn vẫn phải tự gửi lại lịch sử, và stop reason vẫn đến trong các response thành công mà code của bạn phải kiểm tra.

### #57. Bạn truyền stop_sequences để việc sinh dừng lại tại một chuỗi marker. Response cho biết marker nào đã được kích hoạt như thế nào?
**Mức độ:** `Junior`

Stop sequence là các chuỗi tùy chỉnh giúp kết thúc việc sinh sớm. Khi một chuỗi được sinh ra, response là một kết quả thành công bình thường với stop_reason là stop_sequence, và trường stop_sequence riêng cho bạn biết chuỗi nào trong số các chuỗi của bạn đã khớp. Khi model tự kết thúc, stop_reason là end_turn và trường đó là null.

### #58. Header anthropic-version cố định điều gì trong một request, tách biệt với trường model?
**Mức độ:** `Junior`

Trong một phiên bản API, các tham số input và output hiện có được giữ nguyên, dù các input tùy chọn và giá trị output mới có thể được bổ sung. Một phiên bản mới có thể loại bỏ tham số cho mọi model cùng lúc, như phiên bản hiện tại đã làm với các thiết lập sampling. Trường model chọn model nào trả lời; phiên bản chọn định dạng request được dùng để gửi đi. SDK đặt header này giúp bạn.

### #59. Khi nào content của một message bắt buộc phải là một mảng content block thay vì một chuỗi thường?
**Mức độ:** `Junior`

Một chuỗi là cách viết tắt cho một mảng chứa một block text, áp dụng cho cả tin nhắn user lẫn assistant. Ngay khi một message kết hợp nhiều phần hoặc chứa ảnh hay tài liệu, nó cần mảng tường minh, trong đó mỗi block khai báo type của mình. Response luôn trả về dưới dạng mảng, kể cả khi chỉ chứa một block text duy nhất.

### #60. Tại sao ứng dụng nên nối toàn bộ mảng content của response vào lịch sử, chứ không chỉ phần text đã trích ra?
**Mức độ:** `Junior`

Tài liệu hướng dẫn thêm content của response vào messages làm lượt assistant và giữ nguyên không thay đổi. Trong quá trình tool use, các block thinking phải được gửi lại đúng y như lúc nhận: một block thinking bị chỉnh sửa có thể gặp lỗi 400 invalid_request_error, còn một block bị bỏ đi sẽ làm mất phần suy luận đằng sau lời gọi tool. Giữ nguyên các block gốc cũng bảo toàn các tool_use id mà các kết quả về sau tham chiếu đến.

### #61. Với Responses API của OpenAI, một request có thể trỏ đến một response trước đó qua id của nó. Điều đó thay đổi gì?
**Mức độ:** `Junior`

Việc nối chuỗi bằng previous_response_id, hoặc dùng một object của Conversations API, chuyển lịch sử từ ứng dụng sang kho lưu trữ của nhà cung cấp. Model không thay đổi: các lượt đã lưu được đưa trở lại vào context của nó, và OpenAI tính phí lại toàn bộ input token trước đó của chuỗi. Với Claude Messages API, theo mặc định ứng dụng tự giữ và gửi lại lịch sử.
