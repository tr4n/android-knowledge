# 23. Chuỗi thời gian & Dự báo

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#466** (`Mid-level`) — Chuỗi thời gian là gì?
- **#467** (`Mid-level`) — Ba thành phần chính của chuỗi thời gian trong phân rã cổ điển là gì?
- **#468** (`Mid-level`) — Tính dừng trong chuỗi thời gian là gì?
- **#469** (`Mid-level`) — Kiểm định thống kê nào thường được sử dụng để kiểm tra tính dừng của chuỗi thời gian?
- **#470** (`Mid-level`) — Làm thế nào để biến chuỗi thời gian không dừng thành dừng?
- **#471** (`Mid-level`) — Các tham số (p, d, q) trong mô hình ARIMA đại diện cho điều gì?
- **#472** (`Mid-level`) — Làm thế nào để sử dụng các hàm ACF và PACF để xác định các tham số mô hình ARIMA?
- **#473** (`Mid-level`) — Sự khác biệt giữa ARIMA và SARIMA là gì?
- **#474** (`Mid-level`) — Prophet là gì và những ưu điểm của nó đối với dự báo chuỗi thời gian là gì?
- **#475** (`Mid-level`) — Sự khác biệt giữa phân rã cộng tính và nhân tính là gì?
- **#476** (`Mid-level`) — Backtesting trong bối cảnh dự báo chuỗi thời gian là gì?
- **#477** (`Mid-level`) — Tại sao không sử dụng cross-validation cổ điển (k-fold) cho chuỗi thời gian?
- **#478** (`Mid-level`) — Sử dụng chỉ số nào để đánh giá dự báo chuỗi thời gian và cho phép so sánh giữa các chuỗi có thang đo khác nhau?
- **#479** (`Mid-level`) — Tự tương quan trong chuỗi thời gian là gì?
- **#480** (`Mid-level`) — Sự khác biệt giữa dự báo đơn biến và đa biến là gì?
- **#481** (`Mid-level`) — Exponential Smoothing là gì và khi nào sử dụng?
- **#482** (`Mid-level`) — Làm thế nào để xử lý các giá trị bị thiếu trong chuỗi thời gian?
- **#483** (`Mid-level`) — Sự khác biệt giữa MAE và RMSE để đánh giá dự báo là gì?
- **#484** (`Mid-level`) — Trong Prophet, làm thế nào để mô hình hóa tác động của ngày lễ đến dự báo?
- **#485** (`Mid-level`) — Kiểm định Ljung-Box là gì và nó được sử dụng để làm gì?
- **#486** (`Mid-level`) — AIC (Akaike Information Criterion) là gì và làm thế nào để sử dụng nó để chọn mô hình ARIMA?
- **#487** (`Mid-level`) — Làm thế nào để xử lý các thay đổi chế độ (structural breaks) trong chuỗi thời gian?

---

## Câu hỏi & Câu trả lời nhanh

### #466. Chuỗi thời gian là gì?
**Mức độ:** `Mid-level`

Chuỗi thời gian là một dãy các điểm dữ liệu được đánh chỉ mục theo thứ tự thời gian. Các quan sát được thu thập tại các khoảng thời gian đều đặn (theo giờ, ngày, tháng) và thường thể hiện sự phụ thuộc theo thời gian. Ví dụ điển hình bao gồm giá cổ phiếu, nhiệt độ và doanh số bán hàng theo tháng.

### #467. Ba thành phần chính của chuỗi thời gian trong phân rã cổ điển là gì?
**Mức độ:** `Mid-level`

Phân rã chuỗi thời gian cổ điển xác định ba thành phần: xu hướng (sự phát triển dài hạn), tính mùa vụ (các mẫu lặp lại tại các khoảng cố định) và phần dư (nhiễu ngẫu nhiên không giải thích được). Phân rã này có thể là cộng tính hoặc nhân tính tùy thuộc vào bản chất của dữ liệu.

### #468. Tính dừng trong chuỗi thời gian là gì?
**Mức độ:** `Mid-level`

Một chuỗi thời gian là dừng khi các thuộc tính thống kê của nó (trung bình, phương sai, tự tương quan) không đổi theo thời gian. Tính dừng là một giả định cơ bản cho nhiều mô hình dự báo như ARIMA. Một chuỗi không dừng thường cần được biến đổi (sai phân) trước khi mô hình hóa.

### #469. Kiểm định thống kê nào thường được sử dụng để kiểm tra tính dừng của chuỗi thời gian?
**Mức độ:** `Mid-level`

Kiểm định Augmented Dickey-Fuller (ADF) là kiểm định được sử dụng phổ biến nhất để kiểm tra tính dừng. Nó kiểm định giả thuyết null về sự hiện diện của một nghiệm đơn vị (không dừng). Giá trị p dưới ngưỡng (thường là 0.05) cho phép bác bỏ H0 và kết luận rằng chuỗi là dừng.

### #470. Làm thế nào để biến chuỗi thời gian không dừng thành dừng?
**Mức độ:** `Mid-level`

Sai phân là kỹ thuật chính để làm cho chuỗi trở thành dừng. Nó bao gồm việc tính toán sự khác biệt giữa các quan sát liên tiếp. Sai phân bậc một loại bỏ xu hướng tuyến tính, bậc hai loại bỏ xu hướng bậc hai. Đối với tính mùa vụ, áp dụng sai phân theo mùa.

### #471. Các tham số (p, d, q) trong mô hình ARIMA đại diện cho điều gì?
**Mức độ:** `Mid-level`

Trong ARIMA(p,d,q), p là bậc tự hồi quy (số lag chuỗi), d là bậc sai phân (số lần chuỗi được sai phân), và q là bậc trung bình trượt (số lag lỗi). Các tham số này xác định cấu trúc mô hình.

### #472. Làm thế nào để sử dụng các hàm ACF và PACF để xác định các tham số mô hình ARIMA?
**Mức độ:** `Mid-level`

ACF (tự tương quan) và PACF (tự tương quan từng phần) giúp xác định p và q. Cutoff sắc nét trong PACF sau k lag gợi ý AR(k), do đó p=k. Cutoff sắc nét trong ACF sau k lag gợi ý MA(k), do đó q=k. Sự suy giảm dần trong cả hai cho thấy một mô hình hỗn hợp.

### #473. Sự khác biệt giữa ARIMA và SARIMA là gì?
**Mức độ:** `Mid-level`

SARIMA (Seasonal ARIMA) mở rộng ARIMA bằng cách thêm các thành phần mùa vụ. Nó sử dụng các tham số (p,d,q)(P,D,Q)m trong đó các chữ in hoa đại diện cho các tham số mùa vụ và m là chu kỳ mùa vụ. SARIMA phù hợp với dữ liệu có các mẫu mùa vụ lặp lại (doanh số bán hàng theo tháng, nhiệt độ).

### #474. Prophet là gì và những ưu điểm của nó đối với dự báo chuỗi thời gian là gì?
**Mức độ:** `Mid-level`

Prophet là một thư viện dự báo do Meta (Facebook) phát triển, mô hình hóa chuỗi với xu hướng, tính mùa vụ và hiệu ứng ngày lễ. Ưu điểm: xử lý tự động dữ liệu thiếu, tính bền vững với các outlier, tham số trực quan và xuất sắc cho dữ liệu kinh doanh với nhiều mẫu.

### #475. Sự khác biệt giữa phân rã cộng tính và nhân tính là gì?
**Mức độ:** `Mid-level`

Trong phân rã cộng tính, Y = Xu hướng + Tính mùa vụ + Phần dư, phù hợp khi biên độ mùa vụ không đổi. Trong phân rã nhân tính, Y = Xu hướng × Tính mùa vụ × Phần dư, phù hợp khi biên độ mùa vụ thay đổi tỷ lệ với xu hướng (ví dụ: doanh số tăng).

### #476. Backtesting trong bối cảnh dự báo chuỗi thời gian là gì?
**Mức độ:** `Mid-level`

Backtesting là một kỹ thuật xác thực mô phỏng dự đoán trên dữ liệu lịch sử trong khi tôn trọng thứ tự thời gian. Mô hình được huấn luyện trên một giai đoạn quá khứ và dự đoán giai đoạn tiếp theo, sau đó cửa sổ tiến lên. Điều này cung cấp một ước tính thực tế về hiệu suất tương lai của mô hình.

### #477. Tại sao không sử dụng cross-validation cổ điển (k-fold) cho chuỗi thời gian?
**Mức độ:** `Mid-level`

Cross-validation k-fold trộn dữ liệu ngẫu nhiên, vi phạm thứ tự thời gian của chuỗi thời gian và tạo ra data leakage (sử dụng dữ liệu tương lai để dự đoán quá khứ). Phải sử dụng các phương pháp tôn trọng tính thời gian như TimeSeriesSplit hoặc walk-forward validation.

### #478. Sử dụng chỉ số nào để đánh giá dự báo chuỗi thời gian và cho phép so sánh giữa các chuỗi có thang đo khác nhau?
**Mức độ:** `Mid-level`

MAPE (Mean Absolute Percentage Error) thể hiện lỗi dưới dạng phần trăm, cho phép so sánh hiệu suất giữa các chuỗi có thang đo khác nhau. Tuy nhiên, MAPE có vấn đề khi các giá trị thực gần bằng không. Các giải pháp thay thế như sMAPE hoặc MASE tồn tại cho các trường hợp như vậy.

### #479. Tự tương quan trong chuỗi thời gian là gì?
**Mức độ:** `Mid-level`

Tự tương quan đo lường mối tương quan của chuỗi thời gian với chính nó được dịch chuyển theo thời gian (lag). Tự tương quan dương tại lag 1 có nghĩa là các giá trị cao có xu hướng được theo sau bởi các giá trị cao. Phân tích tự tương quan tiết lộ các phụ thuộc thời gian và giúp chọn các tham số mô hình.

### #480. Sự khác biệt giữa dự báo đơn biến và đa biến là gì?
**Mức độ:** `Mid-level`

Dự báo đơn biến chỉ sử dụng lịch sử của một biến duy nhất để dự đoán giá trị tương lai của nó. Dự báo đa biến sử dụng nhiều biến (ví dụ: VAR, LSTM đa biến) để nắm bắt các tương tác giữa các chuỗi. Sự lựa chọn phụ thuộc vào dữ liệu có sẵn và các mối quan hệ giữa các biến.

### #481. Exponential Smoothing là gì và khi nào sử dụng?
**Mức độ:** `Mid-level`

Exponential Smoothing là một phương pháp dự báo cho trọng số lớn hơn cho các quan sát gần đây. Simple Exponential Smoothing xử lý xu hướng không đổi, Holt thêm xu hướng tuyến tính, và Holt-Winters xử lý xu hướng và tính mùa vụ. Lý tưởng cho dự báo ngắn hạn với dữ liệu ít nhiễu.

### #482. Làm thế nào để xử lý các giá trị bị thiếu trong chuỗi thời gian?
**Mức độ:** `Mid-level`

Có nhiều cách tiếp cận: nội suy tuyến tính hoặc đa thức (ước tính từ các điểm lân cận), forward/backward fill (truyền bá giá trị cuối cùng đã biết), hoặc imputation dựa trên tính mùa vụ (sử dụng giá trị từ cùng thời kỳ trước đó). Sự lựa chọn phụ thuộc vào bản chất dữ liệu và mẫu giá trị bị thiếu.

### #483. Sự khác biệt giữa MAE và RMSE để đánh giá dự báo là gì?
**Mức độ:** `Mid-level`

MAE (Mean Absolute Error) tính trung bình của các lỗi tuyệt đối và xử lý tất cả các lỗi như nhau. RMSE (Root Mean Squared Error) phạt các lỗi lớn nhiều hơn vì nó bình phương trước khi tính trung bình. RMSE nhạy cảm hơn với outlier trong khi MAE bền vững hơn và dễ giải thích hơn.

### #484. Trong Prophet, làm thế nào để mô hình hóa tác động của ngày lễ đến dự báo?
**Mức độ:** `Mid-level`

Prophet cho phép thêm một DataFrame ngày lễ với các cột holiday (tên), ds (ngày), và tùy chọn lower_window/upper_window cho hiệu ứng trước/sau. Sau đó Prophet mô hình hóa tác động của những sự kiện này lên chuỗi. Ngày lễ được xác định trước theo quốc gia cũng có sẵn trong thư viện.

### #485. Kiểm định Ljung-Box là gì và nó được sử dụng để làm gì?
**Mức độ:** `Mid-level`

Kiểm định Ljung-Box kiểm tra liệu phần dư từ mô hình chuỗi thời gian có phải là nhiễu trắng (không tương quan) hay không. Nó kiểm định giả thuyết null rằng các tự tương quan đến lag k là không. Một mô hình tốt nên có phần dư không tương quan, nếu không sẽ còn thông tin chưa được nắm bắt.

### #486. AIC (Akaike Information Criterion) là gì và làm thế nào để sử dụng nó để chọn mô hình ARIMA?
**Mức độ:** `Mid-level`

AIC đo lường chất lượng mô hình bằng cách cân bằng mức độ phù hợp với dữ liệu và độ phức tạp (số tham số). AIC thấp hơn cho thấy mô hình tốt hơn. Để chọn các tham số ARIMA, người ta có thể so sánh AIC giữa các tổ hợp (p,d,q) khác nhau và chọn tổ hợp có giá trị AIC thấp nhất.

### #487. Làm thế nào để xử lý các thay đổi chế độ (structural breaks) trong chuỗi thời gian?
**Mức độ:** `Mid-level`

Thay đổi chế độ là những sửa đổi đột ngột trong hành vi chuỗi (ví dụ: khủng hoảng kinh tế). Chúng có thể được phát hiện bằng các kiểm định thống kê (Chow test, CUSUM), sau đó phân đoạn chuỗi và mô hình hóa từng phân đoạn riêng biệt, hoặc sử dụng các mô hình thích ứng như Prophet xử lý changepoints tự động.
