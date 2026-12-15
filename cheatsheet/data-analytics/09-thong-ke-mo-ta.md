# 09. Thống kê mô tả

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#166** (`Junior`) — Thước đo xu hướng trung tâm nào biểu thị giá trị chia một tập dữ liệu đã sắp xếp thành hai nửa bằng nhau?
- **#167** (`Junior`) — Sự khác biệt cơ bản giữa trung bình và trung vị là gì?
- **#168** (`Junior`) — Mốt trong một tập dữ liệu là gì?
- **#169** (`Junior`) — Phương sai đo lường điều gì trong một tập dữ liệu?
- **#170** (`Junior`) — Mối quan hệ giữa phương sai và độ lệch chuẩn là gì?
- **#171** (`Junior`) — Các đặc điểm chính của phân phối chuẩn (Gauss) là gì?
- **#172** (`Junior`) — Theo quy tắc thực nghiệm (68-95-99.7), bao nhiêu phần trăm dữ liệu nằm trong ±2 độ lệch chuẩn so với trung bình trong phân phối chuẩn?
- **#173** (`Junior`) — Độ lệch dương (lệch phải) cho biết điều gì trong phân phối dữ liệu?
- **#174** (`Junior`) — Phân vị là gì và làm thế nào để diễn giải phân vị thứ 75?
- **#175** (`Junior`) — Khoảng tứ phân vị (IQR) là gì và nó được dùng để làm gì?
- **#176** (`Junior`) — Sự khác biệt giữa tương quan và nhân quả là gì?
- **#177** (`Junior`) — Làm thế nào để diễn giải hệ số tương quan -0,85 giữa hai biến?
- **#178** (`Junior`) — Sai lệch lấy mẫu là gì và nó có thể ảnh hưởng đến phân tích như thế nào?
- **#179** (`Junior`) — Thước đo xu hướng trung tâm nào nên được ưu tiên khi phân tích mức lương trong một công ty?
- **#180** (`Junior`) — Phương pháp Tukey phát hiện các giá trị ngoại lai như thế nào?
- **#181** (`Junior`) — Trong trường hợp nào trung bình, trung vị và mốt bằng nhau?
- **#182** (`Junior`) — Sai lệch người sống sót (survivorship bias) trong phân tích dữ liệu là gì?
- **#183** (`Junior`) — Sự khác biệt giữa độ lệch chuẩn của tổng thể và độ lệch chuẩn của mẫu là gì?
- **#184** (`Junior`) — Làm thế nào để xác định một biến gây nhiễu (confounding variable) trong phân tích tương quan?
- **#185** (`Junior`) — Hệ số biến thiên (CV) cho phép so sánh độ phân tán của hai tập dữ liệu có đơn vị khác nhau như thế nào?

---

## Câu hỏi & Câu trả lời nhanh

### #166. Thước đo xu hướng trung tâm nào biểu thị giá trị chia một tập dữ liệu đã sắp xếp thành hai nửa bằng nhau?
**Mức độ:** `Junior`

Trung vị là giá trị ở giữa của một tập dữ liệu được sắp xếp theo thứ tự tăng dần. Nó tách chính xác 50% giá trị thấp hơn khỏi 50% giá trị cao hơn. Không giống như trung bình, trung vị không bị ảnh hưởng bởi các giá trị cực đoan, làm cho nó trở thành một chỉ báo mạnh mẽ hơn cho các phân phối lệch như thu nhập hoặc giá bất động sản.

### #167. Sự khác biệt cơ bản giữa trung bình và trung vị là gì?
**Mức độ:** `Junior`

Trung bình tính đến tất cả các giá trị nên nhạy cảm với các giá trị cực đoan (giá trị ngoại lai), trong khi trung vị chỉ phụ thuộc vào vị trí trung tâm của dữ liệu đã sắp xếp. Ví dụ, nếu năm mức lương là 30k, 35k, 40k, 45k và 500k, trung bình bị kéo lên bởi 500k (130k), trong khi trung vị vẫn ở 40k, phản ánh tốt hơn thực tế của nhóm.

### #168. Mốt trong một tập dữ liệu là gì?
**Mức độ:** `Junior`

Mốt là giá trị xuất hiện thường xuyên nhất trong một tập dữ liệu. Một tập dữ liệu có thể đơn mốt (một mốt), nhị mốt (hai mốt) hoặc đa mốt (nhiều mốt). Mốt là thước đo xu hướng trung tâm duy nhất có thể sử dụng với dữ liệu phân loại, chẳng hạn như màu yêu thích hoặc danh mục sản phẩm bán chạy nhất.

### #169. Phương sai đo lường điều gì trong một tập dữ liệu?
**Mức độ:** `Junior`

Phương sai đo độ phân tán của dữ liệu xung quanh trung bình bằng cách tính trung bình của bình phương các độ lệch so với trung bình. Phương sai càng lớn, dữ liệu càng phân tán. Nó được biểu thị bằng đơn vị bình phương, khiến việc diễn giải trực tiếp khó khăn. Đây là lý do tại sao độ lệch chuẩn, là căn bậc hai của phương sai, thường được sử dụng thay thế.

### #170. Mối quan hệ giữa phương sai và độ lệch chuẩn là gì?
**Mức độ:** `Junior`

Độ lệch chuẩn là căn bậc hai của phương sai. Trong khi phương sai được biểu thị bằng đơn vị bình phương (euro², kg²), độ lệch chuẩn đưa thước đo phân tán trở lại đơn vị giống với dữ liệu gốc. Điều này làm cho nó trực quan hơn nhiều để diễn giải. Độ lệch chuẩn thấp cho thấy các điểm dữ liệu tập trung gần trung bình.

### #171. Các đặc điểm chính của phân phối chuẩn (Gauss) là gì?
**Mức độ:** `Junior`

Phân phối chuẩn có hình chuông và đối xứng, trung tâm là trung bình bằng với trung vị và mốt. Khoảng 68% dữ liệu nằm trong ±1 độ lệch chuẩn so với trung bình, 95% nằm trong ±2 độ lệch chuẩn và 99,7% nằm trong ±3 độ lệch chuẩn (quy tắc thực nghiệm 68-95-99.7). Nhiều hiện tượng tự nhiên xấp xỉ tuân theo phân phối này.

### #172. Theo quy tắc thực nghiệm (68-95-99.7), bao nhiêu phần trăm dữ liệu nằm trong ±2 độ lệch chuẩn so với trung bình trong phân phối chuẩn?
**Mức độ:** `Junior`

Trong phân phối chuẩn, khoảng 95% các quan sát nằm giữa trung bình trừ 2 độ lệch chuẩn và trung bình cộng 2 độ lệch chuẩn. Quy tắc này là cơ bản trong phân tích dữ liệu để xác định các giá trị bất thường: bất kỳ quan sát nào vượt quá ±2 độ lệch chuẩn đều có thể được coi là không điển hình tiềm tàng và đáng được điều tra.

### #173. Độ lệch dương (lệch phải) cho biết điều gì trong phân phối dữ liệu?
**Mức độ:** `Junior`

Phân phối lệch dương có đuôi dài hơn ở bên phải, có nghĩa là một vài giá trị cao kéo trung bình về bên phải vượt qua trung vị. Điều này điển hình của phân phối thu nhập hoặc giá bất động sản: hầu hết các giá trị tập trung ở bên trái (thu nhập khiêm tốn) với một vài giá trị rất cao ở bên phải (thu nhập cao).

### #174. Phân vị là gì và làm thế nào để diễn giải phân vị thứ 75?
**Mức độ:** `Junior`

Phân vị cho biết phần trăm các quan sát trong tập dữ liệu nằm dưới một giá trị nhất định. Phân vị thứ 75 (còn gọi là tứ phân vị thứ ba hoặc Q3) có nghĩa là 75% giá trị nhỏ hơn hoặc bằng giá trị này. Phân vị được sử dụng rộng rãi trong phân tích để phân khúc người dùng hoặc so sánh hiệu suất tương đối.

### #175. Khoảng tứ phân vị (IQR) là gì và nó được dùng để làm gì?
**Mức độ:** `Junior`

Khoảng tứ phân vị (IQR) là sự khác biệt giữa tứ phân vị thứ ba (Q3, phân vị thứ 75) và tứ phân vị thứ nhất (Q1, phân vị thứ 25). Nó đại diện cho phạm vi chứa 50% trung tâm của dữ liệu. IQR thường được sử dụng để phát hiện các giá trị ngoại lai: bất kỳ giá trị nào dưới Q1 - 1,5×IQR hoặc trên Q3 + 1,5×IQR đều được coi là bất thường (phương pháp Tukey).

### #176. Sự khác biệt giữa tương quan và nhân quả là gì?
**Mức độ:** `Junior`

Tương quan đo lường sức mạnh và hướng của mối quan hệ tuyến tính giữa hai biến, nhưng không ngụ ý rằng cái này gây ra cái kia. Một tương quan có thể do một yếu tố gây nhiễu, ngẫu nhiên hoặc nhân quả ngược. Ví dụ, doanh số bán kem và đuối nước có tương quan, nhưng chính nhiệt độ (yếu tố gây nhiễu) giải thích cả hai hiện tượng.

### #177. Làm thế nào để diễn giải hệ số tương quan -0,85 giữa hai biến?
**Mức độ:** `Junior`

Hệ số tương quan -0,85 chỉ ra mối tương quan âm mạnh: khi một biến tăng, biến kia có xu hướng giảm mạnh. Hệ số tương quan (r của Pearson) dao động từ -1 đến +1. Giá trị gần -1 hoặc +1 chỉ ra mối quan hệ tuyến tính mạnh, trong khi giá trị gần 0 chỉ ra không có mối quan hệ tuyến tính.

### #178. Sai lệch lấy mẫu là gì và nó có thể ảnh hưởng đến phân tích như thế nào?
**Mức độ:** `Junior`

Sai lệch lấy mẫu xảy ra khi mẫu được sử dụng để phân tích không đại diện chính xác cho tổng thể mục tiêu. Điều này làm méo mó các thống kê mô tả và kết luận. Ví dụ, chỉ khảo sát người dùng ứng dụng đang hoạt động để đánh giá sự hài lòng sẽ bỏ qua người dùng đã từ bỏ sản phẩm, dẫn đến đánh giá quá cao mức độ hài lòng thực tế.

### #179. Thước đo xu hướng trung tâm nào nên được ưu tiên khi phân tích mức lương trong một công ty?
**Mức độ:** `Junior`

Trung vị được ưa thích cho mức lương vì phân phối thường lệch phải (right-skewed): một vài mức lương rất cao (giám đốc điều hành) kéo trung bình lên cao mà không phản ánh thực tế của hầu hết nhân viên. Trung vị, không bị ảnh hưởng bởi các giá trị cực đoan, cho biết rõ hơn về mức lương điển hình trong công ty.

### #180. Phương pháp Tukey phát hiện các giá trị ngoại lai như thế nào?
**Mức độ:** `Junior`

Phương pháp Tukey sử dụng khoảng tứ phân vị (IQR = Q3 - Q1) để xác định các giới hạn mà ngoài đó một quan sát được coi là bất thường. Các giới hạn là Q1 - 1,5×IQR (giới hạn dưới) và Q3 + 1,5×IQR (giới hạn trên). Phương pháp này mạnh mẽ vì nó dựa trên tứ phân vị thay vì trung bình, làm cho nó chống chịu được với chính các giá trị cực đoan.

### #181. Trong trường hợp nào trung bình, trung vị và mốt bằng nhau?
**Mức độ:** `Junior`

Trung bình, trung vị và mốt bằng nhau trong phân phối hoàn toàn đối xứng, chẳng hạn như phân phối chuẩn. Ngay khi phân phối bị lệch, ba thước đo này phân kỳ. Trong phân phối lệch dương, trung bình lớn hơn trung vị, trung vị lớn hơn mốt. Điều ngược lại đúng cho độ lệch âm.

### #182. Sai lệch người sống sót (survivorship bias) trong phân tích dữ liệu là gì?
**Mức độ:** `Junior`

Sai lệch người sống sót liên quan đến việc rút ra kết luận chỉ từ các yếu tố "sống sót" qua một quy trình chọn lọc, bỏ qua những yếu tố đã thất bại hoặc biến mất. Trong phân tích, điều này thể hiện ví dụ bằng cách chỉ phân tích khách hàng đang hoạt động để hiểu mức độ hài lòng, quên đi những người đã rời bỏ. Sai lệch này dẫn đến việc đánh giá quá cao các kết quả tích cực.

### #183. Sự khác biệt giữa độ lệch chuẩn của tổng thể và độ lệch chuẩn của mẫu là gì?
**Mức độ:** `Junior`

Độ lệch chuẩn của tổng thể (σ) chia cho N (tổng số quan sát), trong khi độ lệch chuẩn của mẫu (s) chia cho N-1 (hiệu chỉnh Bessel). Hiệu chỉnh này bù đắp cho thực tế rằng một mẫu có xu hướng đánh giá thấp tính biến động thực tế của tổng thể. Trong thực tế, độ lệch chuẩn mẫu hầu như luôn được sử dụng vì chúng ta hiếm khi làm việc với toàn bộ tổng thể.

### #184. Làm thế nào để xác định một biến gây nhiễu (confounding variable) trong phân tích tương quan?
**Mức độ:** `Junior`

Một biến gây nhiễu là biến thứ ba ảnh hưởng đồng thời đến cả hai biến được nghiên cứu, tạo ra mối tương quan giả giữa chúng. Để xác định nó, người ta phải hỏi liệu có một yếu tố bên ngoài có thể giải thích mối quan hệ đã quan sát được hay không. Ví dụ, mối tương quan giữa doanh số bán kính mát và tiêu thụ kem là do nhiệt độ (biến gây nhiễu).

### #185. Hệ số biến thiên (CV) cho phép so sánh độ phân tán của hai tập dữ liệu có đơn vị khác nhau như thế nào?
**Mức độ:** `Junior`

Hệ số biến thiên (CV) là tỷ lệ giữa độ lệch chuẩn và trung bình, được biểu thị bằng phần trăm (CV = σ/μ × 100). Vì nó không có thứ nguyên, nó cho phép so sánh tính biến động tương đối của hai tập dữ liệu ngay cả khi chúng có đơn vị khác nhau. Ví dụ, việc so sánh độ phân tán của chiều cao (tính bằng cm) với trọng lượng (tính bằng kg) có thể thực hiện được nhờ CV.
