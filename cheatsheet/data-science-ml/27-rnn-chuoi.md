# 27. RNN & Chuỗi

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#558** (`Senior`) — Đặc điểm chính phân biệt RNN với mạng nơ-ron feedforward cổ điển là gì?
- **#559** (`Senior`) — Trạng thái ẩn h_t được tính như thế nào trong một RNN đơn giản (vanilla RNN) tại mỗi time step?
- **#560** (`Senior`) — Vấn đề vanishing gradient chính trong RNN là gì và khi nào nó xảy ra?
- **#561** (`Senior`) — Ba gate cấu thành một ô LSTM là gì và vai trò tương ứng của chúng là gì?
- **#562** (`Senior`) — LSTM giải quyết vấn đề vanishing gradient như thế nào so với vanilla RNN?
- **#563** (`Senior`) — Sự khác biệt kiến trúc chính giữa GRU và LSTM là gì?
- **#564** (`Senior`) — Trong trường hợp nào nên ưu tiên GRU hơn LSTM cho một tác vụ chuỗi?
- **#565** (`Senior`) — RNN hai chiều là gì và nó mang lại lợi thế gì?
- **#566** (`Senior`) — Kỹ thuật Backpropagation Through Time (BPTT) là gì?
- **#567** (`Senior`) — Truncated BPTT là gì và tại sao sử dụng nó?
- **#568** (`Senior`) — Kiến trúc Sequence-to-Sequence (Seq2Seq) là gì và được sử dụng cho những tác vụ nào?
- **#569** (`Senior`) — Vấn đề bottleneck (thắt cổ chai) trong các kiến trúc Seq2Seq cổ điển là gì?
- **#570** (`Senior`) — Làm thế nào để chuẩn bị dữ liệu chuỗi thời gian cho RNN bằng cách tiếp cận sliding window?
- **#571** (`Senior`) — Tại sao việc chuẩn hóa dữ liệu trước khi đưa vào RNN/LSTM lại quan trọng?
- **#572** (`Senior`) — Teacher forcing là gì và khi nào sử dụng nó trong quá trình huấn luyện một RNN sinh?
- **#573** (`Senior`) — Vấn đề exploding gradient trong RNN là gì và làm cách nào để ngăn chặn nó?
- **#574** (`Senior`) — Trong Keras/TensorFlow, làm thế nào để cấu hình một lớp LSTM trả về toàn bộ chuỗi thay vì chỉ trạng thái cuối cùng?
- **#575** (`Senior`) — Sự khác biệt giữa các kiến trúc many-to-one, one-to-many và many-to-many trong RNN là gì?
- **#576** (`Senior`) — Làm thế nào để xử lý các chuỗi có độ dài thay đổi trong một batch với RNN trong Keras?
- **#577** (`Senior`) — Sử dụng chiến lược dự báo nào với RNN để dự đoán nhiều time step tương lai trong chuỗi thời gian?
- **#578** (`Senior`) — Kỹ thuật dropout được áp dụng cụ thể cho RNN/LSTM như thế nào?
- **#579** (`Senior`) — Những hạn chế chính của RNN/LSTM đã thúc đẩy sự phát triển của Transformer là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #558. Đặc điểm chính phân biệt RNN với mạng nơ-ron feedforward cổ điển là gì?
**Mức độ:** `Senior`

RNN có các kết nối hồi quy duy trì trạng thái ẩn (hidden state) phát triển theo thời gian. Trạng thái ẩn này hoạt động như bộ nhớ thu thập thông tin từ các đầu vào trước đó trong chuỗi. Không giống mạng feedforward nơi mỗi đầu vào được xử lý độc lập, RNN có thể mô hình hóa các phụ thuộc thời gian giữa các phần tử của chuỗi.

### #559. Trạng thái ẩn h_t được tính như thế nào trong một RNN đơn giản (vanilla RNN) tại mỗi time step?
**Mức độ:** `Senior`

Trong vanilla RNN, trạng thái ẩn h_t được tính bằng cách áp dụng một hàm kích hoạt (thường là tanh) cho tổ hợp tuyến tính của đầu vào hiện tại x_t có trọng số W_xh và trạng thái ẩn trước đó h_{t-1} có trọng số W_hh, cộng với một bias. Công thức này cho phép mạng kết hợp thông tin mới với bộ nhớ từ các time step trước đó.

### #560. Vấn đề vanishing gradient chính trong RNN là gì và khi nào nó xảy ra?
**Mức độ:** `Senior`

Vanishing gradient xảy ra trong backpropagation through time (BPTT) khi gradient được nhân nhiều lần với các giá trị nhỏ hơn 1. Trên các chuỗi dài, các gradient này trở nên nhỏ theo cấp số nhân, ngăn mạng học các phụ thuộc dài hạn. Trọng số của các lớp thời gian ban đầu hầu như không được cập nhật.

### #561. Ba gate cấu thành một ô LSTM là gì và vai trò tương ứng của chúng là gì?
**Mức độ:** `Senior`

Một ô LSTM chứa ba gate: forget gate quyết định thông tin nào sẽ loại bỏ khỏi cell state, input gate xác định thông tin mới nào sẽ lưu trữ và output gate kiểm soát thông tin nào từ cell state được sử dụng cho đầu ra. Các gate này sử dụng hàm sigmoid để tạo ra các giá trị từ 0 đến 1, hoạt động như các bộ lọc thông tin.

### #562. LSTM giải quyết vấn đề vanishing gradient như thế nào so với vanilla RNN?
**Mức độ:** `Senior`

LSTM sử dụng cell state hoạt động như một xa lộ thông tin cho phép gradient chảy qua các chuỗi dài với sự thay đổi tối thiểu. Các gate cộng (thay vì nhân) cho phép gradient đi qua mà không bị nhân lặp đi lặp lại với các giá trị nhỏ. Forget gate gần bằng 1 cho phép bảo toàn thông tin qua nhiều time step.

### #563. Sự khác biệt kiến trúc chính giữa GRU và LSTM là gì?
**Mức độ:** `Senior`

GRU đơn giản hóa kiến trúc LSTM bằng cách chỉ sử dụng hai gate (reset và update) thay vì ba, và bằng cách hợp nhất cell state và hidden state thành một vector duy nhất. Update gate kết hợp các chức năng của forget gate và input gate của LSTM. Việc đơn giản hóa này giảm số lượng tham số và tăng tốc huấn luyện trong khi vẫn duy trì hiệu suất tương đương.

### #564. Trong trường hợp nào nên ưu tiên GRU hơn LSTM cho một tác vụ chuỗi?
**Mức độ:** `Senior`

GRU được ưu tiên khi tài nguyên tính toán hạn chế, khi tập dữ liệu có kích thước vừa phải (nguy cơ overfitting với LSTM), hoặc khi các phụ thuộc thời gian không quá dài. GRU có ít tham số hơn, huấn luyện nhanh hơn và thường tổng quát hóa tốt hơn trên các tập dữ liệu nhỏ hơn. Đối với các chuỗi rất dài với các phụ thuộc phức tạp, LSTM thường vẫn vượt trội.

### #565. RNN hai chiều là gì và nó mang lại lợi thế gì?
**Mức độ:** `Senior`

RNN hai chiều xử lý chuỗi theo cả hai hướng: từ trái sang phải và từ phải sang trái. Các trạng thái ẩn từ cả hai hướng sau đó được nối hoặc kết hợp. Điều này cho phép mô hình sử dụng ngữ cảnh tương lai bên cạnh ngữ cảnh quá khứ cho mỗi vị trí, đặc biệt hữu ích cho các tác vụ như NER hoặc dịch thuật nơi ý nghĩa phụ thuộc vào toàn bộ câu.

### #566. Kỹ thuật Backpropagation Through Time (BPTT) là gì?
**Mức độ:** `Senior`

BPTT là thuật toán được sử dụng để huấn luyện RNN. Nó bao gồm việc trải mạng hồi quy trên tất cả các time step của chuỗi, do đó tạo ra một mạng feedforward rất sâu. Sau đó, backpropagation tiêu chuẩn được áp dụng cho mạng đã trải này để tính toán gradient đối với các trọng số được chia sẻ qua thời gian. Độ sâu này là nguyên nhân gây ra các vấn đề vanishing/exploding gradient.

### #567. Truncated BPTT là gì và tại sao sử dụng nó?
**Mức độ:** `Senior`

Truncated BPTT giới hạn việc lan truyền gradient đến một số time step cố định thay vì quay lại điểm đầu chuỗi. Điều này làm giảm đáng kể yêu cầu bộ nhớ và tăng tốc huấn luyện, đặc biệt đối với các chuỗi rất dài. Sự đánh đổi là khả năng nắm bắt các phụ thuộc rất dài bị giảm, nhưng điều này thường có thể chấp nhận được trong thực tế.

### #568. Kiến trúc Sequence-to-Sequence (Seq2Seq) là gì và được sử dụng cho những tác vụ nào?
**Mức độ:** `Senior`

Seq2Seq là kiến trúc bao gồm một encoder biến đổi chuỗi đầu vào thành một context vector cố định, và một decoder tạo ra chuỗi đầu ra từ vector này. Nó được sử dụng cho các tác vụ mà độ dài đầu vào và đầu ra khác nhau: dịch máy, tóm tắt văn bản, đối thoại và chuyển đổi giọng nói-văn bản.

### #569. Vấn đề bottleneck (thắt cổ chai) trong các kiến trúc Seq2Seq cổ điển là gì?
**Mức độ:** `Senior`

Trong Seq2Seq cổ điển, toàn bộ thông tin từ chuỗi đầu vào phải được nén vào một context vector có kích thước cố định duy nhất. Đối với các chuỗi dài, vector này không thể nắm bắt tất cả thông tin liên quan, làm suy giảm hiệu suất. Vấn đề này đã thúc đẩy việc phát minh ra cơ chế attention, cho phép decoder truy cập trực tiếp các hidden state của encoder.

### #570. Làm thế nào để chuẩn bị dữ liệu chuỗi thời gian cho RNN bằng cách tiếp cận sliding window?
**Mức độ:** `Senior`

Cách tiếp cận sliding window tạo ra các mẫu huấn luyện bằng cách trượt một cửa sổ có kích thước cố định trên chuỗi thời gian. Đối với mỗi vị trí, các giá trị trong cửa sổ tạo thành đầu vào X và (các) giá trị tiếp theo tạo thành mục tiêu Y. Ví dụ với cửa sổ 10 và horizon 1, chúng ta sử dụng 10 giá trị cuối cùng để dự đoán giá trị tiếp theo. Kỹ thuật này biến đổi một chuỗi thời gian thành bài toán học có giám sát chuẩn.

### #571. Tại sao việc chuẩn hóa dữ liệu trước khi đưa vào RNN/LSTM lại quan trọng?
**Mức độ:** `Senior`

Chuẩn hóa (thường là 0-1 hoặc chuẩn hóa z-score) rất quan trọng đối với RNN vì các hàm kích hoạt sigmoid và tanh có phạm vi đầu ra hạn chế. Các giá trị đầu vào rất lớn có thể làm bão hòa các kích hoạt này, gây ra gradient gần bằng 0. Ngoài ra, chuẩn hóa giúp hội tụ optimizer và cho phép học ổn định và nhanh hơn.

### #572. Teacher forcing là gì và khi nào sử dụng nó trong quá trình huấn luyện một RNN sinh?
**Mức độ:** `Senior`

Teacher forcing sử dụng đầu ra mong đợi thật (ground truth) làm đầu vào cho time step tiếp theo trong quá trình huấn luyện, thay vì dự đoán của mô hình. Điều này tăng tốc độ hội tụ và ổn định việc huấn luyện. Tuy nhiên, nó tạo ra khoảng cách giữa huấn luyện và suy luận (exposure bias), vì trong sản xuất mô hình sử dụng các dự đoán của chính nó. Các kỹ thuật như scheduled sampling dần dần giảm teacher forcing.

### #573. Vấn đề exploding gradient trong RNN là gì và làm cách nào để ngăn chặn nó?
**Mức độ:** `Senior`

Exploding gradient xảy ra khi gradient được nhân với các giá trị lớn hơn 1 trong BPTT, gây ra sự tăng trưởng theo cấp số nhân làm cho việc huấn luyện không ổn định. Giải pháp chính là gradient clipping, giới hạn norm của gradient đến ngưỡng tối đa. Các kỹ thuật khác bao gồm khởi tạo trọng số phù hợp và sử dụng LSTM/GRU tự nhiên điều chỉnh dòng chảy gradient.

### #574. Trong Keras/TensorFlow, làm thế nào để cấu hình một lớp LSTM trả về toàn bộ chuỗi thay vì chỉ trạng thái cuối cùng?
**Mức độ:** `Senior`

Trong Keras, bạn cần đặt return_sequences=True trong lớp LSTM. Theo mặc định, một lớp LSTM chỉ trả về trạng thái ẩn từ time step cuối cùng. Với return_sequences=True, nó trả về các trạng thái ẩn từ tất cả time step, điều cần thiết để xếp chồng nhiều lớp LSTM hoặc cho các tác vụ many-to-many nơi mỗi vị trí yêu cầu một đầu ra.

### #575. Sự khác biệt giữa các kiến trúc many-to-one, one-to-many và many-to-many trong RNN là gì?
**Mức độ:** `Senior`

Many-to-one nhận một chuỗi làm đầu vào và tạo ra một đầu ra duy nhất (phân loại văn bản, sentiment analysis). One-to-many nhận một đầu vào duy nhất và tạo ra một chuỗi (tạo chú thích hình ảnh). Many-to-many nhận một chuỗi và tạo ra một chuỗi, cùng độ dài (POS tagging, NER) hoặc khác độ dài (dịch với Seq2Seq). Lựa chọn phụ thuộc vào bản chất của tác vụ.

### #576. Làm thế nào để xử lý các chuỗi có độ dài thay đổi trong một batch với RNN trong Keras?
**Mức độ:** `Senior`

Kỹ thuật chuẩn là padding và masking. Padding thêm các giá trị đặc biệt (thường là 0) để tất cả các chuỗi có cùng độ dài. Masking báo cho mô hình bỏ qua các giá trị padded này trong quá trình tính toán. Trong Keras, lớp Masking hoặc tham số mask_zero=True trong Embedding kích hoạt hành vi này. Điều này ngăn padding ảnh hưởng đến gradient và dự đoán.

### #577. Sử dụng chiến lược dự báo nào với RNN để dự đoán nhiều time step tương lai trong chuỗi thời gian?
**Mức độ:** `Senior`

Có hai chiến lược chính. Chiến lược hồi quy (autoregressive) dự đoán một bước, sau đó sử dụng dự đoán đó làm đầu vào để dự đoán bước tiếp theo, có thể tích lũy lỗi. Chiến lược trực tiếp (multi-output) dự đoán tất cả các bước tương lai trong một lần với một vector đầu ra có chiều bằng horizon dự báo. Cách sau tránh tích lũy lỗi nhưng yêu cầu nhiều dữ liệu huấn luyện hơn.

### #578. Kỹ thuật dropout được áp dụng cụ thể cho RNN/LSTM như thế nào?
**Mức độ:** `Senior`

Dropout trong RNN yêu cầu một cách tiếp cận đặc biệt. Dropout cổ điển áp dụng tại mỗi time step với các mask khác nhau phá hủy thông tin hồi quy. Giải pháp là recurrent dropout, sử dụng cùng một dropout mask qua tất cả các time step cho các kết nối hồi quy. Trong Keras, các tham số dropout và recurrent_dropout cho phép điều khiển riêng biệt dropout trên đầu vào và các kết nối hồi quy.

### #579. Những hạn chế chính của RNN/LSTM đã thúc đẩy sự phát triển của Transformer là gì?
**Mức độ:** `Senior`

RNN/LSTM gặp ba hạn chế lớn. Thứ nhất, xử lý tuần tự ngăn cản việc song song hóa GPU hiệu quả, khiến huấn luyện chậm. Thứ hai, mặc dù có cải tiến LSTM, các phụ thuộc rất dài vẫn khó nắm bắt. Thứ ba, thông tin phải đi qua nhiều time step để kết nối các vị trí xa nhau. Transformer giải quyết những vấn đề này bằng attention cho phép kết nối trực tiếp và song song hóa toàn phần.
