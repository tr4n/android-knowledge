# 13. Thống kê mô tả

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#248** (`Mid-level`) — Số đo xu hướng trung tâm nào phù hợp nhất cho dữ liệu chứa giá trị cực đoan (outliers)?
- **#249** (`Mid-level`) — Phương sai của một tập dữ liệu là gì?
- **#250** (`Mid-level`) — Mối quan hệ giữa độ lệch chuẩn và phương sai là gì?
- **#251** (`Mid-level`) — Tứ phân vị thứ nhất (Q1) của một phân phối đại diện cho điều gì?
- **#252** (`Mid-level`) — Cách diễn giải hệ số tương quan Pearson bằng -0.85?
- **#253** (`Mid-level`) — Sự khác biệt chính giữa tương quan Pearson và Spearman là gì?
- **#254** (`Mid-level`) — Làm thế nào để phát hiện giá trị ngoại lai bằng phương pháp khoảng tứ phân vị (IQR)?
- **#255** (`Mid-level`) — Hệ số độ lệch (skewness) dương cho biết điều gì về một phân phối?
- **#256** (`Mid-level`) — Độ nhọn (kurtosis) của một phân phối đo lường điều gì?
- **#257** (`Mid-level`) — Boxplot (biểu đồ hộp và râu) cho phép trực quan hóa thông tin gì?
- **#258** (`Mid-level`) — Đặc điểm chính của phân phối chuẩn (Gaussian) là gì?
- **#259** (`Mid-level`) — Trong bối cảnh phân tích dữ liệu, tại sao việc phân biệt giữa tương quan và nhân quả lại quan trọng?
- **#260** (`Mid-level`) — Cách tính bách phân vị thứ 90 (P90) của một tập dữ liệu?
- **#261** (`Mid-level`) — Khi nào nên dùng mốt làm số đo xu hướng trung tâm thay vì trung bình hoặc trung vị?
- **#262** (`Mid-level`) — Cách diễn giải một phân phối có độ lệch âm?
- **#263** (`Mid-level`) — Sự khác biệt giữa phương sai tổng thể (σ²) và phương sai mẫu (s²) là gì?
- **#264** (`Mid-level`) — Quy tắc kinh nghiệm (68-95-99.7) áp dụng cho phân phối chuẩn như thế nào?
- **#265** (`Mid-level`) — Chiến lược nào nên áp dụng khi đối mặt với các giá trị ngoại lai được phát hiện trong tập dữ liệu?
- **#266** (`Mid-level`) — Tại sao sử dụng hệ số biến thiên (CV) thay vì độ lệch chuẩn để so sánh độ phân tán giữa hai biến?
- **#267** (`Mid-level`) — Cách diễn giải ma trận tương quan trong bối cảnh phân tích dữ liệu khám phá?

---

## Câu hỏi & Câu trả lời nhanh

### #248. Số đo xu hướng trung tâm nào phù hợp nhất cho dữ liệu chứa giá trị cực đoan (outliers)?
**Mức độ:** `Mid-level`

Trung vị là số đo xu hướng trung tâm bền vững nhất với các giá trị ngoại lai vì nó đại diện cho giá trị giữa của dữ liệu đã sắp xếp, không bị ảnh hưởng bởi các giá trị cực đoan. Khác với trung bình cộng tổng tất cả giá trị, trung vị chỉ xét đến vị trí. Ví dụ, đối với mức lương của một công ty có vài giám đốc được trả lương rất cao, trung vị thể hiện mức lương điển hình tốt hơn trung bình.

### #249. Phương sai của một tập dữ liệu là gì?
**Mức độ:** `Mid-level`

Phương sai đo lường mức độ phân tán của dữ liệu quanh giá trị trung bình. Nó được tính là trung bình của bình phương các độ lệch so với trung bình. Bằng cách bình phương, ta luôn nhận được giá trị dương và khuếch đại tác động của các giá trị xa giá trị trung bình. Đơn vị của phương sai là bình phương của đơn vị dữ liệu gốc, đó là lý do chúng ta thường sử dụng độ lệch chuẩn (căn bậc hai của phương sai) để diễn giải độ phân tán theo đơn vị gốc.

### #250. Mối quan hệ giữa độ lệch chuẩn và phương sai là gì?
**Mức độ:** `Mid-level`

Độ lệch chuẩn là căn bậc hai của phương sai. Phép biến đổi này đưa số đo độ phân tán trở về đơn vị dữ liệu gốc, làm cho việc diễn giải dễ dàng hơn. Ví dụ, nếu dữ liệu tính bằng euro, phương sai sẽ tính bằng euro bình phương (khó diễn giải), trong khi độ lệch chuẩn sẽ tính bằng euro. Vì vậy, độ lệch chuẩn được ưa chuộng để truyền đạt độ phân tán dữ liệu một cách trực quan.

### #251. Tứ phân vị thứ nhất (Q1) của một phân phối đại diện cho điều gì?
**Mức độ:** `Mid-level`

Tứ phân vị thứ nhất (Q1) là giá trị mà dưới đó có 25% dữ liệu. Nó tách phần tư dưới của dữ liệu khỏi phần còn lại. Cùng với Q2 (trung vị, 50%) và Q3 (75%), các tứ phân vị giúp hiểu phân phối dữ liệu. Khoảng tứ phân vị (IQR = Q3 - Q1) chứa 50% dữ liệu trung tâm và được sử dụng để phát hiện giá trị ngoại lai.

### #252. Cách diễn giải hệ số tương quan Pearson bằng -0.85?
**Mức độ:** `Mid-level`

Hệ số Pearson -0.85 chỉ ra mối tương quan tuyến tính âm mạnh giữa hai biến. Dấu âm có nghĩa là khi một biến tăng, biến kia có xu hướng giảm. Giá trị gần -1 cho thấy mối quan hệ này mạnh và nhất quán. Lưu ý: tương quan không hàm ý nhân quả, và Pearson chỉ phát hiện các mối quan hệ tuyến tính.

### #253. Sự khác biệt chính giữa tương quan Pearson và Spearman là gì?
**Mức độ:** `Mid-level`

Tương quan Pearson đo lường các mối quan hệ tuyến tính giữa các biến liên tục, trong khi Spearman đo lường các mối quan hệ đơn điệu (tăng hoặc giảm) dựa trên thứ hạng dữ liệu. Spearman bền vững hơn với các giá trị ngoại lai và có thể phát hiện các mối quan hệ đơn điệu phi tuyến. Spearman cũng phù hợp cho các biến thứ tự, khác với Pearson yêu cầu dữ liệu liên tục.

### #254. Làm thế nào để phát hiện giá trị ngoại lai bằng phương pháp khoảng tứ phân vị (IQR)?
**Mức độ:** `Mid-level`

Phương pháp IQR định nghĩa giá trị ngoại lai là các giá trị nằm ngoài khoảng Q1 - 1.5*IQR đến Q3 + 1.5*IQR, trong đó IQR = Q3 - Q1. Phương pháp này bền vững vì dựa trên các tứ phân vị, không nhạy cảm với các giá trị cực đoan. Hệ số 1.5 là một quy ước thống kê thu được khoảng 99.3% dữ liệu trong phân phối chuẩn. Các giá trị vượt quá 3*IQR được coi là giá trị ngoại lai cực đoan.

### #255. Hệ số độ lệch (skewness) dương cho biết điều gì về một phân phối?
**Mức độ:** `Mid-level`

Độ lệch dương cho thấy một phân phối lệch phải, với đuôi dài hơn về phía các giá trị cao. Trong trường hợp này, trung bình thường lớn hơn trung vị vì nó bị kéo sang phải bởi các giá trị cao. Phân phối lương hoặc giá bất động sản thường có độ lệch dương, với một số giá trị rất cao kéo dài phân phối sang phải.

### #256. Độ nhọn (kurtosis) của một phân phối đo lường điều gì?
**Mức độ:** `Mid-level`

Độ nhọn đo lường độ phẳng hoặc mức độ tập trung của dữ liệu trong các đuôi của phân phối so với phân phối chuẩn. Độ nhọn cao (leptokurtic) cho thấy đuôi nặng hơn và đỉnh rõ nét hơn, nghĩa là nhiều giá trị cực đoan hơn. Độ nhọn thấp (platykurtic) cho thấy đuôi nhẹ hơn và phân phối phẳng hơn. Phân phối chuẩn có độ nhọn là 3 (hoặc 0 trong độ nhọn vượt).

### #257. Boxplot (biểu đồ hộp và râu) cho phép trực quan hóa thông tin gì?
**Mức độ:** `Mid-level`

Boxplot hiển thị các tứ phân vị Q1, Q2 (trung vị) và Q3, khoảng tứ phân vị (hộp), các râu kéo dài đến các giá trị không phải ngoại lai, và các giá trị ngoại lai được biểu diễn dưới dạng các điểm riêng lẻ. Cho phép trực quan hóa nhanh phân phối, tính đối xứng, độ phân tán và các giá trị cực đoan của một tập dữ liệu. Đặc biệt hữu ích để so sánh nhiều nhóm cạnh nhau.

### #258. Đặc điểm chính của phân phối chuẩn (Gaussian) là gì?
**Mức độ:** `Mid-level`

Phân phối chuẩn có dạng hình chuông đối xứng, trong đó trung bình, trung vị và mốt bằng nhau. Khoảng 68% dữ liệu nằm trong ±1 độ lệch chuẩn từ trung bình, 95% trong ±2 độ lệch chuẩn và 99.7% trong ±3 độ lệch chuẩn (quy tắc kinh nghiệm). Phân phối này cơ bản trong thống kê vì nhiều hiện tượng tự nhiên tuân theo nó một cách xấp xỉ và nó là nền tảng của nhiều bài kiểm tra thống kê.

### #259. Trong bối cảnh phân tích dữ liệu, tại sao việc phân biệt giữa tương quan và nhân quả lại quan trọng?
**Mức độ:** `Mid-level`

Hai biến có thể tương quan với nhau mà không gây ra lẫn nhau. Tương quan có thể đến từ một biến gây nhiễu (biến thứ ba ảnh hưởng cả hai), một sự trùng hợp thống kê, hoặc một nhân quả ngược. Ví dụ, doanh số kem và các vụ chết đuối có tương quan, nhưng cả hai đều do cái nóng mùa hè gây ra. Nhầm lẫn tương quan với nhân quả có thể dẫn đến các quyết định kinh doanh sai lầm hoặc chính sách không hiệu quả.

### #260. Cách tính bách phân vị thứ 90 (P90) của một tập dữ liệu?
**Mức độ:** `Mid-level`

Bách phân vị thứ 90 là giá trị mà dưới đó có 90% dữ liệu. Để tính, trước tiên hãy sắp xếp dữ liệu, sau đó tìm vị trí tương ứng với 90% của tổng số. Nếu vị trí này không phải là số nguyên, hãy nội suy giữa hai giá trị liền kề. Trong Python, các hàm numpy.percentile() hoặc pandas.quantile(0.9) thực hiện phép tính này tự động với các phương pháp nội suy khác nhau.

### #261. Khi nào nên dùng mốt làm số đo xu hướng trung tâm thay vì trung bình hoặc trung vị?
**Mức độ:** `Mid-level`

Mốt đặc biệt hữu ích cho dữ liệu phân loại nơi trung bình và trung vị không có ý nghĩa. Nó đại diện cho giá trị xuất hiện thường xuyên nhất. Đối với dữ liệu số, mốt phù hợp với phân phối đa mốt hoặc rời rạc. Ví dụ, để phân tích các kích cỡ quần áo đã bán hoặc màu xe ô tô phổ biến nhất, mốt là số đo xu hướng trung tâm duy nhất có thể áp dụng.

### #262. Cách diễn giải một phân phối có độ lệch âm?
**Mức độ:** `Mid-level`

Độ lệch âm cho thấy phân phối lệch trái, với đuôi dài hơn về phía các giá trị thấp và dữ liệu tập trung về các giá trị cao. Trong trường hợp này, trung bình nhỏ hơn trung vị. Ví dụ điển hình: điểm thi khó nơi hầu hết học sinh đạt điểm cao, nhưng một số có điểm rất thấp kéo dài phân phối sang trái.

### #263. Sự khác biệt giữa phương sai tổng thể (σ²) và phương sai mẫu (s²) là gì?
**Mức độ:** `Mid-level`

Phương sai tổng thể chia cho N (tổng số quan sát), trong khi phương sai mẫu chia cho N-1 (hiệu chỉnh Bessel). Hiệu chỉnh này khắc phục độ chệch ước lượng: một mẫu tự nhiên đánh giá thấp tính biến thiên của tổng thể vì nó không nắm bắt được tất cả các giá trị cực đoan. Chia cho N-1 tạo ra ước lượng không chệch của phương sai tổng thể từ một mẫu.

### #264. Quy tắc kinh nghiệm (68-95-99.7) áp dụng cho phân phối chuẩn như thế nào?
**Mức độ:** `Mid-level`

Trong phân phối chuẩn, khoảng 68% dữ liệu nằm trong ±1 độ lệch chuẩn từ trung bình, 95% trong ±2 độ lệch chuẩn và 99.7% trong ±3 độ lệch chuẩn. Quy tắc này cho phép đánh giá nhanh liệu một giá trị có bất thường hay không. Ví dụ, một giá trị cách trung bình hơn 3 độ lệch chuẩn có dưới 0.3% khả năng xảy ra tự nhiên, gợi ý một giá trị ngoại lai tiềm năng hoặc bất thường.

### #265. Chiến lược nào nên áp dụng khi đối mặt với các giá trị ngoại lai được phát hiện trong tập dữ liệu?
**Mức độ:** `Mid-level`

Chiến lược phụ thuộc vào ngữ cảnh và nguyên nhân của các giá trị ngoại lai. Trước tiên hãy điều tra nguồn gốc của chúng: lỗi đo lường, lỗi nhập dữ liệu, hoặc giá trị thực sự đặc biệt. Các tùy chọn bao gồm sửa lỗi (nếu xác định được lỗi), loại bỏ (cẩn thận và có tài liệu), winsorizing (thay thế bằng giá trị biên), hoặc giữ lại nếu là quan sát hợp lệ. Loại bỏ các giá trị ngoại lai một cách có hệ thống mà không điều tra có thể làm sai lệch phân tích.

### #266. Tại sao sử dụng hệ số biến thiên (CV) thay vì độ lệch chuẩn để so sánh độ phân tán giữa hai biến?
**Mức độ:** `Mid-level`

Hệ số biến thiên (CV = độ lệch chuẩn / trung bình × 100%) là một số đo phân tán tương đối cho phép so sánh các biến với các thang đo hoặc đơn vị khác nhau. Độ lệch chuẩn riêng lẻ ở đơn vị tuyệt đối và không cho phép so sánh công bằng. Ví dụ, so sánh độ biến thiên của lương (tính bằng euro) và nhiệt độ (tính bằng độ) đòi hỏi CV để trung hòa hiệu ứng tỉ lệ.

### #267. Cách diễn giải ma trận tương quan trong bối cảnh phân tích dữ liệu khám phá?
**Mức độ:** `Mid-level`

Một ma trận tương quan hiển thị các hệ số tương quan giữa tất cả các cặp biến số. Giá trị gần 1 hoặc -1 chỉ ra mối quan hệ tuyến tính mạnh, giá trị gần 0 chỉ ra không có mối quan hệ tuyến tính. Cho phép nhận diện nhanh các biến dư thừa (tương quan cao giữa chúng) và các biến dự báo tiềm năng của biến mục tiêu. Lưu ý: chỉ các mối quan hệ tuyến tính được nắm bắt bởi tương quan Pearson.
