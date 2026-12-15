# 20. Xử lý lỗi trong ứng dụng LLM

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 21 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#402** (`Mid-level`) — Tính năng LLM của bạn gặp nhiều loại lỗi API khác nhau. Nhóm nào thường đáng để tự động retry, và nhóm nào thì không?
- **#403** (`Mid-level`) — Vì sao các client có khả năng chịu lỗi tốt lại chờ một khoảng thời gian ngẫu nhiên, tăng theo hàm mũ giữa các lần retry, thay vì retry ngay lập tức?
- **#404** (`Mid-level`) — Ứng dụng của bạn fallback sang model thứ hai khi model chính liên tục trả về 529. Bạn phải kiểm tra điều gì trước khi dựa vào fallback đó?
- **#405** (`Mid-level`) — Một request bị rate limit trả về 429 kèm header retry-after. Logic retry của bạn nên dùng nó thế nào?
- **#406** (`Mid-level`) — Tính năng chat của bạn gọi model qua SDK với cấu hình mặc định. Vì sao nên đặt timeout tường minh, và điều gì xảy ra khi timeout kích hoạt?
- **#407** (`Mid-level`) — Một lời gọi model có timeout 20 giây và tối đa 3 lần thử. Thời gian chờ tệ nhất thực tế đối với người dùng là bao lâu?
- **#408** (`Mid-level`) — Nhà cung cấp model ngừng hoạt động trong vài phút. Chính sách retry của bạn nên làm gì với một request tương tác?
- **#409** (`Mid-level`) — Một response dừng với stop_reason max_tokens và content block cuối cùng của nó là một tool_use. Phản ứng đúng là gì?
- **#410** (`Mid-level`) — API trả về HTTP 200 với stop_reason refusal. Ứng dụng của bạn nên xử lý response này thế nào?
- **#411** (`Mid-level`) — Output JSON của model không vượt qua bước validation nghiệp vụ của bạn. Chiến lược sửa chữa hợp lý là gì?
- **#412** (`Mid-level`) — Một câu trả lời đang streaming bị cắt ngang giữa chừng do lỗi mạng. Làm sao để khôi phục mà không phải bắt đầu lại từ đầu?
- **#413** (`Mid-level`) — Một tính năng bốn bước (trích xuất, làm giàu dữ liệu, tóm tắt, xuất bản) thất bại ở bước ba. Cách khôi phục vững chắc là gì?
- **#414** (`Mid-level`) — Một agent gọi một tool bọc quanh một API bên ngoài chậm chạp. Làm sao để API đó không làm treo cả cuộc hội thoại?
- **#415** (`Mid-level`) — Tool send_email của một agent bị timeout, và code của bạn retry nó. Làm sao để tránh gửi email hai lần?
- **#416** (`Mid-level`) — Nhà cung cấp model đang sập và trợ lý hỗ trợ của bạn không thể tạo câu trả lời. Graceful degradation trong trường hợp này trông như thế nào?
- **#417** (`Mid-level`) — Vì sao nên đặt một circuit breaker trước một nhà cung cấp model đang liên tục lỗi, thay vì chỉ dựa vào retry?
- **#418** (`Mid-level`) — Một phiên chat dài đột nhiên nhận lỗi 400 invalid_request_error báo rằng prompt quá dài. Ứng dụng nên làm gì?
- **#419** (`Mid-level`) — 429 rate_limit_error và 529 overloaded_error khác nhau thế nào về nguyên nhân, và do đó bạn nên phản ứng ra sao?
- **#420** (`Mid-level`) — Error handler của bạn bắt lỗi API gốc (base) của SDK trước, với RateLimitError và BadRequestError ở bên dưới. Điều gì sẽ sai?
- **#421** (`Mid-level`) — Một job chạy hằng đêm bắn hàng nghìn request tới model cùng lúc và phần lớn nhận 429. Thiết kế nào tốt hơn?
- **#422** (`Mid-level`) — Một lời gọi model thất bại trên production. Người dùng cuối nên thấy gì, và cái gì nên được ghi vào log?

---

## Câu hỏi & Câu trả lời nhanh

### #402. Tính năng LLM của bạn gặp nhiều loại lỗi API khác nhau. Nhóm nào thường đáng để tự động retry, và nhóm nào thì không?
**Mức độ:** `Mid-level`

429, 5xx và lỗi kết nối là lỗi tạm thời: cùng một request có thể thành công sau khi chờ, và SDK mặc định sẽ retry chúng. 400 hoặc 401 nghĩa là request hoặc credential bị sai, nên gửi lại y nguyên sẽ thất bại theo đúng cách đó. Một cái bẫy: 429 do chạm giới hạn chi tiêu thì không có retry-after và sẽ tiếp tục thất bại.

### #403. Vì sao các client có khả năng chịu lỗi tốt lại chờ một khoảng thời gian ngẫu nhiên, tăng theo hàm mũ giữa các lần retry, thay vì retry ngay lập tức?
**Mức độ:** `Mid-level`

Backoff giãn cách các lần thử để một service đang quá tải hoặc đang bị throttle có thể xử lý hết phần tồn đọng. Jitter thêm một độ lệch ngẫu nhiên để hàng nghìn client thất bại cùng một thời điểm không quay lại cùng một thời điểm và gây ra một đợt tăng đột biến mới. Không cái nào đảm bảo thành công, đó là lý do vẫn cần giới hạn số lần retry.

### #404. Ứng dụng của bạn fallback sang model thứ hai khi model chính liên tục trả về 529. Bạn phải kiểm tra điều gì trước khi dựa vào fallback đó?
**Mức độ:** `Mid-level`

Các model dù dùng chung một API vẫn khác nhau: có model trả về 400 với những tham số mà model khác chấp nhận (ví dụ forced tool choice hoặc tắt thinking), và output của chúng cũng khác nhau. Một fallback chưa từng được test sẽ thất bại đúng lúc bạn cần nó. Hãy chạy cùng các dạng request và bộ eval với nó, và lường trước rằng cache sẽ còn trống ở những lần gọi đầu tiên.

### #405. Một request bị rate limit trả về 429 kèm header retry-after. Logic retry của bạn nên dùng nó thế nào?
**Mức độ:** `Mid-level`

Header này mang ước tính của chính server về thời điểm có lại capacity, đáng tin hơn mọi phỏng đoán; SDK chờ đúng khoảng đó trước các lần retry tự động. Retry sớm hơn chỉ phí thêm lượt thử. Không phải 429 nào cũng có header này: 429 do giới hạn chi tiêu không có retry-after và sẽ tiếp tục thất bại cho đến khi quyền truy cập được khôi phục, nên vẫn phải giới hạn số lần retry.

### #406. Tính năng chat của bạn gọi model qua SDK với cấu hình mặc định. Vì sao nên đặt timeout tường minh, và điều gì xảy ra khi timeout kích hoạt?
**Mức độ:** `Mid-level`

Theo mặc định, Python SDK chờ tối đa 10 phút, phù hợp cho xử lý batch chứ không phải cho người dùng đang nhìn biểu tượng loading. Hãy chọn timeout dựa trên ngân sách độ trễ của tính năng. SDK sẽ retry một request bị timeout trước khi ném lỗi timeout, nên cũng phải tính cả các lần thử đó, rồi bắt lỗi để hiển thị câu trả lời đã cache, một luồng đơn giản hơn hoặc một thông báo rõ ràng.

### #407. Một lời gọi model có timeout 20 giây và tối đa 3 lần thử. Thời gian chờ tệ nhất thực tế đối với người dùng là bao lâu?
**Mức độ:** `Mid-level`

Mỗi lần thử có đồng hồ riêng, nên trường hợp tệ nhất là timeout nhân với số lần thử, cộng thêm thời gian chờ giữa các lần. Các tầng xử lý còn làm nó tăng lên: nếu code của bạn retry 3 lần bao quanh một client cũng retry 3 lần, nhà cung cấp sẽ nhận tới 9 lần thử. Hãy tính timeout và số lần thử cùng nhau dựa trên ngân sách độ trễ.

### #408. Nhà cung cấp model ngừng hoạt động trong vài phút. Chính sách retry của bạn nên làm gì với một request tương tác?
**Mức độ:** `Mid-level`

Retry vô tận khiến một service đang chật vật tiếp tục quá tải và để người dùng chờ mà không có phản hồi nào. Một chính sách có giới hạn sẽ thất bại nhanh với một thông báo mà người dùng có thể hành động theo. Hãy ghi log các lần thử thất bại ban đầu ở mức thấp và chỉ ghi lần cuối cùng là error, để cảnh báo phản ánh lỗi thật chứ không phải những lần retry mà sau đó đã thành công.

### #409. Một response dừng với stop_reason max_tokens và content block cuối cùng của nó là một tool_use. Phản ứng đúng là gì?
**Mức độ:** `Mid-level`

Với text, có hai cách xử lý được: tiếp tục response trong một lượt mới, hoặc yêu cầu một câu trả lời ngắn hơn. Tool call thì khác: input của nó là một JSON object, và một nửa object thì không phải là lời gọi hợp lệ, nên cách khắc phục được tài liệu hướng dẫn là retry với nhiều chỗ hơn. Dù chọn cách nào, đừng bao giờ hiển thị text bị cắt như thể nó đã hoàn chỉnh.

### #410. API trả về HTTP 200 với stop_reason refusal. Ứng dụng của bạn nên xử lý response này thế nào?
**Mức độ:** `Mid-level`

Refusal đến từ các safety classifier bên trong một response thành công, không phải dưới dạng lỗi, nên code chỉ kiểm tra status sẽ coi nó là câu trả lời và có thể parse một phản hồi rỗng hoặc không đầy đủ. Gửi lại cùng input sẽ gặp lại đúng bước kiểm tra đó; các lựa chọn được tài liệu hướng dẫn là một model khác, thường có thể trả lời được, hoặc một request được diễn đạt lại.

### #411. Output JSON của model không vượt qua bước validation nghiệp vụ của bạn. Chiến lược sửa chữa hợp lý là gì?
**Mức độ:** `Mid-level`

Nói cho model biết chính xác điều gì đã sai sẽ cho nó thông tin cần thiết để tự sửa, điều mà gửi lại y nguyên không làm được. Mỗi lần thử tốn một lời gọi, nên vòng lặp phải có giới hạn, và sau lần cuối cùng ứng dụng chuyển sang giá trị mặc định, một người xử lý, hoặc một lỗi. Schema chỉ đảm bảo cấu trúc: các quy tắc nghiệp vụ vẫn cần bạn tự kiểm tra.

### #412. Một câu trả lời đang streaming bị cắt ngang giữa chừng do lỗi mạng. Làm sao để khôi phục mà không phải bắt đầu lại từ đầu?
**Mức độ:** `Mid-level`

Cách khôi phục được tài liệu hướng dẫn là lưu phần text dang dở và gửi một request mới yêu cầu model viết tiếp từ đó, đặt trong một user message với các model hiện tại vì prefill không được chấp nhận. Text được nối tiếp từ text block cuối cùng, nhưng block tool use và thinking không thể khôi phục một phần. SDK không retry lỗi khi stream đã bắt đầu.

### #413. Một tính năng bốn bước (trích xuất, làm giàu dữ liệu, tóm tắt, xuất bản) thất bại ở bước ba. Cách khôi phục vững chắc là gì?
**Mức độ:** `Mid-level`

Chạy lại từ đầu nghĩa là trả tiền lần nữa cho mọi lời gọi model đã thành công và lặp lại công việc của chúng. Lưu checkpoint kết quả của từng bước vào storage bền vững cho phép bất kỳ worker nào tiếp tục từ điểm tốt cuối cùng, và giữ chi phí của một lần lỗi chỉ giới hạn ở bước thực sự thất bại.

### #414. Một agent gọi một tool bọc quanh một API bên ngoài chậm chạp. Làm sao để API đó không làm treo cả cuộc hội thoại?
**Mức độ:** `Mid-level`

Model không bao giờ tự chạy tool của bạn; code của bạn chạy nó, nên một dependency chậm sẽ chặn vòng lặp cho đến khi code của bạn bỏ cuộc. Một timeout quanh tool call, đủ ngắn mà phần lớn lời gọi vẫn kịp thành công, biến tình trạng treo thành một kết quả thất bại. Khi được gửi lại dưới dạng tool result báo lỗi với thông điệp rõ ràng, nó cho phép model retry, thử cách khác, hoặc báo cho người dùng.

### #415. Tool send_email của một agent bị timeout, và code của bạn retry nó. Làm sao để tránh gửi email hai lần?
**Mức độ:** `Mid-level`

Timeout không có nghĩa là thất bại: service có thể đã xử lý request và chỉ mất response. Khi đó một lần retry sẽ lặp lại side effect. Một idempotency key, hoặc một bản ghi các hành động đã hoàn tất được kiểm tra trước, giúp lần thử thứ hai trở nên vô hại. Hướng dẫn cho model có ích nhưng không đảm bảo gì cả, và rủi ro còn đến từ chính code retry của bạn.

### #416. Nhà cung cấp model đang sập và trợ lý hỗ trợ của bạn không thể tạo câu trả lời. Graceful degradation trong trường hợp này trông như thế nào?
**Mức độ:** `Mid-level`

Degradation là một chế độ được lên kế hoạch, không phải một tai nạn: sản phẩm giữ được luồng thiết yếu thông qua một đường thay thế và nói thật rằng phần nào bị thu hẹp. Ẩn đi âm thầm khiến người dùng bối rối, còn một hàng đợi không có phản hồi thì để họ chờ đợi. Chế độ này nên tự động bật dựa trên tín hiệu monitoring và tắt khi dependency hồi phục.

### #417. Vì sao nên đặt một circuit breaker trước một nhà cung cấp model đang liên tục lỗi, thay vì chỉ dựa vào retry?
**Mức độ:** `Mid-level`

Retry giả định lỗi chỉ thoáng qua; breaker xử lý những lỗi kéo dài. Khi số lỗi vượt ngưỡng, nó mở và từ chối lời gọi ngay lập tức, tiết kiệm thread và thời gian của người dùng, sau đó cho một vài lời gọi thử đi qua (half-open) và đóng lại khi chúng thành công. Trong lúc mở, ứng dụng có thể trả về response mặc định hoặc response đã cache.

### #418. Một phiên chat dài đột nhiên nhận lỗi 400 invalid_request_error báo rằng prompt quá dài. Ứng dụng nên làm gì?
**Mức độ:** `Mid-level`

Khi riêng phần input đã vượt quá context window, API từ chối nó bằng lỗi 400 và SDK không retry, vì cùng request đó lần nào cũng thất bại. Phải có thứ gì đó rời khỏi context: tóm tắt các lượt đầu, xóa các tool result cũ, hoặc cắt bớt. Retry một lần sau khi thu gọn; nếu vẫn thất bại, hãy báo lỗi thay vì lặp lại. max_tokens chỉ giới hạn output.

### #419. 429 rate_limit_error và 529 overloaded_error khác nhau thế nào về nguyên nhân, và do đó bạn nên phản ứng ra sao?
**Mức độ:** `Mid-level`

429 liên quan đến tổ chức của bạn: giới hạn request hoặc token, lưu lượng tăng đột ngột, hoặc giới hạn chi tiêu, và thường kèm retry-after. 529 nghĩa là chính API đang tạm thời quá tải với mọi người dùng; cách bạn điều tiết traffic không gây ra nó, nên backoff và có thể chuyển sang model khác sẽ giúp ích, còn 429 được giải quyết bằng cách làm đều traffic của chính bạn.

### #420. Error handler của bạn bắt lỗi API gốc (base) của SDK trước, với RateLimitError và BadRequestError ở bên dưới. Điều gì sẽ sai?
**Mức độ:** `Mid-level`

Các handler được thử theo thứ tự, và một class cũng bắt luôn các subclass của nó, nên một handler tổng quát đặt đầu tiên sẽ nuốt mọi thứ. Hãy đặt trường hợp hẹp nhất lên trước: một error code cụ thể (như 429 do giới hạn chi tiêu), rồi đến status (429, 400), rồi lỗi kết nối, rồi đến nhánh bắt tất cả. Như vậy rate limit sẽ được retry còn bad request sẽ được sửa, không bị retry.

### #421. Một job chạy hằng đêm bắn hàng nghìn request tới model cùng lúc và phần lớn nhận 429. Thiết kế nào tốt hơn?
**Mức độ:** `Mid-level`

Hàng đợi tách việc tiếp nhận khỏi việc xử lý, nên một đợt bùng nổ trở thành phần tồn đọng được tiêu thụ với tốc độ mà giới hạn cho phép, thay vì một làn sóng lỗi cùng retry một lúc. Nhà cung cấp cũng giới hạn tốc độ tăng mức sử dụng, và khuyến nghị bắt đầu các job khối lượng lớn ở mức thấp và phân bổ request đều đặn. Với công việc có thể chờ, batch API là một lựa chọn khác.

### #422. Một lời gọi model thất bại trên production. Người dùng cuối nên thấy gì, và cái gì nên được ghi vào log?
**Mức độ:** `Mid-level`

Lỗi thô và stack trace làm lộ thông tin nội bộ và chẳng có ý nghĩa gì với người dùng, nên ứng dụng production hiển thị một thông báo dễ hiểu kèm việc cần làm tiếp theo. Chi tiết thuộc về log: HTTP status, loại lỗi, context của riêng bạn, và request ID mà mọi response từ API đều mang theo, đó là thứ bộ phận hỗ trợ cần để truy vết một request cụ thể.
