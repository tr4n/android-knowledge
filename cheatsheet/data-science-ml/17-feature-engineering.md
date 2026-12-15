# 17. Feature Engineering

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#328** (`Mid-level`) — Loại encoding nào nên được sử dụng cho biến phân loại danh nghĩa với ít danh mục riêng biệt (dưới 10)?
- **#329** (`Mid-level`) — Sự khác biệt chính giữa StandardScaler và MinMaxScaler là gì?
- **#330** (`Mid-level`) — Scaler nào nên được ưu tiên khi dữ liệu chứa các outliers đáng kể?
- **#331** (`Mid-level`) — Label Encoding là gì và khi nào nên sử dụng nó?
- **#332** (`Mid-level`) — Target Encoding có thể gây ra vấn đề gì và làm thế nào để tránh nó?
- **#333** (`Mid-level`) — Tại sao việc scaling features cần thiết trước khi huấn luyện model hồi quy tuyến tính có regularization?
- **#334** (`Mid-level`) — One-Hot Encoding là gì và nhược điểm chính của nó là gì?
- **#335** (`Mid-level`) — Phương pháp feature selection nào chỉ dựa trên các thuộc tính thống kê của features?
- **#336** (`Mid-level`) — Lựa chọn features bằng Recursive Feature Elimination (RFE) hoạt động như thế nào?
- **#337** (`Mid-level`) — Lợi thế chính của các phương pháp embedded feature selection so với phương pháp wrapper là gì?
- **#338** (`Mid-level`) — Làm thế nào để tạo polynomial features và lợi ích của chúng là gì?
- **#339** (`Mid-level`) — Binning (rời rạc hóa) là gì và khi nào nó hữu ích?
- **#340** (`Mid-level`) — Vai trò của ColumnTransformer trong scikit-learn là gì?
- **#341** (`Mid-level`) — Tại sao sử dụng Pipeline scikit-learn thay vì các biến đổi tuần tự thủ công?
- **#342** (`Mid-level`) — Biến đổi nào nên áp dụng cho một biến với phân phối lệch (skewed) cao?
- **#343** (`Mid-level`) — L1 regularization (Lasso) thực hiện lựa chọn features như thế nào?
- **#344** (`Mid-level`) — Sự khác biệt giữa fit, transform và fit_transform trong scikit-learn là gì?
- **#345** (`Mid-level`) — Làm thế nào để xử lý các danh mục mới xuất hiện trong test set nhưng không có trong train set?
- **#346** (`Mid-level`) — Mục đích của Variance Threshold trong lựa chọn features là gì?
- **#347** (`Mid-level`) — Làm thế nào để tránh data leakage trong quá trình feature engineering với cross-validation?
- **#348** (`Mid-level`) — Kỹ thuật nào để sử dụng cho việc tạo features từ ngày tháng và timestamps?
- **#349** (`Mid-level`) — Tại sao không nên loại bỏ tham số drop='first' khỏi OneHotEncoder cho hồi quy tuyến tính?

---

## Câu hỏi & Câu trả lời nhanh

### #328. Loại encoding nào nên được sử dụng cho biến phân loại danh nghĩa với ít danh mục riêng biệt (dưới 10)?
**Mức độ:** `Mid-level`

One-Hot Encoding lý tưởng cho các biến danh nghĩa với ít danh mục vì nó tạo một cột nhị phân cho mỗi danh mục mà không đưa vào thứ tự nhân tạo. Khác với Label Encoding gán số (0, 1, 2...), One-Hot ngăn model diễn giải mối quan hệ thứ tự không tồn tại giữa các danh mục.

### #329. Sự khác biệt chính giữa StandardScaler và MinMaxScaler là gì?
**Mức độ:** `Mid-level`

StandardScaler căn giữa dữ liệu quanh 0 với độ lệch chuẩn 1 (z-score), trong khi MinMaxScaler chuẩn hóa dữ liệu trong một khoảng cố định, thường là [0, 1]. StandardScaler ít nhạy cảm với outliers hơn vì nó sử dụng giá trị trung bình và độ lệch chuẩn, trong khi MinMaxScaler có thể bị ảnh hưởng mạnh bởi các giá trị cực trị.

### #330. Scaler nào nên được ưu tiên khi dữ liệu chứa các outliers đáng kể?
**Mức độ:** `Mid-level`

RobustScaler sử dụng trung vị và khoảng tứ phân vị (IQR) thay vì trung bình và độ lệch chuẩn, làm cho nó robust với outliers. Các giá trị cực trị không ảnh hưởng đáng kể đến các thống kê này, không giống như StandardScaler hay MinMaxScaler có thể bị thiên vị mạnh bởi outliers.

### #331. Label Encoding là gì và khi nào nên sử dụng nó?
**Mức độ:** `Mid-level`

Label Encoding gán một số nguyên duy nhất cho mỗi danh mục (0, 1, 2...). Nó phù hợp cho các biến thứ tự nơi thứ tự có ý nghĩa (ví dụ: thấp, trung bình, cao). Đối với các biến danh nghĩa không có thứ tự tự nhiên, Label Encoding có thể gây nhầm lẫn cho model bằng cách gợi ý một mối quan hệ thứ tự không tồn tại.

### #332. Target Encoding có thể gây ra vấn đề gì và làm thế nào để tránh nó?
**Mức độ:** `Mid-level`

Target Encoding có thể gây ra data leakage vì nó sử dụng biến mục tiêu để mã hóa features. Để tránh điều này, hãy tính trung bình trên các fold cross-validation hoặc sử dụng regularization (smoothing). Điều này ngăn thông tin mục tiêu rò rỉ trực tiếp vào features huấn luyện.

### #333. Tại sao việc scaling features cần thiết trước khi huấn luyện model hồi quy tuyến tính có regularization?
**Mức độ:** `Mid-level`

Các model có regularization (Ridge, Lasso) phạt các hệ số như nhau. Không có scaling, các features có thang đo lớn sẽ có hệ số nhỏ một cách nhân tạo và bị phạt quá mức. Scaling đảm bảo regularization được áp dụng công bằng cho mọi features, bất kể thang đo gốc.

### #334. One-Hot Encoding là gì và nhược điểm chính của nó là gì?
**Mức độ:** `Mid-level`

One-Hot Encoding tạo một cột nhị phân cho mỗi danh mục duy nhất, với 1 nếu danh mục có mặt và 0 nếu không. Nhược điểm chính là curse of dimensionality: một biến với 1000 danh mục tạo ra 1000 cột mới, tăng đáng kể kích thước dataset và nguy cơ overfitting.

### #335. Phương pháp feature selection nào chỉ dựa trên các thuộc tính thống kê của features?
**Mức độ:** `Mid-level`

Phương pháp filter đánh giá features độc lập với model, sử dụng các thước đo thống kê như tương quan, chi-square, thông tin tương hỗ, hoặc phương sai. Chúng nhanh nhưng không nắm bắt tương tác giữa các features. Phương pháp wrapper và embedded sử dụng model để đánh giá features.

### #336. Lựa chọn features bằng Recursive Feature Elimination (RFE) hoạt động như thế nào?
**Mức độ:** `Mid-level`

RFE huấn luyện một model, xếp hạng features theo tầm quan trọng, loại bỏ feature ít quan trọng nhất, sau đó lặp lại quá trình cho đến khi đạt được số features mong muốn. Đây là phương pháp wrapper sử dụng hệ số model hoặc tầm quan trọng của features để hướng dẫn việc loại bỏ.

### #337. Lợi thế chính của các phương pháp embedded feature selection so với phương pháp wrapper là gì?
**Mức độ:** `Mid-level`

Phương pháp embedded (Lasso, Ridge, Random Forest importance) thực hiện lựa chọn features trong quá trình huấn luyện model, nhanh hơn nhiều so với phương pháp wrapper đòi hỏi huấn luyện model nhiều lần. Chúng cung cấp một sự cân bằng tốt giữa hiệu suất và chi phí tính toán.

### #338. Làm thế nào để tạo polynomial features và lợi ích của chúng là gì?
**Mức độ:** `Mid-level`

Polynomial features được tạo bằng cách nâng features hiện có lên lũy thừa (x², x³) và tạo các tương tác của chúng (x1*x2). Chúng cho phép model tuyến tính nắm bắt các mối quan hệ phi tuyến trong dữ liệu. PolynomialFeatures từ scikit-learn tự động hóa việc tạo này với độ có thể cấu hình.

### #339. Binning (rời rạc hóa) là gì và khi nào nó hữu ích?
**Mức độ:** `Mid-level`

Binning chuyển đổi một biến liên tục thành các danh mục bằng cách tạo các khoảng (bins). Nó hữu ích để giảm tác động của outliers, đơn giản hóa các mối quan hệ phi tuyến, hoặc làm cho dữ liệu dễ diễn giải hơn. Các chiến lược phổ biến bao gồm khoảng đều (uniform), phân vị, hoặc ngưỡng kinh doanh được định nghĩa bởi chuyên gia.

### #340. Vai trò của ColumnTransformer trong scikit-learn là gì?
**Mức độ:** `Mid-level`

ColumnTransformer cho phép áp dụng các biến đổi khác nhau cho các cột khác nhau của dataset. Ví dụ, StandardScaler trên các cột số và OneHotEncoder trên các cột phân loại, tất cả trong một bước. Điều này tạo điều kiện cho việc tạo các pipeline preprocessing nhất quán và có thể tái tạo.

### #341. Tại sao sử dụng Pipeline scikit-learn thay vì các biến đổi tuần tự thủ công?
**Mức độ:** `Mid-level`

Pipeline đảm bảo các biến đổi tương tự được áp dụng nhất quán trên dữ liệu huấn luyện và kiểm tra, tránh data leakage. Nó cũng đơn giản hóa cross-validation và deployment bằng cách đóng gói toàn bộ preprocessing và model trong một đối tượng có thể tuần tự hóa duy nhất.

### #342. Biến đổi nào nên áp dụng cho một biến với phân phối lệch (skewed) cao?
**Mức độ:** `Mid-level`

Các biến đổi logarit, căn bậc hai, hoặc Box-Cox giảm độ lệch và đưa phân phối gần với phân phối chuẩn hơn. Biến đổi log phổ biến nhất cho dữ liệu dương với đuôi bên phải. Box-Cox linh hoạt hơn vì nó tự động tìm tham số biến đổi tối ưu.

### #343. L1 regularization (Lasso) thực hiện lựa chọn features như thế nào?
**Mức độ:** `Mid-level`

L1 regularization thêm một hình phạt tỷ lệ với giá trị tuyệt đối của các hệ số. Hình phạt này đẩy một số hệ số chính xác về không, loại bỏ hiệu quả các features tương ứng. Đây là phương pháp embedded feature selection vì việc lựa chọn xảy ra trong quá trình huấn luyện model.

### #344. Sự khác biệt giữa fit, transform và fit_transform trong scikit-learn là gì?
**Mức độ:** `Mid-level`

fit tính toán các tham số biến đổi trên dữ liệu (trung bình, độ lệch chuẩn, danh mục). transform áp dụng biến đổi với các tham số đã học. fit_transform thực hiện cả hai trong một bước. Sử dụng fit_transform trên train set và chỉ transform trên test set để tránh data leakage.

### #345. Làm thế nào để xử lý các danh mục mới xuất hiện trong test set nhưng không có trong train set?
**Mức độ:** `Mid-level`

Có nhiều chiến lược: gán một danh mục đặc biệt 'unknown', sử dụng tham số handle_unknown='ignore' của OneHotEncoder đặt tất cả bit về không, hoặc nhóm các danh mục hiếm vào một danh mục 'other' trong quá trình preprocessing. Lựa chọn phụ thuộc vào bối cảnh kinh doanh và model được sử dụng.

### #346. Mục đích của Variance Threshold trong lựa chọn features là gì?
**Mức độ:** `Mid-level`

Variance Threshold loại bỏ các features có phương sai dưới một ngưỡng cho trước. Một feature có phương sai bằng không hoặc gần bằng không có cùng giá trị cho hầu hết các quan sát và do đó không cung cấp thông tin phân biệt cho model. Đây là phương pháp filter đơn giản và nhanh chóng thường được sử dụng làm bước đầu tiên.

### #347. Làm thế nào để tránh data leakage trong quá trình feature engineering với cross-validation?
**Mức độ:** `Mid-level`

Preprocessing phải được bao gồm trong Pipeline và áp dụng cho từng fold cross-validation riêng biệt. Các tham số (trung bình, độ lệch chuẩn, danh mục) phải được tính chỉ trên train fold và áp dụng cho validation fold. Không bao giờ fit preprocessing trên toàn bộ dataset trước khi split.

### #348. Kỹ thuật nào để sử dụng cho việc tạo features từ ngày tháng và timestamps?
**Mức độ:** `Mid-level`

Trích xuất các thành phần thời gian: năm, tháng, ngày, ngày trong tuần, giờ, phút. Tạo các features dẫn xuất như is_weekend, is_holiday, quarter, time_since_event. Các features tuần hoàn này cũng có thể được encode bằng sin/cos để bảo toàn tính liên tục (tháng 12 gần tháng 1).

### #349. Tại sao không nên loại bỏ tham số drop='first' khỏi OneHotEncoder cho hồi quy tuyến tính?
**Mức độ:** `Mid-level`

Không có drop='first', các cột one-hot là đa cộng tuyến hoàn hảo (tổng của chúng luôn bằng 1), làm cho ma trận thiết kế trở nên kỳ dị trong hồi quy tuyến tính. Loại bỏ một cột (bẫy biến dummy) loại bỏ sự dư thừa này. Các model dựa trên cây không bị ảnh hưởng bởi vấn đề này.
