# 10. Nền tảng về Agent

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 21 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#187** (`Mid-level`) — Đâu là khác biệt cốt lõi giữa workflow và agent trong một hệ thống dựa trên LLM?
- **#188** (`Mid-level`) — Một agent được giao một tác vụ và một bộ tool. Trình tự nào mô tả đúng nhất vòng lặp mà nó chạy?
- **#189** (`Mid-level`) — Một team muốn thêm một tính năng LLM vào sản phẩm. Theo hướng dẫn phổ biến, team nên quyết định có xây dựng agent hay không như thế nào?
- **#190** (`Mid-level`) — So với một workflow cố định trên cùng một bài toán, agent thường đánh đổi điều gì?
- **#191** (`Mid-level`) — Mô tả nào phù hợp với pattern workflow prompt chaining?
- **#192** (`Mid-level`) — Một bot hỗ trợ nhận yêu cầu hoàn tiền, câu hỏi kỹ thuật và câu hỏi chung. Workflow routing mang lại gì ở đây?
- **#193** (`Mid-level`) — Điều gì phân biệt hai dạng của workflow parallelisation là sectioning và voting?
- **#194** (`Mid-level`) — Khi nào pattern orchestrator and workers phù hợp hơn parallelisation thông thường?
- **#195** (`Mid-level`) — Điều kiện nào khiến pattern evaluator and optimizer đáng với các lệnh gọi model bổ sung?
- **#196** (`Mid-level`) — Vì sao vòng lặp agent nên có số vòng lặp tối đa hoặc một ngân sách, dù model là bên quyết định khi nào xong?
- **#197** (`Mid-level`) — Trong một vòng lặp agent điển hình, agent báo hiệu đã xong bằng cách nào, và vì sao tín hiệu đó có thể sai?
- **#198** (`Mid-level`) — Vì sao agent nên đọc đầu ra, lỗi hoặc exit status thực tế của mỗi hành động trước khi chọn bước tiếp theo?
- **#199** (`Mid-level`) — Một agent được yêu cầu thực hiện một thay đổi lớn trên nhiều file. Cách dùng kế hoạch đúng là gì?
- **#200** (`Mid-level`) — Một agent muốn chạy một lệnh rủi ro và tạm dừng để chờ con người phê duyệt. Điều gì nên xảy ra khi người đó từ chối?
- **#201** (`Mid-level`) — Vì sao sai sót trong agent tốn kém hơn so với trong một lệnh gọi model đơn lẻ?
- **#202** (`Mid-level`) — Augmented LLM mà Anthropic mô tả là khối xây dựng cơ bản của các agentic system là gì?
- **#203** (`Mid-level`) — Vì sao xây agent trên một framework có thể khiến việc debug khó hơn so với gọi trực tiếp API của model?
- **#204** (`Mid-level`) — Một chatbot gửi mỗi câu hỏi tới một model có thể gọi một tool tra cứu một lần, rồi trả lời. Hệ thống này được mô tả đúng nhất là gì?
- **#205** (`Mid-level`) — Nội dung nào nên có trong system prompt của một agent tự thực hiện tác vụ?
- **#206** (`Mid-level`) — Một agent liên tục thử lại cùng một lệnh đang lỗi với cùng các đối số. Cách xử lý nào phù hợp nhất?
- **#207** (`Mid-level`) — Tác vụ nào phù hợp nhất với agent thay vì một lệnh gọi đơn lẻ hay một workflow cố định?

---

## Câu hỏi & Câu trả lời nhanh

### #187. Đâu là khác biệt cốt lõi giữa workflow và agent trong một hệ thống dựa trên LLM?
**Mức độ:** `Mid-level`

Anthropic xếp cả hai vào nhóm agentic system: workflow điều phối model và tool qua các đường code định sẵn, còn agent để model tự điều khiển một cách linh hoạt quy trình và việc dùng tool của chính nó. Tool, nhiều lệnh gọi hay các bước song song đều xuất hiện ở cả hai, nên không yếu tố nào định nghĩa agent. Điều quan trọng là ai quyết định bước tiếp theo.

### #188. Một agent được giao một tác vụ và một bộ tool. Trình tự nào mô tả đúng nhất vòng lặp mà nó chạy?
**Mức độ:** `Mid-level`

Mỗi kết quả tool được đưa ngược vào quyết định tiếp theo: model đánh giá trạng thái hiện tại, yêu cầu các lệnh gọi tool, nhận kết quả và lặp lại cho đến khi tạo ra một phản hồi không có lệnh gọi tool nào. Cố định mọi lệnh gọi từ trước sẽ biến hệ thống thành workflow và mất khả năng điều chỉnh sau mỗi kết quả.

### #189. Một team muốn thêm một tính năng LLM vào sản phẩm. Theo hướng dẫn phổ biến, team nên quyết định có xây dựng agent hay không như thế nào?
**Mức độ:** `Mid-level`

Anthropic khuyên nên tìm giải pháp đơn giản nhất và chỉ thêm độ phức tạp khi nó cải thiện kết quả một cách rõ ràng; thường thì một lệnh gọi được tối ưu bằng retrieval và các ví dụ trong context là đủ. Riêng việc dùng tool không đủ lý do để làm agent, vì một lệnh gọi đơn lẻ hay một workflow cố định cũng có thể gọi tool.

### #190. So với một workflow cố định trên cùng một bài toán, agent thường đánh đổi điều gì?
**Mức độ:** `Mid-level`

Các agentic system đánh đổi độ trễ và chi phí để có hiệu quả tốt hơn trên tác vụ. Agent phù hợp với bài toán mở, nơi không thể dự đoán số bước, còn workflow mang lại tính dự đoán được trên các tác vụ được xác định rõ. Agent không đảm bảo gì về tính đúng đắn và thường chạy nhiều lượt hơn, nên hiếm khi giảm được độ trễ.

### #191. Mô tả nào phù hợp với pattern workflow prompt chaining?
**Mức độ:** `Mid-level`

Prompt chaining chia tác vụ thành một chuỗi đã biết, chẳng hạn viết dàn ý, kiểm tra dàn ý theo tiêu chí bằng code, rồi viết bản nháp tài liệu. Mỗi lệnh gọi nhận một việc dễ hơn, đánh đổi độ trễ lấy độ chính xác. Các cổng kiểm tra bằng code giữa các bước có thể dừng chuỗi sớm khi một đầu ra trung gian đi chệch hướng.

### #192. Một bot hỗ trợ nhận yêu cầu hoàn tiền, câu hỏi kỹ thuật và câu hỏi chung. Workflow routing mang lại gì ở đây?
**Mức độ:** `Mid-level`

Routing phân loại đầu vào, bằng model hoặc một bộ phân loại truyền thống, rồi chuyển nó tới một bước xử lý chuyên biệt. Cách này tách biệt các mối quan tâm: tối ưu prompt hoàn tiền không còn làm giảm chất lượng câu trả lời kỹ thuật. Nó cũng cho phép đưa câu hỏi dễ tới model nhỏ hơn và câu hỏi khó tới model mạnh hơn, giúp cắt giảm chi phí.

### #193. Điều gì phân biệt hai dạng của workflow parallelisation là sectioning và voting?
**Mức độ:** `Mid-level`

Sectioning chạy song song các tác vụ con độc lập, ví dụ một lệnh gọi trả lời người dùng trong khi một lệnh gọi khác sàng lọc yêu cầu theo một chính sách. Voting chạy cùng một tác vụ nhiều lần để có các đầu ra đa dạng, chẳng hạn nhiều prompt cùng review một đoạn code để tìm lỗ hổng, rồi tổng hợp chúng lại.

### #194. Khi nào pattern orchestrator and workers phù hợp hơn parallelisation thông thường?
**Mức độ:** `Mid-level`

Trong orchestrator and workers, một model trung tâm chia nhỏ tác vụ một cách linh hoạt, giao từng phần cho các lệnh gọi worker và tổng hợp kết quả của chúng. Cấu trúc trông giống parallelisation, nhưng các tác vụ con không được định sẵn. Một thay đổi code động đến số lượng file không biết trước là ví dụ điển hình.

### #195. Điều kiện nào khiến pattern evaluator and optimizer đáng với các lệnh gọi model bổ sung?
**Mức độ:** `Mid-level`

Một lệnh gọi tạo nội dung, một lệnh gọi khác đánh giá theo tiêu chí và trả về feedback, theo vòng lặp. Pattern này phù hợp khi feedback được diễn đạt rõ giúp kết quả tốt lên thấy rõ, như dịch văn học, nơi có thể phản biện các sắc thái. Không có tiêu chí rõ ràng, evaluator không có gì ổn định để kiểm tra, và vòng lặp chủ yếu chỉ thêm chi phí và độ trễ.

### #196. Vì sao vòng lặp agent nên có số vòng lặp tối đa hoặc một ngân sách, dù model là bên quyết định khi nào xong?
**Mức độ:** `Mid-level`

Các điều kiện dừng như số vòng lặp tối đa giúp giữ quyền kiểm soát agent. Không có giới hạn, vòng lặp chạy đến khi model tự kết thúc, điều này ổn với tác vụ được khoanh vùng rõ nhưng có thể kéo dài với prompt mở. Giới hạn kết thúc lượt chạy ở trạng thái lỗi: nó chặn chi phí và thời gian, không phải chất lượng của kết quả.

### #197. Trong một vòng lặp agent điển hình, agent báo hiệu đã xong bằng cách nào, và vì sao tín hiệu đó có thể sai?
**Mức độ:** `Mid-level`

Vòng lặp chạy chừng nào phản hồi còn yêu cầu tool; một phản hồi không có lệnh gọi tool, thường với stop_reason end_turn, sẽ kết thúc nó. Model dừng khi công việc trông có vẻ đã xong, và nếu không có một bước kiểm tra trả về pass hoặc fail, cảm nhận đó là tất cả những gì nó có. Cho agent chạy test hoặc build sẽ biến phán đoán thành bằng chứng.

### #198. Vì sao agent nên đọc đầu ra, lỗi hoặc exit status thực tế của mỗi hành động trước khi chọn bước tiếp theo?
**Mức độ:** `Mid-level`

Agent phải nhận ground truth từ môi trường ở mỗi bước, từ kết quả tool hoặc việc thực thi code, để đánh giá tiến độ của mình. Yêu cầu một hành động không có nghĩa là đã thực hiện nó: một lệnh có thể thất bại, một file có thể khác, một test có thể vẫn đỏ. Gửi lỗi ngược lại với is_error cho phép model thử lại với đầu vào đã sửa hoặc đổi cách tiếp cận.

### #199. Một agent được yêu cầu thực hiện một thay đổi lớn trên nhiều file. Cách dùng kế hoạch đúng là gì?
**Mức độ:** `Mid-level`

Với một thay đổi bạn muốn review trước khi nó được ghi xuống đĩa, bước lập kế hoạch cho phép agent đọc file và đề xuất cách làm, không sửa gì cho đến khi có người phê duyệt. Minh bạch hóa việc lập kế hoạch là một nguyên tắc cốt lõi trong hướng dẫn của Anthropic. Agent vẫn nên điều chỉnh từng bước theo những gì bước trước cho thấy; một kế hoạch đóng băng trước bằng chứng mới sẽ thành một script dễ gãy.

### #200. Một agent muốn chạy một lệnh rủi ro và tạm dừng để chờ con người phê duyệt. Điều gì nên xảy ra khi người đó từ chối?
**Mức độ:** `Mid-level`

Trong Claude Agent SDK, một yêu cầu phê duyệt hoặc một câu hỏi làm rõ sẽ tạm dừng việc thực thi cho đến khi ứng dụng trả về câu trả lời. Lời từ chối đến với model dưới dạng kết quả tool, nên nó có thể thử cách khác hoặc báo rằng không thể tiếp tục. Giả vờ thành công sẽ khiến agent suy luận trên một trạng thái sai, trái ngược hoàn toàn với mục đích của một checkpoint.

### #201. Vì sao sai sót trong agent tốn kém hơn so với trong một lệnh gọi model đơn lẻ?
**Mức độ:** `Mid-level`

Anthropic lưu ý rằng tính tự chủ của agent kéo theo chi phí cao hơn và nguy cơ lỗi cộng dồn. Trong một lệnh gọi đơn lẻ, sai sót chỉ nằm trong một câu trả lời; trong một vòng lặp, một giả định sai từ sớm định hình mọi hành động sau đó, như khi một lượt chạy không ai giám sát mất hàng giờ xây dựng trên một tiền đề sai. Vì vậy cần test trong sandbox và có guardrail.

### #202. Augmented LLM mà Anthropic mô tả là khối xây dựng cơ bản của các agentic system là gì?
**Mức độ:** `Mid-level`

Mọi pattern workflow và agent đều được xây từ đơn vị này: một model có thể tự tạo truy vấn tìm kiếm, chọn tool và quyết định điều gì cần giữ lại. Anthropic khuyên nên điều chỉnh các khả năng này theo use case và cung cấp cho chúng một interface được tài liệu hóa tốt, MCP là một cách để kết nối chúng. Huấn luyện thêm hay context window lớn hơn là những đòn bẩy khác.

### #203. Vì sao xây agent trên một framework có thể khiến việc debug khó hơn so với gọi trực tiếp API của model?
**Mức độ:** `Mid-level`

Framework giúp đơn giản hóa việc gọi model, định nghĩa tool và nối các lệnh gọi, nhưng các lớp trừu tượng của chúng có thể che khuất prompt và phản hồi bên dưới, đồng thời dễ khiến bạn thêm độ phức tạp. Anthropic gợi ý bắt đầu bằng việc dùng API trực tiếp, vì nhiều pattern chỉ cần vài dòng code, và nếu dùng framework thì hãy hiểu code của nó.

### #204. Một chatbot gửi mỗi câu hỏi tới một model có thể gọi một tool tra cứu một lần, rồi trả lời. Hệ thống này được mô tả đúng nhất là gì?
**Mức độ:** `Mid-level`

Anthropic dùng agentic system cho cả nhóm, workflow cho các đường code định sẵn và agent cho các model tự điều khiển quy trình và việc dùng tool của mình. Định nghĩa thực tiễn của họ về agent là một model tự chủ dùng tool trong một vòng lặp. Một lần tra cứu tùy chọn là tool use của một augmented LLM, nên gọi nó là agent là thổi phồng mức độ tự chủ của nó.

### #205. Nội dung nào nên có trong system prompt của một agent tự thực hiện tác vụ?
**Mức độ:** `Mid-level`

Định nghĩa tool cho biết mỗi tool làm gì, chứ không cho biết khi nào agent này nên ưu tiên nó, và mức độ sẵn sàng gọi tool của model có thể được điều chỉnh qua system prompt. Agent cũng cần một hình dung rõ ràng về thế nào là xong và khi nào phải dừng hoặc hỏi, vì một lượt chạy không ai theo dõi thì không thể được sửa giữa chừng. Một danh sách lệnh gọi cố định sẽ biến nó thành workflow.

### #206. Một agent liên tục thử lại cùng một lệnh đang lỗi với cùng các đối số. Cách xử lý nào phù hợp nhất?
**Mức độ:** `Mid-level`

Lặp lại một hành động thất bại với cùng đầu vào hiếm khi thay đổi kết quả. Các biện pháp phòng vệ thuộc về harness: một giới hạn số lượt hoặc ngân sách để kết thúc lượt chạy, các cơ chế bảo vệ nhận ra cùng một lần dừng hoặc thử lại đang tái diễn và phá vỡ chu trình, cùng một thông báo lỗi rõ ràng được gửi lại để model thử hướng khác. Thêm lần thử trong cùng context phần lớn chỉ cho nó thêm thất bại để đọc lại.

### #207. Tác vụ nào phù hợp nhất với agent thay vì một lệnh gọi đơn lẻ hay một workflow cố định?
**Mức độ:** `Mid-level`

Agent phù hợp với bài toán mở mà các bước không thể liệt kê trước, trong một môi trường nơi có thể kiểm chứng thành công và khoanh vùng sai sót. Lập trình là ví dụ phù hợp: test xác minh kết quả và agent lặp lại dựa trên feedback từ test. Hỗ trợ khách hàng là một trường hợp khác, vì việc giải quyết vấn đề đo lường được. Tác vụ một bước không cần vòng lặp, còn hành động không thể đảo ngược cần một checkpoint của con người.
