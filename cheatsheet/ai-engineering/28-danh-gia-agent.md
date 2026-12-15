# 28. Đánh giá agent

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 21
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#573** (`Senior`) — Vì sao đánh giá một agent lại khó hơn đánh giá một phản hồi đơn lẻ của model cho một prompt cố định?
- **#574** (`Senior`) — Một agent sửa bug bằng một chuỗi tool call khác với lần chạy tham chiếu của bạn. Eval thường nên chấm nó thế nào?
- **#575** (`Senior`) — Một agent hỗ trợ khách hàng phải hành xử đúng mỗi lần người dùng hỏi. Metric nào trên k lần thử quan trọng nhất?
- **#576** (`Senior`) — Trong một agent eval, transcript và outcome khác nhau thế nào?
- **#577** (`Senior`) — Transcript của một agent du lịch kết thúc bằng 'chuyến bay của bạn đã được đặt'. Grader nên kiểm tra gì để tính tác vụ là pass?
- **#578** (`Senior`) — Nếu chấm điểm theo outcome được ưu tiên cho agent, thì khi nào việc kiểm tra chính transcript vẫn đáng giá?
- **#579** (`Senior`) — Với một agent hỗ trợ xử lý hoàn tiền, cách thiết lập chấm điểm nào trên một tác vụ bao quát được nhiều điều quan trọng nhất?
- **#580** (`Senior`) — Eval năng lực và eval regression nên khác nhau thế nào về tỷ lệ pass kỳ vọng, và tác vụ di chuyển giữa chúng ra sao?
- **#581** (`Senior`) — Các lần thử của cùng một tác vụ dùng chung một container không bao giờ được reset. Điều này gây rủi ro gì cho kết quả?
- **#582** (`Senior`) — Điều gì khiến một tác vụ agent eval được viết đủ tốt để tin vào kết luận pass hay thất bại của nó?
- **#583** (`Senior`) — Một tác vụ mới không có lần pass nào qua một trăm lần thử của một agent có năng lực. Bạn nên điều tra điều gì trước?
- **#584** (`Senior`) — Một eval về việc khi nào agent nên tìm kiếm web chỉ chứa các prompt cần tìm kiếm. Rủi ro là gì?
- **#585** (`Senior`) — Một tác vụ hỗ trợ yêu cầu chẩn đoán vấn đề, xác minh khách hàng và thực hiện hoàn tiền. Tại sao nên dùng điểm một phần?
- **#586** (`Senior`) — Một tác vụ coding chỉ được chấm bằng cách kiểm tra lệnh chạy test có thoát với trạng thái thành công không. Điều này có thể sai ở đâu?
- **#587** (`Senior`) — Tỷ lệ pass của agent giảm sau một thay đổi. Tại sao nên đọc một mẫu transcript thất bại trước khi sửa agent?
- **#588** (`Senior`) — Bộ eval năng lực của bạn giờ gần như pass toàn bộ với mọi phiên bản agent bạn thử. Điều này có nghĩa là gì?
- **#589** (`Senior`) — Làm sao đánh giá một agent hỗ trợ trên toàn bộ cuộc hội thoại nhiều lượt mà không cần người gõ từng câu trả lời?
- **#590** (`Senior`) — Tại sao eval nên chạy agent với cùng prompt, tool và thiết lập harness như production?
- **#591** (`Senior`) — Hai phiên bản agent pass cùng một tỷ lệ tác vụ. Dữ liệu eval nào giúp quyết định nên ship phiên bản nào?
- **#592** (`Senior`) — Bạn nên chấm điểm một agent nghiên cứu mở thế nào khi các báo cáo của nó không có một đáp án đúng duy nhất?
- **#593** (`Senior`) — Eval-driven development nghĩa là gì khi xây dựng một năng lực mới cho agent?

---

## Câu hỏi & Câu trả lời nhanh

### #573. Vì sao đánh giá một agent lại khó hơn đánh giá một phản hồi đơn lẻ của model cho một prompt cố định?
**Mức độ:** `Senior`

Agent gọi tool, sửa đổi môi trường và thích ứng qua các lượt, nên một bước sai ở đầu sẽ lan sang mọi thứ phía sau. Sự biến thiên giữa các lần chạy không phải chỉ agent mới có: phản hồi đơn lẻ cũng thay đổi, đó là lý do các eval dùng nhiều lần thử. Thực tế, tool call và trạng thái cuối thường lại là những thứ dễ kiểm tra bằng code nhất.

### #574. Một agent sửa bug bằng một chuỗi tool call khác với lần chạy tham chiếu của bạn. Eval thường nên chấm nó thế nào?
**Mức độ:** `Senior`

Thường thì nên chấm những gì agent tạo ra, chứ không phải con đường nó đã đi. Bắt buộc một thứ tự bước cụ thể khiến test trở nên mong manh, vì các agent có năng lực thường xuyên tìm ra những cách hợp lệ mà người thiết kế eval không lường trước, và những cách đó sẽ bị đánh trượt dù đã giải quyết được vấn đề.

### #575. Một agent hỗ trợ khách hàng phải hành xử đúng mỗi lần người dùng hỏi. Metric nào trên k lần thử quan trọng nhất?
**Mức độ:** `Senior`

pass@k phù hợp với những công cụ mà chỉ cần một câu trả lời tốt trong số nhiều lần, chẳng hạn đề xuất các giải pháp ứng viên. Người dùng gặp một agent hỗ trợ chỉ thấy một lần thử duy nhất, nên tính nhất quán mới quan trọng, và pass^k đo đúng điều đó. Ngay cả tỷ lệ thành công mỗi lần thử khá cao cũng cho ra xác suất thấp hơn nhiều để nhiều lần thử liên tiếp đều thành công.

### #576. Trong một agent eval, transcript và outcome khác nhau thế nào?
**Mức độ:** `Senior`

Một tác vụ là một bài test với input và tiêu chí thành công, một lần thử là một lần thực hiện tác vụ đó, và grader là logic chấm điểm một khía cạnh nào đó của lần thử. Transcript, còn gọi là trace hay trajectory, chứa output, tool call, quá trình suy luận và các kết quả trung gian. Điểm số do grader tạo ra, nó không phải là bản thân outcome.

### #577. Transcript của một agent du lịch kết thúc bằng 'chuyến bay của bạn đã được đặt'. Grader nên kiểm tra gì để tính tác vụ là pass?
**Mức độ:** `Senior`

Những gì agent nói chỉ là một lời khẳng định, không phải bằng chứng. Một tool call có thể thất bại, được gọi với thông tin sai, hoặc không hề diễn ra trong khi câu trả lời vẫn nghe rất chắc chắn. Kiểm tra database mới xác nhận được việc đặt chỗ thực sự tồn tại. Một model judge chỉ đọc cuộc hội thoại sẽ thừa hưởng đúng điểm mù của chính transcript.

### #578. Nếu chấm điểm theo outcome được ưu tiên cho agent, thì khi nào việc kiểm tra chính transcript vẫn đáng giá?
**Mức độ:** `Senior`

Một số yêu cầu nằm ở quy trình, không nằm ở trạng thái cuối: một khoản hoàn tiền đã đến đúng tài khoản vẫn là thất bại nếu danh tính khách hàng chưa bao giờ được xác minh, hoặc nếu một tool được gọi với số tiền vượt quá chính sách. Grader dựa trên code có thể kiểm tra các tool call, tham số của chúng và các metric của transcript như số lượt mà không áp đặt cả một lộ trình.

### #579. Với một agent hỗ trợ xử lý hoàn tiền, cách thiết lập chấm điểm nào trên một tác vụ bao quát được nhiều điều quan trọng nhất?
**Mức độ:** `Senior`

Thành công của một agent hội thoại có nhiều chiều: vấn đề đã được giải quyết chưa, có hiệu quả không, tương tác có tốt không. Mỗi chiều cần grader phù hợp với nó: code tất định cho trạng thái, rubric cho chất lượng mang tính chủ quan, ràng buộc transcript cho số lượt. Sau đó có thể kết hợp các điểm số bằng trọng số, bằng cách yêu cầu tất cả đều pass, hoặc kết hợp cả hai.

### #580. Eval năng lực và eval regression nên khác nhau thế nào về tỷ lệ pass kỳ vọng, và tác vụ di chuyển giữa chúng ra sao?
**Mức độ:** `Senior`

Eval năng lực trả lời câu hỏi agent làm tốt được những gì và nên cho team một ngọn đồi để leo, nên tỷ lệ pass ban đầu thấp là điều được dự kiến. Eval regression trả lời câu hỏi agent có còn làm được những gì nó từng làm không, nên nó cần luôn ở gần mức pass toàn bộ. Khi các tác vụ năng lực pass một cách nhất quán, chúng được đưa vào bộ regression chạy liên tục để phát hiện drift.

### #581. Các lần thử của cùng một tác vụ dùng chung một container không bao giờ được reset. Điều này gây rủi ro gì cho kết quả?
**Mức độ:** `Senior`

Context window mới không có nghĩa là môi trường mới. Anthropic từng quan sát thấy một agent có được lợi thế không công bằng nhờ đọc lịch sử git do các lần thử trước để lại. Trạng thái dùng chung cũng có thể làm hỏng mọi lần thử sau cùng một lúc, chẳng hạn ổ đĩa bị đầy, khiến các lần thất bại không còn độc lập và điểm số không còn đo agent nữa.

### #582. Điều gì khiến một tác vụ agent eval được viết đủ tốt để tin vào kết luận pass hay thất bại của nó?
**Mức độ:** `Senior`

Nếu các chuyên gia bất đồng về việc một lần thử có pass hay không, tác vụ đó đang đo sự mơ hồ chứ không phải agent. Một lời giải đã biết là chạy được chứng minh rằng môi trường, tool và grader cho phép thành công. Mọi thứ grader kiểm tra đều nên được nêu trong tác vụ, nếu không agent sẽ thất bại chỉ vì không đoán ra một yêu cầu không được viết ra.

### #583. Một tác vụ mới không có lần pass nào qua một trăm lần thử của một agent có năng lực. Bạn nên điều tra điều gì trước?
**Mức độ:** `Senior`

Qua nhiều lần thử, một agent có năng lực gần như luôn thành công ít nhất một lần trên một tác vụ giải được, nên việc không có lần thành công nào thường cho thấy tác vụ bị lỗi. Nguyên nhân điển hình là spec có thể hiểu theo nhiều cách, setup không tái tạo được, hoặc grader từ chối một câu trả lời đúng, chẳng hạn một con số có ít chữ số thập phân hơn con số được kỳ vọng.

### #584. Một eval về việc khi nào agent nên tìm kiếm web chỉ chứa các prompt cần tìm kiếm. Rủi ro là gì?
**Mức độ:** `Senior`

Một tập dữ liệu một chiều cho phép bạn tối ưu để kích hoạt một hành vi trong khi việc kích hoạt quá mức không được đo. Một tập cân bằng bao gồm cả trường hợp hành vi nên xảy ra và trường hợp không nên. Với tìm kiếm web, thách thức là ngăn model tìm kiếm khi không nên, đồng thời giữ được khả năng nghiên cứu sâu rộng của nó.

### #585. Một tác vụ hỗ trợ yêu cầu chẩn đoán vấn đề, xác minh khách hàng và thực hiện hoàn tiền. Tại sao nên dùng điểm một phần?
**Mức độ:** `Senior`

Với cách chấm được ăn cả ngã về không, một agent xác định được vấn đề và xác minh khách hàng nhưng thất bại ở bước hoàn tiền sẽ có điểm bằng agent thất bại ngay lập tức. Điểm một phần giữ cho khác biệt đó được nhìn thấy, nên những cải thiện trên các tác vụ dài hiện ra trước khi đạt thành công trọn vẹn. Nó không thay thế việc kiểm tra trạng thái hay chạy nhiều lần thử lặp lại.

### #586. Một tác vụ coding chỉ được chấm bằng cách kiểm tra lệnh chạy test có thoát với trạng thái thành công không. Điều này có thể sai ở đâu?
**Mức độ:** `Senior`

Một grader chỉ mạnh bằng những gì nó kiểm tra. Nếu phép kiểm tra có thể được thỏa mãn qua một kẽ hở ngoài ý muốn, một agent hướng mục tiêu có thể tìm ra nó. Grader nên chống được các cách lách để việc pass thực sự đòi hỏi giải quyết vấn đề, ví dụ chạy các test giữ riêng mà agent không thể sửa đổi, hoặc kiểm tra những file nào đã thay đổi.

### #587. Tỷ lệ pass của agent giảm sau một thay đổi. Tại sao nên đọc một mẫu transcript thất bại trước khi sửa agent?
**Mức độ:** `Senior`

Điểm số cho biết có thứ gì đó thất bại, chứ không cho biết vì sao. Grader có thể sai: quá cứng nhắc, cấu hình sai, hoặc không biết đến một cách làm hợp lệ. Chỉ có đọc transcript và kết quả chấm từ nhiều lần thử mới cho thấy agent mắc lỗi hay eval đã từ chối một kết quả tốt, và sửa agent vì một bug của grader là phí công.

### #588. Bộ eval năng lực của bạn giờ gần như pass toàn bộ với mọi phiên bản agent bạn thử. Điều này có nghĩa là gì?
**Mức độ:** `Senior`

Bão hòa xảy ra khi agent pass mọi tác vụ giải được, không còn chỗ để đo mức cải thiện. Khi đó, những tiến bộ thực sự về năng lực trông như không có thay đổi gì. Bộ eval vẫn giữ giá trị như một phép kiểm tra regression, nhưng để thúc đẩy tiến bộ tiếp theo cần những tác vụ mới, khó hơn, phản ánh những gì agent chưa làm được một cách ổn định.

### #589. Làm sao đánh giá một agent hỗ trợ trên toàn bộ cuộc hội thoại nhiều lượt mà không cần người gõ từng câu trả lời?
**Mức độ:** `Senior`

Khác với hầu hết các eval, eval hội thoại thường cần một model thứ hai mô phỏng người dùng, vì lượt tiếp theo của người dùng phải phản ứng với những gì agent vừa nói. Một kịch bản phát lại sẽ hỏng ngay khi agent đi một hướng khác nhưng hợp lệ. Kết quả sau đó được chấm dựa trên mức độ giải quyết vấn đề, hiệu quả và chất lượng tương tác.

### #590. Tại sao eval nên chạy agent với cùng prompt, tool và thiết lập harness như production?
**Mức độ:** `Senior`

Harness đánh giá chạy các tác vụ, ghi lại các bước và chấm kết quả; harness của agent là thứ cho phép model hành động. Đánh giá một agent nghĩa là đánh giá model và harness của agent hoạt động cùng nhau, nên eval chỉ có ý nghĩa nếu agent bên trong nó hành xử giống agent mà người dùng nhận được. Dù vậy, eval vẫn nên chạy trong môi trường cô lập, không phải trên hệ thống thật.

### #591. Hai phiên bản agent pass cùng một tỷ lệ tác vụ. Dữ liệu eval nào giúp quyết định nên ship phiên bản nào?
**Mức độ:** `Senior`

Tỷ lệ thành công che giấu cách agent đi đến đó. Theo dõi độ trễ, lượng token sử dụng, chi phí mỗi tác vụ và tỷ lệ lỗi trên một bộ tác vụ tĩnh sẽ cho ra các baseline, nhờ đó một phiên bản giải cùng các tác vụ với ít lượt và ít token hơn sẽ hiện ra là rẻ hơn và nhanh hơn. pass@k đo độ tin cậy qua nhiều lần thử, không đo chi phí.

### #592. Bạn nên chấm điểm một agent nghiên cứu mở thế nào khi các báo cáo của nó không có một đáp án đúng duy nhất?
**Mức độ:** `Senior`

Chất lượng nghiên cứu phụ thuộc vào ngữ cảnh, nên nó được chia thành các chiều có thể kiểm tra: các khẳng định có được nguồn trích dẫn hỗ trợ không, các dữ kiện bắt buộc có mặt không, các nguồn có đáng tin không. Rubric dựa trên model xử lý được loại output mở này, nhưng phải được hiệu chỉnh theo đánh giá của chuyên gia con người thì mới đáng tin. Số lượng trích dẫn không nói lên gì về việc khẳng định có được hỗ trợ hay không.

### #593. Eval-driven development nghĩa là gì khi xây dựng một năng lực mới cho agent?
**Mức độ:** `Senior`

Giống như test-driven development, các tác vụ được viết trước và nêu rõ thế nào là xong. Bộ eval bắt đầu với tỷ lệ pass thấp và team làm việc cho đến khi nó tăng lên, biến một mục tiêu mơ hồ thành một mục tiêu đo lường được. Chặn merge dựa trên một bộ eval là regression testing, một thực hành khác nhằm bảo vệ những gì vốn đã hoạt động.
