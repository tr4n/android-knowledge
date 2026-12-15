# 04. Quản lý context window

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#62** (`Junior`) — Ngoài các message của hội thoại, còn gì khác chiếm chỗ trong context window của một request Claude API?
- **#63** (`Junior`) — Chi phí mỗi lượt của một chatbot cứ tăng dần dù người dùng chỉ gửi các message ngắn. Lý do khả dĩ nhất là gì?
- **#64** (`Junior`) — Điều gì xảy ra nếu input của một request Claude API đã lớn hơn context window của model?
- **#65** (`Junior`) — Vì sao bạn nên coi con số mà endpoint đếm token trả về là ước lượng thay vì số đếm chính xác?
- **#66** (`Junior`) — App của bạn ước lượng kích thước request bằng cách chia số ký tự cho một hằng số hoặc dùng tokenizer của nhà cung cấp khác. Vì sao cách đó rủi ro?
- **#67** (`Junior`) — Làm cách nào để ước lượng tốt nhất một cuộc chat còn chạy được bao nhiêu lượt nữa trước khi chạm tới context window?
- **#68** (`Junior`) — Một response trả về với stop_reason model_context_window_exceeded. Ứng dụng của bạn nên xử lý nó thế nào?
- **#69** (`Junior`) — Bạn giữ một cuộc chat trong ngân sách bằng cách bỏ các lượt cũ nhất trước. Nhược điểm chính của sliding window này là gì?
- **#70** (`Junior`) — So với việc chỉ bỏ các lượt cũ, đánh đổi của việc thay chúng bằng một bản tóm tắt là gì?
- **#71** (`Junior`) — Trong một agent loop dài, điều gì phân biệt context editing với compaction như hai cách giải phóng context window?
- **#72** (`Junior`) — Khi dựng từng request trong một ngân sách token, vì sao bạn dành chỗ cho câu trả lời trước khi thêm lịch sử?
- **#73** (`Junior`) — Một người dùng hỏi nhiều câu về một hợp đồng dài. Vì sao dán toàn bộ hợp đồng vào mỗi lượt là lãng phí?
- **#74** (`Junior`) — Một người dùng dán một file log khổng lồ vào app chat của bạn. App nên làm gì trước khi thêm nó vào lịch sử hội thoại?
- **#75** (`Junior`) — Khi bật thinking, một câu trả lời dừng với max_tokens dù phần text hiển thị lại ngắn. Vì sao?
- **#76** (`Junior`) — Khi cắt bớt lịch sử trong một cuộc chat có dùng tool, vì sao một block tool_use và tool_result của nó phải được bỏ hoặc giữ cùng nhau?
- **#77** (`Junior`) — App của bạn âm thầm bỏ các lượt cũ, và một người dùng phàn nàn rằng assistant đã 'quên' một yêu cầu ban đầu. Thiết kế tốt hơn là gì?
- **#78** (`Junior`) — Khi nào bắt đầu một hội thoại mới với một bản tóm tắt ngắn thì tốt hơn tiếp tục một hội thoại rất dài?
- **#79** (`Junior`) — Làm sao app của bạn nhận biết một hội thoại sắp chạm giới hạn context trước khi request thất bại?
- **#80** (`Junior`) — Vì sao nên giữ các dữ kiện và sở thích chính của người dùng trong một block ngắn được đưa vào mọi request, thay vì trong các lượt cũ?
- **#81** (`Junior`) — Một sản phẩm chat dường như xử lý được những cuộc hội thoại dài vô tận. Vì sao một tích hợp API thuần lại không hoạt động như vậy?

---

## Câu hỏi & Câu trả lời nhanh

### #62. Ngoài các message của hội thoại, còn gì khác chiếm chỗ trong context window của một request Claude API?
**Mức độ:** `Junior`

Tài liệu liệt kê mọi thứ trong request: system prompt, mọi message kể cả tool result, hình ảnh và tài liệu, cùng các định nghĩa tool. Output được sinh ra cho lượt đó, kể cả thinking, cũng được tính. Một sai lầm thường gặp là coi system prompt hay schema của tool là miễn phí, trong khi chúng được gửi đi và được tính ở mỗi request.

### #63. Chi phí mỗi lượt của một chatbot cứ tăng dần dù người dùng chỉ gửi các message ngắn. Lý do khả dĩ nhất là gì?
**Mức độ:** `Junior`

Messages API là stateless: mỗi lượt mang theo tất cả message trước đó của user và assistant cùng message mới, và mỗi câu trả lời trở thành input cho lượt tiếp theo. Vì vậy số input token của mỗi request tăng theo hội thoại, kể cả khi mỗi message mới đều ngắn. Prompt caching giảm giá của một prefix lặp lại, nhưng các token đó vẫn chiếm chỗ trong context window.

### #64. Điều gì xảy ra nếu input của một request Claude API đã lớn hơn context window của model?
**Mức độ:** `Junior`

Khi riêng input đã vượt quá context window, API trả về lỗi 400 invalid_request_error báo prompt quá dài, trên mọi model. API không tự cắt bớt lịch sử của bạn: trừ khi bạn chủ động bật một tính năng như server-side compaction, việc quyết định bỏ gì hay tóm tắt gì là việc của code bạn. Một lần sinh output bị hết chỗ thì được báo qua stop reason.

### #65. Vì sao bạn nên coi con số mà endpoint đếm token trả về là ước lượng thay vì số đếm chính xác?
**Mức độ:** `Junior`

Endpoint này nhận cùng các input như một request message, gồm cả system prompt, tool, hình ảnh và PDFs, và trả về input_tokens. Tài liệu nói số thực tế có thể chênh lệch một chút và có thể bao gồm các token mà Anthropic thêm vào để tối ưu hệ thống, những token này không bị tính phí. Gọi endpoint này miễn phí và có rate limit riêng, tách biệt với việc tạo message.

### #66. App của bạn ước lượng kích thước request bằng cách chia số ký tự cho một hằng số hoặc dùng tokenizer của nhà cung cấp khác. Vì sao cách đó rủi ro?
**Mức độ:** `Junior`

Số token phụ thuộc vào tokenizer của đúng model bạn gọi. Tài liệu của Anthropic lưu ý rằng các model mới hơn dùng tokenizer mới hơn, sinh ra nhiều token hơn đáng kể cho cùng một text, và khuyên nên đếm lại theo model đích. Endpoint đếm token dùng tokenizer của model bạn truyền vào, nên con số của nó là ước lượng sát với số bạn sẽ bị tính phí.

### #67. Làm cách nào để ước lượng tốt nhất một cuộc chat còn chạy được bao nhiêu lượt nữa trước khi chạm tới context window?
**Mức độ:** `Junior`

Mỗi request mang một phần cố định, gồm system prompt và các định nghĩa tool, cộng với một lịch sử trong đó mọi câu hỏi và câu trả lời tích lũy dần, và câu trả lời mới cũng phải vừa chỗ. Ước lượng chỉ dựa trên message của user sẽ bỏ sót các câu trả lời, thường là phần lớn hơn. Caching thay đổi giá của một prefix, không thay đổi chỗ mà nó chiếm trong context window.

### #68. Một response trả về với stop_reason model_context_window_exceeded. Ứng dụng của bạn nên xử lý nó thế nào?
**Mức độ:** `Junior`

Stop reason này có nghĩa là chính quá trình sinh output đã lấp đầy context window, nên response bị cắt cụt. Tài liệu khuyên nên coi nó là output bị cắt cụt, chẳng hạn thêm một thông báo để người đọc biết output chưa đầy đủ. Nó khác với max_tokens, khi giới hạn output do chính bạn đặt bị chạm tới, và khác với input quá lớn, vốn thất bại trước khi có bất kỳ output nào được sinh ra.

### #69. Bạn giữ một cuộc chat trong ngân sách bằng cách bỏ các lượt cũ nhất trước. Nhược điểm chính của sliding window này là gì?
**Mức độ:** `Junior`

Truncation xóa các message cũ nhất và bỏ đi luôn. Vì API là stateless, model chỉ biết những gì có trong request hiện tại, nên một ràng buộc hay dữ kiện được nêu từ đầu sẽ đơn giản là biến mất. Cách này rẻ và dễ đoán nên rất phổ biến, nhưng nó hợp với những cuộc chat mà các lượt đầu ít quan trọng.

### #70. So với việc chỉ bỏ các lượt cũ, đánh đổi của việc thay chúng bằng một bản tóm tắt là gì?
**Mức độ:** `Junior`

Một bản tóm tắt giữ lại các quyết định và dữ kiện quan trọng với ít token hơn nhiều, tốt hơn hẳn việc mất chúng hoàn toàn. Nhưng nó có mất mát: cách diễn đạt, sắc thái và bất cứ gì mà bên tóm tắt cho là phụ đều biến mất. Bản thân việc tạo tóm tắt cũng là một request tính phí đọc toàn bộ lịch sử, và tài liệu lưu ý rằng hình ảnh và tài liệu trong các lượt đã tóm tắt sẽ mất đi trừ khi được nêu lại.

### #71. Trong một agent loop dài, điều gì phân biệt context editing với compaction như hai cách giải phóng context window?
**Mức độ:** `Junior`

Cả hai đều là cách được ghi trong tài liệu để giữ một hội thoại dài nằm trong context window, nhưng chúng hoạt động khác nhau. Context editing xóa nội dung theo quy tắc, chẳng hạn các tool result cũ hoặc các thinking block trước đó, và giữ nguyên từng chữ phần còn lại của lịch sử. Compaction thay các lượt cũ hơn bằng một bản tóm tắt do model viết.

### #72. Khi dựng từng request trong một ngân sách token, vì sao bạn dành chỗ cho câu trả lời trước khi thêm lịch sử?
**Mức độ:** `Junior`

Context window chứa input cộng với output được sinh ra cho lượt đó, kể cả thinking. Nếu lịch sử chiếm gần hết, câu trả lời sẽ không còn chỗ và bị cắt cụt. Một cách làm hợp lý là đặt một giới hạn thấp hơn context window, trừ đi system prompt, các tool và kích thước output dự kiến, rồi đưa vào nhiều lịch sử gần đây nhất mà phần còn lại cho phép.

### #73. Một người dùng hỏi nhiều câu về một hợp đồng dài. Vì sao dán toàn bộ hợp đồng vào mỗi lượt là lãng phí?
**Mức độ:** `Junior`

Vì toàn bộ lịch sử được gửi lại mỗi lượt, một tài liệu dán một lần đã có sẵn trong các request sau. Dán lại lần nữa sẽ nhân số token của nó trong mọi request tiếp theo và làm đầy context window nhanh hơn. Các lựa chọn tốt hơn: gửi một lần rồi tham chiếu lại, hoặc chỉ gửi phần liên quan đến câu hỏi hiện tại.

### #74. Một người dùng dán một file log khổng lồ vào app chat của bạn. App nên làm gì trước khi thêm nó vào lịch sử hội thoại?
**Mức độ:** `Junior`

Một khi text đã vào lịch sử, nó sẽ được gửi lại ở mọi lượt sau, và một input lớn hơn context window khiến request thất bại với lỗi 400. Đếm trước giúp app từ chối một cách lịch sự, giữ lại các dòng liên quan, hoặc tóm tắt. Chia log ra nhiều lượt không giúp được gì: mỗi phần vẫn nằm lại trong lịch sử, nên tổng số vẫn tích lũy.

### #75. Khi bật thinking, một câu trả lời dừng với max_tokens dù phần text hiển thị lại ngắn. Vì sao?
**Mức độ:** `Junior`

Thinking token là một phần của max_tokens và được tính phí như output token. Model có thể dùng phần lớn ngân sách đó để suy luận trước khi viết câu trả lời hiển thị, nên một giới hạn chỉ tính cho câu trả lời có thể làm câu trả lời bị cắt ngắn. Hãy đặt max_tokens đủ cho cả thinking lẫn câu trả lời, và đọc stop_reason trước khi dùng text.

### #76. Khi cắt bớt lịch sử trong một cuộc chat có dùng tool, vì sao một block tool_use và tool_result của nó phải được bỏ hoặc giữ cùng nhau?
**Mức độ:** `Junior`

Mỗi tool_use trong một message của assistant phải được trả lời bằng một tool_result có tool_use_id tương ứng trong message tiếp theo của user, không có gì xen giữa. Cắt giữa chúng sẽ gây ra các lỗi kiểu tool_use ids found without tool_result blocks. Model không bao giờ tự chạy tool, nên một kết quả bị thiếu sẽ không được chạy lại: request chỉ đơn giản là thất bại.

### #77. App của bạn âm thầm bỏ các lượt cũ, và một người dùng phàn nàn rằng assistant đã 'quên' một yêu cầu ban đầu. Thiết kế tốt hơn là gì?
**Mức độ:** `Junior`

Một khi một lượt đã bị xóa, model không thể thấy nó: không chỉ dẫn nào, không giới hạn output lớn hơn hay cache nào mang lại được text không có trong request. Che giấu giới hạn đó khiến assistant trông thiếu tin cậy. Một thông báo hiển thị rằng các message cũ đã bị xóa hoặc tóm tắt giúp người dùng nêu lại các yêu cầu quan trọng, giống như tài liệu khuyên nên đánh dấu output bị cắt cụt.

### #78. Khi nào bắt đầu một hội thoại mới với một bản tóm tắt ngắn thì tốt hơn tiếp tục một hội thoại rất dài?
**Mức độ:** `Junior`

Context cũ bị gửi lại và tính phí ở mọi message sau đó, và khả năng truy xuất thông tin giảm dần khi context window đầy lên (context rot). Tài liệu của Claude Code khuyên nên xóa context giữa các tác vụ không liên quan, lưu ý rằng bắt đầu lại từ đầu không tốn gì, trong khi việc compaction một context lớn bản thân nó đã là một request lớn. Một bản tóm tắt ngắn chỉ mang theo những gì tác vụ mới cần.

### #79. Làm sao app của bạn nhận biết một hội thoại sắp chạm giới hạn context trước khi request thất bại?
**Mức độ:** `Junior`

Mỗi response đều báo trong usage lượng mà request đã dùng: input_tokens, output_tokens và, khi có caching, các token cache read và cache creation, tất cả đều được tính vào context window. Cộng chúng lại cho ra kích thước của request tiếp theo, rồi bạn so với một ngưỡng thấp hơn context window. Lỗi 429 là lỗi rate limit, không liên quan đến kích thước context.

### #80. Vì sao nên giữ các dữ kiện và sở thích chính của người dùng trong một block ngắn được đưa vào mọi request, thay vì trong các lượt cũ?
**Mức độ:** `Junior`

Bất kỳ chính sách cắt bớt hay tóm tắt nào cũng có thể làm mất hoặc làm mờ một dữ kiện được nêu từ nhiều lượt trước. Một block nhỏ mà code của bạn luôn chèn vào, như tên người dùng, các ràng buộc hay sở thích, nằm trong tầm kiểm soát của bạn và tồn tại qua mọi lần rút gọn. Nó vẫn tốn token ở mỗi request nên hãy giữ nó ngắn; đây cũng là ý tưởng của việc lưu ghi chú bên ngoài context window.

### #81. Một sản phẩm chat dường như xử lý được những cuộc hội thoại dài vô tận. Vì sao một tích hợp API thuần lại không hoạt động như vậy?
**Mức độ:** `Junior`

Tài liệu của Anthropic lưu ý rằng các giao diện chat như claude.ai có thể quản lý context window theo kiểu cuốn chiếu, vào trước ra trước (first in, first out). Mặc định, API giữ nguyên từng chữ mọi lượt bạn gửi, và từ chối input không còn vừa nữa. Cắt bớt hay tóm tắt là chính sách do ứng dụng của bạn chọn, trong code của chính nó hoặc bằng cách chủ động bật server-side compaction.
