# 08. Embeddings và Vector Search

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#144** (`Mid-level`) — Trong một hệ thống retrieval, text embedding là gì?
- **#145** (`Mid-level`) — Người dùng tìm 'canine' và tài liệu liên quan duy nhất lại ghi 'dog'. Cách tìm kiếm nào tìm ra nó, và vì sao?
- **#146** (`Mid-level`) — Khi so sánh hai vector embedding, cosine similarity đo điều gì?
- **#147** (`Mid-level`) — Nhà cung cấp embedding của bạn trả về các vector đã chuẩn hóa về độ dài một. Điều gì thay đổi nếu bạn xếp hạng theo dot product thay vì cosine similarity?
- **#148** (`Mid-level`) — Trong một ứng dụng RAG, mô hình embedding khác gì với mô hình sinh viết ra câu trả lời?
- **#149** (`Mid-level`) — Một nhóm xây dựng tính năng retrieval trên API của Claude. Phát biểu nào về embedding trên nền tảng đó là đúng?
- **#150** (`Mid-level`) — Vì sao bạn phải embed lại toàn bộ corpus khi chuyển sang một mô hình embedding khác?
- **#151** (`Mid-level`) — Vì sao một số mô hình embedding yêu cầu bạn chỉ rõ đầu vào là query hay tài liệu?
- **#152** (`Mid-level`) — Mô hình embedding của bạn có thể trả về vector ngắn hơn hoặc dài hơn. Khi chọn nhiều chiều hơn, bạn đang đánh đổi điều gì?
- **#153** (`Mid-level`) — Vì sao phần lớn vector search trong production dùng approximate nearest-neighbour search thay vì exact scan?
- **#154** (`Mid-level`) — Một vector index dựa trên đồ thị hoặc dựa trên cụm cho phép bạn đặt số candidate hoặc số partition mà mỗi query khám phá. Tăng giá trị này có tác dụng gì?
- **#155** (`Mid-level`) — Bạn giới hạn một vector search bằng một bộ lọc metadata rất chọn lọc, áp dụng sau bước tìm theo độ tương đồng. Vì sao nó có thể trả về quá ít kết quả?
- **#156** (`Mid-level`) — Người dùng dán nguyên một mã lỗi vào ô tìm kiếm hỗ trợ. Vì sao vector search thuần túy thường xếp bài viết đúng ở thứ hạng thấp?
- **#157** (`Mid-level`) — Hybrid search làm gì trong một retrieval pipeline?
- **#158** (`Mid-level`) — Khi gộp kết quả BM25 với kết quả vector, vì sao dùng reciprocal rank fusion thay vì cộng điểm thô?
- **#159** (`Mid-level`) — Trong một retrieval pipeline, reranker làm gì với các candidate do bước tìm kiếm đầu tiên trả về?
- **#160** (`Mid-level`) — Vì sao reranker được áp dụng trên một danh sách ngắn các candidate thay vì toàn bộ corpus?
- **#161** (`Mid-level`) — Đâu là lý do chính để lưu embedding trong một vector extension của database hiện có thay vì một vector database riêng?
- **#162** (`Mid-level`) — Bạn đánh đổi điều gì khi lượng tử hóa embedding đã lưu từ float 32-bit sang số nguyên 8-bit hoặc giá trị nhị phân?
- **#163** (`Mid-level`) — Nên chọn thế nào cho ngưỡng điểm tương đồng tối thiểu, mà dưới mức đó các đoạn văn truy xuất được sẽ bị loại bỏ?
- **#164** (`Mid-level`) — Bạn embed một tài liệu dài hơn giới hạn đầu vào của mô hình embedding. Điều gì có thể xảy ra, và vì sao đó là rủi ro?
- **#165** (`Mid-level`) — Ngoài retrieval, tác vụ nào có thể tái sử dụng chính các text embedding đó mà không cần gọi mô hình sinh?

---

## Câu hỏi & Câu trả lời nhanh

### #144. Trong một hệ thống retrieval, text embedding là gì?
**Mức độ:** `Mid-level`

Mô hình embedding ánh xạ văn bản thành một vector dày đặc (dense) gồm các số thực dấu phẩy động, sao cho khoảng cách nhỏ nghĩa là mức độ liên quan cao. Không thể chuyển nó ngược lại thành các từ ban đầu, và nó cũng không phải vector đếm từ: số lần xuất hiện của từ dạng sparse là thứ mà các phương pháp lexical xây dựng, và chúng chỉ khớp được các văn bản có chung từ.

### #145. Người dùng tìm 'canine' và tài liệu liên quan duy nhất lại ghi 'dog'. Cách tìm kiếm nào tìm ra nó, và vì sao?
**Mức độ:** `Mid-level`

Vector search so sánh ý nghĩa, nên một query cho canine sẽ rơi gần một đoạn văn về chó dù chúng không có từ nào chung. BM25 là một hàm kiểu TF-IDF: tần suất và độ hiếm của từ chỉ làm tăng điểm của những tài liệu thực sự chứa từ trong query, nên một đoạn văn không hề nhắc đến canine sẽ không nhận được điểm nào từ nó.

### #146. Khi so sánh hai vector embedding, cosine similarity đo điều gì?
**Mức độ:** `Mid-level`

Cosine similarity là dot product chia cho tích độ dài của hai vector, cho ra cosine của góc giữa chúng. Độ dài bị loại bỏ, điều này phù hợp với văn bản, nơi hướng mang ý nghĩa. Dot product thô thì tăng theo độ dài vector, và khoảng cách Euclid cũng tính cả chênh lệch độ dài, trừ khi các vector đã được chuẩn hóa.

### #147. Nhà cung cấp embedding của bạn trả về các vector đã chuẩn hóa về độ dài một. Điều gì thay đổi nếu bạn xếp hạng theo dot product thay vì cosine similarity?
**Mức độ:** `Mid-level`

Với vector có độ dài đơn vị, mẫu số của cosine similarity bằng một, nên cosine và dot product là cùng một con số, và khoảng cách Euclid cũng cho ra đúng thứ tự đó. Dot product bỏ qua bước tính norm nên nhanh hơn một chút. Thiên lệch theo độ dài chỉ xuất hiện khi các vector không được chuẩn hóa.

### #148. Trong một ứng dụng RAG, mô hình embedding khác gì với mô hình sinh viết ra câu trả lời?
**Mức độ:** `Mid-level`

Mô hình embedding và mô hình sinh là các mô hình riêng biệt, thường nằm sau các endpoint riêng. Mô hình embedding chỉ biến đầu vào thành một vector số dùng để so sánh; nó không viết hay tóm tắt văn bản. Trong RAG, mô hình embedding phục vụ retrieval còn mô hình sinh viết câu trả lời từ các đoạn văn được truy xuất.

### #149. Một nhóm xây dựng tính năng retrieval trên API của Claude. Phát biểu nào về embedding trên nền tảng đó là đúng?
**Mức độ:** `Mid-level`

Hướng dẫn về embedding của Anthropic nói rằng họ không cung cấp mô hình embedding riêng và nêu tên Voyage AI là một nhà cung cấp, đồng thời khuyên các nhóm đánh giá nhiều nhà cung cấp khác nhau. Ngược lại, OpenAI và Google cung cấp mô hình embedding ngay trong các APIs của họ. Một response của Claude chứa văn bản và thông tin token usage, không bao giờ chứa vector.

### #150. Vì sao bạn phải embed lại toàn bộ corpus khi chuyển sang một mô hình embedding khác?
**Mức độ:** `Mid-level`

Mỗi mô hình embedding định nghĩa không gian vector riêng, nên một query được embed bằng mô hình này không thể so sánh với các tài liệu được embed bằng mô hình khác, kể cả khi hai vector có cùng độ dài. Google cho biết hai thế hệ mô hình embedding của họ không tương thích với nhau và việc nâng cấp đồng nghĩa với embed lại toàn bộ dữ liệu hiện có. Hãy lên kế hoạch đổi mô hình như một lần reindex toàn bộ.

### #151. Vì sao một số mô hình embedding yêu cầu bạn chỉ rõ đầu vào là query hay tài liệu?
**Mức độ:** `Mid-level`

Một số mô hình nhận một input type, query hoặc document, và thêm vào đầu một chỉ dẫn riêng theo vai trò trước khi mã hóa. Cả hai vector vẫn ở cùng không gian với cùng số chiều, nên vẫn so sánh được; gợi ý này chỉ tinh chỉnh mỗi bên cho retrieval. Voyage AI khuyên không bao giờ bỏ qua nó khi làm retrieval, và các mô hình Gemini cũng làm điều tương tự thông qua task type hoặc tiền tố văn bản.

### #152. Mô hình embedding của bạn có thể trả về vector ngắn hơn hoặc dài hơn. Khi chọn nhiều chiều hơn, bạn đang đánh đổi điều gì?
**Mức độ:** `Mid-level`

Embedding lớn hơn nhìn chung tốn nhiều tài nguyên tính toán, bộ nhớ và lưu trữ hơn, và mỗi phép so sánh độ tương đồng đều đi qua mọi chiều. Một số mô hình có thể trả về vector ngắn hơn mà chất lượng chỉ giảm chút ít, nên kích thước là một lựa chọn để tinh chỉnh. Số chiều không liên quan gì đến số token đầu vào mà mô hình chấp nhận.

### #153. Vì sao phần lớn vector search trong production dùng approximate nearest-neighbour search thay vì exact scan?
**Mức độ:** `Mid-level`

Exact search so sánh query với mọi vector đã lưu: recall hoàn hảo, nhưng chi phí tăng theo corpus. Các thuật toán xấp xỉ dùng đồ thị hoặc partition để chỉ xem xét một tập con hứa hẹn, chấp nhận mất một chút độ chính xác. Exact scan vẫn hữu ích để tạo ground truth, dùng để đo xem approximate index mất bao nhiêu recall.

### #154. Một vector index dựa trên đồ thị hoặc dựa trên cụm cho phép bạn đặt số candidate hoặc số partition mà mỗi query khám phá. Tăng giá trị này có tác dụng gì?
**Mức độ:** `Mid-level`

Trong index dựa trên cụm, query chỉ ghé các partition gần nhất; trong index dựa trên đồ thị, nó giữ một hàng đợi candidate khi duyệt đồ thị. Khám phá nhiều hơn sẽ tìm được nhiều láng giềng thật hơn nhưng mất nhiều thời gian hơn, và ghé mọi partition thì trở thành exact search. Các thiết lập lúc build, như số liên kết mỗi node, chủ yếu quyết định bộ nhớ và thời gian build.

### #155. Bạn giới hạn một vector search bằng một bộ lọc metadata rất chọn lọc, áp dụng sau bước tìm theo độ tương đồng. Vì sao nó có thể trả về quá ít kết quả?
**Mức độ:** `Mid-level`

Với post-filtering, engine trước tiên giữ top k vector gần nhất, rồi loại những vector không qua bộ lọc; với bộ lọc chọn lọc, còn lại rất ít hoặc không còn gì, trong khi các tài liệu khớp xếp ngay bên dưới không bao giờ xuất hiện. Pre-filtering áp bộ lọc ngay trong quá trình tìm kiếm và trả về k kết quả nếu có đủ, đổi lại độ trễ cao hơn.

### #156. Người dùng dán nguyên một mã lỗi vào ô tìm kiếm hỗ trợ. Vì sao vector search thuần túy thường xếp bài viết đúng ở thứ hạng thấp?
**Mức độ:** `Mid-level`

Embedding mã hóa ý nghĩa tổng thể, nên hai mã chỉ khác nhau một ký tự, hay một tên sản phẩm hiếm gặp, có thể rơi gần các văn bản không liên quan. Lexical search khớp đúng từ khóa, và BM25 thưởng điểm cho các từ hiếm trong corpus, mà mã chính xác thường là như vậy. Đây là lý do định danh, ngày tháng và tên riêng phù hợp hơn với tìm kiếm theo từ khóa.

### #157. Hybrid search làm gì trong một retrieval pipeline?
**Mức độ:** `Mid-level`

Hybrid search gửi một request chạy song song một query full-text và một query vector, rồi hợp nhất hai danh sách đã xếp hạng thành một tập kết quả duy nhất. Nó giữ được độ chính xác của từ khóa chính xác và phạm vi bao phủ của việc khớp theo ý nghĩa, và thường tốt hơn từng phương pháp riêng lẻ. Định tuyến mỗi query sang chỉ một phương pháp là một thiết kế khác.

### #158. Khi gộp kết quả BM25 với kết quả vector, vì sao dùng reciprocal rank fusion thay vì cộng điểm thô?
**Mức độ:** `Mid-level`

Điểm BM25 không có giới hạn trên trong khi độ tương đồng vector nằm trong một khoảng hẹp, nên cộng chúng lại khiến một phương pháp vô tình lấn át phương pháp kia. Reciprocal rank fusion cho mỗi tài liệu một điểm dựa trên vị trí của nó trong từng danh sách, bằng một chia cho thứ hạng cộng một hằng số nhỏ, rồi cộng các điểm đó lại, nên những mục xếp cao ở nhiều danh sách sẽ được đẩy lên.

### #159. Trong một retrieval pipeline, reranker làm gì với các candidate do bước tìm kiếm đầu tiên trả về?
**Mức độ:** `Mid-level`

Reranker nhận query và một danh sách candidate, chấm điểm mức độ mỗi candidate trả lời query đó, rồi trả chúng về theo thứ tự mới. Nó không tìm kiếm lại trong corpus và không viết nội dung mới. Vì đọc query và đoạn văn cùng lúc, nó có thể đánh giá mức liên quan tinh tế hơn so với việc so sánh hai vector được tính riêng rẽ.

### #160. Vì sao reranker được áp dụng trên một danh sách ngắn các candidate thay vì toàn bộ corpus?
**Mức độ:** `Mid-level`

Embedding của tài liệu có thể được tính một lần, từ trước, nhưng điểm của reranker phụ thuộc vào query, nên mọi candidate phải được chấm khi query đến. Công việc này tốn nhiều thời gian và tài nguyên, nên các dịch vụ tìm kiếm giới hạn số lượng đầu vào. Bước đầu tiên nhắm đến recall, sau đó reranker dành ngân sách cho precision.

### #161. Đâu là lý do chính để lưu embedding trong một vector extension của database hiện có thay vì một vector database riêng?
**Mức độ:** `Mid-level`

Một vector store tích hợp giữ embedding trong cùng database với dữ liệu gốc, giúp tránh sao chép dữ liệu sang một hệ thống riêng và giữ vector nhất quán với các dòng dữ liệu. Một vector database chuyên dụng lưu vector kèm một ít metadata, tách biệt khỏi nguồn. Cả hai đều dựa vào approximate index ở quy mô lớn, và không cái nào khiến vector từ các mô hình khác nhau có thể so sánh được.

### #162. Bạn đánh đổi điều gì khi lượng tử hóa embedding đã lưu từ float 32-bit sang số nguyên 8-bit hoặc giá trị nhị phân?
**Mức độ:** `Mid-level`

Chuyển float sang số nguyên 8-bit hoặc từng bit đơn lẻ giúp giảm lưu trữ và bộ nhớ nhiều lần, từ đó giảm chi phí. Các giá trị nhỏ hơn mang ít thông tin hơn, nên chất lượng retrieval có thể giảm; các dịch vụ tìm kiếm bù lại bằng cách oversampling candidate và chấm điểm lại chúng bằng vector độ chính xác đầy đủ. Rút ngắn vector là một đòn bẩy riêng, có thể kết hợp thêm.

### #163. Nên chọn thế nào cho ngưỡng điểm tương đồng tối thiểu, mà dưới mức đó các đoạn văn truy xuất được sẽ bị loại bỏ?
**Mức độ:** `Mid-level`

Nearest-neighbour search luôn trả về k kết quả, kể cả với query lạc đề, nên một đoạn văn có thể gần nhất mà vẫn không trả lời được câu hỏi. Thang điểm phụ thuộc vào mô hình, thước đo và đôi khi cả phép biến đổi của search engine, nên không tồn tại ngưỡng chung cho mọi trường hợp. Hãy chọn ngưỡng dựa trên các query có gán nhãn, và tránh đặt ngưỡng trên điểm hybrid đã fusion.

### #164. Bạn embed một tài liệu dài hơn giới hạn đầu vào của mô hình embedding. Điều gì có thể xảy ra, và vì sao đó là rủi ro?
**Mức độ:** `Mid-level`

Hành vi tùy thuộc nhà cung cấp: một số embedding APIs từ chối đầu vào vượt giới hạn bằng một lỗi, số khác âm thầm cắt bớt, đôi khi là mặc định. Đầu vào bị cắt vẫn trả về một vector bình thường, chỉ được tạo từ phần đầu, nên nội dung gần cuối trở nên không thể truy xuất mà không có lỗi nào. Hãy đếm token trước khi embed và chia nhỏ các tài liệu dài.

### #165. Ngoài retrieval, tác vụ nào có thể tái sử dụng chính các text embedding đó mà không cần gọi mô hình sinh?
**Mức độ:** `Mid-level`

Cùng các vector đó phục vụ được clustering, phân loại theo nhãn gần nhất, gợi ý (recommendation), phát hiện bất thường và nhận diện các bản gần trùng lặp, tất cả đều bằng cách so sánh khoảng cách, không cần gọi mô hình sinh. Embedding không thể giải mã ngược thành văn bản, và đếm chính xác số lần nhắc đến là việc của lexical query hoặc database, không phải của khoảng cách vector.
