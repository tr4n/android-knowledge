# 28. Transformers & Attention

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#580** (`Senior`) — Ưu điểm chính của cơ chế attention so với RNN trong xử lý chuỗi là gì?
- **#581** (`Senior`) — Trong cơ chế attention, các vector Query (Q), Key (K) và Value (V) đại diện cho điều gì?
- **#582** (`Senior`) — Công thức của scaled dot-product attention là gì và tại sao chia cho căn bậc hai của dk?
- **#583** (`Senior`) — Sự khác biệt cơ bản giữa attention và self-attention là gì?
- **#584** (`Senior`) — Tại sao sử dụng multi-head attention thay vì một attention head duy nhất?
- **#585** (`Senior`) — Trong multi-head attention với h head và chiều mô hình d_model, chiều của mỗi head là gì?
- **#586** (`Senior`) — Tại sao Transformers cần positional encoding?
- **#587** (`Senior`) — Công thức nào được sử dụng cho positional encoding sinusoidal trong Transformer gốc?
- **#588** (`Senior`) — Hai loại sub-layer có trong mỗi khối encoder Transformer là gì?
- **#589** (`Senior`) — Sự khác biệt chính giữa kiến trúc encoder và decoder trong Transformer gốc là gì?
- **#590** (`Senior`) — Mục đích của causal mask trong decoder Transformer là gì?
- **#591** (`Senior`) — Độ phức tạp tính toán của self-attention so với độ dài chuỗi n là gì?
- **#592** (`Senior`) — Vai trò của kết nối residual (skip connections) trong Transformer là gì?
- **#593** (`Senior`) — Tại sao sử dụng Layer Normalization thay vì Batch Normalization trong Transformers?
- **#594** (`Senior`) — Trong bối cảnh Transformers, sự khác biệt giữa Pre-LN và Post-LN là gì?
- **#595** (`Senior`) — Feed-forward network (FFN) trong mỗi khối Transformer hoạt động như thế nào?
- **#596** (`Senior`) — Sự khác biệt giữa positional encoding tuyệt đối và tương đối là gì?
- **#597** (`Senior`) — RoPE (Rotary Position Embedding) được sử dụng trong các LLM hiện đại hoạt động như thế nào?
- **#598** (`Senior`) — KV-cache là gì và tại sao nó quan trọng đối với suy luận Transformer sinh?
- **#599** (`Senior`) — Flash Attention sử dụng kỹ thuật gì để tối ưu hóa tính toán attention?
- **#600** (`Senior`) — Sự khác biệt về kiến trúc giữa BERT và GPT về mặt attention là gì?
- **#601** (`Senior`) — Grouped-Query Attention (GQA) được sử dụng trong LLaMA 2 và các LLM gần đây hoạt động như thế nào?
- **#602** (`Senior`) — Attention pattern là gì và làm thế nào để trực quan hóa nó để diễn giải một Transformer?
- **#603** (`Senior`) — Bài báo 'Attention Is All You Need' đã giới thiệu sự đổi mới kiến trúc nào so với các mô hình trước đó?

---

## Câu hỏi & Câu trả lời nhanh

### #580. Ưu điểm chính của cơ chế attention so với RNN trong xử lý chuỗi là gì?
**Mức độ:** `Senior`

Cơ chế attention cho phép truy cập trực tiếp đến bất kỳ vị trí nào trong chuỗi, loại bỏ nút thắt cổ chai tuần tự của RNN. Không giống như RNN phải truyền thông tin từng bước, attention tính toán các kết nối trực tiếp giữa tất cả các vị trí, cho phép song song hóa quy mô lớn và nắm bắt các phụ thuộc tầm xa mà không bị suy giảm gradient.

### #581. Trong cơ chế attention, các vector Query (Q), Key (K) và Value (V) đại diện cho điều gì?
**Mức độ:** `Senior`

Query đại diện cho điều mà token đang tìm kiếm, Key đại diện cho điều mà mỗi token có thể cung cấp như một sự khớp, và Value chứa thông tin cần truy xuất. Điểm attention được tính giữa Q và K để xác định mức độ quan trọng tương đối, sau đó được sử dụng để gán trọng số cho V. Phép ẩn dụ này đến từ các hệ thống truy xuất thông tin nơi một query được so sánh với các keys để truy xuất values.

### #582. Công thức của scaled dot-product attention là gì và tại sao chia cho căn bậc hai của dk?
**Mức độ:** `Senior`

Công thức là Attention(Q,K,V) = softmax(QK^T / sqrt(dk)) * V. Việc chia cho sqrt(dk) là rất quan trọng vì tích vô hướng của các vector chiều cao có xu hướng có độ lớn cao, đẩy softmax vào các vùng có gradient rất nhỏ. Việc chuẩn hóa này duy trì phương sai ổn định của các điểm attention, đảm bảo học tập hiệu quả.

### #583. Sự khác biệt cơ bản giữa attention và self-attention là gì?
**Mức độ:** `Senior`

Trong attention cổ điển (cross-attention), Q đến từ một chuỗi và K/V từ một chuỗi khác, như trong decoder chú ý đến encoder. Trong self-attention, Q, K và V đều đến từ cùng một chuỗi, cho phép mỗi token xem xét tất cả các token khác trong chuỗi của chính nó để xây dựng biểu diễn ngữ cảnh.

### #584. Tại sao sử dụng multi-head attention thay vì một attention head duy nhất?
**Mức độ:** `Senior`

Multi-head attention cho phép mô hình học các loại quan hệ khác nhau đồng thời trong các không gian con biểu diễn khác nhau. Một head có thể nắm bắt quan hệ cú pháp, một head khác là quan hệ ngữ nghĩa, head khác là đồng tham chiếu. Các đầu ra sau đó được nối và chiếu. Điều này làm phong phú đáng kể khả năng nắm bắt các mẫu đa dạng của mô hình.

### #585. Trong multi-head attention với h head và chiều mô hình d_model, chiều của mỗi head là gì?
**Mức độ:** `Senior`

Mỗi head hoạt động với chiều giảm dk = dv = d_model / h. Ví dụ, với d_model=512 và h=8 head, mỗi head làm việc trên các vector chiều 64. Sự phân chia này duy trì chi phí tính toán tương tự như single-head attention chiều d_model, đồng thời hưởng lợi từ sự đa dạng của nhiều head.

### #586. Tại sao Transformers cần positional encoding?
**Mức độ:** `Senior`

Cơ chế attention là bất biến hoán vị: nó coi chuỗi như một tập hợp không có thứ tự. Không có positional encoding, mô hình không thể phân biệt giữa 'mèo ăn chuột' và 'chuột ăn mèo'. Positional encoding đưa thông tin vị trí trực tiếp vào embedding, cho phép mô hình xem xét thứ tự token.

### #587. Công thức nào được sử dụng cho positional encoding sinusoidal trong Transformer gốc?
**Mức độ:** `Senior`

Positional encoding sử dụng PE(pos, 2i) = sin(pos / 10000^(2i/d_model)) cho chiều chẵn và PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model)) cho chiều lẻ. Tần số thay đổi theo chiều cho phép mô hình học khoảng cách tương đối, và các tính chất sin/cos giúp ngoại suy đến các vị trí chưa thấy.

### #588. Hai loại sub-layer có trong mỗi khối encoder Transformer là gì?
**Mức độ:** `Senior`

Mỗi khối encoder chứa một lớp multi-head self-attention theo sau bởi một feed-forward network (FFN) position-wise. FFN bao gồm hai phép biến đổi tuyến tính với một kích hoạt ReLU giữa chúng. Mỗi sub-layer được bao bọc bằng một kết nối residual và theo sau bởi layer normalization, tạo điều kiện cho việc huấn luyện mạng sâu.

### #589. Sự khác biệt chính giữa kiến trúc encoder và decoder trong Transformer gốc là gì?
**Mức độ:** `Senior`

Decoder có thêm một lớp cross-attention giữa self-attention và FFN. Cross-attention này sử dụng đầu ra của encoder làm K và V, trong khi Q đến từ decoder. Ngoài ra, self-attention của decoder được masking (causal mask) để ngăn mỗi vị trí nhìn thấy các token tương lai trong quá trình tạo tự hồi quy.

### #590. Mục đích của causal mask trong decoder Transformer là gì?
**Mức độ:** `Senior`

Causal mask ngăn mỗi vị trí attend đến các vị trí tương lai trong quá trình huấn luyện và suy luận. Nó được triển khai bằng cách đặt điểm attention cho các vị trí tương lai thành -inf trước softmax, tạo ra trọng số 0. Điều này cho phép huấn luyện song song trong khi vẫn duy trì thuộc tính tự hồi quy cần thiết cho việc tạo token tuần tự.

### #591. Độ phức tạp tính toán của self-attention so với độ dài chuỗi n là gì?
**Mức độ:** `Senior`

Self-attention có độ phức tạp thời gian O(n² * d) trong đó n là độ dài chuỗi và d là chiều. Tính QK^T tạo ra một ma trận n×n, giải thích thành phần bậc hai. Độ phức tạp này trở nên có vấn đề đối với các chuỗi dài, thúc đẩy nghiên cứu về các biến thể như Linformer, Performer hoặc Flash Attention để giảm độ phức tạp này.

### #592. Vai trò của kết nối residual (skip connections) trong Transformer là gì?
**Mức độ:** `Senior`

Kết nối residual cộng đầu vào của mỗi sub-layer với đầu ra của nó (output = sublayer(x) + x). Chúng cho phép gradient chảy trực tiếp qua các lớp sâu, tránh vấn đề vanishing gradient. Chúng cũng làm cho việc học các phép đồng nhất dễ dàng hơn khi một lớp không cung cấp thông tin hữu ích, làm cho mạng dễ tối ưu hóa hơn.

### #593. Tại sao sử dụng Layer Normalization thay vì Batch Normalization trong Transformers?
**Mức độ:** `Senior`

Layer Normalization chuẩn hóa qua chiều feature cho mỗi ví dụ độc lập, trong khi Batch Norm chuẩn hóa qua batch. Đối với các chuỗi có độ dài thay đổi và batch nhỏ phổ biến trong NLP, Layer Norm ổn định hơn. Ngoài ra, nó không phụ thuộc vào kích thước batch và hoạt động giống nhau trong quá trình huấn luyện và suy luận.

### #594. Trong bối cảnh Transformers, sự khác biệt giữa Pre-LN và Post-LN là gì?
**Mức độ:** `Senior`

Post-LN (gốc) áp dụng LayerNorm sau phép cộng residual: LN(x + sublayer(x)). Pre-LN áp dụng LayerNorm trước sub-layer: x + sublayer(LN(x)). Pre-LN trở nên phổ biến hơn vì nó ổn định quá trình huấn luyện và cho phép learning rate cao hơn mà không cần warm-up, đặc biệt hữu ích cho các mô hình rất lớn.

### #595. Feed-forward network (FFN) trong mỗi khối Transformer hoạt động như thế nào?
**Mức độ:** `Senior`

FFN áp dụng hai phép biến đổi tuyến tính với kích hoạt ReLU (hoặc GELU) giữa chúng: FFN(x) = max(0, xW1 + b1)W2 + b2. Nó được gọi là position-wise vì nó áp dụng độc lập và giống hệt nhau cho mỗi vị trí. Chiều trung gian thường là 4x chiều mô hình (2048 cho d_model=512), cho phép mô hình học các phép biến đổi phi tuyến phức tạp.

### #596. Sự khác biệt giữa positional encoding tuyệt đối và tương đối là gì?
**Mức độ:** `Senior`

Encoding tuyệt đối (như sinusoidal) cho biểu diễn cố định cho mỗi vị trí một cách độc lập. Encoding tương đối (như ALiBi, RoPE) mã hóa khoảng cách giữa các token thay vì vị trí tuyệt đối của chúng. Encoding tương đối tổng quát hóa tốt hơn cho các chuỗi dài hơn so với những gì đã thấy trong quá trình huấn luyện và được sử dụng trong các LLM hiện đại như LLaMA và GPT-NeoX.

### #597. RoPE (Rotary Position Embedding) được sử dụng trong các LLM hiện đại hoạt động như thế nào?
**Mức độ:** `Senior`

RoPE mã hóa vị trí bằng cách áp dụng phép quay cho các vector Q và K trong không gian feature. Phép quay phụ thuộc vào vị trí tuyệt đối, nhưng tích vô hướng Q·K kết quả chỉ phụ thuộc vào sự khác biệt vị trí (tương đối). Điều này kết hợp ưu điểm của cả hai phương pháp: triển khai đơn giản như tuyệt đối, nhưng tổng quát hóa cho chuỗi dài như tương đối.

### #598. KV-cache là gì và tại sao nó quan trọng đối với suy luận Transformer sinh?
**Mức độ:** `Senior`

KV-cache lưu trữ các vector Key và Value được tính toán cho các token trước trong quá trình tạo tự hồi quy. Không có cache, K và V sẽ cần được tính toán lại cho tất cả các token trước mỗi token mới được tạo, dẫn đến độ phức tạp O(n²). Với cache, chỉ K và V cho token mới được tính, giảm độ phức tạp xuống O(n) cho mỗi token được tạo.

### #599. Flash Attention sử dụng kỹ thuật gì để tối ưu hóa tính toán attention?
**Mức độ:** `Senior`

Flash Attention sử dụng tiling để tính toán attention theo khối mà không bao giờ vật chất hóa toàn bộ ma trận attention n×n trong bộ nhớ GPU toàn cục. Nó khai thác hệ thống phân cấp bộ nhớ GPU bằng cách giữ dữ liệu trong SRAM nhanh (cache L1) thay vì HBM chậm. Điều này giảm việc truyền bộ nhớ, nút thắt chính, cho phép tăng tốc 2-4x trong khi vẫn chính xác.

### #600. Sự khác biệt về kiến trúc giữa BERT và GPT về mặt attention là gì?
**Mức độ:** `Senior`

BERT sử dụng attention hai chiều (encoder-only) trong đó mỗi token có thể nhìn thấy tất cả các token khác trong chuỗi. GPT sử dụng attention causal một chiều (decoder-only) trong đó mỗi token chỉ thấy các token trước đó. BERT được thiết kế để hiểu văn bản (phân loại, NER), GPT cho việc tạo văn bản tự hồi quy.

### #601. Grouped-Query Attention (GQA) được sử dụng trong LLaMA 2 và các LLM gần đây hoạt động như thế nào?
**Mức độ:** `Senior`

GQA là một sự thỏa hiệp giữa Multi-Head Attention (MHA) và Multi-Query Attention (MQA). Nhiều head Query chia sẻ cùng các head Key-Value, giảm kích thước KV-cache mà không làm giảm chất lượng quá nhiều. Ví dụ, 32 head Q có thể chia sẻ 8 nhóm K-V, giảm bộ nhớ KV-cache 4 lần trong khi vẫn duy trì hiệu suất gần với MHA.

### #602. Attention pattern là gì và làm thế nào để trực quan hóa nó để diễn giải một Transformer?
**Mức độ:** `Senior`

Attention pattern là ma trận trọng số attention thể hiện tầm quan trọng tương đối mà mỗi token dành cho các token khác. Nó có thể được trực quan hóa dưới dạng heatmap trong đó cường độ chỉ ra sức mạnh của attention. Các head khác nhau bắt các pattern khác nhau: một số tập trung vào token trước đó, những head khác tập trung vào quan hệ cú pháp hoặc đồng tham chiếu. Các công cụ như BertViz cho phép trực quan hóa này.

### #603. Bài báo 'Attention Is All You Need' đã giới thiệu sự đổi mới kiến trúc nào so với các mô hình trước đó?
**Mức độ:** `Senior`

Bài báo đã chứng minh rằng một mô hình chỉ dựa trên attention, không có bất kỳ sự hồi quy hoặc tích chập nào, có thể vượt qua các kiến trúc RNN/LSTM trong các nhiệm vụ dịch thuật. Transformer loại bỏ nút thắt cổ chai tuần tự, cho phép song song hóa quy mô lớn và nắm bắt tốt hơn các phụ thuộc tầm xa. Kiến trúc này đã trở thành nền tảng của BERT, GPT và tất cả các LLM hiện đại.
