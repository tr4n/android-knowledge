# 26. LLM Observability trong production

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 21
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#530** (`Senior`) — Trong một ứng dụng LLM, nên tổ chức trace và span như thế nào để có thể chẩn đoán một câu trả lời chậm hoặc sai?
- **#531** (`Senior`) — Báo cáo usage của nhà cung cấp phân tách chi phí theo workspace, API key và model. Làm sao để bạn phân bổ chi phí cho từng tenant của một tính năng dùng chung?
- **#532** (`Senior`) — Thời gian phản hồi trung bình của tính năng chat trông ổn định, vậy mà người dùng vẫn báo câu trả lời chậm. Bạn nên theo dõi gì thay vào đó?
- **#533** (`Senior`) — Nên ghi lại tập trường nào trên mọi lời gọi model để sau này debug các vấn đề về chi phí, độ trễ và câu trả lời bị cắt cụt?
- **#534** (`Senior`) — Một bug khiến một route gọi model lặp vòng và đốt token. Thiết lập nào phát hiện được trong vài phút thay vì đến cuối tháng?
- **#535** (`Senior`) — Sau một lần deploy, tỷ lệ input token được đọc từ prompt cache giảm mạnh trong khi traffic không đổi. Nguyên nhân khả dĩ nhất là gì?
- **#536** (`Senior`) — Một job gửi toàn bộ hạn mức request mỗi phút ngay trong vài giây đầu của mỗi phút và nhận lỗi 429. Tại sao?
- **#537** (`Senior`) — Cách làm nào cho bạn cái nhìn chính xác về dư địa rate limit trên Claude API trước khi lỗi 429 bắt đầu xuất hiện?
- **#538** (`Senior`) — Một đợt ra mắt đưa tính năng dùng model từ traffic gần như bằng không lên tải đầy đủ chỉ trong một bước, vẫn dưới rate limit, nhưng nhận lỗi 429. Tại sao?
- **#539** (`Senior`) — Việc ghi log prompt và completion giúp debug nhưng có thể chứa dữ liệu cá nhân. Chính sách nào cân bằng được cả hai mối quan tâm?
- **#540** (`Senior`) — Một người dùng báo một câu trả lời tệ từ tuần trước. Cách làm nào cho phép bạn biết chính xác prompt và model nào đã tạo ra nó?
- **#541** (`Senior`) — Bạn đang chuyển một tính năng sang model mới. Cách rollout nào hạn chế rủi ro một regression về chất lượng hoặc độ trễ lan đến toàn bộ người dùng?
- **#542** (`Senior`) — Các câu trả lời trong production không có câu trả lời tham chiếu để so sánh. Làm sao bạn vẫn giám sát được chất lượng của chúng theo thời gian?
- **#543** (`Senior`) — Output từ một model ID bạn đã cố định từ nhiều tháng trước thay đổi nhẹ, dù bạn không deploy gì. Lời giải thích khả dĩ nhất là gì?
- **#544** (`Senior`) — Metric nào cho thấy rõ nhất rằng một agent trong production đã bắt đầu lặp vòng trên một tool đang lỗi?
- **#545** (`Senior`) — Đánh giá online trên traffic thật được lấy mẫu phát hiện được điều gì mà một bộ test offline chạy trên dataset cố định thường bỏ sót?
- **#546** (`Senior`) — Một A/B test cho prompt mới trên một phần nhỏ người dùng cho thấy các metric kết quả vẫn chưa ngã ngũ sau hai ngày. Bạn nên kết luận gì?
- **#547** (`Senior`) — Vì sao nên theo dõi các lần từ chối và các câu trả lời bị cắt cụt dưới dạng tỷ lệ trên dashboard, thay vì dựa vào tỷ lệ lỗi API?
- **#548** (`Senior`) — Một request đi qua API của bạn, một agent service và một MCP server từ xa. Làm sao để theo dõi nó như một trace duy nhất từ đầu đến cuối?
- **#549** (`Senior`) — Để tái hiện một lỗi production sát nhất có thể, cần lưu những gì cùng với trace?
- **#550** (`Senior`) — Cùng một nguồn telemetry LLM cung cấp dữ liệu cho nhiều dashboard. Cách phân chia nào khớp với nhu cầu của từng nhóm người xem?

---

## Câu hỏi & Câu trả lời nhanh

### #530. Trong một ứng dụng LLM, nên tổ chức trace và span như thế nào để có thể chẩn đoán một câu trả lời chậm hoặc sai?
**Mức độ:** `Senior`

Một trace theo dõi một request từ đầu đến cuối và các span là những thao tác lồng bên trong nó, nên timeline cho thấy bước nào làm tăng độ trễ hoặc tạo ra input sai. Tách lời gọi model và tool vào các log không liên quan sẽ làm mất liên kết cha và con, còn dashboard của nhà cung cấp chỉ cho thấy mức sử dụng, chứ không phải cây lời gọi của ứng dụng bạn.

### #531. Báo cáo usage của nhà cung cấp phân tách chi phí theo workspace, API key và model. Làm sao để bạn phân bổ chi phí cho từng tenant của một tính năng dùng chung?
**Mức độ:** `Senior`

Báo cáo của nhà cung cấp chỉ biết các chiều mà nhà cung cấp nhìn thấy, như workspace, API key và model. Để chargeback, cần gắn một định danh nghiệp vụ vào lúc gọi, trong telemetry của riêng bạn. Chia theo số request là lối tắt hấp dẫn, nhưng các request chênh lệch rất lớn về token input, output và token được cache, nên cách đó tính sai giá cho các tenant dùng nhiều.

### #532. Thời gian phản hồi trung bình của tính năng chat trông ổn định, vậy mà người dùng vẫn báo câu trả lời chậm. Bạn nên theo dõi gì thay vào đó?
**Mức độ:** `Senior`

Giá trị trung bình che giấu phần đuôi: nếu đa số request nhanh và một vài request rất chậm, giá trị trung bình hầu như không đổi. Percentile cho thấy trải nghiệm của đa số người dùng và của những người dùng chịu độ trễ cao nhất. Với streaming, time to first token quyết định tốc độ cảm nhận, còn tổng thời gian tăng theo độ dài output, nên cần hai chuỗi số liệu riêng. Độ trễ tối đa trong ngày chỉ là một giá trị ngoại lai, không phải một xu hướng.

### #533. Nên ghi lại tập trường nào trên mọi lời gọi model để sau này debug các vấn đề về chi phí, độ trễ và câu trả lời bị cắt cụt?
**Mức độ:** `Senior`

usage tách input thành token không cache, token ghi cache và token đọc cache, mỗi loại có giá khác nhau, nên một con số tổng sẽ che giấu các vấn đề về caching. stop_reason phân biệt một câu trả lời hoàn chỉnh với một câu trả lời bị cắt ngang, và các lần từ chối vẫn trả về với HTTP 200, nên mã status là không đủ. Header request-id giúp bộ phận hỗ trợ của nhà cung cấp tìm đúng request đó.

### #534. Một bug khiến một route gọi model lặp vòng và đốt token. Thiết lập nào phát hiện được trong vài phút thay vì đến cuối tháng?
**Mức độ:** `Senior`

Bản ghi của chính bạn gán mỗi lời gọi cho một route ngay khi nó trả về, nên cảnh báo ngân sách theo route kích hoạt nhanh. Dữ liệu usage của nhà cung cấp đến chậm và dữ liệu chi phí được cập nhật theo ngày. Giới hạn chi tiêu là giải pháp cuối cùng: nó dừng mọi route của tổ chức chứ không riêng route bị lỗi, và chỉ khi toàn bộ ngân sách đã cạn.

### #535. Sau một lần deploy, tỷ lệ input token được đọc từ prompt cache giảm mạnh trong khi traffic không đổi. Nguyên nhân khả dĩ nhất là gì?
**Mức độ:** `Senior`

Cache khớp theo một prefix giống hệt, theo thứ tự tools, system, messages, nên chỉ một byte thay đổi trước breakpoint cũng biến mọi request thành một lần ghi cache. Câu hỏi đa dạng không ảnh hưởng nếu chúng nằm sau breakpoint. Những thứ khác âm thầm làm hỏng cache là thay đổi thứ tự định nghĩa tool, thứ tự key JSON không ổn định và thay đổi thiết lập effort hoặc thinking.

### #536. Một job gửi toàn bộ hạn mức request mỗi phút ngay trong vài giây đầu của mỗi phút và nhận lỗi 429. Tại sao?
**Mức độ:** `Senior`

Với token bucket, dung lượng được bổ sung liên tục cho đến mức tối đa thay vì reset theo các khoảng cố định, và một giới hạn theo phút có thể được áp dụng trên những cửa sổ thời gian ngắn hơn. Gửi tất cả cùng lúc sẽ rút cạn bucket. Chờ đến đầu phút là trực giác của fixed window và không có tác dụng; phân bổ request đều đặn mới có tác dụng.

### #537. Cách làm nào cho bạn cái nhìn chính xác về dư địa rate limit trên Claude API trước khi lỗi 429 bắt đầu xuất hiện?
**Mức độ:** `Senior`

Request, input token và output token là các giới hạn riêng biệt, và bất kỳ giới hạn nào cũng có thể gây ra lỗi 429; API trả về header remaining và reset cho từng loại. retry-after đi kèm các request bị từ chối. Giới hạn output tính số token thực sự được sinh ra, không phải max_tokens, và lượt đọc cache không tính vào giới hạn input.

### #538. Một đợt ra mắt đưa tính năng dùng model từ traffic gần như bằng không lên tải đầy đủ chỉ trong một bước, vẫn dưới rate limit, nhưng nhận lỗi 429. Tại sao?
**Mức độ:** `Senior`

Ramp limit bằng mức đỉnh theo phút gần đây của bạn cộng thêm một bước, tăng dần khi usage thành công tăng lên, và không bao giờ thấp hơn một mức khởi điểm. Một cú nhảy từ ít traffic lên tải đầy đủ sẽ vượt quá nó. Hãy lên kế hoạch ra mắt bằng cách tăng traffic từng bước, phân bổ đều các job khối lượng lớn, hoặc chuyển những việc có thể chờ sang xử lý batch, vốn không chịu ramp limit.

### #539. Việc ghi log prompt và completion giúp debug nhưng có thể chứa dữ liệu cá nhân. Chính sách nào cân bằng được cả hai mối quan tâm?
**Mức độ:** `Senior`

Trace có thể chứa input của người dùng, output của model và tham số của tool, nên hãy coi chúng là dữ liệu production với cùng cơ chế kiểm soát truy cập và thời hạn lưu như các log khác, và không để secret lọt vào. Mã hóa bảo vệ nơi lưu trữ, chứ không kiểm soát ai được đọc. Output có thể lặp lại dữ liệu cá nhân từ context, nên chỉ ghi log completion không tránh được rủi ro.

### #540. Một người dùng báo một câu trả lời tệ từ tuần trước. Cách làm nào cho phép bạn biết chính xác prompt và model nào đã tạo ra nó?
**Mức độ:** `Senior`

Hãy đối xử với prompt như code: có phiên bản, được review, được deploy, và phiên bản của nó được đóng dấu trên mọi lời gọi cạnh model ID và thiết lập. Sửa trực tiếp sẽ cắt đứt liên kết giữa một output và nguyên nhân của nó, và lời kể của model về chỉ dẫn của chính nó không phải là một bản ghi kiểm chứng được. Trên Claude API, model ID là một snapshot cố định, nên ghi lại nó là đã xác định được phía model.

### #541. Bạn đang chuyển một tính năng sang model mới. Cách rollout nào hạn chế rủi ro một regression về chất lượng hoặc độ trễ lan đến toàn bộ người dùng?
**Mức độ:** `Senior`

Traffic được mirror, hay shadow, cho thấy phiên bản mới xử lý input thật ra sao trước khi người dùng phụ thuộc vào nó; sau đó một phần canary đưa nó đến một tỷ lệ nhỏ người dùng. Các tiêu chí rollback như tỷ lệ lỗi, percentile độ trễ và chất lượng được chấm điểm được định trước. Một bộ test offline đã pass là cần thiết nhưng không bao quát được sự đa dạng của input trong production.

### #542. Các câu trả lời trong production không có câu trả lời tham chiếu để so sánh. Làm sao bạn vẫn giám sát được chất lượng của chúng theo thời gian?
**Mức độ:** `Senior`

Đánh giá liên tục chấm điểm traffic production theo một tỷ lệ lấy mẫu bằng các evaluator có AI hỗ trợ dùng judge model, dựa trên các tiêu chí như mức độ liên quan, tính mạch lạc hay groundedness, vốn không cần câu trả lời tham chiếu. Theo dõi điểm số dưới dạng chuỗi thời gian sẽ cho thấy drift. Các metric độ tương đồng như BLEU cần câu trả lời tham chiếu, thứ mà traffic thật không có.

### #543. Output từ một model ID bạn đã cố định từ nhiều tháng trước thay đổi nhẹ, dù bạn không deploy gì. Lời giải thích khả dĩ nhất là gì?
**Mức độ:** `Senior`

Trên Claude API, mỗi model ID là một snapshot cố định có weights không bao giờ thay đổi; các bản cập nhật được phát hành dưới ID mới. Hạ tầng xung quanh nó vẫn có thể thay đổi và gây ra khác biệt nhỏ. Một số model cũ hơn có alias được chuyển sang snapshot mới nhất, và một ID đã ngừng hoạt động sẽ lỗi 404, nên hãy ghi lại chính xác ID và theo dõi các thông báo deprecation.

### #544. Metric nào cho thấy rõ nhất rằng một agent trong production đã bắt đầu lặp vòng trên một tool đang lỗi?
**Mức độ:** `Senior`

Một agent lặp vòng thực hiện nhiều lời gọi bình thường, nên chi phí và độ trễ mỗi lời gọi chỉ tăng dần khi lịch sử dài ra và bị pha loãng trong giá trị trung bình của toàn bộ traffic. Thứ bùng nổ là số bước, các lỗi tool lặp lại và chi tiêu cho mỗi task hoàn thành. Agent đánh đổi chi phí lấy tính tự chủ và lỗi sẽ cộng dồn, vì vậy số vòng lặp tối đa cần được đặt trong harness.

### #545. Đánh giá online trên traffic thật được lấy mẫu phát hiện được điều gì mà một bộ test offline chạy trên dataset cố định thường bỏ sót?
**Mức độ:** `Senior`

Một bộ test cố định có thể lặp lại và chạy trước khi phát hành, nên nó bắt được regression trên những case bạn đã biết. Traffic thật cho thấy người dùng thực sự hỏi gì, và điều đó thay đổi theo thời gian. Hai cách bổ sung cho nhau: các lần chạy định kỳ trên dataset cố định phát hiện drift của hệ thống, còn đánh giá liên tục trên các trace production được lấy mẫu làm lộ ra những kiểu lỗi mới.

### #546. Một A/B test cho prompt mới trên một phần nhỏ người dùng cho thấy các metric kết quả vẫn chưa ngã ngũ sau hai ngày. Bạn nên kết luận gì?
**Mức độ:** `Senior`

Chưa ngã ngũ nghĩa là phân tích không tìm thấy khác biệt có ý nghĩa thống kê, thường vì một phần nhỏ người dùng trong thời gian ngắn cho ra quá ít người dùng. Không có bằng chứng về khác biệt không có nghĩa là bằng nhau. A/B test đo các kết quả ở cấp người dùng mà đánh giá offline không đo được, còn đánh giá offline cho phép so sánh nhanh và có kiểm soát, nên mỗi loại trả lời một câu hỏi khác nhau.

### #547. Vì sao nên theo dõi các lần từ chối và các câu trả lời bị cắt cụt dưới dạng tỷ lệ trên dashboard, thay vì dựa vào tỷ lệ lỗi API?
**Mức độ:** `Senior`

Một lần từ chối trả về HTTP 200 với stop_reason refusal, và một câu trả lời bị cắt cụt trả về max_tokens hoặc model_context_window_exceeded. Dashboard lỗi chỉ thấy 4xx và 5xx. Một thay đổi đột ngột ở một trong các tỷ lệ này, hoặc ở số lần guardrail kích hoạt, thường theo sau một thay đổi về prompt, model hoặc traffic trước khi người dùng báo cáo bất cứ điều gì.

### #548. Một request đi qua API của bạn, một agent service và một MCP server từ xa. Làm sao để theo dõi nó như một trace duy nhất từ đầu đến cuối?
**Mức độ:** `Senior`

Trace context mang trace ID và span cha qua ranh giới giữa các process, nên mỗi service thêm span con vào cùng một trace. Đặc tả MCP hiện tại mô tả traceparent, tracestate và baggage trong _meta. Nó cũng đã loại bỏ session ở cấp giao thức, nên không còn session ID nào để tái sử dụng, và request ID của nhà cung cấp chỉ bao quát một lời gọi model.

### #549. Để tái hiện một lỗi production sát nhất có thể, cần lưu những gì cùng với trace?
**Mức độ:** `Senior`

Output của model không tất định và cùng một prompt thường trả về kết quả khác nhau, nên việc phát lại nhắm đến sự gần giống, không phải giống hệt. Kết quả tool mới là cái bẫy: chạy lại một lượt tìm kiếm hay một truy vấn database hôm nay sẽ trả về dữ liệu của hôm nay. Phát lại các output tool đã ghi lại cùng đúng phiên bản prompt, model ID và thiết lập sẽ cô lập được bước của model.

### #550. Cùng một nguồn telemetry LLM cung cấp dữ liệu cho nhiều dashboard. Cách phân chia nào khớp với nhu cầu của từng nhóm người xem?
**Mức độ:** `Senior`

Kỹ sư on-call cần các tín hiệu nhanh để hành động: tỷ lệ lỗi và lỗi 429, percentile độ trễ, dư địa. Product owner cần điểm chất lượng và kết quả người dùng theo thời gian. Bộ phận tài chính cần chi phí được phân bổ cho các team hoặc tenant và được đối soát với hóa đơn của nhà cung cấp, vốn đến muộn hơn. Metric hiệu năng và metric kinh doanh nên nằm trong các luồng riêng biệt.
