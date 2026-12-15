# 29. Python Analytics - Phân tích nâng cao và ML

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#566** (`Senior`) — Sự khác biệt chính giữa các phương thức apply() và map() trên Pandas Series là gì?
- **#567** (`Senior`) — Phương thức Pandas nào nên được sử dụng để tổng hợp dữ liệu với nhiều hàm tổng hợp trên các cột khác nhau cùng lúc?
- **#568** (`Senior`) — Sự khác biệt giữa merge() và join() trong Pandas là gì?
- **#569** (`Senior`) — Làm thế nào để tạo một bảng pivot với pivot_table() chỉ định nhiều hàm tổng hợp?
- **#570** (`Senior`) — Mục đích của transform() trong ngữ cảnh groupby() so với apply() là gì?
- **#571** (`Senior`) — Làm thế nào để tạo biểu đồ scatter plot tương tác với các màu khác nhau theo danh mục trong Plotly Express?
- **#572** (`Senior`) — Lợi thế chính của việc sử dụng Plotly so với Matplotlib cho bảng điều khiển phân tích là gì?
- **#573** (`Senior`) — Trong Scikit-Learn, mục đích của train_test_split() là gì và các tham số thiết yếu của nó là gì?
- **#574** (`Senior`) — Sự khác biệt giữa hồi quy tuyến tính và hồi quy logistic trong Scikit-Learn là gì?
- **#575** (`Senior`) — Làm thế nào để diễn giải hệ số R² (R-squared) của một mô hình hồi quy?
- **#576** (`Senior`) — Thuật toán Scikit-Learn nào nên được sử dụng để phân đoạn khách hàng thành các nhóm đồng nhất mà không có nhãn từ trước?
- **#577** (`Senior`) — Tại sao việc chuẩn hóa các đặc trưng trước khi áp dụng K-Means lại quan trọng?
- **#578** (`Senior`) — Pipeline trong Scikit-Learn là gì và nó giải quyết vấn đề gì?
- **#579** (`Senior`) — Chỉ số nào nên được sử dụng để đánh giá một mô hình phân loại nhị phân với các lớp mất cân bằng?
- **#580** (`Senior`) — Sự khác biệt giữa precision và recall trong ngữ cảnh phân loại là gì?
- **#581** (`Senior`) — Làm thế nào để sử dụng phương pháp elbow để xác định số cụm K-Means tối ưu?
- **#582** (`Senior`) — Data leakage là gì và làm thế nào để tránh nó khi chuẩn bị dữ liệu cho mô hình ML?
- **#583** (`Senior`) — Sự khác biệt giữa Jupyter Notebook và Google Colab cho phân tích dữ liệu là gì?
- **#584** (`Senior`) — Làm thế nào để xử lý các biến phân loại trước khi sử dụng chúng trong một mô hình Scikit-Learn?
- **#585** (`Senior`) — Lợi ích của việc sử dụng cross_val_score() thay vì train_test_split() đơn giản để đánh giá một mô hình là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #566. Sự khác biệt chính giữa các phương thức apply() và map() trên Pandas Series là gì?
**Mức độ:** `Senior`

Phương thức map() được thiết kế để ánh xạ mỗi giá trị trong Series thành giá trị mới bằng cách sử dụng dictionary hoặc hàm, và chỉ hoạt động trên Series. Ngược lại, apply() linh hoạt hơn: nó có thể áp dụng một hàm theo từng phần tử trên Series hoặc theo từng hàng/cột trên DataFrame. Đối với các phép biến đổi giá trị đơn giản trên Series, map() thường nhanh hơn và dễ đọc hơn.

### #567. Phương thức Pandas nào nên được sử dụng để tổng hợp dữ liệu với nhiều hàm tổng hợp trên các cột khác nhau cùng lúc?
**Mức độ:** `Senior`

Phương thức agg() (hoặc aggregate()) cho phép áp dụng các hàm tổng hợp khác nhau cho các cột khác nhau trong một thao tác duy nhất. Nó chấp nhận một dictionary trong đó key là tên cột và value là các hàm cần áp dụng. Cách tiếp cận này hiệu quả và dễ đọc hơn so với việc xâu chuỗi nhiều lệnh gọi groupby với các hàm riêng lẻ.

### #568. Sự khác biệt giữa merge() và join() trong Pandas là gì?
**Mức độ:** `Senior`

merge() là một hàm linh hoạt hơn nối hai DataFrame trên các cột cụ thể bằng cách sử dụng tham số on, left_on/right_on, hoặc các index. join() là một phương thức DataFrame nối trên các index theo mặc định và súc tích hơn cho các phép nối đơn giản dựa trên index. Đối với các phép nối phức tạp trên các cột không phải index, merge() được ưu tiên hơn vì nó cung cấp nhiều quyền kiểm soát hơn đối với các cột nối.

### #569. Làm thế nào để tạo một bảng pivot với pivot_table() chỉ định nhiều hàm tổng hợp?
**Mức độ:** `Senior`

Tham số aggfunc của pivot_table() chấp nhận một danh sách các hàm hoặc một dictionary để áp dụng nhiều phép tổng hợp. Bằng cách truyền một danh sách như aggfunc=['mean', 'sum', 'count'], Pandas tính toán từng phép tổng hợp và tạo MultiIndex trên các cột. Điều này cho phép phân tích cùng một dữ liệu từ nhiều góc độ thống kê trong một bảng duy nhất.

### #570. Mục đích của transform() trong ngữ cảnh groupby() so với apply() là gì?
**Mức độ:** `Senior`

transform() trả về kết quả có cùng kích thước với đầu vào, trong đó mỗi giá trị được thay thế bằng kết quả của hàm được áp dụng cho nhóm tương ứng. Điều này lý tưởng để tính toán các thống kê nhóm (như giá trị trung bình) và phát chúng đến mỗi hàng trong nhóm. Ngược lại, apply() có thể trả về kết quả có kích thước khác và linh hoạt hơn cho các thao tác phức tạp.

### #571. Làm thế nào để tạo biểu đồ scatter plot tương tác với các màu khác nhau theo danh mục trong Plotly Express?
**Mức độ:** `Senior`

Plotly Express sử dụng tham số color để tự động gán các màu khác nhau cho mỗi giá trị duy nhất trong một cột phân loại. Bằng cách truyền tên cột phân loại vào color, Plotly tạo chú giải tương tác và áp dụng một bảng màu riêng biệt. Đây là một cách tiếp cận khai báo giúp đơn giản hóa đáng kể việc tạo các trực quan hóa tương tác.

### #572. Lợi thế chính của việc sử dụng Plotly so với Matplotlib cho bảng điều khiển phân tích là gì?
**Mức độ:** `Senior`

Plotly tạo biểu đồ tương tác theo mặc định với zoom, pan, tooltip hover và lựa chọn, mà không cần mã bổ sung. Tính tương tác này là nguyên bản và hoạt động trong các notebook Jupyter, ứng dụng web và xuất HTML. Matplotlib tạo ra hình ảnh tĩnh theo mặc định và yêu cầu các tiện ích mở rộng như mpl_interactions để có tính tương tác, ít được tích hợp hơn.

### #573. Trong Scikit-Learn, mục đích của train_test_split() là gì và các tham số thiết yếu của nó là gì?
**Mức độ:** `Senior`

train_test_split() chia dữ liệu thành các tập huấn luyện và kiểm tra để đánh giá hiệu suất của mô hình trên dữ liệu chưa thấy. Tham số test_size định nghĩa tỷ lệ dữ liệu cho kiểm tra (thường là 0.2-0.3). random_state đảm bảo khả năng tái tạo bằng cách cố định hạt giống ngẫu nhiên. stratify cho phép bảo toàn tỷ lệ lớp trong cả hai tập cho các bài toán phân loại.

### #574. Sự khác biệt giữa hồi quy tuyến tính và hồi quy logistic trong Scikit-Learn là gì?
**Mức độ:** `Senior`

Hồi quy tuyến tính (LinearRegression) dự đoán một giá trị liên tục bằng cách mô hình hóa một mối quan hệ tuyến tính giữa các biến. Hồi quy logistic (LogisticRegression) là một mô hình phân loại dự đoán xác suất thuộc về một lớp, bất chấp tên gọi gây nhầm lẫn của nó. Nó sử dụng một hàm sigmoid để biến đổi đầu ra thành xác suất giữa 0 và 1.

### #575. Làm thế nào để diễn giải hệ số R² (R-squared) của một mô hình hồi quy?
**Mức độ:** `Senior`

R² đại diện cho tỷ lệ phương sai của biến mục tiêu được giải thích bởi mô hình. R² là 0.85 nghĩa là mô hình giải thích 85% biến động của dữ liệu. R² là 1 cho thấy sự phù hợp hoàn hảo, trong khi 0 nghĩa là mô hình không giải thích nhiều hơn giá trị trung bình. Lưu ý: R² cao không đảm bảo mô hình tốt, vì có thể có overfitting.

### #576. Thuật toán Scikit-Learn nào nên được sử dụng để phân đoạn khách hàng thành các nhóm đồng nhất mà không có nhãn từ trước?
**Mức độ:** `Senior`

K-Means là thuật toán phân cụm không giám sát phổ biến nhất để phân đoạn dữ liệu mà không có nhãn. Nó phân chia dữ liệu thành K cụm bằng cách giảm thiểu khoảng cách trong cụm. Đối với phân đoạn khách hàng, nó thường được sử dụng sau phân tích RFM (Recency, Frequency, Monetary) để xác định các hồ sơ điển hình. Số lượng cụm K được xác định thông qua phương pháp elbow hoặc silhouette score.

### #577. Tại sao việc chuẩn hóa các đặc trưng trước khi áp dụng K-Means lại quan trọng?
**Mức độ:** `Senior`

K-Means sử dụng khoảng cách Euclidean để gán các điểm vào các cụm. Không có chuẩn hóa, các đặc trưng có giá trị lớn (như doanh thu tính bằng nghìn) sẽ thống trị tính toán khoảng cách so với các đặc trưng có giá trị nhỏ (như số lượng mua hàng). StandardScaler hoặc MinMaxScaler của Scikit-Learn cho phép đưa tất cả các đặc trưng về cùng một thang đo, đảm bảo mỗi đặc trưng đóng góp đồng đều.

### #578. Pipeline trong Scikit-Learn là gì và nó giải quyết vấn đề gì?
**Mức độ:** `Senior`

Pipeline xâu chuỗi các bước tiền xử lý và mô hình hóa vào một đối tượng duy nhất. Nó đảm bảo rằng các phép biến đổi (chuẩn hóa, mã hóa) được áp dụng nhất quán giữa huấn luyện và dự đoán, tránh data leakage. Không có pipeline, thường quên áp dụng cùng các phép biến đổi cho dữ liệu kiểm tra hoặc tính toán các thống kê chuẩn hóa trên toàn bộ dataset thay vì chỉ trên dữ liệu huấn luyện.

### #579. Chỉ số nào nên được sử dụng để đánh giá một mô hình phân loại nhị phân với các lớp mất cân bằng?
**Mức độ:** `Senior`

Accuracy gây hiểu lầm với các lớp mất cân bằng: một mô hình luôn dự đoán lớp đa số sẽ có accuracy cao nhưng vô dụng. F1-score kết hợp precision và recall thành một chỉ số điều hòa duy nhất, làm cho nó phù hợp với dữ liệu mất cân bằng. Confusion matrix và AUC-ROC cũng là các công cụ bổ sung quan trọng để đánh giá hiệu suất trên mỗi lớp.

### #580. Sự khác biệt giữa precision và recall trong ngữ cảnh phân loại là gì?
**Mức độ:** `Senior`

Precision đo lường tỷ lệ các dự đoán dương tính đúng (TP / (TP + FP)), trong khi recall đo lường tỷ lệ các dương tính thật được phát hiện (TP / (TP + FN)). Trong phát hiện gian lận, recall cao được ưu tiên để không bỏ sót gian lận nào. Trong khuyến nghị sản phẩm, precision cao được ưu tiên để tránh các đề xuất không liên quan. Sự lựa chọn phụ thuộc vào chi phí tương đối của false positive và false negative.

### #581. Làm thế nào để sử dụng phương pháp elbow để xác định số cụm K-Means tối ưu?
**Mức độ:** `Senior`

Phương pháp elbow bao gồm việc chạy K-Means cho các giá trị K khác nhau (ví dụ: 2 đến 10) và vẽ inertia (tổng các khoảng cách bình phương trong cụm) theo K. Elbow trên biểu đồ, nơi inertia bắt đầu giảm ít nhanh hơn, chỉ ra số cụm tối ưu. Thuộc tính inertia_ của KMeans cung cấp giá trị này. Đây là một heuristic trực quan nên được bổ sung bởi silhouette score để có quyết định mạnh mẽ hơn.

### #582. Data leakage là gì và làm thế nào để tránh nó khi chuẩn bị dữ liệu cho mô hình ML?
**Mức độ:** `Senior`

Data leakage xảy ra khi thông tin từ tập kiểm tra làm ô nhiễm việc huấn luyện, làm sai lệch đánh giá hiệu suất. Ví dụ phổ biến: chuẩn hóa dữ liệu trước khi chia train/test (các thống kê bao gồm dữ liệu kiểm tra), sử dụng các đặc trưng không có sẵn trong sản xuất (như kết quả của một giao dịch để dự đoán liệu nó có xảy ra hay không). Pipeline Scikit-Learn giải quyết điều này bằng cách chỉ áp dụng các phép biến đổi trên tập huấn luyện.

### #583. Sự khác biệt giữa Jupyter Notebook và Google Colab cho phân tích dữ liệu là gì?
**Mức độ:** `Senior`

Jupyter Notebook chạy cục bộ và yêu cầu cài đặt Python và các thư viện trên máy. Google Colab là dịch vụ đám mây dựa trên Jupyter cung cấp môi trường được cấu hình sẵn với GPU miễn phí, lưu trữ Google Drive tích hợp và cộng tác thời gian thực. Colab lý tưởng cho việc tạo nguyên mẫu nhanh và ML cần GPU, trong khi Jupyter cục bộ cung cấp nhiều quyền kiểm soát hơn đối với môi trường và dữ liệu nhạy cảm.

### #584. Làm thế nào để xử lý các biến phân loại trước khi sử dụng chúng trong một mô hình Scikit-Learn?
**Mức độ:** `Senior`

Scikit-Learn không thể trực tiếp xử lý các biến phân loại văn bản. OneHotEncoder tạo các cột nhị phân cho mỗi danh mục (lý tưởng cho các biến không có thứ tự như màu sắc). LabelEncoder mã hóa thành số nguyên (được sử dụng cho các biến thứ tự hoặc cây quyết định). OrdinalEncoder là một lựa chọn thay thế cho các biến có thứ tự tự nhiên. Sự lựa chọn phụ thuộc vào loại biến và thuật toán được sử dụng.

### #585. Lợi ích của việc sử dụng cross_val_score() thay vì train_test_split() đơn giản để đánh giá một mô hình là gì?
**Mức độ:** `Senior`

cross_val_score() thực hiện xác thực chéo bằng cách chia dữ liệu thành K fold, huấn luyện mô hình K lần trên K-1 fold và kiểm tra trên fold còn lại. Điều này cho ước tính mạnh mẽ hơn và ít nhạy cảm hơn với tính ngẫu nhiên của split đơn của train_test_split(). Trung bình và độ lệch chuẩn của K điểm số cho phép đánh giá cả hiệu suất và sự ổn định của mô hình. Nó đặc biệt hữu ích với các tập dữ liệu nhỏ.
