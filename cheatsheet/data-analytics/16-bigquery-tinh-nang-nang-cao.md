# 16. BigQuery - Tính năng nâng cao

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#306** (`Mid-level`) — Vai trò chính của phân vùng (partitioning) trong BigQuery là gì?
- **#307** (`Mid-level`) — Các loại phân vùng nào có sẵn trong BigQuery?
- **#308** (`Mid-level`) — STRUCT trong BigQuery là gì?
- **#309** (`Mid-level`) — ARRAY trong BigQuery là gì?
- **#310** (`Mid-level`) — Mục đích của hàm UNNEST trong BigQuery là gì?
- **#311** (`Mid-level`) — Sự khác biệt giữa phân vùng và clustering trong BigQuery là gì?
- **#312** (`Mid-level`) — Có thể định nghĩa tối đa bao nhiêu cột clustering trên một bảng BigQuery?
- **#313** (`Mid-level`) — View vật chất hóa (materialized view) trong BigQuery là gì?
- **#314** (`Mid-level`) — UDF (User-Defined Function) trong BigQuery là gì?
- **#315** (`Mid-level`) — Làm thế nào để truy cập trường lồng nhau trong STRUCT trong BigQuery?
- **#316** (`Mid-level`) — Sự khác biệt giữa UDF tạm thời và UDF bền vững trong BigQuery là gì?
- **#317** (`Mid-level`) — Làm thế nào để kết hợp STRUCT và ARRAY để mô hình hóa dữ liệu lồng nhau trong BigQuery?
- **#318** (`Mid-level`) — Chiến lược nào nên được áp dụng để tối ưu chi phí truy vấn trong BigQuery?
- **#319** (`Mid-level`) — Tại sao việc tránh SELECT * lại đặc biệt quan trọng trong BigQuery?
- **#320** (`Mid-level`) — Lợi thế chính của các trường lồng nhau/lặp lại so với mô hình quan hệ truyền thống trong BigQuery là gì?
- **#321** (`Mid-level`) — Giới hạn phân vùng trên mỗi bảng trong BigQuery là gì và cách quản lý?
- **#322** (`Mid-level`) — Cách sử dụng ARRAY_AGG trong BigQuery và nó hữu ích trong ngữ cảnh nào?
- **#323** (`Mid-level`) — Các hạn chế của view vật chất hóa trong BigQuery là gì?
- **#324** (`Mid-level`) — Làm thế nào để chọn giữa phân vùng và clustering cho bảng BigQuery?
- **#325** (`Mid-level`) — Làm thế nào để truy vấn một ARRAY của STRUCT với điều kiện lọc trên các trường STRUCT trong BigQuery?

---

## Câu hỏi & Câu trả lời nhanh

### #306. Vai trò chính của phân vùng (partitioning) trong BigQuery là gì?
**Mức độ:** `Mid-level`

Phân vùng chia một bảng thành các phân đoạn dựa trên một cột (thường là ngày), giúp giảm lượng dữ liệu được quét trong các truy vấn. Khi truy vấn lọc trên cột phân vùng, BigQuery chỉ đọc các phân vùng có liên quan thay vì quét toàn bộ bảng. Điều này cải thiện hiệu suất và giảm chi phí truy vấn, vốn được tính dựa trên khối lượng dữ liệu được quét.

### #307. Các loại phân vùng nào có sẵn trong BigQuery?
**Mức độ:** `Mid-level`

BigQuery cung cấp ba loại phân vùng: theo cột DATE, TIMESTAMP hoặc DATETIME (phổ biến nhất), theo phạm vi số nguyên (INTEGER RANGE) và theo thời gian nạp dữ liệu (_PARTITIONTIME). Phân vùng theo ngày được sử dụng rộng rãi nhất vì hầu hết các phân tích đều lọc theo các khoảng thời gian. Phân vùng theo phạm vi số nguyên hữu ích cho các định danh số.

### #308. STRUCT trong BigQuery là gì?
**Mức độ:** `Mid-level`

STRUCT (hoặc RECORD) là kiểu dữ liệu nhóm nhiều trường được đặt tên với các kiểu có thể khác nhau vào một cột duy nhất. Ví dụ, một STRUCT có thể chứa tên (STRING), tuổi (INT64) và email (STRING). STRUCT cho phép mô hình hóa dữ liệu phân cấp trực tiếp trong một bảng, tránh các join tốn kém. Các trường được truy cập bằng ký hiệu chấm (struct_col.field).

### #309. ARRAY trong BigQuery là gì?
**Mức độ:** `Mid-level`

ARRAY là kiểu dữ liệu lưu trữ danh sách có thứ tự các phần tử cùng kiểu trong một cột duy nhất. Ví dụ, ARRAY<STRING> có thể chứa nhiều tag liên kết với một sản phẩm. ARRAY tránh tạo các bảng liên kết riêng biệt cho mối quan hệ một-nhiều. Có thể sử dụng ARRAY_AGG để tạo mảng từ kết quả được nhóm và UNNEST để chuyển đổi mảng thành các hàng riêng lẻ.

### #310. Mục đích của hàm UNNEST trong BigQuery là gì?
**Mức độ:** `Mid-level`

UNNEST chuyển đổi một ARRAY thành tập hợp các hàng riêng lẻ, cho phép xử lý từng phần tử riêng biệt. Thao tác này rất cần thiết cho việc truy vấn dữ liệu lồng nhau/lặp lại. UNNEST được sử dụng trong mệnh đề FROM với CROSS JOIN (ngầm định hoặc rõ ràng). Ví dụ, nếu cột tags chứa ARRAY có 3 phần tử, UNNEST(tags) tạo ra 3 hàng riêng biệt.

### #311. Sự khác biệt giữa phân vùng và clustering trong BigQuery là gì?
**Mức độ:** `Mid-level`

Phân vùng chia bảng vật lý thành các phân đoạn riêng biệt dựa trên một cột duy nhất (ngày hoặc số nguyên), trong khi clustering sắp xếp dữ liệu trong mỗi phân vùng theo một hoặc nhiều cột (tối đa 4). Phân vùng loại bỏ toàn bộ phân đoạn dữ liệu (pruning), trong khi clustering tối ưu hóa việc đọc trong các phân đoạn. Cả hai bổ sung cho nhau: phân vùng theo ngày và clustering theo ID khách hàng cung cấp hiệu năng tốt nhất.

### #312. Có thể định nghĩa tối đa bao nhiêu cột clustering trên một bảng BigQuery?
**Mức độ:** `Mid-level`

BigQuery cho phép định nghĩa tối đa 4 cột clustering cho mỗi bảng. Thứ tự các cột rất quan trọng vì nó xác định hệ thống phân cấp sắp xếp. Cột đầu tiên có tác động lớn nhất đến hiệu năng. Ví dụ, clustering theo (country, city, date) có nghĩa là dữ liệu được sắp xếp đầu tiên theo country, sau đó theo city trong mỗi country, và cuối cùng theo date. Việc chọn và sắp xếp các cột phải phản ánh các bộ lọc thường được sử dụng nhất trong các truy vấn.

### #313. View vật chất hóa (materialized view) trong BigQuery là gì?
**Mức độ:** `Mid-level`

View vật chất hóa là view có kết quả được tính toán trước và lưu trữ vật lý. Không giống view chuẩn thực thi truy vấn mỗi khi được gọi, view vật chất hóa trả về trực tiếp kết quả đã tính toán trước, giảm độ trễ và chi phí. BigQuery tự động duy trì view vật chất hóa cập nhật theo cách tăng dần khi dữ liệu nguồn thay đổi. Chúng đặc biệt hữu ích cho các phép tổng hợp thường xuyên trên khối lượng dữ liệu lớn.

### #314. UDF (User-Defined Function) trong BigQuery là gì?
**Mức độ:** `Mid-level`

UDF là một hàm tùy chỉnh được tạo bởi người dùng để đóng gói logic nghiệp vụ có thể tái sử dụng trong các truy vấn SQL. BigQuery hỗ trợ UDF trong cả SQL và JavaScript. UDF SQL nói chung hiệu quả hơn vì chúng được tối ưu hóa bởi engine truy vấn. UDF có thể là tạm thời (hợp lệ cho phiên) hoặc bền vững (được lưu trữ trong dataset). Chúng hữu ích để chuẩn hóa các phép tính phức tạp được sử dụng trong nhiều truy vấn.

### #315. Làm thế nào để truy cập trường lồng nhau trong STRUCT trong BigQuery?
**Mức độ:** `Mid-level`

Để truy cập trường lồng nhau trong STRUCT, sử dụng ký hiệu chấm: column_name.field_name. Ví dụ, nếu cột address là một STRUCT với các trường city và country, viết address.city để truy cập thành phố. Ký hiệu này có thể được nối chuỗi cho các STRUCT lồng nhau: address.coordinates.latitude. Đây là cú pháp tương tự như truy cập thuộc tính đối tượng trong hầu hết các ngôn ngữ lập trình.

### #316. Sự khác biệt giữa UDF tạm thời và UDF bền vững trong BigQuery là gì?
**Mức độ:** `Mid-level`

UDF tạm thời (CREATE TEMP FUNCTION) chỉ tồn tại trong quá trình thực thi truy vấn hoặc script hiện tại. Nó được định nghĩa ở đầu truy vấn và biến mất sau đó. UDF bền vững (CREATE FUNCTION dataset.name) được lưu trữ trong dataset và có thể được tái sử dụng bởi bất kỳ truy vấn nào có quyền truy cập vào dataset đó. UDF bền vững tạo điều kiện chia sẻ logic nghiệp vụ trong nhóm và đảm bảo tính nhất quán tính toán giữa các truy vấn.

### #317. Làm thế nào để kết hợp STRUCT và ARRAY để mô hình hóa dữ liệu lồng nhau trong BigQuery?
**Mức độ:** `Mid-level`

Bằng cách kết hợp ARRAY và STRUCT, các mối quan hệ một-nhiều có thể được mô hình hóa trực tiếp trong một bảng. Ví dụ, một cột orders kiểu ARRAY<STRUCT<id INT64, amount FLOAT64, date DATE>> cho phép lưu trữ nhiều đơn hàng cho mỗi khách hàng mà không cần bảng liên kết. Mẫu phi chuẩn hóa này phổ biến trong BigQuery vì nó tránh các join và tận dụng kiến trúc cột. Các dữ liệu này được truy vấn bằng UNNEST để truy cập các phần tử STRUCT riêng lẻ.

### #318. Chiến lược nào nên được áp dụng để tối ưu chi phí truy vấn trong BigQuery?
**Mức độ:** `Mid-level`

Chiến lược tối ưu chi phí chính là giảm lượng dữ liệu được quét. Điều này liên quan đến phân vùng (lọc trên cột phân vùng), clustering (lọc trên các cột cluster), chọn các cột cụ thể (tránh SELECT *) và sử dụng view vật chất hóa cho các phép tổng hợp thường xuyên. BigQuery tính phí theo byte được quét, vì vậy mỗi cột hoặc phân vùng tránh được sẽ trực tiếp giảm chi phí.

### #319. Tại sao việc tránh SELECT * lại đặc biệt quan trọng trong BigQuery?
**Mức độ:** `Mid-level`

BigQuery sử dụng lưu trữ cột: dữ liệu được tổ chức theo cột, không theo hàng. Khi sử dụng SELECT *, BigQuery đọc tất cả các cột của bảng, kể cả những cột không cần thiết cho phân tích. Vì việc tính phí dựa trên khối lượng dữ liệu được quét, việc chỉ chọn các cột cần thiết sẽ giảm đáng kể chi phí và cải thiện hiệu năng. Tối ưu hóa này dành riêng cho cơ sở dữ liệu cột và không có cùng tác động trong các cơ sở dữ liệu quan hệ truyền thống.

### #320. Lợi thế chính của các trường lồng nhau/lặp lại so với mô hình quan hệ truyền thống trong BigQuery là gì?
**Mức độ:** `Mid-level`

Các trường lồng nhau/lặp lại (STRUCT và ARRAY) cho phép lưu trữ dữ liệu phân cấp trong một bảng duy nhất, loại bỏ nhu cầu join. Trong BigQuery, các join trên khối lượng rất lớn tốn kém về mặt hiệu năng và chi phí. Bằng cách phi chuẩn hóa dữ liệu với các trường lồng nhau, số lượng bảng cần quét được giảm và kiến trúc cột của BigQuery được tận dụng đầy đủ. Mẫu này được Google khuyến nghị cho dữ liệu tự nhiên phân cấp.

### #321. Giới hạn phân vùng trên mỗi bảng trong BigQuery là gì và cách quản lý?
**Mức độ:** `Mid-level`

BigQuery áp đặt giới hạn 4.000 phân vùng trên mỗi bảng. Đối với bảng phân vùng hàng ngày, điều này tương ứng với khoảng 11 năm dữ liệu. Nếu đạt giới hạn này, hãy xem xét phân vùng theo tháng hoặc năm thay vì ngày, hoặc sử dụng clustering như một lựa chọn thay thế. Đối với các bảng có cardinality thời gian cao, kết hợp phân vùng hàng tháng với clustering theo ngày cung cấp sự cân bằng tốt giữa pruning và độ chi tiết.

### #322. Cách sử dụng ARRAY_AGG trong BigQuery và nó hữu ích trong ngữ cảnh nào?
**Mức độ:** `Mid-level`

ARRAY_AGG là hàm tổng hợp thu thập các giá trị nhóm vào một ARRAY. Kết hợp với GROUP BY, nó chuyển đổi nhiều hàng thành cấu trúc phi chuẩn hóa. Ví dụ, ARRAY_AGG(product_name) được nhóm theo client_id tạo mảng tất cả sản phẩm được mua bởi mỗi khách hàng. ARRAY_AGG cũng chấp nhận DISTINCT để loại bỏ trùng lặp và ORDER BY để sắp xếp các phần tử. Đây là thao tác ngược của UNNEST.

### #323. Các hạn chế của view vật chất hóa trong BigQuery là gì?
**Mức độ:** `Mid-level`

View vật chất hóa trong BigQuery có một số hạn chế: chúng chỉ hỗ trợ một bảng nguồn duy nhất (không có join), các truy vấn phải sử dụng hàm tổng hợp với GROUP BY và một số hàm SQL không được hỗ trợ (như window functions hoặc subqueries). Ngoài ra, một bảng có thể có tối đa 20 view vật chất hóa. Các ràng buộc này tồn tại vì BigQuery cần có khả năng cập nhật kết quả theo cách tăng dần khi dữ liệu thay đổi.

### #324. Làm thế nào để chọn giữa phân vùng và clustering cho bảng BigQuery?
**Mức độ:** `Mid-level`

Phân vùng lý tưởng khi các truy vấn lọc một cách có hệ thống trên cột ngày hoặc số nguyên có cardinality thấp. Clustering tốt hơn khi các bộ lọc nhắm mục tiêu các cột có cardinality cao (ví dụ: user_id, product_id) hoặc khi lọc trên nhiều cột. Trong thực tế, phương pháp tốt nhất thường là kết hợp cả hai: phân vùng theo ngày để pruning thô và clustering theo các cột được lọc nhiều nhất để sắp xếp tinh trong các phân vùng.

### #325. Làm thế nào để truy vấn một ARRAY của STRUCT với điều kiện lọc trên các trường STRUCT trong BigQuery?
**Mức độ:** `Mid-level`

Để lọc trên các trường STRUCT bên trong ARRAY, sử dụng UNNEST với CROSS JOIN (ngầm định hoặc rõ ràng) rồi áp dụng điều kiện WHERE trên các trường STRUCT đã phi chuẩn hóa. Ví dụ, để tìm khách hàng có đơn hàng trên 100 euro: FROM clients, UNNEST(orders) AS o WHERE o.amount > 100. Bí danh được đặt cho UNNEST cho phép truy cập các trường STRUCT riêng lẻ bằng ký hiệu chấm. Kỹ thuật này là nền tảng để làm việc với dữ liệu phi chuẩn hóa trong BigQuery.
