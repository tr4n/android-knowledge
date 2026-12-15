# 19. ML Có Giám Sát: Phân Loại

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#374** (`Mid-level`) — Mục tiêu chính của thuật toán phân loại có giám sát là gì?
- **#375** (`Mid-level`) — Hồi quy logistic sử dụng hàm toán học nào để chuyển đổi các dự đoán thành xác suất?
- **#376** (`Mid-level`) — Các hệ số trong mô hình hồi quy logistic đại diện cho điều gì?
- **#377** (`Mid-level`) — Thuật toán K-Nearest Neighbors (KNN) hoạt động như thế nào cho phân loại?
- **#378** (`Mid-level`) — Tác động của việc chọn giá trị k trong thuật toán KNN là gì?
- **#379** (`Mid-level`) — Tại sao việc chuẩn hóa features trước khi sử dụng KNN lại quan trọng?
- **#380** (`Mid-level`) — Mục tiêu của Support Vector Machine (SVM) cho phân loại là gì?
- **#381** (`Mid-level`) — Mục đích của kernel trick trong SVM là gì?
- **#382** (`Mid-level`) — Accuracy đo lường điều gì trong phân loại?
- **#383** (`Mid-level`) — Precision đo lường điều gì trong phân loại nhị phân?
- **#384** (`Mid-level`) — Recall (độ nhạy) đo lường điều gì trong phân loại nhị phân?
- **#385** (`Mid-level`) — Tại sao sử dụng F1-score thay vì chỉ dùng accuracy?
- **#386** (`Mid-level`) — Ma trận nhầm lẫn đại diện cho điều gì trong phân loại nhị phân?
- **#387** (`Mid-level`) — Đường cong ROC (Receiver Operating Characteristic) đại diện cho điều gì?
- **#388** (`Mid-level`) — AUC-ROC bằng 0.5 và 1.0 có nghĩa là gì?
- **#389** (`Mid-level`) — Cách chọn ngưỡng quyết định tối ưu trong phân loại nhị phân?
- **#390** (`Mid-level`) — Tác động của việc tăng ngưỡng phân loại từ 0.5 lên 0.7 là gì?
- **#391** (`Mid-level`) — Cách xử lý bài toán phân loại đa lớp với các thuật toán nhị phân?
- **#392** (`Mid-level`) — Hàm mất mát nào được sử dụng để huấn luyện hồi quy logistic?
- **#393** (`Mid-level`) — Loại khoảng cách nào thường được sử dụng mặc định trong thuật toán KNN?
- **#394** (`Mid-level`) — Lợi thế chính của hồi quy logistic so với các mô hình phức tạp hơn là gì?
- **#395** (`Mid-level`) — Tham số C kiểm soát điều gì trong SVM?
- **#396** (`Mid-level`) — Tại sao accuracy có thể gây hiểu lầm trên một dataset mất cân bằng?
- **#397** (`Mid-level`) — Sự khác biệt giữa false positive (FP) và false negative (FN) là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #374. Mục tiêu chính của thuật toán phân loại có giám sát là gì?
**Mức độ:** `Mid-level`

Phân loại có giám sát nhằm dự đoán một danh mục hoặc lớp (biến rời rạc) từ các features đầu vào, bằng cách học từ dữ liệu được gắn nhãn. Khác với hồi quy dự đoán các giá trị liên tục, phân loại gán mỗi quan sát vào một lớp được định nghĩa trước (nhị phân hoặc đa lớp).

### #375. Hồi quy logistic sử dụng hàm toán học nào để chuyển đổi các dự đoán thành xác suất?
**Mức độ:** `Mid-level`

Hàm sigmoid (hoặc logistic) chuyển đổi bất kỳ giá trị thực nào thành xác suất từ 0 đến 1. Nó được định nghĩa là sigma(z) = 1/(1+e^(-z)). Hàm này cho phép diễn giải đầu ra như xác suất thuộc về lớp dương.

### #376. Các hệ số trong mô hình hồi quy logistic đại diện cho điều gì?
**Mức độ:** `Mid-level`

Các hệ số hồi quy logistic đại diện cho sự thay đổi của log-odds cho mỗi đơn vị thay đổi của feature tương ứng. Hệ số dương làm tăng xác suất của lớp dương, trong khi hệ số âm làm giảm. Lũy thừa của hệ số cho odds ratio.

### #377. Thuật toán K-Nearest Neighbors (KNN) hoạt động như thế nào cho phân loại?
**Mức độ:** `Mid-level`

KNN là một thuật toán phi tham số phân loại quan sát mới dựa trên lớp đa số trong k láng giềng gần nhất trong không gian feature. Nó không xây dựng mô hình rõ ràng mà lưu trữ tất cả dữ liệu huấn luyện và tính toán khoảng cách tại thời điểm dự đoán (lazy learning).

### #378. Tác động của việc chọn giá trị k trong thuật toán KNN là gì?
**Mức độ:** `Mid-level`

k quá nhỏ (ví dụ: k=1) làm cho mô hình nhạy cảm với nhiễu và gây overfitting, trong khi k quá lớn làm mịn quá mức ranh giới quyết định và có thể gây underfitting. Lựa chọn k tối ưu phụ thuộc vào dữ liệu và thường được xác định thông qua cross-validation.

### #379. Tại sao việc chuẩn hóa features trước khi sử dụng KNN lại quan trọng?
**Mức độ:** `Mid-level`

KNN sử dụng các thước đo khoảng cách (Euclidean, Manhattan) để tìm láng giềng. Nếu các features có thang đo khác nhau, những features có giá trị lớn sẽ chi phối phép tính khoảng cách. Chuẩn hóa (StandardScaler, MinMaxScaler) đưa tất cả các features về thang đo so sánh được.

### #380. Mục tiêu của Support Vector Machine (SVM) cho phân loại là gì?
**Mức độ:** `Mid-level`

SVM tìm kiếm siêu phẳng phân tách các lớp với biên lớn nhất. Biên là khoảng cách giữa siêu phẳng và các điểm gần nhất từ mỗi lớp (các support vectors). Tối đa hóa biên này cải thiện khả năng tổng quát hóa của mô hình trên dữ liệu mới.

### #381. Mục đích của kernel trick trong SVM là gì?
**Mức độ:** `Mid-level`

Kernel trick cho phép chiếu ngầm dữ liệu vào không gian có chiều cao hơn, nơi chúng trở nên có thể phân tách tuyến tính, mà không cần tính toán rõ ràng phép biến đổi này. Các kernel phổ biến bao gồm RBF (Gaussian), polynomial và sigmoid.

### #382. Accuracy đo lường điều gì trong phân loại?
**Mức độ:** `Mid-level`

Accuracy đo tỷ lệ dự đoán đúng trên tổng số dự đoán. Nó được tính là (TP + TN) / (TP + TN + FP + FN). Mặc dù trực quan, accuracy có thể gây hiểu lầm trên dữ liệu mất cân bằng nơi mô hình luôn dự đoán lớp đa số sẽ có accuracy cao.

### #383. Precision đo lường điều gì trong phân loại nhị phân?
**Mức độ:** `Mid-level`

Precision đo tỷ lệ true positive trong tất cả các dự đoán dương: TP / (TP + FP). Precision cao có nghĩa là ít false positive. Nó rất quan trọng khi chi phí của false positive cao (ví dụ: spam bị phát hiện sai, chẩn đoán y tế sai).

### #384. Recall (độ nhạy) đo lường điều gì trong phân loại nhị phân?
**Mức độ:** `Mid-level`

Recall đo tỷ lệ true positive trong tất cả các trường hợp thực sự dương: TP / (TP + FN). Recall cao có nghĩa là ít false negative. Nó rất quan trọng khi việc bỏ lỡ một trường hợp dương là tốn kém (ví dụ: phát hiện gian lận, chẩn đoán ung thư).

### #385. Tại sao sử dụng F1-score thay vì chỉ dùng accuracy?
**Mức độ:** `Mid-level`

F1-score là trung bình điều hòa của precision và recall: 2 * (precision * recall) / (precision + recall). Nó cân bằng hai chỉ số này và đặc biệt hữu ích trên dữ liệu mất cân bằng nơi accuracy có thể gây hiểu lầm. Một F1-score tốt cần cả precision tốt và recall tốt.

### #386. Ma trận nhầm lẫn đại diện cho điều gì trong phân loại nhị phân?
**Mức độ:** `Mid-level`

Ma trận nhầm lẫn là bảng 2x2 tóm tắt các dự đoán: true positive (TP), true negative (TN), false positive (FP) và false negative (FN). Nó cho phép trực quan hóa các loại lỗi của mô hình và tính toán tất cả các chỉ số phân loại (accuracy, precision, recall, F1).

### #387. Đường cong ROC (Receiver Operating Characteristic) đại diện cho điều gì?
**Mức độ:** `Mid-level`

Đường cong ROC vẽ true positive rate (recall/độ nhạy) so với false positive rate (1 - độ đặc hiệu) cho các ngưỡng phân loại khác nhau. Nó trực quan hóa sự đánh đổi giữa việc phát hiện các trường hợp dương và tránh false positive ở các ngưỡng quyết định khác nhau.

### #388. AUC-ROC bằng 0.5 và 1.0 có nghĩa là gì?
**Mức độ:** `Mid-level`

AUC (Area Under the Curve) đo diện tích dưới đường cong ROC. AUC bằng 0.5 tương ứng với bộ phân loại ngẫu nhiên (tương đương với tung đồng xu). AUC bằng 1.0 đại diện cho bộ phân loại hoàn hảo phân tách các lớp một cách hoàn hảo. Trong thực tế, mô hình tốt có AUC trên 0.7-0.8.

### #389. Cách chọn ngưỡng quyết định tối ưu trong phân loại nhị phân?
**Mức độ:** `Mid-level`

Ngưỡng mặc định 0.5 không phải lúc nào cũng tối ưu. Lựa chọn phụ thuộc vào bối cảnh kinh doanh và chi phí tương đối của false positive so với false negative. Có thể sử dụng đường cong ROC, đường cong precision-recall, hoặc tối ưu hóa trực tiếp một chỉ số như F1-score theo nhu cầu của trường hợp sử dụng.

### #390. Tác động của việc tăng ngưỡng phân loại từ 0.5 lên 0.7 là gì?
**Mức độ:** `Mid-level`

Tăng ngưỡng làm cho mô hình nghiêm ngặt hơn trong việc dự đoán lớp dương. Điều này tăng precision (ít false positive hơn) nhưng giảm recall (nhiều false negative hơn). Nó hữu ích khi muốn rất chắc chắn trước khi dự đoán dương, chẳng hạn như trong chẩn đoán y tế.

### #391. Cách xử lý bài toán phân loại đa lớp với các thuật toán nhị phân?
**Mức độ:** `Mid-level`

Có hai chiến lược chính: One-vs-Rest (OvR) huấn luyện một bộ phân loại cho mỗi lớp (lớp so với tất cả các lớp khác), trong khi One-vs-One (OvO) huấn luyện một bộ phân loại cho mỗi cặp lớp. OvR hiệu quả hơn trong huấn luyện, OvO có thể chính xác hơn cho một số thuật toán như SVM.

### #392. Hàm mất mát nào được sử dụng để huấn luyện hồi quy logistic?
**Mức độ:** `Mid-level`

Hồi quy logistic sử dụng log-loss (hoặc binary cross-entropy) làm hàm mất mát. Nó phạt nặng các dự đoán tự tin nhưng sai. Khác với MSE được dùng trong hồi quy, log-loss lồi cho bài toán này và đảm bảo hội tụ về tối ưu toàn cục.

### #393. Loại khoảng cách nào thường được sử dụng mặc định trong thuật toán KNN?
**Mức độ:** `Mid-level`

Khoảng cách Euclidean được sử dụng phổ biến nhất theo mặc định trong KNN. Nó tính căn bậc hai của tổng bình phương các sai khác giữa các tọa độ. Có các khoảng cách khác: Manhattan (tổng giá trị tuyệt đối), Minkowski (tổng quát hóa), hoặc cosine cho dữ liệu văn bản.

### #394. Lợi thế chính của hồi quy logistic so với các mô hình phức tạp hơn là gì?
**Mức độ:** `Mid-level`

Hồi quy logistic có khả năng diễn giải cao: các hệ số trực tiếp chỉ ra tác động của mỗi feature đến xác suất của lớp dương. Nó nhanh để huấn luyện, ít bị overfitting hơn, và là một baseline xuất sắc trước khi thử các mô hình phức tạp hơn.

### #395. Tham số C kiểm soát điều gì trong SVM?
**Mức độ:** `Mid-level`

Tham số C kiểm soát sự đánh đổi giữa việc có biên rộng và giảm thiểu lỗi phân loại (chính quy hóa). C nhỏ ưu tiên biên lớn với nhiều lỗi được dung thứ hơn, trong khi C lớn cố gắng phân loại đúng tất cả các điểm, có nguy cơ overfitting.

### #396. Tại sao accuracy có thể gây hiểu lầm trên một dataset mất cân bằng?
**Mức độ:** `Mid-level`

Trên một dataset có 95% lớp âm, một mô hình luôn dự đoán âm sẽ đạt 95% accuracy mà không học được gì. Trong trường hợp này, các chỉ số như precision, recall, F1-score hoặc AUC-ROC mang nhiều thông tin hơn vì chúng đánh giá hiệu suất trên lớp thiểu số quan tâm.

### #397. Sự khác biệt giữa false positive (FP) và false negative (FN) là gì?
**Mức độ:** `Mid-level`

False positive là một trường hợp âm bị dự đoán nhầm là dương (ví dụ: email bình thường được phân loại là spam). False negative là một trường hợp dương bị dự đoán nhầm là âm (ví dụ: spam không bị phát hiện). Chi phí của mỗi loại lỗi phụ thuộc vào bối cảnh kinh doanh và hướng dẫn việc chọn ngưỡng.
