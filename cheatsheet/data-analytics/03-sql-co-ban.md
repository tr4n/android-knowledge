# 03. SQL - Cơ bản

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#41** (`Junior`) — Từ khóa SQL nào được sử dụng để truy xuất dữ liệu từ một bảng?
- **#42** (`Junior`) — Từ khóa SQL nào chỉ định bảng để tìm kiếm dữ liệu?
- **#43** (`Junior`) — Truy vấn SELECT * FROM clients trả về cái gì?
- **#44** (`Junior`) — Từ khóa nào được sử dụng để lọc các hàng được trả về bởi một truy vấn SQL?
- **#45** (`Junior`) — Thứ tự đúng của các mệnh đề trong một truy vấn SQL cơ bản là gì?
- **#46** (`Junior`) — Từ khóa nào loại bỏ các bản sao khỏi kết quả truy vấn?
- **#47** (`Junior`) — Làm thế nào để đổi tên một cột trong kết quả của một truy vấn SQL?
- **#48** (`Junior`) — Toán tử nào kiểm tra xem một giá trị có nằm trong một khoảng nhất định hay không?
- **#49** (`Junior`) — Toán tử SQL nào kiểm tra xem một giá trị có thuộc về một danh sách được xác định trước hay không?
- **#50** (`Junior`) — Toán tử nào nên được sử dụng để tìm kiếm các giá trị khớp với một mẫu văn bản?
- **#51** (`Junior`) — Làm thế nào để kiểm tra xem một cột có chứa giá trị NULL trong SQL hay không?
- **#52** (`Junior`) — Từ khóa nào sắp xếp các kết quả của một truy vấn SQL?
- **#53** (`Junior`) — Từ khóa nào giới hạn số lượng hàng được trả về bởi một truy vấn?
- **#54** (`Junior`) — Kết quả của WHERE price BETWEEN 10 AND 50 là gì?
- **#55** (`Junior`) — Ký tự % có nghĩa là gì trong một mẫu LIKE?
- **#56** (`Junior`) — Ký tự _ (gạch dưới) có nghĩa là gì trong một mẫu LIKE?
- **#57** (`Junior`) — Làm thế nào để kết hợp nhiều điều kiện lọc trong một mệnh đề WHERE?
- **#58** (`Junior`) — Thứ tự sắp xếp mặc định của ORDER BY là gì khi không có hướng nào được chỉ định?
- **#59** (`Junior`) — Toán tử nào đảo ngược một điều kiện trong mệnh đề WHERE?
- **#60** (`Junior`) — Sự khác biệt giữa WHERE name = '' và WHERE name IS NULL là gì?
- **#61** (`Junior`) — Làm thế nào để chỉ chọn các cột cụ thể thay vì tất cả với *?
- **#62** (`Junior`) — WHERE city NOT IN ('Paris', 'Lyon', 'Marseille') tạo ra kết quả gì?
- **#63** (`Junior`) — Làm thế nào để sắp xếp các kết quả theo thành phố theo thứ tự bảng chữ cái, sau đó theo ngày đăng ký từ mới nhất đến cũ nhất?
- **#64** (`Junior`) — Toán tử so sánh nào có nghĩa là "không bằng" trong SQL chuẩn?
- **#65** (`Junior`) — Khi nào nên sử dụng DISTINCT trên nhiều cột?

---

## Câu hỏi & Câu trả lời nhanh

### #41. Từ khóa SQL nào được sử dụng để truy xuất dữ liệu từ một bảng?
**Mức độ:** `Junior`

SELECT là từ khóa SQL cơ bản để truy vấn và truy xuất dữ liệu từ một hoặc nhiều bảng. Nó tạo thành cơ sở của mọi truy vấn đọc trong SQL và luôn được theo sau bởi các cột mong muốn hoặc dấu hoa thị (*) để chọn tất cả các cột có sẵn.

### #42. Từ khóa SQL nào chỉ định bảng để tìm kiếm dữ liệu?
**Mức độ:** `Junior`

FROM chỉ định bảng nguồn trong một truy vấn SQL. Nó luôn theo sau SELECT và đứng trước các mệnh đề lọc như WHERE. Không có FROM, truy vấn không biết phải tìm dữ liệu được yêu cầu trong bảng nào.

### #43. Truy vấn SELECT * FROM clients trả về cái gì?
**Mức độ:** `Junior`

Dấu hoa thị (*) là một phím tắt có nghĩa là "tất cả các cột". Kết hợp với FROM clients, truy vấn trả về tất cả các cột và tất cả các hàng từ bảng clients. Điều này hữu ích để khám phá một bảng nhưng không được khuyến khích trong sản xuất vì nó có thể trả về dữ liệu không cần thiết và làm chậm hiệu suất.

### #44. Từ khóa nào được sử dụng để lọc các hàng được trả về bởi một truy vấn SQL?
**Mức độ:** `Junior`

WHERE là mệnh đề lọc chính trong SQL. Nó cho phép chỉ trả về các hàng thỏa mãn một điều kiện nhất định. WHERE được đặt sau FROM và chấp nhận các toán tử so sánh (=, <, >, !=) cũng như các toán tử logic (AND, OR, NOT).

### #45. Thứ tự đúng của các mệnh đề trong một truy vấn SQL cơ bản là gì?
**Mức độ:** `Junior`

Thứ tự cú pháp bắt buộc của một truy vấn SQL cơ bản là: SELECT (cột) → FROM (bảng) → WHERE (bộ lọc) → ORDER BY (sắp xếp) → LIMIT (số kết quả). Thay đổi thứ tự này gây ra lỗi cú pháp. Thứ tự này phản ánh logic đọc: lấy gì, ở đâu, với bộ lọc nào, theo thứ tự nào, bao nhiêu.

### #46. Từ khóa nào loại bỏ các bản sao khỏi kết quả truy vấn?
**Mức độ:** `Junior`

DISTINCT được đặt sau SELECT loại bỏ các hàng trùng lặp khỏi kết quả. Ví dụ, SELECT DISTINCT city FROM clients trả về mỗi thành phố chỉ một lần, ngay cả khi nhiều khách hàng cùng chia sẻ một thành phố. Điều này đặc biệt hữu ích để lấy danh sách các giá trị duy nhất trong một cột.

### #47. Làm thế nào để đổi tên một cột trong kết quả của một truy vấn SQL?
**Mức độ:** `Junior`

Từ khóa AS tạo ra một bí danh, một tên tạm thời cho một cột trong kết quả. Ví dụ, SELECT name AS customer_name FROM clients hiển thị cột name dưới nhãn customer_name. Bí danh không ảnh hưởng đến bảng gốc, nó chỉ sửa đổi cách hiển thị kết quả.

### #48. Toán tử nào kiểm tra xem một giá trị có nằm trong một khoảng nhất định hay không?
**Mức độ:** `Junior`

BETWEEN kiểm tra xem một giá trị có nằm trong một khoảng bao gồm hai đầu hay không. Cú pháp là: column BETWEEN min_value AND max_value. Các giới hạn được bao gồm, có nghĩa là BETWEEN 10 AND 20 trả về các giá trị từ 10 đến 20 bao gồm. Nó hoạt động với số, ngày tháng và văn bản.

### #49. Toán tử SQL nào kiểm tra xem một giá trị có thuộc về một danh sách được xác định trước hay không?
**Mức độ:** `Junior`

Toán tử IN kiểm tra xem một giá trị có khớp với một trong các giá trị trong một danh sách hay không. Ví dụ, WHERE country IN ('France', 'Belgium', 'Switzerland') trả về các hàng có quốc gia là một trong ba. Đây là một lựa chọn dễ đọc hơn so với một loạt các điều kiện OR liên kết.

### #50. Toán tử nào nên được sử dụng để tìm kiếm các giá trị khớp với một mẫu văn bản?
**Mức độ:** `Junior`

LIKE cho phép tìm kiếm khớp mẫu (pattern matching) trong các cột văn bản. Ký tự % thay thế không hoặc nhiều ký tự, và _ thay thế chính xác một ký tự. Ví dụ, WHERE name LIKE 'Mar%' trả về Martin, Marie, Marc. Nó cần thiết cho tìm kiếm một phần.

### #51. Làm thế nào để kiểm tra xem một cột có chứa giá trị NULL trong SQL hay không?
**Mức độ:** `Junior`

Trong SQL, NULL đại diện cho sự vắng mặt của giá trị. Bạn không thể sử dụng = hoặc != để kiểm tra NULL vì NULL không phải là một giá trị thông thường. Bạn phải sử dụng IS NULL để phát hiện các giá trị bị thiếu và IS NOT NULL cho các giá trị hiện diện. Viết WHERE column = NULL là một lỗi phổ biến của người mới bắt đầu.

### #52. Từ khóa nào sắp xếp các kết quả của một truy vấn SQL?
**Mức độ:** `Junior`

ORDER BY sắp xếp các kết quả theo một hoặc nhiều cột. Theo mặc định, sắp xếp là tăng dần (ASC). Để sắp xếp giảm dần, thêm DESC sau tên cột. Có thể sắp xếp trên nhiều cột được phân tách bằng dấu phẩy, với ưu tiên sắp xếp đi từ trái sang phải.

### #53. Từ khóa nào giới hạn số lượng hàng được trả về bởi một truy vấn?
**Mức độ:** `Junior`

LIMIT hạn chế số lượng hàng được trả về bởi một truy vấn. Ví dụ, LIMIT 10 chỉ trả về 10 hàng đầu tiên. Nó đặc biệt hữu ích để khám phá các bảng lớn mà không tải tất cả dữ liệu, hoặc để phân trang. LIMIT luôn được đặt cuối cùng trong truy vấn.

### #54. Kết quả của WHERE price BETWEEN 10 AND 50 là gì?
**Mức độ:** `Junior`

BETWEEN bao gồm cả hai giới hạn. Do đó, WHERE price BETWEEN 10 AND 50 trả về tất cả các hàng có giá lớn hơn hoặc bằng 10 VÀ nhỏ hơn hoặc bằng 50. Nó tương đương với việc viết WHERE price >= 10 AND price <= 50, nhưng dễ đọc và ngắn gọn hơn.

### #55. Ký tự % có nghĩa là gì trong một mẫu LIKE?
**Mức độ:** `Junior`

Trong một mẫu LIKE, ký hiệu phần trăm (%) thay thế không, một hoặc nhiều ký tự. Ví dụ, '%son' tìm thấy Johnson, Wilson, son. Mẫu '%art%' tìm thấy Martin, Carter, Artisan. Đây là ký tự đại diện được sử dụng phổ biến nhất với LIKE cho các tìm kiếm văn bản linh hoạt.

### #56. Ký tự _ (gạch dưới) có nghĩa là gì trong một mẫu LIKE?
**Mức độ:** `Junior`

Ký tự _ trong một mẫu LIKE thay thế chính xác một ký tự duy nhất. Ví dụ, WHERE name LIKE 'M_rc' trả về Marc nhưng không phải Mercier. Không giống như % thay thế không hoặc nhiều ký tự, _ bị giới hạn nghiêm ngặt ở một ký tự duy nhất, cho phép tìm kiếm rất chính xác dựa trên độ dài văn bản.

### #57. Làm thế nào để kết hợp nhiều điều kiện lọc trong một mệnh đề WHERE?
**Mức độ:** `Junior`

Toán tử AND và OR kết hợp các điều kiện trong WHERE. AND yêu cầu tất cả các điều kiện đều đúng đồng thời, trong khi OR yêu cầu ít nhất một điều kiện đúng. AND có ưu tiên hơn OR trong đánh giá, vì vậy việc sử dụng dấu ngoặc đơn được khuyến nghị để làm rõ các kết hợp phức tạp.

### #58. Thứ tự sắp xếp mặc định của ORDER BY là gì khi không có hướng nào được chỉ định?
**Mức độ:** `Junior`

Theo mặc định, ORDER BY sắp xếp các kết quả theo thứ tự tăng dần (ASC), nghĩa là từ nhỏ nhất đến lớn nhất đối với số, A đến Z đối với văn bản và từ cũ nhất đến mới nhất đối với ngày tháng. Do đó không cần phải viết ASC một cách rõ ràng, nhưng DESC luôn phải được chỉ định cho việc sắp xếp giảm dần.

### #59. Toán tử nào đảo ngược một điều kiện trong mệnh đề WHERE?
**Mức độ:** `Junior`

Toán tử NOT đảo ngược kết quả của một điều kiện. Nó có thể được kết hợp với các toán tử khác: NOT IN để loại trừ một danh sách các giá trị, NOT LIKE để loại trừ một mẫu, NOT BETWEEN để loại trừ một khoảng, IS NOT NULL cho các giá trị không null. Đây là một công cụ thiết yếu cho các bộ lọc loại trừ.

### #60. Sự khác biệt giữa WHERE name = '' và WHERE name IS NULL là gì?
**Mức độ:** `Junior`

Một chuỗi rỗng ('') là một giá trị hiện có với độ dài bằng không, trong khi NULL đại diện cho sự vắng mặt hoàn toàn của giá trị. Cột có chứa dữ liệu (ngay cả khi trống) hoặc không có gì cả. Sự phân biệt này là cơ bản trong SQL vì các phép toán trên NULL tạo ra NULL (lan truyền NULL), điều này không xảy ra với chuỗi rỗng.

### #61. Làm thế nào để chỉ chọn các cột cụ thể thay vì tất cả với *?
**Mức độ:** `Junior`

Chỉ cần liệt kê các tên cột mong muốn sau SELECT, được phân tách bằng dấu phẩy. Ví dụ, SELECT name, email, city FROM clients chỉ trả về ba cột đó. Đây là một thực hành tốt nhất trong sản xuất vì nó giảm lượng dữ liệu được chuyển và cải thiện hiệu suất truy vấn.

### #62. WHERE city NOT IN ('Paris', 'Lyon', 'Marseille') tạo ra kết quả gì?
**Mức độ:** `Junior`

NOT IN loại trừ các hàng có giá trị cột khớp với bất kỳ phần tử nào trong danh sách. Ở đây, chỉ các hàng mà thành phố không phải là Paris, Lyon, hay Marseille được trả về. Lưu ý: nếu cột chứa NULL, các hàng đó cũng sẽ không được trả về vì bất kỳ phép so sánh nào với NULL đều cho kết quả không xác định.

### #63. Làm thế nào để sắp xếp các kết quả theo thành phố theo thứ tự bảng chữ cái, sau đó theo ngày đăng ký từ mới nhất đến cũ nhất?
**Mức độ:** `Junior`

ORDER BY chấp nhận nhiều cột với các hướng sắp xếp khác nhau. Cột đầu tiên có mức ưu tiên cao nhất. Ở đây, ORDER BY city ASC, registration_date DESC sắp xếp đầu tiên theo thành phố theo thứ tự bảng chữ cái, sau đó trong cùng một thành phố, theo ngày từ mới nhất đến cũ nhất. ASC là mặc định, nó có thể được bỏ qua.

### #64. Toán tử so sánh nào có nghĩa là "không bằng" trong SQL chuẩn?
**Mức độ:** `Junior`

Trong SQL chuẩn, toán tử <> (nhỏ hơn-lớn hơn) có nghĩa là "không bằng". Toán tử != cũng được chấp nhận bởi hầu hết các hệ thống quản lý cơ sở dữ liệu như MySQL, PostgreSQL và BigQuery, nhưng <> là cú pháp tuân thủ chuẩn ANSI SQL và đảm bảo tính khả chuyển giữa các cơ sở dữ liệu khác nhau.

### #65. Khi nào nên sử dụng DISTINCT trên nhiều cột?
**Mức độ:** `Junior`

SELECT DISTINCT trên nhiều cột trả về các kết hợp duy nhất của các cột đó. Ví dụ, SELECT DISTINCT city, country FROM clients trả về mỗi cặp thành phố-quốc gia chỉ một lần. Điều này khác với DISTINCT trên một cột duy nhất chỉ xem xét các giá trị duy nhất của cột đó. Nó hữu ích để xác định các kết hợp riêng biệt trong một tập dữ liệu.
