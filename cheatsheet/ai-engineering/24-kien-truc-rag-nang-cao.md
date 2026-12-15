# 24. Kiến trúc RAG nâng cao

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#487** (`Senior`) — Trong thiết kế agentic RAG, điều gì thay đổi so với một pipeline tiêu chuẩn luôn chạy một lượt tìm kiếm trước khi sinh câu trả lời?
- **#488** (`Senior`) — Vì sao một hệ thống RAG lại viết lại tin nhắn của người dùng thành một hoặc nhiều truy vấn tìm kiếm trước khi truy xuất?
- **#489** (`Senior`) — Trợ lý RAG của bạn trả lời sai. Điều gì cho bạn biết lỗi nằm ở khâu truy xuất hay khâu sinh câu trả lời?
- **#490** (`Senior`) — Người dùng hỏi về hai gói dịch vụ, rồi viết 'còn gói thứ hai thì sao?'. Vì sao embedding nguyên văn câu hỏi tiếp theo đó lại truy xuất kém?
- **#491** (`Senior`) — Với câu 'Xe điện hoạt động thế nào và so với xe chạy xăng thì ra sao?', phân rã truy vấn làm gì?
- **#492** (`Senior`) — Vì sao một lượt truy xuất duy nhất thường thất bại với câu 'Ai quản lý nhóm sở hữu dịch vụ billing?'
- **#493** (`Senior`) — Khi nào một pipeline truy xuất cố định là lựa chọn tốt hơn so với việc cung cấp truy xuất dưới dạng tool cho một agent?
- **#494** (`Senior`) — Đánh đổi chính khi để một agent khám phá codebase bằng các tool list, grep và read thay vì truy vấn một index là gì?
- **#495** (`Senior`) — Trong contextual retrieval, mỗi chunk được xử lý thế nào trước khi đưa vào index?
- **#496** (`Senior`) — Contextual retrieval gọi mô hình một lần cho mỗi chunk kèm toàn bộ tài liệu nguồn. Điều gì giữ cho chi phí index đó ở mức hợp lý?
- **#497** (`Senior`) — Hai retriever có cùng recall at 10, nhưng một cái đặt đoạn văn liên quan ở vị trí đầu tiên, cái kia ở vị trí thứ chín. Chỉ số nào cho thấy sự khác biệt?
- **#498** (`Senior`) — Vì sao nên thêm hard negative, tức những đoạn văn trông có vẻ liên quan nhưng không trả lời câu hỏi, vào bộ test truy xuất?
- **#499** (`Senior`) — Để truy ra vì sao một câu trả lời RAG bị sai, mỗi request nên ghi lại những gì?
- **#500** (`Senior`) — Vì sao quyền truy cập tài liệu phải được áp dụng dưới dạng filter bên trong tìm kiếm thay vì một chỉ dẫn trong prompt?
- **#501** (`Senior`) — Rủi ro chính khi phục vụ nhiều tenant từ một index dùng chung thay vì mỗi tenant một index là gì?
- **#502** (`Senior`) — Một tài liệu chính sách đã bị xóa khỏi hệ thống nguồn, vậy mà vài tuần sau trợ lý vẫn trích dẫn nó. Nguyên nhân khả dĩ là gì?
- **#503** (`Senior`) — Một trợ lý có thể tìm kiếm trong tài liệu sản phẩm, ticket hỗ trợ và mã nguồn. Định tuyến truy vấn bổ sung điều gì trước khi truy xuất?
- **#504** (`Senior`) — Vì sao lại index các chunk nhỏ nhưng truyền cho mô hình mục cha hoặc các chunk lân cận quanh mỗi kết quả?
- **#505** (`Senior`) — Năm kết quả đầu là các bản gần như sao chép của cùng một đoạn văn từ các phiên bản trang khác nhau. Vì sao đó là vấn đề, và điều gì giúp ích?
- **#506** (`Senior`) — Người dùng hỏi 'Tổng doanh thu theo từng khu vực quý trước là bao nhiêu?' trên một cơ sở dữ liệu bán hàng. Cách truy xuất nào phù hợp?
- **#507** (`Senior`) — Làm sao đo được việc một trợ lý RAG có nói đúng lúc rằng nó không tìm thấy câu trả lời hay không?
- **#508** (`Senior`) — Pipeline của bạn luôn viết lại truy vấn và rerank kết quả, và độ trễ quá cao. Cách hợp lý để giảm nó là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #487. Trong thiết kế agentic RAG, điều gì thay đổi so với một pipeline tiêu chuẩn luôn chạy một lượt tìm kiếm trước khi sinh câu trả lời?
**Mức độ:** `Senior`

Trong agentic RAG, truy xuất trở thành một tool mà mô hình gọi khi cần: nó suy luận về truy vấn, đánh giá các kết quả trung gian và lặp lại cho đến khi có đủ ngữ cảnh. Pipeline không còn cố định thời điểm hay số lần tìm kiếm, nên mô hình có thể diễn đạt lại truy vấn sau khi đọc thấy kết quả yếu.

### #488. Vì sao một hệ thống RAG lại viết lại tin nhắn của người dùng thành một hoặc nhiều truy vấn tìm kiếm trước khi truy xuất?
**Mức độ:** `Senior`

Việc viết lại sửa lỗi chính tả, thêm từ đồng nghĩa và từ khóa còn thiếu, và có thể tạo ra nhiều biến thể được tìm kiếm song song với truy vấn gốc. Điểm đánh đổi: một bản viết lại có thể làm mất các thuật ngữ chính xác như mã sản phẩm hay mã định danh, nên giữ truy vấn gốc trong tập tìm kiếm sẽ bảo vệ các tra cứu rất cụ thể.

### #489. Trợ lý RAG của bạn trả lời sai. Điều gì cho bạn biết lỗi nằm ở khâu truy xuất hay khâu sinh câu trả lời?
**Mức độ:** `Senior`

Recall at k đo xem bao nhiêu đoạn văn liên quan lọt vào top k; precision at k đo tỷ lệ phần liên quan trong top k. Với các đoạn văn được gán nhãn cho từng câu hỏi, bạn thấy được văn bản đúng có được truy xuất hay không. Nếu recall cao mà câu trả lời vẫn sai, vấn đề nằm ở prompt hoặc khâu sinh, không phải ở tìm kiếm.

### #490. Người dùng hỏi về hai gói dịch vụ, rồi viết 'còn gói thứ hai thì sao?'. Vì sao embedding nguyên văn câu hỏi tiếp theo đó lại truy xuất kém?
**Mức độ:** `Senior`

Search engine chỉ thấy văn bản mà nó nhận được, và 'gói thứ hai' không mang chủ đề nào. Một bước viết lại đọc các lượt gần đây và thay các từ tham chiếu bằng thực thể mà chúng chỉ tới, tạo ra một truy vấn đứng độc lập được. API là stateless, nhưng ứng dụng giữ lịch sử và có thể truyền nó cho bước đó.

### #491. Với câu 'Xe điện hoạt động thế nào và so với xe chạy xăng thì ra sao?', phân rã truy vấn làm gì?
**Mức độ:** `Senior`

Mỗi câu hỏi con nhắm tới các đoạn văn trả lời một phần, nên một embedding duy nhất của cả câu hỏi không còn phải nằm lưng chừng giữa hai chủ đề. Các kết quả đầu tích lũy được sau đó được đưa cho mô hình cùng câu hỏi gốc. Hãy quyết định có phân rã hay không trước khi tìm kiếm: câu hỏi dữ kiện đơn giản chẳng được lợi gì từ việc này.

### #492. Vì sao một lượt truy xuất duy nhất thường thất bại với câu 'Ai quản lý nhóm sở hữu dịch vụ billing?'
**Mức độ:** `Senior`

Đây là câu hỏi multi-hop: trước tiên bạn phải tìm nhóm nào sở hữu dịch vụ billing, rồi tìm người quản lý của nhóm đó. Truy vấn cho bước thứ hai chưa tồn tại cho đến khi đọc kết quả đầu tiên, nên các bước phụ thuộc nhau và chạy tuần tự, khác với các câu hỏi con độc lập có thể chạy song song.

### #493. Khi nào một pipeline truy xuất cố định là lựa chọn tốt hơn so với việc cung cấp truy xuất dưới dạng tool cho một agent?
**Mức độ:** `Senior`

Một pipeline cố định chạy cùng các bước mỗi lần, giúp độ trễ, chi phí và hành vi dự đoán được và dễ kiểm thử. Một agent thêm một lần gọi mô hình cho mỗi bước và có thể lặp vòng hoặc chọn nhầm tool, nên nó chỉ đáng giá với các câu hỏi nhiều bước, nhiều nguồn hoặc cần lặp lại, chứ không phải khi một lượt tìm đã đủ trả lời.

### #494. Đánh đổi chính khi để một agent khám phá codebase bằng các tool list, grep và read thay vì truy vấn một index là gì?
**Mức độ:** `Senior`

Việc khám phá just-in-time chỉ giữ các tham chiếu nhẹ như đường dẫn file và chỉ tải nội dung khi cần, nên không có gì bị lỗi thời trong một index riêng. Cái giá là tốc độ: khám phá lúc runtime chậm hơn đọc kết quả tính sẵn, và nếu không có hướng dẫn tool tốt, agent có thể tiêu tốn ngữ cảnh vào những ngõ cụt.

### #495. Trong contextual retrieval, mỗi chunk được xử lý thế nào trước khi đưa vào index?
**Mức độ:** `Senior`

Một chunk như 'doanh thu tăng so với quý trước' mất đi thông tin về công ty và giai đoạn mà nó mô tả. Một mô hình đọc toàn bộ tài liệu và viết một đoạn ngữ cảnh ngắn cho từng chunk; văn bản đã được bổ sung này sau đó được đưa vào cả embedding index lẫn lexical index BM25, nên cả hai kiểu tìm kiếm đều khớp được trên nó.

### #496. Contextual retrieval gọi mô hình một lần cho mỗi chunk kèm toàn bộ tài liệu nguồn. Điều gì giữ cho chi phí index đó ở mức hợp lý?
**Mức độ:** `Senior`

Mọi request cho từng chunk đều bắt đầu bằng cùng một tài liệu dài, theo sau là một chunk khác nhau. Đặt tài liệu lên đầu và cache nó nghĩa là nó được ghi vào cache một lần, rồi được đọc với giá chỉ bằng một phần nhỏ giá input cho mỗi chunk tiếp theo. Cách này chỉ hiệu quả nếu prefix tài liệu giống hệt nhau và đứng trước phần thay đổi.

### #497. Hai retriever có cùng recall at 10, nhưng một cái đặt đoạn văn liên quan ở vị trí đầu tiên, cái kia ở vị trí thứ chín. Chỉ số nào cho thấy sự khác biệt?
**Mức độ:** `Senior`

Recall và precision at k dựa trên tập hợp: chúng bỏ qua vị trí của đoạn văn liên quan trong top k. Reciprocal rank dùng vị trí của kết quả liên quan đầu tiên; DCG và nDCG chiết khấu mỗi kết quả liên quan theo thứ hạng của nó và có thể dùng nhãn phân cấp. Vị trí quan trọng khi chỉ vài đoạn văn đầu tiên vừa với prompt.

### #498. Vì sao nên thêm hard negative, tức những đoạn văn trông có vẻ liên quan nhưng không trả lời câu hỏi, vào bộ test truy xuất?
**Mức độ:** `Senior`

Một bộ test truy xuất hữu ích bắt đầu từ câu hỏi thật của người dùng, mỗi câu được gán nhãn với các đoạn văn trả lời nó. Hard negative, chẳng hạn cùng một quy trình nhưng cho phiên bản sản phẩm khác, là nơi lỗi xếp hạng xảy ra trong production; gán nhãn chúng là không liên quan giúp các chỉ số precision và xếp hạng bắt được retriever nhầm lẫn giữa các kết quả gần giống.

### #499. Để truy ra vì sao một câu trả lời RAG bị sai, mỗi request nên ghi lại những gì?
**Mức độ:** `Senior`

Với các truy vấn đã gửi và các đoạn văn đã xếp hạng, bạn phân biệt được một bản viết lại tồi với một lần truy xuất bị trượt, và một lần truy xuất bị trượt với lỗi ở khâu sinh khi đoạn văn đúng đã nằm trong prompt. Dựng lại một request sau đó là không đáng tin vì index và nguồn dữ liệu thay đổi, nên hãy log ngay tại thời điểm đó, và chú ý đến quyền riêng tư của những gì bạn lưu.

### #500. Vì sao quyền truy cập tài liệu phải được áp dụng dưới dạng filter bên trong tìm kiếm thay vì một chỉ dẫn trong prompt?
**Mức độ:** `Senior`

Một khi đoạn văn đã nằm trong ngữ cảnh, một prompt injection hay đơn giản là một sai sót có thể làm nó lộ ra, nên đoạn văn an toàn là đoạn văn không bao giờ được truy xuất. Ứng dụng xác thực người dùng, suy ra các định danh nhóm đáng tin cậy và áp dụng filter trên mọi truy vấn; định danh do client cung cấp không bao giờ được tin. Các chunk phải kế thừa quyền truy cập của tài liệu cha.

### #501. Rủi ro chính khi phục vụ nhiều tenant từ một index dùng chung thay vì mỗi tenant một index là gì?
**Mức độ:** `Senior`

Index dùng chung cho mật độ cao nhất và chi phí thấp nhất, nhưng sự cô lập phụ thuộc vào việc ứng dụng thêm một filter tenant đáng tin cậy vào mọi truy vấn, mọi lần upload và mọi lần xóa. Mỗi tenant một index biến sự cô lập thành đặc tính cấu trúc, với chi phí cao hơn cho mỗi tenant. Index dùng chung cũng trộn lẫn thống kê tính điểm, nên tài liệu của tenant khác có thể làm lệch mức độ liên quan.

### #502. Một tài liệu chính sách đã bị xóa khỏi hệ thống nguồn, vậy mà vài tuần sau trợ lý vẫn trích dẫn nó. Nguyên nhân khả dĩ là gì?
**Mức độ:** `Senior`

Việc phát hiện thay đổi thường dựa vào timestamp, nhưng một file đã bị xóa không để lại gì để so sánh, nên việc xóa cần cơ chế riêng, chẳng hạn một cờ soft-delete được xử lý trước khi xóa vật lý. Trả về mỗi đoạn văn kèm ngày sửa đổi cuối cùng cũng giúp mô hình ưu tiên nguồn mới hơn khi hai nguồn mâu thuẫn nhau.

### #503. Một trợ lý có thể tìm kiếm trong tài liệu sản phẩm, ticket hỗ trợ và mã nguồn. Định tuyến truy vấn bổ sung điều gì trước khi truy xuất?
**Mức độ:** `Senior`

Định tuyến phân loại câu hỏi và gửi nó tới đúng khâu truy xuất chuyên biệt, giúp tiết kiệm token và tránh nhiễu từ các nguồn không liên quan. Nó có thể là một classifier trong workflow hoặc chính mô hình chọn giữa các tool được mô tả rõ ràng. Điểm liên quan thô từ các index khác nhau không so sánh được với nhau, nên chọn điểm cao nhất không phải là định tuyến.

### #504. Vì sao lại index các chunk nhỏ nhưng truyền cho mô hình mục cha hoặc các chunk lân cận quanh mỗi kết quả?
**Mức độ:** `Senior`

Một chunk nhỏ chỉ embed một ý, nên nó khớp tốt với một truy vấn cụ thể, nhưng tự nó có thể thiếu các định nghĩa hay điều kiện xung quanh. Lưu một parent key kèm mỗi chunk cho phép ứng dụng lấy mục bao quanh hoặc các chunk liền kề sau khi tìm kiếm. Cái giá là tốn nhiều token hơn cho mỗi kết quả, nên hãy giới hạn mức mở rộng.

### #505. Năm kết quả đầu là các bản gần như sao chép của cùng một đoạn văn từ các phiên bản trang khác nhau. Vì sao đó là vấn đề, và điều gì giúp ích?
**Mức độ:** `Senior`

Maximal marginal relevance giữ nguyên thứ hạng nhưng loại các kết quả quá giống với những kết quả đã chọn, với một tham số cân bằng giữa mức độ liên quan và sự đa dạng. Gộp theo một trường như document ID giúp giữ một kết quả cho mỗi nguồn. Loại bỏ các phiên bản cũ ngay lúc index sẽ xử lý tận gốc nguyên nhân thay vì triệu chứng.

### #506. Người dùng hỏi 'Tổng doanh thu theo từng khu vực quý trước là bao nhiêu?' trên một cơ sở dữ liệu bán hàng. Cách truy xuất nào phù hợp?
**Mức độ:** `Senior`

Phép tổng hợp trên nhiều dòng là một phép tính chính xác, không phải so khớp tương đồng: vector search trả về vài dòng gần giống, không bao giờ là một tổng được đảm bảo. Chuyển câu hỏi thành SQL hoặc một lời gọi API sẽ giao việc tính toán cho cơ sở dữ liệu, với quyền của chính người dùng và quyền truy cập chỉ đọc. Hãy kiểm tra tính hợp lệ của truy vấn được sinh ra trước khi chạy.

### #507. Làm sao đo được việc một trợ lý RAG có nói đúng lúc rằng nó không tìm thấy câu trả lời hay không?
**Mức độ:** `Senior`

Việc từ chối trả lời chỉ lộ ra trên những câu hỏi không có đáp án trong corpus, nên bộ test cần có chúng, cùng với các câu hỏi trả lời được để bắt lỗi từ chối quá mức. Hãy cho phép mô hình một cách rõ ràng được nói rằng nó thiếu thông tin; còn với bản thân khâu truy xuất, các câu hỏi không có đáp án này nên có điểm gần bằng không thay vì làm nổi lên các đoạn văn na ná.

### #508. Pipeline của bạn luôn viết lại truy vấn và rerank kết quả, và độ trễ quá cao. Cách hợp lý để giảm nó là gì?
**Mức độ:** `Senior`

Mỗi khâu thêm một lần gọi mô hình hoặc một lượt inference. Các câu hỏi dữ kiện đơn giản hiếm khi được lợi từ phân rã hay viết lại, và reranking chủ yếu đáng giá với các tập ứng viên rộng hoặc đã gộp. Hãy định tuyến theo loại truy vấn và xác nhận trên bộ test của bạn rằng việc bỏ một khâu không làm giảm recall hay chất lượng xếp hạng cho nhóm đó.
