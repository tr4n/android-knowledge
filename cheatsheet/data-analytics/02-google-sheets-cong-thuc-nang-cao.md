# 02. Google Sheets - Công thức nâng cao

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#21** (`Junior`) — Hàm nào tìm kiếm một giá trị trong cột đầu tiên của một phạm vi và trả về giá trị tương ứng từ cột khác?
- **#22** (`Junior`) — Trong công thức VLOOKUP(A2, B:D, 3, FALSE), tham số FALSE có nghĩa là gì?
- **#23** (`Junior`) — Hạn chế chính của VLOOKUP so với INDEX/MATCH là gì?
- **#24** (`Junior`) — Sự khác biệt giữa VLOOKUP và HLOOKUP là gì?
- **#25** (`Junior`) — Sự kết hợp INDEX/MATCH hoạt động như thế nào để tra cứu một giá trị?
- **#26** (`Junior`) — Vùng được đặt tên trong Google Sheets là gì và ưu điểm chính của nó là gì?
- **#27** (`Junior`) — Hàm ARRAYFORMULA trong Google Sheets làm gì?
- **#28** (`Junior`) — Cú pháp cơ bản của hàm QUERY trong Google Sheets là gì?
- **#29** (`Junior`) — Cách sử dụng mệnh đề WHERE trong hàm QUERY để lọc dữ liệu?
- **#30** (`Junior`) — Hàm IMPORTRANGE trong Google Sheets làm gì?
- **#31** (`Junior`) — Pivot table trong Google Sheets là gì?
- **#32** (`Junior`) — Cách thêm trường được tính toán trong pivot table Google Sheets?
- **#33** (`Junior`) — Mệnh đề nào của hàm QUERY cho phép nhóm dữ liệu và áp dụng các hàm tổng hợp?
- **#34** (`Junior`) — Cách kết hợp ARRAYFORMULA với VLOOKUP để tự động tra cứu nhiều giá trị?
- **#35** (`Junior`) — Ưu điểm chính nào INDEX/MATCH cung cấp so với VLOOKUP đối với bảng tính lớn?
- **#36** (`Junior`) — Cách sử dụng mệnh đề PIVOT trong hàm QUERY để chuyển đổi dữ liệu?
- **#37** (`Junior`) — Sự khác biệt giữa MATCH với tham số 0 và MATCH với tham số 1 là gì?
- **#38** (`Junior`) — Cách xử lý lỗi #N/A do VLOOKUP trả về khi không tìm thấy giá trị?
- **#39** (`Junior`) — Trong trường hợp nào nên sử dụng IMPORTRANGE thay vì hợp nhất dữ liệu trong một tệp duy nhất?
- **#40** (`Junior`) — Cách kết hợp QUERY với IMPORTRANGE để truy vấn dữ liệu từ một tệp khác?

---

## Câu hỏi & Câu trả lời nhanh

### #21. Hàm nào tìm kiếm một giá trị trong cột đầu tiên của một phạm vi và trả về giá trị tương ứng từ cột khác?
**Mức độ:** `Junior`

VLOOKUP (Vertical Lookup) tìm kiếm một giá trị trong cột đầu tiên của một phạm vi dữ liệu và trả về giá trị tương ứng từ một cột được chỉ định. Cú pháp là VLOOKUP(search_key, range, column_index, is_sorted). Hàm này là một trong những hàm được sử dụng phổ biến nhất để tham chiếu chéo dữ liệu giữa các bảng khác nhau trong Google Sheets.

### #22. Trong công thức VLOOKUP(A2, B:D, 3, FALSE), tham số FALSE có nghĩa là gì?
**Mức độ:** `Junior`

Tham số cuối cùng của VLOOKUP cho biết loại khớp. FALSE có nghĩa là tìm kiếm phải tìm thấy một khớp chính xác. Nếu không tìm thấy giá trị chính xác, công thức trả về lỗi #N/A. Với TRUE (hoặc bỏ qua), VLOOKUP sử dụng khớp gần đúng, yêu cầu dữ liệu phải được sắp xếp theo thứ tự tăng dần.

### #23. Hạn chế chính của VLOOKUP so với INDEX/MATCH là gì?
**Mức độ:** `Junior`

VLOOKUP chỉ có thể tìm kiếm trong cột đầu tiên của phạm vi được chỉ định và trả về giá trị ở bên phải. Nếu cột tra cứu nằm bên phải cột kết quả, VLOOKUP không hoạt động. INDEX/MATCH không có hạn chế này và có thể tìm kiếm theo bất kỳ hướng nào, làm cho nó trở thành sự kết hợp linh hoạt hơn.

### #24. Sự khác biệt giữa VLOOKUP và HLOOKUP là gì?
**Mức độ:** `Junior`

VLOOKUP (Vertical Lookup) tìm kiếm một giá trị trong cột đầu tiên của một phạm vi và trả về một giá trị từ cùng một hàng. HLOOKUP (Horizontal Lookup) tìm kiếm trong hàng đầu tiên của một phạm vi và trả về một giá trị từ cùng một cột. Lựa chọn phụ thuộc vào hướng dữ liệu: dọc cho VLOOKUP, ngang cho HLOOKUP.

### #25. Sự kết hợp INDEX/MATCH hoạt động như thế nào để tra cứu một giá trị?
**Mức độ:** `Junior`

INDEX trả về giá trị của một ô tại một vị trí nhất định (hàng, cột) trong một phạm vi. MATCH trả về vị trí của một giá trị được tìm kiếm trong một phạm vi một chiều. Bằng cách kết hợp cả hai, MATCH tìm vị trí của khóa tìm kiếm, sau đó INDEX sử dụng vị trí đó để trả về giá trị tương ứng từ một cột khác.

### #26. Vùng được đặt tên trong Google Sheets là gì và ưu điểm chính của nó là gì?
**Mức độ:** `Junior`

Vùng được đặt tên cho phép gán một tên mô tả cho một phạm vi ô (ví dụ: đặt tên B2:B100 là "Doanh thu"). Ưu điểm chính là khả năng đọc của công thức: thay vì các tham chiếu như B2:B100, tên được sử dụng, làm cho công thức dễ hiểu và dễ bảo trì hơn, đặc biệt trong các trang tính phức tạp.

### #27. Hàm ARRAYFORMULA trong Google Sheets làm gì?
**Mức độ:** `Junior`

ARRAYFORMULA áp dụng một công thức cho toàn bộ phạm vi ô trong một mục nhập duy nhất, thay vì sao chép từng hàng. Ví dụ, ARRAYFORMULA(A2:A*B2:B) nhân mỗi giá trị trong cột A với giá trị tương ứng trong cột B, tự động điền tất cả các hàng. Điều này đơn giản hóa việc bảo trì và cải thiện hiệu suất.

### #28. Cú pháp cơ bản của hàm QUERY trong Google Sheets là gì?
**Mức độ:** `Junior`

Hàm QUERY sử dụng cú pháp QUERY(data, query, headers). Tham số query sử dụng Google Visualization API Query Language, lấy cảm hứng từ SQL. Ví dụ, QUERY(A1:D100, "SELECT A, SUM(D) GROUP BY A") cho phép nhóm và tổng hợp dữ liệu trực tiếp trong trang tính mà không cần cơ sở dữ liệu bên ngoài.

### #29. Cách sử dụng mệnh đề WHERE trong hàm QUERY để lọc dữ liệu?
**Mức độ:** `Junior`

Trong QUERY, mệnh đề WHERE lọc các hàng dựa trên một điều kiện. Các cột được tham chiếu bằng chữ cái (Col A, Col B, v.v.). Ví dụ, QUERY(A1:D, "SELECT A, B WHERE C > 100") trả về cột A và B chỉ cho các hàng mà cột C vượt quá 100. Nhiều điều kiện có thể được kết hợp với AND và OR.

### #30. Hàm IMPORTRANGE trong Google Sheets làm gì?
**Mức độ:** `Junior`

IMPORTRANGE nhập một phạm vi ô từ một tệp Google Sheets khác. Cú pháp là IMPORTRANGE(spreadsheet_url, range). Khi sử dụng lần đầu, cần có ủy quyền truy cập. Hàm này rất cần thiết để tập trung dữ liệu từ nhiều tệp vào một dashboard duy nhất.

### #31. Pivot table trong Google Sheets là gì?
**Mức độ:** `Junior`

Pivot table là một công cụ phân tích tự động tóm tắt, sắp xếp lại và tổng hợp các tập dữ liệu lớn. Nó cho phép nhóm dữ liệu theo danh mục (hàng/cột), áp dụng các hàm tổng hợp (tổng, trung bình, đếm) và lọc kết quả động. Đây là một trong những công cụ mạnh mẽ nhất cho việc khám phá dữ liệu.

### #32. Cách thêm trường được tính toán trong pivot table Google Sheets?
**Mức độ:** `Junior`

Trong trình chỉnh sửa pivot table của Google Sheets, có thể thêm trường được tính toán thông qua tùy chọn "Thêm" rồi "Trường được tính toán" trong bảng cấu hình. Trường được tính toán cho phép tạo các chỉ số mới bằng cách kết hợp các cột hiện có với các phép toán toán học, trực tiếp trong pivot table mà không sửa đổi dữ liệu nguồn.

### #33. Mệnh đề nào của hàm QUERY cho phép nhóm dữ liệu và áp dụng các hàm tổng hợp?
**Mức độ:** `Junior`

Mệnh đề GROUP BY trong QUERY nhóm các hàng có giá trị giống nhau trong một hoặc nhiều cột, sau đó cho phép áp dụng các hàm tổng hợp như SUM, COUNT, AVG, MAX hoặc MIN trên các cột khác. Ví dụ, QUERY(A:C, "SELECT A, SUM(C) GROUP BY A") tính tổng C cho mỗi giá trị duy nhất của A.

### #34. Cách kết hợp ARRAYFORMULA với VLOOKUP để tự động tra cứu nhiều giá trị?
**Mức độ:** `Junior`

Bằng cách bọc VLOOKUP trong ARRAYFORMULA, việc tra cứu tự động áp dụng cho toàn bộ một cột. Ví dụ, ARRAYFORMULA(VLOOKUP(A2:A, Data!A:B, 2, FALSE)) áp dụng VLOOKUP cho mỗi ô từ A2 đến giá trị cuối cùng. Điều này tránh việc sao chép thủ công công thức trên mỗi hàng và tự động cập nhật.

### #35. Ưu điểm chính nào INDEX/MATCH cung cấp so với VLOOKUP đối với bảng tính lớn?
**Mức độ:** `Junior`

INDEX/MATCH có hiệu suất tốt hơn trên các trang tính lớn vì MATCH chỉ tìm kiếm trong một cột duy nhất (cột khóa), trong khi VLOOKUP tải toàn bộ phạm vi từ cột đầu tiên đến cột kết quả. Ngoài ra, INDEX/MATCH cho phép tìm kiếm sang trái, điều không thể với VLOOKUP, và không bị ảnh hưởng bởi việc chèn hoặc xóa cột.

### #36. Cách sử dụng mệnh đề PIVOT trong hàm QUERY để chuyển đổi dữ liệu?
**Mức độ:** `Junior`

Mệnh đề PIVOT trong QUERY chuyển đổi các giá trị duy nhất từ một cột thành các cột riêng biệt, tạo ra định dạng bảng chéo. Ví dụ, QUERY(A:C, "SELECT A, SUM(C) GROUP BY A PIVOT B") tạo một cột cho mỗi giá trị duy nhất của B, với tổng của C trong mỗi ô. Nó tương đương với pivot table trực tiếp trong một công thức.

### #37. Sự khác biệt giữa MATCH với tham số 0 và MATCH với tham số 1 là gì?
**Mức độ:** `Junior`

MATCH với 0 tìm kiếm khớp chính xác và dữ liệu không cần phải được sắp xếp. MATCH với 1 (hoặc bỏ qua) tìm kiếm giá trị lớn nhất nhỏ hơn hoặc bằng khóa, nhưng dữ liệu phải được sắp xếp theo thứ tự tăng dần. Trong thực tế, chế độ 0 (khớp chính xác) được sử dụng phổ biến nhất cho việc tra cứu dữ liệu trong analytics.

### #38. Cách xử lý lỗi #N/A do VLOOKUP trả về khi không tìm thấy giá trị?
**Mức độ:** `Junior`

Lỗi #N/A từ VLOOKUP có thể được xử lý bằng IFERROR hoặc IFNA. IFERROR(VLOOKUP(...), "Không tìm thấy") trả về "Không tìm thấy" nếu tìm kiếm thất bại, bất kể loại lỗi. IFNA cụ thể hơn và chỉ bắt lỗi #N/A, để các lỗi khác xuất hiện. IFNA được ưu tiên vì cho phép phát hiện các vấn đề tiềm ẩn khác.

### #39. Trong trường hợp nào nên sử dụng IMPORTRANGE thay vì hợp nhất dữ liệu trong một tệp duy nhất?
**Mức độ:** `Junior`

IMPORTRANGE được khuyến nghị khi dữ liệu nguồn được quản lý bởi các nhóm hoặc phòng ban khác nhau, mỗi nhóm có tệp riêng với các quyền cụ thể. Điều này duy trì sự phân tách trách nhiệm trong khi tập trung dữ liệu vào một dashboard. Hợp nhất vào một tệp duy nhất sẽ gây ra vấn đề về quyền và khả năng bảo trì.

### #40. Cách kết hợp QUERY với IMPORTRANGE để truy vấn dữ liệu từ một tệp khác?
**Mức độ:** `Junior`

Có thể sử dụng IMPORTRANGE làm nguồn dữ liệu trong hàm QUERY. Cú pháp là QUERY(IMPORTRANGE(url, range), "SELECT..."). Điều này cho phép lọc, sắp xếp và tổng hợp dữ liệu từ tệp từ xa trực tiếp trong trang tính đích mà không cần nhập toàn bộ dữ liệu. Cần phải cấp ủy quyền truy cập IMPORTRANGE trước.
