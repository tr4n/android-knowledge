# 30. GenAI & LangChain

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#628** (`Senior`) — LLM (Large Language Model) là gì?
- **#629** (`Senior`) — Sự khác biệt chính giữa prompting zero-shot và few-shot là gì?
- **#630** (`Senior`) — Chain-of-thought (CoT) prompting là gì?
- **#631** (`Senior`) — LangChain là gì và mục tiêu chính của nó là gì?
- **#632** (`Senior`) — Chain trong LangChain là gì?
- **#633** (`Senior`) — Vai trò của Memory trong LangChain là gì?
- **#634** (`Senior`) — Agent trong LangChain là gì?
- **#635** (`Senior`) — RAG (Retrieval Augmented Generation) là gì?
- **#636** (`Senior`) — Vector store là gì trong ngữ cảnh các ứng dụng LLM?
- **#637** (`Senior`) — Embedding là gì trong ngữ cảnh của NLP và LLMs?
- **#638** (`Senior`) — Số đo nào thường được sử dụng để đo độ tương đồng giữa hai embeddings?
- **#639** (`Senior`) — Trong một pipeline RAG, thứ tự đúng của các bước chính là gì?
- **#640** (`Senior`) — Chunking là gì trong ngữ cảnh chuẩn bị tài liệu cho RAG?
- **#641** (`Senior`) — Ưu điểm chính của FAISS so với tìm kiếm vét cạn trong vector store là gì?
- **#642** (`Senior`) — Tham số temperature trong các cuộc gọi API LLM là gì?
- **#643** (`Senior`) — Ảo giác (hallucination) là gì trong ngữ cảnh của LLMs?
- **#644** (`Senior`) — Sự khác biệt giữa LLM và mô hình embedding là gì?
- **#645** (`Senior`) — Một LangChain agent quyết định sử dụng tool nào như thế nào?
- **#646** (`Senior`) — Top_p (nucleus sampling) là gì trong cấu hình LLM?
- **#647** (`Senior`) — Tại sao sử dụng prompt template thay vì nối chuỗi đơn giản?
- **#648** (`Senior`) — Context window (cửa sổ ngữ cảnh) của LLM là gì?
- **#649** (`Senior`) — Sự khác biệt giữa Chroma, Pinecone và FAISS cho việc lưu trữ vector là gì?
- **#650** (`Senior`) — System prompt là gì và nó ảnh hưởng đến hành vi của LLM như thế nào?
- **#651** (`Senior`) — Ưu điểm chính của kiến trúc LCEL (LangChain Expression Language) là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #628. LLM (Large Language Model) là gì?
**Mức độ:** `Senior`

LLM là một mô hình deep learning được huấn luyện trên lượng văn bản khổng lồ để hiểu và tạo ra ngôn ngữ tự nhiên. Các mô hình này sử dụng kiến trúc Transformer với hàng tỷ tham số, cho phép chúng nắm bắt các sắc thái ngôn ngữ, tuân theo các chỉ dẫn phức tạp và tạo ra văn bản mạch lạc. GPT-4, Claude và Gemini là ví dụ về các LLM được sử dụng trong sản xuất.

### #629. Sự khác biệt chính giữa prompting zero-shot và few-shot là gì?
**Mức độ:** `Senior`

Zero-shot prompting yêu cầu mô hình thực hiện một nhiệm vụ mà không cung cấp ví dụ trước, chỉ dựa vào hướng dẫn. Few-shot prompting bao gồm một vài ví dụ cặp đầu vào/đầu ra trong prompt để hướng dẫn mô hình. Few-shot thường cải thiện hiệu suất trên các nhiệm vụ cụ thể vì mô hình có thể suy ra định dạng và phong cách mong đợi từ các ví dụ được cung cấp.

### #630. Chain-of-thought (CoT) prompting là gì?
**Mức độ:** `Senior`

Chain-of-thought prompting là một kỹ thuật khuyến khích LLM phân tích lập luận của mình từng bước trước khi đưa ra câu trả lời cuối cùng. Bằng cách thêm các cụm từ như 'Hãy suy nghĩ từng bước' hoặc hiển thị các ví dụ về lập luận, hiệu suất trên các nhiệm vụ lập luận logic, toán học hoặc đa bước được cải thiện đáng kể. Phương pháp này cũng làm cho quá trình ra quyết định minh bạch và có thể kiểm chứng hơn.

### #631. LangChain là gì và mục tiêu chính của nó là gì?
**Mức độ:** `Senior`

LangChain là một framework mã nguồn mở giúp việc phát triển các ứng dụng dựa trên LLM trở nên dễ dàng. Mục tiêu chính của nó là dễ dàng kết hợp LLM với các nguồn dữ liệu và công cụ khác thông qua các trừu tượng như chains, agents và memory. LangChain chuẩn hóa các tương tác với các nhà cung cấp LLM khác nhau (OpenAI, Anthropic, Google) và đơn giản hóa việc tạo các ứng dụng phức tạp như chatbots, hệ thống RAG hoặc các agent tự động.

### #632. Chain trong LangChain là gì?
**Mức độ:** `Senior`

Một chain trong LangChain là một chuỗi các cuộc gọi có thể kết hợp được, kết hợp nhiều thành phần (LLMs, prompts, parsers, retrievers) để hoàn thành một nhiệm vụ phức tạp. Đầu ra của một thành phần trở thành đầu vào của thành phần tiếp theo, cho phép tạo ra các pipeline mô-đun và có thể tái sử dụng. Ví dụ, một chain có thể truy xuất tài liệu, định dạng chúng thành prompt, gọi LLM, sau đó phân tích phản hồi thành định dạng có cấu trúc.

### #633. Vai trò của Memory trong LangChain là gì?
**Mức độ:** `Senior`

Memory trong LangChain cho phép duy trì thông tin giữa các cuộc gọi LLM khác nhau, do đó tạo ra ngữ cảnh hội thoại. Nó lưu trữ lịch sử trao đổi (tin nhắn người dùng và phản hồi) và có thể chèn lại vào các prompt tiếp theo. Có nhiều loại bộ nhớ: ConversationBufferMemory giữ tất cả lịch sử, ConversationSummaryMemory tóm tắt các trao đổi, và ConversationBufferWindowMemory chỉ giữ K tin nhắn cuối cùng.

### #634. Agent trong LangChain là gì?
**Mức độ:** `Senior`

Một Agent trong LangChain là một thành phần sử dụng LLM như một động cơ lập luận để quyết định một cách năng động những hành động cần thực hiện và theo thứ tự nào. Không giống như chains tuân theo một chuỗi được xác định trước, một agent có thể chọn từ một tập hợp các tools (máy tính, tìm kiếm web, cơ sở dữ liệu) dựa trên truy vấn. LLM phân tích tình huống, chọn tool phù hợp, quan sát kết quả và lặp lại cho đến khi giải quyết được vấn đề.

### #635. RAG (Retrieval Augmented Generation) là gì?
**Mức độ:** `Senior`

RAG là một kiến trúc kết hợp truy xuất thông tin với tạo văn bản bởi LLM. Thay vì chỉ dựa vào kiến thức được mã hóa trong các trọng số của mô hình, RAG trước tiên tìm kiếm các tài liệu liên quan trong cơ sở kiến thức bên ngoài, sau đó chèn chúng vào prompt để ngữ cảnh hóa việc tạo sinh. Điều này cho phép LLM phản hồi với thông tin cập nhật, cụ thể theo lĩnh vực trong khi giảm ảo giác.

### #636. Vector store là gì trong ngữ cảnh các ứng dụng LLM?
**Mức độ:** `Senior`

Vector store là một cơ sở dữ liệu chuyên về lưu trữ và tìm kiếm vector (embeddings). Trong ngữ cảnh LLM, các tài liệu được chuyển đổi thành embeddings số học nắm bắt ý nghĩa ngữ nghĩa của chúng. Vector store sau đó cho phép nhanh chóng tìm thấy các tài liệu tương tự nhất với một truy vấn thông qua các thuật toán tìm kiếm láng giềng gần nhất xấp xỉ (ANN). FAISS, Pinecone, Chroma và Weaviate là những ví dụ phổ biến về vector store.

### #637. Embedding là gì trong ngữ cảnh của NLP và LLMs?
**Mức độ:** `Senior`

Embedding là một biểu diễn vector dày đặc của văn bản (từ, câu hoặc tài liệu) trong một không gian có chiều cố định. Các vector này nắm bắt ý nghĩa ngữ nghĩa của văn bản sao cho các văn bản tương tự gần nhau trong không gian vector. Các mô hình như OpenAI text-embedding-ada-002 hoặc Sentence-BERT tạo ra các embeddings được sử dụng cho tìm kiếm ngữ nghĩa, phân cụm hoặc làm đầu vào cho hệ thống RAG.

### #638. Số đo nào thường được sử dụng để đo độ tương đồng giữa hai embeddings?
**Mức độ:** `Senior`

Cosine similarity là số đo tiêu chuẩn để so sánh các embeddings văn bản. Nó đo góc giữa hai vector, tạo ra giá trị giữa -1 và 1 (hoặc 0 và 1 đối với embeddings dương). Giá trị gần 1 cho thấy độ tương đồng ngữ nghĩa mạnh. Khoảng cách Euclidean cũng có thể được sử dụng, nhưng cosine similarity được ưa thích vì nó bất biến với độ lớn vector, làm cho nó mạnh mẽ trước sự khác biệt về độ dài văn bản.

### #639. Trong một pipeline RAG, thứ tự đúng của các bước chính là gì?
**Mức độ:** `Senior`

Một pipeline RAG tuân theo một chuỗi chính xác: trước tiên, truy vấn của người dùng được chuyển đổi thành embedding. Sau đó, embedding này được sử dụng để tìm kiếm các tài liệu tương tự nhất trong vector store. Các tài liệu được truy xuất sau đó được chèn vào một prompt template với câu hỏi ban đầu. Cuối cùng, prompt được làm phong phú này được gửi đến LLM để tạo ra một phản hồi có ngữ cảnh. Kiến trúc này gắn các phản hồi LLM với dữ liệu thực tế bên ngoài.

### #640. Chunking là gì trong ngữ cảnh chuẩn bị tài liệu cho RAG?
**Mức độ:** `Senior`

Chunking liên quan đến việc chia nhỏ tài liệu thành các phân đoạn có kích thước phù hợp trước khi lập chỉ mục chúng trong vector store. LLMs có giới hạn ngữ cảnh (token) và embeddings hoạt động tốt hơn trên các đoạn văn nhất quán. Chunking tốt bảo tồn ý nghĩa bằng cách tôn trọng các ranh giới tự nhiên (đoạn văn, phần) trong khi duy trì kích thước cho phép tìm kiếm chính xác. Các chiến lược nâng cao bao gồm chunking với overlap để không mất ngữ cảnh ở các ranh giới.

### #641. Ưu điểm chính của FAISS so với tìm kiếm vét cạn trong vector store là gì?
**Mức độ:** `Senior`

FAISS (Facebook AI Similarity Search) sử dụng các thuật toán tìm kiếm láng giềng gần nhất xấp xỉ (ANN) nhanh hơn nhiều so với tìm kiếm vét cạn, với cái giá là mất độ chính xác nhẹ. Với các index như IVF (Inverted File) hoặc HNSW, FAISS có thể tìm kiếm trong số hàng triệu vector trong vài mili giây, nơi tìm kiếm vét cạn sẽ mất hàng giây. Điều này rất cần thiết cho các ứng dụng RAG sản xuất yêu cầu phản hồi thời gian thực.

### #642. Tham số temperature trong các cuộc gọi API LLM là gì?
**Mức độ:** `Senior`

Tham số temperature kiểm soát mức độ ngẫu nhiên trong việc tạo văn bản bởi LLM. Temperature 0 làm cho mô hình mang tính quyết định, luôn chọn token có khả năng cao nhất. Temperature cao (0,7-1,0) tăng tính đa dạng và sáng tạo của phản hồi nhưng có thể tạo ra sự không nhất quán. Đối với các nhiệm vụ thực tế như trích xuất thông tin hoặc RAG, temperature thấp (0-0,3) được ưu tiên. Đối với việc tạo sinh sáng tạo, giá trị cao hơn là phù hợp.

### #643. Ảo giác (hallucination) là gì trong ngữ cảnh của LLMs?
**Mức độ:** `Senior`

Ảo giác xảy ra khi LLM tạo ra thông tin có vẻ hợp lý nhưng không chính xác về mặt thực tế hoặc bị bịa đặt. Mô hình có thể trích dẫn các nguồn không tồn tại, bịa ra sự thật hoặc trộn lẫn thông tin một cách sai lầm. Ảo giác là một thách thức lớn của LLM vì mô hình tạo ra văn bản nhất quán về mặt thống kê mà không xác minh tính chân thực. RAG và grounding trong các nguồn bên ngoài là các kỹ thuật để giảm vấn đề này.

### #644. Sự khác biệt giữa LLM và mô hình embedding là gì?
**Mức độ:** `Senior`

LLM là một mô hình tạo sinh tạo ra văn bản từng token bằng cách dự đoán phần tử tiếp theo trong một chuỗi. Mô hình embedding, ngược lại, biến đổi văn bản hoàn chỉnh thành một vector có chiều cố định đại diện cho ý nghĩa ngữ nghĩa của nó. LLMs được sử dụng cho tạo sinh, đối thoại và lập luận. Các mô hình embedding được sử dụng cho tìm kiếm ngữ nghĩa, phân cụm và làm đầu vào cho hệ thống RAG. Chúng là các kiến trúc bổ sung trong các ứng dụng GenAI.

### #645. Một LangChain agent quyết định sử dụng tool nào như thế nào?
**Mức độ:** `Senior`

Agent sử dụng chính LLM làm động cơ lập luận. Nó nhận mô tả về tất cả các tools có sẵn (tên, mô tả, tham số) và truy vấn của người dùng. LLM phân tích tình huống và quyết định gọi tool nào với những đối số nào. Sau khi quan sát kết quả, nó có thể chọn gọi một tool khác hoặc xây dựng phản hồi cuối cùng. Quá trình suy nghĩ-hành động-quan sát lặp lại này được lấy cảm hứng từ các framework như ReAct.

### #646. Top_p (nucleus sampling) là gì trong cấu hình LLM?
**Mức độ:** `Senior`

Top_p (hoặc nucleus sampling) là một kỹ thuật lấy mẫu chọn từ các token có xác suất tích lũy đạt ngưỡng p. Ví dụ, với top_p=0.9, mô hình chỉ xem xét các token có khả năng cao nhất chiếm 90% khối lượng xác suất. Không giống top_k cố định số lượng tuyệt đối các ứng cử viên, top_p thích ứng động với phân phối xác suất. Thường thì hoặc temperature hoặc top_p được sử dụng, nhưng không phải cả hai đồng thời.

### #647. Tại sao sử dụng prompt template thay vì nối chuỗi đơn giản?
**Mức độ:** `Senior`

Prompt template cung cấp một cấu trúc có thể tái sử dụng với các biến đầu vào được xác định rõ ràng. Chúng xác thực rằng tất cả các biến cần thiết được cung cấp, tự động định dạng dữ liệu và duy trì tính nhất quán của prompt trên toàn ứng dụng. LangChain cung cấp các lớp như PromptTemplate và ChatPromptTemplate xử lý thay thế biến, định dạng tin nhắn hệ thống/người dùng và tích hợp chain. Điều này làm cho mã dễ bảo trì và kiểm thử hơn.

### #648. Context window (cửa sổ ngữ cảnh) của LLM là gì?
**Mức độ:** `Senior`

Context window đại diện cho số lượng token tối đa mà LLM có thể xử lý trong một lần suy luận, bao gồm cả đầu vào (prompt) và đầu ra được tạo ra. GPT-4 Turbo có cửa sổ 128K token, Claude 3 đạt 200K token. Giới hạn này xác định lượng ngữ cảnh (lịch sử cuộc trò chuyện, tài liệu RAG) có thể được bao gồm. Vượt quá giới hạn này yêu cầu các chiến lược như tóm tắt cuộc trò chuyện, chunking tài liệu hoặc kiến trúc bộ nhớ bên ngoài.

### #649. Sự khác biệt giữa Chroma, Pinecone và FAISS cho việc lưu trữ vector là gì?
**Mức độ:** `Senior`

FAISS là một thư viện mã nguồn mở từ Meta được tối ưu hóa cho tìm kiếm trong bộ nhớ nhanh, lý tưởng cho việc tạo nguyên mẫu và triển khai tại chỗ nhưng không có persistence gốc. Chroma là một cơ sở dữ liệu vector mã nguồn mở với persistence tích hợp, dễ sử dụng cho phát triển cục bộ và các dự án nhỏ. Pinecone là một dịch vụ cloud được quản lý cung cấp khả năng mở rộng, tính sẵn sàng cao và các tính năng enterprise, phù hợp cho các ứng dụng sản xuất quy mô lớn nhưng có chi phí liên quan.

### #650. System prompt là gì và nó ảnh hưởng đến hành vi của LLM như thế nào?
**Mức độ:** `Senior`

System prompt là một chỉ thị đặc biệt được gửi vào đầu cuộc trò chuyện, xác định vai trò, tính cách và các ràng buộc của LLM. Khác với tin nhắn người dùng, nó thiết lập bối cảnh tương tác toàn cục. Ví dụ, 'Bạn là một trợ lý chuyên gia Python trả lời ngắn gọn' điều kiện hóa tất cả các phản hồi tiếp theo. Các API chat như OpenAI và Anthropic phân biệt rõ ràng vai trò 'system' với các vai trò 'user' và 'assistant' trong định dạng tin nhắn.

### #651. Ưu điểm chính của kiến trúc LCEL (LangChain Expression Language) là gì?
**Mức độ:** `Senior`

LCEL là một ngôn ngữ khai báo để soạn các chains LangChain một cách trực quan bằng cách sử dụng toán tử pipe (|). Ưu điểm chính của nó là cho phép soạn thảo các thành phần một cách trôi chảy và dễ đọc đồng thời hỗ trợ nguyên bản streaming, batching bất đồng bộ và song song. Ví dụ, 'prompt | llm | parser' tạo ra một pipeline hoàn chỉnh trong một dòng. LCEL tự động tối ưu hóa việc thực thi và tạo điều kiện thuận lợi cho việc debugging thông qua khả năng truy vết tốt hơn các bước trung gian.
