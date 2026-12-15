# 26. SQL - Truy Vấn Phân Tích Nâng Cao

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#506** (`Senior`) — Trong phân tích cohort, vai trò chính của ngày tương tác đầu tiên (first touch date) là gì?
- **#507** (`Senior`) — Hàm window nào nên được sử dụng để tính số ngày giữa hoạt động đầu tiên và cuối cùng của người dùng?
- **#508** (`Senior`) — Làm thế nào để xây dựng bảng retention hàng tháng bằng SQL sử dụng các cohort dựa trên tháng đăng ký?
- **#509** (`Senior`) — Để phân tích funnel chuyển đổi 4 bước (truy cập → đăng ký → kích hoạt → mua hàng), phương pháp SQL nào là mạnh mẽ nhất?
- **#510** (`Senior`) — Làm thế nào để tính tỷ lệ churn hàng tháng trong SQL cho cơ sở người đăng ký?
- **#511** (`Senior`) — Sự khác biệt giữa PIVOT và tổng hợp có điều kiện với CASE WHEN để chuyển đổi hàng thành cột là gì?
- **#512** (`Senior`) — Làm thế nào để tính LTV (Lifetime Value) trung bình trên mỗi cohort trong SQL?
- **#513** (`Senior`) — Mục đích chính của lệnh EXPLAIN khi phân tích truy vấn SQL là gì?
- **#514** (`Senior`) — Trong một kế hoạch thực thi, 'Sequential Scan' (Seq Scan) trên một bảng lớn có nghĩa là gì?
- **#515** (`Senior`) — Loại index nào phù hợp nhất để tối ưu hóa truy vấn với mệnh đề WHERE trên cột ngày tháng được lọc thường xuyên?
- **#516** (`Senior`) — Làm thế nào để tính thời gian trung bình giữa các lần mua hàng liên tiếp cho mỗi khách hàng trong SQL?
- **#517** (`Senior`) — Kỹ thuật nào nên được sử dụng để tính tổng cuộn (rolling sum) của doanh số bán hàng trong 7 ngày qua?
- **#518** (`Senior`) — Để tính tỷ lệ đóng góp của mỗi sản phẩm vào tổng doanh thu, phương pháp nào hiệu quả nhất?
- **#519** (`Senior`) — Làm thế nào để xác định các phiên người dùng từ các sự kiện có timestamp với 30 phút không hoạt động xác định một phiên mới?
- **#520** (`Senior`) — Chiến lược tốt nhất để tối ưu hóa truy vấn kết hợp bảng fact lớn với nhiều bảng dimension nhỏ là gì?
- **#521** (`Senior`) — Làm thế nào để tính MRR (Monthly Recurring Revenue) tại một ngày nhất định có tính đến upgrade, downgrade và churn?
- **#522** (`Senior`) — Kỹ thuật nào nên được sử dụng để so sánh hiệu suất của một khoảng thời gian với cùng kỳ năm trước (Year-over-Year)?
- **#523** (`Senior`) — Làm thế nào để sử dụng UNPIVOT (hoặc tương đương) để chuyển đổi các cột chỉ số hàng tháng thành hàng?
- **#524** (`Senior`) — Tác động của một index tổng hợp (nhiều cột) đến hiệu suất của truy vấn với nhiều điều kiện WHERE là gì?
- **#525** (`Senior`) — Làm thế nào để xây dựng phân tích RFM (Recency, Frequency, Monetary) đầy đủ để phân khúc khách hàng trong SQL?

---

## Câu hỏi & Câu trả lời nhanh

### #506. Trong phân tích cohort, vai trò chính của ngày tương tác đầu tiên (first touch date) là gì?
**Mức độ:** `Senior`

Ngày tương tác đầu tiên cho phép nhóm người dùng thành các cohort dựa trên thời điểm họ tương tác lần đầu với sản phẩm. Phân đoạn theo thời gian này rất cần thiết để so sánh hành vi của các nhóm người dùng được thu hút ở các giai đoạn khác nhau và xác định xu hướng hoặc thay đổi hiệu suất theo thời gian.

### #507. Hàm window nào nên được sử dụng để tính số ngày giữa hoạt động đầu tiên và cuối cùng của người dùng?
**Mức độ:** `Senior`

Các hàm FIRST_VALUE và LAST_VALUE với mệnh đề OVER cho phép lấy giá trị đầu tiên và cuối cùng của một cột trong một window được xác định. Kết hợp với DATEDIFF hoặc phép trừ ngày, chúng cho phép tính tuổi thọ hoạt động của người dùng mà không cần nhiều subquery.

### #508. Làm thế nào để xây dựng bảng retention hàng tháng bằng SQL sử dụng các cohort dựa trên tháng đăng ký?
**Mức độ:** `Senior`

Việc xây dựng bảng retention yêu cầu trước tiên xác định cohort của mỗi người dùng thông qua DATE_TRUNC trên ngày đăng ký, sau đó tính số tháng đã trôi qua giữa cohort và mỗi hoạt động. GROUP BY trên hai chiều này và COUNT DISTINCT của người dùng đang hoạt động cung cấp bảng hoàn chỉnh.

### #509. Để phân tích funnel chuyển đổi 4 bước (truy cập → đăng ký → kích hoạt → mua hàng), phương pháp SQL nào là mạnh mẽ nhất?
**Mức độ:** `Senior`

Sử dụng CTE tuần tự với LEFT JOIN bảo toàn tất cả người dùng ở mỗi bước, cho phép tính toán tỷ lệ chuyển đổi và bỏ qua. Cách tiếp cận này đảm bảo rằng ngay cả người dùng không đạt đến một bước cũng được đếm, điều này rất cần thiết cho phân tích funnel đầy đủ và chính xác.

### #510. Làm thế nào để tính tỷ lệ churn hàng tháng trong SQL cho cơ sở người đăng ký?
**Mức độ:** `Senior`

Tỷ lệ churn hàng tháng được tính bằng cách chia số người dùng hoạt động tháng trước nhưng không hoạt động tháng này cho tổng số người dùng hoạt động tháng trước. Phương pháp này đo lường chính xác phần trăm khách hàng bị mất từ giai đoạn này sang giai đoạn khác, một chỉ số chính cho các mô hình đăng ký.

### #511. Sự khác biệt giữa PIVOT và tổng hợp có điều kiện với CASE WHEN để chuyển đổi hàng thành cột là gì?
**Mức độ:** `Senior`

PIVOT là cú pháp cụ thể có sẵn trong một số cơ sở dữ liệu (SQL Server, Oracle) đơn giản hóa việc chuyển đổi hàng-thành-cột. Tổng hợp có điều kiện với CASE WHEN có tính di động cao hơn và hoạt động trên tất cả các cơ sở dữ liệu, cũng cung cấp nhiều linh hoạt hơn cho các chuyển đổi phức tạp với nhiều điều kiện.

### #512. Làm thế nào để tính LTV (Lifetime Value) trung bình trên mỗi cohort trong SQL?
**Mức độ:** `Senior`

Việc tính LTV theo cohort yêu cầu kết hợp người dùng với các giao dịch của họ, nhóm theo cohort (thường là tháng đăng ký), sau đó chia tổng doanh thu cho số người dùng trong mỗi cohort. Chỉ số này cho phép so sánh giá trị được tạo ra bởi các đợt thu hút khác nhau.

### #513. Mục đích chính của lệnh EXPLAIN khi phân tích truy vấn SQL là gì?
**Mức độ:** `Senior`

EXPLAIN hiển thị kế hoạch thực thi được chọn bởi trình tối ưu hóa truy vấn, cho thấy thứ tự các thao tác, phương pháp truy cập bảng (quét tuần tự vs index), các JOIN được sử dụng và chi phí ước tính. Thông tin này rất quan trọng để xác định điểm tắc nghẽn và tối ưu hóa các truy vấn chậm.

### #514. Trong một kế hoạch thực thi, 'Sequential Scan' (Seq Scan) trên một bảng lớn có nghĩa là gì?
**Mức độ:** `Senior`

Sequential Scan cho biết cơ sở dữ liệu quét tất cả các hàng trong bảng từng cái một để tìm các bản ghi phù hợp. Trên một bảng lớn, điều này có thể rất tốn kém về hiệu suất. Đây thường là dấu hiệu cho thấy index bị thiếu hoặc không được sử dụng bởi trình tối ưu hóa.

### #515. Loại index nào phù hợp nhất để tối ưu hóa truy vấn với mệnh đề WHERE trên cột ngày tháng được lọc thường xuyên?
**Mức độ:** `Senior`

Index B-Tree là lý tưởng cho các cột ngày tháng vì nó cho phép tìm kiếm hiệu quả trên các phạm vi (BETWEEN, >=, <=) và so sánh bằng. Cấu trúc cây giữ dữ liệu được sắp xếp, đáng kể tăng tốc các truy vấn lọc trên các khoảng thời gian cụ thể.

### #516. Làm thế nào để tính thời gian trung bình giữa các lần mua hàng liên tiếp cho mỗi khách hàng trong SQL?
**Mức độ:** `Senior`

Hàm LAG cho phép truy cập hàng trước đó trong một partition. Bằng cách tính chênh lệch giữa ngày mỗi lần mua và ngày mua trước đó (lấy qua LAG), chúng ta có khoảng cách giữa các lần mua. Trung bình của các khoảng cách này theo khách hàng cho thời gian trung bình giữa các lần mua.

### #517. Kỹ thuật nào nên được sử dụng để tính tổng cuộn (rolling sum) của doanh số bán hàng trong 7 ngày qua?
**Mức độ:** `Senior`

Window frames với ROWS hoặc RANGE cho phép xác định một cửa sổ trượt. Cú pháp ROWS BETWEEN 6 PRECEDING AND CURRENT ROW tạo cửa sổ 7 ngày (ngày hiện tại + 6 ngày trước). Kỹ thuật này tránh các self-join tốn kém và tính toán hiệu quả các tổng hợp trên các khoảng thời gian cuộn.

### #518. Để tính tỷ lệ đóng góp của mỗi sản phẩm vào tổng doanh thu, phương pháp nào hiệu quả nhất?
**Mức độ:** `Senior`

Sử dụng SUM với OVER() không có PARTITION BY sẽ tính tổng toàn cục trong cùng truy vấn với các giá trị riêng lẻ. Điều này cho phép tính tỷ lệ phần trăm trong một lần quét dữ liệu, mà không cần subquery hoặc CTE riêng để có được tổng.

### #519. Làm thế nào để xác định các phiên người dùng từ các sự kiện có timestamp với 30 phút không hoạt động xác định một phiên mới?
**Mức độ:** `Senior`

Sử dụng LAG để lấy timestamp của sự kiện trước, chúng ta có thể tính thời gian đã trôi qua giữa các sự kiện. Một CASE WHEN xác định bắt đầu phiên (khoảng cách > 30 phút hoặc sự kiện đầu tiên). Một SUM tích lũy của các cờ phiên này tạo ra một định danh phiên duy nhất cho mỗi nhóm sự kiện liên tiếp.

### #520. Chiến lược tốt nhất để tối ưu hóa truy vấn kết hợp bảng fact lớn với nhiều bảng dimension nhỏ là gì?
**Mức độ:** `Senior`

Tạo các index trên các cột join của bảng fact cho phép engine sử dụng các Index Nested Loop Joins hiệu quả. Các bảng dimension nhỏ có thể được tải hoàn toàn vào bộ nhớ, trong khi index trên bảng fact tránh quét toàn bộ, giảm đáng kể thời gian thực thi.

### #521. Làm thế nào để tính MRR (Monthly Recurring Revenue) tại một ngày nhất định có tính đến upgrade, downgrade và churn?
**Mức độ:** `Senior`

Tính toán MRR yêu cầu tổng hợp doanh thu hàng tháng của tất cả các đăng ký đang hoạt động vào ngày mục tiêu. Lọc các đăng ký có ngày bắt đầu trước và ngày kết thúc sau (hoặc NULL nếu vẫn hoạt động), có tính đến số tiền hiện tại sau khi sửa đổi plan.

### #522. Kỹ thuật nào nên được sử dụng để so sánh hiệu suất của một khoảng thời gian với cùng kỳ năm trước (Year-over-Year)?
**Mức độ:** `Senior`

Một self-join của bảng với chính nó kết nối mỗi khoảng thời gian với khoảng thời gian tương đương của năm trước. Điều kiện join sử dụng các hàm ngày để dịch chuyển một năm. Các tổng hợp từ cả hai khoảng thời gian sau đó có thể được so sánh hoặc tính trực tiếp tỷ lệ phần trăm thay đổi.

### #523. Làm thế nào để sử dụng UNPIVOT (hoặc tương đương) để chuyển đổi các cột chỉ số hàng tháng thành hàng?
**Mức độ:** `Senior`

UNPIVOT chuyển đổi nhiều cột thành hàng bằng cách tạo một cột cho tên chỉ số và một cột khác cho giá trị của nó. Trong các cơ sở dữ liệu không có UNPIVOT gốc, tương đương là một loạt UNION ALL với SELECT hằng số cho mỗi cột cần chuyển đổi hoặc sử dụng CROSS JOIN LATERAL.

### #524. Tác động của một index tổng hợp (nhiều cột) đến hiệu suất của truy vấn với nhiều điều kiện WHERE là gì?
**Mức độ:** `Senior`

Một index tổng hợp có hiệu quả khi các cột mệnh đề WHERE khớp với tiền tố index theo thứ tự được xác định (quy tắc tiền tố trái nhất). Index (a, b, c) sẽ được sử dụng cho WHERE a = x, WHERE a = x AND b = y, nhưng không hiệu quả cho WHERE b = y một mình, vì cột a không được chỉ định.

### #525. Làm thế nào để xây dựng phân tích RFM (Recency, Frequency, Monetary) đầy đủ để phân khúc khách hàng trong SQL?
**Mức độ:** `Senior`

Phân tích RFM tính ba chỉ số trên mỗi khách hàng: gần đây (số ngày kể từ lần mua cuối), tần suất (tổng số lần mua) và giá trị tiền tệ (tổng giá trị mua hàng). NTILE(5) trên mỗi chỉ số tạo điểm từ 1 đến 5. Kết hợp các điểm này phân khúc khách hàng thành các nhóm có thể hành động.
