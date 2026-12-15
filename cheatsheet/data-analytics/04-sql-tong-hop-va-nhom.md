# 04. SQL - Tổng hợp và nhóm

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#66** (`Junior`) — Hàm SQL nào đếm số hàng trong một bảng?
- **#67** (`Junior`) — Hàm SQL nào tính tổng các giá trị trong một cột số?
- **#68** (`Junior`) — Sự khác biệt giữa COUNT(*) và COUNT(cột) là gì?
- **#69** (`Junior`) — Hàm SQL nào trả về giá trị trung bình của một cột số?
- **#70** (`Junior`) — Vai trò của mệnh đề GROUP BY trong một truy vấn SQL là gì?
- **#71** (`Junior`) — Mệnh đề nào nên được sử dụng để lọc kết quả sau khi tổng hợp với GROUP BY?
- **#72** (`Junior`) — Sự khác biệt giữa WHERE và HAVING trong một truy vấn SQL với GROUP BY là gì?
- **#73** (`Junior`) — Hàm SQL nào trả về giá trị lớn nhất trong một cột?
- **#74** (`Junior`) — Làm thế nào để chỉ đếm các giá trị riêng biệt của một cột?
- **#75** (`Junior`) — Vai trò của hàm COALESCE trong bối cảnh tổng hợp SQL là gì?
- **#76** (`Junior`) — Làm thế nào để sử dụng CASE WHEN bên trong một hàm tổng hợp?
- **#77** (`Junior`) — Điều gì xảy ra nếu một cột trong SELECT không có trong GROUP BY cũng không có trong hàm tổng hợp?
- **#78** (`Junior`) — Làm thế nào để tính phần trăm đơn hàng theo trạng thái bằng cách sử dụng các tổng hợp?
- **#79** (`Junior`) — Thứ tự thực hiện các mệnh đề trong một truy vấn SQL chứa WHERE, GROUP BY và HAVING là gì?
- **#80** (`Junior`) — Làm thế nào để nhóm kết quả theo nhiều cột với GROUP BY?
- **#81** (`Junior`) — Hàm MIN hoạt động như thế nào với các cột kiểu DATE?
- **#82** (`Junior`) — Kết quả của SUM trên một cột chỉ chứa các giá trị NULL là gì?
- **#83** (`Junior`) — Làm thế nào để tạo các danh mục tùy chỉnh với CASE WHEN và sau đó tổng hợp chúng với GROUP BY?
- **#84** (`Junior`) — Làm thế nào để kết hợp nhiều hàm tổng hợp trong cùng một truy vấn?
- **#85** (`Junior`) — Tại sao không thể lồng trực tiếp các hàm tổng hợp như SUM(COUNT(*))?

---

## Câu hỏi & Câu trả lời nhanh

### #66. Hàm SQL nào đếm số hàng trong một bảng?
**Mức độ:** `Junior`

COUNT là hàm tổng hợp SQL đếm số hàng được trả về bởi một truy vấn. COUNT(*) đếm tất cả các hàng bao gồm cả những hàng có giá trị NULL, trong khi COUNT(cột) chỉ đếm các hàng mà cột được chỉ định không phải là NULL.

### #67. Hàm SQL nào tính tổng các giá trị trong một cột số?
**Mức độ:** `Junior`

SUM là hàm tổng hợp cộng tất cả các giá trị không NULL trong một cột số. Nó thường được sử dụng để tính các tổng như doanh thu, số lượng bán ra hoặc bất kỳ giá trị tích lũy nào khác. Nếu tất cả các giá trị đều NULL, SUM trả về NULL.

### #68. Sự khác biệt giữa COUNT(*) và COUNT(cột) là gì?
**Mức độ:** `Junior`

COUNT(*) đếm tất cả các hàng trong kết quả, bao gồm cả những hàng chứa giá trị NULL trong bất kỳ cột nào. COUNT(cột) chỉ đếm các hàng mà cột được chỉ định có giá trị không NULL. Sự khác biệt này rất quan trọng khi phân tích dữ liệu không đầy đủ.

### #69. Hàm SQL nào trả về giá trị trung bình của một cột số?
**Mức độ:** `Junior`

AVG tính trung bình cộng của các giá trị không NULL trong một cột số. Các giá trị NULL bị bỏ qua trong tính toán, nghĩa là trung bình chỉ được tính trên các hàng có giá trị. Để bao gồm NULL dưới dạng số 0, có thể sử dụng COALESCE trước khi áp dụng AVG.

### #70. Vai trò của mệnh đề GROUP BY trong một truy vấn SQL là gì?
**Mức độ:** `Junior`

GROUP BY nhóm các hàng có cùng giá trị trong các cột được chỉ định, cho phép các hàm tổng hợp (COUNT, SUM, AVG, v.v.) được áp dụng riêng cho từng nhóm. Không có GROUP BY, các hàm tổng hợp áp dụng cho toàn bộ tập kết quả như một nhóm duy nhất.

### #71. Mệnh đề nào nên được sử dụng để lọc kết quả sau khi tổng hợp với GROUP BY?
**Mức độ:** `Junior`

HAVING lọc các nhóm được tạo bởi GROUP BY bằng cách áp dụng một điều kiện trên kết quả của một hàm tổng hợp. Không giống như WHERE lọc các hàng riêng lẻ trước khi nhóm, HAVING hoạt động sau các phép tính tổng hợp. Ví dụ, HAVING COUNT(*) > 5 chỉ giữ các nhóm có nhiều hơn 5 hàng.

### #72. Sự khác biệt giữa WHERE và HAVING trong một truy vấn SQL với GROUP BY là gì?
**Mức độ:** `Junior`

WHERE lọc các hàng riêng lẻ trước khi nhóm và không thể chứa các hàm tổng hợp. HAVING lọc các nhóm sau khi nhóm và có thể sử dụng các hàm tổng hợp trong các điều kiện của nó. Thứ tự thực hiện là: WHERE → GROUP BY → HAVING. Sử dụng WHERE khi có thể hiệu quả hơn vì nó giảm dữ liệu trước khi nhóm.

### #73. Hàm SQL nào trả về giá trị lớn nhất trong một cột?
**Mức độ:** `Junior`

MAX trả về giá trị tối đa trong số tất cả các giá trị không NULL trong một cột. Nó hoạt động với các kiểu số, ngày tháng và chuỗi (theo thứ tự bảng chữ cái). Kết hợp với GROUP BY, nó cho phép lấy giá trị tối đa cho mỗi nhóm, chẳng hạn như giá cao nhất cho mỗi danh mục sản phẩm.

### #74. Làm thế nào để chỉ đếm các giá trị riêng biệt của một cột?
**Mức độ:** `Junior`

COUNT(DISTINCT cột) đếm số giá trị duy nhất không NULL trong một cột. Đó là sự kết hợp của hàm COUNT với từ khóa DISTINCT. Ví dụ, COUNT(DISTINCT country) trả về số quốc gia khác nhau có trong bảng, không tính các bản sao hoặc giá trị NULL.

### #75. Vai trò của hàm COALESCE trong bối cảnh tổng hợp SQL là gì?
**Mức độ:** `Junior`

COALESCE trả về giá trị không NULL đầu tiên trong số các đối số của nó. Trong bối cảnh tổng hợp, nó thường được sử dụng để thay thế các giá trị NULL bằng một giá trị mặc định trước hoặc sau khi tổng hợp. Ví dụ, COALESCE(SUM(amount), 0) trả về 0 thay vì NULL nếu không có hàng nào khớp.

### #76. Làm thế nào để sử dụng CASE WHEN bên trong một hàm tổng hợp?
**Mức độ:** `Junior`

CASE WHEN có thể được đặt bên trong một hàm tổng hợp để thực hiện các tổng hợp có điều kiện. Ví dụ, SUM(CASE WHEN status = 'active' THEN 1 ELSE 0 END) đếm số hàng đang hoạt động. Kỹ thuật này cho phép tính toán nhiều số liệu có điều kiện trong một truy vấn mà không cần nhiều truy vấn con.

### #77. Điều gì xảy ra nếu một cột trong SELECT không có trong GROUP BY cũng không có trong hàm tổng hợp?
**Mức độ:** `Junior`

Trong SQL chuẩn, việc đưa một cột vào SELECT mà không có trong GROUP BY cũng không được bọc trong một hàm tổng hợp sẽ gây ra lỗi. Mọi cột trong SELECT phải là một phần của GROUP BY (để xác định nhóm) hoặc được tổng hợp (COUNT, SUM, v.v.). Một số DBMS như MySQL ở chế độ không nghiêm ngặt có thể chấp nhận cú pháp này nhưng trả về một giá trị tùy ý từ nhóm.

### #78. Làm thế nào để tính phần trăm đơn hàng theo trạng thái bằng cách sử dụng các tổng hợp?
**Mức độ:** `Junior`

Để tính phần trăm cho mỗi nhóm, hãy chia COUNT của nhóm cho COUNT tổng. Một cách tiếp cận phổ biến là sử dụng COUNT(*) với CASE WHEN để đếm có điều kiện, sau đó chia cho COUNT tổng. Ví dụ: COUNT(CASE WHEN status = 'delivered' THEN 1 END) * 100.0 / COUNT(*). 100.0 (có dấu thập phân) buộc phép chia số thực thay vì số nguyên.

### #79. Thứ tự thực hiện các mệnh đề trong một truy vấn SQL chứa WHERE, GROUP BY và HAVING là gì?
**Mức độ:** `Junior`

Thứ tự thực hiện logic của một truy vấn SQL là: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY. WHERE đầu tiên lọc các hàng riêng lẻ, sau đó GROUP BY nhóm các hàng còn lại, và cuối cùng HAVING lọc các nhóm. Hiểu thứ tự này là rất quan trọng để viết các truy vấn chính xác và hiệu quả.

### #80. Làm thế nào để nhóm kết quả theo nhiều cột với GROUP BY?
**Mức độ:** `Junior`

GROUP BY chấp nhận nhiều cột được phân tách bằng dấu phẩy. Các hàng sau đó được nhóm theo sự kết hợp duy nhất của tất cả các cột được liệt kê. Ví dụ, GROUP BY country, city tạo một nhóm cho mỗi cặp country-city riêng biệt. Mỗi sự kết hợp duy nhất tạo thành một nhóm trên đó các hàm tổng hợp được tính toán.

### #81. Hàm MIN hoạt động như thế nào với các cột kiểu DATE?
**Mức độ:** `Junior`

MIN hoạt động với các cột kiểu DATE bằng cách trả về ngày sớm nhất (nhỏ nhất theo thứ tự thời gian). Các ngày được so sánh theo thứ tự thời gian, vì vậy MIN(registration_date) trả về ngày đăng ký đầu tiên. Tương tự, MAX(registration_date) trả về ngày gần đây nhất. Các giá trị NULL bị bỏ qua bởi cả hai hàm.

### #82. Kết quả của SUM trên một cột chỉ chứa các giá trị NULL là gì?
**Mức độ:** `Junior`

Khi SUM được áp dụng trên một cột mà tất cả các giá trị đều là NULL, kết quả là NULL, không phải 0. Đây là một cạm bẫy phổ biến trong SQL: các hàm tổng hợp bỏ qua NULL, và nếu không có giá trị không NULL nào, kết quả là NULL. Để trả về 0 trong trường hợp này, nên bọc kết quả bằng COALESCE(SUM(cột), 0).

### #83. Làm thế nào để tạo các danh mục tùy chỉnh với CASE WHEN và sau đó tổng hợp chúng với GROUP BY?
**Mức độ:** `Junior`

CASE WHEN cho phép tạo các danh mục tùy chỉnh trong SELECT, sau đó GROUP BY có thể nhóm kết quả theo các danh mục này. Ví dụ, CASE WHEN age < 18 THEN 'minor' WHEN age < 65 THEN 'adult' ELSE 'senior' END tạo các khoảng tuổi. Bằng cách thêm GROUP BY trên biểu thức CASE này, các tổng hợp theo danh mục tùy chỉnh được nhận.

### #84. Làm thế nào để kết hợp nhiều hàm tổng hợp trong cùng một truy vấn?
**Mức độ:** `Junior`

Nhiều hàm tổng hợp có thể được sử dụng đồng thời trong mệnh đề SELECT của cùng một truy vấn. Ví dụ: SELECT country, COUNT(*) AS nb_customers, SUM(amount) AS total_sales, AVG(amount) AS avg_basket FROM orders GROUP BY country. Mỗi hàm tổng hợp được tính toán độc lập cho mỗi nhóm được định nghĩa bởi GROUP BY.

### #85. Tại sao không thể lồng trực tiếp các hàm tổng hợp như SUM(COUNT(*))?
**Mức độ:** `Junior`

Trong SQL chuẩn, các hàm tổng hợp không thể được lồng trực tiếp vì mỗi hàm hoạt động trên một tập hợp các hàng và trả về một giá trị duy nhất. SUM(COUNT(*)) là không hợp lệ vì COUNT(*) đã tạo ra một kết quả tổng hợp mà không thể được tổng hợp lại ở cùng cấp độ truy vấn. Để đạt được kết quả này, một truy vấn con hoặc CTE phải được sử dụng: trước tiên tính COUNT cho mỗi nhóm, sau đó áp dụng SUM trên kết quả trung gian này.
