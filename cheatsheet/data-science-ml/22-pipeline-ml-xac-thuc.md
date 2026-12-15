# 22. Pipeline ML & Xác thực

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#444** (`Mid-level`) — Lợi ích chính của việc sử dụng Pipeline scikit-learn thay vì áp dụng các phép biến đổi thủ công là gì?
- **#445** (`Mid-level`) — Phương thức nào nên được gọi trên Pipeline để training tất cả các bước và đưa ra dự đoán?
- **#446** (`Mid-level`) — Data leakage trong ngữ cảnh machine learning là gì?
- **#447** (`Mid-level`) — Vai trò của ColumnTransformer trong scikit-learn là gì?
- **#448** (`Mid-level`) — K-Fold cross-validation là gì?
- **#449** (`Mid-level`) — Sự khác biệt chính giữa GridSearchCV và RandomizedSearchCV là gì?
- **#450** (`Mid-level`) — Tại sao sử dụng StratifiedKFold thay vì KFold cho bài toán classification?
- **#451** (`Mid-level`) — Nguyên nhân phổ biến của data leakage trong quá trình preprocessing là gì?
- **#452** (`Mid-level`) — Làm thế nào để truy cập các hyperparameter tốt nhất được tìm thấy bởi GridSearchCV?
- **#453** (`Mid-level`) — Tham số GridSearchCV nào kiểm soát số fold được sử dụng cho cross-validation?
- **#454** (`Mid-level`) — Hàm nào sử dụng để lấy score cross-validation mà không cần tìm kiếm hyperparameter?
- **#455** (`Mid-level`) — Làm thế nào để đặt tên các bước của Pipeline scikit-learn để truy cập sau này?
- **#456** (`Mid-level`) — Lợi thế của RandomizedSearchCV trên không gian hyperparameter lớn là gì?
- **#457** (`Mid-level`) — Làm thế nào để chỉ định phân phối liên tục cho hyperparameter trong RandomizedSearchCV?
- **#458** (`Mid-level`) — Làm thế nào để định nghĩa hyperparameter cho các bước Pipeline trong GridSearchCV?
- **#459** (`Mid-level`) — Chiến lược cross-validation nào sử dụng cho dữ liệu có nhóm (ví dụ: bệnh nhân)?
- **#460** (`Mid-level`) — Vai trò của tham số remainder trong ColumnTransformer là gì?
- **#461** (`Mid-level`) — Hàm nào sử dụng để lấy dự đoán cross-validation trên toàn bộ dataset?
- **#462** (`Mid-level`) — Làm thế nào để tránh data leakage khi imputation giá trị thiếu?
- **#463** (`Mid-level`) — Tham số GridSearchCV nào cho phép song song hóa tìm kiếm trên nhiều lõi CPU?
- **#464** (`Mid-level`) — Làm thế nào để lấy kết quả chi tiết của tất cả các tổ hợp được kiểm tra bởi GridSearchCV?
- **#465** (`Mid-level`) — Đâu là phương pháp tốt nhất để tránh data leakage với feature selection?

---

## Câu hỏi & Câu trả lời nhanh

### #444. Lợi ích chính của việc sử dụng Pipeline scikit-learn thay vì áp dụng các phép biến đổi thủ công là gì?
**Mức độ:** `Mid-level`

Pipeline đảm bảo rằng các phép biến đổi giống nhau được áp dụng nhất quán cho cả dữ liệu training và testing. Nó đóng gói tất cả các bước preprocessing và modeling vào một đối tượng duy nhất, giúp đơn giản hóa code, ngăn ngừa data leakage và dễ dàng triển khai model vào production.

### #445. Phương thức nào nên được gọi trên Pipeline để training tất cả các bước và đưa ra dự đoán?
**Mức độ:** `Mid-level`

Phương thức fit_predict không tồn tại cho Pipeline regression hoặc classification. Bạn cần gọi fit() trước để training pipeline, sau đó gọi predict() để nhận dự đoán. Hoặc, fit() theo sau bởi predict() có thể được gọi riêng biệt để kiểm soát nhiều hơn.

### #446. Data leakage trong ngữ cảnh machine learning là gì?
**Mức độ:** `Mid-level`

Data leakage xảy ra khi thông tin từ test set hoặc dữ liệu tương lai vô tình được sử dụng trong quá trình training. Điều này có thể xảy ra trong quá trình preprocessing (tính mean trên toàn bộ dataset trước khi split) hoặc thông qua các feature gián tiếp chứa target. Kết quả là hiệu suất cao một cách giả tạo mà không thể tổng quát hóa.

### #447. Vai trò của ColumnTransformer trong scikit-learn là gì?
**Mức độ:** `Mid-level`

ColumnTransformer cho phép áp dụng các phép biến đổi khác nhau cho các cột khác nhau của DataFrame. Ví dụ, StandardScaler trên các cột số và OneHotEncoder trên các cột phân loại, tất cả trong một đối tượng duy nhất tích hợp vào Pipeline.

### #448. K-Fold cross-validation là gì?
**Mức độ:** `Mid-level`

K-Fold cross-validation chia dataset thành K phần bằng nhau (fold). Model được training K lần, mỗi lần lặp sử dụng K-1 fold cho training và 1 fold cho validation. Kỹ thuật này cung cấp ước tính hiệu suất model mạnh mẽ hơn bằng cách sử dụng tất cả dữ liệu cho validation.

### #449. Sự khác biệt chính giữa GridSearchCV và RandomizedSearchCV là gì?
**Mức độ:** `Mid-level`

GridSearchCV kiểm tra đầy đủ tất cả các tổ hợp hyperparameter được chỉ định, có thể rất tốn thời gian. RandomizedSearchCV lấy mẫu ngẫu nhiên một số tổ hợp cố định, làm cho nó nhanh hơn đối với không gian tìm kiếm lớn trong khi thường tìm được các giải pháp tốt.

### #450. Tại sao sử dụng StratifiedKFold thay vì KFold cho bài toán classification?
**Mức độ:** `Mid-level`

StratifiedKFold bảo toàn tỷ lệ class trong mỗi fold. Đối với dataset có 80% class A và 20% class B, mỗi fold sẽ chứa phân phối tương tự. Điều này cần thiết cho dataset không cân bằng để tránh fold thiếu một số class.

### #451. Nguyên nhân phổ biến của data leakage trong quá trình preprocessing là gì?
**Mức độ:** `Mid-level`

Tính toán thống kê chuẩn hóa (mean, độ lệch chuẩn) trên toàn bộ dataset trước khi train/test split là nguyên nhân điển hình của data leakage. Thống kê phải được tính toán chỉ trên tập training, sau đó áp dụng cho tập test.

### #452. Làm thế nào để truy cập các hyperparameter tốt nhất được tìm thấy bởi GridSearchCV?
**Mức độ:** `Mid-level`

Sau khi gọi fit() trên đối tượng GridSearchCV, thuộc tính best_params_ chứa dictionary với các hyperparameter tốt nhất được tìm thấy. Thuộc tính best_score_ cung cấp score tương ứng, và best_estimator_ cung cấp model được training lại với các tham số này.

### #453. Tham số GridSearchCV nào kiểm soát số fold được sử dụng cho cross-validation?
**Mức độ:** `Mid-level`

Tham số cv của GridSearchCV xác định chiến lược cross-validation. Có thể là một số nguyên (số fold), một đối tượng splitter (KFold, StratifiedKFold), hoặc một iterable. Mặc định, nó sử dụng 5 fold với phân tầng cho classification.

### #454. Hàm nào sử dụng để lấy score cross-validation mà không cần tìm kiếm hyperparameter?
**Mức độ:** `Mid-level`

Hàm cross_val_score từ sklearn.model_selection đánh giá model với cross-validation và trả về score cho mỗi fold. Nó hữu ích để nhanh chóng đánh giá model với hyperparameter cố định, mà không thực hiện tìm kiếm hyperparameter.

### #455. Làm thế nào để đặt tên các bước của Pipeline scikit-learn để truy cập sau này?
**Mức độ:** `Mid-level`

Các bước Pipeline được định nghĩa là một danh sách tuple (tên, estimator). Ví dụ: Pipeline(steps=[('scaler', StandardScaler()), ('clf', LogisticRegression())]). Các tên này cho phép truy cập các bước qua pipeline.named_steps hoặc pipeline['tên'].

### #456. Lợi thế của RandomizedSearchCV trên không gian hyperparameter lớn là gì?
**Mức độ:** `Mid-level`

RandomizedSearchCV hiệu quả hơn vì nó kiểm tra một số tổ hợp cố định (n_iter) thay vì tất cả. Đối với không gian có 1000 tổ hợp khả thi, GridSearchCV kiểm tra cả 1000 trong khi RandomizedSearchCV có thể chỉ kiểm tra 100, thường tìm được các giải pháp tốt trong một phần thời gian.

### #457. Làm thế nào để chỉ định phân phối liên tục cho hyperparameter trong RandomizedSearchCV?
**Mức độ:** `Mid-level`

RandomizedSearchCV chấp nhận phân phối scipy.stats để lấy mẫu các giá trị liên tục. Ví dụ, scipy.stats.uniform(0, 1) cho phân phối đều giữa 0 và 1, hoặc scipy.stats.loguniform(1e-4, 1e-1) cho thang logarit. GridSearchCV chỉ chấp nhận các danh sách rời rạc.

### #458. Làm thế nào để định nghĩa hyperparameter cho các bước Pipeline trong GridSearchCV?
**Mức độ:** `Mid-level`

Đối với Pipeline, hyperparameter được chỉ định bằng ký hiệu step_name__parameter. Ví dụ, đối với pipeline với bước 'clf' loại RandomForest: param_grid = {'clf__n_estimators': [100, 200], 'clf__max_depth': [5, 10]}. Dấu gạch dưới kép phân tách tên bước với tham số.

### #459. Chiến lược cross-validation nào sử dụng cho dữ liệu có nhóm (ví dụ: bệnh nhân)?
**Mức độ:** `Mid-level`

GroupKFold đảm bảo rằng cùng một nhóm không bao giờ xuất hiện đồng thời trong tập training và test. Điều này rất quan trọng đối với dữ liệu y tế trong đó nhiều quan sát đến từ cùng một bệnh nhân: chúng ta muốn đánh giá khả năng tổng quát hóa cho bệnh nhân mới, không phải ghi nhớ bệnh nhân hiện có.

### #460. Vai trò của tham số remainder trong ColumnTransformer là gì?
**Mức độ:** `Mid-level`

Tham số remainder xác định cách xử lý các cột không được chỉ định trong phép biến đổi. Mặc định ('drop'), chúng bị loại bỏ. Với 'passthrough', chúng được giữ nguyên không đổi. Bạn cũng có thể truyền một transformer để xử lý chúng.

### #461. Hàm nào sử dụng để lấy dự đoán cross-validation trên toàn bộ dataset?
**Mức độ:** `Mid-level`

cross_val_predict trả về các dự đoán out-of-fold cho mỗi quan sát trong dataset. Mỗi quan sát được dự đoán bởi một model được training trên các fold khác. Điều này hữu ích cho việc trực quan hóa residual hoặc xây dựng meta-feature cho stacking.

### #462. Làm thế nào để tránh data leakage khi imputation giá trị thiếu?
**Mức độ:** `Mid-level`

Imputation phải được fit chỉ trên dữ liệu training. Sử dụng SimpleImputer trong Pipeline đảm bảo rằng giá trị imputation (mean, median) được tính trên tập training trong fit(), sau đó được áp dụng cho tập test trong transform().

### #463. Tham số GridSearchCV nào cho phép song song hóa tìm kiếm trên nhiều lõi CPU?
**Mức độ:** `Mid-level`

Tham số n_jobs kiểm soát số lượng job song song. n_jobs=-1 sử dụng tất cả các lõi có sẵn. n_jobs=1 chạy tuần tự (mặc định). Song song hóa có thể tăng tốc tìm kiếm đáng kể, đặc biệt với nhiều tổ hợp.

### #464. Làm thế nào để lấy kết quả chi tiết của tất cả các tổ hợp được kiểm tra bởi GridSearchCV?
**Mức độ:** `Mid-level`

Thuộc tính cv_results_ chứa một dictionary với mean score và độ lệch chuẩn cho mỗi tổ hợp được kiểm tra, thời gian thực thi và xếp hạng. Dictionary này có thể được chuyển đổi thành pandas DataFrame để phân tích chi tiết kết quả.

### #465. Đâu là phương pháp tốt nhất để tránh data leakage với feature selection?
**Mức độ:** `Mid-level`

Feature selection phải được bao gồm trong Pipeline và thực hiện sau khi train/test split. Nếu việc lựa chọn được thực hiện trên toàn bộ dataset, các feature được chọn dựa trên test set, gây bias đánh giá. SelectKBest hoặc RFE nên là các bước Pipeline.
