# 17. Đánh giá LLM

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#337** (`Mid-level`) — Trong kỹ thuật LLM, một eval tối thiểu gồm những gì?
- **#338** (`Mid-level`) — Trợ lý hỗ trợ khách hàng của bạn phải trả lời với giọng lịch sự, đồng cảm, và bạn cần chấm điểm hàng nghìn câu trả lời. Grader nào phù hợp nhất?
- **#339** (`Mid-level`) — Chấm điểm bằng code, bằng model và bằng con người so với nhau thế nào trong một eval LLM?
- **#340** (`Mid-level`) — Tiêu chí thành công nào cho một sentiment classifier là hữu ích nhất để xây dựng eval xung quanh?
- **#341** (`Mid-level`) — Sau khi thay đổi prompt, một developer nói output trông tốt hơn trên ba ví dụ họ đã thử. Vì sao như vậy là chưa đủ để ship?
- **#342** (`Mid-level`) — Bạn đang xây dựng bộ test đầu tiên cho một trợ lý định tuyến ticket. Nguồn case nào cho ra bộ test hữu ích nhất?
- **#343** (`Mid-level`) — Với tác vụ nào thì một grader dựa trên code như so khớp chính xác hoặc so khớp cụm từ khóa là đủ khi dùng riêng?
- **#344** (`Mid-level`) — Chỉ dẫn nào giúp một rubric cho LLM judge hiệu quả nhất?
- **#345** (`Mid-level`) — Trước khi dùng một LLM judge để chấm hàng nghìn output, bạn nên làm gì để biết các kết luận của nó có đáng tin không?
- **#346** (`Mid-level`) — Vì sao để model judge suy luận trước khi đưa ra kết luận lại cải thiện việc chấm điểm ở các case khó?
- **#347** (`Mid-level`) — Một LLM gắn cờ tin nhắn lừa đảo, chiếm 2% bộ test của bạn, nhưng nó gán nhãn mọi tin nhắn là hợp lệ. Accuracy che giấu điều gì?
- **#348** (`Mid-level`) — Vì sao nên báo cáo riêng tính đúng đắn, giọng điệu, định dạng, latency và chi phí thay vì gộp chúng vào một điểm chất lượng tổng?
- **#349** (`Mid-level`) — Team của bạn chuyển ứng dụng sang một phiên bản model mới hơn. Điều gì cần diễn ra trước khi thay đổi này được ship?
- **#350** (`Mid-level`) — Một test case đã pass một lần sau khi bạn thay đổi prompt. Vì sao chạy nó nhiều lần và báo cáo tỉ lệ pass lại cho nhiều thông tin hơn?
- **#351** (`Mid-level`) — Bạn tinh chỉnh một prompt cho đến khi nó đạt điểm tốt trên 200 test case của mình. Vì sao nên báo cáo kết quả cuối cùng trên một tập riêng mà bạn chưa từng tinh chỉnh theo?
- **#352** (`Mid-level`) — Nhóm case bổ sung nào bao quát tốt nhất các edge case đáng thêm vào một eval hỗ trợ khách hàng?
- **#353** (`Mid-level`) — Bạn có thể chấm tay cẩn thận 30 output hoặc chấm tự động 1.000 output với một grader nhiễu hơn một chút. Thường thì lựa chọn nào tốt hơn?
- **#354** (`Mid-level`) — Khi so sánh hai phiên bản prompt bằng một LLM judge, vì sao nên hỏi output nào trong hai output tốt hơn thay vì chấm từng output trên thang 1 đến 10?
- **#355** (`Mid-level`) — Bạn dùng một model để tạo ra hàng trăm input test tổng hợp (synthetic) trước khi ra mắt. Rủi ro chính cần chú ý là gì?
- **#356** (`Mid-level`) — Một LLM judge đưa ra kết luận không nhất quán và ưu ái những câu trả lời dài, trau chuốt. Thay đổi nào giải quyết được cả hai vấn đề?
- **#357** (`Mid-level`) — Judge của bạn chấm độ chính xác, giọng điệu và độ đầy đủ trong một lần gọi, và đôi khi bịa ra kết luận khi thiếu tài liệu nguồn. Điều gì giúp ích?
- **#358** (`Mid-level`) — Một người dùng báo một câu trả lời sai trong production và bạn sửa prompt. Thói quen nào giúp bug đó không quay lại mà không ai hay biết?

---

## Câu hỏi & Câu trả lời nhanh

### #337. Trong kỹ thuật LLM, một eval tối thiểu gồm những gì?
**Mức độ:** `Mid-level`

Một eval ghép các input test với một phương pháp chấm điểm để có thể chạy lại cùng phép đo sau mỗi thay đổi. Benchmark công khai đo một model trên tác vụ của người khác, không phải hệ thống của bạn trên tác vụ của bạn, còn việc đọc vài output thì không lặp lại được và cũng không so sánh được giữa các phiên bản prompt.

### #338. Trợ lý hỗ trợ khách hàng của bạn phải trả lời với giọng lịch sự, đồng cảm, và bạn cần chấm điểm hàng nghìn câu trả lời. Grader nào phù hợp nhất?
**Mức độ:** `Mid-level`

Giọng điệu là một phán đoán tinh tế mà các quy tắc không nắm bắt được, và khối lượng lớn khiến việc đọc tay toàn bộ là không khả thi. Grader dựa trên model nhanh, linh hoạt và mở rộng được, nhưng cần được kiểm tra độ tin cậy trên một mẫu trước khi tin dùng. Một danh sách từ sẽ bỏ sót những câu trả lời lạnh lùng hoặc gạt đi mà không chứa từ thô lỗ nào.

### #339. Chấm điểm bằng code, bằng model và bằng con người so với nhau thế nào trong một eval LLM?
**Mức độ:** `Mid-level`

Kiểm tra bằng code nhanh, rẻ và tái lập được nhưng dễ vỡ khi một câu trả lời hợp lệ được diễn đạt khác đi. Review bằng con người xử lý được mọi sắc thái nhưng chậm và tốn kém, nên chỉ dành cho những gì không cách nào khác đánh giá được. Grader dựa trên model thêm sự linh hoạt ở quy mô lớn nhưng không tất định và tốn một lần gọi model cho mỗi lần chấm.

### #340. Tiêu chí thành công nào cho một sentiment classifier là hữu ích nhất để xây dựng eval xung quanh?
**Mức độ:** `Mid-level`

Một tiêu chí tốt phải cụ thể, đo lường được, khả thi và phù hợp. 'Người dùng hài lòng' và 'trông có vẻ đúng' không thể đo lặp lại được, còn điểm tuyệt đối với mỉa mai và cảm xúc lẫn lộn là không khả thi, vì ngay cả người gán nhãn cũng bất đồng ở những trường hợp như vậy. Mục tiêu nên dựa trên baseline, các thí nghiệm trước đó hoặc kiến thức chuyên gia.

### #341. Sau khi thay đổi prompt, một developer nói output trông tốt hơn trên ba ví dụ họ đã thử. Vì sao như vậy là chưa đủ để ship?
**Mức độ:** `Mid-level`

Output thay đổi giữa các lần chạy, và vài ví dụ do chính người viết thay đổi chọn ra không nói lên gì về vô số input mà họ chưa thử. Một bộ test được chạy lại sau mỗi thay đổi biến cảm nhận thành một con số có thể so sánh, và cho thấy liệu một bản sửa ở chỗ này có làm hỏng chỗ khác hay không. Đọc kỹ đến mấy cũng không khắc phục được một mẫu chỉ có ba case.

### #342. Bạn đang xây dựng bộ test đầu tiên cho một trợ lý định tuyến ticket. Nguồn case nào cho ra bộ test hữu ích nhất?
**Mức độ:** `Mid-level`

Một eval nên phản ánh phân phối thực tế của input và bao gồm những case mà hệ thống thất bại hoặc ngay cả con người cũng bất đồng. Một bộ ví dụ gọn gàng do team viết chủ yếu đo happy path và luôn gần điểm tuyệt đối, nên không thể làm lộ ra những điểm yếu bạn cần sửa. Chỉ vài chục lỗi thật đã là một khởi đầu tốt.

### #343. Với tác vụ nào thì một grader dựa trên code như so khớp chính xác hoặc so khớp cụm từ khóa là đủ khi dùng riêng?
**Mức độ:** `Mid-level`

Khi mỗi case có một đáp án đã biết, như với một danh sách nhãn đóng, việc so sánh output đã chuẩn hóa với đáp án đó nhanh, rẻ và tái lập được. Chấm bằng code thiếu sắc thái: nó dễ vỡ khi một câu trả lời hợp lệ được diễn đạt khác đi, nên tóm tắt, mức độ hữu ích hay sức thuyết phục cần model hoặc con người chấm.

### #344. Chỉ dẫn nào giúp một rubric cho LLM judge hiệu quả nhất?
**Mức độ:** `Mid-level`

Một rubric nên nêu rõ các điều kiện cụ thể, chẳng hạn câu trả lời phải nêu tên công ty ngay ở câu đầu tiên, nếu không sẽ bị chấm là sai, và giới hạn kết luận vào một nhãn hoặc một thang ngắn. Nhận xét tự do khó đánh giá nhanh và ở quy mô lớn, còn một thang số quá rộng tạo ra những phân biệt mà không tiêu chí nào định nghĩa.

### #345. Trước khi dùng một LLM judge để chấm hàng nghìn output, bạn nên làm gì để biết các kết luận của nó có đáng tin không?
**Mức độ:** `Mid-level`

Hiệu chỉnh (calibration) so sánh judge với nhãn của con người trên cùng các case; những chỗ bất đồng cho thấy rubric hoặc prompt của judge cần cải thiện ở đâu, và bạn chỉ mở rộng quy mô khi mức đồng thuận đã cao. Sự đồng thuận giữa hai lần chạy chỉ chứng minh judge lặp lại chính nó, có thể là lặp lại cùng một lỗi. Một thực hành phổ biến khác là dùng một model khác với model đã tạo ra output để chấm.

### #346. Vì sao để model judge suy luận trước khi đưa ra kết luận lại cải thiện việc chấm điểm ở các case khó?
**Mức độ:** `Mid-level`

Anthropic khuyến nghị dùng grader có bật thinking để nó suy luận trước khi chấm điểm; lợi ích lớn nhất với những phán đoán cần cân nhắc nhiều yếu tố cùng lúc. Suy luận không làm output trở nên tất định và không thay thế được một rubric rõ ràng, và thinking token được tính phí như token output, nên mỗi lần chấm tốn hơn.

### #347. Một LLM gắn cờ tin nhắn lừa đảo, chiếm 2% bộ test của bạn, nhưng nó gán nhãn mọi tin nhắn là hợp lệ. Accuracy che giấu điều gì?
**Mức độ:** `Mid-level`

Với 98% tin nhắn hợp lệ, luôn trả lời hợp lệ sẽ đạt accuracy 98%. Recall đo tỷ lệ các positive thật được tìm ra, ở đây là không có cái nào; precision đo bao nhiêu mục bị gắn cờ thật sự là positive. F1, trung bình điều hòa của hai chỉ số này, làm lộ ra thất bại, và balanced accuracy, vốn lấy trung bình recall trên các lớp, cũng vậy.

### #348. Vì sao nên báo cáo riêng tính đúng đắn, giọng điệu, định dạng, latency và chi phí thay vì gộp chúng vào một điểm chất lượng tổng?
**Mức độ:** `Mid-level`

Hầu hết ứng dụng cần nhiều tiêu chí cùng lúc, mỗi tiêu chí có mục tiêu riêng, chẳng hạn ngưỡng F1, tỉ lệ nội dung độc hại và một percentile latency. Lấy trung bình chúng sẽ để một prompt nhanh hơn, rẻ hơn che đi những câu trả lời kém hơn. Tách riêng chúng còn cho thấy một thay đổi đã đánh đổi điều gì, để team quyết định liệu điều đó có chấp nhận được không.

### #349. Team của bạn chuyển ứng dụng sang một phiên bản model mới hơn. Điều gì cần diễn ra trước khi thay đổi này được ship?
**Mức độ:** `Mid-level`

Bộ regression test được chạy lại nguyên vẹn sau mọi thay đổi về prompt, model hay tham số, để bất kỳ sự sụt giảm nào trên các case từng pass đều lộ ra trước khi người dùng thấy, lý tưởng nhất là dưới dạng một cổng kiểm tra tự động trong CI. Viết lại bộ test cùng lúc sẽ phá hỏng phép so sánh, và một model mới hơn có thể tốt hơn về tổng thể nhưng lại kém đi trên chính các case của bạn.

### #350. Một test case đã pass một lần sau khi bạn thay đổi prompt. Vì sao chạy nó nhiều lần và báo cáo tỉ lệ pass lại cho nhiều thông tin hơn?
**Mức độ:** `Mid-level`

Cùng một prompt có thể trả về các output khác nhau, nên một lần pass hay fail chỉ là một mẫu duy nhất. Chạy mỗi case nhiều lần cho ra một tỉ lệ, và việc so sánh các tỉ lệ, hoặc một khoảng mục tiêu, giúp tách thay đổi thật khỏi nhiễu. API là stateless: các lần chạy trước không dạy model điều gì, còn caching chỉ thay đổi chi phí và latency, không thay đổi câu trả lời.

### #351. Bạn tinh chỉnh một prompt cho đến khi nó đạt điểm tốt trên 200 test case của mình. Vì sao nên báo cáo kết quả cuối cùng trên một tập riêng mà bạn chưa từng tinh chỉnh theo?
**Mức độ:** `Mid-level`

Mỗi chỉnh sửa nhằm sửa một case đang fail lại làm prompt khớp thêm một chút với tập đó, chính là hiện tượng overfitting mà machine learning tránh bằng một bộ test giữ riêng (held-out). Model không học gì giữa các lần gọi; chỗ rò rỉ nằm ở chính các lựa chọn của bạn. Hãy giữ một tập mà bạn chỉ chạy để báo cáo kết quả, để con số phản ánh những input mà prompt không được định hình xoay quanh.

### #352. Nhóm case bổ sung nào bao quát tốt nhất các edge case đáng thêm vào một eval hỗ trợ khách hàng?
**Mức độ:** `Mid-level`

Edge case là nơi hệ thống thường gãy: input thiếu hoặc không liên quan, input dài đến mức che lấp câu hỏi, những yêu cầu mà ngay cả con người cũng hiểu theo cách khác nhau, và người dùng cố lạm dụng trợ lý. Các biến thể của câu hỏi phổ biến kiểm tra tính nhất quán, điều cũng quan trọng, nhưng chúng vẫn nằm trên happy path và bỏ sót những kiểu lỗi này.

### #353. Bạn có thể chấm tay cẩn thận 30 output hoặc chấm tự động 1.000 output với một grader nhiễu hơn một chút. Thường thì lựa chọn nào tốt hơn?
**Mức độ:** `Mid-level`

Hướng dẫn của Anthropic là ưu tiên khối lượng: nhiều case được chấm tự động với tín hiệu kém hơn một chút vẫn tốt hơn vài case chấm tay. Một tập lớn giúp trung hòa nhiễu của grader, bao phủ nhiều loại input hơn hẳn và có thể chạy lại sau mỗi thay đổi, trong khi 30 case chấm tay thì chậm để lặp lại và quá ít để phát hiện những thay đổi nhỏ.

### #354. Khi so sánh hai phiên bản prompt bằng một LLM judge, vì sao nên hỏi output nào trong hai output tốt hơn thay vì chấm từng output trên thang 1 đến 10?
**Mức độ:** `Mid-level`

Điểm tuyệt đối dành cho một output đứng riêng lẻ thì khó giữ nhất quán hơn, trong khi chọn giữa hai câu trả lời cho cùng một input là một quyết định dễ hơn và đáng tin cậy hơn. Chấm theo cặp vẫn có thiên lệch, đặc biệt là thiên lệch vị trí, nên hãy đảo thứ tự hai output và kiểm tra xem lựa chọn có giữ nguyên không, đồng thời giữ các tiêu chí rõ ràng.

### #355. Bạn dùng một model để tạo ra hàng trăm input test tổng hợp (synthetic) trước khi ra mắt. Rủi ro chính cần chú ý là gì?
**Mức độ:** `Mid-level`

Input được tạo ra rất có ích khi chưa có dữ liệu production và giúp bao phủ nhiều kịch bản với chi phí thấp. Nhưng các yêu cầu được tạo ra có thể chỉn chu và na ná nhau, trong khi người dùng thật gửi lỗi chính tả, ý định lẫn lộn và định dạng kỳ lạ. Một bộ eval không tái hiện được các pattern của traffic production sẽ cho điểm số đẹp hơn thực tế; hãy trộn thêm case thật ngay khi có.

### #356. Một LLM judge đưa ra kết luận không nhất quán và ưu ái những câu trả lời dài, trau chuốt. Thay đổi nào giải quyết được cả hai vấn đề?
**Mức độ:** `Mid-level`

Rubric mơ hồ dẫn đến những phán đoán không nhất quán, vì judge lấp các khoảng trống theo cách khác nhau mỗi lần. Model judge cũng có xu hướng ưa câu trả lời dài hơn, nên một câu trả lời trôi chảy nhưng độn chữ có thể thắng một câu ngắn hơn mà đúng, trừ khi độ dài được kiểm soát. Một judge mạnh hơn có thể giảm nhiễu nhưng tự nó không loại bỏ được những thiên lệch này.

### #357. Judge của bạn chấm độ chính xác, giọng điệu và độ đầy đủ trong một lần gọi, và đôi khi bịa ra kết luận khi thiếu tài liệu nguồn. Điều gì giúp ích?
**Mức độ:** `Mid-level`

Giống như mọi model khác, một judge bị yêu cầu quyết định khi thiếu thông tin cần thiết có thể đoán bừa; một lựa chọn 'không rõ' rõ ràng cho nó lối thoát và cho phép bạn đếm riêng những case đó. Chấm mỗi chiều bằng một judge riêng biệt giúp tiêu chí này không ảnh hưởng đến tiêu chí khác và làm mỗi kết luận dễ kiểm tra hơn.

### #358. Một người dùng báo một câu trả lời sai trong production và bạn sửa prompt. Thói quen nào giúp bug đó không quay lại mà không ai hay biết?
**Mức độ:** `Mid-level`

Biến các lỗi do người dùng báo cáo thành test case giúp bộ test phản ánh cách sử dụng thực tế và phát triển cùng sản phẩm; việc log traffic production giúp dễ dàng tìm ra những case như vậy. Một ghi chú trong prompt có thể giúp ích hôm nay nhưng không có gì kiểm tra nó, và một bộ test hiện có đã bỏ sót bug một lần thì sẽ lại bỏ sót nó.
