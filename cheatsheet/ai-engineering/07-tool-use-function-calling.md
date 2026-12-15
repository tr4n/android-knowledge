# 07. Tool Use (Function Calling)

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 21 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#123** (`Mid-level`) — Khi model quyết định gọi một client tool để tra cứu đơn hàng, thực tế ai chạy hàm tra cứu đó?
- **#124** (`Mid-level`) — Một định nghĩa custom tool cung cấp cho model những gì để nó quyết định khi nào và gọi tool như thế nào?
- **#125** (`Mid-level`) — Trong vòng lặp client tool, ứng dụng nên làm gì ngay khi nhận được response có stop_reason là tool_use?
- **#126** (`Mid-level`) — Model của bạn liên tục chọn nhầm giữa hai tool giống nhau. Tài liệu về tool use xếp thay đổi nào là quan trọng nhất?
- **#127** (`Mid-level`) — Một lượt assistant có hai block tool_use, nhưng request tiếp theo của bạn chỉ trả về tool_result cho một trong hai. Điều gì xảy ra?
- **#128** (`Mid-level`) — Model trả về ba block tool_use trong một lượt assistant. Nên gửi kết quả lại cho nó như thế nào?
- **#129** (`Mid-level`) — Lời gọi tới một payment API của tool bị timeout. Cách được khuyến nghị để báo lỗi này cho model là gì?
- **#130** (`Mid-level`) — Sự khác nhau giữa hai giá trị auto và any của tool_choice là gì?
- **#131** (`Mid-level`) — Một tool có strict đặt là true nhận được một order_id không tồn tại trong database của bạn. Tại sao strict mode không ngăn được điều này?
- **#132** (`Mid-level`) — Khác biệt chính giữa một client tool và một server tool như web search là gì?
- **#133** (`Mid-level`) — Ứng dụng của bạn gửi hai mươi định nghĩa tool trong mọi request, nhưng phần lớn các lượt không gọi tool nào. Điều này ảnh hưởng thế nào đến chi phí?
- **#134** (`Mid-level`) — Với tool_choice mặc định, model thường trả lời dựa trên trí nhớ thay vì gọi tool tìm kiếm của bạn. Cách khắc phục đầu tiên nên thử là gì?
- **#135** (`Mid-level`) — Người dùng hỏi thời tiết mà không nêu thành phố, và model gọi get_weather với một thành phố do nó tự chọn. Bạn nên xử lý thế nào?
- **#136** (`Mid-level`) — Tool get_customer của bạn trả về toàn bộ response thô của một CRM API nội bộ. Thiết kế nào tốt hơn?
- **#137** (`Mid-level`) — Một agent có các tool từ GitHub, Slack và Jira, trong đó vài tool thực hiện các tìm kiếm tương tự nhau. Cách đặt tên nào giúp model chọn đúng?
- **#138** (`Mid-level`) — Bạn đang bọc một pull request API có các endpoint create, review và merge. Hướng dẫn thiết kế tool ưu tiên cách nào?
- **#139** (`Mid-level`) — Ứng dụng của bạn quyết định không chạy lời gọi delete_file mà model yêu cầu, vì người dùng đã từ chối. Ứng dụng nên gửi lại gì?
- **#140** (`Mid-level`) — Một request dùng tool web search phía server trả về với stop_reason là pause_turn. Ứng dụng nên làm gì?
- **#141** (`Mid-level`) — Trước một block tool_use, model thường viết một câu như 'Để tôi kiểm tra giúp bạn'. Code của bạn nên xử lý phần text này thế nào?
- **#142** (`Mid-level`) — Một tool nhận một object filter lồng nhau với các chuỗi ngày tháng nhạy cảm với định dạng, và các lời gọi thường bị sai cấu trúc. Ngoài việc viết mô tả tốt hơn, bạn có thể thêm gì?
- **#143** (`Mid-level`) — Người phỏng vấn hỏi tool use của Claude tương ứng thế nào với APIs của các nhà cung cấp khác. Phát biểu nào chính xác?

---

## Câu hỏi & Câu trả lời nhanh

### #123. Khi model quyết định gọi một client tool để tra cứu đơn hàng, thực tế ai chạy hàm tra cứu đó?
**Mức độ:** `Mid-level`

Model không bao giờ tự chạy bất cứ thứ gì: nó tạo ra một block tool_use gồm tên và đối số, rồi code của bạn thực hiện thao tác và gửi lại một tool_result. Model chỉ thấy schema bạn cung cấp và kết quả bạn trả về, không bao giờ thấy phần cài đặt của bạn. Server tool là ngoại lệ, vì nhà cung cấp chạy chúng.

### #124. Một định nghĩa custom tool cung cấp cho model những gì để nó quyết định khi nào và gọi tool như thế nào?
**Mức độ:** `Mid-level`

Một tool gồm tên, phần mô tả nó làm gì và khi nào nên dùng, cùng một input_schema dạng JSON Schema liệt kê các tham số. Nhà cung cấp không bao giờ nhận code hay endpoint của một client tool. Có những phần tùy chọn như input examples, nhưng schema mô tả input, không mô tả thứ mà hàm trả về.

### #125. Trong vòng lặp client tool, ứng dụng nên làm gì ngay khi nhận được response có stop_reason là tool_use?
**Mức độ:** `Mid-level`

Vòng lặp như sau: gửi request kèm tools, nhận stop_reason tool_use, chạy từng tool, rồi gửi request mới gồm các message trước đó, nội dung assistant giữ nguyên, và một user message chứa các block tool_result. Lặp lại khi stop_reason vẫn là tool_use. API là stateless, nên không có gì từ các lượt trước được lưu lại cho bạn.

### #126. Model của bạn liên tục chọn nhầm giữa hai tool giống nhau. Tài liệu về tool use xếp thay đổi nào là quan trọng nhất?
**Mức độ:** `Mid-level`

Tài liệu coi mô tả chi tiết là yếu tố quan trọng nhất, vượt xa các yếu tố khác, đối với hiệu quả của tool: tool làm gì, khi nào nên và không nên dùng, mỗi tham số có nghĩa gì, và các lưu ý của nó. Với trường hợp chọn nhầm, lời khuyên khắc phục là phân biệt các tool theo thời điểm nên dùng, chứ không chỉ theo việc chúng làm gì.

### #127. Một lượt assistant có hai block tool_use, nhưng request tiếp theo của bạn chỉ trả về tool_result cho một trong hai. Điều gì xảy ra?
**Mức độ:** `Mid-level`

Mỗi tool_result mang tool_use_id của lời gọi mà nó trả lời, và kết quả được ghép theo đó chứ không theo thứ tự. Mỗi block tool_use cần kết quả riêng trong user message kế tiếp; nếu không, API từ chối request với lỗi cho biết có id tool_use không có block tool_result đi ngay sau.

### #128. Model trả về ba block tool_use trong một lượt assistant. Nên gửi kết quả lại cho nó như thế nào?
**Mức độ:** `Mid-level`

Trả về một tool_result cho mỗi block tool_use, tất cả trong user message kế tiếp, mỗi cái được ghép theo tool_use_id và đặt trước mọi phần text. API không quy định thứ tự thực thi, nên các lời gọi có thể chạy đồng thời. Tách kết quả ra nhiều message sẽ phá vỡ định dạng và khiến model ngừng gọi tool song song.

### #129. Lời gọi tới một payment API của tool bị timeout. Cách được khuyến nghị để báo lỗi này cho model là gì?
**Mức độ:** `Mid-level`

Với is_error true và một thông báo có tính hướng dẫn, chẳng hạn báo timeout kèm gợi ý thử lại sau, model có thể gọi lại tool, thử cách khác hoặc báo cho người dùng. Một thông báo chung chung như failed khiến model phải đoán. Vì model có thể thử lại, vòng lặp nên giới hạn số lần thử lại cho phép.

### #130. Sự khác nhau giữa hai giá trị auto và any của tool_choice là gì?
**Mức độ:** `Mid-level`

auto là mặc định và để model tự chọn; any buộc phải gọi một tool nào đó, tool buộc gọi một tool có tên cụ thể, còn none chặn mọi lời gọi. Không phải model hay cấu hình nào cũng chấp nhận việc ép gọi tool, và một response bị ép sẽ bắt đầu ngay bằng lời gọi tool, không có text hay thinking trước đó.

### #131. Một tool có strict đặt là true nhận được một order_id không tồn tại trong database của bạn. Tại sao strict mode không ngăn được điều này?
**Mức độ:** `Mid-level`

Strict tool use ràng buộc quá trình sampling để input tuân theo input_schema và tên tool hợp lệ: đúng kiểu, có đủ các trường bắt buộc. Việc một identifier có tồn tại không, một ngày có nằm trong tương lai không, hay người dùng có được phép đụng vào bản ghi đó không là business rule, nên handler vẫn phải kiểm tra và trả về kết quả is_error khi có điều kiện không thỏa.

### #132. Khác biệt chính giữa một client tool và một server tool như web search là gì?
**Mức độ:** `Mid-level`

Với client tool, kể cả những tool có schema do nhà cung cấp công bố như bash hay text editor, response dừng ở tool_use và code của bạn trả về tool_result. Server tool như web search hay code execution chạy trong một vòng lặp ở phía nhà cung cấp, nên bạn không bao giờ phải tạo tool_result cho chúng; một số còn tính thêm phí theo mức sử dụng.

### #133. Ứng dụng của bạn gửi hai mươi định nghĩa tool trong mọi request, nhưng phần lớn các lượt không gọi tool nào. Điều này ảnh hưởng thế nào đến chi phí?
**Mức độ:** `Mid-level`

Cách tính giá của tool use tính tham số tools vào input token, và API còn thêm một system prompt dành cho tool use mỗi khi có tools. Vì API là stateless, toàn bộ phần này được gửi lại và tính phí ở mỗi lượt. Do đó một danh sách tool dài tốn chi phí ở mọi request và lấp đầy context window, đó là lý do nên giữ bề mặt tool nhỏ gọn.

### #134. Với tool_choice mặc định, model thường trả lời dựa trên trí nhớ thay vì gọi tool tìm kiếm của bạn. Cách khắc phục đầu tiên nên thử là gì?
**Mức độ:** `Mid-level`

Với auto, model gọi tool khi yêu cầu khớp với một khả năng đã được mô tả và câu trả lời chưa có sẵn trong context, còn không thì trả lời trực tiếp. Tài liệu cho biết ranh giới này có thể điều chỉnh từ system prompt: một chỉ dẫn nhẹ sẽ tăng việc dùng tool, một chỉ dẫn mạnh hơn sẽ đẩy xa hơn nữa. Việc ép gọi tool không khả dụng trên mọi model.

### #135. Người dùng hỏi thời tiết mà không nêu thành phố, và model gọi get_weather với một thành phố do nó tự chọn. Bạn nên xử lý thế nào?
**Mức độ:** `Mid-level`

Khi prompt thiếu một tham số bắt buộc, model có thể hỏi lại hoặc tự suy ra một giá trị hợp lý, và tài liệu cho biết việc hỏi lại không được đảm bảo, nhất là với prompt mơ hồ hoặc model nhỏ hơn. Strict mode chỉ ép buộc cấu trúc của schema, nên một thành phố bị đoán vẫn vượt qua được. Việc prompt cho model suy nghĩ trước khi gọi và hỏi các giá trị còn thiếu sẽ giúp ích.

### #136. Tool get_customer của bạn trả về toàn bộ response thô của một CRM API nội bộ. Thiết kế nào tốt hơn?
**Mức độ:** `Mid-level`

Tài liệu khuyên nên trả về response giàu tín hiệu: identifier có ngữ nghĩa và ổn định như slug hay UUIDs thay vì tham chiếu nội bộ khó hiểu, và chỉ những trường model cần để suy luận cho bước tiếp theo. Một response cồng kềnh làm lãng phí context, bị tính phí lại ở mọi lượt sau, và khiến model khó nhận ra điều gì quan trọng.

### #137. Một agent có các tool từ GitHub, Slack và Jira, trong đó vài tool thực hiện các tìm kiếm tương tự nhau. Cách đặt tên nào giúp model chọn đúng?
**Mức độ:** `Mid-level`

Khi các tool trải rộng trên nhiều service, tài liệu khuyên thêm tiền tố service vào tên, giúp việc chọn tool không bị mơ hồ khi thư viện tool lớn dần, và điều này càng quan trọng hơn khi tool được tìm ra thông qua tìm kiếm. Hướng dẫn khắc phục sự cố của tài liệu cũng liệt kê việc trùng tên trong danh sách tool là một nguyên nhân khiến model không bao giờ gọi đúng tool mong muốn.

### #138. Bạn đang bọc một pull request API có các endpoint create, review và merge. Hướng dẫn thiết kế tool ưu tiên cách nào?
**Mức độ:** `Mid-level`

Tài liệu gợi ý gộp các thao tác liên quan, ví dụ một tool pull request duy nhất có tham số action thay vì các tool create, review và merge riêng biệt. Ít tool hơn nhưng mạnh hơn giúp bề mặt tool dễ định hướng hơn và tốn ít token định nghĩa hơn, trong khi phản chiếu từng endpoint sẽ nhân lên các lựa chọn gần như giống hệt nhau.

### #139. Ứng dụng của bạn quyết định không chạy lời gọi delete_file mà model yêu cầu, vì người dùng đã từ chối. Ứng dụng nên gửi lại gì?
**Mức độ:** `Mid-level`

Mỗi block tool_use cần một tool_result tương ứng trong user message kế tiếp, kể cả những lời gọi bạn chọn không chạy. Trả về một tool_result với is_error true và lời giải thích ngắn gọn giúp hội thoại vẫn hợp lệ và cho model biết chuyện gì đã xảy ra, để nó có thể chọn hướng khác hoặc giải thích tình huống cho người dùng.

### #140. Một request dùng tool web search phía server trả về với stop_reason là pause_turn. Ứng dụng nên làm gì?
**Mức độ:** `Mid-level`

Nhà cung cấp chạy server tool trong vòng lặp riêng của họ, vòng lặp này có giới hạn số lần lặp. Khi một lượt dài chạm tới giới hạn đó, response kết thúc bằng pause_turn và công việc chưa hoàn tất. Bạn gửi lại hội thoại với nội dung assistant bị tạm dừng giữ nguyên và cùng các tool đó, đồng thời giới hạn số lần tiếp tục. Thêm một user message sẽ kết thúc lượt đang tạm dừng và có thể gây lỗi.

### #141. Trước một block tool_use, model thường viết một câu như 'Để tôi kiểm tra giúp bạn'. Code của bạn nên xử lý phần text này thế nào?
**Mức độ:** `Mid-level`

Model thường bình luận về việc nó sắp làm trước khi gọi tool, và cách diễn đạt thay đổi. Tài liệu khuyên nên xử lý phần này như mọi text khác của assistant và không dựa vào quy ước định dạng. Code đưa ra quyết định dựa trên stop_reason và các block tool_use có cấu trúc. Khi lời gọi bị ép buộc, response hoàn toàn không có phần mở đầu.

### #142. Một tool nhận một object filter lồng nhau với các chuỗi ngày tháng nhạy cảm với định dạng, và các lời gọi thường bị sai cấu trúc. Ngoài việc viết mô tả tốt hơn, bạn có thể thêm gì?
**Mức độ:** `Mid-level`

Với các tool phức tạp có object lồng nhau, tham số tùy chọn hoặc giá trị nhạy cảm với định dạng, tài liệu gợi ý thêm input examples bên cạnh schema. Mỗi ví dụ phải hợp lệ theo input_schema, và mỗi ví dụ đều làm tăng input token ở mọi request. Mô tả vẫn là ưu tiên hàng đầu; ví dụ giúp cấu trúc mong đợi trở nên cụ thể và cho thấy khi nào nên dùng các trường tùy chọn.

### #143. Người phỏng vấn hỏi tool use của Claude tương ứng thế nào với APIs của các nhà cung cấp khác. Phát biểu nào chính xác?
**Mức độ:** `Mid-level`

OpenAI và Google gọi nó là function calling. Google mô tả tool là các function declaration gồm tên, mô tả và tham số, và nói rõ model không thực thi hàm. OpenAI trả về một function call với call_id và đối số JSON, được trả lời bằng một output mang cùng call_id đó. Vòng lặp giống hệt nhau: yêu cầu, chạy, trả về.
