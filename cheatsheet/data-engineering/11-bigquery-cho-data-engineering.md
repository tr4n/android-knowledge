# 11. BigQuery cho Data Engineering

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#211** (`Mid-level`) — BigQuery sử dụng kiến trúc lưu trữ nào?
- **#212** (`Mid-level`) — Lợi ích chính của partitioning bảng trong BigQuery là gì?
- **#213** (`Mid-level`) — Các loại partitioning nào có sẵn trong BigQuery?
- **#214** (`Mid-level`) — Sự khác biệt giữa partitioning và clustering trong BigQuery là gì?
- **#215** (`Mid-level`) — Làm thế nào để tối ưu hóa chi phí truy vấn trong BigQuery?
- **#216** (`Mid-level`) — UDF (User-Defined Function) trong BigQuery là gì?
- **#217** (`Mid-level`) — Federated query trong BigQuery là gì?
- **#218** (`Mid-level`) — Mục đích của scheduled queries trong BigQuery là gì?
- **#219** (`Mid-level`) — Materialized view trong BigQuery là gì?
- **#220** (`Mid-level`) — BI Engine trong BigQuery là gì?
- **#221** (`Mid-level`) — Cách tính phí BigQuery cho các truy vấn hoạt động như thế nào?
- **#222** (`Mid-level`) — Số lượng cột clustering tối đa trong BigQuery là bao nhiêu?
- **#223** (`Mid-level`) — Làm thế nào để tạo bảng được phân vùng theo ngày trong BigQuery?
- **#224** (`Mid-level`) — Lợi ích của việc sử dụng external tables trong BigQuery là gì?
- **#225** (`Mid-level`) — Bộ nhớ đệm truy vấn trong BigQuery hoạt động như thế nào?
- **#226** (`Mid-level`) — Các định dạng tệp nào được hỗ trợ bởi external tables của BigQuery?
- **#227** (`Mid-level`) — Time travel trong BigQuery hoạt động như thế nào?
- **#228** (`Mid-level`) — Sự khác biệt giữa SQL UDF và JavaScript UDF trong BigQuery là gì?
- **#229** (`Mid-level`) — Làm thế nào để cấu hình hết hạn phân vùng trong BigQuery?
- **#230** (`Mid-level`) — Các hạn chế của materialized views trong BigQuery là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #211. BigQuery sử dụng kiến trúc lưu trữ nào?
**Mức độ:** `Mid-level`

BigQuery sử dụng kiến trúc serverless với lưu trữ dạng cột gọi là Capacitor. Kiến trúc này tách biệt storage và compute, cho phép mở rộng độc lập và tính phí riêng biệt. Lưu trữ dạng cột được tối ưu hóa cho các truy vấn phân tích vì nó cho phép chỉ đọc các cột cần thiết, giảm đáng kể I/O.

### #212. Lợi ích chính của partitioning bảng trong BigQuery là gì?
**Mức độ:** `Mid-level`

Partitioning chia một bảng lớn thành các phân đoạn nhỏ hơn dựa trên một cột (thường là ngày). Trong quá trình truy vấn, BigQuery có thể bỏ qua các phân vùng không liên quan (partition pruning), giảm lượng dữ liệu được quét. Điều này cải thiện hiệu suất và giảm chi phí vì BigQuery tính phí dựa trên khối lượng dữ liệu được xử lý.

### #213. Các loại partitioning nào có sẵn trong BigQuery?
**Mức độ:** `Mid-level`

BigQuery hỗ trợ ba loại partitioning: theo cột DATE hoặc TIMESTAMP (phổ biến nhất), theo phạm vi số nguyên (INTEGER RANGE), và theo thời gian nhập liệu (_PARTITIONTIME). Partitioning theo ngày được khuyến nghị cho dữ liệu chuỗi thời gian vì nó cho phép partition pruning hiệu quả trên các bộ lọc ngày.

### #214. Sự khác biệt giữa partitioning và clustering trong BigQuery là gì?
**Mức độ:** `Mid-level`

Partitioning chia dữ liệu vật lý thành các phân đoạn riêng biệt dựa trên một cột duy nhất, trong khi clustering sắp xếp dữ liệu trong các phân vùng (hoặc bảng) theo một hoặc nhiều cột. Clustering được áp dụng sau partitioning và tối ưu hóa các truy vấn lọc trên các cột không được phân vùng, hỗ trợ tối đa 4 cột clustering.

### #215. Làm thế nào để tối ưu hóa chi phí truy vấn trong BigQuery?
**Mức độ:** `Mid-level`

Để tối ưu chi phí, chỉ chọn các cột cần thiết (tránh SELECT *), sử dụng partitioning và clustering, lọc sớm trong truy vấn, sử dụng bảng xem trước để kiểm tra và bật bộ nhớ đệm truy vấn. BigQuery tính phí dựa trên dữ liệu được quét, vì vậy giới hạn khối lượng quét là chìa khóa để tối ưu hóa chi phí.

### #216. UDF (User-Defined Function) trong BigQuery là gì?
**Mức độ:** `Mid-level`

UDF cho phép tạo các hàm tùy chỉnh trong SQL hoặc JavaScript để mở rộng khả năng của BigQuery. UDF SQL hiệu suất cao hơn vì chúng tích hợp với engine truy vấn. UDF JavaScript cung cấp tính linh hoạt cao hơn nhưng với chi phí hiệu suất. UDF có thể là tạm thời (trong một truy vấn) hoặc cố định (trong một dataset).

### #217. Federated query trong BigQuery là gì?
**Mức độ:** `Mid-level`

Federated query cho phép truy vấn dữ liệu bên ngoài mà không cần nhập vào BigQuery. BigQuery có thể truy vấn trực tiếp Cloud Storage (CSV, JSON, Parquet, Avro), Cloud SQL, Cloud Spanner và Bigtable. Điều này tránh trùng lặp dữ liệu nhưng hiệu suất thường thấp hơn so với các bảng BigQuery gốc.

### #218. Mục đích của scheduled queries trong BigQuery là gì?
**Mức độ:** `Mid-level`

Scheduled queries tự động hóa việc thực thi truy vấn SQL theo các khoảng thời gian đều đặn (hàng giờ, hàng ngày, v.v.). Chúng hữu ích cho việc điền dữ liệu vào bảng báo cáo, tạo snapshot hoặc duy trì các tổng hợp. Kết quả có thể được ghi vào bảng đích với các tùy chọn khác nhau (append, truncate hoặc phân vùng mới).

### #219. Materialized view trong BigQuery là gì?
**Mức độ:** `Mid-level`

Materialized view là một view được tính toán trước và lưu trữ vật lý. BigQuery tự động duy trì view khi bảng nguồn thay đổi (refresh tự động). Khác với view thông thường, materialized view cho phép truy vấn nhanh hơn vì dữ liệu đã được tổng hợp và BigQuery có thể tự động sử dụng chúng để tối ưu hóa các truy vấn khác.

### #220. BI Engine trong BigQuery là gì?
**Mức độ:** `Mid-level`

BI Engine là dịch vụ tăng tốc in-memory cho BigQuery. Nó lưu trữ dữ liệu được truy cập thường xuyên trong bộ nhớ để có phản hồi dưới giây. BI Engine đặc biệt hữu ích cho các bảng điều khiển tương tác (Looker, Data Studio) chạy các truy vấn lặp lại. Dung lượng dự trữ được tính phí theo giờ.

### #221. Cách tính phí BigQuery cho các truy vấn hoạt động như thế nào?
**Mức độ:** `Mid-level`

BigQuery cung cấp hai mô hình tính phí: on-demand được tính phí theo khối lượng dữ liệu được quét (thường là $5/TB), và dung lượng dự trữ (slot) với giá hàng tháng cố định. On-demand phù hợp với khối lượng công việc thay đổi, trong khi slot tiết kiệm chi phí cho khối lượng công việc có thể dự đoán và lớn.

### #222. Số lượng cột clustering tối đa trong BigQuery là bao nhiêu?
**Mức độ:** `Mid-level`

BigQuery hỗ trợ tối đa 4 cột clustering mỗi bảng. Thứ tự cột rất quan trọng: cột đầu tiên có tác động sắp xếp lớn nhất. Đặt các cột được lọc thường xuyên nhất lên đầu. Clustering được duy trì tự động trong quá trình chèn và có thể được clustering lại thủ công nếu cần.

### #223. Làm thế nào để tạo bảng được phân vùng theo ngày trong BigQuery?
**Mức độ:** `Mid-level`

Để tạo bảng được phân vùng theo ngày, sử dụng PARTITION BY với cột DATE, TIMESTAMP hoặc DATETIME. Cú pháp là PARTITION BY DATE(timestamp_column) hoặc PARTITION BY date_column. Bạn cũng có thể chỉ định độ chi tiết (HOUR, DAY, MONTH, YEAR) với DATE_TRUNC hoặc TIMESTAMP_TRUNC.

### #224. Lợi ích của việc sử dụng external tables trong BigQuery là gì?
**Mức độ:** `Mid-level`

External tables cho phép truy vấn dữ liệu được lưu trữ trong Cloud Storage mà không cần nhập vào BigQuery. Điều này tránh trùng lặp dữ liệu và chi phí lưu trữ BigQuery. Hữu ích cho dữ liệu hiếm khi được truy cập hoặc các tệp lớn. Tuy nhiên, hiệu suất thấp hơn các bảng gốc vì dữ liệu phải được đọc từ GCS trên mỗi truy vấn.

### #225. Bộ nhớ đệm truy vấn trong BigQuery hoạt động như thế nào?
**Mức độ:** `Mid-level`

BigQuery tự động lưu vào bộ nhớ đệm các kết quả truy vấn trong 24 giờ. Nếu cùng một truy vấn được chạy và các bảng nguồn không thay đổi, kết quả được trả về từ bộ nhớ đệm mà không tính phí. Bộ nhớ đệm bị vô hiệu hóa nếu bảng nguồn được sửa đổi, nếu truy vấn sử dụng các hàm không xác định (CURRENT_TIMESTAMP), hoặc nếu truy vấn tham chiếu external tables.

### #226. Các định dạng tệp nào được hỗ trợ bởi external tables của BigQuery?
**Mức độ:** `Mid-level`

BigQuery hỗ trợ nhiều định dạng cho external tables: CSV, JSON (newline-delimited), Avro, Parquet, ORC và Google Sheets. Parquet và Avro được khuyến nghị về hiệu suất vì chúng là dạng cột và hỗ trợ suy luận lược đồ. CSV và JSON chậm hơn vì chúng yêu cầu phân tích cú pháp từng dòng.

### #227. Time travel trong BigQuery hoạt động như thế nào?
**Mức độ:** `Mid-level`

Time travel cho phép truy cập dữ liệu lịch sử của bảng tối đa 7 ngày trong quá khứ. Sử dụng FOR SYSTEM_TIME AS OF với dấu thời gian để truy vấn trạng thái trong quá khứ của bảng. Hữu ích để khôi phục dữ liệu vô tình bị xóa hoặc so sánh các trạng thái ở các thời điểm khác nhau. Thời gian lưu giữ có thể cấu hình từ 2 đến 7 ngày.

### #228. Sự khác biệt giữa SQL UDF và JavaScript UDF trong BigQuery là gì?
**Mức độ:** `Mid-level`

UDF SQL tích hợp trực tiếp với engine truy vấn BigQuery, mang lại hiệu suất tốt hơn và hỗ trợ đầy đủ kiểu BigQuery. UDF JavaScript chạy trong môi trường sandbox riêng biệt, thêm overhead nhưng cho phép sử dụng thư viện JavaScript và logic phức tạp không thể có trong SQL thuần.

### #229. Làm thế nào để cấu hình hết hạn phân vùng trong BigQuery?
**Mức độ:** `Mid-level`

Hết hạn phân vùng tự động xóa các phân vùng cũ sau một khoảng thời gian xác định. Cấu hình partition_expiration_days trong quá trình tạo bảng hoặc qua ALTER TABLE. Điều này ngăn chặn sự tích lũy dữ liệu lịch sử không cần thiết và giảm chi phí lưu trữ. Hết hạn áp dụng dựa trên ngày tạo phân vùng.

### #230. Các hạn chế của materialized views trong BigQuery là gì?
**Mức độ:** `Mid-level`

Materialized views có một số hạn chế: chỉ hỗ trợ một bảng nguồn (không có JOIN), phải nằm trong cùng dataset với bảng nguồn, hỗ trợ tập hợp con của các tổng hợp (COUNT, SUM, AVG, v.v.) và không thể sử dụng UDF. Refresh tự động cũng có giới hạn tần suất để ngăn chặn chi phí quá mức.
