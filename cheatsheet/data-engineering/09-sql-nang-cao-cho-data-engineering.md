# 09. SQL nâng cao cho Data Engineering

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#171** (`Mid-level`) — Window function nào gán một số thứ tự duy nhất cho mỗi hàng trong một phân vùng?
- **#172** (`Mid-level`) — Sự khác biệt chính giữa RANK() và DENSE_RANK() là gì?
- **#173** (`Mid-level`) — Làm thế nào để tính tổng tích lũy (running total) với window function?
- **#174** (`Mid-level`) — Vai trò của mệnh đề PARTITION BY trong window function là gì?
- **#175** (`Mid-level`) — Hàm nào cho phép truy cập giá trị của hàng trước đó trong window function?
- **#176** (`Mid-level`) — CTE (Common Table Expression) là gì?
- **#177** (`Mid-level`) — Làm thế nào để định nghĩa một CTE đệ quy trong SQL?
- **#178** (`Mid-level`) — Lợi thế chính của việc sử dụng EXPLAIN ANALYZE thay vì chỉ EXPLAIN là gì?
- **#179** (`Mid-level`) — Loại scan nào trong kế hoạch thực thi thường chỉ ra nhu cầu về một chỉ mục?
- **#180** (`Mid-level`) — Loại chỉ mục nào phù hợp nhất cho các truy vấn với toán tử so sánh (<, >, BETWEEN)?
- **#181** (`Mid-level`) — Loại chỉ mục nào được khuyến nghị cho tìm kiếm full-text hoặc các cột JSONB?
- **#182** (`Mid-level`) — Lợi thế chính của việc phân vùng bảng cho các truy vấn phân tích là gì?
- **#183** (`Mid-level`) — Chiến lược phân vùng nào nên sử dụng cho dữ liệu chuỗi thời gian (log, sự kiện)?
- **#184** (`Mid-level`) — Mệnh đề nào được sử dụng để xác định frame chính xác của các hàng trong window function?
- **#185** (`Mid-level`) — Sự khác biệt giữa ROWS và RANGE trong đặc tả window frame là gì?
- **#186** (`Mid-level`) — Làm thế nào để xác định các vấn đề thống kê lỗi thời trong kế hoạch thực thi EXPLAIN ANALYZE?
- **#187** (`Mid-level`) — Window function nào lấy giá trị đầu tiên của một phân vùng?
- **#188** (`Mid-level`) — Lợi ích của một chỉ mục composite (đa cột) là gì?
- **#189** (`Mid-level`) — Hàm nào được sử dụng để chia các hàng của phân vùng thành N nhóm bằng nhau?
- **#190** (`Mid-level`) — Loại join nào trong kế hoạch thực thi thường hiệu quả nhất để nối một bảng lớn và một bảng nhỏ?

---

## Câu hỏi & Câu trả lời nhanh

### #171. Window function nào gán một số thứ tự duy nhất cho mỗi hàng trong một phân vùng?
**Mức độ:** `Mid-level`

ROW_NUMBER() gán một số thứ tự duy nhất cho mỗi hàng trong một phân vùng, bắt đầu từ 1. Không giống như RANK() và DENSE_RANK() có thể gán cùng một số cho các giá trị bằng nhau, ROW_NUMBER() luôn đảm bảo các số duy nhất, ngay cả với các giá trị giống hệt nhau trong mệnh đề ORDER BY.

### #172. Sự khác biệt chính giữa RANK() và DENSE_RANK() là gì?
**Mức độ:** `Mid-level`

RANK() để lại các khoảng trống trong việc đánh số sau các giá trị trùng nhau. Ví dụ, nếu hai hàng được xếp hạng 1, hàng tiếp theo sẽ được xếp hạng 3. DENSE_RANK() không để lại khoảng trống: sau hai hàng xếp hạng 1, hàng tiếp theo sẽ được xếp hạng 2. Sự khác biệt này quan trọng đối với các phân tích xếp hạng, nơi các khoảng trống có thể làm sai lệch số liệu thống kê.

### #173. Làm thế nào để tính tổng tích lũy (running total) với window function?
**Mức độ:** `Mid-level`

SUM() OVER với ORDER BY và không có frame rõ ràng sử dụng mặc định ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW, tính tổng tất cả các hàng trước đó cho đến và bao gồm hàng hiện tại. Đây là hành vi tiêu chuẩn để tạo tổng tích lũy trong phân tích chuỗi thời gian hoặc tuần tự.

### #174. Vai trò của mệnh đề PARTITION BY trong window function là gì?
**Mức độ:** `Mid-level`

PARTITION BY chia tập kết quả thành các phân vùng độc lập trên đó window function được áp dụng riêng biệt. Mỗi phân vùng được coi là một nhóm riêng biệt, cho phép ví dụ tính toán xếp hạng theo phòng ban hoặc tổng tích lũy theo khách hàng, mà các phân vùng không ảnh hưởng đến nhau.

### #175. Hàm nào cho phép truy cập giá trị của hàng trước đó trong window function?
**Mức độ:** `Mid-level`

LAG() cho phép truy cập một giá trị từ hàng trước đó trong cùng một phân vùng. Mặc định, LAG(column) lấy giá trị từ hàng ngay trước đó. Một tham số thứ hai tùy chọn chỉ định offset (số hàng lùi lại). Hàm này rất cần thiết để tính toán biến động hàng ngày hoặc so sánh theo giai đoạn.

### #176. CTE (Common Table Expression) là gì?
**Mức độ:** `Mid-level`

CTE là một truy vấn con được đặt tên được định nghĩa với mệnh đề WITH, có thể sử dụng như một bảng tạm thời trong truy vấn chính. Nó cải thiện khả năng đọc bằng cách chia các truy vấn phức tạp thành các khối logic được đặt tên. CTE có thể đệ quy và được đánh giá một lần, không giống như các truy vấn con có thể được đánh giá lại tại mỗi tham chiếu.

### #177. Làm thế nào để định nghĩa một CTE đệ quy trong SQL?
**Mức độ:** `Mid-level`

CTE đệ quy sử dụng WITH RECURSIVE và chứa hai phần được nối bởi UNION ALL: một truy vấn anchor xác định điểm bắt đầu, và một truy vấn đệ quy tham chiếu đến chính CTE. Việc thực thi dừng lại khi phần đệ quy không trả về hàng nào nữa. Hữu ích cho các cấu trúc phân cấp (sơ đồ tổ chức, danh mục lồng nhau) và duyệt đồ thị.

### #178. Lợi thế chính của việc sử dụng EXPLAIN ANALYZE thay vì chỉ EXPLAIN là gì?
**Mức độ:** `Mid-level`

EXPLAIN ANALYZE thực sự thực thi truy vấn và hiển thị thời gian thực thi thực tế cùng với số hàng thực sự được xử lý. EXPLAIN một mình chỉ hiển thị kế hoạch được dự đoán bởi trình tối ưu hóa với các ước tính. EXPLAIN ANALYZE cho thấy sự khác biệt giữa ước tính và thực tế, cần thiết cho việc chẩn đoán các vấn đề về hiệu suất liên quan đến thống kê lỗi thời.

### #179. Loại scan nào trong kế hoạch thực thi thường chỉ ra nhu cầu về một chỉ mục?
**Mức độ:** `Mid-level`

Sequential Scan (Seq Scan) đọc tất cả các hàng trong bảng mà không sử dụng chỉ mục. Trên các bảng lớn với bộ lọc chọn lọc, điều này thường chỉ ra thiếu một chỉ mục phù hợp. Tuy nhiên, đối với các bảng nhỏ hoặc các truy vấn trả về một phần lớn dữ liệu, Seq Scan có thể hiệu quả hơn Index Scan.

### #180. Loại chỉ mục nào phù hợp nhất cho các truy vấn với toán tử so sánh (<, >, BETWEEN)?
**Mức độ:** `Mid-level`

Chỉ mục B-tree tối ưu cho các toán tử so sánh vì nó duy trì dữ liệu theo thứ tự sắp xếp, cho phép quét phạm vi hiệu quả. Tìm kiếm bằng, không bằng, và phạm vi (BETWEEN, <, >) đều được hưởng lợi từ cấu trúc cây cân bằng này. Đó là chỉ mục mặc định trong hầu hết các cơ sở dữ liệu vì những lý do này.

### #181. Loại chỉ mục nào được khuyến nghị cho tìm kiếm full-text hoặc các cột JSONB?
**Mức độ:** `Mid-level`

Chỉ mục GIN (Generalized Inverted Index) được tối ưu hóa cho các kiểu dữ liệu chứa nhiều giá trị, chẳng hạn như mảng, JSONB và tsvector cho tìm kiếm full-text. Nó lưu trữ một danh sách đảo ngược trong đó mỗi giá trị trỏ đến các hàng chứa nó, cho phép tìm kiếm hiệu quả trên các phần tử riêng lẻ.

### #182. Lợi thế chính của việc phân vùng bảng cho các truy vấn phân tích là gì?
**Mức độ:** `Mid-level`

Partition pruning cho phép trình tối ưu hóa tự động loại trừ các phân vùng không liên quan khi thực thi truy vấn. Nếu truy vấn lọc trên cột phân vùng (ví dụ: ngày), chỉ các phân vùng khớp được quét, giảm đáng kể khối lượng dữ liệu đọc và cải thiện hiệu suất cho các truy vấn phân tích trên các bảng lớn.

### #183. Chiến lược phân vùng nào nên sử dụng cho dữ liệu chuỗi thời gian (log, sự kiện)?
**Mức độ:** `Mid-level`

Phân vùng range trên cột date/timestamp là lý tưởng cho dữ liệu chuỗi thời gian. Nó cho phép partition pruning hiệu quả cho các truy vấn lọc theo giai đoạn, tạo điều kiện thuận lợi cho quản lý vòng đời dữ liệu (xóa các phân vùng cũ) và phù hợp tự nhiên với các mẫu truy cập điển hình của phân tích dựa trên thời gian.

### #184. Mệnh đề nào được sử dụng để xác định frame chính xác của các hàng trong window function?
**Mức độ:** `Mid-level`

Mệnh đề ROWS BETWEEN cho phép định nghĩa chính xác ranh giới của cửa sổ tính toán. Ví dụ, ROWS BETWEEN 2 PRECEDING AND CURRENT ROW bao gồm 2 hàng trước và hàng hiện tại. Mệnh đề này cung cấp kiểm soát tinh tế cho moving average, rolling sum hoặc bất kỳ tổng hợp nào trên một cửa sổ hàng cụ thể.

### #185. Sự khác biệt giữa ROWS và RANGE trong đặc tả window frame là gì?
**Mức độ:** `Mid-level`

ROWS đếm các hàng vật lý bất kể giá trị của chúng, trong khi RANGE xem các hàng có giá trị bằng nhau là một nhóm. Với ROWS BETWEEN 1 PRECEDING AND CURRENT ROW, chính xác 2 hàng được bao gồm. Với RANGE, tất cả các hàng có cùng giá trị với hàng trước sẽ được bao gồm, có thể dẫn đến số lượng hàng thay đổi.

### #186. Làm thế nào để xác định các vấn đề thống kê lỗi thời trong kế hoạch thực thi EXPLAIN ANALYZE?
**Mức độ:** `Mid-level`

Sự khác biệt đáng kể giữa số hàng ước tính và số hàng thực tế trong EXPLAIN ANALYZE chỉ ra thống kê lỗi thời. Ví dụ, nếu ước tính là 100 hàng nhưng thực tế là 10000 hàng, trình tối ưu hóa đã chọn kế hoạch dưới mức tối ưu dựa trên ước tính sai. Giải pháp là chạy ANALYZE trên bảng để cập nhật thống kê.

### #187. Window function nào lấy giá trị đầu tiên của một phân vùng?
**Mức độ:** `Mid-level`

FIRST_VALUE() trả về giá trị đầu tiên trong cửa sổ được sắp xếp của phân vùng. Nó thường được sử dụng với OVER (PARTITION BY ... ORDER BY ...) để lấy giá trị tham chiếu, chẳng hạn như lần mua đầu tiên của khách hàng hoặc phép đo đầu tiên trong chuỗi thời gian. LAST_VALUE() làm ngược lại nhưng cần chú ý cẩn thận đến định nghĩa window frame.

### #188. Lợi ích của một chỉ mục composite (đa cột) là gì?
**Mức độ:** `Mid-level`

Một chỉ mục composite tối ưu hóa các truy vấn lọc trên nhiều cột đồng thời, đặc biệt khi các cột thường được sử dụng cùng nhau trong các mệnh đề WHERE hoặc JOIN. Thứ tự cột rất quan trọng: chỉ mục hiệu quả cho các truy vấn sử dụng các cột đầu tiên (tiền tố trái). Một chỉ mục trên (a, b, c) có thể sử dụng để lọc trên a, hoặc a và b, hoặc a, b, và c.

### #189. Hàm nào được sử dụng để chia các hàng của phân vùng thành N nhóm bằng nhau?
**Mức độ:** `Mid-level`

NTILE(n) chia các hàng phân vùng thành n nhóm được đánh số từ 1 đến n, phân phối các hàng đều nhất có thể. Nếu số hàng không chia hết cho n, các nhóm đầu tiên chứa thêm một hàng. Hàm này hữu ích cho phân tích phần tư, phần mười hoặc bách phân vị.

### #190. Loại join nào trong kế hoạch thực thi thường hiệu quả nhất để nối một bảng lớn và một bảng nhỏ?
**Mức độ:** `Mid-level`

Hash Join là tối ưu khi một bảng nhỏ hơn đáng kể so với bảng kia. Bảng nhỏ được tải vào bộ nhớ dưới dạng bảng hash, sau đó bảng lớn được quét một lần để tìm các kết quả khớp. Nếu bảng nhỏ vừa với bộ nhớ, chiến lược này tránh đọc nhiều lần và sắp xếp tốn kém.
