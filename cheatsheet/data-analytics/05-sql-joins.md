# 05. SQL - Joins

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#86** (`Junior`) — Loại join nào chỉ trả về các hàng có khớp ở cả hai bảng?
- **#87** (`Junior`) — Từ khóa nào được dùng để chỉ định điều kiện khớp giữa hai bảng trong một join?
- **#88** (`Junior`) — LEFT JOIN trả về gì khi một hàng từ bảng bên trái không có khớp ở bảng bên phải?
- **#89** (`Junior`) — Sự khác biệt chính giữa LEFT JOIN và RIGHT JOIN là gì?
- **#90** (`Junior`) — CROSS JOIN tạo ra kết quả gì?
- **#91** (`Junior`) — FULL OUTER JOIN trả về gì so với INNER JOIN?
- **#92** (`Junior`) — Self join là gì và khi nào nên dùng?
- **#93** (`Junior`) — Làm thế nào để tìm khách hàng chưa bao giờ đặt hàng bằng cách dùng join?
- **#94** (`Junior`) — Điều gì xảy ra khi thực hiện join trên các cột chứa giá trị NULL?
- **#95** (`Junior`) — Cú pháp đúng để join ba bảng lại với nhau trong một truy vấn duy nhất là gì?
- **#96** (`Junior`) — Vai trò của từ khóa USING trong một SQL join là gì?
- **#97** (`Junior`) — Tại sao việc dùng alias bảng khi thực hiện nhiều join lại quan trọng?
- **#98** (`Junior`) — Nên dùng loại join nào để lấy danh sách tất cả các sản phẩm với danh mục của chúng, bao gồm cả sản phẩm chưa được phân loại và danh mục trống?
- **#99** (`Junior`) — Điều gì xảy ra khi một join tạo ra nhiều khớp cho một hàng duy nhất?
- **#100** (`Junior`) — Sự khác biệt giữa đặt một điều kiện trong mệnh đề ON so với mệnh đề WHERE của một LEFT JOIN là gì?
- **#101** (`Junior`) — Làm thế nào để xác định các bản ghi có trong bảng A nhưng thiếu trong bảng B bằng cách dùng join?
- **#102** (`Junior`) — Trong trường hợp nào CROSS JOIN có thể hữu ích trong phân tích dữ liệu?
- **#103** (`Junior`) — Làm thế nào để join hai bảng trên nhiều cột cùng lúc?
- **#104** (`Junior`) — Vấn đề gì có thể xảy ra khi join bảng fact với hai bảng dimension không liên quan đến nhau?
- **#105** (`Junior`) — Làm thế nào để mô phỏng FULL OUTER JOIN trong một DBMS không hỗ trợ nó nguyên bản (như MySQL)?

---

## Câu hỏi & Câu trả lời nhanh

### #86. Loại join nào chỉ trả về các hàng có khớp ở cả hai bảng?
**Mức độ:** `Junior`

INNER JOIN chỉ trả về các hàng mà điều kiện join được thỏa mãn ở cả hai bảng. Các hàng không có khớp ở bất kỳ bảng nào sẽ bị loại khỏi kết quả. Đây là loại join phổ biến nhất trong SQL vì nó đảm bảo mỗi hàng trong kết quả chứa dữ liệu đầy đủ từ cả hai bảng.

### #87. Từ khóa nào được dùng để chỉ định điều kiện khớp giữa hai bảng trong một join?
**Mức độ:** `Junior`

Từ khóa ON định nghĩa điều kiện khớp giữa các cột của hai bảng trong khi join. Cú pháp chuẩn là SELECT ... FROM table1 JOIN table2 ON table1.column = table2.column. Cũng có thể dùng USING khi các cột join có cùng tên ở cả hai bảng, nhưng ON vẫn là hình thức linh hoạt và phổ quát nhất.

### #88. LEFT JOIN trả về gì khi một hàng từ bảng bên trái không có khớp ở bảng bên phải?
**Mức độ:** `Junior`

LEFT JOIN giữ tất cả các hàng từ bảng bên trái, bất kể chúng có khớp ở bảng bên phải hay không. Khi không có khớp, các cột từ bảng bên phải được điền giá trị NULL. Hành vi này đặc biệt hữu ích để xác định các bản ghi mồ côi hoặc đảm bảo không có dữ liệu nào từ bảng chính bị mất trong quá trình join.

### #89. Sự khác biệt chính giữa LEFT JOIN và RIGHT JOIN là gì?
**Mức độ:** `Junior`

Sự khác biệt giữa LEFT JOIN và RIGHT JOIN nằm ở bảng tham chiếu nào có tất cả các hàng được giữ lại. LEFT JOIN giữ tất cả các hàng từ bảng bên trái (được nhắc đến trước JOIN), trong khi RIGHT JOIN giữ tất cả các hàng từ bảng bên phải (được nhắc đến sau JOIN). Trên thực tế, một RIGHT JOIN luôn có thể được viết lại thành LEFT JOIN bằng cách đảo ngược thứ tự bảng, đó là lý do LEFT JOIN được dùng phổ biến hơn nhiều.

### #90. CROSS JOIN tạo ra kết quả gì?
**Mức độ:** `Junior`

CROSS JOIN tạo ra tích Descartes của cả hai bảng, nghĩa là nó kết hợp mọi hàng từ bảng đầu tiên với mọi hàng từ bảng thứ hai. Nếu bảng A có 10 hàng và bảng B có 5 hàng, kết quả sẽ chứa 50 hàng (10 x 5). Loại join này không dùng điều kiện ON. Nó hữu ích để tạo tất cả các tổ hợp có thể, ví dụ tạo lịch kết hợp ngày và sản phẩm.

### #91. FULL OUTER JOIN trả về gì so với INNER JOIN?
**Mức độ:** `Junior`

FULL OUTER JOIN trả về tất cả các hàng từ cả hai bảng, bất kể có khớp hay không. Các hàng không có khớp ở bảng kia có giá trị NULL cho các cột bị thiếu. Khác với INNER JOIN chỉ giữ các khớp, FULL OUTER JOIN cho phép xem tất cả dữ liệu từ cả hai bảng và xác định các bản ghi chỉ tồn tại ở một bảng.

### #92. Self join là gì và khi nào nên dùng?
**Mức độ:** `Junior`

Self join là một join của một bảng với chính nó, sử dụng các alias khác nhau để phân biệt giữa hai instance của cùng một bảng. Loại join này rất cần thiết để mô hình hóa các mối quan hệ phân cấp trong một bảng duy nhất, chẳng hạn như bảng nhân viên trong đó mỗi nhân viên có một manager_id tham chiếu đến nhân viên khác. Các alias là bắt buộc để tránh bất kỳ sự mơ hồ nào trong tên cột.

### #93. Làm thế nào để tìm khách hàng chưa bao giờ đặt hàng bằng cách dùng join?
**Mức độ:** `Junior`

Để tìm khách hàng không có đơn hàng, dùng LEFT JOIN giữa bảng customers và bảng orders, sau đó lọc với WHERE orders.id IS NULL. LEFT JOIN giữ tất cả khách hàng, bao gồm cả những người không có đơn hàng (có NULL cho các cột đơn hàng). Bộ lọc IS NULL sau đó tách riêng chỉ các khách hàng mồ côi này. Kỹ thuật này rất phổ biến trong phân tích dữ liệu để xác định các phân khúc không hoạt động.

### #94. Điều gì xảy ra khi thực hiện join trên các cột chứa giá trị NULL?
**Mức độ:** `Junior`

Trong SQL, NULL không bằng bất cứ thứ gì, kể cả một NULL khác. Trong khi join, điều kiện NULL = NULL được đánh giá là UNKNOWN (không phải TRUE), vì vậy các hàng có giá trị NULL trong cột join không bao giờ khớp với nhau. Hành vi này tuân theo logic ba giá trị của SQL và có thể gây mất dữ liệu bất ngờ nếu cột join chứa giá trị NULL không được dự đoán.

### #95. Cú pháp đúng để join ba bảng lại với nhau trong một truy vấn duy nhất là gì?
**Mức độ:** `Junior`

Để join ba bảng, hãy nối chuỗi các mệnh đề JOIN với các điều kiện ON tương ứng. Join đầu tiên liên kết bảng A với bảng B, sau đó join thứ hai liên kết kết quả trung gian với bảng C. Mỗi JOIN phải có điều kiện ON riêng. Thứ tự join có thể ảnh hưởng đến tính dễ đọc nhưng công cụ SQL thường tối ưu hóa thứ tự thực thi độc lập với thứ tự được viết.

### #96. Vai trò của từ khóa USING trong một SQL join là gì?
**Mức độ:** `Junior`

Từ khóa USING đơn giản hóa cú pháp join khi các cột khớp có cùng tên chính xác ở cả hai bảng. Thay vì viết ON table1.client_id = table2.client_id, bạn có thể viết USING(client_id). Cột được chỉ định trong USING chỉ xuất hiện một lần trong kết quả, khác với ON nơi nó có thể xuất hiện hai lần. USING được hỗ trợ bởi hầu hết các hệ thống cơ sở dữ liệu quan hệ.

### #97. Tại sao việc dùng alias bảng khi thực hiện nhiều join lại quan trọng?
**Mức độ:** `Junior`

Alias bảng cải thiện khả năng đọc của các truy vấn phức tạp và rất cần thiết để giải quyết sự mơ hồ khi nhiều bảng chia sẻ các tên cột giống nhau. Không có alias, công cụ SQL không thể xác định một cột mơ hồ đến từ bảng nào và trả về lỗi. Ngoài ra, alias rút ngắn việc viết truy vấn, làm cho code dễ bảo trì hơn, đặc biệt trong các join liên quan đến ba bảng trở lên.

### #98. Nên dùng loại join nào để lấy danh sách tất cả các sản phẩm với danh mục của chúng, bao gồm cả sản phẩm chưa được phân loại và danh mục trống?
**Mức độ:** `Junior`

FULL OUTER JOIN là join duy nhất bảo toàn tất cả các hàng từ cả hai bảng. Trong trường hợp này, các sản phẩm không có danh mục sẽ xuất hiện với NULL cho cột danh mục, và các danh mục không có sản phẩm sẽ xuất hiện với NULL cho các cột sản phẩm. Cả LEFT JOIN và RIGHT JOIN đều không đủ một mình vì mỗi cái chỉ bảo toàn các hàng mồ côi từ một bên của mối quan hệ.

### #99. Điều gì xảy ra khi một join tạo ra nhiều khớp cho một hàng duy nhất?
**Mức độ:** `Junior`

Khi một hàng từ bảng A khớp với nhiều hàng trong bảng B, join nhân đôi hàng từ A cho mỗi khớp được tìm thấy trong B. Đây là hành vi chuẩn của bất kỳ SQL join nào. Ví dụ, nếu một khách hàng có 3 đơn hàng, một JOIN giữa customers và orders sẽ tạo ra 3 hàng cho khách hàng đó. Hành vi này có thể làm tăng số lượng hàng kết quả và yêu cầu sự chú ý đặc biệt khi tổng hợp để tránh các tính toán sai.

### #100. Sự khác biệt giữa đặt một điều kiện trong mệnh đề ON so với mệnh đề WHERE của một LEFT JOIN là gì?
**Mức độ:** `Junior`

Trong một LEFT JOIN, một điều kiện trong ON chỉ lọc bảng bên phải trước khi join: các hàng bên trái không khớp vẫn giữ với NULL. Một điều kiện trong WHERE lọc sau khi join: các hàng bên trái không khớp sau đó bị loại bỏ, chuyển đổi hiệu quả LEFT JOIN thành INNER JOIN. Sự phân biệt này rất quan trọng để có được kết quả chính xác, đặc biệt khi phân tích dữ liệu với các bản ghi tùy chọn.

### #101. Làm thế nào để xác định các bản ghi có trong bảng A nhưng thiếu trong bảng B bằng cách dùng join?
**Mức độ:** `Junior`

Kỹ thuật chuẩn là thực hiện LEFT JOIN từ A đến B, sau đó lọc với WHERE B.id IS NULL. Cách tiếp cận này chỉ trả về các hàng từ A không có khớp trong B. Nó tương đương về mặt chức năng với NOT EXISTS hoặc NOT IN, nhưng thường dễ đọc hơn. Trong phân tích dữ liệu, kỹ thuật này được dùng để phát hiện các bất thường, dữ liệu bị thiếu hoặc các phân khúc chưa được bao phủ.

### #102. Trong trường hợp nào CROSS JOIN có thể hữu ích trong phân tích dữ liệu?
**Mức độ:** `Junior`

CROSS JOIN đặc biệt hữu ích để tạo ra tất cả các tổ hợp có thể giữa hai tập dữ liệu, chẳng hạn như kết hợp danh sách ngày với danh sách sản phẩm để tạo khung báo cáo hoàn chỉnh. Điều này sau đó cho phép thực hiện LEFT JOIN với dữ liệu thực tế để xác định các tổ hợp không có giá trị (ngày không có doanh số cho một sản phẩm nhất định). Kỹ thuật này phổ biến trong việc tạo dashboard và báo cáo toàn diện.

### #103. Làm thế nào để join hai bảng trên nhiều cột cùng lúc?
**Mức độ:** `Junior`

Để join trên nhiều cột, dùng toán tử AND trong mệnh đề ON để kết hợp các điều kiện. Ví dụ: ON a.col1 = b.col1 AND a.col2 = b.col2. Tất cả các điều kiện phải được đáp ứng đồng thời để thiết lập một khớp. Loại join tổng hợp này phổ biến khi khóa khớp không phải là một cột đơn lẻ mà là sự kết hợp của nhiều thuộc tính, chẳng hạn như ID quốc gia cộng với ID sản phẩm.

### #104. Vấn đề gì có thể xảy ra khi join bảng fact với hai bảng dimension không liên quan đến nhau?
**Mức độ:** `Junior`

Khi một bảng fact được join với hai bảng dimension độc lập thông qua các khóa khác nhau, kết quả đúng miễn là mỗi join được thực hiện riêng biệt trên bảng fact. Rủi ro xảy ra khi các join tạo ra trùng lặp (quan hệ one-to-many ở cả hai phía), tạo ra một tích Descartes một phần gọi là fan trap. Điều này làm tăng giả tạo các tổng hợp (SUM, COUNT) và yêu cầu xác minh độ chi tiết của kết quả.

### #105. Làm thế nào để mô phỏng FULL OUTER JOIN trong một DBMS không hỗ trợ nó nguyên bản (như MySQL)?
**Mức độ:** `Junior`

Để mô phỏng FULL OUTER JOIN trong MySQL, kết hợp LEFT JOIN và RIGHT JOIN với UNION ALL, thêm điều kiện WHERE để tránh trùng lặp ở RIGHT JOIN. Phần đầu tiên (LEFT JOIN) trả về tất cả các hàng từ bảng bên trái. Phần thứ hai (RIGHT JOIN với WHERE a.id IS NULL) chỉ thêm các hàng bảng bên phải không có khớp. UNION ALL kết hợp cả hai kết quả mà không loại bỏ các trùng lặp hợp pháp.
