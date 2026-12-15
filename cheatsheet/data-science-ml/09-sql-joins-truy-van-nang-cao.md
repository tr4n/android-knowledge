# 09. SQL Joins & Truy vấn nâng cao

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#164** (`Mid-level`) — Loại JOIN nào chỉ trả về các hàng có khớp ở cả hai bảng?
- **#165** (`Mid-level`) — Kết quả của LEFT JOIN là gì khi bảng phải không có khớp?
- **#166** (`Mid-level`) — Làm thế nào để tìm khách hàng chưa đặt đơn hàng nào bằng cách sử dụng JOIN?
- **#167** (`Mid-level`) — CROSS JOIN tạo ra kết quả gì?
- **#168** (`Mid-level`) — SELF JOIN là gì và khi nào sử dụng nó?
- **#169** (`Mid-level`) — Sự khác biệt giữa RIGHT JOIN và LEFT JOIN là gì?
- **#170** (`Mid-level`) — CTE (Common Table Expression) trong SQL là gì?
- **#171** (`Mid-level`) — Ưu điểm chính của việc sử dụng CTE thay vì truy vấn con lồng nhau là gì?
- **#172** (`Mid-level`) — Khi nào sử dụng CTE đệ quy?
- **#173** (`Mid-level`) — Hàm cửa sổ ROW_NUMBER() làm gì?
- **#174** (`Mid-level`) — Sự khác biệt giữa RANK() và DENSE_RANK() là gì?
- **#175** (`Mid-level`) — Các hàm LAG() và LEAD() cho phép làm gì?
- **#176** (`Mid-level`) — PARTITION BY trong hàm cửa sổ có nghĩa là gì?
- **#177** (`Mid-level`) — Làm thế nào để tính tổng tích lũy (running total) doanh số theo ngày?
- **#178** (`Mid-level`) — Sự khác biệt giữa truy vấn con tương quan và không tương quan là gì?
- **#179** (`Mid-level`) — Ưu điểm của việc sử dụng EXISTS so với IN trong truy vấn con là gì?
- **#180** (`Mid-level`) — Làm thế nào để lấy giá trị cao thứ hai của một cột bằng hàm cửa sổ?
- **#181** (`Mid-level`) — Tác động của các chỉ mục đối với hiệu suất JOIN là gì?
- **#182** (`Mid-level`) — Làm thế nào để sử dụng EXPLAIN để phân tích hiệu suất của truy vấn có JOIN?
- **#183** (`Mid-level`) — NTILE() cho phép làm gì trong một hàm cửa sổ?
- **#184** (`Mid-level`) — Làm thế nào để tính trung bình động trên 3 hàng cuối cùng bằng hàm cửa sổ?
- **#185** (`Mid-level`) — Thứ tự thực thi của các mệnh đề trong một truy vấn SQL phức tạp có JOIN và các hàm cửa sổ là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #164. Loại JOIN nào chỉ trả về các hàng có khớp ở cả hai bảng?
**Mức độ:** `Mid-level`

INNER JOIN chỉ trả về các hàng có khớp ở cả hai bảng. Nếu một hàng từ bảng trái không có khớp ở bảng phải (hoặc ngược lại), nó sẽ bị loại khỏi kết quả. Đây là loại JOIN hạn chế nhất và được sử dụng phổ biến nhất để kết hợp dữ liệu liên quan.

### #165. Kết quả của LEFT JOIN là gì khi bảng phải không có khớp?
**Mức độ:** `Mid-level`

LEFT JOIN giữ tất cả các hàng từ bảng trái, ngay cả khi không tồn tại khớp ở bảng phải. Trong trường hợp đó, các cột từ bảng phải được điền giá trị NULL. Điều này bảo toàn tính toàn vẹn của dữ liệu bảng chính trong khi thêm thông tin tùy chọn.

### #166. Làm thế nào để tìm khách hàng chưa đặt đơn hàng nào bằng cách sử dụng JOIN?
**Mức độ:** `Mid-level`

Để tìm các bản ghi không khớp, hãy sử dụng LEFT JOIN tiếp theo là bộ lọc WHERE trên một cột bảng phải IS NULL. Kỹ thuật này hiệu quả hơn truy vấn con NOT IN vì nó tránh quét bảng đơn hàng nhiều lần. Đây là một mẫu cổ điển để phát hiện dữ liệu mồ côi.

### #167. CROSS JOIN tạo ra kết quả gì?
**Mức độ:** `Mid-level`

CROSS JOIN tạo ra tích Descartes của hai bảng, kết hợp mỗi hàng từ bảng đầu tiên với mọi hàng từ bảng thứ hai. Nếu bảng A có 100 hàng và bảng B có 50 hàng, kết quả sẽ chứa 5000 hàng. Loại JOIN này hữu ích để tạo ra các tổ hợp đầy đủ, chẳng hạn như tạo ra tất cả các cặp sản phẩm và khuyến mãi có thể có.

### #168. SELF JOIN là gì và khi nào sử dụng nó?
**Mức độ:** `Mid-level`

SELF JOIN là phép join của một bảng với chính nó, sử dụng các bí danh để phân biệt hai phiên bản. Mẫu này được dùng để biểu diễn các mối quan hệ phân cấp (nhân viên-quản lý), tìm các cặp trong cùng một bảng (sản phẩm tương tự), hoặc so sánh các hàng với nhau (các lần bán hàng liên tiếp). Bí danh là bắt buộc để phân biệt các cột.

### #169. Sự khác biệt giữa RIGHT JOIN và LEFT JOIN là gì?
**Mức độ:** `Mid-level`

RIGHT JOIN giữ tất cả các hàng từ bảng phải và thêm các khớp từ bảng trái (NULL nếu thiếu). LEFT JOIN làm ngược lại: giữ tất cả các hàng từ bên trái. Trong thực tế, LEFT JOIN phổ biến hơn vì nó tuân theo thứ tự đọc tự nhiên từ trái sang phải. RIGHT JOIN luôn có thể được viết lại dưới dạng LEFT JOIN bằng cách đảo ngược thứ tự bảng.

### #170. CTE (Common Table Expression) trong SQL là gì?
**Mức độ:** `Mid-level`

CTE là một tập kết quả tạm thời có tên, được định nghĩa bằng từ khóa WITH, chỉ tồn tại trong khi thực thi truy vấn. Nó cải thiện khả năng đọc bằng cách chia nhỏ các truy vấn phức tạp thành các khối logic, có thể được tham chiếu nhiều lần trong cùng một truy vấn và cho phép viết các truy vấn đệ quy để xử lý các cấu trúc phân cấp.

### #171. Ưu điểm chính của việc sử dụng CTE thay vì truy vấn con lồng nhau là gì?
**Mức độ:** `Mid-level`

CTEs cải thiện đáng kể khả năng đọc bằng cách tách logic thành các khối có tên và có thể được tham chiếu nhiều lần mà không bị trùng lặp mã. Không giống như các truy vấn con lồng nhau và trở nên khó theo dõi, CTE được khai báo từ trước và tuân theo luồng tuyến tính. Ngoài ra, chúng cho phép các truy vấn đệ quy, điều không thể với các truy vấn con thông thường.

### #172. Khi nào sử dụng CTE đệ quy?
**Mức độ:** `Mid-level`

CTE đệ quy là cần thiết để duyệt các cấu trúc phân cấp như sơ đồ tổ chức, danh mục lồng nhau, đồ thị phụ thuộc hoặc cây tệp. Chúng hoạt động trong hai phần: một mỏ neo (điểm bắt đầu) và một phần đệ quy tự tham chiếu cho đến khi không còn hàng mới nào được tạo ra. Nếu không có CTE đệ quy, sẽ cần nhiều truy vấn hoặc các thủ tục được lưu trữ.

### #173. Hàm cửa sổ ROW_NUMBER() làm gì?
**Mức độ:** `Mid-level`

ROW_NUMBER() gán một số thứ tự duy nhất cho mỗi hàng trong một phân vùng, bắt đầu từ 1. Thứ tự được xác định bởi ORDER BY trong mệnh đề OVER. Không giống như RANK() có thể tạo ra các số trùng và khoảng trống, ROW_NUMBER() đảm bảo các số liên tiếp không trùng lặp. Nó hữu ích cho phân trang, loại bỏ trùng lặp hoặc chọn mục đầu tiên/cuối cùng theo nhóm.

### #174. Sự khác biệt giữa RANK() và DENSE_RANK() là gì?
**Mức độ:** `Mid-level`

RANK() và DENSE_RANK() xử lý các trường hợp hòa khác nhau. Với RANK(), các hàng hòa nhận cùng thứ hạng, sau đó thứ hạng tiếp theo bỏ qua (1, 1, 3). Với DENSE_RANK(), thứ hạng vẫn liên tiếp mà không có khoảng trống (1, 1, 2). Sử dụng RANK() để biết vị trí tuyệt đối, DENSE_RANK() để biết số lượng giá trị khác biệt phía trên.

### #175. Các hàm LAG() và LEAD() cho phép làm gì?
**Mức độ:** `Mid-level`

LAG() truy cập giá trị từ một hàng trước đó và LEAD() từ một hàng sau đó trong phân vùng có thứ tự. Các hàm này rất cần thiết để tính toán các biến thể giữa các khoảng thời gian liên tiếp (tăng trưởng theo tháng), phát hiện thay đổi trạng thái hoặc so sánh giá trị với ngữ cảnh thời gian của nó. Tham số thứ hai chỉ định độ lệch (1 theo mặc định).

### #176. PARTITION BY trong hàm cửa sổ có nghĩa là gì?
**Mức độ:** `Mid-level`

PARTITION BY chia các hàng thành các nhóm độc lập để tính toán hàm cửa sổ. Mỗi phân vùng được xử lý riêng biệt: ROW_NUMBER() bắt đầu lại từ 1 cho mỗi phân vùng, SUM() tính tổng theo phân vùng. Nó tương tự như GROUP BY nhưng không làm giảm số hàng: mỗi hàng giữ lại chi tiết của nó trong khi có quyền truy cập vào các tổng hợp của phân vùng.

### #177. Làm thế nào để tính tổng tích lũy (running total) doanh số theo ngày?
**Mức độ:** `Mid-level`

Tổng tích lũy được tính bằng SUM() OVER với mệnh đề ORDER BY nhưng không có giới hạn rõ ràng (hoặc với ROWS UNBOUNDED PRECEDING). Không có PARTITION BY, tổng bao gồm tất cả các hàng. Với PARTITION BY, nó khởi động lại cho mỗi nhóm. Kỹ thuật này rất quan trọng cho phân tích xu hướng, KPI tích lũy và báo cáo tài chính (year-to-date, month-to-date).

### #178. Sự khác biệt giữa truy vấn con tương quan và không tương quan là gì?
**Mức độ:** `Mid-level`

Truy vấn con không tương quan là độc lập và thực thi một lần trước truy vấn chính. Truy vấn con tương quan tham chiếu các cột từ truy vấn ngoài và thực thi cho mỗi hàng của nó, điều này có thể ảnh hưởng đến hiệu suất. Truy vấn con tương quan hữu ích cho việc so sánh từng hàng, nhưng thường có thể được viết lại dưới dạng JOIN để có hiệu suất tốt hơn.

### #179. Ưu điểm của việc sử dụng EXISTS so với IN trong truy vấn con là gì?
**Mức độ:** `Mid-level`

EXISTS dừng ngay khi tìm thấy một khớp (đoản mạch), trong khi IN thường đánh giá toàn bộ truy vấn con. EXISTS thường hiệu quả hơn với các truy vấn con lớn vì nó không tải tất cả kết quả vào bộ nhớ. Ngoài ra, EXISTS xử lý các giá trị NULL một cách chính xác, không như NOT IN có thể đưa ra kết quả không mong muốn nếu truy vấn con chứa NULL.

### #180. Làm thế nào để lấy giá trị cao thứ hai của một cột bằng hàm cửa sổ?
**Mức độ:** `Mid-level`

Sử dụng ROW_NUMBER() hoặc DENSE_RANK() với ORDER BY DESC, sau đó lọc theo thứ hạng bằng 2. ROW_NUMBER() trả về chính xác một hàng (ngay cả khi nhiều giá trị bằng nhau), trong khi DENSE_RANK() = 2 trả về tất cả các hàng với giá trị khác biệt thứ hai. Cách tiếp cận này linh hoạt hơn LIMIT/OFFSET vì nó cho phép chọn bất kỳ thứ hạng nào trong mỗi phân vùng.

### #181. Tác động của các chỉ mục đối với hiệu suất JOIN là gì?
**Mức độ:** `Mid-level`

Các chỉ mục trên các cột join cải thiện đáng kể hiệu suất bằng cách tránh full table scans. Không có chỉ mục, engine phải so sánh mỗi hàng từ một bảng với mọi hàng từ bảng khác (độ phức tạp O(n*m)). Với chỉ mục B-tree trên khóa join, việc tìm kiếm trở thành O(n*log(m)). Nên đánh chỉ mục các foreign keys và các cột thường được sử dụng trong các mệnh đề ON.

### #182. Làm thế nào để sử dụng EXPLAIN để phân tích hiệu suất của truy vấn có JOIN?
**Mức độ:** `Mid-level`

EXPLAIN (hoặc EXPLAIN ANALYZE) hiển thị kế hoạch thực thi được chọn bởi trình tối ưu, bao gồm thứ tự join, các thuật toán được sử dụng (nested loop, hash join, merge join), việc sử dụng chỉ mục và chi phí ước tính. EXPLAIN ANALYZE thực sự thực thi truy vấn và hiển thị thời gian thực. Thông tin này giúp xác định các nút thắt và tối ưu hóa chỉ mục hoặc cấu trúc truy vấn.

### #183. NTILE() cho phép làm gì trong một hàm cửa sổ?
**Mức độ:** `Mid-level`

NTILE(n) chia các hàng có thứ tự thành n nhóm có kích thước xấp xỉ bằng nhau và gán số nhóm (1 đến n) cho mỗi hàng. Nó hữu ích để tạo các phần trăm, tứ phân (NTILE(4)), hoặc thập phân (NTILE(10)). Nếu số hàng không chia hết cho n, các nhóm đầu tiên chứa nhiều hơn một hàng so với các nhóm cuối cùng.

### #184. Làm thế nào để tính trung bình động trên 3 hàng cuối cùng bằng hàm cửa sổ?
**Mức độ:** `Mid-level`

Sử dụng AVG() với mệnh đề ROWS để xác định cửa sổ trượt. ROWS BETWEEN 2 PRECEDING AND CURRENT ROW bao gồm hàng hiện tại và 2 hàng trước, tổng cộng 3 hàng. Kỹ thuật này rất cần thiết trong phân tích chuỗi thời gian để làm mịn các biến động và xác định xu hướng. Không có ROWS, cửa sổ bao gồm tất cả các hàng từ đầu phân vùng.

### #185. Thứ tự thực thi của các mệnh đề trong một truy vấn SQL phức tạp có JOIN và các hàm cửa sổ là gì?
**Mức độ:** `Mid-level`

Thứ tự thực thi logic là: FROM và JOIN (cấu thành dữ liệu), WHERE (lọc hàng), GROUP BY (nhóm), HAVING (lọc nhóm), SELECT và các hàm cửa sổ (chiếu và tính toán), ORDER BY (sắp xếp), LIMIT/OFFSET (phân trang). Các hàm cửa sổ thực thi sau WHERE và GROUP BY nhưng trước ORDER BY, nghĩa là bạn không thể lọc theo kết quả của chúng trong WHERE.
