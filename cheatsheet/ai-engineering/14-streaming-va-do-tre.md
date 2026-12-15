# 14. Streaming và độ trễ

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 21 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#273** (`Mid-level`) — Một tính năng chat chuyển từ một lời gọi blocking duy nhất sang streaming. Điều gì thay đổi với người dùng, và điều gì giữ nguyên?
- **#274** (`Mid-level`) — Về mặt vật lý, một response được stream từ Messages API đến client bằng cách nào?
- **#275** (`Mid-level`) — Các event của một message Claude được stream đến theo thứ tự nào?
- **#276** (`Mid-level`) — Vì sao các team thường dựng lại message cuối cùng bằng stream helper của SDK thay vì tự viết event parser?
- **#277** (`Mid-level`) — Khi đọc một stream, code của bạn tìm stop_reason và số output token cuối cùng ở đâu?
- **#278** (`Mid-level`) — Một block tool_use được stream đến dưới dạng các event input_json_delta. Khi nào code của bạn có thể parse tool input một cách an toàn?
- **#279** (`Mid-level`) — Một reply được stream chứa một text block, theo sau là một tool_use block. Consumer làm sao biết một delta cập nhật block nào?
- **#280** (`Mid-level`) — Một stream consumer tự viết ném exception với bất kỳ loại event nào nó chưa từng gặp. Vì sao đó là bug?
- **#281** (`Mid-level`) — Backend của bạn kiểm tra rằng request streaming trả về HTTP 200 và coi câu trả lời là thành công. Nó có thể bỏ sót điều gì?
- **#282** (`Mid-level`) — Một job chạy hằng đêm yêu cầu output rất dài và không ai theo dõi kết quả khi nó đến. Vì sao vẫn nên stream?
- **#283** (`Mid-level`) — Sau một bản release, tổng thời gian phản hồi tăng mạnh. Bạn nên kiểm tra gì trước tiên, trước khi nghi ngờ nền tảng bị regression?
- **#284** (`Mid-level`) — Một endpoint phân loại trả về nhãn chỉ một từ, nhưng các lời gọi vẫn chậm vì model suy luận rất lâu trước đó. Thay đổi nào cắt giảm được độ trễ này?
- **#285** (`Mid-level`) — Một assistant dành vài giây gọi tool trước khi viết bất cứ điều gì. Điều gì giúp giao diện vẫn có cảm giác phản hồi nhanh?
- **#286** (`Mid-level`) — Markdown được stream bị nhấp nháy và hiển thị danh sách bị vỡ khi các chunk đến. Cách render nào tránh được điều này?
- **#287** (`Mid-level`) — Người dùng bấm stop giữa chừng một câu trả lời đang được stream. Backend nên làm gì với request upstream tới model?
- **#288** (`Mid-level`) — Streaming chạy tốt ở local nhưng khi deploy sau một gateway thì dữ liệu đến dồn một lần. Nguyên nhân khả dĩ nhất là gì?
- **#289** (`Mid-level`) — Khi thinking được bật, chat không hiển thị gì trong vài giây trước khi câu trả lời bắt đầu. Điều gì giải thích hiện tượng này, và UI có thể hiển thị gì?
- **#290** (`Mid-level`) — Với một báo cáo dài mà người dùng chỉ đọc khi đã hoàn tất, chỉ số độ trễ nào quan trọng nhất?
- **#291** (`Mid-level`) — Một tính năng chạy ba lời gọi model nối tiếp nhau: phân loại, truy xuất dữ kiện, rồi trả lời. Vì sao nó chậm, và điều gì giúp ích?
- **#292** (`Mid-level`) — Chính sách yêu cầu kiểm tra output của model trước khi người dùng nhìn thấy. Điều này mâu thuẫn thế nào với việc stream từng token ngay khi nó đến?
- **#293** (`Mid-level`) — Vì sao một cache hit trên phần prefix dài và ổn định của prompt lại rút ngắn thời gian đến token đầu tiên?

---

## Câu hỏi & Câu trả lời nhanh

### #273. Một tính năng chat chuyển từ một lời gọi blocking duy nhất sang streaming. Điều gì thay đổi với người dùng, và điều gì giữ nguyên?
**Mức độ:** `Mid-level`

Streaming trả về từng token ngay khi nó được tạo ra, nên những chữ đầu tiên xuất hiện sớm, nhưng model vẫn sinh đúng những token đó lần lượt từng cái một. Tổng thời gian bằng thời gian đến token đầu tiên cộng với thời gian giữa các token nhân với số token được sinh ra, và streaming không làm thay đổi tổng đó.

### #274. Về mặt vật lý, một response được stream từ Messages API đến client bằng cách nào?
**Mức độ:** `Mid-level`

Khi đặt stream là true, API trả lời bằng server-sent events: một HTTP response tồn tại lâu, trong đó server đẩy các event sau khi kết nối đã được thiết lập. Mỗi event có một tên event SSE và type tương ứng bên trong phần data JSON của nó. Không hề có polling, cũng không có việc nâng cấp lên socket.

### #275. Các event của một message Claude được stream đến theo thứ tự nào?
**Mức độ:** `Mid-level`

Một stream mở đầu bằng message_start, trong đó message có content rỗng. Sau đó mỗi content block nhận content_block_start, một số lượng bất kỳ event content_block_delta và content_block_stop. Một hoặc nhiều event message_delta mang các thay đổi ở cấp cao nhất, và message_stop đóng stream lại. Một số block, như kết quả của server tool, đến nguyên vẹn mà không có delta nào.

### #276. Vì sao các team thường dựng lại message cuối cùng bằng stream helper của SDK thay vì tự viết event parser?
**Mức độ:** `Mid-level`

Các helper của SDK như get_final_message trong Python hay finalMessage trong TypeScript tích lũy các delta text, JSON input của tool và thinking vào cùng một object Message mà lời gọi không streaming trả về. Một parser tự viết phải tự xử lý mọi loại delta, chỉ số block và các loại event trong tương lai, và lỗi của nó thường xảy ra âm thầm.

### #277. Khi đọc một stream, code của bạn tìm stop_reason và số output token cuối cùng ở đâu?
**Mức độ:** `Mid-level`

message_start đến trước khi bắt đầu sinh, nên stop_reason của nó là null và số output token chỉ là tạm thời. Event message_delta gần cuối mang stop_reason và usage, và các số liệu đó là cộng dồn, không phải phần tăng thêm để cộng lại. Bản thân message_stop không mang gì ngoài type của nó.

### #278. Một block tool_use được stream đến dưới dạng các event input_json_delta. Khi nào code của bạn có thể parse tool input một cách an toàn?
**Mức độ:** `Mid-level`

Các delta của tool input là chuỗi JSON chưa hoàn chỉnh, chẳng hạn một key chưa có value, trong khi input cuối cùng của tool_use là một object. Hãy nối các mảnh của block đó lại và parse khi content_block_stop đến, hoặc dùng một partial JSON parser hay các helper của SDK để hiển thị tham số trong lúc chúng đang được stream.

### #279. Một reply được stream chứa một text block, theo sau là một tool_use block. Consumer làm sao biết một delta cập nhật block nào?
**Mức độ:** `Mid-level`

content_block_start, content_block_delta và content_block_stop đều mang một index bằng vị trí của block trong mảng content cuối cùng. Một message có thể chứa nhiều text block, ví dụ xen quanh kết quả của server tool, nên nếu chỉ dựa vào loại delta thì text của chúng sẽ bị trộn lẫn vào nhau.

### #280. Một stream consumer tự viết ném exception với bất kỳ loại event nào nó chưa từng gặp. Vì sao đó là bug?
**Mức độ:** `Mid-level`

Tài liệu nói rằng một stream có thể chứa số lượng bất kỳ event ping, và theo chính sách versioning của API, các loại event mới có thể được thêm vào. Consumer nên bỏ qua những gì nó không nhận ra và tiếp tục đọc; dừng hẳn bằng lỗi sẽ biến một bổ sung vô hại phía server thành một sự cố ngừng dịch vụ.

### #281. Backend của bạn kiểm tra rằng request streaming trả về HTTP 200 và coi câu trả lời là thành công. Nó có thể bỏ sót điều gì?
**Mức độ:** `Mid-level`

Khi stream đã bắt đầu thì status đã là 200, nên API báo lỗi bằng một event error; một overloaded_error ở đó sẽ là 529 trong một lời gọi không streaming. SDK không retry lỗi này, và exception mang status 200 của stream hoặc không có status nào, nên code phải rẽ nhánh theo error.type.

### #282. Một job chạy hằng đêm yêu cầu output rất dài và không ai theo dõi kết quả khi nó đến. Vì sao vẫn nên stream?
**Mức độ:** `Mid-level`

Một lời gọi blocking không gửi gì cho đến khi sinh xong, và một số mạng ngắt các kết nối nhàn rỗi, nên request có thể thất bại mà không nhận được response nào. SDKs từ chối những lời gọi không streaming được dự kiến vượt quá timeout của chúng. Hãy stream và thu kết quả bằng helper lấy message cuối cùng, hoặc dùng Batches API cho những việc có thể chờ.

### #283. Sau một bản release, tổng thời gian phản hồi tăng mạnh. Bạn nên kiểm tra gì trước tiên, trước khi nghi ngờ nền tảng bị regression?
**Mức độ:** `Mid-level`

Token được sinh lần lượt từng cái một, nên tổng thời gian tăng gần như tỷ lệ với độ dài output, trong khi mỗi token prompt thêm vào chỉ tốn tương đối ít. Hãy đi kèm mọi chỉ số độ trễ với số token được sinh ra: một response chậm hơn nhưng cũng dài gấp đôi là hành vi bình thường, không phải regression.

### #284. Một endpoint phân loại trả về nhãn chỉ một từ, nhưng các lời gọi vẫn chậm vì model suy luận rất lâu trước đó. Thay đổi nào cắt giảm được độ trễ này?
**Mức độ:** `Mid-level`

Thinking token đến trước câu trả lời và được tính là output, nên mỗi token thêm một bước tuần tự. Effort thấp hơn nghĩa là thinking ít hơn, và hướng dẫn về độ trễ của Anthropic bắt đầu từ việc chọn model và coi effort là nút điều chỉnh chính cho tốc độ và chi phí. max_tokens quá nhỏ sẽ cắt reply trước khi có nhãn, streaming không rút ngắn quá trình sinh, còn batch đánh đổi độ trễ lấy giá rẻ hơn.

### #285. Một assistant dành vài giây gọi tool trước khi viết bất cứ điều gì. Điều gì giúp giao diện vẫn có cảm giác phản hồi nhanh?
**Mức độ:** `Mid-level`

Độ trễ cảm nhận phụ thuộc vào việc xác nhận đã nhận request và cho thấy hệ thống vẫn đang hoạt động. Ví dụ, agent trên Teams hiển thị các cập nhật mang tính thông tin như đang tìm kiếm tài liệu bên dưới tin nhắn của người dùng, mỗi cập nhật thay thế cái trước, và bỏ chúng đi ngay khi chunk nội dung đầu tiên bắt đầu được stream vào bong bóng reply.

### #286. Markdown được stream bị nhấp nháy và hiển thị danh sách bị vỡ khi các chunk đến. Cách render nào tránh được điều này?
**Mức độ:** `Mid-level`

Một mảnh có thể kết thúc giữa một ký hiệu danh sách hoặc một code fence, nên render từng mảnh một sẽ làm vỡ bố cục. Hãy dựng lại view từ text đã tích lũy và giới hạn tần suất cập nhật; ví dụ, Teams yêu cầu mỗi bản cập nhật streaming mang toàn bộ text tính đến lúc đó và render markdown của nó dần dần.

### #287. Người dùng bấm stop giữa chừng một câu trả lời đang được stream. Backend nên làm gì với request upstream tới model?
**Mức độ:** `Mid-level`

SDKs hủy stream khi bạn thoát khỏi vòng lặp hoặc gọi abort, việc này cũng hủy luôn network request đang chạy. Nếu chỉ ẩn text trong khi backend vẫn tiếp tục đọc, quá trình sinh sẽ chạy đến hết một cách vô ích, và việc trình duyệt đóng kết nối của chính nó không bao giờ tác động đến lời gọi upstream của backend.

### #288. Streaming chạy tốt ở local nhưng khi deploy sau một gateway thì dữ liệu đến dồn một lần. Nguyên nhân khả dĩ nhất là gì?
**Mức độ:** `Mid-level`

Hướng dẫn của Azure API Management cho server-sent events là tắt response buffering khi chuyển tiếp, tránh các policy buffer nội dung, tắt ghi log body và response caching, và giữ cho các kết nối nhàn rỗi vẫn sống. Bất kỳ lớp nào gom body lại trước khi gửi đi đều biến một stream thành một response duy nhất đến muộn.

### #289. Khi thinking được bật, chat không hiển thị gì trong vài giây trước khi câu trả lời bắt đầu. Điều gì giải thích hiện tượng này, và UI có thể hiển thị gì?
**Mức độ:** `Mid-level`

Khi model suy nghĩ, thinking block đến trước text block trong stream, và việc sinh nó làm tăng thời gian xử lý. Với chế độ hiển thị summarized, các event thinking_delta có thể cấp dữ liệu cho một panel hiển thị suy luận; khi display là omitted thì không có text thinking nào được gửi đến, nên giao diện cần chỉ báo riêng của mình.

### #290. Với một báo cáo dài mà người dùng chỉ đọc khi đã hoàn tất, chỉ số độ trễ nào quan trọng nhất?
**Mức độ:** `Mid-level`

Tổng thời gian bằng thời gian đến token đầu tiên cộng với thời gian giữa các token nhân với số token được sinh ra. Với một output dài chỉ được đọc ở cuối, số hạng thứ hai chiếm phần lớn. Thời gian đến token đầu tiên quan trọng nhất khi có người theo dõi text xuất hiện, chẳng hạn trong một giao diện hội thoại.

### #291. Một tính năng chạy ba lời gọi model nối tiếp nhau: phân loại, truy xuất dữ kiện, rồi trả lời. Vì sao nó chậm, và điều gì giúp ích?
**Mức độ:** `Mid-level`

Prompt chaining đánh đổi độ trễ lấy độ chính xác bằng cách giao cho mỗi lời gọi một nhiệm vụ dễ hơn, nên mỗi lời gọi tuần tự thêm trọn một round trip. Nếu một lời gọi duy nhất với prompt rõ ràng vẫn giữ được chất lượng, hãy gộp các bước; nếu các tác vụ con độc lập với nhau, hãy chạy chúng song song. Hãy đo chất lượng trước và sau khi thay đổi.

### #292. Chính sách yêu cầu kiểm tra output của model trước khi người dùng nhìn thấy. Điều này mâu thuẫn thế nào với việc stream từng token ngay khi nó đến?
**Mức độ:** `Mid-level`

Azure OpenAI cho thấy cả hai mặt: mặc định nó buffer nội dung completion và kiểm tra trước khi trả về các chunk, điều này làm tăng độ trễ; chế độ bất đồng bộ của nó stream ngay lập tức nhưng gửi tín hiệu vi phạm sau, nên ứng dụng phải dừng lại và gỡ bỏ text đã hiển thị. Hãy chọn dựa trên cái giá phải trả nếu một output xấu bị nhìn thấy.

### #293. Vì sao một cache hit trên phần prefix dài và ổn định của prompt lại rút ngắn thời gian đến token đầu tiên?
**Mức độ:** `Mid-level`

Khi cache hit, API tái sử dụng prefix đã được xử lý thay vì xử lý lại nó, điều mà Anthropic ghi nhận là giúp cải thiện thời gian đến token đầu tiên với các tài liệu dài. Nó không tăng tốc bản thân quá trình sinh, nên một câu trả lời dài vẫn mất nhiều thời gian để hoàn tất sau khi đã bắt đầu.
