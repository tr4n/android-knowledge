# 25. TensorFlow & Keras

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#512** (`Senior`) — Sự khác biệt chính giữa Keras Sequential API và Functional API là gì?
- **#513** (`Senior`) — Làm thế nào để tạo một Sequential model với một Dense layer 64 neuron theo sau bởi một output layer 10 neuron?
- **#514** (`Senior`) — Vai trò của hàm kích hoạt 'softmax' trong output layer là gì?
- **#515** (`Senior`) — Làm thế nào để định nghĩa một model với Functional API có hai đầu vào khác biệt?
- **#516** (`Senior`) — Sử dụng callback nào để dừng huấn luyện khi validation loss không còn cải thiện?
- **#517** (`Senior`) — Làm thế nào để tự động lưu model tốt nhất trong quá trình huấn luyện?
- **#518** (`Senior`) — Lợi ích của việc sử dụng TensorBoard với Keras là gì?
- **#519** (`Senior`) — Sử dụng phương thức nào để biên dịch một Keras model trước khi huấn luyện?
- **#520** (`Senior`) — Sự khác biệt giữa model.save() và model.save_weights() là gì?
- **#521** (`Senior`) — Làm thế nào để tải một Keras model đã lưu ở định dạng HDF5?
- **#522** (`Senior`) — Callback nào giảm learning rate khi metric chững lại?
- **#523** (`Senior`) — Làm thế nào để tạo một Dense layer với regularization L2 trên trọng số?
- **#524** (`Senior`) — Lợi thế của định dạng SavedModel so với định dạng HDF5 là gì?
- **#525** (`Senior`) — Làm thế nào để thêm một Dropout layer trong model để giảm overfitting?
- **#526** (`Senior`) — Làm thế nào để tạo một callback tùy chỉnh trong Keras để thực thi mã ở cuối mỗi epoch?
- **#527** (`Senior`) — Làm thế nào để cấu hình TensorBoard để trực quan hóa các log huấn luyện trong Keras?
- **#528** (`Senior`) — Làm thế nào để tạo một residual (skip) connection với Functional API?
- **#529** (`Senior`) — Sử dụng layer nào để chuẩn hóa các kích hoạt trong mạng sâu?
- **#530** (`Senior`) — Làm thế nào để tiếp tục huấn luyện một model từ một checkpoint đã lưu?
- **#531** (`Senior`) — Làm thế nào để trực quan hóa kiến trúc của một Keras model dưới dạng đồ thị?
- **#532** (`Senior`) — Tham số model.fit() nào xác định tỷ lệ dữ liệu huấn luyện được sử dụng cho validation?
- **#533** (`Senior`) — Làm thế nào để định nghĩa một Keras model với nhiều đầu ra bằng Functional API?

---

## Câu hỏi & Câu trả lời nhanh

### #512. Sự khác biệt chính giữa Keras Sequential API và Functional API là gì?
**Mức độ:** `Senior`

Sequential API cho phép tạo model theo từng layer một cách tuyến tính, trong đó mỗi layer có đúng một đầu vào và một đầu ra. Functional API cung cấp tính linh hoạt cao hơn bằng cách cho phép các kiến trúc phức tạp: nhiều đầu vào, nhiều đầu ra, residual connections và shared layer graphs. Sử dụng Sequential cho các kiến trúc đơn giản và Functional cho các trường hợp nâng cao hơn.

### #513. Làm thế nào để tạo một Sequential model với một Dense layer 64 neuron theo sau bởi một output layer 10 neuron?
**Mức độ:** `Senior`

Phương pháp chuẩn là khởi tạo tf.keras.Sequential() sau đó sử dụng model.add() để thêm các layer từng cái một, hoặc truyền danh sách các layer trực tiếp vào constructor. Mỗi Dense layer nhận số units làm tham số, và layer đầu tiên yêu cầu chỉ định input_shape để xác định hình dạng dữ liệu đầu vào.

### #514. Vai trò của hàm kích hoạt 'softmax' trong output layer là gì?
**Mức độ:** `Senior`

Hàm softmax biến đổi logits (đầu ra thô) thành các xác suất có tổng bằng 1, điều này lý tưởng cho phân loại đa lớp. Mỗi đầu ra đại diện cho xác suất thuộc về một lớp. Nó thường được sử dụng với loss categorical_crossentropy cho nhãn one-hot hoặc sparse_categorical_crossentropy cho nhãn số nguyên.

### #515. Làm thế nào để định nghĩa một model với Functional API có hai đầu vào khác biệt?
**Mức độ:** `Senior`

Functional API sử dụng các tensor làm đối tượng và cho phép tạo các đồ thị tính toán tùy ý. Đầu tiên định nghĩa các đầu vào với tf.keras.Input(), sau đó áp dụng các layer như các hàm trên các tensor này. Nhiều đầu vào có thể được kết hợp với các layer như Concatenate hoặc Add trước khi được truyền đến các layer tiếp theo.

### #516. Sử dụng callback nào để dừng huấn luyện khi validation loss không còn cải thiện?
**Mức độ:** `Senior`

EarlyStopping giám sát một metric (thường là val_loss) và dừng huấn luyện nếu nó không cải thiện trong một số epoch nhất định được xác định bởi tham số patience. Tham số restore_best_weights cho phép khôi phục trọng số từ epoch tốt nhất. Điều này ngăn chặn overfitting và tiết kiệm thời gian tính toán.

### #517. Làm thế nào để tự động lưu model tốt nhất trong quá trình huấn luyện?
**Mức độ:** `Senior`

ModelCheckpoint là một callback lưu model định kỳ hoặc chỉ khi metric được giám sát cải thiện. Với save_best_only=True, chỉ model tốt nhất được giữ lại. Định dạng có thể là HDF5 (.h5) hoặc SavedModel (thư mục). Khuyến nghị giám sát val_loss hoặc val_accuracy tùy thuộc vào tác vụ.

### #518. Lợi ích của việc sử dụng TensorBoard với Keras là gì?
**Mức độ:** `Senior`

TensorBoard là một công cụ trực quan hóa cho phép theo dõi thời gian thực các metric huấn luyện (loss, accuracy), trực quan hóa kiến trúc model, phân tích phân phối trọng số và gradient, và so sánh các thí nghiệm khác nhau. Nó được kích hoạt thông qua callback TensorBoard và khởi chạy bằng lệnh tensorboard --logdir=./logs.

### #519. Sử dụng phương thức nào để biên dịch một Keras model trước khi huấn luyện?
**Mức độ:** `Senior`

Phương thức model.compile() cấu hình quá trình huấn luyện bằng cách chỉ định optimizer (adam, sgd, rmsprop), hàm loss và các metric cần theo dõi. Bước này là bắt buộc trước khi gọi model.fit(). Việc lựa chọn optimizer và loss phụ thuộc vào loại bài toán: phân loại nhị phân, đa lớp hoặc hồi quy.

### #520. Sự khác biệt giữa model.save() và model.save_weights() là gì?
**Mức độ:** `Senior`

model.save() lưu model hoàn chỉnh: kiến trúc, trọng số, cấu hình biên dịch và trạng thái optimizer. model.save_weights() chỉ lưu trọng số, điều này yêu cầu tạo lại kiến trúc trước khi tải trọng số. Định dạng SavedModel (thư mục) được khuyến nghị cho production, HDF5 (.h5) cho khả năng tương thích cũ.

### #521. Làm thế nào để tải một Keras model đã lưu ở định dạng HDF5?
**Mức độ:** `Senior`

tf.keras.models.load_model() tải một model hoàn chỉnh từ một tệp HDF5 (.h5) hoặc thư mục SavedModel. Model được tải bao gồm kiến trúc, trọng số và cấu hình biên dịch, và có thể được sử dụng trực tiếp cho suy luận hoặc tiếp tục huấn luyện. Đối với custom objects (custom layer), sử dụng tham số custom_objects.

### #522. Callback nào giảm learning rate khi metric chững lại?
**Mức độ:** `Senior`

ReduceLROnPlateau giám sát một metric và giảm learning rate theo một hệ số nhất định (factor) nếu metric không cải thiện trong một số epoch (patience). Điều này giúp thoát khỏi các plateau huấn luyện bằng cách thực hiện các bước nhỏ hơn. Nó thường được sử dụng cùng với EarlyStopping cho chiến lược huấn luyện mạnh mẽ.

### #523. Làm thế nào để tạo một Dense layer với regularization L2 trên trọng số?
**Mức độ:** `Senior`

Tham số kernel_regularizer của Dense layer cho phép áp dụng regularization vào trọng số. tf.keras.regularizers.l2() thêm một hình phạt tỷ lệ với bình phương trọng số vào loss, giúp ngăn chặn overfitting bằng cách ngăn cản các trọng số quá lớn. L1 và L1L2 cũng có sẵn cho các chiến lược regularization khác.

### #524. Lợi thế của định dạng SavedModel so với định dạng HDF5 là gì?
**Mức độ:** `Senior`

SavedModel là định dạng gốc của TensorFlow lưu đồ thị tính toán hoàn chỉnh, cho phép serving với TensorFlow Serving, chuyển đổi sang TensorFlow Lite hoặc TensorFlow.js. Nó cũng độc lập với mã Python, điều này tạo điều kiện thuận lợi cho việc triển khai production. HDF5 vẫn hữu ích cho khả năng tương thích với các phiên bản Keras cũ hơn.

### #525. Làm thế nào để thêm một Dropout layer trong model để giảm overfitting?
**Mức độ:** `Senior`

Dropout layer ngẫu nhiên vô hiệu hóa một tỷ lệ phần trăm các neuron (được xác định bởi rate) trong quá trình huấn luyện, điều này buộc mạng phải mạnh mẽ và ngăn chặn sự đồng thích ứng của các neuron. Nó tự động bị vô hiệu hóa trong quá trình suy luận. Rate 0,2 đến 0,5 thường được sử dụng sau các dense layer.

### #526. Làm thế nào để tạo một callback tùy chỉnh trong Keras để thực thi mã ở cuối mỗi epoch?
**Mức độ:** `Senior`

Để tạo một callback tùy chỉnh, kế thừa từ tf.keras.callbacks.Callback và ghi đè các phương thức phù hợp như on_epoch_end, on_batch_end, on_train_begin, v.v. Các phương thức này nhận thông tin trạng thái huấn luyện thông qua tham số logs, cho phép kiểm soát chi tiết quá trình huấn luyện.

### #527. Làm thế nào để cấu hình TensorBoard để trực quan hóa các log huấn luyện trong Keras?
**Mức độ:** `Senior`

Callback TensorBoard được thêm vào danh sách callbacks của model.fit() với đường dẫn đến thư mục log. Sau đó TensorBoard có thể được khởi chạy thông qua lệnh tensorboard --logdir=./logs. Khuyến nghị sử dụng các thư mục con có dấu thời gian để tách các thí nghiệm khác nhau và tạo điều kiện thuận lợi cho việc so sánh.

### #528. Làm thế nào để tạo một residual (skip) connection với Functional API?
**Mức độ:** `Senior`

Residual connections cho phép gradient chảy trực tiếp đến các layer trước đó, tạo điều kiện thuận lợi cho việc huấn luyện mạng sâu. Với Functional API, sử dụng layer Add() để cộng đầu ra của một khối với đầu vào ban đầu của nó. Các kích thước phải khớp hoặc có thể cần một projection (Conv1D/Dense).

### #529. Sử dụng layer nào để chuẩn hóa các kích hoạt trong mạng sâu?
**Mức độ:** `Senior`

BatchNormalization chuẩn hóa các kích hoạt của mỗi batch bằng cách trừ trung bình và chia cho độ lệch chuẩn, sau đó áp dụng một phép biến đổi đã học (gamma và beta). Điều này ổn định việc huấn luyện, cho phép learning rate cao hơn và hoạt động như một regularizer. Nó thường được đặt sau Dense hoặc Conv2D layer, trước activation.

### #530. Làm thế nào để tiếp tục huấn luyện một model từ một checkpoint đã lưu?
**Mức độ:** `Senior`

Để tiếp tục huấn luyện, tải model hoàn chỉnh bằng load_model() nếu mọi thứ đã được lưu, hoặc tạo lại kiến trúc và tải trọng số bằng load_weights(). Trạng thái optimizer được tự động khôi phục bằng load_model(). Chỉ định initial_epoch trong model.fit() để tiếp tục đếm epoch chính xác.

### #531. Làm thế nào để trực quan hóa kiến trúc của một Keras model dưới dạng đồ thị?
**Mức độ:** `Senior`

tf.keras.utils.plot_model() tạo một hình ảnh của kiến trúc model hiển thị các layer và các kết nối của chúng. Tùy chọn show_shapes và show_layer_names cho phép hiển thị hình dạng tensor và tên layer. model.summary() cung cấp một bản tóm tắt văn bản với số lượng tham số trên mỗi layer.

### #532. Tham số model.fit() nào xác định tỷ lệ dữ liệu huấn luyện được sử dụng cho validation?
**Mức độ:** `Senior`

Tham số validation_split tự động chia dữ liệu huấn luyện: tỷ lệ được chỉ định (ví dụ: 0.2 cho 20%) được dành cho validation, phần còn lại cho huấn luyện. Sự phân chia này được thực hiện trước khi shuffle. Hoặc, validation_data cho phép cung cấp một dataset validation riêng biệt một cách rõ ràng.

### #533. Làm thế nào để định nghĩa một Keras model với nhiều đầu ra bằng Functional API?
**Mức độ:** `Senior`

Functional API cho phép tạo các model đa đầu ra bằng cách định nghĩa nhiều output layer từ một thân chung hoặc các nhánh riêng biệt. Model được khởi tạo với Model(inputs=..., outputs=[output1, output2]). Mỗi đầu ra có thể có loss riêng và các metric riêng của nó, được định nghĩa dưới dạng dictionary trong compile().
