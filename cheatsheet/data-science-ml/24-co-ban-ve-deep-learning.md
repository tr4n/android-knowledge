# 24. Cơ Bản Về Deep Learning

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#488** (`Senior`) — Perceptron là gì trong bối cảnh neural network?
- **#489** (`Senior`) — Hạn chế chính của perceptron đơn giản (một lớp) là gì?
- **#490** (`Senior`) — Vai trò của hàm kích hoạt trong neural network là gì?
- **#491** (`Senior`) — Hàm kích hoạt nào được sử dụng phổ biến nhất trong các lớp ẩn của các network hiện đại?
- **#492** (`Senior`) — Khi nào nên sử dụng hàm kích hoạt softmax trong neural network?
- **#493** (`Senior`) — Backpropagation là gì trong huấn luyện neural network?
- **#494** (`Senior`) — Gradient descent là gì và mục tiêu của nó là gì?
- **#495** (`Senior`) — Sự khác biệt giữa batch gradient descent, mini-batch và stochastic gradient descent là gì?
- **#496** (`Senior`) — Epoch là gì trong huấn luyện neural network?
- **#497** (`Senior`) — Tác động của batch size đến huấn luyện neural network là gì?
- **#498** (`Senior`) — Loss function là gì và tại sao nó quan trọng?
- **#499** (`Senior`) — Loss function nào nên được sử dụng cho bài toán phân loại nhị phân?
- **#500** (`Senior`) — Learning rate là gì và nó ảnh hưởng đến huấn luyện như thế nào?
- **#501** (`Senior`) — Ưu điểm chính của optimizer Adam so với SGD cổ điển là gì?
- **#502** (`Senior`) — Vấn đề vanishing gradient là gì và khi nào nó xảy ra?
- **#503** (`Senior`) — Vấn đề exploding gradient là gì và làm thế nào để ngăn chặn nó?
- **#504** (`Senior`) — L2 regularization (weight decay) là gì và nó hoạt động như thế nào?
- **#505** (`Senior`) — Dropout hoạt động như thế nào với tư cách là một kỹ thuật regularization?
- **#506** (`Senior`) — Tại sao việc khởi tạo trọng số quan trọng trong neural network?
- **#507** (`Senior`) — Phương pháp khởi tạo trọng số nào được khuyến nghị với hàm kích hoạt ReLU?
- **#508** (`Senior`) — Batch normalization là gì và những lợi thế của nó là gì?
- **#509** (`Senior`) — Learning rate scheduling là gì và khi nào nên sử dụng nó?
- **#510** (`Senior`) — Làm thế nào để phát hiện overfitting trong quá trình huấn luyện neural network?
- **#511** (`Senior`) — Khi nào nên sử dụng neural network dense (fully connected) thay vì một kiến trúc chuyên biệt?

---

## Câu hỏi & Câu trả lời nhanh

### #488. Perceptron là gì trong bối cảnh neural network?
**Mức độ:** `Senior`

Perceptron là đơn vị cơ bản của neural network, lấy cảm hứng từ neuron sinh học. Nó nhận nhiều input, nhân chúng với các trọng số, cộng tất cả với một bias, sau đó áp dụng hàm kích hoạt để tạo ra output. Perceptron đơn giản chỉ có thể giải các bài toán phân tách tuyến tính, điều này dẫn đến sự phát triển của các mạng đa lớp.

### #489. Hạn chế chính của perceptron đơn giản (một lớp) là gì?
**Mức độ:** `Senior`

Perceptron đơn giản chỉ có thể giải các bài toán phân tách tuyến tính, nghĩa là các bài toán mà các lớp có thể được phân tách bằng một đường thẳng (hoặc siêu phẳng trong các chiều cao hơn). Hạn chế này, được Minsky và Papert chứng minh năm 1969 với bài toán XOR, đã tạm thời làm chậm nghiên cứu neural network cho đến khi multilayer perceptron được giới thiệu.

### #490. Vai trò của hàm kích hoạt trong neural network là gì?
**Mức độ:** `Senior`

Hàm kích hoạt đưa tính phi tuyến vào network, cho phép nó học các mối quan hệ phức tạp giữa input và output. Nếu không có hàm kích hoạt phi tuyến, ngay cả mạng đa lớp cũng sẽ hoạt động như một phép biến đổi tuyến tính đơn giản. Các hàm phổ biến bao gồm ReLU, sigmoid và tanh, mỗi hàm có những thuộc tính cụ thể tùy theo trường hợp sử dụng.

### #491. Hàm kích hoạt nào được sử dụng phổ biến nhất trong các lớp ẩn của các network hiện đại?
**Mức độ:** `Senior`

ReLU (Rectified Linear Unit) đã trở thành hàm kích hoạt tiêu chuẩn cho các lớp ẩn vì nó đơn giản để tính toán (max(0, x)), cho phép huấn luyện nhanh hơn và giảm thiểu vấn đề vanishing gradient. Không giống như sigmoid hay tanh bị bão hòa, ReLU không bão hòa với các giá trị dương. Tuy nhiên, nó có thể gặp vấn đề dying ReLU, do đó tồn tại các biến thể như Leaky ReLU.

### #492. Khi nào nên sử dụng hàm kích hoạt softmax trong neural network?
**Mức độ:** `Senior`

Softmax được sử dụng trong lớp output cho các bài toán phân loại nhiều lớp vì nó chuyển đổi các logit thành phân phối xác suất trong đó tổng tất cả output bằng 1. Điều này cho phép diễn giải mỗi output như xác suất thuộc về một lớp. Đối với phân loại nhị phân, sigmoid được ưa chuộng, và đối với hồi quy, không sử dụng hàm kích hoạt hoặc sử dụng hàm kích hoạt tuyến tính.

### #493. Backpropagation là gì trong huấn luyện neural network?
**Mức độ:** `Senior`

Backpropagation là thuật toán tính toán các gradient của hàm loss đối với mỗi trọng số trong network sử dụng quy tắc chuỗi. Nó lan truyền lỗi từ output đến input, từng lớp một, xác định cách điều chỉnh mỗi trọng số để giảm thiểu lỗi. Kết hợp với một optimizer như SGD hay Adam, nó cho phép học các trọng số tối ưu.

### #494. Gradient descent là gì và mục tiêu của nó là gì?
**Mức độ:** `Senior`

Gradient descent là một thuật toán tối ưu hóa lặp đi lặp lại nhằm giảm thiểu hàm loss bằng cách cập nhật các tham số theo hướng ngược với gradient. Tại mỗi lần lặp, các trọng số được điều chỉnh tỷ lệ với gradient âm nhân với learning rate. Mục tiêu là tìm giá trị nhỏ nhất của hàm loss, lý tưởng là giá trị nhỏ nhất toàn cục, mặc dù các mạng sâu thường hội tụ về các giá trị nhỏ nhất cục bộ chấp nhận được.

### #495. Sự khác biệt giữa batch gradient descent, mini-batch và stochastic gradient descent là gì?
**Mức độ:** `Senior`

Batch gradient descent tính toán gradient trên toàn bộ dataset trước mỗi lần cập nhật, điều này ổn định nhưng chậm và tốn nhiều bộ nhớ. Stochastic gradient descent (SGD) cập nhật sau mỗi ví dụ, nhanh nhưng nhiễu. Mini-batch là một thỏa hiệp: gradient được tính trên một batch nhỏ các ví dụ (thường là 32-256), mang lại sự cân bằng tốt giữa độ ổn định, tốc độ và sử dụng bộ nhớ GPU.

### #496. Epoch là gì trong huấn luyện neural network?
**Mức độ:** `Senior`

Một epoch tương ứng với một lần đi qua toàn bộ dataset huấn luyện. Nếu dataset chứa 10.000 ví dụ và batch size là 100, một epoch bao gồm 100 lần lặp. Số epoch cần thiết phụ thuộc vào độ phức tạp của bài toán và kích thước dữ liệu. Quá ít epoch gây ra underfitting, quá nhiều gây ra overfitting. Các kỹ thuật như early stopping giúp dừng huấn luyện tại điểm tối ưu.

### #497. Tác động của batch size đến huấn luyện neural network là gì?
**Mức độ:** `Senior`

Batch size ảnh hưởng đến độ ổn định và tốc độ huấn luyện. Batch size lớn tạo ra gradient ổn định hơn và cho phép sử dụng GPU tốt hơn, nhưng yêu cầu nhiều bộ nhớ hơn và có thể hội tụ về các minima ít tổng quát hóa hơn. Batch size nhỏ đưa vào nhiều noise hơn (hiệu ứng regularization) và thường hội tụ về minima tốt hơn, nhưng chậm hơn. Các giá trị điển hình là 32, 64, 128 hoặc 256.

### #498. Loss function là gì và tại sao nó quan trọng?
**Mức độ:** `Senior`

Loss function định lượng khoảng cách giữa các dự đoán của mô hình và giá trị thực tế. Đó là hàm mà thuật toán tối ưu hóa tìm cách giảm thiểu. Việc lựa chọn loss function phụ thuộc vào loại bài toán: MSE (Mean Squared Error) cho hồi quy, cross-entropy cho phân loại. Một loss được chọn tốt sẽ hướng dẫn việc học một cách hiệu quả và phản ánh mục tiêu nghiệp vụ của mô hình.

### #499. Loss function nào nên được sử dụng cho bài toán phân loại nhị phân?
**Mức độ:** `Senior`

Binary cross-entropy (hay log loss) là loss function tiêu chuẩn cho phân loại nhị phân. Nó phạt nặng các dự đoán tự tin nhưng sai, khuyến khích mô hình tạo ra các xác suất được hiệu chuẩn tốt. Nó được sử dụng với lớp output sigmoid tạo ra một xác suất giữa 0 và 1. Đối với phân loại nhiều lớp, sử dụng categorical cross-entropy với softmax.

### #500. Learning rate là gì và nó ảnh hưởng đến huấn luyện như thế nào?
**Mức độ:** `Senior`

Learning rate là một hyperparameter điều khiển độ lớn của các cập nhật trọng số ở mỗi lần lặp. Learning rate quá cao có thể khiến huấn luyện phân kỳ hoặc dao động quanh giá trị nhỏ nhất mà không hội tụ. Learning rate quá thấp làm huấn luyện rất chậm và có thể bị kẹt trong các minima cục bộ không tối ưu. Các kỹ thuật như learning rate scheduling hay các optimizer thích ứng (Adam) điều chỉnh tham số này một cách động.

### #501. Ưu điểm chính của optimizer Adam so với SGD cổ điển là gì?
**Mức độ:** `Senior`

Adam (Adaptive Moment Estimation) kết hợp những lợi thế của hai phần mở rộng của SGD: momentum (sử dụng trung bình động của gradient) và RMSprop (điều chỉnh learning rate cho từng tham số). Adam duy trì learning rate thích ứng cho mỗi tham số và nói chung mạnh mẽ hơn đối với lựa chọn learning rate ban đầu. Nó thường hội tụ nhanh hơn SGD, mặc dù SGD với momentum đôi khi có thể đạt được minima tốt hơn.

### #502. Vấn đề vanishing gradient là gì và khi nào nó xảy ra?
**Mức độ:** `Senior`

Vanishing gradient xảy ra khi các gradient trở nên cực kỳ nhỏ khi chúng lan truyền đến các lớp đầu trong quá trình backpropagation. Điều này thường xảy ra với các hàm kích hoạt như sigmoid hay tanh có đạo hàm nhỏ hơn 1, gây ra phép nhân lặp đi lặp lại của các giá trị nhỏ. Các lớp đầu sau đó học rất chậm. ReLU, skip connections (ResNet) và batch normalization giúp giảm thiểu vấn đề này.

### #503. Vấn đề exploding gradient là gì và làm thế nào để ngăn chặn nó?
**Mức độ:** `Senior`

Exploding gradient là đối lập của vanishing gradient: các gradient trở nên lớn theo cấp số nhân, gây ra cập nhật trọng số không ổn định và làm phân kỳ huấn luyện (NaN trong trọng số). Điều này có thể xảy ra với các network sâu hoặc RNN trên các chuỗi dài. Các giải pháp bao gồm gradient clipping (giới hạn chuẩn gradient), khởi tạo trọng số phù hợp, batch normalization, và sử dụng các kiến trúc như LSTM hoặc GRU.

### #504. L2 regularization (weight decay) là gì và nó hoạt động như thế nào?
**Mức độ:** `Senior`

Regularization L2 thêm một số hạng phạt vào hàm loss tỷ lệ với tổng bình phương các trọng số. Điều này đẩy các trọng số về các giá trị nhỏ hơn, giảm độ phức tạp hiệu quả của mô hình và hạn chế overfitting. Hệ số lambda điều khiển độ mạnh của regularization. L2 phân phối tầm quan trọng giữa tất cả các trọng số thay vì đưa chúng về không (không giống L1 vốn ưu tiên sparsity).

### #505. Dropout hoạt động như thế nào với tư cách là một kỹ thuật regularization?
**Mức độ:** `Senior`

Dropout ngẫu nhiên vô hiệu hóa một tỷ lệ phần trăm các neuron (thường là 20-50%) trong mỗi lần lặp huấn luyện bằng cách đặt output của chúng về không. Điều này ngăn các neuron đồng thích ứng quá mức và buộc network học các biểu diễn dư thừa và mạnh mẽ. Trong quá trình suy luận, tất cả các neuron đều hoạt động nhưng output của chúng được nhân với (1-p) để bù. Dropout hoạt động như một ensemble của các sub-network.

### #506. Tại sao việc khởi tạo trọng số quan trọng trong neural network?
**Mức độ:** `Senior`

Khởi tạo kém có thể gây ra vanishing hoặc exploding gradient ngay từ đầu quá trình huấn luyện. Nếu các trọng số quá nhỏ, các kích hoạt giảm qua các lớp. Nếu quá lớn, các kích hoạt bão hòa. Các phương pháp như Xavier (Glorot) hay He initialization điều chỉnh tỷ lệ trọng số dựa trên số lượng neuron đến và đi, duy trì phương sai kích hoạt ổn định trên toàn network.

### #507. Phương pháp khởi tạo trọng số nào được khuyến nghị với hàm kích hoạt ReLU?
**Mức độ:** `Senior`

He initialization (còn gọi là Kaiming) được khuyến nghị cho ReLU vì nó tính đến việc ReLU đưa một nửa các kích hoạt (giá trị âm) về không. Nó khởi tạo các trọng số với phương sai 2/n trong đó n là số lượng neuron đến, bù đắp cho việc giảm phương sai do ReLU gây ra. Xavier initialization được ưa chuộng cho tanh hay sigmoid, vốn đối xứng quanh số không.

### #508. Batch normalization là gì và những lợi thế của nó là gì?
**Mức độ:** `Senior`

Batch normalization chuẩn hóa các kích hoạt của mỗi lớp bằng cách trừ trung bình và chia cho độ lệch chuẩn của mini-batch, sau đó áp dụng các tham số có thể học (gamma và beta). Nó giảm covariate shift nội bộ, cho phép sử dụng learning rate cao hơn, tăng tốc hội tụ và đóng vai trò như một dạng regularization. Nó thường được áp dụng trước hoặc sau hàm kích hoạt tùy thuộc vào kiến trúc.

### #509. Learning rate scheduling là gì và khi nào nên sử dụng nó?
**Mức độ:** `Senior`

Learning rate scheduling liên quan đến việc điều chỉnh learning rate trong quá trình huấn luyện theo một chiến lược được xác định trước. Các phương pháp phổ biến bao gồm step decay, cosine annealing, warmup (tăng dần ở đầu) và reduce on plateau (giảm khi metric đình trệ). Bắt đầu với learning rate cao cho phép khám phá nhanh, sau đó giảm nó giúp tinh chỉnh hội tụ đến minimum chính xác.

### #510. Làm thế nào để phát hiện overfitting trong quá trình huấn luyện neural network?
**Mức độ:** `Senior`

Overfitting được phát hiện bằng cách so sánh các đường cong loss (hoặc accuracy) trên các tập huấn luyện và validation. Nếu loss huấn luyện tiếp tục giảm trong khi loss validation đình trệ hoặc tăng, mô hình đang overfitting dữ liệu huấn luyện. Early stopping liên quan đến việc dừng huấn luyện khi hiệu suất validation ngừng cải thiện, do đó tránh overfitting trong khi giữ lại checkpoint mô hình tốt nhất.

### #511. Khi nào nên sử dụng neural network dense (fully connected) thay vì một kiến trúc chuyên biệt?
**Mức độ:** `Senior`

Mạng dense (MLP) phù hợp cho dữ liệu dạng bảng có cấu trúc, nơi không có cấu trúc không gian hoặc tuần tự để khai thác. Đối với hình ảnh, CNN khai thác cấu trúc không gian và bất biến dịch chuyển. Đối với chuỗi (văn bản, time series), RNN hoặc Transformer nắm bắt các phụ thuộc thời gian. Mạng dense vẫn hữu ích như các lớp phân loại cuối cùng trong các kiến trúc này.
