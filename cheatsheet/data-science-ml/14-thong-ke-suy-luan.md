# 14. Thống kê suy luận

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#268** (`Mid-level`) — Giả thuyết không (H₀) trong kiểm định giả thuyết là gì?
- **#269** (`Mid-level`) — P-value đại diện cho điều gì trong một kiểm định thống kê?
- **#270** (`Mid-level`) — Sai lầm loại I trong thống kê suy luận là gì?
- **#271** (`Mid-level`) — Sai lầm loại II trong thống kê suy luận là gì?
- **#272** (`Mid-level`) — Khoảng tin cậy 95% đại diện cho điều gì?
- **#273** (`Mid-level`) — Khi nào nên sử dụng t-test một mẫu?
- **#274** (`Mid-level`) — Sự khác biệt giữa t-test mẫu độc lập và t-test ghép cặp là gì?
- **#275** (`Mid-level`) — Khi nào nên sử dụng kiểm định chi-bình phương (χ²) độc lập?
- **#276** (`Mid-level`) — Kiểm định chi-bình phương về độ phù hợp (goodness of fit) là gì?
- **#277** (`Mid-level`) — Khi nào nên sử dụng ANOVA một chiều thay vì t-test?
- **#278** (`Mid-level`) — ANOVA hai chiều phân tích điều gì?
- **#279** (`Mid-level`) — Hệ số xác định R² đại diện cho điều gì trong hồi quy tuyến tính?
- **#280** (`Mid-level`) — Hồi quy tuyến tính đơn giản đưa ra giả định cơ bản nào về phần dư?
- **#281** (`Mid-level`) — Độ mạnh thống kê của một kiểm định là gì?
- **#282** (`Mid-level`) — Mức ý nghĩa α thông thường là gì và nó đại diện cho điều gì?
- **#283** (`Mid-level`) — Một kết quả có ý nghĩa thống kê với kích thước hiệu ứng nhỏ nên được diễn giải như thế nào?
- **#284** (`Mid-level`) — Vấn đề so sánh nhiều lần là gì và làm thế nào để giải quyết?
- **#285** (`Mid-level`) — Sự khác biệt giữa kiểm định một phía và hai phía là gì?
- **#286** (`Mid-level`) — Hệ số hồi quy (β) nên được diễn giải như thế nào trong hồi quy tuyến tính đơn giản?
- **#287** (`Mid-level`) — F-test trong bối cảnh ANOVA là gì?
- **#288** (`Mid-level`) — Khi nào nên sử dụng kiểm định phi tham số thay vì kiểm định tham số?
- **#289** (`Mid-level`) — Hồi quy tuyến tính bội có thể phân tích điều gì mà hồi quy tuyến tính đơn giản không thể?
- **#290** (`Mid-level`) — R² hiệu chỉnh là gì và tại sao sử dụng nó thay vì R² tiêu chuẩn?
- **#291** (`Mid-level`) — Trong Python với SciPy, hàm nào nên được sử dụng để thực hiện t-test cho hai mẫu độc lập?

---

## Câu hỏi & Câu trả lời nhanh

### #268. Giả thuyết không (H₀) trong kiểm định giả thuyết là gì?
**Mức độ:** `Mid-level`

Giả thuyết không (H₀) là tuyên bố mặc định giả định không có hiệu ứng hoặc khác biệt đáng kể nào tồn tại. Đây là giả thuyết mà chúng ta tìm cách bác bỏ hoặc không bác bỏ dựa trên dữ liệu thu thập được. Ví dụ, H₀ có thể nêu rằng một phương pháp điều trị mới không có hiệu quả so với giả dược. Kiểm định thống kê đánh giá liệu dữ liệu có cung cấp đủ bằng chứng để bác bỏ giả thuyết này ủng hộ giả thuyết thay thế (H₁) hay không.

### #269. P-value đại diện cho điều gì trong một kiểm định thống kê?
**Mức độ:** `Mid-level`

P-value là xác suất nhận được kết quả ít nhất cực đoan như kết quả quan sát được, giả định rằng giả thuyết không là đúng. P-value thấp (thường < 0.05) cho thấy dữ liệu quan sát được khó xảy ra dưới H₀, dẫn đến việc bác bỏ. Lưu ý: p-value không phải là xác suất H₀ đúng, cũng không phải xác suất kết quả do ngẫu nhiên.

### #270. Sai lầm loại I trong thống kê suy luận là gì?
**Mức độ:** `Mid-level`

Sai lầm loại I (dương tính giả) xảy ra khi chúng ta bác bỏ giả thuyết không trong khi nó thực sự đúng. Mức ý nghĩa α (thường là 0.05) đại diện cho xác suất tối đa có thể chấp nhận để mắc lỗi này. Ví dụ, kết luận rằng một loại thuốc có hiệu quả khi thực ra không phải là sai lầm loại I. Sai lầm này được kiểm soát bằng cách chọn mức ý nghĩa.

### #271. Sai lầm loại II trong thống kê suy luận là gì?
**Mức độ:** `Mid-level`

Sai lầm loại II (âm tính giả) xảy ra khi chúng ta không bác bỏ giả thuyết không trong khi nó thực sự sai. Xác suất mắc lỗi này được ký hiệu là β, và độ mạnh của kiểm định (1-β) đại diện cho khả năng phát hiện hiệu ứng thực sự. Ví dụ, kết luận rằng một loại thuốc không có hiệu quả khi thực ra có là sai lầm loại II. Tăng kích thước mẫu thường làm giảm lỗi này.

### #272. Khoảng tin cậy 95% đại diện cho điều gì?
**Mức độ:** `Mid-level`

Khoảng tin cậy 95% có nghĩa là nếu thí nghiệm được lặp lại nhiều lần, 95% các khoảng được xây dựng sẽ chứa giá trị tham số thực sự. Đó không phải là xác suất tham số nằm trong khoảng (là 0 hoặc 1), mà là thước đo độ tin cậy của phương pháp ước lượng. Khoảng càng hẹp, ước lượng càng chính xác.

### #273. Khi nào nên sử dụng t-test một mẫu?
**Mức độ:** `Mid-level`

T-test một mẫu được sử dụng để so sánh giá trị trung bình của một mẫu với một giá trị lý thuyết đã biết. Ví dụ, kiểm tra xem thời gian phản hồi trung bình của một trang web có khác 2 giây (tiêu chuẩn ngành) hay không. Kiểm định này giả định dữ liệu xấp xỉ theo phân phối chuẩn và các quan sát là độc lập. Đặc biệt hữu ích khi độ lệch chuẩn của tổng thể không xác định.

### #274. Sự khác biệt giữa t-test mẫu độc lập và t-test ghép cặp là gì?
**Mức độ:** `Mid-level`

T-test độc lập so sánh giá trị trung bình của hai nhóm riêng biệt không có liên hệ với nhau (ví dụ: nhóm điều trị vs nhóm đối chứng với các cá nhân khác nhau). T-test ghép cặp so sánh các phép đo trên cùng đối tượng trong hai điều kiện khác nhau (ví dụ: trước/sau điều trị). T-test ghép cặp mạnh hơn vì kiểm soát biến thiên giữa các cá nhân, nhưng yêu cầu dữ liệu ghép cặp.

### #275. Khi nào nên sử dụng kiểm định chi-bình phương (χ²) độc lập?
**Mức độ:** `Mid-level`

Kiểm định chi-bình phương về tính độc lập xác định liệu có mối liên hệ đáng kể giữa hai biến phân loại hay không. Ví dụ, kiểm tra xem giới tính có liên quan đến sở thích sản phẩm (nam/nữ vs sản phẩm A/B/C) hay không. Kiểm định so sánh các tần số quan sát với tần số kỳ vọng theo giả thuyết độc lập. Cần có mẫu đủ lớn với số lượng kỳ vọng tối thiểu 5 mỗi ô.

### #276. Kiểm định chi-bình phương về độ phù hợp (goodness of fit) là gì?
**Mức độ:** `Mid-level`

Kiểm định chi-bình phương về độ phù hợp kiểm tra liệu phân phối quan sát của một biến phân loại có khớp với phân phối lý thuyết được mong đợi hay không. Ví dụ, kiểm tra xem một con xúc xắc có công bằng không (mỗi mặt nên xuất hiện 1/6 thời gian) hoặc liệu doanh số có theo phân phối đều theo ngày trong tuần hay không. Kiểm định so sánh tần số quan sát với tần số lý thuyết và xác định liệu các sai lệch có ý nghĩa thống kê hay không.

### #277. Khi nào nên sử dụng ANOVA một chiều thay vì t-test?
**Mức độ:** `Mid-level`

ANOVA một chiều được sử dụng để so sánh giá trị trung bình của ba nhóm trở lên. Sử dụng nhiều t-test thay thế sẽ làm tăng nguy cơ sai lầm loại I (vấn đề so sánh nhiều lần). ANOVA kiểm tra liệu ít nhất một giá trị trung bình có khác biệt đáng kể so với các giá trị khác hay không, nhưng không chỉ rõ giá trị nào. Sau đó cần các kiểm định post-hoc (Tukey, Bonferroni) để xác định sự khác biệt cụ thể giữa các cặp nhóm.

### #278. ANOVA hai chiều phân tích điều gì?
**Mức độ:** `Mid-level`

ANOVA hai chiều xem xét tác động của hai biến độc lập phân loại lên một biến phụ thuộc liên tục, cũng như sự tương tác của chúng. Ví dụ, nghiên cứu tác động của loại chế độ ăn (A, B, C) và mức độ tập thể dục (thấp, vừa, cao) đối với việc giảm cân. Nó xác định liệu mỗi yếu tố có hiệu ứng chính hay không và liệu hai yếu tố có tương tác (hiệu ứng của một yếu tố phụ thuộc vào mức độ của yếu tố khác).

### #279. Hệ số xác định R² đại diện cho điều gì trong hồi quy tuyến tính?
**Mức độ:** `Mid-level`

R² đại diện cho tỷ lệ phương sai trong biến phụ thuộc được giải thích bởi mô hình hồi quy. R² là 0.75 có nghĩa là 75% sự biến thiên của Y được giải thích bởi các biến độc lập. R² là 1 cho thấy sự khớp hoàn hảo, trong khi 0 có nghĩa là mô hình không giải thích gì hơn giá trị trung bình. Cảnh báo: R² cao không nhất thiết ngụ ý một mô hình tốt (có thể do overfitting).

### #280. Hồi quy tuyến tính đơn giản đưa ra giả định cơ bản nào về phần dư?
**Mức độ:** `Mid-level`

Hồi quy tuyến tính giả định rằng các phần dư (lỗi) tuân theo phân phối chuẩn với giá trị trung bình bằng không và phương sai không đổi (đồng phương sai). Các phần dư cũng phải độc lập với nhau. Các giả định này có thể được kiểm tra bằng đồ thị (QQ-plot cho tính chuẩn, biểu đồ phần dư so với giá trị dự đoán cho đồng phương sai). Vi phạm các giả định này có thể làm vô hiệu các kiểm định ý nghĩa cho hệ số.

### #281. Độ mạnh thống kê của một kiểm định là gì?
**Mức độ:** `Mid-level`

Độ mạnh thống kê (1-β) là xác suất bác bỏ đúng giả thuyết không khi nó sai, tức là phát hiện một hiệu ứng thực sự khi nó tồn tại. Độ mạnh 80% có nghĩa là có 80% cơ hội phát hiện một hiệu ứng nếu nó thực sự tồn tại. Độ mạnh phụ thuộc vào kích thước hiệu ứng, kích thước mẫu và mức ý nghĩa α. Tăng kích thước mẫu là cách phổ biến nhất để tăng độ mạnh.

### #282. Mức ý nghĩa α thông thường là gì và nó đại diện cho điều gì?
**Mức độ:** `Mid-level`

Mức ý nghĩa α, được đặt theo quy ước ở 0.05 (5%), đại diện cho xác suất tối đa có thể chấp nhận được khi mắc sai lầm loại I (bác bỏ H₀ khi nó đúng). Chọn α = 0.05 có nghĩa là chấp nhận rủi ro 5% kết luận sai rằng có một hiệu ứng tồn tại. Các lĩnh vực như y học hoặc vật lý hạt đôi khi sử dụng ngưỡng nghiêm ngặt hơn (0.01 hoặc 0.001) tùy thuộc vào hậu quả của dương tính giả.

### #283. Một kết quả có ý nghĩa thống kê với kích thước hiệu ứng nhỏ nên được diễn giải như thế nào?
**Mức độ:** `Mid-level`

Một kết quả có ý nghĩa thống kê với kích thước hiệu ứng nhỏ có nghĩa là sự khác biệt quan sát được là có thật (không do ngẫu nhiên) nhưng có thể không có tầm quan trọng thực tế. Với một mẫu rất lớn, ngay cả những khác biệt nhỏ cũng có thể có ý nghĩa. Ví dụ, sự khác biệt tỷ lệ chuyển đổi 0.5% có thể có ý nghĩa với 1 triệu người dùng, nhưng không đáng kể trong thực tế. Luôn xem xét kích thước hiệu ứng (Cohen's d, η²) ngoài p-value.

### #284. Vấn đề so sánh nhiều lần là gì và làm thế nào để giải quyết?
**Mức độ:** `Mid-level`

Vấn đề so sánh nhiều lần xảy ra khi thực hiện nhiều kiểm định thống kê đồng thời, làm tăng xác suất tổng thể của sai lầm loại I. Với 20 kiểm định ở α=0.05, chúng ta dự kiến trung bình 1 dương tính giả. Các hiệu chỉnh như Bonferroni (chia α cho số lượng kiểm định) hoặc Benjamini-Hochberg (kiểm soát FDR) điều chỉnh ngưỡng để duy trì tỷ lệ lỗi tổng thể có thể chấp nhận được. Bỏ qua vấn đề này dẫn đến kết luận dương tính giả.

### #285. Sự khác biệt giữa kiểm định một phía và hai phía là gì?
**Mức độ:** `Mid-level`

Kiểm định hai phía phát hiện sự khác biệt theo cả hai hướng (H₁: μ ≠ μ₀), trong khi kiểm định một phía chỉ phát hiện sự khác biệt theo một hướng cụ thể (H₁: μ > μ₀ hoặc μ < μ₀). Kiểm định một phía mạnh hơn nếu hướng đã biết trước, nhưng không thể phát hiện hiệu ứng theo hướng ngược lại. Chọn loại kiểm định trước khi thu thập dữ liệu, không phải sau khi xem kết quả.

### #286. Hệ số hồi quy (β) nên được diễn giải như thế nào trong hồi quy tuyến tính đơn giản?
**Mức độ:** `Mid-level`

Hệ số hồi quy β (độ dốc) đại diện cho sự thay đổi trung bình trong biến phụ thuộc Y cho mỗi đơn vị tăng trong biến độc lập X. Ví dụ, nếu β = 2.5 trong mối quan hệ giữa số năm kinh nghiệm và lương, mỗi năm kinh nghiệm bổ sung được liên kết với mức tăng lương trung bình 2.5k€. Cẩn thận: điều này không chứng minh quan hệ nhân quả, chỉ là liên hệ thống kê.

### #287. F-test trong bối cảnh ANOVA là gì?
**Mức độ:** `Mid-level`

F-test trong ANOVA so sánh phương sai giữa các nhóm với phương sai trong các nhóm. Thống kê F là tỷ lệ của hai phương sai này. F cao chỉ ra rằng sự khác biệt giữa giá trị trung bình của các nhóm là lớn so với biến thiên trong các nhóm, gợi ý rằng không phải tất cả các giá trị trung bình đều bằng nhau. Nếu p-value liên quan đến F nhỏ hơn α, chúng ta bác bỏ H₀ (tất cả các giá trị trung bình đều bằng nhau).

### #288. Khi nào nên sử dụng kiểm định phi tham số thay vì kiểm định tham số?
**Mức độ:** `Mid-level`

Các kiểm định phi tham số (Mann-Whitney, Wilcoxon, Kruskal-Wallis) thích hợp khi các giả định của kiểm định tham số không được đáp ứng: dữ liệu không chuẩn, mẫu nhỏ, dữ liệu thứ tự hoặc giá trị ngoại lai cực đoan. Chúng dựa trên thứ hạng thay vì giá trị thô. Mặc dù ít mạnh hơn kiểm định tham số khi các giả định của chúng được giữ nguyên, nhưng chúng mạnh hơn đối với các vi phạm của các giả định này.

### #289. Hồi quy tuyến tính bội có thể phân tích điều gì mà hồi quy tuyến tính đơn giản không thể?
**Mức độ:** `Mid-level`

Hồi quy tuyến tính bội phân tích tác động của nhiều biến độc lập lên một biến phụ thuộc đồng thời. Nó định lượng tác động của từng biến dự báo trong khi kiểm soát các biến khác (hiệu ứng riêng phần). Nó cũng cho phép phát hiện sự tương tác giữa các biến và thường cung cấp khả năng dự đoán tốt hơn. Hãy chú ý đến đa cộng tuyến: các biến dự báo có tương quan cao có thể làm các hệ số không ổn định.

### #290. R² hiệu chỉnh là gì và tại sao sử dụng nó thay vì R² tiêu chuẩn?
**Mức độ:** `Mid-level`

R² hiệu chỉnh phạt việc thêm các biến bổ sung vào mô hình. Không giống như R² tiêu chuẩn luôn tăng hoặc giữ nguyên khi thêm biến (ngay cả những biến vô dụng), R² hiệu chỉnh có thể giảm nếu biến được thêm không cải thiện đủ mô hình. Do đó, nó tốt hơn để so sánh các mô hình với số lượng biến dự báo khác nhau và ngăn ngừa overfitting bằng cách không khuyến khích đưa vào các biến không có thông tin.

### #291. Trong Python với SciPy, hàm nào nên được sử dụng để thực hiện t-test cho hai mẫu độc lập?
**Mức độ:** `Mid-level`

Hàm scipy.stats.ttest_ind() thực hiện t-test cho hai mẫu độc lập. Nó trả về thống kê t và p-value. Theo mặc định, nó giả định phương sai bằng nhau (kiểm định Student cổ điển). Đối với phương sai không bằng nhau, sử dụng tham số equal_var=False để thực hiện kiểm định Welch. Đối với t-test ghép cặp, sử dụng ttest_rel(), và đối với kiểm định một mẫu so với giá trị lý thuyết, sử dụng ttest_1samp().
