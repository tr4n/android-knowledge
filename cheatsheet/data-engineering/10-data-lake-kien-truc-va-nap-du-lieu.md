# 10. Data Lake - Kiến trúc và nạp dữ liệu

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#191** (`Mid-level`) — Data Lake là gì?
- **#192** (`Mid-level`) — Sự khác biệt chính giữa schema-on-write và schema-on-read là gì?
- **#193** (`Mid-level`) — Ba vùng cổ điển của một Data Lake là gì?
- **#194** (`Mid-level`) — Vai trò của vùng Raw (Bronze) trong Data Lake là gì?
- **#195** (`Mid-level`) — Định dạng tệp nào phù hợp nhất để lưu trữ dữ liệu phân tích lớn trong Data Lake?
- **#196** (`Mid-level`) — Sự khác biệt chính giữa định dạng Parquet và Avro là gì?
- **#197** (`Mid-level`) — Làm thế nào để phân vùng dữ liệu theo thời gian một cách hiệu quả trong Data Lake?
- **#198** (`Mid-level`) — Vấn đề Data Swamp là gì và làm thế nào để tránh nó?
- **#199** (`Mid-level`) — Vai trò của Data Catalog trong kiến trúc Data Lake là gì?
- **#200** (`Mid-level`) — Sử dụng chiến lược nạp dữ liệu nào cho các nguồn gửi cập nhật thường xuyên?
- **#201** (`Mid-level`) — Làm thế nào để xử lý tiến hóa schema trong Data Lake?
- **#202** (`Mid-level`) — Ưu điểm chính của định dạng Parquet cho các truy vấn phân tích là gì?
- **#203** (`Mid-level`) — Vấn đề small files trong Data Lake là gì và làm thế nào để giải quyết?
- **#204** (`Mid-level`) — Sự khác biệt giữa Data Lake và Data Lakehouse là gì?
- **#205** (`Mid-level`) — Làm thế nào để tổ chức đường dẫn tệp trong Data Lake được phân vùng?
- **#206** (`Mid-level`) — Vai trò của vùng Refined (Silver) trong Data Lake là gì?
- **#207** (`Mid-level`) — Khi nào sử dụng định dạng JSON so với Parquet trong Data Lake?
- **#208** (`Mid-level`) — Làm thế nào để đảm bảo tính idempotence của các pipeline nạp dữ liệu trong Data Lake?
- **#209** (`Mid-level`) — Ưu điểm của việc sử dụng Apache Iceberg hoặc Delta Lake trên Data Lake là gì?
- **#210** (`Mid-level`) — Làm thế nào để chọn mức độ chi tiết phân vùng phù hợp cho Data Lake?

---

## Câu hỏi & Câu trả lời nhanh

### #191. Data Lake là gì?
**Mức độ:** `Mid-level`

Data Lake là một hệ thống lưu trữ tập trung có khả năng lưu trữ dữ liệu thô ở định dạng gốc, dù là có cấu trúc, bán cấu trúc hay phi cấu trúc. Không giống Data Warehouse áp đặt schema khi ghi (schema-on-write), Data Lake áp dụng schema khi đọc (schema-on-read), mang lại tính linh hoạt tối đa cho việc khám phá và phân tích dữ liệu.

### #192. Sự khác biệt chính giữa schema-on-write và schema-on-read là gì?
**Mức độ:** `Mid-level`

Schema-on-write áp đặt việc xác thực và biến đổi dữ liệu trước khi lưu trữ, đảm bảo cấu trúc nhất quán nhưng hạn chế tính linh hoạt. Schema-on-read lưu trữ dữ liệu ở định dạng thô và chỉ áp dụng schema khi đọc, mang lại tính linh hoạt nạp dữ liệu tối đa nhưng yêu cầu xử lý khi truy cập dữ liệu.

### #193. Ba vùng cổ điển của một Data Lake là gì?
**Mức độ:** `Mid-level`

Kiến trúc Data Lake tiêu chuẩn bao gồm ba vùng: Raw (Bronze) cho dữ liệu thô chưa biến đổi, Refined (Silver) cho dữ liệu đã làm sạch và chuẩn hóa, và Curated (Gold) cho dữ liệu tổng hợp sẵn sàng để sử dụng. Tổ chức theo lớp này tạo điều kiện thuận lợi cho quản trị, khả năng truy xuất và chất lượng dữ liệu.

### #194. Vai trò của vùng Raw (Bronze) trong Data Lake là gì?
**Mức độ:** `Mid-level`

Vùng Raw (Bronze) lưu trữ dữ liệu chính xác như khi đến từ nguồn, không có bất kỳ biến đổi nào. Nó đóng vai trò là nguồn sự thật không thể thay đổi cho phép phát lại các biến đổi nếu cần thiết. Dữ liệu được lưu giữ ở định dạng gốc (JSON, CSV, log thô) với metadata về nguồn gốc và ngày nạp dữ liệu.

### #195. Định dạng tệp nào phù hợp nhất để lưu trữ dữ liệu phân tích lớn trong Data Lake?
**Mức độ:** `Mid-level`

Parquet là định dạng tối ưu cho dữ liệu phân tích lớn. Lưu trữ theo cột của nó cho phép chỉ đọc các cột cần thiết, giảm đáng kể I/O. Nó cung cấp nén hiệu quả, hỗ trợ các kiểu phức tạp (lồng nhau, mảng) và tích hợp tự nhiên với Spark, BigQuery, Athena và hầu hết các công cụ phân tích.

### #196. Sự khác biệt chính giữa định dạng Parquet và Avro là gì?
**Mức độ:** `Mid-level`

Parquet hướng cột, được tối ưu cho các truy vấn phân tích truy cập một tập hợp con của các cột trên khối lượng lớn. Avro hướng hàng, được tối ưu cho việc ghi tuần tự và streaming nơi xử lý các bản ghi hoàn chỉnh. Avro bao gồm schema trong tệp, tạo điều kiện cho tiến hóa schema và khả năng tương tác.

### #197. Làm thế nào để phân vùng dữ liệu theo thời gian một cách hiệu quả trong Data Lake?
**Mức độ:** `Mid-level`

Phân vùng theo ngày (năm/tháng/ngày) là chiến lược tiêu chuẩn cho dữ liệu thời gian. Nó cho phép lọc nhanh dữ liệu theo khoảng thời gian mà không quét toàn bộ dataset. Mức độ chi tiết phụ thuộc vào khối lượng và mẫu truy cập: hàng ngày cho khối lượng lớn, hàng tháng cho khối lượng nhỏ hơn. Tránh các phân vùng quá nhỏ (over-partitioning) tạo ra quá nhiều tệp.

### #198. Vấn đề Data Swamp là gì và làm thế nào để tránh nó?
**Mức độ:** `Mid-level`

Data Swamp là một Data Lake quản lý kém nơi dữ liệu trở nên không thể sử dụng: không có tài liệu, thiếu metadata, dữ liệu trùng lặp hoặc lỗi thời, schema không xác định. Để tránh nó, việc triển khai data catalog, xác định chính sách lưu giữ, ghi lại nguồn và duy trì chất lượng dữ liệu từ khi nạp dữ liệu là điều cần thiết.

### #199. Vai trò của Data Catalog trong kiến trúc Data Lake là gì?
**Mức độ:** `Mid-level`

Data Catalog là một bản kiểm kê tập trung của metadata: vị trí dataset, schema, chủ sở hữu, lineage, chất lượng. Nó cho phép người dùng khám phá dữ liệu có sẵn, hiểu ý nghĩa của nó và đánh giá độ tin cậy. Các công cụ như AWS Glue Catalog, Google Data Catalog hoặc Apache Atlas cung cấp chức năng này.

### #200. Sử dụng chiến lược nạp dữ liệu nào cho các nguồn gửi cập nhật thường xuyên?
**Mức độ:** `Mid-level`

Nạp dữ liệu tăng dần (CDC - Change Data Capture) là chiến lược tối ưu cho các nguồn có cập nhật thường xuyên. Nó chỉ ghi lại các thay đổi (chèn, cập nhật, xóa) kể từ lần đồng bộ cuối cùng, giảm khối lượng dữ liệu được truyền và thời gian xử lý. Các công cụ như Debezium hoặc Fivetran tự động hóa quy trình này.

### #201. Làm thế nào để xử lý tiến hóa schema trong Data Lake?
**Mức độ:** `Mid-level`

Tiến hóa schema được quản lý bằng cách sử dụng các định dạng hỗ trợ thay đổi tương thích (Parquet, Avro), version hóa schema và áp dụng các quy tắc tương thích (backward/forward). Thêm các cột tùy chọn thường an toàn. Xóa hoặc đổi tên cột yêu cầu di chuyển và giao tiếp với người tiêu dùng downstream.

### #202. Ưu điểm chính của định dạng Parquet cho các truy vấn phân tích là gì?
**Mức độ:** `Mid-level`

Lưu trữ theo cột của Parquet cho phép chỉ đọc các cột cần thiết cho truy vấn (projection pushdown). Đối với bảng 100 cột mà chỉ sử dụng 3 cột, Parquet chỉ đọc 3% dữ liệu. Ngoài ra, các giá trị tương tự được nhóm theo cột cung cấp khả năng nén rất hiệu quả, giảm thêm các hoạt động I/O.

### #203. Vấn đề small files trong Data Lake là gì và làm thế nào để giải quyết?
**Mức độ:** `Mid-level`

Vấn đề small files xảy ra khi quá nhiều tệp nhỏ được tạo, làm giảm hiệu suất: overhead metadata, nhiều yêu cầu I/O, không hiệu quả song song. Giải pháp là nén tệp thường xuyên (gộp các tệp nhỏ), xác định kích thước mục tiêu (128 MB - 1 GB), và sử dụng các định dạng như Delta Lake hoặc Iceberg tự động xử lý nén.

### #204. Sự khác biệt giữa Data Lake và Data Lakehouse là gì?
**Mức độ:** `Mid-level`

Data Lakehouse kết hợp các ưu điểm của Data Lake (lưu trữ linh hoạt, schema-on-read, chi phí thấp) với lợi ích của Data Warehouse (giao dịch ACID, versioning, time travel). Các công nghệ như Delta Lake, Apache Iceberg hoặc Apache Hudi thêm một lớp giao dịch trên lưu trữ đối tượng, cho phép updates/deletes và đảm bảo tính nhất quán.

### #205. Làm thế nào để tổ chức đường dẫn tệp trong Data Lake được phân vùng?
**Mức độ:** `Mid-level`

Quy ước tiêu chuẩn sử dụng định dạng Hive: path/partition_key=value. Ví dụ: s3://bucket/sales/year=2024/month=01/day=15/. Cấu trúc này cho phép các công cụ truy vấn (Spark, Athena, BigQuery) tự động phát hiện các phân vùng và áp dụng partition pruning để chỉ đọc các tệp liên quan.

### #206. Vai trò của vùng Refined (Silver) trong Data Lake là gì?
**Mức độ:** `Mid-level`

Vùng Refined (Silver) chứa dữ liệu đã được làm sạch, loại bỏ trùng lặp và phù hợp với các tiêu chuẩn chất lượng. Các biến đổi được áp dụng bao gồm: xác thực kiểu, xử lý null, loại bỏ trùng lặp, chuẩn hóa định dạng (ngày, tiền tệ). Vùng này đóng vai trò là nguồn cho xử lý downstream và đảm bảo chất lượng dữ liệu đồng nhất.

### #207. Khi nào sử dụng định dạng JSON so với Parquet trong Data Lake?
**Mức độ:** `Mid-level`

JSON phù hợp với vùng Raw (Bronze) vì nó bảo toàn cấu trúc dữ liệu gốc, dễ đọc và linh hoạt. Parquet được khuyến nghị cho các vùng Refined và Curated nơi hiệu suất phân tích là quan trọng. Việc chuyển đổi từ JSON sang Parquet thường xảy ra trong quá trình chuyển đổi từ Raw sang Refined, tối ưu hóa các truy vấn downstream.

### #208. Làm thế nào để đảm bảo tính idempotence của các pipeline nạp dữ liệu trong Data Lake?
**Mức độ:** `Mid-level`

Idempotence đảm bảo việc chạy cùng một pipeline nhiều lần tạo ra cùng một kết quả. Các kỹ thuật bao gồm: sử dụng khóa tự nhiên hoặc hash để loại bỏ trùng lặp, ghi vào các phân vùng tạm thời rồi thay thế nguyên tử, thêm metadata (batch_id, ingestion_timestamp) để theo dõi các lần thực thi, và triển khai cơ chế checkpoint.

### #209. Ưu điểm của việc sử dụng Apache Iceberg hoặc Delta Lake trên Data Lake là gì?
**Mức độ:** `Mid-level`

Apache Iceberg và Delta Lake mang đến các tính năng bảng giao dịch cho lưu trữ đối tượng: giao dịch ACID, time travel (truy cập các phiên bản trước), tiến hóa schema an toàn, tiến hóa phân vùng và quản lý tệp tự động (nén, garbage collection). Chúng biến Data Lake thành Lakehouse với các đảm bảo tính nhất quán.

### #210. Làm thế nào để chọn mức độ chi tiết phân vùng phù hợp cho Data Lake?
**Mức độ:** `Mid-level`

Mức độ chi tiết phụ thuộc vào khối lượng dữ liệu và mẫu truy vấn. Quy tắc chung: mỗi phân vùng nên chứa từ 128 MB đến 1 GB dữ liệu. Quá mịn (over-partitioning) tạo ra vấn đề small files. Quá thô sẽ không tận dụng được partition pruning. Phân tích các truy vấn điển hình để xác định các cột lọc thường xuyên nhất.
