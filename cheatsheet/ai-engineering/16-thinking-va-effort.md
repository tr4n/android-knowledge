# 16. Thinking và Effort

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 21 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#316** (`Mid-level`) — Trong Claude API, điều gì thực sự diễn ra khi model dùng thinking trước khi trả lời một request?
- **#317** (`Mid-level`) — Adaptive thinking khác gì so với cách bật thinking cũ trong Claude API?
- **#318** (`Mid-level`) — Ứng dụng của bạn không bao giờ hiển thị phần thinking của model cho người dùng. Các token mà model dùng để thinking được tính phí thế nào?
- **#319** (`Mid-level`) — Trên Claude API, thiết lập effort, từ low đến max, thực sự điều khiển điều gì?
- **#320** (`Mid-level`) — Một team đặt effort ở low để có một giới hạn cứng về output token cho mỗi request. Tại sao cách này không cho họ giới hạn đó?
- **#321** (`Mid-level`) — Sau khi thinking bắt đầu được dùng cho các request khó, nhiều response kết thúc với stop_reason max_tokens. Hai cách khắc phục trực tiếp là gì?
- **#322** (`Mid-level`) — Code viết cho các model cũ đặt một thinking budget cố định tính bằng token. Các model Claude hiện tại yêu cầu gì thay vào đó?
- **#323** (`Mid-level`) — Với loại workload nào thì việc bật thinking sâu hơn dễ làm tăng độ trễ và chi phí nhất mà không cải thiện câu trả lời?
- **#324** (`Mid-level`) — Một parser coi response.content[0] là thinking block và bị crash ở một số lượt. Sai lầm gốc rễ là gì?
- **#325** (`Mid-level`) — Trong một tool loop có bật thinking, ứng dụng nên làm gì với các thinking block của assistant message đã yêu cầu gọi tool?
- **#326** (`Mid-level`) — Interleaved thinking mang lại gì cho một agent gọi nhiều tool lần lượt trong cùng một lượt?
- **#327** (`Mid-level`) — Với chế độ hiển thị thinking dạng tóm tắt, phần thinking bạn nhận được thì ngắn nhưng output_tokens lại cao. Điều gì giải thích chênh lệch này?
- **#328** (`Mid-level`) — Một request đơn lẻ chạy chậm và tốn kém. Bạn kiểm tra ở đâu để biết bao nhiêu phần output của nó dành cho thinking?
- **#329** (`Mid-level`) — Một prompt cũ yêu cầu model suy luận từng bước bên trong các tag trước khi trả lời. Thinking tích hợp sẵn thay đổi điều gì ở prompt này?
- **#330** (`Mid-level`) — Khi viết prompt cho một model có bật thinking để làm một tác vụ phân tích khó, hướng dẫn của Anthropic ưu tiên cách nào?
- **#331** (`Mid-level`) — Một trợ lý hỗ trợ khách hàng thinking ở gần như mọi tin nhắn thông thường, làm tăng độ trễ. Thứ tự khắc phục được khuyến nghị là gì?
- **#332** (`Mid-level`) — Một agent chạy ở mức effort thấp hơn. Ngoài việc thinking ít hơn, cách nó dùng tool thường thay đổi thế nào?
- **#333** (`Mid-level`) — Trong một cuộc hội thoại dài có dùng cache, cache_read_input_tokens tụt về 0 ngay sau khi app thay đổi mức effort. Tại sao?
- **#334** (`Mid-level`) — Một sản phẩm có một route gắn nhãn với lưu lượng lớn, các subagent tra cứu và một route agentic coding. Nên chọn effort thế nào?
- **#335** (`Mid-level`) — Với những tác vụ mà sai sót gây hậu quả lớn, như code hay toán, phần bổ sung nào vào prompt thường giúp bắt lỗi trước khi model hoàn tất?
- **#336** (`Mid-level`) — Một team chuyển một tính năng từ Claude sang các APIs của OpenAI và Google. Ở đó thinking được gọi là gì, và cơ chế điều khiển chính của nó là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #316. Trong Claude API, điều gì thực sự diễn ra khi model dùng thinking trước khi trả lời một request?
**Mức độ:** `Mid-level`

Thinking là nội dung được sinh ra như mọi văn bản khác, nằm trong các thinking block đặt trước các text block, để model có thể thử nhiều hướng, kiểm tra kết quả trung gian và bỏ những hướng thất bại. Đây không phải là bỏ phiếu giữa các mẫu hay tra cứu ẩn: chính model đó viết phần nháp trước rồi dựa vào đó để đưa ra câu trả lời cuối cùng.

### #317. Adaptive thinking khác gì so với cách bật thinking cũ trong Claude API?
**Mức độ:** `Mid-level`

Với adaptive thinking, model đánh giá độ phức tạp của từng request: một câu hỏi dữ kiện đơn giản có thể không có thinking block nào, còn một tác vụ debug khó sẽ được suy luận sâu. Developer tác động vào việc này qua thiết lập effort, không phải bằng cách tính budget, và không có gì được suy ra từ độ dài input.

### #318. Ứng dụng của bạn không bao giờ hiển thị phần thinking của model cho người dùng. Các token mà model dùng để thinking được tính phí thế nào?
**Mức độ:** `Mid-level`

Thinking là văn bản được sinh ra, nên được tính phí theo giá output và tiêu tốn max_tokens cùng với phần text trả lời. Việc bạn có hiển thị nó hay không không ảnh hưởng gì. Các thinking block từ những lượt trước còn nằm trong lịch sử là một khoản phí riêng: ở request tiếp theo, chúng được tính phí như input token.

### #319. Trên Claude API, thiết lập effort, từ low đến max, thực sự điều khiển điều gì?
**Mức độ:** `Mid-level`

Effort áp dụng cho mọi output token: phần giải thích, tool call và tham số của chúng, và cả thinking khi đang bật, vì vậy nó vẫn có tác dụng ngay cả khi tắt thinking. Nó không thay đổi cách sampling hay lập lịch. Mức càng cao thì model càng dễ thinking và thinking càng dài, đổi lại là độ trễ và output token.

### #320. Một team đặt effort ở low để có một giới hạn cứng về output token cho mỗi request. Tại sao cách này không cho họ giới hạn đó?
**Mức độ:** `Mid-level`

Tài liệu gọi effort là một tín hiệu hành vi, không phải token budget: ở mức thấp, model vẫn thinking với những bài đủ khó, chỉ là ít hơn. max_tokens là giới hạn cứng cho tổng output, gồm thinking cộng text. Trong một tool loop, mỗi request có max_tokens riêng, nên ngay cả nó cũng không giới hạn được cả một lượt của agent.

### #321. Sau khi thinking bắt đầu được dùng cho các request khó, nhiều response kết thúc với stop_reason max_tokens. Hai cách khắc phục trực tiếp là gì?
**Mức độ:** `Mid-level`

Một max_tokens được đặt cho câu trả lời không có thinking thường quá nhỏ khi model bắt đầu suy luận, vì thinking và text dùng chung một giới hạn. Hãy tăng giới hạn nếu các request bị cắt thực sự cần phần suy luận đó; hãy giảm effort nếu chúng bị suy nghĩ quá mức. Input ngắn hơn không làm max_tokens lớn hơn, và retry đơn thuần thường lại chạm giới hạn lần nữa.

### #322. Code viết cho các model cũ đặt một thinking budget cố định tính bằng token. Các model Claude hiện tại yêu cầu gì thay vào đó?
**Mức độ:** `Mid-level`

Dạng budget cố định, tức thinking type enabled với budget_tokens, đã bị deprecated và các model gần đây trả về lỗi 400 khi gặp nó. Migrate nghĩa là chuyển sang adaptive thinking và dời việc kiểm soát độ sâu sang effort. Hành vi cũng thay đổi: budget cố định khiến model thinking ở đầu mỗi lượt, còn adaptive thinking có thể bỏ qua các input dễ.

### #323. Với loại workload nào thì việc bật thinking sâu hơn dễ làm tăng độ trễ và chi phí nhất mà không cải thiện câu trả lời?
**Mức độ:** `Mid-level`

Thinking phát huy tác dụng ở những nơi phần làm trung gian quan trọng: debug, lập kế hoạch, suy luận nhiều bước và các đánh đổi mơ hồ. Tra cứu, phân loại đơn giản và định dạng thu được rất ít lợi ích, trong khi token suy luận vẫn làm tăng độ trễ và chi phí output. Adaptive thinking thường tự bỏ qua những input như vậy, đó là một lý do khiến nó phù hợp với workload trộn lẫn request dễ và khó.

### #324. Một parser coi response.content[0] là thinking block và bị crash ở một số lượt. Sai lầm gốc rễ là gì?
**Mức độ:** `Mid-level`

Việc có thinking hay không được quyết định theo từng request: một cuộc hội thoại có thể trộn lẫn các lượt có và không có thinking, và không mức effort nào đảm bảo có block ở mọi request. Khi có mặt, thinking block đúng là đứng trước text, nhưng code giả định luôn có một block như vậy sẽ hỏng ở các lượt đơn giản. Tài liệu khuyến nghị chọn content block theo type.

### #325. Trong một tool loop có bật thinking, ứng dụng nên làm gì với các thinking block của assistant message đã yêu cầu gọi tool?
**Mức độ:** `Mid-level`

Thinking block mang phần suy luận đằng sau tool call, và mỗi block chứa một signature được mã hóa, cần được gửi lại không thay đổi. Việc chỉnh sửa hay tóm tắt tại chỗ các lượt assistant trước đó có thể làm mất hiệu lực các thinking block về sau trong lịch sử. Hãy giữ lịch sử ở dạng chỉ append thêm và dựa vào cơ chế quản lý context riêng của API để tiết kiệm token.

### #326. Interleaved thinking mang lại gì cho một agent gọi nhiều tool lần lượt trong cùng một lượt?
**Mức độ:** `Mid-level`

Với interleaved thinking, model có thể thinking giữa các tool call, đánh giá từng kết quả trước khi quyết định bước tiếp theo, điều này quan trọng khi một kết quả làm thay đổi kế hoạch. Adaptive thinking tự động xen kẽ thinking. Các request tiếp theo chỉ xử lý kết quả tool vẫn có thể bỏ qua thinking, nên phần lớn suy luận thường diễn ra ngay sau input mới của người dùng.

### #327. Với chế độ hiển thị thinking dạng tóm tắt, phần thinking bạn nhận được thì ngắn nhưng output_tokens lại cao. Điều gì giải thích chênh lệch này?
**Mức độ:** `Mid-level`

API không trả về chuỗi suy luận thô: hiển thị dạng tóm tắt cho bạn một phiên bản rút gọn, còn tắt hiển thị cho một trường thinking rỗng. Cách tính phí giống hệt nhau ở cả hai trường hợp và dựa trên toàn bộ suy luận đã sinh ra, nên số token nhìn thấy không bao giờ khớp với số bị tính phí. Bản thân việc tạo bản tóm tắt không bị tính phí.

### #328. Một request đơn lẻ chạy chậm và tốn kém. Bạn kiểm tra ở đâu để biết bao nhiêu phần output của nó dành cho thinking?
**Mức độ:** `Mid-level`

usage.output_tokens_details.thinking_tokens báo cáo số token suy luận và luôn nhỏ hơn hoặc bằng output_tokens; lấy output_tokens trừ đi nó sẽ cho con số xấp xỉ phần output còn lại. output_tokens vẫn là tổng chính thức để tính phí. Khi streaming, phần chi tiết này chỉ đến ở event message_delta cuối cùng, nên một stream bị ngắt giữa chừng sẽ không có nó.

### #329. Một prompt cũ yêu cầu model suy luận từng bước bên trong các tag trước khi trả lời. Thinking tích hợp sẵn thay đổi điều gì ở prompt này?
**Mức độ:** `Mid-level`

Chain of thought thủ công khiến model viết phần suy luận ngay trong câu trả lời hiển thị, rồi ứng dụng phải lọc bỏ nó. Khi bật thinking, phần việc đó đã diễn ra trong thinking block, nên chỉ dẫn này trở nên thừa; hướng dẫn giữ nó lại làm phương án dự phòng khi thinking bị tắt. Một số model có thể từ chối viết suy luận trong tag và nên dựa vào thinking.

### #330. Khi viết prompt cho một model có bật thinking để làm một tác vụ phân tích khó, hướng dẫn của Anthropic ưu tiên cách nào?
**Mức độ:** `Mid-level`

Hướng dẫn ưu tiên chỉ dẫn tổng quát hơn là các bước áp đặt: một prompt chỉ đơn giản yêu cầu suy nghĩ thấu đáo thường cho ra suy luận tốt hơn so với một kế hoạch viết tay, vì suy luận của model thường vượt xa những gì con người có thể vạch ra. Các ví dụ có lời giải vẫn hữu ích, miễn là chúng thể hiện một phương pháp để áp dụng chứ không phải một kịch bản để tuân theo.

### #331. Một trợ lý hỗ trợ khách hàng thinking ở gần như mọi tin nhắn thông thường, làm tăng độ trễ. Thứ tự khắc phục được khuyến nghị là gì?
**Mức độ:** `Mid-level`

Effort là đòn bẩy chính, đã được hiệu chỉnh, để điều chỉnh mức độ thường xuyên model thinking. Cách diễn đạt trong prompt đứng thứ hai, áp dụng toàn cục trong system prompt hoặc cho một user message riêng lẻ, và hiệu quả của nó phụ thuộc vào cách viết; trên một số model, nó không giảm thinking một cách đáng tin cậy. Hãy so sánh tần suất thinking, output token, độ trễ và chất lượng trên traffic thực trước khi release.

### #332. Một agent chạy ở mức effort thấp hơn. Ngoài việc thinking ít hơn, cách nó dùng tool thường thay đổi thế nào?
**Mức độ:** `Mid-level`

Effort định hình toàn bộ output, không chỉ thinking. Ở mức thấp, model có xu hướng gộp các thao tác, gọi tool ít hơn, đi thẳng vào hành động và xác nhận ngắn gọn; ở mức cao, nó có thể giải thích kế hoạch, gọi nhiều hơn và tóm tắt các thay đổi chi tiết. Điều đó tiết kiệm token, nhưng với các tác vụ agent dài, nó cũng có thể đồng nghĩa với việc bỏ sót một lần tìm kiếm hay kiểm tra.

### #333. Trong một cuộc hội thoại dài có dùng cache, cache_read_input_tokens tụt về 0 ngay sau khi app thay đổi mức effort. Tại sao?
**Mức độ:** `Mid-level`

Effort là một phần của prompt được render, nên một giá trị top-level mới sẽ làm thay đổi prefix và request tiếp theo sẽ ghi lại cache thay vì đọc từ cache. Hãy giữ một mức effort cho mỗi cuộc hội thoại có cache; ở những nơi được hỗ trợ, thay đổi effort theo từng message sẽ giữ được cache. Đặt effort tường minh bằng giá trị mặc định của model cũng tương đương với việc bỏ qua nó.

### #334. Một sản phẩm có một route gắn nhãn với lưu lượng lớn, các subagent tra cứu và một route agentic coding. Nên chọn effort thế nào?
**Mức độ:** `Mid-level`

Effort đánh đổi giữa năng lực với tốc độ và chi phí trên mỗi request, nên nó thuộc về workload, không thuộc về model. Low phù hợp với công việc đơn giản, nhạy cảm với độ trễ như các subagent; các tác vụ coding khó và tác vụ agentic được lợi từ các mức cao hơn. Các mức được hiệu chỉnh khác nhau giữa các model, nên hãy chạy sweep trên eval của chính bạn thay vì sao chép thiết lập.

### #335. Với những tác vụ mà sai sót gây hậu quả lớn, như code hay toán, phần bổ sung nào vào prompt thường giúp bắt lỗi trước khi model hoàn tất?
**Mức độ:** `Mid-level`

Hướng dẫn của Anthropic gợi ý thêm vào cuối một câu kiểu như hãy kiểm tra câu trả lời theo các tiêu chí test trước khi hoàn tất; cách này bắt lỗi hiệu quả trong coding và toán. Nó tốn token, và một model vốn đã tự kiểm tra tốt có thể kiểm tra quá mức, nên hãy đo lường. Ở những nơi đòi hỏi độ chính xác tuyệt đối, hãy chạy test hoặc code thật thay vì chỉ dựa vào việc tự kiểm tra.

### #336. Một team chuyển một tính năng từ Claude sang các APIs của OpenAI và Google. Ở đó thinking được gọi là gì, và cơ chế điều khiển chính của nó là gì?
**Mức độ:** `Mid-level`

OpenAI gọi nó là reasoning: các reasoning token nội bộ được điều hướng bằng reasoning effort, tính phí như output và được báo cáo trong phần chi tiết usage, chỉ có một bản tóm tắt được hiển thị ra ngoài. Các model của Google mặc định thinking một cách linh động và thinking_level là cơ chế điều khiển chính cho chất lượng, độ trễ và lượng token sử dụng. Ý tưởng ở đâu cũng giống nhau: suy luận được sinh ra và tính phí như output.
