# 06. Lựa chọn model và chi phí

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#103** (`Junior`) — Vì sao chọn LLM cho một tính năng thường là chuyện đánh đổi, chứ không đơn giản là chọn model tốt nhất hiện có?
- **#104** (`Junior`) — Các LLM APIs được host như Claude API thường tính phí một request như thế nào?
- **#105** (`Junior`) — Token đầu ra có giá cao gấp vài lần token đầu vào. Điều đó có ý nghĩa gì với một tính năng trả về câu trả lời dài dòng?
- **#106** (`Junior`) — Trong cùng một họ model, cách chia việc giữa các tier nào khớp với hướng dẫn của chính nhà cung cấp?
- **#107** (`Junior`) — Một team bắt đầu một tính năng mới, khối lượng lớn và nhạy cảm về chi phí. Cách tiếp cận ưu tiên hiệu quả (efficiency-first) khi chọn model khuyến nghị gì?
- **#108** (`Junior`) — Để ước tính chi phí mỗi ngày của một tính năng LLM mới, phép tính nào cho ra đúng bậc độ lớn?
- **#109** (`Junior`) — Hai model ứng viên trông khá ngang nhau. Vì sao lựa chọn nên dựa trên test case của chính bạn thay vì điểm benchmark công khai?
- **#110** (`Junior`) — Tác vụ nào rủi ro nhất khi giao cho tier nhỏ nhất của một họ model mà không test trước?
- **#111** (`Junior`) — Vì sao tier nhỏ nhất của một họ model thường là lựa chọn mặc định cho live chat hoặc các tính năng real-time khác?
- **#112** (`Junior`) — Trong một cascade, model nhỏ trả lời trước và model lớn hơn chỉ được gọi khi cần. Điều gì khiến thiết kế này thực sự tiết kiệm tiền?
- **#113** (`Junior`) — Một tính năng chạy trên model mạnh và tốn quá nhiều chi phí. Điều gì thường đáng thử trước khi chuyển sang model nhỏ hơn?
- **#114** (`Junior`) — Một model rẻ hơn chỉ tốn một phần nhỏ chi phí mỗi token nhưng thất bại một trong ba tác vụ và phải thử lại. Bạn nên so sánh nó với một model đắt hơn như thế nào?
- **#115** (`Junior`) — Vì sao code production tham chiếu đến một model ID được pin cố định thay vì một alias tự chuyển sang mỗi phiên bản mới?
- **#116** (`Junior`) — Model mà ứng dụng của bạn pin đã bị đánh dấu deprecated kèm ngày ngừng hoạt động. Team nên làm gì?
- **#117** (`Junior`) — Bạn chuyển sang một model mới hơn trong cùng họ và giữ nguyên prompt. Vì sao phải chạy lại bộ eval trước khi ship?
- **#118** (`Junior`) — Một tính năng gửi một system prompt dài, cố định kèm theo mỗi câu hỏi ngắn của người dùng. System prompt đó được tính phí thế nào?
- **#119** (`Junior`) — Một tính năng phải đọc các biểu mẫu scan và hợp đồng rất dài. Làm sao xác nhận một model ứng viên đáp ứng được?
- **#120** (`Junior`) — Câu trả lời của một bot hỗ trợ khá dài và đầu ra là khoản lớn nhất trên hóa đơn. Thay đổi nào cắt giảm nó an toàn nhất?
- **#121** (`Junior`) — Cùng một model được cung cấp trên API của nhà cung cấp và trên nền tảng của một cloud provider. Bạn nên kiểm tra gì trước khi chọn?
- **#122** (`Junior`) — Một bảng giá công bố liệt kê, theo mỗi triệu token, các dòng riêng cho đầu vào cơ bản, đầu vào đã cache và đầu ra. Bạn tính chi phí một request thế nào?

---

## Câu hỏi & Câu trả lời nhanh

### #103. Vì sao chọn LLM cho một tính năng thường là chuyện đánh đổi, chứ không đơn giản là chọn model tốt nhất hiện có?
**Mức độ:** `Junior`

Hướng dẫn của các nhà cung cấp đặt việc lựa chọn trên ba yếu tố: năng lực, tốc độ và chi phí. Trong cùng một họ, tier nhỏ nhất có độ trễ thấp nhất và giá thấp nhất, còn tier mạnh nhất thì chậm hơn và đắt hơn tính theo mỗi token. Model phù hợp là model rẻ nhất, nhanh nhất mà vẫn đạt ngưỡng chất lượng của tác vụ, chứ không phải model mạnh nhất trên giấy tờ.

### #104. Các LLM APIs được host như Claude API thường tính phí một request như thế nào?
**Mức độ:** `Junior`

Bảng giá được tính trên mỗi triệu token, với cột riêng cho đầu vào và đầu ra, và định nghĩa tool cũng được tính là token đầu vào. Token không phải là từ: cùng một đoạn văn bản có thể ra số token khác nhau tùy tokenizer của model, ngôn ngữ và loại nội dung, nên phải đo số token riêng cho từng model.

### #105. Token đầu ra có giá cao gấp vài lần token đầu vào. Điều đó có ý nghĩa gì với một tính năng trả về câu trả lời dài dòng?
**Mức độ:** `Junior`

Trên các bảng giá công bố, đơn giá đầu ra cao gấp vài lần đơn giá đầu vào ở mọi model. Vì vậy một request có prompt lớn và câu trả lời dài vừa phải vẫn có thể tốn cho câu trả lời nhiều hơn cho prompt. Câu trả lời dài cũng mất nhiều thời gian sinh hơn, nên sự dài dòng tốn cả tiền lẫn thời gian phản hồi.

### #106. Trong cùng một họ model, cách chia việc giữa các tier nào khớp với hướng dẫn của chính nhà cung cấp?
**Mức độ:** `Junior`

Lời khuyên về chi phí của Anthropic là dùng tier nhỏ cho tác vụ đơn giản, tier cân bằng cho phần lớn workload production và tier mạnh nhất cho những bài suy luận phức tạp nhất. Tier nhỏ được mô tả cho công việc khối lượng lớn, nhạy với độ trễ; các tier cao cho công việc agentic chạy dài và suy luận đòi hỏi cao. Kết hợp nhiều tier trong cùng một sản phẩm là chuyện bình thường.

### #107. Một team bắt đầu một tính năng mới, khối lượng lớn và nhạy cảm về chi phí. Cách tiếp cận ưu tiên hiệu quả (efficiency-first) khi chọn model khuyến nghị gì?
**Mức độ:** `Junior`

Bắt đầu nhỏ giúp lặp nhanh, rẻ và thường đã đủ cho các tác vụ đơn giản, khối lượng lớn. Cách ngược lại, ưu tiên năng lực (capability-first), bắt đầu với model mạnh nhất cho công việc phức tạp rồi tối ưu sau bằng cách hạ effort hoặc hạ tier. Cả hai đều dựa vào eval để quyết định khi nào thay đổi, chứ không dựa vào lịch cố định hay vào phản hồi lẻ tẻ của người dùng.

### #108. Để ước tính chi phí mỗi ngày của một tính năng LLM mới, phép tính nào cho ra đúng bậc độ lớn?
**Mức độ:** `Junior`

Mỗi lần gọi tính phí token đầu vào và token đầu ra theo các đơn giá riêng. Một thao tác của người dùng thường kích hoạt nhiều lần gọi, ví dụ một lần gọi routing rồi đến một câu trả lời, hoặc một vòng lặp tool gửi lại lịch sử ngày càng dài ở mỗi lượt. Quên số lần gọi mỗi thao tác là lý do phổ biến khiến ước tính thấp hơn nhiều so với hóa đơn thực tế.

### #109. Hai model ứng viên trông khá ngang nhau. Vì sao lựa chọn nên dựa trên test case của chính bạn thay vì điểm benchmark công khai?
**Mức độ:** `Junior`

Hướng dẫn của nhà cung cấp coi bộ eval riêng cho tác vụ là bước quan trọng nhất: test với prompt và dữ liệu thật, phản ánh đúng phân phối đầu vào thực tế, và đưa vào các edge case như đầu vào mơ hồ hoặc quá dài. So sánh độ chính xác, chất lượng và cách xử lý edge case, rồi cân nhắc chúng với chi phí. Ngay cả số liệu của nhà cung cấp cũng chỉ mang tính định hướng.

### #110. Tác vụ nào rủi ro nhất khi giao cho tier nhỏ nhất của một họ model mà không test trước?
**Mức độ:** `Junior`

Các nhà cung cấp định vị tier nhỏ nhất cho công việc khối lượng lớn, nhạy với độ trễ như phân loại, trích xuất và routing, nơi đầu ra ngắn và dễ kiểm tra. Công việc agentic dài hơi và suy luận phức tạp là nơi khoảng cách năng lực lộ ra và lỗi chồng chất, nên đó là những tác vụ cần test kỹ nhất trước khi chốt một model nhỏ.

### #111. Vì sao tier nhỏ nhất của một họ model thường là lựa chọn mặc định cho live chat hoặc các tính năng real-time khác?
**Mức độ:** `Junior`

Độ trễ phụ thuộc vào kích thước model cũng như độ dài prompt và đầu ra, và các nhà cung cấp xếp tier nhỏ nhất của họ là nhanh nhất. Khi người dùng đang chờ, time to first token và tổng thời gian phản hồi quan trọng không kém chất lượng, nên tier nhỏ hơn thắng nếu test cho thấy câu trả lời của nó đủ tốt. Streaming có sẵn ở mọi tier.

### #112. Trong một cascade, model nhỏ trả lời trước và model lớn hơn chỉ được gọi khi cần. Điều gì khiến thiết kế này thực sự tiết kiệm tiền?
**Mức độ:** `Junior`

Anthropic đã đo một chính sách chạy rẻ trước rồi mới chuyển lên, chỉ chạy lại các ca thất bại ở mức effort cao hơn, và thấy tiết kiệm được chi phí với cùng tỷ lệ pass, nhưng chỉ khi có tín hiệu báo thất bại: một bộ kiểm tra cho qua kết quả tồi sẽ để lọt những lỗi đó. Mỗi request được chuyển lên cũng phải trả cho hai lần thử và mất nhiều thời gian hơn, nên cascade chỉ có lợi khi phần lớn request pass ngay lần đầu.

### #113. Một tính năng chạy trên model mạnh và tốn quá nhiều chi phí. Điều gì thường đáng thử trước khi chuyển sang model nhỏ hơn?
**Mức độ:** `Junior`

Effort là một tín hiệu định hướng hành vi, không phải ngân sách cứng: nó ảnh hưởng đến mọi token đầu ra, kể cả thinking và tool call, nên mức thấp hơn nghĩa là ít bước hơn và ngắn gọn hơn. Hướng dẫn của nhà cung cấp cho biết điều chỉnh effort thường là đòn bẩy tốt hơn so với đổi model, và mức phù hợp cần được xác nhận trên eval của chính bạn vì tác động của nó khác nhau tùy tác vụ.

### #114. Một model rẻ hơn chỉ tốn một phần nhỏ chi phí mỗi token nhưng thất bại một trong ba tác vụ và phải thử lại. Bạn nên so sánh nó với một model đắt hơn như thế nào?
**Mức độ:** `Junior`

Bạn trả tiền cho công việc đã hoàn thành. Một lần thất bại vẫn bị tính phí token, lần thử lại lại bị tính phí thêm lần nữa, và thất bại đó có thể gây tốn kém ở các bước sau. Một model mạnh hơn hoàn thành với ít bước hơn có thể bù lại phần lớn mức giá cao hơn mỗi token, nên chỉ so sánh giá mỗi token có thể dẫn bạn đến lựa chọn rốt cuộc lại đắt hơn.

### #115. Vì sao code production tham chiếu đến một model ID được pin cố định thay vì một alias tự chuyển sang mỗi phiên bản mới?
**Mức độ:** `Junior`

Trên Claude API, mỗi model ID là một snapshot cố định với trọng số không bao giờ thay đổi; các bản cập nhật được phát hành dưới ID mới. Các alias dùng cho những thế hệ cũ hơn trỏ đến snapshot mới nhất. Ngay cả ID được pin vẫn có thể có thay đổi nhỏ về hành vi sau các cập nhật hạ tầng phục vụ, và nó có lịch deprecation và ngừng hoạt động riêng.

### #116. Model mà ứng dụng của bạn pin đã bị đánh dấu deprecated kèm ngày ngừng hoạt động. Team nên làm gì?
**Mức độ:** `Junior`

Một model deprecated vẫn hoạt động nhưng không còn được khuyến nghị và có ngày ngừng hoạt động; sau khi ngừng hoạt động, request sẽ lỗi, với not_found_error trên Claude API. Model deprecated cũng có thể kém ổn định hơn các model đang active. Bản export usage theo API key và model giúp tìm ra mọi chỗ vẫn còn gọi ID cũ.

### #117. Bạn chuyển sang một model mới hơn trong cùng họ và giữ nguyên prompt. Vì sao phải chạy lại bộ eval trước khi ship?
**Mức độ:** `Junior`

Hướng dẫn của nhà cung cấp yêu cầu quét lại các mức effort trên eval của chính bạn thay vì giữ nguyên cấu hình cũ: một model mới hơn có effort mặc định thấp hơn model tiền nhiệm, một model khác hiệu chỉnh các mức effort theo cách khác, và các model mới hơn có thể dùng tokenizer khác, làm thay đổi số token và chi phí cho cùng một đoạn văn bản.

### #118. Một tính năng gửi một system prompt dài, cố định kèm theo mỗi câu hỏi ngắn của người dùng. System prompt đó được tính phí thế nào?
**Mức độ:** `Junior`

Mọi thứ được gửi đi đều tính là đầu vào trong mỗi request: system prompt, lịch sử, định nghĩa tool, thậm chí cả phần system prompt bổ sung mà API thêm vào khi có tool. Với câu hỏi ngắn, phần chi phí cố định này có thể chiếm phần lớn hóa đơn, nên cắt gọn một system prompt cồng kềnh sẽ có lợi ở từng lần gọi.

### #119. Một tính năng phải đọc các biểu mẫu scan và hợp đồng rất dài. Làm sao xác nhận một model ứng viên đáp ứng được?
**Mức độ:** `Junior`

Context window, độ dài đầu ra tối đa và các loại đầu vào được hỗ trợ như hình ảnh được liệt kê theo từng model, và Claude Models API trả về max_input_tokens, max_tokens cùng một object capabilities cho mỗi model. Các giới hạn này khác nhau giữa các model và các thế hệ, nên phải đọc từ tài liệu của đúng model đó, chứ không suy ra từ tier của nó.

### #120. Câu trả lời của một bot hỗ trợ khá dài và đầu ra là khoản lớn nhất trên hóa đơn. Thay đổi nào cắt giảm nó an toàn nhất?
**Mức độ:** `Junior`

Yêu cầu trực tiếp câu trả lời ngắn gọn là có hiệu quả, và giới hạn theo số câu hoặc số đoạn hiệu quả hơn số từ vì model làm việc theo token. max_tokens là giới hạn cứng có thể cắt câu trả lời giữa chừng, nên nó là lưới an toàn chứ không phải công cụ kiểm soát độ dài. Khi app chỉ cần dữ liệu, dùng các trường có cấu trúc thay vì văn xuôi cũng giúp đầu ra ngắn.

### #121. Cùng một model được cung cấp trên API của nhà cung cấp và trên nền tảng của một cloud provider. Bạn nên kiểm tra gì trước khi chọn?
**Mức độ:** `Junior`

Trên một nền tảng cloud, batch, tool phía server và MCP connector không khả dụng qua endpoint Messages của nó. Các nền tảng do đối tác vận hành công bố giá riêng và tự đặt lịch ngừng hoạt động, và endpoint theo region có thể có phụ phí. Model là một, nhưng sản phẩm xây quanh nó thì không.

### #122. Một bảng giá công bố liệt kê, theo mỗi triệu token, các dòng riêng cho đầu vào cơ bản, đầu vào đã cache và đầu ra. Bạn tính chi phí một request thế nào?
**Mức độ:** `Junior`

MTok nghĩa là một triệu token. Object usage báo cáo riêng token đầu vào, đầu ra và cache, và mỗi loại được tính giá theo dòng riêng: cache read tốn một phần nhỏ so với đầu vào cơ bản, cache write tốn hơn đầu vào cơ bản (cao hơn nữa với thời hạn cache dài hơn), và đầu ra cao gấp vài lần. Các hệ số batch, region và các hệ số khác sau đó được cộng dồn lên trên các đơn giá cơ bản này.
