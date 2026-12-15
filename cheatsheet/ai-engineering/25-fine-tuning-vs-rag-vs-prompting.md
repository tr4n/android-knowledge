# 25. Fine-Tuning vs RAG vs Prompting

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 21
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#509** (`Senior`) — Một team đang cân nhắc giữa prompting, RAG và fine-tuning để cải thiện cùng một trợ lý. Thực ra mỗi cách tiếp cận thay đổi điều gì?
- **#510** (`Senior`) — Vì sao phần lớn các team thử prompting và ví dụ trước, sau đó thêm retrieval, và chỉ dùng fine-tuning như phương án cuối cùng?
- **#511** (`Senior`) — Một bộ eval cho thấy hai lỗi: câu trả lời thiếu thông tin từ các chính sách nội bộ, và câu trả lời có giọng văn lệch khỏi phong cách của công ty. Cách nào phù hợp?
- **#512** (`Senior`) — Vì sao fine-tuning là cách kém hiệu quả để giữ cho một support bot luôn cập nhật thông số sản phẩm thay đổi hàng tháng?
- **#513** (`Senior`) — Use case nào là ứng viên mạnh nhất cho fine-tuning thay vì prompting hay retrieval?
- **#514** (`Senior`) — Một lần supervised fine-tune cho tác vụ production cần loại dữ liệu huấn luyện nào nhất?
- **#515** (`Senior`) — Vì sao cần có một bộ eval với baseline đã đo trước khi team chạy lần fine-tune đầu tiên?
- **#516** (`Senior`) — Sau khi fine-tune, điểm trên tác vụ mục tiêu tăng nhưng người dùng báo câu trả lời tệ hơn với các yêu cầu lân cận. Điều gì nhiều khả năng đã xảy ra?
- **#517** (`Senior`) — Sự kiện nào buộc một team đang chạy model đã fine-tune phải lên kế hoạch cho một chu kỳ huấn luyện mới?
- **#518** (`Senior`) — Khi nào việc fine-tune một model nhỏ hơn để thay thế model lớn trên một tác vụ hẹp thực sự có lợi?
- **#519** (`Senior`) — Trong bối cảnh ứng dụng LLM, distillation là gì?
- **#520** (`Senior`) — Đâu là đánh đổi chính khi đặt hàng chục ví dụ vào một prompt được cache thay vì fine-tune trên chúng?
- **#521** (`Senior`) — Một thiết kế phụ thuộc vào fine-tuning, nhưng nhà cung cấp đã chọn không hỗ trợ fine-tuning cho model đó. Kết luận hợp lý là gì?
- **#522** (`Senior`) — Một khách hàng yêu cầu xóa dữ liệu cá nhân của họ. Vì sao việc này khó hơn nếu bản ghi của họ đã được dùng để fine-tune model so với khi chỉ được truy xuất?
- **#523** (`Senior`) — Một team cần câu trả lời theo định dạng nghiêm ngặt của công ty và dựa trên một knowledge base thay đổi hàng tuần. Thiết kế nào phù hợp nhất?
- **#524** (`Senior`) — Một team compliance cần mọi câu trả lời phải chỉ ra tài liệu làm căn cứ cho nó. Vì sao điều này nghiêng về RAG hơn fine-tuning?
- **#525** (`Senior`) — Fine-tuning mang rủi ro nào mà một prompt viết tốt không có, khi tập huấn luyện phản ánh các quyết định trước đây của con người?
- **#526** (`Senior`) — Kiến thức thay đổi hàng ngày, câu trả lời phải trích dẫn nguồn, lượng request vừa phải và team chưa có kinh nghiệm huấn luyện. Cách tiếp cận nào phù hợp?
- **#527** (`Senior`) — Khi đã lên production, mỗi cách tiếp cận thêm gì vào khối lượng xử lý của từng request?
- **#528** (`Senior`) — Xét trên toàn bộ vòng đời sản phẩm, chi phí của thiết kế dùng prompt dài hoặc RAG so với model đã fine-tune như thế nào?
- **#529** (`Senior`) — Kết quả eval vẫn kém sau khi đã chỉnh prompt, thêm retrieval và fine-tune. Chẩn đoán nào chỉ ra một vấn đề mà cả ba đều không thể khắc phục?

---

## Câu hỏi & Câu trả lời nhanh

### #509. Một team đang cân nhắc giữa prompting, RAG và fine-tuning để cải thiện cùng một trợ lý. Thực ra mỗi cách tiếp cận thay đổi điều gì?
**Mức độ:** `Senior`

RAG truy xuất các đoạn văn bản tại thời điểm request và đặt chúng vào input của model; bản thân model không bị động đến. Chỉ fine-tuning mới tiếp tục huấn luyện và điều chỉnh trọng số, nên hiệu quả của nó vẫn duy trì mà không cần thêm text trong prompt, nhưng không thể chỉnh sửa theo từng request. Một nhầm lẫn phổ biến là cho rằng RAG dạy model các tài liệu: nó chỉ cho model xem chúng.

### #510. Vì sao phần lớn các team thử prompting và ví dụ trước, sau đó thêm retrieval, và chỉ dùng fine-tuning như phương án cuối cùng?
**Mức độ:** `Senior`

Việc chỉnh prompt lặp lại trong vài phút và tạo ra bộ eval mà mọi bước sau đều cần; retrieval thêm một pipeline; fine-tuning thêm việc thu thập dữ liệu, các lần chạy huấn luyện, hosting và đánh giá lại. Lời khuyên là khai thác tối đa độ chính xác từ các phương pháp cơ bản trước. Ý cho rằng model đã fine-tune bỏ qua retrieval là sai: ví dụ huấn luyện có thể chứa context được truy xuất để model học cách sử dụng nó.

### #511. Một bộ eval cho thấy hai lỗi: câu trả lời thiếu thông tin từ các chính sách nội bộ, và câu trả lời có giọng văn lệch khỏi phong cách của công ty. Cách nào phù hợp?
**Mức độ:** `Senior`

Hãy chẩn đoán từng lỗi: model thiếu thông tin, hay không áp dụng thông tin một cách nhất quán? Thông tin bị thiếu hoặc thông tin độc quyền là vấn đề context, được giải quyết bằng cách đưa đúng đoạn văn bản vào input. Giọng văn hoặc định dạng không nhất quán là vấn đề hành vi, xử lý trước bằng chỉ dẫn và ví dụ, sau đó bằng cách huấn luyện trên nhiều ví dụ. Trộn lẫn hai chẩn đoán này chỉ lãng phí công sức.

### #512. Vì sao fine-tuning là cách kém hiệu quả để giữ cho một support bot luôn cập nhật thông số sản phẩm thay đổi hàng tháng?
**Mức độ:** `Senior`

Trọng số chỉ thay đổi khi bạn huấn luyện, nên thay đổi hàng tháng đồng nghĩa với một chu kỳ huấn luyện và đánh giá hàng tháng, và không có gì liên kết câu trả lời với tài liệu thông số mà nó bắt nguồn. Retrieval đọc tài liệu hiện tại tại thời điểm request và có thể trả nó về dưới dạng trích dẫn. Hướng dẫn về huấn luyện của Microsoft lưu ý rằng fine-tuning không thay thế được retrieval cho thông tin cập nhật.

### #513. Use case nào là ứng viên mạnh nhất cho fine-tuning thay vì prompting hay retrieval?
**Mức độ:** `Senior`

Fine-tuning mang lại hiệu quả với một tác vụ hẹp, ổn định, lặp lại, nơi hành vi mong muốn dễ minh họa hơn là mô tả: phân loại, một định dạng output cố định, một văn phong nhất quán. Một wiki được sửa thường xuyên là vấn đề kiến thức dành cho retrieval, một trợ lý tổng quát thu được ít lợi ích từ huấn luyện hẹp, và một tác vụ làm một lần với yêu cầu liên tục thay đổi sẽ không bao giờ bù lại được chi phí một lần huấn luyện.

### #514. Một lần supervised fine-tune cho tác vụ production cần loại dữ liệu huấn luyện nào nhất?
**Mức độ:** `Senior`

Chất lượng quan trọng hơn số lượng khi fine-tune một foundation model. Một lỗi thường gặp là ví dụ huấn luyện khác biệt tinh tế về hình thức so với những gì model thấy trên production, khiến lợi ích biến mất trên traffic thật. Phải có người tạo ra output đích chính xác, thường do con người viết, và review bộ dữ liệu để tìm chỗ thiếu sót, trùng lặp, bias và dữ liệu nhạy cảm trước khi upload.

### #515. Vì sao cần có một bộ eval với baseline đã đo trước khi team chạy lần fine-tune đầu tiên?
**Mức độ:** `Senior`

Một lần fine-tune là một thí nghiệm: bằng chứng duy nhất là so sánh với base model dùng prompt tốt nhất, trên dữ liệu held-out lấy từ cùng phân phối. Lợi ích không được đảm bảo, nên lời khuyên là chỉ đầu tư vào fine-tuning sau khi đã có eval. Đưa các trường hợp eval vào tập huấn luyện là leakage: điểm số tăng trong khi chất lượng thật không ai biết.

### #516. Sau khi fine-tune, điểm trên tác vụ mục tiêu tăng nhưng người dùng báo câu trả lời tệ hơn với các yêu cầu lân cận. Điều gì nhiều khả năng đã xảy ra?
**Mức độ:** `Senior`

Huấn luyện dịch chuyển trọng số theo các pattern trong dataset, và sự dịch chuyển đó không chỉ giới hạn trong tác vụ mục tiêu. Một tập dữ liệu hẹp có thể bị ghi nhớ thay vì được khái quát hóa. Cách phòng tránh là một bộ eval bao quát cả hành vi lân cận, so sánh các checkpoint trên các tác vụ held-out thay vì training loss, và dùng ví dụ đa dạng hơn.

### #517. Sự kiện nào buộc một team đang chạy model đã fine-tune phải lên kế hoạch cho một chu kỳ huấn luyện mới?
**Mức độ:** `Senior`

Một model đã fine-tune gắn liền với phiên bản base model của nó. Khi base model đó bị ngừng hỗ trợ, các deployment được host sẽ ngừng hoạt động, và chuyển sang một phiên bản mới nghĩa là phải fine-tune lại và chạy lại các eval. Cũng cần huấn luyện lại khi dữ liệu của tác vụ bị drift hoặc yêu cầu thay đổi. Adapter không thể dùng thay thế cho nhau giữa các base model có tên tương tự.

### #518. Khi nào việc fine-tune một model nhỏ hơn để thay thế model lớn trên một tác vụ hẹp thực sự có lợi?
**Mức độ:** `Senior`

Một model nhỏ hơn được chuyên biệt hóa có thể đạt yêu cầu của một tác vụ hẹp với chi phí đơn vị và độ trễ thấp hơn, nhưng các lần chạy huấn luyện, chấm điểm, hosting và đánh giá lại là chi phí cố định. Chúng chỉ được bù lại khi có rất nhiều request, mỗi request tiết kiệm được một chút. Với lượng request thấp hoặc tác vụ liên tục thay đổi, model lớn dùng prompt thường vẫn rẻ hơn xét tổng thể.

### #519. Trong bối cảnh ứng dụng LLM, distillation là gì?
**Mức độ:** `Senior`

Quy trình: tinh chỉnh prompt trên một model mạnh cho đến khi nó vượt qua eval, thu thập các response, chỉ giữ lại những response đạt tiêu chí, và dùng chúng làm dữ liệu huấn luyện có giám sát cho một model nhỏ hơn. Sau đó một tập held-out kiểm tra model học trò so với chính base model của nó. Định tuyến theo độ khó là một pattern khác, giữ cả hai model trên production.

### #520. Đâu là đánh đổi chính khi đặt hàng chục ví dụ vào một prompt được cache thay vì fine-tune trên chúng?
**Mức độ:** `Senior`

Prompt caching phù hợp với các prompt có nhiều ví dụ: phần prefix ổn định được đọc lại với một phần nhỏ giá input, nhưng vẫn bị tính phí ở mỗi request, và chỉnh sửa một ví dụ nghĩa là thêm một lần ghi cache mới. Caching cần một prefix giống hệt nhau, không phải tin nhắn người dùng giống hệt nhau. Fine-tuning loại bỏ các token đó khỏi mọi lần gọi, nhưng mỗi thay đổi trong ví dụ đều cần một lần chạy huấn luyện.

### #521. Một thiết kế phụ thuộc vào fine-tuning, nhưng nhà cung cấp đã chọn không hỗ trợ fine-tuning cho model đó. Kết luận hợp lý là gì?
**Mức độ:** `Senior`

Khả năng fine-tuning là đặc điểm riêng của từng nhà cung cấp và từng model, không phải điều hiển nhiên: Claude API không cung cấp nó như một tính năng tiêu chuẩn, một nhà cung cấp lớn khác đã đóng nền tảng fine-tuning với người dùng mới, và ở nơi có hỗ trợ, mức hỗ trợ khác nhau theo model và phương pháp. Một thiết kế mà chất lượng phụ thuộc vào fine-tuning sẽ bị khóa vào một model, nên một hướng đi dựa trên prompting và retrieval giúp giữ các lựa chọn mở.

### #522. Một khách hàng yêu cầu xóa dữ liệu cá nhân của họ. Vì sao việc này khó hơn nếu bản ghi của họ đã được dùng để fine-tune model so với khi chỉ được truy xuất?
**Mức độ:** `Senior`

Inference là stateless: prompt không được lưu trong model. Bản ghi được truy xuất nằm trong nguồn dữ liệu của chính bạn, nên xóa một bản ghi sẽ ngăn nó xuất hiện trong các câu trả lời sau này. Một model đã fine-tune được xây dựng từ dữ liệu đã upload, nên đáp ứng yêu cầu xóa nghĩa là xóa model đó và huấn luyện lại mà không có bản ghi đó. Vì vậy lời khuyên là sàng lọc dữ liệu nhạy cảm trước khi huấn luyện.

### #523. Một team cần câu trả lời theo định dạng nghiêm ngặt của công ty và dựa trên một knowledge base thay đổi hàng tuần. Thiết kế nào phù hợp nhất?
**Mức độ:** `Senior`

Các kỹ thuật này kết hợp chồng lên nhau: huấn luyện cố định hành vi như định dạng và giọng văn, retrieval đưa vào thông tin hiện tại. Ví dụ huấn luyện nên chứa context được truy xuất theo đúng dạng như trên production để model học cách sử dụng nó. Tuy nhiên kết hợp không tự động tốt hơn: một trường hợp đã được ghi nhận bị giảm độ chính xác khi thêm retrieval, nên sự kết hợp phải được đánh giá như mọi thay đổi khác.

### #524. Một team compliance cần mọi câu trả lời phải chỉ ra tài liệu làm căn cứ cho nó. Vì sao điều này nghiêng về RAG hơn fine-tuning?
**Mức độ:** `Senior`

Với retrieval, ứng dụng biết những đoạn nào nằm trong input và có thể lưu tiêu đề hoặc URLs trong index để trả về dưới dạng trích dẫn. Trọng số không lưu lại ví dụ nào đã dạy điều gì. Tuy nhiên trích dẫn không phải bằng chứng cho sự chính xác: nếu retrieval trả về các đoạn không đầy đủ, model vẫn có thể trả lời sai, nên trích dẫn hỗ trợ việc review chứ không thay thế nó.

### #525. Fine-tuning mang rủi ro nào mà một prompt viết tốt không có, khi tập huấn luyện phản ánh các quyết định trước đây của con người?
**Mức độ:** `Senior`

Fine-tuning khiến model biểu diễn và bắt chước các pattern trong dataset, bao gồm cả bias có hệ thống và các sai sót lặp lại. Lỗi có hệ thống không triệt tiêu nhau khi số lượng tăng; chúng được củng cố. Vì vậy lời khuyên là kiểm tra bias trong dữ liệu trước khi upload, đánh giá model đã fine-tune, và duy trì các biện pháp kiểm soát an toàn ở tầng ứng dụng.

### #526. Kiến thức thay đổi hàng ngày, câu trả lời phải trích dẫn nguồn, lượng request vừa phải và team chưa có kinh nghiệm huấn luyện. Cách tiếp cận nào phù hợp?
**Mức độ:** `Senior`

Mỗi ràng buộc đều chỉ về một hướng: tính cập nhật và trích dẫn nghiêng về retrieval, lượng request vừa phải sẽ không bù lại được chi phí huấn luyện và hosting, và một team không có kỹ năng huấn luyện sẽ còn phải tự lo review dữ liệu, eval và huấn luyện lại. Dán mọi tài liệu vào mỗi prompt khiến mọi request phải trả tiền cho toàn bộ kho tài liệu và chôn vùi đoạn liên quan giữa những đoạn không liên quan.

### #527. Khi đã lên production, mỗi cách tiếp cận thêm gì vào khối lượng xử lý của từng request?
**Mức độ:** `Senior`

Chỉ dẫn và ví dụ dài là input token ở mỗi lần gọi. RAG thêm một truy vấn index, thường kèm một embedding cho truy vấn, và các đoạn được truy xuất làm tăng input token và độ trễ. Model đã fine-tune mang hành vi trong trọng số, nên các ví dụ rời khỏi prompt; chi phí của nó chuyển sang chỗ khác, vào huấn luyện và hosting, thay vì vào request.

### #528. Xét trên toàn bộ vòng đời sản phẩm, chi phí của thiết kế dùng prompt dài hoặc RAG so với model đã fine-tune như thế nào?
**Mức độ:** `Senior`

Chi phí prompt và retrieval tăng theo traffic: mỗi request trả tiền cho token và lượt tra cứu của nó. Model đã fine-tune chuyển chi phí sang các lần chạy huấn luyện lặp lại, chấm điểm, hosting và inference, và chu kỳ đó lặp lại khi base model bị ngừng hỗ trợ hoặc dữ liệu bị drift. Coi huấn luyện là khoản mua một lần là lỗi lập ngân sách kinh điển.

### #529. Kết quả eval vẫn kém sau khi đã chỉnh prompt, thêm retrieval và fine-tune. Chẩn đoán nào chỉ ra một vấn đề mà cả ba đều không thể khắc phục?
**Mức độ:** `Senior`

Prompting, retrieval và fine-tuning đều giả định đã có định nghĩa thành công rõ ràng và cách để kiểm tra nó. Không có tiêu chí thống nhất thì không cách nào đo lường được. Hai trường hợp khác cũng nằm ngoài cả ba: dữ liệu nguồn sai hoặc được chuẩn bị kém, thứ mà grounding sẽ lặp lại một cách trung thành, và một tác vụ vượt quá khả năng của model đã chọn, đòi hỏi một model khác hoặc thiết kế lại.
