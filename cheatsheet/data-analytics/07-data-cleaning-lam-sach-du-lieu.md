# 07. Data Cleaning - Làm sạch dữ liệu

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#126** (`Junior`) — Giá trị thiếu (missing value) trong tập dữ liệu là gì?
- **#127** (`Junior`) — Sự khác biệt giữa giá trị NULL và chuỗi rỗng trong cơ sở dữ liệu là gì?
- **#128** (`Junior`) — Bản trùng lặp (duplicate) trong tập dữ liệu là gì?
- **#129** (`Junior`) — Kỹ thuật nào cho phép phát hiện các bản trùng lặp chính xác trong SQL?
- **#130** (`Junior`) — Outlier (giá trị ngoại lai) trong tập dữ liệu là gì?
- **#131** (`Junior`) — Chiến lược nào nên áp dụng khi xử lý các giá trị thiếu trong cột số được sử dụng để tính trung bình?
- **#132** (`Junior`) — Vai trò của hàm COALESCE trong SQL trong bối cảnh làm sạch dữ liệu là gì?
- **#133** (`Junior`) — Data type casting là gì và tại sao nó quan trọng trong việc làm sạch dữ liệu?
- **#134** (`Junior`) — Hàm SQL nào cho phép làm sạch các khoảng trắng ở đầu và cuối chuỗi ký tự?
- **#135** (`Junior`) — Làm thế nào để chuẩn hóa kiểu chữ của dữ liệu văn bản để tránh sự không nhất quán khi so sánh?
- **#136** (`Junior`) — Phương pháp thống kê nào nên được sử dụng để phát hiện outlier trong phân phối dữ liệu số?
- **#137** (`Junior`) — Cách tiếp cận đúng khi phát hiện outlier trong dữ liệu bán hàng là gì?
- **#138** (`Junior`) — Quy tắc nghiệp vụ (business rule) trong bối cảnh xác thực dữ liệu là gì?
- **#139** (`Junior`) — Làm thế nào để kiểm tra tính nhất quán của định dạng ngày trong một tập dữ liệu?
- **#140** (`Junior`) — Sự khác biệt giữa CAST và SAFE_CAST trong BigQuery để chuyển đổi kiểu là gì?
- **#141** (`Junior`) — Data profiling là gì và nó hữu ích như thế nào trước khi làm sạch dữ liệu?
- **#142** (`Junior`) — Làm thế nào để xử lý sự không nhất quán phân loại trong một cột (ví dụ: 'France', 'france', 'FR', 'FRANCE')?
- **#143** (`Junior`) — Data quality check là gì và khi nào nên chạy nó?
- **#144** (`Junior`) — Cách tiếp cận nào nên áp dụng để làm sạch dữ liệu đến từ nhiều nguồn với các định dạng khác nhau?
- **#145** (`Junior`) — Tại sao việc tài liệu hóa các phép biến đổi đã áp dụng trong quá trình làm sạch dữ liệu lại quan trọng?

---

## Câu hỏi & Câu trả lời nhanh

### #126. Giá trị thiếu (missing value) trong tập dữ liệu là gì?
**Mức độ:** `Junior`

Giá trị thiếu đại diện cho dữ liệu vắng mặt hoặc chưa được điền vào một trường. Nó có thể xuất hiện dưới dạng ô trống, NULL trong cơ sở dữ liệu hoặc NaN trong DataFrame. Xác định các giá trị thiếu là bước đầu tiên của việc làm sạch dữ liệu vì chúng có thể làm sai lệch các phân tích thống kê và phép tổng hợp.

### #127. Sự khác biệt giữa giá trị NULL và chuỗi rỗng trong cơ sở dữ liệu là gì?
**Mức độ:** `Junior`

NULL có nghĩa là giá trị không xác định hoặc không tồn tại, trong khi chuỗi rỗng là một giá trị đã biết tình cờ trống. Sự phân biệt này là cơ bản trong SQL vì NULL không thể được so sánh với toán tử = (phải sử dụng IS NULL), trong khi chuỗi rỗng có thể được so sánh bình thường với = ''.

### #128. Bản trùng lặp (duplicate) trong tập dữ liệu là gì?
**Mức độ:** `Junior`

Bản trùng lặp là một bản ghi xuất hiện nhiều hơn một lần trong tập dữ liệu, hoặc chính xác (tất cả các cột giống nhau) hoặc một phần (một số cột khóa giống nhau). Các bản trùng lặp làm sai lệch số đếm, tổng và trung bình. Việc phát hiện chúng thường dựa trên việc xác định các cột khóa cần phải duy nhất.

### #129. Kỹ thuật nào cho phép phát hiện các bản trùng lặp chính xác trong SQL?
**Mức độ:** `Junior`

Sự kết hợp GROUP BY trên các cột liên quan với HAVING COUNT(*) > 1 xác định các nhóm hàng giống hệt nhau xuất hiện nhiều hơn một lần. Cách tiếp cận này là phương pháp tiêu chuẩn để phát hiện các bản trùng lặp chính xác trong SQL. Các window function như ROW_NUMBER() OVER(PARTITION BY ...) cũng có thể được sử dụng để xác định và đánh số các bản trùng lặp.

### #130. Outlier (giá trị ngoại lai) trong tập dữ liệu là gì?
**Mức độ:** `Junior`

Outlier là một quan sát lệch đáng kể so với phân phối dữ liệu tổng thể. Nó có thể hợp lệ (một khách hàng có giỏ hàng cao bất thường) hoặc do lỗi nhập liệu. Việc phát hiện outlier sử dụng các phương pháp thống kê như khoảng tứ phân vị (IQR), z-score, hoặc trực quan hóa qua box plot.

### #131. Chiến lược nào nên áp dụng khi xử lý các giá trị thiếu trong cột số được sử dụng để tính trung bình?
**Mức độ:** `Junior`

Thay thế bằng trung vị thường được ưu tiên hơn trung bình khi phân phối chứa outlier, vì trung vị mạnh mẽ hơn. Các chiến lược khác bao gồm xóa các hàng bị ảnh hưởng hoặc imputation thông qua mô hình. Lựa chọn phụ thuộc vào bối cảnh: tỷ lệ giá trị thiếu, phân phối dữ liệu và tác động đến phân tích cuối cùng.

### #132. Vai trò của hàm COALESCE trong SQL trong bối cảnh làm sạch dữ liệu là gì?
**Mức độ:** `Junior`

COALESCE trả về giá trị không NULL đầu tiên trong số các đối số của nó. Nó được sử dụng rộng rãi trong việc làm sạch dữ liệu để thay thế giá trị NULL bằng giá trị mặc định. Ví dụ, COALESCE(email, 'không cung cấp') hiển thị văn bản thay thế khi email bị thiếu, tránh kết quả trống trong báo cáo.

### #133. Data type casting là gì và tại sao nó quan trọng trong việc làm sạch dữ liệu?
**Mức độ:** `Junior`

Data type casting bao gồm việc chuyển đổi dữ liệu từ kiểu này sang kiểu khác (ví dụ, một chuỗi '2024-01-15' sang kiểu DATE). Kiểu dữ liệu không chính xác có thể ngăn cản các phép so sánh, sắp xếp và tổng hợp. Ví dụ, nếu số tiền được lưu trữ dưới dạng văn bản, không thể tính tổng chúng nếu không chuyển đổi sang kiểu số trước.

### #134. Hàm SQL nào cho phép làm sạch các khoảng trắng ở đầu và cuối chuỗi ký tự?
**Mức độ:** `Junior`

Hàm TRIM xóa các khoảng trắng (hoặc các ký tự được chỉ định) ở đầu và cuối chuỗi. Đây là một thao tác làm sạch dữ liệu văn bản cơ bản vì các khoảng trắng vô hình ngăn các phép join và so sánh hoạt động chính xác. LTRIM và RTRIM cho phép xóa khoảng trắng chỉ từ một phía.

### #135. Làm thế nào để chuẩn hóa kiểu chữ của dữ liệu văn bản để tránh sự không nhất quán khi so sánh?
**Mức độ:** `Junior`

Các hàm LOWER và UPPER cho phép chuyển đổi tất cả văn bản thành chữ thường hoặc chữ hoa tương ứng. Điều này rất quan trọng vì 'Paris', 'PARIS' và 'paris' được coi là các giá trị khác nhau trong hầu hết các cơ sở dữ liệu. Áp dụng LOWER hoặc UPPER một cách có hệ thống trong quá trình làm sạch đảm bảo tính nhất quán của các phép so sánh và join.

### #136. Phương pháp thống kê nào nên được sử dụng để phát hiện outlier trong phân phối dữ liệu số?
**Mức độ:** `Junior`

Phương pháp khoảng tứ phân vị (IQR) định nghĩa outlier là bất kỳ giá trị nào dưới Q1 - 1.5*IQR hoặc trên Q3 + 1.5*IQR. Phương pháp này mạnh mẽ vì nó không phụ thuộc vào trung bình, vốn cũng nhạy cảm với outlier. Z-score là một cách tiếp cận khác, nhưng nó giả định một phân phối dữ liệu chuẩn.

### #137. Cách tiếp cận đúng khi phát hiện outlier trong dữ liệu bán hàng là gì?
**Mức độ:** `Junior`

Một outlier không nên bị xóa tự động. Trước tiên phải điều tra nguồn gốc của nó: đó có phải là lỗi nhập liệu, gian lận, hay một sự kiện kinh doanh thực sự (giảm giá đặc biệt, Black Friday)? Nếu là giá trị hợp lệ, giữ nó. Nếu là lỗi, sửa hoặc xóa. Bối cảnh kinh doanh là chìa khóa để đưa ra quyết định đúng đắn.

### #138. Quy tắc nghiệp vụ (business rule) trong bối cảnh xác thực dữ liệu là gì?
**Mức độ:** `Junior`

Quy tắc nghiệp vụ là một ràng buộc logic được xác định bởi nghiệp vụ mà dữ liệu phải tuân thủ. Ví dụ: tuổi phải nằm trong khoảng từ 0 đến 120, số tiền đơn hàng không thể là số âm, ngày kết thúc phải sau ngày bắt đầu. Các quy tắc này giúp phát hiện dữ liệu không nhất quán đã vượt qua xác thực kỹ thuật.

### #139. Làm thế nào để kiểm tra tính nhất quán của định dạng ngày trong một tập dữ liệu?
**Mức độ:** `Junior`

Đầu tiên xác định các định dạng hiện có (YYYY-MM-DD, DD/MM/YYYY, MM-DD-YYYY, v.v.) sau đó chuyển đổi tất cả các ngày sang một định dạng duy nhất, lý tưởng là ISO 8601 (YYYY-MM-DD). Các ngày mơ hồ như 01/02/2024 (ngày 1 tháng 2 hay ngày 2 tháng 1?) là nguồn lỗi thường gặp. Thử CAST hoặc SAFE_CAST sang kiểu DATE giúp phát hiện các giá trị không phù hợp.

### #140. Sự khác biệt giữa CAST và SAFE_CAST trong BigQuery để chuyển đổi kiểu là gì?
**Mức độ:** `Junior`

CAST tạo ra lỗi nếu việc chuyển đổi thất bại (ví dụ, chuyển đổi 'abc' sang INTEGER), trong khi SAFE_CAST trả về NULL khi thất bại thay vì tạo ra lỗi. SAFE_CAST đặc biệt hữu ích trong việc làm sạch dữ liệu để xác định các giá trị không thể chuyển đổi mà không làm cho toàn bộ truy vấn thất bại.

### #141. Data profiling là gì và nó hữu ích như thế nào trước khi làm sạch dữ liệu?
**Mức độ:** `Junior`

Data profiling bao gồm việc phân tích cấu trúc, nội dung và chất lượng của dữ liệu trước khi làm sạch nó. Điều này bao gồm việc kiểm tra phân phối, tỷ lệ điền, giá trị duy nhất, kiểu dữ liệu và mẫu. Việc chẩn đoán ban đầu này giúp ưu tiên các nỗ lực làm sạch và xác định các vấn đề quan trọng nhất.

### #142. Làm thế nào để xử lý sự không nhất quán phân loại trong một cột (ví dụ: 'France', 'france', 'FR', 'FRANCE')?
**Mức độ:** `Junior`

Nên tạo một bảng ánh xạ (mapping table) liên kết mỗi biến thể với một giá trị chuẩn. Ví dụ: 'france' → 'France', 'FR' → 'France', 'FRANCE' → 'France'. Cách tiếp cận này dễ bảo trì hơn so với chuỗi CASE WHEN và tập trung hóa các quy tắc chuẩn hóa để dễ dàng tái sử dụng.

### #143. Data quality check là gì và khi nào nên chạy nó?
**Mức độ:** `Junior`

Data quality check là một tập hợp các xác thực tự động kiểm tra tính đầy đủ, nhất quán, chính xác và độ mới của dữ liệu. Khuyến nghị chạy nó mỗi khi tải dữ liệu mới (sau ETL/ELT), nhưng cũng định kỳ trên dữ liệu hiện có. Các công cụ như dbt tests, Great Expectations hoặc SODA tự động hóa các kiểm soát này.

### #144. Cách tiếp cận nào nên áp dụng để làm sạch dữ liệu đến từ nhiều nguồn với các định dạng khác nhau?
**Mức độ:** `Junior`

Cần xác định một lược đồ đích duy nhất (golden schema), sau đó chuyển đổi dữ liệu từ mỗi nguồn để phù hợp với lược đồ đó. Điều này bao gồm đổi tên các cột, chuẩn hóa các kiểu, chuẩn hóa các giá trị và thêm một cột source để có khả năng truy xuất. Bước chuyển đổi này thường được quản lý ở lớp staging của một pipeline ELT.

### #145. Tại sao việc tài liệu hóa các phép biến đổi đã áp dụng trong quá trình làm sạch dữ liệu lại quan trọng?
**Mức độ:** `Junior`

Tài liệu hóa các phép biến đổi đảm bảo khả năng tái tạo và truy xuất của quy trình làm sạch. Nếu phát hiện một bất thường trong phân tích, có thể truy ngược lại các phép biến đổi đã áp dụng để xác định nguyên nhân. Nó cũng tạo điều kiện thuận lợi cho việc onboarding các thành viên mới của đội và duy trì các pipeline dữ liệu theo thời gian.
