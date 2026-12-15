# 20. Cây Quyết định & Ensemble

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#398** (`Mid-level`) — Decision tree trong Machine Learning là gì?
- **#399** (`Mid-level`) — Tiêu chí nào được sử dụng mặc định trong scikit-learn để đo chất lượng của một split trong cây phân loại?
- **#400** (`Mid-level`) — Sự khác biệt chính giữa Gini index và entropy với tư cách là tiêu chí split là gì?
- **#401** (`Mid-level`) — Pruning trong ngữ cảnh decision trees là gì?
- **#402** (`Mid-level`) — Siêu tham số nào kiểm soát độ sâu tối đa của decision tree trong scikit-learn?
- **#403** (`Mid-level`) — Random Forest là gì?
- **#404** (`Mid-level`) — Bagging (Bootstrap Aggregating) trong ngữ cảnh Random Forests là gì?
- **#405** (`Mid-level`) — Điểm Out-of-Bag (OOB) trong Random Forest là gì?
- **#406** (`Mid-level`) — Siêu tham số nào kiểm soát số lượng cây trong Random Forest?
- **#407** (`Mid-level`) — Tại sao Random Forest chọn một tập con features ngẫu nhiên tại mỗi split?
- **#408** (`Mid-level`) — Gradient Boosting là gì?
- **#409** (`Mid-level`) — Sự khác biệt chính giữa bagging (Random Forest) và boosting (Gradient Boosting) là gì?
- **#410** (`Mid-level`) — Vai trò của tham số learning_rate trong Gradient Boosting là gì?
- **#411** (`Mid-level`) — XGBoost là gì và nó mang lại gì so với Gradient Boosting cổ điển?
- **#412** (`Mid-level`) — Các tham số regularization có sẵn trong XGBoost là gì?
- **#413** (`Mid-level`) — Sự khác biệt giữa XGBoost và LightGBM về chiến lược tăng trưởng cây là gì?
- **#414** (`Mid-level`) — Làm thế nào để tính impurity-based feature importance trong decision tree?
- **#415** (`Mid-level`) — Permutation feature importance là gì và tại sao nó được ưa chuộng trong một số trường hợp?
- **#416** (`Mid-level`) — Tác động của tham số min_samples_split lên decision tree là gì?
- **#417** (`Mid-level`) — Early stopping hoạt động như thế nào trong Gradient Boosting và XGBoost?
- **#418** (`Mid-level`) — Khi nào nên sử dụng Random Forest thay vì Gradient Boosting?
- **#419** (`Mid-level`) — XGBoost xử lý missing values theo mặc định như thế nào?
- **#420** (`Mid-level`) — Nên áp dụng chiến lược nào cho việc hyperparameter tuning của Gradient Boosting hoặc XGBoost?
- **#421** (`Mid-level`) — CatBoost là gì và lợi thế chính của nó so với XGBoost và LightGBM là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #398. Decision tree trong Machine Learning là gì?
**Mức độ:** `Mid-level`

Decision tree là một mô hình Machine Learning thực hiện dự đoán bằng cách chia dữ liệu theo các quy tắc quyết định phân cấp. Mỗi node nội bộ đại diện cho một bài kiểm tra trên một feature, mỗi nhánh đại diện cho kết quả của bài kiểm tra, và mỗi lá đại diện cho dự đoán cuối cùng. Mô hình này trực quan và dễ diễn giải, là lựa chọn tuyệt vời để hiểu các yếu tố ảnh hưởng đến một quyết định.

### #399. Tiêu chí nào được sử dụng mặc định trong scikit-learn để đo chất lượng của một split trong cây phân loại?
**Mức độ:** `Mid-level`

Gini index là tiêu chí mặc định trong scikit-learn cho classification trees. Nó đo lường độ không tinh khiết của một node bằng cách tính xác suất một phần tử bị phân loại sai nếu được phân loại ngẫu nhiên theo phân phối lớp. Gini bằng 0 nghĩa là node tinh khiết (lớp đơn), trong khi Gini cao hơn cho thấy sự đa dạng lớp lớn hơn.

### #400. Sự khác biệt chính giữa Gini index và entropy với tư cách là tiêu chí split là gì?
**Mức độ:** `Mid-level`

Gini index và entropy thường tạo ra các cây rất giống nhau, nhưng Gini hơi nhanh hơn để tính toán vì không cần tính toán logarit. Entropy, dựa trên lý thuyết thông tin, đôi khi có thể tạo ra các split cân bằng hơn một chút. Trong thực tế, việc lựa chọn giữa hai loại hiếm khi có tác động đáng kể đến hiệu suất mô hình.

### #401. Pruning trong ngữ cảnh decision trees là gì?
**Mức độ:** `Mid-level`

Pruning là một kỹ thuật chuẩn hóa giúp giảm kích thước của decision tree để tránh overfitting. Pre-pruning giới hạn sự tăng trưởng của cây trong quá trình huấn luyện (thông qua max_depth, min_samples_split), trong khi post-pruning xây dựng một cây hoàn chỉnh sau đó loại bỏ các nhánh không cải thiện đáng kể việc xác thực. Kỹ thuật này cải thiện khả năng tổng quát hóa của mô hình.

### #402. Siêu tham số nào kiểm soát độ sâu tối đa của decision tree trong scikit-learn?
**Mức độ:** `Mid-level`

Tham số max_depth giới hạn độ sâu tối đa của cây, tức là số cấp tối đa từ gốc đến lá. Giá trị max_depth thấp tạo ra cây đơn giản với rủi ro overfitting thấp hơn nhưng có thể có nhiều bias hơn. Giá trị cao cho phép cây phức tạp hơn có thể nắm bắt các mẫu tốt hơn nhưng có nguy cơ overfit nhiễu dữ liệu.

### #403. Random Forest là gì?
**Mức độ:** `Mid-level`

Random Forest là một phương pháp ensemble kết hợp nhiều decision trees được huấn luyện trên các tập con dữ liệu khác nhau (bagging) và với một tập con ngẫu nhiên của features tại mỗi split. Các dự đoán được tổng hợp bằng biểu quyết đa số (phân loại) hoặc tính trung bình (hồi quy). Phương pháp này giảm phương sai và overfitting so với một cây đơn lẻ trong khi vẫn duy trì khả năng dự đoán tốt.

### #404. Bagging (Bootstrap Aggregating) trong ngữ cảnh Random Forests là gì?
**Mức độ:** `Mid-level`

Bagging bao gồm việc tạo nhiều tập con của dataset gốc bằng cách lấy mẫu có hoàn lại (bootstrap). Mỗi cây được huấn luyện trên một mẫu bootstrap khác nhau, tạo ra sự đa dạng giữa các cây. Các dự đoán từ tất cả các cây sau đó được tổng hợp. Kỹ thuật này giảm phương sai mô hình mà không tăng bias, do đó cải thiện tính bền vững và tổng quát hóa.

### #405. Điểm Out-of-Bag (OOB) trong Random Forest là gì?
**Mức độ:** `Mid-level`

Điểm OOB là một ước tính hiệu suất mô hình sử dụng các mẫu không được chọn trong quá trình bootstrap. Trung bình, khoảng 37% dữ liệu không được sử dụng để huấn luyện mỗi cây. Các mẫu OOB này phục vụ như xác thực nội bộ mà không cần một tập kiểm tra riêng. Điểm OOB cung cấp một ước tính không thiên vị về lỗi tổng quát hóa tương tự như cross-validation.

### #406. Siêu tham số nào kiểm soát số lượng cây trong Random Forest?
**Mức độ:** `Mid-level`

Tham số n_estimators xác định số lượng decision trees trong rừng. Nhiều cây hơn có nghĩa là mô hình ổn định và mạnh mẽ hơn, nhưng thời gian huấn luyện tăng tỷ lệ thuận. Nói chung, tăng n_estimators cải thiện hiệu suất lên đến một plateau, sau đó lợi ích trở nên không đáng kể. Một giá trị điển hình nằm trong khoảng 100 đến 500 cây tùy thuộc vào kích thước dataset.

### #407. Tại sao Random Forest chọn một tập con features ngẫu nhiên tại mỗi split?
**Mức độ:** `Mid-level`

Việc chọn ngẫu nhiên features (được kiểm soát bởi max_features) tại mỗi split tăng tính đa dạng giữa các cây và giảm tương quan giữa chúng. Nếu tất cả các cây sử dụng tất cả features, chúng thường sẽ thực hiện cùng các split trên các features chiếm ưu thế, tạo ra các cây rất giống nhau. Bằng cách giới hạn features có sẵn, các cây khám phá các kết hợp khác nhau, cải thiện việc tổng hợp và giảm phương sai tổng thể.

### #408. Gradient Boosting là gì?
**Mức độ:** `Mid-level`

Gradient Boosting là một kỹ thuật ensemble huấn luyện các cây tuần tự, trong đó mỗi cây mới sửa các lỗi (phần dư) từ mô hình trước đó. Khác với bagging song song hóa các cây, boosting xây dựng chúng từng cái một bằng cách tối ưu hóa hàm mất mát thông qua gradient descent. Phương pháp này rất mạnh mẽ để cải thiện độ chính xác nhưng yêu cầu điều chỉnh cẩn thận để tránh overfitting.

### #409. Sự khác biệt chính giữa bagging (Random Forest) và boosting (Gradient Boosting) là gì?
**Mức độ:** `Mid-level`

Bagging huấn luyện các cây độc lập song song trên các mẫu bootstrap khác nhau và tổng hợp các dự đoán của chúng để giảm phương sai. Boosting huấn luyện các cây tuần tự, với mỗi cây học cách sửa các lỗi trước đó, giúp giảm bias. Bagging mạnh mẽ hơn và có thể song song hóa, trong khi boosting có thể đạt độ chính xác tốt hơn nhưng nhạy cảm hơn với overfitting và nhiễu.

### #410. Vai trò của tham số learning_rate trong Gradient Boosting là gì?
**Mức độ:** `Mid-level`

learning_rate (hoặc shrinkage) kiểm soát đóng góp của mỗi cây vào mô hình cuối cùng bằng cách nhân dự đoán của nó với một hệ số giữa 0 và 1. learning_rate thấp (ví dụ: 0.01-0.1) làm chậm việc học, yêu cầu nhiều cây hơn nhưng giảm overfitting và thường cải thiện tổng quát hóa. learning_rate cao tăng tốc huấn luyện nhưng có nguy cơ hội tụ về tối ưu cục bộ hoặc overfit.

### #411. XGBoost là gì và nó mang lại gì so với Gradient Boosting cổ điển?
**Mức độ:** `Mid-level`

XGBoost (Extreme Gradient Boosting) là một triển khai tối ưu hóa của Gradient Boosting. Nó mang lại regularization L1/L2 tích hợp để giảm overfitting, xử lý hiệu quả các giá trị thiếu, tính toán song song các split, và quản lý bộ nhớ tối ưu. Những tối ưu hóa này làm cho nó nhanh hơn và thường hiệu quả hơn, thiết lập nó như là thuật toán tham chiếu cho nhiều cuộc thi Kaggle.

### #412. Các tham số regularization có sẵn trong XGBoost là gì?
**Mức độ:** `Mid-level`

XGBoost cung cấp một số tham số regularization: alpha (L1 regularization) khuyến khích tính thưa thớt bằng cách phạt số lượng lá, lambda (L2 regularization) phạt trọng số lá cao, gamma (mức giảm loss tối thiểu) yêu cầu mức tăng tối thiểu cho một split, và max_depth giới hạn độ sâu cây. Các tham số kết hợp này cung cấp kiểm soát tinh tế về độ phức tạp của mô hình và overfitting.

### #413. Sự khác biệt giữa XGBoost và LightGBM về chiến lược tăng trưởng cây là gì?
**Mức độ:** `Mid-level`

XGBoost sử dụng tăng trưởng level-wise (theo cấp) theo mặc định, nơi tất cả các nodes ở cùng cấp được mở rộng trước khi chuyển sang cấp tiếp theo. LightGBM sử dụng tăng trưởng leaf-wise (theo lá), nơi lá có mức tăng cao nhất được mở rộng trước. Chiến lược leaf-wise thường nhanh hơn và có thể đạt hiệu suất tốt hơn với ít cây hơn, nhưng dễ overfitting trên các dataset nhỏ.

### #414. Làm thế nào để tính impurity-based feature importance trong decision tree?
**Mức độ:** `Mid-level`

Impurity-based feature importance được tính bằng cách tổng hợp tổng mức giảm độ không tinh khiết (Gini hoặc entropy) do mỗi feature mang lại trên tất cả các split nơi nó được sử dụng, có trọng số là số mẫu đi qua các split đó. Một feature càng thường xuyên và đáng kể giảm độ không tinh khiết, tầm quan trọng của nó càng cao. Phương pháp này nhanh nhưng có thể ưu tiên các features có nhiều giá trị duy nhất (cardinality cao).

### #415. Permutation feature importance là gì và tại sao nó được ưa chuộng trong một số trường hợp?
**Mức độ:** `Mid-level`

Permutation feature importance đo lường tác động của mỗi feature bằng cách xáo trộn ngẫu nhiên các giá trị của nó và quan sát sự xuống cấp hiệu suất mô hình. Khác với importance dựa trên impurity, nó được tính trên tập validation, phản ánh tốt hơn importance thực tế cho dự đoán, và không bị thiên vị đối với các features có cardinality cao. Nó tốn kém về mặt tính toán hơn nhưng cung cấp ước tính đáng tin cậy hơn và độc lập với mô hình.

### #416. Tác động của tham số min_samples_split lên decision tree là gì?
**Mức độ:** `Mid-level`

Tham số min_samples_split xác định số lượng mẫu tối thiểu cần thiết để chia một node nội bộ. Giá trị cao hơn ngăn cây chia các node có ít mẫu, hoạt động như một dạng regularization giúp giảm overfitting. Giá trị thấp cho phép cây sâu hơn và phức tạp hơn có thể nắm bắt các pattern tinh tế hơn nhưng có nguy cơ overfit nhiễu dữ liệu.

### #417. Early stopping hoạt động như thế nào trong Gradient Boosting và XGBoost?
**Mức độ:** `Mid-level`

Early stopping giám sát hiệu suất mô hình trên tập validation trong quá trình huấn luyện. Nếu số liệu validation không cải thiện trong một số lần lặp được chỉ định (early_stopping_rounds), việc huấn luyện dừng lại để tránh overfitting. Mô hình trở về trạng thái tốt nhất được quan sát. Kỹ thuật này tự động tìm số lượng cây tối ưu mà không cần định nghĩa thủ công thông qua n_estimators.

### #418. Khi nào nên sử dụng Random Forest thay vì Gradient Boosting?
**Mức độ:** `Mid-level`

Random Forest được ưa chuộng khi thời gian huấn luyện quan trọng (có thể song song hóa), khi dataset chứa nhiều nhiễu, khi tính bền vững với siêu tham số quan trọng (yêu cầu ít điều chỉnh), hoặc khi cần khả năng diễn giải. Gradient Boosting xuất sắc khi độ chính xác tối đa là mục tiêu chính, khi dataset sạch với ít nhiễu, và khi có thời gian để điều chỉnh siêu tham số.

### #419. XGBoost xử lý missing values theo mặc định như thế nào?
**Mức độ:** `Mid-level`

XGBoost xử lý missing values theo cách tự nhiên bằng cách tự động học hướng tốt nhất (trái hoặc phải) để gửi chúng tại mỗi split. Trong quá trình huấn luyện, thuật toán kiểm tra cả hai hướng cho missing values và chọn hướng giảm thiểu loss. Cách tiếp cận này hiệu quả hơn việc imputation thủ công vì nó thích ứng với mỗi split và có thể nắm bắt các pattern mà sự hiện diện của missing values bản thân nó đã mang tính thông tin.

### #420. Nên áp dụng chiến lược nào cho việc hyperparameter tuning của Gradient Boosting hoặc XGBoost?
**Mức độ:** `Mid-level`

Một chiến lược hiệu quả là bắt đầu với learning_rate tương đối cao (0.1) cùng với early stopping để nhanh chóng tìm số lượng tree phù hợp, sau đó giảm learning_rate và tăng n_estimators theo tỷ lệ. Tiếp theo, tuning các tham số regularization (max_depth, min_child_weight, gamma, lambda, alpha) thông qua GridSearchCV hoặc RandomizedSearchCV. Sử dụng cross-validation để tránh overfitting trên validation set.

### #421. CatBoost là gì và lợi thế chính của nó so với XGBoost và LightGBM là gì?
**Mức độ:** `Mid-level`

CatBoost là một thuật toán Gradient Boosting được phát triển bởi Yandex, xuất sắc trong việc xử lý các feature dạng category. Không giống XGBoost và LightGBM thường yêu cầu encoding trước (one-hot, label encoding), CatBoost sử dụng ordered target encoding tích hợp giúp tránh target leakage. Nó cũng nổi tiếng với khả năng hoạt động tốt out-of-the-box với ít tuning hơn và khả năng chống overfitting.
