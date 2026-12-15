# 06. Kiến thức cơ bản về NumPy

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#104** (`Junior`) — ndarray trong NumPy là gì?
- **#105** (`Junior`) — Làm thế nào để tạo một mảng NumPy chứa các giá trị [1, 2, 3, 4, 5]?
- **#106** (`Junior`) — Hàm nào dùng để tạo mảng 10 phần tử cách đều nhau giữa 0 và 1?
- **#107** (`Junior`) — Thuộc tính nào cung cấp kích thước (shape) của một mảng NumPy?
- **#108** (`Junior`) — Làm thế nào để tạo ma trận 3x3 chứa toàn số 0?
- **#109** (`Junior`) — Làm thế nào để truy cập phần tử thứ ba của mảng 1D có tên arr?
- **#110** (`Junior`) — arr[1:4] trả về gì cho mảng arr = np.array([10, 20, 30, 40, 50])?
- **#111** (`Junior`) — Làm thế nào để chọn các phần tử từ mảng 2D bằng cách sử dụng chỉ mục âm để truy cập hàng cuối?
- **#112** (`Junior`) — Broadcasting trong NumPy là gì?
- **#113** (`Junior`) — Kết quả của np.array([1, 2, 3]) + 10 là gì?
- **#114** (`Junior`) — Sự khác biệt chính giữa một phép toán vector hóa NumPy và một vòng lặp Python là gì?
- **#115** (`Junior`) — Làm thế nào để tính tổng tất cả các phần tử trong mảng arr?
- **#116** (`Junior`) — Làm thế nào để thay đổi shape của mảng từ (3, 4) thành (4, 3)?
- **#117** (`Junior`) — Sự khác biệt giữa arr.flatten() và arr.ravel() là gì?
- **#118** (`Junior`) — Làm thế nào để thực hiện phép nhân ma trận của hai mảng A và B?
- **#119** (`Junior`) — Làm thế nào để chọn tất cả các phần tử của mảng arr lớn hơn 5?
- **#120** (`Junior`) — Mục đích của np.random.seed() là gì?
- **#121** (`Junior`) — Làm thế nào để nối hai mảng arr1 và arr2 theo chiều dọc (xếp chồng hàng)?
- **#122** (`Junior`) — Làm thế nào để tính chuyển vị của ma trận arr?
- **#123** (`Junior`) — np.where(condition, x, y) làm gì?
- **#124** (`Junior`) — Làm thế nào để tạo ma trận đơn vị 4x4 với NumPy?
- **#125** (`Junior`) — Hàm nào dùng để tính giá trị trung bình dọc theo một trục cụ thể của mảng 2D?

---

## Câu hỏi & Câu trả lời nhanh

### #104. ndarray trong NumPy là gì?
**Mức độ:** `Junior`

Một ndarray (N-dimensional array) là cấu trúc dữ liệu cơ bản của NumPy. Đây là một mảng đa chiều đồng nhất, nghĩa là tất cả các phần tử phải cùng kiểu. Tính đồng nhất này cho phép các phép toán vector hóa rất nhanh vì dữ liệu được lưu trữ liền kề trong bộ nhớ, không giống như danh sách Python lưu trữ các tham chiếu đến các đối tượng phân tán.

### #105. Làm thế nào để tạo một mảng NumPy chứa các giá trị [1, 2, 3, 4, 5]?
**Mức độ:** `Junior`

Hàm np.array() là phương thức tiêu chuẩn để tạo ndarray từ một chuỗi Python như list hoặc tuple. Nó chuyển đổi chuỗi thành một mảng NumPy được tối ưu hóa. Các hàm khác như np.arange() tạo chuỗi nhưng với cú pháp khác (start, stop, step), và np.zeros()/np.ones() tạo các mảng được điền với các giá trị cụ thể.

### #106. Hàm nào dùng để tạo mảng 10 phần tử cách đều nhau giữa 0 và 1?
**Mức độ:** `Junior`

np.linspace(0, 1, 10) tạo chính xác 10 giá trị cách đều nhau giữa 0 và 1, bao gồm cả hai điểm cuối. Nó lý tưởng khi biết số điểm mong muốn. np.arange() sử dụng bước cố định và có thể không bao gồm điểm cuối. np.linspace() được ưa thích cho các khoảng có số điểm chính xác, đặc biệt cho việc vẽ đồ thị hoặc tính tích phân số.

### #107. Thuộc tính nào cung cấp kích thước (shape) của một mảng NumPy?
**Mức độ:** `Junior`

Thuộc tính shape trả về một tuple cho biết kích thước của mỗi chiều của mảng. Ví dụ, đối với ma trận 3x4, shape trả về (3, 4). Đây là một thuộc tính, không phải phương thức, vì vậy được sử dụng mà không có dấu ngoặc đơn. Thuộc tính ndim cho biết số chiều, size cho biết tổng số phần tử, và dtype cho biết kiểu dữ liệu.

### #108. Làm thế nào để tạo ma trận 3x3 chứa toàn số 0?
**Mức độ:** `Junior`

np.zeros((3, 3)) tạo ma trận 3x3 chứa toàn số 0. Shape phải được truyền dưới dạng tuple, do đó cần dấu ngoặc đơn kép. Mặc định, dtype là float64. Có thể chỉ định kiểu khác bằng dtype=int. Hàm này hữu ích để khởi tạo mảng trước khi điền vào chúng, hoặc để tạo ma trận cơ sở trong đại số tuyến tính.

### #109. Làm thế nào để truy cập phần tử thứ ba của mảng 1D có tên arr?
**Mức độ:** `Junior`

Trong NumPy cũng như Python, lập chỉ mục bắt đầu từ 0. Do đó phần tử thứ ba ở chỉ mục 2, có thể truy cập qua arr[2]. Quy ước dựa trên không này là tiêu chuẩn trong hầu hết các ngôn ngữ lập trình. Sử dụng arr[3] sẽ cho phần tử thứ tư, và arr(2) sẽ gây lỗi vì mảng không thể gọi được.

### #110. arr[1:4] trả về gì cho mảng arr = np.array([10, 20, 30, 40, 50])?
**Mức độ:** `Junior`

Việc slicing arr[1:4] trích xuất các phần tử từ chỉ mục 1 đến chỉ mục 4 không bao gồm (tức là chỉ mục 1, 2, 3). Đối với arr = [10, 20, 30, 40, 50], điều này cho ra [20, 30, 40]. Cú pháp start:stop:step tuân theo quy ước Python trong đó stop luôn bị loại trừ. Quy tắc này giúp dễ dàng nối các slice liên tiếp.

### #111. Làm thế nào để chọn các phần tử từ mảng 2D bằng cách sử dụng chỉ mục âm để truy cập hàng cuối?
**Mức độ:** `Junior`

Chỉ mục âm cho phép truy cập các phần tử từ cuối mảng. arr[-1] truy cập hàng cuối cùng của mảng 2D, arr[-2] hàng áp chót, v.v. Ký hiệu này được kế thừa từ Python và hoạt động cho tất cả các chiều. Nó đặc biệt hữu ích khi không biết trước kích thước mảng.

### #112. Broadcasting trong NumPy là gì?
**Mức độ:** `Junior`

Broadcasting là một cơ chế cho phép NumPy thực hiện các phép toán giữa các mảng có shape khác nhau. Khi các chiều không khớp, NumPy mở rộng ảo mảng nhỏ hơn để khớp với mảng lớn hơn, mà không sao chép dữ liệu. Ví dụ, thêm một số vô hướng vào mảng hoặc một hàng vào tất cả các hàng của ma trận. Điều này làm cho mã ngắn gọn và hiệu suất cao hơn.

### #113. Kết quả của np.array([1, 2, 3]) + 10 là gì?
**Mức độ:** `Junior`

Nhờ broadcasting, số vô hướng 10 được cộng vào từng phần tử của mảng. NumPy mở rộng ảo số vô hướng để khớp với shape của mảng, cho phép phép cộng theo từng phần tử. Kết quả là [11, 12, 13]. Phép toán vector hóa này nhanh hơn nhiều so với vòng lặp Python tương đương.

### #114. Sự khác biệt chính giữa một phép toán vector hóa NumPy và một vòng lặp Python là gì?
**Mức độ:** `Junior`

Các phép toán vector hóa NumPy được triển khai bằng C/Fortran và hoạt động trên các khối bộ nhớ liền kề, làm cho chúng nhanh hơn 10 đến 100 lần so với các vòng lặp Python tương đương. Chúng tránh được overhead của trình thông dịch Python tại mỗi lần lặp và sử dụng các tối ưu hóa CPU như SIMD. Đây là lý do tại sao khuyến nghị tránh các vòng lặp tường minh khi NumPy cung cấp một giải pháp thay thế.

### #115. Làm thế nào để tính tổng tất cả các phần tử trong mảng arr?
**Mức độ:** `Junior`

np.sum(arr) hoặc arr.sum() tính tổng tất cả các phần tử trong mảng. Một trục cũng có thể được chỉ định bằng axis=0 (tổng theo cột) hoặc axis=1 (tổng theo hàng) cho mảng 2D. Hàm sum() của Python hoạt động nhưng chậm hơn nhiều vì không sử dụng các tối ưu hóa NumPy.

### #116. Làm thế nào để thay đổi shape của mảng từ (3, 4) thành (4, 3)?
**Mức độ:** `Junior`

Phương thức reshape() cho phép sắp xếp lại các phần tử của mảng thành một shape mới, miễn là tổng số phần tử vẫn giữ nguyên (3x4 = 4x3 = 12). Nó trả về một view khi có thể, tránh sao chép dữ liệu. resize() sửa đổi mảng tại chỗ và có thể thay đổi số lượng phần tử, điều này thường ít được mong muốn hơn.

### #117. Sự khác biệt giữa arr.flatten() và arr.ravel() là gì?
**Mức độ:** `Junior`

flatten() luôn trả về một bản sao của mảng được làm phẳng thành 1D, trong khi ravel() trả về một view khi có thể (cùng dữ liệu trong bộ nhớ). Sửa đổi một view ảnh hưởng đến mảng gốc, điều này có thể mong muốn hoặc không tùy thuộc vào trường hợp sử dụng. Vì lý do hiệu suất, ravel() được ưa thích khi không cần thiết phải có bản sao.

### #118. Làm thế nào để thực hiện phép nhân ma trận của hai mảng A và B?
**Mức độ:** `Junior`

np.dot(A, B) hoặc toán tử @ (từ Python 3.5) thực hiện phép nhân ma trận. Đối với mảng 2D, đây là phép nhân ma trận cổ điển. A * B thực hiện phép nhân theo từng phần tử (tích Hadamard), điều này khác. np.matmul() tương đương với @ cho mảng 2D nhưng xử lý các mảng có chiều cao hơn khác nhau.

### #119. Làm thế nào để chọn tất cả các phần tử của mảng arr lớn hơn 5?
**Mức độ:** `Junior`

Boolean indexing cho phép lọc một mảng với một điều kiện. arr[arr > 5] đầu tiên tạo một boolean mask cùng shape với arr, sau đó trả về các phần tử mà mask là True. Đây là một kỹ thuật cơ bản trong khoa học dữ liệu để lọc dữ liệu. Các điều kiện có thể được kết hợp với & (and), | (or), ~ (not).

### #120. Mục đích của np.random.seed() là gì?
**Mức độ:** `Junior`

np.random.seed() khởi tạo bộ tạo số giả ngẫu nhiên với một giá trị cố định, đảm bảo rằng cùng các chuỗi ngẫu nhiên sẽ được tạo ra ở mỗi lần thực thi. Điều này rất cần thiết cho tính tái lập của các thí nghiệm trong khoa học dữ liệu và machine learning. Không có seed cố định, mỗi lần thực thi sẽ tạo ra kết quả khác nhau, làm cho việc gỡ lỗi và so sánh trở nên khó khăn.

### #121. Làm thế nào để nối hai mảng arr1 và arr2 theo chiều dọc (xếp chồng hàng)?
**Mức độ:** `Junior`

np.vstack() xếp chồng các mảng theo chiều dọc (vertical stack), thêm các hàng. np.hstack() xếp chồng theo chiều ngang (thêm cột). np.concatenate() với axis=0 tương đương với vstack. Các hàm này rất cần thiết để kết hợp các tập dữ liệu hoặc kết quả tính toán. Các mảng phải có cùng số cột cho vstack.

### #122. Làm thế nào để tính chuyển vị của ma trận arr?
**Mức độ:** `Junior`

Chuyển vị được lấy bằng arr.T hoặc np.transpose(arr). Đối với ma trận 2D, điều này hoán đổi các hàng và cột. Chuyển vị trả về một view, không phải bản sao, vì vậy các sửa đổi ảnh hưởng đến bản gốc. Đây là một phép toán cơ bản trong đại số tuyến tính, được sử dụng đáng kể trong các phép tính tích vô hướng và hiệp phương sai.

### #123. np.where(condition, x, y) làm gì?
**Mức độ:** `Junior`

np.where() với ba đối số trả về một mảng trong đó các phần tử được lấy từ x ở những nơi điều kiện là True, và từ y ở những nơi nó là False. Đây là phiên bản vector hóa của biểu thức ba ngôi. Với chỉ một đối số (điều kiện), np.where() trả về các chỉ mục mà điều kiện là đúng, điều này hữu ích để định vị các phần tử cụ thể.

### #124. Làm thế nào để tạo ma trận đơn vị 4x4 với NumPy?
**Mức độ:** `Junior`

np.eye(4) tạo ma trận đơn vị 4x4 với các số 1 trên đường chéo chính và 0 ở những nơi khác. np.identity(4) làm điều tương tự nhưng không cho phép dịch chuyển đường chéo. Ma trận đơn vị là cơ bản trong đại số tuyến tính: A @ I = A. Nó được sử dụng để khởi tạo các phép biến đổi hoặc làm tham chiếu trong các phép tính ma trận.

### #125. Hàm nào dùng để tính giá trị trung bình dọc theo một trục cụ thể của mảng 2D?
**Mức độ:** `Junior`

np.mean(arr, axis=0) tính giá trị trung bình của mỗi cột (dọc theo trục 0, các hàng được giảm). axis=1 tính giá trị trung bình của mỗi hàng. Không có đối số axis, giá trị trung bình của tất cả các phần tử được tính. Tham số axis là chung cho tất cả các hàm tổng hợp NumPy (sum, std, min, max, v.v.).
