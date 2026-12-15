# 18. ML Có Giám Sát: Hồi Quy

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#350** (`Mid-level`) — Mục tiêu chính của hồi quy tuyến tính là gì?
- **#351** (`Mid-level`) — Trong hồi quy tuyến tính đơn, hệ số beta (β₁) đại diện cho điều gì?
- **#352** (`Mid-level`) — Phương pháp nào được sử dụng để tìm các hệ số tối ưu trong hồi quy tuyến tính?
- **#353** (`Mid-level`) — Hệ số xác định R² đo lường điều gì trong hồi quy?
- **#354** (`Mid-level`) — Sự khác biệt giữa MSE (Mean Squared Error) và RMSE (Root Mean Squared Error) là gì?
- **#355** (`Mid-level`) — Khi nào nên sử dụng MAE (Mean Absolute Error) thay vì MSE?
- **#356** (`Mid-level`) — Overfitting trong hồi quy là gì và làm thế nào để phát hiện nó?
- **#357** (`Mid-level`) — Nguyên tắc của regularization trong hồi quy là gì?
- **#358** (`Mid-level`) — Sự khác biệt giữa regularization L1 (Lasso) và L2 (Ridge) là gì?
- **#359** (`Mid-level`) — Khi nào nên ưu tiên Ridge Regression hơn hồi quy tuyến tính tiêu chuẩn?
- **#360** (`Mid-level`) — Ưu điểm chính của Lasso cho việc chọn lọc feature là gì?
- **#361** (`Mid-level`) — ElasticNet là gì và khi nào nên sử dụng nó?
- **#362** (`Mid-level`) — Làm thế nào để chọn giá trị tối ưu cho tham số regularization alpha?
- **#363** (`Mid-level`) — Tại sao việc chuẩn hóa feature trước khi áp dụng regularization lại quan trọng?
- **#364** (`Mid-level`) — Bias-variance tradeoff trong hồi quy là gì?
- **#365** (`Mid-level`) — Regularization ảnh hưởng đến bias-variance tradeoff như thế nào?
- **#366** (`Mid-level`) — Hạn chế chính của R² như một chỉ số đánh giá là gì?
- **#367** (`Mid-level`) — R² điều chỉnh là gì và khi nào nên sử dụng nó?
- **#368** (`Mid-level`) — Giả định cơ bản nào của hồi quy tuyến tính liên quan đến phần dư?
- **#369** (`Mid-level`) — Làm thế nào để diễn giải hệ số âm trong hồi quy tuyến tính đa biến?
- **#370** (`Mid-level`) — Đa cộng tuyến gây ra vấn đề gì khi diễn giải các hệ số?
- **#371** (`Mid-level`) — Cách tiếp cận nào khi hồi quy tuyến tính hoạt động kém do các mối quan hệ phi tuyến?
- **#372** (`Mid-level`) — Trong Scikit-learn, có sự khác biệt gì giữa tham số alpha của Ridge và của Lasso?
- **#373** (`Mid-level`) — Làm thế nào để đánh giá mô hình hồi quy có tổng quát hóa tốt trên dữ liệu mới hay không?

---

## Câu hỏi & Câu trả lời nhanh

### #350. Mục tiêu chính của hồi quy tuyến tính là gì?
**Mức độ:** `Mid-level`

Hồi quy tuyến tính nhằm mô hình hóa mối quan hệ giữa biến phụ thuộc (mục tiêu) và một hoặc nhiều biến độc lập (features) bằng cách tìm đường thẳng giúp tối thiểu hóa tổng bình phương sai số. Kỹ thuật này cho phép dự đoán các giá trị liên tục và là nền tảng cho nhiều thuật toán phức tạp hơn.

### #351. Trong hồi quy tuyến tính đơn, hệ số beta (β₁) đại diện cho điều gì?
**Mức độ:** `Mid-level`

Hệ số β₁ đại diện cho độ dốc của đường hồi quy, cho biết biến mục tiêu thay đổi bao nhiêu khi biến độc lập tăng một đơn vị. β₁ dương có nghĩa là mối quan hệ thuận, trong khi β₁ âm cho thấy mối quan hệ nghịch giữa các biến.

### #352. Phương pháp nào được sử dụng để tìm các hệ số tối ưu trong hồi quy tuyến tính?
**Mức độ:** `Mid-level`

Phương pháp bình phương tối thiểu thông thường (OLS) tối thiểu hóa tổng bình phương phần dư, tức là sự khác biệt giữa giá trị quan sát và giá trị dự đoán. Cách tiếp cận này cung cấp lời giải giải tích dạng đóng và là phương pháp tiêu chuẩn để ước lượng các tham số hồi quy tuyến tính.

### #353. Hệ số xác định R² đo lường điều gì trong hồi quy?
**Mức độ:** `Mid-level`

R² đo lường tỷ lệ phương sai của biến mục tiêu được giải thích bởi mô hình. Giá trị 1 nghĩa là mô hình giải thích hoàn hảo tất cả phương sai, trong khi 0 cho biết mô hình không giải thích được gì hơn giá trị trung bình. R² cho phép dễ dàng so sánh chất lượng của các mô hình khác nhau.

### #354. Sự khác biệt giữa MSE (Mean Squared Error) và RMSE (Root Mean Squared Error) là gì?
**Mức độ:** `Mid-level`

RMSE là căn bậc hai của MSE, đưa nó trở lại cùng đơn vị với biến mục tiêu. MSE phạt nặng các sai số lớn do bình phương, nhưng đơn vị của nó là bình phương. RMSE dễ diễn giải hơn vì nó trực tiếp cho biết sai số trung bình theo đơn vị của mục tiêu.

### #355. Khi nào nên sử dụng MAE (Mean Absolute Error) thay vì MSE?
**Mức độ:** `Mid-level`

MAE được ưa chuộng khi cần một thước đo bền vững với outlier, vì nó không phạt chúng theo bình phương như MSE. MAE xử lý tất cả các sai số một cách tuyến tính, làm cho nó phù hợp hơn với các phân phối có giá trị cực đoan hoặc khi muốn diễn giải sai số trung bình một cách dễ dàng.

### #356. Overfitting trong hồi quy là gì và làm thế nào để phát hiện nó?
**Mức độ:** `Mid-level`

Overfitting xảy ra khi mô hình học dữ liệu huấn luyện quá tốt, bao gồm cả nhiễu, và không thể tổng quát hóa sang dữ liệu mới. Nó được phát hiện bằng cách so sánh hiệu suất trên tập train và test: khoảng cách lớn cho thấy overfitting. Cross-validation cũng giúp xác định nó.

### #357. Nguyên tắc của regularization trong hồi quy là gì?
**Mức độ:** `Mid-level`

Regularization thêm một số hạng phạt vào hàm chi phí để giảm độ lớn của hệ số, điều này hạn chế độ phức tạp của mô hình. Điều này ngăn ngừa overfitting bằng cách ngăn các hệ số nhận giá trị quá cao. Các kỹ thuật phổ biến bao gồm L1 (Lasso), L2 (Ridge) và ElasticNet.

### #358. Sự khác biệt giữa regularization L1 (Lasso) và L2 (Ridge) là gì?
**Mức độ:** `Mid-level`

L1 (Lasso) sử dụng tổng giá trị tuyệt đối của các hệ số và có thể giảm chúng chính xác về 0, do đó thực hiện chọn lọc feature. L2 (Ridge) sử dụng tổng bình phương và giảm các hệ số mà không loại bỏ hoàn toàn. Lasso được ưa chuộng khi nghi ngờ một số feature không liên quan.

### #359. Khi nào nên ưu tiên Ridge Regression hơn hồi quy tuyến tính tiêu chuẩn?
**Mức độ:** `Mid-level`

Ridge được ưa chuộng khi có đa cộng tuyến giữa các feature hoặc có nguy cơ overfitting. Hình phạt L2 ổn định các hệ số bằng cách ngăn chúng trở nên quá lớn. Ridge cũng hữu ích khi số lượng feature gần bằng hoặc lớn hơn số lượng quan sát.

### #360. Ưu điểm chính của Lasso cho việc chọn lọc feature là gì?
**Mức độ:** `Mid-level`

Lasso có thể giảm một số hệ số chính xác về 0 nhờ hình phạt L1, do đó tự động loại bỏ các feature không liên quan. Điều này tạo ra một mô hình dễ diễn giải hơn và có thể cải thiện hiệu suất bằng cách loại bỏ nhiễu. Tính chất thưa thớt này là duy nhất đối với regularization L1.

### #361. ElasticNet là gì và khi nào nên sử dụng nó?
**Mức độ:** `Mid-level`

ElasticNet kết hợp các hình phạt L1 và L2, đem lại sự thỏa hiệp giữa Lasso và Ridge. Nó đặc biệt hữu ích khi có các nhóm feature tương quan: Lasso có xu hướng chỉ chọn một, trong khi ElasticNet có thể giữ chúng cùng nhau. Tỷ lệ L1/L2 được điều khiển bằng một siêu tham số.

### #362. Làm thế nào để chọn giá trị tối ưu cho tham số regularization alpha?
**Mức độ:** `Mid-level`

Cross-validation là phương pháp tiêu chuẩn để chọn alpha. Các giá trị khác nhau được kiểm tra trên nhiều fold và giá trị cho hiệu suất trung bình tốt nhất được chọn. Scikit-learn cung cấp RidgeCV, LassoCV và ElasticNetCV tự động hóa quá trình tìm kiếm này thông qua cross-validation.

### #363. Tại sao việc chuẩn hóa feature trước khi áp dụng regularization lại quan trọng?
**Mức độ:** `Mid-level`

Regularization phạt các hệ số đồng đều, vì vậy các feature có thang đo lớn sẽ có hệ số nhỏ hơn và bị phạt ít hơn. Chuẩn hóa đặt tất cả các feature trên cùng một thang đo, đảm bảo hình phạt được áp dụng công bằng cho tất cả các feature bất kể độ lớn ban đầu của chúng.

### #364. Bias-variance tradeoff trong hồi quy là gì?
**Mức độ:** `Mid-level`

Bias đại diện cho lỗi do các giả định đơn giản hóa trong mô hình, trong khi variance đo lường độ nhạy với các biến động trong dữ liệu huấn luyện. Một mô hình quá đơn giản có bias cao, một mô hình quá phức tạp có variance cao. Mục tiêu là tìm sự cân bằng phù hợp để tối thiểu hóa lỗi tổng thể.

### #365. Regularization ảnh hưởng đến bias-variance tradeoff như thế nào?
**Mức độ:** `Mid-level`

Regularization tăng nhẹ bias bằng cách hạn chế các hệ số, nhưng giảm đáng kể variance bằng cách ngăn mô hình overfit dữ liệu huấn luyện. Alpha cao tăng bias nhưng giảm variance. Mục tiêu là tìm alpha tối thiểu hóa lỗi tổng thể.

### #366. Hạn chế chính của R² như một chỉ số đánh giá là gì?
**Mức độ:** `Mid-level`

R² luôn tăng hoặc giữ nguyên khi thêm feature, ngay cả những feature không liên quan. Nó không phạt độ phức tạp của mô hình, có thể che giấu overfitting. R² điều chỉnh sửa vấn đề này bằng cách tính đến số lượng feature, phạt việc thêm các biến vô dụng.

### #367. R² điều chỉnh là gì và khi nào nên sử dụng nó?
**Mức độ:** `Mid-level`

R² điều chỉnh phạt việc thêm feature không cải thiện đáng kể mô hình. Không giống R² thông thường, nó có thể giảm nếu feature được thêm không cung cấp đủ giá trị dự đoán. Nó được ưa chuộng để so sánh các mô hình với số lượng feature khác nhau.

### #368. Giả định cơ bản nào của hồi quy tuyến tính liên quan đến phần dư?
**Mức độ:** `Mid-level`

Phần dư phải độc lập, phân phối chuẩn với trung bình bằng 0 và có phương sai không đổi (homoscedasticity). Nếu các giả định này bị vi phạm, các ước lượng hệ số có thể bị thiên vị và khoảng tin cậy không chính xác. Phân tích phần dư cho phép kiểm tra các giả định này.

### #369. Làm thế nào để diễn giải hệ số âm trong hồi quy tuyến tính đa biến?
**Mức độ:** `Mid-level`

Hệ số âm chỉ ra rằng việc tăng feature đó liên quan đến việc giảm biến mục tiêu, với tất cả các feature khác bằng nhau. Độ lớn của hệ số chỉ ra cường độ của mối quan hệ âm này. Cách diễn giải này giả định các biến khác được giữ không đổi.

### #370. Đa cộng tuyến gây ra vấn đề gì khi diễn giải các hệ số?
**Mức độ:** `Mid-level`

Khi các feature có tương quan cao, các hệ số trở nên không ổn định và khó diễn giải riêng lẻ. Những biến động nhỏ trong dữ liệu có thể gây ra những thay đổi lớn trong các hệ số. VIF (Variance Inflation Factor) giúp phát hiện đa cộng tuyến trong mô hình.

### #371. Cách tiếp cận nào khi hồi quy tuyến tính hoạt động kém do các mối quan hệ phi tuyến?
**Mức độ:** `Mid-level`

Có thể thêm các feature đa thức để nắm bắt các mối quan hệ phi tuyến trong khi vẫn giữ mô hình tuyến tính trong các hệ số. Cách khác, các phép biến đổi logarit hoặc khác có thể tuyến tính hóa mối quan hệ. Đối với các mối quan hệ phức tạp hơn, các mô hình phi tuyến như cây hoặc mạng nơ-ron là phù hợp.

### #372. Trong Scikit-learn, có sự khác biệt gì giữa tham số alpha của Ridge và của Lasso?
**Mức độ:** `Mid-level`

Trong Scikit-learn, alpha kiểm soát cường độ regularization cho cả hai thuật toán, nhưng hình phạt áp dụng khác nhau. Ridge sử dụng tổng bình phương các hệ số, Lasso sử dụng tổng giá trị tuyệt đối. Giá trị alpha cao hơn làm tăng regularization trong cả hai trường hợp.

### #373. Làm thế nào để đánh giá mô hình hồi quy có tổng quát hóa tốt trên dữ liệu mới hay không?
**Mức độ:** `Mid-level`

Cross-validation k-fold chia dữ liệu thành k phần, huấn luyện trên k-1 và kiểm tra trên phần còn lại, lặp lại k lần. Điều này cung cấp ước lượng vững chắc về hiệu suất trên dữ liệu chưa thấy. So sánh điểm số train và validation cũng giúp phát hiện overfitting và đánh giá khả năng tổng quát hóa.
