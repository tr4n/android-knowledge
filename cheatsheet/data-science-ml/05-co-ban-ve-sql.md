# 05. Cơ bản về SQL

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#84** (`Junior`) — Câu lệnh SQL nào được sử dụng để truy xuất dữ liệu từ bảng?
- **#85** (`Junior`) — Làm thế nào để chọn tất cả các cột từ bảng có tên 'users'?
- **#86** (`Junior`) — Mệnh đề nào được sử dụng để lọc các hàng được trả về bởi truy vấn SELECT?
- **#87** (`Junior`) — Toán tử nào được sử dụng để tìm kiếm một mẫu trong cột văn bản?
- **#88** (`Junior`) — Làm thế nào để sắp xếp kết quả truy vấn theo thứ tự tăng dần trên một cột?
- **#89** (`Junior`) — Hàm tổng hợp nào đếm số lượng hàng?
- **#90** (`Junior`) — Làm thế nào để tính giá trị trung bình của các giá trị trong cột số?
- **#91** (`Junior`) — Mệnh đề nào nhóm các hàng có cùng giá trị?
- **#92** (`Junior`) — Sự khác biệt giữa WHERE và HAVING là gì?
- **#93** (`Junior`) — Làm thế nào để tạo bí danh cho một cột trong kết quả truy vấn?
- **#94** (`Junior`) — Toán tử nào kiểm tra xem một giá trị có nằm trong danh sách các giá trị hay không?
- **#95** (`Junior`) — Làm thế nào để kiểm tra xem một giá trị có nằm giữa hai giới hạn hay không?
- **#96** (`Junior`) — Làm thế nào để kiểm tra xem một cột có chứa giá trị NULL hay không?
- **#97** (`Junior`) — Hàm nào trả về giá trị lớn nhất trong một cột?
- **#98** (`Junior`) — Làm thế nào để giới hạn số lượng hàng được trả về bởi một truy vấn?
- **#99** (`Junior`) — Làm thế nào để loại bỏ các bản trùng lặp trong kết quả truy vấn?
- **#100** (`Junior`) — Thứ tự thực thi của các mệnh đề trong truy vấn SELECT là gì?
- **#101** (`Junior`) — Làm thế nào để sử dụng truy vấn con trong mệnh đề WHERE?
- **#102** (`Junior`) — Làm thế nào để kết hợp kết quả từ hai truy vấn SELECT?
- **#103** (`Junior`) — Hàm nào thay thế giá trị NULL bằng giá trị mặc định?

---

## Câu hỏi & Câu trả lời nhanh

### #84. Câu lệnh SQL nào được sử dụng để truy xuất dữ liệu từ bảng?
**Mức độ:** `Junior`

Câu lệnh SELECT là lệnh cơ bản để đọc dữ liệu từ cơ sở dữ liệu quan hệ. Nó cho phép chỉ định cột nào cần truy xuất và từ bảng nào. Đây là câu lệnh đầu tiên mà mọi nhà phát triển học trong SQL vì nó là cơ sở của tất cả các truy vấn đọc.

### #85. Làm thế nào để chọn tất cả các cột từ bảng có tên 'users'?
**Mức độ:** `Junior`

Ký tự dấu sao (*) là một lối tắt có nghĩa là tất cả các cột. Cú pháp SELECT * FROM users trả về mọi cột từ bảng. Mặc dù thuận tiện cho việc khám phá, việc đặt tên rõ ràng các cột được khuyến nghị trong môi trường sản xuất vì lý do hiệu suất và tính rõ ràng.

### #86. Mệnh đề nào được sử dụng để lọc các hàng được trả về bởi truy vấn SELECT?
**Mức độ:** `Junior`

Mệnh đề WHERE cho phép chỉ định các điều kiện mà các hàng phải thỏa mãn để được đưa vào kết quả. Nó áp dụng trước bất kỳ phép tổng hợp nào và chấp nhận các toán tử so sánh (=, <, >, !=), toán tử logic (AND, OR, NOT) và các vị từ đặc biệt (LIKE, IN, BETWEEN).

### #87. Toán tử nào được sử dụng để tìm kiếm một mẫu trong cột văn bản?
**Mức độ:** `Junior`

Toán tử LIKE cho phép so khớp mẫu với các ký tự đại diện: % đại diện cho không hoặc nhiều ký tự và _ đại diện cho chính xác một ký tự. Ví dụ, 'A%' tìm bất cứ thứ gì bắt đầu bằng A và 'A_' tìm các chuỗi hai ký tự bắt đầu bằng A.

### #88. Làm thế nào để sắp xếp kết quả truy vấn theo thứ tự tăng dần trên một cột?
**Mức độ:** `Junior`

Mệnh đề ORDER BY sắp xếp kết quả theo một hoặc nhiều cột. Theo mặc định, sắp xếp là tăng dần (ASC), nhưng có thể được chỉ định rõ ràng. Thứ tự giảm dần sử dụng DESC. Nhiều cột có thể được kết hợp với các thứ tự sắp xếp khác nhau.

### #89. Hàm tổng hợp nào đếm số lượng hàng?
**Mức độ:** `Junior`

Hàm COUNT() đếm số lượng hàng. COUNT(*) đếm tất cả các hàng bao gồm các hàng có giá trị NULL, trong khi COUNT(cột) chỉ đếm các giá trị không phải NULL trong cột đó. Đây là một trong những hàm tổng hợp được sử dụng phổ biến nhất trong phân tích dữ liệu.

### #90. Làm thế nào để tính giá trị trung bình của các giá trị trong cột số?
**Mức độ:** `Junior`

Hàm AVG() tính trung bình cộng của các giá trị không phải NULL trong cột số. Các giá trị NULL tự động bị loại khỏi tính toán. Để bao gồm NULL như số 0, phải sử dụng COALESCE hoặc IFNULL trước khi áp dụng AVG.

### #91. Mệnh đề nào nhóm các hàng có cùng giá trị?
**Mức độ:** `Junior`

Mệnh đề GROUP BY nhóm các hàng có cùng giá trị trong các cột được chỉ định. Nó thường được sử dụng với các hàm tổng hợp (COUNT, SUM, AVG, v.v.) để tính toán thống kê theo nhóm. Tất cả các cột không tổng hợp trong SELECT phải xuất hiện trong GROUP BY.

### #92. Sự khác biệt giữa WHERE và HAVING là gì?
**Mức độ:** `Junior`

WHERE lọc các hàng trước khi nhóm (GROUP BY), trong khi HAVING lọc các nhóm sau khi tổng hợp. WHERE không thể sử dụng các hàm tổng hợp, trong khi HAVING được thiết kế đặc biệt để lọc trên các kết quả tổng hợp như COUNT(*) > 5 hoặc AVG(price) > 100.

### #93. Làm thế nào để tạo bí danh cho một cột trong kết quả truy vấn?
**Mức độ:** `Junior`

Từ khóa AS cho phép đặt tên tạm thời (bí danh) cho một cột hoặc biểu thức trong kết quả. Điều này cải thiện khả năng đọc và cho phép đổi tên các biểu thức phức tạp. Từ khóa AS là tùy chọn trong hầu hết các DBMS, nhưng việc sử dụng nó được khuyến nghị để rõ ràng.

### #94. Toán tử nào kiểm tra xem một giá trị có nằm trong danh sách các giá trị hay không?
**Mức độ:** `Junior`

Toán tử IN kiểm tra xem một giá trị có thuộc về một tập hợp giá trị được chỉ định hay không. Đây là một lựa chọn thay thế dễ đọc hơn cho nhiều điều kiện OR. Ví dụ, WHERE status IN ('active', 'pending') tương đương với WHERE status = 'active' OR status = 'pending'.

### #95. Làm thế nào để kiểm tra xem một giá trị có nằm giữa hai giới hạn hay không?
**Mức độ:** `Junior`

Toán tử BETWEEN kiểm tra xem một giá trị có nằm trong một phạm vi bao gồm hay không. BETWEEN a AND b tương đương với >= a AND <= b. Nó hoạt động với số, ngày tháng và chuỗi. Các giới hạn được bao gồm trong phạm vi.

### #96. Làm thế nào để kiểm tra xem một cột có chứa giá trị NULL hay không?
**Mức độ:** `Junior`

NULL biểu thị sự vắng mặt của giá trị và không thể so sánh với các toán tử chuẩn. Phải sử dụng IS NULL hoặc IS NOT NULL. Biểu thức cột = NULL luôn trả về NULL (không đúng cũng không sai) vì NULL không bằng bất cứ thứ gì, ngay cả chính nó.

### #97. Hàm nào trả về giá trị lớn nhất trong một cột?
**Mức độ:** `Junior`

Hàm MAX() trả về giá trị tối đa trong một cột. Nó hoạt động với số, ngày tháng và thậm chí cả chuỗi (thứ tự bảng chữ cái). Giống như các hàm tổng hợp khác, nó bỏ qua các giá trị NULL. Nó có thể được sử dụng với GROUP BY để lấy giá trị tối đa theo nhóm.

### #98. Làm thế nào để giới hạn số lượng hàng được trả về bởi một truy vấn?
**Mức độ:** `Junior`

Mệnh đề LIMIT (MySQL, PostgreSQL, SQLite) hoặc TOP (SQL Server) hạn chế số lượng hàng được trả về. Nó hữu ích cho phân trang hoặc kiểm tra mẫu dữ liệu. LIMIT thường được sử dụng với ORDER BY để có kết quả nhất quán.

### #99. Làm thế nào để loại bỏ các bản trùng lặp trong kết quả truy vấn?
**Mức độ:** `Junior`

Từ khóa DISTINCT sau SELECT loại bỏ các hàng trùng lặp khỏi kết quả. Nó so sánh tất cả các cột được chọn để xác định tính duy nhất. DISTINCT có thể ảnh hưởng đến hiệu suất trên khối lượng lớn vì nó yêu cầu sắp xếp hoặc băm dữ liệu.

### #100. Thứ tự thực thi của các mệnh đề trong truy vấn SELECT là gì?
**Mức độ:** `Junior`

Thứ tự thực thi logic là: FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT. Điều này giải thích tại sao bí danh được định nghĩa trong SELECT không thể được sử dụng trong mệnh đề WHERE, nhưng có thể được sử dụng trong ORDER BY. Hiểu thứ tự này giúp viết các truy vấn chính xác.

### #101. Làm thế nào để sử dụng truy vấn con trong mệnh đề WHERE?
**Mức độ:** `Junior`

Truy vấn con (hoặc truy vấn lồng nhau) là một truy vấn SELECT được đặt trong dấu ngoặc đơn bên trong một truy vấn khác. Nó có thể trả về một giá trị vô hướng, một danh sách hoặc một bảng. Truy vấn con trong WHERE thường được sử dụng với IN, EXISTS hoặc các toán tử so sánh.

### #102. Làm thế nào để kết hợp kết quả từ hai truy vấn SELECT?
**Mức độ:** `Junior`

Toán tử UNION kết hợp kết quả từ hai hoặc nhiều truy vấn SELECT thành một tập duy nhất. UNION tự động loại bỏ các bản trùng lặp, trong khi UNION ALL giữ lại tất cả các bản ghi. Các truy vấn phải có cùng số lượng cột với các kiểu tương thích.

### #103. Hàm nào thay thế giá trị NULL bằng giá trị mặc định?
**Mức độ:** `Junior`

Hàm COALESCE trả về giá trị không phải NULL đầu tiên trong số các tham số của nó. Đây là SQL chuẩn và hoạt động trên tất cả các DBMS. IFNULL (MySQL) và ISNULL (SQL Server) là các giải pháp thay thế độc quyền với hai tham số. COALESCE được ưa chuộng hơn vì nó chấp nhận nhiều tham số.
